# ð Observações  

 jun. 18, 2026

## Pós-Incidente -  Próximos Passos

convidado [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Hithalo Da Silva Borges](mailto:hithalo.borges@creditas.com)

Anexos [Pós-Incidente - Próximos Passos](https://calendar.google.com/calendar/event?eid=MzJ2Y3U5ZnRpdHYyaXBoNjk1MG4wc3BkdWwgZmFicmljaWEuZG9yaWFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?usp=drive_web&tab=t.oz5y0znw017h) 

  
  

### Resumo

Reunião de alinhamento estruturou priorização de segurança e estabeleceu a criação de um fluxo para findings críticos.  
  
**Consolidação de Engenharia e Segurança**  
Lideranças discutiram a necessidade de um plano coeso entre engenharia e segurança. O foco central mudou para a priorização de aplicações voltadas ao cliente.  
  
**Status e Bloqueios Automatizados**  
A equipe de segurança mapeou mais de 50 ações e implementou bloqueios em pipelines. Foi decidido priorizar falhas de lógica de negócio sobre atualizações de bibliotecas.  
  
**Fluxo de Findings Críticos**  
Definiu-se que vulnerabilidades comprováveis via testes devem ser tratadas como prioridade zero. O grupo estabeleceu o uso de canais simples para reporte de problemas.

  
  

### Próximas etapas

  - \[Eduardo Costa\] Reunir Alterações: Consolidar as mudanças realizadas em APIs para resolver problemas de autorização. Compartilhar o material para registro oficial.
  - \[A equipe de segurança da informação\] Estruturar Achados: Propor um formato para catalogar vulnerabilidades encontradas em testes de penetração e automações. Definir a ferramenta de registro para esses itens.
  - \[A equipe de fundação\] Projetar Automações: Desenvolver mecanismos de execução automatizada e incentivos para a correção de vulnerabilidades. Integrar estas soluções com as bases de dados existentes.
  - \[Willian Dos Reis\] Desenhar Workflow: Elaborar um fluxo para o gerenciamento de testes de penetração e hacking etico em ativos. Descrever o processo desde a superfície externa até o ambiente interno.
  - \[Willian Dos Reis\] Desenhar workflow: Desenhar o workflow de submissão de preocupações de segurança e definir os canais de reporte claros para a equipe.
  - \[Renato Zannon\] Propor priorização: Propor critérios de priorização para os testes de segurança, considerando fatores como alcance pela internet e criticidade das aplicações.
  - \[Matheus Albarello\] Compartilhar plano: Compartilhar o plano de testes com Rafa, Edu e Aurélio para revisão e complementação de informações.
  - \[The group\] Centralizar contribuições: Centralizar as contribuições e complementações no documento de plano de testes definido pela equipe.

  
  

### Detalhes

  - **Alinhamento Estratégico e Visão Geral**: Fabricia Doria abriu a reunião discutindo a necessidade de consolidar um plano único e coeso de engenharia e segurança, evitando frentes de atuação paralelas e fragmentadas. Renato Zannon reforçou que o trabalho de segurança ofensiva conduzido por William e Braga, embora ainda em finalização, servirá como um insumo fundamental para a priorização das correções de engenharia, permitindo identificar aplicações facilmente enumeráveis com problemas similares.
  - **Metodologia de Priorização**: Renato Zannon e Aurelio Saraiva discutiram o desafio de definir como priorizar correções quando novos problemas surgem. Aurelio Saraiva propôs que qualquer aplicação conectada diretamente ao cliente (como BFFs conectados a plataformas de leituras ou mobile) deve ser tratada como prioridade alta devido à facilidade de exploração, diferentemente de APIs ocultas ([00:05:47](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.x4s65sqerb2g)). Renato esclareceu que o foco deve ser criar um processo sustentável para tratar problemas assim que forem descobertos, em vez de depender apenas de paradas emergenciais de trabalho ([00:07:03](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.ydt6fgsshy9q)).
  - **Status das Ações de Infosec**: Matheus Albarello apresentou o status atual, informando que mais de 50 ações foram mapeadas pelo time de Infosec em colaboração com outras áreas, sendo que as ações de resposta a incidentes já foram praticamente concluídas ([00:09:16](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.w97pylsc8ugy)). Matheus destacou que o desafio atual concentra-se nas ações pós-incidente, incluindo a implementação de bloqueios em pipelines para vulnerabilidades críticas e altas, funcionando como uma contramedida para blindar o ambiente ([00:10:40](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.oahvormf6nyz)).
  - **Mapeamento de Infraestrutura e APIs**: Matheus Albarello detalhou que a frente de Infosec realizou o mapeamento extensivo das APIs expostas, identificando APIs "shadow" (invisíveis), monitorando continuamente novos endpoints voltados para a internet e gerando um score de exposição dos serviços ([00:12:03](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.vl1l5ipwwdjy)). O time de segurança de produto está conduzindo testes de hacking ético para simular a perspectiva de um atacante, identificando vulnerabilidades que persistem mesmo em endpoints não restritos ([00:13:25](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.54sf4ig3wuof)).
  - **Ações de Hardening e Engenharia**: Matheus Albarello e Eduardo Costa discutiram as melhorias de engenharia, mencionando que mais de 10 pull requests (PRs) focadas em hardening do Kong, rejeição de requisições anômalas e tráfego legítimo foram mapeadas ([00:13:25](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.54sf4ig3wuof)). Eduardo Costa acrescentou que, além dessas, foram implementadas correções em nível de código em duas APIs de contexto de Luan para resolver problemas de IDOR (Insecure Direct Object Reference) e autorização, e comprometeu-se a reunir e compartilhar essas alterações para registro ([00:14:58](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.mwyersjgbixh)).
  - **Sustentabilidade e Visibilidade das Correções**: Eduardo Costa sugeriu que a visibilidade global das vulnerabilidades, talvez por meio de rankings ou acompanhamentos por área, pode fomentar uma competição saudável entre as tribos para reduzir falhas, similar ao que ocorre com métricas de custos ([00:16:28](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.dsc7mvlw0y8z)). Renato Zannon alertou que, à medida que a poeira baixar, será necessário um processo estruturado de priorização, pois depender apenas da iniciativa individual ou de paradas de emergência não será sustentável a longo prazo ([00:17:44](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.e9fx139jrd4i)).
  - **Criação de um Fluxo Recorrente de Atuação**: Fabricia Doria reforçou que conscientizar as equipes é essencial, mas é necessário estabelecer um fluxo claro de atuação por áreas para lidar com vulnerabilidades de diferentes impactos (baixo, médio e crítico) ([00:19:16](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.kko953wp4ewc)). Ela enfatizou a importância de entender a extensão real dos riscos atuais, aproveitando o momento pós-incidente para mapear o que é mais urgente e crítico, minimizando riscos enquanto a organização evolui ([00:20:26](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.hgfpam4xinjz)).
  - **Transparência e Maturidade por Tribo**: Rafael Leonardo sugeriu a abertura do score de maturidade de Infosec por tribo em fóruns como o Project Tech Hands para dar visibilidade e incentivar a priorização ([00:21:45](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.yxgvy3liyrov)). Matheus Albarello concordou com a ideia de cruzar o mapa de volumetria de vulnerabilidades com a tipificação de aplicações, utilizando isso como instrumento para gerar engajamento e competitividade, embora tenha ressaltado a necessidade de cuidado com a exposição direta de líderes ([00:23:27](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.lv8jnnnrtafo)).
  - **Estratégias de Enforcement (Bloqueios)**: A discussão abordou o uso de bloqueios agressivos em pipelines. Fabricia Doria caracterizou essas medidas como uma abordagem de "pé na porta", alertando para o risco de gerar efeitos negativos caso o processo não seja bem alinhado ([00:25:05](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.f7rcnyr93ux5)) ([00:42:46](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.g9b1alxedfcq)). Renato Zannon e Rafael Leonardo discutiram a criação de um mecanismo de "cartão vermelho" para tribos, onde a entrega em produção seria bloqueada caso vulnerabilidades críticas não fossem corrigidas no prazo, embora todos tenham concordado que esta seria uma medida extrema para situações críticas, e não o padrão inicial ([00:39:42](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.hexjxghz0j9y)).
  - **Foco em Lógica de Negócio vs. Bibliotecas**: Aurelio Saraiva argumentou que focar excessivamente na atualização de bibliotecas é ineficaz, comparando o processo a "enxugar gelo". Ele defendeu que os esforços deveriam ser direcionados a falhas de processo, lógica de negócio, autenticação e autorização (como controle de acesso a APIs), que são mais difíceis de rastrear e mais críticas do que vulnerabilidades de bibliotecas ([00:27:34](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.stzw0b29lhex)).
  - **Processo para Findings Críticos**: Renato Zannon e Matheus Albarello concluíram que é necessário desenvolver um processo para tratar findings críticos que não são detectados automaticamente, como aqueles encontrados via pentest ou problemas de lógica ([00:32:36](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.npejv1ypunxw)). Matheus alertou que a introdução de bloqueios automáticos poderia sobrecarregar o time de Infosec com triagens de falsos positivos, reforçando a necessidade de começar com passos graduais e um processo bem definido antes de escalar para bloqueios totais ([00:34:13](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.786j97o8skde)).
  - **Definição de "Prioridade Zero"**: Matheus Albarello propôs que vulnerabilidades resultantes de testes de hacking ético (EHT) e pentests, que comprovadamente são exploráveis, devem ser tratadas como "prioridade zero" e receber atenção diferenciada em relação a vulnerabilidades de análise estática (SAST/SCA), sendo necessário definir um fluxo específico para elas ([00:36:44](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.epagutri049q)) ([00:45:31](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.ckookn9k0pu6)). Eduardo Costa e Rafael Leonardo concordaram em pensar e compartilhar pontos que mereçam esse destaque para testes ([00:48:26](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.san7qm6zmszx)).
  - **Workflow de Reporte e Acessibilidade**: William Dos Reis sugeriu a criação de um workflow para o reporte de preocupações de segurança ou findings, questionando se o ambiente de reporte deveria ser aberto a todos ou restrito a pessoas-chave ([00:49:53](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.djthfmw9unld)). Renato Zannon e o grupo concordaram que o reporte deve ser simples, como um Jira Service Desk, e que a comunicação deve ser clara para evitar que o canal se torne um suporte técnico genérico, garantindo que o time de Infosec possa refinar e direcionar as demandas ([00:52:27](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.pbjhzx7zl1ku)).
  - **Critérios de Priorização de Testes**: Rafael Leonardo e Renato Zannon discutiram o uso de tiers de aplicações como critério de priorização, com a ressalva de que o modelo atual de tiers foca na disponibilidade e não necessariamente na criticidade da informação. O consenso foi que, embora os tiers sejam um input, a priorização deve considerar principalmente a acessibilidade (se é alcançável pela internet), se é facilmente enumerável e se lida com dados de usuário/cliente, independentemente do tier da aplicação ([00:55:18](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.9ytkn6831780)).
  - **Próximos Passos**: Renato Zannon estabeleceu duas lições de casa: o time de Infosec deve propor como estruturar o catálogo de findings (onde reportar, qual ferramenta), e o time de Foundation deve pensar nos processos de enforcement automatizado, conectando-os aos dados de tribos e donos de repositórios ([00:44:20](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.u2jat8w60w1v)). Matheus Albarello confirmou que compartilhará o plano para que os presentes possam complementar com os pontos discutidos e que o acesso ao documento já está garantido aos responsáveis ([00:58:20](https://docs.google.com/document/d/1ZvdjbpbjCKsYTer5IJXJ66O3AVXeqoT60Fgiwvo-TXM/edit?ouid=108913238464406425154#heading=h.1mdvzx1atwd7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=DiPs2SM80QBVIN7BXTYxDxITOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## Pós-Incidente -  Próximos Passos - Transcrição

### 00:04:12

  

**Fabricia Doria:** a gente sabe que tem inúmeras ações aqui que são de engenharia, tem algumas relacionadas ali a dados, até o Thiago veio conversar comigo sobre isso, né? Como é que tava o nosso olhar sobre essa perspectiva também e o que que o que que na prática, né, eu acredito que a gente precisa endereçar, né? a gente tem um plano lá que já tá com as ações. a gente precisa, né, compreender aqui de vocês, né, eh, quais são as ações, o que que vocês já mapearam ou o que precisamos mapear para complementar esse plano com a perspectiva de engenharia, tendo um plano geral, plano único, né, não abrindo aqui várias frentes de atuação, porque eu acho que assim a gente consegue atuar de forma mais assertiva do que talvez começar a ter algumas linhas em paralelo, tá bom? Então, na prática, queria também entender um pouquinho de vocês com relação a isso, né?

**Renato Zannon:** Bom, eu eu queria complementar um ponto aqui que tem um trabalho de Infosc que ainda tá sendo finalizado, que eu acho que vai ser um input importante até para essa essa priorização do lado do da engenharia das correções, eh, que é a parte de ofensivo, tá? que é o trabalho que o William junto com com o Braga tão fazendo, eh, que vai ajudar a gente a perceber quais são as principais aplicações eh facilmente descobríveis, né, ou facilmente enumeráveis, em que a gente tem problemas similares.

  
  

### 00:05:47

  

**Renato Zannon:** Eh, o trabalho já tá acontecendo, já tem algumas coisas que foram identificadas, mas o relatório ainda não tá completo. Eh, aí talvez a gente possa aqui aproveitar esse espaço para discutir meio que metodologia de priorização. não sei, dado que a gente não tenha a lista das coisas exatas, ainda fica até meio difícil de discutir no abstrato, eh, talvez discutir como que a gente poderia encaixar isso e e como que a gente pode apoiar do lado de priorizar isso quando não só essa esse esse esse engajamento agora forado, mas coisas similares aparecerem no futuro.

**Aurelio Saraiva:** Tá. Você quer proposta já? Você quer quer discutir?

**Renato Zannon:** É, eu eu não tenho uma resposta fechada. Se se você também não,

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** a gente pensa junto.

**Aurelio Saraiva:** Tá. Não, é que na verdade assim é que eu eu penso que eh existe para mim uma linha de priorização, tá? Eh, que para mim é toda eh toda aplicação que tá conectada diretamente com o cliente é tem alta prioridade, diferente de algumas aplicações, né, que eu tenho, elas estão pouco mais ocultas, né? Ou seja, elas têm falhas, mas vou dar um exemplo, tá?

  
  

### 00:07:03

  

**Aurelio Saraiva:** Eh, BFFs que estão conectados no leitad form e BFF conectado no no Mobile, né, cara? Esses daí estão conectados direto ali na ponta. Qualquer qualquer pessoa esperta aí consegue ir lá analisar o código fonte litform, ver a request, eh ver decodificar o mobo, entender os caminhos e começar a explorar opções, né? Diferente, por exemplo, de uma IPI que não tá exposta no frontend. Então, se a gente conseguisse definir isso aí, para mim isso é é um item de prioridade,

**Renato Zannon:** Pô, é, quando eu falo prioridade,

**Aurelio Saraiva:** tá?

**Renato Zannon:** eu não quero nem dizer eh priorização do problema, do tipo quais problemas são mais críticos. Eu acho que isso o time de Infosc consegue apoiar aqui com visão de de plurabilidade,

**Aurelio Saraiva:** Uhum. Ah,

**Renato Zannon:** etc. O que eu quis dizer é,

**Aurelio Saraiva:** tá.

**Renato Zannon:** dado que a gente descobriu um problema, como que a gente consegue a priorização para corrigi-lo. Então, porque até agora foi um algo que vocês pararam tudo para corrigir,

**Aurelio Saraiva:** Ah, tá.

  
  

### 00:08:02

  

**Renato Zannon:** mas esse não é um modo que da gente que seja sustentável. Então, é mais uma discussão de de processo aqui que acho que eu queria tomar.

**Fabricia Doria:** Até pelo seguinte, né, Aurélio? A gente sabe que muitas, o que a gente já sabe de muitas coisas que, porém motivos, não foram priorizadas a correção e a gente hoje tá com inúmeros inúmeras prioridades, tem programas e tal, e a gente acaba sempre priorizando ali o que tá no nosso no nosso roadmap. quando chegar algo, né, quando for descoberto aqui algo ou dentro do que a gente já, como é que vai ser o nosso processo aqui de atuação, as camadas ali de, né, de adicionamento, de quem quem vai poder aprovar, como acho que é muito mais sobre esse fluxo assim que o Zanão também tá

**Aurelio Saraiva:** Ah,

**Fabricia Doria:** trazendo.

**Aurelio Saraiva:** não sei responder isso aí.

**Fabricia Doria:** Ô, Aurélio.

**Aurelio Saraiva:** OK. é que eh é,

**Matheus Albarello:** Cara,

**Aurelio Saraiva:** eu não sei responder,

**Matheus Albarello:** Ла.

**Aurelio Saraiva:** mas é que o o ponto que talvez é claro, a gente tem que levar alguma alguma estrutura de priorização, né? Mas eh é que a gente tem um monte de falhas, né, por exemplo, que tem hoje que precisa ser resolvida.

  
  

### 00:09:16

  

**Aurelio Saraiva:** Uma coisa talvez é as novas que a gente vai que a gente vai descobrindo, mas eh da visibilidade, né? Então pro Ricardo pro Sérgio, cara, olha só, a gente tem aqui vários locais com ponto de vetores de de vazamento de dados, né? E aí começar a dar essa visibilidade para tentar priorizar. Agora não sei o que acontece depois das outras, né? Eh, novas falas que vão sendo descobertas ao longo do tempo, que como é que a gente prioriza isso, né?

**Matheus Albarello:** Boa. Perfeito. Eh, acho que a Fá introduziu super bem ali o a ideia, né? A gente tá fazendo pro Aurélio, eh, Rafa e o Ed também estarem na mesma página. a gente tá fazendo ali diariamente uma um tec ações de Infossec, né, com todas as ações que nós temos mapeadas. E a gente, deixa eu compartilhar na tela aqui com vocês que eu acho que eh ajuda a gente direcionar o pensamento aqui, estruturar como que a gente vai conduzir as ações, né, de desse plano. Então aqui tem uma série de ações que a gente mapeou, tem mais de 50 mais de 50 ações que foram mapeadas aqui por Infossec, também com a ajuda de vocês ao longo da do incidente mesmo.

  
  

### 00:10:40

  

**Matheus Albarello:** Boa parte das ações de resposta ao incidente, elas já foram finalizadas, né? Se não praticamente todas ali de resposta incidente já foram. E aqui a gente tem uma coluna, né, onde tá as ações que foram resposta e as ações que são pós incidente. Então, claro, acho que o Aurélio também comentou, a gente tem uma série de ações que são pós incidente, inclusive Aurélio uma delas que a gente quer e gostaria de aproveitar e eu trago aqui como um ponto que vai ao encontro disso que você falou, né, com relação às às os problemas futuros que a gente vai encontrar aqui. a gente trouxe ali com uma troca com o Zanon sobre bloqueios de pipeline, já pensando em vulnerabilidades críticas e altas. Eh, a gente apresentou um uma proposta de como seria, né, esse eh esse processo aqui de bloqueio de pipeline, que é uma das as ações, né, uma das contramedidas que a gente teria para pelo menos blindar o mato alto, né? Quando a gente fala de SAS, SA, a gente tá falando de mato alto. A gente nem tá falando aqui de vulnerabilidades de idor, de bola, que a gente identificaria talvez com Dust, né, ou com Pentest em si, né?

  
  

### 00:12:03

  

**Matheus Albarello:** Então, falamos disso como uma das ações. E aí, galera, tem aqui a a quas ações que a gente mapeou, as primeiras aqui são das frentes em azul, são de Infossec. Então tem ações que foram da frente um ali, investigação e resposta incidente, todas concluídas, análise do ambiente de forma mais extensiva, onde a gente fez um mapeamento das APIs expostas para conhecer toda a cobertura de APIs que a gente tem hoje expostas. Isso como uma ação já de pós, né? Embora tenha acontecido durante o incidente ali, muitas delas elas são ações de posse, não para contenção e resposta do incidente, né? Mas acabou acontecendo em paralelo. Então, mapeamento das APS que estão expostas, é criar um mapa de end points, né, de URS que a gente tem aqui na Creditas, eh identificar shadow API, API que não estão aqui no no em visibilidade nossa, eh monitorar continuamente novos end points, principalmente que estão indo para fora, pra internet e gerar um score dessa exposição de serviços que a gente tem hoje. Então são ações ali e que a gente mapeou de pós, especialmente pro time de de defensive e outras ações ali na frente, três que são de offensive security e upsec, né?

  
  

### 00:13:25

  

**Matheus Albarello:** Aí a gente tem um rec black box, simular na perspectiva de um atacante, o que que ele conseguiria ver, enfim, né? Ainda que a gente tenha delimitado ali o os API docs e as uma porção de serviços, né? foram restringidos. O que que ainda assim o atacante veria, que oportunidades ele tem? Então, o time de de eh de product security, né, tá fazendo alguns etical hacking tests justamente para identificar outras vulnerabilidades. E a gente já encontrou bastante coisa, né, o Will depois até pode comentar, a gente já encontrou várias outras coisas interessantes, inclusive nos end points ali que a gente não restringiu para fora. Então, tem sim mais melhorias. Eh, e aí, enfim, a gente pode falar delas aqui. Mas um ponto que eu gostaria que a gente talvez tentasse sair dessa agenda, ou pelo menos que a gente continuasse a CINC, a essa última frente aqui, a frente cinco, que é das ações entre Infossec mais engenharias. Aqui a gente mapeou até o Zanão comentou, cara, teve mais de 10 PRs, então talvez listar uma todas aqui não faça tanto sentido, mas a gente eh mapeou as as três primeiras ali, olhando para hardening user types, o reject de anonal requests e aqui é a última ali de tráfego anônimo legítima.

  
  

### 00:14:58

  

**Matheus Albarello:** Tá? Então, imagino que tenham outras ali ações, talvez não ponto de vista de PRs em si, mas de ações macro aqui, de engenharias, de do engenharia que vale ali a gente mapear para dar visibilidade disso, do que que foi feito, do que que a gente tá fazendo. É, além dessas aqui do que foram mais essencialmente de Hardening, do Kong, ah, a gente teve outras de contenção que também pegou aqui eh mais ações aqui do acho que do incidente. N, enfim, posso passar cada uma delas aqui, mas acho que as principais que ficaram foram essas aqui de engenharia. Ela não me ajuda se eu tiver falando besteira, mas essas aqui que estão no seu nome, elas eram mais de resposta do incidente mesmo, né? Não eram de pós.

**Eduardo Costa:** Acho que tem outras ações que a gente pode só registrar e compartilhar. Por exemplo, tem duas APS do contexto de L, que na semana passada a gente fez implementação em nível de código para resolver problema de IDOR, para não ter problema de autorização. Eh, eu posso reunir aqui o as alterações que foram feitas, eh, depois compartilhar pra gente deixar no registro, que acho que é importante. Eh, talvez sobre próximos passos.

  
  

### 00:16:28

  

**Eduardo Costa:** Eh, ah, não, beleza. Próximos passos é muito do que o Zan disse, né? Acho que já tem um plano robusto aí sobre sugestões do que a gente fazer. A dificuldade é mais de como eh viabilizar isso, né? É, é até um pouco trágico, não sei, mas é, talvez a resposta bate pronto do do Aurélio. Ah, é difícil pensar nisso porque não é algo comum de fato a gente ter um plano para priorizar ações de segurança, pensando nos últimos anos assim, eh, uma coisa que já ajudou é quando a gente tem visibilidade, né, e de uma forma geral e global, assim. Então, por exemplo, a gente teve algo mais recente que foi feito um levantamento sobre eh sistemas que tinham vulnerabilidades em aberto e aí tinha um acompanhamento a ser feito eh numa visão geral, assim, a área X tem 10, a outra área tem 20, a outra área tem 30 por amilidade de críticas e e não. Eu acho que claro, se entrar no detalhe, né, só as pessoas com um certo nível de acesso para entender o que é a vulnerabilidade em si, mas eu acho que esse n de visibilidade é bom assim, até quando gera eh de de uma certa forma uma competição saudável, sabe? Ninguém quer tá lá em primeiro, sabe?

  
  

### 00:17:44

  

**Eduardo Costa:** Pessoal quer de fato endereçar isso internamente para que seja resolvido. Acho que o mesmo funciona para outros contextos, como custos e tudo mais. Então, acho que de alguma forma eh a gente vai ter esse primeiro trabalho, depois vai ter algo recorrente, né, para ter o acompanhamento. Acho que isso pode ajudar assim. Yeah.

**Matheus Albarello:** Boa.

**Renato Zannon:** Pô, eu ia eu ia comentar justamente desse tipo de de fixo que o Edu tava comentando, eh, no caso do IDOR, do Luan, que é a gente vai ter outros similares. Eh, e esse tipo de fix, ele dificilmente é um fix de config, só eh, ele exige implementação e às vezes implementação complexa. Eh, então eu eu tô prevendo assim, conforme a poeira baixa, eh, desde toda essa discussão, que a gente vai começar a ter algumas dificuldades de periorização desse tipo de coisa pela complexidade de implementação. Eh, então é por isso que eu quis puxar esse lado de de periorização, porque muito do que aconteceu até agora foi eh botou um app, né? foi do tipo, cara, eu decidi que isso é importante, então eu vou lá e corrijo, mas a gente eu acho que isso vai se desgastar em pouco tempo e aí talvez perguntar se alguma sugestão mesmo de como que a gente podia lidar com esses casos ou se a gente vai nesse padrão de tentar conscientizar mesmo, porque eh, enfim, eu acho que contar só com vocês e e só com a iniciativa vai ficar difícil.

  
  

### 00:19:16

  

**Renato Zannon:** M.

**Fabricia Doria:** Eh, eu acho que conscientizar a gente sempre vai ter que fazer independente de qualquer cenário, né? é algo que a gente tem que trabalhar aqui mais e e para segurança como um todo. Mas eu acho que pegando um gancho do que o Edu falou, eu acho que assim, Edu, a gente tem que dar, isso precisa est bem claro, mas eu acho que vai ter assim, vai ter aquilo que vai ser recorrente, que a gente vai ter que lidar, porque vulnerabilidade sem existir, a gente vai ter que lidar com elas e a gente vai ter que ter um fluxo de atuação aí que aí sim vai ser por áreas, a área vai receber, a gente tem que entender aqui como que vai funcionar esse fluxo para aquilo que é de baixo impacto, médio, que é crítico, né? Enfim, eu acho que o ponto aqui é para além do fluxo que a gente precisa pensar que vai ter a nossa rotina, a gente teve um incidente e a gente sabe que a gente tem mais sorte às vezes do que juízo. Isso é vida real. Então assim, a gente não tem clareza hoje do tamanho do buraco. Se vocês têm, eu gostaria de saber, mas pelo que eu conversei com alguns, nem todo mundo tem clareza do tamanho aqui do do risco que a gente tem hoje.

  
  

### 00:20:26

  

**Fabricia Doria:** E a gente precisa saber o que tá pegando mais, o que é mais crítico para poder atuar, para pelo menos minimizar o risco que a gente tem, que eu acho que é o Zanão comentava, o Mateus também, a gente sabe, a gente não sabe quando vai acontecer, mas em um momento acontece, entendeu? Então a gente tem que aproveitar também o momento do que ocorreu agora para conseguir levantar isso, dar essa clareza e conseguir atuar naquilo que mais crítico é, porque o dia a dia a gente vai ter que conviver com ele e vai ter momentos aonde vai terorizado segurança e a gente sabe que isso é do jogo, né, ainda mais por questões de evolução de negócio ali. Mas então na prática aqui é sim, a gente tem que ter um mapa claro hoje do cenário. A gente tem que ter clareza de como que vai ser esse fluxo, mas a gente precisa tratar, entender o que é mais urgente hoje para conseguir mitigar. Eu acho que esse é o ponto que eu queria reforçar.

**Matheus Albarello:** Boa F.

**Rafael Leonardo:** Eh, pô, o que eu ia comentar duas coisas que eh iam virar, não são só duas mesmo. Eh, pegando o gancho do Edu, eh, sobre transparência e, enfim, pensar em nível de profundidade em relação à transparência versus fórum.

  
  

### 00:21:45

  

**Rafael Leonardo:** Eh, cara, uma das prioridades para esse ano é o programa de maturidade de Infossac e também o programa de resiliência. Eh,

**Matheus Albarello:** Ja.

**Rafael Leonardo:** será que não cabe em todo Project Tech Hends a gente abriu o score de maturidade por tribo, por exemplo, ou algo nesse sentido para dar visibilidade da necessidade de priorização eh dessa temática em um fórum mais amplo, só enfim, pensando em aproveitar os fóruns que a gente já faz parte. Acho que eh exatamente qual informação a gente gostaria de levar é discutível, mas acho que enfim, só tentando resgatar esse de ah competitividade saudável ou enfim, o off shaming que o Edu comentou eh em algo que a gente já organiza assim, é mais entender a complexidade, sei lá, por exemplo, pro Mateus para poder eh fazer o expandiço a nível de trib, mas eh, pô, me parece um Se, bom, se abrir o report não for complexo, isso me parece um quick win. E mas o o aí não entrando no no no o Mas entrando no hall, a gente no a gente tinha conversado no Inerson sobre como eh Foundation poderia contribuir com o time de Infosc em relação a bloqueio de pipeline pra tribo, eh, uma vez que o TTL de uma vulnerabilidade crítica e eu não tô falando de sácio, eu tô falando, sei lá, de eh coisas eventualmente triadas por pelo time de de ofensivo ou defensivo, eh, que eventualmente bloqueem a pipeline de uma tribo inteira pós eh um TTL para aquele tipo de finding.

  
  

### 00:23:27

  

**Rafael Leonardo:** Tô dando um exemplo, tá? Eh, a gente tem uma uma API que roda no núcleo e a exposta via API gateway. Eh, e enfim, sem passar pela Cloudf, sem uma série de de controles de segurança que que a gente tem no fluxo convencional, Kong e Cloudfler, cara, isso é um finding crítico, porque o a correção disso é relativamente simples. Então, eh, me parece que a relação esforço, ruído de de potencialmente bloquear uma tribo inteira para corrigir aquela vulnerabilidade eh que tá bom, nesse caso talvez não seja o melhor exemplo porque não é facilmente numerável, eh, e não é não tá no fluxo user facing, mas, eh, se utilizar de mecanismo desse tipo para poder eh forçar a priorização, será que, enfim, contribui para eh pro problema que a gente tá discutindo aqui?

**Matheus Albarello:** Boa, Rafa. Eh, inclusive a gente montou mais um ponto de vista de volumetria, de vulnerabilidades por críticas e altas, a gente montou esse mapa por tribe, né? Então a gente tem hoje essa visão, talvez ela seria mais complementar, Rafa, a gente pegar essa tiização de aplicações que Foundation tá trabalhando, né, e fazer um cross do que a gente tem de vulnerabilidades com aplicações mais críticas, né, e aí enfim usar isso como instrumentos talvez do hands realmente para ou enfim de outros fóruns pra gente gerar essa competitividade.

  
  

### 00:25:05

  

**Matheus Albarello:** Aí, claro, eu vou contar com a ajuda da FA aqui para ver se isso, né, em que momento isso é é legal não de levar, né, porque pode expor RS, diretores, etc., né, pessoas ali vão estar, né, expostas nesse ranking, né, de maiores ofensores. Eh, mas sim, acho que seria bem legal. E a parte de bloquear a tribe inteira, eu acho que é um um pouquinho talvez mais crítico, né, mas pode ser. Pode ser sim. daqui a pouco mais

**Fabricia Doria:** Pé na porta, né, Mateus? Não é crítica, é pé na porta, né?

**Matheus Albarello:** tr

**Fabricia Doria:** É tipo acabar com a brincadeira dos amiguinhos ali e aí ferrou. Sendo bem sincera. Aí tem que tomar um cuidado ali mesmo.

**Matheus Albarello:** é aí seria o mais agressivo.

**Aurelio Saraiva:** Eh, o ponto só só trazendo também o ponto do da conscientização ali, né? Eu acho que concordó que fale esse ponto, né? Eu acho que a gente vai ter que constantemente fazer isso, apesar de que, particularmente, eu acho que conscientização não resolve problema, porque é subjetivo e depende de proatividade das pessoas, tá?

  
  

### 00:26:19

  

**Aurelio Saraiva:** Eu sou muito mais a favor de a gente criar guard rios, né? Eh, claros e, eh, dentro do nosso ecossistema, sabe? que então assim o que seja bloqueando pipeline, que seja eh tipo reorganizando as configurações do Cong ali, né, de uma forma que a gente consiga gerar bloqueios mais rápido na hora de que tá subindo alguma coisa, né? Eh, me parece fazer fazer mais sentido, tá? Eh, a parte da exposição eh eu acho bastante interessante, tá? Eh, eu não levaria todo ao Rindes, tá? Eu acho que existe uma tendência de se de isso não sofrer tantas alterações com frequência,

**Matheus Albarello:** B

**Aurelio Saraiva:** tá? Então a gente vai ser vai ser repetitivo, talvez a gente possa gerar um relatório mensal que a gente possa enviar talvez no no Technology mesmo começando, né? E uma vez a cada trimestre talvez levar no Allrangs, né? Coisas assim, né? Pra gente analisar. Eh, mas sobre a lista de vulnerabilidade, né? Onde que o pessoal ataca, né? Eh, ali para resolver, eh, isso isso me preocupa como é que a gente dá o direcionamento, tá?

  
  

### 00:27:34

  

**Aurelio Saraiva:** Porque assim, a gente teve um problema aqui que não é um problema de eh, por exemplo, biblioteca desatualizada ou um rejex da vida dentro do código que permitia um Scell injector, sabe? Cara, isso aí é um é um problema que as ferramentas muito muito provavelmente não vão pegar,

**Matheus Albarello:** Так.

**Aurelio Saraiva:** sabe? E aí é dependendo da forma como a gente comunica o pessoal para resolver, o pessoal vai sair atualizando um monte de biblioteca, que é enxugar gelo muitas vezes, sabe? eh não sai do lugar porque você atualiza a biblioteca, mas no dia seguinte já tem uma uma outra vulnerabilidade, você ter que atualizar novamente, sabe? Eh, e talvez em vez de a gente resolver problemas que são eh exploráveis por pessoas não tão especialistas, por exemplo, em vulnerabilidade, sabe? que é o caso que aconteceu aqui. Eh, se a gente analisar todos os casos principais que a gente teve de falhas de segurança que a gente teve na Credit nos últimos anos, cara, todas elas foram falha de processo, é falha de aplicação de regra de negócio, ou seja, a Pinticação, eh, um usuário que foi exposto e e conseguiu, eh, escalar a permissão, né?

  
  

### 00:28:45

  

**Aurelio Saraiva:** Então, esse tipo de de coisa é muito mais difícil da gente rastrear, né, e acompanhar, né? Talvez eu acho que aí a gente deveria estar focando um pouquinho mais como é que a gente resolve esse ponto aqui, né, e tentar tentar priorizar com mais de guardias, né, para moldar a forma como o time desenvolve e de uma forma que a gente minimize erros, né, de interpretação aqui, né, durante o desenvolvimento e gere falhas de segurança, né? E aí a gente tem outros problemas aí que eh que é concessão de acesso a IP de forma arbitrária, né, que hoje basicamente é feita eh tá aberto para todo mundo, né? Qualquer um consegue fazer a eh a chamada de API, tá? Qualquer pessoa de BP abre um ticket ali e pede um usuário e consegue acessar, né? Quando não é isso, o próprio desenvolvedor consegue lá liberar o consultante, eh, o usuário tipo consultor no Congópria. E a gente não tem processo que restringe isso, né? Então, assim, eh, eu acho que a gente tá muito mais na que parte mais crítica para mim é esse processo e essas falhas do que falhas de bibliotecas ou outras falhas de SL inject, tá?

  
  

### 00:30:05

  

**Fabricia Doria:** Boa, Aurélio. E não tem uma fórmula mais que nem uma bala de prata, né? A gente não vai conseguir tomar uma ação que vai resolver tudo, né? Eh, eu acho que a gente vai ter que ter linhas de trabalho aqui para conseguir cobrir isso, né? Ã, Rafa, só para comentar sobre a tua sugestão, tá? Eu já passei por dois cenários. O cenário aonde eh a gente tinha uma forma de publicar isso mensalmente, compartilhar com as áreas, tá? aonde funcionou bem. Acho que pegando ali o que o Edu comentou, era um incentivo positivo aos times buscarem, né? Ah, mas eu não, eu não quero estar aqui, né? Eh, com tanta vulnerabilidade, eu tô corrigindo e tal, que foi positivo e a gente teve exetiva melhora dos indicadores ali, sabe, de acompanhamento ali ao longo de um ano. Só que teve muito do como foi feito isso, tá? Por quê? Porque na outra experiência que eu tive gerou o efeito rebote, que foi os líderes ali, os times se sentirem desconfortáveis de terem algumas coisas expostas, sabe? Do tipo, pô, mas olha aqui, ó, eu não consegui corrigir, tô com mais vulnerabilidades.

  
  

### 00:31:13

  

**Fabricia Doria:** E então assim, por isso que eu acho que é muito mais relacionado ao como e tá alinhado à estratégia que a gente quer seguir, sabe? Então, por isso que a gente tem que ter claro aqui para só para não correr o risco de gerar um efeito roxo, sabe? Eu acho que de alguma forma é importante dar essa visibilidade, mas o como é que a gente tem que tem que combinar bem ali com os com os meus pares, conversar ali alinhado e a melhor estratégia. Yeah.

**Renato Zannon:** Ué, só sobre esse último comentário, eu concordo. Esse aí é uma eh é uma bomba atômica, a gente segura para situações extremas. Eh, acho que é o tipo de coisa para ter no Arsenal, mas não é o primeiro. Eh, eu eu ia comentar sobre o ponto do do Aurélio, que eu eu concordo, tá? Eu acho que a gente precisa de bloqueio na pipeline. A gente precisa de de SAS, a gente precisa de SCA, é óbvio. Eh, mas isso eh, eu acho que as coisas mais críticas que a gente vai encontrar não são daí, né? são são coisas de lógica de negócio, são coisas de eh relacionadas à autorização de APIs, relacionadas a que que mesmo o o AI driven detection lá do Srap tem dificuldade de encontrar.

  
  

### 00:32:36

  

**Renato Zannon:** Eh, eu acho que a gente vai encontrar, tá? eh, seja no modelo de penteste automatizado que a gente tá indo agora, seja com penesto, seja com engajamento do próprio time de ofensivo. Eh, só que hoje a gente não tem um processo para esses casos, né? A gente eh conseguiu encontrar um jeito de fazer isso no caso do eh do SREP. Então, a gente conseguiu expor isso e trazer para as pessoas verem, mas os casos que são potencialmente mais críticos, né? Seja porque a gente descobriu no ofensivo, seja algum alerta do nosso CEP, seja algum alguma coisa que apareceu na cloud, flir, etc., a gente ainda não tem o jeito estruturado de engajar os times para atuar nisso e coisas que potencialmente podem ser inclusive mais urgentes. Eh, então eu não sei se a gente vai sair daqui com uma resposta, mas eu acho que a gente tem que encontrar uma, pelo menos elaborar uma proposta de como em termos de processo eh se o Ítalo percebeu alguma coisa aptitando lá que a gente tem um um bola exposto, como que ele acha que é responsável por aquela aplicação e como que essa pessoa vai ser incentivada a resolver aquele problema no curto prazo. como que a gente sinaliza para liderança.

**Matheus Albarello:** Per, acho que eu sou o próximo.

  
  

### 00:34:13

  

**Matheus Albarello:** Perfeito, Zanão. Acho que só fazendo um gancho aqui com com a tua fala. Eh, aqui a gente pode sair com milhares de ideias, pessoal, de ah, vamos bloquear tudo, vamos bloquear tribal. Eh, que a gente precisa começar de algum lugar. Ponto é esse. Hoje a gente não tem um bloqueio mínimo nem das vulnerabilidades críticas. Ponto. Precisa começar de algum lugar, né? E talvez esse lugar não seja estrategicamente o melhor se a gente começar com o pé na porta e, né, acho que causaria mais caos do que ajudaria nesse momento. Acho que o ponto é a gente introduzir o tema, começar, né, com bloqueios efetivos, criar o processo, como o Zanão falou, porque hoje mal e mal a gente tem um processo, a gente mesmo daqui a pouco Infossecalo eventualmente, né, como se a gente criasse bloqueios demais ou criasse o caos na empresa, né, acho que talvez esse não seja o melhor caminho, né, estrategicamente falando, podemos chegar em algum momento lá. Super concordo com a ideia. Eh, mas temos que dar os primeiros os baby steps aqui, né, os primeiros passinhos e começar com um processo até pra gente ver se Infossec hoje daria conta da demanda de dev nos procurando e nos acionando que aumentaria exponencialmente, né, a partir do momento que a gente começa a bloquear, porque o time de infoc passa a ter que validar os falsos positivos, ainda que a a gente tenha, ainda que a gente faça um fin de todas as ferramentas e seja bem preciso,

  
  

### 00:35:43

  

**Matheus Albarello:** ainda existem falsos positivos e não são poucos, são muitos, né? Então esse trabalho de triagem, falos positivos, os devs nos acionariam. Então a gente vai ter um gargalo aqui dentro do time e a gente precisa testar esse gargalo, ver se a gente, né, tá preparado para isso, que daqui a pouco a gente gera um efeito rebote, né? Os Reds vão dizer assim: "Vá fá, mas aí ó, teu time não consegue nos atender, a gente tá aqui três dias com chamado aberto aí, né? O o pode se voltar contra nós." Então, acho que é é isso, né? a gente tentar a a Fá tem todo um uma estratégia ali de articulação que a gente já levou desse tema ali para com os pares, né, dela para avaliar como a gente segue aqui com o processo de, vamos chamar bloqueio de vulnerabilidades críticas, né? E e quantas a gente pode dividir aqui, Rafa, daqui a pouco assim, o que que é vulnerabilidade crítica. Eu acho que o Aurélio trouxe bem isso, né? Putz, os caras estão corrigindo lá bibliotecas, que também tem que corrigir, é, é crítica também.

  
  

### 00:36:44

  

**Matheus Albarello:** Mas aquilo que a gente vai sair aqui do penest, porque o e o Braga, né, a gente tem um penester agora, né, que é o Rodrigo Braga, que trabalha aqui com a gente, né, não é um head, mas é uma pessoa de red team ali, né, atuando para eh fazer hacking, né, então vai sair ali muita vulnerabilidade do pain test. Para mim, essas são muito mais críticas do que as vulnerabilidades de SAST, de SA e que a gente vai encontrar em pipeline, né? Porque essas são exploráveis e a gente tá provando que elas são exploráveis. Então, tipo, cara, essas aí é prioridade zero assim, né? A gente atuar para corrigir. Eh, aí eu acho que talvez a FA vai ter que ser um pouco mais pé na porta ali, porque essa aí nos a gente tá literalmente mega exposto, né? Mas o as demais, acho que a gente pode ter uma estratégia de correção, enfim, criar o processo ali, como o Zanão falou, eh, estabelecer certinho. Mas o que saia, ah, desculpa, além do penteste que os meninos estão fazendo, a gente tá rodando, uns, acho que a maioria de vocês sabem, o penteste contratado com a SEC, que vai começar superfície externa, mas já estão trabalhando no mapeamento da nossa superfície.

  
  

### 00:37:56

  

**Matheus Albarello:** Eh, e depois vai ter o interno no fluxo do BSP, tá? Então, acho que pega pro Edu também ali o fluxo do BSP, né, principalmente. Eh, então vai sair coisas muito legais desses trabalhos de pain test. E aí acho que assim, prioridade zero zero assim de corrigir aquilo que for vulnerabilidade explorável, crítica e resultante dos pain tests, né? É legal a gente até dividir isso, né? né, o que é vulnerabilidade de pipeline, SAS, SA e Secrets do que a vulnerabilidade de pain test, né? Essas aí são bem bem mais tensas,

**Rafael Leonardo:** Pô, eh,

**Matheus Albarello:** né?

**Rafael Leonardo:** Fá, desculpa te cortar, eu só não queria perder o gancho. Eh, eu acho que a gente tá falando da mesma coisa, mas assimilando coisas diferentes. Eh, quando eu, enfim, tava falando sobre bloqueio de pipeline, eu não tava falando de bloquear pipeline porque a gente tem SAS ou SCA, eh, crítica ou high, tipo, cara, assim, caguei, desculpa, tá, mas caguei para SCA. Eh, eu tô falando de ter um mecanismo que permita, eh, enfim, time de Infossec, eh, o Zanão e o Aurélio, eh, a própria Fabrícia e tal, uma vez tendo alinhado alinhado com com Aurélio, com Edu, com Analu, com Maçã, com Thago, enfim, com quem quer que seja, eh, a gente soltar um finding eh de um tipo específico, por exemplo, tem um novo eh um novo tipo de de de representação no developer hubo

  
  

### 00:39:42

  

**Rafael Leonardo:** findings catalog, por exemplo, e com uma curadoria manual de findings associados ao contexto de uma app, de uma tribo, onde p\*\*\*\*, quando a gente solta um find lá, ele tem um prazo de correção baseado criticidade ou enfim, uma definição arbitrária, eh algo a ser modelado. É, mas p\*\*\*\*, uma vez fado o prazo, o request analyzer não deixa nada entrar em repositórios daquela tribe. É para contornar o efeito de tipo, pô, o core a gente mexe muito pouco. Eh, pô, defecto, hoje o dentro do developer hubo de uma curadoria diferente do que a gente tinha no Defect dos Jumens. Ainda assim, eh, talvez. Ah, e uma vez priorizar, tipo, a gente não quer dezenas de coisas lá, eh, ou pelo menos não, enfim, eh, eh, essencialmente a gente não quer subir dezenas de coisas ao mesmo tempo, mas aí acho que o time manda em termos de prioridade do que deveria Eh, e o que que a gente vai levar para esses pares para poder combinar, enfim, eventualmente priorizar. Mas, eh, o que eu tô sugerindo é a criação de um efeito colateral que bloqueia a tribo, eh, e força ela a olhar para projetos, mesmo aqueles projetos que a gente não dá manutenção tão ativa quando a gente identifica que aquilamento crítico.

  
  

### 00:41:03

  

**Rafael Leonardo:** Eh, de novo, caguei para SCA. Eh, tô falando de uma curadoria manual e localizada, feito por time especializado, mas que vai gerar um efeito amplo na tribo para pressionar a priorização. Kom.

**Renato Zannon:** Ou é, eu acho que é fácil eh confundir as coisas mesmo. Eh, eu eu tô chamando mentalmente isso de cartão vermelho. Eh, se a gente dá um cartão vermelho paraa Tribe, aí ela não pode soltar mais nada em produção até que aquilo seja corrigido, que é diferente de bloquear uma PR, por exemplo, que tá introduzindo uma dependência vulnerável. Eh, e de novo, eu acho que é que é legal, é uma feature legal pra gente ter o nornal, mas é do tipo o extremo de um espectro, sabe? E a gente tem que encontrar os outros passos nesse espectro aí que não sejam só um bloqueio full. Eh, eu eu comentei do defecto, até porque originalmente o defecto é para engajamento de penest. a gente que distorceu ele para para ter coisas detectadas automaticamente. Eh, mas cara, eu concordo, eu tô indo na mesma linha. a gente tem que estruturar esses findings de alguma forma consultável, eh, que seja um Google Sheets, idealmente não, mas que seja um Google Sheets, eh, e que a gente consiga fazer um acompanhamento mais estruturado de coisas que não são eh detectadas automaticamente, porque a gente vai começar a ter bastante coisa eh e a gente precisa, tendo isso bem estruturado do lado de Infosc, de alguma forma, do lado de foundation, a gente consegue ver como que o enforcement pode acontecer.

  
  

### 00:42:46

  

**Renato Zannon:** Aí a gente faz um brainstorm de outras metodologias de como dar visibilidade, notificação no slack e aí eventualmente o cartão vermelho. Pelo menos é é assim que eu tô enxergando aqui.

**Fabricia Doria:** Eu só queria comentar aqui rapidinho que eu existe uma linha muito tênue, ainda mais para abordagem de segurança, quando a gente fala de algum tipo de bloqueio ou até mesmo os cartões vermelhos que o Zanão mencionou, né? Eu acho que a gente já teve um histórico um pouco delicado com relação às conduções e a gente tá aproximadamente um ano aí, né, resgatando essa imagem, resgatando essa confiança. Então, a gente só precisa combinar bem o jogo para quando a gente for eh fazer algum tipo de abordagem, a gente não gerar efeito ao rebote. Isto não quer dizer que a gente vai acatar tudo e não vai direcionar e não vai nortear, não é isso. Até mesmo porque quando tiver algum direcionamento mais inclusivo, a gente vai ter que fazer como e o quão vale a pena. Só pra gente não gastar cartucho à toa e a gente sabe que a gente precisa ter o engajamento, né, os times aos nossos lados e não eh gerar um problema com isso, entendeu? Yeah.

**Renato Zannon:** Talf, eu acho que o eu eu só que eu acho que na verdade o risco maior que a gente segue agora é a gente não engajar o suficiente os times.

  
  

### 00:44:20

  

**Renato Zannon:** Então eu acho que agora a gente tá num outro extremo assim de eh ser soft demais. Isso aí a gente tem que encontrar esse equilíbrio.

**Fabricia Doria:** Exato. Estou contigo.

**Matheus Albarello:** Boa. É encontrar esse equilíbrio, né?

**Fabricia Doria:** Por isso que é fácil fazer segurança. Tu bloqueando tudo, né? Agora vai trazer esse equilíbrio.

**Matheus Albarello:** É,

**Fabricia Doria:** Yeah.

**Matheus Albarello:** exata. Aí, aí sim que nos diferencia, né?

**Renato Zannon:** Eh, fazer uma sugestão aqui pra gente, pra gente encerrando e aí exência se faz sentido. Eh, eu queria dar duas lições de casa aqui. Uma Pfosec de uma proposta de como a gente pode estruturar esse tipo

**Matheus Albarello:** Ah.

**Renato Zannon:** de finding, né? F engine encontrado via pentest ou via pentest automatizado ou enfim qualquer reportado pra gente pode acontecer. Por exemplo, tem muita coisa que provavelmente tá na cabeça do Aurélio do Edu, que a gente não tem estruturado em lugar nenhum e pode ser reportado e a gente vai querer catalogar. Então, como a gente vai querer fazer isso? Em qual ferramenta? Enfim.

  
  

### 00:45:31

  

**Renato Zannon:** E aí depois do lado de foundation a gente pensa nesses enforcements automatizados. como que a gente liga isso com as bases de dados que a gente já tem, que a gente sabe quem é de qual tribo, quem que é líder de quem, qual que é repositório, qual que é o dono desse repositório e como que a gente poderia fazer incentivos à correção eh nos triggers corretos, que aí a gente discute quantos seriam.

**Matheus Albarello:** Boa. Como experiências anteriores, não, a gente tinha uma categoria de vulnerabilidades de EHT, a TICAL hacking test. Essas vulnerabilidades eram tratadas de forma distinta das demais. Acho que pode ser um caminho pra gente aqui também. Tem uma categoria de vulnerabilidades de atical hacking diferenciando de SAS, SA, Secret, etc. Que é SAS, é SAS, o que é CSA, o que é secret secret. Inclusive a gente dividiu isso lá naquela proposta do dos bloqueios de de security gates, né? Eh, e o que é HT, a gente trata de um de uma maneira de fora, né? Porque essas vulnerabilidades que eu comentei aqui de pipeline, elas estão no escopo de upsec.

  
  

### 00:46:52

  

**Matheus Albarello:** A vulnerabilidade de HT, ela tá no scopo de red team, de offensive security, né? Por mais que hoje aqui a gente acabe sendo o Will é o ponto focal dos dos dois temas, né? Eh, a gente também tem o Braga que tá apoiando, né, como como sénior do time. Dá sim, eu vejo espaço pra gente tratar de formas distintas dentro do nosso processo. E aí, eu não sei se enquadraria com EHT isso que você comentou, né, da do que o Edu e o Aurélio, Rafa já conhecem, né, de de experiência deles aqui com as aplicações. É, mas a gente poderia catalogar de alguma forma, ainda que seja como um risco, né? Ou ou ou melhor ou melhor ainda, né? Catalogar isso e o time de ofensiva, o time de o Brag e o Will aqui testarem isso para ver se realmente as vulnerabilidades eh são exploráveis. E sendo, a gente já vai criar o EHT naturalmente delas, né? O a vulnerabilidade HT. Que que vocês acham? Pode ser, Rafa Edu. Concordam? Tem coisas que naturalmente vocês conheceriam, que valeria a pena a gente destacar para fazer pen test.

  
  

### 00:48:26

  

**Eduardo Costa:** Eh, talvez não agora bate pronto, mas acho que vale a gente pensar e compartilhar. Com certeza vai aparecer alguma coisa.

**Matheus Albarello:** Boa, Rafa.

**Rafael Leonardo:** Eh, compartilho da da do sentimento fedor. Acho que enfim, nada de cabeça, mas isso não significa que não tenha nada. Yeah.

**Matheus Albarello:** É uma coisa legal também, Rafa, a gente pedir pros meninos fazer o pen test ou testar os hardenings que foram feitos, né? Que que você acha? As PRS que subiram.

**Renato Zannon:** Sim, com certeza. Tá, tá inclusive na lista de ações aí, né, como como um reteste. Что?

**Matheus Albarello:** Verdade. Só que a gente é, a gente tinha botado ali só. Deixa eu ver. Cadê ela aqui, cara? Não sei se a gente criou. Elas estavam como reteste dessas três aqui, né? Assim a gente não criou, tem que criar uma ação. Ah, tava dentro do, a gente combinou de ficar dentro do escopo de atical hacking, esse item aqui de cima aqui. AC hacking de APIs expostos.

  
  

### 00:49:53

  

**Matheus Albarello:** Eh, Fá, você quer tá com a mão levantada ou só

**Fabricia Doria:** Não, só esqueci dela levantada, desculpa.

**Matheus Albarello:** William?

**Willian Dos Reis:** eh para desenhar esse esse workflow proposta, como a gente lidaria com penestno ou etical hacking testes em ativos externos, que eu acho que é o escopo, né? Eh, a gente começa por fora, depois vai para dentro. Eh, um workflow bastaria, né? Tipo, tipo uma proposta de workflow ali para mostrar para vocês seria o suficiente, né?

**Renato Zannon:** Acho que sim.

**Willian Dos Reis:** Tá?

**Renato Zannon:** Acho que sim. É, e como que a gente poderia estruturar informação, né, do tipo, e aqui eu tô pensando de forma bem tática, do tipo, em qual API eu poderia bater para pegar esse dado? Ou eu não,

**Willian Dos Reis:** Boa.

**Renato Zannon:** né, o Rafa,

**Willian Dos Reis:** É,

**Renato Zannon:** eu faço nada.

**Willian Dos Reis:** até isso, isso nasce daquela conversa que a gente teve lá no Inerson, Rafa, de como a gente poderia apresentar isso no Develop Hub. Só que daí é uma coisa que eu ia até aproveitar para perguntar para a proposta do workflow. Talvez aqui já me parece too much compartilhar coisas exploráveis para todo mundo develop, mas eu lembro que tinha uma parte de um componente que a gente poderia fazer autorização num submódulo do develop.

  
  

### 00:51:06

  

**Willian Dos Reis:** Então, se isso é uma opção, a gente pode lidar ali, né? Então, acho que seria legal eh essa parte de de submeter uma um item assim, tipo, não precisa ser que o Aurélio ou o Rafa ou Eduardo sabe que tá explorável, mas pode ser também tipo uma preocupação, pô, acompanhei o projeto ali e talvez lá devia ter, sei lá, um JWE e não ter dado a criticidade lá da Clain Testing. Então, tipo, um lugar que possam submeter essas coisas pra gente, né? E também para eu desenhar esse workflow, acho que vale estar linkado já com esse espaço para submeter, mas essa submissão a gente linkaria com, por exemplo, eh, open to anyone, assim corporativamente quanto tripulante, ou ainda alguns escopos de pessoas chaves. Eu eu sei, eu fiz as perguntas muito mais pro como, mas é porque vai me ajudar no workflow, tá?

**Renato Zannon:** aberto sugestões. Eh, eu a princípio não restringiria, tá? Eh, não veria problema de alguém submeter algum concerne em alguma aplicação. Só teria eh a comunicação tem que ser bem clara, só para não virar um segundo Cserch, sabe? para não virar uma parada de sei lá, tem algo estranho no meu computador alin, por favor.

  
  

### 00:52:27

  

**Willian Dos Reis:** Так.

**Renato Zannon:** Não é essa a ideia,

**Willian Dos Reis:** M.

**Renato Zannon:** mas a comunicação ficando clara nesse sentido, eu acho que não não veria por restringir. Eh, cara, pode ser algo tão simples quanto, sei lá, um gira service desk, sabe? Eh, não acho que a gente precisa pensar em nada super sofisticado, é só ter os canais claros e que todo mundo conheça.

**Matheus Albarello:** Boa, boa. Show de bola,

**Renato Zannon:** como eu falei, mas até pode ser, sei lá, uma derivação do Cert, se vocês sabem que faz sentido,

**Matheus Albarello:** gente.

**Renato Zannon:** se o se se tiver um caminho claro para pra galera eh reportar e a gente se vira para triar internamente.

**Matheus Albarello:** Bem, é

**Willian Dos Reis:** vira ainda o único lugar para reporte de qualquer coisa, né?

**Matheus Albarello:** o

**Willian Dos Reis:** Daí pode ser que internamente a senha a gente saiba refinar para qual squad de infosc eh vai cair a carga de trabalho, né? Yeah.

**Matheus Albarello:** Sim. É, o Rafa nos ajudou ali, né? Principalmente ali o uma atividade que eu tava tocando de mapeamento das APIs, né? Então tem bastante trabalho ali já, muito.

  
  

### 00:53:46

  

**Matheus Albarello:** Inclusive é o Will teve que mudar a estratégia ali dos pain tests para ser mais assertivo e foram muitos end points, né, para serem explorados, né, no na visão white box. Então, acho que já tem bastante coisa ali para que a gente pode explorar, mas talvez a gente possa ser um pouco mais assertivo. É. E Rafa, você acha que os tiars das aplicações, a gente usá-los como direcionador, faria sentido a tiarização nesse caso aqui? Ou a gente pode acabar deixando, sei lá, pega algo de tier 3, que também era importante, a gente, sei lá, não testou.

**Rafael Leonardo:** Eh, pô, eu acho que faz sentido levar F em consideração. Eu só tenho duas ressalvas. Eh, a primeira é que tier 3 e low impact é fall. Eh, porque então pro que tiver dentro do falle. De repente a gente faz um double check num fórum um pouquinho mais amplo que esse daqui para entender se tem alguma coisa nesse bolo que deveria estar classificada como tierum, por exemplo. Eh, e aí, enfim, eh, eh, endereçar pontualmente, porque a gente tá com 70 ou 65% de aplicações em fallback. eh pode ter coisa aí que é crítica e eventualmente ainda não foi classificada.

  
  

### 00:55:18

  

**Rafael Leonardo:** Ah, mas acho que vale considerar com essa ressalva. Eh, só, enfim, eh, também levaria em consideração aquilo que o Aurélio tinha trazido no começo de considerar como prioritário, principalmente se já tiver como tier um, eh, ou até como tier 2, aquilo que é facilmente eh, enumerável. Então, p\*\*\*\*, aquilo do leitad form ou do app de forma mais transparente, porque necessariamente vai tá sendo refletido classificação. E por esse é um metadado que para não sei se a gente deveria necessariamente esperar um input, isso deveria est sendo enriquecido no backstage.

**Renato Zannon:** É o tipo de coisa que talvez a gente consiga até extrair estaticamente da consig do Cong ou então do próprio IS, né? Eh, exposição pra internet. Eh, eu concordo que que o TIR pode ser um input, mas ele não é um único, principalmente porque o modelo de tirar ele foi pensado com foco em disponibilidade do serviço e não criticidade da informação que tá ali. Então, assim, no modelo é tecnicamente possível você ter uma tier 3 que tá cheio de dado pii. Eh, não é não é inconsistente com a forma que o modelo foi desenhado, tá? Eh, ele é mais sobre o que que cai se eu derrubar essa aplicação. Então, eu acho que pode ser um input, porque é uma, principalmente se for, por exemplo, uma vulnerabilidade de deni of service, aí é super crítico numa aplicação tier um.

  
  

### 00:57:03

  

**Renato Zannon:** Eh, mas um IDOR não não necessariamente o IDOR será uma aplicação TI3 torna ele menos impactante.

**Matheus Albarello:** É, é, concordo. Isso cria uma complexidade eh bem grande ali do ponto de vista de testes, né? A gente vai tem que testar, sei lá, daqui a pouco praticamente tudo. Então, só que quando a gente olha pro tudo, como que a gente prioriza, né? Quais são os mais importantes?

**Renato Zannon:** É,

**Rafael Leonardo:** Шука.

**Renato Zannon:** o critério aqui é reachable, reachable da internet e descobrível facilmente.

**Matheus Albarello:** Primeiro,

**Renato Zannon:** É, e aqui eu acho que a gente poderia est considerando input e cara, pega o APK do nosso do nosso aplicativo, vê que que a gente descobre de Poent, pega os nossos websites, pega, sabe, esse tipo de coisa assim, os int de points da Creditas, sabe? Esse tipo de coisa mais de surface mesmo. É. Oh.

**Rafael Leonardo:** Isso é assim, a gente tá com 260 ou 240 points expostos no Cong, se eu não me engano. Eh, bastante coisa ainda, talvez. Eh, não sei o que você acha, Zom, mas eh se eu precisasse escolher uma prioridade, eu olharia pro que é user type account.

  
  

### 00:58:20

  

**Rafael Leonardo:** ou customer. Eh, porque dentro do que tá sendo exposto, isso possivelmente é o que tá reachable para customer. E aí? Não sei como é que tá de volume, mas p\*\*\*\*, não vão ser as 260.

**Renato Zannon:** Sim, perfeito. É, a gente pode ter uma longa discussão aqui sobre priorização desse tipo de coisa, mas eh falando da criticidade do finding, eu acho que tir pode ser um dos um dos critérios, mas não eh não é o principal. Eh, eu acho que eh reability a partir da internet é um deles. Eh, usar nosso modelo de autenticação padrão ou não é outro, né? Tem umas aplicações legadas do consignado que tem um modelo de autenticação própria. Enfim, acho que a gente pode listar alguns aí. Eh, casas. Nossa, nem eu lembro que casas existiu. Ficou triste. Eh, e eu preciso ir, mas eu vamos combinar assim, então. A gente pensa nisso em paralelo e tenta tenta trazer uma proposta.

**Matheus Albarello:** Show de bola, combinado. Eh, igual vou compartilhar, Rafa, contigo, Edu, com Aurélio, aqui o plano, se vocês, né, bater o olho aqui, ver se tá faltando alguma coisa, que a gente possa adicionar.

**Renato Zannon:** Так.

**Matheus Albarello:** O Edu já me passou algumas ali, inclusive para adicionar aqui. Eh, mas qualquer coisa que vocês virem para complementar, fiquem super à vontade aqui no nesse

**Fabricia Doria:** Tá bom, eu vou precisar ir lá também, mas eu acho que é importante daí deixar o Edu e o Aurélio de com acesso,

**Matheus Albarello:** Sì.

**Fabricia Doria:** eles vão complementando o que precisar e a gente centraliza nesse doc aqui tudo e aí depois a gente vai reorganizando, tá bom? Beleza,

**Idamar Bochnia:** Só para avisar que o O Edu quanto Saraiva tem acesso lá no drive,

**Fabricia Doria:** pessoal.

**Renato Zannon:** Olha, gente.

**Idamar Bochnia:** tá gente?

**Eduardo Costa:** Tá bom.

**Matheus Albarello:** Bom, valeu, até mais, pessoal.

**Hithalo Da Silva Borges:** Valeu, pessoal.

  
  

### A transcrição foi encerrada após 01:00:25

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr