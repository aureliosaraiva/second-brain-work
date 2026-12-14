# ð Observações  

 2 de mar. de 2026

## \[Refinamento\] Refinamento OTP

Convidados [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Maria Eduarda Neves Correia](mailto:maria.correia1@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [\[Refinamento\] Refinamento OTP](https://www.google.com/calendar/event?eid=NWxia29kbG9iZ2hsZnZlMHF2bDBuZjY1aDIgcnVkb2xmby5vbGl2ZWlyYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.pjc7jiyb0jfk) [Gravação](https://drive.google.com/file/d/1vxzg16Sf02kjYJyzisJ2WiqWWcTRufRF/view?usp=drive_web) 

  

### Resumo

Rudolfo Borges Oliveira iniciou a discussão sobre o componente de benefício, referenciando o trabalho de Maria Eduarda Neves Correia e Mateus Alcova, para validar o fluxo de autenticação e a necessidade da tela de confirmação de dados, focando inicialmente no fluxo de *auto equity* para o perfil ouro, onde David Alves Pereira e Erika Miwa Takahama concordaram que a conta já estaria criada via *lead form*. Erika Miwa Takahama, Rudolfo Borges Oliveira e Lucas Souza concordaram em pular a tela de confirmação de dados para a primeira entrega no perfil ouro, enquanto Mateus Alcova destacou a necessidade de o *widget* ser maleável para controle de fluxo e sugeriu a tela de seleção de *claim* para autenticação, além de discutir com Rudolfo Borges Oliveira a responsabilidade pela coleta do nome do cliente. Lucas Souza e Rudolfo Borges Oliveira reconheceram que é preciso abordar o problema técnico levantado por Maria Eduarda Neves Correia sobre a verificação de *Security Contact* no *Person* V2, que impede testes locais.

### Detalhes

  - **Discussão Inicial e Contexto do Componente de Benefício**: Rudolfo Borges Oliveira iniciou a discussão sobre o componente de benefício, referenciando o trabalho de Maria Eduarda Neves Correia e Mateus Alcova, e compartilhou um rascunho de documento baseado em conversas anteriores com Renato e Maria Eduarda Neves Correia. O objetivo principal é validar o fluxo e as premissas, concentrando-se no mapeamento de um diagrama de sequência macro que começa com o \*lead form\* e a criação da LAAP com \*persons\*, seguindo para o fluxo de autenticação ([00:00:00](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.en36dedxkc1t)).
  - **Fluxo de Autenticação e Confirmação de Dados**: O fluxo de autenticação começa com o CPF obtido a partir do \*personal ID\*, avançando para a etapa de confirmação de dados. Após a exibição dos dados e a confirmação, o sistema lista os \*claims\* (e-mail e telefone) para entrar no processo de autenticação ([00:01:23](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.p7g6kpny20up)). A autenticação do e-mail e do telefone gera um evento para \*Person\* que persiste na base de \*Person\* o contato verificado (\*account\*) ([00:02:43](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.xnn5otd6xvfb)).
  - **Necessidade da Tela de Confirmação de Dados**: Rudolfo Borges Oliveira questionou a necessidade da tela de confirmação de dados, dado que o fluxo para \*auto equity\* já passa pelo \*lead form\*, presumindo-se que uma conta já está criada. Maria Eduarda Neves Correia confirmou que, para clientes com uma conta \*personal\* e contatos verificados, os campos de e-mail e telefone estariam bloqueados, mas para quem não tem conta, os campos estariam livres para preenchimento ([00:02:43](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.xnn5otd6xvfb)).
  - **Foco no Fluxo de Auto Equity e Perfil Ouro**: Rudolfo Borges Oliveira esclareceu que o foco atual é no fluxo de \*auto equity\*, onde o usuário já teria preenchido o \*lead form\* com nome, CPF e contatos, o que torna a tela de confirmação de dados redundante neste contexto específico. Erika Miwa Takahama e David Alves Pereira concordaram que o foco inicial da primeira entrega de \*Auto equity\* será no perfil ouro, o que significa que o usuário já terá uma conta criada ao chegar na tela de confirmação ([00:05:29](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.66m9ezgveudy)) ([00:08:18](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.yrrin38z8a3m)).
  - **Validação dos Dados e Criação de Conta**: Erika Miwa Takahama confirmou que a conta é criada no primeiro passo do \*lead form\* com o CPF e e-mail. Como a conta já está criada (\*account\*), Rudolfo Borges Oliveira concluiu que o usuário não deveria poder alterar o telefone ou e-mail na tela de confirmação ([00:08:18](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.yrrin38z8a3m)).
  - **Remoção da Tela de Confirmação de Dados para o Fluxo Ouro**: Erika Miwa Takahama sugeriu que a tela de confirmação de dados não seria necessária, pois não haveria o que editar ([00:09:24](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.ri1fkk5i40rc)). Lucas Souza e Rudolfo Borges Oliveira concordaram em pular a tela de confirmação de dados para a primeira entrega focada no perfil ouro ([00:30:52](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.pspaaq1xsb4)) ([00:51:14](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.h98sfcjij7jt)).
  - **\*\*Seleção de \*Claims\* e Controle de Fluxo do Widget\*\***: Mateus Alcova destacou que a principal dúvida é se a primeira etapa do fluxo já criaria a conta, mas sem a verificação final (ATP), e sugeriu a tela de seleção de \*claim\* para autenticação ([00:09:24](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.ri1fkk5i40rc)). Mateus Alcova enfatizou que o \*widget\* precisa ser inteligente e maleável para lidar com o controle de fluxo, direcionando o usuário conforme a necessidade (ex: validar e-mail e celular) ([00:10:24](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.bl8d02f5tso)).
  - **Necessidade de Validação de E-mail e Telefone**: Mateus Alcova e Erika Miwa Takahama indicaram que alguns produtos exigem a validação (\*Verified\*) de e-mail e celular. Para a entrega inicial de \*Auto equity\*, eles podem negociar a entrega da validação de telefone em uma segunda versão, focando primeiro no e-mail ([00:11:26](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.bu0ct3zdx35c)).
  - **\*\*Tela de Seleção de \*Claim\* vs. Autenticação Direta\*\***: Rudolfo Borges Oliveira apontou que se ambos os contatos precisarem de validação, a tela de seleção de \*claim\* não faria sentido, pois o usuário deveria passar pela autenticação de ambos os dados criados ([00:12:32](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.dmvaypjhteop)). A tela de seleção é mais adequada para um segundo acesso, onde o usuário já passou pelo processo de validação e está apenas se autenticando novamente ([00:13:43](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.l73p8ssn27sz)).
  - **Responsabilidade pelo Nome do Cliente**: Mateus Alcova e Rudolfo Borges Oliveira discutiram a responsabilidade de garantir que o nome do cliente seja coletado, concluindo que o componente de autenticação não deveria ser responsável por cadastrar o nome ([00:22:32](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.g3ie3vq2y489)). Lucas Souza sugeriu que a coleta do nome seja um pré-requisito para o \*widget\* antes de chegar à parte de autenticação, especialmente porque a próxima etapa envolverá a V2 do \*Person\*, que exige o nome ([00:23:42](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.ivgrnqq1hszj)).
  - **Reuso de Informações do Cliente em Jornadas**: David Alves Pereira mencionou que em \*Autofin\*, o \*lead form\* busca informações na \*Person\* para clientes já existentes ([00:26:12](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.yn6pzo7c6zbm)). Maria Eduarda Neves Correia e David Alves Pereira concordaram que preencher todos os dados novamente, mesmo quando já logado, torna a jornada maçante e deveria ser evitado ([00:27:12](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.o0h50wp6tugj)).
  - **Estrutura e Template do Widget de Autenticação**: Mateus Alcova informou que está trabalhando na criação do \*widget\* no repositório, com a intenção de criar um template específico (com cabeçalho e rodapé fixos, por exemplo) para ser reutilizado por todos os componentes, promovendo a plataforma ([00:32:04](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.y3kti3desi7x)) ([00:35:50](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.tsbt9ew7vrrx)). O componente de autenticação será construído sobre este novo template ([00:36:41](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.35khxmsqeonl)).
  - **Comunicação e Orquestração do Widget**: Mateus Alcova sugeriu que, como o microfrontend estará isolado, o ideal seria disparar \*custom events\* para que a aplicação integradora possa ser responsável por onde enviar o evento e ouvir o que aconteceu dentro do \*widget\* ([00:33:23](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.2tjcwavxvx37)). Mateus Alcova também esclareceu que o microfrontend deve se comportar como uma aplicação completa, devolvendo o \*header\* e o \*footer\*, e deve introduzir rotas internas ([00:41:09](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.bqvu6p4h8a9r)).
  - **Suporte e Auto Serviço no Fluxo de Auto Equity**: Lucas Souza questionou o uso do botão de ajuda (\*help button\*), pois o fluxo de \*Auto equity\* para o perfil ouro deve ser focado em auto serviço, e não em atendimento com suporte ([00:39:20](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.wg9fwjqzjphz)). Erika Miwa Takahama indicou que o botão de ajuda deve ter um destino customizado (como uma página de ajuda específica para \*Auto equity\*) ou redirecionar para a tela de recuperação de conta ([00:40:17](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.mse51clnqchc)) ([00:45:25](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.9ova0k3ilquj)).
  - **\*\*Problemas de Teste Local com \*Person\* V2\*\***: Maria Eduarda Neves Correia levantou uma questão técnica onde a verificação de \*Security Contact\* no \*Person\* impede o teste local dos fluxos, pois localmente não há o \*Cong\* injetando o \*security context\* ([00:52:17](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.etnlcko2pb8i)). Rudolfo Borges Oliveira e Lucas Souza reconheceram que isso precisa ser abordado para fornecer uma alternativa para testes locais, dado que a regra para V2 do \*Person\* não pode ser removida ([00:53:24](https://docs.google.com/document/d/1G_oJ2kAcMBVJblvbMNfmFm4IRBgifxY2zq1QSvEmdGY/edit?ouid=108913238464406425154#heading=h.qevlqb1fpmhr)).

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira revisitará o diagrama de sequência para alterar detalhes que não fazem sentido após a conversa.
  - Rudolfo Borges Oliveira criará as tarefas para desenhar as necessidades do fluxo, incluindo a criação do template e a identificação do usuário autenticado.
  - Lucas Souza e Erika Miwa Takahama entrarão em contato com Raul para entender o objetivo do botão de ajuda.
  - Maria Eduarda Neves Correia, Lucas Souza e Rudolfo Borges Oliveira investigarão por que o aplicativo permite a criação de um cadastro sem nome, antes de aplicar novas regras para a BU.
  - Mateus Alcova levará ao time de orchestration o ponto sobre a necessidade do orquestrador de fluxo ser inteligente para coordenar se a biometria deve ser refeita no processo de 'account recover'.
  - The group levará às pessoas certas em 'person' o problema de verificação de 'Security Contact' que impede testes locais com a estrutura de 'monoporrepo'.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=U44Dx8VspdYnoRPK_I4oDxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 2 de mar. de 2026

## \[Refinamento\] Refinamento OTP - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** mais cedo a gente conversando sobre esse componente, ele sugeriu ali usando da Duda, né, e do Mateus, que trabalharam aí ativamente na construção desse componente benefício. Aí para eu comecei, tava comecei desenhar aqui um criar um documento, tá bem draft mesmo, mas só pra gente ter aqui pontos para para discutir. Foi com base ali na conversa que eu tive semana passada com o Renato, depois tive uma conversa com a Duda e com o Renato. Então, me passaram uns detalhes ali sobre o fluxo e eu fui meio que desenhando aqui e tentando aqui na minha cabeça encaixar ali no que a gente teria de auto equity, né? E aí tem agora tem até uns pontos aqui pra gente discutir que para mim não tá fazendo sentido, mas daí acho que é a oportunidade que a gente tem agora exatamente de validar o que faz sentido e o que não faz. Bom, eu publiquei agora a página ali, tava tava aberta, tava fechada ainda, que também não é não é um documento final, tem que melhorar bastante ainda, mas só pra gente e no só fui concentrando ali o que eu fui conseguindo coletar pra gente sair e ter começar discutindo. Bom, eh, eu fiz aqui um diagrama de sequência, não sei se tá dando para ver, tá bem pequeno, acho que vai melhorar um pouco, só para tentar aqui mapear o flux, como seria esse fluxo.  
   
 

### 00:01:23

   
**Rudolfo Borges Oliveira:** E aqui já começa a ter alguns pontos aqui de dúvida sobre o processo, mas eh bom o fluxo tá bem macro mesmo, tá? Então, começaria ali no leitad formí conversei mais cedo com Aurélio para tirar uma dúvida que rolou até na conversa que eu tive com a Duda e com o com o Renato. De fato, nós teremos a criação da LAAP, né, com persons. E aí a partir dali que vem o fluxo de de autenticação. Então a gente teria ali nesse momento já o CPF que a gente poderia obter a partir da da personal ID, né? Então fic entraria aqui no fluxo, né? seria o step de de confirmação de dados. E esse aqui é um ponto que que por mais que a gente tenha conversado mais cedo ali com R, eu ainda tão em dúvida sobre essa parte eh da confirmação de dados, mas depois a gente mais para baixo tem umas telinhas ali, dá pra gente discutir, fica mais claro a discussão na com as telas, né? Só pra gente seguir mais ou menos aqui o que eu desenhei de de sequência. Então, exibe os dados, eh, tem o botão de confirmação. Hendr confirmação, a gente vai para pra listagem dos claims ali, né, que é o e-mail e o telefone, e entra no fluxo de autenticação desses desses desses dados, né?  
   
 

### 00:02:43

   
**Rudolfo Borges Oliveira:** eh, autentica o e-mail, autentica o telefone. Esse essa autenticação ela é gerada em authentication, que gera um evento para person que persiste ali na base de person esse esse account, esse contato verify, né? Então, macro, o fluxo seria esse. E aí que começa começam minhas dúvidas, né? Pera aí. Eh, a tela de confirmação. Tinha conversado ali na semana passada com com a Duda, com o Renato sobre a necessidade dessa tela. Aí acho que o Lucas a Érica pode ajudar a gente, porque eu não sei como funciona o fluxo de benefício, até acho que o Renato comentou, eu eu na verdade eu que não lembro, mas eu acho que o lead form ele já cria uma conta. Então o usuário quando chegar, quando ele chegar aqui nessa tela de confirmação de dados, ele já tem uma conta. Eu acho que a Duda comentou, ela pode aí confirmar se o meu atendimento foi correto, que nesse momento aqui, por exemplo, tá, eles estão tem uns campos aqui desabilitados também porque já tem uma conta e e não existe a possibilidade de alteração desses dados, né? Porque esse account já foi criado.  
   
 

### 00:04:02

   
**Rudolfo Borges Oliveira:** É, é isso, né, Duda?  
**Maria Eduarda Neves Correia:** Isso. Mas isso no caso em que o cliente tem uma conta personal, né? Essa é a nossa regra lá. Ele tem uma conta do tipo personal e está com esses contatos verificados. Então tem tem essas duas regras para esses campos estarem bloqueados aí, o e-mail e o telefone. Agora o nome e o CPF. Eles, deixa eu lembrar, eles não vêm sempre bloqueados, porque quando ele tá acessando via login, aí ele vai digitar o CPF e daí com base no CPF a gente vai buscar se ele tem uma conta. Se ele tem uma conta, a gente preenche esses dados. Mas se ele não tem conta, vai ficar livre para ele preencher. Se ele tem, a gente preenche automaticamente. Se ele, se não tem, ele preenche.  
**Rudolfo Borges Oliveira:** É porque nesse ponto aqui a gente já tem, né? Já passou pelo lead form.  
**Maria Eduarda Neves Correia:** É que não necessariamente, porque ele pode entrar nessa tela no benefícios. por uma campanha, por exemplo, time de marketing fez uma campanha e enviou o link do nosso leador de benefícios para pro cliente.  
   
 

### 00:05:29

   
**Maria Eduarda Neves Correia:** E o nosso leador começa nessa tela.  
**Rudolfo Borges Oliveira:** Mas nesse caso de auto equity, a gente não teria esse não teria essa esse comportamento no momento, né?  
**Maria Eduarda Neves Correia:** Ah, tá.  
**Rudolfo Borges Oliveira:** Aí tem que porque essa tela não tá fazendo sentido para mim porque ele já passa pelo leador. Então se ele passou pelo IDform, ele já colocou o nome dele, colocou o CPF e os contatos.  
**Maria Eduarda Neves Correia:** Boa. Se tu puder mostrar pra gente qual que é a ideia em alto, porque aí é realmente diferente mesmo que benefícios é assim. M.  
**Rudolfo Borges Oliveira:** se eu ten tentar encontrar aqui se esse  
**David Alves Pereira:** Eh,  
**Rudolfo Borges Oliveira:** fluxo.  
**David Alves Pereira:** mas talvez vale a gente pensar no que a Duda sugeriu também, porque eu acho que o componente ele não vai servir só para auto equit, né?  
**Rudolfo Borges Oliveira:** Não, mas acho que nesse momento a o focal é auto,  
**David Alves Pereira:** Genérica.  
**Rudolfo Borges Oliveira:** né?  
**Erika Miwa Takahama:** não tiver outros canais.  
**David Alves Pereira:** Entendi.  
**Erika Miwa Takahama:** É que a gente no primeira entrega de Autoeco a gente vai focar no perfil ouro, né, que é o esse específico. Acho que talvez quando a gente vier por outros canais, aí a gente vai precisar fazer esse daí.  
   
 

### 00:06:41

   
**Erika Miwa Takahama:** É. M.  
**David Alves Pereira:** Beleza. M.  
**Rudolfo Borges Oliveira:** tinha entendido dessa forma também que a gente focaria no perfil ouro nesse momento e depois iria evoluindo, né? tentando. Você tem aquele fluxo, Érica, do do  
**Erika Miwa Takahama:** Eh, eu tenho eh, eu tô tentando achar ou de forma de autoec enquanto a gente tava falando aqui, mas eh o do o que o Raul apresentou, eu vou compartilhar aqui com vocês. Vou mandar o link aqui e aí talvez se você quiser abrir, Rodolfo e mostrar aí pra galera.  
**Rudolfo Borges Oliveira:** Beleza.  
**Erika Miwa Takahama:** Aí eu posso acrescentando aqui enquanto eu vou procurando do for. Eu acho que é esse.  
**Maria Eduarda Neves Correia:** Eu mandei o Ah,  
**Erika Miwa Takahama:** É, eu acabei de entrar nele também.  
**Maria Eduarda Neves Correia:** boa.  
**Erika Miwa Takahama:** Eu acho que é isso mesmo. Deixa eu ver aqui. As informações que mostravam naquela tela de dados cadastrais era nome, CPF, e-mail e celular. São essas quatro, né? É o e-mail, nome, e-mail CPF. É na primeira etapa do leador.  
   
 

### 00:08:18

   
**Erika Miwa Takahama:** Eu eu compartilho aqui a tela agora que eu achei o  
**Rudolfo Borges Oliveira:** Так,  
**Erika Miwa Takahama:** leadform. Esse aqui é o LDF de auto equity. Eh, ele cai na, esse aqui, na verdade, ele tá indo pela landing page, mas se não me engano, assim, os outros também é o mesmo as informações que são pedidas. Eh, e aí na primeira etapa aqui já tem o nome, nome completo, o e-mail, o CPF e aí o telefone, deixa eu ver qual o número do seu celular, tá na segunda etapa aqui. Então ele já vai ter essas duas informações. É, se não engano, eu lembro que quando a gente estava fazendo lead form, a gente falou com aquisition, a conta dele já era criada nesse primeiro momento aqui do primeiro step, que era com o CPF e-mail,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Erika Miwa Takahama:** né?  
**Rudolfo Borges Oliveira:** Que acho que esse é o é o ponto, né? Eh, ele vai chegar naquela naquela tela de confirmação com um account.  
**Erika Miwa Takahama:** É isso.  
**Rudolfo Borges Oliveira:** E aí na teoria ele não deveria mudar telefone nem  
**Erika Miwa Takahama:** É,  
**Mateus Alcova:** Ah.  
**Rudolfo Borges Oliveira:** e-mail porque já tem um account criado.  
   
 

### 00:09:24

   
**Erika Miwa Takahama:** é isso. O até o fluxo que o desse Figma que eu compartilhei com vocês, ele já vem direto com da página de oferta eh do loading, página de oferta com crédito aprovado, né?  
**Rudolfo Borges Oliveira:** Não  
**Erika Miwa Takahama:** E aí ele já faz a a validação se existe um a conta, né, o e-mail cadastrado e já cai na no código, né, se ele já tiver. Então nem tem mesmo aquela tela.  
**Rudolfo Borges Oliveira:** sei,  
**Erika Miwa Takahama:** Eu acho que faz sentido porque não teria nada para editar, né? M.  
**Rudolfo Borges Oliveira:** eu acho que perdão.  
**Mateus Alcova:** Ai,  
**Rudolfo Borges Oliveira:** Pode falar.  
**Mateus Alcova:** não. Falei, Rodolfo, falei.  
**Rudolfo Borges Oliveira:** Não,  
**Mateus Alcova:** Acabei.  
**Rudolfo Borges Oliveira:** po, pode,  
**Mateus Alcova:** Não. Beleza.  
**Rudolfo Borges Oliveira:** pode falar.  
**Mateus Alcova:** Eu acho que a dúvida principal é se na primeira etapa ele já criaria account, pelo menos. Então ele vai criar. Só que ele não deixou verified, né, por porque falta o ATP ainda.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Mateus Alcova:** Eh, acho que dá para relembrar também um processo que depois só de algum tempo que a Duda até implementou, que é aquela tela de escolha do da CLIM que ele vai se autenticar.  
   
 

### 00:10:24

   
**Mateus Alcova:** Eh, então talvez como é um widget agora de plataforma, né, ele possa ser maleável nesse nesse sentido, né? Talvez a gente focar num entry point específico, que é ele sempre tem uma account e a gente se virar conforme as informações passadas pro widget disso, né? E aí direciona, tipo, a necessidade que ele tem, né? por exemplo, eh, nesse fluxo aí, se ele vi no fluxo feliz mesmo, a gente vai precisar validar e-mail e celular, né, pelo que eu entendi, né?  
**Rudolfo Borges Oliveira:** Isso  
**Mateus Alcova:** Então, vai ter que ser beleza.  
**Rudolfo Borges Oliveira:** é  
**Mateus Alcova:** É, é como se tivesse um controle de fluxo dentro do idgate, Rodolfo, pelo que eu tô entendendo, tá? Ele vai ter que ser esperto.  
**Rudolfo Borges Oliveira:** sim. Exato. Exatamente isso. Eu coloquei aqui, eu tinha iniciado com a tela de confirmação de dados, mas vou fazer, tava fazendo sentido para mim. O que faz sentido para mim é essa tela, como o Mateus comentou, né, que é a seleção ali do dos clientes porque ele já tem uma conta. E aí?  
**Mateus Alcova:** É que, hum,  
**Rudolfo Borges Oliveira:** Pode  
   
 

### 00:11:26

   
**Mateus Alcova:** não, só cortando rapidinho,  
**Rudolfo Borges Oliveira:** falar.  
**Mateus Alcova:** é que tem certos produtos que precisam dos dois validados, tá? Verified nos dois, então precisa fazer o ATP. Por exemplo, consignado, privado é assim, o trabalhador é assim, entendeu? Precisa do e-mail e o celular validados. Okay.  
**Lucas Souza:** Talvez alto não precise dos dois, então.  
**Mateus Alcova:** Cara, talvez acho que precisa também. Eh, Lucas, eu ainda não tenho tanta certeza, por mais que eu esteja lá no time, sabe?  
**Lucas Souza:** Uhum.  
**Mateus Alcova:** Eu ainda não tenho essa visibilidade. A gente não chegou nessa etapa assim.  
**Erika Miwa Takahama:** É,  
**Lucas Souza:** Vou vou deixar anotado pra gente tirar  
**Erika Miwa Takahama:** é que pelo que pela fala do Aurélio hoje de manhã,  
**Lucas Souza:** dúvida.  
**Erika Miwa Takahama:** eu entendi que precisa, tipo, validação dos dois, só que a gente consegue negociar se telefone vem numa segunda versão assim, que para entregar mais rápido a gente pode entregar só o e-mail, né, que eu acho que é mais importante.  
**Maria Eduarda Neves Correia:** É,  
**Rudolfo Borges Oliveira:** É porque se perdão.  
**Maria Eduarda Neves Correia:** eu eu ia comentar que essa primeira tela, então no caso de vocês, seria o lead de forma inicial.  
   
 

### 00:12:32

   
**Maria Eduarda Neves Correia:** E aí eu imagino que nesse le de forma inicial vocês também precisam fazer essa validação de alguma forma. Então se o e-mail já tem isso validado ou não, porque eu não sei se isso vai ser responsabilidade do componente de autenticação, sabe? saber para qual ele redireciona. Talvez seja uma rota, não no microfrontend, mas seja uma rota de do componente de autenticação que a gente vai bater e ele vai dizer pra gente para onde ele vai, né? Esse controle de fluxo que o Mateus comentou.  
**Rudolfo Borges Oliveira:** Sim.  
**Maria Eduarda Neves Correia:** Вот.  
**Rudolfo Borges Oliveira:** É, e eu acho que se se for para validar os dois, daí já não faz sentido essa seleção de clim. Ele teria que entrar aqui com os dados já criados ali no no authentication, né, do do account, com telefone e e que tá aqui embaixo, de telefone tá embaixo, acho. Eh, e passar pelo fluxo de autenticação de cada um desses desses dessas claims, né? Porque essa tela aqui remete de fato a seleção, né? Essa aqui quando ele já tá autenticado, já passou pela autenticação e remete uma seleção de claim que ele vai querer autenticar e não necessariamente os dois, né?  
   
 

### 00:13:43

   
**Mateus Alcova:** Isso aí seria após o, tipo assim, ele ele se cadastrou pela criou a conta dele ali, tá tá indo, tá entrando no fluxo pela primeira vez, né? E aí, basicamente na segunda, assim, ele poderia escolher o que ele quer se autenticar, né? Eh  
**Rudolfo Borges Oliveira:** Exatamente. Eh,  
**Mateus Alcova:** Ja.  
**Rudolfo Borges Oliveira:** aqui aqui a gente tem um ponto aqui a gente já tem dificuldade porque a gente tem que direcionar o usuário para essa tela ou para essa tela. é um usuário novo, ele teria que passar por aqui para validar o e-mail e validar o telefone. Aqui ele já teria umas aqui seria um segundo acesso, né? Já existe uma conta e já passou pelo processo de validação do e-mail e telefone. Então ele só tá se autenticando. Eh, teria que olhar ali no imperson qu os dados de account e se ele tem e-mail, telefone verified, né? Pode,  
**Erika Miwa Takahama:** É uma dúvida,  
**Rudolfo Borges Oliveira:** pode lá.  
**Erika Miwa Takahama:** mas se, por exemplo, o usuário começou essa validação, só que no meio ele foi fazer outra coisa, deixou e voltou depois e fez, sei lá, só o e-mail, eh,  
   
 

### 00:14:53

   
**Rudolfo Borges Oliveira:** Aí  
**Erika Miwa Takahama:** ele retornou, ele vai ter que cair em algum lugar, né? Não sei se vai cair no mesma na mesma tela ou se seria essa daí.  
**Rudolfo Borges Oliveira:** ele cai aqui,  
**Erika Miwa Takahama:** Essa daí, né? Ah,  
**Rudolfo Borges Oliveira:** exatamente.  
**Erika Miwa Takahama:** tá.  
**Rudolfo Borges Oliveira:** Aí já caia nessa tela de seleção de claim que aí já passou pelo processo de validação do e-mail e telefone, aí ele entra aqui para selecionar um dos dois, que aí qualquer um dos dois que ele conseguir se autenticar já tá valendo,  
**Erika Miwa Takahama:** Tá. Então essa tela aí eu vi que ela não tá no Figma,  
**Rudolfo Borges Oliveira:** né?  
**Erika Miwa Takahama:** né? Acho que a gente tem que até colocar lá para mapear direitinho.  
**Rudolfo Borges Oliveira:** Acho que essa tela tá no Figma de benefícios. Foi de onde eu tirei  
**Erika Miwa Takahama:** Tá.  
**Rudolfo Borges Oliveira:** aqui.  
**Erika Miwa Takahama:** Eu eu é que no dia autoecet não tá, mas aí eu verifico aqui.  
**Rudolfo Borges Oliveira:** Ah, tá. Não, eu na verdade eu olhei, eu olhei pro paimentação de benefícios, né?  
   
 

### 00:15:39

   
**Rudolfo Borges Oliveira:** Eu tô tentando fazer um depar e encaixar aqui no fluxo que nós temos. Mas nem olhei pr para quem tem ali, na verdade no sigma de de auto equity. Eu fi olhando para lá e tentando encaixar nossa nossa flux aqui. Pode falar.  
**Mateus Alcova:** Boa. Aquela tela de cadastro ali, ela ela é crucial mesmo, porque a gente pode ver a responsabilidade dela e fazer isso via back end, eu diria, no componente, sabe? Eh,  
**Rudolfo Borges Oliveira:** Eu acho que aqui é acho que é necessário até um ponto que Aurélio trouxe mais cedo  
**Mateus Alcova:** Mhm.  
**Rudolfo Borges Oliveira:** que aqui teria normalmente acontece ele preencher o LFM com um e-mail qualquer só para avançar. Eu não sei o qual ganho teria de fato porque acho que preencheu deform a próxima etapa seria essa tela de confirmação. Fica até estranho, né? Eu não sei o que faria ele mudar de ideia e para mudar o e-mail que ele colocou ali de forma informação.  
**Mateus Alcova:** Então,  
**Rudolfo Borges Oliveira:** Ó, você agora já ter que vai ter que validar seu e-mail. Aí assim, putz, eu tenho que validar, vou vou vou  
**Mateus Alcova:** aham, tipo assim, desce ali rapidinho,  
   
 

### 00:16:39

   
**Rudolfo Borges Oliveira:** alterar.  
**Mateus Alcova:** por favor, ô Rodolfo, mais um pouco. Você tem alguma tela que tem o ATP? Ó, a gente tem um um uma questão aí que ele consegue mudar o rema dele, tá vendo? Só que tá só mascarado.  
**Rudolfo Borges Oliveira:** Hum.  
**Mateus Alcova:** Então assim, o eu creio o que eu tô enxergando, tá? Um idgate muito inteligente para lidar com a indicação do cliente. Então a gente pode ter uns ents ali as próprias iniciais e o componente sabe se virar ali com o que ele tem. Então, no sentido de tipo saber se é eh é o primeiro fluxo, se precisa eh verificar ou não. Eh, então aí eu não tô conseguindo enxergar o valor naquela primeira tela por conta disso, sabe?  
**Rudolfo Borges Oliveira:** aqui,  
**Mateus Alcova:** Eh, é,  
**Rudolfo Borges Oliveira:** né?  
**Mateus Alcova:** talvez, eh, tenha quando um produto que for usar esse componente ainda não tem o nome, né, Duda? A gente passou por isso, né? A gente teve cenários, cara, de criar uma tela de introdutória com o consignado trabalhador que a gente começou a receber  
**Rudolfo Borges Oliveira:** Eu  
**Mateus Alcova:** uns lá no DataD, que o account do cara não tinha nome, Rodolfo, não, não tinha.  
   
 

### 00:17:49

   
**Mateus Alcova:** Então, possa ser isso também, possa ocorrer assim, eh, casos aonde o cara não tem nome. E aí, aí qual a solução? Daí talvez criar uma tela nova para ele cadastrar o nome, aí fica aquele negócio, né? Ага.  
**Rudolfo Borges Oliveira:** peguei casos assim também chegando em person de account sem nome chegar realmente que não deveria, né?  
**David Alves Pereira:** Eh, eu entendi que de começo que essa tela ela primeiro seria para fazer uma verificação do do verified de fato e as outras seriam do client, certo? Tipo, pra pessoa realmente conseguir acessar o aplicativo. Então, tipo, lá embaixo para ter a tela de alterar o e-mail, eu pensei mais que fosse no sentido tipo de não é mais esse o meu e-mail e eu preciso de alterar ele, entendeu? e não como uma forma de verified, vamos se dizer assim, mas sim de autenticação de fato, tipo pra pessoa conseguir acessar a aplicação. Então eu não sei se pensaram nessa primeira tela mais como um verified, tipo assim, para ver se de fato esses dados são realmente da pessoa que tá que tá ali tentando acessar, né, e vai seguir o fluxo normalmente. E as outras telas seriam mais no sentido de eh um uma próximo próximo login, vamos se dizer assim, né?  
   
 

### 00:19:13

   
**David Alves Pereira:** Foi assim que eu tinha entendido quando enquanto o Rodolfo tá explicando, tá? Não sei se é isso mesmo.  
**Rudolfo Borges Oliveira:** Não, acho que são são só essa aqui é uma tela só para usuário ver os dados, né, que de input ali na forma e confirmar. Não tem muito, é uma tela sem, não tem nenhuma lógica tão rica nela, não. Mas ele ver os dados e  
**Mateus Alcova:** É, em benefícios,  
**Rudolfo Borges Oliveira:** confirmar.  
**Mateus Alcova:** ela é crucial. Daí, David, em certos momentos,  
**David Alves Pereira:** Entendi.  
**Mateus Alcova:** que nem a Duda comentou, tipo, para criar um cadastro, o primeiro cadastro da pessoa, é como se a pessoa nunca eh entrou na Creditos eh nenhuma vez e ela  
**David Alves Pereira:** Uhum.  
**Mateus Alcova:** tá se cadastando pela pelo primeiro fluxo ali, entendeu? Então aí sem ela digita o nome dela, o CPF dela,  
**David Alves Pereira:** Entendi.  
**Mateus Alcova:** a gente coloca as validações. É que a gente foi e esse esse print é o exemplo clássico, né? Eh, como tinha muita regra de negócio trilado essa tela, né? De aí a gente não teve escapatória de não não,  
**David Alves Pereira:** Mum.  
**Mateus Alcova:** tipo assim, a gente não conseguiu tirar esse fluxo, entendeu?  
   
 

### 00:20:12

   
**Mateus Alcova:** Para casa onde o cara já tem uma conta. O caminho mais rápido foi mostrar em tela e deixar disabil,  
**David Alves Pereira:** Entendi.  
**Mateus Alcova:** entendeu? Ah.  
**Maria Eduarda Neves Correia:** É,  
**David Alves Pereira:** Ja.  
**Maria Eduarda Neves Correia:** e até serve como uma conferência de dados, né? Porque ali embaixo, nessa tela, a gente acaba tendo um link que indica o cliente, ah, não reconhece esse contato, aí ele é redirecionado para esse link para que ele consiga recuperar esse eh o telefone dele, o e-mail, tipo, mudar esse dado. E aí hoje, como a gente não tinha, não tem esse processo internamente na esteira, não é algo que a gente pode fazer, a gente encaminha ele lá pro link de ajuda da Creditos e ele entra em contato para alterar os dados dele.  
**David Alves Pereira:** Entendi. É,  
**Rudolfo Borges Oliveira:** Mas eu acho  
**David Alves Pereira:** eu tinha pensado um pouco diferente nessa primeira tela, porque eu pensei que a gente, sei lá, executaria alguma política nesse sentido para validar se esses dados estão de fato de acordo com o que o cliente tá passando, entendeu? Mas enfim, beleza, entendi.  
**Rudolfo Borges Oliveira:** Não, eu acho que o processo de validação começa aqui, né, que a gente vai agora validar o e-mail e o CPF, mas é mais para poder exibir para ele seus dados são esses aqui.  
   
 

### 00:21:22

   
**Rudolfo Borges Oliveira:** Vamos seguir e aí se ele quiser mudar, a gente tem a opção, né? Mas aí eu concordo com com Mateus, se for para mudar o e-mail ou o telefone, a gente já tem esse mood aqui, né? Esse link que permite essa mudança aqui nesse ponto. Eh,  
**Maria Eduarda Neves Correia:** Mhm.  
**Rudolfo Borges Oliveira:** daria de fato para sair do lead form e já entrar aqui na tela de validação de e-mail direto ou na tela de authentication se o usuário já é o segundo acesso, né? seria se fosse um segundo acesso.  
**Maria Eduarda Neves Correia:** Sim.  
**Mateus Alcova:** trazer  
**Rudolfo Borges Oliveira:** E aí fica o ponto dá, dá para ser inteligente, dá para continuar sendo inteligente. Se o usuário não tem em nome aí, daí a gente poderia exibir essa tela para que ele pudesse informar o nome. Agora também eu não sei se faz sentido, talvez faça mais sentido a gente validar no lead de auto se existe essa possibilidade de uma submissão de leit sem nome, o que seria muito estranho, né? Porque não se se tá partindo ali de forme deveria ter o nome. Bom, e acho que o resto do fluxo, perdão, quem ia  
**Mateus Alcova:** trazer as responsabilidades para cada lead form,  
   
 

### 00:22:32

   
**Rudolfo Borges Oliveira:** falar  
**Mateus Alcova:** né, de cadastrar o nome. Faz  
**Rudolfo Borges Oliveira:** exatamente, porque é não teria necessidade de ter essa tela se fosse para alterar  
**Mateus Alcova:** sentido.  
**Rudolfo Borges Oliveira:** telefone, porque a gente já tem essa possibilidade aqui,  
**Mateus Alcova:** Talvez algo que possa ter no Widg também,  
**Rudolfo Borges Oliveira:** né?  
**Mateus Alcova:** tá, Rodolfo? É de tipo assim, a gente verifica, ah, não tem nome no na account do cliente, a gente cria uma tela de cadastrar o nome, tipo, dentro do idgate mesmo, sabe? Aí é um igual o ATP, algo bem simples, rápido, ele cadastra o nome dele e vai para outro etapa. Aí fica centralizado no idgate, né? Bacana também. Eh,  
**Maria Eduarda Neves Correia:** M.  
**Erika Miwa Takahama:** Mas acho que nesse caso aí sim faz sentido ter aquela outra tela.  
**Mateus Alcova:** é porque daí para não ficar três três passos, né? Érica,  
**Erika Miwa Takahama:** É,  
**Mateus Alcova:** é realmente. Olha aí, tá vendo? Já já vimos valor de novo na tela.  
**Erika Miwa Takahama:** mas eu ia vai achando os casos, né, os cornercas, mas eu entrei aqui rapidinho no lead form, eles não deixam avançar sem preencher nome CPF e assim, então não deveria acontecer mesmo.  
   
 

### 00:23:42

   
**Erika Miwa Takahama:** Так.  
**Rudolfo Borges Oliveira:** É porque não faz sentido para mim. Eu acho que não é responsabilidade de componente de autenticação garantir o nome, sabe?  
**Mateus Alcova:** cadastrar o nome, né,  
**Rudolfo Borges Oliveira:** Exato.  
**Mateus Alcova:** cara? Isso é, a gente vai ter vai ter que se perguntar muito agora, né? Visto que a gente tá querendo plataformizar tudo. Acho que seria muito legal a gente chegar num norte de até onde a gente pode ir, né, para não também abraçar bastante coisa, né?  
**Rudolfo Borges Oliveira:** Sì.  
**Lucas Souza:** É, eu eu fiquei com a mão levantada, mas a Érica já comentou que eu ia falar do eu vi no form deles que já tem obrigatório a solicitação do do nome e a gente pode no agora que a gente tá estruturando, deixar com pré-requisito pros vídeem a coleta do nome antes de chegar na na parte de autenticação. Até porque a gente tá falando que a passada dessa etapa aqui de autenticação, ele vai nascer na na V2, né, na Persum V2 e não dá para ele nascer sem nome.  
**Rudolfo Borges Oliveira:** Isso não nasc não, porque a poderia é é esse esse é o grande ponto, né? A person ela nasce a partir de um evento, ela pode nascer a partir de um evento de authentication e todos os eventos que nós temos ali não passa pelo processo de validação e aí pode acabar criando uma person sem nome, que é o que o que o Mateus comentou.  
   
 

### 00:24:57

   
**Lucas Souza:** Meu zí  
**Rudolfo Borges Oliveira:** E acontece, já peguei casos, não é? É sempre, mas acontece ali de ter de ter account sem chega vento de account sem  
**Lucas Souza:** cara  
**Rudolfo Borges Oliveira:** nome, mas não deveria. Agora se você chama de point da V2 de personal, aí passa paraação e você realmente não consegue avançar seu nome. Acho que tem mais alguns campos não lembro de cabeça  
**Lucas Souza:** é,  
**Rudolfo Borges Oliveira:** agora.  
**Lucas Souza:** eu acho que é importante a gente entregar essa responsa pro para antes dessa etapa, porque pensando até um pouco à frente, a galera pode querer fazer algum tipo de winback, repescagem da turma, se não tiver nome da pessoa, fica complicado da gente entrar em contato. Então acho que dá pra gente deixar esse esse pré-requisito também mapeado.  
**Rudolfo Borges Oliveira:** Так.  
**Maria Eduarda Neves Correia:** Boa. Só, só que a gente vai ter que entrar mais a fundo nisso, né? Entender lá porque deixam criar um cadastro sem nome. Então, antes de colocar essas regras paraa BU, a gente tem que entender a UP, porque que lá no app entrando a gente consegue cadastrar sem nome no aplicativo ali no na web viw e tal, não diretamente só com as beus, mas também toda a plataforma.  
   
 

### 00:26:12

   
**Rudolfo Borges Oliveira:** Sì.  
**Mateus Alcova:** Nossa, Duda, o app é assim, né?  
**Maria Eduarda Neves Correia:** É.  
**Mateus Alcova:** É, galera, se o app é assim, a chance, tipo, a entrada do app é bem grande, né? Eu diria. Acho que as pessoas talvez criam uma conta muito mais fácil por lá, né? Eh, e aí só aumenta essas chances, né? Se bem que daí vai ter, como como a gente tá falando de auto equity e é atrelado ao ao lead form, então vai o nome nesse sentido vai tá OK, né? Mas em outro local, acho  
**David Alves Pereira:** Eh, autoe equity busca person antes de preencher os dados.  
**Rudolfo Borges Oliveira:** Não é o Lid FB, na verdade, né? tá iniciando o fluxo ali, o primeiro passo.  
**David Alves Pereira:** Ah, é porque no, por exemplo, em autofim, no leform de autofim,  
**Rudolfo Borges Oliveira:** S  
**David Alves Pereira:** a gente busca as informações do cliente na persona para ver se já existe, tipo, se ele já foi um cliente creditos, vamos dizer assim, né? Se ele é, e aí traz ali as informações já preenchidas, entendeu?  
**Rudolfo Borges Oliveira:** Угуm.  
**David Alves Pereira:** dentro do leador mesmo.  
   
 

### 00:27:12

   
**David Alves Pereira:** Eh,  
**Maria Eduarda Neves Correia:** E Isso é algo que deveria acontecer, né? Eu acredito que em toda a jornada  
**David Alves Pereira:** é porque se eu já sou um cliente creditas,  
**Maria Eduarda Neves Correia:** e sim,  
**David Alves Pereira:** aí eu tipo tô tendo que preencher tudo de novo, entendeu?  
**Maria Eduarda Neves Correia:** acaba sendo maçante essa jornada. E eu e eu ia perguntar isso também.  
**David Alves Pereira:** Uhum.  
**Maria Eduarda Neves Correia:** Toda vez que o cliente entra, então ele ele sempre tem que preencher todos os dados dele, mesmo ele já estando vindo do app, porque ele já tá logado, né? Ele tá logado e aí entrou na plataforma de autoecit, entrou na web viw. Ele precisa preencher de novo, então. M.  
**David Alves Pereira:** M.  
**Rudolfo Borges Oliveira:** Não, se tá logado, eu acho que deveria pular, né? etapa de ali de forma já deveria cair, deveria pular até autenticação aqui. A gente nem passa mais.  
**Maria Eduarda Neves Correia:** Mas como é que é hoje? Hoje,  
**David Alves Pereira:** temp  
**Maria Eduarda Neves Correia:** deixa eu ver, eu tô ali no  
**Mateus Alcova:** É que Duda, ótimo ponto.  
   
 

### 00:28:10

   
**Mateus Alcova:** Eu acho que a origem de marketing ali nesse ponto é as campanhas são  
**Maria Eduarda Neves Correia:** app.  
**Mateus Alcova:** sempre direcionadas pro público web, eu diria. Então a pessoa tipo cai, pegou algum banner ou algo do tipo, navegando pela web mesmo, sabe, Duda? E ela já cai no lead form. Eh, eu acho que não tenha nada disso no app, sabe? Tipo, alguma, não sei se a dashboard, você sabe, Érica, se tem alguma campanha na dashboard linkando para um leador?  
**Maria Eduarda Neves Correia:** É que tem aqui, ó, eu fui entrar agora,  
**Mateus Alcova:** Tem.  
**Maria Eduarda Neves Correia:** tem a aba de auto,  
**Erika Miwa Takahama:** É  
**Maria Eduarda Neves Correia:** aí tem empréstimo, você tem altas chances de ser aprovado.  
**Mateus Alcova:** Ah.  
**Maria Eduarda Neves Correia:** Aí eu clico em simular, ele vai para um formulário que é esse forme que o Rodolfo tava mostrando.  
**Rudolfo Borges Oliveira:** Sì.  
**Maria Eduarda Neves Correia:** E aí eu preciso preencher tudo. Eu preciso preencher quando eu quero meu nome, meu e-mail,  
**Rudolfo Borges Oliveira:** Sì.  
**Maria Eduarda Neves Correia:** meu CPF.  
**Mateus Alcova:** É, realmente. Então, boa, perfeito.  
   
 

### 00:29:06

   
**Erika Miwa Takahama:** E eu acho que isso vê no seu aplicativo agora,  
**Maria Eduarda Neves Correia:** Isso.  
**Erika Miwa Takahama:** né, Duda?  
**Mateus Alcova:** É em pródio mesmo, Eric.  
**Erika Miwa Takahama:** É porque eu acho que tem uma jornada ali onde é não clientes, onde tipo pessoa só tá navegando, baixou o AP Creditas e também oferece alguns serviços lá. E eu acho que vai por de forme assim, mas também não sei como funciona.  
**Maria Eduarda Neves Correia:** E e tá com um probleminha, inclusive para que eu mando.  
**Rudolfo Borges Oliveira:** เอ  
**Maria Eduarda Neves Correia:** Tá com uma variável ali no título que tá o nome da  
**Lucas Souza:** Deixa eu ver aqui.  
**Maria Eduarda Neves Correia:** variável. Eu posso mandar para quem? Érica  
**Rudolfo Borges Oliveira:** Acho que é o F, acho que é o Will, né? Will,  
**Maria Eduarda Neves Correia:** pro.  
**Rudolfo Borges Oliveira:** é,  
**Maria Eduarda Neves Correia:** Tá bom. Yeah.  
**Rudolfo Borges Oliveira:** agora acho que eu eu não entendi muito bem o fluxo que o David comentou se eles buscam na person sem autenticação, porque se fosse autenticação acho que não faz sentido para mim. Acho que OK. Se o cara, se o usicado,  
   
 

### 00:30:08

   
**Lucas Souza:** Yeah.  
**Rudolfo Borges Oliveira:** normal, tudo bem. Preencher o formulário já com os dados e obtendo os dados a partir de person. Agora, se não tá autenticado,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** não faz sentido. Digitei meu CPF, eu vou na person, pego os dados e aí preencho um lead form. Eu posso digitar CPF para qualquer pessoa e começar a ter acesso a dados sensíveis de usuário,  
**David Alves Pereira:** Sim,  
**Rudolfo Borges Oliveira:** tipo e-mail. Não sei se vocês exibem essa informação lá.  
**David Alves Pereira:** sim. Eh, no caso de Altofim tinha autenticação anterior a isso, né, antes de preencher os dados. Então, era por isso. Eh,  
**Rudolfo Borges Oliveira:** Aí faz  
**David Alves Pereira:** nesse caso aí a gente não tem a origem, né, vamos se dizer assim,  
**Rudolfo Borges Oliveira:** sentido.  
**David Alves Pereira:** tipo assim, quer dizer, a gente tem, mas nem sempre a origem já tá autenticada, né?  
**Rudolfo Borges Oliveira:** Exatamente. Aqui ele é um primeiro contato.  
**David Alves Pereira:** Угу.  
**Rudolfo Borges Oliveira:** Não sei quem é a pessoa, não sei nem se os dados que ele tá que ele tá preenchendo ali de fato são os dados reais, né?  
   
 

### 00:30:52

   
**Rudolfo Borges Oliveira:** E é por isso que a gente tá discutindo essa tela, se faz sentido ter essa tela ou não, porque daí habilita a possibilidade dele alterar, né, antes de continuar com o processo de autenticação.  
**David Alves Pereira:** Entendi.  
**Rudolfo Borges Oliveira:** Bom, acho que eu eu não sei o que que o Lucas acha, mas talvez como essa essa tela de dados já acho que tá lá no no Figma, né, de de outa existe lá, não sei, talvez a gente pudesse começar com ela e e depois validar se faz sentido ou não, sabe? Tipo, quantas pessoas de fato acessam a tela e realiza algum tipo de alteração ou só  
**Lucas Souza:** É, dá pra gente ver,  
**Rudolfo Borges Oliveira:** clica em continuar?  
**Lucas Souza:** dá pra gente coletar, tentar identificar essa métrica, mas eu ainda tô um pouco ressabiado se a gente precisa entregar essa tela paraa primeira entrega, falando que é só perfil ouro, eh, a galera vai vir do lead form que já considera esses campos preenchidos, a pessoa acabou de preencher. Não sei se faz sentido para essa primeira entrega a gente trazer essa essa tela. Até pensando em dar uma enxugada no scope. Ah, dá pra gente validar, tentar pegar essa métrica, mas eu começaria sem ela. Eu partiria direto pra próxima.  
   
 

### 00:32:04

   
**Rudolfo Borges Oliveira:** Então, se a gente pula pula essa tela, que o que fica é o processo de de autenticação de ATP, né, do e-mail e o processo de ATP do do telefone, né? E aí essa tela aqui de de autenticação para um segundo acesso. Sì.  
**Mateus Alcova:** Ah, e aí eu queria puxar um assunto que é a construção do Widgate também, tá, Rodolf? Eh, pessoal, eh, eu tô trabalhando bastante no no repo lá de criar esse widget. Eu acho que vai ser lá mesmo, né? Né, Rudolfo,  
**Rudolfo Borges Oliveira:** Isso lá mesmo junto com a  
**Mateus Alcova:** vai ser um widget lá mesmo, né? Eh, pô, legal,  
**Rudolfo Borges Oliveira:** CCO.  
**Mateus Alcova:** galera. E aí eu tô, eu já merjei algumas docs até de onboard e como criar os widgets ali. Eh, falta ainda documentar algumas coisas, algumas regras, tá? E também fazer algumas coisas. Por exemplo, toda a tela ela vai ter uma template específica igual igual o fluxo do consignado, que é o o fut ali o botão, por exemplo, em verde ali e tal, ele flutua na tela. Então, a gente acabou criando uma template lá.  
   
 

### 00:33:23

   
**Mateus Alcova:** Eh, acho que seria ideal ter essa template também, que serve para todos os os componentes. A questão é, quem começar o primeiro widget, se puder criar essa template, em resumo é isso, tá?  
**Rudolfo Borges Oliveira:** Так.  
**Mateus Alcova:** Eh, para ficar visível para todos os próximos e a gente pensar em plataforma mesmo, em facilitar, reutilizar o máximo de coisas possíveis. Eh, isso é uma questão. A outra questão são eh eventos, cara. Eh, como a gente tá agora num microphone change isolado, talvez faça sentido a gente sempre disparar custom event,  
**Rudolfo Borges Oliveira:** Ah.  
**Mateus Alcova:** sabe? Para paraa aplicação que integra se o Idgard saber o que que tá rolando e o eh ela ser owner da onde enviar o evento. Deu para entender? Ou ou ou a gente pode iniciar uma discussão sobre isso,  
**Rudolfo Borges Oliveira:** Sim.  
**Mateus Alcova:** tá? Vou dar um exemplo, tá? Eu abri aqui o o leadform de benefícios eh no Widgate e tem uma parte aqui de track de clique e tudo mais,  
**Rudolfo Borges Oliveira:** Sim.  
**Mateus Alcova:** você entendeu? Então assim, eh, aqui é tá bem isoladinho, né? Como a gente vai migrar esse componente, então talvez faça sentido a gente disparar, eh, entender o que foi feito aqui e melhorar e etc.  
   
 

### 00:34:45

   
**Mateus Alcova:** Então, só dando um contexto que tem essas etapas assim, sabe? Eh, e aí eu acho que eu não criei nenhuma doc voltada a essa comunicação de custom events, mas a gente pode eh a gente sabe que seria ideal assim, sabe?  
**Rudolfo Borges Oliveira:** Não, perfeito. E eu entendi. Acho que é criar o componente,  
**Mateus Alcova:** Eh,  
**Rudolfo Borges Oliveira:** ele fica responsável por criar os eventos, mapear isso, documentarentemente e a o orquestrador ali, né, a esteira que tá usando, vai usar da forma que achar que faz sentido para eles, né? Como montar ali os seus e escutar os eventos que fazem sentido para eles. Eu acho que faz sentido, cara.  
**Mateus Alcova:** isso e data dog.  
**Rudolfo Borges Oliveira:** Acho que faz sentido, sim.  
**Mateus Alcova:** Eu tô indo atrás. Acho que eu encontrei uma forma de trabalhar tanto o Widgate como e também a a o projeto Hood que integra ele e não ter algo bem  
**Rudolfo Borges Oliveira:** อ  
**Mateus Alcova:** duplicado ali, sabe? Referente a logs e tal. Eh, outro coisa que eu também tô estressando aqui, como resolver, mas é isso, é,  
**Rudolfo Borges Oliveira:** Tá beleza.  
**Mateus Alcova:** a gente vai trabalhando juntos aí nessa parte.  
   
 

### 00:35:50

   
**Rudolfo Borges Oliveira:** É, e sobre outro ponto você tinha comentado de criar o padrão, né? E não sei se o quas pensa, mas eh a gente já tem o primeiro componente, então teoricamente já seria a responsabilidade de user account criar user assets, né? Criar essa esse esse template, né? E a gente vai criar o segundo.  
**Mateus Alcova:** Aham.  
**Rudolfo Borges Oliveira:** Então, talvez eu acho que eu posso puxar. Acho que na verdade teria que teria que ser aqui mesmo,  
**Mateus Alcova:** Não, tranquilo. É sem regra,  
**Rudolfo Borges Oliveira:** né?  
**Mateus Alcova:** sem regra.  
**Rudolfo Borges Oliveira:** É,  
**Mateus Alcova:** Ou quem quem é o é que não tem um owner, né? Tipo um owner bem específico.  
**Rudolfo Borges Oliveira:** é.  
**Mateus Alcova:** Eh, talvez eu possa cadastrar como débito técnico e fazer também. Acho que tem sem nenhum BO. É só que seria ideal a gente seguir com uma template só para não ter eh layouts diferentes para cada widget. É basicamente isso. É o componente react reutilizável mesmo com header e footer.  
**Rudolfo Borges Oliveira:** Sei lá. Sim.  
**Mateus Alcova:** Nada  
**Rudolfo Borges Oliveira:** E eu acho que vale também já já começar dessa forma,  
   
 

### 00:36:41

   
**Mateus Alcova:** demais.  
**Rudolfo Borges Oliveira:** porque a gente tem tá sofrendo bastante account recover, porque nós começamos em um repositório separado porque a gente ainda não tinha o rep. Aí depois foi trazendo as coisas para cá e agora tem que adaptar o novo modelo.  
**Mateus Alcova:** Aham.  
**Rudolfo Borges Oliveira:** Aí eu usei o generate lá para poder colocar na estrutura. Aí agora tem que adaptar o código a essa estrutura. E aí eu tenho que adaptar agora os templates e tal.  
**Mateus Alcova:** Nossa,  
**Rudolfo Borges Oliveira:** Então acho que são muit retrabalho em cima de retrabalho.  
**Mateus Alcova:** cara, é bem pasado.  
**Rudolfo Borges Oliveira:** Exato. Então então isso faz sentido a gente começar com a criação desse template e já implementar agora o o  
**Mateus Alcova:** Aham.  
**Rudolfo Borges Oliveira:** componente autenticação em cima desse template aí.  
**Mateus Alcova:** Boa. É, eh, boa. Eu tô falando tudo isso porque talvez tenha tarefas de base assim que são essenciais, né? a parte de engenharia mesmo, eh, que seria a gente ver o repositório, ver se tá fazendo sentido alguma coisa, eh, do que já sair implementando de cara assim. M.  
**Rudolfo Borges Oliveira:** É, aí tem um outro ponto que Orlio também acha que esse componente de autenticação tem que ficar pronto já na próxima semana, então mas enfim, a gente já sabia que seria corrido,  
   
 

### 00:37:47

   
**Mateus Alcova:** Perfeito.  
**Rudolfo Borges Oliveira:** não é novidade para ninguém.  
**Mateus Alcova:** Beleza. Então, esquece tudo que eu falei. Bora juntos. Pode contar comigo aí no que precisar. É muito bom. Ah.  
**Rudolfo Borges Oliveira:** Manda Ка.  
**Erika Miwa Takahama:** Outro ponto, Lucas, se você quiser ir primeiro.  
**Lucas Souza:** Eu ia, na verdade, lançar uma pergunta aqui para vocês que participaram dos papos de auto. A turma comentou, na verdade, é uma pergunta antes. Esse botão flutuante que você comentou do preciso de ajuda, né, Mateus?  
**Mateus Alcova:** Eh, não é aquilo ali, ó, o botão continuar, no caso. Ah, também isso lá em cima, né?  
**Rudolfo Borges Oliveira:** É,  
**Mateus Alcova:** É,  
**Rudolfo Borges Oliveira:** é essa parte e essa  
**Mateus Alcova:** na verdade, ele nem Isso, ele nem existe, tá? Em prod esse esse botão, tá, Lucas?  
**Lucas Souza:** Ah,  
**Mateus Alcova:** Lá em cima o de interrogação.  
**Lucas Souza:** tá.  
**Mateus Alcova:** Eh, ou existe Duda?  
**Lucas Souza:** Uhum.  
**Mateus Alcova:** Eu acho que não, a gente não implementou, né?  
**Maria Eduarda Neves Correia:** Não, não existe.  
   
 

### 00:38:40

   
**Mateus Alcova:** É, ele é só o header mesmo. Ele ele não é fixo, tá?  
**Lucas Souza:** Uhum.  
**Mateus Alcova:** Ele é ele só o botão que é fixo,  
**Maria Eduarda Neves Correia:** O quê?  
**Mateus Alcova:** se não me engano, ou já já esqueci já.  
**Lucas Souza:** Uhum.  
**Mateus Alcova:** Você lembra,  
**Lucas Souza:** E  
**Mateus Alcova:** Duda? Eu não lembro se ele é fixo ou não.  
**Maria Eduarda Neves Correia:** O que  
**Lucas Souza:** ele.  
**Mateus Alcova:** O header lá em cima.  
**Maria Eduarda Neves Correia:** queer  
**Rudolfo Borges Oliveira:** Mas,  
**Mateus Alcova:** Deixa eu ver aqui.  
**Rudolfo Borges Oliveira:** mas esse esse esses componentes são prontos benefícios, né?  
**Maria Eduarda Neves Correia:** tudo pronto?  
**Mateus Alcova:** Estão É,  
**Rudolfo Borges Oliveira:** Então seria o trabalho de aproveitar ali e adaptar, né?  
**Maria Eduarda Neves Correia:** Uhum.  
**Lucas Souza:** Uhum. É,  
**Mateus Alcova:** eu vi aqui. O header é fixo mesmo.  
**Lucas Souza:** eu a minha dúvida é se ele vai mandar para um atendimento  
**Maria Eduarda Neves Correia:** Ja.  
**Mateus Alcova:** M.  
**Lucas Souza:** ou se ele tem um uma faquinha de alerviço.  
**Erika Miwa Takahama:** Perguntei pro Paul também para a perdão,  
**Maria Eduarda Neves Correia:** Tem.  
   
 

### 00:39:20

   
**Erika Miwa Takahama:** Duda. Pode falar.  
**Maria Eduarda Neves Correia:** Ah,  
**Mateus Alcova:** Вот.  
**Maria Eduarda Neves Correia:** não pode comentar porque o Auto vai ser diferente, né? O nosso ele manda para uma tela geral ali de ajuda da Creditas. Eu posso deixar aqui o link?  
**Lucas Souza:** Mhm.  
**Maria Eduarda Neves Correia:** Pera aí. M.  
**Lucas Souza:** É,  
**Mateus Alcova:** M.  
**Lucas Souza:** a minha pergunta foi porque, se eu não me engano, eu escutei alguém falando que não vai ter atendimento suporte eh focado nessa nessa jornada nova que a gente tá criando, dessa nova esteira pra galera do perfil ouro. Vai ser tudo focado em alto serviço. Se ele manda para uma janela de atendimento, talvez a gente tá quebrando um pouquinho do objetivo da da esteira.  
**Rudolfo Borges Oliveira:** Ah,  
**Lucas Souza:** Aí se for um a serviço, uma faquzinha aí,  
**Rudolfo Borges Oliveira:** eu  
**Lucas Souza:** beleza. Acho que legal ter importante, na  
**Rudolfo Borges Oliveira:** eu não sei se isso aqui realmente faz sentido.  
**Lucas Souza:** verdade,  
**Rudolfo Borges Oliveira:** Eu peguei lá do de benefícios, talvez tenha adaptações ali já na no desenho de Auto Ecot. Imagino que sim, mas eu queria fazer primeiro um depara, sabe?  
   
 

### 00:40:17

   
**Rudolfo Borges Oliveira:** Isso aqui é o que existe hoje e o que a gente tem que trazer para cá e vamos ter que fazer esse mapeamento,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** né? Então, talvez não tenha, não sei a talvez tenha,  
**Lucas Souza:** É,  
**Erika Miwa Takahama:** Existe sim,  
**Rudolfo Borges Oliveira:** mas tem.  
**Lucas Souza:** tem Tem  
**Erika Miwa Takahama:** existe. Ne.  
**Rudolfo Borges Oliveira:** É, e aí existindo isso aqui me aí complica um pouco porque eu acho que essa essa essa ajuda aqui ela tem que ser customizada, né? Acho que o autoecut vai ter a tela de ajuda de autoecut e sei lá, home vai ter a tela de ajuda de home. Então teria que ter uma forma ali de passar essa informação pro componente. Ó, se clicar aqui, você vai ter que chamar esse esse componente. Vai ser um nade, imagino.  
**Lucas Souza:** É, vamos trocar uma ideia com o Raul, talvez, Érica, para entender o objetivo desse desse botão.  
**Erika Miwa Takahama:** É, eu eu perguntei aqui, eu perguntei hoje de manhã,  
**Lucas Souza:** Aí,  
**Erika Miwa Takahama:** tô só esperando a resposta dele. Qualquer coisa já aviso no canal.  
**Lucas Souza:** boa. Ja.  
   
 

### 00:41:09

   
**Mateus Alcova:** Mas pode ser uma própria daí que você recebe o do eh no no wiggate aí fica visível em todo componente assim para  
**Rudolfo Borges Oliveira:** Perfeito.  
**Mateus Alcova:** vocês.  
**Maria Eduarda Neves Correia:** Mas assim, o o componente, o widget, ele não vai pegar só o meio, só o só a parte da tela ali.  
**Mateus Alcova:** Eh,  
**Maria Eduarda Neves Correia:** também vai ser customizado.  
**Mateus Alcova:** então, Duda, ótimo ponto. Esse é um assunto que eu finalizei na semana passada. Eh, tem conversa com Aurélio e tal, a gente deixou o componente muito bem agnóstico. Ele se comporta como uma aplicação mesmo, ou seja, ele tem o header e o footer, eh, ou também ele se comporta como componente. Ah, talvez seja ideal ele, como a gente tá falando de autoecity e tudo mais, talvez seja ideal ele realmente ser uma aplicação mesmo, sabe? Eh, o qual a diferença principal? Eh, ele vai introduzir a parte de rotas, então a se se ele tiver rotas internas vai mudar também na URL, sabe? Eh, a gente consegue,  
**Maria Eduarda Neves Correia:** componente igual de contrato.  
**Mateus Alcova:** então o de contrato ele é um parcel, certo? Lá em Exato.  
   
 

### 00:42:29

   
**Mateus Alcova:** Então, a gente vai ter as duas possibilidades. Isso que tô querendo dizer para você. Mas o indicado é que eles o microfront seja uma aplicação, então que ele já devolva o header e o footer, entendeu? por tá no mono aonde tem vários widgets. Então, ah,  
**Maria Eduarda Neves Correia:** Так.  
**Mateus Alcova:** basicamente essa ideia  
**Rudolfo Borges Oliveira:** E,  
**Maria Eduarda Neves Correia:** Угу.  
**Rudolfo Borges Oliveira:** eu acho que é sentido também, porque, por exemplo,  
**Mateus Alcova:** assim.  
**Rudolfo Borges Oliveira:** aqui nós temos um fluxo onde temificacações, né? Então, dá para ir pra tela de validação de e-mail, dá para ir pra tela de autenticação. Então, o meu continuado deveria saber, né, para onde eu vou, né, encaminhar o usuário para tela que deveria encaminhar. Eu acho que faz sentido tá dentro,  
**Mateus Alcova:** Ah,  
**Rudolfo Borges Oliveira:** né?  
**Mateus Alcova:** boa. E aí ele se comunica as se comunicam via props daí, né, de callback, de sucesso, de erro e tudo mais,  
**Rudolfo Borges Oliveira:** Sim.  
**Mateus Alcova:** o widgin si, né,  
**Rudolfo Borges Oliveira:** Entre eles,  
**Mateus Alcova:** eh,  
   
 

### 00:43:24

   
**Rudolfo Borges Oliveira:** né?  
**Mateus Alcova:** entre eles.  
**Rudolfo Borges Oliveira:** Perfeito.  
**Mateus Alcova:** Eh, mas é isso. Se precisarem de alguma ajuda, gente, isso é tudo novo, tá? Então, é novo até para mim, assim, no sentido de construir isso tudo do zero, assim. Então a gente vai se se ajudando, vai entendendo,  
**Rudolfo Borges Oliveira:** Ah, com certeza.  
**Mateus Alcova:** tá bom?  
**Rudolfo Borges Oliveira:** Não, que já já tá ajudando bastante já,  
**Mateus Alcova:** Sem problema algum.  
**Rudolfo Borges Oliveira:** né? já tá trocando bastante ali a cov, então acho que vai continuar assim,  
**Mateus Alcova:** Aham.  
**Rudolfo Borges Oliveira:** provavelmente.  
**Erika Miwa Takahama:** Até eu queria aproveitar para minha irmão abaixou,  
**Mateus Alcova:** Aham.  
**Erika Miwa Takahama:** mas eu tinha um ponto para trazer, é que eu tava vendo o fluxo aqui dentro do Figma, deixa eu compartilhar a tela. E eu vi que tem uma validação que é logo depois quando você tá eh aqui no eh na tela de código, né, mas ele quer mudar o e-mail. eh tem uma validação para ver se ele já passou anteriormente pela OTP eh e não possui e-mail cadastrado em alfa. E aí isso se se sim vai para essa tela e se não, ela consegue editar o e-mail direto aqui na tela, né?  
   
 

### 00:44:24

   
**Erika Miwa Takahama:** Eh, por que que tem essa validação aqui? Acho que de benefícios também tem isso,  
**Maria Eduarda Neves Correia:** Isso.  
**Erika Miwa Takahama:** né?  
**Maria Eduarda Neves Correia:** O nosso é assim, só que não vai para essa tela porque a gente não tem essa tela, vai para aquele link que eu mandei aqui.  
**Erika Miwa Takahama:** Ah, tá.  
**Maria Eduarda Neves Correia:** E aí,  
**Erika Miwa Takahama:** Ah.  
**Maria Eduarda Neves Correia:** se ele, qual que é o caso que ele pode mudar o e-mail? É que ele não tem o cadastro na Creditas validado. Então, o que que a gente verifica? a gente verifica se ele não tem uma conta do tipo personal com o verified true lá na estrutura de person. Então, se ele não tem isso aí, ele consegue mudar porque ele preencheu esse meio, ele colocou ali pra gente, a gente não trouxe esse dado mascarado da nossa base porque não existia na nossa base. Então, esse é o único momento que um cliente pode alterar quando ele é um cliente novo e não tem esse dado verificado.  
**Erika Miwa Takahama:** Entendi. Tá. E aí, se ele já foi verificado antes, ele tem que entrar em contato com o suporte e aí mudar.  
   
 

### 00:45:25

   
**Maria Eduarda Neves Correia:** Daí ele é redirecionado para essa tela que eu mandei. E essa tela ele é redirecionado a mudar pelo app.  
**Erika Miwa Takahama:** Ah,  
**Maria Eduarda Neves Correia:** E aí quando o cliente consegue ele troca pelo app.  
**Erika Miwa Takahama:** tá.  
**Maria Eduarda Neves Correia:** Só que nem sempre eles conseguem porque às vezes tá cadastrado lá um e-mail que ele não tem mais acesso ou o telefone que também não tem acesso e não tá logado no app. da ele não consegue logar. Daí sim ele ele é redirecionado pro suporte.  
**Erika Miwa Takahama:** verdade.  
**Rudolfo Borges Oliveira:** Então isso que o comentário do Lux exatamente isso que eu comentar.  
**Erika Miwa Takahama:** M.  
**Rudolfo Borges Oliveira:** Eh, tem que tem que tem que conversar para eles se faz sentido essa regra, porque hoje a gente já tem account recover na web, né? A gente tá terminando a entrega e independente se ele já já passou pelo fluxo de verificação ou não, ele pode entrar no fluxo de de recuperação de conta e fazer a recuperação e voltar novamente para autenticação inicial. Sei. Aí tem a questão da biometria que tem custo, não sei. Mas bom, esse essa tela de ajuda já não faz mais sentido. Acho que nesse no sim deveria encaminhar paraa tela de de recuperação de conta.  
   
 

### 00:46:32

   
**Rudolfo Borges Oliveira:** O não, que eu não tenho certeza.  
**Mateus Alcova:** Cara, que interessante. Tô, eu tô pensando na orquestração disso, porque seria o widgate de, de de authentication que mandaria, que inicializaria o outro widget, né? Eh, da hora.  
**Rudolfo Borges Oliveira:** C  
**Mateus Alcova:** Por isso que eu eu foquei em deixar agnóstico, entendeu? para vocês conseguirem, tipo, trazer um indig dentro de outro e ficar orquestrando dessa forma. Esse é esse exemplo aí talvez você teria que criar uma tela, tipo, e carregar como parcela, sabe, Duda? Tipo, uma tela nova dentro do do de authentication que carrega o esse processo eh como uma outra forma ali no microfronte. Então, interessante, cara. Caraca\!  
**Erika Miwa Takahama:** Eh, tenho questionamentos também aqui, porque se a gente mandar aqui pra parte da do recover, ele vai fazer biometria. Voltou para esse fluxo aqui, ele vai ter que fazer biometria de novo na próxima etapa ali. Ou a gente conseguiria já pular a etapa de biometria que ele vai fazendo nesse fluxo,  
**Mateus Alcova:** Nossa,  
**Erika Miwa Takahama:** sabe?  
**Rudolfo Borges Oliveira:** Não,  
**Erika Miwa Takahama:** Tipo,  
   
 

### 00:47:47

   
**Mateus Alcova:** nossa,  
**Rudolfo Borges Oliveira:** se aí já não sei.  
**Mateus Alcova:** sensacional,  
**Erika Miwa Takahama:** várias regras de eh vai começar a colidir as coisas.  
**Mateus Alcova:** Erica, olha como a ideia usar a plataforma,  
**Erika Miwa Takahama:** Não  
**Mateus Alcova:** realmente o orquestrador de fluxo, ele não deveria eh ele deveria ser inteligente de ver isso, né? Mas é um ótimo ponto. Aí entra a questão de aí eu acho que é meu time que é o orchestration lap lá,  
**Rudolfo Borges Oliveira:** Ja.  
**Mateus Alcova:** né? Eh, aí é ele que coordena isso, tá, Erica? Eh, posso até levar pro time lá sobre esse ponto.  
**Rudolfo Borges Oliveira:** Mas eu não sei porque eu já questionei isso. Eh, qual foi o meu questionamento? Se você altera o e-mail e logo depois você resolve alterar o telefone na coap. Você tem que passar pela biometria duas vezes, mesmo que você faça uma depois da outra. Em pequeno intervalo de tempo, você tem que passar duas vezes pela pelo pela biometria. Então isso é uma questão de segurança ali e tal. E e faz sentido porque mais que tenha um intervalo curto de tempo, pode ter ali um um atacante nesse nesse meio tempo que vai voltar no seu computador e alterar um segundo e meio.  
   
 

### 00:48:57

   
**Rudolfo Borges Oliveira:** Então é complicado, né? Eh, afirmar que aquela biometria ainda é válida.  
**David Alves Pereira:** Tá.  
**Rudolfo Borges Oliveira:** A gente tem, por exemplo, a gente recebe o BID em person, daria para fazer. recebe o biod in person com bi dá para bater em trust e validar o tempo daquela biometria, né? Então, se eu fiz a biometria, sei lá, fiz sente a biometria, eu não não faria sentido refazer essa biometria lá no fluxo de de documento de biometria, né? Acho que é biometria, mas eu não sei se vai passar para segurança.  
**Erika Miwa Takahama:** Pensando em experiência, eu acho terrível fazer duas biometria,  
**Rudolfo Borges Oliveira:** Sim,  
**Erika Miwa Takahama:** uma depois da outra, né?  
**Rudolfo Borges Oliveira:** sim.  
**Erika Miwa Takahama:** Mas eu entendo o ponto de segurança.  
**David Alves Pereira:** É, eu ia, o Rodolfo comentou, mas eu já ia comentar exatamente isso, né? A biometria ela é feita para confirmar de que aquela pessoa realmente tá fazendo aquilo. Tipo assim, eh, eu realmente vou contratar esse empréstimo. Então, faz aqui essa biometria, põe seu rosto aqui e fala que é você que tá fazendo, entendeu? meio com assinatura assim de que de fato é você que tá fazendo.  
   
 

### 00:49:58

   
**David Alves Pereira:** Então eu acho que não vai ter por onde escapar e vai ter que fazer de novo mesmo.  
**Rudolfo Borges Oliveira:** Isso é bom ponto. Acho que dá até para Foi um bom ponto do David. Dá até para poder, dá até para direcionar biometria ao fluxo, né? Essa biometria aqui é para recuperação de conta. Essa aqui é para confirmar o teu empréstimo. Bom, vamos voltar aqui. Ah, o documento. Eu acho que eu coloquei aqui adicional foi o repole que a que a Duda compartilhou comigo e eu comecei a fazer um estudo em código só pra gente ter uma noção ali mais ou menos do tamanho de como quantidade de telas. Então isso aqui é mais voltado mesmo pro pro código. Então os points que nós temos ali e eh como funciona, acho que o fluxo de OTP, geração de token, etc. Eu tentei também fazer o meu ampliamento, mas dá para melhorar a forma como tá eh como foi representado aqui no documento, porque foi muito rápido. Comecei na quinta-feira, então não deu para melhorar muito aqui o o como foi exibido, né? Mas dá dá o norte pelo menos ali do do componente e por onde começar. Acho que é isso aí.  
   
 

### 00:51:14

   
**Mateus Alcova:** Muito top, Rodolfo. Eu acho que, cara, vai ser extrema importância pela pelo fato do prazo curto. Acho que um diagrama de sequência ali primordial, né,  
**Rudolfo Borges Oliveira:** Eu vou até revisitar depois dessas conversas ali,  
**Mateus Alcova:** cara?  
**Rudolfo Borges Oliveira:** vai para alterar um detalhe outro ali que que acho que não tá fazendo sentido agora. Aí eu aí, Lucas, eu acho que dá, cara, já para criar algumas tesques, algumas, na verdade, na criação do repositório, tem esse ponto que o que o que o Mateus comentou, né, de criar ali o template, né, para ser utilizado por todos os outros componentes e a gente vai acabar criando ali para usar no nosso eh a gente não sei o que foi que ficou definido com relação à tela de dados cadastrais, agora eu não lembro. se a gente segue ou não com ela.  
**Lucas Souza:** A gente vai vai pular ela.  
**Rudolfo Borges Oliveira:** Hã, vai pular ela,  
**Lucas Souza:** Vai pular  
**Rudolfo Borges Oliveira:** né?  
**Mateus Alcova:** Pula ela.  
**Rudolfo Borges Oliveira:** Então, entender o que entender ali como vai identificar o usuário se já tá autenticado ou  
**Lucas Souza:** ela.  
**Rudolfo Borges Oliveira:** não, né? Se já for autenticado em algum momento para entrar nesse fluxo ou entrar no fluxo indicar.  
   
 

### 00:52:17

   
**Rudolfo Borges Oliveira:** Então, já tem algumas coisas para gente começar a desenhar já de aí.  
**Lucas Souza:** Boa. Combinado.  
**Rudolfo Borges Oliveira:** Eu posso criando aqui. Você você posso criando, né? Bom,  
**Lucas Souza:** Pode mandar ver agora.  
**Rudolfo Borges Oliveira:** beleza.  
**Lucas Souza:** Agora vou deixar contigo mesmo que aí você consegue detalhar melhor.  
**Rudolfo Borges Oliveira:** Beleza. Beleza.  
**Lucas Souza:** Ja.  
**Maria Eduarda Neves Correia:** Um ponto que eu queria pedir para vocês darem uma olhada é que person ele tem uma verificação lá do Security Contact e se quem tá fazendo aquela request para atualizar o cliente é ele mesmo.  
**Rudolfo Borges Oliveira:** Sim.  
**Maria Eduarda Neves Correia:** E e isso gera os problemas pra gente localmente, porque localmente entre o nosso web e o BFF, a gente não passa pelo Cong. E se a gente não passa pelo Cong, ele não injeta o security context. Então ele sempre fica, ele chega lá em Persum dizendo que é um token, que é que é um internal client e não que é do tipo do usuário que precisa, tá para atualizar.  
**Rudolfo Borges Oliveira:** Sì.  
**Maria Eduarda Neves Correia:** E aí a gente não consegue testar esses fluxos locais. Então a gente fez umas gambiarras aqui no código e meio que pula isso localmente pra gente conseguir testar, mas é algo que precisa ser corrigido em person para as plataformas  
   
 

### 00:53:24

   
**Rudolfo Borges Oliveira:** M.  
**Maria Eduarda Neves Correia:** poderem testar essas esses fluxos normalmente assim localmente que a gente trabalha com a estrutura de monoporrepo, né, e não passa pelo de context.  
**Rudolfo Borges Oliveira:** Eu acho que não é nenhuma correção. Teria que dar uma alternativa para para usar o o person local, né? Porque na verdade essa é uma regra para V2,  
**Maria Eduarda Neves Correia:** Isso.  
**Rudolfo Borges Oliveira:** né? Então essa regra existe e não tem como remover, mas teria que dar uma alternativa a quem tá testando a local.  
**Maria Eduarda Neves Correia:** Uhum.  
**Rudolfo Borges Oliveira:** Agora, com relação ao fluxo de OTP, eu não tenho certeza agora, mas acho que a gente não tem escrita direta em person. A escrita em person, ela vai partir do evento de authentication,  
**Maria Eduarda Neves Correia:** Não,  
**Rudolfo Borges Oliveira:** então acho que não seria um problema pra gente aqui  
**Maria Eduarda Neves Correia:** tá. Eu não sei com quem que tá perso, mas a gente tem que levar isso para essas  
**Rudolfo Borges Oliveira:** com a gente  
**Maria Eduarda Neves Correia:** pessoas.  
**Rudolfo Borges Oliveira:** mesmo.  
**Lucas Souza:** com a gente.  
**Maria Eduarda Neves Correia:** Bom, é isso aí.  
**Mateus Alcova:** tá falando com as pessoas certas agora.  
**Rudolfo Borges Oliveira:** Tá falando mal de sem saber.  
   
 

### 00:54:24

   
**Rudolfo Borges Oliveira:** Ah, esse negócio não presta.  
**Maria Eduarda Neves Correia:** Resolvam,  
**Lucas Souza:** É, vamos ver aqui essa galera de person aí.  
**Maria Eduarda Neves Correia:** por favor.  
**Rudolfo Borges Oliveira:** Uma porcaria desse galera não faz nada,  
**Lucas Souza:** Tem que arrumar o negócio,  
**Maria Eduarda Neves Correia:** Eu fiquei ali,  
**Mateus Alcova:** Não funciona.  
**Rudolfo Borges Oliveira:** não funcionou.  
**Lucas Souza:** cara.  
**Maria Eduarda Neves Correia:** ó, falando com Aurélio uns três meses, ele me ignorando sobre isso.  
**Rudolfo Borges Oliveira:** Não funciona, não presta.  
**Maria Eduarda Neves Correia:** Não funciona,  
**Rudolfo Borges Oliveira:** Aí,  
**Maria Eduarda Neves Correia:** ninguém me ajuda.  
**Lucas Souza:** Uma  
**Rudolfo Borges Oliveira:** bom, é só falar com o Lucas  
**Maria Eduarda Neves Correia:** Bom,  
**Rudolfo Borges Oliveira:** agora.  
**Maria Eduarda Neves Correia:** bom, eu nem tô mais em benefícios, né? Isso não me impacta agora, mas vai impactar no futuro, com certeza.  
**Lucas Souza:** hora vai  
**Rudolfo Borges Oliveira:** Em abril, 6 de abril vai começar a impactar.  
**Maria Eduarda Neves Correia:** Uma hora.  
**Lucas Souza:** chegar.  
**Rudolfo Borges Oliveira:** Ah, não. Serra fina.  
**Maria Eduarda Neves Correia:** Nunca se sabe para qual time eu vou depois.  
**Rudolfo Borges Oliveira:** Boa. Então é isso, pessoal, quando chegamos ao tempo aí, não sei se tem mais algum ponto adicionar.  
**Mateus Alcova:** Top, galera,  
**Rudolfo Borges Oliveira:** Beleza aí,  
**Mateus Alcova:** acho que é isso. É, é tudo novo.  
**Rudolfo Borges Oliveira:** mãe.  
**Mateus Alcova:** Acho que vamos juntos aí construir algo bacana. Acho que é repo tipo semana passada criada,  
**Rudolfo Borges Oliveira:** Boa.  
**Mateus Alcova:** entendeu? Tipo isso. Bora lá.  
**Rudolfo Borges Oliveira:** Boa.  
**Mateus Alcova:** Uh.  
**Rudolfo Borges Oliveira:** Aí, cara, eu vou começar a puxar essa tesque ali do do template.  
**Mateus Alcova:** Não, claro, tranquilo. Bora. Acho que mais se basear no que foi feito lá em benefícios mesmo e e criar ele sharid ali pro pro mon. Acho. Bora que bora. Sim. Tá bom.  
   
 

### A transcrição foi encerrada após 00:56:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr