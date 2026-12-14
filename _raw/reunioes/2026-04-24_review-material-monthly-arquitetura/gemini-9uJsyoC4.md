# ð Observações  

 abr. 24, 2026

## Review Material Monthly Arquitetura

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Review Material Monthly Arquitetura](https://calendar.google.com/calendar/event?eid=MWx1Z3ZhNHBhMGU5YjVobWl1NWszM25wcm4gZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?usp=drive_web&tab=t.ybv97e3z32q4) 

  
  

### Resumo

O encontro focou em resolver bloqueios técnicos e definir indicadores chave de desempenho para a nova arquitetura, destacando a complexidade do *home equity* e o uso de IA para documentação arquitetônica.  
  
**Status Técnico e Isenções UX**  
O problema do token de acesso foi resolvido para liberar o desenvolvimento, e o empacotamento de componentes front-end está sendo igualado entre ambientes para acelerar o *feedback* do ciclo. O time só tem 1 usuário com todas as isenções necessárias para testar a jornada completa, faltando apenas a última política de formalização.  
  
**Definição de KPIs e Metas**  
Os KPIs serão baseados no número de contratos que passam pela nova arquitetura, com meta de 90% para auto *equity* e sem meta definida para originação de *home equity* para este ano. A principal decisão foi adotar as "apólices emitidas" como a métrica padrão para a cotação de seguros, apesar da dependência de fatores externos como a vistoria.  
  
**Documentação e Estratégia de Desenvolvimento**  
Foi demonstrada uma visualização interativa de arquitetura gerada por IA (Cloudinha), sendo levantado o desafio de manter e divulgar o protótipo HTML como documentação de *software*. O grupo concordou em uma abordagem iterativa de ligar a esteira em produção, medir atrito e usar dados reais para priorizar o desenvolvimento de componentes pendentes.

  
  

### Próximas etapas

  - \[Ronaldo Dias\] Acompanhar Seguros: Entrar nas cerimônias do time de Seguros. Apoiar a equipe para garantir foco, dando um deep dive.
  - \[Eduardo Maçan\] Definir Meta Seguros: Checar com Jonatas sobre a meta de contratos assinados ou apólices emitidas. Definir um número inicial para métrica de seguros.
  - \[Eduardo Maçan\] Obter KPIs OA: Enviar mensagem para Jean/G. Solicitar as alavancas e métricas de KPI atualizadas para modernização.
  - \[Eduardo Maçan\] Marcar Nalu Métricas: Marcar Nalu para confirmar o peso das métricas de modernização. Assegurar que os dados serão apresentados.
  - \[Eduardo Maçan\] Conversar Home Equity: Puxar conversa com Ricardo Forcando sobre originação Home Equity. Realizar isso antes de sair de férias.
  - \[Eduardo Maçan\] Entender Slide Tátia: Enviar mensagem para Tatiane para entender o contexto. Esclarecer a mensagem e o objetivo do slide de arquitetura/componentes.
  - \[Aurelio Saraiva\] Enviar Apresentação HTML: Enviar o arquivo HTML da nova apresentação/protótipo. Compartilhar a visualização com a equipe.
  - \[Ronaldo Dias\] Checar Contrato WebPC: Verificar com Icuta o status do contrato com a consultoria WebPC. Analisar a relação contratual para implementação da carterização Auto Equity.
  - \[Ronaldo Dias\] Sessão Nivelamento Conhecimento: Puxar uma sessão tribo para nivelar o conhecimento sobre IA. Trocar pílulas de conhecimento após a entrega inicial de Auto.

  
  

### Detalhes

  - **Status do Token de Acesso e Empacotamento de Componentes:**:  Ronaldo Dias comunicou que o problema com o token de acesso que inspirou em 24 horas foi endereçado, e a Infosc deve liberar o token hoje para que possam continuar. Eduardo Maçan identificou que a dificuldade de renderização dos componentes em produção, onde o front estava com um problema de empacotamento, era o problema central, o qual foi difícil de reproduzir em ambientes de \*staging\*. O time está tentando equalizar a forma como o pacote é gerado em produção e \*staging\* para acelerar o ciclo de \*feedback\*.
  - **Experiência do Usuário e Isenções:**:  Ronaldo Dias informou que ele é a única pessoa na nova experiência que obteve todas as isenções necessárias para teste, incluindo ter o perfil "ouro" aprovado em tudo, exceto pela última política referente a contratos e formalização. Esta última política de formalização, que vem logo após o \*New York Customer\*, envolve consultas de risco como se a pessoa é Politicamente Exposta (PEP) ou possui risco de financiamento ao terrorismo ([00:01:11](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.gqj2gp4qeuok)).
  - **\*\*Visualizador de \*Apps\* e Estrutura da Apresentação:\*\***:  Ronaldo Dias mencionou que o \*backoffice\* e o time de CJ Tools lançaram o visualizador de \*apps\*, e Aurélio Saraiva também lançou algumas \*features\* ([00:01:11](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.gqj2gp4qeuok)). Eduardo Maçan iniciou uma discussão sobre a estrutura da apresentação, listando os tópicos como equipe ISOs, atualizações de seguros, portal de operações (o bloco menos pronto), modernizações em LASA com o time ANLU e anexos, que seriam removidos ([00:02:21](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.pteec7uav3dn)).
  - **Indicadores Chave de Desempenho (KPIs) para a Nova Arquitetura:**:  O grupo definiu que os KPIs seriam o número de contratos que passaram pela nova arquitetura, começando com auto \*equity\* (0% na nova arquitetura, meta de 90% até o final do ano) e originação de \*home equity\* (0% na nova arquitetura, sem meta definida para o ano). O consignado também está 100% na arquitetura legada, sendo que apenas o \*lead form\* está passando pela nova arquitetura, e não a jornada completa ([00:03:30](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.5grax7h2mco2)) ([00:07:56](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.hsfypmm3x2bn)).
  - **Estratégia para o Time de Seguros e Presencial:**:  Ronaldo Dias planeja se incluir nas cerimônias do time de seguros para apoiar e ter um \*deep dive\* nas atividades, já que essa é a próxima data crítica após o auto \*equity\*. O grupo discutiu o valor de um encontro presencial; Ronaldo Dias expressou preocupação com o tempo de deslocamento, mas concordou que a validade do encontro aumenta se todos ficarem hospedados perto para maximizar o tempo útil ([00:04:45](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.43y1si6i9c9g)).
  - **Discussão sobre Métricas de Contratos e Consignado:**:  Eduardo Maçan reiterou que os KPIs são baseados no número de contratos que passam pelas novas arquiteturas. Foi notado que, embora haja um alto volume anual de contratos consignados (300.000), o valor é menor do que o de \*home equity\*, o que torna o número enganoso para uma métrica única ([00:07:56](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.hsfypmm3x2bn)). Consignado foi incluído na métrica para evitar que o total de modernização saísse do zero, pois ele já utiliza a nova arquitetura em certa medida ([00:16:47](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.10pfvxhvu90d)).
  - **Definição de Métricas e Metas para Seguros:**:  O grupo reconheceu que não havia uma meta estabelecida para cotação de seguros, especificamente para contratos assinados pela nova jornada ([00:09:14](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.sed4xut4sfs5)). Eduardo Maçan mencionou que uma meta mínima de 25% poderia ser considerada, focada no autosserviço ([00:10:08](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.bz9i8pjhaze2)). Aurélio Saraiva notou que a nova arquitetura de seguros não está totalmente focada em autosserviço, e a métrica ideal seria "apólices emitidas" ao invés de "contratos assinados" ([00:11:24](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.21y4kqj2b91x)).
  - **Desafio da Vistoria na Emissão da Apólice de Seguros:**:  Ronaldo Dias levantou a preocupação de que a apólice emitida depende da vistoria do veículo, que é um fator externo realizado pela seguradora, o que poderia tornar a apólice emitida uma métrica imperfeita ([00:11:24](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.21y4kqj2b91x)). Eduardo Maçan e Aurélio Saraiva explicaram que a métrica se baseia na contagem das aplicações (laps) concluídas em seguros dentro da nova arquitetura, em comparação com as apólices emitidas, sendo a métrica de "apólices emitidas" o padrão usado ([00:13:21](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.3xb4cfjlhwg8)).
  - **Ajustes e Contatos para Definição de Metas de Seguros e Reestruturação:**:  Eduardo Maçan planeja contatar Jonathas para definir um número para a meta de seguros, mesmo que seja preliminar, e também falar com Nalu sobre a inclusão da modernização de SMS e os pesos da métrica final ([00:14:35](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.lazl3md4xm1)). Ronaldo Dias alertou para o fato de que a meta de contratos reestruturados deve ser nivelada, pois a iniciativa pode não cobrir a adaptação em todos os produtos, como Auto Fin e Home Equity ([00:24:16](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.6l9ic8gi8ybi)).
  - **\*\*Preocupações com \*Home Equity\* e a Necessidade de Produto Dedicado:\*\***:  Aurélio Saraiva expressou preocupação com a originação de \*home equity\*, sugerindo que o foco principal deve permanecer em auto \*equity\* devido à quantidade de trabalho pendente ([00:25:26](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.44ssixk0t6sz)). Eles concluíram que para começar qualquer coisa relacionada a \*home equity\* no Q4, é crucial que o time de Produto comece a mapear o fluxo de trabalho, que é complexo e envolve muitos "processos fantasmas" e demandas não estruturadas ([00:27:34](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.hce04zb8gqp7)).
  - **\*\*Status da Esteira de Auto \*Equity\* e Próximos Passos:\*\***:  A esteira de auto \*equity\* está com o código em produção, e as modificações necessárias para isso foram concluídas. O próximo passo é ajustar os detalhes para começar a direcionar pessoas reais para a esteira ([00:31:13](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.bhrdfadp1sja)). O grupo discutiu um slide que detalhava as plataformas usadas nas etapas da jornada (\*Decision Engine\*, documentos) para ilustrar os elementos de arquitetura acionados ([00:33:52](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.fzfciksx20gs)).
  - **Abordagem Iterativa e Priorização de Desenvolvimento:**:  O grupo concordou em adotar um ciclo iterativo de expansão: ligar a esteira em produção, medir, observar fricções e usar dados reais para priorizar o desenvolvimento de adaptações e componentes pendentes. Essa priorização guiada por dados ajudará a determinar o que é necessário para maximizar o número de contratos atendidos ([00:37:18](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.3zoq6e7x7pv3)).
  - **Visualização da Jornada e Arquitetura com Ferramentas de IA:**:  Aurélio Saraiva demonstrou uma visualização gerada por IA (Cloudinha) que detalha a arquitetura, as jornadas (web e agente) e os componentes principais, incluindo a capacidade de troca de canal sem perder o contexto ([00:39:58](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.fquzisminkqg)). A visualização também mostra etapas bloqueadas e a interação entre telas e componentes ativados ([00:42:03](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.95xrph3l0lpg)).
  - **Desafio da Manutenção e Divulgação de Documentação Interativa:**:  Eduardo Maçan e Ronaldo Dias reconheceram o alto nível de detalhe e a utilidade do protótipo navegável gerado por Aurélio Saraiva, notando que o formato HTML é muito superior a slides tradicionais ([00:43:17](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.f0gshp53q6mu)). O desafio levantado é como manter e divulgar esse material como documentação de software, possivelmente publicando-o em um local acessível, como o Confluence, ao invés de apenas enviá-lo como arquivo ([00:45:21](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.nhaynn29005t)).
  - **Considerações sobre a Carterização e a Contratação da Web PC:**:  O time concordou que a carterização (distribuição em escala) é um problema secundário que não impede o início dos testes e que pode ser resolvido com soluções existentes (Zorro, CRM Bridge) ([00:47:10](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.7jkd87glyprf)). Ronaldo Dias e Eduardo Maçan discutiram a necessidade de entender como fica a relação e o contrato com a consultoria Web PC, pois o envolvimento deles será necessário para implementar a carterização de auto \*equity\*, e o contrato do consultor Cuta está terminando ([00:49:10](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.rf7hozwqvyxt)).
  - **Nivelamento de Conhecimento e Uso de IA:**:  Aurélio Saraiva destacou a velocidade de desenvolvimento possibilitada pelo uso correto de IA, mencionando que a criação de boa parte das informações para o portal de operações foi feita em menos de 24 horas ([00:51:21](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.3seiz0399lc7)). Ronaldo Dias propôs uma sessão de nivelamento de conhecimento para toda a tribo, pois percebeu diferentes níveis de maturidade no uso da IA, com alguns times usando-a apenas como \*Stack Overflow\* ao invés de buscar eficiência ([00:53:02](https://docs.google.com/document/d/1RmJajgJe3oQDb15z8qOmb0JptFEh0v7mue49uJsyoC4/edit?ouid=108913238464406425154#heading=h.ls5bnbh5ky57)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1YeBATZ4qpqNMsHYR4imDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 24 de abr. de 2026

## Review Material Monthly Arquitetura - Transcrição

### 00:00:00

   
**Ronaldo Dias:** Se você não usa o token de acesso em 24 horas, ele inspira. Aí a gente teve que pedir para revalidar o token. Então abri a gente abriu o chamado para Infosc ontem que hoje eles já devem liberar. Vamos ver se seguimos aí até o fim agora. Aparentemente tá renderezando agora os  
**Eduardo Maçan:** Tá.  
**Ronaldo Dias:** componentes  
**Eduardo Maçan:** Então, o problema era com com em suma, tá? com com empacotamento de cara,  
**Ronaldo Dias:** do front.  
**Eduardo Maçan:** esse é um até o meu projetinho pessoal lá que eu uso para aprender sofre com isso, porque tem um lance de client, server side, o server component, client, não sei o que, não sei o qu. E às vezes ele faz e não aparece em produção, aparece só em dev.  
**Ronaldo Dias:** É, o Mateus quebrou a cabeça, ele falou assim: "Nossa, pior que putz, em stage tudo funciona, mas como é que eu reproduzo esse ambiente aqui?" E aí ele quebrou um pouco a cabelo, que tentou ajustar algumas vezes,  
**Eduardo Maçan:** Угу.  
**Ronaldo Dias:** não tava dando certo. Ele tentou equalizar para ficar a a mesma forma que gera o pacote em produção, gerar em stage para ele poder ter um ciclo de feedback mais rápido, porque em produção ele ainda tinha que subir e pedir para eu testar.  
   
 

### 00:01:11

   
**Ronaldo Dias:** Eu tinha que ir lá e testar porque eu sou eu só eu que tô na experiência nova ali, né? Testando os usuários. a galera foi tudo negada ou não conseguiu ter todas as isenções. O meu usuário teve.  
**Eduardo Maçan:** Ah, é patrão  
**Ronaldo Dias:** Então aí eu eu virei ainda não sabemos porque tem a última política,  
**Eduardo Maçan:** ouro.  
**Ronaldo Dias:** mas até o perfil ouro eu tô aprovado em tudo.  
**Eduardo Maçan:** Qual que é a última política?  
**Ronaldo Dias:** É o que o pessoal chama de contratos, né?  
**Eduardo Maçan:** Ah,  
**Ronaldo Dias:** formalização é logo depois do New York  
**Eduardo Maçan:** tá. Que é?  
**Ronaldo Dias:** Customer.  
**Eduardo Maçan:** Uhum. No customer é que vai pegar coisas em birô,  
**Ronaldo Dias:** Isso é,  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** ele consulta se eu sou PEP, se tem alguma, sei lá, risco de financiamento a terrorismo, ele vê esse tipo de coisa. Eu não sei se você viu o backoffice, o time de CJ Tools lançou já a o visualizador de de apps e o Aurélio lançou umas features também. Tá ficando bem interessante já, viu? Para  
**Eduardo Maçan:** Então, era isso que eu queria falar com a eh pra gente colocar porque  
**Ronaldo Dias:** uso.  
**Eduardo Maçan:** a Vamos lá, vamos repassar aqui a a apresentação.  
   
 

### 00:02:21

   
**Ronaldo Dias:** Aham.  
**Eduardo Maçan:** Deixa eu compartilhar.  
**Ronaldo Dias:** Vou focar. Eu fui, fui te dando updates,  
**Eduardo Maçan:** Não,  
**Ronaldo Dias:** fugi do do  
**Eduardo Maçan:** pois é. Eh, tanto que eu até já liguei a tinha esquecido de ligar a as notas aqui  
**Ronaldo Dias:** tópico.  
**Eduardo Maçan:** do Você tá Ah, você voltou. Você tava aí? Você tava ouvindo?  
**Ronaldo Dias:** Ai, tô te vendo e tô te  
**Eduardo Maçan:** Tá. Não, você deu uma travada aqui para mim,  
**Ronaldo Dias:** ouvindo.  
**Eduardo Maçan:** eu não sabia se eu se eu tinha.  
**Apresentação de Eduardo Maçan:** Er  
**Eduardo Maçan:** Bom, vamos lá. Então, equipe ISOs, atualizações de auto atualizações de seguros, o portal de operações, esse é o bloco que tá acho que menos pronto todos. Ah, aí modernizações em LASA lá com o time da ANLU e anexos aqui.  
**Ronaldo Dias:** О.  
**Eduardo Maçan:** Acho que eu vou tirar esse esse anexos daí que não faz menor sentido. Deixa eu deixa eu abrir uma outra uma outra aba aqui. Pronto. Anexos não faz o menor sentido, só que ele obviamente não renderiza de novo, né?  
   
 

### 00:03:30

   
**Eduardo Maçan:** enquanto enquanto você modifica enquanto ele tá apresentando. Ah, então aí primeiro de OAS, né, que são as cape lá, as alavancas da da nova arquitetura que a gente combinou seriam o o número de contratos que passaram pela nova  
**Ronaldo Dias:** M.  
**Eduardo Maçan:** arquitetura. Então, assim, eh, pela nova jornada, né, o first low. Hoje tá 100% na legada, 0% na nova arquitetura. a meta no final do é chegar em 90% no final do ano.  
**Ronaldo Dias:** Isso.  
**Eduardo Maçan:** Eh, originação de home equity 100% zero. A gente ainda não tem uma meta para pro para para esse ano porque a gente não tá olhando para home  
**Ronaldo Dias:** Så  
**Eduardo Maçan:** ainda. Eh, é consignado aí é lá com a com a na Lu seguros e 100% na legada. Acho que eh aqui eu acho que a a é zero ainda na nova arquitetura, né? E você tá acompanhando essa, como é que tá lá na Eu sei que tem 25% passando pela, mas é não é pela  
**Ronaldo Dias:** É o lead form. É só o lead form. É.  
**Eduardo Maçan:** F.  
   
 

### 00:04:45

   
**Ronaldo Dias:** Eh, eu tô ali, conversei ontem até com o Rafa, né? ele tinha voltado de férias ali para pegar uns updates, tudo. Eu vou começar a dar um zoom que nem eu fiz em alto, eu pedia para mim incluir nas deles. outras cerimônias até para garantir o foco, né? Mas eu vou entrar nas deles para tentar apoiar, dar um deep dive, ficar mais perto, porque é é a nossa próxima data eh acirrada, né? Eh, a gente teve a de alto, agora vai ter a de seguros e aí eles já estão no modo warum ali, tá?  
**Eduardo Maçan:** É tanto que tanto que eu a gente eles pediram para trazer fazer as pessoas aqui antes do do  
**Ronaldo Dias:** Eu eu tenho uma leitura  
**Eduardo Maçan:** Imperson. Eh, eu aprovei  
**Ronaldo Dias:** meio controversa desse dessa desse presencial, mas já tá tudo movimentado, então vamos que vamos, porque eu tenho receio de minha leitura, tá? É muito mais fácil eu dar uma esticada em casa e a gente talvez tá num com todo mundo conversando, porque no presencial eu tenho um limite de tempo. Eh, eu tenho tempo de deslocamento para ir, eu tenho deslocamento para voltar. Então isso acaba consumindo o tempo útil do dia,  
**Eduardo Maçan:** É bom, eles pediram.  
   
 

### 00:05:58

   
**Eduardo Maçan:** Eu achei que eu eu o que que eu pensei,  
**Ronaldo Dias:** mas  
**Eduardo Maçan:** né? Eh, se eles estão pedindo, se eles concordaram entre em fazer isso, se eles acham que estarem juntos vai ser uma coisa de boa ali paraa construção do  
**Ronaldo Dias:** isso  
**Eduardo Maçan:** do time e do e do foco, eu falei: "Ah, vamos  
**Ronaldo Dias:** acho que é, acho que é legal pelo teste,  
**Eduardo Maçan:** experimentar  
**Ronaldo Dias:** mas eu tenho um pouco desse É, pode ser que eu não sou um bom baseline, porque eu levo duas horas para chegar na críticas. Então,  
**Eduardo Maçan:** também,  
**Ronaldo Dias:** então talvez eu não sou um bom baseline, mas eu concordo. O presencial é o presencial flui melhor para algumas coisas,  
**Eduardo Maçan:** mas a ideia é Mas daí que o pessoal vai ficar todo no hotel,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** né?  
**Ronaldo Dias:** Ah, então aí fica melhor. Aí fica melhor. Então, provavelmente o hotel é perto,  
**Eduardo Maçan:** Aí eles vão, é,  
**Ronaldo Dias:** vão juntos.  
**Eduardo Maçan:** tanto que tanto que a o dilema era a pessoa que tá na cidade de São Paulo, se a gente ia dar o Eu eu tava falando que assim, o cara acho que mora na Barra Fundo, eu tava sugerindo que a gente eh reembolsasse ou colocasse ele no Uber corporativo para ele ir voltar para casa.  
   
 

### 00:07:00

   
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** Sim.  
**Eduardo Maçan:** parece o pessoal de People disse que provavelmente seria mais fácil dar o ajuda de custo eh do Imperson lá. Eh,  
**Ronaldo Dias:** Uhum.  
**Eduardo Maçan:** então eu quero pegar um Airbnb, alguma coisa assim ali perto ou ficar no hotel. Mas a ideia é que tá todo mundo de acesso e junto por bastante tempo.  
**Ronaldo Dias:** Ah, nesse ponto, se tá todo mundo perto, aí desconta o fator deslocamento. Eu acho que aí é é mais válido, tá? A minha preocupação era justamente esse ponto. Putz, tem alguém que mora longe, tá em São Paulo, 2 horas para ir voltar, a pessoa vai botar essa conta, né? Sei lá, se ela ia ficar até, sei lá, ia dar uma esticada, ia ficar até às poderia trabalhar até umas 10 da noite ali se fosse para dar um gás muito forte. Eh, ela talvez vai botar na conta que ela vai até às 8, porque ela vai ter mais duas horas para chegar em casa, né? Mas perto funciona bem,  
**Eduardo Maçan:** Bo vô Vou vou voltar aqui pro pro para pro Aurélio aí.  
**Ronaldo Dias:** eu acho.  
**Eduardo Maçan:** Bom dia, Aurélio que se juntou aosco.  
**Aurelio Saraiva:** E aí, bom dia,  
   
 

### 00:07:56

   
**Ronaldo Dias:** Bom dia,  
**Eduardo Maçan:** Falando aqui eh dando uma repassada aqui. A estrutura que tava montando é a seguinte, o Ricardo quis falar de métrica primeiro, então a gente vai mostrar os K eyes ali pro Sérgio que a gente escolheu, que basicamente são a a o número de contratos que passam na nas novas arquiteturas. Então,  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** aí a gente tava falando aqui, né, que a nova arquitetura eh de auto equity aqui, nova jornada hoje tem zero passando e 100% no legado,  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** que a nossa meta pro ano era chegar em 90%. Eh, e aí, eh, tem algum tem um alguns pesos que foram sugeridos aqui, né, para essa para essas para calcular uma média e um e um número único de evolução. Então, e depois eu explico um pouquinho mais à frente. Home equity e 0 100, só que a gente não tem uma meta definida ainda. A gente nem olhou para homec, a gente nem sabe ainda se quanto que é só no segundo semestre que a gente vai olhar para isso. Eh, tem aqui um volume anual que foi levantado por eh de contratos, né? Eh, acho que não número de contratos não em valor deles, porque assim, 300.000 contratos de consignado, né?  
   
 

### 00:09:14

   
**Eduardo Maçan:** Só que o valor do consignado é bem menor do que home, posso dizer. Então isso aqui é um número meio enganoso no final das contas,  
**Aurelio Saraiva:** Sì.  
**Ronaldo Dias:** Mas eu tô Ah, é que a first lou,  
**Eduardo Maçan:** mas  
**Ronaldo Dias:** né? É que eu tô achando de home baixo. Home faz uns 500 contratos por mês,  
**Eduardo Maçan:** Foi  
**Ronaldo Dias:** mas é somando, somando tudo. Tem top no meio.  
**Eduardo Maçan:** slow.  
**Ronaldo Dias:** Pode ser que  
**Aurelio Saraiva:** Eh, não, eh, sem top, tá?  
**Eduardo Maçan:** E e Topap.  
**Ronaldo Dias:** é reestruturação,  
**Eduardo Maçan:** A gente tem uma outra aqui, né,  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** que eu combinei com anal.  
**Aurelio Saraiva:** top foi unificado, foi unificado lá em  
**Ronaldo Dias:** né? Boa.  
**Eduardo Maçan:** Então aí o TE consignado. Eh, não tem essa questão de arquitetura legada e nova arquitetura,  
**Aurelio Saraiva:** respiração.  
**Eduardo Maçan:** porque eles basicamente já têm uma nova arquitetura. A cotação de seguros, né? Eh, contratos assinados pela nova jornada. Isso daqui é um ponto que a gente tem que ver, porque acho que a gente, eu não me lembro da gente ter estabelecido um número aqui para seguros.  
   
 

### 00:10:08

   
**Aurelio Saraiva:** Não, eu não lembro da gente que ter feito esse esse exercício não, né? Que o time de seguros tinha que passar essa essa médica pra gente, né? A gente não tinha essa informação,  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** acho que a gente vai ter que dar uma corrida para atualizar isso daqui, eh, ou colocar o nosso melhor nosso best guess, porque se eu não me engano, são 25% dos do dos contratos que tem de seguros que que são feitos em alto serverviço. Hoje eu acho que assim a a no mínimo 25%  
**Aurelio Saraiva:** M  
**Eduardo Maçan:** seria a nossa meta, né? Tipo fazer todo o autoserviço pela nova plataforma e aí começar a tombar o o que não é autoserviço para cá, né?  
**Aurelio Saraiva:** tá falando de seguros.  
**Eduardo Maçan:** Segur-se.  
**Aurelio Saraiva:** Eh, não sei, tá? Eu não sei como é que tá a realidade lá para dizer se isso é factivo, né?  
**Eduardo Maçan:** É, vou eu vou checar com o o Jonatas isso daqui pra gente poder colocar essa realmente a gente  
**Aurelio Saraiva:** Até porque, tá, eh,  
**Eduardo Maçan:** tá  
   
 

### 00:11:24

   
**Aurelio Saraiva:** a nova arquitetura de seguro, ela não tá focada em a serviço, né? Esse é um ponto bastante importante, né?  
**Eduardo Maçan:** tá assim vendo  
**Aurelio Saraiva:** Hã, é,  
**Eduardo Maçan:** online.  
**Aurelio Saraiva:** é vendo online, mas eh até um certo ponto, né? Depois de certo ponto é tudo manual, né?  
**Eduardo Maçan:** Ah, não. Pois é, mas isso a gente coloca aqui, né, que é eh é, não sei se não seria contratos assinados aqui. A gente eu tenho que mudar o termo aqui só para dizer  
**Aurelio Saraiva:** É a policemitidas, né?  
**Eduardo Maçan:** que é porque  
**Aurelio Saraiva:** Tem que ser tipo o termo, o termo,  
**Eduardo Maçan:** mesmo é eu eu Pois é,  
**Aurelio Saraiva:** o termo correto é é a póliemita, não contrata nada.  
**Eduardo Maçan:** eu boa. Deixa eu alterar isso daqui também. Eh, pegar outra aqui. Depois eu dou um refresh. cotação de seguros seria  
**Ronaldo Dias:** A a BU trabalha com a com a pollice mesmo, porque tem aquele fator da vistoria que já foge um pouco do nosso controle, que ela pode ocorrer pós ali, né?  
   
 

### 00:12:26

   
**Aurelio Saraiva:** Não entendi o ponto.  
**Ronaldo Dias:** Não, não tem eh posso estar enganada aqui, mas tem um conceito lá que se eu não me engano que assim,  
**Aurelio Saraiva:** Ja.  
**Ronaldo Dias:** a gente faz todo o processo de eh cotação de seguro, tudo mais, o cliente deu aceito, enviou o que tinha que enviar e a gente manda pra seguradora. Só que aí depois tem uma parte que alguns clientes precisam passar, que é a vistoria do veículo. Eh,  
**Aurelio Saraiva:** Uhum.  
**Ronaldo Dias:** isso é necessário paraa emissão da pollice e em teoria esse é um trabalho que deveria ser feito pela seguradora. a gente faz meio que um pingpong ali para tentar empurrar,  
**Aurelio Saraiva:** Isso é é não é feito pela não.  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** Esse trabalho é feito pela seguradora,  
**Ronaldo Dias:** Isso.  
**Aurelio Saraiva:** tá?  
**Ronaldo Dias:** Mas a gente ainda faz um certo pingpong para empurrar quando o cliente não avança. Eh,  
**Aurelio Saraiva:** Isso.  
**Ronaldo Dias:** e aí só depois você tem a  
**Aurelio Saraiva:** Mas é o mas é um processo só de ajudar a agendar,  
**Ronaldo Dias:** police,  
**Aurelio Saraiva:** instrução de local, coisas assim, sabe? Eh, tipo, eh, o que o time faz, nada que uma I não poderia fazer de conversa.  
   
 

### 00:13:21

   
**Ronaldo Dias:** certo? É, então o meu rece é associar com com a pólice emitida que tem essa dependência do da vistoria e você não teria um proxy melhor um pouco antes disso? Será? Fechamos o nosso pacotinho aqui antes de para mandar pra seguradora, por exemplo.  
**Aurelio Saraiva:** é que essa é a métrica que é que que é usada hoje,  
**Ronaldo Dias:** Já ver acompanho mesmo.  
**Aurelio Saraiva:** né? Eh, cara,  
**Ronaldo Dias:** Tá.  
**Aurelio Saraiva:** é sempre baseado em a poliemida, né?  
**Eduardo Maçan:** É porque assim,  
**Ronaldo Dias:** Tá.  
**Eduardo Maçan:** a nova arquitetura ela vai,  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** pelo que eu entendi, assim, depois da da gente coletar todos os dados lá em seguros, eh, vai ter o etapa manual, que é a etapa em que o consultor, um consultor manda isso. Isso para faz a transmissão, a transmissão em D manual lá e ele vai pegar o a pollice que foi emitida, etc. e vai salvar na lap document, etc. E vai encerrar ela como dan ali, né? Essa vai ser a nossa contagem, né? Porque ela foi aquela a aquela lap foi application foi criada e dada como concluída dentro da nova arquitetura.  
   
 

### 00:14:35

   
**Eduardo Maçan:** Quer dizer, arquitetura antiga acho que não usa não não usa lápis. Então assim, a gente vai ter o número de lápis que foram concluídas em seguros versus o número de apólices emitidas lá na Pogm, né?  
**Ronaldo Dias:** О.  
**Eduardo Maçan:** Então agora preciso entender qual que é o potencial disso pra gente colocar aqui, né, na meta. Eu vou puxar o Jonathan para falar para para botar um número nisso daqui, mesmo que a gente tenha que revisar depois. que acho que eu comi bola nessa eh nessa parte do trabalho aqui. Eh, deixa eu deixar aqui um comentário, então na Deixa eu ver comentário. Comente. Tá, deixei uma, marquei já o o diometras ali para me ajudar com isso. Ah, vamos lá. E daí, assim, isso daqui foi uma coisa que o que foi incluída como modernização, mas assim de uma maneira mais eh secundária, né, que é a as páginas que tão no nos SMSs diversos versus as páginas que estão no novo SMS que vai ser contratado ali, que eu acho que é aquele webflow lá, esqueci o nome dele, eh, com peso menor, né? H aqui agora essa história do peso eu eu vou marcar na Lu também porque faz sentido a gente ter essa isso apresentado aqui.  
   
 

### 00:16:47

   
**Eduardo Maçan:** marcar ela. Ah. A menos que a gente esteja falando de de usar migrar paraa orquestração nele, que ele tem uma orquestração própria, né?  
**Aurelio Saraiva:** Eh seguros,  
**Eduardo Maçan:** Não,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** desculpa,  
**Ronaldo Dias:** Não, não consegui  
**Eduardo Maçan:** eu tô pulado para conseguir nada de  
**Ronaldo Dias:** nada.  
**Aurelio Saraiva:** Não, não, não. A gente, o consignado ele tá aí,  
**Eduardo Maçan:** volta.  
**Aurelio Saraiva:** ele ele ele foi pra gente não sair do zero, sabe? Você, porque assim, is tudo isso aí gera uma métrica final depois, tá? Que é uma uma única métrica.  
**Eduardo Maçan:** Sim.  
**Aurelio Saraiva:** E a gente tinha uma métrica ali que é eh quantos contratos estão passando pela nova estrutura versus a estrutura antiga, tá? em termos gerais, independente independente do se autoe act ou não, ou seja, dentro da nova arquitetura componente de plataforma, né, qual o total de tá utilizando ali, tá? Então, pra gente não sair do zero, a gente trouxe consignado aqui, porque tá dentro da nova arquitetura. Por mais que tenha ajuste para ser feito, né, não significa que a gente tá saindo do zero, sabe?  
   
 

### 00:18:09

   
**Eduardo Maçan:** Entendi.  
**Aurelio Saraiva:** Por isso que foi colocado aí, tá? E aí não tem métrica mesmo, tá? Não tem métrica de de alcance porque 100% tá passando por lá.  
**Eduardo Maçan:** E eu porque eu tirei, eu inclusive tirei eh aqui também tinha originalmente o autofim. Aí eu achei que não fazia sentido ter alto fim.  
**Aurelio Saraiva:** Eh, quando você quer eh se você quer analisar qual que é o percentual de contrato sendo originado numa esteira nova na na modernização uma eh estrutura antiga, né? Você teria que ter alto fim aqui para compor a métrica. Por quê? Porque a hora que você coloca o autofim, né? Eh, o percentual ele vai baixar. Porque imagina o seguinte, eh, você pode ter um percentual, a o total da modernização de contratos emitidos na nova arquitetura saiu para 100%. Só que aí você coloca mais um produto que não tá na modernização, então ele vai cair de 100 para 80%, por exemplo, né? Porque eh é muito mais para para ter uma eh coerência  
**Eduardo Maçan:** Ah.  
**Aurelio Saraiva:** nos números, né, e não ficar um número puramente temporal, né?  
   
 

### 00:19:23

   
**Aurelio Saraiva:** Ou seja, né? É é só para essa iniciativa, né? Mas se eu se eu acrescentar mais produtos, né? Acreditas, eu vou ver que esse número ele muda, né?  
**Eduardo Maçan:** É, vai se a gente acrescentar mais, mas aí a gente teria colocar home finim também. Events,  
**Ronaldo Dias:** RS, todos os produtos,  
**Eduardo Maçan:** eu acho.  
**Aurelio Saraiva:** Só que esses outros produtos,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** é, esses outros produtos não passam por nada, né? Então,  
**Eduardo Maçan:** então, pois é, então sei lá, acho que eu vou tirar pelo menos por aí.  
**Aurelio Saraiva:** não, não, beleza. Eh, aí é é detalhe  
**Eduardo Maçan:** Eh,  
**Aurelio Saraiva:** só.  
**Eduardo Maçan:** pelo menos aqui eu vou deixar isso, vou manter desse dessa maneira. Eh, e aí, contratos reestruturados. Esse daqui foi uma coisa que eu combinei com a com a Nalu também da gente colocar separado contratos reestruturados e contratos cedidos, porque esse contratos reestruturados é uma meio que uma métrica compartilhada entre as duas frentes, né?  
   
 

### 00:20:19

   
**Eduardo Maçan:** Ah, ah, e contratos cedidos é tudo ali que passa por L service. Contratos reestruturados, ele passa pelas nossas duas iniciativas, Lon Service e aqui, né? Então eu achei que que isso merecia ter duas métricas em separado.  
**Aurelio Saraiva:** Não, pera aí. Não, não entendi.  
**Eduardo Maçan:** Estruturação de contratos.  
**Aurelio Saraiva:** Contratos.  
**Eduardo Maçan:** Não, eu acho que não é uma métrica que é só de low a service. Ela também passa pela nossa esteira, né?  
**Aurelio Saraiva:** Sim, sim. Existe esse essa iniciativa é uma dependência de ela depende de auto  
**Eduardo Maçan:** Então eu coloquei, eu pedi para separar,  
**Aurelio Saraiva:** equity,  
**Eduardo Maçan:** senão vai seria só contratos cedidos, né? Vamos colocar contratos reestruturados. Eh,  
**Aurelio Saraiva:** mas já tava já tava separado já reestruturado os exceditos já desde o começo  
**Eduardo Maçan:** já tava  
**Aurelio Saraiva:** assim deveria desde o começo a tava tava separado já.  
**Eduardo Maçan:** então  
**Aurelio Saraiva:** O que acontece é que, se eu não me engano, a gente tinha removido era o contrato títulos, porque o, se eu não me engano, a Luco tinha conversado com o Fábio Margulhi, né, e viu que era seria muito complexo gerar médicas,  
   
 

### 00:21:35

   
**Eduardo Maçan:** é gozado,  
**Aurelio Saraiva:** né,  
**Eduardo Maçan:** porque eu pedi para ele gerar esse Esse slide aqui é a partir de uma eh de uma planilhazinha que a  
**Ronaldo Dias:** M.  
**Eduardo Maçan:** própria Nalu compôs ali, mas eu  
**Aurelio Saraiva:** tá?  
**Eduardo Maçan:** vou  
**Aurelio Saraiva:** É, eu acho que vai faz só um double check, tá? Não sei se foi se foi modificado, tá?  
**Eduardo Maçan:** ela  
**Aurelio Saraiva:** Eh, na dúvida, tá? Ô, Maça, eu acho que vale dar um ping no G, tá? E pede para ele passar, cara, as alavancas e e as métricas do KPI de modernização para ver o que que ele tem lá, porque ele ele é a fonte da verdade agora de informação, porque a gente já passou todos os detalhes para eles, né?  
**Eduardo Maçan:** Tá, já até vou mandar  
**Aurelio Saraiva:** Só, só para não gerar talvez divergência, sabe? O que que o Sérgio tem de informação a nível de com Jean, né, com as métricas, né? E a gente tá levando às vezes eh olhando para um material que talvez não tá tão recente, né? Já foi, teve outras interações aí e mudou, né?  
   
 

### 00:22:31

   
**Aurelio Saraiva:** Não sei. Minha maior sugestão, tá?  
**Eduardo Maçan:** Tá, eu vou mandar uma mensagem para ele aqui.  
**Aurelio Saraiva:** PR  
**Ronaldo Dias:** El  
**Eduardo Maçan:** Eh, como é que você se referiu mesmo? Quais foram as os KPI de OA? modernização de arquitetura que você está acompanhando.  
**Ronaldo Dias:** Ó, tem na intranet, não sei se tá atualizado, mas tá bem diferente. Aí, pessoal, eu não sei se abre assim, tá? Mas o link para mim tá desse jeito. Ele fica no menu lateral quando eu abro uma guia nova. É que tá em confirmação, em definição lá. Tá  
**Eduardo Maçan:** Eh  
**Ronaldo Dias:** spritado.  
**Eduardo Maçan:** Não, pois é, esse tá tá tudo em definição, na verdade. É, é esse primeiro aqui, modernizar nossa arquitetura de tecnologia, porcentagem de contratos com clientes feitos na nova arquitetura.  
**Ronaldo Dias:** Tecnologia.  
**Eduardo Maçan:** Eh, esse é o É,  
**Ronaldo Dias:** É a primeira linha dele ali.  
**Eduardo Maçan:** é isso aqui que a gente tá é eh porque  
**Ronaldo Dias:** É que a que a gente splitou lá, tá numa linha única em construção,  
**Eduardo Maçan:** assim,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** eh, isso daqui são os números que vão compor aquela e aquele número com esses pesos.  
   
 

### 00:24:16

   
**Eduardo Maçan:** Aquele número vai ser uma média desses desses pesos  
**Ronaldo Dias:** Acho que só um ponto, quando a gente definir a meta da dos contratos reestruturados,  
**Eduardo Maçan:** aqui.  
**Ronaldo Dias:** eh, eu não sei o quanto a iniciativa de reestruturação tá prevendo todos os produtos ou teria a capacidade de passar por todos os produtos.  
**Eduardo Maçan:** Eu acho que  
**Ronaldo Dias:** Então, talvez tem que nivelar esse esforço. Tá mais comal ali, mas é importante ter isso porque a gente não tá prevendo esforço de adaptação,  
**Eduardo Maçan:** vai  
**Ronaldo Dias:** eh, por exemplo, em Altofim, eh, em homeit, onde tem reestruturação, né? A gente vai adaptar para receber essa esteira no no  
**Aurelio Saraiva:** Isso.  
**Ronaldo Dias:** equit.  
**Aurelio Saraiva:** Mas é o ponto é que, por exemplo, a gente for fazer topup, tá? Eh, topup são contrários já existente. Teoricamente todo mundo tem autenticação. Se eu coloco o top na esteira de autoec modernização, eu consigo transferir 100% de todos os topup para dentro da nova esteira de de originação,  
**Ronaldo Dias:** Isso pro pro novo autoecut.  
**Aurelio Saraiva:** sabe?  
**Ronaldo Dias:** Sim, mas sei lá, Autofim, eu nem acho nem Autofim não tem top, né?  
   
 

### 00:25:26

   
**Ronaldo Dias:** Mas Rom, por exemplo, não tá previsto nada na BU lá para adaptar isso,  
**Aurelio Saraiva:** Isso não, Romex eu acho que não.  
**Ronaldo Dias:** para receber.  
**Aurelio Saraiva:** Tá RX, eu acho que não tem  
**Ronaldo Dias:** Por isso que eu Por isso que eu falei para na hora de definir a meta delimitar o escopo pro para onde a  
**Eduardo Maçan:** É, a gente não tá  
**Aurelio Saraiva:** nada.  
**Ronaldo Dias:** gente de fato vai conseguir ter atuação, tá?  
**Eduardo Maçan:** Bom, mas é isso. marcar eh marcar na Lu também aqui para ter certeza que ela que ela tá Ah.  
**Aurelio Saraiva:** É, e eu acho que eh a gente tem que ter uma outra conversa com eh com focano, maçã sobre originação de home actor. a gente não vai conseguir olhar para isso para sabe, no máximo a gente vai fazer um estudo, mas a gente não vai tocar em nada de de home act, porque na minha visão a gente tem muita coisa para fazer em autoec. Eu acho que a gente tá atrasado com muita coisa em definição, sabe? Pode parecer que não tem muita coisa para fazer,  
**Eduardo Maçan:** Mas não,  
**Aurelio Saraiva:** cara, mas a gente tem que tombar 90% da esteira. Tem um monte de detalhezinho para fazer e o time tá  
   
 

### 00:26:28

   
**Eduardo Maçan:** pois é, isso aí aparece, aparece aparece no próximo,  
**Aurelio Saraiva:** curto,  
**Eduardo Maçan:** no, nos próximos slides ali alguma al uma coisa nesse sentido.  
**Aurelio Saraiva:** tá?  
**Ronaldo Dias:** E e eu acho que sair  
**Aurelio Saraiva:** É só pra gente não pegar surpresa lá na metade do ano.  
**Eduardo Maçan:** Eh,  
**Ronaldo Dias:** dos  
**Aurelio Saraiva:** e falar assim: "Ah, não, a gente não vai continuar aqui". Mas vocês não avisaram antes.  
**Ronaldo Dias:** E acho que sair do zero em home é mais difícil. í também, porque o produto é mais complexo.  
**Eduardo Maçan:** então eu tava pensando nisso, eu tava pensando nisso, mas é mais complexo, mas assim tem uma vantagem que assim é primeiro que tem menos coisas de alto serviço, tem é mais offline do que online. Então assim, muito do que a gente vai construir aqui para para auto equity vai servir para como nova esteira de home equity. A gente tudo bem, tem aquele monte de coisa que a gente vai ter que provavelmente incorporar em portal de operações e etc, que são aquelas aplicações todas que os consultores usam. Eh, mas eu acho que a gente sai assim do zero pro 40% muito rápido em home.  
**Aurelio Saraiva:** Eh,  
**Eduardo Maçan:** Ja.  
   
 

### 00:27:34

   
**Aurelio Saraiva:** não tenho outra confess,  
**Ronaldo Dias:** Oi,  
**Aurelio Saraiva:** eh, o maior problema de home é um monte de processo fantasma, tá? Existe muito processo fantasma que assim, cara, não tá mapeado que acontece, sabe? E homect é uma esteira muito mais e de certa forma automatizada, por mais que tem muito trabalho manual, mas tá um pouco mais claro o o que acontece, né, na eh até na surdina ali, né, mas quando a gente vai para homect, a gente tem um monstro de processo ali de análise documental, análise de processo, análise jurídico, que nem tudo tá tá tão claro e estruturado. Só mapear tudo isso aí, eh, e até definir um público alvo, tá? Pra gente começar um uma percentual. É  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** difícil,  
**Eduardo Maçan:** mas essa é uma coisa que a gente deveria ter um esforço de produto acontecendo antes, porque isso não depende da da gente em  
**Aurelio Saraiva:** não é?  
**Eduardo Maçan:** tecnologia.  
**Aurelio Saraiva:** É, é esse que é o ponto, né? Eu acho que teve uma outra reunião que eu falei, cara, a gente precisa ter alguém de produto já olhando para homect.  
   
 

### 00:28:34

   
**Aurelio Saraiva:** Agora se eu quero começar alguma coisa em Q4, sabe? Obrigatoriamente eu tenho que ter uma pessoa,  
**Eduardo Maçan:** Oh.  
**Aurelio Saraiva:** obrigatoriamente eu tenho que ter uma pessoa já mapeando isso aí. Não dá para começar em Q4, mapear o produto e querer executar alguma coisa, sabe? Eh, teria que tá  
**Ronaldo Dias:** até para tentar chegar em algo próximo ao que a gente encontrou,  
**Aurelio Saraiva:** antecipando.  
**Ronaldo Dias:** que é o perfil ouro aqui, porque em home não existe um perfil ouro hoje, né? Não tem um perfil que vai do início ao fim automatizado.  
**Aurelio Saraiva:** É tudo perfil cabeludo.  
**Ronaldo Dias:** Todo mundo,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** todo per cabeludo.  
**Eduardo Maçan:** e acho que vai ser muito difícil ter, né? Porque afinal de contas que a gente mexe com cartório, essas coisas elas não são assim, você tá, você levanta um meia dúzia de documentos e tem tudo pronto e consegue. Agora tô me pedindo isso, você já pega isso pronto e coloca ali, né? Eh, você vai falar: "Agora tô me pedindo um uma certidão atualizada do meu imóvel".  
**Ronaldo Dias:** อ  
**Eduardo Maçan:** Pô, vai demorar até a pessoa pedir no cartório, ir lá buscar, fazer pelo menos alguns dias, né?  
   
 

### 00:29:36

   
**Ronaldo Dias:** E cada cartório de imóveis é uma instituição única. Então o o cliente que tem característica X Y Z no primeiro cartório de registro de móveis de São Paulo, vai receber um conjunto de demandas. Esse mesmo perfil de cliente no quarto cartório de móveis do Rio de Janeiro, vai pedir outro. E é regra de cada cartório.  
**Eduardo Maçan:** Mas vamos deixar esse eu vou como o  
**Ronaldo Dias:** É bem característico de cada lugar.  
**Eduardo Maçan:** Gemini tá anotando, J, coloca aí uma anotação para maçã puxar esse papo de home com o com o Ricardo Forcando. Eu vou fazer isso antes de sair de férias já, porque a semana que vem eu eu passo aqui trabalhando. Daí na sexta-feira vai ser feriado, né? Eu tinha esquecido desse detalhe. E aí a na segunda-feira eu entro de férias, ficar duas semanas fora. Aliás, já avisando aqui vocês dois ali que vocês vão ser contatados frequentemente quando vou colocar vocês o o Jonathas ali como meus contatos, né, para esse período. Mas beleza. Marquei na Lu também aqui para para ela conferir. E vamos seguir adiante. Então, depois disso aqui, o que que é orração de autos, tá?  
   
 

### 00:31:13

   
**Eduardo Maçan:** Eh, eu até já ajustei aqui. Isso daqui era tudo que a gente tava em andamento no na última. E aí acho que a gente concluiu todas essas eh todas as modificações que a gente precisava fazer para colocar a esteira em produção. E aí a o último status é a gente tá com código em produção, a gente tá parando as arestas aqui para começar a jogar pessoas reais na esteira. Eu acho que essa, eu acho que é a grande boa notícia ali desse e o que que vem depois, né? Aqui esse esse slide foi a Tátia que colocou, eu preciso entender ainda, mas basicamente ela diz aqui o que já tá pronto, né? o o que a gente ainda precisa trabalhar. E aqui os elementos do que são mais novos, né? Tipo, orquestrador é um elemento novo. Ah, blá blá blá. Eu não não parei para olhar muito aqui o aqui fala de decision engine, de lo de documentos. Eu eu não entendi muito bem essa parte de essa parte de baixo aqui da decision engine, por exemplo, que isso é uma coisa que tava na na BU, não era? Ou eu tô confundido  
**Ronaldo Dias:** O o 10 é a plataforma de decision,  
   
 

### 00:32:32

   
**Aurelio Saraiva:** Qual  
**Eduardo Maçan:** seguros?  
**Ronaldo Dias:** é o caminho que a gente tem para chegar no crio, nos motores,  
**Aurelio Saraiva:** é as políticas,  
**Ronaldo Dias:** para executar,  
**Aurelio Saraiva:** né? Qualquer política de risco roda na decisão,  
**Ronaldo Dias:** é plataforma nova lá,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** Tá,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** senão eu ficava confundindo com outra coisa completamente diferente que era aqueles next actions e e etc.  
**Ronaldo Dias:** Mas não sei se isso aqui tá uma visão meio de arquitetura, um pouco mais alto nível em em algum aspecto aí,  
**Eduardo Maçan:** fazer  
**Ronaldo Dias:** mas eu não sei o como qual era a ideia de encaixar as coisas aqui,  
**Eduardo Maçan:** eh,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** por isso que seria legal conversar com ela para para entender ali qual que é o o speitch aqui desse desse desse slide. Eu achei que ele fazia sentido na sequência desse, mas eu não entendi muito bem a mensagem que a gente queria passar. Eu já vou deixar  
**Ronaldo Dias:** Talvez só citar as plataformas que a gente tá usando,  
**Eduardo Maçan:** um  
**Ronaldo Dias:** alguma coisa do tipo, né? Mas é ter que confirmar com  
**Eduardo Maçan:** eu já vou deixar o é uma mensagem para ela também aqui.  
**Ronaldo Dias:** ela. Ah, será que ela foi tentou representar?  
   
 

### 00:33:52

   
**Ronaldo Dias:** Porque ó, documentoscopia, a gente vai usar o o 10, porque a gente roda uma política, mas também tem document para armazenar o dado. Quando vai lá para eh comprovante de renda,  
**Eduardo Maçan:** Ah, tá. Isso daqui  
**Ronaldo Dias:** é a mesma coisa.  
**Eduardo Maçan:** é  
**Ronaldo Dias:** A gente tem o 10 rodando porque tem uma política e tem também a persistência em document.  
**Eduardo Maçan:** isso aqui.  
**Ronaldo Dias:** Ela tentou representar qual é a entidade de plataforma,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** né, que tá atuando naquela etapa. Eu acho que foi isso que ela tentou representar  
**Eduardo Maçan:** Sim, sim, sim. Eu lembro agora que isso foi uma coisa que o Sérgio pediu para ver em outras reuniões  
**Ronaldo Dias:** aí.  
**Eduardo Maçan:** ali. Falá, quero ver eu quero ver a jornada e e através da jornada qual dos elementos de arquitetura são acionados e são dependentes daquela jornada. São dependências, né, melhor dizendo, daquela jornada. Não. Então é isso. Mas toda gente  
**Ronaldo Dias:** Faltou, faltou algumas plataformas aí, mas eu não sei se a ideia ser mais simplista, né? por exemplo,  
**Eduardo Maçan:** já  
**Ronaldo Dias:** eh tem pricing que a gente acabou não não representando.  
   
 

### 00:35:01

   
**Ronaldo Dias:** Então, na hora da oferta a gente consulta pricing. Eh, no resumo da contratação também  
**Eduardo Maçan:** resumo também não deveria ser  
**Aurelio Saraiva:** Ah, não, é que assim, é que assim, a gente tem componente, tá? O ponto é assim, não, eh eh se a gente for pensar, a gente tem toque em vários componentes ao longo do dos caminhos aí, tá? Eh, principalmente se a gente vai envolvendo decision ali ordenando uma política, mesmo que eu não esteja usando. O ponto aqui principal é quais são os componentes principais dessa dessas step, tá? O que que é importante para essas step?  
**Ronaldo Dias:** Sì.  
**Aurelio Saraiva:** Não necessariamente. Eh, eh, tô entrando em detalhe. Olha, todos esses são todos os componentes envolvidos na Step, mas sim, qual que é o ponto central, tá?  
**Ronaldo Dias:** Se não viram um C4 quase ali, né? Se a gente for representar  
**Aurelio Saraiva:** É, é porque assim, por exemplo,  
**Ronaldo Dias:** tudo,  
**Aurelio Saraiva:** a esses dias o, por exemplo, Mor, tá, mas por que que não tem o RDA aqui? Sabe cara,  
**Ronaldo Dias:** ele tá encapsulado ali no meio,  
**Aurelio Saraiva:** o RDA é usado em um monte de coisa, só que assim,  
   
 

### 00:36:01

   
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** é uma aplicação satélite dentro de uma dentro de uma estrutura. Não faz sentido eu colocar aqui, senão eu vou colocar muita coisa, né? Eu tenho várias aplicações pequenas, né? Então eu não faz sentido eu envolver tudo. Então a ideia é colocar só,  
**Ronaldo Dias:** Sì.  
**Aurelio Saraiva:** cara, que que é componente central mesmo aqui, né? Que que é ponto de contato, né? Ponto de contato que eu digo, eh, se a gente precisar chamar IPI assim para poder orquestrar essas etapas, cara, quais são os componentes que eu preciso acessar, né?  
**Ronaldo Dias:** Acho que legal sóar com esse esse disclaimer também, maçã, porque pode ser que surja essa pergunta aí, tal coisa. Eh, a gente tá numa visão mais resumida aqui, tá? E é intencional.  
**Eduardo Maçan:** Beleza. Eh, e aí nas próximas, isso daqui eh, mal li o que tava neles porque eu eu pedi pro pro cloud gerar e dei algumas instruções porque eu queria passar nesses dois slides aqui. É, então não revisei, mas a ideia aqui seria dizer que a gente chegou num baseline mínimo e a partir daqui a gente vai, a gente tem ele que escreveu esse desenvolvimento em paralelo aqui, muita ênfase, por exemplo, mas a ideia é que a gente pode paralelizar, a gente pode eh desenvolver agora os componentes restantes eh de forma independente um do outro, se a gente conseguir, obviamente, se a gente tiver capacity para isso.  
   
 

### 00:37:18

   
**Eduardo Maçan:** E a ideia é assim que é é a gente fazer a estabelecer ali os próximos passos e as próximas interações sempre com a meta de maximizar o número de contratos que a gente consegue eh atender pela pela jornada. Então a gente, a ideia, o que eu quero passar aqui é que a gente vai ligar isso em produção, vai medir, vai analisar como é que as pessoas conseguiram ir até o fim, travaram onde. E aí a gente vai construir coisas no portal de opera seja no portal de operações, seja na em adaptações nos no na orquestração e nos componentes para maximizar o número de contratos que a gente consegue atender. E aí a métrica passa a ser um direcionador do do nosso projeto. Acho que essa é a mensagem que eu queria passar  
**Ronaldo Dias:** Boa.  
**Eduardo Maçan:** aqui,  
**Ronaldo Dias:** Vai ajudar a gente a determinar a prioridade do que vem na do que vem na  
**Eduardo Maçan:** que aí foi o que o Cláudio colocou aqui embaixo na síntese,  
**Ronaldo Dias:** sequência.  
**Eduardo Maçan:** né? Priorização guiada por dados reais de produção, não por estimativos. Depois vou dar uma melhoradinha nessa frase que ficou. E aí ele falava um ciclo literativo de de expansão, direcionar tráfego, observar as fricções, priorizar desenvolvimento, aumentar contratos.  
   
 

### 00:38:37

   
**Eduardo Maçan:** Ficou essa Isso aqui ficou me lembrou um pouquinho o episódio de South Park lá que os gnomos t o plano de dominação mundial e o plano deles era tipo primeiro roubar todas as as cuecas do do mundo, segundo era um ponto de interrogação, o terceiro era dominação mundial. Esse era o plano deles.  
**Ronaldo Dias:** Ja.  
**Eduardo Maçan:** Eh, mas a terminar aumentar contratos. Mas é basicamente isso. A gente quer fazer essa esse ciclo interativo aqui para guiar a gente na E aí as observações geram input pro portal de operações, pra evolução da jornada e para componentes pendentes. E a é meio redundante, mas é é isso daqui. Vou dar uma É, isso daqui era o uma anotação que eu tinha feito, né, que aí e eu precisava só casar isso daqui com o roadmap, né? Eu pedi para atualizar eh o roadmap 2026, porque aí vai falar assim, a gente concluindo isso, a  
**Ronaldo Dias:** Eu  
**Eduardo Maçan:** gente  
**Aurelio Saraiva:** Posso compartilhar minha tela rapidinho? É,  
**Eduardo Maçan:** Ah, e sim, eu Vamos ver se é o que você vai o que você vai apresentar,  
**Aurelio Saraiva:** tá tá melhor,  
**Eduardo Maçan:** porque eu queria colocar  
   
 

### 00:39:58

   
**Aurelio Saraiva:** tá melhor do que ontem, hein?  
**Ronaldo Dias:** já criei, já já vi atualizações aqui.  
**Aurelio Saraiva:** Não, não, não viu.  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** Não viu, Ronaldo,  
**Ronaldo Dias:** Não tem mais coisa ainda.  
**Aurelio Saraiva:** você não viu?  
**Ronaldo Dias:** Ah, então pera aí. Eu tava em prod.  
**Aurelio Saraiva:** Você não viu sobre vocês estão vendo aí,  
**Ronaldo Dias:** Eu tava em prod aqui. Tá  
**Aurelio Saraiva:** tá?  
**Eduardo Maçan:** sim.  
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** vendo?  
**Aurelio Saraiva:** isso aqui que eu tenho aqui, por exemplo, desenho da arquitetura, né, da modernização autoex só, tá? Eu não não inclui nada nada mais aqui, tá? Eh, as jornadas, né? Então, eh, a camada do BFF para web e de agente, né, os componentes principais aqui, né, e o que que a gente tem? ah, estrutura de workflow, né, que a gente tem e BPM, baseado nos step que a gente tinha lá, né, como referência aqui, que é uma parte legal que é troca de canal, por exemplo, exemplificação, né, tipo a pessoa começou no na jornada WhatsApp, né, aí ela vai avançando etapas, né, em si, né, e ela pode trocar de canal, né?  
   
 

### 00:41:03

   
**Aurelio Saraiva:** Então agora, por exemplo, ela tá nessa nessa jornada aqui, né? E aí eu posso, porque para exemplificar que por baixo é tudo a mesma coisa, né? A pessoa pode trocar de canal à vontade, né? Eh, sem perder contexto do que tá acontecendo, né? Aí tava trabalhando aqui no modelo de eh agente, tá? maçã. Então assim, tem aqui,  
**Eduardo Maçan:** А  
**Aurelio Saraiva:** eu tô exempando só os agentes, tá? Então aqui eu tenho disponível na disponível no orquestrador, ou seja, né, o que que eu o que que eu posso paralisar tudo isso aqui, tá? Eu posso fazer tudo uma a uma, né? Ou a gente simplesmente ele pode, olha ó, tá aqui, ó. Você tá aqui o link da biometria, o link da vistoria, preciso que você me mande. Manda tudo, né? E aí é ele vai liberando, a medida que a pessoa vai mandando, ele vai completando as etapas, né? E avançando, né? Então, para eh não necessariamente a gente precisa ficar esperando etapa a etapa, né?  
   
 

### 00:42:03

   
**Aurelio Saraiva:** O que tá disponível a gente pode avançar, né? E aqui eu tenho etapas que são bloqueadas, que ou seja, eu depo, eu dependo das anteriores concluir antes de de avançar, né?  
**Eduardo Maçan:** e nenhuma e nem todas necessariamente dependem de de interação com o usuário, né? Tipo, análise no your customer significa que a pessoa deu todos os documentos necessários e os dados e a gente faz isso em background, né? Eh,  
**Aurelio Saraiva:** Sim.  
**Eduardo Maçan:** nem tudo tem uma interação com o usuário ali, mas elas também são dependentes de dessas  
**Aurelio Saraiva:** Bem, isso.  
**Eduardo Maçan:** interações.  
**Aurelio Saraiva:** E aí, eh, tenho esse outro aqui, tela versus componente. Olha só aquele, essa é a novidade, né, que aí eu consigo interagir em cada uma delas aqui, ó, né, e eu ver os componentes que são que são ativados.  
**Eduardo Maçan:** Novidade.  
**Aurelio Saraiva:** Tá vendo? Eh, aqui eu eu me basei naquela imagem só, tá? Mas aqui eu poderia expandir um pouquinho mais, cara, quais são as aplicações um pouco mais que eu que eu acabo trabalhando, né? As principais eu poderia destacar talvez as secundárias, né?  
   
 

### 00:43:17

   
**Aurelio Saraiva:** Para exemplificar o cenário que o Ronaldo trou, ah, eu tenho uma etapa X, beleza, no final a gente consulta Price, mas Price não tá 100% envolvido, né? Eu apenas uso para consultar, né? Eu achei essa visualização aqui bem interessante para, né, acompanhar o que que que tá o que que tá envolvido aqui, né, do que aquela visão, né, aqui. Ah, aqui detalhes só de jornada, informação sobre uso e benefícios, né? Tá legalzinho, né? Até que a Claudinha é bem útil.  
**Ronaldo Dias:** É o a a Claudinha vai trazer um problema pro pro PowerPoint, na verdade, né? Porque o nível de riqueza que você consegue chegar numa apresentação que não é um uma para uma pegada  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** de slide é diferenciada,  
**Eduardo Maçan:** é, pois é. É assim, eh,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** imagina que você poderia fazer um protótipo funcional, né? Eh, então aí você pode fazer no parte da apresentação esse protótipo funcional, né? Tipo, eh, você pode programar a apresentação e fazer um  
**Aurelio Saraiva:** Então é isso aqui, ó.  
   
 

### 00:44:26

   
**Aurelio Saraiva:** apresentação, né?  
**Eduardo Maçan:** nela,  
**Aurelio Saraiva:** E eu tenho aqui, eu tenho um protótipo eh claro, não é 100% funcional que eu tô digitando texto,  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** sabe? Mas é que eu poderia mandar para digitar texto se eu quisesse, né? Mas no final eu tenho protótipos navegáveis aqui, sabe? certa  
**Eduardo Maçan:** inclusive com a carinha do do  
**Aurelio Saraiva:** forma.  
**Eduardo Maçan:** WhatsApp.  
**Ronaldo Dias:** Запи.  
**Eduardo Maçan:** Então,  
**Ronaldo Dias:** Nej.  
**Eduardo Maçan:** seria muito legal se a gente conseguisse incorporar. Acho que tem duas coisas aqui, né? Eh, o nosso tempo tá acabando,  
**Aurelio Saraiva:** Se a gente abrir isso aqui,  
**Eduardo Maçan:** mas  
**Aurelio Saraiva:** o Sérgio vai amar assim. Olha a Claudinha sendo utilizada aí.  
**Eduardo Maçan:** é que eu não sei como é que a gente é duas coisas que eu ia comentar. uma que isso é muito legal, mas isso é software e a gente precisa precisaria manter porque isso valeria muito como documentação também. Só que como é que a gente poderia fazer isso fora da da do do da sua máquina, do seu projeto?  
   
 

### 00:45:21

   
**Aurelio Saraiva:** Ah, é um HTML. Eu posso mandar para qualquer um.  
**Eduardo Maçan:** Ele tá todo embutido.  
**Aurelio Saraiva:** Sim, tudo embutido.  
**Ronaldo Dias:** Ele gera, ele gera HTML. Aquela, aquele vídeo lá que a da tático, a experiência navegável é tudo, é tudo  
**Aurelio Saraiva:** archivo.  
**Eduardo Maçan:** Não, eu sei, mas assim,  
**Ronaldo Dias:** HTML.  
**Eduardo Maçan:** pra gente usar isso como uma documentação, eu acho que isso não deveria ser enviado para o computador de alguém, deveria ser acessível,  
**Ronaldo Dias:** Ah,  
**Eduardo Maçan:** deveria publicar isso e e para a gente deveria atualizar isso.  
**Ronaldo Dias:** tá.  
**Eduardo Maçan:** Então, assim, ele acaba sendo software, né? Eh, mesmo que esteja gerado  
**Ronaldo Dias:** Será que dá para dá para embedar no confluence?  
**Aurelio Saraiva:** Ah, mas dá pra gente criar algum local para enviar?  
**Ronaldo Dias:** Será embedar no conflice?  
**Eduardo Maçan:** por  
**Ronaldo Dias:** Será um iframe da vida, alguma coisa do tipo. Será que ele tem suporte? Nunca tentei.  
**Aurelio Saraiva:** no confence, cara, acho que não sei,  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** mas é, mas não é difícil. A gente manda isso aqui pro M3 e manda renderizar no via um proxy do  
   
 

### 00:46:16

   
**Eduardo Maçan:** Então, mas o que eu tô dizendo é esse tipo de documentação é muito legal,  
**Aurelio Saraiva:** Gate.  
**Eduardo Maçan:** mas a gente teria que ter o repositório o código dela no repositório e aí a gente publicar a partir dali em algum lugar. Eh, ela é software no final das  
**Aurelio Saraiva:** Sim, sim, sim, sim.  
**Eduardo Maçan:** contas,  
**Aurelio Saraiva:** No final é software. Tá sendo gerado pela IA, mas é  
**Eduardo Maçan:** então e a gente teria que ter um processo para manter e divulgar e publicar e  
**Aurelio Saraiva:** software.  
**Eduardo Maçan:** etc mudasse. Mas a ideia é muito boa. Eu acho que é muito melhor do que apresentação para expor um conceito.  
**Aurelio Saraiva:** Bom, era isso que eu tinha para mostrar.  
**Eduardo Maçan:** Então beleza,  
**Aurelio Saraiva:** Se quiser eu mando algo, hein?  
**Eduardo Maçan:** manda, manda  
**Ronaldo Dias:** Pô, se puder mandar,  
**Eduardo Maçan:** sim,  
**Ronaldo Dias:** eu achei que você ia falar do do backoffice.  
**Aurelio Saraiva:** Ah, não,  
**Ronaldo Dias:** Você já tá passa aí outro passo  
**Aurelio Saraiva:** não.  
**Ronaldo Dias:** aí.  
**Eduardo Maçan:** mas eu queria bem lembrado,  
**Aurelio Saraiva:** M.  
   
 

### 00:47:10

   
**Eduardo Maçan:** porque eu queria colocar alguma coisa no na parte de do portal de operações sobre esse desenvolvimento que que você fez, porque isso ilustra o quanto a gente consegue avançar rápido dentro dessa frente com bom uso de ar. Para mim, o maior a maior a maior dor é a parte do comercial lá de de como é que a gente vai fazer com a carterização que não tá mapeado para agora, né? Seria pro próximo  
**Aurelio Saraiva:** Cara,  
**Eduardo Maçan:** trimestre.  
**Aurelio Saraiva:** eh, a caracterização é o que eu mesmo me preocupo, tá, Maçã? Eh, porque assim, a gente deveria conseguir prover todas as funcionalidades para uma pessoa trabalhar, tá?  
**Eduardo Maçan:** Perfeito.  
**Aurelio Saraiva:** Uma pessoa, isso, uma aí eh eu posso eu posso distribuir as pessoas de uma planilha, eu posso fazer uma fila fifo,  
**Eduardo Maçan:** Qu  
**Aurelio Saraiva:** né? Dá para dá para gerenciar, sabe? Eh, então se o que que ela precisa para ter autonomia para conseguir trabalhar? Outra coisa é, agora que eu tenho escala, eu preciso distribuir. Ou seja, a carterização é o problema de escala, não carterização não é o problema de da gente começar com com os testes, sabe?  
   
 

### 00:48:20

   
**Eduardo Maçan:** perfeito.  
**Ronaldo Dias:** Mas a gente vai precisar chegar na escala pra gente chegar em 100%,  
**Aurelio Saraiva:** Para garantir.  
**Ronaldo Dias:** vai na nossa meta dos 90% dos,  
**Aurelio Saraiva:** Ah, sim. Sim. Não,  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** mas mas é que é o ponto que eu tô dizendo é que assim, a gente não precisa estar dando foco pra carterização agora, porque a carterização a gente tem a Zorro, a gente tem a CRM Breeder lá que já foi feito no porta da operação parafim,  
**Ronaldo Dias:** Não.  
**Aurelio Saraiva:** de certa forma já tá feito, sabe? Eh, claro, precisa ajustar para criar as paramerizações na na Zor, né, cara? Mas no final tá feito já, sabe?  
**Eduardo Maçan:** Sim, mas aí aí é aquela coisa, a gente vai ter pouco de engenharia envolvido nisso.  
**Aurelio Saraiva:** Eh,  
**Eduardo Maçan:** Eh, mas a gente vai ter bastante produto e da consultoria lá da WebPC atendendo a gente, né? E então assim,  
**Aurelio Saraiva:** sì.  
**Eduardo Maçan:** a gente vai ter que ter algum envolvimento de engenharia mais ali de acompanhamento e orientação da da  
**Ronaldo Dias:** Você  
**Eduardo Maçan:** web para fazer da maneira que a gente acha que deveria ser feito.  
   
 

### 00:49:10

   
**Eduardo Maçan:** Talvez alguma coisa aqui,  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** atualização dessa integração do CRM Bridge e o resto do produto. Enfim, eu acho  
**Ronaldo Dias:** sabe, você sabe como é que fica essa relação com a com essa consultoria. É, a gente já tem um contrato mais fixo com eles.  
**Eduardo Maçan:** que  
**Ronaldo Dias:** A gente teria que fazer um contrato para expandir ali para pensar pensando em evolução aqui, porque essas coisas às vezes demoram um pouco. Se a gente deixar para ver mais para cima da hora, pode ser que a gente,  
**Eduardo Maçan:** isso, isso provavelmente vai ser um tiro no pé, mas é um tiro no pé curto. Puxa com um tiro rápido no pé. Puxa com incut relação porque eu digo que é um tiro no pé  
**Ronaldo Dias:** tá? Eu vejo como é que tá esse  
**Eduardo Maçan:** porque assim ele vai querer jogar para para para customer journey to gestão  
**Ronaldo Dias:** contrato.  
**Eduardo Maçan:** do eh do do Zorro Desk, né? E cara, o Zorro Desk é assim uma coisa que tá sem sem uma direção definida. Eu digo que é curto porque no final das contas ele fica com a gente até o final desse mês, se eu não me engano.  
**Ronaldo Dias:** É,  
   
 

### 00:50:25

   
**Eduardo Maçan:** Então o Icuta,  
**Ronaldo Dias:** o cuta tá  
**Aurelio Saraiva:** Ah, tá. Sim.  
**Eduardo Maçan:** então aproveita que ele ainda tá aqui,  
**Ronaldo Dias:** saindo.  
**Aurelio Saraiva:** Tá.  
**Eduardo Maçan:** puxa com ele essa como é que tá a relação do contrato com a com a web que para quando a gente precisar implementar a caracterização de autoecity.  
**Ronaldo Dias:** Boa. Eh, e esse até um ponto que a gente depois precisa conversar um pouco para ver como fica essa questão. O André já me trouxe preocupação em relação a essa essas evoluções  
**Eduardo Maçan:** Sim,  
**Ronaldo Dias:** aí do do na Zorro,  
**Eduardo Maçan:** é,  
**Ronaldo Dias:** né?  
**Eduardo Maçan:** tá caindo, tá?  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** Tá meio que assim, fala lá com o pessoal de customer jour toos, sabe?  
**Ronaldo Dias:** só que não oficialmente, né? E aí, tipo, a gente já tá com outras coisas sendo previstas e aí a gente olha,  
**Eduardo Maçan:** Exato.  
**Ronaldo Dias:** não olha, quem se a gente não olha, quem olha,  
**Eduardo Maçan:** É,  
**Ronaldo Dias:** então tá.  
**Eduardo Maçan:** mas vamos começar entendendo que que a gente tem com a P, que aí a gente puxa essa também com o com o Forc.  
**Ronaldo Dias:** Boa.  
   
 

### 00:51:21

   
**Eduardo Maçan:** Beleza?  
**Ronaldo Dias:** Eh,  
**Eduardo Maçan:** Então vamos para pra próxima validações aqui,  
**Ronaldo Dias:** vamos pro GT.  
**Eduardo Maçan:** né, GT e tal. Eu vou meio que fazer multiplexação e terminar o o restante da apresentação, que basicamente insurance vai ser falar que a gente tá indo paraa produção, o que falta e qual que é o o roadmap a gente vai ter, a atualização do aqui do roadmap e depois esse bloco do portal de operações que praticamente não tem nada ainda. Isso que tá faltando a gente fazer. E nesse eu queria colocar um pouco do que você fez, Aurélio, tipo da do avanço ali que a gente já tem. E apesar de ter feito por fora ali do do design que tinha do trabalho de  
**Aurelio Saraiva:** Ah, não,  
**Eduardo Maçan:** produto,  
**Aurelio Saraiva:** mas a Érica olhou ali, tá tá muito tá tá certo assim.  
**Eduardo Maçan:** validou.  
**Aurelio Saraiva:** Ela vai fazer pequenos ajustes,  
**Eduardo Maçan:** Maravilha.  
**Aurelio Saraiva:** sabe?  
**Eduardo Maçan:** tentar materializar  
**Aurelio Saraiva:** É, e cara, esse é um poder sério, cara, em em em 20, em menos de 24 horas,  
**Eduardo Maçan:** isso.  
**Aurelio Saraiva:** tá?  
   
 

### 00:52:15

   
**Aurelio Saraiva:** Eh, criei eh a boa parte das informações dentro do portal da operação, sabe? E aí eu eu fico percebo, eh, cara, que o time de tudo não tá usando, não tá usando i correto ainda, você sabe para fazer as coisas. A galera tá codando manualmente as coisas, sabe?  
**Eduardo Maçan:** Eu  
**Aurelio Saraiva:** Porque fica três, qu dias fazendo um PR lá, sabe, para trocar para trocar o header da das informações,  
**Eduardo Maçan:** então,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** e é isso que eu acho que a gente precisa pegar eles e dar um banho de loja, porque eles ser um lugar onde isso mais vai dar  
**Aurelio Saraiva:** É, só que tem,  
**Eduardo Maçan:** resultado.  
**Aurelio Saraiva:** só que a gente também tem um problema, a gente não tem senoridade ali no time.  
**Eduardo Maçan:** Bom, a gente não tem ser unidade nenhuma,  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** a gente vai ter que desenvolver isso,  
**Ronaldo Dias:** Eh  
**Eduardo Maçan:** cara.  
**Aurelio Saraiva:** é. Não, não. Sim,  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** mas quando a gente fala de orquestrador,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** cara, a gente tem pessoas sên aqui.  
   
 

### 00:53:02

   
**Aurelio Saraiva:** A gente tem pessoas sênios em vários times, trust, eh, contract, cara, se jeitos, né, cara? Não tem só só tem júnior ali.  
**Eduardo Maçan:** é,  
**Ronaldo Dias:** O,  
**Eduardo Maçan:** mas a gente vai ter que treinar os  
**Ronaldo Dias:** o que eu tô querendo, o que eu tô querendo fazer,  
**Aurelio Saraiva:** É.  
**Ronaldo Dias:** Aurélio, é puxar uma sessão que nem a gente teve com contracts, porque você viu o nível de maturidade, mesmo dentro do time ali diferente. Eh,  
**Aurelio Saraiva:** Uhum.  
**Ronaldo Dias:** o Natan um nível de maturidade, o Michael já em outro e você veio de um banho de loja ali geral em todo mundo. Então eu tô pensando aqui, só tô querendo passar essa entrega de alto, essa inicial, eh porque eu não queria tirar o foco da galera agora,  
**Aurelio Saraiva:** Uhum. Sim.  
**Ronaldo Dias:** mas puxar uma sessão tribo pra gente trocar pírulas de conhecimento e nivelar um pouco mais o  
**Aurelio Saraiva:** Sim.  
**Ronaldo Dias:** conhecimento, porque tem gente vendo coisas legais. Eu conversei com o Luiz de Trust, ele me trouxe uma visão muito legal de otimização de token, de coisas que ele tá vendo, porque começou a faltar token para ele, ele começou a se doer ali, pensar em como fazer de forma mais eficiente. Então ele tá numa linha de aprendizado, mas que eu vejo outras galeras muito menos preocupadas com o uso de token, muito mais no uso, como ser mais efetivo no uso da IA e gente com nível de maturidade muito mais baixo, a gente usando IA quase como stack overflow,  
**Eduardo Maçan:** É.  
**Ronaldo Dias:** que não é o uso que a gente deveria ter.  
**Aurelio Saraiva:** tá usando como pesquisa Só  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** informação.  
**Ronaldo Dias:** Então eu quero quero fazer um trabalho para relar a toda.  
**Eduardo Maçan:** É o lá para a  
**Aurelio Saraiva:** Gente, eu tenho que lá pro GT, tá? A gente tem que lá pro GT.  
**Eduardo Maçan:** gente se ver lá. Até mais. M.  
   
 

### A transcrição foi encerrada após 00:54:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr