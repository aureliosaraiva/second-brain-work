# **ð Observações**  

 set. 8, 2026

## **\[Trust\] Retrospectiva**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Retrospectiva](https://calendar.google.com/calendar/event?eid=MWtibXNnanBvaGE2ajJyN3JpaGNwazFxcXFfMjAyNjA5MDNUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?usp=drive_web&tab=t.tp6e6hf4m02g) 

  
  

### **Resumo**

Discussão sobre ferramentas de IA e métricas com melhorias de processos e documentação técnica.  
  
**Ferramentas e Mercado**  
Testes recentes com inteligência artificial demonstraram desempenho razoável. Preços do petróleo oscilaram levemente no mercado.  
  
**Processos de Desenvolvimento**  
Equipe debateu a gestão de PRs pendentes. Decisão tomada de criar documento para revisar decisões técnicas passadas.  
  
**Documentação e Alinhamentos**  
Padronização da documentação e automação de testes foram priorizadas. Daily às sextas-feiras será realizada de forma assíncrona.

  
  

### **Decisões**

## **Alinhada**

  - **Criação de documento para revisão de decisões** O time decidiu criar um documento listando decisões antigas para revisá-las nas agendas recorrentes de refinamento.
  - **Inclusão e acompanhamento de KPIs nos épicos** O time definiu que os épicos devem conter OKRs e KPIs claros antes das entregas com revisão posterior.
  - **Adoção inicial de testes end-to-end** O time acordou adotar testes end-to-end focando inicialmente no caminho feliz e avaliando os cenários durante os spikes.
  - **Realização de daily assíncrona às sextas-feiras** O time decidiu mudar a daily de sexta-feira para um formato assíncrono enviando atualizações pelo canal do time.

  
  

### **Próximas etapas**

  - \[O grupo\] Rotacionar Revisão PRs: Estabelecer uma cadência semanal ou rodízio para revisar os pedidos de modificação do bot. Garantir a análise frequente para evitar o acúmulo e melhorar a eficiência do desenvolvimento.
  - \[Gustavo Akira Uekita\] Revisar Decisões Antigas: Criar um documento compilando decisões de projeto anteriores que exigem revisão conceitual. Discutir os pontos listados nas agendas de refinamento do time conforme prioridade.
  - \[Guilherme Malinski\] Definir Métricas Épicos: Incluir a definição de indicadores chave de desempenho e resultados chave no modelo de épicos. Assegurar que esses valores sejam acompanhados e revisados após cada entrega.
  - \[O grupo\] Realizar Spike Testes: Conduzir um estudo técnico para avaliar a viabilidade e os trade-offs de adotar testes de ponta a ponta com a ferramenta Playwright. Definir critérios, padrões e cenários aplicáveis para garantir a cobertura sem impactar negativamente a performance.
  - \[O grupo\] Iniciar Pareamento: Programar sessões de desenvolvimento colaborativo entre os membros da equipe para promover troca de conhecimento e qualidade. Combinar horários semanalmente para realizar as atividades de pareamento.
  - \[O grupo\] Padronizar Documentação: Agendar uma reunião para discutir a padronização e os critérios da documentação técnica e de arquitetura. Definir onde os registros serão armazenados e o que deve conter cada artefato.
  - \[Henrique Luiz Sousa\] Revisar documentação: Agendar a revisão de padrões e documentações do time nas próximas semanas.
  - \[O grupo\] Reservar tempo para PRs: Dedicar períodos diários para a análise de solicitações de pull abertas.
  - \[O grupo\] Revisar spikes: Concluir as revisões de picos de desenvolvimento dentro do mesmo turno.
  - \[O grupo\] Sincronizar picos complexos: Realizar reuniões síncronas rápidas para alinhar picos de maior complexidade.
  - \[O grupo\] Documentar spikes: Finalizar a documentação técnica antes de iniciar a implementação dos picos.
  - \[O grupo\] Daily assíncrona: Testar o formato assíncrono para a reunião diária às sextas-feiras.
  - \[Henrique Luiz Sousa\] Antecipar ajustes: Solicitar ajustes de políticas junto à equipe de motores com antecedência.
  - \[O grupo\] Colaborar em IA: Compartilhar e versionar as ferramentas de inteligência artificial coletivamente.
  - \[O grupo\] Criar dashboards: Desenvolver painéis de observabilidade para os componentes no Mixpanel.

  
  

### **Detalhes**

  - **Ferramentas de IA e Limites de Token**: Thiago Lobo da Silva e Gustavo Akira Uekita discutiram testes recentes com o GPT e o Astro, com a equipe validando que o desempenho parece razoável. Houve também a confirmação de que, desde o dia 10, as promoções de bônus de 100% no limite de uso de tokens foram encerradas, o que resultou em uma redução efetiva do limite de tokens disponível para os usuários ([00:00:03](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.8oiupvo3df3k)).
  - **Condições Climáticas**: A equipe comentou brevemente sobre o clima frio, observando que, na véspera, a temperatura atingiu 8 graus de sensação térmica, mencionando a recorrência de chuvas em dias de frio ([00:03:15](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.8jwcdbh1rcbz)).
  - **Mercado de Petróleo**: Luiz Morais, Gustavo Akira Uekita e Thiago Lobo da Silva discutiram a flutuação do preço do petróleo tipo Brent, que apresentou uma leve queda, passando de aproximadamente 98 para 97 dólares. O grupo observou a sensibilidade do preço em relação a conflitos no Oriente Médio ([00:04:33](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.ubm7iiha81wf)).
  - **Veículos Elétricos e Híbridos**: O time conversou sobre a transição para carros elétricos e híbridos plug-in, destacando preocupações comuns como a autonomia (geralmente abaixo de 500 km), o tempo de recarga e a disponibilidade de infraestrutura de carregamento em viagens. Foi citado o exemplo de uma viagem de Jundiaí para Florianópolis onde a duração foi estendida significativamente devido a paradas para recarga ([00:07:00](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.4bzypom3pfmu)).
  - **Modelos de Veículos e Preferências**: Henrique Luiz Sousa compartilhou sua experiência em um teste drive recente com o BYD Song Pro, um veículo flex, elétrico e híbrido, elogiando o acabamento e a tecnologia. O grupo discutiu também outros modelos, como o Unit Changan, observando a desvalorização acentuada dos veículos a combustão na revenda, frequentemente pagando apenas 70% da tabela FIPE ([00:09:42](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.qnexi5ijj25c)).
  - **Estrutura da Reunião de Retrospectiva**: Henrique Luiz Sousa deu início à reunião de retrospectiva, estabelecendo o formato de preenchimento dos quadros "Start", "Stop" e "Continue", com a meta de finalizar as contribuições entre 10 e 15 minutos ([00:11:53](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.2axr99h2ma3q)).
  - **Interlúdio Musical**: Durante a reunião, foram compartilhadas sugestões musicais e playlists por parte da equipe, incluindo músicas brasileiras, que foram reproduzidas para o grupo ([00:13:18](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.fwoyj7r4z2e1)).
  - **Gestão de PRs do Bot**: Gustavo Akira Uekita destacou que as PRs geradas pelo bot estão ficando abertas por períodos longos, prejudicando as métricas e o feedback do processo. O grupo concordou que é necessário dar mais atenção a essas PRs, possivelmente revisando uma ou duas por dia ou estabelecendo rodadas semanais de análise para garantir a fluidez do processo ([00:25:00](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.nfsjcxcyqqu)).
  - **Revisão de Decisões Técnicas**: Gustavo Akira Uekita sugeriu revisar decisões passadas, como o tempo de 30 segundos para captura de biometria, que pode ser insuficiente. O grupo decidiu criar um documento listando as decisões que precisam ser revisadas, utilizando as agendas de refinamento recorrentes para priorizar e discutir essas alterações, com Gustavo Akira Uekita assumindo a responsabilidade de iniciar o documento ([00:28:26](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.8o345nkr96t0)).
  - **Métricas de Sucesso e OKRs**: Luiz Morais pontuou a importância de definir indicadores e métricas de sucesso (KPIs e OKRs) antes da entrega das demandas. Guilherme Malinski confirmou que passará a incluir essas métricas diretamente nos épicos, permitindo que a equipe acompanhe os resultados efetivos após a entrega ([00:31:29](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.yfb7jys7x7ta)).
  - **Cobertura de Testes e Automação**: Luiz Morais enfatizou a necessidade de aumentar a cobertura de testes para evitar regressões, sugerindo o uso de Playwright para testes end-to-end (E2E). O time concordou em realizar um "spike" para avaliar trade-offs, viabilidade técnica de simulação (especialmente para biometria) e custos de infraestrutura, com o objetivo inicial de cobrir o "caminho feliz" ([00:35:50](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.bwmjgb8f8ebq)).
  - **Prática de Pair Programming**: Henrique Luiz Sousa incentivou a prática de pair programming entre os engenheiros do time como uma forma de fortalecer a colaboração e a revisão de código, sugerindo que os membros busquem oportunidades de pareamento ao longo da semana ([00:40:14](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.u2mktzzk2u2)).
  - **Padronização de Documentação**: A equipe discutiu a necessidade de padronizar a documentação, incluindo o C4 Model para o sistema Trust. Henrique Luiz Sousa se comprometeu a marcar uma agenda nas próximas semanas para definir os critérios, o local de armazenamento e os padrões de documentação para facilitar o onboarding de novos integrantes ([00:41:33](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.crleziknxly3)).
  - **Fluxo de Trabalho em Spikes**: Henrique Luiz Sousa abordou a lentidão na condução de "spikes", que muitas vezes bloqueiam o fluxo. O grupo decidiu manter a abordagem assíncrona para maior contexto, mas realizar sincronizações rápidas quando necessário para casos complexos. Estabeleceu-se a meta de tentar concluir a revisão de spikes e PRs até o final do dia ([00:42:48](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.9cyiaurq36i1)).
  - **Atualização de Documentação de Spikes**: Luiz Morais ressaltou a importância de manter as especificações (specs) atualizadas antes de iniciar a implementação, pois o uso de versões desatualizadas prejudica a qualidade da revisão. O grupo concordou que essa atualização deve ser parte integrante do processo padrão ([00:48:05](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.7bmapnuk7k2x)).
  - **Cadência de Daily Meetings**: Guilherme Malinski sugeriu reavaliar a necessidade da reunião diária (daily) às segundas ou sextas-feiras, dado que o conteúdo acaba sendo repetitivo. A equipe decidiu testar a realização de uma "daily assíncrona" às sextas-feiras, com atualizações via canal de mensagens, para otimizar o tempo, reavaliando o resultado na próxima retrospectiva ([00:50:42](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.h8caz1oz1gxa)).
  - **Dependências de Políticas Externas**: Henrique Luiz Sousa mencionou que entregas estão sendo impactadas por dependências de políticas de outras áreas (time de motores). Como medida de mitigação, a equipe buscará antecipar os pedidos de ajuste de políticas ([00:54:04](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.pkh21fahi3e1)).
  - **Colaboração em Ferramentas de IA**: Luiz Morais notou que a equipe não tem sido colaborativa no uso de ferramentas de IA, com cada integrante operando de forma isolada. O grupo decidiu padronizar e compartilhar habilidades e versionamento das práticas de IA para melhorar a eficiência coletiva ([00:55:44](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.idmyf1tskvzy)).
  - **Observabilidade**: O time reafirmou o compromisso de continuar investindo em observabilidade, utilizando ferramentas como Datadog e Mixpanel, o que auxilia significativamente na investigação e no suporte pós-lançamento de novas funcionalidades ([00:56:53](https://docs.google.com/document/d/1xWRATWQt0g_G0zHfr-KXDGqsiTKSxFsyL3QNmCR2G4U/edit?ouid=108913238464406425154#heading=h.mmxjp330jwhh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Y4chYQ0ybWhX30jJXbDVDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 8, 2026

## **\[Trust\] Retrospectiva - Transcrição**

### **00:00:03**

  

**Thiago Lobo da Silva:** pa

**Gustavo Akira Uekita:** Boa tarde,

**Thiago Lobo da Silva:** Opa, boa tarde, maninho.

**Gustavo Akira Uekita:** é acostumando com o novo normal dos tokens, né?

**Thiago Lobo da Silva:** Pois é, eu tô testei o GPT aqui. Gostei, mano. Parece ser bem, parece estar bem mais razoável em relação ao loud code.

**Gustavo Akira Uekita:** Ah, sim. É,

**Thiago Lobo da Silva:** Hum.

**Gustavo Akira Uekita:** eu também testei já ostro.

**Thiago Lobo da Silva:** É, então tô testando ele. Eu peguei um mês grátis aqui com plus.

**Gustavo Akira Uekita:** Justo.

**Thiago Lobo da Silva:** Ficou ficou bem legal.

**Gustavo Akira Uekita:** O Astro tá bem legal. Eu só tô fazendo alguns testes a mais com ele para tentar

**Thiago Lobo da Silva:** Uhum. Угуm.

**Gustavo Akira Uekita:** decidir o que que eu acho de verdade, mas não tem não tem nada ruim, pelo menos por enquanto.

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** Você viu a mensagem do Evandro lá? lá no canal de Claudia.

**Thiago Lobo da Silva:** Deixa eu ver.

**Gustavo Akira Uekita:** Claudia.

**Thiago Lobo da Silva:** Até 31/08, todos os usuários do cloud estavam com 100% de bônus no limite de uso e até metade do mês com 50%.

  
  

### **00:03:15**

  

**Thiago Lobo da Silva:** Desde o 10 eles encerraram as promoções e quer segurar. Ah, tá. É, então sentimento era não

**Gustavo Akira Uekita:** Se nós perder o nosso bônus.

**Thiago Lobo da Silva:** faz sentido.

**Gustavo Akira Uekita:** Eu tava assim, ah, eu mandei a mensagem nele e falei:"Nossa, faz sentido, né? Agora realmente faz sentido. Tá sentindo que perdemos, perdemos token. Realmente perdemos toque.

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** Não é uma sensação.

**Thiago Lobo da Silva:** Mano, tá frio, hein, moleque? p\*\*\* que pariu,

**Gustavo Akira Uekita:** Tá,

**Thiago Lobo da Silva:** moleque.

**Gustavo Akira Uekita:** tá frio, cara do céu. Tá frio. E ainda por cima. Daqui a pouquinho tem persia

**Thiago Lobo da Silva:** Não é verdade?

**Gustavo Akira Uekita:** 14. Nossa, pelo menos não tá chovendo. Nossa senhora. Se chover também é dá

**Thiago Lobo da Silva:** Né? Mas, mano, sempre chove, né?

**Gustavo Akira Uekita:** sempre, pelo menos um dia chove sempre.

  
  

### **00:04:33**

  

**Gustavo Akira Uekita:** Parece que até combinado.

**Thiago Lobo da Silva:** Pam, pam, pam, pam, pam. Dá uma preguicinha de viver nesse frio, hein, mano?

**Gustavo Akira Uekita:** Tá.

**Thiago Lobo da Silva:** Pô, ontem,

**Gustavo Akira Uekita:** Dá não.

**Thiago Lobo da Silva:** ontem ainda bem que a gente não trabalhou. Ontem fez 8º, mano. Sensação térmica.

**Gustavo Akira Uekita:** Tita, cara. Certo.

**Thiago Lobo da Silva:** Tá lá os

**Luiz Morais:** E aí, pessoal?

**Thiago Lobo da Silva:** B.

**Gustavo Akira Uekita:** Aí dois tranquilo. Vocês viram o preço do petróleo? Petróleo Brent.

**Luiz Morais:** Baixou subiu

**Gustavo Akira Uekita:** Então tá indo para ontem, tá? De ontem baixou um pouco, mas tá 97 pariu.

**Luiz Morais:** que eu

**Thiago Lobo da Silva:** Baixou

**Gustavo Akira Uekita:** É, baixa um pouquinho. Vai. de 100 para 97. É,

**Luiz Morais:** Ah.

**Gustavo Akira Uekita:** vai.

**Thiago Lobo da Silva:** aqui. PR

**Gustavo Akira Uekita:** Tava 90, tava 98 e pouco, se não te conhece, hoje tá 97.

  
  

### **00:06:07**

  

**Thiago Lobo da Silva:** Gosto de gráfico yearar to date. Deixa eu ver se eu acho aqui.

**Luiz Morais:** É que é o que os carros elétricos tá diminuindo a demanda ou é o de ar que tá abrindo?

**Thiago Lobo da Silva:** Acho que é mais a guerra, né? Que não sei se se parou.

**Gustavo Akira Uekita:** É mais guerra. É mais guerra. Petróleo hoje em dia é muito sensível a qualquer tipo de guerra no Oriente Médio.

**Thiago Lobo da Silva:** né?

**Luiz Morais:** contar uma história para vocês.

**Thiago Lobo da Silva:** Eu acho que para começar a fazer efeito, os carros elétricos tem que ter muito mais velho.

**Gustavo Akira Uekita:** Tem tem que ter uma, tem que dar uma diminuída bem boa.

**Luiz Morais:** Mas já tá tendo efeito do preço dos carros, a combustão.

**Gustavo Akira Uekita:** Ah, não. Tem, mas aqui é folha

**Henrique Luiz Sousa:** E aí, jovem?

**Luiz Morais:** B,

**Thiago Lobo da Silva:** E aí, beleza?

**Henrique Luiz Sousa:** Tô falando de carros.

**Luiz Morais:** estamos discutindo aqui o par dos carros elétricos.

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** que a gente tava falando sobre o petróleo, né?

**Henrique Luiz Sousa:** uhum.

  
  

### **00:07:00**

  

**Gustavo Akira Uekita:** Petróleo tá quase $ barril.

**Henrique Luiz Sousa:** Eh, vocês já compraram o seu elétrico?

**Thiago Lobo da Silva:** Não, ainda não.

**Gustavo Akira Uekita:** Да.

**Luiz Morais:** E tá meu próximo, né?

**Henrique Luiz Sousa:** Eh, eu tô tô namorando alguns aqui, mas tá difícil fazer a troca, cara.

**Thiago Lobo da Silva:** É,

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** O Uhum.

**Thiago Lobo da Silva:** eu acho que tem placa solar em casa.

**Henrique Luiz Sousa:** Ainda não. Pretendo colocar se se eu fizer essa troca aí.

**Luiz Morais:** Ah,

**Henrique Luiz Sousa:** Mas,

**Luiz Morais:** boa.

**Henrique Luiz Sousa:** né? Mas eu tenho olhado mais pros híbridos, esses híbridos plugin.

**Luiz Morais:** É, eu também queria um quero lá na frente,

**Henrique Luiz Sousa:** É.

**Luiz Morais:** né? Esperimadamente

**Henrique Luiz Sousa:** Uhum. Eh,

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** como eu viajo bastante, aí eu fico preocupado que os solares acho que é não não passa de 500 km, né, de a autonomia deles e 400,

**Thiago Lobo da Silva:** Ne. Eu

**Henrique Luiz Sousa:** 400 e pouco, acho que eu vi um perto de 500, mas eh dependendo do local que você vai, você tem que ficar preocupado.

  
  

### **00:08:04**

  

**Henrique Luiz Sousa:** Ah, onde onde eu vou abastecer, né? Putz, quanto tempo vai levar? Meia hora. a meia hora se tiver um um um estação de abastecimento disponível, né?

**Gustavo Akira Uekita:** Yes.

**Henrique Luiz Sousa:** Senão tem que esperar mais o tempo da pra galera liberar.

**Thiago Lobo da Silva:** sei. Eu

**Henrique Luiz Sousa:** E geralmente pela estrada tá sempre em uso.

**Gustavo Akira Uekita:** Да.

**Thiago Lobo da Silva:** segal que o cara viajou de Jundiaí para Florianópolis com carro elétrico e aí ele mostrou tudo lá.

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo da Silva:** Mas eh, tipo assim, uma viagem que era para durar 10 horas, durou tipo 14.

**Henrique Luiz Sousa:** Pois é.

**Thiago Lobo da Silva:** E aí tem dessas,

**Henrique Luiz Sousa:** É.

**Thiago Lobo da Silva:** né? Tipo, você para, ele parou num posto, o Er, tudo bem?

**Erika Miwa Takahama:** Boa tarde,

**Gustavo Akira Uekita:** Так.

**Thiago Lobo da Silva:** E e tava tudo cheio,

**Erika Miwa Takahama:** Yeah.

**Henrique Luiz Sousa:** Boa tarde.

**Thiago Lobo da Silva:** tava tudo cheio. Ele teve que esperar. Aí foram lá,

  
  

### **00:08:52**

  

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo da Silva:** tipo, almoçar, tal. E aí depois não era aquele que de 60 W, era um de 30 e aí demora mais.

**Henrique Luiz Sousa:** demorou mais.

**Thiago Lobo da Silva:** Então,

**Henrique Luiz Sousa:** Eh, é isso me preocupa também. Então, eh, se eu pudesse ter dois carros agora, aí eu teria um full elétrico e mais uma combustão para para viagens, né? Mas é,

**Luiz Morais:** É bom,

**Thiago Lobo da Silva:** tem um tem híbrido plugin também, né?

**Henrique Luiz Sousa:** então é o plugin que eu tenho.

**Luiz Morais:** mas é melhor ter um e botar outro na no tesouro direto.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Ganha mais.

**Gustavo Akira Uekita:** Não paga PVA.

**Thiago Lobo da Silva:** Eh, eh, então

**Henrique Luiz Sousa:** mas o ruim do híbrido do plugin é que é acho que chega no máximo ali a 100 km de autonomia, né, no elétrico.

**Thiago Lobo da Silva:** é até até o plugin, né?

**Henrique Luiz Sousa:** Uhum.

**Thiago Lobo da Silva:** É verdade.

**Henrique Luiz Sousa:** É o plugin aí. Mas aí com com tanque de combustível você chega a rodar 1200 km, né?

**Thiago Lobo da Silva:** É absurdo.

  
  

### **00:09:42**

  

**Henrique Luiz Sousa:** Então fica bem legal para viajar e tudo mais,

**Thiago Lobo da Silva:** Absurdo. A B ID lançou agora o Song,

**Henrique Luiz Sousa:** né?

**Thiago Lobo da Silva:** o Song Plus que é que é flex,

**Henrique Luiz Sousa:** Sangue pro. Hum.

**Thiago Lobo da Silva:** né?

**Henrique Luiz Sousa:** Hum.

**Thiago Lobo da Silva:** Song pro. Song pro que é flex,

**Henrique Luiz Sousa:** Sangue pro.

**Thiago Lobo da Silva:** né?

**Henrique Luiz Sousa:** É,

**Thiago Lobo da Silva:** Pô,

**Henrique Luiz Sousa:** então,

**Thiago Lobo da Silva:** imagina você,

**Henrique Luiz Sousa:** isençãozinha de PVA.

**Thiago Lobo da Silva:** pô. Mas você deve completa etanol e tá 100% carregado. O bicho anda, hein? E sai barato,

**Henrique Luiz Sousa:** Eh,

**Thiago Lobo da Silva:** sai mais barato do que normal, né?

**Henrique Luiz Sousa:** eu fiz um teste drive nele na semana,

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** semana passada, nesse aí.

**Thiago Lobo da Silva:** Legal. E aí,

**Henrique Luiz Sousa:** Legal,

**Thiago Lobo da Silva:** gostou?

**Henrique Luiz Sousa:** pô. É legal o carro, cara.

  
  

### **00:10:15**

  

**Henrique Luiz Sousa:** Acabamento interno é é bonito. Não ganha do meu, né? Eu tenho um um Creta Ultimate.

**Thiago Lobo da Silva:** Ah, legal.

**Henrique Luiz Sousa:** Eu eu gosto muito do acabamento interno do meu carro, né?

**Thiago Lobo da Silva:** Uhum.

**Henrique Luiz Sousa:** Mas tirando o acabamento interno, o Sang Pro é top. É muito muito bom.

**Luiz Morais:** Henrique falou que tá namorando, mas já tá saindo já.

**Henrique Luiz Sousa:** Hã,

**Luiz Morais:** Você falou que tá namorando,

**Henrique Luiz Sousa:** é.

**Thiago Lobo da Silva:** É,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** mas já tá saindo.

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** Já tá saindo.

**Thiago Lobo da Silva:** é verdade.

**Henrique Luiz Sousa:** Eh, ah,

**Luiz Morais:** Tem conta.

**Henrique Luiz Sousa:** eu agora eu vou eu vou olhar o o J também.

**Luiz Morais:** Eu tô em date já.

**Henrique Luiz Sousa:** Vou vou dar uma olhada na semana que vem.

**Thiago Lobo da Silva:** Um que eu tô longe desse poder aquisitivo ainda, mas um que eu gostei bastante é o Unit Shangã.

**Henrique Luiz Sousa:** Hum.

**Thiago Lobo da Silva:** Quem a gente não conhece o carro, né, a marca, o pós-venda, mas eu vi na rua.

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:11:03**

  

**Thiago Lobo da Silva:** O carro é lindo, cara.

**Henrique Luiz Sousa:** Bonito.

**Thiago Lobo da Silva:** Vocês viram esse carro?

**Henrique Luiz Sousa:** Hum.

**Thiago Lobo da Silva:** O carro é

**Henrique Luiz Sousa:** Eu acho que eu vi uma vez ele na rua também. É, mas o o meu problema agora é que envolver o meu carro no negócio desvaloriza muito ele, né?

**Luiz Morais:** É,

**Henrique Luiz Sousa:** Então estão pagando 70% da tabela FIP.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** carro perde dinheiro, cara. Se fizer as contas,

**Henrique Luiz Sousa:** fala:"Putz,

**Luiz Morais:** se você fizer as contas,

**Henrique Luiz Sousa:** eh,

**Thiago Lobo da Silva:** nossa, que canalhas 70%.

**Henrique Luiz Sousa:** não quero perder tanto." É, então, cara, começou que, eh,

**Thiago Lobo da Silva:** Oh.

**Henrique Luiz Sousa:** por conta do da redução de preço dos elétricos que eles vêm fazendo aí nos últimos anos, o preço do a FIP do meu carro já foi lá embaixo, né? Quando eu quando eu comprei ele, acho que tava em 170, 169, alguma fiz assim. Aí eu fui dar uma olhada essa semana, tá 130. Aí o cara da concessionária falou:"Ah,

  
  

### **00:11:53**

  

**Luiz Morais:** M.

**Henrique Luiz Sousa:** dá para pagar uns 100 110 mais ou menos no seu carro". Ah,

**Gustavo Akira Uekita:** He. Yeah.

**Henrique Luiz Sousa:** não vou queimar dinheiro desse jeito não, cara. Pelo amor de Deus. Aí isso tá me bloqueando agora de de fazer essa troca. Gente, eu mandei o link aqui no chat do Bard.

**Luiz Morais:** Entrou aqui, mas tá pedindo para criar o board.

**Henrique Luiz Sousa:** para criar.

**Thiago Lobo da Silva:** O meu entrou normal.

**Gustavo Akira Uekita:** O meu entrou normal.

**Thiago Lobo da Silva:** 20269 start stop continue action points

**Henrique Luiz Sousa:** Hum. É o mesmo link.

**Luiz Morais:** Ah, boa. É porque eu cliquei no sa redirecionou, mas eu cliquei novamente no link.

**Henrique Luiz Sousa:** Ah, ah, boa, boa. Tá bom. Vamos seguir esse esse formato formato. Então, start, o que que vocês acham que nós devemos começar a fazer? Stop, o que não tá funcionando, que a gente pode reavaliar, precisa mudar ou parar, né? e continue o que foi legal aí, que vocês gostaram e que vale a gente manter.

  
  

### **00:13:18**

  

**Thiago Lobo da Silva:** Beleza.

**Luiz Morais:** Ja.

**Henrique Luiz Sousa:** Beleza,

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** ficar vou deixa eu ocultar os cards aqui e preenchimento livre essas três colunas aí que como vocês acharem melhor para ir preenchendo. Vamos tentar fechar em uns em 10, no máximo 15 minutos o preenchimento pra gente ter um tempo legal para bater um papo sobre eles depois.

**Thiago Lobo da Silva:** Fechou.

**Henrique Luiz Sousa:** Boa,

**Guilherme Malinski:** Henrique podia ligar uma música para para nós aí, né, Henrique? Uma música da sua playlist aí.

**Henrique Luiz Sousa:** pô.

**Guilherme Malinski:** Não,

**Henrique Luiz Sousa:** Liga aí que Ah,

**Guilherme Malinski:** eu tô quero a sua, né?

**Henrique Luiz Sousa:** eu não ouço música, cara.

**Guilherme Malinski:** Eu não quero não. Não quero pôr as minhas não.

**Thiago Lobo da Silva:** Coloca um bolsa nova.

**Henrique Luiz Sousa:** Quem quer, quem quer compartilhar uma aí, manda bala aí,

**Thiago Lobo da Silva:** Tem esse aqui. Esse aqui é bom, ó. Deixa colocar aqui.

**Henrique Luiz Sousa:** coloca aí,

**Guilherme Malinski:** Nossa, do Bolson.

**Henrique Luiz Sousa:** compartilha.

**Guilherme Malinski:** Eu lembro de uma música, mano.

  
  

### **00:14:16**

  

**Guilherme Malinski:** Só que é nem nem lembro como que começa também, mas é só conheço uma só.

**Thiago Lobo da Silva:** É legal essa DJ Percila, hein? Tô vendo os vídeos dela aqui, não tinha ouvido ainda.

**Erika Miwa Takahama:** a de eh músicas brasileiras, brasileira da brasileirades dela é muito bom.

**Thiago Lobo da Silva:** Sete brasileirades. Deixa eu colocar aqui também para sugestão.

**Henrique Luiz Sousa:** Compartilha aí, Ô,

**Thiago Lobo da Silva:** Eh,

**Henrique Luiz Sousa:** Thiago,

**Thiago Lobo da Silva:** eu mandei no eu mandei no canal aqui no no chat os dois.

**Henrique Luiz Sousa:** tá aqui.

**Thiago Lobo da Silva:** Um,

**Henrique Luiz Sousa:** Pera aí.

**Thiago Lobo da Silva:** é um B nova LFI Я

**Henrique Luiz Sousa:** Então vai, calma aí.

**Henrique Luiz Sousa's Presentation:** Ela partiu,

**Henrique Luiz Sousa:** Parou. Pera aí,

**Thiago Lobo da Silva:** Угу.

**Henrique Luiz Sousa:** ele abre o Vocês estão ouvindo?

**Henrique Luiz Sousa's Presentation:** partiu e nunca mais voltou.

**Henrique Luiz Sousa:** Вот.

**Henrique Luiz Sousa's Presentation:** Ela sumiu, sumiu e nunca mais voltou. Ela partiu, partiu, partiu e nunca mais voltou. Não voltou não.

  
  

### **00:16:02**

  

**Henrique Luiz Sousa's Presentation:** Ela sumiu, sumiu, sumiu. E nunca mais voltou. Nãoou não. Se souber onde ela está, digam-me que eu vou lá buscar. Pelo menos telefone em seu nome. Me deu uma dica, uma pista. Insista. E nunca mais voltou. Jamais voltou. Não voltou não. Ela partiu. Partiu. Voltou. เฮ preciso andar. Vou por aí a procurar. E para não chorar, deixe-me, preciso andar. Vou por aí a procurar e não chorar. Quero assistir ao sol nascer, ver as treguas dos rios. Ouvir os pássaros cantar. Eu quero nascer, quero me ver, peixe, preciso andar. Vou por e a procurar para não chorar.

  
  

### **00:18:34**

  

**Henrique Luiz Sousa's Presentation:** Se alguém for me perguntar, diga que eu só vou voltar. Depois que me encontrar quero assistir ao sol mais cedo. Mira dos rios para ver ouvir os pássaros cansados. Eu quero nascer. Pranda, vou furar procurar para não chorar. Deixe-me impossar, procurar e aprofundar sorrir para não chorar. Deixe-me preciso andar. Vou cura e procurar sofrir para não chorar. Nunca tenha medo do seu inimigo quando não é você que começa a brincar também no que antes. De cabeça baixa e bem danado. Porém, tudo que cai do céu é sagrado. Porém, tudo que cai do céu é sagrado. Chifasa. Deixa a praia descoberta. Uma onda vai, outra onda vem.

**Luiz Morais:** Ninguém criou a action,

**Henrique Luiz Sousa's Presentation:** Não fique triste que seu amor pode vir também.

**Luiz Morais:** mas tá livre para começar já.

  
  

### **00:20:36**

  

**Henrique Luiz Sousa's Presentation:** Não fique triste que seu amor pode vir também.

**Henrique Luiz Sousa:** Oi.

**Luiz Morais:** Action point pode colocar já.

**Henrique Luiz Sousa:** Oction, a gente vai discutindo os pontos colocados e vamos criando junto. Что?

**Luiz Morais:** Oh. Yeah.

**Henrique Luiz Sousa's Presentation:** Canta, canta, minha gente. Já desza para lá.

**Thiago Lobo da Silva:** M.

**Henrique Luiz Sousa's Presentation:** Canta forte, canta al que a vida vai melhorar. E a vida vai melhorar. Que a vida vai melhorar. Que a vida vai melhorar. A vida vai melhorar. Cantem o samba de roda, o samba canção e o samba rasgado. Cantem o samba de pé, samba moderno e o samba quadrado. Cantem ciranda ao freo, um pouco mais deão já. Mas não cante essa moça bonita porque ela está com o marido do lado. Canta, canta minha gente, fecha a tristeza para lá. Canta forte, canta que a vida vai melhorar.

  
  

### **00:21:44**

  

**Henrique Luiz Sousa's Presentation:** Cantou bonito, canta minha gente, deixa a tristeza para lá. Canta forte, cantar que a vida vai melhorar. A vida vai melhorar. A vida vai melhorar. Mas a vida vai melhorar. A vida vai melhorar. Falador passa mal, rapaz. Falador passa mal.

**Thiago Lobo da Silva:** Так.

**Henrique Luiz Sousa's Presentation:** Falador passa mal, rapaz. Falador passa mal, rapaz.

**Henrique Luiz Sousa:** Quem for terminando,

**Henrique Luiz Sousa's Presentation:** Falador passa mal.

**Henrique Luiz Sousa:** acho que pode ir levantando a mão aqui,

**Henrique Luiz Sousa's Presentation:** Falador passa mal,

**Henrique Luiz Sousa:** só pra gente ver quem tá faltando aí.

**Henrique Luiz Sousa's Presentation:** rapaz. Quem mandou você medir? Você vai se machucar. Novamente aqui estou. Você vai ter que me aturar. Falador passa mal, rapaz. Fala passa mal.

  
  

### **00:23:06**

  

**Henrique Luiz Sousa's Presentation:** Falador passa mal, rapaz. Quem mandou você mentir? Você vai se machucar novamente aqui estou. Você vai ter que me aturar. Bananeira não se bananeira se lá a bananeira sem não a maneira de ver bananeira não sei bananeira se lá a bananeira sem não. Isso é com você. Bananeira não sei. Bananeira se bananeira sem a maneira de ver. Bananeira não sei. Bananeira será com você será. ol

**Henrique Luiz Sousa:** Terminaram, né? Boa. Pô, muito, muito bom, hein, DJ. DJ Perilha, bem legal.

**Erika Miwa Takahama:** foi indicação do Rafa Miranda, o designer aqui da da Creditas.

**Thiago Lobo da Silva:** Gostei.

**Henrique Luiz Sousa:** Top. Eh, cadê a minha coisa? compartilhar a minha tela aqui. Ah, ele não, eu queria compartilhar só a aba, mas se ele tiver separado, o Meet não deixa compartilhar.

  
  

### **00:25:00**

  

**Henrique Luiz Sousa:** Ah, deixa eu. Beleza. Hum. Vamos lá. Hum. Vamos começar aqui pelo start. Então, eh, eu vou eu vou passando pelos cards e quem quiser já ir fazendo comentários, fica à vontade, tá? E a gente já vai criando os action points. Verificar mais PRs do bote.

**Gustavo Akira Uekita:** É, esse daí é meu que eu percebi que a gente deixa muito perto dos botes que o A deixou, né? Por exemplo, eles fazem PRs dois, três PRs por vez e tem PRs que ficam cinco, se dias abertos, sete dias abertos. Isso é ruim até paraas nossas métricas. Mas também é ruim por pro próprio desenvolvimento do bote, né? Ele fica sem feedback de processo que ele já fez, né?

**Henrique Luiz Sousa:** Uhum. Угуm.

**Gustavo Akira Uekita:** Então seria bom a gente dar uma atenção a mais para esses PRs. E na maioria das vezes eles são pers pequenos, pelo menos hoje são perrs menores que dá pra gente dar uma atenção mais rápida.

**Luiz Morais:** Isso aí, fazendo até um adendo, já falamos em start, algo pra gente fazer também é participar mais, contribuir mais com esses botes, a gente mandar mais prs ir ajudando a

  
  

### **00:26:30**

  

**Gustavo Akira Uekita:** É sim, sem sem impactar os nossos processos atuais, né?

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** Mas seria bom a gente dar uma atenção mais para essa esse processo novo da Acreditas,

**Henrique Luiz Sousa:** Boa. O bote ele abre, você falou que ele abre duas, três PS por mês por

**Gustavo Akira Uekita:** não é? Duas, três PRs por dia.

**Henrique Luiz Sousa:** dia.

**Gustavo Akira Uekita:** Na verdade, ele verifica, né, se a gente tá liberando os PRs e aí quando a gente percebe que a última rodada foi,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** ele libera mais.

**Luiz Morais:** A cada vez que acaba três Okay.

**Henrique Luiz Sousa:** Hum. M.

**Luiz Morais:** Ele gera mais três. Aí normalmente tá sendo por dia, mas se a gente não derrubar nenhum, ele passa dias com aquele três também.

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** Uhum. Tá bom. É, eu acho que vale sim a gente separar um tempinho para para olhar mais para elas, né? Mas tentar por um, sei lá, duas per cada um, né, do do time. Eh, podia pensar em alguma maneira de da gente ir fazendo um revezamento aí nessas análises de PR,

  
  

### **00:27:29**

  

**Luiz Morais:** Угу.

**Henrique Luiz Sousa:** né? Não sei,

**Gustavo Akira Uekita:** Ah, sim.

**Henrique Luiz Sousa:** não sei se vocês acham que faz sentido isso.

**Gustavo Akira Uekita:** É uma coisa que eu até o Luís tinha trazido isso antes, eu tava até pensando nesse processo, que basicamente são rodadas,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** né, que ele vai gerando rodadas de PR a cada vez que a gente vai liberando. Então,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** seria interessante a gente fazer baseado nisso, né? Tipo uma rodada por semana, duas rodadas por semana,

**Henrique Luiz Sousa:** Pode ser. Uhum.

**Gustavo Akira Uekita:** seria mais interessante pra gente poder gerenciar esses esse bote.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Boa. É uma opção. Outra coisa que eu faço também, eu começo um dia, eu abro meu minha sessão das minhas tes prioritárias e em paralelo deixo o bote processando. Aí quando tem algum tempo, por exemplo, às vezes o a minha sessão mesmo vai processar e não tem outra coisa, eu vou lá dar uma atenção no relatório que o a skill que eu passei no PR do bote. E assim conciliando essas janelas de espera.

  
  

### **00:28:26**

  

**Luiz Morais:** Às vezes eu reviso um, dois por dia. Às vezes tem dia que não dá para revisar nenhum,

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** deixa pro outro dia. passam dois dias sem poder sem poder ver nenhum para poder focar, mas sempre um paralelo assim também tem que achar

**Henrique Luiz Sousa:** Boa. Eh, tá aqui acho que vai eh vale um um alinhamento entre vocês, pensando aí a melhor estratégia para ir olhando, mas eu achei interessante a ideia aí de uma de repente uma rodada por semana, né? a gente tem uma uma cadência definida. Boa. Eh, revisão das decisões antigas.

**Gustavo Akira Uekita:** Opa, esse daí é meu também. Eh, mais uma relação com revisão de se faz sentido ainda algumas decisões que a gente tomou antes, por exemplo, questão de biometria, que a gente deixa 30 segundos a pessoa numa captura, depois se não tiver análise dentro desses 30 segundos, ele vai tentar outra outra captura, né?

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** por exemplo, isso gera bastante bastante capturas, né? No geral é bom que a gente não deixa o cliente esperando numa tela de numa tela de loading por muito tempo, mas ao mesmo tempo não sei se é o melhor caminho a gente deixar 30 segundos, se é uma média boa.

  
  

### **00:29:47**

  

**Gustavo Akira Uekita:** Seria bom a gente dar umas revisões revisadas nessas questões.

**Henrique Luiz Sousa:** revisada,

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** tá?

**Luiz Morais:** Não adendo. Eu acho negativo essas esperas.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** Em alguns testes eu vi algumas coisas, por exemplo, documentoscopia,

**Thiago Lobo da Silva:** Yeah.

**Luiz Morais:** abre a câmera, aí você vai tirar um documento na carteira, aí estoura, você já tem que reiniciar. Geometria, às vezes você fica procurando um lugar mais iluminado, estoura aquele tempo também tem que voltar do início de novo. Poderia deixar um tempo maior e se torpem ser mais por segurança mesmo, questão de uns 3 minutos ou até mais. Algo que característica que a pessoa realmente saiu, deixou aquela tela abandonada.

**Henrique Luiz Sousa:** Угуm. Boa. Eh, vocês acham que vocês acham que não?

**Gustavo Akira Uekita:** Eu

**Henrique Luiz Sousa:** Primeiro, a gente tem documentado essas essas decisões.

**Luiz Morais:** Eu

**Henrique Luiz Sousa:** Vale a gente gerar um documento de decisões para revisar? Que que você como que vocês acham que a gente organiza melhor? Que aí eu entendo que vai tá muito relacionado a produto, entre outras coisas,

  
  

### **00:30:45**

  

**Luiz Morais:** acho que a gente vai ficar com muito documento.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Acho que é melhor a gente só revisar e ajustar.

**Gustavo Akira Uekita:** eu tô escrevendo,

**Luiz Morais:** Documentar muita coisa.

**Gustavo Akira Uekita:** anotando,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** eu tô anotando todas as decisões que eu, que eu sei que a gente tem que fazer algumas revisões. principalmente de conceitos,

**Henrique Luiz Sousa:** Tá bom.

**Gustavo Akira Uekita:** etc., principalmente dentro de Trust,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mas não ia ser um documento até que grande.

**Luiz Morais:** É,

**Henrique Luiz Sousa:** É.

**Luiz Morais:** se a gente documentar muita coisa vai ficar.

**Henrique Luiz Sousa:** Tá. Tá. Eh, eu, eu,

**Luiz Morais:** Então acho que

**Henrique Luiz Sousa:** eu pergunto do documento porque como que a gente vai ter o tracking do que a gente precisa revisar? A gente tem tem algum algum lugar? Akira falou que ele tá anotando, talvez verá um um documento ali, compartilhar com o time para todo mundo incluir,

**Luiz Morais:** é para um refine ali. Isso a gente discutir.

**Henrique Luiz Sousa:** né? Pode ser.

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:31:29**

  

**Luiz Morais:** Quem for anotando vai juntando.

**Henrique Luiz Sousa:** É. Uhum. É, acho que o primeiro momento a gente documenta e a gente pode usar as agendas de refinamento ali que a gente tem recorrente. Quando o Gui não tiver nenhum tema para trazer também, a gente usa um espaço dela para começar a revisar, né? E aí a gente faz uma classificação de prioridade e vai olhando para ela. Que que vocês acham?

**Gustavo Akira Uekita:** Bom,

**Henrique Luiz Sousa:** Tá, tá. A Kira você puxa esse documento, então.

**Gustavo Akira Uekita:** pox.

**Henrique Luiz Sousa:** Tá. Criar documento listando decisões para revisão. Revisão. Teremos a análise análise durante os as agendas agendas de refinamento do time. Boa. Beleza. Hum. Definir métricas de sucesso antes das entregas relacionadas com OKRs e KPI. F. Всё.

**Luiz Morais:** Opa, essa bíou eu. Eh, eu acho importante antes da gente começar algumas demandas, começa da dar da certa, por exemplo, pegar antes algumas alguns valores, alguns indicadores, principalmente aqueles que podem desaparecer lá do data dólar da consulta e a gente medir mesmo, a gente definir o sucesso da entrega com base nessas nesses páis, nessas OKRs, por exemplo, conversão, né?

  
  

### **00:33:31**

  

**Luiz Morais:** Ah, isso pretende melhorar a conversão da documentoscopia em tantos por eh,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** ainda que não tem uma meta tão exata, mas que pelo menos a gente trabalhe com isso e quando a gente for, principalmente anunciar a entrega, a gente bata muito nessas nessas métricas, nesses OKRs, porque são uma linguagem mais cubica, mais clara, até mesmo pro negócio, que é mais fácil da gente transmitir o valor das nossas as entregas e também pra gente orientar melhor o nossa, a direção das nossas ações.

**Henrique Luiz Sousa:** Uhum. Bom, eu concordo. Acho que vale a gente sempre antes de pegar ou antes ou durante, né, o a spike que a gente tá conduzindo, se essas métricas não estão claras, a gente eh dá uma olhada para elas, chamar o Gui, alinhar e garantir que esses números estão bem definidos. Fala aí, Gu.

**Guilherme Malinski:** É, essa daí até foi um dos dos temas que eu vou trabalhar ali no meu performance também, que a que eu tava falando com a Gabi, que eu queria dar uma melhorada, que é antes de trazer as entregas aqui pro time, a gente ter o KPI definido ali do que que a gente quer atingir, tá?

**Henrique Luiz Sousa:** Mhm.

  
  

### **00:34:43**

  

**Guilherme Malinski:** Então acho que pras próximas ali já vai vir bem bem trabalhado já no momento que eu tiver passando o épico a a métrica que a gente quer atingir e aí ficar só o trabalho de acompanhar ali daquela iniciativa que a gente fez,

**Henrique Luiz Sousa:** He. Угу.

**Guilherme Malinski:** se a gente atingiu o ganho dela e se foi o ganho esperado ou não, né? E o que que a gente tem que fazer talvez ali para atingir o ganho caso não tenha atingido, tá? Eu já tinha falado com ela, então esse daí é um tema que já tá no meu radar também para trazer para cá, tá?

**Luiz Morais:** Então aí já é um action point, né, nas nos éticos ter os OKRs TPIS e revisar ele eh pós entrega.

**Guilherme Malinski:** Isso. Acho que no próprio modelo de de épico que eu escrevo, ele já traz a sugestão sempre lá, só que como não tinha muito definido de algumas iniciativas, eu pagava e deixava 100, né, para para passar 100. Mas acho que é isso.

**Henrique Luiz Sousa:** Uhum. Tá. Então, a gente tem vários pontos, né? O time vai revisar esse esses cape e o Gui vai eh

**Guilherme Malinski:** Traseiros que piais no época.

  
  

### **00:35:50**

  

**Henrique Luiz Sousa:** nos épicos. Boa. Beleza. Ah, cobertura de teste dentro.

**Luiz Morais:** Esse daí foi eu também. Eu acho que principalmente agora com a IA faz as coisas tão rápidas, isso é um custo muito baixo que pode trazer um uma proteção

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** muito boa para evitar regressão nas nossas.

**Gustavo Akira Uekita:** É, é mais, é mais pra gente definir algumas coisas. Eh, cobertura de test, você tá falando só do web, você tá falando de todos os nossos cenários, né? web, appu mesmo se a gente tiver outros cenários como via link também. E aí depende que aí seriam diferentes,

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** né? A gente teria que definir alguns padrões, por exemplo, qual ferramenta a gente vai utilizar em cada cenário, né?

**Luiz Morais:** Isso.

**Gustavo Akira Uekita:** E também qual é o e também seria interessante a gente definir qual é o principal, né? O se vai fazer só o caminho feliz, se vai ter test do caminho que algum dos caminhos que não são tão felizes assim, né?

**Luiz Morais:** Boa. Eh, uma pergunta interessante. Eu acho que vale a gente se reunir como equipo para definir algo mais padrão.

  
  

### **00:37:06**

  

**Luiz Morais:** Por exemplo, a ferramenta Cypress já é mais legada. A gente pode, por exemplo, escolher playw, mas alguém pode de repente ter outra opção. Ou seja, padrões, ferramentas e detalhes mais específico, por exemplo, biometria, a gente faz a cobertura do da captura ou não, deixa mais pra pessoa que for desenvolver aquilo, porque de repente o teste, os desafios no momento que for fazer vai definir melhor. Então acho que vale essa decisão time depois conforme for implantando as decisões mais específicas. Mas resumindo, concluindo, eu acho que vale a gente tentar uma cobertura geral, porque tá barato. O playght ele é muito poderoso, ele consegue fazer praticamente tudo hoje em dia e eh fica barato e resultado muito bom.

**Gustavo Akira Uekita:** Eu acho interessante.

**Henrique Luiz Sousa:** О.

**Gustavo Akira Uekita:** A gente pode colocar como definição de don também em algum nos épicos,

**Henrique Luiz Sousa:** Você

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Boa, cara. Boa. Eu fico com muito medo, não vou me estender, de aprovar PR sem nenhuma evidência de teste to end manual. E a gente coloca nisso aí uma garantia de que todo PR vai rodar testes edit to end. Eh, para quem não conhece a Playwite, ele simula o Google Chrome. Então ele entra, por exemplo, da documentoscopia, ele faz o upload documento, ele olha se os botões renderizou, ele olha se chegou na tela de sucesso.

  
  

### **00:38:27**

  

**Luiz Morais:** Então isso dá uma garantia muito boa.

**Henrique Luiz Sousa:** acha que a gente não consegue simular a captura do SDK, né? Aí você vai ter que vai ter Seraz,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** Bom, consegue,

**Gustavo Akira Uekita:** só da parte de biometria aqui não.

**Henrique Luiz Sousa:** acho que não, hein?

**Luiz Morais:** a gente consegue não.

**Henrique Luiz Sousa:** Pelo menos biometria não.

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** Eh, a gente é biometria, talvez não. Biometria, acho que não.

**Gustavo Akira Uekita:** metinha não, mas do copia consigue.

**Luiz Morais:** Serasa a gente teria que rodar é da mentoscopia a gente teria que rordar em stage por causa dos bloqueios de fire,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** mas acho que conseguiria mas biometria a gente não precisaria simular a captura do lives e

**Henrique Luiz Sousa:** Так. Угу.

**Luiz Morais:** tudo. A gente pode simular esse R. avisou, se carregou, se o start fez, se a inicialização fez, aí sim na hora que vai fazer o living aí até esse ponto a gente não passa, mas até chegar aí já fez muita coisa, já validou muita coisa.

**Gustavo Akira Uekita:** a gente pode definir por cenário, né?

  
  

### **00:39:16**

  

**Gustavo Akira Uekita:** A gente vai verificando cada cenário, o que que é possível fazer, o que não é possível e verifica se a gente vai fazer realmente um end to end completo, uma ou só uma parte também. Aonde vamos rodar enent porque na pipe fica um pouco caro, dependendo de como for feito. Então é interessante a gente pensar nisso direitinho.

**Henrique Luiz Sousa:** caro e lent também, né?

**Luiz Morais:** É carento.

**Henrique Luiz Sousa:** A gente começa a ter volume grande de end to end,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Isso.

**Henrique Luiz Sousa:** a gente vai ter uma demora grande para concluir uma uma PR para para mergear,

**Gustavo Akira Uekita:** E

**Henrique Luiz Sousa:** né? Então tem esse ponto também.

**Luiz Morais:** Perfeito. ponto é um ponto muito importante, tem algumas opções como no prepush, né? Outra coisa, a gente pode também mocar, pode mocar quando abre a câmera para fazer a biometria. Chegou aqui, se tiver rodando testend, ele já joga na tela de sucesso e aí a gente olha essa tela de sucesso, continua renderizando. Pode mocar parte também para que a gente eh

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** eu acho uma ideia interessante. Mas eu acho que vale um spike com tradeofs primeiro antes de a gente bater o martelo sobre se sim ou

  
  

### **00:40:14**

  

**Luiz Morais:** é preciso.

**Gustavo Akira Uekita:** não.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** Perfeito.

**Henrique Luiz Sousa:** Boa. Vale a gente avaliar caso a caso, quando a gente tá tá executando o spike,

**Luiz Morais:** É.

**Henrique Luiz Sousa:** a gente já considerar, sabe? Eh, eh, e aí, só ajustando aqui, acho que cobertura de testes e tá muito associada a 70%, 80%.

**Luiz Morais:** Uhum.

**Henrique Luiz Sousa:** Acho que a gente pode iniciar com ter algum começar a ter

**Luiz Morais:** Adotar.

**Henrique Luiz Sousa:** o caminho feliz, pelo menos, né, no inicialmente e vai avaliando a expansão. Boa.

**Luiz Morais:** adotar testezinho aqui hoje.

**Henrique Luiz Sousa:** Uhum. Aqui aí depois alguém colocou num momento de mais tranquilidade, dois engenheiros atuaram numa iniciativa. Seria um um per programing, né? Eh, gente, acho é é bem importante, bem legal a gente trazer essa prática para dentro do time. Vale vocês começarem a se procurar, né, em em algum momento ali, pô, sei lá, sexta de manhã vou vou fazer um per aqui, né? eh combina um p um pé de entre cada um de vocês ali, né, dentro do do mês, dentro da semana, mas é legal sim, legal vocês irem se puxando para para parear.

  
  

### **00:41:33**

  

**Henrique Luiz Sousa:** Acaba que com a IA a gente meio que ab os os processos estão mudando ali, a gente vai abandonando, né? Eh, se se procurem para combinar eh revisar. Eu eu vou dar uma aceleradinha porque o o tempo tá o nosso tempo tá mais curto, tá? Mas só pra gente conseguir passar pelos pelos cards importantes. aliás, por todos os cards. Eh, revisar documentação C4 model de trust, eh, ajuda o time a manter o conhecimento sobre o que existe, quem chega e quem irá praticar ner conosco. E aí eu juntei aqui padronizar o processo de documentação. Eh, importante, acho que vale a gente a gente focar nisso, sim. Eh, que que que vocês vocês acham?

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Aqui a gente cria um ponto, um action point para pra gente atuar nele.

**Gustavo Akira Uekita:** Eh, seria interessante a gente ter pelo menos uma agenda pra gente discutir realmente como a gente vai fazer a parte de padronização de documentação, aonde vai tá,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** quais são os critérios, o que que precisa ter em cada uma. Seria interessante pra gente deixar isso anotado, pelo menos em um documento pra gente seguir sempre,

  
  

### **00:42:48**

  

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** pensando que a gente aqui já tá acostumado com o nosso processo, né? Se a gente cria alguém novo, por exemplo, se alguém entrar no time, a gente teria que alguém ia ter que parar e explicar isso.

**Henrique Luiz Sousa:** Boa. Vamos puxar uma agenda aí. Eu já coloquei mais alguns pontos aqui para para revisar o dod door, padrões, padrões e documentações. A gente tá tá tá de fazer isso aqui já faz um tempinho. Eu vou puxar essa essa agenda na nas próximas semanas pra gente falar.

**Gustavo Akira Uekita:** О.

**Henrique Luiz Sousa:** Boa. Ã, revisar, reservar parte do dia ou da semana exclusivamente para PRS abertas no dia. Manter isso como hábito, rotina pode ajudar a destravar mais rapidamente o workflow do time. Junto a isso, eu coloquei também o a questão dos spikes a, né? Eh, eh, com relação às pés, a gente precisa garantir que elas tenham vazão, né? O mais um, o, o ideal é que seja o mais rápido possível, mas se a gente criar janelas de de análise ali de PR, já funciona bem, né? E os spikes é um formato que a gente tá começou recentemente a testar, né?

  
  

### **00:44:12**

  

**Henrique Luiz Sousa:** Mas eh aí já trazendo a minha percepção também, eu tenho sentido que tá muito lento, né? Tá todas as vezes que tem alguém conduzindo um spike, essa pessoa fica bloqueada e a gente tem que recorrer a uma agenda síncrona,

**Luiz Morais:** Eu

**Henrique Luiz Sousa:** né? Então assim, se vocês acham que vale a pena a gente manter o Assin, a gente precisa ter uma uma atenção maior, né, para garantir que ela não vai bloquear.

**Luiz Morais:** acho que vale a pena a gente manter o assin porque a gente tanto a gente inicia a demanda com mais refinado, a gente acaba fazendo mais refisão Ok. eh refinamentos assim. Eh, agora tem coisas, por exemplo, OCR, só como exemplo, né? OCR é uma coisa que quem não tá acompanhando, quem não fez o spike, é uma coisa que demora ali um tempinho para você pegar aquele contexto ali para você levantar. Então é algo que realmente consome mais tempo. Então, por isso que eu acho que é difícil a gente estabelecer um prazo X, por exemplo, ah, vamos supor, máximo 2 horas ou então no mesmo turno é mais complicado, mas a gente poderia aumentar esse compromisso, deixar prever mais tempo e tentar vai com uma meta aí, óbvio, adaptação, tentar no mesmo turno, pelo menos mandou a nova versão pela manhã, ver se até no máximo final da manhã ou no meio da tarde já é entrega.

  
  

### **00:45:51**

  

**Luiz Morais:** já revisa e aqueles que estão mais complexos, talvez a gente aceitar eh esperar um pouco mais. O própria pessoa que tá tocando spike ali, ele vê outra demanda para ir tocando enquanto espera, porque tem realmente spike que é difícil de revisar, precisar uma revisão muito rápida, muito precipitada, vai acabar deixando passar muitos pontos.

**Thiago Lobo da Silva:** É,

**Luiz Morais:** Al.

**Thiago Lobo da Silva:** eu acho que eh continuemos o Spike assim, porque pelo menos a gente consegue ter um contexto do que outro tá fazendo. Às vezes a gente não tá hum sabe bem. Opa, vocês estão me ouvindo?

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** Sim.

**Thiago Lobo da Silva:** Deu uma travada aqui, foi mal. A gente pega o contexto do que o outro tá fazendo, mas eu acho que a gente, até coloquei ali, eh, a gente continuar com a agenda SC também. Eh, porque pelo menos eu sei que o Henrique, o o Gui, a Erika tem agendas mais recorrentes, mas nós, que pelo menos o que eu vejo, né, pode ser que eu esteja errado, mas que nós somos engenheiros, às vezes podemos conversar entre nós mesmos, porque a gente não tem muitas agendas frequentes. Então, acho que colocar uma agenda assim que uma vez por semana ou duas vezes ou cada duas semanas ou até mesmo uma vez por

  
  

### **00:46:58**

  

**Gustavo Akira Uekita:** Eu

**Thiago Lobo da Silva:** semana, né, não vai atrapalhar o time. Então eu acho que como a gente é um time muito autônomo, né? É tentar deixar tudo assim que não é o ideal. Por isso que eu acho que manten o assinto pra gente ter um review prévio, mas não bater o martelo, mas deixar o cinto para bater o martelo.

**Gustavo Akira Uekita:** acho interessante a ideia. Eh, o ponto que o Luiz trouxe é bem importante. Tem spikes que realmente tem uma complexidade maior. Eh, nesses casos, eu acho que é até bom a gente pegar uma reunião antes, né, uma CC antes, só para alinhar alguns pontos mais rápidos, né, não precisa ser igual nossos exatos.

**Luiz Morais:** Pequenas, as pequenas SS acho que vale também.

**Gustavo Akira Uekita:** entre nós mesmos, né? Se precisar ou não precisa ser geral a gente,

**Luiz Morais:** É, não precisa ser geral.

**Thiago Lobo da Silva:** Ah.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** nós engenheiros ou só a pessoa que tiver mais com dúvidas, procurar a pessoa que vai tá fazendo spike para explicar. Acho interessante, principalmente porque tem spikes como o próprio Smart CR que você deu, o exemplo, é mais difícil realmente de se seguir intuitivamente, é até mais difícil de fazer a própria revisão às vezes.

  
  

### **00:48:05**

  

**Gustavo Akira Uekita:** Então é, eu acho que é interessante sim a gente ter algumas cines pequenas pra gente já ir alinhando rápido em casos mais complexos, em casos que não são tão complexos assim que resolve de forma mais rápida.

**Henrique Luiz Sousa:** Boa. Eh, talvez vale até tipo colocar como objetivo, sabe, eh, concluir o spike até o final do dia, né? Então, eh, a gente já reserva um tempo ali no fim do dia para fechar o Spike, para fechar revisão de código também, né? Então, a revisão de código pode ter até umas janelas, mais janelas, né, antes do almoço e no fim do dia, no início do dia. Aí vai cada um se organizando, mas a gente tem que tomar cuidado. E aí já entra até o ponto aqui que colocaram lentidão na para revisar PR, né, que a gente acabou já abordando ele no anterior. Boa. O próximo, iniciar a implementação antes da documentação da Spike. Não sei se alguém quer comentar,

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** mas não é o ideal,

**Luiz Morais:** essa daí foi minha.

**Henrique Luiz Sousa:** né? É.

**Luiz Morais:** Isso. Essa daí foi minha.

  
  

### **00:49:17**

  

**Luiz Morais:** Eh, na verdade a gente tem uma documentação specs mais crua que a gente fez para tentar pegar essa velocidade da IA, só que acabam que sai muitas versões da spec, ficam espalhadas e apenas o ner da demanda. E é isso, eu falo até o mesmo fiz, gente. Acabou todo mundo fazendo isso. Apenas o da demanda, ele tá mais atualizado. Qual é spec que que é a a a a a recente? Eh, e até mesmo a questão de contexto, porque eu tenho notado que a gente não tá lendo mais tanto o spike do outro como a gente lia antes.

**Henrique Luiz Sousa:** Ficou sem som.

**Gustavo Akira Uekita:** Tá mudo.

**Henrique Luiz Sousa:** Isso é agora

**Luiz Morais:** Só começar, não é só começar,

**Henrique Luiz Sousa:** voltou.

**Luiz Morais:** mas na verdade a gente já se programar para quando a gente começar já tá documentado, porque facilita até a revisão, né? meu agente, por exemplo,

**Henrique Luiz Sousa:** M.

**Luiz Morais:** saber tendo bem a documentação atualizada, fica melhor para avisar o que é é o Thiago é, né?

**Gustavo Akira Uekita:** É, mas eu acho que isso entra também na padronização da documentação geral. Eu acho que isso já entra num processo padrão da gente, tanto com spikes quanto com todo tipo de documentação que a gente tiver.

  
  

### **00:50:42**

  

**Gustavo Akira Uekita:** A gente pode falar na mesma agenda, eu acho.

**Henrique Luiz Sousa:** Boa. Beleza. Aí alguém colocou daily na sexta ou na segunda?

**Guilherme Malinski:** Ah, foi. Eu eu tinha colocado isso daí mais como uma sugestão, porque ou da gente não ter na segunda segunda ou da gente não ter na sexta, porque a depender do que a gente trata durante a semana, na segunda vai ser quase o mesmo update que a gente tem na sexta e libera um espaço ali pela manhã, né? E ou da mesma forma ali, se durante a semana até a quinta-feira a gente receber todos os alinhamentos nas deles, na sexta provavelmente não deva mudar muito, que a gente não sobe muita coisa na sexta por conta do final de semana, já libera mais um espaço ali pela manhã, porque na sexta inclusive quase toda dele, eu não consigo vir na sexta porque eu tenho outro ali, né? Então eu já não venho mesmo por padrão. E aí é uma sugestão mesmo ali, caso a gente entenda que dê para liberar um espaço de manhã, acho que dá pra gente conversar juntos aí depois de trocar. Ou a gente tira da sexta, dado que a gente vai ter um alinhamento na quinta e na sexta a gente não sobe muita coisa, ou a gente tira a da segunda-feira ali, que daí segunda a gente tem um alinhamento na sexta, segunda vai ser basicamente a mesma coisa ali que a gente vai alinhar.

  
  

### **00:51:52**

  

**Guilherme Malinski:** Mas não sei, ó, é pouca coisa.

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** Isso daí é só para trazer uma sugestão para vocês aí.

**Gustavo Akira Uekita:** Hum. É, é uma questão interessante de ser adesão. Eu realmente eh sexta-feira a gente não tem costume de subir muita coisa.

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** M.

**Gustavo Akira Uekita:** A gente até recomenda que não suba em alguns casos PS muito grandes,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** né, com ou como ser feito com laterais não previstos, que podem ser não previstos,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** mas no geral, por exemplo, a gente tem algumas coisas que a gente gosta de fazer na daily em si, né? Por exemplo, a gente tem os nossos pósdaes, etc. Mas aí vai mais o time mesmo.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Se a gente quiser não ter na segunda ou na sexta aí.

**Henrique Luiz Sousa:** Né? Acho que a gente pode testar se todo mundo tiver de acordo, fazer, por exemplo, na sexta-feira uma daily ass, né? Todo mundo manda os status no canal do time e a gente reavalia na próxima retro, né?

  
  

### **00:52:54**

  

**Henrique Luiz Sousa:** Se a gente achar que tá tá funcionando bem, a gente mantém. Se não tiver legal, a gente reativa aí a a dele. Que que vocês acham?

**Gustavo Akira Uekita:** Por mim faz sentido.

**Guilherme Malinski:** Pode ser também.

**Luiz Morais:** também alguma coisa,

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** não sei se acontece com vocês também, mas por exemplo, muitas vezes eu tem uma demanda que falta só um restinho, aí eu deixo para fazer antes da dele, aí acontece qualquer coisinha, a pipe fica mais lenta, acontece qualquer coisa, aí não consigo fechar a terapia porque eu acho muito próximo, né? Era mais próximo ainda, melhorou. Então, quando a a dele é um pouco mais longe do início do dia, dá tempo da gente fazer esses fechamentos e tudo.

**Henrique Luiz Sousa:** Угуm. né? Mas a a dele, o propósito dela, gente, é mais para alinhar,

**Guilherme Malinski:** Что?

**Henrique Luiz Sousa:** sabe? É o que eu o que eu fiz no dia anterior e o que eu vou fazer no dia. Não tem não tem problema se, pô, de repente não deu tempo de terminar a demanda, né? Mas é é mais assim o alinhamento que a gente faz, né, para entre time, né, do que a a gente pretende atacar do que a gente pretende e fazer ali, né?

  
  

### **00:54:04**

  

**Henrique Luiz Sousa:** Eh, a num a nível de de de alinhamento não faz tanta diferença, tipo, ah, terminei agora ou eu vou terminar na hora do almoço. Então, com isso fica tranquilo.

**Luiz Morais:** É, não, verdade, eu falo que, no meu caso, por exemplo, acho que acabo repartindo a demanda e falando dela duas vezes. Por exemplo, a demanda que eu tô quase acabando,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** eu falo nela na depois na próxima da falo que terminei, comecei outro.

**Henrique Luiz Sousa:** Entendi, entendi. Boa. É, talvez na hora que quando concluir assim as coisas que terminar pode dar uma passada mais rápida, sabe? Opô, fechei tal coisa aqui e e focar mais nas que estão em andamento. Lisboa. Eh, esse aqui, depender de políticas para concluir nossas entregas, eh, sempre nos atrasam, eu coloquei, né? A gente tá sofrendo aí esse esse fim de quarter com, acho que três ou quatro políticas ali que a gente tá entregando, né, e que tá com dependência e isso prejudica o nosso planejamento. Não tem muito o que fazer. Talvez o que a gente tem de ponto de ação é tentar antecipar os pedidos de ajuste da política, né, com o time de motores, mas é mais um desabafo aí da dor e criar skills individualmente e usar e cada um do seu jeito.

  
  

### **00:55:44**

  

**Henrique Luiz Sousa:** Thiago.

**Luiz Morais:** Essa vez foi eu. Eh, eu tenho observado que a gente não tá muito colaborativo nas ferramentas de IA, cada um fazendo do seu jeito. Eh, e aí pelas nossas conversas, já deu para ver que tem um tem uns que tem skills para fazer a mesma coisa que o outro tá fazendo. deveria eh levar essas manter essas ferramentas de IA de uma forma mais colaborativa.

**Henrique Luiz Sousa:** Boa. Acho que vale sim. Eh, eu até coloquei um ponto aqui paraa gente continuar, que é as agendas aqui, né, de AI First Pratice, mas vale a gente levar nas agendas, compartilhar mais entre nós, versionar também, né, manter a colaboração.

**Gustavo Akira Uekita:** padronizar também,

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** né?

**Henrique Luiz Sousa:** oi.

**Gustavo Akira Uekita:** Padronizar os nossos acessos aí também, né? Skills, etc. paraizar como time seria interessante.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** É.

**Henrique Luiz Sousa:** Sim. E aí, eu vou passar agora pelos continuar, gente. Eu vou passar mais rápido aqui que a gente já tá estourando o horário e aí no fim quem quiser comentar algum ponto também fica à vontade, tá?

  
  

### **00:56:53**

  

**Henrique Luiz Sousa:** Então, continuar comunicação do time, manter as agendas de spike, refinamento. SC ajuda a manter todos os todos alinhados e e levando em consideração o time de engenharia não tem muitas agendas hoje, então não pesa. É o ponto que o Thiago comentou,

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** né? Velocidade das entregas, as agendas de AI first. Eh, sempre tentar implementar observabilidade no Data Dog Run ajuda muito no pós-lançamento e investigações. Boa. Ã, apoio mútuo e colaboração excepcional no time. Top demais. Eh, mapeamento, mapeando oportunidades das nossas features. Exemplo, separar a orquestração por domínio. Show. colaboração do time, innerces, entregas extremamente rápidas e alinhamentos sobre os bloqueios estão ótimos também. Eh, continuar investindo em observabilidade das entregas, com certeza, e construir dashes de observabilidade no mix panel dos componentes. Boa. Algum comentário?

**Luiz Morais:** Só assim embaixo.

**Henrique Luiz Sousa:** Não, isso aí, galera. Então, fechamos. Sucesso aí. Mais uma mais uma sprint, não, né? Mais um período de trabalho aí de sucesso. Valeu, gente. Bom, boa tarde para todos.

**Gustavo Akira Uekita:** Valeu,

**Guilherme Malinski:** Valeu, galera.

**Gustavo Akira Uekita:** pessoal.

**Erika Miwa Takahama:** Valeu, pessoal.

**Thiago Lobo da Silva:** Valeu,

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** Boa tarde,

**Henrique Luiz Sousa:** 자.

  
  

### **A transcrição foi encerrada após 00:58:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr