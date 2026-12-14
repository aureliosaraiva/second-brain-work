# ð Observações  

 mai. 7, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MDdUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?usp=drive_web&tab=t.tzzqia36osq9) 

  
  

### Resumo

O alinhamento técnico focou na criação de infraestrutura para fraude e implementação de novas automações de desenvolvimento.  
  
**Infraestrutura de Testes e MFE**  
A equipe estruturou bases de testes para fraude e iniciou o novo Micro Front End para evitar impactos na produção. O time documentará índices do RIDES para otimizar as consultas futuras.  
  
**Integração e Automação de Toolkit**  
Decidiu-se pela criação de um card de acompanhamento para o problema de liberação em produção. Implementarão atualizações recorrentes e automatizadas do Microservice Toolkit para evitar versões obsoletas.  
  
**Estratégias de Agentes Autônomos**  
O time discutiu o uso de Harness supervisionado em vez de auto-refinamento puro para garantir supervisão humana. Explorarão ferramentas como Live Artifacts e capacidades de multiagentes na nuvem.

  
  

### Próximas etapas

  - \[Luiz Morais\] Revisar Spike: Verificar novamente o Spike de mudanças conforme solicitado pelo Gustavo Akira Uekita.
  - \[Gustavo Akira Uekita\] Documentar Base: Salvar informações da base de testes do RIDES e documentar em Trust para facilitar consultas futuras.
  - \[Gustavo Akira Uekita\] Localizar CPFs: Tentar descobrir os CPFs para a base de testes de OCR, conforme solicitação do time de Fraud Risk.
  - \[Gustavo Akira Uekita\] Criar Card: Criar um card de acompanhamento/supervisão para o troubleshooting do problema da Único, junto ao time de Decision Risk Solutions.
  - \[O grupo\] Padronizar PRs: Discutir e estabelecer o padrão para a colocação manual dos pull requests no canal da Tribo.
  - \[Luiz Morais\] Revisar Notificações: Separar tempo para revisar as notificações e alterações restantes no Pull Request de controle de cotas.
  - \[Luiz Morais\] Acompanhar Observabilidade: Monitorar atualizações da documentação de observabilidade que mudou de Mixpanel/Segment para Datadog Run.
  - \[Gustavo Akira Uekita\] Criar Evento: Criar um evento mensal recorrente, todo dia 15, na agenda para a atualização do Microservice Toolkit.
  - \[Luiz Morais\] Criar Spike: Criar um spike no backlog para analisar e implementar a automação da atualização do Microservice Toolkit.
  - \[Luiz Morais\] Pesquisar Artifacts: Pesquisar sobre Live Artifacts.
  - \[Luiz Morais\] Analisar Devin: Tirar um tempo para analisar documentação e informações sobre o agente Devin.

  
  

### Detalhes

  - **Atualizações de Filas e Base de Testes para Fraude Risk**: Gustavo Akira Uekita informou ter realizado as alterações nas filas e escrito quase todas as mudanças solicitadas por Luiz Morais, pedindo que ele revise o \*Spike\* quando tiver tempo, o que não é uma urgência imediata. Eles criaram uma base de testes para fraude risk (renda e residência), mas o time de fraude risk exige o número de CPF em todos os documentos, o que está dificultando a coleta dos dados, exigindo uma busca para descobrir os CPFs das pessoas, pois eles não eram incluídos anteriormente. Gustavo Akira Uekita planeja salvar vários índices do RIDES e documentá-los em \*trust\* para facilitar consultas futuras e a criação de testes, uma atividade comum para \*fraud risk\* ([00:07:18](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.3zevhr4jr1w3)).
  - **Dificuldades na Criação de Base de Testes e OCR**: Gustavo Akira Uekita expressou dificuldade em entender por que o CPF é necessário para um OCR, visto que não há validação nessa etapa, mas irá atender ao pedido do fornecedor. Eles conseguiram documentos de várias \*BSs\* (como \*Auto Equit\* e \*Home\*) e também do México, mas a busca por CPFs é difícil e o desempenho do RIDES está lento, o que atrasa a criação das \*queries\* ([00:08:31](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.35bxjq7djquf)).
  - **Criação do Novo MFE Mono e Problemas de Configuração**: O novo MFE mono foi criado e está em \*code review\* para análise da equipe ([00:08:31](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.35bxjq7djquf)). Houve problemas durante a criação devido ao gerador do \*microfront\* gerar arquivos de configuração com extensões incorretas, o que demandou tempo para solucionar junto com Cláudio ([00:09:57](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.zd32dlo1acol)).
  - **\*\*Necessidade de Card para \*Troubleshooting\* de Liberação para Produção\*\***: Será criado um card de acompanhamento, e não de execução, para um problema de \*troubleshooting\* de liberação para produção, que exigirá análise e tempo da equipe em colaboração com o time de \*decision risk solutions\* ([00:09:57](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.zd32dlo1acol)). Luiz Morais sugeriu que, se o novo MFE subir sem estar configurado no fluxo do \*customer journey web\*, ele não será usado por ninguém, o que pode ser a forma ideal de liberá-lo sem impacto na produção. Gustavo Akira Uekita concordou que isso é necessário para a liberação em produção, pois, sem essa resolução, o time de \*Risk\* não permitirá a implantação ([00:11:19](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.eqjcg9gsi389)).
  - **\*\*Padrão de Compartilhamento de \*Pull Requests\*\*\***: Gustavo Akira Uekita planeja colocar o \*pull request\* para análise do time de \*decision\* no grupo deles e propôs que o time comece a adicionar \*pull requests\* no canal da tribo (\*core component code review\*) e não apenas no da \*squad\*, para aumentar a visibilidade e seguir o padrão da tribo. Eles notaram que o canal da tribo é manual e necessita dessa ação ([00:12:26](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.armckob56tai)).
  - **Revisões de Documentação e Controle de Cotas**: Luiz Morais informou que, apesar do horário, revisou a documentação enviada por Gustavo Akira Uekita e fez alguns comentários ([00:13:28](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.cx0mf62ntf2l)). Luiz Morais também revisou o controle de cotas, fez sugestões que Gustavo Akira Uekita aplicou, e notou que outras alterações foram enviadas para nova revisão ([00:14:44](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.udhrppu5bpe1)).
  - **Acompanhamento do Teste do Driver da Único e Biometria**: Luiz Morais está acompanhando o teste do driver da Único, que apresenta problemas de falta de \*output\* e \*additional decisions\*. Eles pediram a Zagueta para verificar a situação e realizaram outros testes com diferentes CPFs. Luiz Morais também criou o módulo (\*package\*) do \*widget\* de biometria para o novo \*monorepo\*, abriu o \*PR\* como \*draft\* devido a reclamações das \*actions\* e \*linters\*, e agora voltará a se dedicar à biometria da Único para finalizar o card ([00:14:44](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.udhrppu5bpe1)).
  - **Atualização da Observabilidade para Data Dog Run**: Luiz Morais destacou que a documentação de observabilidade foi alterada de \*mixpanel\* e \*segments\* para \*data dog run\*, informando que a implementação será acompanhada, mas realizada posteriormente ([00:16:21](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.ro518y7loduf)).
  - **Estratégia de Criação de Novo MFE e Módulo de Biometria**: Gustavo Akira Uekita esclareceu que estão criando um novo MFE e um novo módulo chamado \*biometric capture\* dentro de \*Customer Journey\* para não impactar a produção e permitir testes e variações sem alterar a esteira vigente ([00:16:21](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.ro518y7loduf)). Luiz Morais confirmou que o módulo \*biometric\* existente é um \*placeholder\* de teste e será substituído pelo \*biometric capture\* ([00:17:44](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.4pcqchxt1ngc)).
  - **Esclarecimento sobre a Dependência de Decisioning para Informações da Único**: Gustavo Akira Uekita e Luiz Morais discutiram a situação da Único, concluindo que o problema de ausência de \*output\* não é com a implementação do Trust. A disponibilização das informações para o Crivo é responsabilidade do \*Decisioning\*, que busca os \*outputs\* e gera o \*additional decision\* ([00:17:44](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.4pcqchxt1ngc)). O time Trust atua em casos de raras exceções (como \*face match\*) ou problemas na ingestão de documentoscopia, mas a falha atual na comunicação entre Crivo e Decisioning, especialmente nos \*drivers\* (biometria e documentoscopia), está fora do alcance do time Trust ([00:19:08](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.vgv384poauiv)).
  - **Necessidade de Atualização Recorrente do Microservice Toolkit**: Gustavo Akira Uekita sugeriu criar uma tarefa ou evento recorrente (mensalmente, possivelmente no dia 15) para atualizar o \*Microservice Toolkit\*, a fim de evitar que acumule muitas versões desatualizadas e cause quebras ([00:22:09](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.o7ohe4xqkpaz)). Luiz Morais e Erika Miwa Takahama concordaram que a atualização é necessária quando contratos de API ou eventos mudam ([00:23:15](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.rn9mz2qba9qu)).
  - **Ideia de Automatização do Microservice Toolkit e Criação de Spike**: Luiz Morais propôs a criação de um \*skill\* para confrontar os contratos de \*Trust\* com o \*Microservice Toolkit\*, gerando um \*PR\* de forma automatizada. Embora seja um bom caso de uso e evolua o \*harness\* da equipe, eles reconheceram a falta de tempo atual, com Gustavo Akira Uekita envolvido em três atividades (controle de cotas, base de testes e \*microfront\*), e decidiram criar um card no \*backlog\* ou um \*Spike\* para analisar o tempo e o esforço necessários para essa automatização ([00:24:07](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.rf28m5386k8v)) ([00:29:06](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.i5bv5kcstofl)).
  - **Alerta de Excesso de Notificações do Datadog**: Gustavo Akira Uekita mencionou que o Datadog no Slack está gerando muitas notificações, o que está causando ruído, e sugeriu que o time de Catel converse com eles para encontrar uma solução mais efetiva ([00:26:14](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.cxcbwzg7tzyw)).
  - **\*\*Discussão sobre \*Harness\* Supervisionado e Automatização\*\***: Eles concordaram que a automação através de \*harness\* é um próximo foco para a equipe, mas com a ressalva de que a automação não deve ser 100% devido à necessidade de supervisão humana em etapas de análise e aprovação, especialmente em um \*workflow\* que exige muita análise ([00:35:13](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.glqp2bh7ty8c)). Luiz Morais sugeriu um \*harness\* supervisionado que pode criar a \*branch\* da tarefa, buscar documentações, e criar um plano, permitindo que a equipe analise e aprove o plano antes que o \*harness\* execute e abra o \*PR\* ([00:41:05](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.nvjd6wz0u1j7)).
  - **\*\*Exploração de \*Live Artifacts\* e Novas Tecnologias\*\***: Gustavo Akira Uekita mencionou que o time de Fraud está interessado em \*Live Artifacts\*, que pegam dados "vivos" para a criação de \*dashboards\* ([00:30:42](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.tkynpdej0taa)). Luiz Morais demonstrou interesse em pesquisar sobre \*Live Artifacts\* e também um novo conceito chamado \*Devin\*, que parece ser um tipo de \*harness\* para desenvolvedores ([00:31:35](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.kn6tc31encab)).
  - **Padrões de Agentes e Limitações do Auto-Refinamento**: Eles discutiram \*agent patterns\*, com Gustavo Akira Uekita mencionando um artigo sobre agentes em auto-refinamento ([00:33:30](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.wzi6ste1m66o)). A conclusão do artigo foi que, sem supervisão humana, o auto-refinamento perde objetividade, pois o agente foca apenas no que já sabe e se retroalimenta, resultando em pouca direção ([00:34:23](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.teshnom2pcyg)). Luiz Morais mencionou a necessidade de focar em \*harness\* para amadurecer a automação orquestrada e organizada ([00:35:13](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.glqp2bh7ty8c)).
  - **Testes de Multiagentes e Cooperação**: Gustavo Akira Uekita relatou ter testado em sua máquina pessoal (quase a sobrecarregando) a competição entre 16 agentes para resolver um problema de programação, com 14 ou 13 formas diferentes de solução ([00:37:28](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.q18b1n1qnu8u)). Luiz Morais mencionou que o Cloud tem recursos nativos de multiagentes e orquestração de equipes que se comunicam para resolver problemas ([00:38:41](https://docs.google.com/document/d/1tta6rH8NpgSMZl24Y1m8pHP_7f2aLhblAhUWd72vuHc/edit?ouid=108913238464406425154#heading=h.ll8g9qjmmn6x)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=u_HEuJjRCsO7serZF5BLDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 7 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:07:18

   
**Gustavo Akira Uekita:** Já fiz a mudanças para as filas, já escrevi as praticamente todas as mudanças que o Luiz pediu. Só peço que ele veja de novo o Spike depois, quando der tempo. Como a gente não vai atacar isso no momento, eu acho que tá tudo bem. A base de testes de renda e residência para fraude risk, eu fiz uma base de testes já, só que o time de fraude risk, eles precisam que tudo tenha CPF, como antigamente nem auto nem colocavam CPFs dentro lá de document, eu tô tendo que caçar um jeito de descobrir o CPF das pessoas.  
**Luiz Morais:** Tem que relacionar.  
**Gustavo Akira Uekita:** Isso é um pouquinho,  
**Luiz Morais:** Tá fazendo o quê?  
**Gustavo Akira Uekita:** um pouquinho difícil.  
**Luiz Morais:** Uma query. É, se fosse eh pelo Rest ou Bom,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** se for pelo Rides é bom salvar lá,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** poder depois passar o link,  
**Gustavo Akira Uekita:** Ah, eu vou salvar assim, eu vou.  
**Luiz Morais:** viu?  
**Gustavo Akira Uekita:** Eh, tem vários índices do RIDES que eu tenho que é bom para vocês terem. Eu vou salvar tudo e deixar lá em documentado em trust para facilitar futuras futuras consultas e criação de testes também, que querendo ou não, base de teste é uma coisa que a gente faz bastante para fraud risk,  
   
 

### 00:08:31

   
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** porque eles precisam fazer back test, etc. Eh, dessa vez só não entendi porque precisa do CPF para fazer um OCR, mas tudo bem. Eh, não tem nenhuma parte de validação em OCR, então não entendi muito bem, mas já que o fornecedor pediu,  
**Luiz Morais:** a menos que seja para facilitar alguma consulta futura de alguma coisa subsequente  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** que eles vão fazer, né?  
**Gustavo Akira Uekita:** mas teste, né? Não sei se faz muito sentido, mas já que Fr pediu, eu vou tentar fazer.  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** Ah, eu consegui documentos de várias BS, então eu consegui desde eh documentos de autofim, Auto Equit, Home, ã, MX eh México também eu consegui alguns documentos. Eu não, aí eu já vou vou fazer esse filtrar mais e tentar descobrir o CPF dos caras, mas não garanto nada porque é bem difícil. Eh, e se o RDES fosse mais rápido também ajudar. Dash é um parto para fazer quer lá. Jesus do céu. Tô tentando fazer uma quer já faz 30 minutos. E em relação a criar um novo criar MFE novo mono já fiz a criação do MFE, já fiz já tá em code review.  
   
 

### 00:09:57

   
**Gustavo Akira Uekita:** Tá lá pro pessoal dar uma analisada. Eh, teve alguns problemas no meio da criação por causa que o gerador do microfont do microfront gera alguns arquivos de configuração de forma errada com alguns, mas extensões erradas também. Isso demandou um certo tempo até eu descobrir junto com o Cláudio. Eu e o Cláudio ficou: "Tá, Cláudio, por que não funciona?" ah, não sei que configuração. Aí ele fui comodando lá, demorou uns demorou um certo tempo, mesmo com as mesmo com as questões de contexto, etc., né? O próprio gerador tava gerando errado, então até o Cloud pegar o fio da meada demorou um pouco. Eh, além disso, eu acho que eu vou criar um card para aquele problema que você me mostrou, Luiz, de trouble shooting, porque vai demandar um certo uma certa análise nossa e um certo tempo também, além de ser um card mais de acompanhamento, tá? Eu não vou criar um card de execução, vou criar mais um card de acompanhamento barra eh supervisão junto com time de decision. Time de decision risk solutions.  
**Luiz Morais:** Tem tem a ver com liberar  
**Gustavo Akira Uekita:** Eu não vou lembrar o nome certo do pessoal mais não, tá gente?  
   
 

### 00:11:19

   
**Luiz Morais:** paraa produção também ou só trxo de  
**Gustavo Akira Uekita:** E é eh é isso daí é necessário pra gente liberar pra produção a único,  
**Luiz Morais:** terra.  
**Gustavo Akira Uekita:** tá? Sem isso, o time de de Risk não vai deixar a gente ir pra produção. Eh, de  
**Luiz Morais:** Isso aí talvez aí seja bom trocar. Acho a gente vai ter que conversar bastante com os caras ultimamente, eh,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** porque, eh, pelo que eu li lá, pode ser que a gente possa mandar paraa produção, mas como não vai estar configurado no fluxo do lead form lá do customer journey web, então ele vai subir, mas não vai ser utilizado por ninguém, então vai ficar desabilitado.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Aí possa ser que seja essa forma ideal aí talvez vale até no PR os caras já devem comentar alguma coisa, né? Mas se eles não comentar, é bom a gente abrir alguma trad, alguma coisa para ficar com clareza isso. Agora os primeiros PR a gente vai conhecer muita coisa, porque se eles aprovarem,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** não aprovarem, falarem uma política é assim, a gente vai pegando mais  
**Gustavo Akira Uekita:** É como não tem muita, como tudo que tá escrito não é tão confiável assim,  
   
 

### 00:12:26

   
**Luiz Morais:** contexto  
**Gustavo Akira Uekita:** porque muda bastante em relação a algumas coisas, eu prefiro eles comentar no nossos PRs mesmo, por causa que aí eles vão saber tudo atualizado.  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** Eles se tiver alguma coisa nova que eles  
**Luiz Morais:** A gente vai inferindo,endo o contexto automaticamente,  
**Gustavo Akira Uekita:** decidirem,  
**Luiz Morais:** porque senão a gente vai perguntar muita coisa também,  
**Gustavo Akira Uekita:** é,  
**Luiz Morais:** vai ficar uma coisa boa.  
**Gustavo Akira Uekita:** vai ficar bem chato. Então eu vou colocar o pull request lá para eles analisarem depois. A, aí a gente coloca naquele grupo lá. Tanto que é uma coisa que eu queria discutir com o time depois é que a gente tem que começar a colocar os nossos pull requests no pull request da tribo, não mais só no nosso da squat, porque que acontece lá a gente tem o canal tipo request da tribo, né, que é o core component code review. Eh,  
**Luiz Morais:** O de ontem, o de ontem não apareceu.  
**Gustavo Akira Uekita:** é,  
**Luiz Morais:** Você viu se o de ontem apareceu em algum  
**Gustavo Akira Uekita:** eh,  
**Luiz Morais:** canal?  
**Gustavo Akira Uekita:** não, é que a gente coloca, a gente tem que lá colocar manual os nossos code reviews lá no  
   
 

### 00:13:28

   
**Luiz Morais:** Hum, verdade. Aquele canal lá, né?  
**Gustavo Akira Uekita:** eh o canal é manual, então a gente vai ter que colocar lá. Eh, e isso eu vou a gente tem que discutir pra gente fazer como um padrão, tá,  
**Luiz Morais:** Bon,  
**Gustavo Akira Uekita:** pessoal? Que eh basicamente é primeiro pra gente ter visibilidade, né? o pessoal vê que a gente tá trabalhando, colocando os BRs, etc. Além de ser um padrão da tribo que eu tô analisando, porque, tipo, você vai ver, todo mundo coloca lá e não é relacionado a como, por exemplo, cross squads, né?  
**Luiz Morais:** tem muito do low,  
**Gustavo Akira Uekita:** É mais  
**Luiz Morais:** low, do low application. É application tá muito misturado lá,  
**Gustavo Akira Uekita:** isso  
**Luiz Morais:** né? Ah,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** pode ser até criar um cardzinho aqui também para fazer essa configzinha no integração. Boa. Eh, e não tá, mas tá nenhuma tesc. No meu caso, eu, eh, apesar de ser já depois da hora, fiz uma review nessa, no documentação que o Gu colocou aqui também, fiz alguns comentários, já tinha até passado a hora porque eu tava focado no em finalizar o spike de da migração.  
   
 

### 00:14:44

   
**Luiz Morais:** Aí ontem eu fiz também, como a Cria falou, uma review aqui no controle de cotas, coloquei a algumas sugestões, já vi que a Kira tinha aplicado, ficou muito bom a Kira. Depois chegou umas notificaçõezinhas de outras alterações, eu vou tirar um tempo, dar uma olhada também. Ah, em paralelo, tô acompanhando inclusive hoje pela manhã com bastante ações no teste do driver da Único. Por último, teve aquela situação que não tá chegando output, nem additional decisions. Aquilo é decision decision que coloca, né? Pronto, já marquei pedir a Zagueta, ele já tá no grupo, já pedi para ele ver, já fiz outro teste, outros testes também com outro CPF, inclusive com o meu, eh, praticamente a manhã inteira ajudando nisso aí, além de troublho e nos cards que eu fiz ontem, eh, criei esse o edit de, na verdade, o módulo também chamado de packag do edit de biometria do novo monorp. Eh, já mandei, já abri o PR. Ah, no final do dia o as actions lá, os links reclamaram um pouquinho, então eu deixei até o PR como draft para poder olhar direito e aí ã vou voltar dessa esse envolvimento que eu tava com a biometria da Ô para finalizar esse cardzinho aqui, pegar o próximo.  
   
 

### 00:16:21

   
**Luiz Morais:** Fora isso, sem os deles. Só falar aqui para deixar registrado na transcrição. Não sei se a Kila tá acompanhando também. A Érica tá que a questão da observabilidade, eu só tinha falado com mixpanel e mixpaniel e segments, mas mudaram a documentação para data do Dog Run.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Então nós tínhamos combinado de deixar essa implementação para depois. Estamos acompanhando. A última atualização é essa. Mudou de mix panel e segment para data do run. Vou ficar  
**Gustavo Akira Uekita:** Eh, só para ficar registrado também,  
**Luiz Morais:** acompanhando.  
**Gustavo Akira Uekita:** ã, nós estamos criando um novo mono, novo app lá, né, novo MFE, tanto com novo módulo dentro de Customer Journey, porque já existe um um lá chamado biometric, certo? Nós decidimos criar outro para não impactar produção, ou seja, pra gente não fazer nenhuma alteração na esteira já vigente, que é a V0er, se eu não me engano. E assim a gente pode ir testando, fazendo variações sem impacto nenhum com a com as esteiras, né? A gente não é impedimento para ninguém assim.  
**Luiz Morais:** Isso ficou o biometric capture nosso que nós criamos novo.  
   
 

### 00:17:44

   
**Luiz Morais:** O biometro que já tinha antes é um place holder de teste. final, a gente vai deletar esse biomet, na verdade, substituir ele pelo biometric capt.  
**Gustavo Akira Uekita:** Exato. H, outra outro ponto que eu quero deixar nessa transcrição seria a relação nossa com essa parte da Único, tá? Hã, em relação a único, nós já desenvolvemos, já está em produção. Eu vi o caso que o Luiz me passou também para ajudar no trouble shooting. Tá tudo certinho, tá lá os metadatados, tá todos, tá todas as questões certas. Teremos que ver com Decí, como o Luiz já passou para usar dito. Ã, por quê? Porque quem faz a disponibilização das informações para o crio é deciso, não é nosso. Trust não é chamado via crivo, a não ser raras exceções. Eh, como diz, por exemplo, eh, facem match. Facem realmente chama o cribo chama Trust, mas em relação à documentoscopia, à biometria, o o crio bate em decisioning para buscar as informações que são os outputs, no caso lá e com isso gera o adicional decision, que é o que está faltando, tá bom?  
   
 

### 00:19:08

   
**Gustavo Akira Uekita:** Então não haveria nenhuma ação da nossa parte. nosso suporte seria mais acompanhamento barra hãoting, né? Mas como eu não vejo nenhum problema na nossa implementação e todas as informações necessárias estão dentro do metadato, eu acredito eu que  
**Luiz Morais:** Agora esse esse output é de decision ou é de do cri? O decision coloca o input ou output.  
**Gustavo Akira Uekita:** eh é o input é é  
**Luiz Morais:** Aí tá tendo input,  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** né? está aqui. Pode não  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** estar.  
**Gustavo Akira Uekita:** pode ter algum problema dentro da do próprio motor, tá?  
**Luiz Morais:** Humum.  
**Gustavo Akira Uekita:** Outputs são questões do próprio crio.  
**Luiz Morais:** a saída dele.  
**Gustavo Akira Uekita:** Exato. Eh, o que que acontece?  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Decidem, mandam os inputs, o crivo também vem buscar via driver algumas informações dentro de Decision. Então, pensa assim, a gente tem duas formas de enviar informações pro CRIP. A gente tem as informações que a gente manda no início quando a gente começa a análise, que é isso são os chamados inputs. A gente tem a forma de segunda forma que são os drivers, que é o crivo chamando alguma PI para buscar algum tipo de informação, ou seja, a gente não manda, ele vir buscar.  
   
 

### 00:20:30

   
**Gustavo Akira Uekita:** Esses são os famosos drivers, tanto que tem o driver de biometria, driver de documentoscopia, tanto que quando bate em Decision e Decidion tá fora do ar, tem uma eh tem um erro lá de ponte indisponível. Tava tentando lembrar o nome qu e isso para nós de trust já fica um problema fora do nosso alcance, tá? Não temos, muitas das vezes não temos relações com esses tipos de erro. Raras exceções, como por exemplo, se não existir documentoscopia, deu algum problema na ingestão, aí sim realmente seria algum problema com trust. Mas no geral, quando tem algum problema nesse nesse meio de comunicação, eh, nós não temos tanto o que fazer, né? A gente já fica meio de mãos atados. Se não tiver chegando, por exemplo, o evento, porque o Decision consome o evento de Trusth, Trush aí ele consome informação, salva no banco, etc. Se não for um erro disso, a gente não tem o que fazer. é simplesmente conversar com Decid ver o que que aconteceu e passar paraa frente. E como esse traiger da Único tá demorando até que um tempo bem relevante, é bom a gente dar uma certa um certo apoio, porque querendo ou não, a gente teria a gente já terminou isso já faz um bom tempo.  
   
 

### 00:22:09

   
**Gustavo Akira Uekita:** Sendo bem sincero, eu não lembro que quando a gente terminou já faz um belo  
**Luiz Morais:** Problema é que a latência de decision é um pouco alta,  
**Gustavo Akira Uekita:** tempo.  
**Luiz Morais:** né? Agora mesmo est bem meia hora sem eles interagirem, não vamos  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** aguardar.  
**Gustavo Akira Uekita:** assim, eh, é uma questão de a gente também pensar em algumas formas de a gente fazer um trouble shooting melhor, mas é que já chega num ponto que não é mais nosso, né? Eh, não quer dizer que o problema não seja nosso, tá gente? Eu não tô falando que é tipo indiferente pra gente, é que chega num ponto que se a gente se envolv e eh  
**Luiz Morais:** tá na jurisdição deles, então nós temos que  
**Gustavo Akira Uekita:** exato. Eh, se a gente mexer muito,  
**Luiz Morais:** aguardar.  
**Gustavo Akira Uekita:** a gente começa a ter owner em decision, não faz muito no engin service, né?  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** Então não faz muito sentido. Ã, outro ponto, outro ponto que a gente tem que fazer é Microsoft to. Teve algumas atualizações Microsoft to kit, provavelmente não vai quebrar nada, mas a gente tem que manter atualizado o nosso Microsoft to kit, tá?  
   
 

### 00:23:15

   
**Gustavo Akira Uekita:** Então eu tô pensando em fazer uma tarefa recorrente pra gente pelo menos ir atualizando ele, pelo menos mês, porque senão daqui a pouquinho a gente deixa 15 versões do Microservice to kit para atualizar depois e a gente vai ver, vai quebrar, vai ser tudo.  
**Erika Miwa Takahama:** criar um evento na agenda mensal assim,  
**Gustavo Akira Uekita:** Mas é isso,  
**Erika Miwa Takahama:** talvez pra gente lembrar.  
**Gustavo Akira Uekita:** beleza, boa ideia. Eu vou criar mesmo, vou falar assim, ó. Então gente, todo dia 15 do mês a gente toda vez o Microsoft do kit para não dar  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** problema.  
**Erika Miwa Takahama:** em alto fim a gente tinha que sempre ficar atualizando a tabela FIP e aí tinha uma um invite mensal  
**Gustavo Akira Uekita:** Hum.  
**Erika Miwa Takahama:** assim que a  
**Luiz Morais:** Microsoft só precisa mudar quando eh contratos de  
**Gustavo Akira Uekita:** Bom.  
**Luiz Morais:** API é que muda, né?  
**Gustavo Akira Uekita:** Ah, sim, sim, sim, sim. Microsoft to kit.  
**Luiz Morais:** Eventos também, lembra-se eventos também, se eventos mudarem,  
**Gustavo Akira Uekita:** Não, não, não.  
**Luiz Morais:** não,  
**Gustavo Akira Uekita:** Eventos não,  
   
 

### 00:24:07

   
**Luiz Morais:** só contratos de API,  
**Gustavo Akira Uekita:** só contant.  
**Luiz Morais:** nós poderíamos criar também um skill para isso. Skill que ele consultaria os contratos de trusth, confrontaria com Microsoft e a gente podia criar alguma rotina para fazer isso e gerar um PR e a gente criaria um harness  
**Gustavo Akira Uekita:** Cara,  
**Luiz Morais:** automatizado.  
**Gustavo Akira Uekita:** é, é, é, é, é, é que assim, eu, eu super concordo, só não temos tempo mesmo.  
**Luiz Morais:** É, a gente precisa tirar esse tempinho aí, né? Criar essa rotina que chama essa skill.  
**Gustavo Akira Uekita:** É de um de outro  
**Luiz Morais:** A skill que a skill faria comprontaria os contratos com o Turquit e aí  
**Gustavo Akira Uekita:** e veria se dá atualizar ou  
**Luiz Morais:** geraria um geraria uma alteração.  
**Gustavo Akira Uekita:** não  
**Luiz Morais:** Comit abriria um PR e aí a gente diria, olha, 100% automatizado.  
**Gustavo Akira Uekita:** 100% não, a gente ainda tem que fazer review, mas sim, faz muito  
**Luiz Morais:** É, só falta o aprove.  
**Gustavo Akira Uekita:** sentido.  
**Luiz Morais:** Mas cara, isso seria um bom case, cara.  
**Gustavo Akira Uekita:** Sim, é um ótimo case. Essa é a questão que a gente realmente tá com muita coisa para fazer.  
   
 

### 00:25:05

   
**Gustavo Akira Uekita:** Eh, eu tô tocando três atividades diferentes.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Eh, o controle de quatro de biometria já fui, né? Mas base de teste tá realmente tirando um tempo bem bem grande junto com a cria junto com as coisas do microfront.  
**Luiz Morais:** é bom. Vou deixar um card no backlog aqui pra gente não esquecer porque realmente é difícil focar  
**Gustavo Akira Uekita:** Boa.  
**Luiz Morais:** no inclusive na migração, senão a gente vai atrasar, né? Essas melhorias não tá precisando agora.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Mas seria um bom case tanto para para muitas coisas aqui, né, paraa evolução do harness aqui da gente utilizar mais IAS,  
**Gustavo Akira Uekita:** Não. Sim.  
**Luiz Morais:** quanto também para resolver esse problema de uma forma automatizada também.  
**Gustavo Akira Uekita:** Eh, não. Sim, é um ótimo case. Eu acho que é uma boa ideia. só a questão de que a gente realmente tá sem eh tá com um corpo tempo bem curto em relação às entregas. Eh, e também porque basicamente a gente tem bastante tem bastante coisa para fazer junto com os spikes que a gente tá terminando, junto com a análise de outras coisas. A gente nem sabe muito bem como funciona o o esqueci o nome, customer journey, né?  
   
 

### 00:26:14

   
**Gustavo Akira Uekita:** A gente não sabe os problemas que podem vir, mas super concordo que a gente tem que automatizar mais coisas. Eu tô eu tô analisando algumas questões também do datadog no not que tá apitando muito e o não para de fazer não para de enviar a meia pra gente. Vocês viram os últimos 500 e-mails que teve desde  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** ontem.  
**Luiz Morais:** a galera de Catel precisa conversar com eles para fazer algo mais efetivo, porque aquilo ali É só para ruído  
**Gustavo Akira Uekita:** É só sujeira, cara.  
**Luiz Morais:** mesmo.  
**Gustavo Akira Uekita:** Eh, tão tão apitando desde 10 horas da noite de ontem. Não faz muito  
**Luiz Morais:** Mas agora voltando aqui, ó, cheg lembrei,  
**Gustavo Akira Uekita:** sentido.  
**Luiz Morais:** se alguém perguntar como é que tá o nosso harness aqui, a gente fala que já tem mapeado eh fluxo de ponta a ponto automatizado aqui. Se vamos implementar é legal.  
**Gustavo Akira Uekita:** Só é só uma questão.  
**Luiz Morais:** Quando chegar esse tempo vai ser gostoso fazer desenvolver esse harness  
**Gustavo Akira Uekita:** Sim, que vai ser só a gente só precisa de tempo.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** Só isso.  
   
 

### 00:27:15

   
**Luiz Morais:** Eh, não tem muita necessidade agora da gente fazer imediatamente,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** né? Então nós vamos deixar uma  
**Gustavo Akira Uekita:** Não.  
**Luiz Morais:** piada.  
**Gustavo Akira Uekita:** Sim, sim, sim. Mas tipo, eu eu adoro a ideia. Só acho é só realmente a gente só não tem tempo que tempo é uma coisa que  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** tá difícil de  
**Erika Miwa Takahama:** Mas essas coisas,  
**Luiz Morais:** priorizar isso agora seria de mail.  
**Gustavo Akira Uekita:** conseguir.  
**Erika Miwa Takahama:** eh, só pra gente não esquecer, será que não é bom criar algum tipo de tesque para talvez automatizar isso? Alguma coisa assim?  
**Luiz Morais:** Vou deixar essa tes que vou deixar essa tesque já com essas informações todas,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** até porque demonstra que a gente tá alinhado essa AI first e tudo.  
**Gustavo Akira Uekita:** Depois, né?  
**Luiz Morais:** A gente já tá utilizando muita coisa no nosso highless local, meio manual, meio analítico, com skills, mais skills, agentes, etc.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** E aí um R mais automatizado, como vai ficar parecido com que o pessoal lá do workshop, não sei se Eric entrou também, aquele workshop de de A que teve do Cloud,  
   
 

### 00:28:11

   
**Gustavo Akira Uekita:** Это  
**Luiz Morais:** c daquele jeito ali. Basicamente a gente vai chegar V ver o PR,  
**Erika Miwa Takahama:** Se te ensina Nou  
**Luiz Morais:** chegar V o PR. Aí tem várias formas, forma menos automatizada, como aquela menos orquestrada do que aquela, que seria simplesmente uma rotina chamar skill, que gera o commit, que abre o PR. Ah, e teria aquela forma com o aquele orquestrador de Harnes que ela colocaria a spec dizendo como fazer aquilo. A spec rodaria o agente, o agente também faria a análise, o commit e abriria o PR. Eh, vamos avaliar, né, o tempo, né?  
**Gustavo Akira Uekita:** Far o  
**Luiz Morais:** Se a gente puder já criar um harness, se a gente já puder criar um usar um orquestrador de harness como aquele,  
**Gustavo Akira Uekita:** tempo.  
**Luiz Morais:** porque já abre, já fica pronto, estruturado para outras coisas. Mas se o custo for muito alto, não vai valer a pena. Agora vale esse tradeof. Acho que é bom deixar na tesque para analisar essas duas opções, né? Ou outras também,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** mas é legal.  
**Gustavo Akira Uekita:** a gente tem que ver o que o quanto tempo a gente é spike,  
   
 

### 00:29:06

   
**Luiz Morais:** Até um spikezinho. Talvez um spike. Boa. Acho que melhor. Um spike,  
**Gustavo Akira Uekita:** né, cara?  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Sendo ou não, a gente tá quase fazendo uma, entre aspas, uma poque, né,  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** querendo ou não. Então é bom a gente ter um spike pra gente avaliar tanto tempo  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** quanto tempo que a gente vai despender, né? Porque tipo assim,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** o o geek vai decidir isso no final, né?  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Porque o quanto tempo a gente vai poder ter também.  
**Luiz Morais:** cara, mas eu acho que com um dia dois daria para fazer isso e ficaria bem legal. A gente sempre até tentado em fazer,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** mas vamos nos segurar a nossa vontade de vamos controlar nosso  
**Gustavo Akira Uekita:** não, não, não faça. Se segure.  
**Luiz Morais:** ovo  
**Gustavo Akira Uekita:** Vamos, se segure.  
**Luiz Morais:** enig.  
**Gustavo Akira Uekita:** A gente tem mais coisa para entregar. Se tiver nada de trabalhar à noite, nada de trabalhar sábado e nada de trabalhar domingo.  
   
 

### 00:29:52

   
**Gustavo Akira Uekita:** Eu não quero PR domingo, hein, pessoal. Já vi vocês abrindo PR domingo. Eu estava em outro lugar, eu vi as notificação no mês like.  
**Luiz Morais:** Abri o PR domingo.  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** Mas é porque eu tava, eu queria adiantar paraa segunda para não adiantar o projeto.  
**Gustavo Akira Uekita:** sei, mas não precisa,  
**Luiz Morais:** Tô  
**Gustavo Akira Uekita:** cara. sendo bem sincero,  
**Luiz Morais:** brincando.  
**Gustavo Akira Uekita:** oit abri o PR 8 horas da manhã já eu já tô  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** trabalhando  
**Luiz Morais:** porque eu tava eu tinha pensado em estender para zerar o o Spike,  
**Gustavo Akira Uekita:** o Spike é  
**Luiz Morais:** estender sexta, aí chegou umas visitas aqui,  
**Gustavo Akira Uekita:** assim.  
**Luiz Morais:** eu não pude, né? Aí o tempo que tinha eu acabei fazendo domingo.  
**Gustavo Akira Uekita:** Valeu, Érica.  
**Luiz Morais:** Valeu, Érica.  
**Gustavo Akira Uekita:** Mas cara, gosto muito da ideia. Eu acho que vale sim os cards. Eu só acho que provavelmente a gente não vai puxar agora, tá?  
**Luiz Morais:** Isso. Boa.  
   
 

### 00:30:42

   
**Luiz Morais:** Deixa aí conversar com o  
**Gustavo Akira Uekita:** Deixa pro Gui, vai que o Gui arranja um tempo pra gente,  
**Luiz Morais:** Gui.  
**Gustavo Akira Uekita:** duvido. Mas assim,  
**Luiz Morais:** Também tá interessado.  
**Gustavo Akira Uekita:** vai que ele consegue.  
**Luiz Morais:** tá interessado  
**Gustavo Akira Uekita:** Ah, cara, e outras coisas que outras coisas que eu tô vendo com o pessoal, né, que o time de Fraud tá querendo,  
**Luiz Morais:** em  
**Gustavo Akira Uekita:** eu tava, eles estavam fazendo live artifacts, né? Os live artifacts até que são legais. Eh, você já viu antes? Live artifacts é bem legal. Dá para fazer um dashboard bem legal, porque eles pegam os dados já vivos, né, para fazer dashboards, etc. Dá para fazer muita coisa legal com  
**Luiz Morais:** pega.  
**Gustavo Akira Uekita:** eles.  
**Luiz Morais:** Pega de onde? Banco. De quê? Ou é do datadog logs e métricas ou do banco?  
**Gustavo Akira Uekita:** Ele pode ele pode pegar.  
**Luiz Morais:** Pegar de  
**Gustavo Akira Uekita:** Eh, é, é, é literalmente um,  
**Luiz Morais:** tudo.  
**Gustavo Akira Uekita:** penso assim, ele é um artifact, só que ele pega o cloud e o cloud faz as conexões.  
   
 

### 00:31:35

   
**Gustavo Akira Uekita:** A questão maior é da que provavelmente eles vão fazer uma conexão com Gubages  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** para disponibilizar o arct. Eu tô assim fazer, mas é bem dificinho em algumas  
**Luiz Morais:** Eh, não,  
**Gustavo Akira Uekita:** questões.  
**Luiz Morais:** não usava muito esse live artifactor. Eh,  
**Gustavo Akira Uekita:** É que não é tanto pra gente, né?  
**Luiz Morais:** vou até anotar aqui.  
**Gustavo Akira Uekita:** É, é, é, é que tipo assim,  
**Luiz Morais:** É o quê?  
**Gustavo Akira Uekita:** é legal para quando a gente tiver faz eh um negócio bem legal  
**Luiz Morais:** para criar das mais para negócio.  
**Gustavo Akira Uekita:** para para negócio, etc. Ou é mesmo pra gente, pra gente verificar alguma coisa mais rápida aqui aqui sem abrir o datado doog. Mas assim, cara, é legal pra gente ver também, pra gente conhecer, porque eu percebo que eu tenho algumas coisas que eu nunca mexi, porque tecnicamente não serve tanta coisa pra gente, né, para eu e você,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** né? Eh, serve para mais para  
**Luiz Morais:** Eh, vou vou dar uma pesquisada esse Last Factory.  
**Gustavo Akira Uekita:** negócios.  
   
 

### 00:32:33

   
**Luiz Morais:** Aí eu já vi esse daqui, ó, já que tinha mostrado, não tinha visto ainda.  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** Vou tiar um tempo para ver se devin, devin, devin. Ai, pelo que eu entendi, explicar,  
**Gustavo Akira Uekita:** tenho que ver depois.  
**Luiz Morais:** ele é tipo um harness em movem a gente configura lá e pode ficar rodando,  
**Gustavo Akira Uekita:** Hum,  
**Luiz Morais:** fazendo processo paralelo, a gente pode rodar também,  
**Gustavo Akira Uekita:** legal.  
**Luiz Morais:** interagindo.  
**Gustavo Akira Uekita:** Caraca, não tinha visto não,  
**Luiz Morais:** E agora, cara que só tem um plano free aqui.  
**Gustavo Akira Uekita:** car.  
**Luiz Morais:** Vamos ver se funciona  
**Gustavo Akira Uekita:** Sim, eu vou ver também.  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** Mas cara, legal. É, é que tá mudando tão rápido,  
**Luiz Morais:** É tipo aquela ideia do Cloud Bot, do Cloud Bot,  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** só que isso daqui, pelo que eu entendi, é mais voltado para dev, mais para harnes mesmo.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Mas ele fica a gente trabalhando aqui o tempo inteiro.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** Vou dar uma olhadinha que eu não confesso que eu não conheço muito ainda não,  
   
 

### 00:33:30

   
**Gustavo Akira Uekita:** Just.  
**Luiz Morais:** mas é tanta novidade há que a gente tem que ver o que a gente faz, senão a gente fica gasta o tempo tudo só  
**Gustavo Akira Uekita:** Cara, é muita coisa. Todo dia tá saindo alguma coisa nova,  
**Luiz Morais:** vendo.  
**Gustavo Akira Uekita:** alguma coisa, não é? Tipo, rotina saiu essa semana da Antropic, né? Essa semana ou semana passada?  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Essa semana o pessoal já tá falando: "Não, vamos usar outra coisa, etc. Já tô sem  
**Luiz Morais:** cara, eu me lembro quando era as skills,  
**Gustavo Akira Uekita:** car  
**Luiz Morais:** mano. Ai, que criaram as skills. Que coisa massa. Parece que faz tanto tempo, mas foi faz um mês ou dois.  
**Gustavo Akira Uekita:** não faz nem três meses temos as coisas já tão Não, skill já tá ultrapassado, temos que fazer o hardness, um harness automatizado de tudo, etc. Aí o pessoal tava falando de auto refine esses dias comigo sobre a gente tava lendo um paper sobre auto refining, né, da dos agentes, o agente se autorefinar eternamente. O que que acontece?  
**Luiz Morais:** Tem um pattern que ele faz,  
   
 

### 00:34:23

   
**Gustavo Akira Uekita:** A  
**Luiz Morais:** tem um pattern que um cria,  
**Gustavo Akira Uekita:** gente  
**Luiz Morais:** outro revisa, outro refina, né? Mas é o próprio agente ou é pattern, né?  
**Gustavo Akira Uekita:** é é um é um patern de agente que ele estava ele está se autorefinando,  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** né? Tipo,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** ele em vez de ele tá refinando só o código,  
**Luiz Morais:** Ela  
**Gustavo Akira Uekita:** ele tá refinando ele mesmo com suas com se retroalimentando.  
**Luiz Morais:** tem um RPC.  
**Gustavo Akira Uekita:** O que que aconte o que que acontece?  
**Luiz Morais:** Ah,  
**Gustavo Akira Uekita:** A gente leu o paper, o paper chegou na conclusão que sem supervisão humana o autor refinamento  
**Luiz Morais:** f.  
**Gustavo Akira Uekita:** fica bem ruim. Ele perde objetividade. Ele perde objetividade. Sabe por quê? Ele fica se autorrefinirando nas coisas que ele já sabe, entre aspas. Aí ele, como ele não tem nenhum especialista para direcionar, ele fica que nem um júnior pesquisando um monte de coisa ao mesmo tempo e ele não e ele não se direciona  
   
 

### 00:35:13

   
**Luiz Morais:** Uhum. Boa.  
**Gustavo Akira Uekita:** para  
**Luiz Morais:** É verdade. Eh,  
**Gustavo Akira Uekita:** nada.  
**Luiz Morais:** eu depois ver mais alguns agent patterns. Eu peguei mais aqueles mais mais simples mesmo, o SOP, o RTI. Depois eu tenho que ver mais alguns, mas confesso que eu deixei um pouco de pate.  
**Gustavo Akira Uekita:** Угу.  
**Luiz Morais:** E agora o próxima meta é harness mesmo, tentar alguma coisa de hardness. Eu já antes eu comecei com prompt engineer, depois context engineer, aí implementar mais coisas context engineer como base conhecimento, certo? Falta até dar uma evoluída nela. E agora acho que eu vou focar em harness para tentar criar essa consciência do harness que funcion que eh funciona para o problema, resolve o problema, o harness que é ouvir engenheiro e tudo, tentar eh amadurecer mais nessa questão de Harness,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** que eu acho que é algo que tá crescendo também, conceito, pelo que eu lembro, surgiu no mês passado, mas eu acho que é algo poderoso,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** eu também acho.  
**Luiz Morais:** Porque é um nível de automação mais orquestrado e  
**Gustavo Akira Uekita:** Ô, ah,  
**Luiz Morais:** organizado,  
   
 

### 00:36:14

   
**Gustavo Akira Uekita:** bem mais organizado que o  
**Luiz Morais:** apesar de algumas eh alguns workflows como o nosso,  
**Gustavo Akira Uekita:** normal.  
**Luiz Morais:** que exige muita análise, supervisão, não dá para automatizar 100%, mas eu acredito que a gente insistir em não aplicar o Heines, a gente vai tá meio que com aquela aquele viés de conservadorismo também, porque eu, pelo que eu já senti, acho que dá assim para aplicar algum rin pra gente. R em que possa ter etapas de supervisão ali,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** algum aprove  
**Gustavo Akira Uekita:** eu acho que eu acho que sim, a gente tem muitas questões de análise, né? Querendo ou não, a gente tem que analisar muitos contextos antes de fazer qualquer alteração,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** mas eu acho que Harmisionado,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** eu acho que já tá ótimo. Por quê? Porque tecnicamente a gente não tem que desenvolver tudo, sendo bem sincero, eh, a maioria das coisas a IA vai desenvolver pra gente. Eh, na maioria do tempo supervisão sobre supervisão de tanto nossa quanto do pessoal que aprova nossos pés. Então eu acho que não tem problema desde que a gente não coloque 100 automação 100%.  
   
 

### 00:37:28

   
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** porque senão ela também vai começar a gerar uns pers eh ou não fazem sentido pro momento, porque a aí a sem supervisão provavelmente ela vai verificar pontos de  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** melhoria que tecnicamente são aceitáveis,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** mas não são urgentes. Eh, também vai ter algumas outras questões como de relação a cooperação, entre aspas.  
**Luiz Morais:** Что?  
**Gustavo Akira Uekita:** Por exemplo, se a gente quiser fazer um uma uma orquestração entre multiagentes para fazer cooperação ou competição pra gente discore. Eh, eu tava fazendo isso na minha máquina, minha máquina quase explodiu. Eh, não é a máquina da empresa, né, gente? por favor. Eu tava testando a minha máquina pessoal e a minha máquina pessoal quase explodiu porque eu rodei 16 agentes para eles tentarem fazer para eles fazerem nem meio que uma competiçãozinha de quem resolvia mais rápido. Um problema lá que eu coloquei, problema bem simples de programação, né? Tipo, eu queria que eles fizessem uma investiss máximo de trocut de 1000 requisições, eu queria que desse para fazer 1 milhão de requisições em um end point bem simples.  
   
 

### 00:38:41

   
**Gustavo Akira Uekita:** Era um point de cálculo de cálculo, só que ele batia no banco, etc. Queria ver que como eles fariam essa essa maneira de resolver, né? Os 16 agentes resolveram fazer de 14 ou 13 formas diferentes, não lembro exatamente de como eles decidiram. Eu também tava usando outros modelos, fiz algumas diferenciações, mas foi bem interessante.  
**Luiz Morais:** Cloud tu fez com Cloud.  
**Gustavo Akira Uekita:** Eu tô sim,  
**Luiz Morais:** Nossa,  
**Gustavo Akira Uekita:** eu tenho uma máquina aqui que eh dou boot para eu jogar. É, eu eu tenho Windows para eu  
**Luiz Morais:** o Cláudio tem o questão de multiagentes,  
**Gustavo Akira Uekita:** jogar.  
**Luiz Morais:** né, que pode colocar vários agentes e um agente se comunica com o outro. No open code,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** se não me engano, ele a gente termina o contexto, pode passar o o resultado dele pro outro, mas no não sei se já mudou, né, o Cláudio não multiagente que ele subir agente pode ficar trocando informação com outro, conversar com o outro como é que tá.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Mas é massa, massa.  
**Gustavo Akira Uekita:** eu só não consegui fazer cooperação ainda entre agentes.  
   
 

### 00:39:47

   
**Luiz Morais:** É, no no no cloud tem uma um recurso, se eu não me engano, é de sub eh de orquestração, sub esqueci o nome, mas tem e ele mesmo já é nativo, ele você quando você executa, ele já faz a comunicação entre subreagentes já automática.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Eh, mas basicamente um agente fica enviando o relatório pro pro gestor lá e chama até de team lead se lá uma coisa assim. E aí eles podem os outros consultarem e também pode conversar um com o  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** outro. Aí já esse aí é o time de agente,  
**Gustavo Akira Uekita:** Legal.  
**Luiz Morais:** chama time de agente porque ele é diferente do próprio subagente do do cloud ou do open  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** code. Quando a gente chama @agente, aí ele abre uma sessão, a gente vai trabalhar naquela sessão, quando terminar ele devolve pra sessão principal e a sessão principal segue. Já o time de agentes ele abre uma sessão paralela em que todos os agentes eh vai ser orquestrado por o agente que tá na sessão principal. e eles se comunicam entre si, trocam feedbacks. É uma parada bem bem bem nessa linha que tu fez aí. Só que eu acho que issa diferença só é a questão da comunicação e que já vem nativo deles.  
   
 

### 00:41:05

   
**Luiz Morais:** Agora consome uma  
**Gustavo Akira Uekita:** Hum. Uh,  
**Luiz Morais:** processamentoizada.  
**Gustavo Akira Uekita:** minha CPU tava chorando. Falando assim: "Cara, você tem certeza que você quer rodar isso?  
**Luiz Morais:** Eu sei que  
**Gustavo Akira Uekita:** Eu sou um I, eu sou um I7 de 12ª.  
**Luiz Morais:** eh  
**Gustavo Akira Uekita:** Tem certeza? Eu Ah, se vira. Boa  
**Luiz Morais:** só uma última aqui, só que ia me estend muito. Eh, mas só pra gente provocar a gente pensando,  
**Gustavo Akira Uekita:** sorte,  
**Luiz Morais:** né? Talvez a gente possa criar um hardness tipo mais supervisionado, onde a gente, por exemplo, puxando a tesque, ele já vai lá eh avalia a tesque no gira, cria brente para tesc, eh, faça consultas de documentações necessárias e crie um plano. Aí a gente começa a agir a partir do plano,  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** a gente analisa o plano e tudo, né? E aí depois do dele criar o plano, a gente aprovar o refinar juntamente com ele, a gente manda ele executar o plano. Aí depois dele executar, chama para revisão local.  
   
 

### 00:42:00

   
**Luiz Morais:** cria outros status de supervisão, revisão local, aí pode já aprovar ou pedir para refinar. E aí, ao aprovar, ele já abre o os o PR, ele mesmo faz uma um code review lá ou a faz um code review antes para não ter que  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** ficar para acelerar lá no PR, o PR fica mais limpo. E acho que daria pra gente criar assim com alguns dois ou três steps de supervisão, né? principalmente vários tipos de tarefas,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** coisas como spite, dá para fazer isso, mas teste de implementação de código talvez funcione bem. E aí a gente criar o hábito de espécie, de criar specs, talvez na tesc a gente colocar é uma sessãozinha de specs,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** especificações lá dentro da própria tag gira, tesque gira ou as specs ficarem dentro do repositório. Mas eu tenho um projeto pessoal com spec dentro do repositório e fica sujando com passar do tempo, fica repositório meio sujo, né?  
**Gustavo Akira Uekita:** Sim, eu acho que  
**Luiz Morais:** A gente puder colocar as spec dentro da própria tesc algum pattern, né?  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** E amadurecendo, mas a princípio teria que ser algo mais chuto mesmo, né?  
**Gustavo Akira Uekita:** Ah, com certeza,  
**Luiz Morais:** Só pra gente,  
**Gustavo Akira Uekita:** né? A gente a gente não pode mirar no na grande primeiro,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** porque senão a gente vai demorar dois meses, três meses pra gente refinar tudo certinho até terminar a tarefa.  
**Luiz Morais:** Isso.  
**Gustavo Akira Uekita:** Aí não dá boa.  
**Luiz Morais:** Boa. Então é isso.  
**Gustavo Akira Uekita:** Valeu,  
**Luiz Morais:** Bom papo,  
**Gustavo Akira Uekita:** Luiz.  
**Luiz Morais:** né? Valeu. Valeu mais aqui,  
**Gustavo Akira Uekita:** Até mais. Ciao. Ciao.  
**Luiz Morais:** ó. M.  
   
 

### A transcrição foi encerrada após 00:43:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr