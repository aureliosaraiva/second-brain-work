# **ð Observações**  

 ago. 14, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MTRUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?usp=drive_web&tab=t.m8nxj9366q75) 

  
  

### **Resumo**

Refatoração de controladores, integração de sistemas e consolidação da estratégia de experiência do usuário móvel.  
  
**Atualização e integração técnica**  
Refatorações reduzem linhas e melhoram latência. Módulos móveis avançam com a aquisição de novas chaves de Interface de Programação de Aplicações.  
  
**Otimização de interfaces digitais**  
Melhorias visuais e botões de atalho agilizam a navegação. O Reconhecimento Óptico de Caracteres processa dados em paralelo permitindo tentativas de reenvio.  
  
**Estratégia de captura móvel**  
O foco do desenvolvimento permanece na experiência móvel, sendo esta a decisão estratégica para o projeto. O Reconhecimento Óptico de Caracteres opera com tempo limite padrão.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Ajustar Controller: Simplificar o controller de latência, incorporar testes de CAF e solicitar um novo review após as alterações.
  - \[Gustavo Akira Uekita\] Reunir com Único: Participar de uma reunião com o pessoal da Único para obter as chaves de API necessárias para a implementação da câmera no novo SDK.
  - \[Gustavo Akira Uekita\] Solicitar Telas SDK: Solicitar ao time da Único imagens das telas do SDK nativo para enviar ao time de design.
  - \[Luiz Morais\] Finalizar Revisão: Finalizar a última revisão do protótipo, corrigir bugs visuais e liberar para produção após validação.
  - \[Luiz Morais\] Validar Dispositivos: Realizar um acompanhamento para validar a captura de documentos em outros dispositivos após o término das tarefas atuais.
  - \[Erika Miwa Takahama\] Alinhar Orquestração: Conversar com o time de orquestração para definir a melhor estratégia de refluxo em casos de pendência na esteira.

  
  

### **Detalhes**

  - **Atualizações do Projeto - Refatoração do Controller**: Thiago Lobo da Silva está removendo a parte do controller do código para reduzir o número de linhas e melhorar o controle de latência, com Gustavo Akira Uekita mencionando que o trabalho de benchmark apresentado por Henrique Luiz Sousa foi útil. Thiago Lobo da Silva planeja finalizar essas alterações e submeter o código para uma nova revisão, além de preparar outros blocos de código para integração ([00:00:00](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.jqomdah25d2e)) ([00:08:49](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.g5r7fh8lm97c)).
  - **Contexto Pessoal e Condições Climáticas**: A equipe discutiu as previsões de calor intenso devido ao fenômeno El Niño e os impactos esperados na temperatura para a semana seguinte ([00:03:06](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.eeh85b9wp9tn)) ([00:05:54](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.7cgqbaonyebi)). Os participantes compartilharam preocupações sobre a necessidade de ar condicionado, as limitações estruturais de suas residências e o alto custo de equipamentos, como os modelos LG Dual Inverter ([00:04:08](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.jo6zjfmcfkws)).
  - **Integração com a Único e Política de Documentoscopia**: Gustavo Akira Uekita está trabalhando nos módulos mobile e preparando uma reunião com a equipe da Único para obter novas chaves de API, necessárias para testar o novo SDK e a câmera. Simultaneamente, o time está avançando na política de documentoscopia, com a equipe de fraude e motores coordenando os próximos passos com a TU, enquanto Gustavo Akira Uekita solicitará capturas de tela do SDK nativo para auxiliar o time de design ([00:10:01](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.a94ig0vu4ppt)).
  - **Atualizações de PRs e Melhorias na Interface**: Luiz Morais relatou a conclusão de diversos Pull Requests, incluindo ajustes na interface da jornada do cliente e a correção de um problema com um campo de seleção ([00:11:28](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.akdxrvhr78of)). Luiz Morais também criou botões de atalho no editor para agilizar a navegação para o backoffice e facilitar os testes de biometria e documentação, e está finalizando correções visuais em miniaturas e textos antes de enviar para produção ([00:13:08](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.fogx3v777dqu)).
  - **Discussão sobre Captura de Documentos em Desktop**: Luiz Morais sugeriu reavaliar o uso de captura de documentos em desktop, notando que a versão 7.0 apresenta uma experiência mais fluida e rápida, comparável ao mobile ([00:14:36](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.12cb1ldsnxxy)) ([00:17:11](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.pclkwz4ovvjd)). Gustavo Akira Uekita e Erika Miwa Takahama esclareceram que a restrição anterior não era devido à qualidade da câmera, mas à experiência do usuário, e concordaram em manter o foco total no mobile, deixando melhorias para desktop como uma possibilidade futura ([00:15:59](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.m5wpk5s1s8ka)).
  - **Implementação de OCR para Documentos Não Estruturados**: Erika Miwa Takahama consultou sobre a implementação do OCR, questionando se o resultado seria síncrono ou assíncrono. Thiago Lobo da Silva explicou que o processo roda em paralelo e permite tentativas de reenvio, o que Erika Miwa Takahama avaliou como uma oportunidade para mitigar erros comuns, como o envio de extratos bancários em campos destinados a comprovantes de residência ([00:18:33](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.ierwwvx5h6ld)).
  - **Latência do OCR e Estratégia de Timeout**: Henrique Luiz Sousa destacou que o tempo médio de resposta do OCR está entre 20 e 27 segundos, o que levou a equipe a definir uma estratégia de timeout de aproximadamente 40 segundos para gerenciar a espera. Gustavo Akira Uekita afirmou que este limite é adequado para cobrir a maioria dos casos sem estender excessivamente o tempo de espera do usuário ([00:20:45](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.hgpz1tq1izkr)).
  - **Experiência do Usuário e Orquestração de Fluxo**: Erika Miwa Takahama sugeriu que, para melhorar a experiência, o usuário deveria poder avançar em outras etapas do fluxo enquanto o OCR é processado em segundo plano, recebendo notificações posteriores em caso de pendências ([00:22:32](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.2k3sdxba9mv6)). A equipe discutiu que essa estratégia requer coordenação com o time de orquestração (Laps) para gerenciar estados e possíveis retornos ao fluxo se houver falha na documentação ([00:23:35](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.23szm4q5bw8z)) ([00:26:10](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.hzi9hhgyv9z1)).
  - **Curiosidade Operacional - Registro de Erros 404**: Gustavo Akira Uekita compartilhou uma observação sobre um volume atípico de 85.590 erros 404 registrados no dia anterior, causados por um script executado pela equipe de componentes durante três horas ([00:29:20](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.iqfsqn8gy9x)). A equipe observou que atualmente não possuem um monitor específico para rastrear erros 404 e reconheceu que, em alguns contextos, tais ocorrências podem ser esperadas ([00:30:32](https://docs.google.com/document/d/1AB3xPmOXI6gJexsfq5GQ2tQY_6zgF-TvPmnYh-oBwRM/edit?ouid=108913238464406425154#heading=h.21e88xwnqynr)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SsQ7tx4kxiNVmRViHP7LDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 14, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:00**

  

**Gustavo Akira Uekita:** M.

**Thiago Lobo da Silva:** E aí? Bom dia.

**Gustavo Akira Uekita:** Bom dia.

**Thiago Lobo da Silva:** Bom dia. Tchau.

**Gustavo Akira Uekita:** Tchau.

**Thiago Lobo da Silva:** Beleza. Beleza.

**Gustavo Akira Uekita:** Beleza. Seestou. Graças a Deus.

**Thiago Lobo da Silva:** Seestou

**Gustavo Akira Uekita:** Só tem uma reunião com o pessoal da Único para tá aqui cofre no projeto, mas se

**Thiago Lobo da Silva:** que é bom. Isso que é bom demais.

**Gustavo Akira Uekita:** bom

**Thiago Lobo da Silva:** Eu tô tirando lá a parte do

**Gustavo Akira Uekita:** demais.

**Thiago Lobo da Silva:** controller.

**Gustavo Akira Uekita:** Sem problemas. Quando, quando você tirar, já me avisa que eu dou review de novo. Faço review de

**Thiago Lobo da Silva:** Fechou.

**Gustavo Akira Uekita:** novo.

**Thiago Lobo da Silva:** Diminuir um pouco essas linha de código

**Gustavo Akira Uekita:** É que senão a gente vai ter um interno controller muito específico,

**Thiago Lobo da Silva:** aqui.

**Gustavo Akira Uekita:** né, que é e também o já fez um trabalho de benchmark bem legal.

**Thiago Lobo da Silva:** Show de bola.

  
  

### **00:02:14**

  

**Thiago Lobo da Silva:** Não tinha lembrado. Mandou bem.

**Gustavo Akira Uekita:** Não tem problema, certo? Tem tem coisa que a gente não lembra mesmo. Faz parte.

**Erika Miwa Takahama:** Bom dia.

**Gustavo Akira Uekita:** A bom de

**Thiago Lobo da Silva:** Bom

**Gustavo Akira Uekita:** Érica

**Erika Miwa Takahama:** Tudo bom com vocês?

**Thiago Lobo da Silva:** dia.

**Erika Miwa Takahama:** Vocês estão estou nublado

**Gustavo Akira Uekita:** estou. É,

**Erika Miwa Takahama:** ainda.

**Gustavo Akira Uekita:** podia estar um camininha melhor, mas né? Não tá chovendo. Tá bom.

**Erika Miwa Takahama:** Previsão era de chuva,

**Thiago Lobo da Silva:** Ja.

**Erika Miwa Takahama:** hein? Deixa eu ver se mudou.

**Gustavo Akira Uekita:** Se ainda não tá chovendo, tá?

**Erika Miwa Takahama:** Ih, mudou para amanhã só.

**Gustavo Akira Uekita:** Melhor que nada.

**Erika Miwa Takahama:** Eu hoje amanhã.

**Gustavo Akira Uekita:** Tomara que fique adiando assim

**Erika Miwa Takahama:** Não,

**Gustavo Akira Uekita:** até.

**Erika Miwa Takahama:** depois vai vir um solzão. 31º.

**Gustavo Akira Uekita:** Nossa senhora,

  
  

### **00:03:06**

  

**Erika Miwa Takahama:** É louco.

**Gustavo Akira Uekita:** que dia bom.

**Erika Miwa Takahama:** Ai, já tô com saudade do frio.

**Gustavo Akira Uekita:** Eu acho que nem fui direito.

**Erika Miwa Takahama:** Nem foi embora.

**Gustavo Akira Uekita:** Bom dia,

**Erika Miwa Takahama:** Bom

**Gustavo Akira Uekita:** ô.

**Erika Miwa Takahama:** dia.

**Luiz Morais:** fazendo

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** não,

**Erika Miwa Takahama:** Hoje não. Semana que vem talvez.

**Gustavo Akira Uekita:** tudo vai depender se o pessoal da previsão do tempo acertou.

**Erika Miwa Takahama:** É, o ninho tá chegando, gente. Vai ser um

**Gustavo Akira Uekita:** É verdade.

**Erika Miwa Takahama:** inferno.

**Gustavo Akira Uekita:** É onin tá chegando. E isso

**Thiago Lobo da Silva:** Esse aninho vai trazer calor, né?

**Erika Miwa Takahama:** Seca, chuva no sul.

**Gustavo Akira Uekita:** se o a chuva no sul vai ser bem

**Erika Miwa Takahama:** Nossa,

**Thiago Lobo da Silva:** Meu

**Erika Miwa Takahama:** um negócio louco.

**Thiago Lobo da Silva:** Deus\!

**Gustavo Akira Uekita:** forte e aqui vai ser uma que vai ser um calor até que forte também. Eh, oío, pelas previsões dos institutos de pesquisa, vai ser um anío muito forte, tipo papo de um dos mais fortes da

  
  

### **00:04:08**

  

**Thiago Lobo da Silva:** Nossa, vou para se pegar no ar

**Gustavo Akira Uekita:** história.

**Luiz Morais:** Cada cada vez é mais

**Erika Miwa Takahama:** Cara,

**Thiago Lobo da Silva:** condicionado.

**Erika Miwa Takahama:** é, é f\*\*\*

**Luiz Morais:** forte.

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** que o ar condicionado vai virar tipo essencial assim, né? básico paraver assim vai ser f\*\*\*.

**Thiago Lobo da Silva:** É,

**Erika Miwa Takahama:** E o meu prédio não aceita ar

**Thiago Lobo da Silva:** e o meu é o meu,

**Erika Miwa Takahama:** condicionado.

**Thiago Lobo da Silva:** o meu dá para fazer, mas é uma gambiarra que tira muito espaço da lavanderia.

**Erika Miwa Takahama:** f\*\*\* esse também. É,

**Gustavo Akira Uekita:** É

**Erika Miwa Takahama:** acho que eu só conseguiria se eu colocasse aquele de janela assim que saiu tudo na janela.

**Gustavo Akira Uekita:** aqueles portátilos.

**Erika Miwa Takahama:** Eh, nossa,

**Thiago Lobo da Silva:** É,

**Erika Miwa Takahama:** vai

**Thiago Lobo da Silva:** dizem que tem uns que, nossa, mas eu achei muito caro.

**Erika Miwa Takahama:** concurso

**Thiago Lobo da Silva:** Teve uma vez que eu fui, tem um DLG que dizem que é o melhor, mas tipo quase R$ 5.000, sabe?

  
  

### **00:04:51**

  

**Erika Miwa Takahama:** DLG.

**Thiago Lobo da Silva:** Eu achei achei meio absurdo assim.

**Gustavo Akira Uekita:** Hum. É, tem uns que é caríssimo.

**Erika Miwa Takahama:** Deixa eu ver.

**Gustavo Akira Uekita:** Aí,

**Erika Miwa Takahama:** Dual inverter.

**Thiago Lobo da Silva:** Isso, esse converter aí, inverter, sei lá.

**Gustavo Akira Uekita:** Henrique.

**Thiago Lobo da Silva:** Mas o DLG portátil dizem que é o dos melhores portáteis aí.

**Erika Miwa Takahama:** 5.000.

**Thiago Lobo da Silva:** Na época que eu vi o vídeo tava assim até que até que tá,

**Erika Miwa Takahama:** É, tá ainda. Tá.

**Thiago Lobo da Silva:** né?

**Erika Miwa Takahama:** Caramba,

**Luiz Morais:** Aí Elomas inventar o arco adicional de baixo custo.

**Erika Miwa Takahama:** você carin o

**Thiago Lobo da Silva:** Não, o negócio é fazer gelo e colocar

**Erika Miwa Takahama:** Starlink do ar condicionado. M. Yeah.

**Luiz Morais:** Гос

**Gustavo Akira Uekita:** Nossa, é bom de git.

**Henrique Luiz Sousa:** E aí, gente? Bom dia,

**Gustavo Akira Uekita:** Gente, tá falando que vai ser calor semana que vem, provavelmente,

**Henrique Luiz Sousa:** pô. Que bom, hein? Tô cansado de frio,

  
  

### **00:05:54**

  

**Gustavo Akira Uekita:** porque Mas assim,

**Henrique Luiz Sousa:** pelo amor de Deus.

**Gustavo Akira Uekita:** vai ser vai ser um calor até que grande, hein? Vai ser uns 30. Graus para tá a previsão por causa do Ninho,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** um forte que vai vir. Chuva no sul aqui, calor. Tem p Nordeste, eu não lembro.

**Luiz Morais:** No nordeste é calor em cima de calor.

**Erika Miwa Takahama:** seca. Yeah.

**Luiz Morais:** Calor no calor. Então é mesmo que chovendo

**Gustavo Akira Uekita:** É, é, é, é, é tipo verão de o ano inteiro,

**Luiz Morais:** molhado.

**Gustavo Akira Uekita:** então não tem problema aquela hora.

**Henrique Luiz Sousa:** é calor no calor, calor no frio, calor todo, todo momento.

**Luiz Morais:** Eu tenho um sítio lá e eu criei uns gadão. Rapaz, você vende esses gados vão morrer de calor, rapaz. Calor no calor não faz não, rapaz.

**Gustavo Akira Uekita:** Calor,

**Luiz Morais:** A gente tá acostumado.

**Gustavo Akira Uekita:** calor.

**Erika Miwa Takahama:** Mas você tem ar condicionado,

**Luiz Morais:** Agora aumenta um pouco.

  
  

### **00:06:44**

  

**Luiz Morais:** Não,

**Erika Miwa Takahama:** Luiz?

**Luiz Morais:** eu não, eu falei gadulo, ele sofre um pouco calor, mas lá eles já já estão acostumados já.

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** Ah, porque sei lá, acho que vai ficar mais forte ainda o calor, vai ficar seco, né?

**Luiz Morais:** Vai,

**Erika Miwa Takahama:** Norte como um todo, né?

**Luiz Morais:** mas vai ficar se agora no Nordeste tem o tempo tá mudando.

**Erika Miwa Takahama:** Tá.

**Luiz Morais:** No nordeste era muita seca antigamente e agora quando faz e às vezes fica faz a chover aqui. O último euninho mesmo e ficou verdinho, lugares que era mais ressecado e aí eu não entendo.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** Ele parece que inverteu um pouco a o clima. Vamos esperar esse, né?

**Thiago Lobo da Silva:** Ne.

**Luiz Morais:** Ele às vezes inverte, vai depender da época que ele passa,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** porque o o calor também ele porque a chuva é formada quando a massa de ar quente encontra pra frente fria, né? E aí é depende da região que tem alguma massa de ar que venha do do litoral, por exemplo, lá no Ceará tem muito litoral e Bahia também muito litoral. E aí, muito calor, pegando essa massa, alguma, alguma coisa de vapor que tem,

  
  

### **00:07:52**

  

**Gustavo Akira Uekita:** alguma frente.

**Luiz Morais:** acaba produzindo um pouco mais de chuva. Então, pode ser isso.

**Gustavo Akira Uekita:** Só tomar cuidado para não gerar um sicone e um tornado nesse meio do

**Luiz Morais:** Não sei. É, mas nunca teve não. Mas assim,

**Gustavo Akira Uekita:** caminho.

**Luiz Morais:** eu tô eu tô ficando curioso porque tá invertendo o tempo, era mais seca para cá e agora sim, dificilmente tá tendo seca. Tem algumas regiões da Bahia que a Bahia é tamanho da França, né, que tem seca quase sempre,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** né,

**Thiago Lobo da Silva:** Não é verdade.

**Luiz Morais:** mas outras que não tinha, principalmente um pouco mais para lá, Pernambuco, Ceará, eu fui fazer uma viagem ano passado pros três estados de cá, 800 km, é massa. E verdinho, cara, o Ceará mesmo que sofria com muita seca, a cada c anos, que era, acho que era a época do Euuno, era muita seca, mas agora não. Na época que tem reunião lá, ficou o ano todo verdinho, era diferente lá aquelas catinga que ficava tudo palitos cinzentos, lembra? Passo o ano todo verdinho. O clima tá invertendo.

  
  

### **00:08:49**

  

**Luiz Morais:** Tô achando estranho.

**Thiago Lobo da Silva:** Tudo temado bom, né? Se for para

**Luiz Morais:** É, agora mesmo deu uma chuva lá que até correu.

**Thiago Lobo da Silva:** pensar,

**Luiz Morais:** água nos riachos, nos córregos. Essa época lá era para tá tudo seco já. Aqu elas folhas caem. Tá bem invertido o clima do natureza.

**Thiago Lobo da Silva:** doido.

**Luiz Morais:** Estranho. Bora para da

**Gustavo Akira Uekita:** Vai

**Thiago Lobo da Silva:** Bora lá.

**Luiz Morais:** eh conversar do outro agora.

**Thiago Lobo da Silva:** Boa. Tem uma encode review e aí o Akira deu um ponto muito importante lá. Tinha um controller para controlar os as tentativas, né?

**Luiz Morais:** Thaagão.

**Thiago Lobo da Silva:** Tem uma controle de latência, mas acho que era eh Overmir, né? O Henrique trouxe o K me lembrou que ele trouxe uns testes já muito bons da CAF e certa CAF barra certa. Então eu vou fazer esse esse ajuste, é basicamente simplificar um pouco mais e aí eu peço de novo o review de vocês. Tem outro stack de indo também já, mas aí eu vou esperar fazer essas alterações para poder abrir o PR, fica mais fácil.

  
  

### **00:10:01**

  

**Thiago Lobo da Silva:** E aí quando tiver pronto também o save catter ali,

**Henrique Luiz Sousa:** Что?

**Thiago Lobo da Silva:** mas o estado de processing novo, eu mando para vocês, mas sem impedimentos. Eh, tudo indo conforme planejado. E se der tudo certo, já boto essas duas para review e pego a terceira hoje.

**Gustavo Akira Uekita:** Boa. Eh, ontem eu passei para Doni a questão de do mobile shart modos também a questão de presente lives. Eu já tô tô já tô fazendo a parte do nativo, né, da BR Nativa. Não dá para implementar tudo agora por causa que eu ainda preciso das kiss, da Único. Então hoje eu vou ter uma reunião com eles daqui a alguns minutos para falar sobre essa aqui nova que a gente precisa para ligar a câmera, etc. Para testar o novo SDC. A partir disso eu consigo já, mas eu já tô fazendo algumas outras coisas que já dá para adiantar. E por fim também teve a questão do da política, né, de documentoscopia da certa, que a gente conseguiu avançar até fazer o ch, até falar com o time de motores. Time de fraude e motores agora tá tocando em relação a isso, né?

  
  

### **00:11:28**

  

**Gustavo Akira Uekita:** Eles vão abrir o chamado paraa TU e a partir disso a gente vai ter que esperar a TU fazer as modificações pra gente seguir com os testes em relação a um novo fornecedor de documentoscopia, mas sem pedimentos além do além da questão da Único. Também vou pedir paraa Único se eles têm prints das telas do SDK nativo pra gente mandar pro time de designca. Então eu já vou pedir essas telas já na reunião. Se não, se tiverem eu já repasso. Da minha parte seria isso.

**Luiz Morais:** Boa. Pronto. Na minha parte, deixa eu fazer um resumo aqui. Depois eu pontuo algunos. Acabei mandando vários PRs ontem. Eh, acabou gastando mais tempo porque a interface da CPA tem mais interface, desculpe, a superfície de integração é maior e também teve algumas coisas que o a pipe do customer Johnny eh tava implicando lá como select. Eu tive que fazer turbo shoot e depois trocar pro dropda, só uma questão de overpol lá depois o Mateus e tá obelet. Eh, mas isso acabou gerando necessidade de vários PRs, mas já consegui rodar todo end to end funcional de todos os clubos eh de física digital.

  
  

### **00:13:08**

  

**Luiz Morais:** Eh, entre alguns dos PRs eu coloquei tesques para ficar mais documentado como a questão de hospedar o o MD dos dois arquivos que são necessários. Eh, esse daqui foi outro que eu fiz lá pro agente do para desbloquear o agente do Aurélio. Então, já já mandei para trollar também, uma coisa rápida. Eh, e eu criei também esse esses botões no lápis de editor.

**Henrique Luiz Sousa:** Sì.

**Luiz Morais:** Foi uma coisa rápida também para deixar mais ágil os testes, pra gente clicar em botões para ir diretamente pro hub, pro backoffice. Quem não sabe ainda, o hub é uma tela que tem lá todos os steps, biometria, documentoscopia, gestoria. você pode ir diretamente pro para aquele step, você pode também depois que faz uma documentoscopia, por exemplo, você coloca ela como pendo para que você possa refazer sem precisar gerar novo link. E só que a navegação ainda tava um pouco manual, eu criei esse links para agilizar por uma questão rápida também. E estou fazendo uma última, já tô finalizando, uma última revisão contra o protótipo, porque tem alguns bugzinhos, por exemplo, o tamb da tela capturada, em vez de aparecer o TAM, tá aparecendo aquele texto alternativo. Algumas mágens estão um pouquinho diferente, mas fora isso nada demais.

  
  

### **00:14:36**

  

**Luiz Morais:** que até o meio da tarde eu já finalizo isso e já passo paraa produção. E aí antes de passar de passar pro teste de produção, se passar pro teste de produção, eu já te chamo para a gente fazer junto uma dar uma uma passar o olho para ver se você quer fazer mais alguma coisa. É isso da minha parte. Pera aí, só um comentário que eu perdi a tela. Só um comentário aqui. O a captura de documento físico eh por computador aqui tá muito boa. Não sei se é porque minha câmera tá é 4K. Eh, para agilizar, eu até coloquei no simulador mob e tô testando no com a webcam aqui, o móble. E pode ser a minha câmera, mas pode ser também porque teve um bump de versão, tava na seis, a última vez foi testado, que a gente achou que era interessante não usar essa câmera de top e agora tá na versão 7.0. Então, depois que eu terminar aqui, a gente faz um followup para pra gente validar em outros devices para ver se já tá melhor,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** n faz sentido a gente já usar no desktop também.

**Gustavo Akira Uekita:** na verdade, o que que acontece quando a gente falou que não era para usar, nunca foi uma questão de captura de qualidade, tá?

  
  

### **00:15:59**

  

**Gustavo Akira Uekita:** sempre foi uma questão de experiência mesmo,

**Luiz Morais:** Угуm.

**Gustavo Akira Uekita:** tipo você ficar ajustando o documento na frente da sua webcam, normalmente não é uma não é uma coisa muito fácil, principalmente quando você tem questão de ah, cliente vai estar cinco com documento, é mais fácil capturar dentro do celular, etc. Já no celular já é uma experiência um pouco difícil, entre aspas, né? tem algumas dificuldades já pelo próprio computador de eu prefiro manter o upload, mas a gente pode rever sim, sem problemas. Só acho é só para eh só para falar que o motivo não é exatamente a

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** qualidade da câmera em si, só tem a questão também da experiência em si, da captura.

**Erika Miwa Takahama:** Não tinha entendido. Então, e é esse ponto que você trouxe,

**Luiz Morais:** Entendi.

**Erika Miwa Takahama:** Luiz? Porque o desktop tem um uma nova atualização tem uma qualidade melhor de imagem, por isso

**Luiz Morais:** Não, pior era não. Pior e também o a experiência de quadradop eh pela primeira vez que foi analisada tava não tava fluida, mas agora, cara, tá muito tranquilo, ó. pego o meu celular, faço assim, ó.

  
  

### **00:17:11**

  

**Luiz Morais:** Ele é muito rápido,

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** então a gente acho que vale a gente reavaliar,

**Erika Miwa Takahama:** Sì.

**Luiz Morais:** talvez seja a melhoria dessa versão 7.0. Depois terminar aqui, passar algum alguma poquezinha para vocês

**Gustavo Akira Uekita:** Para para mim é para mim isso podia ser colocado com até uma parte futura,

**Luiz Morais:** olharem.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** A gente pode reavaliar com mais calmo.

**Luiz Morais:** É follow up mesmo. Uhum.

**Gustavo Akira Uekita:** Eh, não precisa ser agora.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Primeiro pro momento a gente entrega CAF e tudo certinho.

**Luiz Morais:** não precisa não subir. Uhum.

**Gustavo Akira Uekita:** Depois a gente pensa em possíveis melhorias, adicionar funções,

**Erika Miwa Takahama:** Até porque, até porque a maioria

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Esse foi só comentando mesmo porque tava bem tranquilo.

**Erika Miwa Takahama:** dos

**Luiz Morais:** Eu só faço assim, ó. Ele tá bem rápido agora. Faço assim, ela já

**Erika Miwa Takahama:** Uhum. É,

**Luiz Morais:** foi celular,

**Erika Miwa Takahama:** mas até porque a nossa maioria dos nossos clientes vão por celular, não é por desktop,

  
  

### **00:17:51**

  

**Luiz Morais:** né?

**Erika Miwa Takahama:** né? É, então foco total no celular e aí depois a gente tem entende se é faz sentido.

**Luiz Morais:** Uhum. Perfeito. Perfeito.

**Henrique Luiz Sousa:** Eu acho que tá bem rápido porque sua câmera é 4K,

**Luiz Morais:** Esse é pode ser também,

**Gustavo Akira Uekita:** Tá,

**Henrique Luiz Sousa:** cara.

**Gustavo Akira Uekita:** tá esse ponto que eu

**Luiz Morais:** pode ser também. É por isso que não vale a gente gastar tempo agora.

**Gustavo Akira Uekita:** sofro.

**Luiz Morais:** Eu não tô me envolvendo com isso. Eu tô, eu falei,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** tô testando porque eu preciso testar o flux to

**Gustavo Akira Uekita:** Tá perfeito. Tá perfeito. É, exato.

**Luiz Morais:** ending.

**Gustavo Akira Uekita:** Tipo, é bom para gente manter eh no radar, né? Mas não necessariamente é alguma coisa para agora.

**Luiz Morais:** Isso. Mas tá sendo mais rápido do que no celular da mim.

**Gustavo Akira Uekita:** Mas 4K também fica fácil, né? Câmera 4K ajuda. A minha câmera do webcam.

**Luiz Morais:** É

  
  

### **00:18:33**

  

**Erika Miwa Takahama:** Imagina umzinho causeda Tása.

**Gustavo Akira Uekita:** Minha webcam aqui não consegue tirar nenhuma self minha,

**Luiz Morais:** uma meio HD.

**Gustavo Akira Uekita:** mas boa.

**Luiz Morais:** Вот.

**Gustavo Akira Uekita:** Mais algum

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** ponto?

**Erika Miwa Takahama:** eu tenho uma dúvida eh sobre a OCR, o OCR para documentos não estruturados. Eh, eu não acompanhei muito o Spike,

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** eu só queria tirar uma dúvida agora. Eh, o nosso o nosso o resultado vai ser sincre ou assíncrono?

**Gustavo Akira Uekita:** Ah, isso daí o Thiago pode explicar melhor, né, Thiago? É o Thiago que fez a fez o o PR, né, que ele tá fazendo a implementação e também fez o spack.

**Thiago Lobo da Silva:** Boa. Ele vai ser eh paralelo, mas ele pode vai se falhar, ele vai permitir a retentativa. Se demorar muito, ele passa e fica para depois.

**Erika Miwa Takahama:** Tá? Então, se eu tirei ali o eu fiz o upload do documento, assim que a gente já selecionar, a gente já vai começar a rodar o CR.

  
  

### **00:19:45**

  

**Thiago Lobo da Silva:** Isso em paralelo juntos.

**Erika Miwa Takahama:** Tá ótimo. Tá perfeito.

**Thiago Lobo da Silva:** tentativa

**Erika Miwa Takahama:** Perguntei porque eu tô fazendo um mapeamento de oportunidade a partir eh oportunidade de uma

**Thiago Lobo da Silva:** para

**Erika Miwa Takahama:** experiência, né, do nossos componentes eh a partir dos tickets,

**Gustavo Akira Uekita:** Угуm.

**Erika Miwa Takahama:** tickets, não, as tarefas que estão sendo penciadas e reprovados por formalização e crédito. E muitos dos problemas que estão surgindo,

**Thiago Lobo da Silva:** boa.

**Erika Miwa Takahama:** eu acho que a gente vai conseguir resolver com o CR, porque tem uma galera enviando, tipo,

**Thiago Lobo da Silva:** Legal.

**Erika Miwa Takahama:** extrato de bancário no lugar de residência, assim, sabe? Tipo, em vez de ser boleta mundando extrato.

**Thiago Lobo da Silva:** Угуm.

**Erika Miwa Takahama:** Tem umas questões de tipo,

**Henrique Luiz Sousa:** Так.

**Erika Miwa Takahama:** eh, não manda a quantidade suficiente de de eh olerite. Então, tem várias coisinhas assim que eu acho que a gente vai conseguir resolver com o CR. Então, animadíssima pra gente conseguir fazer esse essas essa entrega. E aí sendo simplelo assim, né, e rápido, a gente já conseguiria mitigar esses erros na própria experiência sem ter que levar isso paraa formalização e aí eles têm que ir lá penciar ou reprovar,

  
  

### **00:20:45**

  

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** É,

**Erika Miwa Takahama:** né?

**Henrique Luiz Sousa:** acho que tem um ponto,

**Thiago Lobo da Silva:** Sim.

**Henrique Luiz Sousa:** Érica, que demora bastante o retorno do da do ACR.

**Erika Miwa Takahama:** Ah, é.

**Henrique Luiz Sousa:** R.

**Thiago Lobo da Silva:** É,

**Henrique Luiz Sousa:** Eh,

**Thiago Lobo da Silva:** vai aumentar um pouco até

**Henrique Luiz Sousa:** a gente fez um teste,

**Luiz Morais:** Так.

**Henrique Luiz Sousa:** né,

**Thiago Lobo da Silva:** hoje.

**Henrique Luiz Sousa:** e tava na casa de 20 27 segundos o o tempo médio de resposta

**Gustavo Akira Uekita:** por isso que eu Por isso que o timeout nosso que a gente tá colocando agora é 40 e poucos.

**Thiago Lobo da Silva:** 40.

**Henrique Luiz Sousa:** deles.

**Thiago Lobo da Silva:** É.

**Gustavo Akira Uekita:** pra gente ter dar um yoiô paraa resposta e também eh pegar os piores

**Erika Miwa Takahama:** E

**Gustavo Akira Uekita:** casos sem ser os absurdos de 5

**Erika Miwa Takahama:** entendi.

**Gustavo Akira Uekita:** minutos.

**Henrique Luiz Sousa:** Mas aí a gente tem que pensar ainda em como fica a experiência, né? É OK o cliente ficar aguardando,

**Erika Miwa Takahama:** É.

**Gustavo Akira Uekita:** Ah,

**Henrique Luiz Sousa:** né, todo esse tempo na tela,

  
  

### **00:21:34**

  

**Gustavo Akira Uekita:** levando em levando em consideração experiências creditas,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** né? Ah, tempos de esperas normalmente no máximo, são um minuto. A gente tem, como por exemplo as telas espera de política, que são as últimas telas, né? Como a gente tem benefícios era 45 segundos, um minuto depois a gente teve melhorias que foi para 40 segundos, mas eu lembro que o aceitável máximo era 1 minuto. Tanto,

**Henrique Luiz Sousa:** Então,

**Erika Miwa Takahama:** Mhm.

**Gustavo Akira Uekita:** tanto, tanto

**Henrique Luiz Sousa:** mas na jornada isso é aceitável. OK. que é que não para um que pros componentes, né?

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** Mas será que para essa jornada aí?

**Erika Miwa Takahama:** É, então o meu ponto aqui é que, por exemplo, residência, quem tem preenchimento residência e renda ou até vistoria também junto, né? Um um cliente horroroso, né? Tem que fazer os três, mas assim, eh,

**Thiago Lobo da Silva:** Угу.

**Erika Miwa Takahama:** ele já poderia avançar para ir adiantando outras coisas e depois ele receberia o resultado depois, avisando que alguma coisa deu errado, né?

  
  

### **00:22:32**

  

**Erika Miwa Takahama:** Se deu alguma coisa errada. Eh, eu acho que pensando na experiência do cliente, é mais fácil ele talvez seja ideal ele ir avançando e aí a gente só avisar depois se deu algum problema, assim do que travar ele numa etapa e depois de desse tempo ele vai lá ter que fazer outras etapas depois e

**Gustavo Akira Uekita:** ครับ

**Erika Miwa Takahama:** aí eh acaba demorando, fica muito faseado, sabe? Nisso a gente já perde o cliente, já fica eh distraído, vai fazer outra coisa e volta, sei lá quando, talvez nem volte, né? Então isso é um pouco um ponto para se pensar assim, eh, eu acho que tem que entender um pouco desse time mesmo, se a gente vai demorar muito ou não para ver se faz sentido a gente deixar ele avançar ou não. Mas eu fico pensando, se a gente deixar ele avançar eh e der algum tipo de pendência, a gente só avisa na hub que ele tem alguma pendência com aquele documento, né?

**Thiago Lobo da Silva:** Угу.

**Erika Miwa Takahama:** Será que não tem como fazer ele já na esteira?

**Gustavo Akira Uekita:** Mhm.

**Erika Miwa Takahama:** E é isso, eu falo com o pessoal de orquestração aqui. Eh, já não tem como fazer na própria esteira, tipo, fiz residência, tá em paralelo rodando o OCR, vou complementar aqui o de renda.

  
  

### **00:23:35**

  

**Erika Miwa Takahama:** Aí no final disso deu uma pendência no de residência,

**Luiz Morais:** já voltar.

**Erika Miwa Takahama:** em vez de ficar ele parado,

**Luiz Morais:** É isso.

**Erika Miwa Takahama:** eh, já voltar pro mesmo componente,

**Luiz Morais:** Hum.

**Erika Miwa Takahama:** alguma coisa assim.

**Luiz Morais:** Para ele não ter que ir no hub, né? Até porque ele no hub às vezes ele não às vezes tem que dar um erro para que ele caia no

**Erika Miwa Takahama:** Exato.

**Luiz Morais:** hub.

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** É, então, pensando

**Gustavo Akira Uekita:** seria interessante,

**Erika Miwa Takahama:** nisso,

**Gustavo Akira Uekita:** seria interessante saber isso da parte política,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** né? Já por causa que tecnicamente isso roda paralelo,

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** né?

**Erika Miwa Takahama:** é,

**Gustavo Akira Uekita:** a gente tem a questão da análise do fornecedor, aí a pessoal chama política e a partir da política aí já faz a parte de se vai para pendenciar,

**Erika Miwa Takahama:** sim.

**Gustavo Akira Uekita:** vai pro pessoal de formalização ou se vai ou passou direto.

**Henrique Luiz Sousa:** Mas a validação de tipo,

**Thiago Lobo da Silva:** Угу.

  
  

### **00:24:17**

  

**Henrique Luiz Sousa:** ô Akira, acho que a gente pode executar, sabe? Eh, do cara tá mandando um comprovante de renda no de residência. Eh, essa essa verificação, pô, isso aqui não é um comprovante de de renda, né? Ou esse aqui não é um comprovante de residência.

**Gustavo Akira Uekita:** Vai

**Henrique Luiz Sousa:** Acho que isso a gente a gente pode validar e solicitar um novo, né? pensando na jornada síncrona ali,

**Gustavo Akira Uekita:** o Ah,

**Henrique Luiz Sousa:** o cara tá esperando, teve o resultado,

**Gustavo Akira Uekita:** não. Sim.

**Henrique Luiz Sousa:** a gente já solicita de novo. Mas se ele mandou algo que não é válido, não teria problema, não precisaria talvez da política aqui,

**Gustavo Akira Uekita:** Ah, ah, não. Sim, nesse cenário a gente já planejou,

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** M.

**Gustavo Akira Uekita:** na verdade,

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** que é a questão das tentativas, etc. até a gente tinha conversado.

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** A a questão maior é quando passa disso, quando a gente tem a questão de passou do time out da tela, o cliente já passou pela experiência, ou seja, tecnicamente já fechou a parte de ingestão da primeira ingestão, já passou pela primeira parte de

  
  

### **00:25:13**

  

**Luiz Morais:** Essa parte que essas essas partes que Henrique falou aí,

**Gustavo Akira Uekita:** análise da tela.

**Luiz Morais:** tudo pega antes de sair da do da tela, né?

**Thiago Lobo da Silva:** Isso.

**Gustavo Akira Uekita:** Porque a gente ainda não finalizou,

**Luiz Morais:** É isso.

**Gustavo Akira Uekita:** porque a grande questão é o refluxo pós tela, porque refluxo de tela mesmo a gente já tinha planejado, né? Tipo, ah, deu algo divergente no CR, a gente vai lá, conta uma tentativa a mais e ele vai se retentar ter a captura.

**Thiago Lobo da Silva:** Iso.

**Gustavo Akira Uekita:** O problema é possver um OCR, né? Por exemplo, ã, o OCR demorou mais de 30 segundos, sei lá, e o time out da nossa tela é 20, vamos dizer por assim. Ele saiu da nossa tela, a gente finalizou em gestão e ele continuou na esteira, certo?

**Thiago Lobo da Silva:** É, o controle não é mais de trust daí, né?

**Gustavo Akira Uekita:** Aqui o controle não é mais de trust. Aqui a gente até a gente pode até continuar,

**Erika Miwa Takahama:** F.

**Gustavo Akira Uekita:** a gente pode até falar pro orquestrador,

**Erika Miwa Takahama:** Perdão.

  
  

### **00:26:10**

  

**Gustavo Akira Uekita:** olha, precisamos de mais uma captura, mas não necessariamente é controle nosso mais é o

**Erika Miwa Takahama:** Mas aí quem que controla o prestador?

**Gustavo Akira Uekita:** orquestrador.

**Henrique Luiz Sousa:** Ja.

**Gustavo Akira Uekita:** O orquestrador vai falar que vai ter um passo adicional de ingestão,

**Erika Miwa Takahama:** Tá.

**Gustavo Akira Uekita:** o orquestrador que fala que vai ter análise. O orquestrador que fala que vai chamar política. A gente disponibiliza as capacidades,

**Thiago Lobo da Silva:** Yes.

**Gustavo Akira Uekita:** eles controlam o que vai ser

**Thiago Lobo da Silva:** Inclusive o próprio step de processing pode continuar lá e eles

**Erika Miwa Takahama:** Aí eles vão ter que puxar de novo o

**Gustavo Akira Uekita:** feito.

**Erika Miwa Takahama:** componente.

**Luiz Morais:** Eles mesmos podem eh antes eles podem mudar a ordem dos steps,

**Henrique Luiz Sousa:** É isso.

**Luiz Morais:** eles que controlam.

**Henrique Luiz Sousa:** a gente não manter no fluxo síncrono, se a gente, se nós mantivermos no fluxo síncrono,

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** coloca um contador na tela ali,

**Erika Miwa Takahama:** Entendi.

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** eh, sei lá, isso aqui, essa operação pode levar até 45 segundos.

  
  

### **00:26:56**

  

**Henrique Luiz Sousa:** Estamos validando aí. Aí a gente consegue ainda dentro do nosso componente pedir para ele inserir um outro

**Thiago Lobo da Silva:** Isso.

**Gustavo Akira Uekita:** Isso, isso,

**Luiz Morais:** controlaria,

**Henrique Luiz Sousa:** documento.

**Gustavo Akira Uekita:** isso que tá previsto, que é a parte de retentativas dentro do nosso componente.

**Henrique Luiz Sousa:** É.

**Luiz Morais:** mas tem que ver o tempo também,

**Gustavo Akira Uekita:** Se deu errado o CR,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** né? Se o tempo não ficar muito longo,

**Gustavo Akira Uekita:** exato.

**Luiz Morais:** a experiência fica muito

**Gustavo Akira Uekita:** Esse é o ponto.

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** Esse é o ponto. O Luiz, o Luiz, o que o Luiz falou é extremamente importante.

**Luiz Morais:** massante.

**Gustavo Akira Uekita:** Tanto que o a ideia é o que que é?

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** A gente passou do tempo de time out, a gente passa ele da experiência. Ou seja, a gente fala assim, ó, a gente vai terminar o OCR, depois você pode

**Luiz Morais:** Pode ser melhor esse caminho aí.

**Gustavo Akira Uekita:** seguir.

**Luiz Morais:** A gente manda seguir depois se for o caso, joga o refluxo de novo para fazer

  
  

### **00:27:38**

  

**Thiago Lobo da Silva:** É,

**Gustavo Akira Uekita:** É.

**Thiago Lobo da Silva:** o Enum vai ficar como se tivesse precisando dele ainda,

**Luiz Morais:** novamente.

**Gustavo Akira Uekita:** Eum.

**Thiago Lobo da Silva:** né? Então isso dá procistrador teoricamente a gente entrega para ele poder

**Luiz Morais:** Fica mais fluida a

**Thiago Lobo da Silva:** controlar. Uhum.

**Luiz Morais:** experiência.

**Thiago Lobo da Silva:** É, dá para discutir isso sim. Eh, eu posso iniciar essa trad no noitec no PRtec.

**Gustavo Akira Uekita:** Porque esse é

**Thiago Lobo da Silva:** É PRtec, né? Cor component

**Gustavo Akira Uekita:** proc e esse refluxo é totalmente controlado por eles, né? pós pós gridgit, ou seja, pós nossa experiência, não temos mais o controle sobre o que é feito, o que vai ser feito também. Então, é importante a gente ter as capacidades, mas também a gente não invadir os os pontos de orquestração. A gente pode até fazer nur se por preciso, mas não é mais uma questão nossa,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** se fosse rápido,

**Gustavo Akira Uekita:** Esse é o

**Luiz Morais:** poderia poderia colocar algo atômico na nossa na nossa experiência,

  
  

### **00:28:27**

  

**Erika Miwa Takahama:** О.

**Luiz Morais:** só que vai esticar demais o o tempo da nossa experiência.

**Gustavo Akira Uekita:** nosso

**Luiz Morais:** Aí já não faz mais sentido.

**Erika Miwa Takahama:** Eu

**Luiz Morais:** É melhor simplesmente disparar síncrono e deixar cair no refluxo se precisar.

**Erika Miwa Takahama:** concordo. Eu acho que também tem que conversar com o pessoal de lado da orquestação para entender se essa é o melhor caminho, porque talvez a gente pode forçar o usuário a voltar paraa hub toda vez que tem esse

**Luiz Morais:** Mas a gente não consegue,

**Erika Miwa Takahama:** esse esse pendência.

**Luiz Morais:** não é? É oador que faz.

**Erika Miwa Takahama:** Não é não.

**Luiz Morais:** É o costume de web.

**Erika Miwa Takahama:** Sim,

**Luiz Morais:** Na verdade,

**Erika Miwa Takahama:** sim,

**Luiz Morais:** quem faz isso é o laps.

**Erika Miwa Takahama:** sim.

**Luiz Morais:** É o laps, é o low application orchestration. Ele manipula os steps lá.

**Erika Miwa Takahama:** Угуm.

**Luiz Morais:** Aí ele detecta que teve que que que teve esse problema aí e vai lá, ele manda um step de novo, o next step. E aí ele volta, ao invés de seguir pro caminho tradicional, ele volta pro step aí do

  
  

### **00:29:20**

  

**Erika Miwa Takahama:** Boa. É, é justamente com eles,

**Luiz Morais:** repousso.

**Erika Miwa Takahama:** assim, acho que vale entender com eles qual que é o melhor cenário, porque como eles controlam tudo isso. Não sei se, tipo, tem algum problema de mandar redirecionar direto pro componente em vez de ser da hub assim.

**Luiz Morais:** Não,

**Erika Miwa Takahama:** Então,

**Luiz Morais:** não tem não.

**Erika Miwa Takahama:** acho que vale mesmo conversar com

**Luiz Morais:** Isso é os steps, os steps que eles controlam,

**Erika Miwa Takahama:** eles.

**Gustavo Akira Uekita:** M.

**Luiz Morais:** eles podem manipular esse step, inclusive vai como refluxo agora, viu? pode mandar de novo para um componente que a pessoa já passou várias vezes.

**Thiago Lobo da Silva:** Bom, de bola.

**Gustavo Akira Uekita:** É um é um bom questionamento. Uma parte uma parte é só uma curiosidade pessoal de ontem. Eh, não sei se todo mundo viu, mas a gente teve um recorde 404 ontem. Trust,

**Thiago Lobo da Silva:** Meu Deus.

**Gustavo Akira Uekita:** a gente teve 85.590 404 ontem. Isso foi uma questão de um script que o time lá de components fez ontem para reprocessar alguma coisa lá em Contracts e a gente teve um tipo em 3 horas 8404. Não sei se é é é só um cenário engraçado, tá pessoal, que eu queria comentar, mas é mas é bem interessante, né?

  
  

### **00:30:32**

  

**Gustavo Akira Uekita:** Tipo,

**Erika Miwa Takahama:** Luiz ficou tão em choque que ele saiu,

**Gustavo Akira Uekita:** a gente caiu a

**Erika Miwa Takahama:** entendeu? No.

**Thiago Lobo da Silva:** Não aguentou.

**Gustavo Akira Uekita:** rank, mas não é nada, não é nada não esperado, tá? Mas é só para comentar que a gente não tem nenhum monitor de 404 em relação a isso. Não sei nem se vale a pena, porque tem que valem, é, válidos 404. Tem experiências, na verdade, que depende do 404 para fazer algum tipo de isenção, por exemplo. Mas é só para comentar mesmo, é uma curiosidade de ontem.

**Thiago Lobo da Silva:** de bola. Hum.

**Gustavo Akira Uekita:** Mas boa, mais algum ponto, pessoal? Isso. Uma boa seesta para todos.

**Thiago Lobo da Silva:** Boa sexta, pessoal.

**Gustavo Akira Uekita:** Um bom trabalho.

**Thiago Lobo da Silva:** Bom fim de semana, se não nos vermos mais.

**Erika Miwa Takahama:** Valeu,

**Gustavo Akira Uekita:** Exato.

**Erika Miwa Takahama:** pessoal.

**Henrique Luiz Sousa:** Valeu, gente.

**Thiago Lobo da Silva:** É nós.

**Erika Miwa Takahama:** descanso

  
  

### **A transcrição foi encerrada após 00:31:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr