# **ð Observações**  

 jul. 2, 2026

## **Fluxo pagamento**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Inaya Omena (Nay)](mailto:inaya.omena@creditas.com)

Anexos [Fluxo pagamento](https://calendar.google.com/calendar/event?eid=MGQ1cGo3YTBvcWtvdWhycW1taWI4bmUzcTEgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?usp=drive_web&tab=t.803cef6yvivq) 

  
  

### **Resumo**

A reunião abordou a reformulação da automação de débitos e os desafios técnicos com a API existente.  
  
**Otimização do processo de débitos**  
A reformulação da esteira de automação visa eliminar formalizações manuais. O objetivo principal é manter apenas o pagamento como etapa manual no sistema.  
  
**Desafios técnicos da API**  
Falhas na integração com a API de verificação exigem validações manuais constantes. A equipe contorna intermitências regionais para garantir a precisão dos dados financeiros e fiscais.  
  
**Estratégias de mitigação e risco**  
Pagamentos de valores elevados exigem confirmações rigorosas de dados bancários antes do desembolso. Medidas adicionais asseguram conformidade com requisitos de fundos e restrições específicas de estados brasileiros.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Definir fluxo: Verificar o processo atual de débitos de Inaya Omena para otimizar a automação na nova esteira Autock.

  
  

### **Detalhes**

  - **Reformulação do processo de débitos**: Aurelio Saraiva explicou que a empresa está reformulando o processo de débitos na nova esteira de Autock, visando automatizar a maior parte das etapas para eliminar a necessidade de formalização manual, mantendo apenas o pagamento como uma tarefa manual por enquanto ([00:02:30](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.wecxps1jc2l8)).
  - **Fluxo atual de contratos e interface no sistema**: Inaya Omena (Nay) descreveu o fluxo de trabalho onde os contratos chegam em uma fila no sistema ("banquinho"), sendo necessário aplicar um filtro de "auto" para identificar as propostas, ignorando casos de benefícios ([00:03:30](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.8pggakpnh9ne)). O sistema utiliza um sinalizador vermelho para indicar débitos; quando nenhum débito é detectado, o sistema processa o pagamento automaticamente, salvo em casos de erro ([00:06:08](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.imadugkgvbww)).
  - **Desafios com a API da Zapay e validação de boletos**: A verificação de débitos é realizada através da API da Zapay, que apresenta intermitência e falhas na exibição de débitos de certos estados, como Minas Gerais ([00:07:12](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.m6zmyq1hjyj6)). Inaya Omena (Nay) relatou que, quando a API não retorna os débitos, o time de liberação fornece o boleto, que é inserido manualmente no sistema ([00:07:58](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.p934zlrpm085)). A API realiza a soma dos valores automaticamente, e Inaya Omena (Nay) atualiza esses dados na aba da SCD para que ocorra a dedução correta do valor líquido ([00:08:51](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.ymaqcu0s0os)).
  - **Procedimentos de verificação de débitos e comunicação interna**: Para casos onde os débitos não aparecem na API, Inaya Omena (Nay) verifica no Slack se há boletos pendentes ou entra em contato com o time comercial para confirmar se o débito foi quitado pelo cliente ([00:09:27](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.ylyw71gcq01o)). A validação dos boletos é realizada pelo time de liberação, sendo que, em alguns casos, o time comercial solicita o documento ao cliente, dependendo da possibilidade de emissão própria ou pelo próprio cliente ([00:10:20](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.kj9ml2wba8j7)).
  - **Validação em casos de débitos repetitivos**: Em situações que envolvem múltiplos débitos de mesma natureza, Inaya Omena (Nay) acessa o MDO para confirmar quais multas específicas devem ser pagas, utilizando o número da infração ou do auto. Essa verificação é necessária para evitar pagamentos incorretos ou a quitação de débitos que estejam em fase de recurso, sendo também possível utilizar prints das APIs anexados à linha do tempo como suporte ([00:11:13](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.owmjxye7wkve)).
  - **Pós-pagamento: Aprovação, Gravame e Desembolso**: Após a finalização do pagamento, Inaya Omena (Nay) aciona o botão de aprovar no sistema, o que move o processo para a tentativa de inclusão de gravame. Uma vez que o gravame é incluído, o processo segue para a fila de desembolso, onde permanece por um período de 5 a 10 minutos antes de ser movido para operações pagas ([00:12:07](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.6wq1t95a09wg)).
  - **Estratégia de mitigação de risco para pagamentos de alto valor**: Em casos de débitos com valores elevados ou quando o sistema retorna uma pendência de correção de dados bancários, Inaya Omena (Nay) evita realizar o pagamento via API de imediato. A equipe aguarda a confirmação dos dados bancários para realizar nova tentativa de pagamento, prevenindo prejuízos caso o desembolso não seja concretizado, garantindo assim que a garantia do veículo seja confirmada antes da quitação ([00:12:58](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.8b8whxaxqexx)).
  - **Requisitos dos fundos e desafios por UF**: Inaya Omena (Nay) ressaltou que a verificação de débitos atende a exigências dos fundos e da BSP, assegurando que não existam impedimentos ou vícios no veículo. Estados como Minas Gerais, Rio Grande do Norte e Mato Grosso do Sul impõem restrições que bloqueiam a inclusão do gravame se houver débitos, exigindo atenção dobrada, enquanto Sergipe apresenta limitações por falta de vínculo das APIs com o DETRAN local ([00:14:41](https://docs.google.com/document/d/1B1-TG6Wsbw-Ib-gj9bav636b2kvEO4dTna-WbgmCIpo/edit?ouid=108913238464406425154#heading=h.m5yx6xgbc88k)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xI2_60TClBqiE4ETJOB4DxIROAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Fluxo pagamento - Transcrição**

### **00:02:30**

  

**Inaya Omena (Nay):** Oi,

**Aurelio Saraiva:** Oi, tudo bom?

**Inaya Omena (Nay):** tudo bem? E

**Aurelio Saraiva:** Bom, né? Ah, vamos lá aproveitar teu tempo aqui para te liberar aí,

**Inaya Omena (Nay):** você?

**Aurelio Saraiva:** né? Eh, eu precisava eh a gente tá fazendo reformulação do processo de débitos ali, tá? Na nova esteira de de Autock, tá? Assim,

**Inaya Omena (Nay):** Uhum.

**Aurelio Saraiva:** uma boa parte do processo ele vai ser automatizado e a gente não vai ter o trabalho de formalização ali, tá?

**Inaya Omena (Nay):** Угуm.

**Aurelio Saraiva:** Eh, para fazer checagem e e outras validações, né? A única coisa que vai ficar manual é o processo de realmente pagamento por enquanto, né? Tipo, porque é pagamento, né? Tá falando com dinheiro, né?

**Inaya Omena (Nay):** Угу.

**Aurelio Saraiva:** E aí eh eu precisava verificar e exatamente qual que é o o qual que é o processo hoje que você faz, assim, chegou um contrato, né? Que que o que que você faz assim com o contrato?

  
  

### **00:03:30**

  

**Aurelio Saraiva:** Só pra gente entender, né?

**Inaya Omena (Nay):** Certo.

**Aurelio Saraiva:** e eh do contrato e onde que você verifica cada coisa, né? Como é que você sabe que chegou um contrato para você fazer um débito, um pagamento, né? E assim por diante,

**Inaya Omena (Nay):** Uhum.

**Aurelio Saraiva:** né?

**Inaya Omena (Nay):** Boa. Eu tô aqui no banquinho e milagrosamente não tem nenhuma proposta velho para mim. Provavelmente em quantos segundos deve cair algum, mas tô atualizando aqui pra gente poder ver para ficar mais fácil.

**Aurelio Saraiva:** Tranquilo. Consegue compartilhar a tela

**Inaya Omena (Nay):** Uhum. Só um

**Aurelio Saraiva:** comigo?

**Inaya Omena (Nay):** minuto. É, essa aqui é o banquinho, né, onde vem as propostas aqui. A maioria dessas propostas que estão aqui no início, por enquanto é tudo de benefícios, tá? A gente pode ignorar elas. Aqui eu sempre vou filtrar por auto, né, com a L e não tem um contrato.

  
  

### **00:04:50**

  

**Inaya Omena (Nay):** Só quando a gente tá precisando parece que não apareça. Vou ver se tem algum aqui de gravando pendente que tá parado por débito.

**Aurelio Saraiva:** Tá bom.

**Inaya Omena (Nay):** É só tira uma dúvida. essa automatização do do processo dos débitos, eh, ela vai validar por onde? Por dentro do tetrã ou pelas API mesmo?

**Aurelio Saraiva:** pela zap aí. Sim, a gente usa ainda a mesma mesma fonte ainda,

**Inaya Omena (Nay):** Uhum,

**Aurelio Saraiva:** né?

**Inaya Omena (Nay):** entendi. Tá com bastante caso em gravando pendente por conta da teimozinha, que a teimozinha fica retentando, né? Inser o gravame a cada 20 minutos.

**Aurelio Saraiva:** Gra,

**Inaya Omena (Nay):** E aí tem bastante casa aqui. Aí tô demorando uma vida, velho, para

**Aurelio Saraiva:** entendi.

**Inaya Omena (Nay):** carregar.

**Aurelio Saraiva:** Mas aí, beleza. Ah, aí na processo de aprovação aí, né?

**Inaya Omena (Nay):** Uhum.

  
  

### **00:06:08**

  

**Aurelio Saraiva:** Eh, aí aparece o contato,

**Inaya Omena (Nay):** É

**Aurelio Saraiva:** por exemplo, para você que tá as dívidas, né?

**Inaya Omena (Nay):** isso. Eu vou pegar um contrato aqui.

**Aurelio Saraiva:** Hum.

**Inaya Omena (Nay):** Pera aí que ele já foi pago, mas eu ainda consigo abrir ele aqui nessa fila. Se eu digitar aqui na URL e pediu pegar só não vai dar para mim mostrar os provavelmente porque já vai ter cerado

**Aurelio Saraiva:** Não, tranquilo.

**Inaya Omena (Nay):** né aqui. Opa.

**Aurelio Saraiva:** Угуm.

**Inaya Omena (Nay):** Ó, ali na fila, eh, vai cair o proposta pra gente. Eh, e aqui essa, esse banner vermelho que indica pra gente se tem débitos. quando não tem débitos e não possui que ele nem para aqui na nossa fila, ele já paga automaticamente, exceto se tiver algum erro, né? Mas para pros casos que tem desapio ou que tem que a gente faz o processo aqui manual. Então esse caso aqui já viu sinalizado. Basicamente o que que a gente vai fazer sempre vai ser pegar a placa, jogar aqui nas API e o CTF.

  
  

### **00:07:12**

  

**Inaya Omena (Nay):** Talvez esse aqui seja aberto o débito. Deixa eu ver. Não, acho que não. Ah, não. Tá assim, né? E é normalmente os débitos quando eles vão aparecer aqui no desaper simples vão aparecer com essa carinha.

**Aurelio Saraiva:** Ага.

**Inaya Omena (Nay):** Só que o pessoal de emissão costuma incluir só o que tá vencido.

**Aurelio Saraiva:** Entendi.

**Inaya Omena (Nay):** Eh,

**Aurelio Saraiva:** Mas,

**Inaya Omena (Nay):** como esses dois,

**Aurelio Saraiva:** mas aí, mas aí nas AP vai você ver tudo, né?

**Inaya Omena (Nay):** hum,

**Aurelio Saraiva:** Inclusive os AVC e também a o o os os vencidos,

**Inaya Omena (Nay):** isso na teoria, né?

**Aurelio Saraiva:** né?

**Inaya Omena (Nay):** Porque a ZAP ela é extremamente intermitente. Então vamos supor, às vezes o, por exemplo, o estado de Minas não tá trazendo multa.

**Aurelio Saraiva:** Uhum.

**Inaya Omena (Nay):** Então as multas quem tem que anexar pra gente o boleto é o time lá de liberação.

  
  

### **00:07:58**

  

**Inaya Omena (Nay):** Eles anexam pra gente o boleto de do pagamento do débito. E aí eu subo aqui nessa opção de adicionar boleto,

**Aurelio Saraiva:** Угуm.

**Inaya Omena (Nay):** já que não tá aparecendo. Eh, tem essa questão dessa intermitência que as APIs têm com deessa comunicação, né, com os detrãs. Então, eh, que eu saiba, os times costumam validar no Detran e nas APS os débitos estão aparecendo, principalmente para as FS restritivas. Hoje a gente basicamente só tem duas, né, que é Mato Grosso do Sul e Rio Grande do Norte, mas eh é para aparecer aqui e aí quando não aparece a gente faz o pagamento via

**Aurelio Saraiva:** Tá? Aí você seleciona ali,

**Inaya Omena (Nay):** boletic.

**Aurelio Saraiva:** né? E aí manda confirmar e aí ele vai dando baixa nos nos boletos, né?

**Inaya Omena (Nay):** É exatamente. Aí eu seleciono o débito,

**Aurelio Saraiva:** Tá?

**Inaya Omena (Nay):** confirmo o pagamento, né? Aí o valor daqui eu tenho que informar aqui na na aba da SCD porque essa confirmação que vai fazer o desconto do valor líquido.

  
  

### **00:08:51**

  

**Inaya Omena (Nay):** Então eh aqui já tá,

**Aurelio Saraiva:** Mas aí,

**Inaya Omena (Nay):** né?

**Aurelio Saraiva:** mas aí atualizar o valor. Se você,

**Inaya Omena (Nay):** X

**Aurelio Saraiva:** se você pagou três boletos ali, você soma manualmente esse processo.

**Inaya Omena (Nay):** eh não, na verdade aqui, ó, a própria Zapay vai dando para mim o valor, ó, atualizado,

**Aurelio Saraiva:** Ah, tá.

**Inaya Omena (Nay):** tá vendo?

**Aurelio Saraiva:** Aí você pega o valor,

**Inaya Omena (Nay):** pela soma.

**Aurelio Saraiva:** tá aí direto já,

**Inaya Omena (Nay):** Aí eu só copio isso aí eu coloco aqui e opa,

**Aurelio Saraiva:** né?

**Inaya Omena (Nay):** tipo, é que aqui não vai dar certo porque esse contato que já foi par, mas eu colocaria aqui,

**Aurelio Saraiva:** Uhum.

**Inaya Omena (Nay):** coloca data e confirma.

**Aurelio Saraiva:** Ok,

**Inaya Omena (Nay):** Aí esse valor vai subtrair do valor líquido, então a gente vai receber menos esse valor que vai tá aqui sempre todas as vezes. É,

**Aurelio Saraiva:** entendi.

**Inaya Omena (Nay):** mas basicamente é isso, tá?

  
  

### **00:09:27**

  

**Inaya Omena (Nay):** Vai vir a proposta pra gente, a gente vai fazer a vai verificar se tem Zapay ou não. Pesquisa os débitos aqui na Zapay. E aí, eh, os casos que não aparecem os débitos aqui, a gente comunica o time de liberação. Primeiro a gente vê no SLEC se é algum caso que é via boleto, né, que não tá aparecendo os débitos nas API. E se é um caso que que é realmente só vias API, a gente costuma retornar pro comercial para perguntar se o cliente fez a quitação daquele débito, que é por isso que tá aparecendo, ou se realmente é só uma intermitência da Zap e a gente fica aguardando ela retornar. Mas é assim, é

**Aurelio Saraiva:** Tá, entendi.

**Inaya Omena (Nay):** simples

**Aurelio Saraiva:** E aí quando tem o boleto ali para pagar, o cliente manda o boleto. Eh, beleza, você adiciona aí, né, eh,

**Inaya Omena (Nay):** de débito.

**Aurelio Saraiva:** o boleto para pagamento,

**Inaya Omena (Nay):** Sim.

**Aurelio Saraiva:** tá? E quem que pega esse boleto? É o time de comercial.

  
  

### **00:10:20**

  

**Inaya Omena (Nay):** É que eu saiba é o time de comercial e quem faz a validação do boleto é o time de liberação para confirmar ter

**Aurelio Saraiva:** E mas e o time de formalização também ou

**Inaya Omena (Nay):** feito também é que assim eu não sei exatamente como que é o

**Aurelio Saraiva:** não?

**Inaya Omena (Nay):** processo antes da da esteira aqui de pagamento, mas eu sei que normalmente eles solicitam o boleto ao cliente ou o próprio time

**Aurelio Saraiva:** Aham.

**Inaya Omena (Nay):** de acho que de emissão que vai atrás para conseguir emitir, tipo o boleto de minas é simples. Então a gente consegue emitir aqui, mas eu sei que tem algumas fs que o é só o cliente que

**Aurelio Saraiva:** Uhum. Tá. E e aí,

**Inaya Omena (Nay):** consegue.

**Aurelio Saraiva:** por exemplo, para você saber os boletos que tem que pagar, hoje você acessa o MDO lá para poder saber o que que precisa

**Inaya Omena (Nay):** Isso. Tem alguns casos,

**Aurelio Saraiva:** pagar.

**Inaya Omena (Nay):** por exemplo, eh, eu não sei se eu vou ter algum aqui para te mostrar, mas tem casos que o cliente ele tem débitos muito parecidos.

  
  

### **00:11:13**

  

**Inaya Omena (Nay):** Tipo assim, o o cliente de São Paulo, ele foi e tomou o mesmo tipo de multa várias vezes e aí aquele mesmo tipo de multa vai gerar o mesmo valor. Nesses casos,

**Aurelio Saraiva:** Uhum.

**Inaya Omena (Nay):** a gente costuma confirmar no MDO quais são as multas que é para ser pagas pelo pelo número da infração, pelo número do auto.

**Aurelio Saraiva:** Certo.

**Inaya Omena (Nay):** Então, pra gente não acabar quitando um débito que sei lá, às vezes o cliente tá recorrendo, a gente confirma lá no MDO. Mas só em casos que são diversos débitos, sabe? Tipo, muitos débitos parefiz a gente tem que fazer essa confirmação para não quitar nenhum débito errado. A gente confirma lá na no MDO. Normalmente o pessoal tá colocando agora na linha do tempo, mas tem uma galera que anexa, né, tipo o print das API. Aí a gente também consegue ver pelo printos dois pros dois jeitos.

**Aurelio Saraiva:** Tá, entendi. Tá. E aí depois quando você finaliza o pagamento, o que que você faz

  
  

### **00:12:07**

  

**Inaya Omena (Nay):** Então, eh, deixa eu voltar aqui para minha proposta.

**Aurelio Saraiva:** aí?

**Inaya Omena (Nay):** Deixa só ela aqui. Eu ten um tempinho que não sabe nada aqui. Tá estranho, hein? Depois, acabei de voltar do almoço, já tenho que ver com o pessoal se aconteceu alguma coisa. Mas enfim, eh, depois que a gente faz o pagamento, aqui embaixo vai ter um botão de aprovar. saiu dessa fila,

**Aurelio Saraiva:** Mhm.

**Inaya Omena (Nay):** vai vir pra fila, na verdade primeiro ele passa aqui em gravame pendente para fazer a tentativa de inconsolvame. Gravame incluído,

**Aurelio Saraiva:** Угуm.

**Inaya Omena (Nay):** vai pra fila de desembolso, se não for um caso comção, né, que eh vem paraa fila do desembolso, que ele costuma ficar alguns minutos, tipo uns cinco, seis, de 5 a 10 minutos, ele fica aqui com esse estato de pagamento executado e aí depois para ele ir para operações pagas. Tem alguns casos também, eh, por exemplo, é um débito muito grande.

  
  

### **00:12:58**

  

**Inaya Omena (Nay):** O cliente tá devendo, sei lá, R$ 12.000 de de débitos da desapio nesses casos que o cliente tá com débito muito alto e e que dá retorno de dados bancários, deixa eu ver se tem aqui. Nesses casos, a gente não costuma fazer o pagamento das API. Então, tipo assim, a gente espera o desembolso realmente de fato ocorrer ali informar conta nova. pro pagamento com os dados corretos, a gente faz uma nova tentativa de pagamento para aí sim a gente pagar, porque eh o fluxo hoje é tipo assim, analise o caso, vê as API, se entrar o Gravame você paga as API dele. Entrou o Gravame, você tem garantia que aquele veículo é seu. Aí nos casos onde dá a aguardando aguardando correção de dados, né, que é o retorno de dados bancários e o valor é muito alto, então a gente costuma segurar porque pode acontecer do consultor não conseguir falar com o cliente, enfim, tendo possibilidades da gente não conseguir desembolsar. E aí se a gente já fez o pagamento dos débitos,

**Aurelio Saraiva:** Угуm.

**Inaya Omena (Nay):** acaba sendo um prejuízo para acreditos desse valor.

  
  

### **00:13:57**

  

**Inaya Omena (Nay):** Mas basicamente o fluxo ideal é analisa, vê que tem zapay, busca os débitos aqui. Se são débitos muito repetidos, confirma no MDO que tá tudo OK. Faz ali o pagamento, vai ter o gravamento inserido e depois ele vai ser desembolsado. Só tem algumas exceções, mas que são mínimas, né? Graças a Deus, a maioria dos clientes tem pouquinhos débitos, não são tantos assim, mas a gente toma esse cuidado

**Aurelio Saraiva:** Uhum. Não, perfeito. Bom, eh,

**Inaya Omena (Nay):** também.

**Aurelio Saraiva:** eh, obrigado. Acho que isso já me esclareceu bastante coisa já. Acho que a gente já consegue definir o fluxo ali do pra gente chegar esses débitos corretamente para você aí já, né?

**Inaya Omena (Nay):** Boa. É,

**Aurelio Saraiva:** É, eu eu acho que não muda nada para você assim no dia a dia,

**Inaya Omena (Nay):** então a importância dos débitos é mais Uhum.

**Aurelio Saraiva:** tá? Não vai mudar nada para você, tá?

  
  

### **00:14:41**

  

**Aurelio Saraiva:** Eh, talvez tenha uma tela diferente para você consultar hoje débito, caso você tenha dúvida, que não vai ser mais o MDO,

**Inaya Omena (Nay):** Boa. Não, não tem problema. É que o os casos ASAPI pra gente é mais uma exigência dos fundos do

**Aurelio Saraiva:** né?

**Inaya Omena (Nay):** que da BSP em Sim. Então os fundos solicitam que os débitos tenham que o que a gente não o veículo não pode ter, né? A garantia não pode ser nenhum débito anterior, não pode ser nenhum tipo de vício e etc.

**Aurelio Saraiva:** Mhm.

**Inaya Omena (Nay):** E aí aqui pra gente é só os casos que a gente mais toma cuidado são de UF restritiva, por exemplo, Minas que bloqueia quando tem divida ativa, Rio Grande do Norte, Mato Grosso do Sul. E Sergip e Sergip as API não não conseg não tem vínculo com essa UEF, então não aparece os débitos pra gente eh de modo algum. E é e também é feito o pagamento via um banco específico que é o Banes, né, que é o banco de Sergipe. Eh, são esses únicos casos que pra gente realmente causa uma preocupação. Então, dia restante é tranquilo,

**Aurelio Saraiva:** Угуm.

**Inaya Omena (Nay):** tipo São Paulo, que é o nosso maior originador que a gente tem, é super tranquilo. Agora, para essas outras webs, a gente toma um pouco mais de cuidado porque bloqueia mesmo a inclusão do Gravam. Então, cliente tem um débito no Rio Grande do Norte vencido, tá? Não é todos os débitos. Então o cliente tem um débito vencido no Rio Grande do Norte. A gente certamente não vai conseguir incluir o Gravame até baixar aquele débito, porque eles colocam o bloqueio, o próprio Detran. Mas de resto é

**Aurelio Saraiva:** Tá, fechou. Então,

**Inaya Omena (Nay):** tranquilo.

**Aurelio Saraiva:** obrigado. Eh, qualquer coisa eu te chamo likes novamente se eu tiver uma dúvida aí.

**Inaya Omena (Nay):** Fechou.

**Aurelio Saraiva:** Fechou?

**Inaya Omena (Nay):** Combinado.

**Aurelio Saraiva:** Olha, obrigado, hein?

  
  

### **A transcrição foi encerrada após 00:16:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr