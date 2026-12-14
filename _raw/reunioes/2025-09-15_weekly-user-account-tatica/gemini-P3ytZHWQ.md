# ð Anotações  

 15 de set. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [~~Guilherme Zangali~~](mailto:guilherme.zangali@creditas.com.br) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA5MTVUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.ovjqtm1b7o1d) 

  

### Resumo

Eduardo Costa e Aurelio Saraiva discutiram a divisão de tempo de Eduardo no projeto e as expectativas de produtividade a longo prazo, com Rudolfo Borges Oliveira apresentando a documentação e uma estratégia de migração para o LOA Service, embora a limitação do *toolkit* em trabalhar com múltiplas versões tenha sido um desafio levantado por Aurelio e Eduardo. Pedro Correia e Aurelio ressaltaram a importância de mapear todos os serviços, suas dependências e a ingestão de dados, que é um grande bloqueio, com Rudolfo se comprometendo a incluir esses pontos. As decisões incluem focar na criação de uma matriz de serviços com detalhes de alto nível e buscar soluções para a ingestão de dados, como a criação de *views*, para evitar bloqueios.

### Detalhes

  - **Alinhamento do Projeto e Estratégia de Atuação** Eduardo Costa discutiu com Aurelio Saraiva sua participação no projeto, buscando dividir o tempo entre sua função atual em plataforma e o novo desafio, para não sair do contexto atual. Eles concordaram que a divisão de tempo é mais sensata para atuar no time e permitir que Eduardo explore novas frentes ([00:00:00](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.dlkounxiiir2)). Aurelio também mencionou que a equipe de produto e engenharia não será magicamente mais produtiva, mas sim a longo prazo, à medida que outras iniciativas forem implementadas ([00:01:21](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.aipxcgbs5bu1)).
  - **Expectativas e Resultados do Projeto** Eduardo Costa expressou sua compreensão de que a ideia do projeto era ter um resultado esperado até o fim do ano, mas Aurelio Saraiva enfatizou que o resultado é difícil de ser tangível, tornando a venda da ideia um desafio. Eles concordaram em reforçar o ponto de que a produtividade virá a médio prazo e que as entregas devem ser compartilhadas trimestralmente para manter a visibilidade, especialmente porque o time atua fora do escopo de negócios ([00:01:21](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.aipxcgbs5bu1)).
  - **Documentação e Estratégia de Migração (LOA Service)** Rudolfo Borges Oliveira apresentou a documentação atualizada para o LOA Service, incluindo pontos de atuação na migração, dados persistidos (apenas CPF), e os *endpoints* que retornam informações ([00:03:48](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.j2f3samfl24d)). Ele propôs uma estratégia de migração para o LOA, que inclui a revisão e remoção de persistência de dados sensíveis, a criação de uma V2 com *feature toggle* desligada, e a validação dos *headers* para garantir o uso correto da V2 ([00:06:02](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.xkxud1a2wuou)). Rudolfo também mencionou um *roadmap* inicial, considerando apenas a sua participação, para estimar o tempo necessário para cada migração, embora reconheça que ele pode precisar de ajustes conforme a equipe cresça ([00:07:32](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.v01it3ttiurx)).
  - **Desafios da Migração e Toolkit** Eduardo Costa levantou a questão da necessidade de migrar a base histórica para a V2 primeiro. Rudolfo Borges Oliveira sugeriu uma abordagem em que todos os serviços migram para V1, depois a V2 é implementada com o *toggle* desligado, e, por fim, os dados são migrados para o *person* e o *toggle* é ativado ([00:08:54](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.nz2xa7jti71o)). Aurelio Saraiva expressou preocupação sobre a coordenação das migrações e destacou uma limitação do *toolkit*, que não suporta trabalhar com duas versões (V1 e V2) simultaneamente, necessitando de ajustes ([00:10:09](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.t2dyi5e1d9mh)). Eduardo explicou que existem duas versões do *toolkit*, uma para Spring Boot 3 e outra mais antiga para Spring Boot 2, e que o cliente para *person* é antigo, mas ainda compatível com a versão antiga do *toolkit* ([00:11:22](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.27igvadz8s0a)).
  - **Estratégia para o Toolkit e Migração de Serviços** Aurelio Saraiva pediu para verificar se a versão do *toolkit* para Spring Boot 2 suporta a versão V2 da *person*, sugerindo que talvez seja necessário replicar a configuração da V3 na V2. Eduardo Costa lembrou que a versão antiga da *lib* pode não ter todos os campos novos da V2, mas acredita que é possível atualizar essa *branch* ([00:12:32](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.dij06a77a93q)). Rudolfo Borges Oliveira reconsiderou a estratégia de usar um *feature toggle* devido à limitação do *toolkit*, mas destacou que o LOA Service já usa Spring Boot 3, o que simplifica a situação para este serviço, enquanto outros serviços ainda utilizam versões mais antigas do Spring Boot ([00:13:42](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.6n9elbdim114)).
  - **Priorização da Migração e Mapeamento de Serviços** Pedro Correia buscou entender se a estratégia de migração proposta por Rudolfo se aplicava apenas ao LOA Service ou a todos os serviços. Rudolfo esclareceu que, embora a documentação inicial fosse específica para LOA, o formato seria aplicado a todos os outros serviços, e a intenção era começar por LOA devido ao tempo de discussão já dedicado e à possibilidade de antecipar problemas futuros com a migração de dados ([00:14:54](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.wk5n2dtdv7g7)). Aurelio Saraiva expressou ressalvas em começar pelo LOA, sugerindo a necessidade de mapear todos os outros serviços e suas dependências para criar um mapa de dependências que permita colocar as coisas em produção o mais rápido possível ([00:16:24](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.w9qzffsoq9vp)).
  - **Detalhes do Mapeamento de Serviços** Aurelio Saraiva propôs um nível de detalhe no mapeamento que inclua a tecnologia, se o serviço lida com leitura ou escrita de dados da *person*, e se ele salva dados internamente ([00:19:42](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.gmb22yoryqty)). Ele enfatizou que um nível de detalhe muito baixo, como nomes de classes ou métodos, não é necessário. Pedro Correia adicionou a necessidade de verificar a ingestão de dados nesses serviços, que é um problema significativo e talvez o mais complicado de se resolver ([00:20:43](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.6c1fv4chca66)). Rudolfo Borges Oliveira se comprometeu a incluir esse ponto no checklist, sugerindo que um ticket pode ser aberto para a validação pela equipe responsável ([00:21:42](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.oe7aal9yjbti)).
  - **Consolidação e Próximos Passos** Aurelio Saraiva sugeriu consolidar todas as informações em uma matriz para ter uma visão geral de todos os serviços, eliminando a necessidade de um *roadmap* detalhado nesse momento ([00:21:42](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.oe7aal9yjbti)). Ele destacou que a estratégia de migração será semelhante para todos, focando em detalhes de alto nível como escrita, leitura, uso do *toolkit* e dados sensíveis. Rudolfo Borges Oliveira concordou em remover o *roadmap* e incluir um desenho com as integrações para ajudar a entender as dependências e facilitar a decisão sobre por onde começar ([00:22:50](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.jlons5u1mpo5)).
  - **Refinamento e Ingestão de Dados** Henrique Luiz Sousa questionou se o refinamento agendado ainda fazia sentido ou se era melhor focar no mapeamento e na matriz. Eduardo Costa sugeriu esperar a visão completa dos componentes antes de prosseguir com o refinamento. Rudolfo Borges Oliveira informou que trabalharia no mapeamento e no desenho das integrações e que também conversaria com a Dani sobre as migrações, para que ela não priorize nada de *backoffice* por enquanto ([00:23:46](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.ff4k6fuy6f92)). Aurelio Saraiva destacou a ingestão de dados como um grande bloqueio e está conversando com a Dani para analisar a possibilidade de manter a ingestão do banco de dados, removendo apenas a tabela de dados sensíveis e criando uma *view* automática no processo de dados que consulte os dados da *person* ([00:25:10](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.idox07kr37nt)).
  - **Solução para Ingestão de Dados** Aurelio Saraiva explicou que a ideia de criar uma *view* com o mesmo esquema, nome de tabela e estrutura de dados evitará que o time de analítica precise substituir o local de consulta, acelerando o processo. Pedro Correia sugeriu que a equipe se envolva para entender por que essas injeções existem e para que são utilizadas, a fim de evitar soluções paliativas ([00:27:35](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.jyexnbde5rij)). Aurelio esclareceu que nem a equipe de dados sabe onde as informações são usadas, e a única forma de descobrir é desligar a ingestão e esperar as reclamações, mas isso causa efeitos colaterais desconhecidos ([00:28:45](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.yw6y1b4njmsj)). Ele reforçou que a criação da *view* é uma estratégia para delegar a responsabilidade ao time de dados e evitar bloqueios na engenharia ([00:29:50](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.52wv3jqfylld)).
  - **Complexidade da Migração de Dados** Rudolfo Borges Oliveira pontuou que alguns serviços misturam dados sensíveis com dados do domínio, o que inviabilizaria o uso de uma *view* simples ([00:29:50](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.52wv3jqfylld)). Eduardo Costa adicionou a importância de mapear eventos emitidos pelo Kafka que possam conter dados sensíveis, mesmo que não impeçam a migração, é bom ter essa informação registrada. Ele também ressaltou que a solução para a ingestão de dados sensíveis precisa ser mais estruturada e não caso a caso, pois muitas equipes na Creditas acessam réplicas de bancos de dados para análises de negócio. Aurelio Saraiva reiterou que a equipe precisa encontrar soluções para a ingestão de dados, pois não pode ficar bloqueada pela equipe de dados ([00:31:06](https://docs.google.com/document/d/1pE3pd11SOwbtx6Bb5joG3CI5xWl45NvetFLP3ytZHWQ/edit?ouid=108913238464406425154#heading=h.t9ltu54u1z3m)).

### Próximas etapas sugeridas

  - Eduardo Costa conversará com Maçã para entender como poderá ajudar no assunto da plataforma, buscando dividir o tempo entre as atividades atuais e as novas.
  - Aurelio Saraiva conversará melhor com Pedro Correia sobre o processo da migração para decidir os próximos passos.
  - Rudolfo Borges Oliveira obterá informações sobre a quantidade de registros, adaptará o formato de documentação para todos os serviços, e adicionará ao checklist a validação de réplica/ingestão de dados em outros serviços.
  - Aurelio Saraiva verificará se a versão do Spring Boot 2 do toolkit suporta a versão V2.
  - Rudolfo Borges Oliveira analisará a estratégia de usar uma feature toggle para a migração, considerando a limitação do toolkit, e criará um desenho das integrações dos serviços.
  - Rudolfo Borges Oliveira trabalhará hoje para adaptar os serviços ao novo modelo e adicionar as informações que Pedro Correia comentou, finalizando o desenho e as informações de todos os serviços amanhã.
  - Rudolfo Borges Oliveira conversará com Dani mais tarde para discutir a priorização das migrações, incluindo backoffice no backlog.
  - Aurelio Saraiva discutirá com Dani e o time de dados a possibilidade de continuar a ingestão do banco de dados, removendo a tabela de PII e criando uma view dinâmica para consultar dados de person, replicando a estrutura da tabela original para evitar quebras.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=HPbUf8bT4_hzRXPSl_QtDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 15 de set. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Eduardo Costa:** E aí tudo bem?  
**Aurelio Saraiva:** Beleza. Угуm.  
**Eduardo Costa:** Tava falando com o Maçã sobre aquele assunto lá para depois a gente entender melhor como eu vou atuar como eu posso ajudar, mas que tipo eu não queria voltar de fato sair do contexto atual de plataforma. Então, talvez, tipo, dividir o tempo entre os dois, alguma coisa nesse sentido.  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Mas talvez eu vou conversar com ele depois do depois do almoço para que ele disse que precisava de algumas coisas já.  
**Aurelio Saraiva:** Não, legal. Bom, não, eu acho que faz sentido mesmo você não sair de lá, tá? É, divid acho que é mais para atuar no time, né? e carta branca para você ir abrir em per, né? Mata mais coisa.  
**Eduardo Costa:** Sim. Você conseguiu conversar com ele ou não?  
**Aurelio Saraiva:** Cara, eu falei com ele sobre aquele ponto lá que a gente conversou, né? Eh, segundo ele, ele ele entende que é isso mesmo que a gente comentou, cara. Não vai ter, cara, não, assim, a gente não vai fazer um negócio que na entrega o time de produto, o time de engenharia vai ficar mais produtivo, né?  
   
 

### 00:01:21

   
**Aurelio Saraiva:** Porque a gente tirou o da temp ou ou o time, por exemplo, vai conseguir mudar o fluxo da experiência mais fácil porque agora não tem document dentro do do negócio. Um exemplo, né? E para tá bem claro esse esse ponto aí, né? Aí eu aí eu comentei com a gente só precisa, um documento não tá tão claro desse forma, a gente precisa alinhar bem a comunicação, porque pra gente não passar a impressão de que eh as coisas vão magicamente acontecer, né? É tipo, vai ficar mais produtivo, vai no médio algum prazo, na medida que a gente for fazendo outras coisas, né?  
**Eduardo Costa:** Boa. É, talvez eu possa ter entendido errado também, porque é que eu entendi que a ideia é que esse time fosse só até o fim do ano e já fosse esperado um resultado, né?  
**Aurelio Saraiva:** Não, mas eu acho que é bom a gente reforçar esse ponto. É bem criticado.  
**Eduardo Costa:** Eh, mas eu acho é porque assim, é difícil você pegar eh uma ideia de um time assim e falar assim: "Eu quero um ano", né? Ninguém vai comprar isso. Acho que é muito mais fácil você formar e entregando o resultado, tipo quarter a quarter e e atualizando, né?  
   
 

### 00:02:34

   
**Eduardo Costa:** Eh, sim, que é algo problema parecido com o home lá, né?  
**Aurelio Saraiva:** Eh, sorte. Só porque o resultado é bem difícil também de ser tangível, né, pro pr negócio, né? Então é é um trabalho um pouco ingrato aí de vender esse tipo de coisa.  
**Eduardo Costa:** que o pessoal tinha esse receio de eh do time ser descontinuado, ter que ficar quarter a quarter compartilhando.  
**Aurelio Saraiva:** Угуm.  
**Eduardo Costa:** Mas mas assim, mesmo que as entregas sejam de plataforma, engenharia, acho que o importante é isso, né? Tipo, definir o objetivo no quarto, ter entregas e aí, tipo, compartilhado, tipo, ah, esse time fez essa melhoria agora, está mais próximo, sei lá, a estratégia da da de engenharia da Creditas. E o próximo passo é esse, porque o pessoal fica muito na dúvida, né? Porque, tipo, é fora de negócio, tipo, eu fala: "Putz, que que o pessoal tá fazendo? Não tem muita visibilidade, entendeu?  
**Pedro Correia:** Ja.  
**Aurelio Saraiva:** Eh, entendo. É, vou vamos conversar com ele melhor depois ver o que que a gente faz.  
**Rudolfo Borges Oliveira:** Bom dia, pessoal.  
**Aurelio Saraiva:** E aí, bom dia, Так.  
   
 

### 00:03:48

   
**Eduardo Costa:** Bom dia,  
**Pedro Correia:** Eh, pessoal, vamos começar. Eh, Rudolf, eu teoria a gente já teve essa conversa, né, na verdade na sexta, né, mas só para gente alinhar de como que a gente andou de lá para cá ou talvez a gente não conseguiu andar muito, mas  
**Rudolfo Borges Oliveira:** Опа.  
**Pedro Correia:** gostei de pensar um pouquinho mais sobre isso.  
**Rudolfo Borges Oliveira:** Então, na sexta tinha comentado sobre a DOC, né, que tinha tava faltando eh documentar ali os pontos de que a gente iria atuar ali na migração. Eh, a gente tinha bastante coisa, na verdade, lá no Confluence, mas aí eu acabei adaptando ali ao formato que o que o Aurélio tinha compartilhado. Ah, deixa eu até compartilhar com vocês aqui que aí fica mais fácil pra gente conversar. Então, coloquei ali no formato que eu já tinha comentado aqui. Tem todos os pontos ali de lua, né, do onde tem integração com person, eh, versões, coton, etc. E os dados que são persistidos, né, no LOA só tem o CPF. eh a tabela, né, que a gente tinha comentado, tabela que a gente persiste lá, o document, eh os pontos ali onde acaba retornando informações de os end points, né, mas não retorna nem informação pii só ids, etc.  
   
 

### 00:06:02

   
**Rudolfo Borges Oliveira:** Mas acabei colocando aqui também na doc. Ah, e aí eu criei aqui nesse item oito um que eu pensei aqui em uma estratégia de migração ali para pra lua pra gente discutir, né? Acho que era mais pro refinamento. Até comecei a criar as tes lá no no board com base nesse checklist que eu tinha criado aqui. Mas assim, nada fechado. Eu até comecei a criar, mas eu parei porque tem noamento, talvez a gente escuta alguma coisa diferente disso. Então eu deixei aqui pra gente voltar ali talvez na discussão, mas a migração ali do t\*\*, eh, revisar pontos onde o main documentado dentro de LOA, remover persistência, fazer o c total dos dados, né, com com person ali que vem de onbard. Aí eu tinha colocado aqui eh que caramba, tinha colocado aqui estratégia a gente usar uma toggle, né, uma feature toggle para poder fazer a implementação da V2, mas não ligar, deixar desligada porque a gente precisa integrar todo mundo,  
**Pedro Correia:** Так.  
**Rudolfo Borges Oliveira:** né, de de fins e collection. Então, implementação da da B2, validação dos dos headers lá que tem que existir ali para garantir o perfeito uso da da V2, né, de person todos os serviços de FOPS Collection, ligar a a Togon, né?  
   
 

### 00:07:32

   
**Rudolfo Borges Oliveira:** E aí eu comecei a criar aqui um roadmap, mas assim esse roadmap foi mais pra gente ter uma noção, porque aí eu não sei quando vai, quando as pessoas vão chegar, então coloquei, considerei só eu aqui na verdade nesse roadmap, mas era só pra gente ter uma noção ali de tempo que a gente levaria para cada migração, né? Então, pensei nesse formato, acho que tá bem dentro ali do que eu tinha comentado.  
**Aurelio Saraiva:** Угу.  
**Rudolfo Borges Oliveira:** Pendências que eu tenho aqui, ah, é o item sete, que são os dados ali de que eu tinha comentado sobre eh na verdade item seis, eh, sobre quantidade de registro, etc., né? Eu até tentei ali com paz obter essa informação, mas eu não consegui na sexta. Vou tentar obter essa informação hoje, mas acho que todo o resto tá aqui. E aí nós temos aqui já os os outros serviços, né, com as mesmas informações, só não tá no mesmo formato que aí eu vou voltar aqui para ir adaptando todos eles, deixar ali no mesmo formato que eu deixei de de  
**Eduardo Costa:** Boa. E e e para todas essas migrações, na hora de uma dúvida, para fazer a migração desses serviços, a gente teria que fazer o aquele trabalho de da base histórica para disponibilizar na V2 primeiro.  
   
 

### 00:08:54

   
**Eduardo Costa:** M.  
**Rudolfo Borges Oliveira:** Não, aí seria só loa, né? A gente pegaria base de LOA, mas eu acho que isso seria a última etapa. Não sei, talvez Sorelio concorda, mas assim, eu tava pensando ali, acho que a gente teria que fazer migração de todo mundo para V1, garantir que tá todo mundo migrado para V1 com 5 anos dados certinho com a V1, fazer a implementação V2 com toggle desligado, né? Porque daí quando a gente migrar depois a gente só liga a togle e acho que no final a gente faz migração dos dados paraa Personal e liga todo mundo. Eu tinha pensado aí seria um um planejamento mais amplo, né, com todos os serviços. Eu tinha, não sei se se a ideia realmente é essa, mas eu tinha pensado dessa forma.  
**Eduardo Costa:** É, acho que o re se alguém ah, uma desde que a gente consulte por versão, né, não teria problema fazer dessa forma.  
**Rudolfo Borges Oliveira:** Exato. É, a V1 vai funcionar da forma como tá, consultando por versão. Ah, quem não consulta por versão já tá já tá consultando a última versão de V1. a gente não muda. O que a gente faria, na verdade, é garantir que tá todo mundo usando to kit, garantir que tá todo mundo sincando os dados com personar v2 com tog desligado.  
   
 

### 00:10:09

   
**Rudolfo Borges Oliveira:** Depois que a gente implementar todo mundo, a gente eh faz a migração dos dados e sai ligando os toggles ali para poder garantir que tá todo mundo usando agora V2 e aí depois sai removendo ali implementações de de V1, né? Até coloquei também no checklist esse item depois sair removendo ali os essas implementações que não faz mais sentido. Faz sentido, seu Aurélio?  
**Aurelio Saraiva:** Eh, sim, sim. Eu tô pensando aqui na eh como que a gente coordenaria todos esses revistas aí na migração, né? não é um negócio que dá para fazer de uma forma tão simples assim. O uma limitação que a gente vai ter aí, tá? Eh, que a gente vai precisar ver é o tokit, tá? O toit hoje ele não ele não suporta trabalha com duas versores ao mesmo tempo, tá? Ou você trabalha ou o projeto trabalha com V1 ou trabalha com V2, né? Então assim, eh, o Rollout é um acaba sendo numa propriedade no propriedades lá do do springbot, né? Só para saber assim, né?  
**Rudolfo Borges Oliveira:** Hum, entendi.  
**Aurelio Saraiva:** Tem que pensar nessa como que vai receber esse aí depois.  
   
 

### 00:11:22

   
**Aurelio Saraiva:** Mas é ajuste simples, né? Só para saber.  
**Rudolfo Borges Oliveira:** A  
**Eduardo Costa:** É, ainda sobre o Tool Kit, eh, hoje tem duas versões do Toit. tem a versão que é a principal e ela tem novas atualizações, ela suporta projetos que usam Spring Boot 3. A versão antiga que não tem mais atualização e ela tá bem defasada, ela funciona com Spring Boot 2. Só  
**Aurelio Saraiva:** M.  
**Eduardo Costa:** que assim, eh, o client para person ele é bem antigo, então ele existe na versão da Ribe que suporta Spring Boot 2. É, então mesmo que tem algum projeto desse que não tá no Spring Boot novo, que é a versão 3, ainda dá para usar a versão antiga ali do Microservice do Kit. Lá em alto mesmo tem vários projetos que usam para se integrar em em person.  
**Rudolfo Borges Oliveira:** Certo. Так.  
**Eduardo Costa:** Eh, mas esse ponto de atenção também que eh acho que não vai ser um problema porque os clientes são antigos. Agora, por exemplo, tem um monte de clientes de plataforma que só tem na versão nova do da LIP. Aí teria que atualizar o Spring Boot 3, mas acho que não vai ser o caso agora, porque se precisasse aí seria um trabalhão.  
**Apresentação de Rudolfo Borges Oliveira:** Ora  
**Aurelio Saraiva:** Tá.  
   
 

### 00:12:32

   
**Aurelio Saraiva:** Eh, mas a e a gente tem que dar uma checada no toquit se a versão do do Spring Boot 2 ou do eh ele suporta a pressão V2, tá?  
**Rudolfo Borges Oliveira:** Exato.  
**Aurelio Saraiva:** Eh, não como eh por causa da configuração, tá?  
**Eduardo Costa:** Hum.  
**Aurelio Saraiva:** Porque eh a nova versão do kit, ele tem uma configuração lá que você especifica qual a versão da person que você quer usar, né, direto no kit. E, e eu acho que foi feito só na versão três, tá? Isso não foi feito na versão dois, talvez tenha que replicar esse comportamento lá, né? Em termos de de response é igual na V1 e V2, né? Então, eh, é só pegar os DTO, copiar de uma versão para outra, tá tudo bem. Eh, o que a gente não faria é só, talvez não vale a pena, talvez inicialmente é replicar todos os métodos, né, às vezes que tem, né, se a gente não for usar tudo, né?  
**Rudolfo Borges Oliveira:** Tá.  
**Eduardo Costa:** É bem lembrado, tem até alguns campos novos, por exemplo, alguns novos que foram inseridos, talvez eles não foram replicados nessa versão antiga da Liby, né?  
**Rudolfo Borges Oliveira:** E aí tem um ponto  
   
 

### 00:13:42

   
**Eduardo Costa:** Eh, mas eu acho que dá para atualizar, viu? Tem a branch, ela é a principal, mas tem uma segunda branch lá que o nome acho que é master e Spring Boot 2.7 que dá para abrir por requests e aí dá para subir versão nela também.  
**Aurelio Saraiva:** Угу.  
**Rudolfo Borges Oliveira:** É, talvez faça mais sentido do que ter que atualizar o spring em todas elas, né? É, loa é o spring 3, então acho que loa tá tranquilo. 3 327, mas eu tenho certeza aqui que acho que tem umas ess 2.7, eu vi algumas que estão na versão antiga. E tem o service que é é Ruby, né? Acho que esse aqui talvez seja o mais crítico de todos.  
**Eduardo Costa:** É, aí a implementação é não tem libão, é na mão mesmo.  
**Rudolfo Borges Oliveira:** Exato. E eu vou pensar então nesse ponto aqui que eu tinha colocado aqui no checklist como usar uma feature tugle. Talvez não faça sentido mediante essa limitação ali do toit. Ou talvez eu faça encontre alguma solução, porque daí fica melhor se a gente conseguir usar um toggle que só liga o toggle para todo mundo e tá todo mundo usando a V2 ali. Tem que fazer deploy, né?  
   
 

### 00:14:54

   
**Pedro Correia:** Mas aí só para entender uma coisa, todas essas esses oito itens que você comentou nessa L service, eles referem-se apenas para L service ou eles vão ser reaproveitados?  
**Rudolfo Borges Oliveira:** Mas eu vou pensar direitinho então sobre isso aí, até para entender mais ali.  
**Aurelio Saraiva:** M.  
**Pedro Correia:** Pelo que entes são reaproveitados. Hum. É, aí são tem oito itens estratégia de migração, mas  
**Rudolfo Borges Oliveira:** Esses aqui aqui, aqui é só de lua. Aqui, na verdade, é toda doc, né, do que contempla a LOA, eh, os dados que são armazenados, dados PII, no caso de Lua só PF, as tabelas que são armazenadas. Ah, e aqui são os pontos de estratégia aqui para migração de loura.  
**Pedro Correia:** perfeito.  
**Rudolfo Borges Oliveira:** E aí eu vou aplicar, a gente já tem aqui estudo sobre todas as outras, né, tabelas, eh, points, etc. Eu vou aplicar só esse mesmo formato para todos os outros.  
**Pedro Correia:** E a gente vai começar por longo.  
**Rudolfo Borges Oliveira:** É, deve passar por Exato.  
**Pedro Correia:** A gente vai começar por longo. Por quê? Porque ele é mais fácil ou porque ele tem mais impacto?  
**Rudolfo Borges Oliveira:** Eu acho que a gente já tem, eu tinha pensado Luan, porque a gente já esteve muito próximo do tempo todo, discussões o tempo todo e a gente acaba também já antecipando qualquer tipo de problema com relação aos dados que nós vamos migrar no futuro, né, que já que a gente vai usar a base de LOA como migração para V2, então se a gente já migrar ali a gente de repente antecipa algum problema que possa vir no  
   
 

### 00:16:24

   
**Rudolfo Borges Oliveira:** futuro, deixar a lua pro final tenha um risco ali de encontrar algum detalhe, algum alguma coisa que possa travar o processo. Não pensei em por isso, mas poderia ser qualquer Ja.  
**Pedro Correia:** Tranquilo.  
**Eduardo Costa:** No caso de Luan, por exemplo,  
**Aurelio Saraiva:** É, eu confesso que eu eu não tô eh confiante de começar por low, né? Eh, eu acho que a gente tem que terminar o mapeamento desses outros serviços aí, né? talvez colocar isso na um mapa de dependência, onde que essas aplicações se comunicando uma com a outra aí depende verso pra gente indo talvez pela eh pelo caminho, né, que que permita a gente colocar coisas em produção, né, é o mais rápido possível, né, e talvez e assim, muito provavelmente a gente não vai conseguir terminar um serviço de uma vez só, sabe? A gente vai ter que fazer alguma coisa de serviço, pular pro outro, pular pro outro, pular pro outro. Beleza, finalizei tudo. Talvez agora eu volto pro primeiro novamente. Vou lá, faço mudança, volto, volto, volto, né? Não é uma, não é uma estrutura linear aí, né, de serviço, né, e sim de atividades, né?  
   
 

### 00:17:32

   
**Pedro Correia:** Pô, mas aí o overhead vai ser enorme, não morada.  
**Aurelio Saraiva:** É que não não tem muita só uma alternativa P, porque assim eu ter que mexer, tem vários serviços que estão compartilhados, né? Então assim, eu vou ter que ir adaptando coisinhas ali, por exemplo, eu não posso pegar ir ali, começar por long service e migrar os dados, né, para ver V2, né, e os outros serviços tá usando V1, sabe?  
**Rudolfo Borges Oliveira:** Ah, eu não tinha pensado em migrar nãora, eu tinha pensado em subir em produção tudo que é toda a estrutura de LAN.  
**Aurelio Saraiva:** M. Угуm.  
**Rudolfo Borges Oliveira:** E aí, como eu tinha pensado aqui no togle, já deixar deixaria implementação V2 pronta. Aí teria que repensar talvez esse ponto aqui por conta da limitação do teu kit, mas ficaria funcionando ali na V1, todo mundo na V1 com a diferença que estaria usando todo, não estaria persistindo mais nada no banco, né? Toda informação PI não estaria mais sendo persistida e toda a busca por dados estaria sendo realizada em person. E aí depois no final, depois que a gente migrasse os dados de LOA, que aí faria ligaria esse esses componentes, né?  
   
 

### 00:18:38

   
**Rudolfo Borges Oliveira:** E aí ol ainda usando aquela estratégia da Togle, aí não sei se seria possível por conta da limitação do do teu kit, mas talvez fazer um um deploy mesmo, não teria como escapar disso, infelizmente. Mas assim, eu eu acho que faz sentido, porque, por exemplo, inice chama loa e collection também usa loa. Então, talvez faça, talvez dê pra gente repensar aqui na estratégia, talvez começar por collection.  
**Aurelio Saraiva:** tem tudo, mas ali e volta aqueles dados ali que tava Tem uma tabela de dados enorme. Cadê? Débito.  
**Rudolfo Borges Oliveira:** Oi. Acho que foi serv.  
**Aurelio Saraiva:** Aquela tabela débito. Vem da onde? Tem de service? Não vem.  
**Rudolfo Borges Oliveira:** Acho que voice também tem aqui.  
**Aurelio Saraiva:** Tem que ver. Tá.  
**Rudolfo Borges Oliveira:** Aqui tem full name, tem e-mail, tem. Acho que em voice service tem bastante informação. PII collection não tem nada. sendo persistido.  
**Aurelio Saraiva:** Uhum.  
**Rudolfo Borges Oliveira:** O voice eu não lembro. Aí tem que dar uma revisada aqui cada um deles.  
   
 

### 00:19:42

   
**Aurelio Saraiva:** Tá, a gente tem que ver eh não, pelo menos o básico assim, o que  
**Rudolfo Borges Oliveira:** Mas assim, eu sei que em voice e e e collection tem dependência de lembro.  
**Pedro Correia:** Aurélio, mas o teu objetivo é que a gente faça uma um discover para cada um desses serviços antes de começar.  
**Aurelio Saraiva:** o ponto que o que o Rodolfo fez no começo de Long Service ali é o suficiente assim, a gente replica isso aí para todos os serviços, sabe?  
**Rudolfo Borges Oliveira:** Acho que a gente já tem aqui, na verdade. Só vou colocar nesse isso.  
**Aurelio Saraiva:** É, é basicamente isso aí, tá? A gente precisa saber tecnologia, precisa saber se se o serviço tá lidando com leitura ou escrita de berson, né?  
**Rudolfo Borges Oliveira:** Exato.  
**Aurelio Saraiva:** Se ele tem dados salvos e isso para cada serviço, a gente tem que ter isso, né? Eh, se ele salva a person internamente, se ele tem uma versão de person salvo, né?  
**Pedro Correia:** Так.  
**Rudolfo Borges Oliveira:** Perfeito.  
**Aurelio Saraiva:** Por quê, né? Eh, porque se a gente faz uma mudança em um serviço e aí às vezes ele tá ele tá conectado com outro serviço que você tem uma conexão em si, né? A gente pode quebrar o a as integrações, sabe?  
   
 

### 00:20:43

   
**Aurelio Saraiva:** Porque a gente não tá tendo uma visão muito fragmentada de um uma um único serviço, né?  
**Pedro Correia:** É, não, eu eu concordo com contigo. Acho que o meu ponto era só pra gente ver até que nível de deterioramento a gente ia ter.  
**Aurelio Saraiva:** É, ou seja, o o que eu acho que não vale a pena o nível de detalhamento é a gente entrar no detalhe, por exemplo, ah, qual que é o nome da classe, qual que é o nome do método,  
**Pedro Correia:** Eh, e daí outra coisa,  
**Aurelio Saraiva:** qual que é a linha onde tá sendo chamado isso aí o próprio eh o C se vira depois aí para resolver, tá? Então isso nível de detalhe a gente não precisa eh entrar, tá?  
**Rudolfo Borges Oliveira:** Perfeito.  
**Aurelio Saraiva:** É muito é muito baixo, né?  
**Pedro Correia:** é Rodolfo, a gente sabe se a gente tem alguma réplica em algum desses eh réplica não, em ingestão de dados em algum desses serviços. que esse daí acho que é um dos maiores problemas que a gente tem ainda acredito.  
**Rudolfo Borges Oliveira:** Persistência de dados Ai tá  
**Pedro Correia:** Eh, caramba, acabei de usar a palavra. Eh, eh, injeção.  
**Aurelio Saraiva:** É replica, é replicação.  
**Henrique Luiz Sousa:** É gestão para plataforma de dados.  
   
 

### 00:21:42

   
**Pedro Correia:** ou conhecido como penduricário.  
**Eduardo Costa:** É, imagina que o time de dados acessa uma réplica de desse dessas bases para criar uma visão analítica de negócio e vai deixar de ter esses dados, né? Aí eles teriam que eles vão conseguir acessar os dados de plataforma person porque eles já fazem isso. Mas teria que mapear isso porque mudaria também.  
**Henrique Luiz Sousa:** Ne.  
**Rudolfo Borges Oliveira:** Esse ponto não, não olhei não, Pedro.  
**Eduardo Costa:** Eu não.  
**Rudolfo Borges Oliveira:** Posso colocar aqui já f da isfeito joia.  
**Pedro Correia:** Eu acho que esse daí é um dos mais chatinhos. Você não precisa fazer e também você não precisa fazer isso, tá? Você pode abrir um ticket para eles fazer fazerem essa validação.  
**Rudolfo Borges Oliveira:** Talvez até colocar aqui também no checklist esse esse item aind aí.  
**Pedro Correia:** Uhum.  
**Aurelio Saraiva:** É.  
**Pedro Correia:** Tá boa.  
**Aurelio Saraiva:** E aí é, e aí eu acho que a gente pode consolidar tudo isso aí numa eh, numa matriz, tá?  
**Pedro Correia:** Что?  
**Aurelio Saraiva:** Eh, só para ter a visão de todos esses serviços aí de uma vez só, né? Pra gente entrar em cada um e acabar se perdendo. Eh, eu acho que o roadmap não precisa, tá? Rodolfo não precisa.  
   
 

### 00:22:50

   
**Rudolfo Borges Oliveira:** Não precisa.  
**Aurelio Saraiva:** Não precisa de avançar.  
**Rudolfo Borges Oliveira:** Tá, isso já é tá.  
**Aurelio Saraiva:** Não, não agora, tá? Eh, a parte de estratégia ali, ela vai ser meio que igual para todo mundo, então não precisa entrar no detalhe agora, tá? Eu acho que assim entra só nesses detalhes mais mais alto nível, sabe?  
**Pedro Correia:** Да.  
**Aurelio Saraiva:** Cara, tem escrita, não tem leitura, é tu kit, é e tem dados pi, né, essas coisas assim. a estrutura, a gente consegue traçar uma uma estratégia. Ah, beleza. É melhor começar por aqui, depois por aqui, depois a gente vai para lá, sei lá, começar esse caminho.  
**Rudolfo Borges Oliveira:** Tá perfeito. Eu vou tirar então esse roadmap e eu acho que faz sentido eh colocar aqui.  
**Pedro Correia:** Esse deixa com o Henrique.  
**Aurelio Saraiva:** Hã?  
**Pedro Correia:** Sì.  
**Rudolfo Borges Oliveira:** Tá perfeito. E aí eu pensei em agora colocar aqui nessa página uma, sei lá, um desenho com as integrações, porque acho que vai ajudar a gente a entender ali quem depende de quem, né?  
**Aurelio Saraiva:** Угуm.  
**Pedro Correia:** Eu acho que isso  
**Rudolfo Borges Oliveira:** Talvez.  
   
 

### 00:23:46

   
**Rudolfo Borges Oliveira:** facilitar até o o a validação por onde começar ou qual o próximo passo seguir. Vou fazer isso também. desenho ali com todas as integrações.  
**Henrique Luiz Sousa:** Eh, pensando em todos os pontos que a gente discutiu aqui, vocês acham que faz sentido ainda manter o refinamento que a gente tinha puxado para pra próxima hora ou a gente avança um pouco mais aqui nesse no mapeamento  
**Pedro Correia:** ajuda bastante. Ч.  
**Henrique Luiz Sousa:** e na na matriz também antes de de pensar em refinar?  
**Eduardo Costa:** Eu esperaria ter essa visão completa aí dos componentes até para ver se a gente acha alguma coisa fora do comum para fazer essa conversa com eles. A não sei que tem alguma coisa já que a gente queria conversar com eles, não sei, mas senão eu esperaria.  
**Pedro Correia:** essa energia  
**Aurelio Saraiva:** อ  
**Henrique Luiz Sousa:** Boa. Ja.  
**Rudolfo Borges Oliveira:** tá fechado. Aí já vou trabalhar nisso hoje. Já consigo adaptar esses serviços aqui para esse novo modelo ali, adicionar essa informação que o Pedro comentou e aí que talvez amanhã eu já consigo ter o desenho aqui em todos os os serviços também já consigo finalizar tudo aí. Ah, aproveitando conversi com a Dani também cedo, mas tinha conversado com ela na sexta e a gente ia tocar uma uma conversa ali para ver os os próximos passos, né?  
   
 

### 00:25:10

   
**Pedro Correia:** Eu  
**Rudolfo Borges Oliveira:** Considerando ali que estava acabando as tes board. Ela tá querendo trazer algumas coisas de backoffs. Aí talvez faça sentido conversar com ela. Até coloquei para ela ali a estratégia que a gente tinha conversado na sexta de começar a puxar já realmente as migrações.  
**Aurelio Saraiva:** อ  
**Rudolfo Borges Oliveira:** Até para ela talvez não priorizar nada de backofice agora, né? ou talvez priorizar se for o caso, é só para trazer informação para vocês.  
**Pedro Correia:** acho que não. Eu não deixaria de ter essa essa discussão sobre backoffice, mas a gente poderia colocar como no backlog.  
**Rudolfo Borges Oliveira:** Tá perfeito. Beleza. Então eu vou ter conversar com elas, acho que é tarde. Aí já puxo, não é um ano a, mas eu já devo puxar alguma coisinha também. Se tocar algum alguma coisa sobre Black Ops, eu já levo ali pro B.  
**Aurelio Saraiva:** Tá? E aí o eu acho que um outro ponto interessante ali é, por exemplo, esse ponto dos dados aí, tá? No headshift vaza bastante trabalho pra gente. Vai ser um bloque gigantesco, né? E assim, eh, vai ser um bloque gigantesco pra gente fazer bastante coisa, tá?  
   
 

### 00:26:17

   
**Pedro Correia:** É o quê? Desculpa.  
**Aurelio Saraiva:** As coisas do ingestão de dados, né?  
**Pedro Correia:** O quê?  
**Aurelio Saraiva:** o gestão e e aí eu eu tô trocando uma ideia com a com a Dani para ver se ela consegue analisar lá com time de dados, né?  
**Pedro Correia:** Ah, sim, sim.  
**Aurelio Saraiva:** Uma possibilidade que é eh a gente continuar em gestão do banco de dados, né? E aí tentar remover a tabela da ingestão, né? a tabela que tá que temado PA, então ela não seria mais feito gestão dela. E aí no processo de data criar um vivo automaticamente, né? Criar uma tabela dinâmica lá consultando os dados de perso, né? E reproduzindo a mesma estrutura de tabela e de estrutura de dados, né? Que como se fossem gestão, né? Eh, isso permitiria com que a gente descontinuasse essa tabela, né? sem precisar eh assim pedir para todo mundo da analítica substituir a a substituir o local de consulta, né?  
**Pedro Correia:** Eu eu não dá para construir uma view lá, sei lá.  
**Aurelio Saraiva:** É uma tô tentando ver essa possibilidade para ver se se a gente consegue, né?  
   
 

### 00:27:35

   
**Aurelio Saraiva:** Porque se a gente for ter que esperar todo mundo analítico mudar as quedas pra gente fazer a substituição, né? A gente vai ficar bloqueado daqui um ano quase. Então é é essa essa ideia.  
**Pedro Correia:** Daí a gente já sala view.  
**Aurelio Saraiva:** Essa ideia criar uma view é criar uma criar uma view, né?  
**Pedro Correia:** Ah, tá. Beleza. Boa.  
**Aurelio Saraiva:** Eh, a ideia é tentar criar uma vi no mesmo esquema, né? Com a mesmo nome de tabela, né? E com a mesma estrutura de dados, né? Eh, senão a gente queria uma vi por fora em outro esquima, né? E aí a única coisa que o time da analítica vai ter que fazer é substituir o nome, o nome da view, né?  
**Pedro Correia:** Sim, é sim.  
**Aurelio Saraiva:** E o nome da tabela, né? E eh vai quebrar ainda, né? Mas eh é muito mais rápido eles corrigirem.  
**Pedro Correia:** Uma coisa que eu acho que só vale a pena a gente se envolver aí, Aurélio, aí eu acho que vale mais a pena a gente fazer isso, é ver por que que existem essas injeções, para que que são utilizados, que se a gente ficar tipo, sei lá, toda hora esbarrar nesse problema e a gente ter essa dependência, porque sei lá, vai quebrar uma o Google Sheets da galera.  
   
 

### 00:28:45

   
**Pedro Correia:** Putz. a gente a gente não tem que a gente tem que evitar o máximo esse tipo de eh solução paliativa ser um tecido pra gente migrar.  
**Aurelio Saraiva:** É, então, eh, eu falei isso com com o time de dados, com Thago, com a Dani, cara, eh, a gente não sabe, tá?  
**Pedro Correia:** Eu tenho certeza disso.  
**Aurelio Saraiva:** Existe a ingestão e nem o time de dados sabe onde a informação saada. A única forma de tem que saber, tem que tem que desligar a ingestão, cortar o acesso de todo mundo e esperar as pessoas reclamarem, sabe?  
**Pedro Correia:** É, eu concordo.  
**Aurelio Saraiva:** O ponto é que aí é a gente não sabe o side effect. Por quê? Porque tem um monte de eh um monte de querer no Redh que exporta VIP, aí pro Google Sheet, vai pro eh vai pro tablô, vai lá pro para essas ferramentas e ninguém sabe onde tá sendo usado, tá? Assim, a gente tem também, reprocessamento, funil, né? E não tem rachabilidade de onde tá sendo usado.  
**Pedro Correia:** M.  
**Aurelio Saraiva:** Eh, então assim, eh, bem é bem complicado saber. Então, por isso que a gente tá tentando olhar para uma estratégia de criar viu, né?  
   
 

### 00:29:50

   
**Aurelio Saraiva:** e delegar esse negócio pro time de dados, né? Porque assim, cara, eu não posso bloquear aqui engenharia por causa que eh o time de dados não criou um mecanismo para para saber onde tá sendo usado isso aí. Então, beleza. Então, vou usar isso aqui.  
**Rudolfo Borges Oliveira:** Eu  
**Aurelio Saraiva:** Eh, vai ser um processo que eles vão manter, né? E eu delegoo para eles resolver essa treta que que existe aí, né? Tipo, então tô indo muito mais tentando encontrar algumas alternativas nesse sentido, né, pra gente justamente para eu não quero ficar bloqueado porque existe trilhões de queres amarradas naquela tabela.  
**Pedro Correia:** Mhm. Exatamente.  
**Rudolfo Borges Oliveira:** acho que faz sentido. Mas acho que a gente teria problemas ainda, porque eh alguns serviços misturam os dados. Por exemplo, você trabalha aqui de LOA, tem dados de LOA junto com informações PII. Aí já não daria para ser uma view porque, bom, tem dados que precisam ser persistidos por Lora, né? Tem situações assim, collection, tem também, tem acho que em service tem também, tem alguns serviços que tem dados misturados ali, sabe? Tem dados de person que vão para dentro de tabelas com dados do próprio domínio ali da do do serviço.  
   
 

### 00:31:06

   
**Eduardo Costa:** Eh, nesse nesse levantamento que já foi feito, etc., você chegou a olhar para eventos que são emitidos do Cafca também, Rodolfo, porque às vezes a essa aplicação, além de armazenar um dado PI, às vezes ela pode, sei lá, enviar um evento com um CPF aberto também. Assim, é algo que não impede a migração, né? Mas talvez seja bom ter isso mapeado também.  
**Rudolfo Borges Oliveira:** Acho que bom. Boa, boa. Eu vou colocar aqui pra gente fazer esse mapamento no no olando.  
**Eduardo Costa:** Mas esse ponto aí de dados de eles terem alguma solução intermediária, tipo um avio, é bom, porque não só que user account, mas sei lá, qualquer outra estrutura da Creditas que queira centralizar acesso em person, né, deixar de gravar dados, vai acontecer o mesmo problema assim, tipo, principalmente nas builds de negócio, é muito comum ter acesso à base de dados replicada e o pessoal tem muita coisa construída em cima. Então, eh, tem que ter alguma solução mais estruturada de dados mesmo, né? Não, caso a caso, senão vai ser difícil essas migrações.  
**Aurelio Saraiva:** É, e assim tá falando que não tem só aqui persa, tá? Eh, eh, a gente tá falando que a gente vai precisar ir para outras estratégias de que é, cara, longe vai centralizar assets também, uma série de coisas aí, né? Então, a galera tem que resolver de alguma forma, senão não fica bloqueado por causa que dados tá tá bloqueando engenharia, né?  
**Apresentação de Rudolfo Borges Oliveira:** Er  
   
 

### A transcrição foi encerrada após 00:33:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr