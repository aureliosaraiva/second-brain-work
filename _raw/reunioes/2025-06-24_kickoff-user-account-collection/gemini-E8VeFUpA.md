# ð Anotações  

 24 de jun. de 2025

## Kickoff :: User Account \<\> Collection

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Cezar Gabriel Heinen Zaleski](mailto:cezar.zaleski@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com)

Anexos [Kickoff :: User Account \<\> Collection](https://www.google.com/calendar/event?eid=NmFmOGw4OWJlczBjYnFxaW9nMDFkdmI3M24gcGVkcm8uY29ycmVpYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.mvpj5yfnhklh) 

  

### Resumo

Pedro Correia iniciou a discussão sobre a unificação de contas de usuário e a integração com Collection para consolidar dados PII da Creditas desde a originação até a cobrança, utilizando o Person V2 desenvolvido por Aurelio Saraiva. Aurelio Saraiva explicou que o Person V2 não terá marcação inicial de dados validados, mas permitirá a edição com registro de alterações e validação via OTP para e-mail e telefone. A conversa abordou os desafios na cobrança relacionados à validação e atualização de dados, o impacto do novo fluxo no tempo de atendimento e a necessidade de governança centralizada de dados PII, conforme levantado por Pedro Correia e concordado por Aurelio Saraiva.

### Detalhes

  - **Objetivo da Conversa** Pedro Correia iniciou a discussão sobre a necessidade de unificação de contas de usuário (user account) e sua integração com a área de Collection ([00:01:00](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.xgb55tru5a5)). O objetivo principal é consolidar os dados PII da Creditas desde a originação até a cobrança, para que possam ser reutilizados de forma confiável. Atualmente, existem múltiplas estruturas com diferentes formatos de dados PII e validações ([00:02:20](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.l66m7z3ljl4k)).
  - **Person V2 e Collection** Pedro Correia explicou que o objetivo é utilizar o Person V2, uma versão em desenvolvimento por Aurelio Saraiva, para consolidar esses dados. Collection foi escolhida como foco inicial por consumir dados de Person, mas não os reutilizar, além de utilizar dados de birôs externos sem reenviá-los para Person. A ideia é começar a implementar isso no terceiro trimestre e atuar no quarto trimestre ([00:03:39](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.mrb52n6rbhm2)).
  - **Dados Validados** Aurelio Saraiva explicou que na primeira fase do Person V2, não haverá necessariamente marcações de dados validados. Considera-se um dado validado aquele que passou pela esteira de contratação e foi aprovado pelas áreas de crédito e fraude ([00:10:02](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.io2kyn5j8idp)). O Person V2 terá atores específicos para edição de dados, registrando quem fez a alteração, aumentando a confiabilidade ([00:11:05](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.67bxtnj3576)). Para e-mail e telefone, haverá validação adicional via OTP ([00:12:13](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.8706x7dbaawo)).
  - **Desafios na Cobrança** Pedro Correia mencionou que a validação de dados se torna mais difícil à medida que aumenta o tempo de atraso, pois o contato com o cliente diminui ([00:13:16](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.1uza5epqmv09)). Ele questionou se os dados de cobrança enriquecidos não deveriam ser tratados separadamente dos dados verificados ([00:14:39](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.oku6jlu0s73q)). Há um problema quando o contato com o cliente resulta em dados atualizados que não são refletidos na base oficial do Person, impactando processos como o envio de boletos ([00:18:07](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.6ph6xeck2x2j)).
  - **Atualização de Dados no Person V2** Aurelio Saraiva esclareceu que, a partir do momento que um cliente fornece um novo contato, essa informação deve ser atualizada no Person. Consultores terão acesso a uma plataforma para editar esses dados, que devem reverberar nos sistemas que consomem a base oficial ([00:19:16](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.r4f9u5p6mivq)). Telas de edição de dados em sistemas como o Green Care provavelmente serão descontinuadas em favor de uma plataforma única no Person V2 ([00:21:25](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.ts1n5y5tycsc)).
  - **Fluxo de Trabalho na Cobrança** Pedro Correia levantou a preocupação de como o novo fluxo de edição de dados no Person V2 impactará o tempo de atendimento na cobrança, que é uma métrica importante ([00:21:25](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.ts1n5y5tycsc)). Aurelio Saraiva afirmou que o objetivo é ter uma plataforma unificada para edição de dados em várias áreas da Creditas, o que, a longo prazo, otimizará o processo. Ficou acordado que a equipe de Collection apresentará o fluxo de trabalho atual na próxima semana ([00:22:33](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.nbqamxkdvesh)).
  - **Governança de Dados** Pedro Correia destacou que atualmente as decisões sobre dados na operação são descentralizadas, o que causa problemas de alinhamento ([00:23:37](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.sqsnnh9eodws)). Aurelio Saraiva concordou com a necessidade de um mapeamento detalhado das aplicações que utilizam dados PII, suas fontes e processos de atualização, sugerindo a criação de um documento no Confluence para isso ([00:25:42](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?ouid=108913238464406425154#heading=h.kdunfywaraww)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=jrc6rOedijypzy8uX6MMDxIWOAIIigIgABgDCA)

# ð Transcrição  

 24 de jun. de 2025

## Kickoff :: User Account \<\> Collection - Transcrição

### 00:00:00

   
**Pedro Correia:** Boa. Tá ouvindo agora, Aurélio? Acho que tá aí, né?  
**Aurelio Saraiva:** Não. Não, eu ouço você, tá? Eu ouço você, a Dani aí, mas o pessoal que tá atrás eu não escuto, tá?  
**Pedro Correia:** Ah,  
**Aurelio Saraiva:** É  
**Pedro Correia:** tá.  
**Aurelio Saraiva:** isso aí.  
**Pedro Correia:** Nossa, que tá baixo, né? Fecha aumenta o seu tá no máximo.  
**Aurelio Saraiva:** É, eu escuto, mas é ruim, sabe? Então eu não eu não entendo muito bem o que tá falando. Eu espero que o Gemini aqui consiga depois capturar e escrever.  
**Pedro Correia:** Coloca no no nesse coiso de captura aqui de legenda, né? É, nas legendas aí para ver se você consegue ouvir filme legendado. Sacanagem. Boa, boa,  
**Aurelio Saraiva:** É  
**Pedro Correia:** pessoal.  
**Aurelio Saraiva:** que ele tá ele tá fazendo tradução real time para para inglês. Fantástico, né?  
**Pedro Correia:** É só mudar de também, né? Mas boa, vamos lá, dado que a gente não tem tanto tempo aqui, eh, qual que é o objetivo da gente começar com esse tema? Eu acho que não preparei nenhuma pauta, não preparei nada.  
   
 

### 00:01:00

   
**Pedro Correia:** Eh, mas eh a ideia aqui é a gente bater um papo sobre a nossa necessidade de user account ali, eh, e como isso vai se conectar com o com collection principalmente. Eh, eu te chamei aqui, por mais que você seja de fins, né, também é importante você ter esse contexto porque eu não sei como, mas isso daqui pode ser que tenha um impacto ali também. É, tem interação de cobrança cobrança que é volante. Perfeito. Então, a ideia é a gente começar com conversas, eu acho que semanais. O assunto é muito denso, é um time que tá realmente nascendo. Então, a gente tem até o Rodolfo, que eu acabei não colocando ele aqui na na você chama ele ali, por favor. Eh, então assim, o time tá realmente muito novo, tem pouquíssimas pessoas, tem um especialista, o Aurélio tá bem próximo do time, eh, o Henrique aqui tá como do time, tem eu e a Dani, uma parte um pouco mais de de tentar traduzir algumas necessidades das outras áreas para dentro do time. Edu também apoio nisso. Então, um time muito recente. Então, assim, a gente vai precisar sair do zero para começar alguma coisa. E é sempre essa saída do zero para começar alguma coisa é uma saída muito eh complicada desde no início.  
   
 

### 00:02:20

   
**Pedro Correia:** Então a gente precisa entender realmente quais são as necessidades, precisa colocar as nossas o que que a gente tá promovendo, como a gente vai conseguir aliar as nossas propostas com a necessidade de vocês. Eh, resumo do resumo, eh, o que que é user account? Nós temos eh esse tem que ser um riso muito grande, porque acho que a gente já falou umas 400 vezes sobre esse tema. Eh, quase ninguém sabe sobre, quer dizer, todo mundo sabe e tem uma opinião diferente sobre esse tema, então vou dar um resumo. Eh, mas pode ser que vocês ouçam de outras pessoas algumas outras coisas, tá bom? Eh, o nosso objetivo é que a gente consolide os dados, eh, PII dentro da da Creditas, tá? Então, desde a sua originação até a parte de cobrança e depois consequentemente ele é um ele tem que ser um returning, ele tem que ser um, a gente tem que utilizar esses dados para eh popular a originação novamente. Tá bom? Esse é um um resumo muito claro. O que que a gente possui hoje na Creditas? Nós possuímos n estruturas, cada uma delas com eh formatos distintos de dados PII, validações distintas, dados que não são validados. Então, eh, temos diversas maneiras, diversas formas de validar usuários, eh, em como auto, home e assim por diante.  
   
 

### 00:03:39

   
**Pedro Correia:** E quer ou não, no final do dia isso cai lá na parte de cobrança, junto mesmo, bal, né? Exato. Eh, por mais que a gente tenha algumas validações no meio, são validações muito específicas. Então, como eu comentei, a validação de home é diferente e assim por diante. Então, nós não temos dados confiáveis. Eh, temos algumas políticas, sim, que tendem a diminuir essa esse problema, mas a gente quer realmente melhorar esse trabalho, ou seja, eh, olhar de como a gente pode eh ter confianças nos nossos dados. Isso para acredito. Então vocês conhecem a person, o objetivo é utilizar, não essa versão, é uma versão que a gente que o Aurélio vem construindo, que é a versão dois, que é pra gente consolidar esses dados dentro do da Creditas, tá? E por que Collection? Porque Collection tem a característica de os dados eles ali não são, vocês recebem os dados de person, mas vocês não reutilizam esses dados. vocês não, eu gost consomem muitos dados de birô externos, contato com cliente e assim por diante, vocês não reenviam para para estrutura de person, tá? Então esse é o nosso objetivo aqui para colocar Q3 e começar a atuar nisso em Q4, beleza?  
   
 

### 00:04:55

   
**Pedro Correia:** Por isso que é assim, é um tema muito denso. Eu acho que vale a pena a gente falar semanalmente ou a cada duas semanas sobre esse tema, ele fazendo alguns discovers vai precisar muito da ajuda de vocês. Eh, com relação e a ideia de focar em portfólio também a gente entende que é um texto de dados validados e corretos. eh a verdade maior, né? O contexto de originação, que quando começa os dados não são validados, eles vão sendo eh das teriras passando por alguns processos mais. Então, quando chega nessa estrutura de portfólio, ele já foi validado, né? Uma vez que já passou pro contrato, pagamento, etc. E vocês precisam manter isso atualizado, possuir outras contas e tudo mais. Então, eh, a gente entende que tende a ser mais fácil lidar com esse contexto, porque já é uma verdade a gente ter dados confiáveis. O pers V2 ele tem um pouco dessa premissa de  
**Aurelio Saraiva:** О.  
**Pedro Correia:** uma vez que eu tenho um dado ali, a gente tem uma confiança que é um dado correto assim. E até o um ponto que a gente tava falando ontem e o Sérgio, eu acho que foi o Sérgio que acabou batendo muito na técla foi que será que a gente vai reaproveitar todos os dados que estão em Person V1 para Person V2 em parte sim, que são os dados que tão validados, que não é a fonte ali de collection.  
   
 

### 00:06:16

   
**Pedro Correia:** São os dados que estão mais validados dentro da Creditas.  
**Aurelio Saraiva:** Eh Esse aí é dá para dá para resumir que é assim é a foto do contrato, né? Então assim, quando a gente tem a versão da Personal V1 com a foto do contrato, né? São dados que teoricamente a gente pode confiar, sabe? Que eles foram utilizados na assinatura, no processo de ali, né? Claro, tem outros dados que a gente vai coletando ao longo de collection também, né? Mas um ponto de partida aí é é os dados da foto do contrato.  
**Pedro Correia:** Exato. Só desculpa, só complementar. A, a gente tá olhando muito aqui paraa cobrança, mas tem também a squad de gestão de garantias e retomada que também entra em contato com o cliente para fazer de repente uma entrega amigável, tá lá com o juiz e essas informações também não vão para person, são informações quentes que ficam lá em colateral. Vai fazer parte agora da tribo, né? Cobrança também ainda. É, é, mas é diferente da onde você guarda, né? Isso é que esteja em FOPS é o time de cobrança que faz isso, mas é outro lugar ainda. Seria até legal.  
   
 

### 00:07:22

   
**Pedro Correia:** Acho que tem um review se vocês pudessem compartilhar eh dados de pessoa, como esse caso que você comentou que estão fora de perso, né? Então, o que está inérs o que não está inér. É, é, eu acho que seria muito legal a gente poder falar que na próxima conversa vocês e é até um pedido eh para vocês trazerem isso daí pra gente, porque assim, a gente não conhece muito bem, talvez o el conhece um pouco mais, mas pra gente conseguir dimensionar o impacto desses dados dentro de cobrança ou como que funciona e tudo mais. E só um adend que eu acho que vale muito a pena a gente falar assim, a gente tá olhando muito aqui para Perso, mas a gente ainda tem duas outras frentes que inevitavelmente a gente vai falar com vocês nesse outro tema, não provavelmente nesse mesmo grupo, mas muito provavelmente eu, a Dani ou eu Miriam, que são reaproveitamento de dados de birô,  
**Aurelio Saraiva:** Ah.  
**Pedro Correia:** eh, que ali é ou MDM ou até financial risk. Então são duas, mas as duas eu consolidei na mesma, tá? Então ali é muito mais birôs, tá? Não são dados relacionais ou eh relacionais, ou seja, que o cliente envia pra gente e a gente pode ter uma relação de comunicação com o cliente ou ele pode observar esse dado, tá?  
   
 

### 00:08:37

   
**Pedro Correia:** Eu acho que vale a pena a gente separar ess nesse daqui. Dados de birô que são para cobrança, eh, sei lá, vocês compram uma base de cobrança, vocês recebem e-mails, telefones, eh, endereços, isso daí tem que ficar no MDM, é outra coisa, tá bom? Eh, dados onde assim, putz, o cliente proativamente, que foi o do ajuizamento ou de entrega amigável, eh, olha, eu tenho esse endereço, putz, então esse endereço tem que ir para pers. Esse é meu número atualizado, então esse número tem que ir para Pers, tá? Então são coisas distintas que a gente inevitavelmente vai atuar, só que a gente precisa colocar focos diferentes, tá? Para que a gente não precise achar que a gente vai resolver da mesma maneira os dois problemas, tá bom? E a base utilizada do Hermes, do customer IO, não é de person, é de person uma dúvida, Pedro, querendo entender um pouco mais esse conceito de eh dado validado, né? Porque eu imagino que esse conceito de dado validado, eu tô pegando aqui o exemplo, é consignado, né? passo numa esteira, faço um dado de biometria ali, pô, é um dado que eh foi validado todo mundo. Aí entrando, por exemplo, num eh num outro contexto de cobrança, o barulista lá de cobrança ligou pro cara, conversou com ele, ah, tem que atualizar meu telefone.  
   
 

### 00:10:02

   
**Pedro Correia:** Significa que isso é um dado validado porque eu consegui falar com a pessoa ou consegui um e-mail, alguma coisa que eu atualizei, porque eu acho que é um pouco diferente, né? Uma coisa é um eu validar uma biometria, outra coisa é um atendente ir lá e dar update num dado teoricamente validado, né? entender um pouco mais esse contexto do que que é um dado validado para eu vou responder, mas eu acho que o Aurélio tem mais pubriedade  
**Aurelio Saraiva:** Tá? Eh, eu acho que vale vale mencionar, tá gente, que assim, na primeira fase de implantação de person, tá? Eh, não necessariamente a gente vai ter marcações dentro de que um dado é validado, porque a gente não vaiar políticas, né, de validação, tá? Eh, dentro de B, tá? Eh, a gente tá considerando que é um dado validado porque ele ele passou de certa forma pela esteira, tá? eh, pela exteri contratação, originou uma um contrato, tá?  
**Pedro Correia:** Угуm.  
**Aurelio Saraiva:** Ou seja, teoricamente aqueles dados que eu tenho naquele momento ali, eh, eles foram aprovados pelo time de crédito de de fraude, né, porque passou, tá?  
   
 

### 00:11:05

   
**Aurelio Saraiva:** Só que aí, tá, eh, personal, tá, tem existe dois grandes atores ali exclusivos para edição de dados, tá? Diferente da persa V1,  
**Pedro Correia:** Угуm.  
**Aurelio Saraiva:** tá? Aso V1 eh, permitia com que eu tivesse processo de background, de enriquecimento, atualizações em script em massa, né, de atualização. E eu não tinha rastreabilidade de quem que editou aquela informação, né, se foi o cliente que forneceu ou se foi o consultor que forneceu, tá? A P V2 existe uma restrição ali, né? Ou seja, eh quando o usuário logado, seja na experiência ou seja no aplicativo, tá? Ele edita seus próprios dados person, olha, aquele telefone ali dentro, tá, foi imputado pelo Z, tá? Eh, a mesma coisa e se o consultor interno acredita, ele precisa fazer uma edição de dado do cliente, ele pode fazer com as permissões adequadas, tá? E a gente vai, beleza, eh permitir com que aquele consultor tenha aquela informação, ou seja, a gente tem a rastreabilidade dentro de, né? Quem que editou o dado, né? Qual que é a pessoa humana, né?  
   
 

### 00:12:13

   
**Aurelio Saraiva:** e que a edição ela foi feita de forma intencional e não em processo em em background, tá? Então existe algumas coisas assim que aumenta o nível de confiança na informação, né? Porque a gente sabe que não passou pro eh por um processo de enriquecimento de dados, né, em background que rola o tempo todo, tá? E e aí tem esse esses pontos aí de validação, tá? No caso de e-mail e telefone, tá? Eh, esses dois grupos aí tem uma validação adicional que não passa pela política, tá? Mas é uma validação de OTP, né? Ou seja, né, quando o cliente ele vai fazer uma edição do dado de telefone, o e-mail, né, ele tem que fazer o ATP para poder garantir que ele tem posse daquele e-mail, ou seja, que existe e a pessoa realmente consegue acessar, tá? No caso do consultor, né, a gente acaba permitindo essa edição sem o ATP porque ele não tem como fazer o ATP pelo cliente, né? Não sei  
**Pedro Correia:** Entendi.  
**Aurelio Saraiva:** se eu respondi, tá? Mas assim, eh, a gente não tem essas marcações de validações completas ainda, tá?  
   
 

### 00:13:16

   
**Pedro Correia:** Uhum. Entendi. Isso vai acontecer nesse nesse trimestre, tá? É, mas assim, nós teremos diversas regras, assim como o comentou, nós vamos ter diversas regras para validar que aquele aquele dado é verificado. Uhum. Entendeu? Eh, agora a gente tem a biometria, que é é uma uma das formas como a gente consegue averiguar isso daí. Eh, posteriormente a gente vai ter eh regras dentro de do celular, regras dentro do computador para validar um device device dia ou nome parecidos como esse. É para validar que aquele dado realmente é daquela pessoa, tá? Uhum. Então, dessa forma, a gente vai conseguir mitigar esse problema de putor ir lá alterar um dado, eh, ou ele informado e não é verificado. Aqui, aqui a gente tem um tem um ponto que acho que é importante ressaltar. A medida que os buckets de faixa de atraso eles evoluem, esse cliente que rola menos contato com ele eu tenho. Então a probabilidade de você ter ao longo do ciclo de vida do contrato desse cliente um número validado é muito difícil. Uhum. Então se você pega ali, pega lá um recorte de, sei lá, 120 para cima, 121 mais, a quantidade de acessos via portais oficiais cai drasticamente a curva.  
   
 

### 00:14:39

   
**Pedro Correia:** Então, se eu já tenho um cara ali com seis de 4 meses paraa frente de atraso, eu já tô com uma dificuldade absurda de entrar em contato com ele. Sim. Então, ele tá falando assim de 25, 30.000 contratos semanais que a gente entra em contato cliente, né? Então é muito difícil a gente não ter isso dinamicamente. É. Então, por isso que quanto mais em atraso, mais dados, menos validade você vai ter, porque você vai perder isso. É, eu eu acho legal, mas eu acho que vá a gente também pensar se isso daí não são dados eh aquela divisão, se são dados transacionais ou são dados de a gente tá colocando como birous ali, os dados dados de cobrança, a gente tem que depois definir um menor melhor nomenclatura para esse daqui. Enriquecidos, é enriquecidos, de birô e tudo mais, eh, que a gente precisa tratar de outra forma. Então, mas é, por exemplo, eu quanto cobrança preciso falar com esse cara. Esse é o ponto. Então, mas será que você não deveria estar consumindo enquanto cobrança do MDM que vai consolidar bast? Não, mas a gente consome, é que a gente só avança para essa fase de virou quando não tem mais contato.  
   
 

### 00:15:44

   
**Pedro Correia:** Então, eu vou dar um exemplo lá. O descadou. Hum. Ele consegue fazer simultaneamente contato em até no máximo 12 números por cliente. Então, ele tentar, cara, não consegui essa semana. Aqui esses dados nenhum me serviu e é daí que vem por quanto mais em atraso menos contato válido eu tenho. Uhum. Então a gente pega de todas as fontes, person dados validados internamente não consegue contato. O e-mail, se você olhar a caixa de e-mail lá que a gente manda campanha e a gente dispara semanalmente ou por mês 30, 40.000 campanha de mensagem, você vê lá a quantidade de meio inválido que a gente recebe de retorno é absurdo. Então, tipo assim, por isso que e são dados validados, pô, tá lá autenticado, né, hermoso dizendo lá que pode receber, que não pode. Então, eh, quanto mais em atraso, mais difícil. Então, não é não é de primeira que a gente vai no birô, ó, vou ignorar os dados que estão aqui enriquecidos. Uhum. que essa não é o o o ponto. O ponto quanto mais em atraso esse cantar, maior dificuldade eu tenho de entrar em contato com ele. O dado pode ter, eu entendi, mas esses são os dados que a gente tá falando de dados de enriquecidos.  
   
 

### 00:16:57

   
**Pedro Correia:** Enriquecidos, não são os dados que são os outros que a gente estava comentando há pouco de dados verificados, tá? Só pra gente separar o Eu sei que vai ser é difícil a gente separar esse ponto, mas só pra gente colocar são bacas diferentes aqui. É porque assim, imagina que você tem lá uma conta no e-commerce e os seus dados que estão lá foram informados por você. A empresa ela não pode enriquecer dados e sobrescrever o que tem lá, né? Então é muito comum às vezes você ter um cadastro que tem um dado muito antigo e a não ser que você informe, atualize e vai continuar lá. Mas isso não impede que a pessoa em um processo interno, ela enriqueça dados como miru, etc. E use isso para fazer contato no contexto de cobrança. Então, acho que esses são os dois contextos, né? O que é o mais transacional, que depende eh de ou o cliente ter imputado ou ele ter tido alguma algum contato através de um consultor. E esses enriquecidos é o que você tá falando, que aí eu acho que entre o MDM e o processo que você tá dizendo. Então vão ser duas frentes, né? É, é porque assim usar person. Aí vou dar um exemplo hoje o boleto, né, nosso ecossistema, ele vai lá em voice voice vai pegar dados de person.  
   
 

### 00:18:07

   
**Pedro Correia:** Só que aí o dado que eu acabei de entrar em contato com o dado que em voz como serviço tá pegando lá como dado oficial porque tem que pegado um dado autorizado, já fale o envio do e-mail. O endereço não existe. O nome da é companha onde possa ver um que possa ver dois, a gente sabe que não tem. Mas tipo assim, o nome não existe, aí falha no no boleto, que impacta a renegociação, que impacta o próprio tem boleto. Então, no momento que eu consegui o contato que o cara deu o alô, manda para esse número aqui, e-mail agora, já não consigo enviar porque o dado que ele falou não foi o dado que o serviço vai pegar da base oficial também. Uhum. Então, a gente tem esses problemas porque eu não consigo passar paraa frente, eu não consigo dizer: "Olha, eh, acabei de entrar em contato, o cara disse que  
**Aurelio Saraiva:** Ja.  
**Pedro Correia:** o e-mail dele é esse, ele quer esse boleto de quitação agora de 30.000, eu passo paraa frente o disparo desse e-mail ou o WhatsApp lá ou qualquer lugar que seja. A gente não consegue passar paraa frente cidado pros serviços reverberarem isso, porque eles têm que pegar as fontes obrigatoriamente oficiais e essas fontes oficiais nem sempre estão naquele momento do contato é mais correto.  
   
 

### 00:19:16

   
**Pedro Correia:** Sim.  
**Aurelio Saraiva:** Então, mas aí o eh nesse ponto, tá? A partir do momento que o cliente falou com vocês, tá? E ele falou: "Olha, eu quero esse contato aqui". Eh, isso aí a gente deveria a atualizar personal, tá? Aí o o time de consultores, ele vai ter acesso à plataforma do backofice personal, que a gente consegue editar esses dados lá, né? E isso aí deveria automaticamente reverberar, né, em todas a a as pontas que tá consumindo a base oficial, que no caso é person, tá? Eh, porque assim, a gente consegue fazer a marcação lá sem substituir os dados do cliente, né? Por exemplo, ele colocou um e-mail de que ele que eu gostaria de receber o bolete, né? Beleza, a gente vai cadastrar isso. Olha, esse é o e-mail de cobrança, né? Que ele que ele gostaria de receber e tá tudo bem, a gente vai salvar esse person, tá? Eh, não foi um dado informado pelo cliente, mas foi um dado formado pelo consultor, né? Dado um processo, tá?  
   
 

### 00:20:11

   
**Aurelio Saraiva:** Eh, e tá e tá tudo bem, tá? E aí isso aí deve resolver o problema de reverberar no restante do sistema, tá? Então, por exemplo, quando chega em collective para vocês tentar várias tentativas de contato com o cliente, né? Eh, vocês vão conseguir contato com algum tipo de número, né? Esse número ele deveria, de certa forma eh a gente tem que pensar melhor no processo, tá? eh atualizar person com dados de de cobrança e isso voltar lá pro fluxo comum, né, de cobrança que é invoice e fino né, eh até que o cliente deixe de de ser contactado novamente, né, a gente tem que desenhar, tá? Mas assim, eh, tem que mapar o cenário pra gente entender, tá?  
**Pedro Correia:** Mas a gente não tem aquela tela no green care que consegue alterar os dados, que a gente já teve momentos que a gente teve problema de CP, se o CP tá incorreto, aí o banco não consegue registrar o boleto e aí tem uma tela que entra lá através do MDO, a gente vai cair numa tela lá no Green Care que atualiza os dados em person.  
**Aurelio Saraiva:** É, provavelmente essa essas todas essas telas aí, tá? Ô, ô, Val, eh, não só de collection, mas de outros produtos, elas deixariam de existir, tá?  
   
 

### 00:21:25

   
**Aurelio Saraiva:** a edição delas passariam tudo numa única plataforma, né? Então, ou seja, né, eh, eu tenho já um ponto único, né, que edita os dados em person, né, eh, diretamente com as validações, com o controle de auditoria e tudo mais. Então, isso, essas partes que tem edição de dados de pessoas, aí a gente provavelmente eh a gente acabaria descontinuando aí, tá? Isso reduziria a complexidade para vocês também da manutenção nessas nessas plataformas, né?  
**Pedro Correia:** Essa daí tem que pensar direitinho porque como que vai ser esse fluxo aqui em Colc? Porque existe uma métrica de tempo de atendimento, né, que impacta diretamente no RV da galera. Legal. Bom, bom. Então, porque tipo assim, ah, se eu tenho que sair daqui para ir para cá, pegar uma autorização para editar para voltar, aí o tempo de atendimento vai caindo e o ranqueamento ali de consultores, ele é variável. Ah, isso bem importante em tempo de atendimento versus promessa feita. Legal. E promessa feita é comissão que isso. E hoje ele já tem que usar mais o sistema no processo. Vários. É, tem várias. É, por isso que a gente tá estando cada vez mais tentando.  
   
 

### 00:22:33

   
**Pedro Correia:** Legal. Eh, pessoal,  
**Aurelio Saraiva:** É, então por isso por isso que por isso que a gente tá eh criando essa esse ponto único de edição de dados aí, tá? Eh, não é só collect, né? Se a gente for pensar, né, a gente tem duplicação de sistema, né, muito similares em várias camadas da de acredit, né? Então a gente vai eh tem esse ponto central aí, tá? Eh, mas aí assim, a gente tem que mapear aí na jornada, né? Como é que vai ficar no melhor dos mundos, né? Todas as plataformas de ferramentas internas, elas deveriam estar debaixo do mesmo guarda-chuva que é do backoffice ali, né? Existe uma outra estratégia que deve levar tudo para dentro do mesmo ponto. Então, pro consultor é é o mesmo processo, vai acabar sendo a mesma mesma plataforma em todo, tá? Então, eh, mas a gente precisa mapear, tá?  
**Pedro Correia:** Eh, pessoal, pelo tempo, eh, dado também que a gente já viu a dimensão do do trabalho aqui, o que que a gente poderia fazer paraa semana que vem? Eh, é um pedido, na verdade, vocês apresentarem pra gente esse fluxo.  
   
 

### 00:23:37

   
**Pedro Correia:** Pode ser alto nível. A gente vai, a gente ajuda a debruçar em tirando algumas dúvidas e assim por diante. Eh, agora vou colocar uma hora pra gente eh entrar um pouco mais detalhes. Não sei se vai dar uma hora a gente pode fazer várias etapas. Vamos deitar. É porque o Andre vai ter que apresentar a parte colet. O o César pode apresentar a parte de retomada, a parte do MDO. Legal. Pode escolher um aí a gente discute de verdade. Então vamos fazer and consegue puxar da semana que vem. Conseg. Boa. Quem que eu por exemplo assim quando eu falo assim p\*\*\*  
**Aurelio Saraiva:** Oh.  
**Pedro Correia:** de dados a tem que falar com quem? Acredita dados. Dado do Zé Dani. É, tá. Eu eh porque hoje, né, só para dar um exemplo, tá tudo muito solto ali na operação, tá? Operação toma as decisões que ela quer, não sei se contato com você, eles vão fazendo lá, vão contratando os birô, vão contrato. Ah, sim. E aí não envolve a gente, aí só envolve a gente quando ah não. Então esse daí é finsk. Ah, mas  
**Aurelio Saraiva:** É outra teta.  
   
 

### 00:24:43

   
**Pedro Correia:** entendeu? Aí tipo, pô,  
**Aurelio Saraiva:** Esse é o outro problema, gente.  
**Pedro Correia:** aí pera aí, não tô nem sabendo o que tá acontecendo. Viros é via web, direto, cara. Contrata o cara manda uma planilhão lá, sobe na mão. Nossa, eu tenho um portalzinho. Então, por exemplo, hoje o que que eu que eu sei, tá, que eu fiz sabendo semana passada, cara. Tá fazendo um teste lá com a COD, fazendo uma foto lá com a COD, né, e tal, coragem sem back test. Como vai ser isso?  
**Aurelio Saraiva:** M.  
**Pedro Correia:** Eu não sei como vai ser isso, né? Como que como é que você vai validar seu perfil de cliente histórico sem fazer teste? Mas né? Estão lá fazendo isso ainda e e com coleta de dados. Agora você não vai chegar que você vai ficar lá dentro recupere e ninguém vai saber que existiu. Bom, é o que a gente tá puxando, tá? Ô, ô, Andre, acho que uma sugestão. Puxa, além dessa conversa, puxa. Vamos puxar ess mais uma meia hora para ele falar só sobre esse tema. É porque a gente tá puxando e tem que tá bem alinhado com vocês.  
   
 

### 00:25:42

   
**Pedro Correia:** A gente tá puxando essa questão para tá a partir do momento que esse dado é verificado ou entra aqui, a gente trazer pro MDM mais com uma marcação que é ele não é usado para marketing. Então ele não vai para segment, ele fica só no MDM para consumo depois de communication para poder voltar a fazer o contato, porque esse enriquecimento tá se perdendo, né? Então eu enriqueci, na segunda vez eu  
**Aurelio Saraiva:** О.  
**Pedro Correia:** tenho que enriquecer de novo. Vai ficar lá dentro do É. Então aí a histórico, né? Communication já já combinou  
**Aurelio Saraiva:** Gente,  
**Pedro Correia:** que  
**Aurelio Saraiva:** só eu preciso ir para para outro call, mas assim, eu preciso só comentar um negócio aqui, sabe, sobre os próximos passos. Eh, eu acho que assim, essa visão que o Pedro trouxe a fazer um mapeamento eh precisamos ter, tá? Eh, mas eu acho que seria bom a gente começar começar um documento do Confluencer eh do ponto de vista mais técnico também, tá? Eu acho que a gente precisa de uma ajuda aí do do time de collect, do time de de de finofice para mapear. Olha só quais são as aplicações que tem dados P, que momento, se ela usa dado eh dados internos, se ela usa dados de Pon V1, eh tem dados recupera, quais são as telas, quais são as áreas onde? Eu acho que a gente precisa eh desse mapeamento aí, tá? Eh, mais detalhado aí, tá? Não sei, a gente pode fazer isso assíncro, não é?  
   
 

### A transcrição foi encerrada após 00:27:24

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr