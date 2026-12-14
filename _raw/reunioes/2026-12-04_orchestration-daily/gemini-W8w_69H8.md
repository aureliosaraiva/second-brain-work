# **ð Observações**  

 dez. 4, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDRUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?usp=drive_web&tab=t.vhlgk7cohtsh) 

  
  

### **Resumo**

Reunião de alinhamento técnico cobriu atualizações de desenvolvimento com debate sobre regras de crédito e validações.  
  
**Atualizações de desenvolvimento em andamento**  
Desenvolvimento inicial focou na persistência de endereços incompletos e na adequação de subrecursos para lidar com refluxo. Testes em stage foram destravados com sucesso.  
  
**Discussão sobre limites de crédito**  
Time debateu o bloqueio de casos com IQ superior ao crédito para evitar análises manuais. Regras de alçada geraram divergências sobre a execução da etapa limiters.  
  
**Centralização de validações e reanálise**  
Equipe decidiu utilizar condicionantes baseadas nas etapas de crédito diretamente no frontend por simplicidade. Escopo de bloqueio contemplará a subcadeia de reanálise.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Restrições para IQ superior e alçadas** A adoção da regra para bloquear IQ superior ao valor do crédito e o tratamento de alçadas foram debatidos, mas a priorização e a definição arquitetural exata ficaram pendentes de discussão posterior.

  

## **Alinhada**

  - **Estratégia de bloqueio temporário no frontend** O grupo alinhou que o bloqueio de oferta e de edição de dados durante a reanálise será implementado temporariamente no frontend com base nos status dos steps de crédito.

  
  

### **Próximas etapas**

  - \[Leonardo Willers Alves Pinto\] Agendar Contexto Esteira: Marcar reunião para passar contexto da esteira para a equipe.
  - \[Mariana Munari\] Abrir PR Autorização: Finalizar e abrir pull request para permissão de edição.
  - \[Marcelo Rodrigues (Marcelinho)\] Discutir Orquestrador: Levar para discussão a necessidade de abrir exceções no orquestrador devido à concorrência em ambiente de staging.
  - \[Gustavo Bertolino\] Ajustar Cadeia Renda: Realizar ajuste na cadeia para contemplar o fluxo de troca de renda informada pelo comercial.
  - \[Renan Santos\] Confirmar Priorização: Confirmar com Tati a priorização das tarefas de bloqueio de IQ e alçadas.
  - \[Leonardo Willers Alves Pinto\] Notificar Cateló: Enviar mensagem para o time de Cateló sobre o ticket aberto para alteração do valor de HAG.
  - \[Vinicius Rodrigues\] Bloquear Seleção Oferta: Implementar trava de interface no backoffice e widget para impedir a escolha de ofertas quando os passos de análise de crédito estiverem pendentes.
  - \[Vinicius Rodrigues\] Bloquear Edição Dados: Desenvolver bloqueio de edição de informações para evitar interações não permitidas durante a cadeia de análise de crédito.
  - \[Vinicius Rodrigues\] Distribuir Tarefas Bloqueio: Alinhar com Leonardo Willers Alves Pinto as frentes de trabalho para o bloqueio de edição e de escolha de oferta.

  
  

### **Detalhes**

**Boas-vindas e Contextualização de Leonardo Willers Alves Pinto**: Vinicius Rodrigues e Leonardo Willers Alves Pinto combinaram uma agenda para mais tarde, às 12:30, para passar contexto sobre a esteira e o treinamento de harness a pedido de Renan Santos ([00:01:41](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.19zivfr6yqiz)). Vinicius Rodrigues mencionou que a agenda do dia é focada em passagem de conhecimento, enquanto Mateus Alcova e Leonardo Willers Alves Pinto debateram sobre a passagem anterior de Leonardo no time de home equity e pricing, onde atua desde maio de 2021 ([00:02:51](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.uaswl8872mh1)).

-----

**Atualizações de Desenvolvimento de Mateus Alcova e Mariana Munari**: Mateus Alcova iniciou o desenvolvimento para persistir endereços incompletos sem rejeitá-los no início da esteira, além de uma spike para avaliar os impactos dessa persistência com o uso de inteligência artificial no backoffice ([00:04:22](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.zi5s0a1r0h3q)). Mariana Munari colocou em code review a parte do BFF com as mensagens do frontend para o backoffice e troca de placa, criando também uma tarefa de autorização para permissões de edição ([00:07:02](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.tqyduh9fzlz1)).

-----

**Atualizações de Vinicius Rodrigues, Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino**: Vinicius Rodrigues finalizou a implementação para adequar o subrecurso \`cr\_analise\` a fim de lidar com refluxo, destravando testes em stage ([00:08:22](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.3zywhuxufdsd)). Marcelo Rodrigues (Marcelinho) conversou com o time de IFactory sobre o atendimento de backoffice para resolver problemas de concorrência em stage, enquanto Gustavo Bertolino revisou um PR de Rafa e puxou uma spike para avaliar pontos da camada de inteligência artificial que exigem bloqueio na escolha de ofertas durante reanálises ([00:09:17](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.yq8p723kqk0)). Gustavo Bertolino também abordou ajustes na cadeia para tratar a renda informada pelo comercial, alterando o ponteiro para disparar validação e escolha de oferta de maneira imediata ([00:12:02](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.a791s6z0ccds)).

-----

**Discussão sobre Bloqueios de IQ e Limites de Crédito**: Renan Santos relatou que o time de crédito deseja bloquear casos em que o IQ seja maior que o valor do crédito para evitar que o fluxo caia para análise manual na mesa, incorporando a questão das alçadas ([00:13:08](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.9yguk89lxk3)). A equipe discutiu como o erro ocorre atualmente na tela de oferta quando o IQ é superior ao valor disponível, gerando travamento para o cliente ([00:16:33](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.6fyrdfpevv9j)).

-----

**Debate Técnico sobre a Execução das Etapas Limiters e Proposal Plan**: Renan Santos, Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues debateram se a regra de limite de alçada deve rodar sempre antes da análise de crédito manual por meio da etapa \`limiters\` ([00:17:43](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.fbdrsurdg5ca)). Marcelo Rodrigues (Marcelinho) esclareceu que a etapa \`limiters\` é mais flexível que o \`proposal\_plan\` para permitir que a mesa faça overide, gerando divergências sobre a necessidade de rodar essa verificação em todas as análises automáticas ([00:20:00](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.mn92req3sc5s)).

-----

**Esclarecimentos sobre a Localização da Etapa Limiters**: Mateus Alcova questionou onde a etapa \`limiters\` fica armazenada, sendo esclarecido por Renan Santos e Gustavo Bertolino que se trata de uma etapa nova criada para a análise de crédito automática da zona cinzenta, localizada no mapeamento de subrecursos ([00:23:01](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.a5ya1yafu0ro)).

-----

**Diretrizes de Onboarding para Leonardo Willers Alves Pinto**: Renan Santos orientou Leonardo Willers Alves Pinto a se familiarizar inicialmente com os temas de edição de dados pessoais e de garantidores na esteira, com o objetivo de começar a auxiliar no desenvolvimento a partir da próxima semana ([00:24:29](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.btpvfmm0btkw)).

-----

**Alinhamento sobre Bloqueios de Simulações e Telas de Oferta**: Gustavo Bertolino e Vinicius Rodrigues discutiram a necessidade de bloquear simulações e telas de oferta quando houver reanálise em andamento, avaliando se a validação deve ser centralizada em \`long\_products\` para evitar regras duplicadas nos canais e no backoffice ([00:26:16](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.2znqxfc33nq6)) ([00:28:04](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.akseynd8gbuv)).

-----

**Debate Arquitetural sobre Centralização de Validações e Status de Análise**: Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues e Gustavo Bertolino debateram extensivamente se o canal proposal deve consultar \`long\_products\` ou verificar diretamente os status das etapas de análise de crédito ([00:31:08](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.762stym6jpt2)). A equipe concluiu que, por simplicidade no momento, utilizarão as condicionantes baseadas nas etapas de análise de crédito diretamente no frontend por enquanto, sem criar novos status intermediários complexos ([00:43:49](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.1kao4ukxmtav)).

-----

**Definição de Escopo de Bloqueio para Reanálise e Alinhamentos Finais**: Gustavo Bertolino confirmou que o escopo de bloqueio contempla a subcadeia de reanálise de crédito, permitindo reabrir o fluxo caso ocorra uma edição durante a validação ([00:48:32](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.uy7q5aoxv7y0)). Gustavo Bertolino também detalhou as tarefas relacionadas à renda informada, e Vinicius Rodrigues encerrou a reunião reforçando o alinhamento das tarefas e a agenda posterior com Leonardo Willers Alves Pinto ([00:50:25](https://docs.google.com/document/d/1CZcQObajWHsmM_zouWqP402YNcgukD7xRoIW8w_69H8/edit?ouid=108913238464406425154#heading=h.vlcyfevtfoa8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=yv-W9jzUwr3x1BJ4lQQuDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 4, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:01:41**

  

**Leonardo Willers Alves Pinto:** Opa,

**Vinicius Rodrigues:** Bom dia. Tudo bem?

**Leonardo Willers Alves Pinto:** bom dia e você,

**Vinicius Rodrigues:** Tudo certo. Boa, cara. O Renan pediu para te dar um banho de loja sobre autoe. Então, mais tarde a gente podia puxar uma agenda para pra gente passar um pouco do contexto, falar um pouco da esteira.

**Leonardo Willers Alves Pinto:** Pode ser. Deixa eu, eu marco aqui.

**Vinicius Rodrigues:** Pode marcar,

**Leonardo Willers Alves Pinto:** Deixa eu ver quem e de

**Vinicius Rodrigues:** pode ficar à vontade.

**Leonardo Willers Alves Pinto:** boa.

**Vinicius Rodrigues:** Tranquilo,

**Leonardo Willers Alves Pinto:** É Vinícius Rodriguez.

**Vinicius Rodrigues:** Rodrigues.

**Leonardo Willers Alves Pinto:** Vixe, mano, sua agenda hoje tá só

**Vinicius Rodrigues:** Não, sexta-feira é o dia de ficar tranquilo.

**Leonardo Willers Alves Pinto:** passagem de conhecimento. Acreditas bot treinamento harness.

**Vinicius Rodrigues:** Ah, ah, ah, tem um detalhe aí, cara. Tem dois inícios Rodrigues, não acreditas?

**Leonardo Willers Alves Pinto:** Ah, putz.

**Vinicius Rodrigues:** É,

**Leonardo Willers Alves Pinto:** É, pode. Boa.

**Vinicius Rodrigues:** é, já acontece muito o pessoal me marcar, me marcar achando que é o outro Vinícius.

  
  

### **00:02:51**

  

**Vinicius Rodrigues:** Os outros ministros também recebem um tanto de coisa minha lá, aleatória.

**Leonardo Willers Alves Pinto:** É isso.

**Vinicius Rodrigues:** Acho que um de nós vai ter que trocar o sobrenome,

**Leonardo Willers Alves Pinto:** É, é.

**Vinicius Rodrigues:** não vai ter jeito.

**Leonardo Willers Alves Pinto:** Boa. Vou marcar daqui das 12:30 aí se pode ser.

**Vinicius Rodrigues:** Pode ser. Tá ótimo.

**Leonardo Willers Alves Pinto:** Aí dá tempo. Eu tô só fechando umas coisinhas que eu tava tocando no outro time.

**Vinicius Rodrigues:** Ah, p\*\*\*\*.

**Leonardo Willers Alves Pinto:** Já tava com os PR aberto. Eu já só tô entregando só.

**Vinicius Rodrigues:** Fechou.

**Mateus Alcova:** E aí, pessoal? Bom dia.

**Vinicius Rodrigues:** Ei, Mat,

**Leonardo Willers Alves Pinto:** Opa.

**Mateus Alcova:** E aí?

**Vinicius Rodrigues:** bom dia.

**Mateus Alcova:** E aí, Léo? Beleza?

**Leonardo Willers Alves Pinto:** Na paz.

**Mateus Alcova:** Bem-vindo aí, cara.

**Leonardo Willers Alves Pinto:** Valeu,

**Vinicius Rodrigues:** Você tava em qual time antes de ir para home, Léo?

**Leonardo Willers Alves Pinto:** core components. Home equity. Não, antes de home.

  
  

### **00:03:42**

  

**Mateus Alcova:** antes de home.

**Vinicius Rodrigues:** Antes de homem.

**Leonardo Willers Alves Pinto:** Eh,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** É.

**Leonardo Willers Alves Pinto:** catalol de home.

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** tinha aconte de home,

**Mateus Alcova:** legal.

**Vinicius Rodrigues:** cara. Legal.

**Mateus Alcova:** Ah, então você tem você tem bastante contexto lá, então, pô.

**Leonardo Willers Alves Pinto:** Eh, até que sim. é que a maioria do time, tipo, que ficou, que tava mais tempo lá, ou saiu ou foi para outros times. Então vamos dizer assim,

**Mateus Alcova:** Aham.

**Leonardo Willers Alves Pinto:** dentro das outras pessoas eu era o que menos tinha contexto, mas é igual o Ronaldo falou,

**Mateus Alcova:** Aham.

**Leonardo Willers Alves Pinto:** hoje é o que você tem mais contexto. Então, sim, mas eu tô aqui na Creditas já vai fazer em maio faz do anos,

**Vinicius Rodrigues:** Ah, legal.

**Leonardo Willers Alves Pinto:** mas eu já trabalhei aqui antes,

**Mateus Alcova:** Legal.

**Leonardo Willers Alves Pinto:** tá? Entrei como estágio em 2020 1,

**Vinicius Rodrigues:** Hum.

**Leonardo Willers Alves Pinto:** é 21.

  
  

### **00:04:22**

  

**Mateus Alcova:** Que legal,

**Vinicius Rodrigues:** Ó,

**Mateus Alcova:** cara.

**Vinicius Rodrigues:** legal.

**Leonardo Willers Alves Pinto:** Aí eu era do time de Pricing.

**Mateus Alcova:** Legal.

**Vinicius Rodrigues:** Ah.

**Mateus Alcova:** Olha, você em home equity lá, você trabalhava com a Thaí?

**Leonardo Willers Alves Pinto:** Qual tá isso?

**Mateus Alcova:** Com a Thís, né? Catali. Legal. Eu vi que ela saiu de licença maternidade para cara.

**Gustavo Bertolino:** Bom dia.

**Leonardo Willers Alves Pinto:** saiu.

**Gustavo Bertolino:** Bom dia, pessoal.

**Leonardo Willers Alves Pinto:** Bom dia,

**Vinicius Rodrigues:** Bom dia, que falta só o Marcelinho, mas eu já vou começar. Renan e Tati, eles não costumam. aparecendo na sexta. Boa. Vamos lá. Com Raul aqui. Pega com as mesmas tarefas. Vou pular para você, Mat.

**Mateus Alcova:** Com certeza. Beleza. Bom, aqui do meu lado, pessoal, eu iniciei então eh a tarefa lá sobre o endereço, né? A gente tentar persistir endereços incompletos e não eh e não rejeitá-los bem no início ali da nossa esteira. Eh, então eu iniciei de duas formas ali, tá?

  
  

### **00:05:46**

  

**Mateus Alcova:** Acho que Products,

**Leonardo Willers Alves Pinto:** M.

**Mateus Alcova:** conforme o Renan apresentou pra gente ontem, já tava bem claro ali. Então, já iniciei esse desenvolvimento e também iniciei uma spy que eh tentando ao máximo eh ver se perguntando para motores se o endereço persistir ali de uma eh em completo até que o IC, né, que problemas a gente pode ter, tá bom? Então acho que envolve até IA também sobre o backoffice. Pelo que eu vi numa trad lá, eles ah eles querem colocar IA para provar para provar ali também a parte do endereço. Então eh acho que usando Trush também, alguma coisa assim.

**Vinicius Rodrigues:** Угу.

**Mateus Alcova:** E aí foi até uma trad que o Ronaldo abriu. O assunto era comprov o o endereço de de vínculo, acho. Eu esqueci o tema ali agora, mas eh no fim até desenrol eh desenvolveu bastante, tiveram umas reuniões e eu passei o contexto para Iá e ela pegou algo interessante ali também sobre isso aí, sabe? E aí eu já mandei para que tem relação com risco e tal.

  
  

### **00:07:02**

  

**Mateus Alcova:** Aí eu centralizei tudo na trad ali para motores, tá? Em resumo, essa spike visa então vê se não tem nenhuma problema ali de seguir, né, com endereço incompleto até aqui o IC e sigo ali em LC já fazendo desenvolvimento, tá? É isso.

**Vinicius Rodrigues:** Oh. Mari

**Mariana Munari:** Bom dia. Eu acabei de colocar em COD review a parte do BFF e aí a questão do das mensagens também do fronte, tudo completinho, que é a parte do backoffice ou da troca de placa, né? E aí eu abri alguns PRs, já estão com evidências também. Aí eu vou mandar para vocês já no canal. E paralelo, eu criei também uma tarefa de do autorization, que é para colocar a permissão, pessoal conseguir ver a parte de edição. E aí eu só não puxei ela para desenvolvimento ainda, mas eu já tô analisando para abrir o PR também, porque ela é mais simples, né? Só uma linha. E é iso.

**Vinicius Rodrigues:** Boa. Muito bom. Bem, eh, então eu já finalizei ali a implementação da adequação do subcurso CR análisis para poder lidar com refluxo.

  
  

### **00:08:22**

  

**Vinicius Rodrigues:** Então, te destravo aí, tá gas? Eh, mandei, acabei de o do propos acabei de mandar ali para review. Depende do, depende do do time de, mas já dá para testar, tá? Já dá para mandar para stage, conseguir fazer alguns testes e aí fico livre para pra próxima tarefa aí, tá? E no pós dele a gente vê aí as prioridades e ver quem eu posso apoiar. Deix fechou.

**Gustavo Bertolino:** О.

**Marcelo Rodrigues (Marcelinho):** Desculpa, você finalizou aquela lá, então, do a permissão de edição. É,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** acabou de Uhum.

**Vinicius Rodrigues:** Isso. O subcurso agora recebe o an ID. A, aí ele já sabe lidar com refluxo, né? Se vi um an ID diferente, ele sabe que é uma nova análise de crédito, ele permite.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Vinicius Rodrigues:** Caso se se que se vier o mesmo ID,

**Marcelo Rodrigues (Marcelinho):** Valeu.

**Vinicius Rodrigues:** aí ele tem que ele vai tratar aí da potência, né?

**Marcelo Rodrigues (Marcelinho):** Show. Muito bom.

**Vinicius Rodrigues:** Fechou. Renan.

  
  

### **00:09:17**

  

**Vinicius Rodrigues:** Não tem nada. Vai lá, Marcelinho. Ja.

**Marcelo Rodrigues (Marcelinho):** Então, eu tô tratando agora outros assuntos aqui em paralelo. Conversei lá com o time do de I Factory lá da parte de atendimento de backoffice.

**Gustavo Bertolino:** О.

**Marcelo Rodrigues (Marcelinho):** Eh, entendi a solução lá. Eles estão no caminho, tá? Só mudaram algumas coisas. Eu só vou reorganizar direito para entender, V ali. Eh, eu acho que a solução era o que a gente tinha conversado, é que acho que eles cadenciaram porque eles estavam com problema de muita concorrência em stage. Por isso que ficou confusa a solução. Eh,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** porque eh assim eh tá com muita concorrência, a gente também precisava resolver isso daí, né? Eh,

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** o orquestrador toda hora você sobe um negócio, você perde o preview, você não consegue testar. Enfim, esse é outro assunto também que eu vou ver se eu levo lá pra gente conversar ali para ver se a gente abre alguma exceção

  
  

### **00:10:05**

  

**Vinicius Rodrigues:** sim, sim.

**Marcelo Rodrigues (Marcelinho):** aí.

**Vinicius Rodrigues:** Boa,

**Marcelo Rodrigues (Marcelinho):** Mas é isso. Tô focado nesses daí para dar atenção para eles que estão quatro dias parado lá, coitado.

**Vinicius Rodrigues:** boa. Aí, mas daí tu vai conseguir então revisar, revisar até o fim, né, não é Marcelinho para aprovar o PR.

**Marcelo Rodrigues (Marcelinho):** Isso é,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** por enquanto eles estão subindo tudo desligado,

**Vinicius Rodrigues:** beleza.

**Marcelo Rodrigues (Marcelinho):** tá? Então a gente faz essa revisão aí para entender o que tá sendo claro, né, colocado de solução, mas ele vai subir desligado também.

**Vinicius Rodrigues:** Boa. Ah, não. Maravilha. É, realmente ficou ficou um pouco confuso para mim, por isso que eu deleguei para você, falei: "Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Vinicius Rodrigues:** olha isso aí, porque tá tá diferente."

**Gustavo Bertolino:** É, em parada da NR também tá subindo eh PRS lá no orquestrador também. Aí eu fiz um fiz um code review lá da Rafa.

**Marcelo Rodrigues (Marcelinho):** também tem bastante por

**Vinicius Rodrigues:** Boa gaz.

**Gustavo Bertolino:** Boa. Essa encode review é a spike que eu puxei lá para entender os pontos lá da camada de a que precisa fazer ali.

  
  

### **00:11:03**

  

**Gustavo Bertolino:** Eh, dado que a gente tem vai ter que vai ter aquele bloqueio, né, do da escolha de oferta. Então, paraa também não vai poder mostrar. Então, puxei eles para entender isso lá na trad de Prodtec. Também aproveitei para entender se a IA faz alguma edição de dados dos mesmos dados que disparam o os refluxos aqui. Então, a princípio não fazem, mas aí o Renan entrou com uma solução mais simples do tipo, ó, vamos bloquear a IA por enquanto para para essas edições para facilitar o nosso fluxo. E também o Aurélio ele pontuou alguns pontos de risco de segurança lá na IA, nessa camada de a mexendo em dados, tá? Isso. Nada mais simples do que não fazer, né? Exato. Então, entendo que a gente vai permanecer com bloqueio ali de oferta e aí teria que ver se, tipo, se não tiver edição de dados, beleza, mantém como tá, mas se tiver alguma edição, a gente também pedir lá para eles bloquear Yeah. que a área de sedção, tá? Então eu vou seguir nessa linha.

  
  

### **00:12:02**

  

**Gustavo Bertolino:** E aí as outras as outras tesques ali é justamente ajuste da cadeia para contemplar já o fluxo que a gente alinhou e que tá ali também na tradem consultar, tá? E fazer a aquela troca de renda informada pelo comercial, toda vez que ele trocar a renda, aquilo já mudar o ponteiro ali da da renda informada, tá? da renda lá naquele sobre recurso lá que tem um ponteiro, porque isso vai intrigar tanto a validação como a escolha de oferta de novo com o proposal play, proposal choice sendo encadeado de maneira imediata. E é isso aí. Tem as tarefas de bloqueio de backoffice que aí o Vini talvez a gente já possa meio que paralelizar isso, tá?

**Vinicius Rodrigues:** Boa. Pode ser. É bom que dá uma vazão legal aí pra renda, né?

**Gustavo Bertolino:** Isso aí.

**Vinicius Rodrigues:** Mas eh acho que deixa,

**Gustavo Bertolino:** Aí tem a gente pode ter falando no post dele, tipo, eu a princípio eu pensei em bloquear no widget e no backofice, mas talvez possa ser em um ponto único ali, sabe?

**Vinicius Rodrigues:** pô, ia falar sobre isso também,

  
  

### **00:13:08**

  

**Gustavo Bertolino:** Вот.

**Vinicius Rodrigues:** então a gente discute a solução ideal no pós dele. Pô, acho que do board fechamos mais algum ponto, pô. Renan quer dar algum recado?

**Renan Santos:** Sim, daquela trad lá, Vini, que a gente tava tratando lá com crédito, que eles estão querendo eh dizer que não dá para subir, tá? A gente provavelmente vai sair com uma tarefa dali mesmo. Conversamos com a Tati agora, então ela concordou com bloquear o IQ maior que o valor do crédito. Eh, e a gente já colocaria no bolo aquela questão das alçadas, tá? A gente ainda vai conversar sobre a priorização disso. Eh, então, que que eu posso te dizer? E agora é o que vocês combinaram aí,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** a priorização é você ajudar o Gustavo ali com as teses pra gente desovar o edição de dados mais rápido, mas pode ser que hoje ainda a gente mude fale: "Putz, eu preciso de uma ação para isso, porque isso impediria a gente de aumentar o volume." Então é só confirmar com a TAT ali sobre

  
  

### **00:14:07**

  

**Renan Santos:** eh se a gente vai puxar agora, vai esperar até segunda, quanto tempo a gente espera ali para falar, porque ainda tem questão de negócio para tratar, tá? ainda tem dúvida de negócio ali para alinhar. Eh, enfim, mais para deixar no ar, tá? Pode ser que mude aí o Vini iria focar nisso, tá?

**Vinicius Rodrigues:** Boa. Não, fechou ali. É, é aquela a regrinha IQ e IQ maior do que máximo. Não ir pra mesa é relativamente simples, tá? Eh,

**Renan Santos:** Вот.

**Vinicius Rodrigues:** é que a não achar até porque proposal vai ter que buscar aquisition para pegar o valor de Q. Eh, agora sobre a alçada aí eu já eu já não se já não sei, já não tem muito contexto, mas aí a gente se alinha.

**Marcelo Rodrigues (Marcelinho):** e funcionaria tá no limit. Então,

**Vinicius Rodrigues:** Então, é aí que aí que é importante diferenciar o que eles querem lá.

**Gustavo Bertolino:** Всё.

**Vinicius Rodrigues:** é o é os o que eles querem é que os casos de gray zone em crédito, eh, não vá paraa mesa.

  
  

### **00:14:59**

  

**Vinicius Rodrigues:** Se o IK for modo que o máximo, simples, é é exclusivo desse fluxo de grayone em crédito.

**Marcelo Rodrigues (Marcelinho):** Então, limiters.

**Vinicius Rodrigues:** Agora isso limite funcionaria bem.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Agora,

**Marcelo Rodrigues (Marcelinho):** então beleza.

**Vinicius Rodrigues:** se for uma regra geral que se aplica até até para todos os casos, aí a gente tem que pensar na isso.

**Marcelo Rodrigues (Marcelinho):** Colocar no play também.

**Vinicius Rodrigues:** Teria que ser que é o Exato. Exatamente, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Era para que a gente tava discutindo

**Vinicius Rodrigues:** Exatamente. O Pl também é o é o plan também é o gate antes de liberar pro cliente uma oferta ou seguir no fluxo, né?

**Gustavo Bertolino:** É isso. Inclusive, eu coloquei lá na trad do bloqueio de bloqueio de telas de oferta quando tiver a reanálise rodando, né? Então tem que incluir o plan ali como condicionante, né?

**Vinicius Rodrigues:** Bele, fechou.

**Renan Santos:** Mas acho que dá para simplificar, Marcelinho. só não cair pra mesa que acho que é a dor deles lá, porque o crédito não tá,

**Marcelo Rodrigues (Marcelinho):** Isso é isso.

  
  

### **00:15:49**

  

**Renan Santos:** o crédito não tá preocupado que o lead com IQ maior vai seguir na este,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** estão preocupado que vai dar trabalho, tipo, vai cair na mesa,

**Gustavo Bertolino:** Vai dar trabalho para eles,

**Vinicius Rodrigues:** Isso na mesa.

**Renan Santos:** eles tem é

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** E por quê? Porque na mesa hoje eles já rejeitam. Se aparecer lá maior do que o que eles conseguir liberar, baseado nos limitadores, eles vão rejeitar.

**Marcelo Rodrigues (Marcelinho):** Então, mas só que assim, idealmente também teria que rejeitar no outro, né? Porque senão vai quebrar na calculadura.

**Renan Santos:** idealmente. Sim, se crédito sempre rejeita Q, tanto automático quanto manual, deveria sempre rejeitar.

**Vinicius Rodrigues:** Mas é que tem um detalhe, na na primeira tela de oferta, a gente ainda não considera e qu e ainda não entra como débito.

**Marcelo Rodrigues (Marcelinho):** Ah, então

**Renan Santos:** Considera,

**Vinicius Rodrigues:** Já tá considerando que

**Renan Santos:** já a tela quebra se tiver o IQ maior do que a o valor disponível ali.

**Vinicius Rodrigues:** Ah, bom ponto.

  
  

### **00:16:33**

  

**Vinicius Rodrigues:** É que mesmo, cara. Sério?

**Renan Santos:** É,

**Vinicius Rodrigues:** Eu achava que só tinha entrado o débito e só e só na telinha de revisão.

**Marcelo Rodrigues (Marcelinho):** Ja. Yeah.

**Renan Santos:** não, não. E a gente alterou também e teve esse problema.

**Marcelo Rodrigues (Marcelinho):** Oferta

**Renan Santos:** Aí a gente já com um erro lá,

**Vinicius Rodrigues:** Ah, putz,

**Renan Santos:** tipo uma tela mostra.

**Vinicius Rodrigues:** verdade. Foi a Maro que puxou. Lembrei desse, lembrei desse ajuste.

**Gustavo Bertolino:** Isso na tela de revisão,

**Renan Santos:** Isso de oferta de oferta a gente dar o

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Não, na tela de oferta.

**Gustavo Bertolino:** Ah, de oferta.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** de V.

**Mateus Alcova:** de oferta. É,

**Renan Santos:** erro.

**Vinicius Rodrigues:** é, eu lembro que é esse.

**Mateus Alcova:** acho que você tinha não,

**Vinicius Rodrigues:** Pode falar, pode falar.

**Mateus Alcova:** o Renan tinha até testado na esena antiga também, né? O comportamento não era Renan?

**Vinicius Rodrigues:** Isso é verdade.

**Mateus Alcova:** Você tinha compartilhado causa disso.

**Renan Santos:** Isso.

  
  

### **00:17:00**

  

**Renan Santos:** Uhum. É, a gente meio que seguiu o esquema que tinha lá.

**Vinicius Rodrigues:** É exato. É, hoje vai quebrar e o cliente frustrado, tá? Porque a tela simplesmente não não funciona,

**Gustavo Bertolino:** É aí isso que ia perguntar. O cliente fica ali tipo travado.

**Vinicius Rodrigues:** tá? É,

**Renan Santos:** Ele fica travado, se eu não me engano. Não sei se lembra, Mário, a gente deu uma opção dele falar com com WhatsApp, né,

**Gustavo Bertolino:** Comercial.

**Renan Santos:** para ele entrar em contato, alguma coisa assim,

**Vinicius Rodrigues:** é, tem um botãozinho

**Renan Santos:** que daí alguém pode oferecer para ele uma segunda garantia que vai ser basicamente um descarte porque não tem ainda e também não dá para ajustar o que se ele errou.

**Gustavo Bertolino:** Eh M.

**Renan Santos:** Então no fim não solucionando nada, mas enfim, tá lá,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** pode falar comigo.

**Marcelo Rodrigues (Marcelinho):** é mais fácil a gente descartar logo e pronto.

**Renan Santos:** Hoje é mais fácil cartar, mas aí é f\*\*\* porque as duas regras não combinam, né, Marcelinho, porque uma regra vai ser vai ter que ser proposal, porque tem que ser pós toda análise ali, né, antes do perca, teria que ficar ali.

  
  

### **00:17:43**

  

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Renan Santos:** E a e o segundo não não só para análise manual, né, também para automática. E a segunda de alçada, ela é mais específica só para manual. É só quando cai para não pior, pior que não também, cara. Não é só quando da GRE na política de crédito,

**Marcelo Rodrigues (Marcelinho):** Mas, mas aqui tá Right.

**Renan Santos:** é

**Marcelo Rodrigues (Marcelinho):** Ah, assim, os qualquer toda essa solução tá dentro de uma proposal. Eu não vejo um problema da gente ter um método lá que você chama nas duas, os dois steps,

**Renan Santos:** Entendi, entendi.

**Marcelo Rodrigues (Marcelinho):** uma regra que tá aqui e tá lá.

**Renan Santos:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** Concorda?

**Renan Santos:** Se o se o proposal se o proposal tiver,

**Marcelo Rodrigues (Marcelinho):** Confere aí.

**Renan Santos:** o liv pode usar do proposal ou a mesma regra,

**Marcelo Rodrigues (Marcelinho):** Ко?

**Renan Santos:** tá? Mas é que eu tô pensando que o a limitação para alçada também tem que rodar sempre, porque hoje o problema é que a análise de crédito ela prova, mesmo que seja um valor maior que deveria cair para uma análise de mesa.

  
  

### **00:18:31**

  

**Renan Santos:** Então ela aprovada ou não, a gente vai ter que rodar uma etapa para decidir se vai pra mesa. Por isso que eu falei do limiter lá, tipo, ele não deveria mais ser especificamente para quando a gente cai pro pro coiso, ele deveria rodar sempre e ele poderia aplicar as duas regras.

**Marcelo Rodrigues (Marcelinho):** Não, mas então é que o o na verdade é assim, proposal plan e limita, só com uma nuance que é o quê? O limiters ele é mais flexível e ele permite que algumas extrapolações de limitadores possam passar por ele para justamente a mesa conseguir aprovar, entendeu?

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** Então eles são iguais.

**Renan Santos:** sem problema.

**Marcelo Rodrigues (Marcelinho):** Propos põe cois são step praticamente iguais.

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** Ele só é mais frouxinho porque senão você não consegue fazer a mesma provavel,

**Renan Santos:** Tá. É que aí é eu é é que meu ponto é meu ponto é ordem

**Marcelo Rodrigues (Marcelinho):** não consegue fazer a mesma a ordem.

**Renan Santos:** mesmo. Eu preciso que antes da análise de crédito manual, antes de acionar uma análise de crédito manual, eu faço essa validação.

  
  

### **00:19:28**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Certo.

**Renan Santos:** Em todos os casos.

**Marcelo Rodrigues (Marcelinho):** Limits. Limiters.

**Renan Santos:** Não pode ser um limites, mas em todos os casos.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Paraa grayone ou para aprovação de crédito.

**Marcelo Rodrigues (Marcelinho):** Então, para aprovação de crédito, aí você faz no propósito

**Renan Santos:** Não, não.

**Vinicius Rodrigues:** Limiter é exclusivo quando você recebe o GRON em crédito.

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** Mas pensa assim, ó. Eu vou ter uma uma crédito aprovado para um lead que o ticket dele é 100.000.

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** Certo?

**Renan Santos:** Eu preciso jogar pra mesa.

**Vinicius Rodrigues:** Certo.

**Renan Santos:** Foi aprovado. Prest.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Eu preciso jogar pra mesa. Onde fica essa regra?

**Marcelo Rodrigues (Marcelinho):** Limits.

**Vinicius Rodrigues:** Propós ele foi não,

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** Não vou jogar pra mesa.

**Vinicius Rodrigues:** ele foi aprovado.

**Renan Santos:** Lodou porque foi aprovado na análise automática de

**Marcelo Rodrigues (Marcelinho):** Limit.

**Vinicius Rodrigues:** Ele foi aprovado na em crédito na na análise automática.

  
  

### **00:20:00**

  

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** crédito.

**Marcelo Rodrigues (Marcelinho):** proposal.

**Vinicius Rodrigues:** Proposo pleno.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Só que se ele for proposal plan, eu vou ter que voltar para voltar para Ron.

**Marcelo Rodrigues (Marcelinho):** Grezone, né? Isso é o ponto do Greyzone. É exato.

**Vinicius Rodrigues:** Ah, porque se for meor calçada você não vai rejeitar,

**Marcelo Rodrigues (Marcelinho):** Entendeu?

**Vinicius Rodrigues:** você quer mandar pra mesa.

**Marcelo Rodrigues (Marcelinho):** É

**Renan Santos:** É para mandar pra mesa,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** né?

**Vinicius Rodrigues:** não.

**Renan Santos:** Para rejeitar.

**Vinicius Rodrigues:** E aí é uma cadeia nova.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Mexe no orquestrador é diferente.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** Sim.

**Marcelo Rodrigues (Marcelinho):** Por isso que é realmente por isso que a gente precisa discutir isso daí para ver se não dá para otimizar,

**Vinicius Rodrigues:** É exato.

**Renan Santos:** Eu falei isso.

**Gustavo Bertolino:** que é o que que é o lance do step novo lá que vocês sugeriram no início,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** né?

**Renan Santos:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** Então nós é que tá,

  
  

### **00:20:28**

  

**Gustavo Bertolino:** no step separado.

**Marcelo Rodrigues (Marcelinho):** será? Será que precisa mesmo?

**Vinicius Rodrigues:** E é acho um GR zone proposal play, né? Opa, pera aí.

**Marcelo Rodrigues (Marcelinho):** É isso.

**Vinicius Rodrigues:** Não consegui validar. A mesa vai ter que fazer isso por mim.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** Aí cai na mesa.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Eu acho que é só um grazinho proposal plan porque assim o limite

**Renan Santos:** Plan volta pra mesa.

**Gustavo Bertolino:** volta pra mesa.

**Renan Santos:** Mesa prova volta para plano.

**Marcelo Rodrigues (Marcelinho):** volta não,

**Gustavo Bertolino:** Isso é um refluxo.

**Marcelo Rodrigues (Marcelinho):** não volta. Aí ele não passa no proposal plan. Ah,

**Renan Santos:** Passa.

**Marcelo Rodrigues (Marcelinho):** quando a mesa prova ela grava.

**Gustavo Bertolino:** passa de novo.

**Marcelo Rodrigues (Marcelinho):** Não grava. Ah, ele passa de novo.

**Vinicius Rodrigues:** É, passa de novo,

**Marcelo Rodrigues (Marcelinho):** Eu não lembro disso.

**Vinicius Rodrigues:** porque a gente tem que registrar o valor máximo liberado na Lap.

**Marcelo Rodrigues (Marcelinho):** Boa. Isso.

**Renan Santos:** Por isso que eu falei Para para mim,

  
  

### **00:20:58**

  

**Vinicius Rodrigues:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Renan Santos:** se o Limiters é igual ao proposal plan, eu podia rodar sempre o Limits e ele toma essa decisão de jogar pra mesa. E o proposal pleno fica só quando tá tudo certo já de aprovação.

**Marcelo Rodrigues (Marcelinho):** Não, mas não pode. Por quê? Por que que ele é diferente? Porque eu preciso saber se eu já tô ele derivando pra Grayzone. Se eu já tô derivando para Grayzone, quer dizer que eu tô indo pra mesa. Então eu posso afrouxar aqui o CR, entendeu? Eu posso fazer vista grossa na LTV,

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** eu posso mandar com LTV estourado.

**Renan Santos:** mas a o o limetro chega a gravar na lap. Então os dados,

**Vinicius Rodrigues:** Não, não grava.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Não, o Limiter só valida se não estourou.

**Renan Santos:** Não grava.

**Marcelo Rodrigues (Marcelinho):** Ó, estouri CR operação. Ah, estouri descarta. Estourou LTV. Ah, só LTV não pode passar, então.

  
  

### **00:21:39**

  

**Marcelo Rodrigues (Marcelinho):** Mas o proposal play, se estourar LTV, ele descarta, entendeu? Porque ele é uma aprovação automática. Ele é um afrouxamento, o Limiter é só um afrouxamento para conseguir assim o que a mesa consegue fazer de overhide, ele tem que deixar passar.

**Renan Santos:** Tá.

**Marcelo Rodrigues (Marcelinho):** É um proposal plan com permissão de fazer overhide pra mesa,

**Renan Santos:** Beleza. Acho que a análise é essa aí,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renan Santos:** tá? Você não me convenceu ainda que eu não posso rodar da análise de crédito automático. Para mim continua podendo rodar. Tudo que você falou podia rodar numa boa. Porque se ele passar,

**Vinicius Rodrigues:** É,

**Renan Santos:** o propósito plano vai ser o blocker depois.

**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim. É, é que você vai rodar à toa, né? Mas beleza,

**Vinicius Rodrigues:** é, é, é,

**Marcelo Rodrigues (Marcelinho):** entendi o ponto.

**Vinicius Rodrigues:** é, é porque teoricamente esse cara ele tá aprovado só o valor liberado que tá acima da alçada. E aí a mesa é que tem que tratar, né?

  
  

### **00:22:18**

  

**Vinicius Rodrigues:** Mas ele não é um GRone de crédito,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** ele é um caso que pediu um valor mais alto do que deveria, do que a gente libera automaticamente.

**Renan Santos:** Exato. Porque é porque a análise de crédito não consegue fazer aí o limite, esse limite a gente conseguiria um complemento para análise de crédito para decidir se joga ali.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Mas enfim, pode ser uma step nova, a gente pode revisar depois. Mas só vocês entenderam a ideia ali,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** isso que tá em discussão para esses dois cenários, IQ e alçadas. Aí tem um terceiro cenário que ainda não veio e quando vier isso resolveria também esse outro cenário ali de que é mais ambulatório, tá? Mas esse eu não vou entrar no detalhe que ainda tá meio cru.

**Mateus Alcova:** Ô turma, esse limits, ele fica guardado onde? Só para entender.

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** dentro do sobre recurso.

**Renan Santos:** Limiters é uma step,

**Marcelo Rodrigues (Marcelinho):** Não é mais sete só isso.

**Renan Santos:** Mateus,

**Vinicius Rodrigues:** step

  
  

### **00:23:01**

  

**Mateus Alcova:** É uma step.

**Gustavo Bertolino:** Ah, tá.

**Renan Santos:** uma steps é o dá,

**Gustavo Bertolino:** Enquanto é

**Mateus Alcova:** Qual step que é?

**Renan Santos:** dá, tem lá no no mapeamento,

**Mateus Alcova:** É o Deixa eu pegar aqui minha planilha,

**Marcelo Rodrigues (Marcelinho):** Legal.

**Vinicius Rodrigues:** a panel.

**Renan Santos:** mas é uma step nova que a gente criou que é análise de crédito da Grezone. Só falei crédit,

**Mateus Alcova:** ó.

**Renan Santos:** análise de crédito da Grezone,

**Mateus Alcova:** CR, que chique.

**Renan Santos:** falar credit.

**Mateus Alcova:** Ah, ã,

**Marcelo Rodrigues (Marcelinho):** ti falar tá baixar credit limits.

**Mateus Alcova:** é créditálises.

**Renan Santos:** Isso.

**Mateus Alcova:** Crédit análises.

**Gustavo Bertolino:** credit limits,

**Renan Santos:** Quando análise de crédito,

**Marcelo Rodrigues (Marcelinho):** Crédit limit iso

**Gustavo Bertolino:** análise automática.

**Mateus Alcova:** Ah, legal.

**Renan Santos:** quando análise,

**Mateus Alcova:** Então, ele fica aqui dentro. É uma Tá.

**Marcelo Rodrigues (Marcelinho):** às vezes parece suples, não, né? falar inglês, português, não sabe.

**Renan Santos:** vou misturar ali, começar a falar baby aqui no final.

**Mateus Alcova:** Ah, é credit limiters análises. É isso, né?

**Renan Santos:** Isso,

  
  

### **00:23:40**

  

**Mateus Alcova:** Automática.

**Renan Santos:** a crédito,

**Gustavo Bertolino:** Yes.

**Mateus Alcova:** Ah,

**Renan Santos:** crédito automático da Grayzone.

**Mateus Alcova:** tá.

**Renan Santos:** Quando na Grayzone a gente roda uma step de bassen, que é um outro nome lá, bassem, alguma coisa. Depois roda essa, depois vai para bex essa sequência.

**Marcelo Rodrigues (Marcelinho):** E precisar

**Mateus Alcova:** Ah, legal, cara.

**Renan Santos:** Tô precisando fazer uma uma review, hein, cara.

**Marcelo Rodrigues (Marcelinho):** review dessa parada.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Mas dia revio que Tá vindo

**Mateus Alcova:** Так.

**Marcelo Rodrigues (Marcelinho):** Да.

**Vinicius Rodrigues:** mudou. Yeah.

**Mateus Alcova:** Nossa,

**Gustavo Bertolino:** É,

**Mateus Alcova:** mudou muito isso aqui.

**Marcelo Rodrigues (Marcelinho):** Credito análise.

**Mateus Alcova:** Entrou faz uns dias já, né? Eu esqueci de olhar essas ETPs novas,

**Renan Santos:** não,

**Gustavo Bertolino:** inclusive eu vou eu,

**Renan Santos:** mas é difícil.

**Mateus Alcova:** cara.

**Gustavo Bertolino:** inclusive eu vou atualizar esse desenho aqui, ó, porque tá esse desenho é legal para entender o fluxo macro, Mat. Aí dá para pegar fácil esses esses pontos.

**Mateus Alcova:** Boa.

**Renan Santos:** Boa. Eu vou pular para outra aqui. Aí, Léo, eh, o V procurar, eu já procurou para trocar uma ideia aí sobre explicar um pouquinho como que a gente segue aqui.

  
  

### **00:24:29**

  

**Renan Santos:** Eh, não é um buny oficial que a gente não tem, né, alguém para ficar tipo toda semana, mas ele pode ter te apoiar ali no começo. E de tesque, cara, se quiser já explorar alguma coisa, essas que o Gustavo tá tocando, tá tocando ali, tem um volume grande já de coisa ali. Dá para você começar a pegar o contexto da edição, que é o tema que a gente tá tocando agora, que é edição de dados. Eh, basicamente de dados de person, mas tem muita regrinha de negócio de auto, que é interessante esse familiarizar primeiro ali, tá? Acho que seria o tema principal. Aí na sequência o próximo tema que a gente puxaria seria de garantidor, o um tema maior, né, que seria mais tes legal você começar a entender, mas esse tem em home, né, seria o participantes de home lá. Aqui para nós é o garantidor que a gente chama o nome, né, que é mais participantes. Aqui no caso é um só. A gente tem sempre um participante a mais que é o, esqueci o nome que usa lá, o oficial lá, porque não é o garantidor, o avalista, sei lá qual que é o nome que a gente usa, que é a pessoa que é dona do veículo.

  
  

### **00:25:23**

  

**Renan Santos:** A pessoa que é dona do veículo, eh, não é a pessoa que tá solicitando empréstimo, basicamente é isso, mas ela tem um parentesco que a gente ser. Então são esses temas aí que acho que é legal você começar a se familiarizar da parte de negócio que a partir da próxima semana você já conseguia já tá ajudando no desenvolvimento. Então acho que hoje é mais foco mesmo em pegar contexto de de negócio do time aqui, como é que a gente se se organiza, tá? Qualquer dúvida me chama também e o pessoal aqui, todo mundo tá sempre responde lá no canal, tá? Não vai ser igual de home que você manda às vezes e eu demoro um tempão lá porque eu demoro para chegar aqui. A galera mais eu vou ter que ir para outra aqui daí pessoal é comigo, Gustavo? Não, né?

**Gustavo Bertolino:** Ah, tipo, aquelas tarefas de de IA, a gente delega para eles ou a gente vai puxar viaers aquela tarefa de bloqueio da da escolha de proposta, porque aquilo vai ter que ter um bloqueio, né?

**Renan Santos:** Toqueio de escolha de proposta.

  
  

### **00:26:16**

  

**Gustavo Bertolino:** Escolha de oferta.

**Renan Santos:** Eu acho que, cara, tem, confirma se eles deixam alterar a oferta depois lá pela IA hoje, porque eu acho que eles não, a Ia ela faz sequencial, ela escolhe oferta, ela considera como uma step, segue.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Eu não sei se ela fica voltando.

**Marcelo Rodrigues (Marcelinho):** mas não é não é escrita.

**Gustavo Bertolino:** Mas isso

**Marcelo Rodrigues (Marcelinho):** A consulta também tem que ser bloqueada. Se ele perguntar para Iô, me fala as condições.

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** Aí eu vou responder.

**Renan Santos:** entendi.

**Vinicius Rodrigues:** Isso é acho que essa leitura, essa simulação,

**Renan Santos:** Ali.

**Vinicius Rodrigues:** quem tem que bloquear somos nós, porque nós que conhece a regra de do de quando e quando pode e quando não pode, né?

**Marcelo Rodrigues (Marcelinho):** E direto na fonte,

**Renan Santos:** Mas aí o problema que eu falei,

**Marcelo Rodrigues (Marcelinho):** né? na consulta. Yeah.

**Renan Santos:** a gente bloqueia nas pontas hoje, a gente bloqueia no backofice e não no long products. Não tem como a gente aplicar uma regra pros dois,

  
  

### **00:26:53**

  

**Vinicius Rodrigues:** E eh não é porque eh você a gente pode bloquear no proposo dele fazer a simulação.

**Renan Santos:** né? Ah,

**Gustavo Bertolino:** É isso.

**Renan Santos:** perfeito.

**Marcelo Rodrigues (Marcelinho):** Is

**Vinicius Rodrigues:** Porque hoje MCP faz propô.

**Renan Santos:** Melhor isso,

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** Vamos trocar ideia aqui então já sobre isso.

**Renan Santos:** melhor.

**Gustavo Bertolino:** V.

**Vinicius Rodrigues:** Fechou. Fechou.

**Renan Santos:** Boa. Valeu,

**Gustavo Bertolino:** É isso.

**Renan Santos:** pessoal.

**Vinicius Rodrigues:** Valeu.

**Leonardo Willers Alves Pinto:** Ô,

**Renan Santos:** M.

**Leonardo Willers Alves Pinto:** ô, Renan, só te avisando. Ah, putz,

**Gustavo Bertolino:** Isso.

**Leonardo Willers Alves Pinto:** deixa depois eu falar,

**Gustavo Bertolino:** Já foi.

**Leonardo Willers Alves Pinto:** eu mando para ele.

**Vinicius Rodrigues:** Pô, que clima, hein, cara? Renan é assim,

**Marcelo Rodrigues (Marcelinho):** caramb Helena.

**Vinicius Rodrigues:** pô.

**Marcelo Rodrigues (Marcelinho):** Ô,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** dá um feedback aqui.

**Vinicius Rodrigues:** pô. Renan é vacilão,

**Marcelo Rodrigues (Marcelinho):** Deixa eu abrir o queipoltou,

**Vinicius Rodrigues:** cara.

**Mateus Alcova:** feedback.

**Vinicius Rodrigues:** Aí, ó. Voltou aí,

**Mateus Alcova:** Eu voltou.

  
  

### **00:27:24**

  

**Vinicius Rodrigues:** ó.

**Marcelo Rodrigues (Marcelinho):** voltou. Tá climão,

**Renan Santos:** Ouv.

**Marcelo Rodrigues (Marcelinho):** hein,

**Leonardo Willers Alves Pinto:** Não,

**Marcelo Rodrigues (Marcelinho):** cara.

**Leonardo Willers Alves Pinto:** eu só ia só ia te avisar,

**Marcelo Rodrigues (Marcelinho):** Ка.

**Leonardo Willers Alves Pinto:** Renan, que eu tô subindo aquele PR de ontem lá que tava em code review. Marcelinho até que revisou. Eh, eu tô subindo ele aqui com calma para ver se não tem erro, tá? Tá tudo desligado.

**Renan Santos:** Ah, boa.

**Leonardo Willers Alves Pinto:** Então,

**Renan Santos:** Aquele que estava na dúvida só se ia impactar alguma coisa, né? Se não pactar nada,

**Leonardo Willers Alves Pinto:** é, a,

**Renan Santos:** chou.

**Leonardo Willers Alves Pinto:** eu vi com o Felipello, ele falou: "Não, pode subir de boa, tranquilo". E aquele problema lá do da HAG, eu vou mandar pro time de Cateló, porque tem um ticket aberto para só mudar o Alf do da Hag, porque a gente não consegue testar em stage mais, tá? Então, já que não vai ser mais um problema nosso por enquanto,

  
  

### **00:28:04**

  

**Renan Santos:** É, por enquanto, por enquanto não, acho que dá para descer o sonará lá da boa.

**Leonardo Willers Alves Pinto:** é, fechou. Então eu vou mandar uma mensagem para eles.

**Renan Santos:** Valeu, valeu, galera. Até mais.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Vinicius Rodrigues:** Valeu,

**Renan Santos:** Yeah.

**Vinicius Rodrigues:** Jo.

**Gustavo Bertolino:** Então, a gente teria o bloqueio da parte de tela, mas a gente também teria, poderia colocar um bloqueio lá em propôo para, tipo, bloquear essas outras entradas via, sabe?

**Vinicius Rodrigues:** Certo? Então, eh, a gente havia falado de centralizar o bloqueio no Low and Products. Então, o backoffice consultaria o L Products para saber e se ele pode ou não exibir a calculadora. Por exemplo, será se a gente for, se a gente fizer isso products, eh, a gente podia, será que a IA também podia fazer o mesmo? Tipo, primeiro consular e só depois bater em

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** proposo?

**Gustavo Bertolino:** poderia poderia ser esse caminho, porque assim, aí a gente não fica duplicando os bloqueios no nos canais, né? a gente faria um um único ponto, porque assim, o que eu conversei com o Marcelinho ontem, se a gente fazer só o bloqueio da do cálculo aqui, a gente ainda deixa habilitado o botão, né?

  
  

### **00:29:15**

  

**Gustavo Bertolino:** E na verdade a gente quer eh travar um passo antes, que é justamente travar a tela e o botão por inteiro, sabe?

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** Aí talvez essa consulta já permita isso,

**Vinicius Rodrigues:** Вот.

**Gustavo Bertolino:** sabe?

**Marcelo Rodrigues (Marcelinho):** É uma consulta que fala se pode ou não mostrar oferta e outra consulta que realmente botei ali, né, o valor falar não, não tem proposta disponível agora. inclusive pode consumir essa primeira,

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** né? Aí ficaria centralizado. Porque assim, o grande ponto é o ortestrador ele fala o que precisa ser feito, mas ele não fala em qual momento pode ser feito aquilo, sabe? Eh, não faz sentido assim, tipo, tem algumas coisas que você seleciona, mas você pode editar. Então, a gente já tá nesse momento de edição, né? E aí que complica a coisa mesmo com step concluído do ponto de vista do processo, beleza, ele tá concluído, mas a gente não sabe que a pessoa quer mudar aquela informação. E aí, como é que faz?

  
  

### **00:30:11**

  

**Vinicius Rodrigues:** Exato. Que que foi o os primeiros ruídos que teve quando entrou, né, que eles queriam fazer, por exemplo, novas simulações, mas sem depender da step. Então, o orquestrador ele falou a primeira vez que você podia simular, mas dali paraa frente ele não garante mais nada,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Não era mais assim, ah, esse momento agora você não pode.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Aí acho que é um pouquinho mais de detalhe de negócio e não de orquestração de processo.

**Vinicius Rodrigues:** Perfeito. Так.

**Gustavo Bertolino:** Beleza? Então podemos seguir assim. Faz a consulta em low products para ver se pode fazer a a simulação. E aí não podendo fazer já farei o bloqueio aqui para pros independente do canal. Aí seria uma regra multicanal, certo?

**Marcelo Rodrigues (Marcelinho):** Boa. Só que eu propô ter que fazer essa consulta também, né? para também travar propósito.

**Gustavo Bertolino:** proposo.

**Marcelo Rodrigues (Marcelinho):** Precisaria ver antes de eu mostrar a oferta, consulta o Long Products para saber se eu posso mostrar ou não.

  
  

### **00:31:08**

  

**Gustavo Bertolino:** Ah, tá. Então, tipo, todos os canais consultam vão bater em propôo, mas propôs ou consulta primeiro longs?

**Marcelo Rodrigues (Marcelinho):** Não, todos.

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** O Long Proposal também consulta Long Product,

**Gustavo Bertolino:** Ué, e por quê?

**Marcelo Rodrigues (Marcelinho):** porque ele precisa saber se ele pode mostrar ou não aquela oferta, porque assim, quem fala que se pode ou não é Lob, certo?

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Então tô entendendo que a gente vai centralizar ali. Como é que proposo vai saber se ele pode ou não mostrar aquela oferta? Se você consulta, aquela oferta tá inválida. Você não pode dar um dado inconsistente, né? Porque aí a cara, você tá delegando para trás, né? Assim, a o backf eh bom assim são duas são duas coisas que a gente precisa entender, né? Se é no é por questão de só de visualização do botão lá.

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** Essa primeira setinha aí. Essa primeira setinha é só para fazer.

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Eu mostro o botão de calcular ou não.

  
  

### **00:32:12**

  

**Marcelo Rodrigues (Marcelinho):** É só isso que ela indica, se tá apto a fazer aquilo ou não nessa etapa atual. E o proposal você vai lá e consulta se tiver. Só que aí você tá delegando para assim, é que é que esse cliente tem essa necessidade, entendeu? Aí, ah, será que ela tem a mesma necessidade? Ou ela poderia consultar direto e se tomar toco, ela fala: "Não, ó, não posso consultar agora".

**Vinicius Rodrigues:** que seria é porque hoje a IA já tem o MCP pro proposo na hora que na hora que ele quer simular.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** O que a gente faria era eh rejeitar aquela requisição porque a gente entendeu que não eh tá em análise de crédito, né? Então tem um conflito ali. Aí não,

**Marcelo Rodrigues (Marcelinho):** Não.

**Vinicius Rodrigues:** ele não precisaria conhecer products agora,

**Marcelo Rodrigues (Marcelinho):** Flamí.

**Vinicius Rodrigues:** né? Pelo menos agora eu não precisaria con

**Marcelo Rodrigues (Marcelinho):** Exato. A gente só precisa daquela primeira setinha por causa do botão na tela que a gente que não quer mostrar botão calcular, pessoal clica e fala: "Tá disponível,

  
  

### **00:33:07**

  

**Gustavo Bertolino:** Isso é e tampouco a e tampouco a tela,

**Marcelo Rodrigues (Marcelinho):** fica ruim a experiência".

**Gustavo Bertolino:** né? Tipo, em vez de ficar a regra dentro do dos canais,

**Marcelo Rodrigues (Marcelinho):** Isso

**Gustavo Bertolino:** a gente delega isso pro pro Long Proce.

**Marcelo Rodrigues (Marcelinho):** lá. Ah, mas na prática a gente tem que bloquear a proposta, né? do ponto de vista de assim de tipo, se ele me perguntou, eu falo:

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** "Não,

**Gustavo Bertolino:** é que se alguém entendi,

**Marcelo Rodrigues (Marcelinho):** não tá em proposta."

**Gustavo Bertolino:** se alguém pegar um atalho, se alguém pegar um atalho e bater diretamente em proposal que não tivesse as regras dos canais, ele também seria barrado. É isso que você tá dizendo,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Mas Vinicius,

**Marcelo Rodrigues (Marcelinho):** Senão a gente tá delegando para todo mundo fazer essa regra aí de postar dois end points, né?

**Vinicius Rodrigues:** mas vai funcionar, né? Porque eh como a regra a regra vai estar em propôo, ela vai existir para independente do canal que tentou simular.

  
  

### **00:33:53**

  

**Vinicius Rodrigues:** Então, se alguém pegar uma atalha no Macoffice ali e para tentar simular, proposo vai rejeitar porque tá em crédito. Ele só sabe disso,

**Marcelo Rodrigues (Marcelinho):** Então, mas quem que tá avaliando proposa ou longu?

**Vinicius Rodrigues:** pô.

**Marcelo Rodrigues (Marcelinho):** A gente vai deixar lá duplicado.

**Vinicius Rodrigues:** É, é porque eu vejo assim da seguinte forma.

**Gustavo Bertolino:** É, então

**Vinicius Rodrigues:** independente de LAN Products ter uma regra que que é usada para controlar a a visualização de um botão ou não, eh a eh proposo ainda tem que ter essa uma regra parecida para simular eh para rejeitar requisições independente de quem faça, sabe? Eh para justamente evitar problema em alguém que amanhã vai vir um novo canal,

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** sei lá, ou alguém da do apropriar, não se ligar que tem que passar por Luan Products primeira. Então assim, a é uma é uma regra parecida. Eh, a gente tá duplicando a regra, mas é uma garantia de de ter o gate em todos em todos os pontos ali, né?

**Gustavo Bertolino:** É, essa opção aqui vai na linha do que o Vini falou, mas aí teria que o também os o o canal

  
  

### **00:34:58**

  

**Marcelo Rodrigues (Marcelinho):** Né Tipo depois a lá.

**Vinicius Rodrigues:** Não, mas é aqui tem um detalhe, eu acho proposal não deveria bater em products. Vocês veem, vocês vem dessa forma.

**Marcelo Rodrigues (Marcelinho):** É que assim, o problema de ele não bater, que aí ele começa a ter regra do fluxo, né, do produto.

**Vinicius Rodrigues:** Então aí que entra um um detalhe legal, a gente tinha falado antes de ontem de usar aquele subrecurso credit análisis para poder controlar isso. Aí você falou que aí aí que entra uma coisa bem interessante. Eh, eu posso rejeitar todas as simulações se o credit análisis es tiver como grayone sempre. Se tiver em greayone,

**Marcelo Rodrigues (Marcelinho):** Mas não funciona.

**Vinicius Rodrigues:** eh, eu então,

**Marcelo Rodrigues (Marcelinho):** No.

**Gustavo Bertolino:** Mas pode estar proved proposal plane,

**Vinicius Rodrigues:** mas simular, mas então,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** mas vamos supor que tá, vamos supor que proposal play ainda não executou.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Eh, mas se você tá tentando simular. Ah, tá. Mas aí aquele aquela questão que a gente falou do toco, eh, eu se você tá tentando simular eh que que acho que quem tem que ficar responsável por por saber a hora certa que você deve simular ou não.

  
  

### **00:36:03**

  

**Vinicius Rodrigues:** É é o é o canal. Por exemplo, no nosso caso, a gente não não quer simular sem antes ter calculado o valor máximo, porque o valor máximo tem que limitar até onde o cliente pode simular. A IA também deveria fazer a mesma coisa,

**Marcelo Rodrigues (Marcelinho):** Então, mas não é do canal, é da oferta. Não tem oferta pro cliente, independente do canal que ele vem. Não é uma regra de canal, é uma regra de proposta.

**Vinicius Rodrigues:** cara.

**Marcelo Rodrigues (Marcelinho):** Concorda?

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Eu não tenho uma proposta disponível ainda, tô calculando. Aí a treta é que momento que eu sei que tá calculando, porque não é um step só de credites, é o step de credit limits, credit backofice, proposal plan, passal, credit analisis.

**Vinicius Rodrigues:** então, mas BBT retrievimers ainda fica com GRone ainda vai ainda vai tá você só aprova aquele subcurso crash análise depois que depois que a mesa aprovar que

**Marcelo Rodrigues (Marcelinho):** Não, mas você só abre recurso de cred chegar no BP.

**Vinicius Rodrigues:** Você só abre o recurso de cit quando chega no backoffice.

  
  

### **00:36:59**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** Não, eu abro ele quando

**Marcelo Rodrigues (Marcelinho):** Ah, você tá falando qual de CR análises? O o outro da raiz e não o C análises. É porque assim, tem uma tem a entidade análises e e é o credit análisis.

**Vinicius Rodrigues:** não é o cratális.

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** Crat análisis.

**Marcelo Rodrigues (Marcelinho):** só tô lá o credit análisis status.

**Vinicius Rodrigues:** Isso. Credito análise.

**Marcelo Rodrigues (Marcelinho):** Então, o próprio proposal verificaria o status lá dentro. Fala.

**Vinicius Rodrigues:** Isso. Ele só se basearia nisso,

**Marcelo Rodrigues (Marcelinho):** E aí?

**Vinicius Rodrigues:** mas aí não cobre o proposop,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** né? que é porque na minha cabeça propos é de responsabilidade do canal escolher ter um valor máximo liberado antes para poder usar como ranger.

**Marcelo Rodrigues (Marcelinho):** Então, mas eu aí eu entendi teu ponto, mas eu acho que a gente só poderia colocar como aprovado quando finalizar, né? Porque o, querendo ou não, o proposal plan, ele faz parte dessa análise de crédito,

**Gustavo Bertolino:** Cadê?

  
  

### **00:37:50**

  

**Marcelo Rodrigues (Marcelinho):** né? cadeia de análise de crédito.

**Vinicius Rodrigues:** Hum. Bom,

**Marcelo Rodrigues (Marcelinho):** Eu acho que o ponto é esse.

**Vinicius Rodrigues:** ponto.

**Marcelo Rodrigues (Marcelinho):** Acho que agora entendi o ponto. A gente teria que desvincular do crédito de análise para mudar o status para aprovado para colocar no proposal plan,

**Vinicius Rodrigues:** Hum.

**Gustavo Bertolino:** Olha, verdade, hein?

**Marcelo Rodrigues (Marcelinho):** que é o último step que fala: "Não,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** isso aqui agora tá confirmado, agora tá valendo." Ele virar para

**Gustavo Bertolino:** e ele virá virá a marcação,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** né,

**Marcelo Rodrigues (Marcelinho):** Canclit.

**Vinicius Rodrigues:** Eh, só tem um uma par chata nisso que é pro automático vai funcionar bem. a gente deixa para provar,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** quando propôs o plum dá OK, mas tem a pra análise manual,

**Marcelo Rodrigues (Marcelinho):** He.

**Vinicius Rodrigues:** quando eles a gente tem que saber quando a mesa aprovou. Então hoje eles mandam hoje quando a gente aprova a atividade lá do backofice, a gente aprova muda o status do subcurso CR análise para approver.

  
  

### **00:38:35**

  

**Vinicius Rodrigues:** E aí, mas só que aí ainda tem um proposal pleno depois, aí eu fica, a gente vai ficar meio perdido aqui, sabe? Eu tenho que saber que a mesa aprovou e que o propos rodou as duas coisas.

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** mas não dá para cristacos intermediários

**Vinicius Rodrigues:** É, pode ser deixar mais granular, né? Um bom ponto também.

**Marcelo Rodrigues (Marcelinho):** porque assim são etapas, né? Ah. análise de crédito não é tão simples como a gente estava vendo. Eles estão enfiando um monte de coisa lá dentro de validação.

**Vinicius Rodrigues:** É complexo.

**Gustavo Bertolino:** tipo,

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** teria um status intermediário do tipo uma eh aprovação anual ali do dos limitadores e depois uma aprovação completa,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** sei lá,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** tá? Então, teria o a gente na verdade propôs ou passaria a olhar o subcurso

**Vinicius Rodrigues:** que hoje ele hoje ele já conhece,

**Marcelo Rodrigues (Marcelinho):** Ele isso

**Vinicius Rodrigues:** né? Já interage com esse subcurso.

  
  

### **00:39:35**

  

**Marcelo Rodrigues (Marcelinho):** aí não é aquela entidade análise, esse eu calculo do gato,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** né? A entidade análise é a credit análisis lá dentro do direto da

**Gustavo Bertolino:** coloquei aqui cres análise.

**Marcelo Rodrigues (Marcelinho):** LAP lá de adicional data na lap,

**Vinicius Rodrigues:** Isso não é,

**Marcelo Rodrigues (Marcelinho):** né? Ah, é esqueci o nome

**Vinicius Rodrigues:** ele tem um ele tem um é um subrecurso na raiz chamado crash análisis.

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Uhum. Isso. O application data negócio assim. A classe lá que tem isso.

**Gustavo Bertolino:** Se ele está diferente de aprend, né? Porque se tiver ele bloqueia, certo?

**Vinicius Rodrigues:** Isso

**Marcelo Rodrigues (Marcelinho):** Então, mas aí aqui tá no caso da aprovação manual, não tem problema ele ficar completed, né? Porque já tem validação de limitador na tela.

**Vinicius Rodrigues:** na teoria. Sim, exatamente. A gente hoje a gente só roda o proposal plame paraa mesa depois da mesa porque é a etapa que hoje grava na LAP, o valor máximo liberado.

  
  

### **00:40:35**

  

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Mas se ah,

**Marcelo Rodrigues (Marcelinho):** mas é é que precisa desse valor ainda, né?

**Vinicius Rodrigues:** ah precisa gravado,

**Marcelo Rodrigues (Marcelinho):** Pu também.

**Vinicius Rodrigues:** né? É exata,

**Marcelo Rodrigues (Marcelinho):** C realmente

**Vinicius Rodrigues:** exatamente. Boa. Mas eu acho que essa é a solução que a gente tá bolando aqui para ter para para o que é o que envolve calculador, a regra que envolve calculadora ficar dentro de proposalo.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Beleza?

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Mas ainda, se a gente achar que tá complexo, a gente ainda tem a outra solução que é fazer via long products, tá? Dá para comparar as duas soluções e ver qual que se adequa mais aqui ao nosso cenário de tempo versus versus ideal, né?

**Marcelo Rodrigues (Marcelinho):** é que a gente vai precisar já colocando o prod algumas outras coisas, né? Tipo, ah,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** em que momento eu habilito ou não, aquele hoje tá tudo enfiado live na tela. Acho que beleza, vamos embora.

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** Mas a gente precisava depois centralizar essa regra para saber em que momento eu posso editar ou não, mostrar o botãozinho editar para desligar os refluxos de cada

  
  

### **00:41:27**

  

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** item.

**Vinicius Rodrigues:** Exato. É, então, eh, Lanar um recurso de permissão ali, né?

**Marcelo Rodrigues (Marcelinho):** Isso. Por isso que eu pensei em centralizar tudo ali de permissão. Você posso fazer isso agora? Você pergunta para ele. Posso fazer isso? Posso fazer aquilo?

**Gustavo Bertolino:** É porque veja aqui não é só o a tela e o botão da escolha da oferta, também é a edição de dados lá do do modal,

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Uhum. É. Eh, eh, tradeof aqui, tá? A gente pode não precisar fazer nada disso aí do de que a gente tá bom. falando aí do recurso credit análisis,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** fazer tudo no products e só alinhar com o time de a que, ó, você tem que você tem que perguntar primeiro pranctar calculadora, vai ser o vai ser o a gente vai ter um recurso de permissões, né?

**Marcelo Rodrigues (Marcelinho):** É, mas eu acho ruim os cara. Ah, tem é porque aí o col fica espalhado, né?

  
  

### **00:42:19**

  

**Marcelo Rodrigues (Marcelinho):** Em cada canal. Todo canal vai ter que fazer esse essa coisinha dupla. Eu acho que a gente tem que fazer um negócio mais sol que bloqueia. Se eu tenho agora não, eu acho que assim, proposo precisa ter de alguma forma essa informação para falar: "Não, eu não tenho proposta para você agora para ficar bem conciso,

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** porque senão não fica conciso. A gente vai proposo tá lá só pergunta para ele e responde". Mas a regra de negócio ali, tipo, é é um Teldon ESK, né? Basicamente, né? Eu tenho que sempre fazer um if antes para depois saber se eu posso chamar. Pô, por que eu já não absurvo nele? Isso daí para ele me falar,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Sim. Eh,

**Marcelo Rodrigues (Marcelinho):** ô,

**Vinicius Rodrigues:** velho.

**Marcelo Rodrigues (Marcelinho):** não pode agora.

**Vinicius Rodrigues:** Não, de a gente é não, mas isso aí vai ter que existir mesmo. Eu tô perguntando se para agora e é porque é foi o que a gente falou,

  
  

### **00:43:00**

  

**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim. Uhum.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Vinicius Rodrigues:** Tem que ter no proposo porque alguém pode cortar caminho e não perguntar L Producks antes.

**Marcelo Rodrigues (Marcelinho):** Não, concordo. Não, entendi.

**Vinicius Rodrigues:** Mas é

**Marcelo Rodrigues (Marcelinho):** Não, agora acho que daria para simplificar.

**Vinicius Rodrigues:** LAN Prod que conheceria essas regras, né? Que tem que ter passado pelo propos plan para liberar a calculadora.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** E mas e qual é a urgência desse da desse ponto da IA eh não poder simular? É uma coisa para para agora ou é uma coisa para longo prazo?

**Gustavo Bertolino:** Eu acho que é blocante para essa primeira entrega, né?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** porque já teve casos no ali num num passado bem recente em que ela consultou ali e conseguiu mostrar valores pro cliente sem sequer ter passado pela análise de

**Marcelo Rodrigues (Marcelinho):** tudo torto.

**Vinicius Rodrigues:** Ah, é, cara, foi ridículo aquilo.

**Gustavo Bertolino:** crédito.

**Marcelo Rodrigues (Marcelinho):** Mas assim,

**Vinicius Rodrigues:** Foi a coisa mais.

**Marcelo Rodrigues (Marcelinho):** eu não sei se é um blocker blocker, né?

  
  

### **00:43:49**

  

**Marcelo Rodrigues (Marcelinho):** Inclusive vem em paralelo.

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** A gente tem que ver com a Isa se eles conseguem alterar lá. Na ver talvez é lá, né, que não sei se faz só que não tinha.

**Gustavo Bertolino:** É, ela mostrou o ponto lá em que seria esse bloqueio já tá inclusive no repo deles lá de de MCP.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que até simples, né?

**Gustavo Bertolino:** Me parece que sim, mas assim,

**Vinicius Rodrigues:** O sim.

**Gustavo Bertolino:** eu eu passei para eles no sentido de ah, vocês olham uns status ali que são referentes à análise de crédito e aí bloquearia se um desses estatus tiverem tiverem diferente de approve, né?

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Mas aí a gente tá indo pela abordagem de consultar o o subrecurso, né?

**Marcelo Rodrigues (Marcelinho):** É, talvez assim, o mais simples é a gente botar na tela, bota if na tela e vamos e a gente já discute isso em paralelo e faz todo esse daí. É o mais simples agora. Que que é mais simples agora? Na tela.

  
  

### **00:44:42**

  

**Vinicius Rodrigues:** Não, mais simples. A regra tá no front, né?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Bora.

**Gustavo Bertolino:** inclusive o mais simples é a regra no front e nem fazer nenhum nenhuma tratativa aqui no no

**Vinicius Rodrigues:** Não, lá.

**Gustavo Bertolino:** proposal, né?

**Marcelo Rodrigues (Marcelinho):** Isso. Acho que é isso aí. Se a gente fizer essa regrando no front, a regra lá no MCP já mata, né? Aí depois a gente alinha direito, porque aí a gente tem que conversar mais amplo aí, né? O que que é a visão ali do Aurelio Saraiva que ele tem? Isso aqui é muito plataforma, né?

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Lo proposo vai começar a conhecer L Products. Aí vai ter um RPC ProS para distribuir pelo produto, para saber a regra de negócio. Você entender toda essa coisa como é que a visão deles?

**Gustavo Bertolino:** É aí de novo, eh, bloqueio da da lá daquela parte escura de oferta no backoffice e também bloqueio da edição de dados, tá?

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Olhando, vai olhar aí de novo no front,

  
  

### **00:45:34**

  

**Marcelo Rodrigues (Marcelinho):** E

**Gustavo Bertolino:** vai olhar o sobre recurso ou vai olhar os steps de análise de crédito?

**Vinicius Rodrigues:** Tem que é steps, né?

**Marcelo Rodrigues (Marcelinho):** step,

**Vinicius Rodrigues:** Não criar isso.

**Marcelo Rodrigues (Marcelinho):** né? Isso.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Não vamos criar nada, não vamos alterar nada, senão você vai ter que mexer até na tela de crédito, porque a tela de crédito vai ter que ver outro status.

**Vinicius Rodrigues:** E e é

**Marcelo Rodrigues (Marcelinho):** B long

**Gustavo Bertolino:** É, não, eu tô é porque o front ele ele não ele não conhece esse subrecurso. Quem conhece é o proposal, né?

**Vinicius Rodrigues:** pera. Para bloquear o quê?

**Marcelo Rodrigues (Marcelinho):** ele ele comece

**Vinicius Rodrigues:** É para bloquear a edição ou

**Gustavo Bertolino:** É, ele, por exemplo, tem a Láp ali disponível pro Fronte também. Ele poderia olhar o sobre recurso, não? Poderia.

**Marcelo Rodrigues (Marcelinho):** pode,

**Vinicius Rodrigues:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** mas o ponto é que a gente não mudou o status no sobre recurso.

**Vinicius Rodrigues:** É, é,

**Marcelo Rodrigues (Marcelinho):** A gente vai ter que alterar outra tela para conseguir reconhecer esse outro status no intermediário que a gente tá falando,

  
  

### **00:46:13**

  

**Vinicius Rodrigues:** é.

**Marcelo Rodrigues (Marcelinho):** né? E aí como é que fica as telas que já estão aprovadas? A gente tem outras coisas que não tem que olhar, né?

**Vinicius Rodrigues:** A gente não a gente não quer mexer no subcurso agora, né, para ter essas asos status granulares.

**Marcelo Rodrigues (Marcelinho):** É

**Vinicius Rodrigues:** A gente faria tudo baseado nas steps da Lap, né?

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** É que eu pensei que com os status de hoje a gente ainda poderia fazer alguma coisa, mas entendi que não.

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** Então,

**Vinicius Rodrigues:** ainda não dá porque eh o aprovado dele só vai até o aprovado da da do

**Gustavo Bertolino:** tá mesmo?

**Vinicius Rodrigues:** crédito,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** mas ainda não garante uma um valor máximo liberado e e registrado, né?

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** Boa,

**Gustavo Bertolino:** Tá bom. Então vamos por esse caminho.

**Vinicius Rodrigues:** boa.

**Gustavo Bertolino:** Estatus dos de dos steps de análise de crédito e tudo feito no front ali por enquanto.

**Vinicius Rodrigues:** E e qua e quanto a regra? Como é que fica?

  
  

### **00:47:03**

  

**Vinicius Rodrigues:** A de crédito, aparentemente é tranquila, né? Eu tenho que olhar se se tá em

**Gustavo Bertolino:** olhar se não se não tá approved ou ou completed.

**Marcelo Rodrigues (Marcelinho):** Se bem que se bem que o status acho que até funcionaria V, porque é tão rápido aquela execução também, acho que até para seguir também, né, para pensar, tipo, e deixa nesse momento, né, esse segundinho.

**Vinicius Rodrigues:** mas eh mais ou menos, né? É porque você pode ter um lead aprovado em crédito, por exemplo, mas que foi rejeitado não propôs o pleno.

**Gustavo Bertolino:** Tá, mas aí você vai olhar é o conjunto de steps, né? Qualquer um deles que não tiver, que tiver alguma coisa diferente de aproveitar rejeita.

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** não.

**Vinicius Rodrigues:** acho que acho que o Marcelinho tá falando do eh a ideia do proposo ali,

**Marcelo Rodrigues (Marcelinho):** Voltando aquela ideia. Isso,

**Vinicius Rodrigues:** ó,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** de usar o subcurso c análisis,

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** Então, mas só que não vai acontecer isso, porque como é que ele vai aprovar na tela dele?

  
  

### **00:47:50**

  

**Marcelo Rodrigues (Marcelinho):** Não tem como ele rejeitar depois que passa em a manual.

**Vinicius Rodrigues:** não é? É que você é é que você tá pensando só o caso que veio da mesa, mas pensa no caso que foi aprovado automaticamente em crédito.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Vinicius Rodrigues:** Você

**Marcelo Rodrigues (Marcelinho):** Ah, ele que grava hoje. É verdade, verdade. Esqueci disso.

**Vinicius Rodrigues:** pode,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** você pode ter um eh a a IA ele ela sabe que foi aprovada em crédito,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** mas propôs põe rejeitor. E aí,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Vamos botar os ifes de step,

**Gustavo Bertolino:** E ele vai tentar mostrar a tela de oferta.

**Marcelo Rodrigues (Marcelinho):** então. É,

**Vinicius Rodrigues:** H,

**Marcelo Rodrigues (Marcelinho):** botar os ifes de step mesmo. E segue assim porque a gente tem hoje,

**Vinicius Rodrigues:** e aí eu tô com mais dúvida de como seria a qual seria a

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** condição na edição de dados ali. Como que que vocês já pensaram qual que seria essa regra?

  
  

### **00:48:32**

  

**Gustavo Bertolino:** Ué, ela seria diferente da da escolha de oferta?

**Vinicius Rodrigues:** Então, ah, ah, porque então é que vocês vão fazer o modo mais simples,

**Gustavo Bertolino:** Eu entendo assim,

**Vinicius Rodrigues:** que é só bloqueio enquanto enquanto tiver em análise de crédito.

**Gustavo Bertolino:** a cadeia toda de análise de crédito, ela tem, ela é condicionante. Então, assim, qualquer um desses steps que tiver ali, eh, como pendente, eh,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** como não aprovado, vai bloquear a tela, né?

**Vinicius Rodrigues:** Ah, boa. Então vocês só querem garantir até a chain de crédito. Não, não,

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** não a chain completa que vale do documento que vai paraa análise manual do do comprovante. Não, não, não, não,

**Gustavo Bertolino:** Não é tipo,

**Vinicius Rodrigues:** não contempla isso. Ah,

**Gustavo Bertolino:** não contempla,

**Vinicius Rodrigues:** ótimo.

**Gustavo Bertolino:** contempla só a subcadeia ali de de reanálise de crédito mesmo.

**Vinicius Rodrigues:** Ah, boa.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Não. E aí, seu seu sua chain já tá preparada para que caso uma edição feita durante um durante um um uma validação do durante a coleta de um documento vai reabrir a cadeia, porque a gente veja a gente a gente passou de crédito, a gente já permite editar novamente, correto?

  
  

### **00:49:38**

  

**Vinicius Rodrigues:** Porque a gente liberou o botão.

**Gustavo Bertolino:** Passou de pera, passou de crédito, a gente libera o botão novamente.

**Vinicius Rodrigues:** Boa. Aí vamos supor que esse lead eh não foi insento do comprovante, então ele ele vai ter que coletar isso.

**Gustavo Bertolino:** Vai rodar a cadeia de novo de validação de renda.

**Vinicius Rodrigues:** Durante a coleta, alguém o botão tá habilitado, a gente pode editar novamente.

**Gustavo Bertolino:** Pode,

**Vinicius Rodrigues:** Sua já tá preparada para opa, houve uma edição aqui. Reabre e volta para crédito de novo, se for o caso.

**Gustavo Bertolino:** vai, é, se for situação profissional,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** ele vai reabrir de novo a cadeia e vai e vai reabrir a cadeia correspondente.

**Vinicius Rodrigues:** legal.

**Gustavo Bertolino:** Se for reanálise, aí vai entrar de novo na cadeia de reanálise de crédito.

**Vinicius Rodrigues:** Perfeito. Então, então tá, então tá OK. Acho que dá para seguir assim. Vamos nessa.

**Gustavo Bertolino:** Fechou.

**Vinicius Rodrigues:** Daí, Gaz, você tá trabalhando no que agora? Já já tá trabalhando nesse bloqueio ou você tá trabalhando nas outras frentes ali?

  
  

### **00:50:25**

  

**Gustavo Bertolino:** Não estou trabalhando no bloqueio porque eu peguei aquelas mais eh referentes ao orquestrador

**Vinicius Rodrigues:** Ah.

**Gustavo Bertolino:** de ajustar o fluxo e pegar aquela aquele ponteiro da renda, tipo toda vez agora porque por quê, né? Porque toda vez que tiver edição de renda, a gente vai passar a olhar essa esse valor que foi editado de renda informada,

**Vinicius Rodrigues:** Daí.

**Gustavo Bertolino:** certo?

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** Para que por quê?

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** porque ele já vai disparar a validação de renda e já vai disparar a a reprficação ali para já nessa alteração o comercial já ter disponível ali. Lógico, isso.

**Vinicius Rodrigues:** Угуm.

**Gustavo Bertolino:** Sem considerar se tiver se tiver reanálise aí bloqueia. Mas se for só alteração da renda, a gente combinou de ah, já altera a renda, então já altera o ponteiro para que no cálculo ali de oferta que tiver disponível para ele já tiver contemplando a renda alterada, a renda informada que ele alterou ali. Nesse nesse paralelo vai rodar a validação de renda. Então, se se toda se todas as etapas de validação de renda aprovar eh passaram, OK?

  
  

### **00:51:28**

  

**Gustavo Bertolino:** Aquela aquela renda informada, ela se mantém,

**Vinicius Rodrigues:** Perfeito. Exat.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Exatamente. Daí,

**Gustavo Bertolino:** É isso,

**Vinicius Rodrigues:** boa. Eu posso puxar então essa parte do bloqueio porque é é uma tarefa mais simples.

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** Daí eu acho que já adianta alguma coisa.

**Gustavo Bertolino:** Porque e tá lá na minha trad, deixa eu mostrar aqui. Tá bem eh eh tá bem separado em sequência aqui, tá?

**Vinicius Rodrigues:** О.

**Gustavo Bertolino:** Então, ó, tem o bloqueio da escolha de oferta eh e bloqueio da edição. Aqui é bloqueio da escolha de oferta no edit. Isso é importante, tá? Porque não é só no backoffice, tem do widget também do cliente, não pode mostrar a oferta, certo?

**Vinicius Rodrigues:** Entra um detalhe, ó. Veja bem, ontem eu comentei que eu eu não via sentido em liberar a tela de oferta pro pro cliente se não tem renda confirmada. Ah, não, mas aqui não tem nada a ver com com a confirmação,

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** né? Tem a ver com o crédito.

  
  

### **00:52:21**

  

**Gustavo Bertolino:** mas aqui é é os é é os canais é bloquear os canais do de de

**Vinicius Rodrigues:** Pô, boa.

**Gustavo Bertolino:** de apresentar a oferta.

**Vinicius Rodrigues:** Mas e e como e e como você pensou nesse bloqueio pra tela pra tela do front?

**Gustavo Bertolino:** Não vai apresentar.

**Vinicius Rodrigues:** Porque o custom Journey Web vai falar: "Opa, eh, step de step de oferta tá pending, eu vou exibir aí a gente

**Gustavo Bertolino:** Não, mas aí ele vai cons vai fazer a mesma consulta de steps de análise de crédito, né, nessa nesse nesse ponto que ele tem quiser mostrar que ele quiser mostrar o o step ali de oferta.

**Vinicius Rodrigues:** Ah, então tem um condicional. Beleza, entendi seu ponto.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Ótimo. Ótimo. Bom, entendi seu ponto.

**Gustavo Bertolino:** e só no backofice que vai ter também a, eu coloquei na mesma tarefa, tá,

**Vinicius Rodrigues:** Não, tranquilo.

**Gustavo Bertolino:** de bloquear a edição e a a escolha da oferta.

**Vinicius Rodrigues:** Boa. Fechou.

**Gustavo Bertolino:** Beleza?

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** Acho que fechamos esse ponto.

**Gustavo Bertolino:** aí, eh, ô, ô, Léo, eh, se você quiser parear com a gente aqui, cara, acho não sei se o Vini vai apresentar alguma coisa para ele ali, caso você queira, Vini, vocês podem paralelizar essa esse bloqueio aqui, ó. Um ataca o edit e o outro ataca o backofice, sabe?

**Vinicius Rodrigues:** Boa. É, mas acho que o o eu já conversei com o Léo, acho que ele ainda tá finalizando algumas coisas ali no time dele de home.

**Gustavo Bertolino:** Ah, tá, tá bom.

**Vinicius Rodrigues:** Aí 2:30 a gente tem esse papo e qualquer coisa eu del tarefa mesmo.

**Gustavo Bertolino:** Fechou. Não. Beleza. Combinado. Então, beleza, pessoal.

**Vinicius Rodrigues:** Fechou. Valeu, gente.

**Gustavo Bertolino:** Valeu.

**Vinicius Rodrigues:** Tem mais.

**Gustavo Bertolino:** Bom trabalho.

**Vinicius Rodrigues:** Valeu,

**Mateus Alcova:** Valeu, galera. Bom dia.

**Leonardo Willers Alves Pinto:** Valeu, gente.

**Vinicius Rodrigues:** valeu.

  
  

### **A transcrição foi encerrada após 00:54:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr