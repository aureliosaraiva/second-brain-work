# **ð Observações**  

 dez. 8, 2026

## **Planejamento Squads - Q1'27**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br)

Anexos [Planejamento Squads - Q1'27](https://calendar.google.com/calendar/event?eid=NjNqOTNyZW51dnU5amo1bXF0MWl1NDBpNWQgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?usp=drive_web&tab=t.bl2xk4tpwq2m) 

  
  

### **Resumo**

Reestruturação de equipes e migração arquitetural com foco no desligamento de sistemas legados  
  
**Reestruturação de Pessoas**  
Movimentações de pessoal devem ser definitivas para garantir entregas. Tatiana Nogueira propõe alocar Leonardo para cobrir licença e unificar o time de orquestração.  
  
**Migração de Arquitetura**  
Modernização da arquitetura visa desligar dependências do sistema central. A migração de PQ está agendada para janeiro com desligamento total previsto para fevereiro.  
  
**Gestão de Leads**  
Equipe usava MDO para criar leads manualmente no portal. Tatiana Nogueira determina a eliminação dessa funcionalidade em fevereiro para viabilizar o fim do legado.

  
  

### **Decisões**

## **Alinhada**

  - **Unificação do time de orchestration** Ficou alinhada a unificação do time de orchestration com escopos definidos para estruturação, reestruturação e collections.
  - **Unificação de workflow e esteiras** Foi decidido incluir no roadmap a unificação do workflow para eliminar a duplicação de esteiras entre os fluxos.
  - **Desligamento do core e migração da PQ** Ficou estabelecida a meta de desligar o core e migrar a PQ com a transição total para a nova arquitetura prevista para fevereiro.
  - **Descontinuação da criação de leads no MDO** Foi definido que a funcionalidade de criar leads no MDO será descontinuada em fevereiro, forçando o uso das novas features do portal.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Consultar Ronaldo: Falar com Ronaldo para verificar a disponibilidade de Leonardo para integrar a equipe da iniciativa.
  - \[Tatiana Nogueira\] Atualizar roadmap: Incorporar o tópico de repossession ao roadmap do primeiro trimestre. Realizar a realocação dos profissionais da área de administração para esta nova frente de trabalho.
  - \[O grupo\] Unificar fluxos: Unificar as esteiras de orquestração de trabalho para evitar a duplicação de processos. Eliminar a bifurcação dos fluxos de trabalho existentes.
  - \[O grupo\] Migrar PQ: Realizar a transição da PQ da arquitetura legada para a nova infraestrutura. Concluir este processo conforme o cronograma estabelecido.
  - \[O grupo\] Desativar sistema: Planejar e executar o desligamento do sistema de processamento principal. Concluir a migração total e desativar este sistema em fevereiro.
  - \[O grupo\] Desabilitar MDO: Remover a funcionalidade de criação manual de leads no MDO. Assegurar que a equipe de operações utilize as novas ferramentas disponíveis no portal.
  - \[Tatiana Nogueira\] Validar acesso: Verificar se a equipe de operações possui acesso autorizado ao portal. Avaliar se existem restrições que impedem o uso das funcionalidades atuais.

  
  

### **Detalhes**

**Reestruturação de Pessoas e Alocação de Equipes**: Tatiana Nogueira discute a estrutura de times e a alocação de pessoal para iniciativas complexas, destacando que movimentações de pessoas devem ser definitivas em vez de empréstimos temporários para garantir a conclusão das entregas ([00:00:01](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.59q9o9vrahnu)) ([00:00:46](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.480bj54kl69g)). Tatiana Nogueira aponta que Marcelo tirará licença paternidade em algum momento e sugere conversar com Ronaldo para alocar Leonardo, cuja movimentação não atrapalharia a operação por ter acabado de retornar de home ([00:00:46](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.480bj54kl69g)) ([00:01:39](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.kuvuw0vkawdk)). Para aprimorar a eficiência, Tatiana Nogueira propõe unificar o time de orquestração, mantendo o escopo estruturado para reestruturação e cobrança com etapas dedicadas ([00:01:59](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.fgk7in5hicct)).

-----

**Roteiro de Primeiro Trimestre e Débitos Técnicos de Fluxo de Trabalho**: Tatiana Nogueira apresenta o roteiro do primeiro trimestre, incluindo a adição de reposse e o tratamento de débitos técnicos acumulados após a migração ([00:01:59](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.fgk7in5hicct)). Tatiana Nogueira identifica um problema com a bifurcação do time que gerou duas esteiras separadas de orquestração, forçando a duplicação manual de novas etapas e gerando inconsistências na edição de dados ([00:02:48](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.k4ycbbebtkyx)). Como resolução, Tatiana Nogueira concorda em incluir a migração de PQ diretamente no roteiro para padronizar os fluxos ([00:04:00](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.il2dk8b09w2r)).

-----

**Migração de Arquitetura e Desligamento do Sistema Central**: Tatiana Nogueira aborda a modernização da arquitetura de crédito, explicando que PQ ainda opera no sistema central devido a dependências de pontuação e política ([00:04:21](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.9al6rqiykg2g)). Tatiana Nogueira destaca que o sistema central é atualmente utilizado para fazer a divisão de tráfego, estabelecendo como meta o desligamento completo dessa dependência ([00:04:45](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.c5s2wsgwjfxm)). A migração de PQ está agendada para 11 de janeiro, utilizando estratégia de suporte, com a virada definitiva e o desligamento total previstos para fevereiro, período em que a plataforma MDO também atingirá cem por cento de independência ([00:05:06](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.xcuyfgnexxlg)) ([00:09:12](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.pqk65c395amx)).

-----

**Gestão de Leads e Operações no Portal**: Tatiana Nogueira discute uma descoberta imprevista de que o time de CX utiliza MDO para liderar operações sem mapeamento prévio, gerando criação manual de leads no portal de operações ([00:06:13](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.otkg1n7bh5ws)) ([00:08:52](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.u4k1odf24rz0)). Tatiana Nogueira argumenta que, em vez de criar novas funcionalidades no portal para sustentar essa prática, a equipe deve corrigir as causas raiz, permitindo que clientes alterem ofertas diretamente no aplicativo ([00:07:17](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.e4egw6cgvlsl)). Tatiana Nogueira determina que a funcionalidade de criação manual de leads no MDO seja eliminada em fevereiro para viabilizar o desligamento definitivo do sistema legado, utilizando janeiro apenas como período de transição protegida ([00:08:32](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.bpifmysgfmpv)) ([00:09:12](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.pqk65c395amx)).

-----

**Acompanhamento de Parcerias e Conclusão do Plano**: Tatiana Nogueira relata que a integração com o parceiro da Vivo foi ativada e atingiu cem por cento de funcionamento, com monitoramento programado para a semana atual ([00:09:40](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.njyhyjz4me6m)). Tatiana Nogueira esclarece que a camada de aquisição opera majoritariamente por parâmetros, onde noventa e sete por cento dos leads seguem o fluxo padrão e apenas três por cento exigem ajustes externos no portal B2B ([00:10:03](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.w88746jbhhbr)). Por fim, Tatiana Nogueira confirma que seguirá com o planejamento apresentado, aguardando eventuais alterações dos participantes e combinando contatar Ronaldo para viabilizar a alocação de Leonardo ([00:11:30](https://docs.google.com/document/d/1qJv90R3OjriZNDiXpb3_2tqnyhzJxTWatUF0zPFzihw/edit?ouid=108913238464406425154#heading=h.c5u7f3z5whnb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=scA8wiwA8AkAPg1Ma2i7DxIUOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 8, 2026

## **Planejamento Squads - Q1'27 - Transcrição**

### **00:00:01**

  

**Tatiana Nogueira:** Idealmente é que tá beleza. Pode falar aqui. Depois a gente fala mais assim, esquece. Idealmente eu preferiria que fosse para alguma coisa de eh reestruturação, tal que tivesse conectado com contexto de Não, acho que para reestruturação a gente tá bem, tá bem. É isso que vai apuntar. Se trata dentro. Beleza, a gente pode.

  
  

### **00:00:22**

  

**Tatiana Nogueira:** Rodrigo, posso dar minha opinião desses times? É porque manteria a diretriz do Ricardo. A gente precisava de umesso. Sim, mas aí assim a gente tá tentando trabalhar com a pessoa internamente para isso. Ah, tá bom. Beleza. Mais eh que fica ali olhando collections. Marcelo lá, né? Ah, tem Marcelo, mas a Marcelo é bem dividida, viu?

  
  

### **00:00:46**

  

**Tatiana Nogueira:** E falando em Marcelo, Marcelinho vai ser de sensa paternidade em algum momento aqui. Não sei. vai a modernização de negociação de ponto a ponta e formada a estrutura que eu é assim e eh só que movimentação de pessoas aí até parte de empresários a gente tem que ver eh de movimentar a pessoa e talvez não é só emprestada, sabe?

  
  

### **00:01:19**

  

**Tatiana Nogueira:** deveria ser movimentar direto, porque eh para mim não faz pegar alguns temas complexos assim, se aventurar lá em todoor do contexto, ficar duas, três semanas e depois não, a gente vai fazer pessoa preciso da pessoa de volta, sabe? A gente precisa pegar levar pessoas que façam sentido, que termine a iniciativa, né? E não que só ajude inicialmente para avançar, né?

  
  

### **00:01:39**

  

**Tatiana Nogueira:** Assim, ó, falando para desenho, três em cada três em cada. É, na verdade eu não tenho Marcelo também. Daíção, qu assim para dezembro, então a gente pode falar com o Ronaldo hoje já e ver se dá para pôr alguma pessoa ali. Eu acho que deve dar ali o Leonardo provavelmente que ele acabou de de home, tá pegando su texto.

  
  

### **00:01:59**

  

**Tatiana Nogueira:** Eh, então acho que não atrapalharia. E aí para que daí acho que é o exercício que vocês vão ter depois ali para o que eu queria trazer para vocês é orquestration cul na minha visão daria para unificar o time, ter menos pessoas que aí eu não sei onde que faz sentido alocar essas outras pessoas. Estruturação, reestruturação e coléos para mim eh o escopo tá bom, eu teria algum step mais dedicado ali.

  
  

### **00:02:24**

  

**Tatiana Nogueira:** Eh e aí são essas iniciativas que eu coloquei como Q1. Então, tipo, que nem você falou, puls a parte de eh de como é que é o nome? De é de repossession, né? Eu não coloquei, é para pôr aí. Beleza, vamos alinhar. Eu coloco e aí a gente reflete ali, eh, traz as pessoas de que estavam em administration para cá, por exemplo.

  
  

### **00:02:48**

  

**Tatiana Nogueira:** Era mais isso. Eu queria compartilhar com vocês o roadmap de Q1 e aí depois vocês trazerem ali como que vão ficar os times, tá? É só um ponto aí ali, tá? A gente tem dois débitos técnicos que a gente precisa matar ali assim que finalizar a migração. Eh, um deles é a gente tem que unificar a workflow, a a orquestração de top dos outros ali com o forte long.

  
  

### **00:03:12**

  

**Tatiana Nogueira:** Hoje o timeou bifocou e criou criou duas esteiras. Aí o que acontece quando eu coloco alguma coisa na esteira, eu tenho que colocar nos outros também, né? Mas como unificar? É, a galera tem que cificar, tem que ser um bicho workflow, porque o workflow ele ele é ex ele é muito similar com o work, né?

  
  

### **00:03:31**

  

**Tatiana Nogueira:** É, é, na verdade é o workflow de de Autock, não workflow de first flow top, algumas coisas um dia, mesma coisa. Então, deixa eu tirar uma dúvida, porque pra negociação a gente tá criando workflow de negociação, tá errado. Tem que ver ali, mas assim, a princípio deveria ser o mesmo workflow com variações, porque isso eh isso vai começar a esbarrar na gente, porque o seguinte, ó, colocamos uma etapa XPTO, ah, só habilitamos ela em first low,

  
  

### **00:04:00**

  

**Tatiana Nogueira:** não, já já tá acontecendo isso, por exemplo, a edição de dados ali, a gente tá fazendo tudo para ano, não tá refletindo quarta qu Sim. Aí é, aí a gente começa a ficar nesse nesse fluxo aí, sabe? Uhum. Tá, é, ficou ruim, né, mano? É que eu não sabia que tinha essa possibilidade ficar. Tá bom, vou colocar esse item que eu acho importante, então que é meio que migrar PQ, né?

  
  

### **00:04:21**

  

**Tatiana Nogueira:** Também é na mesma linha. Migrar, é que a modernização da arquitetura tá a partir de crédito, né? Então a PQ ainda tá na arquitetura legada. Conta experiment eh por que a PQ está na arquitetura? que não eh na verdade é existe um misto ali entre dependência com có, né? Dependência com có e dependência com com a política.

  
  

### **00:04:45**

  

**Tatiana Nogueira:** Então assim, a política é relativamente fácil da gente a PQ tá rodando ainda no corpo. A PQ roda no corpo ainda, certo? A gente a gente poder dividir, né? Por causa que tem uma dependência ali de bforcing prest antiga, a gente precisa rodar no corpo porque senão consigo fazer bif. Vocês estão usando o core para fazer o split.

  
  

### **00:05:06**

  

**Tatiana Nogueira:** É para fazer o split, né? E aí isso. Só que a hora que a gente ligar 100% aí a gente deveria essa parte desligar. Tem que ligar tem que desligar o corvo. Eu eu acho que tem que ser uma meta em algum lugar no rmap que é desligar o corvo, tá? Ou a migração por, né?

  
  

### **00:05:24**

  

**Tatiana Nogueira:** E tá prevista pro dia 11 de janeiro. Tudo rolar o tap. Vai tudo rolar o tapado. Só que aí tem que migrar aí é un migrata. Aí a gente migra ela e desliga tudo. Aí seria ali em fevereiro. Isso. E o MDO também de repente o MDO. O MDO em parte sim.

  
  

### **00:05:48**

  

**Tatiana Nogueira:** Em parte não, porque parte dele ainda roda no Rob. Ah, não, mas para alto para alto já não deveria ter nada. de tá mesmo, mas eu não sei se tem que desenvolver alguma. A questão é que a mesma plataforma e o home é o mesmo code bas. Tudo bem não usar nada do mdo não.

  
  

### **00:06:13**

  

**Tatiana Nogueira:** Isso vai acontecer qual fevereiro também. Quando virar 100% ninguém mais precisa usar MDO. É fevereiro, porque assim, janeiro a gente ainda vai, mas tem um foro. Hoje a gente descobriu uma discussão hoje o pessoal de CX seria lead de top pelo MDO e a gente não sabia. tá mapeado. Não, eu acho que esse é um ponto que aí, então aquele engenheiro que evente é um ponto bom de lo que e a gente não criou para a possibilidade de criar pelo de operações.

  
  

### **00:06:51**

  

**Tatiana Nogueira:** Criar, é, talvez não. Eu eu gostaria que a gente não tivesse porque às vezes não precisa direcionar vai assim, óbvio, na hora que você fala que são x não tem que ter o mundo vai acabar, tem que ver. Eu acho que a gente precisa entender qual que é o percentual, quantos dias eles criam, por eles criam, de repente eles vão falar assim: "Ah, eu crio o lead porque sei lá, vou chutar".

  
  

### **00:07:17**

  

**Tatiana Nogueira:** cliente não tava conseguindo mexer na simulação no aplicativo, então não precisa criar o lead, tem que possibilitar que o cliente mexa na segundação aplicativa, porque tem muita feature que existe hoje, não é porque precisa, é algum erro na jornada ou falta de fat é histórico antiga também, gente. A história fica tem quem quer mexicar à vez um respiro só e é só a questão é que assim se se a gente não corrigir a causa raiz as pessoas vão falar tá mas a gente até começar falou

  
  

### **00:07:49**

  

**Tatiana Nogueira:** ah e a gente precisa dar feature para criar lead no portal de operações daí ah para quê aí fal não, porque tem casos de cliente que a gente conversa que ele quer mudar a oferta, a gente não consegue mudar. Falei: "Então é editar se você precisa". Ah, é daí, então tá bom, você vai conseguir editar. Então eu não criei essa feature de criar lead no portal de operações.

  
  

### **00:08:10**

  

**Tatiana Nogueira:** Talvez não precise, a gente só precisa garantir que tudo que eles fazem, por que que eles estão criando o lead de top? A gente vai ter outros features dentro do portal que vão suprir essa necessidade, porque senão depois, ah, não consegui originar, não sei quê, pá, pá, é porque não tem. Enquanto eles tiverem criando criando o portal, a gente também não mata um corte no meu entendimento.

  
  

### **00:08:32**

  

**Tatiana Nogueira:** Sim, pelo consegue liar o corpo. A gente não consegue. É isso. Então, talvez a gente tenha também que programar direitinho, matar essa feature no MDO. Uhum. E aí eles passam a atuar com as faturas que tem no portal. A gente só precisa ver se tem. É, eles não devem ter nem acesso ao portal.

  
  

### **00:08:52**

  

**Tatiana Nogueira:** Vou ver. Esse é governo, sabe? É. E aí por que que tá na discussão do top de R$ 1? Ah, tá. E esses leads de top que criam manualmente, se tivesse CD no funciona? Não, não. É não, porque não MDO não dá. A gente avisa com eles, inclusive no L do topo de R$ 1. Ah, não, a gente cria esses vídeos.

  
  

### **00:09:12**

  

**Tatiana Nogueira:** A gente falou, tá bom? Qualquer coisa CB não vai funcionar. E ainda corre o risco de baixar o ban e d corre o risco de dar muito ruim. É. E aí na a gente colocou fevereiro porque a gente vai usar o fall em em janeiro como uma estratégia para não impactar a originação, mas aí eh fevereiro a gente desligaria de e aí é 100% nova arquitetura.

  
  

### **00:09:40**

  

**Tatiana Nogueira:** Então eh pequada eh sem, né? precisar mais. Uhum. É o plano. P não tem nada. Acho que não. A gente ligou ontem para o parceiro lá da Vivo, tá 100% e aí a gente tá vai acompanhar agora essa semana se vai entrar, se vai rodar direitinho. Eu acho que não vai ter problema.

  
  

### **00:10:03**

  

**Tatiana Nogueira:** Mas é porque eu acho que a maior diferença quando a gente fala de parcerias não tá na jornada do período. Tem uma camada período que tá em acquisition. Essa camada de acquisition não foi organizada. maior trabalho, se a gente fosse mexer em algo que na minha visão é Uhum. Envolveram lá, né? Eles desenvolveram.

  
  

### **00:10:25**

  

**Tatiana Nogueira:** Não sei se tem alguma coisa mais para ser desenvolvido. É isso que a gente quer pegar agora com com teste desse parceiro, porque em teoria é um parâmetro no lead, né? O BB, o Bitb é é um parâmetro, é 97% dos leads é a esteira de Bub, tá? normalmente ali quer dizer queira de de Alex já tem eh existe 3% da dos leades que precisam de ajuste, mas é no portal de B2B aí.

  
  

### **00:10:55**

  

**Tatiana Nogueira:** Não sei se o time já fez, porque o parceiro entra lá para fazer o pró documentos, fazer alguma coisa direto via portalum, né? Ou seja, eh é o a interface do do backofice externa. Uhum. Então assim, não é não é não é na modernização, é mais é talvez permite col, tá? O restante é é parâmetro só é um parâmetro application e já já vem só para mas não é muito diferente a gente também vai fazer

  
  

### **00:11:30**

  

**Tatiana Nogueira:** top quando chegar no top é isso que você muda Sei se pramos para analisar em teoria aqui mesmo, tá? Mas é isso, tá? Daí eu vou seguir com esse plano e aí se tiver alguma mudança ali de vocês tiverem o nome a gente aguarda ansiosamente, tá? Eh, eu eu vou falar com o Ronaldo aí você aí depois você já pode procurar. Eu sugiro o Leonardo, ele acabou de chegar de home, então não tá preciso. Aí você vê qual que é o melhor cenário, tipo assim, em algum outro

  
  

### **A transcrição foi encerrada após 00:12:37**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr