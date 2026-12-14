# **ð Observações**  

 out. 29, 2026

## **Julia / Aurelio**

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Julia / Aurelio](https://calendar.google.com/calendar/event?eid=MjVwYTFzZG5ua3JzNjBhbDMyYTFpZDVqY2YgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?usp=drive_web&tab=t.lqwxa6nij0xq) 

  
  

### **Resumo**

Apresentação do fluxo do GitHub Analyzer com debates sobre migração e automação.  
  
**Fluxo do GitHub Analyzer**  
Validação de requisitos e aprovações alinhadas com a matriz de governança.  
  
**Reestruturação com ADR19**  
Repositórios migrados para squads específicas com validação integrada no Backstage.  
  
**Estratégia de Automação**  
Centralização de controles automatizados para reduzir gargalos operacionais na FinTech.

  
  

### **Decisões**

## **Alinhada**

  - **Propriedade de repositórios vinculada a squads** Os repositórios passam a pertencer diretamente a um squad, exigindo que o codeowner do repositório seja idêntico ao responsável registrado no catálogo.
  - **Consulta ao Backstage para validação de alçadas** O analisador de pull requests passará a consultar o Backstage para determinar a tribe e os níveis de alçada, eliminando a gestão manual de grupos no GitHub Teams.
  - **Restrição de aprovações humanas a sistemas críticos** Apenas aplicações reguladas, críticas ou tier zero manterão travas de aprovação humana, permitindo automação total nos demais repositórios da Fintech.

  
  

### **Próximas etapas**

  - \[Julia Campos Torres Lage\] Compartilhar fluxos: Compartilhar o link contendo o detalhamento técnico dos três fluxos do Gem para consulta de Aurélio.
  - \[Aurelio Saraiva\] Atualizar repositórios: Realizar a atualização da nomenclatura de grupos e coders em todos os repositórios como parte da implementação da DR19.
  - \[The group\] Aguardar estabilização: Aguardar a estabilização do novo fluxo de governança e DR19 antes de iniciar a migração dos repositórios da tribo Fintec para o modelo Gem.
  - \[Julia Campos Torres Lage\] Investigar Bia: Avaliar o impacto da ferramenta Bia na identificação de repositórios críticos da Fintec. Analisar a viabilidade de manter ou remover validações humanas nesses locais.
  - \[Julia Campos Torres Lage\] Testar delegação: Validar a configuração do processo de delegação conforme planejado. Verificar o funcionamento antes da implementação definitiva.

  
  

### **Detalhes**

**Visão Geral do Fluxo de Mudança e Verificações do GitHub Analyzer**: Julia Campos Torres Lage apresentou o fluxo de mudanças (GMUD) baseado nos checklists do GitHub Analyzer, explicando que o mecanismo valida requisitos como mudanças emergenciais, planejadas ou não planejadas, exigindo aprovações de pares e lideranças (engenheiro líder, STF ou manager) conforme a matriz da ADR8 ([00:01:12](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.hylxk9vh5ufk)). Aurelio Saraiva e Rodrigo Silva De Carvalho debateram sobre como o sistema automatizado contabiliza essas aprovações e alinharam o entendimento técnico do processo implementado na SCD ([00:03:06](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.ky1in0m6scrc)).

-----

**Obstáculos na Migração para a FinTech e Limitações dos Grupos de Aprovação**: O principal problema levantado por Julia Campos Torres Lage foi o impedimento para iniciar a migração dos times de Rodrigo Silva De Carvalho para a FinTech devido à estrutura de tribo com múltiplas squads, onde duas lideranças ficavam no mesmo grupo do GitHub, gerando sobreposições em aprovações cruzadas ([00:05:30](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.8048pdiz7qlc)). Para contornar ausências e mitigar esse cenário, Julia Campos Torres Lage desenvolveu um fluxo de delegação temporária integrado via formulário no Jira e N8N, que realiza varreduras e gerencia a inclusão e remoção de pessoas nos grupos do GitHub com base em datas de início e fim ([00:06:31](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.a85rkolkgemr)).

-----

**Impactos da ADR19 e Reestruturação de Repositórios por Squads**: Aurelio Saraiva apresentou a ADR19, detalhando que os repositórios passarão a pertencer a squads específicas em vez de tribos genéricas, e que os proprietários de código (\*code owners\*) deverão corresponder rigorosamente aos responsáveis cadastrados no Backstage ([00:09:41](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.gdsd9qoa7e44)). Aurelio Saraiva destacou que o projeto de recursos do catálogo validará hierarquias e impedirá que um usuário pertença a múltiplas squads ou atue como STF em tribos diferentes, permitindo que o GitHub Analyzer consulte o nível de senioridade diretamente no Backstage no momento da avaliação de pedidos de pull ([00:11:58](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.j3dfscmr2uk5)) ([00:14:57](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.gsvty4hjq5tc)).

-----

**Refinamento do Fluxo de Delegação Temporária e Rastreabilidade**: Rodrigo Silva De Carvalho ponderou sobre a necessidade de manter o fluxo de delegação para cobrir ausências prolongadas, como férias ou licenças, evitando sobrecarregar as lideranças da tribo ([00:16:59](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.xxfz6793tus4)). Aurelio Saraiva sugeriu que a inclusão temporária de substitutos nas squads possa ser feita diretamente por meio de registros auditáveis ou integrações com o Jira, dispensando a criação excessiva de pedidos de pull burocráticos, desde que haja rastreabilidade vinculada ao ticket ([00:21:43](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.dxc4m6h3zvi)) ([00:26:16](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.a5ylw0pc2o1h)).

-----

**Eliminação da Criação Manual de Grupos no GitHub com a Nova Arquitetura**: Discutindo a execução técnica da delegação, Julia Campos Torres Lage e Aurelio Saraiva alinharam que a etapa de criação manual de grupos no GitHub deixará de existir, pois o GitHub Analyzer consultará diretamente o Backstage para identificar a tribo e as lideranças correspondentes de forma transparente. Aurelio Saraiva confirmou que as pessoas perderão a permissão de gerenciar esses grupos manualmente no GitHub, centralizando o controle nas integrações automatizadas ([00:30:12](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.t1k9y4l0yzbl)) ([00:33:08](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.ubs4zn78jtr0)).

-----

**Estratégia de Esvaziamento da SCD e Automação na FinTech**: Aurelio Saraiva detalhou a estratégia de esvaziar a SCD — mantendo nela apenas componentes regulados e críticos exigidos pelo Banco Central, como o banquinho, rede RTM e serviços de pagamento — enquanto a FinTech adotará uma abordagem altamente flexível e automatizada ([00:33:52](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.jf4neepf2z2q)) ([00:39:36](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.ph2q2wkbrbc)). Diante do alto volume de produção (mencionando a métrica de 600 pedidos de pull produzidos em um mês), Aurelio Saraiva argumentou que o excesso de travas e aprovações humanas gera gargalos operacionais insustentáveis, defendendo que a Inteligência Artificial realize aprovações e mesclagens (\*merges\*) automáticas na FinTech, exceto em aplicações críticas de nível zero como o Cong ([00:35:59](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.s0ktcpy47rxs)) ([00:41:38](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.haq6ii3ic29h)).

-----

**Avaliação de Criticidade e Próximos Passos com Análise de Impacto de Negócio**: Julia Campos Torres Lage mencionou que investigará o apoio da Análise de Impacto de Negócio (BIA) e entrevistas conduzidas pelo time de privacidade e GRC para mapear repositórios críticos na FinTech, embora tenha apontado que a ferramenta ainda está em evolução agêntica ([00:37:46](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.qu36eisdv9wc)). O consenso foi seguir gradualmente com o apoio de lideranças, e Rodrigo Silva De Carvalho concordou em revisar a criticidade por níveis (\*tiers\*) para proteger aplicações essenciais como o sistema de preços (\*pricing\*) ([00:37:05](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.d449atpbjyit)) ([00:38:38](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.u49fs3ndfbj8)).

-----

**Cronograma de Implementação da ADR19 e Suporte Contingencial**: Aurelio Saraiva informou o cronograma de atualização, iniciando em duas semanas com a alteração dos proprietários (\*spec owners\*) e dos códigos proprietários (\*code owners\*), reconhecendo que a primeira semana poderá gerar instabilidade e um volume elevado de correções via pedidos de pull devido a cadastros desatualizados ([00:27:08](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.rb6ms9y9sny2)). Para evitar bloqueios operacionais durante a transição, Aurelio Saraiva colocou-se à disposição para aprovar manualmente os pedidos de pull necessários enquanto os times se adaptam ao novo modelo ([00:45:17](https://docs.google.com/document/d/1PPPRIcYFgLpz_96x1t9x8yNLR0AyNX41Zpit_S9o6q4/edit?ouid=108913238464406425154#heading=h.la047xrrawsv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=kChl7wP_qKazZXKzfn1aDxITOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 29, 2026

## **Julia / Aurelio - Transcrição**

### **00:01:12**

  

**Julia Campos Torres Lage:** E Aurélio, bom dia.

**Aurelio Saraiva:** Oi, Julia, tudo? Bom dia.

**Julia Campos Torres Lage:** Tá me ouvindo boa.

**Aurelio Saraiva:** Tô tô ouvindo você.

**Julia Campos Torres Lage:** Eh, eu abri aqui, vou eu vou eu coloquei o Rodrigo nessa agenda aqui, mas não sei se ele vai conseguir entrar porque ele tinha outras agendas com conflito,

**Aurelio Saraiva:** Uhum.

**Julia Campos Torres Lage:** mas se ele entrar porque eu compartilhei com ele, porque ele que tá à frente desse tema comigo,

**Aurelio Saraiva:** Não, tranquilo.

**Julia Campos Torres Lage:** tá?

**Aurelio Saraiva:** É, eu vi o invite dele ali, só que ele marcou como ia tentar vir, não é verdade?

**Julia Campos Torres Lage:** Isso é, você quer é assim, eu posso te explicar e daí você tirar as dúvidas ou se você quiser já tiver algo encaminhado que você queira me perguntar, aí é com você.

**Aurelio Saraiva:** Não, não pode me mostrar o processo aí, o que você tem aí,

**Julia Campos Torres Lage:** Beleza?

**Aurelio Saraiva:** porque eh eu tenho uma visão dele, mas não completa, né?

**Julia Campos Torres Lage:** Tá beleza. Eh, deixa eu compartilhar a tela aqui.

  
  

### **00:02:06**

  

**Julia Campos Torres Lage:** Eu tenho três fluxos aqui,

**Aurelio Saraiva:** Угу.

**Julia Campos Torres Lage:** mas eu acho que eh vou passar rapidamente para te explicar o fluxo eh completo. a gente tem o fluxo de eh o novo fluxo, né, que é o fluxo que pede ali os checklists, o checklist do GitHub Analyer. Então ele funciona assim, né, o currquest é aberto. Aí o analiser analisa se é na lista de repositórios regulatório dentro da SCD,

**Aurelio Saraiva:** Угу.

**Julia Campos Torres Lage:** se for, ele tem o label, né, do escopo regulatório, ele tem aqueles cheques do robô bank fácil, que aí vai validar eh se tem eh se for uma mudança emergencial, se ele tem o BOP, se a mudança comum, né, se é planejada ou não planejada, tem o plano de Hback. Eh, ele tem alguns cheques que tá dentro do GitHub Analy daí, eh, como Bom dia,

**Aurelio Saraiva:** Ô Rodrigo,

**Julia Campos Torres Lage:** Rodrigo.

**Aurelio Saraiva:** tudo bom?

**Rodrigo Silva De Carvalho:** Ola aí. Bom dia.

**Julia Campos Torres Lage:** Bom,

  
  

### **00:03:06**

  

**Aurelio Saraiva:** Tá me dando um overview aqui do Gem,

**Julia Campos Torres Lage:** com base,

**Aurelio Saraiva:** tá?

**Julia Campos Torres Lage:** é aí com base nisso é onde é decidida as aprovações, que é com base naquela matriz que foi decidida na DR8. Então, se ela for não planejada e planejada, ela exige um par e um líder. E se ela for emergencial, ela vai exigir uma aprovação eh de de manager.

**Aurelio Saraiva:** Tá.

**Julia Campos Torres Lage:** Aí,

**Aurelio Saraiva:** Só uma dúvida,

**Julia Campos Torres Lage:** beleza?

**Aurelio Saraiva:** é que eu vou perguntando se ela for planejada, não planejada, eh precisa de aprovação de algum par do time, ou seja, qualquer pessoa dentro cloud auler,

**Julia Campos Torres Lage:** Isso,

**Aurelio Saraiva:** né?

**Julia Campos Torres Lage:** isso.

**Aurelio Saraiva:** Mas aprovação de de uma liderança ali, que a liderança aqui é é el e manager, não é? Ou Stef.

**Julia Campos Torres Lage:** É isso.

**Rodrigo Silva De Carvalho:** É do ou do STF?

**Aurelio Saraiva:** Ah,

**Julia Campos Torres Lage:** Что?

**Aurelio Saraiva:** o Stef o Stef entra como como aqui, tá?

  
  

### **00:03:57**

  

**Aurelio Saraiva:** é que Step também ele entra com par também da da pessoa, né?

**Rodrigo Silva De Carvalho:** Isso é

**Aurelio Saraiva:** E aí como que vocês lidam com isso aí? Tipo, no final é uma aprovação de um par, né? E também é o líder,

**Rodrigo Silva De Carvalho:** que o tão em grupo separado, né?

**Aurelio Saraiva:** não é? Grupo separado, né? Mas pro Git Hub não faz diferença, né?

**Rodrigo Silva De Carvalho:** Não sei. Faz para mim, para mim fazia diferença, porque o,

**Julia Campos Torres Lage:** О.

**Rodrigo Silva De Carvalho:** deixa eu pensar, no grupo de líderes,

**Julia Campos Torres Lage:** Opa,

**Rodrigo Silva De Carvalho:** o STF e o EL tá incluído,

**Julia Campos Torres Lage:** agora obrigado

**Rodrigo Silva De Carvalho:** então lá ele contabiliza. Agora, se ele já tiver aceito como um par do engenheiro, não sei se a gente fez esse teste aí, cara.

**Aurelio Saraiva:** É, não, mas só pensando,

**Julia Campos Torres Lage:** เอ

**Aurelio Saraiva:** tá? Só para depois. Não precisa, não precisa. Se você não tem claro aí,

  
  

### **00:04:45**

  

**Rodrigo Silva De Carvalho:** Tá bom.

**Aurelio Saraiva:** é só para entenderá.

**Rodrigo Silva De Carvalho:** Eu acho que ele vai pedir de novo. Talvez ele peça de novo.

**Aurelio Saraiva:** Mas aí é só que aí não dá para não para provar duas vezes, né? Não, não funciona dessa forma,

**Rodrigo Silva De Carvalho:** Eh,

**Aurelio Saraiva:** né?

**Rodrigo Silva De Carvalho:** eu eu acho que não vai passar porque ele vai contabilizar como a aprovação do STF como um lead.

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** Aí o robozinho vai ficar esperando a aprovação de um par ainda,

**Aurelio Saraiva:** Tá, mas beleza.

**Rodrigo Silva De Carvalho:** eu acho.

**Aurelio Saraiva:** Vai, vale para para depois.

**Julia Campos Torres Lage:** É, eu acho também.

**Rodrigo Silva De Carvalho:** Tá bom.

**Julia Campos Torres Lage:** Beleza. E aí ele faz os cheques e aí considerando a aprovação,

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** o plano de RBEC e os cheques ali do analizer, ele eh permite, né, você seguir com a o merge. Beleza? Esse é o fluxo eh de Gemmood e ele hoje tá implementado só na SCD.

  
  

### **00:05:30**

  

**Julia Campos Torres Lage:** Eh, porque foi a virada que a gente fez aí, eh, vou tentar lincar os problemas que eu listei ali. Qual é a questão?

**Aurelio Saraiva:** Так.

**Julia Campos Torres Lage:** A gente começou a pensar na virada para Fintec e daí a gente quer fazer isso a partir dos times do Rodrigo, porque é uma pessoa que já tá envolvida ali no processo e e a seria mais fácil da gente começar a implementar. Só que a gente esbarrou no problema de que a estrutura do Rodrigo eh é uma tribo com várias squads e da forma como foi desenhada o grupo de aprovação da ADR08, a gente tá enfrentando o problema de que eh dois líderes eh estariam no

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** mesmo grupo dentro do GitHub. E aí, eh, a gente, né, um, um líder ali de sessão ou um líder de LOAN conseguiria provar ou vice-versa um PR um de outro. Então, essa esse foi o problema e por isso a gente não começou a migrar ainda paraa Fintec.

  
  

### **00:06:31**

  

**Julia Campos Torres Lage:** Esse é o primeiro problema. Beleza? Eh, com base nisso foi o problema que eu levantei na DR19. E daí o Rafa trouxe assim: "Júlia, dá pra gente ajustar o analizer para ele não olhar para os grupos e sim olhar pro catálogo em que a gente tá mexendo na DR19". Só que aí eu esbarrei no segundo problema, que é a o fluxo de delegação foi pensado no por grupo, né? Então, como ele funciona? Hoje a gente tem um formulário do Gira, que a pessoa vai lá e solicita a delegação.

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** Ela vai colocar lá eh quem é o aprovador titular, quem é o o substituto, o período e o motivo, tá?

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** Ela não lista ali repositório, não lista grupo, não lista nada. Com isso, eh, o ticket, né, o Gira tem um link com o N8N pela automação,

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** e o N8N faz uma busca dentro do GitHub com base naqueles grupos de aprovação e na nomenclatura dos grupos da DR08 e fala assim: "O Aurélio tem X grupos dentro do GitHub e coloca uma prévia lá no ticket antes do gestor aprovar o ticket". Daí quando o gestor da pessoa que está solicitando a delegação for aprovar,

  
  

### **00:07:47**

  

**Julia Campos Torres Lage:** ela vai ter listado quais grupos ela tá aprovando aquela delegação e essa pessoa que for a

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** delegada vai conseguir fazer aprovações durante aquele período de data, início, data fim. E é assim que funciona. Então, hoje é o o Gira eh joga pro N8N, o N8N devolve eh vai no GitHub e faz a varredura. H, com a aprovação do Gira, o N8N coloca essas pessoas e assim, é um gitub, tá? Então ele vai dentro dos grupos e adiciona a pessoa e depois remove a pessoa.

**Aurelio Saraiva:** Угу.

**Julia Campos Torres Lage:** É assim que funciona, tá? E aí existe alguns gatilhos aqui, né, de horário em que é feita essas eh uma a cada 5 minutos ele roda para saber se o ticket foi aprovado e depois que ele é executado ele eh remove as 18 horas do último dia de delegação, tá? E aí eh aqui a gente esbarrou em um segundo problema,

**Aurelio Saraiva:** Угуm.

  
  

### **00:08:46**

  

**Julia Campos Torres Lage:** um terceiro problema, né, que é a questão da sincronização, que foi o que você trouxe para mim aquele dia no chat. falou, Júlia, eh, a, o Gitpp ainda vai poder inscrever e fazer o processo dele comum, só que vai, a gente pode esbarrar num problema em que no momento em que for sincronizar o o catálogo com a eh as pessoas, né, o grupo, a pessoa pode assumir do grupo antes do período porque ele não tá prevendo isso. Então,

**Aurelio Saraiva:** Não

**Julia Campos Torres Lage:** aqui tá descrito isso e aqui embaixo eu tenho um fluxo mais técnico. Vou compartilhar depois esse link com você que aí você pode olhar com cal,

**Aurelio Saraiva:** tá. Tá,

**Julia Campos Torres Lage:** mas aqui basicamente só tá separado por eh por ferramenta. Isso que eu te expliquei.

**Aurelio Saraiva:** tá beleza. Eh, eu acho que eh a hora que a gente colocar minha percepção inicial, tá? A hora que a gente colocar a DR19 no ar ali, tá?

  
  

### **00:09:41**

  

**Aurelio Saraiva:** ela vai quebrar uma parte desse fluxo aqui de vocês, tá? Eh, talvez a gente precisa ajustar a DR da GMode com relação à nomenclatura de de grupos, né? Eh, e ter e considerar alguma alguns outros alguns outros cenários aqui, tá? Por quê? Tá? Eh,

**Julia Campos Torres Lage:** M.

**Aurelio Saraiva:** os componentes, né, os repositórios, eles vão ser eh a primeira mudança que vai ter é eles pertencem a um squad, não pertencem a uma drive, tá? hoje, eh, os repositórios pertence à Tribe,

**Julia Campos Torres Lage:** Угу.

**Aurelio Saraiva:** né, e eu não consigo distinguir qual é o squad que ele é que é aer daquele daquele time, né? Eh, claro, eh, os squad de todos eles eles têm uma hierarquia, né, ou seja, estalam uma trib, então eu consigo inferir, né, navegando, né, na estrutura que aquele aquela estrutura pertence à aquela tribe, tá? Mas diretamente, por exemplo, no catálogo info, eu tenho um squad vinculado, tá? A a o outro ponto aqui é eh diferente do processo que tem hoje, o kit Ram Teams, tá, que estão configurados como code a nos repositório, é meio que a deusará, cada um escreve o que quer, tá?

  
  

### **00:10:51**

  

**Aurelio Saraiva:** Eh, e isso aí vai começar eh a gente vai começar a bloquear também, ou seja, o speculer do catálogo info, que é o aer do squad, ele tem que bater com o codeer que tá no repositório, certo? Ou seja,

**Julia Campos Torres Lage:** Certo.

**Aurelio Saraiva:** o colal do repositório é exatamente igual ali do do processo, tá?

**Julia Campos Torres Lage:** Certo.

**Aurelio Saraiva:** Eh, para não ter essa divergência assim, ah, o é a tribo de Finops e o Code ANER é a tribo de Collection, tá lá coisas assim muito aleatório,

**Julia Campos Torres Lage:** Certo.

**Aurelio Saraiva:** porque o pessoal pessoal vai mudando de time as aplicações, né? Muda o coder, mas esquece de mudar o responsável pela aplicação, tá? Só que o cé é uma bagunça, a galera aí que coloca e tira pessoas à vontade do grupo aí sem sem muita governança, tá?

**Julia Campos Torres Lage:** Certo.

**Aurelio Saraiva:** Isso é uma parte do que vai acontecer, tá? Eh, outra é que eh, beleza. Ah, como que as pessoas vão ser inseridas dentro desse dentro desses grupos aí, tá?

  
  

### **00:11:58**

  

**Aurelio Saraiva:** Isso vai ser via eh um projeto chamado catálogo resource, que lá tem eu tenho os usuários em si de cada pessoa e e eu vou dizer, olha só, esse usuário está nesse squad aqui. E o próprio repositório, inclusive valida, faz algumas regras ali do tipo: "Eu não posso ter o mesmo usuário em mais de uma squad, tá? Por exemplo,

**Julia Campos Torres Lage:** Eh,

**Aurelio Saraiva:** assim,

**Julia Campos Torres Lage:** Угуm.

**Aurelio Saraiva:** eu não posso ter usuários cruzados em imagens de Musquet, né? Eh, a exceção aqui é pro spec", tá? No caso o STF, ele pode estar em mais de um squad desde que esteja na mesma tribe. Ele não pode ser eh stff em duas cri diferentes. Ele não pode ser lá em L, né? STF no Squad L e um outro lá em core component. Não faz nenhum sentido, né?

**Julia Campos Torres Lage:** Угуm.

**Aurelio Saraiva:** Então tem uma questão de validação de hierarquias aqui dentro do processo, tá? Eh, o que que isso, né? Agora, beleza? O que que talvez importa aqui para vocês aqui, tá?

  
  

### **00:12:54**

  

**Aurelio Saraiva:** O squad, tá? Ele vai ser formado pela pelos desenvolvedores, tá? Eh, pelos LS que tiverem no GitHub também e pelos specs também que estão no GitHub, ou seja, o time inteiro tá ali dentro daquele daquele code aler ali, ou seja, todo mundo vai ser um par, tá? Então, se eu tenho uma uma uma aprovação, né, o EL pode ser um par, o spec é um par, né, e o outro dev do lado é um par também na hora de aprovação de um pé, tá? Aí, né,

**Julia Campos Torres Lage:** Isso.

**Aurelio Saraiva:** a gente tem um grupo que é a gente tem um grupo também que é criado automaticamente, tá? Que é liderança da Tribe, tá? Então, a Tribe ela vai ter uma camada de lideranças ali que ela é,

**Julia Campos Torres Lage:** อ

**Aurelio Saraiva:** eu tenho todos os spec da Tribe, todos os LS e o manager e tudo de um único grupo, né? Eu acho que talvez aqui é que entra um pouco do do conflito, porque a na sua visão eh você tinha um um gits, né, de liderança porquad.

  
  

### **00:13:59**

  

**Julia Campos Torres Lage:** Isso não é por por tribe,

**Aurelio Saraiva:** Uhum.

**Julia Campos Torres Lage:** só que separado entre el par e stff e manager, porque depende do tipo de PR,

**Aurelio Saraiva:** Uhum.

**Julia Campos Torres Lage:** né? Se for uma emergencial ela pede aprovação de um. Eu acho que aí a gente vai ter um eh eu tô entendendo que é aí que a gente tem um problema,

**Aurelio Saraiva:** Tá,

**Julia Campos Torres Lage:** só que eu tenho algumas dúvidas,

**Aurelio Saraiva:** tá,

**Julia Campos Torres Lage:** mas pode seguir.

**Aurelio Saraiva:** não, tranquilo. Não, eh, é que eu acho que assim, quando a gente tá falando de coders ali, né, eh, uma promoção de coderner seria suficiente, por exemplo, qualquer pessoa dentro do par do squad ali, tá? seja o STF ou seja o o eh manager, né? Qualquer um poderia aprovar como como permissão ali para naquele squad ali, tá? Eh, como que eu verifico eh essa pessoa tem um um level maior, né? Por exemplo, qual que é o a senhoridade da pessoa, tá?

  
  

### **00:14:57**

  

**Aurelio Saraiva:** Isso é uma coisa que não dá não dá para saber hoje, tá? No na estrutura que tá, mas na estrutura que a gente tá colocando na R19, tá? Se você consultar quem que aprovou o PE no backstage, você vai saber qual que é o nível dela. Você vai saber se ela é um spec, se ela é um EL ou se ela é um manager, inclusive um diretor, tá? Dá para dá para distinguir. Então assim, o próprio P request analyzer consegue eh inferir o nível de alçadas, né, consultando o backstage no momento da da avaliação, tá? eh eh se foi se foi uma pessoa com uma maior que liberou aquele PR, ou seja, se aquele PR precisar de uma maior, né, eu consigo eh distinguir isso, né, eh via backstage, tá, na nova estrutura. Então, talvez isso eu ganhe alguns recursos adicionais para vocês aí, que é eh saber como que eu delego alçadas, tá? Que talvez às vezes eu não preciso de delegação temporária,

**Julia Campos Torres Lage:** Prov

**Aurelio Saraiva:** né? Se eu sei exatamente que é a pessoa, né?

  
  

### **00:16:00**

  

**Aurelio Saraiva:** Às vezes eu consigo verificar aqui que açada da Tribe que libera aquela PR, né? Tô trazendo alguns exemplos aqui, tá? Não sei. Vou dar um espaço para vocês falar que bastante coisa.

**Julia Campos Torres Lage:** Eh, não é, tô pensando, mas pode falar aí, Rodrigo. M.

**Rodrigo Silva De Carvalho:** Eh, eu acho que a gente começa a ter ganhos com essa separação, porque foi o problema que a gente identificou, né? Hoje o os grupos de líderes segmentado ali por lead da tribo e manager da tribo tava na camara de tribo só. E aí é o que você já sabe, tribo aqui é gigante e tem aprovações de repositórios diferentes, de contextos diferentes, enfim, não dava para segmentar. Já quando a gente passa a olhar repositórios que são de domínio de uma squad, que tem os engenheiros que são responsáveis por aquela squad e a gente tem as camadas de liderança responsáveis por aqueles repositórios,

**Aurelio Saraiva:** Угу.

**Rodrigo Silva De Carvalho:** começa a facilitar na gestão de aprovação. O que que eu fiquei na dúvida ainda sobre o que você falou?

  
  

### **00:16:59**

  

**Rodrigo Silva De Carvalho:** Eh, primeiro da delegação, que acho que é mais fácil de responder, da delegação. Acho que ainda faz sentido, porque não que a gente precise por uma necessidade de hierarquia, mas sim por eventuais situações que não tem muito controle. Sei lá, tem um lead que é responsável lá por um grupo de repositório. Se aquele cara tiver de férias e o STF tiver fora, não tem quem aprove, por exemplo.

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** Aí acho que é nesse sentido que a delegação supriria a necessidade. Mas o fato de já ter essa

**Aurelio Saraiva:** Tá. Mas aí, mas é uma dúvida. Ricardo, eh, Ricardo, o Ricardo tá falando de mim. Eh, mas aí que tá. E as lideranças que estão da Cribe não deveriam ajudar a resolver esses cenários em caso de emergência?

**Rodrigo Silva De Carvalho:** em caso de emergência. Sim, mas pensa assim, ó. Hoje tá a tribo inteira de las comigo. Suponhamos que a gente tivesse rolaado para todo mundo.

  
  

### **00:17:55**

  

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** Aí o lead de banking tá fora, que é a Ingrid. E o Stef lá hoje, pelo menos como contingência, é o Marcelo. Aí ele também tá fora. Todas as aprovações de bem que viriam para mim.

**Aurelio Saraiva:** Uhum. Isso. E eu teria o principal também da da BU, né?

**Rodrigo Silva De Carvalho:** É,

**Aurelio Saraiva:** Da da tribe, né?

**Rodrigo Silva De Carvalho:** não vejo necessariamente como um grande problema. O que me preocupa só é eu virar um gargalo. Ao invés de eu colocar um lead que tá no dia a dia,

**Aurelio Saraiva:** Sim, sim. No, eu entendo.

**Rodrigo Silva De Carvalho:** que pode aprovar com mais consistência do que eu, porque ele tá ali olhando no dia a dia, eh, eu acabo assumindo essa responsabilidade.

**Aurelio Saraiva:** Mhm.

**Rodrigo Silva De Carvalho:** Daria para seguir também, mas pode ser que vire um cotovelo, entende? Por isso que a gente tinha pensado na no fluxo de delegação para colocar alguém mais próximo do dia a dia com o nível hierárquico correlato, né?

  
  

### **00:18:49**

  

**Rodrigo Silva De Carvalho:** Então tem que precisar ser um STF ou um outro EL para poder fazer essas aprovações no dia a dia.

**Aurelio Saraiva:** Tá. Não, tranquilo. Eh, eu acho, eu acho que funciona ainda, tá? O que acontece, né? Eh, eh, eu entendo que teria que colocar ele numa, a, por exemplo, uma pessoa temporária, né? Entraria eh a nível de squad, é isso? Não vai entrar nível de tribe ou entraria a nível de tribe.

**Rodrigo Silva De Carvalho:** E acho que de squad, né? Porque aí ele vai aprovar, porque ele foi delegado, ele vai aprovar aquele p de repositórios e não tudo.

**Aurelio Saraiva:** Uhum.

**Julia Campos Torres Lage:** Eu entendo que é de squad também. É.

**Aurelio Saraiva:** a nível de squad,

**Rodrigo Silva De Carvalho:** Uhum.

**Aurelio Saraiva:** né? Tá. É, daria para inserir a pessoa no grupo do squad, que é é inserido automaticamente, né? Posso ser criado automaticamente, né? Eh, quando que eh quando essa pessoa é removida do grupo?

**Rodrigo Silva De Carvalho:** Kom.

  
  

### **00:19:45**

  

**Aurelio Saraiva:** Quando alguém editar alguma coisa no catálogo resofice lá, né, no GitHub, e aí ele pega tudo que tá ali e sincroniza, tá? Eh, o que eu não sei é é com que frequência a gente a gente cria, a gente vai manipular esse esse repositório, né, que frequência, né, eu vou ficar movimentando pessoas, né? Então é nesse momento é que rolaria o SNC, né? Não, ele não é o não é automático, né? Tipo todo dia, né? Ele vai rodar,

**Rodrigo Silva De Carvalho:** Uhum.

**Aurelio Saraiva:** né? Ele vai rodar quando alguém mudar alguma coisa no repositório,

**Rodrigo Silva De Carvalho:** É, o fluxo de delegação.

**Aurelio Saraiva:** né?

**Rodrigo Silva De Carvalho:** Acho que tem uma mudança, uma periodicidade de mudança muito pequena. Agora, a movimentação de engenheiros entre squads,

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** isso acontece bastante.

**Aurelio Saraiva:** Não, isso acontece bastante, mas acontece que ainda é é tipo, não é a cada uma hora que eu vou lá e sabe,

**Rodrigo Silva De Carvalho:** Ah, sim, sim.

**Aurelio Saraiva:** não é mudança do tempo inteiro ali, né?

  
  

### **00:20:46**

  

**Aurelio Saraiva:** Assim,

**Rodrigo Silva De Carvalho:** Assim,

**Aurelio Saraiva:** acontece bastante. Toda semana muda a gente, mas não é todo dia, né?

**Rodrigo Silva De Carvalho:** acho que isso quanto a isso não é um problema não. O cara vai delegar uma vez ali,

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** de repente,

**Aurelio Saraiva:** Угуm.

**Rodrigo Silva De Carvalho:** num período de férias, alguma coisa parecida assim, ou uma licença.

**Julia Campos Torres Lage:** Eh, são casos bem específicos assim, a gente ainda não tem um exemplo ou uma análise porque a gente não conseguiu implementar ainda. né?

**Rodrigo Silva De Carvalho:** Mas o o mínimo que a gente mapeou foi férias, eh,

**Julia Campos Torres Lage:** Peras e licenças.

**Rodrigo Silva De Carvalho:** licença e uma testada.

**Julia Campos Torres Lage:** É,

**Aurelio Saraiva:** Uhum. Tá, entendi. Eh, é, se for um período de férias vai rolar o problema novamente, tá? Eh, eu não sei como resolver. A gente tem enrolado muitos esses cenários aí de fluxo delegação.

**Julia Campos Torres Lage:** hoje não tá não tá em produção, mas o Rodrigo que sabe se tipo se tivesse produção estaria muito alto a solicitação.

  
  

### **00:21:43**

  

**Rodrigo Silva De Carvalho:** Por enquanto não. A gente teve dois cenários só. Na época era o Ivan que tava comigo ainda. Ivan teve um falecimento na família e o Marcelo tava de atestado.

**Aurelio Saraiva:** É porque porque eu fico pensando eh tipo a por que que a gente não delega isso via o próprio sistema de catálogo? Olha, tipo, eu posso abrir o PR, coloco lá a pessoa, no caso, Rodrigo, você é o manager, você vai coloca a pessoa temporariamente ali, né, como uma nota lá de justificativa, né, eh, isso entra num processo normal, né? Eu não preciso, porque assim,

**Rodrigo Silva De Carvalho:** abrir um PR.

**Aurelio Saraiva:** porque assim, se porque porque assim, se for um negócio temporário de eh um dia, né, eu eu não eu acho que não faria sentido esse processo, mas se é para cobrir às vezes férias,

**Julia Campos Torres Lage:** อ

**Aurelio Saraiva:** licença, coisas assim, a pessoa não vai ficar às vezes um dia fora, né? Se a pessoa vai ficar um dia fora, ol e só e eu não preciso de uma delegação de pessoas, você poderia resolver o a aprovação de PR, né, e o príncipe da BU conseguiria resolver.

  
  

### **00:22:52**

  

**Aurelio Saraiva:** Agora a pessoa vai ficar uma semana fora, você vai virar um gargalo, né? O príncipe vai virar um gargalo também, né? Só que aí nesse caso,

**Rodrigo Silva De Carvalho:** Sì.

**Aurelio Saraiva:** eh, daria para imputar e essa pessoa no squad via por request.

**Rodrigo Silva De Carvalho:** Eu

**Aurelio Saraiva:** Tem o registro de tudo, né? Quando que a pessoa entrou, tem rastabilidade, né? E justificativa do porquê, né?

**Rodrigo Silva De Carvalho:** não vejo problema em ser por um PR, mas esse PR poderia ser através de um processo auditável que fosse, tudo bem, o PR é auditável, é isso que eu quero dizer, mas sem ser necessariamente via GitHub, por exemplo, esse fluxo que a Júlia criou dentro do Gira, ele por trás, no final das contas, abrir esse PR e fazer esse fluxo.

**Aurelio Saraiva:** Sim, poderia

**Julia Campos Torres Lage:** É, hoje a gente já tem uma integração entre o entre o Gir e o GitHub para gerar esse tipo de de registro. Aí a gente só colocaria para ser através do formulário que eu criei.

  
  

### **00:23:47**

  

**Rodrigo Silva De Carvalho:** É,

**Aurelio Saraiva:** M.

**Rodrigo Silva De Carvalho:** o que ele vai fazer é só abrir o PR. Agora eu não sei como é que a gente vai schedular para que quando chegar a data que eu coloquei que insira ele abrir o novo,

**Julia Campos Torres Lage:** É, eu ia perguntar isso.

**Rodrigo Silva De Carvalho:** ele abriu o novo pé. R e falar, tira esse cara daí.

**Aurelio Saraiva:** Ah, mas é o mesmo processo que vocês tem que fazer hoje de de eleição, né? Em algum lugar vocês têm que tirar o acesso da pessoa.

**Julia Campos Torres Lage:** Não é porque Ah, tá. É, mas o meu gatilho na automação é a data fim. Aí eu não sei se por PR eu realmente não sei se se o se a automação entre o gíria e o e o PR consegue ler assim o campo de data fim e daí ele ir lá e remover. Porque hoje a minha automação ela lê aquele campo e quando chega aquela data 18 horas remove a pessoa.

  
  

### **00:24:32**

  

**Aurelio Saraiva:** Então, mas ele remove, mas, ou seja, mas eu tô usando o GitHub app para ir lá no GitHub e remover pessoa, certo?

**Julia Campos Torres Lage:** Isso.

**Aurelio Saraiva:** Do mesmo jeito que você executou a a ação de remover o git rebex, você abriu o PR também. É, o processo é o mesmo. Toda vez que você vai no Git fazer alguma ação, né, hoje, seja para inserir uma pessoa ou remover uma pessoa, né, o gatilho é o mesmo, né? A diferença que é eu tô inserindo uma pessoa versus um versus um PR, né?

**Julia Campos Torres Lage:** É,

**Aurelio Saraiva:** Dá na mesma.

**Julia Campos Torres Lage:** eu eu eu posso

**Aurelio Saraiva:** É para mim, meu minha visão, né?

**Rodrigo Silva De Carvalho:** Ja.

**Julia Campos Torres Lage:** posso desenhar, testar, enfim, eu realmente não sei como funciona,

**Aurelio Saraiva:** Uhum.

**Julia Campos Torres Lage:** mas de fato eu uso hoje o GitHub. Se se a base, né, se o robô foro, eu entendo que ele que ele faria, mas eu não consigo enxergar onde no por request isso vai ser um campo gatilho, entendeu?

  
  

### **00:25:30**

  

**Julia Campos Torres Lage:** Porque hoje hoje o Campo Gatilho, ele tá vindo do Gira e daí

**Aurelio Saraiva:** Não, não. Continua sendo gira, continua sendo gira, né? O gira vai abrir, vai trigar, né, o processo, né? E algum momento e o N8N ele vai e ele vai chamar os IPI do GitHub app, né, do GitHub, né, para inserir a pessoa,

**Julia Campos Torres Lage:** certo isso.

**Aurelio Saraiva:** né, só que aí o que que o que que o N18N vai fazer, né? Ele vai abrir um pé.

**Julia Campos Torres Lage:** Ah, tá. Eu eh vou adicionar uma step,

**Aurelio Saraiva:** Aí ele vai abrir um pé.

**Julia Campos Torres Lage:** né, na verdade.

**Aurelio Saraiva:** Isso.

**Julia Campos Torres Lage:** Eh,

**Aurelio Saraiva:** Só que assim,

**Julia Campos Torres Lage:** tá.

**Aurelio Saraiva:** ele na verdade ele ele não precisa abrir um PR, tá, Júlio? É assim, o GitHub ele pode fazer o bypass no repositório, tá? e escrever direto na master do repositório, tá? Eu acho que não precisa do PR porque eu acho que o PR a gente vai eh vai brocratarizar um pouquinho mais, né?

  
  

### **00:26:16**

  

**Aurelio Saraiva:** Mas ele poderia só inserir diretamente, né? Ó lá. Isso eu tô trazendo como uma opção, tá gente? Eh, mas assim, não quero que mudar nada do processo agora ainda de vocês aí, tá?

**Rodrigo Silva De Carvalho:** Não, mas se ele consegue fazer o ajuste lá no catalogue é o suficiente. Угуm.

**Julia Campos Torres Lage:** É, mas aí quando você fala que não precisa do pé, como que a gente Ah, não, porque a gente já teria o registro a fins de mapeamento auditoria, já teria o ticket do giro.

**Aurelio Saraiva:** É, já teria o per do ticket no gira, né? E tem o comit, né? O comit pode tá o ticket do gira, tudo mais, né? E aí eu coloco esse Git RBAP como permissão para não precisar de perras, né?

**Julia Campos Torres Lage:** Hum.

**Aurelio Saraiva:** Tá,

**Julia Campos Torres Lage:** Tá.

**Aurelio Saraiva:** porque aí E no comit aí,

**Julia Campos Torres Lage:** Yeah.

**Aurelio Saraiva:** no comit vai est lá escrito que essa pessoa ela é eh foi deliberado o acesso decorrente desse ticket XPTO aqui, né?

  
  

### **00:27:08**

  

**Aurelio Saraiva:** Dá para dá para pensar

**Julia Campos Torres Lage:** Tá. E pensando aqui em testar para ver se isso funciona, hoje não tá em produção ADR ainda, né? Essa essa tá fazendo mapeamento,

**Aurelio Saraiva:** ainda? Não.

**Julia Campos Torres Lage:** né?

**Aurelio Saraiva:** Isso.

**Julia Campos Torres Lage:** Então eu conseguiria testar se isso funciona só depois que a DR entrar,

**Aurelio Saraiva:** Eh,

**Julia Campos Torres Lage:** né?

**Aurelio Saraiva:** não, você consegue já testar já. nesse processo, porque ele vai escrever lá no repositório, se você quiser, né? E importante é garantir que ele tá escrevendo,

**Julia Campos Torres Lage:** Tá.

**Aurelio Saraiva:** né? Se tiver escrevendo funciona.

**Julia Campos Torres Lage:** Tá.

**Aurelio Saraiva:** E que que eu ia comentar? Eh, mas assim, eh, segunda-feira eu eu vou rodar a primeira bateria de atualizações, né? Eu vou pegar eu vou alterar o speer, né? De todos os repositórios e na próxima semana, né? lá paraa semana, o dia 9, eu vou alterar o codeer da das pessoas, né? Então assim, tem duas semanas aí mais ou menos de processo, né?

  
  

### **00:28:07**

  

**Aurelio Saraiva:** E aí na semana que eu alterar o pack vai ser uma semana de caos, tá?

**Julia Campos Torres Lage:** Deus.

**Aurelio Saraiva:** Porque é uma semana de caos, porque um monte de gente vai esquecer de marcar os repositórios, já esqueceu, um monte de gente esqueceu de de definir qual que é o square que pertence, né? Então vai causar vai ser uma semana de causa aí até o pessoal se normalizar e aí vai ter multitos pergs, né, lá no catálogo, porque aí não vai ser mais via planilha, né? Aí essas correções vão ter que ser feitas tudo via per então vai ter bastante PR nessas até uma

**Julia Campos Torres Lage:** Eh,

**Aurelio Saraiva:** semana para estabilizar.

**Julia Campos Torres Lage:** tá. é do fluxo de delegação. Tô entendendo que que dá para fazer,

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** mas eh mas eu tô pensando de aprovação. Eu acho que eu ainda não consegui entender porque assim, quando eu coloquei na mensagem lá pro porque hoje o analiser, ele olha o catálogo, mas ele respeita a decisão de ter a matriz da aprovação por aquele grupo, daquela nomenclatura, Tribe, leadership, o nome da Tribe.

  
  

### **00:29:15**

  

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** Quando eh essa reestruturação acontecer, eu tô entendendo que o GitHub deveria olhar pro campo de que calma aí, eu hoje ele já olha o SPC, né? Só que através do dado do Specker, ele pede uma criação de um grupo do GitHub Teams com o nome daquela Tribe, que é a Tribe que tá dentro do Specking, tá? Só que ele olha por tribe hoje. Então eu tô entendendo que quando eh ADR entrar, a gente teria que olhar pelo codeer, né? Oi.

**Aurelio Saraiva:** Isso não não pelo cál,

**Julia Campos Torres Lage:** O

**Aurelio Saraiva:** pelo pelo backstage também, né? Pelo pela o que acontece, né? Vai chegar um PR no na Alalizer, tá? SPR,

**Julia Campos Torres Lage:** Так.

**Aurelio Saraiva:** ele vai chegar lá com o nome de squad, só que você não sabe qual que é a tribe de daquele squad.

**Julia Campos Torres Lage:** Isso.

**Aurelio Saraiva:** Você vai ter que consultar o backstage e ele vai dizer qual que é a tribe que pertence à aquele aquele squad ali, tá?

  
  

### **00:30:12**

  

**Aurelio Saraiva:** Com base na tribe, você consegue retornar todas as lideranças daquela daquela tribe e você não precisa do kit hub nesse caso,

**Julia Campos Torres Lage:** Tá. Só que aí eh,

**Aurelio Saraiva:** tá? Você não precisa consultar isso. Tá tudo no no backstage.

**Julia Campos Torres Lage:** entendi. Aí o analiser que faria essa consulta e traria de forma transparente, enviaria a aprovação de forma transparente. Ele vai lá, vai consultar, vai ver a Tribe e vai seguir usando os mesmos grupos de aprovação que hoje já

**Aurelio Saraiva:** Sim,

**Julia Campos Torres Lage:** existe,

**Aurelio Saraiva:** sim.

**Julia Campos Torres Lage:** tá? Só que aí, eh, então eu, eu manteria, por exemplo, no cenário do Rodrigo, eu incluiria a os líderes dele de todas as squad dentro do mesmo grupo e o e o analiser olharia ah pela squad, ele saberia qual é aquela pessoa que ele tem que enviar para aprovação, que é isso que eu não tô entendendo. Onde resolve o nosso problema.

**Aurelio Saraiva:** Não é que eu não preciso mais desse Tribe leadership aí para saber quem que é a liderança da Tribe.

  
  

### **00:31:12**

  

**Aurelio Saraiva:** Eu não preciso mais do Git Hub Teams para isso. Sabe que hoje hoje a gente tem esse esse Teams, né? Eh, porque eu não sei quem que é a pessoa. Por exemplo, chega lá no no analyzer, chega lá o per lá, Auréel Saraiva. Quem que é Auréel Sariva dentro da dentro do GitHub? Não sei, sabe? Não sei quem que é. Eh, aí agora, eh, eu vou pegar o usuário do Aurélio Saraiva, vou consultar o backstage. O backstage, ó, o Aurélio é de engenharia, eh, e é o Distingas. Ou ele vai consultar o Rodrigo. Rodrigo, cara, Rodrigo é o mener, né? Eu não preciso mais do GitHub,

**Julia Campos Torres Lage:** อ

**Aurelio Saraiva:** do Git Hub team para para agrupar quem que são as lideranças,

**Rodrigo Silva De Carvalho:** Tá,

**Aurelio Saraiva:** para identificar quem são.

**Rodrigo Silva De Carvalho:** ele vai saber pelo backstage, mas ainda assim ele vai conseguir garantir as aprovações necessárias que a gente colocou como processo. Então ele vai determinar que tem um par que aprovou já e que também tem um líder agora que

  
  

### **00:32:13**

  

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** aprovou e aí vai seguir.

**Aurelio Saraiva:** Sim.

**Rodrigo Silva De Carvalho:** Então ele não olha mais o grupo Git Hubins, mas ele olha, ele ele leva em consideração ainda as mesmas premissas de antes,

**Aurelio Saraiva:** A mesma mesma premissa adiante,

**Rodrigo Silva De Carvalho:** o robozinho.

**Aurelio Saraiva:** tá?

**Rodrigo Silva De Carvalho:** Tá bom.

**Julia Campos Torres Lage:** É, eu aí não vai ser necessário no nosso aqui, só não vai ser necessária a etapa de criar o grupo e incluir as pessoas,

**Aurelio Saraiva:** Não,

**Julia Campos Torres Lage:** porque de forma transparente Entendi.

**Aurelio Saraiva:** isso é isso.

**Julia Campos Torres Lage:** Mas aí e a DR8 então para de valer, né?

**Aurelio Saraiva:** Não, ela ela continua valendo porque ela ela ela ela descreve ela descreve a a

**Julia Campos Torres Lage:** Só que de uma forma diferente.

**Aurelio Saraiva:** gem o processo, tá?

**Julia Campos Torres Lage:** Ah, bel

**Aurelio Saraiva:** O que o que o que ela provavelmente vai sofrer é alteração. e evoluções.

**Julia Campos Torres Lage:** Так.

**Aurelio Saraiva:** Olha só, dado dado a entrada da da R19, né? Eh, a gente vai precisar fazer algumas ajustes de de fluxo.

  
  

### **00:33:08**

  

**Aurelio Saraiva:** O fluxo, na verdade, é o mesmo. Na verdade, as regras são as mesmas, né? Só que a forma como ele vai consultar vai mudar um pouco, né?

**Julia Campos Torres Lage:** Tá,

**Aurelio Saraiva:** Vai ser agora governada de forma padronizada,

**Julia Campos Torres Lage:** tá,

**Aurelio Saraiva:** né?

**Julia Campos Torres Lage:** tá. É, então eu tô entendendo que da do nosso fluxo aqui só muda que a gente não vai pedir mais essa etapa do pessoal criar o grupo e adicionar as pessoas. É até melhor que é uma coisa menos.

**Aurelio Saraiva:** Isso.

**Julia Campos Torres Lage:** É.

**Aurelio Saraiva:** Tanto até que a gente vai tirar a permissão das pessoas gerenciar isso no no GitHub, tá?

**Julia Campos Torres Lage:** Eh,

**Aurelio Saraiva:** Então não vai ter mais como editar esses grupos se não for via integração, né?

**Julia Campos Torres Lage:** tá. E aí, Rodrigo, eu tô entendendo que então pra gente conseguir começar a virar para fintec e começar com você, a gente tem que esperar esse fluxo tá funcionando,

**Aurelio Saraiva:** Uhum.

**Julia Campos Torres Lage:** porque uma coisa depende da outra.

  
  

### **00:33:52**

  

**Aurelio Saraiva:** Sim. Eh, eu recomendaria esperar pra gente virar isso aí. Acho que posso sofrer bastante alteração, a gente valida na na novamente, né? E depois repito,

**Rodrigo Silva De Carvalho:** É melhor esperar estabilizar mesmo.

**Aurelio Saraiva:** né? Tá?

**Rodrigo Silva De Carvalho:** Aí subinda.

**Aurelio Saraiva:** Agora,

**Julia Campos Torres Lage:** É,

**Aurelio Saraiva:** uma outra curiosidade, eh, que repositórios vocês têm em mente para colocar GMood na Fintec?

**Julia Campos Torres Lage:** na verdade assim todos,

**Aurelio Saraiva:** Porque a gente quer remover,

**Julia Campos Torres Lage:** Mas

**Aurelio Saraiva:** na verdade, isso, a nossa meta é remover controle de aprovação da da acreditas, eh, fazer com que a IA faça aprovação e o meio automático sem interação humana. Por isso que eu acho que tá eh eu perguntei porque tá tá tá se chocando, né, a estratégia de eh estratégia de engenharia com estratégia de governance, né? A gente quer, na verdade, a gente quer acabar com as aprovações humanas, deixar elas somente em cenários que realmente são críticos.

**Rodrigo Silva De Carvalho:** É, aí acho que é um ponto que a gente precisa trazer mais gente para exercitar, porque eu concordo com você, acho que o a revisão de PR sempre foi um gargalo, é onde a gente quer,

  
  

### **00:35:02**

  

**Aurelio Saraiva:** É a Gemoda,

**Rodrigo Silva De Carvalho:** né,

**Aurelio Saraiva:** ela vai virar um garvelo,

**Rodrigo Silva De Carvalho:** tentar ganha.

**Aurelio Saraiva:** M.

**Rodrigo Silva De Carvalho:** Só que a aprovação da mudança em si, ela ela tem um outro viés, né? Essa aprovação. E aí talvez o nosso tradeoff seja porque essa aprovação hoje tá no GitHub, ela não tá num ticket no Gira, por exemplo. Eh, então a gente ganha por usar as mesmas ferramentas e não criar um processo adicional no Gira, mas talvez perda a vel perca a velocidade, porque a aprovação da GMUD, a ideia não é validar o código pelo líder. eh, né, ratificar que aprovei a alteração desse artefato no ambiente produtivo. Estou ciente dos impactos e se cai uma auditoria tem uma pessoa responsável por aquela

**Aurelio Saraiva:** Так.

**Rodrigo Silva De Carvalho:** aprovação.

**Aurelio Saraiva:** É,

**Rodrigo Silva De Carvalho:** Então, o viés da Gemú é mais nessa linha,

**Aurelio Saraiva:** mas aí é,

**Rodrigo Silva De Carvalho:** sabe?

**Aurelio Saraiva:** mas aí eu acho que a gente entra em conflito, porque assim, eh, eu entendo que, eh, repositórios, como por exemplo, o banquinho, outros repositórios que são regulados, né, eh, Yeah.

  
  

### **00:35:59**

  

**Aurelio Saraiva:** faz sentido. Agora, tudo que tá dentro da fintec, tá? Eh, a gente eh tirando aplicações que são t, né, e algumas t1, né, eh, o resto a gente quer tirar o processo humano. Assim, se eu tiver que abrir um gira para fazer a aprovação, a gente vai barrar, a gente vai abrir, a gente quer abrir o processo porque isso vai virar um gargalo, né? Eh, se tiver aprovação que alguém ter que dar um um aprove lá manualmente via um ano, isso vai cair também. A gente quer que a IA aprove, inclusive faça um merre sozinho sem que o humano acompanhe. Então, eh, eu acho que assim, a gente tá entrando algum conflito porque a quanto mais processo a gente coloca nessa etapa aqui, mais gargala a gente vai ficando, porque hoje nós já tá com gargala altíssimo com review,

**Rodrigo Silva De Carvalho:** M.

**Aurelio Saraiva:** porque a quantidade de peres que a gente produz agora com I, cara, é astronomicamente maior e tá subindo cada vez mais. Então,

**Rodrigo Silva De Carvalho:** Sim.

**Aurelio Saraiva:** eh, a gente precisa ajeitar eh como que a gente quer controlar e o que que a gente quer controlar, sabe?

  
  

### **00:37:05**

  

**Aurelio Saraiva:** Eh, e assim, repositórios que são críticos, talvez, sabe, ou coisas que realmente faz sentido. Agora, dizer que a gente vai aplicar em todos, tá? Eu diria que se a gente levar isso aí num fórum, por exemplo, já conforcando lá, a gente vai levar porrada, porque a gente já tá falando lá pra gente abrir,

**Rodrigo Silva De Carvalho:** Mhm.

**Aurelio Saraiva:** né?

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** É,

**Aurelio Saraiva:** Só pra gente,

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** talvez faça sentido,

**Aurelio Saraiva:** só para trazer um pouco assim do do de como é que tá a dinâmica das coisas, né?

**Rodrigo Silva De Carvalho:** talvez faça sentido sim a gente revisar por tier e determinar o que que é crítico. Por exemplo, pricing,

**Julia Campos Torres Lage:** sim.

**Rodrigo Silva De Carvalho:** na minha cabeça, pelo menos pringveria ter mais ser mais criterioso. Se eu paro pring, eu paro a companhia,

**Aurelio Saraiva:** Uhum.

**Rodrigo Silva De Carvalho:** tá? Então, talvez esse seja um exemplo de como se prepara,

**Julia Campos Torres Lage:** É, eu acho que por ti funcionaria.

  
  

### **00:37:46**

  

**Aurelio Saraiva:** Sim. É,

**Julia Campos Torres Lage:** Eu garantiria

**Aurelio Saraiva:** não, não,

**Rodrigo Silva De Carvalho:** Eh

**Aurelio Saraiva:** não, não só, não só por ti, até acho que eu, eu trouxe ti aqui como exemplo, mas eh por exemplo o Cong,

**Julia Campos Torres Lage:** criticidade.

**Aurelio Saraiva:** o Cong é tier zero, né? Agora, se eu precisar de uma gemmute por causa do para fazer uma autoriação no Cong ali assim, eu paro a empresa também, porque assim, o fluxo de PR ali é altíssimo, só que ele é um T é zero, né? Então,

**Julia Campos Torres Lage:** M.

**Aurelio Saraiva:** por isso que eh não dá pra gente classificar somente pelo o TI.

**Rodrigo Silva De Carvalho:** é o ou Bia,

**Aurelio Saraiva:** é importante.

**Rodrigo Silva De Carvalho:** né? O Bia evoluiu. Z

**Julia Campos Torres Lage:** Então, evoluiu, eh, só que é um bagêntico também. Então, complexo nesse momento a gente considerar o Bia, eu não sei se é a melhor opção, assim, tá, evoluiu, a gente tem um processo, mas é uma varredura agêntica.

  
  

### **00:38:38**

  

**Julia Campos Torres Lage:** Então, hoje a gente não tem eh mensurado de fato impacto do negócios, processos, enfim, mas está sendo feito um trabalho pelo time de privacidade aí um pouco em conjunto com o GRC, umas entrevistas para entender, para trazer um lado humano e entender de fato os processos e dos riscos, tá? Então, no futuro, eu acho que é super plausível a gente se apoiar no Bia. Nesse momento, eu não sei se ele traria uma visão real do que que é repositório crítico e o que que não é, por exemplo.

**Rodrigo Silva De Carvalho:** Entendi. Tá, mas aí a gente pode ser começar gradualmente,

**Julia Campos Torres Lage:** Mas é,

**Rodrigo Silva De Carvalho:** né? Vai, vai em doas homeopáticas, começa pelo que a gente já sabe que é crítico, que o

**Julia Campos Torres Lage:** é aí uma coisa que eu fiquei nada da sua eh talvez eu que me perdi aqui, mas isso que a gente tá falando de ter eh tudo eh por Iar, né, por a gente é na Fintec ou isso é na SCD também?

  
  

### **00:39:36**

  

**Aurelio Saraiva:** CD também, tá? Só que assim, aí aí que tá na ECD também, tá? Só que o que que a gente vai fazer na SCD, que eu tô trabalhando nesse momento aqui, eu tô esvaziando a SCD, tá? Eu tô esvaziando, a gente tem um monte de coisa lá na SCD que não deveria estar na SCD, tá? E são processos que são simples. O que que a gente vai deixar nesse CD? Banquinho, eh, coisa regulatória, eh serviço de transferência de pagamento, serviço de fazer gravam e assim, todo o resto a gente vai tirar de lá, né? E aí que tá aí sim, né? Aí lá a gente coloca um controle mais restrito de restrito que eu tenho aí a trabalhando, mas eu não preciso aí aprovando PR de forma automática porque lá é um pouco mais crítico,

**Rodrigo Silva De Carvalho:** Uhum.

**Aurelio Saraiva:** né?

**Rodrigo Silva De Carvalho:** Inclusive,

**Aurelio Saraiva:** Agora na fintec a gente abre.

**Rodrigo Silva De Carvalho:** eu levantei, eu levantei uma trad com complice, com jurídico, com uma galera aí para entender aonde tem a oficialização de que a gente precisa garantir uma infraestrutura separada.

  
  

### **00:40:38**

  

**Aurelio Saraiva:** A gente tá com essa trader e validando, tá? Eh, a gente tá a nível de de infraestrutura, tá?

**Rodrigo Silva De Carvalho:** Угуm.

**Aurelio Saraiva:** A gente tá discutindo nesse momento aí eh eh o quanto que as duas infras deveria ser uma infra só, né? Eh, só que a gente já chegou a conclusão de que não vai ser uma infra só, tá? Juridicamente, eh, algumas coisas vão ficar na na ECD, tá? Como por exemplo, o banquinho, rede RTM, eu preciso só no lá no banquinho, eu não posso trazer ela para fintec. Se eu trazer para FTEC, eu tô expondo a a barri privada dos bancos,

**Rodrigo Silva De Carvalho:** Угу.

**Aurelio Saraiva:** né, sistema financeiro, a a todas as aplicações. Então,

**Julia Campos Torres Lage:** M.

**Aurelio Saraiva:** a gente deve manter ainda só que a a nossa estratégia é esvaziar esse CD. Eu quer eu deixar lá somente o que é regulado, somente o que eu preciso de de que o Banco Central vai cobrar. Por exemplo, cara, olha só, eh, cadê o processo de auditoria aí em tudo que vocês eh alteram na no layout do CADOC?

  
  

### **00:41:38**

  

**Aurelio Saraiva:** tudo que vocês alteram com relação à comunicação de pagamento de transferências bancárias, né? Coisas que são mais a nível financeiro. Tudo que tá na FITEC a gente deveria ser muito mais flexível com com IA SCD. Hoje hoje eu diria que tá mais aberto, tá? Olha. Eh,

**Julia Campos Torres Lage:** Tá.

**Aurelio Saraiva:** mas é tirando alguns repositórios como mais críticos, né? Tirando esse o resto

**Julia Campos Torres Lage:** É, mas o que ficar na SCD, a gente vai manter, por exemplo, essa essa trava de aprovação, validação humana, pelo menos na SCD, a gente vai manter,

**Aurelio Saraiva:** sim.

**Julia Campos Torres Lage:** porque a minha preocupação é só o Banco Central mesmo, regulatório.

**Aurelio Saraiva:** Não, não, não. Eh, com o que é regulatório a gente vai travar trava umana, tá? Assim como por exemplo até na própria fintec, tá? Mesmo a gente tem alguma algumas aplicações que tem trava humana.

**Julia Campos Torres Lage:** Alguns Aham.

**Aurelio Saraiva:** Por exemplo, o Cong é t zero,

**Julia Campos Torres Lage:** Uhum.

**Aurelio Saraiva:** sempre vai ter aprovação humana ali,

  
  

### **00:42:33**

  

**Julia Campos Torres Lage:** Tá.

**Aurelio Saraiva:** sabe? Mas eu não posso aplicar um sistema de GMUD nele, né?

**Julia Campos Torres Lage:** Aham.

**Aurelio Saraiva:** Aí só que eu tenho um grupo de um pool de pessoas que conseguem fazer revisão. Por exemplo, eu tenho várias aplicações aí nesse sentido, na acredit, né? Que elas eh ainda vão precisar de de aprovação humana, sabe? Aplicações ti zero, a gente não vai tirar aprovação humana,

**Julia Campos Torres Lage:** Tá,

**Aurelio Saraiva:** né?

**Julia Campos Torres Lage:** eu vou eu vou investigar eh enfim como tá a questão do Bia e o que que a gente conseguiria de apoio do Bia para conseguir ter essa visão de repositórios da Fintec que a gente poderia eh que a gente precisaria, né,

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** manter ou não manter essas validações humanas. E aí eu trago um update pro pro Rodrigo depois da cadência que a gente tem.

**Aurelio Saraiva:** Não. Beleza. Aí eu bom trazendo esse esse update relacionado a o que que a gente vai fazer na finitec para vocês terem no radar, tá?

  
  

### **00:43:24**

  

**Aurelio Saraiva:** Então,

**Julia Campos Torres Lage:** Tá.

**Aurelio Saraiva:** que eh a gente quer ir no caminho oposto, tá? Inclusive,

**Rodrigo Silva De Carvalho:** Não,

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** mas faz sentido pelo volume de de código que a gente tem produzido para algumas aplicações,

**Julia Campos Torres Lage:** é. Tá. É, eu acho que bom.

**Aurelio Saraiva:** por exemplo,

**Julia Campos Torres Lage:** esclareceu.

**Aurelio Saraiva:** ó, só para você ter uma referência, só eu produzir 600 PR em um mês, tá?

**Julia Campos Torres Lage:** Nossa, Deus,

**Rodrigo Silva De Carvalho:** É muita coisa.

**Aurelio Saraiva:** Угуm.

**Julia Campos Torres Lage:** é muita coisa. É, eu acho assim, dos pontos que a gente levantou lá, é, é porque eu tava eh discutindo em paralelo com o Rafa, porque o Rafa que que configurou o analizer, né? Mas eu acho que dos pontos que eu levantei, ele tá claro para mim. Acho que a gente, tô entendendo que a gente não tem problemas. Eu preciso testar aqui a parte de delegação, da forma que for ficar.

  
  

### **00:44:16**

  

**Julia Campos Torres Lage:** E aí, qualquer dúvida eu te falo também no chat.

**Aurelio Saraiva:** Угу.

**Julia Campos Torres Lage:** Olha,

**Aurelio Saraiva:** Всё.

**Julia Campos Torres Lage:** e da parte de eh conflito de aprovação, eu entendo que vai parar de existir com a entrada da DR, né? Então tá OK. Assim, eu não sei se você tem alguma outra coisa, Rodrigo, que eu não tenho perguntado aqui.

**Rodrigo Silva De Carvalho:** Não, acho que não ficou bem claro inclusive como vai acontecer e quando vai acontecer.

**Julia Campos Torres Lage:** É, beleza. E muito obrigada, viu, Aurélia, assim, pela rápida explicação, enfim, entendimento e e trazer essas novidades aí para nós, porque de fato impacta no que a gente tá planejando aqui.

**Aurelio Saraiva:** Não, perfeito.

**Rodrigo Silva De Carvalho:** Sì.

**Aurelio Saraiva:** Conta comigo aí, tá? Qualquer dúvida manda aí, tá? É assim, quando eu colocar, quando a DR entrar no ar, tá? Provavelmente vai quebrar o fluxo GM, tá? Como para mim,

**Rodrigo Silva De Carvalho:** Onde

**Aurelio Saraiva:** eu acho que de certeza em algum em algum ponto vai quebrar alguma coisa que a gente não tá aí, a gente precisa só revisitar e entender a lei, tá?

  
  

### **00:45:17**

  

**Aurelio Saraiva:** De qualquer forma,

**Julia Campos Torres Lage:** Ah.

**Aurelio Saraiva:** tá? Ninguém ninguém vai ficar sem aprovação de PR,

**Rodrigo Silva De Carvalho:** que ela vai rodar mesmo?

**Aurelio Saraiva:** tá? Eh, eu vou ter permissão para aprovar qualquer PR também aí eu, Zanon e os principles, alguns prínciples também, tá?

**Rodrigo Silva De Carvalho:** Tá. Quando que entra mesmo?

**Aurelio Saraiva:** Daquias duas semanas, tá?

**Julia Campos Torres Lage:** Rodrigo,

**Rodrigo Silva De Carvalho:** Ah,

**Aurelio Saraiva:** Entra,

**Julia Campos Torres Lage:** coloca na sua agenda.

**Aurelio Saraiva:** entra uma parte,

**Rodrigo Silva De Carvalho:** não.

**Aurelio Saraiva:** entra uma parte, entra uma parte agora,

**Rodrigo Silva De Carvalho:** Só tô preocupado porque Aham.

**Aurelio Saraiva:** a segunda que não vai, não vai bloquear ninguém. com relação à aprovação, né?

**Rodrigo Silva De Carvalho:** Tá.

**Aurelio Saraiva:** Eh, não, já pode, pode entrar. Se vocês estão usando speculer para bater com GitHub, já vai quebrar aí na segunda-feira, tá?

**Rodrigo Silva De Carvalho:** Acho que não, né? hoje não tá olhando. Tá olhando só o grupo,

**Julia Campos Torres Lage:** É só o grupo,

  
  

### **00:45:54**

  

**Aurelio Saraiva:** Ah, só grupo.

**Rodrigo Silva De Carvalho:** só o grupo.

**Aurelio Saraiva:** Acho que como é que vocês vão saber qual que é o a trag?

**Julia Campos Torres Lage:** mas o grupo vem do Special, né?

**Aurelio Saraiva:** Hã?

**Julia Campos Torres Lage:** E tipo, a o grupo é por grupo, mas a leitura do analizer é peloquelando.

**Aurelio Saraiva:** Ah, sim. Não sei. Vamos, vamos esperar.

**Julia Campos Torres Lage:** É.

**Aurelio Saraiva:** Eu acho que vai ter algumas surpresinhas aí.

**Rodrigo Silva De Carvalho:** É, a gente só precisa ficar esperto porque na semana que vem começa a loucura dos cadoocs, que é sempre na primeira semana do mês.

**Julia Campos Torres Lage:** Ah,

**Rodrigo Silva De Carvalho:** Então a gente só vai erguer a mão aqui se alguma coisa der ruim, aí a gente avisa.

**Aurelio Saraiva:** Não, tranquilo. Em último caso, pode mandar os PR mim aí que eu aprovo eles aí para não bloquear enquanto a gente ajusta aí,

**Rodrigo Silva De Carvalho:** Tá bom. Beleza.

**Aurelio Saraiva:** tá? Fechou,

**Julia Campos Torres Lage:** tá bom.

**Rodrigo Silva De Carvalho:** Fechou.

**Julia Campos Torres Lage:** Estamos estaremos preparados.

**Aurelio Saraiva:** gente.

**Rodrigo Silva De Carvalho:** Valeu pessoal,

**Julia Campos Torres Lage:** Valeu,

**Rodrigo Silva De Carvalho:** até mais.

**Julia Campos Torres Lage:** pessoal.

**Rodrigo Silva De Carvalho:** No.

**Julia Campos Torres Lage:** Ciao. Ciao

  
  

### **A transcrição foi encerrada após 00:46:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr