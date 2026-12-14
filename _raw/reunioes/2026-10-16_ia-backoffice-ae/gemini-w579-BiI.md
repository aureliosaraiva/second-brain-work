# **ð Observações**  

 out. 16, 2026

## **IA Backoffice \<\> AE**

convidado [David Alves Pereira](mailto:david.pereira@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Larissa Castioni](mailto:larissa.castioni@creditas.com)

Anexos [IA Backoffice \<\> AE](https://calendar.google.com/calendar/event?eid=NDU0NXJvc3BvZDM4bm0wcm9wbXIzZ3ZjcG0gbWF0ZXVzLm1hbHZhckBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?usp=drive_web&tab=t.e5e1nchj3nv6) 

  
  

### **Resumo**

Avaliação de backoffice com inteligência artificial e contratos claros para novembro  
  
**Aplicação agnóstica e IA**  
Avaliação de processos manuais inescaláveis motivou criação de aplicação agnóstica. Proposta de automação com inteligência artificial para substituir tarefas de backoffice.  
  
**Discussão de determinismo técnico**  
Debate sobre determinismo de regras versus não determinismo de inteligência artificial. Solução buscará estabelecer contratos claros de retorno com a unidade de negócio.  
  
**Implementação em shadow mode**  
Alinhamento de prazos para novembro e testes iniciais em shadow mode. Estruturação do escopo para apresentação e validação técnica.

  
  

### **Decisões**

## **Alinhada**

  - **Adotar modo sombra para testes iniciais** A equipe implementará o modo sombra (shadow mode) chamando a aplicação da IA em paralelo para coleta de dados e treinamento dos agentes.

  
  

### **Próximas etapas**

  - \[Mateus Malvar, Renan\] Agendar reunião: Agendar reunião com Aurélio para definir a arquitetura da solução de inteligência artificial. Avaliar se a integração seguirá o modelo de fluxo automático ou de backoffice.
  - \[Mateus Malvar, Renan\] Enviar resumo: Encaminhar o resumo da discussão técnica realizada durante esta reunião para Aurélio. Facilitar a análise de Aurélio sobre o caminho arquitetural para a implementação da inteligência artificial.
  - \[Marcelo Rodrigues (Marcelinho)\] Mapear Escopo: Documentar como a implementação de modo shadow será realizada para permitir testes iniciais.

  
  

### **Detalhes**

**Contextualização e Problemas da Aplicação de Backoffice**: Mateus Malvar iniciou a discussão explicando que a equipe está avaliando o processo da aplicação de backoffice, onde leads eram tratados manualmente por pessoas antes de retornar, aprovar ou transbordar. Mateus Malvar destacou que essa abordagem atual fora da BU não é escalável e exigiria recriar a lógica para cada unidade de negócio, como alta, home ou benefícios ([00:01:07](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.blisbw3e7ovy)). A ideia central discutida foi criar uma aplicação agnóstica avaliadora que processa o lead e retorna o parecer à BU, evitando o acoplamento excessivo com regras de negócio específicas da plataforma CRM Bridge ([00:02:18](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.sd0begc3m9gk)).

-----

**Proposta de Validação Automática com Inteligência Artificial**: Renan Santos apresentou uma visão alternativa onde a inteligência artificial atenderia diretamente às tarefas de backoffice no lugar de analistas humanos, marcando o responsável, aprovando, rejeitando ou definindo motivos de pendência ([00:04:37](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.kgmqpfp6lwyr)). Posteriormente, essa abordagem evoluiu para uma etapa adicional automática de validação por inteligência artificial, posicionada logo após a validação externa de fornecedores como Trust para renda e residência ([00:06:33](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.lyh1v48pdnv8)). Nesta estrutura, caso a inteligência artificial não gere uma zona cinzenta ("Grayzone"), a proposta permitiria aprovar ou pendenciar automaticamente sem passar por uma mesa de análise humana ([00:08:33](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.cvk2rwv7dbsn)).

-----

**Discussão sobre Determinismo e Decisões Assistidas**: Marcelo Rodrigues (Marcelinho) argumentou que validações automáticas tradicionais costumam ser determinísticas baseadas em regras de crivo, enquanto a inteligência artificial introduz não determinismo e atua como automatização de tarefas humanas de backoffice ([00:13:15](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.c972ix1an4kb)). Renan Santos ponderou que, para análise de documentos como renda e residência, a inteligência artificial de análise documental entrega resultados padronizados, diferindo de modelos conversacionais abertos de linguagem ([00:16:53](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.emagex1m9qug)). Marcelo Rodrigues (Marcelinho) esclareceu a distinção técnica, afirmando que a presença de modelos de linguagem e aprendizado em inteligência artificial impede o determinismo absoluto de regras do tipo if-else ([00:17:41](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.z1xbru2f1n7y)), ao que Rodolfo Ferreira De Lima e David Alves Pereira acrescentaram que a solução busca estabelecer contratos claros de retorno, aproximando-se inicialmente de um validador de documentos e regras negociais ([00:18:26](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.9mlh7hvha913)) ([00:22:22](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.la8us055u7xx)).

-----

**Mudança de Paradigma e Necessidade de Integração com a BU**: David Alves Pereira explicou que ocorreu uma mudança de paradigma na equipe, pois a inteligência artificial busca atuar como validadora e devolver à BU a decisão final (aprovado, reprovado, pendenciado) junto com os campos que devem ser alterados, permitindo que a BU decida se aplica as alterações ou encaminha para análise humana. Mateus Malvar complementou que o processo abrangerá quatro etapas sucessivas: residência, renda, vistoria e formalização, sendo estruturado para abranger todas elas ([00:22:22](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.la8us055u7xx)) ([00:30:27](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.jaswvmsndoc0)).

-----

**Restrições de Prazo, Custos e Consulta ao Aurélio**: A equipe debateu o fator tempo, estabelecendo a expectativa de colocar a solução em funcionamento até novembro ([00:31:25](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.e94o4z6svtfd)). Renan Santos sugeriu consultar Aurélio para obter um direcionamento definitivo sobre a orquestração e o modelo de arquitetura ideal em contraponto ao prazo curto ([00:33:58](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.9rffvm184f8c)) ([00:42:03](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.m0366768twjj)). Marcelo Rodrigues (Marcelinho) e Renan Santos destacaram o conflito entre buscar a solução arquitetural ideal (com regras centralizadas no Auto Equity Loans) e a necessidade de entregar rapidamente com o escopo viável atual ([00:40:27](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.g2pu4a3z3ybg)) ([00:42:03](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.m0366768twjj)).

-----

**Implementação em Shadow Mode para Testes Iniciais**: David Alves Pereira propôs iniciar a validação em "shadow mode" sem criar etapas novas na esteira de imediato, acionando a aplicação de inteligência artificial paralelamente após o retorno de zona cinzenta da Trust. Marcelo Rodrigues (Marcelinho) confirmou que é tecnicamente viável e simples configurar um ouvinte no Auto Equity Loans para disparar a chamada externa para fins de testes e coleta de dados sem afetar a produção ([00:43:39](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.dunu7ah2flk4)) ([00:45:23](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.nepyc5ic56mb)). A equipe alinhou que Marcelo Rodrigues (Marcelinho) estruturará o escopo proposto para ser apresentado a Aurélio, permitindo avançar com uma versão inicial utilizável ([00:48:57](https://docs.google.com/document/d/1D68maheREkewR_5AA4amHvu1y9-DO6-Dulaw579-BiI/edit?ouid=108913238464406425154#heading=h.hf44znov4zm1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=AXQodIt1nP_ll-YKOunlDxISOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 16, 2026

## **IA Backoffice \<\> AE - Transcrição**

### **00:00:02**

  

**Rodolfo Ferreira De Lima:** Bom dia.

**Renan Santos:** Bom dia, Ja.

**Mateus Malvar:** Bom dia. Sexta, quase na hora do almoço.

**David Alves Pereira:** Bom dia,

**Rodolfo Ferreira De Lima:** Bom dia. Sempre quando é sexta, eu lembro minha filha vê bastante esse filme do Shrek lá falando graças a Deus da sexta-feira. Não sei se você já viu. É muito, é muito bom.

**Mateus Malvar:** Piar que não.

**Rodolfo Ferreira De Lima:** Eu ficar bem nichado.

**Renan Santos:** Ó, um filme desse.

**Rodolfo Ferreira De Lima:** É o Shrek. Shrek 2.

**Marcelo Rodrigues (Marcelinho):** E aí?

**Rodolfo Ferreira De Lima:** Ver direto aqui.

**Marcelo Rodrigues (Marcelinho):** Bom dia, pessoal.

**Renan Santos:** Não, não, não lembro,

**Rodolfo Ferreira De Lima:** Bom dia.

**Renan Santos:** cara. Não lembro da cena, mas eu tô pensando o que que para, para eles no, na história deles faz diferença na sexta-feira lá. É só botar a piada mesmo. Tudo bem,

**Rodolfo Ferreira De Lima:** É muito bom. Depois eu procuro o vídeo aqui.

**Mateus Malvar:** Bom, eh, acho que o Aurélio não vai entrar.

  
  

### **00:01:07**

  

**Mateus Malvar:** Ele me falou aqui, falou que não vai conseguir, mas ele vai pegar as transcrições depois. H, acho que só tem a live faltando aqui. Vou pingar ela

**Rodolfo Ferreira De Lima:** Perguntar se a Lari vai vir.

**Mateus Malvar:** e já acho que já vou startar que a Larinha já tá com contexto. Acho que até para dar contexto aí pro Marcelinho, né? Bom, eh, então, contexto rápido, que que a gente tá fazendo para começar, né? Eh, a gente tem aqui a ideia de fazer um de ter umas passadas pelo pela nossa aplicação de backoffice. E aí em autofim, o que que a gente fez? era literalmente colocando no lugar de uma pessoa. A gente pegava os leads ali, tentava eh executar e executava ali mais ou menos o que uma pessoa tinha que fazer e depois voltava o lead ou às vezes transbordava, já aprovava ou reprovava e por aí vai. E aí a gente tem alguns problemas. Um é, pô, a gente tá fora da BIU e a gente tá tendo que fazer algumas ações, então isso é zero escalável.

  
  

### **00:02:18**

  

**Mateus Malvar:** a gente validou ali o processo e a gente, pô, se a gente for fazer para alto, a gente vai ter que fazer tudo de novo para alta. Se a gente for fazer para home, vai ter que fazer tudo de novo para home. Eh, sei lá, para benefícios, tudo de novo para benefícios. E não, não faz muito sentido a gente ficar recriando toda vez, que aí é pelo menos duas aplicações ali para cada fluxo. E o que que a gente pensou? Pô, vamos fazer o o nosso a nossa o nosso avaliador de fato, né, que vai ali tomar eh entender o que que deve ser feito. Mas coisas que precisam tomar alguma ação, a gente vai precisar de voltar para Bi e falar: "Olha, tem que tomar tal ação, sabe, com um parecer, alguma coisa do tipo." E isso acho que inclusive misturou ali eh na trad, mas são pontos correlacionados. E aí o que a gente tá para fazer agora é estamos fazendo uma aplicação agnóstica, a ideia ser agnóstica. E o que que a gente precisa de pegar o lead, né, entender ali o lead até a passada, retornar e em algum momento a gente vai falar: "Olha, a gente".

  
  

### **00:03:23**

  

**Mateus Malvar:** E aí já muda também o contexto, né? já um segundo, uma segunda conversa de tipo, ó, a gente vai precisar que atualize o endereço, só que a gente não consegue fazer isso se a gente já tiver lá no lá no sei lá, no Zorro, por exemplo, porque senão a gente vai ter que voltar e aí volta a comunicação com a BiU e aí volta a ter a mesma o mesmo acoplamento e e sem escala. E aí, ponto inicial, eh, a gente tava conversando com o Renan, a ideia inicial era, pô, vou fazer lá no CRM Bridge e, e aí tem esses problemas de acoplamento, de estrutura, de colocar que não vai conhecer a Bio. E a ideia é, a gente precisa retornar ali ao nosso parecer para tomar algumas decisões da menor, o menor, como é que fala, gap possível de de acoplamento, né? E aí o Renan até sugeriu aí a ideia quiser apresentar. E faz todo sentido que você trouxe, Marcelinho, de tipo, pô, já tem a lapido. Você trouxe de fato. E aí eu já tô atropelando várias coisas e aí a gente quer uma já uma ideia de pô como que a gente coloca na Bi para não ter esse acoplamento, mas também para não atrapalhar a arquitetura, sabe?

  
  

### **00:04:37**

  

**Mateus Malvar:** E aí, se o Renan quiser detalhar mais a visão para ficar mais fácil, fica à vontade aí.

**Renan Santos:** Deixa eu pegar certo aqui. Pera de novo. Aba certos. Peguei. Eu tô atualizando aqui, tá? pedi para ele colocar mais um bloquinho no final só para fazer o a contestação lá daquele anterior, tá? Mas aí Marcelinho, o que que eu falei com o comar primeiro ali, tá? Era a mesma ideia que você falou, né? Aí atender a tarefa de backoffice. Então ao invés de tarefa de backofice ser acionada por um ser acionada, não ser assinada lá assign, né? Por um consalista, aqui a gente tá falando de residência especificamente, mas vale para as outras também. eh pro analista, a IA atenderia, a IA marcaria o WNER para ela lá, tipo, a gente viria lá, a IA está tratando isso aqui, faria o tratamento, a IA eh faria o a as ações na própria na própria estrutura de análise ali de aprovar, rejeitar, colocar o escolher o motivo lá na tela mesmo na hora da pendência e tal.

  
  

### **00:05:40**

  

**Renan Santos:** E seria uma tarefa de backofice que a tá atendendo, aliás está atendendo uma tarefa de backofice no lugar de um ano. Essa era a primeira ideia lá. Aí o o Malvartrouxe ali, depois a gente discutiu que talvez não é o melhor por conta dessa questão de acuplamento deles terem eh estarem muito associados com regra de negócio. Eu ainda acho que as duas funcionam, tá? Mas a gente pode discutir aqui prós e contas se quiserem. Eh, porque apesar do acoplamento que vocês comentaram, tava pensando depois, em teoria no futuro toda a BU vai seguir o mesmo processo de tarefas de decisão assistida. A gente vai levar isso para home depois também vai levar para, imagino que Autofim em algum momento entra aqui e outras meus também, tá? Então não seria tão tão fora tão dentro da BU. Eh, ainda é um processo de plataforma pra gente, tá? O que muda é que dentro de cada tarefa, dependendo da BU, pode ser que eu tenha ações diferentes. Aí é uma regra de negócio que a gente não tem muito controle mesmo.

  
  

### **00:06:33**

  

**Renan Santos:** É cada tarefa vai ser associada para para cada um, tá? Mas enfim, considerando que a gente não quer ter esse envolvimento com a essas regras e tal, a alternativa que a gente discutiu foi essa de tratar como uma step automática de validação, uma step adicional, né? Então a gente já tem uma análise, uma análise que a gente chama de validation ali normalmente, né, que é uma análise de fornecedor externo, que normalmente fica com trust aqui, acho que para todos os os três que a gente discutiu aqui, que é residência, renda e vistoria, acho que só vistoria que não lembro agora, mas enfim, renda, renda e residência que a documentação passa por Trash ali. E a gente faria uma adicional que também é automática, mas ela é uma análise da IAque funciona da forma. Eu vou passar paraas, eu vou acionar um end point, uma uma aplicação interna nossa que que não nesse caso não é trush, mas é da IA, para ela rodar essa análise com as informações que ela precisa. Eh, ela vai me responder com resultado e eu ao long vou vou atualizar step, mais ou menos como a gente faz com esses outros steps de validation.

  
  

### **00:07:42**

  

**Renan Santos:** Eh, e ela só geraria um backoffice em caso de GR zone. Óbvio que a gente vai fase Aar, né? No início sempre vai gerar zone, então a gente faz ali. Mas olhando pra estrutura completa, seria isso, tá? Seria uma step automática que não tá mesmo,

**Marcelo Rodrigues (Marcelinho):** Tá, tá congelada a tela para mim.

**Renan Santos:** né? Ah, que eu tô olhando da tela. Foi bom, eu scrolei na tela errada aqui. Eu tava na tela do chat que tá atualizando para mim. Eh, que é isso aqui, tá? Então, eu tenho aqui o customer que a gente já existe, a gente já tem o Pro Validation automático, que já roda hoje, sempre retorna CR zone. Eh, e até dando um exemplo, né? Ah, desculpa, deixa eu passar de novo que eu não tava mostrando desenho. Eu tenho esse aqui automático que vai rodar GR Zone. Eu rodaria uma nova step aqui que é o o da IA, que é a mesma pegada de automático. Se ela também derrze, eu cairia aqui para pro analista em backof.

  
  

### **00:08:33**

  

**Renan Santos:** Eh, olhando pro fluxo final aqui, tá? Deixa eu pegar o último que é o futuro, daí fica mais fácil. Ah, não, o futuro não tá tão bem desenho. Vou olhar naquele ali mesmo que tem o customer, não. Eh, no futuro o customer vai subir um documento. Eu vou rodar essa análise. Pode ser que essa aqui já aprove. Uma vez que ela aprovou, essas duas não existem. Eu já sigo, né? Porque Trust já confiou que eu posso seguir com aquilo. Eh, se Trust não não essa step aqui que é Trust que controla rodar Gone, eu rodo para Ia. Se a Ia confirmar e conseguir aprovar já, eu não preciso ir para provo e sigo. Eh, ou pendencia e volto, a mesma coisa aqui, né? Posso já penciar automático e tal. E no futuro acho que uma discussão entre a e a trust sobre qual deveria ser o principal. Enfim, as duas steps podem continuar existindo, mas eles decidem qual roda primeiro, qual roda depois a gente revisa, tá?

  
  

### **00:09:23**

  

**Renan Santos:** Mas hoje seria isso, a entrega, tá? A gente teria aqui a um fluxo de customer que vai pro automatic validation, que é o que hoje é acionamento lá, a gente aciona trust daqui, vai pro análises automática aqui, que é o que a IA vai tomar. E caso a IA, nesse caso aqui vai rotor na sempre GRON nessa fase zero que vai pro análise backofice a ação manual. Aí tem mais detalhes que eu não quero entrar. só discutir o marco primeiro para você entenderem mais segundo pra gente entra no detalhe se achar que faz sentido, se não faz ou se a gente deveria seguir o modelo de de tarefa mesmo.

**Marcelo Rodrigues (Marcelinho):** Não. Então acho que o primeiro ponto é que automatic geralmente ele é determinístico. É uma coisa que a gente aplicou uma regra no crio, aplicou alguma coisa. Então acho que o primeiro ponto ali acho que já tem essa diferença, né? Esse automático, a ideia não é fazer um atendimento. No fundo, eu entendo que é a mesma coisa, certo?

  
  

### **00:10:17**

  

**Marcelo Rodrigues (Marcelinho):** A análise que a gente vai rodar com a IA é para provar ou reprovar essa questão aí do do lead, é um crio de aprovação, certo? Eh, tipo, eu tô fazendo uma análise assistida, independente se ela é com humano ou com IA, ela ainda é uma análise assistida, uma decisão assistida, né?

**Mateus Malvar:** Eh, o único ponto assim que aí a gente pode entender que sim é igual crio ou talvez não, porque aqui a gente já podeciar automaticamente, né? E eu não sei se o crio faz isso no fluxo atual ou até a ideia é que a gente vai ter um retorno paraa BI fazer, olha, vou ter que eh atualizar essa informação aqui. Eh, então, eh, não faz mais poderia. Certo? Então assim, aí só dar o exemplo aqui, pô, a gente já tem um endereço aqui completo que a gente já pegou, já validou, já tem o comprovante e aí tá com, sei lá, um nome errado ali que a pessoa errou na hora de digitar. Pô, a gente já pode mandar para atualizar e não precisaria pra pessoa atualizar, sabe?

  
  

### **00:11:24**

  

**Mateus Malvar:** Esse tipo de coisa pode acontecer. A gente ainda não estruturou isso, mas é só para ter uma visão de que a gente vai precisar da Bill de alguma forma para atualizar algumas informações. It's

**Renan Santos:** Boa. Até comentei ali, tá? Eh, nada impede que o automático pencie, tá? Eh, na meu ver, as três coisas são a mesma coisa. Eu tô, que é o que o Marcelinho falou, se for resumir no máximo aqui, eu tô validando se aquela step pode ser concluída ou não. E aqui, nesse caso, eu tô validando a partir do documento. Tô verendo se esse documento é da pessoa, pertence a ela, se ele é válido, se ele não é fraude, eh se outra coisa que poderia ser automatizada, mas hoje não é aqueles eles têm a opção de aqui também, né, para esse fornecedor, eu vou preencher campos automaticamente de acordo com o documento que tem. Isso pode acontecer nas três também. Ah, pode fazer isso. Acho que ela já fácil, vocês falaram, né?

**Rodolfo Ferreira De Lima:** em auto fim já faz.

  
  

### **00:12:13**

  

**Renan Santos:** E oh,

**Rodolfo Ferreira De Lima:** Aham.

**Renan Santos:** e o consultor pode fazer. Então, na prática, as três são, o objetivo das três é o mesmo, é validar um documento, eh, validar os dados, vai documento, validar se documento é válido, validar os dados e complementar a ficha, se necessário. Eh,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** os três podem fazer hoje. Isso aqui não faz por limitação de implementação que a gente fez. Então, o fornecedor tem o SR, a gente não implementou. Eh, então o SR ele não faz, mas a validação já faz. Então vamos dizer que hoje ele tá no shadow mode, hoje ele sempre retorna GR zone, mas sempre bate no fornecedor para para avaliar a fraude. Então mesmo que o fornecedor diga que tem algum problema, a gente deixa pro zone e cai para uma análise manual. em algum momento ele pode começar a a descartar descartar proposta também automático ou perenciar desde que o Trush ajuste lá mesmo que vocês tm que fazer lá, tipo Trush dá um retorno claro do que que é a a por que que foi penciado e tudo mais e talvez o auto lance transcrever isso pro que eu tenho que marcar na step para que o orquestrador saiba que é uma pendência.

  
  

### **00:13:15**

  

**Renan Santos:** Então, e a mesma coisa acontece com os três. A diferença é que isso tudo já funciona no backofice aqui. Nesse aqui não tem essa estrutura e esse aqui step não existe, né? Mas na na íntegra os três funciona igual. Aí eu fiquei na dúvida, Marcelinho, da questão que você falou de Automéic ser determinístico aqui, tipo, você acha que muda aqui o fato de entre esses dois aqui, né, considerando que eles podem fazer a mesma coisa, não fazem hoje, mas poderiam fazer a mesma coisa, atualizar da e tudo mais, não é a mesma lógica.

**Marcelo Rodrigues (Marcelinho):** É, eu eu entendo que não. Por que que acontece? Qual que é a mais barata que a gente tem hoje? Rodar validação automática. Crivo. Dar uma política no crivo, ele é determinístico que rodou. Segundo ponto, ah não, agora não consegui. Vou colocar algo determinístico, não determinístico. Ia no meio do caminho. A gente tem uma curácia um pouco menor.

  
  

### **00:14:07**

  

**Marcelo Rodrigues (Marcelinho):** A gente tem outra característica. A a IA, na verdade, ela é uma uma automatização da tarefa de Becoxy. Ela não é algo que ela tá fazendo, tipo, uma coisa é uma validação no crio, que a regra determinística é tudo automático. No melhor dos mundos, tudo seria automático, não teria nada de backoffice, mas na prática a gente não consegue fazer isso. Por isso que a gente tomba para uma segunda atividade que é de backofice. Aí nessa de backoffice a gente consegue automatizar essa aprovação fazendo ainda esse algo ali que não determiní ali dentro. Essa separação ali de beofs de tarefa é uma automação humana, sabe? Eh, acho que esse é o ponto que tem que foi colocado de automátic e beoffice, né? O principal seria essa diferença, senão a gente usava o automátic para tudo, né? E a e a ideia do backoffice é assim, essa tarefa de backoffice é um crio de aprovação. Eu vou aprovar ou reprovar alguma coisa, uma decisão, né?

  
  

### **00:15:02**

  

**Marcelo Rodrigues (Marcelinho):** Então beleza, aquela automática, ela pode ser qualquer coisa, ela qualquer coisa de sistema rodando. Agora essa de backfice aqui é um crição que eu tenho para tomar uma decisão em cima ali, mas uma análise manual, que aí seria essa, o que que é essa análise mais manual? Ou a IA fazendo ou o sistema ou a pessoa fazendo, né?

**Renan Santos:** Entendi.

**Marcelo Rodrigues (Marcelinho):** E aí o ponto escalation,

**Renan Santos:** Ка.

**Marcelo Rodrigues (Marcelinho):** eu acho que a gente tá tenta resolver no outro lado. Eu concordo que sim, a gente não deve eh não deve ser do lado de dia que tem que tratar isso, tem que ser na plataforma. Aí a gente só vê como que a gente vai encaixar isso. Então a gente tem vários componentes aqui, né? A gente tem a low application que determina essa entidade de análise de crédito. Então ela tem toda vez que você cria uma step do tipo backoffice, automaticamente a L application cria uma entidade análise. É uma entidade paralela lá dentro dela, né?

  
  

### **00:15:50**

  

**Marcelo Rodrigues (Marcelinho):** ela na raiz mesmo, né? E ela linca com qual no application ID ela se ela se trata. E ali ela tem algumas já é que ela tá bem no início, né? Por isso que você vê que não tem muita coisa nela, mas a ideia dela é atender, ela já aparece naquela telinha do backfice. Isso daí a gente pode alterar o status dela para não aparecer em determinados status. A gente pode ir evoluindo. E o que que eu imagino aqui? a gente tendo essa questão de aprovação aqui, a gente fazendo eh uma evolução ali, de repente até não sei, Auto Luans, que é o do produto mesmo, reagindo a alguma situação, algum status desse para fazer esse tratamento a mais aí de ah, preencher algum dado e tudo mais.

**Renan Santos:** Boa. Eh, eu não sei se eu enxergaria essa I aqui como não determinífica, o que você comentou ali, porque por mais que a gente tá falando de a, não é que eu vou mandar para um LLM e ele vai buscar fazer alguma coisa aqui, tipo, é uma Iá de análise de documento que eles tem ali.

  
  

### **00:16:53**

  

**Renan Santos:** Você pode explicar melhor o time aí, tá? Porque se se eu pegar conversacional,

**Rodolfo Ferreira De Lima:** M.

**Renan Santos:** concordo, ela vai ouvir, vai pegar um um input e, cara, pode ser qualquer output dela, por mais que eu dei instruções ali e tudo mais. Nesse caso aqui, eu tô entendendo que é só a análise do documento, mais algumas regras ali que vocês vão ter que ter de atualização de dados e tal, que ela ela sempre vai dar o resultado, tipo aprovado, não aprovado ou beleza, ela tem um determination que é do GRon, não sei se dá para chamar disso, né? Que o Civil também tem às vezes de às vezes eu não posso tomar decisão, é GR, alguém tem que cair pr pra análise de mesa, sabe? Para E aqui eu tô falando aqui eu tô falando de renda e residência para mim, tá? que é documento. Aí isso que você falou para mim pode ser um problema quando for formalização, porque lá é muito mais aberto o que você tem que validar, o que você tem que fazer, tem muito mais coisa ali.

  
  

### **00:17:41**

  

**Renan Santos:** Aí eu concordo que é cara muito difícil ser determinístico ali sobre uma decisão. Tem várias possibilidades lá. E o de vistoria tem um pouco de dúvida também.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** O que que a Tá

**Marcelo Rodrigues (Marcelinho):** mas mas só pra gente equalizar o que que é determinístico, não determinístico. Determinístico é if else. Se eu colocar 10 vezes a mesma entrada, vai sair 10 vezes a mesma coisa. Não determinístico.

**Rodolfo Ferreira De Lima:** Всё.

**Marcelo Rodrigues (Marcelinho):** É, tem ali LM no meio. Não é determino. Não é, porque depende do treinamento dela, ela nunca vai dar o mesmo resultado. Se você fizer uma atualização lá da Open AI, por exemplo, já mudou. Mesmo que ele tá com o parâmetro lá zero de para não dar ruído nela, ela mudou o treinamento, ela mudou a resposta. Então ela não é determinística, tá? Acho que esse é só um ponto assim que não bate. Se tem LLM no meio já não é determinístico.

  
  

### **00:18:26**

  

**Marcelo Rodrigues (Marcelinho):** Claro, não é uma verdade absoluta, tá? Por isso que eu queria te para ele trazer essa visão dele eh do por a gente tem ali condensado.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Eu entendo que era para não repetir essa mesma tarefa que é uma tarefa de beffice ainda, né? O humano faria. a gente tá só alterando a automatizando a tarefa humana que já existiria no processo.

**Rodolfo Ferreira De Lima:** Boa. É, só complementando isso sobre que o Renan explicou, é bem isso mesmo, assim em relação a gente, a proposta é sempre dar uma resposta, ter um contrato definido em relação a o que a o agente ali pode devolver. Então assim, a gente fez essa forma em altofim, via de regra ali, é OK, dado as limitações ali. Eh, concordo com o Renan também quando ele falou ali que formalização é mais complexo. Por exemplo, a gente passou por formalização em altofim e ali a gente basicamente vai ter um outro agente para julgar o resultado de outros agentes que pode ter, enfim, critérios próprios e aí realmente é mais complexo mesmo.

  
  

### **00:19:26**

  

**Rodolfo Ferreira De Lima:** Eu só fiquei com uma dúvida referente a, por exemplo, aí botando esse exemplo aí de endereço, né? No fim das contas, esse step que o que vocês fazem hoje é trust, que ela vai na certa, na CAF ali, né? E pelo que eu entendo desse fornecedor específico, ele usa Ll também para fazer a ele usa IA, no caso, para fazer a verificação dos documentos. Então, não seria um cenário parecido com, nesse exemplo específico de endereço, não seria exatamente o que a gente faz, só que ao invés da tr seria uma solução interna.

**Marcelo Rodrigues (Marcelinho):** Concordo se vocês tivessem no crio, vocês, se vocês colocarem aí a dentro do crio, que é o nosso oficial, beleza?

**Rodolfo Ferreira De Lima:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Porque lá dentro do criável essa regra e a gente consegue dar contorno. Olha, eu tenho uma temperatura aqui que minha LLM tá falando que é 80%. Ah, então é melhor eu não arriscar. Eu quero 90. E a gente consegue manipular e mitigar isso.

**Renan Santos:** Acho que a a decisão e regra de negócio, talvez, né, Marcelinho que você tá falando, tipo,

  
  

### **00:20:25**

  

**Marcelo Rodrigues (Marcelinho):** 15.

**Renan Santos:** eu tenho a regra de negócio, eu tenho uma camada de regra de negócio que não fica no sistema. Se eu colocar aqui, por exemplo, digamos que a IA de vocês define um percentual de certeza, eu tenho 80% de certeza que é quem que quem que vai decidir se 80% é aprovado ou reprovado é a própria A. Eh, talvez não deveria. Aí eu comparto com Marcelinho, a decisão não deveria ficar com a IA de regra de negócio, né? Qual percentual eu aceito, aí o crioo faria esse papel. Acho que nesse sentido, OK. Mas a gente tem, acho que alguns de Trust que não é crio, que é trust. Aí não sei como é que eles fazem, tá? Acho que talvez até aquela ideia de trazer uma política é pro já para resolver esse problema, né? Mas eles têm algum, eu não sei se é esses aqui de renesidência, o de trust, um point, é um point trust que não passa por trivo e eles fazem a ação com forensador direto. Aí não sei bem, talvez até por isso que seja GRone sempre, cara, porque eles não tm como aplicar uma regra, alguma coisa.

  
  

### **00:21:19**

  

**Renan Santos:** Tererei que confirmar com eles ontem.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que até meu exemplo assim foi meio infeliz mesmo. Acho que não não faz tanto sentido o fato de ser ou não ali realmente determinístico ou não, né? Acho que é mais pelo fato que é a mesma tarefa do ponto de vista de workflow, pensando macro, processo de negócio, do que que a gente tá conversando realmente, eh, qual que é o processo que a gente faz, né? Tá repetido, né? A gente tem uma tarefa ali que é automática, mas a gente tem uma segunda automática. Por que que não faz numa só? A gente condensa numa só, por exemplo, automática, se for nessa forma. Então,

**David Alves Pereira:** Eh, eu acho que ah, tá misturada a definição de conceito aqui, sabe? Tipo, do que que a gente faz e do que que a gente vai passar a fazer. De fato, o que que a gente tava fazendo era substituir um humano, Marcelinho. Tipo, a gente tava indo lá substituindo o humano e tomando as ações que ele tinha que fazer, certo?

  
  

### **00:22:22**

  

**David Alves Pereira:** Só que teve meio que uma mudança de paradigma, porque a ideia no futuro é talvez até a gente substituir essas validações que a gente vai hoje na CAF, vai hoje nessas outras, porque a IA tá querendo substituir, tipo, tá saindo mais barato, vamos se dizer assim. Eh, mas inicialmente não ainda não é uma verdade porque ela não tem a corácia suficiente. ACUT vai entrar talvez para ajudar nisso e a gente tem mais padrões de de comprovantes e etc nesse sentido que consigam aprovar ou reprovar ou ter uma acurácia melhor, tá? Eh, e aí mudou essa definição de parâmetro. Antes a gente realmente ia lá e pegava um um o que um analista fazia, né, e executava, que é isso que você tá falando, que é a tarefa de backoffice de fato. Só que agora tá mudando um pouquinho esse paradigma assim de a gente agora passa a ser um validador de algo mesmo e a gente devolve paraa BU se é aprovado, reprovado, penciado e as informações necessárias para que aquela BU consiga tomar decisão se ela consegue seguir aquilo automaticamente ou se ela precisa de mandar para uma analista humana analisar ainda, tá?

  
  

### **00:23:30**

  

**David Alves Pereira:** Então é essa mudança que tá acontecendo agora, assim. Aí eu acho que é isso que tem que ficar explicado. E aí, ah, por que que a gente a gente até pode ficar, por exemplo, aí no mesmo step que Trust tá hoje, tá? Só que o que que a gente queria inicialmente era se trust devolve greatzone pra gente a gente fazer análise, porque aí a gente consegue começar a ter comparação tanto com o humano quanto com que Trust decidiu e e consegue começar a crescer em cima disso para talvez até depois isso, tipo ou dentro de Trust, a gente ser um novo componente ali em vez da CAF, né, vamos se dizer assim, ser uma análise de a e a gente tirar isso daí, tá? Mas inicialmente isso ainda não é uma verdade, igual eu tô falando, né? Talvez um pensamento pro futuro. Então, inicialmente a gente tá querendo ser mesmo um validador de documento inicialmente pelo menos para para eh para nesse caso aí de endereço, etc. Ou ou um próprio validador de regra negocial, igual o cri é mesmo, tá?

  
  

### **00:24:22**

  

**David Alves Pereira:** Tipo, quando a gente chegar em formalização, por exemplo, então, tipo assim, eh, vocês, a gente vai ter as regras que que Autoft tem, né, ali dentro para poder fazer a aplicação, que é a mesma coisa que um mano faz ali hoje dentro de formalização, né, só que de uma forma mais automática de no contexto até de validação, tipo de documento ou do que de vistoria ou do que precisar de fazer dentro de formalização para para tomar uma decisão final ali, entendeu? Então, eh, a única, a diferença do que a gente fez para autofilm, do que a gente vai fazer para auto equity, home equity, etc., mudou um pouco o paradigma assim dentro da da nossa equipe, tá? Então, acho que é por isso que tá gerando uma certa confusão. A ideia inicial nossa agora é pegar essa informação igual basicamente igual o TR tá fazendo aí, eh analisar o documento e devolver para você se a gente acha que ele foi aprovado, se a gente precisa de um novo documento ou se é uma fraude, né, ou se ou etc, ou se a gente precisa de uma segunda opinião que seria um humano e mandar para humano, entendeu?

  
  

### **00:25:24**

  

**David Alves Pereira:** M.

**Mateus Malvar:** quer reagir aí ou

**Renan Santos:** Eu vou mudar de assunto.

**Mateus Malvar:** boa.

**Renan Santos:** Eu vim fechar o assunto. Na verdade, a gente tem 3 minutos.

**Mateus Malvar:** É, e aí e eu ia fazer mais ou menos isso mesmo, pegar e voltar pro pro inicial. Eh, agora eu talvez tenha ficado um pouco mais claro assim, eh, o que que a gente quer fazer no final a gente não não tá importando muito onde que a gente vai colocar isso, o nome disso. A gente primeiro quer validar, acompanhar, mostrar aqui e reduzir, né, o a quantidade ali de transbordo pro humano. E o papo é principalmente, pô, como que a gente viabiliza isso dentro da BIU e também não quer sair quebrando a arquitetura aqui. Por isso que a gente tá envolvendo assim, eh, e como que a gente viabiliza isso? Em dois cenários. Um é porque a gente tá olhando muito para tempo, então a gente quer o custo menor e se for necessário a gente vai fazer iners. E aí, como que a gente pode fazer isso?

  
  

### **00:26:32**

  

**Mateus Malvar:** Eh, e outro, eh, pedir essa, o que que vocês dão pra gente de ferramenta pra gente fazer isso, sabe? M.

**Renan Santos:** Boa. É,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** quer que eu responder, Marcinho primeiro?

**Marcelo Rodrigues (Marcelinho):** pode falar,

**Renan Santos:** Eu devia fechar aqui só outro caminho.

**Marcelo Rodrigues (Marcelinho):** né? que eu vejo assim, tipo, só pra gente entender melhor qual o caminho que a gente vai seguir. Eu vejo que assim tá tá duplicado ali esse ponto. Ou a gente move essa tarefa para dentro de validation automatic e aí autoectance pode fazer essa chamada ali se a gente entende que é isso. Ou a gente vai pela proposta inicial do assim de pensar isso como um escalation, né? E ela ser uma atividade de backoffice registrada lá. Como ela é uma decisão e ela e aí é que tá, né? A gente oficialmente tem o crimo, né? O ideal seria isso, tá? Essa decisão tá dentro do crivo. Então, eh, uma opção seria a gente colocar o crio lá, coloca, expor essa funcionalidade.

  
  

### **00:27:36**

  

**Marcelo Rodrigues (Marcelinho):** Por exemplo, que chamava a driver. O o ruim é que ele não tem

**Mateus Malvar:** a gente não vai fazer via crium. Isso aí é fora de cogitação assim,

**Marcelo Rodrigues (Marcelinho):** é

**Mateus Malvar:** primeiro porque a gente vai ter muita limitação e a gente precisa muito com o tempo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Malvar:** sabe? Então quanto mais independente a gente conseguir, melhor, sabe?

**David Alves Pereira:** E talvez a ideia vai ser até num futuro muito distante até tirar o crio e deixar tipo validação de mesmo no lugar dele, tá? Então eu acho que é fora de acreditação mesmo. Inicialmente assim, né? A gente tá fazendo uma aplicação que tá tentando tomar uma decisão via IA com com parâmetros e regras e documentos que ela recebe. E mais ou menos igual cri mesmo. Sim, cara. Então tá até começando a ficar um pouco parecido, só que a diferença é que a gente não tá indo em fornecedor, a gente tá tomando a decisão via IA mesmo, certo?

  
  

### **00:28:26**

  

**Marcelo Rodrigues (Marcelinho):** Uhum. É assim, isso é pela característica mesmo, me aproxima mais daquele ponto da do backofice realmente, né, desse escalation. Eu acho que aqui a gente precisa estudar melhor ali, conversar ali com o Aurélio, porque a gente não parou para ver como que seria essa solução do escalation no detalhe, mas assim vai rodaria normal. E aí, só para entender, essa aprovação, ela também vai ter modificações de dados no application? Ela também precisa, né?

**David Alves Pereira:** É, depende assim lá lá quando você é porque vai vão ser por etapas, né? Mas por exemplo, eh, talvez formalização sim, mas quando vocês rodam uma análise de documento ali, né, que é a de comprovante de endereço, atualmente quando vai para um analista, ele altera alguma informação do application?

**Marcelo Rodrigues (Marcelinho):** É, hoje o analista consegue, né?

**David Alves Pereira:** Não.

**Marcelo Rodrigues (Marcelinho):** Ele pode trocar alguma coisinha,

**David Alves Pereira:** Sim, mas mas nessa etapa ele vai lá e vai analisar o documento.

**Marcelo Rodrigues (Marcelinho):** né? O

**David Alves Pereira:** Aí ele vai troca as informações também se caso necessário, ele já troca e já segue, né?

  
  

### **00:29:27**

  

**David Alves Pereira:** E aprova depois.

**Renan Santos:** Nessa

**David Alves Pereira:** Ah, então é isso mesmo.

**Marcelo Rodrigues (Marcelinho):** Mas mas formalização a gente tem caso de alteração, Renan? Eu não lembro de

**Renan Santos:** tem, a gente deixa, a gente deixa o lead avançar mesmo sem o endereço completo. O que acontece é que esse lead ele não é ele não é isento de de comprovante,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** ele manda comprovante, mas o próprio analista complementa a o endereço faltante com base nos do comprovante, né,

**Marcelo Rodrigues (Marcelinho):** Вот.

**Renan Santos:** que a pessoa mandou como comprovante. Então é nessa tarefa que inclusive é só nessa tarefa que os analistas conseguem editar, não tem outra opção para editar, é só nessa tarefa de residência.

**David Alves Pereira:** É só aqui. Yeah. É,

**Renan Santos:** sistema. conseguear em outros momentos,

**David Alves Pereira:** só que só para

**Renan Santos:** tá? Mas o manual humano ali só nossa tarefa.

**David Alves Pereira:** resumir também, basicamente a gente quer receber as informações, né, iniciais ali que a gente precisa para análise, né, e depois a gente vai devolver no para para BU, tipo, quais são os campos que deveriam ser alterados e qual eh e qual a decisão final que aquela aplicação tomou ali em cima da da análise do documento.

  
  

### **00:30:27**

  

**David Alves Pereira:** E aí a BU ia consumir essa informação e aplicar o que ela ou se ela decide também aplicar ou não, aí a decisão da BU, mas se ela vai decidir aplicar a alteração daqueles campos e se é meio que como parecido ali com Moncerre, vamos se dizer assim, né? E e meio ali que também um e se ela vai querer seguir a decisão ou não também, se ela quer mandar pro mano ou não, se ela quer aprovar ou reprovar, quer seguir a decisão da I ou não, certo?

**Mateus Malvar:** É, isso é muito parecido com o que a gente fez na esteira antiga ou atual ou com no perfil ouro, assim. Eh, então é um, dá para fazer um paralelo nesse sentido, sabe? Mas aqui a gente vai entender com etapas e quatro levas. Eu acho que é essa de residência e depois tem a de renda, vistoria e formalização. E aí a gente já tá querendo deixar estruturado, né, de pô como que a gente vai conseguir fazer essas quatro. Eh, já alinhar aqui como que a gente vai rodar, né?

  
  

### **00:31:25**

  

**Mateus Malvar:** Porque a gente vai entrar como shadow mode, obviamente não não vai sair tomando decisão sem testar e sem acompanhar números. E também isso tá muito envolvido com risco, né? para risco também aprovar o quanto que a gente pode ir ligando e quando que a gente vai ligar. Eh, e é isso aí, só voltando e batendo na tecla de tempo, né? Eh, a ideia é que em novembro a gente já entre com todos, tá? Então, eh, a gente vai meio que já fazer praticamente tudo ali que a gente precisa para esteira atual, paraa nova esteira, no caso. Yeah.

**Renan Santos:** Boa. Eh, fechou. Acho que agora vou fazer minha conclusão, então, que acho que a gente não vai tomar uma decisão aqui agora. A gente precisa do Aurélio para confirmar, mas acho que é uma lição de casa de orquestration aqui. Acho legal vocês participarem também, tá? Mas é mais como é o primeiro caso, cara que a gente tá tendo de desse cenário de irá atendendo, a gente tinha uma visão, eu tinha essa visão do Marcelinho também lá atrás lá, tipo, pô, vai atendendo backofice e tal, mas talvez não seja necessário, sabe?

  
  

### **00:32:28**

  

**Renan Santos:** Não tem porque eu criar uma tarefa de backofice, assinar e tudo mais,

**Marcelo Rodrigues (Marcelinho):** Mas é é que então,

**Renan Santos:** saia poderia seguir no modelo automático, entendeu? Eh, ou pode ser que ainda tenha que ser

**Marcelo Rodrigues (Marcelinho):** mas o problema é onde que eu armazeno essa decisão, entendeu? Eu preciso de detalhes da decisão. Se vi uma auditoria, como é que eu armazeno isso? Entendeu? A entidade de análises hoje, a ideia dela é isso. Ah, não foi aprovado. Por qual motivo não foi aprovado?

**Renan Santos:** boa. Perfeito.

**Marcelo Rodrigues (Marcelinho):** Entendeu?

**Renan Santos:** Is que eu falei, se a gente tiver falando de uma análise como o Backoff faz de que daí é o que você comentou lá

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** de eh que tem que ter uma interpretação ão dos motivos, colocar uma nota, alguma coisa do tipo. Aí concordo que a estrutura de backofice faz muito mais sentido. Eh, senão, senão a gente quer só tomar uma decisão como fornecedor e acho que dá para fazer, tá?

  
  

### **00:33:11**

  

**Renan Santos:** A gente só não teria uma resposta descrita do motivo ali, mas dá para tomar uma decisão com vários motivos pré prédefinidos. Eh, para mim também funciona. Então, para mim, ambas as coisas funcionam assim. A gente tem prós e contras em algumas. Eu tenho mais complexidade de um lado e muito mais informação para auditoria. Eu tenho uma simplicidade aqui desse lado que eu posso substituir até pelo que o pro faz. Então acho que a gente tem que definir é essa solução da IA. Ela tá resolvendo o problema do automático aqui ou resolvendo o problema do backoffice. Se ela resolve o problema do automático e substitui o automático, que é o que o fornecedor externo, talvez a solução tenha esteja mais próxima daqui. Se ela não tá aqui para substituir o fornecedor externo, sim para caso de backofice, quando quando o fornecedor externo não conseguir trazer, a gente resolver uma análise mesmo ali mais aprofundada, com alguma, eh, e eu acho que para formalização faz muito mais sentido,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** tá? É que eu falei, o exemplo aqui de residência para mim faz muito sentido automático.

  
  

### **00:33:58**

  

**Renan Santos:** Se a gente pegar o exemplo de formalização, a gente sai um pouquinho. Eh, mas enfim, acho que a decisão é trazer essa discussão com com o Aurélio ali para ver se o que que ele entende que deveria ser o caminho para EATA. Talvez ele já tenha uma visão dessa lá de antes ou que foi refinada com o tempo pra gente decidir melhor aqui. Eh, até talvez criar uma step diferente, enfim, deveria ser uma step nova, se deveria eh assumir de backofice, se deveria ser automático, enfim, qual que é o caminho, tá? Eh, só que tem que ser rápido. Eu falo da dependência dauréli, eu sei que vocês têm um prazo mais curto, né? E eu tentaria pegar alguma coisa já na na manhã de segunda ou terça, que a Aurelioacho que é mais fácil de manhã com ele. Ou se vocês quiserem pegar horário de almoço, uma hora, meio-dia, sei lá, um horário que ele consiga para ser mais ágil, a gente tenta se organizar aqui, tá? Para tentar participar junto, mas acho que é muito mais a visão dele.

  
  

### **00:34:46**

  

**Renan Santos:** A gente pode mandar esse resumo para ele ali depois, óbvio, ele pode pegar o a gente conversou aqui mais que já tinha, mas o ideal é a gente apresentar só com assim que acho que vai ser difícil ele pegar toda essa discussão que a gente teve.

**Mateus Malvar:** Beleza. Eh, então, mas assim, pode ser que saia algo completamente diferente. Eu acho que é por isso a visão, né?

**Renan Santos:** Isso.

**Mateus Malvar:** Mas e aí só dúvidas de entendimento, eh, esse fluxo acaba nascendo no auto-equity-loansde alguma forma? É isso só para entender também do ponto de vista de de se a gente tiver

**David Alves Pereira:** Tak.

**Mateus Malvar:** que fazer, vai ser alguma coisa ali dentro ou vocês estão pensando que pode nem nem tá ali dentro

**Renan Santos:** Depende, depende da solução,

**Mateus Malvar:** assim.

**Renan Santos:** cara. Se você for, se for pelo caminho de backoffice, não precisa, não vai ter tarefa, não vai ter mudança na cartilas, não vai ter mudança no adquistrador. Eh, a tarefa já existe, a diferença é que vocês vão atuar direto no na LAP, vocês vão modificar a LAAP no recurso de análise lá que vai vai ser gerado para para essa análise de backofice.

  
  

### **00:35:50**

  

**Renan Santos:** Então, como falou,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** a é o que a gente tinha passado antes lá,

**Marcelo Rodrigues (Marcelinho):** mas eh não não,

**Renan Santos:** né? Pode falar, Marcel.

**Marcelo Rodrigues (Marcelinho):** mas assim, eu acho que tem que clarificar mais. A gente não. não falou muito sobre como ia ficar essa parte automática, que podem ter regras de negócio da BU e as regras de negócio da BU tem que ficar no autoect, que na verdade a gente tá até renomeando, tá? Não assustem que vai ter o novo sistema Luan Products, a gente vai pegar esse auto e colocar lá dentro. É um bono vai ser vai ter auto home

**Renan Santos:** Mas é,

**Mateus Malvar:** Eh,

**Renan Santos:** então só que Marcelinho,

**Mateus Malvar:** M.

**Renan Santos:** decisão assistida não passa pro techos. As regras a gente,

**Marcelo Rodrigues (Marcelinho):** isso hoje não,

**Renan Santos:** então essas regras estão todas ali hoje, todas no backoffice bar.

**Marcelo Rodrigues (Marcelinho):** mas porque a gente não tem escalation. Entendeu? A gente não tem escalation de A, eu não sei como é que fica a gente assim tudo vai e vai fazer sozinha e a gente não tem nada de produto que acione.

  
  

### **00:36:40**

  

**Marcelo Rodrigues (Marcelinho):** Esse é meu ponto de dúvida.

**Renan Santos:** Mas o que eu quero o que eu quero dizer é que o backoffice define as regras de negócio de alto hoje para essas tarefas, porque a gente só tem alto. A gente já teria esse problema quando for ter uma tarefa de home de dar nas residências. Por exemplo, se home quiser que cadastre dois endereços,

**Marcelo Rodrigues (Marcelinho):** Não, mas qual regra de negócio que tá lá dentro?

**Renan Santos:** e essa regra é,

**Marcelo Rodrigues (Marcelinho):** Não tem regra de negócio hoje na entidade.

**Mateus Malvar:** M.

**Marcelo Rodrigues (Marcelinho):** A única coisa que a gente tem é o cadastro de motivos,

**Renan Santos:** não vou dizer,

**Marcelo Rodrigues (Marcelinho):** não é uma regra de negócio.

**Renan Santos:** é o cadastro de motivos é com base na BU, pode ser diferente uma BU para outra, mas realmente não é, não dá para considerar uma regra de negócio ali. Acho que complemento do endereço talvez não,

**Marcelo Rodrigues (Marcelinho):** Isso cadastro, né?

**Renan Santos:** mas vou dizer assim, não é não é regra de negócio, mas tem diferenças de BU para BU.

  
  

### **00:37:18**

  

**Renan Santos:** Eh, vamos dizer que o o é que não tem um bom exemplo, né? Mas vamos pegar que tem dois endereços do de home lá.

**Marcelo Rodrigues (Marcelinho):** Exato. Aí isso.

**Renan Santos:** Home tem dois endereços e auto só tem um para esse exemplo de endereço. Eh, para home eu preciso receber dois arquivos.

**Marcelo Rodrigues (Marcelinho):** Então

**Renan Santos:** Para alto é um. Quem que a IA tem que saber dessa regra, não tem como ela não ter essa visão, sabe?

**Marcelo Rodrigues (Marcelinho):** então depende ela ela chama IA ou ela

**Renan Santos:** ou eu passo para ela. Ó, tem dois documentos, analisa

**Marcelo Rodrigues (Marcelinho):** chama auto-equity-loans.Hoje a nossa IA chama auto-equity-loanspara as coisas, não chama?

**Renan Santos:** a nossa I, que daí é a conversacional, sim, é a conversacional, mas ela não como é que ela chama o lance? Ela, aliás, ela não chama, tá? Aí a conversacional, ela tem regra de negócio interna dela lá. Ela chama direto os end points de trust, chama direto end point de proposal. Ela não passa para tex la lon necessariamente, até porque a gente não tem, acho que end points de de autoat que eu possa bater, que vai fazer o que tem que fazer.

  
  

### **00:38:13**

  

**Renan Santos:** Eh, enfim, ela não tem esse papel hoje, né? Porque hoje é com base em eventos. Então aí a conversa nacional hoje ela já carrega regra de negócio própria de auto. Eh, aí eles dividem lá, provavelmente quando tiver um outro produto vai ter uma duplicação lá, mas tem regras lá, tá? Eles conhecem, eles sabem que é alto, tem regras que eles aplicam lá, que eles replicam, vamos dizer assim, né?

**Marcelo Rodrigues (Marcelinho):** Eh, que fal

**Mateus Malvar:** Eh, eu acho que algumas coisas vão vão acabar entrando em conflito aqui do do que a gente quer setar, que inclusive são: "Ah, vai conhecer de Lap, não vai conhecer, vai conhecer da BU, não vai. Isso é um problema hoje inclusive no crio, né, que pô, o crio tem um tanto de regra e tal." tal. E e não é agnóstico a produto, cada produto tem uma regra específica. Aí autofim tem alguns estados, enquanto Autoe tem outros ou a flexibilidade de algumas coisas e tal. E isso tá sendo revisto, tá? Eh, e aí, pelo que eu tô entendendo, a gente só não quer ser uma extensão da BiU, assim, porque aí começa a trazer várias regras da esteira e não faz muito

  
  

### **00:39:15**

  

**Marcelo Rodrigues (Marcelinho):** Exato. Eu acho que não faz sentido.

**Mateus Malvar:** sentido.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Malvar:** Exato.

**Marcelo Rodrigues (Marcelinho):** pode ser aí.

**Mateus Malvar:** E aí a gente quer ser agnóstico, esse, pô, tem uma solicitação, a gente vai retorna a solicitação penciado ou alguma coisa do tipo e por aí vai. Eu acho que a visão é todo mundo tá alinhado, né? E aí agora só tentar resumir o que o Renan tava fazendo, né? Então, tipo, tá em aberto, a gente vai passar basicamente pro Aurélio esses pontos do que que ele tem de visão. E eu acho que já tá setetado aqui, inclusive talvez a transcrição já tenha conseguido pegar, que a gente tem o fator tempo, o fator eh orquestração de dentro da própria Bi, eh também de diagnóstico pra gente conseguir escalar essa parte da do nosso, é até ruim chamar de decisor, mas da nossa plataforma aqui de com agentes que a gente tá construindo, eh, pra gente conseguir entregar. Então, expectativa é eh um direcionamento do Aurélio, como resolver e vamos colocar na ali na trad e já puxar um papo se necessário, que às vezes ele já tem até a visão ali de de todo que converge para todo mundo ter essa saída bem alinhada.

  
  

### **00:40:27**

  

**Mateus Malvar:** Eh,

**Marcelo Rodrigues (Marcelinho):** Boa.

**Mateus Malvar:** tem algum ponto ainda que tá faltando? Então é isso.

**Marcelo Rodrigues (Marcelinho):** Eh, eu acho que assim, o que a gente falou aqui é tentando achar o mundo ideal, tá? Mas questão de tempo, cara, a gente parametriza uma step temporária e segue também, tá? Então, acho que assim, fator tempo pode ficar tranquilo, a gente dá o jeito, sobe num palativo e vamos botar para funcionar. Acho que é importante só a gente manter a conversa pra gente ver onde a gente encaixa, né, pro futuro ali, que aí depois vai vão conectar todos os produtos. Uma possibilidade seria, por exemplo, agora que a gente tá colocando autoectil, será que faria sentido ter algo unificado em autoectilance que distribua pro produto de uma forma unificada? Aí você não tem essa preocupação, você distribui lá dentro, ele dispara pro produto exato e ele que se resolve lá dentro. Então tem um monte de coisa que pra gente conversar ali a princípio ali do do que que a gente quer para longo prazo, né?

  
  

### **00:41:20**

  

**Mateus Malvar:** Boa.

**Renan Santos:** Boa.

**Mateus Malvar:** Esse é um bom ponto assim do que que a gente vai se tiver muito distante, né, o ideal e o curto prazo, até porque a gente também nem sabe o que que é o longo prazo nosso, né? É,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Malvar:** então assim,

**Renan Santos:** Eu ia eu ia falar desse ponto, tá? Vocês estão vocês estão com dois objetivos muito conflitante, cara, que é fazer o ideal, porque vocês não querem repetir o o que autofim, não foi o ideal, vocês querem fazer o ideal, só que vocês tem um prazo curto. Então, cara, eh, tem aquela regra que tem três coisas lá, né, que você nunca consegue os três. Nesse caso, você não consegue os dois, cara. Ou você faz o ideal e tem mais tempo e discute e conversa bastante para fazer o ideal, ou faz o que dá para fazer, cara. E daí o que eu falei lá, tipo, o mais rápido para vocês é não ter dependência nossa e fazer pergunta própria, que daí é o backoffice.

**Marcelo Rodrigues (Marcelinho):** Si.

  
  

### **00:42:03**

  

**Renan Santos:** Essa a ideia do Backoffice,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** vocês não tm dependência nossa, é direto na LAP, só que aí vocês vão ter regra de negócio, vocês vão ter coisa que tá dentro da Iana, longe do ideal, do que vocês estão entendendo como ideal ali, tá? Eh, e aqui a gente tá indindo pro caminho ideal se a gente entender que esse é o futuro e é o que a gente não sabe, sabe? E e pode ser que Aurel não sabe também, cara, e traga uma resposta aberta. Então, a gente não tem certeza se só só levar para aurelante vai ter uma definição, mas ele com certeza vai conseguir dar um direcionamento melhor pra gente de putz, qual que é o melhor caminho para seguir que não seja o ideal e que caba no prazo na prisão dele ali que faça sentido, tá?

**Mateus Malvar:** É.

**Marcelo Rodrigues (Marcelinho):** Mas de regra todo,

**Mateus Malvar:** E

**Marcelo Rodrigues (Marcelinho):** toda a regra de negócio deveria ir para AutoC, realmente.

**Renan Santos:** Sim.

**Marcelo Rodrigues (Marcelinho):** Concordo.

**Renan Santos:** Só que hoje a gente é hoje a gente não tem isso aplicado em tudo,

  
  

### **00:42:44**

  

**Mateus Malvar:** aí,

**Marcelo Rodrigues (Marcelinho):** Isso. A gente não tem.

**Renan Santos:** tá?

**Mateus Malvar:** eh, aí você falou, já passou bastante tempo da reunião, mais da metade, né? Eh, passou a metade da reunião, né? Mas assim, eh, você falou de, ah, se para não travar o step que seja temporário e aí pensando que a gente vai colocar um temporário e depois vai pro ideal, isso é um problema pensando na orquestração para vocês?

**Renan Santos:** A gente só vai entrar num prazo nosso mesmo mesmo problema que a gente tem agora, cara. Hoje a gente não tem alguém que eu possa dedicar para fazer isso que a gente tá discutindo aqui. Se a gente fosse implementar isso aqui, eu teria que alinhar, teria que ter um alinhamento de produto paraa gente provavelmente atrasar uma outra demanda para dedicar alguém para puxar aqui, tá? Meso cenário. Quando vocês tiverem tipo, ah, a gente tá tudo resolvido aqui no jeito não ideal, agora a gente quer ir pro ideal e o ideal agora a gente já sabe que é isso aqui e sei lá, depende da gente aqui.

  
  

### **00:43:39**

  

**Renan Santos:** O mesmo esquema, talvez o orquestrador ainda seja mais restritivo, mas a a regra deveria ficar no sistema autoat. não deve mudar com em curto prazo.

**David Alves Pereira:** Eh, inicialmente não tem como eh que a gente vai começar em shald mod assim, né, e enquanto tá rolando essas discussões. E eu acho que em shalde a gente não precisa nem de criar step nem nada, sabe?

**Marcelo Rodrigues (Marcelinho):** Boa.

**David Alves Pereira:** Porque a gente só precisa que vocês chamem a nossa aplicação antes de mandar para um para uma analista ali,

**Marcelo Rodrigues (Marcelinho):** Ja.

**David Alves Pereira:** vamos se dizer assim, né? Antes de criar o step final. Então, se a gente conseguir fazer o inality li, só para assim que der grayzone ali em trust, né? Que deu grayzone, sempre tá dando grison, né? Então, assim que ele vocês recebem a resposta de trust ali e a gente conseguir chamar a nossa aplicação, mesmo que de forma eh paralela mesmo assim, só chama e ignora o que o que a chamada que você que fez pra gente e segue o fluxo de vocês hoje,

  
  

### **00:44:30**

  

**Marcelo Rodrigues (Marcelinho):** Вот.

**David Alves Pereira:** porque aí assim a gente já consegue começar alguma coisa aqui. Eh, assim que a gente tiver pronto, né? que nem tá pronto ainda, mas assim que tiver pronto a gente consegue colocar o shalde ali pra gente só essa request mesmo, que aí a gente já consegue ir analisando, recebendo o resultado de vocês, já tendo um aprovado, reprovado e pendenciado. Claro que não devolvendo para vocês ainda, mas já publicando na fila e tal com as regras, porque aí é assim, talvez a gente consegue ter até alguma coisa mais palpável paraa discussão também depois, tipo assim, ó, a a gente tá devolvendo essas informações de edição ou esse resultado aqui com determinadas coisas e a partir daqui é a BU que vai tomar a decisão se ela vai seguir ou não. Ou é a gente que vai ter uma aplicação que vai consumir isso e vai reagir ao backoffice ali, igual um analista faz, né? Eu acho que esse tipo de decisão tá tá um pouco pro futuro na parte que eu digo de de fato ir lá e fazer dentro da BU a parada.

  
  

### **00:45:23**

  

**David Alves Pereira:** Inicialmente a gente quer muito enchadom mode até para poder estudar, ter insumo e treinar o agente mesmo assim para ele ir aprendendo ali de acordo com comprovantes novos que a gente vai pegando, esse tipo de coisa para para até ele ficar com a curácia melhor e aí talvez decidir se troca para trust, se a gente segue, mas é claro que essa discussão já tem que ir acontecendo de agora, mas para não travar a gente talvez já desse para fazer algo nesse sentido.

**Marcelo Rodrigues (Marcelinho):** Bem lembrado. Eu acho que dá e é simples mesmo. Só no autoec de lance que a gente já tem, é só colocar, já existe o lister cáfica do step creator, é só colocar um a mais ali. Quando for residence proof, análise backoffice,por exemplo, você faz ele disparar uma chamada externa. Acho que é tranquilo.

**Rodolfo Ferreira De Lima:** Ou a gente poderia ouvir esse step da L da Low application também, né? Que foi a sugestão que o Renan deu ontem.

**Marcelo Rodrigues (Marcelinho):** Então, o problema é que aí a gente perde a visão de quem tá rodando.

  
  

### **00:46:15**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho mais interessante a gente centralizar em autoect,

**Rodolfo Ferreira De Lima:** Tá, entendi.

**Renan Santos:** Mas agora só para teste,

**Marcelo Rodrigues (Marcelinho):** fazer sempre modo.

**David Alves Pereira:** is aí.

**Renan Santos:** talvez, Marcelinho, tipo, ouvir o evento de step rodar ali para ver, tipo, se eles não forem manipular nada, tipo igual eles falou de colocar nas notas, nada do tipo,

**David Alves Pereira:** Оче.

**Renan Santos:** acho que só para testar. tá? E verificar do lado deles funciona pelo evento. Se vocês já ficarem pensando em eh colocar alguma informação nas notas lá de análise que vocês fizeram eh que eu falo, manipular a lap, alguma coisa do tipo,

**Rodolfo Ferreira De Lima:** É, aí faz mais sentido a ideia do Marcelinho,

**Renan Santos:** eu concordo com o Marcelo,

**Rodolfo Ferreira De Lima:** né? Tá. Não,

**Renan Santos:** eu prefiro que fique no na no Lance.

**Rodolfo Ferreira De Lima:** verdade.

**Marcelo Rodrigues (Marcelinho):** É,

**Rodolfo Ferreira De Lima:** Entendi.

**Marcelo Rodrigues (Marcelinho):** não teria problema,

**David Alves Pereira:** Vamos o evento.

**Marcelo Rodrigues (Marcelinho):** realmente,

**Renan Santos:** É,

  
  

### **00:46:46**

  

**Marcelo Rodrigues (Marcelinho):** mas vocês já escutam,

**Renan Santos:** é que no fim o rastreio a gente não vai ter igual, cara.

**Rodolfo Ferreira De Lima:** Uhum.

**Renan Santos:** Se eles chamarem paraet los modificarem a a LAP, essa modificação da LAP tá vindo de um outro sistema que eu não tenho como saber quem é sona. A gente sabe aqui porque a gente tá conversando.

**Rodolfo Ferreira De Lima:** Sim,

**Renan Santos:** Mas

**Marcelo Rodrigues (Marcelinho):** mas a gente sabe se der erro,

**Rodolfo Ferreira De Lima:** sim.

**Marcelo Rodrigues (Marcelinho):** então Entendeu? Se der uma falha, tal, tá do nosso lado ainda,

**David Alves Pereira:** Aí

**Marcelo Rodrigues (Marcelinho):** ó, teve um problema, tal, entendeu? Tá,

**Rodolfo Ferreira De Lima:** Entendi.

**Marcelo Rodrigues (Marcelinho):** tá no controle da BU, se você olhar nesse ponto. Mas tudo bem, vocês estão rodando teste, né? Não tem problema.

**Renan Santos:** acho que as duas as duas funcionam. Daí vocês lem lá qual que é.

**Marcelo Rodrigues (Marcelinho):** Mas aqui vai jogar fora,

**David Alves Pereira:** eh,

**Marcelo Rodrigues (Marcelinho):** né? Vocês vão criar o listo dentro de step preto,

  
  

### **00:47:13**

  

**Rodolfo Ferreira De Lima:** É sim.

**David Alves Pereira:** isso é isso que eu ia falar agora.

**Marcelo Rodrigues (Marcelinho):** ele vai jogar fora depois,

**Rodolfo Ferreira De Lima:** E aí vai jogar fora.

**David Alves Pereira:** Exato. A gente vai ter que criar um lista,

**Marcelo Rodrigues (Marcelinho):** né?

**David Alves Pereira:** né, consumir aí, chamar a nossa aplicação e depois jogar tudo fora,

**Rodolfo Ferreira De Lima:** Ah,

**David Alves Pereira:** porque a gente não vai provavelmente seguir por esse caminho.

**Rodolfo Ferreira De Lima:** mas é uma Não, eu entendo, mas assim, é uma classe, né, que você vai criar ali que vai consumir,

**David Alves Pereira:** Não,

**Rodolfo Ferreira De Lima:** não?

**David Alves Pereira:** não, Rodolfo,

**Marcelo Rodrigues (Marcelinho):** TS aí.

**Mateus Malvar:** É uma infraestrutura toda.

**David Alves Pereira:** não.

**Marcelo Rodrigues (Marcelinho):** Cáfic.

**Rodolfo Ferreira De Lima:** Ah, é, eu não tinha uma visão que eu ia tá reagindo ao eu entendia que ele é, ia ter que ter a permissão para ler, né, o top. É, enfim. Tá.

**Marcelo Rodrigues (Marcelinho):** Isso permissão KFC e tem que jogar no SQS porque se tiver retrai lá dentro ele consegue

  
  

### **00:47:43**

  

**David Alves Pereira:** É, não. Aí é aí ou dentro da nossa aplicação a gente ia ter que

**Marcelo Rodrigues (Marcelinho):** lidar.

**Rodolfo Ferreira De Lima:** É,

**David Alves Pereira:** consumir e processar, né, ali de acordo com o que a gente recebe ou e depois descartar tudo isso ou ter que ter uma aplicação que chama a nossa aplicação

**Rodolfo Ferreira De Lima:** é,

**David Alves Pereira:** assim.

**Rodolfo Ferreira De Lima:** faz sentido essa daí,

**David Alves Pereira:** É,

**Rodolfo Ferreira De Lima:** essa sugestão mesmo. M.

**David Alves Pereira:** eu acho mais fácil só chamar chamar mesmo end point ali depois do grzone é mais rápido até de fazer também e e deixar ali no sei lá no numa trade separada só para vou e e colocar um

**Rodolfo Ferreira De Lima:** Ah, eu digo, mas nem

**David Alves Pereira:** log alguma coisa assim também porque aí o pessoal consegue e a gente também rastrear alguma coisa.

**Rodolfo Ferreira De Lima:** na minha visão, na minha visão, não não deveria nem ser antes nem depender do Greyzone da do desse resultado, porque se a gente quer comparar com a CAF e Trust vai lá e chama CAF, né?

  
  

### **00:48:26**

  

**Rodolfo Ferreira De Lima:** Então a gente quer fazer uma comparação, a gente teria que saber se eles aprovou,

**Renan Santos:** M. M.

**Rodolfo Ferreira De Lima:** a gente aprovou. Se eles rejeitou, a gente rejeitou. E vice-versa a gente teria teria que executar.

**David Alves Pereira:** Pode ser também.

**Marcelo Rodrigues (Marcelinho):** Ah,

**David Alves Pereira:** É, é porque hoje tanto faz, todas dão GR zone, então chamar a gente de qualquer jeito,

**Rodolfo Ferreira De Lima:** É. Aham.

**David Alves Pereira:** né?

**Rodolfo Ferreira De Lima:** Ah,

**David Alves Pereira:** Então onde a gente coloca,

**Rodolfo Ferreira De Lima:** é verdade. Tem isso também.

**David Alves Pereira:** tanto faz.

**Rodolfo Ferreira De Lima:** Verdade. Ele explicou.

**David Alves Pereira:** Mas pode ser junto na hora que tiver chamando trust ali também a chamar. Nossa, não.

**Rodolfo Ferreira De Lima:** É, eu esqueci que tudo dava com zone,

**David Alves Pereira:** A ordem dos fatores aí não altera o resultado.

**Rodolfo Ferreira De Lima:** né? Eu esqueci, mas faz sentido.

**Mateus Malvar:** Só tem mais algum ponto?

  
  

### **00:48:57**

  

**Mateus Malvar:** Eu só ia fechar aqui para para todo mundo almoçar, né?

**David Alves Pereira:** ครับ

**Mateus Malvar:** Eh, e aí eu ia só te pedir, Marcelinho, eh, se você pudesse colocar esse escopo, como que ficaria? Porque aí quando a gente tiver fechando, a gente coloca aqui numa atividade. Não que vai ser assim, né? Mas pelo menos a gente ter mapeado e quando passar para Aurélio a gente vai evoluindo a discussão ali e para pelo menos a gente ter um Vzero, né, pro nosso pro nosso teste.

**Marcelo Rodrigues (Marcelinho):** Pode deixar. Vou vou fazer aqui.

**Mateus Malvar:** Perfeito. Eu acho que pelo menos saímos bem alinhados com bons toos e shadow mode com uma versão utilizável. Beleza, gente.

**Rodolfo Ferreira De Lima:** Show.

**Mateus Malvar:** Muito obrigado aí pelo tempo.

**Rodolfo Ferreira De Lima:** Obrigado, pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Larissa Castioni:** Valeu,

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Larissa Castioni:** gente.

**Mateus Malvar:** Até mais.

**David Alves Pereira:** Beleza.

**Larissa Castioni:** C.

**Rodolfo Ferreira De Lima:** Valeu.

**David Alves Pereira:** Falou,

**Renan Santos:** Valeu,

**Rodolfo Ferreira De Lima:** Boa tarde.

**David Alves Pereira:** pessoal. M.

**Marcelo Rodrigues (Marcelinho):** Vamos.

**David Alves Pereira:** Yeah.

**Marcelo Rodrigues (Marcelinho):** No.

  
  

### **A transcrição foi encerrada após 00:50:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr