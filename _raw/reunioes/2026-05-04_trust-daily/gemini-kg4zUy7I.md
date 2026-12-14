# ð Observações  

 mai. 4, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MDRUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?usp=drive_web&tab=t.7fx39qso56pn) 

  
  

### Resumo

Reunião de status técnico abordando biometria e infraestrutura com alinhamento de entregas e cronogramas.  
  
**Status técnico de entregas**  
O problema no analyze da biometria foi resolvido. Spike de controle de cota foi concluído.  
  
**Decisão de arquitetura e processos**  
Definida a regra de fallback no banco de dados para evitar dependências excessivas do Flyway.  
  
**Planejamento e ajustes de agenda**  
Testes de stage foram finalizados e aprovados. Reunião de planejamento foi remarcada para acomodar compromissos.

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva\] Criar Tarefa: Criar nova tarefa para investigação contínua do problema de análise de biometria, evitando prolongar a tarefa atual.
  - \[O grupo\] Revisar Documentação: Revisar as documentações do Gui e verificar os comentários adicionados.
  - \[Gustavo Akira Uekita\] Criar Relatório: Criar um documento de testes em staging, incluindo casos de teste e fluxo de crédito, no formato similar ao relatório de SDK.
  - \[O grupo\] Revisar Testes: Dar uma olhada nas documentações criadas sobre testes em stage.
  - \[Gustavo Akira Uekita\] Publicar Spike: Publicar a documentação do Spike de controle da cota de biometria hoje à tarde.
  - \[O grupo\] Mapear Respostas: Mapear e documentar campos de resposta da Certa para documentoscopia. Comunicar os achados ao time de Fraud Risk para política.
  - \[Thiago Lobo Da Silva\] Remarcar Planning: Falar com Gui sobre a alteração do horário da Planning de amanhã, atualmente marcada para as 14:00.

  
  

### Detalhes

  - **Status das Tarefas e Discussão Inicial**: Gustavo Akira Uekita informou que o \*spike\* do \*rate limit\* está quase finalizado, faltando apenas reescrever e detalhar as tarefas. Eles mencionaram que o Henrique está de folga, e o \*clot\* está sendo instalado em sua máquina ([00:00:00](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.lkfilryjukvc)). Luiz Morais relatou ter tido um fim de semana muito corrido devido a visitas de parentes, o que resultou em pouco descanso durante o feriado ([00:03:01](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.ay3dfffp9oev)). Thiago Lobo Da Silva comentou sobre a mudança para uma nova casa, que está sendo feita gradualmente antes do casamento, notando que, por ter poucas coisas, a mudança tem sido mais tranquila do que o esperado ([00:04:16](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.1zaejar6by6l)).
  - **Atualização sobre o PR de Biometria da Único**: Thiago Lobo Da Silva relatou que o problema com o \*analyze\* retornando 200 foi resolvido, mas o retorno da biometria da Único ainda apresenta um erro na análise. Eles planejam criar uma nova tarefa para investigar e resolver essa questão, mantendo o \*Pull Request\* (PR) aberto, visando não prolongar a tarefa original e melhorar o \*throughput\* ([00:07:55](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.iyvny7t03v4g)).
  - **Atualização sobre o Spike e a Reunião de Refinamento**: Luiz Morais concluiu o \*spike\* na sexta-feira e escreveu todas as tarefas, publicando-o, mas manteve a \*tag\* de \*draft\* para uma última revisão antes da reunião de \*refining\* marcada para 16:30 ([00:07:55](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.iyvny7t03v4g)). Luiz Morais comentou que é importante realizar a estimativa dos pontos e conversar com Gui, que está sob pressão de prazo, para passar uma estimativa ao seu contato, o Thiago ([00:13:35](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.vzm1ct67zkk)). O \*spike\* de Luiz Morais foi liberado para revisão, e eles planejam remover a \*tag\* de \*draft\* para a revisão antecipada por parte da equipe ([00:16:45](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.9gz66s9qzv9)).
  - **Finalização de Testes em Stage e Documentação**: Gustavo Akira Uekita confirmou que terminou os testes em \*stage\* da CAP e corrigiu todos os problemas, sentindo que o projeto pode ir para produção, apesar de ainda não haver quem o utilize ([00:09:00](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.xjuir0tn44s6)). Eles mencionaram que criarão um documento para exemplificar como testar e mapearão o diagrama de fluxo, que é similar a um \*document manager\*. Gustavo Akira Uekita pediu que a equipe revisasse a documentação criada, especialmente os testes em \*stage\* ([00:10:27](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.ud76ylem5div)).
  - **Detalhes do Spike de Controle de Cota de Biometria**: Gustavo Akira Uekita está finalizando o \*spike\* de controle de cota de biometria, detalhando as tarefas finais e optando por colocar a regra de \*fallback\* no banco de dados. Essa decisão foi tomada para facilitar futuras modificações e evitar a dependência excessiva do \*Flyway\*, já que as cotas são uma regra de negócio que permanecerá por muito tempo e exigirá consultas ([00:11:19](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.2prjjhajwczq)).
  - **Próximas Tarefas de Adaptação e Mapeamento**: As próximas tarefas serão a criação do \*spike\* do orquestrador de \*providers\* para documentoscopia, focando principalmente na \*Manager\* e mapeando a resposta da \*Certa\* para documentos não estruturados ([00:12:24](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.u8dd9zjkz7wq)). O mapeamento das respostas é crucial para o time de \*Fraud Risk\* saber quais campos retornarão da \*Certa\* e considerá-los em suas políticas ([00:13:35](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.vzm1ct67zkk)).
  - **Solicitação de Remarcação de Planning**: Thiago Lobo Da Silva solicitou a remarcação da reunião de \*planning\* de amanhã, que está marcada para as 14:00, devido a um compromisso inadiável de inglês. Gustavo Akira Uekita confirmou que a agenda de Gui estava livre às 15:00, e a equipe concordou em fazer a alteração para que todos pudessem participar, especialmente por ser importante para a visão futura e para conversas com o Produto ([00:14:44](https://docs.google.com/document/d/1DCMXKAmN7xIptYV_1D9K8B_jHwPzwTUdqLPkg4zUy7I/edit?ouid=108913238464406425154#heading=h.egjiy815p10b)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AsYLUNoGqJ8OEAgXPz5gDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 4 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bago.  
**Thiago Lobo Da Silva:** Bom dia. Beleza.  
**Gustavo Akira Uekita:** Beleza. É como foi sem final de semana?  
**Thiago Lobo Da Silva:** Tudo certo para aí. Feriadinho.  
**Gustavo Akira Uekita:** Tranquilo,  
**Thiago Lobo Da Silva:** Coisa  
**Gustavo Akira Uekita:** coisa boa.  
**Thiago Lobo Da Silva:** boa.  
**Gustavo Akira Uekita:** Nossa, mas tipo, tranquilidade essa semana. O Henrique tá de folga.  
**Thiago Lobo Da Silva:** Pois é.  
**Gustavo Akira Uekita:** O Henrique já, o Henrique já pegou assim feriado, uma semana de folgas, já emendou  
**Thiago Lobo Da Silva:** Verí.  
**Gustavo Akira Uekita:** bonito.  
**Thiago Lobo Da Silva:** Nossa.  
**Gustavo Akira Uekita:** Pessoal tá instalando o clot na minha máquina.  
**Thiago Lobo Da Silva:** Aí sim.  
**Gustavo Akira Uekita:** Só as coisas boas, cara.  
**Thiago Lobo Da Silva:** Só coisa boa. Segunda-feira começou  
**Gustavo Akira Uekita:** Segunda-feira começou. Boa.  
**Thiago Lobo Da Silva:** boa.  
**Gustavo Akira Uekita:** Aí eu já já praticamente term já terminei o spike do rate limite. Só tô reescrevendo, só tô terminando de escrever as tarefas.  
   
 

### 00:03:01

   
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** É, é, deve algumas tarefinhas aqui, mas nada demais não. É só por causa que eu quis já implementar, tipo, ah, vai no como regra de fall mesmo, a gente sal as fotos mensais, fica mais fácil de modificar também.  
**Thiago Lobo Da Silva:** Boa.  
**Luiz Morais:** Bom dia. Bom dia, pessoal.  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Luiz, beleza?  
**Luiz Morais:** Beleza,  
**Gustavo Akira Uekita:** Qual foi o final de semana?  
**Luiz Morais:** rapaz.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Essa corrida aqui lava para cá, muita visita. E parente, minha esposa, depois meus parentes e acabou pedindo chegar sem o dia de trabalhar.  
**Gustavo Akira Uekita:** complicado. Caraca. Então, o feriado nem nem ajudou muito, Luiz.  
**Luiz Morais:** Muita correria,  
**Gustavo Akira Uekita:** Ai,  
**Luiz Morais:** muita vizinha.  
**Gustavo Akira Uekita:** caraca,  
**Luiz Morais:** É uma brincadeira. Esqueceu um pouquinho ainda, mas tava aquela foi puxado porque coincidiu,  
**Gustavo Akira Uekita:** aquela correria.  
**Luiz Morais:** cara.  
**Gustavo Akira Uekita:** Pelo menos teve feriado para ajudar nesses três dias,  
   
 

### 00:04:16

   
**Luiz Morais:** É o pessoal do interior da minha esposa,  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** hein? Meus parentes precisaram. Aí foi corrido,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** mas foi um dia bem atípico, foi engraçado. E vocês?  
**Gustavo Akira Uekita:** Ah, mas foi tranquilo  
**Thiago Lobo Da Silva:** Tudo certo. Eu tô eu tô me mudando de casa,  
**Gustavo Akira Uekita:** também.  
**Thiago Lobo Da Silva:** né? E aí esse esse final de semana eu já levei uma bastante coisa aí essa semana me mudo de vez. Mas, poxa, só o fato de já ter conseguido levar no carro algumas coisas já ajudou bastante bastante,  
**Luiz Morais:** Mudança também é correria, né?  
**Thiago Lobo Da Silva:** cara. correria assim, eh, eu vou me casar esse ano, né? E aí a gente tá só começando,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Aí a tá só começando.  
**Thiago Lobo Da Silva:** cara. Não, graças a Deus que ela se envolve mais do que eu, assim, né? Mas aí a gente alugou esse apartamento,  
**Gustavo Akira Uekita:** Угуm.  
   
 

### 00:05:09

   
**Thiago Lobo Da Silva:** ela só vai depois do casamento, mas aí já vou me mudar antes. Ainda bem que eu tenho pouca coisa, cara. Casa do solteiro, né? Então é só o essencial mesmo. Então acho que vai ser mais tranquilo que que o normal  
**Gustavo Akira Uekita:** Ah, cara,  
**Thiago Lobo Da Silva:** assim.  
**Gustavo Akira Uekita:** eu eu me lembro quando eu me mudei para esse apartamento, me mudei sozinho também, né? Aí depois minha namorada veio, cara, no começo eu só tinha o que era necessário para sobreviver. Eh, era um sofá, cama, eu com uma mesa, uma cadeira e e os as coisas para viver,  
**Thiago Lobo Da Silva:** E já era.  
**Gustavo Akira Uekita:** né? Fogão talhar de  
**Luiz Morais:** assim.  
**Thiago Lobo Da Silva:** Não, solteiro, cara. É,  
**Gustavo Akira Uekita:** só o  
**Thiago Lobo Da Silva:** fal o necessário mesmo.  
**Gustavo Akira Uekita:** necessário.  
**Luiz Morais:** Cara, quando eu me mudei para São Paulo, aí eu fui na frente também e não tinha nem chuveiro, mano. Tava um frio danado. Eu tive que tomar banho uma bica.  
   
 

### 00:06:11

   
**Gustavo Akira Uekita:** Nossa.  
**Luiz Morais:** E aí eu eu tava montando equipe, tinha que fazer entrevista, aí tinha que ir numa agência para atrás de de de recrutar o pessoal e tudo e eu tinha que tocar algumas coisas. E aí eu corria tão grande que eu não consegui nem comprar chuveiro. Ainda tomei banho uns dois dias. Na be ainda, mano.  
**Gustavo Akira Uekita:** Tomar  
**Thiago Lobo Da Silva:** Cara, quando quando eu me mudei, eu mudei as coisas, por exemplo, com a casa da minha mãe, né, tipo cama, essas mesa tudo.  
**Gustavo Akira Uekita:** S.  
**Thiago Lobo Da Silva:** Só que eu tava presencial, tipo, era três vezes presencial na semana, tinha que ficar aqui. Aí eu comprei um colchão na decátula, assim, aqueles colchão de ar, tá ligado, mano? Dormi, dormi uma semana e meia naquele colchão,  
**Luiz Morais:** Ah, já dormi assim  
**Thiago Lobo Da Silva:** velho. p\*\*\* que negócio ruim,  
**Luiz Morais:** também.  
**Thiago Lobo Da Silva:** cara. Mas, mas foi necessário,  
**Gustavo Akira Uekita:** Ah. É,  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** é, quando a gente é, quando é casa, quando é apartamento solteiro,  
   
 

### 00:07:03

   
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** cara, a gente só vive com o que eu,  
**Thiago Lobo Da Silva:** Somente é necessário para sobreviver,  
**Gustavo Akira Uekita:** é dormir,  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** acordar e ter o que cozinhar. De resto,  
**Luiz Morais:** achava que tava limpinho,  
**Gustavo Akira Uekita:** vai.  
**Luiz Morais:** mas minha esposa chegou lá, achou até tá sujeira.  
**Gustavo Akira Uekita:** Nossa,  
**Thiago Lobo Da Silva:** Tem essa também, né? Não,  
**Gustavo Akira Uekita:** nossa senhora.  
**Thiago Lobo Da Silva:** mas tá, mas tá limpo, cara. Que isso? Não,  
**Gustavo Akira Uekita:** Você só tá ignorando a  
**Thiago Lobo Da Silva:** não tá limpo.  
**Gustavo Akira Uekita:** sujeira.  
**Thiago Lobo Da Silva:** Exatamente.  
**Gustavo Akira Uekita:** A, bora começar desde pessoal, já tem uns 8 minutos.  
**Thiago Lobo Da Silva:** Bora lá,  
**Luiz Morais:** Bora  
**Gustavo Akira Uekita:** Vou aqui compartilhar a tela aqui rapidinho.  
**Thiago Lobo Da Silva:** meu.  
**Gustavo Akira Uekita:** Vocês estão vendo minha tela?  
**Luiz Morais:** sim.  
**Gustavo Akira Uekita:** Boa, boa, boa. Começando da direita para a esquerda,  
**Thiago Lobo Da Silva:** Boa.  
   
 

### 00:07:55

   
**Thiago Lobo Da Silva:** Esse daí eu eu consegui resolver, né? Mas ele,  
**Gustavo Akira Uekita:** Thago.  
**Thiago Lobo Da Silva:** bom, esse analyze volta 200, tá tudo certo. Era, era o moque lá do hardcodage, mas a biometria da Único continua dando. No final lá ele disse que tem algum problema em na análise da  
**Gustavo Akira Uekita:** Nada.  
**Thiago Lobo Da Silva:** Isso aí. Eu vou criar uma outra tesca para não ficar nessa muito grande, ficar levando tempo. Eu vou escrever ela agora minha mesmo, mas o PR tá aberto lá. Aí a gente já resolve isso na live e depois continua a investigação aqui. Beleza?  
**Luiz Morais:** É bom até pro troput lá,  
**Gustavo Akira Uekita:** Ba,  
**Luiz Morais:** porque senão você tá fazendo duas tes no Troput contra  
**Thiago Lobo Da Silva:** É boa. Isso daí. Beleza,  
**Luiz Morais:** medalha.  
**Thiago Lobo Da Silva:** gente. Ч.  
**Gustavo Akira Uekita:** Thaago.  
**Luiz Morais:** Sexta, eu terminei o Spike, escrevi todas as tescas, eh, já publiquei o Spike, né? Dá para visualizar próximo do último lá da do ID Wall, se não me engano.  
   
 

### 00:09:00

   
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** eu deixei ainda uma tag de draft porque era até eu colocar o link aí, mas tiver colocando, depois coloco. Ainda mantive uma tag de draft porque tô fazendo uma última revisão, mas consigo fazer terminar ainda antes da do horário da play tá marcado para 4:30. Eu vi que eh vocês aqui e Érica já confirmaram também. E resumo, é  
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** É, eu ainda não li o Spike, mas  
**Luiz Morais:** Pelei domingo látificada  
**Gustavo Akira Uekita:** qualquer meio difícil, mas assim, a quando der tempo eu dou uma lida assim, sem problemas. Ah, do Gui, eu ele ele ainda tá esperando a gente fazer as verificações, tá, pessoal? Eu já dei uma olhada no no na documentação, coloquei alguns comentários. Eh, se der tempo, por favor, de uma olhada, verifique se ainda falta alguma coisa, se concordo com meus comentários também. Mas no geral dessa parte é isso. Eh, da minha parte eu já terminei os testes em station da CAP, tá tudo certinho, tá funcionando. Em relação a em relação a problemas possíveis, já mei praticamente todos, então acredito que a gente possa ir pra produção, mas não tem ninguém que vai usar.  
   
 

### 00:10:27

   
**Luiz Morais:** vai criar um relatóiozinho como aquele que a gente tava criando dos SDKs.  
**Gustavo Akira Uekita:** Ah, não, não dá certo por causa que tecnicamente não tem SDK. É, é que não tem SDK mesmo. Tipo, eu posso até fazer um relatório no mesmo  
**Luiz Morais:** deixar pelo menos alguma coisa aí na tesca,  
**Gustavo Akira Uekita:** formato.  
**Luiz Morais:** só pra gente ver aquela questão do do dos créditos, o fluxo do caso de teste, coisa mais para quando alguém for replicar.  
**Gustavo Akira Uekita:** Ah, ah, não. Sim, sim, sim, sim. É,  
**Luiz Morais:** Quando tiver DK,  
**Gustavo Akira Uekita:** eu é quando tiver o SDK,  
**Luiz Morais:** a gente faz o outro.  
**Gustavo Akira Uekita:** a gente faz o outro, mas tipo assim, eu vou deixar um documentozinho só para colocar os testes. Mas assim, pessoal, se vocês puderem, por favor, também dar uma olhada nos nas documentações que eu criei já em relação aos testes em stage, como dar um template na certa.  
**Luiz Morais:** Tá aí, né?  
**Gustavo Akira Uekita:** Vixe.  
**Luiz Morais:** Nossa,  
**Gustavo Akira Uekita:** Então, eu já criei algumas documentaçõezinhas. Eu vou criar essa só a última, só para exemplificar como testar,  
   
 

### 00:11:19

   
**Luiz Morais:** boa.  
**Gustavo Akira Uekita:** mas acho que eu vou colocar dentro dessas testes em stage, mas tecnicamente é a mesma coisa que um document manager,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** tá?  
**Luiz Morais:** já até já colocou o que eu tava imaginando aí, mas fazer um resumo bem chutinho só do caso de teste, acho que já fica top.  
**Gustavo Akira Uekita:** Boa. Aí eu só vou colocar o o diagrama só, tipo, ah, criou uma manager, vai paraa certa, volta e o resultado é salvo. É só isso que eu vou fazer,  
**Thiago Lobo Da Silva:** Да.  
**Gustavo Akira Uekita:** mas é só para exemplificar mesmo. Ã, em relação a esse spike aqui do controle da cota de biometria, também já tô terminando, tô escrevendo as as só tô detalhando as últimas tarefas. Eh, não vai sair muito do que a gente tava conversando, tá? Sobre regra de fallback, etc. Só, eu só dei uma ideia ali de colocar no banco para ficar um pouquinho mais fácil de mudar e a gente não ficar dependente de Fly Smith também, porque o Henrique tem pavor de ficar muito dependente. E, tipo, como é uma coisa que vai ficar por muito tempo, né?  
   
 

### 00:12:24

   
**Gustavo Akira Uekita:** As cotas são realmente uma regra de negócio? Nossa.  
**Luiz Morais:** A gente vai ter que consultar também o alguma coisa para assistir,  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Então, por isso que eu já tô colocando mais coisas no banco,  
**Luiz Morais:** Eu só tava pensando em fazer manual.  
**Gustavo Akira Uekita:** já tô fazendo nem o p quando eu vi flexif, eu tava ouvindo o pessoal falando de flex, falei: "Não, gente, vamos fazer, vamos fazer no no banco mesmo. Ninguém  
**Luiz Morais:** Vai voltar o spike,  
**Gustavo Akira Uekita:** vamos não  
**Luiz Morais:** o sniper fica manual lá olhando. M.  
**Gustavo Akira Uekita:** sai fora aí. Mas é isso, eu já tô terminando essa parte, já deixei vários exemplos no Spike, então quando vocês verem alguma coisa que vocês não ach não acham muito correto, vocês podem lá comentar quando eu publicar ele. Eu acho que eu publico até hoje à tarde. Eh, mas no geral é isso, pessoal. Aí depois as próximas tarefas seriam os o spike de orquestrador de provides para documentoscopia, né, que são as tarefas que a gente vai ter para adaptar o nosso orquestrador para a documentoscopia, tanto a manager quanto a digital, tá?  
   
 

### 00:13:35

   
**Gustavo Akira Uekita:** Mas a digital vocês nem precisam preocupar tanto, se preocupem mais com a M. E mapear e documentar resposta dar certo para documentoscopia an documentos não estruturados, que eh o que que acontece na certa a gente só tem uma requisição para eles que é a transactions, só que as respostas mudam. Então, só pra gente mapear essa os os campos e também pra gente falar pro time de fraud risk, por causa que time de frud risk precisa saber quais campos retornam dar certo para eles levarem em consideração lá na política. Beleza?  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Boa. Algum p dele, pessoal?  
**Luiz Morais:** Só comentar  
**Thiago Lobo Da Silva:** Eu tenho Não,  
**Luiz Morais:** mesmo.  
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** pode falar que o meu é de agenda. Pode, pode  
**Luiz Morais:** Então, meu é rápido.  
**Thiago Lobo Da Silva:** mandar.  
**Luiz Morais:** Só o comentário mesmo que eu não coloquei o o Spike paraa revisão aí porque o Gui tá falou que tá pressionando ele pelo prazo e aí melhor a gente já conversar  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** lá, já tentar estimar os pontos das tescas e ver se tiver algum ponto para que vocês queiram comentar.  
   
 

### 00:14:44

   
**Luiz Morais:** A gente já estima já como margem lá para falar com o Thiago para ele já tentar passar algum estimativo lá pro pessoal.  
**Gustavo Akira Uekita:** Ah, beleza. A gente já faz isso com G direto e fica mais fácil.  
**Thiago Lobo Da Silva:** Beleza. O meu é sobre agenda, pessoal. Amanhã a gente tem a plan às 2 horas, certo?  
**Gustavo Akira Uekita:** É certo.  
**Thiago Lobo Da Silva:** Eh, se for possível, eu queria gostaria de remarcar porque eu tenho inglês agendado na mesma hora,  
**Gustavo Akira Uekita:** Так.  
**Thiago Lobo Da Silva:** mas aí é uma coisa, né, que eu não não consegui remarcar mesmo, mas aí eu vejo depois, mas se tiver disponível para todos que foram participar aí alterar a  
**Luiz Morais:** Por mim,  
**Thiago Lobo Da Silva:** agenda.  
**Luiz Morais:** bem tranquilo. Acho que é bom falar com o Gui, acho que ele que vai tocar mais essa parte aí, né?  
**Gustavo Akira Uekita:** Угу.  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** essencial que ele esteja, mas por muito bem tranquilo.  
**Gustavo Akira Uekita:** que eu tô vendo a agenda do Gui, eh, não tem nada marcado paraas três, então acho que daria pra gente mudar.  
**Thiago Lobo Da Silva:** Beleza, já vou falar com ele aqui, então.  
   
 

### 00:15:48

   
**Gustavo Akira Uekita:** Eh, porque por mim tudo bem a gente mudança sem problemas,  
**Thiago Lobo Da Silva:** Obrigado.  
**Gustavo Akira Uekita:** que a plan em si é mais pra gente ter visão de futuro, né? A gente sabe as coisas que a gente tá fazendo agora.  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Então acho que é bom todo mundo, tá? Principalmente que a gente deve principalmente conversar com o produto. Eh, e também a pessoa que tem mais a agenda mais quebrada da não tá dessa semana, que é o Henrique.  
**Thiago Lobo Da Silva:** Exatamente.  
**Gustavo Akira Uekita:** Tá menos mal.  
**Thiago Lobo Da Silva:** Exatamente. Não, perfeito. Obrigado, pessoal.  
**Gustavo Akira Uekita:** Beleza. Ah, beleza, pessoal. Eh, a gente tem uma agenda agora de, né, daqui a uma horinha.  
**Thiago Lobo Da Silva:** Uhum. Nos vemos em breve,  
**Gustavo Akira Uekita:** E é isso.  
**Thiago Lobo Da Silva:** então.  
**Gustavo Akira Uekita:** Nos vemos em breve. E quanto e o seu spike já tá liberado,  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Luiz, pra gente fazer a revisão?  
   
 

### 00:16:45

   
**Gustavo Akira Uekita:** É que eu não entendi no final.  
**Luiz Morais:** Não, se quiser já dá uma olhada lá. Tá como eu coloquei draft, mas eu vou até tirar. Já pode olhar lá.  
**Gustavo Akira Uekita:** Beleza. É, é, é, é só uma questão de saber mesmo,  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** porque aí já tem a o refining hoje, né, às  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** 4:30.  
**Luiz Morais:** Vou tirar o draft aqui, já fazer revisão. Eu tô, na verdade, dando uma repassada mais para refinar alguns pontos de clareza mesmo, de alguma coisa que tá redundante, dá uma enxugada, mas o escopo principal já fiz, é só para deixar documentado de uma forma mais refinada,  
**Gustavo Akira Uekita:** Boa,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** boa. É só para, é só para saber mesmo.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** A gente já viu o Spike  
**Luiz Morais:** Se vocês se vocês quiserem adiantar já algum comentário,  
**Gustavo Akira Uekita:** já.  
**Luiz Morais:** alguma coisa, aí já tá bom, porque eu já até o refine lá corro  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** atrás.  
**Gustavo Akira Uekita:** É isso, pessoal. Valeu. Um bom trabalho. Uma ótima semana pra gente. Até mais.  
**Thiago Lobo Da Silva:** Até mais,  
**Luiz Morais:** Valeu,  
**Thiago Lobo Da Silva:** pessoal.  
**Luiz Morais:** pessoal. Até mais. Até mais. M.  
   
 

### A transcrição foi encerrada após 00:17:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr