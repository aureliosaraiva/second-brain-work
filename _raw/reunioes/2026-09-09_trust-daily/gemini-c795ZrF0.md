# **ð Observações**  

 set. 9, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA5MDlUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?usp=drive_web&tab=t.1j75bdaa73nj) 

  
  

### **Resumo**

Revisão de código discutida com avaliação de ferramentas e otimização de processos técnicos.  
  
**Qualidade em Pull Requests**  
Complexidade excessiva em Pull Requests debatida com foco na simplicidade.  
  
**Avaliação da Ferramenta Astra**  
Desempenho da ferramenta Astra validado com arquitetura monorepo eficiente.  
  
**Redução de Custos técnicos**  
Custos do GitHub Actions reduzidos através de testes locais.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Tratamento de drops da Unico** O mapeamento do tratamento de drops da Unico como resultado pendente foi apresentado, dependendo de validação com o Gui para definir se virá zona cinzenta.
  - **Estratégia de branches locais para PRs** A prática de manter branches prontas localmente antes de enviar para PR foi avaliada para mitigar custos do GitHub Actions, exigindo uma discussão coletiva para padronização.

  

## **Alinhada**

  - **Reutilização de chamadas em optimistic lock** A equipe adotou a reutilização da chamada ao fornecedor em erros de optimistic lock na análise para evitar chamadas redundantes.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Verificar PR: Verificar o pull request do bot após a análise inicial.
  - \[Luiz Morais\] Verificar endpoint: Analisar se a consulta da feature flag no endpoint de captura pode ser otimizada ou se requer a criação de um novo endpoint.
  - \[Gustavo Akira Uekita\] Suporte a testes: Auxiliar o time de fraude durante os testes das novas variáveis de documentoscopia.
  - \[Gustavo Akira Uekita\] Consultar Gui: Validar com o Gui o tratamento de drops da Único, decidindo entre retentativa do cliente ou rotulagem como grey zone.
  - \[Gustavo Akira Uekita\] Definir padrão PR: Promover uma discussão com a equipe para definir padrões de Pull Request que otimizem o custo e uso de GitHub Actions.

  
  

### **Detalhes**

  - **Críticas sobre Qualidade e Excesso de Engenharia em Pull Requests**: Gustavo Akira Uekita expressou insatisfação com a complexidade em um Pull Request destinado a uma tarefa simples de configuração de Datadog, observando a adição não planejada de bibliotecas de teste. Luiz Morais e Gustavo Akira Uekita discutiram a tendência de realizar alterações cosméticas ou "engenharia excessiva" em vez de focar no escopo da tarefa ([00:00:39](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.k8pik6deyjna)). Gustavo Akira Uekita mencionou a realização de um upgrade no Junit 4 para 5 em arquivos não relacionados como um exemplo de preciosismo desnecessário, embora Luiz Morais tenha argumentado que o excesso de rigor é preferível à falta de cuidado na revisão de código ([00:02:01](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.3oy7wyfl0rh0)).
  - **Avaliação da Ferramenta Astra**: Luiz Morais e Gustavo Akira Uekita debateram a experiência com a ferramenta Astra, comparando-a com o Fable ([00:03:39](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.49h769imumdp)) ([00:06:23](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.nyyqd0z0f2qr)). Gustavo Akira Uekita confirmou que a ferramenta apresenta bom desempenho, apesar de ainda ser necessário validar aspectos de "troubleshooting" e criatividade, observando que o Astra é preferível ao Fable no contexto atual. Luiz Morais elogiou a eficiência da arquitetura utilizada, incluindo monorepo com front-end e back-end integrados ([00:05:01](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.ek8ho1y040bg)).
  - **Ajustes no Fluxo de Documentoscopia e Benefícios**: Luiz Morais informou que concluiu os ajustes nos testes de benefícios, comparando as telas com a implementação original ([00:06:23](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.nyyqd0z0f2qr)). A discussão abordou a política de "feature flags" para esse fluxo e a integração com a captura de documentos do Serasa, com a conclusão de que, embora o fluxo seja digital e exija atenção, não se espera um grande impacto negativo na produção, sendo necessário monitoramento atento ([00:07:41](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.9stynrtbizkh)).
  - **Volumetria e Monitoramento de Processos**: Luiz Morais e Gustavo Akira Uekita discutiram a necessidade de monitorar o volume de processamento, destacando que, enquanto áreas como a da Netflix possuem volume alto, outras partes do sistema exigem acompanhamento de métricas para evitar falhas silenciosas, especialmente na etapa final de documentoscopia digital ([00:08:53](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.4wfnm7r3a44k)).
  - **Estratégia de Implementação de Feature Flags**: Luiz Morais levantou preocupações sobre como implementar "feature flags" no fluxo do Microfrontend (MFE) sem recorrer a soluções improvisadas (gambiarras), dado que a consulta da flag ocorre no momento da "next capture" ([00:08:53](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.4wfnm7r3a44k)). Gustavo Akira Uekita sugeriu que a decisão sobre qual Microfrontend carregar deve ser feita chamando o Back-end para serviços de Front-end (BFF) antes do fluxo principal, evitando que a lógica de decisão fique apenas no momento de captura ([00:10:01](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.dxv9t97kbf9s)).
  - **Atualização da Política de Documentoscopia**: Gustavo Akira Uekita mencionou que a atualização da política de documentoscopia depende das verificações finais do time de fraude, que aguarda a atualização por parte do time de tecnologia na instância de "drive" ([00:11:59](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.2bjzynvnkfvk)). Assim que essa integração for validada, incluindo as variáveis "provider name" e "provider results", o time planeja liberar a captura de documentos (CAF) em produção durante a análise ([00:13:14](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.btkx4vph8l8g)).
  - **Otimização de Processos via Retry Otimista**: Gustavo Akira Uekita implementou um mecanismo de "retry otimista" para a análise, permitindo o reaproveitamento de chamadas ao fornecedor em casos de erro de "Optimistic Lock". Essa medida visa evitar chamadas redundantes ao fornecedor quando o erro ocorre apenas por questões de concorrência interna, sendo considerada uma prática pertinente para o aumento de processamento (throughput) ([00:13:14](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.btkx4vph8l8g)).
  - **Tratamento de Drops da Unico e Impacto no Custo de Aquisição de Clientes**: Gustavo Akira Uekita abordou a criação de um mapeamento para o status de "desistência" (drop) da Unico, tratando-o como um resultado pendente para evitar o bloqueio desnecessário de trabalhadores (workers) do Simple Queue Service (SQS). Foi discutido o impacto dessa decisão no Custo de Aquisição de Clientes (CAC), reconhecendo-se que, embora aumente custos devido a honorários de consultoria, o tratamento mantém a pessoa cliente na plataforma, sendo aplicável a menos de 1% das checagens ([00:14:50](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.owueigl7v7xp)).
  - **Progresso nas Políticas de Biometria**: Gustavo Akira Uekita confirmou o avanço na implementação das políticas de biometria, com tarefas concluídas e outras em processo de revisão de código, buscando manter a eficiência na execução das demandas ([00:16:14](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.kzoldugo3zr0)).
  - **Redução de Custos com GitHub Actions**: Gustavo Akira Uekita apresentou uma preocupação com o alto custo do uso de GitHub Actions devido ao acúmulo de Pull Requests que disparam pipelines de execução repetidamente. A recomendação é realizar mais testes e integrações localmente antes de enviar o código para o repositório, evitando a execução desnecessária de ações de Integração Contínua e Entrega Contínua (CI/CD) para mudanças que ainda não estão prontas para a análise ([00:17:31](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.qn5phfroaj2u)). Luiz Morais concordou com a abordagem, reforçando a prática de desenvolver localmente e consolidar alterações para otimizar o consumo de recursos ([00:18:59](https://docs.google.com/document/d/16nmJb-yMw1ItOGYBxnOeWVn3ly12aNgxC8Pc795ZrF0/edit?ouid=108913238464406425154#heading=h.7xrgs4ndn5c7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jU7cD_bqNQAgQQys_EUoDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 9, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:39**

  

**Gustavo Akira Uekita:** Pá, bom dia el

**Luiz Morais:** E aí, Ara? Tudo joia?

**Gustavo Akira Uekita:** tranquilo. Cara, eu tava vendo os peres do bot lá em document. Nossa senhora. Teve um PR que tava escrito, tem um PR que eu deixei lá, né, que eu até ia, eu até tava vendo de novo. Tá escrito remover print track trace do data, da configuração do datadog. Aí, gente, né? Cí também, né, pô? Negócio simples, negócio rápido, né? Eu fui ver, ele tá adicionando duas bibliotecas novas em implementação de teste, modificou uma uma configuração de teste, tirou uma parte de integração, colocou Spring Boot teste

**Luiz Morais:** Caraca,

**Gustavo Akira Uekita:** e eh eu olhei assim:

**Luiz Morais:** ser arquiteto agora

**Gustavo Akira Uekita:** "Caraca, bicho, mas não era tirar print track TR Oxe, não era para só tirar o Prit Stark 3. Não,

**Luiz Morais:** no título.

**Gustavo Akira Uekita:** não entendi.

**Luiz Morais:** Á, é igual quando o Claudinho quer ficar usando o browser dele playw sem lhe mostrar.

  
  

### **00:02:01**

  

**Gustavo Akira Uekita:** Confia, confia no processo.

**Luiz Morais:** Aí eu fal, eu falo o browser compartilhado. Deixa só terminar aqui que eu já uso.

**Gustavo Akira Uekita:** Nossa, eu tava e eu ainda tava tava olhei, né? Eu tava olhando todos os PS do bote. Cara, tem umas coisas que você fala assim:"Nossa, gente, eu não sei se o bote que é muito preciosista ou eu que sou meio vagabundo, mas caraca, para quê? Tipo lá no random IVs em AES de 128 BCBC Encryption, né? Eu falei:"Ah, não faz sentido, pá.

**Luiz Morais:** Eh Eh,

**Gustavo Akira Uekita:** Aí você vai ver quantos arquivos ele mudou. 11. Aí você fica tipo, ah, só por causa que é, sabe por quê que ele tava fazendo upgrade do Junit também? J Unit 4x5. Eu tá em uns testes que ele nem mexeu, ele só falou:"Ah, acho legal mexer aqui". Eu falei assim, preciosista, né? Mexe quando for mexer no teste mesmo. Você não vai pegar um arquivo que não tem nada a ver com o que você tá fazendo agora e mexer só porque sim.

  
  

### **00:03:39**

  

**Luiz Morais:** É, cara, uma das os piores defeitos do do Lelema de código hoje em dia é o a cosmética ou engenígenia.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Mas talvez se eles não se eles fosse mais tendencioso pro pro lado inverso, eles pudessem deixar passar muita coisa, né?

**Gustavo Akira Uekita:** Sim, a gente vai fazendo fine tuning.

**Luiz Morais:** É mais seguro o excesso do que a falta. Acho que os os os arquitetos deles

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** estão apostando nisso.

**Gustavo Akira Uekita:** Eh, apesar de que também eu eu olhando aqui eu falei:"Nossa, gente, e para eu analisar esse PR, dá para analisar?

**Luiz Morais:** Agora um desperdício é um desperdício grande, né?

**Gustavo Akira Uekita:** Dá sim.

**Luiz Morais:** Tem um pouquinho muito ruim.

**Gustavo Akira Uekita:** e eu tô quase colocando ali, tipo, ah, hum, verificar. Eu vou verificar depois.

**Luiz Morais:** E o Fab, pô, Fable não,

**Gustavo Akira Uekita:** O Astra.

**Luiz Morais:** tu já usou o Astra P6,

**Gustavo Akira Uekita:** Ah, o Astra é bom, cara.

**Luiz Morais:** rapaz.

**Gustavo Akira Uekita:** O Astra tá bom.

**Luiz Morais:** É bom, velho.

**Gustavo Akira Uekita:** É de Não,

  
  

### **00:05:01**

  

**Luiz Morais:** Eu passei inteiros anos e não gastou nem 50% da franquia, mano.

**Gustavo Akira Uekita:** ele é bom. A a única coisa do Astra para mim é que ele eu ainda não testei ele 100%. Eu ainda tenho que ver como ele se ele se dá bem em trouble shooting, que até agora desenvolvimento,

**Luiz Morais:** É, tem desenvolvimento de fronte,

**Gustavo Akira Uekita:** criação até tá muito bom.

**Luiz Morais:** cara. Monorre. criou um um um monorp aí já com front, ele já faz o front back junto, bancudo migration, cara.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** É muito bom aí a fica com mono e com migration, cara, porque ele tem acesso full ao código.

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** Eu tinha até uma um projetinho, era a Poting separada e a Migration e

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** o front re tin outro rep. Eu transformei mono com tudo com Node e JavaScript. Nossa, ele fica muito rápido.

**Gustavo Akira Uekita:** Certo,

**Luiz Morais:** Ne.

**Gustavo Akira Uekita:** cara. Pior que fica rápido mesmo. A única coisa para mim que o Astra ainda não me ainda não deu tempo para testar realmente é trouble shooting e parte de criativa, né?

  
  

### **00:06:23**

  

**Gustavo Akira Uekita:** A parte criativa ainda não testei ainda. Se ele é criativo mesmo, se se ele não é muito repetível em algumas partes também. Tô analisando isso, mas no geral é ótimo, cara. É o melhor que eu ainda testei até agora. Tipo, entre ele e o Fable, eu prefiro o Ostro.

**Luiz Morais:** Agora você quer ver qualquer um se atrapalhar?

**Gustavo Akira Uekita:** Qual?

**Luiz Morais:** Jog quebre em multiapple e joga arquitetura exagonal.

**Gustavo Akira Uekita:** Mas aí qualquer um se perde, qualquer um deles se perdeu. Aí eu falei, aí os cara consegue fazer o Não faz milagre.

**Luiz Morais:** Cara, vamos começar já passa 10 minutos de

**Gustavo Akira Uekita:** V.

**Luiz Morais:** né? Eh, já que eu tô aqui, falar logo.

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** Terminei ajuste teste Benefit L for até lá na trad comparando. Tem aquela primeira tela que eles fazem algumas coisas do jeito dele, o resto tá ex igual.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Agora, eh, vê a questão da fiture flag e deixar esteja aí. Tal coisa. Em resumo, foi isso.

  
  

### **00:07:41**

  

**Gustavo Akira Uekita:** Assim.

**Luiz Morais:** Só uma coisa, deu bastante detalhezinhos, mas afinal de contas foi só isso aí.

**Gustavo Akira Uekita:** Uhum. É, teria que ver o processo flow, né? E depois por causa do da CAF, né? que a C tem uma uma captura,

**Luiz Morais:** Você

**Gustavo Akira Uekita:** não deve ter impacto, mas é interessante ver como o processo se se comporta parte e bem, principalmente no final quando ele tá fazendo a parte de documentoscopia digital, mas eu acho que não tem nenhum tipo e

**Luiz Morais:** acha que vai ter diferença? Porque a a política é no muro, né?

**Gustavo Akira Uekita:** eu não,

**Luiz Morais:** Mesma coisa.

**Gustavo Akira Uekita:** eu acho que não tem impacto, cara, mas é um ponto de atenção para quando a gente subir em produção. Eh, é um ponto, é um ponto de atenção. A grande questão é que, tipo assim, não vai ter um impacto grande, pelo menos pela meu vir, a não ser que aconteça de ah os documentos não estarem eh legíveis para documentos copia digital do CERAS, mas eu duvido por causa que isso a gente manda para manager do Serasa e dá certo. Atenção, né?

  
  

### **00:08:53**

  

**Gustavo Akira Uekita:** É uma das coisas que pode dar errado.

**Luiz Morais:** tá me dando energy, né?

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** na caixa.

**Gustavo Akira Uekita:** e a parte de benefício é digital.

**Luiz Morais:** Eu acho que esteja da mocada, mas já tá dando sucesso aqui.

**Gustavo Akira Uekita:** Tá,

**Luiz Morais:** Aí manda para digital. É, não é uma coisa que nunca foi testada a produção,

**Gustavo Akira Uekita:** é um bom ponto para analisar em produção.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** é prestar atenção em produção, não precisa se preocupar tanto agora,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** mas produção é bom você dar uma, ficar de olho nessa última parte aí que ela é meio silenciosa.

**Luiz Morais:** Só uma volumetria pequena aí acompanhar Lia Lí

**Gustavo Akira Uekita:** Uhum. É, vai ter que colocar uma bem pequena para acompanhar de Alidin.

**Luiz Morais:** Netflix. É o volume é grande, né?

**Gustavo Akira Uekita:** Ah, volume é vai é o nosso maior volume disparado assim, tipo disparado mesmo.

**Luiz Morais:** Boa. Eu só tô vendo como faz flag sem fazer gambiarra, cara, porque eles têm BFF, eles têm coisando BFF, mas hoje a nossa a flag ela é puxada quando vem next capture.

  
  

### **00:10:01**

  

**Luiz Morais:** E aí como faz?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Porque para eles bater em next capture eles já têm carregado o MFE. Aí faz outro

**Gustavo Akira Uekita:** Cara, isso daí tem que ser mais do fluxo deles que o nosso. Teria que, por exemplo, pegar diretamente uma flag.

**Luiz Morais:** fluxo dele pedir alguma preg

**Gustavo Akira Uekita:** É, você vai ter que fazer o que que aconteceu.

**Luiz Morais:** lá.

**Gustavo Akira Uekita:** O que acontece lá em benefícios? Você vai ter a parte do step, que ele chama, ele chama a tela do step e depois chama o microfrontend, certo?

**Luiz Morais:** Uhum. Tá ligado?

**Gustavo Akira Uekita:** Você vai ter que você vai ter que chamar o BFF antes disso para decidir

**Luiz Morais:** Já atrás lá.

**Gustavo Akira Uekita:** qual MFEs você vai chamar.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Não tem jeito,

**Luiz Morais:** agora não pode ser o cap,

**Gustavo Akira Uekita:** vai ter que ser no porque é muito difícil

**Luiz Morais:** mas eu acho que ele já já tem carregado.

**Gustavo Akira Uekita:** fazer internamente.

**Luiz Morais:** Eu vou verificar se eles chamam o o end point que consulta a flag é o next capture, que é só depois que apertar em começar.

  
  

### **00:11:01**

  

**Luiz Morais:** Nesse ponto acho que já carregou. Não sei se eu um end point novo aí.

**Gustavo Akira Uekita:** Já,

**Luiz Morais:** Não vou ver qualquer coisa. Cria só um end point bem objetivo. Document injection barra provider aí.

**Gustavo Akira Uekita:** não tem muito que fazer nesse ponto aí. É mais fácil fazer um end point novo ou qualquer coisa você ou qualquer coisa você faz algo

**Luiz Morais:** É. Ou então quando quando ele for criar o,

**Gustavo Akira Uekita:** antes.

**Luiz Morais:** né,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** já passar adicionar um corpo flag e daí a partir

**Gustavo Akira Uekita:** Se

**Luiz Morais:** disso ele carregar o MF. Eu acho que ele cria a criação. Deve ser antes. É analisar aí.

**Gustavo Akira Uekita:** lá a criação do Dói é antes.

**Luiz Morais:** Cuidado com Claudinho, essas coisas aí. O Claudinho faz qualquer

**Gustavo Akira Uekita:** Não, Claudinho faz qualquer gambiarra e e às vezes a gente fica até com medo,

**Luiz Morais:** coisinha. Vamos ontem,

**Gustavo Akira Uekita:** mas assim Угуm.

**Luiz Morais:** rapidinho. Eu sei que você tá me estendendo. Ontem eu tava só indo, eu terminei a documentoscopia aí para reiniciar.

  
  

### **00:11:59**

  

**Luiz Morais:** tava dando trabalho porque ele tava no mesmo caminho de an, ele tava indo para rejeição de proposta e aí eu joguei uma meta, um goal pro Fable e pá e aí o Fez cara, o Feb foi lá, entrou fez assim que eu saí num AWS, pegou as coisas lá, entrou no banco de benéfico de fora, consultou não sei o que lá e daqui a pouco tá na tela de documento.

**Gustavo Akira Uekita:** се

**Luiz Morais:** Meu Deus do céu, o que que é isso? Como foi que você fez isso daí? O bicho também para essas coisas de de fuçar. O bicho é f, né, bicho? Descobrir coisa que a gente não conhece. Ele é bom. Bora lá.

**Gustavo Akira Uekita:** Tô ainda acompanhando as modificações da política de documentoscopia. Tô esperando, na verdade, o time de fraude fazer as últimas verificações, né, que eles estão esperando o time de 10 agora fazer a atualização da parte de do drive, que na verdade o que que acontece? A gente tem o nossa instância criância criada. Não sei se foi atualizada já, mas isso é mais com time de fraude 10 do que com a gente.

  
  

### **00:13:14**

  

**Gustavo Akira Uekita:** Aí depois a gente vai ter que eu vou dar suporte para eles quando eles forem testar essa parte de pegar as variáveis novas que, né, que provider name, provider results. E se der tudo certo a gente consegue liberar a CAF em produção na parte de análise. Sem isso, a gente não tem CAF na parte de análise, só na parte de captura. Beleza, partindo para outra, é o mesmo, é o mesmo cenário que tá escrito na Flex, né, no comentário da Flex. Eh, na parte de bi de quick wins, eu já passei o retry imediato na parte de optimistic retry, ou seja, quando a gente tiver uma na parte de análise,

**Luiz Morais:** Так.

**Gustavo Akira Uekita:** a gente já fez a chamada pro fornecedor, a gente reutiliza essa chamada, ou seja, a gente não vai fazer a chamada de novo caso dê um erro de optimistic lock. Por quê? Porque a gente não precisa fazer uma chamada de novo pro fornecedor só porque deu um optimistic lock que é uma segurança de não ter race condition dentro das nossas operações. Não faz sentido a gente chamar o fornecedor de novo porque deu a Missmeto. Agora

**Luiz Morais:** E a coisa que é seria overir com baixa volumetria, mas aumentando assim já é uma necessidade, né?

  
  

### **00:14:50**

  

**Gustavo Akira Uekita:** sim. Se baixa valorometria, é over engineering puro, mas em alta em alta valometria Como a gente tá aumentando rapidamente o nosso truput, é interessant isso em cheque, como outra coisa que eu tô mantendo em cheque na parte de da Único, não, eu criei uma atividade hoje, coloquei ela para PR, que é a parte de drops. O que que acontece? tem um status específico que é que o único colocou como não vamos fazer mais a análise e eles fazem como desistência. Aí o que que acontece? Eu já mapei esse drop, já coloquei como PR, já tá até aí como queens. Isso eu mapei pra retentativa do cliente. Eu vou conversar com o Gui para ver se essa retentativa não ou ou se isso não vira GRE Zom. Mas de toda forma o cliente não vai ser prejudicado. Tecnicamente Grun nosso time de formalização vai ser responsável por fazer essa verificação, igual eles fariam isso no processo manual.

**Luiz Morais:** Aumenta o C aqui quem tem horas de consultor,

**Gustavo Akira Uekita:** São pouco que foi

**Luiz Morais:** hein? Só aumenta o CAC porque consome honorários de consultor.

  
  

### **00:16:14**

  

**Gustavo Akira Uekita:** Ah, sim. aumenta CAC, mas o ou aumenta CAC ou a gente perde cliente. Aí a gente pode escolher qual é o é um tradeoff

**Luiz Morais:** É. menor

**Gustavo Akira Uekita:** entre é é o tradeoff do aumento K que mais se mantém cliente na estilo. Então é é um tradeof, mas é uma parte bem pequena da nossa base, tá? Eu vi que é menos de 1% de da das checagens que vão pra UNIPA. é menos de 1%. Então é realmente um volume pequeno por enquanto, né? É essa parte de tratar drop da Único como resultado bending aqui. Aí eu coloquei todas essas questões aí de o que que acontece, quais são os pontos que eu mapei também pra gente parar o worker, porque não faz sentido a gente deixar o worker SQS fazendo um polling numa num resultado que não vai vir. E aí eu já deixei tudo mapeadinho, certo? Para ficar fácil para quem quiser ler. Ã, e na parte de políticas de biometria, eu continuo fazendo, já tem outra, já passei a tarefa de ontem para Doni.

  
  

### **00:17:31**

  

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Tem mais uma em code review e eu tô já realizando mais uma mais outra parte. Percebi que deixar tudo pronto em stack deixava muitos pontos de como se fala, pipe. A pipe reexecutava muitas vezes e eu preferi manter elas em execução mais sequencial pra gente não ter gastos maiores com GitHub. O Actions,

**Luiz Morais:** explica aí de outra forma que é uma

**Gustavo Akira Uekita:** tá? Vamos lá. A gente teve muitas perss, eles são muito bons para você liberar trabalho.

**Luiz Morais:** Ah, técnico. Ah, eu não escutei a palavra direito. Pronto.

**Gustavo Akira Uekita:** Stack são muito bons pra gente liberar trabalho, fácil pra gente não ter impedimentos. Porém, como a parte de GitHub actions roda para qualquer atualização dentro da nossa stack, né, dentro do repositório, isso faz com que a gente rode, por exemplo, um stack de PR rodou cinco vezes a pipe só para atualizar com a master, entre aspas, e isso fazia com que a gente gastasse actions à tua. que for analisando esse ponto, porque não é algo que está pronto para análise, né? Você ainda tem uma dependência com aquilo que está estacado e isso faz com que a gente gaste muito com GitHubions.

  
  

### **00:18:59**

  

**Gustavo Akira Uekita:** Git Hubtion já é algo caro para Trust. É um bom, eu acho melhor deixar as branches prontas, né? deixar as brintes prontas localmente e subir elas paraa PR posteriormente. Pode subir aí. Pr PR

**Luiz Morais:** deixar localmente não subir. É, é uma boa prática porque você consome menos actions. Eh, tanto se você manda dois PS empilhados com tecn ou manda separado com a base master, quando um meia vai ter que fazer o rebase do outro. Então, a solução real mesmo é deixar local. Agora local o a gente pode às vezes, não sei se atrapalhar agora já, mas cara, seria uma boa solução se inventasse uma interface para ficar guardando algumas coisas locais,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** andar, né? tem muitas práticas que que roda pipe em prepusth,

**Gustavo Akira Uekita:** Porque

**Luiz Morais:** roda parte da parte em prepusth, inclusive é uma das coisas que a gente pode fazer para test,

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** mas realmente tá mudando e a gente precisa adaptar mais a essas questões de ter mais a fila de revisão tá maior. Boa que é uma boa solução manual.

**Gustavo Akira Uekita:** É.

  
  

### **00:20:16**

  

**Gustavo Akira Uekita:** Eh, eh eh.

**Luiz Morais:** Dá para sustentar tempo, mas por agora acho uma boa.

**Gustavo Akira Uekita:** Como a gente é é como a gente não definiu um padrão para isso por enquanto, é o jeito que eu analisei mais rápido de eu fazer internamente com só eu, né? Quando a gente,

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** eu, eu queria ter uma discussão cultive sobre isso pra gente definir um padrão, pra gente não gastar tantas actions assim, porque senão a gente vai começar a ter um problema com gastos com que a gente vai gastar mais com GitHub actions do que realmente com os nossos sistemas de PEC, o que é preocupante. Então pensando mais em negócios, né, é interessante a gente diminuir os gastos com actions desnecessárias, senão a gente vai ficar rodando actions em cima de algo que não necessariamente tá indo para tá indo pra checagem, nem paraa produção no momento. E checar coisas que nem estão prontas, entre aspas, é desperdício. É a mesma coisa que eu falar para você, vou checar o código que tá sendo escrito na sua máquina. Não faz sentido eu ficar fazendo isso se você não colocou isso para fazer paraa análise.

**Luiz Morais:** É, e é uma boa prática. Inclusive a gente é questão de práticas também, por exemplo, no no CJ widget, eu fico fazendo várias alterações locais aí só depois de testar em local host que sube sube qualquer comit para testar em stage. Aí pode em vez de fazer um teste três testes rodar três vezes a a oi, né?

**Gustavo Akira Uekita:** Eh, Угуm.

**Luiz Morais:** Bem que ontem ontem a gente teve que mandar muitas somente no lead no benf porque não tinha um ambiente dele local e para configurar gastar esse tempo todo. Mas coisas que a gente tá no dia a dia como eh do esse do Lap Edito ou do CJ Widget já joguei tudo local para evitar ficar

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** mandando devagarinho e rodar mais boa.

**Gustavo Akira Uekita:** isso é verdade.

**Luiz Morais:** É a mesma coisa que a gente pode fazer com os padrões ali. Beleza,

**Gustavo Akira Uekita:** Beleza,

**Luiz Morais:** fechou.

**Gustavo Akira Uekita:** fechou. Valeu, Luiz.

**Luiz Morais:** Valeu, até mais, cara.

**Gustavo Akira Uekita:** Até mais.

**Luiz Morais:** Ja.

  
  

### **A transcrição foi encerrada após 00:22:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr