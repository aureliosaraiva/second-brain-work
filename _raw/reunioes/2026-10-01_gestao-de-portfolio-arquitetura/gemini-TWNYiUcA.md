# **ð Observações**  

 out. 1, 2026

## **Gestão de Portfolio - Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Andre Zandona](mailto:andre.zandona@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Camila Vilela](mailto:camila.vilela@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Gestão de Portfolio - Arquitetura](https://calendar.google.com/calendar/event?eid=MTJyM3J2ZGRsMDNzajY5ZW44YXZpMnJmM2EgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?usp=drive_web&tab=t.v521pbrknvwq) 

  
  

### **Resumo**

Revisão arquitetural de dados com alinhamento de cenários via discussão de camadas e modelos.  
  
**Revisão da Arquitetura de Dados**  
Apresentação de camadas de dados brutos para cadastro e histórico de dívidas. Debate sobre a efetividade de negativar clientes.  
  
**Hub de Ofertas e Processamento**  
Discussão sobre a transição para o Hub de Ofertas e cálculo de Valor Presente Líquido. Abordagem sobre ciclos diários e eventos gatilho.  
  
**Inteligência de Canal e Próximos Passos**  
Debate sobre a integração entre o Hub de Ofertas e inteligência de canal. Atualização do desenho arquitetural para revisão.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Implementação do ciclo diário de modelagem** A arquitetura proposta inclui um ciclo diário para rodar modelos sobre a base de dados de pessoas e ativos, mas sua viabilidade e necessidade de execução diária exata permanecem sob discussão e detalhamento pelos times.
  - **Criação de camada de inteligência de canal** A estrutura lógica da solução prevê uma camada separada de inteligência de canal e de distribuição, cuja integração sequencial e independência operacional ainda precisam ser aprofundadas com os times técnicos.

  

## **Alinhada**

  - **Validação da arquitetura com cases detalhados** O grupo alinhou o uso de casos de uso reais e detalhados passo a passo para estressar e validar a arquitetura proposta antes da apresentação final.

  
  

### **Próximas etapas**

  - \[Ana Lucia\] Gerar Material Prévia: Criar um material baseado no desenho de arquitetura de dados atual e enviar uma prévia ao Ricardo para alinhamento antes da reunião de terça-feira.
  - \[Luccas Speranzini\] Compartilhar Framework Decisão: Compartilhar o documento com conceitos sobre o framework de decisão baseado em VPL e MPV com os membros do grupo.
  - \[O grupo\] Stressar Arquitetura: Analisar dois casos específicos utilizando o desenho de arquitetura proposto para validar a viabilidade técnica e lógica do modelo.
  - \[Thiago Goncalves\] Revisar Modelos Operacionais: Avaliar informações adicionais sobre modelos de operação conhecidos e integrá-los à abordagem de arquitetura em discussão.
  - \[Ana Lucia\] Atualizar desenho: Atualizar o desenho da arquitetura do Hub de ofertas com base nos inputs recebidos na reunião.
  - \[Andre Zandona, Luccas Speranzini\] Enviar cases: Enviar o detalhamento de casos de uso com fluxos específicos para validação do desenho da arquitetura.
  - \[Ana Lucia\] Analisar case: Analisar o caso enviado pela Camila no chat para verificar o alinhamento com a arquitetura.
  - \[Ana Lucia\] Preparar pauta: Gerar um documento de texto para pautar a agenda da reunião de terça-feira com base no novo desenho e nos cases.
  - \[Luccas Speranzini\] Convidar André: Convidar André, da equipe da Karina, para as próximas discussões sobre modelagem de dados.

  
  

### **Detalhes**

  - **Contextualização e Revisão do Desenho Arquitetural**: Ana Lucia iniciou a reunião explicando que o objetivo do encontro com a equipe da Prodtec era revisar um novo desenho arquitetural de dados para alinhar cenários, verificar se a conta fecha e apresentar uma prévia a Ricardo para a agenda de terça-feira ([00:02:08](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.c7fc99tmwf6l)). Camila Vilela pontuou que a conta de retomada possui custos adicionais não recorrentes, como despesas de ajuizamento, desistências e pagamento de honorários advocatícios da parte cliente, material que foi enviado para a avaliação de Ana Lucia ([00:03:26](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.ol5tos5tfg4w)).
  - **Camada de Dados Brutos: Pessoas e Birôs**: Ana Lucia apresentou a primeira camada da arquitetura focada em dados brutos, contemplando dados cadastrais informados por pessoas (nome, CPF, profissão) e dados de birôs de mercado sobre histórico de dívidas e contatos ([00:04:38](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.bu0qriajkc2w)). Andre Zandona questionou a efetividade de negativar clientes que já constam como negativados, argumentando que o impacto na curva de recuperação é nulo, além de indagar sobre a inclusão de variáveis macroeconômicas como taxa de inadimplência de mercado e Taxa Selic ([00:06:03](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.qtbotrlckmq5)). Ana Lucia esclareceu que essa camada contempla apenas dados brutos e que a inteligência analítica ocorre em camadas inferiores ([00:07:09](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.xu65jsvjmhtp)).
  - **Camada de Dados Brutos: Ativos, Aplicações e Empréstimos**: A discussão avançou para outras entidades de dados, abordando ativos (que apresentam dívida técnica devido a duas representações) e o registro de operações de crédito — anteriormente chamado de \*Loan Application\* e em processo de renomeação para evitar termos em inglês, armazenando desde o início até o cancelamento na esteira para enriquecer o perfil de clientes ([00:10:57](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.72w7rdxl5zc6)). Ana Lucia detalhou também a entidade de empréstimos (\*Loans\*), que consolida contratos, saldos e parcelas vigentes ([00:11:58](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.94ej7ci03mpr)).
  - **Camada de Dados Brutos: Negociações, Interações e Preferências**: O grupo discutiu a criação de novas entidades, incluindo negociações (\*Negotiations\*) para rastrear ofertas e acordos rompidos independentemente do status de adimplência, e preferências de opt-in ([00:11:58](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.94ej7ci03mpr)) ([00:16:51](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.nlj452jarodm)). Camila Vilela e Thiago Gonçalves debateram onde alocar o comportamento de clientes que rolam dívidas recorrentemente, concluindo que sinais comportamentais de canais como aplicativo ou WhatsApp pertencem à entidade de interações (\*Interactions\*), enquanto Andre Zandona destacou a importância de registrar a memória de motivos de inadimplência informados pela clientela ([00:13:06](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.qb661pldy9gi)).
  - **Camada de Inteligência: Hub de Ofertas e Cálculo de Valor Presente Líquido**: Ana Lucia explicou a transição do termo \*Decision Hub\* para Hub de Ofertas para segmentar responsabilidades, detalhando um processo que utiliza modelos preditivos de crédito, cobrança, propensão e garantias ([00:17:59](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.nafhphbga2nn)). O hub aplica políticas e regras alçadas para calcular o Valor Presente Líquido (VPL) de diferentes ações, resultando em uma oferta principal e ofertas alternativas alinhadas ao momento e às necessidades temporais da clientela ([00:20:20](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.9gami0smz9sn)).
  - **Dinâmica de Processamento: Ciclos Diários e Eventos Gatilho**: Andre Zandona questionou a necessidade de reprocessar modelos diariamente caso nenhum dado relevante do cliente tenha mudado, ao que Ana Lucia e Felipe Dias ponderaram que o disparo pode ser diário, mas complementado por eventos gatilho em tempo real para evitar, por exemplo, o envio de notificações de cobrança após o registro de pagamento ([00:22:49](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.dyijuyt20lhk)).
  - **Desafios de Modelagem e Ciência Comportamental**: Andre Zandona relatou ter pesquisado ferramentas de ciência comportamental e inteligência artificial no mercado, citando uma empresa brasileira chamada Simbi que promete 92% de assertividade na simulação de cenários de decisão, ressaltando a necessidade de modelos robustos ([00:28:25](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.q323toz78ahx)). Luccas Speranzini complementou que a modelagem envolve dois grandes desafios interligados: modelar a probabilidade dinâmica de eventos (como a probabilidade de inadimplência mudando ao longo do tempo para o mesmo contrato) e modelar a capacidade interna de execução da empresa, citando como exemplo o processo complexo de ajuizamento que depende tanto do risco de inadimplência quanto da capacidade operativa mutável de recuperação ([00:29:50](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.4427ibjv5zv8)).
  - **Debate sobre a Integração entre Hub de Ofertas e Inteligência de Canal**: Andre Zandona questionou se a definição da melhor oferta (o "quê") e a escolha do melhor canal e horário (o "como") deveriam ocorrer simultaneamente, visto que utilizam conjuntos de dados similares, argumentando que rodá-los separadamente aumentaria o tempo e o custo computacional ([00:35:28](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.yh7wd5ceww7e)) ([00:38:42](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.9x3n2eptfwmg)). Caio Quini concordou que na prática os sistemas operam de forma concorrente e consultam dados de maneira não sequencial ([00:36:38](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.2mrxrh8dst2k)). Em contrapartida, Luccas Speranzini e Thiago Gonçalves argumentaram que determinar o que ofertar é dez vezes mais importante e complexo do que definir o canal, sugerindo que tentar resolver ambos conjuntamente aumentaria excessivamente a complexidade ([00:37:39](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.vp94cepl3pxo)). Ana Lucia defendeu a separação conceitual das camadas para manter a arquitetura agnóstica ([00:39:49](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.bt9ev14xh29d)).
  - **Estrutura da Camada de Inteligência de Canal e Planos de Contato**: Ana Lucia apresentou a camada de inteligência de canal reformulada, integrando modelos de taxa de contato (\*contact rate\*), dados de preferências de opt-in, e o output do hub de ofertas para determinar o canal ideal, o horário de tentativa de contato, e a personalização da abordagem com base no tom preferido pela clientela ([00:40:51](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.pxlnm3bw5uf2)). O resultado gera um plano de contato unificado para evitar abordagens conflitantes em diferentes canais, direcionando a execução para aplicativos, web, réguas de comunicação e agentes humanos ou jurídicos ([00:41:59](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.9mi491oska96)). Thiago Gonçalves levantou dúvidas sobre o item de escolha de ofertas dentro do hub de canais, ponderando que a melhor oferta deveria vir estritamente do hub de decisões ([00:43:37](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.waome7wcfyfm)) ([00:48:13](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.gp0l05bhmquq)).
  - **Abordagem Agêntica e Regras de Negócio**: Luccas Speranzini e Thiago Gonçalves discutiram a aplicação de um modelo centrado em agentes (\*agêntico\*), onde a inteligência inicial gera uma árvore de probabilidades ranqueada por Valor Presente Líquido, e o agente conversacional consome essa estrutura para negociar dinamicamente e adaptar o discurso conforme a interação com o cliente ([00:48:13](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.gp0l05bhmquq)) ([00:52:59](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.l8wjw8y6e7f)). Luccas Speranzini apontou a necessidade de incluir regras rígidas de políticas e elegibilidade no desenho arquitetural ([00:53:58](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.gxojkhp0xls1)). Ana Lucia esclareceu que o hub de ofertas agrupa a aplicação de políticas, alçadas, regras duras e chamadas de modelos ([00:55:00](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.3c6y60ivxpja)). Luccas Speranzini sugeriu envolver André (especialista em modelagem da equipe de Karina) nas discussões técnicas ([00:55:47](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.26ww0n9d5dqg)).
  - **Próximos Passos e Casos de Uso para Teste de Estresse**: Ana Lucia encerrou a reunião definindo os próximos passos: atualizar o desenho arquitetural com base nos inputs recebidos e compartilhá-lo no canal de comunicação para revisão. Para a reunião de terça-feira com Ricardo, Ana Lucia solicitou que Andre Zandona, Luccas Speranzini e Camila Vilela detalhem casos de uso práticos e específicos — como simular clientes com atrasos recorrentes versus atrasos pontuais de 19 para 20 dias — para testar o funcionamento e a validação dos fluxos propostos dentro da nova arquitetura ([00:56:44](https://docs.google.com/document/d/1BL8zTO902VnXQasEXpFw0H7Zs8Zpk6n1fToTWNYiUcA/edit?ouid=108913238464406425154#heading=h.tme02n886m3g)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gTo85ZHulT28hZUw3l76DxIUOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 1, 2026

## **Gestão de Portfolio - Arquitetura - Transcrição**

### **00:00:19**

  

**Miriam Komatsu:** Oi, Aurélio.

**Aurelio Saraiva:** Ah, cadê? Oi, Miriam. Tudo bom?

**Miriam Komatsu:** Bom, e você?

**Aurelio Saraiva:** Tudo bom. Mais um dia aí de portfólio

**Miriam Komatsu:** Nossa, é uma maratona, né?

**Aurelio Saraiva:** salinha todo mundo consenso.

**Miriam Komatsu:** Hoje é o dia que a gente tem participação especial. É, Zandona e Speranzini.

**Aurelio Saraiva:** A,

**Miriam Komatsu:** É.

**Camila Vilela:** Bom dia, pessoal.

**Miriam Komatsu:** Bom dia,

**Aurelio Saraiva:** oi, bom dia. Ah, é verdade. Так.

**Luccas Speranzini:** Ja.

**Miriam Komatsu:** dia.

**Camila Vilela:** Oi, oi. M.

**Miriam Komatsu:** Chove muito aqui. Se eu cair, é a infraestrutura, energia, internet, sei lá. Eu não

**Andre Zandona:** Bom dia, pô. Tua câmera tá bem melhor agora, Lucas.

**Luccas Speranzini:** Pois é, que eu não quis sair e voltar, senão senão eu ia perder ali a que tava sendo

**Andre Zandona:** Ah, boa.

**Luccas Speranzini:** falado.

**Andre Zandona:** Sim.

**Luccas Speranzini:** Você compartilha a régua lá naquele grupo.

**Andre Zandona:** Aquela que eu te mandei lá.

**Aurelio Saraiva:** Так.

**Luccas Speranzini:** Aham.

**Andre Zandona:** Olha

**Luccas Speranzini:** Já

  
  

### **00:02:08**

  

**Ana Lucia:** Tudo bom? Bom dia.

**Caio Quini:** Yeah.

**Ana Lucia:** Bem-vinda, Camila. E a nossa estagiária,

**Andre Zandona:** o olho, o tamanho

**Ana Lucia:** né? Tá com quanto tempo, Camila?

**Camila Vilela:** fez 8 meses. Domingo.

**Ana Lucia:** Olha só.

**Camila Vilela:** Yeah.

**Ana Lucia:** Muito bom.

**Andre Zandona:** tá fazendo o meu aniversário ainda. Ja.

**Ana Lucia:** Tá bom.

**Andre Zandona:** M.

**Ana Lucia:** Adoramos estagiários aqui com a gente. Inclusive no lançamento de consignado, a gente teve vários aí, né? Porque a gente teve que trabalhar nos horário maluco. Apareceu os filhos do Caio de toalha correndo aí, né?

**Caio Quini:** Oi,

**Ana Lucia:** O Aurélio tinha acabado de ser papaz. Vixe, só com as olheiras aqui, ó.

**Aurelio Saraiva:** Olheiras.

**Ana Lucia:** Eh, bom, gente, por que que a gente tá aqui vivendo esse momento lindo? Tivemos muitas conversas essas esses dias, tá? E aí eu falei pro pro time aqui de Prodtec que acho que a gente chegou num desenho que era bom agora a gente voltar com vocês, repassar com vocês, entender a visão de vocês, estressar aqueles cenários que vocês estão trazendo pra gente avaliar se de fato a conta tá fechando, né?

  
  

### **00:03:26**

  

**Ana Lucia:** Até porque eu queria amanhã, a partir do desenho que a gente tá fazendo, gerar um materialzinho e tal, mandar já uma prévia pro Ricardo para ele para ele dar uma olhada para que terça lá na agenda com servivesse bem alinhado, tá? Eh, posso compartilhar aqui o material que eu mandei? Alguém tem alguma sugestão diferente? Não.

**Camila Vilela:** Na Lu, eu só mandei um material, tipo, agora agora, eh, onde eu falo porque a conta de retomada ela é um pouco diferente, porque ela tem um custo que ele não volta, tipo, que são eh a custa do ajuizamento, tem desisto, já tem advogado É, na ação do cliente, a gente paga o advogado do cliente também e tal. Então, só coloquei alguns adicionais na conta de retomada lá, mas aí, enfim, se não der tempo de ver aqui depois, só para você ter aí na mão, tá? Ok.

**Ana Lucia:** Tá bom. A gente, eu acho que a ideia aqui, vou até pegar o canal porque o meu clud já gerou 30 outros materiais que eu pedi para ele também, só para garantir que a gente tá vendo mesmo material.

  
  

### **00:04:38**

  

**Rodrigo Silva De Carvalho:** E aí, pessoal?

**Ana Lucia:** Pera aí. Bom dia, E eu não tava na naquele papo, né? Peço perdão, a Zandonae Lucas estava um pouco morrendo, então pode ser que alguma coisa desconecte aí, mas a gente se alinhou sobre o que vocês conversaram, tá? naquele dia. Eh, bom, e aí todo mundo, por favor, podem me complementando, corrigindo, tá? Trabalho aqui feito a 300 mãos. Então, a gente entendeu que era importante dar visibilidade de uma camada de dados e que quando a gente fala de dados, a gente tá falando de dados cadastrais, ou seja, que o cliente informa ou que de alguma forma a gente gera aqui internamente. A gente tem uma questão de enriquecimento de dados, que é basicamente aí coisas de birô e afins, e tem uma questão de dados calculados, tá? Eh, aí time parac também incluiu algumas coisas de ontem para hoje que eu achei que valeria, tá? Aí vocês vão me dando feedback para ver se a gente tira ou não. Então a gente já tinha trazido a visão de persons, ou seja, dados de uma pessoa.

  
  

### **00:06:03**

  

**Ana Lucia:** Então os dados cadastrais são os dados que a pessoa informa sobre ela. Nome, CPF, profissão e afins. A gente tem os dados que vem de birô, então essa pessoa tá devendo no mercado, não tá devendo eh alguns contatos que a gente tem dessa pessoa em Biros e afins e tudo mais. Eh, a gente tem uma outra entidade de dados importante que é ACETs, que hoje a gente tem uma dívida técnica porque a gente tem duas representações. Pode falar, Zora.

**Andre Zandona:** É, perdão, ali em Persons ainda, eh, coloquei um ponto do no grupo ali que ele é meio novo, assim,

**Aurelio Saraiva:** Oké,

**Andre Zandona:** a gente não usa esse tipo de informação hoje, mas a ideia é essa mesmo, né? rever também como a gente tá fazendo hoje. Eh, uma das provocações aqui que o meu Clude trouxe enquanto eu tava também avançando com esse modelo novo de gestão, eh, putz, não faz sentido, normalmente não faz sentido eu negativar um cara que já tá negativado, né? O impacto disso na na curva de recuperação é praticamente zero.

  
  

### **00:07:09**

  

**Andre Zandona:** E esse tipo de informação entraria aqui nessa coluna do meio. É isso.

**Ana Lucia:** informações de birô. É, aqui a gente tá falando de dado bruto, depois a gente ainda vai chegar na camada de inteligência, que aí talvez comece a responder um pouco mais esse teu ponto,

**Andre Zandona:** Tá beleza? e dados de mercado no geral. Eh, eu não encontrei nenhum lugar aqui. Eu sei que também tô indo além do que a gente normalmente olha, mas, por exemplo, a própria, eh, taxa de diná implência de mercado, eh, Pseliic, esse tipo de coisa, a gente não consegue colocar ainda aqui, né?

**Ana Lucia:** Quando você me traz um pouco mais de exemplos desse cenário,

**Andre Zandona:** Eu ainda

**Ana Lucia:** só para ver se tá englobado aqui ou se é alguma coisa que a gente precisa adicionar, por favor.

**Andre Zandona:** tô aprofundando nesse nessa frente também, confesso. Eh, mas é só para ver se o quão difícil seria colocar uma uma variável no modelo depois que a gente entender que faz sentido ou não, né?

**Ana Lucia:** É, aqui nessa camada a gente ainda não tá falando de modelo aqui não é inteligência, é dado bruto.

  
  

### **00:08:18**

  

**Andre Zandona:** Tá.

**Ana Lucia:** É dado bruto que o cliente informou, é dado bruto que vem de birô e alguns dados que a gente tem calculados. Toda a questão eh de inteligência, ela começa a partir das camadas de baixo,

**Andre Zandona:** Entendi.

**Ana Lucia:** a partir desses dados brutos que a gente constrói nessa primeira camada.

**Andre Zandona:** Combinado. Beleza.

**Ana Lucia:** Fala ti.

**Thiago Goncalves:** É, acho que só tentei tentando apoiar também aqui no no nesse ponto que eu enxergo enxergo essas três camadas aqui, tá bom? Com objetivos para mim bem claros. Eh, a gente tem essa camada de dados. Essa camada de dados para mim deveria ser responsável para trazer e consolidar informações para que eu consiga eh criar qualquer tipo de modelo que vai est abaixo dessas nessas duas camadas de inteligência. Eh, isso quando a gente tá falando tanto de dados analíticos, internos, externos e dados heterogêneos também, sejam dados tabulares, sejam conversas, enfim, o que que a gente achar que precisa aqui, de uma maneira que a gente tem escalado, seja escalado. Então, se objetivo para mim da primeira da primeira camada é organizar as informações de uma maneira que a gente consiga trazer eh informações ricas e gatilhos, sinais, afins pros modelos de uma maneira simplificada.

  
  

### **00:09:44**

  

**Thiago Goncalves:** Tem a segunda camada para mim, porque é a camada que aula vai entrar daqui a pouco, que é uma camada de inteligência, eh, de conhecimento sobre o cliente, a fim, modelo de propensão e tudo mais, que para mim tem como principal objetivo eh aumentar a nossa taxa de sucesso em relação à conversão da prefeit. eh encontrar um momento exato e afim, seja lá o que a gente tá definindo como conversão. E tem uma terceira camada que é uma inteligência de canal. E nessa inteligência de canal, na minha visão, ela tem como principal propósito eh otimizar como a gente consegue abordar aquele cliente, que a gente consiga maximizar o contact rate eh com aquele cliente, independente se é um canal de comunicação, se é a web, app, a física. separando assim três camadas que simplifica, pelo menos para mim a visão aqui do que a gente tá propondo.

**Ana Lucia:** É, acho que tem a camada de dados brutos, tem uma camada de inteligência de oferta e tem uma camada de inteligência de distribuição por canal. Acho que seria isso, né?

  
  

### **00:10:57**

  

**Ana Lucia:** E aqui essa é essa primeira. Eh, além de persons, a gente traz aqui nessa camada de dados a parte de assets. Então, tanto o que o cliente informou quanto car big data que a gente tá contratando, outras coisas que venham e alguns dados calculados, application que hoje a gente chama de LAN application, mas acho que vai mudar em algum momento aí, né, Aurélio? que a gente que tá tá usando lá em seguros também para tirar o Luan da frente,

**Aurelio Saraiva:** Vai sim, vai sim.

**Ana Lucia:** que basicamente,

**Aurelio Saraiva:** Vai renomear.

**Ana Lucia:** boa,

**Aurelio Saraiva:** M.

**Ana Lucia:** que aqui basicamente é o registro de uma operação. Então, a pessoa entrou na nossa esteira, começou a fazer a contratação de alguma coisa com conosco, essa contratação pode chegar ao fim e a gente originar de fato, ou pode ser alguma coisa que pare no meio do caminho. E eu entendo que a gente ter sempre o registro de tudo que o cliente mesmo parou, cancelou no meio, eh, em algum momento vai ser importante para aumentar a inteligência e a gente entender o perfil do cliente.

  
  

### **00:11:58**

  

**Ana Lucia:** Depois a gente tem uma entidade que é a parte de LANs, que de fato são os empréstimos, aquilo que o cliente fez a contratação. E aí aqui a gente tá falando do contrato, saldo, parcela, tudo referente à aquele empréstimo, né? Eh, essas entidades aqui, tá, gente? Isso aqui já existe hoje, alguma coisa disso já existe. A gente não tem tudo, mas a gente já tem pelo menos algumas coisas. Daqui para baixo começam algumas entidades novas. Eh, uma entidade nova que a gente tá falando aqui é sobre negations. Então, todas as negociações poderiam ser recuperadas através de uma entidade. O que que eu ofertei para aquele cliente numa negociação e etc? Eh, se aquele depois, né, se o acordo que a gente fez com o cliente foi quebrado, se se seguiu, se não seguiu. Isso aqui a gente tá falando muito ali na modernização de collection já, por collections, em teoria é um escopo que olha para cliente na DIN Plant, mas a gente quer olhar pra negociação como um todo, todas as negociações para um cliente listando adimplente ou inadimplente, né?

  
  

### **00:13:06**

  

**Ana Lucia:** Então a gente ali na modernização de collection já vai começar a criar essa nova entidade, tá? Tem uma entre entidade que hoje aí me corrige, tipo você que cuida mais dessa parte, mas eu entendo que não exista dessa forma.

**Camila Vilela:** Só uma dúvida,

**Ana Lucia:** Pode falar,

**Camila Vilela:** Nu,

**Ana Lucia:** Camila.

**Camila Vilela:** eh, o comportamento do cliente, que é aquele cliente que ele sempre rola até tal faxa e depois volta, esse comportamento tá em negotiations ou tá em?

**Ana Lucia:** Eh, pode falar, tio.

**Thiago Goncalves:** Eh, minha visão é que vai tá em negotiation,

**Camila Vilela:** Так.

**Thiago Goncalves:** muito provavelmente, que eu entendo que interactions é mais eh sinais comportamentais, comportamentais no sentido de behavor da interface dele com acreditas e enfim. Então, sinais de como se ele tá entrando no app agora, por exemplo, eh, a gente pode ter um olhar de também WhatsApp, quais são as informações que ele passou no WhatsApp, qual é o nível dele, por exemplo, de paciência com acreditas em relação a aos processos de atendimento e, assim, se ele tá lendo, abrindo e-mail. Eh, para mim é muito uma relação de interação na minha visão.

  
  

### **00:14:29**

  

**Thiago Goncalves:** E aí eu posso ter esses dados comportando esse cara. Ele é um cara que tem na LOL, por exemplo, esse é um cliente que ele costuma atrasar a primeira semana de todo o pagamento. Eu preciso cobrar ele, talvez eu não precise. Isso para mim é uma informação do comportamento dele sobre sobre negociation ou laance ali também, né? Pode ser L antes também.

**Andre Zandona:** trazendo um pouco mais de complexidade paraa pergunta,

**Thiago Goncalves:** Угуm.

**Andre Zandona:** eh, Yeah. Com a gente tem a parte de memória, né? Então o cliente informou que, putz, não consegue pagar porque acabou de ficar desempregado, por exemplo. Essa é uma informação importante que não vai tá no comportamento e também não tá em em negotiation ali, oferta, desconto e tal, né? Eh, isso entra onde,

**Thiago Goncalves:** Isso, isso deveria entrar em interactions na minha visão,

**Andre Zandona:** tá?

**Thiago Goncalves:** porque é uma informação que eu capturei através da interação daquele cliente que tá meditando qual vai ser o comportamento dele nos próximos meses.

**Andre Zandona:** Perfetto. Ok.

**Thiago Goncalves:** Mas sendo bem transparente também tem coisas que a gente vai precisar discutir, né?

  
  

### **00:15:37**

  

**Thiago Goncalves:** São ótimos pontos aí que vocês estão trazendo.

**Ana Lucia:** Sim. É, sobre o ponto aqui do cliente sempre rola e etc. Eh, sem transparente tenho dúvidas. Eu acho que não é negociation, porque negociation deveria ser o registro das negociações, não necessariamente que o cliente sempre está atrasando. Talvez lo com alguma coisa que a gente precise conectar. Mas é uma visão alto nível ainda, tá gente? Acho que aqui tem espaço ainda pra gente discutir outras entidades principais e afins.

**Thiago Goncalves:** É, talvez tenha uma entidade extra de perfil daquele claim, só de, mas eu não sei te dizer, mas eu concordo com você, talvez não seja exatamente negciation e a dependendo do Mas é uma ótimação.

**Andre Zandona:** É, e de certa forma eh, ele é um dado, mas também já é uma inteligência, né?

**Ana Lucia:** Uhum.

**Andre Zandona:** Então fico na dúvida se ele fica aqui como dado ou se ele

**Ana Lucia:** Ou se na camada de baixo,

**Andre Zandona:** seguiria eh

**Ana Lucia:** eh, eu também tenho essa dúvida se talvez ali um registro na loa de que aquilo sempre tá sendo negociado e rolando,

  
  

### **00:16:51**

  

**Andre Zandona:** exato que lê isso.

**Ana Lucia:** mas tem uma inteligência que diz: "Este cliente sempre rola".

**Andre Zandona:** Exato.

**Ana Lucia:** Ne.

**Andre Zandona:** É

**Caio Quini:** É, acho que a gente tá indo até já pro decision ali já, né? Porque eu acho que na hora de a gente olhar pro decision hub, a minha expectativa é que a gente consiga combinar essas coisas, né? Eu vou ter modelos ali que vão gerar um score de propensão, alguma coisa, mas essas visões aqui elas também vão sendo atualizadas, elas viram input lá, né? Pô, se isso aqui tá mudando, isso vira um gatilho de que eu preciso ter uma ação indiferente. E aí parte tanto de dado bruto ou dado calculado, quanto de score de modelo para tomar uma decisão. E aí o Decision Hub ele consegue olhar para para tudo isso, né?

**Ana Lucia:** Sim,

**Caio Quini:** M.

**Ana Lucia:** eu vou fechar essa parte de dados, vou paraa inteligência porque talvez comece a responder algumas das nossas dúvidas ou não, aí a gente volta. Mas só para fechar, outra coisa que hoje a gente não tem, embora tem algumas discussões que eu não tô conseguindo mais acompanhar aquela questão do account, do optim, eu coloquei aqui como preferências, né, os optins que o cliente deu, eh, se ele declarou que ele Yeah.

  
  

### **00:17:59**

  

**Ana Lucia:** prefere, né, a comunicação por algum canal específico, etc., a gente ter esse tipo de coisa para retroalimentar depois eh a parte da inteligência, tá? Eh, então, basicamente, o que a gente imagina é que com um conjunto de entidades principais a gente consiga ter uma visão 360 do cliente e aí conectando já com coisa de MDM, CDP e várias coisas que o time de data no nos ajude aqui a plugar. Depois a gente tem uma camada aqui que ainda tá com o nome de inteligência e decisão, mas eu chamaria aqui de inteligência de decisão de oferta, alguma coisa assim. Então aqui, pera aí. Aqui, basicamente o que a gente fala, existe um cenário até das conversas que a gente tava tendo ali com o Ricardo, com o Sérgio no dia da gente, que é assim, ó, todo dia eu deveria rodar alguma coisa que que a gente tá chamando, até ontem tava o nome de decision hub, eu mudei para hub de ofertas porque a gente começou a falar de dois hubs e aí meio que para

**Aurelio Saraiva:** M.

**Ana Lucia:** segmentar a responsabilidade de cada um, eu mudei, tá gente?

  
  

### **00:19:08**

  

**Ana Lucia:** Mas depois a gente quiser voltar o nome, a gente volta. Então, todo dia a gente roda um bet. Já tava tatuando. Não se apegue muito forte as coisas porque elas podem mudar, Caio. Essa é a verdade da vida, viu? Eh, desenha eh, tatua desenhos, não tatue nomes que fica difícil. Eh, então todo dia vamos supor que a gente tem um bet aqui que olha toda a nossa base de pessoas e acidos e ativos, as nossas loanas e ele vai usando modelos aqui que a gente não tá representando todos os modelos também, tá gente? São alguns exemplos. Modelos de crédito, modelos de cobrança, modelos de propensão, modelos de relacionados à garantia, etc. A gente roda esses modelos utilizando os dados que a gente falou aqui. A gente pode tanto pelo hub acessar diretamente um dado que a gente quer, quanto os modelos podem acessar esses dados. E aí aqui o a nossa eh visão é que dentro desse hubo no ponto, por exemplo, que o Lucas falou do VPL, né?

  
  

### **00:20:20**

  

**Ana Lucia:** Então, eu vou ter um catálogo de ações de coisas e a partir de um VPL que eu vou calcular e entender dentro de uma gama de coisas o que que é melhor de ofertar para aquele cliente para acreditas, a gente vai aplicando políticas, alçadas, a gente vai colocando algumas regras. E aí o que a gente espera desse hub é que todo dia a gente tem um output de uma oferta principal para dar para aquele cliente e algumas ofertas alternativas. Então, a gente acabou de ver que esse cliente tá eh quase entrando. numa dívida ou então aquele exemplo, Lucas que que o Sérgio fala e que foi a sua ideia lá, que é, ah, identificamos que o cliente tá, o cliente tá adimplente com a gente, mas ele tá com muitas dívidas naquele veículo, né? Ele não pagou o IPVA dele e etc. Eh, eu poderia ofertar várias coisas aqui para ele, mas eu também poderia ofertar um top ou onde eu pego que pago as dívidas dele e reestruturo o contrato dele para incluir esse valor que eu paguei da dívida, né?

  
  

### **00:21:34**

  

**Ana Lucia:** Eh, então meio que aqui a gente escolheria uma oferta principal e as ofertas alternativas eventualmente para aquele cliente, pensando muito no timing do cliente também, que acho que foi uma coisa que a gente discutiu bastante ontem, né, pessoal? Eu não lembro quem que tava falando muito, se foi até o Caio ou o Thiago ou os dois estavam falando que dentro desse hub de oferta a gente precisa entender o timing do cliente. Nesse momento é melhor eu ofertar um crossell, é melhor eu ofertar uma negociação, é melhor um upsell, dependendo do que o cliente precisa. Aí, se vocês quiserem falar

**Thiago Goncalves:** É, eu acho que só para contextualizar aqui. Aí, Lucas, esse é o ponto que você e o usando o o SB para mim sempre trazem como o principal desafio. Vocês estão pensando como acertar o time do cliente. Para mim essa é a coisa mais difícil aqui dessa dessa frente, sabe? O time de qual o momento que ele tá mais propício a fazer um empréstimo top e a qualquer coisa do tipo, né? Então, aquela discussão que você tava falando sobre buscar os sinais que vão ser relevante para pra gente conseguir tomar esse tipo de decisão, esse para mim são os sinais mais difíceis aqui.

  
  

### **00:22:49**

  

**Thiago Goncalves:** Acho que só para contextualizar o que que é esse time quando a gente tava discutindo.

**Andre Zandona:** Ô, Ana Lu,dois pontos aqui. Eh, só para ver se eu entendi direito. Quando você fala ali ciclo diário pré-calcula a base inteira, eu tinha entendido que ou entendi que ele vai rodar, vamos dizer assim, eh, os dados e ver se alguma coisa mudou, algum gatilho muito importante mudou a ponto de rodar o modelo de novo, porque rodar o modelo entendo que tem um custo,

**Ana Lucia:** Угуm.

**Andre Zandona:** né? Eh, eu não quero assim, não que eu não queira, para mim eu quero, mas não me parece inteligente rodar o modelo todos os dias, né, sem necessidade, se não mudou nada ali na na vida do cliente. Então é isso, né?

**Ana Lucia:** É, eu acho que assim, o disparo ele pode ser diário e a própria camada de hub de oferta, acho que ela vai ter que ter algum nível de inteligência de separar o que que ela vai rodar de novo e o que que ela não vai rodar. O outro ponto é que eu não entrei ainda nesse mérito, mas adiantando.

  
  

### **00:23:53**

  

**Ana Lucia:** Então a gente imagina que tem uma coisa que precalcula essa base todo dia, mas que tem eventos gatilhos,

**Aurelio Saraiva:** Yeah.

**Ana Lucia:** né,

**Andre Zandona:** Isso.

**Ana Lucia:** que é uma nova dívida ou o cliente pagou alguma coisa com a

**Andre Zandona:** É isso aí. É isso aí.

**Ana Lucia:** gente, alguma coisa na garantia dele mudou, que deveria afetar a camada de dados e eu sabendo que a camada de dados foi afetada, eu de novo rodo alguma coisa específica para aquele cliente. Então, vamos supor que hoje no ciclo diário e etc tenha falado que puxa é legal você hoje mandar um push notification pro cliente porque ele vai entrar em atraso pra gente

**Andre Zandona:** Оa.

**Ana Lucia:** evitar que ele entre em atraso. Só que o cliente e a gente ia mandar isso para ele 10 da manhã, vamos supor, só que quando é 8 da manhã a gente recebe notificação de que o cliente pagou. Não faz sentido eu mandar essa mensagem 10 horas para ele, sendo que acabei de saber que ele pagou. Então, tem uma questão que é complexa, que a gente vai ter que resolver, que é isso.

  
  

### **00:24:55**

  

**Ana Lucia:** A gente vai ter que ter esse bet, mas ao mesmo tempo, o tempo todo, as ações do cliente irem atualizando. Então, putz, não manda mais as 10 isso aqui porque o cliente já pagou, tá?

**Andre Zandona:** Sim. É, F. Quer falar? Eu vou mudar de assunto aqui.

**Felipe Dias:** Não, eu só complementar que o que o Thiago comentou ali, vai depender muito do modelo, tá? O em relação ao custo, a gente pode ter um um modelo tradicional nesse fluxo aí que é super barato, sabe?

**Andre Zandona:** Sim.

**Felipe Dias:** E o que a comentou de tipo assim, eh, de, ah, a gente já tem um pré-calculado porque a gente fez num bet, a gente pode ter um fluxo online também, que é para atender esse outro requisito. Então, tipo, vai depender muito do requisito de negócio mesmo, do contexto do contexto de decisão, entendeu?

**Andre Zandona:** Tá? E aí na o que eu tava de novo discutindo o modelo aqui com com o Clud e eu cheguei num linha de pensamento que eu acho que a ideia original aqui do hub é ele cuspir, vamos dizer assim, esse hub de oferta, né, como você trouxe.

  
  

### **00:26:00**

  

**Andre Zandona:** Eh, mas eu queria entender se você chegou a pensar em não somente qual que é a melhor ação, mas também qual que é o melhor canal e qual que é o melhor horário. Essa inteligência hoje ela tá em outro lugar. Ah, boa. Já você já pensou nisso, ó. Eh, e aí a execução disso não fica aqui. A execução disso ficaria ali com o meu time, né, de control hoje, porque tem toda aquela questão de tronco, de número, qual que é o melhor número para usar, blá blá blá, mas a inteligência também ficaria aqui, né?

**Ana Lucia:** É, a, eh, acho que o primeiro ponto para trazer é, eu fui bem chata com o time sobre isso, eles quase me bateram. Eu falei assim: "Esqueçam o que tem, esqueçam tecnologias que temos, esqueçam os processos que temos e etc.

**Andre Zandona:** Perfecto.

**Ana Lucia:** Vamos partir de um desenho agnóstico à solução, agnóstico a áreas de como as coisas deveriam se comportar.

**Aurelio Saraiva:** M.

**Ana Lucia:** Estamos perto disso aqui? Eu diria que não. Estamos ainda, acho que bastante distante desse mundo aqui.

  
  

### **00:27:06**

  

**Ana Lucia:** Mas uma vez alinhada entre nós, depois lá com Ricardo, com o Sérgio, que onde precisamos chegar é aí, aí temos um caminho e aí provavelmente nesse caminho primeiro vai ser com o que temos e que vai ter alguns gaps, porque talvez uma coisa ou outra não chegue necessariamente nesse desenho, mas a gente vai desenhando essa jornada de como a gente vai chegar até lá,

**Andre Zandona:** Boa.

**Ana Lucia:** tá?

**Andre Zandona:** Perfeito, perfeito. E e um complemento dentro do time de contro, a gente já tenta rodar modelos para descobrir o melhor canal, melhor horário e tudo mais. Então, já tem uma certa inteligência ali que a gente pode puxar. Mas eu super concordo aí, não vamos olhar pro modelo atual, vamos criar algo super novo aqui,

**Ana Lucia:** M.

**Andre Zandona:** né? E aí a parte da modelagem,

**Ana Lucia:** เอ

**Andre Zandona:** voltando ali para cima, que é um ponto que o Lucas, o Esperanzini sempre traz, né, ou pelo menos me trouxe em algumas conversas aqui, que mora realmente a dificuldade, porque você tem tantas variáveis, eh, que esse modelo ele precisa ser bem parrudo, vamos para pela falta de palavra melhor, para cuspir aqui qual que é a melhor forma, é o melhor ação e percentualmente falando, né, nunca vai ser 100%, né, olha, existe Existe 64% do cliente se aceitar isso daqui não inadimpl mais e assim vai, né?

  
  

### **00:28:25**

  

**Andre Zandona:** Eh, eu tava até pesquisando sobre isso na internet e eu achei um uma empresa brasileira que se chama Simbi, não sei se vocês já ouviram falar, SNBE, que eles, a missão deles basicamente é sobre ciência comportamental e usando IA para simular o que que aconteceria se eu fizesse tal coisa, né? Então ela simula e aqui no site dele eles vendem que 92% de eh de assertividade com com a realidade, ela simula o que que aconteceria se eu tomasse aquela decisão. Então, nesse modelo, eu entendo que tem que ter uma inteligência desse tipo, né, que é algo bem, enfim, bem parrudo, de novo.

**Thiago Goncalves:** É, eu acho que só complementei nesse ponto ali no output, por exemplo, né, que tava comentando, a ideia ter ofertas e alternativas, né, tipo qual é a melhor oferta para aquele momento do cliente, mas quais seriam as outras possibilidades aqui. E aí a gente pode brincar um pouco com com essas com essas inteligências ali,

**Luccas Speranzini:** Não, depois eu vou compartilhar com vocês. Eu tinha feito no passado um MDzinho aqui com todos os conceitos do que conceitualmente deveria ser esse esse framework de decisão por MPV ou por VPL, né?

  
  

### **00:29:50**

  

**Luccas Speranzini:** Acho que é legal. Depois eu compartilho com vocês. Mas eu lembro que tinha um conceito legal que a gente separava que era tem dois desafios aqui, eh, que vem de capturar sinais de variáveis de um le de de dados. Um desafio é modelar a probabilidade e o outro que é a dinâmica, né? E são probabilidades são dinâmicas inclusive, né? Pro mesmo contrato naquele mesmo estado, ela pode mudar com o tempo, né? Porque probabilidade das coisas mudam. Eh, e aí é um p\*\*\* desafio. Mas tem uma outra que é modelar capacidade interna. aqui parte do do que vai acontecer da minha decisão depende da minha capacidade também.

**Thiago Goncalves:** Так.

**Luccas Speranzini:** A gente então a gente fazia uma árvore que dependia dessas duas coisas, tá? Uma é a modelagem da probabilidade das coisas acontecerem e é uma é a modelagem da capacidade de entregar alguma coisa. Uma influencia a outra, né? Vou dar um exemplo. Eh, se eu vou ter uma qual que é o tipo? Por isso que eu acho que pegar catálogo de ações aqui, decisões ajuda a exercitar o que que é que precisa ser construído.

  
  

### **00:30:49**

  

**Luccas Speranzini:** Ajuizamento é uma decisão complexa de se tomar. Essa decisão ela depende de probabilidade de coisas acontecerem, tipo o cliente ir à adimplência, não pagar, porque se ele pagar, curar, não preciso a juizar, tá ótimo, eu posso tirar ele. Tem probabilidade de inadimplência meio que que deve responder boa parte disso, mas tem uma outra parte que é bom, mas se eu acho que ele não tem capacidade eh probabilidade de de inadimplência, aliás, ele tem probabilidade de inadimplência, qual é a minha capacidade de recuperar? E a minha capacidade ontem é diferente da minha capacidade de hoje, que provavelmente vai ser diferente da minha capacidade amanhã. Então também esse é um é um dado que é dinâmico e que precisa est em alguma algum lugar aqui, acho que no desenho, que é meio que a nossa capacidade de executar coisas, a minha capacidade de retomar, a minha capacidade de de cobrar, a minha capacidade de fazer coisas que influenciam na probabilidade das coisas também. Então é meio que uma referência circular aí, Caio, para para pensar junto depois, mas só para para talvez seja legal colocar no desenho aí essa essa outra lógica.

  
  

### **00:31:53**

  

**Ana Lucia:** Boa. Vamos pensar. E sim, o que eu queria tentar fazer, bom, vou explicar a próxima camada aqui e até pro time, porque a gente falou ontem, eu só terminei o desenho hoje. Então, Prodtec como um todo, se vocês discordarem desse desenho, fica à vontade. É um grupo de trabalho, eh, a gente revisita. Mas depois eu queria que a gente pegasse uns dois casos aqui e a gente estressasse em conjunto em cima desse desenho, até para na apresentação da terça-feira eu queria colocar esses cases e meio que vou tentar, né? Não sei se eu vou eh ser bem sucedida nisso, mas tentar mostrar como é que esses cases rodariam dentro dessa arquitetura que a gente tá propondo, sabe? Eh, começa por aqui, vai por ali, dispara tal coisa, meio que pra gente validar. Yeah.

**Luccas Speranzini:** Só um outro outro comentário, eh, que talvez também seja legal colocar no desenho, é que na minha cabeça tá faltando um lugar aqui que fala sobre os targets aqui de decisão. No. E e da conversa que a gente vem falando, eu tô chegando sempre em dois, assim, é o que é a melhor decisão a ser tomada e quando e como.

  
  

### **00:33:06**

  

**Luccas Speranzini:** Então é meio que tipo, tá, eu vou fazer eh um ajuizamento, eu vou fazer uma renegociação, eu vou fazer, vou dar um desconto. Então assim, isso é o quê? Que é que é aonde eu tô maximizando o meu VPL, a minha decisão do que fazer. Eh, então é uma modelagem que tem como target maximizar o VPL dessas ações. Então isso é o modelo para mim, tá? Eu eu acho que é por isso que ali cai naquele onde tá modelo que tem eu sei que tem vários modelinhos ali que já estão construídos de propensão. Eu encararia isso como variáveis, tá? Eu encararia isso como ou variáveis variáveis modeladas, que até tem um outro lugar que tem isso, porque elas vão compor a o modelo mãe de decisão na minha cabeça. Elas isoladas, elas não ajudam muito a gente. Eu acho que o que a gente quer construir é que elas se tenham eh uma composição para resolver o modelo target. O modelo target é maximização de NPV de decisões. E aí tem um outro segundo modelo que é o que eu tava escutando, que acho super legal também, que fala sobre eh o que o o canal, por exemplo, o conteúdo desse canal, né, que aí tipo, tá, mas é melhor eu fazer via qual canal e e quando, né?

  
  

### **00:34:18**

  

**Luccas Speranzini:** Eh, p\*\*\*, melhor fazer via WhatsApp, via Tem um outro uma outra modelagem que aí fala sobre Ness Channel, alguma coisa assim, né? Mas o o best offer aqui para mim ele é ele é um modelo só que ele é composto por várias variáveis.

**Caio Quini:** Cara, acho que a gente tá bem alinhado, viu, Lucas? O essa essa visão é exatamente isso. O o os modelos que a gente tem hoje que indicam pra gente propensão, pensando num cenário ótimo assim, né? Eu tenho propensão para cada produto, eu tenho rentabilidade em cada produto, eu tenho probabilidade de aprovação em cada produto. Tudo isso deveria ser input para um hub de decisão. Tô tentando me adequar os nomes novos ali. Eh, pro hub de decisão que vai falar do o qu, né, que é o que você falou, o quando e o como. Aí vem nos hubs de baixo ali, né, que é do canal, do momento do dia, sei lá. E aí meio que parece que tá fazendo bastante sentido. Aí a gente vai meio que quebrando o que, o como, quando, baseado no que a gente tem, o que a gente não tem, a gente vai construindo para melhorar esse esse repertório de de possibilidades que a gente tem, né?

  
  

### **00:35:28**

  

**Caio Quini:** Eu fiquei pensando só no no que você falou lá no começo, que é o o que que a gente tem condição de oferecer, né? Porque sei lá, pode ser que de todas as coisas que a gente que a pessoa tá propensa, tem alguma das coisas que a gente ainda não é capaz de ofertar ou de de identificar até talvez, né? E aí isso vai ser um negócio que a gente vai ter que ir investigando e evoluindo também, né? M.

**Andre Zandona:** Eh, uma coisa que eu fiquei pensando aqui, eu concordo a princípio com essa separação, né, do que pro como aqui seria canal e horário e tal, mas para rodar o Q a gente vai precisar de praticamente as mesmas informações de dados e etc a gente vai precisar no como. Então meio que você roda duas vezes as informações para chegar tanto no que quanto no como. Tá certo que não são as mesmíssimas, né? Mas mas muitas delas no que você roda tudo e aqui no como você roda parte delas, né? Eh, e aí, lógico que eu tô entrando num ponto aqui muito técnico, mas se não faz sentido esse o que como saírem juntos no mesmo no mesmo lugar, sabe?

  
  

### **00:36:38**

  

**Andre Zandona:** Eh, enfim, acho que vale vale ficar só com esse ponto para quando for construir entender o que que é melhor. M.

**Caio Quini:** Ô, ô, Zandona,eu acho que na, na minha, eu concordo, na minha forma de enxergar isso aqui, é mais ou menos isso que você tá falando mesmo. a gente toda essa parte de dados e coisas calculadas e brutas e modelos, elas elas existem num lugar e aí a gente tá fazendo o hub de decisão primeiro, assim, é hub de decisão, depois hub de canal, meio que para criar um uma lógica, mas na prática elas acontecem simultaneamente e consultam os dados que forem necessários, né? E aí uma coisa meio que tga a outra de acordo com as próprias regras que a gente constrói mesmo, sabe? Não precisa necessariamente bater no primeiro, pega a saída, não precisa ser eh cíclico, acho que é o nome assim, sabe?

**Andre Zandona:** Sì.

**Caio Quini:** Não precisa uma coisa tá e eh engatada na outra.

**Ana Lucia:** Não precisa ser sequencial,

**Luccas Speranzini:** Sequencial.

**Ana Lucia:** né?

**Caio Quini:** Obrigado. É isso.

  
  

### **00:37:39**

  

**Andre Zandona:** Boa, boa. Beleza. Eh, então para para explicar tá ótimo. Só não interessa.

**Thiago Goncalves:** É, mas eu eu tenho um pouco de, mas depois a gente poderia ir para um exemplo, talvez, mas eu tenho um pouco de dificuldade de entender porque seria exatamente os mesmos dados, né? depende das mes informações pro pro modelo. Para mim podem sempre, quer dizer, são informações diferentes, mas é mais um uma visão aqui que eu posso estar limitando o meu

**Luccas Speranzini:** Eu tenho,

**Thiago Goncalves:** entendimento do da visão do canal. Eu

**Luccas Speranzini:** eu eu tenho uma sensação de que o potencial do desse segundo aqui, qual que é o melhor canal, qual que é o melhor momento, ele é muito menor. do que o potencial que o outro que a gente quer construir. Então, acho que não sei nem se a gente vale a pena de gastar muito esforço nesse segundo assim, sabe? Acho que o primeiro ele é muito saber o que oferecer. Eu acho que ele é 10 vezes mais importante do que o outro.

  
  

### **00:38:42**

  

**Luccas Speranzini:** M. Yeah.

**Thiago Goncalves:** concordo. Por isso que eu acho que esse daqui soluções de prateleira às vezes vão vai resolver a gente muito bem.

**Andre Zandona:** Eh, me permitam discordar, eh,

**Thiago Goncalves:** Ah.

**Andre Zandona:** chegar no cliente certo não é tão Yeah. fácil assim, chegar no cliente certo, na hora certa, pelo canal certo. Eh, eh, é bem difícil assim, os nossos dados de funil mostram isso, né? Eh, contato com sucesso, enfim. Então, eu, eh, é óbvio que o que a gente tá buscando aqui é o quê? E acho que esse tem que ser realmente o objetivo, mas esse daqui é quase tão importante quanto porque se eu tenho a melhor opção pro cara, mas não consigo falar com ele, não não adianta muito, né? É.

**Thiago Goncalves:** Mas isso também reforça para mim uma visão de separação, porque se são dois temas complexos, eu tentar resolver os dois junto, vai ser mais complexo ainda.

**Andre Zandona:** Não,

**Thiago Goncalves:** Ah.

**Andre Zandona:** eu só quis dizer que na hora de rodar o modelo me parece mais inteligente eu rodar meio que ao mesmo tempo, porque as informações são praticamente as mesmas, sabe?

  
  

### **00:39:49**

  

**Andre Zandona:** Eh, do que rodar um e daí rodar outro. Parece que você perde tempo e aumenta custo fazendo isso. Foi mais nessa linha que eu que eu trouxe.

**Thiago Goncalves:** Ah,

**Andre Zandona:** Mas daí é com vocês,

**Thiago Goncalves:** tá.

**Andre Zandona:** assim, eu sei que vão vão dizer.

**Ana Lucia:** É, eu acho que depois, conforme a gente for avançando paraas soluções, aí essas coisas acho que vão se abrindo. Eh, fica separado mesmo. Aqui é uma visão bastante abstrata. Nada impede de ser o mesmo lugar que roda uma coisa e roda outra. Aqui é mais uma organização lógica para todo mundo entender que, bom, temos algumas camadas, tem uma camada de dados brutos, tem uma camada de inteligência de oferta e tem uma camada de inteligência de canal e como essa oferta chega pro cliente, né? Tá? Aí eu sei que o Sérgio vai falar assim: "Tá, e agora como é que chegamos?" faz cenas do próximo capítulo. Em uma semana e meia a gente conseguiu chegar até aqui. Eh, agora a gente tem que avançar as conversas para entender o caminho até lá e começar a aprofundar em solução, né?

  
  

### **00:40:51**

  

**Ana Lucia:** Mas aqui em inteligência de canal, eh, a IT da conversa que a gente colocou ontem, falou ontem, eu mudei um pouco, tá? Queria até pedir o feedback de vocês, se vocês acham que o caminho é esse, se eu volto um pouco, mas coloquei uma camada muito parecida com a camada de oferta, que na verdade a gente tem modelos ali, que eu acho que a gente, eu não sei se hoje a gente já tem modelos em nessa questão dos canais de contact rate ali com Caio, mas me parece que deveríamos ter eh acessando também dados brutos, né? Então assim, ai o cliente deu opt in, não deu opt in, tem alguma preferência? Então aqui uma mistura tanto de modelos quanto de dados brutos e um hub de canal que ele sabe a oferta principal e as alternativas que saiu ali do hub de ofertas, mas que tem aqui alguma inteligência que consegue escolher que oferta vai em qual canal pro cliente, qual que é o horário que eu vou tentar o contato com o cliente, qual que é o canal, o o por exemplo o e-mail, o o número de celular e afins, aplica optin, frequência e tudo mais.

  
  

### **00:41:59**

  

**Ana Lucia:** Yeah. e faz uma personalização da abordagem, talvez até com base naquelas interações que a gente tem com o cliente. A gente sabe que normalmente o cliente pelas interações prefere eh uma oferta desse tipo ou prefere uma um tom de voz, alguma coisa, né, mais informal, menos informal, e a gente vai colocando uma inteligência. E aí o output desse hub de canal, ele é o plano de contato por plano de contato por cliente. E minha máquina bugou. Ela tá se mexendo sozinha, gente. Pera aí. Ela tá mexendo sozinha. Mas basicamente Mas basicamente sai qual que é a oferta em qual canal, qual horário, uma voz só pra gente evitar de ficar por diferentes canais ofertando coisas que não conversam pro cliente. E aí a gente de alguma forma chega no app, chega na web, chega nas réguas de comunicação, chega nos agentes, né, que a gente precisa também colocar aqui, consultor jurídico e tudo mais, tá? Yeah.

**Thiago Goncalves:** Eh, eu só dividindo aqui. Eu acho que aquele primeiro quadradinho ali, eu vou pegar depois um sínt se tem alguma outra coisa aqui que eu conheço e que eu posso agregar, mas eu acho que tem os modelos que o Zandonatrouxe que a operação já faz que a gente pode de alguma maneira trazer também para para dentro aqui dessa abordagem.

  
  

### **00:43:37**

  

**Thiago Goncalves:** sobre o rub de canal, que é o segundo quadrado ali, eu tenho dúvidas se eu concordo com o item dois, o escolhe qual oferta vai em cada canal, sabe? Eu acho que a oferta, que é a melhor oferta pro cliente, ela já vem do decision. Eh, tenho dúvida se é ali que ele deveria definir, ele deveria receber. Cara, essa é a melhor oferta. Se você não conseguir essa, você tem a opção dois e três. Eh, então eu acho que esse esse tópico dois eu fiquei nessa dúvida aí, tá? Os outros é o compadre, os outros primeiros sentido.

**Luccas Speranzini:** M.

**Andre Zandona:** É, concordo. Tava pensando aqui, Cami, eh, depois que isso aqui tiver batido o martelo, a gente vai precisar sentar e desenhar como que vai ser o fluxo de execução, né, para cada uma dessas ofertas, vamos dizer, né? Então, por exemplo,

**Thiago Goncalves:** Ah.

**Andre Zandona:** pode ser que a oferta seja ajuíza o cara. É, não é bem uma oferta, né? A gente vai, na verdade, ajuizar e vai avisar o cliente que vai aizar.

  
  

### **00:44:49**

  

**Andre Zandona:** E como que isso chega para você? Eh, como que eu aviso o cliente? Enfim, mas daí vamos esperar que bateu mais tela, né?

**Thiago Goncalves:** É,

**Camila Vilela:** É,

**Thiago Goncalves:** eu tenho só uma dúvida que eu tava pensando,

**Camila Vilela:** o Eh,

**Thiago Goncalves:** ô, perdão, Yeah. Você pode falar aí para responder ou não. Ja.

**Camila Vilela:** não, eu só ia falar que além disso, é o que eu mandei aqui no chat, é se a gente vai detalhar um pouco mais cada uma dessas coisas, porque eu acho que tá muito geral e a gente pode tomar decisão errada se a gente entrar nos pormenores. Então ali no avisamento a tá falando só de probabilidade de localização e eu não lembro qual que era o outro, mas por exemplo tem a probabilidade de condenação também de que se eu ajuízo eu posso ser condenado e aí eu tenho que pagar eh pro cliente. Tem umas questões de impedimentos que não tão assim. Depois a gente vai detalhar mais isso. Sim.

**Ana Lucia:** É,

  
  

### **00:45:41**

  

**Camila Vilela:** Boa noite.

**Ana Lucia:** é que minha visão é que aqui é um desenho macro e que a gente não vai ter neste momento ainda todos os detalhes de dessa camada de dados, todos os modelos e etc. é uma visão mais ampla que nos permita pensar numa arquitetura que ela vai crescendo conforme essas necessidades. Então, ah, a gente agora pro fluxo tal precisa criar um modelo assim, assim assado. É uma questão de criar um modelo, mas onde a gente tem que criar esse modelo tá definido e um lugar por onde vai sair essa decisão também tá pronto. Então, acho que foi o Aurélio que deu esse nome, que falou é pr e não é nosso objetivo não é daqui a pouco ter um quick win e colocar logo talvez alguma coisa disso aqui para rodar, mas na verdade construir uma plataforma e uma arquitetura que cada case vire o seu próprio quick win e não que a gente fique preso, sabe, amarrado a uma uma solução super detalhada agora e afins, mas eu acho que é bom a gente pegar uns dois cases. Depois vocês podem passar assim aqui pra gente até com um pouco de detalhe de como é que funciona alguns fluxos hoje e a gente bater contra esse desenho pra gente ver funcionaria contra esse desenho.

  
  

### **00:46:59**

  

**Ana Lucia:** Falta alguma coisa em cima do desenho.

**Thiago Goncalves:** Ah, eu concordo. E aí vai ser bem difícil lá na hora desvincular de soluções, né? Porque eles vão ficar tentando trazer pra solução, mas a gente tenta fazer esse exercício. Eh, putz, eu queria só voltar para aquele ponto dois sobre eu fiquei com uma dúvida, eu falei que deveria estar no decision hub essa decisão de qual é a melhor oferta teria fins, mas eu fiquei pensando aqui, né? Ah, pode pode descer mais um, por favor.

**Ana Lucia:** Eh, na,

**Thiago Goncalves:** É na parte de canais.

**Ana Lucia:** tá.

**Thiago Goncalves:** Isso. Tá ali, né? Escolhe qual oferta vai em cada em cada canal, né? Eh, não sei se foi a IA, talvez aí, mas eh escolhe a oferta que vai pro cliente no final das contas. E a abordagem não necessariamente é o canal, né? no canal, pô, talvez talvez a gente queira maximizar aqui uma coisa um pouco diferente. Só que eu fiquei na dúvida, né? Eu falei que, pô, isso daqui deveria ver qual é a melhor oferta a vista desse João Hum. Sim, mas qual é a estratégia de negociação em relação a isso, né?

  
  

### **00:48:13**

  

**Thiago Goncalves:** Tipo assim, p\*\*\*, eu vou ofertar isso agora porque eu tô nesse momento de ofertar isso e se na realidade isso é numa camada baixa, que é o próprio agente tomando esse tipo de decisão, sabe? Eh, se é o agente, entendendo quais são o output disso, pensando aqui mais no universo agêntico, menos no no ambiente tradicional, tá? Então, o primeiro a primeira camada ali que a gente tava falando, me entrega quais são qual é a melhor oferta para aquele cliente naquele momento de vida dele e quais são as alternativas. Esse segundo me entrega qual é a abordagem que eu posso utilizar para ele, eh, do ponto de vista de comunicação e personalização, quais são os melhores canais para ele atender, eh, e qual, sei lá, qualquer outra coisa do time e quais são os melhores horários para eu conseguir falar com aquele cliente, aumentar meu compact rate. No final, o agente, pensando no universo, agente que ele recebe essas duas ofertas e ele toma algumas decisões em relação a essas duas ofertas. Eu vou tentar todos os canais de uma vez, eu vou tentar eh no canal específico falar isso.

  
  

### **00:49:26**

  

**Thiago Goncalves:** Eu vou ofertar de primeira essa melhor oferta. Se eu entender que ele não tá convergindo para essa melhor oferta, eu vou tomar uma ação dois ou três e afins. Fiquei com essa dúvida se esse ponto dois talvez ele não tá numa camada abaixo ali da inteligência do próprio agente de negociação ou do próprio agente de seio ou não sei afin isso quando a gente tá falando no universo agêntico, né?

**Andre Zandona:** Eu concordo, mas isso não estaria aqui, Tati. Não é uma decisão do huber uma decisão do

**Thiago Goncalves:** Não, não é uma decisão do hub, é uma decisão numa camada gente, uma camada

**Andre Zandona:** agente ou do humano, vamos dizer, enfim, ele tem essa listinha ali, ó, você quer fazer isso agora? Ah, não, não quero. Olha, mas eu tô com uma outra opção aqui. Aí, beleza, ele vai usando os argumentos, né? Eh, mas concordo que não tem que tá aqui, tem que estar no agente.

**Ana Lucia:** Mas aí, deixa eu ver se eu entendi. A gente então nessa camada aqui teria um output que nem conhece a oferta, conhece melhores canais, probabilidade de contato e etc.

  
  

### **00:50:33**

  

**Ana Lucia:** e alguma coisa depois disso, que pode ser um agente, por exemplo, soma a oferta com o output dessa camada de inteligência de canal e decide o que vai comunicar onde seria isso?

**Andre Zandona:** Não.

**Thiago Goncalves:** Não sei se é exatamente isso. Eu tô pensando, tá? Eu também não tenho solução aqui não. M.

**Andre Zandona:** O que o que vai comunicar já tá decidido. onde e e que horário já tá decidido aqui. aqui pelo hub de canal, o agente ele ou o humano, enfim, ele só vai ter a liberdade de nesse horário, nesse canal, ele conseguiu falar com o cliente, que é o ideal, né? Porque o hub canal vai dizer isso, ele só vai ter a liberdade de ter várias opções ali no no cardápio dele, no menu dele. Em que sentido? ele, óbvio, tem que começar pela primeira, porque a primeira é a que traz o o melhor retorno pra gente. Mas caso o cliente não aceite, e aí a gente precisa entender que qual que é o limite entre, tá, você não aceitou, eu vou passar para pra segunda opção ou não, enfim, tem um aprendizado aqui.

  
  

### **00:51:35**

  

**Andre Zandona:** Mas caso o cliente não aceite a primeira e a gente entenda que faz sentido ir pra segunda, o agente ter essa essa essa possibilidade, enfim, e ter essa informação vinda do hub de ofertas de olha, então que que você acha de fazer tal coisa, né? É, mas tem aprendizados aqui, porque às vezes a primeira é é muito boa e a segunda é muito ruim, já de cara, dependendo do do cliente. E aí eu nem quero ofertar a segunda. Então eu tenho que entender aqui como a gente limita isso. A gente vai aprendendo fazendo, né? M.

**Luccas Speranzini:** É, eu eu penso meio parecido com o Ti, assim, eu acho que assim, eu tenho um pouco de dificuldade de entender qual é a decisão do melhor canal, assim, isso isso para mim é um pouco mais difícil de entender, mas eu acho que essa decisão de abordagem, de como abordar, ela total fica em outra camada, assim, fica na camada do canal. No agente é fácil de pensar no conversacional, né? Tipo o output do do modelo inicial lá, o primeiro, ele sempre tem que ser um ranqueamento de probabilidades, né?

  
  

### **00:52:59**

  

**Luccas Speranzini:** Eh, a probabilidade de eu maximizar a minha a minha meu NPV daquele cliente naquele estado, naquele momento, é 50% com o a opção é 45 com a opção dois, é 40 com a opção três. Então, provavelmente você tem um trash até onde você pode negociar, né? p\*\*\*, para no 40. Isso para mim é o output. Isso, isso que tem que cuspir o modelo. O agente, por exemplo, que é fácil de pensar, ele absorve isso e aí ele vai trabalhar com isso, né? E ele pode até mudar a a de acordo com a conversa que ele tá tendo, vamos imaginar que ele tá tendo uma conversa lá e p\*\*\*, ele já capturou, porque ele vai ter uma outra inteligência do agente, né? capturou que p\*\*\*\*, a opção um não vai entrar, não vou nem falar, não preciso, não vale a pena nem falar porque senão vou perder o cliente, porque isso isso parte de um princípio mais de negociação, mais de pit, né? Então, p\*\*\*, nem vale a pena usar a opção um. Talvez eu já v para direto paraa opção dois.

  
  

### **00:53:58**

  

**Luccas Speranzini:** Isso está na inteligência do canal, né? Do agente é o mais fácil de pensar, eu acho. Então eu separaria assim, o output é sempre uma árvore de de probabilidades ranqueada e a e a camada de inteligência tá tá do do da abordagem do pit de conteúdo, acho que tá ali. Aí provavelmente tem alguma coisa no no interim dessas duas coisas que é que é que que a que é a inteligência que hoje tá em Control Desk, né? Tipo que é se eu mando mensagem, não mando mensagem, que horas eu mando mensagem. Eh, p\*\*\*, aí sim, eu concordo que tá, talvez tem alguma coisa aqui, mas eu tinha levantado a mão para falar uma outra coisa. Eh, tava tentando exercitar aqui, tem algumas decisões ou algumas eh modelagens que provavelmente vão esbarrar em regras de regras duras, regras de políticas, regras de elegibilidade. em algum lugar, eu não sei se tem que estar nesse nesse desenho aqui, mas em algum lugar isso tem que chamar regras também, né, para para compor a decisão.

**Ana Lucia:** Eu acho que é o próprio hub, né?

  
  

### **00:55:00**

  

**Ana Lucia:** O hubi de alguma forma parametrizadas e os

**Luccas Speranzini:** Ah, tá ali. Aham.

**Ana Lucia:** modelos e tipo um motor,

**Luccas Speranzini:** Isso, isso.

**Ana Lucia:** só que o motor deu eh gatilhos na agendas ondou na tava.

**Luccas Speranzini:** Tem

**Ana Lucia:** Quando eu falei motor, o pessoal falou: "Não, isso é o passado". Então a gente mudou para hubir essa questão.

**Luccas Speranzini:** põe a gente, põe a gente em tudo que aí você vai deixar todo mundo feliz.

**Ana Lucia:** É.

**Luccas Speranzini:** É tudo agêntico,

**Ana Lucia:** Hub agênico de ofertas.

**Luccas Speranzini:** é tudo loop recursivo. É,

**Ana Lucia:** Isso,

**Luccas Speranzini:** se você falar esses termos,

**Ana Lucia:** isso.

**Luccas Speranzini:** tá todo mundo feliz.

**Ana Lucia:** Exato. Exato. Aí eu usei o termomotor, disparou gatilho de passado e tal,

**Luccas Speranzini:** Entendi.

**Ana Lucia:** mas eu entendo que aqui é é o que tá aqui, ó. Aplica políticas alçadas e regras duras e chama modelos,

**Luccas Speranzini:** É isso aí. É isso aí.

**Ana Lucia:** né?

**Luccas Speranzini:** Beleza,

**Ana Lucia:** No final tem uma mistura aqui, tá?

  
  

### **00:55:47**

  

**Ana Lucia:** Não.

**Luccas Speranzini:** cara. Uma pessoa boa para para trocar aqui é a o cara que tá fazendo o modelo, o André. O André lá da Karina. Eu acho que valeria trazer ele pras discussões. Ele é super técnico, tá lá na fazendo modelagem, mas normalmente quem faz o modelo, né, cara, quem talvez tenha mais essa p\*\*\*, o que que eu vou precisar, qual que é o tipo de de demanda que eu preciso. Acho que é bom ter essa perspectiva dele também, tá?

**Ana Lucia:** Eu não conheço esse rapaz ainda.

**Caio Quini:** Ele fica numa caverna trancada e só entrega os modelos. A gente não deixa ele sair,

**Luccas Speranzini:** Exato.

**Caio Quini:** porque é muito muito importante o que ele faz.

**Luccas Speranzini:** Eles eles ele só fala

**Ana Lucia:** Você ficam passando uma pizza debaixo da porta. É isso.

**Caio Quini:** É isso.

**Luccas Speranzini:** letras gregas.

**Ana Lucia:** Entendi.

**Luccas Speranzini:** Difícil de entender. M.

**Ana Lucia:** Coitado. Maldade. Tá bom. Então, falta 4 minutinhos. Eh, que que eu vou fazer de novo?

  
  

### **00:56:44**

  

**Ana Lucia:** Vou pegar os nossos inputs, gerar uma nova versão aqui do desenho, mandar no canal. Eh, vou pedir que vocês vejam com atenção. Qualquer coisinha mandem lá no canal Assin e tudo mais. Eh, Camila falou que já mandou, né? Eu eu só ainda não consegui tempo, tá Camila, mas eu vou ver depois com calma o seu case. Aí, Zandona e Lucas, se vocês tiverem um outro case interessante para mandar detalhado um pouco de passo a passo, meio que eu queria ver se eu conseguia gerar alguma coisa que estressa, como é que funcionaria esses dois cases em cima dessa visão aqui pra gente também não ir com algo super genérico só. E aí eu também vou gerar amanhã uma parte mais texto mesmo para pautar a agenda, para somar um pouco com esse desenho e virar é o conteúdo da agenda da terça-feira. Mas aí eu vou falando com vocês ali pelo canal. Se entre amanhã e segunda a gente achar que precisa de mais algum alinhamento, a gente pode ir combinando também.

**Andre Zandona:** Tá.

**Ana Lucia:** Faz sentido?

  
  

### **00:57:45**

  

**Luccas Speranzini:** Boa.

**Andre Zandona:** Quando você,

**Ana Lucia:** Alguém tem uma proposta diferente?

**Andre Zandona:** quando você diz case, você fala case mesmo assim, tipo, um cliente que tá em tal situação.

**Luccas Speranzini:** Isso.

**Ana Lucia:** Isso.

**Luccas Speranzini:** Eu acho que precisa fazer exatamente isso. Eu concordo 200%. Eu acho que p\*\*\*, precisa pegar assim, ó. Imagine um um cliente que tava em 19 dias de atraso ontem, foi para 20. Então, teve essa essa movimentação de um cliente que tava em 19 para 20. Aí hoje eu tenho que tomar uma decisão sobre esse cliente. Ontem eu tomei uma, hoje eu vou ter que tomar outra. Essa decisão, eh, ela requer saber mais sobre esse cliente. Bom, então ele tá em 20 dias de atraso, ele tava em 19, ele ele tem as características XYZ, ele tem um contrato já amortizado em três parcelas. Esse cliente aqui, ele tem um carro que tem um valor do veículo que tá depreciado em 20%. Esse cara, ele tá, ele acabou de se endividar mais no Bassen. No último, na última lista do SR saiu que ele se endividou mais.

  
  

### **00:58:41**

  

**Luccas Speranzini:** E então, e aí provavelmente, p\*\*\*, tem um monte de coisa aqui. E aí, bom, o que que eu posso fazer com esse cliente? Eu tenho um catálogo de ações que eu poderia fazer com esse cliente e canais que eu posso contactar. Ah, p\*\*\*, eu posso eh contactar via agente, eu posso só esperar ele falar comigo, eu posso colocar alguma coisa no app lá, ou eu posso estimular produtos de renegociação, reestruturação. Aí, quais são esses produtos hoje pela política? Pá, pá, pá, pá. Acho que eu tentaria fazer essas essa esse caminho todo aí bem detalhado.

**Andre Zandona:** É, e uma coisa que eu adicionaria é um cliente, exatamente como esse que o Lucas falou, com 19 dias, pela primeira vez ele tá atrasando. Agora,

**Luccas Speranzini:** Uhum.

**Andre Zandona:** um cliente que tá com 19 dias também, só que ele já atrasou e já chegou em 19 dias cinco vezes,

**Luccas Speranzini:** Recorrente.

**Andre Zandona:** é,

**Luccas Speranzini:** É.

**Andre Zandona:** decorrente, né? Como que a gente trata essa essa diferença, né?

**Ana Lucia:** Tá bom? Aí eu conto muito com a ajuda de vocês de descreverem esses cases ali no canal, se possível até amanhã, mais ou menos de manhã ali, que aí eu vou tentando complementar e vou compartilhando essas prévias do material com vocês ali no canal. E de novo, se a gente achar que precisa de mais um fórum síncrano antes, a gente chama.

**Andre Zandona:** Boa. Ah.

**Ana Lucia:** Beleza,

**Andre Zandona:** Muito bom. Vamos para cima.

**Thiago Goncalves:** Beleza.

**Ana Lucia:** vamos. Valeu. Obrigada, viu, gente? Bom almoço aí.

**Thiago Goncalves:** Ciao.

**Luccas Speranzini:** Valeu,

**Rodrigo Silva De Carvalho:** Valeu,

**Caio Quini:** Gente,

**Luccas Speranzini:** bom, moço.

**Rodrigo Silva De Carvalho:** po.

**Caio Quini:** é nós.

  
  

### **A transcrição foi encerrada após 01:00:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr