# **ð Observações**  

 ago. 10, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MTBUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?usp=drive_web&tab=t.edh4mvpmpf2h) 

  
  

### **Resumo**

A equipe analisou incidentes críticos, migrações de interfaces e estratégias de infraestrutura visando estabilidade e eficiência operacional.  
  
**Incidentes e migração frontend**  
Falhas em componentes externos exigiram a decisão de abrir suporte técnico imediato. Migração para novos componentes de interface avança com revisão de solicitações.  
  
**Resiliência de sistemas internos**  
Padrão de caixa de saída apresentou custo desproporcional frente aos incidentes do Kafka. Implementação de endpoints de republicação provê estabilidade operacional.  
  
**Infraestrutura e custos operacionais**  
Manutenção da configuração atual do GitHub Actions preservou a simplicidade operacional. Monitoramento antigo passa por limpeza enquanto a equipe prepara futuras migrações de banco de dados.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Realizar refinamento: Realizar a reunião de refinamento agendada e abrir as tarefas necessárias para a semana.
  - \[Luiz Morais\] Verificar acesso: Validar o acesso ao projeto de benefícios no Flagsmith antes de prosseguir com lançamentos.
  - \[Luiz Morais\] Validar flags: Investigar as opções de flags no repositório de benefícios para garantir a reversibilidade de componentes.
  - \[Gustavo Akira Uekita\] Enviar spike: Compartilhar o documento de tradeoffs de custos com os membros da equipe para análise.
  - \[Luiz Morais\] Monitorar volume: Implementar monitoramento para identificar o volume de eventos que exigem republicação manual.
  - \[O grupo\] Realizar testes: Executar os testes do novo fluxo no ambiente de staging antes da implementação final em produção.

  
  

### **Detalhes**

  - **Incidente no Serasa e instabilidade nos componentes**: O grupo iniciou a reunião discutindo incidentes no Serasa, que afetaram os componentes de cópia de documento digital e correspondência de face (face match) ([00:02:10](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.x6rgxy203fx4)). Houve altas taxas de tempo esgotado (timeout), com 83% de erro em face match e 53% em cópia de documento digital nos últimos 30 minutos, impactando especificamente o serviço de benefícios ([00:03:36](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.5cfx6lz18lcz)). Foi notado que, apesar de uma manutenção emergencial realizada na infraestrutura do Serasa durante a madrugada, o problema persistiu ([00:02:10](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.x6rgxy203fx4)). Ficou decidido que a equipe de componentes abriria um chamado de suporte, visto que o problema não era uma indisponibilidade total, mas ainda apresentava falhas expressivas ([00:03:36](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.5cfx6lz18lcz)).
  - **Planejamento da reunião de refinamento**: Thiago Lobo da Silva agendou a reunião de refinamento para o dia, revisando os detalhes necessários para garantir que as tarefas pudessem começar sem impedimentos após a conclusão do refinamento. Gustavo Akira Uekita também planejou participar desta sessão, mencionando a possibilidade de marcar outra agenda caso necessário, mas o consenso foi de que uma hora seria suficiente para o refinamento ([00:05:06](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.3irej0fgs350)).
  - **Migração do micro frontend legado para novos widgets**: Luiz Morais compartilhou o progresso da migração do micro frontend legado para o novo widget de documentoscopia para a interface gráfica. A equipe discutiu a necessidade de trocar as bibliotecas para permitir que as aplicações legadas consumam o novo widget, garantindo que possam utilizar as jornadas e as novas telas, como a de sucesso, sem depender da arquitetura nova geral. Luiz Morais abriu solicitações de \*pull request\* e verificou outros repositórios, confirmando que, ao realizar essa substituição, seria possível descontinuar o micro frontend legado ([00:06:03](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.23xxo5xze76m)).
  - **Estratégia de rollback e sinalizadores de funcionalidade**: Henrique Luiz Sousa questionou a possibilidade de utilizar sinalizadores de funcionalidade (\*feature flags\*) para garantir a capacidade de reverter rapidamente para os componentes antigos em caso de falha na nova implementação. Luiz Morais esclareceu que, embora fosse possível utilizar uma sinalização manual, a equipe precisaria verificar o funcionamento no repositório de benefícios ([00:08:32](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.sbr6upl9i6p0)). Caso a implementação de sinalizadores fosse complexa, a estratégia alternativa seria manter uma solicitação de \*pull request\* de reversão pronta, embora isso pudesse levar cerca de 30 a 40 minutos para ser executado ([00:09:24](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.jknulv1deixf)). A equipe também considerou a necessidade de solicitar acesso ao projeto de benefícios no Flagsmith para gerenciar esses sinalizadores ([00:10:27](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.7hk8c0k7ac9t)).
  - **Planejamento de implantação e janelas críticas**: A equipe enfatizou a importância de realizar testes exaustivos no ambiente de \*staging\* para garantir a estabilidade do fluxo em produção, especialmente porque os leads de benefícios não possuem mecanismo de recuperação em caso de falha ([00:10:27](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.7hk8c0k7ac9t)). Gustavo Akira Uekita ressaltou que o horário de maior volume de tráfego para documentoscopia e biometria ocorre entre 11h e 15h, com pico entre 13h e 14h, recomendando que as implantações sejam evitadas nesses horários críticos para minimizar o impacto na originação de leads ([00:11:22](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.4oohyeq9m1w5)).
  - **Atualizações de status e verificação de biometria**: Luiz Morais informou que, além de ter fornecido apoio na triagem desde o sábado, realizou revisões nas solicitações de \*pull request\* e está adiantando a revisão da configuração do ambiente do aplicativo. Foi discutido que alguns casos de insucesso na biometria podem ser devidos a falhas do usuário ao clicar ou ao recebimento do link, sendo que a biometria em si continua operante ([00:12:31](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.k3y1609jjwhw)).
  - **Post-mortem do incidente de eventos Kafka**: Gustavo Akira Uekita corrigiu um erro de caminho de classe (\*class path\*) que causou uma interrupção na publicação de eventos do Kafka na sexta-feira passada, entre 16h30 e 18h. Para evitar a perda de eventos em falhas de publicação (formato \*fire and forget\*), foram implementados \*endpoints\* de republicação de eventos internos, permitindo que a equipe recupere eventos que não foram publicados devido a erros de ingestão ([00:13:47](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.u0pm4jjv689p)).
  - **Avaliação do padrão Outbox vs. endpoints**: Foi debatido se a equipe deveria adotar um padrão de caixa de saída (\*outbox pattern\*) para maior resiliência na publicação de eventos ([00:15:23](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.ppa5qghlcrzk)). Concluiu-se que, devido ao volume reduzido de incidentes com o Kafka (apenas dois em dois anos), o custo de implementação e manutenção do padrão \*outbox\* seria injustificável no momento ([00:16:34](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.m6z0l75ziwux)). A solução atual de \*endpoints\* de republicação foi considerada a melhor relação custo-benefício, mantendo o monitoramento para reavaliar a necessidade futura caso o volume de erros aumente ([00:17:32](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.ubt7yocceqrr)).
  - **Gestão de custos, cache e infraestrutura**: Luiz Morais e Gustavo Akira Uekita discutiram a necessidade de revisar decisões antigas de arquitetura, focando em FinOps e no alto consumo de \*cache\* ([00:19:42](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.pgktxtiuwen7)) ([00:23:45](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.5va67up25f5e)). Luiz Morais analisou a viabilidade de trocar o GitHub Actions por um \*runner\* auto-hospedado para reduzir custos, mas concluiu que a economia seria irrisória e aumentaria a complexidade operacional, o risco de incidentes e a fragilidade do processo de implantação ([00:20:47](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.qgo6vh8e884d)). A equipe concordou em manter a configuração atual, considerando-a eficiente para o volume de trabalho ([00:22:40](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.yzodghme01ba)).
  - **Planejamento para migração de banco de dados**: Gustavo Akira Uekita destacou que a área de FinOps será crucial no próximo trimestre para a migração do banco de dados. Esta migração exigirá uma revisão profunda da arquitetura, incluindo consistência de dados, estratégias de pesquisa e planos de consulta, sendo reconhecida pela equipe como um desafio técnico significativo ([00:23:45](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.5va67up25f5e)).
  - **Experiência e lições aprendidas**: O grupo compartilhou experiências pessoais sobre a evolução na carreira técnica, discutindo casos passados de sobrecarga de servidores (como um ataque de negação de serviço involuntário) e a importância de considerar limites de infraestrutura e cálculos de capacidade, habilidades que os desenvolvedores aprimoram conforme avançam na carreira ([00:25:41](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.wk60qx63gttv)).
  - **Limpeza de monitoramento e instabilidade na migração do Hermes**: Gustavo Akira Uekita mencionou que está em processo de remoção de monitores antigos e obsoletos no Datadog, apesar de algumas ferramentas ainda estarem em uso. Além disso, foi alertado que o serviço de biometria via link poderá apresentar instabilidade nos próximos meses devido à migração do sistema Hermes, uma descontinuação de serviço antigo que exigirá paciência da equipe ([00:27:36](https://docs.google.com/document/d/1Ah96qgkonBqyZUuYFZgqlw0WwzWxZTZ5wwHfC1Cq6ag/edit?ouid=108913238464406425154#heading=h.r8z20q7y6ugw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=EgRNeMe0d4FCT735sLKmDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:21**

  

**Gustavo Akira Uekita:** Fala, tchau.

**Thiago Lobo da Silva:** Opa, beleza.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo da Silva:** Escuta bem aí?

**Gustavo Akira Uekita:** Uma um belo começo de segunda-feira, né,

**Thiago Lobo da Silva:** Bísimo.

**Gustavo Akira Uekita:** cara?

**Thiago Lobo da Silva:** Você me escuta bem aí,

**Gustavo Akira Uekita:** Aham. Tranquilo. As únicas coisas que me incomodam agora é o Serasa.

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** Estamos coincidente já.

**Thiago Lobo da Silva:** Só bem.

**Gustavo Akira Uekita:** né? Não deu nem não deu nem um meio-dia de segunda-feira já temos incidentes gente. Olha que legal. Ej.

**Guilherme Malinski:** E aí, galera? Bom dia,

**Gustavo Akira Uekita:** Fala aqui.

**Guilherme Malinski:** B.

**Gustavo Akira Uekita:** Beleza. Pensando que o Será tá com problema.

**Guilherme Malinski:** Ah, é.

**Gustavo Akira Uekita:** Aham. Tá muito tranquilo. É um bom dia de segunda-feira. Começamos bem. Bom dia,

  
  

### **00:02:10**

  

**Guilherme Malinski:** É f\*\*\*. Yeah.

**Gustavo Akira Uekita:** gente.

**Henrique Luiz Sousa:** E aí, bom dia.

**Gustavo Akira Uekita:** Bom dia.

**Henrique Luiz Sousa:** Tô ao vivo. Começamos bem. Que que foi?

**Gustavo Akira Uekita:** É, você sabe, né? Começamos bem. Quer dizer que Será tá tá tendo problema.

**Henrique Luiz Sousa:** Bom dia do Ser aí.

**Gustavo Akira Uekita:** É, bom dia, Serasa. N é, não é bom dia, São Paulo, mas é bom dia, Serasa. Eh, estamos com altas taxas de timeout em automatic doc, ou seja, documento copia digital e em faceem match.

**Henrique Luiz Sousa:** Aquele mesmo problema de cesta.

**Gustavo Akira Uekita:** É aquele mesmo problema hoje. E ainda tem um agravante.

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** Hoje de madrugada teve uma manutenção do Serasa para fazer melhorias em seu em sua infraestrutura para não acontecer isso.

**Henrique Luiz Sousa:** É, parece que falharam miseravelmente aí no no objetivo.

**Gustavo Akira Uekita:** Aí eu tô aí eu t falei assistir bom dia, pessoal. incidente no Ser para components. Components devu a gente mandou e-mail ou não por causa que já tá na página de status deles já que eles estão investigando já.

  
  

### **00:03:36**

  

**Henrique Luiz Sousa:** Uhum. Eu acho que mandar o mandar e abrir o BOP acho que é importante,

**Gustavo Akira Uekita:** Já sei. Uhum.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Eh, não é uma não é uma, como se fala, não é uma indisponibilidade geral, né? Ainda tem um ou outra request passando,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mas eh por exemplo,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** nos últimos 30 minutos a gente teve 83% de erros em faceem e 53% em documentoscopia digital. É um número expressivo para falar o mínimo. Pior, pior que automatique doc é a gente quebra as pernas de benefício.

**Luiz Morais:** Bom dia,

**Gustavo Akira Uekita:** Opa,

**Henrique Luiz Sousa:** Bom dia,

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** met. Na verdade, os dois só afetam benefícios praticamente.

**Henrique Luiz Sousa:** Yeah.

**Gustavo Akira Uekita:** Na verdade, é só benefícios. Faz assim, deixa para compor. Abriu BP ou a gente abre?

**Henrique Luiz Sousa:** Então pode deixar para componentes.

**Gustavo Akira Uekita:** Beleza. Senão eu já abri já.

  
  

### **00:05:06**

  

**Gustavo Akira Uekita:** Beleza, pessoal. Bora pra daily compartilhar a tela aqui. Beleza, pessoal.

**Luiz Morais:** О.

**Gustavo Akira Uekita:** Começando da direita paraa esquerda.

**Thiago Lobo da Silva:** Boa. Eh, marquei a reunião para hoje, né, do nosso refinamento. Eh, tô só revisando as últimas coisas aqui também para ter todo o contexto da nossa discussão, mas é, acabando o refinamento, dando tudo certo, eu já abri as tarefas e começo a tocar aí para essa semana sem impedimentos. Bora eh finalmente para sair com as

**Gustavo Akira Uekita:** Pô, eu acho que eu vou marcar o refinamento junto com vocês.

**Thiago Lobo da Silva:** tesques,

**Henrique Luiz Sousa:** Ah.

**Gustavo Akira Uekita:** Vamos ver se dá para separar um tempinho, senão eu marco outra agenda para fazer esse refine do da partite da linha T.

**Thiago Lobo da Silva:** não. Beleza. Nem uma hora, então provavelmente vai dar tempo. Sim.

**Gustavo Akira Uekita:** M.

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** Vai também rapidinho, não tem muita muita controvérsia não.

**Thiago Lobo da Silva:** Что?

**Luiz Morais:** Boa. Eu abri o PR para parcel

  
  

### **00:06:03**

  

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** อ

**Luiz Morais:** do do MFE legado pro novo do customer jour Widget de documentoscopia para GUI que não tava na última aqui. Eh, nós discutimos a questão de benefícios usarem o SDK da certa e aí se a gente não fizer essa migração deles logo, inviabilizaria. Então, eu já fiz uma um scer nos repositórios, encontrei esse repositório que eles utilizam, já abri uma trades stay e também pedindo para se eles eh tiverem outros repositórios que eles utilizem. Mas pela pesquisa que eu fiz aqui, eu não encontrei. Vamos ver. Isso daí é mais fácil do que resolver meter a via link, que é basicamente trocar as libs. Então ele trocando aí já resolve, inclusive já migra a questão de documentos app. Depois a gente procura se tem mais alguém usando e se não tiver já mata esse MF legado. Eh, vou aguardar isso acontecer. se acontecer já provocar a mesma solução para documentoscopia e também documentoscopia vai ter vai ser necessário criar mais um artefato lá no costume de olho no web para poder receber a via link. E aí vamos dessa forma aí, só mandando PRs aí porque eu acho que fecha mais rápido.

**Guilherme Malinski:** Eh, aí eh, sobre esse tema, a gente já tá fazendo aerce para eles poderem utilizar as telas,

  
  

### **00:07:45**

  

**Luiz Morais:** Já tá.

**Guilherme Malinski:** então,

**Luiz Morais:** do BR lá é um arquivo só, uma coisa pequena, viu?

**Guilherme Malinski:** poder usar as jornadas que estão lá no no edits.

**Luiz Morais:** Ele vai até umas é uma jornada não, eh, usa só o novo widget. Eles ainda na aplicação legada deles, eh, vou tentar fechar aqui, senão a gente vai pro pós dele, mas ainda na aplicação legada deles, eles consomem nosso, a liber legado. Então, eu mandei um PR para que eles consuma a lib novo widget. Então eles vão não vão estar na jornada nova, mas eles vão estar consumindo o novo widget.

**Gustavo Akira Uekita:** é a nossa nova jornada, tá? Então é, vamos falar

**Luiz Morais:** É a nossa nova jornada,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** assim,

**Luiz Morais:** só não é a jornada da arquitetura nova geral.

**Guilherme Malinski:** Não, mas as telas são as novas.

**Gustavo Akira Uekita:** isso, isso.

**Guilherme Malinski:** Beleza.

**Luiz Morais:** As telas,

**Guilherme Malinski:** É isso.

**Luiz Morais:** as novas,

**Guilherme Malinski:** Tá bom.

**Luiz Morais:** as novas telas,

**Guilherme Malinski:** Beleza.

**Gustavo Akira Uekita:** Так.

**Guilherme Malinski:** Não entendido. Tá bom.

  
  

### **00:08:32**

  

**Luiz Morais:** viu?

**Guilherme Malinski:** Beleza. Aí assim eles conseguem se beneficiar da jornada da certa que a gente só tá fazendo em widits lá.

**Luiz Morais:** Isso. Tudo que tiver no novo eles conseguem se beneficiar.

**Guilherme Malinski:** Entendi.

**Luiz Morais:** Inclusive as telas novas que a gente tá criando lá como tela de sucesso.

**Guilherme Malinski:** Tá. Entendi.

**Henrique Luiz Sousa:** Levantei. É,

**Luiz Morais:** Olha,

**Henrique Luiz Sousa:** é possível a gente ter um flag lá. Liga e desliga ou não?

**Luiz Morais:** possível Yeah. Só que o vai ficar forma porque nós temos colocado uma feature flag manual que o pessoal do da arquitetura lá do de orquestação não tinha decidido isso, mas estavam para definir. Eu vou verificar até a próxima vez eu trago esse retorno. Mas possível é, cara, a gente dá um jeito.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Pode colocar o do temporário,

**Gustavo Akira Uekita:** Na na verdade eu acho que o Henrique tá falando da parte de benefícios mesmo,

**Henrique Luiz Sousa:** Ah,

**Luiz Morais:** então algo no back.

**Gustavo Akira Uekita:** tipo no repositório de benefício,

**Henrique Luiz Sousa:** exatamente.

**Gustavo Akira Uekita:** não no widget.

  
  

### **00:09:24**

  

**Henrique Luiz Sousa:** É, é.

**Gustavo Akira Uekita:** No widget a gente

**Henrique Luiz Sousa:** Eu quero, eu gostaria que benefícios,

**Gustavo Akira Uekita:** controla.

**Henrique Luiz Sousa:** se é nessa PR aí a gente tá mudando pro componente novo, se der qualquer problema,

**Luiz Morais:** Hum.

**Henrique Luiz Sousa:** poder voltar rapidamente pro velho. Esse é o

**Luiz Morais:** Entendi. Essa parte eu vou verificar porque teria que ver como o repositório deles funcionam,

**Henrique Luiz Sousa:** ponto.

**Luiz Morais:** mas eu também posso deixar, caso seja trabalhoso, complexo, eu posso deixar já um PR de revert direto no PR não ter que fazer eh rback da versão, pode ter criado novas versões depois que a gente identificar.

**Henrique Luiz Sousa:** Tá bom. Tá bom. É, não é eh eh é um caminho, mas ainda assim a gente vai ter, sei lá, 30, 40 minutos de atraso para para desativar, né? Mas se não tiver outro caminho,

**Luiz Morais:** É.

**Henrique Luiz Sousa:** outras outra possibilidade, beleza, a gente segue esse esse caminho

**Gustavo Akira Uekita:** Pelo que eu me lembro, tem sim o Flexmif lá na parte de do Lead Formity de benefícios benefício

**Henrique Luiz Sousa:** aí.

**Gustavo Akira Uekita:** lead form, né, que é, se eu não me engano, o nome do repositório,

  
  

### **00:10:27**

  

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mas como faz muito tempo que eu não mexo, vamos ver se eles não retiraram.

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** em algum momento

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** talvez você vai precisar pedir acesso ao projeto de benefícios lá no Flagsmith.

**Gustavo Akira Uekita:** também.

**Luiz Morais:** Já vou verificar aqui. A gente já segue antes de fazer qualquer lançamento para produção de surg com essa

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** questão da resolda.

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** Boa.

**Henrique Luiz Sousa:** É bom a gente testar bastante também em staging esse fluxo aí.

**Gustavo Akira Uekita:** Como é um falou que sou muito crítico das,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** principalmente para trust, né,

**Henrique Luiz Sousa:** é.

**Gustavo Akira Uekita:** pra gente que é o nosso principal consumidor. Então é ele é importante, ele tá seguro de em

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** produção

**Henrique Luiz Sousa:** a gente tem que tomar cuidado que os leads de benefícios não tem recuperação.

**Gustavo Akira Uekita:** também.

**Henrique Luiz Sousa:** Então, quebrou, deu problema. Uma hora fora, é uma hora perdida ali de leads, né?

**Gustavo Akira Uekita:** Que originação é uma hora sem originação se

  
  

### **00:11:22**

  

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Verdade.

**Henrique Luiz Sousa:** É um impacto bem

**Luiz Morais:** Vai sentindo até o rollout parcial gradual,

**Gustavo Akira Uekita:** acontecer

**Luiz Morais:** né,

**Henrique Luiz Sousa:** grande.

**Luiz Morais:** de mandar um percentual e observando, porque se a gente coloca aí não dá problema e à noite começa a vir um fluxo

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** eh o fluxo maior de benefícios é a partir das 1 às tr das 11 às 3 at mais ou

**Luiz Morais:** diferente.

**Gustavo Akira Uekita:** menos com pico entre uma e três, uma duas. Aí esse é o maior pico que a gente tem em documentoscopia, em biometria, mais ou menos. Então,

**Luiz Morais:** Oi,

**Gustavo Akira Uekita:** é importante a gente ter que tomar cuidado em relação a essas horários pra gente não subir em horário muito crítico para causar um impacto muito grande. Tá

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** bom?

**Luiz Morais:** Outro ponto também importante. Além disso, eu dei um apoio na tradim desde sábado. O pessoal continuou hoje preocupado porque o li de a biometria não

**Gustavo Akira Uekita:** Угу.

**Luiz Morais:** fecha, mas é porque a pessoa não tá clicando e aí ou a pessoa tá querendo desistir ou então não tá chegando o link lá.

  
  

### **00:12:31**

  

**Luiz Morais:** Eu até coloquei mais evidências para eles sugerir, eles verificarem se o link tá chegando, mas tá tudo normal com a biometria. Eh, eu anotei aqui, mas faz tanto tempo, não lembro. Acho que eu revisei a outra, acho que teve uma outra inversão do Spike do app também. Foi aqui perguntar.

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** Vamos

**Gustavo Akira Uekita:** Foi, foi,

**Luiz Morais:** ver.

**Gustavo Akira Uekita:** foi sexta-feira à tarde que a gente confirmou a última versão.

**Luiz Morais:** Boa. Também desde a última daily eu eh mandei mais PRs para Prod. Agora só falta um de trust, três de custom web, mas já estão todos revisados também. Já revisei os comentários de P, apliquei os ajustes, agora não tem nada na nossa parte impedir, nós somos esperando o delay aí do da revisão. É tanto que eu já entrei em outra demanda aqui, estou revisando a configuração de ambiente do app já para se adiantar. E aí depois que terminar isso, vou procurar outra demanda aqui. A minha parte era só isso. sem impedimento.

**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu movi para Dôia a parte das biometrias sendo finaliz do corrigir o classe PEF para evento lib.

  
  

### **00:13:47**

  

**Gustavo Akira Uekita:** Semana passada, na sexta-feira, a gente teve um incidente onde das 4:30 5 até umas 6 horas mais ou menos, a gente teve todos os eventos cáficas de um podendo publicados por causa de um erro de classe PEF, aonde uma tradu eh tendo isso em vista, eu fiz uma correção dentro da nossa Code base para isso não acontecer mais, corrigindo trad meio que shared, né, do JVM, impedindo assim os o estado inválido. Eu também coloquei para don o pod infinito na único, né? Agora todas as biometrias que estiverem com status finalizados, elas terão um status final em TFT, não mais como pending error. Outra coisa, deixa eu ver aqui mais filtros rápidos recentementeizados. Eu tô implementando points de republish, de eventos internos, tá? Basicamente é para republicar republicar eventos. CFCA quando tiver algum problema, porque o nosso atual formato é fire and forget, ou seja, se tiver algum erro em relação à publicação do evento, a gente não simplesmente vai dar o erro e a gente não publicou o evento, mas a gente mudou o status dele dentro de trech, ou seja, eh, por exemplo, uma ingestão acabou, mas como deu erro na publicação do evento, o evento não foi publicado.

  
  

### **00:15:23**

  

**Gustavo Akira Uekita:** Para isso, eu fiz esses end points, que é um custo bem pequeno de ser implementados e também é rápido. Então, basicamente eles, esses end points vão ser responsáveis pra gente conseguir publicar esses eventos caso tenha algum erro. Ã, por ser algo atômico, né? por exemplo, a gente não fazer o a parte de publicação ser relacionada com a parte de salvar, salvar o novo resultado. Primeiro por causa de custos, né? Eu eu tenho um spike pronto para isso de tradeoffs. Eh, depois eu mando para vocês para dar uma olhada um pouco mais melhor, mas é mais por causa de custos com fornecedor, né? Já que a gente já fez a requisição, o fornecedor deu certo, etc. Não vale a pena a gente simplesmente recusar recusar tudo por causa que a publicação do evento cáfica deu errado. OK.

**Luiz Morais:** Eh, a gente poderia depois não estudar essas vale criar algum pattern depender do

**Gustavo Akira Uekita:** Ã

**Luiz Morais:** volume,

**Gustavo Akira Uekita:** Ah, não. Sim.

**Luiz Morais:** isso faz sentido criar algum pat como inbox out pattern que fica mais

**Gustavo Akira Uekita:** o o Sim. Ah, na verdade é isso.

  
  

### **00:16:34**

  

**Gustavo Akira Uekita:** Esse é o ponto que eu ia falar agora.

**Luiz Morais:** resiliente,

**Gustavo Akira Uekita:** Eh, eu criei um spike paraa gente verificar qual se a gente vai pegar um outbox pattern ou etc. Já tá aqui o

**Luiz Morais:** já que tem essa motiva ação.

**Gustavo Akira Uekita:** spike.

**Luiz Morais:** Acho que vale a gente criar algo arquitetural mais canônicamente o

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** custo fizer sentido,

**Gustavo Akira Uekita:** eu e eu acho que o custo eh,

**Luiz Morais:** né, pelo volume aí.

**Gustavo Akira Uekita:** como é muito pequeno, às vezes que a gente tem problemas com cáfico, né? a gente teve dois incidentes em dois anos praticamente. Então é um custo eh como se fala,

**Luiz Morais:** Então,

**Gustavo Akira Uekita:** não é algo recorrente. Então eu acredito que seja um custo muito alto por enquanto pra gente

**Luiz Morais:** muito alto, né?

**Gustavo Akira Uekita:** considerar

**Luiz Morais:** É porque tem um custo de desenvolvimento, tem desenvolver alguns componentes, tem um custo de infra,

**Gustavo Akira Uekita:** o de infraestrutura,

**Luiz Morais:** a gente vai ter que persistir isso em alguma base, pode ser normalmente banco.

**Gustavo Akira Uekita:** mongo, pode ser reds, pode ser qualquer coisa.

  
  

### **00:17:32**

  

**Luiz Morais:** E aí aumenta custo financeiro, custo desenvolvimento, custo de manutenção. Então é uma resiliência que ela fica muito melhor, mas tem que justificar se o volume for pequeno, então acho que a solução que você fez acho que já foi. A gente ficar de olho

**Gustavo Akira Uekita:** Sim. Mas há uma questão eh de melhoria futura, que eu coloquei como spike pra gente verificar se vale a pena a gente implementar isso futuramente. em questão de custos, é, É, o melhor custo benefício por enquanto tá implementar um end point por questões de que é rápido, não mexe em infraestrutura, não mexe em não mexe em custos,

**Luiz Morais:** О.

**Gustavo Akira Uekita:** é só uma questão operacional que vai vir a cada 1 ano, 2 anos. Isso é bem raro de acontecer, a não ser que tenha um deploy defeituoso, mas aí também muito é muito quem da nossa qualidade, né?

**Luiz Morais:** Pode criar um monitor também,

**Gustavo Akira Uekita:** Normalmente não

**Luiz Morais:** se não tiver pra gente monitorar esse volume aqui. E aí, se for aumentando, a gente a gente repensa a solução.

**Gustavo Akira Uekita:** se assim é igual os monitor de Create Thrashhold. Eh, é importante ficar de olho nesse pra gente não ter surpresas em relação a truput.

  
  

### **00:18:47**

  

**Gustavo Akira Uekita:** Beleza, pessoal? Algum p dele? Beleza. Eh, esses end points é mais pro time de componentes em si do que pra gente, tá, pessoal? Sendo bem sincero, é mais para pessoal de operações, pra gente conseguir apoiar o pessoal de operações em relação a esses eventos que não chegaram. E é isso.

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** boa.

**Gustavo Akira Uekita:** Henrique.

**Luiz Morais:** Por agora um monitor avisando que aconteceu um end point para resolver. Tá bom, né? Logo pequeno.

**Gustavo Akira Uekita:** É um volume pequeno.

**Luiz Morais:** Melhor do que a o AWS lá subir sem muita

**Gustavo Akira Uekita:** Ah, não. Ah, não. Aí também.

**Luiz Morais:** necessidade.

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Gu.

**Luiz Morais:** Gu.

**Guilherme Malinski:** Valeu, galera. Boa semana.

**Luiz Morais:** Boa, boa, pessoal.

**Gustavo Akira Uekita:** Gu,

**Luiz Morais:** Comentário rápido, ó. a gente tá com muito coisa de cash, né? Então a gente tem que ter cuidado com implementaças eh eh com melhorias que a gente faz um castador,

  
  

### **00:19:42**

  

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** essas coisas de cash, porque senão daqui a pouco vai ficar notável. A gente tem talvez até mais na frente aí se componente não conseguir a gente fazer alguma

**Gustavo Akira Uekita:** revisão.

**Luiz Morais:** refactory em alguns pontos para poder reduzir o consumo de cash, né?

**Gustavo Akira Uekita:** Na verdade,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** uma coisa que a gente tem que fazer periodicamente é a revisão das nossas decisões, né? A gente tem muitas decisões antigas que ainda estão em vigor, mas a gente não fica revisando elas para verificar o nem o custo, nem a nem a como se fala, se é devido ainda.

**Luiz Morais:** Esse devia ser compon Mas eles estão

**Gustavo Akira Uekita:** A gente sabe que não dá, né? Vamos ser sinceros, o o ideal e o e o possível são duas coisas diferentes,

**Luiz Morais:** novos

**Gustavo Akira Uekita:** mas eu concordo. A gente tem que realmente revisar essa parte de cachê porque tá bem caro. É perto das perto do resto dos nossos componentes, né, em si.

**Luiz Morais:** falar em custos, eu revisei também custo com GitHubs e eu comparei projeção. Se a gente usasse o runner, talvez faria sentido a gente propor,

  
  

### **00:20:47**

  

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** só que ficava zer a zero. Porque o Runner ele exige esforço de de pessoas de desenvolvimento. Eh,

**Gustavo Akira Uekita:** Hum.

**Luiz Morais:** o pessoal de SRA vai ficar de olho também, que já é um custo.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** E outra coisa, ele consome infra, né? Então,

**Gustavo Akira Uekita:** Hum.

**Luiz Morais:** a diferença seria pequena. A gente vai trocar algo por custo um pouquinho só menor e que daria mais trabalho, teria mais risco de incidentes,

**Gustavo Akira Uekita:** Custo de implementação também seria

**Luiz Morais:** né? Aumentaria.

**Gustavo Akira Uekita:** grande.

**Luiz Morais:** OK. Vamos, vamos considerar como single point of que seria algo que seria gerenciado por a gente se caísse,

**Gustavo Akira Uekita:** a gente mesmo

**Luiz Morais:** falhasse, eh,

**Gustavo Akira Uekita:** fazer.

**Luiz Morais:** derrubava o deploy, mas a gente mesmo cuidava, mas a gente poderia derrubar o deploy com uma facilidade muito maior do que o suporte da WS ou que o suporte do git, né?

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** Então não faz muito sentido não.

**Gustavo Akira Uekita:** mas eh é realmente não é é um custo

**Luiz Morais:** Na verdade não faz sentido esse volume

  
  

### **00:21:47**

  

**Gustavo Akira Uekita:** muito é é uma economia muito pequena para um custo de implementação alto,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** um risco médio e uma e um spof, como você falou, né? Não é, não é um cin point of failor, mas ainda assim é como se fala, é um single point, mas só que ao mesmo tempo.

**Luiz Morais:** É o é o seg porque ous caiu essa semana.

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Git reactions que era essa semana e derrubou a gente.

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** Então o próprio Git Reactions é um segundo ofer,

**Gustavo Akira Uekita:** já é o cinco point

**Luiz Morais:** só que a gente leva essa infra para outra infra que tem que ser cuidada,

**Gustavo Akira Uekita:** também.

**Luiz Morais:** então aumenta a fragilidade dos D5 contra off, né?

**Gustavo Akira Uekita:** É, aumenta a complexidade de manutenção também. a gente vai pegar alguma coisa que é de terceiro, né,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** que é a responsabilidade de terceiro pra gente ser uma responsabilidade nossa. Pensando em domínio, né, pensando em DDT, tecnicamente não é nossa, não é cord do negócio, né? Cor do negócio pra gente tecnicamente é manter essa aplicação de ar.

  
  

### **00:22:40**

  

**Gustavo Akira Uekita:** Deploys em si, eles são importantes, mas não são mandatórios,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** né? Se a gente podia fazer deploy n maneiros. Então é é interessante a ideia, mas só que realmente eu acho que não vale a

**Luiz Morais:** eh, eh, na verdade eu nem eu não eu não,

**Gustavo Akira Uekita:** pena.

**Luiz Morais:** como é que se difenderia como uma ideia pra gente. Não, não, não funciona. Mas uma a gente avaliar se o que a gente tá usando hoje é realmente o melhor. Pelo que avaliei é realmente o melhor. E essa outra solução de migrar pro GW runner self hosted só faria sentido em aplicações pequenas e médias, onde você já tem uma infra que fica parte do tempo ocioso e aí você pode, de repente até compartilhar e você vai ter uma redução de custo bem legal.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Na verdade, você não precisa pagar isso daí, seria algo que não precisaria pagar, você aproveitaria aciosidade da sua própria incra, mas no nosso caso não funciona. Então essa solução tá boa pra

**Gustavo Akira Uekita:** Hum. A além de Mas aí é uma boa provocação.

**Luiz Morais:** gente.

**Gustavo Akira Uekita:** Eu acho que a gente tem muitas coisas decididas já que são é bom a gente revisitar.

  
  

### **00:23:45**

  

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** outras coisas cash,

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** mas essa daí a gente pela análise tá OK do jeito que tá hoje.

**Gustavo Akira Uekita:** Ah, sim. eh pela an eh foi uma boa análise. Eu acho que tá OK por enquanto. E é bom a gente, mas é uma ótima provocação. Acho que a gente deixa muita coisa parada com selo de aprovado por muito

**Luiz Morais:** Tá pouco finops aqui,

**Gustavo Akira Uekita:** tempo.

**Luiz Morais:** galera. Precisa fazer

**Gustavo Akira Uekita:** É exato.

**Luiz Morais:** mais.

**Gustavo Akira Uekita:** Finops é uma coisa importante e vai ser muito importante pro próximo que quarter quando a gente começar a falar sobre a migração do banco.

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** A gente a gente vai ter que fazer muito cálculo para não ficar um preço absurdo para cima.

**Luiz Morais:** É aí que a gente precisa de muita coisa arquitetural, cara.

**Gustavo Akira Uekita:** A gente vai precisar, na verdade, a gente vai precisar revisitar a arquitetura inteira, sendo bem sincero,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** porque a gente vai ter que rever muitas partes de consistência de dados. a gente vai ter que rever partes de propriamente pesquisa, ou seja, a gente vai ver rever parte de querer, quer planes, ó, vai ser uma vai quando a gente fizer migração do banco, vai ser um esforço até que vai ser esforço até que grande,

  
  

### **00:24:57**

  

**Luiz Morais:** é legal de fazer, né? desafiador.

**Gustavo Akira Uekita:** não é legal?

**Luiz Morais:** Consistência, migração para para consistência é algo um desafio grande,

**Gustavo Akira Uekita:** Eu gosto de fazer,

**Luiz Morais:** cara. Aqui talvez não tenha tanto,

**Gustavo Akira Uekita:** eu gosto de fazer.

**Luiz Morais:** talvez não tenha tanto, mas eu já passei uns terrang de consistência e alunos disputando pela mesma vaga lá e tô com a vaga

**Gustavo Akira Uekita:** Nossa,

**Luiz Morais:** negativa.

**Gustavo Akira Uekita:** eu já tive problema com consistência quando eu tava trabalhando

**Luiz Morais:** São 20.000 alunos entrando na mesma hora,

**Gustavo Akira Uekita:** com eh eh

**Luiz Morais:** cara. Barril, bicho. 200 matrículas assim pouco.

**Gustavo Akira Uekita:** eh

**Luiz Morais:** Um ou dois dias 200.000.

**Gustavo Akira Uekita:** eu tive um eu tinha um sistema de gerenciamento de estoque offline, cara. Tinha uma tinha uma empresa de engenharia,

**Luiz Morais:** Tal offline é barril, cara.

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** Só você fazer a sincronização

**Gustavo Akira Uekita:** tinha muito quando o cara, tipo assim, a gente fazia o quê,

**Luiz Morais:** depois.

  
  

### **00:25:41**

  

**Gustavo Akira Uekita:** velho? Ele tava offline, ele podia fazer as modificações de estoque. Aí quando ele ficava online ia sincronizar no backend. Imagina chegar uns 200.000 1000 requisição de

**Luiz Morais:** Se der uma falha aí, estoque negativo toda hora.

**Gustavo Akira Uekita:** 400 lugar diferente. Eu assim, tá bom, vamos servidor falando assim, então cara chegou aqui X, Y, vamos ter que pensar

**Luiz Morais:** Agora,

**Gustavo Akira Uekita:** etc.

**Luiz Morais:** agora eu lembrei a primeira vez que eu derrubei o servidor de uma empresa. Eu mesmo,

**Gustavo Akira Uekita:** Quem

**Luiz Morais:** eu coloquei os aplicativos para consultar.

**Gustavo Akira Uekita:** nunca?

**Luiz Morais:** Na época não tinha muito esse o Firebase e essas soluções de ficar recebendo notificação,

**Gustavo Akira Uekita:** Hã,

**Luiz Morais:** né? como da WS tudo.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** Aí eu coloquei para eles consultarem todos na mesma hora, 10.000 aplicativos fazendo request mesmo segundo. Aí esse vídeo começou a ficar lento,

**Gustavo Akira Uekita:** DDOS automático.

**Luiz Morais:** lento, lento, lento.

**Gustavo Akira Uekita:** Eu desse automático.

  
  

### **00:26:41**

  

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Ó,

**Gustavo Akira Uekita:** não vou mentir,

**Luiz Morais:** para minha defesa,

**Gustavo Akira Uekita:** eu já fiz isso.

**Luiz Morais:** eu era muito novo novo na carreira.

**Gustavo Akira Uekita:** Ah, não. Eu como estagiário já derrubei uns três servidor, cara. Fica tranquilo. A gente pensa no melhor, mas aí a gente esquece que existe a infra. Existe infra. Hum. Quando a gente é Começo da carreira, a gente não lembra que tem limite de infra. Qu a gente não faz cálculo de botec, nada. A gente começa a fazer o cálculo depois que a gente vira pleno, a gente começa a fazer os cálculos,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** você fala que não vai dar certo. Nossa. Eh, mas assim,

**Luiz Morais:** Tem

**Gustavo Akira Uekita:** pessoal, os deploys estão indo muito bem. Eu acho que a gente tá indo muito bem nessas partes. Eu só peço que fiquem mais de olho no Datadog. Às vezes tenho tem uns monitores que a gente tem que apita, que é um monitor antigo, hein?

  
  

### **00:27:36**

  

**Gustavo Akira Uekita:** Eu que fiz, eu que fiz.

**Luiz Morais:** que dar uma chogada aí.

**Gustavo Akira Uekita:** Eu lembro quando eu fiz,

**Luiz Morais:** Eu não não conheço nem esses monitores antigos.

**Gustavo Akira Uekita:** não lembro nem o que que eu tava

**Luiz Morais:** O Thiago também não conhece, né, Thiago?

**Thiago Lobo da Silva:** Não.

**Gustavo Akira Uekita:** pensando.

**Luiz Morais:** Aí fica naquela vibe, cara. Não vale a pena prender esses monitores, deixar a filha matar ele.

**Gustavo Akira Uekita:** Eu eu tô matando, tá gente? Relaxa, uma hora vai ficar tudo tranquilo,

**Luiz Morais:** Pronto.

**Gustavo Akira Uekita:** só até lá vai ficar um pouquinho estranho. Ah, e pessoal, assim, eh, falando em biometria via, etc., fiquem tranquilos. Eu acho que o, como o Hermes tá fazendo algumas migrações, né, estão migrando Hermes, eh, vai ficar um pouco instável durante os próximos meses.

**Luiz Morais:** Será que tá falhando, cara? Isso provável,

**Gustavo Akira Uekita:** Aham. O EM tem vezes que ele tá falhando

**Luiz Morais:** né? que o pessoal tem no log ali,

**Gustavo Akira Uekita:** mesmo.

**Luiz Morais:** eles mandaram mais de 15 envios coms pro cliente e o cliente não reagiu, então provavelmente tá chegando.

  
  

### **00:28:29**

  

**Gustavo Akira Uekita:** Provavelmente não tá chegando. Eh, isso a gente consegue até verificar depois na próprias logs do Hermes, mas eh assim, não fiquem assustados se biometria via link nos próximos meses tiver bem estável, tá? É bem provável que esteja. Eh, e a natural, tá? é a descontinuação de um serviço antigo. A gente não sabe se vale a pena a gente migrar ou se ou se vai ser as equipes. Isso gera, vai gerar um certo desconforto da gente com algumas equipes, provavelmente, por causa que vai começar a dar problema, mas mas é comum, é normal, não. pelas decisões, pelo próprio capacity, pelos próprios custos, é um risco que a gente decidiu tomar, né, como equipe. Então, faz sentido, mas fiquem tranquilos, se der muito problema, é o que esperado. Se não der problema, na verdade, vai ser muito legal, mas assim, é esperado, eh, não tem muito o que fazer. em relação a pró e os próximos e em relação ao Serasa. Eh, como eles fizeram essa manutenção de madrugada, provavelmente hoje vai ser um dia de bastante instabilidade.

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Eles fizeram uma manutenção emergencial de madrugada, da meia-noite às 3 da manhã. Eh, vocês sabem como isso funciona? Todo mundo que fez uma manutenção de madrugada sabe como funciona. A gente acha que tá tudo bem, chega no horário, chega nos horários que realmente tem um volume maior, não tá muito bem não. Mas beleza, pessoal. Beleza.

**Luiz Morais:** Beleza,

**Gustavo Akira Uekita:** Bom almoço, bom trabalho, pessoal, e uma boa semana.

**Luiz Morais:** valeu pessoal.

**Thiago Lobo da Silva:** Valeu, pessoal.

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** Nice.

  
  

### **A transcrição foi encerrada após 00:30:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr