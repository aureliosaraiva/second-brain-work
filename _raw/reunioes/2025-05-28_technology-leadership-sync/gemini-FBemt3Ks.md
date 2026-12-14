# ð Anotações  

 28 de mai. de 2025

## Technology Leadership Sync

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Felipe Dias](mailto:felipe.dias@creditas.com.br) [André Paz](mailto:andre.paz@creditas.com) [Diogo Nunes](mailto:diogo.nunes@creditas.com) [Leandro Mendes Ferreira](mailto:leandro.ferreira@creditas.com) [Victor Benjamin](mailto:victor.benjamin@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [~~Bruno Rocha~~](mailto:bruno.rocha@creditas.com.br) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Leandro Oliveira Gomes Corral~~](mailto:leandro.corral@creditas.com)

Anexos [Technology Leadership Sync](https://www.google.com/calendar/event?eid=ZXVtMzlvc2pnaGk2YnM4ODE4aTJzMzRsNGVfMjAyNTA1MjhUMTMwMDAwWiBicnVuby5yb2NoYUBjcmVkaXRhcy5jb20uYnI) [Notes - Technology Leadership Sync](https://docs.google.com/document/d/1sJt3_rjYqY1e7Y396TM4A07i_NuQIbkisJ_h8yFr6HU/edit) 

Registros da reunião [Transcrição](?tab=t.qcnrnm330ttk) 

  

### Resumo

Durante a reunião, os participantes discutiram o gerenciamento de lixo temporário no Grad, alternativas ao Sonar para quality gates e a desabilitação de status check no CI, com Rafael Leonardo oferecendo apoio da Foundation. Abordaram também a cobertura de testes sem Sonar, a possível utilização do Creditas Dev para métricas e as preocupações com o quality gate sem o Sonar, com Jonattas Pedroso levantando pontos importantes sobre validação de regras e supressão de alertas. A efetividade na resolução de vulnerabilidades, a revisão de acessos ao Grafel e o uso do MD People para dados atualizados foram outros tópicos discutidos, com Aurelio Saraiva e Felipe Dias oferecendo explicações e sugestões, e André Paz expressando preocupações sobre a consistência dos dados. Por fim, Renato Zannon levantou a questão das licenças do Docker Desktop devido ao aumento de preço.

### Detalhes

  - **Gerenciamento de Lixo Temporário** Renato Zannon mencionou a importância de remover do Grad quaisquer alterações no Hub para evitar esquecimentos futuros. Aurelio Saraiva concordou, explicando que se ninguém chamar um recurso temporário, ele permanecerá como lixo temporário. André Paz acrescentou que geralmente é uma tarefa separada no pipeline do BitChamber.
  - **Alternativas ao Sonar para Quality Gate** André Paz questionou a dependência do Sonar para quality gates, especialmente para verificar a redução na cobertura de testes, já que o Sonar apenas mostra o diferencial da métrica. Ele sugeriu buscar alternativas que não dependam do Sonar, como a criação de uma tarefa para suprir essa necessidade, considerando que a cobertura de testes é algo que já é rodado nos projetos ([00:00:50](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.dto0b88hugo8)).
  - **Desabilitação de Status Check no CI** Rafael Leonardo informou que a desabilitação do status check no CI é atualmente restrita e ofereceu o apoio da Foundation para auxiliar nesse processo, solicitando um ticket com a lista de repositórios necessários ([00:00:50](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.dto0b88hugo8)). Renato Zannon sugeriu que essa desabilitação poderia ser automatizada, pois o status check vem como um GitHub app do Sonar. Aurelio Saraiva afirmou que é possível varrer os repositórios VIP e remover em massa esses checks, com exceção das customizações via Git ([00:02:14](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.vsohf5tyonjm)). Rafael Leonardo concordou e mencionou que os insights da organização no GitHub poderiam ajudar ([00:03:28](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.pk5vk78ume61)). Ficou acordado que a Foundation fará o melhor esforço para desabilitar centralizadamente, mas a análise individual por repositório ainda será necessária ([00:04:27](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.73aydvc3gq3k)).
  - **Cobertura de Testes sem Sonar** Rafael Leonardo abordou a preocupação com a regressão da cobertura de testes sem o Sonar e propôs entender em conjunto alternativas para essa funcionalidade específica ([00:04:27](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.73aydvc3gq3k)). Victor Benjamin compartilhou a experiência de usar um plugin do Gradle Cover em um projeto Kotlin para verificar a cobertura mínima na pipeline. André Paz confirmou que esse plugin permite estabelecer um mínimo de cobertura, mas observou que talvez não haja o recurso de comparar o diferencial de cobertura como o Sonar faz ([00:05:57](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.tqmbo9wz25as)). Ele sugeriu adotar o plugin como paliativo para manter uma cobertura mínima nos projetos ([00:07:31](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.x7css5dkpcnq)).
  - **Utilização do Creditas Dev para Métricas de Cobertura** Eduardo Costa questionou se o Creditas Dev (Backstage) poderia ser usado para enviar métricas de code coverage, similar ao que é feito com métricas de versionamento de bibliotecas ([00:07:31](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.x7css5dkpcnq)). Aurelio Saraiva explicou que o Backstage pode receber o número consolidado da cobertura, mas não se propõe a detalhar a cobertura por classe ou verificar aprovação/reprovação. Ele esclareceu que o Backstage consome informações de outras ferramentas para gerar visualizações unificadas, mas não armazena o diferencial de cobertura ([00:08:57](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.fvmqcq1pimw2)). André Paz mencionou a possibilidade de agregar os relatórios de cobertura com os diferenciais como artefatos nas builds do GitHub Actions. Renato Zannon lembrou que os relatórios geralmente já têm suporte HTML para visualizar detalhes da cobertura por arquivo e pacote ([00:09:57](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.x0gpfpo9x6s2)).
  - **Preocupações com o Quality Gate sem Sonar** Jonattas Pedroso expressou que a maior preocupação com a ausência do Sonar é o quality gate para validação de regras, especialmente em projetos de modernização com código legado. Ele mencionou que para .NET existem algumas validações locais no Visual Studio, mas uma alternativa para as regras customizadas do Sonar seria interessante ([00:11:02](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.79nb33qnvzbs)). André Paz mencionou que para Kotlin, o Detekt já filtra muitas coisas antes do Sonar, com muitas regras similares, e é comum configurar no hook do Git para evitar commits com problemas ([00:12:19](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.fsqcov53abip)). Ele reconheceu que algumas métricas como o Code Complex são exclusivas do Sonar, mas o Detekt cobre várias outras ([00:13:48](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.n1cilts3qf1s)). Jonattas Pedroso levantou a questão da supressão de alertas, que o Detekt não permite. Ele também mencionou que o Sonar facilitava a validação apenas do código novo por commit ([00:14:58](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.bt6n7bkp88hr)). Renato Zannon suspeitou que seria possível criar um script baseado no Bit para considerar apenas as alterações a partir de um determinado commit ([00:15:53](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.t6uhj27ibpo2)).
  - **Efetividade na Resolução de Vulnerabilidades** Aurelio Saraiva não tinha contexto sobre o item da efetividade da resolução de vulnerabilidades. Leandro Mendes Ferreira mencionou uma conversa com Thiago sobre a queda na quantidade de vulnerabilidades graves ou altas ser menor em comparação com médias e baixas, possivelmente relacionado à atualização de linguagens e frameworks ([00:15:53](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.t6uhj27ibpo2)). Felipe Dias comentou sobre problemas em projetos Python, onde mesmo após o update do lock, algumas bibliotecas precisavam ter suas versões especificadas para serem desconsideradas na análise de segurança, como no caso da biblioteca RSA ([00:17:21](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.y1bylmyh8l13)). Renato Zannon observou que esse item era antigo no histórico do documento. Aurelio Saraiva ressaltou a importância da atualização da stack (Spring Boot, Docker) para resolver várias vulnerabilidades de uma vez, evitando gastos contínuos com correções pontuais em stacks desatualizadas ([00:18:49](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.r7o2bek89tsq)).
  - **Revisão de Acessos ao Grafel com Autenticação** Jonattas Pedroso questionou o progresso da discussão sobre as URLs do Grafel que utilizam autenticação de forma interna e externa. Aurelio Saraiva respondeu que não houve avanço devido a problemas de agenda no canal dedicado a esse assunto. Jonattas Pedroso reiterou a importância de dificultar essa exposição e tentar fazer um inventário ([00:20:06](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.klc5ta23hezx)). Aurelio Saraiva informou que a lista de aplicações com Grafel é fácil de obter, pois é padronizado. Ele explicou que o problema principal é que o Grafel está aceitando qualquer tipo de token JWT, sem controle de acesso por tipo de usuário (aplicativo, API client), permitindo consultar qualquer dado mapeado, inclusive dados de outros usuários logados. Ele citou o exemplo crítico de um mesmo BFF de Grafel sendo usado para lead form e backoffice, expondo informações sensíveis do backoffice com um token de cliente ([00:21:13](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.1229o8bvouz7)). Renato Zannon reconheceu o problema, identificando-o como um tipo de vulnerabilidade IDOR, e sugeriu explorar soluções como autorização a nível do Kong e o padrão initial/current principal para mitigar ([00:22:21](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.tql0ig7n08mq)). Ele também apontou a necessidade de awareness e documentação sobre o tema. Aurelio Saraiva enfatizou a dificuldade de gestão contínua dessas permissões via code review e sugeriu pensar em outras estruturas e guard rails, como evitar o uso do mesmo BFFID para aplicações internas de backoffice ([00:23:38](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.jw233ofhxne5)). Renato Zannon concordou que é um problema difícil de resolver completamente, mesmo com ferramentas de detecção automática ([00:25:02](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.r9kvm8p2w316)). Ficou acordado em expandir a discussão no canal específico para buscar mitigações em PLSC. Felipe Dias mencionou a possibilidade de bloqueios a nível de banco de dados para restringir o acesso ([00:26:11](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.v0w3uisc7jxg)).
  - **Uso do MD People para Dados Atualizados** André Paz levantou preocupações sobre a dependência de dados atualizados de Person para o mundo de pós-originação, como endereços e contatos para emissão de boletos, devido a inconsistências e sobrescritas na base compartilhada ([00:28:36](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.6qtvcuaxqccb)). Aurelio Saraiva explicou que esse é um problema de concepção do Person V1, onde produtos sobrescrevem dados uns dos outros sem controle, e que o Collection está se conectando à última versão, que pode não ser confiável. Ele recomendou conectar a uma versão específica e usar patch para atualizações ([00:31:22](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.al8uwm191asn)). André Paz argumentou que precisa trabalhar com o dado atualizado do cliente, que muda após a originação ([00:33:30](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.a1hhoz8yyx22)). Aurelio Saraiva informou que o Person V2 está em desenvolvimento para resolver esses problemas com uma base de dados mais confiável e controle de acesso. Ele sugeriu que, a curto prazo, fixar uma versão do Person seria mais rápido do que replicar os dados ([00:34:36](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.dwtprei3d7jk)). Ele também alertou que o problema de sobrescrita aumentará com a entrada do novo consignado, devido ao maior overlap de clientes entre produtos ([00:35:42](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.v70rjf7i5ikt)). Aurelio Saraiva reforçou a sugestão de usar uma versão específica do Person. André Paz mencionou que já utilizam versionamento, mas a necessidade é de um dado cadastral atualizado, o que ainda exigiria um fluxo de coleta e alteração em Person. Aurelio Saraiva reiterou que outros produtos utilizam versões fixas do Person V1 dessa forma ([00:37:38](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.4i0y4mmintdz)). André Paz levantou a questão de dados para cobrança que podem não estar necessariamente vinculados à pessoa, mas são importantes para o processo de pós ([00:38:35](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.d3uzgeowddwu)). Aurelio Saraiva concordou. Felipe Dias sugeriu considerar o uso do MD People (MDM), que contém dados estáticos e com baixa latência, mencionando que o marketing já o utiliza. Ele propôs que, se necessário, um MD de cobrança poderia ser criado e consumido via mesma API ([00:39:18](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.esfkt2rvlxld)). Ele lembrou de discussões anteriores sobre a possibilidade de dar um override no dado do MD ([00:40:34](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.j7ylpx79r5gd)). Felipe Dias explicou que o novo consignado utiliza o MDM para dados de precificação dinâmica e que um produto de dados poderia ser criado para atender a necessidade de edição de dados, correlacionando bases e priorizando com a gerente de produto de dados, Mirela. Aurelio Saraiva considerou essa abordagem mais viável do que criar uma base paralela. Leandro Mendes Ferreira reforçou que o MDM é uma base paralela focada em dados atualizados do cliente ([00:41:44](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.6upwx4lbabdx)). André Paz expressou insegurança sobre o MDM considerar como principal base os dados de seus próprios serviços que precisam da informação atualizada, criando um loop ([00:43:02](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.lq1yywfk2fnf)). Aurelio Saraiva comparou isso com a situação atual de consumir informações do Person para gerar boletos ([00:44:10](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.5kgc9pcthou8)). Felipe Dias reforçou que é possível dar override nos dados do MDM ([00:40:34](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.j7ylpx79r5gd)). Ficou acordado em discutir o uso do MDM para resolver a questão ([00:48:51](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.i1up2gdlpkj6)).
  - **Sincronização entre ALF e Person** André Paz questionou a causa de múltiplos contatos de uma mesma pessoa terem a mesma data de atualização no Person. Aurelio Saraiva explicou que houve uma sincronização recente (SNC) entre ALF e Person, onde todos os CPFs do ALF foram vinculados ao Person ([00:45:15](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.nnzprr7gl08c)). As chaves de autenticação (e-mail e telefone) do ALF foram replicadas no Person com o tipo "account" (somente leitura, manipulado via KFCA), o que explica muitos contatos com o mesmo horário de atualização devido ao batimento na produção inteira (8 milhões de contatos) ([00:46:13](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.d0mv645f6cwt)). André Paz esclareceu que o problema é que uma mesma pessoa tinha contatos de diferentes tipos, todos com o mesmo timestamp de atualização. Aurelio Saraiva reiterou que o Person V1 permite sobrescrever todos os dados de uma vez, inclusive a lista de contatos, com o mesmo timestamp ([00:47:08](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.kmexb2g7m5i5)). Ele reforçou que confiar na última versão do Person não é seguro devido à falta de controle sobre as alterações ([00:47:58](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.9sjp4f9y454m)).
  - **Licenças do Docker Desktop** Renato Zannon mencionou uma conversa no canal sobre as licenças do Docker Desktop, cujo preço aumentou significativamente. Ele informou que há poucas licenças sobrando e será necessário verificar quem está usando e considerar liberar licenças. Ele propôs discutir no canal a necessidade do Docker Desktop em MAC e se alternativas deveriam ser consideradas devido ao custo ([00:49:54](https://docs.google.com/document/d/1UFpwqCPn_f_LHERsruSsonkgx8ZJCHitTA5FBemt3Ks/edit?ouid=108913238464406425154#heading=h.lj37lc7o46jv)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OML87Kgibf8BYQZy6eQQDxITOAIIigIgABgFCA)

# ð Transcrição  

 28 de mai. de 2025

## Technology Leadership Sync - Transcrição

### 00:00:00

   
**Eduardo Costa:** É só é se ninguém chamar,  
**Aurelio Saraiva:** Uhum.  
**Eduardo Costa:** né?  
**Aurelio Saraiva:** É, se ninguém chamar, ele vai ficar ali,  
**Eduardo Costa:** Vai  
**Aurelio Saraiva:** né?  
**Eduardo Costa:** ser um lixo temporário,  
**Aurelio Saraiva:** É,  
**Eduardo Costa:** digamos assim.  
**Aurelio Saraiva:** não que o problema, sabe? Mas é só para que não é um bloqueio ali, né? Para seguir depois, né?  
**André Paz:** Geralmente é uma tesque separada mesmo. Vai quebrar é no pipeline lá do bit chamar.  
**Renato Zannon:** só diria que se vai precisar mexer no Hub já remove do grad também, porque senão a chance de esquecer depois é quase infinita.  
**Aurelio Saraiva:** Sì.  
**André Paz:** Concordo. Eu só tô pensando aqui na questão. Nós vamos ficar sem o sonar. a gente tá falando, ah, a gente usa o Sona para quality gate ali,  
**Jonattas Pedroso:** Ah.  
**André Paz:** principalmente a, pelo menos assim, o que eu lembro ali, que é o uso principal do pessoal, é para fechar as as reduções nas coberturas dos testes. Só que as coberturas dos testes, na verdade, o sonar não faz nada. A gente roda isso nos projetos e sobe para ele.  
   
 

### 00:00:50

   
**André Paz:** A única coisa que ele faz é o DIF da métrica. Tô pensando se a gente não consegue achar talvez uma alternativa de resolver isso sem depender do sono, que no afinal das contas a cobertura do teste já é a gente que roda. Se a gente não consegue montar uma tesquezinha, alguma coisa ali que talvez supra essa necessidade, já é um um já é melhor do que ficar sem nada, né?  
**Rafael Leonardo:** Eh, pô, perfeito, André. Eu acho que só antes de reagir a isso, eu queria comentar sobre a desabilitação do status check no CI, que é algo que é restrito hoje. Eh, pô, se não tiver programa por você para vocês, eh, o que a gente pode fazer é no comunicado paraa engenharia sinalizar que, eh, pô, Fundation tá disponível para para apoiar nisso, a gente vai precisar de um ticket com uma lista de repositórios que precisam eh deixar de ter esse status cheque. Aí a gente consegue eh contribuir com, enfim, com com esse offloading de coisas que vocês estariam puxando. Acho que pros times, pros projetos que vocês eh puderem desabilitar o o status chefe perfeito. Eh, e a até caso algum projeto acabe passando, é importante que os times saibam que vocês podem, mas, eh, num primeiro momento a gente pode contribuir com isso também, se for mais conveniente, sem problemas.  
   
 

### 00:02:14

   
**Rafael Leonardo:** Ah, e aí  
**Renato Zannon:** Só reagir nesse ponto específico, tava mão levantado para outro assunto, mas só porque comentou, eh, isso é algo que me soa bem automatizado. do tipo, porque o status check ele vem como eh um app, um GitHub app do Soner, né? do tipo, a gente roda o Soner dentro da pipeline, mas ele faz o upload pro sonar e depois o quality gate desce como um check separado na parte do build padrão da aplicação. Tô com a sensação de que algo que seria eh automatizável aí e aí talvez desse até menos trabalho do que fazer as centenas de repos um a um.  
**Aurelio Saraiva:** Eh, posso posso reagir isso aí, tá? Eh, a gente consegue, tá, eh, tranquilamente, tá, varrer todos os rap aí, VIPI, tá? Eh, pegar todos os check que estão aí via bloc branch da default, tá? E porque assim, eh, a os reposs que tão com sonar como  
**Renato Zannon:** Er  
**Aurelio Saraiva:** validação automática, tá? Eles vão eles vêm de uma forma padronizada, tá? Aí o que vai fugir é os repositórios que a pessoa customizou via Git a validação do solar, tá?  
   
 

### 00:03:28

   
**Aurelio Saraiva:** Aí essa é outra análise ali que tem uma bloqueio também, tá? Mas isso dá pra gente bloquear, quer dizer, dá para remover em massa, tá? Esse esse check aí, tá?  
**Rafael Leonardo:** É o que é o plugin, no caso, né? que foi customização de pipe e marcação de status check da pipe e a gente teria que eh  
**Aurelio Saraiva:** Isso,  
**Rafael Leonardo:** eh ter uma análise mais criteriosa  
**Aurelio Saraiva:** isso. Mas  
**Rafael Leonardo:** a  
**Aurelio Saraiva:** a  
**Rafael Leonardo:** nível  
**Aurelio Saraiva:** gente pode  
**Rafael Leonardo:** de  
**Aurelio Saraiva:** gerar  
**Rafael Leonardo:** projeto.  
**Aurelio Saraiva:** um relatório, um relatório com ação de Ro já com essa eh com essas análises aí, tá? Porque normalmente o nome da da execut que estão lá como bloqueando, né, quase sempre é é padronizado, né, quality gate ou coisa assim, né, a gente consegue fazer um filtro e já identificar quais são as eh quais são os repositórios que tem algum cheque relacionado a isso. Não vai pegar todos, tá? Mas a gente consegue pegar uma grande maioria de uma vez só, tá?  
**Rafael Leonardo:** Não, total. É, a, a parte de insites do da organization no GitHub para Jobs possivelmente e sirva como como B star para isso.  
   
 

### 00:04:27

   
**Rafael Leonardo:** Acho que o que a gente pode assumir é que eh e inclusive comunicar isso, a gente vai best effort em Foundation tentar desabilitar isso de forma centralizada paraa maior quantidade de projetos possíveis, mas eventualmente alguma coisa pode passar e aí vale eh a análise repositório a repositório, conforme a galera for percebendo. antes da data de ativação, pode abrir um ticket, a gente apoia depois também, mas como isso eventualmente bloqueia a pipeline, a gente pode eh contar com esse fórum, caso se a gente tenha eh eh algum alguma questão de de agilidade, enfim, né? ou ou algo nesse sentido, mas perfeito. Inclusive habilitei o Gemini Notaker aqui porque tava perdendo pacote, tomando note. Eh,  
**Victor Benjamin:** M.  
**Rafael Leonardo:** e aí, pô, acho que voltando pro ponto inicial do pass, que era eh o principal us case que a gente tem eh que é que é report de, eh, garantir que a gente não vai ter regressão de eh teste coverage. Ah, cara, assim, perfeito, se essa é a funcionalidade que mais faz, que mais faria falta no primeiro momento com a ausência do Soner, eh, a gente pode tentar entender em conjunto quais quais eh alternativas para substituição do Soner, eh, nesse  
**Aurelio Saraiva:** Не.  
**Rafael Leonardo:** para essa funcionalidade do sonar, a gente consegue tentar trazer.  
   
 

### 00:05:57

   
**Rafael Leonardo:** Acho que vai ser bem mais acionável do que eh buscar todas as capacidades no em um eventual instituto.  
**Victor Benjamin:** Eh, no, depois que o Rafa tinha falado dessa depreciação do do sonar, eu precisei configurar um um projeto novo e a gente decidiu usar um plugin eh do Gradle Cover, né, no projeto Cotlin aqui, que faz essa parte de cobertura e faz essa verificação. E lá na pipeline, se se der se der um erro, ele ele para, né? Ele verifica essa questão da da cobertura mínima, tá? Então tem tem essa opção.  
**André Paz:** que na verdade ele tem  
**Eduardo Costa:** Yeah.  
**André Paz:** o plugin. É, é isso que que eu falei, na verdade a gente põe no gradle ali, a gente roda toda a cobertura, o tem tem que colocar os plugins no projeto para isso funcionar. E o que a gente só faz pro Son é subir o relatório dessa coisa que a gente rodou ali e configurou manualmente. Se eu não me engano, pelo plugin tem esse recurso mesmo. Dá para você  
**Victor Benjamin:** verificar  
**André Paz:** pelo menos estabelecer ali o mínimo de cobertura esperado pro projeto. Eu  
**Victor Benjamin:** isso.  
**André Paz:** pelo menos não me lembro de ter encontrado configurações no sentido como a gente usa do sonara ali, que é o DIF, né, que ele pega e fala: "Pô, você você baixou a cobertura, tava em 93%, esse teu PR aqui botou em 91 e e não, isso não era desejável.  
   
 

### 00:07:31

   
**André Paz:** É um é um check que eu sei que o Sona faz, eu pelo menos não me lembro de ter encontrado no plugin esse, mas é uma das coisas que eu acho que a gente pode adotar como paliativo mesmo, cara. Vamos deixar os projetos pelo menos com cobertura mínima ali, né? Já já é alguma coisa, é mais rudimentar do que o que a gente tá fazendo, mas pelo menos a gente não degrada a um ponto de daqui a pouco tá com um projeto com 50% de cobertura só.  
**Eduardo Costa:** É, então o Sonar ajuda hoje muito a dar visibilidade, né? porque você consegue filtrar ali pelo eh pela pelo time, pela tribo, listar tudo e eh até gerar ali uma visão. Eh, eu ia perguntar, não sei se alguém sabe, talvez o Aurélio que já mexeu mais com isso, se o Creditas deve, né, a gente não conseguiria usar ele para eh enviar essas métricas de code eh code coverage. Então, hoje a gente usa ele até para a gente consegue coletar algumas métricas de versionamento de bibliotecas. Eh, nesse caso a gente teria que pensar um como se fosse uma action padrão aqui da Acreditas que como as aplicações já coletam eh o esse valor, se a gente conseguiria mandar para lá e a partir disso a gente conseguir gerar alguma visualização, algum relatório, porque eu acho que hoje é usado isso, sabe?  
   
 

### 00:08:57

   
**Eduardo Costa:** Eu vejo algumas estruturas que o pessoal faz o acompanhamento mensal ou trimestral para ter uma visão ali do como as aplicações estão em relação a algumas métricas e a gente poderia começar nessa parte de teste.  
**Aurelio Saraiva:** eh mandar o número consolidado, a gente consegue fazer isso, tá? Então assim, a gente tem estrutura, beleza? Ó, então a cobertura é de 70%, tá? Agora eu só quero, por exemplo, ter uma camada de visão ali assim para olhar no meu repositório, quais classes estão com cobertura ou e ou não tem cobertura, né? Qual perce, qual vinha passou ou não passou, né? Né? Isso. O o crista dev, no caso o backstage, tá? Ele não se propõe a fazer isso aí, tá? não existe ferramenta. O que normalmente tem vinculado ao backstage, né, são ferramentas à parte, tá? Eh, que a gente contrata, que a gente faz o dessas informações, né? E aí a gente cria camadas de visualizações dentro do crit, né? Para ter uma forma unificada, tá? Mas ele tá consumindo a informação de outro local, né?  
   
 

### 00:09:57

   
**Aurelio Saraiva:** A própria estrutura do backstage não suporta a gente armazenar esse tipo de de DIF, né? Eh, o consolidado sim, tá? Se não quiser só o consolidado, isso é possível a gente mandar, tá?  
**André Paz:** Mas o  
**Rafael Leonardo:** Até  
**André Paz:** os  
**Rafael Leonardo:** nessa  
**André Paz:** difs,  
**Rafael Leonardo:** linha eu Isso,  
**André Paz:** desculpa,  
**Rafael Leonardo:** ó.  
**André Paz:** Rafa, só só reagir ao ao comentário do Aurélio, os DIFS no final das contas são os relatórios também que foi a gente quem gerou. Não dá pra gente botar isso na pipeline para agregar ali como eh artefatos gerados, por exemplo, durante as builds ali e a gente vai na pipeline consultar. Eu não lembro se isso vai encarecer muito ali o nosso custo do GitHub Actions, mas você tem, eu lembro que você  
**Renato Zannon:** F  
**André Paz:** tem uma possibilidade de agregar os artefatos ao a a build ali ao job e poderia ficar ali os relatórios, por exemplo, com esses difs ali de quais foram as classes, quais foram os resultados da cobertura. pessoal, a gente fazer isso, colocar isso na pipeline.  
**Renato Zannon:** e geralmente as tuas já eh tem o suporte geral no relatório HTML e tal que você consegue olhar, tipo, não só o percentual tal, eh, É, mas cara, qual é o arquivo que tá com principal baixo?  
   
 

### 00:11:02

   
**Renato Zannon:** Qual que é o package? Enfim.  
**Jonattas Pedroso:** É, honestamente, acho que o a questão do coverage é o menor dos problemas aqui. Eh, aqui que a gente usa mais até DNET, a gente consegue gerar local e tudo mais, gera os artefatos, não tem problema. A minha preocupação é mais com o quality gate mesmo, para validação das regras e tudo mais, a gente fazer esse esses validamentos que já pegava ali no pipeline, né? que a gente tava, principalmente aqui, que a gente tá numa pegada de eh modernizar algumas aplicações, principalmente tem muito legado, eu tava aplicando em todos os projetos aqui para código novo, o que é uma baita vantagem, né? Porque obviamente se eu aplicar pro projeto inteiro não roda mais nada. Então assim, mas tá código novo, a gente tava indo na regra do escoteiro, né, de deixar o ambiente um pouco melhor. É, então isso que me preocupa mais, assim, acho pra DNET tem algumas coisas que dá para validar, porque ele já roda algumas questões aqui no no próprio Visual Studio, mas acho que seria interessante a gente ter uma alternativa assim, principalmente para as regrinhas que a gente configurava ali no sonar para ele apresentar e tudo mais, principalmente algumas regras customizadas que ajudavam a melhorar a qualidade do código que a gente tava mergeando ali, né?  
   
 

### 00:12:19

   
**Jonattas Pedroso:** Não sei se a já tem um plano para isso.  
**André Paz:** você diz aquelas regrinhas  
**Renato Zannon:** Ja.  
**André Paz:** mesmo de eh ah code complex e aquelas outras coisas.  
**Jonattas Pedroso:** Isso, mantenidade, usage, performance, esse tipo de coisa.  
**André Paz:** Eh, eu acho que o problema maior que a gente vai ter de perder o sonar é a questão para, né, as as várias plataformas ali do Dnet. realmente eu não conheço muito do que que a gente tem de opção, mas falando do sonári ali especificamente no mundo do cotlin, cara, o detect ali já filtra boa parte das coisas antes mesmo de subir pro sonar ali. Ele tem boa parte das mesmas regras e a gente normalmente coloca no o projeto nem builda, a maioria dos projetos, pelo menos ali que eu na nos times ali com que eu trabalho, a galera botou isso no hook do do Git, do Git. Então assim, você nem comita sem passar pelo detect, o commit falha porque você não  
**Jonattas Pedroso:** อ  
**André Paz:** tá passando no detect. E ele filtra boa parte dessas coisas. Tem algumas métricas ali que são exclusivas do sonar, o negócio de Code Complex, se eu não me engano, é uma que eles inventaram a métrica deles ali, que não é um negócio disponível em mais nenhuma outra ferramenta, que foram eles que inventaram Code Complex, é cognitive complex, se eu não me engano, eles têm uma métrica específica, tem umas duas métricas ali, pelo menos que eu lembro que eles inventaram, que são as métricas até boazinhas e que  
   
 

### 00:13:48

   
**André Paz:** a gente talvez fique sem, mas o detect, por exemplo, eu sei que ele cobre  
**Jonattas Pedroso:** Так.  
**André Paz:** várias dessas outras. Então a gente também não fica completamente descoberto no mundo do cotlin se a gente tiver com o detect atualizado e configurado, né, corretamente nos projetos ali. A gente perde talvez os relatórios ali, embora nesse formato, é como eu falei, no no nos times ali com que eu trabalho, você nem consegue comitar já o código errado. Ele já te obriga antes mesmo de  
**Jonattas Pedroso:** Угу.  
**André Paz:** você poder, né, subir o o comit pro para abrir o PR.  
**Jonattas Pedroso:** você dá, você não dá supress, né? Essa  
**André Paz:** É,  
**Jonattas Pedroso:** é a questão.  
**André Paz:** é. Não,  
**Jonattas Pedroso:** É,  
**André Paz:** então  
**Jonattas Pedroso:** então  
**André Paz:** vai ter esse problema.  
**Jonattas Pedroso:** o problema é projeto inteiro. O meu o meu caso aqui vai ser por código novo, né? porque eu conseguiria ativar isso pro projeto. Inclusive para para Node também, para Typ Script, a gente tem algumas aplicações, dá para ativar isso aqui pro projeto. É, eu só não aí esse conhecimento mesmo, meu mesmo eu não sei se a gente consegue fazer por alteração de código, porque se eu ativar aqui análise de código, que análise de código estática aqui no build que dá para fazer local mesmo, aí é mais configurar um arquivo de rol set ali na no projeto, ele vai travar o projeto e não roda.  
   
 

### 00:14:58

   
**Jonattas Pedroso:** Então assim, um dos grandes ganhos ali que a gente tava tendo era para código novo mesmo, né? Porque ele conseguiria fazer essa distinção por comit. Então assim, mas beleza, entendi que a mesma abordagem para cotlin dá para funcionar no no Typecript aqui, dá para funcionar no DNET. Acho que eu vou ter que mais uma alternativa de como fazer isso rodar para código novo, porque pra gente continuar nessa regra aqui do nessa estratégia do triangulamento do código legado, né?  
**André Paz:** Uhum.  
**Jonattas Pedroso:** M.  
**André Paz:** Geralmente tem uma uma lista de exceções que você consegue configurar nessas ferramentas. Não sei se no do do DNET tem no detect dá dá para você colocar e falar: "Cara, esses arquivos aqui, essas regras não rodam". Então você  
**Jonattas Pedroso:** Ah, mas é por arquivo, né? A a a  
**André Paz:** eh  
**Jonattas Pedroso:** minha teta  
**André Paz:** arquivo  
**Jonattas Pedroso:** é o código, é o código novo mesmo, né? O docard  
**André Paz:** Eh,  
**Jonattas Pedroso:** estava pro código novo. Então assim, a cada commit que jogava, se eu mexesse só numa numa function ali, ele validava só a function.  
   
 

### 00:15:53

   
**Jonattas Pedroso:** Independente se a classe tem 5.000 linhas e um monte de coisa ali, tá zoada ali de performance, manutenabilidade, ele conseguiria fazer esse detect só da function.  
**Renato Zannon:** Eu  
**Jonattas Pedroso:** Isso tava sendo, talvez eu vou ter que achar uma alternativa para isso, né? E se o Sonar dava uma boa mão na roda com isso aí. Yeah.  
**André Paz:** verdade. M.  
**Renato Zannon:** eu suspeito que dá para escriptar baseado no bit, então, por exemplo, colocar um determinado commiteline e aí você só considera os artistas que foram alterados a partir daqui. Eh, mas e só comentar de talvez a gente ir pra próxima, porque a gente tem outros assuntos que a gente já foi aqui do nosso tempo. Eh, bom, o Diogo não está aqui. Eh, mas o próximo item seria a efetividade da resolução de vulnerabilidades. Eh, não sei exatamente o que que ele tava pensando em abordar aqui, mas eh alguém tem contexto? Que que puxar?  
**Leandro Mendes Ferreira:** Não  
**Aurelio Saraiva:** Ну,  
**Leandro Mendes Ferreira:** tenho contexto, mas eu tive uma conversa aqui com o Thiago e ele tinha me falado de alguma coisa que sobre a queda da quantidade de vulnerabilidades graves ou altas, que tinha caído pouco, tinha caído muita vulnerabilidade média e baixa, entendeu?  
   
 

### 00:17:21

   
**Leandro Mendes Ferreira:** Mas eu não tenho certeza. Então eu acho que alguma coisa em sentido sobre aquela a ideia de da troca do de atualização dos das linguagens e dos frameworks. Mas aí foi o que eu vi no corredor, tá? Então não tem, não posso dizer por ele.  
**Felipe Dias:** Acho que a gente chegou a discutir isso um pouco aqui. Será que só não faltou remover? Não, eu até tinha comentado sobre um caso, casos assim de projeto Python, que mesmo fazendo o update ali do do Lock, ainda ficava algumas bibliotecas que a gente precisava adicionar lá na especificação do  
**Leandro Mendes Ferreira:** Sì.  
**Felipe Dias:** projeto, especificar a versão para para ser desconsiderada ali da da análise de segurança, sabe? É, é, isso tá acontecendo muito com a biblioteca, isso para Python, né, RSA, que aí eu tenho que especificar a versão ali na no onde eu coloco a a listagem da das dependências. Aí eu coloco lá RSA e coloco a versão que é do PET e acho a 11 também tá com esse problema. Então, tipo, por mais que você zere, você ganha para esses casos mais uma ou umas duas vulnerabilidades, sabe? Tipo, você zera as que estavam anteriores e ganha ganha duas novas, duas, três novas. Aí você tem que olhar ali na análise de segurança e adicionar manualmente a a versão.  
   
 

### 00:18:49

   
**Renato Zannon:** Eu  
**Felipe Dias:** E aí foi isso que eu tinha comentado anteriormente. Aí eu não sei se tem mais alguma coisa além disso.  
**Renato Zannon:** olhei pelo histórico aqui do documento. Esse item é antigo mesmo. Acho que a gente só foi clonando ele. Acabou faltando aqui.  
**Aurelio Saraiva:** Eh, mas eu acho que o vale aí esse ponto novamente aí, né, que é não necessariamente com isso aí, né, mas é o o que eu levei lá, por exemplo, do atualização da nossa steack, né? Então assim, como é que a gente resolve, né, também vários pontos de vulnerabilidades aí, né, fazendo atualização da do Spring Boot, Docker, tudo de uma vez só aí, né, que o que a gente precisa sabe porque assim, a gente tem vários gastos aí, né, para resolver vulnerabilidade pontuais, né, coisas pequenas, né, em stack que tá, por exemplo, na 27 ainda, sendo que eu vou ter que voltar pôr novamente aí para fazer o upgrade da dessa dessa stack em algum momento novamente. Ou seja, né, a falha de segurança ela vai voltar, né, por exemplo, pelo menos os números da fala de segurança vai voltar, né? Então, talvez se a gente voltar para a gente investir aí em fazer o upgrade da nossa infraestrutura, né, nossa nosso stack, né?  
   
 

### 00:20:06

   
**Jonattas Pedroso:** Falando em vulnerabilidade, aquele tema, mas um uma perspectiva diferente, aquele tema que você trouxe, Aurélio, sobre as URL que a gente tá fazendo graphic, que tava utilizando autenticação e tudo mais de forma interna externa e que tinha alguns bons pontos pra gente levantar aqui. Gente progrediu com isso.  
**Aurelio Saraiva:** Ah, não, resumindo, não. A gente tinha uma um canal ali para falar sobre esse ponto e deu alguns problemas de agenda e acho que a gente esqueceu, né, Rafa? aquele canal lá sobre rever os acessos à permissões do congre, né?  
**Rafael Leonardo:** todo mundo saindo de férias, cara.  
**Jonattas Pedroso:** Mas poderia, a gente dificuldar que as aplicações nossas que tinham usavam graphic tinha esse tipo de exposição e minimamente tentar fazer esse inventário, né? Só que sabe, tipo assim, eu tô eu tô numa tem uma isso aqui na minha lista aqui, mas eu não toquei isso. Queria saber se alguém avançou nesse ponto, qual que seria o próximo passo, só pra gente não deixar esse assunto, tipo, a orelha trouxe e aí a gente foi  
**Aurelio Saraiva:** É  
**Jonattas Pedroso:** embora com  
**Aurelio Saraiva:** assim,  
**Jonattas Pedroso:** ele, né?  
   
 

### 00:21:13

   
**Aurelio Saraiva:** a lista  
**Jonattas Pedroso:** esqueceu.  
**Aurelio Saraiva:** de aplicações com grafel é bem fácil da gente pegar, tá? Eh, dá para pegar isso porque é tudo padronizado, né? Mas eh a gente pode pensar em aí alternativa para contornar essa questão do dos problemas do Grafel aí, tá? Eh, os os alunos não tava aqui, né? Eu acho que nessa nesse papo, né? D para contexto que acontece os alunos é que a gente tem graphel aí com aceitando qualquer tipo de token JWT, tá? Dentro do em si. E aí a gente tem eh a gente não tem controle de exessão se é usuário, se é IPI client, ou seja, a gente pode expandir uma query de graph e consultar tudo que tiver mapeado no grapho, né, com qualquer token, tá? Eh, inclusive no aplicativo, né? Então, assim, através de um token de aplicativo, passando os parâmetros corretos de uma query, eu posso obter dados de outro usuário eh logado, né? a gente não tem controle desse ponto. E aí a gente tem alguns outros cenários aí assim um pouco mais crítico, onde o mesmo BFF de graphic tá sendo usado tanto pro lead form quanto paraa ferramenta de backoffice, ou seja, a quantidade de source mapeado nele ali é muito maior.  
   
 

### 00:22:21

   
**Aurelio Saraiva:** Ou seja, eu consigo através de um token de cliente, um token de parceria, qualquer um, eh, por exemplo, obter uma lista de todas as empresas parceiras de benefícios, né, ou várias outras informações que são exclusivamente da área de formalização ou crédito, porque tá dentro do backoffice, né? Então, a gente tem uns problemas aí de eh de acesso com grafel que a gente expõe e disponibiliza tudo, né?  
**Renato Zannon:** Só reagir nesse ponto rapidinho aqui. F. Eh, cara, acho que a gente não vai resolver esse problema aqui, mas eh tem alguns componentes aí. Eh, tem questão de autorização a nível do Cong, que a gente pode ajustar. Tem coisa do que é que é fácil de fazer para bloquear tipo de usuário. Eh, não me parece exclusivo de graphic. Esse tipo de vulnerabilidade pode acontecer rest também, mas é mais fácil de acontecer em grafic. Isso aí geralmente é chamado de idor, né? eh indirect  
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** eh object reference, esqueci agora, mas eh tem um nome específico que é quando você aceita uma referência e não considera se aquela referência deveria ser acessível por aquele usuário ou não. Você só aceita. Eh, cara, acho que a gente vai ter que explorar isso um pouquinho mais.  
   
 

### 00:23:38

   
**Renato Zannon:** aquele padrão de eh initial principal, current principal, ele ajuda a a evitar esse problema. Se lá no cara que tá depois do backoffice do depois do graf, ele verifica isso para verificar se a sessão começou daquele usuário de fato. Então dá para mitigar isso. Eh, mas não é uma solução que a gente consegue resolver facilmente de forma global. Aí eu acho que vai entrar uma questão de eh awareness mesmo, talvez puxar alguma talk sobre isso, algum documento sobre isso pra galera, tipo, porque é algo que é fácil de deixar passar, eh, porque é aquele caso clássico que funciona e você não vai se dar conta que dá para fazer daquele jeito, né? Enfim, eh, по  
**Aurelio Saraiva:** Difícil fazer inclusive gestão, né? A gente pode até, beleza, usamos inicial, inicial principal, fazer uma verificação, né? Mas como é que a gente controla isso no dia a dia, sabe? Controla isso PR a PR, né? Porque muitas vezes você precisa de controle no código, né? Eh, eh, beleza, uma resolveria, mas, eh, a gente vai resolver durante o mês, mas depois de seis meses já ninguém mais ninguém mais tá revisando se aqueles só ali assim, né, ou aquela aqueles dados estão sendo expostos, estão sendo tratados, né?  
   
 

### 00:25:02

   
**Aurelio Saraiva:** com os usuários, corretos, né? Então, ou seja, acaba caindo no esquecimento novamente, né? Por depende de code review. Então, eh, eu acho que a gente precisa pensar em algumas outras estruturas, alguma, alguns quad rail, né, pra gente mitigar esses pontos, pra gente não precisar ficar controlando a PRPR, porque eu acha que vai voltar eh voltaria novamente, né, o problema, né? Então a gente precisa pensar em como resolver, tipo, até mesmo criar recursos do tipo, cara, eu não posso usar o mesmo BFFID e para uma aplicação interna de backofice, né? Eh, por eu reduzo o problema, eu reduzo o problema, eu não evito ele, mas eu reduzo a exposição, né? Então, criar mecanismo e com a reir desse tipo, né?  
**Renato Zannon:** É, tem tem algumas coisas aí. É difícil de resolver esse problema de forma completa, tá? mesmo ferramenta de detecção automática, tipo SAS, não vai pegar normalmente. Eh, esse essa classe de vulnerabilidade é a classe de vulnerabilidade mais comum para eh aplicação rest, tá?  
**Aurelio Saraiva:** Sì.  
**Renato Zannon:** É a classe mais comum e a mais impactante porque é mais difícil de detectar automaticamente.  
   
 

### 00:26:11

   
**Renato Zannon:** Eh, mas cara,  
**Aurelio Saraiva:** Угуm.  
**Renato Zannon:** vamos, eu vi que o Rafa me marcou no canal aqui, vamos expandir esse assunto por lá e ver o que que a gente consegue fazer em PLSC para mitigar.  
**Felipe Dias:** Aurélio falou de guard rei, a gente tem que colocar umas guard queen aí resolve. Eh, mas enfim, o o que eu ia comentar é que esse tipo de bloqueio a gente consegue fazer a nível de banco, né? Porque eu acho que esse cenário é porque o acesso tá muito tá muito amplo, né? Eh, eu entendo que tem algumas aplicações, tipo o FIST ali, né? o contage machine learning que de fato precisa ter um usuário com acesso amplo, mas eu acho que para para outras aplicações talvez não seja o caso, né? E aí a aplicação deveria acessar só o que diz respeito a ela e a gente reduziria pelo menos essa superfície de vulnerabilidade, sabe?  
**Renato Zannon:** Er  
**Felipe Dias:** E outra coisa que o horário tinha comentado é tipo assim, a vulnerabilidade volta, né? a gente corrige e volta, vai voltar mesmo. E é aquilo que eu sempre faço da gente precisar ter uma questão mais cultural ou ou tentar automatizar alguma coisa, sabe? Tipo ali no contexto de BSP, o pai falou do detect K, eu fui pego de surpresa, né?  
   
 

### 00:27:25

   
**Felipe Dias:** foi tentar subir uns bagulhos lá, eu comecei a ser barrado. Falei: "Que ódio, mas eu entendo, eu entendo o porquê ali do que que ele tava barrando, mas o que o pessoal tava até comentando ali no contexto de BSP, que eu eu acho arriscado, mas é interessante, falou assim: "Se passa em todos os testes, não já vai direto pra produção, entende? Tipo, não tem, na teoria não, a gente não deveria ter receio, né? Tipo, teste, a cobertura de teste deveria ser ampla suficiente para barrar alterações que gerassem indisponibilidade, né? Nesse sentido, se eu tenho um conjunto de teste robusto e uma cobertura boa, eh, eu poderia, tipo, sair uma nova versão, a gente força a atualização ali. Dá para fazer isso de forma automática. Abre o PR e a gente deixa configurado se o PR, tipo, se passar tudo no PR, segue pra produção. Dá para fazer em dados. Eu não deixo assim porque é arriscado, a gente precisa de um double check ali, mesmo passando em todos os testes, a gente tem um approve ali antes de pra produção, mas eu acho que é um ponto que a gente precisa discutir assim, além de corrigir eh o que que faz sentido a gente automatizar ali de atualização automática assim, sabe?  
   
 

### 00:28:36

   
**Felipe Dias:** Porque senão a gente sempre vai ter um um débito. Se a gente não tem a cultura, a gente sempre vai pagar o pênalti de tempos em tempos, sabe? Tipo, a cada dois anos tem que fazer um um big bang de atualização assim.  
**Renato Zannon:** F.  
**André Paz:** falar então do próximo tema. Eh, a gente tá tendo ali as as mudanças ali na nas APIs de Person e tem começado a aparecer por vários canais ali no mundo de pós- originação, erros, né? a gente tá começando a passar muitos problemas ali. Eh, tá tá bastante orientado pelo que me tem eu tenho conseguido mapear até o momento ali em cima de a gente tem dependências do mundo pós ali, de trabalhar com dados atualizados da pessoa. Em alguns casos ali são dados que não necessariamente foi o o a pessoa quem nos forneceu. Eh, então a gente tá começando a esbarrar com um problema ali muito sério do do da forma como estão acontecendo. algumas das mudanças, algumas das correções como estão sendo feitas em person, cara, a base compartilhada de person para ser usado em pós- originação tá começando a ser questionada. Acho que o Aurélio, né, o pessoal já perturbou bastante o Aurélio ali em cima desse tema, porque o que que tá acontecendo? Não é que a gente precisa da visão do dado como ele entrou, por exemplo, durante o o onboarding do contrato.  
   
 

### 00:30:14

   
**André Paz:** A gente precisa ali de um endereço válido, atualizado da pessoa para conseguir emitir o boleto para ela, por exemplo. Então nós estamos esbarrando em alguns cenários ali que eu não consigo cobrar um cliente, o cliente liga reclamando que ele não recebeu a cobrança e eu não consigo gerar a cobrança e integrar para ele porque eh da forma como tá implementado hoje, a gente tem uma dependência de obter esse dado de persone dado de person. Então, tava querendo trazer isso na discussão aqui pra gente saber como é que a gente lida com esse assunto, porque tá escalando ali os volumes de erros, de problemas, de reclamações. As os clientes estão entrando em ouvidoria ali às vezes porque não estão conseguindo receber os dados. A gente tá fazendo negociação com eles e os e-mails não chegam porque o e-mail que tá cadastrado na base não é o correto, porque da forma como alguns cadastros foram feitos ali ficou impossível de detectar qual era para ser o e-mail usado paraa pessoa. Eh, eu cheguei a me deparar com um caso ali que me mostraram que acho que foi feito um script para atualizar os dados cadastrais. A pessoa tem três e-mails e os três e-mails delas vieram com a mesma data de atualização. Então não se sabe mais qual é o e-mail mais atualizado da pessoa para usar.  
   
 

### 00:31:22

   
**André Paz:** Ela tem três e-mails diferentes e a gente não sabe para qual e-mail mandar. Então é o tipo de problema que tá aparecendo ali com a base compartilhada de person. Eu queria trazer aqui pra gente debater como é que a gente contorna isso. Ah.  
**Aurelio Saraiva:** Boa. É, eu tô numa tradí até um testão lá que eu mandei lá, né? Mas, eh, cara, isso é um problema que existe em Person desde da concepção inicial, tá? Eh, e é justamente por isso, tá, que nenhum produto, eh, se conecta à última versão de Pers, né, eh, ou pelo menos deveria, né, por quê, né? Porque eu tenho sobreescrita de dados, né, de uma de um produto pro outro, eh, de forma arbitrária, tá? Eh, sem nenhum tipo de controle, né? E o problema que tá ocorrendo ali, cara, é que Collection tá se conectando à última versão de person, ou seja, né, eh, não existe garantia que a última versão de person são os dados que vocês estão esperando, né? Então, nesse caso, vocês deviam ali estar conectando uma versão eh específica, né, eh em si e quando fazer a alteração, né, coletar os dados, modificar e fazer um patch novamente na na estrutura, tá?  
   
 

### 00:32:31

   
**Aurelio Saraiva:** Por quê, tá? Eh, assim, aí a gente perde o controle muito fácil. Por exemplo, a gente tem dados que vê de B2B, tá, externamente, e que sobrescreve dados da última versão de um cliente ativo. A gente tem o lead form de out home, que quando a pessoa solicita uma uma solicitação, né, isso passa pelo Aquisition, que automaticamente atualiza a informação de pers na última versão, né, eh, e, eh, sobreescreve novamente, tá? Então, assim, não é só um problema de inconsistência, mas é um problema, no caso do contexto de collection, de finops, né, é um problema grave de segurança. Por quê? Porque eu tô permitindo editar um dado de um cliente arbitrariamente, né, sem nenhum tipo de controle do lado de vocês. Então, eh, o ponto ali tá muito mais nesse, nesse sentido aí, tá? Eh,  
**André Paz:** Eu  
**Aurelio Saraiva:** que até eu expliquei pro pessoal lá, né?  
**André Paz:** tô ligado dessa dessa dessa parte do problema, mas é isso que eu tô trazendo. Eh, no mundo de pós ali, a gente tem essa dependência de lidar com o endereço atualizado do cliente, com o contato atualizado do cliente.  
   
 

### 00:33:30

   
**André Paz:** Então, assim, não dá para eu ficar fixo ao dado de quando ele foi originado. As pessoas mudam de telefone, as pessoas trocam de e-mail, as pessoas mudam de endereço e eu preciso ser capaz de trar trabalhar com essas novas informações. Nem sempre elas entram e atualizam isso no sistema, mas isso tem um impacto muito forte pra gente em pós, porque a gente, por exemplo, não consegue emitir boleto ou a gente não consegue entregar o boleto, não consegue entregar as documentações pro cliente, porque  
**Aurelio Saraiva:** Угу.  
**André Paz:** a gente tá trabalhando com dados desatualizados. A gente tem casos ali no mundo de collections, por exemplo, em que isso aconteceu, que descobriram o telefone do cara, ligaram para ele, ele falou: "Ah, é mesmo, eu troquei de telefone e tal, manda o boleto para mim aqui e tal". E aí a gente não consegue mandar o boleto porque na realidade a gente não consegue atualizar o contato do cara para conseguir emitir esse boleto. Então assim e eu tô trazendo aqui exatamente porque eu queria entender se a gente vai consegue e se vale a pena a gente evoluir para um cenário em que a gente atribui a person essa responsabilidade, certo? ou se eu preciso, na verdade, criar um controle paralelo, eu preciso criar um conceito de endereço de cobrança, de e-mail de cobrança, por onde eu consigo fazer essa manutenção apartada do que é o cadastro centralizado da pessoa.  
   
 

### 00:34:36

   
**Aurelio Saraiva:** É, então eu eu  
**Felipe Dias:** Oh.  
**Aurelio Saraiva:** só já passo a palavra para pessoal, tá? Eh, assim, eh por causa desses problemas aí, rapaz, é que a gente tá trabalhando na peça na peça V2, tá? que a gente tá com um time dedicado aí para isso, tá? Eh, para eu começar a usar uma uma base de dados mais confiável, né, com controle de acesso claro, né, sobre quem edita os dados, né, e não mais sobre a escrever dados de forma arbitrária, né, ou sobre a escrita completa de de dados de person, tá? Eh, inclusive, a gente tem uma um papo sobre esse ponto aí amanhã sobre esse com o time de collection, acho que você está num papo, tá? Eh, para esse  
**André Paz:** M.  
**Aurelio Saraiva:** ponto aí, tá? Assim, eh, assim, se inicialmente fazer sentido para vocês criarem uma o endereço controle paralelo, OK, tá? Eh, poderia seguir, porque eu acho que vai demorar até vocês conseguirem implementar V2 e tudo mais ali, tá? Eh, para mitigar, mas eu acho que eh como seria mais rápido vocês usarem uma versão fixa de person, tá?  
   
 

### 00:35:42

   
**Aurelio Saraiva:** do que vocês replicar o dado do lado de vocês, tá? E assim, usar o dado, a versão fixa de personamente significa que os dados são estáticos, né? Significa que quando vocês digitar uma informação, como acontece em outros produtos, né? Vocês obtém lá, supor a person tá na versão 15, né? Vocês estão mapeados para usar a versão 10, que é o que tá confiável do lado de vocês, né? você obtém os dados, fazer um get antes da da informação da versão 10, modifica os dados que você quer e faz um pet novamente com todos os dados, como acontece na V1 aqui, tá? Aí você gera uma nova versão e você mantém isso eh esse estruturado, tá? Seria mais simples ali, tá? Porque assim, eh que eu comentei lá na trad, esse problema aí ele vai acontecer com muito mais frequência agora, tá? E assim  
**André Paz:** É o que tá  
**Aurelio Saraiva:** e  
**André Paz:** acontecendo.  
**Aurelio Saraiva:** e isso por quê? Tá, com a entrada do novo consignado, tá? eh o overlap, o overlap de pessoas entre múltiplos produtos de acreditas começar a aumentar, tá?  
   
 

### 00:36:37

   
**Aurelio Saraiva:** Vai começar a aumentar bastante. Então, antes a gente tinha um contato lá de alto que ele não se envolvia com contato de home, que não se envolvia com consignado, né? Eh, quando acontecia essas mudanças, dificilmente alguns, raramente alguns dados sobrescreviam e impactavam vocês nesse sentido, tá? Agora não, agora o ecossignal vai vir, né? E e tá vindo a massa de de pessoas do mercado Mar aberto, que é a mesma pessoa que tem o auto, é a mesma pessoa que tem o home, né? Tanto é que o primeiro bateria de teste que a gente liberou foi só para cliente creditas, ou seja, quem tinha empréstimo alto. Ou seja, a gente originou sei lá quantos mil contratos de consignado, né? Eh, só derivado, né, de clientes internos, ou seja, o overlap, né, de de cliente com mais de um produtos internos aumentou para caramba. Então isso e esse problema de sobrescrita de canabalização de de dados dentro de pers ele vai aumentar, tá? Então assim, a a minha sugestão era que ajustasse o processo, tá, de vocês ali, que seria mais fácil, tá?  
   
 

### 00:37:38

   
**Aurelio Saraiva:** É meu minha visão, eh, para usar uma versão específica de person estrutura, tá? E não confiar na última versão de person, tá?  
**André Paz:** É porque o versionamento a gente já usa, Aurélio. A questão  
**Aurelio Saraiva:** Угуm.  
**André Paz:** é isso que eu tô te falando, cara. O dado muda. Eu preciso usar um dado cadastral do cliente às vezes ali que não é aquele que veio no determinado momento. Aí de toda forma você tá me falando que eu vou ter que desenhar um fluxo de coletar na mão e de fazer uma alteração cadastral lá em persono dado. Só que eu vou fazer essa alteração cadastral lá em person para botar uma uma nova versão que aí eu vou ter que fixar. E se eu precisar puxar um outro dado, de qualquer forma, eu vou ter que fazer uma descoberta desse  
**Renato Zannon:** Tro  
**André Paz:** novo dado para conseguir ir lá e fazer uma atualização. Eu vou ter que conviver com uma versão quase que isolada para mim de person lá  
**Aurelio Saraiva:** É, então  
**André Paz:** dentro.  
**Aurelio Saraiva:** é o que os é o que os produtos fazem,  
**Felipe Dias:** Rapaz,  
**Aurelio Saraiva:** tá? Todos os produtos estão fazendo per V1, tá? E eh acaba funando funcionando dessa dessa forma aí, tá?  
   
 

### 00:38:35

   
**Aurelio Saraiva:** Porque assim, o ponto é vocês vão lá, coletam dados, mas você também não tem certeza aquele dado é da pessoa, não, tá?  
**André Paz:** Então, mas pro mundo de cobrança, cara, a maioria desses casos ele é um pouco menos problemático, certo? Porque assim, eu tô preocupado em receber  
**Felipe Dias:** เอ  
**André Paz:** o dinheiro, cara. Se eu tô mandando o boleto para você e, na verdade, o contrato tá no nome da sua esposa, eu quero que o dinheiro caia na conta. Não tô preocupado que eu mandei o o boleto pra pessoa, certo? Eu tô preocupado em mandar um boleto para alguém que vai pagar, entendeu?  
**Aurelio Saraiva:** É,  
**André Paz:** É  
**Aurelio Saraiva:** aí,  
**André Paz:** um pouquinho  
**Aurelio Saraiva:** aí  
**André Paz:** mais.  
**Aurelio Saraiva:** já, aí já não é o problema de persona, esse é outro  
**André Paz:** Por isso  
**Aurelio Saraiva:** problema.  
**André Paz:** que eu tô falando do cadastro  
**Aurelio Saraiva:** É.  
**André Paz:** paralelo, tá? tá me tá me fazendo um pouco mais de sentido por causa disso, porque na verdade é um dado que não necessariamente eu deveria estar pendurando naquela pessoa, porque pode ser que de fato não seja um dado dela, mas ele é um dado importante para mim no no meu trabalho de pós.  
   
 

### 00:39:18

   
**Aurelio Saraiva:** Uhum. Sim,  
**Felipe Dias:** Sim,  
**André Paz:** Sor  
**Aurelio Saraiva:** concordo.  
**Felipe Dias:** só vou comentar uma coisa aqui que eu vou ter que ser 11 em ponto. E eh o que eu ia comentar é se você considerou o uso do MD People ou algo do tipo. você chegou a conversar com a galera lá de MDM, eh, porque a gente entregue, a gente tem um cenário parecido com esse que você comentou, mas é pro contexto de marketing, né? E aí a galera de marketing consome o os dados lá do MD People, né? E eu acho importante vocês considerarem  
**Aurelio Saraiva:** Угу.  
**Felipe Dias:** da ali o dado ele é estático, ele não vai mudar e a gente consegue fornecer para você também baixa latência se você precisar do dado. E além de disponibilizar o dado em baixa latência, se for o caso da gente criar um MD de cobrança, MD de endereço de cobrança, seja seja lá o que for, eh você consegue e usando a mesma MPI consumir de múltiplas eh views, né, de múltiplos MDS eh em baixa latência também. A gente tem esse cenário já eh no novo consignado, que a galera consome em baixa latência eh dados de múltiplas fontes de dados, né? E isso via IPI.  
   
 

### 00:40:34

   
**Felipe Dias:** E eu acho que vale a pena a gente se estressar ali no contexto de MDM, mas eh a gente pode discutir mais a respeito, tá? Mas eh assim, de bate pronto, o dado de MD people deveria servir para esse cenário que você tá que você comentou, tá? você falou só da questão de atualização, a gente só teria que expressar um pouco isso, né? Que você falou assim: "Ah, precisa ser um dado mais atualizado, eu acho que tá rodando de men1 lá". Mas essa questão de processamento da base e é incremental, a gente pode, dependendo ajustar o tempo de processamento, sabe?  
**André Paz:** Cara, eu lembro da gente ter passado por essa discussão há um tempo atrás. Eu lembro de você ter até comentado sobre isso, porque uma das principais preocupações que a gente tem é essa questão de, cara, às vezes o dado que tá lá não é o dado que serve, eu preciso de eu preciso conseguir usar outra informação. Eu lembro que você até falou que dava pra gente criar um formato em que talvez eu conseguisse dar um override no dado que o o  
**Felipe Dias:** É,  
**André Paz:** o MD responde.  
**Felipe Dias:** exatamente. Dá para fazer isso. A gente, esse, essa questão de escrita, escrita e consumo em baixa latência na sequência, eh, isso já tá disponível também.  
   
 

### 00:41:44

   
**Felipe Dias:** É um outro o novo conseguindo, tá puxando 300 coisas, né? e puxou mais isso também que é o contexto é o de precificação dinâmica. Tipo, eu faço uma pretição, tipo, estimo o risco do cliente e preciso saber qual taxa que eu vou, qual preço que eu vou atribuir a ele. Tipo, na sequência, eh, se a gente não desenhar um MD, porque por conta dessa questão de ter que ficar mudando o dado, a gente pode desenhar um produto de dados e aí a gente faz esse atende esse requisito, tipo, você vai ter uma base sendo processada ali, eh, para atender o teu contexto e você vai ter a possibilidade escrita. Do jeito que você tá comentando, eh, dado o requisito da edição do dado, isso não é muito natural ali no contm, isso tá se aproximando mais de um produto de dados, tá? Mas a gente consegue atender. Você fala as bases que você quer correlacionar, a gente puxa ali com a Mirela, prioriza, que é gerente ali de produto de dados e  
**André Paz:** M.  
**Felipe Dias:** a gente atende, tá? e com qualidade.  
**Aurelio Saraiva:** É, é, me parece mais viável por esse caminho aí do que criar uma base paralela aí, rapaz.  
**Leandro Mendes Ferreira:** Até porque o MDM é uma base de dado paralela focada para isso, para ter os dados mais atualizados do  
   
 

### 00:43:02

   
**Aurelio Saraiva:** É,  
**Leandro Mendes Ferreira:** cliente.  
**Aurelio Saraiva:** é uma dada da paralela pronta já, né?  
**Leandro Mendes Ferreira:** É só que já tá pronto, você não precisa fazer. Eu ia comentar exatamente isso daí que o Felipe, né, se você já tinha pensado no MDM, porque a ideia do MDM é essa, você ter a última visão do do nosso cliente aí com os dados mais atualizados. Então, de alguma forma, o esforço já tá sendo colocado para para fazer isso. Daí dado desse contexto que a gente tem vários dados do do mesmo cliente vendo de lugar diferente, né?  
**André Paz:** Entendi, cara. Vou vou com que que eu puxo um papo então sobre isso para ver se a gente vai conseguir aproveitar ou não, porque uma das coisas que sempre me deixou um pouco inseguro de usar o MDM compartilhando aqui com vocês, foi porque em vários casos ali que eu passei na pelas conversas enquanto estavam sendo feito esses mapeamentos, o que eu entendi é que uma das principais bases para ser considerada estavam sendo as próprias bases de dos meus serviços que precisam dessa informação. Então, na minha cabeça, isso fechou meio que um loop assim de eu preciso de um dado mais atualizado, mas o MDM vai considerar o dado melhor e mais atualizado da minha base, que é quem tá precisando ver o dado atualizado, entendeu?  
   
 

### 00:44:10

   
**Aurelio Saraiva:** É, mas isso é a mesma coisa que você estaria fazendo hoje com person, né? Ou se hoje você estaria consumindo informação de person independente do da versão lá, né? Para gerar o boleto, né? Ou seja, então não necessariamente você tá pegando o dado de fora, né?  
**André Paz:** tem os cenários em que a que o pessoal descobre. Esse é o é o é a grande polêmica ali, certo? Tem uns casos em que a gente tá tentando pegar realmente o último dado que a pessoa atualizou ou tem um um cenário mais assim, mas teve tem esse relato, por exemplo, né, da pessoa que descobriram o telefone da pessoa, não foi ela quem passou pra gente. Cobrança descobriu ali o telefone novo do cara, ligou e falou: "Ah, aí ele falou isso, né? Não é mesmo? Eu troquei aqui, tinha uns dois anos lá que ele já tinha trocado o telefone, ele não tinha atualizado com a gente, n? Mas até então ele tava pagando quando ele parou de pagar, que foram atrás e descobriram que ele tinha mudado de telefone.  
**Aurelio Saraiva:** Boa. De qualquer forma, acho que temos um taminho aí, né, Pai? Acho que tem a solução do Felipe.  
   
 

### 00:45:15

   
**Aurelio Saraiva:** Eu acho que é uma boa aí. Eh, em paralelo, eh, eu acho que a gente a gente vai trocar uma ideia sobre questão de de person V2, tá? No contexto de collection, tá?  
**André Paz:** No.  
**Aurelio Saraiva:** Eh, que deveria ajudar para resolver esses pontos aí de também, tá? Mas eh assim, no curto prazo eh para resolver essa questão de presson era fixar a versão mesmo, tá? A gente realmente não tem controle, tá?  
**André Paz:** Uhum.  
**Aurelio Saraiva:** Sobre peço V1.  
**André Paz:** Tá. E assim, eu só queria entender um pouco sobre as as cargas que estão sendo feitas ali, porque esse cenário que me passaram também foi um que me chamou a atenção, que a gente simplesmente pegou todos os contatos da das pessoas e cadastrou como se todos fossem novos contatos, todos com a mesma data de atualização.  
**Aurelio Saraiva:** Eh, não, não, não necessariamente é isso aí, tá? O ponto é que rolou recentemente, tá? Recentemente, esse ano, tá? Eh, eh, a gente rolou um SNC entre o ALF e Person, ou seja, né? Então, todo mundo que tinha CPF lá em lá em Alf lá, né?  
   
 

### 00:46:13

   
**Aurelio Saraiva:** Tinha um main document, tinha em Person. E a gente fez um vínculo forte ali, né? Ou seja, dentro de person account ID, né? Eu sei o usuário da pessoa, tá? Eh, além disso aí, né, a gente replicou as chaves,  
**André Paz:** Угуm.  
**Aurelio Saraiva:** né, de de autenticação da pessoa. Então, se a pessoa tinha e-mail e mail e telefone lá no Alf cadastrado, tá? A gente cadastrou esse e-mail, esse telefone no imperson também, tá? Eles estão com um tipo diferente que é um tipo account, que é rede only, né? Eh, você pode consumir, mas não pode editar via person porque ele só eh ele só é manipulado via integração com KFCA diretamente do ALF, né? Então, por isso é que deve ter muitos dados de contato, tá? Que tem a mesma data de eh mesmo horário, tá? Que força mágica. Por quê? Porque a gente fez uma update aí, né? Eh, rodamos um bet para 5k produção inteira, né?  
   
 

### 00:47:08

   
**Aurelio Saraiva:** que foi 8 milhões de contato.  
**André Paz:** Então, o detalhe aqui, Aurélio, é que a mesma pessoa tem o contato de account, o contato do outro tipo lá. Não me lembro quais são os tipos, mas eram três contatos de tipos diferentes e todos os três tinham a mesma data de atualização na mesma pessoa.  
**Aurelio Saraiva:** Tá?  
**André Paz:** Então  
**Aurelio Saraiva:** se quiser  
**André Paz:** assim,  
**Aurelio Saraiva:** passar  
**André Paz:** não é  
**Aurelio Saraiva:** para  
**André Paz:** porque  
**Aurelio Saraiva:** mim  
**André Paz:** ah,  
**Aurelio Saraiva:** aí,  
**André Paz:** são todos os dados cadastrais de n pessoas que estão com a mesma data. Não, uma pessoa tinha todos os contatos dela de todos os tipos com a mesma data de atualização, o mesmo time stamp de atualização, entendeu? Então assim, não dava para saber, ah, ela tem o tipo de account, o tipo de não sei o quê, o tipo de não sei o quê, mas todos os três estão atualizados exatamente na mesma time stamp,  
**Aurelio Saraiva:** o  
**André Paz:** entendeu?  
**Aurelio Saraiva:** que o que o que acontece, ô pai, esse por isso que eu assim, aperça o V1 é um problema, tá? Eu posso fazer um pat ou um put e sobrescrevendo todos os dados, tá?  
   
 

### 00:47:58

   
**Aurelio Saraiva:** Então assim, alguém pode lá fazer um pat lá com uma lista de 15 endereços de de telefone, tá? Diferente de uma única vez sobrescrevendo o péril inteiro, tá? Na peça V1. Ou seja, todos eles vão aparecer com exatamente com a mesma data porque o time stamp gerado foi o mesmo na hora do cadastro,  
**André Paz:** Tá,  
**Aurelio Saraiva:** sabe?  
**André Paz:** entendi.  
**Aurelio Saraiva:** É, é isso que eu tô dizendo. Eu posso sobrec eu posso  
**André Paz:** Com a  
**Aurelio Saraiva:** sobrescrever  
**André Paz:** lista,  
**Aurelio Saraiva:** a lista de contato inteira de uma vez só. É assim  
**André Paz:** entendeu?  
**Aurelio Saraiva:** como endereço, documento. Por isso que eu tô falando, sabe? O a confiar na última versão de perso, cara, não dá, né? Porque el eu não tenho controle sobre o que acontece nesses dados aí, tá? E aí é o que eu cometei assim, com a consignado, o overlap de probabilidade, tá, de entrar eh multiclientes, eh entre múltiplo produto, tá? Vai aumentar bastante, tá?  
   
 

### 00:48:51

   
**Aurelio Saraiva:** Então, por isso que assim, eh, ainda tem que resolver essa questão lá de vocês de de usar a última versão, tá? Eu,  
**André Paz:** Uhum.  
**Aurelio Saraiva:** se eu não me engano, acho que só tem vocês, tá? Eu tive dando uma olhada, tá?  
**André Paz:** é um problema de do mundo de pós ali. O resto da eu sei que é um problema do nosso lado lá mesmo. essa essa questão, a necessidade que o resto das das unidades não têm mesmo.  
**Aurelio Saraiva:** Eh, tinha recente aí, ó. Auto também teve esse recente, tá? Faz umas um mês mais ou menos. tava fez esse problema também, tá com a autoralização de persesava enviando lá, na verdade a Long Groups não tava recebendo o person, tava sempre consultando a última versão e tava caindo nesse mesmo cenário, né? Aí o time de alto lá junto com o time de Finops, né? Tiveram que resolver ali a Longs ali mais algumas envio para mandar a versão correta de person para poder resolver o cenário, tá? Era um outro caso que tava com esse problema também, tá?  
**André Paz:** Uhum. Beleza, eu vou procurar o pessoal ali para ver se o MDM me ajuda.  
   
 

### 00:49:54

   
**André Paz:** Então, valeu Ла.  
**Eduardo Costa:** Bom, acho que é isso, então.  
**Rafael Leonardo:** Boa. Ja.  
**Renato Zannon:** Eh, só um recado extremamente rápido. Eh, não sei se estão todos lá no canal do da questão dos licenças do Stop, mas acho que vale comentar super rápido aqui do assunto. Eh, a gente tá com uma, basicamente tá tendo uma conversa sobre renovação do Docker Desktop, porque o preço subiu absurdamente, eh, para variar. E parece que a gente tem  
**Sergio Orugian Scudelari Telles:** Угуm.  
**Renato Zannon:** não tem muitas licenças sobrando, né? Então a gente vai precisar fazer uma uma verificação aí de quem tá usando de fato e sobre eh ver  
**Rafael Leonardo:** Так.  
**Renato Zannon:** quem que a gente consegue chutar para liberar espaço para outras pessoas. Eh, acho que não vai dar pra gente evoluir aqui, mas talvez é no canal a gente conversar um pouco sobre essa, assim, essa essa decisão de usar o Docker Desktop. Aí focando em MAC, acho que nos outros temas isso é menos relevante. Eh, mas focando em MEC sobre a necessidade do docker desktop em particular ou se a gente deveria considerar alternativas aí por conta do custo.  
**Sergio Orugian Scudelari Telles:** Beleza.  
**Eduardo Costa:** Beleza.  
**Renato Zannon:** Fechou. Valeu gente  
**Aurelio Saraiva:** Tchau, tchau.  
   
 

### A transcrição foi encerrada após 00:51:45

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr