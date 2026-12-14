# ð Observações  

 31 de mar. de 2026

## \[User Account\] Daily

Convidados [User Account Squad](mailto:user-account-squad@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [\[User Account\] Daily](https://www.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjAzMzFUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit) 

Registros da reunião [Transcrição](?tab=t.72b34wvt76oz) 

  

### Resumo

A equipe decidiu um novo fluxo de erro para validação de chaves Pix por CPF divergente, discutiu as implicações dessa mudança no orquestrador e avançou com a implementação de *endpoints* unificados.  
  
**Validação de CPF em Chaves Pix**  
Decidiu-se remover a lógica de exclusão da chave Pix para evitar um *breaking change* em caso de CPF divergente. O fluxo agora retorna um erro via BFF que encerra o processo no orquestrador, ignorando a política de validação.  
  
**Implicações da Devolução de Erro**  
A equipe analisou que um erro na validação deixará a chave anterior registrada, impedindo retentativas do mesmo tipo de chave. Confirma-se que, com erro de CPF, o processo é interrompido sem rodar a política de validação.  
  
**Progresso de Endpoints e CAFKA**  
O *pull request* para o *endpoint* unificado de criação e validação de dados foi enviado para revisão de código. O trabalho no CAFKA está sendo finalizado para adicionar campos da conta, e *mocks* foram criados para simular políticas de validação.

### Detalhes

  - **Discussão sobre a Validação de CPF em Chaves Pix**: A equipe discutiu um ponto de conflito no \*pull request\* (PR) relacionado à validação de chaves Pix, especificamente quando o CPF fornecido difere do CPF cadastrado no \*Online Persons\*. Inicialmente, a ideia era remover a chave no momento da validação para simplificar o fluxo, mas essa ação gerou controvérsia, pois poderia causar um \*breaking change\* e afetar benefícios ([00:00:00](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.oqs7ao5fm5lu)). Decidiu-se remover a lógica de exclusão da chave, e o novo fluxo será simplesmente retornar um erro pelo BFF, que será repassado ao orquestrador caso o CPF não corresponda, ignorando a execução da política de validação ([00:01:06](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.3orn3dtg8jw5)).
  - **Implicações da Devolução de Erro no Fluxo de Cadastro**: A equipe analisou como o retorno de um erro pela validação afetaria o fluxo no \*front-end\* e no orquestrador. Se a validação retornar um erro, a chave que foi criada anteriormente ficará registrada, e uma tentativa subsequente de cadastro do mesmo tipo de chave (como "Pix" se já existir um tipo "Pix") não será permitida. Rudolfo Borges Oliveira explicou que o erro seria retornado ao orquestrador, que encerraria o fluxo, e o cliente precisaria reiniciar o processo \*LAP\* (Live Action Point) se quisesse tentar novamente. Havia preocupação sobre como lidar com o botão "tentar novamente" na tela de erro, pois para a retentativa funcionar, a chave criada teria que ser deletada, o que o BFF e o \*app\* não fariam facilmente sem devolver o ID da chave no erro, algo que David Alves Pereira considerou "muito esquisito".
  - **Definição da Lógica de Erro para CPF Divergente**: Foi confirmado que, se houver um erro de CPF divergente, o processo será interrompido sem rodar a política de validação ([00:01:06](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.3orn3dtg8jw5)). A decisão final é que, se o erro ocorrer, o BFF devolverá um erro que matará o fluxo do lado da aplicação e o orquestrador receberá esse erro, encerrando a tentativa do usuário. Lucas Souza confirmou que essa validação se aplica somente quando o CPF é usado como chave Pix; outros tipos de chave seguirão o fluxo normal de política ([00:02:39](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.em5t79m336bm)).
  - **Atualizações e Estrutura do End Point Unificado de Criação e Validação**: David Alves Pereira informou que enviou o \*pull request\* para o \*end point\* unificado de criação e validação de dados, que já está em revisão de código por parte da equipe \*corp\* ([00:02:39](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.em5t79m336bm)). David Alves Pereira também mencionou ter começado a trabalhar no \*end point\* de deleção, utilizando a \*branch\* do \*get\* para aproveitar recursos existentes. A expectativa é testar o fluxo completo—criação, validação, obtenção de resposta via \*get\* e deleção—assim que a validação do \*LAP\* estiver pronta ([00:04:06](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.ipmmlshp93o)).
  - **Progresso em Dados Adicionais no BFF e Questões do CAFKA**: Rudolfo Borges Oliveira atualizou sobre o progresso na obtenção de dados adicionais no BFF, mencionando que já fez as chamadas para \*person\* e \*LAP\*. Rudolfo Borges Oliveira planeja integrar o \*front\* para o \*post\* dos dados, mas há uma questão técnica sobre a utilização de uma biblioteca de plataforma \*GraphQL\* que está em um \*draft PR\* de outra pessoa, o que pode atrasar o consumo dos dados. A decisão provisória é subir o código consumindo o \*LAP\* diretamente para obter o \*pur ID\* e destravar o fluxo, voltando para implementar o \*GraphQL client\* posteriormente ([00:05:20](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.yh3s7ksc38se)). Thiago Kido também mencionou estar finalizando o trabalho no CAFKA, o que envolve adicionar campos da conta vinculada ao Pix, mas antecipa possíveis \*feedbacks\* no PR sobre a necessidade de incluir o SQS entre o consumo e o processamento da mensagem, dependendo do trabalho de Aurélio ([00:01:06](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.3orn3dtg8jw5)).
  - **Criação de Mocks para Simulação de Política**: Thiago Kido comunicou ter criado \*mocks\* no projeto da \*Acreditas\* para simular o funcionamento de uma política de validação. Esses \*mocks\* foram configurados para que, se o primeiro dígito do CPF for de zero a quatro, o retorno seja "rejeitado", e de cinco para cima, o retorno seja "aprovado" ([00:06:38](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.dnuglr5potoo)). David Alves Pereira e Rudolfo Borges Oliveira discutiram as configurações necessárias, como as variáveis de ambiente, para testar a integração do BFF com \*person\* localmente ([00:08:04](https://docs.google.com/document/d/1pOgO6Ky5RFMmH_nip6QIqA6P4xbcE8RrUTWidgyzN8A/edit?ouid=108913238464406425154#heading=h.sh57w01vchih)).

### Próximas etapas sugeridas

  - \[Thiago Kido\] Abrir PR: Abrir PR e verificar feedback da comunidade sobre a implementação SQS e potenciais conflitos com a estrutura do Aurélio.
  - \[Rudolfo Borges Oliveira\] Coordenar Estratégia: Combinar e alinhar estratégia de implementação com Mateus e Aurélio.
  - \[Rudolfo Borges Oliveira\] Subir Implementação: Subir implementação atual com Stonaláp direto Point para obter o pur ID e destravar o fluxo de dados adicionais.
  - \[David Alves Pereira\] Enviar Print: Enviar print do arquivo config. Envi para Rudolfo testar localmente a integração com Person.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ethIzvYy28sCQimMiPnJDxIPOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 31 de mar. de 2026

## \[User Account\] Daily - Transcrição

### 00:00:00

   
**Thiago Kido:** Eh, vão pedir para vão dar vão chegar nesse ponto aí, você vai ver  
**Rudolfo Borges Oliveira:** Sì.  
**Thiago Kido:** só que puxa, né?  
**Lucas Souza:** Acho que somos nós hoje, hein, galera.  
**Thiago Kido:** Deixa eu ajustar aqui. Bom, vamos lá. Eh, bom, esse que tá em code review é o que a gente entrou mais cedo na dele aqui para discutir. A gente tava tinha pensado num fluxo de remover a chave quando fosse identificado que o CPF fornecido na chave Pix é diferente do que tá cadastrado online Persons.  
   
 

### 00:01:06

   
**Thiago Kido:** uma validação que o Aurélio tinha pedido e a gente falou: "Bom, para facilitar o fluxo, viu que não bateu, na hora de validar a gente já exclui, mas esse foi o ponto que gerou uma polêmica ali no PR. Eh, o Aurélio comentou que isso acaba gerando uma um break change ali, pode afetar benefícios e tal. Então isso é uma coisa que a gente vai retirar do do fluxo. Então o que vai ficar é que se não bater o CPF, a gente não vai rodar a política e vai só devolver um erro e esse erro vai voltando, né, BFF pro fronte até bater lá no no orquestrador. Então a gente vai seguir dessa forma. Aí qualquer coisa, se de repente alguém achar que precisa alterar alguma coisa, a gente retoma um assunto de de ver como é que contorna toda essa questão aí. E eu tô terminando já essa do Cafka. Eh, na verdade é o do Cafica aí com uma outra que tá em tudo, que eu acabei não puxando ela junto, mas para adicionar alguns campos de da conta vinculada ao Pix, né, que mostra na tela de confirmação lá, precisa ter essas informações, então precisa adicionar esses dados junto. Uma coisa que eu já tô vendo que talvez vai pegar um pouco na SPR é a questão do CAFCA, que o pessoal geralmente pede para colocar entre o consumo da mensagem e de fato processar ela o SQS.  
   
 

### 00:02:39

   
**Thiago Kido:** Só que essa estrutura do SQS, quem tá colocando lá em Loan é o Aurélio. O o PR dele ainda não subiu. Eh, vou abrir o PR e ver o que que a galera fala. Se falarem, ah, mas o SQS aí vai ter que esperar talvez o Aurélio subir a estrutura dele ali para para eu colocar no meu ali para não conflitar. Mas é isso.  
**Lucas Souza:** O o a validação de CPF que não vai que que a gente tá colocando é só quando o cara informa CPF como chave Pix, né? Aí quando for outro tipo de chave vai rodar política normal e aí a gente vai conseguir validar se é  
**Thiago Kido:** Isso.  
**Lucas Souza:** o se o dono do da chave Pix é a pessoa mesmo. Beleza?  
**Thiago Kido:** Isso.  
**Lucas Souza:** OK. Valeu,  
**Thiago Kido:** Quer comentar aí, David?  
**David Alves Pereira:** Bom, essa do criar point unificado, eh, para criar valida dados, eu já já mandei já, tá invalidation, mas foi ontem.  
**Rudolfo Borges Oliveira:** เ  
**David Alves Pereira:** Eh, essa que tá em code review aí, tá?  
**Thiago Kido:** Oi,  
**David Alves Pereira:** Eu abri o PR ontem no fim do dia, tava em draft lá,  
**Thiago Kido:** M.  
**David Alves Pereira:** subi para testar e tal, aí agora tá em eh em code review mesmo.  
   
 

### 00:04:06

   
**David Alves Pereira:** Tô aguardando aí a aprovação do pessoal lá de corp lá,  
**Rudolfo Borges Oliveira:** Eu  
**David Alves Pereira:** né?  
**Thiago Kido:** He.  
**David Alves Pereira:** E essa outra aí eu já comecei, aí eu fiz a brente em cima dessa do get para aproveitar as coisas que já tinha ali mesmo, né? Então, eh, já fiz aqui o end point, já só vou testar. Acho que depois do valid date aí já dá para testar o delite. Eh, quando assim que o valid date da lua tiver pronto, dá para testar um fluxo legal assim, fazer uma integraçãozinha mesmo via BFF, criar um fix ali e esperar uma resposta no get, fazer a deleção, né, e tudo via BFF mesmo. Já dá para fazer para ver se um fluxo, se o fluxo ficou redondinho ali, tá? No.  
**Rudolfo Borges Oliveira:** acho que dessa que tá em coda, tem code review. Já já subi já. Motos aprovou. Essa aí é mais estrutural. Eu coloquei dentro do época de dados adicionais. A gente tinha um época mais nesse sentido. Aí eu comi com Lucas colocaria dentro do dados adicionais, mas essa foi mais para centralizar ali a forma como a gente obtém o o Lapedin.  
   
 

### 00:05:20

   
**Rudolfo Borges Oliveira:** Então já aprovou, já subi. Eu sigo nessa nessa do BFF dados adicionais. Já fiz a chamada para person, fiz a chamada para LAP. Aí eu tava fazendo a ligação ali já com front, né, para fazer o post, adicionar os dados. Mas daí o Mateus também fez um comentário ali no Atlético, abriu mais cedo para usar uma biblioteca o plataforma graphical que retorna todos os dados ali a partir de um lado para di. Só que essa, o client tá dentro do de um draft de um personer, esqueci o nome, acho que é Marina, então teria que esperar ela subir o ferre dela para pegar essa esse client e passar consumindo lá para a partir da estrutura que o Mateus comentou. Aí eu mandei mensagem para ela para entender ali mais ou menos a expectativa dela de subir essa essa PR. Eles que não tem ainda essa expectativa que é conversar na dele que dar um retorno depois. O que eu vou combinar aqui com o Mateus e com Aurélio é que eu vou subir da forma como tá com Stonaláp direto Point, só pra gente pegar o pur ID e destravar isso aí se em frente e depois for caso a gente volta e passa a consumir ali o o graph que a que a a Marina criou client.  
   
 

### 00:06:38

   
**Rudolfo Borges Oliveira:** Então acho que essa falta bem pouquinho para terminar aí teria que testar o teste desse dessa aí tem que ser ali em stage, né? Porque tem a questão lá do pur e tudo mais. Então tem que passar pro stage, não consegui testar o local, mas aí eu subindo ali eu eu testo e aí eu volto para essas duas que acho que essa a gente conversou ontem. É só ajustar uns pontos ali que o que o David foi passando ali, que tem que passar o láped em alguns ends e acho que mudou também o nome de um dos campos, né, que passou a ser validation. Acho que é isso aí, pelo que eu tinha malado. E aí a gente também testa porque não testamos ainda integrado esses dois pontos, mas acho que essa de baixo é dois pontinhos rápidos pra gente concluir. Eu acho que não tem nada. Acho que acho que não tem mais nenhuma tes  
**Thiago Kido:** Uma  
**Rudolfo Borges Oliveira:** acaba.  
**Thiago Kido:** coisa que eu esqueci de comentar, eu criei alguns moques lá naquele projetinho do mock da Acreditas para a gente conseguir validar a como se fosse uma política rodando,  
**Rudolfo Borges Oliveira:** Você  
**Thiago Kido:** né? Então, de zero a de zer a 4, no primeiro dígito do CPF é rejeitado.  
   
 

### 00:08:04

   
**Thiago Kido:** De cinco para cima, ele retorna aprovado. Fechou? É isso.  
**Rudolfo Borges Oliveira:** você consegue bater lá no BFF, David? Já em stage? Já você tem isso aí.  
**David Alves Pereira:** O valid, eu acho que não tá em stage ainda da  
**Rudolfo Borges Oliveira:** Não,  
**David Alves Pereira:** L.  
**Rudolfo Borges Oliveira:** mas o aquele BFF lá do outro você criou,  
**Thiago Kido:** Так.  
**Rudolfo Borges Oliveira:** você conseguiu bater lá no no stage?  
**David Alves Pereira:** Aham.  
**Rudolfo Borges Oliveira:** Consegui boa lá passando pelo con  
**David Alves Pereira:** Tem, tem que é, tem que,  
**Rudolfo Borges Oliveira:** aqui.  
**David Alves Pereira:** não sei se tu colocou aquele ponto N vzinho lá com as variáveis do, eh, com as variáveis da aplicação, tem que ter lá dentro do BFF lá. Aí tu consegue chamar porque ele usa ela, sabe?  
**Rudolfo Borges Oliveira:** Ah, não. Tava pensando em chamar diretamente o BFF, só para poder fazer um teste ali na integração com com  
**David Alves Pereira:** Ah, tá sim.  
**Rudolfo Borges Oliveira:** person.  
**David Alves Pereira:** A menina subiu o coiso agora lá. Vai tá, não vai tá, né? Vai tá só o Vai tá só o Mascal tu consegue testar, tá? a integração com Pon, se você quiser,  
**Rudolfo Borges Oliveira:** Mas não depende do da autenticação que vem do Cong.  
**David Alves Pereira:** não, porque ah, a não ser que você vai pegar os dados daquele account ada, alguma coisa assim que vem ali, né, da informação que você tá recebendo.  
**Rudolfo Borges Oliveira:** É isso.  
**David Alves Pereira:** Tu tu tá pegando a pão pelo quê? Pela lap.  
**Rudolfo Borges Oliveira:** É, eu pego o person ID para lapí o PF do da  
**David Alves Pereira:** Então, dá para chamar,  
**Rudolfo Borges Oliveira:** B2.  
**David Alves Pereira:** mas só que tu tem que ter aquela config. Envi lá. Eu vou te mandar um print aqui para você entender aí.  
**Rudolfo Borges Oliveira:** Tá b fechado. Então,  
**David Alves Pereira:** Tipo,  
**Rudolfo Borges Oliveira:** dá para testar aqui o local.  
**David Alves Pereira:** localmente você é como se você fosse a aplicação stage, sabe? Porque você tá usando as credenciais da sua aplicação stage, entendeu?  
   
 

### A transcrição foi encerrada após 00:10:11

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr