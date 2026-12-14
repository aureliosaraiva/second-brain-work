# ð Observações  

 18 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMThUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.rn9ndwivtmvu) 

  

### Resumo

Revisão do status do Pull Request focada na feature flag desabilitada e ajustes no processador, com o debate sobre a gestão de renomeações em PRs e os avanços em biometria via aplicativo usando o CMS, além da discussão sobre desafios no tempo de build do orquestrador.  
  
**Status do PR e Feature Flag**  
Foi decidido subir o Pull Request com a feature flag desabilitada para garantir o fluxo correto, evitando a confusão de o processador enviar apenas 1 item. A equipe concordou em manter o formato da nova feature flag simples (on/off) para mitigar riscos de configuração, como observado com segment overrides no Flag Smith.  
  
**Biometria App e CMS**  
Detalharam o progresso na biometria via aplicativo, que será integrada através do CMS para reduzir o tempo de build de 20 minutos e facilitar o desenvolvimento. Foi relatada a subida de um PR emergencial que corrigiu um problema de biometrias travadas no mobile BFF, o qual agora terá monitores adicionais.  
  
**Orquestrador e Desafios de Build**  
O orquestrador está avançando nos testes ATP e na validação bancária, mas o processo de build do monorepo NX está lento e preocupante, demorando 20 minutos com poucos componentes. Discussões sobre fluxos complexos como autofin e autoequity, onde o OCR não estava salvando dados, levaram à decisão de documentar mais esses fluxos no canal “Me ajuda tec”.

### Detalhes

  - **Status do Pull Request e Estratégia de Feature Flag**: Luiz Morais comunicou que o Pull Request (PR) está pronto e mencionou a necessidade de subir uma \*feature flag\* desabilitada para garantir o fluxo correto e evitar confusão, especialmente porque o processador estava enviando apenas um item. Eles concordaram que é melhor desabilitar a flag inicialmente e ajustar o processador antes de habilitá-la ([00:00:00](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.ri8akr81gn0t)). Luiz Morais mencionou que, para a flag, precisará fazer uma parte da tarefa que está com Thiago Lobo Da Silva, optando por puxar manualmente renomeações (\*renames\*) e outras mudanças para passar à frente, o que tornará os próximos PRs mais enxutos ([00:02:22](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.b9tfddmcav68)).
  - **Gerenciamento de Renomeações e Tamanho do PR**: Foi discutida a necessidade de mover manualmente as renomeações (\*renames\*) para reduzir o tamanho do PR, que estava muito grande, com quase 20 arquivos. Luiz Morais já havia quebrado a própria tarefa em dois PRs para gerenciar o tamanho, optando por ter revisões de código de 10 em 10 arquivos. Gustavo Akira Uekita sugeriu separar as renomeações em tarefas sozinhas nas próximas atividades para evitar confusão ([00:02:22](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.b9tfddmcav68)).
  - **Alteração no Horário da Daily**: Rudolfo Borges Oliveira notou a mudança no horário da reunião diária (\*daily\*), que foi movido por Henrique. Gustavo Akira Uekita confirmou que a mudança ocorreu na terça-feira. Rudolfo Borges Oliveira expressou sentir-se perdido no tempo devido ao trabalho no final de semana ([00:03:16](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.4d0zkthh37m)).
  - **Discussão sobre o Fluxo de Cartões e Biometria App**: Gustavo Akira Uekita detalhou o trabalho em andamento relacionado a cartões, incluindo o uso de um fornecedor para questões como \*Know Your Customer\* (KYC) e o fluxo de biometria via aplicativo. A biometria será via app, e o time de app está incorporando o componente de biometria da equipe no Sistema de Gerenciamento de Conteúdo (\*CMS\*) do aplicativo, o que facilitará o desenvolvimento e reduzirá o tempo de \*build\* ([00:04:06](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.is5ppwndy2t6)). O tempo de \*build\* era de 20 minutos e a nova abordagem permitirá não precisar compilar tudo novamente ([00:05:29](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.ic50zjybz21v)).
  - **Integração da Biometria e Redundância**: Gustavo Akira Uekita confirmou que o time de app vai criar o componente de biometria e que ele é padrão, o que significa que qualquer tentativa de sair do \*trust\* com biometria estaria errada, gerando redundância se houvesse outro fluxo ([00:05:29](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.ic50zjybz21v)). Luiz Morais notou que a ideia do CMS se assemelha à ideia do orquestrador, embora o orquestrador que a equipe está desenvolvendo seja focado mais na web e não no mobile ([00:06:28](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.kevyfti1f9i8)).
  - **Avanço no Orquestrador e Desafios de Build**: Rudolfo Borges Oliveira informou que o orquestrador está progredindo, já tendo passado por testes de aceitação (ATP), e eles já estão no segundo componente de validação bancária. No entanto, Rudolfo Borges Oliveira mencionou que o processo de \*build\* está complicado e lento, mesmo usando o NX como monorepo, e já está demorando cerca de 20 minutos com apenas três ou quatro componentes ([00:07:22](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.akrg9haho86w)). O uso da \*flag\* do NX que identifica o que foi afetado ajuda, mas o tempo de \*build\* ainda é uma preocupação, podendo chegar a uma hora quando todos os componentes estiverem prontos ([00:08:22](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.9z1akbsl84c)).
  - **Atualizações de Luiz Morais (Flag e Revisões)**: Luiz Morais informou que implementou a \*flag\*, colocou-a em \*stage\* e fará testes desabilitados e habilitados, solicitando a Rodolfo Borges Oliveira e Henrique que a habilitem via canal. Após isso, o foco será passar os PRs na fila e revisar os PRs de componentes. Luiz Morais também pediu a Thiago Lobo Da Silva para puxar o último card que estava em \*doing\* ([00:09:28](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.9g0ncptdqkcr)).
  - **Atualizações de Gustavo Akira Uekita (CAF, Documentos e Componentes)**: Gustavo Akira Uekita mencionou que a tarefa de registro de documentos (CAF) foi para \*done\* e que o objetivo é finalizar as tarefas de CAF o mais rápido possível. Ele colocou uma solicitação de revisão de código para o \*document manager result\* e adicionou produto e fluxo para cartão de crédito para o time de componentes ([00:11:05](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.khc3dvqcrh8s)). Gustavo Akira Uekita também subiu um PR para adicionar novas chamadas de \*Trust\* relacionadas a documentos do \*Copia Manager\*, que está em revisão de código e com ponderações resolvidas, aguardando o último \*review\* para subir a versão 2.62 ([00:12:02](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.hddo3krd4gqs)).
  - **Estratégia para Provedor e Testes A/B**: Gustavo Akira Uekita levantou um ponto sobre a tarefa de implementar estratégia para provedor, sugerindo que a equipe decida se continuam sem o Flexm ou se o implementam para testes A/B, embora não seja necessário no momento para a documentoscopia de documentos não estruturados ([00:12:02](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.hddo3krd4gqs)). No entanto, para documentoscopia CAF ou outros tipos, o mecanismo de teste A/B seria necessário e pode ser discutido posteriormente ([00:13:15](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.1vu8l7p4eoqk)).
  - **Testes Integrados de Thiago Lobo Da Silva e Aprovações de PR**: Thiago Lobo Da Silva relatou que testou a tarefa 2596 em \*stage\* e que ela ficou grande devido à renomeação de provedores (\*vendor/provider\*), mas está como esperado. Eles estão aguardando a revisão da \*flag\* para subir a tarefa com mais segurança ([00:13:15](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.1vu8l7p4eoqk)). Luiz Morais e Gustavo Akira Uekita concordaram que o PR de Thiago Lobo Da Silva já está pronto para aprovação, mas decidiram reter a aprovação final para que a \*flag\* suba primeiro ([00:14:33](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.1343n1qt3re5)).
  - **Pendências de Rudolfo Borges Oliveira (Pix e Componentes)**: Rudolfo Borges Oliveira informou que não conseguiu conversar com Aurélio sobre os pontos pendentes de Pix, nem avançou na descrição do componente ([00:14:33](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.1343n1qt3re5)). Ele enfatizou que precisa conversar por 30 minutos em uma chamada para alinhar detalhes de maneira eficaz, evitando ruídos ([00:15:20](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.3zmmbeagb8e5)).
  - **Discussão sobre o Formato da Feature Flag (Is Enable)**: Luiz Morais levantou uma questão sobre o formato da nova \*feature flag\*, que é mais objetiva (on ou off/is enable) e não possui \*overrides\* ou condições de teste A/B, diferentemente de outras flags ([00:15:20](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.3zmmbeagb8e5)). Ele buscou a opinião da equipe sobre manter esse formato simplificado. Gustavo Akira Uekita e Henrique Luiz Sousa concordaram em manter a flag simples, pois o formato on/off é suficiente para a natureza do que está sendo feito e oferece menos risco sem o \*segment override\* ([00:16:55](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.nnu9f7cz5wkn)).
  - **Desafios com Segment Overrides e AB Testing no Flag Smith**: Henrique Luiz Sousa e Gustavo Akira Uekita mencionaram que o comportamento dos \*segment overrides\* com testes A/B no Flag Smith pode ser "bizarro" e levar a dificuldades de configuração, como observado em um problema anterior com a biometria ([00:16:55](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.nnu9f7cz5wkn)). Gustavo Akira Uekita mencionou que um problema com a biometria app estava relacionado ao fato de os \*BFFs\* (\*Backend For Frontends\*) do \*Trust\* e do \*mobile\* serem muito diferentes, gerando erros devido ao provedor Serasa SDK não ser reconhecido ([00:17:52](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.f9er55h2jg0w)).
  - **Resolução Emergencial e Monitoramento do Mobile BFF**: Gustavo Akira Uekita relatou que um PR emergencial foi subido na noite anterior (às 7h da noite) para resolver um problema onde muitas biometrias app estavam travadas devido a um valor fora do \*Enum\* do GraphQL no mobile BFF. A biometria voltou a funcionar corretamente, e agora Gustavo Akira Uekita está criando monitores para o mobile BFF de \*Trust\* para garantir que tudo funcione corretamente, além de ter recebido permissão para aprovar como \*mobile BFF\* ([00:18:49](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.rdhru3wae8v2)).
  - **Atualizações de Biometria, CMS, Fraude e Análises**: Gustavo Akira Uekita continuou detalhando o trabalho, que inclui a inclusão do componente de biometria no CMS para cartões, a necessidade de uma atualização de iOS do time de componentes para resolver \*crashes\* em iPhones muito novos (como o 17 Pro Max) com FaceTech SDK e Serasa, e a conversa com o time de fraude sobre análises de \*autofin\* e \*autoequity\* ([00:20:07](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.53k9ny5y7ip7)). Ele levantou a estranheza de \*Auto Equity\* fazer documentoscopia digital e \*manager\* no mesmo documento, solicitando a Henrique Luiz Sousa que verificasse isso ([00:21:36](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.kh81ehvupqwu)).
  - **Problemas de OCR no Autofin e Auto Equity**: Gustavo Akira Uekita suspeita que o problema no \*autofin\* e \*autoequity\* está relacionado ao fato de o \*autofin\* não estar salvando os dados de Reconhecimento Ótico de Caracteres (OCR) dentro do documento, o que impede a Decisão de retornar esses dados ([00:21:36](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.kh81ehvupqwu)). Luiz Morais solicitou que Henrique documentasse os fluxos como este, dada a complexidade ([00:22:28](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.wtcp69rklgvs)).
  - **Gerenciamento de Atendimentos e Ajuda Tec**: Henrique Luiz Sousa reforçou a política de que solicitações e análises (como as feitas para \*autoequity\* e \*autofin\*) devem ser registradas através do canal "Me ajuda tec" para contabilizar o custo e o esforço ([00:23:38](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.18csoorxtxjy)). Gustavo Akira Uekita confirmou que um card de "Me ajuda tec" para a análise de fraude já foi criado após a solicitação inicial ([00:24:41](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.pi3h2o28mm42)). Gustavo Akira Uekita mencionou que, para a análise de problemas de \*crash\* em iPhones novos, ele pode pedir à equipe de app para criar um card de "Me ajuda tec" também ([00:26:37](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.7i9inkkzt7ol)).
  - **Monitoramento e Documentação de Fluxos**: Gustavo Akira Uekita está mapeando a necessidade de monitores adicionais e melhorias para a biometria app em relação a logs e monitores. Além disso, ele está criando uma documentação dos fluxos (políticas e \*drivers\*), principalmente dos fluxos gerais, para facilitar o \*troubleshoot\* ([00:27:47](https://docs.google.com/document/d/1o896XTkGxSsflxIfNFNUbRXndaDA-yAryUl0-uxaXbc/edit?ouid=108913238464406425154#heading=h.6gafucxtrmnr)). Henrique Luiz Sousa sugeriu que, embora a tarefa separada seja ideal, ele pode manter o registro dessa atividade dentro das tarefas já em andamento, desde que seja balanceado e que tarefas maiores sejam separadas para visibilidade .

### Próximas etapas sugeridas

  - Luiz Morais irá puxar manualmente os rename e outras coisas para passar logo na frente e fazer a flag.
  - Rudolfo Borges Oliveira irá conversar com Aurélio sobre os pontos de Pix pendentes e a descrição do componente para criar a task.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=IMX0zV929iczolZPBVFADxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 18 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Bom dia, Thagão.  
**Thiago Lobo Da Silva:** Bom dia, mestre.  
**Luiz Morais:** Beleza. Eh, mano, eu vão PR tá já tá massa  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** já. Eh, aí eu só não deu o aprove já para com vocês. A gente subir a CR entrou aí, ó. A gente subir depois de subir essa flag que a gente já desabilita, a gente garante, né?  
**Thiago Lobo Da Silva:** É, eu acho que é melhor  
**Luiz Morais:** E vai falar OK. Eu já olhei aquela questão do ir pro fall e tal,  
**Thiago Lobo Da Silva:** mesmo.  
**Luiz Morais:** eh se não achar ele, configuração do fluxo, ele vai simplesmente passar e tal, mas tem aquele outro ponto também que o processado tá mandando só um, então isso aí pode acabar gerando uma confusãozinha e então é melhor a gente desabilitar de vez,  
**Thiago Lobo Da Silva:** Угу.  
**Luiz Morais:** aí sobe para não ficar é esperando. Aí sobe desabilitado e aí já ajusta aquele processado,  
**Thiago Lobo Da Silva:** Não concordo.  
**Luiz Morais:** tá? Um e tal,  
**Thiago Lobo Da Silva:** Acho que tem que acho que tem que ter a flag  
**Luiz Morais:** né? Aí pior que para flag eu vou ter que fazer parte que tá na tua tesc.  
   
 

### 00:02:22

   
**Luiz Morais:** Eu tô pensando em puxar manualmente aqueles rename,  
**Thiago Lobo Da Silva:** mesmo.  
**Luiz Morais:** aquelas coisas que passar logo na frente e aí faço a minha flag e aí depois tu faz, quando fizer mé com ma atualizar já vai. É bom até que o os próximos P ficam mais enxutos, porque aquelas renames também estão nos meus gráficos que tá lá. A gente já passa isso,  
**Thiago Lobo Da Silva:** Uhum. Não,  
**Luiz Morais:** né?  
**Thiago Lobo Da Silva:** perfeito.  
**Gustavo Akira Uekita:** Sim,  
**Thiago Lobo Da Silva:** Puxa dessa tesque aí e ativa  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** é porque senão a PR tá muito grande, pessoal.  
**Thiago Lobo Da Silva:** lá.  
**Gustavo Akira Uekita:** Você já tá em quase 20 arquivos perto do cara do Thaago.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** as próximas tarefas é bom a gente separar rename sozinho pra gente não ter a confusão.  
**Luiz Morais:** é essa aqui tem,  
**Thiago Lobo Da Silva:** Total.  
**Luiz Morais:** essa aqui tem cor de review minha. Eu quebrei até em dois prs para exatamente porque eu tava com 20 arquivos. Tá pelo menos 10 em 10.  
**Gustavo Akira Uekita:** Melhor.  
**Thiago Lobo Da Silva:** Não, fechado.  
**Rudolfo Borges Oliveira:** Bom dia, pessoal.  
   
 

### 00:03:16

   
**Gustavo Akira Uekita:** Bom dia, Rodolfo.  
**Thiago Lobo Da Silva:** Bom dia.  
**Rudolfo Borges Oliveira:** E aí,  
**Thiago Lobo Da Silva:** Bom  
**Luiz Morais:** Rudolf.  
**Rudolfo Borges Oliveira:** mudamos o horário da  
**Thiago Lobo Da Silva:** dia,  
**Gustavo Akira Uekita:** Mudamos. O Henrique mudou eh terça, né, gente?  
**Rudolfo Borges Oliveira:** lá?  
**Gustavo Akira Uekita:** A gente começou novo horário ontem.  
**Thiago Lobo Da Silva:** Aham.  
**Gustavo Akira Uekita:** Eu tô até perdido no tempo, pessoal.  
**Rudolfo Borges Oliveira:** Eu também tô nessa, cara. Trabalhei sábado, domingo, aí me dei uma semana na outra.  
**Thiago Lobo Da Silva:** Ло.  
**Gustavo Akira Uekita:** Nossa,  
**Rudolfo Borges Oliveira:** Tô meio perdido que de hoje.  
**Gustavo Akira Uekita:** cara. Ontem eu trabalhei acho que até umas 8 conversando com o time de app. Eu eu eu ainda ten que conversar com eles aind. Nossa. Esse negócio de esse negócio de cartões é maluquí.  
**Luiz Morais:** Vai ser lá, vai ser aqui, vai ser como o cartão aqui que eu falo é na acreditas  
**Gustavo Akira Uekita:** É cartão. Então o que que acontece?  
**Luiz Morais:** porque ele já tem um operador aqui a cuidar de parte,  
   
 

### 00:04:06

   
**Gustavo Akira Uekita:** Hum. A gente tem o nosso,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** tem o fornecedor lá que é, eu esqueci o nome, que vai se ficar responsável por algumas questões, principalmente Kypsonc, etc. Tanto que Kypson C deles não vai passar por trush. Então, não sei se isso é bom ou ruim, mas aí detalhes. Ã, em relação à biometria do próprio fluxo de cartões, vai ser biometria app, só que eles estão colocando o componente de biometria nosso de biometria app dentro de CMS de do app, que atualmente a gente tem duas formas de fazer o as questões de app, né? a gente tem a questão de desenvolvimento na parte de normal, né, tipo, ah, vou lá escrever o código, escrever as telas, etc. E a gente tem o CMS, que é a parte configurável lá, telinhas prontas, já componentes prontos e ficar configurando. Eh, é isso que o time de app tá fazendo agora. Eh, tem que passar algumas autorizações pro time de components  
**Luiz Morais:** consegue colocar nossa biometria móvel no no CMS,  
**Gustavo Akira Uekita:** pro se consegue.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Na verdade, o CMS vai ser um novo formato em que app é feito aqui dentro da Creditos.  
   
 

### 00:05:29

   
**Gustavo Akira Uekita:** Então, tipo, tudo tem que passar ser um componente do CMS para ser reutilizável em todos os fluxos de forma fácil. Isso vai gerar uma melhora em velocidade pro time de app, por causa que isso vai ficar mais fácil de desenvolver. Segundo, vai ficar mais fácil de buildar o app também. Não vai ser mais 20 minutos de build, graças a Deus não aguenta.  
**Luiz Morais:** T el não precisa buildar tudo mais, né?  
**Gustavo Akira Uekita:** É exato. Esse é o ponto. Não precisa mais buildar tudo. 20 minutos de build não vai existir mais, graças a Deus.  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** Não aguento mais ficar 20 minutos esperando uma mudança. Eh, em relação à nossa biometria, eles eles se dispuseram a colocar por nós, então eles que estão fazendo essa mudança. Eh, que antes o time de cartões queria fazer o app viw para pro fluxo e para depois voltar pro app para voltar para fluxo de cartões, que é um fluxo bem ruim.  
**Luiz Morais:** Aí eles vão fazer a nossa, eles vão incluir a nossa biometria lá, vou criar uma  
**Gustavo Akira Uekita:** Não, eles vão criar a nossa é a nossa.  
   
 

### 00:06:28

   
**Luiz Morais:** outra  
**Gustavo Akira Uekita:** Eh, a gente é padrão. Então, tipo, se alguém tentar sair de trust com biometria, tá errado.  
**Luiz Morais:** é vai ser redundância, né?  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** Seria redundância.  
**Gustavo Akira Uekita:** Vai ser redundância além de tirar o propósito de trush.  
**Luiz Morais:** Agora o CMS ele parece um pouco com essa ideia do orquestrador, né? Não é a mesma coisa,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** mas  
**Gustavo Akira Uekita:** é uma ideia com orquestrador, só que o orquestrador que o que o time lá do pessoal que o Auréli,  
**Luiz Morais:** m,  
**Gustavo Akira Uekita:** o pessoal tá fazendo é mais web.  
**Luiz Morais:** né? Não vai ter imóvel não,  
**Gustavo Akira Uekita:** O é o mobile,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** eles estão com outro planejamento,  
**Luiz Morais:** Mas essas tanto CMS quanto o orquestrador assim funcionando a ideia igual nenhum.  
**Gustavo Akira Uekita:** não é? Ótimo. É uma ideia  
**Luiz Morais:** Vai funcionar. Eu sei que vai funcionar. Acredito que vai funcionar.  
**Gustavo Akira Uekita:** excelente.  
**Luiz Morais:** Eu tô dizendo assim que depois que funcionar isso parece algo mais complexo.  
   
 

### 00:07:22

   
**Gustavo Akira Uekita:** Facilita bastante.  
**Luiz Morais:** Vai  
**Rudolfo Borges Oliveira:** Restrador tá saindo, cara. Acho que o o Cov ali já algumas voltas de ATP e  
**Luiz Morais:** entrar.  
**Rudolfo Borges Oliveira:** tal,  
**Gustavo Akira Uekita:** Boa.  
**Rudolfo Borges Oliveira:** já rodando. A gente já tá no segundo componente ali, componente de validação bancária.  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** Agora começamos semanas componente saindo é pizza.  
**Gustavo Akira Uekita:** PX.  
**Rudolfo Borges Oliveira:** Um somente  
**Gustavo Akira Uekita:** Ai Jesus Cristo, metr  
**Luiz Morais:** A escalabilidade geral deve ficar ótimo,  
**Rudolfo Borges Oliveira:** Pixel.  
**Luiz Morais:** né? Não, depois  
**Gustavo Akira Uekita:** não tanto quanto sem também fica uma escalabilidade  
**Luiz Morais:** doador  
**Gustavo Akira Uekita:** B, mas assim  
**Rudolfo Borges Oliveira:** Agora com relação a build, cara, é tá tá meio tá complicado e tá pequeno quando crescer.  
**Luiz Morais:** agora verde deve ser um desafio, né? Organizar tudo aí.  
**Rudolfo Borges Oliveira:** que a gente usa NX, né, como monorretor.  
**Luiz Morais:** Всё.  
**Rudolfo Borges Oliveira:** Por enquanto tá bem complicado lá os builds aí, mas enfim, vai estabilizar algum momento.  
**Gustavo Akira Uekita:** Já tá separando por por contexto ou build.  
**Rudolfo Borges Oliveira:** Não,  
   
 

### 00:08:22

   
**Gustavo Akira Uekita:** Não é tudo  
**Rudolfo Borges Oliveira:** ainda não. Por enquanto tudo junto,  
**Gustavo Akira Uekita:** junto.  
**Rudolfo Borges Oliveira:** mas o NX tem aquela aquela flag que ele identifica o que foi afetado, né? A daí ele consegue fazer o build só do que de fato necessário,  
**Gustavo Akira Uekita:** Sim.  
**Rudolfo Borges Oliveira:** mas ainda assim tá bem bem lento. Acho que deve tá batendo 20 minutos já e nem só tem temos três componentes, quatro.  
**Gustavo Akira Uekita:** É, pessoal, se quando a gente for fazer, quando for chegar lá, todos os componentes, nossa senhora. Uma hora de  
**Rudolfo Borges Oliveira:** Exatamente.  
**Gustavo Akira Uekita:** build, bit.  
**Luiz Morais:** Henrique  
**Gustavo Akira Uekita:** É,  
**Rudolfo Borges Oliveira:** B  
**Gustavo Akira Uekita:** a gente não falou nada,  
**Luiz Morais:** não  
**Gustavo Akira Uekita:** mas já também já são 10:10.  
**Thiago Lobo Da Silva:** É, bora começar então.  
**Gustavo Akira Uekita:** É, qualquer coisa a gente passa para ele em na C.  
**Thiago Lobo Da Silva:** Fechou. Começando da esquerda pra direita. Aliás, tá direito pra esquerda,  
**Luiz Morais:** Opá, agora na outra tela.  
**Thiago Lobo Da Silva:** Luiz.  
**Luiz Morais:** Pronto, eu tô nessa aí da da flag.  
   
 

### 00:09:28

   
**Luiz Morais:** Eu já implementei, já coloquei ali em stage. Vou testar agora desabilitado. E aí depois de teste habilitado, eu vou testar ela. Vou pedir para Rodolfo Henrique habilitar pelo canal.  
**Thiago Lobo Da Silva:** Show.  
**Luiz Morais:** Eh, aí após isso, né, passar essas esses PR que estão aí na fila. Eh, desde a última dele também atuei em revisões, teve bastante PR do compon bastante PR de componentes aqui também em revisões e até a próxima dele. É isso. Terminar essa tesca passar os péss estão aí puxar o seu último card que tá em duis. Thaago já assinou um, puxa esse outro já. Ah, da minha parte é isso. Tem uma coisa que acho que melhor deixar pro dele, que essa flag, ela é um pouquinho diferente, mas para não fugir muito assunto, deixa a voz dele aí.  
**Thiago Lobo Da Silva:** Fechou aqui, né?  
**Gustavo Akira Uekita:** Opa, pessoal. Eh, em relação a Doni, eu tenho que lembrar cois das de CAF foi ontem para Doni. Ã, eu acho que foi o carro register document, se eu não me engano. E desce mais um pouquinho, Thaago.  
   
 

### 00:11:05

   
**Gustavo Akira Uekita:** Só para eu ver se se tem mais alguma de don.  
**Luiz Morais:** tá querendo acabar o do carro de entrar.  
**Gustavo Akira Uekita:** Eh, o objetivo é esse, gente. Quanto mais rápido a gente acabar capa, melhor.  
**Luiz Morais:** Aí Rodolfo tava achando interessante quando entrava no projeto tava acabando.  
**Gustavo Akira Uekita:** É.  
**Luiz Morais:** Nós estamos no restinho no projeto aqui. Aí o Aquira falou: "Ah, não tem mais card para mim, vou pro outro". Aí já tá quase acabando.  
**Gustavo Akira Uekita:** Ah, não. E a desenvolve muito rápido e também eu só faço revisão. Eh, subindo. Pode subir, cara. Eu acho que já eu acho que tá tudo bem. Ã, eu já coloquei para code review criar tipo de de document manager manager  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** result. Ah, adicionei produto e fluxo para cartão de crédito, pro time de components. Tanto que eu tinha um card até no outro no outro board também.  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** de components. Eu acho que eu fechei lá também, Henrique.  
   
 

### 00:12:02

   
**Gustavo Akira Uekita:** Então, hum, tá tudo tranquilo. Eh, ontem também eu adicionei a subi o PR de adicionar novas chamadas de Trust, só que em relação a documentos Copia Manager, que eu fui fazer uma revisão lá e faltava as chamadas de documentos copia manager,  
**Luiz Morais:** Sì.  
**Gustavo Akira Uekita:** já tá em code review. Já o o Eduardo Costa já fez algumas ponderações, eu já resolvi as ponderações dele, então eu só tô esperando ele fazer o o último review para eu subir. Eh, vai ser a versão 2.62. Ah, depois e é que lá o Microsoft Stit vai faz por versões 2.61 para 2.62 e assim por diante. Tem que gerar o release. Depois eu vou gerar o release quando já tiver na master. Eh, eu tenho uma eu tenho alguns pontos para falar sobre a tarefa de implementar estratégia para cois de provedor, porque a gente pode decidir se vai continuar sem flexm ou se a gente coloca o flexmith para fazer a parte do teste AB. H, mas por enquanto não é necessário nesse caso por causa que eh eh por enquanto a gente tá fazendo documentoscopia de documentos não estruturados, então não tem um teste AB,  
   
 

### 00:13:15

   
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** mas quando for para CAF documentoscopia mesmo ou para qualquer outro documentoscopia, seria necessário fazer algum tipo de mecanismo para testear bem, a gente pode discutir depois. Além disso, tem alguns pós des, mas da minha parte é isso.  
**Thiago Lobo Da Silva:** Fechou. Ã, basicamente eu testei, né, a a tarefa 2596 ali em stag entre ontem, a tarde de hoje de manhã. Eh, ficou bem grande, né? Acho que a gente tá esperando aí mais a revisão quanto a flag para poder virar esse cara. teve o fator do rename ali do do vendor, do provider, então ficou bem grande, mas ontem o Luís e o Akira comentaram lá algumas coisas que poderiamor ser melhoradas. Ã, acho que tudo tá tá bem como esperado agora. E aí eu peguei também essa realizar teste integrado em stage justamente para para fazer os testes tanto agora quanto seja bagulho isso aqui, tanto agora quanto com a flag,  
**Luiz Morais:** Да.  
**Thiago Lobo Da Silva:** né? Então, esperando esse cara aí, quando a flag tiver pronta, a gente sobe com mais segurança  
**Luiz Morais:** Eu até já olhei,  
**Thiago Lobo Da Silva:** também.  
   
 

### 00:14:33

   
**Luiz Morais:** já revisei. Acho que fou bom. Eh, só não dei o approve só pra gente combinar passar a flag antes,  
**Thiago Lobo Da Silva:** Uhum. Não, mas esperar.  
**Luiz Morais:** mas eu acho que ele já tá no ponto  
**Thiago Lobo Da Silva:** Fechou.  
**Luiz Morais:** já.  
**Thiago Lobo Da Silva:** É mais seguro  
**Gustavo Akira Uekita:** Eu concordo com o Luiz.  
**Thiago Lobo Da Silva:** mesmo.  
**Gustavo Akira Uekita:** Eu concordo com o Luiz. Já tá no ponto de approve. Eu só não dei o meu approve pelo mesmo motivo de subir a flag primeiro,  
**Thiago Lobo Da Silva:** Não, então tá.  
**Gustavo Akira Uekita:** depois a gente já sobe o seu  
**Thiago Lobo Da Silva:** Fechou. Fechou.  
**Gustavo Akira Uekita:** pé.  
**Thiago Lobo Da Silva:** E do meu lado é isso, pessoal. Pós daily.  
**Rudolfo Borges Oliveira:** Acho que eu tenho um rapidão. Bom, eu não consegui conversar ainda com Aurélio, tenho, acho que ele tá bem corrido ali do lado dele. Tem uns pontos ali de Pix que tava pendente ali pra gente avançar. E aí como eu tentei, tentei ontem o dia todo, eu não consegui.  
   
 

### 00:15:20

   
**Rudolfo Borges Oliveira:** Aí até mandei ela aí no canal, mas eu não consegui avançar sobre aquela descrição lá do componente, né? Aí não criar tesquec também porque adiantar criar tesquec avançar com ela. Assim que eu conseguir bater um papo com ele ali, eu já faço. Eu não mandei mensagem como eu fiz ali pro de Pix porque eu acho que tem detalhes tá bem confuso esse negócio de de parte application tal. Eu queria conversar de fato 30 minutinhos com ele ali no call para não ficar nenhum tipo de ruído. Depois a gente avançar aqui na alteração e e não fazer sentido. Olha, se que eu conseguir aqui, eu eu  
**Luiz Morais:** Eu tenho só um comentário, na verdade, eh, sobre essa flag aí, que ela é uma flag que ela não tem aqueles overrides, na verdade, pelo que a gente tinha pensado, é desnecessário, já que a configura vai controlar essa questão de fluxo, etc, que é que a gente tem overris. Pela última vez que tinha visto algo assim na época do Maon, ele disse que só tinha uma flag desse tipo aí, só não tava usando muito. Aí eu gostaria de ver com vocês se a gente mantém essa flag, apesar dela não ser muito usada. Basicamente ela espera on ou off, eu não sei muito bem como tá lá no flag smith, mas ela é uma flag mais objetiva, ela só quer que diga que se estabilitado ou não, diferente das outras que que quer saber o testa B fluxo tanque do R.  
   
 

### 00:16:55

   
**Luiz Morais:** Aí vocês acham que pode manter assim essa flag só pede o o is enable sem aquelas conditions,  
**Gustavo Akira Uekita:** Tá  
**Luiz Morais:** aquelas coisas ou tentar uma outra,  
**Gustavo Akira Uekita:** bom.  
**Luiz Morais:** mas se a gente tentar outra a gente teria meio que ficar redundante, tá? Vou colocar,  
**Gustavo Akira Uekita:** Para mim on e off já é o suficiente por causa por causa da natureza do que a gente tá  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** fazendo no momento. Acho que é suficiente. Eh, desde que o off funcione de forma correta, tá tudo bem.  
**Luiz Morais:** p\*\*\*\*, eu também acho melhor com essa. Ela só não é muito usada. Só queria comentar porque até porque eu poderia ter algum motivo para não ser usada aqui, né? Mas pelo visto é só é natural mesmo, né?  
**Henrique Luiz Sousa:** Acho que sem o segment overhide tem tem menos risco,  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** né? O segmento overhide quando você tenta por ele,  
**Luiz Morais:** É. É,  
**Gustavo Akira Uekita:** Sei  
**Henrique Luiz Sousa:** o AB então fica bizarro,  
**Luiz Morais:** é melhor.  
**Henrique Luiz Sousa:** cara. É,  
**Luiz Morais:** É bizarro  
   
 

### 00:17:52

   
**Henrique Luiz Sousa:** é,  
**Gustavo Akira Uekita:** meus pos deles são sobre isso, não é verdade?  
**Henrique Luiz Sousa:** é. A gente sofreu,  
**Gustavo Akira Uekita:** Mas  
**Henrique Luiz Sousa:** sofreu ontem, acho que foi ontem mesmo. Colocamos 5050 lá para alto da da biometria, né, paracavel nova e não passava não passava casos na na nova. Aí eu fui fui mexendo lá até conseguir ajustar, cara. Mas eu tive que pôr 50% na flag, no principal lá no no AB configurado e depois e no segmento overhide e por 50 também. Mas é, o comportamento é muito estranho desses segmentos com AB. Fica, fica bem estranho mesmo.  
**Gustavo Akira Uekita:** Ontem eu ontem eh o Gabriel conversar comigo sobre biometria app. Eh, a gente teve tem alguns pontos em relação a isso, né? E tava dando erro, né? Porque em produção, aí o Gabriel veio perguntar algumas coisas para mim, respondi para ele, né? Falei: "Ah, não vejo problema". Só que eu tinha esquecido de um ponto bom e bem importante, que os BFFs, tanto de Trust quanto de mobile são muito diferentes.  
   
 

### 00:18:49

   
**Luiz Morais:** Trabalhando  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** Aí o que que acontecia? Tá invaindo será ZDF SDK. Tanto que eu mandei mensagem pro Henrique ontem por vias de por causa de Flex MIF que tava retornando alguma coisa errada e ainda tá retornando, tá gente? Eh, só que o que que acontece? Isso gerava erros em biometria por causa que o BFF não sabia lidar com o provedor Seráfk. Eh, ontem a gente subiu um PR junto com o time de app, tanto que agora eu tenho permissão para aprovar como mobile BFF, gente. Precisando de approve mobile BFF,  
**Henrique Luiz Sousa:** Aí  
**Gustavo Akira Uekita:** estamos aí.  
**Henrique Luiz Sousa:** sim.  
**Gustavo Akira Uekita:** Eu tô no time de mobile BFF tecnicamente.  
**Luiz Morais:** duas equipes agora, né?  
**Gustavo Akira Uekita:** Mas o que que aconteceu? Como como não tava fora do Enum e o grafikel lá de de mobile é tudo Enum, eh começou a travar as biometrias app, muitas biometrias app estavam sendo travadas. Eh, a gente subiu emergencial ontem, eh, acho que era 7 da noite, eu tava subindo PR.  
   
 

### 00:20:07

   
**Gustavo Akira Uekita:** Eh, foi aprovado, já subiu, tá tudo bem. Biometria voltou a funcionar do jeito correto, só que sugeram alguns probleminhas e tals. Tanto que eu tô criando monitores para o mobile BFF de Trust, só da parte de Trust, como mutations e e coisas de biometria, pra gente ter certeza que tá funcionando da forma correta. Ontem também eu tive que conversar com o time de app por causa que eles estão colocando nosso nossa nosso componente de biometria dentro do CMS de de app agora para suprir a necessidade de cartões. Então eu tô ontem a gente já criei aquele o produto e o fluxo de de cartões. A gente tá vendo semestre de cartões. Preciso da atualização do iOS do pessoal de components para prosseguir alguns testes com chard para por causa que tava dando alguns crashs com a FaceTech SDK em iPhones muito novos, tipo um iPhone 17 Pro Max tava dando erro, então preciso da da atualização lá do pessoal de components por causa que nas novas versões da tanto da Facete quanto da do Seras tem melhorias com relação a crash. É, a gente tem, eu também tava conversando ontem com o time de fraude, time de fraud me chamou para algumas análises em relação ao de autofim, tanto que tem o chamado aberto lá pro time de components.  
   
 

### 00:21:36

   
**Gustavo Akira Uekita:** Eu já coloquei alguns comentários ã auto equity, tanto que eu queria verificar um ponto com Henrique depois. Eh, Henrique, depois verifica para mim porque Auto Equity às vezes faz documentoscopia digital e documentoscopia manager na mesma no mesmo documento. Eh, eu não sei se era alguma coisa esperada, mas eu eu sinceramente fiquei meio confuso.  
**Henrique Luiz Sousa:** Estranho, hein?  
**Gustavo Akira Uekita:** É estranho. É e é por isso que eu fiquei confuso.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Eu falei  
**Henrique Luiz Sousa:** Cara, é, abre um card para components,  
**Gustavo Akira Uekita:** assim:  
**Henrique Luiz Sousa:** coloca um exemplo lá para eles analisarem. A gente vai precisar levar pro time e dar uma olhada, mas é bem estranho  
**Gustavo Akira Uekita:** "Beleza, beleza. É, eles fizeram a tá falando dos dois,  
**Henrique Luiz Sousa:** isso.  
**Gustavo Akira Uekita:** Autofim não está salvando os dados de OCR dentro de documento. Eh, tanto que é isso que eu coloquei como uma das possíveis causas que o crio não tá conseguindo retornar os dados de OCR.  
**Henrique Luiz Sousa:** Eles não estão salvando o OCR em documento.  
**Gustavo Akira Uekita:** Sim,  
**Henrique Luiz Sousa:** Ah, mas aí é,  
   
 

### 00:22:28

   
**Gustavo Akira Uekita:** eles fazem o eles fazem o OCR certinho,  
**Henrique Luiz Sousa:** mas eles não salvam,  
**Gustavo Akira Uekita:** eles não salvam documentos, os dados.  
**Henrique Luiz Sousa:** tá?  
**Gustavo Akira Uekita:** Isso pode ser uma dos motivos do chamado estar sendo aberto por causa que, por exemplo, se o CR não tá dentro do documento, não tem como decidir retornar esses dados. Decide o que que Deci faz quando ele ouviu tanto manager quanto documento escopeta  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** digital, ele vai lá, pega, chama document, pega os dados de documento, chama trust para saber o resultado, né? em documento desculpital, por exemplo, ele vai lá em PDA, que é documento análise e pega os resultados.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** Porém, se não tem os dados de OCR dentro do documento, possivelmente tá dando erro por causa disso.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** E aparentemente é todos os casos por  
**Henrique Luiz Sousa:** Tá  
**Luiz Morais:** fluxos como esse, Henrique, se pudesse depois tiver um tempo para documentar,  
**Gustavo Akira Uekita:** causa  
**Henrique Luiz Sousa:** bom.  
**Luiz Morais:** seria bacana. Eu confesso que ainda tem alguns gaps, bastante gap.  
**Gustavo Akira Uekita:** e é que autofim e autoe equity são dois fluxos diferentes, tanto que eu expliquei lá também, autofim, eles têm a política no meio, a política de OCR no meio do fluxo, tanto que eles chamam decisioning, etc.  
   
 

### 00:23:38

   
**Gustavo Akira Uekita:** Mas eu acho que a última parte da política é igual a autoecut, por isso que tá dando erro,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** por causa que eu acho que esse ele ainda tá tentando pegar do driver de documentoscopia, documentoscopia geral,  
**Henrique Luiz Sousa:** Tá,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** tá bom. Eh, ô Akira, esse como que chegou até você esse esse pedido aí para para olhar para esses  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** pontos,  
**Gustavo Akira Uekita:** tá, temos eh três questões. Qual das três foi temos mobile cartões  
**Henrique Luiz Sousa:** tá? Eh, vamos lá. Eh, o time o Boá, a estrutura de catelhó pediu pra gente não fazer atendimentos fora por fora do do canal lá do Me ajuda tec, tá? Então,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** eh, a gente precisa ter registrado esse, essas necessidades ali, tipo, fazer essas análises que, que você precisou para, para autoecit, por exemplo, autofim, né? Eh, precisa ela precisam ter um um card de me ajuda para ter a representação ali das coisas que que tá rolando,  
**Gustavo Akira Uekita:** Tanto que  
**Henrique Luiz Sousa:** tá?  
   
 

### 00:24:41

   
**Henrique Luiz Sousa:** Aí você pode seguir, se você se você tiver com a mão na massa,  
**Gustavo Akira Uekita:** tem.  
**Henrique Luiz Sousa:** tiver fácil para você analisar, você pode dar o assign ali e fazer, tá tudo bem. Se você se entender que é rápido,  
**Gustavo Akira Uekita:** Hum.  
**Henrique Luiz Sousa:** né? Mas eh a gente precisa ter essa visão, porque a gente tá levantando todo o o custo ali de fazer esses atendimentos e e chamados que  
**Gustavo Akira Uekita:** Ah,  
**Henrique Luiz Sousa:** chegam.  
**Gustavo Akira Uekita:** temos eh tem dois pontos, tá? Eh, da minha ajuda até que tem o card, sim,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** eu pedi para criar, eu comecei a análise um pouco antes do de da criação do card,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** mas o criação do card já veio já. Então, tipo assim,  
**Henrique Luiz Sousa:** Legal.  
**Gustavo Akira Uekita:** ela veio, ela veio no meu privado pedindo uma análise extremamente rápida. Eu falei: "Beleza, mas tem que ter me ajuda, eu tenho que abrir o chamado para que esse a gente precise descalculado." Aí ela criou tanto que eu eu só não sei como eu eu mudo pro assign,  
   
 

### 00:25:31

   
**Henrique Luiz Sousa:** Legal.  
**Gustavo Akira Uekita:** etc, de direto do minha ajuda tec. Eu não sei para onde vai os as coisas certinho. Se tiver no em components, eu dou assign em mim. Ã,  
**Henrique Luiz Sousa:** Ela te mandou o link.  
**Gustavo Akira Uekita:** ela me mandou o link do minha ajuda tec do PR.  
**Henrique Luiz Sousa:** o que ela criou, né?  
**Gustavo Akira Uekita:** É isso.  
**Henrique Luiz Sousa:** Aham.  
**Gustavo Akira Uekita:** Ela ela me me cham ela eu falei para ela, ó, cria o card, me manda o link,  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** ela criou lá o me ajuda até que aí eu já abriu já no  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** portal do time de app, do time de cartões,  
**Henrique Luiz Sousa:** Entendi.  
**Gustavo Akira Uekita:** eu conversei rápido com eles, era uma análise de 1 minuto e meio. Eles só perguntaram qual era o o evento de biometria que eu falei é esse e do time de app eles pediram uma,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** eles falaram que era uma ajuda rápida, mas aparentemente e eh iPhone 17 Pro Max tem algum algum problema com nossa biometria? Eu acho que ela algum problema com Seras na versão atual que a gente tá.  
   
 

### 00:26:37

   
**Henrique Luiz Sousa:** Tá,  
**Gustavo Akira Uekita:** Então então eu tava tentando analisar junto com o time Jep esses problemas.  
**Henrique Luiz Sousa:** entendi.  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** mas se precisar também eu falo pro pessoal de app criar um um minha ajuda até que como eu falei para eles criarem lá do produto e do fluxo.  
**Henrique Luiz Sousa:** Uhum. Tá bom. É, eu acho que deveria e acho que precisaria ter sim pra gente ter isso representado. Eh, a ideia é ter eh fechar o levantamento de todo de todo o custo, né, todo o esforço que a gente leva sustentando a as aplicações e as coisas. Então, o ideal é ter também esse esse card. Eh, pode seguir ajudando eles, mas aí só falo, ó, só precisa abrir esse me ajuda tec aqui pra gente.  
**Gustavo Akira Uekita:** T is contabilizado. Eh, não diminui a velocidade de entregas de algumas coisas por causa que eu tô usando muito IA para ajudar  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** nesses pontos. Então então é bem mais fácil do que antigamente. Antigamente eu não teria entregado nada ontem, mas nada mesmo. Mas mas assim, eh, biometria, biometria app,  
   
 

### 00:27:47

   
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** eu precisa de alguns monitores a mais e algumas melhorias. Eu tô mapeando todas elas, tanto em relação a logs quanto em relação a monitores mesmo. Eu já tô criando esse, eu já tô já tô mapando todas essas questões e como o Henrique e o Thigo pedem bastante também para ajudar nossos para ajudar a entender os fluxos, eu tô criando uma documentação de fluxo, de os fluxos, principalmente de geral, né? Tipo, ah, todos os fluxos que eu conhecer, eu vou documentar todos os todas as políticas, drivers,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** o que eu conhecer, eu vou tentar documentar para ficar mais fácil double shoot se precisar. Aí eu não sei se eu crio um card para isso ou se eu faço se eu faço no tempo  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** livre.  
**Luiz Morais:** Что?  
**Henrique Luiz Sousa:** Eh, desculpa. Ficou era uma pergunta para mim o final.  
**Gustavo Akira Uekita:** É, eh, basicamente é tipo, ah, eu crio uma tarefa para isso ou simplesmente faço e depois eu e deixa contabilizado dentro das tarefas que eu já tô fazendo? Porque assim,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** o tempo vai ser contabilizado de qualquer forma.  
**Henrique Luiz Sousa:** Uhum. Tá. Ah, cara, acho que pode manter na na que você tá. É, é legal a gente sempre tarefa separada, mas também, putz, chega um momento que é é pode ser muita coisa, né? Vamos tentar ir dosando ali, pô, uma coisinha rápida, beleza, né? E assim, entra na na tarefa que a gente tá. Se se é um pouco maior, vamos separar para para ter visão. Beleza? é importante eh ter separado às vezes porque ela ajuda no futuro a gente a consultar ali, né, algumas algumas entregas, atividades, dá para separar PR também pelo pela tesc e tal, então traz um certo isolamento, mas vamos balanceando aí. Beleza, fechamos.  
   
 

### A transcrição foi encerrada após 00:30:26

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr