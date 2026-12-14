# ð Observações  

 mai. 5, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MDVUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?usp=drive_web&tab=t.sqclmlwecsra) 

  
  

### Resumo

Revisão do refinamento de tarefas e status de incidentes com planejamento de migração tecnológica e priorização.  
  
**Refinamento e status atual**  
A equipe revisou o longo refinamento de 36 tarefas e o progresso das revisões de código pendentes.  
  
**Resiliência do Hermes e migração**  
Foi confirmada a resiliência do Hermes com filas de mensagens e definida a futura migração para Íris.  
  
**Priorização e definição técnica**  
A tarefa de adicionar tipos de documentos foi priorizada e definida a nomenclatura da apólice congênere.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Revisar Comentários: Avaliar comentários feitos no PR. Sugerir mudanças conforme necessário.
  - \[Gustavo Akira Uekita\] Criar Card: Inserir card para verificar garantia de resposta do Hermes. Garantir reconhecimento da mensagem pelo Hermes antes do ciclo.
  - \[Gustavo Akira Uekita\] Verificar Backlog: Checar backlog referente à migração para Iris. Criar tarefa de migração se ausente.
  - \[Guilherme Malinski\] Alinhar Planning: Discutir itens pendentes sobre link e o mapeamento do refinamento na próxima planning. Definir time para execução de cada item.
  - \[Gustavo Akira Uekita\] Iniciar Tarefa: Puxar a tarefa para adição de novos grupos e tipos. Começar imediatamente o trabalho de implementação.

  
  

### Detalhes

  - **Discussão Sobre o Refinamento de Tarefas**: O grupo discutiu o longo refinamento de tarefas realizado na véspera, que durou até aproximadamente 6:20 da noite ([00:02:34](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.akm91ltoyiiy)). Foi observado que o refinamento foi extenso devido ao grande volume de trabalho, totalizando 34 ou 36 tarefas, abrangendo biometria e documentoscopia para cada geometria. A equipe considerou que a rapidez foi surpreendente, dada a quantidade de tarefas ([00:03:39](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.kqofy0913vc0)) ([00:17:27](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.4bv1sacisdh9)).
  - **Atualização do Code Review e Documentação**: Gustavo Akira Uekita informou que Thiago estava finalizando o \*code review\*, e que ele já havia feito comentários no \*Pull Request\*. Luiz Morais mencionou ter concluído a última revisão do Spike e começou a tarefa de mapear e documentar as respostas do serviço para documentoscopia e análise de documentos não estruturados, esperando concluí-la até o final do dia ([00:04:50](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.v24lq22topy5)). Guilherme Malinski comunicou que terminou uma tarefa, que agora está pronta para ser marcada como "Done" ([00:06:19](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.slrw0adq8ltf)).
  - **Status das Tarefas de Gustavo Akira Uekita e Incidentes**: Gustavo Akira Uekita mencionou que estava aguardando a revisão da equipe em suas documentações e que havia finalizado o controle de cota de biometria ([00:06:19](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.slrw0adq8ltf)). Ele também detalhou um incidente ocorrido em relação à biometria via WhatsApp, onde o Hermes não conseguiu enviar mensagens devido a um erro interno. Ele também redirecionou um problema em \*staging\* de documentoscopia para a equipe de \*Components\*, pois não era mais responsabilidade deles ([00:07:25](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.nehkxjpc56e0)).
  - **Análise de Resiliência do Hermes e Plano Futuro para Íris**: Foi confirmado que o Hermes tem resiliência com \*retry\* e \*DLQ\* (Dead Letter Queue), garantindo que não houve perda de dados no incidente, apenas degradação de experiência ([00:07:25](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.nehkxjpc56e0)). A migração para a Íris é um tema para evolução futura, pois a Íris é o novo padrão para substituir o Hermes, que se tornará legado. Embora a Íris não tenha todas as funções necessárias atualmente e não haja um prazo de migração, um card será criado para garantir a verificação da resposta e do reconhecimento das mensagens pelo Hermes ([00:08:37](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.mon1v4yssp35)).
  - **Uso Atual do Hermes no Processo de Biometria**: O Hermes é usado atualmente para o envio de SMS e WhatsApps para a biometria, o que é transparente para a BU (Business Unit). A BU solicita uma biometria via, e a equipe decide se envia por SMS ou WhatsApp ([00:10:40](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.cuidbig23ucd)). A equipe também planeja usar um sistema semelhante para documentoscopia via link, possivelmente combinando biometria e documentoscopia em um único link ([00:11:23](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.avjrqpl32xzf)).
  - **Alinhamento sobre Tópicos Futuros de Spike e Planning**: Foi decidido que a discussão sobre o link de documentoscopia e outros assuntos relacionados ao \*Spike\* seria abordada na \*Planning\* para estimativas e definição de prazos e critérios ([00:12:18](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.ba085gl9dbge)). Guilherme Malinski concordou, afirmando que alinharia o que foi mapeado no refinamento para entender o cronograma de trabalho ([00:13:21](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.29dls4jctdb2)).
  - **Prioridade para Adição de Novos Grupos e Tipos de Documentos**: Gustavo Akira Uekita perguntou sobre a prioridade da tarefa de adicionar novos grupos e tipos de documentos, e Guilherme Malinski indicou que ela é prioritária para desbloquear o lado da outra equipe. Luiz Morais confirmou que a estrutura necessária já está pronta e que a pendência era apenas uma definição de tipo, como para a 'apólice congênere' ([00:13:21](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.29dls4jctdb2)) ([00:14:56](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.gazt0cy1p8h4)).
  - **Definição e Resolução da Apólice Congênere**: A equipe discutiu o termo "apólice congênere", que se refere a uma apólice da mesma seguradora, e o seu uso para classificação de documentos ([00:15:51](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.sxe6ois8y1w)). Foi acordado que o termo seria traduzido para o inglês e formatado em \*upper snake case\* para ser adicionado, resolvendo a pendência, uma vez que isso não impacta o código ([00:16:40](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.72374uoyzk2e)).
  - **Comprometimento e Próximos Passos**: Como a tarefa de adicionar grupos/tipos é rápida (estimada em dois minutos) e prioritária, Gustavo Akira Uekita decidiu que a puxaria imediatamente, já que havia terminado a parte do seu \*Spike\*. A equipe confirmou que os dois \*Spikes\* em andamento já geraram 47 tarefas, projetando trabalho por pelo menos os próximos dois meses ([00:14:56](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.gazt0cy1p8h4)) ([00:17:27](https://docs.google.com/document/d/1-rD2kjJU9Jcl7R-UaMo_PIRAbnajf4bHFh3g1V5qRpg/edit?ouid=108913238464406425154#heading=h.4bv1sacisdh9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iyasfkFTglnlqVsgFb1fDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 5 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Erika Miwa Takahama:** Bom dia.  
**Gustavo Akira Uekita:** Bom dia, Erica, tudo bem?  
**Erika Miwa Takahama:** Tudo bom? Você foi bom?  
**Gustavo Akira Uekita:** Não,  
**Erika Miwa Takahama:** Deu bom treinamento ontem?  
**Gustavo Akira Uekita:** deu, deu, deu.  
**Erika Miwa Takahama:** Ó,  
**Gustavo Akira Uekita:** Eh, passou um pouquinho do horário, né?  
**Erika Miwa Takahama:** pior que eu recebi o e-mail da transcrição, acho que era 6 horas, alguma coisa assim.  
**Gustavo Akira Uekita:** Ah, sim, porque a gente parou de gravar, era uma 6:15,  
**Erika Miwa Takahama:** Ah, então foi, eu recebi acho que dev sido umas 6:30.  
**Gustavo Akira Uekita:** 6:10.  
**Erika Miwa Takahama:** Eu eu lembro que eu tinha parado de de trabalhar. Eu falei: "Nossa, que transcrição atrasada que veio,  
**Gustavo Akira Uekita:** Ah, não,  
**Erika Miwa Takahama:** né?" Muito bom.  
**Gustavo Akira Uekita:** é, a gente demorou mesmo.  
**Erika Miwa Takahama:** Muito bom. A  
**Gustavo Akira Uekita:** A gente calculando, né, assim,  
**Erika Miwa Takahama:** gente  
**Gustavo Akira Uekita:** caraca. Negócio vai demorar, hein?  
   
 

### 00:02:34

   
**Erika Miwa Takahama:** vai lá. 8 horas da noite tá fazendo refinamento ainda.  
**Gustavo Akira Uekita:** A gente terminou era 6 20 acho, no máximo.  
**Erika Miwa Takahama:** Caramba, demorou, hein? Meu Deus.  
**Gustavo Akira Uekita:** Guilherme,  
**Guilherme Malinski:** E aí, bom dia, galera.  
**Gustavo Akira Uekita:** beleza.  
**Erika Miwa Takahama:** Bom dia,  
**Gustavo Akira Uekita:** Ah, ontem finalmente rendeu. A gente começou vai terminar 6:20.  
**Guilherme Malinski:** Beleza.  
**Gustavo Akira Uekita:** A gente fazendo cálculo, tentando prever algumas coisas. Como  
**Erika Miwa Takahama:** Eu já tava no meu sofá chegando as redes sociais.  
**Gustavo Akira Uekita:** é?  
**Erika Miwa Takahama:** M.  
**Gustavo Akira Uekita:** A gente já tava calculando, a gente ainda tava vendo assim, nossa cara, eh, como é uma coisa que a gente não tem, a gente não mexeu ainda, a gente tinha que calcular mais ou menos com que a gente tinha de informação, né,  
**Erika Miwa Takahama:** Certíssimos.  
**Gustavo Akira Uekita:** Luiz?  
**Luiz Morais:** Bom dia, pessoal.  
**Erika Miwa Takahama:** Bom dia,  
**Gustavo Akira Uekita:** Nós terminamos refine ontem, seis e pouco,  
**Luiz Morais:** Ah,  
   
 

### 00:03:39

   
**Gustavo Akira Uekita:** a gente terminando refine em seis e pouco da nós dois lá.  
**Luiz Morais:** eu acho que a gente foi até rápido porque foi foi muita tesca,  
**Gustavo Akira Uekita:** Bem,  
**Luiz Morais:** né? Cada geometria tinha documentoscopia e a gente fez um refine,  
**Gustavo Akira Uekita:** foram 36.  
**Luiz Morais:** só fez, só fizemos um refin. Teve um spike que fez três refines, fizemos três  
**Gustavo Akira Uekita:** Não, não, esse refine até que a gente foi rápido, pô.  
**Luiz Morais:** refinados,  
**Gustavo Akira Uekita:** Pelo fiz deram 36, 34 tarefas.  
**Erika Miwa Takahama:** No total deu 36 tarefas.  
**Gustavo Akira Uekita:** 34.  
**Luiz Morais:** mas é porque são 18, mais ou menos. Aí cada coisa que tem que fazer, biometria e documentoscopia. E aí é algo até paraa gente combinar com vocês, com Gui, principalmente para ver se a gente vai quebrar, mandar primeiro biometria que tem menos telas e vai ser uma entrega mais rápida ou se quer entregue os dois frutos juntos.  
**Gustavo Akira Uekita:** É porque querendo ou não dá para parizar os dois, né?  
**Luiz Morais:** Meu cabelo tá horrível hoje. Não repare não.  
**Gustavo Akira Uekita:** dia de cabelo rebelde.  
   
 

### 00:04:50

   
**Gustavo Akira Uekita:** Bora começar dele, pessoal.  
**Guilherme Malinski:** Ora  
**Luiz Morais:** Bora.  
**Gustavo Akira Uekita:** Thiago não vai conseguir entrar, mas ele tá terminando a parte do code review. Nesse code review aqui, eu comentei lá no lá no kit dele, no PR dele e já já ele já tá acabando essa parte, Luiz.  
**Luiz Morais:** Eu terminei o o fiz uma última revisão no Spike ontem até o finalzinho do dia. Então eu puxei essa daí já hoje, tô bem no início dela,  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** mas que eu vi é uma coisa rápida. puxar  
**Gustavo Akira Uekita:** Ah, não é uma coisa muito demorada, não.  
**Luiz Morais:** outra.  
**Gustavo Akira Uekita:** É só que a documentação da café pode ser bem confuso às vezes.  
**Luiz Morais:** Isso só para ficar escrito na transcrição, né, que é mapear a mapear e documentar as respostas da certa para documentoscopia e análise de documentos não estruturados. Não é isso. Acredito que até o final do dia eu encerro.  
**Gustavo Akira Uekita:** Basicamente é só comentar, mas mas É bom ver se não faltou alguma coisa para matar, etc. Mas já tá funcionando em tanto em staging. Produção ainda, produção tecnicamente eu já fiz um teste, mas é mais superficial.  
   
 

### 00:06:19

   
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** Isso. Eu terminei já, tropa. Faz um tempo já. Aí tá só no comentário que quiser dar uma olhada, sugerir alguma coisa,  
**Gustavo Akira Uekita:** boa.  
**Guilherme Malinski:** mas acho que você comentou ali, não tinha visto. Pô, não vi, mano. Você mandou cinco dias, nem vi. Vou dar uma olhada ali depois no que você  
**Gustavo Akira Uekita:** Não, fica tranquilo.  
**Guilherme Malinski:** colocou.  
**Gustavo Akira Uekita:** Pode até dar nessa tarefa porque tecnicamente é uma documentação viva. a gente vai mudando conforme a necessidade.  
**Guilherme Malinski:** Tá. Não. Beleza. Então pode pôr para Dani então.  
**Gustavo Akira Uekita:** Bom, ah, em relação às minhas tarefas, essa tarefa também tá indo. Só tô esperando o pessoal dar uma olhada na nas duas documentações que eu fiz. Em relação ao controle de cota de biometria, também eu já terminei esse site. Eu coloquei aqui o link para o pessoal ver também. Esse daqui eu acabei de terminar. Hoje de manhã, ontem eu ajudei em um incidente que a gente teve em relação à biometria via, tá, pessoal?  
   
 

### 00:07:25

   
**Gustavo Akira Uekita:** H, o Hermes não conseguia enviar o WhatsApp por um erro lá que eles estavam tendo internamente. Eu só abri o chamando,  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** mas aí também o pessoal de Altofim tava tendo problema com isso. E o pessoal de benefícios tá tava marcando a gente pra gente resolver um problema em stages lá de document, mas como não é mais parte nossa, eu eu redirecionei para components, já que eu vi que eles estavam um pouquinho mais tranquilos ontem, senão eu dava uma olhada.  
**Luiz Morais:** Aquí, pelo que tu viu, eh, está mandando pro tá com resiliência. Ele manda e perde ou não? Ele ele faz. Ai,  
**Gustavo Akira Uekita:** Ele eh o que que acontece ontem foi um uma questão muito  
**Luiz Morais:** tá mandando com aqui.  
**Gustavo Akira Uekita:** específica. O que que aconteceu ontem? Ontem foi uma questão de que deu um overright de libá no Hermes e ele ficou com um erro permanente. Então mesmo com CR ele não ia. Mas ele tem retry residente sim. Eles tentam quatro vezes.  
**Luiz Morais:** Mas tá com DLQ também, né?  
   
 

### 00:08:37

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Eles tentam quatro vezes uma equip.  
**Luiz Morais:** Então não teve perda, né? Teve como recuperar, né?  
**Gustavo Akira Uekita:** Ah, não, não teve perda,  
**Luiz Morais:** Maravilha.  
**Gustavo Akira Uekita:** teve degradação de experiência.  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** É.  
**Luiz Morais:** só para ver se a gente precisava deixar algum card, né?  
**Gustavo Akira Uekita:** Ah, não,  
**Luiz Morais:** e resiliência,  
**Gustavo Akira Uekita:** não,  
**Luiz Morais:** mas tá OK.  
**Gustavo Akira Uekita:** não. Ah, o único card que eu que eu vou colocar é um card pra gente verificar se não tem algum jeito de a gente garantir que a respgava no Hermes, batia no Hermes, o Hermes reconhecia aquilo, mas tecnicamente não tinha chegado ainda pro Cico. H, não é nada, não é um impacto que a gente não esperava, né? Esse era o impacto que a gente tinha calculado. A gente a gente decidiu correr esse risco, né? Então isso fica como uma evolução futura, mas para quando a gente também migrar para íris, tá, pessoal? Eu sei que o assunto esfriou bastante, mas a gente ainda tem que migrar para Iris uma hora.  
   
 

### 00:09:50

   
**Gustavo Akira Uekita:** uma hora. Não quer dizer que a gente tenha que migrar agora, nem porque a íris eu acho que não tem todas as todas as funções que a gente necessita, pelo menos da última vez que eu chequei.  
**Erika Miwa Takahama:** Mas por que que a gente precisa ir para eles só para acompanhar o padrão?  
**Guilherme Malinski:** É porque a gente não usa o é o Hermes que a gente usa hoje.  
**Gustavo Akira Uekita:** Isso a gente  
**Luiz Morais:** O vai ficar legado,  
**Gustavo Akira Uekita:** isso  
**Luiz Morais:** né?  
**Guilherme Malinski:** Tem previsão para pra galera encerrar o o Hermes na na estreia da Creditos? Não, né? Tá.  
**Gustavo Akira Uekita:** ainda não.  
**Guilherme Malinski:** É só uma solução então que que a gente pode pensar depois porque não tem prazo ainda. Tá,  
**Gustavo Akira Uekita:** Isso. Eh,  
**Guilherme Malinski:** tá bom.  
**Gustavo Akira Uekita:** por isso que não é nada alarmante, é só para só para deixar anotado, eh, que é uma questão de que a gente tem que migrar por pelo novo padrão, né?  
**Guilherme Malinski:** Eu  
**Gustavo Akira Uekita:** O Hermes vai ficar como legado, a vai ser um novo padrão creditos. Eh, tanto que vai vir com algumas evoluções também.  
   
 

### 00:10:40

   
**Luiz Morais:** jáado no backlog. Acho que não, né?  
**Gustavo Akira Uekita:** É, deve ter.  
**Luiz Morais:** Pera,  
**Gustavo Akira Uekita:** Eh, se eu vou dar uma olhada. Se não tiver,  
**Luiz Morais:** vamos ver.  
**Gustavo Akira Uekita:** eu crio essa tarefa.  
**Luiz Morais:** M.  
**Guilherme Malinski:** acabei de anotar aqui, tá? Sei também, vocês falaram,  
**Gustavo Akira Uekita:** Ah,  
**Guilherme Malinski:** anotei aqui já na visão estratégica aqui que eu tô montando. Eh, aí uma dúvida, o que que a gente usa hoje de  
**Gustavo Akira Uekita:** do do Hermes a gente usa para mandar SMS e WhatsApps para biometria  
**Guilherme Malinski:** Hermes?  
**Gustavo Akira Uekita:** via.  
**Guilherme Malinski:** Ah, é a gente que manda,  
**Gustavo Akira Uekita:** Isso.  
**Guilherme Malinski:** então hoje é ah,  
**Gustavo Akira Uekita:** E isso.  
**Guilherme Malinski:** legal.  
**Gustavo Akira Uekita:** Então,  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** por exemplo, a BU não tem que não tem que saber que a gente usa hermes. Para eles é transparente. A gente,  
**Guilherme Malinski:** Eu  
**Gustavo Akira Uekita:** a gente eles mandam pra gente falando assim, ó, a gente quer uma biometria via.  
   
 

### 00:11:23

   
**Gustavo Akira Uekita:** Esse você vai ter que enviar o link dessa biometria. A gente manda aí eles decidem se é SMS ou WhatsApp.  
**Guilherme Malinski:** achei que só pegava o link e eles que mandavam, mas a gente já faz tudo. Eles chamam, a gente manda tudo. Legal,  
**Gustavo Akira Uekita:** Isso.  
**Guilherme Malinski:** pô.  
**Gustavo Akira Uekita:** A gente eles chamam a gente,  
**Guilherme Malinski:** Legal.  
**Gustavo Akira Uekita:** a gente manda.  
**Guilherme Malinski:** Muito bom.  
**Gustavo Akira Uekita:** Eh, tanto que isso também vai entrar quando a gente tiver documentoscopia via, por exemplo, ou o link completo, né,  
**Guilherme Malinski:** Tá,  
**Gustavo Akira Uekita:** que é uma das ideias possíveis também, que era o link de biometria e documentos de copia juntos. Ah,  
**Guilherme Malinski:** tá.  
**Luiz Morais:** Mon pode ser agora,  
**Gustavo Akira Uekita:** mas sim.  
**Luiz Morais:** né? facilita mais, mas a gente baixa chamar um e a gente configura nos steps para depois que terminar a biometria e para  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** documentoscopia ou  
**Gustavo Akira Uekita:** ou vice-versa, mas como ainda não tá nada pronto e nada definido nesse sentido,  
**Luiz Morais:** vicem  
**Gustavo Akira Uekita:** a gente ainda mantém os dois.  
   
 

### 00:12:18

   
**Gustavo Akira Uekita:** Eh, mas fiquem tranquilos,  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** a Iris ainda não tem data para substituir permanentemente o então não vai sair de circulação tão cedo.  
**Luiz Morais:** eh, no caso já ia puxar outro assunto para terminar. Ainda tem alguma coisa para terminar isso  
**Gustavo Akira Uekita:** Então,  
**Luiz Morais:** daí?  
**Gustavo Akira Uekita:** já terminou meus assuntos, basicamente. Então pode  
**Luiz Morais:** É, tem algumas coisas,  
**Gustavo Akira Uekita:** ir.  
**Luiz Morais:** a gente até já tinha ventilado, conversado antes que mais, por exemplo, documentoscopia via link, a gente tá aguardando eles, eles falaram que ia criar uma feature. Você acha interessante a gente discutir esses assuntos do spike agora ou deixa para play?  
**Guilherme Malinski:** Eu  
**Gustavo Akira Uekita:** Cara, é aqui.  
**Guilherme Malinski:** ia falar pra gente ver na planing ali desses aí do link,  
**Luiz Morais:** Boa, porque a já vai puxar estimativa,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** prazo, acordo, critérios,  
**Guilherme Malinski:** mas  
**Luiz Morais:** porque tem nós criamos alguns cenários aqui de estimativas. Um depende de mais foco, jogar outros projetos paraa frente, outros fazer algo mais em paralelo. Aí vai acabar gastando um tempinho.  
   
 

### 00:13:21

   
**Luiz Morais:** Então lá a gente  
**Guilherme Malinski:** tá bom. Aí eu já alinho também na playlin lá sobre o que a gente mapeou ontem do refinamento,  
**Luiz Morais:** conversando.  
**Guilherme Malinski:** tá? Para entender ali qual que é o time que a gente vai puxar cada coisa.  
**Gustavo Akira Uekita:** Uhum. Beleza.  
**Guilherme Malinski:** Bom,  
**Gustavo Akira Uekita:** Só só uma perguntinha, pessoal. Esse adicionar novos grops e types, eles, ele é prioritário?  
**Guilherme Malinski:** é, então eu escrevi ele ontem, tá? E aí eu só queria entender assim, como a gente já tem meio que a estrutura pronta disso daí, é muito difícil de fazer isso,  
**Gustavo Akira Uekita:** Não.  
**Luiz Morais:** Não, eu já vi o eu esqueci o nome do que me chamou. Eh, ele tava com erro lá, tava tentando mandar e aí não tava conseguindo,  
**Guilherme Malinski:** Deus.  
**Luiz Morais:** tava dando um erro. Eu passei para ele como ficaria e aí depois ele te chamou, Guit. Mas na verdade tem que criar ele num de grupos e de tipos de documentos. Agora tem uma pendência lá embaixo também,  
**Gustavo Akira Uekita:** M.  
   
 

### 00:14:08

   
**Luiz Morais:** né?  
**Guilherme Malinski:** Ah, é boa.  
**Luiz Morais:** Coloca nesse da pólice  
**Guilherme Malinski:** Esse daí não é esse daí não tinha o sugestão.  
**Luiz Morais:** aí.  
**Guilherme Malinski:** Aí pode ficar a critério da gente aqui uma definição. Eu só coloquei pra gente não esquecer, tá? Para esse esse apóli con gêner não tinha mapeado lá na planilha.  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** E aí a gente pode escolher aqui o type que for aqui, só pra gente depois colocar lá e repassar para eles. Mas isso aqui tranquilo, pô.  
**Luiz Morais:** pendência é nossa mesmo,  
**Guilherme Malinski:** Se for isso,  
**Luiz Morais:** né? A gente mesmo pode definir e passar.  
**Guilherme Malinski:** a gente define e passa,  
**Luiz Morais:** Оa.  
**Guilherme Malinski:** eles se ajustam lá.  
**Gustavo Akira Uekita:** Sim.  
**Guilherme Malinski:** Aí o que eu pedi, né,  
**Luiz Morais:** M.  
**Guilherme Malinski:** foi para eh eles darem uma olhada lá, né, se precisava de algum outro documento, mas aparente eh se não precisaria, na verdade, de algum documento,  
**Gustavo Akira Uekita:** Угу.  
**Guilherme Malinski:** porque são muitos, né? Eles têm coisa lá que na minha visão eu já era de lá, não precisaria, mas eles querem salvar tudo.  
   
 

### 00:14:56

   
**Guilherme Malinski:** O Aurélio também concorda que tem salvar tudo, então a gente pode seguir, não tem impacto, tá? E aí, já que é tranquilo, eu eu se desesse para puxar assim durante essa semana, aí a gente organiza na plen, eu acho que é mais fácil só para entender onde cada um tá o esforço para não ficar muita coisa em paralelo ali. Mas enfim, tipo, é é prioritário porque a gente já desbloqueia o lado deles, a gente não tem mais nenhum impacto lá pra galera poder finalizar esses esses documentos aqui em documents, tá?  
**Gustavo Akira Uekita:** É rapidinho. Esse aqui é só relação de enúncio, etc. É só mais dois enúncios. dois anúncios de grupo, mais dois, três anúncios de grupo e alguns anúncios de type. É, como tá tudo pronto já, então não tem problema.  
**Luiz Morais:** Claudinho vai rapidinho.  
**Gustavo Akira Uekita:** É só nossa, dá 2 minutos. Qual de termina esse aqui? Eh, é só esse apó com gênere mesmo,  
**Guilherme Malinski:** Orora.  
**Gustavo Akira Uekita:** que a gente tem que entrar em consenso. Mas eu juro que eu não sei que o que que é  
   
 

### 00:15:51

   
**Guilherme Malinski:** É, não. Ó.  
**Gustavo Akira Uekita:** isso.  
**Guilherme Malinski:** A polic a pollice congênere é quando é uma pollice da mesma seguradora. É, só que eles classificam como outro tipo de documento lá, entendeu? Lá tem a pollice de seguradoras diferentes que um cliente pode ter.  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** Então, por exemplo, você já tem o seu carro, a sua pollice é da azul,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** mas agora eu tô indo para Bradesco. Eles classificam diferente lá, uma pollice da outra. A police congên normalmente ela tem mais desconto na contratação do novo seguro,  
**Gustavo Akira Uekita:** M  
**Guilherme Malinski:** tem uns esquemas assim lá, tá? Então é por isso que tem uma tabulação diferente de apólice para pólice congênita,  
**Gustavo Akira Uekita:** just  
**Guilherme Malinski:** tá? Então paraa gente não muda nada,  
**Gustavo Akira Uekita:** eh  
**Guilherme Malinski:** tá?  
**Luiz Morais:** Pensei que era, é que congên irmão,  
**Guilherme Malinski:** Então,  
**Gustavo Akira Uekita:** é, eu tava assim,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** é uma po de ser irmã, tá?  
   
 

### 00:16:40

   
**Gustavo Akira Uekita:** Eu eu ia colocar saiblin a  
**Guilherme Malinski:** mas é isso, porque você tá saindo de uma seguradora para ir para mesmo.  
**Gustavo Akira Uekita:** p\*\*\*\*.  
**Luiz Morais:** aqui.  
**Guilherme Malinski:** É, é que o grupo Porto ele tem, ele é dono de quatro seguradoras, né? Itaú, Bradesco,  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** Azul e a Porto. Elas são dona das quatro e qualquer uma que você renovar, ela vai ser congênere, né? Então você tem benefício ali também,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** só por tá renovando no grupo.  
**Gustavo Akira Uekita:** que eu vou traduzir do traduz do pro inglês e coloca ele em uper snake  
**Guilherme Malinski:** É qualquer coisa aí já era.  
**Gustavo Akira Uekita:** casa, pra gente não muda  
**Guilherme Malinski:** Tá ótimo.  
**Gustavo Akira Uekita:** nada.  
**Guilherme Malinski:** Mas beleza,  
**Luiz Morais:** Brother,  
**Guilherme Malinski:** a gente só vê na play lá quando dá para puxar para enfim.  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** Vou, eu já vi que é de boa, tá? Já entendi. Manda lá o bagulho.  
**Gustavo Akira Uekita:** Acho que eu já vou puxar ela.  
   
 

### 00:17:27

   
**Luiz Morais:** acho até melhor puxar logo antes de de começar as testas lá.  
**Guilherme Malinski:** Já vai puxar já. Então pode puxar então.  
**Gustavo Akira Uekita:** Eu acho que eu já vou puxar ela, que eu acabei de terminar a parte do Spike  
**Guilherme Malinski:** Beleza, podechar então.  
**Gustavo Akira Uekita:** que outra outra spike já é o que estrador de providers.  
**Luiz Morais:** Essa daí eu eu vi que tava no topo, eu disse: "Não vou puxar não, porque eu já puxei a outra". senão eu vou ficar só eu com esse contexto aí do  
**Gustavo Akira Uekita:** A a gente tá puxando esses vários spike também,  
**Luiz Morais:** orquestrador.  
**Gustavo Akira Uekita:** então vai ter tarefa para caramba. Só do só do novo, só do spike de ontem são 34 tarefas do meu spike são,  
**Luiz Morais:** Vai ter problemas um mês  
**Gustavo Akira Uekita:** deixa eu,  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** oh pelo menos próximos dois meses, eu acho. Porque assim, o meu Spike também já tá com bastante tarefa. Acho que deu umas 2 3 4 5 6 7 8 9 10 11 12 13 tarefas. Então é são tarefas pequenas, mas mesmo assim são 13 tarefas. Então tá 47 tarefas já, quase 50 tarefa das dois spike. Então é bastante coisa até. Mas boa pessoal, mais algum post dele?  
**Guilherme Malinski:** Nenhum.  
**Gustavo Akira Uekita:** Boa. Valeu pessoal,  
**Guilherme Malinski:** Valeu. Até a play. Então galera,  
**Gustavo Akira Uekita:** até pessoal.  
**Guilherme Malinski:** tenho mais um  
**Luiz Morais:** Valeu,  
**Erika Miwa Takahama:** Valeu, pessoal.  
**Luiz Morais:** pessoal. Yeah.  
   
 

### A transcrição foi encerrada após 00:19:09

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr