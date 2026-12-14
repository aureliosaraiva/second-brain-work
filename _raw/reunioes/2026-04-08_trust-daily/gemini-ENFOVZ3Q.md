# ð Observações  

 8 de abr. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MDhUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.cpkpvkp75kib) 

  

### Resumo

A equipe revisou a latência da tela branca, alinhou as atualizações do SDK da Serasa, e discutiu restrições de formato de arquivo para captura de documentos de renda e residência.  
  
**Latência e Atualização do SDK**  
Foi discutido o problema da tela branca no fluxo, que é causada pela latência na resposta de *endpoints* e pode exigir a adição de um *loading*. A Serasa entregou a versão 2.05 do SDK, removendo o *loading* inicial e melhorando a experiência do usuário, embora existam fluxos de SDK diferentes para automóvel e consignado.  
  
**Validação de Fraude e Biometria**  
A equipe alinhou a necessidade de gerar uma biometria na Único para validar a política de fraude, o que é um teste essencial para o avanço da subida de 20% em produção. O fluxo de teste *Trust Pay* não estava disponível em *staging* para documentoscopia, e será ajustado para garantir o alinhamento correto.  
  
**Restrições de Documentos e Prioridades**  
A Certa recomendou não usar captura de fotos em tempo real para comprovantes de renda e residência, favorecendo o anexo de PDF para validação de metadados, apesar das preocupações de contorno por fraudadores. A equipe concordou em priorizar a finalização do componente de residência antes da documentoscopia adicional e da migração para o *monorepo*.

### Detalhes

  - **Discussão sobre Tela Branca e Latência de Loading**: A equipe discutiu um problema de tela branca no fluxo, que Erika Miwa Takahama comparou a um problema anterior no início do fluxo que envolvia um \*loading\* branco. Luiz Morais explicou que a latência pode ocorrer durante o retorno da resposta de um \*endpoint\*, o que causa a tela branca, e eles pretendem mapear a latência para determinar se é de origem interna ou da Serasa, sugerindo adicionar um \*loading\* ([00:00:00](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.ixv7f02lle7j)) ([00:03:00](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.5yyq3uh0ylpz)). Eles concordaram que pode fazer sentido envolver Henrique Luiz Sousa e a equipe de componentes, pois o problema parece similar ao que ocorreu anteriormente no fluxo ([00:01:59](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.iav9l2dpqv4i)).
  - **Atualizações do SDK e Testes de Staging**: Henrique Luiz Sousa confirmou que a Serasa entregou uma atualização do SDK (versão 2.05), que alterou o momento do \*loading\* ([00:03:00](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.5yyq3uh0ylpz)). O \*loading\* inicial foi removido e agora o usuário pode selecionar o arquivo, com o \*loading\* entrando em seguida, o que melhorou a experiência ([00:03:55](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.5e5n9swb4p3w)). Erika Miwa Takahama confirmou que testou a experiência em \*staging\* ([00:05:04](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.wvthzxpyvm2e)). Luiz Morais e Henrique Luiz Sousa discutiram as diferenças de fluxo, com a versão antiga do SDK sendo usada para fluxos de automóvel e a nova para consignado ([00:05:47](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.ivlxix2bqttq)).
  - **Alinhamento de Fluxos de Teste e Pendências Técnicas**: Luiz Morais identificou que o fluxo de teste que eles estavam usando era o \*Trust Pay\*, que não está atualmente disponível em \*staging\* para a documentoscopia. Ele se comprometeu a testar os outros fluxos e Henrique Luiz Sousa se comprometeu a ajustar \*staging\* para garantir que tudo fique certo ([00:07:06](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.5oz091usyxyw)). Luiz Morais também forneceu uma atualização sobre suas tarefas pendentes, incluindo a finalização de diversos \*cards\* e \*pull requests\* (PRs) relacionados à atualização de chamadas de \*microservice\* e parametrização de ícones, observando que o último está em \*code review\* e aguarda um teste em \*staging\* pela equipe de \*autoequity\* ([00:08:16](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.pr968xemw2y2)).
  - **Biometria e Validação de Fraude com Único**: Henrique Luiz Sousa atribuiu a Luiz Morais uma nova tarefa para gerar uma biometria na Único e repassar a \*external ID\* para Luriam validar o resultado e a política de fraude. Este teste é necessário para validar se a equipe pode avançar para uma subida de 20% em produção, utilizando o recurso \*Trust Web Trust Pay Data Prev\* ([00:12:06](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.5cj7891cw73b)). Luiz Morais confirmou que a validação será feita em produção ([00:13:46](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.pxqlr3nwx0dc)).
  - **Recomendações para Captura de Documentos de Renda e Residência**: Guilherme Malinski compartilhou \*insights\* de uma reunião com a Certa, indicando que a captura de fotos em tempo real é recomendada apenas para documentoscopia, não para comprovantes de renda e residência. Para renda e residência, eles desaconselham a captura em tempo real, sugerindo apenas o anexo de arquivos, o que está alinhado com o que a equipe definiu após conversar com a área de risco ([00:13:46](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.pxqlr3nwx0dc)). Eles também foram informados de que o \*microfrontend\* de "aguardando enviado" não realiza validações para documentos não estruturados, sendo apenas uma tela de evento ([00:15:00](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.1o86blgkj97f)).
  - **Restrições de Formato de Arquivo e Preocupações com Metadados**: A Certa recomendou o uso de PDF para comprovantes de renda e residência, em vez de PNG ou fotos da galeria, para permitir a validação de metadados e identificar alterações feitas em editores ([00:16:03](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.n1dgigrl3gjl)). Guilherme Malinski expressou preocupação de que solicitar apenas PDF possa ser arriscado ou inconveniente para usuários que recebem comprovantes impressos ([00:17:14](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.4huhnze3wxcy)). Henrique Luiz Sousa e Guilherme Malinski concordaram que essa restrição pode ser facilmente contornada por fraudadores que convertem arquivos para PDF, e que a solução do fornecedor parece ser mais um validador de edição de texto ([00:20:24](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.phk69h8txozi)).
  - **Desafios e Custos do OCR e Próximos Passos no Desenvolvimento**: Guilherme Malinski solicitou à Certa que investigassem a possibilidade de ocultar os parâmetros do OCR e exibir apenas o tipo de documento, ou desagrupar o recurso do OCR, pois o serviço é caro e a equipe não precisa dele no momento ([00:18:13](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.kk5q8cv7brbp)). Henrique Luiz Sousa sugeriu que, em vez de o fornecedor dizer qual é o documento, eles deveriam apenas validar se o tipo de documento enviado pelo cliente está correto ([00:19:17](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.sq0i3mibn5vw)). Guilherme Malinski informou que a Erika Miwa Takahama refinará as telas para ajustar a experiência de captura, que é o passo esperado para o \*milestone\* do segundo trimestre ([00:21:04](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.w1an5zyzipgw)).
  - **Alinhamento de Prioridades e Estrutura de Componentes**: A equipe discutiu se o trabalho com o segundo fornecedor de documentoscopia deve ser priorizado ou paralelizado com os componentes de renda e residência ([00:24:16](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.w4dveawhk5z3)). Luiz Morais e Henrique Luiz Sousa confirmaram que os incrementos do novo fornecedor não complicarão a migração para o \*monorepo\*, pois são componentes internos de \*backend\* ([00:25:31](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.6ybu0jog9va6)). Guilherme Malinski inicialmente preferia finalizar renda e residência primeiro, pois são a esteira principal a ser atendida. No entanto, Henrique Luiz Sousa sugeriu que a documentoscopia pode gerar valor rapidamente em benefícios, e a paralelização poderia ser considerada, potencialmente com Luiz Morais e Thiago trabalhando em frentes separadas, embora essa abordagem não seja a preferida ([00:26:35](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.2ghjyysuixtb)).
  - **Definição de Sequência de Desenvolvimento e Estrutura do Monorepo**: Guilherme Malinski propôs focar em finalizar o componente de residência, que já está mais avançado, antes de migrar para a documentoscopia adicional e deixar a renda por último. Eles concordaram em alinhar as expectativas de subida com a equipe de \*autoequity\* ([00:29:00](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.gxxzub8foysa)). Erika Miwa Takahama e Luiz Morais confirmaram que os \*steppers\* e o cabeçalho (\*header\*) das telas farão parte do novo padrão do \*monorepo\*, mas esses componentes precisarão ser parametrizáveis para quem ainda não estiver usando o \*monorepo\* ([00:23:11](https://docs.google.com/document/d/1PqoqcFYkO6ShSXugzVN5o0htG-qwrKrer2xENFOVZ3Q/edit?ouid=108913238464406425154#heading=h.6ywfko59y798)).

### Próximas etapas sugeridas

  - \[Luiz Morais\] Medir Latência: Verificar latência no retorno do endpoint. Coletar dados para referência específica.
  - \[Luiz Morais\] Abrir Card: Coletar evidências do problema da tela branca. Abrir card para Serasa ou partes internas.
  - \[Henrique Luiz Sousa\] Criar Card: Abrir card para validação da biometria na Único. Avaliar momento de subida para 20%.
  - \[Luiz Morais\] Validar Biometria: Enviar External ID para Lúrian validar resultados na política. Confirmar driver de biometria pronto.
  - \[Luiz Morais\] Atualizar Testes: Revisar todos os fluxos para atualizar testes de regressão.
  - \[Henrique Luiz Sousa\] Corrigir Staging: Ajustar ambiente de staging para deixar os fluxos funcionando corretamente.
  - \[Luiz Morais\] Encontrar Testador: Localizar pessoa de Auto-Equity para realizar teste de exibição do ícone.
  - \[Guilherme Malinski\] Detalhar Descobertas: Documentar novas descobertas sobre telas e regras de validação.
  - \[Erika Miwa Takahama\] Refinar Telas: Ajustar telas de captura para oportunidades de melhoria.
  - \[Guilherme Malinski\] Revisar Comprovantes: Revisar telas de residência com Érico e discutir a jornada de renda.
  - \[Guilherme Malinski\] Alinhar Documentoscopia: Alinhar com Malu de consignado e Vitinho sobre a documentoscopia adicional.
  - \[Guilherme Malinski\] Informar Expectativas: Reportar resposta da Tati sobre as expectativas de subida dos componentes.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0h8kRpP9_L03T97x3DuRDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 8 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Erika Miwa Takahama:** Bom dia.  
**Luiz Morais:** Bom dia, Lívia.  
**Erika Miwa Takahama:** Tudo bom?  
**Luiz Morais:** Lívia, onde é que tá?  
**Erika Miwa Takahama:** Oi.  
**Luiz Morais:** Alguém no chat chamado Lívia. Chamei você de livre, desculpe.  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** Bom  
**Erika Miwa Takahama:** Bom dia. Eh,  
**Luiz Morais:** dia.  
**Erika Miwa Takahama:** então, eu tá tô lendo a sua agora sua resposta, mas eh a gente conseguiria alterar alguma coisa nessa tela?  
**Luiz Morais:** a gente tem um um load da gente e aí eu vou verificar se é isso que não tá chamando, porque tem uma parte que a gente não consegue alterar, é a parte onde o a gente envia eh os documentos para eles processarem, eles nos devolvem alguma coisa e aí depois joga paraa nossa tela onde a gente envia para um end point nosso.  
**Erika Miwa Takahama:** Так.  
**Luiz Morais:** E aí durante o retorno do da resposta desse end point, conforme a latência do end point, pode aparecer o momento de tela branca também.  
**Erika Miwa Takahama:** Entendi.  
**Luiz Morais:** Eu vou medir aqui.  
**Erika Miwa Takahama:** Eu acho, eh, eu acho que é a mesma coisa que tá acontecendo no início do fluxo,  
**Luiz Morais:** Hum.  
**Erika Miwa Takahama:** que era que tava tendo um loading branco também.  
   
 

### 00:01:59

   
**Erika Miwa Takahama:** Eh, e aí, se não me engano, teve o Gabriel que entrou em contato também com a Serasa e pediu para eles adicionarem o loading, se não me engano. Eh,  
**Luiz Morais:** Isso tinha nesse ponto aí.  
**Erika Miwa Takahama:** acho que é esse mesmo problema, então, né?  
**Luiz Morais:** Isso tinha um tinha nesse ponto aí também. Agora o nosso eles não vão conseguir.  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** Inclusive é um end point nosso que a gente viu o arquivo, ele tem depender do da concorrência pode ter uma latência grande porque a gente envia o onde a gente envia arquivos para ele. A essa parte teria ser com a gente. Eu vou verificar direitinho aqui, ver mais ou menos quanto tem fazer um teste aqui,  
**Erika Miwa Takahama:** É, eu ia,  
**Luiz Morais:** passar alguma referência mais específica para você, viu?  
**Erika Miwa Takahama:** entendi. Eu ia falar que talvez faça sentido mandar exatamente pro Henrique e para componentes, porque aí talvez já a tratativa vai ser a mesma coisa daquele que tá acontecendo no início do fluxo, né?  
**Luiz Morais:** Boa. Eu vou coletar mais evidências. Eu já abro um card aí, já mando pro pessoal lá e posto naquele canal  
**Erika Miwa Takahama:** Tá beleza?  
   
 

### 00:03:00

   
**Luiz Morais:** da  
**Erika Miwa Takahama:** Que acho que talvez seja a mesma coisa que vai ter que resolver, pedir para Serasa. É sera, né? Esse daí é ser, né?  
**Luiz Morais:** é isso daí deve ser cadastrado.  
**Erika Miwa Takahama:** É pedir pra Serado adicionar um loading ali, alguma  
**Luiz Morais:** Uhum.  
**Erika Miwa Takahama:** coisa.  
**Luiz Morais:** Eu tenho um momento de tela branca, Henrique. Depois que a gente eh seleciona os arquivos e clica em enviar, fica um momento de tela branca também. Normalmente é imperceptível, mas quando tem uma latência nos end points, aí fica pode aumentar 2, 3 segundos ou mais. E aí eu vou mapear aqui e colocar no card aí quanto é nosso, quanto a do Cerasa ou talvez em dois caves para ver se vale a pena falar com cer para poder essa parte e na parte nossa também colocar o loadzinho.  
**Henrique Luiz Sousa:** Tá. Eh, quando que vocês pegaram isso?  
**Luiz Morais:** Fazendo testes mesmo em documentoscopia de ontem para  
**Henrique Luiz Sousa:** De ontem,  
**Luiz Morais:** hoje.  
**Henrique Luiz Sousa:** tá? Que ontem eles entregaram uma atualização da SDCAR, né? A gente subiu para 2.05 e aí mudou um pouquinho ali o momento  
   
 

### 00:03:55

   
**Luiz Morais:** Uhum.  
**Henrique Luiz Sousa:** do load e tudo mais, mas acho que vale sim.  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** Eh, abrir um card pra gente  
**Erika Miwa Takahama:** Eles eles arrumaram o loading do início,  
**Henrique Luiz Sousa:** olhar.  
**Erika Miwa Takahama:** que eu lembro que tá a tava eu entrei numa dele de componentes e a gente tava falando alguma coisa sobre isso.  
**Henrique Luiz Sousa:** Uhum. É, na entrega de ontem, eles eh quando a gente quando ia inicializar a STK deles, eles colocavam aquele loadinzinho azul, né? Então eles tiraram aquele naquela tela inicial e eles permitem agora que o usuário vá até a escolha do arquivo, né? a a opção que ele quer e o loading entra depois,  
**Erika Miwa Takahama:** Ah, entendi.  
**Henrique Luiz Sousa:** entendeu? Aí, eh, a gente inclusive fez fez vários testes e percebeu que melhorou bastante, assim, o loading quase nem aparece mais pela pelo momento que pela pela pelas alterações que eles fizeram.  
**Erika Miwa Takahama:** Entendi. Mas aí, ã, a tela de load em si ainda permanece aquela  
**Henrique Luiz Sousa:** A a tela de loading é aquela,  
**Erika Miwa Takahama:** do  
**Henrique Luiz Sousa:** porém ela entra agora depois que já selecionou os arquivos,  
   
 

### 00:05:04

   
**Erika Miwa Takahama:** momento.  
**Henrique Luiz Sousa:** né, ou que tirou a ou no momento que vai antes de tirar a foto ali do da do  
**Erika Miwa Takahama:** Entendi.  
**Henrique Luiz Sousa:** documento,  
**Erika Miwa Takahama:** É,  
**Henrique Luiz Sousa:** né, mas ela não aparece no início.  
**Erika Miwa Takahama:** tava com receio da tava com receio da pessoa talvez clicar,  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** selecionar e e enviar e ficar branco alguma coisa assim de novo. E aí pensar que deu erro,  
**Henrique Luiz Sousa:** é. Não, não. Quando se eles,  
**Erika Miwa Takahama:** né?  
**Henrique Luiz Sousa:** se ele conseguiu enviar é porque já tá tudo pronto, tudo certo.  
**Erika Miwa Takahama:** Beleza. Já tá em staging só a experiência produção. Ah,  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** eu vou test tentar  
**Henrique Luiz Sousa:** nós subimos ontem, acho que ontem à tarde.  
**Erika Miwa Takahama:** testar  
**Henrique Luiz Sousa:** Por isso que eu perguntei até quando que foi que pegou esse que pegou esses testes, esse esse caso aí.  
**Erika Miwa Takahama:** que eu testei agora em staging,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** então talvez eu já tava na experiência nova,  
   
 

### 00:05:47

   
**Henrique Luiz Sousa:** Uhum. Hum.  
**Erika Miwa Takahama:** talvez.  
**Henrique Luiz Sousa:** Hum. Deixa eu dar uma olhada como é que tá em stage.  
**Luiz Morais:** Mas eu  
**Henrique Luiz Sousa:** Pera aí.  
**Luiz Morais:** vou  
**Henrique Luiz Sousa:** Talvez eu não tenha. Deixa eu ver aqui. Calma aí, gente.  
**Luiz Morais:** vou até testar de novo para ver se se foi antes,  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** mas eu não sei se estamos falando da mesma coisa. A parte do tela branca que eu tô falando é mais no finzinho, já quando tá retornando pra gente.  
**Henrique Luiz Sousa:** tá bom. Pera aí. Ah, stagion  
**Luiz Morais:** Você  
**Henrique Luiz Sousa:** é já. Ahã. Ah, tá. Depende do fluxo que você tá testando. Se você tiver testando no de alto, tá na na versão na na antiga. Se você tiver testando de consignado, tá na versão nova da  
**Erika Miwa Takahama:** Pior que eu não sei porque eu quem me mandou o link foi o  
**Henrique Luiz Sousa:** STK.  
**Erika Miwa Takahama:** Luiz.  
**Luiz Morais:** testa essas esses fluxos por onde? Pelo pelo MDO, é pelo backofice, né?  
   
 

### 00:07:06

   
**Henrique Luiz Sousa:** Hã?  
**Luiz Morais:** Testa esses fluxos aí pelo backofice.  
**Henrique Luiz Sousa:** Não.  
**Erika Miwa Takahama:** Ah.  
**Henrique Luiz Sousa:** Eh, de documentoscopia é o processo que você faz para gerar mesmo.  
**Luiz Morais:** Ah, ah, o flow.  
**Henrique Luiz Sousa:** É que é que quando é é é o que você passou para pra Érica  
**Luiz Morais:** Entendi. Não fou você  
**Henrique Luiz Sousa:** de staging,  
**Luiz Morais:** seleciona.  
**Henrique Luiz Sousa:** qual você lembra qual que foi o flow ou product, né? É verdade. Se foi auto refi ou auto equity, tava na na SDK antiga.  
**Luiz Morais:** Producto foi crust,  
**Henrique Luiz Sousa:** Foi.  
**Luiz Morais:** então pode ter ido até para outro fluxo.  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** Vou ver de novo esses todos para ver para atualizar esse teste  
**Henrique Luiz Sousa:** tá, mas eu vou já ajustar também para para esteem ficar tudo  
**Luiz Morais:** aí.  
**Henrique Luiz Sousa:** certinho.  
**Luiz Morais:** O flow foi aquele trust pay,  
**Henrique Luiz Sousa:** Mas então você tá falando de  
**Luiz Morais:** então diferente não gestão de  
**Henrique Luiz Sousa:** biometria.  
**Luiz Morais:** documentos.  
**Erika Miwa Takahama:** Microscopia.  
**Henrique Luiz Sousa:** É, em stage não tem esse flow. Em staging a gente tem é só  
   
 

### 00:08:16

   
**Luiz Morais:** Hum.  
**Henrique Luiz Sousa:** product, né? Em staging. Aí a gente tem benefícios e a gente tem o producte.  
**Luiz Morais:** Ai,  
**Henrique Luiz Sousa:** Cadê?  
**Luiz Morais:** então mudou. É porque na naquela época que tava testando os fluxos diferentes, foi criado isso daí. Mas beleza, eu vou testar esses outros fluxos aí para ver  
**Henrique Luiz Sousa:** Uhum. Boa. Bom, de qualquer forma, eu desliguei tudo que tinha da BRFO lá. Hum.  
**Luiz Morais:** pode para  
**Henrique Luiz Sousa:** Vamos lá.  
**Luiz Morais:** esquerda pra direita. O Thaago já colocou lá no canal, falou que não ia poder entrar. Esse do Akira eu vou pegar agora que eu tava com uma pilha de tips, na verdade eu tô vendo ele agora. Git falar alguma coisa. R mudou aqui ou ainda tá utilizado  
**Guilherme Malinski:** É, eu mandei o joinha para baixo. Tá bloqueado ainda,  
**Luiz Morais:** bloqueado,  
**Guilherme Malinski:** hein?  
**Luiz Morais:** né? Ahã.  
**Henrique Luiz Sousa:** Ah.  
**Luiz Morais:** Ontem eu terminei esse do Microservice, atualizar chamada de documento injection com o novo campo lap ID no Micros do Kit. Ah, ontem tava com conflito de Mé, eu resolvi pedi para Aurélio a revisada de novo.  
   
 

### 00:10:17

   
**Luiz Morais:** Finalizei isso daqui. Depois fiz esse card de adicionar o novo CAF Callback URL em no fluxo de CAF. Não deu para finalizar ele completo. Eh, pelas conversas que a gente tinha falado sobre esse essa tesca de parametrizar o ícone, a gente tinha feito ela separada, só o ícone. Eh, e depois na daily de ontem a gente conversou sobre a atualização da mensagem que só tava auto equity utilizando, então podia atualizar. Eu puxei isso, criei um card, já finalizei também. Tá lá com no PR com o com o exemplo da mensagem nova aqui. Mensagem nova aqui jeito que protótipo. Esse finalizei ontem também. Esse de parametrizar o ícone eu também eh finalizei ele ontem. Ele está em code review, já está eh inclusive até aprovado. Se eu não passei ainda para dono porque Gabriel sugeriu pedir para alguém de autoep fazer o teste stage ã chamando pel e eh controlando a exibição do I. Vou procurar alguém de auto para tentar pedir para fazer esse teste aí. Eh, depois eu fiz outro card de importar a estrutura do Open Cloud para o cloud Code. Ontem eu recebi o acesso ao Cloud Code. Gastei um tempo instalando ele e preparando aqui ambiente.  
   
 

### 00:12:06

   
**Luiz Morais:** Tá funcionando tudo no Calai, no desktop, o cork, eh, todos os acessos, OK? a gente tinha umas configurações, uns umas rules, eh, uns agentes, suba agentes e skills. E esse card é para importar isso daí, já fez a importação, estou de review. Ah, isso foi o feito ontem, como eu falei, agora eu estou eh vendo esse esse card aqui que está o bloco de doakira para ver possíveis atualizações e ver se tem pendência nele ainda. A minha parte foi isso. Não tem pós  
**Henrique Luiz Sousa:** Eu tenho um pós dele. O pessoal de fraude comentou que o driver eh de biometria ficou pronto para e pediram pra gente gerar uma fazer uma biometria na Único e repassar ali pro Luriam para validar se o resultado tá tá tudo certo na política e validar se a gente já pode ir para 10%. Então eu vou abrir um card e aí eu ia te pedir para pegar isso já agora de manhã. Ô Luiz, já envia pro Lúrian esse a external ID dele, né, e pede para ele validar na política como que tá, como foram os resultados e aí a gente avalia o momento de subida para  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** 20%.  
**Luiz Morais:** Isso daí é só confirmando a introdução,  
   
 

### 00:13:46

   
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** Em produção, tá? Aí a gente tem uma uma das feature  
**Luiz Morais:** Boa  
**Henrique Luiz Sousa:** features lá que tão ativas que é o Trust Web Trust Pay Data Prev, né?  
**Luiz Morais:** data.  
**Henrique Luiz Sousa:** É aí nela é só gerar nela que já vai passar pela único. Vou até colar aqui para você só  
**Luiz Morais:** Oh.  
**Henrique Luiz Sousa:** para Beleza. Parte aí, você pode falar, Gui.  
**Guilherme Malinski:** Boa. Tive a reunião ontem lá, né, com com a tropa da certa e acho que só para alinhar aqui, tá, algumas coisas para dar um pouco de clareza aqui pra gente também, tá? Durante o produto. Eh, essa experiência de tirar a foto na hora, ela funciona só paraa documentoscopia, tá? Para renda e residência. Eles não recomendam a gente utilizar a captura no tempo real aqui, porque eles dizem que ela não vai ajudar você a tirar, né? Então, p\*\*\*, ele vai ver que você tá enviando uma parada que não é um documento esperado aqui e não vai meio que ajudar o  
**Henrique Luiz Sousa:** Угу.  
**Guilherme Malinski:** usuário aqui a ir se guiando para enviar uma foto correta, tá?  
   
 

### 00:15:00

   
**Guilherme Malinski:** Então, uma das instruções deles é ou se a gente quiser desenvolver a nossa própria captura em real time ou a gente só seguir pelo anexo do arquivo mesmo. E aí conversando ali com a Érica aí também, depois eu define com time de risco, pra gente faz sentido mesmo. É mais um anexo ali, acho que tanto faz, não precisa tirar a foto na hora, sabe? É muito difícil te ver uma experiência que você tira falta na hora de um comprovante de residência que é muito  
**Henrique Luiz Sousa:** Угу.  
**Guilherme Malinski:** grande. Enfim, outro ponto, esse microfront aqui em  
**Erika Miwa Takahama:** em cima. E é, na verdade,  
**Guilherme Malinski:** cima,  
**Erika Miwa Takahama:** você quer mostrar com as nossas telas ou SDK adaptado.  
**Guilherme Malinski:** lembra que você tinha lá a opção um e a opção dois aqui,  
**Erika Miwa Takahama:** É esse aí embaixo.  
**Guilherme Malinski:** ó.  
**Erika Miwa Takahama:** É o SDK.  
**Guilherme Malinski:** Boa.  
**Erika Miwa Takahama:** Isso.  
**Guilherme Malinski:** Aí eh, outro ponto, essa esse microfrontend aqui do aguardando enviado e o não enviado, eles falaram que teoricamente para documento não estruturado, ele também não faz nenhuma validação aqui, sabe? É só uma tela.  
   
 

### 00:16:03

   
**Guilherme Malinski:** Eles falaram, é uma tela que dá os eventos ali, se deu certo ou no fim do dia sempre vai dar certo, eu acho, pra gente. Só se tiver um problema do nosso lado que daí vai dar algum alerta de erro. Mas aqui para eles, eles não validam nada, não, não, não faz nada com essa tela, tá? Então, em resumo, eles falaram que pra gente eu criar a nossa para poder fazer essa ingestão e depois acionar a PI para enviar o documento, tá? Então, a estratégia que a gente tava pensando em seguir  
**Erika Miwa Takahama:** O nosso tá lá em cima. Ah, é,  
**Guilherme Malinski:** cima isso aqui.  
**Erika Miwa Takahama:** é que eu tô dando uma alterada. Sobe mais um pouco. Isso.  
**Guilherme Malinski:** Ah, boa, boa. E aí a nossa ideia aqui é a gente mesmo fazer a nossa tela de captura do pado. Outro ponto, eles não recomendam que seja um PNG. uma foto tirada, uma foto da galeria, eles recomendam que seja PDF, tanto da renda quanto da residência. E aí, por quê? Meio que eles são uma empresa que valida se o documento teve alguma alteração por algum editor, que daí eles chamam lá de metadados, né?  
   
 

### 00:17:14

   
**Guilherme Malinski:** Eles vão olhar os metadados e vão ver se teve alteração lá por algum, sei lá, Pixart, né? Ou love PDF para ver se você juntou tudo num arquivo só. Enfim. Eles meio que validam tudo isso ali durante esse processo de validação e eles trazem um score lá para ver se teve muita alteração e pode ser ou não uma fraude. E aí, tipo, o que que eles falaram? p\*\*\*, se o cara manda uma foto, ele pode estar imprimindo um comprovante de residência, mandando a foto, a gente vai validar, não vai achar nenhum metadado e vai mandar embora, vai aprovar. Então, querendo ou não, pode ser que tenha um risco ainda, sabe? Só que eu acho muito ruim pedir só o PDF ainda, entendeu? Por mais que em alguns casos seja o principal, aqui em casa ainda chega a conta de residência. Tava até fazendo um depara com a Érica. A Érica falou que lá é só digital, né? Aqui em casa a galera bate lá na minha porta, joga no correio, depois eu pego lá e pago, sabe? Conta de água, luz, tudo é assim.  
   
 

### 00:18:13

   
**Guilherme Malinski:** Então é o que eu eu mando normalmente esse, sabe? Agora, se outra pessoa tem acesso ao PDF, aí ela consegue enviar também. Mas acho que é mais para trazer aqui a visão do que eu peguei um pouco com eles. Eu também fiz a provocação lá, tá, sobre eles que não fazia sentido. Meio que eu falei quase assim, né? Mas não foi muito assim, foi educado, mas falei: "Pô, não faz sentido a gente ter um produto desse se eu não consigo saber qual que é o documento que tá sendo validado por vocês para vocês me darem o tipo dele, né?" E meio que eles falaram que isso já veio, já nasceu com o OCR, né? Então é um produto, não é um produto, né, mas ele é uma característica do OCR. E aí o que que eu pedi para eles verem lá é se, tipo, na integração do OCR eles conseguem esconder os parâmetros do OCR e mostrar só o do tipo pra gente quando a gente aciona essa API do OCR ou fazer alguma desagrupar essa feature para ser uma feature única do produto principal e aí o analista técnico deles lá vai dar uma olhada com o time depois para ver se dá para fazer e atender a gente, porque o OCR tá caro mesmo.  
   
 

### 00:19:17

   
**Guilherme Malinski:** A a Adriele tava na agenda comigo e a gente não precisa do CR nesse momento, sabe? Acho que o CR ele é uma feature que a gente quer, mas não precisa ser agora para ser feita ali porque tá muito caro do time do do pessoal da certa. Acho que é isso. Fale aí.  
**Henrique Luiz Sousa:** É só eh dois comentários, né? Eh, um deles é tipo, eles não precisam falar pra gente o tipo que é, mas eles precisam falar se o tipo que a gente falou se é ou não, entendeu? Talvez isso possa simplificar do lado deles ali. Não sei se você ainda tem um canal para eh abordar isso com eles, mas ao invés deles falarem pra gente que documento que é, a gente só quer que eles validem se a gente passou, se a gente fala, tô mandando um comprovante de endereço. Eles precisam falar pra gente se é ou não esse documento, entendeu? Então, seria eh seria mais eles confirmarem ao invés deles falarem para nós. Acho que isso já ajudaria muito para paraa gente.  
**Guilherme Malinski:** Так.  
**Henrique Luiz Sousa:** Eh, e o outro ponto, eh, eu concordo com você sobre a o que você falou lá do PNG e só mandar o PDF, porque se for um fraudador, o que que ele vai fazer?  
   
 

### 00:20:24

   
**Henrique Luiz Sousa:** Ele vai tirar a foto e vai converter em PNG, em vai converter para PDF e vai mandar. Então, não protege nada a gente bloquear isso,  
**Guilherme Malinski:** Já era.  
**Luiz Morais:** Ela imprime e digitaliza de  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** Isso. Aham. Exatamente. Isso. É isso aí. Aí vai,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** novo.  
**Guilherme Malinski:** provavelmente vai aparecer lá o metador de que ele digitalizou, sei lá, o scan, tem uns aplicativos aí, né,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** que você usa e aí o cara vai ver,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** pô, mas daí só digitalizou, tá de boa.  
**Henrique Luiz Sousa:** É.  
**Guilherme Malinski:** É mais isso que eles olham.  
**Luiz Morais:** Aí perde todo o metadado de  
**Henrique Luiz Sousa:** É. Pois é.  
**Guilherme Malinski:** É bem  
**Henrique Luiz Sousa:** E você pode,  
**Luiz Morais:** edição.  
**Henrique Luiz Sousa:** você consegue até no computador mandar imprimir a a imprimir uma foto e falar salvar  
**Guilherme Malinski:** isso,  
**Henrique Luiz Sousa:** como PDF, né? Então não resolve.  
**Guilherme Malinski:** já era.  
   
 

### 00:21:04

   
**Luiz Morais:** Facimo.  
**Guilherme Malinski:** Então, meio que eu eu falei pra Adriele, eu falei: "Meu,  
**Henrique Luiz Sousa:** É.  
**Guilherme Malinski:** eu não sei se é uma solução de risco muito boa, sabe? Eu falei para ela que tem tem acho que a galera vendeu muito bem assim a solução, mas no geral ela é um validador de edição de texto só,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** sabe?  
**Henrique Luiz Sousa:** É.  
**Guilherme Malinski:** Então eu falei para ela, ela se a gente quer confiar, legal, vamos embora. Mas falei para ela que é não é assim também, não é mil maravilhas assim.  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** Mas enfim, aí só pra gente alinhar os próximos passos, eu falei com a Érica ontem rapidinho à noite, ela vai dar uma refinada aqui nas telas para ver se tem mais alguma oportunidade de ajuste, alguma coisa. E aí, nesse momento, a gente pode avançar nelas aqui para construir as telas depois que tiverem quanto bonitinho,  
**Luiz Morais:** Да.  
**Guilherme Malinski:** pra gente pelo menos conseguir fazer a captura aqui e depois acionar o end point de validação deles lá, sem problema, sabe? Porque, p\*\*\*, vamos imaginar, né? No pior dos casos, se a galera não gostar muito da validação que tá sendo feita, se a gente não quiser, a ingestão, que a captura do documento já vai est pronta.  
   
 

### 00:22:10

   
**Guilherme Malinski:** E é o que é esperado por Autoec, tá? desse segundo milostom que a gente vai entregar em Q2, eles nem esperavam a validação automática. A gente deu vários passos pra frente, sabe? É muito bom os passos pra frente, mas a gente ainda tem de autoec, sabe? Porque é realmente uma estrutura muito complicada de se resolver, né? Residência varia, né? De de estado para estado é diferente os modelos, os tipos, né? Formalização já tem os seus segredinhos ali para ir descobrindo se é uma fraude ou não, né? na análise manual e aí transformar isso para algum software acho que demora um pouquinho mesmo para ser tão tão rico, né, quanto uma análise manual, mas enfim, tipo, meio que não é nada jogado fora, tá? Então depois eu tô revisando aqui com Érico de resistência, depois eu vou falar ali com ela um pouquinho do de renda que ele vai ter duas experiências, tá? Uma paraa renda que é de CLT, que daí ele pode mandar lá o esqueci os nomes dos negócios, mas acho que é o Olerite, ele manda alguma outra coisa lá dele também. e a renda variável, né?  
   
 

### 00:23:11

   
**Guilherme Malinski:** Se ele tem algum aluguel, se ele é autônomo, se ele é Uber, mandar o extrato da Uber, essas coisas, né? Então tem um pouquinho de diferença na descrição ali das jornadas, né? Fala aí, Luiz.  
**Luiz Morais:** Esse step indicator que tem no finalzinho aí e no começo, ele vai ser baseado as etapas de documentos do nossa ou da BU.  
**Erika Miwa Takahama:** Eh, é da BU. Eh, é que é como a gente tá pensando muito no na nova estrutura, né, nova esteira de autoequity, tá usando esses steppers. Eh, mas isso vai ser um padrão, né, que esse componente já vai nascer no monorp e no monorp já vai ter esses steps meio que programados para que o cada componente tenha certinho.  
**Henrique Luiz Sousa:** Nós vamos desenvolver o que fica abaixo do stepper,  
**Luiz Morais:** Nossa,  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** esse cabeçalho ele vai para eles,  
**Erika Miwa Takahama:** Exato.  
**Luiz Morais:** né? Porque hoje ainda tem esse cabeçalho rodapé com a  
**Henrique Luiz Sousa:** É  
**Luiz Morais:** gente.  
**Erika Miwa Takahama:** É, é que eu acho que o o header,  
**Henrique Luiz Sousa:** isso.  
**Erika Miwa Takahama:** né, o cabeçalário, ele já vai também tá padronizado no monorre,  
   
 

### 00:24:16

   
**Luiz Morais:** Vai ficar  
**Erika Miwa Takahama:** então vai ficar tudo padrãozinho.  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** legal.  
**Henrique Luiz Sousa:** é, mas vale a gente pensar em quem não está no monorreappo ainda, né? Como que eles utilizam. E aí tem que ter um header opcional ali para  
**Erika Miwa Takahama:** É, até esse stepper,  
**Henrique Luiz Sousa:** eles.  
**Erika Miwa Takahama:** por exemplo, e falei pra galera que tem que ser parametrizado, sen não tem como ser padrão padrão para todo mundo. M.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Depois eu detalhe um pouco mais, tá? Daí lá no eco das telas sobre esses essas novas descobertas também e aí fica claro aqui pra gente,  
**Henrique Luiz Sousa:** Tá.  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** tinha um um ponto que eu queria falar também sobre eh o que que a gente prioriza, né, com relação à documentoscopia e e esses componentes aí eu não sei se você já tem ideia, Gui, da expectativa de utilizar os componentes pelo pelo pessoal lá da esteira, né? Mas a documentoscopia ela vai trazer um bom ganho também do lado de benefícios, né? Então, acho que vale a gente pensar um pouquinho aí se a gente traz a a o segundo fornecedor de documentoscopia primeiro, se a gente tenta paralelizar, né, ou ou como que a gente lida com  
   
 

### 00:25:31

   
**Guilherme Malinski:** Tá. Pera aí,  
**Henrique Luiz Sousa:** eles.  
**Guilherme Malinski:** deixa eu anotar aqui.  
**Erika Miwa Takahama:** Eh, posso fazer uma dúvida? Acho que eu já perguntei isso antes uma vez, mas não lembro a resposta. Eh,  
**Henrique Luiz Sousa:** Uhum.  
**Erika Miwa Takahama:** a gente também tem a outra iniciativa que tem que migrar os nossos componentes pro monorp, né? Eh, a gente ficar fazendo esses incrementos de novo fornecedor, nova coisa, deixa mais complexo a gente transitar pro mono ou indiferente? é diferente,  
**Luiz Morais:** Não deixa não,  
**Erika Miwa Takahama:** tá?  
**Luiz Morais:** porque o esses fornecedores são componentes internos que vão ficar dentro do do  
**Erika Miwa Takahama:** Feu.  
**Luiz Morais:** componente  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** principal.  
**Henrique Luiz Sousa:** eles a eles acabam tendo a a integração grande no nosso back end, mas pro fronte fica bem transparente. A gente vai incluir nele a SDK nova, né? Mas não impactaria na migração pro pro monorrepo não.  
**Guilherme Malinski:** Yeah. Tá, eu vou alinhar com a Malu de consignado e com o Vitinho sobre a documentoscopia adicional, tá?  
   
 

### 00:26:35

   
**Guilherme Malinski:** Porque eu puxaria ela só depois que renda e residência tivesse no jeito, porque acho que é a esteira principal que a gente tem que atender, sabe? Documentoscopia ainda tem uma feature já pronta, né? O novo ele ainda não tem renda de residência. Então, quanto antes a gente termina esses aqui, mais a nossa parte vai liberando com eles pra gente ir puxando as outras coisas que a gente quer puxar, sabe?  
**Henrique Luiz Sousa:** Então,  
**Guilherme Malinski:** Não sei se dá para paralelizar também.  
**Henrique Luiz Sousa:** mas é que assim,  
**Guilherme Malinski:** Aí é um ponto,  
**Henrique Luiz Sousa:** é, mas o ponto é assim,  
**Guilherme Malinski:** né?  
**Henrique Luiz Sousa:** se eles têm a expectativa de subir a V2 no final de maio, a gente consegue trazer a documentoscopia antes, entregar valor rápido em benefícios e eh focar em estar dentro do prazo que eles têm de expectativa. Acho que esse ponto que a gente precisa tentar dar uma balanceada. Se eles falarem, ah, a expectativa é para, sei lá, 30 de abril, né, da V2, aí a gente tá com o prazo apertado, vale a gente a gente analisar, mas a gente tem sempre que balancear, né, o potencial de gerar valor aqui dentro do  
**Erika Miwa Takahama:** Eh, eu lembro que a Tati comentou uma vez que eh acho que tava muito mais na mão, talvez do dos componentes.  
   
 

### 00:27:48

   
**Erika Miwa Takahama:** Eh, assim que a gente fosse soltando os componentes, eles iam incluindo na porcentagem lá de base que vai passar por essa nova esteira, assim. Eu acho que depende muito da gente também de a gente falar, beleza, vamos soltar primeiro componente aqui de residência, aí a gente dá esse prazo para eles, né? Acho que eles não têm uma ordem muito certa.  
**Guilherme Malinski:** Tá.  
**Erika Miwa Takahama:** M.  
**Henrique Luiz Sousa:** Ah, entendi.  
**Guilherme Malinski:** É, eu só fico com medo do quão rápido vai ser talvez documentoscopia, porque a gente vai ter que fazer todas as telas, né?  
**Henrique Luiz Sousa:** É, a tela não é para ser muito demorada, cara.  
**Luiz Morais:** Eh, Ja.  
**Guilherme Malinski:** Ah, então  
**Henrique Luiz Sousa:** Em geral, em geral essa atividade assim de desenhar a experiência não não vai tomar tanto tempo.  
**Guilherme Malinski:** M.  
**Henrique Luiz Sousa:** E a gente tem tem o Luís e tem o Thiago também aqui, né? Na na pior das hipóteses, a gente pode de repente colocar cada um deles em uma frente e eles vão, um vai trabalhando no nos comprovantes e o outro vai trabalhando na segunda solução de  
**Guilherme Malinski:** Eu  
**Henrique Luiz Sousa:** documentoscopia. Digo na pior das hipóteses, porque eu não gosto muito de dividir assim, colocar um uma pessoa em cada iniciativa.  
   
 

### 00:29:00

   
**Henrique Luiz Sousa:** Eu gosto mais de ter como time ali a galera, a gente trabalhando junto, né? Mas pela pela pelos potenciais de valor que a gente vai entregar, talvez faça sentido a gente pensar em  
**Guilherme Malinski:** também não gosto.  
**Henrique Luiz Sousa:** paralelizar.  
**Guilherme Malinski:** Talvez o que dá para fazer aqui é porque eu tô com, eu não sei como que vocês enxergam, né? Mas eu não sei se é quebra descopo, né? A gente já começou a falar muito de residência aqui, pelo menos da residência. E aí eu troco residência, deixo todo o conhecimento agora e começo a documentoscopia, sabe?  
**Henrique Luiz Sousa:** Mhm.  
**Guilherme Malinski:** Então eu primeiro tentaria terminar a residência aqui, que já tá bem fresco aqui, como que a gente vai fazer? Já tá com as telas criadas aqui, né? A Érica tá refinando. Depois da residência, a gente puxa então a documentoscopia adicional e deixa a renda por último,  
**Henrique Luiz Sousa:** Mhm.  
**Guilherme Malinski:** porque a renda vai ser meio vai ser difícil,  
**Luiz Morais:** Não.  
**Guilherme Malinski:** né? Mas ela tem os seus diferenciais ali, né? Que que você acha, Henrique?  
**Henrique Luiz Sousa:** Hum. Pode ser um caminho. Acho que que vale sim a gente pensar. Eh, mas de novo assim, eh, acho que vale a gente alinhar expectativas com auto de subida das coisas, né?  
**Guilherme Malinski:** Tá,  
**Henrique Luiz Sousa:** Eh,  
**Guilherme Malinski:** eu perguntei aqui pra Tati esperando lá me responder.  
**Henrique Luiz Sousa:** boa,  
**Guilherme Malinski:** Aí eu mando lá também.  
**Henrique Luiz Sousa:** boa,  
**Guilherme Malinski:** Não fechou.  
**Henrique Luiz Sousa:** boa. É isso aí. Beleza, fechamos então, pessoal.  
   
 

### A transcrição foi encerrada após 00:30:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr