# ð Observações  

 jun. 18, 2026

## Weekly - \[Change Management\]

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Weekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=ZGZ0dXRmZG1yNGlpb3VrOXVzNzlscjJlOHJfMjAyNjA2MThUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?usp=drive_web&tab=t.ts94nqxo0v82) [Gravação](https://drive.google.com/file/d/1EwQoLV_oCwUve7az9dn9OLf37TAxd7-l/view?usp=drive_web) 

  
  

### Resumo

O encontro detalhou a implementação do projeto piloto para controles de conformidade e novas validações regulatórias.  
  
**Atualizações no Analisador**  
O Pull Request Analyzer incorporou novas validações e labels para repositórios sob escopo regulatório. Decidiu-se focar o piloto em repositórios gerenciados pelo time atual.  
  
**Controles e Fluxos**  
Novos requisitos de JIRA e matrizes de aprovação foram implementados para incidentes e conformidade. O sistema agora exige planos de Rollback documentados em arquivos específicos.  
  
**Estratégia do Piloto**  
A equipe realizará uma reunião dedicada para alinhar o piloto com todos os envolvidos. O início das operações está agendado para a próxima semana.

  
  

### Próximas etapas

  - \[Rafael Leonardo\] Compartilhar Grupos: Compartilhar a lista de grupos de aprovação com o time para facilitar a inclusão dos responsáveis necessários.
  - \[Rodrigo Silva De Carvalho\] Listar Repositórios: Listar os principais repositórios da squad para o projeto piloto de conformidade regulatória.
  - \[Rodrigo Silva De Carvalho\] Apresentar Processo: Agendar uma reunião de 30 minutos com a equipe para apresentar o novo processo de Pull Request analyzer.
  - \[Julia Campos Torres Lage\] Adicionar Integrantes: Solicitar a inclusão das pessoas responsáveis nos grupos de aprovação via ticket.
  - \[The group\] Iniciar Piloto: Iniciar o piloto do novo processo de conformidade na próxima semana para cumprir os prazos de auditoria.

  
  

### Detalhes

  - **Reagendamento e alinhamento do piloto**: Rodrigo Silva De Carvalho e Julia Campos Torres Lage alinharam o agendamento da reunião, uma vez que não foi possível realizar o encontro no horário original das 16:30. A discussão concentrou-se na definição e execução do projeto piloto para o alinhamento de processos ([00:00:53](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.a0om2to40ds9)).
  - **Contextualização do Pull Request Analyzer**: Rafael Leonardo apresentou atualizações no Pull Request Analyzer, que agora conta com novas validações e uma ADR (Architecture Decision Record) publicada. O sistema adiciona uma "label" específica para repositórios sob escopo regulatório, permitindo a filtragem em um novo sistema de métricas mencionado por Dani, sem causar regressão em repositórios fora da S\_C\_D\_ ([00:01:46](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.cllsv7z2a6r8)).
  - **Escopo e definição de repositórios**: Rafael Leonardo explicou que a configuração do Pull Request Analyzer é simples, exigindo apenas uma linha por repositório no arquivo de configuração. Rodrigo Silva De Carvalho ponderou que o repositório B\_S\_P\_ Contracts está na S\_C\_D\_, mas sob gestão de outro time, sugerindo deixá-lo para uma fase posterior e focar em repositórios gerenciados pelo time atual neste momento ([00:05:06](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.gt6a48rolgxi)).
  - **Novos controles de Incidentes e Matriz de Aprovação**: Foram introduzidos dois novos cheques: um para incidentes, exigindo um JIRA do tipo de board do B\_O\_P\_ (mesmo para casos gerais), e outro para compliance regulatório. A matriz de aprovação foi alterada para exigir a aprovação de Tribe Leadership para Spec Lead e Tribe Manager para Manager e Principal. Além disso, tornou-se obrigatória a inclusão do I\_D\_ de um ticket B\_O\_P\_ aberto em caso de emergência ([00:06:20](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.mriseviiw572)).
  - **Requisitos de Rollback Plan e documentação**: O template de Pull Request agora exige que o time marque a adesão ao processo ou descreva o plano de Rollback (com no mínimo 10 caracteres). O arquivo de Rollback Plan (em formato M\_D\_ ou P\_T\_.M\_D\_) deve existir, possuir anotação de TechDoc no Catalog Info e estar referenciado na barra de navegação do M\_K\_Docs ([00:07:30](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.kmu2r31tvh4c)).
  - **Discussão técnica sobre o fluxo de Rollback**: Rodrigo Silva De Carvalho questionou como realizar rollbacks sem a necessidade de abrir uma nova mudança planejada completa. Rafael Leonardo esclareceu que, atualmente, o sistema exige um novo Pull Request com aprovações, similar ao modelo da Fintech, pois não há uma funcionalidade automática de reverter sem um novo commit. Embora a identificação de "reverts" via metadados já exista, a dispensa de aprovações para esses casos ainda não foi implementada, ficando como um item para o futuro ([00:10:14](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.wsl40roftsno)).
  - **Configuração técnica do Pull Request Analyzer**: Rafael Leonardo demonstrou que a configuração é feita em um arquivo S\_R\_C\_ config, onde é possível definir uma lista de repositórios que devem seguir as regras de escopo regulatório. A implementação para um repositório específico é direta e pode ser atualizada na main branch ([00:21:15](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.1w7kh7gex8gj)).
  - **Demonstração dos controles no repositório**: Rafael Leonardo apresentou uma demonstração no repositório B\_S\_P\_ Collaterals, exibindo como o sistema adiciona automaticamente a "label" de escopo regulatório e verifica as aprovações necessárias (duas aprovações de Pull Request e uma de TechDoc). O sistema bloqueia o merge caso os requisitos de documentação, como o Rollback Plan, não sejam atendidos ([00:22:37](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.j9kmrexb2yw)).
  - **Próximos passos e alinhamento de infraestrutura**: Rafael Leonardo comprometeu-se a enviar a lista de grupos para a matriz de aprovação, e Rodrigo Silva De Carvalho fornecerá a lista de repositórios para inclusão no Pull Request Analyzer. Julia Campos Torres Lage ficará responsável pela abertura dos tickets para a adição de pessoas aos grupos de I\_A\_M\_ (Identity and Access Management) ([00:25:23](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.za7cikt9229a)).
  - **Estratégia de comunicação com a equipe**: Julia Campos Torres Lage sugeriu comunicar especificamente sobre os repositórios selecionados para o piloto para evitar que o time presuma que todos os repositórios da S\_C\_D\_ estão sob a nova regra. O grupo decidiu realizar uma reunião de 30 minutos com a equipe em vez de uma comunicação genérica, garantindo que todos estejam alinhados ([00:27:02](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.jyx149tln65o)).
  - **Encerramento e ajustes administrativos**: O grupo planeja iniciar o piloto na próxima semana para atender aos prazos de auditoria e relatórios. Julia Campos Torres Lage verificará a exclusão de grupos de I\_A\_M\_ desnecessários criados anteriormente para manter a organização ([00:28:45](https://docs.google.com/document/d/1wJuGBc3trBqrZWg4MKqUsdZnQsBiABQ1QqFkFoy1Jho/edit?ouid=108913238464406425154#heading=h.vraw6sjed0ak)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=eKEbNq1KTjTakMPcwkqmDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## Weekly - \[Change Management\] - Transcrição

### 00:00:53

  

**Julia Campos Torres Lage:** É, Rodrigo.

**Rodrigo Silva De Carvalho:** tava respondendo você ali agora na trad.

**Julia Campos Torres Lage:** Ah, tá. Eu entrei porque eu vi que você entrou aqui.

**Rodrigo Silva De Carvalho:** É, eu não eu não vou conseguir falar às 4:30,

**Julia Campos Torres Lage:** O Rafa respondeu só agora.

**Rodrigo Silva De Carvalho:** infelizmente.

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** Eu só consigo falar hoje se for,

**Julia Campos Torres Lage:** imaginei.

**Rodrigo Silva De Carvalho:** se não ficar muito ruim, se já ficando às 18.

**Julia Campos Torres Lage:** Não, eu posso também. Se o Rafa puder, não tem problema.

**Rodrigo Silva De Carvalho:** É, 18 eu consigo. Antes disso, o único slot que eu tenho aqui eh, tinha era 5,5 e já

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** ocuparam.

**Julia Campos Torres Lage:** eu tentei, eu mandei na segunda lá e depois eu mandei para ele, ele não respondeu. Aí eu pedi a Ida para me ajudar.

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** Aí ele respondeu tipo agora. E aí,

**Rodrigo Silva De Carvalho:** Bom, se ele conseguir falar 18, a gente volta aqui e fala rapidinho,

**Julia Campos Torres Lage:** enfim,

**Rodrigo Silva De Carvalho:** só para alinhar como é que vai ficar o piloto.

  
  

### 00:01:46

  

**Julia Campos Torres Lage:** tá, não.

**Rodrigo Silva De Carvalho:** Eu entendi que ele evoluiu tudo,

**Julia Campos Torres Lage:** Beleza.

**Rodrigo Silva De Carvalho:** né? Então,

**Julia Campos Torres Lage:** É.

**Rodrigo Silva De Carvalho:** em teoria agora é combinar o piloto, a gente chamar o eles já estão brifados que eu já sinalizei,

**Julia Campos Torres Lage:** Eita,

**Rodrigo Silva De Carvalho:** mas Ah,

**Julia Campos Torres Lage:** ele falou que vai conseguir entrar assim.

**Rodrigo Silva De Carvalho:** entrou aí. Boa.

**Rafael Leonardo:** E aí, jovens,

**Julia Campos Torres Lage:** Acabei de ver.

**Rodrigo Silva De Carvalho:** E aí?

**Rafael Leonardo:** tudo bom?

**Julia Campos Torres Lage:** E aí, Rafa?

**Rafael Leonardo:** Pô, eu tinha terapia agora e aí o meu psicólogo precisou

**Rodrigo Silva De Carvalho:** Beleza.

**Rafael Leonardo:** remarcar a minha relia porque eu precisava muito. Enfim,

**Julia Campos Torres Lage:** Ah.

**Rafael Leonardo:** eh, pô, eu tenho boas notícias, na verdade.

**Rodrigo Silva De Carvalho:** Вот.

**Rafael Leonardo:** Só começar a apresentar aqui. Sì.

**Julia Campos Torres Lage:** Louis

**Rafael Leonardo:** Ah. Enquanto isso, eu vou abrindo pertido. Depois, pô, só um recap do que a gente falou até aqui. Acho que nada vai ser novidade, mas talvez olha a colocar para gravar. Ah, feito. Que que a gente tem agora?

  
  

### 00:03:43

  

**Rafael Leonardo:** Eh,

**Rodrigo Silva De Carvalho:** Boa.

**Rafael Leonardo:** pô, vou pular essa parte. Acho que, enfim, vocês sabem mais do que eu sobre sobre o o ofício que a gente recebeu ou, enfim, o compromisso com BAC, praz, etc. Eh,

**Rodrigo Silva De Carvalho:** Mhm.

**Rafael Leonardo:** só enfim, o que muda é que o P request analyzer ganhou algumas validações adicionais e tem uma ADR que foi publicada sobre essas configurações adicionais.

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** Eh, pô, todo PR que tiver na CD, na verdade, só em um dos repos na SCD, por enquanto, eh, time tem tempo para se organizar, Rodrigo. Eh, acho que a ideia é te dar visibilidade do que muda agora, mas todos os repositórios que tiverem sobre eh sobre esse escopo regulatório, digamos assim, ele vai receber essa label aqui do PQU analyzer. Eh, por que que isso é relevante? Porque não sei se você viu a mensagem que o Dani mandou hoje no Technology sobre, enfim, o novo sistema de métricas, etc. Eh, essa label vai ser uma dimensão de filtragem lá, eh, essencialmente. dá para separar eh e olhar para um recorte do que tá sendo eh do que é relacionado a PRS regulatórias, essencialmente. Eh, mas zero regressão, repositórios que estão fora da SCD continuam funcionando como antes.

  
  

### 00:05:06

  

**Rafael Leonardo:** Eh, e quais repositórios estão sujeitos a isso ou quais deveriam estar sendo excluídos é uma configuração dentro do do questionalizer. tem suport nursing e tal, por enquanto só contracts que eh tá recebendo enforcement porque serve como damo.

**Rodrigo Silva De Carvalho:** Hum.

**Rafael Leonardo:** Eh,

**Rodrigo Silva De Carvalho:** Deixa,

**Rafael Leonardo:** e aí tem dois chats

**Rodrigo Silva De Carvalho:** deixa eu te fazer uma pergunta. Tá,

**Rafael Leonardo:** que Ah,

**Rodrigo Silva De Carvalho:** tá simples de mudar. Em qual repositório a gente vai aplicar?

**Rafael Leonardo:** tá. Eh, eu, bom, eu posso mostrar depois da apresentação,

**Rodrigo Silva De Carvalho:** Tá bom?

**Rafael Leonardo:** mas é tranquilo.

**Rodrigo Silva De Carvalho:** Só só digo isso pelo seguinte, o BSP Contracts eh apesar de estar na SCD, ele não tá na minha gestão, ele tá lá em core components. Aí talvez ele, certamente ele vai fazer parte depois, mas a gente pode deixar ele para uma segunda fase. Eu acho mais fácil colocar um repo que tá com o time que estão comigo aqui. Aí só pra gente ajustar depois.

**Rafael Leonardo:** Ah, a gente já ajusta. Fechou. Eh, mas assim,

**Rodrigo Silva De Carvalho:** Boa.

**Rafael Leonardo:** você vai ver que é, cara, uma linha org num arquivo. Eh, e aí, putz, tem dois checks com cinco controles.

  
  

### 00:06:20

  

**Rafael Leonardo:** Eh, tem, começando de baixo para cima, tem o de incidente. Eh, então quando alguém marcar que um PR é emergencial, ele precisa incluir uma giro, uma issue type do tipo do board do BOP, eh, do projeto do BOP. Isso, isso não vale só para esse escopo, tá? Isso também vale pro geral. Eh, teve uma alteração recentemente, então, mas enfim, acabei entrando aqui. E aí tem um outro check que é o de compliência regulatória. Eh, o que que muda nesse nesse primeiro check? Matriz de aprovação diferente. Eh, eu vou comentar quais são os grupos. Eu não usei aqueles lá. Eh, eu acabei criando outros que tão mais em linha do que a gente combinou. Eh, enfim,

**Rodrigo Silva De Carvalho:** M.

**Rafael Leonardo:** o gira é obrigatório em caso de emergência, no, enfim, eh, no board do BOP, plano de rollback no corpo do PR ou eh plano de rollback documentado. Na verdade é e plano de rback documentado. Daí o time seleciona se o documentado é aplicável ou não. E se não é, ele é obrigado a descrever então o que que é. Eh, pô, matriz de aprovação. Os times acabaram ficando como tribe leadership para spec lead.

  
  

### 00:07:30

  

**Rafael Leonardo:** e tribe manager para manager e principal. Essencialmente essa é a única mudança. Ah, e bom, daí o Gira é obrigatório em caso de emergência,

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** isso vale para todos os escopos. Eh, antes só perplained exigiam alguma coisa, agora os emergenciais também vão exigir. Se não tem link válido, a gente só rejeita. Ah, e aí no caso de eh de pergency, só é aceito o prefixo BOP, eh a validação que vê se aquele ticket de fato existe. Então, e tá aberto.

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** Então, eh, você precisa colocar o ID de um BOP que ainda tá aberto. Eh, e aí sobre a mudança do body, é o PR template agora precisa ter essas duas sessões que são mutualmente excludentes. É, então ou você marca que esse PR é aderente e aí é um check isolado, ou você descreve no mínimo em 10 caracteres qual que é o o back plan específico para esse caso, se o default não for aderente. Eh, e aí ainda em hback plan, eh, a gente precisa que o arquivo hbackplan md exista ou pt.md, se tiver em português. É, o catalog info tem que ter annotation de Techdoc Hef e no MKD, que é o que o Techdoc Hef usa, precisa ter o RBC plan na navig navegation bar, né?

  
  

### 00:08:59

  

**Rafael Leonardo:** Essencialmente a documentação tem que tá indexada. É isso que isso quer dizer.

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** Eh, e aí, putz, checklist do de quais passos eu preciso cumprir eh para que para que eh o meu projeto possa possa ser rola dentro desse contexto. Eh, aqui é bom, confirmar se o rep tá dentro da ORG, não é tão verdade, porque eu não tô rolotando isso para ORG ainda. É, então a gente pode incluir o rep e suitar isso para verificar se o repo tá na lista de reposs aplicáveis, digamos assim. Eh, já mostro que lista é essa, mas eh inclui ele na lista de de locais onde a gente quer forçar esse tratamento

**Rodrigo Silva De Carvalho:** Tá bom.

**Rafael Leonardo:** diferente. Eh, precisa ter um rollback plan, que essencialmente pode ser igual aquilo que a gente tava conversando de é um revert. Eh, e aí esse revert a própria pipeline fazout. adicionar os markers a aquelas novas sessões que eu comentei no PR Template. Eh, só garantir que o catalogue que o catalogue info tenha a anotation correta e que o MKDX tá referenciando o plano de HBAC. Eh, e aí, eh, pro que tá sendo definido no catálogo info como tribe,

**Rodrigo Silva De Carvalho:** Угуm.

  
  

### 00:10:14

  

**Rafael Leonardo:** eh, só precisa garantir que as pessoas corretas fazem parte do leadership tribe e do Tribe Manager. Eh, putz,

**Rodrigo Silva De Carvalho:** Давай.

**Rafael Leonardo:** se alguém não tiver em algum dos times, eu posso incluir, tá tudo bem, mas essencialmente depois do Bootstrap é com IAM. Ah, e bom, eh, é isso. Tem o checklist de sete pastas que a gente, de seis passas que a gente precisa rodar. E tá feito. Deixa eu te mostrar onde.

**Rodrigo Silva De Carvalho:** Só, só uma dúvida do Rbeck aí, Rafael, rapidão. Eh, fiz uma mudança, aprovei, subiu, beleza. Sei lá, 2 horas depois identificamos um problema. O time vai conseguir submeter uma nova mudança planejada normal ou a gente vai estabelecer alguma janela de rollback para esses cenários? Sei lá, dentro de 24 horas eu não preciso necessariamente abrir uma nova mudança. Eu vou lá e faço um rollback. Isso permissível,

**Rafael Leonardo:** Cara,

**Rodrigo Silva De Carvalho:** por exemplo,

**Rafael Leonardo:** isso é mais processo do que algo eh, e por que que eu tô comentando? Porque eu, a única coisa que eu valido é se a tesca que você tá me dando ainda tá aberta. Então, se o time não fechou a IS gira, ele na teoria pode reutilizar a mesma ISU que já tinha sido usada antes para poder para poder usar como referência do PR de fixo.

  
  

### 00:11:48

  

**Rafael Leonardo:** Porque mesmo usando conventional commit, não é porque o título do PR é fixo, por exemplo, que eu vou exigir um BOP. Eu vou exigir o o tipo de card, ele tá relacionado com se a atividade é planejada ou não planejada. Se o o fixo não necessar, o fix não é planejado, né? Tipo, a gente não corrigir porque a gente planejava corrigir geralmente, mas se a pessoa marcar que é uma atividade planejada, ela só vai precisar da revisão do lead ou do spec daquele contexto para poder seguir. É só se ele marcar que é uma mudança emergencial, porque digamos que da pessoa tipo, putz, sei lá, eu fiz o rollout da atividade, movi a tarefa para Doni, por exemplo,

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** eh como eu não vou conseguir abrir a tarefa de novo, eh, eu precisaria adir um novo edit de tarefa. E aí, nesse caso, como não tenho novo edit de tarefa, eu vou ter que criar um BOP, eh, e aí usar o ID do BOP, que vai trigar, eh, um tipo de review diferente, né, que é o de emergencial.

**Rodrigo Silva De Carvalho:** Так.

**Rafael Leonardo:** Faz sentido.

**Rodrigo Silva De Carvalho:** faz.

**Rafael Leonardo:** Ja.

**Rodrigo Silva De Carvalho:** Só tô exercitando aqui cenários, eh, cenários de guerra, né?

  
  

### 00:13:04

  

**Rodrigo Silva De Carvalho:** cenário de caos que eu subi, deu muito ruim e eu só preciso fazer o rollback e não necessariamente eu eu abri uma emergencial.

**Rafael Leonardo:** Ah,

**Rodrigo Silva De Carvalho:** Justifica emergencial.

**Rafael Leonardo:** mas é que aí eu acho que acaba caindo naquilo,

**Rodrigo Silva De Carvalho:** Em teoria eu tenho um

**Rafael Leonardo:** acho que isso acaba caindo no que a gente eh discutiu no último encontro de até onde a gente quer dar

**Rodrigo Silva De Carvalho:** bop.

**Rafael Leonardo:** flexibilidade em um ambiente regulado, tipo a a gente eh naquela ocasião escolheu que não,

**Rodrigo Silva De Carvalho:** Sim.

**Rafael Leonardo:** mas

**Rodrigo Silva De Carvalho:** Tá bom. O fato de ter o plano de Robeck já é já é muito bom. Mas é acho que é nesse ponto que eu tô com dúvida ainda. Talvez eu só não tenha entendido mesmo, tá? O quando que o plano de RBEC ele vai ser acionado?

**Rafael Leonardo:** o plano de Robec, na verdade ele É, ele não é acionado automaticamente. Eh, acho que esse esse talvez seja o ponto de de comprovia, eh,

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** porque você descreve na por request e o plano de rback é diferente como seria no caso, ou você marca que o plano de rollback default do projeto é aplicável no contexto daquela mudança.

  
  

### 00:14:25

  

**Rafael Leonardo:** Digamos que eu tô fazendo uma DB migration porque não é retrocompatível, por exemplo. É,

**Rodrigo Silva De Carvalho:** Sim.

**Rafael Leonardo:** se o plano de rollback é p\*\*\*\* da revertout do revert, eh, isso quebraria porque, p\*\*\*\*, eu fiz uma uma migration que não vai poder satisfeita e tal. Eh, e aí nesse sentido, eu preciso eu deveria, é esperado que a pessoa descreva um um plano de rollback diferente do plano de rollback default para que a próxima pessoa que, enfim, ou ela mesma no caso, eh, que vai realizar o rollback daquela alteração, sabendo eh porque você teve um problema em produção, eh, essa pessoa vai ter que seguir os passos que foi descrito nesse PR que já foi emergeado, mas o plano de Robec que ele acontece depois que o PR é fechado e rolotado em produção.

**Rodrigo Silva De Carvalho:** Então, pois é, em termos práticos, subi, entreguei, é uma mudança retrocompatível, tá? Eu posso só fazer o rollback, não necessariamente mudei nenhum esquema. como que o devback. Ele vai ter que de fato abrir um outro PR, registrar uma nova mudança, seja planejada ou qualquer outro tipo, colher as aprovações e assim resolver o ambiente produtivo, ou ele consegue de fato entrar ali e aplicar umback com base naquele artefato que ele já tinha aberto e com base no que tá no plano?

  
  

### 00:15:56

  

**Rafael Leonardo:** Cara, no contexto da Fintec, sim, as pessoas conseguem. Eh, o único requisito é que tenha um cardio do B do BOP aberto, sem nenhuma aprovação no contexto da SCD. Eh, não dd, né, mas de persulados. Eu eh se for uma alteração do tipo emergência, eu preciso do review de um manager ou de um princip. Se for uma alteração do tipo planejada, porque ele eventualmente não fechou a tesca que já tava aberta, ele precisa de uma aprovação de um lead ou de um spec, mas ele sim precisa de uma nova aprovação porque é uma nova PR. Amen.

**Rodrigo Silva De Carvalho:** Tá? A gente só não garante que essa planejada que ele tá criando, que mesmo assim que mesmo que ela passe por aprovação, a gente tá executando o plano de Hbec que tava no plano, né? Porque pensa assim, eu criei uma mudança, aí eu coloquei o plano lá ou vou usar o default, que é o que você mostrou ali. Como é que eu vou falar em termos mais simples possível, tá? Como é que como é que eu habilito o roback sem eu ter que abrir uma nova PR? Eu só quero reverter o que foi para PRD, porque se eu abro uma nova mudança,

  
  

### 00:17:16

  

**Rafael Leonardo:** Nesse momento a gente não faz isso.

**Rodrigo Silva De Carvalho:** eu eu dou margem pro cara colocar uma nova implementação no meio. Tudo bem, vai passar por avaliação, code review, pipp, popó, mas eu eu dou margem para ele colocar um uma nova implementação ali e não necessariamente eu tô levando pra produção o que estava previsto dentro do plano de RBEC. Acho que é isso que eu tô querendo dizer.

**Rafael Leonardo:** Não, eh, assim, nesse momento a gente não faz isso, tá? Eh, e acho que se continuando com os moldes de de tipo de aprovação eh que a gente acabou escolhendo dentro do contexto da scd, a gente nem vai conseguir fazer. Porque eh uma vez que o commit foi para defult brand, eu preciso de um novo commit para poder desfazer aquela alteração, eh, seja ele de reverge. Só que como eu não faço commit na default branch direto, um novo commit na default branch significa um novo PR. E aí um novo PR significa passar de novo pelo mesmo fluxo de aprovação. Eh, o que o que a gente tá fazendo na Fintec? O Aurélio eh rola a gente roltou isso hoje, inclusive e a gente agora tem marcadores específicos que identificam quando o PR é só um PR de reverto. Então, a gente tá olhando para metadata e e chá reverso do comit, eh, contra parte do chá, na verdade, eh para garantir que não tem nada a nível de código ali, porque eh daqui a alguns dias a ideia é que a gente permita,

  
  

### 00:18:56

  

**Rafael Leonardo:** eh, a não aprovação de eh que a gente consiga esquipar a necessidade de aprovações, desde que o PR seja de fato só um revert,

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** mas eh mais ele seja emergencial. inicial e tem um ID de BOP válido, porque daí eu dou visibilidade para revertirs que de fato foram revertado pela UI do GitHub, eh, que estão acontecendo no ambiente, né? Essencialmente um um uma execução de um plano de rollback padrão, digamos assim. Eh, mas como a gente escolheu ter uma alçada de aprovação maior para mudanças emergenciais no contexto das mudanças reguladas, tipo, mesmo nesse contexto, isso não seria aplicável, porque eh, bom,

**Rodrigo Silva De Carvalho:** Ah,

**Rafael Leonardo:** a não ser que a não ser que o PR seja exatamente um contraparte do último PR

**Rodrigo Silva De Carvalho:** o

**Rafael Leonardo:** que entrou, tipo, eh, talvez a gente possa caminhar nesse sentido, mas a implementação ainda não tá pronta.

**Rodrigo Silva De Carvalho:** É.

**Rafael Leonardo:** A gente só tem a identificação de se é uma contraparte ou não, mas se a gente vai ignorar eh se a gente vai esquipar validações com base nisso, a gente ainda não fez o no restante do code base.

**Rodrigo Silva De Carvalho:** Não, não tem problema. Mas assim,

**Rafael Leonardo:** Sì.

  
  

### 00:20:07

  

**Rodrigo Silva De Carvalho:** acho que é essa sugestão que você deu processualmente, pelo menos para mim, tá? Ela funciona muito bem se a gente garantir que é o mesmo artefato que tá indo para PRD. O mesmo não, né, que é o novo comit. Na essência não é o mesmo, mas que a gente só tá revertendo o comete que foi feito. Se der para esquipar a aprovação, seria maravilhoso. Senão ela poderia cair até numa aprovação. Eu não vejo problema nesse primeiro momento. Mas isso isso para garantir o rback. A emergencial, eu entendo que a emergencial tem dois cenários. Um é de fato, poderia ser, que é o que você tá comentando, um rollback e aí exigir gira e tudo mais, mas eu também tenho cenários em que não necessariamente o PR emergencial está vinculado a uma mudança que subiu, pode ser algo que aconteceu e a gente só precisa abrir uma emergencial. Então eu acho que são dois cenários, né? Eu acredito, pelo menos, são dois cenários, cenário de emergencial efetivamente e o cenário de rollback que a gente comentou. E aí essa sugestão de garantir o resto e tudo mais, cara, isso aí seria fantástico pra gente, mas entendo que ainda não tá pronto e que teria que caber o ajuste

  
  

### 00:21:15

  

**Rafael Leonardo:** É,

**Rodrigo Silva De Carvalho:** ainda.

**Rafael Leonardo:** se não tivesse sido os eventos que aconteceram semana passada, você estaria pronto essa semana também. Mas enfim,

**Rodrigo Silva De Carvalho:** Sim, acho que a gente pode deixar como til do aqui essa parte do Hback,

**Rafael Leonardo:** eh,

**Rodrigo Silva De Carvalho:** cara. Funcionaria bem assim. Acho que vale bastante a pena.

**Rafael Leonardo:** boa. Eh, pô,

**Julia Campos Torres Lage:** M.

**Rafael Leonardo:** eu vou mostrar então o que é o arquivo de configuração que eu comentei. Eh, aqui eu não sei porque a gente deixa isso em S RC, mas aqui em src tem um config.

**Rodrigo Silva De Carvalho:** Так.

**Rafael Leonardo:** que é essencialmente o que o PQU Analyer aplica para todo projeto. E aí aqui no final tem um eh escopo regulatório onde você pode definir uma organization inteira. A gente não fez isso, a gente definiu repos e a gente pode ir só incrementando isso aqui.

**Rodrigo Silva De Carvalho:** Угу.

**Rafael Leonardo:** Então, putz, uma linha para cada rep que eu quero tratar dessa determinada maneira. fez o rollout disso para main branch tá valendo.

**Rodrigo Silva De Carvalho:** Beleza, simples.

**Rafael Leonardo:** Eh, bom, eh, isso que eu tinha para mostrar. Eu até tenho uma demo aqui no no BSP contracts, BSP Collaterals, que é o o R que eu tinha usado de test.

  
  

### 00:22:37

  

**Rafael Leonardo:** Ah,

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** se a minha máquina não desliga antes, porque ela tá com 9% de bateria. Beleza. Tá. Que que eu tenho aqui? Eh, por eu, é um commits aqui, tá? Tem zero file change. Eh, por eu, mas é um, enfim, mas é um commit. Eh, eu ter feito uma alteração aqui. Ele automaticamente me adicionou a de escopo regulatório com a anotaçãozinha de p\*\*\*\*, essa essa label existe por esse motivo. Não consigo tirar porque, enfim, eh consigo tirar, mas ele vai vir colocar de novo. Eh, bom, eu não vou esperar ele colocar de novo porque ele vai levar um tempinho para fazer isso, acredito, ele vai aparecer eh em alguns segundos.

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** E daí essencialmente eh esses são esses são, eh, os conteúdos que as pessoas do time vão ver. Então, primeiro eh, pô, eu preciso de duas aprovações de par e uma aprovação de teche. Ah, e aí quem é o time e habilitado para aprovação nesse caso? desse time aqui que só tô eu. Ah, e ah, boa. Esse outro aqui, eh, tem a questão do plano de holdback documentado.

  
  

### 00:24:07

  

**Rafael Leonardo:** Eh, não foi selecionado nenhuma das opções porque eu não tenho plano de rollback no request template, então por isso que ele não apareceu aqui no template. E eu também não tenho arquivo de hback plan no repositório e ele também não tá na madox, então ele quebrou três vezes nesse check, mas essencialmente ele vai passar por esses três cheques, todo PR, eh, e ele vai passar por esse cheque aqui, todo PR. Eh, nesse ré, por caso, que eu, enfim, vou precisar tirar porque senão vou causar ruído no fluxo do time. Mas esse é o processo de umbarding, né? ajusta eh incluir esse arquivo, faz ajuste nesse outro arquivo aqui. E acho que nesse caso até tinha chegado a ver o catalog info já tava aqui.

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** Eh, catalog catalog info. Ã, isso aí. Eh, por isso que ele não reclamou, senão ele teria reclamado também. Ah, e aí, bom, ajustados esses dois pontos, eu teria um approve nesse eh regulatório compliance aprovações eback plan. E daí ele me daria um eh ele não me daria um check falhando aqui. Como esse é requerido, eh, pô, não vou conseguir fazer o merge sem ele.

**Rodrigo Silva De Carvalho:** Entendi.

  
  

### 00:25:23

  

**Rafael Leonardo:** Ah, ó, voltou. É só o tempo dele processar o evento no

**Rodrigo Silva De Carvalho:** Uhum.

**Rafael Leonardo:** Hook.

**Rodrigo Silva De Carvalho:** Boa. Ja.

**Rafael Leonardo:** Boa. Eh, bom, próximos passos aqui, eh, pelo menos o que eu consigo imaginar, eu posso passar a lista para vocês no canal de quais grupos existem, eh, relacionado a essa matriz de aprovação para vocês poderem incluir as pessoas. Eh, e daí eu preciso de uma lista de reposs para poder eh, para que a gente, enfim, faça inclusão aqui no no catalog info, no catálog info não, no question analyzer. Eh,

**Julia Campos Torres Lage:** M.

**Rafael Leonardo:** e daí acho que o último ponto que falta, mas esse tá na doc que eu posso mandar. Ah, é verdade, não tinha mostrado isso. Nessa doc aqui, eu descrevo, é bom, eu descrevo tudo que eu preciso mandar,

**Julia Campos Torres Lage:** อ

**Rafael Leonardo:** na verdade, que é como eu faço o setup aqui no P request analyzer de novos repositórios, os arquivos que precisam existir, eh, só um dos dois é necessário, eh, o ajuste que eu preciso fazer no

**Rodrigo Silva De Carvalho:** Угуm.

**Rafael Leonardo:** no request template, eh a questão da integração do Techdoc e a referência no MK Doocs,

**Julia Campos Torres Lage:** M.

  
  

### 00:27:02

  

**Rafael Leonardo:** tá? Pô, feito isso, ah, daí tem a questão do time, só confirmar se ele existe. Eh, e com isso, cara, você tá o set para impurir o rap nessa lista

**Rodrigo Silva De Carvalho:** Boa. Easy.

**Rafael Leonardo:** aqui.

**Rodrigo Silva De Carvalho:** Eu levanto aqui os principais repositórios usados pela pela squad. Aí a gente elenca um ali para fazer o piloto, ver se tá tudo OK e aí depois a gente

**Rafael Leonardo:** Bom,

**Rodrigo Silva De Carvalho:** rolota.

**Rafael Leonardo:** fechou.

**Julia Campos Torres Lage:** Boa. Rodrigo, uma coisa sobre a parte de comunicação, considerando que a gente aqui já tá no ponto de fazer o piloto,

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** eh, você acha que é válido assim, porque nós nesse momento vamos eh eleger só esses repositórios da lista que você definiu? Então eu acho que é válido na comunicação a gente mencionar esses repositórios, né, para que as pessoas não não sei, senão as pessoas vão começar achar que tudo que for esse CD, todos os repositórios forem SCD, vão entrar nesse nessa lema.

**Rodrigo Silva De Carvalho:** É por isso que eu não queria comunicar extra time assim. Eu queria trazer a squad pra gente mostrar o processo.

**Julia Campos Torres Lage:** Hum. Tá,

  
  

### 00:28:07

  

**Rodrigo Silva De Carvalho:** Acho que essa apresentação do Rafael eh clarifica muito o que a gente discutiu e boa.

**Julia Campos Torres Lage:** tá beleza.

**Rodrigo Silva De Carvalho:** Acho tá bem simples.

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** O time já tá meio grifado,

**Julia Campos Torres Lage:** Então você

**Rodrigo Silva De Carvalho:** já vinha falando que a gente ia implementar esse processo,

**Julia Campos Torres Lage:** não,

**Rodrigo Silva De Carvalho:** então não vai ser nenhuma grande

**Julia Campos Torres Lage:** tá?

**Rodrigo Silva De Carvalho:** novidade.

**Julia Campos Torres Lage:** Então você não pensa da gente montar, da gente enviar uma comunicação visle que não, né? Mas tertivo passar o processo,

**Rodrigo Silva De Carvalho:** eh chamar o time 30 minutinhos aqui,

**Julia Campos Torres Lage:** né? É.

**Rodrigo Silva De Carvalho:** a gente passa o processo com eles e deixa todo mundo na mesma página. Acho que

**Julia Campos Torres Lage:** Tá bom.

**Rodrigo Silva De Carvalho:** melhor.

**Julia Campos Torres Lage:** Beleza. E aí quando bem mais paraa frente, né, dando certo,

**Rafael Leonardo:** Boa.

**Julia Campos Torres Lage:** a gente comita opção.

**Rodrigo Silva De Carvalho:** Aí a comunicação geral.

**Rafael Leonardo:** Bo.

**Julia Campos Torres Lage:** Tá

**Rafael Leonardo:** É, eu tentei me preocupar o máximo possível com a IUX,

**Rodrigo Silva De Carvalho:** Beleza.

**Rafael Leonardo:** porque cara,

  
  

### 00:28:45

  

**Julia Campos Torres Lage:** bom.

**Rafael Leonardo:** acho que, enfim, a gente deveria ser percebido no fluxo de trabalho da galera, mas é com a menor fricção possível para também não travar o fluxo de trabalho da galera. M.

**Rodrigo Silva De Carvalho:** Sim, com

**Julia Campos Torres Lage:** Sim, com certeza.

**Rodrigo Silva De Carvalho:** certeza.

**Julia Campos Torres Lage:** Eh, ótimo. Eh, então tá. Ô, Rafa. Se você puderalizar lá. Ah, outra dúvida. O grupo que eu pedi o pessoal então de Aim para criar, eu posso pedir para excluir, né? Senão vai ficar cheio de grupo. Ah, tá beleza. Eu explico para Dani lá, sem problema. E aí você envia os grupos que eu peço para eh eu peço não, na verdade você que vai ter que pedir, né, Rodrigo, para adicionar as pessoas que forem para ser adicionadas nos grupos também.

**Rodrigo Silva De Carvalho:** Eh, nesse momento são pouquíssimas pessoas, mas eu te mando aqui é rapidinho.

**Julia Campos Torres Lage:** Eh, que aí eu eu adiciono meu ticket lá, eu abro o ticket para eles poderem adicionar, não tem problema.

**Rodrigo Silva De Carvalho:** Tá bom, combinado. Mas muito bom, pessoal.

**Julia Campos Torres Lage:** Beleza,

**Rodrigo Silva De Carvalho:** Obrigado pelo apoio aí de sempre. Eh, vamos tentar pilotar isso na próxima semana,

**Julia Campos Torres Lage:** gente?

**Rodrigo Silva De Carvalho:** sem falta assim para garantir a o prazo que a gente tem lá com BENEM, porque acho que já tem novas auditorias rolando, já tem alguns reportes a serem feitos,

**Julia Campos Torres Lage:** Sim.

**Rodrigo Silva De Carvalho:** então acho que a gente já sai sai na frente aí com o piloto feito. Belê?

**Rafael Leonardo:** Boa. Inclusive, até precisava tirar algumas dúvidas contigo, Júlia, sobre o que que eu tô devendo de resposta nesse contexto, porque eu não vou nem perguntar se eu tô eh enfim, tô assumindo que eu tô

  
  

### A transcrição foi encerrada após 00:30:13

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr