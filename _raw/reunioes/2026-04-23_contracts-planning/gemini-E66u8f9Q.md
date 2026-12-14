# ð Observações  

 abr. 23, 2026

## \[Contracts\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=a2NuNnJ1aDczcjhhY2IwZGxrZnZybmZiZnFfMjAyNjA0MjJUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?usp=drive_web&tab=t.2kbjqhtdx4lr) 

  
  

### Resumo

O time de contratos finalizou o orquestrador e a migração para elites, concentrando-se na API ClickSign 3.0 para assinatura automática e no redesenho do fluxo com monitoramento de contratos assinados.  
  
**Orquestrador e Migração de Componentes**  
A equipe finalizou a 1ª entrega do orquestrador de contratos com adaptação a padrões de auto equity e concluiu a migração de componentes para elites. O cancelamento de contrato também foi totalmente implementado na semana inperson.  
  
**Implementação da ClickSign 3.0**  
A equipe está implementando a API 3.0 da ClickSign para habilitar a assinatura em tela e a funcionalidade crítica de assinatura automática de contratos. A funcionalidade de assinatura automática é crucial para viabilizar a quitação de dívidas de cartão não pagas.  
  
**Redesenho do Fluxo e Monitoramento**  
O redesenho do fluxo de geração de contrato será implementado para tornar o componente contracts mais flexível, permitindo que as BUs informem o template desejado via ID. Também foi definida a necessidade de implementar o monitoramento de contratos assinados para controlar o volume por produto.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Criar História: Criar história para monitoria de contratos assinados. Detalhar produtos e regras de aceitação da Credit.
  - \[Henrique Luiz Sousa, Maicon Barbosa Fiuza, Renata Dias Batista\] Revisar RFC: Analisar RFC aberta sobre redesenho do fluxo. Observar mudanças na estrutura, como tela de revisão não chamar backend.
  - \[Guilherme Malinski\] Criar Iniciativa: Criar iniciativa separada para redesenho de fluxo.
  - \[Guilherme Malinski\] Agendar Reunião: Marcar reunião na próxima semana. Refinar escopo da tarefa de redesenho.

  
  

### Detalhes

  - **Discussão Pessoal e Retorno ao Trabalho**: Henrique Luiz Sousa reportou que estava quase em dia com as leituras e finalizando a revisão dos projetos, indicando seu retorno ao trabalho. Renata Dias Batista compartilhou uma breve história sobre seu cachorro, Kakaroto, e como escolheu o nome, mencionando que a próxima ideia de nome para um cachorro é "Guilhermo", que foi encurtado para "Guismo" ([00:00:00](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.4ktithgqxeiv)) ([00:04:38](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.10a4sy19c3yk)). Guilherme Malinski chegou à reunião, mencionando ter se cansado ao subir para buscar o mouse ([00:05:24](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.j00fn9d6edu)).
  - **Atualização de Progresso de Projetos**: Guilherme Malinski iniciou a revisão dos projetos, destacando que a primeira entrega do orquestrador de contratos foi finalizada, evoluindo para se adaptar a padrões de "auto equity". Eles também concluíram a migração dos componentes para \`elites\` e finalizaram a implementação do cancelamento de contrato na semana \`inperson\` ([00:06:15](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.uxad508d0y3u)).
  - **Migração da API ClickSign 3.0 e Assinatura Automática**: A equipe está atualmente implementando a API 3.0 da ClickSign para substituir a versão 1.9, o que permitirá o uso da funcionalidade de assinatura em tela e possibilitará a implementação da assinatura automática de contratos ([00:07:37](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.tqvjsx2tgdhj)). A funcionalidade de assinatura automática é crucial para o time de Cartões, pois viabiliza a quitação de dívidas de cartão não pagas e a criação de um aditivo no contrato principal do cliente para vincular a dívida a um fundo ([00:14:24](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.kxlrt0fr50q1)). Renata Dias Batista estimou que a conclusão da implementação da API 3.0 levará cerca de três a quatro dias, uma vez que as subtarefas restantes são mais rápidas ([00:13:20](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.syksac1m3kv)).
  - **Implementação de Monitoramento de Contratos Assinados**: Foi levantada a necessidade de monitorar contratos assinados devido a uma grande divergência de contas CreditAS na ClickSign ([00:07:37](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.tqvjsx2tgdhj)). O monitoramento seria implementado usando a estrutura de dados interna para gerar visualizações, como um \*quick ring\*, com o objetivo de controlar o volume de contratos por produto (consignado e esteira de \*auto equity\*), o que ajudará na gestão de gastos e na identificação de problemas ([00:09:04](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.4bn9rnqyroy8)) ([00:13:20](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.syksac1m3kv)). Natan Rodrigues De Oliveira confirmou que a ideia é usar as estruturas internas e que eles focam na originação (que utiliza a conta \`loan restructoring\`) onde o volume é maior, sugerindo que outras contas poderiam ser classificadas como "outros" por enquanto ([00:10:20](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.688x7ogxr4kg)).
  - **Redesenho do Fluxo de Geração e Assinatura de Contrato**: O redesenho do fluxo é uma iniciativa para tornar o componente \`contracts\` mais flexível, permitindo que as Unidades de Negócio (BUs) informem qual \*template\* de contrato desejam usar, em vez de o \`contracts\` buscar e gerenciar as regras de negócio de cada BU ([00:16:40](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.s9774wxoxtvx)). Natan Rodrigues De Oliveira reforçou que o \*template\* será cadastrado pela equipe e a BU usará um ID para referenciá-lo ([00:19:04](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.96kcvnndgct9)). Para esta reestruturação, Natan Rodrigues De Oliveira pediu que o time revise uma Request for Comments (RFC) em aberto, pois há mudanças importantes, como a tela de revisão de contrato que não chamaria mais o \*backend\* da equipe, visando também adequar os \`contracts\` às Architecture Decision Records (ADRs) da Fintech ([00:20:01](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.wp3yzf0p679)).
  - **Funcionalidades de Reenvio e Detalhamento de Erros de Contrato**: Como parte do redesenho, está sendo planejada a funcionalidade de reenvio do contrato, permitindo que o canal de comunicação (SMS ou e-mail) seja escolhido ([00:21:00](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.7dht58b2mkzf)). Outra necessidade identificada é a de detalhar os motivos de cancelamento e rejeição de contratos, pois atualmente a BU precisa acionar a equipe para entender erros específicos, como dados incorretos ou rejeição por fraude ([00:22:04](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.s3gumf6k95w9)).
  - **Desenvolvimento do Módulo Backoffice (MDO)**: O time de \`contracts\` é responsável por criar uma aba dentro do novo MDO (portal de operações) que incluirá funcionalidades essenciais para o analista de formalização, como gerar, cancelar, reenviar e visualizar o PDF e o \*status\* do contrato, incluindo o motivo de cancelamento ([00:24:16](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.vjowwnq2x1ep)). Este módulo visa auxiliar o analista em atividades pontuais sem que precisem de contato direto com o cliente, e o escopo exato do que o analista precisará está sendo refinado ([00:25:20](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.34wfx6alogxe)).
  - **Planejamento Estratégico e Próximos Passos**: Guilherme Malinski expressou que a equipe está trabalhando muito rápido, o que o levou a planejar com antecedência o \*roadmap\* para os próximos dois meses, buscando novas ideias e visão estratégica, como a possibilidade de edição de contratos existentes em vez de cancelamento e geração de um novo ([00:26:30](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.qoygti3ainx7)). A equipe planeja se reunir na próxima semana para refinar o escopo do redesenho do fluxo de geração e assinatura de contrato, após a aprovação da RFC ([00:28:42](https://docs.google.com/document/d/1heBy-VjNUhSVLXVshY753EKeQCz7gRG0KFbE66u8f9Q/edit?ouid=108913238464406425154#heading=h.p2gxlsz4870w)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=vdyAVYrWosdpKOWRVSrODxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 23 de abr. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** M. E aí, Henrique? Boa tarde.  
**Henrique Luiz Sousa:** Boa tarde. Tudo bem? Como é que  
**Maicon Barbosa Fiuza:** Tudo bem? Tudo bem,  
**Henrique Luiz Sousa:** tá,  
**Maicon Barbosa Fiuza:** certo. Você como que tá essa volta aí? muita coisa para ler  
**Henrique Luiz Sousa:** cara?  
**Maicon Barbosa Fiuza:** ainda.  
**Henrique Luiz Sousa:** Já acho que já consegui ler tudo pegando. Agora só tô finalizando aí. revisão do do dos projetos aí de como que estão as coisas,  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** mas acho que já tô já tô quase em dia. Aí  
**Maicon Barbosa Fiuza:** Boa. E aí, R?  
**Henrique Luiz Sousa:** Renata,  
**Maicon Barbosa Fiuza:** Tudo bem?  
**Henrique Luiz Sousa:** tudo bom? Eu tava, Renato, eu tava lendo o o Slack e aí eu vi você mandando que o Kakaroto foi no veterinário. Que cacaroto é seu cachorro, cara.  
**Renata Dias Batista:** Meu cachorro não é?  
**Henrique Luiz Sousa:** Muito bom o nome do seu cachorro.  
   
 

### 00:03:58

   
**Henrique Luiz Sousa:** Gostei.  
**Renata Dias Batista:** É muito bom. né? Eu fico falando que eu não consigo falar, sabe? Meu cachorro fez não sei o que. Eu chamo ele de cachorro,  
**Henrique Luiz Sousa:** É,  
**Renata Dias Batista:** né? Chamo de que carofo, mas é é todo mundo conhece o que é carofo.  
**Henrique Luiz Sousa:** é, é legal.  
**Renata Dias Batista:** Ele é doidinho da cabeça agora mesmo. Ele tá ali brincando de bolinha porque todo dia antes de comer ele vai lá, brinca de bolinha, leva a bolinha perto da vasilhinha, brinca ali e come. Não sei que essas manias dele que tem. Parece doido.  
**Henrique Luiz Sousa:** Ah,  
**Renata Dias Batista:** Mas é o nome.  
**Henrique Luiz Sousa:** que legal.  
**Renata Dias Batista:** Na verdade eu escolhi o nome até achar o cachorro que tinha cara de cacaroto, sabe?  
**Henrique Luiz Sousa:** Ah, foi primeiro nome, aí depois você foi na pesquisa do  
**Renata Dias Batista:** Eh, sim.  
**Henrique Luiz Sousa:** cachorro.  
**Renata Dias Batista:** Aí eu fui procurar, aí achei uns cachorrinhos e tal, falei assim, ó, esse aqui. Mas não tinha cara de cacar, sabe?  
   
 

### 00:04:38

   
**Renata Dias Batista:** Era cachorrinho fofo que eu teria, mas ainda não tinha cara de cacar. E todo nome que eu escuto, senão daria um nome bom para cachorre. Aí agora eu tô com o nome de de Guismo agora.  
**Henrique Luiz Sousa:** Aham.  
**Renata Dias Batista:** Agora vou ter que arrumar outro cachorro e vou poder colocar Guismo.  
**Henrique Luiz Sousa:** Guismo, né?  
**Renata Dias Batista:** É.  
**Henrique Luiz Sousa:** Guismo.  
**Maicon Barbosa Fiuza:** Tem que mandar uma foto,  
**Henrique Luiz Sousa:** Quem é o Guismo? É do o do Avatar lá ou não?  
**Maicon Barbosa Fiuza:** garoto.  
**Renata Dias Batista:** Não, esse é uma série que eu tô assistindo que era dos vampiros, como é que é que fazemos nas sombras. E aí tem um mordono lá que chama Guilhermo.  
**Henrique Luiz Sousa:** Eh,  
**Renata Dias Batista:** E aí cada dia eu chamei de um de um diferente. Começar a chamar de guismo. Falei: "Esse aí foi bom guismo, sabe? Soa bem carota soa bem.  
**Henrique Luiz Sousa:** nossa, da onde que eu tirei avatar?  
**Renata Dias Batista:** Ah, mas deve ter alguém parecido. Será que não?  
   
 

### 00:05:24

   
**Henrique Luiz Sousa:** Eh, deixa eu ver, eu tô até procurando aqui, mas eu acho que eu vi em algum anime Guismo, cara. Sei lá.  
**Renata Dias Batista:** Mas ainda acho que  
**Henrique Luiz Sousa:** Ó, legal.  
**Renata Dias Batista:** Guis que  
**Henrique Luiz Sousa:** Mas depois mostra um uma foto do cacaroto aí que eu fiquei curioso agora  
**Renata Dias Batista:** acabar de comer ele 2 segundos já e já vem de cola.  
**Henrique Luiz Sousa:** de  
**Renata Dias Batista:** Aí vai no banheiro. Aí tem todo a rotina, né? Vai no banheiro aí volta.  
**Henrique Luiz Sousa:** Uhum.  
**Renata Dias Batista:** Mostra para vocês que coisinha fofa. E aí ele vira aqui no colo. Normalmente vocês iam dar sorte, sabe? Cadê o catar? Só levanta. Senta aqui. Mas agora tá no horário errado.  
**Guilherme Malinski:** E aí?  
**Renata Dias Batista:** Olá,  
**Maicon Barbosa Fiuza:** E aí, Yeah.  
**Renata Dias Batista:** tudo bem?  
**Guilherme Malinski:** Bom,  
**Henrique Luiz Sousa:** Não.  
**Guilherme Malinski:** ô demora. Fui lá pegar meu mouse que chegou aí. Nossa, aqui é uma subida. Tá cansado.  
   
 

### 00:06:15

   
**Henrique Luiz Sousa:** Não.  
**Guilherme Malinski:** Boa. Deixa eu compartilhar a tela aqui. Tá todo mundo aí já tá aí?  
**Maicon Barbosa Fiuza:** Daí falou que tá meio lentinho o computador dele que tá rodando o negócio, mas aí tá tá aí.  
**Guilherme Malinski:** Tá bom. Pa. Então, só paraarmos como estamos. Não liga para essa anotação aqui que ela tem a ver com esse aqui.  
**Henrique Luiz Sousa:** Ча.  
**Guilherme Malinski:** Depois eu vou a gente vai refinar também, mas a gente já finalizou aquela primeira entreguinha do orquestrador de contracts lá, que ela surgiu com uma ideia, ela acabou virando outra que era mais para adaptar algumas coisas ali de alto equot. Até aqui, cara, eu tô pensando até em estender ela um pouco porque a gente atuou na semana do inerson em algumas coisas aqui também até para contabilizar o nosso esforço aqui, tá? Ela tinha a ver com orquestrador, mas a gente acabou usando ela para fazer outras coisas aqui. Aí a gente terminou a migração dos componentes para elites ainda. Essa semana aqui a gente já finalizou essa migração. A gente ainda, ah, deixa eu falar do outro aqui. A gente finalizou também o impante de cancelamento de contrato lá na semana do imperson.  
   
 

### 00:07:37

   
**Guilherme Malinski:** Ele tá super funcional, a gente até testou com alguns casos para usar. Agora a gente tá na implementação da API 3.0 da ClickSign, porque hoje a gente tá na 1.9, se eu não me engano, a gente tá migrando para 3.0 para conseguir utilizar a assinatura em tela e outros produtos também, caso a gente queira, tá? Que daí eu até falei com a Iana da Clix lá, ela falou que tem uma feature que a gente vai fazer, vou até pôr ela aqui, que é a assinatura automática. amarelo também. Eu tô deixando amarelo tudo que ainda falta criar alguma coisa, algum spike, algum épico ali, tá? Beleza? Aí tem um um cara aqui que eu até falei com a Natã, que daí a gente pode trazer aqui para eu vi que a gente tá meio quase sem tarefa ali para fazer, que é essa monitoria dos contratos assinados. Essa daqui surgiu uma necessidade que a Nalu e o Mau trouxeram pra gente, que lá na ClickSIn a gente tem uma divergência muito grande de contratos que a gente tá assinando de várias e várias contas diferentes da Credit. Então tem eh conta lá de de Legal, tem conta lá que é da Creditas Tec, acho, sei lá, umas contas que a gente já nem existe mais e ainda tão usando a fatura lá da Clixi.  
   
 

### 00:09:04

   
**Guilherme Malinski:** Eles estão fazendo um levantamento para ficar mais fácil de gerir o aumento de cada BU que tá gerando o contrato, aonde tá acontecendo esses aumentos, tá? O NAT até participou, eles compartilharam uma tabela onde tem todos esses gastos, os números lá também. E aí, até pra gente já começar a ter um pouco mais de controle de comprax, surgiu a ideia da gente criar um monitoramento dos produtos que já passam por aqui por comprax, que é consignado, antiga esteira de auto. E vai vir a nova esteira de alto também pra gente ter bem definido isso daqui aqui pra gente conseguir passar lá para maçã, que agora que vai cuidar dessa frente é o maçã, para ele conseguir sempre saber se alto teve um maior volume, se conseguir nada que teve um maior volume para sempre bater lá com as bases que eles estão usando para validar esses contratos, tá? Então isso daqui ainda falta criar ali a história. Vou criar uma história mesmo, não precisa ser um épico porque é coisa pequena aqui no geral. e vou detalhar aqui quais são os produtos e quais as regras ali que a Critin aceita e a partir do momento do contrato assinado e é o detalhe tudo isso na história. Fala aí, Henrique.  
**Henrique Luiz Sousa:** A ideia é é extrair isso dentro da click sign ou a gente pode pensar em usar tipo a nossa estrutura de de dados aqui para ter essas visualizações, tipo um quickite,  
   
 

### 00:10:20

   
**Guilherme Malinski:** Pode ser a nossa estrutura.  
**Henrique Luiz Sousa:** por exemplo.  
**Guilherme Malinski:** Fala, Nat. Fala aí.  
**Natan Rodrigues De Oliveira:** Não, boa. Eh, o que eu tava, o que eu tava planejando é usar nossas estruturas, até porque nessa reunião, né, Guil, pode até me corrigir se eu falar alguma coisa errada. O o pessoal da Clicks comentou que o a cobrança vem em cima do documento finalizado. Então, se o documento foi expirado ou se todos eh assinaram, aí sim que cobra, né? Então, como a gente já processa naturalmente quando o documento é finalizado, porque a gente entende que a assinatura foi feita, eh, então ficaria até um pouco mais fácil. O único ponto ali é outra outros serviços utilizam o SGM, tá? E aponta pra mesma conta que a Loan Restructor, aquela LRT, né, Gu? Eh, a gente não conseguiria contabilizar elas porque a gente só tem domínio aqui sobre o contrato, sobre contracts, né? Mas eu entendo que a nossa volumetria é bem maior, porque o que passa lá por FOPS geralmente é Reneg, né? Então é alguma alteração de data, coisas desse tipo, são coisas poucas.  
   
 

### 00:11:25

   
**Natan Rodrigues De Oliveira:** O que a gente faz aqui é originação de fato, então a gente ocupa muito mais eh cota do que eles, né?  
**Henrique Luiz Sousa:** A princípio eles poderiam até ficar como outros, alguma coisa assim, enquanto a gente estuda uma forma de de diferenciar depois os fluxos.  
**Guilherme Malinski:** Aí um ponto sobre esse outros, a própria Click Science eles têm lá, tá? Como eles mesmos extraírem qual conta tá solicitando uma geração de contrato e qual gerou uma fatura. Eles listaram mais de 10 contas da Creditas que geram um contrato e recebem uma assinatura.  
**Henrique Luiz Sousa:** Sì.  
**Guilherme Malinski:** muita coisa mesmo. E aí, tipo, acho que mensalmente tava papo de 1 milhão de contratos assim sendo gerado, sabe? Era muita coisa mesmo. E se a gente olha para alto al auto equity, principalmente, acho que a gente tem 8.000 pagos, sabe? Alguma coisa assim. Então é bem pouco assim no geral, é só para alta ali, né? olhando pro mês fechado. Enfim, tem top, tem outras coisas que pode aumentar um pouco.  
**Henrique Luiz Sousa:** O SGM gerencia essas 10 contas diferentes.  
   
 

### 00:12:32

   
**Henrique Luiz Sousa:** É, todas as criações passam por ela.  
**Natan Rodrigues De Oliveira:** A gente manda só,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** a gente manda só para uma conta que é a loan restructoring.  
**Henrique Luiz Sousa:** Man,  
**Natan Rodrigues De Oliveira:** Aí nela tem tanto os contratos de originação quanto as renegs que Finops faz.  
**Henrique Luiz Sousa:** boa.  
**Natan Rodrigues De Oliveira:** As outras contas eu acho que aí são outra outros outros meios aí, né? falou lá de H.  
**Henrique Luiz Sousa:** Produtos ou fluxos, né?  
**Natan Rodrigues De Oliveira:** É,  
**Guilherme Malinski:** É legal. usa muito lá, pelo que eu vi também. Aí acho que já não passa. Eu não sei.  
**Natan Rodrigues De Oliveira:** já não  
**Guilherme Malinski:** Tem outras estruturas que a galera parece que solicita manualmente,  
**Natan Rodrigues De Oliveira:** passa.  
**Guilherme Malinski:** eu não faço ideia. Enfim, tem até um portal lá, se eu não me engano, na ClickS que dá para gerar um contrato lá dentro, eu acho, alguma coisa assim. Você manda lá o nome, manda algumas informações lá que precisa, um negócio assim e já gera. Não lembro. A a Naluk tinha me falado, mas enfim.  
   
 

### 00:13:20

   
**Guilherme Malinski:** Boa. E aí tem esse daqui que já dá para puxar, ele seria um quick ring aqui mais para ajudar nessa eh visualização, né, dos contratos que passam por contos produtos que forem entrando. É legal a gente ter a visão também. Então, home quando chegar, nova arquitetura de alta é bom a gente já ter essa visão também que ajuda a gente ter o controle total do quem tá entrando, qual que é o volume e até da gente identificar possível problema, tá beleza? Aí, eh, aí uma dúvida, tá? A gente tá aqui implementando essa API 3.0 da Click. Aí, ô, Renata, só uma dúvida. Eu vi lá que tem bastante tarefa ainda em subtesque. Você acha que leva mais quanto tempo para eu poder ajustar aqui esse? Esse road map que eu tô fazendo.  
**Renata Dias Batista:** Acredito que mais uns três dias,  
**Guilherme Malinski:** M.  
**Renata Dias Batista:** quatro, eh, que acontece, o essa de assinatura automática, ela já tá ali com algumas coisas ali no meio e aí acabou atrasando um pouquinho eu fazendo esse méd e tudo mais. Eh, e aí assim que eu começar as outras vai ser bem mais rápido, sabe?  
   
 

### 00:14:24

   
**Renata Dias Batista:** Mas acho que assim, ficar finalizado mesmo uns três dias máximo.  
**Guilherme Malinski:** Ô louco, então você é muito tem umas sete subtesque lá,  
**Renata Dias Batista:** Não,  
**Guilherme Malinski:** não tem?  
**Renata Dias Batista:** elas são mais mais rapidinhas.  
**Guilherme Malinski:** Ah, show de bola. Então eu deixei uma semaninha mais aqui, contando a semana da W 4 aqui, que daí aquele gapzinho de validação,  
**Renata Dias Batista:** Uhum.  
**Guilherme Malinski:** code review, a gente deixa assim. Se a gente terminar antes, eu só volto um pouquinho para trás e bota check aqui. Mas show de bola.  
**Renata Dias Batista:** Sim.  
**Guilherme Malinski:** E aí, até para dar visibilidade, essa foi uma p\*\*\* entrega sem querer para tudo, porque ela possibilita a gente puxar essa assin, cadê? Essa assinatura automática de contrato, que ela é extremamente importante para cartões, tá? cartões, como que vai funcionar um fluxo passando bem rapidamente, tá? Só para dar um contexto. E aí a gente vai puxar que a gente vai ter o braço aqui. Quando um cliente solicitar um cartão da Acreditas que agora vai ter o novo produto de cartão e esse cliente não pagar essa fatura do cartão, a gente acredita, quita essa fatura que o cartão que ele gerou no cartão e a gente faz um aditivo no contrato principal de crédito que ele solicitou.  
   
 

### 00:15:34

   
**Guilherme Malinski:** E esse novo contrato aditivo que a gente fizer é a própria Creditas que vai assinar, porque a gente tá meio que quitando uma dívida com a Pomelo, que é a fornecedora do cartão. E aí a gente tá pegando essa dívida pro contrato principal desse cliente, que é o aditivo que a gente vai fazer para ele. E aí esse contrato aditivo eu posso vincular ele pro fundo e continuar ganhando dinheiro da forma que a gente faz aqui na Creditos, tá? Então é uma estratégia bem legal ali pra gente não sair fora dos eixos ali.  
**Henrique Luiz Sousa:** Так. Всё.  
**Guilherme Malinski:** E aí essa assinatura automática só seria possível na migração paraa PI 3.0 por recomendação da Click. E o time de cartões só não puxou porque eles acharam que ia demorar muito mais tempo do que esse tempo que a gente trouxe aqui, né? Tipo, acho que era um mês e pouco lá eles falaram. E na época eles não conseguiriam puxar. E é o tempo que a gente levou aqui mais ou menos também, só que a gente já puxou antes, então já teve um p\*\*\* não entregável aqui, um p\*\*\* ganho, tá? Então a gente tendo liberado aqui a PI 3.0, a gente consegue ajudar o time de cartões puxando essa feature pra gente aqui e já dá uma baita visibilidade pro nosso time aqui, tá?  
   
 

### 00:16:40

   
**Guilherme Malinski:** Que é uma entrega legal ali de assinatura automática. E aí até para só esclarecer mais, tem uma cláusula no contrato que fala disso, tá? que a própria emissora do contrato, ela vai poder assinar quando houver uma ausência no pagamento da fatura para poder vincular no contrato principal, tá? Então aqui é só para contextualizar bem. Boa. Aí vai vir essa daqui de redesenho do fluxo de geração e assinatura de contrato, que aqui é uma oportunidade muito legal que a gente tem no componente de contracts de deixar ele o mais flexível possível. muito pensando naquela primeira de orquestração de contracts que a gente puxou aqui para se adequar nos novos padrões que a gente vai ter de engenharia, né? Então o nosso componente ele poder ser chamado no momento que quiser, a tela que eu quiser mostrar, deixar ele bem bem segmentado assim para a esteira que for usar utilizar da maneira que faz mais sentido para ela, tá? Uma um dos ganhos que são bem visíveis aqui é a gente vai se abster das regras de negócio de cada BU, que hoje cada template que as BU nos mandam é a gente contracts que busca na BU o template para gerar esse contrato. E pode ter um problema em alto, por exemplo, alto a gente vai ter esteira antiga de Forilan, a esteira antiga de top, aditivo e reestruturação.  
   
 

### 00:18:00

   
**Guilherme Malinski:** A gente vai ter a nova esteira com fchiluan, nova esteira de top aditivo. Então são cinco, seis templates só em alta. E pra gente ficar entendendo qual que é o contrato, qual que é o template que tá passando por contract, a gente meio que tá puxando a regra de negócio de alta aqui, pô, agora eu vou ter que segmentar aqui em cont. Qual que é o template que eu vou chamar para gerar? É top da nova esteira, da antiga esteira. Isso é ruim, tá? Então aqui é meio que paraa BU me falar, ó, gera um contrato que é esse template aqui. Aí ele já manda pra gente tudo bonitinho, a gente só gera aqui, que é o nosso papel de fato, fazer a geração e não se preocupar com a de negócio, tá? E aí isso aqui é muito importante para TopAP, porque geraria uma complexidade muito grande lá com o time de reestruturação e estruturação lá em Topap, tá bom? Fala aí,  
**Henrique Luiz Sousa:** É uma dúvida com relação a essa parte de template. Eu acho que eu perdi bastante coisa aí,  
**Guilherme Malinski:** Henrique.  
**Henrique Luiz Sousa:** mas eh a ideia é que o template seja cadastrado do nosso lado e eles indiquem qual template eles vão usar.  
   
 

### 00:19:04

   
**Henrique Luiz Sousa:** É isso? Ou eles vão passar o template também, não vai ser cadastrado do nosso lado. Eu vi o Natã balançando a cabeça  
**Natan Rodrigues De Oliveira:** nosso lado mesmo, tá? É exato. É assim, eles eh o hoje já funciona assim,  
**Henrique Luiz Sousa:** aqui.  
**Natan Rodrigues De Oliveira:** eles cadastram aqui do nosso lado, eles recebem um ID para referenciar esse template. Aí a gente já vai aproveitar, né? Já que já que a BU, já que o cliente tem o ID que referencia o template, eles mandam pra gente pra gente não ter que quebrar a cabeça aqui do nosso  
**Henrique Luiz Sousa:** É boa.  
**Natan Rodrigues De Oliveira:** lado.  
**Henrique Luiz Sousa:** Eles vão informar. Tá, eu quero quero esse template aqui e aí a gente segue.  
**Natan Rodrigues De Oliveira:** Isso a gente monta.  
**Henrique Luiz Sousa:** Ah, legal, legal.  
**Natan Rodrigues De Oliveira:** Yeah.  
**Guilherme Malinski:** É isso. Boa. E outro ponto é que a gente vai ter as telas orquestradas do componente de contrato para elas serem chamadas de maneiras independentes, né? Então, em algum momento eu posso exibir a tela pro cliente assinar um contrato, mas não necessariamente eu preciso exibir uma tela de que ele vai receber o pagamento em até 2 horas.  
   
 

### 00:20:01

   
**Guilherme Malinski:** Isso pode ser bem segmentado pensando no fluxo de alto fim. Lá o cliente assina o contrato assim que ele entra na esteira e ele só vai ter um desembolso propriamente dito lá no fim da esteira dele. E aí, só para trazer contexto, Autofim não tá aqui em Contrax ainda. Eles têm a própria estrutura de orquestrar direto com a Click lá, tá? Então, no momento que a gente for pensar em autofim, migrando para contract, isso já vai tá pronto, vai ser menos uma dor de cabeça, tá? que é meio que cada BU vai poder utilizar da maneira que quiser aqui o nosso template, obviamente atendendo as regras básicas, né? Passar os parâmetros, respeitar a nossa decisão de assinou, vai para tal lugar, enfim, as regras básicas vai todo mundo vai ter que se enquadrar e até mesmo a experiência, tá boa?  
**Natan Rodrigues De Oliveira:** Ô,  
**Guilherme Malinski:** E outro P.  
**Natan Rodrigues De Oliveira:** ô, Gui,  
**Guilherme Malinski:** Fala aí.  
**Natan Rodrigues De Oliveira:** posso só adicionar aqui um ponto?  
**Guilherme Malinski:** Pode.  
**Natan Rodrigues De Oliveira:** Eh, gente, para esse redesenho que o Gu comentou, tem uma R RFC em aberto ali. Eu já mandei no nosso canal, mas seria muito importante que vocês dessem uma olhada, tá?  
   
 

### 00:21:00

   
**Natan Rodrigues De Oliveira:** Porque tem bastante mudança lá, tipo, só para vocês manjarem de uma, a tela de revisão de contrato não iria mais chamar o nosso backend, tá? Para vocês terem uma noção. Então, eh, são mudanças bem importantes, bem sensíveis ali, que eu queria muito que vocês dessem uma olhada, tá? Eu já pedi pro Aurélio e pro Renato revisarem também, porque a ideia é a gente fazer esse redesenho, né? eh essa reestruturação, mas também adequar contracts às ADRs da Fintec, porque a gente tá bem distante do que é hoje o padrão aqui, tá? Então é para fazer tudo isso aí. Seria importante vocês derem deram uma revisada, beleza? Só para reforçar aqui o pedido.  
**Guilherme Malinski:** Bom, eu marquei vocês ali, tá, para ficar mais fácil. Aí depois já subiu a notificação. Aí depois vocês dão uma olhadinha. E outro ponto aqui que também a gente poderia ter o ganho é de fato no reenvio do contrato pro cliente novamente ali, que hoje a gente não tem, tá? Então, p\*\*\*, se o cliente falou: "p\*\*\*, não recebi aqui o contrato no meu SMS, pode reenviar de novo?" Aí a gente vai lá e aperta o reenviar.  
   
 

### 00:22:04

   
**Guilherme Malinski:** E aí também a gente poder escolher o canal. Pô, cara, já que você no seu telefone não tá aí, não posso tentar o e-mail? O cara fala: "Pode, esse é o e-mail, não sei o quê". te manda no e-mail lá ou no telefone dele. E aí, isso aqui é uma função do próprio portal de operações lá que eu mostrei um pouquinho pro Natã, mas depois eu trago para todo o time aqui, tá? Que ainda tá em desenho lá, senão vocês vão ficar confuso. É muita, muita muita coisa não tá definida ainda, tá? Mas aí é um fluxo que a gente também vai ter que construir, vai ser uma feature pensando nisso também, tá? Hoje a gente não tem nada disso. Outra coisa que eu não coloquei aqui, que a gente poderia talvez enquadrar, mas talvez em outro épico dessa mesma iniciativa, que é uma um detalhamento dos motivos de cancelamento e rejeitado. Tem alguns cenários que aconteceu, principalmente no Inperson, que é quando um perfil ouro ele tava passando para chamar uma geração em contando. E aí para eu saber o motivo eu tinha que falar: "Ô, Natã, vê aí para mim qual que é o motivo do cancelamento".  
   
 

### 00:23:07

   
**Guilherme Malinski:** Aí o Natã falava: "p\*\*\* guia, a cidade de Natal não tá aqui. Ah, o DDI aqui veio junto no telefone." Isso propriamente dito a gente não tem, tá? o erro que específico do por que o contrato foi cancelado em contrat sem nenhum acionamento pelo orquestrador ou algum botão ali do end point de cancelamento. Ele foi um cancelamento automático. Da mesma forma para um contrato que ele é rejeitado por fraude, um contrato que ele é rejeitado lá na frente na esteira. Hoje também a BU não vai ter nenhuma visualização do qual que é o tipo de erro. Ele tem que acionar alguém aqui do time para poder ter um pino de noção, tá? Então isso a gente não tem, é um motivo legal pra gente começar a mapear os retornos desses erros para que a gente possa enquadrar ou no portal de operações ou em alguma tela de resultado para um cliente, enfim, alguma coisa do tipo. Tá bom, galera? E acho que é isso tudo só, tá? Aí depois aqui da PI que a Renata finalizar, depois eu vou até ajustar isso aqui que tá meio bagunçado, mas depois desse viria a tela de assinatura e a tela de sucesso aqui da Clicks Sign, tá?  
   
 

### 00:24:16

   
**Guilherme Malinski:** Que daí é um outro épico lá que a gente, na verdade é o mesmo épico que a gente vai ter o ganho aqui das telas de assinatura e de sucesso, que é a iniciativa que vem aqui da API do 3.0. Beleza? E o backofs daí para dar que senão fica chato, né? Calma aí. O backoffice nada mais é do que um MDO. Não sei se vocês já tiveram contato com o MDO, mas é o portal lá que o consultor e o analista de formalização usa. Cada componente ficou responsável por criar o seu cantinho aqui dentro desse novo MDO do portal de operações, tá? Então a gente como contrax a gente vai ter que ter uma abinha de contrato que tem as principais funções para um analista realizar. Então hoje quais são, né? Gerar um contrato, ele tá desabilitado, porque eu já tenho um atual, tá? Então aqui é uma só uma feature que a gente tá pensando. Então gerar o contrato, cancelar, reenviar, visualizar o contrato atual, né? O PDF do contrato atual, o status que o contrato atual se encontra, o status ele foi cancelado e o motivo do cancelamento aqui pelo analista, tá?  
   
 

### 00:25:20

   
**Guilherme Malinski:** ou também por algum motivo que a próprio contrato devolve. Se o cliente assina, só reflete aqui os status, né? Contrato assinado, contrato pago, se ele quer cancelar aqui o modalzinho para cancelar, se tá tudo cancelado, a visualização de cancelar, gerar o novo contrato da mesma forma, tá? Então é o nosso cantinho aqui, a gente tá refinando ainda o que que o analista realmente precisa ter aqui, tá bom? para poder, não é ajudar, mas auxiliar um cliente na jornada ponta a ponta de contrato, sem precisar derivar para um consultor. O analista é diferente do consultor, tá? O consultor de crédito, ele atua de ponta a ponta com o cliente ali, destruindo a enviar documento, pegando informação. O analista de formalização é atuação de risco, atuar contrato, é uma coisa bem mais pontual que não precisa entrar em contato com o cliente diretamente. Ele pode fazer aqui apertar um botão, faltar lá para um status no autoserviço, né, no site pro cliente mesmo se se ajustar lá, tá? Então, em resumo, é isso aqui tá sendo refinado ainda, que tem bastante discussão acontecendo do que que eu tenho que ter e o que eu não preciso aqui, tá bom?  
   
 

### 00:26:30

   
**Guilherme Malinski:** Mas em resumo, esse é o a tarefa que a gente vai fazer de backoffice aqui também. Aí é para mostrar também, parece que tem pouca coisa, né? E realmente tem pouca coisa, eu acho, tá? Porque a gente tem tem até junho aí para fazer bastante coisa, mas eu acho que vai sobrar bastante espaço ainda. A gente vocês estão muito rápido aí, não tá dando tempo de eu pensar em muita coisa, vocês estão agilizando. Então eu tô usando o cloud cowork aí para me dar uma moral, para fazer uma pesquisa de mercado, para trazer um pouco mais de de ideia, de visão estratégica pro nosso time. Isso muito pensando com o exercício que o Henrique fez com a gente daquele team build, né? qual que é o objetivo da squad, o que que a gente quer buscar, aonde a gente quer chegar com o componente para trazer feature pra gente, tá? Então, até de repente revisar todas as telas que a gente já tem pronta hoje, trazer uma, o Natan comentou, edição de contrato, eu também tava pensando um pouco nisso, né? Não precisar cancelar para gerar um novo, mas editar uma condição já existente, é uma outro ponto que eu tô pensando ali também. Mas para encher isso aqui e ter pelo menos um map bem definido pros próximos dois meses ali, tá?  
   
 

### 00:27:39

   
**Guilherme Malinski:** Já ia estruturando isso daí agora que a gente não tinha apartado, eu preciso trazer isso aqui pra gente sempre pensar lá na frente o que que a gente vai fazer pra gente não acabar não ficando ansioso, tá? Mas acho que é mais isso que eu tô fazendo agora. E aí semana que vem vou apresentar ali pra Gabi, essa semana da W4 que eu tô estruturando ali. Nem comecei ainda direito, né? só me deu um monte de ideia, não sei o que eu quero fazer ainda e aí eu compartilho com vocês pra gente também pensar juntos, tá? Eu acho que eu gosto de trazer muito negócio pro time aqui também, porque vocês têm mais visão do que eu também às vezes de algum problema, alguma situação que vocês já viveram também, que pode ser um produto novo aqui. E aí a gente vai trocando ideia todo mundo junto. Belê? Mas acho que estamos alinhado aqui por enquanto, tá? Esse daqui do da monitoria, eu vou criar ali depois a história e não sei quem tiver, quem puder puxar e depois a gente vai se alinhando quem puxa para poder fazer essa monitoria aqui. Esse redesenho aqui, eu só vou criar ali uma iniciativa só desse item, porque ele é um entregável bem à parte, ele não tem nada a ver com a reestruturação de auto, não é tão necessário para ela.  
   
 

### 00:28:42

   
**Guilherme Malinski:** é uma mais uma iniciativa nossa de contracts, né, que caso as novas BUUS que forem se integrar quiserem uma assinatura em tela, eles vão ter que se adequar a essa nova estrutura que é o nosso redesenho aqui. Quem ainda não se adequou, por exemplo, consignado o novo autoe equity, eles vão continuar tendo a experiência de assinatura via lá ou SMS, que é o que eles têm hoje, sem nenhum tipo de impedimento, tá? Mas é uma feature que todo mundo quer, que é assinatura em tela. Logicamente a galera vai vir se adaptar, então vai ter essa dependência se eles quiserem vir. Nem é uma dependência porque é um ganho muito bom, eles nem vão sentir essa dor aí de se adaptar, tá bom? Mas é isso, fechou? Então depois eu trago essa daqui do redesenho. Eu vou marcar uma reunião ali na semana que vem, só pra gente refinar de novo aqui juntos todo mundo agora o escopo dessa tarefa pra gente já começar puxando as spikes do que precisa fazer. E é lógico que isso pode acontecer depois da aprovação ali da RFC que o Natan montou, tá bom? E aí o Aurélio e o Renato também precisam dar uma olhadinha ali. Belê, galera? É isso. Beleza? Vocês têm algum ponto, alguma dúvida? Bom, é isso. Então, galera, vocês estão muito bom. Então, fechou.  
**Natan Rodrigues De Oliveira:** demais.  
**Guilherme Malinski:** Belê,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** então galera, valeu aí. Bom tempo aí.  
**Henrique Luiz Sousa:** fechado.  
**Natan Rodrigues De Oliveira:** Valeu,  
**Renata Dias Batista:** Cadê,  
**Natan Rodrigues De Oliveira:** gente.  
**Renata Dias Batista:** gente?  
**Natan Rodrigues De Oliveira:** Falou.  
**Maicon Barbosa Fiuza:** Valeu,  
   
 

### A transcrição foi encerrada após 00:30:20

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr