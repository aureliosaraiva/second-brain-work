# **ð Observações**  

 nov. 6, 2026

## **Aurelio / Renato**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [Aurelio / Renato](https://calendar.google.com/calendar/event?eid=NHZrZjgzaHI4aDZuYnEyazE4dmdtcWEwcnIgcmVuYXRvLmZpbGlwcGVsbGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?usp=drive_web&tab=t.js5is5ieupui) 

  
  

### **Resumo**

Transição de Persons V2 e reestruturação da arquitetura e unificação de esteiras.  
  
**Transição para Persons V2**  
Adoção de Persons V2 centraliza o armazenamento em contas de usuário. Jornada utilizará a versão mais atualizada da pessoa.  
  
**Publicação de Artigo Técnico**  
Artigo sobre aprendizados com GitHub Stack será publicado no Medium e LinkedIn. Liderança orientou contatar Daisy.  
  
**Unificação de Esteiras em Auto**  
Esteiras de topo e fluxo inicial em Auto serão unificadas para evitar falhas operacionais. Etapas e nomenclaturas devem ser padronizadas.

  
  

### **Decisões**

## **Alinhada**

  - **Atualização automática da versão de Persons V2** A versão de Persons V2 nas propostas deve ser atualizada e persistida automaticamente pelo orquestrador a cada avanço de etapa na jornada.
  - **Adiamento da adoção da solução de Persons V2** A implementação da solução de versionamento de Persons V2 deve aguardar a conclusão das entregas da força-tarefa de conversão da outra equipe neste quarter.
  - **Reestruturação e pausa da arquitetura do Home** A estratégia atual do Home deve ser pausada para identificar os pontos de bifurcação e apresentar o novo modelo de arquitetura de alto nível.
  - **Tratamento de low applications não concretizadas** As low applications na primeira fase de análise do Home devem ser marcadas como descartadas quando a proposta não for concretizada.
  - **Unificação imediata das esteiras Top e First Low** As esteiras de Top e First Low devem ser unificadas desde o início por se tratarem do mesmo produto.
  - **Separação inicial das esteiras Home e Auto** As esteiras de Home e Auto devem ser iniciadas separadamente, duplicando a estrutura inicial para manipulação de cenários antes de uma futura unificação.

  
  

### **Próximas etapas**

  - \[Renato\] Confirmar implementação Backoffice: Confirmar os detalhes da implementação do backoffice referente à gravação na V2 e sincronização manual no Creditas Lab.
  - \[Renato\] Compartilhar documentação Persons V2: Compartilhar documentação estruturada sobre o Person V2 com Marcelinho e Edu.
  - \[Renato\] Publicar artigo GitHub Stack: Publicar estudo sobre a utilização de GitHub Stack no Medium ou LinkedIn após validar instruções com Daisy.
  - \[Aurelio Saraiva\] Revisar artigo GitHub Stack: Realizar a leitura do documento sobre o uso de GitHub Stack para avaliar o conteúdo.
  - \[Renato\] Estudar estratégia de rollout: Analisar a viabilidade da estratégia de rollout da nova esteira do Home a partir de eventos de acquisition.
  - \[Marcelinho\] Analisar etapas de esteira: Avaliar as diferenças entre as etapas de Top e First Flow para verificar a viabilidade de unificação.

  
  

### **Detalhes**

**Transição de Persons V1 para Persons V2**: Renato Filippelli levantou a discussão sobre a adoção de Persons V2, explicando que as aplicações de backend deixarão de gravar dados diretamente, centralizando o armazenamento em contas de usuário ou backoffice. A estratégia de lista branca prevê a gravação na criação de lapis e em propostas de aplicativos, onde o fluxo de aquisição busca informações para criar ativos e pessoas ([00:03:30](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.zbknc79x4mrb)). O processo de OTP passará a gravar diretamente na Persons V2 utilizando o token do cliente, permitindo a remoção de códigos legados e a alteração do comportamento do widget. O backoffice sofre impacto relevante, pois atualmente realiza gravações duplicadas e sincronizações manuais no Creditas Lab, gerando complexidade desnecessária que deve ser evitada ([00:05:53](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.94fktxfjdi84)).

-----

**Controle de Versão de Pessoas na Aplicação de Baixo Volume**: Renato Filippelli questionou como realizar o controle de versão de pessoas dentro das aplicações, avaliando se o sistema deve buscar sempre a versão mais recente em Persons V2 como fonte da verdade. Aurelio Saraiva sugeriu utilizar o orquestrador para persistir a última versão a cada avanço de etapa, ressaltando que a versão não deve ser alterada automaticamente sem modificações reais nos dados da proposta ([00:06:46](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.i31i9dodezd4)). A decisão é que a jornada utilizará sempre a versão mais atualizada da pessoa quando houver alterações internas, sem depender de insumos externos indesejados ([00:08:01](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.l1cgkdn33sp7)).

-----

**Planejamento e Alinhamento com a Equipe de Auto**: Renato Filippelli expressou preocupação sobre o momento ideal para propor a solução de Persons V2, visto que a equipe de Auto está focada em uma força-tarefa de conversão e edição de dados. Aurelio Saraiva concordou em aguardar as entregas do trimestre atual para evitar confusões na equipe, embora parte dos problemas enfrentados por elus pudesse ser resolvida pela nova versão. A recomendação é orientar a equipe a evitar soluções complexas e robustas, já que o sistema antigo será desativado. Renato Filippelli mencionou que o mapeamento de sincronização de dados já existe no Backend For Frontend e planeja compartilhar documentação estruturada com Marcelinho e Edu ([00:09:07](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.w8q3bmm2r19b)).

-----

**Publicação de Artigo sobre Aprendizados com GitHub Stack**: Renato Filippelli relatou o sucesso na virada de Auto Actuan Products com o auxílio do Cloud, realizada em dois dias de trabalho intenso sem problemas de testes ou regras de negócio ([00:10:05](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.1egx6esicn2s)). Com base nessa experiência, Renato elaborou um artigo sobre os aprendizados com o GitHub Stack, abordando complicações em mesclagens não lineares ao dividir stacks por domínio. Após ajustes sugeridos por Massã para remover questões internas de arquitetura, Renato solicitou aval da liderança para a publicação no Medium ([00:11:10](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.tue10va1wj62)). Aurelio Saraiva orientou a contatar Daisy, responsável pelo Medium na empresa, e recomendou publicar o conteúdo separadamente no Medium e no LinkedIn para garantir maior visibilidade ([00:12:16](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.e8i1928e5b24)).

-----

**Reestruturação e Descoberta na Arquitetura de Home**: Renato Filippelli apontou deficiências e complexidades nos processos atuais de Home ([00:13:15](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.a2g1ulhfjo0k)). Em alinhamento com Ronaldo, a estratégia definida é pausar temporariamente para identificar pontos de bifurcação e apresentar um novo modelo de arquitetura, permitindo que a equipe adiante itens conhecidos enquanto realizam descobertas de alto nível com Edu, Ronaldo e Aurelio ([00:14:16](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.2pl1ycjck7ul)). Enquanto parte da equipe entra de férias, deixando apenas Léo disponível para tocar as atividades, Renato conduzirá a análise de encaixe no fluxo, e Aurelio sugeriu avançar na implementação básica do formulário de lead no frontend do CJ web ([00:15:14](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.9yeis7x1igs9)).

-----

**Tratamento do Estado Final e Estratégia de Rollout para Home**: Renato Filippelli questionou se a aplicação de Home deve ser descartada ou marcada como concluída (\*done\*) em seu estado final. Aurelio Saraiva esclareceu que propostas não finalizadas na primeira fase de análise devem ser marcadas como descartadas, reservando o status de concluído apenas para momentos como o embarque para serviços (\*onboard for service\*), mesmo sem contrato assinado ([00:17:10](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.knbs0zf4empj)). Renato avaliou uma estratégia alternativa de iniciar o percentual de rollout a partir do evento de aquisição, ouvindo eventos na aplicação ou produtos para verificar a existência de leads na nova esteira ([00:18:01](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.8y2zsqn95o9u)). Aurelio indicou que a criação de múltiplos registros para fins de rastreabilidade não representa um problema técnico ([00:19:55](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.okpxbldb6phu)).

-----

**Unificação de Esteiras em Auto e Padronização de Processos**: Aurelio Saraiva questionou a viabilidade de unificar as esteiras de topo e fluxo inicial (\*top and first flow\*) em Auto, pois a duplicação de etapas idênticas tem gerado falhas operacionais ([00:19:55](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.okpxbldb6phu)). Renato Filippelli explicou que a separação inicial ocorreu por receio da equipe em centralizar tudo em um único fluxo. Aurelio pediu que Marcelinho analise as diferenças entre as etapas para proceder à unificação. Adicionalmente, discutiu-se a ausência de subprocessos para validação de dados e coleta de documentos, com Aurelio recomendando que a esteira de Home inicie separadamente com duplicação para posterior validação, enquanto Auto deve unificar as esteiras diretamente e padronizar as nomenclaturas das etapas entre ambos os produtos ([00:21:05](https://docs.google.com/document/d/14kGNrPW4xbab7JlFEs8OWq81LLkWPz7407jPsa8m8Q0/edit?ouid=108913238464406425154#heading=h.vi378xmjb72n)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=KfcwOIAv8vwZbyzrh6K4DxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 6, 2026

## **Aurelio / Renato - Transcrição**

### **00:03:30**

  

**Aurelio Saraiva:** E aí, Renato?

**Renato Filippelli:** Tudo bem?

**Aurelio Saraiva:** Beleza? Pera aí, deixa mudar meu áudio aqui.

**Renato Filippelli:** Pode ser o meu também.

**Aurelio Saraiva:** Ah, agora sim.

**Renato Filippelli:** Alô, testos. E aí? Beleza,

**Aurelio Saraiva:** Beleza. E aí, que manda?

**Renato Filippelli:** cara? Eh, queria ver três pontos com você. a questão de person V1 e V2, eu cheguei a fazer um um levantamento.

**Aurelio Saraiva:** Леза.

**Renato Filippelli:** Hoje na prática a gente grava eh aplicações que gravam, né, na Persons V1, a low application na criação do lead e low application

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** proposal. O restante, eh,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** se a gente fosse para V2, a gente deixaria de ter aplicações backend gravando, seria mais de conta de usuário ou de backoffice de consultor. Então, indo paraa estratégia de white a low right list, né, uma aplicação que eu poderia gravar, seria na criação da da lapis, né, que a gente faz aquele processo que pega as informações de acquisition e cria asset e

**Aurelio Saraiva:** Aham.

**Renato Filippelli:** person se não existir.

  
  

### **00:04:54**

  

**Aurelio Saraiva:** Tá legal. E aí, né? Aí tem o L proposo, né, que tem algumas decisões ali, né, de PEP, essas coisas assim, né?

**Renato Filippelli:** Isso, exatamente. E nesse L proposo ele tá evoluindo um pouco pra análise manual da mesa, né? Então também tem algumas coisas de de dados que o pessoal de crédito pode alterar, mas estaria dentro desse low application proposal ou direto no backoffice,

**Aurelio Saraiva:** Ah,

**Renato Filippelli:** né? Na verdade,

**Aurelio Saraiva:** é, é, na verdade direto no backofice, né?

**Renato Filippelli:** eu acho que aqui ele pega de decisão,

**Aurelio Saraiva:** Tá,

**Renato Filippelli:** né, da da política, na verdade, algumas informações da política.

**Aurelio Saraiva:** tá. E aí, eh, eh, que que você comentou ali? que beleza. Aí só teria essas duas aplicações e aí Long Product, Custom Journey, esse daí o que que acontece com eles?

**Renato Filippelli:** É o L Product. Hoje a gente faz o C do ATP, mas eh se a gente usar person V2, a gente não precisa fazer isso, porque o IGT de OTP já faz, o processo de OTP já grava na pers, né?

  
  

### **00:05:53**

  

**Aurelio Saraiva:** Então aí só eu, na verdade, eu removo uma parte do código, né?

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** Tá? E o e o widget também, né?

**Renato Filippelli:** OIT também,

**Aurelio Saraiva:** É isso aí.

**Renato Filippelli:** na verdade,

**Aurelio Saraiva:** Tá

**Renato Filippelli:** ele já eh a gente mudaria o comportamento dele para gravar na V2 direto com conta de usuário, né, que tá autenticado.

**Aurelio Saraiva:** com token de com o token de cliente, né?

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** Tá. E aí o backofice, né? OK, né? Becofice, eu acho que talvez é onde teria mais impacto aí que é deixa de escrever, né, nos lugares, né, e passa a escrever diretamente no V2, né?

**Renato Filippelli:** É, hoje o Beoffice ele faz, se eu não me engano, duas coisas. Eu preciso só confirmar mesmo, mas o Cláudio me trouxe que ele grava tanto na V2 quanto faz um C manual lá no Creditas Lab. Tem uma API que ele pega, ele faz uma cópia da V1 e coloca em cima dos dados.

**Aurelio Saraiva:** Isso é uma magia, é aquela magia que o kit também faz lá, entendeu?

  
  

### **00:06:46**

  

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** Eu aumento a complexidade do negócio quando não deveria tá mais complexo.

**Renato Filippelli:** Um ponto que me chama atenção é como que a gente vai controlar dentro da low application a versão de da pessoa. Eh, a gente ainda precisa desse eh precisa muito forte, né? a gente precisa de fato armazenar a versão da pessoa da Lap, mas não poderia ser um processo que eh toda vez que a gente execute algum alguma validação ou alguma política de low and products, a gente pegue a última versão de Persons V2 e assuma como verdade.

**Aurelio Saraiva:** Eh, sim, daria para daria para fazer isso automaticamente, por exemplo, usando eh o próprio orquestrador, ou seja, as steps. Ou seja, toda vez que uma step avança, né, eu posso posso persistir a última versão, né?

**Renato Filippelli:** Então, a low application, vamos dizer assim, o orquestrador na hora que ele eh na hora que é persistido algum step na L application aplication fazer um get na impersons.

**Aurelio Saraiva:** É, poderia pegar a última vez só de person e 5k, né? Poderia, né? Esse é um um exemplo aí, né?

  
  

### **00:08:01**

  

**Aurelio Saraiva:** Dá para criar outros processos, né? Mas eh dá para criar um processo um pouco mais automatizado, tá? Eh, eu só acho que a gente não pode fazer a o avanço de versão sem que alterou alguma coisa na na proposta, entende? Por exemplo, eu não posso editar o dado lá em home, né, e simplesmente eh automaticamente mudar a versão de uma proposta em alto, né?

**Renato Filippelli:** Ah, acho que bom, entendi. Não vai ser que dessa forma, mas se a person mudou em algum momento e o cliente tá na jornada de alto, ele vai pegar o mais atualizado, né?

**Aurelio Saraiva:** Vai pegar mais atualizado sempre, tá?

**Renato Filippelli:** porque ele tá rodando aqui,

**Aurelio Saraiva:** OK.

**Renato Filippelli:** mas não por por insumo de de fora.

**Aurelio Saraiva:** Isso, isso, isso. Uhum. Tá.

**Renato Filippelli:** Boa. Beleza. Acho que o impacto não é tão grande, tá? Eu só tô um pouco preocupado ali que o pessoal, eu não tô participando muito do eh de alto, mas eles estão com uma força tarefa muito grande ali em conversão, né?

  
  

### **00:09:07**

  

**Renato Filippelli:** Acho que começou essa semana ou semana passada, se eu não me engano, até juntou um pessoal de outros times para fazer parte do garantidor, edição de dados. Eu não sei em que momento seria ideal a gente propor essa solução aqui. No meu ponto de vista, eh, eu não deixaria isso para muito tarde, mas eu aguardaria essas entregas que estão para esse quarter do lado deles.

**Aurelio Saraiva:** É, então não, eu também acho assim, acho que tem que guardar ali, né? Eu acho que se colocar mais essa variável agora, a galera vai se perder ali, sabe? Mas eu acho que eh o ponto é que parte, infelizmente, né, parte do problema que eles estão tendo resolver ali agora é a ved que resolveria, né?

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** Então, não sei,

**Renato Filippelli:** Eh,

**Aurelio Saraiva:** eh, vale só a gente direcionar eles ali assim, cara, que não vale a pena eh pensar numa solução tão robusta. né? Eh, sendo que a gente vai desligar essa solução, né?

**Renato Filippelli:** boa. Hoje já tem um processo de sync de dados mapeado ali no no BFF.

  
  

### **00:10:05**

  

**Renato Filippelli:** Então, querendo ou não, se for alguma coisa no backoffice, ele já tem o caminho de como é feito hoje. Mas vale esse reforço que você trouxe.

**Aurelio Saraiva:** Sim, sim.

**Renato Filippelli:** Fechou? Acho que de person é isso. Eu só vou compartilhar com o Marcelinho e trazer uma documentação um pouco mais estruturada para compartilhar com Edu também.

**Aurelio Saraiva:** Beleza,

**Renato Filippelli:** Acho que vale algum ponto referente a

**Aurelio Saraiva:** então,

**Renato Filippelli:** Person esse.

**Aurelio Saraiva:** cara. Não, isso aí não. Você tá tá tranquilo até.

**Renato Filippelli:** Beleza. Outro ponto é aproveitando que eu fiz o a a virada ali de Auto

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** Actuan Products. Eh, cara, foi muito bom com Cloud. não tive problema nenhum referente a teste regra de negócio. Foi dois dias ali usando 24 horas, né, basicamente. E eu queria trazer uma publicação referente a o que eu aprendi de GitHub Stack.

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** Eu tava com a estratégia de dividir eh stacks por domínio, só que eu isso acabou tendo complicações porque o GitHub stack ele funciona de uma forma diferente, né?

  
  

### **00:11:10**

  

**Renato Filippelli:** Ele não faz o merge linear. Então eu tava querendo a stack 1, 2 e 3 a dois pegando o último branch da stack 1. Só que quando o stack um era em mergeada, a ordem muda tudo e a stack 2 fica com conflito na prática. E eu queria demonstrar esse estudo, não trazer aí eu eu comentei ali com o Massã e com você num canal, né?

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** O Massa deu algumas dicas de tirar algumas questões de arquitetura e processos internos da Creditas e eu fiz os ajustes. Eu queria um aval para conseguir publicar no medium. Não sei o que que você acha,

**Aurelio Saraiva:** Tá.

**Renato Filippelli:** se faz sentido. Угуm.

**Aurelio Saraiva:** Não faz certeza. Sim. Tá. Eh, eu eu não tive tempo de ler ainda, tá? s no mistério, tá? E e aí só que eu vou passar o da pessoa aqui, o Renato. Ã, ó, eu te mandei no WhatsApp aí, no WhatsApp não, no Slack, tá? O contato da Daisy, tá? A Daisy que cuida do Mí, tá?

  
  

### **00:12:16**

  

**Aurelio Saraiva:** Então, ela pode te dar as instruções, tá? O que eu fiz lá para publicar lá no MIA, tá? Eu publiquei na minha conta, né? e mandei compartilhar com acreditas, tá?

**Renato Filippelli:** O passo a passo tá bem documentado. Eu peguei um histórico ali que tem uma apresentação de que que precisa ser feito. Aí um do um dos avanços é ter uma aprovação da liderança. Então eu preciso de um OK ou do Ronaldo ou o seu ou do Maçã, sabe?

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** Basicamente é esse esse step que eu tô agora.

**Aurelio Saraiva:** Não, não,

**Renato Filippelli:** E depois eu

**Aurelio Saraiva:** tranquilos. É assim, cara, é, fala, fala com a Dais ali e assim, eh, e diz que você já tem o OK, já sabe, não tem muito aqui, você não tá falando nada de eh de segredo, mesmo que você fale alguma coisa da arquitetura aqui, é, você não tá expondo nada eh que seja crítico, sabe?

**Renato Filippelli:** fechou.

**Aurelio Saraiva:** Falar os domínios da Acreditas que a gente tem, as aplicações, não é um negócio que, eh, gere algum problema, sabe?

  
  

### **00:13:15**

  

**Renato Filippelli:** Combinado.

**Aurelio Saraiva:** Tá, a gente tá falando de processo de desenvolvimento do do git, tá?

**Renato Filippelli:** Fechou.

**Aurelio Saraiva:** E aí, então você vê com ela ali. Eu vou dar uma uma lida também aqui, tá? Eh, mas já fala com a com a Dais ali já para para publicar já, tá?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Eh, minha recomendação publicar lá no Mion, né? Se você quiser publicar no no Likedin também, tá?

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** O Lickedin é melhor do que o Mion, tá? Será, tá? Mion, eu publiquei lá e praticamente ninguém viu.

**Renato Filippelli:** Mas você copiou o link do Mío no LinkedIn ou você publicou de fato também no LinkedIn

**Aurelio Saraiva:** Não,

**Renato Filippelli:** o Tá.

**Aurelio Saraiva:** eu publiquei nos dois separado.

**Renato Filippelli:** Ah, fechou.

**Aurelio Saraiva:** Eu publiquei nos dois separados, tá?

**Renato Filippelli:** Beleza, fechou. E trazendo um pouco mais de home, cara, home buraco bem grande assim em questão do dos processos que tem hoje, né?

**Aurelio Saraiva:** Sim, parece que parece que tá fácil lá.

**Renato Filippelli:** Aí, qual que é a estratégia que eu combinei com o Ronaldo ontem no final do dia?

  
  

### **00:14:16**

  

**Renato Filippelli:** A gente vai dar uma pausa e identificar a parte que a gente vai bichurcar e a parte que a gente vai voltar e a gente vai eh vou apresentar a arquitetura, qual que é o modelo da nova arquitetura pro pessoal já ir pegando coisas que a gente já sabe o que que tem que ser feito e deixar os discoveres ou entender onde a gente encaixa um pouco mais alto nível. Então eu pegaria com a ajuda do Eduartilharia com o Ronaldo e com você,

**Aurelio Saraiva:** Uhum. Tá.

**Renato Filippelli:** porque acho que a gente tá dando muita volta ali e não tá, cada hora a gente acha uma coisa e não sai do lugar, sabe?

**Aurelio Saraiva:** Mas eu no quê? Eu achei que a gente já tinha definido algumas coisas. A estratégia ainda de análise de de crédito, né?

**Renato Filippelli:** Sim, mas aonde bifurcar acho que é cada vez mais a gente entende que eh não cabe dentro do do processo depois da PQ, porque o home faz homece faz algumas coisas a mais. A gente identificou que tem leads duplicados de acquisition, então tem alguns porénens que a gente tá identificando no meio do caminho, sabe?

  
  

### **00:15:14**

  

**Aurelio Saraiva:** Ah, que m\*\*\*\*.

**Renato Filippelli:** Aí que qual que é a nossa ideia? A gente já sabe como fazer na nova arquitetura. o que que é o orquestrador, a parte do CJ web, a parte dos steps de fato que a gente vai ter no orquestrador. Então isso a gente já consegue adiantar enquanto o time vai, na verdade são duas pessoas que tem hoje, uma vai sair de férias hoje, então só vai ficar o Léo,

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** ele tocaria essa parte e eu levantaria os o eh essa análise de onde a gente de fato encaixa dentro do fluxo e onde a gente voltaria, sabe?

**Aurelio Saraiva:** Tá bom. Legal. É uma coisa eu acho que dá para avançar ali também, tá? Se você for avançar nessa parte de estruturar algumas coisas, o a parte do do front end, né, subir já o lead form, né?

**Renato Filippelli:** Se é o CJ web. Você disse exatamente

**Aurelio Saraiva:** Isso. E aderia para subir já básico,

**Renato Filippelli:** ou Sim.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Não, perfeito. Isso mesmo.

  
  

### **00:16:14**

  

**Renato Filippelli:** Boa, cara. da minha parte. É isso.

**Aurelio Saraiva:** Não, beleza. Eu acho, cara, eu acho que não tem eh acho que home parece que complexo, cara, mas na minha visão não parece tão complexo assim não, tá? Me parece mais trabalhoso, tá? Eh, porque no final do dia, pensa assim, a jornada ela não vai ter tanta tanta coisa de experiência, cara. Eh, no final do dia um monte de decisões assistida, orquestrada com algum processo.

**Renato Filippelli:** É, eu acho que de fato não é tão complexo, tá? Ali, o ponto é que essa convergência de conviver com os dois sistemas é que tá dando um pouco mais de trabalho.

**Aurelio Saraiva:** Isso. Essa essa parte inicial que é dessa primeira etapa do fluxo de bifocação que dá mais trabalho, né? Mas depois que eu avançar naquela etapa que é mais longa ali, né?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Eh, cara, ali é fazer tarefa, tarefa, tarefa, tarefa.

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** Ne.

**Renato Filippelli:** E eu tava com algumas opções que eu ainda não consegui materializar.

  
  

### **00:17:10**

  

**Renato Filippelli:** Eu queria só trocar uma ideia com você. Eh, por exemplo, o application, a gente vai até um pedaço dela de home. E qual que o estado final dela? Vai ser descartado ou vai ser doni? Donei não,

**Aurelio Saraiva:** Done.

**Renato Filippelli:** não é.

**Aurelio Saraiva:** Não vai ser don.

**Renato Filippelli:** Tá.

**Aurelio Saraiva:** Ela vai ser don mesmo,

**Renato Filippelli:** Por quê?

**Aurelio Saraiva:** mesmo que ela não seja contrata assinada.

**Renato Filippelli:** Não tem problema isso.

**Aurelio Saraiva:** Não, não tem problema. A gente vai dar ela marcar ela como don, tá? Aí e a gente só a gente pode decidir como que a gente vai tratar isso como don, tipo, eu posso fazer o don no momento que eu faço o onboard para service, né? Então se tem várias, tem alguns processos, né? Por quê? Porque o onboard ele vai continuar manual ainda, né? Não vai passar por pro BSP, né?

**Renato Filippelli:** Tá. Eh, a minha visão era fazer done para bifurcar para esteira antiga. depois da análise de crédito, nesse momento.

  
  

### **00:18:01**

  

**Aurelio Saraiva:** Ah, tá. Você tá falando da primeira etapa ali do do fluxo, né? Tá,

**Renato Filippelli:** Sim,

**Aurelio Saraiva:** entendi. Não, não. Aí, cara, aí nesse caso aí a gente marca ela como descartada, tá? Tá.

**Renato Filippelli:** tá,

**Aurelio Saraiva:** A gente vai ter esse ponto eh nessa primeira fase, tá? De de de análise, a gente marca como descartada, tá? Não faz marcar ela como don ali, porque aí é a gente tá falando de uma proposta que ela não foi nem

**Renato Filippelli:** perfeito,

**Aurelio Saraiva:** concretizada.

**Renato Filippelli:** perfeito. Tá. Eu tava pensando numa estratégia um pouco mais radical de a gente criar leads ou começar a entender o percentual de rollout a partir do evento de acquisition,

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** mudar um pouco a estratégia do que a gente fez de auto equity, de befrucar dentro da aplicação. Se a gente começar por fora, porque assim, hoje o HCS Homers Consulting Service, ele lê que existe um evento que é completed. A partir disso ele cria toda a esteira dentro do de home.

  
  

### **00:18:57**

  

**Renato Filippelli:** Eu tava pensando alto aqui,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** não parei para pensar muito a fundo, mas de fazer Low and Products ou a Low Application, escutar esse evento e a partir disso ter um flexit percentual rollout de criar o lead na nova esteira. Em algum momento na esteira atual tem um passo que ele, ah, esse lead tá na nova esteira ou não e aí a gente começa a bfurcar, entendeu? Tá?

**Aurelio Saraiva:** Pode ser. Não sei. Ter que ver qual que é a complexidade que você vai ter que startar o lead lá na esteira antiga, né?

**Renato Filippelli:** Sim, basicamente em algum momento eu vou ter que pausar, fazer uma consulta para ver se existe um lead na esteira nova e aguardar o retorno dele de descartado ou não para continuar o fluxo,

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** É, ou você vai ter que criar o lead nas duas esteiras sempre, sabe? A diferença é que em algum ponto você vai só dar um pause, né,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** para seguir no workflow, né?

**Renato Filippelli:** Sim, mas você vê algum problema nisso?

  
  

### **00:19:55**

  

**Renato Filippelli:** por exemplo, eh, a gente teria lápis que em teoria poderiam ser descartadas por por motivo que não é legível, sei lá, eh, não é top, não é B2B, ficaria um lápis a mais ali. Você vê o problema referente a isso.

**Aurelio Saraiva:** Não, nenhum, cara. Vai criar um monte de registro, mas tudo bem, faz parte. Tem restabilidade, né?

**Renato Filippelli:** Boa, eu vou estudar essa opção também,

**Aurelio Saraiva:** Não é um problema,

**Renato Filippelli:** então.

**Aurelio Saraiva:** tá?

**Renato Filippelli:** Fechou.

**Aurelio Saraiva:** Deixa eu ver se tem algo mais aqui. Eh, ah, eu ia comentar o negócio, mas depois eu vou ver também com o Marcelinho, tá? Eh, cara, como é que a gente vai fazer para unificar a esteira de top e a esteira de first flow, tá? Lá no Auto esse negócio de ter duas esteiras daí,

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** ter que duplicar etapas iguais nas duas não tá funcionando, né? Faz no sentido a gente implementar uma ficha no lugar e de repente a ela não funciona porque não tá implementada no Papi,

**Renato Filippelli:** Sim, é, isso foi uma decisão no começo do do que a gente começou a a desenvolver, né?

  
  

### **00:21:05**

  

**Renato Filippelli:** O pessoal ficou recio de ter dentro do nosso meso fluxo, de ter etapas ali, eles acharam melhor começar separado. Em algum momento a gente teria que juntar. Acho que chegou esse momento, né?

**Aurelio Saraiva:** então vou pedir para o Marcelin fazer uma análise ali se o quão diferente tá essa essas duas etapas, né?

**Renato Filippelli:** E temí um ponto que você comentou, acho que na conversa de ontem, eh, com Ronaldo Maçã e do Costa, a gente tá muito, não tem subprocessos, né? Então, a gente não tem subprocesso de validação de dados, subprocesso de coleta de documentos. Eu acho que na minha visão, posso estar errado, mas tá muito focado em auto equity, não tem um subgrupo de de steps. Hoje, por exemplo, a gente vai chegar com home, eh, eu entendo que a gente vai fazer um copy de toda essa estrutura. Eu não tenho um domínio específico de coleta de documentos, domínio específico de coleta de biometria. Ja.

**Aurelio Saraiva:** Isso. Eh, não, mas esse esse sim é um item que eu me preocupa se a gente começar o unificado, tá?

  
  

### **00:22:07**

  

**Aurelio Saraiva:** Esse eu acho que a gente tem que começar separado com home. Acho que é duplicando, tá? Eu acho que vai surgir bastante cenários que a gente vai precisar manipular ali, tá? Eh, mas aí eu acho que aí sim a gente faz depois um double check para ver o o que que a gente transforma em sub processo, sabe? Mas eu não começaria a gente otimizando o home em alto nesse momento, tá? Top first low para mim tá tá deveria unificar já de cara porque é cara é o mesmo produto,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** não tô falando de de regra diferente, né? Mas eu acho que out home pode dar um algum problema. Mas aí como tá tudo via código, né, cara, a gente usa o cloud ali assim, cara, analise o que que tá duplicado e transforme isso pro processo, né? Mais fácil da gente unificar depois. O importante é a gente recar nomes, tá? Nomenclatura, ou seja, né, cara, a nomenclatura tem que ser igual em auto e home, tá? E não criar um,

**Renato Filippelli:** Угу.

**Aurelio Saraiva:** por exemplo, validação de documento de home, validação de documento de alta, dando exemplo, tá? Tô que a gente tem,

**Renato Filippelli:** Tá bom.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Padizar essas steps, né?

**Renato Filippelli:** Fechou. Mais algum ponto que você lembrou?

**Aurelio Saraiva:** Fechou. Não, carambada. Só isso aí.

**Renato Filippelli:** Boa. Você vai est no imperson. Eu vou marcar um papo pra gente lá.

**Aurelio Saraiva:** Sim. Segundo aí.

**Renato Filippelli:** Fechou. Valeu.

**Aurelio Saraiva:** Fechou. Valeu aí.

**Renato Filippelli:** Falou.

**Aurelio Saraiva:** M.

**Renato Filippelli:** M.

  
  

### **A transcrição foi encerrada após 00:23:38**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr