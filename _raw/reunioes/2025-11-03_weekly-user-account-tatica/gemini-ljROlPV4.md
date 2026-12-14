# ð Anotações  

 3 de nov. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTExMDNUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.tg9ghulmt5z) 

  

### Resumo

Rudolfo Borges Oliveira e Henrique Luiz Sousa discutiram o progresso da migração, com Rudolfo indicando que o foco agora é o *Green Care*, no qual já começou a trabalhar em funcionalidades de *redirect* e mapeamento de entradas. Eles abordaram a necessidade de alinhar o *redirect* do *Green Care* com as áreas de Operações, Finops e Collections e de criar documentação e um vídeo para explicar as atualizações cadastrais no *backoffice*. Além disso, Rudolfo confirmou a criação de épicos pendentes (LOA, Fire Engine e Repossession) e discutiram a estratégia de migração total dos 500.000 itens usando paginação e *rate limit* no *sidekick* fora do horário de trabalho, após a validação individual de dados de produção.

### Detalhes

  - **Discussão Pessoal e Mudança de Residência** Rudolfo Borges Oliveira e Henrique Luiz Sousa conversaram sobre o final de semana, com Rudolfo mencionando uma festa no condomínio onde as crianças se divertiram com fantasias ([00:00:00](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.n4qenau6pnhr)) ([00:02:18](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.pif0o2fp4und)). Rudolfo informou a Henrique que se mudará em dezembro para um novo condomínio, que fica a cerca de 2 km de onde ele reside atualmente, uma casa da irmã dele, que está retornando em janeiro ([00:01:27](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.cnv0gedklcxs)). Rudolfo e Henrique também discutiram sobre as fortes chuvas em Campinas, que não são típicas para novembro, mas mais comuns em dezembro ([00:03:12](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.2sqvmiwmnys7)). Eles concordaram que evitar os horários de pico em São Paulo era uma estratégia eficaz, com Rudolfo mencionando que costumava chegar mais tarde e sair por volta das 8 horas da noite para evitar trânsito e chuva ([00:04:07](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.22d1fdrwdwgn)).
  - **Experiências de Trabalho Anteriores** Rudolfo Borges Oliveira e Henrique Luiz Sousa discutiram seu tempo de trabalho na UOL, onde Rudolfo trabalhou até 2023 antes de ir para o Food ([00:05:01](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.n9c6j2mp0ms4)). Eles mencionaram colegas de trabalho como Renan, Najibe, Thiago Daud, Éder Paulo, Rafael Alves e Ederson Bertalha ([00:04:07](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.22d1fdrwdwgn)). Rudolfo comentou que Najibe chegava ao trabalho ao meio-dia e que ele chegava por volta das 10h30. Eles também notaram que não havia muita interação entre seus times ([00:05:01](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.n9c6j2mp0ms4)). Rudolfo compartilhou que fez muitas entrevistas com Daud quando fazia parte do P ([00:06:23](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.94zhpr7ft2vw)).
  - **Status da Migração e Planejamento do Green Care** Henrique Luiz Sousa validou com Rudolfo Borges Oliveira que a migração está avançando, com o último *card* de desenvolvimento quase finalizado, e o foco agora sendo o *Green Care* ([00:07:10](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.cazpeasq2gsc)). Rudolfo informou que já começou a trabalhar no *Green Care* com foco na funcionalidade de *redirect* e está mapeando as entradas para identificar a origem antes de fazer o *redirect*, embora não tenha certeza se essa informação estará disponível ([00:08:07](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.qidflrof7ndd)). Eles discutiram a possibilidade de exibir uma mensagem de contato do Slack após o *redirect* se o trabalho de Aurélio no *backoffice* permitir o redirecionamento pós-*login*.
  - **Comunicação e Preparação para o** ***Redirect*** **do Green Care** Henrique Luiz Sousa enfatizou a necessidade de alinhar o *redirect* do *Green Care* para o BOF City Persons com as áreas de Operações, Finops e Collections, explicando que não haverá mais o fluxo anterior a partir de uma data definida ([00:09:10](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.txybfonrsjn)). A ideia é realizar um vídeo e documentação para mostrar como funcionam as atualizações cadastrais no *backoffice*. Rudolfo Borges Oliveira concordou que o *backoffice* tem usabilidade normal e que a migração deve ser tranquila, sem muito atrito, mas a documentação sobre regras pode ser importante ([00:10:07](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.s4v8dvmh1qb0)).
  - **Criação de Épicos e Backlog** Rudolfo Borges Oliveira confirmou ter criado os épicos pendentes de LOA, Fire Engine e Repossession, associando as tarefas a eles ([00:11:04](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.4gxcylr59fk6)). Henrique Luiz Sousa complementou, associando os épicos às iniciativas, um ponto que Rudolfo não tinha compreendido como realizar. Rudolfo planeja mapear os demais serviços, reconhecendo que muitos exigem apenas mudanças mínimas, como a alteração do *header* e a criação de *toggles*, e concordou com Henrique que refinar todos eles pode não ser eficiente ([00:11:54](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.2nhoqr5j4cco)). Eles esperam concluir a implementação da migração até o final de novembro, dependendo da revisão dos outros times ([00:12:46](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.fzjfiga8ka7p)).
  - **Estratégia para a Migração com Sidekick** Henrique Luiz Sousa questionou Rudolfo Borges Oliveira sobre a possibilidade de deixar o *sidekick* ligado para migrar dados mais antigos lentamente, mas Rudolfo explicou que, devido à implementação via *script*, a migração precisa ser total, não em blocos ([00:13:38](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.ldd8cyb1bmbf)). Para garantir a saúde do serviço, Rudolfo implementou a paginação de 1.000 itens por página para alimentar o *sidekick* e configurou um *rate limit* de 10.000 por minuto, o que deve consumir os 500.000 itens em menos de uma hora. Eles concordaram que a migração deve ocorrer fora do horário de trabalho e que o *rate limit* do *sidekick* serve mais para controle e prevenção de DDOS do que para determinar o *throughput* do processamento, que será limitado pelo consumo da fila e pelos *pods* do serviço ([00:14:46](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.1dxz9n5x2yjz)). Rudolfo mencionou que a vazão do serviço permite até 30 requisições por segundo, mas que há margem para aumentar, especialmente fora do horário de pico.
  - **Validação de Dados para Migração** Rudolfo Borges Oliveira compartilhou que, para resolver a preocupação com a validação de dados antes de habilitar a migração total, ele e Aurélio definiram uma estratégia de testar dados de produção individualmente, chamando o *endpoint* para validar caso a caso ([00:16:39](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.4mc7b0g3lc12)). Após a confirmação de que tudo está funcionando, o *script* será habilitado para o restante dos 500.000 casos.
  - **Próximos Passos e Comunicação com as Áreas** Henrique Luiz Sousa expressou preocupação em acelerar a comunicação e o alinhamento sobre o *Green Care* com as áreas de Operações, Collections e Finops, pois já é novembro ([00:17:24](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.upwawufu0a5p)). Ele comunicou que a Val no *Inperson* ajudou com o caminho para o alinhamento, e ele irá agendar uma reunião com ela, Lê e o pessoal de operações para definir uma data de virada, como 1º de dezembro. Nesse alinhamento, eles fornecerão o passo a passo (o *beabá*), documentação e um vídeo explicando como editar dados no *backoffice person* e a necessidade de solicitar permissões ([00:18:19](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.xhz531c09x9j)). Henrique abrirá um *card* para documentar os novos fluxos, e Rudolfo se ofereceu para ajudar na gravação de um vídeo de demonstração ([00:19:32](https://docs.google.com/document/d/1AznDHrUi_tpP7dlHlzR7qfP8AjVs4Ybu6-lljROlPV4/edit?ouid=108913238464406425154#heading=h.4mr3cpxi43xj)).

### Próximas etapas sugeridas

  - Henrique Luiz Sousa vai agendar um alinhamento com o pessoal de operações Finops, Val, Lê e direção quando houver um fluxo do Green Care para executar, para que os membros dos seus times sejam adicionados.
  - Henrique Luiz Sousa vai abrir um card no servicing para documentar o processo de edição de dados no backoffice (em substituição ao Green Care) e Rudolfo Borges Oliveira pode ajudar na gravação de um vídeo sobre o assunto.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5DCjQwn6RyGfUIr-QXk_DxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 3 de nov. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** Fala, Henrique dia cara foi puxado.  
**Henrique Luiz Sousa:** Fala, Rodolfo. Bom dia. E aí, como foi o final de semana?  
**Rudolfo Borges Oliveira:** Bem corrido aqui. Muita coisa para resolver. Sexta-feira teve a festinha aqui no condomínio. Tá, mas foi bom.  
**Henrique Luiz Sousa:** Ah, bacana, bacana.  
**Rudolfo Borges Oliveira:** Deu para descansar um pouquinho também.  
**Henrique Luiz Sousa:** E o pessoal investiu bastante aí na nas fantasias.  
**Rudolfo Borges Oliveira:** Cara, então tinha umas 40 crianças aqui no condomínio, né?  
**Henrique Luiz Sousa:** Угуm.  
**Rudolfo Borges Oliveira:** Aí nem todas as casas participam, né? Em algumas casas se colocam na lista e aí eles fazem ali uma uma mesinha com doce, essas coisas.  
**Henrique Luiz Sousa:** Угу. Угу.  
**Rudolfo Borges Oliveira:** Aí as crianças vão passando e pegando, né? E aí eu fui acompanhando meu meu filho na são 120 casas, então são poucas casas, né?  
**Henrique Luiz Sousa:** Eh.  
**Rudolfo Borges Oliveira:** Mas é, foi divertido assim, a brincadeira foi bem divertido.  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** E tinha alguns que realmente estavam bem elaborados, né?  
   
 

### 00:01:27

   
**Rudolfo Borges Oliveira:** Como foi a primeira vez, a minha tava bem simples ainda, mas com o passar do tempo a gente vai acumulando as coisas, né? Vai, vai incrementando um pouco mais.  
**Henrique Luiz Sousa:** É isso aí.  
**Rudolfo Borges Oliveira:** Mas foi divertido.  
**Henrique Luiz Sousa:** O o seu condomínio é novo.  
**Rudolfo Borges Oliveira:** Não, não. Esse aqui ainda é o condomínio antigo.  
**Henrique Luiz Sousa:** Hum. Ah, entendi.  
**Rudolfo Borges Oliveira:** Dezembro eu devo ir pro pro novo. Eh, eu moro hoje, essa casa aqui é da minha irmã.  
**Henrique Luiz Sousa:** Hum. Uhum.  
**Rudolfo Borges Oliveira:** Ela foi pro interior aqui da Bahia e aí eu acabei vindo para cá, aluguei, vim para cá.  
**Henrique Luiz Sousa:** Eh, entendi.  
**Rudolfo Borges Oliveira:** Aí moro aqui, né? Acho tem uns dois anos que eu moro aqui, só que ela tá voltando, ela tá voltando agora em janeiro para cá com a família dela. E aí eu tô indo para outro meio que casou também, que a outra tava terminando lá, meio que deu tempo para terminar lá para ir para lá.  
**Henrique Luiz Sousa:** Uhum. É, entendi, entendi.  
**Rudolfo Borges Oliveira:** Aí dezembro eu vou para lá.  
**Henrique Luiz Sousa:** Não é bacana.  
   
 

### 00:02:18

   
**Rudolfo Borges Oliveira:** Aí eh, e a boca é pertinho aqui, uns 2 km daqui, bem pertinho.  
**Henrique Luiz Sousa:** Uhum. Deu Ah, legal.  
**Rudolfo Borges Oliveira:** Então, me vai continuar, vamos continuar pertos aqui, né? Tem um lá é condomínio novo, provavelmente não vai ter nada, vai ter demorar um tempo ali para começar a organizar as coisas, mas eu venho para cá, né, que a como é minha irmã, eu venho para cá e a gente brinca por aqui, não é, né?  
**Henrique Luiz Sousa:** Ah, tá certo.  
**Rudolfo Borges Oliveira:** E ela tem dois filhos, são mais velhos do que meu filho.  
**Henrique Luiz Sousa:** Hum. Uhum.  
**Rudolfo Borges Oliveira:** E aí dois meninos aí, eh, a gente tava pensando no ano que vem fazer os três mosqueteiros, né? Ar os três, fazer os três mosqueteiros aí no no ftinho.  
**Henrique Luiz Sousa:** Os três mosqueteiros.  
**Rudolfo Borges Oliveira:** É exato.  
**Henrique Luiz Sousa:** Legal.  
**Rudolfo Borges Oliveira:** Mas é bom. As crianças se divertem bastante. Dei muita risada.  
**Henrique Luiz Sousa:** É isso aí. Não é legal. Ai.  
**Rudolfo Borges Oliveira:** E aí, por aí, como é que tá?  
   
 

### 00:03:12

   
**Rudolfo Borges Oliveira:** Alô, frio.  
**Henrique Luiz Sousa:** Ah, cara, tá uma chuva. Choveru o final de semana todo, né? Mas tá bom. Tá, tá gostoso. Aproveitei para descansar bastante também.  
**Rudolfo Borges Oliveira:** Boa. Final de ano começa a chuva, né? Aí em Campinas é comum de São Paulo, que é aquela das tempestades de verão, né?  
**Henrique Luiz Sousa:** Uhum. É, é, eh, normalmente, eh, novembro não era para tá chovendo assim.  
**Rudolfo Borges Oliveira:** Não chega igual São Paulo.  
**Henrique Luiz Sousa:** Dezembro chove bastante assim. Muitas vezes as festas de fim de ano são debaixo de chuva, né?  
**Rudolfo Borges Oliveira:** Ah, tá. Aham.  
**Henrique Luiz Sousa:** Mas agora não era para tá chovendo não, sei lá. Tá, tá estranho esse, esse tempo, esse ano.  
**Rudolfo Borges Oliveira:** Esse ano tá estranho mesmo. Eu eu lembro que quando saí ali da Faria Lima ali do da do prédio do da Wall ali, né?  
**Henrique Luiz Sousa:** Hum. Uhum.  
**Rudolfo Borges Oliveira:** Depois virou só pago seguro. Eh, 5 horas da tarde você olhava assim, tava tudo tudo preto já no verão, né?  
   
 

### 00:04:07

   
**Rudolfo Borges Oliveira:** Era certo ali no final do dia eu evitava, cara.  
**Henrique Luiz Sousa:** Uhum. Pois é.  
**Rudolfo Borges Oliveira:** Eu eu chegava um pouco mais tarde e saía tipo 8 horas da noite, sabe? Porque para mim era melhor.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Pegava amarelo ali, era mais tranquilo, não tinha tanto movimento e e não pegava chuva também. 5, 5:30, 6 horas, tava tudo preto.  
**Henrique Luiz Sousa:** É, é, né? Na lá em quando você tá lá em São Paulo, é, é muita vantagem você ficar fora dos horários de de pico, né?  
**Rudolfo Borges Oliveira:** Sim, fazer isso também, chegava 10, 10:30 e aí saia mais tarde.  
**Henrique Luiz Sousa:** Então eu eu também gostava dessa. Daí chegava 10 entre 9:30 e 10:30 e saía, sei lá, 7 horas, 8. Preferia também, cara.  
**Rudolfo Borges Oliveira:** trabalhava com o Renan e o Najibe, né, lá no quando eu entrei lá no TEF.  
**Henrique Luiz Sousa:** Uhum. Uhum.  
**Rudolfo Borges Oliveira:** Aí foi o primeiro projeto que eu peguei.  
   
 

### 00:05:01

   
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** E aí o Najib chegava meio-dia, cara. O Renan chegava cedinho, mas o Najibo chegava meio-dia.  
**Henrique Luiz Sousa:** Aí entre os dois ali.  
**Rudolfo Borges Oliveira:** Aí eu chegava no meio entre os dois ali, 10:30.  
**Henrique Luiz Sousa:** Tá bom. Ah, bacana. É. Você ficou até que ano lá mesmo, Rodolfo?  
**Rudolfo Borges Oliveira:** Eu fiquei até 2023. Foi 23 foi quando eu saí pro Food.  
**Henrique Luiz Sousa:** É. Ah, é que o nosso time não tinha muita interação, né?  
**Rudolfo Borges Oliveira:** Não tinha.  
**Henrique Luiz Sousa:** Mas eh eu trabalhei com o Thiago Daud, não sei se você conheceu, o Éder Paulo.  
**Rudolfo Borges Oliveira:** Conheci Paulo. Conheci também Daú.  
**Henrique Luiz Sousa:** É o Éder, não, é, era Paulo, né?  
**Rudolfo Borges Oliveira:** É Paulo. Ah, não. Eu conheci.  
**Henrique Luiz Sousa:** Não, não era SPEC também.  
**Rudolfo Borges Oliveira:** Era quear. Não. Ah, não. Esse não.  
   
 

### 00:05:43

   
**Henrique Luiz Sousa:** É, tem o da o Rafael, Rafael Alves, que é o é fronte.  
**Rudolfo Borges Oliveira:** Da eu conheci. Não, esse também não.  
**Henrique Luiz Sousa:** Ah, quem mais? Tinha o Ederson Bertalha.  
**Rudolfo Borges Oliveira:** Bertalho conheci.  
**Henrique Luiz Sousa:** Chama de Bertalha. É, é.  
**Rudolfo Borges Oliveira:** É, Bertalho acho que saiu, não foi? Acho que Bertalha foi para Food, depois acho que foi para outro lugar, mas Bertalha saiu também.  
**Henrique Luiz Sousa:** Ah, ah, não, mas pera aí. Tem o Bert, tem dois, tinha dois Bertalhas.  
**Rudolfo Borges Oliveira:** Ah, tá. Então acho que eu deve ter conhecido o outro.  
**Henrique Luiz Sousa:** Tem o irmão que saiu, saiu lá em 2019, 2018, alguma coisa assim, né?  
**Rudolfo Borges Oliveira:** Aham.  
**Henrique Luiz Sousa:** E tem o Bertalha Menor que era do nosso time que é que ele ele tá lá ainda.  
**Rudolfo Borges Oliveira:** Ah, tá. Então eu conheci o outro. Ah, eu conheci o outro então que foi para food. Fato.  
**Henrique Luiz Sousa:** Você conhece gente boa demais os dois, né, cara?  
   
 

### 00:06:23

   
**Rudolfo Borges Oliveira:** Sim, sim, sim.  
**Henrique Luiz Sousa:** O tanto o mais velho quanto o outro. Ah, da hora.  
**Rudolfo Borges Oliveira:** É, nosso time não tinha o Daú. Eu fiz muita entrevista com ele, cara. Eu fazia parte do P. Fiz muita entrevista com com o Daud.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Muitas.  
**Henrique Luiz Sousa:** É da comédia, cara.  
**Rudolfo Borges Oliveira:** Gente boa. Gente boa mesmo.  
**Henrique Luiz Sousa:** Dava muita risada com ele.  
**Rudolfo Borges Oliveira:** Ah, eu gostava da do clima lá. Era muito bom.  
**Henrique Luiz Sousa:** Era bacana. Pô, legal. Será que o Pedro vem hoje?  
**Rudolfo Borges Oliveira:** Cara, eu acho que ele a última escolher estava ausente ainda, cara.  
**Henrique Luiz Sousa:** É, é.  
**Rudolfo Borges Oliveira:** Tô achando que não, hein.  
**Henrique Luiz Sousa:** O Edu tá de férias agora, né?  
**Rudolfo Borges Oliveira:** Eu tá de férias, Dan férias.  
**Henrique Luiz Sousa:** A Dani tá de férias. Talvez o Pedro e o Aurélio vem.  
**Rudolfo Borges Oliveira:** É, Aurélio tá online, mas não sei.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Acho que tá marcando que tá em reunião.  
   
 

### 00:07:10

   
**Rudolfo Borges Oliveira:** Não sei se é essa aqui.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** E o Pedro acho que tá ainda ausente.  
**Henrique Luiz Sousa:** Tá, né? Ah, não. Beleza. Acho que a gente aproveita para ir fazendo alinhamentos também.  
**Rudolfo Borges Oliveira:** Boa.  
**Henrique Luiz Sousa:** Eh, só para validar com você. A a migração te serve? Sim. A gente já fechou, tá fechando o último card de desenvolvimento e tá olhando pro Green Care, né? Ah, e aí além disso tem o alinhamento para fazer lá com o pessoal de operações Finops, que eu tinha comentado na semana passada, mas aí eu vou puxar uma agenda quando a gente conseguir ter um um fluxo do  
**Rudolfo Borges Oliveira:** Isso. Perfeito.  
**Henrique Luiz Sousa:** Green Care para executar.  
**Rudolfo Borges Oliveira:** Eu comecei, eu puxei agora, agora tinha olhado ali na semana passada, retrasada, eu não lembro, fiz um estudo sobre estrutura, tal, viabilidade, mas como essa aqui tô aguardando agora só aprovação ali das alterações que eu fiz, né, do  
**Henrique Luiz Sousa:** Uhum. Uhum. Uhum. Aham.  
**Rudolfo Borges Oliveira:** essa aqui é de código ainda do do serviço da quint, aí eu vou já comecei a puxar aqui o puxa essa aqui do brincar porque daí já vou adiantando.  
   
 

### 00:08:07

   
**Henrique Luiz Sousa:** Mum. Uhum. Ba.  
**Rudolfo Borges Oliveira:** E essa aqui destravar, como não tá dependendo de mim, destravando eu dou atenção a ela e e aí vou fazendo ali um um paralelo entre as duas.  
**Henrique Luiz Sousa:** Uhum. Uhum.  
**Rudolfo Borges Oliveira:** Mas comecei a puxar para fazer aquele redirect, né? E aí o que eu tô pensando, né?  
**Henrique Luiz Sousa:** Угуm.  
**Rudolfo Borges Oliveira:** Eh, eu tô querendo mapear ali todas, inicialmente todas as entradas que passam ali por do green care ali de onde eles tentar identificar de onde elas estão vindo, né, antes do redirect, porque daí fica mais fácil também procurar  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** essas pessoas ali e tentar, ó, antes da gente colocar em produção, né, porque a gente vai estar em stage inicialmente, ó, a gente tá fazendo isso aqui, tal, tal, tal.  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** Mas eu não sei, eu não sei se vai ser possível, não sei se eu tenho essa informação no momento do redirect, mas era uma ideia que eu tinha ali para poder tentar facilitar também dessas pessoas.  
**Henrique Luiz Sousa:** Угуm.  
**Rudolfo Borges Oliveira:** Mas o redirect não é difícil. Acho que eh não é tão complexo não. Aí a gente sobe em stage e deixa ali para as pessoas vão começar a procurar a gente também, né?  
   
 

### 00:09:10

   
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** E se eu conseguir colocar aquela mensagem que eu tinha comentado, vai depender do daquele trabalho que o Aurélio fez lá em backoffice, que é o redirect após login.  
**Henrique Luiz Sousa:** Da do RL, né?  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Se eu conseguir colocar alguma informação, dá pra gente colocar também o nosso nosso contato ali do do Slack, alguma coisa assim, que a gente a gente pensa uma mensagem ali depois que aí a pessoa também que acessar a  
**Henrique Luiz Sousa:** Ah, legal. Uhum.  
**Rudolfo Borges Oliveira:** partir desse Redirect, ele pode procurar a gente em casos de de dúvida, né, de para entender o que tá acontecendo. Mas eu acho que é válido.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Acho que é válido a gente buscar realmente ali um contato com esse pessoal aí.  
**Henrique Luiz Sousa:** É boa.  
**Rudolfo Borges Oliveira:** Aqui de você quer falar?  
**Henrique Luiz Sousa:** É, não, não pode seguir.  
**Rudolfo Borges Oliveira:** Perdão, gente, interromp. Não, não pode falar.  
**Henrique Luiz Sousa:** É, não, eu ia comentar, pô, se a pessoa tiver que procurar a gente ainda, significa que ela tá vai tá muito desalinhada, porque a ideia vai ser a gente chamar a operações Finops Collection, reunir todo mundo, explicar, falar a partir do dia tal a gente não vai ter mais eh esse fluxo aqui.  
   
 

### 00:10:07

   
**Henrique Luiz Sousa:** Green Care vai redirecionar pro BOF City Persons e é lá quem vocês vão fazer a as atualizações cadastrais, né? Então, e e a ideia é a gente até fazer um videozinho ali, alguma coisa mostrando como que funciona, né?  
**Rudolfo Borges Oliveira:** M. Perfeito. É, é, não realmente pode ter uma uma uma situação ou outra, né?  
**Henrique Luiz Sousa:** Então, mais ainda pode acontecer.  
**Rudolfo Borges Oliveira:** É, de usabilidade, eu acho que é um pouquinho diferente, mas também não foge tanto assim do que eu vi.  
**Henrique Luiz Sousa:** Mhm.  
**Rudolfo Borges Oliveira:** Acho que o GRC é um pouco mais simples, mas é também o backofice é usabilidade normal de qualquer serviço web, né? Qualquer aplicação web. Então não foge tanto.  
**Henrique Luiz Sousa:** Mhm.  
**Rudolfo Borges Oliveira:** Ah, talvez mais regras, né? Acho que essas regras do que pode e do que não pode, que no acaba sendo um pouco mais flexível. Talvez a gente tenha que trabalhado nesse vídeo, mas eu acho que não vai ter tanto atrito assim também, não.  
**Henrique Luiz Sousa:** Mhm.  
**Rudolfo Borges Oliveira:** Acho que vai dar para fazer essa migração tranquila.  
**Henrique Luiz Sousa:** Boa. Bom demais.  
   
 

### 00:11:04

   
**Rudolfo Borges Oliveira:** Aí eu aproveitei para criar ali aqueles épicos que eu estavam que eu estava devendo, os épicos de LOA, de fire engin e o épico de repossession. Então, deixei tudo certinho aqui. Já fiz os comentários na tesc para que simples porque não tem muito que comentar. Acho que maior detalhamento a gente vai encontrar na atividade em si.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Agora estranho que não tá linkando.  
**Henrique Luiz Sousa:** É que que não tá lincando quê?  
**Rudolfo Borges Oliveira:** Isso mesmo.  
**Henrique Luiz Sousa:** Pera aí, eu não vi.  
**Rudolfo Borges Oliveira:** Eh, se eu clico aqui na Ah, tá. Porque tá na história.  
**Henrique Luiz Sousa:** É.  
**Rudolfo Borges Oliveira:** É que tá na na tesque, né?  
**Henrique Luiz Sousa:** Hã.  
**Rudolfo Borges Oliveira:** Não tá na tá no no épico. Deixa eu ver se aqui no épico tá certo.  
**Henrique Luiz Sousa:** É.  
**Rudolfo Borges Oliveira:** É, eu fiz o peguei o template lá e coloquei aqui as informações básicas sobre o que representa.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** E já associei aqui as tesques aqui, na verdade, a a esse a cada um ali do dos épicos que eu tinha criado.  
   
 

### 00:11:54

   
**Henrique Luiz Sousa:** Beleza. Boa.  
**Rudolfo Borges Oliveira:** E a gente já tinha Ah, tá.  
**Henrique Luiz Sousa:** Eu é eu vi que elas estavam sem iniciativa ainda. Eu associei os écossos nas iniciativas também. Você criou você criou três, né?  
**Rudolfo Borges Oliveira:** Esse ponto, exatamente.  
**Henrique Luiz Sousa:** Lowan, File, Fire Engine e Repossession, né?  
**Rudolfo Borges Oliveira:** Eu até procurei ali como fazer, mas aí eu ia falar exatamente isso que eu não sei, não entendi ali ainda como funciona esse ponto de associar a iniciativa.  
**Henrique Luiz Sousa:** Bord.  
**Rudolfo Borges Oliveira:** Aí acho que eu ia comentar exatamente isso, mas acho que a gente tinha aqui para para essa semana aí atividade ali pro pessoal ali suficiente para essa semana, talvez até para outra.  
**Henrique Luiz Sousa:** Uhum. Uhum.  
**Rudolfo Borges Oliveira:** E aí durante essa semana eu vou ali puxando ali o os demais serviços. Faltam poucos, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Mas tem acho que mais uns três ali, eu acho, que aí eu vou puxando ali pra gente eh já tem ter também ali no nosso backlog. Acabei conversando depois com os meninos ali naquele dia que nós ficamos sobre a necessidade de refinar essas atividades, né, de de onde a gente só muda o header, cria o togo e muda o header.  
   
 

### 00:12:46

   
**Henrique Luiz Sousa:** p\*\*\*\*. Uhum.  
**Rudolfo Borges Oliveira:** Eles falaram que tudo bem, que não faz sentido realmente.  
**Henrique Luiz Sousa:** Ah, beleza.  
**Rudolfo Borges Oliveira:** Então acho que eu vou seguir essa estratégia de, eu acho que talvez não puxar tudo para cá, não sei o que que você acha.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Mas ou pelo menos deixar lá no backlog, mas a gente talvez não faça sentido a gente refinar porque muito é mais do mesmo ali, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Mais do mesmo.  
**Henrique Luiz Sousa:** É, eu concordo.  
**Rudolfo Borges Oliveira:** Mas eu já vou tent né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Vou tentar mapear logo tudo porque fica tudo mapeadinho. Já vou te passando, cri os épics, vou te passando ali pra gente já ter tudo certinho.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Mas eu acho que cabe, tá tá andando bem, cara. É bem provável ali que a antes mesmo do final de novembro a gente consiga, né, entregar essas que depende muito também, é difícil afirmar porque depende muito também do dos dos outros times, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** É porque aí tem que PR, os caras ficam às vezes trava, tal, então não dá muito para afirmar.  
   
 

### 00:13:38

   
**Henrique Luiz Sousa:** Revisão deles, né? Uhum. Tá.  
**Rudolfo Borges Oliveira:** Mas assim, do nosso lado, eu acho que acho que até o final de novembro ali a gente já tem ali e essa pelo menos a implementação pronta, né?  
**Henrique Luiz Sousa:** Uhum. Uhum. Eh, eu tinha um ponto que eu queria te perguntar com relação ao ao sidek kick, né?  
**Rudolfo Borges Oliveira:** Certo.  
**Henrique Luiz Sousa:** Eh, a gente já não poderia deixar ele ligado e com uma velocidade mais baixa já começar em migrando as coisas mais antigas.  
**Rudolfo Borges Oliveira:** Então, da forma como ficou ali, né, que foi o que foi sugerido, eu tinha pensado no end point que dava essa possibilidade pra gente de passar um range e tal, né?  
**Henrique Luiz Sousa:** Угуm.  
**Rudolfo Borges Oliveira:** Mas aí meio que foi discutido ali e aí seguiu a linha do script e aí da forma que tá, a gente não consegue migrar um um bloco, sabe? um conjunto só migra todo.  
**Henrique Luiz Sousa:** Aham. Tem que ser. Ah, entendi. Tem, tem que rodar para tudo. Tá bom.  
**Rudolfo Borges Oliveira:** Exato. Aí o que eu fiz para conseguir ali ter um uma eh manter a saúde do do service, né?  
   
 

### 00:14:46

   
**Rudolfo Borges Oliveira:** Eu eu fiz uma paginação na consulta dos dados, então ele vai paginando ali, acho que foram 1000 eh itens a por página para alimentar o sidekick.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** E o side kick eu acabei configurando semana passada um rate limits de eu tinha configurado 5.000 e aumentei depois de uma conversa ali no tradu participou, aumentei para 10.000 uma vazão de 10.000 ali por minuto.  
**Henrique Luiz Sousa:** É, eu vi. Aham. Uhum.  
**Rudolfo Borges Oliveira:** Eu acho que é um bom número. São 500.000 é itens, a gente vai ali e consumir ali menos de uma hora, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Acho que é isso.  
**Henrique Luiz Sousa:** É. Tá bom.  
**Rudolfo Borges Oliveira:** Então, eh, fora do horário.  
**Henrique Luiz Sousa:** E essa migração a gente precisa executar fora do horário, né, de trabalho.  
**Rudolfo Borges Oliveira:** Exatamente. Exatamente.  
**Henrique Luiz Sousa:** Uhum. Tá bom.  
**Rudolfo Borges Oliveira:** Aí, se nessa traduir e achar que 10.000 meio ainda é pouco, a gente tenta bolar um plano de escalar, eh, escalar person e aumentar a vazão ali do do side kick, porque assim, no final, eu acho que o  
   
 

### 00:15:32

   
**Henrique Luiz Sousa:** Hum. Uhum.  
**Rudolfo Borges Oliveira:** consumo do sidek kick não vai não interfere muito no no processamento, quer dizer, não é o que vai definir o processamento, a vazão do processamento, porque que vai só chamar o end point de personando os dados que vai  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** para uma fila. Então essa o consumo dessa fila é que vai determinar a vazão ali da migração, né?  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Então, eh, acho que dá até para aumentar ali, talvez no site kick jogando um volume maior, mas no final vai cair na fila e a gente não tem certeza que vai isso.  
**Henrique Luiz Sousa:** Sim. Sim. vai cair na fila e a gente vai ter a limitação dos nossos pods. Aí a gente pode até pensar em escalar os pods, né?  
**Rudolfo Borges Oliveira:** Exato. Exatamente isso aí mesmo, porque não vai ser o side, não é o rate limit que vai que vai eh eh de fato definir o o truput do processamento.  
**Henrique Luiz Sousa:** Boa. Uhum. Uhum.  
**Rudolfo Borges Oliveira:** Acho que o o rate limit é só também para não ter um DDOS ali, né? Sei lá, jogar 500.000 mil de vezes ali e derrubar o nosso serviço, mas foi mais para ter um controle sobre esse consumo desse end point.  
   
 

### 00:16:39

   
**Rudolfo Borges Oliveira:** Mas eu acho que dá.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Olhando ali de Dog, a gente tem 30 request por segundo, mas sobra muito, sabe? Sobra muito mesmo em pers.  
**Henrique Luiz Sousa:** Uhum. Sim. Sem contar que no horário não vai ter essas 30, né?  
**Rudolfo Borges Oliveira:** Então dá pra gente aumentar ainda um pouco esse esse troput ali do do serv para pers. Exatamente. Não há nem as 30 a gente vai ter. Exatamente.  
**Henrique Luiz Sousa:** É. Ah, não. Beleza. Mas tá, tá tranquilo, então.  
**Rudolfo Borges Oliveira:** Mas é isso. Acho que infelizmente a gente não vai conseguir. Eu conversei com Aurélio sobre isso e a ideia que ele deu e aí fez sentido para mim.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Eu tava muito preocupado que a gente tinha conversado ali da gente ter um conjunto de dados para testar, né, para validá-la ali e tal antes de de habilitar os 500.000.  
**Henrique Luiz Sousa:** Uhum. Man  
**Rudolfo Borges Oliveira:** Eh, mas ele deu a ideia da gente chamar end point.  
   
 

### 00:17:24

   
**Rudolfo Borges Oliveira:** Então a gente pega alguns dados de produção, ele ajuda, ajudaria a gente nesse sentido. A gente iria chamando handp ali, validando caso a caso e aí tendo a certeza que tá tudo OK, aí a gente só habilita o script para poder fazer todo o resto ali do dos casos, né, que estão lá paraa migração. Aí ficou mais ou menos assim definido.  
**Henrique Luiz Sousa:** Ah, beleza. Uma maravilha, cara.  
**Rudolfo Borges Oliveira:** Eu acho que tá tá bem encaminhado assim pra semana a gente tem atividade, mas qualquer coisa se achar que vale já dar uma atenção ali e mapear o restante, você vai vai me pingando que aí eu vou vou mapeando ali o que tá o que tá faltando.  
**Henrique Luiz Sousa:** Tá. Eh, cara, eu acho que o atividades para pro pros meninos puxarem tem, né? O o que mais tá me preocupando agora é a gente olhar pro green care mesmo e puxar o alinhamento, né, com as áreas, que esse alinhamento vai determinar ali a o momento de virada. E como já estamos em 3 de novembro, acho que a gente tem que tem não correr com desenvolvimento, né, mas correr com a comunicação ali, com os alinhamentos, com o time de de operações, collections e fins.  
   
 

### 00:18:19

   
**Rudolfo Borges Oliveira:** Sim. Certo?  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Eu vou ver se eu consigo aqui dentro desses estudos que tô fazendo, se eu consigo alguém ali que esteja mais próximo ali, que seja usuário mais frequente. Eu vou te vou te sinalizando ali também.  
**Henrique Luiz Sousa:** O pro alinhamento, eu eu falei com a Val lá no Imperson e ela já deu o caminho das pedras, tá?  
**Rudolfo Borges Oliveira:** Hum. Ábua.  
**Henrique Luiz Sousa:** Vou puxar uma cal com ela, com a Lê e com a direção, o pessoal de operações. Aí eles, cada um vai adicionando os membros dos seus times.  
**Rudolfo Borges Oliveira:** Certo. Так.  
**Henrique Luiz Sousa:** A ideia vai ser que a gente alinhe com todos eles e a gente chegar com uma data setada ali, falar assim: "Ó, gente, a partir do dia, sei lá, dia primeiro de dezembro, ah, os dados não serão mais alterados via Green Care, os dados serão alterados viaffice person, a gente vai executar a migração, vai ser assim, assim, assado tal, tal. Tem essa documentação que ensina como fazer, tem esse vídeo que ensina para onde você vai para editar os dados, assim, assim, assim. você precisa solicitar essa permissão antes desse prazo e validar se tá tudo bem, né?  
   
 

### 00:19:32

   
**Rudolfo Borges Oliveira:** Tá não.  
**Henrique Luiz Sousa:** Então, a gente já vai passar o beabá para eles ali, o passo a passo.  
**Rudolfo Borges Oliveira:** Perfeito.  
**Henrique Luiz Sousa:** Então, eh, é importante a gente abrir um card de documentação desses fluxos. Eu vou eu vou abrir dentro do servicing e depois a gente e a gente documentar ali como que vai ficar a o processo de edição de dados que não é mais no Green Care, que é que vai ser  
**Rudolfo Borges Oliveira:** Certo.  
**Henrique Luiz Sousa:** no backoffice e mostrar como que funciona.  
**Rudolfo Borges Oliveira:** Tá beleza. Fechado.  
**Henrique Luiz Sousa:** Beleza?  
**Rudolfo Borges Oliveira:** Fechado. Eu posso também ajudar aqui. Posso tentar gravar alguma coisa. Não sei se o vai querer puxar, mas posso dar dar ajudar também nesse sentido.  
**Henrique Luiz Sousa:** Aham. Ah, beleza. Maravilha. Já vai tá com a com a mão na massa aí. Dá uma gravadinha na tela. Já já ajudo.  
**Rudolfo Borges Oliveira:** É exato. Vamos tentar tentar fazer uma voz de de A aqui. Eu eu eu gravo a tela e coloco uma voz de a uma voz locutor.  
**Henrique Luiz Sousa:** Boa, boa.  
**Rudolfo Borges Oliveira:** Bo fechado.  
**Henrique Luiz Sousa:** É, não. Beleza. Ou se não, a voz de a fica legal, mas se não der para pôr também não tem problema não.  
**Rudolfo Borges Oliveira:** Sim, sim.  
**Henrique Luiz Sousa:** Acho que mais um vídeo mostrando já.  
**Rudolfo Borges Oliveira:** Vai.  
**Henrique Luiz Sousa:** Mas gostei da ideia. Boa. Fechado. Valeu, Rodolfo. Boa semana.  
   
 

### A transcrição foi encerrada após 00:20:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr