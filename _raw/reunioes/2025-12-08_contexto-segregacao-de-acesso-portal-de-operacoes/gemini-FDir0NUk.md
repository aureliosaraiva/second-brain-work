# ð Anotações  

 8 de dez. de 2025

## Contexto segregação de acesso Portal de Operações

Convidados [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Dionizio](mailto:rafael.dionizio@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Vinicius Ceschi Fragalli](mailto:vinicius.fragalli@creditas.com) [Sone](mailto:fabio.sonehara@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com)

Anexos [Contexto segregação de acesso Portal de Operações](https://www.google.com/calendar/event?eid=NG5iMmsxMXE5Nm44cTJ2ZTJ2YjBpc3BuNzUgZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.vyhuftmy9wfi) [Gravação](https://drive.google.com/file/d/1V1GO8NQ2GXeX8xjVZFnt1uUkx3DP4wI9/view?usp=drive_web) 

  

### Resumo

A reunião, gravada a pedido de Gabriel Mocelin devido às férias de Aurélio Saraiva e com a ausência de Vinícius, começou com Naionara Ramos De Maceda informando que não havia novidades no PR do Kong, mas Aurélio Saraiva se ofereceu para ajudar na revisão, que ainda necessita da aprovação de Rafael. Aurélio Saraiva detalhou a estrutura do serviço de autorização do *Backoffice platform*, o qual usa o Open Policy Agente e requer a edição dos arquivos *permission* e *roles* para definir as permissões, que são mapeadas a partir dos grupos de e-mail dos usuários no *backoffice*. Discutiram a criação de grupos de e-mail de segurança, responsabilidade do time de AIM, e o processo de *ticket* necessário para tal, com Andre Da Silva Cardoso e Mateus Alcova participando do debate, além do processo de PR dos arquivos de *roles* e *permissions*, que devem ser enviados a Eduardo Costa para aprovação. Por fim, Aurélio Saraiva esclareceu a Mateus Alcova que as permissões devem ser configuradas na rota do *endpoint* no BFF, não na camada de *gate* ou *services*, e confirmou a Andre Da Silva Cardoso que o processo de teste em *staging* é o mesmo da produção.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Status da Reunião e Participação** O grupo iniciou a reunião com a ausência de Vinícius, um desenvolvedor sênior de Autofin, que estava indisposto. Gabriel Mocelin sugeriu gravar a reunião devido à iminente saída de Aurélio Saraiva para férias, visando evitar dificuldades no reagendamento ([00:02:28](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.p50p8q4clfgv)). Mateus Alcova foi solicitado a absorver o máximo de informações possível para repassar à equipe, dada a gravação disponível ([00:03:55](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.juqd0l3wmx3j)).
  - **Atualização do PR do Kong e Suporte do Aurélio** Gabriel Mocelin perguntou a Naionara Ramos De Maceda sobre atualizações no *pull request* (PR) do Kong, mas Naionara Ramos De Maceda indicou que não havia novidades. Gabriel Mocelin questionou se Aurélio Saraiva poderia ajudar com a revisão e Aurélio Saraiva confirmou a possibilidade de auxílio com a revisão. Gabriel Mocelin notou que uma aprovação do Rafael ainda seria necessária para o PR ([00:02:28](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.p50p8q4clfgv)).
  - **Estrutura do Serviço de Autorização** Aurélio Saraiva detalhou o serviço de autorização gerenciado pelo serviço chamado *authorization*, que utiliza a plataforma Open Policy Agente ([00:05:51](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.n69p8vkqc0rr)). Ele explicou que o time não precisa mexer na linguagem de permissão, pois ela já está configurada, e que o projeto é o *Backoffice platform*. Aurélio Saraiva mencionou planos para refatorar a estrutura para separá-la melhor por projeto no futuro, mas que por enquanto ela está centralizada e funcional ([00:05:51](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.n69p8vkqc0rr)).
  - **Definição de Permissões e** ***Roles*** Aurélio Saraiva esclareceu que a definição de permissões requer a edição de dois arquivos no projeto: *permission* e *roles* ([00:05:51](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.n69p8vkqc0rr)). O arquivo de *permission* lista ações a serem controladas, como as de *person* e *consignado*, e inclui um grupo para *autofim* ([00:07:21](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.ojryk57ebjh6)). As *roles* definem as permissões e podem ser criadas em múltiplos grupos, como as *roles* de desenvolvimento para ambientes de *stage* e as *roles* de produção, que são mais separadas por time ([00:08:22](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.l6uahrx547wi)).
  - **Mapeamento de Permissões com Grupos de Usuários** Aurélio Saraiva explicou que, no *backoffice*, as permissões são mapeadas a partir dos grupos de e-mail dos quais o usuário faz parte. Eles consultam os grupos de e-mail de um usuário e o serviço *authorization* retorna todas as permissões que a pessoa possui, incluindo permissões de *autofim* e *person* ([00:09:28](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.c306kk7qy23s)) ([00:12:33](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.knepd4qsj40o)). Aurélio Saraiva também compartilhou um *endpoint* de *debug* para acompanhar e depurar problemas em ambientes de *stage* ([00:11:35](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.pgsrybudcrc2)).
  - **Criação de Grupos de E-mail para Permissões (AIM)** Mateus Alcova e Andre Da Silva Cardoso discutiram a criação de grupos de e-mail, que é responsabilidade do time de AIM ([00:14:25](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.iymdpti3m7o4)). Andre Da Silva Cardoso sugeriu a criação de grupos específicos como "OPS Autofim" ou "formalização" e o uso de sufixos como \`-view\` e \`-edit\` nas permissões para organizar o acesso, embora Aurélio Saraiva tenha alertado que o sistema será reescrito para um novo formato de RBAC mais estruturado ([00:17:36](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.di4172b9gr2s)). Aurélio Saraiva recomendou a adição de um prefixo para *autofim* temporariamente para evitar conflitos de nomes, como *document view*, que já é usado na plataforma *person* ([00:18:35](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.cdkgtc1f43kg)).
  - **Processo de Criação de E-mails de Grupo e Tickets** Para criar grupos de e-mail de segurança, deve ser usado o mesmo sistema de *ticket* de solicitação de acesso, especificando a criação de um e-mail de grupo ([00:19:32](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.6dj34jpyhhhl)). Aurélio Saraiva enfatizou que o *ticket* deve especificar o nome sugerido para o grupo (seguindo o padrão SEC), a descrição detalhada das permissões concedidas, e a lista de todos os usuários a serem incluídos no grupo para evitar múltiplos *tickets* individuais ([00:21:31](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.dlrb3cwhjxg8)). O processo no AIM para criar e listar os grupos pode levar de um a dois dias úteis, necessitando da abertura de um *ticket* interno para o Service Desk ([00:26:57](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.h3wdqjy5iyu0)).
  - **Aprovação de Pull Requests para Roles e Permissions** Andre Da Silva Cardoso perguntou sobre o processo de PR para os arquivos de *roles* e *permissions*. Aurélio Saraiva informou que é necessário notificar e enviar os PRs para Eduardo Costa, que é um aprovador com conhecimento do projeto *autofim* e do funcionamento do serviço de autorização ([00:26:04](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.6954iigxjnpa)).
  - **Uso de Permissões no BFF e no Frontend** Mateus Alcova levantou uma questão sobre como usar as permissões no *Backend for Frontend* (BFF), além do *frontend* ([00:27:54](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.b5magd23ho0x)). Aurélio Saraiva explicou que as permissões são configuradas diretamente na rota do *endpoint* no BFF, e podem conter uma ou mais permissões ([00:28:53](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.cnzpwlombofh)). Ele frisou que a camada de *gate* ou *services* não deve ter controle de permissão; quem gerencia isso é o BFF para evitar conflitos, pois o mesmo *gate* pode ser usado em diferentes contextos ([00:29:34](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.psm3e6t6cq7r)).
  - **Teste de Permissões em Staging** Andre Da Silva Cardoso questionou se o ambiente de *staging* usaria um processo diferente, como a simulação (*mock*), mas Aurélio Saraiva confirmou que o processo é o mesmo da produção ([00:29:34](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.psm3e6t6cq7r)). Ele sugeriu que, para testar adequadamente as permissões em *staging*, a equipe de desenvolvimento deve remover as permissões de *autofim* do grupo padrão de *devs* e criar *roles* específicas usando os grupos do AIM ([00:30:25](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.r3kkr3ybnehc)). Isso permitiria que as permissões fossem validadas de forma restrita, como no ambiente de produção ([00:31:29](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.1m1uil5rrecc)).
  - **Configurações do Serviço Authorization e MDO** Aurélio Saraiva mencionou que as configurações do serviço *authorization* no *Backoffice platform* são replicadas automaticamente para evitar erros de digitação ([00:32:27](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.z9b4opkbp8o5)). Ele também esclareceu que, ao usar o *proxy* do MDO, o time de *autofim* não acessará mais o mdocreditas.com diretamente, e que as permissões no *proxy* foram desativadas para usar o controle de permissão já existente no MDO ([00:34:09](https://docs.google.com/document/d/1Zrj6NeHAV8oxMYxAhqMVuPmuGdhO5CqQLvwFDir0NUk/edit?ouid=108913238464406425154#heading=h.5adm28pmeek)).

### Próximas etapas sugeridas

  - Andre Da Silva Cardoso e Mateus Alcova irão criar um ticket para o time de IM com as sugestões de nomes e-mails de grupo (seguindo o padrão SEC), especificando quais permissões cada grupo terá, incluindo a lista de usuários para serem adicionados no grupo no momento da criação.
  - Andre Da Silva Cardoso e Mateus Alcova irão enviar o PR para Eduardo Costa para aprovação quando for feita a alteração nos arquivos de roles e permissions.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=CYI2fgiAm-GMNQTmgRCWDxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 8 de dez. de 2025

## Contexto segregação de acesso Portal de Operações - Transcrição

### 00:00:00

   
**Andre Da Silva Cardoso:** Sim. Deixa eu ver aqui que dia ele volta. Eu acho que eu tenho essa informação. Só um segundo. Ah, deixa eu bater aqui nos leque que eu sei que eu tenho festa aqui. Hum. Pera aí, pera aí. Não tá no 25 26 e d que volta dia 11, quinta-feira.  
**Gabriel Mocelin:** Ah, boa. No meio da semana.  
**Aurelio Saraiva:** Aí, pessoal, bom dia.  
**Andre Da Silva Cardoso:** Bom dia. Aé. Tudo bem?  
**Gabriel Mocelin:** Bom dia, Arelho ou boa tarde, no caso, né?  
**Mateus Alcova:** Alors  
**Andre Da Silva Cardoso:** É.  
**Gabriel Mocelin:** Eu acho que falta o Vinícius do lado de Altofim, eh, desenvolvedor lá, acho que é o mais sênior ali na saída do do Ridec.  
**Aurelio Saraiva:** Tá todo mundo aqui já.  
**Gabriel Mocelin:** Acho que seria legal ele tá presente.  
**Andre Da Silva Cardoso:** Sim, vou mandar uma mensagem aqui para ele rapidinho.  
**Gabriel Mocelin:** Boa. Acho que a gente começa. Eh, dá para aproveitar o Aurélio. Eh, Nai, teve alguma atualização daquele per do Kong?  
   
 

### 00:02:28

   
**Gabriel Mocelin:** Será que o Aurélio consegue auxiliar de alguma forma?  
**Naionara Ramos De Maceda:** Ainda não. M. Ja.  
**Gabriel Mocelin:** Boa.  
**Aurelio Saraiva:** do revio ali.  
**Gabriel Mocelin:** Acho que o pessoal revisou lá. Ah, na comentou, mas acho que precisa, acho que uma prove do Rafael. Eu até mandei uma mensagem pro Joseph.  
**Aurelio Saraiva:** Ah, é do por do pessoal mesmo, hein.  
**Gabriel Mocelin:** Esse aqui até o Joseph me pediu se a gente conseguiria até acho difícil. Cadê?  
**Andre Da Silva Cardoso:** Rapaz, o Vinícius mandou uma mensagem ainda agora dizendo que ele Não tá muito bem que ele vai começar um pouco mais tarde hoje.  
**Gabriel Mocelin:** Então a gente grava, eu acho. Vai aproveitar porque como o Aurélio vai sair de férias, vai ser difícil um pouco a gente reagendar. Sai na quarta, né?  
**Andre Da Silva Cardoso:** Sem não, sem problema.  
**Gabriel Mocelin:** Boa. Да.  
**Andre Da Silva Cardoso:** É, na semana passada, acho que foi na própria quinta, eu já tive um papo inicial com Aurélio do lado pro lado de de Autofim, mas seria legal alguém que já tá acostumado mais com o desenvolvimento do Altofim acompanhar, né?  
   
 

### 00:03:55

   
**Andre Da Silva Cardoso:** Mas como o Vinícius não tá aqui, vai, Mateus, se você puder pegar o máximo que você puder pra gente passar pra equipe. De qualquer forma, a gente tá gravando, então deve ajudar também.  
**Mateus Alcova:** Ah, não, com certeza. Isso vai ter vai ser até importante pra gente também que tá no CJ TZ aí, eh, crucial aí, com certeza.  
**Andre Da Silva Cardoso:** Show.  
**Mateus Alcova:** Ah.  
**Andre Da Silva Cardoso:** Excelente.  
**Aurelio Saraiva:** Ah, beleza. Só deixa eu tô abrir o negócio aqui já rápido. Pera aí. É só um pouquinho que eu troquei de máquina e aí tá Ah.  
**Andre Da Silva Cardoso:** Cara, aqui tá tranquilo. Agora amanhã foi intenso.  
**Gabriel Mocelin:** Bem tranquilo. estão de defasados.  
**Aurelio Saraiva:** Resol complete do do navegador. bem defazado, mas beleza, vamos lá abrir uma tela aqui. Eh, ó, acho que Mateus, você você sabe como é que mais ou menos como funciona a autorização, né?  
**Gabriel Mocelin:** Ah.  
**Aurelio Saraiva:** Que já mexeu lá no em benefício, né?  
**Mateus Alcova:** Eh, já is já.  
**Aurelio Saraiva:** Ah, tá.  
   
 

### 00:05:51

   
**Mateus Alcova:** Aham.  
**Aurelio Saraiva:** Não, legal. Tá.  
**Gabriel Mocelin:** E se você liberou a permissão no Mac aí para compartilhar, sabia? Isso é f\*\*\*.  
**Mateus Alcova:** Lembra que eu sofri com isso?  
**Gabriel Mocelin:** Aham.  
**Mateus Alcova:** Engraçado.  
**Gabriel Mocelin:** Tem que fechar, vai ter que fechar o navegador.  
**Mateus Alcova:** Valeu, valeu.  
**Gabriel Mocelin:** Ah, o Mac é o o o Mac tem isso de tudo, né?  
**Mateus Alcova:** Tem que iniciar o browser.  
**Gabriel Mocelin:** Tipo, chamada no slack ali no circul para compartilhar a tela, microfone.  
**Mateus Alcova:** É.  
**Gabriel Mocelin:** Aí tem que reiniciar sempre.  
**Aurelio Saraiva:** Voltei. Vamos ver se agora a você vê minha tela, né?  
**Gabriel Mocelin:** Boa. Sim. Ah.  
**Aurelio Saraiva:** Tá. O pulo é o seguinte, o serviço de autorização, tá? As permissões é gerenciada por esse serviço aqui chamado autorization, tá? Eh, ele é inscrito num uma estrutura de específico para isso, tá?  
**Mateus Alcova:** M.  
**Aurelio Saraiva:** É uma plataforma pronta já chamada Open Policy Agente, tá? E basicamente eh não precisa entrar muito em detalhe, né?  
   
 

### 00:07:21

   
**Aurelio Saraiva:** Mas ele tem uma linguagem própria aqui, né? Para fazer a as configurações de de permissão, tá? A linguagem em si, ela tá pronta já. Então, assim, o time não precisa fazer nada, tá? Eu já configurei a elas em si e meio que deixei eh dois arquivos aqui preparados, né, para pro pessoal conseguir trabalhar, tá? Um arquivo Jason, né? Jason não, para facilitar. Então o projeto é esse aqui, tá? Backoffice platform, ele é compartilhado. Eh, muito provavelmente no ano que vem eu devo refartorar isso aqui para separar melhor isso aqui por projeto, por todo, né? Porque vai começar a ficar grande, tá? Mas por enquanto tá OK, tá? Não é um problema ainda. Então assim, para definir as permissões, né, só eh precisa mexer em dois arquivos aqui dentro do projeto, tá? Um é o permission e outra é roles, tá? Permission nada mais é do que cadastrar as permissões, né, de as ações, né, que a gente quer controlar, tá?  
   
 

### 00:08:22

   
**Aurelio Saraiva:** Então eu tenho aqui permissões aqui de eh de person, permissões aqui de consignado que foram que sendo criadas, né? E eu tenho um grupo aqui de permissões de autofim, tá? Então, basicamente aqui é é dar o nome para pra permissão, uma qui, né? Essa aqui é importante porque essa aqui é o que vai ser utilizado no frontend, tanto no BFF para referenciar se a pessoa tem permissão ou não. Então se fe a string for diferente entre dois serviços, né, vai dar como se não tivesse permissão. Então é importante verificar typos aí, né, eh na hora de descrever a as que tá e a descrição do que que ela deveria fazer, tá? O que que essa permissão dá acesso, tá?  
**Apresentação de Aurelio Saraiva:** Tro  
**Aurelio Saraiva:** Ela dá acesso à edição de dados. de dados sensíveis, aprovar crédito ou sei lá, qualquer coisa do gênero, tá? Então aqui é uma lista só de de referência, tá? Eh, porém a as roles são definidas nos arquivos de rollers, tá? E aí, tá? Aqui dentro dá para criar quantas rollers tu quiser, tá?  
   
 

### 00:09:28

   
**Aurelio Saraiva:** Aqui, por exemplo, eh, tem uma roll de desenvolvimento, tá? Em si. Essa rolles aqui, ela serve só para ambiente de stage, basicamente, tá? para de desenvolvimento. E basicamente tem todas as permissões que estão lá no arquivo, né, porque o time precisa desenvolver, né, e fazer tudo mais, né, fazer os testes aí, né? Então, meio que eh é quase um de eh todas as permissões que estão no arquivo, estão aqui também, tá? Isso no desenvolvimento. Eh, aqui rolo da plataforma de person, tá? Aqui é que esteja também, né? Aí eu tenho um grupo aqui, tá, de roles que são de de produção, tá? A de produção já é um pouquinho mais separada aqui já, tá? No caso, eh, beleza, se for o time de Proditec, tá? Essa aqui é uma roll de person, tá? Se for um time de Prodtec e todo mundo que tiver no grupo e product, tá? Vai liberar acesso pro plataforma de perso, tá? Aí eu tenho outras rolles, né, que são mais restritivas, tá?  
   
 

### 00:10:36

   
**Aurelio Saraiva:** Aqui eu tenho uma uma ro que é pro time de de risco, tá? Da operação, onde Deixa eu ver, autoriza a operação acessar peça em profissão. OK. Isso aqui eh é uma eh permite com que, por exemplo, o time de CX ou time de formalização, tá? Nesse caso aqui, eh, tem fraude de risco e eh formalização, tá? Mas eu não precisaria disso aqui, tá? Porque a gente já tem um grupo de permissão específico aqui, tá? Aqui foi colocado só no momento de transição. Eh, esse grupo de pessoa aqui, ou seja, todo mundo que tiver esse grupo de e-mail, tá? Vai ter essas permissões aqui, tá?  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** Aí eu tenho uma permissão mais restritiva e aí, né, eu começo a ter mais permissões, né? Autoriza o time de operação a acessar apenas para produção. Beleza? Aí aqui eu tenho recursos que são mais restritivos, tá? Aqui eu permito acessar dados de biometria, né?  
   
 

### 00:11:35

   
**Aurelio Saraiva:** Por exemplo, eh eu posso abrir um documento, tá? Diferente do de baixo, tá? O de baixo eu posso ver os arquivos, mas eu não consigo ver o documento, tá? Eh, e também eu não posso ver biometria, tá? Essa separação aqui é geralmente e é o time de CX, né? O que que eles podem fazer, né? E o que que o time de formalização pode se fazer, tá? Aí aqui meio que tá definido em dois grupos diferentes, tá? Então eu tenho backofice person restrito, ou seja, né? Um acesso mais restrito para ficar claro ali assim pro time de AMim também, né? e backofon aí formações mais mais light, né? Ou seja, deixa as pessoas consumirem e leitura, tá? Aqui eu tenho outras permissões, né? Por exemplo, mais restritivo ainda. Então, ou seja, né? Só quem tá nesse grupo aqui, só quem pode acessar essa esse essa permissão de troublhooot de do alf, é só quem tá nesse grupo aqui, tá?  
   
 

### 00:12:33

   
**Aurelio Saraiva:** Então, meio que eu vou fazendo, tá? Essas composições aqui de rollers, tá? Não vou entrar em todas elas, tá? Mas era mais pegar essa essa ideia aí, tá? Eh, e aí o que que acontece, tá? Quando todo usuário quando logra acreditas e lo vias, a gente sabe uma lista de todos os grupos que a pessoa tá. Eu vou abrir um aqui para vocês verem aqui. Упс. Ó, aqui tô no backofice de pressa, tá? Cal você passe nela o portal de operações. Então ambiente esteja aqui, tá? Eh, que que acontece, tá? Existe um end point, tá? Que só existe emite de stage, eu vou passar para vocês já, que é esse aqui, tá? Deixa eu mandar aqui no chat para vocês. É o de debug, só para vocês acompanharem, só para debugarem qualquer coisa do gêno quando der algum problema, tá? Se precisar. Eh, aqui é a informação do meu usuário, tá?  
   
 

### 00:14:25

   
**Aurelio Saraiva:** Então aqui eu tenho o meu usuário, a minha sessão de cook, tá? E eu tenho todos os grupos que eu faço parte aqui, tá? Então é esse que é o que acontece lá na nas rolas, tá? a gente olha para esses grupos aqui, quem tá inserido nesses grupos tem as permissões. Aí quando a gente faz, a gente manda todos esses grupos lá pro por autorization, né? E ele vai retornar à lista de todas as permissões que aquela pessoa tem. Não é só permissão de autofim, tá? Se a pessoa tiver permissão de person ou de outras coisas, vai retornar tudo, tá? Então meio que retorna todas as permissões da pessoa, tá? E aí, se eu não me engano, deixa eu ver, permission, deixa eu ver se não. Como é que era? Pera aí que eu pera aí que eu tenho um head point aqui que dá para retornar todas as permissões, tá? Ah, tá. Até tem, mas pera aí, não vai funcionar do jeito que eu imaginei. Deixa eu ver.  
   
 

### 00:15:53

   
**Aurelio Saraiva:** Backofice platforms. Se tiverem dúvida aí, pode perguntando, tá gente? Que eu tô tô abrindo aqui rapidinho.  
**Andre Da Silva Cardoso:** Boas.  
**Aurelio Saraiva:** Ah, tá. Oh s\*\*\*. Isso que acontece quando a gente faz live das coisas em produção.  
**Mateus Alcova:** É, cara, velho, uma dúvida que eu tenho, o time de IM, ele é o responsável por criar o nome do grupo, né, de e-mail, né, ou ou a gente deve passar o nome para eles, tipo, eles que criam  
**Aurelio Saraiva:** Isso. Só o nome do grupo.  
**Mateus Alcova:** o nome de acordo com a definição de rules, né? Então, o que que seria ideal, imaginando assim, no caso de Autofim, que que seria ideal um plano pra gente levar eh informações para pro pessoal de AIM, assim, que que você acha que seria ideal?  
**Andre Da Silva Cardoso:** Isso.  
**Mateus Alcova:** Eh, uma relação de pô, consultor operador X, eh, pode ver os slide antes da tela.  
**Andre Da Silva Cardoso:** Ja.  
**Aurelio Saraiva:** Vai.  
**Andre Da Silva Cardoso:** O que eu acho, vou falar antes do Aurélio e o Auréli corrige se para para se o que eu entendi tá correto.  
   
 

### 00:17:36

   
**Aurelio Saraiva:** Yes.  
**Mateus Alcova:** Isso. Bora, André.  
**Andre Da Silva Cardoso:** A gente provavelmente vai criar um grupo do mesmo jeito que tem naquele rows ali.  
**Mateus Alcova:** Yeah.  
**Andre Da Silva Cardoso:** A gente vai criar um grupo @acreditas.com e dentro desse grupo vão estar todos os e-mails da lista de OPS. Então a gente vai ter tipo OPS Autofim ou OPS portal de operações ou ops alguma coisa @creditas e formalização @credita alguma a mesma coisa só que para formalização com os e-mails específicos e aí naqueles arquivos de roles e permissions, a gente vai usar o esse identificador para dar os roles e permission. E eu tava adicionando aqui também esse essa melhor prática aqui da gente colocar traço view e traço edit nas permissões, que aí a gente consegue usa as mesmas permissões só com traço views e traço edit. É isso, Aurélio?  
**Aurelio Saraiva:** É, eu queria essa começou daquele jeito ali, tá? Mas não se apega muito esse detalhe, não, tá?  
**Andre Da Silva Cardoso:** Não, mas eu acho, eu acho bom.  
**Aurelio Saraiva:** Porque a gente vai a gente vai é a gente vai reescrever, tá?  
**Andre Da Silva Cardoso:** Eu acho que fica tudo. Ah, então tudo bem, mas ainda assim tudo bem, mas eu acho que no primeiro  
   
 

### 00:18:35

   
**Aurelio Saraiva:** A gente vai reescrever eh vai ter um novo formato de RBC ali, mais estruturado ali, tá?  
**Mateus Alcova:** É, eu pensei nisso. Acho que é, eu pensei nisso.  
**Aurelio Saraiva:** É, por enquanto assim, não vale não vale a pena muito o reflexor, não.  
**Mateus Alcova:** Aelha, por hora, você acha válido colocar outro fim no início pelo menos para diferenciar uma, deixar uma aqui mais única para outro fim, tipo auto fim, ifen e tal,  
**Aurelio Saraiva:** A gente vai esturar um um novo padrão ali, tá, de estrutura e aí vai ter que voltar a mexer novamente, tá? É, eh, eh, pode, pode até ser, tá? Eu, eu talvez colocaria, tá?  
**Mateus Alcova:** tá? Tá.  
**Aurelio Saraiva:** Eh, acho que assim, não que vai dar problema agora, tá?  
**Mateus Alcova:** M.  
**Aurelio Saraiva:** Mas, por exemplo, quem tá criando novas permissões ali, eh, não vai lembrar, por exemplo, de olhar todo o arquivo. Então, eu posso eu posso acabar querendo uma permissão que não é de alto fim, chamado, por exemplo, document. Sabe lá na porque ah uma permissão só para vis cara, mas eu já tenho a permissão de document view.  
   
 

### 00:19:32

   
**Aurelio Saraiva:** Então docum vi tá sendo usada onde? Lá no na plataforma de persa.  
**Andre Da Silva Cardoso:** Perfeito.  
**Aurelio Saraiva:** Sabe por quê? Porque a gente não criou estrutura de RBC ainda, que é as aplicações, módulo, né? E por isso que eu tô dizendo que a gente vai refazer isso aí, tá?  
**Andre Da Silva Cardoso:** É tipo um tipo um name space específico para cada um.  
**Mateus Alcova:** Да.  
**Aurelio Saraiva:** Então, por por nome espécie para evitar conflito de nome, tá? Então, por enquanto a a lista ali é pequena, tá?  
**Andre Da Silva Cardoso:** Boa. Что?  
**Aurelio Saraiva:** Então, por isso não dá problema, mas vai tentar crescer e vai dar problema. Eh, mas assim, eu colocaria só um prefixo, tá? Inicialmente e depois eh a gente vai estruturar melhor isso, tá? Aí, tá, para vocês criarem aqueles e-mails lá, tá? Aqueles e-mails de SEC eh backofice, tá? vocês vão usar esse eh esse ticket aqui, que é o mesmo de pedir acesso, tá? Que todo mundo já usa.  
   
 

### 00:20:27

   
**Aurelio Saraiva:** Eh, e aí vocês vão aqui na e-mail, tá? Vai ter uma opção aqui, eh, criar um novo e-mail. A gente vai criar um e-mail de grupo, e-mail genérico. Não faço ideia do que significa e-mail de usuário, criação de usuário. Ah, e criação de usuário genérico é tipo, é um meio que eu preciso acessar por alguma razão, tipo consultor @acredditas, né? E e eu preciso receber o os e-mails, né? E configurar, por exemplo, numa plataforma, tá? Tá o seu grupo, tá? Então aqui, tá? Eh, vocês vão sugerir já o nome do do grupo, tá? Vocês podem sugerir só um só. Eu sei que vocês vão criar uns dois, três ali, talvez, tá? Mas pode colocar um deles só aqui, tá? Só informações básicas aqui mesmo, só para poder avançar, tá?  
**Andre Da Silva Cardoso:** Mhm.  
**Aurelio Saraiva:** Mas é assim, o mais importante é vocês especificarem aqui no aqui no processo, tá? Eh, deixa eu ver.  
   
 

### 00:21:31

   
**Aurelio Saraiva:** E-mail sec, né? Vocês vão especificar aqui, tá? Sec. Deixa eu ver. Autofim. Eh, sei lá, leitura. Botar só alto f aí. Descrição, né? Eu acho que é importante o que vai, o que vai dar acesso, tá? Tem que especificar para pro time de AM ter ciência. Cara, olha só, isso aqui vai dar acesso. Blá blá blá blá blá bl bá. aprovadores, quem vai aprovar? Ou seja, né, uma vez que alguém abre um ticket aqui, né, quem que deveria autorizar aqui a minha sugestão, se tiver alguém da liderança a liderança de negócio para colocar para aprovar, já coloca, mas no começo, durante o rollout, eu recomendo colocar alguém de negócio e colocar alguém, alguma liderança técnica ou de eh ou de produto, tá? Por quê? Porque às vezes alguém pode ficar parado ali sem aprovação pelo menos do rollout, né? Porque a a liderança de negócio não está não tá acostumada ainda aprovar e fica meio travado, tá?  
   
 

### 00:22:42

   
**Aurelio Saraiva:** Então a gente vai lá e libera eh e-mails, tá? Eh, é importante colocar aqui, né, e-mail a B, né, C, blá blá blá, né?  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** Ou seja, quando o I criar esse grupo, ó, eu preciso que todos esses usuários já estejam dentro desse desse grupo, tá? Se é o que que eu comentei com você, né, André? Ou seja, criar o grupo com todas as pessoas que eu preciso já. Para quê? Para evitar que cada pessoa abra um ticket, né? Vamos supor, abrir 20 ticket pro time de AM, gente, 20 tickets pro time de AM colocar um a um pessoa. Não, é mais fácil ele colocar isso já no momento que ele tô criando grupo já. quem são as permissões para cada grupo, tá? Então, especifica aqui isso, isso também no ticket, tá? Eh, e aí depois quem tava de férias ou não conseguiu, beleza, eh, abre o ticket normalmente pro time de Aim, tá? O que mais vai precisar aqui, tá?  
   
 

### 00:23:41

   
**Aurelio Saraiva:** Eh, eh, deixa eu ver. Eh, descrição, é, sei lá, descrição para pedir acesso, sei lá. Tá aqui. Vai ser por que que isso aqui? Tá. Eh, o time de Aim vai perguntar, tá, gente? Ah, deixa eu ver aqui. Backoffice, tá? Ele vai ele vai perguntar como que isso aqui deveria aparecer, tá? Então assim, o cada e-mail vai aparecer aqui paraa pessoa selecionar, tá? Então ele vai perguntar o que que deveria aqui, tá? Vamos supor, vou pegar o que já tem aqui, tá? Auto fim, né? Traço, sei lá, eh, ficha do cliente, sei lá, que vai ser, por exemplo, aqui, né? Aí, visualização, tá? Aí, se tiver outro ali, a gente vai colocar, beleza, autofim, ficha do cliente, sei lá, formalização, não sei, coisas assim, a gente vai meio que depende como é que vocês vão criar as roles, tá? Isso depende de vocês, tá?  
   
 

### 00:24:52

   
**Aurelio Saraiva:** Então, meio que sugestão, eh, acho que dos ticket é isso, tá?  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** E aí? T. É, eu acho que é isso, tá? E aí, beleza, tá? Vocês podem fazer um único ticket com tudo, tá? Então, cri um ticket aqui com tudo de uma vez só, tá? Não precisa abrir um ticket para cada grupo, não, tá? Eh, bom, abertura de ticket. É isso, tá? Não tem muito segredo. Quem dá sugestão do nome aqui é vocês, tá? O nome eh segue como sec, tá? Então, a Dani eh, SEC backoffice, na verdade, a Dani lá, pessoal de AM já estão instruído já nesse tipo de de operações, tá? Então, daqui para cá vocês decidem o nome, daqui para cá é padrão do time de SEC, tá? Eh, que mais, gente? Deixa eu ver até aqui. Tá OK. Tá, mudou, André.  
**Andre Da Silva Cardoso:** Eh, perdão.  
   
 

### 00:26:04

   
**Andre Da Silva Cardoso:** Eh, quando a gente pedir o PR lá no arquivo de rows e permissions, a gente solicita onde? Ou não precisa em nenhum canal específico avisar, sem problema.  
**Aurelio Saraiva:** Eh, cara, precisa avisar, tá? Eh, quem tem permissão lá no naquele naquele projeto é só os principal, tá? Por enquanto. Eh, minha sugestão é mando o PR pro Edu, tá? Eu vou deixar o Edu avisado, tá?  
**Andre Da Silva Cardoso:** Eu não conheço todo mundo, desculpa.  
**Aurelio Saraiva:** Como o Edu já tá próximo de Alto fim, ele já tá sabendo o projeto, tudo mais. Eu eu vou deixar ele avisá-lo já para ele aprovar os PR para vocês aqui, tá?  
**Andre Da Silva Cardoso:** Qual o Edu? Só para eu Eduardo Costa.  
**Aurelio Saraiva:** Eh, o Eduardo Costa.  
**Andre Da Silva Cardoso:** Ah, agora o E conheço. O Eduardo Costa conheço. Perfeito.  
**Aurelio Saraiva:** Isso.  
**Andre Da Silva Cardoso:** Maravilha.  
**Aurelio Saraiva:** Tá bom. Então, aí ele vai aprovar os PR que precisar ali, tá?  
**Andre Da Silva Cardoso:** ou se tiver cancelar e falar: "Não, cara, isso aqui não tá maneiro não, mas pelo menos a gente saber para onde a gente confirma".  
   
 

### 00:26:57

   
**Aurelio Saraiva:** Isso é, é isso. Ele, ele tá por dentro, ele sabe como é que funciona autorization também, tá?  
**Andre Da Silva Cardoso:** Maravilha.  
**Aurelio Saraiva:** Então se qualquer dúvida pode pingar nele também, tá?  
**Andre Da Silva Cardoso:** Perfeito. Tá, eu provavelmente, desculpa te pular, Mateus, eh, eu provavelmente eu vou conversar com o Sony hoje na daily e de repente a gente já abre essa solicitação visualmente na parte de criação de e-mail hoje ou no mais tardar amanhã. E aí a gente passa pro outro lado de desenvolvimento, a gente já cria essa essa infraestrutura de de a lógica para já implementar já com uma estrutura já definida, entendeu?  
**Aurelio Saraiva:** Isso. Eh, é importante abrir, tá? Porque eh depende da depend, tá? Pode às vezes demorar um ou dois dias úteis aí, tá?  
**Andre Da Silva Cardoso:** Exatamente.  
**Aurelio Saraiva:** para eles finalizarem todo o processo, tá?  
**Andre Da Silva Cardoso:** Mais um motivo.  
**Aurelio Saraiva:** Porque assim, eh, tem uma parte que eles precisam de eh mandar, eles precisam abrir um ticket internamente deles pro time de service desk, tá?  
**Andre Da Silva Cardoso:** Entendi.  
**Aurelio Saraiva:** Para quê?  
   
 

### 00:27:54

   
**Aurelio Saraiva:** Para poder inserir o bele. Eles vão criar o grupo de e-mail, tá? Vão definir tudo ali, mas para ele aparecer aqui, eles abrem um ticket pro time do service para listar aqui dentro, tá?  
**Andre Da Silva Cardoso:** Uhum.  
**Aurelio Saraiva:** Então não vai ficar 100% completo eh se precisar disso aí, tá? Importante já abrir o ticket e tudo mais, tá?  
**Andre Da Silva Cardoso:** Так.  
**Apresentação de Aurelio Saraiva:** O sea,  
**Aurelio Saraiva:** Eh, fala aí, Mateus.  
**Mateus Alcova:** Boa, cara. É, eu queria puxar um outro assunto, Aurélio. É entre usar as permissions e rules ali no lado do FR, as permissions, mais especificamente no lado do front, super OK. Eu vi os componentes lá que você criou, Permission Guard e tudo mais, mas a minha dúvida é, e no BFF, cara, eu ainda não vi uma como utilizar lá dentro, sabe? E aparentemente a gente vai ter soluções que o BFF não vai retornar algo pro fronte de acordo com usuário também, sabe? Eh, tá.  
**Aurelio Saraiva:** Tem, tem sim. Tá. Eh, aqui, ó.  
   
 

### 00:28:53

   
**Aurelio Saraiva:** Vou pegar. Ops, cadê minha tela? Perdi.  
**Mateus Alcova:** Ah, acho que eu já vi. É direto na rota, né?  
**Aurelio Saraiva:** Isso. Direto na rota, né? Aí eu quando tô conferindo a rota aqui, ó, já tô falando qual que é qual que é a permissão que aquela rota tá definindo, tá?  
**Mateus Alcova:** Ah, eu já tenho a permission. Aham. Putz, faz sentido.  
**Andre Da Silva Cardoso:** Ja.  
**Mateus Alcova:** Esqueci disso.  
**Aurelio Saraiva:** Tá.  
**Mateus Alcova:** É. E se eu quiser, pô, legal.  
**Aurelio Saraiva:** E aí pode ter é pode ter mais de uma permissão aqui, pode ter uma ou duas, tá? Não é uma, uma só, tá? Pode ser uma rea, ou um item aqui, né?  
**Mateus Alcova:** Eh, eu acho que isso já supre a necessidade de dentro de um de uma camada de gate, um service, né?  
**Aurelio Saraiva:** Tá. Então, como assim?  
**Mateus Alcova:** Acho.  
**Aurelio Saraiva:** Não, isso aqui é o retorno do point.  
   
 

### 00:29:34

   
**Mateus Alcova:** Ah, por exemplo, ah, acho que já supre, sim, porque aí é o retorno do end point, né? Eu tava pensando, é, é, tá beleza.  
**Aurelio Saraiva:** É, então assim, o o service, tá, os gators ali, tá, eles não deveriam ter controle de permissão, tá? Tá. Eles, cara, eu mandei executar, executa, tá?  
**Mateus Alcova:** Tá bom. Perfeito.  
**Aurelio Saraiva:** quem deveria gerenciar o que pode, o que não pode ser enviado ou no caso o BFF aqui, tá? Até porque eu posso usar o mesmo gate, às vezes o mesmo coisa em contexto diferente, onde eu preciso lidar de forma diferente, tá?  
**Mateus Alcova:** Beleza.  
**Aurelio Saraiva:** E se eu colocar uma camada de permissão ali, eu eu vou gerar uns conflitos aí, tá?  
**Andre Da Silva Cardoso:** Pô, cara, a minha dúvida é super simples e peço desculpa se for besteira.  
**Aurelio Saraiva:** Tá.  
**Andre Da Silva Cardoso:** É, como é que a gente consegue? É, é, tem algum processo diferente para staging ou staging? A gente vai mocar tudo, tá?  
**Aurelio Saraiva:** Eh, não esteja o mesmo processo, tá?  
   
 

### 00:30:25

   
**Aurelio Saraiva:** Uma vez que vocês cadastraram lá o autorization, tá? Ele vai, quem tiver no grupo de permissão, ele vai liberar as permissões como qualquer outro, tá? Um ponto, o ponto importante ali, tá? Ah, deixa eu abrir de volta aqui, ó.  
**Mateus Alcova:** Ótima pergunta, André. E eu tenho até uma dúvida também em seguida. Eu acho que a que vai mostrar agora.  
**Aurelio Saraiva:** Tá.  
**Mateus Alcova:** Acho que é isso.  
**Aurelio Saraiva:** Eh, deixa, deixa eu só colocar porque assim para funcionar em funcionar em stage, tá, André? Eh, e garantir que garantir que a gente não tá eh eh gerando problema, tá?  
**Andre Da Silva Cardoso:** Sei lá, tinha um grupo ali.  
**Aurelio Saraiva:** Se vocês pegarem pro time deve, tá? Se vocês pegarem todas as permissões e colocarem aqui nesse grupo, tá? Ou seja, todo mundo vai ter permissão e vocês não vão conseguir testar se aprovou ou não aprovou, tá? Então, eh, uma sugestão aqui é vocês removerem as permissões de autofim daqui, tá? E aí, né, criar uma roles aqui especificamente para alto fim, tá?  
   
 

### 00:31:29

   
**Aurelio Saraiva:** Usando aqueles grupos que o time de Aim criou, tá?  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** E aí sim, tá? Aí mesmo sendo dev, ele vai acessar dentro do do que precisa, tá? Então você pode, por exemplo, ah, eu tenho quatro dev no time, né? Dois vocês vão colocar no grupo que dá acesso à leitura, dois vocês vão colocar no time de que faz acesso à formalização. Mas vocês vão criar rolos aqui e aí vocês conseguem validar isso em stage tranquilamente, tá?  
**Andre Da Silva Cardoso:** Boa.  
**Aurelio Saraiva:** Tá. Então depende depende da estratégia como vocês organizarem aqui, tá? Essa estratégia aqui ela é boa pro time de dev no começo, depois de um tempo, mas quando eu quero testar as permissões, ela ela é bem bosta, tá?  
**Andre Da Silva Cardoso:** Perfeito.  
**Aurelio Saraiva:** Mas não é mocado não, tá? mocado é só no ambiente de déf.  
**Andre Da Silva Cardoso:** Não, não, não. Tranquilíssimo. M.  
**Aurelio Saraiva:** Eh, deixa eu voltar voltar aqui, tá? Aí aquelas permissões lá, tá?  
   
 

### 00:32:27

   
**Aurelio Saraiva:** Ô, Mateus, elas estão aqui dentro da autoriz, tá? Tem as config, tá?  
**Mateus Alcova:** Aham.  
**Aurelio Saraiva:** Eh, isso aqui mais para frente eu não mexi ainda, mas é a ideia é que a gente gera esse arquivo automaticamente, tá? A partir de lá, tá?  
**Mateus Alcova:** Hum. Legal.  
**Andre Da Silva Cardoso:** Ja.  
**Mateus Alcova:** Partir de repositório.  
**Aurelio Saraiva:** Então é a partir tudo que eu cadastrar lá no autorization replicar automaticamente aqui, tá?  
**Andre Da Silva Cardoso:** Угуm.  
**Aurelio Saraiva:** Até para não ter erro de type, essas coisas assim, sabe?  
**Mateus Alcova:** Legal. M.  
**Aurelio Saraiva:** E e tem que cadastrar manualmente, tá? Então tá aqui, tá vendo as permissões, ó do do time, né? Tá vendo, ó? Os nomes são genéricos, ó. Aí eu tenho aqui, ó, lá em Cenar contract, né?  
**Mateus Alcova:** Sim.  
**Aurelio Saraiva:** Eu tenho contract send, sabe? Não tem nada a ver uma ca com a outra, mas é tipo, os nomes começam já a querer se chocar, tá vendo?  
   
 

### 00:33:14

   
**Andre Da Silva Cardoso:** S  
**Aurelio Saraiva:** Então assim, não é o problema agora, tá? A gente vai refazer isso aqui, seja, ninguém vai criar uma lista de permissões aqui para gigante, né? Mas eh virando o ano aí eu já vou colocar um RB aqui com estrutura de módulos para separar melhor isso, tá? Ó, e aí eu preciso aqui, ó, das constantes, tá? As constantes é meio que pra gente poder facilitar, tá? e eu evitar ter que propagar essa string aqui por todo o código, tá? Porque aí na hora que eu precisar fazer manutenção, cara, aí eu não consigo fazer manutenção nisso aqui, né? Eu não sei onde tá as permissões, tá?  
**Apresentação de Aurelio Saraiva:** Ora  
**Mateus Alcova:** Ja boa.  
**Aurelio Saraiva:** E aqui assim, é só um arquivo de depar mesmo, tá? Não tem nada de de especial nesse arquivo, até só um em um.  
**Andre Da Silva Cardoso:** Eu acho que também não tem mais não.  
**Aurelio Saraiva:** Eh, acho que é isso, gente. Não tem mais nada de falar de autorization, não.  
**Mateus Alcova:** É, acho que está claro agora.  
**Andre Da Silva Cardoso:** Mateus, você tá 100%.  
   
 

### 00:34:09

   
**Aurelio Saraiva:** Ah, deixa eu só deixa eu verificar o negócio aqui. Beleza. Backofice aqui tá OK, mas eh tem o proxy do MDO, tá? Deixa eu ver o que que tá configurado aqui no prox de Ah, tá, tá, não tem nenhuma permissão configurada aqui, tá? OK. Eh, o que que é isso aqui, tá? Eh, é que quando o time de alto fim vou começar a usar, eles não vão mais acessar o mdocreditas.com, tá? Eles vão acessar tudo dentro do proxy já porque já tá lá dentro, tá? Eh, aí eu ia falar que tinha precisava de permissões aqui também, mas não, aqui eu deixei sem permissões, tá? Mas eh eh porque a gente vai usar o mesmo usuário que já tá cadastrado no MDO. Então lá já tem um controle de permissão, né? Só para não confundir. Aí eu deixei o mesmo lá, tá? Não, acho que é isso. Não tem mais nada aqui. É, acho que eu falei tudo, gente. Ele ele é bem simples, tá?  
**Mateus Alcova:** Ne.  
   
 

### A transcrição foi encerrada após 00:35:50

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr