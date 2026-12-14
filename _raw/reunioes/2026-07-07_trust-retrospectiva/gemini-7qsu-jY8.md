# **ð Observações**  

 jul. 7, 2026

## **\[Trust\] Retrospectiva**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Retrospectiva](https://calendar.google.com/calendar/event?eid=MWtibXNnanBvaGE2ajJyN3JpaGNwazFxcXFfMjAyNjA3MDlUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?usp=drive_web&tab=t.21fvvc5mdgcp) 

  
  

### **Resumo**

A equipe debateu ajustes em fluxos de trabalho e arquitetura e decidiu criar épicos técnicos específicos.  
  
**Eficiência em fluxos operacionais**  
A resolução de 9.000 incidentes contratuais motivou melhorias nos ritos de refinamento e na integração entre design e desenvolvimento. O foco será reduzir o retrabalho através de entregas mais alinhadas.  
  
**Gestão de dívida técnica**  
Foi decidido criar um épico exclusivo para dívida técnica, separando tarefas de refatoração das entregas de valor de negócio imediato. Essa mudança visa garantir a integridade da arquitetura de macrosserviços.  
  
**Integração de tecnologias emergentes**  
O grupo planeja implementar agentes de suporte para padronizar conhecimentos e diretrizes técnicas antes da execução. A adoção de testes ponta a ponta aumentará a confiabilidade do sistema.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Facilitar retrospectiva: Conduzir a reunião de retrospectiva e organizar os pontos levantados pelo time.
  - \[Gustavo Akira Uekita\] Registrar action points: Registrar e compartilhar os pontos de ação definidos na retrospectiva via print ou registro formal.
  - \[O grupo\] Otimizar daily: Reduzir a duração das dailies utilizando mensagens assíncronas e refinamentos mais objetivos.
  - \[O grupo\] Criar agente conhecimento: Desenvolver um agente especializado com base de conhecimento compartilhada para auxiliar em revisões de código.
  - \[O grupo\] Implementar testes: Desenvolver testes de ponta a ponta para cobrir os fluxos principais da aplicação.
  - \[O grupo\] Atualizar componentes: Criar um epico para realizar a atualização técnica dos componentes de biometria e documentoscopia.
  - \[O grupo\] Negociar acesso Figma: Verificar a viabilidade e custos para obtenção de acesso ao modo de desenvolvimento no Figma.
  - \[O grupo\] Atualizar documentação: Revisar e atualizar os documentos de arquitetura e sequencia para melhorar a base de conhecimento do time.
  - \[Gustavo Akira Uekita\] Verificar Design: Verificar validade das telas entregues com o time de design. Confirmar se as entregas atendem aos padrões estabelecidos.
  - \[Gustavo Akira Uekita\] Marcar Erika: Marcar Erika em comunicacoes no canal de trust. Garantir a visibilidade dela em todas as entregas pertinentes.
  - \[Gustavo Akira Uekita\] Realizar Reviews: Realizar reuniao de revisao ao final de cada entrega. Apresentar o funcionamento da solucao para o time e registrar pontos de melhoria.
  - \[O grupo\] Usar IA: Utilizar IA para registrar pontos de ajuste em reunioes. Gerar lista completa de itens para correcao apos os reviews.
  - \[O grupo\] Revisar Monitores: Realizar reuniao mensal para revisao de monitores. Analisar e remover alarmes obsoletos ou ineficientes do radar.
  - \[Gustavo Akira Uekita\] Adicionar Evidencias: Incluir evidencias de testes nos Pull Requests. Adicionar prints ou logs do Datadog para garantir a qualidade da entrega.
  - \[O grupo\] Iniciar Agente: Iniciar agente com papel de STF. Adicionar contexto de trust para garantir conformidade nas integracoes.
  - \[Gustavo Akira Uekita\] Agendar Rituais: Agendar reunioes recorrentes sobre rituais e praticas de IA. Discutir melhorias no processo de trabalho e alinhamento entre os times.

  
  

### **Detalhes**

  - **Resolução de Incidente nos Contratos**: Henrique Luiz Sousa relata um problema crítico no módulo de contratos, onde 9.000 casos não foram enviados ao Data Previa desde maio ([00:00:23](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.zhnjgljtfpe4)). O erro ocorre porque, quando o Serasa retorna um "not found", o sistema envia o valor -1, causando falhas na integração com o Data Previa Adapter, que espera o código 805 ([00:01:27](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.vw3rc0svyrh2)). Henrique Luiz Sousa está processando a base de dados com a correção de fixar o código 805 para esses casos enquanto o problema arquitetural é estudado ([00:02:33](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.t4o2loo0bxx3)).
  - **Planejamento da Retrospectiva**: Gustavo Akira Uekita assume a condução da retrospectiva devido à ausência temporária de Henrique Luiz Sousa ([00:04:21](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.ft0p6japw0ij)) ([00:09:22](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.quub46pwomku)). O formato definido para a reunião inclui as colunas "Start" (o que começar a fazer), "Stop" (o que parar de fazer) e "Continue" (o que manter), com um momento dedicado para definir os pontos de ação ao final da discussão ([00:04:21](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.ft0p6japw0ij)) ([00:10:23](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.mlaxgpwigg1s)).
  - **Otimização do Prazo entre Design e Desenvolvimento**: Erika Miwa Takahama sugere a necessidade de um intervalo maior entre as entregas de design e o início do desenvolvimento ([00:24:42](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.s4ew4lajry4p)). O objetivo é evitar situações de retrabalho e mudanças bruscas, permitindo que a equipe de design apresente as telas, a equipe de engenharia analise e o fluxo seja validado com antecedência ([00:25:50](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.um844td5jjc1)).
  - **Eficiência nas Reuniões Diárias**: Thiago Lobo Da Silva propõe que as reuniões diárias sejam mais objetivas, focando apenas nas três perguntas padrão: o que foi feito, o que será feito e se existem bloqueios ([00:27:07](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.a2a6gdcq2vbv)) ([00:47:30](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.vug8tvaeoyap)). Luiz Morais concorda, sugerindo realocar assuntos técnicos mais complexos para momentos de refinamento ou comunicação assíncrona, visto que a equipe opera sob o modelo Kanban e não Sprint ([00:28:26](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.76iis0t1zu1q)).
  - **Criação de um Agente de Suporte e Base de Conhecimento Compartilhada**: Thiago Lobo Da Silva e Luiz Morais discutem a implementação de um agente de suporte para apoiar o refinamento de integrações com outros times ([00:29:33](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.4swz6g27o26b)). Essa iniciativa visa reduzir a dependência de análises manuais e criar um repositório compartilhado de conhecimento sobre diferentes repositórios que possuem interseção com o trabalho da equipe ([00:30:49](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.m8nhbecy0ozq)).
  - **Melhoria nos Ritos de Refinamento e Novas Tecnologias**: O grupo discute a necessidade de cerimônias de refinamento mais específicas e a adaptação a novas ferramentas, como o Lemon Pie. Gustavo Akira Uekita e Luiz Morais ponderam sobre a transição de métodos ágeis tradicionais para fluxos de trabalho que respondam melhor à velocidade de execução das inteligências artificiais ([00:31:43](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.apot9lfuwzx5)).
  - **Implementação de Testes Automatizados de Ponta a Ponta**: Luiz Morais propõe o uso de testes de ponta a ponta para garantir a integridade da esteira, especialmente com a introdução de novos widgets ([00:34:11](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.j0n4ggctpta)). Gustavo Akira Uekita acrescenta que, embora partes como biometria tenham restrições de bloqueio com fornecedores, fluxos de documentoscopia e telas principais podem ser validados via automação para prevenir regressões ([00:35:13](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.wndvjmdw0wso)).
  - **Acesso ao Figma via Model Context Protocol**: A equipe discute a viabilidade de utilizar o Model Context Protocol (MCP) do Figma para que a inteligência artificial tenha acesso direto aos protótipos ([00:36:32](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.6tvxsblnzeak)). Erika Miwa Takahama aponta que isso depende da disponibilidade do modo de desenvolvimento, que está em negociação, e nota que o uso de imagens da tela, atualmente feito como alternativa, reduz a eficácia da inteligência artificial por falta de dados precisos, como medidas de pixels ([00:37:34](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.ir9dzwqvs3lf)).
  - **Documentação e Arquitetura**: O grupo identifica uma necessidade de retomar a documentação técnica, como diagramas C4 e de sequência, que haviam sido perdidos com o tempo ([00:40:51](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.7qh9e1fzo2a5)). Luiz Morais observa que a equipe está em uma transição arquitetural, afastando-se de microsserviços granulares em direção a macrosserviços, e ressalta a importância de documentar esse novo padrão de forma clara para novos integrantes ([00:39:39](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.4dl6w9mt4ji)) ([00:41:42](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.ks29a44v7syn)).
  - **Padronização de Componentes Frontend**: Erika Miwa Takahama destaca a despadronização de componentes, citando carregamentos e elementos que divergem entre telas de renda, residência e vistoria ([00:42:46](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.b0cxtotmjie6)). A equipe concorda em criar um épico para atualizar e padronizar esses componentes antigos, incluindo documentoscopia e biometria ([00:43:42](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.tkm7w5fyn64i)).
  - **Definição de Épicos para Débito Técnico**: Henrique Luiz Sousa e Gustavo Akira Uekita discutem a diferença entre "Quick Wins" (que entregam valor de negócio rápido) e "Débito Técnico" ([00:45:15](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.nda4clwlmz8v)). Decidem criar um épico separado para melhorias técnicas, que englobará tarefas de padronização e refatoração que não necessariamente possuem valor imediato de negócio, mas são essenciais ([00:46:26](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.sy1g9hq83pyl)).
  - **Revisão de Entregas e Verificação com Times Afetados**: A equipe reconhece falhas anteriores em não marcar as pessoas corretas para validação de interface ([00:48:38](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.3c9bdda5bei)). Decidem adotar a prática de realizar reuniões de review ao final de cada entrega de telas para validar o funcionamento e o design, envolvendo as pessoas necessárias para evitar retrabalho e garantir conformidade ([00:49:27](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.och4lqa3t2av)) ([00:51:19](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.j57ddpmkry7z)).
  - **Revisão e Limpeza de Monitores**: Gustavo Akira Uekita propõe revisar e limpar monitores que não possuem significado prático, como o monitor de Face Match, que gera alertas desnecessários quando não há chamadas ([00:52:29](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.71mwz3zea59q)). A equipe concorda em estabelecer uma reunião periódica para enxugar o radar de monitoramento e focar apenas no que é relevante ([00:55:17](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.pgp7fifhsp4f)).
  - **Evidências em Pull Requests**: Luiz Morais sugere aumentar a confiabilidade das revisões de código incluindo evidências de testes (como comandos para Postman ou fluxos de teste de ponta a ponta) em Pull Requests críticos ([00:57:36](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.4miqt8vyb4v0)). A equipe reforça a importância de comunicar claramente com os times afetados antes e depois das implementações para evitar erros de comunicação ([00:56:23](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.yr3syr56jg4e)).
  - **Evidências de teste em Pull Requests**: Luiz Morais propôs enriquecer as Pull Requests com evidências de teste para aumentar a confiabilidade. Gustavo Akira Uekita sugeriu incluir capturas de tela para interfaces ou testes de staging no DataDog para questões de backend. Luiz Morais reforçou que testes de ponta a ponta ("end to end") são cruciais para provar a ausência de regressão, destacando que o custo de implementação é baixo, estimado em um a dois minutos, resultando em maior segurança nas entregas ([00:58:56](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.f6jfwxxttrz7)).
  - **Uso de Inteligência Artificial e planejamento**: Gustavo Akira Uekita comentou sobre o ritual de realizar "spikes" e cerimônias baseadas em Inteligência Artificial, ressaltando que o papel do time de arquitetura no momento é focar no planejamento. Henrique Luiz Sousa trouxe a reflexão de que, embora a Inteligência Artificial agregue velocidade, é necessário discutir a arquitetura antes de recorrer à ferramenta, para evitar que o viés da Inteligência Artificial direcione a concepção da solução ([01:00:20](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.k5rwnea3od3b)) ([01:03:57](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.dqmln4d9wb9m)).
  - **Ajustes no refinamento e planejamento**: Gustavo Akira Uekita e Luiz Morais discutiram a necessidade de aumentar o tempo dedicado aos refinamentos. Eles observaram que as soluções atuais possuem um escopo grande em relação ao tempo de refinamento disponível. Luiz Morais enfatizou a importância da participação humana, utilizando a Inteligência Artificial para pesquisas, mas investindo mais tempo no refinamento da arquitetura e nos planos de ação para tornar a execução subsequente mais eficiente ([01:01:36](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.6pi9q75ieoz)).
  - **Validação de arquitetura em equipe**: Henrique Luiz Sousa sugeriu que a equipe valide a arquitetura em conjunto antes de iniciar o trabalho com a Inteligência Artificial, alinhando tópicos como fluxos assíncronos, armazenamento e processamento. Gustavo Akira Uekita concordou e relembrou a proposta de Thiago Lobo Da Silva de iniciar um agente com o papel de STF para definir diretrizes ("guard rails") e integrações, garantindo que o planejamento seja feito em equipe antes da execução no ambiente de nuvem ([01:02:52](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.3glqvqmnzmne)).
  - **Comunicação assíncrona**: Thiago Lobo Da Silva e Gustavo Akira Uekita discutiram o desempenho da comunicação assíncrona, concordando que o time tem tido um bom engajamento. Luiz Morais compartilhou que, após realizar um curso de comunicação assertiva, aprendeu a importância de permanecer presente nas discussões para participar de forma mais construtiva, evitando que as conversas percam o prazo sem contribuição ([01:04:50](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.6n9zprcjnqb)).
  - **Agendas de rituais e práticas**: Luiz Morais sugeriu encontrar momentos para discutir a adoção de novas práticas, como o uso de agentes com diretrizes ("guard rails") e bases de conhecimento. Gustavo Akira Uekita propôs o estabelecimento de agendas recorrentes, possivelmente quinzenais ou mensais, focadas em rituais, práticas de trabalho e mudanças no cenário tecnológico, visando manter o time alinhado diante das transformações constantes no ambiente de trabalho ([01:07:04](https://docs.google.com/document/d/1pey59jfK5NkKl7FT_41OOwu3ReYZBcnjZ7I7qsu-jY8/edit?ouid=108913238464406425154#heading=h.pg4s6fwle58d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XY0h2J-8taVsxbRMLdt1DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **\[Trust\] Retrospectiva - Transcrição**

### **00:00:23**

  

**Henrique Luiz Sousa:** Fala Kira.

**Thiago Lobo Da Silva:** E aí,

**Henrique Luiz Sousa:** Fala Thaago.

**Thiago Lobo Da Silva:** fala Henrique,

**Henrique Luiz Sousa:** Beleza.

**Thiago Lobo Da Silva:** tudo bem? Tá acompanhando Argentina aí,

**Henrique Luiz Sousa:** Eu tô cara virada hein.

**Gustavo Akira Uekita:** Pada

**Thiago Lobo Da Silva:** mano? Que

**Henrique Luiz Sousa:** É, eu tava na sala do BOP,

**Thiago Lobo Da Silva:** virada.

**Henrique Luiz Sousa:** a gente tá tendo um BOP de contracts lá. Aí o pessoal começou 2 a 0, 2 a 0 Egito. Argentina 2 a 1, Argentina 2 a 2. Ohô meu Deus do céu. Aí eu abri o Casé TV aqui, falei: "Caramba,

**Thiago Lobo Da Silva:** Yes.

**Henrique Luiz Sousa:** 3 a do agora.

**Gustavo Akira Uekita:** Nossa, eu eu vi as coisas do eu vi as coisas do Bob, eu já achando assim, nossa, biometria, velho. Vou checar

**Henrique Luiz Sousa:** Nossa,

**Gustavo Akira Uekita:** aqui.

**Henrique Luiz Sousa:** pior que tá dando um uma o problema lá em contracts, né, que quando vem quando é de benefícios,

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** eh, que que acontece quando a gente tem o not found serpro, a gente precisa passar eh o um rank do de

  
  

### **00:01:27**

  

**Gustavo Akira Uekita:** Tô com medo.

**Henrique Luiz Sousa:** resultado. Não, mas eh depois da execução não teve cpro,

**Thiago Lobo Da Silva:** О.

**Gustavo Akira Uekita:** Hum.

**Henrique Luiz Sousa:** executa o facem match. Aí contracts na hora que tá fazendo ali a chamada pro data prévia adapter, ele precisa eh pegar essas informações,

**Gustavo Akira Uekita:** O rank do face

**Henrique Luiz Sousa:** saber se foi serpro, se não foi, passar para passar para pro data prévia adapter.

**Thiago Lobo Da Silva:** Так

**Henrique Luiz Sousa:** E nesse momento, quando é único,

**Gustavo Akira Uekita:** justo.

**Henrique Luiz Sousa:** a gente não tem um rank e começ e a gente tava passando menos um pra frente. O Serasa retorna um rank pra gente lá que o time de fraudes pediu para eles retornarem, né?

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** E aí com menos um começou a estourar erro lá na data prévia e a gente tá a manhã inteira tentando descobrir e agora a gente tá tratando todo o legado, né? E tá 9.000 casos desde maio que não foram enviados para data pré. Então é bem bem crítico o negócio

**Gustavo Akira Uekita:** Ah, eh,

**Henrique Luiz Sousa:** lá.

**Gustavo Akira Uekita:** eh, era um ponto que eu conversei com o Samuel, na verdade, eu tinha falado para ele que, eh, a único devolve menos um em relação ao not, então,

  
  

### **00:02:33**

  

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Toda vez que você tiver que um valor negativo no seminário de CPRO,

**Henrique Luiz Sousa:** Aham.

**Gustavo Akira Uekita:** é para você considerar not porque senão você vai enviar o menos um paraa

**Henrique Luiz Sousa:** Isso. Uhum.

**Gustavo Akira Uekita:** data prév e você vai ter um problema que a data prévia vai falar que isso daqui praticamente não existe para eles, né?

**Henrique Luiz Sousa:** Uhum. É,

**Gustavo Akira Uekita:** Porque é o

**Henrique Luiz Sousa:** mas tá aí o problema mesmo. Eh, a Serasa ela manda o not found Serpro e o 800.

**Gustavo Akira Uekita:** rank.

**Henrique Luiz Sousa:** Aí a gente mudou até o ponto que a gente olhava, né? A gente olhava pro notfound e aí a gente passou a olhar para esse menos um. Só que nesse momento a gente não tem nenhum número para mandar para data prévia.

**Gustavo Akira Uekita:** Sim. Aí teria que pegar o do ranking do face match, na minha opinião.

**Henrique Luiz Sousa:** É que aí o Lurian falou que é sempre 805 quando chega nesse cenário.

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Aí a gente tá chumbando 805 para reprocessar todo mundo.

  
  

### **00:03:26**

  

**Gustavo Akira Uekita:** Muito bom.

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Mas tá certo. É,

**Henrique Luiz Sousa:** é só 805.

**Gustavo Akira Uekita:** realmente é só 805.

**Henrique Luiz Sousa:** Vamos seguir aqui e depois a gente vai ter que reconversar essa arquitetura porque não tá não é correto que contracts tenha que saber essas informações.

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** Né?

**Gustavo Akira Uekita:** concordo.

**Henrique Luiz Sousa:** nem se foi notif de serpro ou não.

**Gustavo Akira Uekita:** E é para mim,

**Henrique Luiz Sousa:** Então, alguém tem que informar isso, mas isso é são cenas para pros próximos

**Gustavo Akira Uekita:** para provavelmente provavelmente eu vai ter que ser

**Henrique Luiz Sousa:** capítulos.

**Gustavo Akira Uekita:** 10 por causa que lá ficas as decisões.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Então eles têm o conglomerado de todas as análises feitas,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** ou pelo menos deveria.

**Henrique Luiz Sousa:** Sim.

**Gustavo Akira Uekita:** ou seria trust pelo contexto, mas aí é conversar eu com todo mundo, ver as diferentes opiniões e analisar os

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** trilors,

**Henrique Luiz Sousa:** exatamente. E aí,

**Gustavo Akira Uekita:** mas meio que eu imaginava isso

  
  

### **00:04:21**

  

**Henrique Luiz Sousa:** gente, é o seguinte,

**Gustavo Akira Uekita:** mesmo.

**Henrique Luiz Sousa:** eu tô ajudando na resolução da de lado do problema.

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** Tô extraindo uma base de dados lá do do, como é que é o nome? Data prévia adapter, pra gente reprocessar enquanto Samuel tá fazendo a correção.

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** E aí, como tá só eu e ele de components, eh, eu vou precisar que alguém faça o papel hoje de mestre de cerimônias aqui do da nossa retrospectiva.

**Gustavo Akira Uekita:** Vamos lá.

**Henrique Luiz Sousa:** Você faz, Akira?

**Gustavo Akira Uekita:** F. Tranquilo.

**Henrique Luiz Sousa:** Boa. Valeu. Eu vou vou voltar para lá para reprocessar e assim que eu me liberar lá eu venho aqui de volta.

**Gustavo Akira Uekita:** Hum.

**Henrique Luiz Sousa:** Mas se não der tempo podem seguir sem mim aí.

**Gustavo Akira Uekita:** Tá bom.

**Henrique Luiz Sousa:** É, eu mandei o link do board aqui no chat. É, e a gente seguir aquele formato,

**Gustavo Akira Uekita:** Так.

**Henrique Luiz Sousa:** o formato start, stop, continue, né? o que a gente precisa começar a fazer no dia a dia,

  
  

### **00:05:23**

  

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** o que nós devemos parar, né, tendo como referência o mês que que se passou e o que tá funcionando ali que a gente acha que tem que

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** continuar, tá?

**Gustavo Akira Uekita:** Correto.

**Henrique Luiz Sousa:** Beleza? Então,

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** gente, fala aí aqui n você ia falar mais alguma

**Gustavo Akira Uekita:** beleza. Ah, não.

**Henrique Luiz Sousa:** coisa?

**Gustavo Akira Uekita:** Eu só ia falar que eu eu vou primeiro só mandar uma mensagem pro Luiz se ele já voltou. você não tiver voltado, eu acho que a gente pode começar.

**Henrique Luiz Sousa:** Boa\! Beleza, então eu vou vou indo para lá de novo.

**Gustavo Akira Uekita:** Boa.

**Henrique Luiz Sousa:** Valeu.

**Gustavo Akira Uekita:** Valeu, Rit. Op. É, pessoal, não tá fácil para ninguém.

**Erika Miwa Takahama:** Vocês viram que subiram componentes de renda, residência e vistoria?

**Gustavo Akira Uekita:** Sim.

**Erika Miwa Takahama:** Vamos ter os dedos para que não dê nada

**Gustavo Akira Uekita:** Hoje eu tô de olho nisso,

**Erika Miwa Takahama:** errado.

**Gustavo Akira Uekita:** tô analisando já.

  
  

### **00:06:21**

  

**Gustavo Akira Uekita:** Eu tô com datador de aqui aberto, verificando.

**Erika Miwa Takahama:** Tem gente passando.

**Gustavo Akira Uekita:** Eh, caralha, depois daquele lá que eu vi que o até o, caraca, eu esqueci quem era, Renan mostrou lá que passou, eu não vi se ele passou já em, já no comprovante. Eu tô só analisando via TR, você não dá nenhum erro. E aparentemente não tenho nenhum não.

**Erika Miwa Takahama:** Да. M.

**Gustavo Akira Uekita:** Eh, o pesso já já vai entrar,

**Thiago Lobo Da Silva:** Espero

**Gustavo Akira Uekita:** então vou Vocês querem esperar ele ou a gente já pode ir começando?

**Thiago Lobo Da Silva:** muito melhor, né?

**Gustavo Akira Uekita:** Uhum. que basicamente dá uns, a gente costuma dar 10 minutos de para 10 a 15 minutos para fazer os fazer o preenchimento de cada passo, né? 10 minutos pra gente fazer start do complete. Continue action points. Action points. Eu recomendo que a gente faça todo mundo junto no final e vamos esperar o Luiz. Então, enquanto isso, eu vou aqui vendo se tá passando o pessoal.

  
  

### **00:08:18**

  

**Gustavo Akira Uekita:** Olha, pelo menos na última hora não passou ninguém no Residence Pro Collecter.

**Guilherme Malinski:** Fala pessoal, tudo bem?

**Gustavo Akira Uekita:** Aí,

**Guilherme Malinski:** Beleza, galera. Eh,

**Gustavo Akira Uekita:** beleza.

**Guilherme Malinski:** o o Henrique comentou comigo que ele tá num pop aqui. Ele não acho que ele não vai conseguir entrar. Não sei se comentou com vocês. Eu tenho uma agenda agora 3:30 também.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Eu não sei se eu vou conseguir tocar a agenda aqui, tá? Vou precisar sair já. Não sei se vocês querem que remarque. Acho que acho que é melhor, né?

**Gustavo Akira Uekita:** Ah, não. O Henrique falou para eu tocar.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Aí eu aí eu fico aqui já pra gente fazer a retro. Qualquer coisa. A gente só tá esperando o Luiz entrar. Ele falou que já já vai entrar.

**Guilherme Malinski:** Beleza.

**Gustavo Akira Uekita:** Aí a gente já vai começar sim.

**Guilherme Malinski:** Não, fechou.

  
  

### **00:09:22**

  

**Gustavo Akira Uekita:** O link da do Bard tá aqui,

**Guilherme Malinski:** Então,

**Gustavo Akira Uekita:** tá no chat.

**Guilherme Malinski:** tá.

**Gustavo Akira Uekita:** Eu só tenho que ver se eu tenho permissões, né?

**Luiz Morais:** Boa tarde, pessoal. Desculpem a demora.

**Guilherme Malinski:** E Luis

**Gustavo Akira Uekita:** Opa. Edu. Tranquilo.

**Luiz Morais:** Tranquilo. Precis ir lá no Detran. Cheguei

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** agora.

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** Pessoal, o só para deixar o Luis também ciente. O Henrique tá em uma sala de BOPE agora, ele não vai poder participar, então ele pediu para eu tocar a agenda.

**Luiz Morais:** Oh Jesus.

**Gustavo Akira Uekita:** Eh, então vamos lá, pessoal. O link do Word tá aqui no chat. Vamos fazer o mesmo esquema de sempre, 10 minutos para fazer o que que é o start, né, que é o o que devemos começar a fazer. O stop é o que a gente deve parar de fazer, né, na opinião de vocês. E o continue é o que tá sendo bom e a gente tem que continuar, beleza?

  
  

### **00:10:23**

  

**Thiago Lobo Da Silva:** Beleza. Aí o action pontos a gente faz junto,

**Gustavo Akira Uekita:** É, o action points a gente faz junto no final,

**Thiago Lobo Da Silva:** né?

**Gustavo Akira Uekita:** lendo principalmente a parte do stop, principal lendo a parte do stop e do start, beleza? Olha lá,

**Thiago Lobo Da Silva:** Fechou. Bora

**Gustavo Akira Uekita:** pessoal.

**Thiago Lobo Da Silva:** lá.

**Gustavo Akira Uekita:** Vocês acham que uns 10 minutos, tá bom? Ou querem mais tempo?

**Thiago Lobo Da Silva:** A que até menos, mas quando todo mundo terminar aí a gente vai até 3:23, né?

**Gustavo Akira Uekita:** Uhum. Então 3:23 a gente para Só vou testar se já tá

**Thiago Lobo Da Silva:** a

**Gustavo Akira Uekita:** certinho pra gente. Só vou fazer um teste aqui. Tá aparecendo para vocês? Tá. Deixa eu eh Deixa eu ver aqui

**Luiz Morais:** Letra.

**Gustavo Akira Uekita:** onde

**Erika Miwa Takahama:** É, na configurações tem o quer que eu clique aqui mostrar comentários. Ah, não, não é comentários não.

  
  

### **00:11:21**

  

**Gustavo Akira Uekita:** não é comentários não.

**Erika Miwa Takahama:** Ué.

**Gustavo Akira Uekita:** Eu acho,

**Luiz Morais:** Precisionar.

**Gustavo Akira Uekita:** eu acho que o Henrique não deixou eu,

**Luiz Morais:** Precisa adicionar.

**Gustavo Akira Uekita:** não deixou eu como o cara de apresentação.

**Erika Miwa Takahama:** Pode ser isso.

**Gustavo Akira Uekita:** Legal.

**Luiz Morais:** Já,

**Gustavo Akira Uekita:** Ah,

**Thiago Lobo Da Silva:** Tem como criar um novo?

**Gustavo Akira Uekita:** eu crio aqui.

**Luiz Morais:** já.

**Gustavo Akira Uekita:** Eu vou me registrar aqui rapidinho e aí eu

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** já eu já crio o board aqui pra gente. Beleza, pessoal?

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** É, é coisas que um incidente não faz.

**Thiago Lobo Da Silva:** Угуm.

**Gustavo Akira Uekita:** E retro mês 07. Que mês é esse? Esse mês é 7. 7. Deixa eu ver. 7 de 2025 26. Aí a gente tem que fazer start stop. Continue bom que eu vou mexendo na ferramenta e desculpe como faz. Hum. É, agora sim que eu sou eu tô no negócio aqui fica melhor.

  
  

### **00:12:59**

  

**Gustavo Akira Uekita:** Ã, DD Edit Cars open Ah, mas falta o action points. Hum, vai sair, pessoal.

**Thiago Lobo Da Silva:** Não, tranquilo. Tem

**Gustavo Akira Uekita:** Essa primeira vez eu tô mexendo aqui.

**Thiago Lobo Da Silva:** pressa.

**Gustavo Akira Uekita:** Nossa. Vê se vocês conseguem entrar aqui.

**Thiago Lobo Da Silva:** Consegui. e escrevi um comentário

**Gustavo Akira Uekita:** Boa. Eu. Beleza,

**Thiago Lobo Da Silva:** aí.

**Gustavo Akira Uekita:** você escreveu e eu vou só hide cards. Boa. Tá certinho, pessoal. Não tem um action action points, mas eu vou anotar eles, já que a gente vai conversar tudo certinho, eu vou anotar eles, vou tirar print do quadro e vou mandar para, tá, pessoal? Então,

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** a gente faz até 3:27, tá bom, pessoal?

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Ótimo.

**Thiago Lobo Da Silva:** Bora lá. M.

**Gustavo Akira Uekita:** Bora lá. Mesmo esquema. Terminou, levanta, levanta a mão.

  
  

### **00:14:45**

  

**Luiz Morais:** falando no mudo aqui. Eu entrei atrasado. Start.

**Gustavo Akira Uekita:** O start são coisas que você quer que a gente comece a fazer, seriam interessantes pro time começar a fazer.

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** O stop são coisas que são pra gente parar de fazer e continue são coisas que a gente quer que continue sendo feitas. Beleza? É tipo, literalmente, é coisas que a gente queria fizesse, coisas que a gente quer que pare, que aconteça e coisas que a gente pretende continuar.

**Luiz Morais:** beleza.

**Gustavo Akira Uekita:** Quer que eu deixe anotado aqui para ficar mais

**Luiz Morais:** Não, tá tranquilo. Eu lembro só tirando a dúvida que eu entrei um pouco atrasado e também tá diferente

**Gustavo Akira Uekita:** fácil?

**Luiz Morais:** porque já peguei.

**Gustavo Akira Uekita:** Beleza, você já pegou,

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** então tá bom. Yeah. Opa, pessoal, deu para todo mundo terminar? Eh,

**Thiago Lobo Da Silva:** Só falta o Luís,

**Gustavo Akira Uekita:** Luiz ainda tá escrevendo algum card,

**Thiago Lobo Da Silva:** né?

**Gustavo Akira Uekita:** Luiz. Pronto,

  
  

### **00:24:42**

  

**Luiz Morais:** Podemos

**Gustavo Akira Uekita:** podemos ir. Beleza. Então, pessoal,

**Thiago Lobo Da Silva:** Valeu.

**Gustavo Akira Uekita:** vou compartilhar minha tela aqui. Vocês estão vendo a minha tela?

**Thiago Lobo Da Silva:** Sim.

**Luiz Morais:** Sim.

**Gustavo Akira Uekita:** Ótimo. Então vamos lá apresentar os cartes. Vamos lá. Vamos começar pela pela coluna de start. Planejar melhor para termos mais tempo de intervalo entre as entregas de design início e desenvolvimento. Acho muito bom. É uma é uma parte bem importante pra gente, né? Se a pessoa que escreveu quiser comentar

**Erika Miwa Takahama:** Fui eu. É só paraa gente não passar o mesmo sufoco que a gente passou agora, né, com os componentes. Eh, é que foi f\*\*\* que teve vários motivos que acabou, né, impactando assim essa entrega, mas eh eu acho que na ficou como aprendizado pra próxima a gente tentar evitar o máximo que essas mesmas coisas aconteçam nas próximas entregas para que a gente consiga ter esse intervalo maior para que também quando a gente fechar a gente sabe que vai ter alterações depois.

  
  

### **00:25:50**

  

**Erika Miwa Takahama:** Isso é normal, né, gente? Aí é o a realidade, mas pelo menos a gente tentar validar o máximo para evitar eh o mínimo dessas eh evitar para que seja apenas o mínimo necessário de alterações, assim. Eh, mas acho que é isso.

**Gustavo Akira Uekita:** Perfeito, perfeito. Eu concordo que a gente teve vários vários problemas nessa entrega, principalmente em relação à prazo, as mudanças de planejamento, mas vamos tentar dar um tempinho para fase ter o tempo de design, apresentar, a gente rever, analisar e ser mais menos arriscado, né, de desenvolver e ter uma uma mudança muito brusca.

**Luiz Morais:** Isso. Perfeito. Muita coisa a gente recebeu, algumas coisas a gente recebeu top down, não tinha como mudar essa parte não podemos fazer,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** mas algumas coisas sim. Eh, outras coisas dependemos muito do da square de customer jour lá. E o pessoal de ainda hoje me um pouquinho com com os termos, pessoal de orquestração, porque estão com arquitetura, né? Tem algumas coisas bloqueadas como biometria violí, não vou entrar em detalhe, mas a gente conhecendo melhor, a gente pode aprender como antecipar de repente ou até segurar algumas demandas como a gente tem feito ultimamente para evitar que a gente fique fazendo uma parte,

  
  

### **00:27:07**

  

**Thiago Lobo Da Silva:** com

**Luiz Morais:** depois tem retrabalho, altere, né?

**Gustavo Akira Uekita:** Sim, mas o foco principal é deixar um tempo para pro para o pessoal design, desenvolver as telas, né?

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** fazer toda a parte bonitinha e a gente depois e entender como faz e como ia faz seu fluxo, né? Que querendo ou não, algumas partes ficaram com uma parte ali, conversar aqui, conversa lá e teve que correr com a parte de renda. Então,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** faz sentido sim essa esse comentário.

**Luiz Morais:** com certeza.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Mais um tempo aí pro

**Gustavo Akira Uekita:** hã, tent, é, eu escrevi,

**Luiz Morais:** Sa

**Gustavo Akira Uekita:** tentar garantir mais tempo entre entre design lis de desenvolvimento. Beleza?

**Luiz Morais:** beleza.

**Gustavo Akira Uekita:** Mais ritos para o nosso ritmo de desenvolvimento. Inflamos agendas como dele, por não finalizarmos alguns assuntos. Quem escreveu quer comentar.

**Thiago Lobo Da Silva:** Fui eu que escrevi. Acho que eh surge a necessidade da gente ter mais algumas agendas,

**Gustavo Akira Uekita:** Eu

**Thiago Lobo Da Silva:** talvez uma frequência maior de refinamento ou discussão técnica mesmo e deixar dele mais objetivo.

  
  

### **00:28:26**

  

**Gustavo Akira Uekita:** concordo.

**Thiago Lobo Da Silva:** Ah.

**Gustavo Akira Uekita:** às vezes nós podemos focar em mais ritos ou a gente pode também começar com uma comunicação assim que mais efetiva para que a gente possa ter menos assuntos na, né? Querendo ou não, a gente tem um pósdade bem grande ainda,

**Thiago Lobo Da Silva:** Всё.

**Gustavo Akira Uekita:** na maioria das vezes ou prédade, né? Eu vou escrever aqui como pensar em Mas vocês acham que que quais retórios a gente poderia ter, por

**Luiz Morais:** É,

**Gustavo Akira Uekita:** exemplo,

**Luiz Morais:** eu acho que não dá para ter muito mais porque nós somos o nós somos camban. Nós não somos sprint, né? Eh,

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** então eu acho que realmente dá pra gente tirar e jogar parte para o ANC. Eh, como o Thigo falou aí, realocar mais coisas que a gente escute dele para repugada na dele, mas a nossa daily acho que não tem como ficar uma daily tão rápida em pé como a daily de sprint mesmo, não. Mas dá sim para enxugar principalmente esses dois pontos.

**Gustavo Akira Uekita:** Uhum. Então vou anotar aqui como tentar enxugar a tentar enxugar a Dave com Uhum.

  
  

### **00:29:33**

  

**Luiz Morais:** Mas a e refin.

**Gustavo Akira Uekita:** Encar com mais mensagens assin e refines. Beleza. Próximo. Iniciar um agente com papel de STF com conteos de trust para se apoiarem refinamento, principalmente com integração com outros times. Eh, alguém quer comentar?

**Thiago Lobo Da Silva:** Aí foi eu que coloquei, mas acho que é isso. Eh, acho que talvez a gente precise, não que seja ruim, mas até eh refinar um pouco melhor com alguns guardios aí que comentou comigo pra gente criar esse cara compartilhado e sempre passar por ele para questionar,

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo Da Silva:** né, o que a gente fez.

**Gustavo Akira Uekita:** eu não discordo. Eu acho que é bom a gente ter um quarto rail sempre pra gente, paraas nossas integrações,

**Luiz Morais:** Оa.

**Gustavo Akira Uekita:** pensando principalmente que nem sempre a gente vai ter tempo para analisar o o spike inteiro, né? Querendo ou não, a gente às vezes a gente tem um prazo mais apertado,

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** tem algum detalhe que acaba passando pela gente e isso é normal. Então é um bom é uma boa iniciativa.

  
  

### **00:30:49**

  

**Gustavo Akira Uekita:** Pode ser só um action point.

**Luiz Morais:** Cara, exato. É um action point e isso já conecta com aquele lá de baixo, né? Então pode até juntar, ó, tem relação que é usar ha eh,

**Gustavo Akira Uekita:** Ó. Ah,

**Luiz Morais:** com base de conhecimento compartilhado.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** Eh, a gente pode criar esse hag, exatamente pra gente colocar esse compartilhamento compartilhado, eh, conhecimento compartilhado, não só dos nossos, eh, repositórios, mas também outros repositórios que têm ess interseção conosco e colocar esse agente eh,

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** por exemplo, conhecendo essa base de conhecimento, nos ajudando no review, por exemplo, e outras aplicações, né? Acho que vale a gente eh tirar um tempo para fazer um papo sobre ele e a gente montar essa iniciativa. Aí fica

**Gustavo Akira Uekita:** acho, eu acho muito legal as ideias.

**Luiz Morais:** top.

**Gustavo Akira Uekita:** Podemos sim fazer isso. Eh, só é só arranjar um tempinho, né? Mas a gente consegue.

**Luiz Morais:** É tempo. É só achar tempo, né? Tá,

**Gustavo Akira Uekita:** Uhum.

  
  

### **00:31:43**

  

**Luiz Morais:** nosso bord tá pesado.

**Gustavo Akira Uekita:** tá pesadíssimo. Esse aqui é os cerimônios mais específicos para refinamento com a nova forma de a quis te falar que é pra gente começar a fazer ou mais refinamentos ou a gente especificar mais os refinamentos que a gente já faz pra gente ter formas melhores de utilizar IAP, porque querendo ou não, a gente ainda tem um um viés um pouco de quebrar aí muitas tarefas, tem muita coisa que a gente ainda faz em relação a à nossa forma que a gente trabalhou desde sempre antes da né, então a gente quebrava tarefas menores para ter mais de visibilidade de tarefas, a gente poder fazer a paradação entre muitas pessoas, ter contextos menores para que você a pessoa também não se

**Luiz Morais:** Muito scran ainda, muito aquela metodologia ágil que o ágil já tá ficando absoleto.

**Gustavo Akira Uekita:** é muito planejado. É que o ágil ele veio por uma forma de a gente fazer a parte de resposta a mudanças, mas como a IA executa muito rápido, ela por si só é resposta à mudança.

**Luiz Morais:** E eu acho que vale nessas cerimônias, teve uma cal que o que puxou foi o acordos do time, lembra?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Acho que a gente poderia puxar uma dessa pra gente discutir novas formas da gente trabalhar, né?

  
  

### **00:33:06**

  

**Gustavo Akira Uekita:** Sim, principalmente que a gente vai ter o Lemon Pai, a gente vai ter outras coisas que até outros times vão trazer pra gente,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** né? O Lemon Pai é uma parte bem interessante que eu até eu tenho que eu admito que eu tenho que estudar um pouco para entender como vai

**Luiz Morais:** também.

**Gustavo Akira Uekita:** funcionar.

**Luiz Morais:** Meu pai, acho que a Érica que deve entender mais, né?

**Erika Miwa Takahama:** Não, eu preciso também me aprofundar mais, assim,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** a promessa é de que evolua muito assim, a questão de IA, facilite muito para design e facilite também muito para vocês, né, de engenharia para puxar mais rápido os componentes. Eh, mas eu não testei ainda na prática assim usando a Cláudia, eu preciso me mergulhar também.

**Gustavo Akira Uekita:** Justo. Mas a gente vai vendo esses novos ritos, essas novas formas de trabalhar, a gente vai estudando junto, a gente vai analisando junto para que a gente encontre o a melhor forma harmônica entre a gente, entre nós aqui dentro do time. Ã, e esses dois por si só eram formas de trabalhar. Esse daqui eu vou, eu juntei esses dois por causa que são rituais, né?

  
  

### **00:34:11**

  

**Gustavo Akira Uekita:** Que questões de a, questão de mais rituais pra gente não falar tanto na Davey. Acho interessante.

**Luiz Morais:** Puxa essa última também aquilo.

**Gustavo Akira Uekita:** Qual?

**Luiz Morais:** Já já relaciona essa última aí.

**Gustavo Akira Uekita:** Ah, verdade. Aqui embaixo,

**Luiz Morais:** Já falou.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Eu não vou falar porque nós já falamos dela, então já seria

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** relante.

**Gustavo Akira Uekita:** Vamos ver. Tes automatizado.

**Luiz Morais:** Pronto, cara. Eh, essa aí eu coloquei e teste G toend. Eu acho que principalmente agora que nós temos eh a esteira com mais widgets, nós não vamos poder ficar cobrindo widget toda hora. Eh, eu já usei test to end era muito bacana porque quando quebrava até mesmo por impacto de outra squad cross, ele detectava automaticamente, dava aquela tranquilidade da gente saber que se qualquer coisa causasse regressão,

**Thiago Lobo Da Silva:** Так.

**Luiz Morais:** a gente detectava logo. E eu acho que é uma prática que vale aqui. O esforço não deve ser tão não é tão grande da quantidade que a gente tem de cobertura. Acho que faz, acho que faz sentido.

  
  

### **00:35:13**

  

**Gustavo Akira Uekita:** Perfeito. Podemos sim utilizar o teste to end. Eh, eu só vou deixar lá dentro que a gente não tem como fazer o end to end completo com o Seraso, por exemplo, eh, com Ser ou com a própria único. Eles têm uns bloqueios lá que eu não vou lembrar especificamente qual o nome, mas eu desbloquei. Então a gente teria que meio que burlar a parte do cliente fazer a própria biometria, mas de resto, todos os fl, todas as chamadas, todas ele vê a tela principal, por exemplo, tela de introdução, a tela de sucesso, a gente poderia sim fazer pra gente ter pelo menos a certeza que essas partes estão funcionando. em relação à parte do SDK em si,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** fica um pouco mais complicado.

**Luiz Morais:** É, o de biometria a gente teria um algumas partes que a gente não poderia cobrir.

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Mesmo assim, como você falou, a gente poderia eh cobrir outros fluxos. de documentoscopia. Eu acredito que dá para cobrir todos, não em eh local host, mas em stage. Depois a gente discute algumas práticas, mas eu já tive algumas práticas aqui no no pré push ela rodava e era muito legal porque já garantia que a pipe de stage era mais rápida e depois também noje antes de fazer alguma release rodava de novo.

  
  

### **00:36:32**

  

**Luiz Morais:** Tem algumas formas que funcionam melhor de um time pro outro, mas no geral acho que a gente vai achar formas que a gente vai valer bastante a

**Gustavo Akira Uekita:** Uhum. Beleza.

**Luiz Morais:** pena.

**Gustavo Akira Uekita:** Isso daqui também entrou com o action point. Eh, usar Peto Figma. Alguém quer comentar

**Luiz Morais:** Eu coloquei essa daí. Eh, não sei se eu tô confundindo o Lemon Pie com o MCP do Filo,

**Gustavo Akira Uekita:** sobre?

**Luiz Morais:** mas não sei se o Lemon pie ou alguma ferramenta que eles vão nos entregar já substitui. Mas eu acredito que tá na hora da gente fazer a IAR, ela ter acesso aos aos aos aos aos protótipos.

**Gustavo Akira Uekita:** Design. M.

**Luiz Morais:** Isso até para poder consumir menos tokens, eh ter mais agilidade.

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Vale a gente tirar um tempo também.

**Gustavo Akira Uekita:** eu vou falar um eh, eu vou falar que eu já tentei, mas sem de mod é

**Luiz Morais:** É, eu também resetei,

**Erika Miwa Takahama:** Então,

**Gustavo Akira Uekita:** difícil.

**Erika Miwa Takahama:** é isso que eu ia falar. O, eh, eu acho que pra gente ter MCP do Figma assim funcionando certinho, para vocês teria que ter dev mode, né?

  
  

### **00:37:34**

  

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** É, é isso que tá em negociação ali com a R de design, a Carol, ela falou na, acho que foi a R, né, que isso tá um pouco em negociação.

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** Tem algumas pessoas que eu acho que eles estão testando sim o Dev Mode para conseguir fazer, mas eu não sei se eles vão abrir para todo mundo, se vai ser limitados, porque é caro esse plano, então talvez tenha uma certa um custo adicional ali. Mas é, tá no plano assim, porque isso facilitaria muito também um

**Thiago Lobo Da Silva:** Nossa, assim,

**Erika Miwa Takahama:** desenvolvimento.

**Thiago Lobo Da Silva:** acho que vários pontos que a gente fica voltando, né?

**Gustavo Akira Uekita:** S

**Luiz Morais:** É,

**Thiago Lobo Da Silva:** Resolveria.

**Erika Miwa Takahama:** Tá.

**Gustavo Akira Uekita:** tem

**Luiz Morais:** hoje a prática que eu faço é pegar os os protótipos e colocar no plano, só que isso consume bem mais tokens.

**Gustavo Akira Uekita:** sim que se não ficar no plano ainda, você vai teria que, sei lá, copiar e colar, tirar um print colado dentro do próprio cloud, não é tão

**Erika Miwa Takahama:** E o f\*\*\* é que quando é print, eu sinto que eles ele não entende bem assim as coisas.

  
  

### **00:38:32**

  

**Gustavo Akira Uekita:** eficiente.

**Thiago Lobo Da Silva:** Eh

**Erika Miwa Takahama:** Eu já testei muita coisa também e ele sempre erra.

**Thiago Lobo Da Silva:** Ja.

**Luiz Morais:** Não, ele não consegue pegar,

**Erika Miwa Takahama:** Ка.

**Luiz Morais:** por exemplo, tamanhos, porque quando você pega o print, a proporção do seu print e atrapalha ele. Não sabe se o botão tem 40 pixels, então muita coisa perde.

**Gustavo Akira Uekita:** ele chuta, ele inferee. Eh, esse é o problema. Mas eu concordo em usar MCP do Figma.

**Luiz Morais:** Exatamente.

**Gustavo Akira Uekita:** Se a gente tiver acesso, se tivermos acesso uma hora, a gente usa o MCP. Enquanto eu não tiver, a gente vai utilizando meios alternativos que não são os melhores, não é o melhor dos mundos, mas é o que tem para hoje.

**Luiz Morais:** Oh.

**Gustavo Akira Uekita:** O ar aqui tentetar um novo modelo de trust de suas relações facilitada para todos os envolvedores do time. Alguém quer comentar?

**Luiz Morais:** Essa daí não foi eu que coloquei, mas eu acho que vale eu fazer um comentário.

**Thiago Lobo Da Silva:** Так.

**Luiz Morais:** Eu já fiz algumas propostas até paraa Aurélio.

  
  

### **00:39:39**

  

**Luiz Morais:** Eh, até existe algumas coisas não convencionais aqui em Trust, por exemplo, os contextos, né? Eles não não estão bem delimitados como DDD canone, mas parece que não é a visão da arquitetura aqui. Eles não gostam muito de microsserviço, bem micro, eles gostam mais de macrosserviço, só que não falha esse nome porque fica feio e o pessoal também não gosta,

**Gustavo Akira Uekita:** So

**Luiz Morais:** entendeu? Então nem que é monolítico, não diga que é monolítico e também não tente dizer: "Olha, isso aqui não é microsserviço". Agora, no início, eu fiquei um pouco com a Pug atrás da orelha, mas agora eu concordo com eles, cara, porque realmente nessa nível de granularidade que tá, eh, o custo de manutenção é bem menor, eh, o, a dependência entre esse quad também é bem menor. Então, a princípio, parece ruim, mas quando a gente vai entender a governança disso aí justifica. Então isso é algo que a gente tem que ir eh acompanhando, né, o o crescimento principalmente dessa arquitetura nova e talvez faça sentido propor mais mudanças no início, mas agora eu acho que não dá para fazer muita coisa, só acompanhar a mesa, porque tá funcionando bem para hoje, o pessoal não quer mudar.

  
  

### **00:40:51**

  

**Luiz Morais:** Só só devemos ter cuidado com os conceitos aí porque não tá canônico e também não é bom. O pessoal não gosta de ouvir isso.

**Gustavo Akira Uekita:** Mhm.

**Thiago Lobo Da Silva:** Não, esse esse Opa, desculpa aí tá dando uma travadinha,

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo Da Silva:** foi que coloquei Aí, e acho que é muito mais paraaula de conhecimento da gente do que inserir algo, né, no sistema trust. Então,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** e eu acho que falta

**Thiago Lobo Da Silva:** é, não, acho que é só uma representação. Isso, uma documentação.

**Gustavo Akira Uekita:** documentação.

**Luiz Morais:** É, faltou documentação.

**Thiago Lobo Da Silva:** arquitetaram o certo,

**Luiz Morais:** Você falou, falou a palavra

**Thiago Lobo Da Silva:** o nome não era novo modelo,

**Luiz Morais:** boa.

**Thiago Lobo Da Silva:** não seria arquitetar uma nova documentação para conhecimento da gente.

**Gustavo Akira Uekita:** Eh, eh, é eh, voltar com os antigos documentos, né?

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** A gente tinha antes em Trus, a gente tinha muito documento C4, a gente tinha muito documento de sequência também, a gente tinha diagrama de sequência, a gente tinha diagramas de a gente tinha alguns diagramas.

  
  

### **00:41:42**

  

**Gustavo Akira Uekita:** Eh, isso se perdeu com o tempo por causa que quem fazia isso era o nosso STF. Eh, mas a gente pode voltar sim a fazer documentar mais, fazer algo mais voltado a próxima nossa próx a nossa base de conhecimento, né? Eh, principalmente para realmente para os novos desenvolvedores, porque se for pensar, né,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** o Borgard de Trust não é tão simples.

**Luiz Morais:** O on board tá não tá tão simples não. É realmente falta documentação. A gente só tem que ter esse cuidado com no tocar no na questão arquitetural que a arquitetura a gente tá vivendo uma transição de arquitetura.

**Gustavo Akira Uekita:** Hoi

**Luiz Morais:** Tem arquitetura que não é canônica eh eh no sentido de padrões arquiturais. Eu falei que o pessoal não gosta que a gente fique assistindo porque realmente tá tendo uma mudança que parece, me parece que o padrão novo vai ficar bem melhor. Então a gente vai ter que absolvendo por um tempo a questão arquitetural eh um pouco de mistura de padrões. Fora isso, a documentação realmente a gente tá tá em débito.

**Gustavo Akira Uekita:** É, a gente tá devendo um pouco.

**Luiz Morais:** É isso. Eu acho que também a gente tá com muitas demandas, né?

  
  

### **00:42:46**

  

**Luiz Morais:** tirar um tempo pra gente eh atualizar mais essas

**Gustavo Akira Uekita:** Uhum. Perfeito.

**Luiz Morais:** docas.

**Gustavo Akira Uekita:** Opa, Henrique,

**Henrique Luiz Sousa:** Eí,

**Gustavo Akira Uekita:** tranquilo.

**Henrique Luiz Sousa:** gente, tranquilo?

**Gustavo Akira Uekita:** A gente tá fazendo a parte de do start

**Luiz Morais:** Opa.

**Gustavo Akira Uekita:** agora. Boa. Eh, ó, começar e atualizar o fronte dos nossos componentes.

**Henrique Luiz Sousa:** Bo

**Gustavo Akira Uekita:** Tem muita coisa desatualizada.

**Luiz Morais:** É,

**Erika Miwa Takahama:** Foi,

**Luiz Morais:** e despadronizado também.

**Erika Miwa Takahama:** eu coloquei. É, o Luiz tá, o Luís Henrique tava na reunião, né, que rolou ali na semana passada.

**Gustavo Akira Uekita:** Yeah.

**Erika Miwa Takahama:** Eu acho que a Rafa trouxe as gravações das interfaces da esteira e tem muito componente ali que tem vários loading despadronizado, desnecessariamente. Às vezes, eu acho, a gente deveria padronizar quando a gente deveria usar quais tipos de loading. Eh, nossos componentes também já é, já tem um tempinho ali, né? já tem, já vai fazer um aniversario eh,

  
  

### **00:43:42**

  

**Luiz Morais:** É.

**Erika Miwa Takahama:** então eles têm algumas coisas que tá num padrão antigo que foram mudados quando tava em benefícios também,

**Luiz Morais:** Precisa

**Erika Miwa Takahama:** aí veio para cá e aí acabou mudando também. Então, eh, a gente precisava começar a puxar um pouco dessas atualizações assim pra gente tentar manter o padrão na esteira inteira assim, né, com os outros componentes também. M.

**Luiz Morais:** pegar um para isso daí e achar um espaço para ele.

**Gustavo Akira Uekita:** Mas perfeito mesmo. É uma coisa que o pessoal tava falando com até o Renato tinha escrevido para mim que, tipo, documentoscopia e biometria tava muito fora do padrão. Eu falei: "Eh, em outro momento iremos pegar isso para fazer asas mudanças, porém por enquanto é só renda de resistência". Eh, beleza. Então, a gente escrever um um épico épico para eh atualizar os componentes os componentes antigos, documentoscopia e biometria. Beleza? Eu tô falando no mudo. Muito legal. Ah, partindo pra parte stop, pessoal, eu escrevi aqui o, eu escrevi a ação de a gente meio que escrever um épico para atualizar os componentes antigos, né?

  
  

### **00:45:15**

  

**Gustavo Akira Uekita:** Tanto biometria como documentoscopia. E aí a gente pode ver com o Henrique se ele acho que é um épico novo, se a gente vai tratar isso como a gente traca quick, mas aí a gente pode ver depois. O importante é a gente ter mapeado isso.

**Luiz Morais:** Deve ser algo pequeno, então.

**Henrique Luiz Sousa:** A gente tinha um um épico de débito técnico que a gente acabou transferindo ali para components, né?

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** Será que faz sentido a gente criar um novo de débito técnico e deixando registrado no backlog esses essa essas demandas que a gente vai

**Gustavo Akira Uekita:** É interessante.

**Henrique Luiz Sousa:** mapeando?

**Gustavo Akira Uekita:** É interessante. Eh, eu só não sei qual a diferença dele pro que com

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** isso.

**Henrique Luiz Sousa:** que o quick win a gente olha olha para nesse sentido quando é uma coisa que entrega valor rápido, entendeu? Tipo, sei lá,

**Gustavo Akira Uekita:** Hm.

**Henrique Luiz Sousa:** eh, pô, mapei que ajustar um índice em em documento em documentoscopia vai melhorar a performance da aplicação. Tipo, é algo que a gente entregou valor e que é uma coisa rápida de se fazer,

**Gustavo Akira Uekita:** M.

  
  

### **00:46:26**

  

**Henrique Luiz Sousa:** entendeu? O débito técnico é algo que precisa ser feito, mas que não necessariamente vai ter um valor para de negócio para para pro porque tá acontecendo.

**Gustavo Akira Uekita:** Perfeito.

**Luiz Morais:** principalmente

**Henrique Luiz Sousa:** É mais ou menos essa linha.

**Gustavo Akira Uekita:** Então faz sentido.

**Luiz Morais:** principalmente,

**Henrique Luiz Sousa:** É o quick é mais associado com o negócio,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** principalmente naquele conceito que tava tech improvements, que encaixa também melhorias, né? Eh, quer ou não, padronização,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** essa eh trazer para um novo padrão também é uma melhoria. Eu acho que encaixa melhor do que o Kins, porque ele não vai ser tão rápido,

**Gustavo Akira Uekita:** Não, eu até eu teria

**Luiz Morais:** não vai ser, não é um épico padrão, vai ser menor,

**Gustavo Akira Uekita:** muita

**Luiz Morais:** talvez ali umas três a cinco tescas no máximo, até duas grande assim, se quiser descubo grande.

**Gustavo Akira Uekita:** É, seria umas duas médias. Então eu acho que vale a pena sim, gente, a gente voltar com tech improvements, porque a além disso a gente tem outras coisas que eu que a gente pode ir mapeando e depois a gente pode ir atacando.

  
  

### **00:47:30**

  

**Gustavo Akira Uekita:** Beleza, boa. Eh, vamos lá. Stop. Daily com muitos assuntos no pós da eh, eu acho que a gente comentou nessa parte aqui da T.

**Luiz Morais:** É concesso

**Gustavo Akira Uekita:** É consenso. É consenso que a gente fala muito nass.

**Luiz Morais:** unânimo.

**Gustavo Akira Uekita:** É bom a gente realmente como como escrevi no Action Point e tratando mais no assink e tentando levar mais assuntos pro refin.

**Luiz Morais:** E outra coisa, acho que a gente deveria focar naquelas três perguntas do da, né? o que eu fiz, eh, o que eu vou fazer e se tem um bloqueio ou não. qualquer coisa além disso, qualquer explicação até mesmo do que foi feito pós

**Gustavo Akira Uekita:** Sim, perfeito. Eh,

**Luiz Morais:** dele.

**Gustavo Akira Uekita:** não conferi com design ao final da entrega das telas se elas estão corretas. Isso daí vai para mim. É uma autocrítica que em residência tecnicamente eu coloquei lá no grupo, mas eu não esqueci de marcar Éric. Então, my bad. Eh,

**Luiz Morais:** Colocar Érica naquele naquele @ trust Davidins porque às vezes a gente esquece de marcar ela porque ela não colar.

  
  

### **00:48:38**

  

**Gustavo Akira Uekita:** se é verdade. Pode falar, Erica.

**Erika Miwa Takahama:** Boa. Só comentar porque eu coloquei no contínuo eh o fazer validação de interface em call que nem testamos com

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** renda. Eu acho que funcionou bem assim,

**Gustavo Akira Uekita:** Eu eu achei muito interessante,

**Erika Miwa Takahama:** não sei que você você achou, Kira.

**Gustavo Akira Uekita:** tanto que seria o meu action point, eh, fazer no final de toda entrega,

**Erika Miwa Takahama:** Boa.

**Gustavo Akira Uekita:** ir lá fazer uma reunião com a Érica, mostrar pro Gui como tá funcionando.

**Luiz Morais:** Isso é uma cerimônia chamada review, né, do

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** do

**Gustavo Akira Uekita:** Mas como a gente não tem muitos ritos,

**Erika Miwa Takahama:** exatamente.

**Gustavo Akira Uekita:** né, porque a gente tá usando camb,

**Erika Miwa Takahama:** É.

**Gustavo Akira Uekita:** não sei se ele entraria como como um rito, né? Exatamente. Mas eu achei eu achei muito bom que a gente conseguiu repassar.

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** já pegou um monte de de inconsistência com o próprio Figma e deixou mais fácil também até para mim resolver os problemas,

  
  

### **00:49:27**

  

**Erika Miwa Takahama:** É, então eu eu fiquei pensando nisso porque aí a gente já coloca tudo no Gemen faz o Gemen anotar tudo e fazer um uma

**Gustavo Akira Uekita:** né?

**Erika Miwa Takahama:** lista já completa dos ajustes. Aí o Gui também consegue participar já e ver também alguns pontos que eu não vi. E acho que isso facilita também a me fazer lembrar, né, de de ver as telas também, porque eu também eu quando você postou no canal lá, eu acho que eu devo ter visto, mas eu nem lembrava assim, talvez deix para depois,

**Gustavo Akira Uekita:** Hum.

**Erika Miwa Takahama:** eu não vi depois. Eh, então acho que isso força a gente também a sempre revisar assim.

**Gustavo Akira Uekita:** E eu acho bom.

**Erika Miwa Takahama:** Aleluja.

**Gustavo Akira Uekita:** Eu até acredito que a gente pode colocar todo o time inteiro da próximas que aí esse o time como posicional obviamente, né? Não precisei todo mundo, mas é interessante a gente deixar para cada final de entrega a gente ter uma conferência

**Luiz Morais:** É, principalmente o a pessoa que quiser pegar contexto.

**Gustavo Akira Uekita:** comum.

**Luiz Morais:** Eu mesmo tava muito focado no outro contexto. Acho que fazia sentido eu acompanhar até mesmo para ver algumas coisas.

  
  

### **00:50:22**

  

**Luiz Morais:** Acabei rodando eles também no L de for, mas faz sentido chamar alguns

**Gustavo Akira Uekita:** Que você acha,

**Luiz Morais:** opcional.

**Gustavo Akira Uekita:** Henrique? tá no

**Luiz Morais:** M.

**Gustavo Akira Uekita:** mudo.

**Henrique Luiz Sousa:** Eu tava finalizando lá a sala do BOP, eu acabei ouvindo bem aqui. Vocês comentaram de fazer um review do que a gente tá entregando e e colocar o time, chamar o time. É

**Gustavo Akira Uekita:** Ah, é basicamente o quê?

**Henrique Luiz Sousa:** isso.

**Gustavo Akira Uekita:** Eh, nessa última entrega que eu eh teve duas entregas, né, de telas. Teve a tela de renda e a tela de residência.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Tela de residência. Eu só deixei os prints na lá no canal do Projecttec. Eh,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** e não serviu, não foi tão bem assim os reviews. Demorou um pouquinho porque eu esqueci de marca Érica. Eh, tem esses pontos.

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** E na tela de renda eu já a gente já fez uma reunião com eu, Érica e o Gab e o Guilherme e meio que saiu bem melhor.

  
  

### **00:51:19**

  

**Gustavo Akira Uekita:** A gente saiu lá com pontos atacar. O Geminai já anotou tudo pra gente. O aí o Gui também pode participar,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** ver alguns ver os pontos de produto. Então é bem é fazer esse review no final da entrega, né, que pra gente dar o don, o canimbo de don, principalmente eh das telas e do funcionamento em si,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** que querendo ou não, print às vezes fica meio ruim de ver. vídeo também às vezes.

**Henrique Luiz Sousa:** Uhum. Não, acho legal. Acho acho bom a gente fazer assim.

**Gustavo Akira Uekita:** Beleza, fazer reviews em Eu tô anotando

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** Oh.

**Gustavo Akira Uekita:** aqui, fazer review toda o final de entrega de telas. Aí os aí os os actions points, né, que era aquela última coluna, eu não consegui colocar, não sei como funciona muito bem esse esse retro. É que eu não eu não tava como dono daquele board.

**Henrique Luiz Sousa:** Ah, imaginei. Ele tem um ED aqui,

**Gustavo Akira Uekita:** Aí eu creio.

**Henrique Luiz Sousa:** ó.

  
  

### **00:52:29**

  

**Henrique Luiz Sousa:** O botãozinho azul ali em cima. Acho que é ele que adiciona a coluna.

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** É

**Gustavo Akira Uekita:** Caraca. Eh, dei uma tesouró aqui, gente.

**Henrique Luiz Sousa:** boa.

**Gustavo Akira Uekita:** Foi bom. fazer todo final de entrego de telas

**Henrique Luiz Sousa:** Nunca

**Gustavo Akira Uekita:** com Beleza, pessoal, depois eu anoto todos os action points aqui para vocês. Eh, vamos lá deixar monitores mesmo, mas não significando nada. Essa daqui é minha, porque tem muito monitor que às vezes não significa nada pra gente. Eh, como por exemplo, a gente tem um monitor de faceem match, não sendo eh não tendo facem match durante a última hora, que não significa muita coisa pra gente. Se, por exemplo, documentoscopia tá funcionando, se biometria tá funcionando, logo face deveria funcionar de qualquer forma. Se não houve chamadas, não tem porque a gente estar de olho, né? Isso seria mais da BU, por exemplo. Eh, isso isso é diferente da Netrin, tá, pessoal? Que é a nossa questão de monitor de dados bancários.

  
  

### **00:54:05**

  

**Gustavo Akira Uekita:** dados bancários é uma nuance um pouco diferente, porque tecnicamente a gente que escolheu o fornecedor e a gente é corresponsável, mas quem faz a questão de man de manutenção e chamar o provedor é o time de decision e N1, se eu não me lembro. Я

**Henrique Luiz Sousa:** esse esse alarme do Facem Match em específico, eu lembro quando a gente criou ele,

**Gustavo Akira Uekita:** промеum

**Henrique Luiz Sousa:** que foi um incidente que teve que acho que bem que começar a política falhou em chamar o facem match e a gente criou para tentar alertar,

**Gustavo Akira Uekita:** eu até entendo que é qual foi o motivo,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** né, que é da época, mas eu acho que neste momento não sei se vale tanto. Se, por exemplo, a gente for alertado porque, ah, não sei, dados adicionais tá com problema, sabe?

**Henrique Luiz Sousa:** Uhum. Eu concordo.

**Gustavo Akira Uekita:** Eu tem muitas nuances,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mas é mais pra gente revisar os monitores, fazer mais uma limpa.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Apesar de que eu já fiz uma limpa já, o time já também já fez uma limpa já em base em alguns monitores,

  
  

### **00:55:17**

  

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** a gente tá revisando, mas eu peço para que o pessoal fique revise também se achar que o monitor tá ruim, etc. a gente pode discutir, fazer a parte

**Luiz Morais:** acho que tem vários ruins, só que principalmente são bem antigos que da época que eu não cheguei,

**Gustavo Akira Uekita:** de

**Luiz Morais:** que não não teve pouco pouca evidência. Então, acho que vale aquela aquela ca de revisão de monitor para ver se a gente limpa mais alguns.

**Gustavo Akira Uekita:** que acham de a gente fazer uma de revisão de monitores.

**Thiago Lobo Da Silva:** Acho

**Gustavo Akira Uekita:** por exemplo, uma vez por

**Luiz Morais:** Boa pouquinho.

**Gustavo Akira Uekita:** mês.

**Luiz Morais:** É, acho que é interessante a gente marcar uma próxima e a gente vai sentindo sem frequência determinada,

**Thiago Lobo Da Silva:** válido.

**Luiz Morais:** né? Porque, por exemplo, eu, Thiago,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** nós já temos como contribuir com aqueles monitores que não agregam muito, mas eh devido os a gente não ter se envolvido muito com esse contexto, principalmente os antigos, eh eu não vou conseguir, tipo, bater o martelo para dizer se é algo que que já vale matar ou não.

**Thiago Lobo Da Silva:** É, eu acho que é isso, sentir a próxima.

  
  

### **00:56:23**

  

**Luiz Morais:** Acho que sempre,

**Thiago Lobo Da Silva:** Se for se

**Luiz Morais:** sempre que a gente sentindo que tem alarmes ali que não tá legal,

**Thiago Lobo Da Silva:** Oh.

**Luiz Morais:** a gente senta, né?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Dá uma enxugada.

**Gustavo Akira Uekita:** Eu acho interessante pra gente diminuir o nosso time traction, né? Principalmente porque tem muita monitor que é simplesmente apita e fica poluindo o nosso radar.

**Luiz Morais:** Tem uns que que não significam praticamente nada desde esse esse ano

**Gustavo Akira Uekita:** Oning também.

**Luiz Morais:** inteiro teve alguns aqui que não falaram nada, só aparece lá só para a gente desmarcar com ele.

**Gustavo Akira Uekita:** Boa. Então eu coloquei aqui reunião de revisão dos monitores. Vamos lá. dar a tarefa como don sem realizar com os times afetados. Esse daí que também sou eu. Eh, em relação a essa última entrega com com a integração com o time de 10, a gente teve essa última questão com Eduardo Costa aqui de falar sobre emissão de eventos de decisioning sem eh em trust, né? Eu tive não tem problema, pessoal. Às vezes tem um miscomunication mesmo, às vezes acontece, mas é sempre bom a gente revisar com outro time, tá?

  
  

### **00:57:36**

  

**Gustavo Akira Uekita:** Se a gente vai afetar, se a gente vai emitir alguma coisa diferente. É sempre bom a gente falar com quem a gente vai integrar quando a gente terminar a tarefa para ver se tanto antes quando a gente tá planejando, quanto depois para ver se realmente tá tudo de acordo. Tá

**Thiago Lobo Da Silva:** Perfecto.

**Gustavo Akira Uekita:** bom? Quer falar alguma coisa?

**Luiz Morais:** Não, estamos esperando você puxar o próximo aí e já tenha é é bem

**Gustavo Akira Uekita:** Ah, beleza. PR crítico sem evidências de teste.

**Luiz Morais:** parecido. É bem parecido, né? A a questão de revisar comos afetados tem a ver com review também. Eh, sinto que a gente, alguns a gente deveria colocar mais evidências, fazer mais testes end to end. Eh, reforça também a questão de que você já fez a revisão com os times afetados, aumenta a confiabilidade lá do review e também evita risco de regressão. Não precisa todos, né, principalmente aqueles que a gente quebra e vai eh despachando, mas principalmente aqueles mais críticos do final ali da entrega. Acho que vale a gente colocar eh evidências de test end to end. Eh, se for end points, evidência de postm, colocar ali o cur se alguém eh quiser fazer algum alguma para facilitar, se alguém quiser rodar também, achar que algo é crítico, né?

  
  

### **00:58:56**

  

**Luiz Morais:** a gente enriquecer mais com evidência de teste.

**Gustavo Akira Uekita:** Acredito que a gente pode voltar com um antigo método de, ã, por exemplo, telas a gente colocar prints. Ã, se for questão de backend, podemos colocar questões do datadog, os testes em stagem do datadog, por exemplo. Eh, eu vou colocar evidências no PR.

**Luiz Morais:** Bom, e mesmo que seja algo só de back end, isso que vale a evidência do test end, porque o test end prova que passou ali e que aquele fluxo continua sem regressão.

**Gustavo Akira Uekita:** como eh testes prints das telas, testes end to end e deixa eu

**Luiz Morais:** A maioria desses que estamos falando é a coisa que 1 minuto,

**Gustavo Akira Uekita:** ver.

**Luiz Morais:** 2 minutos dá para fazer. Então, o custo é bem baixo e aumenta muito a contabilidade.

**Gustavo Akira Uekita:** Uhum. Apesar de que às vezes em stage vai ter alguns mocks, etc., mas aumenta bastante confabilidade mesmo. Eh, em questão do Bora lá, pessoal. Continue fazer spike baseado na parte da IA. Alguém quer comentar? Eh, basicamente é o ritual, é realmente o ritual que a gente tá seguindo, né?

  
  

### **01:00:20**

  

**Gustavo Akira Uekita:** eh continuar a gente fazendo as spikes baseados na parte de Iá, continuar fazendo cerimônios em volta da IA, porque no final a IA que vai executar a melhor parte, né? Nosso trabalho como arquitetos agora no momento é fazer a parte de planejamento. Boa. Resposta rápida a

**Henrique Luiz Sousa:** Eh, nesse ta eu tenho um ponto rápido, um pontinho rápido pra gente de reflexão,

**Gustavo Akira Uekita:** incidentes.

**Henrique Luiz Sousa:** né? Eh, com certeza ela traz mais velocidade para nós, ela agrega bastante, mas eu sinto falta da gente ter uma uma discussão de arquitetura antes da gente chegar na IA. Então,

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** acho que vale a reflexão pros próximos de como a gente pensa no desenho da solução, né, no que a gente acha importante que seja feito. E aí nem todas vão vão ter esse cenário, né?

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Mas eh uma discussão ali da nossa arquitetura antes de de chegar para Iá, eu acho que é

**Gustavo Akira Uekita:** Eh, só entra no outro ponto que a gente falou antes,

**Henrique Luiz Sousa:** interessante.

**Gustavo Akira Uekita:** né, do start, que é mais ritos, né, tecnicamente é mais não é mais cito, a gente chegou na conclusão que é aumentar um pouco o ref,

  
  

### **01:01:36**

  

**Luiz Morais:** Isso,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** é que a gente ou deixa muita coisa para da,

**Luiz Morais:** Exatamente.

**Gustavo Akira Uekita:** né, por exemplo, a gente tá a gente deixa uma da muito grande e um repile muito pequeno às vezes pelo tamanho

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** das soluções,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** etc.

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** Então é bom a gente deixar um pouco maior os os refining, ter um tempo maior de planejamento, falar sobre mais arquitetura, né? Acho mais interessante.

**Luiz Morais:** Exatamente.

**Gustavo Akira Uekita:** Что?

**Luiz Morais:** Eu acho que e nesse ponto mesmo a gente tem que ter mais uma participação humana. A gente pode até usar IA para fazer as pesquisas, principalmente aqui quando fui atuar no backoffice, eu usei muito porque ela leu rapidamente vários eh vários repositórios diferentes. Ela nos ajuda muito com a pesquisa também, mas eh principalmente depois do momento de pesquisar nessa nesse refine de arquitetura, né? é algo que a gente precisa gastar mais tempo nesse refinamento de arquitetura, eh, e depois no próprio refinamento do conteúdo que a gente vai passar, porque isso ajuda também para que as a execução fique mais rápida, então a gente gastar mais tempo com refinamento, tanto refinamento de arquitetura quanto refinamento das tarefas ou da do plano de ação, seja o método que a gente considere, mas a gente refinar mais essas duas coisas.

  
  

### **01:02:52**

  

**Henrique Luiz Sousa:** Boa. Eu eu concordo. Acho que é bem importante. E às vezes a gente até antes de chegar na Iá, a gente puxar esse esse refinamento e e validar com o time, né? Qual é a arquitetura? Que que nós estamos pensando aqui, né?

**Gustavo Akira Uekita:** Oh Melhor

**Henrique Luiz Sousa:** Que eh vai ser assíncrono, vai ser, sei lá, né? como que a gente vai tratar,

**Gustavo Akira Uekita:** caminho.

**Henrique Luiz Sousa:** como que a gente processa, isso deveria estar em trust, deveria estar em documents, como que, né, eh, esses alinhamentos iniciais e a gente começar juntos a a desenhar a solução antes eh antes da gente ir pro cloud efetivamente, né? Claro que ele pode ser um insumo de pesquisa, né?

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Não, eu encorajo a a sempre utilizá-lo,

**Luiz Morais:** Так.

**Henrique Luiz Sousa:** mas é um ponto assim da gente desenhar arquitetura e o cloud vai trabalhar com a arquitetura que a gente planejou e vai validar e pode até encontrar gaps ali, né?

**Gustavo Akira Uekita:** Sim, é como o Thiago Thiago colocou, né? Iniciar um agente com o papel de STF seria interessante nesse caso, né?

  
  

### **01:03:57**

  

**Gustavo Akira Uekita:** Por causa que ele faria alguns guard rails em relação a integrações, etc.

**Luiz Morais:** Bom, e a forma que o Henrique colocou é muito importante porque Vitor é o viés da Iá, né? Você pensa um pouquinho antes de começar a falar com a IA,

**Gustavo Akira Uekita:** Sì,

**Luiz Morais:** você evita que você mesmo pegue o viés da Iá, você comece a Iá vai te direcionando aí. Então é importante

**Gustavo Akira Uekita:** perfeito. Eh, bora lá,

**Luiz Morais:** esse acho que vale acho que vale a gente comentar esse que tu puxou aí,

**Gustavo Akira Uekita:** comxas.

**Luiz Morais:** Akira do o Thiago trouxe e e aí até aquele terceiro iniciar um agente com papel de STF com contexto trust eh para nos caiu.

**Gustavo Akira Uekita:** E aí, Henrique?

**Thiago Lobo Da Silva:** Ele precisa sair.

**Luiz Morais:** Estamos no BP da Ah,

**Thiago Lobo Da Silva:** Precisa

**Gustavo Akira Uekita:** É, precisa sair. Beleza, então. Então,

**Luiz Morais:** ele colocou a boa,

**Gustavo Akira Uekita:** faz parte. Depois a gente conversa com ele sobre

**Luiz Morais:** boa, boa.

**Thiago Lobo Da Silva:** sair.

**Gustavo Akira Uekita:** isso.

  
  

### **01:04:50**

  

**Luiz Morais:** Que ele tinha comentado também sobre aquela base de conhecimento.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** E aí acho que vale até a gente conectar com a ideia que ele trouxe as três ideias.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** a gente pode,

**Luiz Morais:** Beleza,

**Gustavo Akira Uekita:** a gente conversa sobre isso posteriormente,

**Luiz Morais:** bora.

**Gustavo Akira Uekita:** né? Eh, comunicação assíncrona tem indo bem.

**Thiago Lobo Da Silva:** Acho que apesar de fui eu que travei ou foi o Ah,

**Luiz Morais:** Não voltou agora. Todo mundo parou assim para escutar.

**Thiago Lobo Da Silva:** é,

**Gustavo Akira Uekita:** Todo mundo parou.

**Thiago Lobo Da Silva:** acho que minha internet tá meio tá meio parada mesmo. Eu coloquei esse,

**Luiz Morais:** Ай.

**Thiago Lobo Da Silva:** acho que a gente tem feito trades legais e tal.

**Gustavo Akira Uekita:** Assim,

**Thiago Lobo Da Silva:** Acho que apesar de a dele ser um pouco mais prolongada, às vezes sendo bem, acho que continuar, né, e reforçar

**Gustavo Akira Uekita:** eu tô achando que o time tá muito bem em comunicação assíncrono desde que a gente começou. Eh, principalmente o o Luiz tá tendo bastante trad, o Thiago também tá colaborando, a gente tá indo até que bem, a gente pode usar mais, né, minha opinião, mas não é não tá ruim não, pessoal.

  
  

### **01:05:48**

  

**Luiz Morais:** E eu eu acho que tá indo bem. Eu acho que tá cada vez mais construtiva a estreia de comunicação assín.

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** Eu acho que a única coisa que a gente precisa fazer sobre isso é fazer mais isso, né? Eh, você falou aí que eu eu realmente tô mais participativo compartilhar com vocês. Eu fiz um curso de comunicação ativa, assertiva, eh, oral escrita também. E uma das coisas que eu aprendi foi ficar mais presente. Eu focava muito nas minhas tarefas e só aqui aulá eu via as trades, quando eu olhava já tinha vencido, né? Então é muito importante a gente ficar mais presente nessas tres, porque a gente já vê assim que cair a gente já participar é mais construtivo.

**Gustavo Akira Uekita:** Acho válido eh fazer validação da interface em Calking que estamos com rendas seria que é que é reunião de revisão, né? Sempre revisar, eh, fazer a review,

**Erika Miwa Takahama:** Isso é essa mesmo.

**Gustavo Akira Uekita:** né? Boa. Mas bom ponto, eu achei bem legal adotando mais práticas de first. Eh,

**Luiz Morais:** Essa essa daí foi o que eu coloquei. Eu acho que o time já tá bem, pelo que eu percebo, o time tá na frente de muitos squads.

  
  

### **01:07:04**

  

**Luiz Morais:** Eh, o que eu acho que a gente poderia ter mais eh, momentos pra gente discutir como adotar e mais práticas de first, como essas próprias ideias que a gente teve aí pra gente tirar do papel ideia de de agente com guard reios, MCP com base de conhecimento, a gente achar alguma forma, algum milagre que a gente gastar nisso daí,

**Gustavo Akira Uekita:** Achar o milagre é

**Luiz Morais:** porque nosso B tá muito cheio.

**Gustavo Akira Uekita:** ótimo.

**Luiz Morais:** Nosso B tá muito cheio, mas eu acho que faz sentido nem que seja alguma coisa rápida assim,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** popular.

**Gustavo Akira Uekita:** eu acho interessante a gente ter uma agenda, mesmo que fosse bissemanal ou mensal de a gente, como a gente tá fazendo os nossos ritos,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** né? Eh, principalmente em relação com tantas mudanças que a gente tá tendo hoje em dia, né? em relação com a forma de trabalhar e com as mudanças que os outros times também vão impactar em nós, né? Tanto que a gente falou, né, Lemon Pai, vai ter outras questões também que podem entrar, né? A gente tá em um momento muito de eh de ruptura. Então, eu acho, eu acho interessante a ideia de a gente ter uma agendas focadas nisso.

**Luiz Morais:** Oh.

**Gustavo Akira Uekita:** Eh, eu vou colocar aqui ter agendas sobre rituais e práticas. AI post frequência a definir. Eh, beleza, pessoal. Mais algum ponto que eu acho que eu estouramos o tempo?

**Luiz Morais:** Já foi.

**Gustavo Akira Uekita:** E é, estouramos um tempo bastante aqui. É isso, pessoal. Eh,

**Luiz Morais:** He.

**Gustavo Akira Uekita:** eu vou anotar os últimos pontos aqui de dos das actions, que é basicamente a iniciar um agente test e colocar os pontos do MCP do Figma, do MCP do Figma e das cerimônias. Beleza?

**Thiago Lobo Da Silva:** Beleza,

**Gustavo Akira Uekita:** Valeu, pessoal.

**Erika Miwa Takahama:** Gente, tá tchau.

**Thiago Lobo Da Silva:** valeu,

**Gustavo Akira Uekita:** Bom dia e um bom trabalho.

**Thiago Lobo Da Silva:** valeu.

**Luiz Morais:** Valeu pessoal, até mais.

  
  

### **A transcrição foi encerrada após 01:09:44**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr