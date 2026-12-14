# **ð Observações**  

 jul. 6, 2026

## **Rafael / Aurelio - Café**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br)

Anexos [Rafael / Aurelio - Café](https://calendar.google.com/calendar/event?eid=MG1hM3NxM25udWM2ZGFhbHE1YTU4bGpkaHIgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?usp=drive_web&tab=t.x7hpb5mov1tt) 

  
  

### **Resumo**

Debates sobre automação, observabilidade e infraestrutura focados na eficiência operacional, padronização de repositórios e integração de inteligência artificial.  
  
**Fluxo de trabalho e IA**  
Discussões sobre gestão de carga de trabalho via regras de comunicação e automação de threads com ferramentas locais. A adoção de bots diminui a carga operacional e facilita decisões.  
  
**Infraestrutura, MCP e Auditoria**  
Debates sobre falhas de hardware, autenticação no Model Context Protocol e necessidade de simplificar acessos. Decidiu-se versionar outputs do GitHub Manager para melhorar a auditoria de repositórios.  
  
**Observabilidade e automação técnica**  
Definição de baselines de monitoramento e janelas de validação pós-deploy para assegurar a saúde das aplicações. O uso de comentários para identificar refatorações automatizará o backlog de desenvolvimento.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Analisar integracao CORK: Investigar a configuracao do bote utilizado por Rafael para automacao de respostas no Slack e integracao com o Obsidian.
  - \[Aurelio Saraiva\] Discutir autenticacao MCP: Conversar com o time de Seguranca da Informacao sobre o uso de uma solucao da Cloudflare para registro e autenticacao de Model Context Protocol.
  - \[Rafael Leonardo\] Refatorar script GitHub: Realizar melhorias no repositorio de gestao do GitHub e abrir um pull request para registrar as alteracoes.
  - \[Aurelio Saraiva\] Testar automacao deploy: Executar testes nos processos automatizados de deploy criados via GitHub Actions para validar o fluxo de desenvolvimento autonomo.
  - \[Aurelio Saraiva\] Listar Projetos: Listar 2 ou 3 projetos para o piloto de instrumentacao e rollback.
  - \[Rafael Leonardo\] Criar Canal: Criar um canal de comunicacao temporario para coordenar o experimento e as atualizacoes.
  - \[Rafael Leonardo\] Contextualizar Equipe: Comunicar a equipe na reuniao diaria sobre os planos de teste e a experimentacao do processo autonomo.
  - \[Rafael Leonardo\] Limpar Propriedades: Remover propriedades nao reconhecidas nos repositorios do Backstage e da Creditas para otimizar o sistema.

  
  

### **Detalhes**

  - **Gestão de Prioridades e Fluxo de Trabalho**: Aurelio Saraiva e Rafael Leonardo discutiram os desafios de lidar com a carga de trabalho atual, onde tudo é tratado como prioridade, gerando caos operacional ([00:03:04](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.gvi9rcrpdhgj)). Rafael Leonardo mencionou a adoção da "regra de Napoleão" para gerenciar comunicações, que consiste em ignorar mensagens por cerca de três dias para verificar se as questões se resolvem sozinhas, a menos que haja anexos críticos ou solicitações da chefia. Aurelio Saraiva complementou que utiliza uma estratégia similar, marcando mensagens como salvas para revisão semanal, e utiliza bots para resumir threads e sugerir respostas, facilitando a tomada de decisão ([00:04:03](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.88nxz2c4p8fd)).
  - **Automação com IA e Ferramentas de Conhecimento**: Foi discutido o uso de bots para auxiliar nas respostas de threads e gestão de conhecimento. Rafael Leonardo relatou testar um bot conectado ao Obsidian e ao Slack, que avalia threads e gera rascunhos de resposta com base na base de conhecimento. Aurelio Saraiva mencionou que também utiliza processos automatizados conectados ao Slack e testou modelos locais, embora tenha enfrentado dificuldades com o consumo excessivo de recursos das máquinas ([00:05:02](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.9q3todfjxt95)).
  - **Confiabilidade de Hardware e Gestão de Equipamentos**: A conversa abordou falhas recorrentes em máquinas Apple (MacBooks), com relatos de superaquecimento e travamentos definitivos, tanto em modelos Intel quanto M1 ([00:07:18](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.qcqxywf6y59d)). Aurelio Saraiva destacou a dificuldade logística de devolver equipamentos não utilizados, como um MacBook extra que permanece em posse de Aurelio Saraiva por falta de processos de recolhimento adequados pela empresa ([00:08:19](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.ionthkp9kass)) ([00:10:05](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.a0z2nrff24hc)).
  - **Integração de MCP e Desafios de Autenticação**: Foi discutido o uso do Model Context Protocol (MCP) e as dificuldades de autenticação e gerenciamento de chaves ([00:11:07](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.9z018qp1kszb)). Aurelio Saraiva e Rafael Leonardo debateram a necessidade de simplificar o acesso a esses protocolos, evitando processos morosos via tickets de IAM ([00:12:20](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.cub5x2sq588j)). Rafael Leonardo sugeriu a utilização de soluções da Cloudflare para gerenciar registros de MCP e reaproveitar autenticação do Access, visando eliminar a fricção atual ([00:13:15](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.qdpuynuj02wr)).
  - **Desafios de Atualização do Developer Hub**: Aurelio Saraiva e Rafael Leonardo identificaram um problema técnico relacionado a plugins de frontend defasados no Developer Hub, o que impede a utilização de funcionalidades experimentais de autenticação, como o registro de dispositivos. Foi mencionado que o plugin de frontend utilizado atualmente foi descontinuado, mas ainda suportado, criando um impasse para a adoção de métodos de autenticação mais modernos para MCPs ([00:15:36](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.upi6a087nox6)).
  - **Gestão de Repositórios e Bypass de Regras**: Aurelio Saraiva expressou a necessidade de realizar processos automatizados em repositórios que exigem "bypass" de commits na branch principal ([00:17:33](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.lsmtggxopmq2)). Rafael Leonardo pontuou que o problema não é o ato em si, mas a possibilidade de que mais pessoas acessem essa permissão de forma descontrolada, mencionando um incidente anterior envolvendo Pedro Correr, que utilizava indevidamente o bypass, o que levou à remoção de seus acessos ([00:18:32](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.fqwb8vhhammd)) ([00:24:40](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.7cqffkayxo0o)).
  - **GitHub Manager e Automação de Processos**: Aurelio Saraiva detalhou o uso de um projeto próprio, o GitHub Manager, baseado em scripts Python rodando no CI, que normaliza repositórios adicionando times à Product Technology, arquivando repositórios e garantindo acessos ([00:19:34](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.2d6d7dnmi8lw)) ([00:21:50](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.1bxlt97vfvlz)). Foi decidido que, para aumentar a visibilidade e auditoria, o output desses scripts será versionado dentro do próprio repositório, criando um diretório de scripts para registrar as execuções ([00:20:31](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.h1rhceb9si2x)) ([00:23:44](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.s8fbs2gfzirr)).
  - **Desenvolvimento Autônomo e Backlog Automatizado**: Aurelio Saraiva apresentou o plano de criar processos autônomos para gerar backlog de segurança, refatoração e cobertura de testes. A ideia é automatizar a abertura de Pull Requests (PRs) com correções, utilizando ferramentas como o Code Rabbit para revisão, visando reduzir a necessidade de intervenção humana em tarefas repetitivas e triviais ([00:27:44](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.wwwryzwkp4zm)).
  - **Observabilidade e Baseline de Monitoramento**: Rafael Leonardo explicou que a squad de observabilidade está definindo baselines obrigatórios para aplicações, incluindo monitores de disponibilidade e de anomalia de taxa de erro ([00:32:34](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.nmdbc2s45wb0)). O objetivo é que, ao ter essas métricas, seja possível verificar programaticamente se uma aplicação atende aos objetivos de negócio, facilitando a automação de verificações pós-deploy ([00:34:05](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.58awtdgldswu)).
  - **Validação Automatizada de Deployment**: Foi discutida a implementação de uma janela de validação de 5 minutos após o deploy, onde o sistema monitora se os indicadores de saúde da aplicação apresentam alterações ([00:35:32](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.klulddk46qlh)). Rafael Leonardo explicou que o sistema de deploy (via cap) possui mecanismos para evitar condições de corrida (race conditions) durante essa fase, bloqueando novos deploys até a conclusão da validação ([00:36:49](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.vpsv3y685auw)). Aurelio Saraiva sugeriu que essa janela de tempo e os critérios de validação sejam parâmetros configuráveis por aplicação ([00:42:27](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.vi36lavv96oh)).
  - **Custos e Testes de Campo de Observabilidade**: Rafael Leonardo mencionou a preocupação com os custos da ferramenta do DataDog, que cobra por committer, gerando um impacto financeiro relevante ([00:40:18](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.p7bb3emj1ee)). Para viabilizar testes, foi proposto envolver pessoas chave como Woodson, Joseph, Jean e Alan para auxiliar na instrumentação de aplicações core, utilizando-as como campo de teste para os novos processos de observabilidade e rollback automático ([00:43:55](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.qwh9egtfdmoi)).
  - **Uso de Comentários FIXME para Automação**: Rafael Leonardo sugeriu utilizar comentários do tipo "FIXME" no código como gatilhos para que a IA identifique pontos que necessitam de refatoração, gerando automaticamente itens no backlog. Aurelio Saraiva concordou que a abordagem é válida e pode ser implementada via pipelines que analisam o código em busca dessas marcações ([00:48:06](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.swe5pe6u4ofx)).
  - **Métricas de Uso Autônomo e Próximos Passos**: Rafael Leonardo compartilhou métricas de uso autônomo, indicando que, na última semana, 56% das PRs foram classificadas como autônomas, considerando critérios de contribuição de IA (como Claude e Copilot) ([00:51:30](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.gnebbgx7li4u)). Aurelio Saraiva propôs, como próxima melhoria, uma limpeza nas propriedades não reconhecidas no Creditas e Backstage, visando tornar o sistema mais enxuto e estrito quanto aos dados permitidos ([00:53:47](https://docs.google.com/document/d/1F2ZD-PNt-WItov5aYd0kS_XFru6uJ3o8f6aA5dUmwrc/edit?ouid=108913238464406425154#heading=h.jvqxueh5xtj4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=7M-ZV0BNAyYKybJoGtzvDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **Rafael / Aurelio - Café - Transcrição**

### **00:03:04**

  

**Aurelio Saraiva:** E aí, Rafa? E você?

**Rafael Leonardo:** Opa, olha ele aí. Eu tava terminando de escrever uma mensagem,

**Aurelio Saraiva:** Nossa,

**Rafael Leonardo:** aí eu entrei e fechei a câmera e tal, mas tava

**Aurelio Saraiva:** não, não, eu tava aí,

**Rafael Leonardo:** aqui.

**Aurelio Saraiva:** acabei de sair tretando uma reunião. Caramba,

**Rafael Leonardo:** Que isso,

**Aurelio Saraiva:** a galera só me bota em furada,

**Rafael Leonardo:** cara?

**Aurelio Saraiva:** cara. Cacete. Vou dizer,

**Rafael Leonardo:** Pô, eu vou eu vou te confessar que eh nesse sentido eu era até mais feliz quando eu era spec,

**Aurelio Saraiva:** hein?

**Rafael Leonardo:** cara, porque p\*\*\*\*, é cada é cada bola quadrada que a que a galera chuta e p\*\*\*\*, você tem que fazer embaixadinho e passar pra frente.

**Aurelio Saraiva:** Então é que é que quando você tá como eh só spec,

**Rafael Leonardo:** Ч.

**Aurelio Saraiva:** né? Ah, você não descobre o caos que é que é para para as coisas chegar até o time para executar no geralmente spec. Beleza, chegou a implementação ali, né? Vamos pensar na solução e vamos trabalhar nela, né?

  
  

### **00:04:03**

  

**Rafael Leonardo:** Já

**Aurelio Saraiva:** Só comigo.

**Rafael Leonardo:** comigo

**Aurelio Saraiva:** Mas assim, só que já chegou pronto já praticamente, né? Uma definição, né? Agora, agora não, agora você tá envolvido aí no no caos e 1 milhão de coisas rolando ao mesmo tempo,

**Rafael Leonardo:** total

**Aurelio Saraiva:** de priorização ao mesmo tempo e que tudo é prioridade, mas nada é prioridade.

**Rafael Leonardo:** É, cara, eu tenho, nesse sentido, eu tenho usado aquela regra do Napoleão. Não sei se você conhece, mas p\*\*\*\*, me mandou mensagem, eu vou ver daqui a três dias, assim, dependendo da coisa. A não ser que a Fá venha de anexo ou enfim, o chefe da Fá ou chefe do chefe da Fá, porque p\*\*\*\*, senão na maioria das vezes, as coisas se resolvem sozinhas, cara.

**Aurelio Saraiva:** Sim, cara. Eu, cara, tem um monte de mensagem aqui, cara, que eu simplesmente eu não às vezes não respondo. Eu levo um levo um pouco mais de tempo. Na verdade assim, eu vou lá e marco assim para salvos para depois e aí uma vez por semana eu dou uma olhada lá se eu ainda preciso interagir na trad.

  
  

### **00:05:02**

  

**Aurelio Saraiva:** Aí quando eu vejo a trad, né? Aí eu pego a trad e mando no cork, faz assim, faz um resumo, tá que tá acontecendo. Aí eu falo: "Beleza, toma essa decisão aqui e comenta na trada,

**Rafael Leonardo:** Total,

**Aurelio Saraiva:** comenta na trade." OK, fechou. um problema menos resolvido.

**Rafael Leonardo:** cara. Eu tô testando um botezinho para brigar por mim,

**Aurelio Saraiva:** M.

**Rafael Leonardo:** inclusive. Eh, p\*\*\*\*, tô testando uma, tô testando usar um uma knowledge base no Notion. Eh, mas eu confesso que o formato, p\*\*\*\*, ainda não tá legal. Eh, talvez eu mude a abordagem, mas eh se eu vou eh pô recencialmente treinando com eh coisas que eu considero na hora de responder uma trader contexto e aí tempos em tempos, uma vez a cada 6 horas eu peço para ele gerar draft e require na strad. Em alguns casos eu simplesmente eu vou lá repostar, eh, mas sem aquela p\*\*\*\*,

**Aurelio Saraiva:** Aha.

**Rafael Leonardo:** isso foi respondido pelo Claud e tal. Eh, parece que sou eu mesmo que tô respondendo. Ainda não tá redondo, p\*\*\*\*.

  
  

### **00:06:18**

  

**Rafael Leonardo:** Sei lá, deve estar respondendo 10% das minhas trejes,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** mas eh mas já é alguma coisa,

**Aurelio Saraiva:** Mas isso no tá usando no para fazer

**Rafael Leonardo:** cara. Eu tô usando obsidian, na real. Eh, me me enganei. Eu tô usando obsidian como como knowledge base e aí eu tenho

**Aurelio Saraiva:** isso.

**Rafael Leonardo:** cork que tá conectado no slack e conectado no knowledge base. Daí de tempos em tempos ele tem um trigger que avalia as trades que ele ainda não olhou e cria um draft reply com base naquilo que ele sabe sobre mim que tá dentro do obsidian.

**Aurelio Saraiva:** Ah, legal, hein? Vou dar uma olhada nisso aí. Eu uso o aí ele tem todo o processo, né? Mas conectado também ao cork, né?

**Rafael Leonardo:** Total. É,

**Aurelio Saraiva:** Ai

**Rafael Leonardo:** eu usei o obsidian porque na época não tinha, não tinha conector pro não tinha aprovado.

**Aurelio Saraiva:** ai.

**Rafael Leonardo:** Falei: "Ah, f\*\*\*-se, o obsidio é sorte muito mark down, velho". Daí eu tenho um um plugin lá do Git que faz comit do que tá. Então, tipo, eu meio que não vou perder se a máquina crashar.

  
  

### **00:07:18**

  

**Rafael Leonardo:** Eh, aí vai

**Aurelio Saraiva:** Mhm. Cara, teve um que eu eu instalei um tempo atrás,

**Rafael Leonardo:** filhão.

**Aurelio Saraiva:** cara, que era local, cara. Tinha um monte de modelo, assim, eu não lembro exatamente o nome agora, cara, mas eh ele fazia praticamente a mesma coisa que o Nion, só que com um monte de modelo público, né, 100% local. Só que aí só,

**Rafael Leonardo:** Caraca.

**Aurelio Saraiva:** só que aí começou a consumir muito do da máquina aqui e não só máquina, consumi muito do meu tempo aqui para eh deixar as coisas redondas,

**Rafael Leonardo:** Pô,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** se você tá que tá com M5 Pro tá reclamando de consumir muito da máquina, eu não vou nem procurar, velho.

**Aurelio Saraiva:** Não é que é é que é, por exemplo, é que isso aí tava rodando modelo, né? Então,

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** eh, quando rola quando rola o modelo,

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** eh, cara, não tem máquina que resolva também, né?

**Rafael Leonardo:** Total,

**Aurelio Saraiva:** Dependendo do que você faz ali, destrói a máquina, né? Eu tenho medo de queimar a máquina, né?

  
  

### **00:08:19**

  

**Rafael Leonardo:** pô. E para a troca é difícil,

**Aurelio Saraiva:** Eu eu não.

**Rafael Leonardo:** né? Porque cara,

**Aurelio Saraiva:** Isso.

**Rafael Leonardo:** como é que a logística aí na Espanha,

**Aurelio Saraiva:** Eu não vou ter outra máquina dessa aqui.

**Rafael Leonardo:** cara? Total, total.

**Aurelio Saraiva:** E assim, o Mac queima, cara. Queima fácil. Já, eu queimei dois Mac já.

**Rafael Leonardo:** c\*\*\*\*\*\*, eu não sabia

**Aurelio Saraiva:** assim em nove não,

**Rafael Leonardo:** disso.

**Aurelio Saraiva:** eh, em se anos, tá? Em se anos que não sei se queimou essa simplemente, cara, deu um crash e não ligava de jeito nenhum dos dois Mac já.

**Rafael Leonardo:** c\*\*\*\*\*\*. Eh, eu tive um problema com o M1 que eu tava usando que,

**Aurelio Saraiva:** Sim.

**Rafael Leonardo:** brother, eh, fritou. E aí eu fiz um fresh start, tipo, zerei para config de fábrica. Cara, o processador tava um lixo, velho. Você não conseguia frete install,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** você não conseguia abrir o Chrome. E aí eu abri um falei: "Galera do Sc,

**Aurelio Saraiva:** Nossa.

  
  

### **00:09:11**

  

**Rafael Leonardo:** vocês vão ter que me ajudar aí, cara. Eu não sei o que aconteceu. Eu sei que não funciona mais. E o que desenrolou com ele depois, eu não sei,

**Aurelio Saraiva:** Aham.

**Rafael Leonardo:** mas esse foi o mais próximo que eu cheguei de crashar uma máquina.

**Aurelio Saraiva:** Sim. É, então, pelo que eu entendi na época, cara, a gente teve vários problemas com um lote da Apple que veio com problema, começou e simplesmente crashar, né? E tiveram que devolver, sei lá, o que que fizeram, tá? Eh, tanto que for no Brasil ainda, cara. Ah, eu ainda tava no Brasil essas duas vezes ainda. O da Espanha e esse daqui, cara, ainda tá tá de boa. Não, não queimei. Ou seja, o que prova que talvez seja esse lote realmente aí que tava com problema da e era M1, né? Né?

**Rafael Leonardo:** Ага.

**Aurelio Saraiva:** Não, nem era M1 na época ainda, tá?

**Rafael Leonardo:** Nossa,

**Aurelio Saraiva:** Nem era M1 ainda. E aí,

**Rafael Leonardo:** alentão

**Aurelio Saraiva:** cara, deu crash nas duas máquinas que eu peguei, né?

  
  

### **00:10:05**

  

**Rafael Leonardo:** é o destruidor de máquinas esse Aurélio, né? O terror do time de operações.

**Aurelio Saraiva:** Não foi minha culpa que não deram a máquina ruim.

**Rafael Leonardo:** Não foi minha culpa que não me deram o Intel Power Red para trampar, né?

**Aurelio Saraiva:** Pois é, posso fazer nada, cara. Apesar que eu ten eu tenho dois Mac aqui ainda, tá? Acreditas.

**Rafael Leonardo:** c\*\*\*\*\*\*, né?

**Aurelio Saraiva:** Porque não porque o outro ninguém quer pegar o outro de volta, cara.

**Rafael Leonardo:** No.

**Aurelio Saraiva:** Eu eu perguntei para Creditas aqui da pro Guilherme aqui da Espanha. Cara, eu tô um MEC aqui, então não manda para manda pro Brasil. Aí eu falei com a com a Fá, pessoal, não, não, devolve paraa Espanha. E aí liguei, quer devolver? Então tá aqui comigo ainda. Ninguém quer receber de volta.

**Rafael Leonardo:** Off do Aurélio vai ter 10 service tag de equipamento para devolver.

**Aurelio Saraiva:** Nossa, cara, aí vai ficar aqui. Eu espero que E é é uma máquina boa, tá? A parroda ali é M1 na verdade ainda, mas ela é cara, o CPU o CPU dela e a quantidade de memória RAM é

  
  

### **00:11:07**

  

**Rafael Leonardo:** B para rodar modelo local,

**Aurelio Saraiva:** altíssimo.

**Rafael Leonardo:** cara. Ô, desperdiçado isso aí. Aproveita enquanto M1 ainda frita, pô.

**Aurelio Saraiva:** Então, o cara pensando em fazer isso aí, mandar botar o Cloud Bot aí.

**Rafael Leonardo:** Exatamente. E aí você chama o Cloud Code pelo celular, porque a integração no Eu eu tava para testar inclusive no celá para ver se melhorou, porque o dispet era uma bosta. Eh, pô, não consegui usar direito, mas eles prometem que agora você vai conseguir usar o Cloud Code pelo a versão do CLI pelo mobile. Eu tô curioso para ver isso aí, cara.

**Aurelio Saraiva:** Se der certo ser muito bom.

**Rafael Leonardo:** Pô, várias vezes, sei lá, eu vou, tô no banheiro, aquele momento de concentração, você putz, para tal coisa, eu podia fazer não sei o que lá. Droga, não posso esquecer até eu conseguir chegar na máquina. Já dá um despete do agentezinho, cara.

**Aurelio Saraiva:** É, cara, eu sinto falta às vezes de não ter conectado as coisas no no celular que poderia estar 100% conectado em tudo já. Não tem que marcar um por um.

**Rafael Leonardo:** f\*\*\*. Eh, pô, falando no início, a minha minha meu desperdício de tokens do final de semana foi pegar aquele seu PR abrindo o MCP do developer Hub.

  
  

### **00:12:20**

  

**Rafael Leonardo:** E aí eu tava tipo, mano, não dá para pegar uma chave só que é a que a gente usou lá no plugin no back end,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** entregar na mão de todo mundo falando agora a gente tem MCP, usem essa mesma chave compartilhada com

**Aurelio Saraiva:** Eu cadastrei no Light LLM. Tá,

**Rafael Leonardo:** Ah, boa, boa.

**Aurelio Saraiva:** tá,

**Rafael Leonardo:** Tá, eu tava uma abordagem

**Aurelio Saraiva:** tá, isso. Tá cadastrado lá. Dá para pedir eh o Felipe,

**Rafael Leonardo:** diferente,

**Aurelio Saraiva:** na verdade eu cadastrei não tá o Felipe, tá? Pedi pro Felipe Dias cadastrar e aí dá para pedir pro pro time de AM ali

**Rafael Leonardo:** tá?

**Aurelio Saraiva:** e cada um uma chave, né? Só que eu tiro com o Felipe aqui, cara, não tem uma outra forma da gente resolver isso aqui, cara. Tem todo mundo tem que pedir uma chave para ali para conectar no MCP.

**Rafael Leonardo:** Bo

**Aurelio Saraiva:** Eu queria alguma coisa. Não dá para deixar o MCP aberto eh para todo mundo tec sem autenticação aqui, sabe? dentro privado, alguma coisa assim, não tem uma uma magia para eu colocar direto no harness lá da, sabe?

  
  

### **00:13:15**

  

**Aurelio Saraiva:** ee disponibilizar o MCP automaticamente, tá todo

**Rafael Leonardo:** Cara, troca uma ideia com o Ítalo de Infosc da A gente a o

**Aurelio Saraiva:** mundo?

**Rafael Leonardo:** bom Mateus em conjunto com a Fá tão tão puxando isso. Talvez você já tenha ouvido com outras palavras, mas eh eles estão vendo eh um esquema pra gente usar uma solução da Cloud Flar de registro de MCP eh que essencialmente traria essa capacidade pra gente. Então,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** cara, você registra o MCP na Cloud Flare, consegue reaproveitar a autenticação e autorização do Access.

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** E aí, como todo mundo tá com ARP instalado, eh, tem, tipo, não é o ARP que faz isso, mas tem uma solução de MDM da Cloudflor que poderia passar a gerenciar o seu arquivo de eh o ser.jon lá, o cod.j, do J para registrar NCPs de forma arbitrária, conforme você tem acesso. p\*\*\*\*, é muito f\*\*\*. O, o que eu tava testando inclusive nesse final de semana era eu tava pegando aquele seu PR, eu ia pegar o token do de registro do MCP, ia passar pro workers, eh, para usar o workers para registrar o MCP via ARP na minha máquina. Então, essencialmente, eu usaria a minha credencial do Google para me autenticar na CloudF.

  
  

### **00:14:33**

  

**Rafael Leonardo:** E aí a Cloudfida com a autenticação desse MCP.

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** Depois, como ele é read only, meio que não teria o problema de todo mundo compartilhar um mesmo token lá no backstage. Eh, mas para MCPs que são read, eventualmente precisam de autenticação e autorização, dá para usar esse mesmo esquema da Cloudf

**Aurelio Saraiva:** É, então é,

**Rafael Leonardo:** também.

**Aurelio Saraiva:** então vou vou trocar uma ideia lá, cara, para ver como é que a gente faz. Por isso que eu nem mandei mensagem dizendo que tava disponível o MCP ainda, né? Por causa que, cara,

**Rafael Leonardo:** Eu vi.

**Aurelio Saraiva:** se eu não, como é que eu simplifico esse negócio aqui? Não dá para abrir 100 ticket para IAM assim para para poder

**Rafael Leonardo:** Pô, essa user experience orientada ticket é puxada,

**Aurelio Saraiva:** usar, sabe?

**Rafael Leonardo:** cara.

**Aurelio Saraiva:** É, eu não posso nem reclamar porque eu criei alguns processos via ticket também.

**Rafael Leonardo:** Total. Ah, mas bom, tem lugares em que algum alguma fricção faz parte, mas para até acesso a um MCP de leitura de documentação de algo que você já tem acesso, porque a galera já tem acesso ao developer hub, tipo,

  
  

### **00:15:36**

  

**Aurelio Saraiva:** Já tem,

**Rafael Leonardo:** qual que é a diferença?

**Aurelio Saraiva:** já tem. Eu só tô simplificando, né? É, eu queria e eu queria usar dentro do Cloud Cork, né?

**Rafael Leonardo:** Exat

**Aurelio Saraiva:** Assim, não é nem meu maior uso dele não é nem no cloud code. O cloud code é eu vou ali cadastro bonitinho ali, né? Mas eu quero, cara, quero usar dentro do cloud work lá para criar visualizações da do

**Rafael Leonardo:** total. E e pô, muito f\*\*\* porque e eu versão mais rec,

**Aurelio Saraiva:** ecossistema.

**Rafael Leonardo:** mas a gente não migrou o plugin de frontend ainda. Daí não dá para usar aquele, porque eu ia usar o experiment lá de registro de device, que é como a galera normalmente faz para para MCP e tal, mas p\*\*\*\*,

**Aurelio Saraiva:** Oh.

**Rafael Leonardo:** não dá para fazer isso ainda no eh em algumas atualizações recentes, eles mudaram o plugin de frontende, de desenvolvimento de fronte. O que a gente tá usando foi deprecado. É, só que ele ainda é suportado e aí a gente tá usando ele.

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** A gente atualizou o developer hub, mas não atualizou o plugin frontende.

  
  

### **00:16:37**

  

**Aurelio Saraiva:** Ah, é. Nossa, não tinha nem percebido esse detalhe. faz tempo que não mexo tanto no no projeto.

**Rafael Leonardo:** E e aí por isso que não dá para usar, porque aquele MCP que você ativou e ele tem um o método de autenticação de B token compartilhado, mas ele também tem uma suture experimental de registro de de device, que é aquele fluxo de tipo, p\*\*\*\*, você dá um MCP login, ele abre um rolê no browser, pede o ID do um ID que ele gerou randomicamente no device, se você coloca lá no browser numa sessão no developer hub e ele volta com token de registro daquela

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** máquina.

**Aurelio Saraiva:** tem. É, não sabia disso

**Rafael Leonardo:** Tem só que para usar você tem que estar novo frontend,

**Aurelio Saraiva:** não.

**Rafael Leonardo:** você tem que estar novo plugin de autenticação. A gente não atualizou nenhum dos dois ainda,

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** só que é experimental,

**Aurelio Saraiva:** a gente bota é experimentar o o novo plugin

**Rafael Leonardo:** então talvez quebre tal, mas enfim. Ah, não,

**Aurelio Saraiva:** frontend.

**Rafael Leonardo:** não é experimental esse método de registro do MCP, mas é f\*\*\*-se.

**Aurelio Saraiva:** Ah, tá.

  
  

### **00:17:33**

  

**Rafael Leonardo:** Tipo,

**Aurelio Saraiva:** É, tanto faz, né? Não é, não tá rodando em

**Rafael Leonardo:** exato,

**Aurelio Saraiva:** produção.

**Rafael Leonardo:** tipo tier 3 low impact, mano. É onde tem quiser experimentar o mesmo,

**Aurelio Saraiva:** Falando de tier 3,

**Rafael Leonardo:** velho.

**Aurelio Saraiva:** eu tava olhando lá que eh vocês criaram entidades lá, né, do tier, né, customizadas.

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** Ele não tinha visto.

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** Eu achei que vocês já tinham criado as propriedades lá no no catálogo info

**Rafael Leonardo:** Ah,

**Aurelio Saraiva:** lá.

**Rafael Leonardo:** a gente criou as entidades para poder facilitar fiem essas paradas, né? Mas essencialmente criamos.

**Aurelio Saraiva:** Massa, massa. Eh, cara, eu queria ver contigo eh duas coisas, tá? Hã, não, não, não, é, é de boa,

**Rafael Leonardo:** Vi

**Aurelio Saraiva:** de boa. Eh, não, eu queria falar com você sobre o ponto do do dos bypé ali, tá? Que eu vou precisar fazer muito deles ainda, sabe? Só paraa gente alinhar algumas coisas aqui,

**Rafael Leonardo:** não,

  
  

### **00:18:32**

  

**Aurelio Saraiva:** para não ficar um negócio

**Rafael Leonardo:** não. Eu, eu não só eh tentando tirar algum desconforto.

**Aurelio Saraiva:** muito

**Rafael Leonardo:** Não reclamei de você dando bypass de comit na Brain, na main, mas assim, a gente tem aquele centro e lá vai fumaça repositório, não porque o Aurélio deu bypass,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** mas porque mais pessoas podem dar bypass.

**Aurelio Saraiva:** Ah, não,

**Rafael Leonardo:** Acho que esse é o

**Aurelio Saraiva:** não, não, isso assim não. Eh, mas eu acho que eu eu me incluo nesse processo aqui, tá? E eu acho ruim, tá? Eh, fiquei pensando, cara, bastante, né?

**Rafael Leonardo:** ponto.

**Aurelio Saraiva:** Eu acho ruim bastante eh eu rodar um monte de script aqui, dando um monte de de commit na master, só que ao mesmo tempo, né, eh não faz nenhum sentido eu abrir 900 PR porque eu vou inflar o as métricas, né? Eu vou inflar métrica com um negócio muito pequeno e fora fora que assim vou triggar um monte de gitubi automaticamente de assim para para alterar uma propriedade, tá? Que que eu tava pensando aí, cara? Eh, a gente usar aquele o GitHub Manager lá, sabe o que eu que eu uso lá para gereniciar o GitHub lá?

  
  

### **00:19:34**

  

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** Hã?

**Rafael Leonardo:** não manja

**Aurelio Saraiva:** Ó,

**Rafael Leonardo:** não.

**Aurelio Saraiva:** eu já tinha compartilhado com vocês. Cadê?

**Rafael Leonardo:** É, eu claramente perdi um pacote porque

**Aurelio Saraiva:** Inclusive,

**Rafael Leonardo:** deixa eu ver se eu acho ele aqui

**Aurelio Saraiva:** é o é o projeto que que arquiva automaticamente o o os

**Rafael Leonardo:** rapidão.

**Aurelio Saraiva:** repositórios, ó.

**Rafael Leonardo:** Beleza, escrito em Python.

**Aurelio Saraiva:** Esse aí fácil.

**Rafael Leonardo:** Não vou conseguir. Achei aqui. Vou conseguir contribuir.

**Aurelio Saraiva:** É fácil, na verdade, assim, é um negócio bem simples,

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** tá? São os script Python muito simples que roda no CI, né? Que na verdade é o meu token, tá?

**Rafael Leonardo:** p\*\*\*\*, não tá com não tá com classificação de tier,

**Aurelio Saraiva:** Então,

**Rafael Leonardo:** cara. Olha.

**Aurelio Saraiva:** não tá.

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** É,

**Rafael Leonardo:** mas tudo bem.

**Aurelio Saraiva:** não tá não.

**Rafael Leonardo:** Mas tudo bem.

**Aurelio Saraiva:** É, não tá. Eh, dá para usar isso aí, eu acho.

  
  

### **00:20:31**

  

**Aurelio Saraiva:** O que que dá para fazer, cara? Eh, porque assim, eu vou precisar rodar vários processos aí, tá? E eu acho que faz sentido, talvez pelo menos tá registrado os scripts que foram executados e o momento que foi executado pra gente ter visibilidade do que que foi feito,

**Rafael Leonardo:** Так.

**Aurelio Saraiva:** né? Eh, por exemplo, pegar esse CSV que eu venho pegando, porque assim, eu pego o eu leio o catálogo, né? Gero um, gero Google Sheet, né? E vou reorganizando tudo tudo via catálogo, que é mais rápido, né? Do que eh de outra forma, né? pego tudo isso aí e leio todo esse processo e e altero o catálogo info, né, com as informações adicionais, né? Eh, eu acho que dá para pegar esse CSV aí, né, jogar no repositório, né, como um registro ali no processo para rodar via, né, para ficar um pouco mais fácil pra gente ter visibilidade dessas coisas que vão rodando aí, que eu vou ter que rodar um monte ainda mais aí e cara vai surgir um monte de comit

**Rafael Leonardo:** Cara, eu acho, tem coisa aqui olhando por cima que tem overlap com o que o Safe Settings faz e era pra gente já ter roloutado e tá usando Safe settings se a gente não tivesse tido incidente de segurança.

  
  

### **00:21:50**

  

**Rafael Leonardo:** Eh, mas enfim, nem tudo é perfeito. E eu posso falar aqui para um incidente de segurança porque você participou.

**Aurelio Saraiva:** Não, mas mas ele mas mas ele também vai fazer ele faz comit também para reorganizar.

**Rafael Leonardo:** Não, não é isso que eu ia falar. Tem algum overlap, tipo gestão de propriedade do rapo, sei lá, quem que é o time que tá no rapo? quem que é, se o r tá arquivado ou não e esse tipo de coisa, dá para reforçar por ele.

**Aurelio Saraiva:** Ah, isso sim, isso sim. É isso, porque ali eu eu faço três coisas ali,

**Rafael Leonardo:** Mas arquivo de configuração que eu

**Aurelio Saraiva:** tá? E o Git, o Gitm faz três coisas, tá? Ele pega todo mundo que foi adicionado na ORG,

**Rafael Leonardo:** Угу.

**Aurelio Saraiva:** tá? Eh, e adiciona automaticamente em product technology, tá? Porque eh I aim sempre esquecia de processo, sempre rolava problema de acesso. Então ele faz isso aí eh diariamente, né, garantindo que todo mundo, todo usuário tá em PRTEC. O outro ponto é ele pega diariamente todos os repositórios novos que foram

  
  

### **00:22:37**

  

**Rafael Leonardo:** Угу.

**Aurelio Saraiva:** criados e adiciona para technology como permissão de escrita em todos os repositórios, garantindo que todo mundo tem acesso a qualquer repositório, porque outro problema. por exemplo, eu ia lá criar um repositório, mas eu colocava só o meu time. Aí ninguém mais tinha acesso à aquele aquele repositório. Até que alguém descobre que mandando o link que descobriu que existia um repositório que precisava de acesso.

**Rafael Leonardo:** Isso é f\*\*\*.

**Aurelio Saraiva:** Então ele meio que faz essa normalização e o arquivamento, né?

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** O arquiva. É, mas são três coisas que poderia ser jogada pro para outra ferramenta,

**Rafael Leonardo:** É,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** mas aí tem uma coisa que o seu rapo faz e o Safe Serings não vai fazer, que é atualização de arquivo mesmo. Então, p\*\*\*\*, tem que mexer no codeer, tem que mexer no catalogue info, isso não vai ter como. É, pô, talvez uma sugestão, porque o lance eh usar usar o GitHub como forma de versionar, ele vai trazer visibilidade pra gente até a página dois, porque o GitHub mantém, acho que por 90 dias os logs de execução do do RAM.

  
  

### **00:23:44**

  

**Rafael Leonardo:** Eh, então depois disso a gente meio que perde visibilidade. Eh, cara, talvez vale subir uma pasta aqui, tipo um diretório scripts, eh, e aí versionando o rolê meio migration mesmo, tá ligado? Eh, p\*\*\*\*, esse é o script XPTO que eu executei no dia tal, eh, para que para que a gente consiga ver, tipo, por mais que a gente perca o link do build, a gente consiga ver a íntegra do script que foi

**Aurelio Saraiva:** Ah, dá para botar isso no próprio C.

**Rafael Leonardo:** executado.

**Aurelio Saraiva:** Eu pego o output do script e comito no próprio repositório automaticamente.

**Rafael Leonardo:** Boa, boa. Pode ser.

**Aurelio Saraiva:** Eu posso tipo um output ali, sabe?

**Rafael Leonardo:** Aham. Mas eh mais pensando em em gerar tracking pro restante da galera,

**Aurelio Saraiva:** também.

**Rafael Leonardo:** mas assim, eu de eu vou fazer vou dar umas mãozadas nesse rap aqui também, cara. Eh,

**Aurelio Saraiva:** Não, vai lá, vai

**Rafael Leonardo:** tem umas coisinhas que eu queria mexer e aí,

**Aurelio Saraiva:** lá.

**Rafael Leonardo:** bom, vai parecer que foi Aurélio que fez, então para mim é melhor ainda, porque daí,

**Aurelio Saraiva:** Tá lá.

**Rafael Leonardo:** enfim, no blame,

  
  

### **00:24:40**

  

**Aurelio Saraiva:** Tudo bem?

**Rafael Leonardo:** exatamente.

**Aurelio Saraiva:** Não, não para.

**Rafael Leonardo:** Só prometo abrir pro request antes de sair fazer impersonando você.

**Aurelio Saraiva:** Tranquilo, sem problema. Manda, manda a bala ali. Eh, mas eu acho que é uma boa, cara, registrar aí, tá? Porque eu sou, eu também sou, eu, eu, cara, eu sou chato também quando a galera conhece da BP e aí eu mesmo for lá bypass

**Rafael Leonardo:** É,

**Aurelio Saraiva:** também.

**Rafael Leonardo:** mas acho que de novo, o mecanismo de bypass deveria, a gente deveria revisar de forma contínua, porque, cara, quanto menos tiver sendo usado e quanto menos pessoas tiverem acesso, melhor. É, p\*\*\*\*, sem repositórios,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** sem catalogue info sendo mexidos recentemente. Eu peguei um do Jeff que não fez sentido, do Jeff de Foundation. Eh, tipo que eu olhei assim e falei: "Cara, não tem por isso daqui tá tendo comit na main não ter catalogue info e não faz sentido o Jeff ter permissão de dar bypass no no na rule lá de de exigência

**Aurelio Saraiva:** Ага.

**Rafael Leonardo:** do quick analiz

**Aurelio Saraiva:** Não, eu lembro que, cara, eu lembro também do do lembra do Pedro Pedro Correr, cara?

  
  

### **00:25:50**

  

**Aurelio Saraiva:** Não não sei,

**Rafael Leonardo:** Aha.

**Aurelio Saraiva:** não sei como em que momento ali assim. Ele tava com aer da do GitHub, do GitHub, né, dando bypass no CI assim aí lá no Conga, inclusive.

**Rafael Leonardo:** Aí é f\*\*\*,

**Aurelio Saraiva:** Aí eu, cara, quando eu olhei aquele negócio ali,

**Rafael Leonardo:** velho.

**Aurelio Saraiva:** cara, na mesma hora eu tirei ele do Aler, né? Eu nem avisei. Aí, tirei ele de Aler, né? E aí ele saiu de férias,

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** quando voltou já não tinha mais e aí deix quieto.

**Rafael Leonardo:** não soube usar.

**Aurelio Saraiva:** Mas cara,

**Rafael Leonardo:** Me dá o brinquedo de volta.

**Aurelio Saraiva:** aí beleza, né? Assim, e se for o os principal, né, e tudo mais, cara, beleza. A galera tá dando bypass por causa que precisa de alguma sessão. Agora era um manager, né? Ou seja, nem tá botando mundo código, né?

**Rafael Leonardo:** para fazer rollout de rota que ainda tava respondo coisas sem autenticação,

**Aurelio Saraiva:** Olá,

  
  

### **00:26:37**

  

**Rafael Leonardo:** brother. Não, p\*\*\*\*.

**Aurelio Saraiva:** beleza. Eh, acho que esse esse era os pontos que queria alinhar. E aí, outra coisa, cara, é aí se você quiser também fazer alguns testes aí, eh, eu vou precisar daquele PR lá do que você já aprovou que eu não consegui com as

**Rafael Leonardo:** Ah, eu vi,

**Aurelio Saraiva:** permissões ainda

**Rafael Leonardo:** eu pedi pra galera do time fazer um outro review,

**Aurelio Saraiva:** do

**Rafael Leonardo:** mas cara, se Deixa eu ver se a gente já tem. Ah, boa, já temos um da Mari. Ah,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** já foi mergeado.

**Aurelio Saraiva:** Ah, já foi. Eu deixei al lá.

**Rafael Leonardo:** Boa, foi mergiado. Não, Ih, não, não, desculpa, desculpa, desculpa. Eh, eu tava vendo PR errado. Eh, hub actions WS

**Aurelio Saraiva:** Tá.

**Rafael Leonardo:** Authentication.

**Aurelio Saraiva:** só explicar o tô criando, tô fazendo alguns testes aí de algum processo de desenvolvimento automatizado, 100% autônomo, que todas e a ideia é que toda segunda-feira,

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** por exemplo, ele gera um backlog de madrugada, por exemplo, olhando três coisas, né?

  
  

### **00:27:44**

  

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** Вот.

**Aurelio Saraiva:** falhas de segurança mapeadas que precisam ser resolvidas. Daí ele vai abrir um backlog, né? Eh, refactory, na aplicação de melhorias que precisam ser feitas. E e o outro que queira, o outro esqueci já. Ah, acho que era ah, cobertura cobertura de testes. Ele ia analisar cobertura de testes, ia abrir backlog automaticamente.

**Rafael Leonardo:** Угу.

**Aurelio Saraiva:** Nada muito crítico em termos de de mudança, né? A ideia é que ele gere backlog, né? e processos autônomos durante o dia, vai pegando issos vai ser criado automaticamente backlog e vai criando eh PRS automaticamente,

**Rafael Leonardo:** p\*\*\*\*, f\*\*\*.

**Aurelio Saraiva:** criando peres automaticamente com processo, cara. Eh, aí eu quero testar algumas aplicações para ir direto a à produção, né? Aí, muito provavelmente é usando o code rabbit ali, assim para para fazer o code review, né? Se ele aprovar, né, fazer um automar isso para prod, né,

**Rafael Leonardo:** Uhum.

**Aurelio Saraiva:** em alguns projetos. Cara, acho que a gente tem que começar a testar algumas coisas automatizadas aí, porque senão, cara, não dá para ficar abrindo perra o tempo inteiro.

  
  

### **00:28:57**

  

**Rafael Leonardo:** p\*\*\*\*, total, total. Eh, e review automatizado também, porque não dá para revisar tudo, cara.

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** Acho que PR de doc, PR de essencialmente increase de code coverage, tipo, de testage, não só, enfim, só vai assim, vamos confiar que a IA não vai tentar chitar nos testes. Eh, acerte igual a igual a 1 + 1. Eh, tipo, não aparecendo coisa assim, tá tudo certo, cara.

**Aurelio Saraiva:** Não. E aí assim, eu quero, eu eu queria pegar alguns projetos, cara, mandar mandar alteração e código direto paraa produção assim, sabe?

**Rafael Leonardo:** Угуm.

**Aurelio Saraiva:** que é eh projeto que realmente estão na linha na na linha de frente. Claro, não vou pegar um person diretamente, mas eu tô pensando em abrir um uma branch, uma branch à parte, né, e e deixar um processo de merge automaticamente para uma brand muito específica para testar o o quanto que a aplicação, o quanto que os o processo automatizado, né, tá gerando possibilidade de quebrar aplicação. Só que aí eu vou jogar isso para um projeto separado, uma brin separada, né, que aí ele faz deploy separado, mas ele tá ali no contínuo, né, analisando com

**Rafael Leonardo:** Aham.

  
  

### **00:30:13**

  

**Rafael Leonardo:** É, cara,

**Aurelio Saraiva:** continuamente.

**Rafael Leonardo:** a gente a gente já passa coisa que a gente não sabe explicar como funciona pra frente. Acho que ter alguém fazendo isso de forma automatizada, tranquilo, mano. É só mais um dev no time. Inclusive o Ferry já foi mergeado, tá? Confirmei aqui.

**Aurelio Saraiva:** Ah, a legal, p\*\*\*\*.

**Rafael Leonardo:** É.

**Aurelio Saraiva:** Depois eu vou fazer uns testes ali. Eu tô fazendo eh tô fazendo processo automatizado tudo via Git RB action, né?

**Rafael Leonardo:** Uhum.

**Aurelio Saraiva:** Então é fácil colocar em algum repositório

**Rafael Leonardo:** É, é isso. Tipo,

**Aurelio Saraiva:** novo.

**Rafael Leonardo:** dá para dá para esquedular e transformar isso num organization workflow, tipo, é, é de boa. Top

**Aurelio Saraiva:** Eh, deixa eu ver.

**Rafael Leonardo:** demais.

**Aurelio Saraiva:** E aí, outra coisa que ia perguntar para ti, cara, aquele ponto do Robec avançou alguma coisa do Rob

**Rafael Leonardo:** Ponto do Robec.

**Aurelio Saraiva:** do núcleo automaticamente. Hback do de deploy em produção, por exemplo, do da branch acabei de acabei de mergar.

**Rafael Leonardo:** mais ou menos. Eh, agora a gente consegue identificar automaticamente quando eh via por request analyzer,

  
  

### **00:31:24**

  

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** quando o per que você tá abrindo é um per de reverte. A gente só não tá eh a gente só não tá deixando mais soft o processo de de aprovação disso. Acho que, enfim, dá pra gente ver se a gente quer fazer eh, principalmente se for um revert e se tiver um e se for um PR emergencial, porque hoje a gente ainda tem alguma fricção de exigência de code review. Eh, esquipar isso completamente é uma PR mais,

**Aurelio Saraiva:** Ah, não, mas eu não queria,

**Rafael Leonardo:** só que isso ainda eu tô falando de algo manual,

**Aurelio Saraiva:** mas eu não quero Mas eu não quero skipar. Eu acho que a gente tem que skipar isso. Eh, o que eu tô dizendo é que eu acabei de fazer um merge ali,

**Rafael Leonardo:** tá?

**Aurelio Saraiva:** por exemplo, a Ia, tá? Vamos, vamos tirar o mando do processo.

**Rafael Leonardo:** Uhum.

**Aurelio Saraiva:** A I fazer o merge do processo, né, de uma brand que acabou de criar e e a gente tem eh uma certa nível de confiança no no núcleo, tá? De que ele tá analisando, por exemplo, se aumentou a taxa de erro da aplicação e ele conseguir reverter aquele pode automaticamente porque deu problema, né?

  
  

### **00:32:34**

  

**Rafael Leonardo:** Então, eh, sobre esse ponto em específico, eh, não, tipo, a gente não tem algo implementado ainda, Mas a gente já avançou em alguns aspectos eh nas últimas semanas, inclusive no po request analyzer de até, pô, a gente tinha até 10:30, mas você tem mais 8 minutos.

**Aurelio Saraiva:** Tem, tem sim.

**Rafael Leonardo:** Ah, então fechou. Deixa eu te mostrar uma parada aqui.

**Aurelio Saraiva:** M.

**Rafael Leonardo:** Eh, acreditas critas prog vai. Ah, a, eu tô ajudando a galera da squad de observabilidade com a definição de alguns baselines de de como a gente observar as paradas. Então, aquelas ADRs que o Joseph abriu, a gente muito possivelmente vai fazer umas alterações aí antes de estarem prontas para review, mas ficar mais boa. Eh,

**Aurelio Saraiva:** Esses dias aí eu acessei, tava 12 horas de sessão para insirar.

**Rafael Leonardo:** ele depois de 12 horas.

**Aurelio Saraiva:** Não, 12 horas. Mas aí tá aí 8 horas escrito para você.

**Rafael Leonardo:** Ah, tá. É, depende da row. Essencialmente vai ser 8 ou 12 horas,

**Aurelio Saraiva:** Ah, é depende da roller. Ah, tá.

  
  

### **00:34:05**

  

**Aurelio Saraiva:** Eu eu cliquei uma delas ali assim, apareceu 12 horas. Aí de repente tava 8 horas de

**Rafael Leonardo:** tá?

**Aurelio Saraiva:** novo.

**Rafael Leonardo:** Que que a gente tem no P request analyzer? Tem três tipos de objeto que existem no cluster que agora existem aqui dentro, que são data do Dog Monitor, Data Dog Dashboard e Data Dog SLO. para monitor. Agora a gente consegue o monitor state de forma programática. O que que a galera de observabilidade tá

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** trampando agora? naquela DR que você viu, tem alguns monitores que a gente tá definindo como obrigatórios, eh, que o time vai ter que definir, eh, em relação à jornada da um, um, um tipo, eu preciso ter um monitor que me diga se aquela aplicação tá atendendo o objetivo de negócio dela ou a finalidade dela. No caso do P request analyzer, eh, esse daqui é um monitor de disponibilidade, esse outro é um de anomalia de error rate. E aí o no data é porque ele não tem erro, então então ele tá no estado desejado.

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** Eh, essencialmente com esses dois caras, se um deles começar a alarmar, eu sei que eu tenho problema. Ponto. Eh, o que a galera de observabilidade tá fazendo é, p\*\*\*\*, como é que a gente rola isso?

  
  

### **00:35:32**

  

**Rafael Leonardo:** Como é que a gente começa a ter isso em toda a aplicação da Creditas?

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** Eh, tem algumas eh tem algumas mudanças que a gente vai sugerir nas próximas semanas. Uma delas é monitor de disponibilidade. A gente consegue criar de forma programática. O núcleon vai lá e cria, tá tranquilo? Eh, monitor que me diz se a aplicação tá atendendo o objetivo dela, seja um error hate anômalo, por exemplo. Eh, o que, enfim, não diz muito sobre aplicação, mas eu tenho algum problema, eh,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** os times vão precisar criar e taguear de uma forma eh, adicionar. tendo essas tags, cara, eu consigo de alguma forma quickção tá funcionando ou não. Eh, o passo subsequente é tendo observabilidade, alguma cobertura desse monitor dentro da Creditas, eh, o time de Developer X vai ajustar o ciclo de deploy do Cleditas para que, porque hoje, tipo, o que que o Cleditas faz? Ele faz um creditas render por baixo dos planos, pega o app manifest transforma em 50.000 linha de aí ele usa o cap para aplicar essas 50.000 linhas de quando o cap vê que tudo que ele pediu foi alterado, ele ele fala que o deploy foi concluído e a gente termina o

  
  

### **00:36:49**

  

**Aurelio Saraiva:** M. Hm.

**Rafael Leonardo:** fluxo de deploy aí hoje. Eh, qual que é o próximo passo? Depois de terminar o deploy do cap, a gente pretende continuar mantendo o clitas rodando por uma janela de tempo a ser definida. Eh, inicialmente a gente tá considerando 5 minutos para que uma vez esse eh uma vez os monitores da aplicação não tendo, enfim, eh começado a alarmar, eu não considero que aquela que aquela implantação, enfim, teve alguma mudança de comportamento. Então, eu simplesmente concluo o deployment depois de dois depois de 5 minutos,

**Aurelio Saraiva:** Mas isso bloquearia,

**Rafael Leonardo:** porque eu não tive mudança de

**Aurelio Saraiva:** isso ficaria bloqueado. o GitHub,

**Rafael Leonardo:** estado.

**Aurelio Saraiva:** por exemplo, no processo deploy até que isso conclua.

**Rafael Leonardo:** O cap se autobloqueia,

**Aurelio Saraiva:** Ah, tá.

**Rafael Leonardo:** tem um esquema de manja aqueles manja.

**Aurelio Saraiva:** Mas isso não bloquearia o Mas não isso não bloquearia o Git Act. O Git concluiria normalmente.

**Rafael Leonardo:** Então, não, na verdade, duas coisas pro deployment atual, eh, isso faria com que o action continuasse rodando. Então, o usuário ainda,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** o usuário tá vendo que o deployment dele terminou, mas que o deployment dele tem alguma etapa de

  
  

### **00:37:55**

  

**Aurelio Saraiva:** Ah, tá. Então essa etapa de validação é ela,

**Rafael Leonardo:** validação.

**Aurelio Saraiva:** ela ainda seria visível no GitHub.

**Rafael Leonardo:** acreditas que não parou de rodar ainda essencialmente. E aí para outro, tipo, o que que eu tenho de risco, cara?

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** Se alguém foi meou um outro PR em cima e aí só que eu tenho uma validação de deployment ocorrendo. O que que acontece? Eh, você vai seguir com build, tá tral lá, tudo normal. Só que o cap tem um esquema de, sabe aquele state lock do terraform para evitar o riscondition?

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** Cap tem o mesmo esquema. É, então eu essencialmente consigo fazer o teu creditas deploy falhar porque o cap já tem um deployment ongo e aí você tem que

**Aurelio Saraiva:** Tá legal, legal. Leão, é porque eu ia comentar que assim,

**Rafael Leonardo:** esperar.

**Aurelio Saraiva:** é importante talvez o GitHub não eh continuar bloqueado, né? Ou seja, que ele tá rodando ainda, né? Porque a gente consegue reaproveitar a a fit do GitHub de Magic Kway,

**Rafael Leonardo:** Hum.

**Aurelio Saraiva:** corretamente, né?

  
  

### **00:38:52**

  

**Aurelio Saraiva:** Então, por exemplo, isso que isso que você citou,

**Rafael Leonardo:** Tá.

**Aurelio Saraiva:** por exemplo, de riscondition, né, a gente conseguiria gerenciar, né, com o próprio eh mer killer, ou seja, que ou seja, que eu só vou conseguir mergear quando o projeto terminar. Quanto tempo eu posso mergear depois que o projeto terminou? Olha, depois que o último o último deploy correu, eu só posso fazer deploy 10 minutos depois, né? Eh, temas regras desse jeito aí, né? E se a gente conseguir padronizar o GitHub, por exemplo, se a gente padroniza o CI, tá, que a gente tava falando aí das aplicações, tá? Eh, consegui automatizar o as configurações do repositório, tá? usando a ferramenta lá que vocês tinham citado, a gente consegue estabelecer alguns padrões aqui, né, que simplifica bastante esse processo aqui também, né? Porque aí, cara, aí eu posso ter, por exemplo, fazendo merge automaticamente, né? E o próprio merge kill vai gerenciar esse processo sozinho, né?

**Rafael Leonardo:** Isso dá para configurar via safe settings. Eh, cara, é de boa de fazer isso nascer em todos os repositórios,

  
  

### **00:40:18**

  

**Aurelio Saraiva:** A gente coloca com todos os repositórios que tem CLIT tem projeto do rodando com Space.

**Rafael Leonardo:** certo? Mas assim, essencialmente nesse momento a gente tá fazendo esse trampo fundacional, então a gente nem tá estendendo o CDTA para olhar para isso ainda,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** porque a gente precisa de alguma forma conseguir saber se a aplicação teve alguma degradação ou não. Depois que ela depois que rolou o merch, a gente tem duas alternativas, ou essa que a gente tá construindo dentro de casa ou a gente paga 10 eh 8 por com interativo pro Data Dog, eles entregam isso pronto pra gente. É, por enquanto a gente tem por comitter,

**Aurelio Saraiva:** 8 pro comit. Não, pro deploy ele sim.

**Rafael Leonardo:** por comitter, por comitter,

**Aurelio Saraiva:** Ah, pro com a Ah, pro comit é nossa,

**Rafael Leonardo:** por usuário. São 8 xes 300 usuários.

**Aurelio Saraiva:** é uma facada aí.

**Rafael Leonardo:** Exatamente.

**Aurelio Saraiva:** E aí, que e robô também conta como usuário.

**Rafael Leonardo:** Eh, no contexto do datadog, sim, com preço diferente.

**Aurelio Saraiva:** Ah, filha da mãe.

**Rafael Leonardo:** Pois é.

**Aurelio Saraiva:** E vou cobrar 100$ para cada robô.

  
  

### **00:41:23**

  

**Rafael Leonardo:** Cara, é mais barato, na real, então daria para fazer com que o único comitter ativo em todos os projetos fosse só o Aurélio, por exemplo. Mas eh, enfim, tem que ver isso aí.

**Aurelio Saraiva:** Mas a gente consegue pagar para uma pessoa só,

**Rafael Leonardo:** E ah, p\*\*\*\*,

**Aurelio Saraiva:** para um usuário só ou obrigatório ter para todo mundo para habilitar

**Rafael Leonardo:** eu não, eu preciso ler as entrelinhas,

**Aurelio Saraiva:** isso?

**Rafael Leonardo:** cara. Não, não tenho certeza.

**Aurelio Saraiva:** Porque assim, a gente pode fazer os testes desse processo se funciona e também se o quanto compensa, né? Se a gente conseguir, por exemplo,

**Rafael Leonardo:** Mas

**Aurelio Saraiva:** para algum, enquanto a gente tá fazendo todo fundacional, né, eh, a gente poderia ter aquele agente de que eu tô falando ali de fazer o processo automaticamente, né, em alguns repositórios e validando alguma alguma alguns cenários com uns vários específicos, né? Poderia fazer um, mas assim, é ideia só, tá?

**Rafael Leonardo:** eh o lance É,

**Aurelio Saraiva:** Nem existe nem existe o projeto ainda direito, né?

**Rafael Leonardo:** exato, exato. Mas daí o lance é isso faz parte de uma feature maior, que é um rolê chamado C visibility que essencialmente cria um check no GitHub, que você pode tornar obligatório.

  
  

### **00:42:27**

  

**Rafael Leonardo:** Eh, e aí esse se visibility você configura regras na console do datadog. Então, ah,

**Aurelio Saraiva:** Okay.

**Rafael Leonardo:** eu quero que eh eu quero depois que um deployment acontece, eu quero que eu acompanho um determinado monitor durante X tempo. Eh, enfim, essencialmente disso que eles estão tratando, mas é o serviço é bem massa, só é caro para c\*\*\*\*\*\*. E aí eu não sei como é que eles identificam comerter ativo. Preciso ver se aí

**Aurelio Saraiva:** Ah, a gente deve pegar pelo comit, né? O Merge, né? Quem fez o meio do

**Rafael Leonardo:** a eu me pergunto se ele se ele olha para quem fez o seria tão ingênuo para olhar

**Aurelio Saraiva:** deploy?

**Rafael Leonardo:** quem quem fez o merge do deployment porque daí eu posso ter 50 committers no na na pro request, mas só uma pessoa fazendo merge. E aí eu vou cobrar por uma só.

**Aurelio Saraiva:** Eh, relativamente fácil por lá dessa forma aí.

**Rafael Leonardo:** Eh M.

**Aurelio Saraiva:** Boa. Mas legal esse negócio aí de esse ponto. Ah, um ponto aí só de essa janela que você comentou, né? Ela poderia ser um parâmetro configurável também, né, para aplicações, né, algumas aplicações ter e uma janela de monitoramento

  
  

### **00:43:55**

  

**Rafael Leonardo:** É o o que a gente pode fazer,

**Aurelio Saraiva:** diferente.

**Rafael Leonardo:** inclusive, se você conseguir me listar, se uns dois, três projetos, potencialmente esses que estão fazendo parte dessa po, eh, cara,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** a gente coloca o o Woodson, o Joseph e o Jean para acompanharem de perto, porque essencialmente o Woodson e o Joseph é quem estão fazendo eh cuidando dessa parte de instrumentação. Eh, então eles já, p\*\*\*\*,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** colam contigo e ajudam você a criar eh monitors e SLS para para essas apps. O que não vai ser tempo perdido e vai ser eh e vai ser hora de voo pra

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** gente em relação a teste de campo da da DR. Eh, e aí o lance de colocar o Gan e o Alan, que são as duas pessoas que tm developer experience, é mais para refinar essa essa parte da interface eh do como é que eu consumo esses dados que Observability tá colocando no ar e transformam isso numa interface que faz sentido no creditas. Eh,

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** assim, dá para dá para já fazer isso agora,

**Aurelio Saraiva:** legal.

**Rafael Leonardo:** cara.

**Aurelio Saraiva:** Ah, legal.

**Rafael Leonardo:** Começa uma po antes

**Aurelio Saraiva:** Eu acho que dá para Sim, dá para pegar aí, cara.

  
  

### **00:45:06**

  

**Aurelio Saraiva:** E eu ia usar, por exemplo,

**Rafael Leonardo:** de

**Aurelio Saraiva:** o processo de fazer deploy automaticamente nas aplicações ali, né? E eu ia usar o backoffice, backoffice platform, né? Sua ferramenta de frontend em si, né? Então, se eu causar um incidente ali, né? É fácil eu resolver o processo, né? É diferente, por exemplo, de perso, né?

**Rafael Leonardo:** tal.

**Aurelio Saraiva:** Eh, eu deixar um processo de bypass ali assim para fazer com que o bote consiga fazer merge do

**Rafael Leonardo:** Cara, mas mesmo no caso de person,

**Aurelio Saraiva:** pern

**Rafael Leonardo:** tipo, beleza, você não quer fazer merge automaticamente, mas bora, mas bora já começar a olhar para SLO e monitor.

**Aurelio Saraiva:** e o o monelamento monelamento eu acho que vale, tá? Não, o monteamento eu acho que é válido,

**Rafael Leonardo:** É isso,

**Aurelio Saraiva:** tá? Eu acho que eu eu tenho algumas aplicações pra gente fazer uns testes,

**Rafael Leonardo:** é isso,

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** tá?

**Aurelio Saraiva:** Aí que são algumas aplicações que são corda acredit que são cara long e persons, né? e

  
  

### **00:45:58**

  

**Rafael Leonardo:** Tá. Nesse caso, como é que você acha que vale a gente esse experimento

**Aurelio Saraiva:** tr

**Rafael Leonardo:** localizado de autoback? Eh, você mesmo vai puxar isso ou putz, tem outra pessoa que vai estar olhando? Porque daí eu sei lá, já criaria um canal temporário.

**Aurelio Saraiva:** o o cara a validação toda o processo pode me incluir que eu eu faria todo Eu puxaria tudo

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** isso aí, tá? Eu não vou delegar nada disso aí pro pros time porque a gente não tem nenhum processo.

**Rafael Leonardo:** tá,

**Aurelio Saraiva:** Eu só envolveria as pessoas no momento que a gente quiser escalar e algum modelo,

**Rafael Leonardo:** tá, tá bom.

**Aurelio Saraiva:** né? Nem que seja escalar,

**Rafael Leonardo:** Fechou.

**Aurelio Saraiva:** por exemplo, ah, eu quero que mais um time agora faça um teste por conta própria e ver e ver se funciona, né? Que é antes da gente expandir,

**Rafael Leonardo:** Já é, já é. Vamos,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** pode deixar que eu puxo essa essa trade coletiva. Eu vou contextualizar a galera na dele que vai ser daqui a pouquinho.

**Aurelio Saraiva:** Tá.

**Rafael Leonardo:** E aí, putz, a gente, cara, para mim tá excelente assim, teste de campo de algo que a gente tá fazendo agora que é o lance de instrumentação, teste de campo de algo que a gente vai começar a fazer depois,

  
  

### **00:47:06**

  

**Rafael Leonardo:** mas que a gente pode começar a fazer agora também, que é o lance do auto ha rollback. Uma coisa vira um apelo para outra, porque cara assim, eu não tenho incentivo para instrumentar aplicações, então ter adoção aqui é f\*\*\*, mas ao mesmo tempo, se eu tenho um incentivo que é daí você vai ter um rollback automatizado, se você quiser, eh, p\*\*\*\*, não, pera aí,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** o que que eu preciso

**Aurelio Saraiva:** Não, mas mas quer não só isso,

**Rafael Leonardo:** fazer?

**Aurelio Saraiva:** né? Mas é que se a gente consegue criar um fluxo de autônomo, tá? De de aí eh nem que seja resolvendo eh falhas de segurança, atualizando dependências, né? fazendo refactor na aplicação, tá? Não tô nem falando de feature, tá? Tô falando de coisas são básicas de manutenção, sabe? Ela tá abrindo PRs ali e eu quero que isso seja automatizado cada vez mais.

**Rafael Leonardo:** Uhum.

**Aurelio Saraiva:** Só que para isso tá funcionando daquele repositório, eu tenho que ter o mínimo de instrumentação nessa aplicação, ou seja,

**Rafael Leonardo:** Total.

**Aurelio Saraiva:** vai forçar a gente ter a a instrumentação

  
  

### **00:48:06**

  

**Rafael Leonardo:** total. E, pô, uma dúvida barra, sei lá, comentário barra algo que eu nunca vi a gente falando sobre. Eh, eu sempre fui, eu sempre fui uma pessoa que odiava comentários de fixme em código, principalmente comentário de fixme que ia junto com uma trad do com uma do gira linkada no no texto do fix me. Mas pensando nesse fluxo de desenvolvimento autônomo, onde eventualmente eu vou ter uma IA puxando uma tesque de ponta a ponta para algo que é trivial, eu só não quis colocar a mão agora. Fico me perguntando como não faria sentido eh a gente começar a orientar onde a gente gostaria de refactor, eh que alguém fizesse o refactor pela gente depois usando esse tipo de anotação. Não sei se se já pretendia olhar para isso,

**Aurelio Saraiva:** Usando todo.

**Rafael Leonardo:** mas

**Aurelio Saraiva:** Usando todo. É, é, eu não tinha pensado nisso aí, tá?

**Rafael Leonardo:** exato.

**Aurelio Saraiva:** Eu não tinha pensado, né? Mas assim, dá pra gente colocar um pipeline lá que lê o código em busca de tudo e gere backlog automaticamente, né? Mas eu não eu não tinha olhado para esse ponto, tá?

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** Mas para mim para mim parece fazer sentido,

  
  

### **00:49:19**

  

**Rafael Leonardo:** boa, boa. É, tá.

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** Mas pensando até, enfim, interface para pra galera de p\*\*\*\*, como é que eu trigo um, como é que eu garanto que algo que eu tô deixando para trás vai ser achado depois, porque a pode achar outras coisas, mas não achar o que eu gostaria que ela achasse que eu não tô afim de refator agora. Então, eh, enfim, só devolvendo um pouco de backlog que que

**Aurelio Saraiva:** Tá. Eh,

**Rafael Leonardo:** você passa para mim também.

**Aurelio Saraiva:** acho que acho que faz sentido, cara. E assim, a gente tem várias aplicações com tudo usa aí marcadas, inclusive, tá?

**Rafael Leonardo:** Visitas tem para c\*\*\*\*\*\*, velho.

**Aurelio Saraiva:** É que vocês usaram bem, né? Algumas aí estão usando, mas ninguém usou tanto, né?

**Rafael Leonardo:** Total. É, eu não sei se bem, mas a gente usou. A gente usou. Com certeza a gente usou.

**Aurelio Saraiva:** É só só o fato de ter vári significa que pelo menos vocês pensarem em elizar, né?

**Rafael Leonardo:** Exatamente, exatamente.

**Aurelio Saraiva:** Mas beleza,

**Rafael Leonardo:** Mas fechou.

  
  

### **00:50:19**

  

**Aurelio Saraiva:** eu vou eu ter que ir para outra ali, mas aí cara a gente vai se falando aí. Então eu você abre o canalzinho ali, a gente conversa.

**Rafael Leonardo:** Boa. Vou contextualizar os meninos na dele e a gente já começa a eh começa

**Aurelio Saraiva:** Então

**Rafael Leonardo:** a fazer esse experimentozinho e p\*\*\*\*, tô tô animado.

**Aurelio Saraiva:** tá, eu tô animado para ter um processo autônomo aqui. Eu não tenho mais,

**Rafael Leonardo:** É

**Aurelio Saraiva:** já não codo mais.

**Rafael Leonardo:** isso,

**Aurelio Saraiva:** Eu quero, eu queria que o negócio que eu não pensasse nem mais em pensar e breakloger

**Rafael Leonardo:** pô. Inclusive,

**Aurelio Saraiva:** também.

**Rafael Leonardo:** eh, c\*\*\*\*\*\*, você falou, tô indo e eu vou perguntar mais uma última coisa, né? Você chegou a ver as metas de de eh uso autônomo de tá.

**Aurelio Saraiva:** Eh, não, eu não olhei ainda.

**Rafael Leonardo:** p\*\*\*\*, eu quase eu quase interrompi hoje o BPM, então falei: "Ah, f\*\*\*-se, semana que vem a gente traz, tá tudo bem". Mas só não repara a bagunça porque o Quicksite é feio para um c\*\*\*\*\*\*. Mas, pô, a gente tem uma adoção até bem interessante, cara, de ir autônoma em alguns

  
  

### **00:51:30**

  

**Aurelio Saraiva:** A gente tá com tava com 80%.

**Rafael Leonardo:** times.

**Aurelio Saraiva:** Tô de peres com

**Rafael Leonardo:** Não, não. É que aí são duas coisas diferentes. Tipo, uma coisa é ser perre com IA,

**Aurelio Saraiva:** perres.

**Rafael Leonardo:** outra coisa é ele ser classificado com autônomo. Tipo, olhando aqui, deixa eu pegar todos os times, eh, só dois, só 2.5% das PRs caem nessa classificação.

**Aurelio Saraiva:** Autónomos.

**Rafael Leonardo:** É só que aí olhando na última semana, eh, é porque isso entrou recentemente,

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** né? A gente tá com uma de 89%.

**Aurelio Saraiva:** tá.

**Rafael Leonardo:** Na última semana 56% dos PRs foram

**Aurelio Saraiva:** É, eu acho que vai aumentar bastante, sabe? Eu acho que no geral,

**Rafael Leonardo:** autônomos.

**Aurelio Saraiva:** cara, eh, os pers eles têm eh rar são raras às vezes que tem comite comite separado, tá? Que não seja de de Mayá.

**Rafael Leonardo:** É, algo que eu percebi que tava distorcendo era Merge Commit. Eu já tava corrigindo isso no request analyzer,

**Aurelio Saraiva:** Ele tá considerando, por exemplo,

  
  

### **00:52:34**

  

**Rafael Leonardo:** mas

**Aurelio Saraiva:** o copilot também como um bote em autônomo, porque o pessoal usa bastante também, tá? O copility para para incluir,

**Rafael Leonardo:** tá tá tá tá considerando copilot também.

**Aurelio Saraiva:** né?

**Rafael Leonardo:** Ele não considerava bem o Claud antes, mas eh porque agora para classificar como autônomo, hoje a gente olha o bote, tipo o bote do sem grap,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** o bote do copilot, essas paradas a gente usa como como forma de devera classificar como autônomo ou não, mas a gente tá olhando pra turn rate que tem o trailer de a. Então, se mais de 90% da alteração que tá entrando naquele PR tem o trailer que identifica que foi o cloud que abriu, eh, que é que fez aquele comit, então eu considero aquela contribuição como

**Aurelio Saraiva:** Entendi,

**Rafael Leonardo:** autônomo,

**Aurelio Saraiva:** entendi. Isso tá funcionando bem lá no por request lá tá pesado,

**Rafael Leonardo:** cara. Tá funcionando.

**Aurelio Saraiva:** né?

**Rafael Leonardo:** Eh, e não tá pesado, porque o que aconteceu foi que o, como é o nome dele? O perfect scale só acabou tá tendo um pouquinho mais de CPU nas últimas semanas pro TQU analizer,

  
  

### **00:53:47**

  

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** mas fora isso tá funcionando

**Aurelio Saraiva:** Tá legal, porque eu tô percebe que talvez é em algum momento a gente tem que começar a separar as filas,

**Rafael Leonardo:** bem,

**Aurelio Saraiva:** as filas de processamentos, né?

**Rafael Leonardo:** cara. Mas o tempo ainda tá baixo, tá baixíssimo assim. Ele tá levando,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** ele tá levando papo de meio segundo para fechar uma análise.

**Aurelio Saraiva:** Completa de todos os pontos. Nossa,

**Rafael Leonardo:** Sim.

**Aurelio Saraiva:** tá tá nossa tá bom para caramba.

**Rafael Leonardo:** Tá bem performático,

**Aurelio Saraiva:** Eu tava eu tava meio que preocupado que eh a gente colocando aquela vez mais coisas ali,

**Rafael Leonardo:** cara.

**Aurelio Saraiva:** né? Isso vai aumentando o tempo de processamento, né? Tipo, vou colocar, vou colocar mais coisas ali também,

**Rafael Leonardo:** É,

**Aurelio Saraiva:** né?

**Rafael Leonardo:** vai acontecer,

**Aurelio Saraiva:** E aí é

**Rafael Leonardo:** mas ainda ainda não há um

**Aurelio Saraiva:** ah,

**Rafael Leonardo:** problema.

**Aurelio Saraiva:** o cara, uma coisa que eu queria colocar lá também no por Request Live, cara, eu acho que seria muito bom a gente remover propriedades não reconhecidas por pela Creditas e nem pelo backstage. Eh, eu vi em vários projetos, cara, a gente tá quer pessoal tá querendo um monte de propriedades, tipo, eh, que a gente não tá usando para nada. O pessoal simplesmente inventou o negócio ali e nem o nem a pessoa que colocou sabe como é que aquele negócio vai ser usado, né? Eu acho que a gente tinha que fazer uma limpeza ali de ser um ser mais strict, sabe? do tipo, cara, é só aceitar o que for reconhecido para deixar mais inxuto o

**Rafael Leonardo:** Eu

**Aurelio Saraiva:** negócio. Tá bem aí.

**Rafael Leonardo:** tô tô Ah, eu tava anotando isso. Eh, tô colocando os to para mim poder trigar o Harners Plan depois. Eh, eu tava pensando em qual per eu deveria colocar esse to. Mas no final das contas ele tem que ir nos dois. Ele tem que ir no Ele tem que ir no backstage

**Aurelio Saraiva:** Ah, tem, tem aqui, tem jeito. Beleza, vou lá pra outra, depois a gente fala mais.

**Rafael Leonardo:** já.

  
  

### **A transcrição foi encerrada após 00:56:21**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr