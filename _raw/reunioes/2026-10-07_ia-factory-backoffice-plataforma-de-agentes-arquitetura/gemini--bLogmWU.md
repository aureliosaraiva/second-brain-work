# **ð Observações**  

 out. 7, 2026

## **\<IA Factory Backoffice\> Plataforma de Agentes - Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [David Alves Pereira](mailto:david.pereira@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com)

Anexos [\<IA Factory Backoffice\> Plataforma de Agentes - Arquitetura](https://calendar.google.com/calendar/event?eid=MGwwbmRtZ3ZlbjZjNTRvaTVhZGVzMjRrazMgcm9kb2xmby5saW1hQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?usp=drive_web&tab=t.jac00nvnwbq) 

  
  

### **Resumo**

Revisão arquitetural discutindo automação e integração com riscos.  
  
**Contexto do autofim**  
Solução atual atinge 60% de análises sem intervenção humana com N8N.  
  
**Nova arquitetura proposta**  
Proposta de serviço intermediário esbarra em acoplamento para expansão.  
  
**Decisão tecnológica**  
Equipe concordou em desenvolver aplicação em TypeScript.

  
  

### **Decisões**

## **Alinhada**

  - **Alinhamento do desenho com time de risco** Ficou decidido que o time fará um alinhamento conjunto com o Edu e a equipe de risco para estruturar o desenho da solução.
  - **Reclassificação do serviço como motor de decisões** O serviço foi reclassificado conceitualmente de backoffice para uma ferramenta de política e motor de decisão conectado ao Decision Engine.
  - **Adoção do TypeScript na nova aplicação** O grupo alinhou o uso de TypeScript para o desenvolvimento da nova aplicação devido à imaturidade das soluções em Kotlin.

  
  

### **Próximas etapas**

  - \[Rodolfo Ferreira De Lima, Mateus Malvar\] Alinhar arquitetura: Agendar uma reunião com o time de Risco e o Edu para alinhar o desenho da arquitetura e as regras de decisão.
  - \[Rodolfo Ferreira De Lima, Mateus Malvar\] Reestruturar projeto: Reconstruir o projeto utilizando TypeScript e preparando-o para o LangGraph, mantendo a compatibilidade com o LangFlow atual para reaproveitar os agentes existentes.
  - \[The group\] Renomear serviço: Definir um novo nome para o serviço de automação que reflita sua função como motor de decisão de risco e política, desvinculando-o do termo Backoffice.
  - \[Rodolfo Ferreira De Lima, Mateus Malvar\] Definir contratos: Definir os contratos de entrada e saída do serviço de decisão em conformidade com as diretrizes do Decision Engine.

  
  

### **Detalhes**

  - **Contexto e Solução Atual de Autofim**: Rodolfo Ferreira De Lima apresentou o contexto do projeto de automação do fluxo de autofim discutido há cerca de quatro a cinco meses, destacando que a solução atual atinge uma média de 60% de análises sem intervenção humana. O serviço de backoffice core atua como servidor de Protocolo de Contexto de Modelo (MCP server) para agentes de inteligência artificial, utilizando a ferramenta low-code N8N para orquestração e gerenciamento de leads antes de passarem pelo CRM Bridge ([00:01:18](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.6igcc0ivci0f)).
  - **Desafios de Acoplamento para Expansão para Outras Unidades de Negócio**: Rodolfo Ferreira De Lima explicou que a estrutura atual está fortemente acoplada aos casos de autofim, o que dificulta a expansão para outras unidades de negócio, como o auto equity ([00:02:18](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.piuv32xpy2k7)). Para resolver esse problema, Rodolfo Ferreira De Lima propôs uma nova arquitetura com um serviço intermediário que recebe requisições via API, utiliza filas Simple Queue Service (SQS) internas por produto e workers específicos por unidade de negócio, comunicando-se com plataformas de modelos de linguagem grande (LLM) por meio de LangFlow e LiteLLM de forma síncrona, embora a comunicação síncrona possa gerar problemas de tempo limite (timeout) ([00:04:26](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.c5eqvy6bw8xi)).
  - **Debate Conceitual sobre Tarefas de Backoffice e Automação de Decisões**: Aurelio Saraiva questionou a nomenclatura e o conceito de tratar análises automatizadas de documentos — como comprovantes de residência — como "tarefas de backoffice", argumentando que constituem fluxos de automação de decisões e hubs de decisão, e não tarefas operacionais manuais ([00:09:04](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.56h42zahntex)). Rodolfo Ferreira De Lima concordou que o conceito original focava em atuar como um analista robô de formalização, mas alinhou que a nova visão busca reagir e integrar-se à esteira durante a análise, mantendo a tomada de decisão centralizada em vez de distribuída para as unidades de negócio ([00:11:53](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.rucmhn504e9v)).
  - **Integração com o Motor de Decisão (Decision Engine) e Alinhamento com Risco**: Mateus Malvar e Aurelio Saraiva debateram a sobreposição da proposta com o motor de decisão em desenvolvimento por Edu para substituir o Crivo, que abrangerá regras determinísticas e de inteligência artificial ([00:14:28](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.c524659hj0cy)). Aurelio Saraiva enfatizou que o novo serviço deve conectar-se obrigatoriamente ao Decision Engine e utilizar o mesmo identificador de correlação para garantir a rastreabilidade e a auditoria das políticas, evitando a criação de estruturas isoladas ([00:16:46](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.cpfqbtj9hfq)) ([00:21:50](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.fnzmhr3ziqim)). Mateus Malvar sugeriu uma conversa conjunta com o time de Risco e Fraude liderado por Edu para alinhar a construção da solução de forma colaborativa ([00:20:49](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.d9rcsz3gewwj)).
  - **Escolha de Linguagem e Tecnologia de Orquestração**: Rodolfo Ferreira De Lima mencionou a utilização inicial do LangFlow e avaliou o uso do LangGraph em Kotlin através de um fork da comunidade ([00:29:00](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.ak5fi4hbj0uf)). Aurelio Saraiva e Mateus Malvar argumentaram que as soluções em Kotlin para orquestração de LLMs são imaturas e que a equipe deve desenvolver a aplicação em TypeScript para garantir melhor suporte de mercado e facilitar transições futuras, concordando em manter o LangFlow apenas para o agente de endereço existente devido ao prazo ([00:30:12](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.5tch6d81joci)).
  - **Próximos Passos e Redesenho do Projeto**: Aurelio Saraiva e Mateus Malvar definiram os próximos passos, que consistem em reavaliar o escopo do projeto, alterar o nome comercial para afastar o termo "backoffice", e realizar uma reunião na próxima terça-feira com Edu e o time de risco para desenhar conjuntamente a arquitetura antes de iniciar o desenvolvimento em TypeScript ([00:32:58](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.j3z0h1bn2z7)) ([00:35:31](https://docs.google.com/document/d/14Pw7aHrwAa1ndL-9f-SnhsxnQoahpFQ6no4-bLogmWU/edit?ouid=108913238464406425154#heading=h.tjrf2fa24cx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QTCHjsUJDWeiWbhe9qL1DxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 7, 2026

## **\<IA Factory Backoffice\> Plataforma de Agentes - Arquitetura - Transcrição**

### **00:00:06**

  

**Rodolfo Ferreira De Lima:** Aí tô vendo vocês agora.

**Aurelio Saraiva:** Podemos

**Rodolfo Ferreira De Lima:** Podemos podemos. Beleza. Bom, eu posso começar a falar aqui aí qualquer coisa, Malvar, se você quiser ir complementando algum ponto, sem problema. Boa. Eh, então, Aurélio, tudo já? Tudo joia? Eh, bom, só para, a gente conversou um pouco, né, no slack ali, mas para te passar um contexto melhor do que que a gente tá fazendo aqui.

**Larissa Castioni:** Так.

**Rodolfo Ferreira De Lima:** Eh, eu não sei se você se recorda, mas há uns, acho que uns quase 5 meses atrás, 4ro meses, a gente teve um papo inicial também sobre a arquitetura do projeto ali que a gente estava construindo para automatizar o fluxo de autofim. Eh, nessa época a gente eh trocou ideia sobre alguns pontos, mas um dos pontos que você citou foi justamente eh como era um projeto ali inicial que a gente tinha muita coisa ali a aprender ainda, não focar tanto em arquitetura, focar mais na parte eh falando dos agentes ali em si, né, que eles eh nas possibilidades que eles poderiam ter.

  
  

### **00:01:18**

  

**Rodolfo Ferreira De Lima:** um contexto, eu não sei se eh o pessoal passou um contexto assim do time como um todo para você, mas a gente já eh em Altofim já tem uma solução que hoje a gente tá em média de 60% ali de eh de análise sem intervenção humana. O fluxo de autofim eh que foi o primeiro que a gente atacou, ele passava muito por reanálise, etc. ia e voltava pro consultor.

**Larissa Castioni:** Так.

**Rodolfo Ferreira De Lima:** Hoje a gente faz isso através de agente G, capturando um lead ali um momento antes dele ir pro para Zorro. até na aplicação que você construiu ali do CRM Bridge, eh, a gente lida com os os staps da LOA ali para,

**Larissa Castioni:** Ja.

**Rodolfo Ferreira De Lima:** enfim, seguir com a nossa decisão. Então a gente tem essa solução, né, que a gente construiu para Autofim, ela tem basicamente uma camada nossa que é serviço de abo office core, que ele dentre as responsabilidades dele, ele atua como MCP server ali, eh, disponibilizando ferramentas MCP pros agentes de ar.

  
  

### **00:02:18**

  

**Rodolfo Ferreira De Lima:** Ele atua também como uma camada entre agente e autofim. Então, depois que a gente passa pelas decisões ali, a gente toma uma ação, seja eh, aprovar, transbordar, recusar o ID, etc. E ele é orquestrado através de de um low code ali que é o N8N, né, que é a solução ali que optaram por seguir no começo ali do projeto. Então, esse é o que a gente tem hoje, né, certo? Eh, o que a gente tem hoje é um serviço que funciona, que é funcional e atende o caso, o case de autofim. Só que agora que a gente quer expandir, passar a olhar para outras BUUS, né? A gente se deparou ali quando começou osamentos com um cenário que na opinião ali da maior parte do time a gente tem um cenário muito acoplado. Esse serviço tá muito acoplado com cases de altofim. Então, algumas regras que deveriam estar em altofim estão aqui. Algumas coisas que pelo prazo, pelo tempo, eh, poderia ter sido feito de uma forma ali mais desacoplada, com um olhar diferente, foi feito aqui.

  
  

### **00:03:22**

  

**Rodolfo Ferreira De Lima:** Então, o escopo dele, a, o domínio de dados dele tá tudo muito associado com a estrutura de autofim. Agora que a gente tem de começar a olhar para outras BU e a próxima que a gente vai olhar é autoequity, a gente tava discutindo ali uma arquitetura que pudesse atender, no caso, eh, tanto a BU de auto equity quanto outras BUUS também que a gente no futuro ali pode colocar. E aí eu fiz uma paginazinha aqui de documentação. Claro que ela tá em progress ainda, porque muita coisa a gente tá discutindo, Malvar tá me ajudando bastante a levantar alguns pontos,

**Mateus Malvar:** Что?

**Rodolfo Ferreira De Lima:** que é basicamente um pouco do que a gente pensou na na estrutura aqui do desse novo serviço, né? Eu vou colocar um desenho bem simples que eu fiz, só para falar um pouco que eu acho que fica mais simples de de mostrar por aqui, tá? Eh, bom, a diferença, né, para esse novo serviço em específico que a gente pensou, que até você perguntou, né, esse ACOFC agents, etc., qual o escopo dele?

  
  

### **00:04:26**

  

**Rodolfo Ferreira De Lima:** Eh, o escopo dele a gente pensou basicamente como sendo um uma camada ali que vai atuar entre a BU, entre, no caso, a gente administrar toda a lógica de eh tanto comunicação com plataforma para obter as informações ali daquele fluxo. Por exemplo, vamos supor o primeiro case, né? Eh, uma coisa que a gente já faz em autofim, que a gente evoluiu bem legal, é, por exemplo, um agente que valida o comprovante de residência. Eh, esse agente que valida o comprovante de residência, ele faz algumas coisas, como ele dá um resultado ali, ele dá um índice de confiança, ele checa a metadada dos documentos, enfim, tem um funcionamento interno dele. Eh, hoje se a gente tentasse plugar auto equity com a gente que a gente tem autofim, a gente não conseguiria porque a gente fez as coisas meio que amarradas. Qual era a nossa a provocação e a ideia aqui, né? a gente ter uma estrutura que seria esse serviço, aonde a BU pode solicitar ali através de um API uma execução de um fluxo, não necessariamente um agente, mas eu vou chamar aqui de fluxo, aonde eu vou ter um SKS interno para enfilerar isso daqui e um SKS por produto, ou seja, a BU de Auto equity, nesse nesse exemplo, ela teria um SKS próprio, aonde a gente teria também eh dado que a gente tem um SKS por produto, a gente teria configurado um kind worker também B,

  
  

### **00:05:51**

  

**Rodolfo Ferreira De Lima:** então a gente teria configurações de infraestrutura específicas para BU. Então, Auto Equit, que tem um volume muito maior, teria uma configuração de infraestrutura muito maior também com queda para justamente no top no na fila SQS, a partir do legalar, enfim, e lidar com isso. Aí daqui em diante seria a gente se conectando com os agentes de LLM de a plataform. Hoje a gente a gente faz as chamadas ali paraos nossos agentes através do Lingflow, que no final vai lá pelo Light LM, etc. Eh, a gente tá em papos ali, em paralelos ali para verificar se teria possibilidade, porque hoje essa comunicação aqui ela é síncrona, né? Eh, um case que a gente notou que foi de certa forma um pouco problemático ali no em autofim, é que essa comunicação síncrona pro nosso tipo de agente, ela geralmente ela um pouco problemática, não sempre, né? Porque como nossos agentes lidam com documentos, leem documentos e eles podem fazer algumas ações que são um pouco mais demoradas, a gente vai esbarrar em algumas questões de timeout, etc, que são contornáveis.

  
  

### **00:06:57**

  

**Rodolfo Ferreira De Lima:** Mas a natureza dessa comunicação aqui entre a nossa camada e o light ll, eu vejo que idealmente era para ser assíncrona, mas e a plataforma tá trabalhando nisso agora. Então isso daqui seria meio que um eh um como seria um como é, mas não como gostaria de ser no momento, né? Então beleza, a gente tem a nossa camada que vai escalar por produto, como eu disse, vai se comunicar com Lengflow e com plataforma. E aí vamos supor, eh, me chamaram, a gente enfilerou, o work foi lá escutou, fez a lógica de chamar o LLM com as regras dos prompts definidos, etc. com esse retorno, ele vai postar em um tópico, não um retorno completo, né? Então, um retorno completo, eh, até porque um ponto que o Malvar trouxe que realmente era verdade, né? Se a gente eh tenta colocar todo o retorno de toda a gente aqui, isso ia ser bem ruim para pra manutenção a nível de esquema, né? Esquema do CAFC ali, a gente teria que ter algo bem genérico aqui que não seria o ideal pra evolução e etc.

  
  

### **00:07:59**

  

**Rodolfo Ferreira De Lima:** Então, a gente posta aqui só informações básicas em relação a sequela análise, porque os agentes no geral eles vão trabalhar com resultados, né? Então ele, o resultado vai ser entre algo similar ali ao que existe em 10, por exemplo, entre aprovado, negado, rejeitado, gzone, enfim, eh, algo desse tipo. E aí ele devolve essa resposta, o laudo, né, que ele tá chamando aqui nesse exemplo. Eh, esse laudo também vai ser consultável através de uma interface Rash aqui disponível

**Aurelio Saraiva:** Eu

**Rodolfo Ferreira De Lima:** pro pro produto. Então, quando for no começo do fluxo, né, quando a BU solicitar uma execução, ela vai, a gente vai devolver um IDde correlação, que esse ID de correlação, ele vai poder ser utilizado posteriormente para consultar ali aquele laudo, tá? Eh, até agora você tem alguma dúvida, alguma coisa? Não, falei bastante já.

**Mateus Malvar:** Eh,

**Rodolfo Ferreira De Lima:** Угуm.

**Aurelio Saraiva:** Ia.

**Mateus Malvar:** Yeah.

**Aurelio Saraiva:** Eh, eh, tá tá assim, tá claro para mim a a necessidade, tá?

  
  

### **00:09:04**

  

**Aurelio Saraiva:** Ou seja, a gente já tinha alinhado que a gente ia ter que fazer isso aí, tá? Eh, o ponto que eu gostaria de entrar um pouquinho mais é eh é a alguma algumas questões de de estrutura, sabe? O que que a gente vai fazer com essas aplicações aqui e como isso se conecta a long?

**Rodolfo Ferreira De Lima:** Угуm.

**Aurelio Saraiva:** Porque o o que que acontece, tá?

**Rodolfo Ferreira De Lima:** Угуm.

**Aurelio Saraiva:** Eh,

**Rodolfo Ferreira De Lima:** Угу.

**Aurelio Saraiva:** a essas decisões aqui nada mais é do que uma decisão assistida, sabe? É uma é uma análise dentro do longation, ou seja, eu tenho uma análise lá, ou seja, eh em vez de eu ter uma pessoa fazendo, eu vou ter uma uma uma pessoa, um agente, tá? E aí entra em algumas alguns conflitos aqui que a gente chama tudo de backoffice, ou seja, eh isso não é uma tarefa de backofice, tá? Eh, essa gestões, por exemplo, para analisar o documento de de endereço, não é uma tarefa de backofice,

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** ela é uma tarefa de backofice se eu tenho um ano fazendo numa interface, se ele se ele tá automatizado,

  
  

### **00:10:04**

  

**Rodolfo Ferreira De Lima:** Justo.

**Aurelio Saraiva:** não é um backoffice, sabe? Nada.

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** Ele é ele é apenas um fluxo de tipo uma automação de decisão, sabe?

**Rodolfo Ferreira De Lima:** Perfeito.

**Aurelio Saraiva:** Então, eh, essas coisas ela é é importante a gente tá muito bem alinhado, porque quando a gente chama de poner por e a backof, sabe?

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** eh para fazer análise de decisão de endereço, análise de decisão de um documento se é válido ou não, nada mais é do que eu tô falando de um hub de decisões aqui, sabe?

**Rodolfo Ferreira De Lima:** Perfeito.

**Aurelio Saraiva:** Isso influencia o design da arquitetura e influencia como a gente lida com com arquitetura, né? E aí isso também se conecta, por exemplo, com aí a gente tem que ver como que se conecta isso com a long, né? Com as estruturas, né?

**Rodolfo Ferreira De Lima:** Mhm.

**Aurelio Saraiva:** porque é um negócio que vai e volta aí delegar responsabilidade, tipo, o a gente não conseguiu resolver, ter que escalar isso para humano, né? Eh,

  
  

### **00:11:01**

  

**Rodolfo Ferreira De Lima:** Eh,

**Aurelio Saraiva:** e tudo mais, né? E aí, eh, é mais nesse ponto assim, cara, é antes da gente sair às vezes fazendo alguma coisa, talvez a gente tem que dar espaço aqui, tá? de tentar reorganizar o conceito do que que a gente tá chamando de tarefa de backof de agente, porque na minha visão não existe tarefa de backof de agente,

**Rodolfo Ferreira De Lima:** entendi.

**Aurelio Saraiva:** tá?

**Rodolfo Ferreira De Lima:** Tá. Eh, bom. Aí eu concordo com você. Talvez conceitualmente tenha ficado um pouco confuso em relação ao própria, por exemplo, a natureza do nome do time, né? E a Factory Backoffice. Eh,

**Aurelio Saraiva:** nasceu assim, no final ele nasceu para matar tarefas do backoffice, né,

**Rodolfo Ferreira De Lima:** perfeito.

**Aurelio Saraiva:** de, ou seja,

**Rodolfo Ferreira De Lima:** Assim,

**Aurelio Saraiva:** de pessoas, né,

**Rodolfo Ferreira De Lima:** assim,

**Aurelio Saraiva:** mas eu quando a gente comentar na na um pouquinho mais paraa frente,

**Rodolfo Ferreira De Lima:** eu até Uhum.

**Aurelio Saraiva:** né, eu acho que a gente dar o passo atrás e ver, p\*\*\*, será que eu tô eh tô usando as nomenclaturas corretas e os

  
  

### **00:11:53**

  

**Rodolfo Ferreira De Lima:** Aham.

**Aurelio Saraiva:** conceitos corretos também sobre que eu tô fazendo,

**Rodolfo Ferreira De Lima:** Ok.

**Aurelio Saraiva:** sabe? Eu não tô replicando uma tarefa da operação. Eu tô automatizando o processo, né?

**Rodolfo Ferreira De Lima:** Justo assim, eu até brinquei um pouco ali com até comentei isso com a Lari aqui do time, que no case de autofim, no caso, eh, o que a gente fez foi a nossa aplicação e a Becore é um analista de formalização eh robô, porque é literalmente a gente mapeou o que o analista de formalização faz e a gente atuou como analista de formalização, até chamando as próprias APIs do backoffice, que ele chamaria para aprovar uma proposta, negar uma proposta, etc. Eh, aqui a gente já tá indo justamente com essa abordagem diferente. Aqui a gente não quer, no caso, a gente quer ter um olhar mais eh visando plataforma ali e aí a gente não eh gostaria de se não gostaria de após ali a esteira, né? A gente gostaria de reagir à esteira durante a análise ali, que eu acho que foi um pouco do ponto que você colocou.

  
  

### **00:12:52**

  

**Rodolfo Ferreira De Lima:** Eh, então assim, o a visão aqui que eu tenho dessa dessa aplicação como um todo e aí o ponto que você tocou do nome é válido, mas é basicamente isso, você ser uma camada ali parte da decisão, certo? Você vai ser uma análise ali no exemplo de autoequity, eles vão chamar a gente, a gente vai entregar um output, esse output eles vão poder escolher se vão seguir ou não com ele, etc. No começo a gente vai colocar numa estrutura de shadow mode, etc. Mas é resumidamente isso, a gente vai ter esse essa estrutura que ela vai responder ali, eh, ela vai ter essa lógica de persistir, de lidar com a inteligência dentro dos agentes. E aí isso envolve tudo que tudo que o agente poderia escalar para ter,

**Aurelio Saraiva:** Eu

**Rodolfo Ferreira De Lima:** se ele vai ter uma hue, se ele vai, enfim, como é que ele vai lidar com memória, etc. Tudo isso vai ficar isolado ali e a gente vai disponibilizar esse retorno ali pro paraa BU que que optar por usar, né?

  
  

### **00:13:53**

  

**Rodolfo Ferreira De Lima:** Eh,

**Aurelio Saraiva:** só não deixaria o o a BU tomar a decisão, sabe? Eu acho que faz parte dessa desse componente tomar a decisão se é válido ou ou não válido, né?

**Rodolfo Ferreira De Lima:** sim, isso,

**Aurelio Saraiva:** Eh,

**Rodolfo Ferreira De Lima:** isso sim.

**Aurelio Saraiva:** isso eu acho que a gente tem que ir um pouco mais mais além,

**Rodolfo Ferreira De Lima:** A gente vai não,

**Aurelio Saraiva:** sabe? Essa decisão tem que tá centralizada e não distribuída para BU,

**Rodolfo Ferreira De Lima:** eu não.

**Aurelio Saraiva:** né?

**Rodolfo Ferreira De Lima:** Perfeito.

**Aurelio Saraiva:** Aí, aí cabe a gente calibrar,

**Rodolfo Ferreira De Lima:** Eu digo assim.

**Aurelio Saraiva:** por exemplo, com a junto com a BU, né? O que que ela considera? Olha, eu tenho 70% de probabilidade de endereço aqui.

**Rodolfo Ferreira De Lima:** Aham.

**Aurelio Saraiva:** Eu considero ela como vaza, mas assim, eu já dou o parecer que tá aprovado, né?

**Rodolfo Ferreira De Lima:** Isso. Eu eu quis dizer isso também.

**Aurelio Saraiva:** CR, digamos,

**Rodolfo Ferreira De Lima:** Talvez eu tenha

  
  

### **00:14:28**

  

**Mateus Malvar:** tá consumindo, tá,

**Aurelio Saraiva:** só tá só martelando o resultado. Exato. É, isso daqui basicamente é

**Mateus Malvar:** vamos dizer que um concorrente do crio, mas é algo muito similar, mas baseado em agentes assim. Eh, inclusive uma parte das discussões que a gente teve é, pô, eh, a gente parte dessa arquitetura é muito parecido com Decision engine. Eh, por quê? que a gente solicita ali algo que é um um retorno, eh, tá aqui não tá que a gente tá trato ali.

**Rodolfo Ferreira De Lima:** M.

**Mateus Malvar:** e por conta do crio e tudo mais. E aí foi um ponto de discussão se a gente utiliza parte dessa arquitetura. Acabou que a gente optou por não. Eh, e aí até voltando ao seu ponto sobre nomenclatura, então provavelmente alterar esse nome, né? E a backofice ag talvez não faça sentido. É. E e aí,

**Aurelio Saraiva:** né? Eh, tem outra outra outro ponto também, sabe? Eh, no final a solução aqui, tá? Ela tá se chocando com outras coisas que estão sendo feitas também, tá?

  
  

### **00:15:32**

  

**Aurelio Saraiva:** Eh, tem uma, você falar decis em Gine aí, né? Mas assim, tem uma outra solução que a gente tá olhando para ela ser um camp de decisão, tá? Quem tá tocando é o Edu, que é um realmente substituto do do CVO. Uhum. Ele vai ter tanto regras determinísticas como regras de Aí quando aí

**Mateus Malvar:** M.

**Aurelio Saraiva:** quando eu olho esse ponto aqui, né, no final do dia, eh, é a mesma coisa. Sabe, eu tenho um input que é informação de endereço, eu tenho uma tomada de decisão e eu tenho um resultado. E isso passa tudo via via decisão, verdade. Aí lá dentro ele bca, por exemplo, se ele vai chamar o cri, você vai chamar o essa esse eh a gente meio que especifica, sabe?

**Rodolfo Ferreira De Lima:** A engine do de.

**Aurelio Saraiva:** Então isso me parece que a gente tá falando do mesmo serviço, tá? eh da mesma estrutura, sabe, de de decisão. E tecnicamente essa essa esse serviço aqui, tá, se a gente não tivesse o time de backofice hoje de afector, eh isso ficaria sobre sobre a respeto,

  
  

### **00:16:46**

  

**Mateus Malvar:** M.

**Aurelio Saraiva:** né? Ou seja, no final faz parte tudo da plataforma de decision engine. Então isso precisa estar muito bem conectado. Então eu acho que eh eh isso nada mais é do que eh uma parte do do da solução que o Edu tá fazendo lá. Ele começou a parte terminística, mas ele ia começar depois a parte de de uso de A para tomar tomar decisão, que para mim é só uma decisão a mais ali, né? E eu acho que talvez a gente deveria casar essa essas frente aqui e não criar uma solução à parte, tá? E não só isso. Eh, o resultado das decisões sempre compro desse desse Jandini também assim,

**Mateus Malvar:** M.

**Aurelio Saraiva:** sabe? Vocês estão comentando ali, por exemplo, que o serviço ele vai ter um post para salvar as decisões e tudo mais,

**Mateus Malvar:** Так.

**Aurelio Saraiva:** só que eh provavelmente o resultado dessas decisidões deveria estar no decisão de que é por todas as políticas, né, o usando a mesma chave de identificação de políticas, né, para poder amarrar todo o processo.

  
  

### **00:17:51**

  

**Aurelio Saraiva:** Eh, eu acho que a gente precisa amarrar essa ponta aqui antes da gente fazer um novo serviço,

**Rodolfo Ferreira De Lima:** Угуm.

**Aurelio Saraiva:** né? Esse a gente não tá replicando o que o time de decision lá, porque pensa o seguinte, se ele não tivesse o time de afect de backofice, cara, esse serviço seria dos copo deles. Então, e esse time não vaiar muito tempo, não querendo desmchar o time, tá? Mas assim, eh eh o contexto ele foi criado pra gente acelerar, mas depois ele dissolve e ele vai pro contexto que é que é que a do do desse processo e o contexto que a é é risco, né? E assim como, por exemplo, se eu não tiver eh por que que eu tenho uma tarefa de backofice aqui? Porque eu não tenho uma política do crio. Se eu tivesse a política do crio, eu não teria a tarefa de backofice manual, né? Então, se eu tô automatizando a TCE manual com uma uma regra de inteligência, isso é uma decisão de risco. Eh, é que

**Mateus Malvar:** de contribuição.

  
  

### **00:18:49**

  

**Mateus Malvar:** É que hoje na factory de backofice existem algumas coisas que o crime não consegue eh abarcar, por exemplo, análise de documento. Então, hoje a nossa política eh o time de risco, ele prevê que que a gente precisa fazer análise de documento, análise, eh, análise de comprov de endereço. Então, quanto enquanto a gente não tiver essas flexibilização com a gente para fazer esse tipo de

**Aurelio Saraiva:** a gente precisa atuar de análise.

**Mateus Malvar:** trabalho do mental, principalmente,

**Aurelio Saraiva:** Não, não, tá certo, sabe? Tá certo? Assim, eh, o cri não vai resolver esse ponto para vocês, mas a questão é, eu só tô fazendo isso porque o crime não resolve. Sim. Sabe? Então, se só que quem que é responsável por pela decisão de risco de cada análise dessa aí eh que ele tinha, sabe? Então, eh, quem vai decidir se acurarse do as regras que vocês estão analisando para dizer se um documento é válido ou não, vem da onde? daquele time eles que vão dizer para vocês se as regras que vocês estão aplicando eh são aceitas um time de fraude ou não.

  
  

### **00:19:46**

  

**Aurelio Saraiva:** Até flexibilizações.

**Mateus Malvar:** que eles querem fazer, precisa falar com a gente fazer

**Aurelio Saraiva:** Eh, então nada mais é do que eu tenho o crivo, né? E eu tenho uma peça do lado aqui que é LLM tomando uma decisão, já que o cri não consegue resolver outras coisas. Então eu delego uma parte do fluxo preto, acaba sendo do do escopo de de risco essa essa solução, né? E não necessariamente uma tarefa de backup, né? Que eu poderia usar ela para qualquer coisa. Uhum. Eu poderia botar aqui uma decisão aleatória ali de qual que é a propensão pro cliente pagar a próxima parcela. Poderia ser uma decisão. Se é um fraudador. Poderia ser um fraudador, sabe? Então assim, dá para estender para mais coisas que além de chamar teia fcos, né? É, e tem um ponto que Eh

**Mateus Malvar:** em relação aos laudos, assim, eh, justamente para a gente conseguir fazer a validação do fluxo de, por exemplo, de autoecity e validar também, não só a nossa performance e a curácia, assim, mas paraa auditoria também vai ser necessário.

  
  

### **00:20:49**

  

**Mateus Malvar:** pro time, igual o Crio tem o o relatório lá. a gente vai precisar disso e aí corrobora ainda mais com esse cenário de tá acho que

**Aurelio Saraiva:** Olha

**Mateus Malvar:** é fim risk hoje. Ris, né? Então, e aí tô vendo que sugestão a gente conversar com o time de F Risk para ver como que a gente faz isso em quatro mãos, né? Isso, cara. Eh,

**Aurelio Saraiva:** aqui. Quanto foi do volta,

**Mateus Malvar:** deixa eu dar uma terça,

**Aurelio Saraiva:** cara? Eh, 13 segunda.

**Mateus Malvar:** quer dizer,

**Rodolfo Ferreira De Lima:** Era só o Edu que tava tocando essa iniciativa ou tem mais alguém que

**Mateus Malvar:** é terça agora.

**Rodolfo Ferreira De Lima:** talvez tenha contexto?

**Aurelio Saraiva:** Eh, cara, ele seria a pessoa melhor para para olhar para falar com ele, sabe?

**Rodolfo Ferreira De Lima:** Entendi. Угуm.

**Aurelio Saraiva:** Porque, ó, ele volta a já na semana que vem.

**Mateus Malvar:** Ele volta aí

**Aurelio Saraiva:** Uhum. Tá. Eh, e cara, assim, dá para dá para puxar o papo com o time de ali de risco.

  
  

### **00:21:50**

  

**Aurelio Saraiva:** Eu vejo certinho quem que tava mais próximo com ele nessa frente aqui, tá? Mas eu acho que assim, as coisas tem que conectar com com o DC Gine também, tá? Porque, por exemplo,

**Mateus Malvar:** Oh.

**Aurelio Saraiva:** esse ID de identificação da decisão não é o ID que você criar novo,

**Rodolfo Ferreira De Lima:** M.

**Aurelio Saraiva:** é o ID da decisão DC Gendini que vai criar uma um ID, ele é o único, né? Então, quando eu quero tomar uma eh consultar uma decisão, eu vou consultar num lugar só,

**Rodolfo Ferreira De Lima:** Угу.

**Aurelio Saraiva:** independente se ela é crivo, ou outro outro local, né? Porque ali é a fonte de auditoria, né? Então, se a gente tirasse o crio, né? Por mais que ele gere aquele relatório, a decisão do crio tá no no deciso sabe? Independente do crivo. Uhum. Né? Tá. Eh, o Zagueto que tá tocando.

**Mateus Malvar:** is né? É,

**Rodolfo Ferreira De Lima:** Gabriel Zagueto.

**Mateus Malvar:** além do do Eduxa pergunta aqui

  
  

### **00:22:50**

  

**Rodolfo Ferreira De Lima:** E não sei se tu tem esse esse contexto também, mas o eu não sei se isso tava mais ainda numa etapa de planejamento. ou será algo que o Edu já tava olhando já em desenvolvimento? Até para as vezes dar uma olhada no repositório para ver se porque a gente fez uns tradeoffs ali em relação a se acoplar com 10 da forma como tá hoje, né? Não possíveis modificações ali que já foram feitas.

**Aurelio Saraiva:** Só deixa eu pegar aqui o reposório para você.

**Rodolfo Ferreira De Lima:** É, eu tenho o repositório aqui também.

**Aurelio Saraiva:** Oi, mas tava funcional, tá? Inclusive a gente vai eh vai implementar ele todo em collection agora.

**Rodolfo Ferreira De Lima:** Entendi.

**Aurelio Saraiva:** esse fazendo ali,

**Mateus Malvar:** Isso aqui tava

**Aurelio Saraiva:** né? Deixa eu ver se esse aqui acho que é H.

**Mateus Malvar:** aqui.

**Rodolfo Ferreira De Lima:** Esse

**Aurelio Saraiva:** esse serviço aí que eu te mandei. Aí, tá,

**Rodolfo Ferreira De Lima:** daqui, né?

**Mateus Malvar:** É como como eu disse

**Rodolfo Ferreira De Lima:** Угу.

  
  

### **00:24:33**

  

**Aurelio Saraiva:** sabe? Eh, ele tinha feito essa aqui. Pode ser que seja um serviço eh paralelo, tá? Eh, por decisão ali assim, tá? Mas é assim, independente, eu acho que alguma algumas coisas que a gente precisa eh fechar aqui, tá? Primeiro, eh, não é um serviço de backoffice, é um serviço de decisão, tá? E aí independente, né? Ou seja,

**Rodolfo Ferreira De Lima:** Ага.

**Aurelio Saraiva:** a gente tá chamando de backofice por causa do contexto, né? Ah, tem que passar por decisão, decision, né? Como se fosse uma solução do crio. Uhum. Né? Ou seja, o laudo, né? Todo todo o relatório, ele tá dentro de com o mesmo tipo de ID, né? Como se fosse uma decisão que o resultado pudesse ser constado pelo crifo e vice-versa também, sabe? a gente pudesse consultar resultado do crio para enriquecer dados para ele ali. Eh, e aí é eh e e pensar nesse serviço como se fosse, cara, eh, eu vou delegar isso aqui para Fí depois, é, cara, é contexto de vocês isso.

  
  

### **00:25:36**

  

**Aurelio Saraiva:** Perfeito. Sabe como motor de o motor de decisão baseado em LLM, né?

**Rodolfo Ferreira De Lima:** Ah.

**Aurelio Saraiva:** Pode ser um serviço à parte, tá? Provavelmente, tá? Não tô dizendo que descartando essa possibilidade aqui, tá? Mas eh eu só queria garantir que a gente tá colocando isso no contexto certo.

**Rodolfo Ferreira De Lima:** Sì.

**Aurelio Saraiva:** Entendi. Eh, posso tirar?

**Mateus Malvar:** Qual que Eh,

**Aurelio Saraiva:** é

**Mateus Malvar:** hoje o time lá do CL basicamente tá pegando os fornecedores, né? a gente peg informações fornecedores sobre informações do cliente e do veículo.

**Aurelio Saraiva:** e a gente toma decisões basead baseadas nele eh,

**Mateus Malvar:** Eh, se porventura assim no futuro a gente deixasse de usar

**Aurelio Saraiva:** crio como tomador de decisão e a gente consumisse

**Mateus Malvar:** os fornecedores, por exemplo, dentro de casa fizesse o cribo como se fosse nosso, porque a gente usa a transúion, né, no criboções

**Aurelio Saraiva:** para pegar as informações e tomar decisão. Mas se a gente acessasse, por exemplo, a infocável pegar

**Mateus Malvar:** e tomasse as decisões a partir do convencedor.

  
  

### **00:26:38**

  

**Mateus Malvar:** Aí essa não ficaria ficaria ainda nesse acoplamento de decision. Sim.

**Aurelio Saraiva:** eh ficaria ali ainda. Eh, talvez não ficaria, por exemplo, com a gente não hoje a gente usa o criface para chegar até a serada. Sim. Tá. Eh, quer que a gente contrate uma outra ferramenta para ser um hub, porque às vezes não vale a pena ficar se integrando com um monte de fornecedor, mas eh ainda assim estaria por ali porque o resultado da do Serasa fica salvo salvo dentro de end. Então que eu posso eu posso consultar essa informação. Então independente da da onde tá sendo consultado, né, dar daria centralizado ali ainda pra gente ter rastreabilidade de tudo que tá sendo consultado. Então em tese é responsável por tomada de decisão e coleta de dados externos, né? Não só externo, né? O interno também para tomar de decisão, né? Sabe que o nosso serviço é uma tomada de decisão, né? É, na verdade é uma política. É exato. É uma ferramenta de política.

  
  

### **00:27:46**

  

**Aurelio Saraiva:** Às vezes se tivesse acalculado nesse

**Mateus Malvar:** Por exemplo, no if, se passar prova é Vamos ver se

**Rodolfo Ferreira De Lima:** Boa.

**Aurelio Saraiva:** e aí isso sempre fica algum da hora que a gente tá desenhando isso aqui, porque no final do dia eu os produtos eles consomem os eventos de decisine para poder saber se foi aprovado ou não aprovado, que é algo natural dentro do processo deles. Nada mais é do que mais algum alguém consumindo, né, usando a mesma estrutura. Ou seja, não é mais um evento para tipo de produto consumir, sabe? Ou seja, tá tudo dentro do mesmo pacote. A única diferença é quem tomou aquela decisão foi o crio, foi o o agente, né?

**Rodolfo Ferreira De Lima:** Boa. Perfeito. Eh,

**Aurelio Saraiva:** Tá.

**Rodolfo Ferreira De Lima:** não.

**Aurelio Saraiva:** E aí só só uma outro ponto Ordolf aí é eh aí

**Rodolfo Ferreira De Lima:** Aham.

**Aurelio Saraiva:** é uma dúvida. a gente considerou ali a o graph e não do L flow nessa nessa estrutura e considerou

**Rodolfo Ferreira De Lima:** Sim. Eh,

  
  

### **00:29:00**

  

**Aurelio Saraiva:** Поку.

**Rodolfo Ferreira De Lima:** não, a gente considerou usar sim, eh, a gente só não considerou a usar no primeiro momento, no primeiro agente específico de endereço, só por conta, mas talvez depois conversando ali com o time, a gente conversou com Chicali e viu que tinha uma skill para migrar, mas era só por conta de da complexidade que foi envolvido o primeiro agente ali de

**Aurelio Saraiva:** Угу.

**Rodolfo Ferreira De Lima:** endereço e que seria mais simples em questão de é reutilizar aquela estrutura toda que já tá lá, porque hoje o agente de comprovante de é de endereço ali, ele basicamente ele ele faz bastante coisas, né? Mas ele também checa a aderência se parece com uma referência genuína e ele vai no S3 para isso. Enfim, tem toda uma lógica ela eh já complexa dentro. a gente pensou só em reaproveitar ela, por isso o Lang Flow nesse primeiro momento, mas eu fiz um compar comparativo dos tradeoffs de aí não, eh, eu não sei se foi um pouco de divergente da DR, né? Porque o LG graph em si, ele é construído para Typescript mais JavaScript, né?

  
  

### **00:30:12**

  

**Rodolfo Ferreira De Lima:** Mais outro mais Python, se eu não me engano, né? Um ou outro. E aí tem um fork da comunidade que é o LG graph for para usar numa aplicação Cotlin, né? Aí a gente tava só vendo se valia a pena. Eh, mas assim, idealmente sim, né? Porque a gente pode até ter um controle maior sobre o processo, era mais questão de reuso para esse primeiro agente, o prazo que a gente tinha. Era só isso mesmo.

**Mateus Malvar:** Так.

**Aurelio Saraiva:** Não, tranquilo. É porque assim, se se a gente pensar em evoluir depois para eh expandir em ff aqui, né,

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** é melhor que a gente comece a aplicação com com node, né, e não com cotlin, porque a solução de linguaf para para cotlin,

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** por mais que tem outras soluções no mercado,

**Rodolfo Ferreira De Lima:** Угуm.

**Aurelio Saraiva:** elas são muito imaturas ainda, assim, cara, comparado ao universo eh Python e e Typescrips.

  
  

### **00:31:03**

  

**Aurelio Saraiva:** Então, Python tá eh tá fora do nosso da da steack, só o time de data, né? Eh, então sobrou Typescript aí para com ferramenta, né? Então, eh eh eu consideraria a gente já fazer isso em Typesc, porque senão depois a gente vai ter que reescrever essa aplicação, se a gente quiser usar eh fazer algumas coisas Typescript aí, né? E assim, inicialmente dá para fazer ela chamando o L flow, no caso do endereço ali, porque já tá pronto, né? Tem todo o processo ali. Mas eh seria bom a gente já estruturar a aplicação já para suportar eh que outro

**Rodolfo Ferreira De Lima:** Concordo.

**Aurelio Saraiva:** time venha, né, e coloque uma outro tipo de decisão baseado no L graph, né, eh,

**Rodolfo Ferreira De Lima:** Perfeito.

**Aurelio Saraiva:** dentro do Acho que vai ser mais fácil pra gente fazer uma transição no futuro do que eh fazer em cluting aqui, tá? Eh, as soluções do mercado não tão muito boas para para cot eh com orquestração de LLM, sabe?

**Rodolfo Ferreira De Lima:** Mhm.

**Aurelio Saraiva:** Até o mesmo parece que

  
  

### **00:32:06**

  

**Mateus Malvar:** perde um pouco utilizando cot eh perde um pouquinho de performance utilizando cotlin ao invés de TPScript. É, e o um dos ganhos que a gente viu era teria ser performance. O nosso caso mesmo, a gente não tem tanto ganho assim, visto que a decisão demora. Então, por isso manter também. Uhum.

**Rodolfo Ferreira De Lima:** É assim, eu concordo. Eu não vejo problema nenhum e usar Typescript também. Eh, faz sentido o seu ponto. Eu só acho que agora e tendo tudo falado, né, a gente tem só sentar de novo e reavaliar o que que a gente vai exatamente construir,

**Mateus Malvar:** s\*\*\*.

**Rodolfo Ferreira De Lima:** né, o que já tá construído aqui nessa nesse momento aqui, o que que a gente pode se plugar pra necessidade do que que a gente tente construir e como a gente se pluga nessa solução já existente aqui que o Edu tava trabalhando, né? Aí,

**Aurelio Saraiva:** É,

**Rodolfo Ferreira De Lima:** eu acho que

**Aurelio Saraiva:** eh, eu só ponto, tá?

  
  

### **00:32:58**

  

**Aurelio Saraiva:** É assim, eu Eu falei de de usar, mas não necessariamente significa o mesmo serviço aqui, tá? Pode ser que seja um serviço novo paralelo aqui, tá? Pode ser tipo,

**Rodolfo Ferreira De Lima:** Só que tente conversar com Decis Engin. É isso que

**Aurelio Saraiva:** pode ser o eh eh sei lá, um agit decision, sei lá, qualquer coisa que aqui,

**Rodolfo Ferreira De Lima:** Aham.

**Aurelio Saraiva:** sabe? Mas o mais importante é que isso aqui ele se conecte com decision engine, né? e que vocês não criam uma nova interface de ID, de correlação, uma nova novos eventos para para estrutura,

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** eh, para comunicar os produtos, né? Eh, e que não trate isso como uma ferramenta de backofice, né? Que trate isso como uma ferramenta de política,

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** né, para tomar alguma decisão, né? Eu acho que esse é os pontos, tá?

**Rodolfo Ferreira De Lima:** Não, acho que faz todo sentido. Perfeito.

**Mateus Malvar:** registrando aqui. estrando aqui o repositório é para determinístico do Edu.

  
  

### **00:33:51**

  

**Mateus Malvar:** Então, realmente vai ser um segundo eh pra gente, né? Tipo,

**Rodolfo Ferreira De Lima:** Seria um forte.

**Mateus Malvar:** a gente

**Aurelio Saraiva:** Não,

**Rodolfo Ferreira De Lima:** Seria um forque desse daqui,

**Aurelio Saraiva:** aqui mesmo falando no Determin Ring

**Rodolfo Ferreira De Lima:** só que é,

**Mateus Malvar:** então então deve ser exting alguma coisa.

**Rodolfo Ferreira De Lima:** ele coloca aqui, ó,

**Mateus Malvar:** É,

**Rodolfo Ferreira De Lima:** zero ll,

**Mateus Malvar:** então ele já tinha defão,

**Rodolfo Ferreira De Lima:** né?

**Aurelio Saraiva:** é deve ser o C.

**Rodolfo Ferreira De Lima:** Ele já colocou aqui, ó,

**Mateus Malvar:** tá?

**Rodolfo Ferreira De Lima:** zero ll at run time.

**Aurelio Saraiva:** fica com vocês aí,

**Rodolfo Ferreira De Lima:** Mas é,

**Aurelio Saraiva:** pensar no nome diferente e como se contar agora com desse join aí, tá?

**Rodolfo Ferreira De Lima:** se ele colocou isso daqui de

**Aurelio Saraiva:** E vou dar um de tarefa de backofice para uma decisão baseada em agente, né? É,

**Rodolfo Ferreira De Lima:** Aham.

**Aurelio Saraiva:** ainda assim a gente vai ter um problema.

**Mateus Malvar:** Porque assim, vai ser aqui é completamente agnóstico, né?

  
  

### **00:34:28**

  

**Mateus Malvar:** Eh, ô, ô, Rot, tem como você colocar no seu desenho lá, por favor?

**Rodolfo Ferreira De Lima:** Aha.

**Mateus Malvar:** Que aí a gente tem um ponto de, sei lá, vou querer rodar a decisão de de vistoria. As decisões de vistoria para autoe equity podem ser diferentes entre autoecity e autofim, por exemplo. Ah, tudo bem, tá? E aí, ponto de dúvida até então em questão de desenho, porque se a gente vai colocar ponto de decisão, meio que a gente vai trocar essa caixinha aqui, ó, pelo menos essa que vai conectar mais próximo para colocar as configurações ou o que que é a regra, porque isso vai ter que meio que tá chumbado. Igual hoje é no crio, tipo, tem a política de decisão de autoecute. Isso não.

**Aurelio Saraiva:** é separado,

**Mateus Malvar:** Eh,

**Aurelio Saraiva:** sabe? Não é? Eh, depend da situação, dá para até usar a mesma política para cada tipo ali, mas é, no geral acho que vai ser política diferente pr para cada

**Mateus Malvar:** carrego.

**Aurelio Saraiva:** produto de auto e outro com L flow de home,

  
  

### **00:35:31**

  

**Mateus Malvar:** Então pode ser um eh pode ter um len flor

**Aurelio Saraiva:** entendi. Vamos supor,

**Mateus Malvar:** Ja.

**Aurelio Saraiva:** tá? Apesar de que eu prefiro que se a gente for fazer o de home, a gente já vai pro LF,

**Rodolfo Ferreira De Lima:** Eh

**Aurelio Saraiva:** porque código fácil de até pedir para ele ali me ajudar a escrever as políticas e o workflow, né, do que no L Flow, né? Entendi.

**Mateus Malvar:** M.

**Rodolfo Ferreira De Lima:** Boa. É de volta pra plancheta, então. Mas boa, ficou claro?

**Mateus Malvar:** É mais do que voltar para é é alinhar,

**Rodolfo Ferreira De Lima:** Pode falar. Desculpa, mano.

**Mateus Malvar:** né, com Opa, voltou. Mais do que voltar e redesenhar, acho que é ter um papo com um time de risco ali, o risk, o Edu, no caso, né? E e já e fazer um desenho meio que com ele assim,

**Rodolfo Ferreira De Lima:** Sim.

**Mateus Malvar:** porque ele já meio que idealizou esse esse fluxo. Então, é mais interessante,

  
  

### **00:36:34**

  

**Rodolfo Ferreira De Lima:** Угуm.

**Mateus Malvar:** ao invés da gente sentar e já desenhar, a gente talvez e já ir pra decisão lá do Ling Flow, se a gente não quiser perder tempo. Uhum. Eh, e aí a gente coloca as regras, deixa isolado ali, porque no final do dia é ali que vai tomar decisão e aí a gente não perde esse tempo, sabe? E aí quando ele voltar a gente alinha e consegue ser um pouco mais ágil aí até na no desenho. É,

**Aurelio Saraiva:** adant,

**Mateus Malvar:** se quiser

**Aurelio Saraiva:** você pode pensar no nome diferente pro projeto, tá? Eh, reconstruir ele já em script, já pensando em Low, tá? Eh, claro, reaproveitando caso o que você já fizer no Link Flow ali para não ter que refazer todo o agente de vocês, mas já deixar o o projeto já preparado já para suportar outros aí, né? Uhum. E aí enquanto vocês estão desenhando esse ponto aqui,

**Rodolfo Ferreira De Lima:** Ja.

**Aurelio Saraiva:** né? Eh, aí na semana que vem você já limpa ele já tipo contrata o decisend outros detalhes de funcionamento, que que precisa, o que que não precisa, né?

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** Para eh para definir os contratos de de entrada e saída, né?

**Rodolfo Ferreira De Lima:** Uhum.

**Aurelio Saraiva:** Isso.

**Rodolfo Ferreira De Lima:** Beleza. Perfeito. Boa. Fechou.

**Aurelio Saraiva:** Valeu,

**Rodolfo Ferreira De Lima:** Então,

**Aurelio Saraiva:** gente.

**Rodolfo Ferreira De Lima:** obrigado, Aurélio. Valeu, pessoal.

**Aurelio Saraiva:** Valeu aí,

**Rodolfo Ferreira De Lima:** Boa tarde,

**Aurelio Saraiva:** gente.

**Mateus Malvar:** Não tem mais filme de calça.

  
  

### **A transcrição foi encerrada após 00:38:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr