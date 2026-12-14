# **ð Observações**  

 jul. 28, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MjhUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?usp=drive_web&tab=t.533jg559o7sg) 

  
  

### **Resumo**

Reunião técnica tratou de correções de sistemas e métricas de conversão para otimização da jornada do usuário.  
  
**Atualizações Técnicas e Integrações**  
Falhas na integração com a COD foram contornadas temporariamente, enquanto ajustes no sistema de backoffice e na pipeline foram implementados. A infraestrutura operacional foi estabilizada após as correções.  
  
**Desenvolvimento e Priorização de Demandas**  
A persistência de renda avançou com ajustes técnicos. O time negocia com a equipe de motores a priorização de reestruturações críticas devido à limitação de recursos.  
  
**Otimização da Jornada e Conversão**  
Métricas de conversão indicam aumento positivo após novas orquestrações. Decidiu-se implementar o recurso de preenchimento manual de endereços para reduzir reprovações em 70%.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Notificar COD: Enviar e-mail para a equipe da COD detalhando a necessidade de alterar o certificado intermediário. Justificar a mudança explicando os requisitos técnicos necessários.
  - \[Gustavo Akira Uekita\] Reverter PR: Realizar o reverso do PR de workaround após a regularização do certificado por parte do fornecedor.
  - \[Thiago Lobo da Silva\] Abrir PR Renda Variável: Finalizar e publicar o PR referente à seleção de renda variável.
  - \[Luiz Morais\] Finalizar Dashboard: Configurar a exibição das consultas nos painéis do dashboard de observabilidade.
  - \[Luiz Morais\] Investigar Documentoscopia: Realizar um spike no frontend para explorar soluções adicionais de documentoscopia.
  - \[O grupo\] Agendar Query: Agendar a execução da query no REDASH utilizada para o monitoramento de dados.
  - \[Ronaldo Dias\] Compartilhar Atualizações: Compartilhar no canal as atualizações decorrentes da reunião com o time de motores.
  - \[Gustavo Akira Uekita\] Contatar Formalização: Contatar o time de formalização para entender os processos de mitigação de casos de endereço comercial. Orientar a melhoria do componente com base nessas informações.

  
  

### **Detalhes**

  - **Problema de Integração com a COD**: Gustavo Akira Uekita e Henrique Luiz Sousa discutiram uma falha na integração com a COD que ocorreu após o dia 23, resultante de uma atualização da imagem do Amazon Corretto para o Amazon Linux 2023 ([00:00:03](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.lpulb3g67lwa)). Essa mudança alterou a referência da Trust Store para o sistema operacional, e o certificado da COD, assinado por uma entidade de certificação (Triple A) legada, tornou-se incompatível com as Trust Stores recentes ([00:01:00](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.78yrgmszkbxj)). Como solução temporária, Zanon implementou um "workaround" utilizando um certificado assinado por uma Trust Store válida, permitindo a retomada dos relatórios de fraude. Gustavo Akira Uekita enviará um e-mail para a COD explicando a necessidade técnica de atualização do certificado deles para que o "workaround" possa ser revertido futuramente ([00:02:06](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.rziatpgicq42)).
  - **Inclusão de Renda Mínima no Backoffice**: Luiz Morais informou que os PRs para a inclusão da renda mínima foram publicados e estão em produção. Foi identificado que dois campos estão ausentes, e um chamado foi aberto para resolver essa pendência. Atualmente, o sistema exibe valores padrão (campos nulos) e gera logs indicando o motivo, permitindo que a funcionalidade opere normalmente assim que os campos forem corrigidos ([00:03:57](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.fuydqd517tnn)) ([00:12:02](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.9usw4komjgob)).
  - **SDK de IDF e Observabilidade**: Luiz Morais investigou um problema no SDK de IDF, onde a câmera não carregava ao ser inicializada, concluindo que se tratava de um problema temporário no fornecedor. Além disso, o dashboard de observabilidade para o "Toque Widget" foi criado, restando apenas configurar as consultas dos painéis para finalizar a tarefa ([00:05:54](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.u0stkx7ec6w7)).
  - **Documentação no Confluence e Atualizações de Provedores**: Gustavo Akira Uekita atualizou o Confluence com detalhes sobre a documentoscopia (Serasa e CAF), incluindo uma nova seção sobre provedores. A tarefa 2944 encontra-se em "stage validation", e a equipe foi orientada a revisar os comentários deixados sobre as alterações realizadas ([00:07:31](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.wg1k4fvvqjng)).
  - **Problema de Race Condition no CI/CD**: Gustavo Akira Uekita relatou a correção de um erro de "race condition" na pipeline, onde o Open API atualizava a branch e impedia que o job de deploy identificasse as mudanças corretamente ([00:08:50](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.79r8eg2v4mox)).
  - **Persistência de Renda na LAP**: Thiago Lobo da Silva abriu o PR para a persistência da renda na LAP, incorporando comentários de Gustavo Bertolino sobre a necessidade de atualizar as versões V1 e V2 de "Person". Após finalizar os ajustes de revisão e rodar as actions, o PR estará pronto para review. Thiago também iniciou os trabalhos para a seleção de renda fixa e variável, optando por realizar entregas intercaladas devido ao volume das alterações ([00:10:25](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.rqw3ozymqcqv)).
  - **Negociação de Prioridades com o Time de Motores**: Ronaldo Dias informou que está em negociação com o time de motores para priorizar as demandas de reestruturação, incluindo a tarefa de renda mínima, visto que os recursos são limitados e atendem a múltiplos requisitantes ([00:13:11](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.dc62zxau5lm3)).
  - **Resultados e Métricas de Conversão**: Ronaldo Dias apresentou um dashboard comparativo de julho até o momento, destacando o impacto positivo da semana de "Warhome" e das novas orquestrações. Desde a implementação das mudanças, o número de contratos assinados subiu de 8 para 15, com 11 aprovações diretas advindas da nova orquestração, um cenário significativamente superior ao observado anteriormente ([00:14:20](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.uzj17d4xg3fv)).
  - **Desafios no Funil de Conversão**: Ronaldo Dias observou que as etapas de documentoscopia e dados bancários apresentam taxas de conversão inferiores às demais. A equipe está analisando gravações e comportamentos dos usuários para entender se há bloqueios específicos na jornada, mantendo a atenção sobre possíveis pedidos de auxílio técnico para o time de desenvolvimento ([00:16:52](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.pa3800w6w1b1)).
  - **Rejeições por Endereço de Residência**: Ronaldo Dias explicou que muitas reprovações ocorrem devido ao preenchimento de endereços em branco ou divergências entre o formulário e o comprovante, frequentemente causadas por municípios que utilizam um único CEP para toda a cidade ([00:22:27](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.fts559v5t77v)). Como mitigação, está sendo desenvolvido um recurso para permitir que o cliente preencha o endereço manualmente, o que poderia reduzir as negativas em cerca de 70% ([00:23:32](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.ual5qslrvsa0)).
  - **Verificação de Documentação de Renda**: Foi identificado um volume expressivo de documentos de renda que divergem dos valores declarados pelos usuários ([00:23:32](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.ual5qslrvsa0)). Thiago Lobo da Silva está trabalhando em uma funcionalidade para permitir a atualização desses valores, o que ajudará a mitigar as reprovações causadas pela formalização ([00:24:33](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.tkhi9dxisbej)).
  - **Biometria e Documentos de Identidade**: Luiz Morais e Ronaldo Dias discutiram a possibilidade de inverter a ordem da biometria e da solicitação de documentos. Se o usuário já possuir documentos no Serasa, seria possível eliminar a necessidade de envio manual, reduzindo a fricção e aumentando o engajamento do cliente no início da jornada ([00:24:33](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.tkhi9dxisbej)).
  - **Identificação de Endereços Comerciais**: Erika Miwa Takahama e Ronaldo Dias discutiram a dificuldade em diferenciar endereços comerciais de residenciais durante a análise. A equipe planeja consultar o time de formalização para entender como eles realizam essa identificação, visando orientar melhor o componente de preenchimento e mitigar os casos de erro ([00:26:42](https://docs.google.com/document/d/1ANSKsWaPHovhdueHAjGTKUd0FXLnQvdPemz5OGUuhs8/edit?ouid=108913238464406425154#heading=h.1jrvwa7z90xw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=S2M51kT9yKaJR1NF1TbCDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 28, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:03**

  

**Gustavo Akira Uekita:** Bom dia, Rque.

**Henrique Luiz Sousa:** Paraqu, bom dia.

**Gustavo Akira Uekita:** Dia,

**Henrique Luiz Sousa:** E aí, tudo

**Gustavo Akira Uekita:** cara. Estamos indo, né,

**Henrique Luiz Sousa:** bem?

**Gustavo Akira Uekita:** p\*\*\*\*? Opa, bom dia.

**Henrique Luiz Sousa:** Fala,

**Thiago Lobo da Silva:** Bom dia,

**Gustavo Akira Uekita:** Tchau.

**Henrique Luiz Sousa:** Thaago.

**Thiago Lobo da Silva:** pessoal.

**Henrique Luiz Sousa:** Bom dia.

**Gustavo Akira Uekita:** Ô, esse negócio da COT deu o que falar,

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** hein?

**Henrique Luiz Sousa:** E aí, teve atualização?

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** Então vamos lá. Eh, temos dois pontos. Primeiro, eu acho primeiro depois que a gente fez uma análise, né, só básica,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** a gente pensou que era a parte de JDK por causa que tinha mudado pet, certo?

**Henrique Luiz Sousa:** Hum. Certo.

**Gustavo Akira Uekita:** Da J a gente tinha passado a 21.01 e a gente tinha ido para 21.012, né?

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** Zar não tinha feito um teste e tinha passado.

  
  

### **00:01:00**

  

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** O que que acontece? A gente descobriu que não é isso. Eh,

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** basicamente o que que aconteceu no dia 23, que foi o último dia que funcionou a integração com a COD, teve uma mudança de imagem. Que que aconteceu? O Amazon Coreto, a partir da imagem, a partir do dia 23 começou a usar o AL 2023, ou seja, o Amazon Linux 2023. como padrão.

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** O que que acontece no Amazon Linux 23? Ele em vez de usar o Trust Store da JVM,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** ele aponta direto paraa Trust Store da AL, ou seja, do Amazon Linux. E o certificado da COD tá assinado por uma AA triple A, né? tipo aí legacy. Isso não é compatível mais com touch stories atuais.

**Henrique Luiz Sousa:** Ага.

**Gustavo Akira Uekita:** Tr stories mais recentes, a partir do de abril de 25,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** elas não aceitam mais certificados certificados intermediários assinados pela triple A legado.

  
  

### **00:02:06**

  

**Gustavo Akira Uekita:** O que que o Zanon fez de obrigado Zanom?

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** Ele pegou o P, ele pesquisou, encontrou o PM assinado, mesmo PM, ou seja, o mesmo certificado Folha,

**Henrique Luiz Sousa:** Uhm.

**Gustavo Akira Uekita:** só que assinado pel por uma Trust Store mais recente, ou seja,

**Henrique Luiz Sousa:** Aham.

**Gustavo Akira Uekita:** por um certificado válido, né,

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** sem ser o triple ladsl.com, se eu não me engano.

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** E esse é o work around que a gente vai fazer agora, tá? Esse é o work around que a gente vai fazer agora.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Eu vou depois da gente fazer o work around, ou seja, depois disso tá em produção, a gente já tá reportando fraudes de novo, eu vou mandar um e-mail para COD explicando tudo certinho,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** porque o certificado, porque que eles têm que fazer essa mudança, qual mudança tem que fazer,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** tudo certinho. Vou destrinchar isso para eles,

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** para justificar a mudança.

  
  

### **00:02:56**

  

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** E com isso, Depois de fazer essa mudança, eu vou, a gente vai fazer um revert nesse, nesse PR pra gente, não,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** a gente não precisa ter esse work around só por causa da

**Henrique Luiz Sousa:** Tá. Tá bom. Eh,

**Gustavo Akira Uekita:** coda.

**Henrique Luiz Sousa:** por enquanto esse o certificado o certificado então vai tá no nosso projeto versionado para usar. Ah,

**Gustavo Akira Uekita:** Isso e a gente a gente teve que fazer esse work around por quê?

**Henrique Luiz Sousa:** tá. Uhum.

**Gustavo Akira Uekita:** Ou a, ou a gente teria que esperar a COD e ter que trocar o certificado assinado,

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** o certificado intermediário assinado lá no SSE do DE. Eu eu eu concordo com os anun que é mais fácil a gente fazer o work around primeiro pra gente pelo menos tá reportando fraude e depois a gente pede pro pra COD e a gente vai no reverso do que a gente não ficar reportando pelo resto dos da

**Henrique Luiz Sousa:** Concordo.

**Gustavo Akira Uekita:** semana.

**Henrique Luiz Sousa:** Uma boa. Beleza.

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Beleza.

  
  

### **00:03:57**

  

**Gustavo Akira Uekita:** Bom dia, Luiz.

**Luiz Morais:** B pessoal

**Henrique Luiz Sousa:** Bom dia.

**Gustavo Akira Uekita:** Erik

**Erika Miwa Takahama:** Bom dia, pessoal. Tudo bom?

**Henrique Luiz Sousa:** Bom

**Luiz Morais:** A ja

**Henrique Luiz Sousa:** dia,

**Luiz Morais:** bora para del então. Silêncio.

**Gustavo Akira Uekita:** Да.

**Luiz Morais:** Começar começando essa ordem aqui. Essa inclusão de renda mínima do backs. Eu ontem terminei de mandar os quatro PR, fazer as publicar as sugestões.

**Henrique Luiz Sousa:** Agora

**Luiz Morais:** Já está rodando em produção. foi constatado que os campos eh dois campos não estão vindo na política em produção. Foi aberto o chamado para a criação desses campos. Enquanto isso já está aparecendo lá no backoffice com o padrão de campo nulo e aparecendo o log com o motivo. Quando o pessoal colocar os campos, automaticamente já vai aparecer. Então tese não precisa fazer mais nada nessa demanda. Ahã. Eu coloquei essa aqui. Pera aí que tem uma que coloquei para donarecendo. Deve seros anteriores. Enfim, vou falar aqui que foi uma questão do SDK

**Thiago Lobo da Silva:** อ

**Luiz Morais:** de SDK de IDF que não estava funcionando.

  
  

### **00:05:54**

  

**Luiz Morais:** Depois eu vou procurar o card não tá aparecendo aqui. não estava funcionando.

**Henrique Luiz Sousa:** Так.

**Thiago Lobo da Silva:** M.

**Henrique Luiz Sousa:** Yeah.

**Luiz Morais:** Quando inicializava a câmera,

**Thiago Lobo da Silva:** M.

**Luiz Morais:** aparecia aguarde carregando e dali não saía, ficava um tempão e aparecendo nos outros eixos que eh não tem relação. Eram duas coisas diferentes. Eu fiz novo teste no mesmo CDC de IDF e já está funcionando normalmente, então provavelmente terá alguma algum problema temporário no fornecedor. Já coloquei o card para don também. Na verdade esse aqui que tá ocultado aqui, ó. Investigar trava de fluxo biométrico de stre quando provider zerasa ID. Depois voltei para essa daqui de o dashboard de observabilidade no toque widgat. ela já tem o dashboard criado já dois pr um para desestubar o data dog logs e o run. Só falta agora fazer aparecer as consultas de algum dos painéis do dashboard. E aí eu já mato esse essa tesque também.

**Henrique Luiz Sousa:** S.

**Luiz Morais:** E pra próxima vou puxar esse daqui de spike do frontend de solução adicional de documentoscopia. A minha parte

**Gustavo Akira Uekita:** Boa. Da minha parte, eu já tanto eu já adicionei no Confluência os detalhes da documentoscopia da certa, já atualizei também a parte de provedores, né?

  
  

### **00:07:31**

  

**Gustavo Akira Uekita:** Adicionei uma nova parte, uma nova sessão de provedores na parte de ã análise especializado para deixar bem claro que a gente tá em andamento da na CAF por enquanto, né? Que é certa barracaf. Ah, essa tarefa aqui tá em stage validation, tá? Essa 2944. Isso lá embaixo vai ter os comentários que eu deixei já. Eu deixei alguns comentários tanto atualizando o que eu atualizei, quais foram os as partes que eu adicionei, que que eu mudei também. Dei uma olhada depois, tá pessoal? Isso aí é importante para quem vai testar, mas acredito que eles nem vão ver tanto assim a parte de resultados, mas já atualizei tanto para pro provedor CAF quanto pro Ceras. E nessa última parte eu adicionei a parte de provedores que eu coloquei o Serasa e o Certa como em andamento. Tá bom? Expliquei também a parte de orquestração em provedores. Na parte de ontem, eu também fiz a investigação de um problema que a gente tava tendo na COD. Basicamente é um erro de certificado assinado por um legacy.

  
  

### **00:08:50**

  

**Gustavo Akira Uekita:** Então eles estão eh nos mostrando um certificado intermediário assinado por uma triple A Legacy que não é mais aceito em novos Drush Stores. O Zanon já fez a parte de do novo certificado. A gente tá adicionando ele por enquanto pra gente não ter que depender da COD pra gente fazer essa mitigação. E eu vou mandar um e-mail para pra mesma pra gente não ter para eles arrumarem isso e a gente tirar o certificado. Não queremos ter o certificado de um fornecedor dentro do nosso codebase. Ao mesmo tempo que eu peguei um erro de race congestion na nossa C, que basicamente a gente estava tendo o Open API atualizando a branch e isso fazia com que o job de deploy não identificasse o que tava atualizado e desse erro de deploy. Então eu tive que fazer essa mudança pra gente poder fazer esse deploy. Beleza? Terminando tudo isso, eu vou mandar um e-mail para COD para já formalizar que o certificado deles tem que mudar. О. M.

**Henrique Luiz Sousa:** Yeah.

**Thiago Lobo da Silva:** Boa pessoal, ontem eu abri o PR da parte mais importante, né, que foi o a persistência da renda e a renda ficar salva na pers na LAP ali.

  
  

### **00:10:25**

  

**Thiago Lobo da Silva:** Gustavo Bertolino fez um dos comentários bem importantes sobre ã a persistência de fato nas versões de Person e o que isso impacta na LAP, né? E aí ele recomendou que além da do update na V2, a gente tem que eh fazer o update na V1 também, né, com essa mesma foto ali e ã na LAAP diretamente, porque alterar na V2 ele só muda o ponteiro da versão de Persons na Lap, não a renda, o campo renda na Lap em si. Essas alterações já foram feitas e eu vi os comentários do Luís lá sobre os comentários ingleses e também o comentário, apesar de que ele aprovou, né? Eh, o comentário do Kauan. Tô corrigindo esses caras e o PR deve tá pronto para review quando terminar de rodar o as actions aqui. E aí eu vou testar de novo para ver se a persistência ficou, mas eh eu mandando para stage testando, vai tá pronto para review com essas duas persistências versões e o SN feito na lap também. Em paralelo também tô já abrindo um PR sobre a seleção de renda, né, da fixa e variável. Eh, mas eu vou finalizar esse porque como é um stacked melhor, como tá muito grande, eu vou esperar um pouquinho e aí eu abro do renda variável também da seleção dos motivos de pendência ou reprovação.

  
  

### **00:12:02**

  

**Ronaldo Dias:** Boa. Eh, acho que só para morrer de certeza aqui, Luís, eu peguei pela tradiz

**Luiz Morais:** os campos já.

**Ronaldo Dias:** para mim ou para todo mundo?

**Gustavo Akira Uekita:** É, tá ruim.

**Henrique Luiz Sousa:** É, é para todo mundo.

**Gustavo Akira Uekita:** É, tá ruim ainda.

**Ronaldo Dias:** Autão agora

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Ah, depois eu vou ver o que é.

**Gustavo Akira Uekita:** agora foi.

**Luiz Morais:** Pronto. É verdade, não tem dois os dois campos em produção.

**Ronaldo Dias:** Oi,

**Luiz Morais:** Eh, está, já tem um chamado aberto já. Eu vou até olhar de novo agora aqui para ver se teve alguma novidade. Eu vi que você tinha marcado lá pedindo a prior eh priorização, né? Eh, mas já tá tudo em produção, está aparecendo o valor default para campo vazio,

**Ronaldo Dias:** um tracinho,

**Luiz Morais:** que é aquele tracinho.

**Ronaldo Dias:** né?

**Luiz Morais:** Isso. E também já tá aparecendo o log com o motivo. Então, quando o pessoal, assim, o pessoal liberar lá, se liberar tudo, já é para aparecer e já funcionar normalmente. Caso ainda falte alguma coisa, o log também já vai apontar, porque ele aponta o que recebe e o que falta para ajudar, né,

  
  

### **00:13:11**

  

**Ronaldo Dias:** Boa.

**Luiz Morais:** qualquer coisa.

**Ronaldo Dias:** Eu tenho uma reunião com pessoal de motores, a gente fala de priorização, tem porque eles estão cheio de backlog ali que a gente vai pedindo para eles. Então, tá uma negociação aqui do entra isso, cai aquilo. a gente tá um pouco nessas negociações com eles, tá? E aí vou tentar emplacar essa pra gente curar a fila porque já tá pronto, tem um potencial enorme aqui pra gente. Então, desejem sorte aí. Eu tenho que brigar pelo nosso, pelo pelo pelas demandas de negócio e pelas demandas de estruturação, reestruturação, porque é a mesma pessoa que tá fazendo, atendendo todo mundo, tá? Então, mas eu acho que é importante pra gente chegar lá, tá? Mas show de bola. E galerinha, acho que eu comentei ontem com vocês, né, que a gente já começou a colher os frutos da nossa semana de Warhome. Eh, acho que mesmo ainda não indo tudo que a gente gostaria, já tá tendo uma mudança boa aqui de patamar, tá? Eh, depois eu passo um dash que eu gerei aqui para vocês. Vou roubar rapidinho dele, tá, gente? Pera aí,

**Henrique Luiz Sousa:** Já é o pós deles.

**Ronaldo Dias:** já pós dele já.

**Gustavo Akira Uekita:** fazer aí

  
  

### **00:14:20**

  

**Ronaldo Dias:** Mas eh,

**Luiz Morais:** Ah.

**Ronaldo Dias:** Claudinho gerou aqui para mim eh um gráfico,

**Henrique Luiz Sousa:** Yes.

**Ronaldo Dias:** pois eu mando. Tá atualizando baseado numa query no RESH. Eu só preciso que o pessoal de data coloque ela agendada, tá? Eh, aqui é uma foto do mês de julho até hoje cedo, tá? foi quando eu atualizei a base. E acho que aqui o ponto onde eu comentei que vocês que a gente pode mexer muito a alavanca da tarefa de renda, porque a gente tá aprovando muito pouco ainda, ó. 16% foi aprovado na tarefa de renda, tá? O pessoal tá subindo provavelmente depois do almoço uma melhoria no de residência, que acho que é a pior conversão que a gente tá agora, tá? Mas o ponto que eu comentei que foi o mais legal é que a gente colocou eh orchestration em conjunto ali com CJ2, essa tarefa nova aqui que é um backoffice para atender o o Grey Zone de formalização. Aí caíram 15 clientes lá até agora, sexta-feira à tarde até agora. E desses 15, 11 foram aprovados e eram 11 clientes que iriam paraa Estera antiga. E aí isso gerou um efeito pra gente.

  
  

### **00:15:39**

  

**Ronaldo Dias:** Até sexta-feira à tarde a gente estava com oito contratos assinados. Ontem vai até hoje de manhã a gente bateu 15. Então,

**Henrique Luiz Sousa:** Ah, legal,

**Ronaldo Dias:** a gente fez em de sexta até terça de até,

**Henrique Luiz Sousa:** hein?

**Ronaldo Dias:** sei lá, segunda fim do dia, praticamente o mesmo que a gente fez no mês inteiro depois dessas mudanças, tá?

**Henrique Luiz Sousa:** p\*\*\*\*, a esperança então,

**Gustavo Akira Uekita:** Bom,

**Ronaldo Dias:** E aí acho que ah,

**Henrique Luiz Sousa:** hein?

**Ronaldo Dias:** não sei se a gente vai bater ali com folga a o 1%, mas eu acho que tem esperança, somente porque vai entrar mais coisas agora, né, se tudo der certo.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** E acho que ainda que a gente não bata, pelo menos a mensagem, né, que a gente passa aqui dessa última semana do mês, é um cenário muito diferente do que a gente vinha fazendo até então, tá?

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** Então, acho que só tangibilizando aqui para vocês, acho que o impacto do que vocês estão fazendo, a importância eh é bem grande, tá? Porque se a gente conseguir colocar, sei lá, desses 84 aqui, pelo menos metade deles avançando, é muito mais gente chegando aqui nesses 118, tá?

**Henrique Luiz Sousa:** M.

  
  

### **00:16:52**

  

**Ronaldo Dias:** São possíveis candidatos para chegar nesses 118, que antes estava aprovando muito pouco, né? Ainda segue aprovando muito pouco automático, mas que passou a aprovar bastante aqui,

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** eh, de forma manual. Então, acho que aqui é é a nossa aposta aqui, o que a gente tá trabalhando. E pode ser que eu peça socorro aqui para vocês também com alguma coisa que eu ainda não sei o que que é de documentoscopia, tá? Porque acho que a gente tem obviamente muito mais oportunidades aqui embaixo, né, de percentual de conversão, mas documentoscopia e dados bancários, por alguma razão, tem uma conversão um pouco menor do que as outras etapas, né? vocês forem ver bem legal de de quem entra faz. Eh, e mesmo os outros,

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** né, o comprovação de renda também, quem chega na comprovação de renda, boa parte da galera tá fazendo, mas a gente vê um comportamento um pouco diferente na documentoscopia do documento de identificação. Então, pode ser que tem alguma oportunidade aqui.

**Henrique Luiz Sousa:** Eh

**Ronaldo Dias:** O a Rafa de design tá dando uma olhada ali em algumas gravações, tá entendendo um pouco, viu um efeito de um cliente que ficou indo e voltando paraa hub, mas a gente não sabe se é um caso isolado.

  
  

### **00:18:09**

  

**Ronaldo Dias:** Pode ser que eu peça mais algum help aqui para vocês,

**Luiz Morais:** Você

**Ronaldo Dias:** mas por enquanto a gente não sabe ainda se tem algo ou se é só o engajamento do cliente, porque aqui é o primeiro teste de engajamento dele, né?

**Luiz Morais:** que é o primeiro passo que é realmente sério, né?

**Ronaldo Dias:** É, então até aqui é o primeiro ponto que ele vai para valer enviar alguma documentação pra gente.

**Luiz Morais:** E quem tá só de curioso,

**Gustavo Akira Uekita:** Ja.

**Ronaldo Dias:** Quem avançou eh já enviou antes,

**Luiz Morais:** quem tá só de curioso já dropa

**Ronaldo Dias:** né? Aí putz,

**Luiz Morais:** daí.

**Henrique Luiz Sousa:** Eh,

**Ronaldo Dias:** provavelmente tá a tendência maior de seguir, né? Pode ser isso

**Luiz Morais:** Agora é muito bacana esse relatório aí.

**Ronaldo Dias:** também.

**Henrique Luiz Sousa:** É.

**Luiz Morais:** Se tivesse no dashboard ou no no datadog mixp não seria bacana cruzar com as outras informações.

**Gustavo Akira Uekita:** Sim.

**Ronaldo Dias:** Eu precisei aqui é feito com base no evento da LAP de Step

**Luiz Morais:** S.

**Ronaldo Dias:** created, tá? E aí o eu só precisei de um pós-processamento,

**Henrique Luiz Sousa:** ПS.

**Ronaldo Dias:** porque o orquestrador ele abre na lapos processos todos pendalo, em vários pontos aqui, né?

  
  

### **00:19:00**

  

**Ronaldo Dias:** Eh, acho que aqui tem um sinal bom disso. Pera aí. Ah, ó, a gente tem muita coisa em paralelo. Depois que sai do da política que que verifica o dono do veículo, abre um monte de coisa em paralelo. Só que para eu pegar a conversão de fato dessa aqui de forma mais justa, né, eh eu preciso levar em consideração a forma como o site oferta isso pro cliente na jornada. Então, eu precisei fazer um pós-processamento eh em cima desses eventos para considerar essa sequência. Então, eu considero que eh chegou no OTP todo mundo que escolheu proposta, porque senão se eu fosse olhar a conversão de pending para complitted bank e data, ela seria minúscula, porque na verdade ela estaria somando o drop de todos os outros steps. Então, para olhar de forma mais justa, eu fiz, eu fiz, não, né? que o Cloud fez para mim ele e tá tudo nesse

**Henrique Luiz Sousa:** Ah.

**Ronaldo Dias:** nesse documento aqui, nesse apps aqui, tá? Se vocês quiserem, ele tem uns bugzinhos, tá? Pode ser que eu crie um cash para não ter que ficar batendo toda hora no Rash, porque o rid dá problema, ele é um pouco instável. Então, se der pau, dá uns F5 aí que ele ele se entende depois, tá bom?

  
  

### **00:20:28**

  

**Henrique Luiz Sousa:** Так.

**Ronaldo Dias:** E quem quiser esse aqui, ele não tá 100% fidedigno, mas ele também dá uma boa visão de como tá o fluxo da do do orquestrador ali também. Bom,

**Henrique Luiz Sousa:** Ô, legal.

**Ronaldo Dias:** então é isso,

**Henrique Luiz Sousa:** Compartilha também esse outro.

**Gustavo Akira Uekita:** О.

**Ronaldo Dias:** galera.

**Henrique Luiz Sousa:** Ah, ah, você já mandou aqui. Beleza.

**Ronaldo Dias:** Mandei os dois links.

**Henrique Luiz Sousa:** É, já, já abri aqui também.

**Ronaldo Dias:** Então, meu pedido de desculpas do pega Pacapá, ele vem justificado aqui pelos números e por um começo de resultado, tá gente?

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** A gente já tá avançando bastante aqui.

**Henrique Luiz Sousa:** Ô, Ronaldo, eh, tanto naquela etapa de comprovante de renda,

**Ronaldo Dias:** Opa,

**Henrique Luiz Sousa:** quanto de residência, né, a gente eh, pelo que tava mostrando ali nos números, a aprovação é baixa, né? Aí esse caso é o eles estão eh sendo reprovados pelo pessoal de

**Ronaldo Dias:** exato.

**Henrique Luiz Sousa:** formalização, né? Tá? E aí, eh,

**Ronaldo Dias:** Exato.

**Henrique Luiz Sousa:** você chegou a fazer já uma um mapeamento com eles dos motivos que eles reprovam?

  
  

### **00:21:29**

  

**Ronaldo Dias:** Tem eles geram um relatório pra gente e foi aí que gerou esse insite do pedido que veio para cá, tá? Do da renda e o outro pedido que veio para

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** eh Orchestration junto com CJ to lidar.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** É o eles estão lidando com isso também, tá? é o que deve subir agora depois do almoço,

**Henrique Luiz Sousa:** Ah,

**Ronaldo Dias:** que é para melhorar a conversão de residência,

**Henrique Luiz Sousa:** boa.

**Ronaldo Dias:** tá? Eh,

**Henrique Luiz Sousa:** Entendi.

**Ronaldo Dias:** tem esse canal aqui de rollout.

**Henrique Luiz Sousa:** Ah, eu tô nele.

**Ronaldo Dias:** Tã. Isso. Então, aqui, ó,

**Henrique Luiz Sousa:** Aham.

**Ronaldo Dias:** por exemplo, eh, aqui são as tarefas que estão com formalização, tá? O de renda é com crédito,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** tá? Mas residência,

**Henrique Luiz Sousa:** Tá.

**Ronaldo Dias:** quais foram os problemas que eles pegaram, principalmente, né,

**Henrique Luiz Sousa:** Mhm.

**Ronaldo Dias:** nessa foto que eles geraram aqui? Eles aprovaram três e pendenciaram, que hoje é uma negativa, né? 16.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** Eh, e aí o motivo das pendências de residência são endereço em branco.

  
  

### **00:22:27**

  

**Ronaldo Dias:** Eh, a gente tem casos em que o cliente preenche o CEP dele no Form, mas municípios pequenos eles têm o mesmo CEP eh pra cidade toda, tá?

**Henrique Luiz Sousa:** Угу.

**Ronaldo Dias:** Na verdade, a minoria dos municípios tem um CEP por logradouro.

**Henrique Luiz Sousa:** Eu

**Ronaldo Dias:** É que a gente, talvez, quem mora em capital acha que é padrão no país inteiro, mas não é, tá?

**Henrique Luiz Sousa:** pensei que fosse.

**Ronaldo Dias:** Não é grande parte do país. Acho que a maior parte do país não tem eh um CP por logradouro,

**Henrique Luiz Sousa:** Hum,

**Ronaldo Dias:** tá?

**Gustavo Akira Uekita:** По

**Ronaldo Dias:** Eh, e o que acontece? O Lidform só pede o CP,

**Henrique Luiz Sousa:** entendi.

**Ronaldo Dias:** ele não pede o restante endereço, tá? Eh, e aí chega o endereço vazio aqui, tá? E uma outra parte importante aqui também é o endereço ele tá

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** diferente do do endereço que a pessoa forneceu inicialmente, tá? Ele foi preenchido, mas o comprovante que a pessoa mandou não bate. Eh, esses dois casos, eh, eles não são por si só um motivo de negativa, porque basicamente a pessoa poderia chegar lá, pegar o comprovante e preencher na ficha.

**Luiz Morais:** Pode ser refluxo.

  
  

### **00:23:32**

  

**Ronaldo Dias:** Ele só não faz isso hoje porque não tem onde preencher. Então é isso que o pessoal tá colocando,

**Henrique Luiz Sousa:** Não tem.

**Ronaldo Dias:** tá?

**Henrique Luiz Sousa:** Ah,

**Ronaldo Dias:** A opção de preencher,

**Henrique Luiz Sousa:** boa.

**Ronaldo Dias:** que mata 70 70% das negativas quase e essa divergência aqui que é mais

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Mhm.

**Ronaldo Dias:** 6%, tá? Esse endereço comercial, até comentei aqui com a com a Érica e com a Tati, que às vezes talvez é um cópio, alguma coisa que a gente pode colocar no componente que mitiga o problema, né? Eu acho que não sei se a gente explica algo do tipo. E esse fora da política eh, literalmente a pessoa mandou algum comprovante de residência que a gente não aceita, aí tem que pedir um novo pro cliente, aí precisa de refluxo, aí orquestration não tá trabalhando, deve ficar pronto essa semana ainda, tá?

**Henrique Luiz Sousa:** Boas

**Ronaldo Dias:** Mas o de renda eh, acho que eu não tenho um sumarizado que nem esse aqui, mas tem uma um volume muito expressivo de documento eh que diverge o valor que a pessoa passou em relação ao que ela o que a operação conseguiu aferir a partir dos olerites, tá?

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:24:33**

  

**Ronaldo Dias:** E aí é o que a gente tava tentando

**Henrique Luiz Sousa:** Mas aí eles não têm disponível a renda mínima para validar se aquele valor

**Ronaldo Dias:** resolver, é suficiente para seguir e nem tem como atualizar,

**Henrique Luiz Sousa:** é suficiente.

**Ronaldo Dias:** que é o que o Thiago tá fazendo, tá?

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** Então aí essa é uma outra boa alavanca.

**Henrique Luiz Sousa:** Tá.

**Ronaldo Dias:** A outra parte depende realmente de refluxo mesmo, sabe? O documento veio fora do padrão, é um olerite antigo, coisas que a gente precisa pedir pro cliente enviar um novo,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** aí vai resolver com em teoria, né? Mitigar com refluxo, tá?

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** pro cliente. Mas pode falar,

**Henrique Luiz Sousa:** Beleza.

**Luiz Morais:** Esse dropoff no documento de identidade talvez possa ser mitigado por aquela feature que

**Ronaldo Dias:** Luiz.

**Luiz Morais:** o que o Gu tá para trazer de que quando fizer a biometria, se a pessoa já tiver documento no Sera, por exemplo, não precisar mais pedir o documento dele.

**Ronaldo Dias:** Hum, isso pode ser legal porque diminui o N, né? Eh, aí a gente só teria que inverter porque acho que hoje o documento vem antes da biometria.

**Luiz Morais:** biometria antes.

**Ronaldo Dias:** Nesse caso a gente poderia inverter porque aí poderia aumentar a a isenção do documento de identificação, né?

  
  

### **00:25:41**

  

**Luiz Morais:** que muita gente tem receio de colocar documentos, né? E ali vai aquele processo, ah, não, deixa eu pesquisar melhor se desse acredit e tal. Ó, ele leva aí acaba saindo daquela compra eh eh mais instintiva ali. pode ajudar

**Ronaldo Dias:** É bom. Aí a gente vai talvez jogar o desafio um pouquinho pra frente, mas faz parte porque às vezes quanto quanto mais o cliente avança, mais ele engaja, né?

**Luiz Morais:** muito.

**Ronaldo Dias:** Aí tem uma tendência dele topar mais, fazer as coisas. Mas me surpreendeu muito, putz, o percentual de gente mandando documento de renda, que eu acho que até um documento mais chato de mandar, né, eh, para pegar o lerit e e tipo, o usuário tá enviando legal assim. Então, acho que eh tem uma relação de engajamento, mas eu acho que ali a gente acertou bem a mão de de experiência, de competir. Eu acho que tá fluindo legal nesse ponto, tá? Render residência. Pode falar, Érica.

**Erika Miwa Takahama:** Só ia te contar sobre o do endereço comercial, porque eu acabei de ver que eu não respondi você na trad, mas eh eu mandei pro Gui esse ponto porque eu tava pensando também se além do COP a gente

**Ronaldo Dias:** Ага.

  
  

### **00:26:42**

  

**Erika Miwa Takahama:** conseguiria fazer alguma outra coisa para identificar isso enquanto tá rolando a experiência, né? Eh, e aí o Gu também vai entrar em contato com, acho que tá falando, né, com a Thaí de familização para entender como elas mitigam esses casos de endereço comercial pra gente orientar melhor na no nosso componente e ver se tem alguma outra tentativa que a gente consegue fazer, tá? Então isso tá,

**Ronaldo Dias:** Legal.

**Erika Miwa Takahama:** a gente tá entendendo melhor.

**Ronaldo Dias:** Eu nem sei se vem marcado no,

**Erika Miwa Takahama:** É,

**Ronaldo Dias:** sei lá, ponta de água de luz ali no que o pessoal usa,

**Erika Miwa Takahama:** então,

**Ronaldo Dias:** se é um endereço comercial ou se o pessoal faz alguma outra checagem para conseguir encontrar essa informação. Eu não sei como eles descobrem.

**Erika Miwa Takahama:** exato. Essa era a nossa dúvida, porque eu fiquei pensando, aí o Gui falou uma coisa que era muito óbvio, mas não tava claro na minha cabeça, né? Porque não tem como identificar um endereço comercial de um residencial assim, é muito difícil, né? Então, como eles sabem assim?

**Ronaldo Dias:** Ó,

**Erika Miwa Takahama:** Aí a gente tá entendendo.

**Ronaldo Dias:** não duvidaria que eles abrem o Google

  
  

### **00:27:37**

  

**Erika Miwa Takahama:** Eh, eu falando agora,

**Ronaldo Dias:** Maps.

**Erika Miwa Takahama:** eu fiquei pensando nisso também, mas eu fiquei, mano, não é possível que deve ser

**Ronaldo Dias:** É possível. É possível.

**Erika Miwa Takahama:** assim.

**Ronaldo Dias:** A galera abre até as redes sociais do cliente crédito para descobrir

**Erika Miwa Takahama:** Ai, que tristeza.

**Ronaldo Dias:** coisas,

**Erika Miwa Takahama:** Entendi. É

**Ronaldo Dias:** tá? Mas eu acho que vem uma marcação na conta de nas contas de consumo,

**Erika Miwa Takahama:** isso.

**Ronaldo Dias:** que é o endereço comercial,

**Erika Miwa Takahama:** É, então seria interessante se a gente tivesse alguma coisa assim,

**Ronaldo Dias:** porque tem uma precificação diferente, eu acho,

**Erika Miwa Takahama:** né?

**Ronaldo Dias:** né?

**Erika Miwa Takahama:** Boa. É, mas eu acho que por enquanto os casos estão baixos, né?

**Ronaldo Dias:** Mas é,

**Erika Miwa Takahama:** Só aconteceu uma vez.

**Ronaldo Dias:** foi um caso,

**Erika Miwa Takahama:** Eh,

**Ronaldo Dias:** né? É que como nosso é pequeno,

**Erika Miwa Takahama:** é,

**Ronaldo Dias:** ele acaba aparecendo, mas pode ser que seja muito zoado.

**Erika Miwa Takahama:** é.

**Ronaldo Dias:** É que nem os documentos com senha que a gente estava discutindo, tipo,

**Erika Miwa Takahama:** Угу.

  
  

### **00:28:17**

  

**Ronaldo Dias:** pode ser que é só tá aparecendo pel um por um porque a gente tá com ele muito pequeno e calhou de vir alguém, tá? Mas os outros eu acho que a gente tá com com alavancas mais claras aqui de eh de oportunidade, tá? Para contornar as negativas. Talvez limpando esses fica até mais claro se é um problema, se não é e tudo mais, tá? Aí é isso, gente. Aí eu passei para vocês o doc. Eu vou tentar me policiar para atualizar uma vez por dia, mas se alguém quiser pegar o dado mais real time, deixa eu passar para vocês aqui também, é só vir atualizar essa query do RID aqui. Você dá o executar nela, ela carrega, tá? E aí no dashboard tem um link, forçar a atualização, que aí ele força o cash tá de 30 minutos, tá? O que eu falei provavelmente é que se você forçar a atualização, uma experiência comum é ele vai dar a tela branca com erro de alguma coisa ali de que ele não tá conseguindo pegar o CSV. Dá uns refresh, ele se entende depois, tá bom? Então,

**Luiz Morais:** Boa, já carregou aqui.

**Ronaldo Dias:** dá para atualizar. Belê?

**Luiz Morais:** Nossa.

**Ronaldo Dias:** E aí, dúvidas, sugestões, melhorias?

  
  

### **00:29:33**

  

**Ronaldo Dias:** Estou à disposição aí também para tentar dar uma incrementada aqui. Eu já peguei um bug já. O filtro diário ele não tá atualizando o dia, tá? Mas a próxima versão vem com melhorias aí disso aqui, tá? Esse foi o único bug que eu vi até agora. Belê, turma. Então, tendo updates ali da conversa com com o pessoal de motores à tarde, às 3 da tarde ali, eu mando para vocês no canal e atualizo. E se a gente descobrir alguma coisa ali em documentoscopia que vale a gente fazer algo, eu divido com vocês aqui também, tá bom? Mas se vocês também até pelo domínio do componente perceberem algo, é bem-vindo aí também, tá bom? Porque como tá mais pro topo do funil, qualquer 5% que a gente ganha aumenta muito o volume que vem pros demais, tá? Acho que essa é a magia do que vem mais paraa frente ali na jornada, tá bom? Então é isso, gente. Roubei um tem 6 aqui, foi mal.

**Henrique Luiz Sousa:** Boa. Bom, valeu, gente. Bom dia para para todos.

**Gustavo Akira Uekita:** Valeu,

**Erika Miwa Takahama:** Valeu, pessoal.

**Gustavo Akira Uekita:** pessoal.

**Ronaldo Dias:** Valeu,

**Gustavo Akira Uekita:** Bom dia,

**Luiz Morais:** Aí o pessoal

**Ronaldo Dias:** falou.

**Henrique Luiz Sousa:** Valeu,

  
  

### **A transcrição foi encerrada após 00:30:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr