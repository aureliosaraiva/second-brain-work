# **ð Observações**  

 dez. 8, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDhUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?usp=drive_web&tab=t.nla0aemy7esr) 

  
  

### **Resumo**

Revisão de backoffice e orquestrador andou com validações de staging e alinhamento de limites de crédito  
  
**Backoffice e Cadeia de Renda**  
Tarefas de backoffice foram concluídas para troca de garantia e cenários da cadeia de renda foram validados. Orquestrador priorizará a liberação do sinal de alteração.  
  
**Regras de Limites e BASSEM**  
Bug em produção fazendo pricing ignorar limitadores da LAP foi identificado para discussão. Fluxo seguirá adaptações necessárias avaliadas pela equipe.  
  
**Validações de Endereço**  
Regra no backoffice impede aprovação de residências com endereço incompleto para garantir integridade. Testes no widget de análise foram demonstrados e orientados.

  
  

### **Decisões**

## **Alinhada**

  - **Encaminhamento obrigatório de reanálises para a mesa** Ficou alinhado que qualquer refluxo de reanálise de crédito que tenha passado anteriormente pela mesa deve retornar obrigatoriamente para avaliação da mesa.
  - **Tratamento de endereços incompletos e ausência de CEP** Ficou alinhado que leads sem CEP serão descartados na aplicação inicial e erros por endereço incompleto resultarão em rejeição para destravar a esteira.

  
  

### **Próximas etapas**

  - \[Mariana Munari\] Cobrar Authorization: Cobrar a aprovação ou reprovação da tarefa de authorization do backoffice junto à equipe responsável.
  - \[Mariana Munari\] Analisar Canal de Alertas: Finalizar o relatório em PDF com a análise de redução de ruídos do canal de alertas e disponibilizá-lo para a equipe.
  - \[Renan Santos\] Validar Restrição de Escrita: Realizar a validação da alteração para restringir a escrita na lap e validar os pull requests pendentes da stack.
  - \[Renan Santos\] Refinar Bug de Orquestrador: Refinar a descoberta do bug no orquestrador de campo que descarta o líder em refluxo e gerar o card correspondente.
  - \[Renan Santos\] Investigar Solução NR: Investigar a solução proposta pelo time de NR para as estratégias de steps no factory de inteligência artificial.
  - \[Tatiana Nogueira\] Unificar Workflow: Conversar com Marcelinho para alinhar a organização e unificação do workflow de negociação para extensão de prazo.
  - \[Vinicius Rodrigues\] Discutir Regra Pricing: Abrir uma thread de discussão técnica sobre a inconsistência da regra de pricing em produção e o comportamento de coleta do Bassem.
  - \[The group\] Treinamento Pare e Verifique: Realizar o treinamento obrigatório chamado Pare e verifique reporte até quarta-feira.
  - \[Vinicius Rodrigues\] Agendar Reunião Pricing: Agendar uma reunião com o time de pricing para tratar da regra de limitadores e a coleta de dívidas do Bassem.
  - \[Gustavo Bertolino\] Implementar Regra Mesa: Implementar a regra de encaminhamento obrigatório para a mesa de crédito sempre que houver reanálise de crédito em refluxo de situação profissional.
  - \[Mateus Alcova\] Adicionar Critérios: Adicionar os 2 novos critérios e realizar os testes necessários após a implementação.
  - \[Mateus Alcova\] Remover Trava LAP: Remover a trava de endereço existente na LAP.
  - \[Leonardo Willers Alves Pinto\] Reimplementar Testes UI: Realizar o novo deploy da atualização no ambiente de staging e validar o comportamento da interface.

  
  

### **Detalhes**

**Atualizações de Backoffice e Redução de Ruídos de Alerta**: Mariana Munari informou que concluiu todas as tarefas de backoffice para troca de garantia, restando apenas a aprovação do PR de autorização ([00:01:57](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.bimgvipriqxt)). Além disso, Mariana Munari está elaborando um artefato em PDF com uma segunda análise para a redução de ruídos no canal de alertas de sniper ([00:04:32](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.lb7sk6ds99l8)).

-----

**Nova Cadeia de Renda e Orquestrador**: Gustavo Bertolino relatou a validação de cenários e casos de borda da nova cadeia de renda ajustada com LAP e staging, cujas evidências constam no PR da stack. Gustavo Bertolino está puxando as tarefas para liberar primeiro o orquestrador e, em seguida, o backoffice como ponto de entrada do sinal de alteração ([00:04:32](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.lb7sk6ds99l8)). Renan Santos abriu PRs para restringir a escrita na LAP e mencionou que um bug no orquestrador descartava o lead durante o refluxo, card que está em andamento ([00:05:53](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.7ql92mw7mngf)).

-----

**Alinhamento sobre Workflow de Negociação e Licença**: Tatiana Nogueira mencionou a criação de um novo workflow de negociação para extensão de prazo e solicitou que Marcelo alinhe a arquitetura com a visão do orquestrador, visto que Renan Santos entrará de licença em janeiro ([00:07:13](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.uv32v1x0rezp)).

-----

**Análise de Alçada e Divergências de Dívidas do BASSEM**: Vinicius Rodrigues levantou uma spike sobre a consulta do BASSEM para todos os leads e identificou um bug em produção onde o pricing ignora os limitadores salvos na LAP, considerando apenas o output de crédito inicial ([00:08:17](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.hziy5kqib876)). Vinicius Rodrigues abrirá uma thread para discutir o problema com o time de pricing, visto que o comportamento difere entre staging e produção ([00:10:24](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.25448qlpn3py)).

-----

**Regras de Execução para Limites de Crédito e BASSEM**: Vinicius Rodrigues e Renan Santos discutiram as complexidades técnicas de inserir a step do BASSEM e o cálculo de limites de crédito de forma independente ou em ordem invertida no fluxo ([00:11:14](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.y0faern7owum)). Ficou alinhado que o fluxo seguirá as adaptações necessárias avaliadas pela equipe ([00:13:46](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.lm6ekd7sdwr5)).

-----

**Validações de Endereço e Tratamento de Endereços Incompletos**: Mateus Alcova implementou a regra no backoffice para impedir que analistas de formalização aprovem residências com endereço incompleto ([00:14:55](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.xg6o7s539cah)). Mateus Alcova também definiu que enviará para rejected quando houver erro na isenção com endereço incompleto, descartará leads sem CEP diretamente na LAP, e tratará riscos na análise de residência da IA Factory ([00:32:06](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.bdx99i49c1j)). Vinicius Rodrigues e Gustavo Bertolino alinharam que, apesar de espalhadas, essas regras garantem a integridade até que o motor responda adequadamente ([00:36:51](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.edkliy79m056)).

-----

**Avisos Gerais e Treinamento Obrigatório**: Renan Santos lembrou a equipe sobre a obrigatoriedade do treinamento Pare e Verifique Reporte com prazo até quarta-feira ([00:17:25](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.gw6hwjpjkq8u)).

-----

**Regra Global de Reanálise de Crédito e Retorno à Mesa**: Renan Santos e Vinicius Rodrigues reforçaram a regra global de que qualquer reanálise de crédito que tenha passado pela mesa de crédito deve obrigatoriamente retornar à mesa e não pode ser tratada de forma totalmente automatizada ([00:18:33](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.qr35bymf4zzb)) ([00:21:15](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.ehga5jlyfy2s)). Gustavo Bertolino ajustará a implementação no orquestrador para garantir que o refluxo com intervenção prévia da mesa acione o fluxo manual ([00:24:30](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.em92si8lys0x)) ([00:26:10](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.uglmkn6u3xyu)).

-----

**Alinhamento com o Time de Pricing**: Vinicius Rodrigues expressou receio em alinhar via texto com o time de pricing sobre o impacto das regras de BASSEM e limitadores ([00:27:21](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.nra5g0sjsv82)). Renan Santos orientou Vinicius Rodrigues a marcar uma reunião síncrona com Marcelo à tarde, entre 13h30 e 15h00 ([00:30:17](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.6h09tr63j582)).

-----

**Suporte a Testes no Widget e Ambiente de Staging**: Leonardo Willers Alves Pinto compartilhou a tela para testar o comportamento do widget de análise de crédito e a seleção de ofertas ([00:39:35](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.b30u8lire8yk)). Vinicius Rodrigues orientou Leonardo Willers Alves Pinto a enviar um post para o endpoint proposal choice para simular o status pending ([00:40:19](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.euk6h4icqtq8)). Gustavo Bertolino e Mateus Alcova explicaram o comportamento dos steps cancelados e orientaram sobre testes locais ou refazer o deploy em staging, após Leonardo Willers Alves Pinto constatar que seu deploy anterior havia sido sobrescrito ([00:43:01](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.jmetyk4pmlyy)) ([00:44:42](https://docs.google.com/document/d/1RfMVa_CrMO-e4dNlnObxbqnXV5rTJkqE6CtdK_tKEvk/edit?ouid=108913238464406425154#heading=h.sttcvls447wd)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=RaF76y-m7_GZz5Fi1g8ZDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 8, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:04**

  

**Leonardo Willers Alves Pinto:** E aí, Renan?

**Renan Santos:** Bom dia. Deixaar meu volume aqui. Aí.

**Leonardo Willers Alves Pinto:** Vai

**Renan Santos:** É, a internet não tá das melhores.

**Leonardo Willers Alves Pinto:** no escritório. Vixe, senhor.

**Renan Santos:** Muita gente não tava esperando tanta gente, certo? Tem que botar mais hub aqui. Tem uma mandando em cada sala, entendeu? Pior que se olhar aqui o sinalzinho fica na metade mesmo, tipo, é como se eu tivesse longe do spot mais próximo aqui, né, de internet.

**Leonardo Willers Alves Pinto:** Ah, você tá em qual?

**Renan Santos:** O 30

**Leonardo Willers Alves Pinto:** E você tá naquelas salinhas da direita, né? Você saiu do elevador paraa direita, né?

**Renan Santos:** sair não,

**Leonardo Willers Alves Pinto:** Ou não?

**Renan Santos:** tô do outro lado do elevador, o lado oposto que o elevador fica,

**Leonardo Willers Alves Pinto:** Do outro. É,

**Renan Santos:** que onde fica a maioria das mesas.

**Leonardo Willers Alves Pinto:** então tem umas salinhas que é muito ruim, muito ruim. Aquelas salinhas que ficam para trás do ali onde o Sérgio normalmente faz o town hall.

  
  

### **00:01:04**

  

**Leonardo Willers Alves Pinto:** Nossa,

**Renan Santos:** Aham.

**Leonardo Willers Alves Pinto:** ali esquece, ali não pega de jeito nenhum.

**Renan Santos:** É,

**Leonardo Willers Alves Pinto:** Teve uma vez que a gente tava aí,

**Renan Santos:** antes não tinha problema.

**Leonardo Willers Alves Pinto:** eu tava no 4G, no 5G, né? O Renato me zoou outro dia que eu falei 4G.

**Renan Santos:** tá com celular velho.

**Leonardo Willers Alves Pinto:** Não, meu só é novo. É costume de

**Renan Santos:** É que a gente vê do 4G, né, cara? Quem é mais pouco mais velho pegou ainda. Mas o na época do 3G ninguém falava isso, né? Porque não era comum ter internet. Inclusive tá aqui, ó. O Léo tá com o 4G dele lá usando internet. É, eu falei ele é mais comum. A gente fala 3G, ele é 4G. Tem gente que fala 5G. Eu sou do do 4G também, cara. 3G não, mas eu não falava 3G, não cheguei até esse aqui.

**Leonardo Willers Alves Pinto:** É, não, deixa eu conectar meu 3G aqui.

  
  

### **00:01:57**

  

**Erika Miwa Takahama:** Так.

**Leonardo Willers Alves Pinto:** Não, nunca falei isso não.

**Renan Santos:** Teu nome pega, né? E falar dados móveis, né, cara? Você vai falar 3G, 4G.

**Leonardo Willers Alves Pinto:** Ja.

**Renan Santos:** É.

**Vinicius Rodrigues:** Qu pontinha?

**Renan Santos:** Bom dia.

**Gustavo Bertolino:** Bom dia,

**Renan Santos:** Bom dia, pessoal.

**Gustavo Bertolino:** pessoal.

**Renan Santos:** Bom dia,

**Erika Miwa Takahama:** Bom dia, Ja.

**Renan Santos:** pera. Peras Também a gente não vai compartilhar a tela porque eu normalmente não tenho cabinho, mas daí daqui a pouco eles entram aí. Wi-Fi.

**Mateus Alcova:** E aí, turma, bom dia.

**Renan Santos:** Bom dia.

**Gustavo Bertolino:** Bom dia, Ja.

**Renan Santos:** Quem puxa tela hoje? Sniper. Ainda tem essa regra. Ah, então vai lá, man. Bora.

**Mariana Munari:** Estão vendo aí?

**Renan Santos:** Sì.

**Mariana Munari:** Bom, eh, eu subi todas as tarefas de da parte do backofice, né, da troca de garantia. Só ficou essa de autorization. Eu vou cobrar novamente o pessoal para ver se eles aprovam ou reprovam, né? Não sei, o PR.

  
  

### **00:04:32**

  

**Mariana Munari:** E aí eu sigo nessa do da parte de sniper ah para redução de ruídos lá no nosso canal de alertas. Eu tô fazendo, eu já fiz uma segunda análise e aí eu tô montando um PDF, um artefato também para mandar para vocês no canal, para vocês darem uma olhada,

**Renan Santos:** Вот.

**Mariana Munari:** paraa gente seguir com as alterações. E da minha parte é isso. Eu ainda, eu também fiz uma, um relatório com todas as alertas que tem lá no canal, mas eu ainda não comecei a atuar neles para passar pras meninas também de componentes. E é isto

**Gustavo Bertolino:** Bom, eh, tem um último per lá da nova cadeia de de renda, cadeia ajustada, se puderem dar uma olhada. Eh, ontem eu passei o dia validando ali os cenários e corner cases com lap dama e depois com a lap stagion. Consegui cobrir bastantees cenários ali, tá evidenciado também no PR ali da caudda do do stack. Eh, e aí eu tô puxando já essas tarefas de liberar primeiro o orquestrador e aí logo em seguida a gente poderia liberar o backoffice,

  
  

### **00:05:53**

  

**Renan Santos:** Так.

**Gustavo Bertolino:** que é o ponto de entrada ali do sinal, né, de alteração. Eh, tem a tarefa do Léo, né, se eu não me engano. Eu tô validando aqui também já em staging esse cenário em que eh havendo reanálise de crédito, precisa bloquear a tela lá do widget também. Então, eu já tô fazendo esse teste em paralelo aqui com a com a skill que eu criei aqui para fazer esses testes em stage.

**Renan Santos:** Eu

**Mariana Munari:** Sì.

**Renan Santos:** já abri lá alguns PRs, né? Tem uma stack lá com alguns PRs, mas ainda não consegui parar para validar essa alteração lá para restringir a escrita lá na lap. Em paralelo lá também, o Renato identificou um buck lá na no orquestrador do campo, um que em uma parte específica lá que quando faz refluxo ele acaba descartando o lídero, né? Coloquei aqui aí para dar uma refinada aqui para ver para gerar o card lá. Eh, tá tá em andamento também, tá? E tem outros, tem vários PRs ali de NR, tem do time de AI Factory também.

  
  

### **00:07:13**

  

**Renan Santos:** Tô vendo esses perts aí. Eu vou até puxar o time de NR lá para entender a solução que eles colocaram, que acho que complica um pouquinho que a gente espera de estratégia ali de de steps, né? Como usar steps, tal. Aí pretendo a solução lá.

**Tatiana Nogueira:** Bom dia. Ô Marcelinho, depois eu queria até falar com você porque eu tava falando com a Aurelio agora em outra reunião e aí eu falei, estamos criando outro workflow de negociação lá, né, de para extensão de prazo. Aí o Aurelio falou: "Mais um separado". Tipo, já tá errado o ftil pap tá separado, a gente vai ter que em algum momento unificar. E aí eu falei: "Então de negociação tem que estar junto também". Ele idealmente sim. Daí eu pedi para ele puxar você para conversar, porque ele falou que você é o owner ali do orquestrador. Então, para você trazer essa visão ali de como que a gente pode, como que a gente pode organizar isso,

**Renan Santos:** Não, beleza.

**Tatiana Nogueira:** mais trabalho para você.

  
  

### **00:08:17**

  

**Tatiana Nogueira:** Quando você sai de licença mesmo?

**Renan Santos:** Em janeiro,

**Tatiana Nogueira:** Meu Deus, jura por Deus?

**Renan Santos:** mas assim, tá tá arriscado,

**Tatiana Nogueira:** Ah,

**Renan Santos:** né? A gente nunca sabe,

**Tatiana Nogueira:** caramba. É,

**Renan Santos:** né?

**Tatiana Nogueira:** pode ser antes, então já pode ser a qualquer momento. Meu Deus. Tá bom, vamos acelerar aí para falar com você. Yeah.

**Mariana Munari:** M.

**Renan Santos:** da tática.

**Vinicius Rodrigues:** Boa.

**Mariana Munari:** Yeah.

**Vinicius Rodrigues:** Tá sem, eu tô sem tesquec ali. Eu lembrei de criar agora pela manhã para cobrir aquela spike que a gente conversou ontem, né, que é para eh dar a alçada. E aí só fiquei em dúvida em qual época que eu boto essa tarefa. Daí, Renan, se tiver alguma sugestão, mas que que eu encontrei, tá? Que que eu tava analisando? O impacto da gente fazer a consulta do Bassem para todos os leaders. Porque qual que é o esperado? Uma vez que você tem déficitos Benem cadastrados, eh, quando a gente for precificar, Pricing vai ler essas dívidas e não a dívida total que já vem no output da análise de crédito.

  
  

### **00:09:16**

  

**Vinicius Rodrigues:** Eu tava tentando comparar essas duas fontes, né? Porque hoje a gente hoje quem passa pela análise automática, se eh o o comprometimento de renda total é baseado nesse valor de dívida que vem da AC, quem passa pela mesa se baseia nessas dívidas que vem que a gente que a gente busca do RDA. Então é entender o imp o se essas informações são coerentes. E aí o que que eu encontrei, cara? Na verdade eu vi que em produção hoje só a ele só acata o que vem da LAP, os as dívidas do Bassem, os limitadores sobrescritos, quando é a mesa precificando, ou seja, se o initial user é o pessoal lá do do backoffice da de de crédito. Então, lá mais tarde, quando a gente vai fazer o proposal play ou quando o usuário vai ver a tela de oferta, ele ignora tudo que tá na lap, ele volta a olhar só pro output de crédito. Então, o que a mesa tá fazendo hoje não serve para nada, não serve. E os limitadores que elas definem não são lidos por crédito na hora que na tela de oferta, proposem, enfim, quando não é quando não é crédito fazenda.

  
  

### **00:10:24**

  

**Gustavo Bertolino:** Mas, mas então é um bug, não é isso?

**Vinicius Rodrigues:** É um bug, é, não é o comportamento que a gente alinou com eles aí. E e por que que a gente não pegou isso? Porque em staging é assim, tem variação entre stag e produção. Em stagem o comportamento é o esperado, tipo sempre se basear no que tá na lap, mas em produção ele não se ele não faz isso.

**Gustavo Bertolino:** Mas é é price que não tá não não tá catando o que tá armazenado na lapis,

**Vinicius Rodrigues:** Daí é isso é pricing,

**Gustavo Bertolino:** certo? Ah,

**Vinicius Rodrigues:** isso foi a regra deles lá que eles implementaram,

**Gustavo Bertolino:** tá.

**Vinicius Rodrigues:** por isso que a gente não tinha muita visão.

**Gustavo Bertolino:** Putz.

**Vinicius Rodrigues:** Daí acho que vou levantar um, abrir uma trade ali para discutir isso, tá? Eh, porque, pô, é isso, né? E é totalmente o indesejado. E é isso. Fora isso, sigo aí nas na análise da Spike.

**Renan Santos:** Acho que acho que é de flag mesmo que eles tinham falado uma vez, Marcelo tinha falado que tinha flag lá.

  
  

### **00:11:14**

  

**Vinicius Rodrigues:** Não, esse caso em específico tá chumbado eh por ENV. Eh,

**Renan Santos:** Ah,

**Vinicius Rodrigues:** isso é não é nem flag.

**Renan Santos:** boa. Abre a tradu crédito risco mesmo. E acho que eles estão lá no time de price também.

**Vinicius Rodrigues:** Belê.

**Mariana Munari:** F.

**Renan Santos:** Boa. Aí,

**Mariana Munari:** M.

**Renan Santos:** mas aí sobre a solução ali, você ainda tá investigando, né? Como que a gente vai esquema da step lá? se vai rodar para todo mundo bastência.

**Vinicius Rodrigues:** Isso é o a parte mais chata é isso. Se tiver impacto rodar o bastante para todo mundo, aí eu não tô conseguindo ver uma solução em que a gente não roda o créit ou e a outra solução é criar uma step dedicada para essa alçada. Então, mas eu queria evitar isso porque é mais um step ali. fazendo uma coisa minúscula.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Tá, o crash,

**Vinicius Rodrigues:** Vamos.

**Renan Santos:** o crash limites podia ser independente do basin também, né? Tipo, workflow define se eu preciso rodar o bassen e depois o credit limit.

  
  

### **00:12:11**

  

**Renan Santos:** E o credit limit ele funciona independente de eu ter rodado o bassin ou não. Ele não precisa necessariamente ser dependente da step do bassen, né? Porque quando não, eu uso a mesma step, eu rodo a mesma step, mas ela vai fazer coisas diferentes ali de acordo com o que veio antes, né? Então, mas esse é o problema. Mas o não, não que ela vai fazer diferente, né? Mas ela vai buscar o bassen. Não tem o bassen? Segue sim. A step de bassen, tipo, grava na lap, né? Pelo que eu entendi.

**Vinicius Rodrigues:** Isso vai acontecer na prática, vai acontecer isso. É, se se você se a gente bora imaginar dois fluxos independentes, né? O a gente vai botar o credit limits para rodar antes do depois da AC, eh, para entender se a gente deriva pra mesa ou não. E é esse crash limits, quando a gente precificar, ele vai ser baseado só nos outputs que vem de crédito. Ele nunca vai ler nada da Lap porque não tem nada escrito lá.

  
  

### **00:13:02**

  

**Vinicius Rodrigues:** A aí quem quem vem pela mesa de crédito, como hoje tem o Bassem no meio do caminho, aí ele vai considerar essas dívidas do Bassem. Então vai ser como é hoje, né? Porque hoje um lead aprovado, automaticamente a gente não captura dívida do BA 100, ele se baseia na na no total BM que a mesa de crédito já consultou anteriormente. Então seria o mesmo comportamento de hoje, sabe?

**Renan Santos:** Entendi. É sim,

**Vinicius Rodrigues:** Você ficou claro?

**Renan Santos:** sim. É que o o problema do Ben Ben Reli é que se eu vier pelo se eu se a a análise de crédito for aprovada aí cai vai pro credit limit o credit límites da Grezog eu preciso rodar o bast

**Vinicius Rodrigues:** Aí você tem que isso você inverteria,

**Renan Santos:** também só

**Vinicius Rodrigues:** né? Você rodaria o Ben depois que você identificou que tem alçada e que tem que mandar pra mesa.

**Renan Santos:** isso. Só que se eu rodar ele depois eu tenho que rodar o crash limit de novo para recalcular com base nos daquelas

  
  

### **00:13:46**

  

**Vinicius Rodrigues:** É, exato.

**Renan Santos:** dívidas boa.

**Vinicius Rodrigues:** Aí pode ser uma diferença no valor.

**Gustavo Bertolino:** nas dívidas Bem. Eh

**Vinicius Rodrigues:** To.

**Renan Santos:** Beleza. Então vamos seguir aqui, mas depois a gente é depois

**Mariana Munari:** Leonardo. Ч.

**Leonardo Willers Alves Pinto:** Ah, atualizou. Eh, eu tô já testando, tá? stage. Eh, o Vini até tava dando um apoio para mim, que eu não tava conseguindo testar em stage, mas aparentemente agora vai dar certo. E é isso.

**Mariana Munari:** Mati.

**Vinicius Rodrigues:** Aí essa tes é que destrava,

**Mariana Munari:** M.

**Vinicius Rodrigues:** né, G? Que você que já tava testando ali,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** é o comportamento na hub,

**Gustavo Bertolino:** é isso.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Como ele subiu lá em stage, tá ativo, eu tô, eu vou, tô aproveitando esse fluxo para testar aqui no que tang orquestrador, né? Porque aí eu disparo a cadeia aqui e vejo como que tá o widget lá,

**Vinicius Rodrigues:** Belê.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Beleza.

**Mateus Alcova:** Bom, galera, do meu lado, então, sobre o endereço incompleto ali persistiram na nossa esteira, eh eu subi a tarefa ontem do backofice, tá?

  
  

### **00:14:55**

  

**Mateus Alcova:** Então, hoje o analista de formalização, ele não vai conseguir aprovar a tarefa de residência mesmo, eh, mesmo não, né? Tiro mesmo, eh, com o endereço incompleto, tá? O botão de aprovar a tarefa não vai tá ativo. Eh, e aí se ele completa o endereço e salva, o botão fica ativo, tá? Testei em stage, tudo certinho. Ã, e aí a tarefa de longs ali, eh, eu já tinha criado as PRs, era só testar, mas com uma spike que tá em dev ali também. Eh, entrou dois critérios novos que é que eu vejo que é ideal na na tarefa, até para não me destravar também e não depender de motores por hora. Ah, que é basicamente na na step de isenção ali, ela aparentemente o número é obrigatório, tá? na na step de isenção de endereço e aí quando voltar erro e o endereço tiver eh em completo, eu vou mandar para vou alterar para rejected, tá? Eh, e aí eu consigo seguir sem sem me travar um pouco, tá? Eh, e também sobre a validação automática do comprovante ali, eh, tem um, eh, dá erro hoje, tá, Vini?

  
  

### **00:16:13**

  

**Mateus Alcova:** pessoal de motores, tá? Eu tô na trades comentaram que dá erro, tá? Se não tiver um número. Eh, depois do post dele eu posso trazer todas as que eu mapei com a Spike, tá? São alguns cenários novos até com a tá Marcelinho, o que ela tá fazendo ali na na aprovação. E é isso.

**Renan Santos:** Renato tá aqui com a gente,

**Gustavo Bertolino:** Ja.

**Mariana Munari:** vai falar alguma coisa.

**Renan Santos:** não tem teste. Pode pular então.

**Gustavo Bertolino:** M.

**Renan Santos:** Não tem nada. Na verdade tem, né? Você não criou tesquec ali, mas eh a gente falou ontem do fall inteligente lá, tá? O que é uma, acho que era aa segunda prioridade ali. O Renato tá tocando isso, ele tá tocando a parte, mas acho que é bom colocar uma spike depois, alguma coisa. Eu já atendi, acho que só não tá, só não tá ali. Boa. Então d só para ficar mapeado ali para poder a gente ver o ver o andamento. Mas em teoria ele vai tocando, vai tocando por conta própria ali e a gente vai acompanhando, enfim, quando tiver o desenvolvimento em andamento, né?

  
  

### **00:17:25**

  

**Mariana Munari:** Mais algum ponto aqui passar por todo mundo.

**Renan Santos:** Acho que acho que não.

**Mariana Munari:** M.

**Renan Santos:** Eh, a gente tem dois pós aqui. Eu queria dar um recado antes, só tem um treinamento, eu quero lembrar o nome dele aqui. Pare e verifique reporte. É o nome do treinamento. Ele é, pelo que eu entendi, é obrigatório, tá? Eu não veio com a mesma mesma clareza dos outros lá, mas o pessoal falou obrigatório e até quarta-feira a data dele ali que é amanhã. Então separa o tempinho para fazer. Eu não sei o tempo que dura ali, não sei se é muito, se é pouco, é bem tranquilo, boa. Eh, mas parem, parem para fazer ali. E se eu não me engano, é só esse agora, tá? Tinha um outro lá, mas enfim. Eh, é o único único recado aqui. Hoje a gente não tem nenhuma agenda de refinamento nem nada, mas precisarem de alguma coisa depois para fechar algum ponto, fica à vontade para marcar. Então, aí o primeiro é o do Vini aqui.

  
  

### **00:18:33**

  

**Renan Santos:** Vocês querem falar agora ou vocês querem falar outra lá da questão do do das steps ali de bassin, de límit? Eu só ia perguntava lá que eu falei, né, da voz dele, a gente vai reabrir crédito lá, né? Aí quando a gente mandar de volta para crédito, a gente tá tá fazendo aquela regra, né, de se uma vez já foi para crédito, para pra mesa, sempre mandar pra mesa.

**Vinicius Rodrigues:** Isso. A gente, a ideia é implementar isso, né? Mas ainda não tá implementada porque

**Renan Santos:** Ah, boa. Não é só essa preocupação assim da da gente tomar cuidado lá para não esquecer disso,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** né? E aí a gente vai chamar a análise automática,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** mesmo que ela dá pr, a gente vai mandar pra mesa ainda.

**Vinicius Rodrigues:** Esse esse era esse a gente tinha pensado nisso para qual fluxo mesmo? Era o de era de renda já no de renda

**Renan Santos:** Era o refluxo de troca de situação profissional.

**Vinicius Rodrigues:** é situação profissional boa. Então já é para valer essa regra.

  
  

### **00:19:34**

  

**Vinicius Rodrigues:** Então,

**Renan Santos:** Na verdade, essa regra é global, né? Qualquer reanálise de crédito que passou pela mesa não pode ser automática depois.

**Vinicius Rodrigues:** é na esteira antiga, a uma vez na mesa, a mesa soberana.

**Renan Santos:** Não é? Beleza. Beleza. Isso. OK. Essa é global assim esse conceito.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Se tiver se tiver um refluxo e a primeira análise de crédito foi pela mesa, eu tenho que sempre voltar pra mesa. É, pode ser até o IF na chain lá para sempre fazer isso,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** né? Mas a gente não tem essa regra. É, acho que não tem.

**Gustavo Bertolino:** É o que o que o que eu fiz lá na cadeia é tipo, ele vai abrir de novo a reanálise, mas não tem nenhum tipo de if para isso. Se, por exemplo, ele alterou a situação profissional e na primeira vez deu derivação paraa mesa e na segunda por ele ter alterado a situação profissional por uma situação profissional estável, por exemplo, ele pode sair de GRON para aprovado, né?

  
  

### **00:20:23**

  

**Gustavo Bertolino:** Então eu não posso ficar eh inferindo coisas e trazer absorver essa regra aqui do pro lado da BO. Eu acho que isso tem que ficar do lado ali da análise de crédito. Cabe a ela acatar ou não aquela aquela mudança,

**Renan Santos:** O refluxo,

**Gustavo Bertolino:** entendeu?

**Renan Santos:** só para complementar, o refluxo, a gente roda a análise de crédito automática de novo. Então, a step de análise de crédito na hora do refluxo.

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** Isso.

**Renan Santos:** Então,

**Gustavo Bertolino:** o refluxo de a reanálise vai startar do do vai startar a partir da da da análise de crédito automática.

**Renan Santos:** isso não, eu concordo. Só que qual o problema? A gente não tem essa regra hoje lá para análise automática. Só ver para derivar pra mesa. O ideal seria a gente ter um input falando a quantidade de análises manuais que já rolaram para ir a decisão ir lá e mandar Gone, entendeu? Pra gente não alterar motor, acho que por enquanto a gente vai ter que absorver no orquestrador, porque essa é uma regra lá.

  
  

### **00:21:15**

  

**Renan Santos:** A mesa de crédito mexer alguma coisa, se ela voltar em automático, ele vai assumir outros limitadores, vai isoar tudo. Uma vez na mesa, uma vez passou na mesa, passou na mesa e pronto. Sem besteira antiga, pô. Mas a gente tem que ver também e rodar de novo. Eh, entendi. Tem que passar para análise de crédito automático. É, tem que ser automática por causa das da escrita, das coisas e tal.

**Vinicius Rodrigues:** Isso.

**Renan Santos:** E aí logo depois deriva para mesa. Mas aí a mesa o que ela que ela decidiu na proposta anterior, ela pode mudar agora ou vai ficar o histórico, né?

**Vinicius Rodrigues:** o os limitadores que ela sobrescreveu.

**Renan Santos:** É,

**Vinicius Rodrigues:** Mantém, mantém,

**Renan Santos:** mantém. É porque é overde história,

**Vinicius Rodrigues:** mantém.

**Renan Santos:** tá? Over rodar a análise de crédit de novo, não vai limpar nada do que eles já tinham feito antes.

**Vinicius Rodrigues:** É, a gente decidiu não limpar

**Renan Santos:** O que pode acontecer é mudar o rate em classificação de risco, essas coisas.

  
  

### **00:22:04**

  

**Renan Santos:** Tem que mandar análise automática,

**Vinicius Rodrigues:** isso.

**Renan Santos:** tá? vai mudar a taxa do cliente aqui no caso.

**Vinicius Rodrigues:** É, é que é, é. Então isso é um bom ponto, né? Porque quando ele passou pela mesa primeira vez e eh o valor que ele sobrescreve, ele ainda usa como referência o que o motor definiu. Então ele não tenta, ele não coloca muito longe daquilo. Então se a gente passa pela análise crash novo, esse limitador pode mudar e aí ele aquela ele perdeu a referência. Então, overhide vai ser vai tá baseado no no limitador antigo, não no novo. Então, por isso que tem essa regra de sempre passar por eles para eles requarem esse esse limitador sobrescrito.

**Renan Santos:** บ

**Vinicius Rodrigues:** Mas aí acho que de fato a gente acho que a gente não esqueceu de voltar nesse ponto, né? Ali ali na hora que o Gas tava montando o a Chain. Mas isso a gente pegou, Gas conversando com eles assim, indo fazendo um deep dive mesmo, né?

**Gustavo Bertolino:** espremendo,

**Vinicius Rodrigues:** Porque isso porque hoje essa é uma regra que já existe dentro do motor.

  
  

### **00:22:52**

  

**Gustavo Bertolino:** espremendo eles, né?

**Vinicius Rodrigues:** Então isso.

**Renan Santos:** Eles nem sabiam, na verdade. Isso daí eu sei porque eu fiz uma investigação uma vez onde que a gente usa journey na história antiga e eu peguei isso aí. Aí eles aí eu perguntei para eles, ó, isso aqui ainda é fácil. Ah, não, verdade. Toda vez que uma vez que passou tem que mandar pra mesa de novo. Eles nem lembravam da Mas hoje a gente não tem esse problema, cara. A gente tinha combinado de sempre cair pra mesa no chin ali, né? Mesmo que não precisasse.

**Gustavo Bertolino:** Hum.

**Renan Santos:** Problema o o refluxo para mentão,

**Gustavo Bertolino:** A gente falou de de reabrir a reanálise, mas não necessariamente que isso vai fazer cair pra mesa de novo, porque pode acontecer esse cenário na primeira.

**Renan Santos:** mas todos refluxo deveria cair pela mesa.

**Gustavo Bertolino:** Угу.

**Renan Santos:** Todo refluxo refluxo para análise de crédito deveria ir pra mesa, né? É assim. todo agora, né? A gente combinou de todo porque motores não saberia decidir, a gente sempre jogaria.

  
  

### **00:23:42**

  

**Renan Santos:** Exato. Assim, reprovei em crédito, beleza, você pode reprovar o livro direto. Agora aprovei na análise automática de crédito. Opa. É como a gente considera como se fosse GRE zone e reabre uma aprovação da análise de crédito. Vai ter que considerar como GR zone porque o motor não tem essa regra lá dentro.

**Vinicius Rodrigues:** Yeah.

**Renan Santos:** Yeah. Não, isso. Essa essa a gente tinha combinado com eles mesmos, tá? Que tem que implementar até que foi por isso que eu comentei, porque assim, tem 1000 detalhes.

**Gustavo Bertolino:** É tipo, de qualquer forma, forma é uma é um débito técnico que a gente tá tipo trazendo aqui pra gente para

**Renan Santos:** Sim, sim,

**Gustavo Bertolino:** para não ficar empacado, né?

**Renan Santos:** isso. Mas acho que dá para fechar fechar primeiro ali a edição do comercial, que acho que a edição do é faz parte do do escopo aí.

**Gustavo Bertolino:** Não faz parte, ô Renato, vou ter que mudar aqui a implementação, não vai ter como.

**Renan Santos:** Mas eu acho que aí a implementação é é simples,

  
  

### **00:24:30**

  

**Gustavo Bertolino:** M.

**Renan Santos:** tá? Que que eu imagino que seria mais adequado chegar lá na chain e fazer um link. Se já tem um step back deffice de análises defice, você mandando parafus. Mas isso a gente poderia postergar porque enquanto o motor não souber decidir, eu tenho que jogar pra mesa sempre. Não. Então, mas eu tenho que fazer um IF para ver se ele já analisou alguma vez. Mesmo que seja automático, se a primeira fori automática, eu tô fazendo ray zone, hoje ele tem que cair pra mesa.

**Gustavo Bertolino:** É,

**Renan Santos:** Então foi isso que ele disão,

**Gustavo Bertolino:** é verdade, ó, a primeira vez pode ter sido automático, Marcelinho. Então eu não posso deduzir a partir do step de backoffice. Eu tenho que simples entender que, ah, tá tendo uma reanálise aqui. abriu mais de uma vez o crédito de análise, então eu tenho que derivar pra mesa. M.

**Renan Santos:** mas é assim, a partir da hora que o análises backofice de crédito tocou no L, já era, você sujou, você não pode mais rodar uma análise automática.

  
  

### **00:25:27**

  

**Renan Santos:** Mas só para fazer uma dúvida, se for automático, tudo automático e eu tiver um refluxo, ele pode seguir automático hoje? Então, mas é que o refluxo ele não abriu a mesa. Eu tô falando, não tô falando qualquer dec um deco, não. Sim. Ó, eu fiz um refluxo para análise de crédito, que é situação profissional, é o único nosso hoje que tem.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Se a análise de crédito aprovar, eu não preciso cair pra mesa. Se a primeira vez não faz.

**Vinicius Rodrigues:** Isso. Exato.

**Renan Santos:** Ah, tá. Eu achei que vocês estavam com a ideia lá de tudo sempre cair pra mesa,

**Vinicius Rodrigues:** Não,

**Renan Santos:** independente de como ver a primeira.

**Vinicius Rodrigues:** não,

**Gustavo Bertolino:** Ah, entendi.

**Vinicius Rodrigues:** não.

**Renan Santos:** Tá beleza.

**Gustavo Bertolino:** Agora é só quando ti quando tiver p office na primeira vez. Aí se for se tiver um refluxo tem que ir pra mesa novamente necessariamente, por mais que tenha sido aprovado nessa segunda vez o a o step automático.

**Renan Santos:** Exato. Porque de customização, eu saí do automático e eu customizei.

  
  

### **00:26:10**

  

**Renan Santos:** Pô, customizei o automático não vai ser bom, hein? Não é possível lidar com isso. Então, aí já era. Esse lad sempre vai ser manual. Boa.

**Gustavo Bertolino:** Tá bom. Eu posso ajustar aqui a implementação. Então já entra nesse primeiro rollout, porque entendi que isso é bloque.

**Renan Santos:** É, é bom, é bom já entrar no primeiro

**Vinicius Rodrigues:** Daí boa daí acho que volta daí só acho que só tem que então acelerar essa essa questão que eu identifiquei aí com da regra de pricing, né? Porque são mais leads que vão passar pela mesa agora e porque hoje são hoje tem um volume muito baixo, tá? Eh, principalmente para first low. Eh, então o impacto é é relativamente baixo, mas com essa regra a gente vai aumentar ali.

**Renan Santos:** Yeah.

**Vinicius Rodrigues:** Tô pensando, cara, né, na na tô pensando agora que eu vou ter que falar com o time de pricing, eu tô com mais receio é da da comunicação, porque em texto é muito difícil. E aí eu acho que seria mais efetivo conversar, ter uma cal, porque eh experiências anteriores eh na cal tudo se resolveu, sabe?

  
  

### **00:27:21**

  

**Vinicius Rodrigues:** Mesmo a gente se esforçando para detalhar ali no canal,

**Renan Santos:** Sì.

**Vinicius Rodrigues:** não saia do lugar. E aí a gente perde tempo nisso, né? até a gente decidir ir pela abordagem síncroni. Daí eu não sei se já vale você, Renato, talvez puxar um papo aí para falar sobre isso.

**Renan Santos:** O Marcelo tá por aqui, né? É, eu não vou conseguir hoje. Ah, consigo, consigo meia aqui.

**Vinicius Rodrigues:** É, talvez você não precisa participar, né? Bom ponto. É,

**Renan Santos:** É isso que eu ia falar.

**Vinicius Rodrigues:** mas aí é esquecer.

**Renan Santos:** ver se você, se o Marcelinho consegue alinhar com ele ali para planos puxar cal.

**Vinicius Rodrigues:** Se Marcelo entrou.

**Renan Santos:** Isso, isso é para puxar a cal a gente faz aqui,

**Vinicius Rodrigues:** É. Aham.

**Renan Santos:** mas eh porque eu não vou saber explicar para ele aqui também, tá?

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Tão detalhe.

**Vinicius Rodrigues:** M.

**Renan Santos:** Pior que eu também precisar de ajuda, mas eu chamo eu chamo ele ali agora eh e aviso que você vai procurar ele.

  
  

### **00:28:13**

  

**Renan Santos:** Vini, pode marcar um horário que que acho que fique melhor para você com ele só, cara. Porque ele deixa eu dar uma olhada da agenda dele aqui. M.

**Gustavo Bertolino:** Ô Vin, você vai tratar do assunto lá de eles não estarem acatando os limitadores corretamente lá na chamada de pricing.

**Vinicius Rodrigues:** E duas.

**Gustavo Bertolino:** Certo.

**Vinicius Rodrigues:** Isso, tanto isso quanto eh todo o lí passar pela coleta do Bassen, porque aí é o que eu comentei no início, né? Hoje tem hoje dívida dos BEN já vem no output de crédito, vem um valor total de dívida. Isso já existe. Isso e e isso compromete o limitador de CRT, qual o comprometimento de renda total. Quem passa pela mesa, a gente ignora essa dívida B, essa essa esse essa dívida total que vem da AC e a gente passa a pegar as dívidas do RDA.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** a gente bate no RDA e pega as dívidas uma por uma de acordo com as regras que a gente tem, que a gente erdou da esteira antiga. O lance é principalmente com com eles, entender se há diferença nesses valores, porque se eu se eu se eu passar, se eu pegar, se eu mudar, né, e fazer que com todo o lead passe a coletar dívidas do B 100, eu posso, se não for a mesma informação, se se o valor não for não forem iguais, eu posso est comprometendo mais do que devia ou o contrário,

  
  

### **00:29:30**

  

**Gustavo Bertolino:** ou menos,

**Vinicius Rodrigues:** né,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** ou menos.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Então isso pode gerar um impacto ali substancial no quanto a gente libera pro cliente.

**Gustavo Bertolino:** Mas a fonte que a a o resultado da C fornece, o output ali que é da das dívidas B 100,

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** a fonte que ele busca não é a mesma, não é o RDA também?

**Vinicius Rodrigues:** Não sei. E eu não e a fonte não, eu não sei se é a mesma fonte e eu também não sei se eles fazem a mesma tratativa que a gente faz, porque quando a gente bate no bar 100, vem tudo que o cliente, todas as dívidas Yeah. do cliente. Então a gente filtra aqui do nosso lado. A gente, cada dívida tem sua modalidade, né? A gente filtra, a gente pega algumas modalidades e ignora outras e soma e soma tudo. É entender se eles também, se eles baterem no RDA, é entender se eles vão fazer se eles aplicam a mesma regra.

**Gustavo Bertolino:** Sim,

  
  

### **00:30:17**

  

**Vinicius Rodrigues:** É muito confusa essa parte,

**Gustavo Bertolino:** tem que tem que ser a mesma fonte,

**Vinicius Rodrigues:** cara. É sim,

**Gustavo Bertolino:** né, assim, porque Tem tem que bater os dados ali,

**Vinicius Rodrigues:** sim.

**Gustavo Bertolino:** do contrário,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** a gente tem uma inconsistência aí realmente.

**Vinicius Rodrigues:** exato.

**Renan Santos:** Vini Eh, ah, boa, Mat. Aí você vê se vocês quiserem seguir aqui para você explicar. Eh, a gente vai ter uma outra agenda agora. Só ia falar da IV Marca com ele à tarde, 1:30 ou 2 horas ali, se quiser já adiantar o assunto lá no Crédito Risco, eh, só para ficar mais público e depois a gente puxa pra reunião, tá? Eh, ele ele tem duas deles seguidas agora, então acho que eu não vou conseguir falar com ele de manhã ainda. Se eu ver ele por aqui, eu aviso, tá?

**Vinicius Rodrigues:** Não,

**Renan Santos:** Mas 1:30,

**Vinicius Rodrigues:** beleza.

**Renan Santos:** 1:30, 2 horas, 3 horas, ele tem agenda livre ali. Então, se dá para dá para puxar meia horinha com ele à tarde. Tranquilo.

  
  

### **00:31:08**

  

**Vinicius Rodrigues:** Fechou, pô. Valeu.

**Renan Santos:** Boa. Se for um e-mail, eu consigo participar. Outros horários provavelmente não, tá? Eu posso mais. Boa. Daí marca o Marcel também. Diga,

**Vinicius Rodrigues:** Tá belez.

**Renan Santos:** não

**Leonardo Willers Alves Pinto:** Ah, só avisando, gente, é uma hora eu tenho um médico aqui, mas como é São Paulo, eu não sei, não posso falar que eu vou voltar em meia hora, porque São Paulo é aquele caos, né?

**Renan Santos:** tranquilo.

**Leonardo Willers Alves Pinto:** Aí, só avisando só.

**Renan Santos:** Beleza,

**Gustavo Bertolino:** Pô, beleza.

**Renan Santos:** boa, galera. depois.

**Gustavo Bertolino:** Você quer falar do do seu aí,

**Mateus Alcova:** Valeu, galera.

**Gustavo Bertolino:** Mate?

**Mateus Alcova:** Boa. Bora falar sim. Bom, galera, no no meu caso, eh, ah, sobre endereço incompleto, né? Eu tenho que tentar evitar que ele chegue incompleto até que o IC ali, né? Então, eu fui mapeando algumas coisas. A primeira delas é que se o lead ele entra com endereço incompleto na própria isenção de residência, tá?

  
  

### **00:32:06**

  

**Mateus Alcova:** Ah, residências skip validation ali, a política que roda ali, ela foca muito na UEF, então se não tiver UEF, ele retorna erro.

**Gustavo Bertolino:** M.

**Mateus Alcova:** E aí o pessoal de motores, o Henrique lá falou que ia tratar, mas até agora não me deu feedback e nem prazo. Então isso é um bloque grande para mim. E aí, como que eu vou me desbloquear, tá? Eh, se retornar erro e o endereço estiver incompleto, isso eu vou verificar em longs, tá? Se retornar erro, endereço incompleto, eu mando para rejected esse essa step, entendeu? Aí ela cai no fluxo automático e depois eh

**Gustavo Bertolino:** É, cai, cai na coleta do cliente depois do furso automático,

**Mateus Alcova:** coleta isso.

**Gustavo Bertolino:** né?

**Mateus Alcova:** Obrigado, coleta e depois do fluxo automático. Beleza. Aí tem um outro ponto que é o quê? A, a partir da TE de validação do comprovante de residência, tá? Eh, eu vi com a Bruna ali, o pessoal de motores também e eles responderam que eh concep e logradouro preenchidos apenas a a rua ali, no caso, né, sem nenhum outro dado, eh a política já pode retornar approved.

  
  

### **00:33:20**

  

**Mateus Alcova:** Só que do nosso lado isso não funciona muito bem. Eh, então é mais uma regra que eu vou colocar em longs, que é se eh se tiver os dados faltando, se der approvage e tiver dados eh o endereço estiver incompleto, eh eu também vou colocar grayzone, entendeu? Acho que é um para realmente enfatizar o preenchimento do do endereço ali, tá? Eh, era mais esses pontos mesmo de decisão que eu vou seguir aqui, tá, galera? Que eu vi que é um bloque. Eu notei também que, eh, que engraçado, né? Quando se o lead entrar na nossa esteira low application cadastrar ele ali e ele não tiver um CP, eh, Trush vai barrar isso na na step de análise automática do comprovante, tipo, ele vai dar 422 ali, eh, e nem vai executar a política, sabe? Então, a minha decisão por hora também é descartar o lead, tá? Eh, quando não tiver um CEP. Eh, e eu tô vendo com a Bruna de fal de risco, eh, tentando ver caminhos ali, porque se eu abro para Greyzone e ele precisar compr subir o o comprovante e a formalização a provar, seria algo totalmente mesa, sabe?

  
  

### **00:34:46**

  

**Mateus Alcova:** Não, não, não iria executar nada eh eh de como posso falar, uma escalagem de dados, sabe, que motores roda e etc. Entendeu?

**Vinicius Rodrigues:** E você tá pensando em descartar esse lad sem ser onde?

**Mateus Alcova:** Eh, direto na low application mesmo,

**Vinicius Rodrigues:** Ah, não.

**Mateus Alcova:** V.

**Vinicius Rodrigues:** Perfeito.

**Mateus Alcova:** É assim que barrou,

**Vinicius Rodrigues:** Tá.

**Mateus Alcova:** entrou, eu verifico se tem CP. Se não tiver eu descarto,

**Gustavo Bertolino:** M.

**Mateus Alcova:** continuo descartando até a gente chegar num uma definição aqui, tá?

**Vinicius Rodrigues:** Ah, beleza.

**Mateus Alcova:** E aí o quarto ponto é a IA Factory na análise de residência ali. Eh, eu encontrei um risco ali que ele pode sim aprovar aí pode aprovar eh, com endereço incompleto, sabe? Eh, então isso não foi ainda, tá? Eles estão em PR lá ainda. Eh, tem algumas coisas em PR e aí se a minha se toda a minha fitar primeiro que a deles, aí eu vou eu vou avisar, sabe? Essa foi minha postura ali, tá bom? Avisar sobre isso aí.

  
  

### **00:35:49**

  

**Mateus Alcova:** É mais isso mesmo, pessoal. vocês veem,

**Vinicius Rodrigues:** Não vou Ja.

**Mateus Alcova:** vê algum bloqu? Eu,

**Gustavo Bertolino:** Okay.

**Mateus Alcova:** eu entendo essas regras estarem num longs ali que motores deveria responder pra gente, né? Mas às vezes eu entendo também que não dá, né? Por isso que

**Gustavo Bertolino:** É, com relação ao CP, ô, ô, Mat, isso aí vai ser feito, essa verificação vai ser feito logo na criação da LAP lá em Long Application,

**Mateus Alcova:** isso, isso mesmo.

**Gustavo Bertolino:** tá?

**Mateus Alcova:** Gol.

**Gustavo Bertolino:** Ah, as outras regras vão ficar meio que eh espalhadas entre steps diferentes aqui, certo?

**Mateus Alcova:** Isso é um a primeira regra, né, que a quando retornar erro na isenção, então é o residence skip validation lá, sabe?

**Gustavo Bertolino:** É, eu tava pensando por que que não poderia ficar logo depois daqui do skip, sabe? todas essas validações, porque aí, tipo, já deixa o o lead meio que pr o endereço, né, no caso, pronto. E aí, se não tiver,

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** ele já mandaria para paraa tarefa de de backoffice diretamente.

  
  

### **00:36:51**

  

**Vinicius Rodrigues:** Mas tem que ter a coleta do documento, né?

**Mateus Alcova:** Tem que ter a coleta e é sempre roda automátic depois da coleta, né?

**Gustavo Bertolino:** É,

**Mateus Alcova:** É.

**Gustavo Bertolino:** eu tava pensando o backofice já fazer, já pedir a coleta, mas aí ele precisa envolver o comercial. Ah, entendi,

**Vinicius Rodrigues:** É só e a gente também combinou que vale a pena deixar rodar a análise automática,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** entendi.

**Vinicius Rodrigues:** porque eh a análise pode gerar algum insumo interessante pra mesa analisar, pra mesa usar para pra análise.

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** boa.

**Gustavo Bertolino:** Beleza,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** combinado.

**Vinicius Rodrigues:** é chato que vai ser uma regrinha muito boba em vários lugares,

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Mas é,

**Gustavo Bertolino:** Exato.

**Mateus Alcova:** Ah, entendi. O ponto tá meio que espalhado assim, né?

**Gustavo Bertolino:** É.

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** mas tranquilo.

**Mateus Alcova:** perfeito, galera. Bom, beleza. Aí eu vou, tô adicionando esses dois critérios. Aí eu vou depois testar. Eh, eu pensei em criar uma fiture flag na LAP, mas a Futter Flag é a própria, é a própria pré PQ ali ou PQ, não sei, barrando usuário sem endereço, né?

  
  

### **00:37:53**

  

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Por que que teria essa essa flag na PQ de leads não entrando?

**Mateus Alcova:** é hoje, hoje já tem a Ah, se bem que ela tem para para B2B,

**Gustavo Bertolino:** Tem para B2B, né?

**Mateus Alcova:** para parcerias,

**Gustavo Bertolino:** Não sei. É,

**Mateus Alcova:** né?

**Gustavo Bertolino:** mas a a política não vê se tem endereço ou não.

**Vinicius Rodrigues:** Isso

**Mateus Alcova:** Verdade,

**Gustavo Bertolino:** Isso vai ser feito durante as validações da esteira,

**Mateus Alcova:** verdade.

**Gustavo Bertolino:** né?

**Mateus Alcova:** É, a Lap deixa, eu vou tirar essa trava da Lap, né? Entendi.

**Vinicius Rodrigues:** agora, quanto a ordem ali dos PRs que você falou que a factor ainda não subiu e você já tá pensando em subir como a gente já, o Ronaldo já comentou que houve uma, houve uma uma solução por parte de B2B, né? E eles falaram que 97% dos leads vão chegar com o número com o número.

**Mateus Alcova:** Certo.

**Vinicius Rodrigues:** Só tem esses 3% que pode que pode zoar. Só que hoje,

**Mateus Alcova:** Uhum.

**Vinicius Rodrigues:** como como é praticamente 100% e a gente já tá operando num volume muito baixo, eh o risco também é baixo, né, de você pegar um caso que eh de você subir e a Efector eh aprovar um caso sem o número.

  
  

### **00:38:58**

  

**Vinicius Rodrigues:** Então,

**Mateus Alcova:** Mm.

**Vinicius Rodrigues:** bota um L.

**Mateus Alcova:** Yeah.

**Vinicius Rodrigues:** aí pra gente monitorar, mas acho que lá na frente também vai dar ruim, né? Porque na hora que a gente for mandar para pra BSP, o a gente não vai ter o se bem que BSP direto da LAP, né? Acho que BSP vai recusar esse lead. A gente não vai conseguir gerar o contrato por falta de número de

**Gustavo Bertolino:** por falta por falta de número do endereço que o si já já

**Mateus Alcova:** Acho que é que

**Vinicius Rodrigues:** endereço. Ah, é verdade. Ah,

**Gustavo Bertolino:** rejeita ele ele dá ele dá erro na verdade,

**Vinicius Rodrigues:** é.

**Mateus Alcova:** vai isso que que vai ser vai bloquear ali também,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** não. Pom ponto.

**Mateus Alcova:** né?

**Gustavo Bertolino:** Да.

**Vinicius Rodrigues:** É de fato. Então, a gente vai conseguir ver esses, a gente vai conseguir ver esse volume lá,

**Mateus Alcova:** É boa.

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Eu tô indo muito assim mesmo em logs e tentando me destravar assim.

  
  

### **00:39:35**

  

**Mateus Alcova:** Perfeito.

**Vinicius Rodrigues:** Não, um bom ponto. É.

**Mateus Alcova:** Eh, pô,

**Vinicius Rodrigues:** Fechou.

**Mateus Alcova:** fechou, galera.

**Leonardo Willers Alves Pinto:** Ô,

**Mateus Alcova:** Valeu.

**Leonardo Willers Alves Pinto:** ô, gente,

**Vinicius Rodrigues:** Opa, falei.

**Leonardo Willers Alves Pinto:** alguém consegue só me ajudar num teste aqui?

**Mateus Alcova:** Fala aí,

**Leonardo Willers Alves Pinto:** Não precisa ficar todo mundo,

**Mateus Alcova:** Léo.

**Leonardo Willers Alves Pinto:** tá? Pode ficar em paz. Eh, mano, basicamente eu tô testando aquela a tela, só que deixa eu compartilhar aqui que é mais fácil.

**Mateus Alcova:** Ah, legal.

**Vinicius Rodrigues:** Mhm.

**Mateus Alcova:** Vamos ver.

**Leonardo Willers Alves Pinto:** Aí eu cheguei nesse ponto aqui, mano, só que eu não sei o que tá acontecendo. Tipo, o lead não manda.

**Vinicius Rodrigues:** Угу.

**Leonardo Willers Alves Pinto:** Não sei se é isso é esperado, sabe, do L de ficar travado nisso aqui.

**Gustavo Bertolino:** Abreu.

**Leonardo Willers Alves Pinto:** Aí a parte lá da LAP lá,

**Gustavo Bertolino:** Se você puder abrir o Não,

**Leonardo Willers Alves Pinto:** eu acessei aqui,

**Gustavo Bertolino:** boa.

**Leonardo Willers Alves Pinto:** tipo,

  
  

### **00:40:19**

  

**Mateus Alcova:** Ah, ali, ó.

**Leonardo Willers Alves Pinto:** não,

**Mateus Alcova:** Eh, ah, tá. Ele só deu rejected No.

**Vinicius Rodrigues:** Qual o,

**Gustavo Bertolino:** É, mas

**Vinicius Rodrigues:** qual é o comportamento que você queria ver? Desculpa aí, G.

**Leonardo Willers Alves Pinto:** não, eu queria ver se tava, por exemplo, eu mandei lá no Postman lá que você tinha mandado, eu mandei aqui o para para ele ir para pending do

**Vinicius Rodrigues:** Uhum.

**Leonardo Willers Alves Pinto:** Oh, meu Deus, esqueci o nome.

**Vinicius Rodrigues:** Ah, correction analis backoffice,

**Leonardo Willers Alves Pinto:** Tradális backofice.

**Vinicius Rodrigues:** né?

**Leonardo Willers Alves Pinto:** Ele não deveria abrir.

**Vinicius Rodrigues:** Isso.

**Leonardo Willers Alves Pinto:** Ah, não, aqui não, né?

**Vinicius Rodrigues:** Isso. Aqui não mostra.

**Leonardo Willers Alves Pinto:** Ia abrir lá.

**Vinicius Rodrigues:** Isso. Aqui não mostra nada. Aqui o que você tem que fazer agora é, como você mandou pra cred backoffice, a gente interpreta que tá em análise de crédito, que é uma uma das etapas que compõe a análise de crédito. Agora o que você o que você precisa para fazer para validar é manda proposal choice para pending.

  
  

### **00:41:02**

  

**Leonardo Willers Alves Pinto:** Ah, propí.

**Vinicius Rodrigues:** Eh, tenta dar um um post aí naquele mesmo end pointando proposal choice.

**Leonardo Willers Alves Pinto:** Hum.

**Vinicius Rodrigues:** Tem mandar aqui para tu como o nome proposal choice. Ixe, mandei com 2C, mas é esse.

**Leonardo Willers Alves Pinto:** Não, fica em pé.

**Vinicius Rodrigues:** Mandei aqui no chat.

**Mateus Alcova:** Ó, tenta ver, Léo, qual é a versão da Não,

**Vinicius Rodrigues:** Não, não tem impacto não.

**Mateus Alcova:** não precisa não, não tem impacto, né?

**Vinicius Rodrigues:** É,

**Mateus Alcova:** Belez

**Leonardo Willers Alves Pinto:** É pendin.

**Vinicius Rodrigues:** é pending. Então, ou seja, você vai você vai mandar o lead para você vai abrir a tela de oferta, mas o lead tá em análise de crédito, né? Então, o que deve acontecer na hubo e não deixar ele e não deixar o cardzinho ali clicável, né? para ele não avança, para ele não tentar ir paraa tela.

**Leonardo Willers Alves Pinto:** Tak. Ah, tá. Porque aqui ele não tá como pending, né? Tá beleza,

**Vinicius Rodrigues:** Isso.

  
  

### **00:41:56**

  

**Leonardo Willers Alves Pinto:** fechou.

**Mateus Alcova:** Aí já ata, faz um Finho.

**Vinicius Rodrigues:** É,

**Mateus Alcova:** Ó,

**Leonardo Willers Alves Pinto:** Escolho sua oferta.

**Mateus Alcova:** ela já já tinha Ja.

**Vinicius Rodrigues:** é isso. Então o que que deveria acontecer, né? Tá em análise de crédito. Esse não, você não deveria deixar ele clicar ali. Tá vendo, ó? Que tá clicável o o escolha sua oferta.

**Leonardo Willers Alves Pinto:** Aham.

**Vinicius Rodrigues:** Deveria tá bloqueado.

**Gustavo Bertolino:** Mas,

**Vinicius Rodrigues:** Pode falar.

**Gustavo Bertolino:** mas veja só, quando eh reabri a análise de crédito lá no orquestrador pela cadeia pela cadeia nova lá,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** eh esse step, esse primeiro step de oferta, caso ele estivesse pending ou completed, ele vai ser vai ser cancelado,

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** aí vai rodar a reanálise. Aí ele rodando a reanálise e aprovando, aí ele vai reabrir um novo step de proposal choice como pending, mas o anterior vai ficar como canceled ali nesse meio tempo.

**Vinicius Rodrigues:** Uhum. Não. Sim. Essa essa tesque ela é só para cobrir esse esse esse esse ponto da hub, mas na teoria o orquestrador não deveria deixar acontecer esse cenário, né, de você ter um proposal choice aberto com uma análise de crédito em andamento.

  
  

### **00:43:01**

  

**Gustavo Bertolino:** Isso. Exato. Não vai acontecer mesmo,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** mas ele vai colocar o o ponto é que ele vai colocar o status desse step que tava de proposal choice aberto, ele vai colocar como canceled.

**Vinicius Rodrigues:** Beleza. Sim, sim. Mas acho que é foi só foi só um um ponto que ficou em aberto ali, sabe? Tipo, a hub deveria estar preparado pro pior caso de, por exemplo, a tela tá congelada, eu não sei assim.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** Ou a gente

**Gustavo Bertolino:** então então pode ser os dois steps porque qualquer em qualquer de qualquer maneira ele não pode reabrir a hub com a reanálise aberta em aberto, entendeu?

**Vinicius Rodrigues:** Sim,

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** ele não pode abrir a hub.

**Mateus Alcova:** não,

**Gustavo Bertolino:** É,

**Mateus Alcova:** ele pode abrir a Não,

**Gustavo Bertolino:** não po não, desculpa, não pode isso,

**Mateus Alcova:** pode propósito o o card de oferta.

**Gustavo Bertolino:** desculpa, não pode reabrir isso, não pode reabrir o card de oferta.

**Mateus Alcova:** Perfeito.

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** É,

**Gustavo Bertolino:** É só,

  
  

### **00:43:44**

  

**Mateus Alcova:** mas é boa.

**Gustavo Bertolino:** é só para assegurar que a hub vai olhar os dois status ali, porque você falou, pode estar num num num ele pode estar no step com um status ainda orfan ali como pending. Aí você quer também pegar esse esse cenário e não mostrar caso tiver caso estiver a com a reanálise em aberto, certo?

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** Porque a princípio o step, o step que ele vai ter ali do ponto de vista da orquestração, esse primeiro step aqui, ele vai passar, ele vai, ele vai ser vai ser criado um step canceled,

**Vinicius Rodrigues:** Exato. Uhum.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** É boa. Mas eu eu acho que isso é mais é só um guard ali para garantir de que se pô no pior cenário não deixar o cara não deixar a hub não permitir ele avançar pra tela de oferta, né?

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Eh, mas de fato na na o alcançador não vai deixar isso acontecer. E também como uma forma de de exercitar ali atuar no customer journey wid, né? Uma tipo um tinha o nome para esse tipo de de tarefa.

  
  

### **00:44:42**

  

**Vinicius Rodrigues:** Eh, quando chegava alguém, já esqueci o nome, lembra? Ai,

**Leonardo Willers Alves Pinto:** Tá aí,

**Vinicius Rodrigues:** poxa,

**Leonardo Willers Alves Pinto:** só uma dúvida, gente. Gente, por exemplo,

**Vinicius Rodrigues:** fala aí.

**Leonardo Willers Alves Pinto:** eu subi para stage ontem. Tem chance de terem subido alguma coisa e cancelado o que eu subi? Tem, né? Alta,

**Gustavo Bertolino:** Tem

**Leonardo Willers Alves Pinto:** né?

**Mateus Alcova:** Tem,

**Leonardo Willers Alves Pinto:** Tá.

**Mateus Alcova:** tem. É, a gente não colocou previo. ainda, cara.

**Leonardo Willers Alves Pinto:** Beleza, então eu vou vou subir de novo e vou testar de novo.

**Mateus Alcova:** É,

**Gustavo Bertolino:** E tem a é e tem a chance também do orquestrador lá ter sido

**Leonardo Willers Alves Pinto:** Agora,

**Vinicius Rodrigues:** Ah,

**Leonardo Willers Alves Pinto:** pelo menos

**Vinicius Rodrigues:** pode crer. Aham.

**Gustavo Bertolino:** sobrescrito, tá? Então tem que tem que sempre é que assim,

**Leonardo Willers Alves Pinto:** tá fechando.

**Mateus Alcova:** também é tem um caçador também.

**Gustavo Bertolino:** você consegue controlar, você consegue forçar aí o seu a sua validação sem depender do orquestrador.

  
  

### **00:45:15**

  

**Vinicius Rodrigues:** Угу.

**Gustavo Bertolino:** É só se você quiser fazer um end to end mesmo. Mas pro seu caso e você consegue testar de maneira isolada, tá?

**Mateus Alcova:** É, você consegue testar local mesmo, tá? baixando o repositório widgit ali ele eu consigo erguer um widgit local botando para uma p stage. Eh,

**Vinicius Rodrigues:** Угуm.

**Mateus Alcova:** e aí você pode mocar alguma coisa ali se você quiser, tá? É possível também algum dado,

**Leonardo Willers Alves Pinto:** M.

**Mateus Alcova:** tipo a o a o response da ed point de steps, né? Por exemplo, o arrei lá de de steps, né? Por exemplo, você quer testar cr análise, sabe? esse combo para você bloquear aí a tela,

**Gustavo Bertolino:** É,

**Mateus Alcova:** você consegue fazer isso.

**Gustavo Bertolino:** você pode forçar via Pay os steps ali e subir localmente a a

**Mateus Alcova:** É.

**Gustavo Bertolino:** sua feature ali do do widget também é possível,

**Leonardo Willers Alves Pinto:** Ah,

**Gustavo Bertolino:** mas caso estiver ativo ou se ou se você fizer o redepoy ali em stage também, aí você já tem ali disponível a sua fature na no ambiente de stage. Aí é só forçar os steps ali via API e olhando o comportamento aí na tela da hub.

**Leonardo Willers Alves Pinto:** Ah, demorou, demorou.

**Gustavo Bertolino:** Beleza?

**Leonardo Willers Alves Pinto:** Eu faço rapidão.

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** Fechou.

**Leonardo Willers Alves Pinto:** Qualquer coisa eu mando lá no canal,

**Gustavo Bertolino:** Beleza, pessoal.

**Leonardo Willers Alves Pinto:** mas valeu.

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** Valeu, turma.

**Vinicius Rodrigues:** Valeu,

**Mateus Alcova:** Abraço.

  
  

### **A transcrição foi encerrada após 00:58:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr