# ð Observações  

 9 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMDlUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.dswxbjavmoao) 

  

### Resumo

A equipe discutiu a descontinuação do processo "sniper" e a reestruturação da tribe "financial risk" (Fin Risk), cuja sustentação será transferida para a área de componentes, com Henrique Luiz Sousa precisando se tornar administrador de canais renomeados para "risk platform". Luiz Morais e Henrique Luiz Sousa discutiram problemas de visualização de membros no Slack e a falta de administradores em alguns canais, concordando em manter a rotação interna semanal para a condução de reuniões. Thiago Lobo Da Silva atualizou sobre a adaptação da biometria Único e a implementação de conexões Redis e Mongo, enquanto Luiz Morais informou sobre a subida de uma coleção compartilhada para *endpoints* de GET e o início da revisão dos *endpoints* de escrita. Gustavo Akira Uekita detalhou que a fila SQS está em produção e *stage*, a análise em curso de quedas de conversão junto ao Serasa, a conversação sobre metadados da Único para a Risk Platform e a realização de um repasse de conhecimento de iOS.

### Detalhes

  - **Discussão Sobre o "Sniper" e Mudança Estrutural da Tribe**: O tópico de "sniper" (referindo-se provavelmente a um processo ou reunião) foi abordado no início, sendo confirmado que não haverá mais, e que o suporte passará a ser responsabilidade da área de componentes. Houve uma menção de que a tribe de "financial risk" (Fin Risk) não existe mais e que a sustentação será movida para o lado de componentes, com o pessoal de suporte assumindo essa tarefa. Os canais de comunicação da Financial Risk estão sendo renomeados para "risk platform" e Henrique Luiz Sousa precisará abrir uma solicitação para se tornar administrador de alguns canais, como o Prodtec, a fim de renomeá-los ([00:00:00](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.4nxq0jkhzjhf)) ([00:02:36](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.6dxnuegcihwd)).
  - **Problemas de Visualização no Slack e Gerenciamento de Canais**: Luiz Morais mencionou que não conseguia ver os membros do canal "core components prodc", o que foi diagnosticado como um possível bug do Slack, mas nada grave ([00:01:30](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.wo8l3cj3hvl1)). Henrique Luiz Sousa complementou que alguns canais não tinham mais um dono ou administrador, e precisará abrir uma solicitação para resolver essa questão, citando que Henrique Neves pode ter sido o criador de alguns deles e também de integrações que precisaram ser transferidas ([00:02:36](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.6dxnuegcihwd)). O grupo decidiu continuar com a rotação interna semanal para gerenciar quem conduzirá as reuniões, já que o processo de sniper não está mais em vigor ([00:03:49](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.9zlw557dnu71)).
  - **Atualizações sobre a Biometria Único e Integração com Redis e Mongo**: Thiago Lobo Da Silva relatou ter adaptado o cabeçalho (\*header\*) e rodapé (\*footer\*) da biometria da Único e notificou que a centralização do conteúdo está sendo mais difícil de implementar, mas ele buscará suporte com o time da Único através do canal do Slack. Outro ponto em aberto é a implementação de um fundo com efeito gradiente, que não funcionou com a cor atual, e Luiz Morais sugeriu que eles verifiquem se aceitam percentual ou negociem com a Único uma cor próxima sem transparência ([00:05:01](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.q6v9ql77yx8v)). Em relação a desenvolvimentos em andamento, Thiago mencionou que criou a conexão para chamar no Redis e está trabalhando na lógica de expiração (\*TTL\*) para o Mongo, esperando um avanço significativo para aquele dia ([00:06:03](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.6kn6ah32ton0)).
  - **\*\*Desenvolvimento de \*Endpoints\* de Escrita e Coleção Compartilhada\*\***: Luiz Morais informou que subiu a coleção que será compartilhada para o \*endpoint\* de GET e confirmou que ela já está em revisão, estando disponível na branch correspondente ([00:06:03](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.6kn6ah32ton0)). Eles comunicaram que os \*endpoints\* de escrita (POST, PUT, DELETE) estão em revisão de código e que todas as operações estão compartilhando a mesma coleção que será utilizada no GET. Luiz Morais também indicou que puxou a tarefa de implementar a lógica de cálculo do \*snapshot\* ([00:07:06](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.ym0kv6cfsttq)).
  - **Atualização da Fila SQS e Métricas de Conversão**: Gustavo Akira Uekita compartilhou que a fila SQS está em produção e em \*stage\*, incluindo as permissões, e que fez a subida do DC junto com a PR, solicitando a revisão das métricas nos \*dashboards\* ([00:07:06](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.ym0kv6cfsttq)). Em relação à análise das quedas no número de conversão, ele enviou um e-mail ao Serasa detalhando os pontos em que ainda há erros, e embora o time de components tenha atualizado o SBK para 5.19, a análise da Serasa ainda está em curso. Como projeto em andamento, ele está desenvolvendo o \*worker\* para publicação de eventos de erro e sucesso dos \*providers\*, seguindo o padrão do projeto Trust e com expectativa de conclusão naquele dia ([00:08:45](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.ykz813j691c9)).
  - **Integração com Risk Platform e Repasse de Conhecimento iOS**: Gustavo Akira Uekita mencionou ter conversado com o antigo time de Decision sobre Risk Platform a respeito dos novos metadados da Único, e eles já abriram um chamado para a Transunion (TU) para inserir isso no \*driver\* de biometria. Por fim, ele relatou que na sexta-feira anterior foi realizado um repasse de conhecimento de iOS para a equipe, em colaboração com o time de components, que está trabalhando no cadastro do iOS de um membro da equipe (Samuel) para permitir os testes ([00:08:45](https://docs.google.com/document/d/1kZt-dbyHMgfapXyKYR_pgglmRGEuJjls3oGEBXDUW8U/edit?ouid=108913238464406425154#heading=h.ykz813j691c9)).

### Próximas etapas sugeridas

  - Henrique Luiz Sousa precisará abrir uma solicitação para se tornar administrador do canal Prodtec e, assim, poder renomeá-lo.
  - Thiago Lobo Da Silva tirará dúvidas sobre a centralização do header e futer e o background com gradiente no canal da Único.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=41fJHKsjePqe6uSvaoyIDxIPOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 9 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Aqui cafezinho  
**Gustavo Akira Uekita:** Já é, tem que ter,  
**Luiz Morais:** aí  
**Gustavo Akira Uekita:** né, cara? Bom dia, Tiago.  
**Thiago Lobo Da Silva:** E aí, pessoal?  
**Gustavo Akira Uekita:** Ja.  
**Thiago Lobo Da Silva:** Bom dia,  
**Luiz Morais:** aí, ó. Ninguém postou snipe aí, ó, hoje em dúvida  
**Gustavo Akira Uekita:** Ah, cara,  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** é que tecnicamente e não existe mais spike da o sniper, né?  
**Luiz Morais:** É, vai ser o pessoal do suporte, né? Só confirmar com o  
**Gustavo Akira Uekita:** Exato. E também porque a gente não tem mais onde postar também,  
**Luiz Morais:** Henrique.  
**Gustavo Akira Uekita:** né? Se for pensar finance Risk tribe foi de combo.  
**Luiz Morais:** Agora, agora a gente não vai ter mais contato com fin risk, não. Vai ser só component, né?  
**Gustavo Akira Uekita:** Na verdade foi ness que morreu, né? Eh, hoje em dia o que tem vai ser a parte de las, né, pessoal de lazo, pessoal de risk plata risk squad,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** Qual component? Podc.  
   
 

### 00:01:30

   
**Luiz Morais:** Não dá para ver os membros, não. Não sei se é o meu.  
**Gustavo Akira Uekita:** Quê?  
**Luiz Morais:** Ah, não tô conseguindo ver os membros de core components prodc.  
**Gustavo Akira Uekita:** Cor components pro tech.  
**Luiz Morais:** É só o meu. Isso  
**Gustavo Akira Uekita:** Você não consegue ver os membros?  
**Luiz Morais:** não.  
**Gustavo Akira Uekita:** Sério? Eu consigo.  
**Luiz Morais:** Ah, tô conseguindo ver dos outros. descer daqui não.  
**Gustavo Akira Uekita:** Estranho. Tá. O filtro tá como todos.  
**Luiz Morais:** Tá, os membros do canal ainda não estão disponíveis. Precisamos de um pouco mais de tempo para você posizualizar a lista completa de membros. Serguma coisa do Slack,  
**Gustavo Akira Uekita:** Po, é um bug dock.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Às vezes dá isso mesmo, mas é lógica, não é nada grave não.  
**Henrique Luiz Sousa:** Bom dia,  
**Thiago Lobo Da Silva:** Bom dia,  
**Luiz Morais:** Bom dia.  
**Gustavo Akira Uekita:** Onde Henrique?  
**Luiz Morais:** A gente tava falando aqui, Henrique, que ninguém falou sobre sniper. Não vai ter mais não. O pessoal do suporte que vai tocar.  
   
 

### 00:02:36

   
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** É.  
**Henrique Luiz Sousa:** é, vai tá agora a sustentação vai tá lá do lado de componentes.  
**Luiz Morais:** Nossa\!  
**Gustavo Akira Uekita:** Tanto que eu falei que ninguém tá colocando porque não tem mais no meio.  
**Henrique Luiz Sousa:** Uhum. É, inclusive o canal da tribo lá,  
**Thiago Lobo Da Silva:** M.  
**Henrique Luiz Sousa:** os canais de financial risk já estão sendo renomeados, né? Ah,  
**Luiz Morais:** R  
**Henrique Luiz Sousa:** a Miriam tá aproveitando lá pro risk platform e tava dando uma olhada, tem uns canais que não tem dono mais, não tem administrador. Eu vou precisar abrir uma solicitação. Por exemplo, o o nosso Prodtec, eh, não tem administrador nele, mas acho que quem criou foi o Henrique Neves. E aí, né, vou precisar abrir uma solicitação para me tornarem administrador para eu poder renomear.  
**Luiz Morais:** Eh, não tô conseguindo ver nem os membros ainda aqui.  
**Gustavo Akira Uekita:** É, eu acho que o por Request também foi o Neves que  
**Henrique Luiz Sousa:** também. Eu eu anotei alguns aqui.  
**Gustavo Akira Uekita:** criou,  
**Henrique Luiz Sousa:** Deixa eu ver. Hum.  
**Gustavo Akira Uekita:** que as integrações estava no nome até do Neves.  
   
 

### 00:03:49

   
**Henrique Luiz Sousa:** Tá usando.  
**Gustavo Akira Uekita:** Quando o neve saiu,  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** eu tive que colocar no meu  
**Henrique Luiz Sousa:** pois é.  
**Gustavo Akira Uekita:** nome.  
**Henrique Luiz Sousa:** Deixa eu ver onde que eu vi aqui. Mas eu eu listei vários canais que estava nesse cenário aí.  
**Gustavo Akira Uekita:** Justo. Manha tô aí, hein? Mã tô aí.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Dá uma visitinha.  
**Henrique Luiz Sousa:** Vem sim pagar o café para  
**Gustavo Akira Uekita:** Exato.  
**Henrique Luiz Sousa:** nós.  
**Gustavo Akira Uekita:** Eh, pessoal, já que não tem sniper, eu vou fechar dele, então.  
**Henrique Luiz Sousa:** A gente pode continuar internamente aqui rotacionando, né?  
**Gustavo Akira Uekita:** Hum.  
**Henrique Luiz Sousa:** Pera aí rapidinho.  
**Luiz Morais:** Gloria.  
**Gustavo Akira Uekita:** A gente vai rotacionando semanalmente. Quem vai comandar de etc.  
**Henrique Luiz Sousa:** É, a gente continua a rotação aí. E aí cada semana um vai puxando  
**Gustavo Akira Uekita:** Hum,  
**Henrique Luiz Sousa:** aí.  
**Gustavo Akira Uekita:** justo. Bora lá, pessoal. Não sei se o Rodolfo vai entrar, mas já deu uns 5 minutinhos pro pessoal entrar.  
   
 

### 00:05:01

   
**Gustavo Akira Uekita:** Então, bora,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** bora começar dentro. Eh, começando da direita paraa esquerda, Thaago.  
**Thiago Lobo Da Silva:** Boa. Eh, eu passei para Doni a adaptação lá do header e do futor da biometria da Único. Tem dois pontos que o Luiz eh me considerou na semana passada, que é a centralização. Esse é o mais difícil. Eu explorei o documento da Único lá e tentei eh mexer ali no CSS dos IDs e tags que eles eh renderizam ali, mas não deu. Então eu preferi deixar assim que pelo menos tá igual o do Seraza, né, que tá mais ao topo, não centralizado. Mas eh eu recebi aqui hoje o convite da Stephanie para entrar no canal da Único e eu vou tirar essa dúvida com eles, tá? Tem um segundo ponto que é um background ali eh, com efeito, não lembro o nome do efeito agora, mas é para dar mais ou menos um gradiente ali no fundo da da imagem. Não pegou, é só aceita decimal, se eu não me engano. E aí não pegou nem com um A lá, Luiz.  
   
 

### 00:06:03

   
**Thiago Lobo Da Silva:** Mas aí eu vou eh de novo,  
**Luiz Morais:** Não É,  
**Thiago Lobo Da Silva:** vou vou mandar essas duas questões lá no canal da Único, tá?  
**Luiz Morais:** eh, é, vê se tem com percentual, se eles aceitam com percentual, se não pode negociar com eh esqueci o nome da  
**Thiago Lobo Da Silva:** Qual é?  
**Luiz Morais:** da Exércica para ver uma forma  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** de mais próxima daquela cor sem o sem a o a  
**Thiago Lobo Da Silva:** Perfeito.  
**Luiz Morais:** transparência.  
**Thiago Lobo Da Silva:** Per isso. Transparência. Perfeito. E o em progresso já criei a conexão aqui para chamar no redist. Estou fazendo a o Els ali para bater no mongo com TTL ali. Eh, acredito que hoje eh tem mais um avanço bom aí nesse cara.  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** Boa. Sobre esse daí, Thagão. Eu subi lá o a collection que vai ser compartilhada para esse get também. Tá lá naquela brandinha. Aí tu pode, tá em review ainda, mas pode puxar a brand  
**Thiago Lobo Da Silva:** Ah, boa. Eu vou tava dando um review aqui também agora que bateu no canal lá.  
   
 

### 00:07:06

   
**Luiz Morais:** lá.  
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Luis.  
**Luiz Morais:** Eu passei para don essas que estavam em code review. Tá mais embaixo aí os doos. Eh, fiz essa dos Isso. Fiz essa daí. Eu fiz essa que está em code review, são os headpints de escrita, eh, post, put, delete, todas elas estão compartilhando na mesma collection aí que vai ser usando no get também. Já tá para review já conect tudo. Só esperando o e puxei essa de implementar a lógica do a lógica do cálculo do snapshop. Isso.  
**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu colo coloquei para Doni a questão da fila SQS. Ela já tá em produção e tá stage. Testem stage também junto com as permissões. Eh, subir o DC hoje com junto com a subida do PR. Eu peço para vocês reverem as métricas, darem os joinhas se vocês conseguirem, tá bom, pessoal? nos dashboards, etc. Eh, se pass, eu só vou deixar hoje ainda como stage para vocês verem, tipo assim, stage em validação para vocês verem.  
   
 

### 00:08:45

   
**Gustavo Akira Uekita:** Depois eu já vou passar o card para Don. Em relação da análise dos quedas no número de conversão, eu mandei um e-mail hoje pro Serasa estipulando colocando os pontos, né, que ainda estamos com os erros. O time de component já atualizou o SBK para 5.19, já fizemos todo esse ponto, tá bom? Eu ser tá em curso de análise ainda, então é esperar algum diagnóstico da parte desses, beleza? Em e em progresso, eu tô fazendo o worker em relação ao pubisher de eventos, né, para publicar os eventos de erros e sucessos, né, processos de errors do dos providers. Eh, a gente centraliza isso normalmente num worker só, então eu tô fazendo no padrão que a gente já padrão do projeto de trust, mas tá em andamento e provavelmente eu termino isso hoje. Boa. Ah, já adiantando um ponto só que já tô aproveitando, já tô falando. Ã, eu tava conversando com o pessoal lá do de Decisiony, né? Seja nem não, eu não lembro mais o nome do da do novo time, mas eu tava conversando com o antigo time de decision sobre Risk Platford,  
**Henrique Luiz Sousa:** F.  
**Gustavo Akira Uekita:** sobre o a questão da dos novos eventos, né, que é os novos metadatados da Único. Eles já mandaram, eles já criaram uma um chamado para Transunion para inserir isso no driver de biometria. É só agora é só esperar a própria Tú fazer essa inserção, tá bom? da minha parte. Além disso, sexta-feira passada a gente fez o repasse de conhecimento de iOS, né? Repassei pros meninos como faz atualização, quais são os pontos junto com o time de components. Aí o time de components tá fazendo a parte de, se eu não me engano, estão a cadastrando o iOS do da mulher do do não, Rodolfo não, do Samuel para eles conseguirem testar.  
**Henrique Luiz Sousa:** Uhum. É isso mesmo. Ah.  
   
 

### A transcrição foi encerrada após 00:11:40

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr