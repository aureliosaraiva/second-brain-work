# **ð Observações**  

 ago. 20, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjBUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?usp=drive_web&tab=t.tl3pvstvdcaa) 

  
  

### **Resumo**

A equipe revisou o progresso de desenvolvimento e definiu estratégia conservadora para validação em produção.  
  
**Status de desenvolvimento atual**  
Os membros relataram progresso nas tarefas e adotaram a estratégia de fragmentar grandes solicitações de extração para facilitar as revisões de código. A fragmentação foi aprovada como prática padrão para componentes sensíveis.  
  
**Estratégia de validação definida**  
A equipe decidiu iniciar a validação em produção com uma amostra reduzida de 5 a 10 leads. O sucesso desta etapa guiará o lançamento progressivo do novo fluxo.  
  
**Finalização do planejamento**  
O grupo integrou novas ferramentas de painéis de dados ao fluxo de trabalho. A validação será comunicada no canal da equipe após a conclusão dos merges pendentes.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Revisar PRs: Revisar solicitações de pull pendentes no projeto CJW para ajudar na correção e despacho das tarefas.
  - \[Luiz Morais\] Atualizar Dashboards: Adicionar a visualização de CAF (Captura) aos painéis de monitoramento de ingestão de documentos e atualizar outros dashboards relacionados.
  - \[Unico\] Enviar Credenciais: Enviar o e-mail com as credenciais para acesso aos testes de Android e iOS.
  - \[Luiz Morais\] Validar Produção: Realizar a validação em produção da nova esteira, começando com o monitoramento de 5 leads para avaliar a performance antes de avançar.
  - \[Luiz Morais\] Comunicar Rollout: Comunicar no canal de core components o início da validação em produção, detalhando a estratégia de rollout conservadora de 5 leads.
  - \[Luiz Morais\] Finalizar Documentação: Finalizar a documentação técnica da parte de responsabilidade de observabilidade e ingestão.
  - \[The group\] Aprovar PRs: Aprovar as solicitações de pull (PRs) pendentes de Luiz Morais referentes à nova esteira de documentoscopia.

  
  

### **Detalhes**

  - **Experiência com a versão beta do iOS**: Henrique compartilhou sua experiência recente ao instalar a versão beta do iOS 27 em seu iPhone 14 Pro Max, mencionando a presença de bugs, como o teclado que não aparecia ao deslizar para pesquisar aplicativos, e a decepção ao descobrir que o recurso Apple Intelligence não está disponível para seu modelo de aparelho ([00:01:38](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.y903iudjwxzu)) ([00:04:02](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.dzidoq63bnbu)). Gustavo e Thiago comentaram sobre suas próprias reservas em relação a testes beta devido a experiências negativas anteriores, reforçando o consenso sobre os riscos de utilizar versões de software não finais ([00:03:04](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.9qjl7xcnqysd)).
  - **Processo da Daily**: Henrique iniciou a reunião diária, observando a ausência de outros colegas, e solicitou que Luiz organizasse a visualização dos quadros na tela compartilhada agrupando as tarefas por épico para facilitar a análise ([00:05:07](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.ysub6oiddqt)).
  - **Atualizações de Thiago**: Thiago relatou a conclusão da tarefa 304, referente à preparação do documento de ingestão para o processamento, e informou que as tarefas 302 e 3023 estão atualmente em revisão de código ([00:05:07](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.ysub6oiddqt)). Thiago mencionou que, caso as correções necessárias sejam extensas, dividirá a tarefa em duas partes para simplificar a entrega ([00:06:38](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.45103e4s7un)). A equipe discutiu a estratégia de manter pull requests fragmentados em vez de grandes, concordando que, para códigos que tocam caminhos críticos ou comportamentos sensíveis, a fragmentação é preferível, apesar de exigir um processo de revisão mais cauteloso ([00:07:20](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.6piecmk3z0pv)).
  - **Atualizações de Gustavo - Documentoscopia e Core Mobile**: Gustavo comunicou que o progresso na documentoscopia está pausado aguardando modificações no driver por parte da equipe TU, esclarecendo que isso não gera impacto na interface ou nas políticas atuais, pois a análise já não estava avançando no Flexmith ([00:08:54](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.qfxp0pm3f74s)). Quanto ao Mobile Core, Gustavo informou que os testes para Android e iOS foram concluídos e que aguarda o envio de credenciais até o final da semana. Além disso, Gustavo relatou estar trabalhando para resolver bugs de design em cenários de erro específicos e mencionou a divisão de um pull request de 28 arquivos em partes menores (10, 3 e 6 arquivos) para facilitar as revisões, estratégia aprovada pela equipe ([00:10:12](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.9lin5xz0h54i)).
  - **Atualizações de Luiz e Observabilidade**: Luiz informou sobre o progresso na validação de injeção de documentos, tendo fragmentado um pull request anterior de 49 arquivos e fornecido evidências em vídeo das alterações realizadas. Luiz também detalhou seus esforços em observabilidade, enviando um pull request para converter painéis de ingestão em "observabilidade como código" e planeja atualizar dashboards para incluir métricas de CAF ([00:13:11](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.fbs0u492qny8)).
  - **Estratégia de Validação em Produção**: A equipe debateu a melhor forma de realizar a validação em produção para a nova esteira, considerando o baixo volume de dados e a dificuldade de testar cenários específicos sem um ambiente de teste dedicado ([00:14:58](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.qksm5zw4rctr)). Henrique propôs uma estratégia conservadora: iniciar a liberação com uma amostra pequena, de cinco a dez leads, avaliar a experiência do usuário e a performance, e, se bem-sucedido, prosseguir com um rollout progressivo ([00:19:07](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.22e8gxngf8at)) ([00:21:59](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.lvipxsyaof6u)).
  - **Ferramentas de Dashboard e Finalização do Plano**: Henrique apresentou um dashboard criado por Ronaldo, que permite filtrar dados por intervalos de tempo, e advertiu a equipe sobre o risco de indisponibilidade caso forcem a atualização das queries. Luiz confirmou que utilizará essa ferramenta e finalizará a revisão dos pull requests pendentes para realizar o merge ([00:20:23](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.ie679bcj3nkg)). O grupo concluiu o planejamento, definindo que, após o merge, comunicarão o início da validação no canal de "core components" da equipe ([00:21:59](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.lvipxsyaof6u)).
  - **Encerramento**: A reunião terminou com uma conversa descontraída entre os participantes sobre o valor dos tickets dos leads e as implicações de possíveis erros financeiros, seguida pela despedida de todos ([00:23:15](https://docs.google.com/document/d/1ux3CJ9M79gCkKZE0mZtNH1tTIJgDq8RNm7waTjSkzyE/edit?ouid=108913238464406425154#heading=h.r8sz7bo2ar6f)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rDCBOL5kICFvBpOY2opBDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 20, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:38**

  

**Gustavo Akira Uekita:** Bom dia, pessoal.

**Henrique Luiz Sousa:** Bom

**Gustavo Akira Uekita:** Bom dia.

**Thiago Lobo da Silva:** Bom dia, pessoal.

**Gustavo Akira Uekita:** Onde

**Henrique Luiz Sousa:** dia,

**Gustavo Akira Uekita:** é?

**Henrique Luiz Sousa:** cara, eu peg essa na semana passada eu peguei e fiquei com vontade de testar o o iOS 27, né?

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Aí escrevi meu iPhone no beta e fiz a cagada de instalar o beta na no meu celular. Agora, eh, tô tô tô vendo alguns bugzinhos de vez em quando aí que não gostaria de vê-los. É. Ai, ai. Além, e o pior de tudo é que eu descobri que o pro meu iPhone a Apple Intelligence não tá disponível, né?

**Gustavo Akira Uekita:** Sério?

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Nossa.

**Henrique Luiz Sousa:** ele é a partir do 15, o meu é o 14 Pro Max.

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Aí eu estou no beta e nem consegui testar o que eu que eu gostaria de de testar.

**Thiago Lobo da Silva:** Caraca. Yeah.

**Gustavo Akira Uekita:** Nossa, eu eu com questão de teste beta,

**Thiago Lobo da Silva:** Угу.

  
  

### **00:03:04**

  

**Gustavo Akira Uekita:** eu já sofri tanto com Seras que eu eu não quero nunca mais ver um beta na minha frente.

**Henrique Luiz Sousa:** Eh, pô,

**Gustavo Akira Uekita:** Eu já

**Henrique Luiz Sousa:** eu já testei outras coisas no beta assim e era eram boas,

**Gustavo Akira Uekita:** deu.

**Henrique Luiz Sousa:** não eram sofrido assim como nós sofremos com Serasa.

**Gustavo Akira Uekita:** Eu tenho meus medos assim.

**Thiago Lobo da Silva:** Eu

**Gustavo Akira Uekita:** Eu eu eu falo:"Hum, será que eu

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** arrisco?

**Henrique Luiz Sousa:** bom, eu cheguei.

**Thiago Lobo da Silva:** acompanho eu acompanho o loop infinito lá no YouTube,

**Henrique Luiz Sousa:** Oi.

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo da Silva:** Eles falam bastante s aí sempre que eles sempre tem um bet eles eles pegam aí sempre é

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo da Silva:** uma uma dor de barriga assim.

**Henrique Luiz Sousa:** Ah, não sabia dessa, cara. Eu falei:"Ah, pô, o Apple Intelligence e os recursos novos da Siri vão ser bem legais, né? Tá todo mundo falando que vai ser muito bom" e tal. E eu falei:"Pô, queria testar aí, beleza, né? Vou lá todo felizão,

  
  

### **00:04:02**

  

**Henrique Luiz Sousa:** pego, me inscrevo no beta, faço todo o procedimento para instalar, beleza? Instalo, aí vou lá, né? Aí tem que ir em configurações e ativar a nova C, né? Aí eu vou em configurações e não aparece. Cadê? Cadê? Ué, todo mundo tá tá mostrando, falando que tem. Aí comecei a pesquisar e vou lá buscando coisa, de repente eu vejo, ah, a partir do iPhone 15, falou:"p\*\*\*, que burro, cara. Dá, dá zero para ele. Ai, ai. Agora, ô, na, eu tava no beta 3 e aí de vez em quando eu a hora que sabe quando você desliza ele para para abrir o menuzinho lá para você pesquisar aplicativo tal, de vez em quando eu deslizava e o teclado não aparecia. Eu falei:"Putz, que que bugzinho chato, né?" Aí agora eu instalei a versão 4 aqui, o beta 4. Vamos ver se pelo menos esse parece que que parou. É quando você desliza para baixo, né, que aparece o tecladinho para você digitar na busca.

  
  

### **00:05:07**

  

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** Bom dia, Luiz. Boa. Hum. Bora começar Daily, galera. O Gui não vem hoje, ele tá em outra agenda. A Érica possivelmente tá lá também.

**Gustavo Akira Uekita:** Quer que eu compartilhe a tela?

**Henrique Luiz Sousa:** Manda aí.

**Gustavo Akira Uekita:** Ah, o Luiz pegou primeiro.

**Luiz Morais:** ordem aqui.

**Henrique Luiz Sousa:** Ô, ô, Luiz, vou vou vou pedir para você fazer um pouquinho diferente hoje. Ч. Tá. Eh, cadê a tá vendo agrupar lá na na direita em cima da coluna don?

**Luiz Morais:** Toma.

**Henrique Luiz Sousa:** Mais para cima a coluna.

**Gustavo Akira Uekita:** Eh

**Henrique Luiz Sousa:** Isso. Manda grupar por épico, por favor. Isso aí, só pra gente ver o épico mais destacado também.

**Thiago Lobo da Silva:** Boa, pessoal. Eh, passei a 304 ontem, né, que é preparar o documento Inestion ali para o desfecho com processing.

**Henrique Luiz Sousa:** Valeu,

**Thiago Lobo da Silva:** Eh, deu certo. Aí tô com a 302 e a 3023 em code review.

  
  

### **00:06:38**

  

**Thiago Lobo da Silva:** A 22 o o Q,

**Luiz Morais:** Так.

**Thiago Lobo da Silva:** né? Aquele bote pegou. Existi uns change sequest.

**Luiz Morais:** Eu

**Thiago Lobo da Silva:** Eu tô dando uma olhada. Caraca, é aba que você tem aí, hein, Luiz? me chamou atenção.

**Luiz Morais:** vou fechar algumas.

**Henrique Luiz Sousa:** Eu

**Luiz Morais:** É porque,

**Gustavo Akira Uekita:** Incrível que o Mac tá aguentando,

**Luiz Morais:** ó,

**Gustavo Akira Uekita:** hein?

**Luiz Morais:** eu tenho uns grupos aqui, ó, que eu abro e fecho ainda.

**Gustavo Akira Uekita:** Nossa Senhora.

**Thiago Lobo da Silva:** Aham.

**Luiz Morais:** Aqui,

**Thiago Lobo da Silva:** Eh,

**Luiz Morais:** ó.

**Henrique Luiz Sousa:** não tenho, não posso falar muito não,

**Thiago Lobo da Silva:** mas continua.

**Henrique Luiz Sousa:** cara, que o meu é parecido.

**Thiago Lobo da Silva:** Caraca. Aí, o Luiz deixou um comentário também. Obrigado, Luiz. Tô dando uma olhada. Eh, talvez eu tenha que tá com bastante linha. Se for um problema para corrigir agora, eu vou quebrar ele em dois.

  
  

### **00:07:20**

  

**Thiago Lobo da Silva:** Mas aí eu deixo só uma tarefa só para ajudar na correção e tentar despachar esses dois caras aí. Hoje tem uns reviews também que eu preciso dar uma atenção no CJW aí nos PRs do Luiz, mas é isso, sem impedimentos. Acho que só como a gente comentou ontem, né? um pouco mais de cuidado aí nos péss porque tá bico sensível, então, eh, demora um pouquinho mais para revisar mesmo, mas eu entendo. E aí vamos tentar passar alguns hoje, mas no geral sem impedimentos.

**Luiz Morais:** É, é uma demanda bem diferente das que a gente tem pego ultimamente, né? A gente tem até conversado que aumentar o escopo dos PS ajuda na produtividade liberar logo, reduzir a cadência de PS.

**Thiago Lobo da Silva:** Угу.

**Luiz Morais:** Mas nesse caso aí, dado que ele toca muito eh caminho crítico, eh tinha um PR foi quebrado em três, aí já passou o primeiro. Esse segundo tá parecendo ainda assim, ainda fica um pouco receoso porque ele toca em muitos pontos críticos, né?

**Thiago Lobo da Silva:** Sì.

**Luiz Morais:** E realmente é uma questão de equilíbrio, talvez PR mais de fronte, o escopo grande e aqueles PRs que são mais aditivos, eh que não provocam, eh, break, eh, behave change, nem tem risco de break change, a gente fazer ele maior para poder eh acelerar, fazer entrega mais rápida, reduzir a cadência do PS, mas esses daí realmente é o caso da gente manter eles fragmentados.

  
  

### **00:08:54**

  

**Luiz Morais:** com outras estratégias para evitar até o risco, né?

**Thiago Lobo da Silva:** Hum. Exatamente.

**Gustavo Akira Uekita:** eh, pegando pela primeira primeira épico, né? A gente tá ainda esperando a TU fazer as modificações do driver da certa, ou seja, no driver de documentoscopia. E isso ainda é um impeditivo pra gente continuar os testes lá da política de documentoscopia, tá bom?

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Então, até a segunda ordem,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** documentoscopia tá meio parado,

**Luiz Morais:** ia até perguntar isso daí.

**Gustavo Akira Uekita:** certo?

**Luiz Morais:** Deixa pro Daily. Qual o impacto na praçã? Vamos deixar o código

**Gustavo Akira Uekita:** Ser bem sincero, eh, vamos deixar pro pós Daily. Tem algumas explicações que eu posso dar, mas necessariamente do frontend não tem nenhum problema, tá? Isso não tem impacto na política. A política só é impactada se a gente subir a parte de análise, tá bom?

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Mas a parte de análise no próprio Flexmith já tá parado, então não vai ter não tem impacto que a gente subiu até agora. Somente análises vão pro crio.

  
  

### **00:10:12**

  

**Gustavo Akira Uekita:** A parte de ingestão ela não vai. Então para eles serem diferentes. Se veio do WhatsApp, se é o nosso microfrontend, tá tudo bem, tá bom?

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Agora falando do mobile core, eu já fiz todos os testes em relação a um Android iOS. Eu já mandei para único, eu tô esperando eles. Eles vão enviar a credencial até o final dessa semana. Eles pelo menos se comprometeram com esse próximo. Em relação a alguns detalhes de design, eu tô falando com a Érica que o texto branco desapareceu em alguns

**Luiz Morais:** Okay.

**Gustavo Akira Uekita:** cenários bem específicos de erro, etc. Mas eles são difíceis de se conseguir porque eu tô tentando reproduzir eles há um tempo e eles acontecem a cada 20, 30 tentativas. Então é um cenário que o cliente provavelmente não vai ver, mas um ou outro capaz assim de ter essa experiência. Então tô tentando já simular esses cenários para não ter esse ticket pra gente. Em relação aos PRs, eu percebi que eu tinha um PR de 28 arquivos. Eu dividi ele em PR de 10 arquivos, um PR de três arquivos e um PR de seis.

  
  

### **00:11:32**

  

**Gustavo Akira Uekita:** Eu ainda tô vendo se dá para diminuir um pouco os perrs, mas no geral o time de já falou que é aceitável fazer as os reviews nesse sentido.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** A minha parte é

**Luiz Morais:** Acho que quando é PR SCF ou de aditivo,

**Gustavo Akira Uekita:** isso.

**Luiz Morais:** puramente aditivo ali, acho que vale um grandão assim para agilizar, ó, sem medo. Agora, qu Eh, muda um pouco

**Gustavo Akira Uekita:** Tem tem algumas mudanças de comportamento,

**Luiz Morais:** comportamentos.

**Gustavo Akira Uekita:** não é só adicionar o SDK, a gente tem a questão do orquestrador, tem a questão de verificar o que que o backend traz. Então eu decidi separar para ficar mais limpo o time de app também e pra gente também fazer o review sem medo. Так.

**Luiz Morais:** Eu Test. Acho que tá a tela de visão.

**Gustavo Akira Uekita:** Você tá falando uma coisa que eu não tô ouvindo?

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** Ah, tá,

**Luiz Morais:** eu acho que eu vi sem querer a de teste,

**Gustavo Akira Uekita:** tá. M.

**Luiz Morais:** a de validação esteja, pessoal, mas depois eu vou ver. tava aqui nesse nessa coluna não, boa.

  
  

### **00:13:11**

  

**Luiz Morais:** Tá aqui alterada de pronto. Tinha ainda tem o último PR dela, tava grande, 49 arquivos. Eu quebrei dois, já foi o primeiro, o segundo já tá todo os chats. OK. Já aguardando aprove. Eu também gravei um vídeo com evidência daessa parte que tá subindo aqui. Então só esperar o clube mandar um médi e já encerra essa questão de antigo. Tava aguardando os eh agora tava para checar se tinha alguma pendência na questão de política, mas como um impacto questão de captura. Quais dele vou discutir com vocês? a melhor forma de fazer essa eh rá. OK. Ou então, primeiro teste, validação, produção. Eh, sobre tô nesse daqui de observabilidade. H, já tinha mandado um PR com eventos do Sement, logs, essas coisas. E agora mandei mais um PR eh, transformando os quatro dashboards que tinha relação com ingestão de documentos para observar como código, para que as atualizações já peguem da forma correta. E agora estou ajustando painéis, como por exemplo, no teste de documento injection, tem um painel lá com eh ingestão pro provider, erros pro, etc. E não aparece o carro ainda de captura.

  
  

### **00:14:58**

  

**Luiz Morais:** Yeah. E vou adicionar para aparecer o CAF nesses painéis e fazer o mesmo em outros dashboards que tem a relação e provavelmente provavelmente não, com certeza mandar mais um PR para esses ajustes aí, porque agora a gente manda pelo repor e o dat dog ele atualiza automaticamente. Ao terminar isso daí, eh, vou fazer a questão da validação de produção, deixar a documentação da minha parte. É isso, sem impedimentos. Aí já aproveitar que ele falou entrando po dele, essa validação em produção a gente, na verdade telas, responsabilidade, essas coisas a gente olha esteja mesmo. Produção, basicamente modalá variável de ambiente e talvez liberar para alguns leads. Eh, vocês acham que é o seguinte, produção leador não é tranquilo da gente mandar eh da gente achar um lead que caia direto no na esteira nova? A migração mesmo, a gente simplesmente abriu e ficou escutando C lives para ver o que acontecia, olhar o run, etc. Eh, que vocês acham de passando aí esse vídeo de de stage, abrir hoje à tarde, como a volumetria tá baixa, abrir hoje à tarde, esperar cair alguns líderes, olhar se deu algum problema, se não deu, ficar acompanhando aí. Talvez fechar no final do dia para abrir de novo no próximo dia, se vocês enxergam algum problema.

  
  

### **00:16:47**

  

**Gustavo Akira Uekita:** H, falando em produção em si, eu não vejo problema de a gente abrir para alguns clientes sem a parte de

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** testar. A grande questão para mim é que não fica tão fácil pra gente verificar as coisas também, né? verificar mudanças como se comporta em produção. Eh, principalmente que não temos mais documento ZP, por exemplo, que não tá atualizando. Seria bom a gente ter pelo menos um ambiente de teste de produção, só para verificar algumas questões no futuro, mas entendo que no momento testar em produção fica mais rápido alguns clientes da nova esteira, porque eles são poucos, né? A volometria é baixo.

**Luiz Morais:** Nem todos vão para nova esteira,

**Gustavo Akira Uekita:** Ah, não. Sim,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** mas eu já tô falando da nova esteira, né? Se eu for pensar, a volumetria é baixa da

**Luiz Morais:** Criar lá entrei fazer o vídeo,

**Gustavo Akira Uekita:** nova,

**Luiz Morais:** mas cai na antiga aí.

**Gustavo Akira Uekita:** não? Sim, esse exatamente o ponto, né? É difícil de testar em produção a parte da nova esteira.

  
  

### **00:17:44**

  

**Henrique Luiz Sousa:** Ok.

**Gustavo Akira Uekita:** Por isso que eu falei, enquanto a gente não tem uma um ambiente nosso em produção, né, como a gente tinha em Trps, É interessante, é realmente é um caminho viável, porque o que acontecia antigamente, antigamente a gente tinha trash apps, que era atualizado e a gente podia testar em produção as nossas questões, porque documentos a gente pode mantar o nosso documento com a nossa person,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** né? Então eu acho

**Henrique Luiz Sousa:** Pera

**Gustavo Akira Uekita:** viável,

**Henrique Luiz Sousa:** aí.

**Luiz Morais:** A volumetria é muito baixa, então o risco é pouco.

**Gustavo Akira Uekita:** mas é um alto impacto por causa que é a esteira principal. Agora, se a gente for pensar em desenvolvimento e melhorias, né, pensando em objetivos, né, de quarter, semestre, né, então é realmente é um uma esteira bem importante for pensar por esse outro lado.

**Luiz Morais:** Pronto.

**Gustavo Akira Uekita:** Você acha, Henrique?

**Henrique Luiz Sousa:** Eh, bom, eu acho que a gente já tá com um volumezinho interessante chegando, tá? Eh, deixa eu ver aqui. Eu tô até com o, ó, por exemplo, ontem, vamos ver aqui. Ontem nós tivemos 30 em 20 26 envios de documento, tá?

  
  

### **00:19:07**

  

**Henrique Luiz Sousa:** Então,

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** a minha proposta inicial é a gente passar cinco, desliga, eh, vamos avaliar como que foi a experiência, como que aconteceu tudo, ou, ou pode ser cinco ou 10, sei lá, mas a gente já desliga rapidamente, avalia tudo que que o cliente passou ali, vê se a gente tem amostra suficiente para tirar uma conclusão, se vale a gente deixar um percentual ligado e aí a gente parte para um 50 pra para tentar ir acompanhando a como que fica a conversão, né? Mas a gente precisa ter formas de visualizar como que tá cliente

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** iniciou, terminou, como que foi.

**Luiz Morais:** Perfeito. Eu vou seguir assim. Eh,

**Henrique Luiz Sousa:** He.

**Luiz Morais:** nesse dashboard a gente vê o leite onde ele tá, onde ele passou. Então, caiu aqui com a carta, a gente já olha, pega o logo, vai olhar bem o toposcopia, olha tudo direitinho. Dá para acompanhando até fazer essa questão de passou cinco, a gente fecha. Olha tudo que aconteceu com ele, depois abre de

**Henrique Luiz Sousa:** Tem um outro dashboardzinho bem legal que o Ronaldo fez.

**Luiz Morais:** novo.

  
  

### **00:20:23**

  

**Henrique Luiz Sousa:** Não sei se vocês já viram ele colando aqui no chat para vocês. É, se você for lá na na segunda linha ali, ó, tira do total e coloca. Você pode eh filtrar por dia único, por semana, né, ou por algum intervalo de tempo específico que você quer, né?

**Luiz Morais:** Nossa, aqui tem um monte

**Henrique Luiz Sousa:** Tem Tá? Aí só tem que tomar cuidado com o forçar a atualização, que aí se você clicar em em forçar a atualização, ele vai refazer todas as queries. Aí ele dropa toda a base, tudo que ele tem e reconstrói,

**Luiz Morais:** А

**Henrique Luiz Sousa:** né? Aí pode dar uma indisponibilidade porque o RID tá bem demorado para responder.

**Luiz Morais:** Maravilha. Eu vou na próxima Daily me envolver com essa questão aí junto com a

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** documentação. Caso eu termine dependo, eu de forma

**Henrique Luiz Sousa:** Bom, eh, a gente consegue já testar hoje, ô Luiz, isso

**Luiz Morais:** consegue eh só o pessoal terminar de aprovar aí eu já faço o médio.

**Henrique Luiz Sousa:** que o que que precisa ser aprovado na PR,

**Luiz Morais:** R e

**Henrique Luiz Sousa:** tá? Угуm.

  
  

### **00:21:59**

  

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Castelo 49.

**Gustavo Akira Uekita:** tem um per de 19 arquivos pra gente lá

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** ver.

**Luiz Morais:** Eu quebrei a parte já foi.

**Gustavo Akira Uekita:** Eu já coloque eu já eu já vi, coloquei um comentário, é só uma questão de um erro que eu espero que não aconteça, mas se acontecer é bom a gente ter um caminho pro cliente, pelo menos, senão ele fica preso. Mas no demais era só o comentário que eu deixei lá.

**Henrique Luiz Sousa:** Boa. Beleza. Beleza. Bom, vamos ver. Vamos tentar eh iniciar essa validação hoje. Se não der, a gente começa amanhã pela manhã. Mas aí só avisa, por favor, assim, é, pode, a gente pode até mandar lá no canal de core components, ó lá, estamos iniciando a a rout em produção. Nossa estratégia é, sei lá, é pegar 10 leads primeiro na experiência nova, né? ou cinco, vamos, vamos ser mais conservador, pegar cinco leads na esteira nova,

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** avaliar a performance e iniciar o o rollout progressivo depois, caso esteja tudo bem.

  
  

### **00:23:15**

  

**Luiz Morais:** Lad de auto tem até de 1 milhão,

**Henrique Luiz Sousa:** Oi,

**Luiz Morais:** né?

**Henrique Luiz Sousa:** os leads,

**Luiz Morais:** Hã,

**Henrique Luiz Sousa:** não entendi a sua pergunta.

**Luiz Morais:** baixa aqui. Acho que Ah, agora que eu percebi o microfone perdeu Bluetooth descarregou.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** De auto pode ter até de 1 milhão, né?

**Henrique Luiz Sousa:** pode.

**Gustavo Akira Uekita:** Ticket pode até ticket média era

**Luiz Morais:** É, então tem que ter cuidado conta aí contar no

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** 40.000 vendo. 30 40.000.

**Luiz Morais:** salário.

**Henrique Luiz Sousa:** acho que era 40.000 ticket médio, né?

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Contar no salário aí não dá nada. Qualquer coisa

**Henrique Luiz Sousa:** Já pensou ficar perder, pensou perder 10% do meu salário, cara? Pelo amor de Deus.

**Gustavo Akira Uekita:** Nossa S. M.

**Luiz Morais:** Qualquer coisa só vai até de um por um.

**Henrique Luiz Sousa:** Ai ai. Mas beleza, gente. Valeu. Bom, bom dia para todos.

**Luiz Morais:** Valeu, pessoal.

**Henrique Luiz Sousa:** Ча.

**Gustavo Akira Uekita:** Valeu, pessoal. Bom dia,

**Luiz Morais:** Co?

  
  

### **A transcrição foi encerrada após 00:24:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr