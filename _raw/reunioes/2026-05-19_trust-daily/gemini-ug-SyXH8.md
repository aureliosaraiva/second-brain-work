# ð Observações  

 mai. 19, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MTlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?usp=drive_web&tab=t.qgk3u465hp1f) 

  
  

### Resumo

Discussão sobre otimização de infraestrutura, atualizações de SDKs e processos de integração entre sistemas e equipes.  
  
**Gestão de arquitetura técnica**  
Equipe decidiu evitar soluções de variáveis de ambiente que sobrecarreguem o MongoDB ou backend. Atualizações de SDKs em produção foram confirmadas como responsabilidade contínua da equipe.  
  
**Desenvolvimento e manutenção SDKs**  
Implementado suporte a novos hostnames para o SDK da Unico após falhas em staging. Rotinas de manutenção periódica de versões foram estabelecidas para garantir estabilidade operacional.  
  
**Estratégia de testes integrados**  
Equipe realizará testes em ambiente de Trust e infraestrutura própria. Colaboração com Unidades de Negócio permanece focada apenas em validações finais para otimizar entregas.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Criar spike SDKs: Criar card de spike para analisar a solução futura referente ao uso de SDKs múltiplos no projeto.
  - \[Gustavo Akira Uekita, Luiz Morais\] Definir backlog SDKs: Conversar com o Guilherme para definir se o item de SDKs múltiplos deve ser incluído no backlog ou apenas anotado.
  - \[Guilherme Malinski\] Mapear nova arquitetura: Agendar reunião com Aurélio para mapear a estratégia de arquitetura e a nova política de consulta de resultados.

  
  

### Detalhes

  - **Gestão de múltiplos SDKs**: Discussão sobre a necessidade de lidar com múltiplos SDKs (Software Development Kits). Gustavo Akira Uekita planeja abrir um \*card\* de \*spike\* para definir uma solução futura, evitando problemas caso a situação escale, concordando que o método atual funciona temporariamente ([00:00:00](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.25gfq6kyd55k)).
  - **Arquitetura e leitura de variáveis de ambiente**: Luiz Morais sugeriu um método dinâmico para leitura de variáveis de ambiente via prefixos, visando a automação para novos \*hosts\*. Gustavo Akira Uekita e Luiz Morais discutiram os riscos de sobrecarga (\*overhead\*) de infraestrutura ao buscar dados no \*backend\* ou banco de dados, decidindo evitar soluções que sobrecarreguem o \*backend\* ou o MongoDB ([00:01:35](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.ff9uxgsvomau)).
  - **Gestão do backlog**: A equipe discutiu a importância de não inflar o \*backlog\* com itens hipotéticos de longo prazo. Gustavo Akira Uekita e Luiz Morais planejam consultar Gu sobre a necessidade de registrar certas tarefas, buscando equilibrar o que é essencial para o momento e o que deve ser mantido como referência para o futuro, evitando o descarte desavisado de tarefas como ocorreu anteriormente com o componente KTLO ([00:03:38](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.kzxeexqt9z9x)).
  - **Atualizações de SDKs e responsabilidades**: Gustavo Akira Uekita pontuou que atualizações de SDKs em produção são responsabilidade da equipe, mencionando o caso específico do SDK da Unico. Foi debatida a distinção entre desenvolvimento de novas funcionalidades e sustentação de sistemas já entregues, com Luiz Morais mencionando a experiência anterior de governo como referência de simplicidade ([00:05:25](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.9xwy9fahdmtd)).
  - **Status de ADR e migração de componentes**: Luiz Morais informou que o \*card\* de \*Decision Record\* (ADR) foi movido para \*Done\* devido à demora nas revisões, e o \*card\* de \*spike\* para migração do \*BFF\* para \*Custom Journey Widget\* está em revisão desde o dia 15, com previsão de conclusão até o fim do dia ([00:06:27](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.vxs38njci6si)).
  - **Remoção de widgets de teste e renomeação de biometria**: Luiz Morais está trabalhando na remoção de \*widgets\* de teste criados pelo orquestrador de biometria e na normalização da captura biométrica. A tarefa envolve mais de 100 arquivos no aplicativo e no \*BFF\*, e Luiz Morais está fragmentando o \*Pull Request\* (PR) para facilitar a revisão ([00:07:31](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.dqddlldawb82)).
  - **Atualização do SDK da Unico e limitações de hostname**: Gustavo Akira Uekita implementou o suporte a novos \*hostnames\* para o SDK da Unico, destacando que essa complexidade é uma exigência de segurança da própria Unico. A atualização foi bem-sucedida, mas exigiu testes em \*Trust\* e nas Unidades de Negócio (BUs) para garantir a funcionalidade ([00:09:03](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.twadtj3w49w3)).
  - **Estabilidade em ambiente de homologação (staging)**: Gustavo Akira Uekita relatou que o SDK estava falhando em \*staging\* devido à falta de atualizações de versões menores (\*minor\*) e correções (\*patch\*). Após a atualização, o sistema voltou a funcionar, reforçando a necessidade de uma rotina de manutenção periódica dos SDKs durante o desenvolvimento ([00:10:17](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.81s9mhg980dy)).
  - **Integração com time de fraude e Verify AI**: Gustavo Akira Uekita está colaborando com o time de fraude para incluir campos adicionais nos eventos, atendendo a requisitos para a análise de documentos não estruturados via \*Verify AI\*. O objetivo é permitir que o \*Decision\* e o \*Crio\* tomem decisões baseadas nesses novos dados ([00:10:17](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.81s9mhg980dy)).
  - **Refinamento de tarefas de biometria**: Thiago Lobo Da Silva detalhou o refinamento do \*rate limiting\* e cotas de biometria, reduzindo o número de tarefas de 14 para 6. Foi aberto um \*Pull Request\* para a persistência em infraestrutura, com planos de avançar para a parte de cotas e \*rollout\* após a revisão dos colegas ([00:13:22](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.15pu5h67qw00)).
  - **Estratégia de arquitetura para documentos**: Guilherme Malinski está coordenando com Gustavo Nolasco e Flávio a criação de um \*driver\* na Crio. Guilherme Malinski pretende realizar uma reunião com Aurélio para alinhar a nova estratégia de arquitetura, onde o componente terá domínio de uma política segmentada por tipo de documento (renda, residência, matrícula) para disponibilizar resultados, evitando que cada consulta precise construir sua própria lógica ([00:15:00](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.yvx51isf4lew)).
  - **Testes integrados e colaboração com BUs**: A equipe discutiu se deveria assumir a responsabilidade total pelos testes integrados. O consenso, validado por Henrique Luiz Sousa, Gustavo Akira Uekita e Luiz Morais, é que a equipe deve realizar os testes no ambiente de \*Trust\* e infraestrutura própria, mantendo a colaboração com as BUs para validações finais, evitando gargalos e otimizando o tempo de entrega ([00:16:05](https://docs.google.com/document/d/1vFeP1UAUxS3FWfYOMl_CCMvq3-WNwn4N7zpug-SyXH8/edit?ouid=108913238464406425154#heading=h.2dnw0k2o5fmh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=jCxIyfGywk-tP0LQpVtMDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 19 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Так.  
**Thiago Lobo Da Silva:** Olá, bom dia.  
**Luiz Morais:** Bom dia, Thagão. Beleza,  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Neymar foi convocado, né?  
**Thiago Lobo Da Silva:** Pois é,  
**Luiz Morais:** Sabe se Vitor eh Vinícius Júnior foi, eu não não lembro.  
**Thiago Lobo Da Silva:** foi, foi,  
**Gustavo Akira Uekita:** Pá,  
**Thiago Lobo Da Silva:** foi colocado também.  
**Luiz Morais:** Dia bom dia.  
**Gustavo Akira Uekita:** pá. Bom dia, pessoal.  
**Thiago Lobo Da Silva:** E aí,  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** ó, o cara no presencial aí.  
**Luiz Morais:** Biação.  
**Gustavo Akira Uekita:** Persa, né, pessoal? Nossa, vocês viram que a único falou que não vai ter jeito mesmo. Vamos, vamos ter que viver com SDK múltiplos. Então, eh, eu vou abrir um card de spike pra gente pensar melhor na solução pro futuro, tá? Por enquanto duas SD Kis, aquele método dá certo sim, mas eu vou só criar o C spike pra gente não perder esse de vista. Caso a caso isso escale não vai ser muito legal.  
**Luiz Morais:** Provavelmente vai ser uma rei.  
**Gustavo Akira Uekita:** Ah, tudo bem,  
   
 

### 00:01:35

   
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** não tem problema. Mas aí, mas aí a gente tem que pelo menos deixar um pouquinho bonitinho, né? daquele jeito não tá  
**Luiz Morais:** tava pensando naquele método que você criou.  
**Gustavo Akira Uekita:** muito  
**Luiz Morais:** A gente poderia criar eh com prefixos específicos, por exemplo, shell,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** shell, não sei o quê.  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** E aí aquele método ler a env pelo prefixo ser de uma forma dinâmica,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** de uma forma que quando nós criarmos novos hosts, ele já lê automaticamente, né?  
**Gustavo Akira Uekita:** Pode ser. a gente tem que a gente tem que pensar nessas pra gente deixar ã coisas no back também, porque eh adicionar cargo não acho que seria muito inteligente da nossa porte e também adicionar mais collection também não seria porque a gente vai ter que fazer a migração, a migração de mongo para p, né? Então,  
**Luiz Morais:** É como isso muda.  
**Gustavo Akira Uekita:** achei  
**Luiz Morais:** muda pouco. Eh, como isso muda pouco e também a gente colocar isso no back, a gente vai aumentar o overhead de infra porque vai fazer requisições, vai lá no back, vai lá no banco, toda vez vai ter quear isso.  
   
 

### 00:02:46

   
**Luiz Morais:** A gente pode até colocar kef,  
**Gustavo Akira Uekita:** sim,  
**Luiz Morais:** né? Mas a gente vai criar algo  
**Gustavo Akira Uekita:** não.  
**Luiz Morais:** muito  
**Gustavo Akira Uekita:** A gente vai criar overhead em heads e no mongo. Não faz muito  
**Luiz Morais:** a Zends. Tá bom,  
**Gustavo Akira Uekita:** sentido.  
**Luiz Morais:** só fazer aquele método reconhecer novas ends e aí passar conforme passar esse d conforme a ENV,  
**Gustavo Akira Uekita:** A gente tem que ver, na verdade,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** qual é o padrão de hosts também, né? Porque se a gente for ver que só vai ter dois tipos de host e todas as experiências agora vão estar em appccreditos.com, a gente tá se preocupando à toa e também.  
**Luiz Morais:** É, você não pode overir,  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** A gente não pode se preocupar com o futuro que talvez não chegue.  
**Luiz Morais:** Por enquanto a gente resolve.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** A gente pode deixar só no backlog aí, mas com isso agora,  
**Gustavo Akira Uekita:** sim. A gente deixa, a gente deixa no backlog que nem imigração,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** tá aí, um monte de coisa tá em backlog a gente  
   
 

### 00:03:38

   
**Luiz Morais:** É. ou então nem deixar,  
**Gustavo Akira Uekita:** ataca.  
**Luiz Morais:** porque senão a gente vai acabar deixando muitas coisas assim no backlog, ele vai ficar inchado, difícil de achar coisas  
**Gustavo Akira Uekita:** É, também tem esse ponto. Ah, vamos conversar com o Gu aí.  
**Luiz Morais:** realmente,  
**Gustavo Akira Uekita:** que o Gu fala pra gente se a gente coloca no backlog ou se a gente deixar anotado ou deixar anotado com ele e a gente e talvez ele vê uma hora de colocar no backlog precisar, né? Se a gente sem a  
**Luiz Morais:** eu vou falar com ele. Perfeito. Mas ao meu ver, eu acho que deixar no backlog são coisas que a gente precisa fazer,  
**Gustavo Akira Uekita:** necessidade.  
**Luiz Morais:** mas não pode fazer agora, né? É coisas que talvez a gente possa fazer, talvez seja melhor nem  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** colocar.  
**Gustavo Akira Uekita:** É, é bom a gente, é bom a gente dosar, né, o que a gente coloca no backlock. Teve uma época que tr a gente colocava qualquer coisa que a gente pensava em backl era legal,  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** mas bagunçava bastante realmente.  
**Luiz Morais:** vi que o do de KTLO lá de component cancelou algumas dessas caras que a gente tinha colocado no backlog  
   
 

### 00:04:31

   
**Gustavo Akira Uekita:** H,  
**Luiz Morais:** para depois se der tempo fazer. Eu acho que devia tá achando que tava meio inchado já o  
**Gustavo Akira Uekita:** o que é o que é bem triste por causa que tinha muita coisa anotada  
**Luiz Morais:** back.  
**Gustavo Akira Uekita:** ali que a gente vai ter que fazer. Graças a Deus eu tenho anotado tudo, mas tipo,  
**Luiz Morais:** Achoada não esc não.  
**Gustavo Akira Uekita:** eh, eles podiam ter avisado um pouquinho também, né, que eles iam cancelar, a gente anotava tudo que tava lá. Tá. E a gente voltava pro backlog de trash.  
**Erika Miwa Takahama:** Mas a gente que puxaria seria eles mesmos.  
**Gustavo Akira Uekita:** Uma hora a gente a uma hora a gente vai puxar.  
**Luiz Morais:** É, é porque aização tá trazendo as coisas importantes,  
**Gustavo Akira Uekita:** Uma hora a gente vai ter que puxar.  
**Luiz Morais:** mas são coisas que uma hora vai precisar.  
**Gustavo Akira Uekita:** Sim. Tipo migração da íris. Tava lá escrito, mas a gente vai precisar uma hora a gente vai precisar  
**Erika Miwa Takahama:** Entendi.  
**Gustavo Akira Uekita:** puxar.  
**Erika Miwa Takahama:** Não é muito tipo débito técnico, digamos assim, né?  
   
 

### 00:05:25

   
**Erika Miwa Takahama:** É mais uma questão de atualizações mesmo.  
**Gustavo Akira Uekita:** Sim, sim. que é uma coisa que a gente divide com eles, né? Por exemplo, atualizações de SDK, responsabilidade de components, mas atualizações de SDKs que já estão em produção. por exemplo, a atualização do SD cada único, quem tá fazendo é a gente,  
**Thiago Lobo Da Silva:** O  
**Gustavo Akira Uekita:** tanto que eu tenho PR aberta,  
**Erika Miwa Takahama:** É, faz sentido.  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** mas tipo assim,  
**Erika Miwa Takahama:** No.  
**Gustavo Akira Uekita:** tudo que for de produção e que represente algum tipo de impacto para esteiras, né, eh, tecnicamente é de componente.  
**Luiz Morais:** No governo tinha dois conceitos que era mais fácil, que era bem simples de entender, a sustentação, quando a aplicação já foi desenvolvida, precisa ser mantida e desenvolvimento mesmo,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** que é quando ela não foi eh entregue ainda à primeira versão.  
**Gustavo Akira Uekita:** Cara, aqui é meio subjetivo às vezes, mas a ideia é a mesma. A ideia é a mesma. Às vezes tem alguma coisa ou outra que a gente vai compartilhando, né? Mas a ideia em si é a mesma coisa.  
   
 

### 00:06:27

   
**Gustavo Akira Uekita:** Bora para pessoal. O Henrique não vai conseguir entrar.  
**Luiz Morais:** Não.  
**Gustavo Akira Uekita:** Eu vou compartilhar aqui.  
**Luiz Morais:** Opa.  
**Gustavo Akira Uekita:** Não, deixa aí. Po, pode  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** ficar  
**Luiz Morais:** beleza. Eh, eu já adquiri ordem mesmo. A última vez,  
**Gustavo Akira Uekita:** mais, cara. Так.  
**Luiz Morais:** a última vez eu comecei do Thagão. Vou começar no meu aqui do outro. Ah, deixar só essas aqui. Eu esse card do ADR aqui eu coloquei para Don para não ficar ocupando aqui com review, porque eu vi lá que os ADRs demoram semanas para serem revisados. Então vamos ficar ocupando aqui. Já tirei esse card do Spike de migração do BFF para custom Journey Widget. Ela já está em review desde o dia 15. Eu vou deixar até o final do dia. Se eu vi que não tem comentário,  
**Thiago Lobo Da Silva:** Ja.  
**Luiz Morais:** se até o final do dia não tiver, eu já vou mover paraa Don também. Mas a gente até discutiu em pós dele. Já tô puxando até uns cardzinhos.  
   
 

### 00:07:31

   
**Luiz Morais:** Eh, aí peguei, como eu falei, tô puxando os cards. Esse daqui é o primeiro que é de remoção do remoção do widt de teste que foi criado para teste, não por nós, pela equipe lá do do orquestrador de biometria e normalização do biometric capture para ficar como biometria mesmo, já que a gente tá criando BFF, senão a gente vai criar muito retrabalho depois. Ah, parecer algo simples pelo título, mas envolve mais de 100 arquivos aqui. Já eu já estou preparando o PR, só quebrando aqui para não ficar muito difícil, eh, cansativa a revisão.  
**Gustavo Akira Uekita:** Lembrando que isso é tanto do app como do BFF que do client que já foi criado,  
**Luiz Morais:** Além  
**Gustavo Akira Uekita:** né? Então por isso que vai dar mais de 100 arquivos do pessoal. Так.  
**Luiz Morais:** exato, exato. Ah, é deletar aquele o o app e o BFF de biometria e renomear barra reconfigurar aquele de biometria que já tem o front e o package para ficar esperando para colocar o BFF e conectar ele. Ah, fora isso, eu fiz revisões, né? revisão municipal do Thago. Depois PR teve PR do teve bastante PR, teve do Akira, teve o Gabriel do Aurel documents.  
   
 

### 00:09:03

   
**Luiz Morais:** Aí tô pausei para ver o do Thiago agora e depois focar nas minhas tesques. Da minha parte era isso, não tenho pós day.  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** Próximo aqui, né?  
**Gustavo Akira Uekita:** Ã, eu ontem fiz a questão do adicionar novo STK, que host name para Único, já tá em já tá em produção. Ah, que a gente decidiu que pelo host name a gente ia mover o tipo de SDK aqui, né? Então, cada SDK aqui é ligado a um hostin name. O que o que é uma coisa da Único, tá pessoal? Não é uma decisão nossa, é uma é uma limitação da Único por questões deles mesmos que eles falaram de segurança, de padronização.  
**Luiz Morais:** um alter de nir deles,  
**Gustavo Akira Uekita:** A a é um é um overdes,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** mas a gente tem que seguir por e é aumenta,  
**Luiz Morais:** aumentar segurança, mas acaba aumentando só a complexidade mesmo.  
**Gustavo Akira Uekita:** aumenta a complexidade do nosso lado. A gente teve que fazer algumas alterações em relação a isso, além de isso dificultar os nossos testes, tá? Porque a gente tem que testar tanto do lado de Trust quanto do lado das BU em si.  
   
 

### 00:10:17

   
**Gustavo Akira Uekita:** Então a gente tem que sempre pedir paraa BU ir lá testar para ver se tá funcionando. Ã, que agora tá funcionando, eu acho. Eu só tô pedindo pro time de benefício da testar lá do consignado. Eh, mas dessa tarefa é isso. Só que essa tarefa também já levantou outro ponto. A gente ã o SDK em stage começou a não funcionar mais. Não tava funcionando ontem. eu tive que fazer alguns testes, não tava funcionando tanto em Trust quanto em eh em benefits. O que que acontecia? O SDK tinha uma uma atualização que a gente não tinha feito, na verdade, algumas eh quando eu falo algumas já tinha uma minor e quatro pets. Então a gente tem que a gente tinha a gente tem que colocar uma rotina pra gente ficar atualizando esses SDKs quando a gente tá fazendo desenvolvimento. Eh, depois de atualização,  
**Guilherme Malinski:** Ha.  
**Gustavo Akira Uekita:** o SDK voltou a funcionar, tudo tá tudo, tá tudo certinho. Além disso, eu tô fazendo algumas análises em relação a tanto que a Érica pediu quanto da própria comprabante de residência, tá? Quanto, tô fazendo também algumas análises em relação à CAF, que o Gui tava conversando junto com o time de fraude, que eles vão precisar de algumas campos adicionais lá no evento para que estejam indecí e indecí mande para pra  
   
 

### 00:11:47

   
**Gustavo Akira Uekita:** parte para te decim para pro crio. tinha esqueci o nome da do cri falar transúnion. Ã, eles precisam desses campos para tomar decisão em relação a documentoscopia de documentos não estruturados, né, que é o verify AI. Então, eu já criei essa tarefa, tô fazendo só as últimas anotações nela para colocar em tudo. Beleza? E tá em PR, atualização do SDK único, já foi testado em stage. Já coloquei até os os logs que o Luiz pediu também. de verificação, que é aquela idade de host name para verificar se tá pegando certinho. Eu coloquei lá também os logs. Eh, de resto é isso. Eu vou voltar para esse componente de residência hoje, eu acho. Eu acho, se nada ocorrer demais, não único e e não explodir nenhuma bomba hoje. Esperamos isso.  
**Thiago Lobo Da Silva:** Beleza. Do meu lado, ontem a gente teve o refinamento, né, da do rate lead rate limiting daí da da cotas da biometria. A gente refinou bastante coisa ali da das alterações que havíamos feito do spike que o a Kira fez aí.  
   
 

### 00:13:22

   
**Thiago Lobo Da Silva:** E aí a gente conseguiu eh diminuir aí, granularizar menos as tarefas de 14, ficou seis. Eu também seguindo a dica do Luiz aí, alterei a as os títulos, né, para algo mais alto nível. Essa primeira aí de persistência em infraestrutura, ã, tá o PR aberto, a gente conseguiu colocar toda a onda um ali dentro do de um PR só. esperar o review de vocês e aí sim, se tiver tudo certo, a gente vai eh passo para T2 ali que é fecha Aí rapidinho, Luiz, a de cota e rollout, né? Depois da persistência em infraestrutura, mas sem impedimentos. Acho que tá rolando bem.  
**Gustavo Akira Uekita:** Eu  
**Thiago Lobo Da Silva:** Eu conto com review de vocês lá também.  
**Gustavo Akira Uekita:** só coloquei no comentário lá, tá, Thaago?  
**Thiago Lobo Da Silva:** Eu vi de fato tava snack snake case, né? Eu coloquei modela.  
**Gustavo Akira Uekita:** No.  
**Luiz Morais:** Boa.  
**Thiago Lobo Da Silva:** sem dele do meu lado.  
**Luiz Morais:** Então fechou, né? E Érica querem falar alguma coisa desses cargos aqui? A gente entra em po dele aqui rápido.  
**Guilherme Malinski:** Eu falei com o com o Gustavo Nolasco e com o Flávio ontem para conversar um pouco sobre a criação do driver da certa lá na crio.  
   
 

### 00:15:00

   
**Guilherme Malinski:** E aí, eh, eu vou puxar uma agenda com o Aurélio também, porque eles estão com uma estratégia paraa nova arquitetura, onde o nosso componente, ele vai ter o domínio de uma política também para consultar e disponibilizar o resultado, sabe? Não vai ser tipo a construindo o seu próprio para consultar o resultado. Eu quero entender como que vai ser, tá? Então eu vou puxar uma agenda só para ver que que a gente tem que mapear para construir assim do jeito que a galera  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** já espera, tá? Então eu devo puxar aqui só pra gente discutir um pouco mais. Eu falei ontem 5:30, então não deu tempo de repassar nada, tá? Mas daí eu marco aqui só pra gente ver lá qual que é a proposta e ver se é o que o Gustavo me apresentou ontem, tá? que para documentos não estruturados vai ter uma política segmentada aí de acordo com o documento, né? Então, documento de renda, residência, matrícula, enfim. Tá? É, mas é só para eu entender lá como que a que o Aurélio comentou, só para eu não confundir as coisas também, porque tá tá bem bagunçado algumas coisas aqui, mas depois eu marco ali, a gente conversa lá.  
   
 

### 00:16:05

   
**Luiz Morais:** Massa. Se a gente puder consultar vai ser ficar ótimo,  
**Guilherme Malinski:** Belê.  
**Luiz Morais:** porque hoje é um ponto cego, né?  
**Gustavo Akira Uekita:** Biraz  
**Luiz Morais:** Teve aquela questão lá entre decision e transúion que a gente não podia fazer nada porque o pessoal do lado tava pegando o campo. A gente podendo consultar aqui vai ser melhor pra gente fazer algum trobochute e ficar mais ativo em situações de implementando aí a política top.  
**Guilherme Malinski:** Beleza. É isso.  
**Luiz Morais:** Eh, eu até disse que após dele, pessoal, mas algo rápido que eh já baseado no que eu ainda trouxe do teste aí, que tinha que ficar pedindo a ABU para fazer o teste. Eh, primeiramente, eh, eu não lembro se tem documentação pra gente mesmo fazer teste. Vocês acham que tem alguma limitação? Porque acho que a prática boa seria a gente adotar, a gente mesmo ter recursos para nós fazermos o teste integrado, né? E aí nos nossos testes de stage, toda entrega nova, a gente mesmo já incluir o teste de stage, tanto o teste nosso, nosso MFE, quanto teste integrado ao fluxo da  
**Gustavo Akira Uekita:** É, é que assim,  
**Luiz Morais:** BU.  
**Gustavo Akira Uekita:** a gente tem eh diferente for ficar responsável, né, por essa parte, a gente vai ter que ter conhecimentos internos do que acontece na BU, né?  
   
 

### 00:17:21

   
**Gustavo Akira Uekita:** por exemplo, a gente tem questões diferentes em alto do que a gente tem benefícios, os processos são diferentes, eh os tipos de documentoscopia também são diferentes. Então é uma coisa interessante, mas não sei se vale o esforço, sabe? Tipo, a  
**Luiz Morais:** produtivo a gente continuar eh interagindo com eles mesmos.  
**Gustavo Akira Uekita:** gente  
**Luiz Morais:** A gente fazer é importante, né? Porque, por exemplo, nesse último aí a gente fez só o teste nosso. Aí teste com ABU, a gente pegou novos desafios. É importante que a gente faça, mas eh pelo que você tá falando aí, é recomendável fazer, mas eh em conjunto com eles, né?  
**Gustavo Akira Uekita:** é melhor fazer em conjunto com eles também, porque a gente pode falar para com múltiplas be mais rápido, né? Porque, por exemplo, se a gente tirar tempo da gente para fazer os testes, a gente vai ter que parar uma hora para fazer os testes na esteira de benefício, vai ter que fazer na esteira de alto, vai ter que fazer. Então são a gente teria que se dividir mais, né? Ã, mantendo um o padrão de fazer o teste em trust primeiro, depois a gente pedir pras BUUS, a gente já pode meio que calcular o esse tempo, né, que é adicional que as BU vão ter que fazer, a gente vai ter que pedir, etc.  
   
 

### 00:18:30

   
**Gustavo Akira Uekita:** a gente pode combinar com as BUUS também, entregas críticas, elas ajudarem a gente, né? H, como a gente faz sem assim, ou a gente pode realmente prender os fluxos das BU, só que isso vai demandar o tempo de uma curva de aprendizado primeiro, né, que a gente teria que aprender quais são os fluxos, como criar leads, como entrar nas esteiras, os outros passos da esteira até chegar no nosso, por exemplo, que em benefício a gente tem o OTP antes, a gente tem outras questões, né,  
**Luiz Morais:** Че?  
**Gustavo Akira Uekita:** que aí são mais conhecimento da própria esteira do que realmente ente do nosso da do nosso componente dentro do fluxo.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Que que vocês acham,  
**Luiz Morais:** Então,  
**Gustavo Akira Uekita:** gente?  
**Henrique Luiz Sousa:** Eu concordo.  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** teoricamente  
**Henrique Luiz Sousa:** teoricamente, uma vez que a gente valida o nosso componente dentro de uma experiência,  
**Gustavo Akira Uekita:** não  
**Henrique Luiz Sousa:** não deveria ter um comportamento diferente em outras experiências, né? Então, eh, vale sim a gente validar no nosso,  
**Gustavo Akira Uekita:** várias.  
**Henrique Luiz Sousa:** na nossa infraestrutura e pedir apoio das outras BU na nessa validação.  
   
 

### 00:19:40

   
**Henrique Luiz Sousa:** Só que a gente não pode deixar que isso nos atrase por muito,  
**Gustavo Akira Uekita:** frase quando a  
**Henrique Luiz Sousa:** atrase muito, tome muito tempo, né? Então, quando a gente tem planejado um tempo, um tempo que permita esperar por eles,  
**Gustavo Akira Uekita:** gente  
**Henrique Luiz Sousa:** legal, mas a gente tem sempre que olhar, conciliar, né, o prazo de entrega com tempo ali de validação deles.  
**Gustavo Akira Uekita:** que você acha, Thagão?  
**Thiago Lobo Da Silva:** Concordo. Podemos seguir  
**Luiz Morais:** Boa. Então,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** todo mundo tá concordando que os testes estejem eh vai pedir junto  
**Thiago Lobo Da Silva:** nessa.  
**Luiz Morais:** a validação da BU, mas não necessariamente a gente mesmo fazer paraa gente não gastar muito tempo, né? Perfeito. Opa, acho que acabou, né?  
**Gustavo Akira Uekita:** Hum. Boa, pessoal. Mais alguma coisa? Então é isso, pessoal. Um bom dia, um bom trabalho para vocês e um bom almoço.  
**Luiz Morais:** Valeu, pessoal. Até mais.  
**Thiago Lobo Da Silva:** Valeu, pessoal.  
**Luiz Morais:** Eu não.  
**Thiago Lobo Da Silva:** Tamos junto.  
   
 

### A transcrição foi encerrada após 00:20:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr