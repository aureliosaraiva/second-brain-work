# ð Observações  

 mai. 22, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MjJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?usp=drive_web&tab=t.jcduc2zalcyp) 

  
  

### Resumo

Reunião abordou padronização de integrações, métricas operacionais e otimização de processos técnicos via novas estratégias de desenvolvimento.  
  
**Integrações e Padronização**  
Equipe avaliou o status do VPR e da Único com foco na estabilidade do webview. Discutiu-se a necessidade de normas de arquitetura para evitar desorganização em projetos.  
  
**Métricas e Decisões**  
Analise de incidentes revelou 30% de erro em biometrias. Decidiu-se remover o botão de fechar a experiência na Único para mitigar falhas de usuários.  
  
**Fluxo e Refatoração**  
Equipe alinhou a automação de revisões de código via ferramentas externas. Priorizou-se a integração de validação diretamente no frontend para otimizar fluxos de desenvolvimento.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Remover botao fechar: Remover o botao de fechar a experiencia do cliente para evitar erros na aplicacao.
  - \[Gustavo Akira Uekita\] Criar card analise: Criar card para investigar a flag de analise sem provider elegivel.
  - \[Gustavo Akira Uekita\] Remover flag: Remover a flag de analise apos conclusao da verificacao.
  - \[Gustavo Akira Uekita\] Criar interface CLI: Implementar interface de linha de comando para auxiliar nos projetos.
  - \[Luiz Morais\] Processar Pull Requests: Despachar os Pull Requests pendentes na fila e iniciar a etapa de validacao.
  - \[Luiz Morais\] Criar card refatoracao: Criar card especifico para concentrar as sugestoes de refatoracao nao bloqueantes apos as revisoes de codigo.
  - \[Luiz Morais\] Ajustar transactions providers: Criar card para realizar analise e correcao do fluxo de captura de transacoes nos provedores.
  - \[O grupo\] Instalar plugin revisao: Instalar e utilizar o plugin de revisao de codigo para alinhar o trabalho com os padroes da empresa.
  - \[O grupo\] Reduzir gargalo revisoes: Desenvolver estrategias para eliminar o gargalo atual no processo de revisao de codigo dos Pull Requests.

  
  

### Detalhes

  - **Atualizações sobre VPR e Integração Único**: Gustavo Akira Uekita iniciou a reunião revisando o andamento do VPR e a integração com a Único, observando que o ambiente webview, embora inóspito, apresenta erros em frequência inferior àquela observada com o Serasa ([00:00:00](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.viay5lsliqp0)).
  - **Padronização de Projetos e ADR de MCP**: A equipe discutiu planos de padronização em colaboração com Edu e Manuel, concordando que estabelecer normas é essencial para evitar desorganização, sem necessariamente bloquear a criatividade. Luiz Morais mencionou que Aurélio enviou um documento de arquitetura (ADR) referente à integração de MCP, destacando a necessidade de monitorar chamadas para evitar excessos na documentoscopia ([00:01:23](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.w4weo9lou4jk)).
  - **Gestão de Fluxo de Trabalho e Code Review**: Thiago Lobo Da Silva e Luiz Morais revisaram o status das tarefas no quadro de projetos, definindo movimentações para as colunas de revisão de código e desenvolvimento. Thiago Lobo Da Silva indicou que aguarda a finalização de uma tarefa pendente para proceder com a integração na branch master ([00:03:34](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.gldogz19z1ht)).
  - **Análise de Incidente e Métricas da Único**: Gustavo Akira Uekita apresentou dados sobre incidentes na Único, onde 30% das 130 biometrias processadas apresentaram algum erro, com a webview sendo responsável por apenas 8% desse total. A equipe decidiu remover o botão de fechar a experiência na Único para evitar erros de usuário e criar um novo card para tratar a flag de análise de provedores ([00:04:45](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.h16cvh19znbi)).
  - **Spike de Desenvolvimento e Design de Rotas**: Gustavo Akira Uekita planeja concluir um spike de desenvolvimento até terça-feira, caso a instabilidade do Serasa não cause novos impedimentos. Paralelamente, Luiz Morais e Gustavo Akira Uekita alinharam a necessidade de definir uma estratégia para as rotas dos gateways no monorepo, focando em evitar duplicidades ou quebras de design ([00:07:25](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.x9c2wnfd75aa)).
  - **Progresso de Migração e Estratégia de Validação**: Luiz Morais detalhou o progresso na migração e implementação de serviços de biometria e injeção de documentos. Para otimizar o fluxo, a equipe optou por integrar a validação com o frontend em vez de criar artefatos (mocks) para o backend, estratégia aprovada por Henrique Luiz Sousa para evitar retrabalho e focar na entrega de valor ([00:10:04](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.fqmm338mpjrs)).
  - **Gestão de Pull Requests e Refatoração**: Gustavo Akira Uekita expressou preocupação com o acúmulo de Pull Requests e o risco de retrabalho ao adiar sugestões não bloqueantes. Luiz Morais explicou que a consolidação dessas sugestões em um único card de refatoração futuro foi uma medida adotada para evitar conflitos de código, embora o grupo pretenda ajustar essa prática para evitar passivos técnicos a longo prazo ([00:14:34](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.w5vq6pq47oth)).
  - **Automação de Revisões e Alinhamento com a Empresa**: A equipe discutiu maneiras de superar o gargalo nas revisões de código. Gustavo Akira Uekita sugeriu adotar a automação via GitHub Copilot, prática utilizada pelo time de Manuel, para acelerar as revisões. Luiz Morais recomendou o uso de um plugin no Cloud criado por Aurélio, que visa alinhar as práticas de desenvolvimento às normas da empresa ([00:18:06](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.tsb04vvt068v)).
  - **Monitoramento de Anomalias em Documentoscopia e Cota da Único**: Gustavo Akira Uekita relatou um volume atípico de quase 16.000 documentos processados no Documentoscopia Manager, sugerindo a possibilidade de uma falha ou uso indevido por bots, situação que está sendo investigada com o time de componentes. Além disso, reforçaram o monitoramento da cota da Único para não exceder o limite estabelecido de 7.000 ([00:20:30](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.hob2urpiip5t)).
  - **Persistência de Transações e Refatoração de Provedores**: Luiz Morais e Gustavo Akira Uekita identificaram que o método de transação não está sendo chamado corretamente em todos os provedores durante o fluxo de captura. A equipe decidiu criar um card para refatorar a interface dos provedores, garantindo que a persistência de transações seja implementada de forma consistente, evitando a necessidade de replicar essa lógica em múltiplos pontos ([00:22:47](https://docs.google.com/document/d/1aGanMWCtrTEc7u6J_Lw6cl1ozZIy1HD7tvluEi-OtRA/edit?ouid=108913238464406425154#heading=h.uymz01bh41p0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=I8qODMnkkhHKCDAU6apNDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 22 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom dia.  
**Thiago Lobo Da Silva:** E aí, bom dia.  
**Gustavo Akira Uekita:** Tchau.  
**Thiago Lobo Da Silva:** Beleza,  
**Gustavo Akira Uekita:** Cara, tomara que não exploda nenhuma bomba hoje.  
**Thiago Lobo Da Silva:** mano, ontem foi tenso, hein? Tá doido.  
**Gustavo Akira Uekita:** Ah, já, já, já tô acostumado, n,  
**Thiago Lobo Da Silva:** Não tem muito o que fazer,  
**Gustavo Akira Uekita:** né, não,  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** né, porque a gente tá acostumado que é bom, né? Nossa.  
**Thiago Lobo Da Silva:** Exatamente.  
**Gustavo Akira Uekita:** Eh, aí eu separei hoje de manhã para VPR, vi o seu, vi o do Luí, os do Luiz, né?  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Acho que eu vi uns dois ou três do Luiz. E também eu tô acompanhando as coisas da Único, né? Tô vendo que em web viw ela dá erro também, mas menos que o Serasa.  
**Thiago Lobo Da Silva:** Que bom.  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Bom dia,  
**Thiago Lobo Da Silva:** Bom dia,  
**Gustavo Akira Uekita:** Lucia.  
**Luiz Morais:** pessoal.  
   
 

### 00:01:23

   
**Gustavo Akira Uekita:** Beleza. Quer ver lá que eu aprovei seu pé?  
**Luiz Morais:** Ei, já fui seu mé aqui. Já passar muito que hoje a fila tá grande aqui.  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** Mulou nove ontem.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Faz aí atenção, viu? Cara, meu  
**Gustavo Akira Uekita:** Tá mesmo.  
**Luiz Morais:** parceiro.  
**Gustavo Akira Uekita:** Eu tô tava tava conversando com o Edu, né, e com o Manuel. Estão falando de alguma coisa em junho ou julho de fazer padronização.  
**Luiz Morais:** É, padronização bem feita.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** pode ajudar. Qualquer coisa pode bloquear criatividade,  
**Gustavo Akira Uekita:** Ah, mas tem que pagalizar,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** né, cara? Que senão vira bagunça.  
**Luiz Morais:** Já tá começando a baguncinha já.  
**Gustavo Akira Uekita:** Já tá começando, já tá começando a bagunça. Já tem  
**Luiz Morais:** O Aurélio mandou um ADR de MCP. Deixei aqui para dar uma olhada  
**Gustavo Akira Uekita:** ouv.  
**Luiz Morais:** depois.  
**Gustavo Akira Uekita:** Ah, eles vão começ Mas os ADR vão começar a vir, né?  
   
 

### 00:02:40

   
**Gustavo Akira Uekita:** MCP integraç.  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** Isso o que que pode fazer, o que não pode fazer também, porque se deixar livre aí o pessoal vai ser ser um bote para fazer para chamar documentoscopia e vai ter 17.000 documentoscopias. Daqui a pouquinho a gente não vai saber nem de da onde tá vindo.  
**Luiz Morais:** É verdade.  
**Henrique Luiz Sousa:** E aí, gente?  
**Gustavo Akira Uekita:** Onde  
**Henrique Luiz Sousa:** Bom dia.  
**Thiago Lobo Da Silva:** Bom dia,  
**Gustavo Akira Uekita:** é  
**Henrique Luiz Sousa:** Sexta-feira mais tranquila hoje, sem show do  
**Luiz Morais:** Graças a  
**Gustavo Akira Uekita:** eu tenho? Não, não,  
**Henrique Luiz Sousa:** Serasa.  
**Gustavo Akira Uekita:** não. Gente, fala baixo,  
**Luiz Morais:** Deus.  
**Gustavo Akira Uekita:** fala baixo.  
**Thiago Lobo Da Silva:** Eh,  
**Gustavo Akira Uekita:** O servidor deles vai escutar, vai cair, cara. Não pode  
**Henrique Luiz Sousa:** Cometi um erro.  
**Gustavo Akira Uekita:** não,  
**Henrique Luiz Sousa:** juvenil aqui. Eu acabei de falar Serasa. Cara, se fala  
**Gustavo Akira Uekita:** não pode, não pode.  
**Henrique Luiz Sousa:** serasa  
**Gustavo Akira Uekita:** A gente fala os outros nomes.  
   
 

### 00:03:34

   
**Gustavo Akira Uekita:** Berry Flow, Brcan.  
**Henrique Luiz Sousa:** serasa é o nome que não pode ser falado.  
**Gustavo Akira Uekita:** Pode não, cara.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Bora.  
**Henrique Luiz Sousa:** Подили.  
**Luiz Morais:** embora. Eh, ontem não lembro qual foi esta ordem, eu comecei por mim. Diagão  
**Thiago Lobo Da Silva:** Boa. Essa que tá em COD review. Vou dar uma olhada no review de vocês lá. Eh, tá indo bem,  
**Luiz Morais:** aqui.  
**Thiago Lobo Da Silva:** na verdade. Ã, deixa eu dar uma é essa aí tá review de vocês e a que tá em Isso, essa mesmo. Tá boa. E a outra também tá tô esperando na verdade pode mover para em desenvolvimento. Ah, em tudo, Luiz.  
**Luiz Morais:** Essa daqui a tá boa.  
**Thiago Lobo Da Silva:** Isso,  
**Gustavo Akira Uekita:** É arrasta para em  
**Thiago Lobo Da Silva:** isso,  
**Gustavo Akira Uekita:** progress.  
**Luiz Morais:** Ah.  
**Thiago Lobo Da Silva:** boa. A esta aí tá como depende da outra, né? Eu tô esperando só acabar o review dela para poder eh apontar  
   
 

### 00:04:45

   
**Luiz Morais:** Oh.  
**Thiago Lobo Da Silva:** paraa master direto e não para ela, né? Aí eu já abro abro per também quando finalizar,  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** mas também já já acabei desenvolvimento sem edimento está seguindo bem aí de do dia as duas já estão que revisadas por todo mundo,  
**Luiz Morais:** Beleza. Eh, saindo aqui da dele,  
**Thiago Lobo Da Silva:** né?  
**Luiz Morais:** já faço a review. Não sei se eu cliquei errado aqui, ela sumiu. Sair da dele, a gente vê rapid.  
**Thiago Lobo Da Silva:** Tá bom.  
**Gustavo Akira Uekita:** pessoal,  
**Thiago Lobo Da Silva:** Obrigado.  
**Gustavo Akira Uekita:** ontem a gente teve aquele incidente. A gente teve aquele incidente, né? querendo não tirar bastante tempo. Eh, a gente fez a questão da Verada única, eu tô analisando os dados, né, que a gente tem até agora. Hã, algumas coisas que eu tirei do da própria UNICO são que eh em porcentagem ela tem menos erros que a até em Webew do que o próprio Sero. Então, por exemplo, das 130 biometrias que estiveram, algumas viram erros mesmo, que vai ser uns 30%, viram algum tipo de erro.  
   
 

### 00:06:00

   
**Gustavo Akira Uekita:** E desses 30% das webviews, só 8% viram. Ou seja, Webv tem 8% de erro adicional em relação ao normal, né? Então, comparado ao Seraza, isso é um grande avanço e também quer dizer que a único funciona OK em Webv, apesar de ser um ambiente realmente bem inóspito para para as nossas  
**Henrique Luiz Sousa:** Так.  
**Gustavo Akira Uekita:** aplicações. Ã, tem alguns problemas em relação ao à própria Único, que eu vou ter que retirar um botão de fechar experiência que existe hoje e que um cliente clicou e ele realmente fechou a experiência e deu erro para esse cliente. Então eu vou retirar esse botão de fechar porque não é o ideal ter uma ação que o cliente não podia fazer podendo fazer. E também tem uma questão do da flag de análise que eu tô analisando que não encontrou um provider elegível, mas eu já vou verificar e qualquer coisa converso com Luiz ou com o Henrique para mudarem a flag. H, em relação a esse,  
**Luiz Morais:** Esse daí tá em algum carro? Vou trocar um card  
**Gustavo Akira Uekita:** eh, ah, não,  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** eu já vou criar um card para isso que ontem foi bem corrido e eu já e também eu já tô terminando a parte spite,  
   
 

### 00:07:25

   
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** eu tô fazendo isso em paralelo, aí eu tô falando para ir lá fazer as verificações, etc. E eu vou tirar a flag já, mas no geral eu espero terminar até terça. Esse spike no máximo, se não ocorrer mais nenhum tipo de problema. E esses dias tá bem difícil. O Será tá dando muito problema, tá dando muito, principalmente indisponibilidade. Ontem a gente teve disponibilidade tanto de documentos com Pia como biometria e isso causou alguns percalços.  
**Luiz Morais:** Beleza. Aí vai olhar aqui aquelas rotas que possa ter eh ser compartilhadas, porque lá no mono cada wid tem sua próprio, seu próprio gateway que bate nas rotas. É para ver qual vai ser a abordagem. Você não vai ter uma abordagem de duplicidade ou você não vai unificar quebrando o design de lá. é fazer uma análise em cima  
**Gustavo Akira Uekita:** Uhum. É como a gente vai criar as rotas,  
**Luiz Morais:** disso.  
**Gustavo Akira Uekita:** né? Se a gente vai ter que criar as fotos de qualquer jeito, né? Então acho que não tem problema não.  
**Luiz Morais:** Vão ser novas, né?  
   
 

### 00:08:37

   
**Luiz Morais:** né? O problema é o cuidado que tem que ter é se for usar alguma rota que é que já tem  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** hoje, porque tem esse tradeof aí ou a gente usa os dois gaters eh com uma certa duplicidade ou a gente quebra um pouco o design fazendo um edit apontando pro gator do outro. Eu não sei nem se isso é permitido, mas tem que ter um certo cuidado com  
**Gustavo Akira Uekita:** Vamos fazer um cli para casa.  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** Consegui para projetos.  
**Luiz Morais:** Boa. Eh, tô passando da minha aqui ontem. E aí tá insana, mano. que ontem eu gastei bastante tempo com essa com esse PR aí ou com esse incidente aí também que eu tô na análise, respondi até algumas coisas para ajudar porque Só tinha o Samuel ou abri a fora ontem. Eh, mesmo assim, quando tá tudo já listada, já tá muito rápida quando é só para executar. Cheguei a acumular nove PRs ontem, cara. Comecei a despachar hoje só. Hoje já foram três me eh fazer aqui a a lista do que foi enviado paraa produção desde ontem. Ontem foi um médio e mais dois de outro. É, depois da última dele.  
   
 

### 00:10:04

   
**Luiz Morais:** Ahã. Registrar foi pouco ontem porque o pessoal não tava muito ativo. Eu comecei a apuntar o pessoal no direct e eles começaram a mais ativo. Eh, então foi essa de registrar o gatway. Ela fez essa ordem aqui, implementar o biomético gatway. Eh, depois essa essa outra tesca de implementar o Biometric Service. Depois foi meiada essa outra de implementar o o Biométric e as rotas API House. Depois essa de registrar o o BFF de Biometrixs no BFF principal. Eh, fiz também implementei novas essas quatro últimas tescas aqui, eh, de implementar o o gateway document injection já esse que eu tava falando de biometria. Depois implementei o os services de document injection. Eh, quando eu falo implementar é migrar, implementar no novo site. Eh, depois implementei esse as rotas de document injection, o novo VPF lá, e depois eh fiz esse registro de document injection no BFF principal. Eh, eu acabei todas as migrações, aí entrei agora para para ter essas tes de validação. Esteja, então até a próxima dele. Vou tô falando um pouco alto que não sei se vocês estão ouvindo. Eu vou fazer um pedidozinho de microfone que o meu aqui eu perdo,  
   
 

### 00:11:44

   
**Gustavo Akira Uekita:** Mas tá provando.  
**Luiz Morais:** tá, né? Então, até a próxima dele. Vou despachar os PS que estão na fila, iniciar a validação. Estejo, mas tenho algo para conversar com vocês no no pós dele aí para ver se vocês concordam, porque eu tô visualizando um caminho que a gente pode ganhar mais tempo aí. Eh, ao invés de fazer uma validação agora e outra validação por fronte, eh, a gente ganha tempo. Eu explico melhor no po dele ali para não entrar no assunto. Aliás, acho que já fechou aqui, né? já todo mundo já falou. Então, entrando já no pós dele, eh, essa validação esteja, como o BFF deles é um pouco diferente, não é um serviço à parte em que a gente pode bater direto no nos end points, no no na camada de apresentação. A camada de apresentação aqui do é o front, basicamente chama o BFF interno. Então, a gente teria que fazer algumas coisas aqui, criar alguns artefatos para testar. é o que vai conseguir um certo tempo. Então, para ganhar tempo, uma opção seria, como já tá avançando, entrar já de vez no começar a puxar as tescas de migração de fronte também e aí já fazer a validação esteja juntos, porque o front já vai testar o gator e tudo, a gente já evita criar artefato, evita perder tempo e tem mais um ganho.  
   
 

### 00:13:07

   
**Luiz Morais:** Aí saber o que que vocês acham, como é que você tá alinhado aí com as prioridades, gente, já pode puxar.  
**Henrique Luiz Sousa:** Eu acho que que vale sim a gente considerar essa esse teste já junto, né? Eh, não entrega, olhando assim, a gente não entrega valor só com essa com esse primeiro épico, né? Então a gente precisa do front para entregar valor e a gente gastar tempo criando Mox, criando qualquer artefato agora que vai ser descartado depois. Acho que a gente pode evitar nesse nesse caso. Então manda bala no fronte também,  
**Luiz Morais:** Perfeito. No ritmo que tá,  
**Henrique Luiz Sousa:** tá?  
**Luiz Morais:** acho que vai ser mais rápido do que o previsto todo, graças a Deus.  
**Henrique Luiz Sousa:** Onde mais? Aí só aquele ponto de atenção é que talvez a gente possa fazer uma pausa nessa nessa iniciativa, mas para começo da semana que vem, começo, meio da semana que vem, né? Mas a princípio vamos seguindo com ela e aí se a gente entender depois que faz uma pausa a gente realinha.  
**Luiz Morais:** Pronto, perfeito. Então, tudo alinhado também a parte dessa S.  
**Gustavo Akira Uekita:** Eh, em relação a os pers,  
**Henrique Luiz Sousa:** Ja.  
   
 

### 00:14:34

   
**Gustavo Akira Uekita:** né? Eu concordo que tá uma velocidade bem legal, só que não sei se ficar fazendo muitos pergando tudo pro para todas as opções não bloqueantes pro final também seria se é muito bom, né? Pensando agora que a gente tá fazendo algo novo, é beleza, né? Mas quando for incremental, né, que é uma coisa que já existe, eu não sei se é tão legal a gente subir alguma coisa que demanda algum tipo de mudança futura, né? que aí sim seria um retrabalho na teoria, né? Porque a gente subiria um PR, teria um CIA a mais por causa que de uma sugestão que foi feita em outro PR, mas isso é só um comentário em relação ao que aos aos PS que a gente tá tendo agora, etc.  
**Luiz Morais:** Boa. Para quem não acompanhou o chat lá no canal de review, ó, aa tá falando de foi feito algumas sugestões não bloqueantes no no PR. E aí eu comentei lá que vou deixar para uma um card de refatoração e vou juntar todas as sugestões não bloqueantes e fazer uma de uma só vez no final, porque devido ter uma lista de PR, se eu fizer agora, ele vai aumentar risco de conflitos. Eh, então, eh, dessa forma evita o conflito e assim evita o ganha um pouco de tempo evitando lidar com isso agora, eh, mas realmente, eh, isso tem um certo risco, né, porque vai adiando aí um eh vai adiando,  
   
 

### 00:16:06

   
**Luiz Morais:** mas como eu já tava com tudo na fila,  
**Gustavo Akira Uekita:** Não.  
**Luiz Morais:** meio que eu fui forçado a tomar essa decisão,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** não teve jeito, porque o pessoal Aurélio ontem mesmo tava off, tava podendo não revisar o Alcov que quem revisa mais tinha voltado de férias tava bem sobrecarregado, dependendo no PR e aí não podia parar, eu fui mandando os PRs em draft aí na fila. Ah, mas outra realmente a forma mais indicada, principalmente quando a gente não tá nesse cenário aí, é já aí passando mesmo, porque depois pode ter retrabalho mesmo, como se falou, até porque pode construir uma coisa em cima de algo que depois vai refaturar e o passivo de refatoração ficar  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** maiorando  
**Gustavo Akira Uekita:** É, é justamente por isso, né? Porque senão passivo de repertuação vai ficar bem grande, mas é,  
**Luiz Morais:** aquilo, né?  
**Gustavo Akira Uekita:** você vai virando realmente um débito,  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** Então você vai depitando uma hora, uma hora vai ficar gigante. Então é bom a gente tomar esse esse cuidado em relação a isso.  
**Luiz Morais:** Perfeito.  
   
 

### 00:17:03

   
**Luiz Morais:** Concordo. Assim que zerar.  
**Gustavo Akira Uekita:** E o e  
**Luiz Morais:** Vou vou voltar para esse modo aí. Só dessa vez que abrir essa sessão.  
**Gustavo Akira Uekita:** Uhum. não, sem problemas. É só pra gente tomar cuidado que na empolgação a gente vai fazendo e tudo bem, faz sentido, né? é uma coisa nova,  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** a velocidade realmente assombrosa. Mas eh só para tomar esse cuidado, porque tem vezes que isso faz sentido, mas tem vezes que também vai ser um problema. Então a gente só tem que tomar esse cuidado a mais. E também a gente tem que dar um certo tipo de jeito nesse gargalo, né? Se você for pensar, os péss estão virando um gargalo agora,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** já porque a velocidade tá aumentando bastante,  
**Luiz Morais:** vamos ter sido isso já, né? Acho que a nível de nem só nós aqui.  
**Gustavo Akira Uekita:** não assim, a nível de empresa, eu conversei com outras equipes e realmente eles estão também tendo esse problema. Então a gente tem que pensar em estratégia sobre isso. A gente pode até falar em outra agenda para não estender muito o pós dele, mas a gente precisa realmente pensar em maneiras de tirar esse gargalo dos dos PRs.  
   
 

### 00:18:06

   
**Gustavo Akira Uekita:** Ã, a gente também tem que tomar cuidado que tá tendo muita questão de eh pode se fala eh muita gente fazendo individualizada, né? tem muitas squads fazendo individualizado e a gente tem que colocar mais isso como time, como padronização paraa gente não ter problemas de, por exemplo, esse propriamente de fazer e de escrito, né? Por exemplo, a gente tem que ter otimizações para ir a hoje em dia. A gente vai ter que pensar em em slides,  
**Luiz Morais:** O o Aurélio criou um plugin, aparece lá no cloud, que tem várias coisas sobre isso e aí parece que já tem essa intenção. Vocês puderem usar também porque aí já vai ficar até mais alinhado com  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** que a empresa tá querendo trazer. Eu até tentei usar aqui, falar com ele porque tá dando um conflito quando eu abro o PR, tá? Um canto disse que tá instalado, no outro canto disse que não achou a gente. Aí se vocês até puderem ajudar também a a usar também é um plugin só instalei.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Aí quando a gente manda o PR ele já intercepta, até já faz. Aí talvez a intenção seja isso. A gente acompanhando e usando, a gente tanto vai ficar por dentro do que estão já estão pensando sobre isso, né?  
   
 

### 00:19:23

   
**Luiz Morais:** poder fazer sugestões como complementares e evitar que pareça desinformada. Então, acho que vai ser muito importante a gente ficar  
**Gustavo Akira Uekita:** Eh, na questão de PS, eu tô pensando em fazer como o time do Manuel fez,  
**Luiz Morais:** usando  
**Gustavo Akira Uekita:** que é automatizar via copilot muit das partes, por causa que eles fizeram meio que uma automação com Git Hub Pilot para fazer alguns testes também, então para garantir de uma um code review mais rápido.  
**Luiz Morais:** a automação de de revisão, né?  
**Gustavo Akira Uekita:** Isso. Automação de revisão IPS lá no lá no próprio GitHub.  
**Luiz Morais:** Tá rodando no local ou lá lá  
**Gustavo Akira Uekita:** Eles tem um eles falaram que tem um arquivo que você pode fal tem instruções pro Cop de como ele vai fazer, quais são os quais são os métodos.  
**Luiz Morais:** sabe se já gasta da nossa nossos pensar o melhor,  
**Gustavo Akira Uekita:** Não, isso é da ele gasta do token da organização.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Melhor  
**Gustavo Akira Uekita:** Esse foi o comércio com Manuel é dos tokens da organização, então menos mal. Eh,  
**Luiz Morais:** ótimo.  
**Gustavo Akira Uekita:** e o copilot normal, como a gente tá usando agora, ele gasta do nosso, tá?  
   
 

### 00:20:30

   
**Gustavo Akira Uekita:** De quem abre o P. Eh, do jeito que ele me explicou, aparentemente o gasta da organização. Ah, e também a gente tá tendo um problema em documentoscopia manager, que é assim, teve um cara que teve um cara que aparentemente chegou no Serasa lá  
**Luiz Morais:** Ка  
**Gustavo Akira Uekita:** 15.965 documentos com mage pro meu car. Eh, 15.965 documentos curtiras méd já é muita coisa.  
**Luiz Morais:** Você é um clone do Aurélio  
**Gustavo Akira Uekita:** Eh, e é maluquí já 15.000 é muita coisa.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** É quase 16.000, na verdade. Mas assim, eu já eu analisei dentro de casa, né? Eu falei assim: "Ah, é rapidinho para eu ver". Não tem esse registro aqui. Tem seis. Já é estranho que o cara tem seis documentos copiam deix na mesma hora.  
**Luiz Morais:** É na mesma hora. Então é um bote, né? Não pode ser,  
**Gustavo Akira Uekita:** Eu eu tô eu falei paraa Bruna verificar  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** qual o time de Alcot para ver se tem alguma alguma coisa lá ou simplesmente Seraz metendo no golpe em nós.  
   
 

### 00:21:41

   
**Gustavo Akira Uekita:** Eu não duvido.  
**Luiz Morais:** Aí chegou no no  
**Gustavo Akira Uekita:** O histórico do Serasa não é muito bom,  
**Luiz Morais:** picada.  
**Gustavo Akira Uekita:** mas assim é só pra gente ter a gente ter ciência que tá tendo esse problema, né? Esse é do time de components, mas é bom a gente ficar sabendo caso venha alguma coisa nesse sentido pra gente, que a gente saiba o que tá acontecendo e simplesmente não cai que nem paraquedas com a gente.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** E em relação a em relação a único, tá tudo bem, gente. Então, graças a Deus estamos tudo bem. Que os é só é só a gente ficar de olho também enquanto não termina o a cota para a gente não passar do 7.000.  
**Luiz Morais:** Essa decota, acho que já vale um card pra gente ver aquela questão do orquestrador que a gente tinha  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** colocado. Agora vamos pensar.  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** a gente tinha colocado quando chama o provider para captura e paraa análise. Aquela transaction, ela não vem na análise, não é? Ela tá em qual caminho?  
**Gustavo Akira Uekita:** Ela tá em captura. Ela tá no final de captura.  
   
 

### 00:22:47

   
**Luiz Morais:** Mas porque não apareceu? Ela não é chamada quando chama prová de captura ou ela é é ela é assíncrona?  
**Gustavo Akira Uekita:** Eu acho que a gente esqueceu  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** de colocar no provider de captura da do Teraz IDF.  
**Luiz Morais:** Ah, então é isso, cara. Deve estar no outro lá.  
**Gustavo Akira Uekita:** É, deve tá na na Laum, eu acho.  
**Luiz Morais:** Mas deveria estar num ponto em que chama qualquer provider.  
**Gustavo Akira Uekita:** Então,  
**Luiz Morais:** Todos os providers passam. Aí vale a gente dar abrir  
**Gustavo Akira Uekita:** uma analisada nisso, né? gente fazer esse refactoring depois de colocar em todos os provers,  
**Luiz Morais:** um  
**Gustavo Akira Uekita:** a gente só tem que fazer de um jeito que chegue no chegue nesse ponto com o o provider. Aí a gente faz o vendor e a partir daquele provider e manda.  
**Luiz Morais:** nós precisamos nós precisamos achar um ponto que quando chama, por exemplo,  
**Gustavo Akira Uekita:** Ma  
**Luiz Morais:** serasa client, caf client, é qualquer esteja dentro para que a gente não tem que ficar replicando em vários  
**Gustavo Akira Uekita:** é só se a gente fizer, sei lá,  
**Luiz Morais:** lugares.  
**Gustavo Akira Uekita:** numa interface, na interface de Provoider, porque no client em si, o client em si é só chamado pelo provider específico.  
   
 

### 00:23:57

   
**Luiz Morais:** Ele já tá no finish captando chama o problema.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** O transaction vocês lembram assim, não é nesse fluxo, ele é assim.  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Chama o fim de CP, ele vai lá chama outra coisa e chama esse  
**Gustavo Akira Uekita:** não, não. Finish capture ele, o transaction acontece antes.  
**Luiz Morais:** lá  
**Gustavo Akira Uekita:** O transactions ele acontece durante na verdade o finish capture. Então, finish capture chama transactions. Na verdade, ele chama o provedor, que chama o transac, que chama o client que chama o transaction, né?  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** Então, a gente pode verificar isso depois. A gente coloca o card e a gente faz uma análise em cima.  
**Luiz Morais:** Qualquer coisa você pode colocar na própria interface alguma coisa lá, um test, alguma coisa assim para garantir que qualquer interface que implemente  
**Gustavo Akira Uekita:** Tenha  
**Luiz Morais:** futuramente o a classe do a interface dos providers já por osmose  
**Gustavo Akira Uekita:** já faça essa esses esse problema.  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** Faz sentido. Beleza. Eu acho que é isso, pessoal. Mais alguma coisa? Beleza? Então  
**Luiz Morais:** Sexta. Só isso.  
**Gustavo Akira Uekita:** pessoal,  
**Luiz Morais:** Que a sexta seja tranquila. Não tem mais.  
**Gustavo Akira Uekita:** um bom almoço.  
**Erika Miwa Takahama:** Valeu, pessoal.  
**Gustavo Akira Uekita:** Valeu, um bom almoço, um bom trabalho. Vou  
   
 

### A transcrição foi encerrada após 00:25:29

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr