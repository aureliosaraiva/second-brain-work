# ð Observações  

 jun. 19, 2026

## Alinhamento sobre backoffice dos motivos

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renan Santos](mailto:renan.santos2@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com)

Anexos [Alinhamento sobre backoffice dos motivos](https://calendar.google.com/calendar/event?eid=MW0wZWR0Y2FzZTJ1MWw1ZmU3NjM2aHY5YnEgZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?usp=drive_web&tab=t.5quhuzx9ulj4) 

  
  

### Resumo

Revisão dos processos de análise e exposição de dados com foco na implementação inicial da mensagem pública.  
  
**Discussão sobre exposição sensível**  
Debate sobre a separação necessária entre motivos de recusa e comentários de análise. O objetivo principal é impedir a exposição de dados confidenciais para a equipe comercial.  
  
**Estrutura de campos proposta**  
Proposta de criar campos distintos para comentários públicos e privados visando rastreabilidade. A necessidade de detalhamento das recusas foi identificada como crucial para auditoria futura.  
  
**Plano de entrega inicial**  
Decisão de implementar apenas o campo de mensagem para operação na primeira versão. Comentários internos ficam para um momento posterior para não bloquear o lançamento.

  
  

### Próximas etapas

  - \[Erika Miwa Takahama\] Atualizar Fluxo Comentários: Alterar o fluxo de comentários na primeira entrega para que a mensagem de recusa seja enviada apenas para as notas.
  - \[Renan Santos\] Orientar Gustavo: Comunicar Gustavo sobre a alteração na tese de implementação para que ele ajuste o esquema de envio de textos para as notas.

  
  

### Detalhes

  - **Discussão sobre Exibição de Comentários e Notas de Análise**: Erika Miwa Takahama introduz a pauta sobre a separação entre motivos de recusa e comentários de análise, com o objetivo de evitar a exposição de informações internas sensíveis para a equipe comercial. É discutido que, atualmente, os comentários são gerados via copiar e colar, e o grupo compara essa necessidade com o sistema anterior, que utilizava um campo específico de "mensagem para operação" visível nas notas, enquanto o motivo da recusa permanecia restrito ([00:02:19](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.u47ylzcc71tg)).
  - **Necessidade de Registro de Comentários Privados**: Aurelio Saraiva manifesta preocupação com a falta de um local dedicado para o armazenamento de comentários privados sobre análises, como justificativas detalhadas para recusas por fraude, prática que hoje ocorre de forma descentralizada em planilhas ([00:04:57](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.lvuoyrhyya45)). Aurelio defende que a equipe de formalização deve fornecer pareceres detalhados para cada recusa, em vez de selecionar apenas um motivo genérico, visando garantir a rastreabilidade necessária para automatizar o fluxo e reduzir a dependência de análise humana no futuro ([00:06:08](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.hl8euzkc0t8e)).
  - **Diferenciação entre Pendência e Recusa**: O grupo debate as nuances entre pendências e recusas, com Aurelio Saraiva e Guilherme Malinski pontuando que o principal risco de exposição indevida ao comercial ocorre nas recusas, especialmente em casos envolvendo suspeita de fraude ou divergências biométricas. Renan Santos questiona se o detalhamento é uma necessidade operacional da equipe de formalização ou uma exigência externa, sugerindo que, embora a equipe talvez não sinta necessidade imediata de registrar detalhes, essa prática é fundamental para a melhoria e auditoria do processo ([00:08:25](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.1cdvsxoql6dm)).
  - **Proposta de Estrutura de Dois Campos de Comentário**: Para solucionar a questão, Aurelio Saraiva propõe a criação de dois campos de texto distintos no modal: um para "comentário interno" (privado) e outro para "comentário público" (destinado à operação ou notas), similar à estrutura utilizada no Jira ([00:13:22](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.i7xpslrnc9nm)). Guilherme Malinski concorda com a solução, destacando que a caixa de texto aberta para o comentário interno permitiria aos analistas detalhar as razões da recusa, o que também auxiliaria a equipe a aprender sobre os critérios utilizados no descarte ([00:14:12](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.xecxutkpzred)).
  - **Integração de Motivos de Descarte e Processo LAP**: Renan Santos levanta a necessidade de replicar os motivos de descarte para a aplicação LAP, visto que atualmente não existe um processo manual de descarte com seleção de motivo ([00:15:47](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.go67gflnss4a)). Aurelio Saraiva sugere que a mesma base de dados de motivos pode ser utilizada tanto para descartes manuais quanto para os automáticos via orquestrador, garantindo consistência, e menciona que esses motivos podem ser tipados conforme a necessidade ([00:16:31](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.7fq7iqilmuvh)). Guilherme Malinski recorda a existência de regras de embargo de 30 dias para novos leads em casos de problemas específicos, como biometria, embora o impacto imediato seja mitigado pela ausência atual de fluxos de "returning" ([00:17:21](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.9llzhx9d1sm9)).
  - **Plano de Implementação para a Primeira Versão**: O grupo define que a primeira entrega focará apenas na implementação do comentário público, que será enviado para as notas e renomeado para "mensagem para operação" ou "nota para operação". O campo de comentário interno, considerado um aprimoramento posterior, não será incluído nesta versão inicial para não bloquear o lançamento e a validação do fluxo principal ([00:18:38](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.cuz5yne6mmqw)). Erika Miwa Takahama confirma que realizará os ajustes necessários na interface para alinhar com essa estratégia de entrega ([00:19:29](https://docs.google.com/document/d/1LkTisT_v_NvTCRCczEM1ZkHAr5mK3vpcElu7hDF-iR0/edit?ouid=108913238464406425154#heading=h.kij0tlyakuks)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RQv0JfY1GWoACAheGfkXDxIROAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 19, 2026

## Alinhamento sobre backoffice dos motivos - Transcrição

### 00:02:19

  

**Erika Miwa Takahama:** Oi,

**Aurelio Saraiva:** Bom dia,

**Erika Miwa Takahama:** tudo bom?

**Aurelio Saraiva:** Erca.

**Erika Miwa Takahama:** Bom dia. Tudo bom?

**Aurelio Saraiva:** Tudo bem?

**Erika Miwa Takahama:** Deixa eu ver se o Gui vem. Acho que vai ser rápido, tá? É só porque sim que às vezes as coisas é mais fácil de explicar.

**Aurelio Saraiva:** Sim, verdade.

**Erika Miwa Takahama:** D um toque aqui no

**Aurelio Saraiva:** Eh, M.

**Erika Miwa Takahama:** Gi.

**Aurelio Saraiva:** Угуm.

**Erika Miwa Takahama:** Mas acho que eu já posso explicar aqui. Eh, eh, a gente conversou com Renan ontem para falar sobre a aquela questão das notas, notas e aquela aba de análise, né, que eh vocês falaram que deveria estar separado o motivo e o comentário para não mostrar para comercial, né? Só que eh deixa eu compartilhar aqui minha tela. Só que eh a gente quando a gente mapeou esses comentários aqui, eita, calma que travou. Eh, quando a gente mopeou aqui esses comentários, eh, que apareceria quando selecionasse motivo, todos esses comentários, na verdade, não tinha nenhuma restrição para mostrar pro resto da de da equipe, como por exemplo, o comercial no futuro.

  
  

### 00:03:44

  

**Aurelio Saraiva:** Угуm.

**Erika Miwa Takahama:** Eh, o Renan ainda acha que talvez não faça sentido ter nenhum comentário ali, porque sempre vai ser um copia e cola, né, de uma mensagem eh de da formalização. Eh, só que hoje já é um comportamento que eles realizam, assim, eles fazem esse comentário e deixam lá, porque também hoje tem comercial, né? Então, a gente vai saber lá como que vai ser o comercial no futuro, assim. Eh, aí no final a gente acabou eh vendo até como que era em altofim, como que funcionava as notas lá e o motivo, selecionar o motivo. Eh, e a gente viu que eles, a gente tinha decidido naquela época deixar um campo que era eh apenas para mensagem para operação. Então, por exemplo, ficava assim, mensagem para operação.

**Aurelio Saraiva:** Угу.

**Erika Miwa Takahama:** E essa mensagem ficava pública nas notas. Eh, e aí o motivo em si que tá relacionado à pendência ali, né, a recusa, ele não mostrava para comercial. Eh, eu acho que é mais ou menos essa estrutura que vocês viram lá no no back, né, eh, de observation e notas, não sei,

**Aurelio Saraiva:** Угу.

  
  

### 00:04:57

  

**Erika Miwa Takahama:** uma coisa assim. Eh, aí a gente queria entender se tinha alguma preocupação do seu lado de fazer esse comportamento aqui também de beleza o motivo. Ele seleciona aqui quando for para iniciar rejeitar. E aí esse não mostra para comercial, para ninguém da da Creditas, além de formalização e crédito, né, pessoal de risco.

**Aurelio Saraiva:** Uhum.

**Erika Miwa Takahama:** E aqui essa mensagem para operação ficaria disponível no histórico aqui das notas.

**Aurelio Saraiva:** Eh,

**Guilherme Malinski:** Galera, demora

**Aurelio Saraiva:** e aí, G? Tudo bom? Eh,

**Erika Miwa Takahama:** M.

**Aurelio Saraiva:** é que eu na minha visão é que eu acho que assim ainda a gente tem e vai ter comentários que são privados, tá? Hoje isso acontece por na surdina, entre planilhas, entre operações, né, que eles precisam registrar, por exemplo, algum algumas coisas, né, e não só uma uma categoria, tá? Então assim, a gente precisa armazenar em algum local eh comentários privados, tá? Que são análises, né? Tipo o resultado de uma análise do porque que isso foi foi feito, o que que me levou a considerar que isso talvez seja uma fraude.

  
  

### 00:06:08

  

**Aurelio Saraiva:** Eh eh eu acho eu acho muito ruim, né? Eh, uma pessoa, um um time de formalização simplesmente dá um motivo de fraude, arbitariamente por fraude, tipo, sem nenhum motivo, sabe? Ele deveria descrever, né, o que que ele, por que ele tá considerando isso como fraude, né, e não só porque ele olhou numa listagem lá, né, eh, e viu que alguma coisa que ele não gostou, né? Então, eu acho que a gente não tem essas informações claras hoje, tá? eh, que geraram essa motiva. E isso é extremamente importante se a gente quiser automatizar o fluxo, né? Eh, se eu quiser olhar o histórico do como o os analistas de formalização fizeram uma avaliação, né, eu preciso analisar como é que eles fizeram eh o que que eles consideraram. E se eu só tenho um motivo, isso não me ajuda, porque eu tenho vários itens, né? Então assim, eh, minha visão, o time de formalização tinha que tá colocando uma justificativa de porque que ele tá classificando aquela aquele cliente como fraude, sabe? Eh, e assim, a gente pode conversar depois com o time de formalização pra gente começar a colocar esse ponto, mas é eh eu acho que a gente começa a perder informação se a gente só por outro motivo,

  
  

### 00:07:32

  

**Erika Miwa Takahama:** Tá.

**Aurelio Saraiva:** tá?

**Erika Miwa Takahama:** Eh,

**Aurelio Saraiva:** Não, po, pode ser outro local,

**Erika Miwa Takahama:** hoje Uhum.

**Aurelio Saraiva:** tá, Érica? Pode ser, pode, pode ser outro local, mas algum local a gente tem que colocar o, eh, tem que ter local para, para descrever um parecer. Tudo tinha que ter um parecer, claro,

**Erika Miwa Takahama:** Boa.

**Aurelio Saraiva:** sabe?

**Erika Miwa Takahama:** Quando a gente mapeou com o pessoal de risco lá os motivos de eh, por exemplo, de recusa,

**Renan Santos:** M.

**Erika Miwa Takahama:** eh, eles falaram pra gente que tem alguns, né? Esse aqui é é os os mais clássicos, mas tem alguns mais que são específicos. Eh, você acha que esse é o tipo de nível de parecer que a gente teria ou teria que ser eh que a gente precisa ou

**Aurelio Saraiva:** Угуm.

**Erika Miwa Takahama:** precisaria ser mais detalhado ainda? Esse é o motivo que eles selecionam, tipo comprovante de pagamento for de padrão, padrão em frestação e nome terceiro, nome de familiar. E aí essa mensagem de baixo é o que eles sugeriram de tipo deixar como histórico público, né, para paraa operação para que eles eh entendam o motivo.

  
  

### 00:08:25

  

**Aurelio Saraiva:** Isso é que é que, por exemplo,

**Erika Miwa Takahama:** M.

**Aurelio Saraiva:** é que aí é que quando a gente tá falando de motivo de dependência,

**Guilherme Malinski:** Oliver

**Aurelio Saraiva:** né, é um negócio mais simples, né? O maior problema é quando a gente tá falando de motivo de recusa, sabe? Eh, eh, para mim é os motivos de recurso é que poderiam gerar informações que eu não deveria estar fornecendo para pro comercial, como por exemplo, eu vou rejeitar um cliente porque causa de fraude, porque ele colocou uma conta bancária que tá envolvida em fraude ou porque ele colocou ali a

**Erika Miwa Takahama:** Ja.

**Aurelio Saraiva:** biometria não bate com CPF e fazer fraude. Então, tá muito nessa no problema da recusa do que no problema da pendência.

**Erika Miwa Takahama:** Tá, né? O de o risco de eh fraude é fora da política.

**Aurelio Saraiva:** Угуm.

**Erika Miwa Takahama:** Eles não colocam mesmo nenhum detalhe, é só tipo é fora da política e cliente descartado por motivos internos.

**Renan Santos:** É, o ponto que eu trazer é isso mesmo. Se ele para eles faz sentido incluir essa informação entre eles, tá? se é uma coisa de tipo, ah, eu como formalização colocar uma mensagem para que se uma outra pessoa de formalização ou alguma área de risco eh precise saber disso, tá ali descrito, se é uma necessidade deles mesmos, sabe?

  
  

### 00:09:36

  

**Renan Santos:** Ou se a gente tá falando isso por outros motivos, por auditoria, por alguma outra alguma outra razão, sabe? Porque aparentemente entre eles ali não tem essa essa necessidade de ter um detalhamento.

**Aurelio Saraiva:** Ah.

**Renan Santos:** Talvez seja esse esquema que a que a Érica comentou, né, do terceiros dois, terceiros três, eles devem ter um depara desses termos aí, divergente três pro que foi, sabe, já o detalhamento. Aí seria uma substituição, né? ao invés de usar

**Aurelio Saraiva:** É sim, não concordo, mas aí eh tipo, OK, eles podem estar se resolvendo entre eles, né? Mas talvez seja um processo que a gente deveria estar mudando,

**Renan Santos:** um

**Aurelio Saraiva:** sabe? Porque assim, a pessoa não pode simplesmente dar rejeitando de fraude ali no e não eh não justificar, né, como que ela fez a análise e porque que ela registrou com fraude, né? Tipo, essa informação a gente precisa, a gente precisa dela, sabe? Pode ser que por modelo atual ali a gente não precisa, porque a gente tava olhando para um processo que era extremamente manual, mas aqui a gente quer reduzir eh cada vez mais a ação ação humana nessas tarefas. E assim, e se eu não começo coletar as informações de como é que o consultor realmente fez a análise, né?

  
  

### 00:10:38

  

**Aurelio Saraiva:** eh de como é que ele fez a recusa, né? Eh, eu não consigo treinar uma IA depois para poder tomar essa decisão e reduzir esse fluxo, sabe? Então, a gente precisa trabalhar algumas outras, algumas umas camadas nesse ponto aqui, tá? Assim, o que eu talvez sugeri talvez porque tá gerando mais divergência, né? É que é que a gente tem o comentário no momento do modal, né? Talvez a gente possa separar esse ponto aqui, tipo, se a gente não tem claro exatamente como vai funcionar esses comentários aqui, né? Para mim talvez faça mais sentido a gente omitir esse comentário, deixar só seleção de motivo e deixar o consultor colocar diretamente notas, né? Alguma coisa assim, né?

**Renan Santos:** Mas aí gera o mesmo problema que você falou, né,

**Aurelio Saraiva:** Ou

**Renan Santos:** de eu não vou ter o contexto da recusa ali, por exemplo, descritivo e tal.

**Aurelio Saraiva:** é, então é porque a beleza, a pendência é OK, né? A gente vai lá, manda ali a cliente descartado por motivos internos de formalização, sabe? Mas aí que tá cliente descartado por motivos internos de formalização.

  
  

### 00:11:36

  

**Aurelio Saraiva:** Tá, mas qual o motivo interno de formalização? Formalização tinha que ter mapeado isso aí. A gente tem que ter rastreabilidade disso, sabe? Não pode ser uma decisão arbitrária,

**Renan Santos:** É, eu tô entendendo que o documentação divergente três,

**Aurelio Saraiva:** né?

**Renan Santos:** eles devem ter uma planilha onde vai tá lá escrito documentação divergente três e que é o motivo dessa documentação divergente três, né? usam códigos

**Erika Miwa Takahama:** Mas é é que esse código,

**Aurelio Saraiva:** Uhum.

**Erika Miwa Takahama:** na verdade, pelo que eu entendi, eles são para comercial,

**Renan Santos:** para

**Erika Miwa Takahama:** tipo, para não ficar falando motivo ali na cara, mas o motivo em si é porque o comprovante de pagamento tá fora dos padrões ou a solicitação é em nome de terceiro. Esse já é o motivo exatamente que pelo qual ele tava recusando.

**Renan Santos:** entendi. Tipo, eh, é, mas acho que o ponto é questão de fraude, igual Aurélio comentou, né? Vou

**Aurelio Saraiva:** É, é que o problema é o recurso,

**Renan Santos:** colocar.

**Aurelio Saraiva:** né? Não é não é nem aprovar e nem o de penciar.

  
  

### 00:12:26

  

**Aurelio Saraiva:** O problema para mim é tal de eu de quando eu rejeito

**Renan Santos:** Então eu eu até levantei a mão para isso, né? Considerando que a gente tem um modal para cada um e tem essa divisão, a gente poderia fazer uma experiência diferente para cada um. Se entender que faz sentido ali, tá? No dependência eu posso fazer com que esse texto de dependência vá paraa nota só. Ele não precisa ficar no comentário lá da da do do análisis, né? E quando F de recusa não vai para notas. Ou uma outra ideia que eu tinha dado, vai um automático para notas só com o resuminho ali, que é o cliente descartado por motivos internos. Sempre sempre que for, se bem que não é cliente descartado ainda, né? Seria tarefa, enfim, tarefa descartado,

**Aurelio Saraiva:** Uhum.

**Renan Santos:** né? alguma coisa do tipo assim, um genérico, daí eu não precisava ele digitar nada que que vá paraa nota.

**Aurelio Saraiva:** Tem um tem uma outra sugestão aí, talvez resolva o nossos problemas aí. Érica, e se a gente colocasse duas caixas de comentários, comentário interno e comentário público, talvez fique mais fácil, senhor gente, beleza?

  
  

### 00:13:22

  

**Aurelio Saraiva:** A gente pode autocompletar ali, né?

**Erika Miwa Takahama:** Talvez.

**Aurelio Saraiva:** E fica mais claro para quem tá digitando, olha, esse é o comentário interno, esse é o comentário público, né? Eh, aí porque é o público,

**Erika Miwa Takahama:** Uhum.

**Aurelio Saraiva:** a gente já manda para notas, segue o caminho que a gente já tinha, né? E o interno fica ali um campo. Isso acontece, por exemplo, no no gira, né? Quando a gente tá lá atendendo ticre, um gira, tudo mais, eu tenho opção ali, né?

**Renan Santos:** Угу.

**Aurelio Saraiva:** O que que é um comentário interno e o que que é um comentário público pro cliente, né? porque eh eu preciso colocar coisas que eu não quero registrar pro cliente. E aí se eu se o se o analista de formalização não tem onde botar essa informação, que que eles vão fazer? Eles vão criar uma planilha. Eles vão criar uma planilha para gerenciar esses motivos. Aí acontece, aí eu queria um sistema eh apartado porque eu não dei recurso para eles fazer isso.

**Guilherme Malinski:** Uma dúvida.

  
  

### 00:14:12

  

**Guilherme Malinski:** Daí esse comentário de recuso interno, ele seria um campo aberto pro analista preencher com um detalhe o que ele foi encontrando, porque para cada documento ele pode encontrar alguma coisa, né? Se for um motivo interno de recuso ali, aí ele detalha pra gente, né? Pra gente entender o que que é esse motivo com a caixa de texto aberta e o e o público vai esse

**Renan Santos:** M.

**Guilherme Malinski:** padrão aí que é o que tem, né?

**Aurelio Saraiva:** Sim, pode ser um campo deixa aberto ali que talvez fique mais claro,

**Guilherme Malinski:** Tá, tá bom.

**Aurelio Saraiva:** né? Olha só, isso é uma informação que vai pro comercial e isso é uma informação que é de uso interno,

**Guilherme Malinski:** Aí até a gente aprende, né, como que funciona,

**Erika Miwa Takahama:** Uhum.

**Guilherme Malinski:** né,

**Aurelio Saraiva:** né?

**Guilherme Malinski:** com o motivo interno, qual que é o tipo de descarte, o que que eles estão olhando, né?

**Erika Miwa Takahama:** É isso. Eu gosto também.

**Guilherme Malinski:** Tá,

**Erika Miwa Takahama:** Acho que pode ser mais prático dessa forma.

**Aurelio Saraiva:** É porque eu acho que vale,

**Guilherme Malinski:** tá bom também.

  
  

### 00:15:02

  

**Aurelio Saraiva:** ô Renan, eh, eu acho que a gente, esse é um ponto que talvez a gente tem que puxar o time de formalização ali, né? eh na hora de mudar o processo, né? Porque assim, eh, na minha opinião, eu acho que todo motivo de recusa eles têm que botar um parecer, claro, sabe? Não só o motivo,

**Renan Santos:** Eu

**Aurelio Saraiva:** né? Eh, a gente precisa começar a alimentar esse processo se a gente quiser manter o processo 100% automatizado. E assim descrever, quanto mais descrever o por que eu rejeitei, melhor.

**Renan Santos:** concordo. Tá,

**Aurelio Saraiva:** Ah.

**Renan Santos:** tá com a solução aí, Eric. Acho que é só ver se vai caber dois comentários aí no no modalzinho. Como é que a gente vai fazer a questão de why ali para tentar simplificar? Eh, e aí eu acho que é a questão da literatura, né? Coment para ficar caro para eles também. Comentário interno, comentário, a gente já tinha até falado um termo que tava ao fim lá, né? Esqueci já mensagem para operação,

**Erika Miwa Takahama:** mensagem para operação.

  
  

### 00:15:47

  

**Renan Santos:** né? Ou nota para operação, já que o esquema é notas,

**Erika Miwa Takahama:** Ja.

**Renan Santos:** mas enfim, acho que eles com com uso eles aprendem.

**Aurelio Saraiva:** M.

**Renan Santos:** Eu só ia perguntar uma coisa, Aurélio. A gente lá atrás tinha falado da questão do motivo de recuso. Então, na Láp atual, na Lap eu não sei se é assim, cara, mas na application atual lá do do core, quando a gente descarta, a gente seleciona o motivo pro descarte da proposta da LAP, no caso lá da application, né? Isso ainda é necessário ou esse descarte aqui da tarefa o poderia replicar como motivo pro descarte?

**Guilherme Malinski:** He.

**Renan Santos:** Porque hoje a gente não tem o descarte manual ainda, né? de eu simplesmente ir lá e descartar eh e selecionar o motivo.

**Aurelio Saraiva:** Mhm.

**Renan Santos:** Eh, tal, talvez eu precise replicar isso para alguma outra estrutura. Não sei se a Lápis já tem uma estrutura de motivo de descarte. Acho que não tinha. Pelo que a gente conversou lá

**Aurelio Saraiva:** Não, não tem isso. Inclusive, eu tava no,

**Renan Santos:** atrás.

  
  

### 00:16:31

  

**Aurelio Saraiva:** eu quando a gente conversou com sobre isso ali, né? Eu tava com isso na cabeça, aí a gente pulou de tema e eu esqueci e aí você me lembrou agora, tá? Mas é é que eu acho que a gente tem que ter um motivo de descarte também da LAP, tá?

**Guilherme Malinski:** Isso.

**Aurelio Saraiva:** Eh, pode ser a mesma lista, tá? na minha opinião, eh, a gente pode ter alguns motivos adicionais ali, eh, é porque assim, parte do processo vai ser descartado via o orquestrador, ou seja, vai ter uma regra do orquestrador que vai descartar, tá? Então, o processo de descarte do orquestrador, ele poderia pegar a última tarefa que rejeitou e replicar isso como motivo de descarte,

**Renan Santos:** Sim,

**Aurelio Saraiva:** tá?

**Renan Santos:** é fácil automatizar.

**Aurelio Saraiva:** ou eu eh ou eu poderia ter uma opção lá na tela de de do backoffice, né, que é descartar e aí aparece uma lista de motivos aí assim também. E ou seja, eu seleciono o motivo porque eu tô descartando esse cliente, né, também sabe,

**Renan Santos:** É,

**Aurelio Saraiva:** mas eu usaria a mesma listagem,

  
  

### 00:17:21

  

**Renan Santos:** eu só fico isso.

**Aurelio Saraiva:** tá? A mesma base de dados,

**Renan Santos:** É, eu fico em dúvida só dessa mesma listagem, mas a princípio eu não vejo problema não, tá?

**Aurelio Saraiva:** não é que a gente pode criar um tipo diferente lá,

**Renan Santos:** Poderia ser a mesma.

**Aurelio Saraiva:** né, se for o caso, né,

**Renan Santos:** Ah, sim, sim. Boa. Entendi o que você falou.

**Aurelio Saraiva:** eu posso posso tipar lá,

**Renan Santos:** Mesma mesma estrutura.

**Aurelio Saraiva:** né,

**Renan Santos:** mesma estrutura,

**Aurelio Saraiva:** posso tipar lá.

**Renan Santos:** mas uma categorização diferente,

**Aurelio Saraiva:** Isso.

**Guilherme Malinski:** É que hoje tem uma regra lá, se eu não me engano,

**Renan Santos:** tá?

**Guilherme Malinski:** sobre esse descarte do lead da Lap mesmo. tipo do MDO lá, que parece que alguma alguma regra lá desse descarte, ele não deixa o cliente criar um novo lead em até 30 dias,

**Renan Santos:** É isso é regra de embargo que a gente tem lá,

**Guilherme Malinski:** né? Alguma coisa assim.

**Renan Santos:** né? Para um dia,

**Guilherme Malinski:** É,

  
  

### 00:17:54

  

**Renan Santos:** 30 dias.

**Guilherme Malinski:** eu acho que é isso aí para cada motivo é alguma coisa,

**Renan Santos:** Eh,

**Guilherme Malinski:** se eu não me engano, aí já tem de biometria, alguma coisa associado, tem bastante coisa assim,

**Renan Santos:** isso.

**Guilherme Malinski:** ó.

**Renan Santos:** Mas esse é um ponto que eu eu tô levantando agora. A gente ainda não precisa, teoricamente, pelo volume de lead e tal,

**Guilherme Malinski:** Tá?

**Renan Santos:** eh se preocupar com o embargo.

**Guilherme Malinski:** Uhum.

**Renan Santos:** O embargo a gente vai se preocupar quando tiver return que a gente não tem ainda. Aliás, eu acho que é bom, pelo que eu vi não tem ainda, não tá,

**Guilherme Malinski:** Так.

**Renan Santos:** não tá chegando ali de mesmo return. Então, quando tiver returning aí é importante o embargo, porque se a gente sem o embargo, a pessoa pode ficar criando, tentando criar vários leads, sabe? Hoje não acontece porque a gente tem aquele nenhum account lá, mas acho que se a gente tirar, bom, talvez o Aquisition também dê uma segurada nisso, mas dando um exemplo, a pessoa pode pegar um link de parce de vários parceiros juntos assim, acho que aquisi não segura nesse caso, sabe? Pelo link de forma ele não consegue repetir, mas um parceiro sim.

  
  

### 00:18:38

  

**Renan Santos:** Então acho que esse cuidado

**Aurelio Saraiva:** Uhum. Tá. É,

**Renan Santos:** s,

**Aurelio Saraiva:** eu acho que deixar uma piada.

**Guilherme Malinski:** Boa

**Aurelio Saraiva:** A gente não tem esse esse ponto de embargo no nosso radar aí, né?

**Renan Santos:** tá beleza?

**Guilherme Malinski:** feixou. Então, todo mundo, acho que faz sentido, então, deixar o nome do motivo, do jeito que a gente mapeou, aquele comentário defult, ele ir para como um comentário público. Aí a gente deixa um outro label ali de comentário interno para detalhar um pouco mais o motivo da recusa ali.

**Aurelio Saraiva:** Isso. Eh, por hora, tá, assim, o que o que que eu faria,

**Guilherme Malinski:** Beleza?

**Aurelio Saraiva:** tá, Érica? Eu acho que eu só ajustaria o texto ali, tá, para que comentário público, alguma informação do gênero, né? Eh, e a gente pode colocar o modal depois, sabe? Para mim não é um bloqu a gente não lançar a primeira versão sem o o comentário do do motivo interno, sabe? Porque a gente tá validando fluxo inteiro.

  
  

### 00:19:29

  

**Aurelio Saraiva:** Para mim, o comentário não vai influenciar muito com esse caso aqui, tá? E aí a gente pode vir depois e colocar esse modal de esse modal não, essa caixinha do comentário

**Erika Miwa Takahama:** Fechado.

**Aurelio Saraiva:** interno.

**Guilherme Malinski:** Aí, já que vai nessa primeira versão, pode ser sem esse modal, esse Esse daí ele pode, ele tem que ir ali para notas, né? Esse público,

**Aurelio Saraiva:** Isso aí, esse é réplica.

**Guilherme Malinski:** tá? Tá bom. É, aí não muda nada, né, Érica, do que a gente tinha pensado ali pro pra primeira e depois só a segunda que é pro interno, né, que a gente teria alguma coisa.

**Renan Santos:** Tá? Então agora nessa entrega que a gente vai fazer, a gente vai replicar o replicar, não, replicar ou colocar só em notas. Precisa ter nos dois o texto que aparecer ali.

**Aurelio Saraiva:** Não, ele vai ele vai colocar só em notas, né? Quando ele clicar em salvar, ele vai aparecer em notas,

**Renan Santos:** Só é nota,

**Aurelio Saraiva:** não vai aparecer na na análise o comentário,

**Renan Santos:** tá? Então acho que também vale mudar lá o nome dele pro para pro operação ou algo do tipo.

**Aurelio Saraiva:** né?

**Renan Santos:** A gente já muda nessa primeira entrega, depois cria o novo campo que é o do

**Aurelio Saraiva:** Isso, porque a gente não tem como salvar, a gente não tem onde colocar, por exemplo,

**Renan Santos:** interno

**Aurelio Saraiva:** o campo que eu vou colocar o comentário dentro da da análises, né? Ele é ele é só de comentários internos, né? Ele não é para comentário público. Então, o comentário público a gente replica para lá.

**Renan Santos:** beleza. Já vou comentar com o Gustavo então que ele tá com essa tese aí para ele mudar esse esse esquema aí, jogar para notas aí o textinho. Depois ele eu peço para ele perguntar para você lá a mudança do

**Erika Miwa Takahama:** Vou alterar aqui.

**Renan Santos:** L.

**Guilherme Malinski:** Belê,

**Erika Miwa Takahama:** Fechou.

**Aurelio Saraiva:** Fechou. Valeu,

**Guilherme Malinski:** fechou, galera. Valeu,

**Aurelio Saraiva:** gente.

**Guilherme Malinski:** bom dia,

**Erika Miwa Takahama:** Valeu, pessoal. Ciao.

**Renan Santos:** Pera aí.

**Erika Miwa Takahama:** Ciao.

  
  

### A transcrição foi encerrada após 00:21:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr