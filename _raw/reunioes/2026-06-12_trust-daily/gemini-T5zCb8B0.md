# ð Observações  

 jun. 12, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MTJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1QMSCQPToHBRUIIzZGYxFc8aa6mX7htc11V3Q6VAxQJQ/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_A7bh0yeu0-6LuNAdyK_foLLbqo_6q-RIQqT5zCb8B0/edit?usp=drive_web&tab=t.b4c5444z53x8) 

  
  

### Resumo

Reunião de alinhamento técnico com status de tarefas, estratégias de testes e descontinuação de sistemas legados.  
  
**Status das tarefas técnicas**  
As tarefas CDN e Webshell foram concluídas e aguardam validações específicas. A refatoração das telas para Drip e Propreing foi finalizada com foco atual em testes locais.  
  
**Estratégia de testes implementada**  
A equipe definiu o uso de apontamentos para ambiente de staging no front end para contornar problemas técnicos. O uso de flags específicas foi adotado para viabilizar testes de biometria.  
  
**Sistemas legados e planejamento**  
Foi decidida a descontinuação do sistema Análise Unificada de Parceiros por inatividade. A equipe também prepara a transição e remoção futura de outros sistemas legados remanescentes.

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva, Luiz Morais\] Review fraude: Realizar o acompanhamento do review da documentação com a equipe de fraude na segunda-feira.
  - \[Thiago Lobo Da Silva, Luiz Morais\] Testar fluxo: Executar o teste do fluxo com a interface específica durante o dia de hoje.
  - \[Luiz Morais\] Consultar Mateus: Consultar Mateus sobre possíveis alterações na configuração do pit referente ao sistema Shell.
  - \[Gustavo Akira Uekita\] Realizar testes: Desenvolver mocks locais e executar fluxos de validação em staging e produção.
  - \[Luiz Morais\] Delegar atividades: Repassar as instruções e atividades de produção para Thiago.
  - \[Luiz Morais\] Gravar apresentação: Disponibilizar a gravação da apresentação do Cláudio WFM para Erika.
  - \[Gustavo Akira Uekita\] Atualizar documentação: Remover referências ao sistema legado biométric V2 da documentação técnica.

  
  

### Detalhes

  - **Conversa Inicial e Futebol**: Thiago Lobo Da Silva e Gustavo Akira Uekita iniciaram a reunião discutindo temas diversos, incluindo observações sobre a habilidade no idioma inglês de um jogador durante uma entrevista e comentários sobre várias partidas da Copa do Mundo, citando seleções como Coreia do Sul, Canadá, Bósnia, Estados Unidos, Paraguai, Brasil, Marrocos, Haiti, Escócia, Catar, Suíça, Alemanha, Curaçau, Holanda e Japão. A conversa também abordou o andamento da Série B e o impacto das convocações de jogadores em times como Flamengo e Palmeiras.
  - **Transição para Atividades de Trabalho**: Após a discussão sobre futebol, a equipe iniciou a pauta técnica, verificando o horário (10:07) e preparando-se para revisar as pendências de trabalho.
  - **Atualizações de Tarefas - Thiago Lobo Da Silva**: Thiago Lobo Da Silva apresentou um status da tarefa 2819 (CDN), confirmando que a verificação tanto em "stage" quanto em "production" foi implementada. A documentação está completa e aguarda apenas o "review" da equipe de fraude, previsto para a próxima segunda-feira. Adicionalmente, Thiago Lobo Da Silva mencionou a conclusão, realizada logo cedo, da tarefa Webshell 2818.
  - **Configuração Webshell e Biometria**: Luiz Morais sugeriu que a equipe entre em contato com Mateus para alinhar configurações do "pit" no Webshell. Luiz Morais esclareceu que, no caso de biometria, o "back end" gerencia o mapeamento de dados, enquanto o "front end" realiza a exibição, sendo possível alternar o fluxo conforme necessário via configuração.
  - **Refatoração de Telas e Mocks Locais**: Gustavo Akira Uekita informou que as tarefas de refatoração de telas para Drip e Propreing, bem como a refatoração de textos, foram movidas para "done", facilitando trocas futuras de conteúdo por produto. Gustavo Akira Uekita está focada na fase de testes, criando "mocks" locais para assegurar o funcionamento do fluxo antes de prosseguir para testes em "staging" e produção.
  - **Estratégia de Testes**: Luiz Morais e Gustavo Akira Uekita debateram estratégias de teste, com Luiz Morais sugerindo que, para testes locais, é possível apontar a URL do "back end for front end" (BFF) para o ambiente de "staging" a fim de evitar barreiras técnicas como problemas de "cross-origin". Gustavo Akira Uekita concordou com essa abordagem para testar o fluxo localmente antes da validação em ambientes superiores.
  - **Estratégia de Testes em Produção**: Sobre a realização de testes em produção, a equipe discutiu a complexidade de replicar condições específicas. Luiz Morais sugeriu a possibilidade de criar um artifício técnico (mencionado como "pog" ou "mock") de biometria para permitir o teste do fluxo. Foi discutida a utilização de sinalizadores existentes, como a flag 'biometric MP', embora a equipe tenha reconhecido a necessidade de implementar passos temporais formais para testes futuros.
  - **Atualizações de Tarefas - Luiz Morais**: Luiz Morais relatou a conclusão e envio para "done" da última solicitação de "pull request" (PR), além de ajustes e testes na parte de documentoscopia. Luiz Morais também mencionou estar dedicando tempo para preparar o material da apresentação sobre Cloud WFM.
  - **Apresentação Cloud WFM**: Luiz Morais convidou a equipe para uma apresentação sobre Cloud WFM, marcada para as 11:00, destacando ferramentas poderosas baseadas em terminal para organização de trabalho paralelo. Erika Miwa Takahama solicitou que a reunião fosse gravada para visualização posterior.
  - **Descontinuação de Sistemas Legados**: Gustavo Akira Uekita levantou uma solicitação feita por Eduardo Costa para remover o sistema "Análise Unificada de Parceiros", dado que não houve requisições para o mesmo nos últimos seis meses. Gustavo Akira Uekita explicou que, como o fluxo de formalização original não existe mais, a descontinuação evita custos desnecessários. A equipe discutiu o processo de remoção de sistemas legados, citando que o "Document Trust" e "Document Trust Apps" serão retirados no futuro, enquanto o "Facial Biometric" já foi eliminado e o "Biometric V2" foi arquivado. Gustavo Akira Uekita ressaltou que a equipe permanece responsável pelo "Custom Web" e pode vir a assumir sistemas relacionados a análises do Banco Central (Bacen).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NG4tKpuJzjo2CEtgTOH6DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 12, 2026

## \[Trust\] Daily - Transcrição

### 00:00:12

  

**Thiago Lobo Da Silva:** Bom dia.

**Gustavo Akira Uekita:** Bom dia.

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Beleza, cara. Você viu o inglês do Wilton Perez no pai?

**Thiago Lobo Da Silva:** Eu

**Gustavo Akira Uekita:** Nossa senhora.

**Thiago Lobo Da Silva:** vi.

**Gustavo Akira Uekita:** Eu assim, caraca, bicho, tinha tanto,

**Thiago Lobo Da Silva:** Pior que não.

**Gustavo Akira Uekita:** tinha tanto jeito para falar,

**Thiago Lobo Da Silva:** Pior que Ah, cara, tem que se preparar, né, mano?

**Gustavo Akira Uekita:** podia ser um inglês mais ou menos. Podia falar, sei lá, the African South Africa player hitted the Mexican player in the face without the bow. Eh, it's a violent product red card.

**Thiago Lobo Da Silva:** Ja.

**Gustavo Akira Uekita:** Simples ou se ele só quisesse, se ele só quisesse falar assim, tipo, ah, eh, Sofrican player hit the other Mexican player

**Thiago Lobo Da Silva:** É direct simples.

**Gustavo Akira Uekita:** red. Não, ele quis complicar lá, ele quis falar o termo técnico. Aí ele se perdeu, ele ficou olhando. Nossa,

**Thiago Lobo Da Silva:** É,

  
  

### 00:01:44

  

**Gustavo Akira Uekita:** tadinho,

**Thiago Lobo Da Silva:** mano, inglês é importante,

**Gustavo Akira Uekita:** pelo amor de Deus,

**Thiago Lobo Da Silva:** pessoal.

**Gustavo Akira Uekita:** pessoal. Você não pode, você não pode ir na frente de 80.000 pessoas e me terrestre.

**Erika Miwa Takahama:** Bom dia,

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** Bom dia, Érica.

**Thiago Lobo Da Silva:** bom dia, Érica. Nossa, mas cop, né? Ontem, 11 da noite, tava assistindo futebol, cara.

**Gustavo Akira Uekita:** É verdade.

**Thiago Lobo Da Silva:** Incrível.

**Gustavo Akira Uekita:** Tava Coreia do Sul e

**Thiago Lobo Da Silva:** República os caras viraram.

**Gustavo Akira Uekita:** era o segundo tempo foi

**Thiago Lobo Da Silva:** Foi um jogo legal.

**Gustavo Akira Uekita:** legal. O primeiro tempo foi meio o pessoal tava com com medo de

**Thiago Lobo Da Silva:** É.

**Gustavo Akira Uekita:** levar.

**Thiago Lobo Da Silva:** E hoje tem

**Gustavo Akira Uekita:** Pergunta que eu esqueci

**Thiago Lobo Da Silva:** hoje tem Canadá e Bósnia e Estados Unidos e Paraguai.

**Gustavo Akira Uekita:** Estados Unidos paragualitos.

**Thiago Lobo Da Silva:** É mais legal.

  
  

### 00:02:47

  

**Thiago Lobo Da Silva:** Putz, cara. da Bosnia é os caras que o futebol chegou ontem lá nos

**Gustavo Akira Uekita:** Conheceram ontem jogar Copa do Mundo naquelas naquele

**Thiago Lobo Da Silva:** países.

**Gustavo Akira Uekita:** pique. Tá certo que é boss. Tá certo que a boss nos Estados Unidos tecnicamente vão pra cópia mais vezes? Talvez porque a os Estados Unidos eh basicamente

**Thiago Lobo Da Silva:** Eh,

**Gustavo Akira Uekita:** não tem disputa, né? com CAF. A gente nem lembra direito. País com

**Thiago Lobo Da Silva:** é,

**Gustavo Akira Uekita:** Cacaf.

**Thiago Lobo Da Silva:** não é legal. É só esses dois jogos hoje mesmo aí. Manhã.

**Gustavo Akira Uekita:** É dia é dia do Brasil, né? É o grupo C. É Brasil e Marrocos e Haiti.

**Thiago Lobo Da Silva:** Escócia e Qatar e

**Gustavo Akira Uekita:** Escocia disso aí.

**Thiago Lobo Da Silva:** Suíça.

**Gustavo Akira Uekita:** É, domingo, é dia de do grupo D, se eu não me engano, que eu não lembro de nenhum país.

**Thiago Lobo Da Silva:** Nossa, tem Alemanha e Coraçal.

  
  

### 00:03:54

  

**Gustavo Akira Uekita:** Nossa, que delícia.

**Thiago Lobo Da Silva:** E tem também Holanda e Japão.

**Gustavo Akira Uekita:** É deixa p mais legal não.

**Thiago Lobo Da Silva:** Sim. Nossa, tá rolando a Série B. A série B não para, né?

**Gustavo Akira Uekita:** Aber não fala porque eles levam em consideração que não tem quase ninguém de

**Thiago Lobo Da Silva:** Ninguém é convocado, né?

**Gustavo Akira Uekita:** lá.

**Thiago Lobo Da Silva:** Eh,

**Gustavo Akira Uekita:** Se não tem a série A só parou porque tem muita convocação, né? Tipo, até até os times que não estão tão bem na tabela, tipo,

**Thiago Lobo Da Silva:** exatamente.

**Gustavo Akira Uekita:** sei lá, Corinthians, tem o tem de pai que tá foi convocado, tem o tem o Palmeiras Flamengo que teve um monte de gente também que foi convocado, tipo,

**Thiago Lobo Da Silva:** Nosso Flamengo teve muita gente, né?

**Gustavo Akira Uekita:** nossa senhora, Flamengo e Palmeiras, os dois tiveram bastante gente que foi pra Copa, até uns caras que a gente achava que não ia pra Copa foi Talvez porque tem uns 500 pessoas machucadas de titular das seleções, talvez. Mas aí é detalhe.

**Thiago Lobo Da Silva:** No Latinoamérica os caras deitam

**Gustavo Akira Uekita:** Aham.

**Thiago Lobo Da Silva:** lá,

  
  

### 00:04:58

  

**Gustavo Akira Uekita:** direita.

**Thiago Lobo Da Silva:** ó. Jogo bom. Deixa eu ver aqui. Tem quarta-feira tem Inglaterra e Croácia. Bom,

**Gustavo Akira Uekita:** Tá interessante.

**Thiago Lobo Da Silva:** bom jogo.

**Gustavo Akira Uekita:** Bom jogo para

**Thiago Lobo Da Silva:** Bom dia,

**Gustavo Akira Uekita:** band.

**Luiz Morais:** Bom dia.

**Thiago Lobo Da Silva:** Luiz. Domingo tem Costa do Marfim e Equador.

**Luiz Morais:** Beleza.

**Thiago Lobo Da Silva:** Jogo bom também.

**Gustavo Akira Uekita:** Verdade.

**Luiz Morais:** Aqui Henrique Guil vão entrar. Falaram nada aqui

**Gustavo Akira Uekita:** Não sei,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** mas acho que a gente pode começar. Já são 10:07, né?

**Thiago Lobo Da Silva:** Não.

**Luiz Morais:** Ã da esquerda o

**Thiago Lobo Da Silva:** Bora. Eh,

**Luiz Morais:** Thagão.

**Thiago Lobo Da Silva:** deixa eu ver. Ah, ontem eu passei para, deixa eu só ver qual que é a tarefa aqui que eu não tô encontrando aí. Deixa eu ver aqui.

**Luiz Morais:** Acho que é essa daqui do CDN, né?

  
  

### 00:06:09

  

**Thiago Lobo Da Silva:** É 2819. Isso. Fez a verificação e tanto em stage quanto em Prodo, né, com as a C implementava ali. Aí o aqui já deu um cheque aí também. a que tá em validação ali. Segunda-feira a gente vai bater na lá com o pessoal de fraude, mas a documentação tá bem completa, só falta o review deles mesmo, tá até o link aí, né? Perfeito. E esso daí acompanhando contigo aí, se a gente tiver um tempinho hoje, a gente testa o fluxo com aquela interface lá, né? a gente conseguir chegar nesse momento aí com uma com uma lap. Ã, no mais, acho que é isso. Teve outra de logo cedo que passou pra Webshell ali também, eu nem lembro qual agora para ser sincero, acho que era o do 28 18. É bem simples o perzinho ali, foi logo cedo. Ã, mas acho que é isso. Ã, vou ver se além dos testes daí dá para pegar alguma outra tarefa, mas pelo que eu vi a gente tá bem em linha ali, então sem

**Luiz Morais:** Boa.

  
  

### 00:07:34

  

**Thiago Lobo Da Silva:** problemas.

**Luiz Morais:** Essa do Shell é sempre válido a gente dar um ping no Mateus, né? Ah, simplesmente de configuração, perguntar ele se altera a configuração do pit.

**Thiago Lobo Da Silva:** Uhum.

**Luiz Morais:** Aquela de ontem ele confirmou que vem pelo back end, o front faz só o mapeamento,

**Thiago Lobo Da Silva:** Boum

**Luiz Morais:** mas é sempre válido. Por exemplo, no caso de biometria já o back já está mandando. Se eu liberasse de vez ele trocava de vez já colocar um

**Thiago Lobo Da Silva:** não.

**Luiz Morais:** gate.

**Thiago Lobo Da Silva:** Perfeito. Muito bem. Comentário lá.

**Gustavo Akira Uekita:** Pá, bora lá.

**Luiz Morais:** Да.

**Gustavo Akira Uekita:** Ã,

**Thiago Lobo Da Silva:** Massa.

**Gustavo Akira Uekita:** ontem foi as tare foi a tarefa do de de refactoring da parte de telas para do drip do propreing, né? já foi para don e também a reflection dos textos também já foi usado no CAP pra gente ter ah facilidade de fazer as trocas por produto no futuro, quando a gente tiver textos diferentes para cada produto. Eh, nesse quesito agora eu tô começando os testes, tanto eu tô fazendo alguns testes locais também para ter 100% de certeza do fluxo local.

  
  

### 00:08:49

  

**Gustavo Akira Uekita:** H, eu tô adicionando também ã MOC locais para ficar mais fácil de testar localmente, né, para quando, ã, alguém quiser fazer um teste com o nosso com o nosso fluxo do Vit de local, né? Antes a gente tava fazendo testes por tela, né? Agora a gente vai fazer um teste fluxo, então eu vou fazer os tanto os mocks locais, depois vou fazer os testes em staging e depois por fim fazer os testes em produção, mas sem impedimento, tá tudo indo nos conformes.

**Luiz Morais:** No local a gente consegue bater direto lá na ele no porta

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** 4200.

**Gustavo Akira Uekita:** E a única questão é que eu quero fazer os mocks para não bater no DF com

**Luiz Morais:** É, sabe o que eu fiz no BFS? Eu mandei o PF,

**Gustavo Akira Uekita:** stage.

**Luiz Morais:** o PR do BFF para Stage e a URL de local host eu troquei a URL desde o RL de DSTF para estragem

**Gustavo Akira Uekita:** Ah, acho que eu vou fazer isso também para testar. Eu vou vou colocar uma

**Luiz Morais:** tranquilo, cara. Eu só alterei, não tive que lidar,

**Gustavo Akira Uekita:** documentação.

**Luiz Morais:** porque no meu caso tem teve algumas questões lá de bloqueio, de cross, etc.

  
  

### 00:10:01

  

**Luiz Morais:** Então essa solução foi a mais simples e que não teve nenhuma

**Gustavo Akira Uekita:** Hum. Ah, então acho que eu vou fazer esses testes assim,

**Luiz Morais:** barreira.

**Gustavo Akira Uekita:** só para testar a parte de de fluxo primeiro local, depois vou testar stagion. Dando tudo certo, a gente já faz o teste em produção. É, teste em produção vai ser um pouquinho mais complicado, mas mas a teste stage,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** teste local é mais tranquilo de fazer.

**Luiz Morais:** testing stage, eu usei aquele lap editor e ele foi bem mais assim,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** foi horrível para configurar, mas depois de tá configurado o leado. faz assim, 30 segundos,

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** você já tá, eu tô vendo na tela de biometria já, porque ele já gera todos os dados conforme nós paramos. Por exemplo, a idade tem que ser 50 anos a mais. Se eu sei colocar, até perdi algumas tentativas colocando na minha

**Gustavo Akira Uekita:** a única coisa, a única coisa que eu tô pensando agora é como eu vou testar esse teveja em produção,

**Luiz Morais:** cabeça.

**Gustavo Akira Uekita:** porque assim, não tem lente, não tem configuração lforme.

  
  

### 00:11:07

  

**Gustavo Akira Uekita:** E em backend, né? Porque aí eu uma é só se eu

**Luiz Morais:** Só se você fizer uma, queria dizer uma pog, não queria dizer uma pog,

**Gustavo Akira Uekita:** forçar não não

**Luiz Morais:** mas uma um moque

**Gustavo Akira Uekita:** apogue eh é um artifício técnico.

**Luiz Morais:** de biometria por enquanto, derruba ou de biometria, por exemplo.

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** Aí quando entrar em biometria vai entrar no dele ali, aí você vai conseguir rodar.

**Gustavo Akira Uekita:** É, pode ser também. Mas é isso, pessoal. Eu vou pensando em algumas estratégias. Qualquer coisa eu falo com o Luiz com Alc para gente ver a melhor estratégia possível. Mas eh tão indo bem, tá tudo dentro dos do planejado.

**Luiz Morais:** Boa, boa.

**Thiago Lobo Da Silva:** Er

**Luiz Morais:** Você pode lá na de biometria tem a flag já e se passar biométrica MP, se não me engano, igual a CW CUI e CJW, ele joga o novo de biometria. Você pode colocar, aproveitar já essa flag para um terceiro caso, aí já ele colocar esse outro. Assim você não vai conseguir testar a comunicação do fluxo, mas vai conseguir rodar o edit completinho e aí

  
  

### 00:12:14

  

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** depois ser necessário a criação do fluxo mesmo ver com o

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** alcolo esse teste aí se tem alguma versão só esteve

**Gustavo Akira Uekita:** Provavelmente a gente vai ter que fazer alguma coisa em relação a a algum date formal,

**Luiz Morais:** temporal io lá não tem esse step ainda,

**Gustavo Akira Uekita:** porque exato.

**Luiz Morais:** tá? Então vai ter que colocar. Fechou do minha. Fechou, né? Da minha parte eu mandei pra Don ontem o último PR que que eu tava lá guardando os ajustes, tinha testado em stage. Eh, fiz também alguns eh ajustes já da do de documentoscopia. Estou nesse teste de documentoscopia. Ah, esse de bill já foi. Ah, não, perdão, desculpe, confundi até o de produção. Eh, eu depois da dele eu volto aqui para nãoar. Vou voltar daqui. Então, eu tô nesse de no teste de documentoscopia. Aí vou passar algumas coisas pro Thiago para ele iniciar esse de produção. Separei um tempo também para preparar o material. Material que eu falo é de de apresentação mesmo de tela pro Cláudio WFM que vai ter aqui 11 horas.

  
  

### 00:13:47

  

**Luiz Morais:** Eh, convido vocês para irem, vai ser bem legal. Tem algumas coisas, uns recursos bem poderosos que eu já tô um tempo usando, não tinha compartilidade com vocês, mas é muito bacana, cara. Legal demais. Eh, acho que até paraa Érica, se ela for, vai ajudar, porque ele organiza trabalho paralelo, por exemplo. Eh, não sei, mas é mais no terminal, tá? Não sei se vai ser o caso. Eh, e é isso. É próxima dele atuar nesses testes aí também. É o trajeto, né, Erica? Boa. Ele organiza o trabalho paralelo. Eh, ele é via terminal, mas assim, é uma forma agnóstica, não precisa você mexer com programação no terminal, mas para organizar sessões, entre outras coisas, ferramentas do próprio cloud. Beleza.

**Erika Miwa Takahama:** Mas grava,

**Luiz Morais:** Acho que

**Erika Miwa Takahama:** grava a reunião que aí eu posso ver também o dimin depois.

**Luiz Morais:** boa. Tá gravado. Tem outras coisas também que servem para você. Não vou falar aqui, senão vai dar spoiler, mas serve para qualquer pessoa, porque o Cláudio ele fica fazendo lá de forma automática, melhora a vida de todo mundo, tudo fica mais inteligente.

  
  

### 00:15:04

  

**Luiz Morais:** Eh, então beleza, fechou, né,

**Gustavo Akira Uekita:** Pá, beleza.

**Luiz Morais:** pessoal?

**Gustavo Akira Uekita:** fechou a dele. Eu tenho só um pos dele, professor rapidinho. Eh, eu tinha esqueci de comentar ontem, ã, no na quarta, eu acho, o Eduardo Costa tinha perguntado se a gente podia remover o análise unificar de parceiro, porque nos últimos seis meses não teve requisição para fazer nada naquele naquele

**Luiz Morais:** É, eu também ten um contexto porque eu nunca tô aí,

**Gustavo Akira Uekita:** sistema.

**Luiz Morais:** nunca teve uma demanda depois

**Gustavo Akira Uekita:** Fique tranquilo. Análise Far de parceiros era literal era literalmente um sistema que mexia com giro. Basicamente você abria um uma chamado, via um forne antigo que tinha tinha lá no Meajuda Tec. Ele ia para análise ficar de parceiros, ele acionava uma política crio. A política crivo, se ela retornasse grezone, ele mandava para um cart gira dentro do dentro de formalização. Como esse fluxo em formalização já não existe mais e até o formulário já foi descontinuado, eu falei para dizer que ele podia simplesmente deletar o o sistema. Não faz sentido a gente manter uma coisa que só gera custo.

  
  

### 00:16:23

  

**Luiz Morais:** Tá morto lá sem conseguir dar nada.

**Gustavo Akira Uekita:** É para você também não são só os únicos end points que são utilizados é os eram os os end points de half. Não faz senta, eis que você clicou no botão errado, mas acontece. Com isso, a gente tira uma da tira mais um dos sistemas que Trust tinha em mãos, né? Isso. Agora a gente fica com document trust, é document trust ã trust apps, né, que vai ser legado daqui a pouquinho, então depois de um tempo vai ser também retirado. Custer made que a gente vai widit que a gente vai ser responsável custom webinanto, a gente vai fazer algumas coisas pontuais só. Facial biometric já foi eliminado também. Já tem que atualizar a a nossa documentação lá no giro. E é isso.

**Luiz Morais:** Aquele tem um biométric V2 mostro também legado,

**Gustavo Akira Uekita:** Isso. Isso daí já foi arquivado. E eu só eu só tenho que eu só tenho que tirar de lá da nossa

**Luiz Morais:** né?

**Gustavo Akira Uekita:** documentação. Mas ele já foi, já foi tirado, já foi.

  
  

### 00:17:40

  

**Gustavo Akira Uekita:** Tanto que o que tinha feito a parte de remoção. Ã, mais é isso, pessoal. Não tem mais nenhum nenhum sistema que a gente possa tirar no momento. Na verdade, eles estão pensando em colocar mais sistemas na nossa mão, que tem alguns tem algumas coisas de análise do Bacen, algumas coisas nesse sentido que realmente são do nosso contexto, mas foram outros times que desenvolveram em outra época.

**Luiz Morais:** Nós estamos entregando. Muito rápido. Pessoal quer colocar

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** mais

**Gustavo Akira Uekita:** É o é o que fala trabalho bom, rápido, trai mais trabalho. Mas é isso, pessoal. Mais algum ponto?

**Luiz Morais:** não. Valeu,

**Gustavo Akira Uekita:** Valeu, pessoal. Bom,

**Luiz Morais:** valeu.

**Gustavo Akira Uekita:** até daqui a pouco,

**Erika Miwa Takahama:** Valeu,

**Gustavo Akira Uekita:** né?

**Erika Miwa Takahama:** gente.

**Gustavo Akira Uekita:** Porque o do negócio.

**Luiz Morais:** Daqui a pouco apareçam lá,

**Gustavo Akira Uekita:** Até daqui a pouco.

**Luiz Morais:** vaiar.

**Gustavo Akira Uekita:** Até mais. Ciao.

**Thiago Lobo Da Silva:** Valeu, pessoal.

**Gustavo Akira Uekita:** Ciao.

**Thiago Lobo Da Silva:** Ótimo dia.

  
  

### A transcrição foi encerrada após 00:18:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr