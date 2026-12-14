# ð Anotações  

 22 de set. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [](mailto:guilherme.zangali@creditas.com.br)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA5MjJUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.rjgcvdjzvw3q) 

  

### Resumo

Daniely Luz Santos, Aurélio Saraiva e outros participantes discutiram a janela de sincronização para cadastro de pessoas e problemas de agendamento de reuniões, decidindo marcar uma reunião presencial para discutir o planejamento do próximo trimestre. Aurélio Saraiva, Rodolfo Borges Oliveira e outros debateram a análise de serviços e a migração de dados PII, com foco na estratégia de descontinuação de dados em "servicing" e "invoice". Por fim, Pedro Correia, Aurélio Saraiva, Henrique Luiz Sousa e Rodolfo Borges Oliveira discutiram a consistência de dados, débitos técnicos e otimização da migração, com o objetivo de finalizá-la até o final do ano.

### Detalhes

  - **Janela de Sincronização (100 segundos)** Daniely Luz Santos perguntou sobre a janela de 100 segundos para o cadastro de pessoas. Aurélio Saraiva explicou que essa janela foi definida arbitrariamente e serve para permitir que o mesmo usuário que faz a requisição de criação de usuário no ALF insira os dados, mesmo antes da sincronização completa do ID, evitando o bloqueio do fluxo ([00:00:00](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.hrfm188x7tj)). Eles mencionaram que isso é um ajuste para não bloquear o fluxo e esperar por um carregamento.
  - **Problemas de Agendamento de Reuniões** Henrique Luiz Sousa e outros participantes discutiram sobre a dificuldade de agendar reuniões, especialmente ao tentar cancelar eventos recorrentes, como a reunião de segunda-feira ([00:06:09](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.uy08m1qa9qq2)). Daniely Luz Santos sugeriu que seria necessário criar novos agendamentos para outros dias da semana.
  - **Planejamento para o Próximo Trimestre** Daniely Luz Santos propôs marcar uma reunião presencial de uma hora e pouco para discutir o planejamento do próximo trimestre ([00:08:41](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.7ijzcs74jg9h)). Aurélio Saraiva informou que estaria disponível para reuniões presenciais na terça-feira à tarde e nos outros dias. A reunião foi agendada para terça-feira, das 15h às 17h, com a confirmação de presença de Aurélio Saraiva, Eduardo Costa, Pedro Correia e Henrique Luiz Sousa ([00:09:53](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.66dyw57xim5h)).
  - **Análise de Serviços e Migração de Dados PII** Aurélio Saraiva conversou com Rodolfo Borges Oliveira e Paz, e identificou que a maioria dos serviços está consumindo dados de "person" em formato de somente leitura ([00:11:53](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.wsf472ip9jy0)). Ele destacou que apenas "servicing" salva dados PII (Informações de Identificação Pessoal), como endereço, e-mail e telefone, que são alterados ao longo da vida do contrato, e esses dados são atualizados em "person". Aurélio Saraiva também mencionou que "fund eligibility" salva uma cópia inteira dos dados no momento da assinatura do contrato, mas não são modificados posteriormente, e não faz sentido migrá-los para "person" devido à otimização das *queries* ([00:12:52](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.mr0pkal30m2u)).
  - **Estratégia de Migração e Refatoração de Serviços** Aurélio Saraiva enfatizou que não faz sentido refatorar serviços extensivamente para remover dados PII, pois isso não é o contexto da "user account" e pode gerar inconsistências. A estratégia ideal é mudar a referência da versão para "person" e remover o parâmetro "Va" nos serviços existentes, focando a maior parte do trabalho em "servicing" para sincronizar dados PII, pois é o único serviço que os atualiza constantemente ([00:15:03](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.4wthamuhjyl5)). Eles também decidiram não adicionar "toquit" em serviços como "collection" e "finox" devido a conflitos de dependência ([00:16:22](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.leaaj025pq1t)).
  - **Discussão sobre Consistência de Dados e Débitos Técnicos** Pedro Correia expressou preocupação com a consistência dos dados, especialmente em relação ao histórico de contratos e futuras operações, e sugeriu a realização de testes de carga para avaliar a capacidade do sistema em lidar com o volume de requisições. Aurélio Saraiva concordou, mas reiterou que não é o papel da equipe reescrever serviços complexos, como "fund eligibility" ([00:18:40](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.bv7kmyy0s1s5)). Eles decidiram que, para serviços que salvam CPFs como referência, será aberto um débito técnico para as equipes responsáveis, com o apoio de auditoria e *compliance*, visando a remoção ou refatoração desses dados no futuro, sem que a equipe atual precise realizar as refatorações mais complexas ([00:24:18](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.3bitt74ndc0k)) ([00:33:33](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.h6b32eie1xgh)).
  - **Descontinuação de Dados em "Servicing" e "Invoice"** Daniely Luz Santos perguntou se "servicing" deveria escutar atualizações de dados. Aurélio Saraiva esclareceu que "servicing" deve descontinuar o armazenamento de dados de "person", pois isso garante que não haverá manipulação de dados por outros desenvolvedores fora da *home* de "person" ([00:31:22](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.32x2cgqifh5r)). Rodolfo Borges Oliveira comentou que "fund" e "invoice" manteriam alguns dados como endereço e nome devido a rotinas de *background*, e que "invoice" também poderia ter seus dados de "person" substituídos por versões, mas isso demandaria uma refatoração maior ([00:32:32](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.ml1kvsb4r2dh)).
  - **Otimização da Migração e Prazos** Henrique Luiz Sousa e Rodolfo Borges Oliveira concordaram que a nova abordagem simplificará drasticamente a migração, tornando-a mais rápida e permitindo que seja concluída até o final do ano, possivelmente até 10 de dezembro ([00:34:38](https://docs.google.com/document/d/140yAXA9ZYqyhOk4QHMiw3O3kGyNroLIXTnY8El2cPmE/edit?ouid=108913238464406425154#heading=h.746sj5criyhh)). Eles revisitarão o roteiro e os refinamentos com base nessa simplificação.

### Próximas etapas sugeridas

  - Daniely Luz Santos deixará marcado os 100 segundos para validar essa questão quando houver alguma situação.
  - Henrique Luiz Sousa cancelará a reunião de segunda-feira.
  - Aurelio Saraiva trará um presunto para Pedro Correia em dezembro.
  - Daniely Luz Santos marcará uma reunião presencial das 15h às 17h na terça-feira para o grupo fazer o planejamento do próximo trimestre.
  - O grupo deverá ter uma iniciativa para fazer um teste de carga para validar se conseguirão aguentar o overload de requests futuramente.
  - O grupo deverá abrir um card para cada serviço que está salvando CPFs como débito técnico, para mapear posteriormente como uma iniciativa do programa Person.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=zSNo3LJKsPsad9Y77u4NDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 22 de set. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Oi, valeu.  
**Eduardo Costa:** Olá, bom dia.  
**Aurelio Saraiva:** Eu tava na outra col mandou uma mensagem. Qual errado?  
**Eduardo Costa:** É que tem a agenda da da, né? Então, confunde na segunda. M.  
**Daniely Luz Santos:** Sim. Eh, ô Ara, eu tava olhando o documento aqui, eu vi que tem uma janela de 100 segundos para as altera pro cadastro da pessoa.  
**Aurelio Saraiva:** Foi, foi a arbitrário, tá? Chutei, não tem regra nenhuma aí, tá?  
**Daniely Luz Santos:** pergunta se era baseada algum algum motivo, se é se tem alguma regra dentro do lead for que impact isso.  
**Aurelio Saraiva:** Não. Eh, isso acontece. Eh, eu vou tercer em mudo porque funciona lá em consignado, tá? Que que acontece?  
**Daniely Luz Santos:** M.  
**Aurelio Saraiva:** Eh, a primeira coisa que acontece no consignado é é a validação do ATP e criação do usuário do ALF, tá? Só que eh quando eu cria um usuário no Alf, automaticamente cria uma pers e leva alguns milissegundos da sincronização de da sincronização ali, tá? Eh, só que dependendo da velocidade que a pessoa avança ali, né, por exemplo, avança tudo mais lá e tem que salvar o nome da pessoa.  
   
 

### 00:05:01

   
**Aurelio Saraiva:** Então, tem uma uma etapa seguinte que é assim que eu conseguir autenticar eu já salvo o nome da pessoa e outros dados imperso, tá? Só que não rolou ainda, por exemplo, a sincronização, porque eu tô com um token ali de de cliente, né? Eh, e esse token teoricamente não teria acesso à aquela peça. Por quê? porque não rolou a sincronização para sincronizar o ID ainda. Então, durante uma janela muito pequena ali assim, né, eu tô deixando o mesmo usuário que Kiropston, né, eh, inserir os dados, né, até que o Alf termine de fazer a sincronização ali, tá? Tem uma pequena janela ali para não bloquear o fluxo e faz assim, ah, espera um loading aqui até tudo finalizar, né, mais por causa disso, tá?  
**Daniely Luz Santos:** Não. Beleza.  
**Aurelio Saraiva:** E aí eu coloquei sem porque funcionou ali, tá? Ah, eu não tem que entender outros cenários aí, tá? Depois quando for usar bom dia, M.  
**Daniely Luz Santos:** Não. Beleza. Deixei aqui marcado o os 100 segundos para mim, que é quando tiver alguma situação validar também essa questão, mas acho que faz sentido.  
   
 

### 00:06:09

   
**Henrique Luiz Sousa:** Gente, bom dia.  
**Eduardo Costa:** Bom dia.  
**Daniely Luz Santos:** Ver que a Pedro acho que precisa cancelar a dele de segunda.  
**Eduardo Costa:** O Rodolfo tá na agenda da dele também.  
**Henrique Luiz Sousa:** Eu vou cancelar da da segunda-feira.  
**Daniely Luz Santos:** Pior que terrível calendário, né Henrique? Porque para você cancelar de segunda, você vai ter que criar umas de toda terça, toda quarta, toda quinta, toda sexta.  
**Henrique Luiz Sousa:** É, acho acho que dá para pôr customizado, né?  
**Daniely Luz Santos:** Não é bom.  
**Pedro Correia:** Não é só ajustar o evento.  
**Aurelio Saraiva:** Não, você vai lá terça é só de terça fecha.  
**Pedro Correia:** Ah.  
**Daniely Luz Santos:** Não, gente, mas é porque a recorrência ou é dá, é verdade, dá para deixar terça, ou sexta.  
**Pedro Correia:** É,  
**Daniely Luz Santos:** É verdade.  
**Henrique Luiz Sousa:** É.  
**Daniely Luz Santos:** É. E aí, Pedro? Band Aurélio.  
**Pedro Correia:** Cara, caiu uma chuva hoje aqui em casa. Não sei se caiu para vocês, mas de manhã, mas sério, de madrugada parecia que ia cair o mundo assim, bem feio.  
**Henrique Luiz Sousa:** aqui tá também.  
**Aurelio Saraiva:** Ah, que inveja, né?  
**Pedro Correia:** Ja.  
**Henrique Luiz Sousa:** Hum.  
**Daniely Luz Santos:** Aqui, aqui também eu tô em São José dos Campos hoje e aqui também choveu bem assim durante a noite toda, mas tá bom.  
   
 

### 00:07:19

   
**Daniely Luz Santos:** A gente refrescou. Eu tava aqui vivendo com o Aurélio Vive, porque tava quente para caramba. O São José é muito quente. Tava muito quente aqui. A casa não é preparada pro calor, então tô bem feliz com resfriada.  
**Henrique Luiz Sousa:** Eu mandei aqui.  
**Daniely Luz Santos:** Alguém mandou mensagem?  
**Henrique Luiz Sousa:** M.  
**Eduardo Costa:** ou alguém entra lá para resgatar ele, né? Eu mandei mensagem também.  
**Pedro Correia:** Você vai vir nessa semana que vem, né?  
**Aurelio Saraiva:** També que vem. Sim. Estarei aí presente.  
**Pedro Correia:** Vai me trazer o presunto ou não, cara?  
**Aurelio Saraiva:** Presunta não.  
**Pedro Correia:** É uma é só uma bandejinha.  
**Aurelio Saraiva:** Ai ai. Não, não. Dezembro eu levo, tá? Ó, prometo.  
**Pedro Correia:** Cara, ó, aí toda vez a gente vai lá, a gente sai para ou para jantar ou para tomar uma cerveja.  
**Aurelio Saraiva:** Que presunto, cara. Nossa, em dezembro, dezembro a gente eu levo um pedaço aí.  
**Daniely Luz Santos:** ainda é parado pela vigilância sanitária.  
**Aurelio Saraiva:** Não, tem tem não tem como levar assim, mas eu eh eu tenho que achar o a a que eu posso levar, né?  
   
 

### 00:08:41

   
**Daniely Luz Santos:** Eh,  
**Aurelio Saraiva:** É que assim, é que o Pedro tem uma referência ali da de Madrid, né? Que eles vendem específico para lá, né? Só que aqui em Valência não é não tem, sabe? Tem que achar, né?  
**Eduardo Costa:** É, não pode ser um artesanal, tem que ser um de mercado que tem selo de vigilância sanitária, tudo bonitinho, senão eles vão barrar.  
**Aurelio Saraiva:** Sim, sim. que ele tá lacrado.  
**Eduardo Costa:** É.  
**Aurelio Saraiva:** Ainda mais que tem um monte de bactéria.  
**Daniely Luz Santos:** pessoal, Ah, desculpa. Eh, o que eu ia propor, Jacural, vai estar semana que vem é a gente fazer o planejamento do próximo quarter, sei lá, marcar uma reunião de uma hora e pouco no Imperson, pra gente discutir o planejamento do próximo quarter. Que que vocês acham?  
**Eduardo Costa:** Boa.  
**Henrique Luiz Sousa:** О.  
**Daniely Luz Santos:** Já vou puxar aqui, tá? M.  
**Pedro Correia:** É, acho que uma boa sim.  
**Aurelio Saraiva:** Tá, eu só até para você saber, eu só vou conseguir no imperson eh da terça-feira paraa tarde, tá? Eh, pros outros dias, tá?  
   
 

### 00:09:53

   
**Daniely Luz Santos:** Que que vocês acham?  
**Aurelio Saraiva:** Na segunda, isso, na segunda, eh, na segunda e na e na terça pela manhã.  
**Daniely Luz Santos:** Um olhar, eu tô olhando aqui as agendas, mas aí tem vários.  
**Aurelio Saraiva:** Tá, tá bem complicado. Não consigo nenhum dia. Vou até vou até bloquear mesmo.  
**Daniely Luz Santos:** É, não sei se das, não sei se das 3, à das 4, das 3 às 5, talvez nem todo mundo consiga ficar todo o tempo, mas sei lá, das 3 às 5 na terça vocês conseguiriam.  
**Henrique Luiz Sousa:** Eu  
**Aurelio Saraiva:** Aham. Eu sim.  
**Daniely Luz Santos:** Beleza.  
**Eduardo Costa:** Por mim pode ser também.  
**Daniely Luz Santos:** Eu vi o eu vi o sim do Pedro. Eh, Henrique e Rodolfo.  
**Pedro Correia:** Eu posso  
**Daniely Luz Santos:** Vou dar vou dar uma marca.  
**Henrique Luiz Sousa:** consigo também.  
**Daniely Luz Santos:** Beleza. Boa gente. Gosto marcar aqui para já pegar um tentar a sorte de uma sala, por exemplo. Ку.  
**Henrique Luiz Sousa:** Não.  
**Daniely Luz Santos:** Bom, consegui sala e consegui dar. Eh, eu mandei para vocês semana passada o a questão de alteração e eu joguei várias coisas que eu tava com dúvida ali, porque eu acho que a gente podia discutir se não tiver alguma pauta mais importante, eu queria poder discutir um pouquinho ali, porque tem coisas que eu não eu não tenho não tenho certeza, mas joguei alguns ajustes já fiz conforme os comentários da Auréliia, mas algumas coisas acho que a gente poderia discutir.  
   
 

### 00:11:53

   
**Daniely Luz Santos:** O que que vocês acham?  
**Aurelio Saraiva:** Pode ser. Eh, só tenho um ponto para comentar aqui antes rapidinho, tá? Eh, já entro nesse ponto da eu conversei com o Rodolfo hoje de manhã aqui, né? Porque na semana passada eu dediquei um tempo para ler todos os documentos lá de discovery, tá? Que Rodolfo tinha feito, né? Eu li todo o serviço, mapei item a item ali, né? E comecei a estudar algumas coisas, tá? Eh, aí com base neles ali, né? Eh, na sexta-feira eu eu consegui trocar uma ideia rápida com pais, tá? para discutir algumas coisas relacionado a essa essas migrações aí, tá? Eh, o que a gente identificou ali é que assim, a maioria de serviços ali estão consumindo per formato só leitura, tá? Eh, quase nenhum de serviços tá salvando dados PI, tá? Assim, tá salvando dados PI como CPF, tá? Mas não tá salvando nome, não tá salvando endereço, não tá salvando telefone, tá? Eh, ou e-mail, coisas assim, tá?  
   
 

### 00:12:52

   
**Aurelio Saraiva:** Usa só o CPF. ou person ID ou version ID como referência para buscar uma persona, tá? Ou seja, apesar disso, o CPF é um dado imutável, né? Então, eh, tranquilo. Temos apenas um único serviço que salva dados ali em, eh, dentro do do ecossistema, tá, que é servicing, tá? Ele tem uma cópia dos dados de endereço, e-mail, telefone, blá blá blá, né? E nome da pessoa. E esses dados são alterados ao longo da vida do contrato, tá? Eh, então sempre que rola um update ali, rola um update em person, tá? Então assim, basicamente só tem esses dois casos aí, tá? Aí tem outros dois casos de que salva dados, que é fund elegibility, tá? Salva uma cópia inteira de dados, só que a cópia que ele salva dos dados é do momento da assinatura do contrato, depois nunca mais é modificado, tá? Então não vale a pena a gente levar isso aí para para focar em person. Por quê? porque eles têm queries, né, dentro do próprio serviço extremamente otimizada para gerar arquivo kinaps, tá?  
   
 

### 00:13:56

   
**Aurelio Saraiva:** Então assim, não dá pra gente levar isso para lá, senão a gente vai receber 10.000 requisição eh requisição num segundo ali na hora de gerar o único arquivo, tá? E ele gera o arquivo o tempo todo, tá?  
**Pedro Correia:** Ah, mas desculpa, mas a gente consegue resolver isso.  
**Aurelio Saraiva:** O cara tem ques otimizada, a gente vai ter que reescrever o serviço deles inteiro, tá? O serviço deles inteiro, assim, eles, cara, é uma é um arquivo com 4.000 linhas, cada linha é uma parcela e cada parcela eu tenho eh dados Pia ali estruturado, sabe? O volume disso aí é é altíssimo, né? Então assim, isso não vale a pena esse tipo de de coisa levar para person para fazer chamar de requisição VIPi, sabe?  
**Pedro Correia:** Não dá para colocar numa réplica de direito.  
**Aurelio Saraiva:** Se Oi. Ah, a gente usa mongo, né?  
**Pedro Correia:** A só deixa mais replicada.  
**Aurelio Saraiva:** Mas a gente usa mongo, ele já vai direto na época.  
**Pedro Correia:** Hum. Tá.  
**Aurelio Saraiva:** Então não faz muita diferença. Eh, então, sim.  
**Eduardo Costa:** É, qualquer coisa só deixo anotado paraa gente revisitar posteriormente, mas talvez seja melhor focar nos outros casos mesmo que tem alteração, né?  
   
 

### 00:15:03

   
**Aurelio Saraiva:** Eh, e aí eh, o ponto, o ponto é o seguinte, tá? Eh, é muito, é assim, não faz sentido, tá? conversei com pais ali, eh, a gente começar a trabalhar em algumas coisas dentro de serviço, né, e começar a remover dados queis, como por exemplo, f elegib, sabe? Se eu for focar em fazer e resolver isso aí para person, cara, eu vou reescrever o serviço, não é contexto do user account, sabe? Eu vou fazer um grande refactor lá que eu vou causar provavelmente uma série de inconsistências até esse negócio tá certo. Eu vou ficar, posso ficar meses, tá, de serviço, porque a gente não tem contexto, tá? E assim a gente tem para vários outros serviços, como por exemplo, que salva dados CPF para fazer consulta de de pessoas e tudo mais, tá? Eh, então assim, o ideal aqui, pelo que eu que eu conversei, é nesses serviços todos que a gente tem aí, tá? A gente vai apenas mudar a a referência da versão para person, tá? eh em si e vai remover a utilização do do parâmetro Va, tá? Aquele parâmetro lá que eu que a gente especifica, ou seja, eles vão bater direto na versão B2, né, sem passar vest como parâmetro, ou seja, vão pegar direto da a última versão está.  
   
 

### 00:16:22

   
**Aurelio Saraiva:** E aí o nosso maior foco ele vai tá, por exemplo, em serviceing, tá? Que a gente vai ter que construir ali algum tipo de job para fazer a sincronização do dos dados de service, né? eh, com person, porque ali que tá os dados PII, né? Aí quando a gente terminar de migrar service para person inteira, né? Migrar todos os dados para lá, né? Aí eu pego todos esses perrs que eu tenho migrando aí assim e a gente vai fazendo merge dele, esses perrs, né? Eh, apontando para V2, tá? Todo no ecossistema de uma vez só, tá? A gente vai ter que coordenar isso aí, tá? Mas só explicando esse esse processo, porque senão a gente vai tentar reescrever muitos serviços aqui, tá? Outro ponto que o P levantou aqui é não vale a pena a gente colocar o toquit, tá? Eh, nos serviços de collection e de finox, tá? Tava com uma uma atividade nossa ali. Eu queria muito que a gente pudesse ter paralisado no toquit ali, mas ele comentou que eh eles já tentaram algumas vezes e tá gerando gera alguns conflitos com dependência eh intern do próprio serviço, tá?  
   
 

### 00:17:27

   
**Aurelio Saraiva:** Conflito de diversão, né? outras coisas assim que provavelmente a hora que a gente inserir o toquit a gente vai ter que resolver esses conflitos também. Então assim, cara, não faz sentido a gente resolver esses conflitos aí, resolver esses problemas porque eh, cara, a aplicação não é nossa, sabe? E na e aí assim, a gente vai manter ali e eles vão usar por fora doquete. Até aí tudo bem, a o contrato do contrato da da V1, da B2 é o mesmo, então vai seguir igual aí. O ponto é que eles vão ficar responsáveis em manter os esquema atualizado quando eu precisar. Só isso, né? Ah, olha perguntar aí. Muita coisa que fcerrei já.  
**Pedro Correia:** quer encerrar aí, Aurélia?  
**Aurelio Saraiva:** Eu vou só complementar agora em base nas perguntas pros dois collection e longs.  
**Pedro Correia:** Tá. É, tem a primeira dúvida é isso daí é só para collections ou é para Luan também? Tá legal. Eu queria explorar depois talvez uma essa parte de dados, de requests, tudo mais, porque eu acho que a gente vai viver isso em qualquer quando a gente for começar a trazer cada vez mais uso para person.  
   
 

### 00:18:40

   
**Pedro Correia:** Eh, tudo bem, eu entendi ali o caso de uso que você trouxe ali de um alidade de pico muito alto ali, mas eu acho que a gente deveria pensar em isso aí a longo prazo também. Porque querendo não, a gente vai ter esse problema ou agora ou a gente vai ter o problema futuro, tá?  
**Aurelio Saraiva:** Não, beleza.  
**Pedro Correia:** Quer falar sobre isso?  
**Aurelio Saraiva:** Eu eu concordo. Eu concordo, tá, ô Pedro? Eh, o ponto é que eh não cabe a gente reescrever o serviço, sabe? E aí acontece, a R não tá conseguindo fazer a galera priorizar lá.  
**Pedro Correia:** Uhum.  
**Aurelio Saraiva:** Então não vou conseguir fazer com que eles vão reescrever o serviço de fund eligibility inteiro porque tá assim, eu já mexi nele lá algumas vezes lá em benefício, cara. Ele tem dado pi pelo código dele inteiro, sabe?  
**Pedro Correia:** M. Tak.  
**Aurelio Saraiva:** Eu tenho queries, né? Eu tenho SQL customizados, né? Dentro do código pro próprio próprio banco de dato, né? Quando ai para fazer otimizações, mapeamento de coluna, tudo correto ali, né? Se eu inverter a ordem da coluna da do select, ele já quebra o kiná para ter uma ideia.  
   
 

### 00:19:43

   
**Aurelio Saraiva:** Então, eh, é um serviço bem complexo pra gente mexer se não for resolver. Então, uma vez que eles forem fazer essa migração lá, se eles for fazer, aí eles vão consumir a request de pers aqui, né? E aí pers vai ter que dar conta, beleza? Aí a gente foca aqui em pers para fazer com que o serviço dê conta de de dessa leitura toda aí, tá?  
**Pedro Correia:** Legal. Daí é até complementando essa essa dúvida aí, então perdão, antes de de passar pra próxima, eu acho que assim, a gente tem que ter um uma iniciativa ali para pra gente fazer um teste de carga, alguma coisa assim,  
**Aurelio Saraiva:** M.  
**Pedro Correia:** até pra gente conseguir validar se a gente consegue aguentar o overload de request que a gente vai ter futuramente, quanto que a gente vai ter, tudo mais. Não precisa ser agora. Acho que a gente pode pensar isso mais futuro. Eh, como que a gente vai lidar com a consistência de dados ali em collections? Que ali a gente tá falando, a gente vai manter uma uma um réplica, não é uma réplica, na verdade, a gente vai manter um uma foto do dado do cliente, só que quer não, a gente vai atualizar esse  
**Aurelio Saraiva:** Oh. tá falando, tá falando lá em service, tá falando em service,  
   
 

### 00:20:52

   
**Pedro Correia:** dentro de person. Como que a gente não tem isso? Ah, é, perdão.  
**Aurelio Saraiva:** a gente vai descontinuar essa essas tabelas aí lá dentro do serv em service não tá em service não precisa, tá?  
**Pedro Correia:** Mas nessa parte de gerarnab a gente não precisa ter dados mais consistentes.  
**Aurelio Saraiva:** É só lá mesmo no outro serviço mesmo, tá? Porque lá é feita uma cópia dos dados no momento que eu faço o onboard do contrato, uma única vez no momento da assinatura. Depois esses dados nunca mais é mexido, tá? Então desde c a gente vai ter vai mexer, tá?  
**Pedro Correia:** Mhm. Tá? E daí a última perto, não é?  
**Aurelio Saraiva:** Não pode, pode seguir.  
**Pedro Correia:** E a última dúvida ainda com relação você falou que a gente não vai ter mais version, né? Eh, nesse caso, ainda falando sobre consistência de dado, que que garante a gente que a gente pode alterar um dado e ainda vai ter refletido lá no em lá em collections ou que seja.  
**Aurelio Saraiva:** M. M.  
**Pedro Correia:** Eu penso assim, a gente vai emitir um contrato, emitimos os dados que tavam tavam atuais naquele momento. Eh, fomos ali e atualizamos esse dado, alguma coisa assim.  
   
 

### 00:22:06

   
**Pedro Correia:** Eh, quando collections ou qualquer um desses serviços, desculpa, eu não sei quais tem esses serviços lá, tá?  
**Aurelio Saraiva:** Угуm.  
**Pedro Correia:** Mas ele se for coletar o dado novamente, ele vai coletar um dado mais atual. Então, digamos que o Aurélio quando ele fez o contrato, ele tava com Aurélio Saraiva e depois virou com o nome com outro nome ali. Eh, que garante da gente ter essa consistência de dados ali? Eu tenho um pouco de receio, dado que version ali a gente consegue manter essa consistência e sem version a gente perde essa consistência.  
**Aurelio Saraiva:** É assim, eu tenho version, tá? Eu tenho version eh paraa assinatura do contrato. Olha quais, qual que é a foto do contrato no momento da assinatura do contrato, tá? Agora, se eu vou iniciar uma nova operação de crédito com aquele cliente, né, um novo contrato, né, eu vou partir da da última versão, não vou partir da versão do contrato anterior. Por quê? Porque pode ter passado dois anos já e esses dados foram atualizados ao longo do caminho, né? Então eu parto sempre da da última versão eh dentro de colé de de de fins, né? a gente não vai ter dados pia saldos, tá?  
   
 

### 00:23:12

   
**Aurelio Saraiva:** Eh, a gente tem dados PA saldos ali em Servicing, que é o único local que é utilizado ainda para alguns pontos. Ali sim, a gente vai descontinuar, tá? Agora, o restante dos serviços que tem lá eh dentro o serviço satélite de do ecossistema, tá? Eles não salvam dados eh dado dados da pessoa, tá? Ele até salvo o CPF como referência para buscar uma pessoa, mas não eh não é um dado imutável, tá? Então para mim tranquilo, tá ali por enquanto ainda, tá? Então não vai afetar que tênic os mais atuais, né?  
**Pedro Correia:** Tá, mas daí legal, mas daí no caso que a gente quer fazer um aditivo no contrato por algum motivo, ah, a gente vai utilizar os dados mais atuais ou os dados que o que o cliente foi fez ou o contrato dele no momento do onboard?  
**Aurelio Saraiva:** deveria ser os mais atuais, não o contrato de dois anos atrás com endereço que ele nem mora mais às vezes.  
**Pedro Correia:** Tá bom.  
**Aurelio Saraiva:** É assim, eu entendo assim, a gente pode dar uma validade, mas assim eh de qualquer forma tem uma versão lá, se precisar criar, dependendo do fluxo, dá para criar, tem a versão para criar, tá?  
   
 

### 00:24:18

   
**Aurelio Saraiva:** E aí, só um outro ponto aí, ô rapidinho, eu tinha conversado com o Rodolfo assim, a gente tem vários serviços aí que estão salvando, por exemplo, CPFs, tá? Dentro do serviço. O que que a gente vai fazer? Eu acho que o ideal é a gente abrir um card para cada um dessir como débito técnico para esses serviços pra gente mapear depois como uma iniciativa do programa. Olha só, esses são os débitos técnico relacionado à person, né, que os times precisam resolver, não a gente, tá? Então, eh, por exemplo, a Fundí, p\*\*\*, salva um monte de dados lá, cara, abre um débito técnico para esse serviço que é de responsabilidade fund que a gente vai mapear, por exemplo, eh, algum tipo de controle para gente só precisam remover esses dados aqui, refatorar o serviço de vocês, tá? O ponto é que eh tava preocupado antes, é que da forma como a gente tava estruturando, né, eh, a gente ia refatorar muito o serviço do do de coleta e final. chegar num ponto que assim a gente não ia conseguir nem ter segurança para fazer um deploy.  
**Pedro Correia:** Uhum. Mas aí nesse caso do CPF, desculpa pessoal, mas nesse caso do CPF, a gente alterar, eu acho que se a gente abrir um débito técnico nunca vai acontecer assim, é muito raro da do time em migrar, vai ser muito difícil, a menos que a gente tenha um guia muito rápido assim, sabe?  
   
 

### 00:25:34

   
**Pedro Correia:** A gente podia ter até um putz, como como se adaptar alguma coisa assim, porque senão se a gente precisar prisar por débit técnico não vai rolar.  
**Aurelio Saraiva:** É o ponto que também não faz isso pra gente. né? Porque assim, não é uma mudança tão simples, né? Às vezes, dependendo de como a aplicação tá escrita, tá tão amarrada aquele CPF, eu vou ter que mexer na na aplicação inteira para poder modificar a estrutura, sabe? Então, eh eh não faz sentido a gente sair fazendo refos, né? Eh, para suportar eh nenhum dado PI. Agora, o que eu acho é se a aplicação tivesse salvando nome da pessoa, endereço de forma eh eh eh ali, sabe, dentro da dos bancados, aí sim a gente mexe. Por quê? Porque se ele persiste o nome diferente ali, vai ele vai ficar diferente de perse. Agora, se ele persiste o CPF como referência, cara, não importa, daqui a 5 anos vai ser o mesmo dado depois, né? Ainda que seja V lá.  
**Eduardo Costa:** A gente que vai fazer as alterações em service.  
**Aurelio Saraiva:** Ah, sim. Ninguém priorizou nada lá.  
   
 

### 00:26:43

   
**Eduardo Costa:** É, acho que vai ser a mais difícil, né? Pela característica do do sistema.  
**Aurelio Saraiva:** Sentar em roube com side kick.  
**Eduardo Costa:** É, acho que o problema é nem a tecnologia, mas é que é um sistema muito grande, talvez às vezes fazer os testes vão ser ruins, mas eh pelo menos ajuda, acho que eles conseguem dar na validação.  
**Aurelio Saraiva:** É, eu também mexi bastante com o Ruben, né?  
**Eduardo Costa:** Eh, aham.  
**Aurelio Saraiva:** Então eu consigo ajudar aí o Rolf também mexi bastante nessa aplicação.  
**Rudolfo Borges Oliveira:** Eu m um pouquinho também. Dá para tocar assim.  
**Eduardo Costa:** É, e acho que ela tá em rails, então não tem nenhuma bizarrice assim, nada muito estranho. O ponto que o Pedro trouxe sobre o teste de stress, acho que é legal, né? Porque é uma aplicação bem crítica perso a gente já ter feito, mas ao mesmo tempo eu não acho que a gente tende a não ter problemas porque o volume de originação ele tende a ser muito maior assim do que portfólio em termos de integração e requisição, mas é bom sim a gente ter isso até para ver se tem alguma melhoria. E só comentando rapidinho, o ponto lá da Líbia, eu achei bemo dessas desses conflitos, porque dos sistemas que fazem uso, não lembro de ter esses problemas.  
   
 

### 00:27:58

   
**Eduardo Costa:** E eu fico até preocupado, né, porque se é algo que a gente quer incentivar maior o uso, né, esses problemas podem ser um imbecího, né? E o ruim que a gente nem tem a visibilidade, né?  
**Aurelio Saraiva:** Eh É sim, cara.  
**Eduardo Costa:** Eles falaram que tem problema, mas a gente nem sabe o que exatamente.  
**Aurelio Saraiva:** É, eu eu concordo com você, cara. Eu assim, ponto que eu não consigo nem argumentar porque eu não conheço as aplicações a fundo para dizer os problemas, sabe? E as aplicações não são nossas.  
**Daniely Luz Santos:** Eu  
**Aurelio Saraiva:** Aí eu falo, não, vamos migrar para botar o kit e a gente ficar ali empacado por causa que o negócio não funciona mesmo, tá? Eh, que o ponto é é eh tirar esse viés porque da gente tentar fazer reflex nas aplicações, sabe? Acho que o foco é tentar fazer o os avedores, né? Eh, e evitar o reflex, né?  
**Rudolfo Borges Oliveira:** Eu acho até só só ó, só só para não perder esse gancho rapidão, desculpa.  
**Daniely Luz Santos:** fiquei com Pode, po, Rodolfo. Não, vai lá.  
**Rudolfo Borges Oliveira:** Eh, eu acho até estranho porque algumas aplicações já estão até integradas com o tokit, não estão usando ali no fluxo de person, mas tem um toit já alib já no projeto, mas eh enfim, dá pra gente depois entender  
   
 

### 00:29:08

   
**Rudolfo Borges Oliveira:** ali o o problema. Acho que minha preocupação era só o biling que tá no spring dois, né? né? Talvez tivesse um sei lá, talvez de a pegar uma versão antiga do Tokit. Não lembro se ela já tá com com to kit lá dentro do das dependências, mas não parecia ser um problema, realmente.  
**Aurelio Saraiva:** É, se tiver lá instalado, a gente é beleza, a gente coloca ali assim, mas eu não colocaria o tokit por conta própria, não, cara.  
**Rudolfo Borges Oliveira:** Argumenta, né? Tá beleza.  
**Aurelio Saraiva:** A aplicação não é nossa. Eu, cara, de verdade, eu não quero comprar briga e ficar fazendo refactor para defender utilização, sabe? Não é não é do meu contexto quando eh começar a cobrar muita coisa.  
**Rudolfo Borges Oliveira:** Tá beleza. Fechado.  
**Daniely Luz Santos:** Acho que uma dúvida e aí eu não sei se eu não entendi todo o contexto, que é sobre a questão de serve sim só consumir a versão do contrato. Eh, porque eu lembro que tem um um dos fluxos lá que o Paz apresentou pra gente lá no início, que é o pessoal consome dados de servicing para cobrança. Acho que collections tem uma uma etapa que consome dados de servicing.  
   
 

### 00:30:14

   
**Daniely Luz Santos:** A minha dúvida é se a gente não deveria, tipo, se service não deveria escutar as atualizações. Não sei se você não entende direito, mas na minha visão acho que service deveria minimamente escutar todas as atualizações de dados que a gente tiver dos contratos.  
**Aurelio Saraiva:** Eh, as informações são propagadas, né, com, por exemplo, as os as aplicações em si, elas têm a versão, tá? Eh, billing, eh, invoice, plotf collection, tá dizendo, elas têm a versão do momento do onboard e fica lá eternamente. Quando que eles mudam isso aí? Eles mudam, por exemplo, quando eles têm que fazer uma muda, uma arretada no banco de dados, eu vou lá e mudo para V5 porque atualizaram algum dado, tá? Eh, no caso de servicing, a versão é atualizada sempre que eles mutam o dado do car, tá? Então, quando eles dão mut, né? Então ele salva os dados em serving, né? E depois é persistido também em person, tá? E aí é atualizada a versão. Ou seja, person service tem eh, se eu não me engano tem duas versão, a versão do contrato, tá?  
   
 

### 00:31:22

   
**Aurelio Saraiva:** Ou se não sei se é longo, a versão do contrato e a versão auto alto, tá? Então a gente sempre tem duas. A versão contrato é é usado somente no processo de onboard. Aí todo o restante sempre usa a versão que eles têm como referência de de atual ali, né? Aí que aí poderia ser a última versão de V2, né? Em outras casas, né?  
**Daniely Luz Santos:** É, eu acho que só pra gente garantir que a gente tá beleza, não vai matar a as bases de pessoas lá dentro, né? Eles continuam tendo réplicas de pessoas nesse primeiro momento, mas minimamente a gente tá comunicando todo mundo com a mesma versão da pessoa, né? Acho que isso já é um grande passo pra gente quando olha paraa pós-origenação.  
**Aurelio Saraiva:** É isso. Mas eh no caso de service, tá? Eu não tava nem considerando em fazer réplica de eh sincronização, tá? Eu tava pensando já descontinuar esses dados da em service mesmo, né?  
**Daniely Luz Santos:** Ah, tá, tá.  
**Aurelio Saraiva:** Eh, justamente para não para não ter o problema ali dentro de service, tá, de outro desenvolvedor entrar, né, e começar a salvar esses dados, começar a manipular esses dados ali, né, e esquecer que eles são apenas uma home, né?  
   
 

### 00:32:32

   
**Aurelio Saraiva:** Se eu deixar ali, ele vai ser uma coisa é um outro serviço que tem salp que não muda, né? Outra coisa eu ter nome, e-mail, endereço, né? Todos os dados ali, né? Que pode ser mudado tranquilamente. Então ali em service a gente deve tirar, tá? a gente vai matar mesmo, tá? Porque ali ele replica para tudo, tá?  
**Daniely Luz Santos:** Perfit.  
**Aurelio Saraiva:** Aí a gente vai ter que resolver o problema dos dados ali, tá? Em de dados.  
**Rudolfo Borges Oliveira:** Aí só ficaria então eh fund e invoice com dados ali que é endereço, nome, mas é por conta da característica ali de rotinas de de background, né, que poderia acabar impactando perfeito.  
**Aurelio Saraiva:** Isso. Envoice, Enice tem outro problema também.  
**Rudolfo Borges Oliveira:** Oh.  
**Aurelio Saraiva:** poderia ser resolvido também, tá? Eh, daria para resolver com dano para person, tá? Que é eh ele salva uma cópia dos dados de Perso para cada boleta. Então, assim, para cada boleta ele salva nome, endereço e dados pessoais da pessoa.  
   
 

### 00:33:33

   
**Aurelio Saraiva:** Para cada boleta ele gera, sabe? Fica com o histórico. Eles poderiam salvar o o a versão de person ali, sabe? Em vez de salvar esses dados aí, né? Mas aí entra no mesmo cenário, tá? A gente vai entrar num ponto que vai refaturar a aplicação demais, tá? E aí a gente vai ter que abrir e registrar como débito técnico esses pontos aí, tá? E aí, ô Pedro, eu assim, se eu concordo com esse ponto, tá? Preocupação do débito técnico, tá? Aí eu acho que a gente tem que se eh se apoiar muito, cara, eh, na área de auditoria, de compliance, de acreditas, eh, sabe? e área de risco para gente, olha só, a gente tem todo um processo agora de centralização de para descentralizar eh para centralizar isso e tirar isso das aplicações, né, e levar esse débito técnico paraa área de risco, sabe? Apoiar ali pra gente começar a mapear isso aí.  
**Pedro Correia:** Não concordo.  
**Aurelio Saraiva:** É, tá a falo também.  
**Pedro Correia:** Concordo.  
   
 

### 00:34:38

   
**Pedro Correia:** Mas eu acho que não. Mesmo assim vai ser difícil de priorizar.  
**Aurelio Saraiva:** Mas eu acho que é isso. Eu alinho com o Rodolfo de manhã aí para trol ver a ideia dele aí, o que ele achava aí e eu acho que vai simplificar drasticamente aí a nossa migração, tá? Então, eh, é muito mais rápido a gente migrar nesse cenário do que sair refaturando todas as aplicações, né?  
**Pedro Correia:** Sem dúvia.  
**Rudolfo Borges Oliveira:** Até até do do perd, perdo F. Você  
**Henrique Luiz Sousa:** Eh, a gente tava, é, não, é só um comentário, a gente tava fazendo, desenhando ali um roadmap dessa migração e pensando ali em uma numas estimativas bem alto nível que o Rodolfo trouxe. A gente tava com a sensação que não conseguiria terminar nesse ano ainda com a abordagem que a gente tava antes. Então, acho que essa proposta de simplificar vai até contribuir pra gente conseguir fechar isso nesse ano aí.  
**Aurelio Saraiva:** Não, gente, vamos ser mais agressivo. Vamos agora. Agora cortamos os escopos aí. Vamos migrar isso até o final do ano, ó.  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** quer comentar?  
**Aurelio Saraiva:** Até até até dia 10 até até dia 10 de dezembro, tá?  
   
 

### 00:35:43

   
**Henrique Luiz Sousa:** Agora dá aí sim.  
**Aurelio Saraiva:** Dia 10 de dezembro eu saí de eu saio de de férias até 10. Aí a gente migra ali.  
**Henrique Luiz Sousa:** Yeah.  
**Aurelio Saraiva:** M.  
**Rudolfo Borges Oliveira:** Isso que comentar dá pra gente revisitar ali porque simplificou muito. Inclusive a primeira ali que é a collection platform a ideia é jogar na V2, deixar o PR pronto, já tá no V2, né? Que ele usa o teu kit.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Então é basicamente entender ali em que ponto usa o CPF, se a gente vai abordar agora ou não, se vai deixar como débito técnico, que ele ele grava o CPF.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Mas acho que é praticamente isso, cara. até simplificar o refinamento de amanhã.  
**Henrique Luiz Sousa:** Boa.  
**Pedro Correia:** Eita\!  
**Henrique Luiz Sousa:** Boa. Ah, é isso que eu ia perguntar. Então a gente, você quer dar uma repassada hoje em algum nos pontos e faz sentido ainda manter o refinamento, sim, né?  
**Rudolfo Borges Oliveira:** Isso faz eu dou uma repassada rápida aqui, a gente mantém para amanhã.  
**Henrique Luiz Sousa:** Ah, então beleza. Maravilha.  
   
 

### A transcrição foi encerrada após 00:37:04

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr