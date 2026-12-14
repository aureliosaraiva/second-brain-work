# ð Observações  

 abr. 24, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MjRUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?usp=drive_web&tab=t.6amjpnfnq03) 

  
  

### Resumo

A reunião cobriu atualizações de desempenho da Altofim e da Acreditas, com discussão sobre potencial de crescimento do mercado de carros usados, além de revisões técnicas e resolução de problemas de staging e biometria.  
  
**Desempenho da Altofim e Mercado**  
Os participantes analisaram o sucesso do primeiro contrato pago com análise automática na Altofim, celebrando a contribuição passada para esse sistema. A análise do mercado de carros usados no Brasil revelou um potencial de crescimento gigantesco para a empresa.  
  
**Revisões e Ajustes Técnicos**  
Luiz Morais finalizou revisões de 2 PRs e ajustou métricas com o Copilot, enquanto Thiago Lobo Da Silva atualizou repositórios para validação do stage com trust events. Decidiu-se priorizar o spike da Único para desbloquear atividades futuras, como as telas de comprovantes.  
  
**Biometria e Métricas de Frontend**  
Foi identificado um aumento nos erros de 'erro na captura de biometria' no DataDog, provavelmente originado do SDK, e Thiago Lobo Da Silva se comprometeu a investigar a causa. Erika Miwa Takahama solicitou a inclusão de métricas de frontend no spike atual para fins de validação, algo que será verificado por Luiz Morais.

  
  

### Próximas etapas

  - \[Luiz Morais\] Preparar Evidências: Preparar evidências do problema de staging; passar evidências para teste.
  - \[Luiz Morais\] Acelerar Spike: Zerar questão do staging da Único; acelerar trabalho no spike.
  - \[Luiz Morais, Thiago Lobo Da Silva\] Analisar Reboots: Analisar reboots excessivos no pod para aumentar resiliência; identificar melhorias possíveis.
  - \[Luiz Morais\] Revisar Trust: Revisar PR no repositório trusth solicitado; aprovar submissão para produção.
  - \[Luiz Morais\] Definir Métricas: Anotar necessidade de métricas de frontend para validação; perguntar diretamente a Erika sobre tipos de métricas.
  - \[Thiago Lobo Da Silva\] Atualizar Repositório: Atualizar repositório faltante relacionado à feature em code review; replicar a árvore de arquivos.
  - \[Thiago Lobo Da Silva\] Testes Stage: Verificar testes de stage com afinco hoje; iniciar a execução desta tarefa.
  - \[Thiago Lobo Da Silva\] Investigar Biometria: Puxar investigação do erro na captura de biometria (SDK/câmera); responder dúvidas de Erika sobre métricas.

  
  

### Detalhes

  - **Assuntos Iniciais e Feriado**: A conversa começou com cumprimentos e uma breve discussão sobre a semana de trabalho, que foi curta devido ao feriado, mas parecia ter durado mais tempo. Thiago Lobo Da Silva emendou o feriado, enquanto Erika Miwa Takahama trabalhou na segunda-feira devido à demanda de trabalho ([00:00:00](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.ar9hbd8qre99)). Eles notaram que o calendário de emendas na empresa não é claro, mas Thiago Lobo Da Silva aproveitou as "regras do jogo" para emendar, notando que a Altofim, onde trabalhavam antes, não costumava parar completamente nesses períodos ([00:01:27](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.eu4l0e78si1k)).
  - **Atualizações e Desempenho da Altofim**: Erika Miwa Takahama e Thiago Lobo Da Silva comentaram sobre o desempenho da Altofim, que alcançou 4.2 ontem. Erika Miwa Takahama mencionou que um colega da área de formalização havia compartilhado o sucesso do primeiro contrato pago com análise automática na Altofim. Eles expressaram satisfação por terem contribuído para o desenvolvimento desse sistema e Erika Miwa Takahama ainda acompanha as \*releases\* da Altofim ([00:02:16](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.z49jtwoixwgj)).
  - **Análise de Mercado e Potencial de Crescimento**: Os participantes discutiram um dado de que 10.000 carros usados são vendidos por dia no Brasil ([00:03:12](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.oriqwkjj93o5)). Eles estimaram que a participação da empresa no mercado endereçável (São Paulo, Minas) era de cerca de 1%, mas no mercado total era menor, indicando um potencial gigantesco para aumento ([00:04:17](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.rorpya6wibtz)). Henrique Luiz Sousa questionou sobre o modelo de negócios da Altofim, e Thiago Lobo Da Silva explicou que a plataforma atende lojistas de multimarcas usados, mas a ideia é que a Acreditas intermedeie transações entre pessoas físicas, onde a CC também é multibanco ([00:05:33](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.ld6bbvrqtoe2)).
  - **Atualizações de Luiz Morais (Revisões e Staging)**: Luiz Morais detalhou as revisões que realizou, finalizando sugestões para dois \*Pull Requests\* (PRs) e ajustando métricas com o auxílio do Copilot. Eles estão aguardando a revisão dos ajustes do PR, mas Thiago Lobo Da Silva já aprovou o \*trust\*. Luiz Morais também fez testes locais para resolver um problema de \*staging\* na Único, e está preparando evidências para passar para eles, além de ter participado de uma \*call\* com o pessoal da Paul Hendes e criado slides ([00:07:16](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.aoke09hvjohs)).
  - **Discussão sobre Métricas de Frontend e Spikes**: Erika Miwa Takahama questionou se o \*spike\* atual incluiria métricas de \*frontend\*, pois isso seria importante para validação. Luiz Morais disse que não haviam discutido isso, mas anotaria para verificar a possibilidade de inclusão no \*spike\* ou a criação de um separado ([00:08:57](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.jg8wpg518bgh)). Luiz Morais fará contato direto com Erika Miwa Takahama para entender o tipo de métricas desejadas e, se necessário, discutir com a equipe na próxima \*daily\* ([00:10:09](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.1rxto0q1kt2e)).
  - **Atualizações de Thiago Lobo Da Silva (PRs e Validação de Staging)**: Thiago Lobo Da Silva relatou que o \*stage validation\* estava sendo testado com \*trust events\* no \*staging\*, mas faltava atualizar o repositório 'Loan formalization auto refim'. Após a atualização, o \*Payload\* conseguiu pegar o \*Application ID\*, e a ordem de \*deploy\* seria \*events\* primeiro, seguido pelos outros dois repositórios ([00:10:09](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.1rxto0q1kt2e)). Thiago Lobo Da Silva explicou que cada \*card\* resultou em três PRs em repositórios diferentes (events, formalization), e eles decidiram manter a organização atual, pois o último PR foi simples ([00:11:24](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.umdwxaffotgo)).
  - **Problemas de Resiliência do Pod**: Luiz Morais informou que o \*pod\* tem sofrido muitos \*reboots\* para aumentar a resiliência, o que tem interrompido o evento. Henrique Luiz Sousa sugeriu que uma análise seria valiosa para tentar melhorar essa situação. Luiz Morais expressou o desejo de finalizar a tarefa da Único antes de se concentrar no \*spike\*, e Henrique Luiz Sousa concordou em priorizar o \*spike\* da Único para desbloquear atividades futuras, como as telas de comprovantes ([00:13:02](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.1a30pw247bf6)).
  - **Análise de Erros de Biometria no DataDog**: Erika Miwa Takahama levantou uma questão sobre métricas do DataDog, observando um aumento nos erros de "erro na captura de biometria". Thiago Lobo Da Silva e Luiz Morais concordaram que o erro provavelmente vinha do \*Software Development Kit\* (SDK). Thiago Lobo Da Silva se comprometeu a verificar se o erro ocorria quando o uso da câmera não era autorizado, pois ele se lembrava de um comportamento semelhante na Altofim ([00:15:21](https://docs.google.com/document/d/1ys4YRkKO6cVaa-YV3s4oZxU5A92mIMhqDwv6YmR0WSE/edit?ouid=108913238464406425154#heading=h.dy53l8wmz98q)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=MvOtI1bNQrp4_KhYrzpRDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 24 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Так.  
**Erika Miwa Takahama:** Bom dia.  
**Thiago Lobo Da Silva:** tá me ouvindo? Bom dia. Tudo bem?  
**Erika Miwa Takahama:** Tudo bom?  
**Thiago Lobo Da Silva:** Tudo certo por aí?  
**Erika Miwa Takahama:** Tudo certo também. Glória a Deus. É sexta-feira não aguento mais.  
**Thiago Lobo Da Silva:** Nossa, essa semana foi curta, mas parece que foi todos os  
**Erika Miwa Takahama:** Nossa, parece,  
**Thiago Lobo Da Silva:** dias.  
**Erika Miwa Takahama:** né? Eu também acho bizarro isso.  
**Thiago Lobo Da Silva:** Sei se é a ressaca que a gente veio do feriado, sei lá.  
**Erika Miwa Takahama:** Pode ser. Nossa, mas foram três dias intensos.  
**Thiago Lobo Da Silva:** Eu  
**Erika Miwa Takahama:** Você trabalhou segunda-feira ou você emendou?  
**Thiago Lobo Da Silva:** emendei.  
**Erika Miwa Takahama:** Delícia. Eu trabalhei,  
**Thiago Lobo Da Silva:** E você?  
**Erika Miwa Takahama:** eu precisava trabalhar. Tava corrido as coisas  
**Thiago Lobo Da Silva:** Ah, tá. Então eu fiquei na dúvida porque o Henrique não fal tava tava de férias,  
**Erika Miwa Takahama:** aqui.  
   
 

### 00:01:27

   
**Thiago Lobo Da Silva:** óbvio, mas tava lá no calendário oficial que era emenda, né?  
**Erika Miwa Takahama:** É que eu nunca entendo o que que acontece com a as emendas aqui no na  
**Thiago Lobo Da Silva:** Aí,  
**Erika Miwa Takahama:** Acreditas, que às vezes a galera fala:  
**Thiago Lobo Da Silva:** então,  
**Erika Miwa Takahama:** "Não, você tem que conversar com a liderança". Às vezes, tipo, ninguém fala nada. Eu fiquei: "Ai, mas sei lá".  
**Thiago Lobo Da Silva:** é, então desde quando eu entrei em Altofim lá era sempre conversado, né? Tipo, nunca paramos emenda totalmente, nunca e nunca teve calendário oficial dizendo para emenda.  
**Erika Miwa Takahama:** É,  
**Thiago Lobo Da Silva:** Aí nesse tava dizendo que era emenda, então eu aproveitei as regras do  
**Erika Miwa Takahama:** é isso.  
**Thiago Lobo Da Silva:** jogo.  
**Erika Miwa Takahama:** Eu nem lembro se eu vi o esse calendário.  
**Thiago Lobo Da Silva:** Mas eu lembro que ao Tofin nunca nunca parava todo mundo, né,  
**Erika Miwa Takahama:** É, tinha uma um revezamento, né? Verdade.  
**Thiago Lobo Da Silva:** cara?  
**Erika Miwa Takahama:** Nossa. É  
   
 

### 00:02:16

   
**Thiago Lobo Da Silva:** Inclusive você viu,  
**Erika Miwa Takahama:** isofim.  
**Thiago Lobo Da Silva:** não sei se você acompanha ainda, né? Masfim bateu 4.2 ontem,  
**Erika Miwa Takahama:** Sério? Nossa, eu eu tava numa reunião com,  
**Thiago Lobo Da Silva:** mano.  
**Erika Miwa Takahama:** não sei se você sabe o core de formalização de autoe equity e aí ele tava falando que eh teve o primeiro contrato pago que foi feita análise automática em autofim.  
**Thiago Lobo Da Silva:** Que legal,  
**Erika Miwa Takahama:** Aí ele tava falando que tava uma pressão muito grande em autoepec para fazer isso acontecer também, né? Aí eu fiquei, nossa, que orgulho,  
**Thiago Lobo Da Silva:** que orgulho nosso ajudamos,  
**Erika Miwa Takahama:** a gente batalhou bastante com esse negócio.  
**Thiago Lobo Da Silva:** ajudamos a criar esse filho aí,  
**Erika Miwa Takahama:** Exato. Agora nosso filho tá do mundo assim,  
**Thiago Lobo Da Silva:** né?  
**Erika Miwa Takahama:** já tá indo paraa faculdade.  
**Thiago Lobo Da Silva:** Bom dia, Henrique.  
**Erika Miwa Takahama:** Bom dia.  
**Thiago Lobo Da Silva:** Beleza,  
**Erika Miwa Takahama:** É isso.  
**Henrique Luiz Sousa:** B  
**Erika Miwa Takahama:** Mas às vezes eu acompanho ainda coisa de alto fim.  
   
 

### 00:03:12

   
**Erika Miwa Takahama:** Eu tô naquele de eh releases.  
**Thiago Lobo Da Silva:** releases. Eu vi que lançaram coisa nova ontem  
**Erika Miwa Takahama:** É,  
**Thiago Lobo Da Silva:** mesmo.  
**Erika Miwa Takahama:** aí às vezes eu apareço lá para ver  
**Thiago Lobo Da Silva:** Nossa, mas 4.2 é muita coisa. Acho que é o maior número que eu vi desde que  
**Erika Miwa Takahama:** bastante coisa  
**Thiago Lobo Da Silva:** acompanha.  
**Erika Miwa Takahama:** mesmo. comoscopia, finalmente. Agora tá em produção. Não aguentava mais ver esse  
**Thiago Lobo Da Silva:** Não. Nossa, eu vi um eu vi um dado que eu não sei se é verdade,  
**Erika Miwa Takahama:** negócio.  
**Thiago Lobo Da Silva:** que eu ouvi alguém dizendo tipo num vídeo do YouTube assim, que no Brasil são vendidos 10.000 carros por dia.  
**Erika Miwa Takahama:** 10.000.  
**Thiago Lobo Da Silva:** 10.000 com carros usados por dia.  
**Erika Miwa Takahama:** Caramba, 10.000 bastante por é muito carro,  
**Thiago Lobo Da Silva:** Bastante coisa.  
**Erika Miwa Takahama:** né? É, deve ser o quê? 80% em São Paulo esse negócio.  
   
 

### 00:04:17

   
**Erika Miwa Takahama:** Tá tudo aqui.  
**Thiago Lobo Da Silva:** É tipo  
**Erika Miwa Takahama:** Ai, ai.  
**Thiago Lobo Da Silva:** isso,  
**Henrique Luiz Sousa:** Quanto será que passa por aqui? 1% será menos  
**Thiago Lobo Da Silva:** menos. Acho que fica 0,60,  
**Erika Miwa Takahama:** Será?  
**Henrique Luiz Sousa:** ainda.  
**Thiago Lobo Da Silva:** 0,70%.  
**Erika Miwa Takahama:** Amen.  
**Henrique Luiz Sousa:** Tem um potencial gigantesco, então, para aumentar, hein?  
**Thiago Lobo Da Silva:** né? Mas é mais ou menos isso mesmo. Acho que no final do mês lá, pelas métricas que tinha, a gente ficava com 1% do mercado total, né? Mas no mercado endereçável, né? Que é onde acreditos atua, né? São Paulo, Minas,  
**Henrique Luiz Sousa:** Ah, tá. Eu não sabia que não era todo o Brasil, não.  
**Thiago Lobo Da Silva:** não  
**Erika Miwa Takahama:** Norte, a gente nem vai. Norte, nordeste é bem difícil. Yeah.  
**Thiago Lobo Da Silva:** é?  
**Henrique Luiz Sousa:** Hum. Mas aí em o o que o que é feito exatamente, né, em lá em Alto Fim, eles intermediam o processo de de venda entre pessoas e estabelecimentos.  
   
 

### 00:05:33

   
**Thiago Lobo Da Silva:** é plataforma do do de um logista de multimar usado,  
**Henrique Luiz Sousa:** pro logista.  
**Thiago Lobo Da Silva:** né, assim,  
**Henrique Luiz Sousa:** Ah, entendi,  
**Thiago Lobo Da Silva:** é aí a aprovação de cadastro das pessoas,  
**Henrique Luiz Sousa:** entendi.  
**Thiago Lobo Da Silva:** né, do veículo.  
**Henrique Luiz Sousa:** E o sítio C também entra lá.  
**Thiago Lobo Da Silva:** É, mas eh aí a ideia é ser acreditas intermediano, mas entre pessoas físicas,  
**Erika Miwa Takahama:** É,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** mas a CC também é multibanco,  
**Thiago Lobo Da Silva:** né?  
**Erika Miwa Takahama:** então não é só acreditas, tem outros bancos que podem financiar também. Amen.  
**Henrique Luiz Sousa:** Ah,  
**Thiago Lobo Da Silva:** É.  
**Henrique Luiz Sousa:** tá.  
**Luiz Morais:** Bom dia. Bom dia, pessoal.  
**Henrique Luiz Sousa:** Bom dia,  
**Thiago Lobo Da Silva:** Bom  
**Henrique Luiz Sousa:** Ja.  
**Thiago Lobo Da Silva:** dia,  
**Luiz Morais:** Vou compartilhar aqui.  
**Thiago Lobo Da Silva:** beleza.  
**Luiz Morais:** Pronto. Acho que ontem começou por Thiago, né? Vou inter a ordem  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** hoje. Ã, cadê essa janelinha? Ontem tinha uns prs em aberto ainda.  
   
 

### 00:07:16

   
**Luiz Morais:** Eu fiz as sugestões, esses dois PRs e finalizei ele. Essa das métricas aqui também eh fez a os ajustes, sugestões, essas coisas que aparecem com Pilot. Eh, está em aberto ainda. Tô esperando a revisão. Mais tá Thiago já aprovou aqui, né, Thaago? Beleza. Vou vou passar ele também. Eh, essa questão aqui do problema do stage, eu fiz os testes locais para pegar o o encrypted que tem que passar para lá para eles para fazer um teste lá. Eh, tá faltando gerar o token. Teve uma situação. Vou preparar o as evidências aqui, passar para ele. Não passei ainda porque eu tava respondendo umas perguntas de chat. Lá para cá também. acompanhei os chats, desculpe. O Slack agora mesmo tava respondendo uma uma situação lá que o Renato tinha passado, Felipe. E de ontem, depois da última dele, eu fiz isso. Além disso, teve uma call com aquele pessoal da Paul Hendes. Claro, Henrique, para passar para eles lá qual seria a proposta. E eu tirei um tempo também para criar alguns slides. Eu vou te mostrar também, passar o link aí para você ver,  
   
 

### 00:08:57

   
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** acompanhar. Então, ontem foi hoje, me perdoe, ontem foi isso. Até a próxima dele eu vou correr para zerar essa questão do staging de da Único e tentar acelerar esse spike. Minha parte foi isso. Pois deles.  
**Thiago Lobo Da Silva:** Bom,  
**Erika Miwa Takahama:** Posso só perguntar um negócio sobre o Spike?  
**Thiago Lobo Da Silva:** Да.  
**Erika Miwa Takahama:** Perdão. É, eu não lembro, eu posso até dar uma olhada depois, mas é, eu não lembro se a gente inclui alguma coisa sobre métricas de fronte pra gente dar uma olhada ou se isso seria separado.  
**Luiz Morais:** A gente não falou disso ainda, mas eu vou já deixar anotado aqui porque é realmente vai ser importante até mesmo pra gente validar. D,  
**Erika Miwa Takahama:** Eh,  
**Luiz Morais:** né?  
**Erika Miwa Takahama:** se se você achar que for melhor separar, você cria uma outra spike mesmo. a gente pode ver depois assim, mas só pra gente não esquecer de ver esse ponto.  
**Luiz Morais:** Uhum. Pronto. Em direct, eu vou te perguntar que tipo de métricas você tá pensando, só para ver se já tem relação com esses ficou, seria diferente.  
   
 

### 00:10:09

   
**Luiz Morais:** E aí qualquer coisa depender do que você falar, na próxima dele a gente fala aqui com o pessoal.  
**Erika Miwa Takahama:** Tá bom. Beleza.  
**Thiago Lobo Da Silva:** Beleza. Eh, esse que tá em rit aí, ã, que é stage validation, né, que é o low application id no document inestion. Eh, ontem a gente tava, eu tava testando aqui já com trust events em stage, mas faltou atualizar o repositório de Lowan formalization auto refim. Ele intermedia ali,  
**Luiz Morais:** Ah.  
**Thiago Lobo Da Silva:** né, e recebe o evento também. Então, precisava atualizar o arquivo nesse cara. A coisa bem simples, subir lá. Aí fiz os testes ontem, mais paraa noite hoje, e aí sim o Pelad pegou o application ID, então já subi na ordem. Então a ordem tem que ser events primeiro, né? E depois os outros dois repositórios são invitá em prod. Eu tô só aguardando o o Luiz dá uma olhada no trusth, né, que tá com change se requested aí passa para prod, mas tá testado. E aí tô fazendo a mesma coisa no outro que tá em code review ali.  
   
 

### 00:11:24

   
**Thiago Lobo Da Silva:** Eh, vou atualizar o o repositório que falta também, mas é basicamente a mesma coisa. Ã, os já foram criados, que é o o application no biometric análisis performance de V2.  
**Luiz Morais:** Acabou sendo três PRs para cada um desse card, não foi? Thagão, são em três repositórios diferentes, no events,  
**Thiago Lobo Da Silva:** Isso.  
**Luiz Morais:** no formalization. Nesse caso seria um card para cada porque acabou atuando em três repositórios.  
**Thiago Lobo Da Silva:** Hum. É, talvez colocar ali em cima também, porque o último foi bem simples, né? Foi só replicar o árvore lá. O mais complexo mesmo foi Trust que a gente teve que inserir ali no nos nas funções, né? Mas acho que para deixar assim também, não sei. E aí eu peguei esse também do testes stage ali para verificar com mais afinco hoje e começar a tocar esse cara aí.  
**Luiz Morais:** Beleza.  
**Thiago Lobo Da Silva:** sem impedimentos.  
**Luiz Morais:** Poz deles, pessoal.  
**Henrique Luiz Sousa:** Acho que  
**Luiz Morais:** Não, né?  
**Henrique Luiz Sousa:** não.  
**Luiz Morais:** Beleza.  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Valeu então pessoal.  
   
 

### 00:13:02

   
**Luiz Morais:** desculpa falar depois do am, mas tá tendo muito reboot no no podem para aumentar a resiliência, porque às vezes quando acontece reboot ele não entrega o evento. Aí eu passei lá pro card de compones. Se acho que não tiver certo, não. Tá OK. Eh, mas só para só para falar aqui também que tá tendo muito reboot, né? O pessoal mesmo que tá fazendo o teste do nova da nova esteira aí direto tá sendo interrompido.  
**Henrique Luiz Sousa:** Cara, acho que vale uma análise assim em cima disso, ver o que que a gente consegue melhorar, né?  
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** É isso.  
**Luiz Morais:** eu vou só tentar zerar essa essa da porque eu tô com muita coisa em aberta.  
**Henrique Luiz Sousa:** É isso.  
**Luiz Morais:** E aí, pego  
**Henrique Luiz Sousa:** Boa, boa,  
**Luiz Morais:** aí?  
**Henrique Luiz Sousa:** cara. Ã, acho que pode deixar ela no essa tarefa, Luiz. Quem se liberar primeiro, puxa. Não, não precisa ser você especificamente, não, tá? Se o Thiago ficar livre antes também, ele pode dar uma olhada.  
**Luiz Morais:** Boa. Eu tava até pensando em deixar mesmo tudo para tu, Thago, porque para tentar focar logo nesse spike, porque senão ele vai ficar se estendendo muito e daqui a pouco você vai precisar de tesque para puxar, né?  
   
 

### 00:14:22

   
**Luiz Morais:** Aí eu vou voltar para o Dou e te passo o contexto,  
**Thiago Lobo Da Silva:** Uhum.  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** viu?  
**Thiago Lobo Da Silva:** Tá bom.  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** esse eh eu falei que eu não tinha um pós dele, mas esse esse seria um pós dele que eu tava esquecendo.  
**Thiago Lobo Da Silva:** Perfeito.  
**Henrique Luiz Sousa:** É, realmente e prioriza o Spike. O Luiz eh finaliza essa da único que você tá agora, mas a gente precisa desse spike pra gente desbloquear as próximas atividades, né? H, as telas eh dos comprovantes dependem dele. Então, é, eh, vale sim a gente tentar o quanto antes concluir e já refinar os as as tarefas dele pra gente ter eh um um pequeno backlog aí de atividades.  
**Luiz Morais:** Perfeito. Boa.  
**Erika Miwa Takahama:** Eh,  
**Luiz Morais:** Tô precisando mesmo.  
**Erika Miwa Takahama:** eu tenho dúvidas, perdão, a gente falou de não pós dele, né? Mas tá aí falando um monte.  
**Luiz Morais:** Focus.  
**Erika Miwa Takahama:** Eh, eu só queria tirar uma dúvida, gente, que eu tava dando uma olhada nessas métricas aqui do data Dog e eu vi que um erro aqui de fronte, né?  
   
 

### 00:15:21

   
**Erika Miwa Takahama:** E eu vi que esse erro aqui de erro na captura de biometria, ele tá crescendo mais e esse daqui tá diminuindo cada vez menos. Eh, o que que era esse erro aqui? Erro na captura da biometria. Vocês lembram?  
**Luiz Morais:** Ah, não lembro de cabeça, mas eu acho que é alguma coisa de fronte entre o SDK,  
**Thiago Lobo Da Silva:** É, vem do SDK esse esse problema.  
**Luiz Morais:** é, entre o SDK e alguma coisa que acontece no front ainda, mas eu vou verificar lá e que e passo no Slack aqui no canal.  
**Thiago Lobo Da Silva:** Eu acho,  
**Erika Miwa Takahama:** C.  
**Thiago Lobo Da Silva:** eu acho que não tenho certeza, vou verificar também, mas esse erro ele vem quando não tá autorizado o uso da  
**Erika Miwa Takahama:** A câ a acessa câmera.  
**Thiago Lobo Da Silva:** Isso eu vou ter eu vou gerar uma biometria aqui e  
**Erika Miwa Takahama:** Ah, pode ser. Tá.  
**Thiago Lobo Da Silva:** testar, mas pela minha lembrança, porque eu testei muito em Altofim também tinha isso. Quando você não autoriza, ele ele dá o  
**Erika Miwa Takahama:** Entendi. Pode ser mesmo.  
**Thiago Lobo Da Silva:** e  
**Erika Miwa Takahama:** Verdade.  
**Henrique Luiz Sousa:** Tá, só pra gente não ter duas pessoas olhando.  
**Erika Miwa Takahama:** Tá  
**Henrique Luiz Sousa:** Então, Thago, puxa essa parte para tirar dúvida da Érica.  
**Thiago Lobo Da Silva:** beleza, vou girar aqui.  
**Erika Miwa Takahama:** bom. Obrigada.  
**Luiz Morais:** Beleza.  
**Henrique Luiz Sousa:** Boa.  
**Thiago Lobo Da Silva:** Valeu,  
**Erika Miwa Takahama:** É isso, então.  
**Henrique Luiz Sousa:** É isso aí. Valeu, gente.  
**Erika Miwa Takahama:** Obrigada,  
**Luiz Morais:** Valeu,  
**Erika Miwa Takahama:** gente. Tchau.  
**Luiz Morais:** pessoal. Aqui, ó. Yeah.  
   
 

### A transcrição foi encerrada após 00:16:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr