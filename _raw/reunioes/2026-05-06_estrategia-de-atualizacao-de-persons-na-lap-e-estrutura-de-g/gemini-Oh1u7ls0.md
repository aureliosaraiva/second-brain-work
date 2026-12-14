# ð Observações  

 mai. 6, 2026

## Estratégia de atualização de Persons na LAP e estrutura de Grayzone

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [Estratégia de atualização de Persons na LAP e estrutura de Grayzone](https://calendar.google.com/calendar/event?eid=Mm9jdTJpNjRibmw0Yzkwa2Z2bXFpdXY5dDMgbWFyY2Vsby5yb2RyaWd1ZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mfIPYYfQSzwxF_xzpnoouKA832AvIZCGxzOOh1u7ls0/edit?usp=drive_web&tab=t.w75v95sbcgsl) [Gravação](https://drive.google.com/file/d/1vPw3rngCk-yAsjxpLqcTCmyOyVRSMkeK/view?usp=drive_web) 

  
  

### Resumo

Equipe definiu fluxo para atualização de dados na aplicação e estruturou gestão de tarefas manuais.  
  
**Atualização de dados pessoa**  
A equipe acordou usar o Backend For Frontend para atualizar a versão da pessoa na Low Application. Esta solução de curto prazo evita acoplamento direto entre sistemas durante o fluxo de autenticação.  
  
**Estrutura de tarefas operacionais**  
Foi implementado o uso de analyses dentro da Low Application para gerenciar o backoffice. O sistema vincula tarefas manuais a etapas do fluxo, permitindo revisões e conclusões automáticas.

  
  

### Próximas etapas

  - \[O grupo\] Discutir Plataforma: Conversar com Zanon e equipe sobre a proposta de uso de External ID.
  - \[Marcelo Rodrigues (Marcelinho)\] Melhorar Descrição: Melhorar a descrição registrada da solução de curto prazo.
  - \[Aurelio Saraiva\] Enviar PR: Enviar o link do Pull Request (PR) sobre a evolução de análise.

  
  

### Detalhes

  - **Replicação de Informações de Persona e Acoplamento de Sistemas**: Aurelio Saraiva explicou que as informações são replicadas para a \*person\* (pessoa) para uso em outros sistemas, e que o sistema de \*benefit\* salva essas informações como \*person\* e não utiliza a \*account\* \[i\]. Marcelo Rodrigues (Marcelinho) observou que \*application\* e \*person\* parecem ser sistemas independentes e sugeriu que falta uma amarração ou visão de plataforma que os torne concisos, questionando se essa responsabilidade deveria ser do BL \*application\* \[i\]. Eles concluíram que a atualização de propagação gera um grande acoplamento em \*application\*, o que não faria sentido, e que ainda falta um componente para unificar os três sistemas \[i\].
  - **Atualização Automática da Versão de Persona**: Aurelio Saraiva estava a favor de realizar a atualização da \*person\* automaticamente, mas esclareceu que isso só é possível se houver 100% de certeza de que a V2 de \*person\* está sendo usada \[ii\]. O uso da V1 impede essa atualização automática, pois não há controle sobre o efeito colateral (\*side effect\*) da versão gerada \[ii\].
  - **\*\*Estratégia Proativa de Atualização de \*Person\*\*\***: Aurelio Saraiva propôs que, nos processos que envolvem a atualização de dados da \*person\*, a \*Low Application\* (LAP) deveria ser atualizada proativamente logo após a atualização da \*person\* \[iii\]. Esta atualização manual seria a peça que falta, especialmente quando dados da pessoa são editados, como na tela de dados adicionais \[iii\]. Marcelo Rodrigues (Marcelinho) levantou a questão de que este problema pode ocorrer em outras etapas da esteira, além do \*One-Time Password\* (OTP), se a coleta de dados pessoais for expandida \[iii, iv\].
  - **Componente OTP e Dependência da LAP**: Discutiu-se que o componente de OTP, embora não dependa da \*Low Application\* para a autenticação, faz parte de uma jornada que conhece a LAP \[iv, v\]. Aurelio Saraiva mencionou que o componente de OTP emite um evento para a jornada \*web\* quando concluído, permitindo que as informações do usuário (como telefone) sejam cadastradas manualmente na \*person\* \[v\]. Esse processo de cadastro manual na \*person\* geraria uma nova versão, que então atualizaria a LAP \[vi\].
  - **Acoplamento de Regras e Arquitetura da Plataforma**: Marcelo Rodrigues (Marcelinho) expressou preocupação de que a plataforma não se envolva o suficiente nos problemas específicos, sugerindo que, embora deva ser genérica, deveria ter uma camada opcional para resolver problemas \[vi\]. Argumentou que, se tudo está convergindo para a \*Loan Application\*, faria sentido ter um componente que comande o genérico para acoplar regras dentro da LAP e realizar a atualização \[vii\]. Marcelo Rodrigues (Marcelinho) acredita que depender de eventos pode levar à descentralização e que o componente responsável pela etapa da esteira deveria conhecer e saber atualizar a \*Low Application\* \[vii\].
  - **Atualização da LAP no Contexto do OTP**: Marcelo Rodrigues (Marcelinho) sugeriu que deveria haver uma camada intermediária que, ao ser chamada para o OTP por meio da \*Low Application\*, chame o componente genérico de OTP e, após a atualização da \*person\*, se responsabilize por atualizar a \*application\* \[viii\]. Aurelio Saraiva reforçou que o objetivo é evitar que a LAP escute eventos da \*person\* para garantir a consistência dos dados e a segurança da versão \[ix\].
  - **\*\*A Solução de Curto Prazo Via BFF do \*Customer Journey Web\*\*\***: Renato Filippelli propôs que o \*widget\* do \*Customer Journey Web\* (\*CJ Web\*) chame o \*Backend For Frontend\* (BFF) para realizar a atualização da \*person\* e da LAP, sendo esta uma responsabilidade do \*Auto Equity Loan\* (\*Auto Loan\*) \[x\]. Marcelo Rodrigues (Marcelinho) argumentou que esta solução não aborda canais como agentes, reforçando que a plataforma deveria oferecer um \*endpoint\* que controle a atualização via LAP \[x, xi\]. A equipe concordou que, a curto prazo, o \*Customer Journey Web\* (\*CJ Web\*) \*widget\* deve receber o evento de \*completion\* do OTP e acionar o BFF para atualizar a versão da \*person\* na LAP \[xvii, xviii\].
  - **\*\*Proposta de Solução de Longo Prazo com \*External ID\*\*\***: Aurelio Saraiva sugeriu que, a longo prazo, o processo de OTP poderia propagar um \*External ID\* nos eventos, permitindo que o sistema escutasse de forma genérica o evento de modificação da \*person\* e fizesse a atualização automaticamente \[xi\]. Isso tornaria a plataforma mais inteligente sem criar acoplamento direto entre o \*Alf\* (Autenticação) e a \*application\* \[xi, xii\]. Eles concordaram em discutir essa proposta com as equipes responsáveis, mas concluíram que não é possível esperar por ela, focando na solução de curto e médio prazo via componente (\*widget\*) \[xii\].
  - **\*\*Necessidade de Manter a Versão V1 da \*Person\*\*\***: Aurelio Saraiva destacou que a V1 da \*person\* continuará existindo por um bom tempo, especialmente devido à integração com agentes e fontes de dados não confiáveis, o que impede a migração total imediata para a V2 \[xiv\]. Isso implica que a conversão para V2 terá que ser gerenciada em algum momento do fluxo da esteira \[xiv\].
  - **Mecanismo de Eventos de Conclusão e Chamada ao BFF**: Aurelio Saraiva explicou que a ação de atualização deve ser disparada do \*frontend\* e processada pelo BFF, que fará a chamada necessária \[xv\]. Eles confirmaram que a perda desse sinal no \*frontend\* já geraria um problema grave e travaria a esteira, como acontece com a biometria e documentoscopia, que também dependem dessa estrutura de eventos \[xv, xvi\].
  - **Fluxo de Atualização de Curto Prazo e o Papel do BFF**: O fluxo de curto prazo acordado define que o \*Customer Journey Widget\* recebe o evento de \*completion\* após o término do OTP e aciona o BFF \[xvii, xviii\]. O BFF, por sua vez, deve chamar o \*Alf\* para obter o \*claim\* recebido e, em seguida, fazer um \*put\* no \*Auto Loan\* (\*Auto Loan\*) para buscar a versão da \*person\* na LAP, fazer um \*get full\* e, depois, um \*put\* incluindo o contato alterado \[xviii, xxi\].
  - **Desafios para uma Solução Única de Atualização de Dados**: Aurelio Saraiva afirmou que, embora a solução do OTP resolva um ponto específico, a coleta de dados em outras etapas da esteira (como \*consignado\* ou agentes) onde dados são editados na \*person\* (como endereço ou data de nascimento) gera o mesmo problema de diferentes formas, exigindo a atualização da \*person\* e da LAP \[xxiv, xxvi\]. Marcelo Rodrigues (Marcelinho) concordou que a mecânica de atualização é parecida, mas a forma de descobrir a versão da \*person\* a ser carimbada na LAP é diferente para cada cenário \[xxvi, xxvii\].
  - **\*\*Estrutura Proposta para Tarefas de \*Gray Zone\*\*\***: Aurelio Saraiva apresentou o uso do \*endpoint\* \`/analyses\` dentro da \*Low Application\* para gerenciar tarefas de \*Gray Zone\* (Zona Cinzenta) e atividades manuais de operação, como um sistema de tarefas para o consultor \[xxx\]. A ideia é que, quando uma política retorna uma \*Gray Zone\* ou uma tarefa de \*backoffice\* é criada pelo orquestrador, uma \*analysis\* é criada automaticamente dentro da LAP com o status \*created\* \[xxxi\].
  - **\*\*Fluxo de Análise Manual e Finalização de \*Step\*\*\***: O consultor deve entrar em uma tela para editar dados e realizar o \*assign\* da tarefa para si, o que a marca como \*pending\* \[xxxii\]. Após o consultor revisar um \*checklist\* de documentos e dar um parecer final (aprovar ou rejeitar), a conclusão da \*analysis\* marca o \*step\* da \*Low Application\* de \*backoffice\* como concluído, permitindo que o orquestrador dê seguimento ao fluxo \[xxxii, xxxiii, xxxvi\]. A LAP é responsável por finalizar o \*step\* neste caso \[xxxiii\].
  - **\*\*Relacionamento Entre \*Step\* e \*Analyses\*\*\***: Renato Filippelli questionou o vínculo entre \*step\* e \*analyses\* \[xxxiii\]. Aurelio Saraiva explicou que, quando o orquestrador cria um \*step\* de \*backoffice\* (como \*vistoria\*), a \*Low Application\* escuta o evento e cria a \*analysis\*, vinculando o contexto da análise ao \*step type\* \[xxxiv\]. O \*step ID\* (identificador) é salvo no campo \*code\* da \*analysis\* para rastrear a origem \[xxxv\].
  - **\*\*Detalhes da Implementação de \*Analyses\*\*\***: Aurelio Saraiva mencionou que, diferentemente do \*Autofin\*, a implementação está mais dinâmica, trabalhando com o status \*pending\* para o \*assign\* e utilizando o \*approved\* para marcar o \*step\* como concluído automaticamente \[xxxvii\]. A estrutura de \*analyses\* permite mais de uma tarefa ativa simultaneamente, e cada vez que um \*step\* de \*backoffice\* volta, uma nova \*analysis\* é criada em vez de reaproveitar a anterior \[xxxviii\]. O recurso de \*analyses\* foi evoluído para ter métodos de ações específicas (\*assign\*, \*aprovar\*, \*rejeitar\*) em vez de um método genérico de \*patch\* \[xxxix, xl\].
  - **Centralização de Decisões e o Risco de Informações**: Marcelo Rodrigues (Marcelinho) levantou a preocupação de que o \*Pricing\* busca o resultado da política diretamente no \*Decisioning\* via \*External ID\*, o que pode causar problemas se uma política for atualizada incorretamente \[xlviii, xlix\]. Ele sugeriu que centralizar todos os resultados (manuais e de política) no sub-recurso \*analysis\* na LAP simplificaria a busca \[xlviii, l\]. Aurelio Saraiva, no entanto, ponderou que o \*External ID\* fornece uma visão mais detalhada e confiável do que a LAP, que correria o risco de dessincronização de informações \[li\]. Eles concordaram em priorizar a solução de \*backoffice\* e adiar a discussão sobre a centralização do \*Decisioning\* \[lii\].

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2qbh8HTEwaUS_j4Bc1ewDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 6 de mai. de 2026

## Estratégia de atualização de Persons na LAP e estrutura de Grayzone - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Então, por isso que a gente replica essas informações para persona, tá? Não significa que a gente precisa usar essas informações aqui do nosso fluxo, sabe? Eh, eh, se eu não me engano, eh, tanto é que lá em benefício a gente salva essas informações como personal e não usa o account, né? Por quê? Porque eh eu só tô replicando essas informações para para outros sistemas, não necessariamente para paração, né?  
**Renato Filippelli:** Угу. Beleza.  
**Marcelo Rodrigues (Marcelinho):** É, a aqui é que assim, a princípio o que que me parece, né, que são três sistemas independentes no application, person. E aí falta alguma coisa que dê essa amarração, visão meio plataforma pro pro para todos eles, a que deixa eles concisos, sabe, entre eles. Aí eu não sei se isso deveria ser na responsabilidade de BL application, talvez não, né? Porque a gente tá indo pelo caminho de desacoplarlo application, né? Aquela atualização de propagação, eu acho que realmente gera um acoplamento grande em uma application que não faz sentido, mas ainda assim parece que falta alguma pecinha aqui que faça essa união entre os  
   
 

### 00:01:16

   
**Aurelio Saraiva:** Uhum. Tá. É assim, eh,  
**Marcelo Rodrigues (Marcelinho):** três.  
**Aurelio Saraiva:** eu li a discussion aí toda, né? eh atualizar. Eh, eu assim, eu tava muito a favor da gente mexer, fazer atualização de P automaticamente, né?  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Eh, só que para fazer atualização de peça automaticamente, eh, eu só consigo fazer se eu tiver 100% de certeza que eu tô utilizando a a V2 de perso.  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Aurelio Saraiva:** Agora, se eu tô utilizando a V1, né, eu não consigo fazer isso, né? Por quê? Eh, por mais que o Alf veio e colocou uma atualização ali da última versão, rolou uma atualização lá em Perso, né? Vi o evento, propaguei ali, identifiquei que tá sendo usada na pers na na LAP, né? Eh, o ponto que eu não sei quem que gerou aquela versão, né? Até sei, né? Pelo pelo us lá, mas eu não sei o side effect disso aí, né? Então, eh, é meio complicado.  
   
 

### 00:02:12

   
**Aurelio Saraiva:** Então, assim, o que eu acho é que, eh, nos processos que a gente tem envolvendo o update de dados de preço, né, eh proativamente a gente deveria atualizar a long seguido do update, tá? Eh, talvez seja essa pecinha aí que tá faltando aí, né? Porque quando eu tô numa tela de dados adicionais lá, né, naquela etapa, eu tô editando dados de pessoa. Então eu tô editando ali, eh, eu tenho a person, tô fazendo update e teoricamente eu já já sei qual o person ID, eu atualizo ali. Eh, se eu tivesse outras telas de edição de dados, né, poderia fazer a mesma coisa também, né? Eh, só que o único problema que a gente tem aqui é do ATP, né? O A OTP que tá dando o problema.  
**Marcelo Rodrigues (Marcelinho):** Então, mas é só o TP, porque eu lembro que a gente tinha comentado aqui que talvez em outras etapas a gente possa ter esse problema também, né? Depois quando evoluir esse  
**Aurelio Saraiva:** Então, se a gente começar a coletar dados no dados pessoais da pessoa ao longo da esteira pelo usuário,  
**Marcelo Rodrigues (Marcelinho):** termo.  
**Aurelio Saraiva:** sim, a gente vai ter esse mesmo problema.  
   
 

### 00:03:22

   
**Aurelio Saraiva:** Aí é a medida que a gente tá coletando, a gente deveria atualizar person, né, e atualizar eh com a com a versão, né,  
**Marcelo Rodrigues (Marcelinho):** Uhum. Então é que esse é o eh é que é complicado que assim o OTP é bom,  
**Aurelio Saraiva:** manualmente.  
**Marcelo Rodrigues (Marcelinho):** se bem que a operação do OTP ela também conhece a no application, certo? Eu tô fazendo OTP para uma L  
**Renato Filippelli:** É,  
**Marcelo Rodrigues (Marcelinho):** application.  
**Renato Filippelli:** na verdade não. Eles ignoram essa informação. Não minto. É,  
**Aurelio Saraiva:** É, não é, eles ignoram,  
**Renato Filippelli:** eles ignoram.  
**Aurelio Saraiva:** tá? Eles ignoram, mas se eu não me engano, tá? Porque assim,  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Aurelio Saraiva:** pensa que eu tenho eu tenho componente de ATP eh instanciado no na jornada, tá? Então, a jornada em si, ela tem a LAP, tá? A jornada como toda, ela conhece a LAP, só que aquele componente da OTP internamente dele, nas chamadas de IPI que ele faz,  
   
 

### 00:04:08

   
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** ele não conhece a L application, porque ele só tem que fazer a autenticação e fazer OTP. Então ele não tem uma dependência com a LAP nesse ponto, porque ele pode ser usado em qualquer lugar só para fazer login, tá? Eh, até aí tá tudo bem. E assim que foi desenhado, tá?  
**Marcelo Rodrigues (Marcelinho):** Mhm.  
**Aurelio Saraiva:** O ponto é o próprio componente de OTP, se eu não me engano, eu tinha conversado com o Rodolfo, eh, que o componente, uma vez que o A OTP foi concluído, o próprio componente emite um evento paraa jornada web, ou seja, paraa casca, que ele conhece toda a Low Application. Eh, e aí, eh, a partir de disso aí, né, eu consigo fazer o que eu preciso, ou seja, eu consigo pegar as informações que o usuário acabou de imputar, né? Eh, consigo pegar o prof TK, eh, e consigo, eh, eu sei qual é a peça da pessoa, eu consigo pegar isso aí, cadastrar esse telefone, esse micro que a pessoa acabou de de informar como personal, inclusive eu não preciso do account, nesse caso, eu posso ir lá e cadastrar em person manualmente.  
   
 

### 00:05:24

   
**Aurelio Saraiva:** Aí, nesse processo de cadastrar impresso manualmente, é que eu eu gero uma nova versão porque eu sei qual é a versão estável que eu tenho na na LAP, né? eh passa e gera uma nova versão e atualiza a láp.  
**Renato Filippelli:** Sim,  
**Aurelio Saraiva:** Então assim,  
**Renato Filippelli:** eu eu lembro dessa  
**Aurelio Saraiva:** teoricamente o frontend sabia eh sabia fazer esse processo,  
**Renato Filippelli:** conversa.  
**Aurelio Saraiva:** não deveria  
**Marcelo Rodrigues (Marcelinho):** É porque que que eu tô agora imaginando aqui, né? Ver se faz sentido, né? esse ponto, eu sinto que na plataforma, cronicamente a gente tem um problema na Creditas que a plataforma não se envolve nos problemas, tipo, ah, não, eu quero ser genérico, tá beleza, é importante a plataforma ser genérica, mas ela também deve ter uma camadinha que não é genérica para uso opcional que resolva o meu problema. E qual que é o problema que a gente tem hoje? A gente tá numa convergência que tudo vai focar na LAN Application. Inclusive, a gente pode mudar esse nome no futuro que não vai ser só Luno, né?  
   
 

### 00:06:21

   
**Marcelo Rodrigues (Marcelinho):** a gente tava discutindo lá na frente. Se a gente tá indo no padrão de tudo usar essa L application, pô, será que não faz sentido? Beleza, eu tenho esse componente agnóstico aqui que ele sabe fazer autenticação sem depender da lap, mas eu também tenho uma outro componentezinho aqui que comanda esse outro e componente genérico para eu conseguir acoplar, gerar meu acoplamento de regras dentro da LAP e ele faria essa atualização dentro da LAP. Eu sinto que eh se a gente fica fazendo essas coisas de evento, a gente vai voltar para aquele momento que cada um faz do seu jeito e vai descentralizar a coisa. A partir da hora que a gente falou que um componente é responsável por fazer uma etapa da esteira, ele deveria conhecer como é que funciona uma low application e saber atualizar e ele ter esses essas  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** duas camadinhas,  
**Aurelio Saraiva:** Beleza. É,  
**Marcelo Rodrigues (Marcelinho):** sabe?  
**Aurelio Saraiva:** mas aí que aí tá olhando só o componente web. E se for um agente? E se for um MCP?  
**Marcelo Rodrigues (Marcelinho):** Não, mas é não, mas independente do do agente, eu falo assim, tipo, eh, qual que é a tarefa que a gente tem que fazer?  
   
 

### 00:07:17

   
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** Tem que atualizar. Eu eu tenho que fazer o OTP, beleza? Aí tem vários canais, eu faço o OTP, só que quando eu fizer o OTP, eu vou atualizar a person. Isso aí ele já tá fazendo, aquele componente genérico já faz. Só que a LAP tá com a peng agora. lá tá sem essa desatualização. Se eu tivesse uma camadinha aqui que olha essa camada aqui, essa minha execução que se você me chamou,  
**Aurelio Saraiva:** Угу.  
**Marcelo Rodrigues (Marcelinho):** você me chamou por essa camada de lo application. Olha, eu estou tratando, eu tô pedindo esse ATP para essa L application X. Essa camadinha, ela vai falar: "Ah, então pera aí, deixa comigo". Ela chama o componente genérico. Componente genérico faz o trabalho dele e atualiza a person. Agora ela sabe, ah, você atualizou o person, eu vou lá e atualizo a application. E isso fica na plataforma, tipo, é um componente ainda dentro daquele mundinho lá de OTP, né, da ali que ele tá cuidando desse problema e atualizando a person a L application e não a lo application tá absorvendo um contexto de OTP.  
   
 

### 00:08:23

   
**Aurelio Saraiva:** É, é que a a L application ela não tá absolvendo contexto aqui, né? Ela tá, ela só guarda o qual é o person, qual que é a versão, né?  
**Marcelo Rodrigues (Marcelinho):** Isso. Mas, por exemplo,  
**Aurelio Saraiva:** Então,  
**Marcelo Rodrigues (Marcelinho):** se a gente colocar o ato de escutar personar nela, a gente tá observendo o contexto nela, né? É esses pontos que a gente tava vendo de problemas,  
**Aurelio Saraiva:** então não, então, mas mas aí que tá,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** esse é o ponto que eu não queria, não queria que o Long Application escutasse evento de personasse.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Por quê? Porque a gente não sabe essa essa garantia. O ponto é que eh o componente web, tá? E é que tá a solução do que eu comentei de escutar evento não é escutar um evento KFCA nível backend, sabe? O componente web na hora de distanciar ele sabe fazer esse processo e ele pode se comunicar com BFF do e fazer o processo, sabe? Então,  
**Marcelo Rodrigues (Marcelinho):** Então o componente  
   
 

### 00:09:11

   
**Aurelio Saraiva:** bo FF ali.  
**Renato Filippelli:** É o oni,  
**Aurelio Saraiva:** Mor  
**Renato Filippelli:** por exemplo, Marcelinho, ele traria as claf chamaria uma rota possivelmente do back end que ele faz essa, ele vai pegar a a person que ele tem, vai fazer um put colocando a nova clan e atualizando na lap. fica de responsabilidade do auto equity lance, por exemplo.  
**Marcelo Rodrigues (Marcelinho):** Então, mas aí que tá o problema. Eu eu acho que bate naquilo que o Aurélio falou, né? Aí quando via um agente, quando via outro canal, eu sinto falta de água plataforma mesmo, sabe? Daquele o componente OTP, eu entendo que ele tem uma parte que é IPI mesmo de OTP, certo? Essa parte de API do OTP,  
**Aurelio Saraiva:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** será que não falta uma camadinha lá que fala assim: "Olha, beleza, você pode chamar direto aqui OTP, passa genérico, mas eu tenho outra opção de end point que você fale: "Olha, eu quero que você controle através de por causa dessa lap que eu tô mexendo, eu quero que passa o TP nela." E aí ela se responsabiliz responsabiliza em fazer  
   
 

### 00:10:14

   
**Marcelo Rodrigues (Marcelinho):** essa atualização, por qualquer front end, qualquer camada de entrada vai conseguir chamar essa API e vai ser utilizada.  
**Aurelio Saraiva:** É, eh, talvez, eh, não sei se alguma coisa automatizada, mas talvez, eh, Eh, o processo de fazer OTP, né, todo fluxo ali, talvez tinha que ter algum externo ID, sabe? Que eu poderia simplesmente eu faço OTP, propago um externo ID X, né, que isso também pode poderia ser propagado nos eventos. Então, olha só, aí eu recebo um evento cáfica lá de do Alfil, assim, ó, clin XPTO que foi modificada, né, relacionado a esse externo edit. Aí sim, aí eu poderia escutar esse evento, né? Eu poderia escutar esse evento de forma genérica, né? Eh, para qualquer produto e e fazer o processo automaticamente. Poderia ser uma uma alternativa mais limpa, né? Para evitar que a gente faça um acoplamento do ALF com application, né? Alguma coisa que sinalize, né? que aquele OTP foi feito para aquele fluxo,  
**Marcelo Rodrigues (Marcelinho):** Isso. Exato. É,  
   
 

### 00:11:27

   
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** de alguma forma ele, a plataforma se torna mais inteligente, ela não perde a flexibilidade dela também, não se acopla, mas ainda continua funcionando bem ali, né?  
**Aurelio Saraiva:** Sim. Então, eu acho que seria legal, tá? Eu acho que só que a gente tem que eh nessa ideia aí, a gente teria que conversar com Zanon e com lá para ver o que que eles acham.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Talvez a gente aumenta bastante complexidade. Complexidade não, né? mais desenvolvimento em cima de do ALF, né, para suportar esse tipo de coisa. Eh, e assim, eu acho que vai demorar pra gente avançar, tá? Eu eu acho que a gente tem que eh avançar com essa conversa com eles, mas eu acho que não dá para esperar, né? a gente vai precisar de uma outra solução.  
**Marcelo Rodrigues (Marcelinho):** F.  
**Aurelio Saraiva:** Aí eu talvez eu acho que eu ia e no curto médio prazo, né, eu iria com essa solução do complet do componente, né, aí a gente deixa o autoect longs, né, eh, fazer esse processo aí, né,  
**Marcelo Rodrigues (Marcelinho):** อ  
**Aurelio Saraiva:** tipo, ele recebe todo o pelo ali, né, o autoacte act, sabe qual é a lap, sabe qual é a person, faz update e e propaga corretamente, né?  
   
 

### 00:12:38

   
**Renato Filippelli:** ou para não ficar 100% amarrado no Auto Lunes, eh, o próprio componente de JP, o BFF.  
**Aurelio Saraiva:** Então, mas aí que tá é que aí o o BFF de OTP, ele vai ter que conhecer detalhes da da Long Application de Persa. Esse que é o ponto. Aí a gente começa eh levar a complexidade de produto para dentro do componente de autenticação, que deveria ser genérico, né?  
**Marcelo Rodrigues (Marcelinho):** Isso é que aquele ponto da camadinha extra, né, que a gente tá falando para não misturar justamente isso daí, o  
**Renato Filippelli:** É que pensando, vamos pensar, vai sair home equity,  
**Marcelo Rodrigues (Marcelinho):** componente  
**Renato Filippelli:** vai sair seguros, todos vão ter isso, né? É melhor, tá?  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Renato Filippelli:** Cada um ter o seu ou componente responsável em fazer isso,  
**Aurelio Saraiva:** Então,  
**Renato Filippelli:** ter essa capacidade?  
**Aurelio Saraiva:** mas aí eu mas aí eu acho que eu entendo que essa solução é para eh eh de curto prazo. Acho que a gente tem que avançar a discussão, o do ALF e propagar o externo ID lá da e a gente resolver isso a nível geral, né?  
**Marcelo Rodrigues (Marcelinho):** É o, eu acho que aqui até  
   
 

### 00:13:44

   
**Aurelio Saraiva:** E assim, não, porque eh porque assim até pensei,  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Aurelio Saraiva:** ah, eh é só a gente migrar para ver hoje vai resolver. O ponto é que com os agentes aí vindo e um monte de coisa rolando aí de fonte de dados não confiável, né? Eh, cara, par V1 vai persistir durante um bom tempo aí, né? que a gente vai ter que manter ela durante um bom tempo ainda. Então não dá para considerar que a gente, ah, vamos migrar 100% a esteira para Pon V2, né? Porque se eu ligasse para P V2, eu não precisaria me preocupar com isso, né? Eh,  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Aurelio Saraiva:** mas eh, cara, peça V1 vai continuar existindo aí, né? A gente e aí em algum momento do fluxo da da esteira a gente vai ter que converter ela para para V2, né? Que isso já acontece lá no processo de onboard, né?  
**Marcelo Rodrigues (Marcelinho):** Mas aí aqui seria no front end mesmo disparar isso daqui porque a gente tem muito problema de acho que tem que ser algo no BFF, né?  
   
 

### 00:14:46

   
**Marcelo Rodrigues (Marcelinho):** Será que tem alguma coisa de sinal no BFF? Porque o front tem muito problema  
**Aurelio Saraiva:** Não, não, o front end não, o front end dispara essa a ação,  
**Marcelo Rodrigues (Marcelinho):** ali.  
**Aurelio Saraiva:** manda o Pow, chama uma IPI do BFF e o BFF eh faz todo o processo, né?  
**Marcelo Rodrigues (Marcelinho):** Então, mas esse sinal do front end a gente tem muita perda, cara. Tem umas conexões de cliente que são 3G toda hora instáveis. A gente pode acabar perdendo isso daqui se a gente não tiver um sinal mais  
**Aurelio Saraiva:** Mas, mas assim, se a gente perdeu isso,  
**Marcelo Rodrigues (Marcelinho):** firme.  
**Aurelio Saraiva:** a gente não consegue nem avançar para próxima tela,  
**Marcelo Rodrigues (Marcelinho):** Então aí ele fica em estado de erro,  
**Aurelio Saraiva:** porque eu eu depo,  
**Marcelo Rodrigues (Marcelinho):** vai abrir  
**Aurelio Saraiva:** é, eu eu dependo desse evento para poder dar como concluir e seguir as as outras ações,  
**Marcelo Rodrigues (Marcelinho):** um  
**Aurelio Saraiva:** tá? não só para OTP, mas para biometria, documentoscopia e todos os outros, né? Todos os outros dependem desse dessa estrutura de eventos.  
   
 

### 00:15:37

   
**Aurelio Saraiva:** Então assim, se ela tá gerando problema, né, esse isso me geraria problema na esteira como todo, já ia travar,  
**Marcelo Rodrigues (Marcelinho):** já ia travar hoje, né?  
**Aurelio Saraiva:** tá? Eh,  
**Marcelo Rodrigues (Marcelinho):** experiência.  
**Aurelio Saraiva:** eu eu entendo o ponto de questionamento, mas assim,  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Aurelio Saraiva:** isso já geraria um problema grave paraa gente na esteira como todo.  
**Marcelo Rodrigues (Marcelinho):** Verdade. Então, curto prazo AutoC atualiza a versão da Personal na LAP ao receber o evento. Na verdade não é autoact, é bom auto na verdade não é bem autoact lunes, né? a gente tem o eh customer journey  
**Renato Filippelli:** widget que ele vai precisar ter o  
**Marcelo Rodrigues (Marcelinho):** getat  
**Renato Filippelli:** completo. Qual que foi o Complete, né? O concrete. Aí eu não sei se a gente propaga o telefone puro, o dado puro. Entendo que sim.  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Aí passaria o dado puro aqui.  
**Renato Filippelli:** É o e-mail o tipo, né?  
   
 

### 00:16:47

   
**Renato Filippelli:** Email telefone e o contato verific  
**Aurelio Saraiva:** É, aí eu aí tem duas opção, tá? Eh, o oncomplet, tá? Eu posso só pegar o oncomited e o BFF BFF bate no alf  
**Marcelo Rodrigues (Marcelinho):** consulta  
**Aurelio Saraiva:** e pega essas informações. Também poderia ser uma alternativa para não pegar todas as informações. Simplesmente eu bato lá no off, pego informação e atualizo também.  
**Marcelo Rodrigues (Marcelinho):** é a mais seguro,  
**Aurelio Saraiva:** Poderia ser uma uma alternativa aí,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Aurelio Saraiva:** O prof talk a gente não vai precisar porque a V não usa,  
**Marcelo Rodrigues (Marcelinho):** ó,  
**Aurelio Saraiva:** né? Nem dá para cadastrar o prof.  
**Marcelo Rodrigues (Marcelinho):** então customer journey widget recebe o event completiona BFF para atualizar quando termina, né, quando termina o OTP e aciona o BFF para atualizar eh a versão da LAP, né?  
**Renato Filippelli:** Na verdade, tudo isso vai ficar no backend.  
**Marcelo Rodrigues (Marcelinho):** É isso. É que eu quebrei em dois, mas eu acabei juntando.  
   
 

### 00:17:52

   
**Marcelo Rodrigues (Marcelinho):** Eh, adiciona o BFF.  
**Renato Filippelli:** e chama ALF, né? e pega os dados.  
**Marcelo Rodrigues (Marcelinho):** Mas aí eu não entendi o Auto Luan nesse momento não entraria.  
**Renato Filippelli:** Ele entraria quando BFF chamar para entender na lap qual que é a versão de person, fazer um get full e depois fazer um put, incluindo o contato que foi alterado. Aí tem um método que a gente criou no Microservice que faz isso, né?  
**Marcelo Rodrigues (Marcelinho):** O o BFF aqui do ele tem vai mais de um BFF, não tem? O Idgat ele vai chamar um BFF o  
**Aurelio Saraiva:** É o ID que dá o ID que tem um PSF própria,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** tá? Mas o o BFF que a gente vai chamar é do Custom Journey Web, tá? O do Iget a gente não vai mexer. O Iget ele só conhece o OTP, ele só conhece o  
**Marcelo Rodrigues (Marcelinho):** É isso.  
**Aurelio Saraiva:** ALF.  
**Marcelo Rodrigues (Marcelinho):** que eu achei estranho é porque ele só conhece o Alf. É boa. É isso aí. Então é, na verdade é o web, é o orquestrador que vai receber o compled.  
   
 

### 00:18:51

   
**Aurelio Saraiva:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Aí ele vai ter um IF quando for  
**Aurelio Saraiva:** E ele ele vai  
**Marcelo Rodrigues (Marcelinho):** OTP, porque  
**Aurelio Saraiva:** ter um compl lá. Se for e o compl do evento,  
**Marcelo Rodrigues (Marcelinho):** hoje  
**Aurelio Saraiva:** ele vai chamar o end do BFF, no caso do customer journey web, né, para completar,  
**Marcelo Rodrigues (Marcelinho):** então ele vai ter um ifzinho lá,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** porque ele é ele é um orquestrador genérico, mas ele vai ter um ifzinho lá para falar: "Ah, isso aqui é a etapa X, então eu tenho que chamar o back end.  
**Aurelio Saraiva:** É, não necessariamente por etapa, o O complet ali ele é específico do componente de OTP, né? Então já é uma um trigger direto do componente de OTP na hora que eu tô estanciando, né? É como se eu criasse uma função on click lá, né, para ele e eu dentro dele eu vou simplesmente chamar o end point,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Não, mas será que eu tô confundindo? Eu acho que estudar mais esse ponto mesmo, não consegui ver ainda.  
   
 

### 00:19:48

   
**Marcelo Rodrigues (Marcelinho):** Deixa eu estudar mais a estrutura. Eu achava que ele tinha só a partir da orquestração de forma genérica, que ele colocava, chamava só o idgat, chamava a rota de navegação e falava: "Olha, coloca ele aqui dentro nessa rota de navegação". E aí quem cuida lá dentro de fazer essa chamada e do Complete, eh, na é o componente, só que aí quando ele recebe de volta, ele tem um complit genérico que aí fala, vai lá consulta qual que é o próximo step que ele tem que rodar e direciona de novo.  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Mas o compete  
**Aurelio Saraiva:** É, é, se eu ten se foi definido um genérico para todo mundo,  
**Marcelo Rodrigues (Marcelinho):** genérico,  
**Aurelio Saraiva:** né, aí talvez tenha que identificar qual que é a origem, né, se é OTP ou se é outro,  
**Renato Filippelli:** Eu  
**Aurelio Saraiva:** né? Aí depende da implementação como é que foi feito.  
**Marcelo Rodrigues (Marcelinho):** se perum Ah, beleza. Beleza. Vou vou confirmar também que eu não tenho certeza lá que tá nessa estrutura lá. É o que é o que eu tinha entendido.  
   
 

### 00:20:34

   
**Renato Filippelli:** acho que é Wid. Eu acho. Tô mais tendencioso a seu  
**Marcelo Rodrigues (Marcelinho):** Oi.  
**Renato Filippelli:** widget.  
**Marcelo Rodrigues (Marcelinho):** De quem é a senhor fala?  
**Renato Filippelli:** Uhum. Mas não tenho certeza também.  
**Marcelo Rodrigues (Marcelinho):** Ah, boa. É, vamos só para sumarizar essa essa estrutura aqui, depois estudo melhor. Então, eh, recebe on completed quando termina o OTP e aciona o BFF. Só se for do ATP, né? Aí o BFF dele vai acionar auto para buscar a versão da personar na Lápio.  
**Renato Filippelli:** Ocen recebido, né?  
**Marcelo Rodrigues (Marcelinho):** conforme o clay recebido,  
**Renato Filippelli:** Acho que só um ponto a mais. do BFF,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** ele vai pegar o o Clan, né, o Complete e não vai receber quase nada ali.  
**Marcelo Rodrigues (Marcelinho):** Assim, né? BFF obtém o clan e aciona. Obtem o clan lá no no Alf, né?  
**Renato Filippelli:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** buscar a versão da personalizada conforme o cen recebido, tá?  
   
 

### 00:22:11

   
**Marcelo Rodrigues (Marcelinho):** Acho que é isso, né? A longo prazo, tá? A curto prazo, longo prazo. Aí a gente vai ter que discutir sobre a evolução da plataforma, né? no ATP algum componente, né? um componente de a plataforma já reagir e atualizar. um eh aí eh acho que a gente pode ver essas possibilidades. né? Outra coisa que eu vejo aquilo que ele falou, eh, se adotarmos, eh, só personia mais esse problema, né?  
**Aurelio Saraiva:** Sim, porque aí a gente faz o update da versão baseado no É,  
**Marcelo Rodrigues (Marcelinho):** Mas aí a gente vai ter que atualizar ainda,  
**Aurelio Saraiva:** É, na na verdade, né? Na verdade ainda eu fico na dúvida se  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** se acho que a V2 também não resolveria porque eu não posso pegar qualquer update,  
**Marcelo Rodrigues (Marcelinho):** É, eu acho que não, né?  
**Aurelio Saraiva:** qualquer local e fazer um update da LAP enquanto eu tô enviando ela paraa contra, por exemplo, para fazer pagamento.  
**Marcelo Rodrigues (Marcelinho):** É, por mais que ela esteja autenticada, não necessariamente é desse produto, inclusive,  
   
 

### 00:24:17

   
**Aurelio Saraiva:** É, ou seja,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** eu tenho uma foto da aprovação daquela daquele momento, né? E não necessariamente eu deveria estar atualizando arbitrariamente, né?  
**Marcelo Rodrigues (Marcelinho):** Exato. É, eu acho que assim, o ideal era a gente caminhar mais para esses daqui mesmo. Eu acho que achei legal essa de curto prazo e até de longo prazo também pra gente ver isso aqui, porque aí fica direcionado que se fez o OTP, cara, o OTP ele vai tá ali, se ele tem a a L application, ele tá na esteira, então faz sentido atualizar, senão não. Acho que tá mais simples, realmente. Eu vou deixar assim só para registrar, aí depois eu melhor a descrição, porque no fim acho que foi bem diferente do que eu coloquei aqui. Acho que foi muito raso aqui, fiz muito rápido e eu não coloquei contexto sobre essa questão aí toda, né, do entorno. Eu acho que esse daqui é mais efetivo, tá? Beleza. Acho que é isso daqui. Vou vou puxar esse daqui.  
   
 

### 00:25:21

   
**Marcelo Rodrigues (Marcelinho):** Deixa eu só copiar o link aqui para eu colocar no controle.  
**Aurelio Saraiva:** Mas esse é do esse de P, a gente precisa, tipo, a solução do do ALF ali, ele vai resolver um problema, mas eu acho que a gente precisa ainda estressar mais outros cenários aqui,  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Aurelio Saraiva:** tá? Eh, de coleta de dados, porque assim, hoje os dados estão sendo coletados via via leform, né? Ou seja, mas tá bem anterior, né? E se chega ali a gente cria com tudo, né? Eh, masteram onde eu tenho a possibilidade de editar os dados, né? Como por exemplo consignado, né? Eh, o fluxo é outro já, né? Então, eh, a gente vai precisar expressar um pouquinho mais esse cenário aqui da da person da version, né? Eh, tá, tá difícil enxergar uma solução única para tudo.  
**Marcelo Rodrigues (Marcelinho):** Mas você fala porque aí não é exclusivo de OTP atualização. No caso de consignado, por exemplo, ele vai ter datas de preenchimento  
**Aurelio Saraiva:** É, por exemplo, em consegnado eu informo a data de nascimento,  
   
 

### 00:26:33

   
**Marcelo Rodrigues (Marcelinho):** parciais.  
**Aurelio Saraiva:** se não me engano, alguma coisa lá, né? N nome da pessoa, né? Posso informar outros dados, né? О,  
**Renato Filippelli:** Eu perdi. Perdão,  
**Aurelio Saraiva:** на  
**Renato Filippelli:** gente. O novo consignado, ele entra eh a gente já coleta o TP. Primeira coisa que faz OTP, email, telefone e biometria.  
**Aurelio Saraiva:** coleta de outros dados do cliente, né?  
**Renato Filippelli:** Sim.  
**Aurelio Saraiva:** Como por exemplo, endereço, né? endereço, a pessoa preenche, aí ele já preenche direto em  
**Renato Filippelli:** Isso.  
**Aurelio Saraiva:** persa.  
**Marcelo Rodrigues (Marcelinho):** Ah, mas eu acho que é o mesmo problema pra nossa esteira. É que hoje a gente não tá doendo isso em alto porque a gente vai, a gente não tem essa atualização, né?  
**Aurelio Saraiva:** Então, eh, eh,  
**Marcelo Rodrigues (Marcelinho):** Mas aqui,  
**Aurelio Saraiva:** então é isso que eu tô dizendo, sabe? Eh, beleza, o OTP ele e o problema do OTP ele vai resolver um um ponto,  
   
 

### 00:27:20

   
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né? Mas à medida que eu tenho mais componentes na esteira que editam dados em pé,  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Aurelio Saraiva:** né, eu vou ter o mesmo problema de diferentes formas que a gente vai precisar ver como resolver cada um deles.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Aurelio Saraiva:** É isso que eu diendo,  
**Marcelo Rodrigues (Marcelinho):** Mas eu entend,  
**Aurelio Saraiva:** eu não consigo enxergar uma solução única para tudo,  
**Marcelo Rodrigues (Marcelinho):** mas eu acho que a mecânica é parecida, né?  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** por exemplo, ah, beleza, é OTP, ah, é dados adicionais. Quando completar esse essa informação, eu vou ter que acionar de alguma forma aqui do mesmo jeito para atualizar lá, né?  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Só que a diferença realmente é comum,  
**Aurelio Saraiva:** Sì.  
**Marcelo Rodrigues (Marcelinho):** né? Obtem o plane não é isso, não é dessa forma que a gente vai saber qual que é a versão tá lá, ela vai ser genérica. Acho que esse é o ponto que não é comum, né, que você falou, na verdade.  
   
 

### 00:28:06

   
**Marcelo Rodrigues (Marcelinho):** Tipo, o a forma de descobrir qual é a versão de person que eu tenho que carimbala lá na lap é diferente. Para é de um jeito, para atualização é outro. Eu vou até colocar aqui cenários de gravação de dados adicionais e também vão  
**Renato Filippelli:** É, hoje eles já fazem isso, né? Eles já atualizam a LAAP e a versão com put na na Person. O BFF hoje do dados adicionais já faz  
**Marcelo Rodrigues (Marcelinho):** Isso. Então é é isso daí.  
**Renato Filippelli:** isso.  
**Marcelo Rodrigues (Marcelinho):** É só muda o jeito realmente de como fazer, né? Mas aí para cada trecho a gente vai ter que fazer isso mesmo, esse cinco. Aí sempre vai colocar em cada dado adicional aí que coloca vai ter que fazer esse cinco de  
**Renato Filippelli:** Por isso que eu acho que talvez o TP poderia fazer  
**Aurelio Saraiva:** É,  
**Marcelo Rodrigues (Marcelinho):** novo.  
**Renato Filippelli:** isso.  
**Aurelio Saraiva:** é, mas assim, o A OTP por si só não vai resolver todos os problemas, né? E é que tá,  
**Renato Filippelli:** É.  
**Aurelio Saraiva:** eu tenho ainda dados,  
   
 

### 00:29:23

   
**Marcelo Rodrigues (Marcelinho):** É.  
**Aurelio Saraiva:** por exemplo, tenho dados de agente e tô coletando endereço da pessoa, fazendo informações, eu tô escrevendo diretamente em person, sabe? Eu não tô passando por uma camada que faz o processo,  
**Marcelo Rodrigues (Marcelinho):** É  
**Aurelio Saraiva:** né? Então o agente ele vai ter que escrever em personar a LAP com o ID da nova versão,  
**Marcelo Rodrigues (Marcelinho):** verdade.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** É, acho que volta naquele ponto que a gente falou, né? Person e asset são independentes. Falta uma, parece que falta uma camadinha aqui de fachada que centralizaria essa amarração entre os três, né?  
**Aurelio Saraiva:** É, tipo, é, a não ser que, claro, o OTP tem um caso à parte ali ainda, né? Eh, mas uma outra solução é que talvez longue long, né, deveria ser essa fachada, né, eh, de comunicação com persones, né, ou seja, não se comunicar diretamente com eles, né, aí sim, né, internamente ele orquestra essa esses updates, né?  
**Marcelo Rodrigues (Marcelinho):** Mas aí para home não vai ser igual.  
**Aurelio Saraiva:** Então, mas é que tá, tô usando o auto poderia ser um genérico, né?  
   
 

### 00:30:32

   
**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim. Lo, né? Tipo L,  
**Aurelio Saraiva:** Poderia assim, ó. Eh, que eu tô dizendo que essa camada parece muito forimilar,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** né? Isso só funciona bem lá em consignado porque auto eh o benefício benefício  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Aurelio Saraiva:** eh eh payon, né? Também faz isso, né? Eu acho que ele ele funciona de fachada para person, né? Não escreve person  
**Renato Filippelli:** Isso.  
**Aurelio Saraiva:** diretamente.  
**Renato Filippelli:** Ele que intermedia todas as plataformas, tudo bate nele.  
**Aurelio Saraiva:** Sim.  
**Renato Filippelli:** Alteração,  
**Marcelo Rodrigues (Marcelinho):** Uhum,  
**Renato Filippelli:** né?  
**Marcelo Rodrigues (Marcelinho):** entendi. É, acho que a gente vai teve que discutir mais isso daí, mas aí talvez seja mais para esse de longo prazo, né, pra gente resolver de fato.  
**Aurelio Saraiva:** Так.  
**Marcelo Rodrigues (Marcelinho):** Beleza. É, eu acho que acho que é esse o caminho mesmo. Acho que a gente iria por esse aqui, porque o nosso adoro agora é só o TP por enquanto.  
   
 

### 00:31:24

   
**Marcelo Rodrigues (Marcelinho):** Acho que isso aqui já resolve. Beleza. E aí já em paralelo já abre esse aqui lá. Então é esse que fala do outro assunto lá,  
**Aurelio Saraiva:** Ah, vamos sim. Vou rapidinho aqui. Eh, deixa eu abrir aqui a  
**Marcelo Rodrigues (Marcelinho):** Aurélio.  
**Aurelio Saraiva:** meu eu queria falar sobre o a parte de da GRE zone ali das tarefas, sabe? mais ou menos como é que tava eh tudo  
**Marcelo Rodrigues (Marcelinho):** De qual tarefa exatamente? de  
**Aurelio Saraiva:** que cai em zone para para pro consultor pro consultor trabalhar, tá?  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** Eh, qual que é a ideia, tá? A gente vai usar, existe um point lá no dentro de uma application chamado análises, tá? Ele foi criado justamente para esse propósito, para fazer análises de GR zone ou atividade manual de operação, tá? Ele então tem o hábito de ser um tarefador do tipo liga pro cliente, ou seja, eu tenho uma análise que eu preciso de um resultado, né? Eh, e eu tenho vários itens de checklist que eu posso estar trabalhando, tá?  
   
 

### 00:32:33

   
**Aurelio Saraiva:** Então, a ideia é usar isso aí. Eh, quem criou esse primeiro aí foi o Auto Fim no momento que a gente estava fazendo a migração e eh o serviço parece funcionar muito bem para eh o modelo funciona muito bem para a gente quer, tá? precisa de algumas melhorias daí que eu tô fazendo já em um PR, tá? Mas a ideia é o seguinte, tá? Eh, é que aqui no meu BPM não tenho aqui mais eh supondo que eu tenho uma tarefa que eh, vamos supor, ah, identificação e validação de documento, tá? Cair numa greay zone da vida, né? Tipo,  
**Renato Filippelli:** M.  
**Aurelio Saraiva:** a política retornou a M zone. Então, eh, se cair numa GR zone, eh, isso vai iniciar uma nova tarefa chamada uma tarefa de backofice, correto? Então, lá no orquestrador e o orquestrador vai atualizar essa informação na LAP, ou seja, vou criar uma tarefa lá, que agora é uma tarefa humana de backoffice, né? Eh, que tá pendente de ser executada e essa análise é manual, tá? Então, a a ideia é que dentro da lap mesma, né, uma vez que essas step do tipo backoffice foram criadas, automaticamente eu vou criar uma análise dentro do contexto de análise, eh, já internamente dentro da LAP mesmo, tá?  
   
 

### 00:33:59

   
**Aurelio Saraiva:** um tipo created automaticamente ali. Eh, e aí, né, eh, o consultor, né, ele vai entrar numa telinha lá, né, para ele poder editar os dados, né, por exemplo, fazer a análise do documento. E ele ter que fazer um assigning daquela tarefa, né, ou seja, ele tem que atribuir aquela tarefa, né, de onlyon para ele. Quando ele atribui a tarefa de Guizon também via via end point ali,  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Aurelio Saraiva:** né? A gente vai marcar essa tarefa com pend, né? Eh, eh, não é, não tem ver com o questador aqui, tá? Só análise, tá? Eh, marca pend análise.  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Aurelio Saraiva:** Olhou lá, checklist, tem três documentos. Eh, um foi aprovado, um foi rejeitado e outro foi aprovado. E aí ele dá um parecer final sobre aquela tarefa de aprovo de ou reject, por exemplo, né? ou uma uma eh uma pendência ali, né, pendencial, que na verdade seria uma uma outra zone, né? Eh, quando eu concluo essa análise aqui, né, automaticamente a ideia já é ir lá em step, já criar step, já que foi concluída, né?  
   
 

### 00:35:06

   
**Aurelio Saraiva:** Então, ela já foi marcada como concluída ali, como aprovada ou rejeitada, que já vai pro restador e dá seguimento ao fluxo, né? Então, seria seria usar essa estrutura de de análise aí, tá, para fazer toda todo o workflow aí de de gray zone automático, tá? Eh, aí eu tinha colocar um negócio aqui que é quando a tarefa ela for eh, quando o orquestrador eh não, quando a LAP, né, ela for finalizada ou ela for inspirada, né, descartada, automaticamente eu descarto todas as análises que estão pendente aqui, né, pendente criadas, né, para não serem mais analisada pelo consultor, tá? Pode falar aí.  
**Renato Filippelli:** Qual que é o link entre step e análises, pensando nesse fluxo que vai ter uma ação do do usuá do do backoffice do usuário, né, fazer alguma coisa? Pensando no contexto que a gente tem no CJ web hoje,  
**Aurelio Saraiva:** Uhum.  
**Renato Filippelli:** o próprio componente chama step e finaliza. A gente tá pensando alguma coisa diferente?  
**Aurelio Saraiva:** Não, a própria L application se encarrega de finalizar step nesse caso aqui, né? Eh, por, né? Eh, o orquestrador ele o orquestrador ele vai criar uma tarefa de backof chamada pend, tá?  
   
 

### 00:36:32

   
**Aurelio Saraiva:** Eh, e com do tipo, vamos supor, eh, eh, vistoria, tá? Uma tarefa pende de vistoria. Então, automaticamente, eh, internamente dentro da do da longe escutar esse evento e eu vou criar uma análise que vai depender uma análise manual manualmente, tá? Então, eh, low application, já vem automaticamente o ID da análise, né? O contexto aqui é o nome da, seria o nome da da step, ou seja,  
**Renato Filippelli:** Ah, boa.  
**Aurelio Saraiva:** seria o step type,  
**Renato Filippelli:** Aí, aí vai linkar,  
**Aurelio Saraiva:** tá? Ou seja, aí eu vou linkar, ou seja, é uma vistoria,  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** contexto da da análise é a vistoria. Então, eu vou usar, eu vou usar exatamente o mesmo menu um aqui, tá? Eh, contex result nomenclatura aqui é ruim, tá? descont deveria ser só um result lá, mas não quis fazer um break change nessa nessa API, né? Seria o resultado, por exemplo, né? Então, por padrão eu vou criar como created, depende quando alguém assumiu essa tarefa, né?  
   
 

### 00:37:32

   
**Aurelio Saraiva:** Aprovado, rejeitado, cancelado, tá? Eh, e aí tem um item lá que é o code, tá? O code eu vou salvar o step, sabe?  
**Renato Filippelli:** Tá  
**Aurelio Saraiva:** Existe um code ali. O code aqui seria um externo ID,  
**Renato Filippelli:** perdi.  
**Aurelio Saraiva:** como se fosse um externo edit. Mas eu vou vincular aqui qual que é o step que originou aquela aquela análise.  
**Renato Filippelli:** A gente tem isso.  
**Aurelio Saraiva:** O step éed tem internamente dentro da da lápis a gente tem, né? A gente não tem externamente fácil ali que a gente não usa muito com frequência, mas a lápis conhece esse esse steped,  
**Renato Filippelli:** Ja.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Isso na vai vai como o código da lap, a versão atual que tá lá, né? Tem um step, você dá um get na lap, tem lá qualquer último step que tá lá também, né?  
**Renato Filippelli:** Ah, 1 2 3.  
**Aurelio Saraiva:** Sim.  
**Renato Filippelli:** É isso. Não,  
**Aurelio Saraiva:** Não, não é o é é um ID,  
**Renato Filippelli:** não entendi.  
   
 

### 00:38:24

   
**Aurelio Saraiva:** né? Assim, cada porque assim, cada step, né, é uma linha do banco de dados e ela tem uma um registro também,  
**Renato Filippelli:** Tem internamente  
**Aurelio Saraiva:** por mais que não tá exposto na IPI ali essas informações, né? Mas essas informações,  
**Renato Filippelli:** tem boa.  
**Aurelio Saraiva:** essa informação internamente tem, tá? Tá? Eh, aí tem aqui o step type, né, o source, né, que em caso vai ser interno. A sign aqui vai ser a pessoa que assinou, que vai vir automaticamente do contexto do sectext, né, quando a pessoa dá uma observação. E esses campos, observação e análise, né, vai ser subrecurso do de long,  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Aurelio Saraiva:** né, ou seja, eu vou dar um approve com finalização da análise. E aí, esse processo aqui é que vai eh marcar a step da low application de backoffice como concluída, né, para dar seguimento no orquestrador.  
**Marcelo Rodrigues (Marcelinho):** Eu acho legal a ideia. Eu acho que isso daí já tá evoluindo em alto fim, então eles já usam nessa forma assim  
   
 

### 00:39:26

   
**Aurelio Saraiva:** É mais ou menos, tá?  
**Marcelo Rodrigues (Marcelinho):** parecida.  
**Aurelio Saraiva:** Eles usam aqui de uma maneira um pouco diferente, eh, muito porque, por exemplo, eles já criam diretamente aprovado e rejeitado. Eles não tm update, assign monte de coisa.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Eles simplesmente eh, eles vão lá, fazem uma análise e já cadastra todas as informações de uma única vez e já finaliza e mais em volta nela, tá?  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Aurelio Saraiva:** Aqui eu tô eh eu tô trazendo um pouco mais inteligência, ou seja, ela tá sendo criada como demanda através de através de um step específico do orquestrador, né? Eh, usando status created, tô trabalhando melhor o pending aqui para fazer o assign, né, de forma automática. O approved que vai fazer o processo de de marcar step automaticamente como concluída depois para dar seguimento no orquestrador, né? Então, tô trazendo um pouco mais de dinâmica aqui, né? Eh, pra gente ter essa essas regras encapsuladas dentro do serviço, né? E não fica o negócio espalhado aí, né? Cada um sabe o que quer fazer, né?  
   
 

### 00:40:24

   
**Aurelio Saraiva:** Não acontece a mesma coisa que compa.  
**Marcelo Rodrigues (Marcelinho):** de o esse daí é uma lista de análises que ele tem. Posso ter mais de uma ativa ao mesmo tempo.  
**Aurelio Saraiva:** Sim, pode ter mais de uma. Então assim, se o orquestrador liberar lá cinco tarefas de backoffice ao mesmo tempo, né, ele vai criar cinco tarefas de backofice eh pendente aqui para para serem analisadas, tá? Aí, supondo que eh uma análise ela não pode ser reaberta, tá? Uma vez que ela concluiu, ela finalizou. Então o orquestrador ele vai lá e marcou e por alguma razão voltou uma análise de eh inspeção de vistoria, né? No caso, a vistoria veicular voltou pela segunda vez para pra mesa, tá? Eu não sei nem se tem esses casos aqui, tá? Mas supondo que voltou pra segunda vez paraa mesa, ele vai criar uma segunda análise, tá? Ele não vai reaproveitar anterior, ele vai manter anterior, né? O estado que estava vai criar uma nova, né? e vai mandar, não vai vir pro step Porque o step também vai criar uma nova, não vai aproveitar step já criada, né?  
   
 

### 00:41:23

   
**Aurelio Saraiva:** E ele vai seguindo esse esse fluxo,  
**Marcelo Rodrigues (Marcelinho):** Entendi. Então,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** enquanto ele não tiver no estado terminal ali, ele fica dando update em cima desse análise. Quando ele dá um estado terminal, ele já ignora esse cara e cria uma nova.  
**Aurelio Saraiva:** Como assim? Como assim? Não  
**Marcelo Rodrigues (Marcelinho):** Eh, tipo aquele análise,  
**Aurelio Saraiva:** entendi.  
**Marcelo Rodrigues (Marcelinho):** porque assim vai ter uma, esse análise eu entendi que ele não trabalha com step de mutabilidade, ele  
**Aurelio Saraiva:** Isso é que hoje hoje aqui, né,  
**Marcelo Rodrigues (Marcelinho):** trabalha  
**Aurelio Saraiva:** dentro de post ele só ele só tem uma uma opção, tá? É fazer um post. Então ele não trababilidade porque também Autofim também não usa o processo de imutabilidade, né? Descadastra uma única vez o registro.  
**Marcelo Rodrigues (Marcelinho):** prendi.  
**Aurelio Saraiva:** Então necessariamente ele foi criado para ser mutabilidade, tá? O que eu tô fazendo, eu tô evoluindo para ter os processos de update das informações, né?  
   
 

### 00:42:17

   
**Aurelio Saraiva:** A à medida que as coisas vão acontecendo. Só que eu não vou criar um método de PET, tá? Não tô criando pet, eu tô criando método de ações, ou seja, é um método de assign que internamente ele faz o processo de atribuição, o método de aprovar e um método de rejeitar, né? Então,  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi.  
**Aurelio Saraiva:** eh, não necessariamente eu vou ter um pet, tá? Então, uma vez que eu mandei a análise, né, ela f é é aquilo ali estático e para  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** sempre,  
**Marcelo Rodrigues (Marcelinho):** Ou ela cancela ou ele dá sign ou são alterações pontuais ali da daquele lá. Mas você tem que passar o  
**Aurelio Saraiva:** né? Isso. E não necessariamente eu posso vir aqui e fazer um update aqui.  
**Marcelo Rodrigues (Marcelinho):** identificador.  
**Aurelio Saraiva:** Ah, vou mudar o código para outro, vou mudar o nome aqui para outra coisa. Não, né?  
**Marcelo Rodrigues (Marcelinho):** Entendi. Show.  
**Aurelio Saraiva:** Tá.  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
   
 

### 00:43:05

   
**Aurelio Saraiva:** Essa essa é a ideia, né? E deixa eu ver aqui.  
**Marcelo Rodrigues (Marcelinho):** Bom,  
**Aurelio Saraiva:** Eu até tenho o per já ali, mas eu queria passar para vocês, né? de mandar para você,  
**Marcelo Rodrigues (Marcelinho):** é, fica bom mesmo para entender esse contexto ali, senão fica difícil mesmo de pegar, né? Entender.  
**Aurelio Saraiva:** né? Poder  
**Marcelo Rodrigues (Marcelinho):** É legal.  
**Aurelio Saraiva:** aqui.  
**Marcelo Rodrigues (Marcelinho):** Acho que é isso aí. Já traz outro patamar que a L application tá parando de ser o cru de  
**Aurelio Saraiva:** É, então tá trazendo um pouco mais de inteligência para ela,  
**Marcelo Rodrigues (Marcelinho):** bobo.  
**Aurelio Saraiva:** né? E aí, cara? Aí aqui tá querendo todos os end points aqui, tá? Já. Eh, dá uma olhada com calma aí, tá? Não precisa correr não, tá?  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Aurelio Saraiva:** Depois eu vou mandar para vocês. Mas ele já faz o processo automático já de criar step, step criar análise, né?  
   
 

### 00:43:59

   
**Aurelio Saraiva:** Inclusive quando a L application é encerrada, automaticamente encerrar todas a as análises que estão pendentes também, né? Ah, eu coloquei uma restrição desse fluxo aqui só para autocket, né, para mim, para não influenciar autofim, né, porque se eu ligasse ele completamente, né, a medida que a autofim vai criando as coisas lá, né, eh, por mais que eles estão fazendo create ali assim, sem usar os métodos diretamente e poderia começar a afetar steps, né, eh, do próprio produto deles, né,  
**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Ele sempre olha se a lapinou  
**Aurelio Saraiva:** Sim. É,  
**Marcelo Rodrigues (Marcelinho):** melhor.  
**Aurelio Saraiva:** aí a medida que a gente for liberando para home, a gente libera home também, né? E assim vai, né?  
**Marcelo Rodrigues (Marcelinho):** Mas auto fim não tá usando a V0.  
**Aurelio Saraiva:** Eh, tá usando a V0, mas esse end point de análise e o end point de note, ele funciona tanto para V0 quanto para V1.  
**Marcelo Rodrigues (Marcelinho):** Ah, ele é agnóstico. Mas ele vê se é V0 V1 e ele  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** direciona.  
   
 

### 00:45:06

   
**Aurelio Saraiva:** na hora que eu tô fazendo o Lapedi, né, ali ele sabe direcionar,  
**Marcelo Rodrigues (Marcelinho):** Hum.  
**Aurelio Saraiva:** ele sabe validar,  
**Marcelo Rodrigues (Marcelinho):** Mas o cadastro é unificado.  
**Aurelio Saraiva:** por exemplo, cadast unificado, porque ele criou uma eh é uma tabela unificada,  
**Marcelo Rodrigues (Marcelinho):** Entendi. Show.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** E aí coloca láp de um ou do outro, né?  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** Aí lá tem essa informação,  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Aurelio Saraiva:** tá? Tanto Note quanto análise,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** eles são subrecursos compartilhados entre V0 e V1, né? Então, se eles fizerem a migração para para V1, né? Eh, eles só precisam fazer isso do recurso principal,  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Aurelio Saraiva:** né? Beleza. Era isso aí. Queria dar contexto desse ponto para vocês de como é que funcionar. O time disse de tudo tá começando a fazer as telas, tá?  
   
 

### 00:45:53

   
**Aurelio Saraiva:** já. Eh, e aí? E é  
**Marcelo Rodrigues (Marcelinho):** A parte de surprise e tudo,  
**Aurelio Saraiva:** isso.  
**Marcelo Rodrigues (Marcelinho):** eles não vão resolver por ser toos, né? Vai ficar na cargo da do produto, né?  
**Aurelio Saraiva:** Vai ficar isso a carga do produto, mas vai ficar na zorro CRM, né?  
**Marcelo Rodrigues (Marcelinho):** Ah,  
**Aurelio Saraiva:** Tanto que aqui aqui eu não resolvo o problema de de carterização,  
**Marcelo Rodrigues (Marcelinho):** boa.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Aqui eu não tô resolvendo.  
**Marcelo Rodrigues (Marcelinho):** aí já tem que tá pronto, né?  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Já já tem que saber qual é a pessoa que vai associar ali. Você só chega e associa.  
**Aurelio Saraiva:** Uhum. É como como que chegou na lista, né? Porque hoje vai aparecer só uma listagem padrão, né? Ah, deixa eu mostrar outra aqui que vai ficar mais fácil para mostrar para vocês. Pera aí. Ah, cadê meu protótipo?  
   
 

### 00:46:44

   
**Aurelio Saraiva:** Eh, não é exatamente isso que a Érica fez, mas é igual, tá? Eh, esse é o protópio que eu usei para conversar com a Érica. Então, assim, basicamente a gente vai ter uma tela do backoffice e uma listagem de todas as tarefas que estão em Goney, tá?  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Aurelio Saraiva:** Documento, vistoria, renda, né? E aí vem todos os produtos aqui, tá? Eh, o SLA aqui é a gente não tem ainda, tá? Mas provavelmente em algum momento vai ter. Eu tenho várias tarefas aqui que preciso de revisão humana, tá? Eu entro numa tarefa dessa aqui.  
**Marcelo Rodrigues (Marcelinho):** Olha  
**Aurelio Saraiva:** Eu vou ter a análise aqui, o resultado da análise da política que foi executada, se tiver, né? Eh, resumo da proposta aí é básica aqui, né? Resumo da proposta, dados de cliente, documentos, né? E eu posso fazer a avaliação de item ainda, aprovar,  
**Marcelo Rodrigues (Marcelinho):** que show,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** cara.  
**Aurelio Saraiva:** Iniciar,  
   
 

### 00:47:30

   
**Marcelo Rodrigues (Marcelinho):** Já olha tudo,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Posso fazer rejeitar. Rejeitar por quê? Porque é fraudo lento, né? E aí eu posso simplesmente dar uma provar eh em tudo aqui, tá? Aí vou para a próxima tarefa, tá? Vai basicamente isso aí. Então a gente vai ter uma tela dessa aqui para cada tarefa, né? E e uma listagem de todas as tarefas. Essa listagem tarefas é eu vou batendo de ponto da da Láp, né, que vai me retornar todas as as análises, né, que estão ali pendente para serem analisadas.  
**Marcelo Rodrigues (Marcelinho):** Aí ele olha em análise e não olha no nos steps.  
**Aurelio Saraiva:** Isso. Olha a análise, não, nos step,  
**Marcelo Rodrigues (Marcelinho):** Muito bom. é bem mais performado.  
**Aurelio Saraiva:** tá? E aí quando isso e aí quando finaliza aqui, né? Aí quando finaliza, né? Ele atualiza o step automaticamente, né?  
   
 

### 00:48:19

   
**Renato Filippelli:** Esse análise é tem que ser manual ou pode ser  
**Aurelio Saraiva:** Eh,  
**Renato Filippelli:** automático?  
**Aurelio Saraiva:** hoje ele é um end point, ele ele é manual, mas poderia ser um agente de A também, tá?  
**Renato Filippelli:** Não. Vamos, desculpa. Eh, política de crédito poderia estar dentro desse subrecurso análise,  
**Aurelio Saraiva:** Sim, se eu tiver uma mesa de crédito vai tá aqui também.  
**Renato Filippelli:** mas ele não é a partida inicial e sim só a partir de um GR GR zone.  
**Marcelo Rodrigues (Marcelinho):** Tipo processamento.  
**Aurelio Saraiva:** Eh,  
**Renato Filippelli:** poderia começar ele por aí já começar a alimentar toda a estrutura de análises.  
**Aurelio Saraiva:** se eu se eu não tenho, se eu não tenho uma política que faz uma decisão automática, né, automaticamente eh eh eu já crio uma tarefa de backofice automaticamente. Não necessariamente ela ela nasceu a partir de uma gre zone, maor política, né? Eh, por exemplo, tá? É, IQ a gente não vai ter processo automático para validar, tá? Vai ser bem difícil a gente ter o processo para resolver. Então, talvez a gente cria direto uma tarefa de backofice pro cliente, pro consultor resolver já.  
   
 

### 00:49:27

   
**Aurelio Saraiva:** Não necessariamente foi a partir de uma  
**Marcelo Rodrigues (Marcelinho):** Mas é que acho que esse ponto do Renato é interessante também no sentido de eh hoje como é que a gente tá fazendo?  
**Aurelio Saraiva:** política.  
**Marcelo Rodrigues (Marcelinho):** A gente tá jogando lá na plataforma. Eu acho uma coisa bem esquisita, tá? Eh, ah, eu quero saber, por exemplo, Pricing. Pricing quer pegar a precificação, quer saber o rating que tá lá. Ele vai lá, consulta através da Externo ID e me traz uma foto de todos os outputs, de todas as políticas com aquele Externo ID.  
**Aurelio Saraiva:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** E aí ele pega esse valor para ir lá e inferir o que ele quer lá para aplicar lá o perfil de risco. Aí isso gera um problema que, cara, se alguém errar a mão lá na política XPTO vai bagunçar pring a ver com isso. Se a gente tivesse uma coisa centralizada aqui, por exemplo, nesse análisis request, tudo aqui, independente se é política, se é manual, eu acho que simplificaria essa parada e a gente faria essa gambiarra. Meu ponto de vista gambiarra.  
   
 

### 00:50:24

   
**Marcelo Rodrigues (Marcelinho):** Isso daí, porque se eu coloco uma coisa, nada a ver e coincide o nome, vamos supor, cria uma política nada a ver, mas o nome coincidiu com output lá, ela vai e ela é mais recente, ela vai acabar influenciando o pricing,  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** ela vai sobrescrever, né?  
**Aurelio Saraiva:** Sim.  
**Marcelo Rodrigues (Marcelinho):** Isso aí me incomoda um pouquinho assim com essa indireção,  
**Aurelio Saraiva:** Mas isso mas ali ali em pr o problema tá,  
**Marcelo Rodrigues (Marcelinho):** sabe?  
**Aurelio Saraiva:** né? Ali na estrutura de decision ou não?  
**Marcelo Rodrigues (Marcelinho):** Isso, mas é porque não tem um lugar que eles armazenem, que eles possam buscar, entendeu? Eles vão buscar direto na política. Aí é que tá a questão, Pricing deveria buscar na política, conhecer a política. Tudo bem que ele não conhece o nome da política, mas ele tá indo através do external ID para não ter que conhecer a política.  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** E parece um work around lá que não foi resolvido, sabe? Aqui pelo menos ficaria mais direto,  
**Aurelio Saraiva:** Pode ser.  
   
 

### 00:51:15

   
**Marcelo Rodrigues (Marcelinho):** porque aí a análise tá aqui, tá na lap. Se Pricing quiser consultar, se você já tá passando o lap ID, Pricing vai vir bater aqui que ele é componente de plataforma e ele consulta na LAP,  
**Aurelio Saraiva:** Угу.  
**Marcelo Rodrigues (Marcelinho):** ele não precisa ir lá em Decision. E isso também aí é que tá também, né? Isso abre uma brecha também de alguém vir aqui atualizar e fingir que foi da política, né? Precisa tomar cuidado só com esses pontos também.  
**Aurelio Saraiva:** É, tem que dar uma pensada. Eu eu eu entendi parte, mas eu não entendi tudo, tá? Então, talvez a gente precisa pensar um pouquinho mais  
**Renato Filippelli:** É, acho que um resumo é poderia ter todas as análises em cima desse subrecurso  
**Aurelio Saraiva:** aí.  
**Renato Filippelli:** análise, não somente o que precisa ser derivado para algum processo que não é política,  
**Aurelio Saraiva:** Uhum.  
**Renato Filippelli:** sabe? Acho que mesmo usar as políticas poderiam estar  
**Aurelio Saraiva:** Não, não pode ser.  
**Renato Filippelli:** aí.  
**Aurelio Saraiva:** Por isso que aí talvez a gente tenha lá o o sóce ali, né, que é, por exemplo, aqui eu tô dizendo que é interna, por exemplo, ela foi criada internamente, né, dentro do processo de de backofice, né, mas eu poderia talvez ter uma automática ali,  
   
 

### 00:52:18

   
**Aurelio Saraiva:** que é uma, na verdade, um external, né, que seria decisões da de política, né?  
**Renato Filippelli:** E aí a gente tem a visão completa do que foi de fato naquela proposta. A gente fica centralizado e até motivos de recusa que eles estão comentando por  
**Aurelio Saraiva:** É, é que hoje tecnicamente a gente já tem até,  
**Renato Filippelli:** aí.  
**Aurelio Saraiva:** né, tipo, a gente consegue bater lá pelo externad, eu sei tudo que foi executado da todas as políticas que foi executada, né? Pelo contrário, né? Eh, se eu olho pro externo IT, né? Eh, é uma visão muito mais confiável do que o olhar na análises, né?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Ainda ele não não só tem mais detalhes,  
**Marcelo Rodrigues (Marcelinho):** ele tem mais detalhes,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Mas eh eh eu não eu não corro o risco de ter problema de erro de syc de informação, por exemplo, assim que eu vou ter que estar escutando evento, por exemplo, de de decision, por exemplo, para poder atualizar a análise automaticamente com o resultado, né? Se ocorrer um erro aqui assim, a láp tá desatualizada, mas o se eu batendo diretamente no externo ID, né, eu sempre tenho uma informação mais confiável do que a Lápis, né, e com mais detalhes.  
   
 

### 00:53:25

   
**Marcelo Rodrigues (Marcelinho):** Mas aí não avança na esteira porque ela tá associada a ao step.  
**Aurelio Saraiva:** Isso não não avança na  
**Marcelo Rodrigues (Marcelinho):** Mas aí acho que tá tudo bem,  
**Aurelio Saraiva:** esteira.  
**Marcelo Rodrigues (Marcelinho):** porque ela não vai avançar na esteira, então ninguém vai consultar antes de avançar na esteira. Eu gostei desse mecanismo de análise porque ele tá comunicando com step, então ele só vai dar condição na hora que você pro step. Então o componente vai parar de atualizar o step lá falando que completou conforme o resultado da decisioning. Com o resultado de decision ao invés de ir lá e dar complite no step, ele dá complete na análises aqui já com os dados atualizados. Então a gente não tem esse problema de S.  
**Aurelio Saraiva:** Uhum, entendi. É, dá para, acho que dá para evoluir. Acho que é é  
**Marcelo Rodrigues (Marcelinho):** É, achei legal a ideia ficar mais simples também de entender,  
**Aurelio Saraiva:** interessante.  
**Marcelo Rodrigues (Marcelinho):** né? Não fica aquele negócio, acer tal coisa aqui, senão é lápis.  
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** É, mas enfim,  
**Aurelio Saraiva:** simplificaria.  
**Marcelo Rodrigues (Marcelinho):** a gente tem que escolher também as batalhas, né? Que muita coisa para fazer.  
**Aurelio Saraiva:** É, vamos resolver essa do backof primeiro,  
**Marcelo Rodrigues (Marcelinho):** Sim,  
**Aurelio Saraiva:** depois a gente volta para esse daqui.  
**Marcelo Rodrigues (Marcelinho):** sim. Mas boa, muito bom.  
**Aurelio Saraiva:** Fechou? Era isso.  
**Marcelo Rodrigues (Marcelinho):** para ter uma boa visão.  
**Aurelio Saraiva:** Eu vou mandar o per depois para vocês ali, tá?  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Renato Filippelli:** Boa.  
**Aurelio Saraiva:** É isso.  
**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.  
**Renato Filippelli:** Valeu,  
**Marcelo Rodrigues (Marcelinho):** Obrigadão, hein? É.  
   
 

### A transcrição foi encerrada após 00:54:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr