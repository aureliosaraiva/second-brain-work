# **ð Observações**  

 jul. 1, 2026

## **Ambiente de testes**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Ambiente de testes](https://calendar.google.com/calendar/event?eid=M3ExN2twNmhqMGdrZGZna3ZkN2dsa2U2bjQgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?usp=drive_web&tab=t.99jq8y5np7op) 

  
  

### **Resumo**

Reunião focada na fragmentação da documentação, instabilidade do ambiente de staging e centralização dos fluxos de deployment.  
  
**Fragmentação e problemas técnicos**  
A equipe discutiu a fragmentação da documentação entre ferramentas e a instabilidade persistente nos ambientes de testes. Identificou-se que a falta de autenticação em ambientes de preview força o uso do ambiente compartilhado de staging.  
  
**Padronização de workflows técnicos**  
Decidiu-se pela centralização obrigatória dos workflows de deployment e adoção de práticas mais rigorosas para o ambiente de preview. A padronização via Registro de Decisões de Arquitetura visa mitigar erros e aumentar a eficiência.  
  
**Maturidade e governança técnica**  
Foi enfatizada a necessidade de maior governança sobre o uso de inteligência artificial no desenvolvimento de código. Priorizou-se o treinamento estruturado para elevar a maturidade técnica dos times.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Criar ADR Documentação: Elaborar um documento de arquitetura sobre o armazenamento de documentações técnicas. Definir diretrizes para evitar a fragmentação entre Confluence e GitHub.
  - \[Aurelio Saraiva\] Abrir MCP Hub: Disponibilizar informações no Developer Hub através da criação de um MCP. Integrar dados técnicos para facilitar o acesso aos conteúdos.
  - \[Aurelio Saraiva\] Padronizar Workflow Deployment: Escrever um documento de arquitetura para padronizar o processo de deployment. Incluir definições de fluxo obrigatórias para aplicações em ambiente de staging.
  - \[Ana Lucia\] Estruturar Ambiente Teste: Organizar um plano para melhoria do ambiente de staging. Mobilizar um time para a execução de uma prova de conceito voltada à estabilidade dos processos de teste.
  - \[Renato Zannon\] Implementar Autenticacao: Implementar autenticacao e autorizacao no Ingress para habilitar o uso seguro do ambiente de preview.
  - \[Aurelio Saraiva\] Formalizar Workflow: Criar e formalizar uma DR estabelecendo a obrigatoriedade do uso do workflow centralizado pelas aplicacoes.
  - \[Ana Lucia\] Revisar Acoes: Revisar a lista de acoes, definir responsaveis e estabelecer prazos factiveis para as tarefas discutidas.

  
  

### **Detalhes**

  - **Check-in e Saúde Pessoal**: Rafael Leonardo e Renato Zannon compartilharam uma breve atualização sobre suas rotinas de exercício e bem-estar pessoal antes de iniciarem a pauta técnica da reunião ([00:01:50](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.dga8ln7c54zr)).
  - **Calendário e Agenda de Trabalho**: Os participantes conversaram brevemente sobre escalas de trabalho e diferenças nos calendários regionais ao discutir a organização do tempo para a semana ([00:04:49](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.wx1a8w32fefn)).
  - **Fragmentação da Documentação Técnica**: Rafael Leonardo levantou uma preocupação sobre a fragmentação das documentações técnicas entre Confluence, GitHub e Backstage, argumentando que isso gera desperdício de tokens e dificulta a busca de informações. Aurelio Saraiva e Renato Zannon discutiram a dificuldade de encontrar uma solução única devido às limitações de busca dessas ferramentas ([00:05:56](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.xwu5vahiu8vc)).
  - **Obsolescência e Acesso a Documentos**: Aurelio Saraiva e Renato Zannon destacaram o problema de documentações desatualizadas que permanecem em espaços arquivados ou wikis com restrições de acesso desnecessárias após a dissolução de esquadrões ou tribos ([00:08:04](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.ubh081tcoxaq)).
  - **Desafios do Ambiente de Teste (Teps)**: Ana Lucia apresentou preocupações sobre o ambiente de testes (Teps), observando que, apesar da adoção de inteligência artificial pelos times, não houve melhoria no lead time, possivelmente devido a gargalos e instabilidades recorrentes ([00:09:09](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.za71hjxkk0sv)).
  - **Sobrescrita de Código em Staging**: Ana Lucia exemplificou problemas frequentes nos times de Cartão de Crédito e Contratos, onde múltiplos times acabam sobrescrevendo o código um do outro em staging, interrompendo o fluxo de testes e revisões ([00:10:35](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.qx62vthipduo)).
  - **Processos de Deployment e Branching**: Renato Zannon e Rafael Leonardo discutiram a causa raiz das sobrescritas, observando que o fluxo de deployment direto a partir de pull requests, em vez da branch principal, contribui para esses conflitos ([00:13:20](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.wpakmamsppne)).
  - **Dificuldade de Validação em Staging**: Aurelio Saraiva questionou a eficácia do processo de validação em staging, argumentando que muitos times tentam testar múltiplos repositórios simultaneamente, o que torna o ambiente inerentemente instável devido a processos de desenvolvimento inadequados ([00:14:42](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.kvl1uunsta1u)) ([00:17:20](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.gwyplfi5woe)).
  - **Definição de Instabilidade**: Rafael Leonardo e Aurelio Saraiva clarificaram que a instabilidade mencionada não refere-se à infraestrutura, mas sim ao comportamento do código da aplicação, que muitas vezes quebra jornadas de teste por não representar fielmente a produção ou conter funcionalidades incompletas ([00:19:29](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.62ryeldzfgm1)).
  - **Impacto da IA no Desenvolvimento**: Ana Lucia pontuou que o uso crescente de código e correções geradas por IA, sem a devida governança, aumentou a ocorrência de erros e a instabilidade no ambiente de testes, exigindo processos de controle mais rigorosos ([00:20:34](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.qo5f5iyrgntw)).
  - **Desafios de Infraestrutura e URLs Canônicas**: Rafael Leonardo explicou as limitações atuais com URLs canônicas em staging, onde as aplicações saem e retornam ao cluster, o que impede a criação de ambientes de preview isolados e perpetua a dependência de um único ambiente de staging ([00:23:05](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.n0ponnjen9ml)).
  - **Solução Proposta via API Gateway**: Rafael Leonardo sugeriu o uso do Gate API para realizar o redirecionamento de tráfego dentro de uma mesma URL, permitindo testes isolados sem a necessidade de reconfiguração constante das aplicações ([00:24:52](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.jho8t8jt08qu)).
  - **Necessidade de Autenticação em Preview**: Aurelio Saraiva e Renato Zannon concordaram que a falta de autenticação em ambientes de preview é o principal bloqueador, forçando os times a testarem em staging e causando as sobrescritas de ambiente ([00:27:34](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.mas73nk9t811)) ([00:31:09](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.ipc10uzhm457)).
  - **Padronização de Workflows de Deployment**: Renato Zannon e Aurelio Saraiva enfatizaram a importância de estabelecer um workflow de deployment obrigatório e centralizado, abandonando configurações díspares em GitHub Actions que geram inconsistências ([00:32:29](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.bb5qquez4sum)).
  - **Projeto Dev Experience e Centralização**: Aurelio Saraiva detalhou que o projeto Dev Experience está centralizando os workflows para aplicações em Kotlin, visando padronizar linting, testes e deploy, o que facilitará a aplicação de melhorias globais ([00:36:51](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.cvbis7u6hsg5)) ([00:40:09](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.mz7rqhv9bwgj)).
  - **Diagnóstico de Restarts Desnecessários**: Rafael Leonardo e Renato Zannon debateram a prática de reiniciar pods para corrigir problemas, concluindo que isso é um sintoma de processos inadequados e falta de diagnóstico, devendo ser desestimulado em favor de correções de causa raiz ([00:42:38](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.8kqdm0rvnhtv)).
  - **Latência em Deployments**: Aurelio Saraiva e Ana Lucia abordaram o problema de deployments lentos, muitas vezes causados por workflows despadronizados que executam validações redundantes antes do deploy, atrasando a disponibilidade das aplicações ([00:47:01](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.y69ov2mxqrby)) ([00:49:27](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.ksy7j2n1uts6)).
  - **Maturidade dos Times e Treinamento**: Ana Lucia expressou preocupação com a senioridade dos times, defendendo a implementação de treinamentos estruturados e processos mais opinativos e diretos, em vez de oferecer excesso de liberdade para times que ainda necessitam de orientação ([00:50:37](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.czandzek8oe4)) ([00:53:36](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.zc0004fo1gaj)).
  - **Próximos Passos Prioritários**: Aurelio Saraiva, Rafael Leonardo e Renato Zannon concordaram com dois próximos passos imediatos: priorizar a implementação de autenticação no ambiente de preview e formalizar o padrão de workflow via ADR ([00:55:01](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.yn5mid2xj6p)).
  - **Execução das Melhorias**: O grupo discutiu que, em paralelo à criação da ADR, as mudanças serão aplicadas através do workflow centralizado, com Renato Zannon se comprometendo a investigar as necessidades de infraestrutura para viabilizar o plugin de autenticação ([00:57:34](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.gxq1d39wjaor)) ([01:00:33](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.5s6aquissoy4)).
  - **Validação do Resumo de Ações**: Ana Lucia aborda a necessidade de realizar uma revisão criteriosa no resumo de tarefas que está sendo produzido por Omenai, enfatizando que é essencial mapear corretamente os responsáveis e estabelecer previsões de datas factíveis. Elas solicitam apoio para validar essa lista de tarefas e os prazos, com o objetivo de que tudo esteja estruturado até o final da próxima semana. Ana Lucia se compromete a colocar suas equipes como referência de teste e menciona que conversará com Puzaca na sexta-feira, focando especialmente na equipe de cartão de crédito, que apresenta um nível elevado de uso das plataformas ([01:01:30](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.79rjho56ad3r)).
  - **Agendamento da Próxima Reunião**: Após a conclusão da pauta principal, Fabricia Doria, Renato Zannon e Rafael Leonardo discutem o horário para o próximo encontro ([01:02:57](https://docs.google.com/document/d/1tBiPFj-Bm75SJFgszBmwkj6rEoHgVcten8yXpE2LSvg/edit?ouid=108913238464406425154#heading=h.6621zmmxdr5j)). Fabricia Doria solicita iniciar às 12:15 para ter tempo disponível para almoçar, o que gera uma interação descontraída com Rafael Leonardo e Renato Zannon sobre a logística da pausa para a refeição . O grupo entra em consenso para retomar as atividades às 12:20 .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=H2Jck4C0jtM5jstcrcowDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 1, 2026

## **Ambiente de testes - Transcrição**

### **00:01:50**

  

**Rafael Leonardo:** E aí?

**Renato Zannon:** E aí,

**Rafael Leonardo:** Tô aqui fazendo, comendo. Por algum motivo eu inverto a salada com, enfim, o restante na refeição e aí agora eu tô comendo salada,

**Renato Zannon:** Hum.

**Rafael Leonardo:** depois já tô almoçado e por isso que eu tô de câmera fechada.

**Renato Zannon:** Bom,

**Rafael Leonardo:** Yeah.

**Renato Zannon:** quem sou eu para julgar? Угуm.

**Rafael Leonardo:** Foi esse final de semana eu calculei mal a distância do longo e quando você veio aqui para casa, você viu as ladeiras que tem no caminho, né? p\*\*\*\*, eu tive que pegar para poder fechar a distância, cara.

**Renato Zannon:** Hum.

**Rafael Leonardo:** 200 m de

**Renato Zannon:** Uh,

**Rafael Leonardo:** altimetria.

**Renato Zannon:** já fez quasecite. STC engano 230, só que em 21, né?

**Rafael Leonardo:** Pois é, eu fiz 200 em,

**Renato Zannon:** Espaçado.

**Rafael Leonardo:** sei lá, 1 km praticamente, porque o restante quase não tinha variação

**Renato Zannon:** Coisa boa. É, já fez um teste de rampa junto aí. É coisa faz bem. oração. Quer dizer, não na hora, né? Mas depois faz bem.

**Rafael Leonardo:** É bom, na hora ele discordaria dessa afirmação, mas mas entendo o ponto.

  
  

### **00:03:25**

  

**Rafael Leonardo:** Yeah.

**Renato Zannon:** E eu tô eu tô mole, hein, cara. Eu tô achando que eu vou sofrer um pouco na SP City, porque eu tenho corrido só em parque. Faz tempo que eu não pego uma subidinha. É, tô já estive melhor de subir.

**Rafael Leonardo:** Cara, eu tô nessa daí também.

**Renato Zannon:** Repete.

**Rafael Leonardo:** Eh, eu vou sofrer, mas enfim, eh, faz parte. Duas semanas sem treinar, me prejudicou para caramba,

**Renato Zannon:** É, eu também fiquei duas semanas também sem treinar. Aí isso deu, dei uma sentida, voltando consistente mesmo essa semana. Agora não parei totalmente, mas fiquei

**Aurelio Saraiva:** Inconsistente.

**Renato Zannon:** inconsistente.

**Aurelio Saraiva:** Nossa, deu creche no banco de dados.

**Renato Zannon:** A gente tava falando de de treino, cara. treino tá nem consistente.

**Aurelio Saraiva:** Ah, é mais de boa

**Renato Zannon:** É mais de boa. É mais de boa.

**Aurelio Saraiva:** então.

**Renato Zannon:** Não tem corrompimento de dados, não. Não tem que Não tem que olhar o backup. Tá suave.

**Aurelio Saraiva:** Ai, ai. E aí, gente, tudo bom com vocês?

  
  

### **00:04:49**

  

**Renato Zannon:** Tudo certo aí contigo, senhor? Escala 3x5.

**Aurelio Saraiva:** Escala 3 por5, né? Aí tem que eh tirar dia. Eu tirei dois dias semana passada, dois dias dessa semana e trabalhei sexta. Olha que legal.

**Renato Zannon:** Coisa boa. 3x4, na verdade, nessa semana não tem dias. Enfim,

**Rafael Leonardo:** Eu tava aqui pensando, eu falei:

**Renato Zannon:** eh,

**Rafael Leonardo:** "c\*\*\*\*\*\*, tipo,

**Aurelio Saraiva:** É que a Espanha tem dia de semana diferente,

**Rafael Leonardo:** OK,

**Aurelio Saraiva:** né? Tem oito dias na semana.

**Renato Zannon:** não duvido de nada.

**Rafael Leonardo:** vocês não seguem o calendário gregoriano, né?

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** Inclusive aí é 15.072 72 do ano.

**Renato Zannon:** Isso

**Aurelio Saraiva:** vamos esquecer de ver minhas ADRs aí, gente. Liberem no espacinho lá.

**Renato Zannon:** senhor tá tá

**Rafael Leonardo:** p\*\*\*\*, eu tô eu tô eu tô subindo uma polêmica, inclusive. Eu sei que vão me xingar para c\*\*\*\*\*\*. Eh,

**Aurelio Saraiva:** Ah, eu tô muito, eu tô,

  
  

### **00:05:56**

  

**Rafael Leonardo:** mas é,

**Aurelio Saraiva:** sou bom nesse negócio semigado.

**Ana Lucia:** M.

**Rafael Leonardo:** eu já eu baixei o baixei a skin de Aurélio nessa daí. E aí eu tô abrindo uma ADR, a gente não que eu falo sobre o tema, mas sobre documentações técnicas e onde a gente deveria salvá-las. eh, muito úteis no contexto agêntico. Eh, mas tem times com documentações super consistentes no Confluis, tem times com documentações super consistentes no GitHub e putz, é difícil fazer com que um, bom, não é difícil, né, mas você gasta token à toa e eh deixa de aproveitar facilidades de um ou de outro ecossistema em função de fragmentação.

**Renato Zannon:** É, e você perde eh se você coloca no confluence, você não acha no backstage. Mas aí se você coloca eh no backstage também você não tem a uma busca melhorzinha assim, porque a busca do backstage é bem ruim, né? A do confluência é ruim também, mas a do backstage consegue ser

**Aurelio Saraiva:** Ah, a gente coloca no cloud queria.

**Renato Zannon:** pior.

**Aurelio Saraiva:** Eu tô para, eu tô para abrir um MCP lá no Developer Hub lá para começar a disponibilizar as informações.

**Renato Zannon:** Será que tem algum plugin oficial pro MCP do

**Aurelio Saraiva:** Tem,

  
  

### **00:07:19**

  

**Renato Zannon:** Tem?

**Aurelio Saraiva:** tem sim, mas não é tão plug play assim não, tipo, ó, pluguei ali o negócio

**Renato Zannon:** Ah, mas nada no backstage é, né?

**Aurelio Saraiva:** e

**Renato Zannon:** Nada no backstage é. É, toma, toma esse JavaScript, ó. Beleza.

**Aurelio Saraiva:** a te vira

**Renato Zannon:** Copia desse beast aqui. Se ah,

**Aurelio Saraiva:** aí,

**Renato Zannon:** sua versão é diferente. p\*\*\* que pena. Eh,

**Rafael Leonardo:** Cara,

**Aurelio Saraiva:** ó. Mais um,

**Rafael Leonardo:** mas a gente tá mega date.

**Aurelio Saraiva:** ó, mais um para você colocar.

**Rafael Leonardo:** A gente tá quase na latest.

**Renato Zannon:** e

**Aurelio Saraiva:** Tá, tá, tá, tá na última já. Bom,

**Rafael Leonardo:** Tá quase.

**Aurelio Saraiva:** ô, mais um para você colocar na sua DR aí, tá? Não sei qual que vai ser até ponto, mas é o confluence, né? Tem outro problema ainda, né? A pessoa vai lá, cria a documentação, né? Com squad de XPTO, né? Aí daqui a 6 meses esse squad já não existe mais.

  
  

### **00:08:04**

  

**Aurelio Saraiva:** Aí depois de um ano a Tribe já não existe mais. E aquela documentação ficou lá, né, numa nomenclatura tão antiga que ninguém nem sabe que existe mais aquela documentação tão bem feita que foi criada. Aí quando eu preciso acessar no repositório,

**Renato Zannon:** Isso quando não tá num space que ninguém tem acesso, né?

**Aurelio Saraiva:** o esp que foi arquivado.

**Renato Zannon:** Que tem isso ou é que é que o confluence tem esse negócio que é uma wik com restrição de acesso. Não faz sentido.

**Rafael Leonardo:** Cara,

**Renato Zannon:** Enfim.

**Rafael Leonardo:** sentido até faz, sei lá, você tem um contexto super sigiloso e tal e isso aquiles, mas mas não deveria estar acessível eh para amplamente na acreditas, deveria ser mais difícil de ter restrição de assess

**Aurelio Saraiva:** E aí,

**Ana Lucia:** Olá,

**Aurelio Saraiva:** tudo bom? A gente tá aqui batendo papo.

**Ana Lucia:** tudo bom, gente? Eu não quis, né,

**Aurelio Saraiva:** О.

**Ana Lucia:** aí interromper a programação, mas eu chamo aí vocês para falar de teps, que é ambiente de teste. Eu não aguento mais os times reclamando para mim. Basicamente isso. Minha orelha já tá desse tamanho assim, ó.

  
  

### **00:09:09**

  

**Ana Lucia:** Eh, e até pensando aqui nos nos últimos números que a gente tem levantado, né, o pessoal falando: "Ah, o os times estão adotando o IA, mas não necessariamente tá caindo time." Eu acho que pode ter vários motivos pro lead time não tá caindo. ou de review. Certeza que agora a galera tem mais coisa para revisar e fica um backlogzinho ali parado que a gente vai ter que evoluir, etc. gargalos acho que num geral vão acabar aumentando e piorando um pouco a situação e ficando cada vez mais evidente. Aí tem isso na frente de a na frente da na frente de plataformização, acho que tem essa questão da galera ficar se batendo muito. Então tem componentes que ainda não tão tão estáveis, então tem muitos times mexendo nesses componentes agora porque tem novas features, dependências e afins. E essa galera tá se esbarrando em produção. em produção, não, em ambiente de teste, cartão de crédito. Olha, eu vou falar para vocês, eu fiz para mais de 10 reviews assim com o time, porque tinha muita coisa específica, tá sem PM, tava ajudando a galera lá e tudo mais. Não teve uma agenda de review que a gente não parou porque naquele momento tinha um sistema sendo deploado por outra área, eh, alguém que sobrescreveu por request que eles tinham acabado de fazer.

  
  

### **00:10:35**

  

**Ana Lucia:** e etc e tal. E aí, conversando com os meus times, os outros times estão passando pela mesma coisa, só que eles não estavam me trazendo. Eh, então ali, como eu tava muito perto do dia a dia do time, eu via, né? E aí a gente chegou a falar um tempo atrás, né, Rafa, eu lembro de um in person que a gente tava falando, eh, que até você tinha citado do preview e etc. a gente já circulou um pouco essa conversa, eu acho que em algumas algumas vezes, mas o que eu queria apoio aqui era de fato pra gente estruturar um plano, pegar um time para fazer uma po, sabe? Eu eu ajudo a organizar, a movimentar, mobilizar pessoas. Mas é isso, assim, hoje eu tô bastante preocupada com essa questão e com a questão agora dos inersources, que a gente, né, tem quase todos os times vão trabalhar com inersor no próximo quarter, eu vejo uma possibilidade real aqui disso ficar um pouquinho mais

**Renato Zannon:** Uma

**Ana Lucia:** grave. Amen.

**Renato Zannon:** dúvida só no que você comentou. Eh, esses casos que você pegou da sobrescrita, eh, em staging, eh, esses eram casos em que um time queria, eu eu tenho uma uma aplicação A que tá integrando com a aplicação B e eu quero testar algo que está em PR ainda na na aplicação B.

  
  

### **00:12:01**

  

**Ana Lucia:** Não, vou dar um exemplo aqui. A gente ali em cartão de crédito tá mexendo bastante em contracts,

**Renato Zannon:** Угуm.

**Ana Lucia:** tá? E o time de contracts também está mexendo em contracts, em demandas diferentes. Eh, então a gente vai paraa review, o time de cartão subiu uma PR. fez os testes antes da review e tava a gente entra na review. Pera aí, parou de funcionar. O famoso parou de funcionar. Na minha máquina funcionava, né? Na minha máquina funcionou, agora não tá mais funcionando e tal, não sei o quê. A gente vai ver, p\*\*\*, faz 30 segundos que o time de contracts subiu uma alteração em cima do nosso PR. Basicamente isso.

**Renato Zannon:** Pô, antes da Orel comentar só, eu acho que um ponto aí, eu acho que isso é sintomas de um fluxo de desenvolvimento em que a a gente deploy paging a partir da pull request, o que não é assim, é um fluxo comum, mas não é um fluxo estritamente necessário, tipo esse não é o único jeito de trabalhar, certo? Eh, a gente tem aplicações, por exemplo, que só deployam pr staging a partir da master, eh, ou e preferem uso de, eh, preview brand quando ainda tá em nível de por request.

  
  

### **00:13:20**

  

**Renato Zannon:** Então aí essa remover meu código não aconteceria. O que poderia acontecer é sei lá o outro time sobre o Al quebrou. Aí tudo bem, mas não uma uma branch entrar na frente da outra.

**Rafael Leonardo:** Pô,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** acho que esse eu peguei um caso aleatório aqui no GitHub, tá? Mas Perf que ilustra exatamente o caso de uso que o Zundo descreveu, em que necessariamente um comit vai gerar, bom, esso daqui não porque é o, mas eh a gente tem casos e que é vi alguns aqui que é um pit numa PR vai fazer com que um time sobrescreva o que o outro tá fazendo. fazendo dentro do St.

**Aurelio Saraiva:** É, a gente tem colocado guaj raos aí, tá? Eh, de aprovação antes de prestage, tá? No nas perts para não se você abrir, cara, eu acho que long, só para você queer dar uma olhada depois, tá? Mas lá tem validação de tem que dar uma prova para fazer deploy, tá? Então não a cada post, né? Mas a o que eu iia comentar, né? É que eu tô na dúvida no L se a gente, eu tô tô na dúvida do processo ainda, tá?

  
  

### **00:14:42**

  

**Aurelio Saraiva:** Porque assim, se eu fui para review, né, eu tive que validar alguma coisa ali, eh, que tava em contract, né, tipo, o que o que que eu tô validando ali, né, porque assim, a, a alteração, o time deveria fazer alteração a nível de IPI, testar a nível de IPI e fazer o deploy, né? Se eu vou fazer o teste, por exemplo, numa um, por exemplo, num, sei lá,

**Ana Lucia:** Tá.

**Aurelio Saraiva:** processo de review, eu tô fazendo algo que já foi uma profissão, claro, mas eu tô testando no ambiente de stage, né? Mas aí eu tô repassando o ambiente stage. Então, eu tô na dúvida do do que que tá sendo testado aqui de fato, né? Qual que é a

**Ana Lucia:** Não foi para PR Prod. Não foi para Prod.

**Aurelio Saraiva:** estabilidade?

**Ana Lucia:** Até porque a gente tá falando de, eu vou dar esse exemplo, é uma, eh, é um conjunto de coisas muito sensíveis que o time tava alterando ali. A gente tá mudando a estrutura de CCBS que a gente trabalha na Creditas,

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** alteração de uma série de cálculos e várias coisas nesse sentido.

  
  

### **00:15:40**

  

**Ana Lucia:** E aí o combinado foi a gente fazer a as reviews, principalmente desses detalhes do conteúdo da CCB e etc antes de subir a mente produtiva, no sentido de ligar a funcionalidade, né? ligar a funcionalidade uma coisa, o código estar em produção é outra. Sei. Eh, mas a review tá acontecendo nesse momento ali,

**Aurelio Saraiva:** Угу.

**Ana Lucia:** mas eu acho que tem tem cenários, eu acho que tem esse da sobrescrita e tem o da instabilidade. Quando a gente foi fazer consignado, isso já não é de hoje. Então, consignado, consignado. Toda hora a gente tinha um grande problema, porque o Decision engine ou o componente de biometria ou componente de documentoscopinha stage falhava simplesmente porque o time de trust de de risk tava fazendo deploying stage, tá baixando a aplicação, subindo, aí sobe, tem um bug, a gente pega e isso na época atrasou muito a gente. E aí, e eu acho que esses projetos que a gente tá mais pegado de correr com mais coisa e que usa mais as plataformas, isso fica mais evidente. Cartão de crédito é a mesma coisa. A gente depende de persons, a gente depende de long, a gente depende de contracts, a gente depende de tantas aplicações na Creditas funcionando, parte de BSP, do Banking, etc., que raramente a gente passa um dia que a gente não tem um cenário onde a gente tá testando alguma coisa de cartão no ambiente de stage, que aí é questionável se deveria tá sendo assim ou não.

  
  

### **00:17:20**

  

**Ana Lucia:** Beleza? Mas é raro a gente ter um dia que todas as aplicações estão funcionando e que a gente não para porque alguma coisa parou de funcionar, entendeu?

**Aurelio Saraiva:** Uhum. Tá. Eh, é, eu não tô eh defendendo assim, mas eu acho que ainda tenho a gente, claro, a gente tem o ponto que a gente precisa resolver o stage, né, eh, em si, mas, eh, ainda me parece muito processo, né, processo do time, tá? Isso aconteceu bastante ali no time de modernização, tá trabalhando com Autoex, tá? O pessoal reclamou, reclamava direto o tempo inteiro, todo mundo sobre escrevendo, né? A gente colocou os guardios ali assim para não para cada p não sobrecrever stage, né? Eh, mas no geral isso também não resolveu, tá? Por quê? Porque o time tava fazendo teste da maneira errada. Eles estavam colocando eh adorei esses balãozinho.

**Ana Lucia:** Rafa tá se liberando.

**Aurelio Saraiva:** Eh,

**Ana Lucia:** Tob. Yeah.

**Aurelio Saraiva:** ele estava fazendo deploy de uma aplicação X e testando na aplicação Y, sabe?

  
  

### **00:18:22**

  

**Aurelio Saraiva:** Eh, então, eh, ou seja, o time queria subir, eh, três coisas em stage ao mesmo tempo, tá? em três repositórios diferentes e querer testar depois a jornada para ver se funciona, tá? Ou às vezes uma só, né? E aí que tá, isso é isso é estratégia de teste, isso não funciona, assim, isso não vai funcionar. E e eu acho que não vai ter solução eh nem se a gente resolver o nosso ambiente de stage. Se eu tiver que fazer deploy de duas, três branch diferente para funcionar, não vai funcionar. Por quê? Porque mesmo a solução em si, ela vai funcionar muito pontualmente para para uma aplicação. Elas têm que estar conectadas entre si, né? uma e uma única e um único gênio, né? Eh, claro, o Rafa tem umas soluções aí para resolver isso aí, né? Mas no geral eh me parece ainda muito mais processo, né? Do que do que problema. Claro, a gente tem um monte de estabilidade, né? Estabilidade e elas vão acontecer e a partir do momento que a gente colocar mais compan plataformas, cada vez mais a gente amarrar ali, mais a gente vai ter isso aí no dia a dia, com toda certeza.

  
  

### **00:19:29**

  

**Rafael Leonardo:** Eh, pô, acho que vale. É, essencialmente eu tenho um monolito distribuído, né, Zão. Mas, eh, acho que tem tem dois pontos que eu queria confirmar o entendimento na real com vocês. Quando a gente usa a definição de instabilidade no ambiente de staging, a gente não tá falando necessariamente que a plataforma instável, sei lá, o núcleo, por exemplo, mas sim que as nossas aplicações deploiadas em staging apresentam comportamento instável, porque elas se comportam diferente de produção. Às vezes elas quebram porque eu tenho uma funcionalidade que foi parcialmente implementada, eh, mas que quebra a jornada daquele daquela approquele ambiente, certo?

**Aurelio Saraiva:** Isso. Eh, é isso,

**Rafael Leonardo:** Beleza.

**Aurelio Saraiva:** tá? Eh, não é não é estabilidade infraestrutura, tá?

**Ana Lucia:** Não

**Aurelio Saraiva:** Infraestrutura, tá? OK, tá? A instabilidade é de código da aplicação,

**Ana Lucia:** é

**Aurelio Saraiva:** ou seja,

**Rafael Leonardo:** Ne.

**Aurelio Saraiva:** Tin criou um end point X e esse end point não existe no ambiente porque a brin e o o pod que tá rodando em stage não é o mesmo que tá rodando na master ou às vezes não é o mesmo que a que a

  
  

### **00:20:34**

  

**Ana Lucia:** não. Não, só isso.

**Aurelio Saraiva:** PR que o da brin que o time criou,

**Ana Lucia:** É, eu acho que assim, ó,

**Aurelio Saraiva:** tá?

**Ana Lucia:** não só isso, acho que os cenários são vários. Eu concordo com vocês. Eu acho que aqui não é só uma questão de solução, tem uma questão de processo.

**Rafael Leonardo:** Perfecto.

**Ana Lucia:** E eu particularmente acho que a gente tem que nivelar algumas coisas entre os times. Reduziu um pouco a licença poética da galera nessa questão. Eh, principalmente com os avanços que a gente tá tendo de a parte do caos, que a gente passou sexta e sábado em consignado, que os timis ficaram mais de 12 horas resolvendo as coisas. foi por comites gerados por IA e correções geradas por IA que fizeram mais caquinha, tá? Então a gente tá evoluindo muito com a IA,

**Rafael Leonardo:** อ

**Ana Lucia:** os nossos processos e a governança não tá evoluindo na mesma velocidade. A gente vai ter que apertar um pouco aqui na minha visão. Mas voltando pro seu ponto, Rafa, eh pode acontecer de um time tá testando uma coisa que depende de um PR, um end point que ainda não tá disponível por alguma falha. Tem cenário que o o time tá reiniciando a aplicação, seja porque precisa reiniciar, seja porque tá fazendo um deploy, só que tem aplicações que demoram absurdos 10 minutos para subir, sabe assim?

  
  

### **00:21:50**

  

**Ana Lucia:** E e a galera fica sentada esperando a aplicação terminar de subir. E tem cenários desses de sobrescita que um time acaba sobrescrevendo o código do outro. Com essa questão do enerce agora nesse Q3 vai virar o caos, tá? Isso aqui vai ser pior do que já tá. E tá bem difícil porque tá acontecendo com frequência essas sobreescritas. Então eu diria que tem esses três pontos.

**Rafael Leonardo:** B É, pô, que que interessante que o a gente precisa ser opinionated em relação a fluxo de desenvolvimento para acabar com caus não surgiu da gente. Fico feliz porque a gente se segura horrores para não falar que p\*\*\*\*, vamos parar de suportar isso aqui porque, enfim, dá dá maior trabalho. Aí falam que estende não funciona e tal. Eh, bom, positivo,

**Fabricia Doria:** Você tá em ambiente seguro,

**Rafael Leonardo:** mas algo que é é isso é isso,

**Fabricia Doria:** Rafa? Pode falar. Okay.

**Ana Lucia:** Você pode falar o que você quiser, Rafa. Fica à vontade,

**Rafael Leonardo:** é isso.

**Ana Lucia:** cara. Yeah.

**Rafael Leonardo:** Mas aí pegando um gancho do ponto de vista de fazendo um pré ou pósmem e seja em relação ao uso de prevenvoir no passado, seja por que o enforce em preven gere mais dores do que eventualmente sucesso.

  
  

### **00:23:05**

  

**Rafael Leonardo:** Eh, e aí queria até, enfim, ouvir inputs seus a respeitos ou não. Isso. Eh, a gente tem uma grande dependência nesse momento em times que usam a nossa plataforma de autenticação e autorização eh em relação ao URL, porque aplicações hoje não se comunicam via URL privada do Cubern. Elas se comunicam via URL do Cong, STG. STGÇAPI.creditas.io ou cong.stg.creditas.io. Então elas saem do cluster para poder voltar pro cluster. E aí a gente tem um uma dificuldade no nosso formato atual de URL canônica que é se eu gero uma URL para aquela brand para sobrou, por exemplo, e consequentemente não ter um deployment reescrevendo outro, etc, etc, etc. Isso esbarra no fato de que eu teria que coordenar isso com uma alteração no Congas daquela aplicação fossem eh direcionadas para uma outra brand. que na prática também tá quebrando o princípio de que aquilo deixa de ser uma URL canônica, tipo, eh, aquilo passa aquela URL, aquela URL temporária, aquele preview environment, ele passa a responder como o def environment da aplicação. Então, eh, acho que tem um problema de design de infraestrutura aqui antes da gente seguir com com padronização, se a gente for essencialmente eh, pô, sei lá, eh, a gente tem que seguir, eh, vamos adotar trank based development e o uso de prevenirment como uma resposta para essa problemática, que foi o que a gente tentou fazer no passado.

  
  

### **00:24:52**

  

**Rafael Leonardo:** Eh, e aí, nesse sentido, uma das paradas que eu tinha comentado no passado com a Lu até dando um update, eh, isso tá funcionando em lab, eh, uma das respostas para isso seria seria a gente começar a fazer o RL Canônica dentro, não RL Canônica, mas ter a capacidade de fazer shift de tráfego dentro de uma mesma URL para que isso não gerasse a necessidade de uma mudança no com e essencialmente pro Aurélio e pros anão que são mais ner dólar, etc. É via Gate API. Agora que a gente terminou a atualização do Cong, agora que a gente do Iners e agora que a gente terminou o a mudança no modelo de deployment do Ingress, a gente já consegue disponibilizar o CRD do Gate API, que funciona paralelamente ao esquema de ingressers. Então, dá para começar a testar isso eh nesse momento. Mas assim, essencialmente tem essa dificuldade de infraestrutura para ser e superada antes do ponto de vista de design que impacta na prática em como os times organizam fluxo de desenvolvimento.

**Renato Zannon:** Eu eu acho que essa resposta de infraestrutura é parcial, tá? Porque assim, eh tentando traduzir aqui em poucas palavras, o que tá dizendo é que essencialmente eu posso ter duas versões da aplicação deploiadas ao mesmo tempo e eu escolho qual delas tá no ar a partir da URL principal.

  
  

### **00:26:19**

  

**Renato Zannon:** Eu acho que isso resolve parcialmente o problema, porque o ponto da luz da sobrescrita não sobe com isso, ele só fica mais rápido, porque ao invés de você ter que fazer um novo deploy, você troca para um outro deployer. Eh, mas o ponto é, eu ainda vou ter uma ORL só e naquela URL eu tenho uma versão da aplicação que tá rodando e aí eu posso trocar entre elas de forma mais eh mais dinâmica, mais rápida, sem ter que fazer um novo deploy necessariamente. Eh, mas eu acho que isso ainda é fundamentalmente sobre processos de desenvolvimento, tá? Eh, pelo menos para esses casos, eh, de a minha aplicação depende de outra aplicação numa versão XPTOPO, que ainda não é a principal. O que eu acho que a gente consegue trabalhar de forma mais direta, é o caso em que eu quero testar uma alteração que ainda está em P request a partir do meu acesso. Então, sei lá, eu tô conectado na VPN e quero bater no endereço lá de preview. Isso de fato hoje é bem pouco funcional por conta dos problemas de autenticação, mas acho que isso é mais contornável, tá? Eu acho que eh a gente pode vamos retomar o ponto lá sobre o sobre o plugin no Ingress para porque acho que a gente consegue resolver isso principalmente alteração na aplicação.

  
  

### **00:27:34**

  

**Renato Zannon:** Eh, e aí eu consigo fazer com que eu teste algo que está rodando em em PR a partir do post. Agora, fazer a aplicação A, falar com a aplicação B, sendo que a aplicação B tá no preview environment, eh, eu ainda acho que é um problema não resolvido e não muito fácil de resolver.

**Aurelio Saraiva:** É, eu vou mais ou menos nessa linha também aí, tá? Eh, eu acho que essa solução aí com IPI Gate fazendo esse roteamento aí pra aplicação a aplicação que tá em preview, aplicação que tá em stage, né, ela é interessante, mas ela me parece complexa de implementar, tá? E não é tão rápido, inclusive do pessoal entender, sabe? Eh, depois de depois de tá rodando, sabe? Eh, eu entendo que a gente conseguiria fazer algumas coisas, mas no curto prazo, que conseguiriam eh de certa forma estabilizar o ambiente de stage, tá? Que é eh assim, a gente resolver o problema do preview, tá? Para que ele tenha o o plugin do de autenticação ali e e o time consiga fazer o teste. Ou seja, eu mudo o processo do time. Ó, gente, ó, tá aqui, você tem que testar agora o ambiente preview, te vira aí.

  
  

### **00:28:47**

  

**Aurelio Saraiva:** nada de ficar testando via leador e uma aplicação, uma IPI, sabe? Eh, e aí a gente estabiliza de certa forma o ambiente de stage, tá? O ambiente de stage a gente garante que o processo padrão eh fez deploy em produção, faz deploy em stage, exatamente com o mesmo code base, né? Eh, claro, aí a gente estabiliza esteja de certa forma estável com produção. Aí a gente tem algumas exceções, né, exceções que eu preciso coordenar às vezes, né? eh eh coordenar algum tipo de teste em ambiente stage, né, que eu tenha que sobrescrever realmente o ambiente, porque eu preciso fazer coordenada, porque é um negócio muito complexo. E aí sim, eu acho que nesse cenário aí a gente tem a sobrescrita do ambiente de stage, tá? eh quando necessária, mas aí eu acho que a gente deveria acordar cerretamente. Olha, gente, a gente vai testar aqui de forma integrada e a gente precisa de uma hora para fazer esse teste aqui. Eu acho que tudo se resume também ao processo, sabe? Eu acho que a gente pode testar algumas coisas aí, né, que não seja tão complexo da inclusive da gente priorizar e executar, né?

  
  

### **00:29:57**

  

**Aurelio Saraiva:** Eu adoraria ter esse modelo de flexibilidade aí, né, com com mais, né, mas me parece que a gente levaria alguns meses pra gente ter isso rodando, né, de certa forma,

**Ana Lucia:** Só desculpa passar na frente,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** Total.

**Ana Lucia:** Rafa. A gente tentou isso em cartões algumas vezes, tá? Eh, em termos de processo, alinhar com todos os times que a gente tem independência, mas esse é o ponto, tá? Tinha, tinha momento que a gente tava independência de long, de contracts, de persons, de banking. São tantas dependências que por mais que o time avise, tem um dev desavisado que não viu a mensagem, etc e tal. E naquele horário abençoado vai lá e começa a fazer um deploy, tá?

**Aurelio Saraiva:** Ah, deixa.

**Ana Lucia:** É só para trazer esse cenário que a gente tentou combinar com os times. Olha, a gente precisa do ambiente de tal horário a tal horário e ainda assim furou bastante.

**Aurelio Saraiva:** Hum. Tá, deixa eu só respondendo nesse ponto. Eh, isso isso acontece porque a gente não tem um processo hoje não tá parronizado, porque assim, eh, hoje eu não consigo entregar pros times uma forma deles testar person e long de forma isolada.

  
  

### **00:31:09**

  

**Aurelio Saraiva:** Hoje é o nosso ambiente obrigatoriamente eu preciso fazer deploying stage para que o dev consiga bater na IPI de personar se o campo funcionou obrigatoriamente. Então mesmo que eu combine esse modelo de vamos combinar o jogo aqui, não consegue. Por quê? Porque o padrão hoje é stage deveria tá eh stage é instável, sabe? Por isso que assim, a gente tem que resolver ao ponto do preview primeiro. Se a gente resolver o preview, a gente resolve essa essa primeira camada que todo mundo tá sendo forçado a mandar para stage para conseguir testar uma aplicação em si, sabe? Eu acho que essa é a primeira parte aí é uma vez que a gente libera o time de conseguir testar, aí a gente consegue colocar um enforcement que stage é um ambiente mais estável e não deveria ser sobrescrito a qualquer eh a qualquer perg, né? Entendeu? Mas eu concordo com você, tá? Mas é o problema é que a gente já tem um problema hoje aqui que impede as pessoas de resolver, de fazer isso.

**Renato Zannon:** Pô, não, eu eu concordo por, tá? Eu eu concordo com esse caminho. Eu acho que a solução final é falar staging é somente a partir da branch principal, porque aí a gente elimina essa questão de, ah, estou testando alguma coisa e sobre não existe sobre a escrita de staging.

  
  

### **00:32:29**

  

**Renato Zannon:** Staging é beleza, eu fiz um merge, aí o meu merge pode ter quebrado alguma coisa, aí é outra conversa, mas né, eu segui um processo, etc. Não sobrescrevi nada. Eh, eu acho que a solução aqui é sim corrigir a questão do preview e ter um workflow oficial obrigatório para deploy. Eu acho que a gente ter esse modelo de cada um escreve seu próprio workflow para deploy no GitHub actions não dá certo. Eh, a gente gera muita divergência, gera muita dor de cabeça. Eh, e acho que a gente não tem motivo para isso. Eh, sinceramente, não deveria precisar de tanta variação assim. Eh, a gente pode ter, sei lá, uma ou outra exceção, mas a gente deveria ter um um workflow obrigatório principal. Não tô falando de teste da aplicação, tá? Quer rodar com outra ferramenta,

**Aurelio Saraiva:** É,

**Renato Zannon:** whatever, mas para deploy deveria ser.

**Aurelio Saraiva:** é isso aí. Eu tava para escrever uma DR pra gente parizar já.

**Renato Zannon:** É, mas a gente tem que ter esse,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** Yeah.

**Aurelio Saraiva:** é e paralizar e via por request analizer,

**Renato Zannon:** tem que ter workflowing,

  
  

### **00:33:40**

  

**Aurelio Saraiva:** tá? Eu ia fazer o enforço TV por request na live,

**Renato Zannon:** cara. A gente pode fazer um enforcement na WS,

**Aurelio Saraiva:** inclusive.

**Renato Zannon:** falar que você só se autentica se você tiver usando esse esse workflow aqui. Eh, e aí você não consegue nem se logar para fazer alteração, eh, para fazer o deploy. Mas o ponto é esse workflow, a gente até fez algumas tentativas, isso em no passado, né, o basic deploy lá, não sei o quê, muito tempo atrás. E eu acho que é questão de revisar isso, ter um workflow redondo e falar: "Gente, esquece, nem é para tercliditas escrito no seu no seu GitHubs. É precisa chamar essa parada aqui e pronto. Eu acho que a gente ganha bastante. Como é que você vê isso?

**Rafael Leonardo:** p\*\*\*\*, velho. Eh, só só alegria. Eh, mas acho que brincadeiras à parte, só reagindo, eu não ia falar, enfim, e sobre o lance do gate API, coexistência do ingr e e se você são um mecanismo para fazer shift de um envirment pro outro, não necessariamente. Eh, porque eu posso usar header, por exemplo, para fazer roteamento entre serves diferentes. Então, na prática, eu posso ter eh eu posso ter uma ORL canônica, um preview environment e um e um stable environment dividindo a mesma RL, mas você só chega no preview environment se você mandar um header específico, por exemplo.

  
  

### **00:35:18**

  

**Rafael Leonardo:** Eh, não que a gente não que essa seja a a resposta pro problema, enfim, eventualmente algo nesse sentido, mas só dizendo que até não necessariamente a gente precisa tomar uma decisão mais difícil em relação ao gateway, o con gate API, para que isso fosse viável. Eh, tipo, dá para usar header, por exemplo, é algo que tá muito mais na mão do time que mantém aquela aquela época. Mas definitivamente, cara, padronizar um workflow de deployment, principalmente para aplicações cotlin, que é 90% do universo que a gente tá falando aqui, eh, e enforçar e sobrealizer vai ser muito mais simples e a gente tá bem mais maduro para fazer isso agora do que a gente tava quando a gente tentou com basic deploy, deploy wall e etc. eh, e deploy para full branch, acho que vem de um workflow centralizado e é isso a gente força. Eh, uso de pervirment me parece ideal também, eh, ainda continuar dependendo de um workflu centralizado. Isso isso eu acho que fica até e a gente até tem mais margem pra liberdade poética, mas enfim. Eh, estável, eu concordo.

**Aurelio Saraiva:** Tá? O sobre esse workflow padronizado, a gente tá centralizando hoje no projeto dev experience, tá? No repositório, a gente tá criando o workflow do Git Hubronizado já com todo o processo, tá?

  
  

### **00:36:51**

  

**Aurelio Saraiva:** Preview, stage, prod, validação de teste, workflow do tem que rodar assim, tá? Tá tudo lá estruturado, sabe? E a gente tá sendo muito mais eh eh opinativo, né? E eh inclusive na forma como roda os testes, em que momento roda o teste, em que momento roda o link, em que momento roda o lint docker, né? Então por quê? Porque no final as aplicações cotas são padronizadas, elas deveriam seguir o mesmo padrão, salvo algumas exceções muito pontuais, né? Eh, deveriam estar fora, mas assim, no geral, cara, é o mesmo workflow, é assim, é a mesma biblioteca de teste. Eu não quero cinco bibliotecas de teste rodando, né? Eu quero uma, né? Eh, se tiver uma exceção, a gente tem uma exceção por causa de algum cenário muito específico, né? Mas aí a gente lida com ela, né?

**Renato Zannon:** Boa. Eu eu eu concordo com a existência desse desse workflow. Eu acho que tem que existir mesmo. Eh, eu só ia comentar que eu acho que são níveis de estabilidade e enforcement diferentes do tipo, eu se por qualquer, sei lá, eu tô numa aplicação que usa web flux, aí por conta disso eu tenho que usar um o framework de teste diferente do padrão.

  
  

### **00:38:03**

  

**Renato Zannon:** Aí eu já não posso usar o framework, o workflow default para para teste, mas meu processo de deploy ainda deveria ser o mesmo. Então eu acho que aqui a gente tem mais estabilidade ainda, cara. Não, beleza. Tem ter processo de de desenvolvimento padrão e ter processo de deploy padrão que se aplica para 99.9% dos

**Aurelio Saraiva:** Ah, tá. Mas a gente tá parametrizando,

**Renato Zannon:** casos.

**Aurelio Saraiva:** a gente tá fazendo parametrização ali na no processo, né? Então, a pessoa especifica ali no no workflow, né? Se ela tá usando eh como é que é o nome? Esqueci agora. Acabou de falar, esqueci o de um branco agora. Web flux. Sim, se você tiver usando web flux,

**Renato Zannon:** Webflux.

**Aurelio Saraiva:** né, a gente bifurca o o workflow e vai para workflow diferente, né?

**Renato Zannon:** Não, tudo bem.

**Aurelio Saraiva:** Tá paramizado.

**Renato Zannon:** Tem alguém que tá rodando é uma elixir.

**Aurelio Saraiva:** Dá pra gente parizar.

**Renato Zannon:** É processo de teste lint de deploy. É isso que onde eu tô querendo chegar.

  
  

### **00:38:59**

  

**Renato Zannon:** Ja.

**Aurelio Saraiva:** Sim.

**Rafael Leonardo:** é a sua linha de clit dentro do workfow eh compartilhado, Aurélio, poderia ser um eh poderia ser uma e um um workflow externo sendo chamado dentro desse workflow, um composite de workflow essencialmente,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** porque eh a gente pode ter variações de workflows que estão sendo mantidos no Dev Experience, mas a gente não vai ter variações desse workflow de como a gente dá rint no deployment para que p\*\*\*\* eu não suporte uma reescrita de qual que é o channel, por exemplo. Isso não deveria estar acontecendo. Essencialmente isso é o que tá causando esses problemas de eh uma aplicação sobrescrevendo a outra. Eh, e daí eu concordo com o Zanão. Eu acho que seria muito bom conseguir fazer com que as duas coisas andassem em paralelo,

**Aurelio Saraiva:** Você

**Rafael Leonardo:** mas uma coisa não depende da outra. Tipo, a adoção do workflow de deployment pro núcleo não depende da adoção do workflow compartilhado do dev experience. Apesar de workflow compartilhado do dev experience poderia facilitar a adoção de um workflow de decimamente

**Aurelio Saraiva:** não. Sim, sim. Mas é que eu acho que aí a gente tem duas iniciativas que elas vão se se duplicar, sabe?

  
  

### **00:40:09**

  

**Aurelio Saraiva:** Porque assim, hoje a gente já tá com uma iniciativa que é pegar todas as aplicações cotton e transform e e passar fazer com que ela use o mesmo git, tá? E do Dev Experience padrão ali. E aí dentro eu tenho tanto workflow de teste lint e eu tenho workflow de deploy, tá? Eh, usando o que a gente já tem hoje, tá? Ou seja, eu tô certo, de certa forma fazendo um enforcement ali. Eh, e isso vai permitir com que eu mude todos os projetos e padronize todos os projetos, tá? É muito mais fácil agora que eu tenho os projetos trabalhando usando o mesmo workflow, trazer agora a mudança do do deploy para dentro do devin, porque eu altero no local,

**Rafael Leonardo:** Boa,

**Aurelio Saraiva:** eu altero o local e replico em tudo já.

**Rafael Leonardo:** boa. Acho que a gente concorda em discordar que uma coisa facilita a outra.

**Aurelio Saraiva:** Isso a gente tá concordando, sabe?

**Rafael Leonardo:** Essencialmente eu não preciso da unificação de workflows, mas ela facilita eh o rollout de um workflow centralizado.

**Aurelio Saraiva:** Sim.

**Rafael Leonardo:** Eh, só um ponto importante,

**Aurelio Saraiva:** Sì.

**Rafael Leonardo:** tipo, a gente listou, a Lulau listou três problemas eh que essencialmente a gente tem nesse momento.

  
  

### **00:41:18**

  

**Rafael Leonardo:** O primeiro é a falha de deploy em sistema compartilhado, porque eu tô fazendo deploy de um preview environment na URL, de um stable environment stagion. Isso. E aí um deploy que entra com bug faz com que um teste que eu tô fazendo num outro componente daquele IPI quebre. Eh, tipo isso, beleza, essa estratégia ajudaria a resolver. o problema de sobrescrita de código entre times. Essa estratégia também permitiria que a gente eh resolvesse eh desde que combinada com plugin de autenticação vindo para dentro do ingrers e uma mudança no processo de desenvolvimento da galera, no sentido de não é só usar workflow compartilhado, mas é começar a usar o RL do Preview Envirment na aplicação eh a nas aplicações que são dependência que eu tenho que coordenar o o Hallout coletivamente. Quando eu tô testando uma feature que eu tô implementando, se é o stable envirment, beleza? Mas eh se eu tô falando de preven envirment, eu ainda dependo de testar autenticação e autorização. Então, nesse caso,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** só confirma o entendimento, não, não, a gente não depende só de ter um workflow centralizado, a gente depende de trazer autentication para dentro,

**Renato Zannon:** Sim, eu concordo. Eu concordo porque senão é assim,

  
  

### **00:42:38**

  

**Rafael Leonardo:** beleza?

**Renato Zannon:** a gente vai ter a aplicação rodando, só que rejeitando todas as requisições.

**Rafael Leonardo:** Exatamente,

**Renato Zannon:** Aí não adianta.

**Rafael Leonardo:** exatamente, exatamente. Eh, só que aí tem o terceiro ponto e e esse me parece eh mais um sintoma

**Renato Zannon:** Eh

**Rafael Leonardo:** de sempre foi assim e e tá tudo bem, é que é o deployment e restart de aplicações compartilhadas impactando times diferentes. o deployment, beleza, mas restart de aplicação me soa algo que assim essencialmente não deveria tá acontecendo erol e seja no channel estável, seja no channel preview, tipo eh termos ou sei lá, eh referências como tem um pod travado ou preciso restartar o deployment ou etc. São reflexos de de me parecem pelo menos. E aí, enfim, eu posso, tá sendo raso aqui, eh, mas me parece eh, um certo uma certa acomodação eh dos times que mantém aplicações com eh não entender o que tá originando, o processo ficar travado, eh, e um pode dando uma solução. Ah, deixa eu recriar a infraestrutura aqui de novo, porque começar a fresche vai resolver o problema. Eh, aqui acho que de novo a gente tem uma mudança de processo e não necessariamente de infraestrutura. Eu não deveria normalizar, restartar o pódio, eu deveria, eu deveria normalizar a identificar e corrigir o problema que aconteceu.

  
  

### **00:44:13**

  

**Rafael Leonardo:** Porque mesmo nesse cenário onde a gente tem autenticação no Ingress e a gente tem um workflow compartilhado garantindo que eh putz, a galera tá fazendo deployment da forma que permite um ambiente de staging estável, eh esse ambiente não deveria simplesmente travar e precisar de um peteleco para funcionar. Tipo, isso é a bizarrice da bizarrice da operação.

**Renato Zannon:** Sim, eu eu concordo com você, Rafo. Eh, é estranho. a gente tá tendo demanda por parte de pod. Eh, isso pode até ser inclusive um desconhecimento do time, como já teve várias vezes que a gente pegou, né, de tipo achar que um restart vai resolver um problema, sendo que o problema eh vai ser só recriado, certo? Eh, mas a realidade do desenvolvimento é que de vez em quando todo mundo já escreveu uma crom para restartar o Landines. Eh, então pode acontecer, tá? Eh, eu acho que do lado da plataforma que a gente pode tentar ajudar a garantir que mesmo nesses cenários a gente vai os potes que estão de pé continuam de pé, enfim, esse tipo de coisa. E talvez um lado mais de eu tô pensando aqui do ponto de vista de disruption budget, essas coisas assim. Eh, mas eh acho que tem uma questão de de educação e de processo de desenvolvimento pra gente fazer também para e pegar nesses casos específicos e entender que que o time tava em mente quando queria fazer esse restart.

  
  

### **00:45:47**

  

**Renato Zannon:** Так.

**Aurelio Saraiva:** É, eh, eu ia comentar que eu acho que no caso do restart a gente só observa, só observa o esse comportamento. Eu acho que a gente não faria nada nesse momento, tá? Por quê? Porque eu acho que o restart é o é uma consequência da instabilidade do nosso ambiente, sabe? E aí a pessoa vai lá e pede para restartar, porque não sabe que o time XPO fez um deploy. Pede para restartar porque eu fiz o deploy de uma brint que gerou gerou um um loop infinito às vezes, sei lá, numa aplicação em podí travou o negócio, sabe? Eh, então eu acho que é uma consequência da estabilidade, né? Então, eh, assim, uma vez que a gente tem um ambiente de stage estável, tá? Eu imagino que a gente deveria observar que a gente não deveria pedir, eh, não deveria receber restartes, né, de ambiente, claro, salvo algumas exceções, né, porque nenhum sistema é de ferro, né, mas deveria automaticamente reduzir esses ambientes, né? E no caso de preview, né, preview é depois de três dias, depois de um prazo, deveria est sendo removido, né?

  
  

### **00:47:01**

  

**Aurelio Saraiva:** Então, sei lá, não parece parece que a gente só observaria o problema do restart, tá?

**Ana Lucia:** Eh, e aí acho que referente ao deploy, eu eu acho que também tem uma outra causa raiz, é por que tem aplicações que demoram tanto o deploy dessas aplicações, porque tem hora que o time fala assim: "Ah, é, o time tal tá fazendo deploy, vai demorar x minutos pra gente conseguir". Eu falo: "Caramba,

**Aurelio Saraiva:** Ja.

**Ana Lucia:** estou voltando no tempo". Eh, um deploy gerar uma indisponibilidade, porque é isso que tá acontecendo. Tem deploy que tá gerando indisponibilidade.

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** O que me preocupa são com componentes mais novas, por exemplo, contracts. A galera falar que o deploy de contracts a gente tem que esperar não sei quantos minutos pra gente conseguir validar porque tá indisponível, tá com algum problema. Uma coisa é o deploy do core que eu entendo, né?

**Renato Zannon:** Ja.

**Ana Lucia:** tem toda a sua licença poética, mas aplicações novas com deploy gerando indisponibilidade no ambiente, demorando, a gente tendo que esperar. Eu não sei se os times,

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** de repente tão com uma defasagem técnica de achar que estão esperando esse deploy, alguma coisa assim, tá?

  
  

### **00:48:14**

  

**Ana Lucia:** Eh, ou se de fato assim temos problemas de de construção desses componentes estarem demorando tanto o deploy deles.

**Renato Zannon:** Deixa só fazer um comentário rápido. Eh, para no núcleo, para uma aplicação estar indisponível durante o deploy, o time tem que se esforçar. Porque não é sério, é é porque funciona essencialmente eh a gente sobe um ambiente novo e substitui o antigo. Então enquanto o deploy tá acontecendo, eh, a versão antiga ainda tá no ar. O que pode acontecer? A versão antiga tava cagada e aí não dá para usar.

**Ana Lucia:** Pode ser isso.

**Renato Zannon:** Pode ser.

**Ana Lucia:** Ne.

**Renato Zannon:** Mas eh, assim, a gente não derruba uma aplicação para subir uma versão nova dela, tá?

**Aurelio Saraiva:** É, eu eu acho que assim, a gente tem que olhar para mim olhar casa a casa, tá? Aplicação a aplicação. Realmente que algumas aplicações estão levando, tem aplicação que tá levando 10 minutos, tem aplicação que tá levando 20 minutos, tem aplicação que tá levando 30 minutos, tá? E isso também é um reflexo da despadronização, tá? Do workflow, tá? Porque nem tudo é deploy, tá?

  
  

### **00:49:27**

  

**Aurelio Saraiva:** Eh, muitas vezes acontece o seguinte, o time tem um workflow que ele roda roda o a validação do link do docker, aí só depois roda a validação do link do teste unitário, só depois roda a validação do link da aplicação, só depois faz o deploy. Ou seja, né, rodou vários pipelines inteiro até que começou a fazer o deploy, sabe? Então, eh, algumas aplicações estão mais otimizadas, mandam deploy direto e sem rodar o lint, outras passam por todo o workflow e aí demora também, tá? E aí tem eh tem outras estratégias que a gente tem que dar uma olhada aí, aplicação, aplicação, tá? Por que às vezes o deploy dessa aplicação pontualmente tá levando mais tempo que deveria, tá? Eh, aqui não tem muita resposta não de como resolver, tá? Mas eu acho que também a paralização do workflow faz com que a gente também consiga eh prever como é que essas aplicações sobem o work o o as etapas, né? Consegue padronizar um pouco, tá?

**Ana Lucia:** de tudo que a gente tá falando. O que que eu o que que tá na minha cabeça? para ver se para vocês também faz sentido.

  
  

### **00:50:37**

  

**Ana Lucia:** Tem uma questão de processo, tem uma questão de infraestrutura de parte técnica aqui. É, mas tem um ponto que eu acho que é o que mais me preocupa, que é senioridade dos times, porque a gente tá falando de colocar processo, a gente tá falando de resolver coisas que talvez se os times estivessem mais maduros, talvez não estivessem resolvendo dessa forma, mas poderiam estar resolvendo de outra forma também. Eh, e aí eu acho que não adianta a gente ficar, principalmente nesse momento, colocando a carga disso só nos principles e nos staffs, porque hoje a gente não tem um grupo de princips suficiente para cobrir todos os times, os escopos e afins. Eh, o a sugestão que eu tenho sobre isso é talvez nesse grupo a gente pensar de fato em algumas dessas coisas, como a gente tá debatendo, estruturar um documento, próximos passos, algumas datas aqui. E dentro desse trabalho a gente falar de treinamento paraos times, a gente realmente ter sessão de treinamento da galera para algumas coisas. Eh, duas, três sessões ali, por exemplo, duas sessões numa semana, porque sempre tem, ah, eu não posso porque no horário tal eu tenho um negócio super importante, sei lá, mas que seja uma vez no mês a gente ter em uma semana duas sessões de treinar a galera em coisas que eles precisam ser treinados.

  
  

### **00:52:11**

  

**Ana Lucia:** Eu ando muito preocupada com a senioridade dos times. Já já não é de hoje que eu venho cobrando bastante as lideranças da gente puxar a régua dos seniors, porque na prática o que tava acontecendo é os stffes trabalhando como seniors, não comofes e os plenos de juniors com sangue nos olhos subindo, empurrando, eh, mas sem ter toda a bagagem e conhecimento real de um sínior, muita boa vontade, etc. já pessoas galgando, mas sem a bagagem que um siior precisa. Então essa camada tava ficando achatada, o principal trabalhando como step, o stff trabalhando como senior, o pleno tentando chegar num senior, mas não chegava, então não tinha essa camada de senior no time, sabe? Eh, eu acho que a gente tem que dar uma agenda estruturada de treinamentos e formação pro time de algumas coisas e eh algumas coisas padronizar de fato, tipo essa conversa que a gente tá tá tendo aqui, ah, adota o dev experience, adota uma outra forma. Eu acho que quando a gente abre essas opções pros times, principalmente no nível de maturidade que eles têm hoje, confunde. Eu acho que a gente tem que falar: "Façam assim". Eh, porque eu eu faço essas analogias pro pros meus gestores ali, os liderados. Eh, time é que nem um ser humano.

  
  

### **00:53:36**

  

**Ana Lucia:** Existe a fase bebezinho, existe fase criança, adolescente, adulto. Cada pessoa, cada time tá numa fase. Eu acho que a gente não tem times na fase adulta. suficiente. Então não adianta você virar para um bebê e falar: "Se você tá com fome e vai lá na geladeira e esquenta a sua comida". Ele não sabe fazer isso. Ele tem que ser direcionado. Agora, o inverso também é verdade. Você não pega um um uma pessoa adulta e, enfim, uma mamadeira na boca dela quando ela tiver com fome. Então eu acho que a gente tá no momento entre que algumas coisas a gente precisa padronizar e a gente não pode abrir tanto leque pros times, senão gera mais confusão do que ajuda.

**Renato Zannon:** Pô, eu eu concordo Anol e acho que a gente tem um legado aqui de essencialmente tratar todo mundo como adulto, pegando essa analogia aí e em modelo de desenvolvimento, em modelo de plataforma, tá? o que funciona em determinadas escalas com determinadas formações, que talvez não seja mais a nosso. Então, aí a gente tem que ser mais opinativo, mais diretivo do que a gente era no passado.

**Aurelio Saraiva:** Eh, eu queria falar do tem 5 minutinhos pra gente falar dos próximos passos aqui, né?

  
  

### **00:55:01**

  

**Aurelio Saraiva:** Eh, acho que eu eu vejo dois dois próximos passos aqui, tá? Vamos ver se vocês concordam comigo, tá? Eu acho que a gente tem que eh priorizar a questão do ambiente de preview, a parte da autenticação. Eu acho que isso aí é é essencial. Se a gente não tiver autenticação no ambiente de preview, não adianta querer mudar o mandar o mudar o processo, a gente não vai resolver, tá? Porque a gente não entrega uma alternativa pro time, tá? Então, eh, o ambiente de preview é essencial. E o outro, eh, e aí eu concordo que assim, a gente tem que ser mais operativo, né? Eu posso me comprometer aqui pra gente fazer a DR estabelecendo padrão. A gente já tem uma uma description que a gente definiu o padrão do nosso workflow de vários processos. Eh, tá lá no núcleo ainda, se eu não me engano, Rafa, ainda, né? Acho pegar aquilo lá, converter numa DR, né? formalizar e aí a gente aplicar o enforcement do dev experience com padrão do workflow ali para as aplicações 4, tá? Eh, e aí a gente vai lidando com as exceções e ali a gente vai padronizando e a gente vai aprendendo sobre esse workflow.

  
  

### **00:56:08**

  

**Aurelio Saraiva:** Tendo esses dois workflow estabelecidos, né? Aí sim a gente consegue ir um pouco mais opinativo na mudança do processo, porque hoje é qualquer coisa que eu tentar fazer de mudança do processo, ele é muito flexível. as pessoas ainda fazem o que elas querem ou elas fazem o que elas querem ou ela não consegue fazer o que a gente vai eh ela o que ela consegue fazer é limitado porque a gente não deu ferramentas ainda, sabe? Então eu acho que a gente precisa resolver esses dois pontos primeiro e aí e depois a gente ser um pouco mais eh operativo no processo, né?

**Rafael Leonardo:** Boa. Eh, pô, eu acho que são, de fato, eu também já ia partir para próximos passos, mas eh acho que de fato são esses dois os próximos passos, sendo que o mais importante e me parece bloqueia todos os outros é a questão da autenticação, autorização no Invers. É porque isso é um pré-requisito, por exemplo, para que a gente consiga eh dar um tapa na mão de todo mundo que tá tentando fazer creditas deploy a partir os workflows não centralizados. Eh, senão eu essencialmente vou est falando que, pô, você agora não pode mais usar eh a URL canônica em uma branch qualquer, mas você não tem autenticação e autorização para usar em outras branches.

  
  

### **00:57:34**

  

**Rafael Leonardo:** Então, eh, eu tô enforçando uma mudança artificial no processo de desenvolvimento da galara e, eh, essencialmente tendendo a aumentar a quantidade de vezes que eu quebro a brinch, porque eu tô criando incentivo para que, pô, cada vez eu só jogue coisas na master para testar. E acho que isso, enfim, seria prejudicial pro processo de desenvolvimento. Então, acho que isso primeiro, a alteração que o Aurélio comentou, eh, pode acontecer paralelamente, mas um terceiro passo que só, enfim, para eh para não perder de vista é o lance do faceout, da possibilidade de fazer críticas deploy, é, usando um workflow não padronizado, né, usando esse enforcemento que você tá fazendo agora no momento zero como forma de aumentar artificialmente a adoção. é dificilmente não, né? Mas, enfim, de aumentar adoção. É, e aí em paralelo, acho que sobre e o o ponto de treinamento que a que a Analu trouxe, eh, uma vez tendo o plugin de autenticação devidamente configurado no Invers, dá pra gente pegar um time eh, potencialmente, sei lá, o o que esteja o que esteja sendo mais impactado nesse momento, na Lu, porque tá c\*\*\*\*\*, criar um pouco de overhead, eh, você já tá c\*\*\*\*\*. sendo prejudicado por eh por um ambiente de stage instável, não porque o time esteja cargado, né?

  
  

### **00:59:02**

  

**Rafael Leonardo:** Mas enfim, eh se se a instabilidade do stage já tá prejudicando, a gente essencialmente usa essa galera como eh principal bening a mudança do processo de desenvolvimento deu certo, que legal. Então isso já vira um case de treinamento e ajuste do Dev Experience paraa nossa bording, porque ela existe lá, a gente só não deu o wir aing com a galera de cultura e desenvolvimento ainda, mas eh seria uma forma de potencializar essa parte de de eh subir a barra e tratar senors como sors que que você comentou na L com enfim.

**Renato Zannon:** Bom, é, acho que a gente pode pensar em modelo de workshops também, sei lá, modelo de office hours, me traga sua pipeline, vamos otimizá-la. Não sei, acho que tem vários vários, várias formas aí que a gente pode pensar. Eh, eu só ia comentar, eu concordo que a parte de autenticação é blocker que o resto. Eh, tem umas dúvidas de design ainda sobre como a gente vai fazer, se a gente vai querer fazer autorização ou não. Tem alguns detalhes, mas eu acho que tá bem, existe uma luz no fim do túnel aqui. Eh, provav a gente dependa. Muito provavelmente vai depender de um upgrade do Creditas para eu conseguir soltar o plugin. Enfim, aí tem eh a gente amarra algumas coisas porque a galera vai ter que fazer upgrade do CLIT e talvez não seja no no workflow padrão, enfim, a gente tem que ver exatamente como a gente coloca isso no tempo.

  
  

### **01:00:33**

  

**Renato Zannon:** É, mas eu me comprometo em correr atrás disso e tentar trazer um pate quanto antes.

**Aurelio Saraiva:** Tá, só só rápido reagir nesse ponto. Ô, mas a enquanto enquanto a gente tá fazendo esse processo aí, tá? A gente tá centralizando o workflow, tá? Então depois a gente simplesmente modifica o workflow padrão lá e aplica as mudanças que a gente tem, tá? Então a gente centraliza de uma forma mais flexível, tá? Sem engessar tantos times, mas ao mesmo tempo eh já permite com que a gente faça alteração e aplique de uma vez só em todo

**Renato Zannon:** Boom. Perfeito. É, até nesse ponto,

**Aurelio Saraiva:** depois.

**Renato Zannon:** uma opinião que dar sobre a DR, você mencionou, eh, a DR deveria mencionar que é obrigatório usar o workflow centralizado e não o que esse workflow faz,

**Aurelio Saraiva:** Sim.

**Renato Zannon:** porque senão a gente ingessa muito esse fluxo, aí a gente vai querer mudar ele no futuro, tem que criar o TDR.

**Aurelio Saraiva:** Concordo.

**Renato Zannon:** Yeah.

**Ana Lucia:** Eh, só levantei a mão para pedir, eu sei que o Claudinho não é a mania de usar o Claudinho, né?

  
  

### **01:01:30**

  

**Ana Lucia:** Omenai tá fazendo resumo aqui pra gente, mas quem pode ficar como responsável por revisitar o resumo de ações que ele vai fazer, porque sempre às vezes dá uma caquinha, falta alguma coisa ali, um detalhe, e a gente mapear também responsáveis e e algumas previsões de data. Não precisa ser agora. Acho que vocês têm que sentar, pensar, né, e etc, até sobre essas previsões. Mas eu acho que primeiro quem poderia ficar responsável me ajudando com essa parte de validar a lista de tudos e os prazos e se vocês acham factível a gente voltar ali pro pro final da semana que vem com essa lista e esses prazos. E meus times podem ser os cobaias, contem comigo, tá? O Edu volta a semana que vem, mas eu acho que nem é muito ali à frente dele. Talvez cartão de crédito mesmo que tá usando muito do das plataformas, tá bem onerado. Eu tenho o Puzaca na sexta-feira, eu converso com ele e eu fico responsável por essa parte de ter um time aqui para para ser o Cobaia junto com a gente e tudo mais também. E se precisar de apoio para conversar com os times, puxar reunião, puxar treinamento, qualquer coisa, eu também entro aqui para apoiar. Beleza? Obrigada pelo tempo de vocês.

  
  

### **01:02:57**

  

**Ana Lucia:** Eu sei que é muito cara essa agenda. o carinho e é isso. Valeu, beijo.

**Aurelio Saraiva:** Valeu, gente. Tchau. No.

**Fabricia Doria:** Zanon, Rafa,

**Renato Zannon:** Valeu,

**Fabricia Doria:** eh, a gente pode iniciar 12:15,

**Renato Zannon:** perfeito.

**Fabricia Doria:** que daí dá tempo de eu comer, tá? 12:15.

**Renato Zannon:** Ó que luxo,

**Fabricia Doria:** Tale,

**Rafael Leonardo:** Bom,

**Renato Zannon:** hein?

**Rafael Leonardo:** moço.

**Fabricia Doria:** eu é,

**Rafael Leonardo:** Pois é,

**Fabricia Doria:** eu eu tô em outro,

**Rafael Leonardo:** G.

**Fabricia Doria:** tô em outro nível, tá?

**Rafael Leonardo:** Tá em out,

**Fabricia Doria:** Eu vou almoçar rapidinho.

**Rafael Leonardo:** tá em outro patamar, cara. Você consegue fazer o almoço. Tá maluco,

**Fabricia Doria:** 10 minutos dá,

**Rafael Leonardo:** hein?

**Fabricia Doria:** então 10 minutos aqui. Vou correndo ali, já volto,

**Renato Zannon:** 2:20.

**Fabricia Doria:** tá? Mas não vamos se abusar também, né? Tá tudo certo. 10 minutos eu

**Rafael Leonardo:** Daqui a pouco vai querer

**Renato Zannon:** Daqui a pouco vai querer sobremesa.

**Fabricia Doria:** conso,

**Rafael Leonardo:** sobremesa

**Renato Zannon:** Aí é não beber água.

**Fabricia Doria:** cara.

**Renato Zannon:** Já pensou sair da mesa?

**Fabricia Doria:** Tá bom.

**Renato Zannon:** Ah, já pensou aqui.

**Rafael Leonardo:** que a galera

**Fabricia Doria:** Sabe o que que é isso? Dá dinheiro, mas não dá intimidade para as pessoas.

**Rafael Leonardo:** cafezinho.

**Fabricia Doria:** Tu deu intimidade e perdeu. Tá bom. Com 20 a gente volta ali.

**Renato Zannon:** شش

**Rafael Leonardo:** Moc.

  
  

### **A transcrição foi encerrada após 01:04:08**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr