# **ð Observações**  

 jul. 1, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MDFUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?usp=drive_web&tab=t.k1svwlzdj2j0) 

  
  

### **Resumo**

Reunião abordou desafios de infraestrutura pessoal, progresso técnico de microsserviços e definições de status de sistema.  
  
**Otimização de setup operacional**  
Discussão focou na superação de dificuldades técnicas de troca entre computadores pessoais e corporativos. Decidiu-se pela recomendação de utilizar um KVM Switch como solução viável.  
  
**Atualizações de microsserviços**  
O kit de ferramentas de microsserviços foi aprovado e movido para a ramificação master. Investigações seguem sobre falhas na execução de demonstrativos de renda e residência.  
  
**Ajustes no fluxo backoffice**  
Implementação de novos estados de tarefa será gerida pelo orquestrador central. Nenhuma alteração de frontend será necessária para suportar os novos status de andamento.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Testar Acesso Remoto: Validar o uso do controle remoto via Google Chrome para acessar o notebook de trabalho a partir do computador pessoal.
  - \[Guilherme Malinski\] Pesquisar KVM Switch: Investigar modelos de KVM Switch para alternar periféricos entre o notebook da empresa e o computador pessoal, garantindo compatibilidade com alta taxa de atualização.
  - \[A equipe\] Acompanhar Testes: Monitorar o progresso dos testes em andamento e reportar qualquer necessidade de ajuste ou nova demanda que surja durante o processo.

  
  

### **Detalhes**

  - **Dificuldades de Setup de Trabalho**: Guilherme Malinski relata frustração ao alternar frequentemente entre o notebook da empresa e o computador pessoal, mencionando o desconforto de desconectar e reconectar cabos HDMI, mouse e teclado. Guilherme Malinski busca alternativas para utilizar o login de SSO (Single Sign-On) da Creditas no computador pessoal, embora Luiz Morais esclareça que o acesso ao ambiente Cloud da empresa em máquinas pessoais não é permitido por políticas de segurança ([00:00:22](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.gel1gtphv48t)) ([00:03:04](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.9ckot9oj2ilu)).
  - **Soluções para Acesso Remoto**: Luiz Morais sugere a utilização da extensão de Acesso Remoto do Google Chrome para controlar a máquina da empresa a partir do computador pessoal, permitindo que a pessoa trabalhe sem a necessidade de mudar fisicamente os periféricos ([00:02:12](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.tr3paisj71fh)) ([00:03:46](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.y4fs47innuw9)). Guilherme Malinski esclarece que, devido a restrições de permissão de administrador impostas pela equipe de TI, não consegue realizar essa configuração no momento ([00:02:12](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.tr3paisj71fh)) ([00:05:29](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.938lxfzer7fg)).
  - **Uso de KVM Switch**: Henrique Luiz Sousa recomenda a aquisição de um KVM Switch para alternar teclado, mouse e monitor entre dois computadores com um único botão ([00:06:20](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.xrx5dwinl0fi)). Guilherme Malinski expressa preocupação com possíveis atrasos (input lag) no uso dos periféricos, especialmente para jogos, mas Henrique Luiz Sousa afirma que, em modelos de qualidade, não há lag perceptível no uso geral ([00:05:29](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.938lxfzer7fg)). Henrique Luiz Sousa alerta que modelos de baixo custo podem apresentar falhas na detecção de USB, recomendando marcas conhecidas e a verificação da compatibilidade com a frequência de atualização (Hz) do monitor do colaborador ([00:07:54](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.lv06021bdzm3)).
  - **Atualizações de Microservices e Testes**: Thiago Lobo Da Silva informa que o Microservice toolkit foi aprovado e movido para a branch master, com acompanhamento dos testes de eventos em ambiente de stage junto a Vinícius Rodrigues. Embora erros de permissão de evento tenham sido contornados, Thiago Lobo Da Silva relata dificuldades na execução para income statement e prof residence, e está investigando o problema via logs do DataDog ([00:08:54](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.n5tlz0xeb1e9)).
  - **Progresso na Tab de Documentos**: Luiz Morais comunica que Mateus concluiu os ajustes na aba de documentos de renda e que a tarefa referente à residência foi iniciada, com suporte de Akira. Luiz Morais relata que realizou os merges necessários nas filas de renda e residência, incluindo uma refatoração em arquivos de vistoria e nas modais, com previsão de conclusão até o final do dia ([00:10:09](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.tn3b1mius6q4)).
  - **Discussão sobre Mudanças de Status**: Luiz Morais informa sobre uma atualização no backoffice: a criação de um status intermediário (de "Created" para "Pending/In Progress") quando um consultor atribui uma tarefa a si mesmo ([00:13:00](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.vrh1bpe80abi)). O grupo discute se seria necessário implementar um feedback visual adicional no frontend para diferenciar "aguardando análise" de "em andamento" ([00:14:04](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.67if1oedvkp)) ([00:16:14](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.nl2n19qoc8x8)). Guilherme Malinski analisa o protótipo no Figma e, após alinhamento com Luiz Morais, compreende que a lógica de atualização de status será controlada pelo orquestrador do sistema ([00:16:14](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.nl2n19qoc8x8)) ([00:20:02](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.xafdvqptnvbj)).
  - **Consenso sobre Implementação Frontend**: A equipe conclui que não será necessária nenhuma alteração no frontend para os novos status de "em andamento" ou "pendente", pois o comportamento alinhará automaticamente com o que já foi desenhado no protótipo ([00:18:16](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.ax0iil82ui66)) ([00:21:56](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.kkin8ak16lr9)). Guilherme Malinski confirma que, como o orquestrador gerenciará as transições de status (created, pending, completed), a equipe não precisa realizar esforço adicional de desenvolvimento nesta tarefa ([00:20:02](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.xafdvqptnvbj)) ([00:22:39](https://docs.google.com/document/d/1SVq8CPDhxXJJKsk8THcnGrsgTsfvCg-7YE4d7OVIAsQ/edit?ouid=108913238464406425154#heading=h.g9bi97bgli40)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=v9VVaIbcQkaGCxT1eaZwDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 1, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:22**

  

**Guilherme Malinski:** Fala aí, Luiz. Beleza.

**Luiz Morais:** E aí, Gui, tudo bom?

**Guilherme Malinski:** Bom dia.

**Luiz Morais:** Pessoal vai entrar, tá? Tem iniciou o teste do o do os novos componentes em stage.

**Guilherme Malinski:** Sim.

**Luiz Morais:** Entraram lá.

**Thiago Lobo Da Silva:** Buenos dias, pessoal. Beleza,

**Guilherme Malinski:** E aí, Thago?

**Luiz Morais:** Bom dia,

**Guilherme Malinski:** Belê.

**Luiz Morais:** beleza?

**Thiago Lobo Da Silva:** tranquilidade.

**Guilherme Malinski:** Mano, será que tudo que é com SSO eu posso usar o meu computador pessoal para trabalhar aqui?

**Luiz Morais:** Certeza que pode.

**Guilherme Malinski:** Porque nossa,

**Luiz Morais:** Eu eu meu pessoal falei

**Guilherme Malinski:** mano, cara, é muito ruim eu eu trabalhar com notebook aqui em cima da minha mesa, porque eu uso o teclado do notebook, daí aí eu tenho que pegar um cabo HDMI para ligar no meu monitor, eu tenho que pegar o meu mouse, desconectar toda vez no meu PC para ligar no no do trampo e o teclado também. Nossa, fica um saco depois, mano. Aí,

**Thiago Lobo Da Silva:** Não entendi.

**Guilherme Malinski:** como eu porque,

**Thiago Lobo Da Silva:** Não entendi o que você quis

  
  

### **00:01:25**

  

**Guilherme Malinski:** tipo assim,

**Thiago Lobo Da Silva:** dizer.

**Guilherme Malinski:** antiga, antes, até ontem, né, eu tava usando o notebook da empresa aqui para fazer tudo, né, e eu trabalho só com com coisa de login SSO, né, pô, eu só acesso o Figma, a minha agenda, o Slack,

**Luiz Morais:** Угу.

**Guilherme Malinski:** o Notion que eu tenho aqui, os materiais aqui, o sheet, sei lá, o confluence ali, mas é tudo com SSO. Não sei se tem necessidade de eu abrir ele na máquina da empresa do que abrir na minha aqui usando o meu login da Creditas, entendeu?

**Luiz Morais:** Você pode usar na sua, eu uso,

**Thiago Lobo Da Silva:** Ah.

**Luiz Morais:** tem horas que eu uso até no celular.

**Guilherme Malinski:** É, então eu acho que é o único que eu vi que não dá é o cloud,

**Henrique Luiz Sousa:** Okay.

**Guilherme Malinski:** parece eu não posso colocar o cloud da empresa aqui na minha máquina pessoal, tá ligado? Porque parece que daí infringe um pouco do de negócio de am

**Luiz Morais:** É isso. Nunca testei. É isso aí.

**Guilherme Malinski:** lá

**Luiz Morais:** Nunca testei. Mas sabe o que que eu faço? Eh, quando eu vou fazer coisa à noite,

**Guilherme Malinski:** quê?

  
  

### **00:02:12**

  

**Luiz Morais:** aí minha esposa às vezes reclam. Tem um cômodo aqui do lado que é onde eu fico, né? Tipo um escritóriiozinho. Aí coloco a máquina de acreditas,

**Guilherme Malinski:** Aham.

**Luiz Morais:** a tela, tudo. E aí quando ela fica reclamando, eu vou lá pro sofá e aí pego o meu PC pessoal. O Google Chrome tem uma tem uma uma área de controle remoto, de acesso remoto. Aí eu vou libero aqui no meu computador, no Google Chrome, e vou lá do sofá e fico mexendo no computador daqui.

**Guilherme Malinski:** Ah,

**Luiz Morais:** É muito legal.

**Guilherme Malinski:** sim. O o mano, o problema é que o

**Luiz Morais:** Aí assim, ela não reclama que eu tô,

**Guilherme Malinski:** o problema é o remote

**Luiz Morais:** eu tô do lado dela e adiantando a

**Guilherme Malinski:** play lá, o esse remote aí ele não funciona aqui no meu, eu não tenho permissão para para poder mexer.

**Luiz Morais:** não

**Guilherme Malinski:** Eu acho que como você é dev,

**Luiz Morais:** tem

**Guilherme Malinski:** você tem lá permissão de dev para mexer no em configuração do Windows, essas coisas, né?

**Luiz Morais:** a eh você tem que pedir permissão.

**Guilherme Malinski:** Eu não tenho.

  
  

### **00:03:04**

  

**Luiz Morais:** O pessoal de IM não deixaram,

**Guilherme Malinski:** Eu pedi, eles não deixaram, mano. Você acredita?

**Luiz Morais:** não foi?

**Guilherme Malinski:** Não deixaram,

**Luiz Morais:** Poxa,

**Guilherme Malinski:** mano. p\*\*\*, porque daí ia ser uma mão na roda,

**Luiz Morais:** é isso. Oxe,

**Guilherme Malinski:** porque daí eu ia usar o ambiente da do notebook no meu no meu PC,

**Luiz Morais:** que legal, cara.

**Guilherme Malinski:** tá ligado? Aí ia ser outra coisa. Mas, tipo, como não dá, eu vou tentando fazendo assim. Aí se eu precisar usar o cloud, aí eu ligo o notebook aqui, mexo nele rapidão e aí vou indo assim, sabe? Mas a maioria das coisas que eu faço não precisa. E é muito ruim, mano. Quando eu vou finalizar o dia aqui, aí, por exemplo, eu vou pegar para estudar, vou pegar para fazer alguma coisa, mano, já me dá uma preguiça só de desmontar o setup aqui e montar tudo de novo, sabe? É muito

**Luiz Morais:** É, pode. Você pode até pelo celular.

**Guilherme Malinski:** ruim.

**Luiz Morais:** Tem vez que eu vou lá no shopping para levar minha esposa comprar alguma coisa e ela aí eu fico abro o celular, fico olhando o código, estudando.

  
  

### **00:03:46**

  

**Luiz Morais:** Dá pra gente acessar tudo pelo SSO de qualquer

**Guilherme Malinski:** Ah, então então show de bola.

**Luiz Morais:** aparelho.

**Guilherme Malinski:** Achei que tinha algum problema com segurança, mas show de

**Luiz Morais:** Até agora eu nunca vi.

**Guilherme Malinski:** bola.

**Luiz Morais:** Não sei se é a questão do do da RLE de acesso também, né? Mas tenta para ver.

**Guilherme Malinski:** Sim.

**Luiz Morais:** Agora esse do Google Chrome foi cara,

**Guilherme Malinski:** Vou tentar.

**Luiz Morais:** depois que apareceu aqui,

**Guilherme Malinski:** Não, essa ideia é da hora.

**Luiz Morais:** parece que eu aprendi acesso remoto.

**Guilherme Malinski:** É na própria Windows. Você é Mac ou você é

**Luiz Morais:** No Google Chrome você instalou uma extensão no Google Chrome de acesso remoto e aí você libera primeiro na sua máquina.

**Guilherme Malinski:** o

**Luiz Morais:** Aí ele gera um código e um PIN. Pronto. Aí você pode ir em qualquer outro Google Chrome aí,

**Guilherme Malinski:** Tá.

**Luiz Morais:** no caso, vou no PC pessoal, tá no e aí entro, coloca o pin e acesso eh essa máquina da outra máquina, igual o Teamview, igualzinho o Team Viw,

**Guilherme Malinski:** Entendi,

**Luiz Morais:** só que você acessa pelo Google Chrome e é mais tranquilo de de instalar

  
  

### **00:04:34**

  

**Guilherme Malinski:** entendi. É um show de bola. E aí, para minha alegria, a minha webcam queimou, então comprei outra, vai chegar também. Aí vai ficar bom aqui agora. E aí, Henrique? Bom dia.

**Henrique Luiz Sousa:** Bom dia, Yes. Bom

**Guilherme Malinski:** Tava falando com a rapaziada aqui do Não tô aguentando mais trampar no notebook porque toda vez tem que desmontar

**Henrique Luiz Sousa:** dia.

**Guilherme Malinski:** tudo para ligar no meu pessoal de novo. Tava muito ruim. Nossa

**Henrique Luiz Sousa:** Pode crer,

**Guilherme Malinski:** senhora.

**Henrique Luiz Sousa:** cara. Você fala de montar na mesa,

**Guilherme Malinski:** Bora lá.

**Henrique Luiz Sousa:** você coloca um, depois troca pro outro. É

**Guilherme Malinski:** Isso tá ligado? Tipo, eu tenho que ligar o notebook.

**Henrique Luiz Sousa:** isso.

**Guilherme Malinski:** que eu ligo o HDMI no meu monitor principal para ficar com dois aqui, um maior e o e o do notebook. Aí meu mouse,

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** meu teclado da webcam. Nossa, aí é um saco fone. A hora que eu vou parar para mexer no meu pessoal, tem que tirar tudo do notebook da empresa e botar no meu de novo,

  
  

### **00:05:29**

  

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** sabe? Porque eu não tenho esse negócio do remote que o Luiz falou, eu tenho que pedir o código lá pro time de a liberar para mim para mim poder habilitar essa permissão. Só que eles não deixaram, né? Falaram que como eu não tenho acesso de dev, eu não posso tal.

**Henrique Luiz Sousa:** pode

**Guilherme Malinski:** E aí tava muito ruim. Aí eu fiz um esquema aqui para para logar só com SSO no Google Chrome,

**Henrique Luiz Sousa:** crier.

**Guilherme Malinski:** porque daí é normal, dá para usar. Aí, nossa, já me ajuda muito aqui, sabe? Aí se eu for, quando eu for usar o cloud, o notebook tá aqui do ladinho aqui, não precisa nem tá com essa gambiarra que eu faço na minha mesa aqui. Aí fica show de bola.

**Henrique Luiz Sousa:** Uhum. O comutador não te ajuda?

**Guilherme Malinski:** O quê? Ah,

**Henrique Luiz Sousa:** aquele um

**Guilherme Malinski:** aquele aquela hubzona lá que você, mano,

**Henrique Luiz Sousa:** eh

**Guilherme Malinski:** te falar que eu não sei, mano. Eu tava pesquisando, parece que dá um input leg do caramba nas coisas, mano, de de atraso assim, sabe, do mouse, com o teclado.

  
  

### **00:06:20**

  

**Guilherme Malinski:** Eu fiquei meio preocupadão assim, não sei, nunca

**Henrique Luiz Sousa:** cara e eu tenho aqui,

**Luiz Morais:** Dois.

**Henrique Luiz Sousa:** eu tenho, eu tenho aqui,

**Guilherme Malinski:** testei.

**Henrique Luiz Sousa:** eu uso, né? Não, não dá lag não, tá? Talvez para jogo aí seja, aí você possa sentir, não sei, né? Aí teria que testar,

**Guilherme Malinski:** Aham.

**Henrique Luiz Sousa:** mas no uso geral assim não tem lag não, nem para para digitar pro mouse nem nada, funciona super bem. E eu alterno entre máquinas aqui também com um botãozinho aqui, ó. Deixa eu ver se dá para mostrar aqui, ó. Esse botãozinho aqui eu viro,

**Luiz Morais:** Como é o nome dele? É comuta

**Henrique Luiz Sousa:** eu viro pro meu pro meu computador.

**Luiz Morais:** dois.

**Guilherme Malinski:** Da hora.

**Henrique Luiz Sousa:** Acho que é acho que ele eu conhecia por a KVM Switch.

**Luiz Morais:** Ah,

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** KVM.

**Guilherme Malinski:** A KVM. É isso

**Henrique Luiz Sousa:** AVM. É, aí você conecta o monitor,

**Luiz Morais:** О.

**Henrique Luiz Sousa:** o monitor nele,

  
  

### **00:07:04**

  

**Guilherme Malinski:** mesmo.

**Henrique Luiz Sousa:** teclado e mouse e ainda tem umas três, quatro portas USB o meu. Aí e eu conecto um o cabo USB e o cabo de monitor, um no da Acreditas e um no meu. Aí é um botãozinho que eu aperto, eu chaveio entre eles.

**Guilherme Malinski:** Aí você já veio os acessórios em cada em cada desktop ali.

**Henrique Luiz Sousa:** Chaveia tudo. É, eu aperto uma vez,

**Guilherme Malinski:** Entendi.

**Henrique Luiz Sousa:** o o meu monitor externo já carrega, já vira pro meu note e teclado, mouse, tudo para lá. Aí eu aperto de novo,

**Guilherme Malinski:** Da hora.

**Henrique Luiz Sousa:** ele volta pro pro note da Creditas. Bem

**Guilherme Malinski:** Ah, legal.

**Henrique Luiz Sousa:** legal.

**Guilherme Malinski:** Eu só fiquei preocupado com esse com esse atraso aí que pode ter, porque daí eu uso muito para jogar de noite também meu PC.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Aí fiquei pensando se ia atrapalhar um pouco, mas vou ver, vou dar uma olhada lá.

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** Tem um,

**Henrique Luiz Sousa:** para games eu não testei.

**Guilherme Malinski:** tem uns que é bem barato aqui.

  
  

### **00:07:54**

  

**Henrique Luiz Sousa:** Eh, então os bem barato não são tão bons.

**Guilherme Malinski:** Ah, então já não vou pegar

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** mais.

**Henrique Luiz Sousa:** eu tinha eu tinha comprado um de acho que 200 e pouquinho e aí quando conectava muito muita coisa nas portas USBs, ele meio que parava de reconhecer USB, né? Então,

**Luiz Morais:** Caraca, 200 ainda é ruim.

**Henrique Luiz Sousa:** tem que ser uns mais eh tem que ser uns mais de marquinha mais conhecida aí

**Guilherme Malinski:** Entendi.

**Henrique Luiz Sousa:** para garantir que tem uma boa qualidade.

**Guilherme Malinski:** Tem um que é da O Green que é muito famoso aqui. Eu vou ver, vou dar uma olhada em um aqui. Vou dar uma pesquisada mais top. Esse daí eu vi mesmo. Acho que tem bastante gente aí da Creditas usa esses negócios aí.

**Henrique Luiz Sousa:** É. E aí tem uns que você tem que ver o os herz de saída pro monitor também, tem uns que só trabalham em 50 Hz. Aí tem que validar com a capacidade do seu monitor também,

**Guilherme Malinski:** Aham.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** O meu é 240 aqui. Aí vou ter que achar um para 240.

  
  

### **00:08:54**

  

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Boa. Bora lá que tem esse teste rolando de auto. E eu vou pular para lá também depois.

**Luiz Morais:** Bora, bora. Eh, hoje em outro sentido aqui, Thagão.

**Thiago Lobo Da Silva:** Bora. Deixa eu só achar a tela aqui.

**Luiz Morais:** Oh.

**Thiago Lobo Da Silva:** Pera aí. Boa. Eh, eu passei a teve mais um Microservice to kit ontem que foi o Desce um pouquinho aí, Luiz, please. Ã, aí ó, esse não foi o de baixo que passei agora, 2896, o restructory, né, no flow de microservice to kit também. O Aurélio aprovou agora cedo, passei pra master e aí mandei pra Doni. E tô acompanhando aqui agora o Vinícius Rodrigues nos testes do evento no Instage.

**Luiz Morais:** Ia até perguntar,

**Thiago Lobo Da Silva:** Aparentemente.

**Luiz Morais:** esse aqui é aquele que ele tava dependendo.

**Thiago Lobo Da Silva:** Isso aí.

**Guilherme Malinski:** Isso

**Thiago Lobo Da Silva:** Eh, tá testando lá.

**Luiz Morais:** О.

**Thiago Lobo Da Silva:** Já conseguimos contornar um erro aqui que era do da permissão do evento, mas eh não tá chegando a execução para income statement e prof residence.

  
  

### **00:10:09**

  

**Thiago Lobo Da Silva:** A gente tá testando aqui, tô averiguando, mandei o Cláudio dar uma varrda aqui no data do Dog, mas e aí a gente tá realizando os testes também desse dessa política. No mais, é isso. Acho que todas as tarefas aí, tanto da política quanto do Microsoft do Kit, foram feitas aí hoje eh apoiar a galera noss testes aí e sem impedimentos, só controlando o que for possível aqui.

**Luiz Morais:** Boa. Ah, o Mateus já entrou na outra lá, mas ele terminou de e fez todos os mechos da tab de documentos de renda e aí eu já puxei a de residência. A o Akira também já está lá. Não sei se o Thagão tava acompanhando mais o Akira. Não sei se tem alguma novidade, não acontei muito bem.

**Thiago Lobo Da Silva:** Uhum.

**Luiz Morais:** Tava testando ainda a questão de flux stage aí agora apoiando o teste lá,

**Thiago Lobo Da Silva:** Isso.

**Luiz Morais:** né? Da minha parte eu fiz os mees que estavam na fila de renda e residência. Ah, teve até um lá que o Bertolío eh também envolvia alguns arquivos dele de diforia, porque precisamos fazer uma refatoração. Antes estava só como se fosse um contexto lá de gestoria, a questão das modais a refatoração para duas e deixamos só com outros aquele motivo lá.

  
  

### **00:11:43**

  

**Luiz Morais:** Eh, agora eu estou na modal de no na tab documentos da parte de renda que vai tomar com referência que o Mateus fez. Eh, eu essa pode não ser tão precisa essa estimativa, porque eu ainda tô eh iniciou tempo no backofice, mas eu acredito que eu termino até o final do dia isso daqui. Então é isso. Fora isso, tem os testes, os testes agora que já estão acontecendo na cal minha parte era isso. Tem po deles. Alguém tem posse dele, pessoal?

**Guilherme Malinski:** Boa. Do meu lado acho que não. Ô Luiz, acho que só pra gente só acompanhar os testes ali com a galera. Se for surgindo alguma coisa nova aí vai avisando a gente também se precisa mudar alguma coisa. Eu acredito que não, que a gente tava bem alinhado lá com o que a galera pediu. Até mudou bastante coisa, né, durante o processo, mas só para ver se vai ter alguma coisa nova aparecendo pra gente ir se organizando, tá? Mas no geral, parabéns aí pela correria. Acho que deu, tá dando tudo certo aí conforme o prazo que a galera pediu. E obrigadão pela parceria mesmo e vou agradecer o Alcova lá também,

  
  

### **00:13:00**

  

**Luiz Morais:** toda

**Guilherme Malinski:** que deu uma força pra gente aqui também. Então, muito bom. Aí, estamos quase finalizando esse Q2 aí, graças a Deus.

**Luiz Morais:** equipe toda correndo. Tem só uma coisinha Gui,

**Guilherme Malinski:** Pode

**Luiz Morais:** que na verdade não tá concluída para ficar de olho aqueles status lá,

**Guilherme Malinski:** falar,

**Luiz Morais:** o pessoal tá fazendo uma pequena moderação do back ending, eh, porque quando tá assinando,

**Guilherme Malinski:** tá?

**Luiz Morais:** ele tá continuando com o mesmo status, eles vão criar um novo status, aparentemente vai mudar para em andamento.

**Guilherme Malinski:** Tá.

**Luiz Morais:** E eu tinha até falado para vocês que não tinha tava um pouco diferente do que ocorria lá. Então, pode ter uma pequena mudança aí, mas eu acho que para nós eh talvez se tiver que fazer algum ajuste, alguma coisinha de aquela tagzinha dos documentos, sabe?

**Guilherme Malinski:** Sei. Aham.

**Luiz Morais:** Guardando análise, alguma coisa assim.

**Guilherme Malinski:** Sim.

**Luiz Morais:** Se você não quiser granularizar os status,

**Henrique Luiz Sousa:** Что?

**Luiz Morais:** a gente pode simplesmente ajustar o maper no fronte e seguir esse impacto no

**Guilherme Malinski:** Só uma dúvida,

**Luiz Morais:** protópico.

  
  

### **00:14:04**

  

**Guilherme Malinski:** mas esse status que eles estavam falando é o status do da do lead como um todo, né? Não do documento, certo?

**Luiz Morais:** Isso. Quando assina vai ter basicamente um outro status intermediário. Aí só para você dar uma olhadinha,

**Guilherme Malinski:** Sim.

**Luiz Morais:** ver se precisa fazer alguma coisa no fronte, porque é uma coisa bem sutil. por exemplo, aguardando análise para em andamento. Aí você vê se precisa fazer alguma coisa ou se não.

**Henrique Luiz Sousa:** Так.

**Luiz Morais:** Se precisa dar esse feedback do que aconteceu. Basicamente quando alguém ensina, eles vão mudar paraa pender andamento.

**Guilherme Malinski:** Tá,

**Luiz Morais:** Se você quiser esse feedback, você avisa, coloca lá no protóico, que a gente manda um PR

**Guilherme Malinski:** mas pra gente vai mudar. Isso que eu não não não entendi,

**Luiz Morais:** rápido.

**Guilherme Malinski:** porque se é o status da LAP, é só o orquestrador que deve fazer o ajuste para refletir o status conforme assina o contrato. Contrato assinado não tem a ver com documento.

**Luiz Morais:** É, tecnicamente para funcionar não precisa nada. Só se você quiser dar o feedback, porque isso acontece quando alguém assina, quando tá aguardando, ninguém, nenhum consultor assinou ainda, ele fica totalmente num status pendente.

  
  

### **00:15:10**

  

**Luiz Morais:** E agora quando alguém assinar vai aparecer outro status. Se você quiser dar esse feedback aí você avisa o que a gente faz lá. Senão você deixa seguir como antes, que não vai fazer muita diferença pro pra operação geral funcionário, entendeu? Só seria talvez um feedback de ex mesmo, dizer: "Opa, alguém aqui já começou a, um consultor já começou a a analisar, entendeu?

**Guilherme Malinski:** Assina. Você tá falando assinar contrato ou assinar colocar a tarefa para ele

**Luiz Morais:** Não,

**Guilherme Malinski:** atuar?

**Luiz Morais:** assinar a tarefa para ele

**Guilherme Malinski:** Ah, tá bom.

**Luiz Morais:** atuar.

**Guilherme Malinski:** Eu tava confundindo que você falou assinar. Assinar é assinar contrato. Aí fiquei confuso.

**Luiz Morais:** Não, assinar a tesque para ele atuar.

**Guilherme Malinski:** Tá,

**Luiz Morais:** Tipo, puxou a tesca, então significa que alguém já tá ali

**Guilherme Malinski:** tá.

**Luiz Morais:** atuando.

**Guilherme Malinski:** E quando ele puxa, o que que tá acontecendo que você falou?

**Luiz Morais:** Hoje não tem esses essa diferença de status no fronte. Quando cria a tarefa e quando ele assina, não há feedback visual. Aí o que você precisa analisar é se você quer dar algum feedback visual quando isso acontece.

  
  

### **00:16:14**

  

**Guilherme Malinski:** Deixa eu ver aqui.

**Luiz Morais:** por exemplo, que feedback seria? Tipo, aguardando análise para em análise ou em andamento, mas é um detalhe mínimo que não interfere na real não, só seria mais de alinhamento mesmo.

**Guilherme Malinski:** Tá. Eu só vou, tá? Eu só vou pegar aqui o, eu tô esperando abrir o meu Figma aqui. Eu vou compartilhar rapidão a tela, só para garantir que é isso aqui que eu tô entendendo, tá? Porque acho que mesmo que não precise fazer agora, é legal deixar mapeado caso isso daí seja alguma coisa que a gente precisa olhar.

**Luiz Morais:** E é bom acompanhar também como os outros estão dando feedback para cada um ficar falando de um jeito, né?

**Guilherme Malinski:** Isso, ó, pera aí. compartilhar

**Luiz Morais:** Cada contexto não tem uma linguagem.

**Guilherme Malinski:** aqui.

**Luiz Morais:** Cada domingo, aliás.

**Guilherme Malinski:** Eu queria tirar aqui do lado. Isso aqui eu não consigo. Tá, pera aí. Eh, tá. Então, uma vez que eu tenho,

**Luiz Morais:** Isso. Análise pendente.

**Guilherme Malinski:** ó, ele vai, na verdade, vai tá assim, certo?

  
  

### **00:17:31**

  

**Guilherme Malinski:** Desse jeito aqui. Beleza?

**Luiz Morais:** Uhum.

**Guilherme Malinski:** Aí eu vou clicar em uma tarefa.

**Luiz Morais:** Aguardando análise.

**Guilherme Malinski:** Beleza? Eu cliquei nessa tarefa, ele vai vir para cá.

**Luiz Morais:** Pronto.

**Guilherme Malinski:** Perfeito.

**Luiz Morais:** Esse aguardando análise eles vão colocar quando tiver o created, ou seja, só criou e não aconteceu mais nada.

**Guilherme Malinski:** Tá beleza.

**Luiz Morais:** Aguardando análise.

**Guilherme Malinski:** Tá.

**Luiz Morais:** Esse esse pendente internamente eles vão usar quando dizer que alguém já assinou, ou seja, não é mais aguardando, está em andamento.

**Guilherme Malinski:** Tá? Então, quando eu atribuir, ele vai ficar em andamento, não é análise em andamento,

**Luiz Morais:** Em andamento. Isso aí. Até lá embaixo tá pendente,

**Guilherme Malinski:** tá?

**Luiz Morais:** ó. quer alinhar os termos,

**Guilherme Malinski:** Tá.

**Luiz Morais:** porque pendente vai significar em andamento

**Guilherme Malinski:** Aqui também.

**Luiz Morais:** internamente.

**Guilherme Malinski:** Esse status aqui não é mais análise pendente, ele é em andamento. É isso? Ah, não.

  
  

### **00:18:16**

  

**Guilherme Malinski:** Então tudo bem. Ah, não,

**Luiz Morais:** Exato.

**Guilherme Malinski:** não impacta em nada não. Uma vez que eu atribuí aqui pro analista, ele consegue ver que é dele. Não precisa ser mais análise pendente, não. Pode ser em andamento aqui mesmo. Não tem impacto não.

**Luiz Morais:** Acompanha o estatus lá de cima, né?

**Guilherme Malinski:** Isso não tem problema. Aí esse aqui é em andamento também. Esse aqui é em andamento de baixo também.

**Luiz Morais:** Aham.

**Guilherme Malinski:** É

**Luiz Morais:** É, inclusive parece que você até já adiantou porque ela não tinha em andamento, a tinha análise pendente,

**Guilherme Malinski:** isso.

**Luiz Morais:** quando você aprovava ele fechava, não tinha esse estatus intermediário. Então, na parte de cima já tá acompanhando. Nessa parte de baixo é bom você verificar a questão pendente, talvez seguir o mesmo a mesma label lá de cima, né? Que que tu acha?

**Guilherme Malinski:** Mas como que tá hoje? Agora nessa última release, qual que é esse status aqui, ó?

**Luiz Morais:** Quando eles assinam,

**Guilherme Malinski:** Hã?

  
  

### **00:19:06**

  

**Luiz Morais:** ainda não tem esse pendente,

**Guilherme Malinski:** Esse aqui não,

**Luiz Morais:** tá aguardando,

**Guilherme Malinski:** não, não aparece nada

**Luiz Morais:** ainda está aguardando análise, não? Ainda está aguardando análise. Aí vai aparecer.

**Guilherme Malinski:** aqui.

**Luiz Morais:** Eh, só que nós não implementamos porque não tinha. Então você quer que fique pendente, como já estou no protótipo aí, parece que você já já tava pensando isso, ou você deixa em andamento como a labular do canto superior

**Guilherme Malinski:** Então, Luiz,

**Luiz Morais:** direito.

**Guilherme Malinski:** mas eu não tô entendendo, cara. Eu tô ficando muito confuso porque sempre teve esses status aqui do em análise pendente e o análise em

**Luiz Morais:** Hum.

**Guilherme Malinski:** andamento. A gente não mudou esse aqui de residência. Ele sempre teve assim, ó, desde o começo. Não tô entendendo o que que tá

**Luiz Morais:** É, mas ele estava lendo, ele estava baseado no created, status created do da tesque,

**Guilherme Malinski:** faltando.

**Luiz Morais:** agora vai ter created e pendled. Você quer fazer alguma diferenciação aí ou não? Entendeu?

**Guilherme Malinski:** É criado assim, você fala sem atribuir para ninguém.

  
  

### **00:20:02**

  

**Luiz Morais:** Antes isso aí tava se baseando só no isso sem atribuir para

**Guilherme Malinski:** Assim, esse aqui é o criado sem,

**Luiz Morais:** ninguém, estava created. Agora quando atribuir vai ficar pending. Isso não existe ainda.

**Guilherme Malinski:** tá?

**Luiz Morais:** Aí ó, agora tu já colocou em andamento, então na verdade tu teu protótipo já tinha, foi aquilo que a gente comentou lá que tava diferente, né? Então na verdade essa mudança que fizeram já vai ficar igual ao teu protótipo. É verdade. Lembra daquele que a gente tinha conversado lá que eu falei que tava diferente, né, lá no canal?

**Guilherme Malinski:** Sim. dos dos status aqui que mudou.

**Luiz Morais:** Então o que eles estão fazendo vai ficar igual ao que você já tinha colocado no protório.

**Guilherme Malinski:** Sim. É, então eu acho que esses esse daqui ele não tem a ver com a gente, entendeu? Isso aqui é do orquestrador. Uma vez que conclui a tarefa aqui,

**Luiz Morais:** Boa.

**Guilherme Malinski:** o orquestrador vai atualizar a step, que é a step que garante esses eventos aqui, entendeu? Por isso que eu tô ficando confuso. Isso aqui não é não é tão exclusivo do nosso componente.

  
  

### **00:20:55**

  

**Guilherme Malinski:** Quem vai cuidar é o orquestrador, entendeu? E aí o o esses status aqui eles vão ser padrão para todos os componentes, para vistoria, para renda, para residência, eles vão reaproveitar a mesma coisa, porque vai ter esses steps que você falou, o created, o pending, o

**Luiz Morais:** Só organizando as informações agora,

**Guilherme Malinski:** completed.

**Luiz Morais:** eh, lembra que lá no, eu prometo que vai ser rápido agora, pessoal. Lembra que lá eu tinha mandado um print desse ponto aí? Falei: "Olha, eh,

**Guilherme Malinski:** Sim.

**Luiz Morais:** o P tá um pouquinho diferente aqui no backofice e agora dá pra gente fechar aí." Então,

**Guilherme Malinski:** Tá.

**Luiz Morais:** na verdade, você tinha pensado do jeito que eles vão fazer agora. Então, acho que fechou. Eh, só tem que assim que eles liberar isso a gente manda mais um PRzinho porque está sem esse status intermediário. Ou seja, quando cria a tarefa tá created e fica aguardando análise. Quando alguém assina no backofs ainda fica guardando análise e não é nesse segundo. Passa um pouquinho pra próxima tela. Essa segunda tela não tem no backofice aí, ó. Não tem.

  
  

### **00:21:56**

  

**Luiz Morais:** Então é isso. Essa segunda tela não tem. Você tinha pensado, eu tinha falado lá que tava diferente. Agora eles vão criar. Então, no caso, é só esperar ele criar e a gente já deixa com esse protótipo aí. Boa. Perfeito. Então, acho que fechou questão,

**Guilherme Malinski:** Tá,

**Luiz Morais:** né?

**Guilherme Malinski:** ainda não entendi muito bem, mas tipo, resumindo, só para fechar, tava aguardando a análise nos dois steps.

**Luiz Morais:** É,

**Guilherme Malinski:** É isso?

**Luiz Morais:** não.

**Guilherme Malinski:** Tanto no created quanto no atribuído.

**Luiz Morais:** Aguardando análise. Isso. Exato. Lá no backoffice,

**Guilherme Malinski:** Entendi.

**Luiz Morais:** no seu protótipo tava entre aspas certa. Eles vão fazer agora igual o seu protótipo.

**Guilherme Malinski:** Ah, beleza. Não, perfeito. É isso mesmo, tá?

**Luiz Morais:** Boa.

**Guilherme Malinski:** Tem que ter a diferenciação aqui, sim, do aguardando análise pro análise em andamento, que é quando o analista atribui a

**Luiz Morais:** Pronto.

**Guilherme Malinski:** tarefa.

**Luiz Morais:** Última pergunta já chata aqui, ó.

  
  

### **00:22:39**

  

**Luiz Morais:** O seu status interno nas duas telas, independente de lá em cima ser diferente, aguardando análise para análise em andamento, seu status interno está igual nas duas. Você quer que siga também a diferença?

**Guilherme Malinski:** igual nas

**Luiz Morais:** Ó,

**Guilherme Malinski:** duas,

**Luiz Morais:** tá análise pendente nas duas, no em comprovante de residência lá embaixo.

**Guilherme Malinski:** análise em andamento e análise pendente, né?

**Luiz Morais:** Isso aí vai no na tela anterior em comprovante residência, ó. Tá análise pendente, ele não muda lá em cima, muda lá embaixo, não muda. Você quer que lá embaixo mude também?

**Guilherme Malinski:** Não, não, não precisa. Pode ser aguardando análise, análise pendente.

**Luiz Morais:** Então melhor ainda que não precisa melhor ainda que essa mudança eles mesmos vão fazer

**Guilherme Malinski:** Isso.

**Luiz Morais:** lá no CJ TOS e nós não precisamos fazer nada. Fechou ainda sem nenhuma esforço e vai errado.

**Guilherme Malinski:** Então, show. Perfeito.

**Luiz Morais:** Perfeito.

**Guilherme Malinski:** Maravilha. Então,

**Luiz Morais:** Maravilha. Então, todo mundo alinhado,

**Guilherme Malinski:** batamos leão.

**Luiz Morais:** todo mundo alinhado e não precisa fazer nada.

**Guilherme Malinski:** Ótimo.

**Luiz Morais:** Perfeito.

**Guilherme Malinski:** Belê,

**Luiz Morais:** Beleza, fechou, né, pessoal?

**Guilherme Malinski:** fechou.

**Luiz Morais:** Vamos paraa outra lá do T.

**Thiago Lobo Da Silva:** Beleza, pessoal, bora lá pros testes.

**Guilherme Malinski:** Bora, bora,

**Thiago Lobo Da Silva:** Yes.

**Guilherme Malinski:** bora.

**Henrique Luiz Sousa:** Valeu,

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** gente. Valeu,

  
  

### **A transcrição foi encerrada após 00:23:51**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr