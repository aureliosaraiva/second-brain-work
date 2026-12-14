# **ð Observações**  

 set. 14, 2026

## **\[In-person\] Memória transversal (Data Assets) para GenAI**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Danilo Chicale](mailto:danilo.chicale@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com.br)

Anexos [\[In-person\] Memória transversal (Data Assets) para GenAI](https://calendar.google.com/calendar/event?eid=NjI4YmJhaHIybjU2M2oyazE2bDMwaG00cWwgZmVsaXBlLmRpYXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?usp=drive_web&tab=t.nxqjwwx7mj5v) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1Yr87bKasCr3ZD6LwPUrQGWfpjWmI3kf1amwaTjAkUx8/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião discutiu arquitetura de dados e segurança com foco em engenharia de contexto e governança.  
  
**Emissão de Eventos e Contexto**  
Consumo excessivo de MTU exigiu reavaliação da emissão de eventos. Engenharia de contexto busca filtrar dados irrelevantes.  
  
**Uso de Feature Store Online**  
Feature Store online gerencia chaves únicas e namespaces de dados. Bancos vetoriais avaliam resumos textuais e limites.  
  
**Segurança e Governança Arquitetural**  
Riscos de segurança exigem guard rails para validação em tempo real. Design estrutural impede acesso indevido a dados de terceiros.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Avaliação de segurança dos agentes em produção** Proposta de realizar uma análise detalhada com a InfoSec sobre o funcionamento e os riscos dos agentes atualmente em produção.
  - **Acesso de agentes via camadas materializadas de dados** Proposta de adotar uma camada de dados materializados para que o agente acesse apenas informações específicas do cliente, evitando o acesso direto às bases transacionais.

  
  

### **Próximas etapas**

  - \[O grupo\] Definir Dados Cliente: Reunir os parceiros de negocio para listar quais informacoes sobre o cliente sao necessarias e definir quem detem a autoridade sobre esses dados. Essa definicao visa resolver conflitos entre dominios e alinhar a visao do CRM com a perspectiva do agente.
  - \[O grupo\] Auditar Agentes Producao: Realizar uma analise dos agentes que estao em producao atualmente para verificar se a arquitetura funciona na pratica e identificar riscos potenciais. O objetivo e avaliar quais acoes destrutivas ou vazamentos de dados sao possiveis com os acessos atuais.
  - \[O grupo\] Envolver Infosec: Reenvolver a equipe de seguranca da informacao para realizar uma analise detalhada do que ja esta em producao e validar os riscos associados. O foco e garantir que a arquitetura e os monitoramentos atuais estejam adequados as normas de protecao.
  - \[O grupo\] Padronizar Guardrails: Estabelecer uma padronizacao formal para a implementacao de guardrails e checagens de segurança no ciclo de vida de desenvolvimento dos agentes. Esta diretriz deve garantir que todos os projetos em producao sigam as mesmas normas de protecao contra ataques ou alucinacoes.

  
  

### **Detalhes**

  - **Emissão de Eventos e Engenharia de Contexto**: Daniely Luz Santos discute problemas anteriores com a emissão de eventos para o Segment, resultando em consumo excessivo de MTU e custos elevados, o que obrigava a desativar a emissão. É levantada a utilidade de informações pontuais (como o atendimento de ligações ou respostas a mensagens), apontando o desafio da engenharia de contexto para determinar quais dados de navegação (como a passagem por 20 páginas em um site) são realmente relevantes para a memória sem gerar dados inúteis ([00:00:00](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.d5qky0lec24a)).
  - **Relevância e Priorização de Dados na Memória**: Daniely Luz Santos aborda a necessidade de utilizar pontuações (scores) de certeza e seleção para lidar com contextos escassos (como abrir o aplicativo e acessar apenas a página de simulação de empréstimo consignado) em contraponto a contextos ricos (como dados de contratos). Discute-se a importância de alinhar os requisitos aos objetivos do negócio, diferenciando dados priorizados para interações futuras daqueles necessários para a tomada de decisão ([00:02:03](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.c7u93wsenq0u)).
  - **Autoridade de Dados e Gestão via MDM**: Daniely Luz Santos aponta a necessidade de reunir equipes de negócio para definir autoridades sobre os dados de clientes, estabelecendo paralelos com o fluxo de Master Data Management (MDM). O MDM consome de múltiplas bases aplicando regras de prioridade, volumetria e tratamento de chaves distintas para resolver conflitos entre diferentes fontes de dados ([00:03:43](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.15wy3319xabu)).
  - **Uso da Person V2 e Recuperação de Informações**: Daniely Luz Santos analisa a adoção da Person V2 como fonte principal para centralizar dados cadastrais e enriquecimento de informações, ressaltando a necessidade de definir chaves únicas (como telefone e documento atual) para a recuperação e disponibilização dessas informações na memória ([00:05:36](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.xkzdd691gydi)).
  - **Memória de Curto e Longo Prazo na Execução de Agentes**: Daniely Luz Santos debate a distinção entre memória de longo prazo (contextual) e memória de curto prazo ou factual, sendo esta última descoberta e povoada dinamicamente pelo agente durante a execução do atendimento. Discute-se o trade-off de manter dados atualizados em tempo real versus buscá-los diretamente na aplicação antes da execução ([00:06:59](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.wmdnifikl0xt)).
  - **Retroalimentação de Dados Transacionais e Lakehouse**: Daniely Luz Santos examina cenários onde o cliente atualiza dados (como o número de telefone informado via WhatsApp), avaliando se a informação deve retroalimentar bases transacionais como a Person ou alimentar um Lakehouse. A decisão conceitual define a memória como a criação de um contexto unificado obtido de aplicações internas, evitando a criação de bases paralelas desnecessárias ([00:09:54](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.chh4genv2of6)).
  - **Geração de Eventos Canônicos e Aprovação Humana**: Daniely Luz Santos discute como tratar atualizações cadastrais (como renda ou cadastro) solicitadas pelo agente, diferenciando a criação de eventos canônicos de intenção e a atualização direta na Person. É abordada a necessidade de processos assíncronos e de aprovação humana para solicitações críticas antes de efetivar alterações nas bases transacionais ([00:12:33](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.frxa3yz2bnun)).
  - **Uso de Feature Store Online e Bancos Vetoriais**: Daniely Luz Santos explora o uso de Feature Store online através do método \`get\_online\_features\` para gerenciar chaves únicas e namespaces de dados contextuais e canais de comunicação. Discute-se a transição para bancos vetoriais ou orientados a gráficos para lidar com resumos textuais (resumidas), avaliando fornecedores na Amazon e limitações de TPS ([00:17:31](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.hjpxu6thh1xn)).
  - **Segurança, Guard Rails e Mitigação de Riscos**: Daniely Luz Santos analisa riscos de segurança, ataques em massa, extrafiltração de dados e injeção de prompt, avaliando o uso de guard rails (como Bedrock guard rails e Guardian AI) para validação em tempo real. Discute-se a preocupação com a latência introduzida e a ausência de uma camada intensiva de segurança padronizada em cima dos prompts em produção ([00:22:33](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.8rmc77l2yd0l)).
  - **Auditoria com Infosec e Eventos de Segurança**: Daniely Luz Santos propõe envolver a equipe de Infosec para realizar análises de risco e avaliações práticas do funcionamento dos agentes em produção. É mencionada a necessidade de registrar eventos canônicos de tentativas de injeção de prompt (prompt injection) no Captulo para gerar alertas e permitir reações automatizadas ([00:28:05](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.ju4kzkjv2lf)).
  - **Design Arquitetural e Governança de Ferramentas (Tools)**: Daniely Luz Santos discute a prevenção de prompt injection por meio de um design estrutural que impeça o agente de acessar dados de terceiros, vinculando o identificador de conversação (\`conversation ID\`) diretamente no backend em vez de confiar em parâmetros passados pelo modelo. Debate-se o equilíbrio entre autonomia e governança na criação de ferramentas em Python ([00:33:13](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.cwi6rl4mt2wj)).
  - **Camada MCP, Permissionamento Contextual e Materialização**: Daniely Luz Santos aborda a criação de ferramentas pelos donos de domínio, a camada de Model Context Protocol (MCP) e os desafios complexos de permissionamento contextual para limitar o acesso do agente apenas aos dados daquela conversa específica. Apresenta-se a materialização de dados isolados por cliente em camadas de feature store como solução para evitar a exposição direta às bases transacionais originais ([00:36:11](https://docs.google.com/document/d/1nIwaTcGb8vFEQYFYi2Lx-0KJ2tSFHoWY2Xwm-zHkmoo/edit?ouid=108913238464406425154#heading=h.wccyxo8c0ugl)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=qBr9VuV9rT6r2wjAB3mhDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 14, 2026

## **\[In-person\] Memória transversal (Data Assets) para GenAI - Transcrição**

### **00:00:00**

  

**Daniely Luz Santos:** tava mandando até por um tempo, né, no segment algumas dos eventos, só que daí foi aquela que deu revest que mandava, mas sempre tava curso de muito a nossa cópia a gente às vezes tinha que desligar, mas eu acho que tem algumas informações que são mais, por exemplo, que são super úteis pra gente ter numa perspectiva do paper, que é Eh, o cliente, o exemplo de cá, se o cliente tá atendendo uma ligação, se ele tá respondendo uma mensagem, não necessariamente eu preciso ter um evento emitido a cada resposta,

  
  

### **00:00:36**

  

**Daniely Luz Santos:** que inclusive na verdade a gente não deveria acertar a segment, tá? Aí fez alguma coisa errada aí metendo dedo aqui porque na realidade a cobrança da segment é em cima de Então se eu tenho o cliente identificado, eu não deveria gerar um anônimo Z. Não, não. Eh, ela via reverso. Eh, a gente tava passando não, verdade, não. Mas mesmo sendo não é rever que as cotas da quantidade de Não, não era era via consumir MTU, né?

  
  

### **00:01:10**

  

**Daniely Luz Santos:** Por causa da lá da communication, né? Não lembro agora. Consumia, badia, tinha que causar. É, tá. Isso mas talvez assim faz sentido só a gente revisitar porque muito provavelmente a gente não tinha um caso muito forte e aí a gente só vamos bloquear porque a gente tinha entre as luz forte a gente tá estourando a corda. Claro, mas outra coisa também é que a própria na hora que você emitir para segment poderia persistir por exemplo e a gente precisaria consumir na saente, entende?

  
  

### **00:01:40**

  

**Daniely Luz Santos:** for um dado importante, eu pego direto de communication, por exemplo, tem esse tipo de poderia ter tipo de informação. A gente só pega lá porque algumas jornadas só estão a gente poderia pegar de outros lugares. É, o desafio começa aí ser a engenharia de contexto, né? Quanto de contexto você quer falar que o cara navegou em 20 páginas no site, foi para lá, foi para cá.

  
  

### **00:02:03**

  

**Daniely Luz Santos:** É, que que é relevante? Essa esse é o grande esse é o grande ponto da memória. Também tem informação que são relevantes para uma tomada de decisão, senão só vai ter lixo, né? É. Aí vai entrar, mas assim como tem um score de certeza um score deção, porque às vezes tem pouco contexto da pessoa, né? Qualquer pouco contexto pode já ajudar, né?

  
  

### **00:02:26**

  

**Daniely Luz Santos:** Tem gente que vai construir com a gente muito contexto, mas às vezes eu só sei que ela abriu o app e foi até a página de simulação de empréstimo consignado. É a única informação que eu tenho. Tem gente que eu tenho a informação do contrato. Ah, tu tem informação, tipo, tem um grupo grande, né? Então acho que essa coragem facilitaria até mesmo arranquear com base no que você tem, né?

  
  

### **00:02:49**

  

**Daniely Luz Santos:** É o que eu tên vários algoritmos lá tem base de máquina que é mas assim a gente sempre complica muito e eu acho que a gente tem que complicar os nossos requisitos como críticos, né? Às vezes a gente quer fazer o estado da arte, a gente não faz o barco. Pensando no estado da arte, eu queria ter todas as informações, queria que inclusive a dissesse quais são as informações mais relevantes para para eu ter dentro da minha da minha memória.

  
  

### **00:03:18**

  

**Daniely Luz Santos:** Eu posso fazer vídeo e aprendendo sobre isso, né? Que acho que depende do objetivo. É, você tem um objetivo que nem eu falei agora, eu tenho o objetivo de evitar, eu tenho uma necessidade de priorização de de dados. né? Alguns dados são mais de importância que outros. Agora, se eu tenho a necessidade de usar a memória para conversar de novo com o cliente, pode ser que seja outra coisa, então é meio, e é isso que eu ia falar.

  
  

### **00:03:43**

  

**Daniely Luz Santos:** Eu acho que tem uma coisa importante pra gente fazer também nessa nessa discussão que é reunir os com facture negócio, eh, se que é cara num processo hoje, quais são todas as informações que a gente gostaria de ter sobre um cliente de uma maneira facilmente visual aqui e que é aquela eterna briga do CRM Creditos, CRE acredit pro cliente com informação que ele já fez, que ele não fez tal, entra no que o Sérgio falou e conte. Então se eu assim para saber se se eu se o que tá ali tá correto, tipo ali no caso de pessoas que a gente tem algumas opções, né, de consumir o dado, quem é a autoridade, mas tipo a gente tem que começar a definir quem é que manda nesse contexto questão,

  
  

### **00:04:36**

  

**Daniely Luz Santos:** né? Então aqui eu só coloquei um pouco do que MDM faz para tentar resolver essas tretas de de múltiplos domínios. Então lá no fluxo de MDM e a gente consome de várias bases e as bases elas têm suas prioridades no mesmo processo de moção de carne, a gente tem algumas regras para entender aonde a gente confia, né? E aí a gente tem essa bolometria aqui para cada MD, né?

  
  

### **00:05:02**

  

**Daniely Luz Santos:** de pivo. Meu último foi de 20. Fazer uma regra de eu tirei aí tinha uma regrinha de de que a gente cascate pra gente conseguir resolver esse problema de tratar dados deas forças. Eh, aqui é só um cenário que eu já tinha publicado de dados pessoais que a gente tem de opção para consumir e a as chaves que são diferentes em todas essas bases. Então, na hora de consumir, na hora do agente recuperar informação, a gente vai precisar de uma chave única.

  
  

### **00:05:36**

  

**Daniely Luz Santos:** É, mas aqui esse para mim é que eu acho que a gente tem que entender Porque Person poderia não atender. Sim. Se, tipo, eu tô falando assim, né? Porque cada vez mais a gente tá centralizando em Person. Aqui a V2, né? É a V2. A V2, tipo, a outras poderiam entrar como parte de enriquecimento, entendeu?

  
  

### **00:05:58**

  

**Daniely Luz Santos:** poderia enriquecer informações, talvez não tá em Person, mas eu não sei se tem uma diferença hoje. Quando eu era Person, eu entendia bem a diferença. Agora com a Person P2 eu não sei se essas informações sobre dados de pessoas e tal tá bem mais já bem mais resolvido. O MDP pouco consome de lembra um era a principal fonte. A principal é mas com a V2 agora, porque V2 em tese deveria resolver em vários problemas.

  
  

### **00:06:28**

  

**Daniely Luz Santos:** lá, né? Eh, aqui é só um exemplo mesmo e tipo, a gente precisa começar a fazer as perguntas que a gente vai querer fundir pro que a gente vai poder fazer, né? atual o telefone e atual o documente. Onde é que ser lá no MB de telefone? E uma vez que essa informação é recuperada, ela pode ficar disponível na memória de longo prazo, curto prazo, dependendo com eh dúvida aí, eh, que é talvez até pegando o exemplo que o Danilo deu,

  
  

### **00:06:59**

  

**Daniely Luz Santos:** que é como que a gente separa o que que é uma memória de longo prazo de algo que é um contexto montado pré-execução do agente, do tipo, esse exemplo mesmo que você deu de de de telefone do cliente. Isso é algo que eu gostaria de ser o mais quente possível no momento em que eu que eu invoco aquele agente. Sim. Eh, não é o tipo de caso que eu consideraria eh provavelmente valendo a pena o tradeofre de eu ter que manter essa memória e garantir que ela tá atualizada.

  
  

### **00:07:29**

  

**Daniely Luz Santos:** Tem casos desse aqui, ó, que é sem memória, tipo assim, não vai fazer sentido não ter memória. Então, aí a gente vai definir, tá? Mas a gente não tem essa resposta ainda. É que a gente buscaria direto na aplicação. A gente não tem essa. Mas é uma boa provocação. Uhum. Porque na realidade a memória no final ela não deveria ser um repositório para eu consumir informação daquele cliente para outras coisas que não seja o processo de atendimento do agente ou o processo de contexto do agente.

  
  

### **00:07:57**

  

**Daniely Luz Santos:** Por isso que na verdade até a literatura não usa tanto, usa memória de longo prazo como sendo a memória contextual. é que é a memória contextual mais algumas memórias lá e a memória de produtos parados, acho que eles chamam de fatuual, que são as coisas que vão acontecendo ali muito real time no processo de atendimento. Eh, eu acho que a gente não não tem isso bem, a gente tem até um passo atrás, mas a gente não tem as bases, tipo que a gente quer consumir, tipo assim, para esse domínio essa base que é correta é que ser consumido.

  
  

### **00:08:30**

  

**Daniely Luz Santos:** Eu eu eu eu tenho uma impressão, posso tá completamente errado, tá? e vocês vão me corrigir, mas eu tinha uma percepção do conceito de memória sendo muito mais algo que o agente descobriu durante a sua execução do que algo necessariamente que eu preparei como uma pré-execução para ele. Essa é a memória, essa seria a memória de curado, tá? Eu vou descobrindo ao longo do atendimento e vou populando essa memória com essas informações.

  
  

### **00:08:59**

  

**Daniely Luz Santos:** Uhum. Eh, então, e aí eu compartilho essa memória. A memória do longo prazo é só uma memória contextual. Eu pego informações meu frente ou tudo que ele já fez dentro da creditos e bom memória para eu saber quase informação do processo de na minha visão é é isso, tá? É que eu imaginava o o longo prazo, como eu memória aqui curto prazo que eu promovi e não e pode ser eh eu acho que o termo talvez memória de longo prazo, curto prazo seja ruim aqui, mas faz bastante sentido,

  
  

### **00:09:31**

  

**Daniely Luz Santos:** né? Porque no final essas memórias de curto prazo elas vão ficar para esse estilo por mais tempo. Uhum. Eh, eu posso ter elas ali para sempre, né? Verdade, né? E ela não tiverá uma de Mas, por exemplo, hoje o seu cliente no interação atualiza o telefone, esse dado vai no contexto do agente, no contexto fica isolado ali na factor, né?

  
  

### **00:09:54**

  

**Daniely Luz Santos:** Não é para base já existente, consulta de telefone. É tipo assim, não vou dizer o telefone, mas é uma boa pergunta. O cara foi lá e falar:"Meu telefone agora isso daqui para entrar lá em algum da F." Essa essa informação vai para onde? Hoje a gente fez toda essa integração. O telefone é o canal de entrada, né? Eu sou WhatsApp.

  
  

### **00:10:15**

  

**Daniely Luz Santos:** Então hoje isso já é uma coisa que chega pronto pra gente da Person, né? Não, mas não, mas não retroalimenta, não necessariamente retroalimenta. É, acho sim, mas o telefone aqui é porque hoje a gente nem tem o número do telefone, a gente tem no identificador da o conversum ali para baixo. Mas esse, mas esse é um bom exemplo, porque eh em tese tudo que eu tô capturando de informação no meu processo de atendimento, eu poderia, não quer dizer que eu deveria, mas eu poderia retroalimentar promover promover.

  
  

### **00:10:53**

  

**Daniely Luz Santos:** Eu promovo isso. Então, sei lá, se a telefone, eu deveria atualizar o telefone da daquela pessoa do que ela disse:"Ah, meu telefone novo é esse daqui." Que até nesse exemplo eu eu iria para do tipo, suponha que a gente quer ter esse fluxo atendido. Eu falaria:"Quer saber o lugar dessa informação?" É Person. É, é isso aí.

  
  

### **00:11:17**

  

**Daniely Luz Santos:** Uma memória sobre a pessoa. É, mas esse é o ponto. A gente vai poder escrever em Person. A gente pode definir que sim. Pode definir que sim. É, a gente pode definir que sim, mas o ponto é do tipo esse tipo de informação sobre o cliente que está representado em bases transacionais, deveria ir para bas, deveria estar na base transacional.

  
  

### **00:11:35**

  

**Daniely Luz Santos:** É isso. Meu meu receio aqui é eu posso estar mais preocupado do que você já pensou. mais sobre isso, tá? Mas minha preocupação aqui é a gente acabar construindo outra base paralela na prática. Não, eu não quero isso. É, é isso que é isso que é isso que eu tô querendo matar do pensamento do Sérgio Ricardo, tá?

  
  

### **00:11:55**

  

**Daniely Luz Santos:** E é a gente vai ter um repositório único de informação com toda informação dos clientes, todo cliente. A gente tem isso uma coça, chama Lake Housing. House. Então o o que a gente quer trazer é que na realidade a memória é a criação de um contexto baseado em várias aplicações internas que eu tô pegando e montando esse contexto com atendimento e informações que vão acontecendo no atendimento que eu tô retro ou alimentando aquelas aplicações ou eu tô promovendo aquilo para um contexto maior que seria a minha memória de atendimento.

  
  

### **00:12:33**

  

**Daniely Luz Santos:** Já no final acho que a gente tá com uma visão relativamente alinhada daquilo do que é. Eu não sei se eu tô não sei se eu tô com não exatamente do que é, mas com certeza do que não é. Uhum. Porque o que não é para mim é justamente uma replicação de tudo que eu tenho no transacional. Pegando esse exemplo até, né? Não falou, eu sou cliente, tô falando lá.

  
  

### **00:12:57**

  

**Daniely Luz Santos:** Não, esse telefone não é meu, não. Eu mudei atualização de cadastro, né? Uhum. Seria chamar Matu de person para atualizar o cadastro. Não atualiza o seu estado aqui dentro do só do agente, a memória do agente e assume que esse é o seu Exato. O seu dado, né? Esse que é o racional.

  
  

### **00:13:15**

  

**Daniely Luz Santos:** E e no limite, sei lá, até olha, para atualizar seus dados, eu preciso que você vá nessa interface aqui, cara. Exato. Eu não posso, não tenho acesso. Enfim. Mas eu eu vejo uma coisa também que eu não sei se tá onde que poderia encaixar, mas é onde eu devo gerar um evento de que aquilo aconteceu. Ah, tá.

  
  

### **00:13:33**

  

**Daniely Luz Santos:** Porque assim, eu acho que é a gente tem uma discussão sobre isso. Não, mas tava lá no começo. Não, mas faz total sem ó que você tá falando, tá? Eh, a gente ter de auditoria. É porque, tipo, esse evento também pode ser consumido, né? Poderia ser, né? Tipo, ah, a pessoa atualizou um, eu não sei se o contato é uma coisa relevante para isso, mas tipo, fez uma atualização de uma informação super relevante no cadastro.

  
  

### **00:13:59**

  

**Daniely Luz Santos:** Ingresso, renda. atualizaria muito, não é? Uma atualização de renda, por exemplo, eu posso gerar um evento que é um evento de tipo gerar eventos para contextos muito relevantes, sabe? Tipo, seria o evento, gerar o evento. Nesse caso, eu posso gerar o evento também, mas eu deveria salvar isso na base. Não é, você salva, mas ter o evento.

  
  

### **00:14:28**

  

**Daniely Luz Santos:** É, tipo, eu acho que a ideia de ter o evento, tipo, eh, saber onde a gente quer que vire um contexto de evento, sabe? Tipo, isso aconteceu tal data, sabe? Tipo, é, é que eu iria, eu pesaria nesse caso, a gente renda uma informação que tá chateada em Person e esse evento existe e esse evento tem que sair de perto ao invés de pensar em algo que surgiu do agente.

  
  

### **00:14:51**

  

**Daniely Luz Santos:** Esse evento em si pode ter um contexto de que olha isso aqui foi informado através do agente tal, mas é um agente saindo de person um evento saindo de person, não é? Eu eu entendo essa visão, tipo, vai pr pra person, salva lá, mas tipo gerar um evento que atualizou, tipo pensando numa visão de contextos, tipo ó, a pessoa atualizou, porque daí é uma informação relevante de tipo, ó, a pessoa acabou de atualizar a renda e ela tá pedindo um novo empréstimo,

  
  

### **00:15:20**

  

**Daniely Luz Santos:** sabe? Tipo, é uma que acho que pode virar até para risco, mas também para outras coisas, sabe? Tipo, seria dois caminhos. Mas isso para mim seria o mesmo caminho. Eu dentro do meu agente eu capturo essa informação como uma atualização de renda, mas esse agente deveria escrever em Person seu, ó, atualizaram a rend Ah, perfeito. É porque daí pode ser em outros lugares, né?

  
  

### **00:15:47**

  

**Daniely Luz Santos:** Pode ser não pelo agente. Perfeito. Exato. É exatamente falar. Qual que é a diferença de você fazer isso através do agente versus através do app? Aham. Gerar eventos da mesma forma. Gira ali, a gente era ali o evento do agente falando assim, ó, solicitação de alteração de cadastro. Aí depois ele usa tu de Person atualizar o cadastro.

  
  

### **00:16:07**

  

**Daniely Luz Santos:** Aí Person se emite evento, aí ele emite o evento lá do cadastro atualizado e aí fica cada um no seu quadrado. O que pode ter sentido talvez de evento paralelo ao audi em si é o que você falou, a intenção de fazer atualização, por exemplo, não deu certo, né? Ele não sei lá, não passou da regra de risco, whatever, não conseguiu atualizar. É relevante eu saber que você tentou fazer isso via gente e não conseguiu como como um evento em si.

  
  

### **00:16:34**

  

**Daniely Luz Santos:** Que nesse mesmo exemplo e aí depois para um outro fórum que a gente tá falando sobre o agente e conseguir emitir alguns eventos canônicos. A necessidade de emitir evento é para alguns processos que são assíronos, por exemplo, o Ima dele. Então nesse cenário, eu quero obterar o meu cadastro. O agente identificou, ele emite um evento da intenção de atualizar o cadastro. ele não vai atualizar.

  
  

### **00:16:58**

  

**Daniely Luz Santos:** Agora imagina que você chega e falar assim, todo o processo de atualização de cadastro, ele precisa de uma aprovação humana. Você vem vai produzir a aprovação humana, humana prova. Quando ele aprovar, vai emitir um outro evento ainda pro gente de, ó, essa solicitação aqui foi aprovada de uma envelope, agora você segue, aí sim ele vai pra Person uma decisão aí a gente entra na ISO, né? é um bom exemplo, na verdade é o que a gente precisa vai ter que manter.

  
  

### **00:17:31**

  

**Daniely Luz Santos:** Eu vou pular algumas coisas aqui, já discutiu bastante, mas os outros exemp os outros exemplos eram em outras, tanto insurance e das coisas fazendo tipo a pós seguradora e modelo do veículo garantia. Eh, aqui para documentos ou se reg já foi anexada ou não. E aqui a parte do CDP que é o que o Zelante falou de cobrança últimos 30 dias. poderia ter isso também numa disponível numa memória.

  
  

### **00:18:13**

  

**Daniely Luz Santos:** Aqui é o caso de curto prazo que a gente já discutiu do a do resonintas e do a gente já comentado, né, do resonas e do transferências, né, que é enquanto a gente tá no fluxo conversacional, vai recuperar uma informação aí do contexo de prazo. Antes de trocar, posso só fazer uma uma dúvida aqui? Eh, na verdade não é exatamente sobre esse último ponto, mas seja falou do resumo que eu me lembrei.

  
  

### **00:18:40**

  

**Daniely Luz Santos:** Eh, quando a gente fala de memória, a gente tá falando de algo produzido pelo agente que eu salvo, algo que eu montei e preparei pra gente ou os dois. É, os dois, porque aqui, ó, lá no começo a gente domínios aqui, ó. os domínios de dados, que é o que a gente já tem preparado e que a gente pode informar pro agente que já foi traduzido aqui as resumidas e transferidas é algo eh de por prazo que não tá nessa base.

  
  

### **00:19:17**

  

**Daniely Luz Santos:** Uhum. Então isso primeiro você conhece o conceito de picture store? Uhum. Para mim, eh, a memória transversal, principalmente essa que eu monto, nada mais é do que um feature store online. Eu tô montando uma feature que é para servir o meu modelo, que é o meu modelo de atendimento, aonde eu pego diversas informações e diversos lugares só que a fit ela vai ser um pouco diferente.

  
  

### **00:19:48**

  

**Daniely Luz Santos:** Aqui tá até o exemplo já, né, mencionando fit store e o método que a gente usaria que é o get online features, que é o método utilizado na plataforma. Mas o que muda mesmo é como como a gente modela o dado na future, né? Então, obrigatoriamente a gente vai ter que ter uma chave um definida e o name space definido. Então, por exemplo, aqui para esse CPF, eu sei que ele tem esse canal de comunicação eh indicado como o prioritário dele.

  
  

### **00:20:16**

  

**Daniely Luz Santos:** É, mas eu eu tô dando um exemplo aqui como se a gente tivesse que usar F Store aqui com as ferramentas que a gente tem agora, mas quando eu penso na memória e atend para mim eu penso muito na no store que me ajuda a fazer esse esse paralelo, né? Quando a gente fala do contexto, literalmente, se você pegar o MDM ou qualquer uma dessas outras operações, ela vai trazer uma infinidade de de dados, né, do usuário.

  
  

### **00:20:43**

  

**Daniely Luz Santos:** E ali pela fit review é literalmente um grafico L parecido, né, da vida. Você fala:"Ah, mas eu preciso dessas cinco informações aqui. Beleza, é só consulta. Só não pode comentar, já tacaram fogo é cancelado, cancelado. Só só acho que ninguém sabe sobre a minha paixão, né? Delografi que sempre fala. Não tem adesivo aqui.

  
  

### **00:21:07**

  

**Daniely Luz Santos:** Você, mas que a gente tava até pretendendo utilizar primeiro momento para o caso de memória era a própria feure, mas só que tem os bancos vetoriais que vai mudar depois. Se a gente quiser, tipo, a um banco com orientação grafica, a gente vai ter que conectar ele na é a gente tá falando dessa que a gente não tem ainda dessa evolução do Resumitas, eh, e que são informações que eu tiro de uma informação textual ou palavra que no final de texto.

  
  

### **00:21:43**

  

**Daniely Luz Santos:** No final para buscar informação, ele faz tudo isso por última disciplinalidade, entende? É um, acho que tem que ser um um banco diferente, né? Hoje o é que a P Story, ela não é um banco, ela é uma camada de então ali do que def. Ah, de gráfico, algum gráfico alguma coisa. Sim, mas você consegue armazenar em graus. Tem problema aí aqui eu só a falando de fornecedor a gente tem eh platform na na Amazon tem o entas, né?

  
  

### **00:22:33**

  

**Daniely Luz Santos:** só eh o TPS dele também que é bem reduzid e aqui é mais trouxe mais uma parte de risco, mas já já tem mais isso contexto de segurança, né? Mas é alguns cuidados que a gente precisa ter eh que a galera pode fazer uma situação em massa atacando a gente independente de como a gente modelar o o dat. Eh, a gente tem que tomar cuidado com o team e outar os contextos. Isso já acontece hoje mesmo sem memória transversal que eu tava ouvindo aqui, que não é pra gente ter entrado em contato com cliente, entrou.

  
  

### **00:23:12**

  

**Daniely Luz Santos:** Eh, tem uma DR que permite acesso a trusted. A gente teria que alterar essa DR e h pouco do que a gente tava discutindo lá na no conte da BRDS de construição da doer. Eh, e aqui é o como eh, de ataque tipo mesmo, né? Tem mais um detalhe de cada fronteira de ataque. Então, eh, tinha problema de shedi, tipo, algum componente ali que a gente não conhece utilizando eh algo de forma indevida.

  
  

### **00:23:54**

  

**Daniely Luz Santos:** Em versão de invading que eu chamoado é não porqueing a pessoa que o atacante não conseguiaar informação parte injection que a gente tem a a qual eh a gente poderia colocar aqui que é tipo além do contexto conversacional a gente garantir que Não estão tentando atacar a gente. É, esse é um ponto, só par e esse é um ponto que eu acho que a gente tem que aprofundar com você lá de como que a gente tá.

  
  

### **00:24:33**

  

**Daniely Luz Santos:** Uhum. Eu não sei como a gente tá hoje. Nós são os guardos padrões. Hoje a gente não tem mais. A gente chegou a usar o guard rail da do Val Rock do Val Rock como padrão e a pinza seu, né? Sim, hoje se fosse certo entrar nessa jogada, pelo menos eles têm um ponto único ali para conseguir se tá passando pelo mmn eles conseguem basicamente definir o midle do como isso vai ser validado e para qual projeto e para quem eles têm o local bem definido.

  
  

### **00:25:07**

  

**Daniely Luz Santos:** Eu espero que tá falando como cliente final esteja passando pro lado de Lelê. Lógico que eu sei que ao fundo não está, mas tudo bem. Aí é um ponto para só que eu confesso que estão ficando cada vez mais preocupados um pouco com com essa questão do guard raão todos muito explícitos no próprio prompt, né? Sim. Não passa essa informação, não fale isso, não fale aquilo.

  
  

### **00:25:32**

  

**Daniely Luz Santos:** Mas sendo bem honesto, a gente não tá com uma camada rail por baixo dos panos que garanta que isso não tá acontecendo. Eu sei que teria um teste de teste de ataque, talvez não não possível pra galera fazer o teste. Mas acho que tem, mas assim, você consegue me para essa linha? Para necessariamente e você é importante ter o worday para garantir alinhamento da IAP.

  
  

### **00:26:03**

  

**Daniely Luz Santos:** Perfeito, né? De não alucinar, etc. Você ter Você acaba dependendo muito do modelo que você tá escolhendo, né? É, mas eu tô tipo assim, quando a gente tava fazendo, usando os bird rails da B Rock, eh, a gente tava utilizando algum algum cor de coisas para segurando no celular, se eu não me engano. É, tem, mas dá para dar aula iPad nesse daqui.

  
  

### **00:26:26**

  

**Daniely Luz Santos:** É, mas no final minha preocupação é, estamos colocando prompt na rua e não tem nenhum wordway. ele tá explícito no próprio pronte e também dá pra gente tratar Dá para tratar no canal de Prada em vez da gente. Na verdade tá perguntando se é se é esse o cenário ou você tá afirmando. Eu estou perguntando, afirmando, tá? Tô perguntando com contexto.

  
  

### **00:26:57**

  

**Daniely Luz Santos:** Eu não sei dizer. Hoje a gente não tem ali na factory para quais são as coisas. Mas você acha que vale a pena você fazer aula no agente ou do canal? responder o ele vai influenciar bastante na série. Sim, inclusive porque dependendo de onde você colocar ele ali, se você não pegar ali só a mensagem do usuário, cara, tem contexto, tem informação sensível que o guard rail ele coloca na hora do a minha preocupação hoje é não temos ainda um horar muito intensivo de segurança em cima dessas

  
  

### **00:27:37**

  

**Daniely Luz Santos:** prontas. bem intensivo com a frente da Guardian AI, que é era uma po que tava para ser executada, não sei como é que tá, se não sei como é que tá eh hoje, mas era para fazer essa avaliação em real time. E aí a o que tinha ali no cono de AI era tanto olhar o timing do do conte do cloud hold, por exemplo, o que que os de estão fazendo e dos agentes também.

  
  

### **00:28:05**

  

**Daniely Luz Santos:** É, o meu ponto é que eu acho que a gente não a gente tá com bastante viagem falando importante em aula e não necessariamente ou monitoramento que nos ajude a identificar tipo de acredito que estamos com eu acho assim, só para juntar juntar as contas, eu acho que a gente poderia fazer um trabalho específico sobre os agentes que a gente tem em produção hoje. que ajuda a exemplificar a PREC como se a arquitetura está funcionando na prática, tá?

  
  

### **00:28:41**

  

**Daniely Luz Santos:** Eh, e aí a gente pode eventualmente fazer um exercício de de vedin mesmo, mas eu acho que só essa talvez expor melhor para Infosect como essas coisas estão funcionando, já ajudaria bastante nesse aspecto, inclusive para avaliar o risco, tá? Porque assim, o risco vai ser dependente também do do tipo de informação que esses agentes têm acesso, certo? né? Tem até a questão do tipo Apple que você convenceu um agente da acredita falar a língua do P, beleza, é zoado, mas f\*\*\*-se, f\*\*\*-se.

  
  

### **00:29:15**

  

**Daniely Luz Santos:** O ponto é, esses agentes, que tipo de ação destrutiva ou vazamento de dados eles conseguem fazer hoje? Isso a gente vai ter que olhar bem no detalhe, que tipo de tu acesso. Acho que não é só infosc. Eu acho que modo geral a gente como MLE e como factors nascemos talvez antes da factor das primeiras casos a gente nasceu muito preocupado com ponto segurança que a gente implementou lá um negócio super legal que usava M. os agentes do Europes hispanas de maneira transparente.

  
  

### **00:29:45**

  

**Daniely Luz Santos:** Tudo bem que a pessoa poderia dar o bypass, mas ela ia ter que dar isso de maneira consciên e depois olhando para impacto no negócio, a gente deu uma negligenciada nisso. A gente fala bem menos sobre isso do que eu acho que o meu ponto é não, se a gente não olha e não monitora e a gente não gerencia nosas contas. Acho que só tem que dar uma olhada. Tem que dar uma olhada.

  
  

### **00:30:09**

  

**Daniely Luz Santos:** Não sei se tem quando a gente tava conversando ali com eu acho que foi fés Mateuselo ficou de fazer um teste muito né para até ver a parte de extra filtração de de de dados, né, a partir de tudo e e era fazer um teste, como é que chama? era fazer um teste dos dados históricos do da IFC, né, para não ser invasivo, para avaliar se os prontos, enfim, se se tinha se teve algum porque no final das contas o como o Guardian opera ali na frente tinha uma questão de latência,

  
  

### **00:30:51**

  

**Daniely Luz Santos:** tinha então aí eu acho que não foi pra frente ali. A Guardian Royale, ela opera também. E o que que é legal, eles tinham oas ferramentas bastante interessantes de de e de rail que você poderia usar ali no na frente, né? Aí só teria essa questão que teria que teria um tempo ali, uma latência seria colocada na frente e a ser um teste que era ter sido fecha o próprio do jeito que tá ele tem alguns modos, né?

  
  

### **00:31:22**

  

**Daniely Luz Santos:** Você pode chamar assim, ó, pode guard rail, se der bom chama ll chama o guard rail e o llm segura a resposta do do ll bom no rail tem algumas alguns modos de operação e acho que essa discussão precisa entrar na discussão do sobre a padronização de como a gente a estelinha de produção para construir esses agentes nacionais das contas essa padronização, que esse deveria ser um cheque que todo mundo deveria pensar. Acho que meu ponto é, ninguém mais tá pensando nisso.

  
  

### **00:31:52**

  

**Daniely Luz Santos:** A gente colocou, ninguém que tá construindo um agente tá pensando nisso. A gente colocou lá no capulo, quem são 22 eventos um deles desses eventos canônicos é literalmente isso, né? Você pegou uma tentativa de prontin action ou segurança, então o tá indicando ou qualquer outra coisa normalmente a gente indicou em Então se a gente precisa um alerta uma ponta pôs agora a gente já tem como como reagir ou criar essa alguém jobs Acho que é isso.

  
  

### **00:32:33**

  

**Daniely Luz Santos:** É, mas eu acho que precisa retomar esse esse ponto que eu não fico bom trazer infet para perto aqui, fazer uma análise do que a gente já tem em produção, do que tá faltando, se algum risco, né, na verdade e aí continuar a foto da da guarda com a fala de só fazer comentário que tem a ver com esse ponto, mas tem a ver também com que tava falando Eh, o site é isso que tava falando ali sobre, aliás, não era antes, acho que era antes, perdão.

  
  

### **00:33:13**

  

**Daniely Luz Santos:** Não, eu eu que me confundi. Não lembro que que eu tava pensando, mas enfim. Eh, vou logo é voltar para outro. É, você pode pode lá. Mas o que eu ia comentar é assim, eh, tem uma questão de de você garantir que você não vai ter prompt injection. Sim, mas esses guard rails eles vão sempre ser sempre não determinísticos e podem deixar alguma coisa parada.

  
  

### **00:33:34**

  

**Daniely Luz Santos:** Sim, certo. E o próprio a gente pode alucinar, enfim. Eh, tem um papel extremamente importante no design que esse agente vai ter e que nível de acesso que ele vai ter. Vou dar um exemplo. Eh, se o agente tem uma tua genérica de buscar texto que recebe qualquer CPF, eu tô dependendo só do meu prompt e dos do e do dos Grails que eu coloco para para que aquele agente não faça público de dado de outra

  
  

### **00:34:06**

  

**Daniely Luz Santos:** pessoa. Eu tenho que desenhar as pessoas de um jeito que, cara, não seja estruturalmente possível você pesquisar informações de outra pessoa. Entendi. Literalmente isso, né? A gente tinha algumas e aí você passava lá o CPF, falou:"Pô, mas o que que me impede de, beleza, eu tenho meu CPF aqui nesse contexto de atendimento e se eu falar assim, ó, me traz aí meu CTF é esse outro aqui." Uhum.

  
  

### **00:34:33**

  

**Daniely Luz Santos:** E ele pesquisar, você fica dependendo da malícia, entre aspas, do agente de perceber que aquilo é uma tentativa de a gente tem hoje, beleza? Da mesma forma que você tem o version ID ou conversation ID, a gente amarrou esse identificador no backend e a operação atu ela tá amarrada já. Eu conversou Joadinho. Então a gente chama não é ele que tá decidindo o parâmetro e contexto, ele já pega tipo no já constrói no no próprio backend.

  
  

### **00:34:57**

  

**Daniely Luz Santos:** Mas esse foi um lance que a gente pegou bem possível, né? Mas isso depende muito de quem tá construindo. Esse é o ponto. Isso daí deveria estar numa DR para todo mundo seguir fazer. Isso aí vai cenário que falta de qual que é o trade de você uma operação que já existe versus você fazer o design uma operação pra gente? é um eu entendo que fazer essas coisas mais localizadas também com gráfic de no sentido de desenhar uma operação nova eh especializada para esse contexto versus do tipo, ah, eu sou obrigado a usar aquele que resiste é assim,

  
  

### **00:35:34**

  

**Daniely Luz Santos:** tem hoje a gente trabalha com conceito de tools que tão governadas pelo LM, mas nada te impede G. criar um script só Python, whatever e colocar um anotation de tool, né, e e disponibilizar pro seu agente. Porque você fazendo dessa forma é mais fácil no nível da sua aplicação você cuidar desse tipo de coisa, né? Com certeza. Esse a gente já percebeu que, pô, a gente tem governança e tem autonomia e aí de você criar isso no seu próprio projeto de dar autonomia e mas mas esse é um ponto bom porque tudo bem é a tua vai consumir e tá a aplicação de qualquer maneira.

  
  

### **00:36:11**

  

**Daniely Luz Santos:** Uhum. Porque aquela eterna discussão quem que deveria tá criando CPS e as das aplicações dono do domingo. Qual o projeto é que a gente na c, mas a ideia é que fosse tipo aquele que ele falou da evolução do agente, ah, ele não tá conseguindo terminar esse atendimento, tá transbordando. Por quê? Precisa alterar o prompt, precisa de uma tool nova.

  
  

### **00:36:33**

  

**Daniely Luz Santos:** Tol? Não existe. Quem cria o X fala:"Pessoal, a gente precisa de uma tool nova pra gente". Ah, a gente precisa pôr no planejamento, precisa pôr no SP, precisa pôr, a gente fala, pô, então vai demorar seis semanas para habilitar. Então, vai, saco, a gente entra nele nesse, mas aí vocês codificam na aplicação ou não assim?

  
  

### **00:36:55**

  

**Daniely Luz Santos:** A gente codifica na aplicação, aplicação de porque o design das factors é que tem pessoas que que já conhecem esses domínios, esses projetos e daí beleza assim, tá? É por isso que na verdade cada o domínio agora ele vai ter que entregar a aplicação e o MCP. É a camada de MCB. É, o ação que tem aí é do tipo que, por exemplo, eu sou do time que é dono de documents.

  
  

### **00:37:28**

  

**Daniely Luz Santos:** Para mim o natural é você, sei lá, criar uma um atol que você me dá o CPF, eu retorno a lista completa de documentos dele. Só que aí você, se você dá isso na mão de um agente que tá atendendo o cliente, cara, uma probabilidade de segurança. Sim, sim. Exante. Então, só que quem tá construindo essa aplicação ou tá construindo documents não tem contexto para saber como ele vai limitar o agente a não acessar o que ele não deveria.

  
  

### **00:37:55**

  

**Daniely Luz Santos:** E se colocar naquela discussão de autenticação, autorização ou permissionamento para gente e assim, cai sim. Eh, cai sim. Eh, só que é algo mais complexo, porque eu tô falando aqui de um apensionamento muito contextual. Ah, tá. Porque assim, você eh porque aquele evento ele pode ter permissão de consultar documentos. Nessa conversa ele tem permissão de consultar os medos, na outra conversa ele tem permissão de consultar, porque o agente ele poderia ter a permissão de consultar tudo, só que ele só deveria consultar daquele contexto atendendo isso você tem que fazer no meu conteúdo da gente,

  
  

### **00:38:35**

  

**Daniely Luz Santos:** a não ser que você tenha um modelo mais bem na obcheado de permissionamento, modelo de capabilities que a gente M. Tem, já fez uma decomposição também que tem um Google Close que ele tem mais de um agente lá dentro, só que aí é mais chave, mais permissão e a gente tá cenário, tá tonelada lá já de chave de agente para controlar a operação nesse nível, né? É, é que assim, esse nível de excesso, por exemplo, no GM vai te dizer, posso acessar aquela operação ou não, mas nunca vai te dizer se o conteúdo específico você pode usar naquele contexto ou não.

  
  

### **00:39:10**

  

**Daniely Luz Santos:** É, não. Sim. Não. Aí o que eu tava pensando até aqui é de a gente ter uma materialização e o agente acessaria o que tá materializado. Não a base Sim. É isso. Ajuda chegar isso. Certeza. E aí, por exemplo, quando a gente tava que ajuda perdão de a gente trabalhar só com materialização, original, a gente prepara, faz ou a gente vai poder acessar que a gente isola eh e tem um permimensionamento por feurew.

  
  

### **00:39:44**

  

**Daniely Luz Santos:** a gente consegue tipo deixar o dado pronto para cada quem do link então ficaria ainda tipo d1 não necessariamente essa essa materialização necessariamente porque o agente ele pode escrever inclusive direto aqui na nessa memória vai você criou o contexto você criou o fato do contexto você criou só daquele daquele cliente. preciso ficar lá batendo toda hora, mas isso não necessariamente impede que tem um pronto com você tem uma questão de ficar exposto do ponto vista da base.

  
  

### **00:40:25**

  

**Daniely Luz Santos:** O gente não vai acessar, ele vai pegar só o cliente, né, cara? A frente que tá ali, você vai montar, vai materializar essa camada só com dado daquele cliente. Exato. Então, tipo, não adianta, eh, não tem tanto problema se eu convencer o agente que eu sou o Felipe, se tudo que ele tem é a minha informação. Exatamente. É um bom bom um bom caminho. Meiga um pouco mais com isso, mas a discussão foi muito boa. Eu acho que é aqui. Eu preciso ir porque

  
  

### **A transcrição foi encerrada após 00:40:55**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr