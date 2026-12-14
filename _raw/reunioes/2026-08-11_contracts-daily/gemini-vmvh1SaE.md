# **ð Observações**  

 ago. 11, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?usp=drive_web&tab=t.8a5ke7r3b1zw) 

  
  

### **Resumo**

Reunião abordou atualizações técnicas de projetos, estratégias de implementação de cartões e desafios de regras contratuais.  
  
**Status de projetos técnicos**  
Equipes finalizaram ajustes de interface do Consignado e definiram a migração da aplicação para o projeto Spike.  
  
**Estratégia de CCB Mãe**  
Foi decidido ativar a CCB Mãe para perfis sem cartão, mantendo contratos abertos após quitação manual das parcelas.  
  
**Desafios de governança contratual**  
Falta de definições claras para o ciclo de vida pós-pagamento exige centralização das discussões e suporte em dados.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Bloquear Spike: Bloquear a Spike relacionada ao novo innercing autoect e prosseguir com a implementação utilizando flag.
  - \[Renata Dias Batista\] Realizar Code Review: Colocar o trabalho em code review e gravar a tela demonstrando o funcionamento para comparação com o fluxo do Natan.
  - \[Natan Rodrigues De Oliveira\] Gravar Teste Geral: Realizar teste geral de observabilidade e gravar a tela novamente após as reuniões com a equipe de benefícios.
  - \[Maicon Barbosa Fiuza\] Atualizar Spike: Atualizar a Spike com as decisões tomadas sobre a não migração do banco após a conclusão da análise dos IPs pelo Rafael.
  - \[Maicon Barbosa Fiuza\] Testar Endereço: Testar o envio de endereço para o banco e a utilização desses dados no processo de gravo.
  - \[Guilherme Malinski\] Definir Regras CCB: Confirmar com Andre se a liberação da CCB mãe por cartões será feita para 10 por cento do público e solicitar definição das regras de ciclo de vida.
  - \[Guilherme Malinski, Renato Filippelli, Henrique Luiz Sousa\] Analisar Query Monitoramento: Analisar a query criada por Henrique Guimarães no Ridesh para identificar informações complementares necessárias para o monitoramento.

  
  

### **Detalhes**

  - **Tarefas de Invalidacão e Code Review**: Maicon Barbosa Fiuza e Renato Filippelli discutem questões de invalidação para o "Innercing Autoect" e o projeto "Spike", confirmando que a equipe utiliza uma \*flag\* para bloquear funcionalidades em vez de adicionar colunas ao banco de dados. Renata Dias Batista informa que está submetendo alterações para \*code review\* e planeja gravar a tela para comparar os resultados com a implementação de Natan Rodrigues De Oliveira, superando dificuldades técnicas anteriores com o dispositivo ([00:11:58](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.it13vk9qisp1)). Renato Filippelli detalha que está liberando algumas \*pull requests\* e prevê concluir a leitura de eventos de contratos na nova estrutura, com um possível atraso na conclusão devido a conflitos de agenda na quinta-feira ([00:13:17](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.iv9u2nbos3dh)).
  - **Atualização do projeto Consignado e Observabilidade**: Natan Rodrigues De Oliveira comunica que os ajustes de interface para o Consignado foram finalizados, incorporando sugestões de Érica e deixando pontos não essenciais para evoluções futuras a fim de evitar atrasos. O foco atual é a observabilidade, com a implementação de eventos do Segment no \*widget\* para monitorar o comportamento do cliente e erros. Natan Rodrigues De Oliveira tem uma reunião agendada para a tarde com João, do time de design, para revisar a experiência do usuário, incluindo um botão "Entendi" que direciona o cliente para a tela de acompanhamento de solicitação ([00:14:45](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.6kq2satx2vta)). A previsão de entrega do projeto permanece para o dia seguinte, após testes finais ([00:15:50](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.50j0zyjgo36r)).
  - **Status do Spike e Mapeamento de Assets**: Maicon Barbosa Fiuza informa que o projeto "Spike" está sendo finalizado com a decisão estratégica de manter o banco de dados atual e realizar apenas a migração da aplicação. Além disso, o mapeamento do campo de \*assets\* já está em produção e funcionando corretamente ([00:15:50](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.50j0zyjgo36r)). Maicon Barbosa Fiuza planeja realizar testes hoje enviando esses dados para o sistema bancário ("banquinho"), o que resolverá a questão da exibição do endereço na plataforma BSP pelo \*front-end\* ([00:17:12](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.r9unxn7ojq3l)).
  - **Estratégia de CCB Mãe e Rollout de Cartões**: Guilherme Malinski anuncia que o time de cartões pretende ativar a "CCB Mãe" para todos os perfis sem cartão, com um \*rollout\* planejado de 10% para hoje após o meio-dia. Foi implementado um bloqueio para que, quando todas as parcelas de um arranjo de CCB Mãe forem quitadas, o sistema não encerre a CCB automaticamente; o cliente deve solicitar a baixa do gravame manualmente para manter a linha de crédito aberta ([00:17:12](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.r9unxn7ojq3l)).
  - **Limitações Técnicas e Ciclo de Vida da CCB**: Natan Rodrigues De Oliveira e Guilherme Malinski discutem que a equipe não possui controle de porcentagem para o \*rollout\*, apenas controle por produto ([00:19:46](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.iwk9pvlc9nnt)). Eles concordam em manter a CCB Mãe desligada do seu lado, permitindo que o processo do time de cartões gerencie a inclusão dos contratos ([00:20:47](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.1e2048vsd27o)). Guilherme Malinski relata dificuldades em obter respostas de Gabi, Zaka, Edu Costa e outros responsáveis na \*thread\* de comunicação para definir as regras do ciclo de vida da CCB, o que impede o mapeamento claro de prioridades ([00:22:25](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.sgef243s8e58)) ([00:24:46](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.sdmlvfv38mzg)).
  - **Monitoramento e Definição de Regras Pós-Pagamento**: O time identifica a necessidade de diferenciar o ciclo de vida antes e depois da solicitação de pagamento, reconhecendo que têm controle interno para contratos não assinados ou expirados, mas carecem de regras para o período após a assinatura ([00:22:25](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.sgef243s8e58)) ([00:28:16](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.88r0fcn8a55s)). Guilherme Malinski se compromete a centralizar a discussão na \*thread\* dos cartões para definir essas regras de negócio e buscar suporte para uma \*query\* criada por Henrique Guimarães no Ridesh, que atualmente apresenta bloqueios por falta de dados complementares de grupos de produto ([00:25:53](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.7b6w4743ycal)). Felipe Cuore, da área de formalização, auxiliará no acompanhamento do volume de contratos e na identificação de solicitações de baixa de gravame ([00:27:16](https://docs.google.com/document/d/1YCEVrnSnvCnLwU9OV64jUmDjP8kHf0lOY5Yvmvh1SaE/edit?ouid=108913238464406425154#heading=h.1w4mz9rjmpg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XsJ6zOhChZVvzto-ns6sDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 11, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:55**

  

**Renato Filippelli:** Так. Так. Угу.

**Maicon Barbosa Fiuza:** E aí, Renato? Bom dia.

**Renato Filippelli:** Beleza.

**Maicon Barbosa Fiuza:** Beleza, tropa.

**Renata Dias Batista:** Bom dia, M.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Так.

**Renato Filippelli:** H

**Natan Rodrigues De Oliveira:** Bom dia, gente.

**Renato Filippelli:** Bom dia,

**Renata Dias Batista:** Bom dia,

**Guilherme Malinski:** E aí, galera?

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** E aí,

**Guilherme Malinski:** Ле.

**Maicon Barbosa Fiuza:** beleza?

**Natan Rodrigues De Oliveira:** B

**Maicon Barbosa Fiuza:** Yeah.

**Natan Rodrigues De Oliveira:** Acho que dá pra gente começar, né? Alguém manda tela aí hoje?

**Maicon Barbosa Fiuza:** mandar aqui. M.

**Renato Filippelli:** Eu

**Maicon Barbosa Fiuza:** Evoluções não dex tem uma invalidação com o Renato e esse doink. Acho que acho que é com o Renato, né? Tá com tá marcado aqui,

**Natan Rodrigues De Oliveira:** É, acho que é com Renato.

**Maicon Barbosa Fiuza:** mas deixa eu trocar

**Natan Rodrigues De Oliveira:** Так.

  
  

### **00:11:58**

  

**Renato Filippelli:** fi. na dúvida também que eu lembro a gente falou ontem,

**Maicon Barbosa Fiuza:** aqui.

**Renato Filippelli:** mas aí eu não sei se o Natan tinha puxado ou não, mas eh não vi essa aí. Eu preciso ver, vou ver agora, senão vou esquecer de novo. Aqui tá invalidation. E essa da Spike, cara, hã, eu vou bloquear ela porque eu tô vendo a parte ali

**Maicon Barbosa Fiuza:** Tranquilo,

**Renato Filippelli:** do do novo do innercing autoect. A gente costuma bloquear pela flag ou ter uma coluna como normalmente vocês fazem?

**Maicon Barbosa Fiuza:** normalmente acho que a gente tá usando a flag, né? Acho que da coluna não,

**Renato Filippelli:** Beleza. Mas pode deixar que eu que eu bloqueio aqui,

**Maicon Barbosa Fiuza:** não criar.

**Renato Filippelli:** mano. ficar

**Maicon Barbosa Fiuza:** Tamos junto. A,

**Renato Filippelli:** tranquilo.

**Maicon Barbosa Fiuza:** sei lá, tem um invalidation com a R.

**Renata Dias Batista:** Eh, isso aí tá OK. Agora eu vou colocar ali para code review para vocês darem uma olhadinha. Eh, também vou tentar gravar a tela aqui.

  
  

### **00:13:17**

  

**Renata Dias Batista:** Eu já tentei, falei miseravelmente algumas vezes, mas esse esse Mac, enfim. Eh, e aí eu vou tentar gravar para poder mostrar aqui como que ficou também para vocês terem uma uma ideia ali, comparar ali com o do Natan e ver se vai faltar alguma coisa ou não. E pronto.

**Maicon Barbosa Fiuza:** Beleza, mano. Esse daqui é, acho que é o que o Renato tava comentando em cima,

**Renato Filippelli:** Isso. Eu tô soltando algumas PRs.

**Maicon Barbosa Fiuza:** né?

**Renato Filippelli:** Ainda falta fazer alguma algumas coisas para a leitura do evento de contracts na nova estrutura, né? Eu tô com previsão de terminar isso. Eu ia falar quarta, mas minha agenda tá uma caótica na quinta-feira.

**Renata Dias Batista:** É, e aí só lembrando que como os steps não estão prontos, eu fui fazendo na mão, né, com o end point que a gente tem ali para poder fazer os testes ali. Então depois vai ter que voltar ali testar integradinho ali com essa segunda parte ali.

**Renato Filippelli:** Beleza.

**Maicon Barbosa Fiuza:** Agora do winner só consignado. Tem um invadidation aqui.

**Natan Rodrigues De Oliveira:** Tá. Eh, tô consignado.

  
  

### **00:14:45**

  

**Natan Rodrigues De Oliveira:** Ontem eu compartilhei, né, o ontem, é, ontem eu compartilhei o vídeo com todo mundo ali. Tem alguns ajustes que eu já tinha mapeado. A Érica também mandou alguns outros. Acho que de ajuste assim, de tela. Eh, foi tudo feito, tá? Tem alguns pontos ali que a Érica comentou que não estão assim nois. Aí a gente pode manter e ver de evoluir isso no futuro, eh, para não atrasar tanto. Aí agora eu tô focando em observabilidade, colocando ali alguns eventos do segment que colocaram lá no no component. Tô trazendo agora pro widget, pra gente ter mais visibilidade do que o cliente tá vendo, se teve algum erro e tudo mais. Eh, depois desse ponto, vou fazer um último teste geral. E aí eu gravo a tela de novo, tá? Eh, hoje, hoje à tarde tem uma reunião ali com o pessoal de benefícios, com João principalmente, né, que é o é o do designer de lá. a gente vai repassar pela experiência, eh, ver aquele último comportamento, né? Naquela última tela eu coloquei um botão, entendi, assim como um sugerido.

  
  

### **00:15:50**

  

**Natan Rodrigues De Oliveira:** E aí quando o cliente clica naquele aquele botão, ele é direcionado paraa tela de acompanhamento de empréstimo, acompanhamento de solicitação, na verdade, que o pessoal tô consignado fez. Então, tá tá bem redondinho, tá? Eu ainda mantenho a expectativa para amanhã. Eu acho que hoje talvez a gente vai conversar ali com o consignado, amanhã a gente rode alguns cenários eh do time de lá e a gente pode entregar amanhã. Eu mantenho a expectativa para amanhã, tá?

**Maicon Barbosa Fiuza:** Nossa, mano, tem um aqui comigo que é o do Spike. Acho que o Rafael ainda tá dando uma olhada lá na questão dos IPs. E terminando aquela parte, eu atualizo aqui o spike aí vai est completo já com as decisões nossas, né, que é não migrar o banco e ter a migração da aplicação e continuar conversando com o banco atual. Passar aqui agora pro pro asset. Ontem eu subi esse cara que é o mapeamento aqui do campo do nosso lado, né? Então, já tá funcionando, já tá esteja em produção. A gente já tá salvando aqui do nosso lado.

  
  

### **00:17:12**

  

**Maicon Barbosa Fiuza:** Eu abri agora de manhã, eu vou passar esses dois pro teste, que é a gente começar a enviar esse cara para pro banquinho e no banquinho começar a utilizar lá no no processo do gravo. Aí eu vou testar esses dois hoje. Aí ficaria faltando aqui um que é mais para ter uma visibilidade ali pela plataforma BSP no front, né, que é apresentar o endereço ali, né, mas esses dois aqui já resolveriam a questão ali de enviar o endereço, correto? E de quadro. Eu acho que é isso, gente.

**Guilherme Malinski:** Eh, eu tenho um pós dele. Eh,

**Renato Filippelli:** M.

**Guilherme Malinski:** o time de cartões,

**Maicon Barbosa Fiuza:** aqui.

**Guilherme Malinski:** eles vão ligar a CCB mãe para todos os perfis ali que não tem cartão também, tá? Eles estão pensando em combinar esse rollout hoje depois do meio-dia ali para poder ligar a CCB mãe para todo mundo ali, todo mundo, desculpa, né? Um público de 10% que vai chegar aqui em contracts para poder passar todo mundo ali com CCB mãe, tá? o ponto de baixa de Gravame, que uma vez que tava sendo quitado todas as parcelas daquele daquele arranjo de CCB mãe, ele tava encerrando a CCB mãe de uma vez.

  
  

### **00:18:32**

  

**Guilherme Malinski:** Isso não tá acontecendo, mas ali eles criaram um bloqueio para que o cliente entre em contato e solicite a baixa do gravam manualmente ali para que a gente continue deixando essa CCB ativa ali dele,

**Renato Filippelli:** M.

**Guilherme Malinski:** para que a gente consiga sempre ter essa linha de crédito aberta ali para caso ele queira voltar a solicitar um novo crédito, seja mais fácil o processo dele ali sem precisar vincular um novo gravâ, tá? Eh, aí dessa conversa surgiu dois pontos aqui que eu até mandei pro Nat mais cedo que a gente vai receber daí do cliente pedindo para fazer a baixa do Gravam e essa baixa do Gravam, os analistas lá do time de PSP conseguem fazer a baixa manualmente desse Gravame. Só que o que eles não conseguem fazer hoje é matar, né, encerrar o ciclo de vida ali dessa CCB mãe. E aí a gente precisa pensar em como que a gente consegue construir isso pra gente fazer do nosso lado de forma manual, pensando numa evolução, tá? Mas aí não pensando em contrato inspirado, cancelado lá. É só a gente vai receber um input de que aquele contrato foi foi feito abaixa do Gravam pra gente poder fazer a baixa da CCBM do nosso lado que ainda não tem, tá? Quer falar, Natã?

  
  

### **00:19:46**

  

**Natan Rodrigues De Oliveira:** Sim, sobre isso. Eh, ô, Gui, duas perguntas. Você comentou que o pessoal de cartões vai começar a liberar CB mãe a partir do meio-dia. Mas como que eles fariam isso? sendo que o controle aqui do nosso lado não.

**Guilherme Malinski:** Eles o, pô, é uma boa pergunta, tá? Não sabia que eles não tinham direito lá de ligar também,

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** tá? Essa flag aí de que de CCB, mãe, eu vou avisar ela já na trad que a gente vai usar uma trad

**Natan Rodrigues De Oliveira:** tranquilo. E aí não, e assim tem um tem um agravante que é a gente só consegue controlar por product,

**Guilherme Malinski:** aqui

**Natan Rodrigues De Oliveira:** tá? Então a gente não tem controle de porcentagem também.

**Guilherme Malinski:** de CCB. Mãe,

**Natan Rodrigues De Oliveira:** Isso é um não,

**Guilherme Malinski:** não

**Natan Rodrigues De Oliveira:** a gente só tem por

**Guilherme Malinski:** tem

**Renato Filippelli:** Isso é o pessoal lá de cartões que

**Natan Rodrigues De Oliveira:** producte.

**Renato Filippelli:** tem no processo de cartões.

**Guilherme Malinski:** eles vão M.

  
  

### **00:20:47**

  

**Natan Rodrigues De Oliveira:** Ah, tá, entendi. Então, eh, eles vão liberar a a porcentagem dos contratos que vão poder ter a OPTIN de cartão. É isso.

**Renato Filippelli:** Entendo que sim.

**Guilherme Malinski:** Eu

**Renato Filippelli:** Yeah.

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** E a gente de fato não tem porcentagem nenhuma.

**Natan Rodrigues De Oliveira:** não. Beleza.

**Renato Filippelli:** A gente não controla isso.

**Natan Rodrigues De Oliveira:** Uhum. Ah, então, Gui, eh, então acho que a gente não liga aqui do nosso lado, a gente mantém desligado. Aí cartões vão começar a passar mais contratos com opção de cartão e aí obrigatoriamente vai passar pela estrutura de CCB mãe aqui dentro de casa. Acho que é isso então,

**Guilherme Malinski:** vou,

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** eu vou só marcar o André ali para perguntar se vai ser isso mesmo, se não tem realmente esse ponto aí,

**Natan Rodrigues De Oliveira:** Tá beleza aí

**Guilherme Malinski:** tá? Porque a Gabi até falou que a gente vai abrir para 10% do público de autoec nova e atual para terc

**Natan Rodrigues De Oliveira:** o

**Guilherme Malinski:** independente se tem cartão ou não.

  
  

### **00:21:34**

  

**Guilherme Malinski:** Tá aqui,

**Renato Filippelli:** É,

**Natan Rodrigues De Oliveira:** Ah, é,

**Renato Filippelli:** a gente não tem Flag de CCB mãe,

**Natan Rodrigues De Oliveira:** então

**Renato Filippelli:** não,

**Guilherme Malinski:** tá? Eu vou comentar

**Renato Filippelli:** de

**Natan Rodrigues De Oliveira:** é,

**Renato Filippelli:** porcentagem.

**Natan Rodrigues De Oliveira:** então é bom levantar aí. E segundo ponto é sobre essa última questão que você comentou,

**Guilherme Malinski:** aqui.

**Natan Rodrigues De Oliveira:** porque eu tava tentando mapear quais são os ajustes que nós aqui precisamos fazer, né? Eu mapei um ajuste que o Samuel trouxe, tem um ajuste que foi trazido ontem pelo pelo Ronaldo. Eh, mas eu acho que isso aí perde um pouco de prioridade porque não é um fluxo tão usado assim,

**Renato Filippelli:** Ja.

**Natan Rodrigues De Oliveira:** né? E e aí tem um outro que é dessa questão do ciclo de vida de CCB mãe. Eu tinha levantado esse ponto semana passada, mas para entender também quais são as regras que a gente pode seguir aqui, né, que a gente deve seguir pro ciclo de vida de CCB mãe. Eh, a gente já consegue fechar essas regras para pelo menos abrir um card e mapear a

  
  

### **00:22:25**

  

**Guilherme Malinski:** Então, cara,

**Natan Rodrigues De Oliveira:** prioridade?

**Guilherme Malinski:** levantei ali no canal, o pessoal não me responde, sabe? se qual que é as que eu não sei qual que é a regra que a gente tem que ter dentro do ciclo de CCB mãe ali. Eu até marquei o Leandro lá, o Anderson acabou sendo desligado ali. Eu tentei procurar o o Zaka que tá assumindo e o Edu Costa que eles estão conversando bastante ali com a

**Renato Filippelli:** Так.

**Guilherme Malinski:** Gabi, mas o pessoal não interage ali na trade. Eu não sei qual que é o ciclo de vida, né, da CCB, mas qual que é a regra que a gente tem que assumir. Então tô bem amarrado ali. Até marquei de novo ontem ali o pessoal, mas ninguém me respondeu

**Natan Rodrigues De Oliveira:** Não. Beleza. Mas é que eu acho que tem dois problemas que a gente pode que a gente pode apartar aqui,

**Guilherme Malinski:** ainda,

**Natan Rodrigues De Oliveira:** que a gente pode eh fasear, que é o seguinte, tem um ciclo de vida antes da solicitação de pagamento,

**Guilherme Malinski:** tá? Que quando já gerou o contrato,

**Natan Rodrigues De Oliveira:** que aí é é totalmente nossa.

  
  

### **00:23:06**

  

**Guilherme Malinski:** já tá no arranjo, né? Esse esse é o primeiro cenário, né? A gente já gerou, já tá no arranjo,

**Natan Rodrigues De Oliveira:** Isso,

**Guilherme Malinski:** tem CB mãe e tem uma filhote. Ele não foi para pagamento porque o cliente ainda não assinou.

**Natan Rodrigues De Oliveira:** isso aí, por exemplo,

**Guilherme Malinski:** Beleza,

**Natan Rodrigues De Oliveira:** esse esse contato pode ser cancelado ou até mesmo foi paraa assinatura, o cliente não assinou e pode ser expirado.

**Guilherme Malinski:** beleza.

**Natan Rodrigues De Oliveira:** Aí nesse caso é um controle nosso, a gente pode decidir aqui. Só que aí tem essa segunda parte que falta um pouco mais de decisão, que é o que que acontece depois, né? Se eles vão agravamar, deu erro, eles vão cancelar, como é que a gente fica sabendo? ou se lá em Lowance, depois que o contrato foi ativado, acontecer alguma coisa, eles vão cancelar. Se se é que isso é possível, né? Como é que a gente fica sabendo para dar baixa aqui também? Coisas desse tipo. Manda aí, Renato.

**Renato Filippelli:** Hoje quando o contrato é quitado, a gente encerra do nosso lado.

  
  

### **00:23:53**

  

**Renato Filippelli:** Uh.

**Natan Rodrigues De Oliveira:** Eh, a gente recebe um finish de algum lugar. Yeah. Sério? Não vou saber da onde. Acho que é do

**Renato Filippelli:** E isso não se aplica a CCB mãe quando eles fe mandarem o finish porque o cliente entrou em contato

**Natan Rodrigues De Oliveira:** banquinho.

**Renato Filippelli:** manualmente.

**Natan Rodrigues De Oliveira:** Eh, eu eu acho que não tá codificado justamente porque não tem esse ciclo de vida, mas por exemplo, eu acho que é um eu acho que é um exemplo, porque quer dizer, eu não sei, mano. Então, aí que tá, ô Renato, eu preciso eu preciso entender as regras, porque eu já vi gente falando que, ah, o contrato vai ser quitado, mas se o cliente tem cartão, a gente mantém um pouco ali a essa linha de crédito aberta para se o cliente quiser voltar depois já tá aberto, entendeu? Não sei,

**Renato Filippelli:** E por que que tá tendo pra gente isso de você verm? Porque o pessoal de cartões que criou,

**Natan Rodrigues De Oliveira:** mano.

**Renato Filippelli:** né,

**Guilherme Malinski:** também. E

**Renato Filippelli:** vam se lá e eles decidirem a regra.

  
  

### **00:24:46**

  

**Guilherme Malinski:** porque

**Renato Filippelli:** Isso aí, a gente não consegue ter o contexto, pelo que eu tô

**Guilherme Malinski:** é, então é, foi o que eu comentei lá na trad,

**Renato Filippelli:** entendendo.

**Guilherme Malinski:** por isso que eu tentei trazer o time lá para de cartões pra gente tentar definir, sabe? Só que o pessoal acabou não agora que é o pessoal que tá assumindo ali, não responderam a gente, sabe? Eu até levantei pra Gabi também,

**Renato Filippelli:** É, manda um bloque ali,

**Guilherme Malinski:** mas

**Renato Filippelli:** ó, gente. Não, não estamos saindo do lugar.

**Guilherme Malinski:** tá,

**Natan Rodrigues De Oliveira:** Boa.

**Renato Filippelli:** Precisamos definir a regra.

**Guilherme Malinski:** tá, eu tô mandando nessa, eu a trado do cartão aonde que vai ser.

**Natan Rodrigues De Oliveira:** Ei,

**Guilherme Malinski:** E aí eu vou trazer dentro dessa mesma trad que a Gabi abriu ali, sobreigar em 10% ali essa necessidade que a gente tem de mapear essa regra do ciclo de vida, tá?

**Natan Rodrigues De Oliveira:** beleza? E aí, só um último comentário ou só para todo mundo ficar na mesma eh na mesma página. O o impacto principal aqui é quando entra um novo contrato, a gente tem que localizar a CCB mãe para colocar esse contrato abaixo dela e aí para alguns cenários a gente não tá conseguindo localizar ou existe mais de uma CCB mãe, entre aspas ativa para aquela eh para aquele asset e person, entendeu?

  
  

### **00:25:53**

  

**Natan Rodrigues De Oliveira:** Esse é o principal impacto que a gente tá tendo aqui. Por isso que eu levantei essa bola de controlar um pouco mais o ciclo de vida pra gente saber qual CCB mãe tá ativa, quando que quando que desabilita uma CCB mãe por aí vai.

**Renato Filippelli:** Ja.

**Guilherme Malinski:** Pô, aí tem outro ponto. Cadê que é sobre o acompanhamento, tá? Eu eu já tentei pedir aqui para ver se alguém já tinha alguma coisa construída. Eu vou te marcar ali. Eu vou colocar o Renato e o Henrique aqui também, só para vocês ficarem. É mat que só cabe nove, então já vai dar nove aqui já, eu acho. Consegui pôr. Vou marcar vocês aqui

**Henrique Luiz Sousa:** Ah. Oh.

**Guilherme Malinski:** que é sobre esse acompanhamento que a gente vai também ajudar a olhar. Ah. Uma vez que a gente liga para passar os contratos ali na estrutura do CCB mãe paraa gente ver o volume, o público e ajudar o pessoal a acompanhar. Já existe uma uma sei se é uma query aqui que o Henrique Guimarães criou ali dentro do Ridesh, que ela já traz certinho, mas ele tá com algum blocker ali.

  
  

### **00:27:16**

  

**Guilherme Malinski:** O pessoal perguntou para ver se a gente tem alguma informação para ajudar a complementar essa quer que eles criaram, tá? para poder ajudar no acompanhamento. Então, uma vez que a gente consegue criar essa query, o Felipe Cuore, que já tá ali no canal, que é de formalização de alta, ele vai ajudar olhar esse volume, vai acompanhar de perto para ver se o cliente tá quitando, se ele não tá quitando, se vai vir uma solicitação ali para fazer essa baixa de gravame ou não, tá? Então esse é o segundo ponto pendente ali, que daí o Natã até comentou que quando fosse combinar o rollout da gente criar esse monitoramento ali, daí eu posso até criar um card para isso, tá? dada essa query que já existe. Aí eu só queria ajuda ali para ver se essa query já ajuda a gente complementar alguma coisa ali que tá faltando só pro time conseguir se organizar ali para esse monitoramento ou se a gente precisa fazer uma coisa melhor ali do que tá pronto, se não sei, tá? Eu preciso de ajuda só para olhar ali o que que o Henrique Guimarães mandou, que é aquela clare ali que tá no aqui que ele deixou em azulzinho e ajudar a responder ali o que ele perguntou, se a gente tem alguma outra tabela para complementar a informação dessa query, tá?

  
  

### **00:28:16**

  

**Guilherme Malinski:** Que é do product, não sei o que aqui que ele falou que tava faltando. Luan Group, ele falou que o Luan Group, enfim, tá ali. Vou marcar o Henrique, o Renato também. Boa. Eh, beleza. Eu vou eu vou mandar lá na trad então do cartão, dessa definição que tá faltando ali do ciclo de vida e vou tirar daquele outro canal que eu tinha mandado lá junto com o Zonato. Vou mandar ali nesse canal de novo, pedir ajuda do pessoal pra gente definir. Só que que nem você comentou, Natã, o do cancelado e o inspirado pode ser do nosso lado, né? Então a gente pode bater um martelo. Vou vou mandar essa mensagem ali no canal que a gente vai definir essa regra ali, só que o pós ali, que é quando já assinou esse contrato, a gente não tem nenhuma regra definida, né, para esse ciclo de vida, que é o que a gente precisa definir também. Então, uma vez que o cliente ele quita todos os contratos ali, todas as parcelas de contrato, eles colocaram um blocker já para não fazer a baixa do Gravame automaticamente para continuar mantendo a estrutura de CCB mãe com a linha de crédito aberta. Acho que a gente tinha que ter um end point manual ali por enquanto para cancelar nesse cenário depois que o cliente assina. pensando aqui só. É,

**Natan Rodrigues De Oliveira:** Gente, eu vou precisar sair, desculpa aí, viu?

**Guilherme Malinski:** não. Beleza. Vai lá,

**Natan Rodrigues De Oliveira:** Valeu,

**Guilherme Malinski:** Nat.

**Renato Filippelli:** M.

**Guilherme Malinski:** Fechou, galera. Vou mandar ali na trad ali. Acho que o o resto do time tá nessa nesse outro canal aqui. Eu vou falando com vocês por lá, então. Belê,

**Henrique Luiz Sousa:** Beleza,

**Guilherme Malinski:** fechou. Então,

**Henrique Luiz Sousa:** fechou. Valeu, gente. Bom dia.

**Guilherme Malinski:** valeu, galera.

**Maicon Barbosa Fiuza:** Valeu,

**Renata Dias Batista:** Até mais.

  
  

### **A transcrição foi encerrada após 00:30:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr