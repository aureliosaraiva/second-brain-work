# **ð Observações**  

 nov. 25, 2026

## **1:1 — Aurelio Saraiva**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [1:1 — Aurelio Saraiva](https://calendar.google.com/calendar/event?eid=ZHJ2MGJydnZha243OWUxdHAxaWZiNjRxNmMgcmVuYXRvLmZpbGlwcGVsbGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?usp=drive_web&tab=t.b3sw0akijwjj) 

  
  

### **Resumo**

Reunião discutiu adequação de CNPJ para seguros e pausa na modernização com estruturação de asset.  
  
**Adequação de CNPJ**  
Inclusão de CNPJ em Person foi validada para destravar a equipe de seguros.  
  
**Foco Fundacional Home**  
Modernização de Home pausada para focar em componentes fundacionais e plataforma.  
  
**Asset Transitório**  
Proposto asset transitório nascendo com endereço e enriquecido com matrícula posteriormente.

  
  

### **Decisões**

## **Alinhada**

  - **Ferramenta Equipa para centralização de feedbacks** A estratégia adotada estabelece o uso da Equipa para todos os feedbacks, acompanhada da descontinuação do Quer Haws.
  - **Adaptação da entidade Person para suporte jurídico** A entidade Person existente será utilizada com suporte a CNPJ no documento principal e razão social nos dados adicionais, destravando o projeto de seguros.
  - **Modelo de asset transitório para imóveis** O asset de home iniciará apenas com o endereço fornecido e será convertido em um asset real após a obtenção da matrícula do imóvel.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Documentar exclusão ACL: Documentar a exclusão das ACL do projeto Missoft após concluir a análise de risco de consumo.
  - \[Renato Filippelli\] Solicitar relatório Claudinho: Solicitar que o Claudinho envie o relatório da análise de risco das ACL para o Slack do Aurelio.
  - \[Aurelio Saraiva\] Propor foco plataforma: Elaborar uma proposta detalhando o foco do time em atividades de plataforma para acelerar o produto home.

  
  

### **Detalhes**

**Solicitação da Equipe de Seguros para Adequação de PJ em Person**: A equipe de seguros, representada por Jonathan e Rafael Borges, solicitou a inclusão de campos para CNPJ em Person até quinta-feira ([00:07:42](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.z833pqung9pb)). Renato Filippelli realizou um estudo de impacto e identificou que a estrutura mindocument.type já comporta a alteração, enquanto Aurelio Saraiva ponderou que o impacto técnico para consumidores deve ser baixo, comparando com o uso de RFC no México ([00:08:49](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.6d4l93mgghh)). Cláudio está analisando o impacto detalhado nos consumidores e o risco de consumo de Person em ACLs legadas de Missoft, que será documentado por Renato Filippelli ([00:09:48](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.6abnciszdr5j)) ([00:11:58](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.ot3jch7rfq2g)). Aurelio Saraiva sugeriu simplificar a implementação utilizando o mindocument para aceitar CNPJ e adicionando a razão social na estrutura de dados adicionais (additional data), sem criar uma entidade jurídica dedicada nesta etapa ([00:10:52](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.8s6z1iuhu9xo)). O uso de V1 ou V2 não altera o fluxo, pois a aplicação G consome o mesmo processo, destravando a equipe de seguros ([00:11:58](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.ot3jch7rfq2g)).

-----

**Foco Fundacional e Pausa na Modernização do Produto Home**: A modernização de Home foi pausada porque a área de negócio ainda não definiu a estratégia de produto, evitando a simples replicação da esteira antiga. Aurelio Saraiva apresentou uma proposta de focar em componentes fundacionais e de plataforma para acelerar Home e beneficiar outros produtos, destacando a necessidade de implementar a renda familiar, ausente na arquitetura atual, e automatizar a validação de laudos de home por meio de cluster. Renato Filippelli sugeriu auxiliar nos ajustes de Person na nova arquitetura e na integração de benefícios em asset ([00:14:15](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.lquxnty5mpgu)) ([00:17:53](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.rjkt7y2vixtv)). Aurelio Saraiva enfatizou que essa abordagem evita depender exclusivamente de decisões assistidas e prepara a base para automatizar a esteira de Home ([00:15:20](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.cx9uv6x45zt0)).

-----

**Estruturação de Asset Transitório e Matrícula de Imóveis para Home**: A estruturação de asset para Home gerou debates sobre como identificar um imóvel único sem exigir o número da matrícula na etapa de simulação, visto que nenhum banco solicita esse dado inicialmente ([00:16:45](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.90e08q3hlpb1)) ([00:19:11](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.qmnxtgeox0d2)). Aurelio Saraiva propôs o conceito de asset transitório, que nasce apenas com o endereço preenchido pelo cliente e é enriquecido posteriormente com o número da matrícula e dados de birô quando a formalização avança ([00:20:24](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.968c4wda22zj)) ([00:22:55](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.bo5sm5ejyi8w)). Renato Filippelli questionou a possibilidade de usar fornecedores externos como FIP ou o backoffice via consultor, e discutiu a cópia de informações a partir de acquisition para asset, assemelhando-se ao modelo utilizado em auto. Aurelio Saraiva confirmou que os dados podem ser copiados para asset, eliminando dependências posteriores com acquisition ([00:19:11](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.qmnxtgeox0d2)) ([00:22:55](https://docs.google.com/document/d/19CE5Av8lmVNjnouEOL-XD-_12GU3emlhKhojyUuUYHY/edit?ouid=108913238464406425154#heading=h.bo5sm5ejyi8w)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=iAT7Kz3ihJNKPZGdfojODxIVOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 25, 2026

## **1:1 — Aurelio Saraiva - Transcrição**

### **00:00:01**

  

**Renato Filippelli:** He.

**Aurelio Saraiva:** E aí?

**Renato Filippelli:** E aí?

**Aurelio Saraiva:** Ei, esse invite vê diferente, hein?

**Renato Filippelli:** É, você viu? É Kon style. Sabe que é KOM?

**Aurelio Saraiva:** Ah, é sim. Tem mais negócio agora aí, mas aí ah, não é? A galera quer usar mais a ferramenta e aí que aí depois a galera foi reclamando que a gente em tecnologia entrega um monte de ferramenta pro time de CX, de operação. Ah, que eles têm que mexer no MDO agora, tem que mexer no retor, tem que mexer no PTO, cara. Mas Pipo coloca 15.000 ferramentas aqui para pra empresa inteira.

**Renato Filippelli:** Não, mas agora vai ser aqui pom não tem mais 15 não É,

**Aurelio Saraiva:** que pô até

**Renato Filippelli:** até a próxima. Mas o a estratégia agora é tudo na equipa.

**Aurelio Saraiva:** mas o que que aqui eu não sei não teve o que que aqui para fazer eh direito é só marcar a agenda.

**Renato Filippelli:** É, todo o feedback vai ser por lá. O Quer Haws vai já foi descontinuado, pelo que eu entendi.

  
  

### **00:07:42**

  

**Aurelio Saraiva:** Ah, tá. Então beleza, ano que vem a gente troca pró ferramenta.

**Renato Filippelli:** Pode ser. Mas tá interessante. O pessoal ali é é novo, né? aqui para uma empresa nova e acho que Acreditas é um dos das empresas que tá ajudando a a construir a ferramenta, pelo que entendi.

**Aurelio Saraiva:** Hum. Vamos ver o que que vai ser disso. É, beleza.

**Renato Filippelli:** Boa. Eh, e aí, como foi de férias? Uma semaninha.

**Aurelio Saraiva:** Ah, uma semaninha, né? Só para dar uma relaxada,

**Renato Filippelli:** Férias entre aspas, né? Que você entrou no slack aí.

**Aurelio Saraiva:** descansada no Slack. Não,

**Renato Filippelli:** Não,

**Aurelio Saraiva:** não entrei. Não entrei.

**Renato Filippelli:** não. Acho que na segunda.

**Aurelio Saraiva:** Ah, é, talvez.

**Renato Filippelli:** Boa, cara. O o pessoal de seguros, o Jonathan e o Put, esqueci o Lid lá falandoos.

**Aurelio Saraiva:** O André não,

**Renato Filippelli:** Hã,

**Aurelio Saraiva:** o o toca.

**Renato Filippelli:** Rafael, Rafael Borges.

**Aurelio Saraiva:** Ah, tá. Ah, beleza. Mas assim, eles queria falar sobre o pessoa jurídica, né, como cliente, né?

  
  

### **00:08:49**

  

**Renato Filippelli:** Isso aí eles mandaram uma mensagem ontem, 5 para 6 da tarde, falando que precisa para quinta-feira os campos na Pérson. Não, eu tô fazendo o estudo aqui e eu tô avaliando o impacto, né, dos eventos, tudo que a gente consome de person. Pelo que eu tô entendendo, a gente já tem a estrutura ali de mindocument.type, né, que já comportaria.

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** Eh, mas eu tô investigando um pouco mais a fundo o que que pode quebrar de consumers eh que escutam esses eventos e não estão preparados para receber esse CNPJ.

**Aurelio Saraiva:** tá. Tecnicamente não deveria quebrar, tá? Eh, por quê? Eh, a gente já existe dois document diferentes, tá? Então, a gente tem um México ali também, tá? O México usa RFC. Por mais que tá em Tenet diferente, a maioria das pessoas não, cara. Eh, dificilmente o alguém tá consumindo tópico ali assim e filtrando pelo Tent. Pouca gente faz isso,

**Renato Filippelli:** Ah,

**Aurelio Saraiva:** tá? E assim, essa é uma suposição,

**Renato Filippelli:** entendi.

**Aurelio Saraiva:** tá?

  
  

### **00:09:48**

  

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** que eu tenho, tá? Só para você considerar aí no no processo, tá? Mas eh não deveria ser um impacto tão grande colocar um CNPJ ali, tá? Eh, de qualquer jeito, eh, eu colocaria e esperaria ver se quebrava alguma coisa, tá? Essa é a verdade. Assim, não dá para para analisar eh 20 consumidores e ver qual que é o impacto, né?

**Renato Filippelli:** Dá sim. O Cláudio tá fazendo isso.

**Aurelio Saraiva:** Hã,

**Renato Filippelli:** Claudinho tá fazendo isso.

**Aurelio Saraiva:** sim, dá, cara. Mas d eh vai me vai o teu token num dia.

**Renato Filippelli:** Boa. Eh, person V1 ou V2 nesse cenário de CNPJ. Eh, eu não, eu não tô muito dentro do fluxo, não sei se quanto contexto você tem.

**Aurelio Saraiva:** Eh, funciona em eh quando você colocar o o ali, tá? Ele vai funcionar tanto para V1 quanto para V2, tá? Não existe distinção. O contrato é o mesmo, né? Eh, o banco de dados basicamente é o mesmo também, tá?

  
  

### **00:10:52**

  

**Aurelio Saraiva:** Então assim, a entidade basicamente é a mesma, tá? O que que eu simplificaria agora? Eu não investiria muito em criar uma entidade específica de pessoa jurídica lá, tá? Eu colocaria só o main document para aceitar eh CNPJ e uma validação baseada em CNPJ, né? Eh, e a razão social e eu usaria aquela aquela estrutura de dados adicionais que tem dentro de parcia, sabe?

**Renato Filippelli:** Sei.

**Aurelio Saraiva:** Sabe que tem uma estrutura de dados adicionais que tem dentro de perto ali, onde tem lá inclusive dados bancários,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** tem mais algumas coisas doméstico também ali,

**Renato Filippelli:** Adicional data,

**Aurelio Saraiva:** né?

**Renato Filippelli:** né?

**Aurelio Saraiva:** Eh, eu colocaria uma razão social ali dentro, tá?

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Porque é só o que a gente precisa e mais o CNPJ, todos os outros campos ali que tem data de nascimento, bá bá, cara, tudo isso aí é opcional, tá? Então não quebraria ninguém. Eu só faria essas duas alterações. Isso permitiria com que eh seguros fossem destravados. Eles conseguiriam criar uma peça com CNPJ associar o o nome o nome da razão social ali, né?

  
  

### **00:11:58**

  

**Aurelio Saraiva:** Eh, e basicamente destrava eles, tá? Numa segunda etapa, faria sentido a gente criar um esquema diferente para de acordo com o tipo de de main document, tá?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Pensando aqui bem alto nível assim para ser o mais simples possível, né?

**Renato Filippelli:** Uhum. Não, fechou. Eh, Missoft a gente usa ainda,

**Aurelio Saraiva:** Não descone foi descontinuado há muito tempo.

**Renato Filippelli:** tá? Eh, eu vi que os CPOS estão arquivados, né, mas as ACL ainda tão e o Claudinho apontou um possível risco de consumo de person nesse projeto. Então, talvez, acho que só eu vou deixar documentado para excluir asas.

**Aurelio Saraiva:** CL. Então manda manda para mim, pede pro Claudinho depois que ele fizer a análise aí mandar o reporte para mim ali no meu slack. Dá uma olhada nisso aí.

**Renato Filippelli:** Boa, cara. É isso. Ã, mas assim, o o pessoal lá, ele eles vão usar person V2 para para consumir as ATIs ou não? Tem que me preocupar no whel list, por exemplo.

**Aurelio Saraiva:** Eh, cara, se eles usar a V1, a V2, não vai fazer muita diferença pra gente aqui, tá?

  
  

### **00:13:17**

  

**Aurelio Saraiva:** Essa é verdade, tá? Não vai fazer muita diferença aí.

**Renato Filippelli:** É,

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** minha preocupação é mais o que que eu preciso mapear de para de aplicação, sabe?

**Aurelio Saraiva:** é, não é porque assim, a aplicação G já é a mesma que tá consumindo hoje, tá? Então, teoricamente ela já tem acesso. Eu não tenho certeza se eles estão usando 100% V1 ou se estão usando V2, tá? Mas eles já estão consumindo. A questão é que chega um cliente eh pessoa física, né? E agora vai chegar um cliente também em pessoa jurídica. Eh, o fluxo é exatamente o mesmo, tá? Então, tecnicamente não muda, não muda, por exemplo, qual que é a aplicação que vai precisar de acesso, qual que é a versão de IPI, né? Teoricamente eles vão usar exatamente o o que ele já tem lá dentro lá, né?

**Renato Filippelli:** Entendi.

**Aurelio Saraiva:** Então, por isso que eu acho que não tem muito impacto nesse sentido, né?

**Renato Filippelli:** Tá bom, beleza. Acho que de dúvidas que eu tinha de ontem para hoje, mas Claudinho eram essas.

  
  

### **00:14:15**

  

**Aurelio Saraiva:** Vamos boa.

**Renato Filippelli:** Fechou, cara. Bom, não é do meu ponto que eu tinha para trazer. É isso. Acho que home, não sei se você tá sabendo, teve umas mudanças aí, né?

**Aurelio Saraiva:** Sei, sei sim. Eu tô agora devendo um uma proposta ali de onde que a gente vai focar o time para fazer algumas coisas de plataforma.

**Renato Filippelli:** Ah, boa. Eu até sugeri pro Ronaldo aí,

**Aurelio Saraiva:** Ja.

**Renato Filippelli:** não, pro Maçã, na verdade, eu mandei um lecto para ele também. Cara, a gente tem person que precisaria ajustar na na nova arquitetura, né? A gente tem benefícios entrando em asset. Acho que vale a pena talvez ajudá-los nessa. E eu não sei o que que você ia falar. Acabei te cortando,

**Aurelio Saraiva:** Não, não,

**Renato Filippelli:** desculpa.

**Aurelio Saraiva:** tranquilo. Eh, não, assim o acho que assim tem algumas coisas de plataforma, mas é eh eu acho que o foco é o que que a gente consegue fazer, algumas coisas fundacionais que vão ajudar a acelerar home e também possa eh de quebra talvez ter algum algum benefício pro restante dos produtos, tá?

  
  

### **00:15:20**

  

**Aurelio Saraiva:** Então não necessaramente como é que a gente destrava home, né, para enquanto o negócio tá eh revendo qual que é a estratégia de de negócio em si, tá? Então assim, eu tenho algumas eu tenho algumas coisas em mentes aqui que a gente precisa construir que é fundacionais, tá? Eh, renda familiar a gente não tem, tá? eh em si a gente eh precisa sair e isso é é tanto importante para autoecity quanto para para homect. Só que home é muito mais crítico, tá? Tem a composição de reino familiar para poder tomar as decisões.

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** A gente teria que ver como que como que a gente automatiza em truste a validação de alguns documentos de laudo de home, tá? Tip, pô, como é que eu acelero o a validação de laudo de forma automatizada e coisas assim através de cruster? Isso daria para conectar na esteira atual, inclusive não precisaria eh fazer uma modernização. A gente poderia já ter o motor de decisão aí, né, em si. Eh, porque isso permitiria com que essas de outras coisas, né, permitiria com que a gente pudesse pensar na esteira de home de uma forma um pouco mais automatizada, porque se eu não tenho esses componentes aqui, a única alternativa é eu recriar esteira inteira ela como como consultor operando tudo, né?

  
  

### **00:16:45**

  

**Aurelio Saraiva:** Ou seja, no final do dia é só decisão assistida, é um monte de decisão assistida do do processo, tá? Então eu acho que que é complicado. Eh, deveria tava focando nesse ponto, né?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** E e eu acho que eet também, tá? Aí asset, a gente precisaria eh como é que eu pego a parte de home, ver o que que tem de dado lá dentro, ver o que que faz sentido ainda, criar uma V2 de ali de V2, não, no caso a V1, né, asset, né, eh, para home. E como é que a gente identifica que é um imóvel único, né, se a gente consegue ter uma chave única para aquele imóvel, né, de garantia, né, eh, assim como a gente fez com com auto também, tá? Eu acho que tem este componente estruturante aí que a gente precisaria pensar como que a gente acelera home, né? Claro, tem as coisas ali, por exemplo, ah, eh, autoect ainda tá usando V, eh, V1 e poderia estar usando V2, né? Tem um asset lá em consignado, mas isso acho que é outra frente lá, né?

  
  

### **00:17:53**

  

**Aurelio Saraiva:** Eu pensaria assim,

**Renato Filippelli:** Então,

**Aurelio Saraiva:** o que que eu consigo fazer eh nesse tempo, nesse intervalo, tá? Eh, que vai ajudar acelerar home, tá? Em si. Essa é a proposta que eu tenho trazido ali pro que eu tô para trazer pro pessoal, tá?

**Renato Filippelli:** Beleza.

**Aurelio Saraiva:** Porque assim, vai voltar, tá? assim, foi só pausado o negócio de modernização, mas ele não foi esquecido, não.

**Renato Filippelli:** Ah,

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** sim.

**Aurelio Saraiva:** ele só foi pausado porque, eh, cara, o negócio não sabe nem o que que eles querem em termos de de de produto de homem.

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Aí, se eles não sabem exatamente o que eles querem, a gente só vai replicar este,

**Renato Filippelli:** Perfeito.

**Aurelio Saraiva:** né? Alto era um pouco diferente, cara. alta a gente de certa forma a gente replicou, né, em si, né, mas ali era outro cenário, a gente tinha outros ganhos, né, absurdo, né, e é o e a galinha dos ovos de ouros acredita, né?

**Renato Filippelli:** Mhm. Boa. Na questão do asset, eh, acho que minimamente a gente de fato estruturar algo pensando em, eh, numa versão confiável, né, tanto consultor quanto algum fornecedor externo.

  
  

### **00:19:11**

  

**Renato Filippelli:** Eu acho que isso a gente minimamente conseguiria estruturar, mas eu tenho dúvida se de fato a gente tem algum fornecedor externo que atenda a gente como FIP, por exemplo, enfocar, sabe? comparado a alta,

**Aurelio Saraiva:** Eh, não sei.

**Renato Filippelli:** senão a gente deixar no no backoffice mesmo, estruturar uma entidade de matrícula na via consultor. Acho que poderia nascer assim, já que a gente não tem essa definição.

**Aurelio Saraiva:** Sim. É, o ponto é é como é que a gente identifica que é um imóvel desde o começo do lador, né? Eh, alto que recebe a placa, né? A pessoa coloca a placa lá, não consegue nem fazer uma simulação se não botar a placa, né? É carro zero, né? Mas fazer assim, perguntar qual que é a matrícula do seu imóvel. p\*\*\*, faço mínima ideia.

**Renato Filippelli:** É, mas aí é é mais negócio, né? Talvez pedir antes, talvez tentar, sei lá, com algum birô ou alguma solução que busque algo para eh essa matrícula, um range de matrículas, não sei.

**Aurelio Saraiva:** É, ó, só o F da vida.

  
  

### **00:20:24**

  

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** Mas a é que é eu acho que talvez o que precisa evoluir ali em asset pra gente ter um asset único, né? É que eu acho que a gente deveria de alguma forma pensar em seguir talvez com um transitório, tá? Em algum momento ele se convertir de um asset eh real, né? O que que eu vou transitório? Transitório é porque eu não tenho matrícula, né? Pedir a matrícula desde o começo, né? Eu não, eu vou, ninguém vai fazer simulação, né? Eh, e aí é em algum momento que a pessoa motou a simulação, eu tenho que converter aquele asset em um asset agora único, né, dentro da estrutura, né? Não sei, né? Tem que faço nem ideia

**Renato Filippelli:** A gente estuda, a gente estuda eh concorrentes ou mercados sobre isso. Você sabe dizer?

**Aurelio Saraiva:** o Sim. área de negócio deve ter aí do a Rebeca lá deve ter esse essa questão, né? O ponto é que assim eh eu já fiz financiamento, cara, e ninguém pede a matrícula do envolve para fazer simulação, né?

  
  

### **00:21:35**

  

**Aurelio Saraiva:** Nenhum banco, né? Eles pedem endereço, né?

**Renato Filippelli:** Mas será que eles conseguem por de trás ou de fato é depois?

**Aurelio Saraiva:** Não, eles pegam só pelo endereço e depois eh eh vem depois quando recebe a matrícula do imóvel, né?

**Renato Filippelli:** Uhum. No documento de fato.

**Aurelio Saraiva:** Aí documento, aí eles começam a fazer a formalização e validação documental, né?

**Renato Filippelli:** Nesse cenário, faz sentido ter ass antes se não tem ele confirmado ou não seria de fato depois desses dados se materializar um asset?

**Aurelio Saraiva:** Eh, sim e não, né? Eh, assim, sim, faria sentido talvez não ter um acert. Eh, mas eu teria que criar uma outra entidade. Vou ter que ter algum local para armazenar isso, certo? E aí me parece ruim, sabe? Mais uma entidade. Aí eu vou ter que vincular isso a à LAP, né? Eu não consigo nem vincular direito a LAP, né? Eh, eh, mas talvez, mas assim, mas faz mais sentido talvez eu ter essa informação suja dentro de de asset, né? Eh, em algum momento eu converto ela numa, num asset durante o processo, né?

  
  

### **00:22:55**

  

**Renato Filippelli:** ele nascer o endereço e depois evoluir.

**Aurelio Saraiva:** É,

**Renato Filippelli:** Eh

**Aurelio Saraiva:** ele nascer só com endereço, né? E aí depois do momento que eu tenho a matrícula, eu consigo puxar birô, outras informações, né? Aí eu enriqueço e aquele asset passa a não ser um asset, digamos assim, transitório, ele passa a ser um asset real, né? Porque até aquele momento só tem endereço, né? Eu não sei nem quem que é proprietário desse desse imóvel.

**Renato Filippelli:** Hoje essas informações estão no leador, ela no inquisition, né?

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** Só que ele ele é fixo, né? Não é a gente não consegue editar. Você vê cenários que nesse antes de ter de fato a matrícula, um asset com matrícula, é eh tem opção de editar o endereço que o cliente preencheu,

**Aurelio Saraiva:** Não. No.

**Renato Filippelli:** não poderia pegar de acquisition. Что? Ou você acha que isso é um acoplamento que vai ser ruim mais para frente?

**Aurelio Saraiva:** Não, eu ten eu posso ter uma cópia, eu faço uma cópia para asset, eu posso até ler aquisition para pegar as informações, mas é eh mas assim, eu fiz só uma cópia e depois da al em diante ela não tem mais a dependência o que que existe, né? Assim como a gente faz com com alto, né? A gente copia os dados, ele não tem mais dependência com que existe, né?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Cara,

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** eu vou precisar ir que eu tenho que eh Não,

**Renato Filippelli:** Beleza. Desculpa.

**Aurelio Saraiva:** não, tranquilo. Eh, eu preciso lá para negócio da escolinha da minha filha,

**Renato Filippelli:** Fechou.

**Aurelio Saraiva:** vai ter reuniãozinha lá.

**Renato Filippelli:** Valeu.

**Aurelio Saraiva:** Espera que eles bote umas cadeiras decentes não, cadeira de criança.

**Renato Filippelli:** Beleza. Fallou.

**Aurelio Saraiva:** Valeu aí,

  
  

### **A transcrição foi encerrada após 00:24:56**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr