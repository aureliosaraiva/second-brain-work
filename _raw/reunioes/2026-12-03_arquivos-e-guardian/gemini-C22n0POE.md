# **ð Observações**  

 dez. 3, 2026

## **Arquivos e-guardian**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Maria Eduarda Neves Correia](mailto:maria.correia1@creditas.com)

Anexos [Arquivos e-guardian](https://calendar.google.com/calendar/event?eid=M2Y2M3ZxczZqcjQxMXYybnJvZXBhZWxkZnIgbWFyaWEuY29ycmVpYTFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?usp=drive_web&tab=t.r939lpt71w7n) 

  
  

### **Resumo**

Monitoramento do Guardia discutido e estratégia definida para nova solução.  
  
**Monitoramento e Arquitetura Atual**  
Emissão de cartões gera comunicações para o Guardia e arquivos para o S3. Relatórios antigos continham apenas dados cadastrais e divergem das exigências de auditoria.  
  
**Estratégia e Kafka**  
Recomendada a criação de um serviço dedicado consumindo eventos do Kafka. Construir uma nova estrutura é mais eficiente do que consertar códigos legados.  
  
**Infraestrutura e Encerramento**  
Relatórios são enviados ao S3 e processados em servidor conectado à rede RTM. Tarefa baseada no modelo legado foi cancelada devido aos prazos.

  
  

### **Decisões**

## **Alinhada**

  - **Abandono do serviço legado payments\_person** Ficou alinhado que a equipe não irá restaurar o serviço legado payments\_person, direcionando os esforços para uma nova solução estruturada.
  - **Criação de serviço unificado para relatórios** O time definiu o desenvolvimento de um único serviço dedicado e centralizado para o envio de todos os relatórios do Guardia.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Comunicar equipe Guardia: Enviar mensagem no canal da equipe explicando a decisão de não restaurar o serviço legado e sugerindo a criação de uma nova solução para a Guardia.
  - \[Aurelio Saraiva\] Alinhar requisitos auditoria: Realizar contato com Alexandre Lopes para definir os requisitos e o novo layout necessários para a auditoria de janeiro.

  
  

### **Detalhes**

**Monitoramento e Relatórios para o Guardia**: Para realizar análises de lavagem de dinheiro e fraude, Aurelio Saraiva explicou que a emissão de cartões de benefício e a inserção de créditos (como R$ 800) geram comunicações enviadas ao Guardia para o monitoramento de transações em estabelecimentos comerciais. Relatórios de movimentações também são enviados para operações de crédito de automóveis via SCD e consignados, enquanto financiamentos imobiliários não passam pela LSD ([00:01:10](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.y83mztsl3pun)).

-----

**Arquitetura Atual de Envio de Dados**: Aurelio Saraiva detalhou que o Guardia opera com três pontos de envio, sendo dois na SCD e um na estrutura de dados. O fluxo de dados gera arquivos de clientes para auto em formato TXT enviados para o S3, enquanto na SCD existiam o payment person (descontinuado, responsável por cartões emitidos e saldos) e o payment transaction (inativo, que reportava transações) ([00:02:18](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.n1npc44llejt)). Maria Eduarda Neves Correia compartilhou arquivos do payment person demonstrando que continham apenas dados de renda, patrimônio e cadastrais, divergindo do padrão necessário para auditorias ([00:03:30](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.hymulpbtj2o9)).

-----

**Estratégia para Nova Solução e Layout**: Aurelio Saraiva apontou que os relatórios não são enviados há mais de dois anos e recomendou não restaurar o antigo payment person, direcionando os esforços para uma solução definitiva adaptada ao novo layout exigido pela auditoria de janeiro ([00:05:34](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.73j4mspwsg7w)) ([00:08:07](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.pebim382uy4)). A recomendação consiste em criar um serviço dedicado no Guardia que consuma eventos do Kafka e gere relatórios diários de forma centralizada, evitando reutilizar códigos legados. Amanda Rieth Torbes confirmou que a equipe validará os requisitos com Alexandre Lopes ([00:06:59](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.rbnehhgkyz4j)) ([00:10:09](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.yc6yt2lq5l2r)).

-----

**Análise de Contas Digitais e Eventos do Kafka**: Maria Eduarda Neves Correia destacou que os relatórios de contas digitais estão inativos desde 2022, reforçando que construir uma nova estrutura do zero é mais eficiente do que consertar o legado ([00:11:35](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.5pv9ws35nh60)). Amanda Rieth Torbes questionou a disponibilidade de eventos no Kafka para transações e saldos, ao que Aurelio Saraiva esclareceu que dados retroativos não são obrigatórios e novos eventos podem ser emitidos a partir de uma data específica, conforme alinhamento prévio com Joyce ([00:12:41](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.g2y2rtlznjmn)). O novo repositório do Guardia abrangerá cartões de benefício e cartões de crédito, que atualmente não são reportados ([00:13:25](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.4mlwtmbh6lw8)).

-----

**Conectividade com a Rede RTM e Infraestrutura de Armazenamento**: Aurelio Saraiva explicou que os relatórios são enviados ao S3 e processados por um software do Guardia instalado em um servidor Windows conectado à rede RTM, uma rede privada de fibra óptica voltada ao mercado financeiro e ao Banco Central para o tráfego de dados sigilosos ([00:15:17](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.5g3jcbw0wbck)). Maria Eduarda Neves Correia e Aurelio Saraiva discutiram a necessidade de ajustes e a possível criação de um novo bucket com o suporte dos times de rede e Fixation, embora o mesmo bucket possa ser utilizado inicialmente para simplificar ([00:16:26](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.rup869inx7eb)).

-----

**Políticas de Exclusão de S3 e Encerramento das Atividades**: Diante dos prazos e do recesso de dezembro do Banco Central, Maria Eduarda Neves Correia optou por cancelar a tarefa baseada no modelo legado ([00:18:32](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.gz9uhuh5xuiz)). Aurelio Saraiva esclareceu que buckets do S3 não podem ser deletados diretamente devido a políticas de retenção equivalentes a bancos de dados, havendo confusão anterior com a remoção de aplicações SCD pelo suporte ([00:19:38](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.936xjei0e69u)). Por fim, Aurelio Saraiva se comprometeu a resumir a estratégia no canal do Guardia para alinhar os procedimentos com Alexandre Lopes ([00:21:23](https://docs.google.com/document/d/1kN-XVrNYbCklP1tKQufcfBUonV6YY9fxts_C22n0POE/edit?ouid=108913238464406425154#heading=h.26nsbj606gh0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=30nIxGY5ej5GPu5GFs6-DxIROAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 3, 2026

## **Arquivos e-guardian - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** fazer análise de lavagem de dinheiro, fraude, uma série de coisas aí, movimentações estranhas, né? Eh, relacionada principalmente a a cartão, tá? Porque pensa o seguinte, você tem o cartão de benefício, tá? Que é um cartão, de certa forma pode ser usado em qualquer estabelecimento. Eu poderia tranquilamente colocar 50.000 ali, né? Eh, a pessoa usa isso aí em basicamente qualquer estabelecimento, converte isso em dinheiro. Ou seja, eu acabei de fazer lavagem de dinheiro aí do processo, sabe? De um valor que não é um salário da pessoa, né? E sim um vale refeição, alimentação, mas eu consigo converter isso em eh em um certo benefício para fazer lavagem de dinheiro, para fazer enriquecimento ilícitos, né, de processo, tá? Então, a eh o processo é guarda, né? Eh, a gente tem alguns processos internos aqui dentro que toda vez que a gente emite um cartão, a gente comunica é guarda. Toda vez que a gente coloca crédito no cartão de alguém, a gente, por exemplo, ah, colocamos lá R$ 800 no cartão de alguém, né?

  
  

### **00:01:10**

  

**Aurelio Saraiva:** Essa comunicação vai para guárdia, né? E a guardia vai monitorar isso. A gente também monitora tudo que aconteceu de transações, ou seja, onde que essa pessoa usou, né? Ela usou no supermercado, usou no restaurante, usou alguma coisa assim. porque eles conseguem cruzar lá, por exemplo, se eh movimentações estranha ou possível lavagem de dinheiro também, tá? Então a gente manda alguns relatórios aí pro Guardia, tá? Eh, sobre essas movimentações aí de de transações, tá? Não só para cartão, tá? De benefícios, mas a gente também manda para alto também, tá? com toda vez que a gente faz o empréstimo de de auto ou de home, a gente também manda essas home não, porque a gente não é obrigado, não passa pela LSD, mas alto passa pela SCD, então a gente é obrigado a mandar essas informações também, tá? O consignado provavelmente a gente também manda, tá? Porque também pode ter lavagem de dinheiro aí nesse processo, tá? Eh, isso que eu tenho do o funcionamento do Guardia, tá? Dúvidas até aqui, tá?

  
  

### **00:02:18**

  

**Aurelio Saraiva:** Eh, posamente, tá, existe três pontos dentro do Guardia que roda hoje o envio de relatório, tá? Dois rodam no SCD, né? E um roda na estrutura de data. Então, vou começar por data, tá? Primeiro, data faz um relatório de queres lá que eles pegam de cliente, tá? Principalmente para voltar para auto. Gera esse relatório, um arquivo txt aí, né? formato específico que é guard aceita e faz o upload dessa informação pro pro S3, tá? Existe um S3 especificamente para isso, tá? E o relatório nada mais é do que fazer esse aí e mandar pôr o S3, tá? o é que se reencarregue depois de ler essas informações e processar, tá? Então tem esse processo e tem dois processos na SCD. Um foi descontinuado, que é o paymit person, tá? E o outro continua de certa forma de pé, mas não tá funcionando, eh, que é o payment transaction, tá? Então o PMIT Person ele tinha a responsabilidade de mandar todos os cartões emitidos e o saldo, o saldo que foi colocado naquele cartão, tá?

  
  

### **00:03:30**

  

**Aurelio Saraiva:** É isso que ele fazia. Então ele mandava o saldo. Toda vez que colocava crédito no cartão, o payment eh person era responsável de reportar esses esses valores também, tá? Eh, e aí a gente tem o P transaction, que eh recebia todas as transações e essas transações eram reportada também pro Guardia, tá? Dúvidas até aqui? Não.

**Amanda Rieth Torbes:** Так.

**Maria Eduarda Neves Correia:** Eu olhei os arquivos e aí aqui não parece que tem isso, tipo, tem renda, patrimônio e aí tem dados do cliente mesmo. Vou compartilhar a tela.

**Aurelio Saraiva:** No permite, perso.

**Maria Eduarda Neves Correia:** Isso no pente de par

**Aurelio Saraiva:** É, é isso. É o que o pessoal de de auditoria me falou que deveria tá mandando, tá? Agora se tá mandando,

**Maria Eduarda Neves Correia:** aqui,

**Aurelio Saraiva:** não sei,

**Maria Eduarda Neves Correia:** ó.

**Aurelio Saraiva:** mas deveria tá mandando o valor o valor ali, tá, dona? Угуm.

**Maria Eduarda Neves Correia:** Porque aí são tipo cinco arquivos, ó. Tem esse só manda o patrimônio e o CPF.

  
  

### **00:04:30**

  

**Maria Eduarda Neves Correia:** Esse aqui que só renda CPF. Aí, esse aqui tem vários dados, tipo endereço, acho que data de nascimento. Então, e esse aqui eu acho que é o mesmo.

**Aurelio Saraiva:** Угуm.

**Maria Eduarda Neves Correia:** E aí tem um arquivo que é só disp e isso aqui, ó, só tem isso no arquivo. Então, não necessariamente a gente faria do jeito que já existia.

**Aurelio Saraiva:** Isso é,

**Maria Eduarda Neves Correia:** Ou a gente não tem esse mesmo padrão,

**Aurelio Saraiva:** não, provavelmente eh teria que rever o funcionamento, tá? Eh, até porque o layout desses arquivos vai mudar, né?

**Maria Eduarda Neves Correia:** tá?

**Aurelio Saraiva:** Então,

**Maria Eduarda Neves Correia:** Vai mudar tudo.

**Aurelio Saraiva:** eh, o layout desse arquivo vai mudar. Eh, a princípio era pra gente mandar o saldo toda vez que coloca o dinheiro ali, tá? Então assim, eh, eh, provavelmente tem falha no nosso processo de não tá mandando essas informações ali, mas deveria estar mandando saldo do dinheiro também, tá? Quando que foi a última vez que a gente mandou esse relatório?

  
  

### **00:05:34**

  

**Aurelio Saraiva:** Provavelmente há mais de dois anos atrás, tá? O última informação que eu tenho é é 15 meses, porque é o limite do datadog, né, de de análise da dos serviços, mas pela pelo tipo de problema que tava rolando no serviço e na verdade ainda tá, né? Eh, muito provavelmente ele tá mais de 2 anos aí sem sem maner esse relatório, tá? Eh, então assim, o que que eu acho que vale fazer nesse ponto aqui, tá? É fazer só o pay transsection funcionar, mais nada, tá? A gente não vai restaurar o PM pe PES, tá? Eh, e o que eu tinha conversado com Zaka ali é, eh, OK, fizemos o PM transac funcional e a acabou a atividade, tá? Eh, aí depois tem que vir uma nova atividade que aí é adequar a a a atualização do para novo tipo de arquivo, tá? Aí fazendo o e-guardian pro novo tipo de arquivo, aí sim a gente começa a olhar, vai olhar layout e vai olhar como é que eu mando todos os dados novamente, tá? Só que aí a gente deixaria de mandar no permitir transaction, né?

  
  

### **00:06:59**

  

**Aurelio Saraiva:** E muito provavelmente eh o o que eu recomendaria é que a gente criasse um serviço dedicado somente para fazer os relatórios da guardia, né? que pegasse algum serviço, que recebesse os eventos cáfrica e ficasse constantemente gerando relatória de diário, tá? Em vez de colocar um pedacinho transaction, pedacinho permit personá qualquer outro local, porque daqui a se meses vocês vão estar focado em outra coisa e vai ter outras pessoas aqui e vai quebrar e ninguém vai saber como é que esse negócio funciona, né? Então, se a gente pudesse ter um único serviço, gerencia nisso, vai ser muito melhor do que ter um um local único aí, tá? Hoje, eh, tem uma biblioteca que é um guard, é um STK ali que é compartilhada em vários serviços, por isso que tá, inclusive, inclusive daria até para simplificar isso, né? Tá, mas eu acho que a primeira fase é fazer funcionar o que tenha hoje, tá? o que tem ali básico. E a segunda, eh, que é o mais importante, é atualizar o o layout e aí sim fazer uma solução nova, né?

  
  

### **00:08:07**

  

**Amanda Rieth Torbes:** Tá, mas assim, o o fazer funcional que é hoje tivemos a Duda botou mostrou que tinha cinco arquivos em formatos diferentes. A ideia é que a gente continue fazendo no formato que existe hoje ou

**Aurelio Saraiva:** Transction.

**Amanda Rieth Torbes:** não?

**Aurelio Saraiva:** Sim, sim.

**Amanda Rieth Torbes:** Tá.

**Aurelio Saraiva:** Угуm.

**Amanda Rieth Torbes:** E tá. Duda fez que não. Tu fez que sim. Agora fiquei confuso.

**Maria Eduarda Neves Correia:** Não, aqui o transactions não são cinco arquivos, são dois. M.

**Amanda Rieth Torbes:** Tá. São dois arquivos transaction que que tu mostrou que um era com CPF e o outro era com o endereço. Porque aí o outro ponto que o o Zaka tinha comentado que vai ter uma auditoria em janeiro.

**Aurelio Saraiva:** Hum.

**Amanda Rieth Torbes:** Vai. E aí, eh, tendo essa auditoria, isso é suficiente ou não? Ou a gente tá falando que esse que o todo teria que tá pronto junto com o layout até janeiro?

**Aurelio Saraiva:** Ai aí boa pergunta.

  
  

### **00:09:09**

  

**Aurelio Saraiva:** Eu não sei como é que tá os times, né? Porque assim, se for para fazer o se for para fazer o o que os relatórios que estavam em permit funcionar novamente, tá? Eh, é melhor que a gente já faça isso no novo formato guard porque vai ter que refazer tudo, entende?

**Amanda Rieth Torbes:** Mas o que que é o novo formato? O novo formato é o relatório que tu que tu montou naquele documento?

**Aurelio Saraiva:** Não, no formato eu não sei qual no formato ainda. Isso tá com com o Alexandre só, né? Aquele relatório é só um dossiê do que existe hoje,

**Amanda Rieth Torbes:** do que é hoje,

**Aurelio Saraiva:** né? disso.

**Amanda Rieth Torbes:** tá?

**Aurelio Saraiva:** Eh, mas assim, o novo formato é é o mesmo tipo de documento aí, tá? Provavelmente muda as colunas, né? Deve ter informações adicionais, eh, muda layout do arquivo, né? Mas assim, no geral é é similar, tá? Eh, continua sendo uploaded pro pro S3, tudo igual, nada disso muda, né?

**Amanda Rieth Torbes:** Угуm.

  
  

### **00:10:09**

  

**Aurelio Saraiva:** Paraentamente são campos adicionais,

**Amanda Rieth Torbes:** Угу.

**Aurelio Saraiva:** tá? Tá? Então assim, eh se for pra gente ter o todos os relatórios funcionando até janeiro, tá? É melhor que a gente já trabalhe na solução definitiva.

**Amanda Rieth Torbes:** Pois é. Alexandra é quem? Eu não se esse eu não sei.

**Aurelio Saraiva:** É Alexandre Lopes.

**Amanda Rieth Torbes:** Ah, o Alexandre que conversou com um cartão sobre contabilidade. Tá, a gente tem uma pendência lá também com cartão, tá? Porque a gente ia me corrige se eu tiver falando besteira, Duda, mas como não existe mais o payments person, a gente teria essa informação hoje no cards e a linha que a gente iria era de do cards enviar criar esses arquivos. Então, se a gente criar no formato atual, descobrir em janeiro que isso não serve, daí realmente não faz sentido a gente por esse caminho, né?

**Aurelio Saraiva:** É, não, eu acho que não é nem eh questão de não serve, táando. Eu acho que se vocês tiverem que fazer o esforço de fazer funcionar o os relatórios que estavam no permit hoje, né, eh é melhor que vocês gastem o esforço em na nova solução e não em fazer o o negócio eh recuperar um serviço que eu já que já que não só só vai servir para fazer isso, sabe?

  
  

### **00:11:35**

  

**Aurelio Saraiva:** Eh, é melhor gastar esforço em criar um serviço novo, né? E eu acho que se criar um serviço novo é mais simples do que do que subir o serviço, né?

**Maria Eduarda Neves Correia:** É, olhando aqui, tipo, tá bem confuso esses arquivos. E aqui também digital account, a maioria que tem aqui, isso era algo antigo, né? nem existe mais esse produto e não funciona desde

**Aurelio Saraiva:** É, a gente não a gente não tem, eu falei pr pra Joyce lá, ela falou: "Ah, eh, a gente tem que reportar todas as aberturas de contas, mas a gente não tem conta bancária?"

**Maria Eduarda Neves Correia:** então não funciona há muito tempo, ó, mais de 3 anos.

**Amanda Rieth Torbes:** É

**Aurelio Saraiva:** Eu falei dois anos, mas tá mais aí.

**Maria Eduarda Neves Correia:** Tá mais tá desde 2022 é o último registro. 2023 não tem nada. E assim, eu acho mais fácil fazer do zero mesmo, entender o que que eles precisam e tal, do que ficar tentando arrumar algo que a gente nem sabe como funciona.

  
  

### **00:12:41**

  

**Amanda Rieth Torbes:** E aí, por exemplo, indo nessa linha dos, se a gente fosse criar um serviço que tivesse lendo os eventos do Cafca, a gente tem todos os esses eventos já no Cafca? Tipo, isso já é uma prensa que a gente pode confiar ou não?

**Maria Eduarda Neves Correia:** evento do quê?

**Amanda Rieth Torbes:** Esse evento de transação,

**Maria Eduarda Neves Correia:** Queria saber.

**Amanda Rieth Torbes:** é, de cartão, de criação de cartão, de colocar saldo, de transações,

**Maria Eduarda Neves Correia:** Ah,

**Amanda Rieth Torbes:** isso tudo a gente já teria por evento,

**Maria Eduarda Neves Correia:** passa por aqui, né? Então a gente tem como acessar.

**Amanda Rieth Torbes:** tá?

**Maria Eduarda Neves Correia:** Sim.

**Aurelio Saraiva:** É, mas assim, a gente não precisa fazer reculativo, tá, mano? Então assim, se se a gente precisar de alguma coisa, precisar criar um evento novo de algum local para fazer isso, né,

**Amanda Rieth Torbes:** Uhum.

**Aurelio Saraiva:** a gente emite o evento com que a gente precisa e vai gerar a partir daquela data, tá? A própria a Joice deixou bem claro isso numa outra reunião, tá?

  
  

### **00:13:25**

  

**Aurelio Saraiva:** Que a gente não precisa mandar retroativo, tá? Então a gente pode pensar de novo, tá? Então eu não preciso me preocupar em ver em ver o estrutura de dados do legado.

**Amanda Rieth Torbes:** Entendi. Mas igual pode ser que a gente tenha que criar esses eventos, então a gente teria que mapear isso de qualquer maneira.

**Aurelio Saraiva:** Pode pode ser que a gente precisa criar os eventos,

**Amanda Rieth Torbes:** Uhum.

**Aurelio Saraiva:** pode ser que a gente tenha que criar campos novos, né? Não sei.

**Amanda Rieth Torbes:** Tá. E aí, quem daria essa resposta pra gente? Alexandre, quem que é a melhor pessoa pra gente entender tal? Qual que é exatamente o que a gente precisa tratar de acordo com a em janeiro?

**Aurelio Saraiva:** Oh, Alexandre.

**Maria Eduarda Neves Correia:** Aí seria um um repositório novo, então, desse guardia, mas seria específico pro cartão de benefício

**Aurelio Saraiva:** Não, específico para guardia, não só cartão,

**Maria Eduarda Neves Correia:** no geral,

**Aurelio Saraiva:** tá? Geral, tá? Eh, por enquanto,

**Maria Eduarda Neves Correia:** tá?

  
  

### **00:14:20**

  

**Aurelio Saraiva:** nesse caso, eh, teria só a cartão,

**Maria Eduarda Neves Correia:** Угуm.

**Aurelio Saraiva:** tá? Eh, porque a gente vai ter que colocar aí tanto cartão de benefício quanto o cartão de crédito, tá? cartão de crédito hoje a gente não reporta nada, não passa por nestrutura e a gente vai precisar reportar o cartão de crédito também. Então eu já o o serviço ele abrigaria todos os tipos de de relatório que a gente tem que mandar, tá?

**Maria Eduarda Neves Correia:** Uhum. Beleza. E esse mandar para eles é tipo via PI.

**Aurelio Saraiva:** Eh, S3,

**Maria Eduarda Neves Correia:** S3,

**Aurelio Saraiva:** né?

**Maria Eduarda Neves Correia:** mas eles acessam o nosso S3.

**Aurelio Saraiva:** Is sim, existe uma máquina nossa dentro existe um servidor, tá,

**Maria Eduarda Neves Correia:** Угуm.

**Aurelio Saraiva:** que tem um software instalado da Guardia, né, uma máquina Windows e meio que ela tá compartilhanda, a gente manda para esse para uma pasta do S3, né, e o software pega isso e manda novamente, né?

**Maria Eduarda Neves Correia:** Так.

**Aurelio Saraiva:** Aí só que essa máquina ela tá numa uma rede chamada rede RTM.

  
  

### **00:15:17**

  

**Aurelio Saraiva:** Vocês vocês já ouviram falar, né?

**Amanda Rieth Torbes:** Eu não.

**Aurelio Saraiva:** A rede RTM eh é uma rede eh é uma rede privada de internet, tá, pro mercado financeiro do Banco Central, tá? Então, eh, toda vez que a gente precisa mandar os arquivos de Kadoc, de reportar pro Banco Central, né, a gente não pode usar a rede de internet pública. Isso não passa pela pela Vivo ou pela Oi, não. Isso passa por uma rente, uma rede privada com o link de fibra ótica eh da nossa AWS, tá? Que vai diretamente pro Banco Central, tá? Então, tem uma tem uma tem uma conectividade aqui, tá? Por isso que essas contas elas estão na na em São Paulo, tá? Eh, e aí, eh, isso a gente manda para mandares relatórios aí, tá? Mas não só os relatórios aí, mas a gente também manda as informações da iguald também passa tudo por ali. Por quê? Porque tem informação de transação, tem dossiê, tem eh eh informações ultra sigilosas, né?

**Maria Eduarda Neves Correia:** Sim.

**Aurelio Saraiva:** Então isso também passa por essa por essa rede aí, né?

  
  

### **00:16:26**

  

**Maria Eduarda Neves Correia:** Tá. E então tem que mudar nessa rede o nome da pastinha depois ou como é que faz essa configuração,

**Aurelio Saraiva:** Mudar.

**Maria Eduarda Neves Correia:** porque ali ele tá apontando para esse três específico. E aí no caso a gente vai mudar o bucket e o nome do do negócio.

**Aurelio Saraiva:** Não, eu acho que o Buck continua o mesmo, tá?

**Maria Eduarda Neves Correia:** É que o bucket do payments persono, né?

**Aurelio Saraiva:** Ah, tá. É porque é o mesmo, porque é o mesmo bucket ali hoje, né? Ah, a gente teria que criar um bucket novo lá. Não sei. Eh, não sei esse detalhe, tá, Bruna? Eh, Bruna,

**Maria Eduarda Neves Correia:** Так,

**Aurelio Saraiva:** ô, Doda, eh, teria que talvez criar um bucket novo, não sei, tá? Mas a gente não tem muito controle sobre isso aí, tá? Eh, no máximo a gente vai ter que acionar o time de networking, né? Eh, e Fation para ajudar a criar esse bucket, tá? Porque esse bucket vai precisar estar conectado na rede RTM e tudo mais, né?

  
  

### **00:17:22**

  

**Maria Eduarda Neves Correia:** Uhum. é configuração com ele. Então,

**Aurelio Saraiva:** Sim.

**Maria Eduarda Neves Correia:** beleza.

**Aurelio Saraiva:** É assim, para simplificar, eu começaria com o mesmo bucket aqui e depois a gente troca, né, um detalhe de infra, né, depois, mas seria uma conta na em São Paulo, né, na aplicação em São Paulo.

**Amanda Rieth Torbes:** Tá, mas então esse pocket que a gente tá pedindo Faz tempo para deletar. Ele tá nessa rede do RTS

**Aurelio Saraiva:** É,

**Amanda Rieth Torbes:** ou não?

**Aurelio Saraiva:** não, ele tá numa WS nossa assim, né? Mas ele tá numa Eh, o acesso dele tá autorizado dentro da rede de RTM,

**Amanda Rieth Torbes:** Tá.

**Aurelio Saraiva:** né?

**Amanda Rieth Torbes:** O que já existe,

**Aurelio Saraiva:** Tem umas eh tem umas pol tem umas pólices ali que permite ele consumir informação,

**Amanda Rieth Torbes:** então já

**Aurelio Saraiva:** né?

**Amanda Rieth Torbes:** tá.

**Aurelio Saraiva:** Confuso.

**Amanda Rieth Torbes:** É, a gente vai ter que montar as pecinhas para entender, só para não dar não dar em janeiro.

**Maria Eduarda Neves Correia:** sempre em dezembro, né?

  
  

### **00:18:32**

  

**Maria Eduarda Neves Correia:** Chega essas coisas.

**Aurelio Saraiva:** Não,

**Amanda Rieth Torbes:** Presente de Natal.

**Lucas Souza:** Todo mundo lembra dos relatórios só em dezembro,

**Aurelio Saraiva:** não posso, não posso negar.

**Lucas Souza:** né?

**Aurelio Saraiva:** Aí o o judiciário entra em recesso, aí o Banco Central entra em recesso, todo mundo entra em recesso. Aí eles colocam todos tudo que eles pedem pros mortais, né? Eh, fazerem durante o recesso para quando eles voltarem, tá tudo OK.

**Amanda Rieth Torbes:** Claro que é, né? Porque vai dar meio de dezembro, ninguém vai est mais fazendo nada lá. Tá

**Maria Eduarda Neves Correia:** Tá?

**Amanda Rieth Torbes:** top.

**Maria Eduarda Neves Correia:** Então eu cancelo a tarefa e aí a gente entende com Alexandre como vai fazer isso.

**Amanda Rieth Torbes:** A

**Aurelio Saraiva:** Tá, se quiserem eu já eu mostro mandar uma mensagem lá no Guardia já no no canal, né, explicando a situação do permite persa que a gente assim não vale a pena refazer. Se tiver que refazer é melhor que a gente já mande pro layout de novo, né? Posso mandar um resumo ali?

  
  

### **00:19:38**

  

**Amanda Rieth Torbes:** tá tô vê se eu tô viajando. aqui é que a gente, esse bucket que a gente tá pedindo para deletar, faz um tempão que a gente tá pedindo para deletar. Agora nem sei se ela já deletou ou não, porque isso veio update ontem,

**Aurelio Saraiva:** É,

**Amanda Rieth Torbes:** né?

**Maria Eduarda Neves Correia:** Eu

**Aurelio Saraiva:** mas mas bucket a gente não deleta. A gente não deleta bucket S3 nenhum.

**Maria Eduarda Neves Correia:** achei que dela tava bom então.

**Aurelio Saraiva:** Não. Eh, bucket S3 é a mesma coisa que o banco de dados. Eu não posso deletar que assim, eu deleto o banco de dados, mas eu sou obrigado a fazer backup.

**Maria Eduarda Neves Correia:** Uhum.

**Aurelio Saraiva:** Só que o o onde que eu faço o backup do banco de dados? No S3. O S3 eu faço backup onde? Não tem. O máximo que eu posso fazer é tirar o acesso das pessoas, né? Então não tem deleção de de bucket,

**Amanda Rieth Torbes:** Eh,

**Aurelio Saraiva:** tá?

**Amanda Rieth Torbes:** tá.

  
  

### **00:20:27**

  

**Aurelio Saraiva:** Ainda mais o bucket de regulatório.

**Amanda Rieth Torbes:** Tá,

**Aurelio Saraiva:** Por mais que só tenha dados antigos ali ainda é relatório.

**Amanda Rieth Torbes:** entendi. Tá, porque em teorin a gente poderia usar esse mesmo. Não precisaria criar um novo, então, porque só porque já que demorou tanto pra gente deletar e agora descobriu que não deleta, eu fiquei pensando o tempo que daria para que a gente fosse criar isso, né?

**Aurelio Saraiva:** É, não é,

**Amanda Rieth Torbes:** Mas então isso já estaria criado,

**Aurelio Saraiva:** é não, isso não deleta.

**Amanda Rieth Torbes:** tá? M.

**Aurelio Saraiva:** Seu pessoal tá pensando Se o pessoal lá tá pensando em deletar e eles estão errados. Eles deveriam já ter comunicado que S3 não deveria ser deletado, né? Se eles estão eh se vocês estão o tempo já tentando deletar, indo e voltando com com Fixation, né? Já deveria eles já deveriam ter avisado que não não é possível, né?

**Lucas Souza:** É, eles só falaram que não deu para priorizar ainda. A a mensagem foi tipo,

**Aurelio Saraiva:** M.

  
  

### **00:21:23**

  

**Lucas Souza:** ah, tá na fila aqui pra gente atender os o pedido de vocês.

**Amanda Rieth Torbes:** Isso ontem, porque eu não vi a mensagem de ontem.

**Lucas Souza:** Não, não.

**Amanda Rieth Torbes:** Ah, tá.

**Lucas Souza:** Ontem eu não vi o update que eles deram, mas desde outubro a gente tá nessa.

**Maria Eduarda Neves Correia:** Mas não foi o bucket não. a gente perdeu a aplicação e todos os recursos que que dá de tá

**Amanda Rieth Torbes:** Ah, tá,

**Lucas Souza:** What?

**Amanda Rieth Torbes:** tá. Eu que confundir, então. Tá. Não, beleza.

**Aurelio Saraiva:** As aplicações de scd tava pendente lá. Eu tava com mais de 10 aqui pendente também, porque o pessoal tava fazendo script para remover, né? Então eles não tava conseguindo remover.

**Amanda Rieth Torbes:** Beleza. Ah, bom.

**Aurelio Saraiva:** Aí eu recebi esses dias aí que eles começaram a remover a minha as aplicações.

**Amanda Rieth Torbes:** Ai, confundi. Perfeito. Tá boa. Então, Or, se tu puder fazer a ponte pra gente conversar com o Alexandre,

  
  

### **00:22:09**

  

**Aurelio Saraiva:** Tá bom?

**Amanda Rieth Torbes:** tá?

**Aurelio Saraiva:** Eu mando lá,

**Amanda Rieth Torbes:** E nos ajuda,

**Aurelio Saraiva:** eu dou um resumo do que que precisa ser feito e qual que qual que deveria ser a nossa estratégia,

**Amanda Rieth Torbes:** tá?

**Aurelio Saraiva:** né? assim, eh,

**Amanda Rieth Torbes:** Uhum.

**Aurelio Saraiva:** eu não acho que vale a pena a gente focar no arquivo antigo, sendo que eu já desliguei uma aplicação que só vai fazer isso,

**Amanda Rieth Torbes:** Sim. É, não, a gente nem cogitou sobre aplicação de novo, nem era uma nem era um caminho, táélio?

**Aurelio Saraiva:** não. Sim. Não, mas eh o caminho deles ali,

**Amanda Rieth Torbes:** A gente quer usar um serviço que a gente é

**Aurelio Saraiva:** não sei, né? Não sei qual que é a visão deles, né?

**Amanda Rieth Torbes:** sim. Então, só me parece que olhando os arquivos de 2022, que a chance da gente construir os arquivos iguais e isso não servia, é altíssimo. Tá beleza,

**Aurelio Saraiva:** Não, fechou. Então,

**Amanda Rieth Torbes:** combinado.

**Aurelio Saraiva:** valeu, gente. Tchau.

**Amanda Rieth Torbes:** Obrigada.

**Aurelio Saraiva:** Tchau.

**Amanda Rieth Torbes:** Vale, tia. Ciao.

  
  

### **A transcrição foi encerrada após 00:23:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr