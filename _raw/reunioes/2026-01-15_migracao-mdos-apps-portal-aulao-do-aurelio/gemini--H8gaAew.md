# ð Observações  

 15 de jan. de 2026

## Migração MDOs/Apps Portal - Aulão do Aurélio

Convidados [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Dionizio](mailto:rafael.dionizio@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Marlon Rodrigo Serra](mailto:marlon.serra@creditas.com)

Anexos [Migração MDOs/Apps Portal - Aulão do Aurélio](https://www.google.com/calendar/event?eid=N21wdmYyYm4zOWZqZHBmcnE4dnZwN2ViMjcgZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.pl7j46yhvrzl) [Gravação](https://drive.google.com/file/d/1qudIkKgOLUWIexxdoqJE1Rgxps2ba4j3/view?usp=drive_web) 

  

### Resumo

Aurelio Saraiva descreveu a arquitetura do \`backoffice platform\`, que atua como proxy, gerenciando autenticação e permissão para unificar o acesso a aplicações legadas, como os MDOs, que passarão a utilizar o SSO da Creditas a partir do Portal de Operações. Ele detalhou que a migração requer configurações de proxy via arquivos YAML e modificações de código nas aplicações legadas para desativar seus sistemas de autenticação, adaptando-se a um ambiente de transição onde a lógica antiga ainda coexiste. Naionara Ramos De Maceda e Mateus Alcova discutiram o status da migração dos MDOs, e Aurelio Saraiva concordou com Gabriel Mocelin em participar de refinamentos para melhor compreensão do funcionamento da migração.

### Detalhes

  - **Estrutura do Backoffice e Proxy** Aurelio Saraiva descreveu a arquitetura do backoffice, que inclui o \`backoffice platform\` rodando em Node JS e Express, e outra aplicação Node usando Fest File e Monorep ([00:00:00](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.jmcrxehxil88)). Ele explicou que o \`backoffice platform\` atua como um proxy para a outra aplicação e gerencia toda a camada de autenticação e permissão, padronizando a estrutura e sendo cercado pelo Cloudflare e SSO ([00:01:38](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.vkikpzp9laz0)). O \`backoffice platform\` utiliza regras de redirecionamento baseadas no caminho \`/platform\` para direcionar o tráfego para a aplicação Monorep ([00:03:31](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.lqkii48x3rui)).
  - **Migração e Unificação de Aplicações Legadas** O foco da migração é unificar o acesso a aplicações legadas, como os MDOs de auto e home act, que atualmente são aplicações separadas com seus próprios sistemas de login e permissionamento ([00:03:31](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.lqkii48x3rui)). Aurelio Saraiva explicou que o projeto de migração consiste em configurar o proxy dentro do backoffice para essas aplicações, permitindo que sejam utilizadas a partir de um ponto único, o Portal de Operações ([00:06:41](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.kme8ekg71un3)). A meta é que todas as aplicações funcionem na mesma URL e utilizem o SSO da Creditas para autenticação, além de garantir rastreabilidade de log ([00:08:05](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.l6zgeje4huws)).
  - **Configurações de Proxy e Migração de MDOs** As configurações de proxy são feitas através de arquivos YAML, onde se especifica a URL da aplicação, o caminho (PF) de configuração e os backends consumidos ([00:09:20](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.pfr59f5wivjh)). Para migrar uma aplicação, é necessário criar esses arquivos de configuração e realizar testes. Aurelio Saraiva detalhou que, para que as aplicações legadas funcionem no novo ambiente, é preciso fazer modificações no código para desativar os sistemas de autenticação e permissionamento existentes e confiar na autenticação do backoffice ([00:11:06](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.fhit2lbksgaw)) ([00:14:54](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.ozy92t50wdin)).
  - **Exemplos de Ajustes de Código e Descobertas durante a Migração** Para que a aplicação funcione nos ambientes antigo e novo durante a transição, Aurelio Saraiva explicou que criou uma função para identificar se o frontend está rodando dentro do novo backoffice ou na estrutura antiga, ajustando as chamadas para backend e configurações de autenticação conforme necessário ([00:13:47](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.joto2yjhrqd2)). Ele demonstrou que, se estiver rodando via proxy, o sistema deve considerar o usuário como sempre autenticado, e a informação do usuário (current user) é obtida da própria camada do backoffice ([00:14:54](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.ozy92t50wdin)). O processo de descoberta de pontos a serem corrigidos muitas vezes só ocorre após a configuração do proxy e ao navegar na aplicação, como a correção de links absolutos para imagens ou CSS ([00:21:50](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.b09s92l49gpr)).
  - **Status da Migração e Próximos Passos** Naionara Ramos De Maceda confirmou que o modo antigo de autenticação continua válido apenas no endereço antigo durante a transição, com planos de remover os "ifs" do proxy uma vez que toda a operação for tombada ([00:20:31](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.xgrba1nuapsn)). Mateus Alcova questionou o status do MDO que usa Amber, e Aurelio Saraiva esclareceu que ele está parcialmente funcional, mas precisa verificar se o time Autofim ainda o utiliza. O próximo passo é tentar o tombamento do time Autoexpert, que é mais complexo devido ao alto número de pessoas, e depois o time Home ([00:22:54](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.xv9cb15qh3q8)). Aplicações como Service e Greencare ainda não tiveram o código iniciado para migração, exigindo a configuração do proxy e ajustes de código ([00:24:07](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.qe58csdox3rj)).
  - **Suporte e Próximas Reuniões** Gabriel Mocelin solicitou a disponibilidade de Aurelio Saraiva para participar dos refinamentos, pois eles seriam cruciais para entender melhor o funcionamento da migração. Aurelio Saraiva concordou, indicando que o período da manhã do Brasil seria o melhor horário para a participação ([00:25:03](https://docs.google.com/document/d/1vBsR7eamje5ZTK46K51HDOVgRN_tDi2MCR8-H8gaAew/edit?ouid=108913238464406425154#heading=h.ilyni7aw1tp8)).

### Próximas etapas sugeridas

  - Aurelio Saraiva irá verificar se Autofim ainda está usando mdo.com.br para acessar algumas coisas, como parte da migração.
  - Gabriel Mocelin irá incluir Aurelio Saraiva nos refinamentos, preferencialmente pela manhã do Brasil.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=yWokZUBDBd_FR1G-6MLlDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 15 de jan. de 2026

## Migração MDOs/Apps Portal - Aulão do Aurélio - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Beleza? O que que a gente tem aqui? Tá, a gente tem aqui o nosso backoffice. Ops. Ã, backoffice, tá? Eh, esse backoffice não é o backoffice que o pessoal tá mexendo ali, tá? Basicamente ele é ele é tudo, tá? Eh, que que eu quero dizer com isso? Quando o time de autofim eh trabalhou, né, ou que a gente tá trabalhando, a gente tá olhando um outro projeto chamado backofice, tá? Platform, tá? Então aqui dentro que eu tenho aqui eh person, né, autofim, eh sei lá, biometria, tá? Eh eu tenho várias coisas aqui dentro, tá? Então o projeto do backofice platform ele tá dentro do projeto backofice, tá? Isso aqui é uma aplicação Node JS mais express mais eh proxy, tá? Eh, e é o backofice platform aqui dentro, né? Mas é aqui também é outra aplicação, tá? Node, só que aqui é o hã eh fest file,  
**Mateus Alcova:** F.  
   
 

### 00:01:38

   
**Aurelio Saraiva:** né? E mais lá o mono aqui, tá? É o mono aqui. OK. Eh, então isso aqui é uma aplicação, isso aqui é outra aplicação, são duas aplicações reparadas, tá? O ponto é que essa aplicação aqui, ela funciona eh essa aplicação é um proxy, né? Ela tem toda a camada de autenticação aqui dentro, tá? Então ela faz eh toda a autenticação, autenticação e eh também faz a parte de permissão. Então ela meio que padroniza todas essa estrutura aqui, tá? E aí, ao redor disso aqui tudo, tá? A gente tem o cloud flare mais SSO, tá? Então o SSO tá no redor disso aqui todo. Aí eu tenho uma aplicação, né, que é um proxy, né, tá rodando separado. Essa aplicação aqui tem uma configuração lá dentro para fazer proxy para uma outra aplicação que é o o monorep. E aí o que acontece, né? Eh, tem lá no no backoffice, tem backoffice, né, pcreditasio barra e platform. Eh, aqui não, não me deixou fazer o que eu queria.  
   
 

### 00:03:31

   
**Aurelio Saraiva:** Ah, for, agora sim, tem que fazer assim, ó, para dar uma gambiada. Eh, então assim, tem uma a regra no seguinte, olha, tudo que tá dentro de do PF platform, eu vou redirecionar para essa aplicação aqui, que é um outro endereço do Cong, um outro endereço do Netfly, tá? Tá claro até aqui?  
**Naionara Ramos De Maceda:** Sim.  
**Aurelio Saraiva:** Tá OK?  
**Rafael Dionizio:** S.  
**Aurelio Saraiva:** Eh, aí quando a gente tá falando, por exemplo, migração dos MDOs, tá? Eh, a gente tem aqui, tá gente? Ah, MDO de auto, tá? Eu tenho aqui o MDO de home act, tá? Ele acaba sendo eh uma única aplicação, tá? Que é o MDO, tá? Então assim, ele hoje ele é uma úa única aplicação, tá? É como se fosse o monorrep também, só que a questão aqui é que essa aplicação aqui é bem antiga, tá? Isso aqui é eh node js mais várias coisas. Então hoje, tá, esses MDO, esse MDO aqui, ele é uma aplicação à parte hoje que ele que é acessado via.com.br, tá?  
   
 

### 00:05:22

   
**Aurelio Saraiva:** O poncom não lembro agora. Tá? Então tá nesse, configurado nesse endereço aqui. Então cada vez que o consultor acessa, ele acessa esse endereço, ele vai acessar essa aplicação aqui, tá? E essa essa aplicação aqui tem o seu próprio sistema de login, seu próprio sistema de permissionamento, tá? A mesma coisa a gente tem aqui para outras aplicações, tá? Vou pegar aqui é eh servicing, tá? Service, tem outra aplicação, tá? Eh, é outro backoffice. A gente tem eh o admin, que é de benefício, uma aplic uma uma versão antiga, tá? Então, cada uma delas é configurado, tá? E aí aqui dentro do backoffice eu vou eh eu tenho o admin foi migrado já, tá? Então não precisa, foi o primeiro a ser migrado. Eh, eu tenho uma regra específica lá que fala o seguinte: "Olha, toda vez que eu vou pro benefit, tá? Eu vou redirecionar tudo para esse admin." Então, quando eu abrir lá eh a minha aplicação, ela ela vai carregar benefício, só que eu vou utilizar toda a camada de autenticação e segurança do do backoffice, tá?  
   
 

### 00:06:41

   
**Aurelio Saraiva:** Eh, a mesma coisa é o que a gente vai precisar fazer para service, né? E no caso para para MDO, tá? Então nada mais é, tá, esse projeto de migração do que pegar essas aplicações aqui, tá? E configurar proxy dentro do backoffice, né, para que elas sejam utilizadas dentro de um ponto único, tá? E aí tudo isso aqui, tá? Eh, tanto o backofice ali, quando vocês carregam lá, tá? Eh, quando vocês carregam o backoffice, né, que é o portal de operações, tá? No endereço http barra eh credito, né? Home, né? aqui ele vai abrir o portal de operações e dentro do portal de operações, tá? Eh, eu vou ter lá várias caixinhas, né, com o uns botões ali assim, né, cada uma delas ele vai para uma aplicação, tá? Então, quando eu clico, por exemplo, aqui no de benefício, né, ele vai abrir a URL de benefício, né, que é o mesmo aqui do projeto. Quando eu clico aqui, ele vai pro monoporrepo e assim por diante, tá?  
   
 

### 00:08:05

   
**Aurelio Saraiva:** Tranquilo até aqui.  
**Naionara Ramos De Maceda:** Sim.  
**Aurelio Saraiva:** Eh, então, eh, o, o que a gente tá tentando fazer aqui, tá? Eh, é unificar, é garantir que todas essas aplicações que a gente tem apartadas aqui, que cada uma delas tem um endereço próprio, tá? Um endereço próprio, maneira de autenticação própria, elas sejam acessadas tudo de um ponto único, né? Eh, e não é só um link de um botão, tá? Eh, é a ORL em si, tá? Ou seja, porque eu poderia vir aqui criar um link que abre direto o MDO. Aqui o problema é eu faço autenticação aqui, clico no botão, quando eu chego aqui, eu tenho que fazer autenticação novamente. Ou seja, eu não tô eu não tô unificando as aplicações, eu tô apenas quer um atalho, tá? Então, o que a gente quer fazer é realmente unificar essas aplicações, eh, para que elas funcionem na mesma URL. todas elas e que a autenticação dela seja a mesma para todas as aplicações aqui usando o SSO da Creditas, né? Eh, e a gente começa a ter rastreabilidade de log, de tudo que acontece nessas aplicações aqui, tá?  
   
 

### 00:09:20

   
**Aurelio Saraiva:** Eh, então o que e aí que tá eh para configurar isso, tá, gente? Eh, isso é um arquivo de configuração, tá dentro do projeto. Eu vou abrir para vocês verem aqui. Ou, cadê? Eh, Gift Hub. Backofs. Ops, errado. Ó, as configurações de prox, né, elas são arquivos e emons aqui, tá? Então, por exemplo, eu tenho o admin, né, e como eu falei ali, né, cada aplicação, ela tá numa URL específica, ela tem seu próprio deploy, o próprio life cycle, eu digo qual que é o PF que ela tá configurando, né, e também digo quais são o as aplicações de backend, né, que ela que ela consome, né, para renderizar na interface, tá? Então meio que especifico aqui tudo aí o backoffice platform que é o que eu expliquei ali, né, que é uma aplicação nossa, né, aqui que é o o que vai ser padrão. Ela também é uma aplicação separada, ela tá sendo renderizada nessa fazendo deploy no Netfly. Eu mapeio o PF platform, né, e ela tem o único BFF, o único backend aqui especificamente que ela precisa, tá?  
   
 

### 00:11:06

   
**Aurelio Saraiva:** Aqui eu tenho regras de permissionamento de quem pode acessar isso, tá? Então, né, quando a gente precisar fazer uma nova migração, eh, nada mais é do que criar, né, eh, esses arquivos para essas aplicações, né, e fazer os testes, tá? Eh, parece fácil, né?  
**Naionara Ramos De Maceda:** Não.  
**Mateus Alcova:** É o ponto se o ponto  
**Aurelio Saraiva:** Parece parece que é só uma configuração rel,  
**Naionara Ramos De Maceda:** M.  
**Aurelio Saraiva:** né?  
**Rafael Dionizio:** E não é não.  
**Mateus Alcova:** maior eu acho que é autenticação, né, Aurélio? E aí vai direto a instalação direta da do projeto e você ter que mexer diretamente no projeto, né?  
**Aurelio Saraiva:** É, aí aí o o que que acontece, tá? Vem algumas modificações que tem que fazer nos projetos, tá? Para eles funcionarem aqui dentro, tá? Porque cada um deles tem o próprio sistema de de permissionamento. Então ser próprio sistema de autenticação. Se eu quero usar a minha própria autenticação, eu preciso desligar a autenticação desses serviços, tá? E aí eu vou abrir aqui uma hora.  
   
 

### 00:12:18

   
**Aurelio Saraiva:** Eh, nessa página aqui, tá? Ela tá tá lá no no na página do CJ Tours, tá? Quando eu mando esse link para vocês também. Eh, mas tá lá dentro do projeto, tá? Eh, por exemplo, ó, eu peguei uma aplicação aqui, Pat, tá? Que é uma aplicação que foi migrada. O, essa aplicação, ela tava funcionando nesse endereço aqui, midoacreditas.com.br/pf, tá? O novo endereço dela, ela passou a ser essa, esse daqui dentro do da configuração do prox, né, a os grupos de permissões. E aí eh eu coloquei aqui quais são os pers que eu tive que fazer modificações para essa aplicação funcionar, para vocês entenderem o que que precisa ser feito. Deixa eu ver se eu abro alguma delas aqui.  
**Gabriel Mocelin:** É, isso vai ajudar bastante.  
**Aurelio Saraiva:** Hum. Acho que essa aqui é que ele ele podia abrir no mesma na mesma aba aqui. Não consigo não. Não, não tem nenhum atalho para abrir open também não. Ah, pera aí. Deve ter alguma também.  
   
 

### 00:13:47

   
**Aurelio Saraiva:** Não, não, não tem nenhuma opção aqui para mim eu abrir. Vou ter que copiar o link lá mesmo, tá? Eh, bom, aqui eu peguei um exemplo da da de uma alteração que eu tive que fazer, tá? Eh, que que precisa ser feito de alterações? Eh, aqui algumas correções, tem correções de PEF, tá? Para fazer as chamadas de backend, né? Ah, deixa eu ver. Mas essas não são as mais importantes, tá? Aqui eu tenho as mais importantes, tá? Isso aqui são as configurações de da aplicação em si. A primeira coisa, tá? Eh, como a aplicação ela tem que funcionar no ambiente antigo e no ambiente novo ao mesmo tempo durante a transição, né? Para não evitar um deploy big bang e conseguir liberar PRS paraa produção, né? Eh, eu eu acabei tendo que fazer isso aqui, tá? Eh, eu criei uma criei uma função ali que eu consigo identificar se a aplicação frontend tá rodando dentro da da área de backoffice nova ou se ela tá rodando dentro da estrutura antiga.  
   
 

### 00:14:54

   
**Aurelio Saraiva:** Ou seja, se ela tá estudando dentro do backoffice, então eu faço as modificações, tá? Isso durante o a execução da aplicação, tá? E aí é por padrão, esses são os endereços, tá? da aplicação antiga em si, né? Porém, né, se for prox, né, eu preciso mudar pela nova configuração que eu fiz, tá? Aí eu tenho que fazer essas alterações aqui, sabe? Eh, aí também tenho eh coisas relacionado à autenticação, né? Aqui, ó, aqui eu tenho, por exemplo, um método que verifica se a pessoa tá logada, tá? Por padrão, esse aqui ele vai fazer verificar se logar, se existe token, se não existe token, eu vou redirecionar o usuário para ter login e tudo mais. Eh, se eu tô dentro do proxy, né, eu deveria considerar que eu tô sempre logado. Por quê? Porque eu não quero executar executar autenticação aqui. Eu apenas quero que ele confie que ele tá rodando autenticado, tá? Então eu tive que fazer várias pequenas alterações assim ao longo do código, né, para ir convertendo, por exemplo, a a no que eu precisava de comportamento, tá?  
   
 

### 00:16:14

   
**Aurelio Saraiva:** Em alguns casos aqui, por exemplo, eu tive que fazer o current user, né? Eu vou pegar a informação do próprio backofice, né? Que ele tem um, ele expõe o barra 1000 automaticamente, né? com os dados do usuário. Então aí aqui eu tenho, ó, se for o prox, né, eu pego os dados da minha camada. Se não for, ele vai pegar no modelo antigo que a aplicação tá usando via token JWT, né? Então eu tive que fazer várias pequenas alterações aqui, né? Eh, para ajustar esses comportamentos aí, tá? Alguns aqui são testes só, tá? Mas é correção de teste por causa das mudanças que foram feitas, tá? Então assim, basicamente essas alterações que precisam ser feitas aqui, tá? Aí tem outra, gente, deixa eu pegar aqui do MDO. Mor, eh, que não tá lá com PR ainda, tá? Mas eu vou abrir o pé aqui que eu tinha feito. Ah, push. Hum. Tá, tá vendo, ó? Aqui é alguns exemplos também, tá?  
   
 

### 00:17:44

   
**Aurelio Saraiva:** Por exemplo, ó, se eu tenho a camada de autenticação, eu não quero mostrar se for eh se não for prox, né? Ten que fazer algumas alterações aqui na aplicação para ele configurar que eu quero considerar que o usuário tá sempre autenticado, né? eh mudando algumas variáveis de ambiente também, né? Então se tem várias pequenas ajustezinhos que precisam ser feito, tá? Eh, para funcionar, mas eu queria pegar um outro exemplo aqui. Hum. Deixa eu ver se é isso aqui. Ah, tá. É, aqui é um exemplo, tá? Em alguns casos, tá? Eh, as aplicações, algumas aplicações frontend, elas vão precisar ajustar os caminhos, né? eh, corretamente. Por exemplo, aqui ele tá configurado como root, né? E aí é o próprio build constrói um PEF especificamente, né? O problema disso aqui é eu tô trabalhando com proxy, né? Então o PEF que eu tenho aqui não necessariamente é o mesmo PEF que vai executar lá. Então eu preciso ajustar para que os PEFs aqui eles sejam construídos corretamente, né?  
   
 

### 00:19:16

   
**Aurelio Saraiva:** Para carregar às vezes uma imagem, um CSS, né? fazer algumas correções e aí a estrutura ela tem que funcionar tanto para antiga quanto para nova, tá? Aqui nesse caso, né? Eh, eu tive que configurar o barra aqui. Aí é um comportamento do Amber em si, tá? Aí é são magias que tem que descobrir na internet como funciona no Amber, né? Eh, e aí eu tive que configurar aqui, né? Por exemplo, se eh se o target deploy é para backoffice, né? Então eu vou definir o ro URL. E aí ele substitui isso aqui automaticamente por barra MDO, né? Esses barras aqui meio que ele faz isso automaticamente, né? E defini o skip skip autoenticação aqui, tá? Então eu tive que fazer algumas mudanças desse tipo aqui nas aplicações para elas funcionarem, tá? Mas tem vários PRs aqui exemplificando esse esse processo, gente, dúvida assim até  
**Naionara Ramos De Maceda:** Eh,  
**Aurelio Saraiva:** agora  
**Naionara Ramos De Maceda:** no caso, mesmo com o proxy, a a o modo antigo de de autenticar continua válido, continua eh aberto, digamos assim.  
   
 

### 00:20:31

   
**Aurelio Saraiva:** só na só no endereço antigo, no endereço novo, ele não ele não deveria ser nem ser executado. Por isso que eu tenho vários skip ali, né? Ou classificação que eu retorno troll para considerar que ele tá autenticado, né?  
**Naionara Ramos De Maceda:** Entendi. Beleza.  
**Aurelio Saraiva:** Tá? Mas isso é é meio que durante a transição, tá? Enquanto eu tô fazendo o tombamento da operação de uma de uma para outra, uma vez que eu tenho todo mundo já usando backoffice, né? Teoricamente eu posso ir lá fazer um pr e remover todos esses ifs que eu coloquei de procers, né? e deixar o padrão como prox. Já eu posso remover autenticação, posso remover toda a parte que que tem lá de tela de login, qualquer coisa do gênero poderia eu já poderia remover, tá?  
**Naionara Ramos De Maceda:** Beleza, entendi.  
**Aurelio Saraiva:** Sei lá. Acho que é isso, gente. Tem mais. É assim, era um apanhado bem geral, sim. Eu acho que vocês podem dar uma revisada no vídeo, no no nesses documentos aqui, nesses arquivos, né, para ver como é que como avança em si, tá?  
   
 

### 00:21:50

   
**Aurelio Saraiva:** Eh, não é não é tão simples fazer um discover disso aqui.  
**Mateus Alcova:** Yeah.  
**Aurelio Saraiva:** Olha, vou fazer um discover dessa aplicação ali e vou resolver todos os pontos dela no discover, né, no refinamento. É o básico vocês conseguem fazer, né? Mas e vocês só vão descobrir às vezes alguma coisa, se alguma coisa quebrou uma vez que vocês configuraram o Prox, fizeram autenticação, entraram na aplicação na no backoffice, né, e viram lá, por exemplo, a o por que a imagem XPTO tá quebrando? Aí você descobre que a imagem XPTO tava com o link absoluto lá do do negócio, né? E aí vocês vão precisar corrigir para ser relativo, né? e pegar automaticamente, né? E aí meio que vai ter que navegar na aplicação para descobrir esses pontos aí, tá?  
**Mateus Alcova:** Bora,  
**Aurelio Saraiva:** Então tem que navegar bem na aplicação durante no obrox para ir pegando,  
**Mateus Alcova:** entendi.  
**Aurelio Saraiva:** por exemplo, onde que precisa de  
**Mateus Alcova:** Eu,  
**Aurelio Saraiva:** ajustes.  
**Mateus Alcova:** eu vi que você já migrou ali o MDO, então de certa forma que usa o Amber, né?  
   
 

### 00:22:54

   
**Mateus Alcova:** ou ainda falta alguma aplicação lá dentro desse MDO  
**Aurelio Saraiva:** Eh, cara, em parte ele tá funcionando ali já, tá? A ideia era migrar, era tombar fim. Precisar, eu preciso verificar se Autofim tá usando mdo.com.br para acessar algumas coisas ainda, né?  
**Mateus Alcova:** Pronto.  
**Aurelio Saraiva:** Ou se ou se durante a migração do backofice de do se esforç eles migraram 100% de tudo que tava no MDO pro nosso backoffice eh padrão, né? Se eles fizeram isso, tá? Porque eu lembro que eu tinha falado com o Ideeca, ele falou que eh eles tinham intenção de descontinuar, né? Eh, então não sei se se eles fizeram essa migração, tá? Se eles não migraram, então significa que eles estão acessando tanto o backoffice nosso, tá, para fazer algumas coisas por causa da migração no seu esforço e também o MDO. Então o ideal é é fazer o tombamento, né, do time para do auto fim, se ainda tiver usando, né, para usar o backoffice. Então estaria pronto ali. A próxima etapa ali, né, seria tentar tombar o time de autocket, tá?  
   
 

### 00:24:07

   
**Aurelio Saraiva:** Aí teria que navegar. A princípio tá funcionando já, mas ter que dar uma explorada um pouquinho mais, né? colocar talvez um grupo de controle de pessoas, né, para usar, eh, ver se tá funcionando e aí coordenar um monombamento. Autoex é muito mais complexo do que autofim, tá? A quantidade de pessoas que tem lá para fazer o tombamento é alto, então tem que organizar, faziar, ter que não dá para tombar de uma vez só,  
**Mateus Alcova:** же  
**Aurelio Saraiva:** né? É uma operação mais complexa, né? Eh, do MDO. É isso, tá? E aí depois home, tá? É a mesma coisa, tá? Home, como tá usando MDO, né? teoricamente tá ali funcionando já também eu preciso ajustar esses user o tobamento da operação, tá? Isso no caso do MDO. Já no caso de service, Greencare, outras coisas assim, eh, esses daí não foram nem iniciado código ainda, então esse sim tem que codar, tem que ir lá configurar prox, tem que fazer um monte de coisa, tá?  
   
 

### 00:25:03

   
**Aurelio Saraiva:** Aí entra nesses processos que eu comentei aqui de ter que navegar nos códigos e descobrir onde que precisa  
**Gabriel Mocelin:** Eu ia ver contigo,  
**Aurelio Saraiva:** corrigir.  
**Gabriel Mocelin:** Aurélio, se tu tem disponibilidade de participar de um refim a hora que a gente for olhar mais a fundo. Acho que vale o pessoal sim compreender melhor ali como ela tá funcionando e você participar ali. Pode ser que tenha alguma coisa que a gente pode ter pode estar deixando  
**Aurelio Saraiva:** Não. Sim, cara. Pode me botar no no refinhos aí,  
**Gabriel Mocelin:** passar.  
**Aurelio Saraiva:** cara. O ideal que o refinim, se se eu puder o refinim pela manhã, cara, é o melhor horário para eu conseguir participar pela manhã.  
**Gabriel Mocelin:** Com certeza. Fechou.  
**Aurelio Saraiva:** Eh, pela manhã do Brasil. Isso é vocês quiserem.  
**Gabriel Mocelin:** Ah, senão a gente vai trabalhar de madrugada, né? É 4 horas da manhã, todo mundo online, por favor. Segunda-feira, de preferência. Eh, não, fechou. Eh, pessoal, tem mais alguma dúvida? É, vai, vai, vai, vai aparecer,  
**Mateus Alcova:** OK.  
**Gabriel Mocelin:** vai aparecer.  
**Rafael Dionizio:** Só quando começar.  
**Gabriel Mocelin:** Boa. Fechou.  
   
 

### A transcrição foi encerrada após 00:26:20

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr