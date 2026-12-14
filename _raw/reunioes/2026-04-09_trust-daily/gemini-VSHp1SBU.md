# ð Observações  

 9 de abr. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MDlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.8rzyxflf5eks) 

  

### Resumo

Revisão de progresso incluiu padronização de fontes, migração de componentes para o monorepo via aplicação, e documentação de produto para residência, junto ao anúncio da saída de Rudolfo Oliveira.  
  
**Padronização de Fontes e Componentes**  
A equipe identificou inconsistências nas fontes entre o Figma, biometria e o Char. Rudolfo Oliveira se comprometeu a criar um componente Char para padronizar os títulos, visando refatorar os títulos existentes.  
  
**Migração para Monorepo e Cloud Code**  
Luiz Morais avançou na importação da estrutura Open Cloud para o Cloud Code e implementou o padrão agent para eficiência de tokens. Para a migração de componentes, foi decidido usar o formato 'application' em vez de 'partial', pois é o único que funciona nativamente.  
  
**Anúncio de Saída e Progresso**  
Rudolfo Oliveira anunciou sua saída da equipe no dia 17, agradecendo o sucesso e contribuições. A documentação do fluxo do produto foi iniciada, começando pela residência e seguindo o modelo Confluence de biometria.

### Detalhes

  - **Padronização de Fontes e Componentes (Design)**: Rudolfo Borges Oliveira compartilhou que encontrou uma configuração para a fonte e a enviou para Erika Miwa Takahama, mas notou que ela não corresponde exatamente ao que está no Figma, nem ao que está sendo usado em biometria. Erika Miwa Takahama enfatizou a importância de padronizar as fontes, e Rudolfo Borges Oliveira se comprometeu a criar um componente no \*char\* para padronizar os títulos, pois atualmente cada um está usando um formato diferente ([00:00:00](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.dn3cgo93xw95)). Eles observaram que a padronização completa só será alcançada quando o documentoscopia e biometria entrarem no monorepo, mas Rudolfo Borges Oliveira tentará refatorar os títulos existentes para usar o mesmo padrão ([00:05:22](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.82oys155ml7p)).
  - **Atualização de Progresso do Luiz Morais (Cloud Code e Padrão Agent)**: Luiz Morais informou que enviou para \*done\* um item que estava em \*code review\*, o qual envolvia a importação da estrutura do Open Cloud para o Cloud Code, incluindo todas as \*skills\*, \*configs\* e contextos ([00:06:22](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.hqeoujdjg1lz)). Além disso, eles implementaram o padrão \*agent\*, considerado mais eficiente para tarefas mais complexas do que o padrão \*plan and build\*, pois economiza \*tokens\* e é mais rápido. Luiz Morais também iniciou a configuração do Cloud Code no In Trust Apps e está trabalhando na imigração de componentes de biometria e documentoscopia para o monorepo ([00:07:50](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.imgprur7w0j7)).
  - **Discussão sobre Migração de Componentes para o Monorepo (Trust Apps)**: Rudolfo Borges Oliveira respondeu sobre a migração de componentes para o monorepo, observando que o conhecimento é prático, pois o processo foi rápido e não há documentação extensa. Eles identificaram pontos críticos para a migração, incluindo a decisão entre usar \`partial\` ou \`application\`, sendo o \`application\` o único que funciona nativamente no monorepo ([00:09:27](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.asp5qfibqwbz)). Eles também destacaram a necessidade de adaptar a passagem de autenticação, \*access token\*, LDAP e \`onComplete\` via \*custom props\*, o que é crucial para finalizar os passos no orquestrador ([00:10:55](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.m92rhkqr7mbt)).
  - **Próximos Passos para a Migração (Refinamento e Alinhamento)**: Rudolfo Borges Oliveira mencionou que ainda não documentou os detalhes da migração devido ao envolvimento em outras tarefas, mas se comprometeu a marcar um \*call\* com Luiz Morais para detalhar e mostrar como os componentes foram implementados. Luiz Morais propôs um \*briefing\* com Rudolfo Borges Oliveira para refinar o material e trazer os \*tradeoffs\*, como o do \`partial\` versus \`application\`, para alinhamento com a equipe ([00:12:08](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.krawfsrex7o6)). Guilherme Malinski confirmou que a migração dos componentes de biometria e documentoscopia é para o repositório em formato de \*widgets\* e criará um épico para essa iniciativa ([00:17:04](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.h8izspqvl73s)).
  - **Atualização de Progresso do Guilherme Malinski (Documentação do Produto)**: Guilherme Malinski informou que, após alinhar o \*pipeline\* e a jornada com a equipe, eles começarão a documentar o fluxo do produto, iniciando pela residência ([00:12:08](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.krawfsrex7o6)). O padrão de documentação seguirá o modelo encontrado no Confluence para biometria, detalhando o produto, e depois será feito para a renda ([00:13:21](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.ay85l65t7a9u)).
  - **Status do Item com Bloqueio de Akira (Aguarda Retorno)**: Luiz Morais relatou que o item com bloqueio de Akira (e-mail com dúvidas) ainda não teve respostas, apesar de terem se comunicado anteriormente e Akira ter fornecido anotações. Luiz Morais enviou um novo e-mail para reforçar a solicitação de retorno na mesma \*thread\* e o item permanece bloqueado, sendo monitorado por eles ([00:13:21](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.ay85l65t7a9u)).
  - **Atualização de Progresso do Thiago Lobo Da Silva (Produção e URLs)**: Thiago Lobo Da Silva informou que o item 2648 foi para a produção do TRAPS, onde eles conseguiram reproduzir a opcionalidade do ícone ao setar o parâmetro para \*false\*. Eles também mencionaram um item em progresso que havia sido incorretamente marcado como \*done\* e que precisou ser revertido, e agora eles estão inserindo a URL no fluxo da CAF e devem abrir o \*Pull Request\* em breve ([00:14:46](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.uqdkz0ntrvw9)).
  - **Esclarecimento sobre o Item em Progresso (Ícone vs. Steps)**: Houve um breve mal-entendido sobre o item em progresso de Thiago Lobo Da Silva, com Rudolfo Borges Oliveira querendo alinhar a padronização dos \*steps\*. Erika Miwa Takahama e Luiz Morais esclareceram que o item em questão era sobre ocultar um ícone ([00:14:46](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.uqdkz0ntrvw9)). Rudolfo Borges Oliveira confirmou que está trabalhando na parte dos \*steps\* no monorepo e busca padronizar. Luiz Morais também levantou a mão para a criação de um \*environment\* para o item, pois tiveram dificuldades em uma tentativa anterior e precisaram da ajuda de Eduardo Costa ([00:16:01](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.nip9x2p2qtby)).
  - **Anúncio de Despedida de Rudolfo Borges Oliveira (Saída da Equipe)**: Henrique Luiz Sousa compartilhou a notícia de que Rudolfo Borges Oliveira está deixando a equipe, e Rudolfo Borges Oliveira confirmou que recebeu uma proposta muito boa de uma empresa menor, embora estivesse feliz onde estava. Eles mencionaram que o período de saída é até o dia 17 e ele continuará ajudando nas \*calls\* na próxima semana ([00:18:21](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.c43zm7ssq3p6)) ([00:22:03](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.mmb67r9i9z6b)).
  - **Reconhecimento e Desejos de Sucesso para Rudolfo Borges Oliveira**: Henrique Luiz Sousa, Luiz Morais e Thiago Lobo Da Silva expressaram tristeza pela perda de um bom colega, mas desejaram muito sucesso a Rudolfo Borges Oliveira em seu novo desafio, reconhecendo suas valiosas contribuições e a qualidade de seu trabalho durante sua estadia ([00:18:21](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.c43zm7ssq3p6)). Rudolfo Borges Oliveira agradeceu e expressou a expectativa de que eles se encontrem novamente no pequeno mundo da tecnologia ([00:20:42](https://docs.google.com/document/d/1WfvTsA1x5EyEW8dcBNdEwlX7cx3XckfEk3JVSHp1SBU/edit?ouid=108913238464406425154#heading=h.niamxdpqqbj8)).

### Próximas etapas sugeridas

  - \[Rudolfo Borges Oliveira\] Componente: Criar componente no char para padronizar títulos.
  - \[Rudolfo Borges Oliveira\] Refatorar Títulos: Tentar refatorar componentes existentes para usar mesmo padrão de título.
  - \[Rudolfo Borges Oliveira\] Agendar Chamada: Marcar call com Luiz Morais para detalhar e mostrar implementação de componentes.
  - \[Luiz Morais\] Briefing: Fazer brief com Rudolfo Borges Oliveira sobre a migração de componentes.
  - \[Luiz Morais\] Refinar Material: Refinar o material de migração dos componentes.
  - \[Luiz Morais\] Alinhar Tradeoffs: Apresentar tradeoffs arquiteturais, como partial vs. application, para alinhamento do grupo.
  - \[Guilherme Malinski\] Documentar Fluxo: Começar documentação do fluxo do produto pela residência. Seguir o padrão de biometria encontrado no Confluence.
  - \[Thiago Lobo Da Silva\] Criar ENVs: Criar ENVs de produção e staging caso Luiz Morais não consiga realizar a criação.
  - \[Guilherme Malinski\] Criar Épico: Criar Épico de migração de componentes na iniciativa Trust e associar tarefa.
  - \[O grupo\] Responder Pesquisa: Reservar tempo para responder a pesquisa de clima. Prazo é até amanhã.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Jz9GjBKSWweiVrvA1lZZDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 9 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E Thago, beleza?  
**Thiago Lobo Da Silva:** Opa, bom dia. Beleza.  
**Guilherme Malinski:** Tudo bem? Não.  
**Thiago Lobo Da Silva:** Certo.  
**Erika Miwa Takahama:** Bom dia,  
**Thiago Lobo Da Silva:** Bom  
**Guilherme Malinski:** Bom dia, Ja.  
**Thiago Lobo Da Silva:** dia, M.  
**Rudolfo Borges Oliveira:** Bom dia, pessoal.  
**Guilherme Malinski:** Ô Rodolfo, beleza?  
**Rudolfo Borges Oliveira:** Quem é  
**Guilherme Malinski:** Você tá aí? Belezinha.  
**Rudolfo Borges Oliveira:** vivo,  
**Thiago Lobo Da Silva:** Bom dia,  
**Rudolfo Borges Oliveira:** eu consegui encontrar aqui, Érica, a configuração. Te mandei lá no para ficar com a fonte correta.  
**Erika Miwa Takahama:** Mas é é o que o documentoscopia e biometria tá usando É o que o documentoscopia e biometria tá usando ou é um do  
**Rudolfo Borges Oliveira:** Não é exatamente como tá no Figma,  
**Erika Miwa Takahama:** outro?  
**Rudolfo Borges Oliveira:** mas não é como tá em eh  
**Erika Miwa Takahama:** Ai,  
**Rudolfo Borges Oliveira:** biometria.  
**Erika Miwa Takahama:** put, essas fontes a gente tinha que deixar o mesmo,  
**Rudolfo Borges Oliveira:** Vou fazer isso.  
**Erika Miwa Takahama:** né?  
**Rudolfo Borges Oliveira:** Eu vou criar um componente aqui ah no char pra gente padronizar esses títulos, porque cada um tá usando de uma forma, né?  
   
 

### 00:05:22

   
**Erika Miwa Takahama:** É,  
**Rudolfo Borges Oliveira:** Vai ficar tudo  
**Erika Miwa Takahama:** então isso é muito ruim.  
**Rudolfo Borges Oliveira:** padronizado.  
**Erika Miwa Takahama:** Eh, o ruim é que o documentoscopia e biometria ele não tá no mono né? E aí,  
**Rudolfo Borges Oliveira:** Não tá  
**Erika Miwa Takahama:** eh, só vai conseguir mudar quando entrar, né?  
**Rudolfo Borges Oliveira:** exatamente,  
**Erika Miwa Takahama:** f\*\*\*.  
**Rudolfo Borges Oliveira:** mas pelo menos os que já estão lá eu vou tentar refatorar para usar o mesmo  
**Erika Miwa Takahama:** É o mesmo. Boa,  
**Rudolfo Borges Oliveira:** título.  
**Thiago Lobo Da Silva:** M.  
**Erika Miwa Takahama:** porque aí tela de oferta também fica o mesmo, né? Você falou que tava diferente, ó. Beleza.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** E aí, gente? Bom dia.  
**Erika Miwa Takahama:** Bom dia, Ja.  
**Guilherme Malinski:** Bom dia, Ja.  
**Henrique Luiz Sousa:** Parece que meu note tá travando,  
**Rudolfo Borges Oliveira:** Não  
**Henrique Luiz Sousa:** cara. Tá acontecendo alguma coisa estranha com ele  
**Luiz Morais:** Bom dia, pessoal.  
**Henrique Luiz Sousa:** aqui.  
**Luiz Morais:** Problema com a minha câmera, mas vamos sem câmera mesmo.  
   
 

### 00:06:22

   
**Luiz Morais:** Daqui a pouco eu  
**Rudolfo Borges Oliveira:** tá assim o tempo todo,  
**Luiz Morais:** arrum  
**Rudolfo Borges Oliveira:** cara. A tá aguentando.  
**Henrique Luiz Sousa:** O seu  
**Rudolfo Borges Oliveira:** É só entrar no pa abrir câmera já.  
**Luiz Morais:** aqui é meu setup,  
**Henrique Luiz Sousa:** tá  
**Luiz Morais:** eu comprei o monitor e ele tomou a mesa toda. Aí a câmera do Méxica lá atrás. Eu tenho que fazer um arranjo aqui e aí tem a hora que o arranjo desconfigura. Beleza. Deixar aqui. Vocês estavam em algum assunto aí? Eu posso começar pelo silêncio? Pode ir, né?  
**Henrique Luiz Sousa:** Pode começar.  
**Rudolfo Borges Oliveira:** A gente tá começando,  
**Henrique Luiz Sousa:** M.  
**Rudolfo Borges Oliveira:** tava aproveitando que eu tava começando com a antes, a gente tá batendo um outro tema aqui  
**Luiz Morais:** Ah, ontem foi da esquerda pra direita. Ontem foi da direita pra esquerda. Aliás, hoje vamos nessa ordem. Ah, ontem eh, mandei pra dona esse daqui que tava em code review, tinha aquelas aqueles aquelas sugestõezinhas que o Pilotos fez, fez algumas até legais, eu apliquei nessa de importar a estrutura do Open Cloud para cloud.  
   
 

### 00:07:50

   
**Luiz Morais:** Eh, importei todas as skills,  
**Thiago Lobo Da Silva:** Ok.  
**Luiz Morais:** as configes, os contextos para o Cloud Code também. ele já vai ser reconhecido automaticamente por quem usa cloud Code. Ã, uma coisa que eu também passei ontem foi esse implementar esse agent pattern foi até uma coisa rápida e ele é mais eficiente do que esse padrão de plan e build que já vem com o com a ferramenta. Só que ele só é indicado para tarefas bem mais complexas. tarefas simples ele gasta menos tokens. mais complexas, ele vai gastar menos tokens, vai ser mais rápido porque ele é especialista no contexto. Além disso, ah, eu enviei também essa inicialização do da configuração do Cloud Code no In Trush Apps, eh, e tô atuando nessa imigração de components, nesse spike, na verdade, imigração de compô,  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** ã, biometria eoscopia para o monorreto. Ahã. Vou ver com o Rodolfo aí um horário que que ele possa ou algum  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** material que ele tenha. Enquanto isso, tô vendo, buscando documentações e também adiantando esses essas configuraçõezinhas tinha para fazer a minha parte. É isso.  
   
 

### 00:09:27

   
**Luiz Morais:** ST de  
**Rudolfo Borges Oliveira:** É, eu vi a tua mensagem ontem, cara. Ele foi já no no final do dia. Sabe como eu vou entrar nele?  
**Luiz Morais:** ho  
**Rudolfo Borges Oliveira:** acho que doc a gente não tem, é tudo muito rápido ali, mas eu trabalhei bastante lá no noco, então tem um reconhecimento dá para te passar esse conhecimento. Eh, pelo que eu consegui mapear, não me aprofundei muito nos componentes de trust, mas pelo eu conseguir mapear ali, teria impacto na portando ali para pra nova estrutura. Primeiro, acho que tem tomar decisão sobre seguir usando partial ou passar a usar o application. E aí eu acho que na verdade dentro do mono só funciona application.  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** Então se for seguir usando um partel, a gente vai ter que criar um application lá no mono e dentro desse application a gente embedar o partido que vai ser um híbrido.  
**Luiz Morais:** Угу.  
**Rudolfo Borges Oliveira:** Agora é uma opção, né? uma opção para a gente começar, mas eu acho que no futuro, que aí pode ser o futuro ou presente, não sei, dependendo do que ficar decidido, acho que já vale ir direto pro application, migrar ali o componente para application,  
**Luiz Morais:** Угу.  
**Rudolfo Borges Oliveira:** porque o orquestrador ele consegue eh orquestrar algumas coisas de rota, sabe?  
   
 

### 00:10:55

   
**Rudolfo Borges Oliveira:** Então, por exemplo, quando dá um erro,  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** você chama o erro, ele muda a rota, ele consegue fazer refresh, manter a rota. Então, tem algumas coisas que ele consegue eh trabalhar em cima da rota da do componente, mas aí só funciona se for no esquema do application, né? Porque aí quando você tem um pti, as rotas ficam em memória, né? Não, não aparece ali no browser, então teria esse problema. Esse acho que é um ponto mais crítico ali pra gente trabalhar. E o outro ponto, pelo que eu observei, é que toda a parte de autenticação, assess token, as a parte de lap também é é passada via custom props e a parte também de onver é passada via custom props,  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** que acho que hoje no componente de trust, eu só olhei biometria, não olhei o o outro componente, mas eh acho que hoje passa de uma forma diferente, então teria que adaptar também esse ponto, né,  
**Luiz Morais:** Угу.  
**Rudolfo Borges Oliveira:** para passar o custom prop, a o complete que vem no custom props para dentro do componente da gente ali, porque é importante que é ele que determina o final da da step, né? Quando se chama um complete, ele finaliza a step e passa pra próxima step.  
   
 

### 00:12:08

   
**Rudolfo Borges Oliveira:** Tem uns detalhezinhos assim que eu consegui mapear. Eu não escrevi nada porque tava muito envolvido ali na implementação ali das coisas de de user assets. Mas a gente marca um qual depois eu vou te passando esses detalhes aí até te mostro como como implementou os componentes da gente  
**Luiz Morais:** Pronto, pronto.  
**Rudolfo Borges Oliveira:** lá.  
**Luiz Morais:** Eu faço igual um briefzinho contigo. Aí vou refinando aqui o material. Aí conforme cada dia nos pós deles eu tiver algum tradeoff como esse do partus application, eu vou trazendo aqui para ir alinhando com a galera. E aí, eh, eu dou uma filtrada logo nisso aqui já para trazer pra galera já no ponto da gente já executar o trador,  
**Rudolfo Borges Oliveira:** Perfetto. Так.  
**Luiz Morais:** né? Ã, Gui, tem alguma novidade daqui? Ah, sai.  
**Guilherme Malinski:** Botei, hein? Agora que eu alinhei lá na terça-feira com a galera como que vai funcionar a nossa esteira e qual que é a jornada que a gente vai seguir, eu já vou começar a documentar lá como que vai ser o fluxo do produto, tá? E aí eu começo por residência, vou seguir o mesmo padrão que tinha no de biometria, que eu achei lá no Confuência, detalhando um pouco o produto.  
   
 

### 00:13:21

   
**Guilherme Malinski:** E aí depois eu faço pra renda conforme a gente for caixando ele aqui também. Mas aí eu já consigo atuar agora.  
**Luiz Morais:** Massa. Eh, esse que está em esteja aqui, o Akira tem block, na verdade, eh, ele tinha a última coisa que tinha feito por você foi esse e-mail com dúvidas. Eu dei uma olhada no e-mail, não teve respostas ainda,  
**Thiago Lobo Da Silva:** S.  
**Luiz Morais:** mandei um novo e-mail só reforçando, pedindo para que ele eh coloque os retornos na mesma treves, caso ele tenha passado alguma coisa exapira. Eu acredito que não, porque o Akira no último dia ele a gente teve uma cal, eu, ele e o Thaago, que ele nos passou, ele deixou também duas páginas lá de anotações. E sobre esse caso aqui, ele só passou para só passou o contato, eh, então, eh, não teve retorno. De toda forma, deixei esse e-mail para reforçar. Eh, continuem blocos, então, esperando. Vou ficar acompanhando aí o e-mail. Qualquer novidade eu falo para vocês.  
**Thiago Lobo Da Silva:** Boa. Eh, essa do 2648 passei ontem paraa produção do TRAPS.  
   
 

### 00:14:46

   
**Thiago Lobo Da Silva:** Consegui reproduzir na stage a a opcional ali, né, do ícon. não tava tendo problemas para reproduzir, mas eh consegui setar o parâmetro para false e e testar, né? Esse parâmetro vem da PU, então eh tive que fazer umainha ali, mas deu certo. Eh, e a outra ali que tá em progresso, eu não sei porque atualizou essa. Acho que não tá com recentemente, né? Mas eh, esse daí eu achei que confundiu, né? teve um problema no gira aí que incou com uma tarefa que o Luiz fez, ã, e foi paraa Doni. Aí eu voltei ela ontem à tarde e já tô inserindo a URL lá no no fluxo da CAF que eu tinha feito e já devo abrir o PR em breve.  
**Rudolfo Borges Oliveira:** Thaago, sobre essa outra que você puxou ali do dos steps, acho que depois eu vou te pingar pra gente conversar para entender como você implementou isso,  
**Erika Miwa Takahama:** É que não é os steps, tá, Rodolfo?  
**Rudolfo Borges Oliveira:** porque  
**Erika Miwa Takahama:** É,  
**Thiago Lobo Da Silva:** Ah,  
**Erika Miwa Takahama:** essa  
**Thiago Lobo Da Silva:** não  
**Erika Miwa Takahama:** ícon  
**Luiz Morais:** Isso.  
   
 

### 00:16:01

   
**Thiago Lobo Da Silva:** É.  
**Luiz Morais:** Isso aqui não foi feito  
**Rudolfo Borges Oliveira:** Ah, tá beleza. Tá.  
**Luiz Morais:** não.  
**Rudolfo Borges Oliveira:** É porque eu tô puxando aqui no monorrer com essa parte. Aí eu queria meio que padronizar e entender como você implementou pra gente seguir o mesmo padrão.  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** É, é,  
**Rudolfo Borges Oliveira:** Beleza?  
**Luiz Morais:** é outra coisa que a gente precisa discuteir lá, porque teve algumas tescas até que isso daqui eh não entrou e aí a gente precisa definir como é que vai ficar certo da manhã.  
**Thiago Lobo Da Silva:** Sì.  
**Rudolfo Borges Oliveira:** Exatamente. É, eu tô puxando isso aí, essa parte do dos steps.  
**Luiz Morais:** Boa. Nesse caso, foi só esse íconezinho aqui que ficar oculto aí.  
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** É só isso. Eh, eu até levantei a mão também que nesse caso aqui vai ter uma criação de de uma ENV. E aí, a última vez que eu fui criar, não sei o que houve, eu não consegui fazer a criação, parece que tava ignorando meus comandos. Eu tive que pedir pro Eduardo Costa criar por lá. Thaago,  
**Thiago Lobo Da Silva:** Uhum.  
   
 

### 00:17:04

   
**Luiz Morais:** a de produção de estejem  
**Thiago Lobo Da Silva:** Beleza,  
**Luiz Morais:** tranquilo.  
**Thiago Lobo Da Silva:** continua mandando se tiver não conseguir, eu tiver dúvida, eu falo com ele contigo.  
**Luiz Morais:** Fechou, né? Pois  
**Guilherme Malinski:** rapidão, só para eh tirar a dúvida. Esse da migração dos componentes do MP de biometria e documentoscopia é justamente migrar lá pro  
**Luiz Morais:** deles.  
**Guilherme Malinski:** repositório em formato de widgets, né? É isso, né? Tá, eu vou criar um épico para ele aqui dentro do da iniciativa lá de Trust, só pra gente separar no entregável aqui também, tá? Porque acho que não tem épico para ele pronto lá e depois eu associo aqui também, beleza?  
**Henrique Luiz Sousa:** Boa. Eu tenho pós deles. Eh, são dois, tá? Primeiro, eh, reservem um tempinho para responder a pesquisa de de clima. É importante a gente compartilhar as nossas opiniões e, e tentar ajudar a ajudar a tornar as coisas melhores, né? Então, eh é vai até amanhã, né? reservve um tempinho para responder. E a segunda é uma notícia não muito não muito boa, né?  
   
 

### 00:18:21

   
**Henrique Luiz Sousa:** Eh, o nosso amigo Rodolfo está nos deixando e aí eu passo a palavra para você, Rudolfo. Fala  
**Rudolfo Borges Oliveira:** É, eu eu tinha entrado aqui, né? Quem vive o senhor aparece, nem que seja para se despedir, né?  
**Henrique Luiz Sousa:** aí,  
**Rudolfo Borges Oliveira:** Mais ou menos por aí, mas até para me desculpar com vocês aí. A Érica acompanhou ali a correria que estava ali do do lado de, então meio que sumi para conseguir entregar. Aí nesse meio tempo me surgiu uma proposta. Ah, estava super feliz,  
**Luiz Morais:** Угу.  
**Rudolfo Borges Oliveira:** não tinha nada aqui que tivesse me incomodando, mas foi uma proposta muito boa. Eh, mesmo assim foi muito difícil de decidir porque é uma empresa menor. Acho que o Luiz até conhece a empresa, é a empresa que o Luiz trabalhava antes de vir para cá. M.  
**Henrique Luiz Sousa:** Valeu, Rodolfo. E, cara, te desejo muito sucesso eh nessa nesse novo desafio. a gente fica chateado porque tá perdendo um colega de trabalho, né? Perdendo uma uma pessoa muito boa. E mas também fico feliz por você, pelo pelo seu seus objetivos de carreira e pelas possibilidades de desenvolvimento.  
   
 

### 00:20:42

   
**Henrique Luiz Sousa:** Então, desejo muito sucesso para você e o o mundo de tecnologia é pequeno, né? Então, logo logo a gente se encontra de novo aí. Eh, é isso aí.  
**Luiz Morais:** Fico triste, né? Por um lado, eu não reparei minha câmera que eu consegui colocar outro, mas não configurei. Nessa configuração, ela fica o inverso, eu fico mais a cara torta, esquisito.  
**Rudolfo Borges Oliveira:** Sem  
**Luiz Morais:** Mas não reparem não.  
**Rudolfo Borges Oliveira:** problema.  
**Luiz Morais:** Depois eu vou arrumar. Eh, reforça aí, cara. Uh. Por um lado fico triste, né? Porque já tava se acostumando, se apegando. Você é um cara muito fera. Inclusive poucos momentos que você tava aqui com a gente já deu dicas muito boas. Você traz questionamentos, reflexões muito importantes, né? No no spike, no refine mesmo que a gente fez, fez boas melhorias, né? Com pouco poucas intervenções, nos ajudou a refinar, melhorar bastante. Por outro lado, fico feliz aí, hora que a gente se encontre aí, a gente mora até mais próximo, nós nunca se encontramos. também,  
   
 

### 00:22:03

   
**Rudolfo Borges Oliveira:** para vizinhos,  
**Luiz Morais:** quem sabe algum dia.  
**Rudolfo Borges Oliveira:** né,  
**Luiz Morais:** Isso aí.  
**Thiago Lobo Da Silva:** Sucesso, Rodolfo. Boa sorte nova caminhada aí.  
**Luiz Morais:** Sucesso.  
**Thiago Lobo Da Silva:** Dá tudo certo. Obrigado pela colaboração nesse período  
**Rudolfo Borges Oliveira:** valeu, cara. Obrigado,  
**Thiago Lobo Da Silva:** aí.  
**Rudolfo Borges Oliveira:** Luiz, obrigado Thaago aí também. Bom, é como que a gente se encontra por aí, né, se esbarra por aí. O Luiz, bem provável, porque a gente é quase vizinho  
**Luiz Morais:** É,  
**Rudolfo Borges Oliveira:** aqui.  
**Luiz Morais:** quem sabe sabe algumas feiras aqui que vive por aqui de  
**Henrique Luiz Sousa:** Vou fazer vou fazer uma visita para você ainda,  
**Luiz Morais:** tecnologia,  
**Rudolfo Borges Oliveira:** Exato.  
**Henrique Luiz Sousa:** Rodolfo.  
**Rudolfo Borges Oliveira:** Sim, sim. Eu tô te esperando,  
**Luiz Morais:** ó.  
**Rudolfo Borges Oliveira:** cara. O jardim tá aqui pra gente terminar. Deixei a metade e a outra metade.  
**Henrique Luiz Sousa:** Ah,  
**Rudolfo Borges Oliveira:** Tô te esperando pra gente concluir aqui.  
**Henrique Luiz Sousa:** demorou, demorou.  
**Rudolfo Borges Oliveira:** Tá aqui. Tô te esperando, cara.  
**Henrique Luiz Sousa:** Boa. Mas valeu, gente. Bom,  
**Rudolfo Borges Oliveira:** Valeu, pessoal.  
**Henrique Luiz Sousa:** bom dia para todos aí.  
**Rudolfo Borges Oliveira:** Obrigado por tudo aí. Mas eu tô aqui ainda a próxima semana toda,  
**Henrique Luiz Sousa:** Bom trabalho até o dia 17,  
**Erika Miwa Takahama:** Valeu,  
**Rudolfo Borges Oliveira:** então vejo vocês.  
**Luiz Morais:** Так.  
**Erika Miwa Takahama:** pessoal.  
**Rudolfo Borges Oliveira:** Vou tentar isso até o 17.  
**Henrique Luiz Sousa:** né?  
**Rudolfo Borges Oliveira:** Então vou est entrando nas já que eu que a confusão de uma acalmada. Vou est entrando nas lees aí para eu poder ajudar ainda por aqui.  
**Henrique Luiz Sousa:** Beleza,  
**Erika Miwa Takahama:** Boa.  
**Henrique Luiz Sousa:** fechado.  
**Rudolfo Borges Oliveira:** Valeu pessoal.  
**Henrique Luiz Sousa:** Então, valeu, gente.  
**Rudolfo Borges Oliveira:** Ciao.  
**Erika Miwa Takahama:** Valeu, gente.  
**Luiz Morais:** Valeu,  
**Rudolfo Borges Oliveira:** Ciao.  
**Erika Miwa Takahama:** Tchau.  
**Luiz Morais:** pessoal.  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** Ok,  
   
 

### A transcrição foi encerrada após 00:23:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr