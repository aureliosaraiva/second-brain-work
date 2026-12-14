# ð Observações  

 jun. 19, 2026

## \[Orchestrator/Arq. AE/HE\] Daily

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA2MTlUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?usp=drive_web&tab=t.vtngpomlsxzo) 

  
  

### Resumo

A organização de projetos e o cronograma foram alinhados junto às estratégias de integração para novas funcionalidades.  
  
**Alinhamento de Projetos Técnicos**  
A estrutura dos quadros de tarefas foi centralizada enquanto ajustes na documentoscopia e nas políticas do sistema foram realizados para otimizar os testes de desenvolvimento.  
  
**Priorização do Painel Vistoria**  
Foi decidido priorizar a entrega da V1 do painel de vistoria utilizando upload manual de arquivos, postergando a integração automática para versões futuras.  
  
**Validação e Prazos Finais**  
O cronograma de entregas foi consolidado e a estratégia para a funcionalidade de cartões foi definida com ênfase na realização de testes integrados de ponta a ponta.

  
  

### Próximas etapas

  - \[Vinicius Rodrigues\] Analisar Laurin: Analisar o link da spike referente ao Laurin enviado por Marcelo.
  - \[Gustavo Bertolino\] Criar tarefas de front end: Criar histórias para as mudanças no front end do painel de decisão assistida. Evitar a criação da tarefa do link de laudo até que ocorra a discussão na segunda feira.
  - \[Marcelo Rodrigues (Marcelinho)\] Investigar refluxo: Entender melhor a estratégia de mapeamento de campos do refluxo junto ao time de Autofin para evitar problemas de nomenclatura e hierarquia.
  - \[Mariana Munari Sampaio\] Submeter código: Enviar as alterações para revisão de código após finalizar os testes manuais.
  - \[Mateus Alcova, Vinicius Rodrigues\] Investigar conflito de ingestão: Investigar em conjunto o conflito entre a declaração de residência e o contrato de ingestão que causa erros no processo. Validar se o contrato está sendo enviado corretamente.
  - \[Thiago Kido\] Validar telas: Enviar prints das telas de vistoria para Erica validar antes de liberar as funcionalidades.
  - \[Tatiana Nogueira\] Alinhar cronograma: Alinhar datas de entrega dos componentes core junto ao Gui para garantir a consistência do cronograma.
  - \[Vinicius Rodrigues, Marcelo Rodrigues (Marcelinho)\] Realizar testes integrados: Entrar em contato com André Cardoso e Natan para realizar testes integrados referentes a cartões e funcionalidade de flags.
  - \[Renan Santos\] Alinhar com Gabi: Informar a Gabi sobre o cronograma de testes e a data prevista para a subida das funcionalidades.
  - \[Gustavo Bertolino\] Responder comentario: Esclarecer a segunda dúvida registrada no comentário discutido durante a reunião.

  
  

### Detalhes

  - **Reorganização do Quadro de Projetos**: Renan Santos informou que realizou uma alteração na visualização do quadro de tarefas, agrupando todos os projetos, incluindo "user assets" e o projeto "Aah", sob o projeto OL, para centralizar a visão. Renan solicitou que os participantes revisem as colunas e o status das tarefas para garantir que a organização faça sentido e ofereça clareza ([00:05:48](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.l6qpcodg8g7)).
  - **Desenvolvimento da Intenção de Documentoscopia**: Vinicius Rodrigues relatou estar trabalhando nas mudanças para documentoscopia, abrangendo agora renda e residência, com ajustes paralelos no CJ web para que o "gator" forneça o segundo parâmetro. Vinicius mencionou ter implementado uma solução temporária em ambiente de \*stage\* no "Auto Action Allowance" para rejeitar políticas, permitindo a continuidade dos testes enquanto a discussão sobre a falta de parâmetros em políticas não é finalizada ([00:07:01](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.ozukameskunt)).
  - **Estratégia de Mock para Políticas**: Marcelinho Rodrigues (Marcelinho), Aurelio Saraiva, Gustavo Bertolino e Vinicius Rodrigues discutiram a dificuldade de testar políticas que não recebem parâmetros, dado que o sistema de \*mock\* atual é limitado a \*payloads\* em \*stage\*. A sugestão discutida foi evoluir o \*mock\* para que este utilize dados da aplicação e metadados para realizar o roteamento correto, evitando a dependência exclusiva de \*payloads\* e tornando a regra de \*mock\* mais compreensível ([00:08:28](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.mgol0yo9g9un)).
  - **Investigação de Laurin**: Renan Santos mencionou a criação de uma nova tarefa no épico atual, caracterizada como \*spike\*, para investigar a questão de "Laurin". Renan orientou Vinicius Rodrigues a revisar essa tarefa junto com Marcelinho Rodrigues (Marcelinho) para compreender o contexto ([00:11:46](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.cjadowgzn5oi)).
  - **Painel de Vistoria e Integração com Autovist**: Gustavo Bertolino apresentou avanços no painel de vistoria, que consome dados de "inspection" e inclui links para o laudo e redirecionamento para a plataforma Autovist. Surgiu uma dificuldade técnica quanto à obtenção automática do laudo, e o grupo discutiu a possibilidade de implementar uma opção de upload manual como alternativa, mantendo o painel funcional. Ficou decidido que Gustavo criará histórias para os ajustes, priorizando a implementação da V1, mesmo que esta não contenha a integração automática do laudo, deixando melhorias para versões futuras ([00:12:32](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.ol1nuns7h7xr)).
  - **Estratégia de Refluxo**: Marcelinho Rodrigues (Marcelinho) trouxe preocupações sobre a estratégia de refluxo, especificamente em relação à nomenclatura e ao uso dos campos "group" em comparação com o design original do time de AutoFin. Marcelinho planeja conversar com o time responsável para entender o uso da lista externa de agrupamento e evitar possíveis quebras de compatibilidade ou confusões futuras ([00:16:33](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.cfhb8ycpjezz)).
  - **Testes de Tela e Ajustes de Redirecionamento**: Mariana Munari Sampaio informou que está finalizando testes manuais nas telas de início e fim. Mateus Alcova relatou ter corrigido o comportamento de redirecionamento para a tela 404 quando a LAP informada na URL não pertence ao usuário, assegurando que o sistema mova o usuário para a página correta e registre o log apropriado ([00:18:43](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.82hz32lfo7p8)).
  - **Problemas na Ingestão e Documentoscopia**: Mateus Alcova notou que a PR de Vinicius Rodrigues no "Auto de Lance" estava enviando o "declaration residence" junto com o identificador, o que quebrava o contrato de ingestão. Além disso, Renan Santos observou que, em testes realizados, a etapa de documentoscopia estava sendo pulada para \*leads\* antigos, embora Vinicius tenha apontado uma possível instabilidade técnica no ambiente de \*stage\* com a \*feature flag\* de tipos de \*assets\* ([00:20:07](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.tzcwsqydlcxg)).
  - **Verificação de LAP e Token**: Renato Filippelli questionou Mateus Alcova sobre a lógica de verificação de LAP, preocupando-se se a informação de que a LAP não pertence à pessoa está exposta via token. Mateus explicou que utiliza o "by current user" e o BFF para validar se a LAP está disponível para o cliente e se pertence ao produto Auto Act, validando a integridade da solicitação ([00:21:06](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.3tm57waq6j5q)).
  - **Spike sobre Motivos e Telas de Vistoria**: Renato Filippelli mencionou o envio de uma \*spike\* sobre motivos, que recebeu ajustes após reação de Aurelio Saraiva. Thiago Kido relatou estar terminando os ajustes nas telas de vistoria e planeja enviar prints para Erica validar antes da liberação ([00:23:13](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.krevt3knn5t5)).
  - **Cronograma e Prazos do Projeto**: Tatiana Nogueira e Renan Santos discutiram datas de entrega. Renan sugeriu a semana do dia 29 para o término do desenvolvimento e o dia 6 como data final de entrega para compromissos. Tatiana reforçou a necessidade de alinhar essas datas com o time de "core components" e confirmou que o cronograma é viável ([00:25:21](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.teyfk1vwsa5f)).
  - **Ativação da Feature Flag de Cartões**: Houve uma discussão sobre a ativação da \*feature flag\* de cartões de crédito. Renan Santos e Renato Filippelli enfatizaram que a funcionalidade depende também da estrutura de "CCB mãe" e que a integração com o time de contratos é necessária. Renato expressou cautela, sugerindo testes integrados para garantir que o fluxo de ponta a ponta (até o desembolso e contrato) esteja funcional, dado que a funcionalidade ficou inativa por três semanas ([00:26:17](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.6t4s3zpwk7p7)).
  - **Planejamento de Testes Integrados**: O grupo decidiu envolver os times de contratos e cartões, especificamente mencionando André Cardoso, para conduzir testes integrados de ponta a ponta, visando garantir que, ao habilitar os cartões, o processo de jornada e assinatura não seja impactado. Mateus Alcova e Vinicius Rodrigues assumiram a responsabilidade de alinhar esses testes com as pessoas chave dos times responsáveis ([00:29:48](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.wodwhqh3ivoj)).
  - **Priorização e Agendamentos Finais**: Tatiana Nogueira, após avaliar a situação, concordou em priorizar a funcionalidade de cartões e os testes integrados, contanto que isso não impacte outras prioridades críticas. Renan Santos ficou responsável por alinhar a expectativa de subida da funcionalidade com Gabi. Ao final, o grupo concordou em encerrar a reunião para que os participantes pudessem atender a outra agenda solicitada por Aurelio Saraiva ([00:32:56](https://docs.google.com/document/d/1yRYfv1CcNL_LVeRUjKURjCj-VkoFIQa4MM4UiCw1Dbo/edit?ouid=108913238464406425154#heading=h.s3upi0ksn0f)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KBOvqsqhEAzQzo8ivuJBDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 19, 2026

## \[Orchestrator/Arq. AE/HE\] Daily - Transcrição

### 00:00:01

  

**Renato Filippelli:** 13º

**Aurelio Saraiva:** 13. Caramba, tá mais frio. Faz mais frio aí que acho

**Renato Filippelli:** semana tá frio aqui em São Paulo.

**Aurelio Saraiva:** que

**Renato Filippelli:** E eu tenho aquelas meias que você consegue usar sem tênis, que ela mais ela tem as bolinhas para não escorregar, né? Ela é mais gordinha. Mesmo assim tô com frio no pé.

**Aurelio Saraiva:** coloca uma meia de põe uma meia por cima.

**Renato Filippelli:** Pois é. Eu mandei uma sugestão, Oréga, de um papo semanal, eu e você, às 8:30, acho que de Deixa eu ver quando ficou. terça. Não sei se fica bom para você ou

**Aurelio Saraiva:** Ah,

**Renato Filippelli:** não.

**Aurelio Saraiva:** já achei. Ah, deu. Já acceitei

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** aqui

**Renato Filippelli:** Valeu. E aí, quantos graus tá?

**Aurelio Saraiva:** aqui. 40 do inferno. Não, deixa eu ver.

  
  

### 00:01:19

  

**Aurelio Saraiva:** Pera aí. Ah, 27 agora. 27º temperatura média. Mas se eu for lá fora, olhar o termômetro, deve tá uns 39.

**Renato Filippelli:** Caraca,

**Aurelio Saraiva:** Pô,

**Renato Filippelli:** mas aí

**Aurelio Saraiva:** porque essa temperatura média, né? Aí se alguns lugares da cidade aqui,

**Renato Filippelli:** a

**Aurelio Saraiva:** os termômetros da rua mostram temperaturas absurdas,

**Renato Filippelli:** Sim, a estrutura aí é preparada tanto para frio quanto pro calor, assim,

**Aurelio Saraiva:** não preparada para frio, para calor. Já que tá aquecendo,

**Renato Filippelli:** Pou.

**Aurelio Saraiva:** a estrutura é preparada para aquecer, aí o negócio aquece e não tem para onde fugir. Só ar condicionado mesmo. E e quase todos os apartamentos, cara, não tem arco coronado nem loja, cara. tem a loja lá derretendo e o pessoal não terce nada.

**Renato Filippelli:** Caraca.

**Aurelio Saraiva:** E aí, K?

**Thiago Kido:** Bom dia, gente. Tudo bom?

**Renato Filippelli:** Bom dia, Kido. Você é da onde?

  
  

### 00:02:20

  

**Renato Filippelli:** São Paulo.

**Thiago Kido:** São Paulo, mais exatamente de São

**Renato Filippelli:** Ah,

**Thiago Kido:** Bernardo.

**Renato Filippelli:** boa. Sou aqui da região da saúde de São Paulo

**Thiago Kido:** Ah, sei.

**Renato Filippelli:** também,

**Thiago Kido:** É, aí parece que tá mais frio do que aí, que tá até de todo do que aqui,

**Renato Filippelli:** cara.

**Thiago Kido:** né?

**Renato Filippelli:** Tá 13º segundo relógio aqui. Mas eu tô com frio, deu para perceber.

**Mateus Alcova:** Bom dia,

**Renato Filippelli:** Bom dia, M.

**Thiago Kido:** B

**Gustavo Bertolino:** Bom dia,

**Renato Filippelli:** Bom

**Mateus Alcova:** Bom dia,

**Gustavo Bertolino:** pessoal.

**Mateus Alcova:** Ja.

**Renato Filippelli:** dia,

**Mateus Alcova:** Всё.

**Renan Santos:** Bom dia,

**Renato Filippelli:** Bom dia,

**Gustavo Bertolino:** О.

**Renato Filippelli:** M.

**Thiago Kido:** Pode ver.

**Aurelio Saraiva:** Что?

**Marcelo Rodrigues (Marcelinho):** Ja.

**Renato Filippelli:** Bom dia.

**Gustavo Bertolino:** Bom dia.

**Renato Filippelli:** M.

**Renan Santos:** tá concentrado aí.

**Gustavo Bertolino:** Nossa.

**Renan Santos:** Leque a código. Se bem que agora é slack a, né? Código não, não tanto

  
  

### 00:05:48

  

**Marcelo Rodrigues (Marcelinho):** código é com outro setor alguinho aí.

**Renan Santos:** código agora só no GitHub, no review lá,

**Marcelo Rodrigues (Marcelinho):** Eu ainda uso a ideia

**Renan Santos:** p\*\*\*\*. Dá pra gente, eu gosto também,

**Marcelo Rodrigues (Marcelinho):** para analisar a coisa mais avançada assim.

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** Eu uso a

**Renan Santos:** O Vini,

**Marcelo Rodrigues (Marcelinho):** ideia,

**Renan Santos:** o Vini tava visuando lá que os ID ainda falou assim: "Ô, como é que você usa terminal? Tem que usar terminal.

**Marcelo Rodrigues (Marcelinho):** mas é read only.

**Renan Santos:** Tem que fazer pelo terminal, abrir o arquivo na linha que você quer abrir ali. Tem que ser tudo comando, né? Pô, dá pra gente começar? Acho que a Tati não, não, ela confirmou, mas a princípio ela tá fora. Eh, aí tem a Eric Ronaldo para entrar, mas a gente já pode iniciar aí se alguém quiser compartilhando. Eu mudei, talvez esteja um pouco bagunçado, não sei se vocês já viram o Bord, mas eu agrupei todos os projetos lá agora em OL, no projeto OL, tanto de user assets quanto do Aah. Então, tá tudo misturado agora. Acho que o que veio de novo, que talvez aumente um pouco o volume ali, são as coisas de usáis, porque a gente já tava olhando bord com os outros dois projetos juntos, tá?

  
  

### 00:07:01

  

**Renan Santos:** Então depois a gente pode revisar, tá? Se vocês entenderem que dá para melhorar um pouquinho essa visualização ali de colunas para dar uma visão mais clara. Eu não mexi nenhum status do que veio de user assets. Então se vocês acharem também que as tes estão num uma coluna que não faz muito sentido também me avisa ali que a gente pode revisar.

**Vinicius Rodrigues:** compartilhar aqui. Então, todos já conseguem ver, né? Foi. Boa. Beleza. Eh, começar por mim. Eh, ainda tô trabalhando ali na passe que envolve as mudanças na na intenção de de documentoscopia, né? Agora para renda e residência. Então, já tô finalizando a parte do Auto Action Lance e agora já tô também aqui em paralelo ajustando do lado do CJ web, né, pro gator passar a fornecer esse segundo parâmetro. E por enquanto é isso, tá?

**Renato Filippelli:** Vine, como que ficou a questão da política moque

**Vinicius Rodrigues:** Boa,

**Renato Filippelli:** lá?

**Vinicius Rodrigues:** boa, Renato. Eh, então a gente ainda a gente levantou aquela discussão lá, né, para ver o que fazer paraas políticas que não t parâmetro, dado que geralmente a gente define os mox baseado em algum impulso da política.

  
  

### 00:08:28

  

**Vinicius Rodrigues:** Aí para esse caso aqui de renda, eu eh como a gente ainda não tomou uma decisão, eu acabei subindo em só em stage do auto lowance para sempre rejeitar. Então, só para conseguir fazer meus testes, mas ainda não avancei, tá? Sobre aquele ponto. Não sei se eu vi que vocês reagiram ali no canal. Teve teve mais alguma ideia?

**Renato Filippelli:** Acho que a princípio não, só vale a gente de alguma forma ou paralelizar esse ponto, né, ou deixar anotado pra gente não

**Vinicius Rodrigues:** Não, perfeito. É, não vai,

**Renato Filippelli:** esquecer.

**Vinicius Rodrigues:** ele vai ser necessário, tá? daqui paraa frente, quando, principalmente quando incluir eh residência, aí vai ficar muito difícil não ter uma forma de ter um moque que rejeita as políticas para fazer os testes

**Aurelio Saraiva:** Mas ô o todas as políticas acessam a que não acesso

**Vinicius Rodrigues:** em stage,

**Aurelio Saraiva:** como drive,

**Vinicius Rodrigues:** não.

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** Não, o moca é só por payload.

**Renato Filippelli:** É,

**Aurelio Saraiva:** Moocado,

**Vinicius Rodrigues:** He,

**Marcelo Rodrigues (Marcelinho):** É tudo mocado e ele só lê os

**Aurelio Saraiva:** inclusive o o drive de de longe mocado

  
  

### 00:09:32

  

**Marcelo Rodrigues (Marcelinho):** payloads.

**Renato Filippelli:** que

**Vinicius Rodrigues:** então

**Marcelo Rodrigues (Marcelinho):** Não existe conceito de driver,

**Aurelio Saraiva:** também.

**Gustavo Bertolino:** Eh

**Marcelo Rodrigues (Marcelinho):** é o é um armock só em stage. É um armock do cri

**Gustavo Bertolino:** Ja.

**Renato Filippelli:** é só só explicando pro Oreg,

**Marcelo Rodrigues (Marcelinho):** collector.

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** com base no centro de custo que a gente acabou reaproveitando de alto refim,

**Vinicius Rodrigues:** Eh

**Renato Filippelli:** a gente só consegue bater no Airemoc,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** não tem possibilidade de especificar, por exemplo, uma política de ir direto pro crio ou não, tipo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** é uma direção única,

**Aurelio Saraiva:** Ah, tá. A gente não,

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** a gente não bate no CR, então, nesse caso.

**Vinicius Rodrigues:** feito.

**Aurelio Saraiva:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** Isso

**Aurelio Saraiva:** É, então

**Marcelo Rodrigues (Marcelinho):** é assim,

**Aurelio Saraiva:** entendi.

**Marcelo Rodrigues (Marcelinho):** um ponto que daria para evoluir aí para quebrar esse negócio é a gente evoluir essa questão do repente a gente usar alguma outra coisa um pouco mais inteligente lá que bate na L application para pegar mais dados, porque a grande treta hoje do nosso MOC é que ela tá limitado aos payloads,

  
  

### 00:10:25

  

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** Угу.

**Marcelo Rodrigues (Marcelinho):** Então você não consegue fazer muita coisa e aí dependendo do que você passou como input na política,

**Renan Santos:** Всё.

**Marcelo Rodrigues (Marcelinho):** que agora como a gente passa pouquinha coisa, fica difícil.

**Aurelio Saraiva:** É, talvez se ele conseguir bater na um aplication que eu tô mandando, já consigo pegar mais dados ali.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Aurelio Saraiva:** É porque é isso que vai as nossas políticas não tem mais nenhum dado,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** né, para

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** é pegar

**Marcelo Rodrigues (Marcelinho):** E aí faz aquilo que você falou,

**Aurelio Saraiva:** mandar.

**Marcelo Rodrigues (Marcelinho):** né, do meta metadado,

**Gustavo Bertolino:** os

**Marcelo Rodrigues (Marcelinho):** né, que tinha lá em a gente pode subir esse metadado aí para mocar,

**Aurelio Saraiva:** Sim.

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** Beleza.

**Gustavo Bertolino:** aí pega os dados de lap e metadados e faz o roteamento pro mock que você quer, né?

**Marcelo Rodrigues (Marcelinho):** Exato. Eu acho que seria até mais fácil de entender qual que é a regra de mocar,

  
  

### 00:11:07

  

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? Não fica esse negócio de ah, número de

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** é bem ruim,

**Vinicius Rodrigues:** eh,

**Gustavo Bertolino:** bem ruim isso.

**Vinicius Rodrigues:** mas aí complica um pouco,

**Marcelo Rodrigues (Marcelinho):** CPF

**Vinicius Rodrigues:** né? Porque geralmente a gente a gente vai criar um lead e aí com base em informações do lead a gente determina o o moque das políticas.

**Marcelo Rodrigues (Marcelinho):** é na interface,

**Vinicius Rodrigues:** Não tem isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Tipo,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** você quer criar um lead normalmente, eh, onde que a gente imputaria esses esses metadados para ser usados como critério?

**Aurelio Saraiva:** Ah, não, não, mas aí você, tipo, como você tá testando, né, você bate no postman ali no end point e e muda o valor, né, e segue o processo. Mas eu acho que dá para dá para pensar depois com calma em outra discussão aqui.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Mas então a gente segue com passando lá um CPF,

**Marcelo Rodrigues (Marcelinho):** Да.

**Renan Santos:** V ou passando um campo da Lap lá que o Aurélio tinha

  
  

### 00:11:46

  

**Gustavo Bertolino:** No.

**Vinicius Rodrigues:** A gente não tá fazendo nenhum dos dois para testar.

**Renan Santos:** sugerido.

**Vinicius Rodrigues:** O que eu fiz foi subir só em stage, em autoecitance para sempre rejeitar. É renda, por exemplo.

**Renan Santos:** Tá beleza.

**Vinicius Rodrigues:** E aí com isso eu conseguia testar.

**Renan Santos:** Boa. Mas deu para destravar. Então você consegue fazer o teste que você precisa.

**Vinicius Rodrigues:** Não, esse aí

**Renan Santos:** Beleza? Eh, no pós ali, cara, não sei se precisa, mas o Marcelinho criou uma tesque nova de uma trad que tava conversando nesse épico daí,

**Vinicius Rodrigues:** sim.

**Renan Santos:** tá? Depois vale você dar uma olhada ali para pegar o contexto com ele do que que é. É uma spike, né, Marcelinho? Não lembro agora, cara. Depois a gente pode falar melhor disso, mas só para você saber que surgiu uma tesque nova nesse app,

**Vinicius Rodrigues:** Tá perfeito.

**Renan Santos:** beleza?

**Vinicius Rodrigues:** Bom, fechou. Vai lá,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** Go.

**Marcelo Rodrigues (Marcelinho):** você falou para compartilhar o link.

**Renan Santos:** Era uma trad que a gente tava

**Marcelo Rodrigues (Marcelinho):** Desculpa,

  
  

### 00:12:32

  

**Vinicius Rodrigues:** Desculpa.

**Marcelo Rodrigues (Marcelinho):** eu não entendi, Renan, o que que você falou.

**Renan Santos:** conversando, daí a gente sugeriu que tem uma tese aqui para investigar Laurin nesse

**Marcelo Rodrigues (Marcelinho):** Ah, sim. Então,

**Renan Santos:** épico.

**Marcelo Rodrigues (Marcelinho):** mas compartilha aquele lá, né, aquele link. Vou mandar para ele,

**Renan Santos:** É, pode mandar pro pro Vini de Vini dar uma olhada

**Marcelo Rodrigues (Marcelinho):** então.

**Renan Santos:** depois.

**Marcelo Rodrigues (Marcelinho):** Beleza. Mandei aí, V.

**Vinicius Rodrigues:** Valeu, obrigado, Gu.

**Gustavo Bertolino:** Boa. Essa encode review é justamente a a tela ali de decisão assistida com os botões modais. Eh, coloquei as evidências lá no PR. Eu vi o comentário agora do Renan, entendi que vão ter mudanças ainda para essa V1. Eh, porém eu sugiro a gente subir esse PR porque ele não vai ser utilizado por enquanto. E aí eu mapei os ajustes que você colocou lá, tá, Renan?

**Renan Santos:** Sim,

**Gustavo Bertolino:** Beleza.

**Renan Santos:** pode ser.

**Gustavo Bertolino:** Aí, bom, aí eu puxei essa outra que é justamente a o painel de vistoria, onde vão ser peg os dados da de inspection, o link ali do laudo e o link também para redirecionar o o analista para a plataforma do da Autovist.

  
  

### 00:13:40

  

**Gustavo Bertolino:** Então, eh, a evolução justamente dessa decisão assistida, eu já peguei para usar os métodos ali que o Quido já implementou, né, de buscar os dados lá em inspection e popular esse painelzinho que é ali da parte de vistoria. Mas aí, dado que tem essas mudanças aí, eu vou vou criar as histórias para isso aí e ver o que que que é mais prioritário,

**Renan Santos:** É, eu sugiro você criar a história para mudança primeiro do front ali e segurar essa do do

**Gustavo Bertolino:** tá?

**Renan Santos:** do link de esqueci o nome,

**Vinicius Rodrigues:** M.

**Renan Santos:** né, laudo, né, do link do laudo, porque na segunda a gente vai conversar com ele sobre isso lá.

**Gustavo Bertolino:** Mhm.

**Renan Santos:** A princípio a gente ainda não consegue, tá, pegar o laudo automaticamente. Eh, a gente tem que ter uma conversa com eles lá para entender se tem uma outra forma lá, porque a forma que eles dispuseram pra gente ali não funciona a 100%. Aí a gente tá discutindo ainda entre tentar contornar com alguma alternativa que a gente discutiu eu,

**Gustavo Bertolino:** Угу.

**Renan Santos:** Mateus e Quido ali ontem, eh, o que que vale mais a pena, né? Tentar contornar por alguma coisa interna aqui, o probleminha lá que a gente pegou, ou seguir com o upload manual, tá?

  
  

### 00:14:42

  

**Renan Santos:** E aí, ao invés de fazer essa tesca que é pegar do end point automaticamente e tal, teria que uma tesque a mais para ter uma opção de upload ali na tela, tá? Tem layout já disso no Figma lá, acho que a DS só não era usar ele, mas já tem layout, tudo. Seria só implementar essa opção que não é o melhor,

**Gustavo Bertolino:** Boa.

**Renan Santos:** mas enfim,

**Gustavo Bertolino:** Beleza,

**Renan Santos:** é o que a gente vai ver o que for viável lá, tá? com vítima.

**Gustavo Bertolino:** perfeito.

**Renato Filippelli:** Nesse ponto não vale a gente eh V1, né? O que que é V1? Não tem nada automático. Pelo menos a gente fecha essa atividade do Google e aí quando a gente tiver uma definição do fornecedor, a gente vê uma melhor abordagem para

**Renan Santos:** A gente tá caminhando para isso,

**Renato Filippelli:** atualizar.

**Renan Santos:** cara. Mas como é tipo hoje pra segunda, vale esperar, porque se eles tiverem uma solução diferente lá do que passaram para nós, uma que funcione de forma mais concreta, aí a gente não precisa criar a questão do do upload, pelo menos não para vistoria. Agora, eh, se eles já na segunda disserem que não tem nada pronto, teria que desenvolver qualquer outra resposta que não seja, ó, tá aqui um jeito que funciona, a gente vai para esse caminho, tá?

  
  

### 00:15:43

  

**Renan Santos:** De ir com isso

**Gustavo Bertolino:** É, e essa tela,

**Renan Santos:** manual.

**Gustavo Bertolino:** esse painelzinho, ele tem um link também que leva para o para a autovist também. Então, assim, o o laudo é só uma parte desse painel. Então, se ele não tiver o laudo, ele não nem vai mostrar. Então, dá para ir, tipo, mesmo assim dá para eu atuar nessa tesc, mas acho que interessante ver qual vai ser a solução aí para para essa questão do laudo primeiro.

**Renato Filippelli:** É, eu pularia esse laudo,

**Gustavo Bertolino:** Mas só para só para É

**Renato Filippelli:** deixaria para uma V2, fazer o tesque fazer todo o componente ali conversar,

**Gustavo Bertolino:** aí

**Renato Filippelli:** mesmo que sem integração e depois a gente só complementa.

**Gustavo Bertolino:** é, dá para fazer isso, tá? Porque aí, tipo, se não tiver o link do laudo, não mostra. A mais eu vou renderizar as outras coisas que é referente a à inspection ali.

**Renato Filippelli:** É um laudo tá pendente técnico, então eu deixaria isso para uma V2, sabe? V1 pon alguma coisa, mas eu fecharia essa casquinha de análise e entregaria pelo menos.

  
  

### 00:16:33

  

**Renan Santos:** Isso,

**Renato Filippelli:** M.

**Renan Santos:** isso é sequência, cara. A gente não tem versionamento aqui necessariamente, vai ser feito em sequência mesmo, né? V1 agora e para fazer o que importa as outras coisas para fazer deixar funcional. Na sequência a gente pega essas melhorias ali. M.

**Vinicius Rodrigues:** Boa. Beleza. Então, passando para uma celinha.

**Marcelo Rodrigues (Marcelinho):** Eh, bom, tava fechando essa esse ponto aí da estratégia de refluxo, né? A gente teve algumas conversas lá, conversei bastante com o Renato ontem. Eh, eh, enfim, mandei lá o a solução, só que a gente precisa ver mais alguns detalhes. Vou conversar com o time de autofim lá para ver como é que eles usam. Eu acho que a gente vai ter, eu fiquei preocupado só com aquele ponto, Renato, da, a gente tá usando na proposta, tá usando de uma forma diferente do que ela foi projetada. Então eu acho que isso pode dar problema depois, né? A gente tá usando os campos de outra forma, né? E aí,

**Gustavo Bertolino:** Quais campos,

  
  

### 00:17:32

  

**Marcelo Rodrigues (Marcelinho):** enfim, eh, o nome lá do campo é group,

**Gustavo Bertolino:** Marcelinho?

**Marcelo Rodrigues (Marcelinho):** não sei o quê, né? E esse group a gente não tem esse agrupamento exatamente. A gente tá usando como se fosse um nível hierárquico diferente do que eles usam. Eles têm um agrupamento externo e tem uma lista interna. A gente tá usando agrupamento externo como se fosse a lista interna deles, pelo que eu entendi. Então, isso pode causar um problema. vou entender melhor com eles eh por que tem aquela lista externa de group. Eh, paraa gente ver aí se a gente ajusta alguma coisa ou de repente até quebra a compatibilidade mesmo, porque se for para usar desse jeito assim errado, sei lá, acho que pode ter mais problemas depois. A nomenclatura fica esquisita, gera confusão. Então, esse ponto é que eu tô olhando, tá? de refluxo. É mais para entender isso.

**Vinicius Rodrigues:** Boa marin

**Mariana Munari Sampaio:** Bom dia. Eu fiz as alterações necessárias para para essa tarefa. Eu tô finalizando os testes mais manuais aqui, simulando o aparecimento dessa tela, tanto no início quanto no final, que vocês comentaram que pode impactar também.

  
  

### 00:18:43

  

**Mariana Munari Sampaio:** Testando bastante por conta disso, que pode ter um impacto maior pro cliente e mas logo já finalizo e já passo paraa frente para

**Renan Santos:** Вот.

**Mariana Munari Sampaio:** COD review. E aí eu deixei aquela mensagem genérica, viu, Renos pros dois momentos mesmo que acho que cabe.

**Mateus Alcova:** Boa. Essa que tá em C review aí, ela ficou desatualizada com a Master.

**Vinicius Rodrigues:** Ма

**Mateus Alcova:** Eu perdi a prove e tudo mais, mas vou tentar em merjar o mais rápido possível. Eh, as que tá estão em dev, eh, o validar se a LAP informada, né, na URL ali é do cliente mesmo. Eh, eu fiz e deu certo. Eu só peguei um comportamento na hubi, que ele não redirecionou pra tela de 404. Aí eu tô entendendo aqui o porquê. Eh, só isso mesmo que eu vou ajustar. Mas em resumo é isso, tá, galera? Quando a lap não é da do usuário, eh,

**Vinicius Rodrigues:** Так.

**Mateus Alcova:** eu envio um log eh disso e também movo o usuário pra tela 404, tá? H, e o que tá embaixo ali que eu puxei mais cedo agora, que o Renan pediu para testar, eh, eu parei em documentoscopia porque, ô, Vini, você subiu algo no Auto de Lance?

  
  

### 00:20:07

  

**Mateus Alcova:** Eu acho que a sua PR lá, não sei se subiu paraa stage ou não, mas de certa forma a gente tá enviando, o Gustavo comentou aqui, ó, o declaration residence junto com algum identify. Eh, e aí isso quebra o contrato lá da ingestão.

**Vinicius Rodrigues:** Pô, posso dar uma olhada? Eh, a gente ver iss juntos.

**Mateus Alcova:** Beleza, fechou.

**Renan Santos:** Inclusive,

**Mateus Alcova:** Aí eu só tô aguardando isso para passar ali e testar os dois cenários,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** tá? Ah.

**Renan Santos:** num teste que eu fiz ontem, ele simplesmente pulou a etapa de documentoscopia, tá? Eu cliquei para começar o documento, ele foi paraa biometria direta num lead meu que não tinha feito a documentoscopia ainda. Eu não entrei no detalhe para ver porque era um lead velho, pode ter alguma inconsistência mais antiga, tá? Mas vale dar uma olhada com calma nessa etapa mesmo se é alguma coisa nossa lá do time de

**Vinicius Rodrigues:** Boa. Ontem em stagem durante toda a tarde não tava sendo possível gerar intenção de

**Renan Santos:** de

**Vinicius Rodrigues:** documentoscopia porque tava quebrado do lado deles, tá? Em relação ao future flag lá que eles usam para controlar os tipos aceites e tudo mais.

  
  

### 00:21:06

  

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** Agora, mas talvez esse erro que o Mat eh comentou realmente pode ser do nosso lado. Aí eu vou dar uma olhadinha

**Renan Santos:** beleza. Mas vamos falar no pós dele, desse teste aí, cara, que eu tô querendo simplificar lá,

**Vinicius Rodrigues:** aqui.

**Renan Santos:** né, o acho que Renato é bom ficar também aquele que deu a ideia de testar o low depois.

**Renato Filippelli:** Vixe, a de pesadel não consigo.

**Renan Santos:** Vamos tentar agilizar que acho que faltam mais três pessoas, né?

**Vinicius Rodrigues:** Então,

**Gustavo Bertolino:** É, eu eu queria tirar

**Renato Filippelli:** Eu só ia comentar,

**Renan Santos:** Duas.

**Renato Filippelli:** desculpa, o Ô Mat, como que você vai conseguir saber se a LAP não é da pessoa com base no token?

**Vinicius Rodrigues:** beleza.

**Renato Filippelli:** Eu só fiquei preocupado com isso porque acho que não é exposto essa informação person do application account,

**Mateus Alcova:** Não é com base no tok.

**Renato Filippelli:** sabe?

**Mateus Alcova:** É com base no toque também, mas eu uso o by current user do dele.

**Renato Filippelli:** Então, mas ele não responde que eh a o token tá válido e a não a lap

**Mateus Alcova:** É,

**Renato Filippelli:** não é dele.

**Mateus Alcova:** não, ó, vamos lá,

  
  

### 00:22:02

  

**Renato Filippelli:** Eu só fiquei nessa dúvida.

**Mateus Alcova:** ó. Vamos lá. Eu envio todo o end point do BFF, ele requer a LAAP como um parâmetro get ali sendo exposto pelo end point, certo? Quer dizer, enviado pelo pelo end point. Eh, o BFF recebe essa lap e ele bate no BQ user para ver quais são as lápis disponíveis para esse cliente. Ah, e aí eu vou dar um mat. Eh, se tiver no no arrei e é dele. Essa lapo. Se é a lap também é de auto act, né? O producte. Se for de auto act, entendeu?

**Renato Filippelli:** Sim,

**Mateus Alcova:** Eh,

**Renato Filippelli:** aqui tá parecendo coisas diferentes e a gente tá juntando para fazer outra, mas enfim, eu entendi.

**Renan Santos:** Sugiro deixar pro Costa também ou para um Sim,

**Mateus Alcova:** beleza.

**Renan Santos:** que de isso

**Vinicius Rodrigues:** Renet

**Renato Filippelli:** Bom, eh, ontem, no final do dia,

**Renan Santos:** aí.

**Renato Filippelli:** mandei um uma spike ali dos motivos. Eh, o Aurélio reagiu, eu já fiz alguns ajustes, se vocês puderem ver também no mesmo modelo que o Marcelinho lançou ali um pouco mais de tarde.

  
  

### 00:23:13

  

**Renato Filippelli:** A Spike, gostei da ideia, não sei se foi automático ou não, mas eu dei um cop.

**Renan Santos:** Eu ia até falar que vocês estão usando a mesma coisa,

**Vinicius Rodrigues:** Ja.

**Renan Santos:** né? que ficou o PDF bem parecido enquanto só mudou as cores

**Marcelo Rodrigues (Marcelinho):** Foi algum brainstorm aí do esses super power aí aqui da

**Gustavo Bertolino:** Mas vocês vocês usam cloud ou é o

**Renan Santos:** ali.

**Mateus Alcova:** Passa.

**Marcelo Rodrigues (Marcelinho):** vida.

**Vinicius Rodrigues:** Кидо.

**Gustavo Bertolino:** slack que gerou aquilo?

**Marcelo Rodrigues (Marcelinho):** У Cláudi

**Renan Santos:** Boa. Eu eu olhei só o do Marcelinho,

**Gustavo Bertolino:** Legal.

**Renan Santos:** o teu não, porque era muita coisa lá para para ver, cara. Mas vou dar uma olhada no outra coisa também.

**Thiago Kido:** Bom, eu ainda tô tô na de ajustar as telas ali de vistoria, que tinham algumas diferenças, mas já tô terminando ela. Só vou depois mandar uns prints pra Érica validar de novo e libero ali para

**Vinicius Rodrigues:** Boa. Perfeito. Não sei se eu pulei alguém,

**Thiago Kido:** pro

**Vinicius Rodrigues:** gente, mas acho que

**Renan Santos:** Depois depois dessa aqui do que que tem ali de na fila ali do desse épico pendente

  
  

### 00:24:03

  

**Vinicius Rodrigues:** fizer

**Renan Santos:** ainda. Se puder abrir aí, V.

**Thiago Kido:** dessa eh aquela além de decisões assistidas tem o a parte do lado, que era justamente converter e jogar para documents.

**Renan Santos:** Certo?

**Thiago Kido:** Eh, e aí em tese fechava, né? Mas agora tem que ver como é que vai ficar o lado lá da autorist e se vai ter a questão do

**Renan Santos:** Boa. Essa essas testes todas que tão do backlog são relacionadas a isso,

**Thiago Kido:** FL

**Renan Santos:** laudo e e o

**Gustavo Bertolino:** Isso aí,

**Thiago Kido:** essas

**Renan Santos:** que?

**Gustavo Bertolino:** porque eu criei algumas justamente por conta da parte de decisão assistida, tá? Por isso que o aumentou um

**Renan Santos:** Ah, tá beleza. Então tem backoffice, low application,

**Gustavo Bertolino:** pouco.

**Renan Santos:** lista de motivos, mais inscrição no app, tá beleza? Que vai precisar. O resto basicamente é tudo backofice ali. Então tem a specula em cima que eu consumo upload glud e o restante é tudo tarefa de befice que é o que tá tocando ali, né?

**Gustavo Bertolino:** Isso aí.

**Renan Santos:** Boa. Então acho que daí a gente o V o o Kiddo terminando ali ele será que dá para vocês se dividirem nessas tesques aí de bicops?

  
  

### 00:25:21

  

**Gustavo Bertolino:** Sim, acho que dá sim,

**Renan Santos:** Boa não beleza.

**Gustavo Bertolino:** cara.

**Renan Santos:** Pra gente fechar isso aí porque eh até a Tati pode comentar, né? A gente ainda não colocou uma data. Eu achei que já tinha data para vistoria, Tati, data fim, mas no PMO não tem também, né, para nenhum dos componentes lá.

**Tatiana Nogueira:** É, tem que ser semana que vem,

**Renan Santos:** Aí tava com aquela discussão de data.

**Tatiana Nogueira:** né?

**Renan Santos:** É, a minha a minha sugestão é de data, tá, para teste a semana do dia 29, que é esse mês ainda, nessa semana ali a gente ter tudo desenvolvido já para testes e uma data final para entrega assim para se comprometer mesmo dia 6. Aí você vê depois com Aurélio, enfim, ali se se é uma se é válida ou se a gente deveria adiantar, tá? Aí sobre os outros componentes, eh, tem que falar com o Gui lá, tá? Eu conversei com ele numa outra cal sobre outro assunto e ele só levantou esse ponto de que eles talvez tenham um atraso lá, tá?

**Tatiana Nogueira:** Tá bom.

**Renan Santos:** Aí tem que revisar com ele essa data.

**Tatiana Nogueira:** Tem a de core components, daí a gente já

  
  

### 00:26:17

  

**Renan Santos:** Beleza.

**Tatiana Nogueira:** alinha.

**Renan Santos:** Boa. Eh, eu vou pegar o meu p primeiro, Gustavo, só para aproveitar o Renato ali.

**Gustavo Bertolino:** Claro.

**Renan Santos:** Eh,

**Tatiana Nogueira:** Eu também tenho uma dúvida. Yeah.

**Gustavo Bertolino:** M.

**Renan Santos:** é sobre a sobre a questão do do dos cartões ali, tá? A nossa flag, ela vai simplesmente colocar na no front lá um bloquinho de cartão de flag. Eh, que que isso muda lá no fluxo? Tipo, hoje hoje com contract não gera um contrato. Por quê? Porque eu não tenho esse bloquinho no fronte. É, é a decisão do front ali da tela de oferta que vai fazer de fato gerar lá ou tem alguma outra flag no fluxo ali de contrato ou de outro lado de

**Renato Filippelli:** MBSP Contract tem uma flag para possibilitar cartão de crédito precisa estar na estrutura de CCCB

**Renan Santos:** cartões?

**Renato Filippelli:** mãe. Então eles precisam habilitar a feature flag de CCB mãe pro produto

**Renan Santos:** Tá?

**Renato Filippelli:** autoecut.

**Renan Santos:** Então, do nosso lado é só tirar ali, passar na na tela e lá eles têm que liberar isso. Eles não, desculpa, isso é contract, tá? Então eles têm que aliar com vocês ali.

  
  

### 00:27:14

  

**Renan Santos:** Acho que vale avisar lá,

**Renato Filippelli:** Isso.

**Renan Santos:** Tati, que não é só a nosso eh desbloqueio. Aqui tem mais esse ali para eles alinharem com contrat ou a gente mesmo alinha aqui. O Renato de cont, então já dá para pra gente fazer a ponte.

**Tatiana Nogueira:** É, vamos puxar.

**Renan Santos:** E aí uma outra dúvida.

**Renato Filippelli:** É, em stage já tá habilitado, mas em PR precisa mudar fature flag. O que eu tô pedindo é pra gente garantir que o fluxo tá funcionando,

**Renan Santos:** Boa.

**Renato Filippelli:** porque a gente ficou três semanas sem mexer nessa fit em específico,

**Renan Santos:** Boa. É, eu enfim,

**Renato Filippelli:** sabe?

**Renan Santos:** eu entendo a cautela ali, tá? O hoje o Vini sobre o que a gente fez lá de bater em cartões e tal, isso tá funcionando mesmo em produção, né? produção, eu tenho lá a etapa, eh, ou tá versionado porque eu lembro que a gente fez o esquema de versão lá do do workflow para uma

**Vinicius Rodrigues:** B A gente isso,

**Renan Santos:** entreg, né, na época do

**Renato Filippelli:** Ja.

**Vinicius Rodrigues:** a gente só não bate em cartões hoje na política porque a gente colocou uma regra que só vai se integrar com cartões se o

  
  

### 00:28:00

  

**Renan Santos:** prefeito.

**Vinicius Rodrigues:** cliente do optin. Então, como como a tela tá desabilitada, o cliente nunca dá optim hoje em produção, tá? Como ele nunca dá optin, ele nunca se integra cartões, ele nunca passa pela análise.

**Renan Santos:** Certo?

**Vinicius Rodrigues:** Mas a partir do momento que a gente passar a mostrar a tela e o cliente aceitar a oferta, a integração já vai já vai funcionar normalmente, tá?

**Renan Santos:** Tá beleza. Boa. Eh, eu eu falei que eu entendo a cautela, cara, mas eu seria um pouco menos porque a gente tem muito pouco lead, demora muito pro lead chegar ali e tal. Então, se afetar um lead, ele não conseguir fechar o contrato, eu até avisei eles lá, tá?

**Aurelio Saraiva:** Так.

**Renan Santos:** que agora esqueci o que eu que eu avisei lá, Tati, mas eu avisei a a Gabi lá e ela só assim, mas então podemos subir? Não sei se ela se ela não entrando no detalhe.

**Tatiana Nogueira:** Acho que segue.

**Renan Santos:** que a gente não tem como entrar em contato com o cliente. Se o cliente chegar lá e, ah, eu não dei opt em nada,

**Tatiana Nogueira:** É,

**Renan Santos:** não sei porque que gerou o contrato de cartão para mim, ele não tem com quem falar para reclamar disso.

  
  

### 00:28:56

  

**Tatiana Nogueira:** é CX ele tem, mas CX não vai conseguir fazer nada, né?

**Renan Santos:** Não, né, não tem, teria que chegar pra gente através do XX, a gente conseguiria fazer com bypass,

**Tatiana Nogueira:** A gente pode dar um toque em CX de repente.

**Renan Santos:** mas boa. E acho que isso é importante também, Marcelinho, o monitoramento lá, né? Se essa se a gente tá monitorando, a gente tem a questão das steps ali e tal, mas é possivelmente eu preciso de algum erro, né?

**Marcelo Rodrigues (Marcelinho):** É, em teoria tá ativo, tá? Só que eu não testei esses monitores porque pelo que eu vi lá assim, eu fiquei consultando tempo, ela não teve nenhum erro recente. Então eu não sei dizer se der algum erro ali, ele vai funcionar certinho, porque a gente não testou ainda.

**Renato Filippelli:** Eh, mas de novo, é o que eu tô propondo pra gente fazer um teste é de negócio, tá? Não é nem de step. Acho que isso não pegaria em lugar nenhum. É mais essa jornada tá funcionando mesmo. Como tem poucos clientes, se a gente afetar um, a gente afeta 100%, né? Então a gente garantir que esteja o fluxo tá funcional.

  
  

### 00:29:48

  

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renato Filippelli:** Acho que um tendin até longs, né? para ver se até lá o contrato, desembolso, Gravam, enfim, tá

**Marcelo Rodrigues (Marcelinho):** É que o caminho feliz já é coberto, né?

**Renato Filippelli:** funcionando.

**Marcelo Rodrigues (Marcelinho):** Aquele teste ind. Tô rodando direto. Tanto que eu também peguei lá rodando aquele end to end, aquele problema que tava no componente lá em stage.

**Renato Filippelli:** É, minha visão de end to end é o cliente recebeu dinheiro na conta e não ele só na nossa jornada, tá? A gente tem integrações com plataformas, a gente precisa garantir que o processo inteiro tá funcionando. Acho que essa a validação que a gente precisa fazer, garantir que habilitando o cartão, isso continua funcionando,

**Renan Santos:** Boa. É, eu considero que é um conteste integrado, tá? O que a gente consegue testar aqui,

**Renato Filippelli:** sabe?

**Renan Santos:** que faz sentido pro nosso escopo, é até o orquestrador, orquestrador chamando cartões, recebendo a resposta e chamando o contrato. Eh, dali paraa frente um teste lá de compra que teria que

**Renato Filippelli:** É precisa envolver,

  
  

### 00:30:39

  

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** precisa alinhar, ter que fazer junto,

**Marcelo Rodrigues (Marcelinho):** mas mas esse end ele faz tudo todo esse

**Renato Filippelli:** né? Acho que é em

**Gustavo Bertolino:** Eh,

**Renan Santos:** isso

**Marcelo Rodrigues (Marcelinho):** fluxo. É, a gente não consegue, não é diferente.

**Gustavo Bertolino:** Eu

**Marcelo Rodrigues (Marcelinho):** O end é clicar na tela mesmo.

**Renato Filippelli:** conjunto.

**Marcelo Rodrigues (Marcelinho):** Ele fica clicando na tela até o

**Renan Santos:** é que o o acho que não dá para seguir depois, Marcelinho, porque não dá para assinar o contrato,

**Marcelo Rodrigues (Marcelinho):** fim.

**Renan Santos:** né? ou vocês estão fazendo bypass na estatura do porque ele gera um e-mail aleatório.

**Vinicius Rodrigues:** Всё.

**Renan Santos:** A gente não vai ter acesso ao e-mail para receber algum top.

**Marcelo Rodrigues (Marcelinho):** Aquele final da esteira. É, entendi.

**Renan Santos:** É o que o Renato quer ir até Lance não tem como.

**Gustavo Bertolino:** e no e eu sugiro envolver

**Renan Santos:** A gente precisa assinar, tem que ser um lead nosso e

**Marcelo Rodrigues (Marcelinho):** Да.

**Gustavo Bertolino:** eh de novo o pessoal lá.

**Renan Santos:** tal.

  
  

### 00:31:11

  

**Gustavo Bertolino:** lá de cartões que tem mais conhecimento dessa parte de low,

**Aurelio Saraiva:** Ка.

**Gustavo Bertolino:** as contracts e o pessoal de contracts para tipo ver se tá tudo OK nessa parte pós assinatura, porque pelo que eu lembro lá do teste integrado, o Renato tava junto ali com nós, eu e o e Renato estávamos juntos com o pessoal ali e tipo teve muito, parece que teve muito ajuste assim, ah, vamos fazer isso, vamos fazer aquilo para passar na parte de longe, desembolso. Então, acho que é mais para mais esse cuidado também, tá? já que vai ativar agora e passou esse intervalo todo de três semanas, talvez seja interessante envolvê-los ali de novo.

**Renan Santos:** Bom, então, Tati, não vai ser tão rápido, tá? Eh, a gente deveria pegar um tempo aí com o André, sim, né? um tempo com o André e com o Natan ali de contract para fazer um teste integrado. Eh, não sei se bom, hoje acho que dá se consegue se você conseguir puxar, Mateus, já que você tava fazendo os testes ali. Eh, aí eu comentei o Vini pode dar um apoio ali também para para ser alinhamento com o André e tal, que ele participou bastante ali dos testes e o Natan lá de Conflex e tal.

  
  

### 00:32:18

  

**Renan Santos:** Aí no sei se a gente envolve alguém de longo para ver se chego lá ou o próprio time de cartões já tem o

**Gustavo Bertolino:** É, parece que tem um um cara de um cara de cartão de crédito que conhece desse contexto de longas,

**Renan Santos:** conhecimento.

**Gustavo Bertolino:** tá? Inclusive ele participou lá do nosso teste. Aí eles aí o pessoal lá de cartões vai saber quem

**Renan Santos:** Boa,

**Gustavo Bertolino:** é.

**Mateus Alcova:** Pessoal de cartões. Tá só, só me passa as pessoas. É o André Cardoso. É isso,

**Renan Santos:** André Neg.

**Vinicius Rodrigues:** Eu te ajudo,

**Mateus Alcova:** Ner?

**Renan Santos:** Vou passar lá na

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Tá

**Vinicius Rodrigues:** Se mat é mais, será que não é mais fácil?

**Renan Santos:** trade.

**Vinicius Rodrigues:** Eu eu puxo,

**Mateus Alcova:** beleza.

**Vinicius Rodrigues:** eu eu e o Mar puxar. É bom que eu já sei quem são as pessoas. A gente só faz.

**Mateus Alcova:** Fechou. Beleza.

**Vinicius Rodrigues:** Beleza.

**Mateus Alcova:** A gente fala então.

**Tatiana Nogueira:** A única coisa é não impactar as nossas outras prioridades,

**Vinicius Rodrigues:** Sim, sim.

  
  

### 00:32:56

  

**Tatiana Nogueira:** que daí eu preciso até resgatar qual que é.

**Renan Santos:** Ah, vai tá, né? A gente tá tirando dois dev nosso aqui.

**Tatiana Nogueira:** Então,

**Renan Santos:** Um dev de compra,

**Tatiana Nogueira:** mas que que tá que que tava lá? Eh, eu eu a gente até dar a a situação hoje tá crítica.

**Renan Santos:** tio.

**Tatiana Nogueira:** Tô assim hoje, gente. Tive um acidente aqui, minha filha meteu o dedo no meu olho, não tô conseguindo abrir o olho direito e vou ficar até meio meio off hoje, tá? E e aí e aí em relação a isso, gente, eh a gente tinha colocado alguns pontos na planning que eu já nem lembro mais,

**Renan Santos:** Beleza.

**Tatiana Nogueira:** não dá para ficar olhando tela aqui e eu não sei se vai impactar a gente puxar isso de cartões agora, porque daí eu acho que dá pra gente alinhar Rena, com a Gabi de tipo paramos, o que estamos fazendo para subir feature de cartões ou terminamos e depois a gente puxa esse teste para subir cartões. Eu tendo ir para esse lado, entendeu?

**Renan Santos:** Ah, se eles não tiverem com pressa lá,

**Tatiana Nogueira:** Eh,

**Renan Santos:** porque na prática a gente tava cobrando eles, né?

**Tatiana Nogueira:** isso,

  
  

### 00:33:52

  

**Renan Santos:** Se eles não tiverem com pressa,

**Tatiana Nogueira:** entendeu?

**Renan Santos:** eu não vejo

**Tatiana Nogueira:** Então,

**Renan Santos:** problema.

**Tatiana Nogueira:** só queria resgatar o que que a gente tem aqui na nossa listinha da semana, que eu não lembro mais,

**Renan Santos:** Tá,

**Tatiana Nogueira:** Renan.

**Renan Santos:** peguei aqui junho 15, eh, que que a gente tinha de prioridade, tá?

**Tatiana Nogueira:** É,

**Renan Santos:** Concluiu o desenvolvimento da hubcluiu,

**Tatiana Nogueira:** foi,

**Renan Santos:** foi tela de loading,

**Tatiana Nogueira:** né?

**Renan Santos:** tá em desenvolvimento, então acho que tá, já tá para review ali, né? pelo que a Mari comentou, acho que já testou,

**Tatiana Nogueira:** Tá.

**Renan Santos:** seria mais para fechar alguns pontos, refinar. Eh,

**Tatiana Nogueira:** Calma.

**Renan Santos:** a gente iniciaria a parte da hubv, tá? O refinamento, refinar,

**Tatiana Nogueira:** Uhum.

**Renan Santos:** gerar as técnicas ali do que seria a rubitoria é o que a gente eh

**Tatiana Nogueira:** Tá.

**Renan Santos:** absorveu ali, né?

**Tatiana Nogueira:** Tá. Que daí não pararia isso,

**Renan Santos:** O isso não é não paralelo.

**Tatiana Nogueira:** né? Tá.

  
  

### 00:34:32

  

**Tatiana Nogueira:** Ainda é,

**Renan Santos:** Então, na prática não tem muito problema.

**Tatiana Nogueira:** acho que não tem problema.

**Renan Santos:** listagem de motivo de pendência tá com o Renato.

**Tatiana Nogueira:** A gente atrasaria a parte do refluxo no né?

**Renan Santos:** Seria o hubo que atrasar um pouquinho ali,

**Tatiana Nogueira:** Não tem problema, tá? Então, daria pra gente pôr cartões.

**Renan Santos:** principalmente.

**Tatiana Nogueira:** A única coisa que eu fico na dúvida é se alguém mais poderia apoiar em vistoria.

**Renan Santos:** Em que sentido? Acho que mais gente ali não sei se tem tanto.

**Tatiana Nogueira:** para não tá bom porque a vistoria é

**Gustavo Bertolino:** Eh

**Renan Santos:** Eu resolveria,

**Gustavo Bertolino:** Да.

**Renan Santos:** tá?

**Tatiana Nogueira:** prioritária,

**Renan Santos:** Não, boa.

**Tatiana Nogueira:** ó.

**Renan Santos:** Mas a gente já tem três, três pessoas na frente, na frente da historia ali já, né? Calvino, Kid e o Gustavo.

**Tatiana Nogueira:** Tá bom.

**Renan Santos:** Então acho que já trem diferentes, mas relacionado a

**Tatiana Nogueira:** Tá bom. Então, podemos puxar essa parte de cartões. E aí,

**Renan Santos:** transitoria.

**Tatiana Nogueira:** Renan, faz só essa gentileza de alinhar com a Gabi, porque ela tava perguntando quando ia subir e tal.

  
  

### 00:35:16

  

**Tatiana Nogueira:** Então fala que a gente vai fazer os testes, né, e que provavelmente segunda, terça, sei lá. Daí você vê a data que seria para só alinhar com ela,

**Renan Santos:** Tá beleza. Pode ser.

**Tatiana Nogueira:** por favor.

**Renan Santos:** Ô Gustavo,

**Tatiana Nogueira:** Obrigada.

**Renan Santos:** também não vou poder ficar pro posso,

**Tatiana Nogueira:** Yeah.

**Renan Santos:** não sei mais quem vai poder porque a gente tem uma outra agenda agora, mas se não rolar da pode mandar lá que a

**Gustavo Bertolino:** É,

**Renan Santos:** gente tá

**Gustavo Bertolino:** eu vou mandar assim então lá porque mais o o o a segunda dúvida ali do comentário, aí a gente comenta lá o primeiro.

**Renan Santos:** beleza.

**Gustavo Bertolino:** O Kid já tá eh me ajudando

**Aurelio Saraiva:** Tá. Ô Renan,

**Renan Santos:** Fechou.

**Aurelio Saraiva:** você tem alguma outra renda agora aí? Tática também.

**Gustavo Bertolino:** aqui.

**Aurelio Saraiva:** Eu queria uns cinco minutinhos de vocês aí.

**Renan Santos:** Ah, foi mal,

**Tatiana Nogueira:** Consigo 5 minutos.

**Renan Santos:** foi mal. Eu achei que eu tinha, mas a outra 11 não tem agenda não.

**Tatiana Nogueira:** Eu também

**Renan Santos:** Eu posso ficar aqui? Posso ter tempo?

**Tatiana Nogueira:** posso.

**Renan Santos:** Você quer pular para outra?

**Aurelio Saraiva:** Sim, vamos falar para outra ali.

**Renan Santos:** Beleza. De mandar o link.

**Tatiana Nogueira:** Valeu, gente.

**Renan Santos:** Valeu,

**Gustavo Bertolino:** Valeu,

**Aurelio Saraiva:** Falou, gente.

**Gustavo Bertolino:** pessoal.

**Aurelio Saraiva:** Tchau.

**Tatiana Nogueira:** Tá.

**Aurelio Saraiva:** Co?

**Tatiana Nogueira:** Ciao.

  
  

### A transcrição foi encerrada após 00:36:24

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr