# ð Observações  

 jun. 10, 2026

## Discussão sobre Optin

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com)

Anexos [Discussão sobre Optin](https://calendar.google.com/calendar/event?eid=NmxpNjRvcjU2a3BtYWI5bjc0cjY0YjlrNmdvbWNiOW9jOHJqOGI5ajZkaDNhcGI1NjBvbTJkcjJjbyBsZW9uYXJkby5jcnV6QGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?usp=drive_web&tab=t.yksmhxxjpfrr) 

  
  

### Resumo

O grupo discutiu desafios de consentimento, decidindo estruturar uma arquitetura centralizada baseada em CPFs e canais.  
  
**Desafios do consentimento atual**  
A ausência de um sistema centralizado de Opt-in causa cancelamentos indevidos e envios de marketing inadequados para parceiros. A equipe identificou a necessidade urgente de estruturar uma governança de preferências organizada.  
  
**Definição do modelo arquitetural**  
O debate sobre práticas de mercado concluiu que o modelo de consentimento por contato é insuficiente. Decidiu-se adotar uma arquitetura baseada em CPF, integrando controle por canais e produtos.  
  
**Integração com serviço Person**  
Foi discutida a utilização do serviço Person como fonte de dados, avaliando requisitos técnicos e de performance. A equipe focará agora no mapeamento detalhado dos requisitos funcionais e não funcionais.

  
  

### Próximas etapas

  - \[Léo, Chinnon Santos\] Mapear requisitos: Mapear requisitos funcionais e nao funcionais, incluindo volumetria e cenarios de opt-in e opt-out por canal e produto.
  - \[Léo, Chinnon Santos\] Desenvolver arquitetura: Desenvolver duas propostas de arquitetura detalhadas, comparando a centralizacao do controle de consentimento em Acquisition versus Person.
  - \[The group\] Agendar reuniao: Agendar uma reuniao com os times de Person e o pessoal de CRM para discutir e estressar as propostas de arquitetura.
  - \[Léo\] Verificar dados: Consultar Felipe e Dani para confirmar se os dados de contatos originados no Market Cloud chegam a ser integrados no MDM.

  
  

### Detalhes

  - **Problemas com a Gestão de Consentimento e Comunicação**: A equipe identificou que a falta de um sistema centralizado de Opt-in e Opt-out tem causado o cancelamento de contas de usuários na Creditas, que buscam apenas interromper comunicações de marketing e não têm uma opção clara para isso no aplicativo. Além disso, existem desafios relacionados a contratos com parceiros, como o caso do PicPay, onde leads não devem receber ofertas de outros produtos, mas o sistema atual não permite essa verificação na base de contatos, levando ao envio indevido de campanhas de venda cruzada ([00:00:00](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.1gw4ms98spu5)). O grupo destacou a necessidade de estruturar uma arquitetura que gerencie preferências de comunicação, incluindo push notifications transacionais, de forma mais organizada ([00:01:21](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.uzp0jm2u0sub)).
  - **Definição de Responsabilidade sobre o Opt-in**: Atualmente, a área de Aquisição é responsável pelo registro do Opt-in, embora não haja um processo formal de gestão. Foi discutido se o serviço "Person" deveria centralizar essas informações, porém, houve ressalvas, pois o Opt-in frequentemente está atrelado a um contato (como um e-mail vindo de um blog) que não possui um CPF, enquanto o "Person" é estruturado em torno da entidade de pessoa com CPF ([00:03:00](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.anvypjp4uxfs)). A proposta de fluxo envolve o sistema emissor consultar o serviço "Person" para validar o contato e, em seguida, verificar em um serviço de consentimento se a comunicação é permitida ([00:04:11](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.ozh59587sdjz)).
  - **Distinção entre Usuários Desconhecidos e Clientes Identificados**: A discussão pontuou a diferença de tratamento entre usuários desconhecidos (leads oriundos de blogs, gerenciados por ferramentas de marketing) e clientes da Creditas (usuários que criaram conta e possuem um fluxo de consentimento mais complexo). O receio é que, sem centralização, haja duplicidade e falta de unicidade nos dados, com múltiplas "Personas" sendo criadas para o mesmo e-mail ou telefone, gerando conflitos nas preferências de comunicação ([00:05:24](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.1wq7m7sv1j26)).
  - **Debate sobre Práticas de Mercado e Granularidade do Consentimento**: O time debateu se o Opt-in deveria ser por contato, por canal ou por CPF ([00:06:45](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.vrvlgs6t6iwc)). Embora o benchmark de mercado sugira o modelo por contato, concluiu-se que, para o cenário da Creditas, o modelo por CPF, com controle por canal e produto, seria mais abrangente e adequado às necessidades do negócio ([00:08:03](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.gh825ex4e5ut)). Essa abordagem visa resolver a complexidade atual, onde um cliente pode ter diversos e-mails, telefones e, futuramente, contas de WhatsApp, necessitando de uma gestão que não dependa apenas do contato isolado ([00:09:08](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.nd9ujwr0yhz4)).
  - **Proposta de Interface Centralizada de Descadastramento**: Aurélio apresentou uma solução alternativa que envolveria a criação de uma interface gráfica centralizada para que a equipe de CS pudesse gerenciar manualmente o descadastramento em diversos sistemas (como Marketing Cloud, CRM e base de dados interna) ([00:14:07](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.phaaiwr6k5hr)). Embora essa medida possa oferecer uma resposta rápida aos problemas latentes de Opt-out, o grupo observou que ela não resolve a raiz da complexidade arquitetural, sendo necessária uma solução sistêmica definitiva para garantir a governança dos dados de consentimento ([00:16:34](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.lpwaftnmdmgd)) ([00:23:44](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.6x1go9ql9fo)).
  - **Integração com "Person" e Requisitos de Negócio**: Foi discutida a possibilidade de utilizar o "Person" como a fonte única da verdade para consentimentos, permitindo, inclusive, que o cliente gerencie suas próprias preferências pelo aplicativo ([00:19:28](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.hzv7v1lqxjwr)). No entanto, foram levantadas preocupações técnicas sobre limitações atuais do "Person", como a capacidade de processamento de alto volume de leads e o tratamento de múltiplos e-mails pessoais, o que exigiria um desenvolvimento cuidadoso e possivelmente assíncrono para não impactar a performance ([00:25:20](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.nvurplbpic0i)) ([00:34:35](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.eefm6uwu22j9)).
  - **Próximos Passos e Definições de Arquitetura**: Como decisão final da reunião, o grupo descartou o modelo de Opt-in baseado apenas em contato, consolidando a decisão de seguir para uma arquitetura baseada em CPF, canais e produtos. Os próximos passos envolvem o mapeamento detalhado dos requisitos funcionais e não funcionais, incluindo volumetria de dados e integrações, para que a equipe possa refiná-los e, posteriormente, discutir a melhor implementação arquitetural (se via "Person" ou em outro contexto de Aquisição) com as áreas responsáveis ([00:33:11](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.ir9hi52otwq8)) ([00:35:51](https://docs.google.com/document/d/1WnG61HkKfg1cdxE69yOkPgxvy61DNFV5XPHxEVMmRUI/edit?ouid=108913238464406425154#heading=h.5jl3z7cabzu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=R8dreziKeSP4GPcIG0mEDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 10, 2026

## Discussão sobre Optin - Transcrição

### 00:00:00

  

**Chinnon Santos:** tá no banco do Hermes do contato do cara com algum tipo de coisa que precisa ser feito e a gente não tem isso nem registrado. E hoje no appor maior pedido, o maior número de pedido de cancelamento de conta da Creditas eh via app não é porque a pessoa quer cancelar a conta, é porque ela não quer receber comunicação e ela não tem como dar um opt, por exemplo, das comunicações. Então é uma série de coisas a gente falou: "Pô, ah, aí para acrescentar aqui um problema, nós temos ainda parcerias e aí tem vários contratos de de parceiros que tem regras específicas. Por exemplo, se eu faço um lead no parceiro pela primeira vez, ele não pode receber contra, ele não pode receber comunicação de nenhum outro produto, por exemplo, pick, por exemplo, esse é um exemplo clássico clássico. E aí o que acontece é, p\*\*\*\*, tá na nossa base de contato, a galera lá não tem como verificar se é um cliente que veio via PicPay ou qualquer coisa do tipo. Eles estão disparando campanha de Crossell, por exemplo, que foi o que pegou lá em PicPay. Aí, aproveitando esse problema, a gente falou: "Cara, a gente tem que resolver esse negócio na raiz. Vamos ver como que a gente consegue estruturar aqui e fazer um desenho de arquitetura pra gente conseguir ter uma

  
  

### 00:01:21

  

**Chinnon Santos:** base centralizada de de OPTIN e um processo para Opt também. Mas aí falei, mas eh a gente tá falando do YouTube aqui do Opetin de usuários, né? assim, não tô nem falando de, ou seja, todo mundo que tem um account tem um controle de tem um controle de al de comunicação. E aí é eu lembro que a gente já discutiu algumas algumas vezes, tá? Eh, não forma, mas que que talvez essa todo esse controle, né, eh, deveria ficar em parça, que pode ser e aí isso talvez um ponto central de de tudo, sabe? Pessoa, porque no final do dia não é só sobre, né? aologia também eu tenho mas eu também tenho eh preferências de comunicação que não necessariamente autismo, né? Ou seja, eu aceito receber eh push notification eh de transaccionais sobre coisas importantes da da minha transização, né? Por exemplo, eu paguei lá no cartão de crédito que a gente tem agora, ou carta de benefício ou saldo do cartão, né? Mas eu não queria receber comunicações de marketing ou não me interessa saber comunicação de home, mas me interessa saber comunicação relacionadas a outro, né? Eh, então acaba entrando num fluxo de preferência de comunicação também. Sim. É aí o que eu tava falando e aí por isso que eu pedi pro pro Chilon puxar essa discussão aqui também.

  
  

### 00:03:00

  

**Chinnon Santos:** É, hoje a gente entende que quem é responsável por OPTIN acaba sendo acquisition porque o acquisition é o que recebe aquele optim que na verdade a gente não tem nenhum papel de gerenciar, a gente só registra ele lá. E aí aqui a discussão inclusive é beleza, temos uma proposta de arquitetura, se isso faz sentido ser em acquisition ou não, ou poderia ser um componente que a gente desenvolve aqui, depois passa pra person, por exemplo, e também como que a gente aqui não cria uma segunda person. Isso, esse esse foi o ponto principal. A gente até cogitou, falar, pô, persona, os contatos e tudo, né? Ele deveria dizer ali se aquele e-mail pode enviar para certa coisa. Só que aí o que que acontece? OPTIN hoje ele não tá atrelado a uma pessoa específica. Suponhamos, você vai lá no blog, você se inscreve em newsletter, você preenche o seu e-mail, talvez seu nome, mas a gente não coleta seu CPF. Aí a gente vai, ó, você tá aceita receber comunicação naquele e-mail, aquele e-mail, o e-mail entidade. Se eu colocar esse controle lá em Persons, eu vou ter que ou criar uma entidade de pessoa falsa, tipo sem CPF, porque eu não tenho CPF naquele momento.

  
  

### 00:04:11

  

**Chinnon Santos:** Eu recebi o OPT in pra entidade do contato, não pra pessoa. Aí fal assim, mas como eu atrelo um CPF ao contato? O CPF, quando eu quero saber quais são os contatos de um CPF, eu vou em PSON. Então eu vou em person. Quais são os contatos desse CPF? Ah, é esse e esse e-mail. Igual aqui mesmo tem um um desenho de fluxo disso, ó. Deixa eu subir aqui porque eu questionei o Cláudio sobre, eu falei: "Mas por que que a gente não joga em Persons?" Aí ele me deu o desenho aqui em cima, ó. Eu o sistema sender, ele bate em perss. Qual que é o e-mail e o telefone desse CPF? Beleza, eu sei aqui o e-mail e telefone, aí ele vai bater no consente service, né, o o serviço de consentimento e falar: "Eu posso mandar comunicação para esse e-mail?" Aí é que ele vai dizer se tem optim ou não. Então assim, a gestão de pessoas é de person, o contato é obtido de lá, mas saber se pode ou não receber comunicação, aí não pode ser em person porque você mistura. Inclusive em person você tem entidade, tem um contato e você teria tem você desvirtuaria o o o serviço de person se você colocasse lá os optinks, aquele contato, sabe?

  
  

### 00:05:24

  

**Chinnon Santos:** É, então, mas eu acho que talvez a gente tenha que eh a gente tem dois momentos aqui, tá? o de uma pessoa desconhecida, né? Eh, é o tá na camada de ser, tá? Isso tá na cama, o cara mandou lá no blog, mandou o cara pedia optout, optout porque quem gerencia aí é a própria ferramenta de ser, tá? Eh, aí a gente tem as outras que é eh uma vez que a pessoa criou uma conta na Credditas, essa pessoa já não é mais desconhecida. essa pessoa, eu tenho um outro fluxo de de optim, eu não é só optim de comunicação, mas é optim de ben, é optim CTPs, é preferência de comunicação, é plus notification via, ou seja, eu tenho um canal, eu tenho WhatsApp, né? Tem várias outras coisas envolvidas aqui no no processo, né? Então, em algum momento aquele cliente do CRM, aquele pessoa conheci, né, né, ela vira uma um usuário porque ela criou uma conta, né, e aí eu passo a gerenciar isso aí. né? Porque se se a gente separar desse jeito também aí, né, a gente tem eh a gente não consegue garantir a unicidade, né? Por exemplo, eu posso ainda ter várias personitas, com o mesmo e-mail, com o mesmo telefone e várias unidades.

  
  

### 00:06:45

  

**Chinnon Santos:** E aí eu começo assim: "Ah, beleza, eu coloquei lá contact, como é que é? Contact sex e consens." Ah, eu falo o seguinte: "Ah, o Auréli@gmail permite receber eh permite receber e-mail, só que o e-mail pertence ao Thiago." É, e eu eu eu trabalhei com isso com Cláudio também. O que que o que que ele explicou? Uma outra coisa lá. Eu entrei dentro do processo lá e meu e-mail foi cadastrado lá na na base de outros particip. É, mas aí mas aí só desculpa final. Esse daqui é o ponto interessante, né? Porque eles mostraram a primeira proposta e eu comecei a fazer alguns questionamentos meio parecidos, né? Pô, qual é a prática de mercado na realidade? É a gente ter um optim por CPF, é um optim por canal, que para mim é muito natural ser por canal, um optim por contato. Eh, a proposta inicial deles era por contato, né? Aí a ideia inicial era por contato. Eu acho que a ideia é a gente questionar mesmo aqui paraa gente pensar qual que é o melhor cenário. Aí eu pedi pro Finalão, coloca no clá também e dá uma estressada para ver o que que ele traz de referência de de mercado, de boas práticas e afins.

  
  

### 00:08:03

  

**Chinnon Santos:** E aí foi o que ele fez. Aí o C trouxe ali que seria mais por contato mesmo, né? Isso. E é um benchmark de mercado. Ele eu pedi várias referências. Mas mesmo ele trazendo isso, eu ainda tenho dúvida se isso se aplica no redenário aqui na CR, né? teoricamente é pro contrato, mas mas a questão é que a gente não tem uma base única na Credditas. Ou seja, se eu tenho uma base única acredita, eu contato. Então assim, se eu pensasse que todos os dados de contato estão centralizados em peça, e eu não tenho dado repetido em outras coisas, em outro local, eu conseguiria talvez fazer por contato, porque eu tenho um mecanismo para garantir que eh centralizar. Hoje eu não consigo fazer isso aí. Hoje tá distribuído. É, eu e aí eu vou entrar nesse processo. Então você dá o team, aí de repente outra pessoa foi lá no cadastro e não deu optim, aí foi lá e cancelou. Aí você para de receber comunicação, aí começa a brigar com brigar de de opin. Sim, né? Porque a auto tá fazendo um jeito, o Roma tá fazendo de outro jeito e todo mundo vai para mesma base e fica um sobreescrevendo outro.

  
  

### 00:09:08

  

**Chinnon Santos:** Talvez o melhor cenário seria o optim por CPF, pessoa única que a gente tem isso em persono, por exemplo. É que produto quando a gente pega o optim a gente pode ter tudo. Acho que assim, como creditas, a gente dá o optin, eh, o optim é para tudo. Então, a pessoa, a gente fez lá essa alteração, né, uns anos atrás, a partir do momento que a pessoa d optinha, ela pode receber eh pode receber todo tipo de proposta. Aí tem uma decisão de negócio pra gente decidir, é se no Opt, eu vou para um cenário que ela pode eh negar a OPTIN por produto, né, ou se por canal, assim, particularmente pro negócio, eu acho que o canal seria mais interessante, né? Eh, porque eu quero impactar ela com outros produtos, talvez. É, eu acho que nessa abordagem de CPF canal fica mais abrangente mesmo, porque além de a gente ter o a questão tipo do e-mail tá compartilhado, ela vai ter vários e-mails, pode ter vários telefones. Agora a gente vai ter a questão do WhatsApp. Ele pode ter o nome de usuário de WhatsApp e num telefone cadastrado na nossa base, eh, que vai aumentar um pouco a complexidade agora no meio do ano paraa frente.

  
  

### 00:10:26

  

**Chinnon Santos:** Eu acho, eu acho, eu acho que vai ser, então fica registrado em person. É isso. Esse controle de consentimento. Sim. Todos os consentimentos poderia ficar ali dentro de de é melhor que cadastro. Se eu se eu tô pegando, se eu não vou por uma via, né? Para mim faria sentido separado se a gente tivesse falando muito de ser um só por contato, que aí eu pego o contato e cara, eu tenho opinho desse contato. Aí isso vincula com o person. Aí a pessoa pode lá, se a gente tá indo para um cenário de CPF de pessoa única, né, que eu tenho online personal, aí talvez eu não faça sentido eu ter isso separado mesmo. Poderia ter isso. Hoje person permite mais de um contato do mesmo tipo, tipo mais eu tenho dois, três e-mails e tem exato. Você não pode ter dois e-mail pessoal, só você pode ter um e-mail pessoal e um e-mail de trabalho, mas você não pode ter dois e-mail pessal. Ah, tipo dois Gmail não aceita. Dois Gmail diferente não aceita. Tipo, com pessoal, não é? Mas se é assim, hoje tem essa rejeção, tá?

  
  

### 00:11:39

  

**Chinnon Santos:** Mas é eh não é não é o problema a gente eh colocar n me lá, né? resolver isso é porque eu penso no cenário porque o os leads hoje a gente faz assim, Person, o cara criou o lead, a gente bate lá atualiz, mas em muitos cenários, quando ele é um um lead repetido aqui, né, um return, ele pode informar um outro e-mail ou um outro telefone, a gente bate em persona, isso é registrado também, provavelmente pode não aceitar. com se o e-mail for pessoal, ele ser compartilhado entre dois personas com o pessoal ou ele vira uma chave pode ser compartilhada. Po, compartilhar ainda. Assim, não é chave. Aí cara, esse é esse que é o problema do da gente vincular o a a a ao porque eu posso ter um monte de person com e-mail e uma conta de usuário com e-mail que não tem vículo, não é sempre vai ter vículo com CPF, mas é um problema que a gente pega muito comunication também esse compartilhamento. Mas eu tenho um problema aqui só. Eh, você só não só não Mas dúvida aqui. Em person só existe depois que a pessoa criou um lead? Qual é? Quer dizer, quando ela passou forneceu o CPF, não picou.

  
  

### 00:12:54

  

**Chinnon Santos:** A a gente existe no blog. Léo, eu dou team sem fornecer o CPF. É, a gente registra, só que daí é uma outra dinâmica, porque quando é o formulário do blog, ele não vai para as nossas bases, ele vai pro market cloud. Tá pegar o e-mail do blog, né, é direto para bot, né? Ah, nem deveria passar pela nossas estruturas. Daí o que eles fazem lá vai paracloud e agora eles têm uma automação que leva pro braz, né? antes deles. Nem isso. Era, então, só que aí tem um problema nesse sentido que é se, por exemplo, eu tenho uma pessoa que tá ligando para fazer o bloqueio Uhum. Eh, a gente não vai conseguir bloquear esse team que ela deu lá no Market Cloud pra gente garantir aqui que não vai sair nenhum tipo de comunicação fora. É que é que isso aí aí vai depender da interface, tá? Para fazer isso aí, né? Es assim, ainda posso ter que tá fazendo opt, tipo o Macloud lá, né, fazendo o processo e eu tenho o person que tá para pro nosso na nossa base dá. Teoricamente a gente deveria ter alguma coisa no POS ali que permite, ó.

  
  

### 00:14:07

  

**Chinnon Santos:** Beleza, ó, falando, me diz aí qual o seu e-mail. Ah, o seuil é esse aqui. Aí vai aparecer ali, ó. OK. Esse e-mail aqui é um usuário creditas. ou esse e-mail ou usuário acredita com o contrato. Eu aceito muito, você não posso fazer a opinha seu, né? Ou eh não vai aparecer nada de cliente, vai aparecer só no market cloud. OK? Vou clicar no botão, remover, ele vai lá no marketcloud, remove email de market cloud e tá dormindo. O problema, o problema não tá em tá distribuído, o problema tá em onde eu tenho uma interface para poder para eu poder marcar como para remover. Esse que é o problema, porque hoje o que acontece, tá tudo distribuído, né? Agora, se eu construi esse interface do backofice, que a hora que eu digito meio da pessoa e busca supondo, tá? Que a gente não faça nada de solução, tá? que busque lá em alto, busque em consignado, busque no marcoud, busque em personasse tudo de uma vez só. Poderia, OK, agora eu sei onde é que você tá, eu poderia explicar, explicar, remover, remover, remover ou desativar, desativar.

  
  

### 00:15:11

  

**Chinnon Santos:** Eu poderia resolver isso hoje só com só com interface, sem nenhum tipo de solução. Eu quisesse, só para remover os, mas eu tenho só dúvida nesse processo, porque tipo assim, qual é o meu qual é o qual é o problema, né? De modo geral, a gente também quer colocar alguns word rails. Então, eu quero que a Brazy consulte essa base, por exemplo, centralizada e garanta que ela não tá mandando para ninguém que tá com opt lá. Uhum. Entendeu? Eh, a Brazy, ela não vai, por exemplo, consultar todos esses lugares que tá distribuído, que ela tem o opin hoje, sabe? Não, se não, eu não falo assim. Eu tô dizendo que, por exemplo, se a gente quisesse resolver o problema hoje uma solução, a gente poderia simplesmente coloque criar uma interface que consulta todos os locais que tem, listar e dar opção pro para CS e ir marcando como removido de cada um deles, né? Ele vai marcar como removido, poderia marcar inclusive um na CDP que olha não mandou mais comunicação, poderia chamar um IP lá da CDP, né? Ou mandar um evento lá subscribe para segment para ele tratar isso aí. poderia sem envolver nenhum tipo de mudança de arquitetura nas aplicações, tá?

  
  

### 00:16:34

  

**Chinnon Santos:** Inclusive, eh, essa solução, eh, ela até mais rápida do que, eh, a gente aplicar uma uma solução de uma escritura que envolveria eh refatorar Hermes, refator braze, refaturar segment, eh, sabe, todas as ferramentas para poder centralizar o ponto único. Poderia ser um intermediário, não que o final aqui da arquitetura não resolva, sendo que a gente tem que resolver, mas talvez seja eh longo demais. pra gente resolver. Ser que hoje o maior problema é talvez dar uma visibilidade de e e dar uma ação rápida para poder tomar ação em vários canais em vários pontos da empresa ao mesmo tempo. Sim. Só que f vocês ou lá galera, mandou um mail aqui para Sim, para eu mandar uma comunicação, inclusive comunicação em tem que ver se tem optinho. É. esse ponto, esse ponto depois se quiserem puxar pap. É, não, eu acho que a gente vai ter que puxar para estressar um pouco mais, tá bom? Porque assim, eu eu acho que essa solução que ele que o Aurélio trouxe de tentar resolver se eu vier interpasse, ela resolve parte do problema. Sim. Só que aí eu tenho que garantir que eu tenho mapeado todos os lugares que a gente coleta OPTIN hoje, por exemplo, e que eu vou gerar uma ação de optoutes locais também, sabe?

  
  

### 00:18:06

  

**Chinnon Santos:** Uhum. Eu não sei. Acho que a gente vai ter que dar uma estressada para pensar um pouco mais nesses dois caminhos ali. É que eu acho que ele resolve o problema da pessoa conseguir dar out, mas ele não resolve o problema. É, ele não resolve o problema. É, ele pode resolver talvez o o que tá latente agora que a gente tem que resolver no curto prazo, mas a gente tem que mas eu acho que a gente tem que resolver o problema de forma definitiva também. E aí eu acho que a gente de forma, acho que são duas coisas, uma é avaliar esse cenário, pô, será que esse cenário proposto pelo pelo pelo Aurélio faz sentido? A gente conseguiria resolver o problema? Poderia ser uma solução sistêmica? Pode ser que sim, tá? Porque sei lá, se eu consigo coletar esses opts, eu sei as fontes que eles estão, eu posso colocar isso daqui lá no no MDM, por exemplo, eu não preciso fazer mais nada. O MDM vai ser como se fosse a base a base oficial de Opt. em opt, por exemplo, e estaria resolvido, porque o MDM resolve isso, vai coletando isso. Eu não vou ter isso em real time. A pessoa deu opt out aqui agora eu tenho uma campanha que eu tô rodando duas horas depois e a pessoa recebeu a campanha, o negócio, mas tá tudo bem, vai ser um caso de exceção da exceção, sabe?

  
  

### 00:19:28

  

**Chinnon Santos:** Eh, o D -1 não vai ter, então acho que pode ser uma solução de fato sistêmica. E aí tem essa esse outro caminho aqui que é de fato resolver isso para conseguir ter um nível de de optout por canal, por produto. Eh, e aí e aí discuti essa essa arquitetura só aqui para entender esse po. Talvez is daqui de fato faz sentido, tá? Em person, só que eu acho que não dá pra gente alinhar backlog com person, a gente tem que vai ter que ser inercess, a gente vai desenvolver a função, vamos trabalhar em personá em person, por exemplo, se for em persono daria para colocar, por exemplo, no app para dar autonomia pro usuário também fazer isso? para ele não precisar entrar em contato com a gente, ele entra lá em vez de excluir a conta, porque se se o caso, na verdade, na verdade eu acho que a gente tem que colocar como requisito de ambas as soluções, eh, que o cliente vai poder dar o optout. Se o caminho aqui que a gente talvez é um caminho um pouco mais fácil que a gente não centralize tudo, mas que a gente consiga de maneira descentralizada dentro da engenharia, mas centralizada no EPM, a gente consiga resolver também. A gente entende que isso aqui pode ser uma solução de fato definitiva.

  
  

### 00:20:51

  

**Chinnon Santos:** Eh, o o os requisitos de negócio para mim eles continuam mesmo, tá? Eu acho que a gente tem que deixar mapeados requisitos de negócio pra gente cara, ambas as soluções tem que atender esse cinema. Eu fiquei na dúvida a solução que vai colocar em Persum, o controle que vai colocar em Persum, ele não vai ser a fonte da verdade? Aí o MDM ainda vai ter que ficar coletado? Não teria não. Não, calma aí, deixa só o o Aurélio deu duas sugestões. Uma, na verdade, é uma discussão da sua proposta de arquitetura que ela faz sentido, mas tem os pontos que o o Aurélio trouxe, pode gerar vários conflitos, a gente não tem uma base única e assim, que é os mesmos que basicamente eu tinha colocado ali em cima. Cara, eu acho que aqui a gente precisa de uma visão CPF, porque não acredita isso é mais difícil do que parece. Eh, a gente não vai conseguir desvincular muito essas coisas. Eh, então uma é, pô, qual arquitetura faz mais sentido? ir para uma arquitetura por contatos, igual você trouxe aqui, trabalhou e estressou com o cloud, eh, ou ir para uma arquitetura que é CPF por canal e por por produto, talvez, né, para tá dar uma granularidade extra.

  
  

### 00:22:08

  

**Chinnon Santos:** Aí tudo que aquela pessoa tiver vinculado de e-mail, telefone, afins, ela vai receber comunicação independente do contato dela. Eh, beleza? Aí aqui o que muda nessa decisão de arquitetura é se for a se for a gente criar um novo componente que é o componente de de eu esqueci o nome ali, fins, isso vai ser uma aplicação separada que a gente vai gerenciar aqui em Aquisition. Agora, se for para uma visão que vai envolver CPF, eu acho que também faz sentido sem person, porque é onde a gente tá eh coletonde a gente tá tentando centralizar as informações da pessoa. E se a gente tá assumindo que uma OP é a informação da pessoa, faz sentido person, né? E aí, eh, nesse cenário, não precisamos do MDM, porque eu vou ter centralizado lá em alto o optim a informação que esse cliente tem o Optim pro canal X, YZ e a Brazy ela consultaria o E a Brazy pode consumir direto de de ou na verdade como a gente também lá no MDM, tipo assim, aí não faz sentido mais consumir essa informação que da Braz, ele precisa consumir de lá, entendeu? Eh, só que qual é a vantagem do MDM nesse caso para para CRM, tá? Como a gente falou, eh, no MDM a gente antes não era sem person depois eles pegaram a mesma rodal que a gente faz no MLM.

  
  

### 00:23:44

  

**Chinnon Santos:** No MM eu acumulo tudo. Então, todos os e-mails que a pessoa passou, todos os telefones que a pessoa passou, eh, telefones de birô, dependendo, a gente acumula um monte de informação lá sobre aquele cliente. E aí CRM usa esse tanto de informação, porque às vezes isso não tá em person, porque person. Então, às vezes a Brace vai querer continuar utilizando o MDM, mas mais para coletar todas as informações que tem lá, entendeu? Uhum. Então esse é um cenário, esse é o cenário um, resolvendo isso do ponto de vista de evolução de arquitetura. A solução que o Aurélio trouxe, ele falou: "Olha, talvez eu não precise fazer uma mudança arquitetural para resolver este problema. Talvez o que eu precise é uma maneira de centralizar onde tá registrado todos os optins e conseguir fazer o optout disso. Eh, e aí dá para fazer isso via interface gráfica, porque aí a pessoa poderia lá na no CJ Tools, a gente poderia pegar lá todos os end points que tem optim e a possibilidade de de opt out. Eu vou lá do ponto de vista de operação, cara, esse cliente não quer mais o optout dela, eu altero aqui, entendeu? Só que isso não resolve os problemas de integração que a gente vai ter, tipo, a gente vai conseguir desflegar esses optouts, entendeu?

  
  

### 00:25:20

  

**Chinnon Santos:** Se um cliente pedir afins, mas eu parando para pensar que talvez não solucione o nosso problema, sabe? Hum. É, para mandar essa estrutura para persona, não. Muda assim, ó, porque aqui ia ser isolado, não ia ter o CPF atrelado, ó, tem a estrutura de base aqui, né? Essas duas tabela ia ser igualzinha para lá, exceto contact aqui. Contact ia ser contact, porque aí eu ia pegar o ID do contato registrado em person. Só vou registrar o que tá lá que não muda muito mesmo. Coisa se fosse isso para person. Aí tem só esses pontos que é tipo, ah, o o eh você cadastrou, você tem um telefone, você atualizou, o antigo vai sumir porque vai ficar lá, não sei como é que eu tenho que ver direito lá em Person, mas assim vai est muito limitado ao que Personiza hoje, 2,5, não sendo podendo ser dois pessoal e tal, esse tipo de coisa. Hoje pers também tem um um problema que nunca solucionaram é o conflito. Porque quando você cria um lead hoje eu crio lá CPF Thago e coloca um e-mail lá, seu e-mail pessoal, você tem dois e-mail pessoal. Quando amanhã eu vou criar um outro lead, Thaago, esse, que que eu faço?

  
  

### 00:26:39

  

**Chinnon Santos:** Eu substituto teu e-mail de ontem ou eu mantenho o de hoje, que é o novo? Qual? É uma versão antiga. É, mas é a nova trata isso de que jeito? Eu acho que a versão nova acumula. Acumula. Então que ele vai colocando a Eles copiaram parte da modelagem do Ah, é isso. Era um problema lá em Aquis que até entra numa num cenário lá que eles fala resolução de conflito, não cria a conta, não volta, perde o lead. Aí então a gente tem que atualizar para essa nova estrutura aí. Mas é uma discussão pra gente ter também ali com o pessoal de com Aurélio, mas com o pessoal de Person também, puxar o pessoal que tá olhando para Person e a gente decidir aqui qual que é a melhor arquitetura. Mas eu tô achando que a solução do do Aurélio, eu não sei se ela funciona tão bem, apesar que ele falou que a ICJ poderia enviar um evento para segment, por exemplo, lá para aquela pessoa falando que ela tá com opt out. E aí lá na CDP eu teria a informação se a pessoa tá com optin ou com com opt também. Então pode ser que resolva na verdade agora para pensar o Optou em fazer assim era três telas, por exemplo, e tem a API de descadraçamento, que são três APIs, uma cadastra e atualiza, se já existir, outra descadastra e outra consulta.

  
  

### 00:28:00

  

**Chinnon Santos:** Aí, por exemplo, o cara ele entrou, esse aqui, por exemplo, é de e-mail. Quando ele recebe o e-mail, tem um linkzinho lá embaixo. Ah, você não quer receber mais, clica aqui para descadastrar. Isso. E-mail não precisaria solicitar, entrar em atendimento nenhum. Pelo e-mail ele vinha, clicava no link, ele ia cair numa tela similar. Esse aqui foi só um esboço porque tem que passar pelo time de design e tudo. Ele cairia numa tela dessa aqui. Na hora que ele confirma ali o descadastramento, a gente chama API de descadastramento, que hoje tava em acquisition, mas vai ficar em person. Acabou. Deu opt out. O usuário solicitou opt out na data tal pelo formulário de descadastramento histórico. Beleza? O mesmo ocorre para SMS. Quando envio o SMS, o cara, ah, eu quero sair, parar. Isso aí acionaria também essa API no inteligência, WhatsApp, ó, não sei o quê. Se você não aceita, clique aqui para descadastrar ou eh não quero receber mais comunicação também atrigaria esse essa API.

  
  

### 00:28:59

  

**Chinnon Santos:** Isso seria o controle de descadastramento. Isso no cenário de Persons ser a fonte da verdade para aquele e-mail tudo. Então essa seria a lógica de descadastramento. Só esse cenário em que essa comunicação não, eu cadastrei um e-mail só no newsletter do blog e tá indo pro MarketCloud. Aí isso é um negócio meio obscuro. Por quê? Porque tem que descadastrar lá. O link é diferente, tem que colocar uma página dessa também pro marketing cloud, né? O Zorro, Zorro também é um CRM. O Zorro a mesma lógica do Marketing Cloud. Tem que criar uma telinha lá, tem que ter esse controle lá. Aí começa a ficar vários pontos. Em algum momento vai chegar para nós, ó, esse cara aqui tá recebendo comunicação. A gente vai olhar em Person, tá? desativado. Vai olhar em marketing cloud, tá desativado. Vai olhar às vezes em Zorro também tá desativado. Ah, não, agora tem na Sierra lá. Aí mais um, né? Então eu acho ruim essa abordagem de tá descentralizado, porque se acredita tem que ficar o tempo inteiro procurando novos sistemas que tá usando e não há uma abordagem assim fala: "Ó, todo mundo usa essa centro dessa informação aqui. Poderia ser perso, só que aí tem a limitação do CPF.

  
  

### 00:30:14

  

**Chinnon Santos:** Porque Person. É, então aí era essa aí a gente tem que ver essa questão. Mas se a gente garante que o que não tá em personitas, hum, tipo assim, o que é blog fica restrita ao universo de lá, eu posso ter duas fontes, porque na verdade eu vou ter a fonte de lá e eu vou ter uma fonte isolada aqui dentro. E meio que hoje com os formulários que são do market cloud, a gente já faz isso, porque quando cria lead a gente manda o evento para segment e vai para braz. Então, tipo, tá no Market Cloud, que é o repositório, mas a o time de CRM só olha pro dado que chega na braz e a segment já tá salvando meio que apartado. É, eu só tenho só tenho uma dúvida, Léo, que aí tem que conferir, que é com o Felipe, com a Dani lá, eh, por causa de MDM. Ten uma dúvida se esse dado ele vai pro MDM. Isso aí, se o contato do se o contato do Mark Cloud acaba entrando no no MDM de alguma maneira. Eh, e aí de repente ali pode ser uma porta de sair um enriquecimento de contato para para CRM com o contato que vem do market clop. Eu acho que não, tá? Porque se eu não me engano, pelo menos na camada gold, eu sempre tenho uma visão única da pessoa, então sempre tem um CPF atrelado.

  
  

### 00:31:46

  

**Chinnon Santos:** Eh, mas acho que é só garantir isso. E eu tenho quase certeza que eu tenho 99% de certeza que não. Então assim, se a gente centraliza em persona, ali, eh, centralizando as opins com solução, a gente de fato isola o que é um cliente que deu um CPF, que é um cliente identificado. Uhum. Vou chamar de lead porque a definição de lead prospect gera uma confusão. Um cliente identificado a gente garante que a gente tem um optim dele centralizado. E um cliente não identificado a gente garante que, na verdade, ele não vai estar em nenhuma base creditas, ele vai est numa base de marketing, que aí é de responsabilidade de marketing. Boa, boa. E aí a gente tem dois cenários que outra diferença é comentaram sobre receber e-mailos transacionais, na minha visão. transacional não deveria barrar. É, aí o transacional ele vai aí ele sai da gestão da Braz e passa pra gestão da customer e eh aonde tá sendo Mas que vai para bra daqui a pouco, né? É, ainda não tá priorizado. Aí até um questionamento como é que tá a galera, eu acho que em algum momento isso vai deveria entrar inclusive porque é um ponto relevante porque é mais é mais um questionamento de custo mesmo, porque a gente conseguiu fazer uma redução grande ali do contrato.

  
  

### 00:33:11

  

**Chinnon Santos:** Não sei se também se tá valendo a pena em questão de custo. Ah, pode ser que não vale a pena. Aí, mas aí depois eu passei as informações ali que a gente tá esperando as atualizações do plan do plan do da CMO, mas aí nesse caso eu entendo que realmente não precisaria olhar pr pra questão de Optoud, porque se o cliente ele saiu da camada de leite e entrou na camada transacional, ele deve receber a comunicação para ter atualização do estado de contrato. Aí seguiria sim, mas é isso. Eu acho que agora pensando aqui nas possíveis caminhos e afins, eu acho que eu não iria muito pra visão do eh do Aurélio, assim, eu iria mais para essa visão de decidir qual é a solução final mesmo pra gente trabalhar. Aí, se a gente entender aqui que, cara, pra gente conseguir resolver isso é um esforço muito grande, um investimento muito grande, aí a gente leva pra discussão. Aí a gente tem a solução do Aurélio, talvez como uma carta na manga. Uhum. Eh, mas eu iria aqui pra discussão só refinamento aqui dessa arquitetura. Você vê se aqui person que a gente faz para desenvolver e e aí tentar priorizar. E mesmo se for em person, como é um tema importante para communication e para acquisition, eh, a gente desenvolve de maneira inerce, assim, sinceramente.

  
  

### 00:34:35

  

**Chinnon Santos:** Cara, vamos fazer um inercarce aqui, pegar conte porque é um ponto que a gente tem que resolver. É outro ponto que também se personar uma vai aumentar bastante a rajada de consult. É, tem parceiro nosso que manda 100.000 Leads. É, já collection já manda rotinas diárias ali de consulto. É, cara, tudo isso tem que colocar assim como requisito pra gente ter a discussão com person assim, cara, volumetria ou em Aquisition, essa esse esse esse esse arrombo já vem, a gente já comporta isso, seria igual uma tabela a mais lá que a gente faria um um um insert, né? E dependendo dos casos, ah, não, esse insert aqui não tá 30 msos, tá? 300, suponhamos, for pesado, a gente ainda bota ele assíncrono, joga numa fila do SQS, o próprio Acquisition, quando tiver sem muita carga, ele consome e vai, porque não é uma uma informação que precisa tá ali. E real time, sabe? Em person a gente vai ter que conversar com o pessoal de Persons também para para saber. Já lá, eu acho que é mais real time e é, não vale dar uma estressada nesse ponto, sim, mas também são pontos simples de contornar, né?

  
  

### 00:35:51

  

**Chinnon Santos:** Não é é é configurar um dúvida também de eu prefiro receber comunicação por e-mail e eu não quero receber comunicação por e-mail. São desejos diferentes, né? Eu prefiro ser comunicado por e-mail. Só quer dizer que se precisar falar com ele e falar por e-mail. У. Isso controle lá em partner, cada parceiro teria lá, pode dar opt em autoact, home act, etc. Aí qualquer lead que for cadastrado para esse parceiro, esse isso já vai defult. Ah, é o primeiro, então vai auto sim. Todos os demais não, entendeu? Todos os outros produtos não. Não é. Aí só mantém o que já tá. É o que que eu faria aqui agora? Eu estressaria esses requisitos. colocaria esses requisitos funcionais e não funcionais, né? Que aí os funcionais é, cara, eu quero conseguir fazer o opt. Eu, bom, estamos assumindo que agora damos o team eh geral, mas eu acho que vale a gente colocar que no futuro isso pode mudar e pode ser um optim por canal, por exemplo, só pra gente garantir que a nossa arquitetura aqui depois a gente não tem que fazer uma grande mudança caso isso aconteça, até por ligou GP, vai saber. Eh, eu preciso conseguir fazer o Opt, né? eh, por canal aí. Aí, Léo, não sei. Tá aqui, você tem que que ver, então mapear esses requisitos, os requisitos de volumetria, esses exemplos que vocês deram assim no AT e tudo mais. E aí as duas propostas de arquitetura, como seria isso dentro do contexto de acquisition ou como seria isso dentro do contexto de de person. E aí a gente levar para discutir com aí puxar a galera lá para discutir, estressar um pouco mais. Tava transcrevendo, né? Ti não tava transcrevendo tudo. Obrigado. Boa. Fechou. É isso aí. Bons avanços, boas discussões. Eu acho que temos um um caminho aqui que a gente já entendeu que não faz sentido, né? o por foi bom então porque pelo menos como decisão dessa reunião é o OPTIN por contato no contexto da Creditas a gente entende que não faz sentido assim que vai ser um optim mais voltado ali para CPF com canais e talvez produtos. Aí a gente a gente vendo fechou pessoal.

  
  

### A transcrição foi encerrada após 00:39:35

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr