# ð Observações  

 13 de mar. de 2026

## \[Contracts\] Daily

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=Y29lb2Jic29yN2xmYmdwMGdtdm40YXQ4N2dfMjAyNjAzMTNUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.4j6ojzq5ip11) 

  

### Resumo

O horário da daily foi ajustado para 11:30, discutindo-se a necessidade de um lançamento urgente de produto e o alinhamento da estrutura do Contrato de Crédito Bancário (CCB) mãe e filha.  
  
**Ajuste de Horário e Lançamento**  
O horário da daily meeting foi confirmado para 11:30, visando otimizar a produtividade dos membros da equipe. Um produto Auto precisava ser lançado novamente em produção devido a ajustes feitos após alertas do BSP.  
  
**Estrutura CCB e Refinamento MFE**  
A adequação do MFE de multiprodutos está quase finalizada, restando apenas um PR para facilitar testes locais sem integração com o backend. Foi decidido que o modelo de contrato será preparado para a estrutura CCB mãe e CCB filha, mesmo para produtos que não a exijam inicialmente.  
  
**Definição de Endpoints e Responsabilidade**  
Foi alinhado que a criação do novo endpoint (V2) para a esteira será de responsabilidade da equipe de cartões, focando apenas em receber a LAP, evitando assim a adição de lógica condicional no endpoint atual. A refatoração do backend multiprodutos será o próximo passo após a conclusão das tarefas atuais.

### Detalhes

  - **Ajuste de Horário da Daily e Comentários Iniciais**: Foi confirmado que o horário da daily será alterado para 11:30 a partir de segunda-feira, conforme a proposta anterior, o que foi bem recebido por Natan Rodrigues De Oliveira por otimizar seu pico de produtividade ([00:01:41](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.it99p2bg2gbz)). Guilherme Malinski juntou-se à reunião, comentando sobre a dificuldade de focar no trabalho durante eventos presenciais devido a interrupções constantes e elevadores lentos no local ([00:03:07](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.jf971289id01)).
  - **Atualização de Guilherme Malinski e Lançamento de Produto**: Guilherme Malinski perguntou se havia pautas urgentes para eles e então mencionou que precisava lançar um produto de Auto novamente em produção ([00:03:42](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.rtt22okb5lw4)). Ele informou que ajustes foram feitos após alertas de BSP relacionados a chamadas para assinatura, que quase derrubaram a BSP ([00:04:29](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.fijsoz9q9b7n)).
  - **Atualização sobre o MFE de Multiprodutos**: Natan Rodrigues De Oliveira relatou que a \*story\* para a adequação do MFE de multiprodutos está quase finalizada, pendente apenas um \*Pull Request\* (PR) para facilitar testes locais. Este PR visa evitar a integração com o backend no início do Auto Equity, e Natan Rodrigues De Oliveira está desenvolvendo uma ferramenta para escolher cenários de teste, como "consignado com seguro prestamista" ([00:04:29](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.fijsoz9q9b7n)).
  - **Atualização sobre o Watch Dog e Refinamento de Tarefas**: Renata Dias Batista informou que o \*Watch Dog\* parou de funcionar e, após verificação, descobriu que um arquivo havia sido omitido durante os testes, e eles pretendem subir o arquivo e finalizar a tarefa rapidamente. Maicon Barbosa Fiuza atualizou suas tarefas de refinamento, que incluem a atualização da documentação do \*end-to-end\* (Endum) e a implementação da busca do \*score\* na LAP, uma alteração considerada pequena e não prioritária para a próxima segunda-feira ([00:05:37](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.b3r51kmjxujr)).
  - **Discussão sobre o Desenvolvimento da API V0 e Estrutura CCB**: Henrique Luiz Sousa levantou a questão dos próximos passos para o desenvolvimento da API V0, que visa refatorar o acesso de dados e incluir a lógica de CCB mãe e CCB filha. Inicialmente, Natan Rodrigues De Oliveira sugeriu a criação de dois \*endpoints\* separados para evitar complexidade em um único ponto, um para produtos sem CCB mãe e outro para a lógica de CCB mãe ([00:08:33](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.6gxf83ibnjan)).
  - **Alinhamento da Estrutura CCB e Modelos de Contrato**: O grupo alinhou a necessidade de a estrutura do contrato já ser preparada para o modelo de CCB mãe e CCB filha, mesmo para produtos que não a exijam inicialmente, como forma de expandir futuras ofertas ([00:11:04](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.71427te9ys7v)). Natan Rodrigues De Oliveira concordou que, por se tratar de um domínio interno, eles podem adaptar o modelo para criar a CCB mãe e CCB filha para todos os contratos que entrarem pela nova esteira, mantendo a filha como o que é exposto ([00:13:42](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.76658omj1kua)).
  - **Responsabilidade pelo Novo Endpoint da Esteira Nova**: Henrique Luiz Sousa expressou preocupação sobre quem deveria desenvolver o novo \*endpoint\* da esteira, argumentando que a API para a virada do Auto Equity (que usa dados da LAP e elimina o \*Acquisition ID\*) deveria ser responsabilidade da equipe, e não da equipe de cartões ([00:15:45](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.yv2wqs9eiosb)) ([00:18:02](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.nnaivvrr7ap7)). Maicon Barbosa Fiuza afirmou que a equipe de cartões estava trabalhando na API que foi discutida no refinamento e que eles estavam focados na parte da CCB mãe e na busca de ativos ([00:17:10](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.ssv2ljhp0gwy)).
  - **Definição de Responsabilidades e Endpoints**: Foi esclarecido que Maicon Barbosa Fiuza fará o ajuste na busca de \*score\* ([00:18:02](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.nnaivvrr7ap7)) ([00:24:13](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.6qvjxphslp4u)). A responsabilidade de criar o novo \*endpoint\* (V2) da esteira nova ficou com a equipe de cartões, que o fará focando apenas em receber a LAP ([00:18:02](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.nnaivvrr7ap7)) ([00:24:51](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.i896xf8pj5aa)). Natan Rodrigues De Oliveira explicou que a criação do novo \*endpoint\* evita que a equipe de cartões precise adicionar lógica condicional (um "if") no \*endpoint\* atual, o que seria considerado um anti-pattern ([00:25:40](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.n25awmcx1f51)).
  - **Planejamento de Tarefas e Refatoração**: Natan Rodrigues De Oliveira solicitou novas tarefas para a tarde, já que estaria liberado após finalizar a documentação do \*front-end\* ([00:27:17](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.gxdu4hg7lkmx)). Renata Dias Batista sugeriu que Natan Rodrigues De Oliveira poderia ajudar a revisar o \*spike\* que eles estavam concluindo ([00:28:03](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.6q86ffa1bj0b)). Maicon Barbosa Fiuza lembrou da sugestão de Aurélio para automatizar a documentação, o que seria um bom \*spike\* ([00:29:12](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.7lqkh06wswez)).
  - **Avanço da Refatoração do Backend e Transferência de Acesso**: Henrique Luiz Sousa concordou que a refatoração do backend multiprodutos, que Natan Rodrigues De Oliveira estimou levar de dois a três dias, seria o próximo passo após a conclusão das tarefas atuais, como o \*spike\* de assinatura. Henrique Luiz Sousa também informou que finalmente conseguiu fechar a transferência de acesso da equipe no Culture Rocks e na Senior, solicitando que a equipe dedique tempo para atualizar seus mapas de desenvolvimento ([00:30:09](https://docs.google.com/document/d/1UmBTQHuD18mAF4OWeeStoNFM7dfqSmUHn3twEyTVZLY/edit?ouid=108913238464406425154#heading=h.7nlsmby86sis)).

### Próximas etapas sugeridas

  - Maicon Barbosa Fiuza will atualizar a documentação do Endum no repositório e fazer a alteração para buscar o score na LAAP e deixar em draft para review.
  - Maicon Barbosa Fiuza will abrir um card sobre a automação da documentação, conforme sugerido por Aurélio.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-z_KodKBbtexwICznV6LDxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 13 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renata Dias Batista:** Olá,  
**Maicon Barbosa Fiuza:** E aí, Renata? Bom  
**Renata Dias Batista:** bom dia, gente.  
**Maicon Barbosa Fiuza:** dia.  
**Renata Dias Batista:** Fala oi pro Natã que ele entrou junto comigo, mas ele fica chateado. Ele não entende como comite funciona,  
**Maicon Barbosa Fiuza:** Não pensa. Nossa,  
**Renata Dias Batista:** não.  
**Maicon Barbosa Fiuza:** ele tá assim agora. Bom dia,  
**Natan Rodrigues De Oliveira:** E aí, bom dia.  
**Maicon Barbosa Fiuza:** Natã.  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Renata Dias Batista:** Que bom. Tudo bem com você?  
**Natan Rodrigues De Oliveira:** Tudo certinho com vocês?  
**Renata Dias Batista:** Tudo bem.  
**Maicon Barbosa Fiuza:** Bem também.  
**Natan Rodrigues De Oliveira:** Sexta-feira chuvosa.  
**Renata Dias Batista:** chuvosa  
**Maicon Barbosa Fiuza:** Nossa, finalmente sexta.  
**Renata Dias Batista:** na minha cabeça.  
**Maicon Barbosa Fiuza:** Caramba.  
**Renata Dias Batista:** Vocês estão ontem, não sei nem o que eu tô fazendo aqui. Na hora que eu que eu saí, eu falei assim: "Ah, não vou nem desligar o computador não, porque eu vou vou mexer um pouquinho mais amanhã e passei esse parece que eu vou mexer muito amanhã.  
   
 

### 00:01:41

   
**Natan Rodrigues De Oliveira:** Eu  
**Renata Dias Batista:** Fique triste na hora, mas  
**Natan Rodrigues De Oliveira:** fico pensando na galera de cartão de crédito.  
**Renata Dias Batista:** nossa.  
**Natan Rodrigues De Oliveira:** Tadinho.  
**Renata Dias Batista:** Pois é. Bo. Quando acabar não vem aquele alívio, né?  
**Natan Rodrigues De Oliveira:** Uhum.  
**Maicon Barbosa Fiuza:** Quando tiver tendo uma semana ruim agora vou lembrar pro pessoal tá pior  
**Natan Rodrigues De Oliveira:** Tadinhos.  
**Maicon Barbosa Fiuza:** Ja.  
**Natan Rodrigues De Oliveira:** Em person vai até quinta, né? São quatro  
**Renata Dias Batista:** É, eu acho que  
**Natan Rodrigues De Oliveira:** dias.  
**Maicon Barbosa Fiuza:** OK. Acho que vai mudar, né, horário da daily a partir de segunda, que é aquele que a gente tinha proposto lá de 11:30,  
**Natan Rodrigues De Oliveira:** Vai.  
**Maicon Barbosa Fiuza:** ver na agenda de vocês, tá assim também, per  
**Renata Dias Batista:** Tá no meu eu tinha visto na hora que ele mudou.  
**Maicon Barbosa Fiuza:** favor.  
**Natan Rodrigues De Oliveira:** Ah, que massa. Ah, eu confesso que eu gostei porque assim, uma coisa que eu não gosto muito é que eu tô a por volta das 10 eu tô no meu meu pico de produtividade.  
   
 

### 00:03:07

   
**Natan Rodrigues De Oliveira:** Aí eu tenho que parar, entra na daí eu perco e aí depois para voltar, bicho, não dá. E aí assim para mim fazer a daily e já sair pro almoço,  
**Renata Dias Batista:** Sim.  
**Natan Rodrigues De Oliveira:** pô, melhor dos mundos.  
**Renata Dias Batista:** É, eu também acho que parte bem amanhã no meio assim. Então você tá começando a dar aquela empolgada,  
**Natan Rodrigues De Oliveira:** Pode  
**Renata Dias Batista:** você para dia,  
**Guilherme Malinski:** Bom dia,  
**Maicon Barbosa Fiuza:** Bom dia. sobrevivido é um inerson,  
**Natan Rodrigues De Oliveira:** crer.  
**Renata Dias Batista:** Ja.  
**Guilherme Malinski:** mano. Deus me livre, mano. Louco, mano. É muito ruim lá. Você é louco, mano. Eu não consigo trabalhar,  
**Maicon Barbosa Fiuza:** bicho.  
**Guilherme Malinski:** mano. A galera me chama toda hora. Aí é um problema, Gui vem aqui. Aí eu tenho que ir lá no 10º andar. Aí eu saio lá do 30º para ir no 10º. Aí é meia hora só para descer,  
   
 

### 00:03:42

   
**Natan Rodrigues De Oliveira:** Nossa.  
**Guilherme Malinski:** porque o elevador lá é horrível, muito demorado. Aí chega lá, eu sento lá e Gui, vem aqui, tem que ver isso aqui também. Nossa, é muito ruim.  
**Maicon Barbosa Fiuza:** Да,  
**Guilherme Malinski:** Não, e eu separei,  
**Maicon Barbosa Fiuza:** виш.  
**Guilherme Malinski:** ó, por exemplo, na qu na quarta-feira eu separei das 1 às quatro. Quem disse que eu consegui focar em fazer alguma coisa? Eu ia criar lá os cards lá, não consegui criar nada. Galera, chama muito.  
**Renata Dias Batista:** Terrível,  
**Guilherme Malinski:** Nossa,  
**Natan Rodrigues De Oliveira:** Eu  
**Guilherme Malinski:** tá doido.  
**Renata Dias Batista:** não  
**Guilherme Malinski:** Eu entrei e agora eu entrei aqui rapidinho perguntar se tem alguma pauta, alguma coisa que vocês precisam falar comigo, que eu tenho mais uma aqui agora em cima.  
**Natan Rodrigues De Oliveira:** não.  
**Renata Dias Batista:** acho que também não.  
**Maicon Barbosa Fiuza:** Semana  
**Natan Rodrigues De Oliveira:** No.  
**Guilherme Malinski:** Fechou. Então vou lá paraa outra aqui do que eu tenho que lançar um produto lá de alto e aí a gente vai subir agora em  
**Maicon Barbosa Fiuza:** não.  
   
 

### 00:04:29

   
**Guilherme Malinski:** produção de novo. A gente subiu na quinta, mas galera fez uns ajustes lá, deu um monte de alerta em BSP aqui também que o Renan, o Natã mandou pra gente das chamadas para assinatura lá.  
**Natan Rodrigues De Oliveira:** Ah,  
**Maicon Barbosa Fiuza:** M.  
**Natan Rodrigues De Oliveira:** sim.  
**Guilherme Malinski:** A gente quase derrubou a BSP.  
**Renata Dias Batista:** Sexta-feira  
**Natan Rodrigues De Oliveira:** Vocês vão ligar a jornada  
**Guilherme Malinski:** É,  
**Natan Rodrigues De Oliveira:** agora?  
**Guilherme Malinski:** a gente vai querer ligar, mas eu vou ver com os meninos como que eles vão fazer ali.  
**Natan Rodrigues De Oliveira:** Tá  
**Guilherme Malinski:** Mas a gente ajustou isso daí já.  
**Natan Rodrigues De Oliveira:** fechou. Eh, eu acompanho um pouquinho. Fechou?  
**Maicon Barbosa Fiuza:** Valeu,  
**Henrique Luiz Sousa:** Bom dia, Ja.  
**Renata Dias Batista:** Bom dia,  
**Maicon Barbosa Fiuza:** aqui  
**Natan Rodrigues De Oliveira:** B  
**Maicon Barbosa Fiuza:** vou compartilhar aqui pra gente hoje. Acho que essa semana eu não fui ainda. Deixa eu mandar aqui. Hum. Validation. Tem aqui com Nathan. Acho que adequação do MFE de multiprodutos.  
   
 

### 00:05:37

   
**Natan Rodrigues De Oliveira:** Boa. Eh, acabei de subir, então essa história tá quase pronta, tá? Eu só não coloquei para Don ainda porque eu vou abrir um PRzinho eh para para facilitar nossos testes, tá? Nossos testes local, pra gente não ter que ficar se integrando ali com backend, principalmente nesse começo de Auto equity, que a gente ainda não tem contratos ali com algumas informações por conta da falta da nova esteira, né? E assim, gente, eu tô eu tô montando um negocinho bem interessante pra gente poder até escolher o cenário, tipo, eu quero consignado com seguro prestamista,  
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** consignado sem seguro, alto com cartão, coisa desse tipo, para, tipo, a gente só subir o front e poder passar pelas telas como se tivesse ali fazendo realmente a jornada, tá? Então vai facilitar bastante. Eu vou fazer uma documentação também pra gente poder usar e também que há outras pessoas que que precisam testar, né, pro futuro aí. E aí, assim que eu abrir esse PR, eu vou abrir daqui a pouco, eu já jogo esse card para Dani,  
**Maicon Barbosa Fiuza:** Top demais,  
**Natan Rodrigues De Oliveira:** beleza?  
**Maicon Barbosa Fiuza:** mano.  
   
 

### 00:06:41

   
**Maicon Barbosa Fiuza:** Tem um com R também aqui que é o Watch Dog.  
**Renata Dias Batista:** Esse funcionou ontem e aí hoje não funcionou. E aí eu fui olhar o que que é. Parece que eu esqueci de subir um arquivo, é, que eu tinha pagado ali no meio dos testes e tudo mais. Vou colocar ele aqui de novo e dar ali uma última conferida, mas aí a já finalizou também. Rapidinho, coloca ele comidone. E é isso.  
**Maicon Barbosa Fiuza:** Top demais. Tem um aqui comigo em duen. Acho que a parte do refin de ontem ali, bastante coisa que eu tinha mapeado aqui acabou saindo, foi pro pessoal fazer, mas tinha dois pontos aqui que eu deixei ainda, que é a documentação do endum, eu verifiquei aqui, tá desatualizada lá no nosso rep. Aí eu aproveitei e puxei já para atualizar ela. E a busca do score naap ali que eu conversei, que a gente conversou ontem no refina, né? Eu falei pro pessoal que não seria prioritário eles fazerem pra segunda às 10 e a gente poderia fazer, que é só uma alteração pequena e um arquivo só.  
   
 

### 00:07:43

   
**Maicon Barbosa Fiuza:** Então eu vou deixar esse cara aqui também já feito. Só não vou subir, vou deixar em draft ali para não atrapalhar o pessoal que vai ter que testar as coisas segundo as 10, mas vou deixar ali já pronto para para review. Aí do meu lado é isso. E de bord, eu acho que é isso, né, gente?  
**Renata Dias Batista:** O Gui acabou criando o o card do  
**Maicon Barbosa Fiuza:** Opa, deixa  
**Renata Dias Batista:** Spike.  
**Maicon Barbosa Fiuza:** compartilhar  
**Renata Dias Batista:** Eu não coloquei ele como em desenvolvimento, mas eh eu já dei uma olhadinha e aí então já eu nem sei que ele mandou o pessoal.  
**Maicon Barbosa Fiuza:** esse daqui.  
**Renata Dias Batista:** É isso aí mesmo.  
**Maicon Barbosa Fiuza:** Acho que é esse. É frame.  
**Renata Dias Batista:** É isso mesmo.  
**Maicon Barbosa Fiuza:** É o frame, né? Acho que é  
**Renata Dias Batista:** É. Então, já dei uma, comecei a dar uma olhadinha ali,  
**Maicon Barbosa Fiuza:** isso.  
**Renata Dias Batista:** eh, e aí, né, o povo também vai precisar desse para rápido, mas tá saindo aqui. Ok.  
   
 

### 00:08:33

   
**Maicon Barbosa Fiuza:** Show pecados.  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** eu tenho  
**Henrique Luiz Sousa:** Tá aí. Eh, eu eu tenho uma dúvida com relação ao aos próximos passos aí que você vai puxar o Maicon ou todo mundo, né? Eh, mas a ideia é puxar o desenvolvimento já da API da V0, né?  
**Maicon Barbosa Fiuza:** É que eu acho que o pessoal puxou a pila lá para que a  
**Henrique Luiz Sousa:** Hum.  
**Maicon Barbosa Fiuza:** gente ia refatorar agora, né, de parar de buscar a LAP. Então eles já vão fazer, já vão fazer essa API com a parte do CCB mãe, CCB filha. E eu acho que o próximo passo nosso é desacoplar por produto, né?  
**Henrique Luiz Sousa:** Так.  
**Maicon Barbosa Fiuza:** Porque ainda tá muito fechado no autoecotano lá. Aí a gente tinha feito até um refina já do que a gente aplicaria ali para fazer essa desacoporação ali na hora de buscar os dados. Eu acho que já daria para entrar esse cara.  
**Henrique Luiz Sousa:** Tá bom.  
**Maicon Barbosa Fiuza:** Que vocês acham, time?  
**Natan Rodrigues De Oliveira:** Não, eu, cara, eu vejo um pouco diferente porque até a gente tinha conversado, eh, eu acho que a gente vai precisar de dois end points, porque colocar em um end point só toda essa lógica de construir um contrato novo pela Esteira nova e construir CCB mãe, CCB filha, acho que vai ficar uma mossoroca gigante, tá?  
   
 

### 00:09:54

   
**Natan Rodrigues De Oliveira:** Então eu eu esse esse end point que o Henrique comentou, eu acho que ainda vai ser válido. A gente pode construir esse novo end point para passar só eh os produtos da nova esteira que não precisam de CCB mãe e a gente deixa esse outro end point para eles fazerem,  
**Maicon Barbosa Fiuza:** M.  
**Natan Rodrigues De Oliveira:** para eles fazerem a CCB mãe deles lá, tá? Então a gente é como se a gente tivesse dois end points para a nova esteira, um end point focado em CCB mãe e um end point focado só no contrato padrão que a gente já conhece.  
**Maicon Barbosa Fiuza:** Justo  
**Natan Rodrigues De Oliveira:** Por por que eu eu digo isso?  
**Henrique Luiz Sousa:** Так.  
**Natan Rodrigues De Oliveira:** Porque eu não sei, eu simplesmente não sei se esses novos contratos virão já com essa mecânica de CCB mãe. Então, por exemplo, auto, quando eles começarem a entrar aqui pela nova esteira, como é que vai ser? Entendeu? Vai, já vai ter CCB mãe? Eu acho que não.  
**Henrique Luiz Sousa:** Eh, boa. Eu eu acho que tem que já tem que ser possível ter estar nesse modelo, porque com certeza eles vão querer expandir a oferta depois para para a esteira nova também, entendeu?  
   
 

### 00:11:04

   
**Henrique Luiz Sousa:** Então, o ideal seria que a criação do contrato já de qualquer contrato já seja nessa nessa estrutura para que a gente possa expandir ali cartões e permitir que tudo já corra conforme o esperado, né? Eh, eles estão aplicando isso na esteira antiga, mas eh é ideal que a que a nova tenha um um ali, né, que seja bem bem semelhante ali, né, que tenha um comportamento semelhante. Então, eh, talvez vale vale a gente conversar uma, puxar depois um um papo com o Aurélio para entender um pouquinho sobre isso, mas eh essa estrutura nova não deveria, ela deveria ser transparente para quem tá chamando o contrato, né, salvo o parâmetro a mais que tem que ser passado ali. Mas eu aí eu fiquei na dúvida, eh, por que que nós precisaríamos de um de um end point, desses end points separados, né? Eu tinha entendido que todas as informações estariam na lap. Então, se a gente vai ler tudo da LAP, o que que parâmetros a mais a gente tá recebendo? Não sei se vocês já têm essa visão.  
**Natan Rodrigues De Oliveira:** Não, a gente tem, mas eu só fiquei com com dúvida, eh, como que a gente vai lidar com end point só para fazer esses dois fluxos, né, de criar CCB m,  
   
 

### 00:12:40

   
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** CCB filhote ou só o cartão Uno ali, né?  
**Henrique Luiz Sousa:** Uhum. Mas aí não,  
**Natan Rodrigues De Oliveira:** E aí eu acho que então seria,  
**Henrique Luiz Sousa:** aí não seria pela pelo que tem na lap.  
**Natan Rodrigues De Oliveira:** mas a gente tá fazendo toda uma uma toda configuração ali, sabe? toda uma um passo a passo paraa gente criar mãe aí fazer que que o que o cartão que não que o cartão, perdão, que o contrato que não precisa ser mãe passe por ela.  
**Henrique Luiz Sousa:** Hum  
**Natan Rodrigues De Oliveira:** Eu acho um pouco complicado,  
**Henrique Luiz Sousa:** hum.  
**Natan Rodrigues De Oliveira:** mas a gente pode ver, né? A gente pode ver de unificar, porque uma não de boa,  
**Henrique Luiz Sousa:** Tá bom.  
**Natan Rodrigues De Oliveira:** a gente conversa nisso assim que,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** né? Mas a gente pode ver de  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** unificar.  
**Henrique Luiz Sousa:** Eh, pensando assim no no que que cartões tá chegando e que pode ser necessário expandir cartões depois para home, né, que eu já ouvi conversas falando sobre isso e para outros produtos. Será que não faria sentido a gente pensar em no nosso modelo já ser eh já ser dessa maneira para todo mundo, sabe?  
   
 

### 00:13:42

   
**Henrique Luiz Sousa:** com CCB mãe também, tipo, a gente tem a CCB mãe e filha para quem para qualquer produto. E quem precisa usar uma filha adicional, a gente já tá preparado para isso. Se não precisar segue transparente, entendeu? E aí quem chama contract não precisa saber, não precisa conhecer esse modelo de mãe e filha, né? Não precisa pilotar isso. A gente com pelo pelas informações da Lap, a gente entende ali que já a gente primeiro, né, já tem esse modelo e se já tem cartões ou se já tem outras coisas. Será que pensar por esse caminho não poderia agregar agregar pro nosso paraa nossa aplicação aqui, pro nosso modelo, não é verdade? Pro nosso  
**Natan Rodrigues De Oliveira:** Não gostei. Eh, tem esse ponto aí, realmente eu tava eu tava com dúvida,  
**Henrique Luiz Sousa:** domínio.  
**Natan Rodrigues De Oliveira:** né, como é que a gente iria lidar com CCB mãe para produtos que não precisam de CCB mãe, mas como é um domínio nosso, a gente pode adaptar, a gente que vai a gente que vai se resolver aqui dentro de casa, né?  
**Henrique Luiz Sousa:** Mhm.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** É. É, me parece fazer sentido a gente deixar tudo preparado para isso,  
   
 

### 00:14:50

   
**Natan Rodrigues De Oliveira:** Pode ser.  
**Maicon Barbosa Fiuza:** Qu  
**Henrique Luiz Sousa:** que aí se amanhã eles quiserem oferecer um cartão para home, eles oferecem e a gente já tá preparado para lidar com uma cobrança ali, uma filha depois,  
**Natan Rodrigues De Oliveira:** Então,  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** só para só para combinar aqui, tudo que entra por essa nova esteira, a gente cria mãe e CCB filhote. Tudo, tudo, tudo.  
**Henrique Luiz Sousa:** Uhum. É, eu eu entendo que sim.  
**Natan Rodrigues De Oliveira:** Beleza,  
**Henrique Luiz Sousa:** se a não ser que vocês vejam algum algum outro ponto ali que impeça, né? Mas eu entendo  
**Natan Rodrigues De Oliveira:** tu vê.  
**Maicon Barbosa Fiuza:** Cara,  
**Henrique Luiz Sousa:** que  
**Maicon Barbosa Fiuza:** não, não,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** porque o que a gente vai ceder lá pra frente é só a filha, né?  
**Natan Rodrigues De Oliveira:** Sua filha.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Sua filha.  
**Maicon Barbosa Fiuza:** Vai ficar só aqui dentro mesmo.  
**Natan Rodrigues De Oliveira:** Угуm.  
**Henrique Luiz Sousa:** Tá. Não. Beleza.  
**Maicon Barbosa Fiuza:** No.  
**Henrique Luiz Sousa:** Aí eh a questão da da API que a gente falou, ficou falou ali de fazer, né?  
   
 

### 00:15:45

   
**Henrique Luiz Sousa:** que ele que eles vão puxar também. Ah, hoje a gente tem a esteira de alto passando por aquela API que usa o Acquisition ID, né? Eles vão fazer uma API, a nossa essa API nova agora que pega tudo da LAP. É isso. Porque lembra,  
**Maicon Barbosa Fiuza:** И  
**Henrique Luiz Sousa:** a gente, uma coisa é o que o cartões precisa, outra coisa é aquela virada que a gente tem que fazer de alto,  
**Maicon Barbosa Fiuza:** угуm  
**Henrique Luiz Sousa:** né? O o Aurélio falou que a gente não pode seguir com aquisição ID, então a gente precisa de uma API nova para que auto possa virar a esteira deles para ela, né? Essa API eles vão eh cartões vai puxar  
**Maicon Barbosa Fiuza:** essa PI que eles puxaram agora ser e era essa PI. Tanto que o refina de ontem, eu tava preparado só para falar dessa parte no começo,  
**Henrique Luiz Sousa:** dela. É, tá. Eh, eh,  
**Maicon Barbosa Fiuza:** mas aí  
**Henrique Luiz Sousa:** eu tinha entendido que ela seria nossa ainda e que eles entrariam a partir do service  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** ali que que cria filha e mãe e tal, porque eh bom, a gente acaba honerando eles com com essa atividade e talvez ela se seja mais nossa, né, pensando que a gente já tinha que fazer isso para adequar paraa virada de alto, como conforme o Aurélio tinha é passado para nós, né?  
   
 

### 00:17:10

   
**Maicon Barbosa Fiuza:** É, tem,  
**Henrique Luiz Sousa:** Que que vocês  
**Maicon Barbosa Fiuza:** eu acho que da parte ali do dos campos novos,  
**Henrique Luiz Sousa:** acham?  
**Maicon Barbosa Fiuza:** acho que só que eles iam ter que mexer, que é o a parte do draft ali do state, que é aí que a gente busca busca as coisas, né, que a gente tá buscando em decision lá. Aí essa parte eu falei para eles que eles não precisariam fazer,  
**Henrique Luiz Sousa:** Uhum.  
**Maicon Barbosa Fiuza:** que aí já eu até mapei ali, vou puxar aqui para para ajustar pra gente buscar na lápia em vez de buscar a  
**Henrique Luiz Sousa:** Mhm.  
**Maicon Barbosa Fiuza:** decision. Então eu acho que as coisas que eles estão mexendo são as coisas que eles iam ter que buscar mesmo para para montar ali a a o CCB  
**Henrique Luiz Sousa:** receber. Uhum. Tá.  
**Maicon Barbosa Fiuza:** mãe.  
**Henrique Luiz Sousa:** Tá bom.  
**Natan Rodrigues De Oliveira:** Tá, só para deixar claro, então a gente a gente só vai fazer o ajuste de busca de score, certo, Marc? Eles vão montar esse end point novo que é o V2 que você falou.  
**Maicon Barbosa Fiuza:** Угуm.  
   
 

### 00:18:02

   
**Natan Rodrigues De Oliveira:** Eles que vão montar a estrutura do base credit Certificate, que é a CCB mãe. Eles que vão fazer a busca ali de person asset, né? As garantias. Fechou?  
**Henrique Luiz Sousa:** Tá bom. Tá. Eu eu ainda tô tô pensando nesse ponto. Eu acho que a o end point é nosso, tá? Eu acho que nós deveríamos fazer esse esse end point.  
**Maicon Barbosa Fiuza:** Sim.  
**Henrique Luiz Sousa:** Eh, te esquece, vamos esquecer cartões, vamos pensar na auto com contracts.  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** Esse end point para auto fazer a virada, isso é contexto nosso. Nós não podemos passar pro pessoal de cartões fazer. Então, esse end point que recebe recebe a chamada ali e olha paraa LAAP e coleta todas as informações dela, né, e elimina acquisition ID, entre outros parâmetros ali que a gente não pode ter no fluxo de criação de cartão. Isso é nosso, nós não podemos passar para eles, senão a gente vai honerar eles e e pode até gerar uma repercussão ali ruim depois,  
**Natan Rodrigues De Oliveira:** Yes.  
**Henrique Luiz Sousa:** mas eh esse ponto a gente tem que puxar aqui, tá?  
   
 

### 00:19:18

   
**Henrique Luiz Sousa:** Esse esse end point, o que que eles têm que fazer?  
**Maicon Barbosa Fiuza:** M.  
**Henrique Luiz Sousa:** Fazer toda a adaptação para CCB mãe, buscar as informações que eles precisam ali para tratar CCB mãe e filha para para as coisas que eles têm que que eles que eles têm de necessidade para avançar, tá? Isso aí é contexto deles. Então eu aí acho que vale a gente puxar um alinhamento com eles, entender até onde eles já foram ou não nisso,  
**Maicon Barbosa Fiuza:** Угу.  
**Henrique Luiz Sousa:** mas se eles não mexeram nessa PI ainda, a gente traz para cá. E aí, eh, seria, eh, seria, e aí, aliás, e aí a gente precisa ainda de uma forma eh transparente para cartões, né, garantir que eles consigam eh imagina que a gente não sobe essa PI, a gente decide que essa API de virada ali da LAP não vai subir agora. Trabalhando com o que existe, eles precisam conseguir fazer a criação e seguir, né? Uma premissa para eles é inserir os as os pré-requisitos de cartão na Lap. E aí, baseado na LP, eles fazem a recuperam essas informações e seguem a vida. Essa nova PI, ela tá tá fora fora disso.  
   
 

### 00:20:29

   
**Henrique Luiz Sousa:** E aí quando a gente subir ela, a gente vai alinhar com o time de Catelhó lá de alto com Sony e o Marcelinho. É o Marcelinho, não, é um malvar, acho, né? E eles vão fazer a virada do lado deles. Aí eles vão fazer um adapter lá do lado deles que coleta todas as informações e populam a LAP para que a gente possa gerar o contrato. Mas acho que a gente precisa desacoplar essas esses dois caminhos  
**Natan Rodrigues De Oliveira:** Ja.  
**Henrique Luiz Sousa:** para para diminuir riscos ali pro pro pessoal de cartões. Na segunda-feira 10 da manhã eles têm que fazer fazer uma primeira validação, né?  
**Natan Rodrigues De Oliveira:** Tá? Eh, eu acho que dá pra gente sentar e conversar, então, porque fazer só o end point não vai não vai ter tanto impacto assim. O ponto é como esse ind point já vai gerar essa nova estrutura, a gente já precisa tipo receber as informações ali que são simples, tá? o Henrique é Lap e a versão da Lapí pro us pro pro caso de uso de criação de contrato.  
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** E aí esse case vai ser muito específico das modificações que eles já estariam fazendo, entendeu?  
   
 

### 00:21:34

   
**Henrique Luiz Sousa:** Угу.  
**Natan Rodrigues De Oliveira:** Então a gente puxar esse end point vai ser assim um commit de 5 minutinhos, não vai ter tanto impacto para eles, entendeu? Então eu fico eu fico me perguntando assim se realmente é necessário, porque às vezes eles já estão puxando alguma coisa e a gente já vai fazer alguma alguma modificação  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** aqui e pode onerar eles, né? o o o tempo deles. Então eu fico me pedando até onde a gente iria.  
**Henrique Luiz Sousa:** Entendi. É, é que teoricamente eles não precisam nem nem disso,  
**Maicon Barbosa Fiuza:** Что?  
**Henrique Luiz Sousa:** né? Poderia falar para eles, ó, gente, deixa quieto esse end point novo aí, consome, pega no end point atual as informações que vocês precisam da lap e segue a vida. Não.  
**Natan Rodrigues De Oliveira:** Sim, se eu acho que sim, mas aí acho que seria seria melhor criar esse end point novo e já apontar  
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** para esse esse caso de uso que vai de fato construir a a CCB mãe, que é o que eles estão fazendo. Aí o o que eu tô comentando é esse end point novo a gente pode passar só o contrato para eles  
   
 

### 00:22:42

   
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** fazerem porque é uma questão assim de de 5 2 minutos, né, de de 2 5 minutos para eles fazerem porque o trabalho bruto mesmo vai ser justamente esse caso de uso novo para  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** montar a estrutura da CCB mãe.  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** Não sei se o Maon tá se se ele concorda comigo,  
**Henrique Luiz Sousa:** Entendi.  
**Natan Rodrigues De Oliveira:** né,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Maon,  
**Maicon Barbosa Fiuza:** Justo não,  
**Henrique Luiz Sousa:** Tá bom.  
**Natan Rodrigues De Oliveira:** você vê algum ponto que eu tô falando aqui de besteira.  
**Maicon Barbosa Fiuza:** não. Bem alinhado.  
**Henrique Luiz Sousa:** Tá bom. Mas, mas esse end point novo e ele tem a dependência de  
**Natan Rodrigues De Oliveira:** Hum.  
**Henrique Luiz Sousa:** auto popular a LAP, gerar todas as informações do lado dele, né, do lado de  
**Natan Rodrigues De Oliveira:** Então, mas mas isso não é pelo end point,  
**Henrique Luiz Sousa:** lá.  
**Natan Rodrigues De Oliveira:** isso é pelo um caso de uso que já tá dentro do do código nosso, que aí o Maon já vai mexer. Porque assim, o que o que que a gente tá fazendo?  
   
 

### 00:23:32

   
**Henrique Luiz Sousa:** Hum.  
**Natan Rodrigues De Oliveira:** a gente tá batendo na lap, né, para pr para alto legado hoje existe produção. A gente já tá batendo, a gente já tá batendo na Lap,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** só que lá na Lapos campos que o Aurélio colocou de score. E aí em vez em vez de pegar esse score,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** a gente tá pegando um outro ID na LAP para bater em 10, entendeu?  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** E aí em vez de fazer isso,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** a gente só vai apontar para esse novo campo. Isso é fácil,  
**Henrique Luiz Sousa:** A gente vai pegar lá na lap.  
**Natan Rodrigues De Oliveira:** só que isso,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** só que isso não depende do end point novo a ser criado.  
**Henrique Luiz Sousa:** Ah,  
**Natan Rodrigues De Oliveira:** Isso é um é um código muito mais profundo,  
**Henrique Luiz Sousa:** tá. Entende?  
**Natan Rodrigues De Oliveira:** entendeu?  
**Henrique Luiz Sousa:** Já é uma alteração do nosso lado para só fazer para coletar essa informação da Lap ao invés de chamar aquis e outra coisa.  
   
 

### 00:24:13

   
**Maicon Barbosa Fiuza:** E e essa daí eu já até mapei essa atividade aí.  
**Natan Rodrigues De Oliveira:** Isso é isso.  
**Maicon Barbosa Fiuza:** Tá lá no quadro lá.  
**Henrique Luiz Sousa:** Ah,  
**Maicon Barbosa Fiuza:** Vou puxar  
**Henrique Luiz Sousa:** tá, entendi, entendi,  
**Natan Rodrigues De Oliveira:** Exato.  
**Henrique Luiz Sousa:** entendi.  
**Maicon Barbosa Fiuza:** lá.  
**Henrique Luiz Sousa:** Eu eu havia entendido que o end point atual recebia parâmetros a mais ali por conta  
**Natan Rodrigues De Oliveira:** Ah, não, não, não, não,  
**Henrique Luiz Sousa:** do por conta da dessa dessa informação, tá?  
**Natan Rodrigues De Oliveira:** não.  
**Henrique Luiz Sousa:** Entendi. Entendi. Então esse end point já existe. E a E aí eles vão criar um end point novo porque eles precisam passar mais  
**Natan Rodrigues De Oliveira:** Não,  
**Henrique Luiz Sousa:** parâmetros.  
**Natan Rodrigues De Oliveira:** eles só vão passar lá. É porque assim o o end point atual a gente a gente tem outros parâmetros ali de desembolso, por exemplo, e aí desembolso vai ficar tudo lá na Lap também,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** né? É, inclusive é um outro ponto pra gente poder mapear,  
**Henrique Luiz Sousa:** Ah.  
**Maicon Barbosa Fiuza:** Угуm.  
   
 

### 00:24:51

   
**Natan Rodrigues De Oliveira:** mas o esse o end o end point atual, perdão, ele recebe informações de desembolso e pricing, né?  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** O end point novo a gente só vai receber lápis só.  
**Henrique Luiz Sousa:** que é não é para receber desembolso pricing também, tá?  
**Natan Rodrigues De Oliveira:** Não é para receber  
**Henrique Luiz Sousa:** E é, entendi. E aí,  
**Natan Rodrigues De Oliveira:** asira  
**Henrique Luiz Sousa:** mas esse end pointo, ele vai nascer por causa de cartões ou ele tá nascendo por causa da da esteira nova e de como deveria ser contracts?  
**Natan Rodrigues De Oliveira:** nova. Esteira nova 100% esteira nova.  
**Henrique Luiz Sousa:** Uhum. Entendi.  
**Natan Rodrigues De Oliveira:** E aí,  
**Henrique Luiz Sousa:** Então é, então se se ele não se a gente não fosse fazer esse esse end point agora,  
**Natan Rodrigues De Oliveira:** como  
**Henrique Luiz Sousa:** cartões conseguiria com o end point que já existe seguir a vida deles, entendeu? É esse o ponto.  
**Natan Rodrigues De Oliveira:** eh sim,  
**Henrique Luiz Sousa:** A gente tá misturando cartões com a esteira  
**Natan Rodrigues De Oliveira:** sim.  
**Henrique Luiz Sousa:** nova  
**Natan Rodrigues De Oliveira:** Então, mas cartões é da esteira nova,  
**Henrique Luiz Sousa:** também.  
   
 

### 00:25:40

   
**Natan Rodrigues De Oliveira:** entendeu? E aí assim o o o ponto que eu tô o ponto que eu tô querendo colocar aqui é o seguinte. No no end point atual que a gente já tem produção, eles vão ter que criar meio que uma branch, um if ali, um condicional, né, para ver se é auto equity,  
**Maicon Barbosa Fiuza:** Yeah.  
**Natan Rodrigues De Oliveira:** um cartão nova esteira para direcionar para um outro caso de uso que vai precisar fazer toda a lógica de  
**Henrique Luiz Sousa:** Mhm.  
**Natan Rodrigues De Oliveira:** CCB mãe. Aí em vez de fazer esse esse esse fluxo, essa quebra, esse antipattern, a gente já cria um end point novo que já aponta para esse caso de uso sem precisar modificar o  
**Henrique Luiz Sousa:** Uhum, entendi.  
**Natan Rodrigues De Oliveira:** código atual de auto equity  
**Henrique Luiz Sousa:** Tá bom. Mas aí é, mas é esse que é o ponto que a gente vai ter que fazer autoecut e apontar para para esse novo. E para ele apontar para esse novo,  
**Natan Rodrigues De Oliveira:** aí.  
**Henrique Luiz Sousa:** ele eles vão ter que fazer o adapter que popula a LAP. E o e o time de alto falou que só vai poder fazer isso no a vai conseguir entregar no final de março. Então a gente vai acabar transferindo uma responsabilidade.  
   
 

### 00:26:40

   
**Henrique Luiz Sousa:** Ou cartões faz isso ou cartões fica bloqueado até autoentregar,  
**Maicon Barbosa Fiuza:** Угу.  
**Henrique Luiz Sousa:** entendeu?  
**Natan Rodrigues De Oliveira:** Não, não tem essa essa dependência.  
**Henrique Luiz Sousa:** Ah, é por causa da nossa virada. Desculpa, desculpa.  
**Natan Rodrigues De Oliveira:** Isso não tem.  
**Henrique Luiz Sousa:** É, é por causa da da do do da alteração que a gente vai fazer do consumo.  
**Natan Rodrigues De Oliveira:** Eh,  
**Henrique Luiz Sousa:** Desculpa.  
**Natan Rodrigues De Oliveira:** perfeito que o Maon já mapeou.  
**Henrique Luiz Sousa:** Boa, boa, boa, boa, boa,  
**Natan Rodrigues De Oliveira:** Perfeito,  
**Henrique Luiz Sousa:** boa. Tá bom, tá bom.  
**Natan Rodrigues De Oliveira:** perfeito.  
**Henrique Luiz Sousa:** Beleza. Ficou claro para mim, gente.  
**Natan Rodrigues De Oliveira:** Não, beleza. Não, fica,  
**Henrique Luiz Sousa:** Valeu.  
**Natan Rodrigues De Oliveira:** fica em paz, Henrique. É realmente muita coisa pra gente poder alinhar. Não, mas assim, eh,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** vamos alinhar ali certinho com essas premissas, tá? A gente vai ter que vamos fazer a nova esteira.  
   
 

### 00:27:17

   
**Natan Rodrigues De Oliveira:** Cartão passa pela nova esteira e a gente garante que quando o Auto equity só fazer a virada,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** eles só vão chamar o nosso end point, não vai ter nenhum problema, cartão não fica bloqueado e nem autoeco utilidade fica bloqueado. A gente leva essas premícias,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** tá?  
**Henrique Luiz Sousa:** Não. Perfeito. Beleza.  
**Natan Rodrigues De Oliveira:** Acho que é  
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** importante,  
**Henrique Luiz Sousa:** tinha mais algum ponto que eu ia perguntar, mas depois eu a hora que eu lembrar eu pergunto. Beleza.  
**Natan Rodrigues De Oliveira:** não. Eh, tem um ponto que eu queria levantar. Gente,  
**Henrique Luiz Sousa:** Лиза.  
**Natan Rodrigues De Oliveira:** desculpa, tá? Mas é é rapidinho. Eh, quando eu abrir esse PR do Fronte, eu não vou ter mais tarefas, né? E aí hoje à tarde eu tava pensando em justamente finalizar essa parte de documentação para fornecer ali pro pessoal de inor source, mas essa parte vai demorar uma horinha, entendeu? O resto da tarde eu não teria muito mais o que fazer.  
   
 

### 00:28:03

   
**Natan Rodrigues De Oliveira:** Eu queria avaliar com vocês o que que dá para eu fazer, o que que dá para eu puxar.  
**Henrique Luiz Sousa:** Boa. Fala aí,  
**Natan Rodrigues De Oliveira:** Vocês precisam de ajuda em alguma frente ou tem alguma outra frente para eu puxar?  
**Henrique Luiz Sousa:** tá  
**Maicon Barbosa Fiuza:** Ah.  
**Henrique Luiz Sousa:** bem?  
**Renata Dias Batista:** Eu acho que a gente pode avaliar junto o Spike, que eu já tô finalizando aqui e e só avaliar mesmo. Acredito que não deve demorar muito, mas só dar uma repassada aqui comigo para para ver se eu pensei certo, se você pensa alguma coisa diferente.  
**Natan Rodrigues De Oliveira:** Não. Beleza, beleza. Mas e isso eu acho que ainda é um per que vai ser mais rápido ali, né?  
**Renata Dias Batista:** Sim,  
**Natan Rodrigues De Oliveira:** Né?  
**Renata Dias Batista:** eu também acho que vai ser bem rapidinho.  
**Natan Rodrigues De Oliveira:** Re não. Beleza. Eh, tem alguma coisa que eu possa puxar, que eu possa ajudar o pessoal? Maicon, se você tiver alguma coisa, ou se a gente já pega, já puxa algum outro desenvolvimento, Henrique, que tem alguma outro spike que existe?  
**Maicon Barbosa Fiuza:** О.  
**Natan Rodrigues De Oliveira:** Porque assim, a gente a gente já fez a entrega do do MFE Multiprodutos, a Renata tá lidando ali com iframe de assinatura em tela.  
   
 

### 00:29:12

   
**Natan Rodrigues De Oliveira:** Eh, eu acho que só sobrou essa questão de refaturação, né, backend de multiprodutos.  
**Maicon Barbosa Fiuza:** Mano, tem uma que eu lembrei agora que teve o papo com Aurélio, eu tinha dado até uma olhadinha assim, mas eu não mapei a tese, que ele falou da gente deixar mais automático lá a questão da  
**Henrique Luiz Sousa:** Угуm.  
**Maicon Barbosa Fiuza:** documentação. Ele mandou até uns repos lá de, eu acho que é o da própri o low application, né, o da Lap lá, que ele tá assim mais automatizado.  
**Natan Rodrigues De Oliveira:** Não,  
**Maicon Barbosa Fiuza:** Aí talvez dê para dar meio que um spikezinho de documentar esse cara. Eu eu acho que é é simples ali, mas eu acho  
**Natan Rodrigues De Oliveira:** foi só pegar e desenvolver mesmo,  
**Maicon Barbosa Fiuza:** que  
**Natan Rodrigues De Oliveira:** né? Não  
**Henrique Luiz Sousa:** О. Ô Maon, você abre, por favor, um card sobre isso pra gente?  
**Maicon Barbosa Fiuza:** abro.  
**Natan Rodrigues De Oliveira:** fechou.  
**Henrique Luiz Sousa:** Eu gostei do É um tema importante.  
**Maicon Barbosa Fiuza:** Uhum.  
**Henrique Luiz Sousa:** Eh, e sobre a refatoração, ô, ô, Natã, você tem uma ideia de de quanto tempo a gente iria gastar com ela?  
   
 

### 00:30:09

   
**Natan Rodrigues De Oliveira:** Uns dois, três dias.  
**Henrique Luiz Sousa:** É. Tá. E aí?  
**Natan Rodrigues De Oliveira:** Ja.  
**Henrique Luiz Sousa:** Não, beleza. Eu eu acho que vale puxar essa refatoração. Como a gente tá ainda ainda em fase ali de fechar o spike da assinatura em tela, né? A gente tá tá conseguindo avançar com as outras. Acho que ela ela encaixa bem agora. Então, eh, você se liberando puxa essa refatoração e a gente na na semana que vem acho que vai precisar refinar um pouquinho, fazer uns refinamentos com relação a ao assinatura em tela e outras coisas, né? Mas acho que dá para encaixar nesse momento.  
**Natan Rodrigues De Oliveira:** Tá. Não, fechou. Só para alinhar com vocês mesmo, gente.  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** Valeu.  
**Henrique Luiz Sousa:** Valeu, gente. Eh, façam o mapa de vocês de desenvolvimento, por favor.  
**Natan Rodrigues De Oliveira:** Nossa,  
**Henrique Luiz Sousa:** Eu finalmente consegui eh fechar a transferência de vocês para mim, tá? Então agora eu tô com acesso lá no Culture Rocks,  
**Natan Rodrigues De Oliveira:** verdade.  
**Henrique Luiz Sousa:** na Senior também. Então eh separa um tempinho aí, uma hora hoje para para avançar. Na segunda-feira eu vou dar uma olhadinha, a gente vai falando assim que sobre os pontos lá.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Fechou? Valeu pessoal, bom dia. Bom dia para todos. Bo bom final de semana se não nos falarmos mais.  
   
 

### A transcrição foi encerrada após 00:31:40

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr