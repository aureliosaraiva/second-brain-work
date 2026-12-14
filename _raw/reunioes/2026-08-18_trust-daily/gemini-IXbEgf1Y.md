# **ð Observações**  

 ago. 18, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MThUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?usp=drive_web&tab=t.r0dcd3toid3m) 

  
  

### **Resumo**

A reunião abordou o status das automações, integrações de SDKs e a definição da arquitetura de endpoints.  
  
**Status técnico e SDKs**  
O progresso das automações incluiu ajustes em pull requests e validações de testes. A implementação do SDK Unico para Android foi concluída, enquanto o iOS aguarda ajustes de design.  
  
**Arquitetura e políticas execução**  
Foi decidido que cada endpoint deve possuir seu próprio run policy para garantir o isolamento de domínios. Essa estruturação facilita a futura separação em microsserviços distintos.  
  
**Ferramentas e impacto negócio**  
Uma nova ferramenta de automação reduziu drasticamente o tempo de testes manuais. O grupo enfatizou a importância de correlacionar decisões técnicas com métricas de negócio para evitar perdas financeiras.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Corrigir testes: Enviar PRs para padronizar e corrigir os títulos dos testes automatizados.
  - \[Thiago Lobo da Silva\] Adicionar evidência: Incluir evidência de teste end to end nos PRs de caminho crítico para assegurar a regressão.
  - \[Luiz Morais\] Adiantar PRs CAF: Realizar o envio dos PRs do CAF que não estão sendo utilizados em produção.
  - \[Gustavo Akira Uekita\] Implementar iOS: Executar a implementação e os testes do SDK da Unico para o sistema iOS.
  - \[O grupo\] Criar Spike: Iniciar uma thread de pesquisa para analisar o custo e os requisitos de refatoração do SDK de captura de documentos.
  - \[O pessoal de fraude\] Ajustar recuperação: Realizar a solicitação de ajustes na política de recuperação de contas para integrar a biometria e a documentoscopia.
  - \[O grupo\] Vincular KPIs aos Spikes: Registrar o indicador de performance relacionado em cada tarefa dos próximos spikes. Demonstrar o impacto das entregas técnicas nos resultados de negócio da empresa.

  
  

### **Detalhes**

  - **Conversa Inicial e Preferências Pessoais**: Os participantes iniciaram a reunião com um momento de descontração sobre café, compartilhando preferências pessoais sobre tipos de torra e métodos de preparo, mencionando o uso de balanças e chaleiras de bico de ganso ([00:02:15](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.r0uv3qiccfen)). O grupo comentou sobre a dificuldade de manter o consumo diário de cafés especiais devido ao custo e à necessidade de técnica para obter resultados consistentes, diferenciando-os dos cafés tradicionais ([00:03:13](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.m39j0t2alh1p)).
  - **Manutenção de Automações e Pull Requests**: Luiz Morais informou que a equipe está realizando ajustes nos títulos de testes automatizados e submetendo novos \*pull requests\* para corrigir problemas em contratos e evitar comportamentos indesejados no código. Thiago Lobo da Silva confirmou a realização das alterações solicitadas na D\_L\_C\_, com foco no ambiente de \*staging\*, observando uma pequena demora devido a problemas de sincronização com o G\_H ([00:07:19](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.a5q1c6eeo5yw)).
  - **Persistência de Resultados e Testes End-to-End**: Thiago Lobo da Silva reportou a implementação da persistência de resultados no documento e ressaltou a intenção de manter os próximos \*pull requests\* mais concisos. Luiz Morais enfatizou a importância de incluir evidências de testes \*end-to-end\* em caminhos críticos para garantir que não ocorram regressões, sugerindo a realização desses testes no ambiente de \*staging\*, abrangendo fluxos legados e novos ([00:08:48](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.eypr5nsltuby)).
  - **Status do SDK Unico e Integração Mobile**: Gustavo Akira Uekita detalhou o progresso do SDK da Unico, confirmando que a implementação em Android está finalizada e validada via testes \*end-to-end\*. O desenvolvimento para iOS está em andamento, aguardando que o time de aplicativo libere permissões de teste para o ambiente de \*staging\*, e a equipe aguarda ajustes de design a serem fornecidos por Erika Miwa Takahama ([00:09:55](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.sft7g5oop377)) ([00:14:18](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.ejrkjbnseeqg)). Gustavo destacou que o SDK da Unico exige menos esforço de manutenção do que o SDK da Serasa, pois não requer a inclusão de binários no projeto ([00:12:39](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.3olh8vdk7e5j)).
  - **Integração CAF e Observabilidade**: Luiz Morais compartilhou o progresso nos testes em \*staging\*, incluindo a divisão de um \*pull request\* extenso em quatro partes menores para facilitar a revisão ([00:11:12](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.iu1tpwubjzxl)). O foco atual inclui a inclusão do C\_A\_F na orquestração de captura, a revisão de código, o planejamento de pesquisa para atualização da observabilidade e dos \*dashboards\* para o novo fluxo, além da validação final em produção ([00:12:39](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.3olh8vdk7e5j)).
  - **Políticas de Fraude e Fluxos de Recuperação**: Henrique Luiz Sousa discutiu as políticas de fraude, confirmando que a D\_A\_P foi ajustada e que haverá solicitações para ajustar a recuperação de contas. Foi discutida a necessidade de separar a execução das políticas de documentoscopia e biometria, com a sugestão de chamar a política via \*trust\* logo após a conclusão da biometria, utilizando parâmetros opcionais para execução ([00:14:18](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.ejrkjbnseeqg)).
  - **Arquitetura de Endpoints e Domínios**: Gustavo Akira Uekita e Henrique Luiz Sousa debateram a estrutura de execução de políticas. A equipe decidiu que cada \*endpoint\* deve possuir seu próprio \*run policy\* para manter o isolamento de domínios, permitindo que, no futuro, esses contextos possam ser separados em microsserviços distintos com maior facilidade ([00:16:45](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.d56y8x5wal27)).
  - **Design e Experiência do Usuário**: Erika Miwa Takahama abordou a necessidade de alinhar as telas de carregamento do SDK da Unico com o padrão visual da Creditas, utilizando tons de cinza para evitar a percepção negativa de múltiplos carregamentos sucessivos ([00:18:36](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.fl3ujxcp2ash)). Foi reforçado que a Unico permite a gravação da tela completa, ao contrário do SDK da Serasa, que bloqueava a gravação, proporcionando uma experiência de teste superior ([00:19:25](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.hkya3inkgt6k)).
  - **Demonstração da Ferramenta Lapis Edit**: Luiz Morais apresentou a ferramenta Lapis Edit, que automatiza a geração de \*leads\* e a execução de testes, permitindo realizar documentoscopia e biometria em segundos ([00:20:22](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.7rovn04q58t6)). A ferramenta, que opera em \*localhost\* apontando para o ambiente de \*staging\*, elimina a necessidade de preenchimento manual de etapas, economizando significativamente o tempo que antes era gasto, estimado em cerca de 20 minutos por teste ([00:21:36](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.e1bzbz8e2x4i)) ([00:23:41](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.di1e1h60uf11)).
  - **Estratégia de Captura de Documentos e Redução de Dependência**: Luiz Morais sugeriu a criação de um provedor próprio de captura de documentos (\*upload\*), visando reduzir a dependência de provedores externos como C\_A\_F e Serasa, além de aumentar a resiliência e observabilidade do sistema ([00:26:49](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.o5wa5kc97di2)) ([00:31:14](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.90dpcttzgdrx)). A discussão incluiu a possibilidade de oferecer ao usuário a escolha de capturar fotos via celular através de Q\_R Code em fluxos \*desktop\*, similar ao que já ocorre em outros produtos ([00:29:06](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.ktxgzq1czizb)).
  - **Gestão de Débito Técnico e Priorização**: O grupo concordou em tratar a refatoração do sistema de captura como um \*spike\* para o futuro, priorizando no momento atual as demandas que agregam mais valor imediato ao negócio ([00:33:39](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.mzqo85sd2vei)). Gustavo Akira Uekita enfatizou a necessidade de analisar o esforço de planejamento, observabilidade e riscos operacionais envolvidos, em vez de focar apenas no custo técnico de implementação ([00:35:54](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.kn71va5khxzy)).
  - **Mensuração de Resultados e Impacto nos Negócios**: Gustavo Akira Uekita sublinhou a importância de correlacionar as decisões técnicas com métricas de negócio, como a prevenção de perdas e o aumento da conversão ([00:37:09](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.gghz4bchg37c)). Foi mencionado que o orquestrador atual já evitou a perda de aproximadamente 47 \*leads\*, o que, dependendo do fluxo, representa valores significativos na casa dos milhares de reais ([00:38:25](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.jqglhyjliq0m)). O grupo planeja integrar a definição de K\_P\_I\_s e métricas de impacto nas próximas reuniões de planejamento ([00:39:42](https://docs.google.com/document/d/173Ug6OX4qsexjTJ1QmgLbNknDF8RbC8XlU9IXbEgf1Y/edit?ouid=108913238464406425154#heading=h.eel7wh5ekkjk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=WqAm2-dd_OoZbYQZ1WK0DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 18, 2026

## **\[Trust\] Daily - Transcrição**

### **00:02:15**

  

**Luiz Morais:** Bom dia,

**Gustavo Akira Uekita:** Bom dia.

**Luiz Morais:** joia.

**Gustavo Akira Uekita:** Bom dia, Thiago.

**Thiago Lobo da Silva:** Bom dia,

**Luiz Morais:** Beleza.

**Thiago Lobo da Silva:** pessoal.

**Luiz Morais:** Cafez marota aí,

**Gustavo Akira Uekita:** Café

**Luiz Morais:** ó. Acabei de que não gosta de

**Gustavo Akira Uekita:** café.

**Luiz Morais:** café, pode desconfiar

**Gustavo Akira Uekita:** Pode, cara.

**Luiz Morais:** dele.

**Gustavo Akira Uekita:** É a vida de café é uma vida sem volta, velho. Não dá nem para dá nem para ficar um dia sem café, que senão já entra aquela dorzinha de cabeça assim.

**Luiz Morais:** Gostei do café ou não? Foi mal.

**Thiago Lobo da Silva:** Putz, eu gosto.

**Luiz Morais:** você gostar de café, não desconfia não.

**Gustavo Akira Uekita:** Да. Ah, não.

**Thiago Lobo da Silva:** Não,

**Gustavo Akira Uekita:** A, a gente desconfia de gente nova que não gosta de

**Thiago Lobo da Silva:** eu gosto,

**Luiz Morais:** É,

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** café.

**Thiago Lobo da Silva:** Não, eu gosto. Gosto não tanto. Não tomo todo dia não, mas eu tomo, sei lá, dia sim, dia não, eu tomo um

  
  

### **00:03:13**

  

**Gustavo Akira Uekita:** Justo.

**Thiago Lobo da Silva:** cafezinho.

**Gustavo Akira Uekita:** É que virou vício na época que eu tava presencial, né? E aí depois de um tempo vira vício praticamente.

**Thiago Lobo da Silva:** É,

**Gustavo Akira Uekita:** Aí eu não consigo ficar Hum.

**Thiago Lobo da Silva:** eu apr eu eu aprendi a fazer aquele café um pouco mais clarinho, de torra média, especial. Aí eu gosto,

**Luiz Morais:** rap Pai,

**Gustavo Akira Uekita:** É

**Thiago Lobo da Silva:** eu gosto.

**Gustavo Akira Uekita:** justo.

**Thiago Lobo da Silva:** O torrado não desce não.

**Luiz Morais:** quero comprar uma máquina de

**Thiago Lobo da Silva:** O extra forte, né? O forte tradicional não desce

**Luiz Morais:** café.

**Gustavo Akira Uekita:** Eu eu gosto, eu gosto dos dois,

**Thiago Lobo da Silva:** não.

**Gustavo Akira Uekita:** né? Tipo, pro dia a dia não dá para fazer tanto café especial que senão meu salário vai em café. Mas assim, quando dá,

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** quando sobra uma coisinha, eu pego um café especial,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** gosto de um café mais frutado,

**Thiago Lobo da Silva:** Mhm.

  
  

### **00:03:57**

  

**Gustavo Akira Uekita:** mas a vida não permite eu comprar um café especial para tomar todo dia.

**Thiago Lobo da Silva:** É, tá, eu tô procurando aquela chaleira bico de ganso. Eu acho que ela é melhor,

**Gustavo Akira Uekita:** Ah, sim. Bom,

**Thiago Lobo da Silva:** mas eu tô com V60 aqui. Aí comprei uma balancinha.

**Gustavo Akira Uekita:** bom também.

**Luiz Morais:** quero comprar

**Thiago Lobo da Silva:** Aí fica fica um, é, fica um café bem clarinho, fica gostoso, bem gostoso. Aí eu tô tô essa vibe aí,

**Gustavo Akira Uekita:** E torra média e

**Thiago Lobo da Silva:** mas não é todo dia que eu faço

**Gustavo Akira Uekita:** torra clara tem que ser bem tranquilo,

**Thiago Lobo da Silva:** não.

**Gustavo Akira Uekita:** tem que saber fazer porque senão você passa demais o café, o café fica ruim.

**Thiago Lobo da Silva:** É, tem temperatura da água. tem errado um pouco nisso, não tem ficado muito quente.

**Gustavo Akira Uekita:** É.

**Thiago Lobo da Silva:** Aí vou fazer hoje. Aí vou tentar pegar um pouco mais que eu não tenho o medidor

**Gustavo Akira Uekita:** Tem

**Thiago Lobo da Silva:** de temperatura ainda, então vou no olhômetro, né?

  
  

### **00:04:51**

  

**Gustavo Akira Uekita:** hum a longo prazo se vai ajustando,

**Thiago Lobo da Silva:** Mas eu

**Gustavo Akira Uekita:** mas assim, eh, no começo é um pouquinho difícil mesmo.

**Thiago Lobo da Silva:** vou

**Gustavo Akira Uekita:** Eu eu lembro quando eu comecei a fazer torra clara, cara, nossa senhora, como eu errava o café. Eu passava o café, parecia que eu tinha passado, sabe? Eh, tor quase torre escura do jeito que eu tava fazendo assim, nossa,

**Thiago Lobo da Silva:** crer.

**Gustavo Akira Uekita:** quebrei o café. Mas eu sigo um, eu sigo um canal lá no YouTube para eu verificar o que que tá rolando, né, no mundo café. Eh, sou muito interessado em poucas coisas, aí eu fico bem bem fixo nas coisas que eu

**Thiago Lobo da Silva:** irad

**Gustavo Akira Uekita:** gosto.

**Luiz Morais:** Coisa que eu gosto é de cappuccino. Tem uma livraria no shop ali. Toda vez eu vou tem um cappuccino com uma barra de chocolate de amargo no

**Thiago Lobo da Silva:** Hum.

**Luiz Morais:** fundo.

**Thiago Lobo da Silva:** Legal,

**Gustavo Akira Uekita:** Legal,

**Thiago Lobo da Silva:** hein?

**Gustavo Akira Uekita:** hein?

**Luiz Morais:** Aí pega aquele livro bom para dar uma lindazinha livros novos procurar.

  
  

### **00:05:56**

  

**Luiz Morais:** Aí tem um espaço lá para sentar. Fica lindo. Tem uma relaxonetezin lá também. Aqueles pastel de forno bem sequinho. E lá o shopping bem no lugar assim que é tipo dá para ver a rua de fora esses prédios ver.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** Vá bem legal cara é gostoso demais. Quer que eu lá vou lá faz até um tempo que eu peguei? Tô namorando a máquina da Express

**Thiago Lobo da Silva:** Ah,

**Gustavo Akira Uekita:** Legal.

**Thiago Lobo da Silva:** legal.

**Gustavo Akira Uekita:** Ah, eu eu já tive uma máquina das três corações,

**Luiz Morais:** de

**Gustavo Akira Uekita:** mas nossa, capsa é caro.

**Luiz Morais:** Tô esperando pagar a bicicleta que comprei sair do cartão, porque tem que fazer essas metas assim.

**Gustavo Akira Uekita:** Tem que ir enrolando, tem que ir enrolando, a, tem que ir enrolando a dívida, gente. É assim que funciona. A gente vai rolando a dívida. É pique governo. A gente vai pagando aos pouco.

**Thiago Lobo da Silva:** Exatamente.

**Luiz Morais:** Aqui a gente vai sair do Aurélio.

**Gustavo Akira Uekita:** parents.

  
  

### **00:07:19**

  

**Luiz Morais:** Aurel falando os robôs prova Auréli. Auréli tá bem animado com os robôs.

**Gustavo Akira Uekita:** Nossa senhora.

**Luiz Morais:** Vamos ajudar pessoal esses robôs.

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** Não, eu tô checando

**Luiz Morais:** Pelo menos pelo menos parar eles um pouquinho.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** Já mandar uns PR para evitar o vendinho que o bicho tava colocando lá.

**Gustavo Akira Uekita:** ass.

**Luiz Morais:** A mensagem do título do teste automatizado não tá bom. Pelo amor de Deus, né? Vou ficar parando tempo para ajustar o título do teste automatizado. Bora começando, pessoal,

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** aqui uns break ch break alterando contrato e tudo. hora fica meio trolado. Ah, mas eu acho que tem algum futuro agora força. Pronto, dá uma ordem.

**Thiago Lobo da Silva:** Boa. Fiz as alterações lá que o que ele pediu, né, da DLC subir no ambiente de stagion.

**Luiz Morais:** Thagão.

**Thiago Lobo da Silva:** Tava só demorou um pouquinho porque o Clitas não tava precisando do GH aqui, né, do Mus, então tava travando, mas deu certo. Abri o staked PR também desse cara que é uma PA modelos, mas aí aguardo vocês no primeiro review lá.

  
  

### **00:08:48**

  

**Thiago Lobo da Silva:** E aí já peguei o persistir resultado no no document ali. Eh, tá um pouquinho grande o pé. primeiro, foi mal. Mas aí tô tentando deixar os outros mais suscintos, sem impedimento.

**Luiz Morais:** Oba. Eh, acho que vale fazer um teste esses PS que são caminho crítico, vale deixar também um uma evidência de teste end to end, mesmo que aquele código tá sendo usado, mas só para garantir que aqueles outros arquivos daquele caminho não teve

**Thiago Lobo da Silva:** Fechou. Vou colocar

**Luiz Morais:** regressão.

**Gustavo Akira Uekita:** É,

**Thiago Lobo da Silva:** lá.

**Gustavo Akira Uekita:** faz um testing stage da de document da parte documento.

**Thiago Lobo da Silva:** Uhum. Fechou.

**Luiz Morais:** Agora em stage, se você fizer pelo de autoept, tá? Tá caf. Aí você vai entrar no fluxo CF, então vai fazer no É, a gente pode fazer no legado também, né? Enor, vou fazer,

**Gustavo Akira Uekita:** Pode fazer.

**Luiz Morais:** tu me dá um toque, porque se você vê que a CAF, mas a CAF no backend passa pelo mesmo lugar, né?

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Não tem nada não.

  
  

### **00:09:55**

  

**Gustavo Akira Uekita:** não vai não vai quebrar nada não,

**Luiz Morais:** Да.

**Gustavo Akira Uekita:** provavelmente. Eh, continua bloque de a questão da modificações. O time de CRUD já tá vendo essa parte. Eh, aí tá todos os motivos, etc., o que que tá sendo adicionado, tá? Se vocês quiserem dar uma lida depois. E também eu tô fazendo a parte do mobile core em relação ao SDK da Único. O SDK já tá funcionando em Android. Eu já testei, já fiz todo test end to end da parte do da unico Android, tá? Então já tá tudo certinho, já mandei pra Érica dar uma olhada e estou esperando agora a parte do iOS, né? Tô fazendo a parte do iOS e tô esperando o Timit me colocar dentro dos usuários de teste. Mas Android finalizado praticamente só mudanças de design que provavelmente a Érica vai me mandar daqui a pouco ou mais tardiamente no final do dia de hoje. E da parte do iOS eu tô esperando a pipe rodar para eu testar agora que o time de app me colocou como tester. Aí eu não preciso pedir pro Henrique, por exemplo.

  
  

### **00:11:12**

  

**Luiz Morais:** Vai fazer aí, vai fazer aquele deploy lá, mas só libera para alguns usuários específicos,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Na verdade é um deploying stag, então basicamente você só fica atrelado a nós que somos testers aqui dentro da

**Luiz Morais:** Ah.

**Gustavo Akira Uekita:** Credito. Boa. da minha parte. É isso.

**Luiz Morais:** Minha eh, finalizei os testes em stages. Ah, vou esperar os deployes para poder fazer a gravação, porque o último PR tá uma diferença de stage, cansado de mandar coisa para 20 minutos esperando, mas o último teste feito lá. Ok. Tá tudo OK. Tem quatro PRs.

**Henrique Luiz Sousa:** Всё.

**Luiz Morais:** Eu quebrei em quatro porque tava dando muitos arquivos, tava difícil a revisão. Cada arquivos de 15, 20, digamos, que tava com 50 P, tive que quebrar. Eh, porque eu fiz ajuste de revisões eh mais finais e vou deixar em ST também alguns, talvez uns dois dias antes vira a produção, porque já tá no fluxo da nova esteira e aí o pessoal fazendo o teste já acaba validando também. Eh, mas vou adiantar os PS do CAF que não estão sendo usados em produção.

  
  

### **00:12:39**

  

**Luiz Morais:** Que que ser revisado? Já dou faço médio. Eh, peguei essas duas aqui, é de incluir CAP na orquestração de captura. Eh, eu já tô fazendo um review do a revisão do código, o teste e enquanto eu tô fazendo isso, eu já joguei o Claudinho fazendo research o plan dessa daqui, por isso eu já puxei ela também que atualizar observabilidade e e dasboards para questão do CA também desse fluxo novo. Em resumo, é isso. Terminando essas daqui, vou fazer a validação em produção e voltar para aquele questão do

**Henrique Luiz Sousa:** Yeah.

**Luiz Morais:** deforme eh de benéfes. Em resumo, é isso. sem entendimentos e sim pode Sì.

**Gustavo Akira Uekita:** Um ponto legal de comentar, pessoal, só no meu pós é que o SDK da Única é muito mais fácil de atualizar que o SDK da CERAS, tá? A gente não foi obrigado, por exemplo, a colocar os binários da Único dentro do do projeto, como a gente foi obrigado com Serasa. Então, as atualizações da Único, etc., vão dar muito menos trabalho de manutenção do que as manutenções do próprio Ser, como a gente faz lá com time de components. Tanto que quando eu for repassar isso, vai, o pessoal vai até ficar feliz porque é só mudar a parte de versão.

  
  

### **00:14:18**

  

**Gustavo Akira Uekita:** É, o Android, como eu falei, né, o Henrique não tava, mas já tá funcionando, tá, Henrique?

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** A parte do Android já testei, já validei também que tá funcionando. Mandei pra Érica dar uma verificada sobre o design. Agora eu vou partir pro iOS.

**Henrique Luiz Sousa:** Beleza. falei com o pessoal de fraude sobre a as políticas. Eh, eles falaram que a deap já tá a já tá ajustada, que eles vão abrir também para a solicitação para que ajuste a de recuperação de contas. Eh, Porém, tem aquele detalhe que a gente precisa vai precisar chamar eh a execução separada da política, né, que a política de documentoscopia e biometria, elas foram separadas em uma política à parte. Então o fluxo deve ser agora, né, o a gente após realizar a biometria, a gente chama a execução dessa política por via trust e depois a política geral, vamos dizer

**Gustavo Akira Uekita:** Ã,

**Henrique Luiz Sousa:** assim.

**Gustavo Akira Uekita:** isso seria uma função dentro de casa que a gente faria, por exemplo, trust, chamar automaticamente quando termina a biometria, o que não é um fluxo que existe hoje ou a A gente faria, por exemplo,

  
  

### **00:15:42**

  

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** como a gente faz pro time de auto equity atualmente, que eles chamam política via end

**Henrique Luiz Sousa:** Boa. Eh,

**Gustavo Akira Uekita:** point.

**Henrique Luiz Sousa:** acho que a gente tem precisa ter essa flexibilidade mais para recuperação de conta e top. Acho que nós poderíamos pensar em chamar já, né? Aí de repente um um parâmetro ali na na criação

**Gustavo Akira Uekita:** Uhum. Dá biometria em si.

**Henrique Luiz Sousa:** da biometria eh por default não executa,

**Luiz Morais:** R policy.

**Henrique Luiz Sousa:** mas se você quiser executar, você passa um run police lá que que já após a conclusão executa a

**Luiz Morais:** Perfeito.

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** política.

**Gustavo Akira Uekita:** Aí em recuperação de conta a gente teria que fazer uma modificação. Então tem também topup para ouvir o evento quando tiver approvy,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** por exemplo, para que ele espere a política ser executada para chamar então assim a política geral. Eh, só esse ponto que a gente teria que mudar então lá dentro das aplicações em si.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Em Trust, a gente poderia sim fazer essa parte do run policy.

  
  

### **00:16:45**

  

**Gustavo Akira Uekita:** Eu acho que até é melhor para ficar junto com o run análisis do pessoal de documentoscopia já. Então é bem

**Henrique Luiz Sousa:** Uhum. Legal.

**Gustavo Akira Uekita:** legal.

**Henrique Luiz Sousa:** E mais uma dúvida, eh, o que a gente já tem implementado para renda e residência eh é é utilizado, será utilizado também para executar biometria e documentoscopia.

**Gustavo Akira Uekita:** H, na ideia do design em si, cada end point teria o seu próprio policy run, ou seja, run policy,

**Henrique Luiz Sousa:** Humum.

**Gustavo Akira Uekita:** porque assim você divide para todo mundo, meio que você teria um um domínio específico para cada para cada end point,

**Henrique Luiz Sousa:** Entendi,

**Gustavo Akira Uekita:** né,

**Henrique Luiz Sousa:** entendi.

**Gustavo Akira Uekita:** o controller. né,

**Henrique Luiz Sousa:** Uhum. Tá.

**Gustavo Akira Uekita:** como a gente faz hoje

**Henrique Luiz Sousa:** Uhum. Vai seria separado por domínio ali, né? Cada cada domínio teu.

**Gustavo Akira Uekita:** isso,

**Henrique Luiz Sousa:** Tá bom. Beleza,

**Gustavo Akira Uekita:** porque a política em si não é um um domínio de trusth, né? Ele é um subdomínio dentro dos nossos domínios.

  
  

### **00:17:45**

  

**Gustavo Akira Uekita:** E pelo menos do jeito que é montado hoje,

**Henrique Luiz Sousa:** beleza.

**Gustavo Akira Uekita:** né? A gente poderia repensar isso no futuro para ter só um end point próprio para todo mundo só conhecer um end point e ele

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mandar, por exemplo,

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** qual dos tipos de domínio ele quer rodar. M.

**Henrique Luiz Sousa:** acho que faz sentido estar separado pensando que de repente no eh a

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** gente isola cada contexto, cada domínio e se a gente quiser no futuro separar um um domínio específico, sei lá, em outra em outro pod, em outro até outro microsserviço ali, a gente consegue com mais facilidade, né? Então,

**Gustavo Akira Uekita:** Isso é verdade.

**Henrique Luiz Sousa:** faz sentido.

**Gustavo Akira Uekita:** Ah, bom dia, Erica.

**Henrique Luiz Sousa:** Bom dia, Érica.

**Erika Miwa Takahama:** Bom dia. Eu só tenho chegado pro pós dele, né? Perdão, gente. Que a dele de orquestração.

**Gustavo Akira Uekita:** Tranquilo.

**Erika Miwa Takahama:** Nossa, demora muito. Meu Deus do céu.

  
  

### **00:18:36**

  

**Gustavo Akira Uekita:** Eu eu falei pro pessoal que eu mandei para você o a gravação da tela do da Único e que você estaria me mandando o que precisa ajustar na relação de

**Erika Miwa Takahama:** Boa.

**Gustavo Akira Uekita:** design.

**Erika Miwa Takahama:** Tá, eu só tô esperando o design me mandar o Figma porque aquela tela de loading tá Único. É, vamos tentar manter o mais próximo possível da tela da Creditas, que é um loadzinho meio preto, cinza, que não sei qual cor é aquela, é para não ter essa percepção de temos 1000 loadings,

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** né? Mesmo que a gente tem 1000 loading, mas fazer o

**Gustavo Akira Uekita:** É fazer o quê?

**Erika Miwa Takahama:** quê?

**Gustavo Akira Uekita:** A gente tem um pré-loading do SDK, a gente tem o loading do SDK, a gente tem a abertura da tela,

**Erika Miwa Takahama:** Exato.

**Gustavo Akira Uekita:** depois a gente tem o loading do próprio SDK e depois a gente tem o nosso loading de

**Erika Miwa Takahama:** Nossa, terrível, terrível.

**Gustavo Akira Uekita:** esperar análise.

**Luiz Morais:** No CAF a gente não passa por isso. Quase zero. Maravilha.

  
  

### **00:19:25**

  

**Gustavo Akira Uekita:** Graças a

**Luiz Morais:** Tudo nosso.

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** Deus.

**Erika Miwa Takahama:** é isso.

**Luiz Morais:** Fala nisso, eh, se quiser à tarde eu te chamo para fazer a dá uma olhada na experiência, viu? É, e eu te mostro também um caminho que fica bem fácil de você mesmo testar com lápis edito. Não precisa ficar mais criando coisa manual. Basicamente você aperta o botão de já gera captura, você já clica direto questão de segundos,

**Erika Miwa Takahama:** Olha, ótimo.

**Luiz Morais:** viu?

**Erika Miwa Takahama:** Beleza.

**Gustavo Akira Uekita:** Outra parte boa da UNInco é que a gente consegue gravar a tela completa, ou seja, em vez do SDK da Cerasa que bloqueavam quando a gente chegava no SDK deles, a único não bloqueia a gravação. Então eu posso gravar toda a tela, os os pormenores, por exemplo, aquela tela de erro que eu mostrei pra Érica e dá para fazer toda a experiência sem ter nenhuma interrupção de gravação. O do STK do Seras tem uma tela preta no meio da gravação, depois só aparece o L.

**Luiz Morais:** Ne. Mas o run não pega não, né?

  
  

### **00:20:22**

  

**Luiz Morais:** Só a gente ir no quando device prova,

**Gustavo Akira Uekita:** Ah, é da voz próprio e também o datog run do do

**Luiz Morais:** né?

**Gustavo Akira Uekita:** mobile é bem bom e não tem muito que falar não.

**Luiz Morais:** Tá, pessoal, já que a gente tá falando de teste, ó, rapidinho, eh, acho que interessa, talvez todo mundo, vocês todo mundo já conhecem daqui. Olha esse carinha aqui, ó. lap edit. Você tá numa lapí não tem mais aquela demora toda pra gente gerar um lead, fazer o teste. Já tem um lead aqui, ó. Então, se ele já tá usado, você só vem Aqui coloca pend documentoscopia de novo. Pá, já foi. Você já é só clicar aqui, ó. Inclusive esses botões sou eu que criei. Ferma para cá. Aí você vem aqui, ó, já vai fazer sua documentoscopia. Você foi lá e usou, você foi lá e usou a documentoscopia. Inclusive isso aqui tá uma diferença esteja para aquilo que eu falei para você. Ignora depois eu mand o teste certo que esteja. Acho que eh embaralhou a ordem dos P. Tentar terminar os PRS, eu mando a evidência certo para vocês, terminar os médios, aliás.

  
  

### **00:21:36**

  

**Luiz Morais:** Mas assim, terminou de fazer a documentoscopia, biometria, qualquer coisa, é só vir aqui sua biometria, você vem com documentoscopia, você vem e pá, de novo, sem problema. Vai lá no hub de novo, pá. Ó, muito prático. Questão de segundos você faz e refaz qualquer teste, viu? Ah, o pré-requisito é só que você tem um primeiro lead aqui. Você pode gerar o lead, não precisa ficar preenchendo mais todas as etapas. Você também pode vir por aqui e você completar a etapa que você quer avançar por aqui, se você quiser ir direto na experiência dele, bem prático,

**Henrique Luiz Sousa:** Que legal, hein?

**Luiz Morais:** né?

**Henrique Luiz Sousa:** Isso aí você vai versionar para em algum lugar para compartilhar com a

**Luiz Morais:** Não,

**Henrique Luiz Sousa:** galera.

**Luiz Morais:** já mandei o PR já.

**Henrique Luiz Sousa:** Ah, ah,

**Luiz Morais:** Eh, já mandei o PR, já tá,

**Henrique Luiz Sousa:** é.

**Luiz Morais:** já tá meiado. Um detalhe é que esse carinha aqui só tá em local host, então tem que basicamente pedir pro Claudinho subir ele em local host,

**Henrique Luiz Sousa:** Aham.

**Luiz Morais:** que é uma coisa tranquila também. Mas tem uma trad lá que eu tava discutindo com o Marcelinho,

  
  

### **00:22:33**

  

**Henrique Luiz Sousa:** Tá.

**Luiz Morais:** uma questão de colocar isso em stage, até evoluiu para questão de virar uma aba lá, suporte técnico dentro do backof,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** pode fazer muita coisa.

**Henrique Luiz Sousa:** Pô, que legal, cara.

**Luiz Morais:** Então é top

**Henrique Luiz Sousa:** Bacana. Isso aí é ajuda bastante. Eh,

**Luiz Morais:** demais.

**Henrique Luiz Sousa:** a gente consegue ver a parte de contrato, chegar, avançar até a parte de contrato também.

**Luiz Morais:** Sim, sim. Deixa eu ver, deixa eu pegar aqui no R, ó, parte, na, na verdade, o contrato para desbloquear, você tem que eh completar esses outros aqui.

**Henrique Luiz Sousa:** passar por todas.

**Luiz Morais:** Isso,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** mas você veja que tá reconhecimento facial dos outros aqui pertentes, né? Então,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** vem aqui, ó, uma biometria. Eu não quero fazer eh propriamente dito, quero só quero só pular. Só pular aí. Eu vim aqui na experiência dele onde ele já tá. Ó, ele já caiu para dados adicionais. Deixa eu ver aqui no hub dele aqui. É quando aparece esses nomes aqui e atualiza.

  
  

### **00:23:41**

  

**Henrique Luiz Sousa:** M.

**Luiz Morais:** Vem no rub, ó. Foi para dados adicionais.

**Henrique Luiz Sousa:** Ah,

**Luiz Morais:** Agora tem que tem que vir aqui e tem que completar esses carinhas aqui tudo até ele preencher,

**Henrique Luiz Sousa:** tem que ir completando todos eles.

**Luiz Morais:** entendeu?

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Veja que ele já tá, ó.

**Henrique Luiz Sousa:** eu queria eu queria ver se fazer um teste. Desculpa para abusar aí Só, só pra gente ver se aparece a tela de assinatura em tela lá lá de

**Luiz Morais:** Deixa eu ver esse clarin que tá

**Henrique Luiz Sousa:** contratos.

**Luiz Morais:** aquiado residência colocarado.

**Erika Miwa Takahama:** Mas esse é local ou é para testar em staging? Você falou que é o local, né?

**Luiz Morais:** Esse carinha aqui tá local, mas você vem em hube. Tá vendo?

**Erika Miwa Takahama:** Ah,

**Luiz Morais:** local é só a ferramenta lápis.

**Erika Miwa Takahama:** entendi.

**Henrique Luiz Sousa:** Ele,

**Erika Miwa Takahama:** Ótimo.

**Henrique Luiz Sousa:** ele é ele roda na

**Gustavo Akira Uekita:** ele aponta para este para fazer as modificações.

**Luiz Morais:** Isso.

**Henrique Luiz Sousa:** máquina, mas altera em stage. Ô, que legal, hein?

  
  

### **00:24:31**

  

**Gustavo Akira Uekita:** Yes.

**Luiz Morais:** Escrever a regra ele próximo que ele tá pedindo. Tá pedindo de residência. Aí tem aqui preenchendo, ó. Em vez de fazer na mão lá como antes, isso era horrível. Ó, dados adicionais. Antes era só uns 5 minutos até chegar toda vez,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** cada teste era 5 minutos. Cara, teste 20 minutos esperando a esteira, mas 5 minutos para gerar o leade. Ave Maria, meia hora um teste.

**Henrique Luiz Sousa:** Que

**Luiz Morais:** Deixa eu ver se já foi.

**Henrique Luiz Sousa:** legal

**Luiz Morais:** Errado aqui. Ó, ainda falta dois aqui.

**Henrique Luiz Sousa:** para ver Pix.

**Luiz Morais:** R

**Henrique Luiz Sousa:** É.

**Luiz Morais:** fixu.

**Henrique Luiz Sousa:** Não, beleza, beleza.

**Gustavo Akira Uekita:** É bem que é bem que data a parte do Pix.

**Henrique Luiz Sousa:** Não tem problema. É.

**Luiz Morais:** Eu acho que eu fui na ordem errada aqui. Ele travouu.

**Gustavo Akira Uekita:** Угу.

**Henrique Luiz Sousa:** Não, tá tudo bem, Luiz. Não tem problema

**Luiz Morais:** Mas é isso.

**Henrique Luiz Sousa:** não.

  
  

### **00:25:41**

  

**Luiz Morais:** É aí a a a ideia agora é jogar isso aqui para exag ou na aba do próprio backoffice porque dá para fazer o suporte técnico lá no backofice, né? Uma coisa travou,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** por exemplo, travou algum step, você pode mandar ele novamente, coloca ele como pend. Agora tem que ver a questão de fraude, de segurança, etc. Não é? Por isso que mandar pra produção não é tão tranquilo agora. Talvez seja pelo menos disponibilizar esteja, porque aí fica passe de todo mundo sem precisar configurar bem local.

**Henrique Luiz Sousa:** ficar acessível, né, para todo mundo ali.

**Luiz Morais:** É isso.

**Henrique Luiz Sousa:** Você pega pela lap,

**Luiz Morais:** Mas bem,

**Henrique Luiz Sousa:** você consegue já ir avançando.

**Luiz Morais:** mas também aqui é tranquilo. É só pedir pro Claudinho vai no guit creditas e e baixe

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** e e suba o lápis de pedito local. Não precisa nem pegar o RL do clone,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** ele já acha. Legal.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Isso aqui

**Henrique Luiz Sousa:** Legal,

**Luiz Morais:** maravilha.

**Henrique Luiz Sousa:** gente.

**Luiz Morais:** Fala aí.

  
  

### **00:26:49**

  

**Luiz Morais:** Outra coisa legal ser rápido aqui, senão consumir muito tempo. Est vendo aqui com o Cláudio já abri uma sessão e deixei ele pensando, pesquisando e fazendo research. M. eh fazendo um um uma inspeção nesse UMD da carta para ver qual o custo seria pra gente fazer algo parecido,

**Henrique Luiz Sousa:** О.

**Luiz Morais:** não é? Ah, ele falou: "A questão de captura é super tranquila". Então, a questão de fraude, a questão de você tem câmera virtual, etc, que é a capa de entrega, que seria mais custoso, mas em tese com o tempo, certo? conseguiria fazer um SDK desse como da

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** campa

**Henrique Luiz Sousa:** Legal.

**Gustavo Akira Uekita:** É uma boa ideia, só que tem que ver o esforço mesmo, porque querendo ou não,

**Luiz Morais:** tempinho

**Gustavo Akira Uekita:** até que você vai tirar um tempo para fazer a parte antifraude, passar pelos testes, passar pelo crime de fraude.

**Luiz Morais:** para economizar alguns milhões.

**Gustavo Akira Uekita:** É, tem que ver o tradeofer,

**Luiz Morais:** Acho que vale, né?

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Agora que vale aqui é porque eu não parei para não atrasar demanda aqui,

**Henrique Luiz Sousa:** M.

  
  

### **00:27:58**

  

**Luiz Morais:** eu vou abrir uma trad. O que vale a gente usar o nosso fluxo de captura de documento físico feito próprio, que agora nós temos um captura de documento físico próprio. A diferença é que a gente pede o tipo de documento e os outros da CAS não pede. Só isso. Eu acho que vale para economizar dinheiro,

**Henrique Luiz Sousa:** M.

**Luiz Morais:** mais resiliência, tem mais controle, mais observabilidade, a gente vai ficar menos vulnerável a palha da Casa.

**Gustavo Akira Uekita:** Captura de documento físico. Você tá falando a partir de a gente tirar a foto do

**Luiz Morais:** Upload não, upload não é,

**Gustavo Akira Uekita:** documento.

**Luiz Morais:** desculpa, troquei deal mesmo. Upload,

**Gustavo Akira Uekita:** Ah, tá.

**Luiz Morais:** basicamente o upload,

**Gustavo Akira Uekita:** Digital é upload. Faz sentido a gente usar o nosso em vez do dos STKs,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** apesar de que a gente só perde na questão de fazer a pré-verificação, né, que a gente que a gente atualmente tem um document manager,

**Luiz Morais:** Que tipo, né? Mas se

**Gustavo Akira Uekita:** a gente não chega lá se falhar documento ou de checagem aqui,

**Luiz Morais:** eu

**Gustavo Akira Uekita:** mas não é também nada muito custoso assim, se for pensar que também tem custo a gente fazer a parte de transaction.

  
  

### **00:29:06**

  

**Luiz Morais:** pedi o tipo ao usuário, uma ação pouco custosa para ele, pra gente ter menos dependência e menos erros para validar tanto. Eu acho que eu acho que vale. Outra coisa que vale também para ajudar a aumentar a conversão da web, eu tô com essas três sugestão aqui porque eu não parei para cab atrasar. Eu fiz um, eu tava entrando no sei se foi no Mercado Livre, esquece umas duas semanas e aí foi, ele pediu a biometria para validar a conta. Eu tava em desktop que eu tava mexendo outras coisas. E aí ele pegou,

**Gustavo Akira Uekita:** Угу.

**Luiz Morais:** eu jogou um Qcode para eu ler e tirar a biometria com eh, desculpe, na verdade, documentoscopia, com a câmera do celular, entendeu? Então, chegou na etapa, ele falou: "Você quer fazer aqui no desktop ou você quer fazer no celular?" Aí jogou no Qcode.

**Henrique Luiz Sousa:** Ка.

**Luiz Morais:** Li o Qcode e apontei no documento e ficou super

**Gustavo Akira Uekita:** É a mesma coisa que a gente tem em veículos,

**Luiz Morais:** errado.

**Gustavo Akira Uekita:** né? Quando a gente tá fazendo a parte de inspeção, você tem o Qcode para você ir pra experiência mobile.

  
  

### **00:30:12**

  

**Gustavo Akira Uekita:** Faz sentido, mas sem questão de a gente podia dar essa opção, né? por causa que upload em si, se for pelo computador,

**Luiz Morais:** O físico é só o físico aí. o físico no computador, poder fazer o físico.

**Gustavo Akira Uekita:** é,

**Luiz Morais:** Se você tá começou no computador, é você poder tirar a foto com a o celular. Aí pega o Qcode,

**Henrique Luiz Sousa:** M.

**Luiz Morais:** tira a foto do celular, depois segue pelo computador, pelo celular.

**Gustavo Akira Uekita:** essa é uma questão de se ver se vale o esforço, né, por causa que o nosso fluxo pelo computador é bem baixo.

**Luiz Morais:** É, seria só mais um refino.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Quando a gente já tiver bem evoluído, tiver menos tanta melhoria para fazer. Aí uma dessas vale,

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** deixar anotado v pra gente pegar no momento mais oportuno. Acho que é totalmente

**Luiz Morais:** Essa daí é o valor é é menos pro momento,

**Gustavo Akira Uekita:** igual.

**Luiz Morais:** né? Mas para futuro. Agora acho que vale a gente pensar a questão de trocar nosso SDK de captura de documento físico digital.

  
  

### **00:31:14**

  

**Luiz Morais:** O custo acho que vai reduzir e os a dependência, os erros também bastante e a gente vai ter maior controle também.

**Gustavo Akira Uekita:** Sim, é uma boa, é uma boa, mas a gente tem que pensar como a gente faria isso para fazer um provider próprio,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** né, de upload, porque se a gente for ver, atualmente a gente escolhe o provider de o provider em si, antes de fazer propriamente a escolha.

**Luiz Morais:** já coloquei no no decklog aqui um card pra gente refatorar isso, porque não temos mais motivo para fazer isso. Na verdade, nós temos um SDK próprio que captura documento físico. E o ideal é que quando a pessoa for usar ele, a pessoa não tenha que fazer como hoje é carregar o cap. Se o cap tiver indisponível, aí ele não consegue fazer a captura no nosso próprio na nossa própria tela de upload, né? Então hoje tem um single point of fail desnecessário, que com essa refatoração já vai resolver. Valeu,

**Gustavo Akira Uekita:** Bom dia, Henrique.

**Luiz Morais:** Henrique.

**Gustavo Akira Uekita:** Mas isso são coisas para pensar, na verdade,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** por causa que a refatoração em si é uma refatoração até que grande.

**Luiz Morais:** É para

  
  

### **00:32:23**

  

**Gustavo Akira Uekita:** Teria que repensar como a gente escolhe providers também,

**Luiz Morais:** agora.

**Gustavo Akira Uekita:** por causa que tecnicamente seria um provider à parte pra gente não, por exemplo, a gente não carregaria CAF ou será, a gente teria a captura com provider upload. Valeu,

**Luiz Morais:** Valeu, Erica.

**Gustavo Akira Uekita:** Erik.

**Luiz Morais:** teria, teria que ter duas formas de fazer o setup inicialização hoje. Na verdade, esse de upload, ele não teria inicialização, não tem, né?

**Gustavo Akira Uekita:** eh, não teria a inicialização,

**Luiz Morais:** poderia

**Gustavo Akira Uekita:** mas ainda assim teria que, por exemplo, a gente teria que saber o que que Oh. o usuário escolheu antes de fazer a captura. E se ele mudasse de opinião, ou seja, se ele quisesse mudar entre captura manual e captura de upload, ele teria que a gente teria que fazer essa mudança intra captura. Então são coisas a se pensar. Esse daqui tem que ter uma boa análise de tradeoffs pra gente saber exatamente qual é o esforço, porque eh pensando a a alto nível, né, como a gente tá pensando, faz total sentido. Pensando a baixo nível, a gente tem que ver qual esforço e qual vai ser as refaturações que a gente vai ter que fazer.

  
  

### **00:33:39**

  

**Gustavo Akira Uekita:** Então eu super concordo que a gente tem que dar uma olhada nisso, a gente tem que analisar, a gente tem que rever o fluxo, mas eu acho que assim, alto nível faz tal sentido, a baixo nível temos que ver e em que momento a gente vai encaixar, né?

**Luiz Morais:** É, acho não é o caso da gente priorizar agora, porque tem coisas que trazem mais eh alor para agora,

**Gustavo Akira Uekita:** Gan.

**Luiz Morais:** mas eu acho que é algo que a gente vai colocar no backl quando a gente passar essas coisas de maior valor,

**Gustavo Akira Uekita:** Deixa como um spike.

**Luiz Morais:** a gente a gente fazer essas porque aí é uma das coisas que óbvio, não é urgência, mas vai aumenta, reduz a dependência dos provides, aumenta a nossa observabilidade, eh, e ajuda aquela coisa de a gente chega no estado da arte, né, óbvio que não vai procar preocupar com estado quando a gente tem ainda coisa básica, digamos assim, como contingência.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** A gente tá focando nisso. No app também tá desatualizado, tem cas antigo, não faz sentido,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** mas passando tudo isso, não vai ter muito o que fazer. Então a gente vai trabalhar mesmo com a questão de, ah, estamos 90%, vamos chegar para 95. Vou deixar o

  
  

### **00:34:51**

  

**Gustavo Akira Uekita:** concordo. Eu concordo.

**Luiz Morais:** background.

**Gustavo Akira Uekita:** Eu acho que quando a gente já terminar as nossas atividades core, né, que são as atividades principais que a gente tem que fazer, por exemplo, nos próximos semestres, provavelmente a gente vai adicionar devices como uma coisa nova. Eh, uma coisa que eu tô analisando é não a gente não adianta a gente economizar migárias, né, entre aspas, pra gente deixar de faturar milhões, né? Por exemplo, isenção é uma coisa muito mais importante do que melhor somente melhorar experiência um pouco.

**Luiz Morais:** Eh, Eu vou

**Gustavo Akira Uekita:** Então eu super concordo de a gente deixar como spike. E você, Thiago,

**Luiz Morais:** deixar com esse

**Gustavo Akira Uekita:** tem o que você acha?

**Luiz Morais:** like.

**Thiago Lobo da Silva:** Perdão.

**Gustavo Akira Uekita:** Que que você acha de a gente deixar isso daí como spite pro futuro?

**Thiago Lobo da Silva:** Ah, concordo.

**Luiz Morais:** Boa, boa. Isso mesmo.

**Thiago Lobo da Silva:** О.

**Luiz Morais:** Deixar com SP.

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** Agora eu acho que o custo refaturação vai dar vai ser pouco.

**Gustavo Akira Uekita:** Eh,

  
  

### **00:35:54**

  

**Luiz Morais:** Vou parar dar o

**Gustavo Akira Uekita:** eu eu verifico como um custo médio,

**Luiz Morais:** G.

**Gustavo Akira Uekita:** não é um custo tão baixo, mas também não é um custo alto. Eu acho que é um custo meio médio assim, se você for analisar que teremos que rever fluxo,

**Luiz Morais:** É, o custo maior seria isso.

**Gustavo Akira Uekita:** rever

**Luiz Morais:** Não, não de código mesmo, seja mais de a gente ver e olhar como é que isso fica a observabilidade.

**Gustavo Akira Uekita:** planejamento, é é é um custo maior, é um custo maior propriamente dito de planejamento, observabilidade e continuidade do que realmente um custo de técnico em si, né, se a gente for observar, Porque se for ver, a gente tem uma arquitetura que comporta, mas não necessariamente que a gente tenha um fluxo que comporte no

**Luiz Morais:** E algumas coisas como por exemplo o fluxo lá de que a gente tem hoje de funil

**Gustavo Akira Uekita:** momento.

**Luiz Morais:** muda um pouquinho porque os caminhos é um pouquinho diferente também refatural, ou seja,

**Gustavo Akira Uekita:** E eh tem um custo escondido,

**Luiz Morais:** tem umas mudanças em obterabilidade.

**Gustavo Akira Uekita:** tem um custo escondido de que não é técnico, é um custo mais de negócios e operacional. Eu acho que a gente tem que sempre levar em conta muito risco operacional, um pouco o risco de de observabilidade.

  
  

### **00:37:09**

  

**Gustavo Akira Uekita:** Observabilidade é importante, mas não tanto quanto operacional. Eh, e eu acho que a gente tem que definir algumas diretrizes em relação a isso, que é extremamente interessante a gente colocar como capiz, por exemplo,

**Thiago Lobo da Silva:** Kom.

**Gustavo Akira Uekita:** porque eu percebo que a gente não tem tanta correlação, né, quando a gente tá fazendo uma atividade, por exemplo, eh, é um ganho muito subjetivo às vezes. Por exemplo, as adição da CAF como segundo provedor, não ganha esse objetivo porque tecnicamente você ganha segurança, mas quantos o quanto a segurança se autopaga a longo prazo? O que que você ganhou exatamente? Porque fica muito subjetivo, né? Quando a gente vai colocar em

**Luiz Morais:** depende muito do do do valor que paga pela pelos

**Gustavo Akira Uekita:** números

**Luiz Morais:** dois providers ociosos, né? Você paga um provider só, ele dá um erro para aquele você tem uma perda, aí você tem dois providers, você vai ter menos perdas, você vai jogar um no lugar do outro, mas dependente de contrato, eh,

**Gustavo Akira Uekita:** você paga dois contratos no

**Luiz Morais:** paga dois contratos,

**Gustavo Akira Uekita:** mínimo,

**Luiz Morais:** franquia mínima, essas coisas, é coisa que a gente não consegue avaliar, acho que é questão de fraude lá, né?

  
  

### **00:38:25**

  

**Gustavo Akira Uekita:** Mas, mas são coisas que a gente pode levar em consideração, né? Toda decisão nossa, apesar de ser sermos muito técnicos, né? A gente tem que levar em consideração negócios também, porque querendo ou não, a gente no final só serve para negócios. A gente é um meio de negócio de conseguir os objetivos que precisam, né? seja rediminir custo, seja aumentar conversão, seja diminuir fricção, entre outros objetivos possíveis de negócio,

**Thiago Lobo da Silva:** Sì.

**Gustavo Akira Uekita:** melhorar para operações. Eh, depende muito.

**Luiz Morais:** É o objetivo número um.

**Gustavo Akira Uekita:** Por exemplo, os nossos monitores. Os nossos monitores são muito importantes. Por quê? Porque eles impedem a gente perder muito. Por exemplo, a gente já recup o próprio orquestrador que a gente tem já evitou a gente perder líde 47 leaders, dependendo do fluxo, cara, é 160.000. dependendo do fluxo, por exemplo, autoe equity, por exemplo, o ticket média tá lá entre 40.000, 30.000 com o ticket média de de benefícios tá lá entre os 10.000, 12.000.

  
  

### **00:39:42**

  

**Gustavo Akira Uekita:** Da última vez que eu vi, né? faz um tempo, mas é

**Luiz Morais:** Só se tem algum tem algum dashboard,

**Gustavo Akira Uekita:** extremamente isso são

**Luiz Morais:** alguma alguma doc, não se isso aí.

**Gustavo Akira Uekita:** informações que eu fui te foi garimpando durante os anos. Isso aqui é pura garimpei de alguém.

**Luiz Morais:** Confiei só na cabeça

**Gustavo Akira Uekita:** Fui perguntar para alguém se ele sabia,

**Luiz Morais:** de todo mundo.

**Gustavo Akira Uekita:** ele sabia e eu agradecia o a informação.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Mas é extremamente interessante a gente saber disso para a gente poder mensurar as nossas entregas, tá? Eh, principalmente quando a gente tá falando sobre performance, por exemplo, é extremamente legal a gente saber, por exemplo, se o Luiz entregar a parte da CAF agora pro próximo mapa de pro próximo sprint, né, de desenvolvimento, vai tá lá, olha, fiz isso aqui que trouxe X de ganhos ou X de menos perdas pra empresa, totalizando em possíveis tantos de recuperação ou tantos de não gasto. Isso é muito mais flexível e muito mais impacto, né? Você demonstra mais impacto do que você fala tecnicamente o que você fez. Tecnicamente o que você fez a gente gosta, mas a gente não leva, não é tão levado em consideração quando você fala de performance, porque não é gente que te avalia, né? Isso falando tipo no geral, isso também advoca para você por um mérito, por uma promoção. Isso sempre vai advocar seu a favor. Então é sempre legal a gente saber desses números. Tá bom, pessoal? Uma uma coisa que eu quero fazer nos nossos próximos spikes é a gente colocar em relação a que CPI tá envolvido. É uma coisa interessante pra gente colocar. Beleza? A gente pode discutir isso melhor numa planning ou no próprio no próprio,

**Luiz Morais:** Entrou.

**Gustavo Akira Uekita:** eu esqueci o nome, é aquele lá que a gente faz review da não é sprint, né? Tem print retro retrospectiva.

**Luiz Morais:** É aqui.

**Gustavo Akira Uekita:** Ô, valeu, pessoal. Um bom almoço e um bom dia para vocês.

**Luiz Morais:** Boa. Valeu, pessoal.

**Thiago Lobo da Silva:** Valeu, junto.

**Luiz Morais:** Bom dia,

  
  

### **A transcrição foi encerrada após 00:42:18**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr