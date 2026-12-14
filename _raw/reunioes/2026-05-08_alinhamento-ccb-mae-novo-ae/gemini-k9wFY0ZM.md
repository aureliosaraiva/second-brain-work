# ð Observações  

 mai. 8, 2026

## Alinhamento CCB mãe \<\> novo AE

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [~~Rafaela Grochewski~~](mailto:rafaela.grochewski@creditas.com) [~~André Nery~~](mailto:andre.nery@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Mateus Coradini Santos~~](mailto:mateus.coradini@creditas.com)

Anexos [Alinhamento CCB mãe \<\> novo AE](https://calendar.google.com/calendar/event?eid=MjVvaTlwbW4xYmM4dTM5Nms4cWZmOHFjdG0gdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?usp=drive_web&tab=t.nbkqsovjr7mz) 

  
  

### Resumo

Reunião abordou cenários de CCB, mapeamento de contratos e desafios técnicos para expansão de sistemas.  
  
**Cenários de CCB top-up**  
Debate esclareceu fluxos operacionais para top-up em CCBs Mãe e Filhote. Decidiu-se que a estrutura técnica exige mapeamento completo de cenários para suporte jurídico.  
  
**Integração e sistemas Core**  
Análise indicou que a expansão do sistema Core para novos perfis exige adaptações manuais no MDO. A complexidade impede mudanças simples via flags de elegibilidade.  
  
**Planejamento e restrições**  
Equipe identificou que o final do segundo trimestre apresenta desafios significativos de entrega. Esforços devem focar na simplificação dos processos de desenvolvimento.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Documentar Requisitos: Montar documento detalhando requisitos técnicos para cada item. Mapear o que precisa ser feito e parâmetros a serem enviados.
  - \[Guilherme Malinski\] Alinhar Natã: Puxar Natão para mapear aspectos técnicos e parâmetros de auto.
  - \[Guilherme Malinski\] Integrar Tatiana: Juntar-se a Tatiana para revisar necessidades de integração do time dela.
  - \[Tatiana Nogueira\] Agendar Continuação: Juntar materiais complementares e agendar próxima conversa para definir próximos passos e simplificar entrega.

  
  

### Detalhes

  - **Cenários de Top-up e Estrutura CCB**: Ana Lucia levantou preocupações sobre os cenários de \*top-up\* e como eles se encaixam na estrutura de CCB Mãe e Filhote, mencionando que a situação não estava totalmente mapeada. Existem dois cenários principais: o cliente que é novo e realiza um \*top-up\* criando uma CCB Filhote e o cliente em Auto Equity que aproveita o \*top-up\* para refazer o arranjo de CCBs, criando uma CCB Mãe. Um terceiro cenário discutido é o \*top-up\* por reestruturação para um cliente que já possui uma CCB Mãe, onde os CCBs Filhotes existentes são quitados internamente para gerar um novo plano de parcelas e um novo CCB ([00:01:23](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.fibqkjc22zdt)).
  - **Necessidade de Mapeamento de Contratos e Perfis**: Aurelio Saraiva expressou a falta de uma matriz clara que detalhe todas as combinações possíveis de perfis (como ouro, não-ouro, com e sem cartão ou débito) e o impacto em termos de \*backend\* e \*frontend\* ([00:03:30](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.y01wgeik48cn)). Eles enfatizaram a necessidade de mapear todos os cenários, incluindo operações de reestruturação e \*top-up\*, para que a equipe jurídica (\*Legal\*) possa criar os \*templates\* de contrato necessários ([00:05:41](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.9svhjek9chtk)). Guilherme Malinski concordou em levantar e mapear tecnicamente o que será necessário para cada item, incluindo parâmetros e o redesenho da emissão, e irá coordenar com Nathan para estruturar as necessidades no Orquestrador ([00:04:38](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.mvlys5kg5r3n)).
  - **Variações de Contrato CCB**: Foi esclarecido que as variações contratuais provavelmente afetarão os CCBs Filhotes e os aditivos, mas não o CCB Mãe ([00:07:29](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.lto5lr4c3x9k)). A maioria dos cenários já possui \*templates\* estabelecidos; contudo, os CCBs Filhotes precisam referenciar o CCB Mãe, o que já é tratado pela equipe de cartões ([00:08:21](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.qe1dp5lql5e1)).
  - **Próximos Passos e Agenda**: Tatiana Nogueira indicou que o tempo da reunião havia esgotado e que uma próxima reunião seria necessária para definir como a equipe deve prosseguir ([00:08:21](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.qe1dp5lql5e1)). Guilherme Malinski se comprometeu a adiantar a parte técnica, chamando Nathan para discutir as questões de integração e então alinhando as necessidades de todos os envolvidos ([00:09:29](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.6wqlzx3c8zyx)).
  - **Expansão do Core Antigo para Outros Perfis**: Ana Lucia questionou se a conexão do sistema \*Core\* Antigo com o BSP \*Contracts\* para o perfil "ouro" poderia ser expandida para outros perfis com apenas uma \*flag\* ou se exigiria mais trabalho. Guilherme Malinski explicou que, embora o sistema tecnicamente suporte débito e IQ, a passagem para o \*Contracts\* é controlada por uma política de aprovação com 50 regras ([00:09:29](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.6wqlzx3c8zyx)). Ronaldo Dias e Guilherme Malinski confirmaram que a expansão exigirá mais do que uma simples mudança de elegibilidade, envolvendo adaptações no MDO, pois parte do processo ainda é manual ([00:10:44](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.ajsnh3p0232g)). Aurelio Saraiva adicionou que a migração dos perfis não-ouro é um trabalho de desenvolvimento que envolve alimentar a LAP com informações adicionais de todos os novos perfis ([00:11:44](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.52fi0qqlqicf)).
  - **Desafios e Planejamento Futuro**: A equipe concordou em marcar a próxima reunião para definir os próximos passos, apesar de Tatiana Nogueira ter alertado que o final do Q2 se apresenta como um período desafiador para as entregas. Ana Lucia sugeriu que os esforços sejam focados em simplificar a entrega, com a equipe se reunindo para definir o que cada um pode fazer antes de fechar um panorama geral ([00:11:44](https://docs.google.com/document/d/10VlqX1GbKIFT5x8adR5p8NGWRqZ9wLWTZUpk9wFY0ZM/edit?ouid=108913238464406425154#heading=h.52fi0qqlqicf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Nlw2AEGmq1qPeDBL_kfPDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 8 de mai. de 2026

## Alinhamento CCB mãe \<\> novo AE - Transcrição

### 00:00:00

   
**Ana Lucia:** É garantidor, beleza, cartão crédito, beleza, topups, que aí era por isso que eu tinha levantado a mão. Na minha cabeça, a gente tem alguns cenários de topf e eu confesso que eu já me perdi um pouco de onde tá cada falando que de repente tem coisa que não tá em lugar nenhum, a gente já matei. Cenário um, o cliente é um veio como um fortilone, um cliente novinho que entrou pelo fortilan já da CCB mãe, bonitão, né? Eh, e aí ele pega e uns dias depois ele, ah, preciso de mais dinheiro, top. Então ele vira uma CCB filhote desse top, nessa CCB mãe de um cliente que já tava na esteira da CCB mãe, que eu entendo que é esse o último cenário antes de home, né, Gui?  
**Guilherme Malinski:** Isso.  
**Ana Lucia:** Boa. Beleza. Tem um cenário onde o cliente entra para fazer um topup em auto equity e a gente fala: "Opa, pera aí, deixa eu aproveitar esse momento, ver se ele tá na estrutura nova de CCB Mã ou na antiga. Se ele tá na estrutura antiga, eu vou aproveitar este momento para refazer o arranjo de CCBS dele. Vou fazer uma reestruturação completa, vou criar uma CCB Mã e etc e tal, que a Amanda tá prevendo lá no programa de estruturação, reestruturação,  
   
 

### 00:01:23

   
**Amanda Martins Castanheira:** Certo?  
**Ana Lucia:** certo?  
**Amanda Martins Castanheira:** Na verdade, os dois estão aqui, os dois semários.  
**Ana Lucia:** Sim. E tem o cenário que na verdade é uma derivação de tudo isso, que é o cliente de autoequity, quando ele vai fazer um top, ele pode fazer um topup por aditivo ou um top formato reestruturação. Quando ele entrar para fazer um top do tipo aditivo, é isso aí que a gente falou, CCB filhote, vamos embora. Quando ele entra para fazer um top reestruturação, se ele tá já no formato novo de CCB mãe, ele pode fazer um topup reestruturação no formato novo de CCB mãe. Que que vai acontecer? A gente vai pegar um O CCB filhotes, vai fazer um IK interno, vai quitar, vai gerar um novo plano de parcelas e uma nova CCB. Esse eu não vi mapeado. Talvez é o que esteja  
**Guilherme Malinski:** Esse aí é Eu achei que a gente não ia seguir,  
**Ana Lucia:** faltando.  
**Guilherme Malinski:** tá, com reestruturação. Eu achei que reestruturação era uma coisa ruim pra gente seguir fazendo, mas eu entendo que a reestruturação, pelo que eu lembro lá, ela dá um pouquinho a mais de valor pro cliente pedir, alguma coisa assim, não me recordo, mas eu acho que pra gente também impacto,  
   
 

### 00:02:33

   
**Ana Lucia:** É,  
**Guilherme Malinski:** porque daí ela vai ser meio que nessa nessa outra aqui, mas eu acho que é legal mapear o  
**Ana Lucia:** mas é diferente da daquela ali.  
**Guilherme Malinski:** outro,  
**Ana Lucia:** Aquela ali é o cliente que não tava no formato CCD mãe.  
**Guilherme Malinski:** tá?  
**Ana Lucia:** Você vai aproveitar o momento e você vai criar um novo set documentos pro cliente. Vai criar uma CCB mãe. P p P pá.  
**Guilherme Malinski:** Так.  
**Ana Lucia:** Esse top reestruturação que eu tô falando é o cliente já está no formato de CCB mãe e ele vai fazer um top modalidade de reestruturação, onde a gente vai pegar uma ONCC filhotes, vai fazer um IQ interno delas e vai gerar uma nova CCD que vai tá saldando essa dívida e dando troco pro cliente no novo plano de parcelas.  
**Guilherme Malinski:** Mas ela vai ser uma filhote essa reestruturação teoricamente de uma mãe.  
**Ana Lucia:** Vai  
**Guilherme Malinski:** Tá bom.  
**Gabriela Marques:** Ela vai ser filha única.  
**Guilherme Malinski:** Entendi.  
**Ana Lucia:** isso.  
**Gabriela Marques:** Antes ela tinha um monte de irmão.  
**Guilherme Malinski:** Tá.  
**Ana Lucia:** A gente tá chamando de Caim Abel,  
**Gabriela Marques:** Aí ela vai matar os Ela vai matar os irmãos e vai virar filha única.  
**Ana Lucia:** que ela tá matando os irmãos.  
   
 

### 00:03:30

   
**Ana Lucia:** Yeah.  
**Gabriela Marques:** Yeah.  
**Tatiana Nogueira:** A minha dúvida é rápida que eh, ih, eu pulei todo mundo. É só rapidinho, desculpa, gente. Eh, isso é só da nova, né, arquitetura.  
**Ana Lucia:** Nove antiga. Так.  
**Ronaldo Dias:** Na verdade aqui não é aqui é contracts na verdade.  
**Tatiana Nogueira:** Tá bom, beleza.  
**Aurelio Saraiva:** tá? Eh, queria comentar assim que eu tô sentindo falta aí de eh de uma matriz clara do de tudo que tá faltando, né? Eu sei, é assim, tem aí uma tabela, um perfil ouro, garantidor, cartão, tá? Só que aqui a gente tem uma análise combinatória de vários perfis diferentes, tá? E para mim não tá claro assim quantos layout de contrato eu vou precisar e exatamente em cada um deles o que que o que que eu preciso fazer em termos de backend, tá? Ou seja, separado. Olha, em termos de backend, eu preciso fazer isso. Em termos de frontend eu preciso fazer isso. Sabe o que que impacta em cada uma dessa eh análise combinatória aqui, sabe? Eh, isso vai impactar, por exemplo, ah, eu vou ter que recomprar o contrato, eu vou ter que eh quitar o contrato.  
   
 

### 00:04:38

   
**Aurelio Saraiva:** Assim, eu acho que a gente precisa talvez de uma tabela, tá? Eh, mais complexa que que essa aí, tipo, mais completa, na verdade, né? com a análise combinatória e o impacto dela em cada ponto da da esteira, né, pra gente poder ter um pouco uma divisibilidade, né, do desse desses itens, né, assim, né, porque beleza, o perfil perfil não ouro, né? Mas assim, eu tenho o perfil não ouro com cartão, perfil ouro com cartão, aí eu tenho perfil eh perfil eh não ouro com débito, perfil não ouro com débito com cartão. Aí eu começo várias combinações aí, tá? Então eu acho que a gente precisa de um mapeamento completo e tudo realmente que precisa em cont, tá?  
**Guilherme Malinski:** Boa. Não, legal. Vamos, eu vou levantar, tá bom? Tudo que cada item vai precisar ser feito,  
**Aurelio Saraiva:** Угуm.  
**Guilherme Malinski:** parâmetro que a gente tem que mandar tecnicamente, né, principalmente falando de auto, salvar na lap, como que vai ser até o redesenho que a gente tá montando, né? Porque aí cada template vai ser a BU que vai montar,  
**Aurelio Saraiva:** Угуm.  
   
 

### 00:05:41

   
**Guilherme Malinski:** tá? O o quem for utilizar a plataforma de contta o seu template, a gente busca e faz a emissão. E aí eu acho que é legal, tá? O horário eu mapeio com o Natan e aí eu trago lá pra gente até na a gente deve ter uma  
**Aurelio Saraiva:** Isso.  
**Guilherme Malinski:** tradú estruturar até no orquestrador e lá lá o que que tu vai precisar fazer.  
**Aurelio Saraiva:** É, não, não só a gente, tá? Mas assim, eh, pensa que eu tenho uma combinatória de vários contratos aqui,  
**Guilherme Malinski:** Sim.  
**Aurelio Saraiva:** tá? E assim, eh, e cada uma delas aí é um contrato,  
**Guilherme Malinski:** Tá certo.  
**Aurelio Saraiva:** é, é um template diferente, né?  
**Guilherme Malinski:** Sim.  
**Aurelio Saraiva:** Eu preciso mandar isso aí para lig criar os contratos.  
**Guilherme Malinski:** Sim.  
**Aurelio Saraiva:** Cara, se eu se eu for mandar eh contrato a contrato, a medida que eu tô fazendo o processo para mandar paraa liga ou fazer todo o processo eh um a um, né? Eh, pode dar muito problema. Então, precisa talvez eh definir claro, né? Esse aí e já envolver liga, só gente, ela eu vou precisar aqui de 20 variações de contrato e eu preciso que vocês garantam que essas 20 variações aqui comportem a a estrutura, né?  
   
 

### 00:06:37

   
**Aurelio Saraiva:** Ou vocês criam uma estrutura que comporte todos eles, né? Então, talvez a gente possa resolver até do lado de Lago, né? Mas assim, mas le vai ter que criar vários templates diferentes. Então, por mais que seja só a BU, né, a BU que vai cadastrar, mas a gente tem um time que é limitado aqui,  
**Guilherme Malinski:** Não, perfeito.  
**Amanda Martins Castanheira:** E eu ia só adicionar que talvez tenha o caso de reestruturações em geral,  
**Aurelio Saraiva:** né?  
**Amanda Martins Castanheira:** né? Então, a gente tá falando só de top ali, mas tem todas as reestruturações. E  
**Aurelio Saraiva:** É isso aqui. Eu cometei, na verdade,  
**Amanda Martins Castanheira:** aí,  
**Aurelio Saraiva:** de tudo, tá? Eu acho que assim, a gente tem que fazer uma combinatória de tudo que a gente quer fazer em termos de contract, né? Eh, inclusive as operações de reestruturação, topup e que vão rolando pra gente ter visibilidade, né? Qual que é o tamanho do do buraco que a gente tá se metendo aqui, né?  
**Ana Lucia:** Sì. M.  
**Guilherme Malinski:** Então, boa.  
   
 

### 00:07:29

   
**Guilherme Malinski:** Vou montar aqui e aí eu puxo, tá, uma agenda, talvez, não sei se a agenda precisa, mas eu monto um documentinho meio legal aqui pra gente entender que que cada coisa vai precisar fazer.  
**Aurelio Saraiva:** Eu  
**Guilherme Malinski:** Mas aí eu não sei, tá? Aí vocês já tiram uma dúvida aqui. Hoje a gente já tem o modelo de template para cada tópico aqui, tá? A gente não seguiria o mesmo, então a mesma estrutura.  
**Aurelio Saraiva:** não tenho certeza se muda receber mãe, eu acho que muda contrato. Então por isso que aí tem que uma piada disso aí e mandar pra lí uma vez verificar, né? Não dá para É, senão é muito complicado mandar um a um, sabe? Tá. Cada medida que a gente faz uma fita,  
**Guilherme Malinski:** Ô, Gabi, a CCB mãe ela não é geral e aí a filhote ela tem a variação.  
**Gabriela Marques:** Sim, vai mudar. O que muda são as filhotes e aditivos.  
**Guilherme Malinski:** As filhotes, a gente tem a estrutura, eu acho, que  
**Gabriela Marques:** Filhotes e aditivos. A CCB mãe provavelmente não vai mudar.  
**Guilherme Malinski:** são  
**Gabriela Marques:** Filhotes e aditivos mudam.  
   
 

### 00:08:21

   
**Ana Lucia:** Mas a gente tenta, gente, a maioria desses cenários, eu acho que o que tá faltando é esse negócio com a marcação dos débitos e quis, mas a maioria a gente já tem.  
**Guilherme Malinski:** isso.  
**Ana Lucia:** A diferença é que a as CCBS filhotes elas precisam referenciar a mãe.  
**Guilherme Malinski:** E aí, se eu não me engano, isso daí é o time de cartões. cartões acabou fazendo, né, de toda vez que a gente chama uma estrutura de CCB mãe, ela vai acabar vinculando a filhote na mãe. Então, vem aqui, tá pronto também. Aí acho que é legal puxar isso aqui, que nem Ana Lu falou, tem contos aqui, por exemplo, que parâmetro tem que passar pra gente receber. Acho que isso aqui é legal deixar mapeado, mas dá pra gente aproveitar todos os templates que a gente tem, tá? O de cartão é novo, né? Mas enfim, o resto a gente tem tudo aqui.  
**Tatiana Nogueira:** Bom, o tempo acabou aqui. Eu falei, eu achei que ia ser pouco mesmo. Acho que a gente vai ter que marcar outra para a gente definir ali como que a gente segue, né? Então, acho que o meu material que seu complemento aqui, vamos se juntar e aí a gente trá, puxa mais uma conversa,  
   
 

### 00:09:29

   
**Guilherme Malinski:** Beleza, eu vou já vou adiantar aqui meu lado, se hoje der tempo, já chamo o Natão para ver essas técnicas e aí eu junto contigo para ver o que que vocês precisam fazer para se  
**Tatiana Nogueira:** tá?  
**Guilherme Malinski:** integrar e aí a gente também alinha com a galera aqui depois  
**Tatiana Nogueira:** Tá, eu tenho a tarde,  
**Guilherme Malinski:** para  
**Tatiana Nogueira:** uma parte da tarde livre, se você quiser, daí a gente pode falar já fala aí No.  
**Guilherme Malinski:** tá  
**Ana Lucia:** Super rápido. Eu sei que avançamos, mas só para eu entender, hoje o coreantinho já está conectado em BSP Contracts pro perfil  
**Guilherme Malinski:** Eu  
**Ana Lucia:** ouro. para ele estar conectado para outros perfis. É uma questão de flag contra estar pronto ou é todo um rolê diferente no core que a gente vai ter que fazer? Vocês sabem, só para ter uma noção,  
**Guilherme Malinski:** sei. Tá. É, foi uma decisão de negócio na época, tá, na do perfil ouro ser apenas o que passa por contracts, porque eu ficava com medo do analista errar, porque antigamente a gente não conseguiria cancelar um contrato lá em Contrax, não tinha incendo. Eh, teoricamente, acho que eu só vou confirmar de novo, débito e IQ também já tá pronto para ser recebido por contracts e também no banquinho.  
   
 

### 00:10:44

   
**Guilherme Malinski:** A gente recebe a informação e trafega lá pro bancarizador. não deve ter impacto também. Só que daí tem uma flag lá que a gente só chama o end point para gerar BSP contracts uma vez que ele é aprovado na política de contratos. Então são 50 regras lá que ele tem que ser aprovado. Uma vez que eu também quero passar o débito, eu tenho que fazer um ajuste lá para meio que não ser tudo automatizado, sabe? Eu tenho que deixar um analista preencher o débito e chamar a geração de contrato por conta, sabe?  
**Ronaldo Dias:** É, mas na Lua,  
**Ana Lucia:** Tá bom. M.  
**Ronaldo Dias:** até resumindo aqui a minha a minha leitura, tá? Eh, para expandir tem evolução, obviamente em contracts, mas eu acredito que tem mudanças, como parte desse processo é manual ali no MDO,  
**Guilherme Malinski:** Isso,  
**Ronaldo Dias:** talvez tenha uma uma parte dessa jornada que vai ter que ser adaptada ali para poder funcionar legal com contracts, tá?  
**Guilherme Malinski:** isso.  
**Ronaldo Dias:** Acho que não seria só um muda ali o uma elegibilidade na política, por exemplo, e já vai ser automático, sabe?  
**Ana Lucia:** Era isso que eu queria saber,  
**Ronaldo Dias:** Eu acho que vai ter uma mais aí.  
**Ana Lucia:** se o buraco era um pouquinho embaixo ou era muito embaixo.  
   
 

### 00:11:44

   
**Aurelio Saraiva:** É,  
**Ana Lucia:** Ah.  
**Guilherme Malinski:** É um pouquinho mais embaixo mesmo.  
**Ronaldo Dias:** É.  
**Aurelio Saraiva:** é, tem aqueles precisam desenvolver, né, que a gente tá usando a a estrutura de contrato antigo, né, e aí eles só migrar a estrutura do perfil ouro, né, aí eles têm que migrar um a um. E aí para cada contrato, para cada perfil adicional, eles têm que alimentar a LAP com as informações completas de todos os perfis. Eles estão alimentando a LAP hoje somente com os dados do perfil ouro, né? Então se eu incluir mais gente, eles têm que sincronizar mais dados. Então tem desenvolvimento do lado da esteira antiga ainda.  
**Ana Lucia:** Tá bom. Um dia de cada vez. Vamos marcar a próxima. Com a continuação disso aqui,  
**Tatiana Nogueira:** Sim,  
**Ana Lucia:** a gente vê próximos passos.  
**Tatiana Nogueira:** eu puxo, mas assim já adianto que o Q2, final de Q2 tá bem desafiador assim, bem mesmo.  
**Ana Lucia:** Bom,  
**Gabriela Marques:** Ah, vamos tentar.  
**Ana Lucia:** vamos juntar nossas cabeças,  
**Gabriela Marques:** É.  
**Ana Lucia:** esforços. Agora a gente saindo daqui,  
**Tatiana Nogueira:** Tá.  
**Ana Lucia:** vamos para uma agenda inclusive de estruturação, reestruturação aqui com a Amanda também e tudo.  
**Tatiana Nogueira:** Uhum.  
**Ana Lucia:** Acho que a gente vem do que cada um vai conseguir fazer, depois a gente fecha um panorama mais geral.  
**Tatiana Nogueira:** Sim. Tenta simplificar ali a entrega.  
**Ana Lucia:** É,  
**Tatiana Nogueira:** Acho que vamos pensar nos caminhos ali.  
**Ana Lucia:** valeu, gente. Obrigada, viu? Bom final de semana.  
**Tatiana Nogueira:** Obrigada para vocês também.  
**Gabriela Marques:** Valeu,  
**Ana Lucia:** Ciao.  
**Gabriela Marques:** No.  
**Ana Lucia:** Ciao.  
**Tatiana Nogueira:** To.  
   
 

### A transcrição foi encerrada após 00:13:09

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr