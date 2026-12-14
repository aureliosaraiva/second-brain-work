# **ð Observações**  

 ago. 19, 2026

## **\[Trust\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=cWhtbzN0cXVrOGZmdGhwaG4zbWZiN2FwcXRfMjAyNjA4MTlUMTczMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?usp=drive_web&tab=t.apofzx26lp7j) 

  
  

### **Resumo**

Reunião focada em otimizações arquiteturais e melhorias de produtividade para o desenvolvimento de fluxos digitais.  
  
**Refatoração da orquestração sistêmica**  
A equipe decidiu priorizar a refatoração da orquestração por domínio. Essa mudança isola falhas em biometria e documentoscopia, aumentando a disponibilidade da arquitetura.  
  
**Otimização de componentes técnicos**  
O time debateu a externalização de dependências para melhorar pacotes. Adicionalmente, avaliou a transição para um novo kit de desenvolvimento de software unificado.  
  
**Melhorias no fluxo operacional**  
Implementaram-se simuladores de políticas para avançar protótipos front-end. Adicionalmente, buscou-se alinhar a geração de arquivos em formato de documento portátil para resolver erros.

  
  

### **Próximas etapas**

  - \[O grupo\] Discutir orquestração: Negociar com a equipe de orquestração os trade-offs e decisões de design atuais.
  - \[O grupo\] Refatorar orquestração: Dividir a orquestração por domínios de biometria e documentoscopia, estendendo a funcionalidade para a captura.
  - \[O grupo\] Otimizar setup: Ajustar o carregamento do kit de desenvolvimento de software para aumentar a tolerância a falhas durante a inicialização.
  - \[Guilherme Malinski\] Organizar épicos: Criar e preparar as novas iniciativas no quadro de gestão de tarefas da equipe.
  - \[Guilherme Malinski, Erika Miwa Takahama\] Documentar regras: Detalhar os requisitos de aceitação para documentos de residência conforme definido pela equipe de formalização.
  - \[O grupo\] Revisar código: Realizar a análise das solicitações de pull assim que as credenciais de produção forem liberadas.
  - \[Gustavo Akira Uekita\] Avaliar mobile: Identificar pontos de aprimoramento nas implementações enviadas pela equipe de dispositivos móveis.
  - \[Luiz Morais\] Separar Políticas: Realizar a separação das políticas de biometria e documentoscopia.
  - \[Guilherme Malinski\] Cadastrar Variáveis: Garantir o cadastro das variáveis necessárias no sistema Decisa para a construção do endpoint da nova arquitetura.
  - \[Gustavo Akira Uekita, Luiz Morais\] Criar Mocks: Desenvolver mocks para a criação de atividades visando viabilizar testes no backoffice de biometria e documentoscopia.
  - \[Guilherme Malinski\] Criar Épico: Criar o épico no Jira contendo as tarefas técnicas e o mapeamento de ganhos discutidos.
  - \[Guilherme Malinski\] Agendar Reunião: Agendar uma reunião recorrente semanal para rituais de refino técnico e de negócio.

  
  

### **Detalhes**

  - **Desempenho do pipeline de CI/CD do Customer Journey**: O time discutiu a lentidão excessiva no processo de integração e entrega contínua do Customer Journey, com Luiz Morais apontando que o tempo de espera chega a meia hora para pequenas ações, o que prejudica a produtividade dos desenvolvedores. A causa principal identificada é a falta de cache para dependências, forçando recarregamentos constantes, somada às complexidades inerentes ao uso de um monorepo. Luiz Morais sugeriu que a implementação de cache poderia reduzir significativamente esse tempo, embora Gustavo Akira Uekita tenha ressaltado que soluções definitivas precisam ser debatidas com o time de orquestração para avaliar os custos e benefícios dessa estratégia em comparação com as necessidades atuais de versionamento ([00:00:00](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.lncxviqt64t)).
  - **Utilização de inteligência artificial para produtividade**: O grupo conversou sobre a percepção de que as ferramentas de inteligência artificial têm se tornado um suporte valioso para a produtividade diária, em vez de uma ameaça ao trabalho de desenvolvimento. Guilherme Malinski relatou que utilizou a tecnologia para realizar um event storming e estruturar fluxos no Miro, reduzindo drasticamente o tempo necessário para essas tarefas manuais, enquanto Luiz Morais observou que tais ferramentas ajudam a equilibrar a demanda de trabalho, permitindo que as empresas absorvam mais projetos e lancem novos serviços sem a necessidade de expansão imediata da equipe ([00:07:29](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.73nhddufzlxe)).
  - **Necessidade de refatoração da orquestração por domínio**: O time identificou um problema de acoplamento na arquitetura atual, onde a orquestração não diferencia produtos dentro do mesmo fornecedor. Luiz Morais explicou que, hoje, uma falha na biometria de um fornecedor como o Serasa faz com que o sistema considere todo o fornecedor indisponível, impactando indevidamente a documentoscopia. O consenso foi a necessidade de priorizar uma refatoração para separar a orquestração por domínio, garantindo que falhas em biometria não bloqueiem o fluxo de documentoscopia e vice-versa, o que trará ganhos de disponibilidade e eficiência para a nova arquitetura ([00:09:36](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.4gibkcl3ez2u)).
  - **Refatoração do setup do SDK**: Foi discutida a arquitetura atual, na qual o Software Development Kit (SDK) é inicializado automaticamente no início do fluxo ("setup"), o que gera dependência desnecessária e falhas caso o fornecedor esteja fora do ar. Luiz Morais propôs que o setup seja movido para o momento em que o usuário seleciona o método de captura, otimizando o carregamento e aumentando a tolerância a falhas. Embora Henrique Luiz Sousa tenha alertado que o carregamento tardio poderia aumentar o tempo de espera na tela de loading, a equipe concordou que esta mudança é benéfica para a jornada de captura digital ([00:18:56](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.ufkxwswh8zqs)).
  - **Externalização de dependências dos micro frontends**: O time debateu a ideia de externalizar as dependências dos micro frontends para reduzir o tamanho dos pacotes (bundles) e melhorar o desempenho. Luiz Morais explicou que essa medida complementa a refatoração do setup do SDK, pois permitiria um uso mais eficiente do cache da rede de distribuição de conteúdo (CDN) e tempos de carregamento reduzidos. Ficou decidido que essa iniciativa deve ser tratada como um estudo técnico (spike) para avaliação futura, sem interferir nas prioridades imediatas ([00:22:59](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.24usm1v55ol)).
  - **Regras para documentos de residência de terceiros**: Guilherme Malinski levantou a necessidade de detalhar as regras para documentos de residência que estão em nome de terceiros, já que a equipe de formalização exige comprovação da união nesses casos. A equipe reconheceu que essa melhoria deve ser implementada como uma solução de plataforma, garantindo que o componente consiga lidar com a complexidade adicional desses cenários de forma padronizada ([00:27:16](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.lrgi4rk1ej11)).
  - **Status da implementação do OCR**: Thiago Lobo da Silva informou que a implementação do reconhecimento óptico de caracteres (OCR) para o fluxo do Serasa está na fase final, com as tarefas sendo concluídas. Devido à complexidade do pull request e ao impacto no fluxo de ingestão de documentos, o time optou por dividir o trabalho e realizar o deploy com cautela no início da próxima semana, focando intensamente no monitoramento do ambiente para evitar reversões de emergência ([00:31:14](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.y3tbx5p3x0fq)).
  - **Integração do SDK da Único para recuperação de conta**: Gustavo Akira Uekita detalhou os bloqueios para a integração do SDK da Único, que incluem a dependência de liberação de credenciais de produção pelo fornecedor, ajustes nas políticas e revisões pelo time de mobile. O time decidiu manter o progresso de desenvolvimento e, enquanto aguarda os desbloqueios externos, planeja seguir com outras atividades para não travar a entrega de valor ([00:33:21](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.ojoy64l37mm5)).
  - **Pesquisa sobre a atualização para o SDK Unificado**: Foi discutido o plano de atualizar para o "SDK Unificado", que reúne biometria e documentoscopia em um único pacote, substituindo a versão atual que não recebe mais suporte. Henrique Luiz Sousa esclareceu que esta não é uma tarefa urgente, permitindo que a equipe realize uma investigação técnica prévia para mapear os ganhos reais de conversão e experiência, comparando os dados atuais com a base de referência do fluxo web ([00:37:35](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.g143itiaa22b)).
  - **Paralelização de tarefas via mocks de políticas**: Para contornar a dependência de finalização de políticas para o desenvolvimento do front-end e das atividades de backoffice, a equipe decidiu criar respostas simuladas (mocks). Henrique Luiz Sousa confirmou que, como o formato de retorno das políticas já é conhecido, essa abordagem permitirá que o time avance com os protótipos e testes sem esperar a conclusão da parte de infraestrutura ([00:43:42](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.ma5y4bl17fr9)).
  - **Melhorias na geração de documentos (PDFs) no Crivo**: Gustavo Akira Uekita explicou que, atualmente, erros de "404 Not Found" ocorrem no backoffice porque a biometria e a documentoscopia não são tratadas como políticas isoladas pelo sistema de Crivo. A separação dessas políticas permitirá que PDFs específicos sejam gerados e consultados corretamente, resolvendo os erros de visualização e tornando o sistema a fonte da verdade sobre os resultados das análises, o que é um requisito crítico para o time de Trust ([00:45:28](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.nxy6iaoc9rz8)).
  - **Organização de rituais e gestão de agenda**: Guilherme Malinski abordou a dificuldade em agendar reuniões recorrentes para rituais como refinamento de histórias e apresentações técnicas devido à falta de visibilidade nas agendas dos demais. A equipe discutiu formas de gerenciar o compartilhamento de horários e Guilherme Malinski planeja estabelecer uma agenda fixa semanal, intercalada com o planejamento, para garantir que as apresentações de novas tarefas e refinamentos técnicos ocorram de forma organizada e previsível ([00:52:57](https://docs.google.com/document/d/1bItfllIyIa7wIMCJIv3TZvIxOm2snInqHT05eLOjuWs/edit?ouid=108913238464406425154#heading=h.r74tx7bzccac)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ZXkJSAfvsl1ctw01DA-yDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 19, 2026

## **\[Trust\] Planning - Transcrição**

### **00:00:00**

  

**Gustavo Akira Uekita:** M.

**Luiz Morais:** E aí, Kira? Tudo joia?

**Gustavo Akira Uekita:** Pá, beleza, Luiz, tranquilo.

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Boa. Coloque um comentário lá no seu pé. Não sei.

**Luiz Morais:** Ah, então já já respondi já e já mandei um PR ô comit, mas eu também que tá faltando evidências. Vou tô subindo localmente para dar uns prints aqui.

**Gustavo Akira Uekita:** Hum. Boa. É, eu ia falar disso

**Luiz Morais:** Mas eu não vou mais apertar em update aqui que a gente

**Gustavo Akira Uekita:** também.

**Luiz Morais:** aperta em update, aí fica meia hora processando. Aí os revisores fica aguardando processando.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Daqui a pouco alguém manda o PR, aí fica de novo. tudo de novo.

**Gustavo Akira Uekita:** 400 anos esperando o a questão de update de da

**Luiz Morais:** Eu até olhei umas formas aqui de reduzir,

**Gustavo Akira Uekita:** master.

**Luiz Morais:** mas tem uns cash, tem algumas opções aqui, mas não seria tranquilo, ideal. Talvez isso vá para tr. Eu disse vou jogar,

**Gustavo Akira Uekita:** Eh,

  
  

### **00:03:50**

  

**Luiz Morais:** vou atrasar aqui a

**Gustavo Akira Uekita:** ah, não.

**Luiz Morais:** certa.

**Gustavo Akira Uekita:** Sim. Tem que conversar melhor com o time de orquestration pra gente ver os tradeoffs em relação a isso.

**Guilherme Malinski:** E aí, galera?

**Luiz Morais:** Opa,

**Gustavo Akira Uekita:** Pug.

**Luiz Morais:** beleza.

**Guilherme Malinski:** em vocês.

**Luiz Morais:** Tudo bom?

**Gustavo Akira Uekita:** Bom,

**Luiz Morais:** Tudo bom. Mas pelo que eu vi,

**Guilherme Malinski:** Oh.

**Luiz Morais:** ele não está usando cash para dependências. Aí toda vez ele recarrega todas as dependências.

**Gustavo Akira Uekita:** não, não usa

**Luiz Morais:** Já vai ser uma melhoria boa. Até joguei um draft aqui,

**Gustavo Akira Uekita:** mais.

**Luiz Morais:** mas tinha uns tradeofs. Vou jogou deixar lado para colocar na certa no atrasado. Pois não resolverem,

**Guilherme Malinski:** M.

**Gustavo Akira Uekita:** Ah, sim. Depois, depois dá uma olhada nisso, mas tipo,

**Luiz Morais:** resolvo.

**Gustavo Akira Uekita:** foca em entregar certo primeiro, terminar o que tem que terminar e a gente pode dar uma olhada um pouco com mais calma. Importante que nossos nossos witch estão lá,

  
  

### **00:04:48**

  

**Luiz Morais:** É, estão falando,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Gu, que o A CD do customer journey tá demorando meia

**Guilherme Malinski:** M.

**Luiz Morais:** hora para qualquer actionzinha, cara. PR aí é meia hora para você esperar ficar verdinho. Aí se alguém faz uma sugestão, se você manda no convite, mais meia hora. Aí se alguém faz um M no meio tempo você tem que fazer rebase mais meia hora.

**Erika Miwa Takahama:** M.

**Luiz Morais:** Aí tá meio puxado, mas a gente vai vendo isso aí em paralelo.

**Gustavo Akira Uekita:** E subir as coisas em stage é uma luta, hein?

**Guilherme Malinski:** Mas por que que tá tão demorado esse processo?

**Luiz Morais:** É porque ele é são são todos os microfrontends que ficam lá, né? Contracts o da gente, vários. E aí ele não tá usando cash nenhum, ele tá toda vez ele a gente manda um PR aqui para nós, ele vai lá e baixa até as dependências de outros caras lá e tudo. faz umas melhorias esse

**Guilherme Malinski:** Entendi.

**Luiz Morais:** dia

**Gustavo Akira Uekita:** Esse é o tradeof também de ter uma um monorp, né, quando você pensa que tudo vai est junto e principalmente que a gente já teve muito muito problema com a questão de subir as coisas em stagem, daqui a pouquinho uma coisa fica desatualizada, você vai ter problema de versão.

  
  

### **00:06:07**

  

**Gustavo Akira Uekita:** É, tem os tradeofice de ter um

**Luiz Morais:** ainda daqui a 5 anos,

**Gustavo Akira Uekita:** mono

**Luiz Morais:** mas aí acho que dá para fazer outras estratégias, só que o custo agora não compensa, tem que ir mitigando conforme a evolução, né? Não, custo foi muito alto e aí vai ficando moroso,

**Gustavo Akira Uekita:** exato.

**Luiz Morais:** muito lento. Mas agora acho que um caszinho já ajuda deploy de meia hora ficar pelo menos 15 minutos.

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** E aí, Tiago.

**Gustavo Akira Uekita:** pelo menos do mono ainda tem um jeito.

**Luiz Morais:** Opa.

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** S

**Gustavo Akira Uekita:** app é 30 minutos para você baixar, dar um barra releas. Não tem muito o que fazer não, porque você builda o aplicativo inteiro. Tem que mudar o aplicativo inteiro.

**Thiago Lobo da Silva:** Ah.

**Luiz Morais:** Será que o Henrique vai entrar? Quanto ele entra, deixa eu puxar um assunto aqui. Nunca mais o pessoal, o pessoal tá diminuindo aquela aquela aquele hype, né? Ah, aí ela vai substituir os Devs WX, todo mundo tá mudando mais essa visão, né?

  
  

### **00:07:29**

  

**Gustavo Akira Uekita:** Uhum. Graças a

**Luiz Morais:** Eu acho que realmente, graças a Deus, eu acho que realmente melhorou a produtividade,

**Gustavo Akira Uekita:** Deus.

**Luiz Morais:** tava a média assim, o dobro, né? Mas toda a empresa tinha muita demanda que ela não conseguia absorver, né? E aí eu acho que as empresas que tinham crises financeiras aproveitaram para enxugar o financeiro, mas aquelas que não tinha problema financeiro aproveitaram tanto para absolver as demandas e melhoria de qualidade, como também aproveitar a oportunidade de lançar novos produtos e serviços que elas era uma oportunidade que ela não tinha força, né, mão de obra. E acho que com isso aí equilibrou mais, por isso que não se concretizou algumas previsões, tá?

**Guilherme Malinski:** É, de 100 trampos. Antigamente você fazia, sei lá, cinco, né? Hoje você consegue fazer 20,

**Luiz Morais:** Eh,

**Guilherme Malinski:** 30 ali dividindo o escopo com todo mundo,

**Luiz Morais:** eh,

**Guilherme Malinski:** né? Então isso que você falou, vira uma ferramenta, eu acho. Eu enxergo assim, é uma ferramenta que ajuda na improdutividade,

**Luiz Morais:** Eh

**Guilherme Malinski:** né?

  
  

### **00:08:24**

  

**Guilherme Malinski:** Tanto para dev, para mim, mano, eu montei um event storm aqui de fluxo só com a, mano. Eu mandei ele fazer lá, ele a sugestão da Érica que a Érica me deu, mandei ele ler as anotação da agenda, fazer os fluxos lá e aí, tipo, as coisas que eu vi que ele não tinha colocado, eu mandava ele pôr, aí ele falava: "Ah, é mesmo, tu tem essa parte aqui". Aí ele colocava: "Mano,

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** eu ia demorar uma umas duas horas para fazer sozinho no Miro isso, sabe? Se fosse fazer manual ali é muito ruim". Então eu também sinto mesmo que você. Virou uma ferramenta aí paraa produtividade do dia a dia aí.

**Luiz Morais:** Ne.

**Guilherme Malinski:** E aí? Bora então. Ora,

**Luiz Morais:** Bora.

**Guilherme Malinski:** deixa eu compartilhar a tela aqui. Boa. Então, estamos aqui na terceira semana de agosto, quarta-feira. E aí a gente tá assim, a gente tá fazendo a criação das telas da certa aqui, que é o o que o Luiz tá puxando. E aí Luiz, a previsão da gente finalizar todo o escopo dessa desse épico aqui é até quando?

  
  

### **00:09:36**

  

**Luiz Morais:** A gente, tô esperando os deplo para resumir, para encurtar a conversa. Eu acho que em produção, meta até o final da semana, a gente já tá com isso aí em

**Guilherme Malinski:** Boa.

**Luiz Morais:** produção.

**Guilherme Malinski:** Então, vou esticar ele aqui. Já vou começar a organizar aqui as próximas

**Luiz Morais:** Ag, agora tem uns porén, tá? E por exemplo, a questão da orquestração de de provider de captura. Eu até tinha colocado um card aqui, mas comecei a olhar. E aí vale transformar isso no spike ou no épico, porque a gente já tá com acoplamento entre eh essa orquestração biometria e documentoscopia, ou seja, se um SDK eh dá problema em um eh considera o outro insudável. E pra gente estender isso paraa captura, tem mais um esforço de cobertura de ponto de falha pra gente reduzir esse acoplamento, senão a gente vai ficar cada vez mais acoplados aí. E aí qualquer problema lá na como é que se diz? Na análise de um provedor pode colocar indisponibilidades em outro e causar transtornos necessários. é melhor não avançar assim com esse acoplamento todo e parar logo, dar logo uma refaturada nisso. Inclusive pode ser eh já uma pauta pra gente discutir aqui, seria uma refatoração eh na verdade a melhoria na orquestação de provide para separar a orquestação pro domínio, biometria daoscopia, além de estender para captura.

  
  

### **00:11:08**

  

**Luiz Morais:** Não tem nada aí no no bo não, né?

**Guilherme Malinski:** Não,

**Luiz Morais:** Sobre

**Guilherme Malinski:** disso não. E aí uma dúvida, ô Luiz, eu não entendi ainda hoje.

**Luiz Morais:** isso.

**Guilherme Malinski:** Não tá separado orquestração em biometria e documentoscopia. Não entendi ainda. O que que precisa ajustar?

**Luiz Morais:** Ele tá considerando, por exemplo, se o Serasa der problema para ponte de biometria, ele considera a ceraza todo não saudável. E aí pode fazer fallback, vai fazer quando a gente colocar, se a gente colocar assim captura também sem fazer refatoração para documentoscopia. Ou seja, ele tá misturando algumas coisas aí.

**Gustavo Akira Uekita:** Só complementando, eh, basicamente o que que acontece hoje? a gente tem um conceito chamado vendor, que é basicamente o fornecedor. a gente não faz diferenciação por produto dentro do fornecedor. Ou seja, o que o Luiz explicou, a biometria dando problema, a gente considera erros no Serasa. Então, se tiver erros no Serasa, então a gente considera todo serasa como dando erro. Então isso impacta documentoscopia também, ou seja, isso que é o acoplamento entre outros dois.

  
  

### **00:12:21**

  

**Gustavo Akira Uekita:** Quer dizer que a gente tem um acompanamento direto, mas até a gente tem uma indireto em relação ao vendo.

**Luiz Morais:** Isso, isso não é uma falha, só rapidão, isso não é uma falha de design, tá? A gente já decidiu no início ser assim devido o custo e a não havia necessidade no momento que ele foi criado, porque não tinha tantos pontos assim de contingência. E a gente deixou essa essa dívida para depois. Mas agora que a gente tá aumentando os pontos de redundância, a gente precisa fazer isso, essa refatoração nesses pontos aí, porque se a gente simplesmente estender eh sem fazer isso que a gente adiou, a gente vai ficar criando um acoplamento que vai ser ruim.

**Guilherme Malinski:** Eh, só para ver se eu entendi. Então, quando o cliente vai lá e ele solicita eh não é ingestão, como que é o nome? Ele ele faz uma intenção para fazer uma biometria ali pela cerasa.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Se a gente vê que a cerasa não tá disponível, a gente direcionaria ali para único. Só que por conta que a gente entendeu que a cerasa não tá disponível,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** a gente deixa ela indisponível como um todo.

  
  

### **00:13:35**

  

**Luiz Morais:** Isso.

**Guilherme Malinski:** Se aquele cliente for fazer uma documentoscopia, ele já não cairia na cerasa depois. É

**Luiz Morais:** Isso. Ele tira a cerasa. Isso funcionava muito bem quando só tinha redundância lá entre cerasa e único de biometria e início de documentoscopia.

**Guilherme Malinski:** isso.

**Luiz Morais:** Mas hoje, se a gente jogar paraa captura, por exemplo, o que poderia acontecer se a a análise da biometria cerasa tiver falha? Ele pode eh jogar para único, fazer a captura de documentoscopia, ou seja, entendeu? Eu troca um pouquinho com

**Gustavo Akira Uekita:** Så Só para deixar bem claro e o que que acontece se a biometria falhar,

**Luiz Morais:** fone.

**Gustavo Akira Uekita:** a captura de documentoscopia ela muda o provedor se tiver outro provedor, mas como hoje não tem, vai continuar no sera, tá? Então não tem perigo de erro nesse sentido.

**Luiz Morais:** Isso eu falo depois que a gente jogar cap. É, depois que a gente jogar cap.

**Guilherme Malinski:** Entendi. Entendi. Não, mas eu entendi, tá? Então, quando a gente colocar a certa ali para ser o o a solução adicional, uma vez que pela própria biometria eu identifiquei que a cerasa tá fora, ele trocaria a chavinha pro de documentoscopia também não chamaria a cerasa.

  
  

### **00:14:40**

  

**Luiz Morais:** Começou isso. Exatamente.

**Guilherme Malinski:** Entendi. Pô, aí é ruim.

**Luiz Morais:** Ficaria confuso.

**Guilherme Malinski:** Entendi, entendi,

**Luiz Morais:** Isso. É

**Guilherme Malinski:** entendi. Por isso que você comentou que é legal puxar logo quando a gente finalizar as telas aqui,

**Luiz Morais:** confuso.

**Guilherme Malinski:** porque vai ser meio que quase um impeditivo ali pra gente conseguir ter a solução funcionando 100% de orquestração, né? Porque, por exemplo, e se eu só se eu Só dei problema na biometria da Serasa, mas a documentoscopia tá funcionando. Eu vou estar direcionando pro fluxo da certa,

**Luiz Morais:** Isso de orquestração, sim,

**Guilherme Malinski:** né?

**Luiz Morais:** ele ficaria confuso e não não ficaria tão efetivo.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Poderia criar problemas ao invés de resolver, mas eh a gente consegue fazer isso manualmente eh se for o caso da gente preuzar outras coisas.

**Gustavo Akira Uekita:** e também porque a gente não é um erro, na verdade, isso tá,

**Luiz Morais:** É

**Gustavo Akira Uekita:** isso é uma decisão de design intencional. Na época a gente decidiu que era uma boa ideia considerar o todo, porque tecnicamente se quando dá um erro de captura no Sera, ele dá erro de captura nos dois cenários normalmente, tá?

  
  

### **00:15:42**

  

**Gustavo Akira Uekita:** Então é, por exemplo, a documentoscopia tá dando erro na captura, normalmente a biometria também está dando erro na captura. Eh, tem um cenário específico que é a BRSAN na parte de análise, que ela não é afetada por isso, por causa que a gente considera ela outro vendor. Por que a gente considera outro vendor? por causa que os erros dela dão são diferentes normalmente e dão em momentos diferentes do que o próprio Serasa como um todo. Então, a gente considerou dois momentos diferentes.

**Luiz Morais:** Aí, se você quiser um resumo, ó, seria preparar a orquestação por domínio, biometria, documentoscopia, estender para captura.

**Guilherme Malinski:** Separar a orquestração por domínio. Esse nome é bom.

**Luiz Morais:** Isso. E estender para captura, porque senão a gente iria escalar o uso sem escalar a ferramenta, entendeu?

**Guilherme Malinski:** pori aqui só para só para eu entender. Eh, a gente vai separar a orquestração por domínio.

**Luiz Morais:** Não,

**Guilherme Malinski:** Então, a gente vai ter uma orquestração de biometria e uma antocumentoscopia. Esse estender a captura não precisa, eu acho.

**Luiz Morais:** na verdade, a mesma orquestação,

  
  

### **00:16:56**

  

**Guilherme Malinski:** Aqui só vai separar o

**Luiz Morais:** ela só vai basicamente separar os erros. Ela vai separar os erros para que na hora de olhar se tá saudável ou não,

**Guilherme Malinski:** certo

**Luiz Morais:** ela consiga filtrar esses erros e dizer se tá saudável é um ou outro e não mais serasa geral.

**Guilherme Malinski:** não. Boa. É isso aí. Acho que aqui fica claro até para quando eu ler aqui esse card eu lembrar o que que é ele. Separar orquestração por domínio. A gente vai separar a de

**Luiz Morais:** Agora vai estender para a captura aí também,

**Guilherme Malinski:** biometria.

**Luiz Morais:** viu? Só tá a análise

**Guilherme Malinski:** Acho que não. Não, para mim acho que é diferente.

**Luiz Morais:** e mas a a pintura não

**Guilherme Malinski:** Eu entendi aqui. Acho que tranquilo aqui pro Bard. Eu posso criar

**Luiz Morais:** é coberta, não tá coberta.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Acho que vale deixar explícito que é um esforço considerável.

**Guilherme Malinski:** um

**Gustavo Akira Uekita:** eu eu acho que não é necessário deixar escrito. Acho que na descrição do próprio do do próprio card já é o suficiente, Luiz,

  
  

### **00:17:46**

  

**Luiz Morais:** Pronto.

**Gustavo Akira Uekita:** por uma questão também de não deixar um nome de um épico gigantesco e muito descritivo.

**Guilherme Malinski:** acho que aqui é só para mim me me localizar do que que é a iniciativa. Aí aqui já faz sentido. Daí quando eu for criar o épico lá, acho que vai, eu coloco ele mais detalhado do que que a gente precisa fazer, tá? Eu anotei aqui para pro outro épico. Boa. Deixa eu só salvar aqui. Pera aí. Boa.

**Luiz Morais:** Ó, seguindo na mesma linha, eu acho que já vale conectar com esse outro assunto que é hoje para contexto. Hoje a arquitetura lá no front ela faz os setup do SDK e a inicialização. Setup onde ela carrega o bando e tudo. Inicialização é quando precisa abrir câmera, abrir o as a os componentes, renderizar. Eh, e agora com a CAF, na verdade, nós temos um SDK próprio, vamos chamar assim, de captura de documento eh digital, que é o upload, e da CAF, captura de documento piso, que é a foto. E o nosso que nós fizemos, ele não depende da CAP, essa captura fora do ela, a gente funciona.

  
  

### **00:18:56**

  

**Luiz Morais:** Porém, como a arquitetura tá hoje, assim que abre a tela lá, que clica em começar, ele faz o setup que é o bando da CAF, setup, eu tô usando como CAF, mas qualquer outro. Ele faz o setup do bando ou da CAF. E se a pessoa for fazer upload de documento digital, eh, e a CAF tiver fora do ar, aí ele vai ficar impedido mesmo que a gente poderia fazer essa captura. Então, eu acho que vale um card aí também. Não sei qual a priorização de refatoração desse setup de SDK para que a gente tenha essa tolerância a falhas. Ou seja, mesmo que o SDK de captura física fale, esteja disponível, a gente consiga fazer a captura digital. Em resumo, seria a refutoração de setup de SDK.

**Guilherme Malinski:** Tá, só para eu entender aqui, eh, o cliente iniciou ali, então, o SDK, aí eu vou pensar aqui na certa, tá? Ele chegou a iniciar ali o setup dele, aí ele consegue visualizar.

**Luiz Morais:** Na verdade, ele não chega a inicializar, é algo que foi pensado para pré-carregar o bando dos SD e assim melhorar a experiência de carregamento que faria sentido naquele cenário. Só que nesse cenário de hoje não faz sentido mais a gente precarregar o bando da certa, sendo que a gente não vai usar.

  
  

### **00:20:20**

  

**Luiz Morais:** Então seria só mudar nesse ponto aí o pré-carregamento que é chamado de setup hoje. Então é refator setup.

**Guilherme Malinski:** Não entendi ainda.

**Luiz Morais:** Quando clica em começar, você entra na tela aí,

**Guilherme Malinski:** Então, mas não,

**Luiz Morais:** clica em começar.

**Guilherme Malinski:** mas eu entrei no STK já no começar.

**Luiz Morais:** Não, não entrou ainda não. Você clica na tela e entra em começar.

**Guilherme Malinski:** Uma

**Luiz Morais:** Aí você vai chamar o SDK. Só que nós temos esse daqu próprio.

**Guilherme Malinski:** dúvida.

**Luiz Morais:** Você pode usar

**Guilherme Malinski:** Calma aí. Esse esse daí é só para captura na em tempo

**Luiz Morais:** a

**Guilherme Malinski:** real.

**Luiz Morais:** real,

**Gustavo Akira Uekita:** Não.

**Luiz Morais:** você fala foto upload,

**Guilherme Malinski:** Calma aí, deixa eu posso abrir o Figma aqui.

**Gustavo Akira Uekita:** Te pil.

**Guilherme Malinski:** Acho que vai ajudar eu entender, tá? Só para ver se faz sentido tá aqui agora ou não,

**Luiz Morais:** tá?

**Guilherme Malinski:** tá?

**Luiz Morais:** Não.

**Guilherme Malinski:** Só para eu entend Entendeu o que vocês estão falando.

**Thiago Lobo da Silva:** M.

**Guilherme Malinski:** Calma aí, deixa eu abrir aqui,

  
  

### **00:20:55**

  

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** ó. Beleza. A gente tem aqui o da CAF. Beleza. Esse aqui é o início, né? Esse aqui é a nossa tela, ainda não iniciou nada.

**Luiz Morais:** Essa daí para todos.

**Guilherme Malinski:** Beleza.

**Luiz Morais:** Para todos. Essa tela é inicial.

**Guilherme Malinski:** Beleza. Beleza.

**Luiz Morais:** Aí você aperta em

**Guilherme Malinski:** Ele vai clicar em começar, tá? Quando ele clicar em começar,

**Luiz Morais:** começar

**Guilherme Malinski:** ele vai chamar aqui. Já chama o SDK ou não?

**Luiz Morais:** e já chamou conforme a arquitetura tá hoje,

**Guilherme Malinski:** Tá.

**Luiz Morais:** mas não precisaria chamar se ele fosse apertar no segundo botão.

**Guilherme Malinski:** Ah, entendi.

**Luiz Morais:** É só isso,

**Guilherme Malinski:** Você tá falando. Ah, tá bom. Entendi.

**Luiz Morais:** entendeu?

**Guilherme Malinski:** Você se ajustaria para só chamar o SDK no momento que ele solicita aqui o envio da foto do documento

**Luiz Morais:** Isso seria nesse ponto aí.

**Guilherme Malinski:** físico.

**Luiz Morais:** Parece simples, mas isso reestrutura um pouquinho a arquitetura porque envolve muitos arquivos que são carregados.

  
  

### **00:21:49**

  

**Guilherme Malinski:** Tá. E a tá aí o ganho que você comentou que teria é caso hoje hoje o cliente aperte em começar e o SDK esteja indisponível, ele não consegue seguir de jeito nenhum de nenhuma das formas. É isso.

**Luiz Morais:** P exado.

**Guilherme Malinski:** Entendi. Se tivessem disponível só a foto do documento físico,

**Luiz Morais:** Exato.

**Guilherme Malinski:** ele cairia provavelmente aqui numa alguma a gente tem alguma tela de erro para quando não consegue abrir? Não,

**Luiz Morais:** Tem. Tente novamente.

**Guilherme Malinski:** né?

**Luiz Morais:** Eh, não conseguimos realizar.

**Henrique Luiz Sousa:** Tem um problema, talvez, talvez você não tenha contexto dele, Luiz, mas a gente colocou a o carregamento da STK logo no início, porque tem o download de vários arquivos grandes, né? Então, se a gente adia o carregamento dela, significa que o usuário vai ficar mais tempo numa tela de loading, baixando todos os arquivos para requisito da STK.

**Luiz Morais:** Isso. Perfeito. Agora, isso faz sentido quando a gente vai usar o SDK da certa do Craaza, do dos outros, a como é o nosso, o nosso que é seria segundo anexo arquivo, no caso da seta, já o bundle já tá lá junto do do da lei que carrega no CJ.

  
  

### **00:22:59**

  

**Luiz Morais:** Então agora faz sentido esse caminho porque a gente não teria mais esse carregamento do bando da certo. A gente não precisa dele no caminho abaixo aí o anexar arquivo, a gente não

**Gustavo Akira Uekita:** Na verdade,

**Luiz Morais:** usa.

**Gustavo Akira Uekita:** essa é uma questão que eu até tinha até ia conversar com vocês. Não sei se é tão saudável a gente manter bundle de SDK dentro do nosso microfrontend

**Luiz Morais:** É,

**Gustavo Akira Uekita:** diretamente do jeito que tá

**Luiz Morais:** é. Então outra melhoria que a gente poderia fazer.

**Gustavo Akira Uekita:** hoje.

**Luiz Morais:** existe um recruto do do CJ web, CJ Widget, que é externalização de dependência, mas aí também já vale um app porque é algo que tem alguns tradeovers, né?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Mas é é outro card que a gente poderia criar externalização de dependência vai melhorar essa experiência de pré-carregamento,

**Gustavo Akira Uekita:** Tamanho do bando até

**Luiz Morais:** tamanho do bando,

**Guilherme Malinski:** Como que eu posso firmar essa iniciativa aí? Externalização.

**Luiz Morais:** penalização de dependências dos MFS. A, isso aí já envolve ver todos os SDKs e a gente pode de repente até ver dependência própria que a gente possa externalizar algo que seja pesado.

  
  

### **00:24:11**

  

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** Mais nada.

**Luiz Morais:** Por isso que vale um pike,

**Guilherme Malinski:** tá, tá.

**Luiz Morais:** mas lembrando que a gente é outra coisa,

**Guilherme Malinski:** O que que é o bandle?

**Luiz Morais:** tá? Lembrando que aí é outra

**Guilherme Malinski:** O que que é, o que que é o bundle? É o,

**Luiz Morais:** coisa.

**Guilherme Malinski:** é o cheirinho da SDK começando a iniciar. O que que é? O que que significa?

**Luiz Morais:** O bando é a compilação do dos arquivos do SDK. Quando ele compila, ele vira o pacote de arquivinho, então, com arquivo único,

**Guilherme Malinski:** Ah.

**Luiz Morais:** mais grande e aí quando carrega ele demora. É outra melhoria que a gente poderia fazer, mas lembrando que são coisas separadas, fazendo uma coisa não resolve a outra. Ou seja, external analisando a dependência não resolve esse problema, nem fazendo isso que eu falei aí, resolve a externalização de dependência. Porém, são dois duas melhorias complementares que a primeira que a gente estava falando, ela vai aumentar a tolerância falha, ou seja, mesmo que, por exemplo, a CAF nesse caminho aí fica indisponível, a gente ainda consegue fazer captura de documento digital.

  
  

### **00:25:08**

  

**Luiz Morais:** E a segunda seria a melhor experiência porque eh ele vai utilizar mais o cash do da CDN própria, vai ter um tempo de carregamento menor e vai impactar na mesma área, porém de forma

**Guilherme Malinski:** Tá,

**Luiz Morais:** diferente.

**Guilherme Malinski:** esse daí de que eu vou deixar mais tarde o momento que eu tô chamando SD, tem sugestão de de nome aí da iniciativa?

**Luiz Morais:** Essa seria a refatoração do setup de SDC, porque setup é exatamente ele, você apertou em começar para anexar o arquivo digital, ele vai fazer o carregar o bando da cava sem necessidade.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Pode colocar faturação de setup de

**Guilherme Malinski:** E é específico da certa, né,

**Luiz Morais:** SNC.

**Guilherme Malinski:** da Serasa. A gente não pode mexer em nada porque ela já inicia no momento que eu chamo esse DK, que eles têm o domínio de tudo lá, né? Tanto do anexo de upload quanto do tirar foto em tempo real, né? Top.

**Luiz Morais:** Isso aí o a arquitetura vai ter que conhecer isso daí. Eh, o SDK ele precisa quando já carregar, quando eu clico em começar ou não?

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** Só quando eu seleciono a forma de capitar

**Gustavo Akira Uekita:** do Serasa precisa por uma questão de tempo.

  
  

### **00:26:10**

  

**Luiz Morais:** precisa. É por isso que a refatoração, porque não vai ser uma regra canônica. Aí ela vai ser condicionada.

**Gustavo Akira Uekita:** É, é, é muito,

**Luiz Morais:** É por isso que não é tão rápido também.

**Gustavo Akira Uekita:** é muito por uma questão de fornecedor,

**Thiago Lobo da Silva:** Så

**Gustavo Akira Uekita:** tá? Aerasa em si, ela tem um tempo de carregamento maior, ela tem problemas quando não carrega.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Então a gente precisa fazer um pré-cload desses arquivos para não impactar na experiência do cliente. Senão o cliente capaz de não ter uma captura automática muito boa, pode ter um problema de tela em branco. Já tivemos n casos de carregamento fágio do CAS. Não.

**Guilherme Malinski:** Boa. Eu vou eu vou fazer um outro trampo que eu queria fazer aqui também depois.

**Thiago Lobo da Silva:** Yeah.

**Guilherme Malinski:** que é para organizar o next, o later depois aqui do que a gente quer puxar para que aqui a gente sempre tem bastante backlog do que fazer e aí tipo conforme a gente é que agora esse fim de quarter aqui eu tô bem preocupado lá com políticas que é o que o Henrique me trouxe a necessidade de se preocupar que é o que provavelmente vai travar alguma entrega.

  
  

### **00:27:16**

  

**Guilherme Malinski:** Então eu acho que sempre é bom a gente terminar o que a gente precisa terminar aqui de acordo com esses itens que estão aqui já no board. Conforme a gente vai liberando eles, a gente vai puxando essas outras melhorias aqui que a gente tem para fazer dos SDKs, do de externalizar as dependências aqui também. E aí a gente começa a olhar para elas assim que a gente finaliza essas coisas assim, a gente fica livre de olhar para cá. Tem um outro que é legal que a gente vai ver também, eu e a Érica, que é para detalhar um pouco mais ali nos documentos de reino e residência as regras que a galera de formalização tá aceitando. Então, documento em nome de terceiro lá eles aceitam, só que tem uma regrinha e caso ele seja de terceiro, eu tenho que comprovar a união que eles têm ali, então tem mais informação. Então, provavelmente deva trazer um pouco mais de complexidade lá no componente. Isso daí para todas o pelo que eu vi, home também aceita, então vai ser uma solução plataforma ainda, tá? Só para garantir que a gente não vai fugir um pouco demais, né? Ficar muito específico pra Masa, beleza. Ô, Luiz, aqui eu já anotei todas elas aqui em cima e aí depois eu já vou criar os épicos e deixar eles preparados lá no nosso board para conforme a gente for liberando a gente vai puxando elas aqui e aí depois eu construo aqui o o contexto

  
  

### **00:28:26**

  

**Guilherme Malinski:** delas. Depois eu peço só ajuda pra gente revisar lá se tá faltando alguma coisa. Mas boa, bons pontos aí, mano.

**Henrique Luiz Sousa:** Ô, Gu,

**Guilherme Malinski:** Fala

**Henrique Luiz Sousa:** eh, acho importante é a,

**Guilherme Malinski:** aí

**Henrique Luiz Sousa:** principalmente aquela de ajustar o orquestrador para separar os produtos, cara.

**Guilherme Malinski:** essa aqui, né? Essa primeira aqui,

**Henrique Luiz Sousa:** É isso.

**Guilherme Malinski:** separar com extração por domínio, né? de biometria

**Luiz Morais:** É um bloqueio.

**Guilherme Malinski:** do,

**Luiz Morais:** Esse aí é um bloqueio da da contingência automática,

**Henrique Luiz Sousa:** É,

**Luiz Morais:** né?

**Guilherme Malinski:** só que ela só seria um bloqueio hoje eh depois que a que a que o

**Henrique Luiz Sousa:** eh,

**Guilherme Malinski:** driver de documentoscopia ficasse pronto também, né? Porque é quando a gente vai conseguir usar a solução, né?

**Luiz Morais:** É,

**Henrique Luiz Sousa:** é,

**Luiz Morais:** a política tá

**Guilherme Malinski:** Tá,

**Henrique Luiz Sousa:** é, é que o driver já tá em andamento, né? Pelo que eu entendi,

**Luiz Morais:** Ah.

**Guilherme Malinski:** já já tenho

**Henrique Luiz Sousa:** o time de eh conseguiu colocar nesse sprint,

  
  

### **00:29:10**

  

**Guilherme Malinski:** também.

**Henrique Luiz Sousa:** então terminaria até o final do mês e e isso e ela e vai gerar valor para nós porque vai permitir que a gente não desative o fornecedor em em caso de falha só em um produto, né? Então eh recentemente a gente tem visto falha do Serasa relacionada à documentoscopia, no caso, né? E aí, por conta disso, o Serasa parou de ser considerado na biometria também, entendeu? Então, ticklear, acho que vale a gente adicionar.

**Guilherme Malinski:** Tá? Eh, tá. Deixa eu ver aqui como que tá o resto dessas duas aqui, porque essa daqui de separar as políticas de biometria e documentoscopia tem bastante ganho lá pra nova arquitetura de alto

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** para eles já automatizarem algumas alguns refluxos pros clientes, né? Dado o resultado da política que eles vão entender lá. p\*\*\*, é um invalid, né? Se ele é um eh esqueci o nome dos setors, mas para cada um ele já consegue entender o resultado e sem precisar cair pro analista, fazer um refluxo lá na hubí automatiza todo esse fluxo aqui para eles. Mas é, beleza.

**Luiz Morais:** Impact tá até na conversão,

  
  

### **00:30:28**

  

**Guilherme Malinski:** Eu acho que dá para paralelizar isso.

**Luiz Morais:** né? Então eu ganha alto porque impacta na conversão.

**Guilherme Malinski:** Se der para paralelizar,

**Henrique Luiz Sousa:** Eh

**Guilherme Malinski:** é isso. Exatamente. Isso daí já mira direto na conversão deles lá para esse fluxo de esteira, né? uma vez que já consigo quase pegar o cliente no momento em que ele termina a etapa dele ali para já dar um retorno na tela.

**Henrique Luiz Sousa:** Boa. Essa aí, sem dúvida,

**Guilherme Malinski:** Se der para É,

**Henrique Luiz Sousa:** deve ser a precisa ser a próxima que a gente vai puxar.

**Guilherme Malinski:** o bom é que se der para paralelizar com essa de separar, ela vai ser muito boa também, porque assim que o Luiz finaliza as telas no fim dessa semana, se der tudo certo, ela é uma boa para puxar também essa separação.

**Luiz Morais:** Ло.

**Guilherme Malinski:** Mas vamos ver como estão os outros.

**Luiz Morais:** Eu já queria até puxar essa daí porque eu realmente precisando me envolver mais com políticas para

**Henrique Luiz Sousa:** No.

**Luiz Morais:** ganhar mais contexto. últimos spike de política.

**Guilherme Malinski:** Top.

**Luiz Morais:** Quem pegou foi foi

**Guilherme Malinski:** Boa.

  
  

### **00:31:14**

  

**Luiz Morais:** Thiago.

**Guilherme Malinski:** OR aqui tá com o com o Thiago. O a implementação do OCR ali dá certa pra gente também utilizar. E esse aqui também vai resolver um monte de problema da nova arquitetura, pelo que a Érica montou uma uma planilhinha muito legal lá pra gente começar a enxergar a oportunidade com base nos documentos que a gente recebe. E aí, ô Thiago, você tem alguma previsão de quando que a gente finaliza esse item aqui?

**Thiago Lobo da Silva:** Boa. Eh, acho que essa semana dá para terminar todos os as tesques. A gente teve um uma demora ontem por conta do tamanho do PR que tava quase 2.000 linhas. Então, a gente quebrei e o pessoal tá revisando.

**Luiz Morais:** Eu

**Thiago Lobo da Silva:** Ah, então acho que falta pouca coisa. Tem dois PRs stackeds já para review e acho que até o fim dessa semana dá para subir todos os as tesques e iniciar os testes aí.

**Luiz Morais:** acho que é bom talvez considerar uma mágica pro início da semana que vem por causa que a gente tá tocando muito

**Thiago Lobo da Silva:** Uhum.

**Luiz Morais:** caminho crítico aí. Agora mesmo a gente fez deploy,

**Thiago Lobo da Silva:** Sim,

  
  

### **00:32:23**

  

**Luiz Morais:** tô fazendo monitoramento, quis fazer um rollback e é bem arriscado.

**Thiago Lobo da Silva:** exatamente.

**Luiz Morais:** O Thagão tá quebrando aí para para fazer essas medidas. Ele já antecipou bastante tudo, mas a implantação é um pouco crítica. A gente tem que com cuidado

**Thiago Lobo da Silva:** É, a gente tá mexendo no fluxo de injeção de documento, né?

**Luiz Morais:** Ora

**Thiago Lobo da Silva:** Porque a gente encaixou o CR nesse mesmo start. Então ele é bem sensível, né? meio-dia mesmo a gente subiu um que tá mexendo no AVRA ali, colocando um camping e a gente teve que reverter. Então é é bem delicado, né? Então, por isso Acho que

**Luiz Morais:** Muito monitoramento.

**Guilherme Malinski:** Top.

**Thiago Lobo da Silva:** Да.

**Guilherme Malinski:** Eu estiquei ele aqui mais então para mais alguns dias da semana que vem e aí conforme a as deles ali a gente vai acompanhando para ver quando que a gente consegue finalizar. Mas tranquilo aqui também. Beleza. Boa. Aí tem o doakira que é o adicionar esse decada único ali em todas as jornadas de recuperação de conta e top.

  
  

### **00:33:21**

  

**Gustavo Akira Uekita:** Eh, tem alguns pontos em relação a esse épico. É, primeira coisa é que as políticas ainda não estão prontas para receber esse novo resultado da UNPA. Isso seria uma parte de fraude. Tanto que o Henrique já viu que topup seria aceito, recuperação de conta não. Ã, na parte de desenvolvimento,

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** eu tô falando com a único, eu acabei de enviar um um documento para eles de pré-produção para eles verificarem, para liberarem nossas credenciais de produção. Sem isso, eu não consigo passar os PS porque senão vai estar sem as credenciais. H, terceiro, eu dividi o PR que tava bem grande. Vou passar pro pessoal dar uma olhada nos nas partes mais críticas para dar uma adiantada, mas ainda não vou poder mergirar mesmo que forem aprovados.

**Guilherme Malinski:** Mas você acha que Ah, tá. A gente tem duas dependências aqui, mas a gente do nosso lado a gente já fez o que o que dava para fazer aqui de

**Gustavo Akira Uekita:** Eh, praticamente sim. Tem a parte que é,

**Guilherme Malinski:** desenvolvimento.

**Gustavo Akira Uekita:** eu estou mostrando a design para Érica, é só conferir as últimas questões da parte do Android, do iOS, mas no desenvolvimento em si não tem muito mais o que fazer.

  
  

### **00:34:42**

  

**Gustavo Akira Uekita:** É mais uma questão com a único,

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** com a própria parte de políticas.

**Guilherme Malinski:** tá beleza. Eu vou dividir aqui então, considerando aqui, quer falar,

**Gustavo Akira Uekita:** Além da parte de reviews do próprio time de mobile que vai precisar deles para fazer esses reviews.

**Guilherme Malinski:** tá? Quando a gente subir as PRs, né, que a gente não subiu nenhuma ainda, né? Tá bom, beleza. Eh, uma vez que o o driver é finalizado e as credenciais são liberadas lá pelo time da Único, a gente precisa atuar em alguma coisa?

**Gustavo Akira Uekita:** revisão dos PS, né, que é a questão de eu verificar quais são os pontos que o time de app pode mostrar para melhoria. a própria subida, que vai demorar um tempo por causa que o time de app vai ter que subirse manualmente como é o processo e monitoramento desses novos recursos, né, da UNIC.

**Guilherme Malinski:** Tá? Eh, quando acontece esse cenário de ter bastante blocker assim da iniciativa, a gente tende a acompanhar ela aqui até o fim sem puxar alguma nova? A gente puxa o

**Gustavo Akira Uekita:** Ah, isso é mais com Henrique, mas normalmente a gente puxava, a gente puxava uma,

  
  

### **00:35:59**

  

**Guilherme Malinski:** No.

**Gustavo Akira Uekita:** a gente deixava os blockers em relação, se não tivesse nada pra gente fazer, a gente puxava outra iniciativa e vindo uma nova atividade da antiga iniciativa, a gente fazia

**Henrique Luiz Sousa:** É isso.

**Guilherme Malinski:** Tá, eu deixei aqui, depois eu só deixo mais bonitinho aqui os os blockers que a gente teria dessa entrega, mas aí a próxima que a gente tinha aqui, aí eu não sei aqui até uma dúvida. que era atualizar esse DK unificada lá no app também. Aproveitando que a gente já ia mexer no app, a gente já atualizaria para SDK unificada. Ô Henrique, aqui eu não lembro, cara, mas eu eu não sei se eu ouvi de alguém, eu posso estar ficando muito louco, mas isso aqui a gente chegou a fazer em catelol ou não de atualizar esse decificado no app?

**Henrique Luiz Sousa:** Ah, não, pera aí.

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** No em Cató a gente tem feito atualização de versão da STK,

**Guilherme Malinski:** Ah, tá.

**Henrique Luiz Sousa:** então tem a SDKUM lá, a unificada.

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** Eh, nós faríamos aqui mesmo,

**Guilherme Malinski:** Qual que é a diferença da da que a da que a gente tá atualizando as versões para essa unificada aqui?

  
  

### **00:37:35**

  

**Henrique Luiz Sousa:** mas

**Guilherme Malinski:** Eu eu sempre pergunto isso. Vocês já me falaram várias vezes, mas eu sempre esqueço.

**Henrique Luiz Sousa:** a unificada ela reúne ah a SDC de biometria e documentoscopia, tá? Então, ela tem as duas juntas na mesma no mesmo empacotamento ali, né, da da LIB. Eh, a que nós estamos atualmente é é uma específica de biometria e o Serasa eh falou que eles não estão dando mais suporte para ela, né? Então, eh, em appado tanto em melhorar a experiência, melhorar a taxa de conversão, mas no primeiro momento que a gente pensar em solicitar alguma coisa para eles, eles vão falar, vão direcionar para atualizar para STK unificada, que eles não estão dando suporte na outra mais. Então, e aí a atualização para unificada também já melhora a jornada, né? Então tem bastante ganho para nós.

**Luiz Morais:** O que a TLO tem que fazendo é bumpersão, né? Não é troca de SDK ainda.

**Henrique Luiz Sousa:** Isso é,

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** porém, ô Gui, ela não precisa entrar agora, tá? Ela pode ficar para mais pro fim do quarter ou até pro próximo quarter.

**Guilherme Malinski:** Так.

  
  

### **00:38:54**

  

**Henrique Luiz Sousa:** Não é uma coisa emergencial. Eu acho que a gente tem tempo de fazer uma investigação. de impacto que vai ter essa atualização, qual que é o potencial de ganho dela.

**Luiz Morais:** Quase não vejo ninguém reclamando lá do web.

**Gustavo Akira Uekita:** Eh, eu eu tô fazendo algumas análises em relação à biometria app, Mas por si só o SDK não vai trazer o ganho, um ganho muito substancial, porque a maioria dos erros do app em si, diferente do que a gente tinha no web, é uma questão de livens. E na questão de erros de livens, o a alaum e oasdf, que é o unificado, são bem parecidos. Eles estão lá batendo nas casas 26 27% de erros.

**Guilherme Malinski:** Isso aqui só melhora pra jornada do app,

**Gustavo Akira Uekita:** Isso,

**Guilherme Malinski:** porque o web é sempre web viw ali que a gente usa.

**Gustavo Akira Uekita:** isso é web view, é a questão dos SD casos web. O app é somente para por enquanto para recuperação de conta e topup.

**Guilherme Malinski:** Pra jornada do web, o que ajudaria era aquele custom tabs lá. Tô

**Gustavo Akira Uekita:** Eh, seria uma das alternativas sim de melhoria para,

  
  

### **00:40:01**

  

**Guilherme Malinski:** viajando.

**Gustavo Akira Uekita:** por exemplo, nos fluxo serasa ia dar uma melhorada substancial, mas a único até que se comporta bem por enquanto.

**Guilherme Malinski:** Tá. Então, beleza. Ô Henrique, você falou de mapear o ganho com essa iniciativa. A como que funciona essa dinâmica aqui? E daí eu passaria pro time aqui a um épico da gente fazer investigação técnica aqui, fazer um mapeamento, sei lá, criar um formato aqui que a gente consiga.

**Henrique Luiz Sousa:** Cortou. Acho que cortou, Gui,

**Guilherme Malinski:** Cortou, mano.

**Henrique Luiz Sousa:** você falou,

**Guilherme Malinski:** Minha internet tá horrorosa

**Henrique Luiz Sousa:** é, você falou até para que a gente consiga aí

**Guilherme Malinski:** hoje. Bom, eu vou falar de novo, não lembro onde eu parei também, não,

**Henrique Luiz Sousa:** depois

**Guilherme Malinski:** falei muito. Mas eh aqui você tinha comentado sobre mapear o ganho com essa iniciativa aqui de atualizar o SDK unificada no app. É esse ponto a gente faria dentro do time técnico aqui.

**Henrique Luiz Sousa:** entendo que sim.

**Guilherme Malinski:** Mas como que a gente consegue prever o ganho dessa iniciativa mais técnica aqui, tipo de experiência, jornada?

  
  

### **00:41:18**

  

**Guilherme Malinski:** a gente consegue ver, tipo assim, o tempo que demora a carregar, tipo, a a SDK não unificada, ela demora, sei lá, 36 segundos para carregar, demora tantos tempo para pedir análise,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** receber o retorno da análise. Como que a gente,

**Henrique Luiz Sousa:** Aham.

**Guilherme Malinski:** ou é justamente isso que é o card,

**Henrique Luiz Sousa:** Bom,

**Guilherme Malinski:** né? Tipo, a gente ver o que que

**Henrique Luiz Sousa:** eh,

**Guilherme Malinski:** vai,

**Henrique Luiz Sousa:** acho que o primeiro primeiro ponto é que é o mais importante, é estar eh utilizando uma SDK tem suporte pelo fornecedor,

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** né? A atual não tem.

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** e depois a gente consegue analisar eh os problemas ali na jornada, né, em em quem usa e tentar, sei lá, tentar avaliar se tem se tem ganho nisso, né? Sei lá, por exemplo, ah, 70% hoje conclui com ST DK atual. Eh, a expectativa de biometria é que chegue pelo menos ali uns 90%, né, comparado com a base que a gente já tem com a SDK nova no fluxo web, entendeu? Então, entendo que tem esses dois pontos aí.

  
  

### **00:42:28**

  

**Guilherme Malinski:** Boa. Beleza. Bom, eu vou deixar ela aqui, depois eu vou arrumar isso aqui. Mas beleza. Aqui acho que já dá para dar o norte, só pra gente se organizar, então, paraas próximas semanas aqui. O Luiz finalizando, se der tudo certo, a parte das telas aqui dá certo até o fim da semana. Como ele comentou que da última vez ele não participou dos drivers aqui, ele quer pegar o contexto, ele já pode puxar a separação das políticas de biometria e documentoscopia que já estão prontas e a Bruna divulgou lá no nosso canal. Aqui eu anotei isso aqui, que é garantir que as variáveis estão cadastradas do lado de Decisa, né? Eu vi isso aqui em alguma reunião lá que a gente precisaria validar. Eu só anotei aqui que faz parte desse épico aqui, tá? que é para garantir que todos os retornos ali que a gente precisa vão estar lá pra gente poder construir o end point do nosso lado para que a nova arquitetura de auto consiga consultar aqui a partir de trust as informações que foram disponibilizadas na política. Depois a gente teria aqui o backoffice de biometria e documentoscopia, dado que a gente separa essas políticas e aí um tem que ser após o outro aqui para ter o ganho da iniciativa ou enfim.

  
  

### **00:43:42**

  

**Guilherme Malinski:** Não sei se dá para fazer em conjunto também. Que que vocês acham que você acha que dá para paralelizar? Eu acho que não, né? Porque a gente vai ter que esperar a política ficar pronta. A gente pode só fazer o front, na verdade, né? que o único ganho que a gente teria era ajustar o fronte lá do backoffice de documentoscopia e biometria. E aí toda a integração para criar a tarefa lá, a gente teria que esperar separar as políticas para conseguir buscar desse resultado para gerar o evento lá pro backoffice, né?

**Gustavo Akira Uekita:** Adaria para local.

**Luiz Morais:** ad é ou então adiantando os protótipos.

**Guilherme Malinski:** Daria o quê?

**Gustavo Akira Uekita:** É, daria para adiantar os protótipos,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** mocar a criação da atividade, daria para ir testando algumas coisas assim.

**Guilherme Malinski:** Ah, então,

**Henrique Luiz Sousa:** uma boa ideia,

**Guilherme Malinski:** ó,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** dá dá pra

**Luiz Morais:** Просто

**Henrique Luiz Sousa:** O o MOC acho que atenderia bem a a nossa necessidade, né?

**Guilherme Malinski:** gentea.

**Henrique Luiz Sousa:** Porque a gente já tem as respostas, né?

  
  

### **00:44:31**

  

**Henrique Luiz Sousa:** E a gente já sabe o o formato que que retorna à política. Então, a gente consegue já gerar esse MOC e trabalhar com ele.

**Guilherme Malinski:** Ô, Akira, você tá liberado então já dessa outra aqui? se tem alguma outra pendência que precisa resolver por enquanto.

**Gustavo Akira Uekita:** Por enquanto eu tô checando a parte de design com a Érica a e depois eu tô

**Guilherme Malinski:** Ja.

**Gustavo Akira Uekita:** fazendo as conversas com único para verificar se ainda tem algum ponto com as credenciais.

**Henrique Luiz Sousa:** Sì. M.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Mas se não tiver mais nada aí nesse sentido,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** eu só vou colocar os PRS pro pessoal

**Guilherme Malinski:** Ah, beleza. Então,

**Gustavo Akira Uekita:** ver.

**Guilherme Malinski:** quando você finalizar esses esses itens que você tá cuidando, daí você me dá um toque que daí eu já consigo marcar uma agenda para poder apresentar aqui o o Figma de biometria e documentoscopia.

**Gustavo Akira Uekita:** Uma

**Guilherme Malinski:** Só tem uma pendênciazinha aí, Érica. Não sei se você já ajustou lá, mas acho que não atrapalha em nada para passar pro time aqui, tá? Do backoffice lá, que daí eu já consigo passar para eles se quiserem.

  
  

### **00:45:28**

  

**Gustavo Akira Uekita:** coisa,

**Guilherme Malinski:** quer falar? Fala

**Gustavo Akira Uekita:** é uma coisa legal de eu separar as políticas de biometria e documentetroscopia também é

**Guilherme Malinski:** aí.

**Gustavo Akira Uekita:** que vai passar pelo crio agora, então vai ter um PDF lá na parte do crivo. Então aquelas, eu lembro que teve uma vez que o pessoal de orquestration tava falando que tinha um PDF que não existia de biometria e documentoscopia agora vai existir quando passarem pelas políticas, etc.

**Guilherme Malinski:** Pera aí. Fala de novo o que que que vai

**Gustavo Akira Uekita:** Ã, o que que acontece?

**Guilherme Malinski:** fazer.

**Gustavo Akira Uekita:** Tem uma questão do crio que eles gera alguns PDFs de resposta quando passam por

**Guilherme Malinski:** Ah, tá. Sim, sim.

**Gustavo Akira Uekita:** eles.

**Guilherme Malinski:** Uhum.

**Gustavo Akira Uekita:** Atualmente, biometria e documentoscopias não são políticas que passam diretamente por crio. Elas são políticas internas de decision. Agora, quando formos passar paraa política de biometria,

**Guilherme Malinski:** Ага.

**Gustavo Akira Uekita:** ou seja, política de biometria, documentoscopia, vamos ter os PDFs agora.

  
  

### **00:46:26**

  

**Gustavo Akira Uekita:** Não vai ter mais os casos que Orquestration um dia reportou que não existiam os PDFs lá no crio e eles estavam pesquisando, dando erro. Aí gera uma padronização maior

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** já.

**Guilherme Malinski:** hoje, se eu não me engano, ele gera um PDF, só que é um PDF com tudo. Aí lá com tudo tinha sim a biometria e documentoscopia, não

**Gustavo Akira Uekita:** Sim,

**Guilherme Malinski:** tinha?

**Luiz Morais:** Mas tem até uma trad não acham,

**Gustavo Akira Uekita:** mas esse

**Luiz Morais:** não aparece no back quando clica nelas o PDF da

**Gustavo Akira Uekita:** isso é é por causa que eles separaram

**Luiz Morais:** not é lá só o que

**Gustavo Akira Uekita:** por domínio, né? Quando você vai ver lá a questão,

**Luiz Morais:** passa no crivo, né?

**Gustavo Akira Uekita:** isso eles separaram por domínio do backof. Então, quando eles iam pesquisar de biometria,

**Luiz Morais:** Aí agora vai passar no crio também a a agora a biometria e documentoscopia vai passar

**Gustavo Akira Uekita:** isso,

**Luiz Morais:** no cri aí já preenche esse

**Gustavo Akira Uekita:** então teria o ganho do backofice agora ter visibilidade desse PDF.

  
  

### **00:47:18**

  

**Guilherme Malinski:** Tá, eu não entendi ainda porque hoje na minha cabeça passa já por cria.

**Gustavo Akira Uekita:** Se a a não exatamente como a pessoa imaginava que a pessoa que desenvolveu imaginava. Pensa assim, hoje a gente tem a política de contrato,

**Guilherme Malinski:** Certo?

**Gustavo Akira Uekita:** que é aonde passa todas as questões lá de biometria, documentoscopia, etc.

**Guilherme Malinski:** Certo. E várias outras coisas

**Gustavo Akira Uekita:** Exato.

**Guilherme Malinski:** lá.

**Gustavo Akira Uekita:** Mas quando desenvolveram o backoffice, eles estavam fazendo por domínio, ou seja, eles achavam que teria a política de biometria separado um PDF para isso e

**Guilherme Malinski:** Ah, tá.

**Gustavo Akira Uekita:** não tem.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Então, hoje tá dando erro de 404 notif. Tanto que eles avisaram lá o pessoal de formalização.

**Guilherme Malinski:** dentro do critério de biometria e documentoscopia lá. Entendi. Entendi.

**Gustavo Akira Uekita:** Isso,

**Guilherme Malinski:** Só que se eles olham lá na Ah, não, mas eu entendi agora. Eles separaram lá por etapa. Agora que eu entendi. Entendi.

  
  

### **00:48:11**

  

**Gustavo Akira Uekita:** isso aí teria esse ganho que o PDF agora vai

**Guilherme Malinski:** Entendi. Entendi. Entendi o que você falou.

**Gustavo Akira Uekita:** existir.

**Guilherme Malinski:** Eles separaram até o o a geração do PDF por domínio.

**Gustavo Akira Uekita:** Sim, que tecnicamente eles achavam que era separado por

**Guilherme Malinski:** Entendi, entendi, entendi.

**Gustavo Akira Uekita:** domingo.

**Guilherme Malinski:** Nossa, mas isso daí será que não deu problema nos outros critérios lá? Também deu também, né? Em outros critérios.

**Gustavo Akira Uekita:** Sim, mas eh basicamente os os únicos que não passam realmente pelo crivos isolados são biometria e documentoscopia.

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** E tem biometria, documentoscopia. Eu acho que facem match também, mas facem match não tem o que fazer.

**Guilherme Malinski:** tem

**Luiz Morais:** É face também.

**Gustavo Akira Uekita:** Esse match tem muito o que fazer porque é diretamente na

**Erika Miwa Takahama:** Mas eh e então naquela aba

**Gustavo Akira Uekita:** política.

**Erika Miwa Takahama:** de análises tá sempre saindo errado ali o resultado.

**Guilherme Malinski:** aparece,

**Erika Miwa Takahama:** Na verdade eu não carrega.

**Guilherme Malinski:** ele nem aparece, ele nem devolve ali o resultado de geometria e documentoscop.

  
  

### **00:49:06**

  

**Erika Miwa Takahama:** Hum.

**Guilherme Malinski:** em PDF, né? Mas daí, se eu não me engano,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** eles conseguem consultar manualmente lá pelo crio, tá? Eles colocam lá a chave daquele lead e aí lá vai ter a política de contrato que daí eles conseguem olhar. Eu não sei se paliativamente eles já estavam disponibilizando o resultado completo lá do da política de contrato, alguma coisa assim. Mas da not Found, eles alertaram isso no canal lá mesmo. Eu lembrei

**Erika Miwa Takahama:** Mas naquela parte onde tem o não decisões estidas,

**Guilherme Malinski:** disso.

**Erika Miwa Takahama:** mas no visualizador de lab, a gente tem uma aba de biometria lá que já aparece lá, tá saindo o resultado. E eu acho que tem como abrir um documento. Acho que não tem como abrir a foto, na verdade.

**Guilherme Malinski:** É que daí é o resultado que a gente salva a partir de document daquela análise.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Então, ô, ô,

**Erika Miwa Takahama:** Ah,

**Guilherme Malinski:** Akira,

**Erika Miwa Takahama:** tá.

**Guilherme Malinski:** me me lembra o fluxo,

  
  

### **00:49:52**

  

**Erika Miwa Takahama:** São fontes diferentes.

**Guilherme Malinski:** por favor. É, o fluxo é a gente faz a biometria, pede a validação do fornecedor, daquela daquela validação do fornecedor que vai chegar no crio, a gente atualiza document lá ou a partir da nossa decisão, que é aquela que a gente não usa normalmente na esa, que a gente atualiza document,

**Gustavo Akira Uekita:** a gente da nossa decisão da análise que a gente atualiza as partes da de biometria.

**Guilherme Malinski:** tá? Então,

**Gustavo Akira Uekita:** A biometria hoje em dia,

**Guilherme Malinski:** ainda não é tão fiel ainda, né?

**Gustavo Akira Uekita:** a biometria hoje em dia não tem conhecimento do que acontece na decisão da política.

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** São conceitos totalmente apartados.

**Guilherme Malinski:** tá. Uma vez que a gente separa as políticas e a gente consegue consultar o resultado, eu entendo que a gente teria que salvar o resultado correto lá em document a partir do crio,

**Gustavo Akira Uekita:** A gente salva o resultado em biometria,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** na verdade, documento em si só fica com os resultados de documentoscopia digital

**Guilherme Malinski:** Ja.

**Gustavo Akira Uekita:** e o próprio e trust fica com resultado de documentoscopia manager também.

  
  

### **00:50:55**

  

**Gustavo Akira Uekita:** Então, a gente só atualiza em Trust o centro de verdade. Na verdade é Trust,

**Guilherme Malinski:** Tá, hoje a gente salva o resultado a partir de

**Gustavo Akira Uekita:** dá nada esse provedor,

**Guilherme Malinski:** Trust,

**Gustavo Akira Uekita:** né? Eh, pode ser ser asa,

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** pode ser único, é o provedor que manda primeiro na

**Guilherme Malinski:** Ah, tá.

**Gustavo Akira Uekita:** biometria.

**Guilherme Malinski:** A gente deveria atualizar a partir do crio, não?

**Gustavo Akira Uekita:** A partir do momento que a gente separa as políticas, a gente consegue resultado da biometria ou resultado da documentoscopia, né, das políticas, a gente consegue atualizar que dentro de casa e a gente estaria a fonte da verdade, que sempre foi uma das grandes questões de trust, né? A gente não era dono da verdade em relação aos nossos próprios componentes.

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** Você for ver,

**Guilherme Malinski:** isso daí dá para fazer dentro dessa tarefa de separar as políticas ali,

**Gustavo Akira Uekita:** na verdade é uma dos requisitos dessa

**Guilherme Malinski:** tá? Beleza? Boa.

**Gustavo Akira Uekita:** tarefa.

**Guilherme Malinski:** Depois eu vou criar esse épico lá que ele ainda não tá criado e aí eu já crio com essa descrição certinho lá dele também.

  
  

### **00:51:56**

  

**Guilherme Malinski:** Então, beleza, mano. Fechado. Entendido. Mas é realmente, então, Érica, acho que hoje lá a galera se tiver seguindo o que tá devolvendo a partir do visualizador de lap, ele não é ele não tá tão 100% porque o que a gente segue na operação é de acordo com o crio, né? Não é com o primeiro retorno do fornecedor, porque às vezes o fornecedor ele vai lá e ele dá um score de 700, sei lá, e ele tá aprovado. Só que lá pro crizone, sabe? E aí? Mas acho que é um ponto de atenção só lá.

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** Mas

**Erika Miwa Takahama:** mas eu acho que eles não tão utilizando não ah, até o o crio em si, eu acho que eles estão toda forma,

**Guilherme Malinski:** tá

**Erika Miwa Takahama:** tem análises lá, mas acho que de toda forma eles estão abrindo também o co, assim, então tá mais tranquilo, mas acho que quando a gente for ajustar isso, acho que tem que dar uma olhada lá no visualizador, se não vai tá errado as informações.

**Guilherme Malinski:** beleza, galera. Eh, o, eu queria qual que é o arroba aqui de de Trust, mano, do time de Trus.

  
  

### **00:52:57**

  

**Guilherme Malinski:** Eu nunca consigo marcar uma agenda com ar de Trust, cara. Deixa eu tentar pegar

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** aqui.

**Henrique Luiz Sousa:** acho que é fin risk

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** Ó,

**Henrique Luiz Sousa:** Trust.

**Guilherme Malinski:** eu peguei esse aqui, ó.

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Esse aqui, né? Eu mandei aqui no chat.

**Henrique Luiz Sousa:** Tá aparecendo só o seu sua a planilha.

**Guilherme Malinski:** Eu mandei aqui no

**Henrique Luiz Sousa:** Ah, tá.

**Guilherme Malinski:** chat,

**Henrique Luiz Sousa:** Isso é isso mesmo.

**Guilherme Malinski:** mas é muito ruim que eu não consigo ver a agenda dos outros assim, né? Tipo, assim,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** eu o pessoal pode,

**Henrique Luiz Sousa:** É, ele ele dificulta.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Tá, entendi.

**Erika Miwa Takahama:** M.

**Henrique Luiz Sousa:** apesar que dá para ver,

**Guilherme Malinski:** Eu vou marcar uma quando eu,

**Henrique Luiz Sousa:** cara. Oxe.

**Guilherme Malinski:** ó, quer ver? Ó, deixa eu mostrar aqui minha agenda,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** ó.

  
  

### **00:53:41**

  

**Guilherme Malinski:** Quando eu tento marcar, eu não consigo, ó. Tá vendo? Ele não mostra aqui, ó. Eu incluo aqui

**Gustavo Akira Uekita:** Угу.

**Henrique Luiz Sousa:** Hã. Ah, não, aí não. É,

**Guilherme Malinski:** o

**Henrique Luiz Sousa:** clica em no lugar na no em acho que criar pode ser lá em cima, né? evento.

**Guilherme Malinski:** Aí aqui coloca M.

**Henrique Luiz Sousa:** Aí agora coloca aí trust.

**Luiz Morais:** Yeah.

**Henrique Luiz Sousa:** Isso aí tem o find time ali. Cadê?

**Gustavo Akira Uekita:** É encontrar um horário

**Henrique Luiz Sousa:** Encontrar um tempo lá em cima lá.

**Luiz Morais:** Olha

**Henrique Luiz Sousa:** É sobe.

**Gustavo Akira Uekita:** antes.

**Henrique Luiz Sousa:** Encontrar um horário.

**Guilherme Malinski:** É, aí eu tenho que liberar os dos outros aqui,

**Henrique Luiz Sousa:** É. Aí você vai liberando quem você quer quer ver.

**Guilherme Malinski:** ó.

**Henrique Luiz Sousa:** Eu deixo fora o Aurélio e o Ronaldo, porque o deles torna impossível,

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Nunca dá, né?

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Tá. Não, legal.

  
  

### **00:54:23**

  

**Guilherme Malinski:** Porque pode falar.

**Luiz Morais:** do olha o do Henrique da Érica aí mais externo.

**Guilherme Malinski:** Quem falou?

**Luiz Morais:** o resto da gente aqui, aí

**Guilherme Malinski:** Tá, porque eu quero marcar uma agenda recorrente. A gente tem uma linex também que o o Renato que puxou pra gente fazer refinamento, pra gente fazer apresentação de história de refim de negócio, refim técnico, discovery. Eu vou deixar umas uma fixa por semana pra gente fazer para meio que ter sempre um ritual aqui de quando que eu vou trazer uma tarefa de negócio pra gente apresentar. E pode ser na terça, na quarta, na quinta. Se sobrar um tempo dessa agenda, a gente, se a gente quiser fazer um refim técnico, a gente pode também discutir junto. Se não sobrar, eu faça de negócio. Aí a gente, aí vocês entre si tenta marcar uma técnica para depois apresentar a solução. Só para deixar mais organizado aqui de quando que eu tenho que me organizar para criar as tarefas para apresentar aqui, que daí eu já tento deixar sempre para uma, duas semanas paraa frente, tá?

**Henrique Luiz Sousa:** Quer que eu quer que eu marco essa agenda? com o time aqui, eu deixo recorrente ela.

**Guilherme Malinski:** Sei que manda.

  
  

### **00:55:28**

  

**Guilherme Malinski:** Se quiser já tá até aqui, ó. Você me ajudou agora,

**Henrique Luiz Sousa:** Ah,

**Guilherme Malinski:** tá mais fácil agora.

**Henrique Luiz Sousa:** bom, você que sabe.

**Guilherme Malinski:** Ah,

**Henrique Luiz Sousa:** Quiser manda bala aí também,

**Guilherme Malinski:** então fechou. Eu marco aqui. Agora que você me ajudou aqui,

**Henrique Luiz Sousa:** não tem problema.

**Guilherme Malinski:** já consigo ver a agenda da galera, já consigo marcar ela aqui. Eu vejo um horário legal. E aí eu vou tentar marcar sempre depois da planning. Então a gente tem a plan aqui que é na quarta. Eu vou tentar marcar na semana que não tem a planing ali, porque na plan a gente sempre conversa também do dos fluxos que a gente vai fazer. Então vou tentar deixar uma semana sim, uma semana não aqui dessa agenda, tá? Se a gente ver que precisa de mais, eu aumento a recorrência semanal ali ou semanal? Acho que semanal mesmo, né, cara? Bom, eu vou ver aqui certinho, mas vou deixar semanal primeiro. Se ficar muita coisa, a gente deixa uma cada 15 dias ali pra gente fazer, beleza?

  
  

### **00:56:12**

  

**Guilherme Malinski:** Então, eu vou marcar a próxima paraa semana que vem, pra gente poder para eu poder passar para vocês essas aqui, então, que são as próximas tarefas que a gente vai puxar, tá? Então, tanto a separação das políticas aqui, que a gente entende que tem tarefa para fazer até o fim dessa semana, a separação do orquestrador por domínio ali também a gente faça a partir da semana que vem, já consigo apresentar nessa agenda que eu vou marcar. E eu vou deixar também Gu, a de backofice de documentoscopia pra semana que vem ali, tá? Dado que você vai est tocando esses temas ali, conforme vai destravando alguma coisa, eu acho que você, enfim, você liberar antes também eu puxo só você ali. Qualquer coisa eu te apresento ali também.

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** separação da política.

**Guilherme Malinski:** Belê.

**Luiz Morais:** Vocês já tem algum épico, algum material, algum,

**Guilherme Malinski:** Esse aí eu vou criar ainda.

**Luiz Morais:** alguma doc que vai criar, né?

**Guilherme Malinski:** Esse tod aqui eu vou criar já para ali no no Gira. Eu vou criar hoje ainda no fim do dia e aí eu já mando ali no nosso canal para ficar para vocês verem ali depois. Beleza? Bom,

**Luiz Morais:** Boa.

**Guilherme Malinski:** galera, é isso então. Belê?

**Thiago Lobo da Silva:** Beleza.

**Guilherme Malinski:** Bom fim de tarde aí, bom trampo. Tamo junto.

**Gustavo Akira Uekita:** Tamamos junto,

**Erika Miwa Takahama:** Valeu, pessoal.

**Gustavo Akira Uekita:** pessoal.

**Henrique Luiz Sousa:** Valeu, gente.

**Guilherme Malinski:** Valeu, galera. M.

**Luiz Morais:** Valeu, pessoal. Amen.

  
  

### **A transcrição foi encerrada após 00:57:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr