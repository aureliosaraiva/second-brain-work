# ð Observações  

 abr. 28, 2026

## \[Trust\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=M2trOTBuNHZndHBzaXYwNXY2ZWcwZzEzOWlfMjAyNjA0MjhUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?usp=drive_web&tab=t.xsoyeiuidn3s) 

  
  

### Resumo

A reunião abordou o alinhamento sobre limites de volume da Único, a estratégia de observabilidade com DataDog e Segment, e a finalização dos testes de biometria e OCR.  
  
**Limite de Volume da Único**  
Foi discutida a necessidade de uma trava de volume mensal para as consultas da Único, com a decisão de implementar um recurso de controle de volume via *feature flag* para gerenciar o consumo e a contingência em caso de queda da Serasa.  
  
**Observabilidade no Monorepo**  
A equipe alinhou que o DataDog será a principal ferramenta de observabilidade para o monorepo, enquanto o Segment deve ser a solução para métricas *front-end* no Q2. A compatibilidade do DataDog Run será verificada para evitar complexidade de migração imediata.  
  
**Roadmap e Orquestração de Biometria**  
O desenvolvimento da biometria foi concluído, e a solução de orquestração de redundância Serasa/Único para biometria está pronta e testada em produção. O *roadmap* futuro inclui a migração de componentes para *widgets* e a implementação de automação via IA para pré-análises de OCR.

  
  

### Próximas etapas

  - \[Luiz Morais\] Verificar Compatibilidade: Consultar dependências do monorepo para checar aceitação ou incompatibilidade com o DataDog RUM.
  - \[Erika Miwa Takahama\] Trazer Resumo: Apresentar o resumo da reunião de quinta-feira sobre o envio de eventos para o Segment.
  - \[Guilherme Malinski\] Criar Spike: Detalhar spike de 3 pontos para a Único: criar feature flag, ajustar trava de limite e implementar contingência Serasa.
  - \[Guilherme Malinski\] Estruturar Backoffice: Trazer detalhes do backoffice para refinamento, buscando ajuda do grupo na construção do fluxo até 2ª semana de maio.
  - \[Guilherme Malinski\] Atualizar Backlog: Revisar gravação da reunião para garantir que todas as tarefas foram capturadas. Atualizar o backlog e avisar o canal quais itens estão refinados para execução.

  
  

### Detalhes

  - **Abertura e Participação dos Membros**: A reunião começou com o alinhamento da presença, notando-se o imprevisto de Henrique e a ausência de retorno de Guilherme até o momento. A discussão inicial incluiu comentários sobre a rapidez das férias e a experiência de Gustavo Akira Uekita com testes, mencionando que eles estavam aguardando mais crédito para testar em \*stage\* ([00:00:00](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.w7xwjh39775s)).
  - **Limites de Volume Mensal da Único**: Gustavo Akira Uekita introduziu a questão de implementar uma trava de volume mensal para as consultas da Único ou a necessidade de retirá-la quando o limite estiver próximo de ser atingido. Luiz Morais sugeriu adicionar essa funcionalidade ao orquestrador, mas isso implicaria em homologação e maior dependência ([00:02:57](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.j66kor5x3v3g)).
  - **Estratégias de Limitação de Volume da Único**: A equipe discutiu a necessidade de uma trava de limite mensal, com Luiz Morais sugerindo um \*backoff\* configurável ou uma configuração temporária, enquanto não implementam a solução definitiva no orquestrador. Gustavo Akira Uekita concordou com a configuração provisória para evitar exceder o limite mensal, observando que este é um problema para o futuro, quando o volume da Único for considerável ([00:03:53](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.i6xhx76ko3rw)).
  - **Observabilidade e Monorepo**: Luiz Morais trouxe o assunto da observabilidade para o novo monorepo, mencionando que a documentação já aponta o DataDog como a principal ferramenta. Erika Miwa Takahama informou que eles terão uma reunião para entender como enviar eventos para o Segment, que provavelmente será a solução de métricas \*front-end\* no segundo trimestre (Q2) ([00:04:53](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.szwo9qclbtit)).
  - **Compatibilidade do DataDog no Monorepo**: Luiz Morais se comprometeu a verificar se as dependências do monorepo aceitam a continuidade do uso do DataDog Run, que já é utilizado ([00:07:27](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.ld1rns3xgsom)). Erika Miwa Takahama expressou o desejo de não continuar com o DataDog Run, mas a compatibilidade deve ser verificada para que a migração possa ser postergada, evitando complexidade adicional no momento ([00:06:18](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.fyyiad2t0vxb)).
  - **Testes Finais e OCR em Staging**: Guilherme Malinski perguntou sobre o status dos testes em \*staging\* e se eles seriam movidos para \*Done\*. Gustavo Akira Uekita informou que estava finalizando os testes da CAF e que não haveria alterações sem a parte de OCR, a qual ele está atualmente incluindo nos testes ([00:07:27](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.ld1rns3xgsom)).
  - **Solução Adicional de Biometria e Orquestrador**: Guilherme Malinski confirmou que o desenvolvimento da solução adicional de biometria foi concluído ([00:09:04](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.1rk4l4k4thz6)). Eles planejam ligar um \*flag sniff\* com uma porcentagem que permita até 7.000 biometrias para a Único, com um limite de consumo de até 8.000 chamadas ([00:10:19](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.sl6jtzxc4sb7)).
  - **Controle de Quantidade de Chamadas da Biometria**: Luiz Morais levantou a necessidade de criar um \*feature flag\* adicional para controlar a quantidade de chamadas à biometria da Único, em vez de apenas o percentual ([00:10:19](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.sl6jtzxc4sb7)). Guilherme Malinski concordou que esse controle é necessário para virar para o outro provedor quando o limite configurado for atingido ([00:11:31](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.2369njp80tjz)).
  - **Implementação de Feature Flag para Limite de Biometria**: Guilherme Malinski reconheceu que a implementação desse controle é mais segura do que a abordagem manual e confirmou que a entrega considerada até então era apenas a do desenvolvimento da biometria. Eles concordaram em criar uma nova tarefa para a \*feature flag\* de controle de volume ([00:11:31](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.2369njp80tjz)).
  - **Estratégia de Contingência para Queda da Serasa**: A equipe discutiu se, em caso de queda da Serasa, eles deveriam continuar usando a Único, mesmo que isso excedesse o limite de 8.000 chamadas. Guilherme Malinski confirmou que a estratégia é gastar além do limite nessas situações, alinhado com o Vitinho, como uma provocação de negócio para a Serasa ([00:13:30](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.89aiuzjngu3g)).
  - **Mapeamento de Tarefas Adicionais para Biometria**: Guilherme Malinski identificou três tarefas adicionais: uma \*feature flag\* para acompanhar requisições, o ajuste de trava ao atingir o limite e a mudança na implementação para que, na queda da Serasa, a Único seja acionada independentemente do limite. Eles decidiram criar uma \*spike\* detalhada para esses pontos e estender o prazo para a primeira semana de maio ([00:15:24](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.e69tcslgs0gu)).
  - **Status da Solução de Orquestração entre Provedores**: Luiz Morais questionou se a implantação da solução de orquestração de redundância Serasa/Único estava mapeada ([00:16:22](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.lqt4ezazw6xq)). Guilherme Malinski confirmou que a solução de orquestração para biometria está pronta e testada até em produção, faltando apenas a implementação para documentoscopia, que exige adequações ([00:17:37](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.hlsiznzc2xpb)).
  - **Próximos Passos no Roadmap**: Guilherme Malinski detalhou os próximos itens no \*roadmap\*, começando pela migração dos componentes para \*widgets\*, prevista para levar cerca de duas semanas ([00:20:54](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.injz3ajg76ev)). Em paralelo, ele planeja puxar os ajustes necessários para finalizar a implementação do fornecedor adicional de documentoscopia, que é uma atividade de \*back-end\* ([00:22:05](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.tlh0royeudgd)).
  - **Paralelização de Spikes e Execuções**: Luiz Morais sugeriu que seria benéfico paralelizar os \*spikes\* e as execuções para que os desenvolvedores pudessem gerar os \*backlogs\* juntos e todos os membros da equipe tivessem o contexto de todas as demandas ([00:25:31](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.o5s4kearhsz0)) ([00:27:42](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.uzsyu0b3qoax)). A intenção é evitar o descompasso entre planejamento e execução ([00:26:41](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.7wwyqpfl88zh)).
  - **Criação das Telas de Residência e Renda**: Após a migração dos componentes para \*widgets\*, será iniciada a criação das telas de residência ([00:24:22](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.wgmyit111der)). Em seguida, virá a tela de renda, que terá uma estrutura similar, mas com mudanças para atender a diferentes tipos de renda, como CLT e variável ([00:29:26](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.67nbnpjye31l)).
  - **Implementação do Backoffice**: O desenvolvimento do \*backoffice\* será iniciado próximo ao fim das criações de telas, provavelmente na terceira semana de maio (W3). Cada equipe deverá criar seu espaço no novo portal para que os analistas de formalização possam tomar ações sobre os documentos, o que exigirá discussões sobre o detalhamento das funcionalidades ([00:30:34](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.3ym2w1w0f2b0)).
  - **Estratégia Futura e Automação com IA**: Guilherme Malinski expressou a necessidade de calma devido à rapidez da equipe, mencionando que a intenção é automatizar o máximo possível com IA, visando eventualmente não depender de analistas de formalização ([00:32:40](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.gjs458hdidyn)) ([00:37:12](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.f991lyavvo3l)). A equipe discutiu a possibilidade de usar IA para realizar pré-análises de OCR para o \*Grezone\*, acelerando as decisões ([00:36:16](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.rs5hz4jibm98)).
  - **Uso de Geolocalização e Score de Device**: A geolocalização foi sugerida como uma solução para isentar mais casos de residência, validando o endereço informado pelo cliente com a localização capturada ([00:34:27](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.lwk68az9myxg)). Gustavou Akira Uekita mencionou que já havia uma iniciativa de \*score\* de \*device\* que incluía geolocalização e critérios do dispositivo ([00:37:59](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.yz3544xwj71s)).
  - **Geolocalização na Vistoria e Componentes**: Erika Miwa Takahama informou que a vistoria já solicita geolocalização para confirmar o local da foto do carro. A equipe discutiu a possibilidade de reaproveitar a permissão de localização, embora os fornecedores mantenham as informações ([00:39:48](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.rcuqkl3bqkzy)) ([00:41:17](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.8ytd1uyzlo1n)).
  - **Mapeamento de Componentes em Produtos**: Guilherme Malinski apresentou um material sobre como os componentes da equipe se enquadram nos produtos existentes, como \*Persons\*, \*Asset\* e \*Document\* ([00:43:00](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.tafulvn05dyw)). A equipe planeja atualizar esse mapa e criar um próprio para \*Trust\*, mostrando como seus componentes se encaixam em outros produtos ([00:44:07](https://docs.google.com/document/d/1MV0lECLNKRsQ9yF32zvboSJMIcU0HvBLpjKgzjOYf1c/edit?ouid=108913238464406425154#heading=h.28lgzr538twd)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Des5P_2za5NL9qFI_EJyDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de abr. de 2026

## \[Trust\] Planning - Transcrição

### 00:00:00

   
**Luiz Morais:** Boa tarde, Thagão. Beleza,  
**Thiago Lobo Da Silva:** Boa tarde. Tudo bem?  
**Luiz Morais:** tudo joia? Henrique colocou que tá com impravisto vai poder entrar ou  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** tocar ou remarcar faz poucos minutos. Guilherme não falou nada.  
**Thiago Lobo Da Silva:** É, então,  
**Gustavo Akira Uekita:** Boa tarde, pessoal.  
**Luiz Morais:** Boa tarde.  
**Thiago Lobo Da Silva:** boa tarde.  
**Luiz Morais:** Boa tarde.  
**Thiago Lobo Da Silva:** Tudo bem?  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** Beleza.  
**Gustavo Akira Uekita:** Será que vai ter mesmo?  
**Luiz Morais:** Hã, o Guilherme, você colocou o olhinho lá, né? Guilherme colocou. Deixa eu ver.  
**Gustavo Akira Uekita:** Acho que sim. Não sei.  
**Luiz Morais:** Ah, na verdade, fomos nós, eu, você e Thaago. Guilherme não viu ainda. Vamos ver, né?  
**Gustavo Akira Uekita:** Vamos ver.  
**Luiz Morais:** Aqui as férias aqui passa rápido, né, mano?  
**Gustavo Akira Uekita:** Nossa senhora,  
**Luiz Morais:** Férias,  
**Gustavo Akira Uekita:** você pisca o já tá de volta.  
**Thiago Lobo Da Silva:** Ah, é fas fer essa sensação aí mesmo,  
   
 

### 00:01:27

   
**Gustavo Akira Uekita:** Deus,  
**Luiz Morais:** cara.  
**Gustavo Akira Uekita:** você piscou o ol,  
**Thiago Lobo Da Silva:** viu?  
**Gustavo Akira Uekita:** eu tava falando assim, não, pá e tal, os teste da CAF e outro dia eu pisquei o olho, tava de férias, outro dia eu pisquei o olho e tô aqui de volta. Nossa senhora. Ah, eu descobri os negócios lá de fazer o template. Eu só tô esperando eles colocarem mais crédito pra gente fazer que tem um limite de transação por crédito lá que eu não entendi muito bem como funciona, mas ele falou que ia colocar mais crédito para mim. Eu falei: "Beleza, senão não tem nem como testar em stage." Oi,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Ô, eu eu lembrei de um ponto,  
**Luiz Morais:** Opa.  
**Gustavo Akira Uekita:** né, que eu que quando a gente acionar o único vira um problema,  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** mas até lá não vira, que é a questão.  
**Guilherme Malinski:** E aí,  
**Erika Miwa Takahama:** E aí,  
**Gustavo Akira Uekita:** Opa, boa tarde,  
**Luiz Morais:** Opa.  
**Guilherme Malinski:** Não.  
**Gustavo Akira Uekita:** pessoal.  
**Erika Miwa Takahama:** galera?  
   
 

### 00:02:57

   
**Thiago Lobo Da Silva:** Boa tarde,  
**Luiz Morais:** Boa time. Boa  
**Gustavo Akira Uekita:** Eh, que é a questão do da trava de volume mensal em relação às questões da  
**Luiz Morais:** tarde,  
**Gustavo Akira Uekita:** Único, né? A gente vai ter que colocar, a gente vai ter que dar um jeito de colocar lá uma trava ou simplesmente retirar a único, quando fica perto de bater o volume limite,  
**Luiz Morais:** a gente poderia adicionar essa fat no orquestrador,  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Ah, não. Sim, sim, sim. Eu tô, eu tô pensando no que é prático também, né? Tipo, a gente faz o certo certinho,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** mas eu tô pensando tipo sem um esforço que não demandasse muito desenvolvimento, que senão eu mexer no orquestrador que a gente acabou de fazer,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** etc. E também a gente tem outras e é um certo esforço,  
**Luiz Morais:** É, a gente teria que homologar ele primeiro, né?  
**Thiago Lobo Da Silva:** Nice.  
**Luiz Morais:** Então seria teria uma dependência maior,  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Uhum.  
   
 

### 00:03:53

   
**Gustavo Akira Uekita:** Que é o que eu tava pensando, né? Tipo, tem que ter a trav de limite mensal lá de de consulta,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** eu  
**Luiz Morais:** Aí se tivesse o backof já seria bom porque poderia configurar de um lado e um ser simplesmente lá  
**Gustavo Akira Uekita:** acho.  
**Luiz Morais:** pegar e comparar se já venceu. Se já venceu vira flag, né? Mas por enquanto a gente teria que colocar meio o hardcore de alguma config,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** né? Colocar alguma config  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** enquanto?  
**Gustavo Akira Uekita:** É, é por enquanto confi porque aí a gente consegue fazer  
**Luiz Morais:** Coloca um Czinho para consultar com cash lá para ver se já estourou,  
**Gustavo Akira Uekita:** isso  
**Luiz Morais:** né? estourar já  
**Gustavo Akira Uekita:** já porque senão é capaz a gente furar o limite mensal  
**Luiz Morais:** altera.  
**Gustavo Akira Uekita:** e não seria muito legal. Mas esse daí é problema quando é o único realmente tiver de pé num volume considerável. Então, problemas pro futuro.  
**Luiz Morais:** Isso mesmo. Eh, antes da gente entrar em outro assunto, deixa eu trazer a tona um assunto para não ter desinformação.  
   
 

### 00:04:53

   
**Luiz Morais:** É, não sei se aqui acompanhou, já tinha voltado, a gente tinha discutido a questão do da observabilidade se agora no novo monorret iria ser Ah, deixa Eric voltar porque ela é uma das mais interessadas.  
**Gustavo Akira Uekita:** Não.  
**Luiz Morais:** Ela caiu aí. Pronto, hora que voltou. Lembra que a gente tinha discutido,  
**Gustavo Akira Uekita:** А  
**Luiz Morais:** né, sobre o data do Dog Brun, se eu usar o mixpion, etc. E aí o pessoal falou que eh ficou meio assim, meio, como é que eu posso dizer? Apareceu lá três abordagens, o pessoal ficou de decidir depois, mas aqui na doc do monorpp já tá com diretrizes para o data do RAM. E aí eu vou tô verificando ainda se vai ser vai ter jeito da gente deixar isso para depois, mas ó, tem duas coisas que já tá apontando data do Dogb como o principal aí para observabilidade aí prontalizar isso para  
**Erika Miwa Takahama:** Tá?  
**Luiz Morais:** vocês.  
**Erika Miwa Takahama:** Eh, mas isso pro fronte. Eh, essa semana eu o Renan me adicionou numa reunião que vai acontecer na  
**Luiz Morais:** Isso.  
**Erika Miwa Takahama:** quinta-feira, que a gente vai conversar com o pessoal, não sei, mas eles são responsáveis pelo segment pra gente entender como que a gente vai enviar esses eventos pro segment, tá?  
   
 

### 00:06:18

   
**Erika Miwa Takahama:** Eh, eu conversei nas, eu perguntei para eles na semana passada, na sexta, sobre isso e eles vão implementar em Q2 essa questão de métricas fronte, muito provavelmente vai ser segment. Eh, e aí a gente consegue depois entender com eles como que vai ser esse comportamento. Esse daí que você mandou, eu não sei se foi talvez uma cópia que veio de algum outro componente, de alguma outra coisa e acabou no menor rap assim.  
**Gustavo Akira Uekita:** Угу.  
**Erika Miwa Takahama:** Mas eh a orientação que tinha me passado e que ia ser segmento abrir o bits. Perdão. Você tá no desligado o microfone.  
**Luiz Morais:** Foi mal, foi mal. Eh, isso aí faz um mês que foi criado, tá na doc do próprio Monrep. Foi foi bom você trazer essas informações. Aí já tá marcado uma cal com Mateus Alca também, né? fecha esse assunto aí mais pelo até então estamos alinhados de a medida do possível se possível postergar isso, né?  
**Erika Miwa Takahama:** Uhum.  
**Luiz Morais:** A gente migrar sem lidar com essa complexidade aí até dessa  
**Erika Miwa Takahama:** É isso. Depois de quinta-feira eu trago para eu trago para vocês o que foi conversado lá na reunião.  
   
 

### 00:07:27

   
**Luiz Morais:** indefinição. Vamos lá. Eu vou verificar se as dependências do monorre, se eles já aceitam a gente continuar que a gente já usa do data do Run. Certo? Ou se tem alguma incompatibilidade,  
**Erika Miwa Takahama:** Por favor, não vamos continuar com adorar um G, por favor. No.  
**Luiz Morais:** mas a gente já usa, né? Então, pra gente postergar isso, a gente teria que continuar usando novo monorrec. E aí que tem que verificar a compatibilidade com as nova dependência, tem algumas versões que são maiores. Eh, mas eu informo vocês depois.  
**Guilherme Malinski:** Nossa, só chabu, tropa. Mas bora puxar essa leninha aqui. Boa, galera. Então, só para alinhar como estamos aqui, antes da gente começar a organizar os próximos itens,  
**Thiago Lobo Da Silva:** Ah.  
**Guilherme Malinski:** deixa eu tirar daqui, senão não vou conseguir mexer. Aquele testing staging que a gente fez, ele tem alguma alguma outra coisa que a gente precisa fazer, algum aprove que precisa receber ou ele já vai para don depois na sequência?  
**Gustavo Akira Uekita:** Eh, desses testes finais da CAF, eu já tô finalizando. Eh, basicamente não vai ter nenhuma alteração se a gente não colocar a parte de OCR nesse momento.  
   
 

### 00:09:04

   
**Guilherme Malinski:** Tá,  
**Gustavo Akira Uekita:** Então para é daí pra  
**Guilherme Malinski:** tá. Aí, eh,  
**Gustavo Akira Uekita:** don  
**Guilherme Malinski:** uma dúvida, dá para dá pra gente pensar em tentar incluir aquele teste do CR em stagion aqui também nesse, nessa mesma atividade?  
**Gustavo Akira Uekita:** Ah, sim. Eu tô fazendo isso. Na verdade,  
**Guilherme Malinski:** Ah, é isso.  
**Gustavo Akira Uekita:** eu tô eu tô fazendo essa parte dos últimos testes de OCR,  
**Guilherme Malinski:** Tá bom.  
**Gustavo Akira Uekita:** tanto que eu tô esperando o T-shirt colocar alguns alguns créditos pra gente, algumas transações pra gente, mas de resto eu já vou fazer esse teste já termindo esse card já fecha o verifyc a parte do backend.  
**Guilherme Malinski:** Não não. Perfeito. Então, maravilha. Vou deixar aqui estendi mais até amanhã aqui mais ou menos, mas daí qualquer coisa eu vou mexendo aqui, tá tranquilo? A solução adicional de biometria eu coloquei que a gente concluiu porque a gente terminou todo o desenvolvimento, não tem mais nada do nosso lado, tá? Vai ter lá ligada de uma uma massa lá que a gente vai ligar um pouquinho, extrair, acompanhar manualmente os casos alió para depois ligar lá uma porcentagem que pegue até 7.000 1000 biometrias para Único pra gente poder ir acompanhando lá a performance que é o o  
   
 

### 00:10:19

   
**Guilherme Malinski:** valor que a gente pode consumir da tá até 8.000, mas a gente colocaria alguma coisa até 7.000. Eu sei que não dá, que é só percentual no flag sniff, mas a gente tenta pensar em alguma estratégia para isso, tá?  
**Luiz Morais:** É isso que eu pergunto aqui. Esse controle vai entrar na nessa nessa demanda aí também.  
**Guilherme Malinski:** o controle que você fala de ligar lá no Flexmi e  
**Luiz Morais:** Quantidade de chamada na biometria porque a gente precisa criar uma fit para isso.  
**Guilherme Malinski:** acompanhar.  
**Luiz Morais:** A gente vai criar junto dessa demanda uma próxima.  
**Guilherme Malinski:** A gente não tem feature flag ainda da da Unico.  
**Luiz Morais:** Não, a gente não tem esse controle. A gente vai precisar mais de um feature flag. precisar, né, consultar a quantidade feita e e confrontar com a config para poder virar para outro provedor de biometria. Só fit flag não é necessário nesse caso aí não é uma coisa complexa, mas eu queria só saber se você esse prazo aí que você tá dando, você vai colocar isso junto, se a gente já faz imediatamente isso, qual é a prioridade?  
**Guilherme Malinski:** Só para eu entender, eh, essa outra feiture flag é para controlar em quantidade, não em percentual.  
   
 

### 00:11:31

   
**Guilherme Malinski:** É  
**Luiz Morais:** Isso.  
**Guilherme Malinski:** isso,  
**Luiz Morais:** Consultar quantas biometrias foram feitas na única e quando chegar no limite configurado ela virá para a  
**Guilherme Malinski:** tá? Deixa eu só ver uma coisa aqui.  
**Luiz Morais:** lauda.  
**Guilherme Malinski:** Eu devo ter anotado alguma coisa em algum lugar aqui que a galera falou de uma estratégia paraa gente. Deixa eu só olhar onde eu anotei aqui ver uma  
**Luiz Morais:** Aí eu tô falando mais disso para ver essa questão de praça.  
**Guilherme Malinski:** coisa.  
**Luiz Morais:** Você vai esticar mais uns dizinhos e considerar isso daí ou vai  
**Guilherme Malinski:** É, não, aqui eu aqui eu considerei a entrega.  
**Luiz Morais:** considerar isso aí já é uma  
**Guilherme Malinski:** É, esse daqui eu considerei só a entrega da do desenvolvimento.  
**Luiz Morais:** melhoria.  
**Guilherme Malinski:** Esse acompanhamento que a gente vai fazer a ligada lá, eu não tinha pensado ainda, tá? Se ia ter que criar mais uma para esse volume de 8.000 ali,  
**Luiz Morais:** Boa. Acho que vale um é separado, né? Tipo para controlar limite de não sei o quê.  
**Guilherme Malinski:** mas  
**Luiz Morais:** Vamos lá. Talvez.  
   
 

### 00:12:25

   
**Luiz Morais:** Se não ficar esticando o época anterior, vai parecer que tá atrasado,  
**Guilherme Malinski:** tá. p\*\*\*, pior que é mais seguro mesmo, porque eu tô pensando aqui,  
**Luiz Morais:** né?  
**Guilherme Malinski:** a gente tinha falado na reunião rapidamente ontem ali, a gente ligava em 10, ia acompanhando, quando chegasse por volta de 7.000 biometrias, a gente desligava único e deixava tudo para ser, mas daí é um fluxo muito manual.  
**Luiz Morais:** Pior que pode ser no final de semana aí, pode bater no sábado e aí domingo estourar.  
**Guilherme Malinski:** É, é, você tem razão.  
**Gustavo Akira Uekita:** Так.  
**Guilherme Malinski:** E pensando que a gente quer tirar isso aqui da nossa mão e deixar mais com mais automatizado possível, é legal ter essa outra flag. Aí  
**Luiz Morais:** É, não é demorado.  
**Guilherme Malinski:** sim,  
**Luiz Morais:** A gente só cria uma config e aí consulta com cash para não alterar a performance e quando vê que bateu ele vira  
**Guilherme Malinski:** só serasa daí. Tá.  
**Luiz Morais:** automaticamente.  
**Guilherme Malinski:** Aí tem um ponto antes do querer falar que você quer falar rapidinho. Se a cerasa cair, a gente pode mandar para Único, por mais que se dê o limite, tá?  
   
 

### 00:13:30

   
**Gustavo Akira Uekita:** É isso que eu pergunto É assim, tipo, eh, se, tipo, chegou nos 8.000, a gente para tudo ou se a gente faz a troca  
**Luiz Morais:** Vou deixar um deixar uma reserva,  
**Gustavo Akira Uekita:** mesmo, é, é mesmo que a gente deixar a reserva vai estourar provavelmente se a gente virar,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** por exemplo, numa possível queda do Cerazo, a gente tem um volume bem considerável de biometriz. Eh, era mais nessa questão mesmo, tipo, ah, se por acaso o serasa cair e como a segunda solução de biometria veio como uma contingência também nesse caso ou  
**Luiz Morais:** É, deixa parado ou gasta além do limite  
**Gustavo Akira Uekita:** gastar no limite porque muda a  
**Guilherme Malinski:** Boa. Vai.  
**Gustavo Akira Uekita:** implementação.  
**Guilherme Malinski:** Perfeito. A gente vai gastar além do limite, tá? Se cair. Então, como que vai ser?  
**Luiz Morais:** Não.  
**Guilherme Malinski:** A gente vai ligar lá primeiro em 1%,  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** se eu não me engano, vai pegar alguns casinhos e desligar para fazer aquilo que a gente sempre fez lá com documentoscopia na nos SDC que a gente testou.  
   
 

### 00:14:27

   
**Guilherme Malinski:** Vai montar um relatóiozinho, passar uns números, a galera vai validar se tá legal ou não. Tá legal, a gente sobe para 10, deixa em 10%. Quando bater esses aí a gente vê se o 8.000 ele for muito certeiro por essa nova flag, a gente mantém 8.000. Se ele tiver uma margem de erros a gente pode deixar em sete para ter esses 1000 de erro ali, sem problema, tá? Mas enfim, a gente liga em 10, bateu 7.000 biometrias da Único, a gente desliga a flag que cria essa desafiante de Serasa e único. Vai passar tudo a mandar pra Serasa. Se a cerza cair, cai tudo paraa biometria da Único, considerando custos adicionais de consulta,  
**Gustavo Akira Uekita:** อ  
**Guilherme Malinski:** tá? Isso tem alinhamento lá com Vitinho já. E aí é mais uma provocação pra Serasa. Pô, Serasa tá caindo lá, tal, a gente tem que tentar resolver ou a gente aumenta o número aqui de quantidades na UN? Aí é uma provocação de negócio lá para eles darem uma olhada, tá?  
   
 

### 00:15:24

   
**Guilherme Malinski:** E então eu entendo que aqui realmente tem mais uma tarefa que é uma feature flag adicional para poder fazer o acompanhamento de requisição que a gente tá fazendo. Requisição, na verdade não, né? É requisição sim, de requisição que a gente tá fazendo da biometria além do percentual, né? Então 10% quantas estão sendo realizadas. Vai ter provavelmente mais uma aí que a trava. Bateu 7.000 Eu vou fazer a deriva tudo pra Cerasa e eu vou ter que mudar a implementação de quando a Cerasa cair, ele vai acionar ônico independente da trava. Eu enxerguei essas três aí. Aí não sei se tem mais alguma, mas depois a gente mapeia. Mas aí eu vou pegar, eu não sei se vale um épico só para ela. Eu acho que não. De repente eu crio uma spike aqui bem detalhado desses três pontos que a gente vai ter que criar. Depois eu revejo aqui a gravação. Tá gravando? Meu Deus do céu. Tá, tá gravando, tá gravando. Depois eu vejo daí. Eh, daí eu crio aqui a spike e aí eu estendo dessa mesma tarefa, tá?  
   
 

### 00:16:22

   
**Guilherme Malinski:** Eu acho que isso porque é o mesmo tema ainda, enfim. E aí eu acho que não precisa de mais uma separada aqui. Enfim, daí depois a gente só puxa a spike, depois eu pego um prazo com vocês e aí eu aumento aqui no no backlog, tá? A gente não vai saber agora. p\*\*\*, vou esticar aqui primeira semana de maio, só para ter um prazo legal aqui, tá? Beleza aí.  
**Luiz Morais:** Aí,  
**Guilherme Malinski:** Fala aí, meu querido.  
**Luiz Morais:** ainda nesse tema, nós já desenvolvemos para homologar e implantar uma solução que orquestra essa redundância, troca de seras único, etc. Eh, tá em algum desses balõezinhos aí ou você vai incluir essa questão da implantação dele?  
**Gustavo Akira Uekita:** Hum. Seria um orquestrador, tá? A questão do esquestrador,  
**Luiz Morais:** Isso.  
**Gustavo Akira Uekita:** na teoria, a gente poder estaria dentro da segunda entrega de documentoscopia também, né? Já que a gente teria que fazer algumas modificações, etc. É, de documentoscopia por causo.  
**Luiz Morais:** Mas na verdade ele é biometria, que a gente tá para  
   
 

### 00:17:37

   
**Gustavo Akira Uekita:** Ah, não. Sim, sim. Mas aqui a gente teria que fazer as modificações porque ele iria para documentoscopia também no futuro,  
**Luiz Morais:** biometria.  
**Gustavo Akira Uekita:** né? Hum.  
**Guilherme Malinski:** Tô tentando achar aqui. Eu lembro que isso aí tá mapeado, mas eu não lembro onde eu deixei. Pera aí.  
**Gustavo Akira Uekita:** Yeah.  
**Guilherme Malinski:** Solução adicional de  
**Luiz Morais:** Então tá implementado de biometria, implementado, testado até produção de biometria,  
**Guilherme Malinski:** documentação.  
**Luiz Morais:** falta implantar de biometria e desenvolver uma adequaçãozinha para documentos.  
**Guilherme Malinski:** Achei aqui o eh, solução de orquestração entre provedores é esse, né?  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** Tá. É, então eu achei que esse aqui tava até pronto, tá? porque ele tá com todas as tarefas prontas aqui que estão dentro dele. Ó, vou compartilhar a tela só para  
**Luiz Morais:** É de biometria, tá pronto até testado em produção. Só falta falta para rodar mesmo que a única não tava  
**Guilherme Malinski:** ter  
**Luiz Morais:** liberado.  
**Gustavo Akira Uekita:** É porque não tinha por tá desligado, porque se não tinha um concorrente também.  
   
 

### 00:18:43

   
**Luiz Morais:** É esperando  
**Gustavo Akira Uekita:** A gente orquest a gente orquestrar um nada basicamente,  
**Luiz Morais:** a  
**Gustavo Akira Uekita:** né? Porque não tem o que fazer change.  
**Guilherme Malinski:** desenvolvimento a mais aqui. Mas o que que a gente tá comentando?  
**Luiz Morais:** bibliometria não  
**Guilherme Malinski:** Aí para documentoscopia teria que ter um outro desse.  
**Gustavo Akira Uekita:** Não,  
**Luiz Morais:** é isso.  
**Guilherme Malinski:** É  
**Luiz Morais:** Você vai colocar isso,  
**Gustavo Akira Uekita:** é sim.  
**Guilherme Malinski:** isso.  
**Gustavo Akira Uekita:** ou ou ia absorver é um dos dois,  
**Luiz Morais:** vai mapear isso daí.  
**Gustavo Akira Uekita:** ou a gente ia absorver também no épico de da solução.  
**Luiz Morais:** Isso. Como ficaria mapeado isso aí no esses balõezinhos aí? Vai ficar junto de desses outros ou vai ter uma barra?  
**Guilherme Malinski:** É, eu eu contemplaria o orquestrador dentro da solução adicional de biometria da Ô também. Eu não sei se vale a pena quebrar aqui, sabe? Aqui eu tento trazer o macro que é que é só pra galera entender,  
**Luiz Morais:** Pronto.  
**Guilherme Malinski:** sabe? Aqui porque se eu for detalhar muito aqui vai ficar muita coisa, talvez, sabe?  
   
 

### 00:19:40

   
**Guilherme Malinski:** Mas eu não acho,  
**Luiz Morais:** Perfeito.  
**Guilherme Malinski:** não sei se é ruim, sabe? É porque já tá pronto, aí não tem o que colocar aqui, entendeu? Tá,  
**Gustavo Akira Uekita:** Так.  
**Guilherme Malinski:** mas enfim, eu vou colocar entre parênteses aqui com o orquestrador provedor. Só para eu detalhar lá que a gente também fez isso para caso um K ele chame o outro aqui, isso aconteça também. Beleza? Aí aqui depois eu vou criar spike lá pra gente poder adicionar mais uma flagure flag para acompanhar as requisições da Únicol, fazer o ajuste lá também de trava quando chegar no limite máximo e o ajuste para quando a cerasa cair ele poder acionar o único independente se já excedeu ou não o máximo permitido lá. Beleza? E aí tudo contém aqui dentro já. E aí a gente pode ligar esse orquestrador aqui quando a gente conseguir ligar a biometria em produção, tá? A da icou, nem rodou ela ainda, a gente não precisa deixar ela aqui. Eu deixo anotada só para não esquecer que também é legal. Beleza. Aí, galera, a gente vai ter aqui, ajustar para cá, a gente vai colocando na frente.  
   
 

### 00:20:54

   
**Guilherme Malinski:** A gente vai ter migrar os componentes aqui para widgets, que é uma coisa que a gente já puxou. Coloquei que a gente puxou aqui mais ou menos na primeira semana aqui, tá? dessa semana, porque nas outras semanas o Luiz estava tocando outros itens ali.  
**Gustavo Akira Uekita:** อ  
**Guilherme Malinski:** E aí aqui consiste no na spike que a gente ainda tá fazendo para descobrir o que que tem que ajustar e também os ajustes, tá? Eu tô considerando duas semanas aqui, se terminar antes eu só diminuo o tamanho aqui também, tá? Provavelmente não não deva ser tudo isso, mas se for já tá contabilizado aqui. Feito essa, a gente consegue já puxar a criação das telas aqui de residência. e a criação das telas, que esse aqui vai vir depois. Calma aí, esse vem depois, porque eu vou conseguir fazer a inclusão do fornecedor adicional de documentoscopia, que tem alguns ajustes que o Akira depois respondeu ali que a gente ainda ia ter que fazer, que é o de document app, um outro negócio lá também, certo? Então, depois de migrar os componentes para edits, ele é um blocker esse daqui ou Akira ou não? Esse  
**Gustavo Akira Uekita:** Ah, na verdade ele ele pra tela em si, ele não é um blocker por causa que a tela vai usar o o put direto lá,  
   
 

### 00:22:05

   
**Guilherme Malinski:** aqui.  
**Gustavo Akira Uekita:** não vai ter nenhum bloqueio pra tela em si, ele só vai ser um bloqueio pra gente testar o fluxo inteiro, né? Então, por exemplo, se eu for querer testar o fluxo inteiro pela tela, não vai dar, porque ainda o pack não vai tá pronto. Mas ele não é um blockcha para telas,  
**Guilherme Malinski:** Tá.  
**Gustavo Akira Uekita:** não.  
**Guilherme Malinski:** Então eu posso em paralelo que eu tô migrando os componentes para eu ir se eu ir puxando aqui essas esses ajustes que precisa para finalizar a implementação da certa em documentoscopia.  
**Gustavo Akira Uekita:** Sim,  
**Guilherme Malinski:** Beleza?  
**Gustavo Akira Uekita:** tem problema.  
**Guilherme Malinski:** Tá,  
**Erika Miwa Takahama:** Uma dúvida,  
**Guilherme Malinski:** pode  
**Erika Miwa Takahama:** não é a mesma coisa esse inclusão do fornecedor no cenário de documentoscopia e criação das telas de documentoscopia,  
**Guilherme Malinski:** falar.  
**Erika Miwa Takahama:** certo?  
**Guilherme Malinski:** Não, eu tô uma separada.  
**Erika Miwa Takahama:** É tipo é o back, é o back, o front.  
**Guilherme Malinski:** É isso.  
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** Isso.  
**Erika Miwa Takahama:** tá.  
**Gustavo Akira Uekita:** a inclusão do fornecedor adicional da documentoscopia, ele essa parte anterior aqui, essa parte que vi antes, é o backend.  
   
 

### 00:23:08

   
**Gustavo Akira Uekita:** Tem algumas modificações que a gente vai ter que fazer, principalmente em relação ao orquestrador, como o Luiz falou, a gente tem que fazer algumas alterações no de como a gente também faz a escolha de provedor dentro de documentoscopia, mas aí na criação das telas em si vai ser aí vai ter a parte documentoscopia adicional SDK, etc.  
**Luiz Morais:** Se for tocar em paralelo esse daí, ah, a a solução adicional é bom dar uma olhada nas dependências, viu? Porque a do monorreto tem algumas versões que são maiores. Dá uma consultada lá para alguma é  
**Guilherme Malinski:** Dependência. Qual dependência?  
**Luiz Morais:** o react mesmo lá no monorret é é uma é uma versão maior, é esse tipo de coisa.  
**Gustavo Akira Uekita:** que é uma versão maior, mas como a gente não usa nada muito específico, acho que não vai ter tanto problema.  
**Guilherme Malinski:** อ  
**Luiz Morais:** Sei que não nada não, só consultar mesmo para não ter retrabalho.  
**Gustavo Akira Uekita:** Ah, não. Mas bem provável que a gente não tenha tanto problema não.  
**Guilherme Malinski:** aqui é o por agora já orquestrador também. Então aqui além dos ajustes que a gente tem que fazer para incluir a solução adicional,  
**Thiago Lobo Da Silva:** О.  
   
 

### 00:24:22

   
**Guilherme Malinski:** vai ter também o orquestrador aqui de provedor que a gente vai fazer. Beleza? Considerei aqui duas semanas também. Aí a gente depois de um de um refinamento em cima do spike ali, a gente vai passando as datas só para eu ir ajustando aqui. Beleza? Enquanto isso, a gente vai tá fazendo a migração dos componentes de biometria e documentoscopia para wids, pra gente poder destravar a criação das telas residência. destravando as finalizando aqui a a migração, a gente pode puxar o de residência. E aí eu pensei em tentar paralelizar isso aqui também, mas aí a gente pode ver juntos, tá? Das criações das telas aqui de documentoscopiada, certo? Enquanto isso, tá? Mas aí a gente vê, se a gente precisar terminar esse backend todo aqui primeiro, a gente espera para criar as telas aqui. Aí, não sei o que que vocês acham melhor aqui.  
**Luiz Morais:** Seria legal eh fazer adiantar o spike junto e deixar os dois backlogs aí para que  
**Thiago Lobo Da Silva:** Ah.  
**Luiz Morais:** fique o backlog cheio.  
**Gustavo Akira Uekita:** e puxando.  
**Luiz Morais:** Porque, por exemplo, quando tem uma pessoa, é, por exemplo, quando tem uma pessoa no spike, eu pego um spike, o spike é um pouco mais complexo e aí cria outras telas.  
   
 

### 00:25:31

   
**Luiz Morais:** Eh, muitas vezes entra dois devs no outro spike e aí já consuma o backlog inteiro e um dev fica meio por fora daquilo, não é muito legal. Então, a gente puder fazer os spikes junto, gerar o backlog junto, depois colocar todos os dois ou três backlogs, fica eh melhor paraa interação de equipe. Eles devem dividirem as tarefas e todo mundo ficar por dentro.  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** Por exemplo, o Spike da aquele que já fizemos da CAF, eu tava terminando o orquestrador, aí quando fui puxar o da CAF, o pessoal já tinha tirado tudo. Eu também fiz o da car, fiz o do orquestrador bem rápido e a maioria foi eu que fiz. Aí seria bom a gente evitar esse efeito, principalmente agora na época da IA que tem um troput  
**Guilherme Malinski:** Tá? Então,  
**Luiz Morais:** maior.  
**Guilherme Malinski:** a gente não gosta de paralelizar tantas coisas separadas aqui para todo mundo tá dentro do mesmo contexto.  
**Luiz Morais:** Na verdade, seria bom tentar planejar que os spikes fossem paralelizados e as execuções fossem paralelizadas para não ter tipo um spike paralelo com a  
**Gustavo Akira Uekita:** É, é,  
**Luiz Morais:** execução.  
**Gustavo Akira Uekita:** é mais uma questão de o Luiz tá falando de a gente fazer todo o planejamento primeiro, fazer todas as atividades, colocar todas as atividades no backlog, aí todo mundo tem o contexto de tudo e a gente poder aí a gente toca paralelo tudo quase por causa  
   
 

### 00:26:41

   
**Luiz Morais:** Isso  
**Gustavo Akira Uekita:** que são atividades que provavelmente não vão ser tão interligados, né? a gente não vai ter tanta dependência, principalmente das criações das telas, as criação das telas de documentoscopia, criação das telas de residência, vão ser coisas bem separadas na teoria. Então eu concordo, eu  
**Luiz Morais:** só um último adendo. É, seria ideal sim a gente paralelizar em duas ou três demandas,  
**Gustavo Akira Uekita:** acho.  
**Luiz Morais:** só que a gente paralelizar tanto planejamento quanto execução, evitar o desencaste, tipo assim, planejando uma coisa, executando outra, porque senão, eh, deves podem não executar, um planejar e não executar, outro executar e não planejar e ficar um pouco desinformado.  
**Gustavo Akira Uekita:** a gente teria que ficar passando, repassando conhecimento,  
**Luiz Morais:** no contexto,  
**Gustavo Akira Uekita:** repassando contexto.  
**Luiz Morais:** entendeu?  
**Guilherme Malinski:** Então é um puxar,  
**Luiz Morais:** Então é bom, por exemplo, um futuro,  
**Guilherme Malinski:** ele terminar até o fim.  
**Gustavo Akira Uekita:** Что?  
**Luiz Morais:** peg,  
**Guilherme Malinski:** É  
**Luiz Morais:** eu pego um spike, a Kira pega outro spike, talvez o Thiago pega outro spike e a gente gera o backlog todo,  
**Guilherme Malinski:** isso.  
   
 

### 00:27:42

   
**Luiz Morais:** depois a gente refina junto e agora tem três demandas pra gente executar. Aí a gente executa as três, pode ser em paralelo, mas aí um vai puxando um, vai puxando o outro e todo mundo, todos os três devs ficam com contexto de todas as três demandas.  
**Guilherme Malinski:** Tá? E aí, como que isso reflete aqui no no roadmap para eu desenhar?  
**Luiz Morais:** Eu  
**Guilherme Malinski:** Não sei se eu entendi, tipo, eu entendi que cada um vai puxar uma spike, mas como que eu detalho isso daqui aqui? Aqui é mais a engrenagem do time, aí não tem  
**Luiz Morais:** acho que é mais na hora que for executar.  
**Guilherme Malinski:** problema.  
**Luiz Morais:** É mais um acordo pra gente na hora que a gente for executar, né?  
**Guilherme Malinski:** Isso a hora que for executar não tem problema, sabe? Eu acho que aqui é a engrenagem do time,  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** Boa.  
**Guilherme Malinski:** a gente pode fazer como que a gente mais gosta aqui, tá?  
**Luiz Morais:** Perfeito.  
**Guilherme Malinski:** Mas aqui eu preciso tentar só exemplificar como que a gente quer fazer para saber em que momento as coisas vão começar a sair, tá?  
**Luiz Morais:** Eu acho que tá bom assim, né?  
**Gustavo Akira Uekita:** também não vejo distorção não.  
   
 

### 00:28:34

   
**Gustavo Akira Uekita:** Para mim tá tudo certinho.  
**Guilherme Malinski:** Tá não, tranquilo aí no board, sem problema, tá galera? Do jeito que vocês preferirem, fizer per, do jeito que vocês mais gostam aí, pode mandar bala, tá? Aqui é só paraa galera quando me perguntar, p\*\*\*, quando que sai a tela de residência? Eu consigo mais ou menos dar um prazo aqui, tá? Conforme a gente for se alinhando aqui, tem um world map, né, até o fim do ano, tal, aí eu já consigo, a gente já consegue ter uma previsibilidade maior dentro das datas aqui. Ainda não tô me comprometendo porque eu não sei, né? Então não sei, não tem noção das coisas, tá?  
**Luiz Morais:** Bom, não é bom fechar prazo em Spike ainda.  
**Guilherme Malinski:** Mas isso e aí como a gente não tem nada refinado  
**Luiz Morais:** Bom, já no refinamento.  
**Guilherme Malinski:** pro mês que vem, a gente tá refinando agora e puxando agora, é ruim fazer isso, né? Então, mas conforme os meses vão passando ali, a gente vai conseguir fazer isso até paraa gente ficar tranquilo, né? Então, a gente estudar a coisa do futuro e não do que a gente quer puxar agora, se não ficar muito corrido, tá?  
   
 

### 00:29:26

   
**Guilherme Malinski:** Então, por isso que eu nem tô me pegando muito aqui na nas datas, tá? Mas enfim, boa. Depois das telas de residência viria mexendo minha grade aqui. Depois das telas de residência viria a tela de renda pra gente criar. E aí aqui eu até detalhei na de residência, é legal a gente construir ela de uma forma que a gente, isso já vai ser assim, mas eu só detalhei lá, quando a gente migra pro mono ela é toda parametrizável, a gente pode trocar o que quiser. A de renda, ela vai ser quase a mesma estrutura, ela vai mudar um pouco, porque a de renda CLT é uma instrução de qual documento enviar, o tipo, o até a orientação ali de como que ele envia pra renda também do do cara que ele não é CLT, né? ele tem uma renda variável ali, então ele pode mandar um extrato da Uber, ele pode mandar, sei lá, um extrato de aluguel que ele tem, alguma coisa que ele faça por fora de autônomo ali para comprovar essa renda. Então vai mudar pouca coisa da estrutura da tela de residência que a gente já criou, prazo de renda também, tá? Então aqui eu coloquei um prazo de duas semanas também, pode ser que seja até menos conforme a gente tem as telas criadas lá, mas é só para detalhar aqui também, beleza?  
   
 

### 00:30:34

   
**Guilherme Malinski:** E aí no meio desse processo rolando aqui dessas telas aqui que a gente tá fazendo de documentoscopia, residência e renda, teria o nosso amigo backoffice aqui, que daí eu tentaria puxar ele mais ou menos perto do fim dessas duas aqui. E o que que é? Acho que vocês já sabem, né? Mas cada time vai ter que criar o seu cantinho lá no novo backoffice, o portal de operações, para que os analistas de formalização num primeiro momento consigam tomar algumas ações com esses documentos. Então, pensando em documento de identidade, o analista tem que saber se ele tá aprovado ou se ele precisa reenviar um novo pro cliente de acordo com o que a política decidiu. No zone eu posso pedir de novo. Se ele tá recusado por fraude, tem que avisar lá no no backoffice que tá recusado. Enfim, a gente tem que detalhar isso daí. Eu tô com muita dúvida ainda do backofice. Eu falei isso na semana passada lá. A Érica, até até a Ra e a Érica comentaram que elas também estão refinando algumas coisas ali de como vai funcionar,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** vai ter muita feature, mas enfim.  
   
 

### 00:31:40

   
**Guilherme Malinski:** Aí eu eu vou tentar trazer isso daqui até a primeira até a segunda semana de maio ali para vai ficar meio em cima do prazo, mas pra gente tentar puxar ali na W3 de maio pra gente começar a fazer o nosso cantinho lá já, tá? Porque tem muita discussão rolando, mas vou tentar trazer isso antes ainda pra gente começar a refinar, tá? E aí depois eu mando no nosso canal, só para quem quiser dar uma olhada de como tá ficando lá de todo mundo, depois eu mando também. Aí eu peço a ajuda de vocês nesse meio período para ir construindo também, tá? Vocês que t mais visão do fluxo, como que acontece refluxo em até em consignado mesmo, sabe? Para pensar junto aqui, tá? E aí acabou por enquanto. Beleza? Aí eu tô fazendo um planejamento aqui de acordo com o que a Miriam tinha deixado lá no Miro de algumas coisas que a gente podia puxar durante esse ano todo. Algumas a gente não vai fazer porque meio que aconteceu, mano. Você vai veric, eu tô falando zoando, mas eu acho que é verdade. Não vai dar nem duas semanas de desenvolvimento, vai acabar tudo desse backlog aqui, mano.  
   
 

### 00:32:40

   
**Guilherme Malinski:** Você vai ver só que loucura. Então, galera, pelo amor de Deus, é das o horário de trampo é das 9 às 6. Passou disso, vamos descansar, tá? Pelo amor de Deus, vocês acabar com esse backlog,  
**Luiz Morais:** Aquí queria trabalhar nas férias  
**Guilherme Malinski:** mano, eu tô f\*\*\*\*\*,  
**Luiz Morais:** aí.  
**Guilherme Malinski:** mano. Se fizer mais coisa aqui, eu tô f\*\*\*\*\*, pô. Como que eu vou trazer coisa aqui? Vamos de boa. Ah,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** vamos continuar documentando lá no Confuên. Já sei que isso aí nem precisa pedir que vocês já fazem isso. Então, documentar toda a integração, jornada que a gente já faça aqui. Mas vamos de boa, sem sem pressa aqui, pelo amor de Deus. Nunca eu pensei que eu pedi calma para um time, cara. Pelo amor de Deus, são muito rápidos, tá bom? Aqui é o que tem para agora planejado, tá? Isso em alinhamento com auto pra gente fazer. E aí eu vou tentar estruturar aqui, vou tentar, não vou ter que estruturar alguma coisa pra gente ir puxando aqui no próximo quarter já no final de junho ali, pra gente já ter outras coisas para fazer, tá bom?  
   
 

### 00:33:34

   
**Guilherme Malinski:** E aí, enfim, algumas coisas que a Miriam trouxe, elas já caíram. Então, tipo, centralizar todos os documentos em docum, isso meio que a BU de seguro já tá fazendo, auto já tá fazendo, então meio que muita coisa já tá certa, que é o que a gente acabou de, eu abri uma trad ali também com com a galera, mas enfim, vai faltar pouca coisa aqui no geral e aí eu vou pensar em outra pitcher, alguma coisa nova,  
**Luiz Morais:** E aí, pra gente fazer com OCR,  
**Guilherme Malinski:** tá?  
**Luiz Morais:** com IA aí  
**Gustavo Akira Uekita:** Nossa senhora. Ah, aí vai vir as ideias que a gente a gente gosta que é usar recognition.  
**Luiz Morais:** desenvolver a gente para fazer CR coisa  
**Guilherme Malinski:** Não. E isso aí, ó, é legal, tá?  
**Luiz Morais:** aí.  
**Guilherme Malinski:** A gente falar. Sim, isso é muito legal da gente falar, tá? Se a gente aí, por isso que eu vou precisar muito da ajuda de vocês. Eu tô estruturando com o que tem de acordo com o nosso confluência. Eu tô botando o Cláudio para trampar um pouco para ele tentar me ajudar a fazer alguma pesquisa de mercado. Tô pegando alguns benchmarks ali com ele também pra gente pensar em alguma coisa nova para fazer.  
   
 

### 00:34:27

   
**Guilherme Malinski:** E daí eu vou vou provavelmente na próxima planning ali da semana que vem, agora que a gente já passou as tarefas, a gente já discuta um pouco mais dos do futuro aqui do time, tá? Eu peguei aqueles objetivos que a gente montou com o Henrique, tentei pensar um pouco em cima daquilo ali, do que que a gente quer com esse time, com esse squad aqui. Já tô chamando a galera da Creditas, né, para conversar também do que que eles esperam da gente, se é pedir um documento e validar automaticamente ou é pedir mais, sabe? Então tem essas discussões ao contrário,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** né, pô? Hoje eu já isento 64% em alta de residência e renda. Por enquanto eu preciso coletar renda e residência ainda. Mas qual que é o futuro? É eu continuar pedindo?  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** Na verdade não, né? Continuar isentando mais de pedir. Aí tem outras soluções. Tem geolocalização, por exemplo, abri meu arquivo do gover. A primeira coisa que ele pediu era para coisar minha localização aqui. Não sei para quê, mas eu aceitei, né?  
   
 

### 00:35:20

   
**Guilherme Malinski:** É que eles querem mandar um presente  
**Luiz Morais:** Eles detectam quando você acessa de um lugar diferente,  
**Guilherme Malinski:** aqui.  
**Luiz Morais:** aí já gera um alerta.  
**Guilherme Malinski:** É, então e isso pode ser legal pra residência, por exemplo. Se o cara liberar lá acesso à localização pelo aplicativo, a gente já consegue tentar bater se o que ele informou no lead tá batendo mais ou menos com o que ele me informou,  
**Luiz Morais:** Outra  
**Guilherme Malinski:** sabe? Com o que eu achei da localização. Tipo, é várias coisas.  
**Luiz Morais:** outra coisa, talvez, Guia, a gente tentar automatizar ainda mais alguma coisa que caia pr pra análise mais manual, né? tentar pegar alguma coisa aqui ainda, manual,  
**Gustavo Akira Uekita:** Yeah.  
**Luiz Morais:** envolvendo documento, geometria e ver quais são os motivos para ver se é de repente qualidade de da da documentoscopia ou algum approve que alguém tem que dar manualmente, se a gente consegue automatizar mais,  
**Guilherme Malinski:** Uhum. Isso aí.  
**Luiz Morais:** né?  
**Guilherme Malinski:** Perfeito. Isso aí muita coisa tá na política já tá tipo assim, dessas decisões, tá?  
**Gustavo Akira Uekita:** Sì.  
**Guilherme Malinski:** Mas daí com certeza dá pra gente olhar para elas e ver se aqui a gente já consegue ajustar alguma coisa, facilitar.  
   
 

### 00:36:16

   
**Luiz Morais:** é, ou até mesmo já gerar alguma coisa que vai acelerar a decisão de pessoal que vai dar approve de grayone. Talvez tem muita coisa que a gente possa ajudar a deixar o a esteira mais rápida, né?  
**Guilherme Malinski:** Não.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Principalmente com OCR,  
**Gustavo Akira Uekita:** quer aproveitar documento também é uma é uma ideia bem  
**Luiz Morais:** né? Aproveitar documentos,  
**Gustavo Akira Uekita:** interessante.  
**Luiz Morais:** pegar o OCR e ajudar a preencher formulários,  
**Gustavo Akira Uekita:** data,  
**Luiz Morais:** ajudar. É, tem  
**Gustavo Akira Uekita:** dados. É, tinha uma iniciativa de a gente ajudar o pessoal de benefícios lá na tela de comprovante rede e não comprovante não,  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** a tela de RG que a gente preenchia dados.  
**Guilherme Malinski:** para reaproveitar.  
**Gustavo Akira Uekita:** É, para preencher dado com o CR. tinha tinha essa iniciativa,  
**Luiz Morais:** Preencher formular e gerar pré-análise  
**Gustavo Akira Uekita:** mas isso daí se perdeu  
**Luiz Morais:** para pessoal do GR. já gerar pré-análise. A gente pode,  
**Gustavo Akira Uekita:** tempo.  
**Luiz Morais:** de repente criar uma solução de ar que vai analisar o OCR e gerar uma pré-análise pro pessoal do Grezone só aprovar ou recusar e acelerar o tempo que eles faziam três, fazer uma, né?  
   
 

### 00:37:12

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Pô, tem que fazer uma fazer  
**Gustavo Akira Uekita:** Coisas interessantes pro backofice, né, no geral.  
**Guilherme Malinski:** E aí tem um ponto muito importante até pra gente mudar.  
**Luiz Morais:** três.  
**Guilherme Malinski:** Udar um pouco da mentalidade. A ideia não é nem pensar que vai ter um analista lá também, tá? Eles querem automatizar tudo com IA. Eu não tô contando isso para ninguém, não fala para ninguém, né? Porque a galera de formalização vai ficar doido. Mas a ideia é a gente automatizar tudo que dá para não precisar nem do analista de formalização,  
**Luiz Morais:** Eh, a gente poderia documentoscopia já ter um um agentezinho que já faz a  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** tá?  
**Luiz Morais:** análise,  
**Guilherme Malinski:** Exatamente. É isso aí.  
**Luiz Morais:** inicialmente pré-análise para só ser aprovada e futuramente automatizado,  
**Guilherme Malinski:** reenviar automaticamente.  
**Luiz Morais:** né?  
**Guilherme Malinski:** Isso caiu num zone lá,  
**Luiz Morais:** Automatizado mesmo que é um pateline vai num pateline de agente  
**Guilherme Malinski:** por exemplo. Pô, não preciso de um analista isso,  
   
 

### 00:37:59

   
**Luiz Morais:** lá.  
**Guilherme Malinski:** não precisa de um analista apertar para reenviar, já reenvia automático, sabe? Já tem é bem isso,  
**Gustavo Akira Uekita:** Sim.  
**Guilherme Malinski:** sabe? E aí eu meti o louco aqui dessa geolocalização, porque eu vi lá que que alguns alguns lugares fazem isso,  
**Luiz Morais:** Угуm.  
**Guilherme Malinski:** mas a gente consegue fazer isso?  
**Gustavo Akira Uekita:** Assim, a gente tinha a iniciativa de fazer um score de device antigamente. Eu não sei se ainda isso existe, mas eh seria com já localização, seria com alguns critérios do device do próprio cliente. Isso faz com que a gente também tenha mais segurança em algumas coisas e até possa dar alguns bypass em relação às nossas verificações, principalmente em relação a, por exemplo,  
**Guilherme Malinski:** Tá,  
**Gustavo Akira Uekita:** sei lá, biometria, por causa que o device é o mesmo, a gente tem uma certa segurança adicional.  
**Guilherme Malinski:** tá bom. Porque, cara, isso daqui ele possibilita isentar ainda mais de residência, sabe? Que é o próximo passo ali da gente. Aí os casos que eu não consegui isentar, que o cara recusou, eu não posso, não preciso dar um blocker para ele, entendeu?  
   
 

### 00:38:56

   
**Guilherme Malinski:** Eu deixo ele seguir na esteira, ele vai ter que mandar uma foto do documento caso ele não seja isento, entendeu? Então pode ser uma solução bem apartada que a galera chame aqui pra gente para executar e ela tem uma função muito importante ali para executar no fluxo, né? Então, quer validar se o endereço que ele me enviou lá em Acquisition, ele é o mesmo endereço que eu capturei pela geolocalização, ou pelo menos tem o mesmo CP, alguma coisa do tipo, sabe? O CP ele muda,  
**Luiz Morais:** Se o cara tiver,  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** cara tiver em São Paulo pedindo um empréstimo para uma residência de Salvador,  
**Guilherme Malinski:** mas  
**Luiz Morais:** aí já é estranho.  
**Gustavo Akira Uekita:** é meio estranho.  
**Guilherme Malinski:** isso é isso aí, perfeito. Sabe isso daí entra muito de encontro com o time aqui, né, que é um time de prevenção, a fraude, enfim, isso aí já é muito legal, pô. E e foi o Cláudio que me falou essa parada, mano. E aí eu vi que tem aí eu vi hoje com a Erica, quando eu tava abrindo o gob que ele pediu minha localização, aí eu pensei, p\*\*\*, deve tá acontecendo alguma parada aqui por trás.  
   
 

### 00:39:48

   
**Guilherme Malinski:** E quando eu acessei o Mercado Livre lá pelo computador, ele também fica pedindo, mano. Tanto que eu não consigo comprar pelo Mercado Li, que tem que fazer biometria e eu não tenho webcam aqui em cima. Deixa eu fazer. Mas enfim, só para detalhar aí aqui.  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** Depois eu passo com vocês, tá?  
**Erika Miwa Takahama:** Só um ponto ali,  
**Guilherme Malinski:** Quer falar?  
**Erika Miwa Takahama:** eh, vistoria a gente pede geolocalização, tá? Acho que tem que ver como que a gente faria isso. Tipo, o usuário que pede vistoria, faria vistoria geolocalização. Ah, e aqui ou não? Enfim, só pra gente combinar essas coisas com os componentes.  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** O que o que seria essa essa vistoria?  
**Erika Miwa Takahama:** É a defim.  
**Guilherme Malinski:** Tem que mandar a foto do carro.  
**Erika Miwa Takahama:** É mandar foto do carro.  
**Thiago Lobo Da Silva:** A gente vai,  
**Erika Miwa Takahama:** Não, não é aqui.  
**Thiago Lobo Da Silva:** a ideia é implementar aqui.  
**Erika Miwa Takahama:** É no no na equipe de usern.  
   
 

### 00:40:36

   
**Thiago Lobo Da Silva:** Legal.  
**Erika Miwa Takahama:** A gente já tá fazendo lá.  
**Thiago Lobo Da Silva:** Vai deixar dear terceiro ou vai implementar o  
**Gustavo Akira Uekita:** M.  
**Erika Miwa Takahama:** Vai implementar o terceiro,  
**Thiago Lobo Da Silva:** terceiro?  
**Erika Miwa Takahama:** infelizmente.  
**Guilherme Malinski:** Infelizmente não deu pra gente quear nossas telas, então tá  
**Erika Miwa Takahama:** Não, não tava valendo a pena.  
**Guilherme Malinski:** bom.  
**Erika Miwa Takahama:** E a gente tá falando com outro fornecedor, a Nimblu. E aí se entrar no blo vai ser melhor para todo mundo assim, porque eles fazem análise por IA, então vai ser tudo automatizado.  
**Guilherme Malinski:** análise do laudo, né, da vistoria, né? Tá  
**Erika Miwa Takahama:** Exato.  
**Thiago Lobo Da Silva:** Qual que é o fornecedor hoje mesmo?  
**Guilherme Malinski:** bom.  
**Erika Miwa Takahama:** Autovish e Planetum. Em autofim a gente usava Autovish,  
**Thiago Lobo Da Silva:** Planet.  
**Erika Miwa Takahama:** né? Eh, Planetum e Autoquity.  
**Guilherme Malinski:** Se eu não me engano, só uma dessas que concordou da gente construir nossas telas, né? A outra não, né? Foi isso.  
   
 

### 00:41:17

   
**Erika Miwa Takahama:** Na verdade, nenhuma das duas deixa. Na verdade,  
**Guilherme Malinski:** Ô  
**Erika Miwa Takahama:** não, só a Nimblo tem a PI. E aí eles conseguiriam só receber as imagens pela gente,  
**Guilherme Malinski:** louco.  
**Erika Miwa Takahama:** assim, a Planeton e a Autovish falaram que teria como fazer que nem Frame. Terrível.  
**Guilherme Malinski:** Eh, essa geolocalização é do qu, ô Érica, o Lucas sabe, né? Qualquer coisa eu chamo ele lá.  
**Erika Miwa Takahama:** Aham. É, mas o ao iniciar o processo, tanto na Ponetum e Autovish, eles pedem geolocalização para confirmar mesmo o local que a pessoa tirou aquela foto, né, para ver se tá no endereço mais ou menos certo  
**Gustavo Akira Uekita:** Hum,  
**Erika Miwa Takahama:** ali.  
**Gustavo Akira Uekita:** acho que vai dar para reaproveitar a mesma permissão, caso seja na mesma esteira. Então acho,  
**Luiz Morais:** Hã.  
**Erika Miwa Takahama:** Acho que sim.  
**Gustavo Akira Uekita:** então tipo, não acho que não vai precisar pedir duas vezes caso  
**Erika Miwa Takahama:** Só que é é  
**Luiz Morais:** deve ficar no cadastro lá de E aí a gente pode até de repente quando tiver fazendo uma  
   
 

### 00:42:07

   
**Gustavo Akira Uekita:** ele  
**Erika Miwa Takahama:** é  
**Luiz Morais:** biometria, a gente vê se ele não tá em outro lugar muito distante.  
**Gustavo Akira Uekita:** se  
**Luiz Morais:** Essa informação ela pode ser  
**Erika Miwa Takahama:** que tem que ver como que vai ser,  
**Luiz Morais:** cruzada.  
**Erika Miwa Takahama:** porque quem mantém toda essa informação é os fornecedores, né? E aí se a gente for pensar numa esteira, é normal que tenha vistoria e outros componentes, vistoria provavelmente vai ser o último passo antes do contrato. E aí então a gente vai ter que recolher em outros lugares, em outros momentos,  
**Luiz Morais:** É,  
**Erika Miwa Takahama:** sei lá, na na documentoscopia ou no enfim, outros momentos. E aí eu acho que não sei se tem como a gente reaproveitar na vistoria, porque é do  
**Luiz Morais:** vou passar aqui. Não vai ter ainda,  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** fornecedor.  
**Luiz Morais:** né?  
**Guilherme Malinski:** Ah, é do fornecedor.  
**Gustavo Akira Uekita:** provavel.  
**Guilherme Malinski:** Então a gente não deve captar nenhuma nenhuma.  
**Erika Miwa Takahama:** É do fornecedor.  
**Luiz Morais:** Tem ainda mais no final da esteira, né?  
**Erika Miwa Takahama:** É.  
**Guilherme Malinski:** É, não, não vai.  
   
 

### 00:43:00

   
**Erika Miwa Takahama:** Boa noite,  
**Guilherme Malinski:** A gente vai ter que fazer a nossa pensando aqui. Tá bom. Não. Beleza.  
**Luiz Morais:** Não,  
**Guilherme Malinski:** E aí tem o caso também de buscar a informação da  
**Luiz Morais:** é tranquila de tá grátis.  
**Guilherme Malinski:** geolocalização.  
**Luiz Morais:** Os plugins ele já pega automaticamente. A gente basicamente pede a ele, né? Não, tranquilo.  
**Guilherme Malinski:** É que tem um ponto, o cara ele pode ser isento de vistoria, mas ele tem que mandar residência. E  
**Luiz Morais:** É, aí é bom verificar a localização para ajudar a ser mais um um componente de validação  
**Guilherme Malinski:** aí,  
**Luiz Morais:** do da da da documentoscopia, né, para você tá enviando pro local próximo da residência, você não tem característica de fraude.  
**Gustavo Akira Uekita:** Sì.  
**Guilherme Malinski:** Top. Então, beleza. Tá bom. Aqui eu eu peguei um material muito legal que eu gostei, tá? daqui que é como cada componente eles se enquadram nos produtos em geral que a gente tem aqui, tá? Então, p\*\*\*, esse material aqui é muito legal que a galera de produto modernização tá fazendo e eu vou começar a trazer ele atualizado para cá, tá?  
   
 

### 00:44:07

   
**Guilherme Malinski:** Então, por exemplo, persons a gente tem de forma parcial aqui em alto, porque tem fluxo que a gente não salva todas as informações do cliente lá ainda, tipo a maioria aqui, né? asset também, application, document, document acho que principalmente a esteira antiga, a gente não sabe muita coisa aqui, né? Enfim, até de fluxo de biometria, acho que muita coisa. Biometria, o fluxo aqui tá completo, né? A gente em toda a esteira de autor, a gente pede biometria já. Se já tá implantada. A vistoria aqui a gente ainda não pede, mas a gente vai começar a pedir, né,  
**Luiz Morais:** Nossa,  
**Guilherme Malinski:** esse esse tipo de componente aqui, o componente mesmo, né, de vistoria do  
**Luiz Morais:** adorei. Eu sempre tive essa dúvida, cara.  
**Guilherme Malinski:** quê,  
**Luiz Morais:** De onde era que tava sendo usado biometria, tá? Comitoscopia isso aí.  
**Guilherme Malinski:** é, então, ó. Uhum. E aí aqui a gente vai atualizando conforme a gente for.  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** E aí eu vou fazer um próprio talvez para trust, tá?  
**Luiz Morais:** tudo.  
**Guilherme Malinski:** de como só os nossos também eles se comportam em outros produtos, porque vai ser o direcional aqui também, tá?  
   
 

### 00:45:09

   
**Guilherme Malinski:** Como que os nossos produtos conseguem se encaixar em outras esteiras aqui, tá bom?  
**Erika Miwa Takahama:** documentoscopia não é esse documento de identidade.  
**Guilherme Malinski:** É o documento de identidade. Isso ele é parcial lá em alto porque a galera que não consegue enviar via autoserviço com o consultor direcionando, ele coleta manual e um analista tem que subir manualmente lá pra validação, tá? Então tem esse problema lá ainda. Aofim eu não sei, mas tá parcial também, tá? Mas enfim, daí eu detalhe aqui depois os de trust pra gente ir acompanhando sempre eles e a gente se provocar, né? Como que a gente consegue pensar em outros produtos aqui. Belê? Mas é isso,  
**Gustavo Akira Uekita:** Sì.  
**Guilherme Malinski:** galera. Então, aí na próxima planning eu já tento trazer algumas opções aqui pra gente conversar do que a gente pode fazer, do que que a gente quer fazer. mais um team build mesmo assim da gente juntos, tá? Da onde a gente quer chegar aqui com a squad e aí a gente troca aquela ideia também sobre as sugestões que vocês têm,  
**Luiz Morais:** Eu  
**Guilherme Malinski:** a visão que vocês já t no bolso aí também o Luiz aí que é o nosso Luiz é quase um alienígena da IA.  
   
 

### 00:46:12

   
**Guilherme Malinski:** Aí o Luiz já já tá sempre por dentro de muita coisa. Todos os cards do Luís aí no Word, tá tudo envolvido com Iá também. E tá  
**Luiz Morais:** tô viciado em a viciado.  
**Guilherme Malinski:** viciado,  
**Luiz Morais:** Eu já fiz uma pos em em a e aí agora é tanta coisa nova, cara, que a gente não esgota nunca, mano.  
**Guilherme Malinski:** cara. E o que eu falo para todo mundo foi um ano,  
**Luiz Morais:** Conhecimento de você é doido.  
**Guilherme Malinski:** eu acho, no máximo, para ter essa evolução gigantesca, cara,  
**Luiz Morais:** Foi 2026,  
**Guilherme Malinski:** do ano passado a gente não falava em nada assim,  
**Luiz Morais:** cara. 2026.  
**Guilherme Malinski:** né?  
**Luiz Morais:** Para ser sincero, a aposta que eu fiz tá com 3 anos e tudo que tá rolando aqui, que eu tô usando no dia a dia, é tudo novo, mano.  
**Guilherme Malinski:** Tudo  
**Luiz Morais:** Tudo novo.  
**Guilherme Malinski:** novo.  
**Luiz Morais:** Lá mais programação de linguagem natural, etc. E agora essa agêntica não tinha naquela época.  
**Guilherme Malinski:** É,  
**Luiz Morais:** Tinha sim,  
**Guilherme Malinski:** então ano passado era só prompt,  
   
 

### 00:46:53

   
**Luiz Morais:** mas era pouco.  
**Guilherme Malinski:** né? Ano passado era só prompt.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Bem  
**Guilherme Malinski:** Ah, vamos fazer um prompt,  
**Luiz Morais:** é só pron.  
**Guilherme Malinski:** um agente específico pro Sim.  
**Luiz Morais:** Mach era o modelo mais chato. Era o modelo mais chato. Agora o Harness é até esse termo novo, né?  
**Guilherme Malinski:** Não,  
**Luiz Morais:** É muito  
**Guilherme Malinski:** muito não.  
**Gustavo Akira Uekita:** Ai, os modelos vão ficando cada vez mais fortes.  
**Luiz Morais:** maior.  
**Gustavo Akira Uekita:** Daqui a pouquinho você já lançou 5.5 faz pouco tempo. Daqui a pouquinho vai ter um monte de coisa mais o pessoal vai fazer quando desenvolvimentar mais.  
**Luiz Morais:** É a esperança de a gente não ficar obsoleto, porque aparece coisa nova, a gente tem que trabalhar, aumentar a demanda também. Eu  
**Gustavo Akira Uekita:** Cara, você atualizar todo dia praticamente  
**Luiz Morais:** falo assim, a esperança do ser humano não ficar obsoleta, porque cria, ao criarse coisas novas assim, aumenta a demanda de trabalho em coisas novas também, né?  
**Guilherme Malinski:** Só tem que ficar ligado, hein, tropa. Quem não ficar ligado, ó, tomar cuidado também.  
**Luiz Morais:** É,  
**Guilherme Malinski:** Mas top, mano. Fechou, galera. Então, a gente alinhou aqui,  
**Luiz Morais:** valeu,  
**Guilherme Malinski:** tá? Eu vou só criar depois as spikes que eu prometi aqui. Depois eu vou rever aqui a gravação para não esquecer de nada. Vou deixando ali no backlog pra gente puxar. Vou avisando no canal que que já dá para puxar, que já tá refinado, tá? A gente pode ir puxando também. E aí, qualquer dúvida vocês mandam lá na trader, tá bom? Fechou? Valeu. Então, galera, tamo junto. Vamos trampar.  
**Luiz Morais:** Valeu,  
**Erika Miwa Takahama:** Olha o pessoal. Yeah.  
**Luiz Morais:** valeu, pessoal. M.  
   
 

### A transcrição foi encerrada após 00:48:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr