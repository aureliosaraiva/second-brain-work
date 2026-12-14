# ð Observações  

 abr. 22, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MjJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?usp=drive_web&tab=t.9iciewtgpo66) 

  
  

### Resumo

O encontro começou com saudações e detalhes das férias de um membro da equipe, passando para atualizações sobre o uso de ferramentas de IA, e se concentrou nas evoluções técnicas de testes integrados e adaptação de contratos para a nova esteira.  
  
**Detalhes das férias e IA**  
Henrique Luiz Sousa, que retornou de férias, compartilhou detalhes da viagem a Foz do Iguaçu e mencionou o uso de ferramentas de IA para resumir threads no Slack. A equipe discutiu a utilidade da ferramenta de IA para se atualizar sobre o trabalho acumulado.  
  
**Melhoria de testes integrados**  
A equipe planeja evoluções para reduzir o tempo de execução da esteira de testes integrados, que atualmente é de 27 minutos, e busca recuperar o acesso de administrador para ignorar testes em casos simples. Também foi discutida a adequação do MFE para a nova esteira, corrigindo um erro de carregamento de dados de assinatura.  
  
**Migração para CJ Widget e RFC**  
A equipe migrou o Esig para o CJ Widget, que será a base para futuras evoluções, e abriu uma Request for Comments (RFC) para adequar os contracts à nova esteira e novas ADRs. O objetivo é garantir que as telas fiquem 100% independentes para facilitar futuras alterações.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Acesso Admin: Solicitar ao Renato conceder acesso de administrador para toda a equipe.
  - \[Maicon Barbosa Fiuza\] Testar Ajustes: Ligar para Natan durante a tarde para testar o reajuste das informações de assinatura.
  - \[O grupo\] Revisar RFC: Ler a RFC de adequação da nova esteira contracts para produtos; comentar e criticar onde for necessário.

  
  

### Detalhes

  - **Boas-vindas e Retorno de Férias**: O encontro começou com saudações e boas-vindas para Henrique Luiz Sousa, que retornou de férias. Henrique Luiz Sousa mencionou que suas férias foram muito boas e relaxantes, incluindo viagens e tempo com as crianças ([00:00:00](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.tg1zs7geq8g0)). Eles visitaram Foz do Iguaçu, no Paraná, um local que Henrique Luiz Sousa descreveu como "muito legal" ([00:00:57](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.c9enccprkkeq)).
  - **Detalhamento da Viagem**: A conversa sobre as férias continuou com detalhes da viagem de Henrique Luiz Sousa a Foz do Iguaçu, incluindo o Marco das Três Fronteiras, onde é possível ver a fronteira com o Paraguai e a Argentina através dos rios Paraná e Iguaçu ([00:01:38](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.t2jstnse8tgh)). Eles também visitaram a Usina de Itaipu, o Dream Park, as Cataratas e o Parque das Aves, o que levou cinco dias de passeios ([00:02:36](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.sujsvdxu7d3b)). Henrique Luiz Sousa comentou que precisava de "férias das férias" devido à intensidade dos passeios ([00:00:57](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.c9enccprkkeq)) ([00:03:37](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.7io4woluca9o)).
  - **Atualização Pós-Férias e Uso de Ferramentas de IA**: Henrique Luiz Sousa está se atualizando sobre o trabalho e lendo os \*threads\* pendentes, esperando estar em dia até o final do dia. Natan Rodrigues De Oliveira sugeriu o uso de ferramentas de IA, como as do Slack, para resumir os \*threads\* e-mails, e eventos de agenda. Henrique Luiz Sousa confirmou que usou a ferramenta, mas esgotou sua cota diária do Cloud, que só se renovaria às 14h, e confirmou que a ferramenta é muito útil para resumir o Slack ([00:03:37](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.7io4woluca9o)).
  - **Melhoria nos Testes Integrados**: Natan Rodrigues De Oliveira introduziu o tópico das pequenas evoluções para melhorar os testes integrados, pois a esteira de testes está levando cerca de 27 minutos para rodar, o que onera o tempo da equipe. A equipe perdeu o acesso de administrador ao sistema, impedindo que os testes integrados fossem ignorados em casos simples ([00:04:53](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.1000vy8peylp)). Natan Rodrigues De Oliveira esclareceu que a perda de acesso foi devido a um erro deles ao definir o time como \*maintainer\* em vez de \*admin\* ([00:06:11](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.oxxt5y5k02vw)).
  - **Adequação do MFE para a Nova Esteira**: Maicon Barbosa Fiuza abordou o ajuste do MFE (Micro Frontend) para a nova esteira, um problema que surgiu na semana anterior durante os testes ([00:06:11](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.oxxt5y5k02vw)). O ajuste corrige um erro onde, ao carregar a página após um F5, as informações de assinatura eram trazidas por e-mail em vez de SMS. Maicon Barbosa Fiuza precisa de ajuda de Natan Rodrigues De Oliveira para finalizar os testes ainda naquela tarde ([00:07:06](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.nx8p8pg4x12i)).
  - **\*\*Adequação da Nova Esteira \*Contracts\* para Outros Produtos\*\***: Natan Rodrigues De Oliveira iniciou a discussão sobre a adequação da nova esteira \*contracts\* para outros produtos, tendo aberto um \*spike\* que pode levar a um novo épico. Eles criaram uma RFC (Request for Comments) para ser revisada e comentada pela equipe antes de iniciar a implementação das mudanças. O objetivo é adequar os \*contracts\* à nova esteira e às novas ADRs, garantindo que as telas fiquem 100% independentes para facilitar futuras alterações ([00:07:06](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.nx8p8pg4x12i)).
  - : Renata Dias Batista está trabalhando na junção de dois códigos e realizando testes manuais, com planos de realizar outros testes para faturar ([00:08:22](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.o8k7ssdhsw64)).
  - **\*\*Migração para \*CJ Widget\*\*\***: Natan Rodrigues De Oliveira informou que a equipe migrou o \*Esig\* para o \*CJ Widget\* e que as evoluções do \*front\* agora começarão a partir do \*CJ Widget\* em vez do MFE \*Contracts\* ([00:08:22](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.o8k7ssdhsw64)). Em resposta a Henrique Luiz Sousa, Natan Rodrigues De Oliveira explicou que o MFE antigo ainda precisará de manutenção, pois Auto Equity Nova Esteira e Consignado ainda o utilizam. As futuras evoluções, propostas na RFC, serão construídas a partir do \*CJ Widget\*, exigindo que os produtos que o utilizarem se adaptem à nova esteira e aos novos \*endpoints\* de \*contracts\* ([00:09:31](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.p7egls1i17lo)).
  - **\*\*Testes de Produção e \*Stage\*\*\***: Erika Miwa Takahama perguntou sobre o \*status\* dos testes da nova esteira em produção ou \*stage\*. Natan Rodrigues De Oliveira confirmou que um teste em produção foi realizado na sexta-feira e que, apesar de um erro sem contexto claro, eles esperam que o teste em produção ocorra hoje. A parte de \*stage\* ainda requer adaptações com LOA, mas a parte de \*contract\* está pronta ([00:10:43](https://docs.google.com/document/d/1-WEGhTmIZhmadksK4g7sbkPHK50majeaOorluR9e7NY/edit?ouid=108913238464406425154#heading=h.mrklp9p4e1t8)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=usKVy1udRdL66_zkRvjsDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 22 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natã? Belezita. Alô.  
**Natan Rodrigues De Oliveira:** Alô.  
**Maicon Barbosa Fiuza:** E aí, mãe? M tá de boas.  
**Natan Rodrigues De Oliveira:** Pera aí, mano. Alô.  
**Maicon Barbosa Fiuza:** Alô.  
**Natan Rodrigues De Oliveira:** E aí, meu amigo?  
**Maicon Barbosa Fiuza:** Bom,  
**Natan Rodrigues De Oliveira:** Bom,  
**Maicon Barbosa Fiuza:** mano. Bom,  
**Natan Rodrigues De Oliveira:** a casa tá 100%.  
**Maicon Barbosa Fiuza:** 100% forte, mas tá bem. Ó, o homem aí voltou.  
**Natan Rodrigues De Oliveira:** E pessoal,  
**Henrique Luiz Sousa:** Bom dia.  
**Natan Rodrigues De Oliveira:** bom dia.  
**Renata Dias Batista:** Bom dia,  
**Natan Rodrigues De Oliveira:** E Henrique, como foi de  
**Henrique Luiz Sousa:** Ah, foi bom demais.  
**Natan Rodrigues De Oliveira:** férias?  
**Renata Dias Batista:** gente.  
**Henrique Luiz Sousa:** B demais.  
**Maicon Barbosa Fiuza:** Bom,  
**Henrique Luiz Sousa:** Cansei bastante, viajei, baguncei com a criançada. Foi foi bem legal.  
**Natan Rodrigues De Oliveira:** Ah, isso é bom, cara. Isso é bom.  
   
 

### 00:00:57

   
**Henrique Luiz Sousa:** Eh, agora tô precisando de férias das férias.  
**Renata Dias Batista:** Essas são as  
**Henrique Luiz Sousa:** Ai,  
**Erika Miwa Takahama:** E aí, pessoal,  
**Natan Rodrigues De Oliveira:** E aí,  
**Erika Miwa Takahama:** bom dia.  
**Natan Rodrigues De Oliveira:** Erica?  
**Maicon Barbosa Fiuza:** bom dia,  
**Renata Dias Batista:** melhores.  
**Henrique Luiz Sousa:** bom dia.  
**Erika Miwa Takahama:** Bem-vinda de volta,  
**Maicon Barbosa Fiuza:** Ja.  
**Erika Miwa Takahama:** Henrique.  
**Henrique Luiz Sousa:** Obrigado.  
**Natan Rodrigues De Oliveira:** B  
**Erika Miwa Takahama:** Como foi as férias?  
**Henrique Luiz Sousa:** Ah, foi, foi bom, foi tranquilo.  
**Erika Miwa Takahama:** Delícia. Você viajou?  
**Henrique Luiz Sousa:** Descansei bastante.  
**Erika Miwa Takahama:** Acho que você tinha viajado, né?  
**Henrique Luiz Sousa:** Eu viajei, fui lá para Foz do  
**Erika Miwa Takahama:** Delícia.  
**Henrique Luiz Sousa:** Iguaçu.  
**Natan Rodrigues De Oliveira:** legal.  
**Erika Miwa Takahama:** Nossa,  
**Natan Rodrigues De Oliveira:** Sempre quis ir também.  
**Erika Miwa Takahama:** também tava tava quente.  
**Henrique Luiz Sousa:** É muito legal.  
**Erika Miwa Takahama:** Eu nem sei que, né?  
**Henrique Luiz Sousa:** Tava, tava sim.  
**Erika Miwa Takahama:** Ok.  
**Natan Rodrigues De Oliveira:** Eu  
**Henrique Luiz Sousa:** Aham.  
   
 

### 00:01:38

   
**Henrique Luiz Sousa:** Tava quente. Peguei alguns dias de chuva lá, mas foi foi top,  
**Natan Rodrigues De Oliveira:** nunca fui pro Sul. Nunca. Nunca. É Paraná,  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** Santa Catarina e Rio Grande do Sul. Nunca foi.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** A Fica Fica no Paraná ou Santa Catarina?  
**Henrique Luiz Sousa:** Paraná.  
**Natan Rodrigues De Oliveira:** Paraná,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** tá na fronteira ali com Paraguai e  
**Natan Rodrigues De Oliveira:** Hum.  
**Henrique Luiz Sousa:** Argentina.  
**Erika Miwa Takahama:** Você chegou aí naquela rua que é o encontro, você, tipo, um lado da rua é Brasil, outro lado é sei lá país que era.  
**Henrique Luiz Sousa:** Uhum. É o o Marco das Três Fronteiras.  
**Erika Miwa Takahama:** Eh,  
**Henrique Luiz Sousa:** Foi Foi sim.  
**Erika Miwa Takahama:** aí sim, eu vi um vídeo de lá, é muito legal.  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** as placas muda as dire as direções da rua a placa da rua em si muda também.  
**Henrique Luiz Sousa:** é, é bem legal mesmo. Você, ele tem um, um, como se fosse um mirantezinho assim, um, um deck ali que você olha pro, pros rios, né?  
   
 

### 00:02:36

   
**Henrique Luiz Sousa:** Então, você vê o rio eh você tá aqui, né? Você vê o rio Paraná passando aqui. Aí do lado de cá é Paraguai e o rio Iguaçu passando aqui. E do lado de do outro lado, Argentina. É bem bem legal.  
**Maicon Barbosa Fiuza:** Ja.  
**Henrique Luiz Sousa:** Vale vale bastante a pena. Só tem que preparar o bolso que tem bastante atração, bastante coisa para fazer por lá.  
**Natan Rodrigues De Oliveira:** Ah, isso é massa. Isso é  
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** massa.  
**Henrique Luiz Sousa:** é bem legal. Eu fui na fazer o passeio também na usina de taipu, né? Conhecer lá na geração de energia.  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** Tem parque da Dream Dream alguma coisa. Acho que é Dream Park mesmo. Tem várias atrações também, são muito legais. Tem a as cataratas, né? Tem o Parque das Aves também que é muito bacana. Foram cinco dias de passeio. Todos os dias conhecendo uma coisa nova lá. Bem legal. Recomendo muito.  
   
 

### 00:03:37

   
**Erika Miwa Takahama:** Agora você precisa de férias das férias.  
**Henrique Luiz Sousa:** Exatamente.  
**Erika Miwa Takahama:** Yes.  
**Henrique Luiz Sousa:** Tava falando isso. Cansei bastante a cabeça do trabalho, mas agora tô cansado ainda da  
**Natan Rodrigues De Oliveira:** อ  
**Henrique Luiz Sousa:** viagem. Estamos tentando ler tudo que aconteceu aí nessa nesses últimos dias aí. ficar por dentro de novo. Eu tem bastante trad para ler  
**Natan Rodrigues De Oliveira:** Ah,  
**Henrique Luiz Sousa:** ainda,  
**Natan Rodrigues De Oliveira:** aposto que sim.  
**Henrique Luiz Sousa:** mas acho que até o final do dia eu já tô tô em dia aí com a com as novidades.  
**Natan Rodrigues De Oliveira:** Use a buuse das Yas aí, né, do Slack para reduzir, para resumir as trades.  
**Henrique Luiz Sousa:** Putz,  
**Natan Rodrigues De Oliveira:** Aí vai uma nota.  
**Henrique Luiz Sousa:** eu usei, eu eu eh eu acabei já estourando a minha cota do cloud. Eu peguei primeira coisa que eu fiz, falei: "Ah, eh, falei: "Ó, fiquei de férias de do dia do dia, acho que 12 a 22, 12 a 21. Preciso de um resumo de tudo que aconteceu no Slack, tudo que todos os e-mails, todos os eventos de agenda, e tudo mais." Ele preparou toda documento aqui.  
   
 

### 00:04:53

   
**Henrique Luiz Sousa:** Aí fui executar mais uma, fazer uma pergunta para ele agora. falar, você já estourou seu sua cota do dia,  
**Natan Rodrigues De Oliveira:** Nossa\!  
**Henrique Luiz Sousa:** eh, renova às 14 da tarde. Então, tô sem cláud pros outros aí, Geminis, GPT e companhia, mas é, ajuda muito, cara. Nossa, o resumo do Slack também, às vezes tinha tradir aí, tá? Traz todos os detalhes do que desenrolou, do que rolou.  
**Natan Rodrigues De Oliveira:** Verdade. Acho que o Gu não vai conseguir participar, né? Mandou ali. Agora vou compartilhar aqui  
**Henrique Luiz Sousa:** Або  
**Natan Rodrigues De Oliveira:** então aqui a aba. Bom, beleza, gente. Vamos lá. Eh, esse cara aqui eu coloquei em pequenas evoluções pra gente melhorar os testes integrados, porque a nossa esteira ali tá demorando uns 27 minutos quase para rodar os testes integrados. Isso onera bastante nosso tempo, né? Principalmente agora que o time ficou sem acesso ao admin e aí a gente não consegue dar bypass ali nos testes integrados quando é uma coisa simples, né?  
   
 

### 00:06:11

   
**Natan Rodrigues De Oliveira:** Eh, aí eu tô lidando com isso agora, tá? Como quest.  
**Henrique Luiz Sousa:** Hum. Teve alguma mudança para perder esse  
**Natan Rodrigues De Oliveira:** Foi culpa minha, na verdade.  
**Henrique Luiz Sousa:** acesso?  
**Natan Rodrigues De Oliveira:** Eu fui, eu fui colocar o nosso time, né? E aí eu tirei todo mundo que não era do nosso time, só que eu coloquei o nosso time como um maintainer e não como admin.  
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** Aí a gente acabou perdendo. Mas eu vou pedir pro Renato colocar o time inteiro como admin ali. Ele ele tem um admin.  
**Henrique Luiz Sousa:** Boa. Uhum.  
**Natan Rodrigues De Oliveira:** My bad.  
**Henrique Luiz Sousa:** Mas de qualquer forma é importantíssimo a gente revisar assim o nosso pipeline e deixar ele mais rápido e e  
**Natan Rodrigues De Oliveira:** Não, beleza,  
**Henrique Luiz Sousa:** eficiente.  
**Natan Rodrigues De Oliveira:** com certeza. Eh, mas esse cara tô fazendo como side quest aqui, tá? Tá, tá bem paralelo aqui. Eh, adequação do MFE paraa nova esteira. Michael tem um com você.  
**Maicon Barbosa Fiuza:** Boa. Esse caso surgiu semana passada ali durante os testes da Nova Esteira.  
   
 

### 00:07:06

   
**Maicon Barbosa Fiuza:** A gente fez alguns ajustes ali para informação de assinatura quando é por SMS, só que quando tava dando F5 nesta página tava trazendo as informações por e-mail ainda. Aí eu fiz esse reajuste desse cara. Eu tô apanhando um pouquinho para testar ali. Vou dar uma chamada no Nathan. esqueci de te chamar hoje cedo. Aí vou te chamar agora à tarde. Aí, matando isso, já tá pronto.  
**Natan Rodrigues De Oliveira:** Beleza. A gente testa isso sim. Eh, beleza. Próximo épico aqui, adequação nova esteira contracts para outros produtos. Esse cara aqui, eu abri um spike nesse épico aqui, mas talvez essa spike gere um novo épico, né, até pra gente poder fechar esse cara. Mas eu coloquei ali no prodtec nosso uma RFC para todo mundo ler ali e comentar para ver se tá tudo certinho, tá? E aí, fechando essa RFC, a gente começa a implementar, tá? as mudanças ali, principalmente do do back do front também, pra gente poder adequar que o contar a nova esteira, também as novas ADRs que o Aurélio comentou e deixar as telas 100% independentes ali, né, para caso no futuro a nossa tela de revisão vá para Offer ou fica aqui pra gente fazer outras alterações,  
   
 

### 00:08:22

   
**Natan Rodrigues De Oliveira:** vai ficar muito mais fácil e também vai ficar mais fácil pra gente adicionar a tela, a a experiência de assinador em tela também, beleza? Então, se puderem dar uma revisão, por favor, um comentário ali, ler certinho, criticar onde precisa ser criticado. Beleza? É isso, gente. Eh, implementar frame. Click sign  
**Renata Dias Batista:** Eh, eu continuo fazendo a junção dos dois códigos ali.  
**Natan Rodrigues De Oliveira:** rechou.  
**Renata Dias Batista:** Eh, tô testando já eh, manualmente. tem alguns outros testes também para poder eh faturar, mas tô finalizando essa parte aqui ainda.  
**Natan Rodrigues De Oliveira:** Eh, criação das telas de assinatura e Ah, isso aqui é a tela, né? O front. Vai ser depois esse cara aqui. Eu coloquei para Dani. A gente já migrou o Esis pro CJ Widget. E aí a gente pode começar as as evoluções de fronte a partir do CJ Widget e não mais do MFE contracts, tá? MFE componente. Beleza? Então já coloquei para Dani aqui.  
   
 

### 00:09:31

   
**Natan Rodrigues De Oliveira:** Henrique mandaí.  
**Henrique Luiz Sousa:** Você comentou que migrou eh migrou o MFA que nós tínhamos já todo de contrato para  
**Natan Rodrigues De Oliveira:** Tudo de contrato para lá,  
**Henrique Luiz Sousa:** lá.  
**Natan Rodrigues De Oliveira:** as telas estão se comportando do jeito como é esperado, né?  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** Aí as evoluções a gente pode começar a partir do CJ  
**Henrique Luiz Sousa:** É. Tá.  
**Natan Rodrigues De Oliveira:** widget.  
**Henrique Luiz Sousa:** E aí o MFE antigo a gente vai remover o que como que vai ficar?  
**Natan Rodrigues De Oliveira:** Não, agora que tem auto equity nova esteira e consignado usando esse  
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** MFE, eh, a gente ainda vai ter que dar manutenção pelo menos, tá? Para para fazer com que eles fiquem usando, né? Mas aí e esse esse novo ID da ideia, ô Henrique, é a gente já evoluir a partir dele, né? Então, todas as mudanças que a gente tá propondo lá naquela RFC que eu mandei para vocês, a gente já constrói a partir daqui. E aí assim, pros produtos usarem esse widget, eles vão ter que se adaptar à nova esteira, né, de cor components, mas também aos novos end points aqui de contracts, tá?  
   
 

### 00:10:43

   
**Natan Rodrigues De Oliveira:** O legado permanece. Isso aí.  
**Erika Miwa Takahama:** tá rolando já em produção ou tá em stage?  
**Maicon Barbosa Fiuza:** O nome do teste hoje tá nova sten produção stagem. Aí eu acho que hoje vai em PR,  
**Erika Miwa Takahama:** Tá.  
**Maicon Barbosa Fiuza:** mas eu lembro que o último foi em  
**Erika Miwa Takahama:** Eh, o Ah,  
**Maicon Barbosa Fiuza:** Stagem.  
**Natan Rodrigues De Oliveira:** Manda  
**Erika Miwa Takahama:** é, é porque eu tava numa reunião que a galera tava falando sobre testar paraa família,  
**Natan Rodrigues De Oliveira:** Ро.  
**Erika Miwa Takahama:** né? Os soltar pra família e amigos assim próximos. Eh, e aí eu não sabia em que pack tava isso, mas acho que ainda não estamos dentro do próximo disso.  
**Natan Rodrigues De Oliveira:** Não, o perdão.  
**Erika Miwa Takahama:** Tudo bem.  
**Natan Rodrigues De Oliveira:** Ô, Érica, você ia comentar, você ia finalizar.  
**Erika Miwa Takahama:** Não era isso mesmo? M.  
**Natan Rodrigues De Oliveira:** Ah, tá. Não, o que eu ia comentar é que eu sexta-feira a gente já fez um teste em produção com o pessoal, tá? Tava dando algum erro que eu não peguei contexto direito, mas eu entendo que hoje já seria produção também, tá? Aí em stage acho que só falta uma parte ali com LOA, porque a gente ainda precisa adaptar algumas coisinhas ali. A gente enquanto acreditas, né? Mas a parte de contract já tá tudo certinho, mas eu entendo que em produção vai rolar, tá? Eu vou vou adicionar vocês aqui. Eh, Érica, Henrique, Renata Salvar. Beleza, eu mandei ver aí se chegou, pessoal, por favor.  
**Erika Miwa Takahama:** Aqui chegou. Yeah.  
**Natan Rodrigues De Oliveira:** Beleza. É isso, gente. Algum comentário extra fora bord? Deixa eu bom dia para vocês.  
**Henrique Luiz Sousa:** sem comentários. Valeu, gente.  
**Natan Rodrigues De Oliveira:** Achei para cá.  
**Renata Dias Batista:** Olha mais.  
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** Valeu,  
**Erika Miwa Takahama:** Valeu,  
**Maicon Barbosa Fiuza:** gente.  
**Erika Miwa Takahama:** pessoal. Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:14:15

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr