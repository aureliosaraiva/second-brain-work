# **ð Observações**  

 set. 30, 2026

## **Conta AWS de dados**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br)

Anexos [Conta AWS de dados](https://calendar.google.com/calendar/event?eid=M21oM280djN1Y2EyM3NxaHM2OWUzcDNiOWkgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?usp=drive_web&tab=t.homxyxfzwob) 

  
  

### **Resumo**

Reunião abordando automações e implantações e consolidação da infraestrutura de dados.  
  
**Automação e Deploy Padronizado**  
Discussão sobre o uso de inteligência artificial para tarefas repetitivas e avanço do novo modelo de deploy padronizado para backends.  
  
**Infraestrutura de Dados**  
Avaliação da fragmentação de contas na AWS e estratégia de migração para o Databricks.  
  
**Consolidação e Segurança**  
Planejamento para a consolidação de contas de dados e documentação de vulnerabilidades de rede identificadas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Revisão da estrutura de catálogo no Backstage para agentes de IA através de recursos do Backstage** Rafael Leonardo colocará seu pull request em rascunho para repensar o uso de recursos no Backstage para representar agentes com base na discussão da agenda.
  - **Consolidação e reestruturação das contas AWS de dados utilizando a conta Bank Fácil** A equipe avalia adotar a descontinuação da conta de dados SCD e consolidar a conta Bank Fácil como North Star com uma conta produtiva e uma de staging para dados.

  

## **Alinhada**

  - **Adocão de abordagem opinativa para reestruturação e consolidação de dados** Rafael Leonardo puxará os próximos passos e conversas iniciais com Ti e Keller, adotando uma abordagem mais opinativa sobre a reestruturação de dados.
  - **Geração e compartilhamento de documento sobre problemas de infraestrutura de dados** A equipe gerará um documento completo detalhando todos os problemas de infraestrutura de dados para compartilhar com Ricardo.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Revisar PR: Retornar o PR para o estado de draft e utilizar a transcrição da reunião para refinar o planejamento do catálogo de agentes no Backstage.
  - \[Rafael Leonardo\] Criar canal: Estabelecer um canal de comunicação com Ti e Keller para discutir a consolidação das contas AWS e a estratégia de dados.
  - \[Rafael Leonardo\] Documentar problemas: Elaborar um documento detalhando os problemas atuais de infraestrutura de dados e a fragmentação em múltiplas contas.
  - \[Rafael Leonardo\] Compartilhar diagnóstico: Enviar o documento consolidado com os problemas de infraestrutura de dados para o Ricardo para garantir visibilidade sobre a complexidade da estrutura atual.

  
  

### **Detalhes**

  - **Uso de Inteligência Artificial para Automação de Tarefas**: O problema discutido envolve o esforço manual em tarefas rotineiras de código, como a resolução de problemas de lint que exigem clonar o repositório, abrir a interface de desenvolvimento, executar comandos e abrir uma solicitação de pull. Rafael Leonardo relata ter utilizado a inteligência artificial Claude para resolver um problema de lint e evitar etapas repetitivas, sentindo-se inicialmente preguiçoso com a prática. Aurelio Saraiva concorda que o processo manual envolve muitos cliques e etapas desnecessárias, validando o ganho de eficiência. Não houve uma decisão formal, mas os participantes reconhecem a utilidade da automação para contornar burocracias de desenvolvimento ([00:00:29](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.601bqtg1muqz)).
  - **Solicitação de Instalação da Ferramenta Cursor**: O problema abordado refere-se a uma solicitação de instalação do Cursor na organização Acredita sem visibilidade prévia ou notificações no canal do Slack. Rafael Leonardo afirma não ter acompanhado a discussão inicial, enquanto Aurelio Saraiva comenta ter visto mensagens pela manhã em um contexto atípico. A conclusão é que, embora a situação atual não apresente perigo imediato por não ter sido aceita no GitHub, o tema exigirá atenção futura caso seja aprovado ([00:01:39](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.aibrnly3sji)).
  - **Implementação do Novo Modelo de Deploy Padronizado**: O assunto principal é a transição para um novo modelo de deploy programado para entrar em funcionamento no dia seguinte. Aurelio Saraiva informa que a mudança abrange os backends em Kotlin e .NET, padronizados conforme o planejado, enquanto as linguagens Go, Ruby e Python ficam temporariamente de fora. Rafael Leonardo acrescenta que, no mês seguinte, com a desativação do deploy direto do Credit, esses repositórios legados serão obrigados a adotar o deploy padronizado. Aurelio Saraiva lidera o aviso, com concordância mútua sobre a obrigatoriedade da padronização ([00:02:43](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.fva9igbqnqqm)).
  - **Catalogação de Agentes de Inteligência Artificial no Backstage**: O problema identificado é a falta de visibilidade e declaração dos agentes de inteligência artificial dentro dos repositórios, o que impede o rastreamento adequado de custos. Aurelio Saraiva propõe a criação de um novo tipo de recurso ou o uso de recursos existentes no Backstage, combinados com tags obrigatórias no LightLLM — contendo o nome do repositório, tribo, tipo de audiência (cliente, backoffice ou interno) e nome do agente — para distinguir os custos entre agentes de triagem e execução ([00:03:57](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.dh6qff8k2n1)). Rafael Leonardo pondera sobre a escolha entre componentes e recursos. Como decisão, Rafael Leonardo assume o compromisso de retornar a solicitação de pull para o estado de rascunho, revisar a transcrição da reunião e repensar a estrutura técnica ([00:07:11](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.8p3aexgs3ikp)).
  - **Complexidade e Fragmentação da Infraestrutura de Dados na AWS**: O problema central é a desorganização e fragmentação da infraestrutura de dados da empresa em múltiplos contextos e contas na AWS (incluindo Banco Fácil, Fintech e Scdata), totalizando entre cinco e sete contas que geram sobrecarga e problemas operacionais para a engenharia de dados. Aurelio Saraiva relata reclamações sobre a complexidade de gerenciar múltiplos ambientes sem as habilidades adequadas ([00:08:04](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.31etnb6frzzy)) ([00:12:50](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.du5cbkggghyh)). Renato Zannon relembra tentativas anteriores frustradas de migração para o ambiente SCD Data devido à forte atração gravitacional do ambiente da Banco Fácil e à resistência da equipe ([00:10:30](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.xq99itfgc7sj)). Rafael Leonardo detalha as principais dores: complexidade de comunicação entre contas cruzadas, confusão entre dependências de rede e de permissões de IAM, e a necessidade de acessar dados produtivos para treinar modelos de machine learning ([00:12:50](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.du5cbkggghyh)) ([00:15:22](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.flmibrxyg7em)). A convergência da discussão aponta para o reconhecimento unânime de que o modelo atual é insustentável e exige consolidação ([00:15:22](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.flmibrxyg7em)) ([00:29:13](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.7e2kyonk7bv2)).
  - **Estratégia de Migração para o Databricks e Supressão de Legados**: O problema envolve a necessidade de modernizar o ambiente analítico e eliminar ferramentas legadas em meio a históricos de baixa adesão técnica. Aurelio Saraiva apresenta o andamento das conversas com Júnior, Thiago e Dani Luiz sobre a adoção do Databricks para refazer o ambiente do zero, com a meta de desligar o Redshift, o Metabase e os acessos legados associados ao final do processo ([00:19:00](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.z4b5jkr4k18w)) ([00:26:47](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.o0xviq43o05v)). Renato Zannon e Rafael Leonardo ressaltam o ceticismo decorrente de iniciativas passadas que falharam e resultaram em recuos para a conta da Banco Fácil por conta de urgências operacionais ([00:21:17](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.2r82xzhuj6x3)). Aurelio Saraiva destaca que o foco da liderança (Sérgio e Forkano) no último trimestre em dados cria uma oportunidade real, recomendando envolver Ricardo e Thiago para garantir o alinhamento estratégico ([00:20:09](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.bug9inh0wfq3)) ([00:28:16](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.t08kkz3jgltv)).
  - **Plano de Ação para a Consolidação de Contas de Dados**: O problema aborda a falta de governança e visibilidade decorrente da dispersão de aplicações em várias contas ([00:29:13](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.7e2kyonk7bv2)). Rafael Leonardo sugere como direção principal estabelecer duas contas de dados — uma produtiva e uma não produtiva —, renomear a conta Banco Fácil para dados de produção para mitigar gatilhos mentais negativos, e estruturar o Databricks na Virgínia ([00:31:48](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.3m7thh8ann3y)). Renato Zannon reforça a importância de definir acordos claros sobre o fornecimento de dados produtivos para ambientes externos à produção, evitando transferir toda a carga operacional para a equipe de dados ([00:34:19](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.n38kxsoywa6o)). Aurelio Saraiva defende uma postura mais opinativa da equipe de fundação em vez de decisões estritamente democráticas ([00:35:21](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.ijcf1821c8o)). Como decisão, Rafael Leonardo assume a tarefa de agendar conversas iniciais com Ti, Keller e representantes da fundação para estruturar um grupo de trabalho focado na consolidação ([00:36:23](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.32uf2oodnn77)).
  - **Documentação de Problemas de Infraestrutura e Análise de Segmentação de Rede**: O problema central é a ausência de segmentação de rede adequada e a presença de vulnerabilidades estruturais entre as contas da AWS ([00:37:29](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.fzx3ugdzux8z)). Aurelio Saraiva propõe utilizar a transcrição da reunião para compilar um documento detalhado com todos os problemas de infraestrutura de dados e compartilhá-lo com Ricardo para dar visibilidade executiva ([00:36:23](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.32uf2oodnn77)). Rafael Leonardo apresenta os resultados de uma varredura com a ferramenta Cartography em trinta contas, ilustrando conexões de rede irrestritas entre serviços como Confluent, MongoDB e instâncias de banco de dados (RDS) com regras de entrada abertas para a internet (\`0.0.0.0/0\`) ([00:37:29](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.fzx3ugdzux8z)). Renato Zannon e Aurelio Saraiva comentam os riscos de segurança associados, como contas com vulnerabilidades que permitem acesso cruzado ([00:38:50](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.x0ifgq8r4nvf)). Rafael Leonardo inclui a geração do documento de problemas na lista de pendências sob sua responsabilidade antes do encerramento da reunião ([00:37:29](https://docs.google.com/document/d/1kesg_nJTd-ENAiThX-Zm6rhXiz2_V3t6I034iz-ZU1Y/edit?ouid=108913238464406425154#heading=h.fzx3ugdzux8z)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fQEk287ya-ST20brVZJRDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 30, 2026

## **Conta AWS de dados - Transcrição**

### **00:00:29**

  

**Aurelio Saraiva:** E aí, Rafa?

**Rafael Leonardo:** Opa, olha aí, Leônidas.

**Aurelio Saraiva:** E aí? E esses áudios aí?

**Rafael Leonardo:** Pô, isso é puro suco do vibe coder, cara.

**Aurelio Saraiva:** Cara, lei você escrever código.

**Rafael Leonardo:** Eu eu não lembro mais também não. Eh, p\*\*\*\*, eu tinha que resolver um problema de lint agora a pouco que era faltou adicionar uma linha no final de um de um arquivo. p\*\*\*\*, ao invés de clonar o rap e fazer, eu pedi pro Cloud fazer, cara. Aí eu me senti um lixo. Eu falei: "p\*\*\*\*, eu tô muito preguiçoso, cara".

**Aurelio Saraiva:** Não, cara. tem que, ó, tem que baixar o projeto, abrir IDE, abrir a linha, digitar lá o comando para rodar o link novamente.

**Rafael Leonardo:** Pois é.

**Aurelio Saraiva:** Ah, você vai ter que abrir o PR, escrever, escrever, abrir PR, definir label, marcar ele como OK. Não, cara. Tem muita etapa aí. É muito clique.

**Rafael Leonardo:** E aí eu falei: "Ah, faz aí, vai, velho. Eu tenho que fazer outra coisa. Corri de lintade, p\*\*\*\*.

  
  

### **00:01:39**

  

**Rafael Leonardo:** Falando em prioridade, a gente tem uma solicitação de instalação do cursor na org da Acredita. Você viu?

**Aurelio Saraiva:** Ah, sim. Eu tem umas coisas que se que eu não tô entendendo.

**Rafael Leonardo:** Eh, cara, eu tô sorrindo e acenando aqui. Eu não vi nada ainda. Não vi mensagem no Slack,

**Aurelio Saraiva:** É, ó.

**Rafael Leonardo:** então eu não vi nada.

**Aurelio Saraiva:** É, então eu eu vi as mensagens de manhã aí, negócio meio fora da da casinha.

**Rafael Leonardo:** Tá. Então, bom, que bom que vocês estão discutindo isso em outro lugar que eu não tô acompanhando, cara.

**Aurelio Saraiva:** Não é só não é discutir, né? Só ganhamos visibilidade de pessoas que nem você, surpresa assim, tipo, olha o que tá rolando aqui.

**Rafael Leonardo:** Falou: "Olha, por enquanto é zero perigo porque a gente, enfim, não aceitou no GitHub, mas quando a gente aceitar isso vai ficar chato, cara".

**Aurelio Saraiva:** Nossa, sim, cara, complicado. Mas beleza. O que que eu ia dizer? Ah, eu mandei o avisozinho lá do do Protec lá.

  
  

### **00:02:43**

  

**Aurelio Saraiva:** Lembrando a galera que amanhã o novo deploy para passa a funcionar.

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** Eu já mandando lá o os backend, né? Tem o do backend de Cotlin, o de o de Dnete. Foi o que o que a gente fez ali padronizado, né? Aí só sobrou de gol, né? Gol, Ruby e Python que ficou por fora aqui por enquanto ainda, né?

**Rafael Leonardo:** É, mas daí acho que tem a vantagem de que daí no mês que vem, quando a gente desativar o Credit Deploy direto, esses repositórios ainda não vão estar usando Dev Experience, mas vão estar sendo obrigados a fazer creditas deploy de forma padronizada. pelo menos.

**Aurelio Saraiva:** Sim, sim. Não, já já já dá uma forçada no no na parização ali.

**Rafael Leonardo:** Exatamente. Eh, pô, enquanto o Zanon não entra, eh, quer adiantar o assunto sobre sobre catalogue sobre eh backstage e agentes de A?

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** Cara, eu eu entendo as suas preocupações, assim, eu só não sei como a gente conseguiria resolver ela mesmo em outra ferramenta que não developer hub, sabe?

  
  

### **00:03:57**

  

**Rafael Leonardo:** Tipo, catalogar agentes que não estão sendo declarados de forma nenhuma dentro do repositório, salvo eh pela ótica, pela interpretação do do Harn que sabe lê-los.

**Aurelio Saraiva:** Tá. Eh, eu tava cogitando, tá, nessa nessa estrutura, criar algum tipo de ou um kid novo só para os agentes, tá? ou usar o próprio kit de resource lá de de recurso, né, como um tipo de de agente, né, porque isso permite com que dentro de um único rappresentam vários agentes, né, vinculado àquele rapo em si, né? Eh, e aí meio que casar isso, tá? Com a frente que eu tava discutindo com o Rodrigo ali, né? Eh, que tá cuidando do Light LM, né? onde a gente estabeleceu algumas tags ali obrigatórias para usar o light ll, ou seja, tipo, agora tem que mandar o nome do repositório, né? Tem que mandar o nome de repositório, qual que é a tribe, qual que é o tipo de audiência, se é cliente ou é backofice e coisas internas, né? E também mandar o nome do o nome do agente, né? Por quê?

  
  

### **00:05:14**

  

**Aurelio Saraiva:** Porque a gente tem vários eh vários processos, né? Que eles têm vários agentes que na verdade agente nada mais é do que um monte de prompt, né? Então, eu tenho um agente de triagem, eh, que a gente tá chamando, né? Aí eu tenho um agente que faz uma investigação, uma agente que abre um ticket, a gente que resolve o problema. No final do dia eu tenho várias agentes dentro do mesmo projeto e a gente não tem visibilidade nem de custo, né, de cada, ou seja, quanto que o agente de triagem tá custando versus o agente de execução, sabe? Ou seja, hoje eu tenho uma virtual key lá, né, do Light LM. Eu sei que aquela aplicação custa tanto, mas eu não consigo distinguir, né, da onde que tá vindo o custo, né? E se a gente for pro modelo que que a gente tá olhando ali de monorpo, né, que ter um mono de catelor, né? Eh, teoricamente a gente tá colocando todas toda a empresa dentro de um único bucket ali. E aí, como é que eu distingo o custo, o que que é catalor de collection, o que que é catelor de cartões, né?

  
  

### **00:06:13**

  

**Aurelio Saraiva:** E qual que é o custo de cada um, tá? Então, por isso que a gente tá meio que forçando lá no Light LM já para ter essa estrutura, né? E a ideia é meio que casar o nome do o nome do agente em si com o nome de um recurso no backstage, sabe?

**Rafael Leonardo:** Tá. Então, se

**Aurelio Saraiva:** De forma que de forma que a gente pudesse inclusive criar uma página dentro do backstage com um catálogo do dos agentes que a gente tem, tá claro, isso é o que passa pelo Light LM, né? Mas a gente poderia ainda criar outros catálogos, né? Coisas que estão por fora, né? Dessa dessa estrutura, né? nada mais é do que uma estrutura de uma estrutura de adicional, né?

**Rafael Leonardo:** toalh

**Aurelio Saraiva:** Não sei. Essa era a minha que eu tinha de de que eu tinha pensado nessa nessa estrutura, tá? Mas eu eu confesso que assim, eu não explorei muito isso aí, tá? Só tive várias conversas aí e eu fui tendo isso na minha cabeça, né?

  
  

### **00:07:11**

  

**Aurelio Saraiva:** E aí, como você abriu o PR ontem ali, aí eu resolvi trazer essas materializar essas ideias em algum lugar que não seja só na minha cabeça,

**Rafael Leonardo:** faz não faz sentido.

**Aurelio Saraiva:** que seja nesse gemí

**Rafael Leonardo:** você não usaria component, então você manteria componento, essencialmente o repositório, eh, e aí usaria resources para representar os agentes,

**Aurelio Saraiva:** ou ou o ressource para representar os agentes, né? Ou a gente cria um key de novo chamado agente, assim como eu tenho o catálogo overview.

**Rafael Leonardo:** tá? Belê,

**Aurelio Saraiva:** Tá,

**Rafael Leonardo:** eu vou voltar esse cara para,

**Aurelio Saraiva:** mas a gente pode discutir mais isso aí, mas eu acho que essa é a ideia, tá?

**Rafael Leonardo:** tá? Eu vou voltar esse cara para draft, vou usar a transcrição dessa agenda aqui e vou pensar mais um pouco.

**Renato Zannon:** Fala,

**Rafael Leonardo:** E aí,

**Renato Zannon:** gente.

**Rafael Leonardo:** Dan?

**Aurelio Saraiva:** E aí,

**Renato Zannon:** Peguei a reunião.

**Aurelio Saraiva:** não acabou,

**Renato Zannon:** Acabou já.

**Aurelio Saraiva:** já resolvem tudo.

**Rafael Leonardo:** É,

**Aurelio Saraiva:** Pode ir,

**Rafael Leonardo:** acabou o tópico que eu tinha paraa próxima reunião.

  
  

### **00:08:04**

  

**Rafael Leonardo:** Oh.

**Renato Zannon:** Bom, bom.

**Aurelio Saraiva:** então não precisamos mais.

**Renato Zannon:** Já mata, já mata deck log, pô.

**Aurelio Saraiva:** Gente, deixa eu aproveitar rapidinho a tempo de vocês aí. Puxei esse papo aí pra gente falar da AWS de dados, tá? Eu tive algumas conversas aí do Impresson passado, né? Os alunos, eu até tive uma conversa com os alunos também por cima, né? No de corredor sobre isso. Eh, o ponto que eh cara eh dados tá meio que uma bagunça, né? a gente tem uma parte no da Banco Fácil, aí tem parte que tá na fintec, tem parte que existe uma conta de scata que eu eh eu só fiquei sabendo dela faz acho que menos de um mês, sabe? E aí meio que eu tenho coisas espalhadas em vári em vários contextos aí, tá? E aí, ao mesmo tempo, eu escoto do próprio time de dados reclamando que eles têm que lidar com um monte de problema de multiríg multiaccount e mais um monte de coisas que eles não conseguem gerenciar, porque ele, primeiro que eles não têm skill para isso, né?

  
  

### **00:09:05**

  

**Aurelio Saraiva:** Eh, tem um monte de problema que eles fazem de configuração na mão, né? E aí, eh, eh, e aí com a nova frente de remodulação do data bricks, né? Eu acho que é um bom momento pra gente voltar a falar desse tópico, né, e ver onde que a gente organiza essa questão da conta de data, né? Eh, e como é que é a estrutura, porque assim, eles estão criando data bricks lá na brick fácil, sabe? E aí é p\*\*\*, será que a gente quer manter a banco fácil? Será que não deveria ter uma estrutura, tá? Eu poderia até ter uma conta de date talvez separada, né, de de account, né? mas que fosse governado corretamente, né, de uma estrutura nova, né, e não mais um puxadinho lá na banco fácil, né, para depois ter que fazer um monte de gambeta de de comunicação entre account e região diferente, né? Queria ouvir de vocês aí para você só a bomba.

**Renato Zannon:** Enquanto o Rafa respira fundo, eh, deixa, deixa eu dar minha percepção. Eh, a gente já teve a tentativa de migrar eh um ambiente de dados, que foi justamente esse modelo aí da FCD Data, né?

  
  

### **00:10:30**

  

**Renato Zannon:** Apesar de estar no FCD, a intenção não era ter só dados da SCD, era de fato ser um ambiente novo, eh, governado, bonitinho, estruturado do zero para data. E o que aconteceu na prática é que ele é extremamente subutilizado. Eh, por mais que tenha um núcleo lá rodando, que a galera tenha mais autonomia, etc., eh, a gravidade da Big Fácil é muito forte pra galera.

**Aurelio Saraiva:** Deu uma travada para mim,

**Renato Zannon:** Eh, talvez com a saída do Opa, voltei,

**Aurelio Saraiva:** não é?

**Renato Zannon:** voltei.

**Aurelio Saraiva:** Sim.

**Renato Zannon:** Ou é o Mas então, eh, talvez com a saída do Radhift isso diminua um pouco. Eh, não sei qual é, nessa visão aí do data bricks com quanto que isso muda pro nosso data também. Confesso que eu não tô muito próximo disso, mas assim, dando um histórico, eh, essa é a treta, assim, a gente tentar sair da bem que fácil eh disponibilizando outros ambientes e o time de data tem muita, talvez por falta de skill em parte, porque quando você migra de ambiente necessariamente você vai ter que ter um cross account.

  
  

### **00:11:39**

  

**Renato Zannon:** Eh, mas tem tinha bastante resistência ao time a a usar esse ambiente novo. Eh, e fallback sempre pro ambiente legado quando qualquer tipo de prazo, eh, aperta e a galera não entende como é que o CRAC funciona. É, então, a gente já conversou algumas vezes de simplesmente renomear bem que fácil. E é isso, sabe? Porque hoje em dia não tem mais workload produtivo lá, é só data.

**Aurelio Saraiva:** Rafa tá pensando, tá chat? Tá mudo. Tá, Rafaico

**Renato Zannon:** Tá, tá regando um mantra ali.

**Rafael Leonardo:** tava terminando de tomar umas notas como faziam os incas e os maias. Eh,

**Aurelio Saraiva:** esse, né?

**Rafael Leonardo:** oi.

**Aurelio Saraiva:** Arcaico.

**Rafael Leonardo:** Pois é. Ah, cara, eu chamo de vintage. Daqui a pouco isso vai ser hipster. Escuta o que eu tô falando. Eh, mas eu, eu, cara, assim, eu concordo com que com tudo que vocês trouxeram, tá? Eh, tentando colocar o sapatinho de um engenheiro de data platformor. Eu odei o diaria trabalhar na Acreditas, cara.

  
  

### **00:12:50**

  

**Rafael Leonardo:** Eh, p\*\*\*\*, são diversas contas diferentes, eh, mais responsabilidade do que eventualmente o time deveria ter que lhe dar, eh, e pouca e pouco carinho recebido dos times de Infosc e plataforma. eh, essencialmente, eh, e, e acho que esse pouco carinho se reflete nas três principais dores que o modelo de cross account tentou resolver e acabou criando, eh, que são, p\*\*\*\*, essencialmente e complexidade na comunicação entre cross account e aí o time acaba, por falta de skill, confundindo bastante dependência de rede com dependência de AM, eh, e às vezes acreditando que é inviável fazer alguma coisa só porque o paper da WS não menciona eh quando, p\*\*\*\*, isso é completamente extensível, tá dentro da de uma mesma conta, seria muito mais fácil para galar. Eh, tem um outro ponto que historicamente, cara, a gente não conseguiu entender como endereçar ainda, que é a autonomia do time. Eh, a gente tentou dar mais autonomia pro time em data, scdata. Eh, e aí, cara, em staging vocês é rei assim, em produção vocês têm mais permissão do que um dev comum tem dentro da fintec.

  
  

### **00:14:10**

  

**Rafael Leonardo:** Cara, isso não foi o suficiente assim para eventualmente dar match com administrator access que a galera tem na bem fácil. Eh, pô, mano, f\*\*\*-se, eu sou rena bem fácil, não tenho por querer ter menos permissões do que isso em uma nova conta e você me falar que eu tô acendendo a vantagem. Eh, e mesmo com a adoção do Da Bricks, isso não vai acabar, cara, porque eh o que a gente faz via o que a gente os contextos que usam Spectrum hoje vão continuar usando algo equivalente dentro do bricks. Então, p\*\*\*\*, essencialmente a gente vai depender de um volume de dados muito grande que tá dentro da benfácil, que sempre foi uma das justificativas pela qual a Yeah. você nunca conseguiu sair da conta bem fácil. Eh, em momentos anteriores, quando a gente levantava essa bola, o problema era custo. Eh, p\*\*\*\*, brother, uma movimentação de dados desse tamanho vai ser financeiramente inviável. Esquece isso aí. E aí depois quando surgiu a WSS3 BCH operations com pricing diferente e a gente falou: "Mano, o custo não é mais um problema, bora fazer".

  
  

### **00:15:22**

  

**Rafael Leonardo:** eh, da justificativa foi p\*\*\*\*, mas a gente não sabe quem escreve aqui, então não dá para fazer porque vai quebrar o pipeline analítica. Eh, e a gente não vai conseguir mapear porque é um problema muito grande, então a gente vai continuar aqui. Eh, p\*\*\*\*, dito isso, eu não consigo ver uma alternativa muito diferente de, principalmente agora que Multirion tá passando a usar Oregon como eh a gente tá passando a usar Oregon como região secundária, região de backup. Eh, eu não vejo uma alternativa mais forte do que descontinuar a conta SCD dados e ter um núcleo na conta bem fácil. Eh, acho o meu grande asteririspo em relação a isso é a gente precisa tratar Bácil como uma conta produtiva. Eh, o que significa matar toda e qualquer conexão com existe que existe com contas não produtivas. a gente tem conexão de rede. Eh, e aí um segundo ponto, então isso faz com que a gente precise de uma segunda conta eh dentro da Fintec para ambiented staging, que não é isso sempre, isso é uma problemática para cont stage na CD, eh, para muitos contextos dentro de dados e data science, simplesmente não é aplicável.

  
  

### **00:16:41**

  

**Rafael Leonardo:** Eh, cara, eu preciso de dado produtivo para poder testar uma nova versão do modelo, tipo, não posso, beleza, em staging eu valido que o deploy dele funciona, mas eu não consigo treinar.

**Aurelio Saraiva:** อ

**Rafael Leonardo:** eh, se eu não tiver rodando com dados produtivos. E é, e tipo, e essa era uma das dificuldades em patrimonização da Bank Fast. E aí, acho que o outro ponto que eu, enfim, discordo parcialmente do Zanon, eh, a gente não tem mais um workload na bank fácil, vírgula, mas a gente tem um setup de rede, p\*\*\*\*, completamente eh eh não padronizado e recursos que ficaram para trás de workloads produtivos que rodaram lá, que, enfim, essencialmente a gente não parou para olhar para eles. Então, tem banco aberto para internet, tem não aberto paraa internet, compartilhado com outras compras, tem load balancer aberto paraa internet assim, target registrado, eh, putz, tem um garbage de collector ainda para ser executado lá, mas eh eu eu concordo que o cenário atual é insustentável, assim, são três contas, são, na verdade, são cinco contas, né? Porque o time de dados tem workload na Bank Fácil, na Creditas Staging, na Creditas Prod, na SCD Stage,

  
  

### **00:17:58**

  

**Aurelio Saraiva:** Yeah.

**Rafael Leonardo:** na SCD data Stage e na CD data project e em SCD staging e scd project que eu descobri que tem um airflow lá ou um flow não tem um eu eu não sei se é um airflow ou se é um metabase ou se é os dois mas eh cara eles são onipresentes assim essencialmente tem uns sete eh tem umas sete contas diferentes pro time de dados ter que lidar e p\*\*\*\* isso é mais do que o time de foundation se brincar Tak.

**Aurelio Saraiva:** É, você piorou só a situação aí. Eu tinha algumas contas, mas você trouxe muito mais, tá? Mas assim, eh, eu acho que talvez seja uma boa oportunidade da gente rever esses modelos aí com o Data Bricks, tá? Por quê? Porque o modelo Data Bricks ele vai, a gente tá falando que a gente vai refazer o ambiente analítico do zero, tá? Claro, não do zero, sabe? Eu não vou refazer o KFCA, sabe? Eu não vou refazer talvez algumas coisas ali de ingestão no Lake, tá? Eh, do zero, tá?

  
  

### **00:19:00**

  

**Aurelio Saraiva:** Mas eu tô falando que assim, eh, todos os relatórios que a gente tem de acreditas, todos os acessos, assim, tudo isso vai convergir pro data pro data bricks para refazer do zero, tá? Eh, isso significa que ah, pela análise que a gente chegou ali, Júnior Thiago, o pessoal ali, ao final do da migração do Data Bricks, a gente deveria tá apto a desligar o redesh, todo o metabase, eh, e todo o acesso, inclusive todo o acesso o do headshift. O headshift a gente poderia desligar ao final do do bricks. Ou seja, né? Então, só só para vocês terem uma ideia, assim, talvez seja o o momento diferente, né? Então, talvez o momento agora seja da gente se aproximar mais do pessoal de data e tentar estabelecer alguma alguns guard rei umas padronização diferente, tá? E o pessoal tá bem aberto com isso aí, tá? na minha nas conversas que eu tive com eles assim do tipo, cara, eles estão cansados também dessa questão. É um monte de acesso, um monte de de problema de cross region, eh despadronização que a gente não consegue nem ajudar eles, né?

  
  

### **00:20:09**

  

**Aurelio Saraiva:** Eh, eles estão abertos a a usar, por exemplo, terraforme para poder modificar as coisas da da de Prod, né? Ou sei lá, coisas de infraestrutura que precisa. Então assim, eu acho que é um momento pra gente se aproximar, só que eu acho que assim, se a gente não se aproximar agora, vai ser tarde demais, porque a hora que o B data brak tiver instalado e começando a operar no ambiente produtivo, além do ambiente de teste, né, a gente não consegue fazer mais nada, né? Então, por isso que eu puxei esse papo aqui. Se for o caso, a gente acelera, conversa com o Thiago e tenta eh reorganizar enquanto a gente tá fechando o contrato ainda essas coisas.

**Renato Zannon:** Pô, não faz todo sentido, Aurélio. Eh, a gente não passa, acho que o o cenário atual é um cenário meio de desistência. Eh, e aí a gente acho que dá para retomar um pouco essa parada, eh, aproveitando essa oportunidade mesmo, tipo, o meu, o meu problema é que eu não sinto e vamos lá colocar em outras palavras.

  
  

### **00:21:17**

  

**Renato Zannon:** No passado a gente teve dificuldade de ter um um commitment do time de de Engineering sobre um caminho de melhoria, sabe? Questão do tipo, p\*\*\*, fizemos esse desenho aqui, eh, vai dar um pouquinho mais de trabalho curto prazo, mas vamos seguir esses padrões aqui e vamos nos manter assim, beleza? E aí, porque a gente concorda que no resultado final isso vai ser melhor. Eh, cara, dependendo do time que você falava, o time aquele time seguia, o outro não. Eh, você falava com Principal, é mesma coisa que fala que nada. Eh, então, tipo, tem uma certa desorganização, sabe, nessa nessa direção. Eh, talvez agora o momento seja outro e aí a gente pode aproveitar, enfim, para para tentar de novo. Mas o ponto é, a gente tem que conseguir esse commitment que no passado foi difícil, saca? que era sempre o falle.

**Aurelio Saraiva:** Tá. Fale aí.

**Rafael Leonardo:** Eh, pô, acho que colocando um elefante branco na sala assim, eh, ou dando nome pro elefante que tá aqui, acho que, eh, a gente tá usando sete contas diferentes dentro do seis ou sete contas diferentes dentro do contexto de dados de parcialmente eh por conta da da do commitment inicial que não se sustentava, eh, porque a A gente teve um momentum em situações anteriores onde eh, cara, essencialmente a gente vai destruir o R Shift, a gente vai enxugar ele e agora, p\*\*\*\*, sei lá, o Patolino vai matar o CDC e o c\*\*\*\*\*\*, qual que é o nome do bagulho?

  
  

### **00:23:04**

  

**Rafael Leonardo:** O aquele serviço que a WS já renomeu umas três vezes de data viso, quicksite, que era quick suit,

**Aurelio Saraiva:** sa

**Rafael Leonardo:** já foi sei lá o quê. Eh, ele vai matar o o RID, o Metabase e tinha mais alguma coisa que ele ia substituir também.

**Aurelio Saraiva:** Eh

**Rafael Leonardo:** Eh, nesses dois ou três momentos, eh, foi quando nasceu o beleza. Então, a gente vai usar acreditas staging acreditas produtas coisas. E aí, ao invés de gerar de gerar eh eh uma onda de migração, a gente essencialmente acabou tendo esse efeito que o que o Zanon comentou de putz, não, mas isso daqui é muito urgente, eu vou fazer onde eu já sei. Eh, e aí muitas vezes a gente nem ficava sabendo. E aí? A p\*\*\*\* segunda onda de Não, beleza. Stagem. A gente entendeu que não funciona. Stage PR não funcionou porque a gente não tinha permissão de adminar conta e entendo que vocês não consigam dar porque p\*\*\*\* é multitent e tal. Então, vamos seguir com com eh com uma conta nova, vamos separar completamente o ambiente.

  
  

### **00:24:13**

  

**Aurelio Saraiva:** M.

**Rafael Leonardo:** E aí, p\*\*\*\*, não funcionou de novo, porque eh quando a gente ainda tinha algo urgente, digamos assim, para acontecer, eh a gente acabava dando fallback para conta bem fácil e em parte e acho que eh não culpando o time, sei lá, não culpando estrutura de dados no geral ou não tentando procurar culpados aqui, porque cara, a gente tinha comit, a gente tinha baim, por exemplo, de data Form, em um momento em que Data Products não tinha Baim nenhum, cara. Então, p\*\*\*\*, Data Products continuava usando a conta Bank Fácil e forçava o time de data platform a entregar mais coisa na conta bem fácil, ao invés de de sei lá, eh, trazer o time de Provs para outras contas. E p\*\*\*\*, vim a machine learning. E, mano, eu sei nem do que vocês estão falando, mas eu preciso rodar uma lambidazinha aqui. Eh, acho que essencialmente tratar dados como um bloco único, eh, foi o que a foi e buscar um bin único, eh, foi o que fez a gente ter tanta dificuldade no passado. p\*\*\*\*, por mais que, sei lá, o T esteja super comprado com, cara, bem que fal é um problema, isso tá atrasando o desenvolvimento do meu time, eh, isso não desce de forma o o impacto dessa decisão ou desse bain não não desceu nas vezes anteriores de forma completamente transparente para toda estrutura.

  
  

### **00:25:39**

  

**Rafael Leonardo:** Então, o que a gente tinha era data platform super empolgado e aí acabando se pegando no fogo cruzado entre p\*\*\*\*, Foundation tá falando que tem que fazer assim, mas Data Science ou Day Prod tá falando que a gente, sei lá, vai perder milhão se eu não colocar essa feature no ar essa semana, mas eu não consigo fazer isso sem usar bem fácil. Eh, e acho que, putz, minimamente a gente vai ter que estar disposto a quebrar alguns ovos se o caminho for saindo bem fácil. ou mesmo quebrar alguns ovos removendo eh autonomia do time. Mas, p\*\*\*\*, daí tendo IAM foundation muito mais próximo para poder enderecer esses problemas de autonomia com pulling, eh, se a decisão for padronizar, bem que fácil. Eh, mas acho que isso só tem o só tem essa observação importante em relação ao Baim que a gente tem. Eh, no passado não foi falta de Baim, principalmente o do Thiago, mas sim como esse Baimia no dia a dia do time, eh, por que na prática para fora de datar platform acabava impactando muito pouco.

**Aurelio Saraiva:** Tá.

  
  

### **00:26:47**

  

**Aurelio Saraiva:** Eh, sei lá como eu resolver isso aí. Eh, faço da ideia. Mas eh e eu assim eu eu você voltando no começo ali, né, que assim, ah não, isso o Patolino vai resolver isso, ó, o Kickside vai resolver isso. Eu falei isso para pra Dani, né, a Dani Luiz, né, a Dani Luis tava lá fazendo prentação do Data Bricks, né, eu falei: "Ô, Dani, esse negócio aí é, vocês estão falando já há 4 anos já que vão matar o o head shift e toda hora vocês vem com uma solução diferente, né? Agora o novo Redest vai matar o Redest antigo. Agora vem o tablô. Agora vem o Kicks, agora vem XPTO aqui da da vez. Assim, qual que é a garantia que eu tenho que o Data Breaks agora vai realmente matar e vocês não vão criar mais um projeto daqui a um ano dizendo que tem que migrar todo para outra ferramenta? Tá, eu falei para ela e aí eh, eu comentei com e assim o o ponto que levou talvez um pouco mais de tranquilidade nesse ponto é que DAT está no foco agora com o Sérgio e tá no foco com forcano, porque assim, se a gente não não criar uma estrutura de dados aqui eficiente, né, padronizada e organizada para consumir com eh com todo o processo de Cara, a gente não vai sair do lugar, né?

  
  

### **00:28:16**

  

**Aurelio Saraiva:** Inclusive tem uma frente agora que é nova de sobre inteligência e decisõ e hub de decisões aí assim real time sobre todos os dados que estão rolando. Cara, a gente só vai conseguir fazer esse negócio se se eu tiver uma estrutura de dados decente aqui funcionando, né? E não um monte de puxadinha em várias contas, né? Então eu acho que eh o foco agora que assim durante o ano o foco foi modernização, né? Eh, o foco agora em Q4 em diante, cara, vai ser muito relacionado a dados, né? E eu acho que faz sentido a gente pegar todos esses problemas aqui, né? Eh, endereçar ele também, não só com o Thiago, mas endereçar ele com o Ricardo também, porque o Ricardo talvez não tenha essa noção da complexidade que tá aqui, porque isso vai virar um bloque ali na frente na hora de escalar e quem vai tomar essa porrada vai ser ele também, né? assim, ah, ah, resolvemos o Brit Bric aqui. Ah, conseguimos resolver? Não, não conseguimos resolver. Por quê?

  
  

### **00:29:13**

  

**Aurelio Saraiva:** Porque estamos espalhado em várias contas ainda, né? Aí vem o Sérgio também na mesma ponta. Então, eu acho que talvez seja uma oportunidade paraa gente tentar dar mais um uma porrada aí em na pon em ponta de faca e ver se a gente não se corta dessa vez, né? Eh, sei lá. E assim, eu não eu não vejo o problema da gente manter talvez a conta banco fácil, tá, Rafa? e a gente estruturar e até mesmo ali, tá? E até ter uma uma única região diferente. Se a gente conseguisse reduzir todas essas contas para uma única conta, tá? Isso já resolveria 90% dos nossos problemas. O ponto que hoje que tem várias contas, a gente não tem visibilidade, tem metade das contas em cada metade das aplicações em cada conta. né? E e falta de governança total nesse processo, né?

**Rafael Leonardo:** Eh, putz, acho que a gente consegue convergir com algumas ações aqui. Eu tava até anotando, mas eh acho assim, primeiro passo, difícil discordar que a gente eh difícil não concordar que a gente precisa ter uma resposta relacionada à consolidação de contas.

  
  

### **00:30:28**

  

**Rafael Leonardo:** Eh, cara, tá tá insalubre trampar do jeito que que a galera tá trampando e p\*\*\*\*, super me compadeço da situação. Eh, acho que ter duas contas para dados, sendo uma produtiva e uma não produtiva, independente do fluxo de alguns times, como machine learning, por exemplo, que p\*\*\*\*, daí precisa de dado produtivo para treinamento, eh, deveria ser o North Star da estratégia de consolidação. É, acho que o grande ponto é, no passado a gente foi a gente foundation, pelo menos, a gente foi extremamente eh ingênuo em relação a considerar dados como um bloco homogêneo. E cara, não é eh assim, esse redesign tem que acontecer a 8, 12, 20, eh, n mãos. É exato. Eh, mas acho que as estruturas de dados e não só o time de data platform, como aconteceu especificamente um caso passado, eh, precisa, precisa participar. E aí eu, cara, eu tô contigo, acho que a Bem Fácil não é o problema. Acho que o nome Bem Fácil ainda é um problema. Eh, poderia ser renomeada facilmente para dados dos Prod. Ninguém ia perceber.

  
  

### **00:31:48**

  

**Rafael Leonardo:** Eh, mas bem fácil. Eh, enfim, talvez dispare gatilhos mentais que a gente não gostaria. Exatamente. Exatamente. Eh, pô, mas ainda vai ter recurso com tag account bem fácil não. Então, só vai ficar mais escondido.

**Aurelio Saraiva:** Tem o robô que faça,

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** gente. Eu roubou que faço lá até vai ficar até Нет.

**Rafael Leonardo:** exato, exato, exato. A gente já tem uns perdido. Já existe uma conta acredita as data na organização da fintec. Ela só, eu não sei porque que ela foi criada, mas o billing é quase zero. Eh, não fui eu que criei, tá? Então, enfim, a gente poderia renomear ela para dados stagem, por exemplo, ou simplesmente jogar fora, porque se a gente não sabe que tem lá, é mais fácil começar do zero. Eh, para quem ela foi exposta e tal, acho que o custo é muito pequeno. Mas e mas daí eu eu concordo contigo, Aurélio, e como próximos passos, essencialmente a gente deveria, p\*\*\*\*, trazer o Keller em conjunto com time de Foundation, entender com Tis e quais outros representantes, porque o Keller, por exemplo, talvez não tenha, pelo pelo que eu acompanhei, não tenha tanto contexto de data science.

  
  

### **00:32:58**

  

**Rafael Leonardo:** Yeah. Eh, agora eh,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** e aí acho que trazer esses interlocutores, eh, paraa mesa com caminho em mente que seria a reutilização da Bank Fácil, eh, já que a gente tá começando agora e o Lake não é mais um problema, uma migração de região, eh, por questões de padronização e para facilitar uma o mapa, o modelo mental de DR, porque, p\*\*\*\*, daí o DR é secundário em Oregon, mas para dados é primário e o secundário é tipo, então Então, acho que pensando em facilitação de de modelo mental, talvez entender a complexidade de começar com Deira Bricks na Virgínia, eh, e ter isso como North Star, somada a descontinuação das SCD data Saging e produção e a migração dos workloads de dados que estão em Fintech Stage, Fintech e Prod, me parece um, cara excelente objetivo. Esses eh acho que esse papo inicial a quatro irmãos para expectativa eh me parece um excelente próximo passo.

**Renato Zannon:** Bom, eu concordo. Eh, eu comentar bem isso mesmo, não vou chorar uma olhado, mas acho que a gente tem work diferentes em data e partes deles tem que estar na conta de CROD, para dar um exemplo.

  
  

### **00:34:19**

  

**Renato Zannon:** Eh, e acho que a gente tem que ter um combinado talvez mais claro de como a gente disponibiliza esses dados produtivos para esse ambiente que é fora de Prod, de um jeito que eh a gente não jogue essa bucha também pro time de data se virar para descobrir como fazer. Eh, e acho que o próximo passo e e assim, acho que a gente vai ter que se aproximar em termos de arquitetura ali, eh, no sentido de colocar os parâmetros de o que se fala com quem e como os dados são acessados, eh, colaboração do time, mas também, sei lá, tomar um pouco mais de ownership, talvez dessa pipeline, que no passado foi mais hands off, assim, foi do tipo, quanto de permissão que eu preciso te dar para você, para que você se vire sozinho ao invés de tipo ter uma um ownership do processo como um todo, sabe? Eu acho que tentar fazer isso de jeito distribuído, ainda mais sem principal lá, eh, focando, né, nessa parte maging de miraring, eu acho que não vai funcionar.

**Aurelio Saraiva:** É,

**Rafael Leonardo:** Total.

  
  

### **00:35:21**

  

**Aurelio Saraiva:** eu só só comprometar também aqui,

**Rafael Leonardo:** M.

**Aurelio Saraiva:** mas eu acho que também é um ponto só pra gente seguir aí é é ir num caminho mais opinativo também, tá? Eu acho que assim e não ir uma conversa e e tipo, o que que vocês acham, sabe? Não, eu acho que a gente tem que estabelecer alguns limites opinativos já, né? Eh, e defender e organizar eles, né? E beleza, e aí a gente entra na discussão de porque que isso não funciona. Eh, explica os pró de contra pra gente ver se a gente altera ou não, sabe? Eh, porque senão a gente também não sai de lugar, sabe? A gente depende de como a gente vem falando. várias vezes, né? Tipo, não é não é democracia, né? No final dos dias, né? Eu não quero democracia, não quero que todo mundo vote aqui. Qual que é a melhor opção, cara? Tá aqui a opção, né?

**Rafael Leonardo:** famoso. p\*\*\*\*, eu quero eh baim, mas mas é isso, é isso.

  
  

### **00:36:23**

  

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** Tá bom.

**Rafael Leonardo:** cara, perfeito. Eu posso eu posso puxar esses próximos passos e aí pelo menos nos papos iniciais eu incluo vocês. Acho que vale um canalzinho com ti e com Keller pra gente entender qual seria o grupo de trabalho para discutir isso de forma mais ampla, mas eh já considerando que a gente vai precisar de uma abordagem mais opinativa nesse início.

**Aurelio Saraiva:** Tá. Eh, eu acho que outra coisa de fazer também pegar a transcrição nessa reunião aqui, tá? Eu acho que rolou bastante relato de problemas aqui e gerar um documento completo, cara, que a gente pudesse listar, cara, todos os problemas de dados até então relacionado à infraestrutura, cara. Múltiplas contas, tudo mais assim, e a gente depois dá uma editada nele, né? Eh, complementado. E eu acho que vale compartilhar esse problema com o Ricardo, sabe? eh como forma textual para ele dar uma lida e ele vê também o o como tá a estrutura de dados, né? Porque hoje parece tá tudo muito simples para ele na cabeça dele,

  
  

### **00:37:29**

  

**Rafael Leonardo:** Ora

**Aurelio Saraiva:** sabe? Do tipo, ah, temos a conta de produção, tem uma conta de uma conta aqui, mas assim, na cabeça dele não existe um uma account da WS chamado B fácil, né? Esse gatilho, ele não pega na cabeça dele. Por quê? Porque não é não tá do dia a dia dele, né?

**Rafael Leonardo:** Perfeito. Eh, tô adicionando esse segundo item para poder puxar também.

**Renato Zannon:** aqui tem toda a ver com o papo de segmentação de rede, né, Rafa?

**Rafael Leonardo:** Pois é, cara. Eh, eu eu abro uns PR lá no Upstream, no projeto UPS que você tinha me mandado, mas para você tomar um susto. Olha isso aqui.

**Aurelio Saraiva:** Ja. foi ela veio e o Rafa dizendo que abriu um PR e gastou 2000 token para alterar uma vírgula.

**Rafael Leonardo:** Ah, é isso. Com opos, tá? Eh, porque eu sou desses, mas não tô batendo a cota, então tá tranquilo. Eh, eu tenho 120.000 arestas nesse, né, o For, eh, que escaneou todas as nossas 30 lavai fumaça contas, mas a gente pensa que a gente tem segmentação entre Creditas SCD e etc.

  
  

### **00:38:50**

  

**Rafael Leonardo:** Olha isso. A Confuent fala com todo mundo nas mesmas VPCs. Eh, cara, Mongo DB. fala, tem um que fala mais com a fintech, mas o de staging, por exemplo, e o de produção fala com as duas organizações. E aí, se a gente pegar a conta de Prod da CD, eh, cara, ela tá ligada com a Bank Fácil, ela tá ligada com a conta de Prod, ela tá ligada na Shared Services. É, p\*\*\*\*, tem aresta para caramba aqui. E a Shar Services é isso aí que a gente já conhece, cara.

**Renato Zannon:** Coisa bonita,

**Rafael Leonardo:** Cosso bonitos aqui,

**Renato Zannon:** assim,

**Rafael Leonardo:** né?

**Renato Zannon:** vários sentidos de bonito aí. Eh, mas assim, primeiro visualização ficou bem f\*\*\*, cara. Isso aí foi o Cloud que fez isso aí na do próprio na do próprio cartógrafe, né?

**Rafael Leonardo:** Não, não é,

**Renato Zannon:** Essa visualização.

**Rafael Leonardo:** é, eu conectei o, eu conectei o banco do cartógraphy, não, for no cloud.

**Renato Zannon:** Muito f\*\*\*, cara. Muito bom para visualizar.

**Aurelio Saraiva:** É, mas é muito bom que só tem a gente tem ali a minutos seguros, tá?

  
  

### **00:39:59**

  

**Aurelio Saraiva:** que é um uma conta com 1 milhão de problemas de segurança. Através dela eu consigo chegar em qualquer conta.

**Renato Zannon:** Mas, mas aqui você não tá levando em conta security group, essas coisas, certo? Pelo menos nessa visualização.

**Rafael Leonardo:** cara

**Aurelio Saraiva:** Ah, não. Sim, mas é se tá tudo conectado de alguma forma, eh, sempre tem um caminho para você chegar.

**Renato Zannon:** Não, não, tudo bem. Não tô, não, não tô dizendo que não é um problema,

**Aurelio Saraiva:** E coloca lá o coloca o acha lá com open lá,

**Renato Zannon:** tô perdido.

**Aurelio Saraiva:** que nem ele fez com a hug face. Rapidinho ele acha uma brecha.

**Rafael Leonardo:** Exatamente.

**Renato Zannon:** Não, não tô dizendo que não é um problema, é só porque a pareça por e simples pode deixar dar a entender que tem conectividade 100% sem nenhum tipo de de filtragem de range. Eu sei que pelo menos em alguns casos a gente tem,

**Rafael Leonardo:** Cara, em RDS a gente não tem,

**Renato Zannon:** tá?

**Rafael Leonardo:** tipo, tem muito RDS com inbound 00 e ah, mas tá em subirante privada. É suave, é suave, mas você tem uma minutos seguros.

**Renato Zannon:** Uhum. Não, just, cara, tem muita coisa para resolver. Muita coisa para resolver. Mas, cara, muito bom, muito bom mesmo. Eh, depois eu mostro o que eu tava fazendo lá com os logs do do Acho que você vai curtir também. Eu preciso ir para outra.

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** aí também. Falou,

**Rafael Leonardo:** Valeu,

**Aurelio Saraiva:** gente.

**Rafael Leonardo:** gente.

**Renato Zannon:** Valeu.

  
  

### **A transcrição foi encerrada após 00:41:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr