# ð Observações  

 mai. 20, 2026

## Decisões Assistidas

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com)

Anexos [Decisões Assistidas](https://calendar.google.com/calendar/event?eid=NDU3dWM0bG8zamQ5c21iZ25lY2x1aTNrYmMgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?usp=drive_web&tab=t.jaimxd85dwy3) 

  
  

### Resumo

O encontro definiu processos para decisões assistidas e a centralização técnica de pendências via APIs padronizadas.  
  
**Decisões Assistidas e Orquestração**  
Decisões assistidas centralizam análises em tarefas únicas de aprovação. O sistema automatiza o retorno ao orquestrador após a conclusão da atividade pelo analista.  
  
**Padronização das Pendências**  
Squads desenvolverão em paralelo com uma API centralizada para motivos de pendência. O time inicial criará um widget reutilizável para garantir consistência visual.  
  
**Discussão sobre Edição Sistêmica**  
A equipe debateu riscos de duplicidade na edição de dados. O tema seguirá para análise de design para definir o melhor fluxo de usabilidade.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gui, Lucas, Henrique\] Criar repositório pendências: Criar um repositório centralizado para armazenar os motivos de pendência. O repositório deve permitir busca por categoria e gerenciar inserções e exclusões.
  - \[Gui\] Mapear pendências: Coletar e consolidar os motivos de pendência junto ao time de formalização. Compartilhar a lista revisada no canal de core components até sexta-feira.
  - \[Gui, Lucas\] Desenvolver modal pendências: Implementar um componente de modal reutilizável para a seleção de motivos de pendência. Sinalizar o início do desenvolvimento no canal de comunicação para evitar trabalho duplicado entre as squads.
  - \[O grupo\] Alinhar cronograma desenvolvimento: Definir o cronograma de desenvolvimento das tarefas de vistoria, renda, residência, biometria e documentoscopia. Garantir o alinhamento das squads para o trabalho em paralelo durante a próxima semana.
  - \[O grupo\] Implementar edição endereço: Implementar a funcionalidade de edição de endereço dentro da tarefa de residência. Avaliar a viabilidade de atualização automática do dado baseada no Crivo para garantir a conformidade dos dados.
  - \[Tatiana Nogueira\] Verificar com Aurélio: Verificar com o Aurélio se ele possui uma visão técnica ou estratégica sobre a implementação da edição de dados dentro da tarefa ou no componente da ficha.
  - \[Tatiana Nogueira\] Agendar Discussão: Agendar uma discussão breve com Carol e Aurélio para alinhar aspectos de design, esforço de desenvolvimento e a definição final da estratégia de edição.

  
  

### Detalhes

  - **Definição de Decisões Assistidas**: O conceito de decisões assistidas foi introduzido por Tatiana Nogueira e Aurélio para tratar de situações em que o sistema não consegue tomar uma decisão de forma automática, designadas como zonas cinzentas. Nessas situações, a tarefa é delegada para avaliação humana, onde um operador analisa o contexto, histórico e dados do cliente para prosseguir com a proposta.
  - **Estrutura das Decisões**: Foi estabelecido que o sistema não gerará uma tarefa para cada item individual de uma política, mas sim uma tarefa única para um grande bloco de informações, permitindo uma análise holística pelo operador ([00:01:21](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.vozaahessr9i)). A aprovação ou rejeição final é de inteira responsabilidade do analista de formalização, que pode decidir individualmente sobre os itens antes de concluir a atividade ([00:03:39](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.w74xu921wvfe)) ([00:09:30](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.t4gbc8rvanvl)).
  - **Integração com o Orquestrador**: O orquestrador é responsável por determinar o tipo de tarefa a ser gerada com base no resultado da execução da política ([00:04:48](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.9p0l3uk909a2)). Quando o analista conclui uma tarefa, seja aprovando ou rejeitando, o componente informa automaticamente o orquestrador, eliminando a necessidade de retorno manual de dados por parte do operador ([00:06:03](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.obijdvpi9a2)).
  - **Interface e Botões de Ação**: Ficou definido que a interface deve apresentar os botões "Aprovar" e "Rejeitar" como parte da conclusão da atividade ([00:07:15](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.ey1de0tovf01)). O objetivo é que, ao final da análise de todos os itens relevantes exibidos na tela, o analista tome a decisão final que encerra a tarefa no fluxo do orquestrador ([00:08:24](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.atqh3hb1kg6x)) ([00:10:28](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.jqtt6p8095a7)).
  - **Descontinuação do Fluxo de Comitê**: Tatiana Nogueira propôs a descontinuação da opção de envio para comitê nas decisões assistidas para evitar confusão no processo ([00:11:41](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.r7ziqkgkquc1)). O grupo concordou que, por enquanto, esse fluxo não deve ser implementado, mantendo a responsabilidade da decisão final com o analista de formalização ([00:12:50](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.vac55b3hdc0f)).
  - **Gerenciamento de Pendências**: Discutiu-se a necessidade de um mecanismo para marcar tarefas como "pendentes" (ex: fotos desfocadas), permitindo que o comercial ou o cliente resolvam o problema ([00:14:02](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.ezkbkh3ea29y)). A decisão de pendenciar a tarefa deve conter motivos padronizados para garantir a qualidade da análise de dados posteriormente ([00:16:04](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.r3dfgjo9oi3y)).
  - **Desenvolvimento Paralelo das Squads**: Foi decidido que todas as squads atuarão em paralelo no desenvolvimento dos componentes necessários para as decisões assistidas. O primeiro time a finalizar a implementação servirá como modelo e caso de teste para os demais ([00:21:56](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.8uuwb41hn3wz)).
  - **Centralização dos Motivos de Pendência**: Para evitar a pulverização dos motivos de pendência entre os componentes, foi acordada a criação de uma API centralizada ([00:24:20](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.qr3zivv4km8)) ([00:29:15](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.itbi3s6g9ysu)). Cada squad será responsável por realizar sua própria lista de motivos, mas a estrutura de armazenamento e busca será padronizada e compartilhada ([00:26:10](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.i9hg3ctx530l)) ([00:30:29](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.z2hudc36hc8r)).
  - **Especificações Técnicas da API de Pendências**: A API de pendências não exigirá interface gráfica e deve permitir funcionalidades de busca por categoria (ex: biometria, documento), inserção, atualização e desativação (soft delete) de motivos. O backend deve suportar essa flexibilidade, pois a lista de motivos é dinâmica e passível de mudanças constantes ([00:24:20](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.qr3zivv4km8)) ([00:29:15](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.itbi3s6g9ysu)).
  - **Padronização do Widget de Pendências**: Surgiu a necessidade de padronizar a exibição dos motivos de pendência para garantir uma experiência consistente. Foi sugerido que o time que terminar a implementação primeiro deve criar um widget reutilizável que sirva para todas as squads, evitando implementações redundantes ([00:31:38](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.gicol3u46g7r)).
  - **Edição de Dados na Tarefa de Residência**: Lucas levantou o problema da divergência de endereços entre o comprovante e a base de dados (Crivo), questionando a necessidade de edição direta na tela da tarefa de residência ([00:33:55](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.htw5b5caamal)) ([00:38:26](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.e6akjv1tkw5t)). A equipe discutiu se seria melhor permitir a edição dos dados na tarefa ou na ficha principal do cliente (LEP) ([00:34:58](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.9yv8ggf9wvvo)).
  - **Desafio da Edição Sistêmica**: O grupo debateu o risco de duplicar complexidade e esforço ao permitir edição de dados em múltiplos locais (na tarefa e no visualizador principal). A preocupação principal é evitar que o analista tenha que transitar entre diferentes telas ou abas para corrigir informações básicas, garantindo, ao mesmo tempo, que os dados editados reflitam corretamente no sistema ([00:40:51](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.c4tsumsmjhul)) ([00:42:50](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.36y8ofh7rxht)).
  - **Encaminhamento para Discussão de Design**: Dada a divergência sobre onde a edição de dados deve ocorrer para proporcionar a melhor experiência ao usuário sem comprometer a arquitetura, Tatiana Nogueira decidiu que o tema deve ser levado para uma discussão específica com a equipe de design (Carol) e Aurélio. O objetivo é equilibrar a usabilidade com o esforço de desenvolvimento antes de bater o martelo sobre a implementação final ([00:47:16](https://docs.google.com/document/d/1fTIb09j5wrPWYVYsg1IYR27tjqbWn9wolke80CE_U54/edit?ouid=108913238464406425154#heading=h.ubj0rdbmout1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=y3ULhp9q0PaC9p5As7aEDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 20 de mai. de 2026

## Decisões Assistidas - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** A ideia dessa reunião, eh, a gente deixar bem claro para todo mundo feito por CJ Tools aqui da dessa parte de decisões assistidas e a gente vê o que as outras squads vão ter que fazer também ali para se conectar a isso. Eh, e aí a gente eh validar aqui, tá todo mundo preparado? Vocês estavam eh pensando em fazer isso? Como vocês vão fazer? Tem dúvida? Já vamos se alinhar tecnicamente aqui também em como a gente vai se preparar. Mas aí, Aurélio, já que você tem que sair, não sei se você quer dar um overview geral aqui pro tipo, o que que é esse decisões assistidas, tecnicamente, como cada um deve se conectar a ela. Peguei de surpresa aí. Achei que eu ia ficar só sentado aqui observando. Eh, bota na telinha rapidinho bem na Não, a outra isso. Dentro essa entra. Eh, bom, eh, eu acho que não vai entrar muito detalhe como é que chega na nessas telas aqui assim, tá? Mas assim, eh, em vários momentos da jornada, a gente tem um zone, né, que é alguma decisão que a gente não consegue eh a gente não consegue tomar nessa decisão de forma automática, tá? Eisso aí eu vou delegar para o humano fazer essa essa avaliação.  
   
 

### 00:01:21

   
**Tatiana Nogueira:** Eh, então assim, eu tenho geralmente uma tarefa de decisão para um grande bloco de informação, tá? Eh, eu não tenho uma tarefa de decisão para cada ponto de cheque do de uma política do crime. Então, se a política do crime tá eh analisando 20 itens, eh, 100 itens lá, eu não tenho uma tarefa para cada um que apesar. né? A política, ela vai devolver um valor, né? Eh, final, né, Corizon. E eu vou criar uma tarefa um para outro. Basicamente assim, tá? Eh, e aí o que que se vai fazer? Seitor vai construir essa tela aí, tá? Pra gente conseguir visualizar o o a decisão assistida, né? E o operador conseguir ter informação qual que é a proposta, quem que é o cliente, quem que é o histórico, né? Histórico já etapas. eh o resumo da proposta para ele ter o contexto ali, né? Quem que é a pessoa, quem que é o veículo, né? E aí eh a gente tem a primeira aba ali, tá? Primeira aba aqui de exporente, que essa aba aqui é o que muda de acordo com a tarefa. Então, quando eu tiver uma tarefa de documento, né?  
   
 

### 00:02:28

   
**Tatiana Nogueira:** É uma atividade de documento, se tiver vistoria, vistoria, se tiver ainda, erramos, tá? Que que vai dentro dessa? Não sei isso. Cada um vai ter que analisar como time de formalização o que que é importante eles avaliarem aqui, tá? Então assim, não sei dizer se são dois, três itens, né? Eh, se se uma aprovação geral é o suficiente, se eu vou ter que aprovar um a um, sabe? A aprovação geral sempre vai ter. Uhum. Tá. Mas se eu se dentro se se dentro eu vou ter que ter várias linhas para aprovação individual de cada um deles e depois tem um resultado final, isso tem que ser avaliado caso a casa com a com um time de formalização, né, que eles vão ter que eh tomar essa decisão, tá? Eu tenho dúvidas. Então, cada time é responsável somente por essa vinha aí, tá? Tá. Eu tenho algumas dúvidas é responsável. Pode tirar agora. Já pode falar, tá? Eh, uma dúvida é eh aí o o analista lá ou a automação futuramente tomou a decisão aqui do da vistoria, por exemplo, eh para devolver essa resposta é o próprio componente que devolve pro orquestrador, né?  
   
 

### 00:03:39

   
**Tatiana Nogueira:** Não tem. Tá bom. Isso quando quando o consultor, né, assim, ele tá fazendo as aprovações individuais ali, né, mas no final ele dá uma uma aprovação final. Então, concluir a atividade lá no concluir atividade, reprovar. Ele tem que estar concluído ali o parecer final dele, tá? Tá. E a outra e o parecer, o parecer não é um negócio automático do tipo, ah, então se eu se eu tive três itens aprovados e um horizonte, um rejeitado, significa que ah, pela soma, três aprovados, eu vou aprovar não, sabe? Eh, essa decisão eh ainda é do do analista de formalização. Se ele quiser marcar três e rejeitar de um aprovado e ainda que assim quiser marcar como tudo como aprovado, a decisão é dele, tá? Então não dá pra gente inferir, né, de acordo com os itens, qual que é eh a combinação ali, tá? Tá? Então é importante deixar essa esse a cargo do Pode ser que mais para frente a gente tenha, uma vez que a gente começa a construir histórico dessas informações, a gente consegue trabalhar de forma automatizada. Mas hoje a gente não tem, tá? Tá. Depois eu passo a uma dúvida.  
   
 

### 00:04:48

   
**Tatiana Nogueira:** Eh, consegue botar naquela tela que fica pendente atividade? Ah, calma. Aí mesmo. É só editar. Ó, por exemplo, esse avaliação pendente, eu recebi um evento lá do crian que a vistoria tá pendente de uma decisão porque deu e como você disse hoje a política ela dá um resultado geral só, ela não dá critério por critério. Isso é a cargo do componente consultar a política, ver o status que tá para ver se vai precisar liberar alguma tarefa que é isso ou não? Não. A política ela vai dizer o ela vai dar um resultado que é zona final de 50 critérios que tem lá. Sim, ela vai ela vai dar um status no horizonte, tá certo? E aí eh por padrão a gente vai ter uma tarefa aqui. Então, e aí como que eu vou saber qual que é qual que é a tarefa que vai gerar? Porque hoje ela, ela dá um output geral só. Eu não sei se foi vistoria, se foi documentos. Ah, não, mas isso orquestrador aqui vai decidir isso, porque isso vai eh o orquestrador tem uma etapa que executa a política e de acordo com o resultado dessa da da política o orquestrador vai. Então, eh, eu preciso criar uma tarefa de Então, quem vai saber o tipo da tarefa é o Então, nesse caso, a gente não vai precisar esperar a política de contrato lá no final.  
   
 

### 00:06:03

   
**Tatiana Nogueira:** A gente vai ver o resultado da análise de vistoria e o orquestrador já vai derivar se já volta alguma coisa, tá? E aí pra documentoscopia e geometria também, mesma coisa. Bom, então vocês sempre devolvem a resposta pro orquestrador. Isso. Tecnicamente nem precisa devolver a resposta, tá? Porque quando a pessoa panalista der um aprovar o que ajeitar ali, né, essa informação já vai ser salva automaticamente como resultado da lição assistida. E quem vai avisar o orquestrador é é a própria tarefa. Uma vez que ela foi concluída, ela já vai duplicar o orquestrador automaticamente, tá? Mas quem fica responsável por criar esse botão e fazer aquele é CJ Tools. CJ to esse de baixo a caixa de jeito baixo. Bom, a regra vai tá com componente? É isso. A regra vai tá com oponente, mas eu tô assim o botão ali assim até esse bico já criou esse botão. Vamos criar só o miolo ali do meio, né? Com mas ele sempre vai ser aqu que ele credenciar, reprovar e concluir. Não lembro. Tem alguém diferente? Então esse de baixo é que eu fico com esse de baixo, na minha opinião, deveria ser sempre um concluir a atividade, porque é expendenciar e reprovar é do meio.  
   
 

### 00:07:15

   
**Tatiana Nogueira:** É o aprovar meio é é concluir a ação, né? É concluir essa atividade. Não, não, mas não tem aprovar rejeitar. tem uma tela ele pode ele pode pendar e completar a ação. Eu na minha opinião é isso. Ele pode esse aqui é que esse aqui é o item, né? Esse aqui é o item que eu analisei. Isso e eu tomei uma decisão. Depois que eu tomei essa decisão, eh, aí sim a a teria a decisão da tarefa. Isso que tem aí, tá? Então assim, quando eu vou com a provavelitar, já tô concluindo a tarefa. Então não existe uma um botão concluir tarefa, existe um botão aprovar rejeitar a finalização concluir a lá não concluir a tarefa a tarefa ali é uma vistoria. Então esse aprovar aqui eu tô aprovando ou reprovando essa essa tarefa completo. Não, mas então não é que aqui tem um item só. Tem casos que vão ter dois itens. Aí vai aparecer dois bloquinhos ali. Identidade é legal. Ó que ele tem dois. Issoim, é óbvio que ele vai aí ele vai exibir todas as todos os itens, documentoscopia, biometria, vistoria.  
   
 

### 00:08:24

   
**Tatiana Nogueira:** Você safa? Isso é é que eu não tô conseguindo entender o que que é a tarefa. Eu tenho essa item item. A tarefa é a lap inteira ou é um item? Documentoscopia é uma tarefa. Geometria outra tarefa. E aí? Entendi. Aí, tipo assim, dentro de documentosc documentoscopia que é o que tá ali. Uhum. Ele não pode ter só essas duas, ele pode ter uma mais uma ali que é, sei lá, tem que olhar, sei lá, mano. Sei. Formalização, formalização. Talvez tenha mais coisas, sei lá, eh, tem alguma coisa que eles vão ter que fazer porque a UEF é divergente. Aí vai ter lá um um item lá de UF. E aí tem um outro negócio que ele também precisa fazer porque sei lá, chablau, eu preciso subir um documento, não sei aonde. Passa um checklist fundo dele. É, não. Beleza. E aí a diferença do do aprovar e reprovar do de cada elemento para paraa tarefa, eu posso reprovar os elementos e ainda assim aprovar a tarefa. Sim. É como se você tivesse voltando pro orquestrador.  
   
 

### 00:09:30

   
**Tatiana Nogueira:** Fiz o passo que eu tinha que fazer na análise, analisei, resultado é no componente e aí o final da tarefa você bota meio que volta ele pro orquestro. Então, mas aí talvez o termo aprovar confundir, porque tipo é assim, ó. Eu reprovei esses aqui. A minha decisão final é eh eu concluí a tarefa, mas eu tô reprovando ela. Eu não seria o que o Ronaldo falou ser só o botão de concluir, não. Mas tem que ser aprovar uma decisão que que agrupa tudo. Entendi. Às vezes se eu reprovei alguma coisa, vou reprovar. Vou fazer documentocopia, tá? Eu posso mostrar ali na na tela do documentocopia eh 10 documentos que o cliente deixa, supondo que o cliente passou pela etapa da documento de copia 10 vezes. Uhum. Tá. Uma vez ele mandou o documento pai, outra vez mandou o documento da mãe, outra vez ele mandou o documento da irmã. Ah, entendi. Daí vez ele botou o documento dele. No final vai aparecer 10 documentos. Eu vou rejeitar todos os outros, só aprovar. Eu vou aprovar dois ali, sim, porque é o que é relevante para aquela tarefa.  
   
 

### 00:10:28

   
**Tatiana Nogueira:** Beleza. Agora o cliente mandou o documento que é dele. Tá bom, entendi. Aí é outra dúvida que eu quem tem uma decisão é o consultor ali, o analista aqui fazer. Sim, mas para ele finalizar a tarefa, ele tem para finalizar uma tarefa, ele necessariamente ou ele aprova ou ele reprova, ou ele aprova reprova, tá? Uma vez que ele aprova isso vocês que fazem. E aí tem um perenciar também que ele pode talvez uma situação voltar pro comercial. reprovar a atividade. Reprovar significa que esse cliente vai ser vai ser negado e vai encerrar encerrar a externa. Então tá o a essa ação embaixo significa descartar ou permitir que ele continue. É, né? Que tá mais ou menos. Unitário. E assim, eh, a decisão de descartá tá no orquestrador. Então, assim, eu tô reprovando. Se lá no orquestrador diz assim: "Olha, se essa atividade aqui foi reprovada, então eu vou descartar o cliente". Ele vai fazer isso agora. Eu posso ter alguma tarefa? Porque senador ainda pode executar de repente alguma coisa que recupera ele, que volta ele, porque assim, essa decisão não é, eu posso ter uma tarefa ali que mesmo rejeitado o orquestrador pode tomar alguma decisão específica para tentar recuperar aquele cliente ali de alguma outra forma ou criar um fluxo alternativo, tá certo?  
   
 

### 00:11:41

   
**Tatiana Nogueira:** Então essa decisão de eh rejeitar a proposta inteira como um todo, não é do da pessoa que tá tomando decisão, tá? pessoal daquela da equipe aí analiz e que ele enviar você levantou se enviar para comitê isso que eu falar não não vai ter mais não vai ter tô fechando por enquanto não. Não, por enquanto não. Mas quando tiver jeituso que faz ou não? Porque já vou nem discutir o futuro que a gente nem sabe que você vai vale isso aí como é hoje na verdade só para bater o martelo, porque daí eles já mandam no cheats no form que eles usam hoje lá para comitê. Segue a mesma coisa. Sempre precisa. Tá gravando aqui. Ah, tá bom a experiência. Tá bom. Aí eu voltei o comitê. Mas assim, eu não sei também se faz sentido existir isso. Eu eu tiraria porque isso aqui vai dar mais confusão assim, vai chegar vai chegar num ponto que ninguém sabe responder o que que é um comitê. E hoje só tem porque o analista que tá olhando, ele não tem a decisão final hoje. Hoje hoje ele não pode tomar uma decisão final sobre um documento, né? Tem que mandar para uma pessoa mais sênior pro TL dele.  
   
 

### 00:12:50

   
**Tatiana Nogueira:** E pô, se é tão específico que eu não capacitei todo mundo ainda para olhar para isso, é o par, tá? Tá bom. Então, a princípio não vamos falar comitê continuar do jeito vai mandar no canal do fala você pegar essa daqui não vai fazer melhoria, né? E eu tenho mais uma dúvida. Eu eu eu ti eu tiraria o o de todas as a as atualizações, tá? Que isso vai gerar confusão em várias discussões assim. É, é porque como existe hoje eu comentei no MDO, eu fiquei com medo também de gerar confusão de onde que vai ficar isso, sabe? Aí eu ach e a gente tem que incluir na listinha como descontinuar. Ele tem, mas é só um alerta na linha do tempo, né? Ele é só uma hashtag na linha do tempo. Para ir para alguém tem que abrir o formulário lá, entendeu? Então nem verão que ele não comentári. É, aí esse penciário, eu tenho dúvidas da atividade porque e aí, né, eu tenho 10 atividades, eu vou pendiciar, mas eu vou ter que saber o motivo das 10 atividades que estão lá para pendenciar. Eu não sei se precisa, entendeu?  
   
 

### 00:14:02

   
**Tatiana Nogueira:** Se eu vou ter um penciadeção, ele vai saber isso, né? É tarefa dele ali, não, mas aí ele pendeta específica, né? Mas não atividade como todo. Aí ele tem que tomar lição ele. Ele ele pode perenciar a tarefa perguntou, mas é assim, ele vai ele vai perenciar a tarefa ele vai devolver pro comercial resolver. Mas não é dentro da atividade. É isso que eu tô perguntando. Por exemplo, não vai ter eu posso periciar cada item. Ó, esse item aqui, essa foto não foi focada. Essa foto aqui é XPTO, essa outra foto é fraude. Essa outra falta blá. Então a minha dúvida é essa. Se você tiver um cliente que tem mais de um uma tarefa para fazer ali, então tem que ver vistoria, renda e residência. Lá no na tela anterior que tem todas as tarefas, vão ser três linhas nesse exemplo. E quando ele entrar aqui vão estar os três já na primeira água. Não, não é cada tarefa individual. Então, mas ah, tá bom. primeira vistoria, entrei, resolveu o problema da vistoria, volto, entrei e resolvi. Provavelmente eu não sei se vão ter as três, porque o orquestrador não vai mandar as três ao mesmo tempo, porque se é uma linha do tempo, ele vai mandar a primeira, resolveu a primeira, aí ele volta para orquestrador,  
   
 

### 00:15:07

   
**Tatiana Nogueira:** aí ele entra na segunda, putz, tá aqui com problema também. Aí volta para cá, pode acontecer esse simultâneo, certo? É, daí o assim, aí é o que é a gente vem discutir em alguns casos que a gente pode delegar as três tarefas paraa mesma pessoa já resolver. É, esse seria o ideal, eu acho. Ah, mas isso aí tá no motor de distribuição, né? Isso. Tá bom. Que daí depois vai ficar na regra de carterização ali. É, mas o consultor do jeito que tá hoje, ele pode ir lá buscar pelo CPF, ele vai vai ter três tarefas para esse cliente. Vou fazer as três, né? Porque assim, ó, ó, que que é o perencial aqui, né? O perencial pode ser eh perencial aqui, tá? Eh, o consultor ele não vou, ele não reprovou a tarefa e também não rejeitar, tá? Porque assim, a foto só tá desfocada e não conseguiu aprovar. O que que ele faz, cara? Avisa o comercial ou comercial não, ele ele penal. Só tá com foto de desfocada perencial, ou seja, precisa ser refeita.  
   
 

### 00:16:04

   
**Tatiana Nogueira:** É. E aí o vai trabalhar isso, o vai ter que tomar uma decisão ali que é então teoricamente vai ser o mesmo. Eu vou mandar isso para hubi, mandar foto na família com com uma mensagem, né? É. ou ou dependendo da situação, a gente vai ter que delegar talvez pro comercial. Olha, é liga pro cliente, pede uma evolução, né? Na primeira é fallar. A, na sequência, quando tiver hub é mandar para hub com uma comunicação falando para ele refazer. Eh, e no terceiro às vezes é mandar para um agente de A ou de A não resolver mandar pro consultor, pro mano. Mas só para É porque você o que você falou, eu entendi, isso aí, isso aí a gente já tem uma piada, ele vai pendenciar a frente, o verso, vai colocar lá o motivo da pendência, a foto tá desfocado. Aí o orquestrador que vai saber o que vai fazer. É que nem a Tati falou, vai ter os momentos, vai pro site, vai pro consultor, enfim. E aí aqui nesse penciar na minha cabeça, vai ter os mesmos motivos do documento específico também. Não tem outro. É ou perenciar aquele é porque vai ter essa parte de notas.  
   
 

### 00:17:14

   
**Tatiana Nogueira:** É assim, para mim não precisaria selecionar. Ah, tá, entendi. Atividade como já era. Eu tenho o motivo da pendência do documento específico e aqui hoje quando eu clico em aprovar rejeitar, abre um poppzinho, né, para botar uma descrição. Nota aqui na descrição. E é o que vai ter só uma descrição aqui que é é só de referência, sabe? Ah, eu percii, bá blá blá, se quiser alguma nota opcional, motivo, motivo tá em cada agora. É, eu acho que a única coisa ruim disso de não ter padrão que é que nem a gente faz parte, que ele pode selecionar, é para analisar dados, né? Então, tipo, como é que eu vou analisar? Vai ter no subitem, no subitem tem o específico, vai ter o documento de identidade. Put, a frente tá desfocada, tá bom? Mas é uma lista fechada de motivos que você podeciar o disparo que mostrar na rub também tem uma conexão é o que vai determinar por motivo e que ele é que ele é sei lá restrito que resolver se é um motivo resolvero boa aí gente então pra gente organizar aqui então ficou claro para todo mundo o que que é se decisões assistidas como vai funcionar, tal.  
   
 

### 00:18:29

   
**Tatiana Nogueira:** Acho que é o momento pra gente tirar dúvidas mesmo. Eh, e aí estando claro para todo mundo, acho que é entender. Eh, por exemplo, a parte de CJ tá pronta ali, né? Já tem o Não, não, a Ah, não, o o Discovery, né? Não, tá pronto. Agora só me expressei mal. Foi mal. Não, bem avançado. Beleza. Vocês estão desenvolvendo aquela tela inicial. Volta lá. Essa telinha que vocês estão desenvolvendo essa tela aí. E entra aí. E todo esse bloco em cima, só essa parte da vistoria, só o botão lá da vistoria. Botão só isso aí para baixo que não. Resta, mas é porque é para baixo. É da não. E esse botão tá no radar também. Só esse bloco do meio da gente também já. Mas a gente, pra gente começar a criar tarefa de vistoria, a gente precisa que vocês terminem de fazer essa implementação. Ah, é. E a gente pode passar, talvez, ah, isso é importante, a gente pode passar para vocês talvez o o repositório e falar: "Cara, aqui não é melhor que vocês vão fazer".  
   
 

### 00:19:32

   
**Tatiana Nogueira:** Mas eu acho que não vale a pena a gente priorizar isso, é porque daí entra é mordar a gente, mas o o Kauan tava ele tava perguntando isso, eh, porque ele já queria acelerar isso. Então, mas isso é importante a gente alinhar aqui, por a gente tá falando de ter isso pronto em Q2 para essa estrutura de vistoria, renda e residência e biometria, coitado, biometria e documentoscopia. Eh, então a gente tem que se alinhar de, tipo, eh, dá para eles irem fazendo, tem que esperar quando que vocês vão conseguir então nível de paralelismo, para mim essa esse top aí, a gente tem que na próxima semana e assim não tem nada de novo aí. Nota já existe, a tela de resumo já existe, são uns card que é só tá histórico, já existe, a barra de cima tecnicamente já existe com uma pequenas variações, tem nada aqui pra gente levar, mas não dá para eles mesmo se a gente finalizar sem, mas mesmo sem ter finalizado, eles não podem começar a trabalhar, não. Eles não, eles não podem começar a trabalhar necessariamente codando ali, mas é eh cada um tem que ver o que tela. Isso já tem que estar pronto. Assim, adianta esperar seu direitoso, por exemplo, ficar pronto a tela, né, para falar com formalização para descobrir quais são isso já tá em paralelo.  
   
 

### 00:20:46

   
**Tatiana Nogueira:** O discover, eu acho que os discover estão prontos, né? Hoje vai consultar esse dado, mas não, a gente tem outras coisas que dá para trabalhar antes de chegar nessa tela, a gente tá criando um componente primeiro, o pronto bonitinho, aí tem a parte de busca de propostas e aí a gente chega nesse cara. Mas só para entender se já dá pra gente, se a gente quisesse hoje começar a trabalhar, não dá, porque ainda não tá disponível. A gente tem uma conversa de refinamento hoje. Exatamente. É hoje. Exatamente. Já vai. O Caô vai est com a gente, então a gente vai conseguir entender esse time. Diga, Ronaldo. Vamos lá. Eh, eu não sei se vocês já têm a resposta lá em CJUS, tá? Mas que que eu, tecnicamente, o que que eu preciso fazer para incluir uma tarefa nova para aparecer aqui desses sentidos? É, não sei se vai puxar spike também, Lucas, para, pelo que eu vou dizendo, você falando a listagem de tarefa. Que que eu faço para aparecer na listagem? Ela tem que tá no, ela tem que tá no gray zone vindo do orquestrador, tá? E aí a gente tá buscando o do orquestrador desses zon da lap.  
   
 

### 00:21:56

   
**Tatiana Nogueira:** Então eu tenho, então em teoria, tipo, é automático, eu tenho, eu tive um stack na lap que deu grezone, ele materializa ali. Então em teoria aqui não teria nenhum desenvolvimento extra para ele não para acontecer. Perfeito. Eh, se a gente combinar direitinho, será que eu já não consigo? Imagino eu que a binha de vistoria ali é um componentezinho que eu tô adicionando no repositório. Iso. Se a gente combinar bem, não daria já para ir paralelizando esse ponto. Eu imagino que seja esse o trabalho que cada squad vai ter que ter, né? Talvez com algum nível de integração, com com os botões do rodapé ali, que ainda não estão prontos, talvez. E tem uma vantagem que a gente conversando hoje já, se a gente já sair com uma boa decisão já começar a desenvolver do lado de user assistoria particularmente, outros times que quiserem já podem começar a copiar a estrutura que vistoria tá usando, entendeu? Tipo, quebrou um pouco as pedras iniciais já, entendeu? E é uma dúvida, é essa exatamente uma dúvida que foi o que o Ca perguntou também lá no quem vai começar a fazer isso primeiro vai ser tudo de uma vez? Todo mundo tá atacando no paralelo.  
   
 

### 00:23:03

   
**Tatiana Nogueira:** Tudo de uma vez, gente. Tudo de uma vez. Tá, tá todo mundo já pronto. A gente reza e vai dar certo. Porque seria legal assim se tivesse alguém mais avançado pra gente já tipo ir testando primeiro caso, mas se vai ser tudo no paralelo. Alguns sa começar primeiro que não tá, mas o primeiro que ficar pronto, tipo, a gente tá usando ele como Uhum. Testa, tá? Beleza, para vocês verem, tá? Vai lá. Eh, mas então acho que é isso, sim. Eh, daí agora dentro de cada CJB que tá bem redondinho, maravilha. Eh, só o prazo que daí acho que também tá, mas o prazo é vamos falar de prazo final de certo tudo. Isso, tudo mas as tarefas os concorrentes com pacote total, certo? Eh, mas se a gente conseguir de alguma forma paralelizar, né, essas tipo não destravar o trabalho de todo mundo, é super tranquilo. Acho que é, acho que desse jeito só tô tranquila. Aí agora Lucas de Gui e Henrique também da parte de vocês ali de ter o componente ali com essas ações diferenciar. Tem um ponto que o Aurélio trouxe, tipo, da onde vocês vão pegar essas informações?  
   
 

### 00:24:20

   
**Tatiana Nogueira:** Vocês estão confiantes? Tem dúvidas? Senão é a hora da gente discutir. Tem uma dúvida que eu não sei se a gente já bateu o martelo de onde a gente falou de ter uma lista centralizada de pendências. A gente já se acertou. Onde fica isso? Seria minha pergunta. Senão é um ponto que a gente tem que se acertar. Jiz, eu entendi. Não, não, não. Eh, a gente tem a a lista com textinho mesmo de do que acaba tendência. Ah, tem, ó, presta atenção. A gente a gente falou de centralizar isso em algum lugar para não ter isso pulverizado, porque são muitos motivos. É uma planilha gigantesca ali com motivos possíveis. Eh, a gente bateu o martelo já de onde a gente vai colocar isso, senão é um bom ponto pra gente se alinhar e falar, vai ficar em tal lugar um repositório específ. Isso tem que ser algo flexível, porque é uma coisa que muda constantemente ali, tipo, pode sair um, pode entrar outro. Tanto que eles falaram que aquela lista gigante que eles passaram pra gente, já tem um monte de coisa que não usa. A gente tá atualizando, tem pedir pra pessoa de formalização os motivos certinhos dentro do da nossa.  
   
 

### 00:25:18

   
**Tatiana Nogueira:** Não, mas a gente vai fazer do zero. A gente vai fazer os novos, né, para ficar. Tá bom, já vai limpar, né? Mas aonde vai ficar preparado? Tem esse só que daí, tipo assim, não são nem esses, sabe? Tipo, é isso aqui, ó. Falei, galera, generaliza lá o que tem que ter, agrupa lá que a gente vai decidir depois. Essa planilha hoje é uma métrica deles lá. Eu falei para eles que vai mudar tudo, né? Hoje eles me verificam o que que é pendência e refluxo, porque refluxo normalmente é um erro do consultor e aí a viso t consultor recebe menos comissão assim. E como aqui eu falei, galera, aqui é tudo novo aqui, conseguir isso. Eu falei lá, nem vou pensar nisso. Boa aqui. Mas aí tem esse ponto que o Ronaldo falou, aonde tecnicamente deve ficar essa lista? É em cada componente. Em cada componente. Mas então vai, vocês vão quebrar. Então, tipo, ah, isso é deoria, não. Não sei se eu ficaria, não sei se eu deixaria em cada componente.  
   
 

### 00:26:10

   
**Tatiana Nogueira:** Eu acho que fazer um repositório separado e lá dentro do repositório tá separado ficaria melhor. Tipo, alguma coisa, uma classificação, eu acho que é melhor. Mas quem queria e aí cada um faz um PR com as suas alterações. Foi isso que eu perguntei naquela trad. Talvez o que não tem dor tá caindo pra gente no geral, tá? que eu mandei lá. Por isso que eu perguntei desses motivos, sabe? Se deveria cada componente entender a regra de negócio de alta para poder listar os motivos e criar essa gente consome, né? O repositório vai consumir do que vocês marcarem. É, eu acho que cada um tem que fazer sua lição de casa de entender os seus motivos pra gente poder colocar em algum lugar. Esse lugar eu acho que não deveria estar pulverizado em todos os componentes, senão tem que ser um lugar comum, senão vai ficar complexo pra gente ficar consumindo isso. Inventar uma implementação diferente para cada um. É exato. Acho que a estrutura tem que ser meio padrãozona mesmo. Mas seria uma P que você pode filtrar por por componente que você é biometria. Lista todos os elementos da biometria, né?  
   
 

### 00:27:12

   
**Tatiana Nogueira:** Documentoscopia para atualizar a mesma coisa. Você consegue deixar uma marcando a gente tipo meio que fazendo followup com eles lá? traz a lista de dessa relação revisada. Isso, mas marca a gente já cobrando ele, sabe? Tipo, ah, é para quando vocês vão conseguir ter coitado. Só para uma menina certinha, ela tá fazendo tudo lá. Ela vai entregar para mim. Eu pedi para ela frisar o olho para chamar mais gente. Ela quer fazer sozinha. Nesse exato momento, pedir para alguém, essa pessoa tá sozinha, é uma frase muito aqui dentro. Então, mas que que você acha que faz mais sentido ficar com a gente mesmo? Tipo, porque daí senão eu pego essa frente aí para organizar com essa moça aí que eu não sei que é acho que a gente não, acho que tem pontos que dá pra gente separar aqui. Uma coisa é a estrutura, tá? Aqui eu acho que até pelo time das coisas talvez tenha que ficar com a gente. Eh, e outra coisa é os dados que vão estar nessa estrutura. Aí eu acho que aqui é cada um cuidado do seu. Tipo assim, da tabela que a gente montou tem vistoria, documento de identidade, biometria, renda e residência.  
   
 

### 00:28:17

   
**Tatiana Nogueira:** Tem todos. E o dele vistoria aí aqui também. Isso fechou. E aí tá aí Ronaldo, é bom isso porque em contrato também tem um motivo para cancelar um contrato. Nenhum analista vai usar isso que nem eu comentei com a TA porque ninguém vai resolver, não vai gerar um novo. Dá para gerar um novo na primeira entrega porque não tem calculadora e ninguém vai cancelar também. Não deu. O cliente não gostou, ele vai pra esfera antiga. Vamos papel lá. Beleza? E esse também tem motivo do cancelamento. Daí é por fraude. Um outro motivo. A gente tem que deixar isso licitado lá pro pro pros para analista de formalização apertada, tá? Então já estão começando a fazer, por isso que eu fazer o spice lá. Então a relação, o Gui já tá puxando ali, tá fazendo a boa ação aí de puxar com o time de formalização de todo mundo, né? Daí até sexta é a previsão de ficar pronto. Daí você compartilha com a gente naquele canal de core components, por favor. Agora eu não tô tendo visibilidade ainda de tipo não tá na minha cabeça, como que vai ser isso?  
   
 

### 00:29:15

   
**Tatiana Nogueira:** Quem tem que fazer o que quando, tipo tem nessa lista, como é que eu estruturo isso na arquitetura? Isso que eu precisava, sabe, eh, desenhar melhor. Ah, é. E essa lista ela vai ser vai do nosso, vai a lista em si, ela vai ser uma API, tá bom? Eu acho que não precisa de interface gráfica aqui. Acho que só backend, mesmo que isso tem atualização frequente, não é bicho de outro mundo chamar o API, eh, que ela tem uma, que nem o o Henrique tava falando, ela vai ter que ter uma busca por alguma categoria, sei lá, biometria. Aí ela retorna tudo que tá categorizado de biometria e ela vai ter que ter uma forma de cadastrar isso. Então, não inserir ou atualizar, atualizar, acho que dá para pagar e inserir. tira um tira um update do esquema aqui. Então ela teria que ter como você inserir, eh, apagar ou desativar, né, se a gente quiser um soft delite e buscar por uma categoria, tá bom? E aí, que que que isso vai funcionar? Toda tarefa que for ser realizada, que vai que tem a opção de pendência, eu imagino que talvez seja todas, vai ter que no momento que o cliente clica no penciar, bater nessa PI, passando o tipo, a categoria que ela quer buscar de pendências.  
   
 

### 00:30:29

   
**Tatiana Nogueira:** E aí retornar essa lista e exibindo a tela pro cliente, pro pro analista. Pro analista. Fala, Gu. Eu tenho uma dúvida dessa tela. Vocês querem reagir falta aí? Não, acho que beleza. Tá. Acho que só para reagir. É. Daí quem que vai tipo ter a ali tá completa, beleza? Cada um vai falar ter a relação dentro do componente ali de qual ele pode selecionar cada componente, mas essa ação ali de tirar, deletar é a gente. Aí eu acho que a minha sugestão seria a gente acho que cadastrar cada um, cada spé pode cadastrar o seu contexto, mas a estrutura para armazenar isso é isso. armazenar e buscaros car implantarração. Bom, então a gente tem que criar, não. Sim, a gente tem que criar um repositório. Tá bom. É, beleza. Fala aí aí, ó. Mas esa aí só um ponto. Essa forma de exibir a pendência ela deveria ser padrão. Isso que deve ser esse motivo. Na verdade, aí é que é do componente, né? A gente pode conversar com o pessoal.  
   
 

### 00:31:38

   
**Tatiana Nogueira:** De repente eu falo até com o Mateus Alcobo, a gente cria um widget. É, então porque deveria ser igual para todo mundo. Se a gente deixar todo mundo implementando no seu, vai ficar vai virar que mudar lá, mudar cá. Tô seguindo essa estrutura para isso. Ele informa um motivo e vai vir um comentário sobre aquele motivo para detalhar um pouquinho mais. Aí lá para, por exemplo, para orquestrador vai ser super fácil assim, mão na roda. Vai ler o o comentário, falar: "p\*\*\*, esse comentário aqui precisa solicitar um novo comprovante dentro da política". Aí manda lá pro Nar. É, mas como é padronizado, dá entendo que sei todos os que teria aqui que Mas isso tá dentro da de uma subtarefa. É, é por isso que eu falei que é o ponto polêmico, porque em teoria a gente conversou de fazer todo o miolo, todo a parte externa e o miolo fica com cada componente, mas essa parte é uma parte reutilizável. É uma parteutilizável que tá dentro do Mas é que que eu acho que é mais fácil. É mais fácil alguém fazer a boa ação, sei lá, o time do time do Loucas faz para todo mundo, entendeu?  
   
 

### 00:32:38

   
**Tatiana Nogueira:** Tá dentro que vai chegar primeiro. Hã, o único ponto é quem chegar primeiro faz primeiro. O cara que for primeiro ele vai quebrando. Quem chegar primeiro, quem chegar primeiro faz algo reutilizado. Ser difícil. Não, não, gente, é um modal. Eu sou só falando só falando pra gente padronizar. Talvez eu citei o esse aqui porque ele é um diferentão assim, né? Então Gui, Lucas, quem chegar primeiro faz com o outro para definir como é que vai ser e a partir do momento em que um começar a definir, avisa fazendo aqui o para ninguém mais começar a perder tempo fazendo também. Isso. Sinalizar quem chegar primeiro, sinalizar pro outro que vai fazer isso mid tem muito inventar muito. Beleza, acho que alinhamos tudo, né? Tenho dúvida daquela tela só que Ah, fala aí que aí aí, ô Lucas, eh, aqui tem um ponto, tá? Para residência, só para contextualizar, é porque daí o que que vai rolar na residência? Às vezes o comprovante que ele envia tá fora da validade, já passou 90 dias, mas o crio com o CPF dele também devolveu que o endereço é o mesmo que tá no comprovante.  
   
 

### 00:33:55

   
**Tatiana Nogueira:** Não preciso recusar a atividade, eu posso aprovar ele porque tá atualizado no crio o endereço. Por mais que o comprovante esteja antiga, não preciso pedir um preciso fazer essa cagada. Uhum. E aí o que que o o consultor, o analista de formalização normalmente faz? Ele caga pro que tá aqui, que é o que veio do Lid deform e pega o que tá no crio para preencher ali certinho o endereço dele. E aí precisaria ter essa edição aí na nessa tela. Só que aí seria nessa tela, seria na tarefa. Seria na tarefa. Essa é a tarefa. Essa é que aqui é que aqui na minha opinião aqui é aqui é o visualizador é o resumo. Mas tem que ter edição aí, não é na tarefa para editar o endereço na tarefa micro tarefa. É, então, mas aí a gente teria que dar edição de tudo ali. Ali é geral para todo mundo. O que é específico tem que tá na tarefa ou vai lá no visualizador de lápis lá e edita lá. Tudo isso aqui é uma tarefa. Hum. Isso não é o visualizador aqui é assistir. O resumo da proposta tem um botão ali de poder te editar.  
   
 

### 00:34:58

   
**Tatiana Nogueira:** ee levar para algum lugar, não é? É porque pensa que vai chegar assim, vai chegar a tarefa para ele validar a residência. Aí ele vai chegar lá do nome da mulher, mas daqui vai pra base de clientes, mas eu não acho legal a gente sair, fazer uma analista sair daqui para Sim. É, mas é isso que a gente tá falando, ficaram decisões assistidas à edição. É, então mesmo, mas é, mas gente, assim, minha opinião, tá? Eu acho que se a gente der edição aqui, a gente vai ter que dar edição para tudo e a gente abre a porteira para querer adicionar tudo quanto é coisa aqui. Então, das duas uma, ou a gente joga o o usuário, né, o o analista, o consultor pro PCOF onde ele edita essa informação, ou coloca os campos na própria tarefa, naquela tela anterior lá, para ele imputar lá. E aí lá mudando lá, reflete aqui, aí vai ter que acrescentar coisa, né? Porque aqui a gente vai abrir uma porteira deveria ser genérico para todo mundo. Vai começar a ter customização aqui. Mas colocar lá que não é que aqui é igual para todo mundo não. Visualização de le igual para todo mundo. Não, aqui o resumo da proposta é igual para todo mundo.  
   
 

### 00:36:11

   
**Tatiana Nogueira:** Por isso que jeito fazendo o resumo é igual para todo mundo. Resumo é igual. condições da proposta é igual para todo mundo. Só muda o a primeira binha. Isso. Mas vai mudar isso aíando, ó. Só vou dar o susto agora. Quando chegar a calculadora vai ter que ser diferente, não vai ser uma tarefa da calculadora, ela vai ter que ser mutável e qualquer pessoa que abrir esse leíd aí vai poder mexer na Mas aí a gente trabalha com perfcionamento, não? A gente faz o que tem que ser feito na hora na necessidade. Então, mas esse é uma necessidade da residência agora. Não é o que eu tô falando. Se ainda não tem a calculadora, eu acho que eu não vou conseguir. Esse da Quantos casos são desses? Todos. Quase todos, porque é 80%, né? A a primeira aba que é só é sempre mudar endereço. É só mudar endereço. Isso. Cand. Eu faria o que o Ronaldo falou. Eu colocaria na primeira aba porque senão eu vou habilitar os campos todos para edição para o cara na parte de de tem que ser na primeira abação.  
   
 

### 00:37:12

   
**Tatiana Nogueira:** A gente vai levar o dado mas pensa assim não, mas pensa assim óar um condicional pendar o endereço é pendencial pendencial o endereço tá diferente. Ah, pode mudar. É, mas pensa assim, ele tá na tarefa de residência, primeira aba residência. Aí ele vai validar lá o endereço, vai falar: "Putz, tá, não tá certo, eu tenho que editar o endereço aqui mesmo, por que que eu vou para aa do lado?" Onde tá o endereço? Aqui no resumo da proposta, não é nessa daqui de documentos. Ele vai tá aqui só o comprovante e aí quando ele for ver os dados da proposta comida do cliente, ele vai ter que voltar para outra t para alterar ruim essa experiência. Não, isso eu concordo. Por isso que todos os dados já deveriam dar aqui e já deveria darção aqui, né? Só como um contraponto sobre o que você tá falando. O caso do cara que tá fazendo de home que ele vai comparar, eu vou colocar uma edição. Se a gente colocar edição só do nome da do endereço, eu vou colocar paraa vistoria, eu vou colocar para todas as todos os outros componentes aí. Possível edição de endereço, troca de garantia. O esforço não é o mesmo, porque a gente todo item que a gente vai ter que, o analista vai analisar, vai ter que colocar aqui.  
   
 

### 00:38:26

   
**Tatiana Nogueira:** A gente vai ter que quem é item. É, eu tô com uma dúvida, eh, tá divergente o endereço do crivol endereço do comprovante e aí a gente e considero que você falou é qual que ele vai editar. E, por exemplo, eh, o cliente hoje o que que acontece? Ele forma um CF, ele tem que falar o número. Aí ele vai lá e fala que o número é 30, mas na verdade é 28. O comprovante de residência, tá lá que o comprovante ele não foi isento porque errou o número da casa, tá? E a política consulta aí se o número bateu com CEP, a rua, um monte de coisa de regra assim. Uhum. Errou o número, não vou deixar o cara, não vou barrar o cara de seguir na esteira. Pedi o comprovante e mandou o comprovante lá, fala que o número é 30 da casa dele, não, 28 que ele me falou. E o crio também deu 30. Ou seja, eu tenho que atualizar a ficha do cliente como endereço correto dele, que é o número 30 da casa dele. E quando eu for vincular o Gravame, eu preciso ter esse endereço certinho e o nome da casa tá vinculado a pessoa, que é o que tá no crio.  
   
 

### 00:39:35

   
**Tatiana Nogueira:** A gente usa o do crio por norma da galera de formalização, que é o mais correto, é sempre mais atualizada, a busca foi feita agora e dá no cenário que o documento de residência tá vencido e o cribo consultou hoje, eu sei que tá certo. A gente, ao invés da pessoa ter que digitar, ter um lugar o endereço correto, ela ter só o botão de aprovar o comprovante residência e isso atualizar automaticamente com o endereço do Pode ser do Pode ser. Só que daí o que que tem que fazer no crio é fazer o output para pro critério da política lá que consulta a residência do cliente e trazer o output de todos os dados de residência lá. É isso é com motor e tem que buscar lá em Decision na AP de output para poder utilizar aqui. E aí eu não sei com fica, eu tenho receio de coisas mudando assim por debaixo do capô não e a gente não sabe se isso pode afetar o orquestrador e a gente acabar, a minha preocupação é colocar coisas que são muito específicas de de cada componente dentro da visão completa do CJ to era para ser um genérico possível trazer trazendo como é home, tá gente? Home tem dois formatos para tarefa, que esse tarefador é muito baseado no de home. Ele tem o formato que, por exemplo, de a parte de laudo, que é meio que a vistoria de home, tá?  
   
 

### 00:40:51

   
**Tatiana Nogueira:** Lá eu tenho campos onde eu preencho o valor da garantia. Eu preenchi aqui, ele atualiza a ficha lá, então replica mesmo, ele replica o dado. Tem o outro formato que é a tarefa não tem nada, ela só tem o concluir. É. E aí quando eu preciso fazer a edição que eu tenho que fazer de dado, eu vou lá na ficha e altero lá e fica mais seguro. É só o resumo, gente. É uma versão escondida do topinho que tem aqui. Se a gente pega e coloca edição aqui, a gente tá duplicando o código que é super complexo, cheio de validação de de entrada lá do visualizador para cá. Aí tudo que a gente mudar, ah, vamos colocar a edição, mas agora não pode mudar o dado por tal característica. Vai mexer aqui e vai mexer lá. E aí acho que fica mais controlado. Então, tipo, eu tô tenho a tarefa primeira aba, eu só só preciso mexer nela e eu sei o que eu posso e eu não posso mexer, vai tá tudo lá, né? E aí reflete na na ficha, então na proposta a gente pode até trazer o preview do endereço aqui, se a gente quiser. É, mas é isso que tem que fazer.  
   
 

### 00:41:53

   
**Tatiana Nogueira:** Outra tela, pelo que eu entend que ele falou, mas se alterar aqui vai refletir lá nação do app. A mesma coisa se a gente alterar lá vai ter que refletir aqui. Não é a mesma coisa. É porque aqui é aqui aqui pelo que eu entendi. Não, porque pensa assim, o analista ele se confunde muito. Se se você deixar ele pode fazer aqui, pode fazer ali, vai esquecer alguma coisa, vai faltar. Se tá lá, ó, você tem que fazer essa tarefa e lá tá falando, ó, tá certo o endereço, tá? Não tá, já altera aqui. Aes de erro é menor, entendeu? É, eh, eu, eu concordo com você, Érica, que a validação que a gente colocar aqui na tarefa, a gente teria que colocar lá no visualizador de lápis quando ele tivesse edição, mas o ponto é aqui, eu tô editando só o que precisa ser editado e só esses campos. Tá colocando uma ação de edição lá enquanto tem aqui e aí a gente vai bagunçando. Então, o bundo ideal é ser tudo lá, na verdade, tá? Aqui você só fazer a tarefa faz a decisão, né? Tipo, é a Exato. Que aqui, beleza, a gente vai ter que depois associar lá.  
   
 

### 00:42:50

   
**Tatiana Nogueira:** que foi alterado lá por causa de uma tarefa X, você sabe? É que na tarefa. Então é que assim, minha leitura, tá? Não preciso sou dono da verdade, mas assim, o mundo mais simples de todos de implementação seria ele vem aqui e fala: "Ó, tá, ele teve um GR zone desse desse cliente, ele pode ir lá na ficha do cliente, ele pode ver um resumo aqui da situação, mas ele vai lá na ficha do cliente, ele edita, arruma o que tem que arrumar, volta aqui e fala que agora tá aprovado. Esse sistemicamente, porque eu não tenho essa duplicidade de edição de dados. Essa edição de dados só acontece lá no num ponto único. É que a maior parte dos casos é assim, eu trouxe a opção da gente fazer, mas fazer nesse componente que é customizável, porque senão a gente aquele resumo da proposta vira ficha, ela ele vai ser exatamente com o visualizador de lápis, vai, ele vai, ele é ele é pern ser um visualizador, ele vira ficha, tá? Ele vai ter edição no futuro, a gente vai ter que evoluir para poder editar lá. Uhum. E decisão sempre vai ficar nesse aí. Sim. É. Sim, são as duas grandes features que são pro resto da vida.  
   
 

### 00:43:56

   
**Tatiana Nogueira:** Imaginou isso. Mesmo eu penso porque sempre vai ser duas A para todo mundo trampar, né? Eu vou abrir do Guilherme duas Apreo mais tudo. Provavelmente a calculadora vai ter que estar no visualizador de lab. Só tô pensando agora. Vai, vai. E se tiver lá vai ser sempre isso, né? Que eu resolvo a tarefa. Não sei se não sei. Acho que calculadora tem que tá decisõ é uma tarefa é a calculadora. de crédit ou comercial tarefa assim é não, mas é crédito tem que alterar vai tá a tarefa ali, você tem que fazer o cliente da crédito para aprovar o crédito manual. É só que eu tô lá com o consultor negociando. Pô, Guil, não quero mais 10.000. É, mas daí é uma tarefa do consultor, você tem que fazer o cliente escolher uma oferta, daí ele vai ter a calculadora para o único chegar na oferta que ele quer. O único ponto ruim de tá associado a uma tarefa é que uma tarefa acontece num momento específico. É, se o cliente quer avuso em algum momento físico, então vai ter que ter nos dois. Vai ter que ter nos dois.  
   
 

### 00:44:54

   
**Tatiana Nogueira:** É. E esse é um dos desafios que a gente tem lá em home. Por exemplo, o valor da da garantia, você atualiza ele na tarefa de análise de risco imobiliário lá, de parecer de risco imobiliário. Eh, se o cliente entrou num fluxo muito doido lá pra frente, que já não tá mais gerenciado pelo pelo nosso administrador, tá no PFI, a galera tem que fazer umas gambiarras para poder imputar essa informação a qualquer momento, sabe? Uhum. Eh, então, por exemplo, se a gente tem a calculadora, ela vai ter um momento com uma tarefa específica, que ela roda, vai acontecer, mas pode acontecer do cliente chegar ali num momento que não tem nada a ver com isso e ele falar: "Mas e se eu mudar para pedir 41, isso acontece muito". Mas isso aí a vantagem do do componente ser individual e fechado no sem depender do que veio antes, do que veio depois. Aí eu só mando a URL para ele, o cara entra na URL e resolve, tá? Mas aí, ó, gente, temos 3 minutos só paraa gente fechar. Como que a gente vai ficar com essa parte de edição ali? Vai ficar, vocês concordam em ter dentro da tarefa? Porque daí os componentes que teriam que colocar, né?  
   
 

### 00:46:05

   
**Tatiana Nogueira:** Eu acho que tem que ser. Eu, André, acho que tem que ser. E não é para tipo tirar o meu da do, até porque eu não adianta nada eu tirar do do CJUS porque cai. Mas o lance é que eu acho que tem a ver com porque são regras de negócio, são o comprovante, o a tarefa específica que vai decidir o que que tem que ser feito. Então eu acho que faz mais sentido ficar dentro do universo do componente. Eu entendo 100% o que que a a o que que a Érica tá falando de dar experiência, de você ter que trocar, mas é muito complicado nesse momento, eu acho, paraa gente tentar aumentar muito a capacidade que a gente tem de editar tudo em qualquer lugar, entendeu? Eu acho que a gente pode dar um double check com Aurélio para ver se ele tinha alguma coisa na cabeça dele e aí eu posso fazer isso e levar para vocês no canal. Eh, mas eu também tendo a concordar com o André que deveria ficar dentro do componente ali. Então, acrescentaria para pros meninos aqui, Lucas e Guid. Não tem, não tem. Tá bom. Então, pro Guid acrescentar os campos ali que ele poderia editar e isso refletir na tanto na LEP quanto na resumo.  
   
 

### 00:47:16

   
**Tatiana Nogueira:** Mas tá bom. Eh, faz sua oração aí para não ser isso. Olha chegar em casa. Mas daí a gente já a gente fala junto com a Auréli. Você vai ter que fazer o resumo. É, mas daí eu acho que eu gosto mais, sabe? Porque aquele é muito vai ficar muito ruim porque é só quando ele aprova, não é nemciar, não é uma falou uma outra coisa, tá? Só que você vai lá no resumo, você vai deixar editar só isso. Mundo ideal é que eu tivesse uma espécie de permissionamento. Então, por exemplo, ele quer editar as coisas de residência, só quando tiver, ele só quando tiver aquela tarefa, ele entra na edição, mas ele só pode editar as coisas específicas. Esse é um mundo de ter a mudar muito treinamento estando na tarefa ele já vai ver ali. Opa, tá aqui. Por isso que eu achei que deveria da proposta, porque aqui abre a gap para você editar a residência. Não. Sim, mas ele vai tá na aba do lado, entendeu? Como é que ele vai saber que tem que ir pra aba da direita para editar o endereço? lá vai est sempre os dados do cliente. Então quando ele for fazer abrir o comprovante, mas vai ter que ter um treinamento para explicar para ele se tá na Você tá na primeira aba, não, Pinets, eu concordo, mas se tiver tudo na primeira aba, ele já vai ver ali, entendeu? Mas tá bom, vamos, faz até sugestão, talvez mais trabalho cada tarefa individualmente, mas por exemplo, se é relevante ele ver o endereço do cliente, por que fazer ele trocar de abinha ali? Já mostra ali o endereço, ele vai abre a foto e já v o endereço. Todos os componentes vai ter que ficar fazendo essa regrinha de quais campos a gente vai ter que ficar trazendo para lá. sendo que tem ali. Então é editar na ficha mesmo, gente. Tá bom. Eu acho que a gente pode ter uma discussão bem rapidinha ali. Chama até a Carol porque acho que isso é uma questão de design também. Você coloca os seus pontos e chama a Aurélio também porque tem questão de esforço e desenvolvimento e aí a gente fecha. Fechou. Tá bom.  
   
 

### A transcrição foi encerrada após 00:59:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr