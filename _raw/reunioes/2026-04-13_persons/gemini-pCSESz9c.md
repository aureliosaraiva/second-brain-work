# ð Observações  

 abr. 13, 2026

## Persons

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com)

Anexos [Persons](https://calendar.google.com/calendar/event?eid=MW5zbmVxM2tpdXJ1cXZobWFhbjVuNmhtZmYgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?usp=drive_web&tab=t.kxglgmphwjzc) [Gravação](https://drive.google.com/file/d/1y-caoleATk1ZiX0k1y4Hcp0cwJOVRxgk/view?usp=drive_web) 

  
  

### Resumo

O encontro focou em resolver o problema de versionamento de dados de Person entre as versões V1 e V2 na nova esteira de Autocut, especialmente na Low Application, para garantir a consistência dos dados verificados e a segurança durante o processo de migração.  
  
**Dados Inconsistentes no Autocut**  
A esteira de Autocut está gerando dados de Person inconsistentes, pois a V2 é sobrescrita com dados incompletos da V1, especialmente quando a V1 é consultada indevidamente pela rota da Low Application mais recente. Foi decidido que a versão de Person deve ser fixada na Low Application para assegurar a utilização da informação correta.  
  
**Estratégia de Persistência de Dados**  
A equipe concluiu que a funcionalidade Migration deve ocorrer apenas no final da esteira, após todas as políticas de validação da proposta, para evitar a sobrescrita de informações críticas. Devido à ausência do token do cliente no início do fluxo, a V1 continuará sendo usada temporariamente para escrita inicial de dados, com a migração para V2 ocorrendo no onboarding.  
  
**Atualização de Contatos Verificados**  
Foi determinado que após a etapa de OTP, os contatos verificados (e-mail e telefone) devem ser capturados e persistidos na V1 da Long Application, via operação put, pois essa é a versão que o BFF do Autocut deve consultar. Essa atualização na Low Application deve ser realizada passando o ID da pessoa, LAPID e o número da versão para o endpoint existente.

  
  

### Próximas etapas

  - \[Renato Filippelli\] Listar Edições Person: Listar todos os dados editados na Person. Compartilhar a lista completa no canal.
  - \[Rudolfo Borges Oliveira\] Criar Teste Versão: Criar teste para validar passagem de dados. Incluir versionamento na LAP.
  - \[Renato Filippelli\] Consultar Natã: Trocar ideia com Natã sobre a utilização de contato verificado no componente BSP Contracts.
  - \[Rudolfo Borges Oliveira\] Atualizar Equipe: Atualizar André e Lucas sobre as decisões de versionamento de Person.

  
  

### Detalhes

  - **Análise da Nova Esteira de Autocut e o Uso da V1/V2 de Person**: Renato Filippelli iniciou a discussão sobre os testes na nova esteira de Autocut, onde o cliente é direcionado e a aplicação \`AutoCT La Loance\` cria e atualiza as informações de \*person\* durante a jornada ([00:00:00](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.nx5ag0n4hqxu)). O problema central é que a rota busca a \*Low Application\* (LAP) mais recente, mas as informações de \*Person\* estão sendo criadas na V2 e sobrescritas com dados incompletos (apenas CPF) na V1 quando um processo V2 roda novamente, especialmente na etapa de OTP, resultando em um \*gap\* ([00:01:13](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.jsj8efjxpejq)). Aurelio Saraiva afirmou que a versão deve estar sempre atualizada na \*Long Application\* e nunca se deve buscar a última versão da V1, pois isso causaria problemas ([00:02:10](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.7tkpkd8r5526)).
  - **Fixação da Versão de Person na LAP e Dados Verificados**: A equipe discutiu a necessidade de fixar a versão de \*Person\* na \*Low Application\* para garantir que a informação correta seja utilizada ([00:02:10](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.7tkpkd8r5526)). Renato Filippelli levantou a questão sobre como o e-mail verificado, necessário para processos como BSP, seria acessado se a versão de \*Person\* fosse salva na LAP sem o \*verified\*. Aurelio Saraiva concordou que o dado verificado não estaria na versão inicial, mas que não seria um problema ir até o final da esteira com uma versão não verificada, visto que a verificação completa é mais crucial para o final do processo, como para \*long things\* ([00:03:13](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.nypst7xa8i9x)).
  - **Processo de Migração de Versões e Segurança de Dados**: A equipe discutiu o uso da funcionalidade \*Migration\* para unir as versões V1 e V2. Aurelio Saraiva enfatizou que a \*migration\* só deveria ocorrer no final da esteira, após todas as políticas de validação da proposta (QC, biometria, documentoscopia) terem sido executadas, para evitar que qualquer pessoa sobrescreva informações críticas na V2, pois a V1 nunca deve ser confiável para a última versão ([00:04:13](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.m6oajougelwm)) ([00:06:25](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.1er7pg6b1umr)). Aurelio Saraiva reforçou que todas as sessões precisam usar a \*version\* setada para credibilidade, garantindo que as políticas rodem com a versão correta dos dados ([00:05:26](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.qdts1fcoo6ow)).
  - **Estratégia de Escrita de Dados e Atualização na V1**: Aurelio Saraiva explicou que, ao usar a V1, a esteira não deve usar a operação \*patch\* para alterar dados, mas sim buscar o \*payload\* da versão específica, incrementar os dados e enviar o \*payload\* completo novamente (um \*put\*), pois fazer \*patch\* quebraria a esteira ([00:07:30](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.1sqbdnu0869c)). Rudolfo Borges Oliveira questionou se o contato verificado deveria ser adicionado na V1, mas Aurelio Saraiva observou que, devido à natureza volátil da V1, onde eventos externos podem sobrescrever os dados, a atualização não se manteria, e por isso é crucial fixar a versão ([00:06:25](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.1er7pg6b1umr)).
  - **Motivação para Sobrescrita da V1 pela V2 e Uso do Token**: Marcelo Rodrigues (Marcelinho) perguntou por que a V2 atualiza a V1 se a V1 está em constante mudança. Aurelio Saraiva explicou que a V1 e a V2 mantêm uma paridade no histórico de versionamento para garantir uma ordem cronológica única e que tudo o que acontece na V2 é enviado para a V1, pois a V1 é quem escreve no histórico ([00:08:25](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.wdbt7i4tfiux)). A escrita no início do fluxo ocorre na V1 porque o processo de escrita na V2 exige o \*token\* do cliente, que não está disponível no processo de \*background\* após o \*Acquisition\*, onde apenas um \*token\* interno é utilizado ([00:10:53](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.bfk7zfuxcwwx)).
  - **Plano de Ação para Persistência de Dados e Mapeamento de Edições**: A equipe concordou em continuar utilizando a V1 no início do fluxo por um período, visto que a dependência do \*token\* do cliente dificulta o uso direto da V2 ([00:12:10](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.hcm8ar6jbwbo)). Aurelio Saraiva destacou que o \*onboarding\* é quem faz a migração dos dados da V1 para a V2, realizando o \*merge\* automaticamente e dando preferência aos dados \*verified\* ([00:15:29](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.k3bn2q8lht3j)) ([00:22:24](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.vljfhnd9u3bc)). Renato Filippelli se comprometeu a listar os dados editados em \*person\* dentro do \*AutoCT\* e a compartilhar essa lista, e eles revisarão se as políticas devem estar escrevendo dados de \*person\* ([00:17:15](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.e94ogimsad3h)).
  - **Captura e Atualização de Contatos Verificados Após OTP**: Foi discutida a necessidade de capturar e persistir o e-mail e telefone verificados após a etapa de OTP. Rudolfo Borges Oliveira mencionou que o processo de OTP tem um evento \*on complete\* que pode retornar dados, permitindo que o BFF do \*AutoCT\* escreva esses contatos na V1 da \*Long Application\*, que é o que deve ser consultado ([00:19:18](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.7wu83bfvjl2d)). A atualização da LAP com a nova versão de \*Person\* deve ser feita via \*put\*, e não \*patch\*, passando o \*person ID\*, \*lapid\* e o número da versão para o \*endpoint\* existente ([00:27:02](https://docs.google.com/document/d/13GmF1yEOTtOGTt8liALQjbuuBOD5jgJhJZDpCSESz9c/edit?ouid=108913238464406425154#heading=h.zg27aug7e0fg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5d8CHpjdLaqlJcBMCgFADxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 13 de abr. de 2026

## Persons - Transcrição

### 00:00:00

   
**Renato Filippelli:** Boa. Então, nos testes que a gente tá fazendo no novo, na nova esteira de Autocut, eh, a gente faz o direcionamento do cliente ali, eh, de acordo com algum alguma legibilidade de política e também da de uma porcentagem de Flag Smith do nosso lado. quando entra na nova esteira, a gente tem uma aplicação que chama AutoCT La Loance, que eh ela que faz a criação, atualização de person de de acquisition. O que que tá acontecendo? A gente tem uma rota que busca a ú a a LAP mais recente, né? Low application mais recente com base no usuário logado. Nesse momento, Person tá sendo criado por pela account. Então ela tá criando, pintendo eu com na V2, né? Eh,  
**Aurelio Saraiva:** Mhm.  
**Renato Filippelli:** e aí a gente faz sobre escritas dos dados durante a jornada, que dados que a gente tá tá atualizando em Perso? O que veio de Acquisition, que o cliente já preencheu ali na esteira e algumas informações de políticas, output de políticas que são necessárias pro processo seguir até a ponta final. O que acontece quando a gente chega na etapa de OTP, eh, é feito a validação do clan, né?  
   
 

### 00:01:13

   
**Renato Filippelli:** né? Então, como é verified e aí se roda um processo novamente da V2, acaba sobrescrevendo a as informações da que foram incluídas durante a jornada porque a gente tá usando a person V1, né, no caso no Autil. E aí o contexto é esse, né? Então a gente tá usando a V1 na autoilons por conta de ser de não ser um dado autorizado, né? A pessoa não tá nesse momento ainda autorizada. E a gente tá tendo esse esse esse gap na hora de de passar do TP.  
**Rudolfo Borges Oliveira:** que vocês estão escrevendo na V1, né? N a gente pega a gente pega V2 que foi criado por account e só tem provavelmente o  
**Renato Filippelli:** Sim.  
**Rudolfo Borges Oliveira:** CPF e o CPF.  
**Renato Filippelli:** Provavelmente só o CTF,  
**Rudolfo Borges Oliveira:** CPF, né?  
**Renato Filippelli:** nem o nome tem.  
**Rudolfo Borges Oliveira:** Nem o nome, exato. E aí quando vem depois ao TP,  
**Aurelio Saraiva:** Uhum.  
**Rudolfo Borges Oliveira:** ele sobrescreve com essa versão.  
**Renato Filippelli:** Bom, deixa eu compartilhar aqui de fato a version diferente. Deixa eu ver se eu  
**Aurelio Saraiva:** Uhum. Mas eh bem assim,  
   
 

### 00:02:10

   
**Renato Filippelli:** acho.  
**Aurelio Saraiva:** eh eu entendo que a gente tá fixando a versão na na L application, correto?  
**Renato Filippelli:** A gente não tá usando esse conceito na lap de buscar um dado da de person com  
**Aurelio Saraiva:** O  
**Renato Filippelli:** base na na version da lap, sabe?  
**Aurelio Saraiva:** não. E e não,  
**Renato Filippelli:** A gente tá pegando a última  
**Aurelio Saraiva:** mas aí é então aí é que a gente tem o problema. A isso a gente não pode fazer porque a gente precisa sempre estar com a version atualizada  
**Renato Filippelli:** versão.  
**Aurelio Saraiva:** na na longation, tá? E em todos os locais que a gente precisar, a gente precisa vincular a a a version, né? A gente nunca deveria pegar a última versão da V1.  
**Renato Filippelli:** Mas aí como que fica o contato verificado também? Ele não não vai não vai ficar cincado isso, né? Vai ficar duas versões de person solta, uma para lap e outra para person verificada, talvez.  
**Aurelio Saraiva:** Isso  
**Renato Filippelli:** Que que eu quero dizer? P,  
**Aurelio Saraiva:** até  
**Renato Filippelli:** a gente vai precisar do no e-mail da pessoa.  
   
 

### 00:03:13

   
**Renato Filippelli:** Como que a gente vai ter acesso a esse e-mail?  
**Aurelio Saraiva:** que a pessoa acabou de informar, tá?  
**Renato Filippelli:** Que a pessoa informou e fez a validação do TT na se a gente for salvando a versão da de person na  
**Aurelio Saraiva:** tá  
**Renato Filippelli:** LAP, não vai ter essa informação verificada, né?  
**Aurelio Saraiva:** eh verificada não, tá? Mas até esse momento a gente eh eu acho que não é um problema, tá? Assim, não é um problema ir até o final com uma versão não verificada. Eu posso propagar essa, a gente poderia propagar essa informação, tá? Para para V1, não precisa ter o verified. O verified é muito mais importante pro final, final da esteira, sabe? que é lá para eh para  
**Renato Filippelli:** Alo.  
**Aurelio Saraiva:** para long coisas assim,  
**Renato Filippelli:** Hum.  
**Aurelio Saraiva:** sabe? Só que assim, aqui a pessoa tá informando um dado de contato e e OK, né? A gente tá verificando ali, né? Eh, já passou por algumas validações, só que aí a gente tem que táar fixando a versão da da V1, tá?  
   
 

### 00:04:13

   
**Rudolfo Borges Oliveira:** É, e na L a gente tem a Migration, né? sempre tentar unir depois essas duas versões.  
**Aurelio Saraiva:** É, só que aí que tá, só que o migration só deveria ocorrer no final, sabe? Eh, assim, eu só eu só posso executar migration em duas situações, tá? Ou eu tô corrigindo algum dado lá em Finops, tá? em si, eh, ou a gente já rodou todas as políticas eh de validação de do da proposta, ou seja, teoricamente, eu poderia rodar migration no momento que eu rodei a política final antes da assinatura do contrato. Sabe por quê? Porque passou QC, passou biometria, passou documentoscopia, passou por uma série de validação, eu poderia rodar. Agora, antes eu não consigo rodar isso por causa que, cara, eh, simplesmente qualquer um pode entrar no formulário, né, e digitar alguma informação. E se a gente liberar essa informação para fazer my ali,  
**Renato Filippelli:** Não.  
**Aurelio Saraiva:** eu vou permitir com que sobrescreva a versão na eh alguma informação na V2 que não deveria, tá? E assim, e mesmo que a gente tivesse utilizando a V2, tá?  
   
 

### 00:05:26

   
**Aurelio Saraiva:** a gente ainda sim deveria estar usando o a version, tá? A version setada ali, tá? Por quê? Porque é isso que dá credibilidade para pra sessão. Porque assim, eh, qual é a versão que é que rodou a política, cara? A redon política é a versão que tá lá em low application e o driver que tem lá, eles vão pegar da versão, eles não vão pegar da última versão. Então, se eu não atualizar a versão da low application, né, com a informação correta ali, o drive vai falhar. Por quê? Porque ele vai validar sobre dados inválidos, né?  
**Renato Filippelli:** Não. Beleza. Eh, eu, se eu não me engano, a gente tá persistindo na lap já a versão de person. Talvez falte alguma coisa no front, porque eles estão consultando direto e talvez não tão usando essa essa versão também. É por isso que tava quebrando ali na  
**Aurelio Saraiva:** É, aí vai quebrar mesmo,  
**Renato Filippelli:** esteira.  
**Aurelio Saraiva:** tá? Porque aí eu, cara, eu posso ter inúmeros processos, tá? Não é só account, tá?  
   
 

### 00:06:25

   
**Aurelio Saraiva:** Gerando esse problema, tá? Eh, quando a pessoa vira vira ctam lá em Finops, eh, um evento sobre escreve a V2 e em seguida zero os dados na V1 account, zero os dados na V1, sabe? Eh, quando vem uma uma biometria, zero os dados também. Ou seja, qualquer evento que que vem de fora, cara, ele vai sobrescrever o dado da V1, sabe?  
**Renato Filippelli:** Beleza.  
**Aurelio Saraiva:** Então, por isso que assim, V1 nunca devia ser confiado,  
**Renato Filippelli:** Uhum.  
**Aurelio Saraiva:** tá?  
**Renato Filippelli:** Aí no caso do e-mail para mandar para BSP, ele que vai pegar da LAAP ali de acordo com a version de Person, né? Então talvez a gente  
**Aurelio Saraiva:** Ele vai pegar com a version de de P. E aí que tá também,  
**Renato Filippelli:** só  
**Aurelio Saraiva:** se a gente não atualizar a version correta na LAP, o contrato vai pro endereço errado com o nome errado da pessoa também.  
**Renato Filippelli:** Uhum.  
**Rudolfo Borges Oliveira:** faz sentido adicionar na V1 o verified contato,  
**Renato Filippelli:** Adicionar o quê?  
**Rudolfo Borges Oliveira:** o contato que a gente só tá adicionando na V2,  
**Renato Filippelli:** Desculpa,  
   
 

### 00:07:30

   
**Rudolfo Borges Oliveira:** né? Depois do P.  
**Renato Filippelli:** cara.  
**Aurelio Saraiva:** é que mesmo que eu adicione na V1, né, eh, numa próxima atualização, ela não vai, ela não vai tá lá. Eh,  
**Rudolfo Borges Oliveira:** Sim,  
**Aurelio Saraiva:** acaba, acaba que não valendo a pena,  
**Rudolfo Borges Oliveira:** faz sentido.  
**Aurelio Saraiva:** sabe? Porque assim,  
**Rudolfo Borges Oliveira:** M.  
**Aurelio Saraiva:** eh, quem tá escrevendo a pergunta, então assim, a esteira de auto tá, ele tá editando,  
**Renato Filippelli:** He.  
**Aurelio Saraiva:** d, vamos supor que a gente tá coletando alguns dados a mais aí na na esteira, tá? Eh, se a gente tá usando V1, eu deveria fazer download da versão específica, tá? Eh, incrementar o dado que eu quero adicionar e mandar o payload sempre novamente. Eu nunca poderia fazer um pet, tá? Assim, se eu tô usando V1, eu nunca deveria fazer um pet. Ah, eu quero só alterar o nome da pessoa na V1. Não, eu tenho que pegar toda a lista de contato, endereço, nome da pessoa e todos os dados e mandar sempre, todas as vezes.  
   
 

### 00:08:25

   
**Aurelio Saraiva:** 100% das vezes eu tenho que mandar tudo. Se eu fizer um pet, eu tô quebrando, eu tô quebrando a minha esteira, tá? Então, basicamente deveria ser um put.  
**Marcelo Rodrigues (Marcelinho):** Aí, eu fiquei em dúvida nesse, desculpa falar de novo.  
**Rudolfo Borges Oliveira:** Vai  
**Marcelo Rodrigues (Marcelinho):** Eu fiquei em dúvida na no motivo dessa sobreescrita assim, qual que é o ganho da V2 ir lá e atualizar V1, sendo que a gente sempre vai ficar mexendo depois de novo na V1 assim.  
**Aurelio Saraiva:** Eh, o que acontece é que existe uma paridade entre V1 e V2, tá? Numa questão de history de diversionamento, tá? Então, eh, existe uma ordem cronológica de numeração, né? Então, eu tenho a, eh, eh, V1, V2, V3, V4, né, de alterações de de dados, tá? Então assim, pra gente manter a paridade correta ali assim, ou seja, que o número da versão, táo, ela é independente de V1 ou V2. Eu eu tenho uma ordem cronológica, né? Eh, eu sempre jogo dados para V1 porque a V1 é que que escreve na no history, tá?  
   
 

### 00:09:43

   
**Aurelio Saraiva:** Então, por isso que assim, por isso que eu posso confiar que assim, quando eu tenho uma versão específica, eu não preciso me preocupar se é V1 ou V2. eu vou retornar aquela versão, tá? Então a gente acaba sempre tudo que acontece na V2, tá? A gente manda para para V1, justamente por causa desse ponto aí para manter o ID igual e o versionamento na mesma ordem cronológica de tudo, tá? E assim, eh, e por que que a gente, eh, sobrescreve os dados? Porque assim, a gente eh existe uma premissa que eh que na V1 não se pode confiar na na última versão. Então, deveria ser relevante, né, eu sobreescrever os dados, porque assim, se tem alguém consumindo a última versão de person, né? Porque assim, auto pode sobrescrever um processo aleatório, um processo de B2B, cara, assim, alto fim, cara. Um logista lá na ponta lá pode editar o nome na V1 diretamente. Então, se eu confiar na última versão, sabe? Eh, eu não deveria nem estar confiando na última versão. Então, não é uma questão só, ah, beleza, poderia poderíamos estar fazendo mestre de dá, poderíamos, né?  
   
 

### 00:10:53

   
**Aurelio Saraiva:** Mas assim, eh, eu só vou estar induzindo as pessoas a usar cada vez mais o problema ainda de dados, né? Então, se ela tá usando a V1, já tá com problema. Ela deveria ter sempre fixado na na numa numa versão, porque senão ela não pode confiar nos dados, né? É por isso que a gente fez a V2 aí com um monte de restrição.  
**Renato Filippelli:** Boa. E por que, desculpa, acho que a gente já conversou disso, por que a gente nasceu na V2, né, ao auto equity?  
**Aurelio Saraiva:** Eh, por causa que o processo de escrita na V2 depende do token do cliente, então eu deveria criar autenticação antes, tá? Como acontece lá em benefícios. Eh, eu primeiro criei autenticação e depois eh eu começo a escrever os dados de eh direto na V2, como o processo ocorre logo depois do Acquisition, tá? Então assim, eu já coletei todos os dados, tá? Salvei em Aquisition. Aí quem criou autenticação foi Aquisition. Aí depois eu mando para um processo background para pegar os dados de acquisition e mandar para persona. Então quando eu tô fazendo esse processo de background, eu só tenho um token interno client.  
   
 

### 00:12:10

   
**Aurelio Saraiva:** Eu não tenho mais o token no cliente. Então se o token do cliente não consigo escrever na V2.  
**Renato Filippelli:** É, pensando em médio longo prazo,  
**Aurelio Saraiva:** Então,  
**Renato Filippelli:** a gente vai conseguir fazer isso na V2, na prática?  
**Aurelio Saraiva:** eh na  
**Renato Filippelli:** Eu tenho minhas dúvidas assim, sabe, quando a gente tá construindo arquitetura, aparentemente sempre vai ter um backend fazendo isso, né? Não sei se definitivamente a gente vai conseguir usar  
**Marcelo Rodrigues (Marcelinho):** É, se a gente não se a gente não sair aquisition, né, por exemplo. M.  
**Renato Filippelli:** Ah.  
**Aurelio Saraiva:** É, então, eh, aqui é a gente, eu acho que a gente não vai conseguir usar V2, tá? Vai demorar muito pra gente conseguir usar V2, tá? diretamente no começo do fluxo. Não, só assim, a gente poderia resolver esse caso aqui, tá? Esse caso aqui resolveria, a gente conseguiria resolver, tá? A gente poderia criar um end point que fizesse a escrita de formacron uma vez que eu peguei o eu peguei o token do cliente, né? E aí do próprio BFF ele consegue fazer a magia de levar a informação do lado por, tá?  
   
 

### 00:13:17

   
**Aurelio Saraiva:** Poderia funcionar muito bem. Eh, no entanto, a gente tem um um outro público que a gente eh vai precisar explorar ainda, que é B2B e parceria, tá? Que ele vai vir pelo Leadform também, que eu não vou ter o cliente na ponta e eu vou precisar sobrescrever os dados. Então assim, de qualquer forma, eu vou precisar sempre trafegar a esteira na V1 até um certo ponto. Aí a partir de um certo ponto, eu poderia converter numa V2, né? porque aí sim eu já tenho mais confiança em quem é a pessoa. Eh, então acaba tendo esse esse dilema aí, tá? a gente tem alguns leaders que e eles representam uma um volume bem grande aí da da esteira, né, que é uns 30, 40% quase, né, me corrige aí, Marcelinho, esse volume de pessoas externas. Então, eu acho que assim, a gente vai continuar com a V1 um bom tempo aí, né? Por isso que a gente precisa eh arrumar um jeito, assim, a gente tem que trafegar na V1 corretamente. Por isso que assim, se eu tô fixando a versão ao longo da esteira, tanto faz CV1, CV2.  
   
 

### 00:14:25

   
**Aurelio Saraiva:** Eu tô fixando a versão, não preciso me preocupar se é um V2. Eu preciso me preocupar se é V1, V2 na hora de escrever só. E aí que tá aí na hora de escrever, eu tenho um problema no começo do funil, né, que a gente precisa escrever na V1. em algum momento do fluxo, eh, eu vou passar a trabalhar com a V2, né? Assim, paraa primeira versão,  
**Renato Filippelli:** Beleza,  
**Aurelio Saraiva:** eu acho que a gente seguiria com a V1 direto mesmo, tá?  
**Renato Filippelli:** fechou.  
**Marcelo Rodrigues (Marcelinho):** Aí a gente evoluiria na V2 só depois quando vou dar política de contrato,  
**Renato Filippelli:** Acho  
**Marcelo Rodrigues (Marcelinho):** né, que aquela última que a gente migra  
**Aurelio Saraiva:** Sim. A partir daquele momento eu poderia já converter no V2.  
**Renato Filippelli:** mais do nosso lado ou o BSP fazendo isso em LOL?  
**Aurelio Saraiva:** Eh, a gente pode fazer do nosso lado já, mas assim, eu eh seria melhor eh a gente tem que ver se a gente se a gente vai precisar, tá? Se a gente não precisar conversar do nosso lado, a gente deixa só pro pro pra estrutura de BSP.  
   
 

### 00:15:29

   
**Aurelio Saraiva:** Antes de fazer o Quem tá fazendo isso aí, Rodolfo, eh, o próprio processo de onboarding já faz a migração, né?  
**Rudolfo Borges Oliveira:** Isso. Borde de l  
**Aurelio Saraiva:** É, então processo de migração já faz isso já.  
**Rudolfo Borges Oliveira:** fazção.  
**Aurelio Saraiva:** Então você tá sempre fixando a versão ali, quando chega lá ele já faz o merge automaticamente, converte para  
**Rudolfo Borges Oliveira:** Exatamente.  
**Aurelio Saraiva:** V2.  
**Rudolfo Borges Oliveira:** Chega lá em com a versão da V1, a gente faz o merge dos dados vira V2.  
**Marcelo Rodrigues (Marcelinho):** O onboard eming, né? Achou. Uhum. É ali já certeza que tá tudo validado. Até BSP já também a gente até pagou.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Aurelio Saraiva:** Já,  
**Renato Filippelli:** Fechou.  
**Aurelio Saraiva:** já rolou o pagamento, rolou tudo.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Já a gente tem claro onde que tá todos os pontos de edição de dados de person ou tá só nesse background aí ou tá em outros lugares? Não, não, não. Do processo do autoet.  
   
 

### 00:16:18

   
**Rudolfo Borges Oliveira:** Ah.  
**Renato Filippelli:** Ah, não, não tá assim, cada política a gente tá atualizando algumas coisas. Eu não sei dizer quais políticas que a gente atualiza perso, mas a gente tem alguns processos que que tem esse essa atualização. Sim, talvez vale a gente deixar mapeado e assim já tá sendo feito. Eu só se não se não me engano a gente já tá persistindo a última versão. Eu só não sei se a gente tá buscando com a versão de person. Acho que o ponto no backend seria só esse. Em vez de pegar person versão última, não pegar o que tá na lápina, né? e incrementando.  
**Aurelio Saraiva:** Isso tem aí que tá. Tem que pegar o que tá na lap.  
**Renato Filippelli:** Ja.  
**Aurelio Saraiva:** Ele vai retornar o pelo inteiro. Eu modifico o resultado e mando tudo novamente.  
**Marcelo Rodrigues (Marcelinho):** O pet é na mão, né? do nosso lado, a gente sai.  
**Aurelio Saraiva:** O pet é na mão, tá? Assim, não,  
**Renato Filippelli:** ไป  
**Aurelio Saraiva:** não, não precisa ser exatamente na mão, tá, Marcelinho? Eh, eu acho que a gente conseguiria, a gente poderia otimizar esse processo no próprio to kit, tá?  
   
 

### 00:17:15

   
**Aurelio Saraiva:** Eu poderia ter um end point lá que assim que já passa a versão já,  
**Marcelo Rodrigues (Marcelinho):** Дать. M.  
**Aurelio Saraiva:** ele já coleta. Eu mando um eh eu mando alguns parâmetros de aí sim pet, né? Só que ele faz o me automaticamente lá na no tok kit e mando o pood completo sempre, sabe? Poderia abstrair toda sua complexidade aí na no tok kit. Esse é um negócio que eu tinha conversado com o Edu há um tempo atrás aí de a gente ter um end point lá, um método que abstrai essa complexidade aí, né, de ter que buscar a última versão e fazer a alteração e mandar tudo, tá? Tá? De qualquer forma, ô Renato,  
**Renato Filippelli:** Угуm.  
**Aurelio Saraiva:** a gente precisa eh eu acho que é importante a gente listar o que que a gente tá editando em dados de imperso, tá?  
**Rudolfo Borges Oliveira:** Ja.  
**Aurelio Saraiva:** Eh e a gente eh fazer depois uma uma outra conversa, cara, que dado direito que a gente tá editando em pér que eu preciso da política para fazer isso, tá? Porque teoricamente eu não não deveria estar escrevendo persos de política, tá?  
   
 

### 00:18:18

   
**Aurelio Saraiva:** assim paraa primeira versão que cara a gente vai seguir assim, né? Mas a gente tem que revisar, né? Porque as políticas estão escrevendo de perto, tá? Eh, talvez a gente não deveria, tá? Porque, cara, seu cliente não informou porque que a gente tá escrevendo lá,  
**Renato Filippelli:** Bom, acho que é justamente isso. A gente não coletou em nenhuma jornada, né? Mas eu vou listar e eu compartilho com vocês no canal.  
**Aurelio Saraiva:** não.  
**Renato Filippelli:** Fechou.  
**Aurelio Saraiva:** Beleza.  
**Renato Filippelli:** V1 versão person alteração, né? Resumo isso. Fechou.  
**Aurelio Saraiva:** É o que o que o que talvez a gente possa fazer com com os clain ali, tá? Porque os clan vão ficar desatualizados, tá? Porque assim, eh, quando o Alf tá, ele for fazer a validação ali, né, ele escreve na V1, né, né, Rodolf? Ele escreve, não, escreve na V2, né, o e-mail e o telefone,  
**Rudolfo Borges Oliveira:** P2.  
**Aurelio Saraiva:** né, eh,  
   
 

### 00:19:18

   
**Rudolfo Borges Oliveira:** Isso.  
**Aurelio Saraiva:** e aí passa pelo BFF também, isso aí, né?  
**Rudolfo Borges Oliveira:** Depois o PFF escreve também um contato do tipo par  
**Aurelio Saraiva:** E a gente e a gente não conhece nesse momento, a gente conhece a  
**Rudolfo Borges Oliveira:** no no ATP.  
**Aurelio Saraiva:** lap.  
**Rudolfo Borges Oliveira:** Não, a gente teria a opção de LAPS. A gente que não tá usando, né? A gente tá fazendo tudo via pelo Keness, até escrita em person. A gente pega o person ID com access token e depois faz o o  
**Aurelio Saraiva:** Uhum.  
**Rudolfo Borges Oliveira:** vai faz um um um post em  
**Aurelio Saraiva:** Tá, mas a gente tem algum evento,  
**Rudolfo Borges Oliveira:** contato.  
**Aurelio Saraiva:** mas a gente tem algum evento no frontend, né, que quando concluir a operação, né, e a gente pode conectar direto no no microfrontend.  
**Rudolfo Borges Oliveira:** Tem tem um evento de un complete quando termina processo de ATP.  
**Aurelio Saraiva:** que tem o processo de um complet, né? E aí a gente  
**Rudolfo Borges Oliveira:** Eita,  
**Aurelio Saraiva:** eh a gente pode capturar o e-mail e telefone, né? E o BFF de autoon escrever na na V1.  
**Rudolfo Borges Oliveira:** dá para passar o ON Complete recebe um um deira lá.  
   
 

### 00:20:32

   
**Rudolfo Borges Oliveira:** É qualquer tipo de informação que daria pra gente passar. A gente não passa hoje, mas daria para passar os contatos.  
**Aurelio Saraiva:** Tá? Porque aí a gente aí a gente cria uma rota no BFF, tá? Que eh que persiste esses dados na V1 da Long Application,  
**Rudolfo Borges Oliveira:** Perfeito.  
**Aurelio Saraiva:** da da Long Application.  
**Rudolfo Borges Oliveira:** Dá passar até o token que a gente usa para poder escrever na na V2, né? Não sei se não lembro se a V1 tem a opção de token.  
**Aurelio Saraiva:** É, a V1 não tem,  
**Rudolfo Borges Oliveira:** Não tem, né?  
**Aurelio Saraiva:** a V1 não tem o prof,  
**Rudolfo Borges Oliveira:** Só  
**Aurelio Saraiva:** mas se tiver os dados já validados já já dá para persistir ali.  
**Rudolfo Borges Oliveira:** V2.  
**Aurelio Saraiva:** E aí, eh, eh, no geral, quase sempre vai ser o mesmo telefone e o mesmo e-mail que a pessoa já informou, que já tá em Aquisition, né? Eh, exceto se a pessoa alterou o e-mail ou telefone durante a durante a jornada, né?  
**Rudolfo Borges Oliveira:** Perfecto.  
**Aurelio Saraiva:** Tá, entendeu? Ô, Renato, aí talvez a gente, só pra gente poder pegar esses dados ali.  
   
 

### 00:21:29

   
**Renato Filippelli:** É, você acha que isso vale para  
**Aurelio Saraiva:** Não, não,  
**Renato Filippelli:** V1?  
**Aurelio Saraiva:** não, não, não. Assim, se, se a gente, se a gente tá chegando com e-mail e telefone ali, tá? Depois a gente ajusta esse ponto aí, tá? Não acho que a gente ajusta na V2, tá? Mas só para ter no radar esse pra gente pegar esse  
**Renato Filippelli:** Boa.  
**Aurelio Saraiva:** cenar.  
**Renato Filippelli:** É que que era um retorno ali do do on e atualizaron lap com a versão ali que tá rodando, no caso backend aut, né?  
**Rudolfo Borges Oliveira:** Exato. Eu vou criar aqui uma um teste também pra gente passar essas coisas.  
**Marcelo Rodrigues (Marcelinho):** E aí quando faz um onboarding que ele migra os dados da V1 para V2, ele faz um replace  
**Rudolfo Borges Oliveira:** Ele tem tem uma tem uma estrutura lá que identifica qual o contato mais recente,  
**Marcelo Rodrigues (Marcelinho):** V2.  
**Rudolfo Borges Oliveira:** se é o contato verif. Ele tem essa usa essas regras, né, para poder decidir qual informação ele vai considerar.  
**Marcelo Rodrigues (Marcelinho):** Ah, então rola me então se não tiver numa,  
**Rudolfo Borges Oliveira:** Exatamente.  
   
 

### 00:22:24

   
**Rudolfo Borges Oliveira:** Volumé.  
**Marcelo Rodrigues (Marcelinho):** ele não mata. Ah, então show.  
**Rudolfo Borges Oliveira:** Exatamente. E aí para tudo, para endereço, os dados da próprio atributo dos atributos de person. a gente tentar fazer um mertados.  
**Aurelio Saraiva:** É, de qualquer forma o quando faz o merge lá para ele sempre vai dar preferência para overf, né?  
**Marcelo Rodrigues (Marcelinho):** Isso é eu acho que um problema que a gente pode ter é na hora da assinatura, né, do contrato, porque quando a gente manda lá o token por e-mail, ele vai pegar do contato, né, da pessoa.  
**Aurelio Saraiva:** Isso.  
**Marcelo Rodrigues (Marcelinho):** para mandar o a assinatura,  
**Renato Filippelli:** E ela vai  
**Marcelo Rodrigues (Marcelinho):** né, por e-mail.  
**Rudolfo Borges Oliveira:** Nossa depois  
**Marcelo Rodrigues (Marcelinho):** Aí acho que isso é um ponto que a gente precisa ver.  
**Renato Filippelli:** é  
**Rudolfo Borges Oliveira:** de antes.  
**Marcelo Rodrigues (Marcelinho):** É, é assinatura é antes de Long.  
**Aurelio Saraiva:** Yes.  
**Renato Filippelli:** no componente de BSP contracts.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renato Filippelli:** Não sei se ele pega o verified, né, na versão que a gente tá  
**Marcelo Rodrigues (Marcelinho):** Isso. Eu acho que ele não pega verified,  
   
 

### 00:23:24

   
**Renato Filippelli:** mandando.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Não, acho que não pega. Mas, mas tá, mas é, é tudo bem assim para V1, tá? A V2 a gente vai, a gente resolve esse ponto aqui.  
**Renato Filippelli:** É que talvez só tenha um ajuste do lado deles. Acho que é isso que o Marcelinho levantou.  
**Aurelio Saraiva:** Uhum.  
**Renato Filippelli:** Eu troco uma ideia com Natã também.  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Renato Filippelli:** Fechou.  
**Marcelo Rodrigues (Marcelinho):** mas aí pegaria da V2. Seria isso? Não  
**Aurelio Saraiva:** Não, não.  
**Renato Filippelli:** Опа.  
**Aurelio Saraiva:** Da V1. Pego da V1. É porque eles vão pegar da versão de uma versão específica, né? Então assim,  
**Marcelo Rodrigues (Marcelinho):** entendi.  
**Aurelio Saraiva:** como a gente vai passar long uma versão específica, vai ter uma versão eh definida de personation e eles vão sempre consultar dessa versão, né? Para eles é tanto faz se é V1 V2, né?  
   
 

### 00:24:07

   
**Marcelo Rodrigues (Marcelinho):** Uhum. É assim que a gente passa na versão, né?  
**Renato Filippelli:** Не.  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Mas aí a é que eu perdi só esse ponto.  
**Renato Filippelli:** M.  
**Marcelo Rodrigues (Marcelinho):** Eh, eu tô imaginando que aqui a gente deu replace, a gente tá na V1. A gente deu replace na V2 que atualizou o endereço. A gente teve esse merg para V1 do e-mail.  
**Aurelio Saraiva:** Então não, se a pessoa alterou ou não  
**Marcelo Rodrigues (Marcelinho):** Aí a gente vai com ele desatualizado lá. Em que momento que a gente vai atualizar para gerar depois o contrato no e-mail certo?  
**Aurelio Saraiva:** nesse momento que o esse evento que o Rodolfo comentou aí do ID, tá? Ele tem um on complete ali, tá? Então nesse on complete a gente vai fazer um operate, né? Eh, só que o o que o Renato comentou aqui é que eh pra gente deixar, por exemplo, só para fazer esse esse chamar esse end point na V2. Então, a gente não precisa se preocupar agora com a V1, né?  
   
 

### 00:24:59

   
**Aurelio Saraiva:** Tá tudo bem, porque o o número é bem limitado, a gente só quer eh avançar até o final. E a V2 a gente vai fazer esses ajustes finais aí de esses ajustes de fluxo, né? Aí a gente mapeia para fazer esse update aí nesse momento que eu tô fazendo o ATP já. Tá, eu acho que e aí o mais importante agora é mapear também onde que a gente tá usando person sem versão, tá? Isso precisa estar sempre fixado na versão.  
**Rudolfo Borges Oliveira:** É,  
**Renato Filippelli:** Beleza.  
**Rudolfo Borges Oliveira:** a gente usa no TP escrever no contato e usa em dados adicionais, mas sempre V2. Aí você tá escrevendo V2. Esse é um ponto também, né? Dados adicionais, não seria o problema. Dados adicionais estão na V2.  
**Aurelio Saraiva:** Dados adicionais.  
**Renato Filippelli:** Uhum.  
**Rudolfo Borges Oliveira:** É que é a eh patrimônio  
**Aurelio Saraiva:** Por que dados adicionais? Ah,  
**Rudolfo Borges Oliveira:** patrimônio  
**Aurelio Saraiva:** não. Dos adiccionais tá na Ah, tá, tá escrevendo na V2.  
**Rudolfo Borges Oliveira:** é de ver do  
**Aurelio Saraiva:** Ah, tá.  
   
 

### 00:26:08

   
**Aurelio Saraiva:** Esse tem que tá escrevendo também na V1,  
**Rudolfo Borges Oliveira:** tá mais lá a gente tem live lá a gente tá usando  
**Aurelio Saraiva:** mas ali a gente tem a lap, né? Tá beleza. Aí a gente tem a lap ali. Aí o que dá para fazer é mantém o V2, tá? Ali porque já tá autenticado, né? Eh,  
**Rudolfo Borges Oliveira:** também.  
**Aurelio Saraiva:** escreve na V1 também ali. Aí pega a versão e sobreescreve.  
**Rudolfo Borges Oliveira:** Beleza.  
**Aurelio Saraiva:** Entendeu, Renato? tá com interrogação na cabeça.  
**Renato Filippelli:** Mas não é, eu não entendi não. Da dados adicionais tá salvando na person V2.  
**Rudolfo Borges Oliveira:** Isso. A gente vai ter que salvar na V1 também.  
**Renato Filippelli:** E aí do lado da a da Láp a gente não tem a versão atualizada depois de passar dessa dessa  
**Rudolfo Borges Oliveira:** Não  
**Renato Filippelli:** etapa, né? como que a gente iria sincronizar.  
**Rudolfo Borges Oliveira:** tinha uma ideia de sempre que atualizasse first a gente ia atualizar a a lá conversa  
   
 

### 00:27:02

   
**Renato Filippelli:** Mas aí você a gente tá na V1, né, da de Person.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renato Filippelli:** a gente tá salvando as V1,  
**Rudolfo Borges Oliveira:** não,  
**Renato Filippelli:** no  
**Rudolfo Borges Oliveira:** eu vou só eu vou gravar na V1 também. É foi para mentor, a gente vai manter a V2 e vou persistir na V1 dados adicionais.  
**Renato Filippelli:** caso.  
**Rudolfo Borges Oliveira:** Vai você nas duas nas  
**Aurelio Saraiva:** É,  
**Rudolfo Borges Oliveira:** duas.  
**Aurelio Saraiva:** e aí é tem que atualizar só a Long Application com a versão de person  
**Rudolfo Borges Oliveira:** Exato.  
**Aurelio Saraiva:** atualizada.  
**Renato Filippelli:** No caso,  
**Rudolfo Borges Oliveira:** Vou fazer o que vocês vão fazer ali,  
**Renato Filippelli:** a gente vai ter que ter  
**Rudolfo Borges Oliveira:** né? Eu eu vou pegar a eu vou pegar outro kit, vou pegar a versão, né? E vou fazer um um pet adicionando ali esses dados adicionais.  
**Renato Filippelli:** Mas aí a gente precisa criar um um end point para persistir isso, né? Para atualizar a versão de personal.  
**Aurelio Saraiva:** Já já tem, já existe um existe um put lá em  
**Marcelo Rodrigues (Marcelinho):** Já  
**Aurelio Saraiva:** que você passa o person ID, né, a lapid e a versão e ele atualiza a versão na lap também.  
   
 

### 00:28:00

   
**Aurelio Saraiva:** Já deixa  
**Renato Filippelli:** E quem que vai fazer isso? É o microfront de dados adicionais ou  
**Aurelio Saraiva:** eu,  
**Renato Filippelli:** AB?  
**Aurelio Saraiva:** acho que o microfrontend no no seu BFF ele já faz isso já.  
**Rudolfo Borges Oliveira:** Tá  
**Renato Filippelli:** No caso seria o Rodolfo fazendo isso.  
**Rudolfo Borges Oliveira:** adicionais.  
**Aurelio Saraiva:** Isso, ó. Tem esse daqui, ó. Acho que você até mandou ver esse aqui, ó. Você passa o a lapsa a láp ed aqui, né? E aqui eu passo o parson e o número da versão. E aí ele faz o update lá da lá do participante.  
**Renato Filippelli:** Então, recapitulando, a gente tem em dados adicionais em pers V1, né?  
**Rudolfo Borges Oliveira:** Só vai um e atualiza lá.  
**Renato Filippelli:** atualizar LAP com person version. E aí a gente tem do lado da BU eh utilizar person e toda a atualização com base na version através do recurso PEF, certo? ização na person conversamente via  
**Rudolfo Borges Oliveira:** Tem também complete,  
**Renato Filippelli:** TEF.  
**Rudolfo Borges Oliveira:** né? Retornar os dados e ospite.  
**Renato Filippelli:** Mas é não,  
**Rudolfo Borges Oliveira:** para ver  
**Renato Filippelli:** mas tem tá eh retornar dados  
**Rudolfo Borges Oliveira:** dochou.  
**Renato Filippelli:** de de claim.  
**Aurelio Saraiva:** Gente, eu vou precisar ele ir para outra, tá?  
**Renato Filippelli:** Um complete.  
**Aurelio Saraiva:** Coisa não.  
**Renato Filippelli:** Boa. Valeu. Acho que é isso. Fechou.  
**Rudolfo Borges Oliveira:** Eu vou atualizar agora o André e o Lucas tem agora também com essas pessoal.  
**Renato Filippelli:** Valeu,  
**Marcelo Rodrigues (Marcelinho):** Ла. M.  
   
 

### A transcrição foi encerrada após 00:30:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr