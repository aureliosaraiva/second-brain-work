# **ð Observações**  

 dez. 9, 2026

## **Check point Modernização** 

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com)

Anexos [Check point Modernização ](https://calendar.google.com/calendar/event?eid=MHJraTk2b2poNTEyY21zdXZpdWZ0N2lxaTRfMjAyNjEyMDlUMTIzMDAwWiBnYWJyaWVsYS5tYXJxdWVzMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?usp=drive_web&tab=t.t3s3ywmqd5wl) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1Riha1H7jUoqjLcUK0E9p-NmxfPetML2b4hWwIhxx504/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Revisão da conversão de perfis e status do rollout com ajustes operacionais definidos para janeiro  
  
**Conversão de Perfis e IQ**  
Perfis ouro e não isentos superam a conversão esperada. IQ externo gerou perda estimada em 1 milhão com rollout mantido.  
  
**Status do Rollout e Fluxos**  
Topup apresenta conversão superior dependendo de checagem. Workflows de edição de dados exigem unificação para evitar problemas operacionais.  
  
**Estratégia de Fallback e Crédito**  
Fallback será religado em formato inteligente para otimizar capacidade. Time de crédito apontou impedimentos exigindo ajuste no orquestrador.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Implementação da regra de grayzone no orquestrador** A proposta de aplicar regras de grayzone de ticket no orquestrador foi debatida e deixada pendente de confirmação com a engenharia devido a preocupações sobre políticas de risco.

  

## **Alinhada**

  - **Inclusão do perfil ouro no rollout** A equipe alinhou a inclusão do perfil ouro não isento no rollout do sistema, aceitando a perda financeira inicial e planejando resolver os problemas em paralelo.
  - **Centralização exclusiva do atendimento na IA** Ficou estabelecido que o atendimento inicial será 100% realizado pela inteligência artificial, que fará o transbordo para o consultor apenas quando necessário.
  - **Desligamento temporário do mecanismo de fallback** A equipe alinhou o desligamento do fallback por uma semana para identificar lacunas não mapeadas e direcionar o desenvolvimento.
  - **Religamento do fallback em formato inteligente** Foi acordado o religamento do fallback em formato inteligente a partir do dia seguinte, aplicando-o exclusivamente a casos elegíveis na arquitetura atual.
  - **Cronograma de expansão gradual do rollout** A equipe definiu o cronograma de aumento progressivo do rollout da PQ por semana, culminando no rollout de 100% e inclusão do B2B em 11 de janeiro.
  - **Condicionamento do rollout de garantidor e B2B** Ficou decidido que o rollout do garantidor e B2B será condicionado à equivalência de suas taxas de conversão com a esteira atual, mantendo-os isolados se o desempenho for inferior.
  - **Ajuste no direcionamento de leads com IQ elevado** A equipe alinhou a remoção do direcionamento automático para a mesa de análise nos casos em que o IQ for maior que o valor aprovado.
  - **Extensão do prazo de restrição para topups** Foi acordado o aumento do intervalo de restrição para novos topups de dois para sete dias, garantindo a captura correta do saldo devedor do contrato anterior.

  
  

### **Próximas etapas**

  - \[Time de Analytics\] Analisar Perda IQ: Realizar análise sobre o valor de 1 milhão perdido em IQ externa.
  - \[Tatiana Nogueira\] Verificar Leads: Confirmar com Ronaldo se os leads do parceiro vivo estão passando corretamente pela esteira.
  - \[Renan\] Estruturar Workflows: Analisar com Marcelinho o formato ideal para unificar os workflows de first flow e topup.
  - \[Tatiana Nogueira\] Verificar Fallback: Validar com Filipe a prontidão do formato inteligente de fallback para a migração.
  - \[Tatiana Nogueira\] Confirmar Orquestrador: Validar com Renan se a lógica de aprovação automática de tickets deve ser inserida no orquestrador.
  - \[Renan\] Investigar Zorro: Analisar os problemas de instabilidade relatados na fila da Zorro para o time de crédito.

  
  

### **Detalhes**

**Conversão e Desempenho de Perfis (Ouro, Não Isentos e IQ Externo)**: Tatiana Nogueira apresentou os números atualizados de conversão para janeiro, destacando que ouro e não isentos superam a conversão esperada, registrando 5,89 na esteira atual versus 5,22 na nova ([00:00:00](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.csgs3to1uq1y)). O IQ externo apresentou conversão semanal abaixo da esteira atual, gerando uma perda estimada em 1 milhão, mas a inclusão no rollout foi mantida para resolução em paralelo ([00:00:24](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.wbyg5u7thn3a)). Para mitigar a queda no IQ externo, Tatiana Nogueira explicou que o tempo de expiração do contrato foi ajustado de 15 para 30 dias para igualar a esteira atual ([00:01:34](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.ogoajbym0w3v)). Adicionalmente, o atendimento foi centralizado 100% na IA com transbordo condicional para consultores ([00:02:19](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.7tvn7yc3cdhd)). Tatiana Nogueira estipulou que, caso a IA não apresente desempenho satisfatório nesta semana, o atendimento será revertido para consultores visando uma avaliação justa com a esteira antiga ([00:03:46](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.gs5l0vkrmd83)).

-----

**Status do Rollout para Topup, Garantidor e B2B**: Tatiana Nogueira relatou que o Topup apresenta conversão semanal superior à esteira atual, dependendo apenas de uma dupla checagem de crédito ([00:00:49](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.ckc1z8urdvnp)). Os perfis de Garantidor e B2B permanecem fora do rollout inicial enquanto o time desenvolve as funcionalidades, havendo testes iniciais com o parceiro Vivo que alcançaram cem por cento de inclusão, embora leads sinalizados pela equipe de motor precisem de validação com Ronaldo ([00:01:10](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.y0ojg6mfvvas)). Tatiana Nogueira ressaltou que a inclusão definitiva de Garantidor e B2B está condicionada ao desempenho da conversão se igualar à esteira atual ([00:13:03](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.w0qd3zv5tgtv)). O rollout total com B2B está planejado para o dia 11 de janeiro, após testes incrementais ([00:11:04](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.fcnr7n3rhxdt)).

-----

**Alinhamento de Fluxos de Trabalho para Edição de Dados**: Tatiana Nogueira apontou preocupações com a separação entre o fluxo de edição de dados para first low e para topup, visto que operam em workflows distintos que exigem ajustes duplicados, como na política de isenção de endereço ([00:04:34](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.98q95vo4zdty)). Aurélio sinalizou a necessidade de unificar os workflows para evitar problemas operacionais decorrentes de equipes atuando em frentes separadas ([00:05:17](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.bnvm2i6jvfca)). Tatiana Nogueira encaminhou a demanda para Renan alinhar com Marcelinho, que retornará da licença paternidade, com priorização definida para o mês de janeiro ([00:06:31](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.ivxsiuhwnrij)).

-----

**Estratégia de Fallback e Cronograma de Rollout**: Tatiana Nogueira apresentou o impacto de desligar o fallback, indicando perdas expressivas em originação conforme o percentual de leads afetados, variando de 2,9 por cento para cinco por cento de corte até 21 milhões para trinta por cento ([00:07:37](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.1h9cynrnhyk6)). Em alinhamento com SVE, a estratégia adotada consistiu em desligar o fallback por uma semana e religá-lo em formato inteligente, acionando-o exclusivamente para casos atendíveis na arquitetura atual, como ausência de Garantidor, poupando rejeições por fraude ou desistência ([00:08:15](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.t60q73qoy7gt)). A medida visa otimizar a capacidade operacional dos consultores e analistas, permitindo a expansão gradual do rollout de dez por cento a partir do dia 14 de dezembro até atingir sessenta por cento em 28 de dezembro ([00:09:40](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.j5jcboxoniha)). Tatiana Nogueira explicou que o rollout alcançará cem por cento no dia 11 de janeiro, data em que Renan e Tatiana Nogueira retornam das férias, mantendo o fallback ligado durante todo o mês de janeiro como válvula de escape e desligando-o em fevereiro ([00:11:24](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.r00pw4mcukj4)). Tatiana Nogueira e os participantes discutiram que volumes baixos em determinados perfis podem gerar distorções estatísticas devido à lei dos pequenos números, justificando o aumento do percentual de rollout para obter maior precisão ([00:14:38](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.7nefe36x2zky)).

-----

**Impedimentos do Time de Crédito e Ajustes no Orquestrador**: Tatiana Nogueira destacou que o time de crédito apontou impedimentos para o rollout, especificamente relacionados à aprovação automática para tickets mais altos que deveriam acionar zonas cinzentas via motor e pricing, exigindo um ajuste provisório no orquestrador ([00:15:42](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.b4md5auuktop)). Tatiana Nogueira e participantes debateram os riscos de inserir regras de risco no orquestrador, combinando validações adicionais com Renan e Riquinho ([00:16:35](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.5mo6h6sqzyn1)). Adicionalmente, foram reportadas instabilidades na fila da Zorro em crédito e casos em que leads com IQ superior ao valor aprovado caíam para a mesa, problema que será corrigido ([00:17:35](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.c5c8r03ulpr7)).

-----

**Automação de Notas, Fila Zorro e Topup**: Tatiana Nogueira detalhou a necessidade de automatizar o preenchimento de notas de forma padronizada para lidar com o aumento de volume, alinhando um formato intermediário com preenchimento manual de números antes da automação total ([00:18:12](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.aaimfzdk47y2)). Em relação ao topup, Tatiana Nogueira explicou que ocorriam negativas indevidas porque o sistema não dispunha de tempo hábil para puxar o saldo devedor de contratos recentes em service ([00:18:40](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.tvvfftx7574h)). Para solucionar o problema, o intervalo foi ampliado para sete dias, garantindo que solicitações posteriores a esse prazo obtenham o contrato correto de service ([00:19:44](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.ihctgxbt37f0)). Por fim, formalizações em comitê, refluxos para crédito e gestão de múltiplas pendências foram mapeados para tratamento na expansão para trinta por cento ([00:20:06](https://docs.google.com/document/d/1SsCpAaPBOOudfteC9INqMOpJ2iqxALtN2ITSQOHSpkM/edit?ouid=108913238464406425154#heading=h.71nedhes4hgi)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=kgmZCpqT-A-82E2eoHRlDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 9, 2026

## **Check point Modernização  - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** um cloud. É, não tinha de language, tá? Eh, mas em janeiro a gente não pode mais impactar originação. E aí a gente trouxe os números atualizados, tá? Então, ouro, não isentes continua praticamente batendo aqui a conversão. 5,89 na esteira atual versus 5,22 na nossa. Então, tá tranquilo. O I externo tá abaixo, eh, tá 1,93.

  
  

### **00:00:24**

  

**Tatiana Nogueira:** E aí aqui quando a gente olha no semanal não é 03, é 04. Então, melhorou, mas ainda tá bem longe do que é o da Esterator. Então esse é um perfil que nos preocupa e o máximo que a gente vai acontecer é isolar ele do rollout, mas a ideia é a gente olhar como que tá a conversão dele hoje para daí se tiver OK, a gente coloca no bolo do rollout ou outra análise que eu pedi para analític perda de que externa é 1 milhão.

  
  

### **00:00:49**

  

**Tatiana Nogueira:** Ah, beleza. Então põe no bolo, mesmo perdendo 1 milhão, a gente vai resolver e vai resolvendo em paralelo. Uhum. Topup já tá aqui, tá um pouquinho abaixo, mas quando olha no semanal já tá superior. Então a conversão eh só tem eh um ponto ali eh que eu tô alinhando, mas acho que tá OK pro Rollout, só preciso do double check de crédito.

  
  

### **00:01:10**

  

**Tatiana Nogueira:** E Garantidor e B2B ainda eh estão de B2B Garantidor está de fora, o time tá desenvolvendo. E aí esse eu queria falar um pouquinho depois. E B2B eh a gente ligou ontem para o parceiro vivo. Uhum. E aí colocou 100% deles. Eh, o pessoal de motor já sinalizou pra gente alguns leads que entraram, eu passei pro Ronaldo, a gente não tá enxergando eles, então tá meio esquisito.

  
  

### **00:01:34**

  

**Tatiana Nogueira:** Então, só preciso entender hoje com o Ronaldo se tá passando, se não tá, se tá com algum problema. E a ideia mesmo a gente entender se tá com algum problema na esteira, tá? Eh, aí aqui é só a visão semanal, então mostrando ouro não isent equalizar. Ligação. Ah, vai lá. Entendi que uma migração, falei: "Nossa, ouro e não isentes equalizado, o IQ externo distante, mas evoluindo." E aí que o que fez evoluir foi a questão que a gente ajustou o tempo de inspiração do

  
  

### **00:02:02**

  

**Tatiana Nogueira:** contrato de 15 para 30 dias. Então tá igual a este atual. E aí a inspiração que que impactava? O cliente tá vai indo atrás do boleto, a gente já descartava antes dele mandar o boleto pra gente. E aí teve um ajuste também que a gente fez semana que vem, semana passada, que a gente acha que vai melhorar essa semana.

  
  

### **00:02:19**

  

**Tatiana Nogueira:** Eh, sobre o atendimento, a gente tava conflitando o atendimento da IA com do consultor. Agora a gente deixa 100% na IA e a IA transborda, se for o caso, pro consultor. Uhum. Então, espero muito que hoje quando for olhar esse número já esteja na casa dos 1,5%. Claro. É, mas o o a diferença entre o IC externo, porque o IK externo é aquele que o usuário precisa entregar pra gente um boleto pago.

  
  

### **00:02:46**

  

**Tatiana Nogueira:** É só boleto e a gente desconta e a gente paga. Isso. Tá. E aí é basicamente esse fluxo de receber o o boleto do do cliente que tá no no caminho dessa conversão. Isso. Ah, é uma jornada mais complicada. Ela já tem uma baixa conversão porque o cliente desiste. Às vezes o valor que ele vai receber é menos do que ele esperava.

  
  

### **00:03:09**

  

**Tatiana Nogueira:** Daí ele fala: "Então não quero". Então eh a burocracia de ter que ir atrás do boleto, né? Pois é, mas isso acontece na antiga também. Então não deveria ser essa ter distância. Eu ponto que você tá dizendo que espera que com isso a gente já é o que tava diferente das esteiras era isso do atendimento consor versus IA.

  
  

### **00:03:26**

  

**Tatiana Nogueira:** Agora, realmente não tem nenhuma diferença assim que justifique a queda. Quando a EA também tá atendendo dessa maneira no na esta antiga eles. Eh, eu acho que não. Bom ponto. Eu não sei se na exteral ou a gente atende e que extern. Pois é. Porque porque aí a gente vai ter a essa diferença pode ser atribuída aí, ó.

  
  

### **00:03:46**

  

**Tatiana Nogueira:** Mas o que que eu combinei com o pessoal de, né, eles mudaram esse semana passada. Se essa semana não tiver performando bem com a IA, eu vou tirar da IA e jogar pro consultor, entendeu? E aí a gente avalia, porque aí sim a gente tá avaliando com a esfera antiga. Exatamente. Sim. E aí, porque a decisão aí não é tirar o não do rollout, o rollout, mas a gente vai colocar IA ou não desse momento.

  
  

### **00:04:08**

  

**Tatiana Nogueira:** Boa. Eh, aí aqui top, né, mostrando aqui que já tá igual a conversão, então tá tranquilo, mas ainda tá de fora. Topup garantidor e Topup B2B. Tá em desenvolvimento, mas eh a ideia é ficar pronta agora em dezembro. Eh, mas eh ainda tá de fora esses dois perfis. Outra coisa que tá de fora, que eu tô um pouco preocupada, mas não, ninguém me sinalizou desse desse ponto para top, edição de dados.

  
  

### **00:04:34**

  

**Tatiana Nogueira:** Tudo que a gente tá fazendo de edição é para fome. A top não teria que fazer separada. Então é é isso que preocupa, porque deveria ser uma coisa só, sabe? É que são dois workflows, é um workflow de first blow e um workflow de top, tá? Então tem que ajustar o workflow. Vou te dar um exemplo.

  
  

### **00:04:53**

  

**Tatiana Nogueira:** Eh, se eu permitir editar o endereço, eh, eu tenho, o orquestrador ele tem que entender isso e rodar a política de isenção de endereço. E se ele não for isento, ele tem que comprovar, tem que mostrar o componente de comprovação de residência e ele o cliente mandar o comprovante. Então, eu tenho que ajustar isso no workflow de first llow e no workflow de top, entendeu?

  
  

### **00:05:17**

  

**Tatiana Nogueira:** É, são porque o workf top a gente exenta mais coisas. Eh, não é nem isso. Eh, quando a gente foi criar a estrutura de top, decidiu ter dois workflows. E aí é o que o Aurélio trouxe ontem, né? Ele falou: "Tatti, tem que ser uma coisa só para quando ajustar para first low também refletir para top não ter um time atuando um e o outro que dá problema que tá dando agora." estava conversando que foi

  
  

### **00:05:43**

  

**Tatiana Nogueira:** no passado, isso foi importante pra gente conseguir avançar, mas at falei que daí eu até falei: "Ixe, Aurélio, pra renegociação, extensão de prazo, a gente tá criando um novo aqui, ó". Eh, daí ele falou: "Então vamos ver isso". Não, eu concordo porque eu coloquei o Edu na conversa. Sim, eu concordo porque assim, eh, imagina, a gente a gente tem que duplicar, triplicar a feature dependendo de um, é, coisa de um atributo do Isso tá ruim, porque é basicamente um atributo, né?

  
  

### **00:06:11**

  

**Tatiana Nogueira:** Porque assim, imagina que a é a o segmento, né, na visão do do até do do Sérgio e tal, que provocou isso isso tudo lá atrás, é assim, uma reestruturação e uma estruturação deveriam ser a mesma coisa. Sim, né? E não tá. É, é isso vai, é meio que não sei se é um débito técnico, né?

  
  

### **00:06:31**

  

**Tatiana Nogueira:** Daí eu já pedi pro Renan puxar ali com o Marcelinho, que o Marcelinho vai sair de licença paternidade e para já entender qual que é o melhor formato e a gente priorizar em janeiro isso. Eh, então, mas isso não é uma coisa que em janeiro é o mês que a gente não pode perder originação. Será que é?

  
  

### **00:06:48**

  

**Tatiana Nogueira:** Não, mas aí vou te mostrar daí a janeiro a gente ainda tem fallback como um resguardo ali, uma estratégia de não impactar originação. É, mas é quanto que a gente deixa de impactar a originação com fallback, porque ele ele também tem uma perda extra pelo fato da pessoa que começar de novo um fluxo, né? Ou nesse caso diferente, não é?

  
  

### **00:07:10**

  

**Tatiana Nogueira:** Aí é o que mostra nesse slide. Então o fall, converte, né? Então ele tá sendo efetivo mais menos que a estera atual. Tem uma perda, mas há uma perda esperada, né? Eh, e aí a que mostra os gargalos, que é na parte da eh de formalização ali, por falta de fat, então a edição de dados que a gente ainda tá viabilizando e o a parte de refluxo que a gente

  
  

### **00:07:37**

  

**Tatiana Nogueira:** tá evoluindo, né? É, então esses continuam sendo os gargalos. Eh, aí o, pera aí que senão vai desligar. Nesse slide ele mostra tipo ah, ai meu Deus. E se eu fizesse o fall? Eh, se eu desligasse o fall aquele 5% dos leads, a gente teria um impacto de 2.9 em originação. Se eu aumentasse para 10% já, eh, da PQ, né, dobrasse, eu já teria uma perda de 7 milhões aí e assim por diante.

  
  

### **00:08:15**

  

**Tatiana Nogueira:** Se aumentar para 20 eu perco 14. Se aumentar para 30, eu perco 21. É muito. Então, o que que a gente propôs aqui, né, que daí foi o que a gente bateu com martelo com SVE. Eh, vamos desligar o fallo por uma semana paraa gente entender se tem alguma coisa a mais que a gente não mapeou e aí priorizar isso no desenvolvimento.

  
  

### **00:08:36**

  

**Tatiana Nogueira:** Eh, e aí na na semana que vem, que é essa semana no caso, a gente religa o fall, mas religa um fallback inteligente, que é o que a gente tá desenvolvendo. O que que é isso? Eu não vou dar fallback para qualquer lead que foi descartado. Ou seja, ah, ele foi descartado por fraude, ele foi descartado porque falou que não quer.

  
  

### **00:08:54**

  

**Tatiana Nogueira:** Eh, esses casos eu não vou dar mais fallback, eu só vou dar fallback casos que dá para seguir na nova arquitetura, na arquitetura atual. Então, por exemplo, ah, garantidor ainda não tem, então dou fallback. Ah, o sei lá, qualquer outro dicionário, edição de dados não ainda não dou do fall. Então, a gente criando isso e a ideia, imagina aí, qual que é a ideia?

  
  

### **00:09:14**

  

**Tatiana Nogueira:** Então, amanhã tá desligado o fall, tá? É desde o dia três. A gente vai religar amanhã já nesse formato inteligente. E aí eu preciso ver com o Filipe se tá pronto, como é que tá. vi que tinha alguns enroscos. Você tá do fall inteligente qualquer, a gente vai só fazer fallback daquilo que é atendível na esteira antiga, porque hoje a gente da FBEC joga com esteira antiga, inclusive quem a gente percebeu uma restrição que seria dada na esteira antiga também.

  
  

### **00:09:40**

  

**Tatiana Nogueira:** Aham. É. E aí, por que que a gente tá fazendo isso? por causa de capacity. No momento que a gente começa a migrar paraa nova agricultura, a gente migra os consultores e analistas paraa nova. E aí a gente não tem consultor analista suficiente para tratar duas esteiras. Então se eu fizer o fback inteligente aí sim, porque daí eles vão tratar um resquício, né, e consegue tratar da nova.

  
  

### **00:10:00**

  

**Tatiana Nogueira:** E aí, então amanhã a ideia é religar esse fback inteligente e já expandir de 5% para 10% da PQ. E aí toda semana a gente vai aumentando. Então já no dia 14, que é na mesma na no começo da semana que vem já vai para 30. Aí em paralelo eu inclui os outros perfis que faltam garantidor. Eh, dia 17 aumenta.

  
  

### **00:10:21**

  

**Tatiana Nogueira:** Aí na verdade esse percentual mudou um pouquinho. Eu preciso pegar aqui. Certo. Pera aí. Acho que tá nesse outro slide. Porque esse não precisa voltar não, mas esse pedaço, segundo pedaço do mês aqui é o pedaço com as os feriados e as férias de metade das pessoas. É, é. Então, aí assim, então ó, dia 14 vai para 30, inclui o garantidor dia 16, que daí eu preciso rever essa data vai ser cumprida ou não.

  
  

### **00:10:45**

  

**Tatiana Nogueira:** Eu vi que tava com alguns enroscos. Pera aí. Dia 17 vai para 40. Aqui tá errado. É 50, tá? Dia 21 vai para 50. Aí, por que que não vai mais? Porque eh, quer dizer, e aí 28 vai para 60. Por que que eu paro o ano em 60? Porque o restante é VITB.

  
  

### **00:11:04**

  

**Tatiana Nogueira:** Aqui a gente tá com um parceiro só ligado. Acho que a gente vai incluir mais um semana que vem. Eh, mas a gente precisa ter segurança que tá funcionando certinho antes de colocar todos os parceiros. Então a ideia é testa com poucos no dia 11 de janeiro aí a gente faz rollout para 100% aí dos 40 que faltam e do B2B junto.

  
  

### **00:11:24**

  

**Tatiana Nogueira:** E aí porque dia 11 eu vou est de férias janeiro inteiro, praticamente eu saio dia 4, volto dia 20 e pouquinho. E o Renan e o Renan volta dia 11. Então a gente achou melhor que o pessoal correndo em círculo assim desesperado. A gente achou melhor colocar dia 11 que ele vai estar de volta e aí a gente fica com esse callback ligado eh janeiro inteiro.

  
  

### **00:11:46**

  

**Tatiana Nogueira:** Por quê? Para não impactar a originação. Então deu qualquer problema, a gente tem essa válvula de escape aí que é jogar para esteira atual e o cliente seguir. E aí em fevereiro a gente desligaria o fallo. Bom, mas também esse esse pedaço do mês aqui deve dar uma bela minguada na na originação também, não?

  
  

### **00:12:04**

  

**Tatiana Nogueira:** O continua tendo negócio perto Natal. Ah, mas é uma dúvida. A, ali o rollout é 100% eh incluindo pitb significa que é eh 100% da assim a gente não tem mais informação, não tem não tem mais esterantido. Então assim, a no dia 11 é o o virado a 100%. Então esse é o plano, tá?

  
  

### **00:12:23**

  

**Tatiana Nogueira:** Aí é aí ele só vai lidar aí só vai lidar com eh com transbordo, no caso do FBEC para uns casos ali específicos ali em si, masicamente vai passar todo mundo não, mas daqui isso, mas daqui dia 11 ainda eu não desliguei a FBEC, né? Então assim, eu tenho ainda mais três semanas aí, né? Isso.

  
  

### **00:12:42**

  

**Tatiana Nogueira:** Isso é, a ideia é que não precise usar. Então, por exemplo, esse fall que a gente desligou essa semana, não tá fazendo falta. Por exemplo, eh, eu fiz uma consulta pontual ali com os times, eh, comercial não teria dado fall. Eh, formalização, dois casos, um que nem daria para seguir, o outro é acho que é edição, se não me engano, que a gente tá desenvolvendo.

  
  

### **00:13:03**

  

**Tatiana Nogueira:** E crédito não deu fback em nada também, entendeu? Então, tipo, aqui é realmente se precisar, talvez nem seja necessário, é mais uma segurança. Eh, e aí só uma um disclaimer que esse plano é se a conversão de garantidor ficar boa quando a gente implantar e B2B também. Então, se a conversão dele esver pior que a estatuual, a gente continua isolando eles e aí posterga esse rollout desse superfíci da ser não tem por ser diferente, né?

  
  

### **00:13:35**

  

**Tatiana Nogueira:** É, eu acho que não, mas vamos ver. A gente tá fazendo exatamente igual da esteira atual. E aí, eh, o externa ainda, não sei se você pegou, tá performando pior. Eh, eu espero que essa semana já esteja melhor. Se tiver pior, mas é por causa do da I. Acho, mas aí que tá tira e de se hoje não tiver boa conversão com a IA, eu vou tirar a IA e deixar no consultor.

  
  

### **00:13:59**

  

**Tatiana Nogueira:** Eh, e aí vamos supor que o IC não esteja ruim a conversão. Eu pedi pro Zé de Analytics quanto que isso é em originação. Ah, é 1 milhão, 2 milhões. Beleza, vamos pôr ele no rollout. A gente vai perder isso que tá alinhado com is que tudo bem. Eh, mas em paralela a gente vai melhorando essa jornada do IQ.

  
  

### **00:14:19**

  

**Tatiana Nogueira:** Chegou final janeiro tá ruim ainda o IQ. Aí a gente vai ter que separar eles e não e manter ele na esteira atual até a gente entender. Quer dizer, a maioria, né, deixa um percentual baixo na nova pra gente ir aprendendo a corrigir, mas a gente também vai ter que segregar. O que tá redondo é ouro, não isentos e tapap.

  
  

### **00:14:38**

  

**Tatiana Nogueira:** Esses perfis estão redondos para migrar. Os outros estão meio incertos ainda, mas eu tô confiante que vai dar certo e vai dar para seguir esse plano aqui. Eu eu eu tendo a a achar que à medida que a gente aumenta concentual 10 aí, né, eh a gente melhora a conversão inclusive desses perfis ruins aí que estão perfumando mais ou menos, tá?

  
  

### **00:15:00**

  

**Tatiana Nogueira:** Porque eu acho que a gente não tem significância estatística com a quantidade de l que hum e isso tipo aí a tá no com uma faixa muito pequena, sabe? Desculpa, eu perdi v de qual das faixas de cas de que os independente os que estão performando ruim, né? Eu acho que a medida que talvez a gente aumente o percentual, talvez a gente performe melhor por causa da seg estatística.

  
  

### **00:15:22**

  

**Tatiana Nogueira:** Pode ser, pode ser, pode ser, sabe? Eh, eh, lei dos small numbers, né? Tipo, sabe, às vezes tá é difícil de de equalizar, por exemplo, ah, tá, seve dois, um dá certo, outro dá errado, é 50%. 50%, sabe? Só que 50% não reflete a realidade. Se tivesse 10 poderia ter dado só esse errado e os nove certo, né?

  
  

### **00:15:42**

  

**Tatiana Nogueira:** É. Aí, só para vocês terem ciência e ficarem ficar gravada, que eu compartilhei ontem com o Renan, o que que os times estão colocando como impeditivo de rollout. Eh, é mais o time de crédito, tá? De formalização tem alguns pontos, comercial não tem nenhum ponto, tá? formalização, tô vendo se tudo bem, eh, ter esse esses esses pontos sem desenvolver, ainda aumentando para 10%, que daí eu priorizo na semana que vem, mas crédito tá falando tipo, putz, não precisa esses pontos, eu preciso ver quais são.

  
  

### **00:16:12**

  

**Tatiana Nogueira:** Eh, hoje a gente tá tendo aprovação automática para tickets mais altos e aí todos eles deveriam dar, então deveria ser um ajuste lá em motores com pricing para entender esse valor e, né, já da overzone. Eles não conseguem fazer isso. Não vou saber de explicar porqu, tá? É, e aí a gente tá fazendo um ajuste do nosso lado ali, não sei se acho que é no orquestrador para entender o ticket e aí dá o grayzone paraquet.

  
  

### **00:16:35**

  

**Tatiana Nogueira:** Faz sentido. Isso não pode ser no orquestrador. É, não sei se é no orquestrador, tá? A gente pode entender por isso não a regra do orquestrador, sabe? Isso é isso, isso é uma isso é uma decisão de risco. Isso não pode estar lá, tá? Sabe, eu entendi que é paliativo, tá?

  
  

### **00:16:50**

  

**Tatiana Nogueira:** Só para Não, mas esses paliativos a gente tem que tomar cuidado que muitas vezes eles viram. Não, paliativo fica lá. A gente tá falando que a gente tá eh assum eh tipo nos incidentes que a gente tem rolados aí de segurança, né, cara, a gente o time de risco ter o controle de baixar o qual que é o ticket ali para derivar para tá vou falar com o Renan para ver se é no orquestrador mesmo, daí eu te confirmo, tá?

  
  

### **00:17:14**

  

**Tatiana Nogueira:** Tá, dá uma olhada que assim, o orquestrador pode tomar decisão a partir de uma política retorna, mas é, tá? Se for muito ruim isso daí, eu vou precisar da sua ajuda para Ah, a gente vê ali, conversa com o Riquinho e e vê esse ponto, porque o que não pode o orquestrador conhecer o olha, 50.000 é o teto para derivar pra mesa, tá?

  
  

### **00:17:35**

  

**Tatiana Nogueira:** Sabe, o orquestrador pode ter uma etapa que eu verifico uma política e ele me retorno ali assim, deriva ou não deriva. Tá bom, boa. Eu falo, sabe? Eu já pergunto isso agora. O a outra coisa, eles falaram que tá dando muito problema na fila da Zorro. ali em crédito. Eh, daí o Renan vai dar uma olhada.

  
  

### **00:17:54**

  

**Tatiana Nogueira:** Eh, então tão acionando muito o time para acho que é instabilidade, pelo que eu entendi, tá? Eh, tem um, os leads, quando o IQ é maior do que o valor aprovado, tá caindo paraa mesa. Aí a gente vai tirar para não cair mais pra mesa. Esses casos, isso deveria seror também, né? Tá bom.

  
  

### **00:18:12**

  

**Tatiana Nogueira:** Eh, aí tem os casos das notas eh para preencher automaticamente. Então, no MDO já acontece isso, né? Se eles mexem ali na calculadora, já vem um textinho padrão com os números preenchidos da gente também viabilizar isso automático, porque aumentando o volume é um problema, né? Eh, então a gente alinhou o meio termo, a gente padroniza, automatiza o texto, mas eles colocam um número e aí depois a gente automatizar tudo.

  
  

### **00:18:40**

  

**Tatiana Nogueira:** E tem o negócio do topup que daí eu acho que tá resolvido. resolvido esse paliativamente, o que que era o é o cliente que ele vem fazer 500 topos com a gente e aí a gente não tem não tem tempo hábil para pegar o saldo devedor desse contrato em service. Então vou te dar o exemplo. Cliente fez o first, acho que eu te falei, né?

  
  

### **00:19:00**

  

**Tatiana Nogueira:** Você comentou, acho é agora que eu tô lembrando. E aí tava lá e pegou um contrato antigo e aí a a campanha lá informação antiga do contrato é, mas ele não tá puxando da campanha, tá puxando de serv mesmo. Só que qual que era o ponto? Eh, nesse tempo que o cliente tá fazendo esse novo top, eh, em service ainda nem registrou ali o processo final de desembolso, de eh porque daí pode demorar mais de dois dias.

  
  

### **00:19:24**

  

**Tatiana Nogueira:** E aí a gente tinha uma regra ali que popup dois dias, tipo, não deu nem tempo. Tem, tá tendo. Eu queria avaliar isso porque eu não sei se tem na esteira atual, né? Mas tá acontecendo isso. Ele pegar menos de 15 dias, ele já pegar um outro top. Beleza, mas menos de 15 dias eu deveria já ter processado todo, não deveria não.

  
  

### **00:19:44**

  

**Tatiana Nogueira:** 15 dias tudo bem. O que tá pegando é acho que era 5 dias, é três, três ou cinco, não lembro agora. E aí a gente aumentou esses dois dias para sete. Daí que, qual o comportamento que faz? O cliente vai ter uma negativa se ele vier pedir um um topup nesse tempo. Se for acima de 7 dias, aí a gente já consegue trazer de service e aí vai dar tudo certo, vai que tá o contrato certo e tá tudo bem.

  
  

### **00:20:06**

  

**Tatiana Nogueira:** Então a gente pegou os casos que tiveram, tava tudo nesse intervalo de três a 5 dias, então a ideia é que não tenha mais. Então eu falei ontem com crédito, então uma ideia é que top tá tranquilo para expandir, tá? Mas aí tem esses outros pontinhos e de formalização, eh, leads em comitê, eu preciso revisitar leads em comitê, ah, refluxo para crédito, eles conseguirem gerar um refluxo, quebrar a fila de vistoria e de formalização e eles conseguirem sinalizar que tem mais de uma pendência na tarefa. Mas eu tô entendendo que isso dá pra gente fazer, tipo, quando for aumentar para 30, entendeu? É isso.

  
  

### **A transcrição foi encerrada após 00:20:57**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr