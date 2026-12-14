# ð Observações  

 7 de abr. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MDdUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.7ixzy0edglsm) 

  

### Resumo

Revisão das licenças do Cloud e das estratégias de contexto do modelo, com foco na padronização das customizações do mini app via objeto options.  
  
**Status da Licença Cloud**  
Foi discutida a próxima rodada de licenças para Cloud Code e Cloud Cork, com a confirmação de que esta será a ferramenta da empresa. A liberação das licenças está ocorrendo gradualmente, sendo resolvida automaticamente em 50 MacBooks.  
  
**Estratégias de Contexto e Latência**  
O uso de uma grande janela de contexto no Cloud (1 milhão de tokens) aumenta a latência e reduz a precisão, necessitando de engenharia de contexto. Estratégias como Discovery Context e Context Loading podem reduzir o tempo de processamento de 30 para 5 minutos.  
  
**Padronização da Customização de Mini App**  
A equipe decidiu padronizar a customização do mini app agrupando opções sob um objeto 'options', evitando parâmetros confusos. A implementação dessa padronização ocorrerá durante a migração dos micro-frontends para o monorepo de componentes.

### Detalhes

  - **Inscrição para Cloud Code/Cork**: Henrique Luiz Sousa perguntou a Thiago Lobo Da Silva se eles tinham feito a inscrição para usar o Cloud Code ou Cloud Cork, que concede a licença para as ferramentas. Thiago Lobo Da Silva não fez a inscrição, mas usa o modelo Copilot, mencionando que o prazo era até o dia 4 ([00:00:00](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.4c3t74831d7)). Henrique Luiz Sousa indicou que o Cloud provavelmente será a ferramenta da empresa e que haverá uma próxima rodada de licenças, já que o limite inicial era de 200 ([00:04:52](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.zfaaspjbl3di)).
  - **Status da Liberação da Licença Cloud**: Luiz Morais relatou que a licença ainda não estava liberada para ele, pois estava enfrentando um problema que foi reportado no canal. Eles mencionaram que o problema de liberação está sendo resolvido automaticamente nos primeiros 50 MacBooks e que a liberação está ocorrendo gradualmente. Luiz Morais está lendo a documentação do Cloud, destacando o novo recurso de configurações "settings" ([00:04:52](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.zfaaspjbl3di)).
  - **Estratégias de Engenharia de Contexto para Modelos Grandes**: Luiz Morais compartilhou que o uso da grande janela de contexto do Cloud (1 milhão de tokens) pode reduzir a eficiência e a precisão do próximo token, apesar de evitar o problema de "context overflow" ([00:06:02](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.7otf4m5ouico)) ([00:08:05](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.my1ha46spy05)). Eles destacaram a importância de estratégias de engenharia de contexto para melhorar a assertividade e reduzir a chance de o modelo "alucinar". Thiago Lobo Da Silva notou que o Copilot tem um limite de 200.000 tokens, enquanto o Cloud oferece 1 milhão, o que resulta em tarefas complexas levando até 40 minutos para serem processadas ([00:07:14](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.1z9l7bbt54gh)).
  - **Latência e Otimização do Contexto**: Luiz Morais explicou que uma janela de tokens muito grande aumenta a latência e que abordagens como "Discovery Context" (descoberta de contexto dinâmica) e "Context Loading" (carregamento de contexto) ajudam a melhorar isso ([00:08:05](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.my1ha46spy05)). Essas estratégias permitem o uso da mesma quantidade de informação, mas através de arquivos separados que carregam sob demanda (ou RAG), o que pode reduzir o tempo de processamento de meia hora para 5 minutos ([00:09:20](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.i2xkjrhfn6dl)).
  - **Atualizações e Tarefas Pendentes (Luiz Morais)**: Luiz Morais detalhou suas tarefas, incluindo o envio de atualizações para \*code review\* referentes à chamada da Microsoft no kit e à biometria. Eles mencionaram que a tarefa de documentoscopia está pronta, mas precisa de um ajuste devido a um conflito no México. Eles também parametrizaram o ícone do fluxo de documentoscopia e adicionaram um JSON Cloud à classe de \*request\* da CAP ([00:09:20](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.i2xkjrhfn6dl)).
  - **Atualizações e Tarefas Pendentes (Thiago Lobo Da Silva)**: Thiago Lobo Da Silva enviou uma tarefa para \*code review\* no Snaps relacionada ao uso do ícone. Eles mencionaram que iriam implementar metadados na chamada Trusth, mas notaram que a tarefa estava com pouca informação e que iriam conversar com Gabriel, que trabalhou nisso em "document", para pegar o contexto e implementar em "trusth" ([00:10:59](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.qgl52dhvn09i)).
  - **Bloqueio de Card do Akira**: Henrique Luiz Sousa questionou sobre um \*card\* atribuído ao Akira que estava bloqueado devido à espera da migração para o tipo correto de autenticação. Luiz Morais suspeitou que a tarefa poderia estar desatualizada, pois Akira enviou uma mensagem no canal indicando que já havia testado, e eles se comprometeram a verificar as informações para confirmar se a tarefa precisa apenas de atualização ou se há mais trabalho pendente ([00:12:36](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.71dj1xjdfeup)).
  - **Discussão sobre Padronização da Customização do Mini App**: Luiz Morais propôs padronizar a forma como as opções de customização do mini \*app\* são passadas, sugerindo agrupá-las sob um objeto \`options\`. O objetivo é evitar que a customização de conteúdo interno, como a exibição de um ícone, se misture com outros parâmetros, o que está tornando o código confuso ([00:13:41](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.5zg7kzhng69g)). A discussão é crucial devido à potencial mudança de contrato e à necessidade de decidir se o formato antigo será mantido como legado ou se será limpo após coordenar a migração com todos os usuários ([00:15:27](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.fng3b4v8horg)).
  - **Alinhamento da Padronização com a Migração para Monorepo**: Henrique Luiz Sousa concordou com a ideia da padronização, mas sugeriu que fosse realizada no momento da migração dos micro-frontends para o monorepo de componentes. Essa migração é uma das próximas atividades e incluirá um \*discovery\* para entender o estado atual dos repositórios e como cada componente utiliza as customizações, garantindo que o novo padrão seja seguido ([00:16:51](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.bgs2wcq3oe6k)). Luiz Morais sugeriu que um \*card\* fosse criado no \*backlog\* para garantir que essa padronização seja feita durante a migração ([00:18:07](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.k2vvy6enw7fc)).
  - **Parametrização de Texto na Tela de Documentoscopia**: A equipe discutiu uma solicitação da Business Unit (BU) para alterar o texto na tela de boas-vindas da documentoscopia. Henrique Luiz Sousa observou que, como ninguém está usando o componente de documentoscopia atualmente, a alteração do texto não deve causar impacto. A equipe considerou que a forma atual, que usa arquivos JSON para internacionalização, não é parametrizável, mas Guilherme Malinski sugeriu que, para o Q2, a alteração seja feita manualmente no próprio componente ([00:19:21](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.fj66raazq1df)). A decisão foi evitar a parametrização imediata para não criar diferentes padrões de customização para BUs distintas, e Luiz Morais se comprometeu a abrir um \*card\* para a alteração manual, adiando a parametrização para depois da reestruturação dos componentes ([00:20:40](https://docs.google.com/document/d/1DAvfuGpmb6WoocVwnvIje0Hh88SjgDekaTJHdPTgE1g/edit?ouid=108913238464406425154#heading=h.yimjc03dj28y)).

### Próximas etapas sugeridas

  - \[Thiago Lobo Da Silva\] Solicitar Licença: Pedir inscrição para usar a licença Cloud Cork na próxima rodada.
  - \[Luiz Morais\] Corrigir Conflito: Resolver conflito pendente na tarefa de documentoscopia, causado pelo problema no México.
  - \[Thiago Lobo Da Silva\] Obter Contexto: Pegar o contexto da implementação feita por Gabriel no componente document.
  - \[Thiago Lobo Da Silva\] Implementar Metadata: Implementar a lógica de metadata no componente trusth após obter contexto de Gabriel.
  - \[Thiago Lobo Da Silva\] Compartilhar Informação: Enviar informações de implementação para o grupo ou canal PLTEC.
  - \[Luiz Morais\] Verificar Tarefa: Confrontar informações e checar se o card bloqueado de Akira precisa apenas de atualização. Puxar tarefa adicional, se houver.
  - \[Luiz Morais\] Criar Card: Criar card de backlog para lembrar da padronização de parâmetros do componente options durante a migração.
  - \[Luiz Morais\] Criar Card Manual: Abrir card para setar manualmente o texto da tela de boas-vindas do componente de documentoscopia.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=evmG6wHHoAlsaYHx_DTCDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 7 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** E aí, Thagão, bom dia.  
**Thiago Lobo Da Silva:** Bom dia.  
**Luiz Morais:** Beleza.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Beleza. Você  
**Thiago Lobo Da Silva:** Certo.  
**Luiz Morais:** é o paradeiro n de férias quando sai alguém. Henrique,  
**Henrique Luiz Sousa:** E aí, gente, bom  
**Luiz Morais:** bom dia.  
**Henrique Luiz Sousa:** dia. Vocês tinham eh o o Luiz fez, né? Mas você fez também, Thaago, aquela inscrição para usar o cloud code ou não? Sei.  
**Thiago Lobo Da Silva:** Não fiz. Era o cloud code ou cloud cowork?  
**Henrique Luiz Sousa:** É o cork, né? Na verdade é que dá licença para tudo,  
**Thiago Lobo Da Silva:** Cork. É. Ah,  
**Henrique Luiz Sousa:** né?  
**Thiago Lobo Da Silva:** é porque eu eu uso o modelo pelo copilot, mas não não solicitei. Não era até dia 4, né?  
**Henrique Luiz Sousa:** Era, era boa.  
**Thiago Lobo Da Silva:** Na próxima peço de  
**Henrique Luiz Sousa:** É, vai,  
**Thiago Lobo Da Silva:** novo.  
**Henrique Luiz Sousa:** eles estão, possivelmente Cláud vai ser a nossa ferramenta da empresa, né?  
   
 

### 00:04:52

   
**Henrique Luiz Sousa:** E aí,  
**Thiago Lobo Da Silva:** Legal.  
**Henrique Luiz Sousa:** eh, agora acho que tinham 200 licenças para rodar essa po  
**Thiago Lobo Da Silva:** Угу.  
**Henrique Luiz Sousa:** e mas logo vai ter uma uma próxima rodada aí, vai liberar para para mais pessoas também.  
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Você conseguiu, Luiz?  
**Luiz Morais:** você eles retornaram lá,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** eu entrei, tava dando aquele problema lá que reportaram no canal.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Aguardando. Parece que eles colocaram nova mensagem aqui hoje dizendo que ia fazer alguma coisa automática nos 50 primeiros MacBooks. Aí tá liberando aí gradualmente, né? Tô aguardando,  
**Henrique Luiz Sousa:** Ah, boa.  
**Luiz Morais:** eu tô me preparando assim no sentido de tô lendo a documentação agora da Cloud,  
**Henrique Luiz Sousa:** Beleza.  
**Thiago Lobo Da Silva:** Ah.  
**Luiz Morais:** ali bastante página. Ler um pouquinho.  
**Henrique Luiz Sousa:** Bom demais. E tá, tem alguma coisa nova ou já tinha visto? a maioria.  
**Luiz Morais:** Eh, eu não tinha usado muito a estrutura do cloud. Essa parte tem coisas novas,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** como por exemplo a questão de configurações que é a settings, settings, settings deles, né?  
   
 

### 00:06:02

   
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** semelhança lá com os do open o modelo mesmo da cloud, então para mim tá sendo muita coisa nova,  
**Thiago Lobo Da Silva:** uma  
**Henrique Luiz Sousa:** Ah, entendi.  
**Luiz Morais:** mas eu peguei um vídeo que é de falar,  
**Thiago Lobo Da Silva:** coisa.  
**Henrique Luiz Sousa:** Não falei. Entendi. Pode ir.  
**Luiz Morais:** eu peguei um vídeo de duas 2 horas. Eu até mostrei para Thaago ontem. Eh, um vídeo de 2 horas, depois a gente passa o link que ele faz um resumão completo. Já assisti esse vídeo todo. Eh, tem umas playlist também e eu tô com as anotações aqui de conceitos, abordagens,  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** padrões, desses estudos que eu tô fazendo para ir memorizando. Eu gosto de anotar, depois eu vou te passar. Eh, tem alguns conceitos bem legais que ajuda bastante a entender, porque o Cloud, só um último comentário, tá? não estender muito. Com esse limite maior, a gente pode cair na tentação de que é melhor usar, explorar mais esse limite da janela de contexto. Só que isso piora a eficiência, porque a quanto mais tokens ele tiver na janela de contexto, mais a probabilidade do próximo token ser preciso diminui, né?  
   
 

### 00:07:14

   
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** E aí existe algumas estratégias de engenharia de contexto que ajuda a gente a melhorar isso daí. E é muito massa. Tô viciado em aprender essas  
**Thiago Lobo Da Silva:** É legal.  
**Luiz Morais:** coisas.  
**Thiago Lobo Da Silva:** A grande diferença é que pelo copilot a gente não tem 1 milhão de tokens ainda,  
**Henrique Luiz Sousa:** Legal.  
**Thiago Lobo Da Silva:** né? Não sei se vai ter a  
**Luiz Morais:** É por requests.  
**Thiago Lobo Da Silva:** janela.  
**Luiz Morais:** Não, janela de tokens é do próprio modelo. Eh,  
**Thiago Lobo Da Silva:** Ah, então,  
**Luiz Morais:** tem todos.  
**Thiago Lobo Da Silva:** mas o modelo o Cloud Opos 4.6 e o Son 4.6, ele tem 1 milhão de contextos, né,  
**Luiz Morais:** É isso,  
**Thiago Lobo Da Silva:** no pelo cloud code direto,  
**Luiz Morais:** é isso,  
**Thiago Lobo Da Silva:** pelo copilot tá 200.000 limitado ainda,  
**Luiz Morais:** isso,  
**Thiago Lobo Da Silva:** né?  
**Luiz Morais:** isso aí nessa questão de custo aí, ah, no copilot é mais tranquilo, até nesses modelos grandes é mais tranquilo. Agora, se a gente usar muito, como ele é um modelo que trabalha com probabilidade, a probabilidade do próximo token ser assertivo vai reduzir quanto maior a janela de contexto.  
   
 

### 00:08:05

   
**Luiz Morais:** não vai ter problemas como context overflow, que ele faz o context truncash, onde ele enxuga e perde parte do contexto. é que esses modelos pequenos terem muito esse problema, mas tem o problema de que a probabilidade de acertando os próximos tokens vai diminuindo e ele tem mais chance de alucinar,  
**Thiago Lobo Da Silva:** Hum.  
**Luiz Morais:** mais chance de não gerar eh textos e códigos tão precisos quando a  
**Thiago Lobo Da Silva:** É,  
**Luiz Morais:** gente usa muito.  
**Thiago Lobo Da Silva:** eu eu tenho cloud code no uso pessoal aqui, né? Assino la de $. Aí tô usando um tempinho aqui testando de ous de 1 milhão. Um sonete também de 1 milhão de tokens. Cara, é que eu senti aquele ah uma tarefa complexa assim fica 40 minutos se for preciso, sabe? É muito doido.  
**Luiz Morais:** É isso. É outra outro problema do da gente usar muito a gela de tokens é a latência vai aumentando bastante. Quanto mais enxuta general de tokens, mais rápido ele fica também. E a gente pode acabar usando as mesmas quantidade de informação, só que com estratégia como o Discovery Context, eh, esqueci outro nome, que é descoberta, aquela que a gente tava conversando, descoberta de contexto dinâmica e o  
   
 

### 00:09:20

   
**Thiago Lobo Da Silva:** Mhm.  
**Luiz Morais:** ontext loading, ou seja, a gente usa os mesmos contexto, mas utiliza através de arquivos separados para ele carregando sobre demanda ou até hag, hag, aliás, desculpe, hag. E acaba que melhora bastante essa latência,  
**Thiago Lobo Da Silva:** Show  
**Luiz Morais:** coisa que ele passaria meia hora processando, às vezes ele vai lá em 5 minutos. Bora lá para galerinha.  
**Thiago Lobo Da Silva:** dentro.  
**Henrique Luiz Sousa:** Bora.  
**Thiago Lobo Da Silva:** Bora.  
**Luiz Morais:** A esquerda, acho como foi da esquerda paraa direita agora da contrário. Eh, eu mandei para Don essa aqui de atualizar a chamada do Microsoft do kit e paraa biometria. Essa daqui também de documentoscopia já está pronta, porém é deu um conflito lá no México. Então, vou arrumar. Não arrumei ainda porque foi próximo da dele. Eh, ontem eu fiz essa de parametrizar o ícone do fluxo de documentoscopia. É essa parte aqui para vocês escolherem se mostra ou não. Tem um pós dele a esse respeito, porque a forma que a gente tá começando a customizar conteúdo interno, é ideal a gente criar um padrãozinho, se não vai misturar. Ah, e puxei essa aqui que adicionar esse Jason Cloud aqui no no Nessa classe do de request do da CAP.  
   
 

### 00:10:59

   
**Luiz Morais:** Ah, fazer a até a próxima dela. E quer falar alguma coisa?  
**Guilherme Malinski:** Desse não, ô Luiz tá bloqueado ainda.  
**Thiago Lobo Da Silva:** Boa. Eh, mandei para C review essa do Snaps aí para utilizar o o ícone. Eh, dá para revisar lá. E peguei esse daí mais ou menos o e a do implementar metadata a chamada do metadata ali. Trust. Tô querendo contexto, mas já não tá muito bem muita informação, mas eu acho que essa essa Ah, não é o que tá para documente, né? Isso não foi cancelado, eu acho.  
**Luiz Morais:** Isso aqui é para  
**Thiago Lobo Da Silva:** É isso.  
**Luiz Morais:** tr.  
**Thiago Lobo Da Silva:** Tô vendo que o Gabriel fez lá no para puxar para cá para joystick.  
**Henrique Luiz Sousa:** Era deu uma cortada, eu não consegui entender o que você  
**Luiz Morais:** É, ficou baixo para mim também.  
**Thiago Lobo Da Silva:** Pera aí.  
**Henrique Luiz Sousa:** falou.  
**Thiago Lobo Da Silva:** Estão ouvindo agora? Bem.  
**Luiz Morais:** Melhorou un poco.  
**Thiago Lobo Da Silva:** Não sei se tá pegando um áudio diferente aqui do meu microfone, mas eu Ah, pera aí, agora melhorou, né?  
   
 

### 00:12:36

   
**Henrique Luiz Sousa:** Melhorou.  
**Thiago Lobo Da Silva:** Ah, foi mal, tava no microfone errado. Eu vou pegar o contexto que o Gabriel fez em document porque não tá muito bem eh muita informação na tarefa aí. Aí eu converso com ele aí também e implemento em trusth, que acho que mais ou menos o depara de trash para document ali no metadata, né? Mas qualquer coisa eu pego mais informações e mando lá no nosso grupo de ou no pltec também, tá bom?  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** Então, acabou  
**Henrique Luiz Sousa:** Ô, ô, Luís,  
**Luiz Morais:** niss.  
**Henrique Luiz Sousa:** eh, tem um card que tá atribuído ao Akira que ele bloqueou ali. Não sei se vocês tem contexto desse card.  
**Luiz Morais:** Hum.  
**Henrique Luiz Sousa:** Ele, eu vi que ele colocou no comentário que esperando a migração para o tipo certo de autenticação. Eh, eu eu já se eu não me engano,  
**Thiago Lobo Da Silva:** Ja.  
**Henrique Luiz Sousa:** tinha alguma coisa do lado da CAF, né?  
**Luiz Morais:** Eu tinha, se não me engano,  
**Henrique Luiz Sousa:** Eles  
**Luiz Morais:** eu tinha mandado o e-mail e agora eu vou verificar porque eu suspeito que essa aqui tá desatualizada, porque ele mandou uma mensagem no canal dizendo que já tinha até testado.  
   
 

### 00:13:41

   
**Henrique Luiz Sousa:** tá.  
**Luiz Morais:** Vou confrontar as informações e ver se só falta atualização dessa ou se tem mais alguma tarefa.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Se tiver, eu já puxo ela já. Ela vejo.  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** Nossa,  
**Henrique Luiz Sousa:** Beleza. Vocês têm algum póst dele para hoje?  
**Luiz Morais:** eu tenho um um pós dele. Já puxar aqui que vai ajudar aqui. Tá em cor de review. Cadê? rapidinho, só para mostrar algo que vai ajudar aqui. Hoje o nosso mini app é importado nos eh no nos nas aplicações Reacts das BOS dessa forma, né? Eh, exceto esse campo aqui que tá sendo adicionado agora, né? que ele passa o esses parâmetros aqui,  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** já tinha esses dois além do da scalback de sucesso e de erro. E a gente tá adicionando mais campos, só que aqui tá meio que perdendo um padrão. Esses campos aqui ele tem um padrão, aqui são outros parâmetros e aqui já são opções de customização. Por enquanto tranquilo, né? Tanto que já subimos a tesquec dessa forma. Agora queria saber se vocês eh o que é que vocês acham da gente criar um uma customizaçãozinha, passar como options, do jeito que é a único, a serasa dá opções pra gente customizar alguma coisa, a gente passar options, já passar uma tabelinha de customizações que a gente já tem hoje.  
   
 

### 00:15:27

   
**Luiz Morais:** E quando for já padronizar isso daí para essa questão de exibir ícone ou não, já ficar aí dentro e já ficar esse padrãozinho de customização de conteúdo interno. Eh, por que precisa de discutir isso em pós dele? Porque isso muda um pouco o contrato. A gente poderia fazer de uma forma em que permanecesse o legado e criasse a nova opção. Documentava lá no Confluence para que as pessoas já fossem usando a nova que iam usasse a antiga já. funcionasse assim. E outra abordagem seria fazer algo coordenado. Você seguir conseguiria levantar todo mundo que já utiliza pra gente já fazer essa pressão, pedir para que eles modifiquem e a gente já limpa essa forma antiga, porque se for crescendo dessa forma vai misturando, vai ficando uma coisa confusa e que pode piorar pro futuro do do low application. Aí pode ser um bom momento já para padronizar isso. O que vocês acham? Seria basicamente colocar essas três opções aqui dentro de um options e a gente documentasse o que é aquelas três, essas três fazem, porque na verdade ela é customização de comportamento e conteúdo interno.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** Cara, eu gosto da ideia da gente fazer isso.  
   
 

### 00:16:51

   
**Henrique Luiz Sousa:** Eh, só iria só diria, na verdade, para que a gente faça na no momento em que a gente for migrar os nossos microfrontends pro mono de componentes. Eh, essa vai ser uma das próximas atividades que a gente vai puxar, né? Então a gente tem a a experiência ali de fronte, né, para pros comprovantes de renda e de endereço. O front, a os ajustes do fronte de documentoscopia também, né, que tem alguma coisa para mexer. E depois disso a gente vai olhar pro paraa migração, pro monorp de de componentes.  
**Thiago Lobo Da Silva:** M.  
**Henrique Luiz Sousa:** E aí, eh, vai valer ali um discovery, né, a gente entender como está hoje, como o que nó o como que tá lá naquele repositório, como que tá no nosso, que que a gente precisa para fazer essa virada. E e aí a gente já pensa também nessa padronização. Aí vale até a gente entender como que é é feito hoje lá, né? Como que cada componente utiliza ali essas customizações pra gente seguir o padrão também.  
**Luiz Morais:** Boa. Já padronizar em todos, não só em biometria e documentoscopia, né? Perfeito. Eh,  
**Henrique Luiz Sousa:** É.  
   
 

### 00:18:07

   
**Luiz Morais:** então acho que vale deixar um card aí no backlog para pelo menos pra gente lembrar quando for fazer essa essa migração, né? Perfeito.  
**Henrique Luiz Sousa:** M.  
**Thiago Lobo Da Silva:** Não é isso.  
**Luiz Morais:** Então, né? Então o meu pós dele era esse, só pra gente não aí deixar crescendo dessa forma, porque a Érica já sinalizou que ia ver outras partes também. O texto, por exemplo, que ela colocou tá diferente do protótipo, então a gente já prevê que vai mexer nisso aí  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** também.  
**Henrique Luiz Sousa:** Boa. Eh, aí esse texto e ele entraria já para para Q2, né? Ô, ô, Gui, se ele for para Q2, a gente pode fazer as customizações já no modelo novo, né? Aí seria o ideal.  
**Guilherme Malinski:** O texto parametrizável ali você fala daquele centro  
**Luiz Morais:** Eh,  
**Guilherme Malinski:** ali,  
**Henrique Luiz Sousa:** É de documents.  
**Guilherme Malinski:** é porque dois.  
**Henrique Luiz Sousa:** É, p\*\*\*\*.  
**Guilherme Malinski:** Aí você fala o quê? É só para eu entender. Clica de  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** novo.  
**Luiz Morais:** da tela de bem-vindo aqui.  
   
 

### 00:19:21

   
**Luiz Morais:** Aqui, ó. Essa tela aqui, eh,  
**Guilherme Malinski:** Tá certo.  
**Luiz Morais:** a BU, ela tá pedindo um texto diferente do que a gente tem aqui.  
**Guilherme Malinski:** Certo.  
**Luiz Morais:** Eh, então a gente tem a opção de de mudar, só que se mudar tem que avaliar se vai impactar em outra que pedir.  
**Henrique Luiz Sousa:** Essa tela não é usada hoje, né? É de documentoscopia, né? Acho que ninguém usa ela. Se a gente mudar aí, não teria impacto  
**Thiago Lobo Da Silva:** u  
**Luiz Morais:** Tem problema, né?  
**Henrique Luiz Sousa:** também.  
**Luiz Morais:** Boa. Hoje tá como arquivo Jon com eh internacionalização. Aí tem as mensagens para português, mensagens para inglês,  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** mas tá fixo, não é parametrizado. A gente teria que incluir mais um parâmetro naquele aquele componente lá onde a BU injeta o nosso min e aí já ia ficar um pouquinho desorganizado que fica padrões diferentes. misturar customização de conteúdo e comportamento com parâmetros  
**Henrique Luiz Sousa:** Угу. Tá, mas como como ninguém utiliza ainda esse componente, a gente pode até deixar uma um card para customização dele, mas de repente nós poderíamos alterar no próprio componente,  
   
 

### 00:20:40

   
**Guilherme Malinski:** É isso que eu ia falar.  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** Talvez não precise nem parametrizar, sabe? É que a é que a Érica acabou falando lá com a Tati,  
**Luiz Morais:** Yes.  
**Guilherme Malinski:** né? Que eles enfimam parametrizar para se quiser mudar o texto eles mudar tal. Mas acho que para um primeiro momento ali de Q2, acho que tudo bem a gente setar ali manual, mesmo se não for trazer muito problema, a gente coloca o texto parecido com o que tá ali no outro card mesmo que ela deixou no board. E aí depois a gente pode ver essa parametrização, sabe? Se surgir muita necessidade, aí a gente vê com ele, sabe? Porque é o que o Luiz falou, pode chegar algum momento que outro outra BU vai utilizar esse componente, a gente vai ter uma parametrização para um, uma para outro e meio que a jornada é uma para todo mundo, né? Então, até para não abrir muito para modificação de uma B ou para outra e de uma jornada que vai ser única para todos, né? Então depois a gente pode ver bem a necessidade de deixar parametrizado, mas se quiser aí, ô Luiz, acho que a gente troca manual mesmo, sabe? Pode setar na mão ali para não é o que você falou, para não trazer esse problema de parametrizar esse monte de informação ali na  
**Luiz Morais:** Perfeito. Eu vou abrir esse card já e deixar esse outro aí.  
**Guilherme Malinski:** tela.  
**Luiz Morais:** E o bom que essa parametrização seja mesmo após a essa estruturação aí do de componentes em geral.  
**Guilherme Malinski:** Widits, né?  
**Luiz Morais:** E e porque a gente já pode ver isso é uma forma que as BUUS possam eh  
**Guilherme Malinski:** Tá.  
**Luiz Morais:** escolher algum conteúdo interno de uma forma já padronizado para todos os mins. E não é uma coisa complexa, né?  
   
 

### A transcrição foi encerrada após 00:22:40

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr