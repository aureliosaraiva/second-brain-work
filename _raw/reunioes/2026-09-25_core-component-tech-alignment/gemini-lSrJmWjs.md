# **ð Observações**  

 set. 25, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA5MjVUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?usp=drive_web&tab=t.dwjwvflh3uq9) 

  
  

### **Resumo**

Validação de código rigorosa e impactos de deploy e arquitetura de microfrontends discutidos.  
  
**Validação de Código Rigorosa**  
Ferramenta Qi rejeitou Pull Request com centenas de apontamentos. Decisão de consultar a equipe sobre o rigor.  
  
**Deploy e Orquestração**  
Identificador de mudança previne exceções na esteira. Ordem sequencial de deploy evita sobrescritas.  
  
**Microfrontends e Preview**  
Abordagem em fases proposta para links de preview. Substituição de URLs considerada complexa.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de arquitetura faseada para deploys de widgets e BFF** A equipe definiu adotar uma abordagem faseada para os deploys de widgets e BFF em staging, implementando inicialmente links de preview para isolar as alterações.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues\] Apresentar Ling Talk: Apresentar o conceito de execução durável e seu funcionamento no orquestrador durante o Ling Talk hoje.
  - \[Mateus Alcova\] Implementar preview widget: Criar o link de visualização na primeira fase para o deploy do Backend for Frontend e widgets. Esta medida permitirá testar alterações de forma isolada sem sobrepor mudanças de outros desenvolvedores.
  - \[Mateus Alcova\] Implementar substituição URL: Aplicar a lógica de substituição de caminhos na URL para apontar para o ambiente de visualização. Essa implementação facilitará a configuração dos microfrontends no ambiente de staging.

  
  

### **Detalhes**

  - **Dificuldades com Validação de Código no Backend**: Marcelo Rodrigues (Marcelinho) relatou dificuldades ao trabalhar nas verificações de descarte no backend devido a uma ferramenta de validação de código chamada Qi, que rejeitou repetidamente a Pull Request com cerca de 400 itens de comentários e continuou apontando novos problemas a cada correção ([00:00:39](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.wgrkb7ygwfm4)). Marcelo Rodrigues (Marcelinho) mencionou que nem Fable conseguiu listar todos os apontamentos antecipadamente, demonstrando o comportamento excessivo da ferramenta. O consenso foi de que a ferramenta atua apenas como suporte e o código não precisa estar perfeito, decidindo consultar a equipe sobre como proceder com essas revisões ([00:01:41](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.p1pgoqlpa6nb)).
  - **Análise do Impacto do Change ID na Esteira de Produção**: Mateus Alcova abordou uma questão levantada por Gustavo sobre a atualização do identificador de mudança na aplicação de orquestração de propostas, temendo que clientes já presentes na esteira fossem afetados ([00:02:29](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.woj64vgee7ip)). Marcelo Rodrigues (Marcelinho) esclareceu que a estrutura foi projetada justamente para evitar esse tipo de problema, verificando se o identificador está ativo e enviando um valor falso caso o fluxo nunca tenha passado por ali ([00:03:50](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.2lgp0yi4v420)). A conclusão foi de que a solução existente previne exceções de reprodução (replay exceptions), tornando desnecessária a preocupação inicial com impactos indesejados em produção ([00:04:44](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.bd7smuy90k1b)).
  - **Visibilidade do Botão de Edição no Frontend e Alinhamentos Gerais**: Mateus Alcova explicou que uma flag booleana temporária de sete dias foi inserida nos passos de referência para controlar a exibição do botão de edição de valores no frontend, mas percebeu que usuários em outros fluxos de trabalho também visualizariam o botão indevidamente. Mateus Alcova assumiu que faltou considerar esse comportamento do frontend na solução atual, validando com Vini a liberação da entrega. Adicionalmente, Marcelo Rodrigues (Marcelinho) informou sobre a realização de uma palestra (Ling Talk) para apresentar o conceito de execução durável (durable execution) aplicada pelo orquestrador Temporal ([00:04:44](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.bd7smuy90k1b)) ([00:06:32](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.wt3aq1tnz9yc)).
  - **Conflitos de Deploy em Widgets e BFF Compartilhado**: Mateus Alcova levantou um problema de concorrência em ambiente de staging envolvendo widgets e a aplicação Backend for Frontend (BFF), que é única e sofre sobrescritas quando múltiplas pessoas realizam deploys isolados simultaneamente ([00:07:39](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.1coxyfom4bwo)) ([00:10:44](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.n7odzkc4cjnk)). Marcelo Rodrigues (Marcelinho) explicou que o padrão de desenvolvimento exige uma ordem de implantação sequencial, onde o backend é enviado primeiro para estabelecer a funcionalidade antes do frontend, tal qual o gerenciamento de migrações de banco de dados ([00:08:56](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.oalmqc41erbo)). A sugestão foi incluir essa validação de ordem de Pull Requests como regra para evitar problemas de rollout ([00:09:54](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.vxn3c9c1i9jy)).
  - **Abordagem em Fases para Links de Preview de Microfrontends**: Mateus Alcova propôs dividir a solução de preview em duas fases, sendo a primeira a criação de um link de preview exclusivo para o BFF durante o build, resolvendo os testes isolados de widgets no frontend ([00:10:44](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.n7odzkc4cjnk)). Marcelo Rodrigues (Marcelinho) apontou que a segunda fase, relacionada aos microfrontends armazenados no S3 e gerenciados por mapas de importação (import maps), apresenta complexidade estrutural devido ao repositório antigo e parado no Creditas ([00:11:54](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.69ccs1ut1lsv)). A conclusão foi que a fase um desbloqueia imediatamente testes individuais, enquanto a fase dois exigirá estudos mais profundos ([00:13:41](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.e271qd7u9zlg)) ([00:16:39](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.jtmg2wh0lu9u)).
  - **Alternativa de Injeção de URL para Mapeamento de Importação**: Marcelo Rodrigues (Marcelinho) sugeriu uma alternativa técnica para os mapas de importação baseada na substituição (replace) de strings nas URLs para apontar para ambientes de preview, evitando a reestruturação completa da pasta no S3 ([00:17:36](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.h4r2kxy5w8v1)). Mateus Alcova ponderou sobre a complexidade adicional no resolvedor e o volume de dados acumulados no S3 decorrente da falta de remoção de identificadores de commit antigos ([00:18:34](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.weq3mqkw6v8t)). Os participantes concluíram que a abordagem de substituição é pesada e desafiadora devido à arquitetura de armazenamento estático, encerrando a reunião com o alinhamento de relatórios pendentes ([00:19:35](https://docs.google.com/document/d/1EMEOXexc5nySNhMtGgMnKcGBEPEO_eP-2FSlSrJmWjs/edit?ouid=108913238464406425154#heading=h.w91o5brf5fn9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=7NXbZRVk_K7oZkoGQen8DxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 25, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:39**

  

**Mateus Alcova:** Fala, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** E aí, bom dia, Mat.

**Mateus Alcova:** Bom dia.

**Marcelo Rodrigues (Marcelinho):** Tudo bem?

**Mateus Alcova:** Beleza. Perdão, demora aí.

**Marcelo Rodrigues (Marcelinho):** Acho que o pessoal também não entrou.

**Mateus Alcova:** Boa. O Renato deu declive. Não, não vai. Mim.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** Acho que Aurélio.

**Marcelo Rodrigues (Marcelinho):** não tinha visto.

**Mateus Alcova:** Boa. Acho que o Aurélio não comentou nada. Ah, que que você tá, que que tá pegando aí no lado de backend?

**Marcelo Rodrigues (Marcelinho):** Ah, de eu tava só focando naquelas coisas lá, né, do da das verificações do de descarte, né? Eu só tô apanhando um pouco lá que eu envolver com o pessoal lá, cara. Aquele credita, sabe aquele credita lá? Aquele Qi, né? Qi fica fazendo,

**Mateus Alcova:** Ah, sei.

**Marcelo Rodrigues (Marcelinho):** cara. Eu cai num limp lá que ele fica de pouco em pouco apontando coisa. Eu vou lá, corrijo o negócio, ele aponta outra coisa que ele não tinha falado antes.

  
  

### **00:01:41**

  

**Marcelo Rodrigues (Marcelinho):** E cara,

**Mateus Alcova:** Ai,

**Marcelo Rodrigues (Marcelinho):** eu fiquei nessa interação, cara, tem, nossa, cara, tem a qu a trad lá ficou 400 itens, cara, assim, tipo,

**Mateus Alcova:** ô louco.

**Marcelo Rodrigues (Marcelinho):** vai e vem de coisas comentári

**Mateus Alcova:** Mas eh ele toda vez ele reprovava sua PR.

**Marcelo Rodrigues (Marcelinho):** isso. Ele reprova,

**Mateus Alcova:** Caraca, velho.

**Marcelo Rodrigues (Marcelinho):** ele fala outras coisas que ele não tinha falado antes do código que já tava lá.

**Mateus Alcova:** Nossa, alucinou total, né?

**Marcelo Rodrigues (Marcelinho):** E aí eu não sei como dar BP, vou ver com o pessoal como é que faz isso daí, porque isso daí tá, foi legal, ele trouxe bons insites mesmo lá, tal, mas cara, eu mandei o Fable revisar a parada e falei: "Olha, me lista tudo o que que ele pode falar". Ele listou, corrigiu um acorrado de coisa, mandei, apareceu outras coisas ainda,

**Mateus Alcova:** Nossa,

**Marcelo Rodrigues (Marcelinho):** cara.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Se nem o Feb tá dando conta ali, cara, imagina.

**Mateus Alcova:** É aí complicado, né?

**Marcelo Rodrigues (Marcelinho):** E é ferramenta de apoio, né?

  
  

### **00:02:29**

  

**Marcelo Rodrigues (Marcelinho):** Tipo,

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** não é assim algo crítico, tal, né? uma ferramenta de apoio que aquele script lá que eu v local aqui.

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Então acho que também tem uma medida aí porque cara, o código não precisa ficar perfeito, né?

**Mateus Alcova:** É, entendi. É complicado, cara. Meu Deus. Eh, aqui no lado do change, basicamente, eh, tem duas questões, né? que ela a sobre a edição de valor, eh, o Gustavo notou, Marcelinho, que se a gente subisse o change a depoisse tanto, ah, quer dizer, o frontend já subiu, né? Mas se o se o se a PR lá do low application eh, né, o proposal, né, o o orchestration, desculpa, subisse, né, ia acabar o changed ia mudar e aí clientes que já estavam na tavam eh na nossa esteira, né, e ia acabar eh não caindo nesse novo workflow, ia dar um problema, né? E aí tinha até comentado com o pessoal de isso pra

**Marcelo Rodrigues (Marcelinho):** o de artigo. Mas ele, mas o que que por que ia mudar?

  
  

### **00:03:50**

  

**Mateus Alcova:** parte para pra parte de edição de valores, né?

**Marcelo Rodrigues (Marcelinho):** É que ele tava em stage only, né? A ideia é que se a gente quiser mudar, a gente troca esse change a para dentro do outro.

**Mateus Alcova:** Isso em prod, né?

**Marcelo Rodrigues (Marcelinho):** Isso quiser ligar em PR,

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** viu?

**Mateus Alcova:** isso aí era para ligar em prod, entendeu?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** Aí ia mudar esse mesmo.

**Marcelo Rodrigues (Marcelinho):** beleza. Isso. Beleza.

**Mateus Alcova:** Beleza. Aí o Gustavo notou uma questão. Se o T ele muda em produção, eh, iria afetar clientes que já estavam na esteira.

**Marcelo Rodrigues (Marcelinho):** Então, não, a estrutura já é pensada para não acontecer problema. Por isso o change existe justamente para não afetar. O que que acontece quando entra o lead?

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** Ele, olha lá, o Tin já edit tá ativo para esse? Não, ele nunca passou por ali. Ele manda false na flagzinha.

**Mateus Alcova:** Hum. Tem.

  
  

### **00:04:44**

  

**Mateus Alcova:** Caramba, a gente precisou de uma solução achando que que iria afetar, então não ia afetar. Então,

**Marcelo Rodrigues (Marcelinho):** É porque senão é para que que tinha o ch só para complicar o negócio.

**Mateus Alcova:** eh, sim.

**Marcelo Rodrigues (Marcelinho):** O objetivo dele era justamente esse para dar contornada não tem por aí.

**Mateus Alcova:** Eu eu não

**Marcelo Rodrigues (Marcelinho):** E não sei se entendi que tem outra limitação. A gente precisa parar para entender aí.

**Mateus Alcova:** é, talvez tem outra alimentação que eu tô sabendo trazer aqui, cara. Mas em resumo, a gente só colocou uma uma flag no reference temporária assim, sabe? No em steps. É uma flag boleana até um período de 7 dias ali que vai virar tudo. Eh, e depois a gente remove, sabe? uma flag boleana eh,

**Marcelo Rodrigues (Marcelinho):** É que talvez seja no front end isso.

**Mateus Alcova:** não. No recurso steps da lap, a gente colocou uma flag boleana se deve aparecer ou não o botão no frontend pro cliente editar o valor, entendeu? Eh, então vem,

  
  

### **00:05:47**

  

**Marcelo Rodrigues (Marcelinho):** Mas um if no front.

**Mateus Alcova:** isso é um if no front,

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Mateus Alcova:** não no backend.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Isso.

**Marcelo Rodrigues (Marcelinho):** Entendi. Entendi. Ah, não. No front.

**Mateus Alcova:** O backend ele só manda o Jason no refer no step proposto review, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Não é referente ao front.

**Mateus Alcova:** Aí isso.

**Marcelo Rodrigues (Marcelinho):** Sim. É que o change ID que tem lá, ele serve para controlar o flow para não dar pau de play exception.

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** Achei que vocês estav você tava falando desse ponto. Eh, mas não vai causar erro de exception lá, de replay exception não vai causar.

**Mateus Alcova:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** Mas é esse ponto que você falou faz sentido assim. Aí o no front pode ser que tenha outro comportamento que eh que não seja exatamente o que a gente espera. Assim, eu acho que não deveria acontecer isso, né? Porque workflow antigo ele vai reagir de forma antiga.

  
  

### **00:06:32**

  

**Mateus Alcova:** É, putz,

**Marcelo Rodrigues (Marcelinho):** Não sei.

**Mateus Alcova:** acho acho que faltou eh trazer esse ponto do front end, né? Como o front end vai habilitar para todo mundo aí realmente foi além dessa questão do do tempo, né? Eh, porque vai, tipo, o usuário que ele tá em outro workerflow também iria aparecer o botão para ele em tela, entendeu? Eh,

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** esse é o maior problema. Verdade, esqueci de trazer esse ponto. Eh, e também entendi também a questão do changer, então melhor. Legal. Eh, e aí é isso, assim que ficou a solução por hora e a gente tá ligando agora. Já falei pro pro Vini que a gente pode daria pra gente ligar.

**Marcelo Rodrigues (Marcelinho):** boa. Eu vou aí hoje também vai ter o Ling Talk lá, vou falar do conceito ali é legal para passar o conceito do durable execution e como funciona mais ou menos ali no no orquestrador.

**Mateus Alcova:** Hum, legal. Não vai ser legal, cara. Isso, isso eu não conheço.

  
  

### **00:07:39**

  

**Mateus Alcova:** Durablequition.

**Marcelo Rodrigues (Marcelinho):** Executor ali que o tempor aplica, né?

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Um conceito que já existe. E aí o tempor materializa isso, né?

**Mateus Alcova:** Ah, que legal. É um paradigma.

**Marcelo Rodrigues (Marcelinho):** Isso é uma abordagem, uma abstração a mais ali.

**Mateus Alcova:** Legal. Eh, ontem também eu acabei iniciando, cara, os widgets eles estão tão ficando bem concorridos assim, né? Tipo, muita gente, tanto trush e contracts, eh, a gente também testando, eh, tem o deploy de cada wid que le ali de forma isolada, mas o BFF ele é único, né? e ele sobe direto. Então eu tenho um deployzinho isolado, mas o BFF acaba sobrescrevendo um do outro. E aí eu pensei em fasear o em duas fases

**Marcelo Rodrigues (Marcelinho):** Eita, mas é junto deploy.

**Mateus Alcova:** ali.

**Marcelo Rodrigues (Marcelinho):** Deploy é junto.

**Mateus Alcova:** Deploy é junto sim.

**Marcelo Rodrigues (Marcelinho):** Uh,

**Mateus Alcova:** Junto. Tá. Qual?

**Marcelo Rodrigues (Marcelinho):** back. Entendi porque que impacta no outro. Ele é isolado.

  
  

### **00:08:56**

  

**Mateus Alcova:** Isso é ele é o BFF, por ser um workflow separado ali, ele acaba executando junto, sabe? Eh, e como é uma app só, eh, não tem como fazer o BFF também, sabe? Tipo, eh, como ele é uma aplicação única, não tem como a gente falar, só sobe e tal coisa, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas é porque você quer fazer um negócio casado de subir frontback junto.

**Mateus Alcova:** Eh, não, porque a alteração talvez eh o que a pessoa alterou ali, como até no mono repo, né? Talvez ela alterou o BFF também, aí ele sobe junto, sabe? Sei se deu para entender.

**Marcelo Rodrigues (Marcelinho):** É, é que assim, por padrão, o que que a gente faz? Isso é regra para tudo, não que seja monorreto.

**Mateus Alcova:** Tá.

**Marcelo Rodrigues (Marcelinho):** Você primeiro sobe o back para botar a funcionalidade, depois você sobe o front para ele acatar essa funcionalidade.

**Mateus Alcova:** Ah, tá, entendi o seu ponto.

**Marcelo Rodrigues (Marcelinho):** É que nem migration, a gente tem meio que uma ordem de colocação.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Então primeiro a gente faz a migration para depois a gente subir o coiso.

  
  

### **00:09:54**

  

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Assim na aqui como a migration ela dá uma travada no deploy, a gente tudo bem, a gente pode mandar isso aí, ele fica lá travado no deploy. o fram que não faz isso daí de segurar o deploy até terminar migration, a gente tem que fazer. A gente primeiro manda só alterações de banco de dados. Aplicou, aplicou. Agora eu vou lá, mando a alteração de back em outro PR e depois eu mando de front, por exemplo. Então tem umas abordagens que a gente faz para mudar o o deploy ali, a gente cadenciar esses deploys.

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** E pode colocar até como item de validação da IA,

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** por exemplo, ali para, ó, não, primeiro manda o P separado aqui e tal. Se tiver uma limitação nesse sentido, né? Porque realmente tem que funcionar.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** A gente não pode ter em mente que, ah, vai ser instantâneo, né? Você tem um momento de rollout, de rolling.

  
  

### **00:10:44**

  

**Mateus Alcova:** Sim.

**Marcelo Rodrigues (Marcelinho):** Você vai conviver com a coisa antiga e nova ao mesmo tempo, durante um certo tempo.

**Mateus Alcova:** Eh, mas tá, isso isso isso eu acho que é um problema a parte, mas o que eu quis dizer mesmo, Marcelinho, é que eh imagine que a gente tá trabalhando em testando duas features aí você em stage, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** você mexeu no Widgit da Hub e eu no na edição de proposta ali.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Mateus Alcova:** O que que ocorre?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Eh, o os dois widgers eles vão ter deploys isolados, né? o front, o app ali, eh, no Cloud Flare, os dois vão subir de formas diferentes, né? Eh, o problema, eh, do, do BFF é que ele é uma aplicação única. Então, a eh quem subir primeiro entre nós, um vai subscrever a alteração do outro.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Mateus Alcova:** Aí,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** o que que eu pensei em fazer a o link de preview, né? Na fase um, que é o mais fácil, eu criaria sempre um preview pro BFF, que na hora do do build ali coloco o link de preview antes, né, eh, no environment do do widget no front end.

  
  

### **00:11:54**

  

**Mateus Alcova:** Aí ele iria buildar eh no JavaScript ali

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** o o domínio de preview ao invés de stage, entendeu? Eh, então aí resolviria, eu conseguiria ter um BFF único para minha alteração e um BF único para você, sabe? Eh, esse é o ponto da fase um, assim, e a fase dois era um pouco complexa. Eu não ainda não não fiz aqui um system design para ver como resolveria, porque a gente tem aquela questão do import lá, né, dos microfone changes no S3, né? Eu falei de Cloud Flare, mas é no S3. Aí tem essa esse Jason aqui,

**Marcelo Rodrigues (Marcelinho):** Putz,

**Mateus Alcova:** ó. Aí,

**Marcelo Rodrigues (Marcelinho):** não faz tranel.

**Mateus Alcova:** tipo assim, exato. Então assim, teria que criar um preview, ao invés de STG lá em cima, tem que ser preview. E eu nem sei se preview resolveria, porque, cara, tem que estudar mesmo, tem que ver uma forma aí.

**Marcelo Rodrigues (Marcelinho):** É, o problema é que reestruturaria isso aí porque teria que colocar numa pasta diferente.

**Mateus Alcova:** É exato,

  
  

### **00:12:58**

  

**Marcelo Rodrigues (Marcelinho):** Seria uma pasta do environment de botar na raiz uma pasta do environment. Eu não sei como é que ele faz em prod.

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** É que é conta separada, né, em prod, né?

**Mateus Alcova:** Isso é uma outra conta.

**Marcelo Rodrigues (Marcelinho):** Por isso que ele, por isso que ele não liga de colocar no nome do ambiente,

**Mateus Alcova:** Isso é exato.

**Marcelo Rodrigues (Marcelinho):** porque ele só tem prod lá, né?

**Mateus Alcova:** É pro STG.

**Marcelo Rodrigues (Marcelinho):** Mas uma alternativa,

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** geralmente no S3 a gente resolve no PEF, a gente cria como se fosse uma pasta mesmo.

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** Então uma pasta com o nome do environment e aí o nome do teu preview,

**Mateus Alcova:** Legal.

**Marcelo Rodrigues (Marcelinho):** então ficaria eh staging ou preview pará.

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** E aí você tem várias pastas,

**Mateus Alcova:** Legal.

**Marcelo Rodrigues (Marcelinho):** cada uma apontando para uma.

**Mateus Alcova:** É, acho que vai ser algo nesse tipo mesmo. O problema é que teria que mexer num repositório bem bem antigo e

  
  

### **00:13:41**

  

**Marcelo Rodrigues (Marcelinho):** Bem antigo e parado, né?

**Mateus Alcova:** parado,

**Marcelo Rodrigues (Marcelinho):** É

**Mateus Alcova:** que é que controla esses silá dos microfrontends lá no Creditas. Eh,

**Marcelo Rodrigues (Marcelinho):** sim.

**Mateus Alcova:** eu até esqueci o rap, cara. preciso relembrar aqui.

**Marcelo Rodrigues (Marcelinho):** É esse é o perigo mesmo.

**Mateus Alcova:** Mas é, mas eu acho que essa fase um desbloqueia pelo menos quem tá fazendo sua alteração única ali e consegue testar, sabe?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** É, se não for algo novo, né?

**Mateus Alcova:** é.

**Marcelo Rodrigues (Marcelinho):** É, porque senão uma alternativa seria o quê? registrar assim, dá pra gente fazer faseado também. Ah, você tá criando um componente novo, tá beleza? Então você vai criar o componente só para registrar. Ele nem vai est usando ainda, ele só registra. Então você sobe e o import map já tá valendo em prod.

**Mateus Alcova:** Hum. Entendi.

**Marcelo Rodrigues (Marcelinho):** Aí ele já tá ativo ali e a gente não tem alteração depois,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:14:35**

  

**Marcelo Rodrigues (Marcelinho):** Que sobe o import. A gente não atualiza, né? Ah, não. Aponto é aponto pro edit X Y. Muito raro a gente fazer esse tipo de coisa, né?

**Mateus Alcova:** H, se não funciona, se não tem ninguém ali e chamando em produção, é bem raro mesmo o pelo name, né? Eh,

**Marcelo Rodrigues (Marcelinho):** Não,

**Mateus Alcova:** você não tem nenhuma aplicação sendo renderizada.

**Marcelo Rodrigues (Marcelinho):** pensando não, mas até pensando Não, em uso já é é raro a gente reapontar,

**Mateus Alcova:** Tá.

**Marcelo Rodrigues (Marcelinho):** não é? O import.

**Mateus Alcova:** O que seria um reapontar? Tô tentando entender ainda. Ou tipo

**Marcelo Rodrigues (Marcelinho):** Porque eu entendo que o import map ele vai falar assim, ó, dado esse nome, essa URL dele,

**Mateus Alcova:** isso,

**Marcelo Rodrigues (Marcelinho):** certo?

**Mateus Alcova:** isso mesmo.

**Marcelo Rodrigues (Marcelinho):** A gente não altera mais. Quando a gente criou uma vez, a gente raramente vai falar: "Não, agora eu quero reapontar para esse outro".

**Mateus Alcova:** Ah, não, é raro mesmo. É, é, a gente fecha um nome e esse nome é é levado para sempre com uma aplicação ali mesmo, sabe?

  
  

### **00:15:32**

  

**Marcelo Rodrigues (Marcelinho):** É, então, então acho que não precisa se preocupar muito com isso.

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** A gente pode fazer esse deploy ali simples, falar: "Ah, você tá criando uma coisa nova". Então não vai ter no import mesmo. Você leva até produção só esse registro sem você usar ainda. Então teu import já vai tá lá pronto. Você tira essa necessidade aí de do map também ter ambiente de preview.

**Mateus Alcova:** Entendi. Mas o problema é que eu preciso carregar o microfone end um módulo system de S ali, sabe? Tipo um módulo externo mesmo. Então esse é o maior problema.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Угу.

**Mateus Alcova:** Eu ainda preciso do import e porque o widgate staging ele até tem uma aplicação que saiba renderizar o microfront, tá? Que é uma aplicação root ali, só serve para erguer ela em em dev, mas eu eu tenho ela em stage também conseguiria. Só que o uso o dev ele não iria tipo testar algo integrado, ele ia testar o o isolado, sabe?

  
  

### **00:16:39**

  

**Mateus Alcova:** Eh, com uma lapim mocada, entendeu? tendo que passar o Token,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Mateus Alcova:** alguma coisa assim, mocado. Eh,

**Marcelo Rodrigues (Marcelinho):** É que o import map estaria apontando para master e não para para do preview, né?

**Mateus Alcova:** exato. Eh,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Mateus Alcova:** tipo, eu aí, mas eu consigo burlar isso e, eh, apontar para onde preview, com certeza.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** Mas eu ainda não tenho minhas dúvidas se ainda resolveria.

**Marcelo Rodrigues (Marcelinho):** mas eu teria que remontar, né? Esse é o problema.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Teria que refazer o RL aí. Não sei se vale.

**Mateus Alcova:** sim, sim. É, os desafios, cara,

**Marcelo Rodrigues (Marcelinho):** É, tem que pensar nisso.

**Mateus Alcova:** de ser uma arquitetura bem diferente. É por isso que eu pensei em fasear e é já uma entrega de valor, pelo menos, para quem tá fazendo o PR de forma isolada no seu widget ali, sabe? Eh, resolve super bem. Eh, e aí eu vou aí depois a gente pensa numa fase dois aí mais complexa.

  
  

### **00:17:36**

  

**Marcelo Rodrigues (Marcelinho):** Sim.

**Mateus Alcova:** É isso.

**Marcelo Rodrigues (Marcelinho):** É, mas aquela opção de injetar também acho que não é tão ruim.

**Mateus Alcova:** Tenho Угуm.

**Marcelo Rodrigues (Marcelinho):** Pega o RL e injeta na no segundo ali. Então, por exemplo, a microfrontends barra STG aí tá em modo preview, tá? Então, procura esse barra STG aí que acho que é a terceira etapa, né? Ó, primeiro é o a URL, depois é o nome nome,

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** depois o ambiente. Aí você injeta, por exemplo, troca, dá um replace nessa SSG e coloca o qualquer um de preview é acordado. Aí você não precisa, você pode ter o mesmo dado de importo que é e você só dá replace na hora de ler, né?

**Mateus Alcova:** Pô, legal. Tento colocar.

**Marcelo Rodrigues (Marcelinho):** você transforma essa URL lá, por exemplo, que nem você colocou eh é que aqui vai ser um exemplo do do import, mas eu imagino que é parecido com isso, né?

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Tipo, vai ter o componente, sei lá, tipo isso, né?

  
  

### **00:18:34**

  

**Marcelo Rodrigues (Marcelinho):** Ó, aqui comp. Aí a gente faz uma transformação para dar replace n STG para ficar, ó, preview XX barrac. Você dá um replace ali naquele PF ali,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** legal. Entendi. Eh, o perfeito. É, eu foi algo assim que eu pensei,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** só que daí eu teria que eh

**Marcelo Rodrigues (Marcelinho):** bo tem que mexer no resolver, né?

**Mateus Alcova:** também. E aí, basicamente, eu teria que subir num S3 lá, tipo, escolher essa pasta, né? Se bem que eu escolho bem via sil ali eu consigo escolher a

**Marcelo Rodrigues (Marcelinho):** Então, mas o,

**Mateus Alcova:** pasta,

**Marcelo Rodrigues (Marcelinho):** pelo que eu entendo, a pasta que tem é só do import, não é? Ou ele tem uma config a mais ainda?

**Mateus Alcova:** não é? Só do import Jason. Sim, só que aí a config mais é a própria aplicação, eu acho. Eh, a com

**Marcelo Rodrigues (Marcelinho):** É porque eu achei que já era o RL da aplicação para onde ele ia fazer download.

  
  

### **00:19:35**

  

**Marcelo Rodrigues (Marcelinho):** Entendi que no S3 só tem import map, certo?

**Mateus Alcova:** não, o S3 tem todo tudo esses tudo que tá aí dentro,

**Marcelo Rodrigues (Marcelinho):** Aí ele tem mais também. Ah, tem.

**Mateus Alcova:** ó, um exemplo aí, ó. Assets, microfone change, Prod. Aí foi criada uma pasta customer journal widget.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Mateus Alcova:** Aí tem o nome do recurso que é o aí os cada widget dentro a pastinha dele é muito complexo.

**Marcelo Rodrigues (Marcelinho):** Verdade. Que é o estático, né? É o estático que ele resolve.

**Mateus Alcova:** É o estático. É o estático.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Cara,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Mateus Alcova:** eu nem faço ideia como o qual o peso desse S3 atualmente, assim,

**Marcelo Rodrigues (Marcelinho):** Nossa,

**Mateus Alcova:** eh,

**Marcelo Rodrigues (Marcelinho):** vai ser grande.

**Mateus Alcova:** deve ser grande,

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Alcova:** porque a gente não tá removendo, acho que deploys, a IDs de deploys antigos, né? Essa pastinha, por exemplo, que é a hashtag do commit. Eh, e pô, eu não não sei se eu eu tenho acesso, nunca fui atrás para verificar se eu tenho acesso, sabe?

  
  

### **00:20:26**

  

**Mateus Alcova:** Ah, esse cara tô usando esse recurso,

**Marcelo Rodrigues (Marcelinho):** É, realmente não tem como,

**Mateus Alcova:** mas Uhum.

**Marcelo Rodrigues (Marcelinho):** é, não tem como fazer esse negócio do replace mesmo. Acho que tem que alterar lá na mesmo na S3, né, que já a pasta.

**Mateus Alcova:** É, então teria que resolver dessa forma.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** Bem que bem legal. Por isso que a fase dois é top.

**Marcelo Rodrigues (Marcelinho):** é pesado.

**Mateus Alcova:** Mas a a gente tenta achar uma solução.

**Marcelo Rodrigues (Marcelinho):** É, então é verdade. Porque fala, p\*\*\*, vai servir aonde, né? O binário tem que servir nós três.

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Enfim.

**Mateus Alcova:** По Bom, aqui do meu lado é isso. Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Boa. É, acho que era isso também. Eu eu tava vendo. Deixa eu ver que mais foi. Tanto assunto aqui. Eh, é, eu acho que é que é isso lá. Tô, é, tô mexendo nesse relatório aí do ver como é que eu vou subir lá com o pessoal. Eu acho que é só isso mesmo. E aí já consigo ir já vendo outros assuntos.

**Mateus Alcova:** Fechou. Beleza, cara.

**Marcelo Rodrigues (Marcelinho):** Fechou. Então, valeu, Carl.

**Mateus Alcova:** Valeu, viu, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Até é nós.

**Mateus Alcova:** Uma ótima sexta aí.

**Marcelo Rodrigues (Marcelinho):** V.

**Mateus Alcova:** Valeu.

**Marcelo Rodrigues (Marcelinho):** Valeu.

**Mateus Alcova:** Até mais.

**Marcelo Rodrigues (Marcelinho):** Você também. Co?

**Mateus Alcova:** Falou. M.

  
  

### **A transcrição foi encerrada após 00:21:49**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr