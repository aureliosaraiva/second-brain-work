# **ð Observações**  

 out. 26, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjEwMjZUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?usp=drive_web&tab=t.n042d0anlyrv) 

  
  

### **Resumo**

Revisão de pendências e planejamento de staging com testes de design e custos de IA  
  
**Revisão e Staging**  
Atividades anteriores foram revisadas. Equipe pivotou atuação para o ambiente de stage.  
  
**Métricas e Hypercare**  
Épico de métricas foi iniciado. Observabilidade by design foi priorizada.  
  
**Custos e IA**  
Limites de PRs foram ajustados. Modelos de IA foram avaliados para otimização.

  
  

### **Decisões**

## **Alinhada**

  - **Remoção da obrigatoriedade do EICT** Ficou alinhada a exclusão da obrigatoriedade de execução do EICT no fluxo atual.
  - **Migração do ambiente de tratamento** A equipe decidiu pivotar o tratamento dos pontos para o ambiente de stage em vez do view.
  - **Aumento dos limites de pull requests** Foi aprovado o aumento do limite para três pull requests no tamanho XL e quatro no XXL.

  
  

### **Próximas etapas**

  - \[Aleff Alves Porto, Manoel Jose De Freitas Neto\] Validar Zelador: Validar se o zelador está postando o aprendizado de máquina corretamente na interface.
  - \[Manoel Jose De Freitas Neto\] Limpar Harness: Realizar a limpeza após modificações no Harness.
  - \[Manoel Jose De Freitas Neto\] Iniciar Plugin: Iniciar o plugin de autenticação e realizar os testes e takeover necessários.
  - \[Karoline Benatti\] Publicar Design Creator: Concluir os testes internos com o Luiz no edit de comprovante de residência e divulgar o Design Creator na terça-feira.
  - \[Karoline Benatti\] Definir Métricas: Definir as métricas de adoção para o épico do Design System e abrir as tarefas correspondentes.
  - \[Aleff Alves Porto\] Revisar PRs: Revisar os pedidos de alteração para os modelos XL e XXL conforme definido.
  - \[Manoel Jose De Freitas Neto\] Acompanhar Projeto: Acompanhar o desenvolvimento de um projeto de teste autônomo com Aurélio.
  - \[Manoel Jose De Freitas Neto\] Entregar Plugin: Entregar o plugin de catálogo de Inteligência Artificial no Developer Hub.
  - \[Aurelio Saraiva\] Remover Cloud: Realizar a remoção do ponto cloud nos repositórios.
  - \[Mateus Teixeira Castro\] Atualizar Gira: Atualizar os cards no Gira conforme as definições discutidas.

  
  

### **Detalhes**

**Revisão de Pendências da Semana Anterior**: Daniel Gonçalves iniciou a reunião revisando as atividades planejadas na semana anterior que careciam de clareza ou cartões no Jira ([00:00:21](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.mifmyxx40wez)). Aleff Alves Porto relatou que a funcionalidade de adicionar aprendizado ao zelador foi implementada, mas Aleff Alves Porto ainda não conseguiu validá-la em PRs próprios, sendo apoiado por Manoel Jose De Freitas Neto, que também não viu o funcionamento e concordou em validar ([00:05:39](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.cqbl70tziify)). Manoel Jose De Freitas Neto confirmou que as correções e limpezas no Harness foram concluídas, eliminando a obrigatoriedade de execução do EICT, e assumiu a responsabilidade de realizar o release correspondente ([00:07:05](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.6j780vxyqzda)).

-----

**Planejamento para o Ambiente de Staging**: Após um estudo apresentado por Mateus Teixeira Castro, a equipe pivotou a atuação do ambiente de view para o de stage. Daniel Gonçalves questionou sobre as spikes existentes no Bard, e Mateus Teixeira Castro esclareceu que foram criadas antes da definição e que Mateus Teixeira Castro está limpando os itens desnecessários ([00:08:08](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.tpqupfrsaocd)). Para a semana corrente, Manoel Jose De Freitas Neto sugeriu iniciar o plugin de autenticação, realizar os testes e o takeover, recebendo concordância de Daniel Gonçalves para incluir ambas as atividades no escopo ([00:09:27](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.tgb9a7pqztmy)).

-----

**Testes e Evolução do Épico de Métricas do Design System**: Karoline Benatti informou que a semana contará com o último teste interno do edit de comprovante de residência junto com E. e Luiz, visando divulgar o Design Creator para todos no dia 3 de novembro. Karoline Benatti iniciará o épico de métricas para instrumentar a adoção, com Daniel Gonçalves sugerindo conectar aprendizados da adoção prévia do Harness ([00:11:11](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.bhwnq2j53z5o)). Karoline Benatti planeja detalhar as tarefas desse épico em uma reunião diária ([00:12:14](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.lfennzsbvdnk)).

-----

**Definição de Escopo do Hypercare e Observabilidade por Design**: Manoel Jose De Freitas Neto apresentou o andamento do épico de hypercare, destacando a necessidade de definir um escopo mínimo, janela saudável, gatilhos de deploy e observabilidade by design ([00:13:29](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.4jm4excyv270)). Manoel Jose De Freitas Neto conversará com Rafael e Aurélio Saraiva sobre a documentação, mantendo o hypercare temporariamente no backlog e priorizando a observabilidade by design ([00:14:45](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.sxm5ls88gd67)). Daniel Gonçalves pontuou que a observabilidade by design funciona como um pré-requisito para confiabilidade, e Manoel Jose De Freitas Neto planeja absorver aprendizados do time de foundation ([00:15:55](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.elnkrv7xkz3c)).

-----

**Ajustes nos Limites de Pull Requests e Análise de Custos**: Aleff Alves Porto explicou que, para evitar aumento excessivo de custos, o fluxo não foi desativado, optando-se por aumentar o limite de PRs do tipo XL para 3 e XXL para 4, avaliando o impacto nas travas de retorno sobre o investimento e nos custos médios, sendo os PRs revisados por Aleff Alves Porto e alinhados com Evandro ([00:17:12](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.fh3wzhm8kpw1)). Manoel Jose De Freitas Neto compartilhou um material sobre separação de modelos de IA para utilizar opções mais baratas em tarefas específicas, proposta apoiada por Aleff Alves Porto ([00:18:47](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.kclzbq8u4u8h)).

-----

**Automação de Testes de Produto e Experimentos A/B**: Aurélio Saraiva relatou que pretende subir uma versão inicial autônoma de testes de produto baseada em experimentação A/B, utilizando sinais do Datadog e Redshift para abrir pull requests de forma automatizada ([00:21:22](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.nn8wiz42tjw1)). Para evitar duplicação de regras de segurança e controle de orçamento, Daniel Gonçalves e Aurélio Saraiva discutiram unificar a solução no mesmo orquestrador do zelador, diferenciando fluxos de produto e de manutenção por meio de \*labels\* ([00:22:36](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.r83ezck967cj)). Aurélio Saraiva se comprometeu a manter a equipe atualizada sobre o avanço do projeto ([00:24:50](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.4m44ipupcsm4)).

-----

**Avaliação de Modelos de IA e Qualidade de Apontamentos**: Aleff Alves Porto sugeriu testar modelos menores para determinados tipos de PRs visando otimizar custos ([00:26:02](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.kgvwpjr0cvcb)). Aurélio Saraiva ponderou que utilizar modelos fora do Bedrock aumenta drasticamente a complexidade de infraestrutura, visão compartilhada por Manoel Jose De Freitas Neto, que sugeriu utilizar diferentes modelos disponíveis no Bedrock (como GLM3 e GPT6) para tarefas específicas em uma arquitetura multiagente ([00:27:26](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.2160joy9pii0)). Adicionalmente, Manoel Jose De Freitas Neto apontou a ausência de métricas de avaliação (\*eval\*) para os apontamentos gerados pelo revisor de IA (TI), criando uma issue para analisar periodicamente a relevância dos achados gerados ([00:31:06](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.8w31ox7gvazr)).

-----

**Otimizações no Harness e Entrega do Plugin no Developer Hub**: Manoel Jose De Freitas Neto relatou estar realizando limpezas no Harness, como a remoção de avaliações de PR \*one-shot\* sem uso, com base em aprendizados de uma retro e relatórios de testes enviados por Luiz ([00:36:32](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.9gf0jx77u0ki)). Além disso, Manoel Jose De Freitas Neto corre para entregar nesta semana o grande PR aberto do plugin de catálogo de Inteligência Artificial no Developer Hub, o qual já conta com avaliações iniciais de Rafa. Daniel Gonçalves pontuou que tais melhorias no Harness geram valor direto para quem o utiliza ([00:37:47](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.db3l1nwlq07v)).

-----

**Métricas de Nuvem, Limpeza de Repositórios e Avisos da Equipe**: Aleff Alves Porto lembrou da reunião agendada para a tarde com o objetivo de alinhar a instalação e coleta de métricas de observabilidade de código em nuvem. Mateus Teixeira Castro avisará ausência na quarta-feira pela manhã para acompanhar um ultrassom de gravidez, com nascimento previsto para dezembro ([00:39:05](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.b2pct1nfyiqy)). Daniel Gonçalves comunicou uma consulta médica para o dia seguinte às 11h30 ([00:40:18](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.uzsdo960l2wd)). Por fim, Aurélio Saraiva informou que executará nesta semana a remoção de pontos de configuração \`.cloud\` forçados em repositórios que sobrescreviam as demais configurações ([00:41:14](https://docs.google.com/document/d/1zqt1oSGGUS9ROlaVrHI_kqdHCRbs_AC47SuQIV3CH2I/edit?ouid=108913238464406425154#heading=h.1hhmgprahuac)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=E2znIszxuQf_HcX2_7CyDxIOOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 26, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:21**

  

**Karoline Benatti:** Oi, bom dia.

**Aleff Alves Porto:** Opa, Carol, tudo bem?

**Karoline Benatti:** E você,

**Aleff Alves Porto:** Joia?

**Mateus Teixeira Castro:** Opa, bom dia.

**Karoline Benatti:** bom dia,

**Aleff Alves Porto:** Mateus.

**Daniel Gonçalves:** Bom dia,

**Karoline Benatti:** Tô vendo muito. Bom dia,

**Daniel Gonçalves:** Aba aberta de semana passada ainda.

**Manoel Jose De Freitas Neto:** Ficou para trás, viu, gente?

**Daniel Gonçalves:** De boa. Carol, acho que ela falou que já volta. Mateus tá aí já também. Tá,

**Mateus Teixeira Castro:** Tô aqui.

**Daniel Gonçalves:** pô. Esqueci de café hoje, cara. Preciso. É isso que tá faltando. Eh, bom, eh, a gente teve uma retro, eu acho que foi bem legal pra gente ter uma visão de alguns pontos ali de métricas, né, na sexta passada. E acho que até alguns pontos que eu mencionei lá na questão do tempo do Harness e tal, eu já vi que até o Manu na própria sexta já começou a mexer lá para ver. Eh, mas eu acho que a gente vê aqui essa semana o que que cabe. Eh, aí primeiro eu queria passar no que que a gente tinha planejado de semana passada para eu entender se a gente fez essas coisas ou a gente ainda precisa endereçar, porque eu lembro que eh até algumas coisas não tinham histórias ou cards lá no no Gira.

  
  

### **00:05:39**

  

**Daniel Gonçalves:** Eu não tenho certeza se elas foram feitos. Eh, um deles aqui, eu acho que até você tinha já colocado semana passada, né, acho que um PR, mas eu tinha ficado na dúvida se tinha mais coisa a ser feita ou aquele era suficiente para entender que o gelador adicionar learning ao sheer ou ainda precisa de mais coisas? Tá mutado.

**Aleff Alves Porto:** Então eu acho que acho que a gente pode fechar isso, mas ainda eu não consegui, pelo menos nos meus PRs, validar isso, sabe? Eh, eu não vi ainda o zelador postando um she learning, não sei se quem tá usando aí já viu, mas a fitur já foi adicionada.

**Manoel Jose De Freitas Neto:** Pô, não vi também não, velho. Bom, a gente dar uma validada.

**Aleff Alves Porto:** О.

**Daniel Gonçalves:** Beleza? Então vou deixar aqui porque vai que a gente tem que voltar. Eh, eu vi que isso aqui também foi mexido semana passada. Até o Laurel tinha perguntado eh uns pontos sobre isso. Ainda tem alguma atividade pra gente fazer sobre isso?

  
  

### **00:07:05**

  

**Manoel Jose De Freitas Neto:** Não, não, velho. Já fiz, já, já corrigi pro, pra frente, já modifiquei o hardness, já mandei a lista das coisas que o que o que o Harness colocava e falta só a hora de fazer a limpeza agora dos

**Daniel Gonçalves:** Isso aqui vale um release, né? que

**Manoel Jose De Freitas Neto:** porque também acho que vale também. Acho que vale. Acho que eu vou, eu faço ela aqui, pode deixar.

**Daniel Gonçalves:** até então tinha uma certa obrigatoriedade de rodar o EICT. Agora não vai ter isso mais aí.

**Manoel Jose De Freitas Neto:** Uhm.

**Daniel Gonçalves:** Boa. Então isso aqui eu vouar. Isso aqui também é. Aí já é mais uma. Ah, não, isso aqui é das specs, né?

**Manoel Jose De Freitas Neto:** É, não, mas o que eu o que eu fiz, a anterior, ela coloca isso daí, ó.

**Daniel Gonçalves:** Ah,

**Manoel Jose De Freitas Neto:** no 20,

**Daniel Gonçalves:** então isso aqui também tá feito.

**Manoel Jose De Freitas Neto:** tá?

  
  

### **00:08:08**

  

**Daniel Gonçalves:** Boa. Eh, semana passada a gente conversou também, foi, se foi quinta ou sexta, agora eu tô perdido. Eh, que o Mateusou quinta e sexta,

**Manoel Jose De Freitas Neto:** Acho que foi quinta e sexta.

**Daniel Gonçalves:** né? Mateus trouxe pra gente uma um estudo ali, acho que foi bem rico também. Aí a gente até pivotou, né? a gente não vai tratar mais no ambiente viw e sim no de stage, né? aqueles pontos ali. Eh, eu vi que tem umas spikes no bard. Eu, a impressão que eu tenho é que elas foram feitas antes da gente ter discutido ou ter finalizado as discussões semana passada ou elas, essas spikes, elas têm relação S. com a definição que a gente já teve, tipo, depois de semana passada.

**Mateus Teixeira Castro:** Elas foram feitas antes da a definição. Vou est limpando algumas ali que podem que a gente não vai precisar mais fazer por conta da das definições ali.

**Daniel Gonçalves:** Hum. Eh, mas eu entendi que a gente já definiu um escopo mínimo, né?

  
  

### **00:09:27**

  

**Daniel Gonçalves:** algo que a gente precisa ser feito ali e tal.

**Manoel Jose De Freitas Neto:** Eu

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** Aí vem uma dúvida, o que que você, Mateus, Manu, lá, Carol, também eh acham que cabe pra gente fazer essa semana desse C stage, por de dado que a gente discutiu semana passada, que que essa semana a gente conseguiria avançar?

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** acho que a gente já poderia começar o plugin de ALF, fazer os testes e fazer o takeover mesmo,

**Daniel Gonçalves:** Login de autenticação.

**Manoel Jose De Freitas Neto:** já pode começar, já pode, a gente pode fazer o comando, né? Já, já tá bem bem definido como é que vai ser isso aí.

**Daniel Gonçalves:** Uhum. E tipo, pensando nessa semana, cabe eh essas duas atividades.

**Manoel Jose De Freitas Neto:** Acho que cabe.

**Daniel Gonçalves:** Boa. Eh, sobre o Design System, Carol. Eh, semana passada a gente tinha falado também da publicação do design Creator do Rollout, só que eu acho que isso aqui já é mais macro, né? Acho que eh não era uma coisa que necessariamente a gente ia fazer semana passada, ou você me corrige, tipo, acho que dia 3/11 que tá a ideia de publicar o design creator, né?

  
  

### **00:11:11**

  

**Karoline Benatti:** Isso. Essa semana a gente vai fazer o último teste interno ali com a E com o Luiz lá no no edit de comprovante

**Daniel Gonçalves:** Угуm.

**Karoline Benatti:** de residência e a gente já fez mais uns três, quatro testes eh de ponta a ponta, né, do plugin. Então, acho que é só pra gente pegar os últimos ajustes mesmo e e aí na na terça-feira a gente divulga para todo mundo. E aí eu tô já pegando para fazer o próximo. épico que a gente tem do design system que é de métricas, né? Aí tem algumas coisas que a gente vai precisar instrumentar para entender a doção, tal.

**Daniel Gonçalves:** Uhum. Isso aí se quiser incluir a gente, talvez.

**Karoline Benatti:** Ótimo.

**Daniel Gonçalves:** Eh, eu acho que até a adoção do Har em si, da forma que eu fiz ele, talvez não seja o ideal. Eh, então,

**Karoline Benatti:** Uhum.

**Daniel Gonçalves:** para a gente instrumentar métricas do design system, a gente começa a ligar os pontos também, certo?

**Karoline Benatti:** Ótimo. É, eu ainda não peguei eh para estressar todas as tarefas que vão ter nesse épico, né?

  
  

### **00:12:14**

  

**Karoline Benatti:** Só tem um épico lá criado e algumas tarefinhas pontuais que eu fui precisando fazer assim, só para eh instrumental básico assim, né? pra gente conseguir pegar quem que tá usando e tal, mas eh dá pra gente definir melhor, eu acho, pegar uma daily talvez final de daily a gente define melhor como que vai ser essas métricas e abre as tarefas.

**Daniel Gonçalves:** Uhum. Beleza? Então, falando de design system, tem esses testes e provavelmente tem algum ajuste ou outro ali para ser feito, né, conforme a galera vai ter estudando.

**Karoline Benatti:** É. Uhum.

**Daniel Gonçalves:** E o foco da semana tá nesse épico de métricas. Seria isso?

**Karoline Benatti:** É, mas eu vou começar ele, né? Então é mais pra gente entender o que que que vai ter dentro, né? Que que a gente quer instrumentar, o que que já existe, como que a gente aproveita.

**Daniel Gonçalves:** Uhum. Beleza.

**Karoline Benatti:** Угу.

**Daniel Gonçalves:** Então de design system temos essa atividade, essas duas, né? Acompanhar os testes e eh evoluiu o época de métricas. Eh, aí, Manu, sobre o Hypercare,

  
  

### **00:13:29**

  

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** eh, será que a gente consegue avançar alguma coisa aqui ou a gente ainda tem um uma foundation dependência desse cara?

**Manoel Jose De Freitas Neto:** ganhei esse épico. Eu acho que dá pra gente avançar no lado que cabe ao hard, sabe que a gente tinha combinado. Deixa eu pegar as decisões que eu fiz do épico aqui, que eu acabei esquecendo.

**Daniel Gonçalves:** Larog.

**Manoel Jose De Freitas Neto:** Agente loop quality gate. Ps menores. Eu não criei um épico. Eu criei um épico. Ah, tá em backl. Tá em backl. Eh, acho que eu ah, tem um bloco de upstream hypercente para definir escopo mínimo. Tá aqui, ó. Deixa eu pôr isso na tela aí. Tá aí. Eh, foi baseado na nas conversas que a gente teve, decisões, algumas decisões ali.

  
  

### **00:14:45**

  

**Manoel Jose De Freitas Neto:** Tem algumas coisas pra gente pra gente medir ainda aí. Você pode descer mais aí, tem alguns spaikes pra gente fazer, ó. eh definir esse escopo mínimo do hypercare, né,

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** que é uma janela saudável, definir qual é o gatilho de deploy, eh definir uma observabilidade por design ali, como é que vai ser. Então, a gente mandaria o RAS para isso. Aí também começar a fazer essas fazer essas outras histórias ali, mas não eu acho que as histórias estão as histórias estão previstas aí. Mas eu acho que ess elas vão elas provavelmente vão mudar dado o spike, continuação desse spike aí. Aí eu vou conversar com vou conversar mais um pouco ali com o Rafael, vou puxar o Aurélio também, eh, pra gente entender como é que a gente pode fazer essa questão doc. Mas eu acho que assim, acho que esse pode ser um pode ser um item que a gente pode deixar em backlog e aí a gente continua na questão da observabilidade by design.

  
  

### **00:15:55**

  

**Manoel Jose De Freitas Neto:** Eu posso puxar o Woodson, posso puxar ali as outras pessoas pra gente entender como que a gente coloca o hard,

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** porque não não vai ter meio não vai ter bem hypercando, né?

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** Угуm.

**Daniel Gonçalves:** Só que o observabilidade by design ele é quase com pré-requisito para isso funcionar, né? imagino ser um um épico também, né? A gente pensar de certa forma

**Manoel Jose De Freitas Neto:** Provavelmente

**Daniel Gonçalves:** isso também é não que garante, né? Mas eh traz mais confiabilidade para um fluxo de desenvolvimento agente também, né? a gente coloca a observabilidade como um quase um must have ali quando a pessoa vai rodar um vales, sei lá, sei como é que vai ser a forma que a gente vai resolver isso nisso.

**Manoel Jose De Freitas Neto:** Não é,

**Aleff Alves Porto:** F.

**Manoel Jose De Freitas Neto:** eu acho que são conversas que a gente tem que fazer com o time ali de foundation pra gente entender como vai, até mesmo qual é a visão do de observabilidade by design, sabe?

  
  

### **00:17:12**

  

**Manoel Jose De Freitas Neto:** alguns aprendizados que eles tiveram. Acho que eles estão tendo algumas conversas nos times, né, para fazer algumas alguns encursos ali no no stream, como tava tendo ali em bem quem tá tendo em LAA agora também. E aí eu acho que é é ter pegar esses aprendizados e colocar, sabe?

**Daniel Gonçalves:** Uhum. Beleza.

**Manoel Jose De Freitas Neto:** Sì.

**Daniel Gonçalves:** Isso aqui lançamos também. Eh, isso aqui foi de semana passada também. Eh,

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** mas eu acho que foi foi aquela trad que você tinha até criado, né? Olha, se eh a gente coloca exponencial exponencial não, não é na na múltiplo de dois também não, né? Tipo, é soma dois, né?

**Aleff Alves Porto:** Isso é isso meio que a gente

**Daniel Gonçalves:** Eh, pode falar.

**Aleff Alves Porto:** definiu ali que a gente não vai pôr, não vai tirar esse fluxo de de ser fixo, né? Porque a gente viu que pode ser que aumente muito custo, né? Então a gente preferiu ali primeiro só aumentar um pouco dos PRs XL XXL, que aí a gente vai aumentar a o fluxo ali para três e também no XI aumentar um pouco do ROY dele, que atualmente a run ali tava sendo por run, né?

  
  

### **00:18:47**

  

**Aleff Alves Porto:** E aí a gente vai aumentar para esse XL e XXL de o XL a gente vai pôr 3 e o XXL de 4 pra gente entender se vai parar com essas travas ali de ROY e também mapear ali se vai aumentar muito o custo. a gente já tem uns custos médios ali de PR nas métricas e vai dar para avaliar esse e isso já, tipo, os PRs já estão abertos aí, eu já tô tô revisando ele e mandei até algumas coisas ali pro pro Evando, na verdade.

**Manoel Jose De Freitas Neto:** Eu eu mandei aquele link lá daquela palestra hoje para para você dar uma olhada. Tem coisas bem interessantes ali que a gente pode analisar que é como um dos exemplos, eu acho que acho que a gente tinha até falado que era talvez separar os separar a gente, sabe? Separar os modelos e colocar modelos mais baratos para fazer mais fazer algumas outras coisas. Qual? Eu sei que é um, eu sei que vai ser um grande desafio fazer isso,

  
  

### **00:19:49**

  

**Aleff Alves Porto:** Eu

**Manoel Jose De Freitas Neto:** mas é uma boa a gente analisar o, a utilização disso daí, certo?

**Aleff Alves Porto:** concordo. Quanto.

**Daniel Gonçalves:** Boa. Aí, voltando no fluxo aqui, né? Eh, eu acho que do nosso lado a gente acho que temos bastante coisa já para fazer essa semana. Eh, são frentes diferentes, né? Acho que vai ser talvez a primeira semana que a gente vai ter algumas frentes acontecendo, né? Tipo, uma olhando parte do hyper care, uma olhando pro staging, eh, uma olhando para development loop assim com o shepix e também aqui com design system prototype interface building ali, né, com design system. Então, tipo, a gente tem vários trechos do fluxo agêntico aqui sendo evoluídos, né? De uma forma, isso é legal, porque a gente começa a conectar os pontos. né? Acho que e tem uma outras frentes estão rodando em paralelo que não são aqui da Factory, mas estão acontecendo também. O produto design também tá fazendo uma experimentação ali com teste AB. Eh, eu acho que em algum momento isso vai respingar na gente aqui pra gente instrumentar isso de alguma forma coerente.

  
  

### **00:21:22**

  

**Daniel Gonçalves:** Ah, mas ainda tipo não tá necessariamente aqui. Pode falar.

**Aurelio Saraiva:** Eh, esse de produto aí, eh, provavelmente eu devo subir uma primeira versão aí em produção, não em produção, né, mas de forma autônoma também, né? Então, devo pegar ali o que o pessoal tá fazendo e subir, tá? Tem algumas conversas hoje iniciais só para sobre isso aí, mas só para você saber, tá? Hoje esse processo ele roda na máquina ainda do de alguém, né? E eu devo fazer alguma coisa muito similar ao zelador ali para poder subir pelo menos uma versão inicial de forma autônoma, né?

**Daniel Gonçalves:** Aí é o mesmo esquema, tipo, pega sinais ali de do data doog,

**Aurelio Saraiva:** Isso,

**Daniel Gonçalves:** de outros lugares.

**Aurelio Saraiva:** isso vai pegar do vai pegar informações do data doog, eh, algumas informações do headshift também. Essa reshift eu não sei ainda como é que eu vou conectar, mas eh vai gerar os sinais, né, e vai abrir os pernos projetos também, né?

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** Mas aí é eh ainda não tem nada, tá? Mas só para você saber que já estamos olhando já para transformar isso em um ou um projeto de teste autônomo, né?

  
  

### **00:22:36**

  

**Aurelio Saraiva:** E não um projeto de teste que alguém vai lá dar enter, né?

**Daniel Gonçalves:** Uhum. Boa. É isso aí. Eu acho que vai ser legal no tipo vai ser uma estrutura parecida com o zelador, mas tipo invocar o zelador para abrir os pés ou invocaria tipo o harness?

**Aurelio Saraiva:** Eh, eu não sei ainda. Eu tô, tá bem, tá bem no começo, tá? Eh, eu vou tentar juntar tudo num orquestrador só,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** sabe? Eh, no zelador, né? Eh, e aí porque lá dentro eu já já tenho o controle de médica, tem o controle de budget, tem cara, eu tenho uma série de de guardios aí, né? Eh, que se eu colocar em outro, vou ter que começar a replicar, né, também, tipo, replicar, por exemplo, o o que que o agente poderia ou não eh editar, sabe? Afrouxar teste, mudar circun e mudar code, né? Tem que começar a replicar todas as regras de guardio, né? Então começa a gerar um pouco mais de problema duplicar,

**Daniel Gonçalves:** Hum.

  
  

### **00:23:40**

  

**Aurelio Saraiva:** mas eh tô tentando ver uma forma de a gente unificar aqui, né?

**Daniel Gonçalves:** Sim. É porque eu penso, é, idealmente seria seria no mesmo lugar mesmo, mas pensando tipo um um uma automação У. correção de bug ser a mesma que faz experimentação AB, mas ali

**Aurelio Saraiva:** É que é que é indiferente, né? Porque o que o que muda é o assim, eu tenho os workflow de entrada, né? Então o workflow de entrada é ou ele verifica o dat dog pegando erros, então ele vai abrir uma iso sobre sobre possíveis problemas de erros. um outro agente vai refinar, né? Eh, e o outro agente vai executar. O ponto é que eh dá pra gente trabalhar com label. Ó, só aquela aquela eh aquela ISO, né, ela veio da onde?

**Daniel Gonçalves:** Ok.

**Aurelio Saraiva:** Ela veio de uma melhoria de produto ou uma melhoria de manutenção. Consigo classificar isso aí, né? E na hora do refinamento, a mesma coisa, né? consigo saber, olha, isso é uma isso é uma iso relacionado ao produto, isso é uma iso relacionado à manutenção.

  
  

### **00:24:50**

  

**Aurelio Saraiva:** Então, eh quando a gente for fazer o refinamento de forma automatizada, né, eh a gente consegue colocar eh workflow específico para isso, ou seja, workflow de desenvolvimento, workflow de produto, né, assim como o fluxo de desenvolvimento e o fluxo e desenvolvimento relacionado a produto, fluxo de desenvolvimento relacionado à manutenção. Dá para dá para bifurcar aqui, né, eh, tranquilamente. E aí aproveita todo todo o guarda- rios, né, em volta do do processo já, né, até porque a solução que foi feita,

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** ela foi feita com usando open hands também, né, então eh não tá difícil de de portar, né?

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** Mas assim, mas eu não tenho muito mais detalhes não, tá, Daniel? Eu vou ver mais detalhes, mas eu eu mantenho vocês atualizado também de como é que tá avançando essa parte, tá? Porque isso é interessante vocês acompanharem, né? Até porque pode ser o próximo etapa aí para de evolução, né?

**Daniel Gonçalves:** Sim. É porque pensando nesse fluxo agente experimentação AB, ela eh de fato ela vai ser quase um requisito em algum momento, né?

  
  

### **00:26:02**

  

**Aurelio Saraiva:** Sim, de fato.

**Manoel Jose De Freitas Neto:** Ô Ar, depois você pode me incluir nessa nessa parada aí, velho, para ficar acompanhando de curiosidade mesmo.

**Aurelio Saraiva:** Tinculou. Sim, eu tenho uma conversa hoje à tarde só com uma rapidinho para pegar um um overview de tudo, né? Mas nas próximas já já te concl.

**Manoel Jose De Freitas Neto:** Ш.

**Daniel Gonçalves:** Beleza. Eh, bom, pessoal, acho que de planning é isso ou aí, pensando mais no seu ponto aí, Alf, eh, esses ajustes, né, tipo o zelador X ali, eh, seriam mais esses mesmos, né, gente, pegar um lapidar, né, tipo o R, eh, essas coisas. Yeah. você enxerga algumas outras atividades pra gente evoluir essa parte do fluxo, né, de revisão com Iar ali. Outros

**Aleff Alves Porto:** Então, eh, eu enxergo mais ou menos aí o o que o Manu falou sobre tentar testar outros modelos, sabe? Eu acho que é um contexto um pouco maior assim, mas eu acho que vai ser válido pra gente, tá? Bater para aí já é olhando para custo.

  
  

### **00:27:26**

  

**Aleff Alves Porto:** Não sei se é a prioridade, mas eu acho válido.

**Daniel Gonçalves:** modelos de H\&M para revisão.

**Aleff Alves Porto:** Sim, talvez menores, tipo para certos tipos, né, de de PRs, coisas do tipo assim.

**Daniel Gonçalves:** Tipo, outros modelos que a gente tem disponível no Bed Rock ou a gente iria para tentar achar mais aberto assim?

**Aleff Alves Porto:** Então, acho que o o bad rock pode ser meio limitado hoje, né? Então, talvez isso englobe até fazer outros testes, sabe? nem que seja locais e trazer pelo menos insumos ali de pô velho, acho que esse modelo a gente, se a gente usasse talvez ia ter que ter ganhos e e tentar instrumentar outras coisas.

**Aurelio Saraiva:** Eh, você tem um exemplo de modelos aí, eh, que a gente não suporte assim, porque assim, a minha minha dúvida, ô, é assim, eh, e eu até entendo outro outros modelos e tudo mais aí, sabe? Mas eh se a gente opta por alguma coisa fora do badrock, cara, isso aumenta drasticamente a complexidade do de várias paradas, sabe? Então assim, mesmo que roda local, depois a gente não consegue eh sair do lugar para botar em produção, sabe?

  
  

### **00:28:54**

  

**Aurelio Saraiva:** Eh, por exemplo, o próprio X configurado para trabalhar com bad, né?

**Aleff Alves Porto:** гу

**Aurelio Saraiva:** Eh, aí o que acontece, ter que fazer um forque do mudança lá dentro do código para trabalhar com outro modelo. Aí, eh, sei lá, começa eh, começa a fugir um pouco do eh do foco que eu acho que assim é tentar encontrar alguns problemas, né? E e eu acho que a gente vai acabar transferindo paraa infraestrutura, que eu acho que não é o que o foco daqui, sabe? Não sei. Eu tentaria explorar o máximo ainda os que a gente tem disponível, sabe? Eh, sei minha minha sugestão aqui, tá? Mas a não ser que tem alguma coisa, cara, que é extraordinária, sabe? p\*\*\*, temos que usar, né?

**Manoel Jose De Freitas Neto:** Eh, não, eu eu concordo aí com com Aurélio. Eh, eu acho que se o o intuito de fazer modelos, rodar modelos locais seria mais para rodar, mais para testar, né, Alf? Não, não seria pra gente subir nada do tipo, mas uma coisa que eu que eu ponheria ali,

  
  

### **00:29:58**

  

**Daniel Gonçalves:** Yeah.

**Manoel Jose De Freitas Neto:** eu tava até eu tava até conversando com o Evandro sobre é que a gente use hoje usa só um modelo que é como eu falei, né? A gente a gente usa só um modelo para tudo hoje. E aí eu acho que a gente deveria deveria usar outros modelos pra gente para determinadas coisas para coisas específicas. Então, por exemplo, a gente tem lá o GPT6 no B Rock, a gente só só usa o GLM3. Então, a gente poderia realmente pensar numa arquitetura de de muita gente mesmo, mas eh analisando analisando quais modelos pegar, quais quais quais arquivos quais arquivos vão ser pegos e assim por diante. E aí também separar esses modelos e separar separar isso sem gente, sabe? Tipo com contexto limpo de cada de cada coisa, sabe? Seria interessante a gente, eu acho que seria interessante a gente ir nessa linha

**Aleff Alves Porto:** Certo. M.

**Daniel Gonçalves:** interessante que No.

  
  

### **00:31:06**

  

**Manoel Jose De Freitas Neto:** e nessa linha de tipo conseguir gerenciar o conseguir gerenciar o contexto e até a gente separar vários utilizar vá a mais de um modelo no mesmo na mesma revisão, sabe? um modelo mais barato para determinada atividade, um modelo mais caro para determinada atividade e assim por diante.

**Aleff Alves Porto:** Tipo, a gente hoje a gente até categoriza os PRS, né? Tipo, então já temos pelo menos essa segmentação aí. Dá para fazer alguns testes.

**Manoel Jose De Freitas Neto:** Tem uma coisa que eu acho que que a gente pode fazer também que o que ele não tem, é uma um eval das um EVAL dos Pings que o que que o que teve. Eu criei uma issue ali pra gente como pra gente pensar eh pra gente ter o pra gente procurar procurar entender. Coloca ela aí, por favor. Ó, essa daqui, ó, medida o gerador de find.

**Daniel Gonçalves:** Ja.

**Manoel Jose De Freitas Neto:** Eh, hoje a gente não mede se o olhou, se o teve, se os evalos do ki foram bons ou não, sabe?

  
  

### **00:32:31**

  

**Manoel Jose De Freitas Neto:** A gente acaba medindo, a gente tem muita medição ali de no harness, né? Mas hoje a gente não tem uma medição aqui no TI. Então, poxa, não tô falando pra gente fazer isso aqui agora, mas seria interessante a gente começar a pensar numa forma de o X realmente entender. Será que esse evalu aqui que eu que eu peguei, será que esse esse F que eu peguei realmente faz sentido? Faz sentido, sabe?

**Aleff Alves Porto:** Entendi. Sì.

**Daniel Gonçalves:** É, isso aí vai ser f\*\*\*, eu acho. quando que um fine faz sentido ou não, porque eu acho que historicamente uma revisão de PR, ela é muito subjetiva mesmo para humano, né? Dois devs seniors revisando o mesmo PR. Um vai achar que uma coisa crítica e o outro não.

**Manoel Jose De Freitas Neto:** Mas hoje a gente já tem isso meio que resolvido dentro do próprio sabe? Eh, por exemplo,

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** as a gente já tem as nossas próprias categorias ali de o que já tem as próprias categorias dele, se ele comenta, se ele aprova e tudo mais.

  
  

### **00:33:48**

  

**Manoel Jose De Freitas Neto:** Então, acho que faz muito sentido a gente começar a entender se a gente, se essas categorias elas estão realmente fazendo sentido, certo? Então, por exemplo, uma a gente poderia ter uma um um workflow dentro do ti que faz um pulling uma vez na semana, uma vez uma vez no dia ou uma vez na semana, não sei, tô pensando só dele entender os PRs dele, os PRs que tem ele como como aprovador e ele começa começar a analisar dentro do do LLM, do LLM, sabe? entrou no cont se se os findings do tão tão a gente tem muito finding, tem muitos findings, a gente tem a questão da do learning, mas como é que a gente garante que o find tá que a gente não tem dizendo aquele find tá legal ou não tá legal, só tem local na máquina do do do usuário até o selador também, mas o próprio K ele não sabe

**Daniel Gonçalves:** Uhum. Não, total aí,

**Aleff Alves Porto:** Да.

**Daniel Gonçalves:** tipo, sua sugestão é puxar isso aqui essa semana também.

  
  

### **00:35:02**

  

**Daniel Gonçalves:** Угу.

**Manoel Jose De Freitas Neto:** Não, não. Eu acho que é isso aí tá até em backlog. Eu acho que a minha sugestão é mais a gente fazer o fazer isso que o Alfalou de ver a Vai lá. de de ver de ver o subagente, de analisar aqui o outras outros modelos, porque eu acho que aí sim vai ser, eu acho que a gente precisa começar a entender o custo por token ali do tipo.

**Daniel Gonçalves:** Não, beleza. Sentido. Acho que é isso.

**Manoel Jose De Freitas Neto:** Eu

**Aurelio Saraiva:** Что?

**Daniel Gonçalves:** Então, galera, fazemos uma mais enxuta aí. Possar algum aviso pra semana. M.

**Aleff Alves Porto:** Так.

**Manoel Jose De Freitas Neto:** tô, o último aviso é que eu tô ali fazendo parte de um de um grandissíssimo piloto do curso. E aí eu tô fazendo algum fins dentro do Haris, né? Tipo, eu mandei mandei ali pro Alum que remove o Eval Superpers que a gente tava rodando sem sem na verdade a gente nem tava rodando mais, né?

  
  

### **00:36:32**

  

**Manoel Jose De Freitas Neto:** Era só o one shot e acabou. Então, eu tô fazendo ali umas limpezas e eu também criei

**Aleff Alves Porto:** Ah.

**Manoel Jose De Freitas Neto:** algumas issos no hardness ali. Eu vou só tomar cuidado para não encher de back não encher de de backlog, mas são coisas que a gente achou ali do do

**Daniel Gonçalves:** Угу.

**Manoel Jose De Freitas Neto:** da play da retro, né, da da sexta-feira. Então eu já tô modificando o build, já tô modificando ali algumas coisas. O Luís também me mandou um relatório aqui que ele fez de um ele fez um teste e ele tem ali alguns achados muito parecido com que eu muito parecido com que eu eu achei também. Eh, e aí eu vou dar uma olhada, vou mudar para vocês e e vou e e eu vou botar aqui também. Mas é mais, eu não sei, eu não sei Dani se entra em kick win ou house, sabe? Mas faz parte de melhorias no tipo, por exemplo.

  
  

### **00:37:47**

  

**Daniel Gonçalves:** Eu acho que se forem coisas rápidas, eu acho que é ruim, porque se a gente melhora o fluxo do harness, gera valor para quem é utilizador, né? Não é só uma atividade de correção, ajuste.

**Manoel Jose De Freitas Neto:** Ah, beleza. E e aí além disso, eu vou tentar correr para entregar o o catálogo de o plugin do catálogo de AI no developer hub essa semana, porque tá já tá o PR já tá aberto faz um tempinho, mas ele ele já tá um PR, ele já é um PR bem grande.

**Daniel Gonçalves:** Eu

**Manoel Jose De Freitas Neto:** Eh, e o Rafa falou já de uma olhada nele e aí eu vou até uma conversa com se também hoje hoje ele pra gente entender algumas coisas, tá?

**Aurelio Saraiva:** Ah, beleza.

**Manoel Jose De Freitas Neto:** E é isso aí da minha parte, né? para todos.

**Daniel Gonçalves:** coloquei uma coisa.

**Mateus Teixeira Castro:** Yeah.

**Daniel Gonçalves:** coisa genérica, tipo otimizações no harness,

**Mateus Teixeira Castro:** Yeah.

**Daniel Gonçalves:** eu acho que é um conjunto de atividades ali, né?

  
  

### **00:39:05**

  

**Manoel Jose De Freitas Neto:** Beleza.

**Aleff Alves Porto:** Boa. Só lembrando aí que o o marcou uma call hoje pra gente. marcou para hoje do agente observaril tarde a acredito que sim,

**Daniel Gonçalves:** Essa é para coleta de métrica do cloud code.

**Aleff Alves Porto:** tipo, como que a gente pode instalar aqui na máquina e começar a entender ali qual arquitetura a gente usa para ter as métricas e tal.

**Daniel Gonçalves:** Beleza.

**Mateus Teixeira Castro:** Eu tenho um ponto, pessoal. Essa semana v acompanhar minha esposa ali no no ultrassum ali que tá fazendo da da gravidez dela ali. Então, na quarta-feira na parte da manhã ali de ficar um pouco pouco off aí, só que a gente vai lá fazer outra lá para ver se tá tudo certinho.

**Daniel Gonçalves:** Tá quantos meses?

**Mateus Teixeira Castro:** Mano, já tá para, tá no finalzinho já. Tá entrando no oitavo agora. Previsto para nascer em dezembro.

**Daniel Gonçalves:** Ó,

**Mateus Teixeira Castro:** Eu entrei,

**Manoel Jose De Freitas Neto:** que velho.

**Mateus Teixeira Castro:** entrei no time aqui já, daqui a pouco já vou ter que ficar uns dias fora aí.

  
  

### **00:40:18**

  

**Daniel Gonçalves:** não é massa demais.

**Manoel Jose De Freitas Neto:** Tá tudo bem,

**Aleff Alves Porto:** Nossa,

**Manoel Jose De Freitas Neto:** cara.

**Aleff Alves Porto:** você é louco.

**Mateus Teixeira Castro:** É, tô meio tô meio comido.

**Aurelio Saraiva:** Dorme um pouquinho mais agora.

**Mateus Teixeira Castro:** É,

**Aleff Alves Porto:** É.

**Mateus Teixeira Castro:** então, ontem ontem todo todo mundo me falou isso.

**Manoel Jose De Freitas Neto:** Aproveita para dormir agora.

**Mateus Teixeira Castro:** Acho que eu nunca dormi tanto igual dormi ontem. Só acordei, só saí de casa para ir votar e voltei e dormir o restante do dia. Então, meio animado, bastante animado, pouco com medo, mas mais animado que comer.

**Manoel Jose De Freitas Neto:** Tá certo. Se não tivesse com medo, não ia ser um bom pai não.

**Daniel Gonçalves:** Boa. Eh, eu também tenho uma consulta médica amanhã, 11:30. Eh, como eu tô no interior, eu posso sair daqui 11:25 que eu chego a tempo, mas eh que a gente não tem agenda às 11:30, mas eu aviso amanhã também quando tiver saindo. Tem mais algum ponto aí do seu lado, Aurélio?

  
  

### **00:41:14**

  

**Daniel Gonçalves:** Além do experimento AB, que poderia resvalar na gente aqui ou

**Aurelio Saraiva:** Eh, pensando aqui. Acho que não. Só isso.

**Daniel Gonçalves:** beleza.

**Aurelio Saraiva:** Acho que só ah, só um outro detalhe ali rapidinho, mas a eh eu devo rodar essa semana lá o a remoção do do ponto cloud tá nos repositórios aí.

**Aleff Alves Porto:** St.

**Manoel Jose De Freitas Neto:** Beleza. Era um ponto que a gente tava precisando já dar já dar seguimento também.

**Aurelio Saraiva:** Não, gente, tem repositório que eu entro, gente. Eu tô eu tô bem irritado assim que eu eu estarto o Cloud ali, cara, e ele começa com Haiku. Olha que maravilha. Aí eu me forço, toda vez que eu tenho que digitar ali, eu tenho que eu tenho que mudar o o modelo porque é porque se tá definindo no repositório,

**Aleff Alves Porto:** Que loucura, velho.

**Aurelio Saraiva:** ele tem preferência sobre todas as config, né?

**Aleff Alves Porto:** Uhum.

**Daniel Gonçalves:** Vamos lá. Todo mundo vai gostar dessa keepeping aí.

**Manoel Jose De Freitas Neto:** Eh

**Daniel Gonçalves:** Beleza, galera? Então, de pleno é isso. Eh, aí, Mateus, como que você prefere? Tipo, você modifica ali os cards para para

**Mateus Teixeira Castro:** Sim.

**Daniel Gonçalves:** ser boa.

**Mateus Teixeira Castro:** Sim.

**Daniel Gonçalves:** Beleza. Deixou, galera.

**Mateus Teixeira Castro:** Então,

**Aleff Alves Porto:** Boa. Valeu. Valeu,

**Manoel Jose De Freitas Neto:** Valeu, gente.

**Mateus Teixeira Castro:** valeu,

**Aurelio Saraiva:** Ho.

**Mateus Teixeira Castro:** pessoal. M.

  
  

### **A transcrição foi encerrada após 00:43:12**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr