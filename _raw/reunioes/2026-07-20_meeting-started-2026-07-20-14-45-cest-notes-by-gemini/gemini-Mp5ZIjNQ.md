# **ð Observações**  

 jul. 20, 2026

## **Reunião em 20 de jul. de 2026 às 14:45 CEST**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?usp=drive_web&tab=t.7aatpdgayxfe) 

  
  

### **Resumo**

Reunião detalhou fluxos de deploy e automações, consolidando a necessidade de 4 ambientes operacionais distintos.  
  
**Configuração de Ambientes**  
Ficou decidida a estrutura de 4 ambientes, divididos entre fluxos de desenvolvimento e rollout produtivo para controle. A padronização permitirá gatilhos de aprovação específicos.  
  
**Automação e Governança**  
Scripts diários garantirão a manutenção das configurações padrão do repositório, mitigando riscos de acesso administrativo. A governança será reforçada futuramente com restrições de acesso ao staging.  
  
**Monitoramento e PII**  
Agentes conectados ao Datadog serão utilizados para detectar PII em logs e automatizar correções. A equipe priorizará o uso desse protocolo para gestão de erros e issues.

  
  

### **Próximas etapas**

  - \[Rafael Leonardo\] Criar Ambientes: Configurar 4 ambientes no projeto de governança para atender aos fluxos de deploy de staging e preview. Alinhar a criação conforme as definições estabelecidas na reunião.
  - \[O grupo\] Gerenciar Acessos: Liberar acessos ao HandFree e ao MCP do Datadog para as desenvolvedoras envolvidas. Assegurar a integração das ferramentas para suporte à automação de correções de PII.

  
  

### **Detalhes**

  - **Configuração de Ambientes de Deploy**: Rafael Leonardo questiona a necessidade de manter dois ambientes distintos para \*staging\* e \*preview\*. Aurelio Saraiva explica que, no fluxo de trabalho padronizado da COT, o processo de construção da imagem dispara dois \*workflows\* em paralelo — um para \*preview\* e outro para \*staging\* —, ambos bloqueados após a \*build\* e exigindo aprovação manual de uma pessoa responsável ([00:00:22](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.kamefwqwu14k)). Essa estrutura é necessária porque permite que a pessoa desenvolvedora decida, ao utilizar uma \*branch\*, como deseja testar o código (seja em \*preview\* ou \*staging\*), sendo que cada ambiente possui seu próprio gatilho de aprovação ([00:02:44](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.pfjflnobkdyl)).
  - **Governança e Restrição de Acesso**: Rafael Leonardo sugere que qualquer \*branch\* poderia realizar \*deploy\* em \*staging\*, desde que houvesse um gatilho de aprovação da liderança. Aurelio Saraiva esclarece que, atualmente, o acesso é liberado para todas as pessoas para evitar problemas operacionais, mas o plano futuro consiste em restringir o acesso ao ambiente de \*staging\* apenas à liderança ([00:02:44](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.pfjflnobkdyl)). Nesse modelo futuro, caso uma pessoa desenvolvedora precise testar em \*staging\*, ela terá que solicitar a liberação do \*deploy\* por parte de alguém em um cargo principal ([00:04:09](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.4sezbfp6jzbg)).
  - **Automação da Criação de Ambientes**: Rafael Leonardo consulta Aurelio Saraiva sobre o método de criação desses ambientes. Aurelio Saraiva confirma que a criação ocorre via repositório e recomenda que essa configuração seja gerenciada pelo projeto de Rafael Leonardo, o que permitiria um controle mais centralizado e padronizado ([00:05:15](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.nzq75zkev2ll)).
  - **Definição da Estrutura de Ambientes**: Após esclarecimentos, Rafael Leonardo e Aurelio Saraiva confirmam a necessidade de quatro ambientes no total: dois voltados para o fluxo de desenvolvimento (um para \*deploy\* de \*branch\* para \*staging\* e outro para \*preview\*) e dois voltados para o fluxo de \*rollout\* produtivo (um para \*staging\* e um para produção, ambos associados à \*branch\* padrão). Ambos concordam que, mesmo sem gatilhos de aprovação em alguns fluxos, a associação de um ambiente específico é fundamental para manter o controle e a organização ([00:06:08](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.ky6c2dx42km4)).
  - **\*\*Ferramentas de \*Enforcement\* de Script\*\***: Aurelio Saraiva apresenta um script que roda diariamente para garantir que as configurações padrão do repositório sejam mantidas, independentemente de quem possua acesso de administrador. O script, que atualmente filtra o projeto Kotlin, pode ser expandido para outros projetos e suporta a configuração de aprovadores e regras adicionais, como a prevenção de \*self-review\* (auto-revisão) e verificações de \*status\*, que podem ser integradas nativamente ([00:07:10](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.y7r8hygdumxg)). Aurelio Saraiva destaca a importância de restringir os nomes dos ambientes para evitar inconsistências, explicando que o \*workflow\* do Kotlin já força a criação automática de ambientes caso não existam no repositório ([00:08:19](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.kh18lpviunze)).
  - **\*\*Automação de Correção de \*Logs\* com PII\*\***: Rafael Leonardo propõe utilizar a tecnologia de agentes de Aurelio Saraiva para automatizar a correção de \*logs\* que contêm Informações de Identificação Pessoal (PII). A estratégia envolve conectar um agente ao Datadog via \*Model Context Protocol\*, permitindo que o agente monitore os fluxos de \*logs\*, detecte automaticamente a presença de PII e crie um \*Pull Request\* para atualizar o processador do OpenTelemetry, suprimindo assim os dados sensíveis ([00:10:12](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.r0npztgvpwnj)).
  - **Integração com Datadog para Gestão de Erros**: Aurelio Saraiva compartilha que planeja usar o \*Model Context Protocol\* do Datadog para buscar erros nas aplicações, abrir \*issues\* automaticamente e facilitar o refinamento e a correção dos problemas identificados. Rafael Leonardo incentiva a equipe a buscar suporte com as pessoas responsáveis pelo acesso ao Datadog, confirmando que uma reunião sobre este tópico já estava sendo organizada para ocorrer naquela mesma semana ([00:11:25](https://docs.google.com/document/d/1xKpuvROMquCoEhYCuX_LgWbhLnhqI3acPz0Mp5ZIjNQ/edit?ouid=108913238464406425154#heading=h.s59w34e335co)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=UKDKC244LCrTjMzuNlY0DxIWOBABMgUIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 20, 2026

## **Reunião em 20 de jul. de 2026 às 14:45 CEST - Transcrição**

### **00:00:22**

  

**Rafael Leonardo:** E aí, bom dia,

**Aurelio Saraiva:** E aí, Rafa? Beleza?

**Rafael Leonardo:** e você?

**Aurelio Saraiva:** Rapidinho aqui a gente já resolve já c minutinho.

**Rafael Leonardo:** Boa,

**Aurelio Saraiva:** Diz

**Rafael Leonardo:** mano,

**Aurelio Saraiva:** aí

**Rafael Leonardo:** eu não entendi eh porque a gente precisa de dois envolvements diferentes para stag.

**Aurelio Saraiva:** porque são um para preview e um para stage,

**Rafael Leonardo:** Mas por que que eu precisaria de envoirs diferentes para eles?

**Aurelio Saraiva:** tá? Deixa eu te mostrar aqui que fica mais prático para te mostrar.

**Rafael Leonardo:** Tipo, por que não sta eh rodando em branches diferentes, manja?

**Aurelio Saraiva:** Não tem que ser, tem que ser a mesma branch, cara. Outra vez que a gente abre a nova branch, cara, é só prestage. Isso dá um uma bagunça.

**Rafael Leonardo:** Eu

**Aurelio Saraiva:** Pera aí, deixa eu ver. Tá. Nossa, tá bem ruim aqui, hein?

**Rafael Leonardo:** dou um zoom aqui,

**Aurelio Saraiva:** Não tem nenhum aqui.

**Rafael Leonardo:** tá tranquilo.

**Aurelio Saraiva:** Nossa, cagou aí todo. Ah, cara, nem vai aparecer aqui.

  
  

### **00:01:28**

  

**Aurelio Saraiva:** Mas é não. Tá. O que que acontece? Tá, deixa eu só explicar aqui. Quando a todas as aplicações COT tá no no workflow padronizado,

**Rafael Leonardo:** Угуm.

**Aurelio Saraiva:** o que que acontece? elas rodam o build da imagem, tá? Aí quando roda o build da imagem, ela dispara dois workflow em paralelo, tá? Um para deploy em preview e outro para deploy em stage, tá? São tudo ao mesmo tempo. Então eu abro as duas ali, eu coloco um um porque o seguinte, tá? Eh, por padrão, né? Eu tenho dois dois environment para cada uma delas. por padrão, todas elas elas precisam de aprovação para poder ser deploiada. Então assim, não é aquela automática, tá? Tanto stage quanto previa, elas ficam bloqueadas, tá? Logo após o build da imagem. Eh, e aí o desenvolvedor, ele que vai tomar uma decisão. Olha só, não, eu quero fazer o deploy de preview ou eu quero fazer o deploy de stage.

  
  

### **00:02:44**

  

**Aurelio Saraiva:** Ele pega aquela branch e ela ele decide como que ele quer testar ela, se ele vai testar isso em preview ou se vai testar em stage. E aí cada uma delas aí tem o seu próprio gator de aprovação. Então, por isso que eu preciso de um um environment para cada uma dos ambientes. E o acontece, eu mando diretamente a brinch para stage e diretamente a branch para preview, tá? E é assim que o nosso, os workflow funcionam funcionam hoje, tá?

**Rafael Leonardo:** Tá. Isso

**Aurelio Saraiva:** Não, a partir não não a partir de uma branch de stage, porque a partir de uma branch de stage teoricamente e você estaria me dizendo que eu posso colocar 10

**Rafael Leonardo:** é

**Aurelio Saraiva:** perras diferentes numa única branch e mandar prestage e é justamente o que a gente não quer no futuro.

**Rafael Leonardo:** tá. Eh, eu tinha entendido uma parada um pouco diferente, aquele aquele aquela action de governança, assumi algumas coisas que traz um pouco mais de segurança nesse fluxo de takeover, de branches em relação a stagione. É, cara, eu essencialmente eh permitiria que qualquer branch fizesse deploying staging, mas eu teria obrigatoriamente um gate de aprovação de eh leadership para que esse deployment rodasse. Eh, que é como tava na na DR, essencialmente a gente ia continuar permitindo,

  
  

### **00:04:09**

  

**Aurelio Saraiva:** E isso,

**Rafael Leonardo:** mas com aprovação diferenciada.

**Aurelio Saraiva:** mas assim, é temporário, tá? Porque assim, eh, por enquanto o eu vou te mostrar aqui, tá? Que perto, você tá conseguindo ver aí na minha tela minúscula,

**Rafael Leonardo:** Tô, tô. Eu dei um zoom aqui, tá

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** funcionando

**Aurelio Saraiva:** OK, eu tenho dois dois environment aqui que estão sendo criados automaticamente, tá? Em projeto Cot por padrão,

**Rafael Leonardo:** aí,

**Aurelio Saraiva:** eu tô colocando para technology aqui,

**Rafael Leonardo:** meu truta, tá feito.

**Aurelio Saraiva:** tá? Para para cada um deles, tá? Eh, tanto para stage também, tá? Mas a ideia é quando a gente tiver o ambiente de preview funcionando, isso aqui eu vou trocar de produto technology para leadership, ou seja, teoricamente eu vou bloquear todo todo o environment, né, de para deploy stage, né, ele vai est restrito a somente a liderança. Então assim, imagine só o um devi, eh, criou um perry, né, e ele quer testar em stage, tá? Ele quer testar, ele não quer testar em preview porque ele tem uma justificativa muito boa lá.

  
  

### **00:05:15**

  

**Aurelio Saraiva:** Ele por si só, ele não tem permissão para fazer isso. Ele vai ter que falar com, ele vai ter que falar com, sei lá, com spec, sei lá,

**Rafael Leonardo:** Tá.

**Aurelio Saraiva:** algum principal. E aí esse principal vai ter que ir lá e liberar o preview do ou liberar o o deploying stage, né? Eh, mediante aquele aquele environment, né?

**Rafael Leonardo:** Tá.

**Aurelio Saraiva:** Então assim,

**Rafael Leonardo:** Nesse caso,

**Aurelio Saraiva:** por padrão hoje,

**Rafael Leonardo:** então, a gente

**Aurelio Saraiva:** por padrão hoje tá liberado para todo mundo porque eu não consigo bloquear hoje, porque se eu bloquear hoje eu gero problema na operacional,

**Rafael Leonardo:** tá não, tudo bem. Eh, nesse caso,

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** então, só eh outra dúvida, como é que você tá criando esses environments?

**Aurelio Saraiva:** Ah, via. Ah, get

**Rafael Leonardo:** Tá. Isso, isso poderia est no no

**Aurelio Saraiva:** Isso, isso deveria estar naquele projeto seu lá, tá? Depois, tá?

**Rafael Leonardo:** tá não,

**Aurelio Saraiva:** Isso dá para controlar lá lá,

**Rafael Leonardo:** belê.

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** Eh, tá.

  
  

### **00:06:08**

  

**Rafael Leonardo:** Então, no final das contas,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** a gente vai precisar de quatro environments, né?

**Aurelio Saraiva:** eh,

**Rafael Leonardo:** Quatro.

**Aurelio Saraiva:** quatro.

**Rafael Leonardo:** O deploy branch to staging, deploy branch to preview para fluxo de desenvolvimento,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** um de staging para fluxo de channel de branch default e um de produção para fluxo de branch default.

**Aurelio Saraiva:** Ah, não, mas por que que eu preciso de um envement para para? Eu vou ter gate de de aprovação ou você quer só criar um envement só para só para

**Rafael Leonardo:** Cara, sem gate.

**Aurelio Saraiva:** ter só para ter associado sempre no os vínculos mesmo que eu não tenha Ah,

**Rafael Leonardo:** Exatamente.

**Aurelio Saraiva:** não. Beleza, aí sim.

**Rafael Leonardo:** Então são quatro,

**Aurelio Saraiva:** Tá.

**Rafael Leonardo:** dois de desenvolvimento, dois de, enfim, fluxo de rollout produtivo. Eh,

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** e beleza. É isso. Fechou. Já tenho que eu precisava para ajustar Action.

**Aurelio Saraiva:** Tá. Ó, o que eu tenho é esse aqui, tá vendo, ó? Ele roda um ele roda o script, ele roda todo dia, tá?

  
  

### **00:07:10**

  

**Aurelio Saraiva:** Vai garantir mesmo que alguém com acesso admin ao repositório, ele vai lá e mantenha as configurações padrão, tá? Eh, e aí eu tenho configurado aqui,

**Rafael Leonardo:** Ja.

**Aurelio Saraiva:** ó, script forcement. Ah, onde que eu coloquei a config aqui. Eh, não, não é isso aqui não.

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** Oxe. Ah, fig. Ah, tá aqui. Eh, aí, por exemplo, ele tá filtrando só o projeto Cotlin hoje, né? Mas é um negócio que a gente poderia paralizar para todo mundo depois. Eh,

**Rafael Leonardo:** Mhm.

**Aurelio Saraiva:** e aqui eu coloco quem que é os aprovadores, tá?

**Rafael Leonardo:** Salve cachorro. Terminei.

**Aurelio Saraiva:** Então,

**Rafael Leonardo:** Foi, foi um gente

**Aurelio Saraiva:** é muito bom. Salve cachorro. Terminei.

**Rafael Leonardo:** aqui.

**Aurelio Saraiva:** Ah, e aí eu tenho configurações aqui, tá? Então eu poderia botar mais configurações aqui, tipo, eh, eh, outras configurações de vários aqui, tá?

**Rafael Leonardo:** Tá, tipo, ah, prevent self review, essas paradas que

  
  

### **00:08:19**

  

**Aurelio Saraiva:** É, é que self review, isso tá no Ah,

**Rafael Leonardo:** que é,

**Aurelio Saraiva:** o se rev também tem no preview. Isso também tem. Daria para colocar

**Rafael Leonardo:** tem também tem record status check para environment,

**Aurelio Saraiva:** aí.

**Rafael Leonardo:** tem p\*\*\*\*, tem umas parafernadas que dá para colocar

**Aurelio Saraiva:** Sim, mas eu tô usando isso aqui hoje, tá? Então,

**Rafael Leonardo:** aí

**Aurelio Saraiva:** mas isso aqui, cara, é algo que não precisa estar aqui, tá? Isso pode depois tá lá no no outro lá, porque isso aí é é gerenciado por lá nativamente, né?

**Rafael Leonardo:** Uhum.

**Aurelio Saraiva:** Tá.

**Rafael Leonardo:** Fechou. Então, tá tranquilo.

**Aurelio Saraiva:** E

**Rafael Leonardo:** Só, só queria confirmar que são quatro mesmo ou sei lá, eu não tava com uma coisa sobrescrevendo outra, então são quatro.

**Aurelio Saraiva:** Uhum.

**Rafael Leonardo:** São quatro. Eu vou criar lá. Aí, tá tudo certo.

**Aurelio Saraiva:** Não. Então, legal, porque eu acho que vale talvez colocar um, sabe? É, e restringir, sabe? Porque cada um começa a criar com um nome diferente aí e aí a gentea e a gente não consegue controlar corretamente, tá?

  
  

### **00:09:11**

  

**Aurelio Saraiva:** No workflow do Cotlin,

**Rafael Leonardo:** Boa.

**Aurelio Saraiva:** tá? Eu não dei opção pra pessoa editar. Eh, é assim, cara, é aquele aquele environment e ele tem que existir no R.

**Rafael Leonardo:** Tá

**Aurelio Saraiva:** Se não existe no Rle, eh, eu vou criar automaticamente e vou enforçar, tá?

**Rafael Leonardo:** boa. Fechou. Eh, te mandei o link do Hul que eu tô usando, que eu tô usando para soltar esses rolê de áudio quando eles terminam alguma coisa. É que no seu caso eles não vão parar de falar, né? Então, enfim,

**Aurelio Saraiva:** Não tem um monte aqui rolando aqui,

**Rafael Leonardo:** é melhor que não

**Aurelio Saraiva:** mas é melhor é melhor que não fale,

**Rafael Leonardo:** fale.

**Aurelio Saraiva:** ô tô o projetinho lá do botezinho lá ali. tá fazendo os testes, tá funcionando legal,

**Rafael Leonardo:** Pois é.

**Aurelio Saraiva:** cara.

**Rafael Leonardo:** E e eu até pedi para uma galera do

**Aurelio Saraiva:** Mudar o mudar os modelos ali assim, botar uns modelos mais novo,

**Rafael Leonardo:** time,

**Aurelio Saraiva:** porque ele tá sugerindo umas uma umas lives ali

**Rafael Leonardo:** aí é f\*\*\*. Aí é f\*\*\*.

  
  

### **00:10:12**

  

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** antigas.

**Rafael Leonardo:** até pedi pra galera do time te procurar porque, putz, tem dois projetos que a gente queria automatizar code review e atualização que, putz, iam se beneficiar muito daquilo, cara.

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** Essencialmente a gente apoia muito com PII ainda, eh, porque a galera tá logando PII,

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** a gente toda hora tem que ficar mexendo lá na pollice do do na pollice do Open Telemetry, eh, na, enfim, no processor que no custom processor que a gente subiu. E aí o que eu comentei pra galera foi: "Mano, pega o projeto de agentes do Aurélio, o H Street, eh, cara, pega um agente pl pega um modelo, pluga no, cria um agente, pluga no Data Dog VMCP, eh, vai olhando stream de log, sei lá, semliado, eh, pets de n logs,

**Aurelio Saraiva:** Mm.

**Rafael Leonardo:** achou um pii cria um PR automaticamente editando a a o processor para suprimir aquele pi, cara.

**Aurelio Saraiva:** Oh.

**Rafael Leonardo:** É porque às vezes passa um pattern no outro e aí dá para ir fazendo esse esquema de putz,

**Aurelio Saraiva:** Sim,

**Rafael Leonardo:** o a gente avalia, se ele achou um piaai ali, ele só suprime.

  
  

### **00:11:25**

  

**Aurelio Saraiva:** pô, eu tava falando isso aí com Zanon depois que você saiu para almoçar ali na na sexta-feira, né, de que eu tava pensando em usar o MCP do data Dog no Git Hebbeck, né, nas aplicações para buscar o log nas aplicações em busca de erros, tá? Não necessariamente que tá indo em busca de erros, né? E para cada erro abri uma issue e aí o próprio processo entra no refinamento e correção do erro que que foi no datadog ali, né?

**Rafael Leonardo:** Por

**Aurelio Saraiva:** coisa nesse tipo abrir mao, só que aí os alunos tinham comentado que o datadock abrir abriia iso automaticamente também teria feature para

**Rafael Leonardo:** Aí, meu truta, tá certo.

**Aurelio Saraiva:** isso.

**Rafael Leonardo:** É, ele poderia poderia

**Aurelio Saraiva:** Eh, algumas feit, mas eu acho da hora. Eu eu curto a

**Rafael Leonardo:** boa. Então, cara, assim,

**Aurelio Saraiva:** ideia

**Rafael Leonardo:** vão vão te procurar para isso. Eh, se ajuda as meninas com acesso ao handsfe, elas te ajudam com acesso ao MCP do datadog.

**Aurelio Saraiva:** l fechou. Eu acho que elas marcaram uma reunião já.

**Rafael Leonardo:** Ah,

**Aurelio Saraiva:** Eu só essa semana já.

**Rafael Leonardo:** boa, fechou.

**Aurelio Saraiva:** Fechou.

**Rafael Leonardo:** Mano,

**Aurelio Saraiva:** Então vou lá.

**Rafael Leonardo:** então é isso. Valeu. Pronto.

**Aurelio Saraiva:** Valeu aí. Mais uma. Tá feita aí.

  
  

### **A transcrição foi encerrada após 00:12:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr