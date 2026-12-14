# **ð Observações**  

 jul. 24, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Kaique Alves](mailto:kaique.alves@creditas.com) [Erica De Goes Stols](mailto:erica.stols@creditas.com) <thiago.caetano@kanastra.com.br> [Maria Cazorla](mailto:maria.cazorla@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Lucas Giampietri](mailto:lucas.giampietri@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) <manuel.netto@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com)

Anexos [FUP semanal - Aprofundamento projeto Kanastra-Creditas](https://calendar.google.com/calendar/event?eid=bzJyODA0bzY5ZGJxMjN0NnU0NGtvM2kzcjJfMjAyNjA3MjRUMTczMDAwWiBlcmljYS5zdG9sc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?usp=drive_web&tab=t.mk96pkeimry0) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/14TSRSrdIxWwjBFLr6slGl74op0Khw0n68Y6riUu7DnM/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião alinhou migrações de sistemas, priorizou desenvolvimento de interface de conciliação e ajustou processos operacionais pendentes.  
  
**Desafios operacionais e integração**  
A equipe enfrentou gargalos na transferência de custódia e adiou o prazo de automação via API devido a pendências críticas de consolidação de estoque. O suporte técnico externo exige maior pressão para viabilizar as entregas.  
  
**Migração sistêmica e processos**  
A migração para o novo sistema visa centralizar dados e reduzir erros manuais de transferência de arquivos. Processos internos de renegociação foram ajustados para evitar desconciliações na base de dados.  
  
**Adoção do cockpit centralizado**  
Foi decidido adotar o novo cockpit centralizado para unificar a visão de conciliação e identificar divergências históricas entre as bases de dados. A ferramenta permitirá filtrar contratos elegíveis para otimizar a acurácia operacional.

  
  

### **Próximas etapas**

  - \[Kaique Alves\] Criar Grupo: Criar um grupo de comunicação para tratar questões de auditoria e documentação de transferências.
  - \[Fabio Margulies\] Organizar Renegociações: Organizar os tempos e movimentos para envio das renegociações e pré-seleção dos contratos antes do envio.
  - \[Fabio Margulies, netto\] Cobrar CERC: Cobrar o time da CERC sobre os chamados abertos e a normalização do SLA de atendimento.
  - \[Thiago Caetano\] Revisar Despesas: Revisar o processo de lançamentos de despesas de baixa pos venda com o time de processamento.
  - \[Thiago Caetano\] Liberar Acesso: Resolver o problema de acesso ao hub para o time de garantias da Creditas.
  - \[Thiago Caetano\] Enviar Apresentação: Enviar a apresentação do cockpit para Fabio Margulies para análise.
  - \[Fabio Margulies\] Definir Prazo API: Definir e apresentar um prazo mais concreto para a integração da API na próxima semana.
  - \[Fabio Margulies, netto\] Avaliar Assinatura CCI: Avaliar a possibilidade de englobar a assinatura da Cédula de Crédito Bancário no processo de tombamento para IDT.
  - \[Thiago Caetano\] Investigar contexto CERC: Verificar com a equipe de tecnologia se existe relação entre a alteração para comunicação assíncrona da CERC e os contratos não conciliados.
  - \[O grupo\] Analisar divergências contratuais: Revisar os números de contratos dos fundos Tempes 2 e Tempes 4 para identificar possíveis erros de registro ou duplicidades.
  - \[Thiago Caetano, Rafa, Lê\] Testar aba conciliação: Validar a funcionalidade da nova aba de conciliação comparando os resultados do sistema com os dados operacionais utilizados pela equipe.

  
  

### **Detalhes**

  - **Processos de Auditoria e Transferência de Custódia**: Thiago Caetano levantou preocupações sobre a perda de informações durante transferências de administrador e incorporações de fundos antigos, citando a dificuldade que a equipe enfrenta ao contatar os administradores anteriores para obter extratos antigos solicitados por auditores. Kaique Alves sugeriu que a equipe deve implementar processos para alterar a titularidade das contas no momento da transferência, observando que esse procedimento é relativamente simples ([00:00:15](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.ktjde22dbc91)). Em resposta, Maíra Pincerato esclareceu que tais processos existem e que as titularidades conhecidas foram tratadas, mas explicou que o real desafio decorre de falhas de comunicação passadas e da falta de visibilidade sobre contas que foram encerradas nos antigos administradores antes da migração ([00:01:22](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.vgp7b45jwc23)). Maíra Pincerato concordou que há espaço para aprimorar os processos, mencionando que os prazos curtos nas transferências mais recentes contribuíram para que algumas informações se perdessem ([00:02:23](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.14vnlxsijlmp)). Kaique Alves informou que as contas em questão estão registradas no balancete visualizado pelo auditor e confirmou que criará um grupo de comunicação incluindo Fábio, Maria Cazorla e Maíra Pincerato para auxiliar no levantamento dessas documentações junto aos administradores anteriores ([00:01:22](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.vgp7b45jwc23)).
  - **Integração de APIs e Cronograma**: Fábio Margulies informou que o prazo originalmente previsto de 31 de agosto para o desenvolvimento de rotas de API não será cumprido devido a complexidades internas da Creditas. A continuidade do projeto de API está estritamente condicionada a dois requisitos mandatórios: a consolidação do estoque em tempo real com a CERC e a conclusão do tombamento do fluxo para a IDT, necessário para garantir que as CCBs estejam alocadas no credor correto antes da cessão ([00:04:43](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.ovfqhdhpuoex)). Fábio Margulies ressaltou que, sem essas correções, a automação via API geraria erros frequentes de conciliação e sobrecarregaria o time de tecnologia, justificando a opção de manter o controle manual por arquivos no curto prazo ([00:05:54](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.qq3z6louuqvq)). Ana Lucia e Fábio Margulies informaram que uma data de entrega mais concreta será apresentada na semana seguinte, após alinhamentos internos ([00:04:43](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.ovfqhdhpuoex)).
  - **Sincronização de Eventos e Conciliação com a CERC**: Aurelio Saraiva explicou que, em discussões anteriores, ficou definido que a Canastra deve desenvolver um mecanismo de sincronização para enviar eventos à Creditas, garantindo que as baixas de parcelas e conciliações de estoque tenham confirmação síncrona ou assíncrona de registro bem-sucedido na CERC. Thiago Caetano esclareceu que o envio do estoque de ativos conciliados já está pronto no formato de visualização, mas a devolução automática de erros e o status de retorno da CERC via API dependem de um desenvolvimento paralelo que a Canastra está realizando com o time de tecnologia da CERC ([00:07:00](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.loduedz2wxz6)). Thiago Caetano enfatizou que, no fluxo de cessão, a pré-seleção impede o envio de contratos não conciliados, o que torna o retorno imediato da CERC dispensável no primeiro momento ([00:09:21](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.3ok2unzgen8q)). Ana Lucia confirmou o entendimento de que a estrutura atual da Canastra permite operar com arquivos físicos focando apenas em contratos validados, e Thiago Caetano assegurou que essa lista de pré-seleção estará disponível diariamente às 9h30, otimizando o fluxo operacional da Creditas ([00:10:05](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.88p5n9tai1wg)).
  - **Relacionamento Técnico e Suporte da CERC**: Thiago Caetano relatou que a CERC descontinuou o grupo de suporte que mantinham no WhatsApp e centralizou o atendimento estritamente via abertura de chamados formais, o que reduziu a fluidez da comunicação e prejudicou o andamento dos desenvolvimentos conjuntos. Thiago Caetano atribuiu essa mudança ao fato de a equipe não ter aceitado um produto oferecido pela CERC cujo custo foi considerado absurdo ([00:12:16](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.o772ya8qyz5y)). Netto questionou se a CERC estava descumprindo o SLA normal de atendimento e informou que conversou com Lucas para tentar reverter a situação no ambiente paralelo. Thiago Caetano solicitou o apoio do time da Creditas para pressionar a CERC, visto que a integração da API depende crucialmente da entrega dos retornos efetivos por parte deles, e Fábio Margulies comprometeu-se a cobrar a priorização desse desenvolvimento ([00:13:37](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.w2exnr8i6510)).
  - **Migração para a IDT e Encerramento da Clique**: Fábio Margulies reportou que a Clique estendeu o prazo de encerramento de suas atividades de endosso e securitização, que seria em julho, para o final de agosto ([00:17:51](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.e0clz9f0ril2)). O plano de migração prevê o início dos testes práticos no dia 3 de agosto com os fundos Auto 10 ou Auto 11, mantendo apenas um deles ativo por cerca de dez dias para identificar a necessidade de ajustes antes de virar o segundo fundo. Os fundos Tempos 2 e Tempos 4 serão os últimos a serem tombados simultaneamente ([00:14:46](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.87wez95ff6f2)) ([00:18:40](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.xgdr1n5iz38p)). Fábio Margulies demonstrou otimismo com a mudança para o sistema da IDT, destacando que a eliminação da transferência de arquivos entre buckets mitigará o problema de CCBs ausentes no momento da cessão, centralizará a busca de contratos de múltiplos fundos incorporados em uma única tela amigável e viabilizará a automação futura de assinaturas ([00:15:52](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.qio7jw3qgxbn)). Thiago Caetano estendeu o prazo de tratamento do fluxo de assinaturas de CCI no Notion para 31 de agosto após Netto relembrar que a equipe assumiu o compromisso de englobar as assinaturas de CCI da IDT no mesmo escopo. Fábio Margulies pontuou que os contratos de Home Equity continuam sendo registrados na B3 e não passam pela IDT, mantendo as assinaturas de seus termos via Clique por enquanto ([00:21:50](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.2z68ndyshvke)). Thiago Caetano também mencionou que o envio anterior de links de tokens expirados ocorreu porque eles possuíam configuração de visualização única, e Fábio Margulies confirmou que a equipe de suporte já providenciou o reenvio ([00:17:51](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.e0clz9f0ril2)).
  - **Processos Internos e Conciliações Financeiras**: Thiago Caetano mencionou que o desenvolvimento para automatizar a conciliação de TEDs, atualmente realizada de forma manual, está em andamento sob a responsabilidade do time de tecnologia da Canastra, possuindo impacto estritamente interno na operação deles ([00:18:40](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.xgdr1n5iz38p)). No tópico sobre o controle de venda de ativos e a organização de tempos e movimentos das renegociações (Renegs), Thiago Caetano explicou que solicitou o auxílio de Rafael para orientar o time de renegociação na pré-seleção dos contratos ([00:19:39](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.g8y42un3vqw5)). O objetivo é impedir que propostas de renegociação ou baixas parciais sejam enviadas em D0 para contratos que se pretende ceder no mesmo dia, dado que a base de dados do estoque CERC/Hub reflete a visão de D-1 e a atualização imediata desconciliaria o título. Fábio Margulies concordou que a operação deve aguardar o intervalo de um dia para transacionar esses ativos renegociados e considerou o item esclarecido para avançar no Notion ([00:23:48](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.1sltg3felhs1)). Adicionalmente, Thiago Caetano informou que o alinhamento com bancos para a baixa de contratos e o controle do sobejo por título de garantia seguem sob a gestão interna da Canastra ([00:20:43](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.aa3ynqrspcxs)).
  - **Lançamento de Despesas e Acessos ao Hub**: Kaique Alves buscou atualizações sobre as pendências financeiras discutidas na semana anterior. Thiago Caetano garantiu que o time de processamento implementou a ferramenta de "de-para" em todas as despesas para mitigar erros de lançamento no fechamento corrente ([00:25:56](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.68iz43r63l8z)). Thiago Caetano pontuou que iniciou um alinhamento com Renata e com João Oba, do time de Kaique Alves, para revisar os critérios de lançamentos de baixa pós-venda com os quais não concordava totalmente. Kaique Alves solicitou apoio para liberar o acesso ao Hub para a equipe de garantias da Creditas, e Thiago Caetano confirmou que já encaminhou a demanda para análise técnica, indicando que o problema estava restrito a um usuário específico ([00:26:58](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.58x1ya3lnga5)).
  - **Priorização do Roadmap de Tecnologia**: Netto manifestou preocupação com o histórico de adiamentos na integração da API, ressaltando que o plano de automatização existe desde a estruturação do primeiro fundo, mas sempre acabou preterido por soluções paliativas em arquivos ([00:31:13](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.q2yzr4x0tl58)). Fábio Margulies, Ana Lucia e Elisa Basbaum De Souza Vieira asseguraram que o projeto está oficialmente priorizado no roadmap e que há profissionais dedicados exclusivamente ao tema ([00:32:15](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.64za1khy9bcy)). Fábio Margulies ponderou que a pressa sem a resolução das travas internas da Creditas apenas transferiria os problemas operacionais dos arquivos para a API, justificando o cuidado técnico atual ([00:33:04](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.uaeew9n083i0)).
  - **Apresentação do Cockpit e Métricas de Divergência da CERC**: Thiago Caetano apresentou a interface parcial do novo Cockpit Centralizado, desenvolvido em parceria com Otávio, cujo propósito é unificar visões de conciliação CERC, aquisições, liquidações, venda de ativos e renegociações. Os dados iniciais de teste focados no fundo Tempos 2 apontaram que, dos 185.000 contratos registrados na CERC, 82.000 constam no Hub da Canastra e somente 43.000 estão totalmente conciliados ([00:28:01](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.cftawig0cm9m)) ([00:34:04](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.9j51l24liep0)). Thiago Caetano e Rafael identificaram que o excedente de 100.000 contratos na CERC decorre majoritariamente de sessões antigas que foram ofertadas mas não acatadas ou finalizadas, permanecendo penduradas no registrador ([00:35:12](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.dra4rwy3htzv)). Ana Lucia indagou se a divergência poderia estar associada à transição da API da CERC para o modelo de comunicação assíncrona ocorrida há dois anos, onde o aceite da requisição não garantia a efetivação do registro. Thiago Caetano informou não possuir o contexto técnico completo sobre a mudança da API da CERC, mas avaliou que a discrepância está mais ligada ao histórico de incorporações de fundos passados ([00:36:15](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.6qes2blpyv1m)). Ele sugeriu criar filtros específicos no dashboard para separar "contratos elegíveis" de "contratos legados", visto que, isolando os ativos elegíveis, o índice de conciliação real atinge cerca de 90% ([00:37:29](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.axt88fkbzess)). No fundo Tempos 4, o cenário exibiu 8.000 contratos no Hub contra 157.000 na CERC, o que Thiago Caetano suspeita ser uma duplicidade gerada por erro da própria CERC durante a incorporação do Tempos 2. Ficou definido que a interface abrirá as divergências por categorias específicas, como contratos exclusivos de estoque, contratos exclusivos CERC, divergências em número de parcelas ou divergências nos códigos e valores de parcelas ([00:38:38](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.6w5k2npbdq4)). A aba de operações está integrada ao banco de dados, com atualizações programadas a cada meia hora, e a Canastra planeja incluir no médio prazo os motivos de recusa da CERC diretamente na tela ([00:39:38](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.acx71jcdajcw)). Thiago Caetano agendou para a segunda-feira subsequente o início dos testes práticos da aba de conciliação com Rafael e Alessandra para validar a acurácia dos relatórios gerados pelo Cockpit em comparação com o controle manual da Creditas ([00:40:59](https://docs.google.com/document/d/1SnzPe_3CwxbGA0LWs4Eoj2ygqLAfrdwgCHgQBhJ6mYQ/edit?ouid=108913238464406425154#heading=h.93zunxpcodiu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NEgbjA1Ve1PX8BgYY8y4DxIWOBABMgUIigIgABgDCA&detailid=detailed&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 24, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas - Transcrição**

### **00:00:00**

  

**Thiago Caetano:** times de de auditoria aqui,

**Kaique Alves:** Tá,

**Thiago Caetano:** tá?

**Kaique Alves:** eu vou colocar o Fábio e a Maria também aqui do nosso lado,

**Thiago Caetano:** Perfeito.

**Kaique Alves:** tá?

**Thiago Caetano:** Maravilha.

**Kaique Alves:** Que que o Fábio é o time que ajuda a gente, né, a pegar essas documentações e e aí vejo se tem mais alguém aqui para pôr

**Thiago Caetano:** Cara,

  
  

### **00:00:15**

  

**Kaique Alves:** também.

**Thiago Caetano:** e e sobre isso, eu acho que vocês conseguem muito ajudar a gente também com essas informações. Por qu, Taka Caik? Vou dar um exemplo de Tempos dois. Tem 15 fundos incorporados em Tempos 2 e o Tempos 2 ele chegou pra gente em novembro.

**Kaique Alves:** Угу.

**Thiago Caetano:** Tem algumas informações que que cara se perde nessas transferências de administrador e incorporações de fundo. A auditoria pede, por exemplo, um extrato do Alorra 1. Aí vai ver quem que era o ADM antigo do Alorra 1, tem que tentar entrar em contato. A liga lá na DM antiga, ninguém sabe que conta que é essa do fundo, entendeu? Eh, e às vezes vocês têm um contato mais próximo com os ADMs que eram desses fundos e e consiga ajudar a gente a pegar essas informações

**Kaique Alves:** Tá,

**Aurelio Saraiva:** Tur

**Kaique Alves:** cara,

**Thiago Caetano:** também.

**Kaique Alves:** e eu concordo super, a gente consegue ajudar, mas aí mais uma vez, culpa tá sendo repetitiva, mas tipo, eh, vocês precisam ter processos que quando aconteça uma transferência, essas titularidades elas sejam trocadas. Porque relativamente simples fazer isso.

**Thiago Caetano:** Não. Mas meu ponto

  
  

### **00:01:22**

  

**Maíra Pincerato:** Esse processo ele existe, desculpa até te cortar, Thaago, assim, esses processos ele existem, Cik, mas a grande dificuldade que a gente teve com algumas dessas transferências foi a falta de visibilidade de todas as contas

**Kaique Alves:** He.

**Thiago Caetano:** Galera,

**Maíra Pincerato:** durante os processos. Todas que a gente tinha visibilidade a gente tratou, só que acontece eh tem algumas contas que elas foram encerradas ao longo do período. Enfim, aconteceram eventos nos antigos administradores que quando chegou aqui a gente não teve ciência. Então, para o que a gente enxerga, o que a gente pede no momento da transferência, tudo foi feito, tudo foi tratado. Só que começa a aparecer nesses momentos de auditoria coisas que foram anteriores e que no momento da transferência teve

**Kaique Alves:** Ja.

**Maíra Pincerato:** falha de comunicação de quando o fundo veio. Então, a gente não tinha como, a gente não tinha o conhecimento e por isso que fica nesse, nesse impasse, entende?

**Kaique Alves:** Tá, entendo, entendo. Sem problema nenhum. Acho que não. Aqui a ideia também não é apontar, mas eh essas contas correntes, elas estão registradas no balancete, tanto é por isso que o auditor viu, tá?

  
  

### **00:02:23**

  

**Kaique Alves:** Então é é justamente isso. Eu acho que vocês revendo o processo, eh, mesmo que putz, já existe, eu acho que ajudaria bastante, tá?

**Maíra Pincerato:** Não, tudo bem. Eu acho que é sempre válido. Acho que a gente sempre pode melhorar o processo, mas eu acho que o te falando um pouco sobre o que aconteceu nessas transferências, as mais recentes, pelo menos, foi o que aconteceu. A gente viu de perto, a gente acabou tendo um timing curto e o que chegou de informação a gente tratou. Talvez alguma coisa nesse sentido tenha se perdido.

**Kaique Alves:** Beleza,

**Maíra Pincerato:** Tá,

**Kaique Alves:** eu vou criar o grupo, posso incluo você também?

**Maíra Pincerato:** por favor. Eu cheguei atrasada na reunião, desculpa.

**Kaique Alves:** Ah, tá bom. Beleza. Eu acho que dos pontos ponto crítico aqui o que a gente tem são só esses pontos, tá, Maria?

**Maria Cazorla:** Ok, perfeito.

**Thiago Caetano:** Boa. Eh, cara, eu tenho eu tenho tenho dois pontos aqui. Um, eu queria passar pela apresentação do cockpit ali, ô Margulhos, eu já passei com Macedo, Cabi, eles deram alguns pitacos, a gente fiz, a gente fez alguns ajustes do nosso lado, queria mostrar para vocês.

  
  

### **00:03:36**

  

**Thiago Caetano:** E outro é eh passar pelo Notion ali, ponto a ponto, a gente ver em que pack tá, como que tá o desenvolvimento, etc. Eh, não sei como que você quer, como que você quer fazer aqui se a gente passa primeiro pelo motion, acho que é melhor,

**Fabio Margulies:** Eu vou passar pelo Notion porque o cockpit acho que é bem específico

**Thiago Caetano:** né?

**Fabio Margulies:** aqui.

**Thiago Caetano:** Boa. A gente libera o a turma aí também.

**Fabio Margulies:** Isso.

**Thiago Caetano:** Você você vai compartilhar a tela então ou você quer que eu compartilhe aqui?

**Fabio Margulies:** Compartilha aí. Eu não, eu não tô com acesso, na verdade. Eu deu deu erro aqui no meu. Acho que veio o compartilhamento pcom e o meu écom.br.

**Thiago Caetano:** Beleza.

**Fabio Margulies:** Sei lá. Aí deu confusão.

**Thiago Caetano:** Me avisem enquanto vocês estiverem vendo aí, turma. M.

**Fabio Margulies:** Vamos ver então.

**Thiago Caetano:** Boa. Eh, aqui ordenei por status, tá? Então, acho que do que tá concluído, todos a gente já passou no último call, né? Eh, então acho que vale a gente começar aqui do que ainda tá em andamento.

  
  

### **00:04:43**

  

**Thiago Caetano:** Tem alguns tarefas que entre todas as partes e outros canasta, outros creditas. Eh, vou passando ponto a ponto aqui, tá boa. Desenvolvimento de rotas AP, acho que é o tema principal aqui, né, Margus? Eu acho que é onde a gente vai gastar mais tempo aqui na discussão. Queria ver com vocês aí. Eu acho que eh

**Fabio Margulies:** A gente a gente tá aprofundando aqui, tá? Eu já tava falando com a Érica, 31 de agosto, assim, não não é uma data que a gente consegue, tem várias vários pontos que a gente precisa resolver internamente e a gente só consegue seguir com API depois de tem do tem pelo menos dois pontos mandatórios aqui. Um é ter o estoque eh em tempo real da CERC e o outro eh a gente tá entendendo que o tombamento para IDT, tá? Eh, porque a gente precisa ter a informação da CCB dentro do credor, correto para fazer isso, que é um problema que a gente tem hoje com a click, que às vezes faz a sessão e aquela CCB não tá no bucket, certo? Então,

**Thiago Caetano:** Sim.

**Fabio Margulies:** a gente precisa primeiro tombar e DT.

  
  

### **00:05:54**

  

**Fabio Margulies:** Eh, mas algumas outras coisas a gente já vai começar a endereçar, mas a gente vai ter um prazo um pouco mais concreto na semana que vem.

**Thiago Caetano:** Boa. Você quer colocar algum aqui já ou deixa?

**Fabio Margulies:** É que a gente não tem a data

**Thiago Caetano:** Beleza,

**Ana Lucia:** A gente volta com vocês semana que vem.

**Fabio Margulies:** ainda.

**Thiago Caetano:** beleza. Eh, eu tenho um ponto, Margulhos, você disse estoque certo em tempo real. O que você quis dizer com isso?

**Fabio Margulies:** É, a gente a gente vai precisar ter a visão que que qual que é o ponto? A gente não consegue vai senão vai dar vai dar muito problema para mandar por API.

**Thiago Caetano:** Perdão.

**Fabio Margulies:** Eu tenho que saber se aquele contrato tá corretamente conciliado na CERC, porque senão eu vou começar a mandar contrato, ah, ele não vai estar conciliado no CERC, vai dar erro. Ou a gente vai tudo por arquivo, vai resolvendo na mão e eu consigo controlar. Se eu passo a não poder mais controlar na mão esses pontos, eu preciso ter os dados mais eh corretos, senão começa a sobrecarregar time de tecnologia e aí o processo não vai andar. Hoje a gente se garante aqui, se vira

  
  

### **00:07:00**

  

**Thiago Caetano:** Perfeito. E você espera receber esse estoque de que maneira? Ou ou ou seria mais no cockpit ali onde você vai entrar cedo e baixar os ativos conciliados? Eu não, não entendi.

**Aurelio Saraiva:** Ô, Thaago, eh, na assim nas conversas que a Okay. anterior ali, né? Eh, a canastra iria desenvolver uma sincronização, alguma forma de enviar eventos pra gente, tá? Eh, pra gente consumir para garantir que tava tudo sincronizado, ou seja, que tava tava registrado corretamente na canastra e que também a CERC

**Thiago Caetano:** S

**Aurelio Saraiva:** deu OK, dizendo que tava tudo OK também, tá? Então assim, eh, a ponte seria vocês aí mandando esses revendos pra gente.

**Thiago Caetano:** perfeito. Mas, mas são dois processos separados aqui, eu entendo um é o envio do estoque com os títulos conciliados, que isso já tá pronto, a gente só não abriu para vocês ainda que eu vou apresentar. O outro é no envio da requisição qual é o retorno da CERC. E isso a gente só vai ter isso quando a gente tombar pro sistema novo, que é quando a gente finalizar a integração para PI. Você não vai enviar um kinab ali no hubornar se se aquele título tá conciliado ou não na CC, tá?

  
  

### **00:08:16**

  

**Thiago Caetano:** Então são são dois processos paralelos que o objetivo é o mesmo,

**Aurelio Saraiva:** Tá, mas a gente mas a a o evento que a gente vai receber canasta atualmente

**Thiago Caetano:** né?

**Aurelio Saraiva:** eh é 100% de garantia que foi sincronizado já, que tá tudo certo na CERC,

**Thiago Caetano:** Você diz como que roda hoje o fluxo? Não

**Aurelio Saraiva:** não? Assim,

**Thiago Caetano:** entendi.

**Aurelio Saraiva:** se a gente receber um evento, por exemplo, eu vou fazer baixa de uma de uma parcela, tá?

**Thiago Caetano:** Uhum.

**Aurelio Saraiva:** ou conciliação de estoque, eh, eu vou receber 100% de garantia que ela foi dado baixa no estoque na registrada na CERC. Eh, a partir do momento que eu chamo a IPI de vocês de conciliação ou ou isso vai ser de forma síncrona, eu vou ter que receber isso via

**Thiago Caetano:** Hoje ainda não, tá? É esse esse ponto aqui, ó.

**Aurelio Saraiva:** evento.

**Thiago Caetano:** desenvolvimento dos status mais retorno dos extros da sessão em tela e em API aqui, tá? Canastra Cerk é um desenvolvimento que a gente tem que ter com eles de conseguir enviar esses retornos para vocês na PI, tá?

  
  

### **00:09:21**

  

**Thiago Caetano:** Ol,

**Aurelio Saraiva:** Tá beleza? Então, ainda tá pendente esse aí.

**Thiago Caetano:** mas mas

**Aurelio Saraiva:** Então, é esse que eu é esse ponto que o Margol comentou, tá? Eh,

**Thiago Caetano:** tá, mas isso tá avançando aqui do nosso lado,

**Aurelio Saraiva:** uma dependência nossa,

**Thiago Caetano:** tá? O time já tá desenvolvendo, etc. já tá em contato com o time de tec,

**Aurelio Saraiva:** tá?

**Thiago Caetano:** ele dá certo. Mas retomando, eu acho que pro processo de sessão, né, existe a pré-seleção dos contratos, que isso já estaria pronto aqui do nosso lado. Você não vai requisitar ceder um contrato que não esteja conciliado,

**Aurelio Saraiva:** Угуm.

**Thiago Caetano:** entendeu? Então, de primeiro momento, você não precisaria desse retorno da cerc, tá? Mas eu acho que

**Fabio Margulies:** Eh Pra sessão não prec sessão não precisaria do retorno da certo.

**Thiago Caetano:** aqui

**Fabio Margulies:** Pra sessão precisa só de fato saber se ele tá conciliado e eu posso fazer a sessão. Então esse consumo,

**Thiago Caetano:** é isso,

  
  

### **00:10:05**

  

**Fabio Margulies:** esse consumo é mandatório paraa gente para conseguir

**Thiago Caetano:** é isso. Mas mas é é o que eu falei, Fábio, são dois processos apartados, né? Um, um é a gente enviar o estoque ativos conciliados e vocês montarem os a a partir deles, que é como a gente faz hoje, basicamente, só que vocês que montam eh eh quais são os contratos conciliados. Outro é vocês requisitarem na PI e ela te retornar se o contrato tá conciliado ou não, tá?

**Ana Lucia:** Thaago, só para ver se eu entendi o que você tá trazendo aqui, esse primeiro passo tá pronto. É isso? Tipo, mesmo com os arquivos físicos hoje, a gente já conseguiria usar a estrutura de vocês para trazer só os contratos que já estejam registrados corretamente, que a gente pode trabalhar em cima deles,

**Thiago Caetano:** Perfeito.

**Ana Lucia:** tá?

**Thiago Caetano:** Como é,

**Ana Lucia:** M.

**Thiago Caetano:** como é que acontece hoje, tá, Ana? Eh, a gente enviou a carteira da CERC e o estoque do Hub pro time de sessão lá da Bia da Alessandro. eles que fazem a conciliação script que vocês têm aí interno e aí demora esse processo até você ter essa seleção de arquivos, tá? Mas a gente já tá fazendo do nosso lado.

  
  

### **00:11:16**

  

**Thiago Caetano:** Eh, igual eu falei, vai ser o próximo que eu vou apresentar aqui, mas essa pré-seleção já vai tá pronta 9:30 da manhã, entendeu? Já vai adiantar muito o processo aí do lado de vocês. Mas assim, novamente é um processo apartado de integração de API aqui, tá? Não, acho que um impactou o outro

**Ana Lucia:** Entendi.

**Thiago Caetano:** aqui.

**Ana Lucia:** Mas isso ainda tá em desenvolvimento do lado de vocês. Você vai trazer uma linha aqui ou isso tá pronto e seria mais a gente implementar o processo em conjunto?

**Thiago Caetano:** Tá pronto. Eh, eu ia apresentar aqui

**Ana Lucia:** Ah, desculpa,

**Thiago Caetano:** depois.

**Fabio Margulies:** Mas aí tá mais para consulta. Eu acho que a gente vai ter que de alguma forma conseguir consumir essa informação que não seja por arquivo,

**Ana Lucia:** atrapalhei.

**Fabio Margulies:** né?

**Thiago Caetano:** É, é isso, tá, Fábio. O cockpit era uma das das soluções de curto prazo aqui, né?

**Fabio Margulies:** Isso.

**Thiago Caetano:** Então vai ser consumo, baixando o arquivo e fazendo.

**Aurelio Saraiva:** Угуm.

**Thiago Caetano:** A ideia é que quando a gente integra faça tudo via API.

  
  

### **00:12:16**

  

**Ana Lucia:** E a API,

**Thiago Caetano:** É.

**Ana Lucia:** é, na API, eu imagino então que a gente vai ter como um retorno qualquer falha que tem algum problema, seja com a SERC ou em alguma questão interna, vocês vão devolver pela própria PI pra gente,

**Thiago Caetano:** Isso aí.

**Ana Lucia:** tá bom?

**Thiago Caetano:** Boa. Eh, algo mais? Posso passar aqui pro próximo ponto? Boa. Eh, esse aqui, Margulhos, eu falei com o Bruno semana passada, essa semana, perdão, cara. Eu vou, acho que eu vou precisar da ajuda de vocês aqui para cobrar a turma lá, tá? Eu não sei como que tá funcionando o atendimento com vocês aí, mas eles descontinuaram o nosso grupo no WhatsApp, então até excluíram o grupo, tá? A gente não tem mais contato próximo igual a gente tinha duas semanas atrás. podia ligar pro pessoal lá, eles atendiam a qualquer momento, tudo via chamado Cerk. Eh, então tá não tá tão fluida a comunicação com eles e a resposta e desenvolvimento também eu não acho que vai ser. E eu acho que isso é muito daquele produto que eles ofereceram pra gente, que a gente não quis não quis aceitar, né?

  
  

### **00:13:37**

  

**Thiago Caetano:** Porque o preço era

**Fabio Margulies:** Eh, a gente vai,

**Thiago Caetano:** absurdo.

**Fabio Margulies:** o Rafa disse que ia ia falar com o Bruno lá também, tá? para para ser tem alguns abertos lá,

**Thiago Caetano:** Então,

**netto:** O o Gon

**Fabio Margulies:** né, para resolver, né? Esse é um deles,

**netto:** é,

**Thiago Caetano:** eu

**netto:** não tem isso.

**Fabio Margulies:** né?

**netto:** Gão, eu falei com o Lucas, tá? Eh, ele ele ia puxar essa conversa lá. Eh, só só só para eu ter clareza, hoje eles voltaram para um SLA normal ou eles sequer estão atendendo no SLA normal?

**Thiago Caetano:** descontinuaram o grupo, tá, Net? Eu não sei se era a ideia ali, mas é só chamado via certo, cara. SLA normal. E antes a gente tinha um SLA normal, mais tinha o grupo, né? Agora nenhum grupo a gente tem mais.

**netto:** Entendi. Tá bom. Mas eu te puxo aí no no paralelo, tá? Eu eu tinha falado com o Lucas isso

**Thiago Caetano:** Boa.

**netto:** aí.

**Thiago Caetano:** Bom demais. Eh, e aí, Margos, minha ajuda aqui seria, cara, eh, se, se a gente vai integrar a VIPI com eles, a gente precisa desses retornos efetivos.

  
  

### **00:14:46**

  

**netto:** Да.

**Thiago Caetano:** Eu acho que eles precisam entender e priorizar esse lado da do lado deles, esse desenvolvimento, tá?

**Fabio Margulies:** Sim,

**Thiago Caetano:** Boa,

**Fabio Margulies:** mas a gente vai cobrar lá também, tá? Var o saco deles

**Thiago Caetano:** boa.

**Fabio Margulies:** lá.

**Thiago Caetano:** Migração, fluxo de controle de CCBs. Entendo que eh semana que vem a gente já deve começar os testes aí com a 10 e auto 11, né? De acordo com o qual que a gente teve

**Fabio Margulies:** Isso.

**Thiago Caetano:** agora.

**Fabio Margulies:** A a gente vai ver se pro dia 3 a gente consegue fazer a virada já para começar pelo menos o auto 10 ou 11, um dos dois, eh, para ficar uns 10 dias rodando paraa gente ver se não aparece nenhum ajuste. Tem que fazer, mas a princípio tá tudo caminhando bem. Aí é e ou 11, a gente decide, talvez seja mais prudente começar com um dos dois e depois virar o outro.

**Thiago Caetano:** Beleza.

**Fabio Margulies:** E tempos dois e quatro são os últimos que a gente tem que tombar os dois quatro e endo mesmo

**Thiago Caetano:** Beleza. E e sua visão que tava mais próximo,

  
  

### **00:15:52**

  

**Fabio Margulies:** tempo.

**Thiago Caetano:** eu confesso que não tava muito próximo desse processo. Eh, você acha que vai melhorar o fluxo? Você tá confiante e otimista?

**Fabio Margulies:** Vai deve melhorar sim. Tá. Primeiro porque não tem aquela questão de transferência entre os buckets, o que acelera. Então, no momento que você assina,

**Aurelio Saraiva:** Yeah.

**Fabio Margulies:** ele já transfere automaticamente os contratos. Eh, não ter essa necessidade de ficar transacionando os arquivos entre os buckets também garante que a gente não vai ter aquele problema de fazer uma sessão e a CCD não aparecer, desde que talvez o único lugar que possa dar um problema é no onboarding desse contrato a primeira vez que ele entra. Mas eu entendo que isso aí não deve dar problema, eh, que isso aí pediria já para sair DSD. Então, toda vez que ele sair da CD já garante que tá tudo no mesmo no mesmo balde lá. Eles estão chamando lá de piscinão, na mesma piscina. Então, eh eh os contratos estariam todos lá e depois a possibilidade de automatizar as assinaturas, tá?

**Thiago Caetano:** Tá.

**Fabio Margulies:** Ninguém fica perdendo tempo com isso,

**Thiago Caetano:** É,

  
  

### **00:17:02**

  

**Fabio Margulies:** tá? Então,

**Thiago Caetano:** cara,

**Fabio Margulies:** aparentemente,

**Thiago Caetano:** isso aí é ser bom.

**Fabio Margulies:** e e a e a e você tava vendo hoje lá o a tela, né, de controle para ficar eh é muito mais fácil para você conseguir fazer procura de CCB, de termo de sessão, é muito mais amigável,

**Thiago Caetano:** Uhum.

**Fabio Margulies:** muito melhor do que aquilo que a gente tem na Clique hoje,

**Thiago Caetano:** Eh, e eu acho que consolidando agora todos os contrastes,

**Fabio Margulies:** tá?

**Thiago Caetano:** todos os fundos incorporados, vai ajudar muito a gente aqui também, tá? Tipo, por exemplo, questão de auditoria, cara, eles pedem um termo de sessão X, aí você tem que sair procurando em todos os 20 fundos incorporados do tempos 2 para ver se acha. Acho que vai.

**Fabio Margulies:** Não,

**Thiago Caetano:** Tá.

**Fabio Margulies:** você vai ser um vai ser o único lugar como você vai entrar com o seu acesso que vai te permitir ver X

**Thiago Caetano:** Exato.

**Fabio Margulies:** fundos, né? Então você lá 1 2 3 4 5 6 sabe, você vai conseguir ver todos em uma única busca que você vai ter acesso a todos eles.

  
  

### **00:17:51**

  

**Thiago Caetano:** Entendi. Não preciso ir bucket a bucket ali porque não

**Fabio Margulies:** E não, você não precisa ficar trocando de bucket. Esse esse é o grande ponto e,

**Thiago Caetano:** é

**Fabio Margulies:** óbvio, vão ter outras melhorias que a gente vai fazer depois. A gente vai migrar ali com o o que a gente precisa para o dia a dia acontecer. Depois vão ter algumas melhorias que a gente pode ir pedindo,

**Thiago Caetano:** perfeito.

**Fabio Margulies:** tá?

**Thiago Caetano:** Vou vou aproveitar esse tema. Eu sei que a gente tinha enviado para você o link dos tokens dos autos um ao e que você tinha falado que tinha inspirado. O pessoal te

**Fabio Margulies:** Eles eles tá eles mandaram e-mail que estavam pegando e já iam enviar,

**Thiago Caetano:** reenviou?

**Fabio Margulies:** tá? Então ele tá ingressando. Eu acho que alguém clicou no link de visualização única e aí quando a gente foi olhar aqui já não dá mais.

**Thiago Caetano:** Pode ter sido eu, tá? pode ter sido eu. Eu devo ter clicado para ver se tava funcionando.

**Fabio Margulies:** Ah,

**Thiago Caetano:** Eu não sabia que era visualização, mas boa.

  
  

### **00:18:40**

  

**Thiago Caetano:** Eh, beleza. Tá super claro aqui para mim. Eu acho que de prazo aqui tá. Eh, ô, Fábio, eh, a Clique não ia encerrar em

**Fabio Margulies:** é,

**Thiago Caetano:** julho para final de

**Fabio Margulies:** mas a gente conversou com eles e conseguiu uma postergação.

**Thiago Caetano:** agosto,

**Fabio Margulies:** É.

**Thiago Caetano:** tá? Então, então esse aqui vai ser bem rápido, né? Esse teste aqui deve ser uma semana e na outra já deve começar os outros fundos,

**Fabio Margulies:** Isso não pode colocar 31

**Thiago Caetano:** tá? Deixar dia três aqui mesmo.

**Fabio Margulies:** de agosto porque a migração vai ser dia total vai ser dia 31.

**Thiago Caetano:** Eu

**Fabio Margulies:** A gente tomba tudo, mas a gente começa a migração. uma ideia no dia 3 o início.

**Thiago Caetano:** vou deixar aqui para deixar no radar, tá?

**Fabio Margulies:** Tá bom. Tá

**Thiago Caetano:** Aí no dia 3 a gente atualiza.

**Fabio Margulies:** bom.

**Thiago Caetano:** Eh, isso aqui tá do nosso lado, tá? Tá em desenvolvimento também. Eu acho que não tem ninguém do norte de tecnologia aqui para dar mais detalhe, mas é que hoje a gente faz conciliação de TED manual e aí seria automático.

  
  

### **00:19:39**

  

**Thiago Caetano:** Acho que é processo muito mais interno que impacta muito menos vocês aí, impacta mais a gente do operacional aqui e tal.

**Fabio Margulies:** Tá, esse esse o de baixo de organizar o tempo e movimentos dos envios das renegções, a gente tá fazendo isso,

**Thiago Caetano:** Eh,

**Fabio Margulies:** vai fazer isso na mão nesse começo, mas a ideia é a gente eh também resolver essa questão eh para quando for fazer via API também, tá? A gente conseguir enviar as Venegres via API, mas só enviar depois de garantir que tá tudo conciliado, né?

**Thiago Caetano:** eu pedi até um help pro Rafael para ele ajudar o time de Reneg nessa pré-seleção dos contratos.

**Fabio Margulies:** Eh,

**Thiago Caetano:** que vão reenviar Reneg, tá? Porque hoje eu sei que vocês recebem e já

**Fabio Margulies:** isso, isso. Então, o pessoal vai vai se atentar para não mandar aquilo que não vai dar para ser conciliado,

**Thiago Caetano:** disparam.

**Fabio Margulies:** eh, e fazer o trabalho anterior para garantir que no momento que invja conciliado. Então, mas esse é um ponto que a gente vai ter que eh organizar direitinho no momento que a gente for fazer se conectar para o API, tá?

**Thiago Caetano:** Tá, mas assim, eu acho que os dois ajuda aqui, tá?

  
  

### **00:20:43**

  

**Thiago Caetano:** Tanto, perdão, gente, tanto atualmente em em organizar esse envio quanto posteriormente quando for migar, tá, Fábio? Porque impacta muito a sessão de vocês aí,

**Fabio Margulies:** Sim,

**Thiago Caetano:** ter um volume muito alto de contrato sem sem Reneg aqui, pô.

**Fabio Margulies:** sim.

**Thiago Caetano:** Boa alinhar combank, abaixa os contratos CC.

**Fabio Margulies:** Isso o Rafa já tá fazendo, né?

**Thiago Caetano:** Isso aqui é impacta muita gente aqui na hora de registrar os contratos, né, quando a gente faz uma sessão sem CERC. Acho que

**Fabio Margulies:** Isso, isso. Mas isso, isso, isso já tá alinhado,

**Thiago Caetano:** isso

**Fabio Margulies:** que tem que dar aquele aceite, né? Faltou que era aquele ponto que e o rastro tá tocando. Eu não sei se se já finalizou, se já resolveu aí, não

**Thiago Caetano:** tá controle do sobejo por título de garantia tá

**Fabio Margulies:** sei.

**Thiago Caetano:** com a gente aqui também. Eh, boa. Tombamento orquestrator. Esse aqui é é o final de todos, né? A gente vai ter que mudar essas datas aqui, eu acho.

  
  

### **00:21:50**

  

**Fabio Margulies:** Sim.

**Thiago Caetano:** Fluxo automados de assinatura CCI. Teve teve alguma conversa com a IDT sobre esses pontos aqui? Ô, Fábio?

**Fabio Margulies:** assinatura de CCI. Por que de CCI?

**Thiago Caetano:** É porque hoje a gente sobe o termo CCI na mão. Tudo que é fluxo de home a gente sobe na Não vai

**Fabio Margulies:** Mas aí, mas home, home passa nada por IDtão.

**Thiago Caetano:** passar. Vai assinar por onde? ครับ

**Aurelio Saraiva:** Yeah.

**Fabio Margulies:** Mas é que é que o que faz de assinat o Click, ela não encerra o produto de assinatura, é só o de endosso, o de securitização.

**Thiago Caetano:** Para mim era tudo, tá?

**Fabio Margulies:** Não, não,

**Thiago Caetano:** Não, mas mas anyway,

**Fabio Margulies:** não,

**Thiago Caetano:** eu acho que é uma dor nossa aqui, por isso que a Tesc tá com a gente. Vou até estender esse prazo

**Fabio Margulies:** ah, não. Isso aí eu não tava nem olhando porque assim,

**Thiago Caetano:** aqui,

**Fabio Margulies:** IDT é só auto e consignado, que é o aquilo que tem que ser endossado, porque o o o de home o registro é feito em B3, né?

  
  

### **00:22:52**

  

**Fabio Margulies:** É diferente esse aí. Depois a gente pode

**Thiago Caetano:** tá?

**netto:** Eh, Gainon, eu acho que a gente assumiu,

**Fabio Margulies:** falar.

**netto:** viu? Eu me lembro desse ponto aí. A gente assumiu, eh, que dado que tava autorizando para IDT, vamos englobar a assinatura da CCI lá.

**Thiago Caetano:** É, eu lembro, eu lembro do do Dani falar isso,

**netto:** Então,

**Thiago Caetano:** que ia ter uma conversa inicial com ele, se era possível ou não, né? primeiro CCI e

**Fabio Margulies:** Mas depois a gente olha, não tem, não tem problema. Depois,

**Thiago Caetano:** depois

**Fabio Margulies:** depois a gente olha e vê o que que dá,

**netto:** sim.

**Fabio Margulies:** o que que dá para fazer. Por isso eu nem acabei nem nem falando nada sobre esse tema,

**Thiago Caetano:** é não,

**Fabio Margulies:** mas a gente olha,

**Thiago Caetano:** eu eu ganhei o prazo aqui que tava 30 de julho para semana que vem, eu joguei para para 31 de agosto.

**Fabio Margulies:** ó.

**Thiago Caetano:** Fluxo envio pra guarda dos L de forma centralizada. Entendo que isso aqui tá ongoing, né?

  
  

### **00:23:48**

  

**Thiago Caetano:** Guarda do SL for centralizada. Cara, isso aqui com certeza tá um gol.

**Fabio Margulies:** Gão, esse último aqui, criar controle de venda de ativos da renegoci, esse aqui que é o que tá na minha dúvida. Não tá claro para mim.

**Thiago Caetano:** Eu acho que tá muito lincado com tempos e movimentos das RENGs, tá? Mas principalmente, Fábio, eh, tem muita tinha, né, hoje a gente melhorou muito o fluxo, mas em sessões de venda de ativo, se você envia uma RENG, uma baixa parcial, etc., pro contrato em D zero, ele já vai est desconciliado, tá? Porque a gente estoque cerc hub, etc., a referência é de men1. Então, cara, você tá tentando ceder um contrato com a visão de ontem, mas se hoje você me enviar uma reneg dele e ela já tiver refletida, você não vai conseguir ceder desse cara. Então era onde a a o tempo movimento da renegociação impactava,

**Fabio Margulies:** Tá. Não, isso aí não deveria,

**Thiago Caetano:** tá?

**Fabio Margulies:** a gente não deveria fazer a sessão de nenhum contrato que tá eh sendo

**Thiago Caetano:** Renegociando no dia não não é nem sendo conciliado, tá?

  
  

### **00:24:55**

  

**Fabio Margulies:** conciliado.

**Thiago Caetano:** É que você enviou hoje a ordem, não quer dizer que você enviou no passado e tá pendente de conciliação, cara. Aí às vezes você enviou agora a Reneg, ela processou em 5 minutos, já refletiu no hub, já refletiu na CER e daqui você deveria Yeah.

**Fabio Margulies:** Mas você tem que esperar um dia. Ar um dia para fazer Não.

**Thiago Caetano:** Só no dia seguinte você desse cara, porque sua visão é do dia anterior,

**Fabio Margulies:** Tá,

**Thiago Caetano:** tá?

**Fabio Margulies:** tá bom. Tá beleza.

**Thiago Caetano:** Eh,

**Fabio Margulies:** Eu

**Thiago Caetano:** é a consequência de de alinhar o tempos e movimentos da Reneg aqui,

**Fabio Margulies:** vou. Tá. Não, beleza.

**Thiago Caetano:** tá?

**Fabio Margulies:** Tá bom. Eh, entendi porque eu eu t tava tava meio não tava certo do desse

**Thiago Caetano:** Mas eu eu acho que isso eu posso pôr em andamento,

**Fabio Margulies:** pontoadamente porque tá tá linkado com outro.

**Thiago Caetano:** né?

**Fabio Margulies:** Sim.

**Thiago Caetano:** Boa, boa. Acho que de notion é isso. Vocês tiverem mais algum ponto, senão eu vou pular aqui pro pro dashboard.

  
  

### **00:25:56**

  

**Fabio Margulies:** Tá, pode pular aí. Não sei, pessoal, quem quiser ficar, quem quem quem não quiser, se vocês quiserem ver o que que tem lá no das informações, mas bora lá.

**Thiago Caetano:** Boa.

**Kaique Alves:** Eh, mas para aproveitar o tempo aqui, eh, dos nossos de de aqui meus e da Maria,

**Fabio Margulies:** No.

**Kaique Alves:** teve alguma evolução em relação à semana passada? Senão, acho que tranquilo, acho que posso ir.

**Thiago Caetano:** Cara, eu acho que o Dani colocou concluído aqui semana passada, por isso que eu não passei por eles. Tá

**Kaique Alves:** Não, você, vocês passaram, tá?

**Thiago Caetano:** caí.

**Kaique Alves:** Eu só queria saber se teve alguma atualização, se se não teve, se a gente tá aguardando o próximo fechamento, é mais pr que a gente não perca

**Thiago Caetano:** Cara, eu tô da, se for de lançamento das despesas,

**Kaique Alves:** tempo.

**Thiago Caetano:** eu acompanhei com o time de processamento para ver se tá funcionando. E sim, eles estão usando o deparo em todas as despesas. Eu eu tô colocando minha mão no fogo para não ter lançamento errado esse mês aqui, tá?

**Kaique Alves:** Fechou aí.

**Thiago Caetano:** E e a gente a gente tem,

  
  

### **00:26:58**

  

**Kaique Alves:** Não, desculpa.

**Thiago Caetano:** perdão, só a gente entrou com um time de retomada lá com a Renata também, que tinha alguns lançamentos ali, né, que eu eu não tava concordando muito. E aí a gente tá em contato com o João Oba aí do seu time para ver, para revisar esses processos, tá? Mais de de baixa pós-venda ali de como que tava sendo feito os lançamentos. Mas mas é isso, tá?

**Kaique Alves:** fechado. Aí pedi uma ajuda também. Tem alguns times aqui da Creditas.

**Thiago Caetano:** Eu

**Kaique Alves:** que, enfim, mandam essas informações para vocês e eles não estavam conseguindo acessar. Aí depois se você conseguir eh ajudá-los lá, o time de garantias. Posso até pegar os nomes

**Thiago Caetano:** eu acho que eu sei quem que é.

**Kaique Alves:** aqui.

**Thiago Caetano:** Eu já já ele não tava conseguindo acessar ao hub. É isso.

**Kaique Alves:** Isso.

**Thiago Caetano:** Eu já já enviei pro pessoal aqui analisar, tá? Mas eu acho que era uma pessoa só,

**Kaique Alves:** Tá bom.

**Thiago Caetano:** o pessoal, o restante deu certo.

**Kaique Alves:** Tá bom. Fechada.

  
  

### **00:28:01**

  

**Thiago Caetano:** Fechou.

**Kaique Alves:** Fechou. Obrigado.

**Thiago Caetano:** Valeu. Boa. Vou voltar a compartilhar a tela aqui. Tão vendo?

**Fabio Margulies:** Sim.

**Aurelio Saraiva:** Yeah.

**Fabio Margulies:** M.

**netto:** No. perguntando. Sim.

**Fabio Margulies:** Assim,

**Thiago Caetano:** Se eu coloco para apresentar, eu não consigo ver vocês,

**Fabio Margulies:** tá dando para

**Thiago Caetano:** mas beleza.

**Fabio Margulies:** ver.

**Thiago Caetano:** Eh, cara, eh, reforçando aqui, né, a ideia a gente ter um cockpit centralizado ali com todas as operações, né? Hoje a gente tá, a gente tem uma entrega parcial desse, desse projeto que seria principalmente, eh, e aí me interromp aqui a hora que vocês acharem necessário, principalmente sobre conciliações CERC, tá? Hoje a gente tá aqui em cima, dá para ver meu mouse? Dá, né?

**Fabio Margulies:** Sim.

**Thiago Caetano:** A gente tá

**Fabio Margulies:** E será que ele caiu?

**netto:** Ой.

**Elisa Basbaum De Souza Vieira:** Parece que assim travou, né?

**netto:** Han

**Fabio Margulies:** Po, que eu tenho que sair em 5 minutos.

**netto:** Cara, pera aí, você precisa ver isso aí.

  
  

### **00:30:03**

  

**Fabio Margulies:** Se não, senão em último caso, me manda a apresentação e eu dou uma olhada.

**netto:** Vocês

**Fabio Margulies:** E aí, qual coisa na segunda-feira eu eu falo com ele.

**netto:** não estão Oi, Garão. Você viu que você caiu?

**Fabio Margulies:** Eu ganhei no link aqui.

**netto:** Reiniciou.

**Fabio Margulies:** Ah,

**netto:** Marguros vai ter que sair em 5

**Fabio Margulies:** mas depois depois me fala para ele me mandar apresentação,

**netto:** minutos.

**Fabio Margulies:** eu dou uma olhada e eu chamo ele na segunda, se for o

**netto:** Ah,

**Fabio Margulies:** caso,

**netto:** é bom. Volta aí, Gainão. Aí depois ele olha.

**Fabio Margulies:** tá? Aí depois a gente olha, depois eu eu vejo aqui com o pessoal também, eu compartilho com o pessoal também.

**netto:** Mas calma, só você vai ver.

**Fabio Margulies:** Eu não sei se quer vocês querem ver na Lu,

**netto:** Então a gente termina o call.

**Fabio Margulies:** Elis, Aurélio,

**netto:** Espero

**Fabio Margulies:** para entender essa parte aí do que que a gente tem de formação de Cic,

**Ana Lucia:** Eu já tô aqui,

**Fabio Margulies:** alguma coisa assim,

**Ana Lucia:** né? Acho eu acho que

**Elisa Basbaum De Souza Vieira:** Vamos ficar esperando se ele voltar.

  
  

### **00:31:13**

  

**Fabio Margulies:** tá? Beleza.

**netto:** que ele volte.

**Ana Lucia:** senão depois a gente vem outro B oportunidade aí.

**netto:** Ja.

**Elisa Basbaum De Souza Vieira:** Ah. Ah.

**netto:** você e isso quem tá usando é o nosso time para subsidiar informação para vocês,

**Fabio Margulies:** Eu

**netto:** certo? Vocês não tão usando ainda?

**Fabio Margulies:** não sei se o Rafa já começou a usar Neto na

**netto:** Ah,

**Fabio Margulies:** operação.

**netto:** tá. Eh,

**Fabio Margulies:** Eu sei que eu sei que o Rafa, eu sei que o Rafa viu já com Gainon,

**netto:** beleza.

**Fabio Margulies:** fizeram alguns pedidos, algumas modificações já foram feitas, mas eu não tinha visto

**netto:** Tá, tá. Não, a gente passa aqui com com a turma.

**Fabio Margulies:** ainda.

**netto:** Acho que é bom vocês terem visibilidade, até porque, cara, deu deu deu trabalho e e isso vai vai pavimentar o caminho pro que vai ser a integração, né?

**Fabio Margulies:** É assim, o primeiro passo as informações, você já tem, depois é só como a gente consome isso de um jeito

**netto:** É isso, é isso aí, isso aí. Ô, Margulhes,

**Fabio Margulies:** diferente

**netto:** eh, essa parte não ficou claro para mim, cara. A parte techi tá demorando um pouquinho mais, mas tá um track, né?

  
  

### **00:32:15**

  

**Fabio Margulies:** do quê? De data

**Ana Lucia:** Não, de data não.

**netto:** Não, não está fora do assim,

**Fabio Margulies:** não,

**netto:** deixa eu reformular. A gente tá atrasado em data, eh, mas está no roadmap do pessoal para fazer, né? Tipo assim,

**Fabio Margulies:** sim,

**netto:** não tá perdido

**Fabio Margulies:** sim. Por isso,

**netto:** não.

**Fabio Margulies:** por isso que temos aqui a Lu, a Elise e o Aurélio.

**netto:** Tá

**Ana Lucia:** Simples.

**netto:** bom.

**Fabio Margulies:** Mas tá, isso, isso está, isso está priorizado. Estamos estamos correr para ser o mais rápido possível,

**netto:** Tá,

**Fabio Margulies:** tá?

**netto:** o meu meu receio é, cara, a gente não pode deixar isso se perder, né? Tipo assim,

**Fabio Margulies:** Não,

**Ana Lucia:** Não vai,

**Fabio Margulies:** não,

**netto:** já teve tentativa,

**Ana Lucia:** não vai.

**Fabio Margulies:** não vai.

**Ana Lucia:** É prioridade pra gente também.

**netto:** tá bom?

**Ana Lucia:** Fica tranquilo,

**netto:** Fica tranquilo.

**Ana Lucia:** tá,

**netto:** Tá bom,

**Ana Lucia:** Net?

**Fabio Margulies:** Não, senão, senão Érica mata a gente aqui também,

**netto:** tá bom,

**Ana Lucia:** É, vi.

**netto:** tá bom,

**Fabio Margulies:** tá?

**netto:** cara.

  
  

### **00:33:04**

  

**netto:** É porque eu sei que é f\*\*\* assim, né? O roadmap ele concorre com várias áreas e e assim a gente também tem essa mesma dor. Não, não acho que é que é fácil, mas cara, a integração ela é um negócio que a gente quer fazer desde o primeiro fundo assim. Aí sempre foi, ah, não, vamos começar desse jeito, depois a gente ajusta e a gente nunca ajustou. Então,

**Fabio Margulies:** Não, não, mas mas tá tá priorizado. A gente vai a gente vai integrar.

**netto:** tá

**Fabio Margulies:** O ponto aqui é que tem algumas questões que a gente precisa resolver do nosso lado,

**netto:** no lado. Tá bom. Ah,

**Fabio Margulies:** senão, senão a gente só vai só só vai colocar o invés de ter problema com com os arquivos,

**netto:** beleza.

**Fabio Margulies:** vai ter problema com a API.

**netto:** Uhum. Uhum. Não, tranquilo.

**Fabio Margulies:** Que é

**netto:** Tá beleza.

**Fabio Margulies:** isso?

**netto:** Tá bom.

**Ana Lucia:** Mas isso é foco nosso e a gente tá dedicando pessoas pro tema, tá neto?

**Thiago Caetano:** Eu

**Ana Lucia:** Então,

**netto:** Tá bom,

**Fabio Margulies:** A gente já tem as pessoas,

**netto:** beleza.

**Fabio Margulies:** tá, que estarão dedicadas a

**netto:** Tá bom, tá bom.

**Fabio Margulies:** isso.

  
  

### **00:34:04**

  

**netto:** Beleza, vamos lá. Ares vai sair depois você manda para ele.

**Thiago Caetano:** eu voltei aqui,

**netto:** Agora que

**Fabio Margulies:** Vai,

**Thiago Caetano:** não sei se boa.

**Fabio Margulies:** vamos lá, vamos lá. Fico mais 5 minutos.

**netto:** acontece virar aqui só para vocês M.

**Thiago Caetano:** No.

**Aurelio Saraiva:** M.

**Thiago Caetano:** Perdão aí, turma. Bom que ele reiniciou com tudo aberto, mais rápido. Boa. Então, aqui eu vou vou falar de forma mais rápida, não vou entrar tanto no detalhe, tá? Mas, cara, vão vão ter várias abas aqui, né? De começo a gente tem uma de conciliação CERC e outra das operações, né? In aquisições, liquidações, venda de ativo, renegociações. Passando primeiro aqui pela aba de conciliação, a gente vai ter uma visão geral, né? E aí a gente, primeiro que eu entendo que é são os mais críticos, a gente começou pelos tempos. Hoje a gente tá importando só os arquivos do tempos como teste. Eh, e aí nessa aba geral você vai ter uma visão, cara, quantos contratos tem no fundo, eh, quantos desses estão conciliados, né?

  
  

### **00:35:12**

  

**Thiago Caetano:** Qual porcentagem? Eh,

**Fabio Margulies:** Угу.

**Thiago Caetano:** e da divergência a gente vai entrar no detalhe aqui. Eu acho que no próximo slide, cara. Não coloquei.

**Fabio Margulies:** É número real, Gin.

**Thiago Caetano:** É número real,

**Fabio Margulies:** Ah, então você tá falando que Tempos dois tem 185.000 contratos na CERC,

**Thiago Caetano:** tá?

**Fabio Margulies:** só 43.000 conciliados.

**Thiago Caetano:** Mas dos 185, 82.000 estão no hub. Conciliado, tá? Eh, e aí, cara, eu já entrei com o Rafa para falar desses números aqui. Desses quase mais de 100.000 contratos que estão só na CERC, muitos são de sessões que não foram acatadas, tá? Cara, a sessão aconteceu, a gente fez a oferta eh não chegou a finalizar. Logo, o contrato ficou pendurado lá na CERC, mas ele não existe mais no nosso sistema. Acho que alguém levantou a mão, mas eu não consigo ver vocês, tá, turma? Eu vou parar

**Ana Lucia:** É, é uma curiosidade essa questão eh desses casos com a SERC.

  
  

### **00:36:15**

  

**Ana Lucia:** Pode ter sido depois que eles mudaram a forma de comunicação para uma comunicação

**Thiago Caetano:** de

**Ana Lucia:** assíncrona? Porque eu lembro que tem que um uns dois anos que eles mudaram e aí antes mandava para eles e recebia resposta. Depois teve uma alteração na API deles que a gente começou a precisar mandar uma requisição, eles retornavam aceitei,

**Fabio Margulies:** Kom.

**Ana Lucia:** mas isso não queria dizer que realmente tinha eh rolado a transação do lado deles. E aí depois eles mandam uma de forma síncrona, um um retorno pra gente avisando, né? Olha, a transação realmente aconteceu ou não? Pode ter alguma relação? Não sei se vocês têm

**Thiago Caetano:** Eh, eu não tenho todo esse contexto, tá? Mas bom saber. Eu posso ver com alguém aqui do time de tecnologia se tem esse contexto, mas eu não acredito que seja isso não, tá? Eu acredito que aqui seja muito mais uma questão de incorporação em tempos dois. Tempos quatro, cara. Os números são bem mais gritantes aqui, mas tempos dois são sessões que podem ter sido sem CERC, que a gente não recebeu, né, a instrução de cancelar esses ativos, sessões que foram com CERC que não foram finalizadas.

  
  

### **00:37:29**

  

**Thiago Caetano:** Eh, cara, ativo registrado de de incorporação de outros fundos que não deveria ter sido registrado. Pode ter nes problemas aqui desses contratos que estão a mais aqui na CERC, tá? Mas assim, e aí Margulhos, eu entrei com o Rafa, falei: "Cara, mas eh eu particularmente não tinha essa visibilidade que era tão discrepante assim". Ele falou: "Não é porque do nosso lado a gente olha só para contratos elegíveis e aí dentre os elegíveis, vamos dizer que tem 44.000 aqui, tá Marguros? Então dentre os elegíveis, sem ser os contratos que vão morrer no tempos, 90% estaria conciliado, entendeu? Por isso que o número sempre foi menor do que a gente tá mostrando aqui. E aí eu falei para ele, falei: "Rafa, então para mim faz sentido a gente ter essa visão geral e ter uma visão elegíveis, que aí a gente vai saber um número mais real aqui do que vai impactar na no no dia a dia de operações de vocês aí ou não?" Tá?

**Fabio Margulies:** Tá. Não. Beleza, mas depois a gente passa por tudo aqui, ver se não tem nada perdido

**Thiago Caetano:** Não, com certeza, cara.

  
  

### **00:38:38**

  

**Thiago Caetano:** Tempos 4, eu já comecei a olhar aqui, é bizarro isso aqui, tá? Tem 8.000 contratos no fundo e 157.000 na CERC. Isso aqui pode ter sido um erro da CERC de, não sei, às vezes na incorporação do Tempo, Tempes 2, jogou também pro Temps 4, tá registrado, duplicado. Pode ser.

**Fabio Margulies:** Tá.

**Thiago Caetano:** Então esse número aqui é muito muito bizarro. Temos três,

**Fabio Margulies:** Depois, depois a gente olha esses 185 mais 157 aí,

**Thiago Caetano:** tá?

**Fabio Margulies:** tá

**Thiago Caetano:** Boa. E aí,

**Fabio Margulies:** bom?

**Thiago Caetano:** sobre os desconciliados, né? A gente separou tanto por, cara, eu não tá aqui, tá? A gente separou, cara, quais contratos estão só no estoque, ou seja, que estão sem registro, né? Só no hub. Quais contratos estão na CERC? Só na CERC. Eh, divergência entre parcela e valor, número de parcela e valor, divergência somente nos códigos da parcela, divergência somente no valor das parcelas.

  
  

### **00:39:38**

  

**Thiago Caetano:** Então, a gente fez toda essa abertura aqui para já ter os arquivos conciliados, consolidados para pra gente poder consumir e atuar em cima aqui e entender a divergência, tá? Eh, e aí, cara, nessa aba de exportação, vocês vão conseguir baixar tanto os contratos conciliados, que é o que vai mais impactar vocês agora de curto prazo, tá, Fábio? Que é o que eu falei, cara, essa conciliação ela vai tá pronta entre 9 e 9:30 da manhã. Vocês vão entrar aqui, vai vir na aba de exportação e vai baixar os relatórios que estão conciliados. Então isso aqui já vai adiantar todo aquele processo de ficar pegando arquivo e conciliando que vocês já fazem aí, tá? Eh,

**Fabio Margulies:** Tá.

**Thiago Caetano:** acho que eu nem preciso falar aqui, mas basicamente nessa aba de nova conciliação, onde a gente aqui que vai subir os arquivos, que ainda não, a gente não tá integrado com a PI ainda também, tá? Mas boa. E aí na aba de aquisições liquidações, que é o mais novo, né? Eh, aí eu e o Otávio que tá tocando aqui, eu entrei com ele ontem e falei: "Cara, a gente vai separar isso aqui, vai ser operações, aí vai ter uma aba de aquisição, uma aba de liquidação, uma aba de renegociação, uma aba de venda de ativo e uma aba de garantias". E aí vai ter,

  
  

### **00:40:59**

  

**Thiago Caetano:** cara, e aqui isso aqui já é número real também, tá, Fábio? E aqui a gente já integrou com o nosso banco de dados e aí ponta final aqui já. Então, cara,

**Fabio Margulies:** Так.

**Thiago Caetano:** tudo e aí eu pus no filtro aqui para apresentar de 7 dias, mas eu posso colocar hoje e ele vai ser atualizado de meio e meia hora. Tudo que entrou hoje, cara, que que foi venda de ativo, que que foi eh que que entrou de garantia, que que já processou no sistema, tá? E vocês vão conseguir exportar isso aqui também, todos os relatórios, com todas as informações que foram necessárias. E aí a ideia de longo prazo aqui, acho que mais médio, médio para longo prazo, seria também colocar os retornos da CER,

**Fabio Margulies:** Так.

**Thiago Caetano:** perdão. Aqui hoje a gente tá com o retorno CRS, que é a ponta final do processo, mas a ideia é colocar também aqui se está conciliado na CERC também. E aí vai ter uma aba separado do dos porquês que não conciliou na CERC, o que vocês requisitaram no dia aqui, tá? Isso aqui vai ser muito bom pro pro acompanhamento do dia a dia aí. Boa.

**Fabio Margulies:** Tá ótimo. Não, beleza.

**Thiago Caetano:** Eu acho que é isso, tá?

**Fabio Margulies:** Já já tá usando isso,

**Thiago Caetano:** Pera aí.

**Fabio Margulies:** Rafa? Já tá usando lá.

**Thiago Caetano:** Não tá usando. A gente tá usando, tá? A gente tinha encontrado alguns erros essa semana, então a gente preferiu deixar estender mais uma semana de teste aqui.

**Fabio Margulies:** Tá bom.

**Thiago Caetano:** Mas a essa aba de conciliação já tá 100% sendo funcional. Então, segunda-feira eu já vou puxar ele e a lê para pra gente fazer um teste.

**Fabio Margulies:** Pronto.

**Thiago Caetano:** Cara, usa o nosso arquivo e vê se vai bater com o que vocês fazem do lado de vocês aí, tá?

**Fabio Margulies:** Beleza, fechou.

**Thiago Caetano:** Beleza.

**Fabio Margulies:** Valeu, pessoal.

**Thiago Caetano:** Fechou, turma.

**Ana Lucia:** Valeu. Ciao.

**Elisa Basbaum De Souza Vieira:** Ча.

**Kaique Alves:** Obrigado. Tchau.

  
  

### **A transcrição foi encerrada após 00:43:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr