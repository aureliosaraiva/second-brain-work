# **ð Observações**  

 jul. 21, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA3MjFUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?usp=drive_web&tab=t.x3rekkpq9wns) [Anotações do Gemini (Espanhol)](https://docs.google.com/document/d/11AOujjYwK2_7O7dXkzu4gDtAwmSt1YhFdsYpwbW5HnY/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Padronização de infraestrutura e governança de aquisições foram priorizadas para alinhar operações e escalar a automação técnica.  
  
**Infraestrutura e Automação**  
A padronização das esteiras de integração contínua e entrega contínua avança com suporte técnico para projetos críticos. Iniciativas de observabilidade e agentes autônomos visam reduzir incidentes técnicos.  
  
**Governança e Aquisições**  
Aquisições de tecnologia passam por revisão obrigatória da engenharia para garantir conformidade arquitetural. O setor de compras atuará como ponto de controle para visibilidade de novos contratos.  
  
**Otimização Operacional**  
A transferência de processos para o suporte atingiu 45 por cento de conclusão com foco em automação. O time revisará o planejamento para reduzir desalinhamentos operacionais.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Enviar Lista Repositórios: Enviar a lista dos repositórios críticos para o Aurélio para a abertura automática de Pull Requests de atualização do pipeline.
  - \[Aurelio Saraiva\] Abrir Pull Requests: Abrir Pull Requests automaticamente nos repositórios críticos informados para realizar a migração forçada para o novo pipeline.
  - \[Zanon\] Finalizar Autenticação Preview: Finalizar a implementação da autenticação no ambiente de preview após retornar das férias.
  - \[O grupo\] Finalizar Tarefas Canastra: Finalizar as tarefas atuais e concluir o processo de Discovery até o final do mês para o projeto com a Canastra.
  - \[Fabricia Doria\] Diagnóstico Ferramentas Corporativas: Realizar um diagnóstico das ferramentas corporativas e desenvolver um plano de governança e gestão unificado.
  - \[Fabricia Doria\] Engajar Comunidade Observabilidade: Trocar ideias com Núbia sobre como dinamizar a comunidade e aumentar o engajamento na guilda de observabilidade.
  - \[Aurelio Saraiva\] Coordenar Frentes Automação: Coordenar com Igor e Maçan as frentes de trabalho sobre self healing e agentes de automação para alinhar os aprendizados e objetivos.

  
  

### **Detalhes**

  - **Padronização de CI/CD**: Aurelio Saraiva apresentou o progresso na padronização dos pipelines de CI/CD, com mais de 10 projetos já migrados e a implementação de uma regra de bloqueio para qualquer projeto que não utilize o novo pipeline a partir de 1º de setembro ([00:01:18](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.l6yamma16z46)). Eduardo Maçan relatou que a data de aplicação gerou resistência em seus times devido a preocupações com capacidade reduzida, mas Aurelio Saraiva ofereceu suporte técnico para abrir solicitações de \*pull request\* automaticamente em projetos críticos para facilitar a transição ([00:03:43](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.ympmnybrfgjl)).
  - **Ambiente de Preview e Autenticação**: O ambiente de \*preview\* ainda enfrenta bloqueios devido à falta de autenticação, o que impede a estabilização do ambiente de \*stage\* e obriga os desenvolvedores a buscarem alternativas de teste. Zanon está responsável por finalizar essa parte da autenticação após seu retorno de férias, momento em que será possível destravar essa fase e iniciar o treinamento do time de engenharia para a estabilização do ambiente ([00:02:28](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.nkaup8n31oca)).
  - **Alinhamento do Projeto Canastra**: As lideranças discutiram o cronograma operacional com a Canastra, identificando um desalinhamento entre as expectativas da Érica e a realidade técnica do time. Ricardo Forcano Garcia enfatizou que o foco deve ser no esforço de trabalho, nos recursos necessários e no planejamento conjunto, tratando a data final como um resultado do processo, sendo acordado que o time revisará o \*roadmap\* e o escopo até o final do mês para ter mais clareza sobre os atrasos e o esforço necessário ([00:07:08](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.2ype3u2zvkt3)).
  - **Lançamento da Guilda de Observabilidade**: Fabricia Doria oficializou o lançamento da guilda de observabilidade, que visa escalar o conhecimento técnico, mentorar representantes das engenharias e reduzir o tempo de detecção de incidentes, que atualmente depende muito de relatos manuais dos usuários. A iniciativa conta com voluntários e focará em estabelecer boas práticas, monitoramento assertivo no DataDog e a apropriação desses conceitos pelas engenharias, funcionando com uma lógica semelhante a um \*chapter\* ([00:12:56](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.2973yfvsbb0c)).
  - **Gestão de Ferramentas Corporativas**: Foi discutida a fragilidade no gerenciamento de ferramentas corporativas, caracterizada por dependência excessiva de indivíduos específicos (conhecimento centralizado), falta de Acordos de Nível de Serviço (SLA) e custos não otimizados ([00:15:39](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.75gg4l7tn090)). Fabricia Doria, com o apoio de Núbia e do time de suporte, iniciará um diagnóstico para remodelar o fluxo de aquisição e sustentação, buscando descentralizar o conhecimento e reduzir a dependência humana em ferramentas de suporte ([00:17:01](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.c53tdy7m1c96)) ([00:26:00](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.gmsytqabvcd1)).
  - **Critérios de Aquisição de Tecnologia**: Ricardo Forcano Garcia e Aurelio Saraiva destacaram a necessidade de diferenciar ferramentas que se conectam ao ecossistema operacional (criticamente dependentes de arquitetura) de ferramentas corporativas genéricas. O consenso é que qualquer aquisição que envolva integração técnica deve passar por uma revisão de arquitetura de engenharia para evitar problemas de sustentação e garantir a conformidade com os sistemas internos ([00:19:28](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.qlmf3wa7uk2y)) ([00:23:19](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.v7yf8zt5ezvf)).
  - **Visibilidade de Compras e Contratos**: Para evitar aquisições surpresa e garantir governança, foi acordado que o time de compras será um ponto de controle para dar visibilidade à engenharia sobre novas contratações ([00:28:53](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.34i65ka8s0j2)). Ricardo Forcano Garcia enfatizou que a visibilidade é o primeiro passo para decidir, caso a caso, o que exige um aprofundamento técnico ou o que pode seguir sem revisão detalhada, visando centralizar os contratos e aproveitar ferramentas de Inteligência Artificial para revisão de conformidade ([00:22:06](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.gsb9wpnzpdhi)) ([00:27:26](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.c0i6jl90lo0j)).
  - **Uso de Agentes Autônomos de Manutenção**: Aurelio Saraiva compartilhou o desenvolvimento de um agente autônomo que atua nos repositórios, criando seu próprio \*backlog\* e resolvendo problemas de segurança, falhas de \*log\* e refatoração. O agente opera 24 horas por dia, 7 dias por semana, priorizando tarefas com base na criticidade das solicitações, e está em fase de validação, não estando ainda escalado para todos os repositórios ([00:31:30](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.pbd0fqbgmopp)).
  - **Estratégia de Self-Healing**: Ana Lucia, Aurelio Saraiva e Eduardo Maçan discutiram a convergência entre as iniciativas de \*self-healing\* (auto-recuperação), os agentes autônomos de manutenção e os testes de modernização de arquitetura. Ficou decidido que os responsáveis pelas diferentes frentes (Igor, Aurelio Saraiva e Masuki) devem coordenar esforços para criar uma visão unificada e otimizada de automação de resolução de \*bugs\*, utilizando dados do DataDog e fluxos de conhecimento integrados ([00:34:00](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.d0hdoaq8mqti)) ([00:37:13](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.vzdavcoa380k)).
  - **Progresso do Handover de Engenharias**: Fabricia Doria informou que a transição de processos das engenharias para as áreas de suporte (N1/N2) atingiu 45% de conclusão. O trabalho envolveu a revisão de 29 processos, com uma estimativa de 500 horas de esforço técnico já dedicadas, com a meta de finalizar o escopo do \*handover\* até novembro, buscando automação contínua para evitar novas dependências operacionais ([00:39:59](https://docs.google.com/document/d/1HKrexQjihfYP3qCoMDKNYAh22iCo2x0yuaKQkZ8zsm8/edit?ouid=108913238464406425154#heading=h.6kky5yii6kj7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ix4wr6BrBxZyEe7Da1gwDxITOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 21, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:01**

  

**Ricardo Forcano Garcia:** de férias vamos con aenda, não primero punto era ambiente de testes.

**Ana Lucia:** Era só para trazer atualizações. Eh, eu, Aurélio, Zanon e Rafael, a gente trocou algum algumas ideias sobre o tema, os meninos que acabaram andando mais com essa frente. Aí, Aurélio, não sei se você quer trazer atualizações. Aurélio já fez algumas mudanças, já postou ali no canal de Prod Technology pra galera começar a se adaptar numa alteração da esteira de CD como um primeiro passo. Aí meu objetivo de trazer aqui era até reforçar com os demais, reforçar a mensagem com o time de vocês também sobre isso e qual que é o direcionamento. Eh, e aí também falei pro Za, que é o manager de benefícios e cartão de crédito, conectar com os meninos para ir trazendo feedback sobre o que eles trouxeram de sugestão da implementação. Então, no dia a dia tá funcionando, não tá? a gente ser um pouco cobai ali, porque tanto benefícios quanto cartão de crédito usam muitas plataformas, são times bastante impactados por essa questão de concorrência de ambiente. Mas deixa a orelha explicar um pouquinho aí também o que ele tocou.

  
  

### **00:01:18**

  

**Ricardo Forcano Garcia:** Hm.

**Ana Lucia:** M.

**Aurelio Saraiva:** Tá? Eh, essa parte de de teste tem duas etapas. de eh fortes, né, em termos de desenvolvimento, tá? A primeira é padronização do CICD, tá? Então, a gente padronizou todas as aplicações Cotle, ainda não padronizou, né? Queremos um aviso em todos os pipelines que vai que a partir do dia 1eo de setembro a gente vai bloquear qualquer qualquer projeto que não tiver utilizando novo pipeline, tá? Isso vai garantir que todos os times trabalhem da mesma forma, tá? Isso não só melhora a parte de ambiente de teste, como melhora o eh o processo de inercur também. Por quê? O time todo mundo sabe exatamente qual que é o pipeline, né? Qual que é o c de padrão em qualquer projeto, então não tem que reaprender, né, a cada novo projeto, tá? Eh, isso já tá aplicando,

**Ricardo Forcano Garcia:** Да.

**Aurelio Saraiva:** a gente já tem um pouco mais de 10 projetos eh utilizando o novo pipeline, né? Eh, e agora os times estão fazendo a migração e já tem data de enforcement, tá?

  
  

### **00:02:28**

  

**Aurelio Saraiva:** Eh, o segundo ponto é o ambiente de preview, que a gente precisa ajustar ainda a parte de autenticação, porque hoje a gente a gente não tem autenticação no ambiente de preview e isso impede a gente de estabilizar Ha. stage porque eh o desenvolvedor não consegue utilizar o objet preview para testar. Logo, a única alternativa é station. Então, hoje eu não consigo bloquear o time dizer assim: "Olha, os testes dos perros de vocês é exclusivamente ambiente que preview". Não consigo fazer isso hoje porque eu geraria um problema aí para FDIO, né? Eh, porque não funciona a infraestrutura ainda, tá? Esse ponto específico tá com Zanon, tá? Eh, e ele assim que ele voltar de férias, né, que é daqui umas duas semanas aí, não sei menos, né, ele deve eh ele deve finalizar essa parte da autenticação do bend preview e a gente consegue destravar essa outra parte,

**Ricardo Forcano Garcia:** Okej.

**Aurelio Saraiva:** tá? Aí sim a gente começa entrar numa terceira fase que aí é conscientização, treinamento do time de engenharia, né, para estabilizar o ambiente do stage.

**Eduardo Maçan:** Duas perguntinhas. Tem alguma a mudança?

  
  

### **00:03:43**

  

**Eduardo Maçan:** Tem alguma a ver com essa que o pessoal hoje pegou lá em stage? Tava tentando contornar?

**Aurelio Saraiva:** Eh, essa ela é parte, tá? Porque envolve a gente atualizar o plugin CRD lab, uma nova versão, né? eh, e ter que atualizar o Cong também, tá? Então, a gente teve que criar uma nova versão do plugin, colocamos ela em ambiente de stage, eh, porque a gente precisa rolotar esse processo, né? E esse mesmo plugin é que vai ser utilizado também no ambiente de preview, tá? Então, assim, se os times não resolveram o ambiente de teste aí, tá? O ambiente de preview tampouco vai funcionar.

**Eduardo Maçan:** É, o pessoal tava correndo ali para para se adequar às mudanças lá,

**Ricardo Forcano Garcia:** Mhm.

**Eduardo Maçan:** porque parece que teve algum impacto ali para pros testes do time de da nova arquitetura. Aliás, até comentar, né, uma a data do enforcement gerou ali um pouco de de pushback do do meu time. Eu tô negociando com eles, falando, não, a gente tem que ir nessa direção, vamos planejar direito, vamos tentar distribuir o esforço até o final de de agosto, se eu não me engano, é isso ou setembro, não lembro.

  
  

### **00:04:55**

  

**Aurelio Saraiva:** É início de setembro. Primeiro de

**Eduardo Maçan:** de agosto. Exato. É, mas o pessoal estava questionando um pouco a data,

**Aurelio Saraiva:** setembro.

**Eduardo Maçan:** se a gente não não foi apertado demais pelos times se adequarem, especialmente aqueles que estão com head reduzido.

**Aurelio Saraiva:** Ah, não deveria tá com I maçã. A gente conseguiria resolver isso aí fácil, tranquilamente, tá? Eu acho que assim, se se o time tiver com alguma dificuldade aí, tá? Eles podem me passar uma lista dos repositórios aqui. Eu coloco a IA e ela vai abrir o PR automaticamente em todos os projetos para aí, tá? Eu só não coloco em todos aí porque eh eh senão a gente vai abrir,

**Eduardo Maçan:** Não.

**Aurelio Saraiva:** eu vou abrir 100 pers, né? E aí é um pouco complexo para gerenciar, mas assim, se tiver alguns projetos mais críticos ali, a gente consegue abrir e enforçar tudo,

**Ricardo Forcano Garcia:** Чи

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** Não.

**Aurelio Saraiva:** M.

**Eduardo Maçan:** E eu falei, eles da importância disso.

  
  

### **00:05:45**

  

**Eduardo Maçan:** A gente tava, eu tava reforçando a importância da gente se planejar e fazer isso de uma maneira eh diluída nesse tempo que a gente tem, não deixar paraa última hora. E mas só para compartilhar aqui o feedback que eu recebi desse, desse tópico.

**Aurelio Saraiva:** Tá, mas é assim, não deveria ser uma tarefa complexa, tá? Assim, eu acho que ele talvez trabalhosa pela quantidade de serviços, tá? Mas não é uma tarefa complexa, né?

**Ricardo Forcano Garcia:** Ok, perfecto. Então o objetivo es impulsar a todos os teams nas próximas semanas para estar listos para come todos os estarendo uso do pipelinea maneira, não? OK. OK. Perfecto. OK. Eh, Canastra, falamos de facer un update eh esta semana, non? un poco sobre a comersa que ya tivemos na semana

**Ana Lucia:** Sim.

**Ricardo Forcano Garcia:** passada.

**Ana Lucia:** Eh, primeiro a gente teve uma conversa. Bom, tem duas agendas com a canasta acontecendo. Deixa eu voltar. Tem uma agenda mais operacional tática, e tem uma agenda de semanal sexta-feira com a Érica, que ela organiza para repassar o que tá acontecendo com ela.

  
  

### **00:07:08**

  

**Ana Lucia:** Rolou uma agenda operacional na quarta-feira. Eu entrei perdida, saí mais perdida do que eu entrei. Aí chamei Aurélio, Margules e e o e as lideranças do time. Falei: "Gente, vamos tentar entender alguma coisa aqui do que tá acontecendo". E aí a gente repassou todo o plano que a gente tinha falado. Eh, foi importante sinalizar pro Margulhos que eh a gente vai fazer o maior dos nossos esforços, mas a gente tem uma preocupação de correr muito para fazer uma troca de tecnologia e não resolver problemas estruturais e de processo também, que também depende dele, a estruturação desses processos, de entender ois e como é que funciona esse tubi nessa mudança.

**Ricardo Forcano Garcia:** M.

**Ana Lucia:** O Margoles estruturou essa visão do Tubi. A gente alinhou com ele a questão de data, né, de tipo Margolis, final de agosto, a gente tá tá começando a entender a demanda agora. Final de agosto é ousado, para não dizer o mínimo, né? O que ele trouxe é que essa data estava vindo da Érica, que ele ia alinhar com a Érica isso e que ele não via uma outra data, desde que a gente trabalhe este ano para fazer as melhorias com a canastra, tá? Então, o que que a gente ficou de tudo?

  
  

### **00:08:27**

  

**Ana Lucia:** o time que a gente vai reorganizar para eh rever o roadmap e acabar absorvendo isso, tem um trabalho importante e que também o Margulis e Érica estão dependendo disso que eh precisa ser finalizado até o final desse mês. Então, a gente falou o time finaliza o que tá fazendo até o final do mês. Não dá pra gente parar abruptamente ali. Enquanto isso, a gente anda com o nosso Discovery, que é essa semana aqui e mais a próxima. Eh, entende o escopo, a ordem das coisas, dá estimativa. Começo de agosto o time começa a entrar no formato de trabalho, né? Até perguntei para Margol se ele queria que eu ajudasse na conversa com a Érica para alinhar essas questões. Ele falou que não precisava, que ele mesmo

**Ricardo Forcano Garcia:** O único que temos que aliñar con o time de a propia canastra,

**Ana Lucia:** conversaria.

**Ricardo Forcano Garcia:** non? Eh, o esforzo de traballo que facer as persoas que precisamos de parte deles participando no proecto e ter un planeamento conto,

**Ana Lucia:** Sim.

**Ricardo Forcano Garcia:** no?

**Ana Lucia:** É, a gente falou na reunião de sexta-feira com a Erica e com a Canastra, tava o Neto, que é um dos fundadores lá também, pelo que eu entendi. E aí a gente até falou que essa semana agora que a gente tá,

  
  

### **00:09:41**

  

**Ricardo Forcano Garcia:** Sor

**Ana Lucia:** a gente vai pular a agenda operacional de quarta. Não faz sentido essa agenda, porque a gente tá trabalhando em entender algumas coisas do nosso lado pra gente revisitar esse holdm. O o ponto do neto foi que ele não tá tão preocupado em atrasar algumas coisas, eh, porque ele entende que o que eles estão fazendo lá é algo estrutural, não só para acreditas e que é importante para eles.

**Ricardo Forcano Garcia:** C.

**Ana Lucia:** O que eu senti que a gente ainda precisa melhorar nessa questão da comunicação é que na conversa com Margoles, eu vou conversar com a Eric, etc e tal, na conversa com a Canastra, o Neto falou: "Ah, coisa de uma semana, duas de atraso". E eu pensando assim: "Nossa, vai ser bem mais". Só que como eu não tenho informação do que mais a gente tá falando de atraso, eu falei: "Não, vou trazer essa polêmica agora, deixa eu ter mais certeza do esforço, aí eu abro a polêmica quando for o momento, tá?" E o Aurélio apoiou aí em todas as conversas. Não sei se você quer complementar, orelha.

**Aurelio Saraiva:** Ah. Não temos nada para cumprimentar aí não, ali, mas é, eu acho que é só essa parte aí de falar que a gente vai atrasar, vai gerar um desconforto, porque eh a expectativa deles é de ah não atrasar uma semana, né?

  
  

### **00:10:58**

  

**Ricardo Forcano Garcia:** Qu son eles?

**Aurelio Saraiva:** O a calastra, né?

**Ricardo Forcano Garcia:** Ah,

**Aurelio Saraiva:** A Calastra acha que a gente vai atrasar uma semana só,

**Ricardo Forcano Garcia:** canasta ya

**Aurelio Saraiva:** né? Mas na verdade a gente vai atrasar quase um quarter, né?

**Ricardo Forcano Garcia:** no es que sempre o problema sempre focar na data, na data é o resultado final. Temos que focar no traballo que temos que facer e os recursos que precisamos ter traballando do lado noso do lado do lado no lado deles. E vindo todo iso então a data é un output, non? Eh, então, eh, para gerenciar iso, eh, eu evitaría de comear a falar conada, deixar iso para final. Vamos a falar do traballo que temos que facer, non? Eh, qual é o esforzo conunto? Qual é o time que precisamos ter envolvido? e talant semana. do traballo isto vai tomar e então se a data é outubro, novembro, pois terrá que ser, non? ou podemos tratar de acelerar e podemos falar de ter máis recursos dedicados, mas eh o traballo que temos que fazer é o que

  
  

### **00:12:00**

  

**Ana Lucia:** Sim, e é isso que a gente tá direcionando. Até o final desse mês,

**Ricardo Forcano Garcia:** Ok,

**Ana Lucia:** as lideranças daquela frente lá de la funding tão entendendo a demanda pra gente estruturar, né, PM, o Rodrigo, que é um manager e etc. E a gente ter uma noção de lista de tarefas, uma ordem que elas precisam acontecer e aí um pouco do esforço de cada coisa.

**Ricardo Forcano Garcia:** ok, ok. Perfecto. Vamos a continuar e podemos ver um update en duas semanas ou así para un pouco, vamos quando vocês podan ter esse planejamento, não? Para ter um pouco de visibilidade sobre iso.

**Ana Lucia:** Tá bom.

**Ricardo Forcano Garcia:** Perfecto.

**Ana Lucia:** M.

**Ricardo Forcano Garcia:** Eh, lançamento, guilda observabilidade. Que é guilda? Que eu não conheço essa palabra,

**Fabricia Doria:** Eh,

**Ricardo Forcano Garcia:** desculpem.

**Fabricia Doria:** na realidade é uma é como se fosse uma comunidade. Então assim,

**Ricardo Forcano Garcia:** Ah, guil. Ah,

**Fabricia Doria:** a gente guilda guilda.

**Ricardo Forcano Garcia:** ok. Ok.

**Fabricia Doria:** Então assim, a gente lançou, né, hoje oficialmente uma guilda. Então assim, na prática,

  
  

### **00:12:56**

  

**Ricardo Forcano Garcia:** Ora

**Fabricia Doria:** duas pessoas do time de foundation, que são da squad de observabilidade, né, eles passam ali a a fazer esse modelo de encontros recorrentes, engajando ali algumas alguns representantes das engenharias para compartilhar conhecimento, entender quais os pontos que a gente efetivamente precisa apoiar. Ã, a gente tem um um ponto importante que o tempo de detecção de incidentes, né? Ele tá muito alto ainda. A gente ainda depende de usuários, dos tripulantes reportando o problema. a gente não tem padronização, tem bastante dificuldade de trabalhar os dados ali. Então, a guilda, ela vem paraa gente conseguir escalar esse conhecimento, mentorar ali, né, e fazer com que as engenharias se apropriem disso pra gente conseguir trabalhar nesse padrão. Eh, a gente já fez um guia de boas práticas, já publicou o canal da guilda tá no ar, a gente já tem sete pessoas, né, voluntários ali e na Lu, eh, Core Components e LAAS, tem dois representantes, tá? Teve mais uma pessoa de um dos teus times que se colocou disponível também e a gente vai ter encontros recorrentes para conseguir direcionar a fazer esse trabalho aqui de mentoria e eles escalarem isso dentro dos times, tá? Então o objetivo ali é conseguir ter uma detecção proativa dos incidentes, né, os SLOs garantidos ali nas aplicações críticas, transformar observar como código, tendo algo padronizado, né, versionável ali.

  
  

### **00:14:39**

  

**Fabricia Doria:** Então, foi lançado hoje, tá? E agora a gente vai fazer um acompanhamento, então,

**Aurelio Saraiva:** Yeah.

**Fabricia Doria:** um dos times da na lua ali, duas pessoas e mais uma no lançamento pediu para participar.

**Ricardo Forcano Garcia:** Ok,

**Fabricia Doria:** Tá

**Ricardo Forcano Garcia:** perfecto.

**Ana Lucia:** Yeah.

**Ricardo Forcano Garcia:** É o conceito de chapter, non? Nutros casos estamos falando de

**Fabricia Doria:** exato. Exato. Mas é um tema que a gente tem uma ferramenta extremamente potente.

**Ricardo Forcano Garcia:** chapter.

**Fabricia Doria:** A gente hoje não usa a ferramenta da melhor maneira que a gente poderia estourar. A gente tá falando de capacitar N1, N2 para que a gente consiga absorver todo esse conhecimento das engenharias.

**Ricardo Forcano Garcia:** Ok,

**Fabricia Doria:** Mas a gente tem que pensar nos incidentes, a resolução dos problemas e observabilidade à base. Então hoje a gente precisa fazer esse trabalho de disseminar ali. Então já iniciou, foi lançado hoje, tá?

**Ricardo Forcano Garcia:** perfecto.

**Fabricia Doria:** Esse é um ponto. o outro assunto muito

**Ricardo Forcano Garcia:** Aí nesse conceito de chapter e euo que vocês sabem que no mundo de business process e analytics e lançamos o chapter e con Nubia e dois meses atrás.

  
  

### **00:15:39**

  

**Ricardo Forcano Garcia:** Eu teve bastantes conversas con Nuvia sobre a definição do chapter tipo de iniciativas para engallar aos tripulantes, etcétera, non? Então não sei se tal momento se eh quere falar un pouco con Nuvia para compartilhar aí ideas, non? que sempre o desafio mesmo, non? como dinamizar a comunidade a participação para que viva e realmente possa funcionar.

**Fabricia Doria:** É isso, é um incentivo aqui, porque hoje se a gente olhar todas as aplicações estão no data Dog, mas não tem monitoria ou a monitoria não é tão assertiva. Então assim, tem um trabalho que a gente precisa conseguir escalar, mas precisa a partir de um ponto, né? Mas eu vou trocar com ela assim. Falando em Núbia, o segundo assunto é, eu chamei a Núbia e o Igor ali pra gente conversar sobre alguns temas que a gente tem muita oportunidade. Então, falando aqui especificamente do processo de contratos, né, fornecedores. Ali a gente teve dois casos na semana passada aonde ferramentas ali pararam, uma delas foi o GPLAN. Eh, e a gente foi contatar, né, os primeiro ponto é, a gente tem uma pessoa dentro do time de corp tools, que é só essa pessoa que conhece determinadas ferramentas. Então, o conhecimento tá muito centralizado, é um STF que faz um trabalho de sustentação ali num escopo relativamente grande, mas só ele conhece.

  
  

### **00:17:01**

  

**Fabricia Doria:** Então, a gente começou uma transição de conhecimento para tirar essa dependência.

**Ricardo Forcano Garcia:** M.

**Fabricia Doria:** Esse é o primeiro ponto. O segundo ponto é de todas essas ferramentas corporativas que a gente tem, a gente tá explorando elas da melhor maneira? A gente precisa ter todas elas? Será que os problemas que a gente precisa resolver, a gente não poderia ter outros caminhos aqui? Da maioria delas, a gente tem contratos, mas a gente não tem SLA. A gente não tem ali às vezes uma otimização inclusive ali de custos. tem pessoas com licenças que não estão usando. Então assim, tem uma oportunidade aqui de a gente conseguir se aprofundar e fazer um trabalho aqui primeiro um diagnóstico e aí fazer o plano de ação aqui.

**Aurelio Saraiva:** Amen.

**Fabricia Doria:** F. squad de support Tooling que tá dentro do time de operações, ela tem uma missão de automatizar essas coisas, de entender os problemas e prover essa solução. Então, acho que o trabalho aqui combinado é fazer esse diagnóstico, ter esse mapa olhando ferramentas corporativas, que é o nosso segundo maior custo, né? Então ali tem 25 ferramentas e 80% do custo tá ali. E aí a gente conseguir fazer uma gestão, uma governança em cima disso e usar o time de suporte tuling para conseguir fazer, né?

  
  

### **00:18:13**

  

**Fabricia Doria:** e eh essas automações, pelo que a gente tá se aprofundando em Corp Tools, tem muito espaço ali pra gente mudar a forma que a gente trabalha, porque hoje eu tenho as pessoas ali com uma demanda altíssima em mais de 26 aplicações. E cada vez, gente, se descobre uma coisa. ontem de noite, ah, mas tem uma automaçãozinha aqui que parou que a gente precisa pro processo financeiro. Então, essas coisas elas estão de conhecimento de algumas pessoas, não tem um fluxo caro e talvez a gente esteja, né, eh eh por não parar para olhar isso e buscar um outro caminho, a gente tem pessoas que tem que ficar sustentando ali, detém conhecimento, gera relação de dependência e custo. Então, o combinado ali na prática é um diagnóstico. a gente vai levantar essas informações, vai ver as possibilidades ali e vai remodelar esse fluxo de ponto a ponto. Uma coisa que a Núbia trouxe, tá, que culturalmente no passado tentou se implementar esse fluxo com direcionamentos mesmo do tipo, ó, se você vai adquirir um software, a gente precisa entender para quê, a gente precisa fazer uma avaliação e isso precisa passar aqui pelo time. e tinha uma resistência muito por conta de que se queria ter uma autonomia ali das áreas para fazer a aquisição.

  
  

### **00:19:28**

  

**Fabricia Doria:** Só que é, como eu falei com a Núbia, a gente precisa primeiro alinhar isso, trazer uma visão do problema, de como que a gente quer resolver, do benefício que é isso e aí partir para escalar isso entre os times, né? Então, eu queria compartilhar um pouquinho com vocês das conversas que a gente tem tido e do que a gente vai fazer agora aqui de ações.

**Aurelio Saraiva:** Tá? Eh, comentar só esse ponto aí do do processo, né, sobre ferramentas externas, né? Eh, tinha até uma etapa que a gente colocou no passado, pelo menos para se o software que tá sendo contratado, ele vai integrar com as nossas plataformas, o nosso ecossistema, em caso tradoncional, né? Eh, tinha uma revisão minha e do Zanon para olhar em termos de arquitetura para saber se aquela ferramenta ela faz sentido dentro do nosso ecossistema ou se não tem outra solução interna para ter. Só que eh entra nesse mesmo ponto que você comentou, tá? Teve muita resistência pelo processo, querendo testar rápido e contrata rápido e coloca em produção, né? Depois a gente vê se faz sentido.

**Eduardo Maçan:** E e a gente tem acaba um efeito disso que a gente acaba desculpa, pode falar

  
  

### **00:20:40**

  

**Ricardo Forcano Garcia:** No,

**Ana Lucia:** Pode complementar,

**Ricardo Forcano Garcia:** no.

**Ana Lucia:** uma

**Ricardo Forcano Garcia:** Sì. Primero estava primera

**Eduardo Maçan:** Ja.

**Ricardo Forcano Garcia:** Ja.

**Ana Lucia:** Não, e eu só ia trazer um exemplo que a gente tava falando hoje, eh, e que eu ainda não sei também como resolver, mas para compartilhar, não é nem só fornecedor de tecnologia. Hoje eu tava falando pro Aurélio e pros meus diretos sobre a questão de um fornecedor que é um birô, que é a Carbigata. Resumindo, produto novo de TopAP com novo formato de CCB mãe, a gente não pode cobrar uma tarifa chamada tarifa de cadastro. A tarifa de cadastro é uma receita importante pro produto do lado da BU. Então, as pessoas avaliaram que a gente tinha que cobrar uma outra tarifa que regularmente a, né, do ponto de vista legal a gente pudesse cobrar. Vamos cobrar a a tal da TAG, tarifa de avaliação de garantia. E aí o pessoal definiu, vamos contratar a Carbiga, para isso, que eles têm uma base, etc e tal. E aí eu tava falando, acho que foram 8 milhões nessa negociação aí dessa base para comprar uma base full. E aí eu tava conversando com a Aurélio e com os meninos do meu time hoje sobre isso, só dando um spoiler para eles que a gente vai ter que ser envolvido na solução e tal.

  
  

### **00:22:06**

  

**Ana Lucia:** E eles assim, pô, mas será que é mais barato a base full ou a gente plugar na API? Eh, porque ficar mantendo base full também tem seu custo, tem o lado de dados e etc. Então tem várias coisas que no final tem um impacto por não passar por uma visão de tecnologia, mas que ao mesmo tempo assim nós não somos muitos para dar vazão a todos os pedidos, então a gente acaba virando um gargalo se tudo tem que passar por nós. E aí é uma conta que eu não sei como é que fecha também. Yeah.

**Ricardo Forcano Garcia:** Non, mas en ese punto, desculpem alto, eh eh o mellor proceso é que todo poda chegar a vés e que vocês podan discriminar o que revisan e o que non revisan, non? E é melhor iso. Eh, se se a demanda de revisar é moito grande, vocês não ten pessoas suficientes para revisar en profundidade, etcétera, mas você poden facer un primer trial de o que pode ser veramente relevante para garantir que todas as cousas relevantes son revisadas e tal vez a metade das cousas non son revisadas, tá bom? Mas mas o peor é quando você não sabe que ou que não está revisando porque nunca llegou, non? Iso é o que temos que tratar de de evitar, non?

  
  

### **00:23:19**

  

**Ricardo Forcano Garcia:** Eo para fechar é o meu comentario. Eh, eu acho que temos dous mundos, non? O mundo é o que falou Aurelio, que son ferramentas que conectan con nosos sistemas operacionais. E nesse caso, para mim, como como Aurelio falou, é um tema crítico de arquitectura de sistemas, não é um tema de se o fornecedor, o fornecedor certo ou não, o contrato ou custo, não é um tema de arquitectura Bra. mesma, no? Então, sempre eh desde enxeería deberíamos eh revisar iso, non? Eh, e si iso pode facer de vagar un pouco as coisas, mas ao que é un pouco inevitable, non? Outra cosa, outro mundo diferente es eh ferramentas corporativas que no conectan con noso sistema operacional, no? Eh, ahí podemos ser un pouco máis laxos, mas eu trataría sempre de poder facer un contraste rápido, no? Como mínimo de ter a informação, non? De novo, igual hay cosas que temos tempo de revisar ou que nos tenevancia de como má a informação de que iso está acontecendo, non? ter o canal e temos que ter a capacidade de no ficar en mesmos discriminar passar

**Eduardo Maçan:** O comentário que eu ia fazer quando eu acabe atravessando A Lu é que o isso acaba

  
  

### **00:24:43**

  

**Ricardo Forcano Garcia:** F.

**Eduardo Maçan:** essa pressa de fechar o contrato, etc., acaba tendo alguns outros efeitos. Tem muitos desses fornecedores que são importantes pro nosso sistema operacional, que a gente não tem um SLO previsto em contrato, nem algum tipo de compensação quando essa falha, esse esse SLO falha, sabe? Então acho que é esse é um outro ponto importante pra gente revisar até no nosso negociação, compras e legal ali pra gente tentar pelo menos quando a gente identificar um fornecedor que entra no nosso caminho crítico ou tá próximo dele, que a gente tenha um pouco mais de recursos, né, no contrato ali.

**Fabricia Doria:** Acho que respondendo a tua pergunta, na Lu, foi uma das primeiras preocupações, porque não adianta a gente remodelar um fluxo que engargalhe indecisão de pessoas e não dá pra gente tratar tudo da mesma forma. Eu tenho que entender o que é crítico, que fornecedores já podem ser pré-aprovados, digamos assim, em algumas características. Então isso a gente precisa definir. Eu acho que o ponto que o Aurélio trouxe eh essa questão de arquitetura, Aurélio, a gente também mapeou porque a pessoa não tem a área não tem conhecimento nenhum do que aquilo impacta, não impacta. E a gente só fica sabendo depois de que já foi adquirido.

  
  

### **00:26:00**

  

**Fabricia Doria:** Não tem soo, não tem s muitas vezes e ah, você pode sustentar, você pode nos ajudar num problema que nem tem conhecimento da ferramenta. E aí o que a gente quer é criar critérios, olhar pro fluxo ali, como que a gente pode realmente otimizar e desvincular isso de ter tanta dependência das pessoas. Vai para na luz só aquilo que já foi muito bem filtrado, né? Porque são muitas etapas e e muitas áreas. Não adianta agora a gente fazer o fluxo e acabar centralizando muito em algumas pessoas só. É tirar o máximo que a gente pode ali eh de filtro e vai mesmo paraa tomada de decisão. Aquilo que realmente é é bem crítico, né? Aí o último ponto, a Núbia falou muito de pô Poxa, naquele momento, né, a gente teve resistência. O que eu falei para ela é, eu entendo que agora a gente tá no momento, a gente tá olhando pra eficiência, a gente tá olhando para transformar a forma que a gente trabalha, processo. Então agora é o time pra gente conseguir fazer isso mesmo, tá? M.

**Aurelio Saraiva:** Eh, eu acho que assim, eh, se a gente tivesse, eh, tal fal um canal do SLEC que mostrasse todas as solicitações de de compra, de acesso ao fornecedor, Eh, para mim já seria fantástico, porque eu olho ali uma vez por semana, eu olho, não, isso me interessa, isso não me interessa, isso e isso eu preciso investigar o que que tá acontecendo, né?

  
  

### **00:27:26**

  

**Aurelio Saraiva:** Eh, porque hoje eh muitas vezes a gente é pego de surpresa, mas se eu tivesse pelo menos um canal com com o que tá ali, eu pudesse dar uma olhada de vez em quando, eu coloco até o próprio clou para me avisar, né? Olha, me chama e me avisa se tiver alguma coisa estranha aqui, tá? Isso já resolveria eh uma parte de problema, tá? E sobre eh softwares, né, de fornecedores conectando ao nosso ecossistema, eu não vejo que é um problema só de compras, tá? Para mim, eu vejo um uma falha do processo na engenharia, né? Porque eh a gente muitas vezes não é avisado, o time o time que vai integrar com aquela ferramenta, eles não comunicam às vezes, tipo, não passam por um processo, eles já estão criando uma nova aplicação, já estão plugando, já estão falendo. Então assim, a gente já tem falha no próprio processo da engenharia também, que poderia tá sendo alertado antes. Então acho que a gente tem dois mundos aqui para resolver também.

**Ricardo Forcano Garcia:** Sì. Para m resumo o objetivo é gar visibilidade, não ter visibilidade de todas as contratações de ferramentas tecnológicas, ya sean corporativas, ya sean dentro arquitectura, ter esa visibilidade, nono más importante porque luego como falou Aurelio podemos ollar ou não profundizar, não profundizar, mas se si se já temos esa visibilidade de todo o que está acontecendo un primer paso importante, non?

  
  

### **00:28:53**

  

**Ricardo Forcano Garcia:** E para eh atingir iso eh o a mellor ferramenta é o time do compras porque todo acaba en compras no al final e ninguém va a contratar por su cuenta e vamos ser má problemático, ¿no? Temos que combinar un acordo con Nubia e con Enrique no con garantir que por qualquer canal que vocês possan definir o podamos ter visibilidade desas compras.

**Aurelio Saraiva:** Era,

**Ricardo Forcano Garcia:** Imagino. Temos algún

**Aurelio Saraiva:** passava o meu cartão lá, eu tinha o cartão acreditas e saí contrator de ferramentas. Não posso, não posso reclamar muito.

**Fabricia Doria:** julgar. Você não pode julgar.

**Aurelio Saraiva:** Não posso julgar. Não posso jogar

**Fabricia Doria:** Mas o fato, gente, é compartilhar com vocês, contar com o apoio, Porque aí a gente vai ter que ir conversando ali, engajando mesmo,

**Aurelio Saraiva:** muito.

**Fabricia Doria:** fazendo um combinado antes e garantir que as lideranças também passem para os demais líderes e para time paraa gente blindar no início e colocar isso daí nos trilhos, tá?

**Ricardo Forcano Garcia:** Má como va funcionar Certo punto a partir de ahí no que debemos activar o de compras para que cuando revisan cualquier compra

**Fabricia Doria:** Então,

**Ricardo Forcano Garcia:** puedan definir si una compra que impacto no mundo deía o no.

  
  

### **00:30:13**

  

**Ricardo Forcano Garcia:** Si o caso que impacto no mundo ener un canal para dar visibilidade

**Aurelio Saraiva:** M.

**Ricardo Forcano Garcia:** simplemente no e a partir deí dependendo do itada uno de vocês pode revisar ou não profundizar ou não profundizar?

**Fabricia Doria:** time de compras, a gente tá trabalhando junto. Então, com relação a isso, pode contar que que estamos alinhados, beleza? Compartilhar aqui um pouquinho e contratos,

**Ricardo Forcano Garcia:** Okej.

**Fabricia Doria:** né, Na? A gente sabe da dor que é para conseguir ter visão de contrato, inclusive o contrato físico para poder revisar. Então, pra gente conseguir ali ter esses contratos centralizados, a gente ter visão do todo, né? M.

**Ana Lucia:** Teve uma época que tinha uma pessoa de compras que os contratos todos da Acreditos ficavam no Google Drive dela. Aí a pessoa saiu da Acreditas, ninguém encontrava metade dos contratos da empresa. Foi uma loucura. M.

**Ricardo Forcano Garcia:** Sì. O tema dos contratos agora con as ferramentas de IA é muito melhor, não podemos facilmente revisar, não? Eh, o cumprimento incumprimento se tá no TSL, vamos automatizar muito todo esse trabalho, non? deberíamos aproveitar iso. Boa beleza.

  
  

### **00:31:30**

  

**Ricardo Forcano Garcia:** Non queamos por ho tema?

**Aurelio Saraiva:** Eh, não,

**Fabricia Doria:** milhares,

**Aurelio Saraiva:** mas só compartilhando.

**Fabricia Doria:** mas não que a gente vai compartilhar todos aqui milhares,

**Aurelio Saraiva:** Hã,

**Fabricia Doria:** milhares de temas, mas daqui o que fica faz mais sentido, é mais importante agora esses aqui. Okay.

**Aurelio Saraiva:** tá legal. Mas só compartilhando um negócio que eu tenho feito aqui, construir um um agente de autônomo, tá? Que a gente consegue plugar nos repositórios e ele cria seu próprio backlog, né? Então ele resolve problemas de segurança, falha em log, refactor na aplicação, eh melhoria na cobertura de teste, ele tá funcionando. Ele queria, ele mesmo criou o backlog, ele mesmo executa, ele mesmo revisa, abre PR.

**Ricardo Forcano Garcia:** está correndo 24x7

**Aurelio Saraiva:** Sim, 24x7, tá?

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** Só não tá eh 24x7 porque precisa de aprovação nossa ainda para para fazer o merge, porque eu ainda tô revisando, né? Tô validando, por exemplo, qual que é o o output, né, desse desses agentes, né, mas o resultado tem sido surpre prendente aí, tá?

  
  

### **00:32:45**

  

**Aurelio Saraiva:** Muito legais. E essa semana tem uma conversa com o time de foundation, inclusive, né, pra gente otimizar algumas outras frentes aí com fazer expandir um pouquinho mais os testes, né, que é consumir log, por exemplo, do datadog automaticamente sobre problema de falha de segurança, abrir uma ISA automaticamente e tentar resolver automaticamente esse processo. Então, só compartilhando aí algumas iniciativa, não é não foi feito para para feature, tá? foi feito para manutenção da aplicação,

**Ricardo Forcano Garcia:** está traballando sobre todo repos

**Aurelio Saraiva:** não tá? Tem alguns repositórios ainda que estão selecionados no projeto, não tá em tudo porque senão abre um monte de PR e eu não consigo visualizar o output de porque tá em alfa ainda, né? Não é um não dá não dá para escalar ainda,

**Ricardo Forcano Garcia:** OK e como prioriza

**Aurelio Saraiva:** né? Mas já é promissor já.

**Ricardo Forcano Garcia:** un tema de segurança versus un tema de un test que no feito cos diferente natura,

**Aurelio Saraiva:** Eh, tem tipo uma entidade, um workflow ali assim que é o um orquestrador, né? E ele analisa as ISP que estão abertas, a criticidade dentro delas.

  
  

### **00:34:00**

  

**Aurelio Saraiva:** Então, se ela for um item de alta prioridade de segurança,

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** ela passa na frente de refactor ou de cobertura de teste, né? tem uma tem uma ordem já de priorização,

**Ricardo Forcano Garcia:** OK.

**Aurelio Saraiva:** né?

**Ricardo Forcano Garcia:** interessante.

**Ana Lucia:** Eu acho, Aurélio, que isso conecta com a frente do Igor ali, que ele tá puxando de self healing também. Eh, era isso que você falava aí.

**Ricardo Forcano Garcia:** Sì.

**Ana Lucia:** Eh, e aí o que eu tenho conversado com o Igor é que assim, a gente estrutura algumas coisas em collections, Deita tá avançando com algumas coisas, aí parece que recentemente ele pegou mais algum time que tá avançando com algumas coisas. E eu acho que isso é até bom, porque a gente não faz sequencialmente as coisas que vão acabar nos levando a muito tempo de fazer uma coisa, porque a gente tá focando em um time para ser cobaia, de fazer tudo, né? Mas por outro lado, acho que é legal a gente organizar uma visão de tudo isso que tá andando em paralelo e a gente plugando coisas que um time tá avançando no outro. Então, hoje eu tenho revisão de um material sobre o que que a gente tá fazendo em collections para puxar algumas pessoas do time do Maçã, da Fá, você Aurélio e etc.

  
  

### **00:35:16**

  

**Ana Lucia:** Provavelmente final dessa semana, semana que vem, justamente pra gente mostrar o que a gente tá fazendo em collections e tentar começar a ajudar o Igor a puxar isso. Na semana que vem a gente tem essa agenda aqui com o time de produto também.

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** Talvez fosse uma pauta a gente na semana que vem trazer um pouco dessa visão do self

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** healing e a gente se apoiar em organizar,

**Aurelio Saraiva:** Sim.

**Ana Lucia:** né? Yeah.

**Aurelio Saraiva:** Não pode ser. Eh, posso trazer um pouco do workflow também que eu tenho trabalhado aqui, tá? Mas o ponto do do Igor ainda é um pouco diferente, né? Ele tá pegando eh tir ali assim para automatizar algumas coisas, mas ele não, pelo que eu entendi, não tá resolvendo ainda, não resolve bugs automaticamente, né? Eu acho que o processo dele poderia estar se conectado.

**Ana Lucia:** Mas aí a progressão é é que o self que a gente tava

**Aurelio Saraiva:** Isso.

**Ricardo Forcano Garcia:** debería sì

**Aurelio Saraiva:** O projeto dele podia estar conectado.

**Ana Lucia:** falando, desculpa, Aurélio, mas é assim, eu tava falando pro Igor,

**Aurelio Saraiva:** Uhum.

  
  

### **00:36:04**

  

**Ana Lucia:** é o que a gente tá fazendo não é self healing ainda nos times, mas a gente tem que ter em mente que até o final do ano a gente precisa fazer self healing.

**Aurelio Saraiva:** Угу.

**Ana Lucia:** Então, tem entradas, tem bases de conhecimento e tem outputs. Uma entrada são cards do Giro, a outra entrada vai ser análise em cima do que tá acontecendo no data do Dog, outra análise, então várias coisas vão ser input pra gente descobrir que tem problemas.

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** Cada tipo de problema, etc., vai ter suas bases de conhecimento para tentar resolver e cada uma dessas coisas vai ter o seu output. Então, a gente falar de self healing só em cima do que o Igor tá tratando hoje com o time vai deixar muito superficial a conversa, eu acho. A gente tem que pegar isso que você tá fazendo e trazer,

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** porque você já tá mais avançado do que a gente tá nas conversas com os times, entendeu? Mas é importante.

**Aurelio Saraiva:** Não, legal. É porque isso porque assim, se o, por exemplo, se o projeto do Igor lá já consegue ter o output do natureza do bug, por que que o bug tá acontecendo, né? Eh, eu consigo pegar isso e e fazer com que o meu agente execute e faça um processo de revisão e e execução automaticamente, né?

  
  

### **00:37:13**

  

**Aurelio Saraiva:** Eh, realmente, né? É um input do processo, né?

**Ricardo Forcano Garcia:** Tal vez podemos aproveitar no próximo comité da próxima semana que comité de produtec con produto, un punto sobreo no que tres traballos un paralelo o traballo que Aurelio comentab de Igor con esa idea de healingunque aora aí ese avisado e conceito de loopando a facer algú teste en no programa de modernização de arquitectura estaba Masuki vendo onde podería ser un boo para ter eh aentes traballando de forma recursiva. é um caso diferente, mas a final do dia e os três van ao mesmo conceito que ter aentes operando 24x7 e resolvendo bages e o desenvolvendo features ou etcera no então que temos aprendizados comuns, non?

**Aurelio Saraiva:** M.

**Ricardo Forcano Garcia:** E se poden ves non sei tal vez Aurelio você pode coordinar con con Igor e con Masuki non e ter un pouco avisado dos tres frentes de traballo a fronte de Bos e o frente de Igor de Sergilin e o que estáando Masuki como caso de teste para Lupemos una conversa sobre os tres casos e ver un poco como coordenar

**Aurelio Saraiva:** Perfeito.

**Ricardo Forcano Garcia:** No.

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** Assim.

**Eduardo Maçan:** eu ia comentar que eu tava, eu tive essa conversa com o Igor também, porque eu acho que é tanto Co?

  
  

### **00:38:44**

  

**Eduardo Maçan:** o loop quanto o conceito de self healing, são duas coisas muito próximas e muito aplicáveis dentro do da do Catele, especialmente quando a gente pluga isso. E eu já vi algumas outras empresas do mercado fazendo experimentos e dando bons resultados, plugando isso no data doog por uma most análise, por amostragem do dat dog, identificação até de situações que ainda não são um problema, mas sei lá, de repente é uma análise que identificou uma progressiva

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** degradação em um serviço. Eh, e isso já se é sinalizado antes de uma de se tornar um uma quebra, né? E aí realmente o Igor ele tava muito mais voltado no vamos pegar os tickets que estão abertos em eh para N1 e vamos tentar fazer automação a partir desses tickets. Acho que é bastante válido também como ponto de partida, mas deveria ser uma coisa muito rápida e superficial e a gente deveria perseguir essa coisa um pouco mais envolvida no na

**Aurelio Saraiva:** É, eu tô na etapa final,

**Eduardo Maçan:** automação.

**Aurelio Saraiva:** né? Então assim, na execução já, né? Então aí a gente tem vários input aqui que estão gerando dados que a gente precisa jogar lá,

  
  

### **00:39:59**

  

**Eduardo Maçan:** Exato.

**Aurelio Saraiva:** né?

**Fabricia Doria:** Boa. Um último comentário que eu esqueci de falar eh para compartilhar aqui dentro do escopo que foi definido de handover das engenharias ali para N1, N2, eh a gente conseguiu chegar em 45% do escopo do handover ali dos processos, tá? Então, a gente revisitou o que precisa fazer ali dentro do dos 29 processos que tem e a gente conseguiu chegar em 45% e agora a gente viu uma previsão ali pra gente até novembro conseguir fechar esse escopo de handover, tá? Desse trabalho realizado até agora, uma estimativa foi de aproximadamente 500 horas de trabalho das engenharias. Então, vou compartilhar ali no nosso canal do comitê eh mais informações, tá? Mas eh acredito que agora a gente conseguiu engrenar no processo de fazer, né? a gente pegou alguns processos mais complexos, outros são um pouco mais simples, mas o que tá buscando se fazer já é revisar o processo e buscar automação em cima disso, até para também não gerar dependência de pessoas de operações para isso. Então assim, só para trazer um pouquinho de números aqui do que já foi feito, tá?

**Ricardo Forcano Garcia:** Perfeito, perfeito. Então, fechamos aqui então. Boa semana,

**Fabricia Doria:** Obrigada,

**Ana Lucia:** Ciao.

**Fabricia Doria:** pessoal.

**Ana Lucia:** Ciao.

**Fabricia Doria:** Boa semana. Tchau, tchau.

**Ricardo Forcano Garcia:** então. Ah.

**Aurelio Saraiva:** Yeah.

  
  

### **A transcrição foi encerrada após 00:41:30**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr