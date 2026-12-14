# **ð Observações**  

 ago. 21, 2026

## **Mapeamento**

convidado [Vitoria Sales](mailto:vitoria.sales@creditas.com) [Leonardo Luciano Da Silva](mailto:leonardo.silva1@creditas.com)

Anexos [Mapeamento](https://calendar.google.com/calendar/event?eid=MmFrZzQ2aW85aHNibTdzcWV1cjFja3VkMW0gbGVvbmFyZG8uc2lsdmExQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1Rn57mn83khbPEDchfqR43kVDW3aBQjPpGfvLRjv9K0Q/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?usp=drive_web&tab=t.6c34zrj71tmh) [Gravação](https://drive.google.com/file/d/1qqO7qmS61ewaccPwF8pwsSq7EugrpDYJ/view?usp=drive_web) 

  
  

### **Resumo**

Alinhamento sobre a gestão de fluxo de caixa com análise de divergências e planos para automação operacional.  
  
**Ajustes na operação atual**  
A equipe pausou atividades sequenciais para priorizar o fechamento e o fluxo de caixa diário. A redução na capacidade do time motivou essa mudança temporária no foco das entregas.  
  
**Desafios na conciliação bancária**  
Divergências nos saldos consolidados ocorrem devido ao mapeamento inadequado de transferências internas entre contas. A dependência de conciliação manual gera gargalos operacionais significativos no fechamento diário.  
  
**Estratégia para futura automação**  
A equipe decidiu focar na futura automação dos processos para reduzir a dependência de esforço manual. O uso de inteligência artificial será aplicado para identificar erros de conciliação e portfólio.

  
  

### **Próximas etapas**

  - \[Cláudio\] Investigar Diferenças Caixa: Analisar as movimentacoes entre contas do fluxo de caixa e realizar a depuracao dos saldos para identificar a origem das variacoes diarias.
  - \[Vitoria Sales\] Compartilhar Planilha: Enviar para Leonardo Luciano Da Silva a planilha de portfólio e a base de dados utilizada para o preenchimento.
  - \[Vitoria Sales\] Compartilhar Relatórios: Enviar modelos de relatórios de extração de fornecedores do banco Itaú para Leonardo Luciano Da Silva.
  - \[Leonardo Luciano Da Silva\] Automatizar Processos: Estudar o fluxo de trabalho atual para desenvolver uma lógica mais automatizada e eficiente.
  - \[Leonardo Luciano Da Silva\] Mapear Processos: Continuar o levantamento dos processos e agendar um novo encontro para a semana seguinte.

  
  

### **Detalhes**

  - **Alinhamento Inicial e Contexto do Time**: Vitoria Sales informou que estava finalizando a compromissada da tarde e que, devido à ausência de Bruno naquele dia, estava assumindo algumas tarefas dele, reduzindo a capacidade do time pela metade. Vitoria Sales e Leonardo Luciano Da Silva concordaram em pausar temporariamente as atividades sequenciais planejadas para focar antecipadamente em uma atividade específica de fechamento e fluxo de caixa diário solicitada pela gestão, a qual já havia sido brevemente mencionada na reunião anterior.
  - **Estrutura e Funcionamento do Fluxo de Caixa**: Vitoria Sales detalhou que o fluxo de caixa (Daily Cash) é preenchido diariamente na coluna correspondente a cada dia da semana. Diferente dos fluxos tradicionais de segunda a sexta-feira, este funciona de domingo a domingo devido às movimentações de Pix e desembolsos de clientes que ocorrem nos finais de semana na conta do BTG da Creditas ([00:03:49](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.tqy7jgks984j)). A coluna B da planilha centraliza o detalhamento de todos os movimentos de débito da SCD (como pagamentos de comissões e contratos de autofinanciamento consignado), englobando as contas dos bancos Itaú, Santander, Cabine e BTG ([00:04:51](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.xe1yt7qt99n2)).
  - **Processo de Coleta de Dados e Alimentação do Caixa**: Vitoria Sales explicou que o processo de alimentação ocorre sempre no dia posterior ao movimento (D+1) e inicia-se com a coleta manual dos extratos bancários diretamente em cada banco conciliado (Itaú, Santander, Cabine e BTG), colando-os integralmente em estado puro na aba de extratos ([00:05:49](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.sv1ytmhoxk05)) ([00:08:40](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.pkn3s0c3dv28)). O saldo inicial do dia é calculado automaticamente através da soma de todos os saldos iniciais das contas da SCD obtidos nos bancos, correspondendo exatamente ao saldo final do dia anterior ([00:05:49](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.sv1ytmhoxk05)) ([00:11:50](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.3i5jtm86lagg)). Cerca de 75% do fluxo de caixa atual é alimentado por fórmulas parametrizadas que buscam critérios específicos nos extratos (como a aba de originação do Metabase para consignados), sem automação por inteligência artificial ([00:09:40](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.40abbscx3iks)).
  - **Divergências de Saldos e Investigação de Erros**: Leonardo Luciano Da Silva relembrou que a gestão (Fábio e Ricardo) apontou divergências onde o saldo inicial de um dia não correspondia ao final do dia anterior, citando um caso histórico de 4 milhões de reais de diferença. Vitoria Sales esclareceu que o Daily Cash fecha perfeitamente com os bancos, mas que o relatório consolidado "daily versão nova" (solicitado recentemente) apresenta variações inexplicadas, como uma diferença de R$ 258.000,00 entre os dias 18 e 19, e de R$ 87.000,00 entre os dias 19 e 20 ([00:14:56](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.46eitlcxcfts)) ([00:20:07](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.mnb27ek2fjdm)). Vitoria Sales suspeita que a origem do erro esteja no mapeamento inadequado das movimentações internas entre contas do mesmo CNPJ (como transferências do Itaú para o BTG), as quais não alteram o caixa global, mas complicam a depuração ([00:15:56](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.g5lgdxs96gaz)). Como próxima etapa de investigação, Vitoria Sales planeja submeter os dados ao modelo Claude para identificar o erro de conciliação, baseando-se em experiências anteriores bem-sucedidas de Leonardo Luciano Da Silva com queries complexas ([00:18:16](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.vyi1fjkatc4u)).
  - **Lastro de Pagamentos e Processo de Aprovação**: Leonardo Luciano Da Silva questionou se seria viável incluir um indicador de lastro ligado ao Oracle para garantir que despesas (como seguro prestamista) foram aprovadas ([00:21:01](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.406ygyz3ql6)). Vitoria Sales respondeu que é possível extrair essa informação do Oracle ou do Bank Manager, detalhando que todo pagamento exige duas aprovações (Fábio e Ricardo) ([00:22:07](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.v07xiyx202fx)). Vitoria Sales exemplificou exibindo um pagamento pendente da GCards de R$ 2.500,00 aprovado apenas por Ricardo, e um caso efetivado onde constavam as assinaturas eletrônicas e horários de Lucas Diampetra e Ricardo. Atualmente, o time de caixa não consome essa informação de aprovação de forma contínua por pressupor que, se o valor foi debitado, já houve autorização, sendo este um controle mantido pelo time de contas a pagar ([00:23:16](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.5izzwnlmxoep)) ([00:25:42](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.hg6ur9313ifb)).
  - **Mapeamento e Classificação Contábil via GSPLAN**: Vitoria Sales explicou que os extratos bancários puros são consolidados e "cegos", exibindo termos genéricos como "Cispag fornecedores" no Itaú (conta 208) e agrupando múltiplos Pix em uma única linha de débito (ex: R$ 76.219,13) ([00:31:35](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.ftj2lybqdyzm)) ([00:33:24](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.ary31t947swu)). Para classificar individualmente cada despesa, Vitoria Sales cruza os valores do extrato com o relatório do GSPLAN, que reflete em tempo real os lançamentos detalhados do Oracle com as respectivas contas contábeis (como adiantamento de férias ou retomada de produto) ([00:27:44](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.iaebo2wc836c)) ([00:35:29](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.5oorqvv5usj2)). Esse cruzamento minucioso de um para um é feito manualmente apenas para a conta centralizadora 208, visto que as demais contas são exclusivas para operações específicas, como a conta 026 que lida apenas com débitos de cartões Creditas e créditos de faturas ([00:34:29](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.xfze0r4jn8e5)) ([00:36:30](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.eytym89lqtxn)).
  - **Gargalos na Conciliação e Proposta de Unificação**: Indagada por Leonardo Luciano Da Silva sobre a possibilidade de gerar o fluxo de caixa utilizando exclusivamente o GSPLAN, Vitoria Sales informou que esse cenário esbarra no atraso de conciliação das equipes ([00:39:09](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.qyd3arbejhr4)). Embora todas as contas da Creditas sejam integradas ali, a conciliação da SCD está concentrada no time de Thiago (com o analista Rafael), enquanto a Fintech e outras contas possuem responsáveis distintos, gerando atrasos de até dois dias (D+2) para a liquidação de certas contas. Apesar do gargalo, Vitoria Sales enxerga o relatório do GSPLAN como o modelo ideal para futuras automações por ele já conter os valores e as classificações necessárias de forma provisionada ([00:40:16](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.7n7m35z7kbfu)).
  - **Gestão do Portfólio e Uso de Inteligência Artificial**: Vitoria Sales apresentou a planilha de portfólio, estruturada de forma separada do Daily Cash devido à limitação de linhas do Google Sheets ([00:07:43](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.fmri7333aj5k)). Diariamente, Vitoria Sales faz o download da base de dados enviada pelo time de Credit Selling através do canal de Slack "funding scdivos" e a anexa como uma nova aba na planilha ([00:41:31](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.bsfwhk5v3qb9)) ([00:45:13](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.373spkt4gjaf)). Enquanto as linhas de portfólio total e inelegível (em cinza) são calculadas por fórmulas internas, os dados comparativos diários (em branco), que incluem juros acruados (Accrual), amortizações e migrações de contratos elegíveis para inelegíveis, são gerados externamente por meio de prompts estruturados que Vitoria Sales envia para o Claude ([00:43:01](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.ux5qitooq00i)). Os prompts ordenam que a IA use o número do contrato (coluna A) como critério chave para comparar as abas de dias sequenciais, somar o valor presente da coluna G e extrair exemplos de validação antes do preenchimento final ([00:44:12](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.hdbdxegqshey)) ([00:46:22](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.g19wulb417wc)).
  - **Próximos Passos e Solicitação de Materiais**: Leonardo Luciano Da Silva assumiu o compromisso de estudar toda a jornada de dados apresentada para desenhar uma solução automatizada que reduza o esforço braçal e aumente a capacidade analítica do time. Para subsidiar esse estudo, Leonardo Luciano Da Silva solicitou o compartilhamento de acessos e materiais específicos: a planilha de portfólio com as bases salvas, o relatório gerado pelo GSPLAN e um exemplo de relatório de extração de fornecedores do site do Itaú (visto que os extratos brutos já estão mapeados na FC) ([00:47:26](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.ewzw024rnkf7)). Vitoria Sales concordou em disponibilizar os acessos e salvar a base mais recente enviada pela equipe de Credit Selling. Por fim, Leonardo Luciano Da Silva informou que dará continuidade ao mapeamento dos processos e agendará uma nova reunião para a semana seguinte para dar andamento aos tópicos restantes ([00:48:40](https://docs.google.com/document/d/15SoDLoljmbBZixXoSgdowNcYPPvNzCNv8dpsQEtCAX0/edit?ouid=108913238464406425154#heading=h.hy2j3gmotq6t)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HlDV4WpI7JlJV9sOfTFuDxITOAIIigIgABgFCA&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 21, 2026

## **Mapeamento - Transcrição**

### **00:00:00**

  

**Leonardo Luciano Da Silva:** mais automatizado possível.

**Vitoria Sales:** Tá bom. OK. Só um segundinho que eu só tô finalizando aqui um dois minutinhos, tá?

**Leonardo Luciano Da Silva:** Claro, claro, claro.

**Vitoria Sales:** Tô finalizando a compromissada da tarde.

**Leonardo Luciano Da Silva:** piş piş

**Vitoria Sales:** Hoje o Bruno não veio

**Leonardo Luciano Da Silva:** Ixe, aí capotou para vocês só em dois,

**Vitoria Sales:** aí.

**Leonardo Luciano Da Silva:** né? Se tira um, é metade do time, né?

**Vitoria Sales:** Aí eu tô tendo que fazer aqui algumas coisas, algumas tarefas dele da tarde, mas eu eh um segundinho

**Leonardo Luciano Da Silva:** Tranquilo.

**Vitoria Sales:** já.

**Leonardo Luciano Da Silva:** M. Ups. M.

**Vitoria Sales:** Pronto. Tô. Eh, então você quer eh, a gente não vai seguir, então aqui a a gente não vai continuar, né, com as atividades. A gente vai parar ali para dar uma olhada nessa atividade em específico que eles pediram para você olhar, né?

**Leonardo Luciano Da Silva:** Isso. A gente ia chegar neleinho a qualquer momento,

**Vitoria Sales:** Tá,

**Leonardo Luciano Da Silva:** mas daí eu vou me antecipar, depois a gente volta e segue o

**Vitoria Sales:** tá.

  
  

### **00:03:49**

  

**Vitoria Sales:** Na verdade, eu já bati ele contigo,

**Leonardo Luciano Da Silva:** a

**Vitoria Sales:** tá? Na última reunião que eu eu acho que é o fechamento do caixa que eles querem ali, né?

**Leonardo Luciano Da Silva:** Sim,

**Vitoria Sales:** Eu acredito que seja esse. É um caixa que a gente fecha diariamente.

**Leonardo Luciano Da Silva:** sim. É isso. Eh, acho que sim. Acho que eu só não tinha passado ele por tela, ponto a ponto, entender todas as regras,

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** todas as premissas. Aí minha ideia aqui é a gente entrar aí realmente com maior detalhe especificamente nesse nesse relatório.

**Vitoria Sales:** Certo? Então eu vou compartir. Você quer que eu compartilhe a tela, né? Então você quer

**Leonardo Luciano Da Silva:** Isso. Aham.

**Vitoria Sales:** olhar?

**Leonardo Luciano Da Silva:** Isso.

**Vitoria Sales:** Acredito que esse que seja isso aqui, tá? Então esse é o nosso caixa, nosso fluxo de caixa, não é verdade? A gente faz ali o preenchimento dele diariamente, tá? Cada coluna é um dia ali da semana. Eh, a gente tem aqui em específico na acreditas que a gente tem movimentação nela final de semana,

  
  

### **00:04:51**

  

**Leonardo Luciano Da Silva:** Mhm.

**Vitoria Sales:** que é a conta do BTG, os desembolsos, tá? Então, como é Pic,

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** fica aí o final de semana todo desembolsando o cliente. Então, a gente tem até final de semana nesse fluxo de caixa. Gerormente a gente v fluxo de caixa de segunda a sexta, segunda a sexta. Aqui é de domingo a domingo, tá? Então, basicamente essa aqui é a carinha do fluxo.

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Eu tenho essa aba, essas aqui são abas de dashboard, enfim, nem ainda tá funcionando, tá?

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** É, coisas gente ajustar depois, porque a gente ainda tá batendo esse fluxo de caixa. Eh, essa é a carinha dele aqui é o Daily Cash, que a gente chama. Na coluna B a gente tem aqui todo o detalhamento da de todos os movimentos,

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** o que é cada débito, tá? Por exemplo, pagamento de comissão, pagamento de contrato de autofim consignado. Então aqui tem todo, cada linha é o detalhamento de um pagamento, tá?

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Tá englobando todas as contas que a gente tem na SCD.

  
  

### **00:05:49**

  

**Vitoria Sales:** Hoje a gente tem conta no Itaú, hoje a gente tem conta no Santander, tem conta da Cabine e tem a conta eh do BTG.

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** TG. Então, toda a movimentação da SCD tá aqui dentro. Como que eu faço para alimentar isso diariamente, tá? Hoje, por exemplo, é dia 20, eu sempre alimento o dia anterior, tá? Então, no caso, eu tô, hoje eu tô fazendo o dia 20, na verdade eu já fechei. Como que eu alimento isso? A gente tem aqui o saldo inicial, que é a soma de todas as contas. Eh, então a gente pega todas as contas, eu entro hoje no banco e verifico qual o saldo que a gente amanheceu. Então, aqui basicamente é o a soma de todos os saldos. iniciais ali das contas da SCD, tá?

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** Eh,

**Leonardo Luciano Da Silva:** Eh,

**Vitoria Sales:** como que eu

**Leonardo Luciano Da Silva:** ô, ô, V, eh, desculpe, eu vou te fazendo perguntas pontuais para justamente entender os gatilhos,

**Vitoria Sales:** faço?

**Leonardo Luciano Da Silva:** só para explicar porque que eu faço isso. E para mim que sou um engenheiro de processo, tudo que você e comunica para mim de informação, cálculo, eu eu separo em duas coisinhas.

  
  

### **00:06:47**

  

**Leonardo Luciano Da Silva:** Gatilho de processo e dado.

**Vitoria Sales:** Mhm.

**Leonardo Luciano Da Silva:** Eu vou, né? Então daí eu preciso entender os gatilhos, assim, as origens, né? Para m poder entender a lógica do processo que você executa. Só antes, esse o Fábio tinha me mostrado um relatório que também eh vincula eh o caixa com a base de de portfólio, né, que é o que tá de portfólio na SCD. Você chegou a mexer nessa parte ou não?

**Vitoria Sales:** É uma planilha separada

**Leonardo Luciano Da Silva:** Deixa eu ver que o o Ricardo me mandou uma o link dela. Deixa eu ver se

**Vitoria Sales:** que eu tenho aqui também uma planilha de portfólio,

**Leonardo Luciano Da Silva:** é

**Vitoria Sales:** tá? Tá. Eu não sei se é essa que você tá.

**Leonardo Luciano Da Silva:** Eu acho que é a mesma, só que é daily versão nova aba. Essa mesma aí,

**Vitoria Sales:** Ah,

**Leonardo Luciano Da Silva:** ó.

**Vitoria Sales:** tá.

**Leonardo Luciano Da Silva:** Só que isso,

**Vitoria Sales:** Eu acho que essa daqui do lado, tá?

**Leonardo Luciano Da Silva:** essa mesma.

**Vitoria Sales:** Tá. Eh, essa daily versão nova, ela é basicamente consumida pelas informações daqui, tá?

  
  

### **00:07:43**

  

**Vitoria Sales:** Então, eu extraio informações da Dailycast para inputar aqui no Daily versão nova. Aqui eu não faço nenhum input manual, tudo é puxando do Daily Cast, tá vendo?

**Leonardo Luciano Da Silva:** Entendi. Mas é você que atualiza a parte de portfólio

**Vitoria Sales:** Então essa parte de portfólio também,

**Leonardo Luciano Da Silva:** também?

**Vitoria Sales:** tá? Ela também é alimentada ali pela aba do Daily Cast. A gente tem aqui embaixo do fluxo de caixa uma parte só de portfólio, que é essa parte aqui, tá vendo? Portfólio total.

**Leonardo Luciano Da Silva:** Ah,

**Vitoria Sales:** Então o que que acontece?

**Leonardo Luciano Da Silva:** entendi.

**Vitoria Sales:** Eh, como são, é tudo, como é Excel, para não pesar muita coisa, eh, a gente coloca as bases de portfólio aqui, fala pro chat GPT extrair paraa gente as informações que a gente precisa, tá, do dia. Aí eu pego essas informações, imputo elas aqui e aí é quando elas refletem aqui para mim, tá? Então, é uma coisa puxa outra,

**Leonardo Luciano Da Silva:** Hum,

**Vitoria Sales:** que se eu colocasse essa base de portfólio aqui dentro da sheets,

**Leonardo Luciano Da Silva:** entendi.

**Vitoria Sales:** a Sheits tem uma limitação de linhas, né?

  
  

### **00:08:40**

  

**Vitoria Sales:** Então eu excederia ali o limite, eu não conseguiria mais trabalhar nela, mas seria que abrir uma nova. Então a gente resolveu separar aqui essa sheits de portfólio.

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** M.

**Leonardo Luciano Da Silva:** Ah, entendi. Eh, não, perfeito. Agora já eu entendi essa questão de portfólio, então. Podemos começar pela visão do caixa, então lá em cima que da forma como você executa, por onde você começa, não precisa quebrar. E daí você já falou que você coleta nos bancos,

**Vitoria Sales:** Tá.

**Leonardo Luciano Da Silva:** você coleta, digamos assim, literalmente ocular, pega e anota ou você extrai algum relatório do do extrato.

**Vitoria Sales:** Eu vou em cada banco e eu extraio o extrato bancário de cada banco e eu colo nessa aba de extratos, tá? Então eu vou em cada banco que a gente concilia.

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Aqui tem a cabine. Aqui é o extrato da cabine. Aqui eu tenho a conta do Itaú, a 026.

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Aqui eu tenho a conta do Itaú também, só que a conta final 607, 208. Então todas as contas que a gente concilia, eu separo aqui por extrato, tá?

  
  

### **00:09:40**

  

**Vitoria Sales:** E conforme eu colo aqui os extratos, os extratos já alimentam também alguns campos aqui para mim da do Daily Cash, tá? que é onde é o meu fluxo ali de caixa. Então, por exemplo, eh, eu quero saber quanto que aconteceu de, deixa eu pegar um caso que tá puxando a cabine, eu quanto que eu paguei ontem de cartão de benefícios, que é o cartão lá verdinho da Creditas, eu tenho aqui exatamente o quanto eu paguei. Tá vendo que ela puxa diretamente do extrato as informações? Então eu não alimento, tem algumas coisas que eu ainda alimento de forma manual,

**Leonardo Luciano Da Silva:** M.

**Vitoria Sales:** tá? Que eu não consegui parametrizar para puxar ele de forma automática, mas muita coisa pega aqui do extrato e já puxa aqui para mim certinho nas linhas determinadas, tá? Então,

**Leonardo Luciano Da Silva:** Não

**Vitoria Sales:** hoje eu tô trabalhando dessa maneira com todas as linhas.

**Leonardo Luciano Da Silva:** entendi.

**Vitoria Sales:** Se você for ver, a maioria das linhas aqui já tá com

**Leonardo Luciano Da Silva:** É uma fórmula. É uma fórmula que puxa direto do extrato que você cola.

**Vitoria Sales:** Exato. A gente só coloca os critérios ali para ela puxar o valor que eu preciso,

**Leonardo Luciano Da Silva:** Угу.

  
  

### **00:10:49**

  

**Vitoria Sales:** tá? Então, basicamente, eu tô trabalhando assim, não, a gente não tem só essa base que a gente consome, tá? Muita coisa sai dos extratos, mas a gente tem muitas eh outras planilhas de controle. Então a gente tem movimentação de controle de quanto a gente aplicou, de quanto a gente resgatou. Então eu tento ao máximo sempre não imputar nada manual. Eu sempre falo:"Ó, procura lá na sheit stal". Então eu tento fazer dessa maneira, tá? A maioria dos campos já estão assim, não 100%, eu diria que ali uns 75% da do fluxo de caixa tá assim hoje. Tudo por fórmula, tá? Nada automatizado por IA.

**Leonardo Luciano Da Silva:** Ah, entendi,

**Vitoria Sales:** Tá bom?

**Leonardo Luciano Da Silva:** entendi. Legal.

**Vitoria Sales:** Então aqui essa planilha consome dos extratos de algumas bases que a gente

**Leonardo Luciano Da Silva:** Eh, então, então assim, se eu, por exemplo,

**Vitoria Sales:** tem.

**Leonardo Luciano Da Silva:** se eu fizer uma, se eu debugar todas as as fórmulas, eu vou chegar exatamente do como ela tá, o que ela tá puxando e e por que ela tá puxando,

**Vitoria Sales:** Exato.

  
  

### **00:11:50**

  

**Vitoria Sales:** Exatamente.

**Leonardo Luciano Da Silva:** né?

**Vitoria Sales:** Então eu trabalhei dessa maneira aqui, tá? Então, se você entrar aqui,

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** você vai ver. Você vai ver, olha, é consignado. Onde que tá puxando a informação de consignado? Tá puxando da aba metabase originação. Eh, eu fiz ali uma fórmula para puxar todo com critério tal para identificar só o que é consignado. Aí puxa aqui para mim, tá bom? Conforme eu vou alimentando. Por isso que a gente tem tanta base aqui, tá?

**Leonardo Luciano Da Silva:** Hum.

**Vitoria Sales:** Por isso que elas essa essa daqu ela consome,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** vem ali, puxa informações de várias bases e também de outras planilhas, tá? Basicamente é isso. Então eu imputo aqui toda a movimentação que a gente teve em todas as contas. Eh,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** esse saldo inicial é algo que a gente não coloca manualmente, então ele geralmente puxa do meu saldo final do dia anterior. Então eu finalizei o dia anterior, tenho o meu saldo final, a lógica é que o meu saldo do dia seguinte, o início seja exatamente aquilo que finalizou.

  
  

### **00:12:47**

  

**Vitoria Sales:** Então ele faz justamente isso, tá? Ele vai pegar ali o saldo final do dia seguinte e vai trazer ali pro pro meu dia, tá?

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Então aí com todos esses inputs, né, de entrada, saída, tudo que aconteceu ali ness em todas as contas da SCD,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** eu tenho aqui o meu saldo final. Aí é quando eu verifico se o meu saldo final tá de fato batendo ali com o que o banco tá falando, né? Se a soma ali final do meu dia de todos os bancos tá batendo aqui com o que eu tenho. Se não tiver, eu vou procurar a diferença. Se tiver, eu já fechei o meu caixa, tá? Então, basicamente é isso aí. Essa é uma forma bem detalhada de toda a movimentação que acontece no

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** banco para apresentar ali para eles, pro Fábio, pro Ricardo, eles têm essa visão mais consolidada das coisas, tá bem mais resumida, não tá tão detalhada assim.

**Leonardo Luciano Da Silva:** Mhm.

**Vitoria Sales:** É dividido também por portfólio, tá? E e o caixa normal ali do que acontece as movimentações. Pode ver que só tem aqui 16 linhas diferente daqui que tem quase 200, tá?

  
  

### **00:13:53**

  

**Vitoria Sales:** Então aqui é uma forma bem resumida deles visualizarem os saldos.

**Leonardo Luciano Da Silva:** M.

**Vitoria Sales:** Então eu faço a mesma coisa, eu faço um somac de várias coisas aqui do Daily Cast e trago para cá, tá? Tem o saldo inicial e tem o saldo final. Eh, eu a gente eles pediram no ali, logo que eles pediram o caixa, eles falaram:"Ah, eu quero fazer um comporativo de um dia pro outro, eu quero ver o quanto variou o saldo de um dia pro outro". Então, da coluna B a coluna E é basicamente eh eles têm essa visão do quanto variou, eles conseguem filtrar aqui para mim. Por exemplo, eu quero puxar aqui as informações do dia 20 e comparar com as informações do dia 21. Dia 21 ainda não tem nada, tá? Mas do dia 18 pro dia 19. Eu quero ver aqui todas as informações e eu quero ver o quanto caixa variou aqui do lado.

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Aí se eu tiver algum comentário, né? Geralmente quando o caixa varia muito, geralmente a gente faz um comentário aqui do por variou, tá? Então, por isso que tem essa coluna de variação. E da coluna F para frente nada mais é também do que o espelho desses dias aqui,

  
  

### **00:14:56**

  

**Leonardo Luciano Da Silva:** О.

**Vitoria Sales:** só que daí eles corridos, tá? Do dia aqui eles conseguem selecionar só o que eles querem ver e aqui paraa frente

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** são dias corridos, um dia sequencial ao outro, seguindo essa mesma formatação aqui,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** O o Fábio comentou comigo junto com Ricardo, por exemplo, que tem eh tem dias que o saldo inicial não bate com o saldo final do dia anterior. Teve um dia que deu 4 milhões de diferença,

**Vitoria Sales:** Sim,

**Leonardo Luciano Da Silva:** por exemplo.

**Vitoria Sales:** sim. Isso aqui é algo que a gente tá tentando ajustar e tentando achar a diferença,

**Leonardo Luciano Da Silva:** É.

**Vitoria Sales:** tá? Como eu aqui bate, tá? O Daily Cash tá batendo, ele precisa bater para eu fechar o caixa. Mas esse daily versão nova, que é algo que eles pediram recentemente,

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** quando eu coloco aqui a informação do meu caixa inicial, eu coloco toda a movimentação consolidada do que aconteceu, o meu saldo final, ele nunca bate com o que deveria estar aqui. Por exemplo, dia 18, o meu saldo final deu aqui 42 372 milhões, certo?

  
  

### **00:15:56**

  

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Se eu pego aqui o dia 18, o saldo final dele do dia 18 dá 42 milhões 094. Aqui tá dando 42372. Diminuiu bastante essa diferença, tá? De 4 milhões. A gente só tava ajustando e eu acredito que eles viram essa diferença. Só que aí tem também aqui a diferença do portfólio, tá?

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Aí tem temos dois caixas separados.

**Leonardo Luciano Da Silva:** Pessoal, entendi. Assim, antes de entrar no portfólio, eh, o por que que tá dando essas diferenças se uma é espelho da

**Vitoria Sales:** não consegui descobrir,

**Leonardo Luciano Da Silva:** outra?

**Vitoria Sales:** tá? Eu acredito que essa assim de bati é algo que eu que eu tô tentando ver diariamente, mas eu acredito que a diferença esteja nas movimentações entre contas, tá? Que a gente coloca, como a gente eh tá falando de um caixa só, embora sejam várias contas, eh a gente considera um caixa só, é um CNPJ só. a gente faz movimentação entre contas entre elas, tá? Então eu mando dinheiro do Itaú e eu mando dinheiro para pro BTG. Em teoria não variou meu caixa essa movimentação, porque eu só tirei de uma conta e movi paraa outra, mas tá no mesmo CNPJ.

  
  

### **00:17:09**

  

**Vitoria Sales:** Mas tenho para mim que essa movimentação entre contas talvez esteja gerando aqui a minha diferença pela maneira muitas vezes que a gente tá tá debulhando ali os

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** saldos, tá? Então, é algo que eu não consegui parar para ver ainda, para ver se de fato a diferença tá nisso, mas seria o meu próximo passo para tentar verificar, porque eu já debulhei tudo aqui, tá? Eh, fui lá em sessões, bati, pô, a gente teve 16 milhões de sessões mesmo no dia 18. Se eu venho aqui no meu caixa e verifico quanto a gente recebeu de sessão no dia 18, que é essa coluna aqui, ó, sessões, tá batendo 16.300 366, 16.36. Então eu fiz esse bate com tudo que a gente teve de movimentação e eu não encontrei diferença nesse bate. A única coisa que eu ainda não validei são essas movimentações entre contas que a gente tem aqui em cima. Sai de uma conta, entra paraa outra. Sai de uma conta, entra paraa outra. Eu acredito que a diferença, e essa é a última chance, pode estar ali porque não tem mais aonde verificar,

**Leonardo Luciano Da Silva:** Entendi.

  
  

### **00:18:16**

  

**Vitoria Sales:** sabe?

**Leonardo Luciano Da Silva:** É a última tentativa,

**Vitoria Sales:** É a última tentativa, mas só que eu não tive tempo ainda de parar para debulhar isso.

**Leonardo Luciano Da Silva:** né?

**Vitoria Sales:** Seria o meu próximo passo ali para tentar desvendar essa diferença, tá?

**Leonardo Luciano Da Silva:** Ah, entendi.

**Vitoria Sales:** Porque de fato o correto seria o meu saldo final do dia 18,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** ele tem que ser o meu inicial do dia 19,

**Leonardo Luciano Da Silva:** Sim, sim.

**Vitoria Sales:** só que eu tô com uma diferença aqui de 258.000. O que que será que é essa diferença? Eu não tenho nada no caixa nesse valor, tá? Então,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** eh, é isso que a gente tá tentando descobrir ali junto com o Ricardo também. Eu ia botar o Cláudio para fazer isso para mim. Eu não sei se ele também talvez analisando aqui

**Leonardo Luciano Da Silva:** Tem que tem que tentar o o Cloud.

**Vitoria Sales:** conseguir,

**Leonardo Luciano Da Silva:** Tudo que tudo que você pode imaginar tem que tentar. até a existência da vida, eu que pergunto para ele,

**Vitoria Sales:** né?

**Leonardo Luciano Da Silva:** né?

**Vitoria Sales:** até para próprio namorado falou:"Bota no Cláudio e fala para ele, vê se ele identifica alguma coisa que pode estar dando diferença ali." Não

  
  

### **00:19:09**

  

**Leonardo Luciano Da Silva:** É, não é verdade? Ele já eh o eu tinha aqui uma query gigante que eu uso para cálculo e

**Vitoria Sales:** consegui.

**Leonardo Luciano Da Silva:** eu a gente não conseguia achar a diferença e daí eu pedi para ele e ele me ele entendeu o por que tava assim ele conseguiu me achar o erro para mim assim achei impressionante.

**Vitoria Sales:** Uhum. É louco,

**Leonardo Luciano Da Silva:** que conversando.

**Vitoria Sales:** né? Então eu quero fazer isso também, tá? jogar ali, por exemplo, eu pego esses dois dias de exemplo, eu falo:"Olha, vasculha essa planilha aqui, verifica ali onde você acha essa diferença, porque o saldo final de um dia tem que ser o inicial do outro, não tem como ser diferente,

**Leonardo Luciano Da Silva:** Senhor, porque assim, no final do dia,

**Vitoria Sales:** né?

**Leonardo Luciano Da Silva:** olhando aqui só paraa caixa, né? Como você tira o extrato em tempo real e o banco a os registros dele segue a lógica estática do relógio que é deu meia-noite e um é o próximo dia, não? Perdão, deu meia-noite é o próximo dia, né? Se se a movimentação aconteceu um minuto antes,

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** ele é no dia anterior.

  
  

### **00:20:07**

  

**Leonardo Luciano Da Silva:** E como você tira o extrato no dia seguinte, né? Ou seja, o dia está fechado. Então o problema não é no banco,

**Vitoria Sales:** É.

**Leonardo Luciano Da Silva:** né? Assim,

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** o problema é justamente na depuração que a gente faz,

**Vitoria Sales:** Exatamente. Aí tô tentando desvendar essa diferença porque de fato a gente tem ali,

**Leonardo Luciano Da Silva:** né?

**Vitoria Sales:** ela diminuiu muito, tá? Não é de 4 milhões. Eh, não sei se ele tava se referindo ao caixa em si ou ao portfólio, mas ao caixa em si,

**Leonardo Luciano Da Silva:** Não lembro.

**Vitoria Sales:** eh, não, não tem esses 4 milhões de diferença, não. Tá ali todo dia varia, tá? 18 19 a diferença de 258. Se eu pegar do dia 19 pro dia 20 é de 87.000. Então também não é uma variação fixa, ela vai variando. Então eu acredito que seja alguma movimentação ali que esteja acontecendo, que que a gente não tá conseguindo mapear ainda e não tá e não tá conseguindo colocar aqui,

**Leonardo Luciano Da Silva:** Entendi.

  
  

### **00:21:01**

  

**Leonardo Luciano Da Silva:** Eh, boa.

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** Eu acho que do eh do caixa eu entendi, tá? Eh,

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** que vocês fazem os extratos e colocam ali no caixa. Acho que isso para mim ficou mais claro.

**Vitoria Sales:** Sim.

**Leonardo Luciano Da Silva:** Deixa eu pensar aqui mais algum ponto do caixa. Ah, lembrei. Vocês usam a premissa dos textos de caixa para definir, classificar despesas, né? e criar ali toda a visão de extrato, né?

**Vitoria Sales:** Como? Não entendi a

**Leonardo Luciano Da Silva:** Eh, assim,

**Vitoria Sales:** pergunta.

**Leonardo Luciano Da Silva:** por exemplo, para classificar que uma despesa é pagamento de seguro prestamista, você usa as fórmulas que você criou baseadas na no estrato, certo?

**Vitoria Sales:** Isso.

**Leonardo Luciano Da Silva:** Perfeito. Eh, o Fábio questionou e se faz sentido ou não.

**Vitoria Sales:** Så

**Leonardo Luciano Da Silva:** Aí também pergunto para você. ele falou assim:"Tá, mas como que a gente sabe que o que foi pago de valor prestamista pelo menos foi aprovado por alguém, né? Ou seja, eh, a gente deveria ou não, é uma provocação dele, né?

  
  

### **00:22:07**

  

**Leonardo Luciano Da Silva:** A gente deveria ou não, por exemplo, estar nesses relatórios nossos, um um indicador de lastro, por exemplo, com ORC, dizendo, ó, isso aqui foi aprovado em OR, porque todo pagamento antes de ele acontecer dentro da SCD, ele acontece no órgão, certo?

**Vitoria Sales:** Certo. É imputado dentro do do sistema esse

**Leonardo Luciano Da Silva:** todos até até até desembolso para cliente,

**Vitoria Sales:** pagamento.

**Leonardo Luciano Da Silva:** né? Eu acho que todos eles têm esse registro lá e um workflow de alguém aprovando,

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** seja no Finet, seja no Orac ou até nos dois, né? Eh,

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** a gente conseguiria, você conseguiria pegar qualquer registro desse de despesa e fazer essa depuração e conseguir chegar em quem que aprovou hoje?

**Vitoria Sales:** consigo dentro do oracol mesmo, tá? E assim, eu alimento essa planilha também com base na planilha que o próprio

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** Fábio aprova. Então, por exemplo, eh, a gente tem uma conta específica para pagar tudo aqui, fornecedor, salário, enfim. Eu tenho uma planilha que o time ali de contas a pagar disponibiliza chamada aprovações, tá?

  
  

### **00:23:16**

  

**Vitoria Sales:** Aqui, por exemplo, eh, eu consigo olhar nessa previsão o que vai sair hoje de todas de hoje até

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** cinco dias paraa frente. Então, eu tenho aqui mais ou menos o saldo que eu tenho que ter em conta pra gente conseguir pagar tudo isso aqui. E aqui, tá vendo que já mostra o status para mim do dos pagamentos? Isso é de hoje, então eu não tô consolidado essa visão,

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** mas por exemplo, isso aqui já foi aprovado. Esse pagamento de 2.500 da GCards cartões, por enquanto só o o Ricardo aprovou ainda,

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** tá? Toda aprovação precisa de duas, tá? Todo pagamento para sair do banco precisa de duas aprovações. Então eu preciso do Fábio e do Ricardo aprovando.

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Então aqui consta que tá parcialmente aprovado só pelo Ricardo.

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** cardo, então tá faltando uma segunda aprovação ali para esse valor sair do banco. Isso aqui ainda tá pendente de aprovação dentro do Oracle. Então esse pagamento ainda não foi realizado, isso aqui já foi aprovado. Então a gente tem essa visão aqui, tá?

  
  

### **00:24:11**

  

**Vitoria Sales:** A gente não consome isso. Quem consome é o time de contas a pagar, mas quando finaliza o dia de hoje, tudo aquilo que foi pago deveria ter sido pago, eles vem para essa base aqui pra gente de tudo que de fato foi pago, tá? aqui fala para mim por onde que que isso foi pago,

**Leonardo Luciano Da Silva:** Bem que finete no caso.

**Vitoria Sales:** se ele foi aprovado através do Bank Manager ou ele foi aprovado diretamente lá no banco, porque a gente tem ainda alguns casos de pagamentos imputados lá. Ah, isso aqui foi pago diretamente no banco. Como que eu no no bank foi aprovado pelo bank? Então o que que geralmente eu faço? Se eu quiser saber quem aprovou, que horas aprovou, eu pego esse valor, vou lá no Bank Manager, que é onde o pessoal fez a aprovação. Eles mesmo conseguem consultar, os próprios aprovadores, tá? Venho aqui em consulta, vou filtrar pelo valor,

**Leonardo Luciano Da Silva:** Всё.

**Vitoria Sales:** tá? Deixa eu pegar um outro aqui. Aqui é de 2025. Deixa eu pegar um caso de ontem e hoje.

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** Ele tá aqui com status de efetivado, tá?

  
  

### **00:25:42**

  

**Vitoria Sales:** Se eu debulho ele aqui, eu tenho a informação de quem aprovou. Lucas Diampetra e Ricardo, eu tenho o horário aqui das aprovações, tá? Eu consigo extrair um relatório de tudo que a gente pagou ontem, mostrando se foi aprovado, se não foi, qual o status, tá? Mas a gente não consome isso aqui dentro não, porque a gente entende que se já debitou do banco, alguém já autorizou. Então,

**Leonardo Luciano Da Silva:** Vai saber,

**Vitoria Sales:** eh,

**Leonardo Luciano Da Silva:** vai saber.

**Vitoria Sales:** só que daí não é uma visão que a gente tem aqui, é uma visão que contas a pagar tem.

**Leonardo Luciano Da Silva:** Entendi. Mas interessante, você consome essas informações que o time do Rossel disponibiliza para você, você consome elas ou

**Vitoria Sales:** Essas daqui eu consumo. Por exemplo, para fechar o caixa de ontem,

**Leonardo Luciano Da Silva:** não?

**Vitoria Sales:** eu entrei aqui no banco, por exemplo, esses esses pagamentos ocorreram na 208, tá? Que é a conta aqui do Itaú que a gente tem.

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Aí eu confronto aqui com tudo que de fato saiu do banco para ver se bate certinho com o que tá aqui, tá?

  
  

### **00:26:39**

  

**Vitoria Sales:** Então, por exemplo, eu venho aqui no Itaú, na conta 208, venho aqui em contas a pagar e eu quero consultar agora tudo que foi pago ontem. Eu quero consultar todos os pagamentos de todos os tipos de transferência e pics, enfim. Eu venho aqui.

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Venho aqui,

**Leonardo Luciano Da Silva:** Yeah.

**Vitoria Sales:** eu quero quero só aquilo que foi efetuado do dia de

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** ontem. Aí eu tenho aqui, por exemplo, tudo que foi pago, ó. Tem esse fundo de investimento, tem, deixa eu pegar aqui um caso que tá aqui, esse arque digital de 11.248.

**Leonardo Luciano Da Silva:** Entendi. Mas, por exemplo, você não usa essas você usa essas informações para classificar os nomes que você dá ali de classificação do tipo de despesa ou

**Vitoria Sales:** Aí não,

**Leonardo Luciano Da Silva:** não?

**Vitoria Sales:** aí eu uso uma outra base que é a base do GPL, que é a base de conciliação, que é a base que eh a contabilidade visualiza, tá?

**Leonardo Luciano Da Silva:** Tá, porque assim, ó, deixa eu então,

**Vitoria Sales:** Ai,

**Leonardo Luciano Da Silva:** deixa eu dar um passo atrás aqui que daí eu me perdi que é é porque eu imagino assim,

  
  

### **00:27:44**

  

**Vitoria Sales:** são vários bates que eu

**Leonardo Luciano Da Silva:** ó,

**Vitoria Sales:** faço.

**Leonardo Luciano Da Silva:** para classificar aquela base ali que para classificar aquela planilha da da cash, você usa o extrato, daí você copia e cola o extrato. Certo?

**Vitoria Sales:** Ah, tá. Eu acho que eu entendi sua pergunta.

**Leonardo Luciano Da Silva:** Mais

**Vitoria Sales:** Como que eu sei que aquele pagamento é referente a seguro prestamista mesmo? É basicamente isso,

**Leonardo Luciano Da Silva:** exatamente isso.

**Vitoria Sales:** tá? Então, tá, primeiro eu faço esse bate primeiro para ver se o valor saiu do banco, tá? No banco, tá? apontando para mim que ontem saiu eh 72.000 de uma DARF. Beleza, eu não sei o que que significa essa DARF, então eu não consigo classificar ainda. Como que eu sei de fato do que que se trata? Deixa eu achar aqui na minha lixeira porque esse relatório demora muito para para ser baixado, tá? Mas aqui o GPL, acho que você já ouviu falar dele, é a nossa plataforma de conciliação.

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Então tudo que foi pago, tudo que tá para ser pago,

**Leonardo Luciano Da Silva:** Sim.

  
  

### **00:28:39**

  

**Vitoria Sales:** ele tá imputado. Conforme a pessoa vai lançando no Oracle, ele vai refletindo aqui como um pagamento efetivado ou como um pagamento ali provisionado, ele vai sair em determinado momento, tá? Então eu consigo extrair esse relatório do Gespan quando o pessoal lança lá no Oracle reflete aqui para mim e ele já reflete classificado do que que é esse pagamento, qual conta contábil é, porque precisa refletir paraa contabilidade certinho,

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Deixa eu só pegar aqui da minha lixeira esse relatório que eu extraí hoje, porque ó, ele demora muito para carregar.

**Leonardo Luciano Da Silva:** Então, então na verdade para classificar ali as despesas da Daily Cash, você cruza duas bases, o extrato com a base do

**Vitoria Sales:** Sim, porque o extrato eu tenho a visão consolidada,

**Leonardo Luciano Da Silva:** GSPAN.

**Vitoria Sales:** eu só tenho o valor. Olha, saiu R$ 2 milhões deais, só que eu não sei do que que do que que é ainda para eu ver do que que se trata esses 2 milhões, aí eu preciso entrar aqui no GSPLAN, onde tem o detalhamento desse pagamento, tá? Para ver do que que se trata.

**Leonardo Luciano Da Silva:** Hum.

  
  

### **00:29:38**

  

**Vitoria Sales:** Então eu tenho que cruzar essas

**Leonardo Luciano Da Silva:** Mas você, mas assim, é, você,

**Vitoria Sales:** informações.

**Leonardo Luciano Da Silva:** você consegue bater um para um, por exemplo, no Itaú, tá lá R$ 2237, você consegue no plan ver exatamente os R$ 2237

**Vitoria Sales:** Exato.

**Leonardo Luciano Da Silva:** exatos.

**Vitoria Sales:** Tem que tá o o GPL é a nossa base de conciliação. Então tudo que sai do banco tem que est detalhado no GPL. Plan. É como se a conciliação é a minha justificativa daquilo que saiu. Ah, saiu 2 milhão. O que que é esses 2 milhões? Ah, é um seguro prestamista do dia tal, ele tá alocado na conta contábil tal e foi efetivado no dia tal. Então tem que ter essa esse detalhamento ali,

**Leonardo Luciano Da Silva:** Hum,

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** entendi. Então você eh daí você consegue cruzar um com o outro. Você então então antes de você colar lá no da na no extrato da DLC cash, você junta essas duas bases,

**Vitoria Sales:** Exato. Na verdade, eu coloquer maneira, tá? O extrato é minha verdade.

  
  

### **00:30:33**

  

**Vitoria Sales:** Aí depois que eu colo lá,

**Leonardo Luciano Da Silva:** tá?

**Vitoria Sales:** aí eu vou verificar ali o valor, porque igual eu falei, nem tudo que tá lá no extrato eu t eu tô conseguindo ainda imputar de forma automática lá no Dailycash. puxar essa conta 208, por exemplo, é uma conta que eu insiro manualmente, tá? Então eu colo aquilo que eu consigo fazer puxar,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** puxa, mas esses detalhamentos dos pagamentos de fornecedores, eu não consigo. Então eu faço esse cruzamento por enquanto de forma manual, tá? Para isso não tem automação.

**Leonardo Luciano Da Silva:** Entendi. Entendi. Mas assim, ó,

**Vitoria Sales:** Hoje

**Leonardo Luciano Da Silva:** quando você cola o o extrato lá na Del Cash, é, na o extrato na na no FC para poder atualizar Del Cash, você cola o extrato em estado puro, né?

**Vitoria Sales:** estado puro. Exato. Fica nesse formato aqui,

**Leonardo Luciano Da Silva:** Certo?

**Vitoria Sales:** ó. Por exemplo, a gente tá vendo a 208, ele sai exatamente assim, ó.

**Leonardo Luciano Da Silva:** Perfeito. Ó, um ótimo exemplo aqui, ó.

  
  

### **00:31:35**

  

**Leonardo Luciano Da Silva:** Daí tá ali, ó. Se pague fornecedores 76.000. 1219. Tá vendo ali, ó? Eh, como que você transfere essa informação para

**Vitoria Sales:** manualmente.

**Leonardo Luciano Da Silva:** Dailycash?

**Vitoria Sales:** Que que eu tenho que ver? O que que tá englobado aqui nesses 76.000? É um pagamento só ou é mais de um pagamento? Aí eu faço esse debulhamento aqui na, essa é uma visão detalhada do extrato, tá? Porque quando eu pago, faço vários pagamentos via Pix, ele não traz para mim uma linha com cada pagamento, ele consolida o valor,

**Leonardo Luciano Da Silva:** Sim,

**Vitoria Sales:** né,

**Leonardo Luciano Da Silva:** sim.

**Vitoria Sales:** e coloca, por exemplo,

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** esses pague fornecedores, possivelmente ele é mais de um pagamento que que soma 76. Aqui eu não consigo ver, mas se eu entro no banco aqui eh no detalhamento do dos de todos os pagamentos,

**Leonardo Luciano Da Silva:** Perfeito.

**Vitoria Sales:** aí eu consigo ver se tem aqui algum pagamento de 76.000 ou se ele talvez seja a soma de algum, tá?

**Leonardo Luciano Da Silva:** Um agrupamento, né?

  
  

### **00:32:31**

  

**Vitoria Sales:** Um agrupamento aqui, no caso eu não tenho,

**Leonardo Luciano Da Silva:** É.

**Vitoria Sales:** então possível aqui eu tenho sim, tá vendo, ó? Fundo de investimento. Esse foi um pagamento mesmo. Deixa eu ver se 76 219 13. Esse é um pagamento só mesmo, tá? Mas esse,

**Leonardo Luciano Da Silva:** E se e se fosse um agrupamento,

**Vitoria Sales:** por exemplo,

**Leonardo Luciano Da Silva:** o que que você faria? iria fazer

**Vitoria Sales:** aí eu iria entrar aqui no no banco, eu ia tentar encontrar, bater esse valor. Так. valor. Primeiro eu vou eliminando aquilo que eu sei que é um pagamento só, eu já vou tirando. Isso aqui eu sei que é uma linha só. Ou senão o que que eu faço? Isso aqui é um consolidado. Eu não uso esse consolidado para alimentar o meu delic. Que que eu vou fazer? Eu vou utilizar isso aqui que é detalhado. Aí o que que eu faço? Eu vou cruzar essa essa informação aqui, ó. Saiu 862.000. Ele não tá explícito aqui para mim no no extrato.

  
  

### **00:33:24**

  

**Vitoria Sales:** Então o que que eu vou fazer? Eu vou puxar aqui 862. Eu sei que de fato foi efetivado. Eu vou classificar ele de acordo com essa planilha do GPL que traz para mim e vou colocar ele aqui na casinha correta. No final eu só vejo se o total de tudo que eu lancei desses pagamentos aqui vai dar exatamente o total de saída que eu tenho aqui. Eu tenho um total de saída de 462 de forma consolidada.

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** Quando eu vou lançando de forma detalhada tudo isso aqui, no final eu tenho que ver se a soma disso bate exatamente com o que tá aqui no no extrato,

**Leonardo Luciano Da Silva:** Entendi. Perfeito. É,

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** então, a me mostra um exemplo que você teve que fazer essa jornada, porque eu eu entendi que você vai pro extrato, o extrato não é tão claro, aí você do extrato vai para relatórios de pagamentos de fornecedores dentro do Itaú para

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** poder outros outros bancos também para detalhar o que tá naquele Cispag, que eu sei que outros bancos tem outros nomes, né? Mas tipo, em geral é isso. Mas o nome do de estar o fato de estar escrito ali fundo não adianta nada.

  
  

### **00:34:29**

  

**Leonardo Luciano Da Silva:** você vai lá e tenta eh usa uma base de referência eh do GESPL para

**Vitoria Sales:** Não.

**Leonardo Luciano Da Silva:** consultar se o que que significa o pagamento para aquele fundo.

**Vitoria Sales:** Exato. Então eu tenho aqui tem, eu nem utilizo para bater a 208, eu nem olho, tá? Eh, essa informação eu utilizo mais para as outras contas aqui, que a movimentação ela é específica, então a gente já consegue classificar. Já 208, como são pagamentos diversos, eu não utilizo o extrato para fazer essa validação. Eu só utilizo aqui quanto eu tenho de débito e quanto eu tenho de crédito. Se o total aqui bate com com meu detalhamento lá, bateu o valor final, beleza? Para eu fazer esse debulhamento das movimentações, eu não recorro ao extrato, tá? Então eu recolho recorro a essa base do GPLAN que tem ali o detalhamento,

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** a classificação contábil. Tá vendo? Deixa eu

**Leonardo Luciano Da Silva:** Ah,

**Vitoria Sales:** achar.

**Leonardo Luciano Da Silva:** ele vem com uma classificação contábil maior do pagamento. tenta achar o pagamento aqui.

**Vitoria Sales:** É, ele é muito mais detalhado.

  
  

### **00:35:29**

  

**Vitoria Sales:** Isso aqui é bem detalhado mesmo. Tá vendo? Tem valor, tem o nome do beneficiário, qual empresa que saiu, tem a classificação contábil. aqui pela classificação contábil, eu sei do que que se trata. Ah, isso aqui é referente a adiantamento de férias. Eu sei que ali é um custo com pessoas. Isso aqui é referente à retomada de algum de algum produto da Creditas. Então é por aqui, tá, que eu vou consumindo as informações. informações,

**Leonardo Luciano Da Silva:** Então, então então É daqui que nasce na verdade a a sua o a

**Vitoria Sales:** a classificação,

**Leonardo Luciano Da Silva:** classificação. Ah,

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** entendi.

**Vitoria Sales:** Então é com base nessa base, eu baixei a base errada. Eu baixei de todos os temcinha tudo lá. Eu só queria dar SCD, mas é com base nessa nessa base que a gente extrai do GPL, eu consigo identificar do que que se refere esse débito. Então primeiro eu confirmo, de fato, saiu esse valor? Do que que é esse valor? Ah, é da empresa tal. Aí eu recorro ao GPL,

**Leonardo Luciano Da Silva:** Так.

  
  

### **00:36:30**

  

**Vitoria Sales:** procuro ali pelo nome da empresa, verifico o débito no mesmo valor e eu ali vai tá detalhado para mim do que que se trata, tá?

**Leonardo Luciano Da Silva:** Hum, entendi, entendi. Eh, bom, acho que agora agora agora eu captei porque eh eu como eu eu conheço o extrato de banco, falei:"Pô, como que ela consegue chegar nessa fince de cash nessa só com extratos?" Porque eu sei que

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** os extratos em geral são meio cego, né?

**Vitoria Sales:** Sim,

**Leonardo Luciano Da Silva:** Então, na verdade,

**Vitoria Sales:** sim,

**Leonardo Luciano Da Silva:** você faz um baita de um esforço para debugar a depurar o que era o pagamento,

**Vitoria Sales:** sim. Esse é muito. A 208 que eu faço isso, tá?

**Leonardo Luciano Da Silva:** né?

**Vitoria Sales:** Os outros batem, mas a 208 é a que eu não tive ainda como parar e verificar uma forma de automatizar para puxar essas informações de forma

**Leonardo Luciano Da Silva:** Mas assim,

**Vitoria Sales:** automática.

**Leonardo Luciano Da Silva:** as outras batem porque você já usa um histórico de que já foi feito esse seu trabalho, certo?

**Vitoria Sales:** Na as outras batem as outras contas elas são exclusivas para determinadas movimentações. Por exemplo, a gente tem a conta 026, ela é exclusiva para movimentação do cartão crédito, sabe?

  
  

### **00:37:37**

  

**Vitoria Sales:** cartão verdinho que você usa. Então, quando a gente recebe da empresa e quando a gente paga,

**Leonardo Luciano Da Silva:** Aha.

**Vitoria Sales:** ela é exclusiva para isso. Então, todo débito que sai é referente a cartão, todo débito que entra é referente à fatura. Então, eu já sei que tudo que é débito é classificado como pagamento de cartão créditas e tudo que é crédito é recebimento de cartão créditas. Então eu não tenho muita variação de pagamento.

**Leonardo Luciano Da Silva:** Ah,

**Vitoria Sales:** Tenho as tarifas,

**Leonardo Luciano Da Silva:** entendi.

**Vitoria Sales:** mas a tarifa vem classificada certinho no extrato e eu tenho as aplicações, mas a aplicação também vem certinha, debulhada no extrato, tá? Então com as outras contas eu não tenho esse esse problema. Eu tenho só com a 208, que é a conta ali centralizadora, né, que é onde a gente paga tudo, paga salário, paga fornecedor, paga todo mundo,

**Leonardo Luciano Da Silva:** Eh, bom, vi, acho que do fluxo de caixa, acho que eu matei, eu queria entender agora do portfólio.

**Vitoria Sales:** tá? Deixa eu só fazer um negocinho aqui rapidinho pra gente dar continuidade. idade.

**Leonardo Luciano Da Silva:** o as transferências Sim. entre contas, eh, movimentação de, eh, compromissadas, tu também tem os lançamentos deles no GPL tudo?

  
  

### **00:39:09**

  

**Vitoria Sales:** no GPL tem,

**Leonardo Luciano Da Silva:** Então, na verdade,

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** 100% dos extratos, todos 100% dos lançamentos dos extratos estão no

**Vitoria Sales:** Todos.

**Leonardo Luciano Da Silva:** Gasplan.

**Vitoria Sales:** É porque a gente concilia a conta aqui dentro, né?

**Leonardo Luciano Da Silva:** Sim.

**Vitoria Sales:** Então todas as contas da Credita são conciliadas aqui no GPLAN. Então tudo, tudo tem esse debulhamento aqui de tudo,

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** conta contábil, valor valor, quando foi pago, enfim, todo o detalhe ali de classificação daquele pagamento, tá aqui tudo, tudo que reflete no GPL vem do Oracle, tá? Então, assim que a nota fiscal chega ali paraas meninas de operações, elas incluem no Oracle já com a conta contábil certa e quando é pago, isso só reflete no GPLAN, tá?

**Leonardo Luciano Da Silva:** Então o relatório que você faz, então, não deveria ser feito só com o relatório do Gespan?

**Vitoria Sales:** Depende. Por que que eu não faço 100% hoje com ele, tá? Porque a conta conciliada no GSPL deveria ser conciliada também em D mais1, só que tem conta que até hoje não foi conciliado, às vezes demora dois dias para ser conciliado, tá?

  
  

### **00:40:16**

  

**Leonardo Luciano Da Silva:** Hum.

**Vitoria Sales:** E como eu fecho,

**Leonardo Luciano Da Silva:** Quem

**Vitoria Sales:** tá? Cada time são vários times.

**Leonardo Luciano Da Silva:** conselhia?

**Vitoria Sales:** Então SCD quem concilia é o Rafael ali do, acho que é do time do Thiago mesmo. A Fintec são outras pessoas, então cada conta é uma pessoa em específico ali que concilia, que cuida, tá? Mas eu acho que a SCD, a conciliação é concentrada ali no time do Thiago, do Thiago, eu acho. Tá, eu concilio a conta do BTG aqui e a conta da cabine, mas eles conciliam as demais. Santander e talú é bem dividido, mas essa é uma possibilidade,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** tá? Usar esse relatório do do Gesplan, ela é uma possibilidade, porque mesmo que o pagamento ainda não tenha sido conciliado, se ele tá lançado no Oracle, ele já tá refletindo aqui no GPLAN, tá? ele fica ali como um pagamento provisionado. Então eu lancei esse pagamento no Oracle,

**Leonardo Luciano Da Silva:** M.

**Vitoria Sales:** eu não paguei ele ainda, mas ele já consta lá para mim no GSPL como se fosse algo a pagar em algum momento até eu botar ali uma data. Então a minha ideia, né, que eu não consegui ainda trabalhar, era justamente trabalhar com esse relatório do GPL, porque ele é o mais detalhado do que a gente tem, já vem com classificação, que é o que a gente precisa, já vem com valor.

  
  

### **00:41:31**

  

**Vitoria Sales:** Então ele seria ali uma opção pra gente

**Leonardo Luciano Da Silva:** Entendi. Tá bom. Boa.

**Vitoria Sales:** usar,

**Leonardo Luciano Da Silva:** Eh, eu queria entender agora a parte do portfólio ali.

**Vitoria Sales:** tá? Só um momentinho. M. Falha. Vamos lá.

**Leonardo Luciano Da Silva:** Угуm.

**Vitoria Sales:** Aqui, né? Essa planilha. como que eu faço para preencher? Tá? Então, só recordando que essas informações aqui do portfólio, elas são incluídas. Depois que a gente extrai lá dos relatórios, elas são incluídas aqui, tá? No no Daily Cash. Então, falta eu incluir ali as informações de ontem, que a gente ainda não recebeu a base, tá? Como que como que eu faço aqui alimentar?

**Leonardo Luciano Da Silva:** Pode falar.

**Vitoria Sales:** Todos os dias eu crio, né, uma coluna aqui. Então, fiz a ú a gente tem do dia 19 e a do dia 20 é o que eu vou fazer hoje.

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** E conforme a gente recebe a base ali do time de credit selling, eu venho e anexo a base aqui, tá?

  
  

### **00:43:01**

  

**Vitoria Sales:** Então, isso aqui é uma base. Todas as abinhas aqui são bases dos dias, tá? Então, a última foi do dia 19 que eu recebi ontem e daqui a pouco eu já vou fazer a do dia 20. Então eu anexo aqui a base, tá com contendo ali toda o detalhamento do portfólio. E aí eu peço pro cloud, hoje a gente eu criei um promite ali no cloud e peço para ele extrair aqui, entrar na planilha, comparar,

**Leonardo Luciano Da Silva:** Угу.

**Vitoria Sales:** porque essas são bases, eh, essas essas linhas, elas basicamente são bases comparativas de um dia com o outro, tá? Então, o que que a gente faz aqui? Eu eu pedi pro Oracle, pro Cláudio extrair para mim do relatório ali dando prompit para ele. Pega para mim todo o portfólio não elegível do relatório. Aí ele vai lá, soma e traz. Aí ele traz todas essas linhas para mim que estão em cinza. Daqui, desculpa, todas essas linhas que estão em cinza são puxadas ali do relatório através de fórmulas, tá? Tudo que tá em branco daqui para baixo é o ora que pega para mim,

**Leonardo Luciano Da Silva:** M.

**Vitoria Sales:** porque as informações aqui de baixo elas são informações comparativas.

  
  

### **00:44:12**

  

**Vitoria Sales:** Então ele precisa cruzar a informação. Hoje é dia 20. Ele precisa eh confrontar as informações do dia 19 com o dia 20 para mim trazer qual foi o ACUW, qual foi os juros que a gente teve ali de um dia pro outro, qual foi ali o valor de amortização. Eh, o Isso,

**Leonardo Luciano Da Silva:** tá falando do Cloud.

**Vitoria Sales:** isso é ele que traz pra gente, tá? Não tem fórmula nenhuma aqui, ó. Tanto que você pode ver que tudo que tá em cinza tem fórmula, que são coisas que a gente extrai aqui da base diretamente, só que tudo que tá em branco não tem, não tem fórmula nenhuma, é o cloud que traz ali, tá? Então a gente pede para ele trazer pra gente os juros de um dia do pro outro, a amortização, o quanto de portfólio elegível se tornou elegível de um dia pro outro, vice-versa, quanto quero Well, really. que era elegível, se tornou elegível.

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** E aí ele traz todas essas informações que a gente precisa, que basicamente ele cruza duas bases e traz ali pra gente o comparativo,

**Leonardo Luciano Da Silva:** Entendi.

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** Onde que o time de eh de ser coloca, disponibiliza essa

  
  

### **00:45:13**

  

**Vitoria Sales:** Eles disponibilizam pra gente via slack no canal que a gente tem chamada funding

**Leonardo Luciano Da Silva:** base.

**Vitoria Sales:** scdivos. Não sei se você

**Leonardo Luciano Da Silva:** Ah, não, eu tenho, eu tenho sucesso aí, só para mim saber se era o mesmo.

**Vitoria Sales:** quer

**Leonardo Luciano Da Silva:** Para que saber se era o mesmo lugar? Eh, boa. O esse cálculo de cruel, amortização, portfólio, qual é a premissa que você deu pro CL para ele fazer esse cálculo?

**Vitoria Sales:** deixa eu pegar aqui o meu prompt. Seria mais ou menos o que eu falei para ele, né?

**Leonardo Luciano Da Silva:** Uhum.

**Vitoria Sales:** Eu acho que eu tenho um resuminho aqui do prompt. E se eu buscar aqui na conversa vai tá lá em cima. Aqui é do acru, tá? Então foi isso que eu que eu mandei para ele. Olha, preciso que faça o cálculo aqui é de amortização, desculpa. preciso que faça o cálculo de amortização.

**Leonardo Luciano Da Silva:** M.

**Vitoria Sales:** Aí eu expliquei para ele que a diferença da aba 29 a 30 da coluna de valor presente da sheits. Coloquei o link dela.

**Leonardo Luciano Da Silva:** Угуm.

  
  

### **00:46:22**

  

**Vitoria Sales:** Demonstre também. Pedi no a primeira vez que eu fiz, eu pedi para ele demonstrar cinco exemplos para mim antes de preencher para ver se ele tava fazendo certo, tá? Então, basicamente é isso. O cálculo de amortização não tem muito o que explicar. ele pegar ali, comparar a base de um dia com o outro e ver quanto foi amortizado, o quanto que sumiu ali, tá? Aí tem o prompt aqui, um do portfólio inelegível que tornou elegível. Então eu detalhei para ele a mesma coisa. Preciso que você identifique na aba do dia tal do dia 2930, todos os contratos que na aba do dia 28,29, coluna G, tavam com status de elegível e depois passaram a ser elegíveis. Utilize como critério a coluna A, que possui o número do contrato. Some a coluna do valor presente. Na época eu falei para ele trazer cinco casos ali pra gente validar também, tá?

**Leonardo Luciano Da Silva:** Uhum,

**Vitoria Sales:** Fiz isso com todos.

**Leonardo Luciano Da Silva:** entendi.

**Vitoria Sales:** Basicamente

**Leonardo Luciano Da Silva:** Ah, entendi. Legal. Eh,

**Vitoria Sales:** isso.

**Leonardo Luciano Da Silva:** tá, acho que eu entendi, tá, Vi?

  
  

### **00:47:26**

  

**Leonardo Luciano Da Silva:** Eu vou eu vou estudar esse essa todo esse fluxo para ver se a gente consegue construir alguma coisa mais automatizada para ficar mais fácil para vocês atualizarem isso, tá?

**Vitoria Sales:** Uhum.

**Leonardo Luciano Da Silva:** E fica mais analítico e menos braçal, digamos assim, né?

**Vitoria Sales:** Sim.

**Leonardo Luciano Da Silva:** Eh, você consegue compartilhar comigo eh essa base, inclusive essa base que você cola no portfólio e a base do GPLAN. Se vocês, eu sei que ela é pesada, pode ser. Eu não, não precisa ser atualizada. Só para mim eh saber como que é o modelo, né, para mim eh ter acesso à base plan. a dos extratos eu pego direto ali na FC, mas eh a se você tiver, por exemplo, algum relatório de do que você usa também para extração de fornecedores do site ali do Itaú, um exemplo também me manda, me manda todos esses materiais que eu vou estudar eles para para pensar numa lógica mais automatizada.

**Vitoria Sales:** Tá. Essa de portfólio você só quer a base, né? Você quer ou você quer acessar

**Leonardo Luciano Da Silva:** Quero a planilha, quero essa acesso a essa planilha aí que você tá usando.

**Vitoria Sales:** plan?

**Leonardo Luciano Da Silva:** Eh, e a e a base também, mas a base você salva ela aí ou não?

  
  

### **00:48:40**

  

**Vitoria Sales:** Mas eu deixo salvo aqui, tá? Eu vou salvar daqui a pou de ontem que eu vi que eles mandaram,

**Leonardo Luciano Da Silva:** Ah, tá ótimo.

**Vitoria Sales:** tá? Mas elas ficam, ela fica aqui, a gente salva,

**Leonardo Luciano Da Silva:** Tá bom,

**Vitoria Sales:** eu deixa aqui,

**Leonardo Luciano Da Silva:** tá bom.

**Vitoria Sales:** tá? Então,

**Leonardo Luciano Da Silva:** Beleza.

**Vitoria Sales:** acesso às planilhas é os relatórios que eu utilizo, né? O extrato não precisa,

**Leonardo Luciano Da Silva:** Isso.

**Vitoria Sales:** né?

**Leonardo Luciano Da Silva:** Eh,

**Vitoria Sales:** Do banco.

**Leonardo Luciano Da Silva:** é o extrato já tá dentro da FC lá,

**Vitoria Sales:** Tá, tá aqui dentro. Depois que eu utilizo ele aqui,

**Leonardo Luciano Da Silva:** né?

**Vitoria Sales:** eh, depois que eu utilizo, eh, eu mando ele para um consolidado, tá? Mas aí ele fica um embaixo do outro, fica uma forma bem bruta mesmo,

**Leonardo Luciano Da Silva:** Entendi. Tá bom. Não tem o problema. Beleza, Vi. Era isso. Eh, obrigado,

**Vitoria Sales:** tá?

**Leonardo Luciano Da Silva:** tá? É, eu vou estudar um pouquinho para ver o que eu posso estudar. De qualquer forma, eu sigo fazendo o mapeamento, tá? E eu daí eu jogo pra semana que vem a nossa próxima agenda pra gente seguir passando pelos por todos os processos daí.

**Vitoria Sales:** Fechado. Então,

**Leonardo Luciano Da Silva:** Tá bom? Muito obrigado,

**Vitoria Sales:** combinado.

**Leonardo Luciano Da Silva:** viu, pelo seu tempo.

**Vitoria Sales:** Obrigada a você. Tchau. Tchau, Léo.

  
  

### **A transcrição foi encerrada após 00:49:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr