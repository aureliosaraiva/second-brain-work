# ð Observações  

 10 de mar. de 2026

## AE x Contracts - Ajustes para LAP 

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Sone](mailto:fabio.sonehara@creditas.com) [Bel Reis](mailto:isabel.reis@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [AE x Contracts - Ajustes para LAP ](https://www.google.com/calendar/event?eid=NTVnNTI2dnNjczJtZXUxZXA2aG5icGg1dTAgaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.4o6kkkjj54x1) 

  

### Resumo

Revisão das políticas de contratos e arquitetura de dados resultou na decisão de estabelecer o final de março como prazo final para a migração completa da API de contratos para uma nova esteira de *equity*.  
  
**Aprovação e Estrutura de Contratos**  
Decidiu-se que a entrega inicial deve incluir apenas clientes aprovados pelas novas políticas para simplificar o processo. A nova API de contrato deve ser capaz de atender tanto à esteira atual quanto à antiga, criando o contrato sem dependências externas.  
  
**Arquitetura e Uso de IDs**  
Foi estabelecido que dados críticos retornados pelas políticas devem ser salvos na Application (LAP) em vez de buscados diretamente nas políticas, padronizando a coleta. O Acquisition ID deve ser restrito ao topo da jornada e não deve perdurar pela esteira para evitar problemas de interface.  
  
**Prazo Final de Integração**  
O prazo máximo de 2 semanas foi estabelecido para resolver a questão da interface, visando a virada do novo serviço de auto *equity* até o dia 31 de março. Concordou-se que a LAP deve ser sincronizada com os dados cruciais via aggregate e force update antes de gerar o contrato.

### Detalhes

  - **Aprovação de Políticas de Contrato**: Aurelio Saraiva discutiu o processo de atualização de políticas, mencionando que a política de aceitação deve ser consultada, e se houver reprovação, o cliente será direcionado para a "esteira antiga" ou descartado, por uma decisão de negócio ([00:00:00](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.iqibvfs5lgqv)). Eles concordam que, para a primeira entrega, apenas clientes aprovados devem ser incluídos, visando a simplicidade ([00:02:00](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.woshi5n1huzj)).
  - **\*\*Ajuste na API de Contrato para Esteira de \*Equity\*\*\***: Foi discutido que a nova API de contrato precisa atender tanto à esteira atual quanto à esteira antiga e deve ser capaz de criar o contrato sem dependências externas ([00:03:17](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.gbtus01wsy1k)). Aurelio Saraiva notou que ajustes são necessários para evitar problemas de capacidade e retrabalho para o time, pois há um backlog grande de tarefas, como assinatura em tela e adaptação de contratos ([00:04:35](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.cf75pjd4krii)).
  - **Estratégia de Integração e Prazo para Correção da API**: Sone informou que a integração e as APIs de contratos e auto já estão prontas, e sugeriu alinhar com o time de Auto para que iniciem a migração para o padrão correto, usando a integração atual para não bloquear as entregas ([00:05:42](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.pdrgzw7wd742)). Aurelio Saraiva expressou preocupação em deixar ajustes críticos para depois, propondo manter o desenvolvimento e colocar no ar o mais rápido possível para antecipar o aprendizado, mas estabelecendo um \*hard date\* para a virada de integração ([00:06:51](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.cwowwvk5bww5)).
  - **\*\*Uso e Restrição do \*Acquisition ID\*\*\***: O time de Core Migration estava desenvolvendo a integração baseada em uma interface que incluía o \*Acquisition ID\*, mas Aurelio Saraiva afirmou que este identificador deveria ser usado apenas no topo da jornada e não perdurar pela esteira ([00:07:52](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.5o49hve28ldy)). Eles concordaram que o problema envolve a interface da API de contratos e que a nova estrutura deve ser revisada, necessitando de apoio do time de Catalogs para operacionalizar a estrutura antiga ([00:08:59](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.665q4wrs6ysa)).
  - :  \*\*como Fonte de Dados Padrão\*\*: A discussão se concentrou na abordagem de coleta de dados, onde Aurelio Saraiva explicou que, para a nova esteira, dados críticos retornados pelas políticas devem ser salvos na \*Application\* (LAP) ou em outro componente, em vez de serem buscados diretamente nas políticas ([00:10:11](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.4b8ig15ubxd7)). Esta padronização visa maior dinamismo e autonomia para a decisão do produto ([00:11:01](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.x116o8g6hpt5)).
  - **Priorização e Preocupações com Múltiplas Interfaces**: Aurelio Saraiva estabeleceu um prazo máximo de duas semanas para resolver a questão da interface, pois o novo serviço de auto \*equity\* precisa entrar em vigor até o final de março. A principal preocupação é evitar que o time de contratos precise dar manutenção a múltiplas APIs customizadas, o que impediria a evolução da plataforma ([00:12:03](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.5qlrsnuzn61c)).
  - **Necessidade de Atualizar a LAP**: Eles concordaram que dados cruciais (como \*score\* e data de desembolso) precisam ser mapeados e incluídos na LAP, exigindo que o time de Auto bata na API de \*Acquisition\*, colete o \*score\* e salve na LAP ([00:15:34](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.j6umxvniqomt)). Para evitar inconsistências na esteira atual, Sone sugeriu que a melhor abordagem é fazer um \*aggregate\* e \*force update\* na LAP antes de gerar o contrato, garantindo que a LAP esteja 100% sincronizada ([00:18:21](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.yr8lpx2f9k03)).
  - **Escopo de Documentos e Auditoria**: Natan Rodrigues De Oliveira esclareceu que o \*endpoint\* de contratos que requeria uma lista de documentos era focado principalmente em benefícios consignados, e não em auto \*equity\*, indicando que a implementação de documentos pode ser adiada para o momento atual ([00:22:52](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.vi2sptneaq9z)). Sone alertou que adiar a inclusão dos documentos pode aumentar o backlog, especialmente devido a futuras auditorias ([00:23:46](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.f5tiai8aavcx)).
  - **Compromisso de Virada e Prazo Final**: Eles estabeleceram o final de março, especificamente dia 31, como a data limite para a virada, permitindo que a nova esteira já esteja rodando ([00:23:46](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.f5tiai8aavcx)). O compromisso é que o time de contratos ajustará as APIs para consumir da LAP, e o time de Auto alimentará a LAP com as informações, permitindo que ambas as esteiras (nova e antiga) usem a mesma API e o \*endpoint\* antigo seja descontinuado ([00:25:57](https://docs.google.com/document/d/19yLVbRlDDKN6MDwsHCBxzxnQrdXxg3l7WAfgOYk-Dvg/edit?ouid=108913238464406425154#heading=h.qd19437zyzu7)).

### Próximas etapas sugeridas

  - Sone irá subir o perfil ouro no dia seguinte à reunião, assegurando que não haverá problemas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=uVkndtkXqXiH9sKZBOO6DxIVOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 10 de mar. de 2026

## AE x Contracts - Ajustes para LAP  - Transcrição

### 00:00:00

   
**Sone:** B deixar assim abrir ainda não confirmou deixar preparado  
**Aurelio Saraiva:** Deixa o microfone abertoó ampliar oção do se de políticas fal que precisa de conserado. Vai ter que fazer processo de atualização do barc vai ter mas é uma chamada opção. Então eu não sei se é só esse esquema, né? Bassem, a gente tem que fazer autorização do Bassem se a política fizer consultando o Bassin, né? Ah, mas term os termos de uso termos de uso não funcionam já. A gente vai tá tendo que fazer uma política, tem que ela pode reprovar ainda, mas beleza. Vai ser um step a mais, talvez, mas é mais uma coisa que Masol for já vai forme só pega o termo. A pessoa indica o termo, mas fica na responsabilidade das bucional da COPS. Isso cont o que acontece na estrutura atual o quando rejeita, quando rejeita ainda tem tinha um processo de p, não sei se ainda vola, tipo, não sei mais, mas tinha um processo de repescagem, eles rolem uma política para ver se repesca ou não. E aí se essa política também não passar e política. Mas mas não tem interação do usuário, a gente não fica mais ligando pro usuário e perguntando o áudio lá para fazer a gravação.  
   
 

### 00:02:00

   
**Aurelio Saraiva:** Então só não pode ser fonado que a gente tem que já tá fora, a gente vai ter que filtrar, né? Uhum. Possem informar aqui pra nossa primeira entrega, eu deixaria só quem foi aprovado no É isso. Exatamente. Quem foi reprovado, acho que a gente vai ter que cortar muito lente simplicidade. Então, mas a gente chamaria esse fluxo se reprovar a gente joga na esteira antiga como start descarta mesmo. É eu como como tá no começo do funil, dá para o cliente não tá rodando naquele junto com elegibilidade, certo? Então naquele ponto ainda a gente ainda consegue direcionar o cliente para pra gente aí é uma decisão de negócio, quer descartar ou não, mas é nesse ponto a gente conseguiria jogar se for mais tranquilo. Mas eu botaria o como uma tarefa do arcador, tá? Porque me parece que pode ser que não precise em alguns cenários e outros precise. E a gente tem que gerenciar regra diferente. É porque depende da política da C se você usa ou não. Eu troquei a regra aqui tinha um anseio de não usar mais, mas esse anseio ainda cara muita experimentação, teste de pessoal de política para tirar o cinco, né?  
   
 

### 00:03:17

   
**Aurelio Saraiva:** É, confiança. Bom dia. Bom dia. Bom, vamos lá. Eh, então, a gente encontra, né, desenvolveu aquela adaptou o contrato para esteira de equity e aí em conversa com Aurélio, ele trouxe os pontos relacionados ao ID, informações que não estão lá na Lap, né, que não poderia seguir, né, dentro ali da Pay. É isso que você quiser mais isso. Eh, o ponto é que assim, eh, a nova IPI ali de contract, né, ela ela tem que atender não só a a esteira atual, como uma esteira antiga, tá? E basicamente a gente quer ser capaz de criar o contract com tudo que precisa a partir dela sem nenhuma outra dependência externa, tá? Eh, e aí dentro da solução atual ali, a gente tava fazendo requisição para paraquisition para pegar o score, né? Além disso, a gente tava recebendo alguns outros parâmetros adicionais no pelad, né, de de price, que poderia ser postado em price também, né? A gente também tinha outras instituições ali que era data de pagamento, né, que não tinha em uma application, né, a gente tá tá criando isso aí.  
   
 

### 00:04:35

   
**Aurelio Saraiva:** O ponto é que a gente precisava fazer esses ajustes aí, né, antes de autointegrar, sabe? Eh, por isso, né? Eh, a gente não tem capacity, tem tanta tem um monte de coisa de fazer em cont, você sabe, eu tenho assinatura em tela, eh, eu tenho que fazer o preview, eu tenho que fazer a a assinatura tokens, né? Eu tenho que adaptar contract para todas as variações de top, aditivo, não aditivo e tudo mais, porque o backlog é enorme. Então assim, eh, se a gente entregar desse jeito, a auto vai ter que integrar, eu vou ter que voltar nessa tarefa em algum momento para como se mum capacity que eu já não tenho direito, né? E e é difícil de ser priorizado, né? Ou seja, né? Se auto integrou ali, ó, duas semanas depois de eu falar para para alto assim, ó, agora refaz o que você fez aqui, tá? Já não tem, já não tem capac de catelor também, né? Então é, a gente já tem que organizar, na minha visão, eh esse point tem que funcionar do do jeito certo para este feira nova quanto para antiga, né? Pra gente não ter que voltar nesse ponto aqui daqui a duas, três semanas, né?  
   
 

### 00:05:42

   
**Aurelio Saraiva:** Só um um detalhe, Aurélio, a integração já tá pronta, então já as abs já estão prontas do lado de contracts e auto também já tá pronto com essa integração do jeito que tá. Aí é nesse sentido que a gente tinha, o que eu tinha comentado lá que a gente fez uma proposta da gente alinhar com alto para que eles já iniciem a a migração para pro padrão que correto, mas que a gente utilize já o que tem, o que tá pronto, eh, para não bloquear também a entrega que eles têm para fazer aí. Eh, mas aí precisaria, claro, de priorização, né, por parte de alto para fazer essa virada pro, correto, pro para API eh ideal ali, né, o que nós precisamos ter. E aí, a minha proposta seria a gente tentar setar uma data de um ard date ali para falar, ó, dia tal a gente desliga essa PI, tá consumindo o Acquisition ID aqui, não vai mais, não vai mais seguir. E vocês precisam fazer a virada até essa data, né, para que a gente não para que a gente possa balancear o nosso, o que nós queremos de engenharia com a necessidade de produto também, que o ganho é considerável. E acho que tem um outro um outro ponto também.  
   
 

### 00:06:51

   
**Aurelio Saraiva:** Olha, essa estrutura, ela é em parte nova também. Eu acho que tem um valor em a gente colocar no ar e aprender. Então eu faria uma sequência, eu não pararia o desenvolvimento. Uhum. Eu não sei que vai ter priorização de todo mundo, mas se possível eu não pararia, eu colocaria no ar e não pararia o desenvolvimento, já faria. Eu concordo com você. Se a gente pausar as coisas e deixar pro futuro, a gente não vai voltar para fazer. Então, minha sugestão é, se a gente conseguisse manter o desenvolvimento já fazendo ajos ajustes, mas já colocar no ar, porque muito provavelmente a gente vai encontrar algum problema e eu acho que a gente já vai ter que pôr a mão na massa. Então assim, acho que antecipar esse aprendizado tem um valor, tem um ganho. E acho que a gente também destrava outras coisas, mas eu só não não gostaria também de correr o risco de deixar paraa frente que a gente não vai voltar. Aí é na a clássica frase na volta não compra. Quem não ouviu, quem nunca ouviu na volta mãe compra. Em algum momento a gente escuta na vida.  
   
 

### 00:07:52

   
**Aurelio Saraiva:** O eu queria entender assim, entendo. A gente tava, né, o time de SP contra do lado de Al tava construindo isso na esteira ali de core migration. Eh, onde entra o time de Catalion nessa conversa? É porque a integração da esteira antiga, a gente tava fazendo cor migration e a gente fez baseado numa interface que a gente tinha combinado ali com naquele momento naquele momento em que mandava-se, por exemplo, acho que o acquisition, provavelmente é o acho que é o mais delicado ali da das mudanças, né? Eh, só que o concordo com Aurélio, o Acquisition R ele deveria ser usado só no topo da jornada. Depois disso ele não deveria perdurar ao longo da esteira, né? a gente deveria usar outro tipo de informação. Então isso acho até uma discussão maior, porque isso é um problema que a gente tem em vários pontos, né? Mas ok, beleza. Então ali o time desenvolveu estava desenvolvendo baseada naquela interface que a gente tinha combinado. O ponto é o Aurélio contou um jeito faz bastante sentido. Não deveríamos ter acquisition nesse nessa etapa da da jornada assim.  
   
 

### 00:08:59

   
**Aurelio Saraiva:** Não é só usando mas tem várias outras coisas. Eh, então a gente tem um problema de interface da PI de de contracts que precisa de ajustes. E o ponto é eh pra estrutura nova, a gente no nos de cor migration, a gente cor migration não de cor components, a gente vai fazer pensando na na interface nova revisada, mas pra estrutura antiga a gente precisaria do apoio de cató para poder operacionalizar ali. ou seria uma continuidade do do que foi feito em cor migra, que vai ter que ter uma revisão na interface que a gente desenvolveu inicialmente. OK? E tem assim tem um ponto de da definição ainda, né? Que o componente está em conversa com vest para ser o ideal creditas. Eh, e aí a gente vai ter que fazer essa migração porque a esteira atual não vai comportar também. Isso. Esse é o ponto. A gente compartilha da PQ e esse dado, um dos dados é coletado na PQ, que é o score. Uhum. Então isso a gente pode puxar inclusive pra esteira nova, porque também é um requisito para esteira nova. Sim. Mas cordel que a gente criou lá dentro delap.  
   
 

### 00:10:11

   
**Aurelio Saraiva:** Isso, exatamente aquele, mas a gente precisa só puxar, por exemplo, a tarefa de puxar dessa política e gravar lá. É uma atividade ser feita, não? Sim, né? Mas aí, mas aí que tá. Eh, é que na esteira nova, né? Antes de não mandar para contract, eu deveria garantir que a LAP tá 100% atualizada, coletando todos os dados onde for rolando para avançar para para contact, né? Na esteira nova, né? Essa informação já vai nascer no começo, né? Dado que rodou o APT, eu já vou coletar essa informação, já vou p esse standup, né? Eu não vou chegar lá no final contra, né? Descobrir que eu tô sem essa informação na na verdade na esteira nova até tem, mas o problema é o modo de comunicação, como é que funciona. Hoje a abordagem é que a plataforma vai buscar lá na na decisini service ou tipo na na indine, que é só para rodar política, não faz muito sentido, né? A gente tava fazia sentido na na época tinha visão antes, né?  
   
 

### 00:11:01

   
**Aurelio Saraiva:** A visão antes era, pô, é um dado da política, então fica na política, vou buscar qual quiser. Só que agora quando a gente fala mais plataforma, que é uma coisa mais dinâmica e tem muita decisão de produto, em que momento chamar qual política, enfim, como você configura sua política, pra gente não tirar essa autonomia, a gente padroniza a nova application, por exemplo, que é o padrão de resultado final. Porque assim, se tem alguma coisa que a política retorna que é extremamente crítico para pra esteira, você deveria estar sendo salvo na na LC ou algum componente e não a política. A política, eu deveria consultar somente resultado da política, né? Eh, e não e não é fonte de dados, né? Exatamente. Tá bom. Outra sacola. Eh, o assim, eh, eh, eu, eu, eu entendo, né, o ponto aí, eh, tipo, se a gente gerar um compromisso aqui, tanto com o time de Cataló quanto com o time de contra, cara, que assim, no máximo três semanas a gente vai resolver esse negócio. Três de semanas não, gente, na verdade até duas, tá? Eh, por quê, tá?  
   
 

### 00:12:03

   
**Aurelio Saraiva:** Porque a gente precisa botar o serviço de de auto o novo exterior de autoecity eh em até o final do mês, tá? Tem que colocar até o final do mês, então tem que ser resolvido antes desse desse desse desse até o final do mês de março, a gente tem que pagar. E assim e e por e por que eu tô falando que esse aí é o prazo? Porque senão o time de contract, né, vai começar a ter várias IP para dar manutenção. Então ele vai ter IPI de eh freestyle que eu digo lá, ou seja, eu mando todos os dados do jeito que eu quiser, né? Eu já tenho uma enviar exclusivamente para antecipo para antecip para benefícios ali contrato que a gente vai ter que revisitar no futuro. Aí a gente vai ter um contrato de gerar eh uma IPI para gerar contrato na esteira eh antiga, né, por coma com essas variações. Aí eu vou ter que fazer mais uma bifurcação do coisa paraa esteira nova, né? Ou seja, né? O o time de o time de auto de contract, né? eh ele vai começar eh fazer tirar pedido. Então, consignado vai pedir uma coisa, autoeut vai pedir outra, autoec novo vai pedir outra coisa, né?  
   
 

### 00:13:15

   
**Aurelio Saraiva:** E aí a gente vai começar nessa nessa tarefa. Em vez de eu ter uma tarefa para adicionar uma capacidade na na no serviço de contract, né? Eu vou ter tarefa de customização, certo? Eu não, eu aí nesse caso, eu não sou plataforma, né? N sabe, eu sou só um time para centralizar demandas de de contrato, né? E aí acaba que o time não vai conseguir evoluir, vai ficar só fazendo o nossos pastéis aí, né, de demandas que estão surgindo. Então, eh, é mais esse ponto de de preocupação, sabe? Eu acho que assim, ter que estabelecer uma data até a orçamento novo produto. Por quê? Porque senão se se Auto atual não fizer a migração para um novo formato, significa que a gente já vai ter que criar um quarto formato de de integração, sabe? Por quê? Porque senão a esteira nova vai ter que se adaptar à esteira antiga para poder funcionar o mesmo contrato, né? Aí se eu tiver que integrar ali, ah, eu já tenho dois consumidores usando uma IPI que com que deveria ser sido restrito, né? Então assim, esse esse é o risco, sabe?  
   
 

### 00:14:21

   
**Aurelio Saraiva:** Eu acho que a gente tem que, eu não vejo o problema da gente lançar, mas a gente estabelecer alguns compromissos aqui de dessas mudanças que precisa ser feita, né? Qual? Isso é importante mesmo. Tem tem como time da fazer se para base em negada aqui. Só para dar transparência para vocês, nós estamos agora tratando causas saíes de tímid. Essa é o direcionamento ali do I. Uhum. Aí tá vindo essa demanda que tá é um escopo catalógico, mas não teria a prioridade devido a data que vocês estão estipulando aqui, mas sendo que é um enigor para um time de arquitetura, talvez o inercessivo poder ainda para Mas pelo que eu entendi que eles são eles não têm capas. É isso. É, tá bem bem afetado aí até dúvida. Eh, a gente já sabe qual que é o ideal com a integração de cont só lá perdid fica ponto. Sim, mas os dados que precisam está na lap porque a gente vai ter que ajustar tudo eh na esteira como um todo. Na tama pior quais são as coisas que a gente vai ter que passar pra lap lá em complexo?  
   
 

### 00:15:34

   
**Aurelio Saraiva:** É porque assim é aí pelo que eu tô pensando com relação ao prazo, né? A gente vai ter que mapear toda a esteira e colocar esses dados todos na lapteração de per que que seria o acquisition para LAP. Isso deveria acontecer. Eh, me parece muito grande fazer isso em duas semanas. Não, na verdade não, né? A gente mapeou os campo lá, né? A gente tem data de desembolso, a gente tem o core, né? E as outras informações tá em price, né? Sim. Eh, e assim isso a colocar esses campos da NAP é assim, é um dia saída do cara, colocar esse colocar disponibilizar esse na lap é um dia para para fazer, né? O que auto vai ter que fazer? Auto vai ter que bater no IP de de acquisition realmente, tá? Então assim, o ponto é, eu tirei agora, não é contra que vai bater no IP de Requisition, a outro vai ter que bater no IP requisition, pegar os cor e salvar na lap. Então esse que é o ponto que vai ter que ser feito, né? Ou seja, se o corro já tiver, ele vai ter que pegar no cor, né?  
   
 

### 00:16:32

   
**Aurelio Saraiva:** Não é que o o score, por exemplo, é que ele falou de aquisi a gente falou de aquisição ID porque na verdade é o externo ID que a gente usa para rodar política, o identificador da política, mas a busca é na política. política, me dá seus outputs. É isso. Não, beleza, mas eu faço isso do lado do copo. Beleza, mas eu vou fazer isso do lado do copo, né? Pego os dados lá e salvo. Salvo ali. Isso mesmo. No retorno da política é pegar esse output que tá vindo da política e salvar no application. Sim. Seja naquisition, seja lá, mas em algum lugar tem que ter e auto tem que buscar esse dado e salvar ali. Então assim, não é mapear todos os dados da esteira, né? Porque auto atual, né? Ele só tem que fazer isso no final, ele só tem que preencher os os campos, né? Ele já tem os dados em vários pontos. Ele só tem que pegar os dados em vários pontos e salvar. Não tem modificação na esteira, né?  
   
 

### 00:17:17

   
**Aurelio Saraiva:** Ele tem que ver só quais políticas tem esse outpot lá dentro, né? É, deixa fazer uma onde estão esses dados. Então, mas se contra ia bater em acquisition para pegar o cor. Porque que a também não bate? Porque que eu tenho que verificar? Ah, sim. A mesma coisa. É por isso que era mais fácil. O pior cenário, na verdade, é só bater naquele point lá do sempre faz um agregate antes de chamar e a gente já lá. Sim. E aí e os outros dados lá de de que relacionado a price tá tudo na no pint de price, né? Se a gente quiser fazer nesse tempo, com certeza é a única saí porque senão a gente tem que mapear e ajustar em cada pedaço. Que auxilia fazer aos poucos.  
**Sone:** Conforme eu vou pegando os outputs lá, eu já pego esse campo a mais também. Isso. Mas é que assim, só que isso na na esteira na esteira atual de auto equity não é muito viável. Se eu tentar fazer isso ao longo da esteira, eh, para preencher manualmente, né, em pedacinho pedacinho, eh, eu posso chegar lá na na lá na na etapa final de gerar o contrato, eu posso ter alguma inconsistência.  
   
 

### 00:18:21

   
**Sone:** Por quê? Porque eu não sei o side effect que acontece na AP, na na esteira na esteira toal. Eu posso simplesmente fazer uma chamada de lá que simplesmente some com esse campo porque da forma como tá implementado em algum local. Então por isso que no final da da esteira de auto eh antes de mandar para contract, né? Eh tem que ter o agregate completando todos os dados, inclusive enviando dados que eu já sei que eu já já enviei, né? Garantido que ela tá 100% sincronizada. Ele já faz o processo soberano, ele já faz um force update. Force update. Por qu para garantir para garantir que eu tô gerando contrato, né? E eu tenho a lápis 100% atualizada com DAT. Então, por isso que não vale a pena eu mandar isso ao longo da esteira. Já se eu já tenho que forçar na no final, não vale a pena eu me refatorar, né? Verdade. Bom, gente, os campos a gente não tem na lap ainda. E se tiver faltando algum, acho que isso é algo que a gente poderia talvez absorver como Não, é isso. Eu tô fazendo já.  
**Aurelio Saraiva:** Esse eu eu já eu já puxei já, eu já tô com os perros  
   
 

### 00:19:22

   
**Sone:** trabalho de incluir realmente na na hora da desse force update,  
**Aurelio Saraiva:** abertos  
**Sone:** digamos, no final o trabalho de contract com contract,  
**Aurelio Saraiva:** e consumir da lápida dessa ser esses campos, né? Exato.  
**Sone:** né? E aí tem todos os padrões lá. Então tem só um ponto lá que do score lá pra gente só rever que a gente conversou ontem que o asa é uma  
**Aurelio Saraiva:** Cor  
**Sone:** sigla de auto score. Ah, eu tô fazendo flexível ali para ter vários  
**Aurelio Saraiva:** diferente, aí a gente pode flexibilizar, não é isso aí? Acho que é só esse detalhe que falta, mas as discussão tava aberta lá seguir aquilo, né? Se alguém tiver algum ponto para colocar também, é um momento, a gente já fecha esse esse negócio. Acho que tá caminhando. Acho que é isso, é uma questão da gente entender prioridade. Isso acho que eu vejo que é importante para ter a nova pro futuro do que a gente tá fazendo hoje também, porque o antigo tem que continuar funcionando. A nosso tá transbordando, a gente vai, eu acho que isso vai ser muito tranquilo assim, se a gente for fazer igual como se fosse um agregador compar a gente faz rapidinho, né?  
   
 

### 00:20:32

   
**Aurelio Saraiva:** E a gente vai ter que fazer lá e a gente vai ter que fazer aqui também em nova também. É separado. É, tem separado, cada um do seu basicamente. Meu o meu ponto aqui até, gente, é deixar a pessoa negócio clar que vai entrar mais uma coisa que mesmo seja muito simples, não é muito simples, porque aí a fazenda também não faz tudo sozinha. Tem o esforço. É mais um item pro nosso F9 que eles sabem, os dois ali sabem que tá com a Uhum. Mas beleza, bora. Tem que fazer. Vamos fazer. Eh, tem mais um ponto que precisa ser feito ali, é a parte de documentos, tá? O corte a lista de documentos que precisa ser enviado para BSP contras, né? Documentos físicos digitais. Eh, esses documentos digitais a gente vai ter que, já tem o document aqui, né? A gente vai ter que ir lá em documentalizar a referência dele pra lap, tá? Por quê? Pra gente não precisar passar os documents também, né? Document ele deveria conseguir pegar esse documento automaticamente direto em document, né?  
   
 

### 00:21:38

   
**Aurelio Saraiva:** Só usando lá perdita. Perfeito. É, são mas é só um update lá no é só fazer um um pet no relation do do document, né? Passando os parâmetros. Aí eu não sei a integração nova tá utilizando docum usando docum, só que ele já manda com ID, certo? na hora de postar. Manda a lista  
**Sone:** Tid não é mesmo. Ah, não.  
**Aurelio Saraiva:** No.  
**Sone:** Você fala nova nova. Eu falo a integração autoecity atual com BSP cont. Na integração atual eu acho que tá só aquele pilod normal do corpo. Aí eu não lembro o que que tá passando. Isso precisa ajustar. E aí o ponto da naqueles documentos que estão lá que ele replica também para lá tem que colocar esse metadado a mais aí. É porque eu na contrato que eu tinha visto com Nathan, né, e tinham já uma lista de de documente é assim, já se já existe esse document ali, se já existe o documenti, eu só vou lá adicionar um metadata no document, né, e eu não preciso informar o document para contract também, né? Só lá pedir el deveria ser capaz de conseguir obter essas informações.  
   
 

### 00:22:52

   
**Sone:** É contra que com lapid documents para listar os documentos. Tudo que tem esse lag tudo que tem esse e já tem correlation document. Sempre você fez até falando  
**Natan Rodrigues De Oliveira:** Só um ponto aqui, pessoal. Gente, só eh é só um só um ponto aqui, não? Então, esse esse esse end point que a gente criou eh precisava dessa lista de documentos, mas era muito mais focando em benefícios, tá? para auto equity, a gente não tá não tá usando a lista de documentos. Então, se for necessário uma implementação,  
**Aurelio Saraiva:** Ah\!  
**Natan Rodrigues De Oliveira:** alguma coisa mais, acho que a gente pode deixar isso de lado para esse momento, tá? Porque apenas para para consignado que a gente precisa fazer a inclusão desses documentos lá lá na data  
**Aurelio Saraiva:** Ah\!  
**Natan Rodrigues De Oliveira:** prév,  
**Aurelio Saraiva:** Ah, tá. Menos mal, perguntando,  
**Natan Rodrigues De Oliveira:** beleza?  
**Aurelio Saraiva:** mas tem alguma questão deoria?  
**Natan Rodrigues De Oliveira:** Menos mal, né? M.  
**Aurelio Saraiva:** Porque eu lembro que às vezes  
**Sone:** tava algumas coisas da auditoria que depois tava fazendo o levantamento manual,  
**Aurelio Saraiva:** rolava,  
   
 

### 00:23:46

   
**Sone:** sabe? Documentos. É, tem é isso assim,  
**Aurelio Saraiva:** mas Ah.  
**Sone:** dá para dá para não fazer agora, sabe? Se o povo pensar em entrega, né? Dá para deixar eh dá para fazer um kin desse desse tipo aí na sequência. É, é só pensando que talvez possa aumentar o cateló, porque depois quando vem, ah, aquela auditoria é para onde? Para amanhã lá contra o celé. Aí, deixa eu só que que você desenha.  
**Aurelio Saraiva:** Minha prioridade é se isso não tá não tá afetado a decisão é sua. Policiais é um presenteor. Exatamente. O tempo acabou, mas eu v datas qual a perspectiva de vocês? tava vendo aqui, talvez dia 31 funcione seria, nós estamos no final de um sprint, a gente faria o refinamento até o final dessa semana, criamos um sprint para tratar isso. E aí uma gordura aí de no funciona para  
**Sone:** Você  
**Aurelio Saraiva:** vocês final do mês? Ah, eu acho que sim, porque a gente já vai est em pelo menos a gente rodando a nova, né? E aí, só antes de colocar em produção, a gente só vai ter que alinhar o rollout para usar a esteira com auto de até a gente esperar ficar pronto para pegar o mesmo modelo e sóc lápis, né?  
   
 

### 00:25:12

   
**Aurelio Saraiva:** Uhum. A gente vai ser melhor. Mas a ideia é a gente então depreciar aquela lista que a gente manda de document document ID, né? No Sim, na entrada ali. É, nem depreciar, né? Porque só vai ter auto usando, né? Vai matar isso aí. Ah, sim. Mata, né? É, é que eu fiquei nessa dúvida, Natã, não precisa mesmo documento assinado para ter registrado lá em BSP. Se a gente trabalho, fez ah, não vai ficar assinado lá dentro, agora que eu lembrei. É lá dentro mesmo, né?  
**Natan Rodrigues De Oliveira:** Exatamente.  
**Aurelio Saraiva:** Do É, tem a gestão do documento, documento assinado. Mandar mais,  
**Natan Rodrigues De Oliveira:** Isso aí.  
**Aurelio Saraiva:** não. É que a gente fazia gestão do nosso lado da assinatura. Agora eu esqueci esse fluxo novo. Nossa, que dentro não mesmo assim touro a gente que só Ah,  
**Sone:** o relacionamento e do e pega uma dúvida.  
**Aurelio Saraiva:** sim, isso.  
   
 

### 00:25:57

   
**Aurelio Saraiva:** Tá beleza. Aí M.  
**Sone:** Então posso subir esse perfil ouro amanhã? Tranquilo. Não vai ter problema. Pode não. Problema não. Não vai ter. Graças a Deus. Falo que ia demorar mais duas semanas aí meu pescoço fora. Tá bom. Aí fica o compromisso então da gente já fazer a virada no no fim do mês, né? No mais pro pro dia 31. A gente vai ajustar as APS do lado de contra, né, para já consumido a lap e o time de alto vai alimentar a LAP com essas informações vir. A gente troca pr as duas esteiras, tanto pra nova quanto pra antiga de É. Aí as duas vão consumir dessa API e a gente mata o end point velho, tá? Eu acho que só um detalhe aqui é é assim contra que já acho que assim na sequência aqui já tem que priorizar já adaptar nova, tá? Eh, e assim que já já tiver OK, né, a gente já deveria já passar para para alto, né, auto conseguir priorizar, né, assim, a gente volou 31, OK, mas vamos tentar antecipar isso aí, não vamos deixar tentar deixar ela por último dia para executar, soltar o quanto antes em stre pra galera conseguir ter essa porque pelo pelo tipo de alteração assim, eh, para mim é certeza que o time de concur vai terminar esse esse end point aí eh muito antes da metade do mês. assim, porque é um não é uma alteração tão tão complexa ali, é basicamente pegar os campos da lápis só e deixar de utilizar que existe, tá? Então o pont já vai tá pronto já para para ser para ser utilizado. Então assim, já dá para auto já planejar a execução desse desse fluxo aí, tá? Uhum. 30 minutinhos do Natã tá pronto e um docinhos a zica aqui, hein?  
**Natan Rodrigues De Oliveira:** Fica de boa,  
**Sone:** Rápido,  
**Natan Rodrigues De Oliveira:** Guilher.  
**Sone:** eu mando um docinho para você.  
   
 

### A transcrição foi encerrada após 00:27:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr