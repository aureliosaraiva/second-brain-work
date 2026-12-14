# **ð Observações**  

 jul. 3, 2026

## **Reunião em 3 de jul. de 2026 às 18:25 CEST**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?usp=drive_web&tab=t.y0xkoxvscc6m) 

  
  

### **Resumo**

Discussão sobre estabilidade do Backoffice resultou na reinicialização do serviço de autorização para estabilizar o sistema.  
  
**Problemas de estabilidade Backoffice**  
A aplicação enfrentava falhas ao escalar acima de 6 pods devido a limites de recursos. O consumo constante de memória sugeria a necessidade de revisão nas configurações de infraestrutura.  
  
**Investigação de erros operacionais**  
A análise identificou erros 500 sob carga e frequentes falhas 401. A equipe investigou o gateway e a propagação de tokens, descartando problemas na atualização da infraestrutura.  
  
**Reinicialização do serviço autorização**  
A reinicialização do serviço de autorização foi a decisão que resolveu os timeouts e erros persistentes. O sistema atingiu a estabilidade operacional completa logo após essa intervenção.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Investigar autorizacao: Analisar o comportamento da aplicacao de autorizacao. Identificar a causa dos travamentos recentes.

  
  

### **Detalhes**

  - **Discussão sobre estabilidade e escalabilidade do Backoffice**: O grupo discute problemas de estabilidade na aplicação Backoffice, com Renato Filippelli relatando falhas ao tentar escalar a aplicação e notando um limite atual de seis pods. Aurelio Saraiva sugere que o limite pode ser alterado, mas Renato Filippelli explica que o sistema derruba a aplicação se o limite for excedido, resultando em reinicializações constantes ([00:58:21](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.57xx09r7nm64)).
  - **Análise de recursos e configuração de deploy**: Ronaldo Dias levanta a possibilidade de desabilitar o Horizontal Pod Autoscaler se este estiver baseado em memória, visto que a memória está baixa, enquanto Renato Filippelli sugere aumentar a alocação de CPU nos pods. Ingrid Rosselis pontua que, embora a aplicação esteja dentro dos limites, a utilização de memória constante em 80% indica que os pods estão atingindo seus limites, e a equipe concorda em realizar um deploy com ajustes nos recursos e desabilitando a automação ([01:04:56](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.nu5znjtd36ly)).
  - **Investigação de erros 500 e impacto no Kong**: A equipe analisa a presença de erros 500 e Renato Filippelli menciona uma suspeita de comportamento inesperado no Node.js sob carga. Ingrid Rosselis observa que o throughput no API Gateway, conhecido como Kong, aumentou e investiga se uma atualização realizada na terça-feira poderia ser a causa, concluindo que é improvável, dado que a infraestrutura parece estar funcionando corretamente ([01:06:37](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.j0h2nqkree2k)) ([01:23:12](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.llnzf6ywfku1)).
  - **Investigação de erros 401**: Giovanna Almeida Sousa levanta a questão se os frequentes erros 401 poderiam estar relacionados a tokens expirados. Aurelio Saraiva esclarece que o serviço de autenticação é gerenciado por uma aplicação separada que propaga os dados para o Backoffice Plataforma, e que os erros 401 parecem estar relacionados à autorização, tendo verificado que as permissões estão sendo retornadas corretamente ([01:19:33](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.kqstphq110sz)).
  - **Avaliação da eficácia do deploy e persistência dos erros**: Renato Filippelli observa que, mesmo após o aumento para 10 réplicas e a conclusão do deploy, ainda ocorrem erros em algumas requisições. A equipe discute se a persistência dos erros pode estar vinculada a instâncias específicas do cluster, embora não tenham chegado a uma conclusão definitiva sobre o isolamento dessas instâncias neste momento ([01:21:25](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.2q45v7woinfz)).
  - **Reinicialização do serviço de autorização**: Aurelio Saraiva decide reiniciar o serviço de autorização como medida preventiva, mesmo após verificar que as requisições estavam chegando corretamente ([01:24:58](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.rzcxgiezlsp6)). Ronaldo Dias reporta uma diminuição significativa na incidência de timeouts e erros logo após essa ação, sugerindo que a reinicialização foi eficaz para resolver o problema ([01:26:41](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.p029m18ehhgh)).
  - **Estabilização da aplicação**: O grupo confirma que os erros no Kong e na aplicação cessaram completamente após o reinício do serviço de autorização. Ronaldo Dias e Renato Filippelli observam que a situação está estabilizada e que o sistema não apresenta mais as falhas anteriores ([01:31:20](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.4v22rk9bc21w)).
  - **Manutenção futura do serviço de autorização**: Em relação ao futuro do serviço de autorização, Renato Filippelli sugere que o serviço passe por uma análise de performance e ajuste, e Aurelio Saraiva confirma que, embora a aplicação não utilize auto-scaling e utilize o Open Policy Agent, a equipe planeja entender melhor o comportamento do serviço para evitar futuras instabilidades ([01:32:40](https://docs.google.com/document/d/1b5whFb3n0XfMW5luMQA4rxa7n3RCcUa0R0ZtC2SslMA/edit?ouid=108913238464406425154#heading=h.45zp8fbvo1gm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=drZt2QUJPDcYHnjT5eTHDxITOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 3, 2026

## **Reunião em 3 de jul. de 2026 às 18:25 CEST - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** M.

**Renato Filippelli:** E aí,

**Aurelio Saraiva:** E aí, beleza?

**Renato Filippelli:** beleza? Saudade de João

**Aurelio Saraiva:** Ah, então faz tempo que não entra nenhum.

**Renato Filippelli:** Bope.

**Aurelio Saraiva:** Então, cara, o problema lá no benefício para long compartilhar a tela aqui. Ah, troca. Pera aí.

**Renato Filippelli:** Mas tá afetando outras,

**Aurelio Saraiva:** Pera aí, vou ter que reabrir o browser aqui. Pera aí.

**Renato Filippelli:** tá?

**Aurelio Saraiva:** Então pode tá afetando os outros, mas nossa, não, não é esse aqui é para compartilhar. Pera aí. Eh, deixa Ah, tá. Nossa, é que eu mudei de browser, aí eu tô apanhando aqui. Então, olha só aqui, tá vendo, ó? Ó, backoffice, backoffice platform. Aí, beleza. Aí bate lá no autentication, né? Mas o quem tá dando erro 100% aqui, ó, é benefício para long, tá

**Renato Filippelli:** Uhum.

  
  

### **00:02:55**

  

**Aurelio Saraiva:** vendo?

**Renato Filippelli:** Isso não acontece em nenhum outro. Aí você tá indo direto do BFF,

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** não tá pegando uma rota específica,

**Aurelio Saraiva:** não é,

**Renato Filippelli:** né?

**Aurelio Saraiva:** não tô pegando uma rota específica, né? Mas eh, ele tá fazendo querer lá para tentar conseguir com graphic, né?

**Renato Filippelli:** M.

**Aurelio Saraiva:** Per o serviço aqui tá OK, parece Вот Ó, tem agora tem alguns erros aqui, né? Mas não parece que só que a taxa de erro aqui tá bem baixa até.

**Renato Filippelli:** Tá querendo no Credit UI, algo que a gente subiu e tá afetando o geral,

**Aurelio Saraiva:** É, é, mas mesmo fosse cr,

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** né? Assim, tá dando erro no server, né?

**Renato Filippelli:** O meu Dota Dog tá estranho. Tô conseguindo chegar nesse Não, agora foi stagem. Eu tô em PR de tá aparecendo stagem.

**Aurelio Saraiva:** Ó,

**Renato Filippelli:** Que

**Aurelio Saraiva:** nossa, a taxa de erro tá alta aqui ainda.

  
  

### **00:05:11**

  

**Renato Filippelli:** estranho.

**Aurelio Saraiva:** que

**Renato Filippelli:** Ah, 68% G base forma. É, é isso que você tinha visto, né? Tá, tá acontecendo desde agora a pouco mesmo.

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** Então foi provavelmente algum deploy do lado deles.

**Aurelio Saraiva:** Deixa eu ver que se subiu alguma coisa. Pior que não subiu nada. Pior que não subiu nada assim. O último comite ali foi meu ali e foi ontem só no catálogo info.

**Renato Filippelli:** E aí,

**Rodrigo Antas:** Opa.

**Renato Filippelli:** sabe se teve alguma mudança por agora.

**Rodrigo Antas:** No BPL não.

**Renato Filippelli:** O

**Rodrigo Antas:** A última vez que teve merit foi ontem.

**Renato Filippelli:** Uhum. Tá dando 01, Aurélio. Eh,

**Rodrigo Antas:** Eu

**Renato Filippelli:** é isso. Tá vendo também, né?

**Aurelio Saraiva:** Não. Sim, tem par 01, mas é, mas é direto lá no serviço, né? Isso que é louco.

**Rodrigo Antas:** vi que o último merge foi teu, Aurélio,

**Aurelio Saraiva:** Ah, ele não gerou o deploy.

  
  

### **00:07:28**

  

**Rodrigo Antas:** mas eu Ah,

**Aurelio Saraiva:** Ele tá com skip.

**Rodrigo Antas:** tá. É,

**Aurelio Saraiva:** Investivar

**Rodrigo Antas:** então o último foi meu, mas foi ontem mesmo.

**Aurelio Saraiva:** com I. Vamos ver. Funciona já. Ah, tá desativado, sem permissão.

**Renato Filippelli:** O bits aí tá desativado. É, custou um pouquinho, mas é uma boa. Vou pedir pra gente rodar no MCP aqui. É com a 01 alguma serviço de de API BFF congé sabe Rodrigo no

**Rodrigo Antas:** Oi, desculpa, tá valendo outra coisa aqui.

**Renato Filippelli:** Kong não fez mudança no Kong também nas

**Rodrigo Antas:** Não, não, também não.

**Renato Filippelli:** fotos.

**Aurelio Saraiva:** Ah, mas esse aqui passou, tá vendo, ó? Tem quero passando, tem quer não passando.

**Renato Filippelli:** P

**Aurelio Saraiva:** Tem passando aqui.

**Ronaldo Dias:** Pessoal, chegando agora no BOP aqui, só para pegar contextos, eu fiz um teste rápido no backoffice no valador de propostas, tá normal? O problema é em alguma algum componente específico ali do

**Renato Filippelli:** Cara, também é intermitente,

**Ronaldo Dias:** BCOFS,

**Renato Filippelli:** assim, geral intermitente, mas acho que o problema tá em alguma das rotas do consignado, só que a gente não entendeu o motivo ainda.

  
  

### **00:09:34**

  

**Ronaldo Dias:** tá?

**Renato Filippelli:** Eu acho que esse erro tá gerando lentidão, sabe, nas outras consultas, porque eu entrei eu entrei em algum outras abuas e tá bem lento e às vezes demora, às vezes dá erro, mesmo fora do backoffice de benefício, sabe?

**Ronaldo Dias:** Entendi. A análise aqui tá mais no backofice BFF ali, então, né? provavelmente boa.

**Renato Filippelli:** Isso. Começou 1:40. Meio, desculpa, me:40. Vou usar o data sece.

**Aurelio Saraiva:** É, tem uma camada de autorization aqui. Ver que o autoriz retornou com sucesso aqui, sabe? Não, também não.

**Renato Filippelli:** É os que funcionam. Não, os que estão funcionando aqui não tá batendo. O de fato tá 100% de erro no no consignado. E isso pode estar afetando. Eu vou escalar a aplicação. O ponto para não impactar muito a

**Aurelio Saraiva:** Cara, pode per mais o benefício para

**Renato Filippelli:** galera. BFF não,

**Aurelio Saraiva:** longe,

  
  

### **00:12:04**

  

**Renato Filippelli:** BFF.

**Aurelio Saraiva:** pode escalar aí, mas não sei se vai resolver não, tá?

**Renato Filippelli:** É, não é a causa raiz, é mais para não dar impacto nos demais ali. Pelo que eu tô vendo, ele tá demorando bastante, né, em alguns em algumas consultas, tá segurando a conexão. Acho que deve ser por isso que tá impactando a pra galera.

**Rodrigo Antas:** É, alguns quando eu tento a segunda vez ele consegue. aqui.

**Renato Filippelli:** Mas backoffice do consignada não tá funcionando nenhuma vez.

**Rodrigo Antas:** Eu eu tô mexendo aqui no backofice do consegu nada.

**Renato Filippelli:** produção.

**Rodrigo Antas:** produção. Mas tá, mas é, é isso. Tá bem lento. E aí eu tenho que tentar mais de uma vez assim para cada rota.

**Aurelio Saraiva:** Eh, deu um erro aqui de socket e hup também no autorization. Mas isso aí aí tá afetando umas rotas lá, cara, lá de alto fim também, tá dando 500 lá. Deixa eu ver aqui. Tem erro também em person 401 também. É, eu acho que não é o benefício para ir lá não.

  
  

### **00:14:06**

  

**Aurelio Saraiva:** Acho que é o BFF mesmo. Parece que eu deixa Dex

**Ronaldo Dias:** Eu peguei um 502 aqui do backoffice platform BFF, mas foi para uma chamada para autofim proposals,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** mas

**Aurelio Saraiva:** então tem outros erros ali, é imperso também, tipo consegnado é o que mais tá dando um problema ali,

**Ronaldo Dias:** Ja.

**Aurelio Saraiva:** né? Mas eh quando vai, a gente olha ali assim, tem várias ali inclusive, né? Por exemplo, tem uma que é básica, consultar person pelo ID, sabe?

**Ronaldo Dias:** OET é simples, né?

**Aurelio Saraiva:** Sim. É um G SP lá em Perto,

**Ronaldo Dias:** Eu não vi no CLitas aqui,

**Aurelio Saraiva:** inclusive.

**Ronaldo Dias:** mas pelo APM tá falando que de recurso aqui nos podes pelos memória, tá tranquilo, tá 34, 44% pode ir no outro. Não parece ser necessariamente falta de recurso.

**Aurelio Saraiva:** É, tá dando 4, eu tô achando, tô achando que não tá chegando nem serviço. Nós estamos lá no Congo.

**Renato Filippelli:** É, o BFF não teve deploy também, então tô achando que alguma dependência mais. Eu tentei dar o scale, ele deve estar com HPA.

  
  

### **00:17:19**

  

**Renato Filippelli:** Ele matou os pods. Ele só deixa, só tá com seis no ar. Não deixa subir mais que isso. Acho que por isso você tomou 502. Aí o nome tava restartando aqui. Acho que vale a pena chamar alguém de foundation.

**Aurelio Saraiva:** Acho que sim, Hein? Que me parece que tá com o tá batendo erro lá no no Cong. Tô tentando entender aqui por não tá chegando na aplicação. O Cong que tá retornando comil.

**Renato Filippelli:** Да.

**Rodrigo Antas:** É, tô achando que talvez seja o Kong mesmo, O o PPL não tá com tanto erro

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Não é,

**Rodrigo Antas:** assim.

**Aurelio Saraiva:** olhei lá também, não tem nada assim.

**Rodrigo Antas:** Ja.

**Giovanna Almeida Sousa:** Boa tarde, pessoal. Tudo bem?

**Renato Filippelli:** Oi,

**Ronaldo Dias:** Tarde.

**Renato Filippelli:** tudo bem?

**Giovanna Almeida Sousa:** Tudo bem?

**Renato Filippelli:** Gi, a gente tá dando uma olhada no backoffice e aparentemente a nossa suspeita que é alguma coisa relacionada no Cong. Eu não sei se você eh consegue nos ajudar a analisar isso em produção, tá?

  
  

### **00:21:45**

  

**Giovanna Almeida Sousa:** Tá. Vou tentar dar uma olhada aqui.

**Renato Filippelli:** Começou mais ou menos 40.

**Giovanna Almeida Sousa:** Uhum.

**Renato Filippelli:** E o que a gente tá vendo é que a maioria das rotas estão tomando 401. Não chega nem nas aplicações, né? Por isso eu não sou suspeita do Kung.

**Aurelio Saraiva:** K. Qu não, o Cong tá retornando que em quatro nas rotas aqui do do

**Renato Filippelli:** Hã,

**Aurelio Saraiva:** backof.

**Renato Filippelli:** 504.

**Aurelio Saraiva:** S nem chega na aplicação. M.

**Renato Filippelli:** Hai

**Ronaldo Dias:** Eu peguei um Ken 4 do Kong em seguros também. em quatro do Kong inseguros também. Talvez não seja nem algo específico do backoffice, tá? A gente tava falando de backofice, mas eu acho que pode ser até mais

**Renato Filippelli:** Eh,

**Ronaldo Dias:** amplo. Talvez foi onde a operação alertou porque percebeu,

**Renato Filippelli:** Ja. Quer ver? Deixa eu usar a AP aí também para ver se tem algum comportamento. Так.

**Giovanna Almeida Sousa:** Ele tá retornando o erro em backofice e em

**Aurelio Saraiva:** Backofice platform.

  
  

### **00:23:56**

  

**Giovanna Almeida Sousa:** mesmo erro nos dois.

**Aurelio Saraiva:** Eh,

**Ronaldo Dias:** O outro caso que eu citei foi um que eu vi um um erro 504 também no 502 no 504 no em seguros,

**Aurelio Saraiva:** Eh

**Ronaldo Dias:** mas o reporte que a gente tem oficial aqui é do backoffice platform, tá?

**Giovanna Almeida Sousa:** Uhum. E aí o erro no backofice é o 503.

**Ronaldo Dias:** 504, né, galera? Só para passar certinho.

**Renato Filippelli:** É, é que assim,

**Ronaldo Dias:** Ja.

**Renato Filippelli:** o backoffice ele tá como tem várias camadas, ele os o erro que tá explodindo é o 401. Mas o que o Aeg tava analisando nos logs, eh, como as rotas não chega nem direito no na aplicação, o Cong tá retornando 504. Nos logs do Cong a gente tá vendo bastante

**Giovanna Almeida Sousa:** M.

**Renato Filippelli:** 504. Então, aparentemente,

**Giovanna Almeida Sousa:** Ja.

**Renato Filippelli:** o Kong tá segurando essa, por isso que a gente não enxerga na aplicação, né? Ou tá, tá parando no Kong. M.

**Aurelio Saraiva:** É, tem várias camadas de erro, né? Porque, por exemplo, alguns aqui tá dando não autorizado, né?

  
  

### **00:26:05**

  

**Aurelio Saraiva:** Aí os lugares erro 500 tá meio despadronizado. Ja.

**Giovanna Almeida Sousa:** Sì.

**Aurelio Saraiva:** Ja. O serviço de autorization parece que também não é, não deu uma verificada aqui se estava retornando corretamente.

**Ingrid Rosselis:** Boa tarde,

**Giovanna Almeida Sousa:** Boa tarde,

**Ingrid Rosselis:** pessoal.

**Giovanna Almeida Sousa:** Inga.

**Renato Filippelli:** Boa tarde.

**Ingrid Rosselis:** Vocês podem me contextualizar o que que que

**Aurelio Saraiva:** Caio mundo.

**Ingrid Rosselis:** aconteceu?

**Aurelio Saraiva:** Não. Eh, a gente tá com diversos erros aqui, tá no backofice platform, tá? Que é eh ferramenta, ela funciona basicamente de BFF, tá? Para várias vários serviços internos, tá? E aí a gente tá tomando alguns erros aqui.

**Giovanna Almeida Sousa:** Sì.

**Aurelio Saraiva:** Quênes1 no backofice, a gente tá tomando 401, tá? Eh, só que a gente tem várias camadas aqui e eles não estão propagando os erros corretamente, tá? Então, quartelzinho aqui não é uma referência boa, tá? Eh, o que parece é que a essas requests elas estão morrendo no próprio BFF,

  
  

### **00:30:09**

  

**Ingrid Rosselis:** Ja.

**Aurelio Saraiva:** tá? Eh, e não chega no serviço de destino, tá? Então, e aí a gente percebeu que tem muito erro também no Congado a essas aplicações. Então, se a gente olhar, por exemplo, o, deixa eu abrir aqui para mostrar. Eh, cadê o Conk?

**Renato Filippelli:** M.

**Aurelio Saraiva:** Achei.

**Giovanna Almeida Sousa:** Sì.

**Aurelio Saraiva:** Eu mudei de browser. Eu tô meio perdido, gente. Desculpa aí.

**Ingrid Rosselis:** Ar.

**Aurelio Saraiva:** Não, eu tô com com zen.

**Ingrid Rosselis:** Ah, tá.

**Aurelio Saraiva:** É o substitou do ar.

**Ingrid Rosselis:** Esse é bom também.

**Ronaldo Dias:** Ah, eu eu tava nos logs de erro aqui do do Kong. Pera aí, deixa eu ver se facilito. Não sei se era mais ou menos isso que você i mostrar que eu aqui eu tô

**Aurelio Saraiva:** É, eu ia mostrar aqui, mas o meu deu erro aqui no meu

**Ronaldo Dias:** filtrando. Boa. É, eu posso tirar o a mensagem de erro aqui. Eu tava filtrando pela mensagem de erro porque eu vi que ela aumentou bastante no período aqui, né, esse connection time out.

  
  

### **00:31:38**

  

**Ronaldo Dias:** Mas eu tô s dias aqui, né?

**Ingrid Rosselis:** O mobile BF é uma das aplicações que tá sendo impactada, né? Ou ele é o próprio eh backoffice,

**Renato Filippelli:** Ele é outra aplicação.

**Ronaldo Dias:** Ele é outra aplicação. É,

**Ingrid Rosselis:** tá?

**Ronaldo Dias:** como ela é de cliente final, pode ser que esteja tendo impacto, mas a gente ainda não teve relatos, tá? Acho que essa é um pouco da suspeita.

**Ingrid Rosselis:** É porque o primeiro logri aqui de time out connection time out foi para para esse cara, né?

**Aurelio Saraiva:** Uhum. Ó,

**Ingrid Rosselis:** R dele.

**Aurelio Saraiva:** Ronaldo, coloca esse filtro aí na do

**Ingrid Rosselis:** M.

**Aurelio Saraiva:** log, tá? Você precisa ligar o live tail ali, tá? senão você não vai conseguir não.

**Ronaldo Dias:** Não vai pegar.

**Aurelio Saraiva:** É muito log, a gente não indexa tudo isso.

**Ingrid Rosselis:** M.

**Renato Filippelli:** Cloud FLIR, eu copiei uma um cur aqui do backofice, coloquei no post, man. Ah, não. Agora trouxe. Acho que tinha inspirado.

**Ronaldo Dias:** Mas era bom dar uma olhada o status da Claud Flir aí, né?

  
  

### **00:32:57**

  

**Ronaldo Dias:** Não sei se aqui ter impacto pra gente.

**Ingrid Rosselis:** procurando ela aqui. O que vocês estão vendo é o erro da,

**Renato Filippelli:** Hum.

**Ingrid Rosselis:** é, tem alguns problemas na

**Renato Filippelli:** Ol flir. Tá, tá.

**Ingrid Rosselis:** clótula.

**Renato Filippelli:** Tem bastante conversinha ali em amarelo.

**Ingrid Rosselis:** Deixa eu ver se tem alguma coisa que parece que seria com a gente. É network performance Norte America. Maior parte das nossas coisas roda em Norte Virgínia, então bem capaz. Eh, o erro que vocês viram foi 500 de status code.

**Aurelio Saraiva:** É, o Cong tá retornando 500, tá? O Cong retorna 500, o BFF chega a 401, né? Mas isso é por causa da das aplicações que estão não estão propagando corretamente os status cod,

**Ingrid Rosselis:** diferença.

**Aurelio Saraiva:** tá?

**Ingrid Rosselis:** Mas você acha que o do 500 do do Kong é bem reliable, né? O das aplicações é que talvez já não seja, né?

**Aurelio Saraiva:** Isso, isso não, o do o do Con tá certo, tá? Eh,

  
  

### **00:34:17**

  

**Ingrid Rosselis:** Tá,

**Aurelio Saraiva:** o do Cong tá certo ali, né? das aplicações é que não tá batendo

**Ingrid Rosselis:** beleza. Teve alguma mudança no Congoffice?

**Aurelio Saraiva:** correto.

**Ingrid Rosselis:** Teve alguma coisa que vocês viram que trigou esse problema ou foi do nada?

**Renato Filippelli:** Nada,

**Ronaldo Dias:** Acho

**Renato Filippelli:** não tivemos deploy nessas aplicações.

**Ingrid Rosselis:** Hum.

**Renato Filippelli:** Começou meio e 40,

**Ronaldo Dias:** que

**Renato Filippelli:** mais ou menos.

**Ingrid Rosselis:** 40. Tá.

**Aurelio Saraiva:** É o acho que o último deploy do Kong foi ontem, inclusive,

**Ronaldo Dias:** é, eu tava vendo isso também.

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** foi de seguros, né?

**Ingrid Rosselis:** É,

**Ronaldo Dias:** às

**Ingrid Rosselis:** uma poderia o outro.

**Ronaldo Dias:** 4:40.

**Ingrid Rosselis:** Tô vendo aqui que o último, a última modificação no service de produção do backoffice platforming da dos user types. Então assim, foi mês passado, já deveria ter ter vindo problema. Eu tô agora avaliando só o dashboard do Kong. Nós temos um SLO que tá vazando, inclusive tá falhado. Faz 2 horas.

  
  

### **00:35:42**

  

**Ingrid Rosselis:** É, aí faz sentido. Deixa eu só quero presente.

**Renato Filippelli:** Está bem intermitente. Tô com rodando uma API de um Pman aqui, né? Simulando o backof, cara. Vai dar time out em algumas e algumas eu levar rapidinho.

**Ingrid Rosselis:** M. Eu

**Aurelio Saraiva:** É, eu dei uma checada aqui, tá, em alguns logs que tá retorno 500 do Cong e nenhuma dessas requests aqui chegou na na aplicação, né?

**Ingrid Rosselis:** acho que não. Uma coisa interessante que eu tô vendo aqui é que a métrica de latency do backoffice e platform tá muito alta. Mas o que eu tô estranhando é se não teve nenhuma não teve nenhum deploy. O que que pode ter causado isso? Aliás,

**Renato Filippelli:** อ

**Ingrid Rosselis:** pode ser alguma aplicação que tá, sei lá, praticamente fazendo um DDOS com o backofice?

**Aurelio Saraiva:** Eh, eu acho difícil, tá? Eh, a gente não tem uma volumetria tão alto assim no backofice ali. Deixa eu até dar uma verificada novamente, tá? Mas a a volumetria, ela de certa forma ela tá estável.

  
  

### **00:37:37**

  

**Aurelio Saraiva:** Deixa eu dar uma olhada. Tá dando double check.

**Ingrid Rosselis:** A app também não teve nenhum log de erro dentro dela, né?

**Aurelio Saraiva:** Não, ela ela tem erro também,

**Ingrid Rosselis:** Que possa explicar o problema,

**Aurelio Saraiva:** tá? ela ter erro,

**Ingrid Rosselis:** tá?

**Aurelio Saraiva:** mas ela quando ela bate em outro serviço, por exemplo, a gente tá batendo em outro serviço, tá retornando erro também.

**Ingrid Rosselis:** Mas aí esse erro então não tá ligado,

**Aurelio Saraiva:** Então assim, então eu acho que tá ligado, tá? Porque eh tudo tá batendo no Cong.

**Ingrid Rosselis:** né?

**Aurelio Saraiva:** Então, por exemplo, quando a request ela a request bate no no BFF, tá? e ela passa pelo Cong, ela chega na aplicação, aí a aplicação ela faz uma consulta para uma terceira aplicação, tá?

**Ingrid Rosselis:** Tá.

**Aurelio Saraiva:** Aí essa terceira aplicação, ela dá erro também no Cong e não chega também na aplicação, tá? E algumas vezes até tá batendo erro diretamente no precofice antes de chegar no

**Ingrid Rosselis:** Tá.

**Aurelio Saraiva:** na aplicação, tá? Então tá meio é esse que o que o Renato comentou, tá intermitente, né?

  
  

### **00:38:39**

  

**Aurelio Saraiva:** Tem horas que passa, mas a hora que passa bate na próxima camada de request, porque tudo passa pelo pelo Cong, né?

**Ingrid Rosselis:** É, é difícil trquear isso.

**Aurelio Saraiva:** Não, mas olhando aqui a,

**Ingrid Rosselis:** aqui.

**Aurelio Saraiva:** na verdade, a gente tem uma volumetria bem alta aí, tá? Vou passar aqui, ó. A gente deu uma deu uma triplicada aqui, parece. Tá, eu vou compartilhar com vocês.

**Ingrid Rosselis:** Para algum aplicação específica ou no geral,

**Aurelio Saraiva:** Não, no backoffice mesmo. Deixa

**Ingrid Rosselis:** tá?

**Ronaldo Dias:** Mas curioso, né?

**Aurelio Saraiva:** eu,

**Ronaldo Dias:** Será que porque volume de de pessoas na operação que deveria puxar esse número para cima não aumentou?

**Aurelio Saraiva:** ó, quer ver?

**Ronaldo Dias:** Será que tem sistema batendo em befice e factory,

**Aurelio Saraiva:** Ó, abri,

**Ronaldo Dias:** alguma coisa assim?

**Aurelio Saraiva:** ó. Se alguém conseguir, se alguém conseguir abrir aí, eu tô,

**Ingrid Rosselis:** Deixa eu tentar

**Aurelio Saraiva:** isso é o que usar,

**Ingrid Rosselis:** aqui.

**Aurelio Saraiva:** tô usando o browser que tá em beta e aí algumas coisas estão quebrando.

  
  

### **00:39:59**

  

**Ingrid Rosselis:** Isso aqui,

**Aurelio Saraiva:** Eh,

**Ingrid Rosselis:** né, que você

**Aurelio Saraiva:** isso eu coloquei, eu coloquei um mês aí,

**Ingrid Rosselis:** quer?

**Aurelio Saraiva:** tá? Se você olhar aí, olha a volometria do request aí,

**Renato Filippelli:** Acho que é mais o é o gráfico.

**Aurelio Saraiva:** olha os saltos que tá dando o gráfico.

**Ronaldo Dias:** lá no final já

**Ingrid Rosselis:** Tá,

**Aurelio Saraiva:** Não, não,

**Ronaldo Dias:** mostra.

**Ingrid Rosselis:** tá por uma semana esse

**Aurelio Saraiva:** o outro gráfico tá hã tá uma semana. Coloca um mês para você

**Ingrid Rosselis:** aqui.

**Aurelio Saraiva:** ver.

**Ingrid Rosselis:** Hum. Ele começou mais ou menos aqui, né, ó.

**Aurelio Saraiva:** Tá vendo? Olha, olha o saldo que deu assim, tá vendo? Ó, ó. no gráfico de sucesso ali, tá? Quantidade de de request, por exemplo, ela tava vindo estável, estável estável, de certa forma volumetria, tá? Mas ali começou a dar um pico muito alto.

**Ingrid Rosselis:** aqui, né? A partir do dia 29.

  
  

### **00:40:44**

  

**Aurelio Saraiva:** Sim, sim.

**Ingrid Rosselis:** É, eu assim, a primeira vista tá me parecendo que pode ser alguma coisa no uso e possivelmente, tipo, por exemplo, alguma aplicação, alguma coisa fazendo requests a mais, quase um DDOS, porque se a gente não teve alteração no Cong, não teve alteração na na aplicação, eh, e começou do nada. Eh, poderia ser da última vez que a gente teve algo parecido que tá que tá me lembrando disso, foi uma campanha de communications, por exemplo,

**Aurelio Saraiva:** É, mas aqui, mas aqui é o osso interno,

**Ingrid Rosselis:** que daí ela meio que é,

**Aurelio Saraiva:** né?

**Ronaldo Dias:** É só se fosse I Factory. Isso que eu fiquei pensando,

**Ingrid Rosselis:** eu tô pensando em alguma coisa tipo isso,

**Ronaldo Dias:** será que alguma coisa assim?

**Ingrid Rosselis:** uma query, alguma coisa em em massa aqui que ela tem esse aumento, ó. que é o que eu vi no Cong.

**Aurelio Saraiva:** Deixa eu então, deixa eu olhar pro outro ângulo aqui,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** então.

**Ronaldo Dias:** mas daria para ver no, a gente pegaria no APM os requests que estão mais batendo, né? Pera aí, deixa eu ver se eu vejo algo

  
  

### **00:41:53**

  

**Renato Filippelli:** É que depende da onde você for ver,

**Ronaldo Dias:** aqui.

**Renato Filippelli:** não vai tá indo porque é o cong que tá segurando aí não chega

**Ronaldo Dias:** É,

**Renato Filippelli:** na aplicação.

**Ronaldo Dias:** mas acho que mas a gente veria um pouco dessa curva antes,

**Renato Filippelli:** Não.

**Ronaldo Dias:** né? O Kong começou a travar agora, mas a gente já pegaria alguma coisa do dia 29 para cá, né?

**Renato Filippelli:** Uhum.

**Ronaldo Dias:** Vamos essa expectativa.

**Renato Filippelli:** Mas Ing, tem alguma coisa a nível de de aplicação que o Kong tem alguma inteligência, alguma eh para travar ou capacidade por eh por aplicação assim?

**Ingrid Rosselis:** Não. Eh, o Cong ele ele tá bem estável até para todo o resto. Eh, a única coisa que tá me preocupando, mas eu ainda não consegui descobrir, é porque a gente tem esse esse P, esse SLO que tá quebrado, que aí tem eh 95% dos serviços com 1% de 01% de conectividade de erro.

**Renato Filippelli:** M.

**Ingrid Rosselis:** Mas aí eu uma coisa que eu já percebi desses SLOs é que muitas vezes às vezes é uma aplicação que gera isso. Então pode ser um caso do backoffice e de fato começou há 2 horas atrás.

**Renato Filippelli:** Угуm.

  
  

### **00:43:15**

  

**Ingrid Rosselis:** Então assim, eh eh é bem no ponto que vocês me falaram que começou a dar o problema no backoffice, sabe? Mas assim, ele parece tudo OK, tá? E ele não deveria ter nenhum eh nenhum nenhum gate específico para aplicações. Uma coisa até que eu fui ver é se vocês tinham configurado a parte de timeouts e não tem. Só que assim, a parte estranha para mim é que se precisasse, se fosse uma coisa nova e aí precisasse aumentar o time out, era uma coisa. Agora começar do nada, sem ter nenhuma campanha, sem ter nada rodando, é que é estranho, sabe? E eu não sei se só aumentar o tempo de o timeout de conexão do Cong aqui ajudaria, sabe?

**Aurelio Saraiva:** Não, acho que só vai piorar. A gente só vai eh aumentar o número de de requisições abertas lá. A gente pode aí acabar derrubando cong. Derrubar é difícil, né?

**Ingrid Rosselis:** É,

**Aurelio Saraiva:** Mas tem os out lá, mas é não vai ser bom.

**Ingrid Rosselis:** deixa eu até ver uma coisa aqui.

**Aurelio Saraiva:** Eh,

**Ingrid Rosselis:** Eu quero olhar pelo containers, inclusive.

  
  

### **00:44:37**

  

**Ingrid Rosselis:** ver se a gente teve alguma alguma surpresa

**Aurelio Saraiva:** tô tentando detectar aqui os usuários aqui que estão acessando para ver se tem alguma um acesso de

**Ingrid Rosselis:** aqui.

**Aurelio Saraiva:** algum usuário específico a mais, sabe? Porque se for alguma automação, deveria aparecer isso.

**Ingrid Rosselis:** Como é que pesquisava o nome do cong? Você lembra de qual que é o nome do service do Coners que tá?

**Giovanna Almeida Sousa:** Hum. Pior que não. Deixa eu ver se eu acho

**Ingrid Rosselis:** Ou será que tá tudo em já no congate?

**Giovanna Almeida Sousa:** aqui.

**Ingrid Rosselis:** Não deveria não.

**Giovanna Almeida Sousa:** Eu não sei se é, mas pesquisando só por cong também aparece alguns erros, mas

**Ingrid Rosselis:** É que aí talvez ele tá indo pro

**Giovanna Almeida Sousa:** aparece

**Ingrid Rosselis:** API.

**Giovanna Almeida Sousa:** Да.

**Ingrid Rosselis:** Queria ver se eu consegui achar o do Wress.

**Giovanna Almeida Sousa:** Sì.

**Ingrid Rosselis:** Só assim não, talvez, né? Não vou lembrar isso. Pera aí.

**Renato Filippelli:** Oh.

**Ingrid Rosselis:** Tá no C Hum. esse nome que eu queria desculpe. É que a gente tá tirando todos os logs desse

  
  

### **00:48:02**

  

**Giovanna Almeida Sousa:** Так.

**Ingrid Rosselis:** cara.

**Renato Filippelli:** А

**Ingrid Rosselis:** Vai ser difícil achar alguma coisa aqui, né? lembrar qual que era o nome que a gente usava. H, não, Highlight.

**Giovanna Almeida Sousa:** M.

**Ingrid Rosselis:** Deixa pegar para o status COVID desse cara. Ele deu um 200. 404 para consultante portfólio propósitos Riret. Autofim, porque esse aqui é BFF, não é? que a gente quer. Deixa eu ver oro.

**Renato Filippelli:** Oi. Você falou o BFF que o nome da

**Ingrid Rosselis:** É, eu tô checando os logs do Coners especificamente,

**Renato Filippelli:** app

**Ingrid Rosselis:** mas aí tem o back eh backofice platform. É esse também. Tem os dois aqui.

**Renato Filippelli:** é que o BFF que faz as comunicações entre as aplicações.

**Ingrid Rosselis:** É esse que a gente tá procurando, não é só o o backoffice platform, né? Tá.

**Renato Filippelli:** Т.

**Ingrid Rosselis:** Deixa eu até checar. Eh, voltando ao live t que eu estava anteriormente, muito bom, ele não trouxe o meu.

  
  

### **00:51:32**

  

**Ingrid Rosselis:** Eu vou trocar o service aqui também para backoffice

**Aurelio Saraiva:** Ка.

**Ingrid Rosselis:** platform.

**Renato Filippelli:** Office platform. É como sugestão, talvez deixar um asterisco depois do platform,

**Ingrid Rosselis:** Deixa eu ver aqui.

**Renato Filippelli:** porque a a gente

**Ingrid Rosselis:** Talvez a gente vai ter que pegar pro só service mesmo. Deixa eu ver se vai dar. Talvez não. Talvez eu vou ter que voltar pro arro. Mas aí é estranho porque ele não tá achando log desse cara.

**Renato Filippelli:** E por plataforma normal você acha

**Ingrid Rosselis:** Uhum. Tentar esse daqui, não tentar

**Renato Filippelli:** Não tenho if.

**Ingrid Rosselis:** assim.

**Renato Filippelli:** É que o o nome do o repositório ele é monorreapo, né? Ele tem tanto a parte de fronte quanto BFF. E aí? Não sei que

**Aurelio Saraiva:** Só para você saber, tá? Tá. A taxa de erro tá aumentando, tá? Tá em 79% já.

**Ingrid Rosselis:** Tá piorando. Inclusive, deixa eu ver o status da Claud se aconteceu alguma coisa aqui.

  
  

### **00:53:36**

  

**Renato Filippelli:** F.

**Ingrid Rosselis:** Apesar que essas apps são todas internas, então o a Cloudf não deveria impactar em nada aqui. Ou elas estão saindo pela cloudfler também.

**Aurelio Saraiva:** Eh, não sai pelo Cong, tá? Mas para chegar nessa aplicação passa pelo Cloud Flare, não diretamente, tá? Passa pelo backofice porque a pescutor precisa logar via SSO, né? Tá no tem uma camada pública ali, né?

**Ingrid Rosselis:** Aí já usa o a usa Cloudfy.

**Aurelio Saraiva:** Uso cloud flash.

**Ingrid Rosselis:** É, a Cloudfy tá com tá com incidentezinho dele do lado deles, tá? Então, eh network performance, né? Agora, o que é estranho para mim é a gente não ter tido, na verdade, deixa eu só checar aqui um segundinho, a gente não teve nada de outros incidentes, né? Porque se fosse a Claud Flir, a gente estaria vendo outras apps com o mesmo problema.

**Aurelio Saraiva:** Sì.

**Ingrid Rosselis:** E a princípio não é o que aconteceu. Deixa eu pensar o que mais aqui que pode ser.

**Aurelio Saraiva:** Pior que esses log aqui do backof nenhum.

  
  

### **00:55:16**

  

**Aurelio Saraiva:** Um deles tá vindo o usuário aqui. Precisou colocar um logo nesse,

**Ingrid Rosselis:** Hum. Aí complica.

**Aurelio Saraiva:** porque se fosse é uma automação de alguém fazendo alguma coisa com IA, pelo menos a gente saberia quem é o usuário. Ja.

**Ingrid Rosselis:** Tem ficaria bem mais fácil de de bater. Eu tô vendo alguns 503 dentro de backoffice, platformulantfólio/proposals. Mas eh como eu tô vendo esses logs pela pelo eh dentro do dos podes do CUB, eu não posso dizer que tá acontecendo mais, acontecendo menos. Eu não tô entendendo, inclusive por que eu não estou conseguindo ver o log do Coners. Inclusive, deixa eu fazer uma coisa aqui.

**Renato Filippelli:** Tá dando muita coisa não autorizada no log do BF Platform BF. Tô sem propósito de gate.

**Ingrid Rosselis:** É, o upstream status é um que a gente quer. Deixa eu ver se eu consigo separar por mais alguma coisa aqui. Quero dar um highlight em status. Vamos up status 499 para que que aqui

**Renato Filippelli:** Так.

**Ingrid Rosselis:** Autorization user permissions. Estranho. Fato.

  
  

### **00:58:21**

  

**Ingrid Rosselis:** Tem alguns upstream status que tá vindo como traço. Iso. Finalmente achei esse cara.

**Aurelio Saraiva:** Achou o erro.

**Ingrid Rosselis:** Não, eu achei o log do porque eu tava olhando pelo terminal e tava horrível, mas eu testei de tudo para achar o log do Cong Ingress. É certo que eu não testei service con.

**Aurelio Saraiva:** Colher aqui. Muito bom que a gente não tá gravando essa reunião. Vamos gravar agora. Pelo menos a gente pega a solução no final.

**Ingrid Rosselis:** É, tô contando que a gente acha uma solução hoje.

**Renato Filippelli:** M. M.

**Ingrid Rosselis:** Esse aqui foi um statong Ingers.

**Renato Filippelli:** Eu

**Aurelio Saraiva:** Se a gente derrubar a aplicação do backoffice.

**Renato Filippelli:** fiz isso umas três vezes já.

**Aurelio Saraiva:** Ah, você já derrubou

**Renato Filippelli:** Já,

**Ingrid Rosselis:** Eita.

**Aurelio Saraiva:** já.

**Renato Filippelli:** já reiniciei. Deixei um minuto

**Ronaldo Dias:** Você falou que o o você tentou escalar mais ela,

**Renato Filippelli:** fora.

**Ronaldo Dias:** mas não deu,

**Renato Filippelli:** Não, o limite é seis.

  
  

### **01:02:48**

  

**Ronaldo Dias:** né?

**Renato Filippelli:** São seis podes.

**Ronaldo Dias:** Que já aparece muita coisa.

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Se pode não, você pode botar mais ali, você pode digitar lá web tracinha e igual 10 se você quiser,

**Renato Filippelli:** Não, não dá.

**Aurelio Saraiva:** tá?

**Renato Filippelli:** OSK ele já derruba, ele não deixa nem ficar

**Aurelio Saraiva:** Ah, tá com out, tá?

**Renato Filippelli:** health.

**Aurelio Saraiva:** Tá quantos

**Ronaldo Dias:** M. M. Yeah.

**Ingrid Rosselis:** A gente não teve nenhuma outra app que tá com problema, né? Só para confirmar. Caram, inclusive é 500, né? É.

**Renato Filippelli:** Ah.

**Ingrid Rosselis:** Deixa eu copiar esse cara que eu quero colocar ele aqui. Vou trazer o status code.

**Renato Filippelli:** Eh, o Claudinho bateu nesse MCT Datadog, falou tudo que a gente viu aqui dentro do backofice plataforma e suspeita de ter algum CPU trópoli e suspeita que talvez a o Node tá com algum comportamento nesse esperado e sugere a gente tentar subir os podos, escalar mais.

**Ronaldo Dias:** Só que aí tem que desabilitar o HPA, então, porque o HPA deve tá baseado em memória, né?

  
  

### **01:04:56**

  

**Ronaldo Dias:** E a memória tá baixa. Se for

**Aurelio Saraiva:** Deixa eu ver aqui. Eu vou mudar.

**Ronaldo Dias:** CPU

**Renato Filippelli:** e talvez colocar mais CPU nos pódios do Recomendação aqui

**Ronaldo Dias:** CPU geralmente a gente não limita,

**Renato Filippelli:** Yeah.

**Ronaldo Dias:** né? É memória que a gente costuma limitar na config, né? Não sei como é que tá o do backoffice aí.

**Renato Filippelli:** É, tá limitado a 200 m.

**Aurelio Saraiva:** Eu

**Ronaldo Dias:** limitado.

**Ingrid Rosselis:** P.

**Aurelio Saraiva:** vou fazer deploy desligando out, tá? Não, na verdade eu vou botar o outc para mais

**Ronaldo Dias:** О.

**Aurelio Saraiva:** fácil.

**Renato Filippelli:** Aproveita e dá uma tonada na CPU aí também.

**Aurelio Saraiva:** CPU. OK.

**Ingrid Rosselis:** Tecnicamente ele tá dentro do limite, tá? Mas vale desabilitar a automação. E a memória tá bem abaixo do do request. Do request não, tá? Tá bem legal no request, mas o limite tá mais acima, né? Uma coisa que é interessante, ó, ele tá sempre bem próximo do máximo de réplicas que vocês estão colocando, tá?

  
  

### **01:06:37**

  

**Ingrid Rosselis:** E como ele tá com memória,

**Renato Filippelli:** Mhm.

**Ingrid Rosselis:** utilização sempre no 80%, quer dizer que esses podão estourando basicamente, né? M.

**Aurelio Saraiva:** OK. Tá fazendo deploy.

**Renato Filippelli:** Event loop no node travando filerando sob carga suspe

**Aurelio Saraiva:** É, mas ainda não explica. Tá chegando no Cong ainda com erro 500 lá e nem chegando na aplicação.

**Renato Filippelli:** Não, não.

**Ingrid Rosselis:** Assim, o total truput do Cong aumentou. API G, mas agora o responsário. Nossa senhora, o que que aconteceu com o BSP accountinho aqui? Teve uma mudança de 500%. A resposta time do backofice ainda continua grande, mas não quer dizer que teve algum problema. do Cong também tão de boas. Muito erro 500, né? Coners, mas eu perguntei aqui, a atualização do Conquings foi feita na terça, então não deve ter relação. Ja. He. Vocês fizeram a alteração na aplicação,

**Renato Filippelli:** Ainda não subiu para no Cai.

  
  

### **01:15:04**

  

**Ingrid Rosselis:** tá?

**Aurelio Saraiva:** É, se não souber esse temp 7 minutos. né?

**Renato Filippelli:** Exato.

**Aurelio Saraiva:** Ah, não, mas tá fazendo build ainda. Cacete.

**Renato Filippelli:** Tá.

**Ronaldo Dias:** Tá

**Aurelio Saraiva:** Aí eu perce assim, não, tá rolando deploy já. Tá s no deploy ali. Tá, tá difícil de terminar por causa do tráfego, né?

**Ronaldo Dias:** não tá buildando os pacotes ainda.

**Renato Filippelli:** He.

**Aurelio Saraiva:** Não.

**Ingrid Rosselis:** É, não consegui achar nada que respondesse a minha pergunta de fato aqui. Parece ter uma um PEF específico, não parece ter algum serviço downstream. A sequestra aumentaram dia 28 de junho, mas não sei se quer dizer muita coisa, né? Aliás, pode ser, né? pode ser que começou a aumentar o número de requests e aí engargalou o projeto,

**Renato Filippelli:** Deploy começou.

**Ingrid Rosselis:** Nice.

**Renato Filippelli:** Ja.

**Rodrigo Antas:** Pessoal, vou precisar ir para outra aqui, mas qualquer coisa pode falar comigo nos likes.

**Ingrid Rosselis:** Tá.

**Giovanna Almeida Sousa:** No serviço de do backofice plataforma tem bastante erro.

  
  

### **01:19:33**

  

**Giovanna Almeida Sousa:** 401. Não poderia ter sido algum token que esperou? Não sei se é uma pergunta válida ou não.

**Aurelio Saraiva:** No você comentou que no

**Ingrid Rosselis:** Так.

**Aurelio Saraiva:** backofice,

**Giovanna Almeida Sousa:** Backofice platform.

**Aurelio Saraiva:** não, porque eh a autenticação ela quem quem gerencia a autenticação é o uma aplicação que tá na frente chamada backoffice. Existe e aí ela propaga,

**Giovanna Almeida Sousa:** M.

**Aurelio Saraiva:** então pro backoffice platform, né? Eh, o 401 tá muito mais relacionado, talvez aí a a à autorização do que a autenticação, né? Mas e eu fiz um double check ali na nas autenticações, no serviço da autorization, né? E e as permissões estão sendo retornadas corretamente, né?

**Giovanna Almeida Sousa:** Hum.

**Aurelio Saraiva:** Não parece que houve mudança na na estrutura de de permissionamento.

**Ingrid Rosselis:** อ

**Giovanna Almeida Sousa:** Não.

**Ronaldo Dias:** Acho que o deploy foi, né? Agora ele só tá gerando coverage.

**Aurelio Saraiva:** Ah, é verdade. Foi.

**Renato Filippelli:** foi, mas eu não gostei não.

**Aurelio Saraiva:** Quer que eu desfça para você?

  
  

### **01:21:25**

  

**Renato Filippelli:** Não deu efeito. As APS que eu tô batendo aqui não.

**Ronaldo Dias:** Ja.

**Renato Filippelli:** Opa, agora de três sucesso uma dá erro.

**Ingrid Rosselis:** A gente chegou aumentar o número de réplicas e o recurso, né?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** É, a gente subiu o número de réplicas,

**Ingrid Rosselis:** Tá.

**Aurelio Saraiva:** Mas tá com out ainda. Tá,

**Renato Filippelli:** É, tá com 10 agora no ar.

**Aurelio Saraiva:** subiu 10, mas subiu sozinho ou você que colocou?

**Renato Filippelli:** Eu que coloquei.

**Aurelio Saraiva:** Ah, tá. Se viesse vero sozinho, a gente já ia descobrir que o problema tava aí grande.

**Ingrid Rosselis:** Uhum.

**Aurelio Saraiva:** M.

**Ingrid Rosselis:** Так.

**Renato Filippelli:** Algumas vão, algumas não. Com base nisso, a gente pode tentar ver se o caminho que as que tão indo, a gente isola os host, eh, a infra e os que não tão a gente dá um pouco mais de zoom, talvez. Sei se seria um caminho de investigação. Não sei. Eu tô, eu me recordo que, cara, faz um tempo, mas alguma coisa que a gente fez em stage depois de dois, três dias, só que a gente percebeu, é que é muito relativo, é muito aberto na verdade que eu vou falar, né?

  
  

### **01:23:12**

  

**Renato Filippelli:** Mas depois de dois ou três dias que começou a a dar problema assim e era questão de era no Kong e no Ingers. Eh, mas pode ter nenhum fundamento que eu tô falando.

**Ingrid Rosselis:** Eu

**Renato Filippelli:** Mas a gente fez mais ou menos essa análise,

**Aurelio Saraiva:** É,

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** é que às vezes pode ter uma eh alguma instância do do cluster que tá comprometido, né? Aí a gente isola e manda tor para um para uma instância específico, né?

**Ingrid Rosselis:** até cheguei a checar. A gente teve uma atualização do Congça-feira, só que aí como já faz uns dias, eu assumi por hora não seria nada de Kong Ingress porque parece tá tudo OK com o recurso, sabe? Inclusive o número de 404 também que ele tá tomando é muito, tá? Ou talvez é porque tá aparecendo demais ali,

**Aurelio Saraiva:** É só que esse 404 quem tá lançando os erros já é o próprio próprio benefício para Lon, né? É outra aplicação já que tá lançando.

**Ingrid Rosselis:** M.

**Renato Filippelli:** Так.

**Ingrid Rosselis:** Então é aqueles que a gente não pode se basear

**Aurelio Saraiva:** É,

  
  

### **01:24:58**

  

**Ingrid Rosselis:** nisso.

**Aurelio Saraiva:** eu acho que tá correto ali, né? Pelo menos esse daí,

**Ingrid Rosselis:** Ah,

**Aurelio Saraiva:** né?

**Ingrid Rosselis:** tá.

**Aurelio Saraiva:** É, eu olhei os erros aqui do do ver aqui do 404, né? E a taxa de erro tá tá normal, né? Então não,

**Ingrid Rosselis:** Ja.

**Aurelio Saraiva:** 404 não precisas olhar.

**Renato Filippelli:** Mas aí não sei se desses que estão dando 401 ing, a gente consegue de alguma forma fazer o rastreio eh das eh das infras que estão passando e para comparar se todas que estão caindo nessa infra ou nessa distância tão com erro, sabe?

**Ingrid Rosselis:** Tô pensando se a gente consegue fazer algo do tipo, viu? Eu nunca fiz, pelo menos. pelo menos. Então, eu não eu não sei necessariamente se a gente consegue fazer algo do tipo. Tô chegando

**Aurelio Saraiva:** Eu, ó,

**Ingrid Rosselis:** aqui.

**Aurelio Saraiva:** eu vou eu vou derrubar o serviço de autorization, tá? Porque só para cargo de consciência, vou resetar todos os pod que estão lá.

  
  

### **01:26:41**

  

**Aurelio Saraiva:** Assim, eu verifiquei tudo ali, né? E assim, a princípio, não tem nenhum problema, né? Mas, né? Vai que ter, né?

**Renato Filippelli:** Mhm.

**Ingrid Rosselis:** Floyd.

**Ronaldo Dias:** Renato,

**Renato Filippelli:** Oi,

**Ronaldo Dias:** opa,

**Renato Filippelli:** M.

**Ronaldo Dias:** a proporção de você tava conseguindo testar fácil pelo backofice de benefícios, né? Eu eu consegui meio que reproduzir alguma coisa equivalente no visualizador de lápis pela aba de análises, que ela dava tava dando um timeout de 30 segundos.

**Renato Filippelli:** É, eu o que que eu

**Ronaldo Dias:** Diminuiu bem a incidência aqui para mim, mas acabei de fazer um teste,

**Renato Filippelli:** tô

**Ronaldo Dias:** aconteceu, mas diminuiu bem. Depois que a gente publicou, você chegou a perceber alguma mudança ou

**Renato Filippelli:** é que como tá bem aleatório,

**Ronaldo Dias:** não?

**Renato Filippelli:** cara, assim, de fato, tá acontecendo menos, mas tá acontecendo, sabe?

**Ronaldo Dias:** Sim.

**Renato Filippelli:** Eu tô testando era uma ORL de Person aqui, dando um get, basicamente. E cara, tô 20 vezes seguido agora quando você começou a falar e não tô tomando mais

  
  

### **01:28:15**

  

**Ronaldo Dias:** É,

**Renato Filippelli:** erro.

**Ronaldo Dias:** então eu eu tava tomando sempre no barra análises o timeout de 30 segundos.

**Ingrid Rosselis:** Ja.

**Ronaldo Dias:** Aí a o próprio front dava um retry mais uma vez e também tava dando e aí agora, tipo, tá retornando sempre,

**Aurelio Saraiva:** Eu acabei de dar o

**Renato Filippelli:** O A falou que deu um restart ali.

**Ronaldo Dias:** né?

**Renato Filippelli:** Será que foi exatamente

**Aurelio Saraiva:** restart,

**Ingrid Rosselis:** Você

**Renato Filippelli:** agora?

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** Ah, talvez você resolver o problema, hein, Aurélio? estressar um pouco mais aqui.

**Aurelio Saraiva:** Tá. Eh, dar uma olhada aqui no gráfico de erro aqui. Deveria estão, talvez tá reduzindo

**Ingrid Rosselis:** deu restart no quê? Desculpa.

**Aurelio Saraiva:** num serviço chamado autorization.

**Ingrid Rosselis:** Tá aqui é de dentro do backoffice, né?

**Aurelio Saraiva:** Não é uma outra e é uma outra aplicação, tá? Eh, é usada por várias outras aplicações,

**Ingrid Rosselis:** Uhum.

**Aurelio Saraiva:** né? O serviço de autorização. Então, que a gente manda, a gente manda o token do cliente, né?

  
  

### **01:29:17**

  

**Aurelio Saraiva:** E a gente retorna quais são as permissões granulares que o eh que aquela pessoa tem. a pessoa pode apertar no botão, pode fazer uma aprovação, pode fazer eh uma busca pro CPF, né? Então ela tá muito granular,

**Ingrid Rosselis:** M.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** Não tomei mais nenhum erro, hein?

**Renato Filippelli:** Nem eu. Eu

**Aurelio Saraiva:** Então o erro tá tá baixando o número de erros aqui. Talvez era isso, hein?

**Renato Filippelli:** falei desde o começo, só não sabia que era isso mesmo.

**Aurelio Saraiva:** Não pode ser que seja coincidência, tá? Vamos dar uma olhadinha. Mas ah,

**Ingrid Rosselis:** que parar isso aqui.

**Aurelio Saraiva:** cara, mas assim, eu eu olhei eu olhei vários 401 ali e eu verifiquei a request que tava vindo do autorization,

**Ronaldo Dias:** Oh.

**Aurelio Saraiva:** tá? Todas elas que estavam vindo do autorizo tava OK, tava chegando, né, as permissões corretas lá, né, ele retornouva 200, tudo bonitinho.

**Ronaldo Dias:** Ó, mas aqui um ponto para botar uma puguinha atrás da orelha também, tá?

  
  

### **01:30:20**

  

**Ronaldo Dias:** Eh, antes da gente subir os o outs do 10 pods, eh, das 10 instâncias, eu tava tomando muito erro. Aí eu fui testando, testando, testando, os erros foram ficando cada vez mais espaçados. Chegou uma hora que, tipo, não tava dando quase nenhum. Aí foi eu acionar você aqui, Renato, para validar. Deu um erro. Isso foi antes do Aurélio, acho que dar o dar o restart nas coisas. Eu já tava percebendo uma redução.

**Aurelio Saraiva:** Ah, é porque o talvez porque o deploy do o deploy do do núcleon, né? Eh, tipo, o C ele termina, tá, quando ele vê que tá estável, mas não quando ele fez rollout de todos os pods, se eu não me engano, é isso, né, Ingrid? A gente não espera, por exemplo, se tem 20 pode rodando, a gente não fica com o cai aberto lá esperando os 20 pode finalizar o deploy, né? A gente olha ali, dois, três deploy, dois, três podes, né? Conseguimos fazer o rollout e depois o núcleo continua, segue o rollout sozinho,

**Ingrid Rosselis:** É, ele troca o réplica 7, né?

  
  

### **01:31:20**

  

**Aurelio Saraiva:** né?

**Ingrid Rosselis:** Então eu acho que na hora que ele deploia um réplica 7 novo e funciona, ele começa de fato, eu acho que ele não espera os 20 pods, não, tá? Porque senão era capaz de dar de dar time out nesse

**Aurelio Saraiva:** É.

**Ingrid Rosselis:** cara.

**Aurelio Saraiva:** Aí é porque a gente tem a gente tem aplicações aí com 100.

**Renato Filippelli:** Ah.

**Ingrid Rosselis:** Sim.

**Aurelio Saraiva:** Pode

**Ingrid Rosselis:** E assim também tem uma questão que eh dependendo do caso, às vezes você tá com HPA e tipo assim, o seu HPA ele vai tentar subir no mínimo, mas aí a sua app tá usando tanto que ela vai chegar no máximo na hora que você deploiar, sabe?

**Aurelio Saraiva:** sim. Ó, os erros no COG pararam, tá? Aqui os erros no con pararam e na aplicação também parou, tá? Parou 100%.

**Ingrid Rosselis:** O último foi 5 minutos

**Ronaldo Dias:** Bom, tá resolvido.

**Ingrid Rosselis:** atrás.

**Ronaldo Dias:** Eu só não tenho total certeza agora qual que foi das duas soluções ou se foi uma combinação delas,

**Renato Filippelli:** Cara, eu tô assim, tá 15 minutos que os o a repass tá no ar do novo deploy ali do do backoffice, né?

  
  

### **01:32:40**

  

**Renato Filippelli:** Eu acho que tem mais relação com alguma coisa do autorization ou ele tava perdido.

**Aurelio Saraiva:** Po, pode, pode ter, tá? Porque a exatamente no mesmo momento que o executei o comando para subir os podes novamente, cara, é exatamente o mesmo minuto que começou a parar aqui,

**Ronaldo Dias:** Али Ah,

**Aurelio Saraiva:** tá? Porque como são dois pods, né, é muito rápido, né? Então ele sobe instantaneamente, né?

**Ronaldo Dias:** então

**Aurelio Saraiva:** Diferente do backofice que leva tava com 10 pods, né?

**Ingrid Rosselis:** M.

**Aurelio Saraiva:** Leva mais tempo para fazer o rollout, né?

**Renato Filippelli:** Acho que talvez vale dar uma uma tunada nessa appí, né, Aurélio de autorization como o

**Aurelio Saraiva:** Eh, tem que dar uma entendida.

**Renato Filippelli:** próximo espaço

**Aurelio Saraiva:** Ela eh, a gente roda aí é o OPA Opent Polist.

**Ronaldo Dias:** Ela

**Aurelio Saraiva:** Eh, a aplicação já é ultrizada, não deveria travar, né?

**Renato Filippelli:** M.

**Ronaldo Dias:** tava tava chegou dar uma olhada,

**Aurelio Saraiva:** Principio tudo normal

**Ronaldo Dias:** ela tava tranquilo de recurso, memória, CPU, tudo normal.

  
  

### **01:33:46**

  

**Aurelio Saraiva:** assim. Nenhuma nenhum excesso de de requisição,

**Ronaldo Dias:** É.

**Aurelio Saraiva:** né? Да.

**Ronaldo Dias:** Pô,

**Renato Filippelli:** Não acho.

**Ingrid Rosselis:** aplicação.

**Ronaldo Dias:** gente,

**Ingrid Rosselis:** Ai, desculpa,

**Ronaldo Dias:** pode falar, pode falar.

**Ingrid Rosselis:** eu só ia fazer uma última pergunta de que a aplicação tá com a automação do perfect scale.

**Aurelio Saraiva:** Qual?

**Ingrid Rosselis:** A de a que ele faz right sizing,

**Aurelio Saraiva:** Não. Ah, mas eu tá perguntando da Torization.

**Ingrid Rosselis:** a autorization, desculpa.

**Aurelio Saraiva:** Não, Torization não tem.

**Ingrid Rosselis:** Tá. Então também

**Aurelio Saraiva:** Tá, ela tem,

**Ingrid Rosselis:** não

**Aurelio Saraiva:** ela não tá com auto scale, nada configurado.

**Ingrid Rosselis:** tá.

**Aurelio Saraiva:** Vamos ver.

**Ronaldo Dias:** Bom, pessoal,

**Aurelio Saraiva:** Ah, tá com tô com

**Ronaldo Dias:** mas eu acho que aparentemente tá sob controle, né? Eu vou precisar fugir para um outro para um SN aqui com com Mazuk,

**Aurelio Saraiva:** curação.

**Ronaldo Dias:** mas acho que tá estabilizada a situação, né? Aparentemente acho que se resolveu, né?

**Aurelio Saraiva:** Sim. Quando que foi o último deploy dessa aplicação? Foi ah, o último depl dessa aplicação foi dia 29 de maio. Ah, não, maio não, é a gente em junho, tá? Faz um mês.

**Ronaldo Dias:** Calma, tentei chão. Rodou um bom tempo. Aí calhou o dia,

**Aurelio Saraiva:** É que não é que não é que a gente fal é que a gente falou é que a gente falou ali dia 29,

**Ronaldo Dias:** né? O dia deu uma enganada.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** 29 de junho,

**Aurelio Saraiva:** Fiquei pensando, nossa,

**Ronaldo Dias:** né?

**Aurelio Saraiva:** cara.

**Ronaldo Dias:** Boa. Falou, gente.

**Ingrid Rosselis:** Valeu, gente. Tchau.

**Renato Filippelli:** Valeu,

**Ingrid Rosselis:** Tchaus.

**Giovanna Almeida Sousa:** Beleza.

**Renato Filippelli:** valeu pela força aí,

**Aurelio Saraiva:** Valeu, gente.

**Renato Filippelli:** valeu. Oi.

  
  

### **A transcrição foi encerrada após 01:35:53**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr