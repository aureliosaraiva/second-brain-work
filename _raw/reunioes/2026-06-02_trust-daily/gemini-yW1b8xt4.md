# ð Observações  

 jun. 2, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MDJUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?usp=drive_web&tab=t.nl54o1jixe4w) 

  
  

### Resumo

Reunião de alinhamento técnico abordou estratégias de desenvolvimento, padronização de componentes e integração de novos provedores.  
  
**Estratégias de desenvolvimento técnico**  
A equipe adotou planos de ação divididos por serviço para facilitar execuções paralelas. Testes automatizados foram discutidos priorizando ferramentas locais para mitigar erros de agentes.  
  
**Alinhamento de produtos e componentes**  
Foram revisados o status do orquestrador de eventos e a resiliência dos serviços. Decidiu-se implementar a configuração da Único como contingência exclusiva para ambientes Web.  
  
**Padronização e ajustes operacionais**  
Identificou-se uma inconsistência visual na tela de introdução de componentes. O planejamento da retrospectiva foi revisado devido ao feriado, visando manter a continuidade das entregas.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Thiago Lobo Da Silva\] Mapear tarefa: Mapear e documentar a resposta da tarefa sem contexto no grupo e confirmar sua existência com Henrique.
  - \[Thiago Lobo Da Silva\] Abrir PR: Abrir PR da tarefa 2798 e abrir a thread no grupo após o retorno do dermatologista.
  - \[Luiz Morais\] Verificar layout: Verificar se já existe solução para o comportamento do botão no footer no layout base antes de prosseguir com a padronização.
  - \[Gustavo Akira Uekita\] Adicionar contingência: Criar um card para adicionar o Unico como contingência para os fluxos de auto no orquestrador.
  - \[Henrique Luiz Sousa\] Reagendar retrospectiva: Revisar a agenda para decidir se a reunião de retrospectiva será movida para quarta ou sexta.

  
  

### Detalhes

  - **Participação no Racaton**: Thiago Lobo Da Silva confirmou a intenção de participar do Racaton, mencionando que o time está sendo formado. Foi discutido que o evento ocorrerá em duas modalidades: uma presencial, que já está com as inscrições fechadas, e uma remota, que ainda será aberta, permitindo a participação de quem não está no local ([00:00:00](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.yb9hfue89ys4)).
  - **Divisão dos Planos de Ação**: Gustavo Akira Uekita apresentou quatro planos de ação distintos, um para cada serviço que necessita de alterações: Trust, Document, Customer Journey Widget e Customer Journey. O objetivo dessa divisão é facilitar a execução paralela e o monitoramento das dependências entre os serviços, superando a complexidade de realizar um "big bang" com todos os SDKs em um único pull request, como feito anteriormente com o BFF ([00:01:08](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.5fla9q47ufpe)).
  - **Estratégia de Testes Automatizados**: Luiz Morais e Gustavo Akira Uekita debateram a implementação de testes usando agentes e automação. Foi sugerida a utilização de ferramentas para rodar localmente, com cautela na adoção de agentes para realizar commits, dado que ainda cometem erros. Alternativas discutidas incluem rodar fluxos automatizados no "auto pike" ou instalar o Cloud no pod, embora a opção de "docker in docker" tenha limitações técnicas ([00:02:46](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.sbotbqyujfaf)).
  - **Atualizações de Produto e Encaminhamentos de Thiago Lobo Da Silva**: Thiago Lobo Da Silva informou que o trabalho no produto de Document foi concluído e que está avaliando as implementações feitas pelo Cloud. Thiago Lobo Da Silva solicitou ajuda para entender melhor uma tarefa de documentação de resposta, cujo contexto não está claro na tarefa, e combinaram de verificar com Henrique Luiz Sousa. Thiago Lobo Da Silva precisou sair mais cedo para uma consulta médica, mas se comprometeu a abrir o pull request 2798 e a thread de contexto após retornar ([00:05:54](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.czuq4snh9e57)).
  - **Status do Desenvolvimento e Testes de Biometria e Documentoscopia**: Luiz Morais relatou a conclusão dos pull requests para o widget de biometria e o início dos testes locais, que exigem configurações específicas de tokens. Para os serviços de documentoscopia, Luiz Morais mencionou que estão na fila e que um erro recente ocorreu devido à aprovação indevida de um pull request em rascunho. O problema foi identificado e resolvido, não afetando o orquestrador nem o widget ([00:07:37](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.1cxn1cpsftou)).
  - **Atualizações do Componente de Resiliência e Eventos**: Gustavo Akira Uekita finalizou o plano de ação para o componente de resiliência e aguarda a revisão de Luiz Morais para descrever as tarefas. Em relação aos eventos de Trust, Gustavo Akira Uekita aguarda a revisão do pull request por Renato para seguir com a publicação. Foi confirmado que, após essas subidas, o time de decisão terá os atributos necessários para consumo, e novos cartões de documentação e melhorias futuras serão criados ([00:10:28](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.n37wo9ddz2t9)).
  - **Padronização da Tela de Introdução**: Erika Miwa Takahama identificou uma inconsistência no botão de início da tela de introdução dos componentes de documentoscopia e biometria, que não está fixo no rodapé como nos demais componentes. Foi criada uma tarefa separada para essa padronização. Luiz Morais pontuou que é necessário verificar se já existe uma padronização no "base layout" antes de implementar, para evitar conflitos de estilo, e que essa verificação será feita até a próxima reunião diária ([00:11:52](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.d1nwjik3ka76)).
  - **Cobertura de Erros e Contingência no Orquestrador**: Henrique Luiz Sousa questionou o status do orquestrador de provider, especificamente sobre a cobertura de erros e contingência. Gustavo Akira Uekita esclareceu que a tarefa já havia sido implementada, capturando exceções (throwables além das exceptions do Java), garantindo que o orquestrador funcione de forma agnóstica para novos provedores. O problema anterior de não captura de falhas foi identificado como uma questão de tratamento de exceções ([00:14:04](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.1tfnwknngrh5)).
  - **Adição da Único como Contingência para Auto**: Henrique Luiz Sousa solicitou a inclusão da Único como contingência para os serviços de "Auto", seguindo a atualização da política do time de fraude. Gustavo Akira Uekita confirmou que a implementação exige a criação de um objeto de configuração no orquestrador via chamada POST. O time concordou em abrir um cartão para realizar essa configuração, restringindo a aplicação aos ambientes Web, não ao aplicativo ([00:16:06](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.guwlsprdwbqg)).
  - **Agendamento da Retrospectiva e Feriado**: O time discutiu o agendamento da reunião de retrospectiva, que cairia no feriado de quinta-feira, dia 4. Henrique Luiz Sousa avaliará a agenda para verificar a possibilidade de mover a reunião para quarta-feira ou para a semana seguinte. Além disso, foi discutida a política de emendas de feriados, com Henrique Luiz Sousa esclarecendo que é possível combinar emendas desde que haja compensação de horas e que a equipe não fique totalmente ausente ([00:17:11](https://docs.google.com/document/d/1IxDqBgFiG2eIFRLkM7a4WcVartRGSaF2vSeyW1b8xt4/edit?ouid=108913238464406425154#heading=h.tliuv3fwdqdk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xOwaKAiavn1Y0iGYdgp7DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 2 de jun. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Erika Miwa Takahama:** Bom dia.  
**Thiago Lobo Da Silva:** Olá, bom dia.  
**Erika Miwa Takahama:** Tudo bom?  
**Thiago Lobo Da Silva:** Tudo beleza? E  
**Erika Miwa Takahama:** Tudo bem.  
**Thiago Lobo Da Silva:** aí,  
**Erika Miwa Takahama:** Você me perguntou do Racaton lá se você vai participar.  
**Thiago Lobo Da Silva:** cara? Acho que eu vou. Falta uma pessoa, mas eu acho que a gente tá fechando o time aqui,  
**Erika Miwa Takahama:** Entendi.  
**Thiago Lobo Da Silva:** né, realmente.  
**Erika Miwa Takahama:** Tem bastante gente.  
**Thiago Lobo Da Silva:** Ã, oi,  
**Erika Miwa Takahama:** Tem bastante gente inscrita.  
**Thiago Lobo Da Silva:** eu não sei. Eles fecharam a primeira já que vai ser presencial na semana que vem e pro próximo remoto eles nem abriram, na verdade,  
**Erika Miwa Takahama:** Ah,  
**Thiago Lobo Da Silva:** mas Aham.  
**Erika Miwa Takahama:** tá. Vai fazer duas rodadas.  
**Thiago Lobo Da Silva:** uma presencial só com o pessoal do in person e outra remota para  
**Erika Miwa Takahama:** Entendi.  
**Thiago Lobo Da Silva:** todos.  
**Erika Miwa Takahama:** Eu pensei que ia ter só um na semana que vem.  
**Thiago Lobo Da Silva:** Não vai ser algumas  
**Erika Miwa Takahama:** Que legal que eles estão fazendo remoto também, porque eu achei injustiça também para fazer pro presencial.  
   
 

### 00:01:08

   
**Thiago Lobo Da Silva:** exatamente. Tipo, só quem tava no inerson mesmo conseguiu escrever. Parece.  
**Gustavo Akira Uekita:** Bção.  
**Thiago Lobo Da Silva:** Bom dia,  
**Erika Miwa Takahama:** Bom dia,  
**Gustavo Akira Uekita:** No.  
**Erika Miwa Takahama:** Ja.  
**Luiz Morais:** Bom dia, pessoal.  
**Gustavo Akira Uekita:** Pis  
**Erika Miwa Takahama:** Bom dia, Yeah.  
**Luiz Morais:** Sim, comecei os testes ontem já. Aí já vai ficar mandando prints aí, a gente fazer outras coisas.  
**Gustavo Akira Uekita:** Aí eu mandei lá, você viu que eu mandei os quatro planos de ação?  
**Luiz Morais:** Ah, vi vou pouco vou tirar um tempo para dar uma leida nos quatro junto com o Claudinho.  
**Gustavo Akira Uekita:** Vai dividir em quatro para ficar mais fácil de paradisar.  
**Luiz Morais:** Aí não são quatro opções, são, no caso, vai ser os quatro, né?  
**Gustavo Akira Uekita:** Isso são quatro planos de ação para um para cada serviço que a gente vai ter que mudar.  
**Luiz Morais:** Ah, então vai poder ser vai ser possível paralisar, né?  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** Ah, legal.  
**Gustavo Akira Uekita:** Um ficou um plano de ação para trust, um para document, outro para customer jour widget e customer jour.  
**Luiz Morais:** Ah, massa, massa, massa.  
   
 

### 00:02:46

   
**Gustavo Akira Uekita:** Aí fica fica mais fácil de paradisar também, fica mais fácil de saber as dependências um entre outro.  
**Luiz Morais:** Uhum. É, nesse caso fica tranquilo. Como eu fiz, por exemplo, só do BFF, aí era bem complicado de paralelizar, porque basicamente cada pedaço que a gente levar, o próximo dependia dele.  
**Gustavo Akira Uekita:** e ia ficar  
**Luiz Morais:** E aí e também foi um big bang,  
**Gustavo Akira Uekita:** escalonando.  
**Luiz Morais:** por exemplo, todos os SDKs foram no só PR. É diferente,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** não dava para um trabalhar na SDK, no outro. Até dava, mas dessa forma eu avaleia que iria só aumentar mais tempo de PR. Já tá um sacrifício ali. Tô com todos os pés de documentoscopia na fila ainda.  
**Gustavo Akira Uekita:** Sim. Eu  
**Luiz Morais:** aquela trad lá que eu coloquei sobre o um ambiente pra gente isso.  
**Gustavo Akira Uekita:** vi nem, né?  
**Luiz Morais:** O Aurélia até sugeriu a questão de usar o loop, ele faz localmente, ele usa ele usa os agentes, mas a ideia é ir além da gente colocar vários agentes e, por exemplo, a princípio não não eles ficarem cometando nada low, talvez nem médium, porque eles ainda erram muito, né?  
   
 

### 00:04:28

   
**Gustavo Akira Uekita:** Eh, eh, teria que ver se a gente conseguiria um fazer algo mais tranquilo primeiro, né? tipo resolver isso mais tranquilas, porque eh não dá para confiar 100% que é que vai rodar disso assim, não.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** E Cai eu acho que precisa de E e Cai precisa de APQ,  
**Luiz Morais:** não teria que ser gradual.  
**Gustavo Akira Uekita:** né? Não sei.  
**Luiz Morais:** Não escutei o começo que você  
**Gustavo Akira Uekita:** Ou você ou para você fazer um via  
**Luiz Morais:** falou  
**Gustavo Akira Uekita:** Cis totalmente via totalmente automatizado.  
**Luiz Morais:** aí rodando no fluxo auto pike lá. Dá pra gente fazer também com a gente pode, por exemplo, instalar o cloud na no pod lá. e a gente mandar comandos para VM. E, por exemplo, no Open Code que eu tô usando,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** eu esqueci qual o do cloud, mas open code é open code run. Aí coloca o prompt e aí ele trabalha como se a gente tivesse dentro dele também, mas aí tem que fazer uma paradinha pro pode mandar comando para dentro da VM e aí você instala. Você pode colocar dentro, tu pode, só que fica doca em doca, ficaria limitado.  
   
 

### 00:05:54

   
**Luiz Morais:** Melhor.  
**Gustavo Akira Uekita:** Vou falar  
**Thiago Lobo Da Silva:** Pessoal,  
**Gustavo Akira Uekita:** Tá.  
**Thiago Lobo Da Silva:** eu só vou eh pode começar dele porque eu vou precisar sair um pouco mais cedo hoje.  
**Luiz Morais:** Ah, bora,  
**Thiago Lobo Da Silva:** tem uma uma consulta presencial aí.  
**Luiz Morais:** bora.  
**Gustavo Akira Uekita:** Oi.  
**Thiago Lobo Da Silva:** Se eu puder ser o primeiro aí rapidão, porque alguém pode compartilhar aí que  
**Gustavo Akira Uekita:** Pode ir, cara. Tem problemas.  
**Luiz Morais:** О.  
**Thiago Lobo Da Silva:** eu já sair mais cedo.  
**Gustavo Akira Uekita:** Eu eu compartilho aqui.  
**Thiago Lobo Da Silva:** Boa  
**Gustavo Akira Uekita:** Vocês estão vendo minha tela?  
**Thiago Lobo Da Silva:** agora sim.  
**Gustavo Akira Uekita:** Sim. Boa. Eh, vamos lá,  
**Thiago Lobo Da Silva:** Boa.  
**Gustavo Akira Uekita:** Thaago.  
**Thiago Lobo Da Silva:** A de Trust ali, adicionar na product de document. Essa esse tipo de produto, eu terminei aqui, tô só avaliando o que o Cloud fez, vê se faz sentido, mas foi bem tranquilo.  
**Gustavo Akira Uekita:** Hum.  
**Thiago Lobo Da Silva:** E já devo abrir o pé desse cara. O primeiro mapear, documentar resposta da Eu peguei, eu peguei os primeiros que estavam do ali, que não era do customer para não ter bloque com as tarefas do Luiz, tá?  
   
 

### 00:06:54

   
**Thiago Lobo Da Silva:** Essa piele documentar resposta da certa. Eu preciso entender mais o contexto disso aí.  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Não tem nada escrito na tesc, mas aí eu vou mandar no grupo lá hoje, ver se o Henrique criou essa tesque, mas se vocês souberem lá, aí vocês me ajudam,  
**Luiz Morais:** Eu  
**Thiago Lobo Da Silva:** porque eu não tenho muita muito tempo que  
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** fazer.  
**Gustavo Akira Uekita:** a gente entende essa tarefa. Na verdade, é uma grande dúvida para mim, pro Luiz também.  
**Thiago Lobo Da Silva:** Beleza. Não,  
**Luiz Morais:** até peguei e devolvi porque aí o Henrique tava de férias na época e todo mundo ficou com dúvida.  
**Thiago Lobo Da Silva:** mas  
**Luiz Morais:** É bom falar com ele  
**Thiago Lobo Da Silva:** não fechou. Vou falar com ele.  
**Gustavo Akira Uekita:** Ja.  
**Thiago Lobo Da Silva:** Aí eu abro a trad lá no no grupo. Aí todo mundo pega um pouco de contexto.  
**Luiz Morais:** mesmo.  
**Thiago Lobo Da Silva:** Mas aí chegando do eu vou dermatologista ali agora ver se minha calvista tem solução.  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** Por isso que eu preciso de presencial.  
   
 

### 00:07:37

   
**Thiago Lobo Da Silva:** Mas aí eu passo, quando eu chegar, eu abro o PR de da 2798 e abro essa trad, tá bom? Então,  
**Gustavo Akira Uekita:** Bom,  
**Thiago Lobo Da Silva:** valeu, pessoal. Tô saindo aqui, mais tarde a gente se fala aí. Obrigado.  
**Gustavo Akira Uekita:** valeu.  
**Luiz Morais:** Valeu,  
**Gustavo Akira Uekita:** Tchau.  
**Luiz Morais:** Thagão.  
**Gustavo Akira Uekita:** Eh, Luí.  
**Luiz Morais:** Pronto. Eh, como eu falei, se você descer aí vai gastar muito tempo falando. Então, para resumir, eh, fiz mais de todos os PR de Biometric Widit. E aí iniciei aqui o teste dele local, depois próxima etapa aí em stage. Espero que até o próxima dele aí já esteja rodando esteja. Eh, eh, é isso. Fora isso, só fiz revisões, revisões do Spike, revisões de PRs da Kira do Thago. Ah, aproveitar que Henrique entrou, voltar só uma palavrinha. Então, ontem terminei de fazer todos os mags de do edit de biometria. Eh, iniciei os testes, estou na fase de teste local aqui, repositório local, ele exige que a gente passe algumas configuraçõezinhas com jp, alguns tokens, etc.  
   
 

### 00:09:04

   
**Luiz Morais:** Aí tô fazendo isso aí e depois vou para os testes em stage. Até espero que até a próxima daily não tiver terminado teste, esteja pelo menos bem encaminhado. Ah, us documentoscopia, desculpe, doid documentos, documentoscopia, eh, estão na fila ainda. Passou o primeiro hoje. Eh, deu até um problema ontem, não sei se todos acompanharam aquela tradaram, mearam não, implantaram o último PR antes do edit dos PRs anteriores serem sido implantados e por isso deu erro porque não achou. É, mas não foi erro no edit nem no orquestrador, não. Então é isso, sem impedimentos.  
**Gustavo Akira Uekita:** Boa. É que literalmente foi um PR que era tava em draft, foi pr stage por causa da da Action lá. Alguém aprovou sem querer,  
**Luiz Morais:** É, eu pensei que tinha sido a pipe inicialmente,  
**Gustavo Akira Uekita:** provavelmente.  
**Luiz Morais:** mas depois deu para ver lá uma pessoa. Deve ter sido por  
**Gustavo Akira Uekita:** É, é normal. Às vezes acontece a pessoa assim confundir o PR que ele tá querer abrir a action.  
**Luiz Morais:** engano.  
**Gustavo Akira Uekita:** acontece. Importante é que a gente identificou e já resolveu emitir contracts poder testar o fluxo deles.  
   
 

### 00:10:28

   
**Gustavo Akira Uekita:** Ora, da minha parte, ontem eu fiz o plano de ação para para as atividades do componente residência da parte das telas. Eu só tô esperando o Luiz dar uma revisada para começar a descrever as tesques aqui. Em relação a tr events, o Luí e o Thiago já fizeram a revisão. Eu só não coloquei ainda em produção por causa que tá tendo a revisão ainda do do PR em events. Tá, o Renato colocou um comentário, eu respondi ele. Eh, no mais é isso, mas na parte de trust já tá tudo certo. Aí quando eu subir esses dois caras já vamos ter todos os atributos de evento pro time de decision em poder consumir.  
**Luiz Morais:** Nossa, tem um card de doc aquele é bom, né?  
**Gustavo Akira Uekita:** Doc, eu vou criar, mas vai ter sim,  
**Luiz Morais:** documentação.  
**Gustavo Akira Uekita:** mas tanto card de doc quanto de aquele aquele ponto que a gente comentou de verificar possíveis futuras melhorias,  
**Luiz Morais:** Boa. Eu já priorizar esse outro review aí também.  
**Gustavo Akira Uekita:** vai ter esses card.  
**Luiz Morais:** Cuidado dele.  
**Gustavo Akira Uekita:** É isso. Algum p dele, pessoal?  
**Erika Miwa Takahama:** Eh, eu tenho rápido.  
   
 

### 00:11:52

   
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** Falarica.  
**Erika Miwa Takahama:** ontem eu tava falando com o Luiz, eh, porque que rolou eh no componente de documentoscopia e biometria, eh, a gente tava revendo algumas telinhas lá do componente, testando algumas coisas e aí a gente percebeu que a o botão do filter, na verdade não é o botão do filter, né? o botão de começar na tela de introdução, ele não tá padronizado que nem os outros componentes que é fixo lá no footer. Aí eu dei uma perguntada pro Luís ontem, eh, se a gente tava na migração, né? já fez toda essa parte da da tela de introdução para pros widgets e aí ele me contou que sim, então eu criei uma tesque separada pra gente conseguir padronizar esse comportamento, tá, nessa tela de introdução dos nossos componentes, de deixar ele sempre fixo lá embaixo. Eh, não é urgente, por isso que eu criei uma tesque separada mesmo. A gente puxa quando a gente tiver um tempinho aí para fazer isso, tá?  
**Gustavo Akira Uekita:** Beleza. É, mas é, mas é bom a gente padronizar mesmo que as nossas telas de introdução, elas são, foram feitas muito na base do emprestamos um designer de outro  
   
 

### 00:13:02

   
**Erika Miwa Takahama:** Mas assim, de resto tá bem, tá bem igualzinho assim,  
**Gustavo Akira Uekita:** time.  
**Erika Miwa Takahama:** é só só o botão mesmo, o footer que tá diferente.  
**Luiz Morais:** Isso tem um trador.  
**Erika Miwa Takahama:** Ч.  
**Luiz Morais:** A gente na verdade precisa verificar primeiro se já tem algo sobre isso no B de layout, porque se tiver a gente precisa ver para não dar conflito com o nosso.  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** Eh, até a próxima dele já dá para ter essa visão aí. Eh, agora não deu ainda porque eu tô fazendo testes locais, como eu falei, mas teste de integração, configuração, que são as configuraçõezinhas que eu integrar, mas até a próxima dele a gente já vai conseguir visualizar e aí verificar melhor eh se a gente faz no nosso, se a gente faz no se já tem no basout, se precisa de alguma tração lá.  
**Erika Miwa Takahama:** Boa. É, teoricamente deveria ter, né? Porque todos os componentes ele já tá com o botão fixo embaixo assim no footer  
**Luiz Morais:** Tese sim,  
**Gustavo Akira Uekita:** Так.  
**Erika Miwa Takahama:** Ta.  
**Luiz Morais:** mas tem algumas diferenças independente de algum fluxo. Aí precisa ver como é que tá funcionando isso.  
   
 

### 00:14:04

   
**Gustavo Akira Uekita:** Boa, pessoal. Mais algum ponto?  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** eu tenho um ponto também.  
**Gustavo Akira Uekita:** fala  
**Henrique Luiz Sousa:** Eh, a gente,  
**Gustavo Akira Uekita:** aí.  
**Henrique Luiz Sousa:** eu, eu fechei a câmera aqui que eu acabei de derrubar café na minha mesa que eu tava mexendo aqui. Eh, mas eu queria ver com vocês sobre aquela questão do nosso orquestrador de provider. Eh, acho que a gente precisa pôr ela já para para rodar, né? Eh, tava faltando um end point lá para contingência e e talvez validar mais algum algum detalhe com os dois fornecedores, né?  
**Gustavo Akira Uekita:** Ah, o nosso orquestrador na teoria em biometria já tá em produção, né? já deveria estar funcionando. Ele tá emitindo os eventos tudo certinho. Agora que a gente fez a mudança lá que a gente pegou do transactions que a gente precisava.  
**Luiz Morais:** Mas acho que é essa daí. Não, essa essa que tá em cima aí. Cobertura de erros doquestrador aí, ó.  
**Gustavo Akira Uekita:** Minha teoria, eu acho que eu já tinha implementado essa tarefa,  
   
 

### 00:15:11

   
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** mas eu vou ver se vou ver se se foi em outra tarefa que eu incluí  
**Luiz Morais:** ver.  
**Gustavo Akira Uekita:** ou se eh se perder no meio do caminho,  
**Luiz Morais:** pedi pro Claudinho procurar, ele não achou. Aí eu coloquei, aí eu eu coloquei com alguns critérios de aceito para ficar agnóstico, evitar que tipo dois pontos ele com duas vezes, colocar num ponto que próxima vez já próximos provider já pegue por  
**Gustavo Akira Uekita:** Mhm.  
**Henrique Luiz Sousa:** Tá. Eh,  
**Luiz Morais:** osmose.  
**Henrique Luiz Sousa:** eu lembro que quando teve aquele último incidente do Serasa tava faltando aquele end point também. Isso aí foi adicionado.  
**Gustavo Akira Uekita:** Oi.  
**Luiz Morais:** Tu fez na tesque lá, né?  
**Gustavo Akira Uekita:** Da isso que eu que eu fiz aqui,  
**Henrique Luiz Sousa:** Foi,  
**Luiz Morais:** É porque ele fica vem por outro fluxo,  
**Gustavo Akira Uekita:** eu tinha feito teste e na verdade era por causa que a gente não  
**Luiz Morais:** né? Aí por isso não pegou  
**Henrique Luiz Sousa:** hum.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** tava considerando uma exception lá noá lá em Trus. A gente tava e é que tem dois tipos de exception, né, pessoal?  
   
 

### 00:16:06

   
**Gustavo Akira Uekita:** a gente tem as exceptions do Java mesmo e tem as throwbles. Aí como a gente tava considerando só as exceptions, tava dando throwable e não tava conseg a gente não tava capturando, mas agora que tá capturando tá tudo certinho.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** É só um problema de cat  
**Henrique Luiz Sousa:** Ah, beleza. Então, então tá bom. Eh,  
**Gustavo Akira Uekita:** mesmo.  
**Henrique Luiz Sousa:** era mais a preocupação mesmo se tinha algo pendente ainda, se faltava algum ponto. Eh, outro ponto, o time de fraude já atualizou, né, a política para alto. Então,  
**Gustavo Akira Uekita:** Угу.  
**Henrique Luiz Sousa:** eh, acho que a gente precisa adicionar a Único como contingência lá também, né, para para alto.  
**Gustavo Akira Uekita:** Sim,  
**Henrique Luiz Sousa:** Ela só tava no só tava para benefícios até então, né?  
**Gustavo Akira Uekita:** isso. A gente a gente tem que criar aquele aquele objeto. A gente tem que fazer a chamada lá pro objeto do vendor root em rules.  
**Henrique Luiz Sousa:** Uhum. Tá.  
**Gustavo Akira Uekita:** R.  
**Henrique Luiz Sousa:** Isso, isso dentro do orquestrador, né?  
   
 

### 00:17:11

   
**Gustavo Akira Uekita:** Ah, isso dentro.  
**Henrique Luiz Sousa:** Nas configurações do orquestrador,  
**Gustavo Akira Uekita:** Isso. A gente manda um,  
**Henrique Luiz Sousa:** certo?  
**Gustavo Akira Uekita:** a gente manda uma chamada lá com post pra gente criar as  
**Henrique Luiz Sousa:** Ah, beleza. Tá.  
**Gustavo Akira Uekita:** configurações.  
**Henrique Luiz Sousa:** Vocês vocês podem eh abrir um card para fazer isso, por favor? A gente já adicionar para todas as os de auto que são web,  
**Gustavo Akira Uekita:** É isso.  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** Esse não vamos adicionar pro pro app porque senão  
**Henrique Luiz Sousa:** Uhum. Tá bom, gente. Beleza. Era era isso que eu que eu estava preocupado para  
**Gustavo Akira Uekita:** Beleza. Ah,  
**Henrique Luiz Sousa:** hoje.  
**Gustavo Akira Uekita:** tem um ponto só para É uma pergunta mais para Henrique mesmo. A nossa retro caiu dia 4, essa quinta, né, que é  
**Henrique Luiz Sousa:** E vocês estão pensando em folgar na quinta e em não trabalhar?  
**Gustavo Akira Uekita:** feriado.  
**Henrique Luiz Sousa:** Tô brincando. Vou revisar aqui. Vou tirar tudo que tá na  
   
 

### 00:18:13

   
**Gustavo Akira Uekita:** Ah,  
**Henrique Luiz Sousa:** quinta  
**Gustavo Akira Uekita:** não. Eu só ia perguntar se a gente trazia mais para trazia paraa quarta ou se a gente mandava mandava paraa  
**Henrique Luiz Sousa:** próxima semana.  
**Gustavo Akira Uekita:** sexta paraa semana.  
**Henrique Luiz Sousa:** É, é. Eu vou dar uma olhada na agenda aqui.  
**Gustavo Akira Uekita:** Beleza.  
**Henrique Luiz Sousa:** A, a minha agenda tá caótica como sempre, né? Mas eu vou, talvez eu movem, tá? Pra gente conversar. Boa. Fala aí, Luiz.  
**Luiz Morais:** Fala nisso, me tira uma dúvida. Eh, naquele calendáriozinho tem emenda aí,  
**Gustavo Akira Uekita:** Yeah.  
**Luiz Morais:** se eu não me engano, foi o Gu que falou que só tem direito a uma emenda por ano,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** a emenda a gente vai combinando ali com e quando tem banco de horas, né, alguma hora que que já fez além ou se de repente alguém quiser do time emendar, a gente combina para pagar depois também para pagar a essas horas aí. Só a gente só não pode ficar com todo mundo off, né?  
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Alguém tem que tá tá por aí. Mas aí o que que a gente pode fazer? A gente pode ir combinando assim na nas próximas, né? Um emenda agora, outro emenda nas outras. Eh, eu nem preciso dar até uma revisada se tem mais emendas ainda,  
**Luiz Morais:** Esqueci  
**Henrique Luiz Sousa:** né, pro daqui pro fim do ano. Mas a gente é,  
**Luiz Morais:** tem bastante,  
**Henrique Luiz Sousa:** a gente consegue ir combinando,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** né, essas emendas, mas pagando a hora, as horas depois.  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** Boa.  
**Luiz Morais:** Valeu.  
**Henrique Luiz Sousa:** Beleza, então gente,  
**Gustavo Akira Uekita:** Valeu, pessoal. Bom almoço.  
**Henrique Luiz Sousa:** valeu.  
**Erika Miwa Takahama:** Valeu, gente.  
**Gustavo Akira Uekita:** Bom trabalho para vocês.  
**Henrique Luiz Sousa:** Valeu,  
**Luiz Morais:** Valeu, pessoal.  
**Henrique Luiz Sousa:** gente.  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:19:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr