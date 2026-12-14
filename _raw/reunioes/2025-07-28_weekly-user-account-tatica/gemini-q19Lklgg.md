# ð Anotações  

 28 de jul. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [~~Guilherme Zangali~~](mailto:guilherme.zangali@creditas.com.br)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTA3MjhUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.yqzm58iup160) 

  

### Resumo

Aurelio Saraiva, Daniely Luz Santos e Rudolfo Borges Oliveira discutiram os desafios da migração do backoffice, focando na interdependência das áreas de Collections, LOA e Spanding Finops, e nos problemas de versão e sincronização dos dados, especialmente entre Collections e LOA. Eles também abordaram estratégias de teste e implantação, com Eduardo Costa, Pedro Correia e Aurelio Saraiva explorando alternativas para simular erros 404 e garantir a autenticação em ambientes de preview. Além disso, Henrique Luiz Sousa e Aurelio Saraiva discutiram o crescimento da equipe e a necessidade de ajustar perfis e permissões de acesso no backoffice para facilitar a recuperação de biometria e a edição de dados de contato.

### Detalhes

  - **Discussão sobre Férias e Retorno ao Trabalho** Aurelio Saraiva expressou sua felicidade por não ter participado do lançamento do consignado, mencionando que a adaptação com o bebê já é desafiadora e a combinação com um novo produto seria um caos. Daniely Luz Santos compartilhou a intensidade de acompanhar o lançamento, trabalhando em horários como 6h da manhã. Aurelio Saraiva também mencionou o fuso horário como um desafio para acompanhamento noturno, mas que as manhãs, a partir das 3h da manhã, são convenientes para ele ([00:01:25](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.jlvfjsybxsl3)).
  - **Refinamento do Backoffice e Migração de Áreas** Daniely Luz Santos levantou uma dúvida sobre o refinamento do backoffice, especificamente a necessidade de integrar as áreas de Collections, LOA e Spanding Finops para uma migração completa. Aurelio Saraiva concordou, explicando que Collections é totalmente dependente de "fins" (LOA e Funding) e que a migração de apenas Collections resultaria em baixa confiabilidade e perda de controle devido à necessidade de comunicação entre diferentes versões ([00:03:36](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.6s17929d0fj1)). Eles esclareceram que Funding é mais simples de integrar, necessitando apenas de mapeamento e pequenos ajustes, pois se alimenta da estrutura de LOA e tem uma cópia dos dados de "person" ([00:04:54](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.lklq2axtuyqq)).
  - **Desafios de Versão e Sincronização na Migração** Rudolfo Borges Oliveira questionou sobre a versão dos dados de LOA e Collections, e Aurelio Saraiva confirmou que Collections terá que salvar a versão de Person V1 para a migração ([00:06:55](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.fixh1g6kdn0f)). O problema principal é garantir que a versão em Collections seja a mesma de LOA, especialmente quando há edições via Green Care que geram novas versões em LOA, mas não notificam Collections ([00:07:53](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.pr3i01fw9mz9)). Eles discutiram a necessidade de uma camada intermediária temporária para essa comunicação durante a transição para a V2 ([00:09:43](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.yn1j1a9t6hra)).
  - **Status das Reuniões de Backoffice e Migração Técnica** Daniely Luz Santos informou que as reuniões de backoffice foram agendadas para a semana e que ela está trabalhando para entender as expectativas e necessidades dos usuários, visando a criação de um documento de requisitos ([00:10:25](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.yf2qjzze7uqs)). Rudolfo Borges Oliveira atualizou sobre a migração técnica, mencionando problemas com o Spring Security e aumento de erros 404 em "stage", o que levou a um rollback para evitar impacto em outras entregas ([00:11:36](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.tq4fpimpdqim)). As alterações de código foram principalmente devido a atualizações de Spring e SQS ([00:12:45](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.fz92qryg4or3)).
  - **Estratégias de Teste e Implantação** Eduardo Costa e Rudolfo Borges Oliveira discutiram a dificuldade de simular os erros 404 fora do ambiente de "stage" ([00:12:45](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.fz92qryg4or3)). Pedro Correia sugeriu estratégias como ambientes segmentados, canary release ou blue/green para testes. Aurelio Saraiva explicou que a infraestrutura atual do Creditas não suporta liberações gradativas para mudanças de framework, e o ambiente de preview não resolveria o problema de autenticação ([00:13:54](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.fb67v9l3lqgu)). Eles consideraram a criação manual de um novo deployment com DNSs diferentes no Kong para balanceamento ([00:15:48](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.ois73bgu6ras)).
  - **Alternativas para Testes em Ambiente de Produção** Pedro Correia questionou se o ALB (Application Load Balancer) poderia ser usado, mas Aurelio Saraiva esclareceu que eles usam Ingress no Kubernetes ([00:16:35](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.804q5pfig0f5)). Eles discutiram a possibilidade de usar o ambiente de preview configurando o CI para subir uma branch específica e apontar o Kong para essa "person preview", permitindo que Rudolfo Borges Oliveira pudesse simular os erros ([00:17:35](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.2sw21xy7nh88)). Rudolfo Borges Oliveira sugeriu duplicar requisições para os dois ambientes (stage e preview) como já foi feito em outros projetos ([00:18:19](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.o2c6is72oce)).
  - **Crescimento da Equipe e Necessidades do Backoffice** Henrique Luiz Sousa informou que a oferta para Mateus será feita hoje, e ele deve entrar no próximo onboarding, possivelmente no dia 17 ou 18 ([00:25:23](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.hr8afwfmfdrc)). Ele também mencionou a necessidade de adicionar telefone ou contato para recuperação de biometria no backoffice, pois os usuários de formalização não conseguem editar essas informações para solicitar biometrias ([00:26:43](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.gvh70g3fr52a)). Aurelio Saraiva confirmou que já existe uma RLE para criar e enviar link de biometria e que a permissão de edição de contato pode ser liberada ([00:29:09](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.2049745rxgnb)).
  - **Definição de Perfis e Permissões de Acesso** Aurelio Saraiva levantou a questão da granularidade excessiva de permissões, sugerindo que quem pode enviar biometria também deveria poder editar os dados de contato, para evitar a criação de muitas "roles" fragmentadas ([00:29:09](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.2049745rxgnb)). Eles concordaram na importância de definir papéis claros para cada perfil, como CX e formalização, para organizar as permissões ([00:30:29](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.wb51dqrzr3u4)). Aurelio Saraiva garantiu que todas as alterações seriam rastreáveis ([00:31:22](https://docs.google.com/document/d/1G_Qr1z2UymPTvVGjo8zVGeXNqGoeAurf2RUq19Lklgg/edit?ouid=108913238464406425154#heading=h.q3qj3hdax1o)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=A9GV991lXBLALkmDS8YWDxIYOAIIigIgABgDCA)

# ð Transcrição  

 28 de jul. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Eduardo Costa:** Olá, bom dia.  
**Aurelio Saraiva:** E aí? E aí, Dor? Bem-vindo de volta aí.  
**Eduardo Costa:** Opa, valeu. Você vai sair de férias também, não vai?  
**Aurelio Saraiva:** Vou até semana  
**Eduardo Costa:** Que vem  
**Aurelio Saraiva:** fica. É, já fica até sexta aí.  
**Eduardo Costa:** aí.  
**Daniely Luz Santos:** Meu Deus.  
**Aurelio Saraiva:** Aí volto só eh primeiro de primeiro de setembro.  
**Eduardo Costa:** É, dá licença ainda, paternidade.  
**Aurelio Saraiva:** É, dá licença ainda. Eu ainda tenho tirar agosto e ainda vou tirar dezembro.  
**Daniely Luz Santos:** Isso é muito bom tirar um de férias e é muito ruim  
**Aurelio Saraiva:** É,  
**Daniely Luz Santos:** voltar depois.  
**Aurelio Saraiva:** é, é assim, é muito ruim. Eu fiquei quase dois meses praticamente fora no começo do ano. Nossa, é, é muito ruim voltar ali. O bom é que a única coisa que eu fico feliz, que eu já falei, que é pelo menos eu não peguei o lançamento do consignado.  
**Daniely Luz Santos:** Nossa, é verdade, né?  
**Aurelio Saraiva:** Fica fiquei muito feliz de ter coincidido. Não foi proposital, mas  
   
 

### 00:01:25

   
**Daniely Luz Santos:** Olha,  
**Aurelio Saraiva:** fiquei bem feliz.  
**Daniely Luz Santos:** eu falo para, eu falo para você, eu não tava 100%, mas eu tive, acho que dois domingos eu estava sentada aqui nessa cadeira e alguma, acho que teve alguns dias que às 6 da manhã eu estava aqui para acompanhar, porque a o segment era a única forma de acompanhar real, né? Então, meio que nos primeiros dias eu tive que tá 100% paraa galera conseguir acompanhar. Então, nosso Deus,  
**Aurelio Saraiva:** É, então foi uma beleza assim, agora se tivesse sido lançado logo depois que eu tivesse voltado, nossa, é um caos, porque eu ainda tô me adaptando com o bebê ainda. Então assim, os dois meses é muita coisa. Aí imagina só um produto e com bebê dentro de casa ainda há muito tempo, né? Meio complicado.  
**Daniely Luz Santos:** Deus, impossível.  
**Aurelio Saraiva:** É impossível, né? E não, e aí eu tenho a questão do fuso horário. Tem a questão do fuso horário também, ou seja, né? né? Tipo, eu consigo acompanhar bem cedo com o pessoal, mas eu não consigo acompanhar tarde.  
   
 

### 00:02:23

   
**Rudolfo Borges Oliveira:** Onde?  
**Daniely Luz Santos:** É 6 da manhã para você é de boa. O problema é 8 horas da noite, né?  
**Aurelio Saraiva:** 6 da manhã é de boa. A  
**Daniely Luz Santos:** É  
**Aurelio Saraiva:** 3 da  
**Daniely Luz Santos:** na  
**Aurelio Saraiva:** manhã,  
**Daniely Luz Santos:** sexta.  
**Aurelio Saraiva:** 3 da manhã. 3: da manhã é de boa para mim. 3 da manhã de boa, porque são 8 da manhã aqui.  
**Daniely Luz Santos:** É verdade. É um ótimo horário, né?  
**Aurelio Saraiva:** Eh, se alguém quiser trabalhar 3 na hora da manhã aí, fazer um pareamento, tô disponível, tá?  
**Daniely Luz Santos:** Olá. Bom dia, Pedro. Henrique Rodolf.  
**Henrique Luiz Sousa:** Bom dia, Ja.  
**Rudolfo Borges Oliveira:** Bom dia, pessoal. M.  
**Aurelio Saraiva:** Temas pautas. Se não tiver,  
**Daniely Luz Santos:** Eh,  
**Aurelio Saraiva:** faz  
**Daniely Luz Santos:** eu eu queria falar aqui rapidinho só sobre o refinamento. Eh, eu fiquei com uma dúvida aqui que acho que foi muito bom vocês irem comentando assim que acho que a gente já deu uma boa fechada.  
   
 

### 00:03:36

   
**Daniely Luz Santos:** Acho que vale só depois. Eu vou puxar mais 30 minutos pra gente só discutir. Acho que Edu, vou mandar para você o link também. Eh, aí eu acho que o ponto para mim que ficou mais em aberto aqui é sobre a parte de trazer fins, eh, agregar, né, as outras áreas do resto acho que eu já consegui até ajustar conforme vocês foram colocando, mas lowanops, eh, que são, acho que o argumento do horário para mim fez super sentido, é, se trouxer só collections, eh, não vai, a gente não vai conseguir realmente migrar 100%. Precisaria de LOA e eh Spanding Finopolis. Acho que são as três áreas. Eu queria confirmar se seriam essas três áreas e a gente fecha eh quais são esses três requisitos e aí se a gente puder só fechar isso, porque daí eu vou começar a puxar quem são as áreas que precisam vir nascer junto com essa parte aqui de collections. E se alguém  
**Aurelio Saraiva:** Boa,  
**Daniely Luz Santos:** tiver alguma dúvida,  
**Aurelio Saraiva:** boa. E eu acho que é é isso, tá? O ponto é e collection é ele é totalmente dependente de fins, tá?  
   
 

### 00:04:54

   
**Aurelio Saraiva:** Então assim, não é um sistema totalmente isolado que ele tem cópia isolado dos dados, não. Ele ele tá sempre retroalimentando long retroalimenta collection e fica nesse ciclo aí, né, de o tempo inteiro, né? Então, se a gente migrar só collection aí, sabe? A gente vai tá trabalhando com a V2, aí de repente eu tenho que mandar para V1. Depois eu preciso pensar como que eu trago isso para V2, ou seja, eh, eu vou começar a aceitar, né, eh, tráfego de informação, por exemplo, de uma versão para outra, com pouca confiabilidade e confiança, por vou ter que abrir, eu vou ter que abrir o canal de comunicação entre tudo. E aí a gente começa a perder o controle ali, tá? Eh, então assim, eh, o ideal é a gente migrar essa parte do de long também, tá? A parte de funding, tá? Eh, fand é um pouco é um pouco mais tranquilo, tá? Fund se alimenta da estrutura de long, tá? Não é que a gente tenha mudança lá em em Fund, tá? Mas é o importante é só ter mapeado, tá?  
   
 

### 00:05:55

   
**Aurelio Saraiva:** Ele se alimenta estrutador long e Fund tem uma cópia dos dados de person, tá? 100%. E na estrutura deles, tá, eles precisam ter isso do lado deles, tá? Não tem como mudar. Por quê? Porque eles fazem alguns processamentos em massa ali de kinab, né, que eles fazem otimizações de querer, né, para construir os arquivos, né? Então assim, eh já tem um processo, tá? Basicamente ele, eh escuta eventos, tá? Ele escuta eventos de alterações e isso reflete automaticamente o fã. Então assim, eu acho que é mais é só para eh para tá envolvido ali, né? e talvez pequenos ajustes do que uma migração de fato ali nessa nessa ponta, tá? Então aí eh só precisa desse ciclo aí fechado, tá? E aí eu acho que isso fecha completamente ali, tá?  
**Daniely Luz Santos:** Fou.  
**Rudolfo Borges Oliveira:** uma dúvida que eu fiquei sobre esse processo de low e e collection funciona. Hoje loa ele guarda a versão que é justamente a versão que a gente vai usar ali, provavelmente na na migração de V1 para V2, né?  
   
 

### 00:06:55

   
**Rudolfo Borges Oliveira:** A versão  
**Aurelio Saraiva:** Mhm.  
**Rudolfo Borges Oliveira:** confiável ali. Collection não guarda e não recebe essa versão. Collection tá batendo sempre em person, pegando a última versão da V1, a versão mais a versão mais atualizada ali, entre aspas, né? Eh, não seria interessante ou talvez até necessário compartilhar essa versão de long com collection, fazer collection, enxergar essa versão e não simplesmente bater sempre na última versão de de persona.  
**Aurelio Saraiva:** Eh, sim. Eh, naturalmente, Col vai ter que fazer isso para fazer a migração, tá? Lembra  
**Rudolfo Borges Oliveira:** Hum.  
**Aurelio Saraiva:** dos passo a passos lá da migração lá da da PERS? Eu preciso  
**Rudolfo Borges Oliveira:** Sim.  
**Aurelio Saraiva:** garantir que eh eu esteja utilizando a pers V1, né? Eh, em todo o processo de de collection, tá? Então, assim, só o fato de eu garantir que eu tô usando P V1, eu eles já vão ter que salvar a versão, tá? Eh, do lado deles ali, tá? E aí eles vão ter que pensar em como é que eles vão sincronizar esse número dessa versão aí, tá?  
   
 

### 00:07:53

   
**Aurelio Saraiva:** Eh, tem que pensar na nessas alterações, tá? Por quê?  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Aurelio Saraiva:** Porque eu faço uma edição lá em collection, tá? Por exemplo, ah, vou editar um dado lá em collection, tá? Eles vão chamar IPI de de P. Pessoa vai devolver uma nova versão. Como que eu vou notificar um um terceiro sistema agora, né? Que agora a versão não é mais a versão 10, não é a versão 10, agora é a versão 11. Ou seja, talvez eu tenha que ter eh algum tipo de estrutura, né? Eh, que eu tenha que talvez ter notificar essa versão para collect, tá? Então tem que tem que eh ou ter um ponto único de para acessar os dados, né? Aí tem que pensar na estratégia, né? Não sei. Tem que entender desse temas aí.  
**Rudolfo Borges Oliveira:** Eh, hoje a Collection consome um tópico que vem com os dados lá de de L que é quando tem ali o contrato, mas esse esse tópico eu não mando a versão. Talvez, talvez fosse um ponto ali, que é a versão que a gente guarda em LAN, né, que provavelmente vai ser a versão da vai virar V2, talvez  
   
 

### 00:08:51

   
**Aurelio Saraiva:** É,  
**Rudolfo Borges Oliveira:** a faz sentido,  
**Aurelio Saraiva:** mas veja só, mas veja bem, tá? O a o ponto mais importante não é a gente receber a a versão ali, tá? Receber a versão é um item até realmente simples, tá?  
**Rudolfo Borges Oliveira:** tá?  
**Aurelio Saraiva:** Eh, eu acho que o problema maior é como que eu vou garantir que a versão que tá aqui em collection é a mesma lá de long. Tá? E eu como é que  
**Rudolfo Borges Oliveira:** Certo.  
**Aurelio Saraiva:** eu notif, né? Por que assim eu vou fazer uma edição aqui no vão, tem que notificar a collection dessa nova versão. Só que quando eles estão editando lá via Greencare, o Greencare tá editando diretamente diretamente aon não tá editando collection.  
**Rudolfo Borges Oliveira:** Sim, sim,  
**Aurelio Saraiva:** Seja, eu vou editar lá e eu vou gerar uma nova versão. Aí eu tenho que notificar agora collect,  
**Rudolfo Borges Oliveira:** sim. Perfeito.  
**Aurelio Saraiva:** entendeu? Então eh eh essa como que eu vou fazer essa comunicação dessa versão? Talvez eu tenha que ir uma camada adicional intermediária, tá?  
   
 

### 00:09:43

   
**Aurelio Saraiva:** Temporária só para fazer essa eh essa comunicação. Por quê? Porque vai morrer, né? Não vai precisar mais,  
**Rudolfo Borges Oliveira:** Sim.  
**Aurelio Saraiva:** né? Mas eh mas a gente vai precisar nessa nessa transição.  
**Rudolfo Borges Oliveira:** É, é só durante a estratégia de todo mundo passar a enxergar V1, né? Depois isso aí morre porque passa a valer a V2, né? E a V2  
**Aurelio Saraiva:** Sim, sim.  
**Rudolfo Borges Oliveira:** se  
**Aurelio Saraiva:** É  
**Rudolfo Borges Oliveira:** um alterar todo mundo enxerga mesmo. Vai ser V2. Perfeito.  
**Aurelio Saraiva:** isso aí. Eu vou salvar a versão láem em long sinalizar um um ponto no tempo de qual que é o estado do contrato naquele quando eu fiz o onboard. Só isso. E ele vai ficar estático, né?  
**Rudolfo Borges Oliveira:** Sim. Não, isso já existe lá. A gente aguarda essa versão lá. Lá lá. Sim. Em collection não. E daí a gente não replica isso aí para para nenhum lugar.  
   
 

### 00:10:25

   
**Aurelio Saraiva:** Ah, Tá  
**Rudolfo Borges Oliveira:** Fica  
**Aurelio Saraiva:** bom.  
**Rudolfo Borges Oliveira:** só lá.  
**Daniely Luz Santos:** Boa. Acho que tá passando um status aqui. As reuniões de backoffice ficaram para essa semana. Não consegui marcar com o pessoal para semana passada por conta de agendas, mas já tá agendado. Já falei com o pessoal. Acho que a ideia vai ser começar principalmente com pessoal que tá usando já efetivamente. Eh, mas a gente também, mas eu também vou fazer papos separados com quem não tá utilizando para alinhar expectativas, entender qual o que que eles precisariam, mas já fechei tanto do lado de CX quanto do lado ali da EST a os papos. E aí tá agendada a semana para que eu converse com eles, entenda os pontos principais e eles já tão fazendo um preorking de escrever um pouco do que eles esperam também. Eu acho que vai ser bem legal. Então, até o final da semana eu devo sair com um documento de requisitos do backoffice também. Sí.  
**Rudolfo Borges Oliveira:** Aí acho que vale passar também aqui um status sobre a migração ali até pro que tá retornando agora. Ah, acho que a du já me pingou agora mais cedo sobre as brands ali.  
   
 

### 00:11:36

   
**Rudolfo Borges Oliveira:** Foi uma confusão com relação ao nome que o orelho me ajudou depois ali. Tava colocando fit fit barra o nome da da funcionalidade e aí não passava no deploy, então acabou gerando algumas brands e mais de 1 amp. Eu vou dar uma limpada ali, deixar tudo numa versão só. E com relação aos testes em stage, nós subimos na quinta-feira, mas pegamos um problema que foi inicialmente com o Spring Security, que foi migrado ali do 5.7 pro 6 e tava eh barrando ali as consultas e na sexta-feira foi um problema de um aumento de 404 que eu identifiquei ali no Data Dog. Eu achei melhor, tinha uma uma entrega para hoje ali do pessoal ali de um dos times estava usando e aí não sabia direito se o problema tava do nosso lado, estava do lado deles. Aí eu achei melhor fazer o haback para não impactar na entrega deles ali e analisar o caso ali que de 404 tinha tinha aumentado ali na na no data detadooc. Acho que foram esses pontos. Acho que sim. Aí tem aquela aquela estratégia inicial de migrar Java Gradle. No final, acabei juntando tudo num numa brand só porque ficou meio complicado gerenciar isso e aí tá tudo numa brand só com todas as migrações que foram realizadas.  
   
 

### 00:12:45

   
**Rudolfo Borges Oliveira:** Aí os impactos ali, basicamente alteração de código que não era o ideal, mas que infelizmente não deu para evitar foi basicamente spring, né? Porque teve mudança de versão de 5.7 para 6 e algumas foi reestruturado algumas coisas e de SQS também porque mudou o Spring Cloud e acabou mudando muita coisa também ali do do SQS. Então os pontos de código que foram alterados ali, acho que foi só um resumão aí para  
**Eduardo Costa:** Então agora em  
**Pedro Correia:** M.  
**Eduardo Costa:** stage não tá a versão nova, é isso?  
**Rudolfo Borges Oliveira:** não tá não tá por conta desse problema de cesta ali de 404 que aumentou. Eu tô dando analisada ali para entender o o motivo.  
**Eduardo Costa:** Mas você acha que a gente consegue analisar sem precisar colocar de novo em stage?  
**Rudolfo Borges Oliveira:** Passando aqui nos testes eh integrados,  
**Henrique Luiz Sousa:** Yes.  
**Rudolfo Borges Oliveira:** a gente não consegue simular essa situação, né? Eh, subindo na minha máquina também, eu não consegui. Eu tô justamente tentando evitar subir ali em stage, né? Peguei ali os as consultas que foram realizadas e que retornaram 404, ver se eu consigo simular ou pelo menos chegar próximo aqui do do erro. O log não dá nada assim de nenhum tipo de indício ali, é só um 404 não ter encontrato.  
   
 

### 00:13:54

   
**Rudolfo Borges Oliveira:** Mas eu vou tentar vou tentar eh eh estressar o máximo aqui local para não ter que subir lá novamente. Что?  
**Eduardo Costa:** Beleza.  
**Pedro Correia:** A gente  
**Henrique Luiz Sousa:** Voltando  
**Pedro Correia:** devia até  
**Henrique Luiz Sousa:** um  
**Pedro Correia:** pensar  
**Henrique Luiz Sousa:** pouquinho  
**Pedro Correia:** numa estratégia, desculpa, Henriques, a gente devia até pensar, começar a pensar numa estratégia de ter ou ambiente segmentado pra gente fazer esse teste ou até trabalhar com can release ali ou ou um blue green ali. Eu não sei se a gente consegue fazer isso ou se a gente já tem capacidade em em person.  
**Aurelio Saraiva:** Não, não é não é nem questão nem se perto, tá? A mudança estrutural a nível de infraestrutura, tá? Hoje a nossa estrutura do Credit não suporta a gente liberar versões gradativas, né? Eh, nesse nível, né, de detalhe dá dá para fazer, mas é um processo muito arcaico e manual,  
**Henrique Luiz Sousa:** Что?  
**Aurelio Saraiva:** né? Eh, então, e é um pouco mais complexo, tá? E aí a gente tem a questão que poderia usar, por exemplo, o ambiente de preview, tá? Mas o ambiente que preview ele não funciona porque eh a gente precisa de uma dependência muito alta aí com o plugin do critério JWT, né, do Cong, né?  
   
 

### 00:15:07

   
**Aurelio Saraiva:** Então, ou seja, o ambiente de preview, eu teria que desligar toda a camada de autenticação para funcionar. Só que aí eu acho que como essa esse ponto aí do 403 aí, né, eh, tá relacionado à camada da autenticação, eu praticamente eu eu vou est omitindo o problema, né? Então não vai acabar resolvendo. Eh, mas assim, o nosso ambiente não suporta esse tipo de estrutura, tá? Se fosse uma mudança de feature menor, né, a gente consegue liberar mais fácil, né? Mas como  
**Pedro Correia:** É,  
**Aurelio Saraiva:** é  
**Pedro Correia:** não,  
**Aurelio Saraiva:** uma  
**Pedro Correia:** mas  
**Aurelio Saraiva:** mudança  
**Pedro Correia:** aí seria direto  
**Aurelio Saraiva:** da  
**Pedro Correia:** inversando  
**Aurelio Saraiva:** é quando a gente tá falando de mudar o framework, né? Então framework não dá para eu migrar gradativo, né?  
**Eduardo Costa:** É,  
**Pedro Correia:** que se dava para fazer isso direto no Kong, sabe? Só que no  
**Rudolfo Borges Oliveira:** Yeah.  
**Pedro Correia:** Kong a gente não consegue fazer esse controle.  
**Aurelio Saraiva:** É,  
**Eduardo Costa:** então  
**Aurelio Saraiva:** dá  
**Pedro Correia:** Ou  
**Aurelio Saraiva:** para fazer,  
**Pedro Correia:** daria  
**Aurelio Saraiva:** mas  
   
 

### 00:15:48

   
**Pedro Correia:** até  
**Aurelio Saraiva:** é  
**Pedro Correia:** para  
**Eduardo Costa:** até  
**Pedro Correia:** daria  
**Aurelio Saraiva:** dá  
**Eduardo Costa:** dá  
**Aurelio Saraiva:** para  
**Pedro Correia:** até  
**Aurelio Saraiva:** fazer,  
**Eduardo Costa:** para  
**Aurelio Saraiva:** mas é  
**Pedro Correia:** redirecionar  
**Eduardo Costa:** fazer.  
**Aurelio Saraiva:** manual, né?  
**Pedro Correia:** lá, né?  
**Aurelio Saraiva:** Eh, dá dá dá para fazer, sabe? Mas eh, você vai ter que construir um ambiente novo, vai ter que mandar uma branch lá, vai ter que configurar o Cong, eh, ter que ir uma nova configuração, assim, é bem é bem é bem manual, né?  
**Pedro Correia:** M.  
**Aurelio Saraiva:** Assim,  
**Eduardo Costa:** É,  
**Aurelio Saraiva:** possível  
**Eduardo Costa:** teria  
**Aurelio Saraiva:** é, tá?  
**Eduardo Costa:** teria que criar um novo deployment, né, que não seja baseado na branche. Aí com isso passaria a ter dois DNSs diferentes e aí lá no Cong teria que teria que construir, teria que ativar lá esse balanceamento, né? Então, ah, X% vai pro DNS1, pro dois e aí vai atualizando. É,  
**Aurelio Saraiva:** É,  
**Eduardo Costa:** eu  
**Aurelio Saraiva:** a  
**Eduardo Costa:** lembro  
**Aurelio Saraiva:** gente fez isso aí com Dexter e outras estratégia também, mas sempre foi em ambiente separado, nunca é o mesmo tudo no Creditas ao mesmo tempo, né?  
   
 

### 00:16:35

   
**Pedro Correia:** Mas o próprio ALB, a gente não consegue fazer isso, só que daí a gente conseguiria configurar por RH lá. Se eu não engano, dentro do ALB, a gente consegue fazer isso.  
**Aurelio Saraiva:** A gente não  
**Pedro Correia:** Você  
**Aurelio Saraiva:** tem  
**Pedro Correia:** consegue?  
**Aurelio Saraiva:** acesso ao LB.  
**Pedro Correia:** A, a gente não tem acesso, ele é ele é padrão lá e a gente não  
**Aurelio Saraiva:** Não,  
**Pedro Correia:** consegue  
**Aurelio Saraiva:** a gente usa,  
**Pedro Correia:** configurar.  
**Aurelio Saraiva:** a gente usa o ingress, não usa nem LB aqui.  
**Pedro Correia:** Ah, não sabia. Bom,  
**Aurelio Saraiva:** E a gente usa atual do cubernet, né? A gente não usa essa camada.  
**Pedro Correia:** entendi.  
**Eduardo Costa:** É assim, se se a gente começar a ter muito problema, não conseguir testar, a gente pode até considerar esse passo a passo aí. com, mas eh acho que vale ainda fazer um teste novo em stage, por ser 404 é um pouco estranho, né? Mas enfim, eh, vamos tentar, senão a gente tem que a gente pode considerar essa outra opção, mesmo que dê  
**Aurelio Saraiva:** É,  
**Eduardo Costa:** um pouco de trabalho.  
**Aurelio Saraiva:** é. Se não for considerar aí, né?  
   
 

### 00:17:35

   
**Aurelio Saraiva:** Eh,  
**Rudolfo Borges Oliveira:** Sì.  
**Aurelio Saraiva:** o que dá para fazer é só subir o ambiente de preview, né? Configurar o CI ali para subir o preview da brand, né?  
**Pedro Correia:** Mas aí  
**Aurelio Saraiva:** E  
**Pedro Correia:** como  
**Aurelio Saraiva:** a  
**Pedro Correia:** que você vai apontar os Você vai ter que redirecionar direto no comb lá, né?  
**Aurelio Saraiva:** isso aí lá no Congria no ambiente de stage uma nova configuração, tá? Chamado, por exemplo, person preview, só que o ponto é ele vai est amarrado com o nome da branch, tá?  
**Pedro Correia:** Uhum.  
**Aurelio Saraiva:** Então aí tem que ir lá e colocar o nome da branch do Wingers,  
**Rudolfo Borges Oliveira:** Так.  
**Aurelio Saraiva:** né, que ele acabou de criar, né, no deploy, apontar para lá e aí chamar, por exemplo, de person test. Aí você bate lá na na IPI de Kong, né, chamada person test. É assim, por isso que  
**Pedro Correia:** Mas  
**Aurelio Saraiva:** dá,  
**Pedro Correia:** aí  
**Aurelio Saraiva:** é é trabalhoso, dá para fazer, né? Mas assim,  
**Pedro Correia:** de toda forma isso daí a gente não consegue controlar em percentage. Vai  
   
 

### 00:18:19

   
**Aurelio Saraiva:** não  
**Pedro Correia:** todo mundo ir pro para vai ser a mesma coisa que só colocar as coisas em stage.  
**Aurelio Saraiva:** é isso aí? Isso aí permitiria a gente fazer, por exemplo, entregar um pouco de autonomia pro Rodolfo conseguir bater na IPA e começar a se emular, né? Eh,  
**Pedro Correia:** M.  
**Aurelio Saraiva:** o que ele não tá conseguindo fazer hoje no ambiente de desenvolvimento, né?  
**Rudolfo Borges Oliveira:** Uma uma opção também que eu já fiz ali eh no Cong a gente seg duplicar na verdade o a requisição encaminhar pros dois ambientes. Então tudo que vai ali para para stage vai também para preview. E então a gente tem ali, a gente continua  
**Pedro Correia:** Hum.  
**Rudolfo Borges Oliveira:** devolvendo,  
**Pedro Correia:** Legal.  
**Rudolfo Borges Oliveira:** né? A resposta continua sendo de stage e a gente acaba pegando os os casos ali, né, testando, estressando a aplicação para identificar problemas, né? Daria para deixar assim também. Eu não sei se a gente tem autonomia para poder fazer essas configurações lá. É um plugin. É um plugin que a gente tinha lá no no iPhone. A gente usava bastante esse  
**Eduardo Costa:** Então,  
**Rudolfo Borges Oliveira:** plugin.  
   
 

### 00:19:10

   
**Eduardo Costa:** na época que o pessoal migrou projetos do SS pro Cubnets, o pessoal usou o Cong e conseguia definir porcentagem lá. Uma vez que você tivesse eh dois duas rotas diferentes internas, né, ele iria balanceando. Aí eu ter que  
**Aurelio Saraiva:** É,  
**Eduardo Costa:** procurar  
**Aurelio Saraiva:** então tem  
**Rudolfo Borges Oliveira:** Mas nesse caso ele vai mandando para  
**Aurelio Saraiva:** é,  
**Rudolfo Borges Oliveira:** um  
**Eduardo Costa:** é  
**Aurelio Saraiva:** então  
**Rudolfo Borges Oliveira:** para outro,  
**Aurelio Saraiva:** já já  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** tem já tem configuração  
**Rudolfo Borges Oliveira:** Eh,  
**Aurelio Saraiva:** já para isso já, tá? Eh, é uma configuração chamada lá dentro chamada upstream, tá?  
**Eduardo Costa:** isso. Uhum.  
**Aurelio Saraiva:** E aí lá dentro a gente configura, por exemplo, upstream, né, com as duas rotas, né? São duas rotas diferentes e o percentual. E aí lá na configuração do Cong a gente aponta a configuração de person upstream,  
**Pedro Correia:** M.  
**Aurelio Saraiva:** sabe? E aí, beleza? Eh, eh, dá da daria, sabe? Daria, a gente pode  
**Pedro Correia:** Eu  
   
 

### 00:19:57

   
**Aurelio Saraiva:** criar criar um uma brand, a gente pode criar uma brand padrão chamada talvez eh eh preview, tá? e não ser uma brin aleatória, a gente, beleza, a gente replica lá como se fosse de stage ou e do lá, sabe, de do core, sabe?  
**Eduardo Costa:** Угуm.  
**Aurelio Saraiva:** Então, a gente vai lá e emergia alguma coisa nesse nessa branch, né? E e ele vai para esse ambiente de de preview. Ah, se quiserem ficar depois aí, a gente pode explorar, tá?  
**Pedro Correia:** já eu bati  
**Aurelio Saraiva:** Acho que  
**Pedro Correia:** O  
**Aurelio Saraiva:** dá, acho que eu acho acho que uma configuração até não vai ser complexo, não, tá?  
**Pedro Correia:** não, eu bati  
**Aurelio Saraiva:** Agora  
**Pedro Correia:** o olho aqui na num  
**Rudolfo Borges Oliveira:** Tá.  
**Pedro Correia:** pack que o pessoal de benefício tava fazendo. Parece ser bem tranquilo. Só coloca peso lá e coloca qual que é o DNS que tu tá querendo bater.  
**Aurelio Saraiva:** o  
**Eduardo Costa:** Ага.  
**Aurelio Saraiva:** do stream do Dexter, né?  
**Pedro Correia:** É, não,  
**Aurelio Saraiva:** É.  
**Pedro Correia:** no banking. No banking alguma coisa. Não vou.  
**Aurelio Saraiva:** Ah, é, a gente fez isso também ali, mas tem do deck também.  
   
 

### 00:20:48

   
**Aurelio Saraiva:** Eu fiz ali.  
**Pedro Correia:** Eh, banking mobile wallet bff.  
**Aurelio Saraiva:** É, a gente derrubou uma vez fazendo isso, mas se  
**Pedro Correia:** É  
**Aurelio Saraiva:** puder  
**Pedro Correia:** legal.  
**Aurelio Saraiva:** ficar  
**Pedro Correia:** Às vezes,  
**Aurelio Saraiva:** aí depois a gente mata esse negócio aí.  
**Pedro Correia:** é, às  
**Rudolfo Borges Oliveira:** Tá  
**Pedro Correia:** vezes é  
**Rudolfo Borges Oliveira:** beleza.  
**Pedro Correia:** uma boa alternativa da gente não ficar tão travado, sabe?  
**Rudolfo Borges Oliveira:** Sim, sim. Acho que é que é justo. Vai passar um pouco mais de segurança. Outro ponto que eu tinha mapeado também ali, tinha começado com Aurélio na sexta, talvez ter um job para fazer rback, né? Acho que em stage, eu não sei se se tem ali em prod, mas em stage eu tô rolando, eu tô criando uma branch e só para poder subir. Tá funcionando, mas se tiver alguma coisa mais crítica aí demora um pouquinho mais, né, o processo. Mas aí é a coisa também pro mais paraa frente, pro futuro, nada, né?  
**Pedro Correia:** Foi legal, pô. Eu eu eu sei que vocês a gente falou, terminou aquele assunto, mas eu acho que vai ser  
   
 

### 00:21:41

   
**Rudolfo Borges Oliveira:** Eu  
**Pedro Correia:** muito bom se a gente conseguir ter esse tipo de liberdade pro Rodolfo, pra gente conseguir testar ali até futuro, assim, porque a gente vai mexer bastante em Person e até em outros serviços. E a gente pode até começar a pensar isso em outros outros ambientes também.  
**Rudolfo Borges Oliveira:** acho justo, Pedro, porque tem até uma um acontecer alguns casos ali, o pessoal acabou me pingando depois, situações que não estavam em pé, o problema não era péssim, mas só pelo fato de ter notificado ali o canal, avisado que tinha uma versão que a gente tava testando. O pessoal já acaba achando que tudo tá é problema em pé, sabe? Teve uns três casos que eu acabei tratando ali e o problema não tava em pé. Então  
**Aurelio Saraiva:** Por isso  
**Rudolfo Borges Oliveira:** até  
**Aurelio Saraiva:** que  
**Rudolfo Borges Oliveira:** para  
**Aurelio Saraiva:** eu  
**Rudolfo Borges Oliveira:** evitar  
**Aurelio Saraiva:** nunca  
**Rudolfo Borges Oliveira:** esse  
**Aurelio Saraiva:** aviso.  
**Rudolfo Borges Oliveira:** tipo de coisa.  
**Aurelio Saraiva:** Por isso que eu nunca aviso.  
**Rudolfo Borges Oliveira:** Hã.  
**Aurelio Saraiva:** Eu mando lá, eu faço deploy, eu passo deploy, espero alguém berrar. Vamos ver se alguém berra e eu porque assim, cara, isso isso é isso é é sempre acontece isso, cara.  
   
 

### 00:22:31

   
**Aurelio Saraiva:** Se você avisa, as pessoas acham que o problema tá sempre perdido, até até mesmo paraa ficha de operação. Você avisa a operação, ah, vamos migrar do recurso A pro B, vai mudar alguma coisa para operação? Não, mas só o fato de você avisar ali, todo mundo acha um monte de bug lá na plataforma.  
**Rudolfo Borges Oliveira:** Exatamente. Foi isso mesmo que aconteceu.  
**Aurelio Saraiva:** Ai, cara, muito bom isso.  
**Henrique Luiz Sousa:** para esse caso que você tava comentando, Pedro, que seria bom a gente ter, talvez Talvez vale tentar explorar um pouquinho mais do can release e e se e quão complexo seria para adicionar na Aí eu entendo que no CLitas, né, que que teria que entrar. Eh, eu sei que o Kubernits tem tem suporte aqui na release e o processo fica bem simplificado, né? Inclusive você consegue dentro ali do seu workflow determinar o percentual que você vai subir e se você quer seguir com o deploy ou não, né? Então, eh, é um recurso  
**Pedro Correia:** Nossa, cara,  
**Henrique Luiz Sousa:** muito útil pros times.  
**Pedro Correia:** eu concordo  
**Eduardo Costa:** Eh,  
**Pedro Correia:** 100%. Eu fico p da vida como a gente não consegue, não usa na Creditos como todo esse tipo de de técnica, sabe?  
   
 

### 00:23:36

   
**Pedro Correia:** A gente conseguir pegar e testar antes, mesmo que seja com um grupo pequeno em produção e depois enrolar o tando. Eu fico pressionado assim. M.  
**Eduardo Costa:** para agora não vai rolar isso, né, devido a toda a complexidade, mas eu acho que lá no repositório do Creditas vai abrir uma discussão sobre eh dizendo a a necessidade como que ajudaria e tudo mais. Eh, porque é algo bem estrutural do Creditas e acho que a gente nem conseguiria fazer, teria que ser até uma demanda inicialmente que o pessoal de lá precisaria prover, mas eh eu concordo que ajudaria bastante assim, tem vários cenários que só uma fature flag não era suficiente para conseguir controlar um deployment, né?  
**Aurelio Saraiva:** Não é quando eu tô quando a gente tá me ler  
**Rudolfo Borges Oliveira:** Sì.  
**Aurelio Saraiva:** Lidando com mutância estrutural desse nível aí, cara, fet flag não resolve.  
**Henrique Luiz Sousa:** E a gente consegue  
**Pedro Correia:** É mesmo  
**Henrique Luiz Sousa:** fazer  
**Pedro Correia:** feiture  
**Henrique Luiz Sousa:** um deploy  
**Pedro Correia:** flag.  
**Henrique Luiz Sousa:** no na mão lá no Cubernits ou não? Não temos acesso.  
**Aurelio Saraiva:** Depo  
**Eduardo Costa:** fazer o quê?  
**Aurelio Saraiva:** manualmente, sim, tá,  
**Henrique Luiz Sousa:** É,  
**Aurelio Saraiva:** tem  
**Henrique Luiz Sousa:** subiu um COD na mão.  
   
 

### 00:24:34

   
**Aurelio Saraiva:** sim,  
**Henrique Luiz Sousa:** Será que não  
**Aurelio Saraiva:** dá  
**Henrique Luiz Sousa:** seria um caminho?  
**Aurelio Saraiva:** sim, dá dá dá para fazer, tá? Só que aí você vai ter que customizar todo o teu arquivo de de copet, tá? Você vai ter que gerenciar tudo na mão, tá? Então  
**Rudolfo Borges Oliveira:** Ah,  
**Aurelio Saraiva:** o CDITAS ele é uma interface que ele simplifica, né? Mas ele não bloqueia eh  
**Henrique Luiz Sousa:** Hum.  
**Aurelio Saraiva:** o recurso do Cubern. Então assim, se eu quiser reescrever, por exemplo, todo o processo e fazer o deploy, ele suporta, tá?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Só que aí é só que aí você vai tá criando um negócio  
**Rudolfo Borges Oliveira:** Ah,  
**Aurelio Saraiva:** que ninguém vai dar suporte e ninguém vai entender, muito provavelmente. Por quê? Porque tá todo mundo usando o Ciditas por baixo, né? Que é o que a camada abstraída, né? Aí quando dá algum problema, eh, só quem fez sabe resolver.  
**Henrique Luiz Sousa:** Né? Não, mas a ideia é mais uma validação assim emergencial que nem a gente tá agora, né?  
   
 

### 00:25:23

   
**Henrique Luiz Sousa:** Não é, não seria ter estabelecer um processo em cima disso, mas ter essa flexibilidade ali de repente subir uma versão em um pod e validar, né?  
**Pedro Correia:** Eh, mas assim, eh, eu acho que isso aí tem que ser um um negócio creditas como um todo, sabe?  
**Henrique Luiz Sousa:** Sim,  
**Pedro Correia:** O,  
**Henrique Luiz Sousa:** sim.  
**Pedro Correia:** eh, e também não faz nem sentido a gente começar a a utilizar ferramentas para isso, porque hoje a galera usa, acho que o split é eu ou o ou flagmit  
**Aurelio Saraiva:** Ч.  
**Pedro Correia:** é para para fazer esse tipo de de teste, mas a galera começa a a vacilar um pouco assim. Acho que usam demais assim a a ferramenta que não era para isso. Boa, legal. Eh, pessoal, ô Henrique, quando que ficou a entrada da pessoa mesmo?  
**Henrique Luiz Sousa:** Ah, a gente vai fazer a offera hoje pro Mateus.  
**Pedro Correia:** Uhum.  
**Henrique Luiz Sousa:** Eh, mas ele ele ele é de decisioning, né?  
**Pedro Correia:** Tá, tá. Mas tudo bem. Mas aí ele vi ele indo para a gente teria uma pessoa nova, né?  
**Henrique Luiz Sousa:** Sim. Eh, aí fazendo a offer, acho que ele tem até o dia 29 para assinar e entrar no próximo onboarding, né? Senão ali é ou 31. Sei que a janela acho que é até o final do mês, né?  
   
 

### 00:26:43

   
**Henrique Luiz Sousa:** Mas eu vou eu confirmo a data e falo para vocês. Mas ele tem um prazo pequeno para fazer assinatura, mandar documento e tudo mais para entrar no próximo no no dia 17, se eu não me engano.  
**Pedro Correia:** Tá excelente. Ч.  
**Henrique Luiz Sousa:** Você quer porque eu não dia 18? Eh, um ponto, eu ia falar um ponto rápido também, só voltando na no backoffice. Eh, no final da última semana, eh, tava batendo um papo com o pessoal de formalization a respeito de biometria e eles estavam comentando ali do caso de recuperação de contas, né? eles vieram especificamente solicitar paraa gente eh a possibilidade de a hora de criar uma biometria adicionar um telefone ou um contato para que a pessoa receba o essa biometria, né? E aí nós falamos: "Não, o caminho é por por person e vendo essa necessidade, acho que pode ser um um quick win aí a gente eh já liberar acesso para eles lá em acesso de edição lá em no backoffice, né?  
**Aurelio Saraiva:** A gente precisa adicionar um telefone e um e-mail que não tá disponível  
**Henrique Luiz Sousa:** Exato. Eh, eles estão naquele cenário que de recuperação de conta, onde já falhou as automações e aí cai para que eles avaliem.  
   
 

### 00:28:11

   
**Aurelio Saraiva:** Uhum.  
**Henrique Luiz Sousa:** E aí, nesse momento, eles precisam atualizar o o e-mail, o telefone da pessoa, o e-mail, alguma um informação para solicitar biometria para que eles possam  
**Aurelio Saraiva:** Ah, tá, entendi.  
**Henrique Luiz Sousa:** eh garantir que são eles, né? Então  
**Aurelio Saraiva:** Verdade. É bom  
**Henrique Luiz Sousa:** dentro  
**Aurelio Saraiva:** ponto.  
**Henrique Luiz Sousa:** desse cenário eles não conseguem alterar o telefone e aí eles estão enviando biometria via Serasa, via outro caminho, porque  
**Pedro Correia:** Nossa,  
**Henrique Luiz Sousa:** a gente não  
**Aurelio Saraiva:** Ah,  
**Henrique Luiz Sousa:** deixa eles  
**Aurelio Saraiva:** tá.  
**Henrique Luiz Sousa:** editarem. Eu acho que pode  
**Aurelio Saraiva:** Ah,  
**Henrique Luiz Sousa:** ser  
**Aurelio Saraiva:** é  
**Henrique Luiz Sousa:** um  
**Aurelio Saraiva:** só  
**Henrique Luiz Sousa:** win  
**Aurelio Saraiva:** liberar,  
**Henrique Luiz Sousa:** aí.  
**Aurelio Saraiva:** é só liberar o só aquela ficha em si de edição, tá? dados de contato, né? Eh, e mandar biometria também, né? Poderia já o porque  
**Henrique Luiz Sousa:** Eh,  
**Aurelio Saraiva:** o recurso porque o recurso já funciona dentro da do backofice, né?  
   
 

### 00:29:09

   
**Aurelio Saraiva:** Essa parte já existe, né? De editar eh,  
**Henrique Luiz Sousa:** eles teriam que abrir um pedir abrir um pedido. de permissão. Então, para isso ou a gente tem que fazer alguma coisa do nosso lado ainda?  
**Aurelio Saraiva:** eu acho que a gente não precisa abrir uma permissão, tá? A gente pode ver como é que a gente poderia lidar aqui, tá? Já existe uma RLIS, tá? Eh, aqui, deixa eu abrir para mostrar aqui para vocês. M.  
**Pedro Correia:** Eh, pessoal, eu vou precisar  
**Henrique Luiz Sousa:** Beleza. É maisum.  
**Aurelio Saraiva:** aqui, ó. Ô, Henrique, já tem uma RLE aqui chamada, eh, por exemplo, que ele pode criar e envio de link biometria, tá? Então, isso aqui e já é um e-mail lá que eles têm que pedir acesso, tá? Então,  
**Henrique Luiz Sousa:** Não  
**Aurelio Saraiva:** eh,  
**Henrique Luiz Sousa:** é.  
**Aurelio Saraiva:** quem tem acesso já tem já tem esse recurso aqui, tá?  
**Henrique Luiz Sousa:** Tá bom.  
**Aurelio Saraiva:** E aí aqui eu tenho as permissões.  
   
 

### 00:30:29

   
**Aurelio Saraiva:** Então, a pessoa que que ela, o que que ela pode  
**Henrique Luiz Sousa:** Hum.  
**Aurelio Saraiva:** fazer? Ela pode enviar um link, né, e criar uma biometria.  
**Henrique Luiz Sousa:** Uhum. Certo.  
**Aurelio Saraiva:** O que a gente precisa fazer é colocar essa permissão aqui, ó,  
**Henrique Luiz Sousa:** Hum.  
**Aurelio Saraiva:** ã, contact eh view e edit.  
**Henrique Luiz Sousa:** Edite. Tá. Mas será que quem manda, todo mundo que pode mandar biometria, pode editar isso também? Faz, faria  
**Aurelio Saraiva:** Eh,  
**Henrique Luiz Sousa:** sentido, né?  
**Aurelio Saraiva:** eu acho que sim, né? Porque assim, se a pessoa pode mandar a biometria, ela deveria conseguir editar.  
**Henrique Luiz Sousa:** os dados de contato.  
**Aurelio Saraiva:** É  
**Henrique Luiz Sousa:** Tá  
**Aurelio Saraiva:** que  
**Henrique Luiz Sousa:** bom.  
**Aurelio Saraiva:** assim, eh, é que se a gente for começar, eh, daia, tá, mas  
**Henrique Luiz Sousa:** Hum.  
**Aurelio Saraiva:** eu acho que a gente começa a entrar num nível de fragmentação muito grande aqui de rolles, né? Tipo,  
**Henrique Luiz Sousa:** Uhum.  
   
 

### 00:31:22

   
**Aurelio Saraiva:** em vez de a gente ter rollers, né, a gente vai ter um nível de granularidade por permissão. Ou seja, eu quero acesso a a ao recurso de criar biometria e criar e criar contato ou ah não,  
**Rudolfo Borges Oliveira:** Ne.  
**Aurelio Saraiva:** eu quero acesso só a opção criar biometria, mas eu não quero  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** permissão de editar contrato. Ou seja, a gente começa a entrar no nível de de de combinação, né, eh, muito alto, né? Então,  
**Henrique Luiz Sousa:** Tá.  
**Aurelio Saraiva:** por isso que assim, eu acho que inicialmente dá pra gente liberar aqui, tá? Que quem queria biometria queria pode criar contato, editar o contato também, tá? Só que eu acho que e tem um outro trabalho que a gente precisa fazer aqui no time, que é a gente precisa definir eh papéis, papéis claros, sabe?  
**Henrique Luiz Sousa:** Então,  
**Aurelio Saraiva:** O que que é o que que é o o perfil de CX, o que que é o perfil de formalização, né? E e aí definir uns pacotes de de biometria, ou seja, né, eu não posso abrir sessões, né? Ah, formalização faz isso, mas aquela pessoa dentro de formalização, ela pode fazer um negocinho diferente?  
   
 

### 00:32:26

   
**Aurelio Saraiva:** Não, não pode, tá?  
**Henrique Luiz Sousa:** Tá  
**Aurelio Saraiva:** Se  
**Henrique Luiz Sousa:** bom.  
**Aurelio Saraiva:** ela tem um perfil,  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** é, o perfil dela é aqui, né?  
**Henrique Luiz Sousa:** Tá. Tá. É, não me preocupa porque se eu não me engano a eu não lembro se auto equity ou auto fin e tá eh considerando usar também por enquanto no backoffice de persons a biometria. E aí não sei se todo mundo de lá que de essa permissão vai poder deveria poder também sabe editar, mas faz sentido  
**Aurelio Saraiva:** É,  
**Henrique Luiz Sousa:** o seu ponto também.  
**Aurelio Saraiva:** é, é, mas tem rastreabilidade, tá? A gente tem tudo ali dentro. Fica, vai  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** ficar registrado se quem, se alguém deletou ou removeu alguma coisa, né?  
**Henrique Luiz Sousa:** Tá.  
**Aurelio Saraiva:** Eh, ou editou, né?  
**Henrique Luiz Sousa:** Uhum. Beleza. Eu acho que é bem, tá bem tranquilo essa  
**Aurelio Saraiva:** É,  
**Henrique Luiz Sousa:** liberação  
**Aurelio Saraiva:** o que dá para fazer  
**Henrique Luiz Sousa:** aí.  
   
 

### 00:33:14

   
**Aurelio Saraiva:** é só liberar, liberar a permissão aqui, tá? Aí as pessoas vão  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** ter acesso à edição, tá?  
**Henrique Luiz Sousa:** Tá. Tá bom.  
**Aurelio Saraiva:** Aí, se eu não me engano, deixa eu ver, deixa eu abrir aqui.  
**Henrique Luiz Sousa:** Compartilha comigo esse arquivo, por favor.  
**Aurelio Saraiva:** Compartilha assim. Ops, em vez dele mandar o link inteiro, mandou. Tá, eu já te mando ali já. Eh, deixa eu ver. OF eh vocês têm acesso, tá, ao ambiente que esteja, tá? Tem acesso logado também, tá?  
**Henrique Luiz Sousa:** p\*\*\*\*,  
**Aurelio Saraiva:** Deixa eu ver. Eu tenho cadastro? Nem lembro se eu tenho cadastro aqui. Ah, tem em produção. É meu meus dados. Então eu posso, né? Eh, não tem opção. Eh, lembrei, tá? Não tem opção para para editar, tá?  
**Henrique Luiz Sousa:** é  
**Aurelio Saraiva:** Ou  
**Henrique Luiz Sousa:** adicionar.  
**Aurelio Saraiva:** só tem opção, eh, só tem adicionar, remover.  
**Henrique Luiz Sousa:** Ah, não. Uhum.  
**Aurelio Saraiva:** Eh, então, deixa eu ver aqui só para acho que tá funcionando direitinho aqui.  
**Henrique Luiz Sousa:** Toda vez que no mercado, eu pergunto aqui que você falou  
**Aurelio Saraiva:** Ah, aqui, ó. Beleza. Tá direitinho aqui.  
**Henrique Luiz Sousa:** boa.  
**Apresentação de Aurelio Saraiva:** Tur  
**Aurelio Saraiva:** Aí na biometria, deixa eu ver se deve aparecer lá na hum ah, eu não tenho permissão. Tenho que configurar no arquivo lá para dar permissão para desenvolvimento depois. Ah, beleza. Mas ele deve aparecer ali, tá? OK. Eu vou mandar o arquivo para vocês já.  
   
 

### A transcrição foi encerrada após 00:35:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr