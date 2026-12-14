# **ð Observações**  

 set. 3, 2026

## **Account & Persons**

convidado [Washington Da Silva Florentino](mailto:washington.florentino@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Charley Oliveira](mailto:charley.oliveira@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Vitor Nascimento](mailto:vitor.nascimento@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com)

Anexos [Account & Persons](https://calendar.google.com/calendar/event?eid=MTEyYWhscWdiZnVndDBkbGo1aHJoM2thcW4gY2hhcmxleS5vbGl2ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?usp=drive_web&tab=t.66jm5xhgwjwf) 

  
  

### **Resumo**

O encontro definiu a centralização no serviço de pessoa e a reestruturação das responsabilidades de indivíduos.  
  
**Arquitetura de dados centralizada**  
Foi estabelecido o consenso de utilizar o serviço de pessoa como fonte única da verdade para dados cadastrais. A adoção de chaves naturais simplifica o relacionamento entre sistemas e reduz a fragmentação de registros.  
  
**Performance e domínios técnicos**  
A necessidade de performance transacional exige que o domínio de comunicação mantenha índices locais, desvinculando a gestão de contatos da estrutura de pessoa. A independência entre domínios evita sobrecarga operacional e bloqueios desnecessários.  
  
**Remodelagem de serviços**  
Decidiu-se remodelar o serviço de indivíduos para suportar demandas de alta performance e flexibilidade de identificadores compartilháveis. Esta estratégia permite o envio de mensagens sem dependência rígida de cadastros completos prévios.

  
  

### **Decisões**

## **Alinhada**

  - **Uso do PDP para anonimização** A plataforma Personal Data Privacy (PDP) será adotada como orquestrador para o desligamento de login e anonimização de dados, substituindo o processo manual de tickets para o jurídico e endpoints diretos de autenticação.
  - **Persons como fonte única de verdade** A plataforma 'Persons' foi estabelecida como a fonte de verdade definitiva para os dados de contatos, enquanto plataformas periféricas, como a de Comunicação, replicarão localmente apenas as informações necessárias para garantir performance.
  - **Remodelagem da plataforma Individuals** A plataforma 'Individuals' será mantida, mas remodelada para atuar como um agregador e sidekick da 'Persons', removendo restrições que atualmente bloqueiam fluxos de comunicação e cadastro.
  - **Discussão prévia do esquema do banco** O esquema do banco de dados da Individuals deve ser discutido como um pré-requisito obrigatório antes de qualquer implementação de mudanças de responsabilidade.

  
  

### **Próximas etapas**

  - \[Washington Da Silva Florentino\] Finalizar Estudo Optout: Concluir o estudo sobre a aplicação da regra de optout na plataforma de comunicação. Finalizar uma versão consolidada em conjunto com o Carlos até a semana que vem.
  - \[Washington Da Silva Florentino\] Proposta de Mudanças: Compilar as informações discutidas para criar uma proposta de mudança nas responsabilidades da Individuals.
  - \[Washington Da Silva Florentino, Renato Zannon\] Discutir Banco de Dados: Analisar e discutir o esquema do banco de dados da Individuals antes de iniciar a implementação.

  
  

### **Detalhes**

  - **Status do desenvolvimento de consentimento**: Carlos Gabriel Sluzala informou que a interface de programação de aplicações (API) relacionada ao serviço de consentimento está praticamente construída e pronta para implantação em produção, restando apenas o suporte a feedbacks para possíveis melhorias.
  - **Estudo sobre o mecanismo de opt-out**: Washington Da Silva Florentino está finalizando um estudo sobre a aplicação do opt-out no domínio de comunicação, prevendo concluir a versão final em colaboração com Carlos Gabriel Sluzala até a próxima semana.
  - **Responsabilidade entre serviços de pessoa e indivíduos**: Washington Da Silva Florentino e Vitor Nascimento discutiram a divisão de responsabilidades entre o serviço "person" (pessoa) e o serviço "individuals" (indivíduos), avaliando se a "person" deveria atuar como um agregador central de informações, enquanto serviços específicos, como o de comunicação, gerenciam contatos e outras particularidades técnicas ([00:01:32](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.fwimsou46bu1)).
  - **Uso de chaves naturais para identificação de contatos**: Carlos Gabriel Sluzala sugeriu que os contatos sejam acessados via chaves naturais, em vez de identificadores internos, para simplificar o relacionamento com outras plataformas e evitar a complexidade de criar relações com cada sistema ([00:03:14](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.83q8hutp1a3g)).
  - **Anonimização de dados e desativação de login**: Vitor Nascimento propôs utilizar o "personal data privacy" como um orquestrador sistêmico para anonimização e solicitações de desligamento de login, em vez de depender apenas de tickets enviados ao departamento jurídico, visando reduzir a carga operacional ([00:04:27](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.3u4euf83hvej)).
  - **Arquitetura de entrada única para clientes**: Vitor Nascimento debateu a criação de um ponto central de entrada de dados para clientes ("person"), onde ocorreria uma coreografia de distribuição de informações para outros serviços (como "individuals" para contatos ou sistemas de empréstimo para renda), evitando a criação fragmentada de registros ([00:05:52](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.3qga9x39tie9)).
  - **Simplificação da estrutura de dados**: Renato Zannon defendeu a simplificação dos pontos de entrada e a redução da fragmentação arquitetural, questionando se o serviço de indivíduos é realmente necessário ou se ele poderia ser uma denormalização da busca em "person" ([00:10:22](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.hgl4n27mezkx)).
  - **Centralização em "person" como fonte da verdade**: Carlos Gabriel Sluzala e Renato Zannon concordaram que a centralização em "person" é o caminho ideal, notando que novas arquiteturas de alta e benefícios já estão adotando "person" como base, o que deve mitigar a fragmentação atual ([00:11:56](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.e62antbgoz2n)).
  - **Armazenamento de metadados de comunicação**: Washington Da Silva Florentino e Renato Zannon discutiram o desafio de manter dados específicos de comunicação, como tokens de notificações push, sem sobrecarregar o serviço de "person" ou criar acoplamentos indesejados ([00:15:00](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.cu0j6oooa3z3)).
  - **Gerenciamento de identificadores de contato**: Renato Zannon e Vitor Nascimento analisaram formas de gerenciar contatos específicos de comunicação (como tokens de dispositivo) dentro de "person" ou como extensões de indivíduos, mantendo o controle sobre quem pode manipular esses dados ([00:16:41](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.vu5v0pdylpgo)).
  - **Performance e busca reversa de contatos**: Vitor Nascimento e Renato Zannon destacaram a dificuldade da busca reversa (identificar uma pessoa através de um telefone ou dispositivo) e a necessidade de o serviço de comunicação manter índices locais de performance, dado que "person" não possui requisitos de performance compatíveis com as demandas de alta transacionalidade da comunicação ([00:20:32](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.4wx6nhk0zkro)) ([00:24:04](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.pfcwtkhvww82)).
  - **Independência de domínios entre comunicação e "person"**: Chinnon Santos reforçou que o serviço de comunicação não deve precisar saber quem é o dono de um contato, mas sim consultar "person" para obter as informações necessárias e utilizar seus tokens de integração locais (como WhatsApp da Meta) para realizar o envio, mantendo a responsabilidade do domínio de comunicação restrita à integração e não à gestão da identidade do cliente ([00:29:50](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.3ejhga2gzage)).
  - **Remodelagem do serviço de indivíduos**: Washington Da Silva Florentino concluiu que a melhor estratégia é remodelar o serviço de indivíduos para que ele suporte a performance de comunicação, respeitando "person" como fonte da verdade, sem que isso bloqueie disparos de campanhas ou gere carga excessiva em "person" ([00:33:26](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.wzuw7l7s8k)).
  - **Abordagem de API em dois níveis**: Renato Zannon sugeriu a possibilidade de implementar uma API de dois níveis, sendo uma a nível de "person" e outra a nível de contato, para oferecer flexibilidade em diferentes casos de uso, como campanhas de marketing ou cobrança, sem exigir que cada contato esteja necessariamente sincronizado em "person" previamente ([00:36:26](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.xhdjxr9zp5ts)).
  - **Remoção de bloqueios em "individuals"**: Vitor Nascimento explicou que, ao remover restrições rígidas no serviço de indivíduos, seria possível habilitar mensagens "avulsas" (enviar para um e-mail ou telefone sem necessariamente ter uma pessoa completa cadastrada), realizando apenas o registro da intenção de envio e fazendo o vínculo ("append") posteriormente, se necessário ([00:42:13](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.6vj7d46mwmdf)).
  - **Migração para identificadores compartilháveis**: Vitor Nascimento apontou a necessidade de migrar identificadores de CPF, e-mail e telefone para um modelo de "identificadores compartilháveis" (similar ao que já é feito para CNPJ), permitindo que um mesmo contato seja associado a múltiplos indivíduos ou que um indivíduo possua múltiplos contatos, facilitando a maleabilidade necessária para operações de comunicação ([00:46:14](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.lsu0oi3chf84)).
  - **Conformidade com o consentimento e desativação de login**: Charley Oliveira e Renato Zannon discutiram o controle de opt-in e desativação de login, com Renato esclarecendo que, para desativar logins de forma produtiva, a recomendação é reagir a eventos via "personal data privacy", em vez de usar endpoints de autenticação, que devem ser restritos a casos excepcionais de suporte ([00:55:58](https://docs.google.com/document/d/1F9u_poLonsKdP56_7Hxr5pGK-CNmlzjF9vIcA90fgZc/edit?ouid=108913238464406425154#heading=h.jzh0prl4jbd5)).
  - **Proposta de Mudanças nas Responsabilidades do Projeto Individuals**: Washington Da Silva Florentino planeja compilar as informações discutidas durante a reunião para elaborar uma proposta de alteração nas responsabilidades relacionadas ao projeto "Individuals", com o objetivo de promover uma discussão posterior sobre o tema . Renato Zannon manifesta concordância, reforçando que essa conversa sobre a estruturação de responsabilidades deve ocorrer de forma prioritária .
  - **Planejamento do Esquema do Banco de Dados do Projeto Individuals**: Renato Zannon enfatiza que, antes de iniciar qualquer fase de implementação, é essencial realizar uma discussão técnica sobre o esquema do banco de dados do projeto "Individuals" . Renato Zannon se coloca à disposição para colaborar com essa análise, e Washington Da Silva Florentino aceita a contribuição para essa etapa futura .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=pWKRJegsNpdgF9qvET4uDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 3, 2026

## **Account & Persons - Transcrição**

### **00:00:00**

  

**Carlos Gabriel Sluzala:** tá na parte de desenvolvimento, é, é, não sei se eu já comentei, mas a gente pausou até onde deu para ir, né, com o que a gente tinha da parte de consentimento. Então, a gente fica mais, eu fico mais na guarda de feedback assim, se faltar alguma forma de consumir, se a gente precisar melhorar, mas a PI ela já tá basicamente construída, né? Lá, o serviço já tá lá. Só vai faltar depois a gente mandar pra produção. Esse teu robô é engraçado.

**Charley Oliveira:** Foi mal. Ah.

**Washington Da Silva Florentino:** eh aqui do lado de communication, eh, a gente tá tá vendo duas frentes, né? Eh, uma frente é tá bem relacionada ali com a questão de opt. Eh, eu tô finalizando ainda o estudo ali de como que essa eh esse optout vai ser aplicado aqui do lado de communication. Eh, eu tô conversando muito assincronamente com o Carlos ali referente a isso, eh, mas eu pretendo finalizar o o estudo e fechar uma uma versão ali com ele, se der, estourando até no máximo semana que vem. Eh, por outro lado, em paralelo, o Vitão, eh, não sei se você vai querer trocar uma ideia sobre aquele ponto, Vitão, eh, a gente trocou uma ideia essa semana ali muito, foi uma ideia muito boa até, eh, referente a,

  
  

### **00:01:32**

  

**Washington Da Silva Florentino:** talvez uma visão ali de responsabilidade ali da person, eh, gestão de contatos e outros outros pontos que podem tá eh atrelados a a person e qual que seria a responsabilidade mesmo da person e talvez até definir um pouco uma responsabilidade mais definida ali da individuals ou outros serviços ali que agregam eh informações na person. Eh, e meio que os dados ficam replicados entre as duas plataformas, né? Eh, muito no ponto de eh a person ela ser um talvez eh em uma visão ali de futuro, a person ela ser um agregador de eh de informações do do da entidade pessoa, mas ela não ser responsável por todas as informações que que essa entidade possui. Então, por exemplo, eh, no caso mais específico de communication, que a gente faz a gestão de contatos, eh, a person ela conhecer a identificação dos contatos que ficam guardados aqui em communication, mas essa gestão para a gente ter uma melhor um melhor controle e Yeah. ter os dados mais centralizados em uma plataforma só, eh, ficar aqui do lado de communication. Eh, mas isso é uma uma ideia ainda, a gente tá bem no papo inicial. Eh, eu eu e o Viton, a gente tá conversando bastante sobre isso.

  
  

### **00:03:14**

  

**Washington Da Silva Florentino:** Vitor conseguiu dar uma olhada um pouco mais com mais afinco nesse ponto. Eh, mas se for o caso, a gente pode começar a discutir referente a isso também.

**Carlos Gabriel Sluzala:** Eu vou comentar bem rapidinho. Eu só eu só acho que a gente não tem que ter, tudo bem, a plataforma ter um identificador pro contato, eu acho que isso aí não tem problema, mas eu acho que esses contatos eles deveriam ter ser acessados via chave natural mesmo. O próprio contato ser a forma de identificar ele, eu acho que facilitaria muito as coisas. Você colocar o identificador, você acaba tendo que criar relacionamento com todas as outras plataformas. Eu acho que é mais complexo, talvez a chave natural, que é a maneira que que o Optin, eh, a Page Optin já tá trabalhando, é mais fácil de lidar.

**Washington Da Silva Florentino:** Вот.

**Carlos Gabriel Sluzala:** Ela tem o identificador interno, mas é um identificador interno. É mais para, enfim, para pra própria plataforma conseguir trabalhar dentro, mas não que esse identificador seja a ideia expor ele e ser utilizado por outro serviço, sabe? Yeah.

**Renato Zannon:** quer comentar primeiro, Vitão. Depois eu depois eu passo mais impressões.

  
  

### **00:04:27**

  

**Vitor Nascimento:** Deixa eh só eu fazer um overview aqui. Eh, na última gente tinha falado de dois pontos, né? a gente tinha falado eh sobre anonimização de de dados, que foi o problema que até não sei se o rapaz tá por aqui, acho que não, eh, que gerava ticket para legal e a gente tinha que fazer esse ticket e tinha uma alta quantidade de ticket de anonimização, porque o cara queria, na verdade, desligar o login, mas não tinha como fazer isso, tá? Aí eu tava dando uma estudada no personal data privacy, que é o cara que faz isso, né? Ele é meio que um orquestrador ali, ele recebe esse esse esse dado, faz algumas validações e aí ele publica numa fila que aí o o Alf lê, o Erns lê, uma galera existion lê e tal, não sei o quê, todo mundo lê aquele carinha ali e diz:"Eita, esse cara que eu preciso anonimizar e tal". Ah, e aí eu acho que o o modelo de desligar o login tem que ser por aí, por dentro desse cara aí, de tipo não necessariamente ser um um ticket para legal, mas uma coisa mais sistêmica mesmo de do cara, ah, eu quero desligar meu login. Você quer desligar o login ou você quer tirar seus dados de dentro da empresa?

  
  

### **00:05:52**

  

**Vitor Nascimento:** Ah, não, eu quero só desligar o login, tá? Beleza, a gente faz e fazer esse esse cara por dentro desse ponto aí, porque ele já tem as validações, ele vai poder ter ali o o controle de, ah, você pode desligar, você não pode, etc e tal, e fazer isso de maneira sistêmica para reduzir essa quantidade de ticket, né, que eu acho que o problema maior no geral é esse. né? Quanto ao ponto que a gente conversou ali, o Tom e eu sobre a Person era justamente vendo esse esse modelo de de coreografia que o que o PDP faz, eh, para tentar ter uma entrada de dados única pra gente poder ter um modelo que referencia persona, eu fiz um uma busca aqui com com a ajuda do Cláudio e tô amadurecendo esse esse modelo, mas tirando, achando só de referências à base que existem, que tem coisas de cliente que moderam clientes, acho que tem umas sete ou são oito eh aplicações que fazem essa referência. Se a gente for colocar a nível de de aplicação, a nível de serviço, vai para 14, vai para não sei quanto, porque aí tem as request de entrada e tal, não sei o quê. Mas a questão é justamente essa. Eu não sei onde é que o cara que como é que a galera tá criando no Hermes e porque tá criando no Hermes.

  
  

### **00:07:38**

  

**Vitor Nascimento:** Eu não sei o que é que tá sendo criado em person porque tá sendo criado em person porque às vezes é diferente o que tá em Persons. Então, o modelo que eu tava conversando com o Tom era e se a gente tivesse um ponto central de entrada desse desse cliente enquanto pessoa? Ah, se esse cara é uma pessoa, beleza, eu tenho que colocar ele aqui e a persona essa essa coreografia de dizer:"Gente, chegou uma pessoa aqui, publiquei, aí eu sou indivíduo, opa, dessa pessoa eu quero os contatos. Me dá o contato aqui para mim. Aí, sei lá, loan, aí eu preciso da renda dele, tá? Me dá aqui a renda e cada um pegar a parte que precisa de si. E aí a gente teria esse dado e todo mundo teria referência paraa person chegar na individual. Individual pelo menos hoje assim, né? Eu consigo ter um identificador da person. dizer, não, esse esse esse dado aqui que eu peguei veio daquela person lá e se porventura alguma coisa trocar lá, é a mesma coisa, publica novamente e aí a gente pega novamente, porque aí a gente poderia dizer pra empresa inteira, gente, cadastra é Alo.

**Washington Da Silva Florentino:** M.

**Vitor Nascimento:** E aí, como toda regra tem sua exceção, né?

  
  

### **00:09:01**

  

**Vitor Nascimento:** Ah, e se o cara for só um contato, ele não for uma pessoa, aí a gente vai ter que ter esses esses subterfúgios de como é que como é que a gente faz isso. Mas o o modelo que a gente tava conversando e amadurecendo era basicamente esse. Era e se todo mundo que cadastra qualquer coisa não precisasse conhecer, sei lá, o Hermes para cadastrar contato, o não sei quem para cadastrar renda ou não sei quem para cadastrar não sei o quê, fosse cadastrado no modelo de pessoa e aí ele coreógrafa, coreografa isso paraas outras aplicações. Aí eu tô tentando amadurecer isso, só que como eu tô naquele rolo de web socket e tal, não sei o quê, não consegui dar muito muito andamento, mas era isso aí que a gente tava trazendo para para discussão essa semana. M.

**Renato Zannon:** Eu eu acho que o espírito tá no lugar certo, tá, Vitã? Eu acho que de fato a gente tem que simplificar e simplificar os pontos de entrada e os pontos de modificação. Eh, acho que a gente tem uma uma arquitetura muito fragmentada com relação a esses dados. Concordo que, sei lá, vejo pouco motivo pelo qual a gente deveria, por exemplo, pedir para alguma, para alguma aplicação conhecer a individual para fazer alterações ali diretamente versus em person, né?

  
  

### **00:10:22**

  

**Renato Zannon:** Eh, mas eu colocaria mais um mais um tweak aí, cara, que é eu quanto mais eu reflito, mais eu tenho na dúvida do quanto a gente precisa da individual de fato, tá? Eh, sei que tem alguns usages em que a gente quer falar do tipo, quero enviar um p notification pro víor e é independente, eu eu não necessariamente quero ser o dono desse contato e talvez o exemplo ali da da chave natural, né? Porque aí implica eu, cara, ter uma uma informação ali que é puramente paraa comunicação e é chata de fazer tracking de modo distribuído. Eh, mas talvez isso por si não seja suficiente para justificar a existência da individual como ela é hoje, né? Com aquele s complexo, com aquelas regras de unificação e tal. Eu não sei se a gente não tá falando só de cara uma denormalização de persicar a busca e acabou, sabe? Eh, a ao invés de ser um sistema separado com regras de negócio separadas e tal, cara, às vezes a tudo que eu deveria estar lidando na íris é me envia um e-mail para esse endereço aqui ou me envia um e-mail para essa pessoa, eh, sendo que essa pessoa pode ser um personaginho, um CTF, enfim. E eu me basearia única e exclusivamente do que veio de Persons para conseguir responder isso, tá?

  
  

### **00:11:56**

  

**Renato Zannon:** ao invés de eu ter uma base separada, eh que eu tenho que manter eh ten que saber a lógica de negócio dela para saber se ela aceitou ou não determinada mudança, se foi sincronizada, se não foi. Eh, eu acho que a base ela pode fazer sentido do ponto de vista de performance, mas não para ela colocar requisitos adicionais diferentes do que a gente tem em Pér. Eu acho que a complexidade hoje é muito grande.

**Carlos Gabriel Sluzala:** Eu eu concordo. Eh, eu não tenho tanto contexto assim historicamente aqui dentro, mas eh a impressão que eu tenho e eu acho que é muito que a gente conversou já em outro momento lá, é que Persons não foi adotado o suficiente para que isso daí fosse uma realidade. Eu acho que ficaria muito mais simples. E nosso único problema que a gente já tá tratando agora é questão de entrada de usuários anônimos. Só assim, ele passou um contato, a gente não consegue identificar, atrelar ele com uma pessoa porque ele não existe ainda. E seria o nosso único problema, o problema de comunicação, de anonimização e tudo mais. Se tivesse centralizado em persons tava resolvido. Eu acho que a gente não a gente teria algo direto em persons para fazer o o esquecimento desse desse usuário ou daí seria só realmente colocar um false lá em account para ele não logar mais e e tudo estaria resolvido.

  
  

### **00:13:19**

  

**Carlos Gabriel Sluzala:** Só que como tá fragmentado, igual não colocou, cada coisa tem bases que estão fora de que não são não usa persons, aí a gente tem um problema maior, né? Eu acho que não tem nada a ver com a optin aqui. Optin é algo acho que até mais simples de resolver. O problema é só centralizar tudo em person, se for o caso, e e usá-la só de lá, né? Yeah.

**Renato Zannon:** Pô, é, a gente historicamente não adotou persons, mas está adotando agora, né? A nova esteira de alta é toda baseada em persons. Eh, e em seguida home também vai ser adaptado para ser assim benefícios usa largamente peçons também já consignado. Então, eh, eu acho que isso tá mudando. Então, e essa fragmentação ela tende a naturalmente cair por conta dessas arquiteturas que já estão acontecendo.

**Washington Da Silva Florentino:** É, é nesse contexto assim de domínio e e centralização lá em Person, a gente teve vi eh a gente sempre tem ali essa discussão ali referente a à redução de responsabilidade da individual eh com base no que compete do que tá ali em person, né? Eh, e, eh, me bati um só um pouco de receio eh de como que a gente conseguiria controlar essas particularidades de contato que a gente tem hoje, por exemplo, Oh. O Zanon comentou ali.

  
  

### **00:15:00**

  

**Washington Da Silva Florentino:** Eh, beleza, eu tenho o contato do Zanon, eh, eu quero mandar um p notification para ele. Beleza. Eh, como que eh centralizando em persona, eh, definir o domínio específico de push, por exemplo, e gerenciar esse esse identificador ali e via Person aqui na plataforma, porque entendo que esse dado, como ele vai ser utilizado somente aqui em plataforma, eh, faz sentido ele tá aqui. Eh, mas como que a BU eh geren eh gerenciando esse dado aqui eh poderia chegar até esse dado para poder fazer o envio de de um push pro pro Zanon, eh qual que seria o desenho ali eh mais específico ali de person para evitar talvez um transbordo de domínio ali para pra communication e communication evitar um transbordo de domínio ali pro pro pra person, sabe? Eu eu acho que esse tá sendo um dos desafios assim para pra gente e pensar em c foi foi um dos motivos que a gente pensou em centralizar aqui, sabe, o o contatos, porque eh evitaria essa replicação de regras ali entre serviços, mas mas eu entendo o ponto eh de que se person vai ser a porta de entrada e de gerenciamento ali, facilitaria mesmo a gente ter um único serviço que lidasse com isso, sabe?

  
  

### **00:16:41**

  

**Renato Zannon:** Cara, eu vejo duas possibilidades. Eh, uma delas é falar:"Tudo bem, a gente vai conviver com essa esquisitice de uma informação de person notification tá em person, por exemplo, e aí talvez a gente tenha que introduzir regras específicas lá para que isso só possa ser manipulado pela plataforma de comunicação, tá? Eh, já tem exemplo disso, por exemplo, tem eh os dados, os dados de autenticação estão em personados do que vem do authentication. E ninguém pode alterar, mas tá lá intera consulta, cara. A gente pode introduzir, eu não colocaria no contato solto como os outros contatos são hoje, tá? Isso eu concordo que seria bagunça. A gente não quer ninguém pegando lá o o o token do Fire Base e enviando aleatoriamente um e-mail para um um um post notification para pessoa. A gente quer ter um nível de controle. Então eu poderia colocar em Persum, assumindo que eu tivesse uma nova funcionalidade em Persum para isso, certo? seria uma opção. Eh, outra opção é, cara, a gente vai falar que esse tipo de dado especificamente ele é gerenciado pela plataforma de comunicação, só que fazendo referência a térme. Então, pensando na na individual, por exemplo, como uma pequena extensão de persons, não uma eh não algo que compete com persons.

  
  

### **00:18:01**

  

**Washington Da Silva Florentino:** F.

**Renato Zannon:** Então, eu tenho um person ID que referencia determinado device token que é gerenciado pelo pelo indivíduo, sabe? Do mesmo jeito que os contatos são referenciados eh com persons, o que muda é a forma de entrada. Aí eu acho que vai mais num detalhe de implementação aqui, tá? que é mais simples ou não, eh, dado que é um uma informação que só vai ser relevante para a plataforma de comunicação.

**Washington Da Silva Florentino:** О.

**Carlos Gabriel Sluzala:** Só comentando ponto eu eu gosto da um assim e eu nem sei aí eu posso tá sendo simplista demais, mas eu nem sei se é um seria um problema, porque baseado no que a gente tem hoje lá de que se a gente considera contato, o que que a gente tem? Acho que a gente tem canal, tipo e o valor do contato, né? Canal eh, o tipo, acho que é se é telefone, daí poderia entrar punh, eh, ou melhor, desculpa, o canal, né? se é o canal seria Ph, a gente teria o tipo dele seria pessoal, por exemplo, ou comercial, né? Acho que as as duas opções que tem lá e o valor que seria o device token. Eh, eu acho que a gente pode filtrar essa informação dependendo do canal ali.

  
  

### **00:19:15**

  

**Carlos Gabriel Sluzala:** Ah, por exemplo, não faz sentido tá no backoffice lá a informação lá do do device token dele. Não, não tem relevância nenhuma. Assim como a gente filtra, por exemplo, do tipo account no app, né? a gente não mostra os valores de que ele tem de contato do tipo account, porque ele não vai conseguir alterar, ele não vai conseguir fazer nada com aquilo, não tem por exibir. Então, talvez se encaixaria como contato. Talvez a gente nem precisaria trabalhar tanto, sabe, em colocar em outro lugar. Eu acho que já encaixa bem. E como eu já falei, né, só filtrar ali aonde vai exibir e tal. Eu acho que que seria se encaixa no que tem hoje lá, mas é só impressão.

**Washington Da Silva Florentino:** О.

**Vitor Nascimento:** Aproveitar que o Carlos falou do ponto um, deixa eu falar do dois. Eh, o dois pode ser interessante, visto essas particularidades que a gente tem de alguns canais, incluindo o BSU ID da meta agora, que eu não sei se é um cara que deveria estar na person, visto que ele pode ser modificado por plataforma, ele é um dado que vem dentro do do da mensagem do que o cara passa pelo telefone.

  
  

### **00:20:32**

  

**Vitor Nascimento:** de você mudar de de plataforma, ele vem no no inbound da mensagem, então a gente já faz essa captura e coloca lá. Então tem alguns pontinhos aí que pode ser que a person seja melhor a gente colocar a indivíduo como uma extensão da person, mas eu fico pensando também eh nas possibilidades nas Mas F. flexibilidades que a individual dá para íris, por exemplo, de fazer eh, no caso do push mesmo, pra gente dar um caso real, o cartão do do benefício quando carrega, ele é uma request de push feita a partir do CPF. Isso hoje a gente conseguiria até fazer na person porque ele tem essa essa possibilidade da gente mandar main documentar lá. os componentes dele, pegava o device ID e o token lá e e mandava. Mas, por exemplo, a gente tem campanhas que mandam a o WhatsApp a partir do e-mail e por aí vai. E tem algumas e algumas dessas requests, elas simplesmente não existem na person. Até onde eu conheço, a gente só consegue buscar pelo próprio Person ID e pelo main document. E aí a gente vai entrar naquela questão de tipo eh, BP, pessoal do Business Process, CRM, pessoal que faz campanha e etc e tal, como é que eles teriam acesso a esse dado que que tá lá em persona, essa flexibilidade do cara poder mandar qualquer identificação paraa persona retornar um uma pessoa e E aí a gente entra em outro ponto que eh difere a person é maliporcamento.

  
  

### **00:22:31**

  

**Vitor Nascimento:** Toda vez eu esqueço que tá transcrevendo. Eh de alguma maneira a indivídu consegue pegar esse dado e devolver uma pessoa, por exemplo, telefone. Eh, é um dado que a gente está trabalhando fortemente para que ele seja compartilhável. CNPJ. tem essa questão também dentro do contato, que aí a gente não sabe se como é que isso fica dentro da person, se existe a pessoa jurídica na person, porque tipo na individual a gente criou uma um um identificador específico para guardar eh pessoa jurídica, porque ele pode ser compartilhável entre indivíduos. Eh, e aí o que que acontece quando a gente manda um, por exemplo, se a gente tivesse uma busca por telefone na person, eh, um telefone poderia devolver any persons. Na individual isso não acontece, porque a gente tenta ter o track daquele telefone em tempo real para tá pegando, ah, esse cara tá com esse cara agora, não, agora tá com aquele. É ruim, é ruim, mas isso garante que a gente esteja devolvendo eh a mensagem para aquele indivíduo naquele momento. A mensagem foi mandado para aquele cara, a intenção da mensagem, né? O número 1 2 3 4 tava com Zanon, então eu mandei ali, marquei ali na conversation.

**Washington Da Silva Florentino:** M.

**Vitor Nascimento:** Aquela mensagem foi enviada para aquele contato ali naquele naquele momento e aquela mensagem foi enviada pros anúncios.

  
  

### **00:24:04**

  

**Vitor Nascimento:** Se porventura passar por Charley aquele número ou ele for desabilitado e reabilitado com outro ID, a gente consegue ter essa intenção naquele momento, tá? Aí o os pontos que eu fico pensando em nesse primeiro caso da gente não vamos eh vamos aceitar que a person tem essa gestão de contatos e vamos tentar usar elas prioritariamente dentro da person. é justamente sobre essa, não pela gestão, mas pelo pelo negócio de contatos que a individual tem junto com ela, de entender que, ah, eu não posso devolver dois, eu não posso, o cara fazer uma busca para mim por telefone, como é que eu vou devolver três pessoas que tm o mesmo telefone, eu vou mandar três mensagens, eh, e essa doideira eu vou barrar esses pontinhos aí que que tão meio que resolvidos na na individual. Reage,

**Renato Zannon:** Pô,

**Vitor Nascimento:** meu filho.

**Renato Zannon:** eu eu eu não diria que estão resolvidos, tá? Para mim é a gente

**Vitor Nascimento:** Não, não, não, não. Tão.

**Renato Zannon:** tem

**Vitor Nascimento:** Eles funcionam eh de maneira mamb, a gente não ter creche

**Renato Zannon:** eh eu assim, indivíduo hoje ignora problemas, tá? Eh, então não acho que elas estão resolvidas. Eu acho que essa modelagem tanto do banco quanto da PI fundamentalmente errada, tá?

  
  

### **00:25:34**

  

**Renato Zannon:** A gente não pode assumir que existe uma resposta definitiva única para de quem é esse telefone, do jeito que o cliente da Acredita trabalha, tá? Eh, que é essencialmente eu posso colocar o mesmo telefone em mais de uma pessoa como contato de mais uma pessoa, né? Não dá para fazer essa busca reversa tão trivialmente assim. Eh, qual que é a minha resposta? Eu, assim, de modo geral, eh, eu ainda vejo espaço para indivíduo ao existir por conta das especificidades da plataforma de comunicação, tá? Eh, mesmo que a gente resolva essa questão da unicidade, né? Reveja essa regra de negócio, ensine a plataforma de comunicação a lidar com mais de uma pessoa tendo o mesmo contato de algum jeito, colocando alguma preferência, desambiguação, seja o que for, eh, não acho que faz sentido a gente colocar esse tipo de carga em persons, tá? eh falar, por exemplo, que Personons tem uma busca por telefone. Eh, assim, a resposta muito simples é:"Cara, perf Personals não tem o requisito de performance que a plataforma de comunicação tem, tá, para começo de conversa". Eh, e não acho que essa busca reversa é algo que faz sentido no contexto de persons, né? Eh, eu acho que são necessidades da plataforma de comunicação, quase que exclusivamente.

  
  

### **00:26:56**

  

**Renato Zannon:** E aí ali dentro da plataforma de comunicação você consegue trazer outros metadados. Tava dar chutando uma regra de negócio aqui. Cara, eu posso assumir que determinado telefone é do tom, porque eu falei com o nesse telefone nos últimos 30 dias. Por mais que esse esse telefone também esteja associado com o Vitão do anos atrás, tá? Eh, eu eu poderia ter essa regra de na plataforma de comunicação, eh, mantendo esse índice reverso, né, de busca por telefone, me dando uma lista de, eh, de pers que tem ele associado e com esse metadado de plataforma de comunicação, sabendo para que que ele foi usado, para qu, qual que é preferencial, qual que não é, isso não vejo o problema. Para mim, o problema é a gente ter uma gestão independente da de Persodas. Então eu ir lá e, por exemplo, ah, p\*\*\*, quer saber? Na real eu queria adicionar o Carlos também aqui. O Carlos também pode ser falado com esse telefone, sendo que eu vou lá na Pérsums e Carlos não tem esse telefone lá. Eh, e aí você começa a gerar essas divergências bizarras, né? As coisas podem andar cada um pro seu lado. Isso que é o problema.

  
  

### **00:28:08**

  

**Renato Zannon:** A gente pode ter informação de persama de comunicação, desde que a gente considere Persons como fonte da verdade. E eu não possa ter essa cada um indo pro seu lado.

**Vitor Nascimento:** Não, eu concordo com isso. Eu fiz um design documents há alguns meses atrás, acho que é 86, 85 por aí, que a gente chega justamente nesse nessa conclusão que traz vicissitudes que envolvem comunicação, a gente não consegue não ter um uma base onde a gente possa fazer essa busca. Eh, mas o problema real é porque a gente desconsidera person. Eh, e eu acho que o ponto que que eu falei lá no começo, justamente da gente tentar entender como é que essa orquestração das do da gerência, do dado, de onde é que ele chega, eh, é pra gente ter justamente esse esse modelo mais saudável das coisas estarem em person e pela comunicação a gente bater em person, que hoje é uma coisa também que a gente eh ignora. Por exemplo, se o indivíduo em si tem referência a person, a gente pode ter, a maioria tem, mas a gente não é uma regra dentro da plataforma, existe independente. Vai lá, Chino, desculpa aí fazer esperar cá. Se tiver falando, tá no mudo agora.

**Chinnon Santos:** estão me ouvindo? Alô,

  
  

### **00:29:50**

  

**Washington Da Silva Florentino:** Sì,

**Chinnon Santos:** alô.

**Washington Da Silva Florentino:** sì.

**Vitor Nascimento:** Est ouvindo?

**Chinnon Santos:** Boa, boa. É muito na linha que esse Washington comentou, eh, do problema que até o Washington levantou, como que faz, por exemplo, para colocar o token da integração da do WhatsApp da meta lá em Persons, mas isso é é domínio de communication e tal, tá certo? É domínio de communication e tem que ficar em communication. Communication tem que saber esse detalhe de integração relacionado ao número, mas não a quem aquele número é dono. Então, por exemplo, eh, Communication, chegou lá uma solicitação para Comunication. Eu quero mandar um um um uma mensagem de WhatsApp pro Carlos e o número do Carlos 999999 communication tem o token do 999999, só que eles não sabem que aquele 999 é do Carlos, ele vai lá em Persons, me dá o contato do Chinnon, apareceu lá 999. Communication, como tem um domínio de integração com a meta, ele pega o token que é dele, é domínio dele e envia essa comunicação. Ele não sabia e nem deve saber que aquele 999 é do Chinnon. Então assim, tudo, se eu não me engano, até push não é por pessoa, mas se eu não me engano a instalação do app no dispositivo naquele momento gera um identificador.

  
  

### **00:31:03**

  

**Chinnon Santos:** Então toda vez que o cara reinstala o app é que aquilo muda. Então por exemplo, eu quero mandar uma notificação push para o Chinnon. Que que Comunication vai fazer? Vai bater lá em Persons me dá os contatos do Chinnon. Aí apareceu o número. Opa, eu tenho um token de para enviar push para esse contato. Tenho. Manda. Não tenho. Gera, registra. E eu acho que ele nem precisa eh registrar o ID de Persons. Eh, para communication é só as integrações do identificador daquele contato. Eh, o ID do dispositivo Push, o o número do telefone do WhatsApp e Comunication não deve saber de quem que é aquilo. Ele sempre vai bater Persons. Aí se for questão de performance, cria cash, esse tipo de coisa. Bate em Persons, me dá os contatos aí dessa pessoa, desse CPF, ele vai pegar esses dados e aí internamente ele é ele é o domínio de comunicação. Ele, opa, eu tenho o token de integração da meta para esse número, tenho. Envio, não tenho. Crio e registro interno, mas ele não sabe. E nem registra também, que ele contrata do Carlos que amanhã pode mudar aquele número do Carlos.

  
  

### **00:32:06**

  

**Chinnon Santos:** O Chinnon deixou lá de pagar a fatura lá, voltou pro mercado, o Charley comprou o número e agora é do Charley. Amanhã comunication precisa enviar a mesma comunicação. Ele bate em persons. Olha, me dá os números do Chinnon, vai dar outro. Ou então me dá os números do Chinnon, vai dar o mesmo 999. E o token de integração é o mesmo. Usa não é gera novo. Então é muito nessa linha. Para mim não é um problema e nem duplicaria dada. Ah, mas o número vai tá tanto em Persons quanto em communication. Mas tem que tá em communication. Porque communication, por exemplo, para mandar pro WhatsApp, hoje manda pelo número de telefone, amanhã pode ser um ID, mas beleza, mas o o comunication não sabe de quem que é aquele contato e nem deverá saber. Eles sabem o token de integração para enviar uma comunicação para aquele contato, né? Muito nessa linha aí. M.

**Washington Da Silva Florentino:** Boa. É, eu acho que é por tudo que a gente tá conversando aqui, eh, tá se desenhando mais o caminho mesmo da gente considerar uma remodelagem mesmo para individuals, considerando Persons. Eh, porque eu digo isso eh muito para para essa questão de performance e o nosso volume de de transacional é muito alto.

  
  

### **00:33:26**

  

**Washington Da Silva Florentino:** Eh, e como uma plataforma compartilhada ali, eu ainda fico com receio da gente jogar toda a carga para ele ali numa consulta de eh de contatos ali para disparar de uma campanha. Então, eu acho que vale muito mais a gente amadurecer a plataforma, considerando Persons, na nossa performance e característica de de communication, eh, a gente vai conseguir atender as campanhas da forma que a gente atende, sem pactar outras frentes ali dentro de Persons. eh e amadurecer as regras de sincronização entre eh entre person do contato ali para garantir que eu vou estar comunicando a pessoa correta com base no cadastro dela ali na person. Hoje a gente não tem nenhuma eh eh a gente não tem garantias ali de força eh garantir que o contato que eu tô mandando tipo pro shinon é do shinon mesmo na Persons. Eh, eu não sei se se vocês têm outro eh uma visão diferente assim, mas eu acho que por essas características de communication de ter seus contatos específicos, eh, seus dados específicos e sua carga específica com algumas regras ali que a gente vai ter que lidar. Eh, vale mais, então, a gente evoluir mesmo o a individual para não só ser uma replificação de person, mas eh respeitar a Persons os dados dela da melhor forma possível, sabe?

  
  

### **00:35:11**

  

**Renato Zannon:** Pô, eu eu concordo. Eu assim, acho que se você jogar a a carga que passa por communication para Persons,

**Washington Da Silva Florentino:** Угуm.

**Renato Zannon:** você vai derrubar Persons. Não, eu não tenho a menor dúvida de falar isso, tá? Eh, agora eu só colocaria um pequeno asterisco nisso que você falou, Washington, porque eu tenho uma dúvida, tá?

**Washington Da Silva Florentino:** Ага.

**Renato Zannon:** Eh, eu não tenho certeza do quanto, aliás, deve dar um passo para trás.

**Washington Da Silva Florentino:** Угуm.

**Renato Zannon:** Eu, eu acho que o que você descreveu agora, ele faz sentido quando a gente pensa nesse case que a gente fala bastante, que é o quero enviar um p notification para o Washington. E aí, beleza? Eh, aí ele vai e descobre quem é o tom, descobre o os tokens, tem uma lista de prioridades, se for o caso, e manda. Beleza? Eh, mas tem um outro us case que é muito comum e talvez você seja até o mais volumoso, que é eu quero enviar um e-mail para o e-mail tal ponto, né,

**Washington Da Silva Florentino:** Não precisa existir na na plataforma.

**Renato Zannon:** cara? Eu não sei se eu eu não sei se indivíduo é tão relevante nesse caso ou talvez seja por outro motivo que é pra gente poder associar uma mensagem que foi

  
  

### **00:36:26**

  

**Washington Da Silva Florentino:** Угу.

**Renato Zannon:** enviada para determinado e-mail para eu ter essa história, poder buscar depois, poder ter a lógica de posso enviar para esse e-mail ou não posso, né, relacionado ali com a questão de consentimento, mas eu não colocaria como pré-requisito, sabe, essa ou pelo menos eu tenho tem essa dúvida se a gente não deveria deixar esse pré-requisito

**Washington Da Silva Florentino:** Угуm.

**Renato Zannon:** como algo opcional, eh, que é o fato de, por exemplo, esse e-mail precisa existir em Persons para que ele seja sincronizado, para que então eu possa enviar um e-mail para ele, sabe? Talvez a gente tenha um nível aqui que é só p\*\*\* dispara essa mensagem para mim e pronto. E aí eu posso querer associar essa mensagem por motivos de histórico e para eu ter poder ter regras de

**Washington Da Silva Florentino:** M.

**Renato Zannon:** negócio se eu posso enviar ou não. Mas eu não sei se eu tô necessariamente falando que isso tem que estar em Persons inicialmente.

**Washington Da Silva Florentino:** Угуm.

**Renato Zannon:** É aquilo que a gente falou, cara, acho que faz mais de um ano já, que é eh ter dois níveis de ATI, talvez, né? uma API mais a nível Persons, e uma PI mais a nível contato,

**Washington Da Silva Florentino:** Угуm.

  
  

### **00:37:44**

  

**Renato Zannon:** sabe? Eh, e talvez, principalmente pensando nas campanhas de de marketing, cara, talvez o AP e contato seja o que a gente quer, porque a gente ou até pensando em outros easy cases, né, cobrança, às vezes, p\*\*\*, sei lá, como descobriram que esse aqui é o novo telefone do Carlos. Ele tá devendo faz dois anos para Creditos. Encontrar um jeito que esse é o telefone que a gente encontra ele. A plataforma de comunicação vai me bloquear de mandar uma mensagem de cobrança para esse número. Eh, eu não sei. Tem que, eu acho que a gente tem que acertar isso bem com essa questão do consentimento, optim, tá? acertar bem isso, decidir se isso vai ser um pré-requisito arquitetural paraa gente ou não. Eh, mas falando puramente do uso da plataforma de comunicação, me parece ruim a gente colocar que é um pré-requisito cadastrar em algum lugar para que você possa se comunicar com aquele número, como era eh a dor de cabeça lá com o com o Renato, né, que ah, tinha que cadastrar eles, esperar a sincronização e tal, para aí eu conseguir me falar com aquela com aquele mundo. É, me parece que uma feature boa, mas para várias partes dos para vários caders não deveria ser um pré-requisito.

  
  

### **00:39:01**

  

**Washington Da Silva Florentino:** É, é só, só reagindo, eu, eu entendo o o ponto. Eu acho que eu concordo muito que ainda a gente é muito muito mais bloqueante do que facilitador quando se trata da individu. Eh, eh, nessa reformulação que a gente pode pensar, eh, eu acho que a gente pode ir mais no, visando realmente diminuir esse esse bloqueador da individual e mas ela ser um agregador de contatos ali, um eh um side kick mesmo do da Persons ali no quesito de ter um gerenciamento melhor. ali do controle de métricas da de envio de comunicação para pra empresa e menos um eh eu preciso ter um contactbook ali da do do Renato Zannon ali, porque se eu não tivesse contactbook eu não consigo mandar um uma notificação. Eh, eu acho que tem muito campo ali para evoluir mesmo. plataforma, realmente a a formatação que ela tá hoje, ela tá muito eh muito burocrática mesmo para poder fazer o disparo de uma comunicação. e entra muito até no caso do do ponto que eu comentei com você hoje referente a CNPJ, que eh a gente tem uma certa, a gente tá tendo essa certa dificuldade de agora identificar pessoas por conta de que eu preciso ter a pessoa cadastrada na individuals, mas eu não tenho todos os dados dela dessa pessoa, então se ela não existir na Persons eu eu não consigo me comunicar direto.

  
  

### **00:40:41**

  

**Washington Da Silva Florentino:** Yeah. com ela eh de forma correta. E eu não sei se vai ser todos os cenários de comunicação que e conversa que eu vou precisar identificar ela na Persons. Então, eh, são esses pormenores ali que eu vou tentar ir mapeando ali o as melhores formas de olhar a Persons como fonte da verdade, mas também não ser um bloqueante ali de disparo de uma comunicação. E agora, eh, mais do que nunca, respeitando a questão de de optin ali, eu acho que vai ser um desafio bom pro pros próximos meses aí pra gente.

**Vitor Nascimento:** C

**Chinnon Santos:** Não,

**Vitor Nascimento:** primeiro.

**Chinnon Santos:** eu só esqueci de baixar a mão.

**Washington Da Silva Florentino:** M.

**Chinnon Santos:** Não abaixou automático aqui com a gente. Foi mal.

**Vitor Nascimento:** Então, eh, quanto a a essa questão de de desbloquear essas mensagens, ah, que aqui eu tô chamando mensagem avulsa, é o cara, ah, eu quero mandar o e-mail pro e-mail, eu quero mandar um WhatsApp pro telefone, eu quero mandar um SMS para esse telefone, tal. Eu acho que a plataforma de comunicação com um pequeno ajuste, a gente já consegue fazer isso de uma maneira satisfatória, que é qual é o problema hoje?

  
  

### **00:42:13**

  

**Vitor Nascimento:** ou só para dar um um overview pra galera que não conhece a base. Hoje é indivíduo aos eh um indivíduo ele é a soma de todas as suas identificações, nada além disso. Ele não tem nome, não tem endereço, não tem renda, não tem um bocado de coisa que tem lá na Persons. pra gente ele é uma lista de identificações que foram enviadas para cá e que a gente marcou abaixo do mesmo ID. A gente carimbou todo mundo, ah, esse aqui é do indivíduo um, do indivíduo um, do indivíduo um, do indivíduo um. Logo, o indivíduo um é a soma de todas as identificações que estão carimbadas com um. Ah, para funcionar uma mensagem abuso, a gente só precisa remover essa constraint de uma identification T que tem o indivíduo. A gente recebe a identificação, registra e manda, não tem não tem problema. E aí, se porventura a gente já tem um apendo, já tem um processo de apend que entende que quando o cara chega e existe uma identificação já naquele momento, ele ele é daquele indivíduo, ah, se porventura em um segundo momento chegar um CPF com e-mail, com telefone, com não sei o quê, em cima daquele e-mail, a gente vai lá e faz um apend e aí sim a gente criou um indivíduo que é dono daquele e-mail que foi que recebeu uma mensagem avulsa naquele momento.

  
  

### **00:43:42**

  

**Vitor Nascimento:** E aí a gente marca carimba dizendo:"Não, agora esse e-mail é do indivíduo um e antes ele era nulo. E beleza, eu acho que isso já dá uma habilitada legal nisso aí. Pode falar,

**Renato Zannon:** Não,

**Vitor Nascimento:** Renato.

**Renato Zannon:** eu eu concordo que habilita esse case. Eh, apesar eu não diminuiria a complexidade dessa migration, tá? Eh, mas enfim, acho que tem uma mudança de esquema importante aí,

**Vitor Nascimento:** Não, não, eu tô dizendo que é fácil.

**Renato Zannon:** rev os índices e tal.

**Vitor Nascimento:** Não, tô dizendo que que dá para fazer.

**Washington Da Silva Florentino:** Não,

**Renato Zannon:** Vou não, eu concordo que dá para fazer. Eh,

**Washington Da Silva Florentino:** é só só reagindo. Hoje a gente tem um cenário específico, eh, que meio que a gente faz isso,

**Renato Zannon:** nós

**Washington Da Silva Florentino:** só que a gente cria identification junto com o individual, só que esse individual ele só tem essa identification que é eh o

**Vitor Nascimento:** pessoal de voz de CRM, né?

**Washington Da Silva Florentino:** pessoal de Isso.

**Vitor Nascimento:** Yeah.

**Washington Da Silva Florentino:** a gente tem um fluxo de atendimento por voz e no inbound e não é garantia que o cliente que tá ligando pra gente, ele vai tá eh vindo para um telefone que é dele ou então que tá no cadastro dele.

  
  

### **00:44:50**

  

**Washington Da Silva Florentino:** Só que a gente não pode impedir o o a ligação de ocorrer e o consultor conseguir ter as métricas dele. Aí, nesse caso, a gente só coleta o telefone, registra ele na individuals e fica registrado esse identification com aquela ligação. É, aí no caso do apend que o Viton comentou, se porventura esse telefone foi relacionado a uma pessoa, a gente consegue relacionar um a um documento, por exemplo, e uma

**Renato Zannon:** Boa. Não,

**Washington Da Silva Florentino:** Persons.

**Renato Zannon:** eu só ia comentar que eu eu concordo. Acho que esse caso do do envi dá para resolver com a modelagem atual, mas não a associação a múltiplas pessoas, né?

**Washington Da Silva Florentino:** Uhum.

**Renato Zannon:** E nem a mudança desse contato depois para outra pessoa, caso seja, caso faça sentido, porque hoje o único jeito é você remover e mover, né?

**Vitor Nascimento:** M. Yeah.

**Renato Zannon:** Só que aí você perde o fato de que aquela eh aquela aquela mensagem foi enviada para o Washington através do e-mail tal, sendo que agora esse e-mail é do Vitor. Tá ver? Você não consegue representar isso no na base.

**Vitor Nascimento:** É o o problema maior que a gente tem hoje, só para dar uma uma atualizada, eh como o TNP, quando o CNPJ entrou, eu criei um tipo novo de identificação.

  
  

### **00:46:14**

  

**Vitor Nascimento:** as identificações continuam existindo lá, só que eu criei uma modelagem nova de identificação, que é a identificação compartilhável, que é a do CNPJ, que pode ter sócio, né? Então o mesmo CNPJ pode táar para dois, três, qu c indivíduos diferentes. E aí a ideia da gente era migrar essas identificações que são compartilháveis, como telefone, e-mail, deixar CPF onde é Yeah. Person é único, que é único e tal, que são as identificações que a gente já tem lá, eh, para poder ter essa maleabilidade de ter o mesmo contato com dois telefones, com três, com cinco e vários contatos com o mesmo telefone, pra gente começar a pensar em como é que a gente vai resolver no nesse momento que, ah, eu mandei o o WhatsApp o telefone X. Deixa eu abrir a janela aqui que senão a gata bate com a cabeça na parede. Eh, eu mandei pro telefone X, mas o telefone tá no zanão e tá no tom. Então assim, eu acho que essa discussão que a gente tá tendo aqui de trazer uma uma persona nesse momento é importante porque eu consigo identificar uma intenção de dizer, ó, agora eu quero mandar um WhatsApp pro número XPTO e agora ele é do Zanon, personal ID do Zanon.

  
  

### **00:47:50**

  

**Vitor Nascimento:** E aí a gente marca que aquela mensagem foi enviada pro telefone X com a referência da da person. Se porventura mudar e isso aí tá no Washington aí a gente tiver justamente essa questão de precedência de de preferência de com quem tá o número, porque falou, porque entrou em bo porque a gente identificou o cara e agora esse número tá com Washington, a próxima mensagem a gente vai mandar pro mesmo número e aí a gente consegue marcar. Não, agora a pessoa é o Washington. O número é o mesmo, mas a pessoa é o Washington. Então, e até a edição são diferentes, bem fácil de fazer isso. Acho que a modelagem deixa a gente fazer isso. Não é trivial o o a camada de de aplicação de serviço que a gente vai ter que colocar em cima disso, mas a modelagem permite sim com o identificador compartilhável que já funciona ali dentro do CNPJ. Aí seria uma outra baita migration de passar todo mundo de um modelo pro outro, de pegar essas identificações de de CPF,

**Chinnon Santos:** Vitor,

**Vitor Nascimento:** de e-mail e fone e passar para outro tipo de identificação pra gente poder ter essa mhabilidade.

**Chinnon Santos:** Vitor, mas você não acha que nesse caso, você tá me ouvindo?

**Washington Da Silva Florentino:** Sim,

**Vitor Nascimento:** Tô sim.

  
  

### **00:49:11**

  

**Vitor Nascimento:** M.

**Chinnon Santos:** Mas nesse caso, você não acha que nesse caso a Persons não deveria fazer essa comunicação?

**Washington Da Silva Florentino:** sim.

**Chinnon Santos:** Tipo, olha, eu quero enviar um contato para essa pessoa, para esse número que agora esse número é dele. Eu acho que não deveria existir essa abordagem. Se o número mudou, a abordagem é atualiza em Persons. Tipo, olha, o Washington mudou o número. Esse aqui é o novo número dele. Quando você manda uma comunicação, você manda da mesma forma que mandava anteriormente. Comunico o Washington agora de novo. E aí a communication vai bater em Persons, vai obter o número novo e vai comunicar. Comunication não deveria saber dessa troca de número. Quando você manda:"Eu quero comunicar o Washington", é o que tá em Persons, que deveria ser a fonte da verdade. Se o número trocou, a troca deve ocorrer em Persons, que é a fonte da verdade. E e nunca essa não. Agora envia para esse número essa comunicação, porque esse agora é dessa pessoa. Não, não tem que ter essa abordagem, sabe? É só comunica ciclano, comunica fulano. O número mudou, muda na fonte da informação. Se não se aumenta muito a complexidade, Comunication vai ter que ficar responsável em saber se o número mudou, não mudou.

  
  

### **00:50:21**

  

**Chinnon Santos:** Eu acho que eh Comunication deveria gastar esforços em em saber comunicar ali por qual canal, como fazer isso de forma performática. E quem é o dono da informação do contato? deveria ser Persons se mudou esses casos de cobrança, por exemplo, que aumenta muito a complexidade, não, esse número não é do fulano, mas agora esse número é e a gente tem que mandar uma cobrança para ele. Eu acho que isso não deveria também ser responsabilidade de communication, mas sim ali uma gestão interna em Persons de esses esses detalhes, essas minúcias tá configurado em Persons porque quando chega assim, ó, lá em communication, cobra o Washington, Persons deveria dar o contato que ele conseguiria comunicar o Washington, entendeu? E só, né, eh eh Comunication não deveria ter essas nuances de não, será que mudou? Esse é um novo contato. Eu eu é cobrança, eu tenho que comunicar. E se se for esse caso, essas nuances têm que estar em persons, porque quando chegar cobra o Washington, ele tem que bater lá em Persons e falar:"Gente, eu preciso cobrar o Washington, me dá um contato aí, pelo amor de Deus". E o contato chega e Comunication manda, entendeu? Qual é o contato? Comunication tá nem aí.

  
  

### **00:51:35**

  

**Chinnon Santos:** Ele vai mandar a cobrança, né? é muito nessa linha, porque senão fica eh a complexa demais as coisas e se Persons as nuances têm que ser configurada lá, sabe? Eh, não, se for para cobrança, dá devolve esse contato quando pedir um contato. Se for para marketing, não dá, porque o team tá desabilitado, sabe? Essa comunication só vai pedir o contato e Persons é que decide se dar para ele, dependendo do contexto, dependendo da situação, sabe? Esse tipo de coisa. Ah, é uma comunicação regulamentória, é regulamentar, né? Eh, é do B 100, se for o caso, cara, tem que mandar. Não interessa se tem OPTIN desabilitado ou não. Se bater lá em Personsto, falar:"Me dá um contato porque eu preciso mandar uma comunicação regular aqui, ó". regular, cara. O contato dele é todos esses aqui, tá? O pau aí, entendeu? Independente quem vai decidir é Persons, né? Persons, assim, eh, essa estrutura de opt in lá, né? Se for ficar em persons, é ele que responde. Se for um outro serviço, esse esse serviço que tem essas nuances, né?

  
  

### **00:52:42**

  

**Chinnon Santos:** M.

**Vitor Nascimento:** Posso reagir ou quer falar, Charlie?

**Charley Oliveira:** Eh, eu queria mudar um pouco de assunto, mas beleza, vamos seguir. Pode pode conversar aí.

**Vitor Nascimento:** Não. Eh, então, Chão, eu acho que pode ser que eu tenha me expressado errado, mas acho que a ideia era justamente essa que a gente tava tentando modelar aqui, era como é que a gente consegue tirar eh responsabilidades bloqueantes da individual eh com a modelagem que a gente existe hoje no banco. Como é que consigo fazer uma mensagem avulsa? Como é que eu chego? manda mensagem e depois eu só registro de eu a intenção de para quem iria e não bloquear que é hoje o que a individual faz hoje, se o contato não existe, ela simplesmente bloqueia. Então, acho que o que a gente tava comentando era justamente isso, como é que a gente habilita mais coisa do que bloqueia com uma modelagem que que já existe. Ah, e eu falo alguns pontos assim dentro da própria individual, porque nos usas reais, ah, pelo menos as pessoas que estão mais em contato com a gente, cobrança, eh, CRM e tal, que é o volume grande de mensagem, elas não têm conhecimento de person, elas não têm onde tirar esse dado de vou primeiro na person para a Persons mandam um telefone e eu não consigo pegar um contato, uma pessoa pessoa na person pelo telefone ou pelo device ID ou pelo É por isso que a individual ela tá indo no meio.

  
  

### **00:54:20**

  

**Vitor Nascimento:** Aí, por isso que a gente tá pensando assim nesses contextos e nesses us cases da galera que usa, como é que a gente consegue habilitar o máximo de envio possível na modelagem que já existe e respeitando a person da person que a gente faz hoje. Era mais ou menos isso que que eu tava tentando debater aqui. Vai não.

**Renato Zannon:** Basicamente trouxe o ponto ia trazer, então que eu abaixei Yeah.

**Charley Oliveira:** Boa. A solução que a gente tá tentando desenhar aqui é que person começa a escutar então dados de outros lugares, tipo consents, é, da individuals para come para quem for solicitar um unsubscribe ou subscribe, tipo, para de me comunicar, eu peço pra personia que pedir para alguma P em específico? Чу. Porque eu vi que a gente tá debatendo muito sobre a indivíduo, os post notification e tal, mas eu não tô conseguindo correlacionar isso, sabe? quem vai ser o ponto central e como eu vou ativar ou desativar do ponto de vista do usuário.

**Renato Zannon:** Pô, eh, na verdade é o contrário, mano. Persons é o ponto de escrita principal, é o dono da informação e outras aplicações que por qualquer motivo precisam daquela informação replicada, sendo que o principal motivo é performance, escutam os eventos de Persons e replicam localmente.

  
  

### **00:55:58**

  

**Renato Zannon:** Mas Persons continua sendo o dono da verdade. Então, se esses bancos locais divergiram de Persons, o banco local tá errado. Eh, e tá certo. Eh, o caso de consentimento, eu confesso que eu tenho mais dúvida, tá? Porque, eh, a gente poderia ir para um lado em que a gente fala que, sei lá, que consentimento é replicado para Persons essa informação, mas eu não sei se esse é o melhor caminho, né? O que a gente tava discutindo até então era a plataforma de comunicação consultando o dado de consentimento antes de fazer o envio, né? Se o a questão de consentimento se limita à questão de comunicação,

**Charley Oliveira:** Всё.

**Renato Zannon:** talvez esse seja um design melhor até para não fazer um bloat de Persons e absolutamente todo tipo de informação ir para lá. Eh, mas assim, falando de modo geral sobre que a gente tá falando de de contactos, é isso. Persons é o dono da verdade e outras aplicações, se precisarem, replicam a informação localmente.

**Charley Oliveira:** Boa. Outra coisa é sobre aquele end point que tem no Alf de desabilitar o login da pessoa. Aquele end point faz algo além disso? Tipo, ele consulta esses outros lugares para saber se pode ou não desabilitar ou ele só atualiza a base e pronto, né?

  
  

### **00:57:23**

  

**Charley Oliveira:** E desabilita?

**Renato Zannon:** Boa. Ótima pergunta. Aquele end point ele foi pensado especificamente para use cases de suporte. Eh,

**Charley Oliveira:** Угуm.

**Renato Zannon:** e pensando inclusive de suporte em caráter urgente, então que tem um processo judicial, tem alguma coisa que a gente precisa desabilitar aquele login para ontem, então seria para casos excepcionais, não é algo que é pensado para ser integrado dentro do produto.

**Charley Oliveira:** Угу.

**Renato Zannon:** para integrar dentro do produto, eu acredito muito mais no caminho que o Vitão tava descrevendo antes, que é a gente se basear no personal data privacy. Aí eu não usaria indep do authentication,

**Charley Oliveira:** Uhum,

**Renato Zannon:** usaria até o mecanismo interno, eh, que a gente já construiu,

**Charley Oliveira:** entendi.

**Renato Zannon:** mas sei lá, o authentication reagiria a um evento que veio do personal data privacy e

**Charley Oliveira:** Uhum.

**Renato Zannon:** aí a plataforma de comunicação e a plataforma de o sistema de consentimento poderia fazer o mesmo, por exemplo, todos reagindo à mesma regra de negócio.

**Charley Oliveira:** Entendi. O app pediria para essa plataforma, eu posso desabilitar o login, se o usuário der o, né, ele segue o processo lá dentro e aí todo mundo que tá em volta reage, né, tanto comunicação,

  
  

### **00:58:39**

  

**Renato Zannon:** Isso.

**Charley Oliveira:** desliga, né, tipo para e todo mundo reage.

**Renato Zannon:** Esatto.

**Charley Oliveira:** Tá, entendi. Que isso,

**Washington Da Silva Florentino:** Bom,

**Charley Oliveira:** gente?

**Washington Da Silva Florentino:** boa. Teve bastante insoma aqui para paraa evolução. Eh, vou tentar compilar essas informações e bolar uma proposta ali eh de mudanças de responsabilidades aqui da da individuals, eh, para pra gente poder discutir mais, eh, depois, então,

**Renato Zannon:** Boa. Eh, eu acho que vale ter essa discussão primeiro de responsabilidades.

**Washington Da Silva Florentino:** hum.

**Renato Zannon:** Eh, mas antes de partir para qualquer implementação,

**Washington Da Silva Florentino:** Uhum.

**Renato Zannon:** é muito importante pensar no esquema do banco de dados da Individuals, tá? E aí conta comigo para para sentar e discutir isso também.

**Washington Da Silva Florentino:** Beleza. Valeu. Valeu, Zão.

**Renato Zannon:** Cadê, gente?

**Charley Oliveira:** Fechou. Valeu, pessoal.

**Chinnon Santos:** Viu, pessoal?

**Charley Oliveira:** Até mais.

**Washington Da Silva Florentino:** Valeu,

**Vitor Nascimento:** falou.

**Washington Da Silva Florentino:** gente. Até mais.

**Charley Oliveira:** Eu não.

**Washington Da Silva Florentino:** Yeah.

  
  

### **A transcrição foi encerrada após 00:59:58**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr