# **ð Observações**  

 nov. 5, 2026

## **Estrategia nova arqutietura HE**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Estrategia nova arqutietura HE](https://calendar.google.com/calendar/event?eid=NnJlc2dwMWVzZ2Z1MXU1MHE5Y2txajFiNWUgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?usp=drive_web&tab=t.fp3b4mje963x) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1h3Hi9EwF7gvBBAZDWN2-YqQoWoGz_S-tJqe3EwrmoOY/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Apresentação da escopo de releases com planejamento de arquitetura e alocação de recursos  
  
**Divisão da Esteira Home**  
Entrega dividida em 2 releases com foco na nova arquitetura e controle de tráfego.  
  
**Estratégia e Backoffice**  
Engenharia assume a prioridade com foco em operações assistidas e migração de ferramentas.  
  
**Escopo e Cronograma**  
Delimitado o escopo inicial para propostas com 1 único participante visando o quarto trimestre.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Estimativa de escopo e cronograma** Apresentação de uma estimativa inicial de cronograma e escopo até o final do trimestre para a primeira release.

  

## **Alinhada**

  - **Exclusão de públicos B2B e Topap** Exclusão dos públicos de B2B e Topap do escopo da primeira entrega da esteira nova.
  - **Rollout por canal de entrada** Definição do rollout na esteira nova por canal de entrada em vez de por perfil de cliente.
  - **Priorização do backoffice e operações assistidas** Foco da arquitetura nova em operações assistidas e backoffice, evitando focar em autoatendimento ou agentes de inteligência artificial como pré-requisitos iniciais.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Estimar cronograma entrega: Realizar o exercício de estimativa de entregas com o time. Enviar o cronograma estimado antes da reunião de terça-feira.
  - \[Ronaldo Dias\] Alinhar premissas estratégicas: Reforçar com Ricardo a premissa de foco no backoffice e na arquitetura durante a reunião de alinhamento. Garantir o alinhamento estratégico sobre as prioridades do grupo.
  - \[Ronaldo Dias\] Pressionar análise crédito: Pressionar o time para viabilizar a entrega da análise de crédito no quarto trimestre.
  - \[Aurelio Saraiva\] Agendar call Temporal: Agendar uma reunião com o contato que implementou Temporal IO no Miro e Slack para discutir estratégias de versionamento de fluxo.
  - \[Eduardo Maçan\] Preparar racional release: Montar um racional em 2 slides para guiar a discussão sobre a próxima release.

  
  

### **Detalhes**

**Escopo Inicial e Divisão da Esteira Home em Releases**: Ronaldo Dias apresentou a divisão da entrega em duas releases, sendo a primeira focada em antecipar valor até a etapa de proposta na nova arquitetura e a segunda cobrindo o restante da esteira. Foram excluídos da primeira entrega os públicos B2B e Topap devido às suas peculiaridades e à necessidade de reflexão no portal do parceiro ([00:00:01](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.329rbawiyr7e)). Eduardo Maçan e Aurelio Saraiva destacaram que, diferentemente do Auto Equity onde o rollout ocorreu por perfil de cliente, em Home o rollout é feito por canal de entrada direto ([00:01:27](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.36zp6f3clkor)).

-----

**Decisão sobre a Inclusão da Pré-Qualificação na Primeira Release**: Eduardo Costa questionou a motivação para a Pré-Qualificação não estar na nova arquitetura desde a primeira release ([00:02:31](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.8v7xfdokeer9)). Ronaldo Dias esclareceu que a ausência foi uma falha no desenho inicial, mas Renato Filippelli argumentou que mexer na Pré-Qualificação agora exigiria alterações no Home Core que seriam descartadas em seguida ([00:04:32](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.pbowhk4jcd2i)). Ronaldo Dias reforçou que a equipe composta por Léo, Lear Willers, Eduardo Maçan e Renato Filippelli já avançou na implementação da bifurcação no Home Core, concluindo que alterar isso geraria retrabalho e atrasos ([00:05:35](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.muvi4k29w2cp)).

-----

**Alocação de Equipe e Transição de Recursos de Auto Equity**: Ronaldo Dias detalhou que a equipe inicial conta com três pessoas trabalhando com Renato Filippelli, incluindo Léo e Lear Willers ([00:07:58](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.h5py56mjtc7b)). Aurelio Saraiva e Eduardo Maçan discutiram que, à medida que as questões regulatórias de Auto Equity forem resolvidas e o projeto avançar, o foco de mais pessoas será transferido gradualmente para a esteira de Home ([00:09:11](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.xby9q5hptbrx)).

-----

**Estratégia de Fallback e Controle de Tráfego no Home Core**: Ronaldo Dias explicou que a primeira release utiliza o Home Core para bifurcar o tráfego com controle percentual, permitindo direcionar os leads para a nova arquitetura sem iniciar o Camunda imediatamente, mantendo a viabilidade de um mecanismo de retorno para a esteira antiga. Léo realizou testes com mensagens correlacionadas no Camunda para iniciar uma instância a partir do ponto exato da escolha da proposta completada, evitando poluir o domínio novo com lógica de jornada ([00:06:46](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.y7l4bm2xfeid)) ([00:10:17](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.c58ei8of2tfs)).

-----

**Abordagem Big Bang para a Segunda Release e Evolução do Minutador**: Ronaldo Dias indicou que a segunda release será entregue no formato big bang, sem sincronismo etapa a etapa, exigindo técnicas como testes em modo sombra ou testes de retorno antes da liberação total para clientes reais ([00:12:37](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.v7gxvacf5y8m)). Paralelamente, Thiago está liderando a migração do Minutador de Electron JS desktop para a web no backoffice, o que permitirá futuramente adaptar a ferramenta para entidades de plataforma sem reconstruir toda a complexidade ([00:13:47](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.5pvd7q1mpoaw)).

-----

**Foco no Backoffice e Lições Aprendidas de Auto Equity**: Eduardo Costa, Aurelio Saraiva e Eduardo Maçan discutiram as lições de Auto Equity, onde o foco excessivo em autoserviço e na dependência da equipe de inteligência artificial travou o andamento do projeto ([00:15:59](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.xyufv5m4971h)) ([00:19:34](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.an3bjka8plzj)). Aurelio Saraiva e Eduardo Maçan convergiram no consenso de que a engenharia deve dar a palavra final e que o foco principal da nova arquitetura em Home deve ser o backoffice e as operações assistidas, sem aguardar desenvolvimentos da inteligência artificial para avançar ([00:21:42](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.yu2oq48e3dmc)) ([00:24:32](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.uhycisk35ijw)).

-----

**Eliminação de Automações de Business Process Redundantes e Carterização**: Ronaldo Dias explicou que muitas automações de Business Process em Home serviam para cobrir ineficiências legadas, como sincronizações manuais via Pipefy e Make com o MDO ([00:27:46](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.w5zgscer4dk6)). A carterização utilizará a mesma solução baseada em Zoho implementada em Auto Equity, eliminando fluxos manuais, embora todos os processos estejam devidamente catalogados ([00:28:55](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.doja0f1q1f1)).

-----

**Meta de Redução de Tempo e Análise de Complexidade da Esteira de Home**: Ronaldo Dias destacou que o objetivo principal da primeira entrega é reduzir o tempo entre a criação do lead e a oferta para que a pessoa cliente possa aguardar em tela ([00:29:57](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.i28e99ro2u2a)). Eduardo Costa e Ronaldo Dias pontuaram que a esteira de Home é significativamente mais complexa que a de Auto Equity, processando entre 2.000 e 2.500 leads por dia com conversão inferior a 1% (embora chegue a 60% a 70% em etapas específicas), o que torna a perda de leads altamente indesejada ([00:32:12](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.wl1w64izj97)).

-----

**Alinhamento de Expectativas com a Liderança e Cronograma Inicial**: Ronaldo Dias respondeu a Eduardo Costa sobre as expectativas de cronograma até o final do trimestre, comprometendo-se a realizar um exercício de estimativa com a equipe antes da próxima reunião ([00:37:28](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.pgu2zzo8yid)). Aurelio Saraiva questionou a viabilidade de fechar a análise de crédito no quarto trimestre, e Ronaldo Dias afirmou que pretende mirar no quarto trimestre, utilizando como base o parâmetro de Auto Equity, onde o perfil ouro e a análise de crédito foram concluídos em dois meses ([00:40:23](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.o14izzk364qp)).

-----

**Envolvimento da Equipe de Motores de Crédito e Tratamento de Múltiplos Participantes**: Eduardo Costa e Ronaldo Dias detalharam que a equipe de motores de crédito conta com Silvio, além de Fernando e Henrique, e discutiram os desafios de regras de crédito para Home, como a presença de múltiplos participantes ([00:41:08](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.pf0l4u57v3ti)). Ronaldo Dias propôs delimitar o escopo inicial para propostas com um único participante, aplicando retorno para casos mais complexos com múltiplos participantes caso necessário ([00:42:11](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.d6ba1oisc0lh)).

-----

**Uso e Evolução do Orquestrador Temporal e Versões de Fluxo**: Eduardo Costa levantou questionamentos sobre a necessidade de evoluir o uso do orquestrador Temporal, e Ronaldo Dias apontou o desafio crítico de versionamento de fluxos e retrocompatibilidade em Home devido ao longo tempo que a pessoa cliente permanece na jornada ([00:44:18](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.ww3tgz3fdi6e)). Aurelio Saraiva sugeriu explorar subfluxos no Temporal e mencionou um contato na Espanha com experiência no Miro e Slack para trocar experiências sobre a gestão de alterações de workflow, enquanto Eduardo Maçan e Renato Filippelli debateram a necessidade de estruturar um time de plataforma dedicado para os componentes centrais no próximo ano ([00:46:21](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.90uls2x0hjgb)) ([00:49:27](https://docs.google.com/document/d/1Fonu4capKqD4P5Lnm2L-aNVCKITQYy-CHOhd5Ro4C-k/edit?ouid=108913238464406425154#heading=h.ypz02p1ocjp0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Nr3NEp9879WcdUuepiakDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 5, 2026

## **Estrategia nova arqutietura HE - Transcrição**

### **00:00:01**

  

**Ronaldo Dias:** Eh, a gente meio que convencionou de termos meio que de certa forma duas relíises, né? Uma relase inicial em que a gente antecipa valor, indo até a etapa de proposta na na arquitetura nova e depois seguindo pela antiga e uma segunda release que aí seria o o restante inteiro da esteira. Então, trazendo aqui num desenho para para tangibilizar um pouco melhor, a gente tem aqui, né, no primeira na primeira entrega a entrada do lead signo lead formal da BU. a PQ ainda executando na arquitetura atual, acho que uma linha muito próximo do que a gente fez aqui com alto. Eh, e pós PQ a gente tem o split eh do público. É, para esse público inicial, a gente vai poder atacar, como a gente tá olhando para um pedaço mais específico, a gente vai conseguir atacar ele de forma mais ampla. Só que eu tô excluindo desse desse público aqui, Topap, porque entraria no escopo já de NR e Topap tem suas peculiaridades ali, que eu acho que vale ser visto de forma apartada, uma jornada diferente. E no primeiro momento os leads de B2B, porque B2B pra gente poder trazer para uma estrutura nova, teria que refletir também no portal do parceiro.

  
  

### **00:01:27**

  

**Ronaldo Dias:** Então,

**Aurelio Saraiva:** M.

**Ronaldo Dias:** a gente tá excluindo esses dois públicos eh desse desse primeiro dessa primeira entrega. Os os demais a gente poderia atender já nessa primeira etapa aqui para mostrar a proposta

**Eduardo Maçan:** E então, então, resumindo, a gente tem eh quais são os públicos que a gente incluiu e excluiu? A gente excluiu B2B e Topap.

**Ronaldo Dias:** B2B e top. Isso.

**Eduardo Maçan:** E aí dos outros o a gente tá olhando para todos os públicos, né, a partir tirando esses,

**Ronaldo Dias:** Так.

**Eduardo Maçan:** porque é uma das coisas que pegaram um pouco na em auto equity foi justamente essa esse questionamento da gente adicionando perfil a perfil e numa jornada to

**Ronaldo Dias:** Что?

**Eduardo Maçan:** end.

**Aurelio Saraiva:** Eh,

**Eduardo Maçan:** Sim.

**Aurelio Saraiva:** é isso. Isso aí, tá, Maçan. Eh, a diferença aqui é que,

**Eduardo Maçan:** Угуm.

**Aurelio Saraiva:** eh, em alto, eh, a, eh, o rollout foi por perfil de cliente, tá, que a gente fez. E aqui a gente tá falando que o rollout aqui não é por perfil do cliente, é por canal de entrada, né?

  
  

### **00:02:31**

  

**Aurelio Saraiva:** Ou seja, canais de tipo top em si, né? É, top acaba sendo um perfil de cliente, né?

**Ronaldo Dias:** perfil também.

**Aurelio Saraiva:** Mas perfil, mas B2B,

**Eduardo Maçan:** Pois é.

**Aurelio Saraiva:** por exemplo, a gente não estaria colocando inicialmente, por exemplo, um canal, ou seja, seria só as pessoas que entram pelo le de forma normal, né? Eh, dentro do teu processo, né?

**Eduardo Maçan:** Certo.

**Ronaldo Dias:** Então aqui a gente tá falando de leads diretos de first low. Aí entra return, entra todas as características. A ideia é que a gente consiga fazer a análise de crédito deles eh na arquitetura nova e mostrar uma oferta na arquitetura nova. Você pode falar,

**Eduardo Costa:** Eh, qual que foi a motivação para PQ não tá na arquitetura nova mesmo na Release do? Qual que foi o racional aí?

**Ronaldo Dias:** eh, aqui, putz, poderia tá, acho que é só um falha do desenho, tá? Poderia tá. Eh, não tem um impeditivo da gente seguir para uma relase do dessa forma e criar uma três em que a gente migra PQ, tá?

  
  

### **00:03:30**

  

**Ronaldo Dias:** Eh, pensando no menor recorte possível de valor para rel, eu tiraria PQ, mas o esforço é pequeno. Aqui é uma chamada pro, vai uma forma resumida ali pro pro crio, para executar uma política. Tem os dados para coletar, tudo mais, mas poderia estar, tá? Eu só ficou desse jeito por por não ter pensado nela.

**Eduardo Costa:** Hoje existe alguma coisa que acontece entre a PQ e análise de crédito ou saindo de um já vai pro outro?

**Ronaldo Dias:** Tem tem processos que é justamente o que entra aqui, tá?

**Eduardo Maçan:** E e aqueles modelos de propensão todos que a gente tem, em que em que entre quais caixinhas eles eles rodam?

**Ronaldo Dias:** Eles rodam entre PQ e análise de crédito. E é justamente a gente aqui, eu tô simplificando análise de crédito,

**Eduardo Maçan:** Aham. Inclusive,

**Ronaldo Dias:** mas a gente vai tirar da PQ e vai levar pra estrutura nova. E aí todos esses processos vão rodar na estrutura nova já.

**Eduardo Maçan:** é, tá?

**Ronaldo Dias:** inclusive calcular origin da probability,

**Eduardo Maçan:** Inclusive esses

**Ronaldo Dias:** que é o probade de originação,

  
  

### **00:04:32**

  

**Eduardo Maçan:** Uhum.

**Ronaldo Dias:** é rodar bastos esses processos que são necessários pra gente avançar com eles vão ser executados à nova.

**Eduardo Maçan:** E tem e vai ter necessidade de reescrito ou basicamente vai ser manter os mesmos serviços e só apontar para outro lugar?

**Ronaldo Dias:** a gente não vai aproveitar nada do que for legado. Só que, por exemplo, serviços que nem o original probability, que é de 10, é o mesmo.

**Eduardo Maçan:** Ah, tá lá. Mas tudo bem que isso é externo,

**Ronaldo Dias:** A gente consome o mesmo.

**Eduardo Maçan:** não foi nada implementado pela gente aqui dentro Да.

**Ronaldo Dias:** Isso agora e agora o que é da BU a gente não reaproveita. Pode falar, Renato.

**Renato Filippelli:** É só trazendo um contexto, a gente tá mexendo numa parte do, a ideia é a gente mexer numa parte do fluxo que a gente vai não vai aproveitar depois, né? Então a gente tá falando de não mexer na PQ agora, mas na release do mexer na PQ, que que quer dizer? não mexer na release, não mexer na PQ agora no release um, a gente tá mexendo no home core e tem colocando regras que quando a gente mexer na PQ vai ser descartado toda essa alteração que a gente tá fazendo.

  
  

### **00:05:35**

  

**Renato Filippelli:** Aí minha provocação para mim mesmo também, mas trazendo para vocês é não vale a gente já antecipar isso. Eu sei que é difícil a gente voltar, né, em decisões que a gente tem, mas eh mexer na PQ depois eh eu não sei o quão depois seria, mas a gente não aproveitaria o que a gente tá fazendo agora, pelo menos nessa nesse corte da nova arquitetura, né?

**Ronaldo Dias:** Mas aqui, Renato, acho que tem dois pontos, tá? Migrar a PQ agora significa que a gente vai suprimir muita coisa lá do do homecore e isso vai dificultar a gente a devolver o cliente paraa esteira nova e o retrabalho, porque a galera já tá implementando, já tá sendo feito essa parte. Acho que avançou até legal aí no dia de ontem, tá? Então essa parte do flexi de bifurcar as coisas aqui, o pessoal já tá implementando lá no no home core. Então eu se a gente ficar indo e voltando, eu acho que a gente não avança. Eh, eu tentaria bater um martelo nesse. Vamos com esse. Se a gente ficar voltando, acho que a gente vai se perder em retrabalho aqui, tá?

  
  

### **00:06:46**

  

**Ronaldo Dias:** Então, só adiantando mais aqui, né? A a ideia da primeira release, que que a gente tá fazendo? A gente foi pro homecore, porque essa parte aqui tá no homecore, a gente tá vendo o público elegível e bifurcando ele com controle de tráfego. Então, se a gente quiser depois liberar X%, Y%, a gente tem essa possibilidade, desse controle de quanto vai para Ester nova e quem e quanto não vai. E é o ponto que o Filippelli falou, é algo que a gente tá implementando agora, o Homecore não vai existir no futuro. Eh, então é é um trabalho agora que a gente descarta depois, tá?

**Renato Filippelli:** É, mas pelo que eu entendi, tá tá fácil, né? É assim,

**Ronaldo Dias:** É, hum,

**Renato Filippelli:** já estamos no quase terminando em um,

**Ronaldo Dias:** já estamos avançado.

**Renato Filippelli:** dois dias, então acho

**Ronaldo Dias:** É, eu acho que até amanhã a galera deve terminar essa parte aqui, tá? Eh, pelo que eu peguei de estimativa com eles ontem, então, estamos já avançado. E aí, passando desse ponto, a gente passa a bola paraa arquitetura nova e aí a gente tem, né, a criação das da dos componentes de plataforma e da estruturação dos steps de necessários pra gente executar crédito.

  
  

### **00:07:58**

  

**Ronaldo Dias:** Então, aí entra todo aquele pacote que eu tava citando ali de rodar originate probability, rodar eh para Alfs, rodar a própria política de análise de crédito, rodar um step para gerar proposta, que é o proposal plane e ter um proposal choice. E aí na sequência a gente tem aí a volta paraa esteira antiga. Então, tem um desenho. Deixa eu tirar aqui rapidinho. Como que seria isso? O Léo me passou aqui.

**Eduardo Costa:** Você falou que o pessoal já tá trabalhando nisso. Hoje é um time de quantas pessoas?

**Ronaldo Dias:** Eh, três contando com o Renato. Então é o Léo,

**Eduardo Costa:** Вот.

**Ronaldo Dias:** Lear Willers e o Maçan. Nesse time junto com o Renato,

**Aurelio Saraiva:** Isso para começar,

**Eduardo Costa:** Esse Léo,

**Aurelio Saraiva:** né?

**Eduardo Costa:** ele ele já trabalhou em home antes,

**Ronaldo Dias:** ele era de Rome.

**Eduardo Costa:** tá bom? Pelo menos uma pessoa, né?

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** É isso. Isso para começar,

**Ronaldo Dias:** O que acontece?

**Aurelio Saraiva:** né,

**Eduardo Costa:** aqui.

**Aurelio Saraiva:** Ronaldo, mas eh se a gente avançar ali, né, com a com a autet, né, a gente tem foco de mais pessoas depois no no time também, né?

  
  

### **00:09:11**

  

**Aurelio Saraiva:** É isso. É isso, né?

**Eduardo Maçan:** Sim. E a gente também tinha uma outra pessoa que tava eh eventualmente

**Aurelio Saraiva:** Ah.

**Eduardo Maçan:** disponível eh depois lá em alta depois de resolver algumas questões de regulatório. Eu acho que até já tavam prontas, eh, que a gente pode avaliar se vem para cá ou se a gente Então, assim, tem tem temos eh eh de onde tirar mais gente à medida que a gente for avançando. Eu imagino que esse é o caminho, tá? A gente vai tirando o foco de auto equity e vai passando para home à medida que home vai ganhando proporção.

**Ronaldo Dias:** Boa. E aqui, eh, por hora é seu time, mas eles já estão trabalhando,

**Aurelio Saraiva:** Ча.

**Ronaldo Dias:** tá? Como que a gente tá estruturando essa parte inicial, tá? A gente não tá focando ainda, o time tá focando mais no na divisão de tráfego e a gente ir paraa Estena Nova. Eh, depois temos, a gente teria a possibilidade, se a gente quiser e ver que faz sentido, de implementar o fallo, porque como ainda tá bem no começo do do funil,

  
  

### **00:10:17**

  

**Renato Filippelli:** Так.

**Ronaldo Dias:** se a gente quiser por alguma razão devolver pro início, há uma possibilidade, tá? Eh, que aí seria tá tá tudo viável para dar o start aqui no no começo do Camunda. A gente tá parando eh imediatamente antes de dar o start no Camunda. Então, o lead que vai paraa arquitetura nova, ele não inicia Camunda, mas ele tá com o restante todo pronto. Eh, então o fallback seria dar o start aqui e ele seguir naturalmente. Nessa estratégia que a gente quer de pós escolha de proposta devolver o cliente pra arquitetura nova, o Léo fez um teste de como seria a gente criar uma estância do Camo, diferente, né? tem um início num ponto diferente. E aí o Camunda tem uma estrutura que chama correlated message, que é esse envelopinho aqui em cima, só que não existe hoje em produção, que permite que a gente inicie uma instância a partir dele de qualquer ponto. Então, a ideia seria a gente, quando o cliente finalizar o processo do escolha de proposta, eh, iniciar a instância, que o homecore ouviu o evento ali, provavelmente vai ser o evento, tá?

  
  

### **00:11:31**

  

**Ronaldo Dias:** A gente não discutiu tanto essa parte aqui ainda, mas durante o homecore houve o evento da LAP de proposal choice completed e ele dá esse start aqui. Então a gente não poluiria nem o domínio da aplicação nova com coisas do do journey Camunda, esse tipo de coisa. Mas a gente tem que discutir um pouco mais implementação aqui. A gente só fez o teste para validar a viabilidade. E aí, basicamente eles sairiam bolinha daqui, né? Iniciaria a estância aqui e ela viria para crédito com a marcação de que o cliente já escolheu a proposta. Então ele já cairia no ponto exato que ele teria se ele tivesse seguido pela esteira antiga, tá? Eh, então essa seria a primeira release, tá? Então a gente inicia, né, no no homecore antes de ir pro pro Camunda, a gente bifurca o tráfego para todos os públicos, exceto aqueles que eu comentei pra estrutura nova. Roda tudo que tem que rodar, que é o que roda nessa etapa aqui, né? O que faz sentido rodar. faz análise de crédito, dá uma experiência pro cliente onde ele consegue escolher a proposta, algo mais ou menos equivalente ao que existe hoje de experiência em home.

  
  

### **00:12:37**

  

**Ronaldo Dias:** Feito isso, ele aceitando seguir, a gente devolve ele pro fluxo antigo, eh, no ponto onde ele deveria estar. Essa seria R1, deixa eu voltar aqui para mostrar. Seria uma R2, digamos assim, né? Na R2 a gente não faz isso de forma incremental, né? não vai, esse cinc não vai acontecer mais etapa a etapa. Então a gente tem uma entrega que ela é mais big bang. Então, as demais etapas passam a ser construídas a nova esteira, sem sincronismo com a antiga. E aí, provavelmente, a gente não vai poder passar eh muito tráfego dessa reliz aqui eh

**Renato Filippelli:** Ok.

**Ronaldo Dias:** até a gente ter ela completa. Aí aqui a gente vai naquelas técnicas que a gente tava discutindo de fazer um back test, de rodar no modo sombra, alguma coisa pra gente validando a estrutura com com dados mais reais para não ser um big b totalmente a cegas quando a gente liga em produção. Mas a entrega com cliente real, podendo seguir ponto a ponto, ela só vai acontecer quando a gente conseguir chegar no final da esteira, tá?

  
  

### **00:13:47**

  

**Ronaldo Dias:** Eh, e aqui vem um ponto também que eh muda um pouquinho, que é com relação ao minutador. O minutador, o Thiago já tá fazendo. Thiago não tá diretamente, o Thiago é o Stef de home. Ele não tá diretamente eh com parte do time aqui, mas ele tá participando bem próximo e ele já tá com a frente de levar o Minutador paraa web. Mutador hoje é um Electron JS que roda em desktop. Ele já tá com trabalho de levar isso paraa web. rodando dentro do backoffice. que depois desse trabalho dele a gente tem uma evolução do nosso lado que é adaptar para o minutador não depender de dados do home core, depender de dados de lap, person, asset das entidades de plataforma, que aí seria possível usar o minutador para atender eh a esteira nova, sem a gente precisar reconstruir toda essa complexidade numa primeira entrega, que já vai ser bem grande. Pode falar, maçã.

**Eduardo Maçan:** Eso.

**Ronaldo Dias:** Вот.

**Eduardo Maçan:** Essa funcionalidade toda que a gente vai implementar, ela é ela é muito mais portal de operações e e funcionalidade do tipo aprovar esse documento, aprovar o laudo, analisar do que necessariamente orquestração de fluxo.

  
  

### **00:15:06**

  

**Eduardo Maçan:** O que que tá envolvido ali nessa porque por minha pergunta?

**Ronaldo Dias:** Eh,

**Eduardo Maçan:** para para entender um pouquinho como é que a gente vai. Eu sugeri, né, a gente fazer shadow, a gente aproveitar dados de produção de alguma maneira, mas eu mesmo ainda não visualizei muito como a gente pode fazer isso nessa implementação big bang aqui. M.

**Ronaldo Dias:** boa. É, as minustas do detalhe aqui a gente tem que pensar como testar, tá? Como implementar esse teste, mas de experiência do cliente, se a gente for refletir o que existe hoje em home, ela é bem pequena, tá? Pós a escolha da proposta, o cliente ele pode enviar alguns documentos. Eh, são basicamente três documentos, dependendo do perfil dele. E se ele tiver um cônjuge, ele pode imputar o dado do cônjuge. Se esse cônjou por renda, acho que nem todos os casos que a gente pega o dado do cônjuge em produção. Eh, e aí feito e aí tem a hub. Feito isso, acabou. Tipo, não existe mais experiência hoje.

  
  

### **00:15:59**

  

**Ronaldo Dias:** Qualquer coisa que a gente colocasse a mais, seria um um extra em relação ao que existe hoje de experiência pro cliente, autosserviço. Então, majoritariamente, essa linha de baixo aqui, ela acaba sendo atividades de backoffice e orquestração de fluxo, porque tem atividades que em paralelo, atividades que você tem um controle de precedência, eh garantir que a gente feche todo o pacotinho para liberar o cliente para uma assinatura, né, ou para uma oferta final que ali aceitando ele vá para uma assinatura.

**Eduardo Costa:** Eh, no caso de Auto equity, a impressão que eu tive é que junto com a arquitetura nova, a gente quis mudar também a forma como o produto funciona, né? Então, a ideia era meio que fazer as duas coisas,

**Eduardo Maçan:** Sim. Yeah.

**Eduardo Costa:** evoluir arquitetura e ao mesmo tempo investir em alto serviço, tal. E a gente, pelo que eu percebi, né, que a gente teve problemas, né, então o a serviços agentes não funcionaram tão bem. Aí depois a gente teve que investir muito lá em portal de operações. No caso de home, a estratégia vai ser muito mais do ponto de vista de produto em visto em arquitetura ou já aproveitar e fazer mudanças no processo também.

  
  

### **00:17:16**

  

**Eduardo Costa:** Ah.

**Ronaldo Dias:** Eh, aqui tem discussões que a gente vai ter que ter,

**Aurelio Saraiva:** Угу.

**Ronaldo Dias:** tá? Tem tem pontos que são muito grosseiros e a gente vai ter que mudar porque tá não faz sentido levar um exatamente mais is de como tá hoje porque tá estranho. Exemplo aqui tem até por uma questão de esforço faz sentido. Eu tenho uma tarefa hoje que é receber laudo na etapa de vistoria. eu recebo o laudo do fornecedor e logo depois delo tem uma outra tarefa que é analisar laudo. que é a mesma pessoa que faz, provavelmente imediatamente depois de receber. Então não faz sentido levar exatamente esse modelo para decisões assistidas, só um só mudar de sistema, tirar do tarefo fitas e levar para um para decisões assistidas. Então, algumas coisas a gente vai mudar. Tem um outro lado que a gente talvez tenha liberdade. A BU no começo do ano paralisou antecipando a etapa de jurídico eh junto com etapas de risco imobiliário. E há uma opinião divergente aqui se isso foi positivo ou não.

  
  

### **00:18:26**

  

**Ronaldo Dias:** Eh, e aqui é uma discussão, tá mais paraa frente aqui no nosso roadmap, mas tá uma discussão de fluxo se a gente vai querer manter desse jeito ou se a gente vai deixar sequencial como era anteriormente. Então, acho que vão ter algumas discussões desse tipo, tá? Agora, minha leitura, a gente não deve ir 100% aos serviço, que nem foi o o foco inicial em home, em auto, porque em home não existe esse autoserviço, ele é bem mais complexo e a gente aprendeu com auto de que é mais fácil talvez nascer mais próximo com um backofice resolvendo problemas e depois

**Aurelio Saraiva:** B

**Ronaldo Dias:** evoluir pro outerviço do que o contrário, tá?

**Renato Filippelli:** É, eu acho que a estratégia que a gente tá seguindo aqui é de fato trazer paraa nova arquitetura, mas não evoluindo muito, lógico, como o Ronaldo trouxe, processos que faz sentido, né, que a gente entender que é não ganha fácil, a gente muda, mas deixar, por exemplo, operações assistidas fazer a maior parte do processo na nova arquitetura e depois a gente evoluindo esses cenários.

**Aurelio Saraiva:** É, não dá, não deve ter muita mudança brusca do de como o Rom opera aqui, né?

  
  

### **00:19:34**

  

**Aurelio Saraiva:** Tipo, a gente não vai focar aqui, olha, precisamos estar com agentes de A atendendo cliente, precisamos aqui est com alto serviço atendendo o cliente, né? Eh, não vai ser pré-requisito, né, pra gente avançar, né? Ou seja, a gente precisa pegar a estrutura e e trabalhar aqui. Se o time de AFET quiser trabalhar em paralelo com alguma coisa, eh, são bem-vindos, podem fazer, mas assim, não deveria não deveria eh ser um limitador para gente avançar com organização aqui, tá?

**Eduardo Maçan:** Então,

**Aurelio Saraiva:** Que isso que é um problema que rolou em alto, né? Ou seja, a gente ficou esperando um monte de coisa de afectory ali, né? E isso fez com que a gente não avançasse com tarefa de back por causa de uma promessa que a F i resolver.

**Eduardo Maçan:** É, a gente vai ter que lidar com isso, viu, Or? Porque assim, inclusive eles já estão montando um time de home para ir a factory lá. Eles até que vieram pedir head count pra gente, enfim. Eh, acho que não vai dar para mim escapar dessa discussão, mas a o nosso foco vai ser sim.

  
  

### **00:20:36**

  

**Eduardo Maçan:** replicar o que existe, eh, sem mudar demais o produto, que eu concordo com com Edu, foi uma das coisas que a gente percebeu lá atrás, que a gente se comprometeu em mudar coisas demais. M. né? Tipo, a gente eh resolveu os refluxos, aí a gente para resolver os refluxos, a gente teve que implementar os componentes de experiência e orquestração. Aqui a gente vai reaproveitar o máximo do que a gente conseguiu, mas sem tanta reescrita de jornada e de produto. Essa é a premissa que a gente vai levar.

**Aurelio Saraiva:** Mas assim, Marcel, eh, para mim assim, o que a gente falhou em alto, tá, foi que, eh, o time ficou parado, congelado, uma boa parte do tempo. Não vamos fazer tal tarefa no backoffice porque o time de A Factory ia resolver.

**Eduardo Maçan:** Ah, não. Pois é.

**Aurelio Saraiva:** Não vamos resolver o ponto de da eh da experiência do cliente porque o o

**Eduardo Maçan:** Não concordo.

**Aurelio Saraiva:** IFC ia resolver. Ou seja, né, o o time de modernização, ele ficou sempre numa volta ali assim de dependência com o time de afecto para fazer alguma coisa, sabe?

  
  

### **00:21:42**

  

**Aurelio Saraiva:** Eu acho que aqui a premissa é a premissa é vamos fazer o mínimo de jornada de al serviço, eh, foco no backoffice.

**Eduardo Maçan:** Perfeito.

**Aurelio Saraiva:** Se o time de A Factor quiser fazer alguma coisa em paralelo, vai fazer um paralelo. A gente aqui na parte de monização não deveria esperar, cara, nenhuma linha de código de A factor. Esse que é o ponto.

**Eduardo Maçan:** Não, não, boa.

**Aurelio Saraiva:** E esse apremo tem que estar bem bem alinhado,

**Eduardo Maçan:** Eh,

**Ronaldo Dias:** Eh

**Aurelio Saraiva:** porque é isso é que atrasou,

**Eduardo Maçan:** a Sim,

**Aurelio Saraiva:** atrasou alto, tá?

**Eduardo Maçan:** eu eu acho assim, a conversão só começou a crescer depois que a gente teve foco na na no backoffice, né, no portal de operações.

**Aurelio Saraiva:** Sim.

**Eduardo Maçan:** Mas isso eu, só para deixar claro, eu quando falo assim que a gente ficou esperando o time, não sei o quê, isso foi uma questão eh de estratégia da Creditas que a gente meio que como time acabou compliance, não foi uma escolha do time, né? A gente sabia que isso ia eventualmente ser um um uma atraso,

  
  

### **00:22:37**

  

**Ronaldo Dias:** um problema, né?

**Eduardo Maçan:** um problema.

**Ronaldo Dias:** Tanto que foi a gente que defendeu veementemente que precisava de beofs, que precisava de ficha,

**Eduardo Maçan:** É,

**Ronaldo Dias:** que

**Eduardo Maçan:** o time chegou chegou um momento que eu cheguei pro Ricardo lá atrás e perguntei: "Ricardo, eu preciso manter então o time de de cor de de perder,

**Ronaldo Dias:** seja Jeitos.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** porque eles já construíram os componentes básicos que a gente precisava. Ele até falou: "Não, pelo contrário, eu acho que a gente vai precisar de muito mais CJ toos, mas demorou para pro pro grupo inteiro, para pra empresa como um todo falar: "Não, a nossa estratégia independente da gente ter que jogar fora, porque se lá os eventualmente os agentes vão fazer tudo e a gente vai ficar com um monte de código que a gente fez ali sem uso, ah, a gente precisa desse código para ir pra produção." A gente poderia ter chegado essa conclusão pelo menos um trimestre antes e tá muito melhor agora. Então aqui a gente já parte em home com essa conclusão tomada e essa é uma premissa que a gente tem que reforçar com o Ricardo nessa nessa reunião também.

  
  

### **00:23:34**

  

**Aurelio Saraiva:** Sim. Eh, eu acho que assim, isso tem que ser bem bem reforçado, tá? Porque assim, por mais que a gente eh o como o grupo demorou para tomar decisão, uma vez que a gente tomou a decisão, a gente também o time também demorou para agir, tá?

**Eduardo Maçan:** Hum.

**Aurelio Saraiva:** Ou seja, o time também ficou parado ali, sabe? Oh. onde a gente dava um direcionamento, aí chegava o o Fábio e o Lucas, né, lá, eh, e falava alguma coisa, ah, nós precisamos de a serviço de A aqui, né? E aí, por exemplo, o time começava, não, então precisamos ter a gente de A aqui, sabe? Ou seja, eh, entrou num conflito entre o que os VP tava, o que o VP tava falando, que era só uma ideia, ele não mandou fazer, sabe? Fábio não mandou fazer para tudo e vamos fazer aos serviço. E aqui eh e o que o time tinha receber de orientação nossa, né, de do que deveria trabalhar, sabe? A mesma coisa vai acontecer aqui,

**Eduardo Maçan:** M.

**Aurelio Saraiva:** sabe? Se esse é o nosso direcionamento, acho que a gente tem que defender esse nosso não adianta vir a Rebeca, vamos supor, tá?

  
  

### **00:24:32**

  

**Aurelio Saraiva:** E falar: "Não, eu quero que esse negócio seja eh o agente de a aqui atuando, cara. A gente tem que deferir. Fala com a com o time de afector. A gente vai seguir com o backoffice, sabe? Então, eh, porque senão fica essa dualidade aí assim, cara, quem quem que quem que tá liderando o projeto? Quem tá liderando o projeto não é negócio, é engenharia. Então, quem dá a palavra final do da das coisas aqui do que deveria ser batizado, no caso, é engenharia, né, com input de negócio, claro, mas assim, no final do dia é engenharia. E isso gerou bastante conflito, tá, em alto ali, na, eh, quando a gente decidiu avançar e a gente não conseguiu avançar, tá? conflitos de lideranças. Só paraa gente deixar bem claro aqui, tá?

**Eduardo Maçan:** É perfeito.

**Aurelio Saraiva:** pra gente ali.

**Eduardo Maçan:** De onde eu acho que vai vir alguma eh que os agentes vão atuar em paralelo, mas a dificuldade na na esteira antiga de saber exatamente em que ponto uma jornada tá de um cliente específico.

  
  

### **00:25:28**

  

**Eduardo Maçan:** Eu acho que isso melhorou bastante, né, Ronaldo, depois pelo que eu ouvi falar, mas ainda é uma coisa que as informações ainda estão distribuídas, seja no Camunda,

**Ronaldo Dias:** M.

**Eduardo Maçan:** seja no core, seja não sei o quê. É um pouco parecido com o que tinha de autoe equity também, né? E a pressão vai vir assim, ah, legal, a gente tá centralizando, a gente tá com uma API mais decente, com as informações mais completinhas, no mesmo lugar, obviamente faria muito mais sentido plugar na naqueter nova, mas eh eu concordo com você, a gente tem que deixar claro que isso não vai ser a viabilizar a IA Factory na arquitetura nova não vai ser prioridade desse grupo, pelo menos não nos primeiros, sei lá, 3 meses ou se meses.

**Ronaldo Dias:** Boa.

**Aurelio Saraiva:** Okay.

**Ronaldo Dias:** O que eu acho também que é válido, acho que aqui são leituras, tá? Minha opinião, pelo menos eu não colocaria a Ifactor cascata com a gente. Eh, porque acho que eles, um outro ponto, eles chegar, a gente tava nessa promessa da IA vai resolver em alto e a Ifactor chegou tarde na minha leitura, ela começou a olhar para nova nova esteira já mais tarde.

  
  

### **00:26:37**

  

**Ronaldo Dias:** Eh, quando a gente já tava já muita coisa avançada. Eh, e no fim do dia virou um processo cascato. Eu acho que a gente pode focar, o foco do nosso time é garantir que a esteira como ela é hoje, beof mais funcione, mas nada impede daí a factors começar antes e já ir desenvolvendo. Mas aí cada um com a sua frente.

**Aurelio Saraiva:** Concordo.

**Ronaldo Dias:** Nosso foco vai ser garantir que a esteira funcione, que o backofice atenda todos os cenários, até porque a gente sabe que a IA não vai resolver tudo, mas acho que não seria ruim postergar o início da IA. Acho que a Itaquanto antes ela começa, ela é melhor.

**Aurelio Saraiva:** Concordo. Tom, tô aliado. Eu acho que assim, cada time com seu foco, sabe?

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** Yes.

**Eduardo Costa:** E uma dúvida rápida, eh, você acha que vai ter, vocês acham que vai ter muito esforço para Primeiro, hoje ainda tem muita, muito processo de business processa na esteira de home e se sim, vocês acham que vai ser um esforço grande de converter isso para arquitetura?

  
  

### **00:27:46**

  

**Ronaldo Dias:** um pouco, tá? Tem bastante coisa.

**Eduardo Costa:** Угуm.

**Ronaldo Dias:** Eh, o principal ponto é que geralmente essas automações de business processas cobriam ineficiências da esteira, tá? Então, sei lá, imagina, exemplo prático aqui, tá? Eh, fim da esteira de home é todo controlado no Pipefy, então a pessoa marcava no Pipef que ela, o cliente assinou o contrato, só que a gente precisava dessa informação sendo refletida no MDO. Aí tinha um script lá no make que via o Pipef que marcou que o cliente, aquele cliente foi assinado, ele atualizava o homecore com essa informação. Então, eh isso isso era foi necessário porque a gente tinha a informação sendo necessárias em dois em dois lugares, né? né? A orquestração do fluxo tava sendo feita nessa etapa no Pipefi, era natural dees preencherem lá, só que pro pra integração com service, para outros controles, a gente precisava de se dado no homecore mais sistemicamente. Então BP foi lá e criou uma automação paraa operação ter que fazer isso duas vezes. Então tem muito desse tipo de coisa que surge por ineficiências do sistema.

  
  

### **00:28:55**

  

**Ronaldo Dias:** Eh, eu acredito que naturalmente a gente deve matar uma parte importante delas, tá? Uma outra parte que é complexa, mas que a gente vai ter que resolver com parte da arquitetura é carterização. Carterização é super complexo. A gente tem vários times em home. Eh, e hoje toda essa distribuição de leaders é feita por automações de IBP. Eh, só que aí a gente vai agora na solução, que é a mesma solução de carterização que a gente tá usando para alta, usando azorro, usando a a estrutura que a gente já tem plataformizada. Então, meio que essa a gente elimina já tendo alguma base, só que pode ter algumas outras coisas que a gente vai ter queimpar ali que faz alguma magia, alguma coisa que a gente talvez tenha dificuldade. O lado importante é que aparentemente já temos bem mapeado todos esses processos. se tem algum escondido aí. Eh, é um é vai ser um desafio,

**Eduardo Maçan:** M.

**Ronaldo Dias:** mas eh em teoria do do que tá na conta de BP ali tá bem catalogado. O que existe hoje é bastante coisa, mas tá catalogado.

  
  

### **00:29:57**

  

**Ronaldo Dias:** Isso simplifica.

**Eduardo Costa:** О.

**Ronaldo Dias:** Eh, boa. Aí, acho que aqui, ponto importante, tá? A, o foco dessa primeira entrega que a gente vai ter aqui na nova arquitetura é reduzir o tempo entre o lead ser criado e a gente entregar uma oferta para o cliente. Hoje isso aqui leva vários minutos em home. Eh, e a ideia é que a gente por eficiência ler coisas coisas do legado que roda um pouco paralelismo em alguns processos. A ideia é que a gente consiga reduzir isso aqui para um tempo que o cliente seja capaz de esperar em tela, tá? Acho que essa seria a entrega de valor que a gente conseguiria antecipar paraa BU, eh, para justificar esse esforço adicional da gente ter uma um overhead aqui de integração da esteira nova com a esteira antiga, além do do que seria o fall que a gente fez para para autoecot ali, né? Nesse caso,

**Aurelio Saraiva:** Ja.

**Ronaldo Dias:** a gente tá devolvendo para cá com sincronismo. E por que só essa etapa e não as demais?

  
  

### **00:31:06**

  

**Ronaldo Dias:** Só para reforçar para todo mundo também. Nessa etapa aqui, eh, a gente utiliza só dados que foram de leitador, que é o mesmo dado que chegou aqui para PQ, não tem nenhum preenchimento pós leitad de dados. Eh, então o nível de sincronismo de dados que eu tenho é pequeno. É basicamente eu falar que o cliente, eu aprovei ele em crédito e eh essa foi a condição e e foi aprovada para ele. Então, não tem muito, isso fica na linha do tempo, não tem muito eh mais dado aqui em relação a isso. Eh, daqui pra frente aqui a gente já começa a ter captura de documento, preenchimento de dados e aí começa a ficar muito mais complexo sincronizar a informação da esteira nova que tá lá em person asset l application documents com homece com os outros sistemas que são do legado. Então a escolha de vir até aqui foi justamente por isso. Aqui eu tenho menos informação que eu preciso devolver para cá pro lead poder seguir. Quanto mais o avanço, maior o número de informações.

  
  

### **00:32:12**

  

**Ronaldo Dias:** E aí a gente entra numa seara complicada que muito provavelmente a gente não sairia do outro lado, tá? Então por isso esse foi o tradeof de só até essa etapa e não seguir.

**Eduardo Costa:** Ronaldo,

**Ronaldo Dias:** E aí é um pouco que tá prós e contras,

**Eduardo Costa:** agora esperando esperando que agora se tem uma ótima visão aí sobre a

**Ronaldo Dias:** tá?

**Eduardo Costa:** esteira de autoequity, eh, dá para afirmar que a esteira de home ela é muito mais complexa ou não necessariamente?

**Ronaldo Dias:** É bem mais, é bem mais. É bem mais. tem muito mais, áreas envolvidas, eh muito mais atividades para você chegar no contrato. Exato.

**Eduardo Costa:** muita análise manual que não vai ter como automatizar essas coisas,

**Ronaldo Dias:** Exato.

**Eduardo Costa:** né?

**Ronaldo Dias:** Eh, eu ten um conjunto muito grande de documentos que precisam ser levantados. Alguns documentos o cliente fornece são poucos. Eh, a grande maioria a gente pega de birô ou ou manualmente até tem tem áreas que a pessoa vai lá no site da prefeitura e pega um documento, pega uma certidão.

  
  

### **00:33:12**

  

**Ronaldo Dias:** Então é é bem mais complexo.

**Eduardo Costa:** E e eu tenho um receio grande que assim em alto a gente começou a testar estira nova. Ah, não deu certo, vamos descartar esse lead em home, né? O volume de leads é menor porque o eh o o tick maior.

**Eduardo Maçan:** Demora Nice.

**Eduardo Costa:** Então perder um leído.

**Ronaldo Dias:** É, entram entram 2000,

**Eduardo Costa:** Grande. Cing.

**Ronaldo Dias:** 2500 leads dia. Então perder um lead é dolorido. Tudo bem. E a conversão naturalmente é baixa, ela é menos de 1%. Eh, acho que hoje ela tá, ela já foi mais de 1%, um pouquinho mais de 1%, hoje ela tá em 60, 70%, alguma coisa assim. A, a OL trouxe essa informação atualizada em uma reunião anterior ali, eu não lembro de cabeça. E aqui é o ponto de dor, tá? A, nesse início aqui, eh, como eu comentei, é relativamente tranquilo voltar o cliente pro início e ele seguir. Quanto mais a gente avança, mais doloroso fica esse processo de eu descartar uma LU application e iniciar o processo aqui no começo.

  
  

### **00:34:16**

  

**Ronaldo Dias:** Eh, AB faz, faz. Às vezes tem casos que deu algum problema, o pessoal vai lá no MDO, cadastra L de novo e vai com ele desde o início. Mas é bem esporádico e é e é trabalhoso porque você tem que refazer algumas atividades ainda que meio que de forma só sistêmica para coisa seguir, né? Eles completam mais por formalidade ali algumas atividades por poder seguir, mas é é é mais doloroso do que em alta. Muito provavelmente se a gente der um fall e informalização de home, que é a última etapa antes da emissão do contrato e devolver o cliente pro começo, eu acho pouquíssimo provável que esse cliente feche. Em autoec, a gente tem um volume de clientes fechando ainda no fallou porque a gente não deu o e-mail divergente, a gente ainda não consegue editar o e-mail, ele cai para esteira antiga e ele consegue fechar ainda. Eu

**Eduardo Costa:** Outra dúvida, mais uma perspectiva. Você que atuou mais nas duas BU, você acha que a BU de home ela é mais conservadora do que a de alto?

  
  

### **00:35:23**

  

**Eduardo Costa:** Isso pode ajudar nessa estratégia de não vamos mudar muita coisa, tantas ideias novas ou não? Home também tem muitas ideias e talvez até o que reforçou o BP ter avançado muito ao longo do tempo. M.

**Ronaldo Dias:** acho que tem bastante ideias também e eu acho que a gente pode sentir uma dor, principalmente no fim da esteira, eh, que isso já era é meio recorrente com o volume de Rom, ele se concentra muito mais No início,

**Aurelio Saraiva:** Yeah.

**Ronaldo Dias:** o início da esteira sempre foi quem teve atenção e foi quem avançou sistemicamente. Fim da esteira é controlado no Pipefi, planilha, é do jeito que dá. E sempre que surgia um frio de esperança de que alguma que o asfalto fosse chegar de alguma forma ali, a galera começava a pedir mundos e fundos pela oportunidade única de ter sistema, de ser priorizado, de ter atividades sendo feitas para eles. Então, acho que esse fim de esteira aqui a gente vai ter que ter um trabalho grande de alinhamento de expectativa, porque não vai dar para exatamenteis, porque muita coisa aqui é pipef sheets.

  
  

### **00:36:29**

  

**Ronaldo Dias:** Então aqui a gente vai ter mudanças maiores quando a gente chegar, eh, que é etapa de formalização e liberação e tudo mais. Eh, mas também não vai dar paraa gente também querer resolver todos os problemas do mundo com uma entrega inicial. É um pouco de discussão que a gente teve também com crédito em alto. Eh, eles criam 100 ideias, 100 coisas que até fazem sentido, só que eles não têm hoje. E aí a gente teve que alinhar na expectativa do, ó, eh, isso aí. por hora não vai dar para priorizar. Eh, eles choraram um pouco. Se você pegar em algumas reuniões ali de creches que você não participa desse fórum, eles dão umas alfinetadinhas do tipo, ah, a gente vai demorar um pouco mais porque não tem tal coisa. Mas aí se você questiona se eles demoram hoje porque hoje não tem aquela feature, eh, eles vão falar que, ah, hoje demora também porque não tem essa feiture. Então, eh, eles estão dão, eles sempre tão tentando dar uma empurradinha em dores que eles têm, que são válidas.

  
  

### **00:37:28**

  

**Ronaldo Dias:** mas que talvez a gente não vai resolver todos os problemas do mundo numa atacada só, tá? Então vai acontecer também, a gente vai ter que ter um trabalho importante aqui, camada de liderança, principalmente produto e design para alinhar a expectativa, blindar um pouco para controlar o que que é realmente necessário do que é desejável. Ô turma, eu acho que eu já estouramos box.

**Eduardo Maçan:** É, é,

**Ronaldo Dias:** Não sei se vocês têm mais pontos.

**Eduardo Maçan:** mas eu eu remarquei o papo que eu tinha aqui na sequência. Acho que esse aqui tava mais importante.

**Ronaldo Dias:** Boa então,

**Eduardo Maçan:** Eu ainda tenho mais 15 minutos aqui.

**Eduardo Costa:** Uma dúvida.

**Ronaldo Dias:** fechou.

**Eduardo Costa:** Qual que seria a expectativa até o fim do quarter aí? Seria os dois próximos meses? Vocês têm alguma ideia já?

**Ronaldo Dias:** Tá.

**Eduardo Costa:** Ou é? Vamos fazer e vamos ver.

**Ronaldo Dias:** Eu acho,

**Eduardo Costa:** Vamos.

**Ronaldo Dias:** é importante termos um lavo,

**Eduardo Costa:** Yeah.

**Ronaldo Dias:** tá? Eh, eu ainda não tenho delimitado na minha cabeça até onde a gente consegue ir.

  
  

### **00:38:30**

  

**Ronaldo Dias:** O time tá novo ainda, não. Entender, tipo, tem a performance deles, o quanto que é a vazão. Eh,

**Eduardo Maçan:** Mas com, mas a gente é importante a gente ter um uma estimativa inicial no mínimo,

**Ronaldo Dias:** é,

**Eduardo Maçan:** que a gente já avançou,

**Ronaldo Dias:** pô.

**Eduardo Maçan:** já olhou e tal, a gente não consegue ter uma esse primeiro chute.

**Ronaldo Dias:** Posso me comprometer a ser com esse exercício com o time e antes do papo de terça e mando para vocês depois ali, tá?

**Eduardo Maçan:** É porque mesmo que a gente aqui,

**Ronaldo Dias:** por hora.

**Eduardo Maçan:** ó, esse daqui é o primeiro ballk. Eh, a gente teve muito pouco tempo, a gente tem muita coisa para olhar, para estimar e a gente só vai ter uma noção de velocidade a hora que a gente botar a mão na massa para valer. Porém, dados esses parâmetros, isso daqui é o que a gente tá enxergando como primeiro estimativo. A gente coloca dessa maneira.

**Ronaldo Dias:** Boa. Eh, um que eu colocaria como uma garantia beta pessoal é essa primeira relase a gente conseguir fazer, tá?

  
  

### **00:39:25**

  

**Ronaldo Dias:** Mas ela é uma parte pequena da esteira, então eu gostaria da gente tentar avançar mais. Eh, agora o quanto eu preciso debruçar com time ali, entender melhor, tá?

**Eduardo Maçan:** Bom, eu acho que a gente já tem uma e essa é aquela parte que já entrega algum valor para pra BU, né?

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** Então acho que é e se essa é uma parte pequena e a gente sabe que isso é uma coisa que a gente vai entregar dentro do do quê? Já é uma boa mensagem pra gente inicial pra gente passar. E aí a gente vai ver até o a gente ainda tá estimando até onde se é que a gente consegue ir muito além dentro da jornada, do restante da jornada. Isso é uma, já é uma boa mensagem que seria suficiente para para essa primeira conversa com da terça-feira, mas se a gente tiver algo melhor, mais preciso do que isso, mais completo,

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** sei lá,

**Ronaldo Dias:** Não,

**Aurelio Saraiva:** você acha que a gente

**Eduardo Maçan:** um PMG da da das da de cada uma dessas jornadas ali,

  
  

### **00:40:23**

  

**Ronaldo Dias:** é que tem discover ainda rolando dessas partes aqui,

**Eduardo Maçan:** sabe?

**Ronaldo Dias:** né?

**Eduardo Maçan:** Tá beleza?

**Ronaldo Dias:** Aí a gente não tá totalmente definido do que como vai ser.

**Aurelio Saraiva:** é, mas a análise de crédito, você acha que a gente consegue fechar em Q4 ou a gente tá falando para Q1?

**Ronaldo Dias:** Não, eu tô tentando mirar que é quatro. Eu acho que a gente colocou, trazendo baseline de de alta, a gente fez o perfil ouro inteiro,

**Aurelio Saraiva:** Aham.

**Ronaldo Dias:** que inclui análise de crédito em dois meses.

**Aurelio Saraiva:** Aham.

**Ronaldo Dias:** Então eu eu vou apertar a galera ali para ver se a gente consegue. Eu entendo que análise de créditor é mais complexa,

**Aurelio Saraiva:** Tá,

**Ronaldo Dias:** mas eu gostaria de sair com esse output.

**Aurelio Saraiva:** tá legal.

**Renato Filippelli:** É,

**Aurelio Saraiva:** Não,

**Renato Filippelli:** o o mais dependente é motores nesse caso,

**Aurelio Saraiva:** eu acho que faz sentido também.

**Renato Filippelli:** né? Assim,

**Ronaldo Dias:** É.

**Renato Filippelli:** tem bastante conflito com risco motores. Acho que não é só no o time de fato, né?

  
  

### **00:41:08**

  

**Aurelio Saraiva:** Quem que vai ficar dedicado de motores paraa frente de home? Já sabemos.

**Ronaldo Dias:** Já é o fugi o nome dele.

**Aurelio Saraiva:** O Vit Não.

**Ronaldo Dias:** Cabeludo.

**Eduardo Costa:** três pessoas. Eh, tem o Fernando, tem o Henrique e o Silvio,

**Ronaldo Dias:** Silvio. Silvio,

**Eduardo Costa:** porque tinha um quarto que saiu,

**Aurelio Saraiva:** Oh.

**Eduardo Costa:** acho que há uma duas semanas.

**Ronaldo Dias:** é, o Silvio tá dedicado pra gente.

**Eduardo Costa:** E aí, aproveitando esse gancho, a ideia é aproveitar e fazer melhorias nas políticas no

**Aurelio Saraiva:** Ja.

**Eduardo Costa:** crivol ou não muitas, porque isso aumenta bastante a complexidade,

**Ronaldo Dias:** Eh,

**Eduardo Costa:** né? M.

**Ronaldo Dias:** eu aqui a ideia não seria mudar tanta coisa, tá? Seria mais ou menos como Hoje a diferença é a forma como os dados são chegam lá. Eh, a gente já iria naquela linha de trabalhar com os drivers.

**Eduardo Costa:** É, e aí eu acho que vai surgir vários ajustes, porque tem muito desses drivers novos de low application, de persones não consideraram cenários que existem em home, como os casos de múltiplos participantes,

  
  

### **00:42:11**

  

**Ronaldo Dias:** Exato.

**Eduardo Costa:** por exemplo.

**Ronaldo Dias:** Exato. Então aqui o lado bom é que a gente tem para boa parte do público um participante só. porque os próximos participantes no geral são adicionados depois. Eh, e aí a gente pode delimitando o escopo, tá? Então, pode ser que, sei lá, ah, se é uma se é uma uma proposta com participante só, talvez a gente já consiga passar por aqui, eh, com múltiplos participantes, talvez a gente tenha que dar fallback, aí a gente pode avaliar um corte de entrega de valor, mas eu eu gostaria de de tentar alcançar isso aqui, tá? minha meta pessoal se baseado no baseline de alto que a gente alto a gente conseguiu, tá? Pode ser que eu esteja dando tiro no pé aqui, mas em alta a gente conseguiu fazer bem mais.

**Aurelio Saraiva:** Não concordo. Se a gente não consegue entregar isso aí em Q4, aí significa que as outras quatro,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** três, quatro etapas que estão faltando ali, a gente vai levar o quê? 1 ano e meio.

  
  

### **00:43:18**

  

**Ronaldo Dias:** é, então temos que, tudo bem que aqui tem uma complexidade inicial de putz estruturar a asset, eh,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** garantir que, sei lá,

**Aurelio Saraiva:** mas eh mas mas home,

**Ronaldo Dias:** mesmo assim é

**Aurelio Saraiva:** cara, quando começamos uma aula, um monte de coisa não tava nem estruturado,

**Ronaldo Dias:** exato.

**Aurelio Saraiva:** não tinha tinha nem não tinha nem o orquestrador funcionando,

**Eduardo Maçan:** Pois é.

**Ronaldo Dias:** Então a gente provisionou tudo e saiu.

**Aurelio Saraiva:** sabe?

**Ronaldo Dias:** Foi um pouco loucura, um pouco no desejo, saiu muita coisa em pouco tempo, uma história funcional completa. A gente tá falando aqui de, sei lá, quatro steps e alguns vai, por exemplo, bassen a gente já tem implementado, não tem porque o bassen de de home ser diferente do de alta.

**Eduardo Costa:** Aproveitando que o Aurélio falou, orquestrador, eh, a minha visão é que hoje a gente tá usando uma ferramenta que é o Tempro, que ela é muito poderosa e que talvez o que a gente desenvolveu até agora me parece que é tipo uma pequena parcela da capacidade do que a gente poderia ter no orquestrador.

  
  

### **00:44:18**

  

**Eduardo Costa:** Eh, vocês acham que vai ser necessário evoluir o orquestrador para a esteira de home, dado que é uma esteira maior? Eh, não sei se pode mudar muito, mas eh eu sei que hoje tem algumas limitações que a gente contorna de algumas formas, mas não sei se isso faz parte do plano assim de identificar identificar que precisa melhorar também o orquestrador novo. Ah.

**Ronaldo Dias:** Eh, não sei se o Aurélio quer trazer a visão dele ali. Acho que de dor, o que eu vejo mais que talvez seja Importante a gente ter um olhar

**Renato Filippelli:** Yeah.

**Ronaldo Dias:** aqui, tem relação com as versões do fluxo. Então, hoje a gente tem um uma solução ali de quando a gente atualiza uma versão do fluxo em alto, eh, que para home, por uma pelo cliente ficar muito mais tempo na jornada, a gente tem que passar a se preocupar com retrocompatibilidade ou com migração, diversão de um fluxo pro outro. é um problema que a gente vai ter que ver como resolve que ele é mais latente em home do que em alto.

  
  

### **00:45:22**

  

**Ronaldo Dias:** Eh, agora outros aspectos aí não sei se o tem uma visão mais ampla.

**Aurelio Saraiva:** M.

**Eduardo Maçan:** É, mas aí, mas aí eu acho que eh o ponto do Eduard foi sobre put, tem muita coisa no orquestrador e a gente tá usando só uma parcela do que ele oferece, né? Eu não sei, acho que eu acho que a gente tem que pesar o quanto a gente se casa definitivamente com

**Ronaldo Dias:** ferramenta

**Eduardo Maçan:** o com o tempor e tipo a gente faz desenhar todo o nosso funcionamento ao redor do tempor como tava acontecendo com Camunda. Eh, por outro lado, a gente também fez aquele estratégia no Camunda de tentar isolar ele e ficou até mais complicado lá com o, como é que chama mesmo?

**Ronaldo Dias:** o Journey. M.

**Eduardo Maçan:** Journey. Enfim, eu acho que tem tem uma uma coisa que a gente tem que equilibrar ali. Eu seguiria minimalista, a menos que a gente ache alguma feature que, nossa, vai muito facilitar o nosso caminho aqui nesse momento. Mas eu eu tentaria não enraizar demais o orquestrador na nossa implementação, pelo menos por enquanto.

  
  

### **00:46:21**

  

**Eduardo Maçan:** Вот.

**Aurelio Saraiva:** É, eu i nessa linha também, tá? É, cara, o o temporal eu consigo fazer retri tarefas automaticamente. A gente tá usando isso? Não, a gente não tá usando porque senão eu basicamente eu tô substituindo o SKS que a gente tem, né, por pelo temporal, né? Então algumas coisas a gente tem que ponderar para saber o nível de de acopulamento que a gente vai querer ter, tá? Mas eh tem coisas mais avançadas no temporal que a gente não tá usando, que poderia estar sendo usada, tá? Por exemplo, que talvez faça sentido aqui em home, então a gente tem que explorar ali com o Marcelinho, que é eh alta, a gente fez um único workflow para alta inteira, sabe? Eh, só que o temporal suporta vários pequenos workflow igual camunda. Então assim, se eu tenho um workflow de documento e laudo, ele poderia ser um workflow separado. Eu tenho o documento de prélaude jurídico, podia ser o outro workflow, e eles se conversam entre si,

**Eduardo Maçan:** É,

**Aurelio Saraiva:** sabe?

**Eduardo Maçan:** e isso até

  
  

### **00:47:25**

  

**Aurelio Saraiva:** Então assim, isso dá para dá dá para explorar outras formas de como organizar os workflow internos para resolver o problema que você citou aí, Ronaldo,

**Eduardo Maçan:** exato.

**Aurelio Saraiva:** de ter que atualizar eh alterações, sabe? Eu vou reduzir impacto, tá? E para esse ponto aí do do reduzir impacto aí, tá? Eu tenho contato com o português aqui na aqui na Espanha, tá?

**Renato Filippelli:** Yeah.

**Aurelio Saraiva:** Eh E ele implementou o temporal IO dentro do Miro, tá? Inclusive agora nesse momento ele tá trabalhando no Slack, implantando o temporal IO também no Slack. Olha lá, eh, eu já tinha comentado com ele essa parte de de versionamento de flow, de fluxo, tudo mais. Ele tem uma série, uma boa experiência. Eu acho que dá para marcar um call aí,

**Ronaldo Dias:** Legal.

**Aurelio Saraiva:** talvez eh trazer eh um pouco da experiência dele aí com

**Eduardo Maçan:** Bacana. Yeah.

**Aurelio Saraiva:** essa alterações de workflow, tá? E como é que ele lidou, tá? Ele falou que essa é a pior parte do temporal IO eh, lidar com isso, mas tem algumas estratégias para reduzir impacto, né, segundo ele, né?

  
  

### **00:48:27**

  

**Aurelio Saraiva:** Então, dá pra gente talvez criar um canal de conversa aí para passar uma experiência, né?

**Ronaldo Dias:** Boa. E talvez o caminho dos subwork flows foi pelo camunda. Esse foi a solução que a gente teve para mitigar isso perfeito. que quando você tem vaiundo é subfluxos, né? Você tem subfluxos, você altera um subfluxo, eh, o fluxo principal ele sempre vai pro latest. Então, você não precisa ficar se preocupando em ficar atualizando sempre, só você só precisam fazer migrações mais robustas se você tem uma quebra muito grande ou se você mudou o fluxo principal, que é quem orquestra os demais. Mas acho que é bacana. Acho que se o Marcelinho tem um canal próximo com o pessoal da Tempor, eles ach estão até marcando um papo pros próximos dias ali. Eh, mas acho que uma experiência também de quem já tá aplicando e já sofreu um pouco, que não é o vendor, né? Eh, pode ser bacana também,

**Aurelio Saraiva:** Uhum.

**Ronaldo Dias:** tá?

**Aurelio Saraiva:** É, is são projetos grande, cara. São complexos,

  
  

### **00:49:27**

  

**Ronaldo Dias:** É,

**Aurelio Saraiva:** né? Por exemplo, cara, Miro,

**Ronaldo Dias:** sim.

**Aurelio Saraiva:** Miro é um projeto complexo inteiro ali assim. E o Slack, cara, não são dois projetos simples,

**Ronaldo Dias:** Não é,

**Aurelio Saraiva:** né?

**Ronaldo Dias:** não é. O nosso é pequenininho perto desses.

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** Hoje a gente separou os times um pouco mais na visão compartilhada das responsabilidades. Então, o pessoal de orquestration tá vendo auto e várias coisas, né? Vocês não entendem que a gente deve voltar na estrutura de focar ali no no tempo a pelo menos uma pessoa dedicada nessas evoluções, porque a gente acaba indo muito no como é hoje e acaba não investindo muito no como a solução ideal. Eu sinto essa falta, tipo, a gente ter tempo para olhar como é uma solução ideal do Tempor versus o que já tem implementado hoje ou como a gente iria implementar. Que que eu quero dizer? Hoje tem um time só fazendo várias coisas ali de orchestration, né? Tudo bem que ali tem responsabilidade eh do do orquestration, do orquestrator e do temporal, mas a gente eu entendo que a gente não tá dando o foco como deveria na evolução, né, de longo prazo.

  
  

### **00:50:33**

  

**Ronaldo Dias:** É o o agora tá no auto equity, não. no no talvez nessas nessas evoluções do orquestrador, né?

**Renato Filippelli:** É que eu digo assim, vai surgir alguma coisa, vai priorizar quem gritar mais e sempre vai ser menos o a nossa dor de evolução técnica de de

**Ronaldo Dias:** So sobre demanda.

**Renato Filippelli:** orquestrador de fato, né?

**Ronaldo Dias:** É, aqui talvez seja um desafio estrutura para esse ano. Acho que a gente,

**Eduardo Maçan:** É,

**Ronaldo Dias:** o foco vai tá a autoecut, mas talvez seja um desafio de estrutura de como a gente se organiza pro ano que vem. Não sei o leitura do do maçã.

**Eduardo Maçan:** é, eu imagino que assim, eh, a gente tem alguns a, eu acho que a gente vai ter bem mais dinamismo, então a gente vai formar times alinhados a a desafios específicos de negócio pro ano que vem, imagino, tá? A gente não tem isso, essa é a minha minha leitura.

**Aurelio Saraiva:** У.

**Eduardo Maçan:** E a gente vai ter alguns times que alguns domínios que vão precisar de um time fixo, né? Eu acho que o orquestrador e LAP é um core duro ali que a gente vai precisar ter sempre alguém olhando e evoluindo.

  
  

### **00:51:34**

  

**Eduardo Maçan:** Eh, assim, eh, e priorizando, né, eh, a a evolução. Acho que é esse, esse time que a gente tem hoje de orquestration para mim é um dos times que continua do jeito que é em em 2027, mas ele vai efetivamente ser um time de plataforma mesmo, né? Talvez tenha até mais contextos do que só o orquestrador e Lep. tem um time core ali de sabe,

**Ronaldo Dias:** abraça mais coisas, né?

**Eduardo Maçan:** mas eu não sei ainda. Isso é uma discussão que a gente, na verdade, daqui a pouco a gente começa a trocar aí figurinha sobre isso. Então a gente não tem uma uma definição ainda.

**Aurelio Saraiva:** É, me parece que ele poderia ficar responsável pelos componentes cor, né, que são os componentes básicos,

**Eduardo Maçan:** É exato.

**Aurelio Saraiva:** né, em si, né, que é Asset, law application document, inclusive, tá? E Workst 3, né,

**Eduardo Maçan:** Uhum.

**Aurelio Saraiva:** que são que são os componentes fundamentais que a gente tem hoje, né? E eles não recebem tanta demanda assim, sabe, para dizer que p\*\*\*, precisamos de um time dedicado para para eles.

  
  

### **00:52:35**

  

**Eduardo Maçan:** para cada um deles,

**Aurelio Saraiva:** Eles é,

**Eduardo Maçan:** né?

**Aurelio Saraiva:** então assim, o que mais tem recebendo de demanda hoje é Long Application de Orquest 3 pela demanda de imigração, mas os outros componentes não têm eh criado tantas features no como a gente imagina, né? E são estáveis.

**Eduardo Maçan:** Talvez um time dedicado ali olhando para para pra evolução desse core seja suficiente e nem tão grande assim, né? Nem precisa ter quanta gente.

**Ronaldo Dias:** Fechamos.

**Eduardo Maçan:** Bom, mas é isso, gente. Agora eu vou ter que ir mesmo. Valeu. Vamos, vamos. Fechamos. Nós vamos tentar então pegar esse esse release 2.1 ali que inclui a ou 1.1, Não lembro que inclui a PQ, colocar ali, depois montar o racional dessa. Dois slidezinhos só para guiar a discussão e depois a gente

**Ronaldo Dias:** Provavelmente talvez teria que ter um próximo rel, na verdade que, em minha opinião, né, deveria abraçar essa parte aqui também, né?

**Eduardo Maçan:** tá Ah, tudo bem.

**Ronaldo Dias:** Eh,

**Eduardo Maçan:** Mas

**Ronaldo Dias:** porque a gente optou por um recorte inicial não mexer aqui, mas eh put aqui tá no arame também, né? Em algum momento a gente deveria ter um olhar, né?

**Eduardo Maçan:** ah, beleza. Mas a gente po coloca isso como futuro, né? Tipo, o que a gente tá fazendo,

**Renato Filippelli:** hora.

**Eduardo Maçan:** que a gente já tem mais clareza e o que a gente tem uma vaga noção a gente coloca ali com asterisco. Beleza?

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** Então, valeu, Ronaldo.

**Ronaldo Dias:** Valeu, gente.

**Renato Filippelli:** Valeu,

  
  

### **A transcrição foi encerrada após 00:54:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr