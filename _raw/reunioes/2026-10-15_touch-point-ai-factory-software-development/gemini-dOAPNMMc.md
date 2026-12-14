# **ð Observações**  

 out. 15, 2026

## **\<Touch point\> AI Factory Software Development**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com)

Anexos [\<Touch point\> AI Factory Software Development](https://calendar.google.com/calendar/event?eid=MzVpcWM3M2Z2amJtbnZ1MGZtN2lscm5jbG9fMjAyNjEwMDhUMTYxNTAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?usp=drive_web&tab=t.iy9fkv1io8o9) 

  
  

### **Resumo**

Reunião de desenvolvimento cobriu adoção do Harness e análise de custos e telemetria via Datadog  
  
**Adoção do Harness**  
Adoção do Harness atingiu 50% com 405 Pull Requests e revisões mais rápidas. Tamanho do código gerado exigiu novos monitoramentos de qualidade.  
  
**Análise de Custos**  
Projeção de custos de inteligência artificial atingiu 13000 dólares com 62% em sessões livres. Equipe debateu formas de normalizar e otimizar esses gastos.  
  
**Telemetria e Métricas**  
Implementação de telemetria via Datadog foi aprovada para governança. Equipe decidiu focar em métricas do Jira para medir tempo real de entrega.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção gradual de telemetria de IA** O grupo concordou em iniciar o processo de telemetria e monitoramento de uso de IA ainda no mês de outubro para alguns desenvolvedores, escalando em novembro.
  - **Inclusão de Tech Principals no fórum** O fórum decidiu incluir os Tech Principals Felipe e Jonatas nas próximas reuniões.

  
  

### **Próximas etapas**

  - \[Thiago Goncalves\] Implementar telemetria: Coordenar o monitoramento do uso de ferramentas de IA com as equipes de Pessoas e Segurança para garantir visibilidade e governança. Realizar o alinhamento necessário para a implementação da ferramenta de telemetria em toda a engenharia.
  - \[Daniel Gonçalves\] Compartilhar estudo de custos: Enviar o detalhamento do estudo de custos e métricas de desempenho dos PRs para os participantes. Apresentar a visão normalizada dos custos conforme discutido durante a reunião.
  - \[A equipe\] Instrumentar telemetria: Instalar a ferramenta de telemetria em um grupo piloto de 5 a 10 desenvolvedores durante o mês de outubro. Planejar o escalonamento da coleta de dados para toda a equipe em novembro.
  - \[O grupo\] Instalar Datadog: Habilitar a coleta de dados de telemetria e logs através da ferramenta. Realizar o procedimento o quanto antes para garantir a visibilidade dos dados.
  - \[Daniel Gonçalves\] Enviar material: Compartilhar os documentos e materiais discutidos durante o encontro com os demais participantes.
  - \[O grupo\] Convidar para o fórum: Incluir Felipe e Jonatas nas próximas reuniões destinadas aos princípios.
  - \[Daniel Gonçalves\] Definir formato de compartilhamento: Estabelecer um padrão ou canal eficiente para a centralização dos materiais de referência.
  - \[Aurelio Saraiva\] Criar métricas no Jira: Desenvolver indicadores de desempenho focados no tempo de conclusão de tarefas em vez da contagem de solicitações de alteração.
  - \[Aurelio Saraiva\] Padronizar Jira: Orientar o time sobre a criação e decomposição correta de histórias e tarefas no sistema com o suporte de MUC.
  - \[Daniel Gonçalves\] Instrumentar boards: Ajustar a instrumentação dos quadros de trabalho para permitir a análise precisa do fluxo de desenvolvimento.

  
  

### **Detalhes**

**Apresentação dos Pontos de Contato de Desenvolvimento de Software**: Daniel Gonçalves iniciou o segundo ponto de contato de desenvolvimento de software apresentando o panorama geral e os avanços na área, destacando a visão de quarto trimestre apresentada na semana anterior no evento presencial. A pauta incluiu métricas de Pull Requests, uma primeira visão de custos do Harness baseada em preços de API via Bedrock, a evolução do fluxo de revisão de código com inteligência artificial e os próximos passos para os próximos 15 a 20 dias ([00:02:21](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.ftsntyf2gcgq)).

-----

**Adoção e Volume de Pull Requests via Harness**: Daniel Gonçalves apresentou os dados de adoção de Pull Requests após a obrigatoriedade divulgada em 28 de setembro, destacando que a participação de Pull Requests com Harness atingiu 50% na semana passada e 50,7% na semana atual. Em termos de volume, Daniel Gonçalves informou que foram abertos 405 Pull Requests via Harness na semana passada contra 472 na semana anterior (período de evento presencial), ponderando que equipes presenciais tendem a trabalhar menos em código durante esses eventos ([00:06:55](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.g8y8drcek99w)).

-----

**Métricas de Velocidade e Tamanho de Pull Requests**: Daniel Gonçalves abordou o lead time mediano das últimas seis semanas, indicando que Pull Requests com Harness demoraram consideravelmente menos tempo para serem concluídos na maioria das semanas, embora tenha ressaltado que isso não depende apenas da construção do código, mas também da revisão e da dinâmica de cada equipe. Em resposta ao questionamento de Eduardo Costa sobre o tamanho dos Pull Requests, Daniel Gonçalves esclareceu que os Pull Requests gerados pelo Harness tendem a ser maiores em comparação aos demais ([00:08:09](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.ijyqxjafw69a)).

-----

**Análise da Taxa de Retrabalho em Código**: Daniel Gonçalves explicou a métrica de rework rate, que mede o percentual de linhas modificadas e reescritas em até 15 dias, apontando que a taxa foi menor em algumas semanas para quem usa Harness, mas igual ou ligeiramente maior nas últimas duas semanas. Eduardo Maçan, Aurélio Saraiva e Renato Zannon discutiram que essa taxa pode ser um indicativo de atividade ou uma consequência da estrutura de Pull Requests empilhados gerada pelo Harness, onde linhas são modificadas sequencialmente, reforçando que a métrica serve como um alerta e não como uma medida determinística de problemas ([00:10:52](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.gbu7nkd2lhr8)).

-----

**Composição de Pull Requests por Tipo e Tamanho**: Daniel Gonçalves apresentou a composição de Pull Requests por tipo (funcionalidade, correção de bug, refatoração) e tamanho, apontando que a proporção de bugs foi de 38% para quem não usa Harness contra 25% para quem utiliza, o que requer monitoramento para avaliar a eficácia dos trilhos de segurança. Na composição por tamanho, Daniel Gonçalves destacou que o Harness gera proporções maiores de Pull Requests extensos, gerando mais código. Renato Zannon e Manoel Jose De Freitas Neto argumentaram que correções de bugs podem gerar múltiplos Pull Requests em pilha e que funcionalidades naturalmente exigem alterações em mais arquivos, dificultando a derivação isolada da qualidade da base de código apenas por esses números ([00:17:28](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.fthrfsltq5h4)).

-----

**Estimativa de Custos de Comandos e Uso de Tokens**: Daniel Gonçalves apresentou uma projeção de custos unitários caso o Harness operasse via API Bedrock com base no medidor de tokens, utilizando dados de início de setembro até o dia anterior, totalizando 13.000 dólares no período analisado. A análise demonstrou que 28% do custo decorre de comandos do Harness e 62% de sessões livres de conversação com o modelo. Eduardo Maçan, Thiago Goncalves e Rafael Leonardo discutiram a necessidade de normalizar esses custos e considerar o viés de seleção nas sessões mais complexas, enquanto Renato Zannon e Manoel Jose De Freitas Neto apontaram o uso ocioso e sessões livres excessivas por parte do time de desenvolvimento ([00:23:59](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.9ci6lifwdas)).

-----

**Proposta de Instrumentação de Telemetria via Datadog**: Daniel Gonçalves e Rafael Leonardo propuseram a utilização do Datadog e do agente Trajectory para coletar telemetria de uso de inteligência artificial de forma centralizada em todas as máquinas de desenvolvimento, visando rastrear custos de API e dados de uso sem depender de soluções caseiras. Rafael Leonardo esclareceu que a ferramenta funcionará como um plugin obrigatório instalado pela segurança da informação, com dados anonimizados e configuráveis para preservar a privacidade, embora o nível de invasividade inicial gere preocupações ([00:35:18](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.frbayqvf8t4n)).

-----

**Governança e Otimização de Licenças de Inteligência Artificial**: Thiago Goncalves defendeu a implementação da telemetria para toda a engenharia e áreas correlatas, argumentando que a medida trará governança, conformidade com segurança da informação e visibilidade para otimizar e gerenciar as licenças de inteligência artificial, identificando subutilizações e alocando recursos de forma eficiente. Thiago Goncalves mencionou um cálculo preliminar feito com Ricardo, Decker e Daniel Gonçalves de que um ganho de produtividade de 2,5% justificaria o custo de licenças premium para todas as pessoas desenvolvedoras ([00:40:02](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.dxnnqxgolw8w)).

-----

**Discussão sobre Detalhes Técnicos da Coleta de Telemetria**: Renato Zannon, Eduardo Maçan e Rafael Leonardo debateram aspectos técnicos da coleta de telemetria, concordando que a privacidade não é um entrave crítico para ferramentas corporativas, mas destacando que a ferramenta não deve substituir os controles formais de segurança da informação. Rafael Leonardo detalhou que o plugin Trajectory envia dados de sessões como rastreamentos para o APM do Datadog e permite enriquecimento personalizado por tags, como identificar prompts gerados via Harness através de prefixos, evitando análises semânticas custosas baseadas em modelos de linguagem ([00:44:08](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.g0c5gojx6ci6)).

-----

**Avaliação da Instalação Imediata da Ferramenta de Telemetria**: Aurélio Saraiva destacou que, como o recurso do Datadog está disponível temporariamente para testes sem custo adicional, a equipe deve instalá-lo imediatamente para coletar o máximo de dados possível, independentemente de cobranças futuras incertas. Thiago Goncalves e Daniel Gonçalves apoiaram a iniciativa de avançar com o processo de monitoramento e alinhamento com a área de pessoas e Ricardo ([00:48:07](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.ds13llr87e7q)).

-----

**Participação de Lideranças Técnicas no Fórum**: Thiago Goncalves sugeriu convidar os princípios, incluindo Felipe e Jonatas, para participarem deste fórum de desenvolvimento de software, com o apoio de Eduardo Maçan, Eduardo Costa e Aurélio Saraiva, por serem referências fundamentais para alinhar e direcionar as equipes técnicas ([00:51:05](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.vxilgt2e0cd2)).

-----

**Ajuste de Métricas para Focar no Board do Jira**: Aurélio Saraiva pontuou que a contagem de Pull Requests está se tornando vaga e irrelevante, sugerindo que a equipe comece a instrumentar métricas baseadas no board do Jira para medir o tempo real que uma tarefa ou história leva para ficar pronta, em vez de focar apenas no volume de código gerado. Daniel Gonçalves concordou em estruturar essa medição, e Aurélio Saraiva se colocou à disposição para ajudar a montar consultas para identificar gargalos e retroalimentar o processo ([00:53:02](https://docs.google.com/document/d/19renDkKWVGdr_Jerzut1-KdpACXHpgX0pC-dOAPNMMc/edit?ouid=108913238464406425154#heading=h.aa6q897tie54)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=8KVpYpviftiHXPb5qookDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 15, 2026

## **\<Touch point\> AI Factory Software Development - Transcrição**

### **00:00:42**

  

**Thiago Goncalves:** pensando como é que vou pintar agora, se eu vou no rolo, se eu vou no É, aí eu não faço muita ideia não também, viu? Tem que fazer um texto agora. E aí, Dani?

**Daniel Gonçalves:** E aí, beleza?

**Thiago Goncalves:** Beleza? E você?

**Daniel Gonçalves:** Tudo certo também?

**Thiago Goncalves:** E aí, Marcã?

**Eduardo Maçan:** E aí, tudo bem?

**Thiago Goncalves:** Bom,

**Manoel Jose De Freitas Neto:** E aí, gente,

**Thiago Goncalves:** e aí, Manuel, tudo bem?

**Manoel Jose De Freitas Neto:** tudo bom, gente?

**Marcos Masuchi:** E pessoal, ordem

**Daniel Gonçalves:** S

**Thiago Goncalves:** F

**Marcos Masuchi:** fala Á.

**Daniel Gonçalves:** Esse horário de reunião é bom, né? Logo depois do almoço.

**Eduardo Maçan:** Fale por si. Eu ainda não mostrei.

**Thiago Goncalves:** É, nem da churrasqueira eu saí ainda. Ainda tô no churrasqueiro.

**Marcos Masuchi:** É mesmo, né? Parece aqueles aqueles aré gourmet.

**Manoel Jose De Freitas Neto:** O Thiagotá fazendo churrasco ainda. M.

**Thiago Goncalves:** Tô fazendo churrasco aqui, ó. tá com a fraldinha na no fogo aqui, ó.

**Eduardo Costa:** Á, tudo bem?

  
  

### **00:02:21**

  

**Marcos Masuchi:** Ah. Yeah.

**Daniel Gonçalves:** Vai aí, esperar se vai chegar mais gente. Parece que todo mundo confirmou, então guardar um pouquinho aqui.

**Thiago Goncalves:** que o Ricardo não confirmou e a Nalu tô com dúvida se ela tá tá online aí hoje. Não sei falar, mas dá 5 minutinhos e a gente começa.

**Manoel Jose De Freitas Neto:** Gente, só falar que eu provavelmente vou ter que me aventar um pouquinho para receber meus cachorros doi que era eles aqui agora,

**Daniel Gonçalves:** C'est problemas.

**Aurelio Saraiva:** E pessoal, boa tarde.

**Daniel Gonçalves:** Boa tarde.

**Marcos Masuchi:** No.

**Thiago Goncalves:** Acho que deu 5 minutinhos. Bora.

**Daniel Gonçalves:** É, vai dar 1:20, mas começar aqui. Bom, pessoal, essa aqui é a segunda otouch point que a gente tá fazendo de software development. A ideia que é trazer um panorama da de alguns avanços que a gente tem feito.

**Eduardo Maçan:** Tá

**Daniel Gonçalves:** Eh, semana passada lá no Inerson, a maioria daqui também participou de uma visão de Q4 do que que a gente almeja ali como factory eh como um todo ali pra área de software development.

  
  

### **00:05:33**

  

**Daniel Gonçalves:** Ah, aqui algumas coisas podem estar um pouco repetíveis, mas o que eu quis trazer aqui, diferente da semana passada, é um deep dive de alguns pontos que a gente tem trabalhado no detalhe. Eh, aí a ideia aqui é trazer algumas métricas. Eh, a gente tem hoje também um primeira visão de custo do Harnes, né? Tipo, não um custo na prática, porque o Harness ele roda hoje local na máquina do dev,mas a ideia é trazer quanto ele custaria se ele fosse rodado via um API pricing eh via bedrock, que é onde a gente tem eh sintetizado ali as chamadas de API por para consumo de tokens, no geral ali em questão de IA,trazer um pouco de evoluções que a gente tem feito no fluxo de revisão de código com IA. onde que a gente tá hoje, se a gente olha a visão de praia ali daquele fluxo 100% e afins. E próximos passos, né, do que que a gente vai trabalhar aqui nos próximos 15 dias, 20 dias até o nosso próximo toach point. Eh, aqui eu quis trazer algumas métricas comparativas do dos PRs que são abertos via harness versus os PS que são abertos via por harness, né?

  
  

### **00:06:55**

  

**Daniel Gonçalves:** Eh, se a gente olha na doção de PRs, né? Eh, a gente tem a obrigatoriedade do Harness divulgada ali dia 28/09, né, que foi no fim do mês de setembro. E desde então a gente tem aumentado o share de PS com harness. Eh, se a gente pega o share total, né, semana passada foi a primeira semana que a gente bateu 50% do volume de PRcom harness. Essa semana ainda é uma prévia, mas ela também já está batendo acima desse 50,7%. Eh, aqui é uma uma visão de volume, né? Tipo, semana passada foram 405 PRs abertos via Harness. versus 472 PRS na semana anterior. Semana passada foi semana de in person. Eh, não dá para deduzir que foi por ser semana de person, às vezes a galera abriu menos PR e assim, mas eh tende, pelo menos dos times que eu já liderei, a gente trabalhar menos em código nas semanas presenciais, né? Então pode ter um pouco da esse delta eh pequeno ali na de uma semana para outra. pode ser em relação a a essa questão.

  
  

### **00:08:09**

  

**Daniel Gonçalves:** Se a gente olha a outras métricas agora, né, tipo uma métrica de velocidade e uma métrica de qualidade. Ah, de velocidade, que é o lead time mediano, eh, das últimas seis semanas, eh, o lead time mediano de PR abertos via harness, ele bateu de quem não usa harness em apenas uma semana. foi a semana do dia 14/09 e das outras semanas os PRs via Arnas, eles foram consideravelmente eh demoraram consideravelmente menos tempo para seremados via via se a gente compara com os P que não são via harness. Só que aqui eh vale um disclaimer que não dá para deduzir, que foi por conta de uma uso do Hares ou não, que o PR ele demora mais ou menos tempo para ele ser concluído, porque a gente tem algumas etapas que não dependem unicamente da construção do código, dependem de uma revisão de PR, por exemplo, que atualmente ela não é feita eh de forma automatizada, né?

**Manoel Jose De Freitas Neto:** Tur

**Daniel Gonçalves:** a gente tem tá trabalhando alguns pontos ali que eu vou falar mais à frente, mas o tempo de vida do PR ele não necessariamente eh é menor por conta do uso do Harness, ele pode ser menor por conta da característica daquele time e da característica daquele momento, daqueles péss que às vezes podem estar sendo mais ágeis para serem eh revisados, emergeados e afins.

  
  

### **00:09:35**

  

**Daniel Gonçalves:** E não necessariamente que é uma pelo input via harness. F.

**Eduardo Costa:** aqui sobre os PRs que foram abertos com harness, eh, são casos que o harness foi usado também de outras etapas do fluxo, até mesmo na definição do tamanho das tarefas ou não necessariamente. Eu pergunto porque eh não sei se vocês chegaram a avaliar a diferença do tamanho dos perrs também, né? E aí na teoria pers menores tendem a ser mais fácis de revisar e ter um lead time menor.

**Daniel Gonçalves:** Tem dois slides paraa frente, eu mostro comparativo de sizing dos PRs, só que curiosamente os PRs do Harness eles estão bem maiores do que quem não usa, que é até um ponto de melhoria que a gente tem que fazer eh pensar ali no Harness, mas eh isso é curioso, não acompanhou, né? tipo, não são necessariamente PRs menores que estão com digitar mediano menor. Então, eh, essa não existe essa correlação para esse porquinho.

**Rafael Leonardo:** Eh, minha dúvida só em relação ao método de cálculo. Aqui, a gente tá olhando essencialmente para métricas do P request analyzer, né?

  
  

### **00:10:52**

  

**Daniel Gonçalves:** Sim. É desde o primeiro comitar.

**Rafael Leonardo:** Boa.

**Thiago Goncalves:** Ô Dani, só um ponto só. Eu sei que você trouxe que não dá pra gente dizer muito, eh, afirmar, tipo, conseguimos ter ganho de velocidade de 30% se você usar o Hern e Fins, mas acho que de modo geral são bons sinais. Não dá pra gente afirmar e cravar, mas são bons sinais porque os pontos que você trouxe, tipo, ah, pode ser a dinâmica do time, afins, no na barra cinza também você tem as mesmas dinâmicas, né? Porque tá todo mundo utilizando, então não é um time específico que tá só trabalhando com harness e afin

**Daniel Gonçalves:** É isso. É verdade. Eh, uma outra métrica que é legal de acompanhar, que aí não é velocidade, é mais de qualidade do código, que é a rework rate, eh, que é a quantidade, na verdade, o percentual de linhas que foram modificadas aqui daquele trecho, que foram reescritas em até 15 dias, né? Tipo, se aquele que que essa métrica costuma querer saber, né? Tipo, se aquela alteração de código ela sobreviveu, né?

  
  

### **00:12:04**

  

**Daniel Gonçalves:** Tipo, ela teve que em pouco tempo teve que ser reescrita por conta, seja de evoluir uma feature ou de fazer alguma correção ou de fazer qualquer coisa aqui naquele trecho que pode justificar uma reescrita de código. Essa métrica sozinha, ela não quer dizer que, tipo, ah, um rework rate alto, eh, quer dizer que eu tô com uma má prática, né? construção de software, coisas desse tipo, não necessariamente, né? Tipo, um time que tá construindo um software eh ou uma aplicação ali do zero ou ela tá sendo constantemente evoluída por conta de ser uma característica daquele momento, igual, sei lá, o time de cartão tá evoluindo um trecho ali muito específico que tá sendo eh recebendo contribuições de diversos desenvolvedores diversos pontos. há uma um risco daquele daquele repositório, daquele time estar com rework rate consideravelmente alto. Então, eh, essa métrica sozinha, ela não explica que ela que algo está ruim ou bom. Isso depende também do percentual de bugs, percentual de outras pontos ali. Só que aqui é legal de falar que o work rate para quem usa harness em algumas semanas ele foi menor.

  
  

### **00:13:18**

  

**Daniel Gonçalves:** Em nas últimas duas semanas ele ou foi igual ou ele foi um pouquinho maior que quem não usa o Harns.

**Eduardo Maçan:** Mas eu acho que por ser a terra É, respondendo ali o a trad ali do Zanon e Aurélio, por ser após o Merd, né, eu acho que é que esse é um é um cálculo que faz sentido assim como um bad smell se tiver alta e ele pode não explicar alguma coisa. era uma métrica das mais interessantes que a gente tinha no Code Climate, que eu acho que é legal a gente continuar acompanhando. Eh, mas bacana que a gente conseguiu transportar isso. Era uma das que eu tinha dor de perder quando a gente decidiu sair do Code Climate.

**Daniel Gonçalves:** Вот.

**Aurelio Saraiva:** É só só trazendo um complemento aqui nesse ponto Maçanassim é assim vale a pena acompanhar tá mas ela não necessariamente é um algo ruim tá isso também é uma consequência da forma de trabalhar que o Harnes traz ou seja né o Harnes pega uma matéria grande e ele eh por padrão ali assim uma estrutura, ele abre vários PRs em forma de stack, ou seja, ele faz um empilhamento de PRs, né, em si.

  
  

### **00:14:26**

  

**Aurelio Saraiva:** Então é é natural, né, eh, que um PR modifique a mesma linha do que o outro numa numa ficha em si que eu tô trabalhando, sabe? Ou seja, conforme eu tô merergiando os PRs, né, de certa forma, eu tô reescrevendo aquela linha 2, 3 minutos depois, porque o outro PRtá vindo sobrecrevendo aí aquela mesma linha, sabe? Então, eh, é algo pra gente olhar,

**Eduardo Maçan:** Tá.

**Aurelio Saraiva:** mas não necessariamente eh tem eh tem um ponto ruim aqui, tá? É uma forma de trabalhar o RZN que forçou isso,

**Eduardo Maçan:** Tá. Então, talvez a a granularidade,

**Aurelio Saraiva:** uma hipótese, tá?

**Eduardo Maçan:** tipo, o não é não quer dizer uma reescrita grande, de repente uma linha modificada acaba contando com dentro do mesmo trecho ali entre

**Aurelio Saraiva:** Sim, sim, sim.

**Eduardo Maçan:** BR.

**Aurelio Saraiva:** Porque porque a linha é modificada, tá? Então assim, esse cálculo não modifica,

**Eduardo Maçan:** É tipo um comentário que ele não botou.

**Aurelio Saraiva:** tipo, ah, esse método foi modificado dentro de tanto tempo, não, ele modifica eh quanto que essa linha foi modificada dentro do intervalo de tempo,

  
  

### **00:15:20**

  

**Eduardo Maçan:** Ah, tá.

**Aurelio Saraiva:** né?

**Eduardo Maçan:** É bom.

**Aurelio Saraiva:** Então, é é muito frágil,

**Eduardo Maçan:** Nesse caso é um

**Aurelio Saraiva:** sabe? Quando eu tenho vários perros empilhado, né? Eh, eh, seria natural eu editar a mesma linha várias vezes, né,

**Eduardo Maçan:** É, mas é como eu disse,

**Aurelio Saraiva:** dependendo da da ficha.

**Eduardo Maçan:** ela é pode indicar um smell, mas não necessariamente ela é determinística e indicar um problema.

**Aurelio Saraiva:** Sim.

**Renato Zannon:** Aí pode ser só um indicativo de atividade, né, dentro daquele eh daquela linha, daqueles arquivos, enfim, que pode ser só porque a gente tá continua desenvolvendo. Eh, mas uma métrica que eu já vi que é que é interessante consegue atacar isso pelo menos em parte, olhar a chur do tempo, né? Então, na verdade, a a linha ser reescrita em até 15 dias para mim pode só id e indicar que a gente tá trabalhando naquela feature. Agora, se eu tenho determinado arquivo que, cara, uma vez por mês a gente mexe nele, para mim é um smell maior. É uma questão de modularização que não tá acontecendo, open closet que não tá sendo respeitado, por exemplo.

  
  

### **00:16:18**

  

**Renato Zannon:** Frequentemente eu tenho que abrir aquele módulo e alterar o mesmo módulo de novo.

**Daniel Gonçalves:** Sim, com certeza. E vale dizer também até um ponto que o Maron trouxe que a gente lá no Cloud Climate eh essa o método de cálculo do rework rate, ele era proprietário deles, né? Então, a gente não tinha necessariamente como a forma como que eles estavam calculando o rework rate. A gente transpôs isso pro pro request analyzer, a gente tinha feito, acreditas, né, como uma forma de cálculo e depois a gente reformulou ela para ficar mais coerente com alguns benchmarks de mercado. Então, para acreditas, a gente ainda tá construindo o baseline dessa métrica. Então,

**Eduardo Maçan:** Угуm.

**Daniel Gonçalves:** tipo, eu não consigo dizer se 10% é um baseline bom ou ruim. baseado nessa forma de cálculo que a gente tem hoje, que ela tá bem recente. Foi em agosto, setembro, não, em agosto que a gente colocou ela na ativa ali, sabe?

**Eduardo Maçan:** Beleza.

**Daniel Gonçalves:** Boa. Aí aqui foi até um ponto que o Edu perguntou ali atrás, que é a composição dos PRs por tipo, né?

  
  

### **00:17:28**

  

**Daniel Gonçalves:** Se é feiture, bug ou refactory, para quem usa harness, para quem não usa e a composição dos PS por tamanho, né? XS, S, eh, medium, XL, XXL. Eh, se a gente olha o percentual de features, aí também pode ser uma característica do time que tá, os times que estão trabalhando com Harness podem ser times eh, de produtos mais customer facing e por consequência às vezes eh estejam escrevendo um pouco mais de P do tipo fitry ou e Ah. fins aqui o delta não é tão alto. Eh, só que se a gente olha o delta de bugs para quem eh coda sem sem harness e coda com harness tem um share de de bugs ali consideravelmente diferente, né? Se a gente comparar a última semana, eh, para quem não usa o harness foi de 38%, para quem utiliza o harness foi de 25%. Isso aqui é um ponto que vale a gente acompanhar para entender se é de fato são bugs que estão sendo eh corrigidos e e criados ali com código escrito sem harness, porque o harness, pelo menos em teoria, ele prevê eh vários guard rails para prevenir ali eh a criação de smells em produção, né?

  
  

### **00:18:44**

  

**Daniel Gonçalves:** Então, se a p se algum time, né, alguma estrutura esteja usando Iar sem harness, ele tem um share de bugs maior, eh, e se esse time passa a utilizar o harness depois eh de algum tempo, que é um ponto que eu vou trazer em outro estudo aqui, se esse percentual reduz ou é uma característica daquele produto naquele momento, daquele time, eh, que de fato pode estar trabalhando em cató, em algumas outras frentes que, eh, acabam que o shared bugs ele é um pouco mais considerável. Se a gente olha a composição de perso, a aqui que eu acho que é um problema do problema assim pro eh não é necessariamente um problema, mas pode ser que os PRs do Harness parece que eles são mais verbos. A gente constrói mais código quando tá implementando via harness. Se a gente olha de L para cima, né, o share de PRali do harness para em comparação com quem não usa, ele é consideravelmente maior, né? Enquanto os PRs pequenos, né, XS, Ss, para quem não usa o harness, ele é um share mais interessante. E PRS mais longos, né, tipo com maiores linhas de código, eles naturalmente eles não são interessantes, né?

  
  

### **00:19:59**

  

**Daniel Gonçalves:** seja para uma revisão humana em algum momento ali para eh fazer um carimbo, né, do código que foi implementado, seja até pra própria LLM fazer uma varredura, né, tipo uma análise do pro request ali com n linhas de código muito altas ali também não interessante até por questão de consumo de tokens e afins. Eh, é um ponto que a gente factor precisa estudar ali para ver melhorias. Pode falar Z.

**Renato Zannon:** Eh, bom, aqui tem vários fatores que podem selecionar, né? Isso aqui não é um experimento controlado, então os a natureza dos times pode ser diferente. Mas uma coisa que eu que me ocorreu aqui também é que quando a gente fala de bug, na verdade são pers bug fix, né? E aí a gente não sabe quando, eh, marcadas como bug fix. Eh, cara, eventualmente a gente tem NPRs de bug fix pro mesmo bug. Eh, e aí eu acho que a base aqui pra gente fazer uma comparação, talvez até do que é mais visível e tal, seria tentar ter uma noção de bug que venha do upstream, né, do tipo que tipo de coisa que tá sendo priorizado com a correção pro time versus, sei lá, alguém fez uma correção no RIDM porque tinha um erro de digitação ou separou em várias PRs a correção da mesma coisa.

  
  

### **00:21:29**

  

**Renato Zannon:** Acho que tem olhar para esse número aqui, eu acho que difícil de derivar a qualidade da code base só com ele.

**Daniel Gonçalves:** Boa. Pode falar, mano.

**Manoel Jose De Freitas Neto:** É, eu eu concordo com isso daqui que o palof porque se a gente tem um de bug um um um fix de um a como a gente tem a uns stacks para ali, a própria questão de bug pode gerar stack, então esses stacks vão assumir que são bugs também, né? essa média mesmo. Agora na composição dos perr aqui, eu imagino que isso da mesma forma como a gente consegue ver os péss por tipo aqui, a maioria são de feature. Geralmente uma featurita muitos arquivos, né? Ela e como Har um trabalho de ponta a ponta maior, eu eu acredito muito que esse volume de p aqui XL XL seja por conta exatamente disso, porque se a gente se a gente puder ver as pites têm uma uma quase que uma baseline de 70% aqui.

  
  

### **00:22:41**

  

**Manoel Jose De Freitas Neto:** E a gente também tem nas últimas semanas uma base line de mais ou menos 30%. Eh, então dá dá para ver que é quase a mesma coisa relacionar, dá para ver que os dois têm relação, sabe? Fat vai geralmente gerar mais código de fato.

**Daniel Gonçalves:** Enquanto os bugs normalmente são linhas pequenas, né, tipo péss pequenos. essa correlação faz sentido. Acho que vale. Eh, depois eu vou trazer um um desdobramento desse estudo e compartilho com vocês aí, que acho que é legal de vocês saberem. Aqui as coisas já começam a ficar um pouco legais, eh, que a gente tem em algum momento uma visão de colocar o harness ou uma estrutura agêntica ali 100% online, né? Tipo, hoje é a escrita de código, exceto pelo zelador e algum outras, algum algum outro fluxo que pode estar online, digamos assim. O consumo de token hoje, né, ele é baseado muito nos sites devs, né? Então, tipo, eu tenho um sit premium do Cloud Code e eu implemento com base naquele quantidade de tokens que eu tenho disponível ali para aquela minha eh para aquele meu usuário, né, para aquele Yeah.

  
  

### **00:23:59**

  

**Daniel Gonçalves:** description, se a gente coloca essa estrutura online, né, tipo, ela para de rodar na máquina do Deb, ela começa a ser consumida via API, né, tipo, a gente invoca LMs do da antrópica ali pro por meio de API, aí teria um custo unitário ali do das implementações, né? Isso aqui é baseado no que a gente tem hoje de instrumentação do tokemer. Eh, um card hoje, né? Esse aqui é um card do Gira. Isso aqui a gente fez um um comparativo, né? Ele em média via Harness ele custa cerca de ó para para ele ser implementado, né? Tipo, ele passando por todas as etapas que ele foi invocado ali até ele chegar no caro de dano. Eh, só que se a gente compara o custo do desses $ comparado a tipo o que que foi custo do harness, né? Tipo um comando do harness e o que que foi um custo de freeform, né? Foi um comando sem ser de harness ou texto livre ali, né? 28% desse custo é via um comando do harness, enquanto 62% ele é de uma sessão livre, né?

  
  

### **00:25:09**

  

**Daniel Gonçalves:** Tipo, a pessoa ela pode ter começado via harness ou ela nem começou via harness e ela foi conversando num estilo mais vibe coding ali com a LLM para chegar num ponto ali de concluir aquela atividade. Essa aqui é uma visão do custo por comandos, né? Isso aqui não é uma somatória. Então, tipo, é, se eu executei o valface até o PR ser concluído, eh, a mediana foi essa, esse custo em dólares e o P90 foi esse custo em dólares. A mesma coisa vale pro TESC. E aqui explica também porque que o PR ele tem um custo menor de todos eles, né? Porque normalmente ele é a última etapa do ciclo do workflow ali. Então ele eh por ser o último trecho, ele vai consumir menos, né? Porque ele tem uma janela de contexto menor e afins. Eh, mas isso aqui são é uma visão, tipo, ela é bem limitada. Eu vou falar isso aqui no na próxima no próximo slide, porque o token meter hoje, como a gente tem ele instrumentado para esse custo de tokens, eh, de consumo, afim, a gente ele tá um pouco limitado na no volume de eventos, mas isso aqui já tem uma ideia do de pelo menos para pro baseline que a gente tem ali, eh, para entender quanto que de fato um um comando do Harns ele consumiria, né, em questão de de custo baseado no que a gente tem hoje.

  
  

### **00:26:33**

  

**Daniel Gonçalves:** de custos da Bad Rock.

**Eduardo Maçan:** Então, desculpa, Daniel,é só para entender isso. Eh, a gente tá usando a bad rock, os custos de token como estimativa de custo, né? Porque a gente não usa,

**Daniel Gonçalves:** É,

**Eduardo Maçan:** eh, a gente tem os custos, sei lá, subsidiados dentro do do próprio cloud, porque esses custos são de API, que são bem maiores, né?

**Daniel Gonçalves:** isso é uma estimativa,

**Eduardo Maçan:** Beleza?

**Daniel Gonçalves:** tipo,

**Eduardo Maçan:** M.

**Daniel Gonçalves:** a gente não tem esse custo hoje, né? que roda todo local, na máquina do dev, no sítio. dele e tal. Isso aqui é se fosse API price, entendeu?

**Eduardo Maçan:** se a gente tivesse usando o Open Code, eh, acessando, por exemplo, qualquer modelo

**Daniel Gonçalves:** É sim.

**Thiago Goncalves:** É, mas eh, pô, na na verdade eu não sei se eu consegui entender tão bem a informação dele, tipo, no final, o que que ela quer dizer? Tipo, se eu uso o Hernes, eu tenho uma economia considerável. ficou para mim um pouco difícil de entender.

**Daniel Gonçalves:** Não, tipo,

  
  

### **00:27:36**

  

**Thiago Goncalves:** Eh,

**Daniel Gonçalves:** não é questão de economia, tipo, é trazer uma visão de quanto custa cada comando, quanto custaria cada comando se ele tivesse rodando via API pricing.

**Thiago Goncalves:** ah, VIPI price quanto ele custaria cada comando?

**Daniel Gonçalves:** Isso.

**Eduardo Maçan:** Talvez aí,

**Thiago Goncalves:** E aí?

**Eduardo Maçan:** desculpa.

**Thiago Goncalves:** Não, não.

**Eduardo Maçan:** M.

**Thiago Goncalves:** E aí os 13.000 ali no período é é qual é o período analisado?

**Daniel Gonçalves:** Eh, ah, desculpa. Eh, de início de setembro até ontem.

**Thiago Goncalves:** Ah, tá bom, tá bom.

**Eduardo Maçan:** Aí só atravessar para fazer um comentário rápido. Talvez fosse interessante a gente pegar essas métricas e depois normalizar pelo custo total dessa estimativa e o custo total medido no cloud, porque aí a gente pode ter um parâmetro de comparação de custos dentro do da estrutura do cloud. Yeah.

**Thiago Goncalves:** É, eu tava tentando fazer esse paralelo aqui, já fiz umas contas. Se a gente desse licença de 100, de $ para todo mundo, ficaria, sei lá, 17.000 por mês, 20.000 por mês, todo time de desenvolvimento, né? Eh, e aí quando eu vi os 13 ali, eu falei: "p\*\*\*\*, os API tá valendo mais a pena".

  
  

### **00:28:40**

  

**Thiago Goncalves:** Quer dizer, então, que tem muita gente usando de maneira ociosa o recurso do CL, né? Mas não é um metade do mês, então ficaria o dobro aí mais ou menos o custo.

**Daniel Gonçalves:** Pode falar.

**Rafael Leonardo:** Eh, boa. Aqui a gente tem uma visão parcial, né, do público, essencialmente eh só das pessoas e das sessões que a gente consegue coletar telimetria, o que não é 100% do uso. Então,

**Daniel Gonçalves:** Isso.

**Rafael Leonardo:** o nosso custo de PI pricing seria até maior. Eh, há um tempo atrás, no impor passado, na verdade, a gente tinha falado sobre a possibilidade de usar o Dog e

**Manoel Jose De Freitas Neto:** Yeah.

**Rafael Leonardo:** Coding Agent como forma de coletar essa telemetria, eh, não só de quem tá usando harness, mas também de quem não tá usando via e instalação do trajectory na máquina da galária. Putz, vocês estão considerando isso dentro do roadmap ou enfim eh eh avaliando essa possibilidade até pra gente conseguir eh não só olhar pros custos do Harners, mas também pro custo do Harners, do Harners, do uso do Harners versus o não uso do Harners.

  
  

### **00:29:57**

  

**Daniel Gonçalves:** É, você deu um spoiler que o próximo Yeah. slide, eh,

**Rafael Leonardo:** p\*\*\*\*, foi

**Daniel Gonçalves:** é falando sobre esse ponto do Eita Dog. Aí eu acho que queria pegar a visão de vocês todos aqui para ver se a gente consegue já instrumentar isso dessa forma para ter de fato curto geral, né? Tipo, ter uma interessante do que um uma solução caseira que a gente fez ali que foi do Tonkem na época. Pode falar, Z.

**Renato Zannon:** Pô, não é só uma uma impressão assim que eh eu acho que essa visão aqui ela tem alguns viéses de seleção, né? Tipo, uma sessão que tá lidando com um tema mais complexo,

**Daniel Gonçalves:** Ora

**Renato Zannon:** ela pode até iniciar no harness, mas ela vai continuar por mais tempo com o steering do agente. Então, necessariamente o uso de tokens, tanto de mensagem do usuário quanto de leitura, uso de tools, etc., ele vai tá mais ali no que a gente chama de exceção livre. Eh, então acho que isso, por, sei lá, acaba mais e dizendo pra gente que tesques simples são simples, sabe?

  
  

### **00:31:01**

  

**Renato Zannon:** Eh, enfim, acho que pode ter um pouco de de viés nesse sentido. Eh, e também outra coisa é tudo bem, acho que não era o objetivo, mas também comentando essa esse comparativo com API Pricing, eu não sei quanto que ele é um depara, porque aqui tem muito aquela coisa do da da abundância, né, do tipo, cara, eu tenho uma sessão aqui, minha sessão vai acabar daqui 2 horas, usei só 30% dele, então eu vou meter o Fable aqui para fazer um negócio rapidão que talvez eu não fizesse se eu tivesse no laço olhando esses custos, né? Então, acho que não dá para transportar exatamente eh isso do tipo, é só se a gente fizesse exatamente como a gente tá fazendo hoje, que provavelmente não é o jeito mais otimizado, porque isso não é a principal prioridade pra gente.

**Aurelio Saraiva:** Eu

**Daniel Gonçalves:** Boa. Eh,

**Aurelio Saraiva:** abaixei a mão aí. Já falaram o que eu ia falar. O Thiagofalou e depois Rod.

**Daniel Gonçalves:** boa. quiser falar, Manu, Rafa, só pra gente seguir aqui.

**Manoel Jose De Freitas Neto:** Ah, eu eu ia eu ia falar parecido com o que o Zel falou, mas eu queria destacar o uso do uso locação livre ali, porque o eu entendo que o Steing ele vai ser muito ele vai ele vai custar muito, mas dado uma sessão grande, mas eu entendo, eu vejo hoje que a gente poderia poderia investir em alguma, alguma forma de, de educar ou, enfim, Var até nós os debes a não usar o estilo, não fazer tanto steering assim,

  
  

### **00:32:41**

  

**Manoel Jose De Freitas Neto:** sabe? Eu vejo muita gente hoje conversando com a de forma muito muito desastária, tá? Dado que a gente tem vários comandos aqui que a gente utiliza, criou exatamente para determinadas situações, sabe? E aí a gente consegue V isso porque tá até do custo ali, ó. O principal custo, o principal métric ali é de cash então eh isso daí. Seguinte, isso daí é basicamente uma a uma leitura de que a pessoa tá conversando, a pessoa não tá não tá conseguindo fazer uso do cash dele, do cash warming dele mesmo, sabe? E isso acontece por conta de fazer sessão livre ali de fato muito grande, Steven, Steve, Steve. E aí hoje a gente teve até uma certa discussão ali no no tec, no canal do Tec Assistas fala que o quando chega 15% perto do do de 100% da sessão do usuário ali e o Hares fala para para pro usuário fazer um barra clear.

  
  

### **00:33:49**

  

**Manoel Jose De Freitas Neto:** Mas e eu é outra coisa que eu venho falando. Eu não acho que o devem instruir as pessoas ao que elas devem fazer, mas elas devem entender que o contexto dela e como o trabalho dela deve funcionar, sabe?

**Daniel Gonçalves:** Boa. É, isso aí faz parte, eu acho, de um papel educacional que eu acho que talvez a factory aqui pode fomentar, mas talvez eh de outras formas as lideranças aqui também podem contribuir, que é tipo, ah, que é um ponto que a gente vem discutindo, né, Aurélios AON, de como é que a gente senioriza as pessoas na nessa era agêntica, né, tipo de usar Iabem, eh, codar com Iabem para não ficar nessa marasma que é o do Vibe Coding ali.

**Rafael Leonardo:** Pô, Manu, deixa eu dar meu bom dia pro Facebook, cara. Que isso? Eh, brincadeiras à parte, acho que uma parada que eu senti eh que eu acho que é um próximo passo natural de evolução, nso, só entender se tá no roadmap também, eh acho que é importante a gente olhar pro custo de cada comando e eh essencialmente, né, um benchmark do comers versus sem harners, mas bom, enfim, x eh mas o que eu senti falta é entender o quanto muito eh, e eu entendo que a gente não tenha como metrificar isso agora e até spoiler pro próximo slide,

  
  

### **00:35:18**

  

**Rafael Leonardo:** eh, o trajectory ajudaria entender como estão os nossos gastos em relação a perr que estão entrando, eh, quanto a gente tá gastando no total de tokens versus o quanto isso tá sendo convertido em feature mergeada. Acho que, putz, há um ano atrás isso era essencialmente algo que a gente não fazia ideia de como medir. Mas eh agora a gente tem um um caminho muito mais pavimentado, né? Acho que é uma evolução natural para essas análises de custo.

**Daniel Gonçalves:** Boa. Aí peguei o gancho para a gente falar desse ponto. Eh, tô de tempo aqui vou ver se eu consigo passar tudo eh eficientemente aqui. Então,

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** aqui aqueles dados de custo ali, a gente conseguiu via tokemer, que é uma solução local ali e ela depende de uma eh distribuição, tipo, do deve conseguir instalar na máquina dele e tal. E eh na época a gente fez isso dessa forma porque a gente ficava um pouco com receio ali de eh quão invasivo seria, né? tipo calcular ali, tipo, pegar eh tracking de quais comandos o de rodou, o que que ele rodou na máquina dele e afins.

  
  

### **00:36:26**

  

**Daniel Gonçalves:** Eh, só que agora eh, eu acho que é começa a ficar um pouco mais interessante, porque por que que eu trouxe aquela visão de custos, né? Porque uma hora que a gente deixa uma estrutura de harness online ali, igual tem o zelador, por exemplo, o custo por token eh, viai pricing, ele começa a ser mais interessante. Eh, então, quando a gente olha pro harness e olhar em em algum momento possibilidades de reduzir custos, né, ter savings ali para otimizar algum ponto, outras coisas, a gente tem que ter métricas para isso. E um desses pontos foi um que o Rafa Léo trouxe pra gente semana passada, que eles foram um evento do Data Dog. E o Data Dog agora ele tem eh acho que tá em perview, né? Não sei se é uma solução que tá eh para geral já, mas eh a gente passar a instrumentar, né, tipo o cloud code da dos devs ali pra gente conseguir a tracking eh não só de custos, mas também de outros dados ali que podem ser relevantes pra gente aprimorar o harness e outras instrumentações que a gente tem dentro da Creditas.

  
  

### **00:37:29**

  

**Daniel Gonçalves:** Aí aqui eu queria era mais oot dessa agenda era tipo se a gente tudo bem a gente seguir dessa forma, né? Eu acho que eh talvez dá pra gente discutir o que que a gente pode eh instrumentar ali, né? Tipo, para não ser tão invasível com a pessoa desenvolvedora. Mas eu queria ainda esse mês a gente ter eh ligar isso para alguns deves, né? tipo para 510 ali em eh em outubro para em novembro a gente começar a escalar e ter eh esse dado ali mais visível e a gente conseguir instrumentar da melhor forma.

**Rafael Leonardo:** Boa. Eh, pô, acho um contexto prévio que vale comentar. Eh, tem alguns graus de tem alguns níveis diferentes de que informação a gente vai tá coletando de forma eh mandatória, digamos assim. Pô, isso é essencialmente um plugin, assim como mosa eh, o MDN e uma série de outros cacarecos que o time de Infossecolo na nossa máquina, eh, que a gente colocaria também. É essencialmente uma ferramenta especializada em coletar telemetria agênica. Bom, eh, então, eh, eh, assim como a gente não tem opção de desabilitar o warp, eh, nas nossas máquinas, a gente também não teria opção de desabilitar essa telimetria, o que daí eu concordo com o Dani.

  
  

### **00:38:45**

  

**Rafael Leonardo:** Eh, num primeiro momento tem um apelo mega invasivo, eh, só eu me sentiria confortável em continuar dando bom dia pro Fable, porque vocês vão ver o custo disso. ao mesmo tempo, o a quad de detalhes que vai ser enviada pro data do, ela é configurável, então eu posso enviar desde p\*\*\*\* promptin, prompt, resultado de inferência e tocins intermediários. Eh, e eu testei isso, tem uns bons dia meu lá no Datadog. eh até dados eh eh dados anonimizados e com eh algum grau de privacidade preservada, tipo, eu consigo ver qual que é o nome do usuário, quantidade de inkens, quantidade de out tokens to calling, eh que rolou dentro da sessão e tal, qual foi o agente, esse tipo de coisa, mas eh não essencialmente o bom dia que o Rafa deu eh e a resposta que ele recebeu. Então, eh, nesse sentido, a gente consegue manter alguma, eh, privacidade, apesar, né, da da ferramenta continuar sendo invasiva. Acho que tem só esse essa distinção importante, mas vai lá, tio.

**Thiago Goncalves:** É, eu acho que vou pegar de tare paraa frente.

  
  

### **00:40:02**

  

**Thiago Goncalves:** Vou pegar esse ponto primeiro, depois eu volto pro pro outro ponto lá dos custos, tá? Eh, eu não acho que isso teria que ser só com Eu acho que a gente tinha que monitorar todo mundo, tá? sendo b honesto. Eh, eu acho que aqui tem dois pontos que nos faz querer monitorar todo mundo. Primeiro, pra gente entender se tem alguma coisa que tá acontecendo que nos coloca em risco. Essa é a maior vantagem dos pacotes Enterprise quando a gente vai ver, né, da das ferramentas de A. E a gente conseguiria fazer isso de uma maneira controlável, sem necessariamente fechar um grande pacote de Enterprise e afins, que custaria muito mais pra gente. Então a gente teria esse nível de governança que me parece ser relevante e importante até para para infossec, afins, qualquer caso de incidência um pouco mais crítico, mas também tem um outro ponto relevante na minha visão que é entender como as pessoas estão utilizando até para ajudá-las a otimizar e ajudar também a a otimizar o uso. Então, pô, galera que tá utilizando Fable para uma tarefa que não precisa, isso tanto dentro da engenharia quanto fora da engenharia também, mas também eh entender qual é o tipo de licença ideal ou se paraa parte da Acreditas começa a fazer sentido pensar em um enterprise, que a gente está assumindo que o Enterprise não faz sentido para acreditas, mas a gente tá assumindo eh isso pensando que Todo mundo que tem as licenças, elas consomem 100% daquela licença na semana dela,

  
  

### **00:41:42**

  

**Thiago Goncalves:** todos os dias. E eu tenho certeza que tem um monte de de licença subutilizada, tanto de que tem as 20 quanto as licenças de $. Então, monitorar, acompanhar isso vai nos dar mais certeza de quem são as pessoas que de fato a gente precisa.

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** M.

**Thiago Goncalves:** precisa ter um boost de licença e a pessoa vai ter 100 e até gerenciar melhor essas licências de modo geral. Então eu posso ter uma licença de 100, depois eu tiro dessa pessoa, passo para um uma outra pessoa essa licença eh de $ e a fim de gerenciar isso, isso um pouco melhor. Eh, e aí só trazendo spoiler de uma conversa que eu tive com o Ricardo, eh, junto com o Decker e o e o Dani, a gente fez um cálculo de quanto a gente precisaria trazer de eficiência no time da engenharia para liberar todo mundo com a licença de $. A gente queria fazer isso, né, Dan? A gente queria que todo mundo partisse da licença de $. Eh, e aí 2,5%. Se cada deve ter um ganho de produtividade de 2,5%, eh, se paga a licença de $.

  
  

### **00:42:50**

  

**Thiago Goncalves:** O contraponto do Ricardo faz muito sentido, é, é bom a gente criar uma sensação de escassez e aprendendo e liberando essas licenças ao aos poucos, mas a partir do momento que a gente tem argumentos e números para conseguir mostrar que aquela pessoa realmente precisa de uma licença de $, por exemplo, né? Então essa parte da telemetria também vai ajudar a gente a entender como que a gente vai crescendo o número de licenças dentro do time de desenvolvimento entre produto e offens para ir liberando as licenças premiums, liberando mais budget para cada pessoa. Então eu particularmente sou super a favor da gente começar esse processo. Acho que tem uma questão aqui que a gente precisa entender o que que vai monitorar, alinhar com people também, com Ricardo e afins, né, pra gente ter o Bain aqui. Mas para mim é uma frente que a gente precisa evoluir.

**Renato Zannon:** Tô tentando ser objetivo aqui. Sou favorável também essa telimetria. Eu acho que faz sentido. Eh, não acho que privacidade seja um concern aqui. Eu acho que se você tá eh usando o cloud da Acreditas para fazer coisas que não são da Acreditas, o mínimo.

  
  

### **00:44:08**

  

**Daniel Gonçalves:** Travou,

**Eduardo Maçan:** Ele até travou.

**Daniel Gonçalves:** hein?

**Renato Zannon:** Eh, então,

**Eduardo Maçan:** Foi tão enfático.

**Renato Zannon:** ah, pois é, pois é. Eh, não, o que eu tava falando é que eh, cara, se você tá usando a licença do CL da Creditas para fazer coisas que não são do Trumpo, o mínimo é a empresa ter feibilidade sobre isso. Então, eh, acho que isso tá contar isso tá bem tranquilo. Eh, eu só não consideraria isso necessariamente como uma ferramenta de Infosc, tá? porque eh a gente passaria por eh por sampling, a gente passaria, cara, por eh qualquer tipo de remoção de informação sensível, sei lá, credenciais, senhas, enfim, eu acho que servir fosec é outra coisa, tá? Eh, não colocaria isso como um requisito, inclusive aqui. Eh, acho que aqui é muito mais uma questão de visibilidade de performance mesmo. Eh, e para deployment aí eu contaria também com White Ops, tá? que são os owners do MD. DM do Case, enfim, conseguem ajudar a gente eh na instalação das máquinas.

**Eduardo Maçan:** É, eu também não, eu também não vejo a questão da privacidade como sendo importante assim, eh, nesse, como bem o Zanon resumiu, só que a gente precisa entender o que que a gente vai medir mesmo, porque assim, eh, eu imagino que o que os eventos de Open Telemetry vão receber vão ser coisas tipo número de tokenzin, número de tokens out, todas aquelas coisas que vem na no protocolo lá da dos LLMs, né?

  
  

### **00:45:33**

  

**Eduardo Maçan:** E aqui a gente tá falando de metrificar algumas coisas que estão uma camada acima disso. A gente basicamente a gente teria que fazer uma análise quase que semântica do que tá rolando nesses promptes para entender se a pessoa tá realmente usando o nosso os nossos skills, o nosso harness. Então assim, é é muito mais assim o o o que e como a gente consegue extrair dessa informação, sei lá, sem ter que gerar um log. imenso de da vida, de todo mundo eh dando promptes lá para pro Cloud e depois ter que parar, analisar tudo isso para put, só isso já me suou assim uma uma tarefa gigantesca, né, para pra gente resolver. Eh, ou a menos que já isso já esteja resolvido para alguma ferramenta, alguma coisa assim, e me escape aí, se o de repente o Rafael puder nos aproveitar a mão levantada e iluminar.

**Rafael Leonardo:** É,

**Eduardo Maçan:** Yeah.

**Rafael Leonardo:** eu ia falar exatamente sobre isso. Eh, essencialmente o trajectory, que é o buging que a gente, enfim, tava discutindo sobre distribuir e tal, ele faz exatamente isso. eh, que é que é primeiro ele envia dados das sessões como um trace no APM, assim, então uma parada que acho que a gente, o público aqui tá razoavelmente familiarizado.

  
  

### **00:46:54**

  

**Rafael Leonardo:** Eh, e daí o segundo ponto é que putz, eh, você via plugin, via coletor, eh, consegue criar enriquecimentos personalizados marcando aquele trace com tags. Então, putz, se eu consigo identificar que ele tá usando harners, por exemplo, eh, através de um prefixo no prompt, tipo, se tiver um barra harness, eh, CMD, eu marco aquela sessão como sendo gerada eh a partir do harness, vira uma tag. E aí, na hora de consultar esses dados, a gente não precisa, sei lá, buscar detalhes dos traces. a gente pode agrupar pela tag eh traces com aquela tag presente versus traces sem aquela tag presente. Eh, e aí, putz, modelo que foi usado essencialmente já é um metadado que ele coloca como tag de forma automática, qual que era o qual que era o coding agent, ô, sei lá, o cloud code ou qualquer outra coisa. Então, acho que, putz, é uma parada bem extensível, mas eh no modelo B team, inclusive segregação e nomeação de Tolin, é, algo que ele já faz de Oh.

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** M.

**Rafael Leonardo:** nativa assim, acho que eh expande para caramba é o nível de informação que a gente consegue ter versus a abordagem do Tokinger.

  
  

### **00:48:07**

  

**Eduardo Maçan:** É legal porque se a gente tiver que fazer análise usando LLMs do que tá rolando dos profitos LLMs, a gente entra um problema de custos recursivos de uso de de token. Yeah.

**Aurelio Saraiva:** É, eu comentar assim, se alguém, se quem tiver acesso a Dog aí, tá? Eh, teoricamente a gente já tá usando já, tá? O zelador manda detalhe de todos os logs, de toda a telemetria pro datadog, tá? Então dá para olhar lá, por exemplo, como é que isso chega e até explorar, tá? Eh, um outro ponto é que aí o Rafa me corrige aqui, tá? Mas eh essa feature tá habilitada pra gente temporariamente para teste, tá? Eu acho que a gente não pagou por ela ainda e a gente tal pelo que entendi, a gente não sabe o custo que vai dela no futuro, né? Eh, me corrigir também, Rafa. que é isso, né? Então assim, eu não sei nem se a gente vai ter essa feature, tá? Quando a gente for, quando eles começaram a cobrar, talvez o curso não justifique, né?

  
  

### **00:49:03**

  

**Aurelio Saraiva:** Manter esse datad dog. Então, eh, a minha sugestão é, cara, é de graça, já sabemos que o problema de de ser invasivo não é um problema, né? eh, instala esse negócio quanto antes aqui, porque se no futuro a gente sabe se a gente vai continuar ou não. Então, o quanto mais a gente conseguir coletar de informação sobre o funcionamento dela nesse momento, né, é melhor, que são dados gerado, a gente coleta informação, né, e tipo, eu não sei se ano que vem a gente vai ter essa ficha, né, pode ser que o custo não justifique, né? Então, tentaria habilitar o máximo possível aí pra gente coletar a informação, né?

**Daniel Gonçalves:** Boa.

**Thiago Goncalves:** Eu concordo com

**Daniel Gonçalves:** É, tendo esse aval é é o importante.

**Thiago Goncalves:** É,

**Daniel Gonçalves:** A gente acabou estourando, então se quiser finalizar, Thiago,

**Thiago Goncalves:** não, não,

**Daniel Gonçalves:** que depois eu mando material para vocês aí.

**Thiago Goncalves:** eu queria só, não precisa voltar ao slide, Nel, mas eu só queria relembrar, eu acho que aquela análise do custo, tá? Eu acho que ela é uma análise interessante, mas eu acho que o mais interessante da gente conseguir saber é quanto que é um o desenvolvimento de uma fit usando o hernes e sem o hernes, né?

  
  

### **00:50:10**

  

**Thiago Goncalves:** Eh, essa essa conta que eu acho que é a mais interessante assim, né? Uma média, obvio, a gente não vai ter isso no detalhe, mas uma noção disso e por quê? Na realidade eu acho que o nosso principal desafio ainda é a expansão do uso do hernes, né? A expansão do uso do hernes, para mim uma das alavancas importantes é justamente as pessoas conseguirem fazer mais coisas com Harness, eh, na cota que eles têm hoje, né? Então, ter essa noção é uma alavanca, uma alavanca interessante, interessante para isso, tá?

**Daniel Gonçalves:** Sim. Eh, acaba que o tokener, que é o que a gente estava usando, ele necessariamente é só de quem tem um harness. Aí pra gente instrumentar quem não tem de outra forma, a gente tem que pensar em outra forma. Eu acho que talvez o detog aqui pode nos auxiliar nisso, sabe?

**Thiago Goncalves:** Boa. Beleza. Só uma dúvida aqui que eu fiquei também que eu acho que é interessante. Na última a gente falou, mas acho que a gente não bateu uma telo.

  
  

### **00:51:05**

  

**Thiago Goncalves:** Eh, Rafa e Du tão aqui, mas será que vale a gente trazer todos os principles para esse esse fórum? Não são muitos, né, gente?

**Aurelio Saraiva:** Ah,

**Eduardo Maçan:** Pois é,

**Aurelio Saraiva:** sim, né?

**Thiago Goncalves:** Não são muitos.

**Eduardo Maçan:** o Jonatas já podia estar aqui também.

**Thiago Goncalves:** Eu tô falando assim que é interessante eles estarem aqui, porque na verdade eles vão ser a palavra ali para para pros times que vão estar embaixo e tal.

**Aurelio Saraiva:** Угуm.

**Thiago Goncalves:** Então acho que é um fórum interessante deles participarem mesmo, né?

**Daniel Gonçalves:** Boa.

**Thiago Goncalves:** Aí falta faltaria o Felipe e o Jonatas, eu acho.

**Eduardo Maçan:** É, pois é.

**Eduardo Costa:** É esses dois. É isso que eu pensei. Faz sentido, sim.

**Daniel Gonçalves:** Beleza. Eh,

**Eduardo Maçan:** Eu

**Daniel Gonçalves:** tem uma outra visão que eu aí eu compartilho na SNC que a gente tá fazendo as evoluções com AI Review com

**Aurelio Saraiva:** Eu

**Daniel Gonçalves:** zelador. Eh, mas aí eu compartilho com vocês. Eu ia perguntar, tipo, vale a gente ter um canal da gente aqui, tipo, para compartilhar esse tipo de material ou vocês acham que já tem canais eficientes?

  
  

### **00:52:00**

  

**Daniel Gonçalves:** Sempre tem, né? Nice.

**Eduardo Maçan:** eu acho que que vale

**Thiago Goncalves:** Nossa, Marcos.Eu ia falar que eu acho que não. Deixa,

**Aurelio Saraiva:** ia eu ia falar não também,

**Eduardo Maçan:** sabe por quê?

**Aurelio Saraiva:** gente.

**Thiago Goncalves:** deixa pro deixa pro to.

**Eduardo Maçan:** Sabe por eu acho que eu ia dizer que acho que vale por assim, basicamente porque para questão de compartilhar material pra gente ter ali e porque eu automatizei uma boa parte dos sumários dos meus canais. Então assim,

**Thiago Goncalves:** Ah,

**Eduardo Maçan:** eh, para mim,

**Thiago Goncalves:** pegar essa skill sua, então. Okay.

**Eduardo Maçan:** para mim, para mim essa é só para ter o para poder ter uma referência mais fácil dos materiais e etc, etc. Eu e o que eu tenho feito é gerar o as transcrições e jogar pros meus obsidian, né? Mas sei lá, poder buscar no Slack e ter um o link aqui para pro pro PowerPoint aqui tem uma tem utilidade, mas eu considero opcional, tá?

**Daniel Gonçalves:** Beleza, vou pensar em um formato

**Aurelio Saraiva:** Eh, tá bom.

  
  

### **00:53:02**

  

**Aurelio Saraiva:** Eh, eu ia comentar outra coisa, não tem nada a ver com canais aí. Eh, eu, ô Daniel, eu ainda sinto falta da gente começar a criar métricas em cima da das gira, tá? E não em cima de pernas, tá? Eu acho que tá ficando, eh, para mim, para mim tá a a quantidade de per tá subindo muito e tá ficando muito vago a comparação, sabe? Eh, eu acho que a gente precisa começar a instrumentar eh métricas do dos board do Gira. Isso a gente já tem por request, é um lier, né? e trazer essas informações, cara, que é quanto tempo aquela isa levou para ficar pronta e não seamente quantos PRs a gente fez com esse processo.

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** Para mim a quantidade de PR tá se tornando irrelevante aqui nesse processo e cada vez que a gente bate bate em cima dessa informação, cara, eu fim quase não tá significando nada, sabe? Eh, então só que, cara, quanto tempo aquela ficha levou para ficar pronta é mais importante do que o Perry, né? Hoje em dia,

  
  

### **00:54:02**

  

**Daniel Gonçalves:** Sim,

**Aurelio Saraiva:** eu posso te ajudar com isso aí.

**Daniel Gonçalves:** consegue.

**Aurelio Saraiva:** a gente pode meio que tentar montar alguns clitos, mas eu acho que tá eh tá faltando esse match aí de eh desta métrica, tá?

**Daniel Gonçalves:** Uhum. Beleza.

**Eduardo Maçan:** Hum. Antes de terminar, então, eu vou retirar o que eu disse do canal,

**Renato Zannon:** M.

**Eduardo Maçan:** mas vamos criar uma a disciplina de compartilhar o material, né, para pra gente ter nas nossas, porque meu cloud pega de outro lugar também, pega do e-mail. M.

**Renato Zannon:** Eu ia falar que eu não me oponho,

**Eduardo Costa:** É, por exemplo, esse É

**Renato Zannon:** perdão, eh, eu ia falar que eu não me opon ao canal, mas eu não vou acompanhar. Então, fica lá para referência. Mas sendo muito honesto, cara, eu não vou ler se tiver o canal. Eh, mas eh só pegando esse, acho que reforçando esse ponto da Aurélio, questão das métricas, porque seria muito interessante, por exemplo, ter uma noção de perr por feature e como isso se compara entre quem usa e não usa o hard. Melhorou. Acabei de falar

**Daniel Gonçalves:** É, para isso tem um um lado que o board tem que tá tem que tá bom, né? tipo e em questão da decomposição de histórias, tesques, bugs e afins, mas isso eu vou instrumentar ali de alguma forma.

**Aurelio Saraiva:** Não, mas é isso aí. a gente aí a gente fala com o MUC para poder cobrar a galera ou instrumentar corretamente isso aí, tá? Porque não adianta a gente começar a padronizar o Harnes aqui, uma estrutura, né? E aí a estrutura de de como as histórias são criadas estão desorganizadas, né? Eh, eu acho que a gente precisa começar a metrificar e encontrar os gargalos e começar retroalimentar para resolver os problemas. Hallå.

**Daniel Gonçalves:** Uhum. Beleza.

**Eduardo Maçan:** Preciso correr para outra lá, gente.

**Daniel Gonçalves:** Valeu,

**Eduardo Maçan:** Valeu,

**Daniel Gonçalves:** pessoal.

**Eduardo Costa:** C.

**Manoel Jose De Freitas Neto:** Valeu,

  
  

### **A transcrição foi encerrada após 00:55:54**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr