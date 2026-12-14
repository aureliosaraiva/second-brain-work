# **ð Observações**  

 out. 28, 2026

## **Review dados funil creditcard/AE**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com)

Anexos [Review dados funil creditcard/AE](https://calendar.google.com/calendar/event?eid=M24xbGhkZXZzbXZsdXVhcDdxcXRsbjk3NGogbHVjYXMuc291emEyQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1GVCsl5I-LlfJav2RZts2FnEFo7oGfHCT-mTWAZz09Sw/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?usp=drive_web&tab=t.lmz0e5eptnga) 

  
  

### **Resumo**

Análise de funil e identificação de gargalos na contratação de auto equity via cartão  
  
**Análise do Funil**  
Apresentação de quedas e correções na visualização do funil de auto equity e cartão de crédito.  
  
**Esteira e Ativação**  
Discussão sobre políticas de ativação e o impacto do recálculo de limite no aplicativo.  
  
**Cruzamento de Dados**  
Debate sobre duplicidades em filtros e métricas correntes de contratos pagos e cartões emitidos.

  
  

### **Decisões**

## **Alinhada**

  - **Acompanhamento diário do funil de conversão** A equipe estabeleceu o acompanhamento diário da quantidade de contratos pagos de auto equity em comparação direta com os cartões gerados.
  - **Metodologia de investigação analítica por amostragem** A equipe alinhou analisar uma base de contratos pagos de auto equity do período de 1º a 27 de outubro, cruzando o status de opt-in e a geração de cartões para diagnosticar as perdas no funil.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Extrair Dados Contratos: Levantar lista de contratos pagos de Auto Equity incluindo identificador, CPF, data de criação e status de opt-in. Verificar elegibilidade inicial na política de crédito para compor a base de análise.
  - \[Gustavo De Paschoa Nolasco De Castro\] Analisar Cartões Gerados: Cruzar dados fornecidos com informações de emissão ou geração de cartões. Verificar status e motivos de recusa em cada etapa da política.
  - \[O grupo\] Analisar Funil Crédito: Realizar reunião amanhã para investigar gargalos do funil de conversão entre contratos pagos de Auto Equity e cartões. Analisar amostra de contratos levantada para identificar perdas na jornada.
  - \[Ronaldo Dias\] Analisar dados: Analisar os dados dos clientes de 1 a 27. Utilizar a base de contratos pagos para a análise.
  - \[Igor F A Rodrigues\] Extrair contratos: Puxar da base de cartões a relação de todos os contratos elegíveis e pagos.
  - \[O grupo\] Prevenir duplicidades: Monitorar e garantir a inexistência de duplicidades de clientes durante o processo de levantamento.

  
  

### **Detalhes**

**Discrepâncias no Funil de Contratação de Auto Equity e Cartão de Crédito**: Lucas Souza apresentou os resultados da reunião mensal de cartão de crédito, destacando problemas e quedas no funil de contratação de auto equity associado ao cartão. As principais dúvidas consistem no motivo pelo qual contratos pagos que passam pela política não resultam na geração correspondente de cartões de crédito ([00:01:14](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.nc58eksvm9ba)). Gabriela Marques corrigiu a apresentação do funil, indicando que a visualização deve ser invertida — partindo dos contratos pagos para o início — e apontou que os números exibidos anteriormente misturavam dados, contabilizando inicialmente 1.730 contratos pagos elegíveis versus apenas 450 cartões gerados, com uma taxa de opt-in de 97% ([00:02:24](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.lwkmwd4ptn51)).

-----

**Análise Preliminar da Esteira e Políticas de Ativação**: Ronaldo Dias compartilhou descobertas ao filtrar novos dados de auto equity a partir de 27 de outubro, identificando proporções relevantes de clientes pré-elegíveis e variações nas taxas de opt-in na tela de oferta ([00:07:54](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.t78eq76a6ulb)). Gustavo De Paschoa Nolasco De Castro esclareceu que, após a aprovação na política de crédito e o cálculo do limite, o sistema aciona uma segunda política no momento da ativação ou desbloqueio do cartão no aplicativo, a qual recalcula o limite ([00:11:56](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.jj2z403wdhjf)). Tatiana Nogueira e Gabriela Marques debateram se essa etapa interferiria nos números iniciais, alinhando que o foco da investigação deve centrar-se na lacuna entre os contratos pagos e os cartões gerados ([00:13:32](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.ot2ftbaduo6w)) ([00:15:35](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.m2gux8lttgxs)).

-----

**Desafios no Cruzamento de Bases e Sobreposição de Filtros**: O grupo debateu as dificuldades para extrair e cruzar as bases de dados de auto equity e de cartão ([00:14:22](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.jw4z678x7905)) ([00:24:36](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.fckzregjev3h)). Andre Sanches Baliulevicius apontou que existem sobreposições e duplicidades entre filtros aplicados em código e em regras de política, como idade do veículo e restrições de parcerias ([00:16:42](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.bft4wsyxe5ms)). Gabriela Marques atualizou as métricas correntes para 1.948 contratos pagos diretos e 631 cartões emitidos, ressaltando a necessidade de investigar gargalos na jornada, a exemplo de contratos pagos sem o gravame formalizado ou falhas nas políticas de desbloqueio ([00:19:25](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.317l6mfbo2gh)).

-----

**Alinhamento de Próximos Passos e Extração de Amostras para Análise**: Diante da complexidade para rastrear as quebras no funil, Gabriela Marques propôs uma reunião dedicada para a manhã seguinte, com o objetivo de analisar uma amostra de contratos pagos em conjunto com a equipe ([00:24:36](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.fckzregjev3h)) ([00:27:43](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.q2prcgq2oh0i)). Gustavo De Paschoa Nolasco De Castro comprometeu-se a integrar Henrique Carreira na frente de motores para apoiar nas extrações analíticas ([00:28:52](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.jqh6mwwwpsr2)). Ficou decidido que Ronaldo Dias extrairá a base de contratos pagos de outubro até o dia 27, contendo identificadores como ID do lead, CPF e data de criação do lead, viabilizando que o grupo cruze o status de opt-in, elegibilidade, geração de cartões e os motivos de recusa nas políticas ([00:33:19](https://docs.google.com/document/d/1ofeYnZC_Ov8qjHbf8nZ0NPXh4lq8zGvnpQD9hb9DNnA/edit?ouid=108913238464406425154#heading=h.46izbo4tkvim)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fDeYzns77gf-RCPpjoXhDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 28, 2026

## **Review dados funil creditcard/AE - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** colocar.

**Lucas Souza:** Ah, boa. Obrigado.

**Gabriela Marques:** Olá,

**Lucas Souza:** Eh, vamos lá. E aí, Gabi? Eh, que que tá rolando? Então, ontem a gente teve a monthly de cartão de crédito e entre vários temas que a gente discutiu, teve o o funil de contratação de auto equity envolvendo o cartão de crédito. Foi aparentemente a principal pauta que gerou dúvidas. Por que que isso tá acontecendo? Eu vou compartilhar com vocês o próprio material que a gente exibiu na Monfley para tangibilizar um pouquinho do que que tá rolando. Eu tô só com uma tela aqui, gente, então se ficar meio esquisito de enxergar, eu peço desculpas, tá bom? Eh, mas vamos lá. Esse aqui é o funil que a gente compartilhou com com o Sérgio ontem. Basicamente a gente quer entender o é eh quantos contrat a partir de toda o funil de contratação do Auto Equit, chega um momento que a gente tem o pagamento dos do dos desembolsos de auto e a partir dali começa exatamente o fluxo do cartão.

  
  

### **00:01:14**

  

**Lucas Souza:** Eh, especificamente nesse cenário, a gente tem aqui um alguns problemas. a gente identificou alguns alguns gaps que que estão acontecendo nesse drop, alguns drops, na verdade, que estão acontecendo que a gente tem que entender o que tá rolando. Gap número um, por que que os contratos, o o que que é isso aqui, né, que tá rolando essa queda de contrato de contrato pago de cartão de auto equity com OPT in que tá seguindo pra política. Qual que é eh esse primeiro acontecimento? Por que que tá rolando essa queda de contrato pago? para quem tá passando na política, que que onde onde que essa informação tá se perdendo? E a informação número dois, que aí eu acho que é o principal, a principal dúvida que acabou acontecendo, por que a galera que tá passando pela política, se eles estão aprovados no contrato no na política de alta e foram receberam realmente esse desembolso, por que que essa galera que tá sendo aprovada na política não tá virando um cartão gerado se eles foram aprovados na política, passaram por OPTIN, tiveram todos os pré-requisitos aqui.

  
  

### **00:02:24**

  

**Lucas Souza:** Ah, desculpa, Gabi, eu não escutei o barulhinho.

**Gabriela Marques:** Aí eu como você tá com uma tela só, eu falei: "Deixa eu jogar um bichinho que ele vai ver".

**Lucas Souza:** Ah, boa,

**Gabriela Marques:** Deixa só fazer uma uma uma correção.

**Lucas Souza:** boa.

**Gabriela Marques:** Na verdade é assim,

**Lucas Souza:** Obrigado.

**Gabriela Marques:** isso aqui deveria ser um funil invertido. Que que é isso? a gente parte do final dele, que são os contratos pagos, pro início para entender o que que tá acontecendo, porque na verdade assim, a gente levou esse os números aqui na Mhly, mas eles não estão corretos. Por que que eles não estão corretos? Aqui a gente tá comparando banana com maçã. Por que que eu tô dizendo isso? Esse 1730 são contratos pagos. O que que significa um contrato ser pago? Ele passou por toda a jornada, ele não tem tendência nenhuma na jornada. Então ele é um contrato que ele passou na política de crédito, ele já teve a pasta fechada, o cliente assinou. Nenhuma dessas variáveis elas estão contidas aqui dentro desse 1230. Por quê?

  
  

### **00:03:33**

  

**Gabriela Marques:** Porque o contrato já foi pago. E além disso, esse número aqui, ele é um número que ele tá filtrado. Ele não é todos os pagos de auto equity. O que que tem aqui dentro? Só diretos. A gente tirou parceria e tiramos top. Se você coloca parceria e só tá e e topup, esse número sobe para 5.000. 5000 e tralalá. E aí a pergunta é: por que que eu tenho 1730 contratos elegíveis ao cartão pagos e só 450 cartões gerados? É a comparação da primeira linha com a última. Essa meiuca que tá aqui, esses números, eles não fazem muito sentido porque isso são leades dentro da estrelha. Então assim, esse 1219 não é uma quebra do 1730, porque dentro desse 1219 eu não tenho clientes que não foram aprovados em política. Por exemplo, eu não tenho cliente que desistiu da jornada, então as coisas ficam meio misturadas quando a gente olha contrato pago e esses outros números aqui parece não fazer sentido. Então o que a gente vai ter que pensar é por que que eu não tenho 1730 cartões?

  
  

### **00:04:54**

  

**Gabriela Marques:** Acho que essa essa é a pergunta.

**Tatiana Nogueira:** Todos esses deram optinhos 1730.

**Ronaldo Dias:** E

**Gabriela Marques:** Todos esses deram optim. Então assim,

**Tatiana Nogueira:** Tá bom.

**Gabriela Marques:** tem alguma coisa acontecendo, aliás, todos é uma palavra forte. Pode ser que tenha 3% aqui dentro,

**Tatiana Nogueira:** Uhum.

**Gabriela Marques:** que o nosso percentual de optin ele é de 97%. Pode ser que tenha um um restinho aqui que saiu com auto equity, estava elegível ao cartão, mas ele não tem OPT in. Pode ser que tenha esse público aqui dentro. Mas acho que a pergunta é essa, por que que a gente não tem 1730 cartões? Será que eu tenho muita gente passando na política de auto equity e sendo negado na política de cartão? Não sei. Será que eu tenho clientes que assinaram o cartão de o cartão, ó, o contrato de cartão, mas isso se perdeu, teve algum refluxo,

**Ronaldo Dias:** Ja.

**Gabriela Marques:** algum bug no meio do caminho e ele acabou saindo sem o cartão de crédito? Então acho que é isso que a gente tem que investigar, que é esse número que o Sérgio quer ver e é esse número que a gente precisa começar a a acompanhar ele

  
  

### **00:05:58**

  

**Lucas Souza:** Ja.

**Gabriela Marques:** diariamente, entendeu? É quantidade de contratos pagos de auto equity versus cartões gerados. E o nosso objetivo num futuro próximo vai ser os 5.000 contratos que eu falei aqui que foram pagos é a gente ter tipo 5.000 cartões. É isso que a gente tem que atingir, entendeu? E a gente precisa acontecer o que entender o que que tá acontecendo aí nesse no meio desse caminho.

**Ronaldo Dias:** Gabi, só para morrer de certeza aqui, tá? Porque eu eu tava eu dei uma fuçada nos números da nova esteira e me pareceu um pouco estranho a questão do optin. É uma certeza que essa parte do optin, do que a gente tava vendo aqui dos 1730 e tudo mais, ela tá eh redonda lá no começo, porque a gente tem ou ou ainda não ou vale essa essa análise,

**Lucas Souza:** Vale.

**Ronaldo Dias:** tá?

**Gabriela Marques:** Vale che são contratos aqui,

**Ronaldo Dias:** Porque eu peguei. Posso roubar tela? Posso roubar tela rapidinho?

**Gabriela Marques:** Rô. Pode aqui, Rô. São contratos elegíveis.

**Ronaldo Dias:** Tá.

  
  

### **00:06:59**

  

**Gabriela Marques:** Pode ser que eu tenha dentro de um público que é elegível alguém que tá sem o team inim. Eu acho que todas essas variáveis a gente tem que considerar aqui.

**Ronaldo Dias:** Eh,

**Lucas Souza:** E também só para antes de passar a palavra G,

**Ronaldo Dias:** Ja.

**Lucas Souza:** o esse número de 1700 ele é geral, tá? Só para não gerar dúvida, quando você tá olhando para nova este especificamente, esse número aqui, ele tá contemplando todo o contexto de cartão.

**Gustavo De Paschoa Nolasco De Castro:** Boa. Não, mas entendi também. Acho que eh porque eu tô entendendo ali, pelo menos aquele número, existem alguns galhos ali do funil que a gente não está mapeando. O ideal seria a gente ter uma visão geral do funil, né? Seja num contexto de experiência, seja num contexto de política, seja num contexto geral, para conseguir justamente eh gerar o funil mais 100% possível, né? cada um do dos detalhamentos do que pode ter acontecido.

  
  

### **00:07:54**

  

**Gustavo De Paschoa Nolasco De Castro:** Acho que tá claro. E aí a minha dúvida eh é o seguinte, até você comentou, Gabi, eh paraa gente começar o funil de forma invertida, né? Puxar dos 450 e abrindo esse leque, né? Acho que só pra gente definir um caminho que aí acho que fica mais fácil da gente direcionar aqui os tudos,

**Ronaldo Dias:** É, eu só ia comentar aqui que eu eu fui pelo caminho inverso, tá?

**Gustavo De Paschoa Nolasco De Castro:** tá?

**Ronaldo Dias:** E onde talvez eu vi coisas um pouco estranhas aí, só para dividir com vocês.

**Gustavo De Paschoa Nolasco De Castro:** Че?

**Ronaldo Dias:** Eu tô filtrando só por novo Auto equity do dia 27 para cá, tá? É, hoje é dia 28, vulgo ontem, ontem paraa frente. Eh, não se atentem tanto aos números, tá? Porque eu tô pegando da base de eventos da Low Application. Então, cada mudança que você faz na Low Application gera um evento novo. Então, os números vão multiplicando por cada alteração que tem nela.

  
  

### **00:08:47**

  

**Ronaldo Dias:** Mas dá para ter uma ordem de grandeza, pelo menos ali de proporção. Depois dá para tentar refinar esse número direito. Foi só para ter uma ideia inicial. Eh, Eh, eu tive uma proporção bastante relevante de pré-elegível. E aí vem o conceito, pelo menos o conceito que eu tenho de cartões. Quando o lead passa na análise de crédito e ele é elegível a cartão, a gente recebe uma marcação de pré-elegibilidade, que eu entendo que é essa daqui que a gente salva na Low Application, que é o mais representativo. Ele é bem mais até do que o não elegível. O vazio deve ser um efeito transitório. Provavelmente antes da LAAP eh ter essa informação atualizada, ela nasce vazio. Então, eh acrito aqui é é por isso que tem esse vazio. E tem um elegível que eu não sei em que cenário que ele aparece aqui, tá? Eh, não fui tão a fundo ainda para entender. E aí o que me chamou um pouco atenção é que eu perguntei pro time, o time me falou que na tela de oferta a gente mostra a opção do cartão de crédito para quem tem a o retorno como pré-elegível.

  
  

### **00:10:01**

  

**Ronaldo Dias:** Só que eu achei o Optin eh até bastante representativo. Aqui tem bastante gente com zero. Eh, mas aqui pode ser a base mais poluída e bastante gente com opt in, opt out pequeno. Então, obviamente, o número não conversa com o volume todo que tem aqui. teria que bater para ver se tá eh chegar no número certo, filtrar ali. Mas eh se for isso, a gente até que tá com tá com com essa com esse filtro inicial rodando. OK. O que eu fiquei com recei eu vou filtrar depois, restringir os números para ver porque 117 é bem menor que o outro. Então, por isso que eu solifiquei nessa dúvida inicial se a gente tinha certeza que os optins estavam sendo capturados, porque eu acho que esses são os primeiros pontos de funil do que eu conheço da nova esteira, é o que vende pré-elegível em crédito. Esse é o primeiro filtro. Depois na tela de oferta quem deu optim, opt outra elegível. E aí o próximo filtro que em teoria a gente deveria ter é a política de cartões.

  
  

### **00:11:10**

  

**Ronaldo Dias:** Eu eu tô vindo do começo pro final, né? Depois disso aí eu não conheço muito da estrutura, eu não sei como é que acontece. Eh, pode ser que tenha mais alguma outra etapa de filtro, mas aí eu desconheço. Mas pode falar aí,

**Gustavo De Paschoa Nolasco De Castro:** Tá, cara,

**Ronaldo Dias:** gente.

**Gustavo De Paschoa Nolasco De Castro:** você resumiu 90%, mas exatamente isso aí, pegando um pouco do que a gente tem aqui de experiência da da esteira, né? Ali eu tô falando mais a na minha frente de motores, mas do que a gente participou. Então entendo que aqui eh eu acho que a primeira coisa, talvez o ideal, acho que o ponto de partida seu foi super bom, Ronaldo. Se a gente conseguir pegar talvez uma pegar um dia como base e aí a gente começa a destrinchar esse funil e assim que a gente pegar todas as respostas, a gente expande pro mês, enfim, pro período, acho que seria a gente conseguiria ter um ponto de partida legal.

  
  

### **00:11:56**

  

**Gustavo De Paschoa Nolasco De Castro:** Mas o que que eu entendo aqui desse pré-elegível? Provavelmente esse pré-elegível a gente tá falando aquiela da parte da AC, que é aquele primeiro campo que a gente manda paraa esteira. Eh, e aí depois respondendo sua segunda pergunta, isso falando, supondo, tá? Não sei também, tem que ver como que faz essa marcação de pré-elegível. Isso vai ser a segunda pergunta ali. Uma vez que esse cliente ele passa pela política de crédito e toma uma decisão de limite, limite calculado ou não calculado, por qualquer motivo que seja, ele passa por uma segunda política no momento da ativação do cartão, que é a política de gerenciamento, que lá você tem tanto a parte de ativação quanto de de de bloqueio de cartão. Aí, nessa segunda política, ela é acionada uma vez que o cliente vai tentar de fato ativar o o cartão, né? Assim, ele tá lá no aplicativo, vai tentar fazer o desbloqueio do cartão, então a gente chama de ativação.

  
  

### **00:12:49**

  

**Gustavo De Paschoa Nolasco De Castro:** Aí ele passa por essa política e tem o limite recalculado, tá? É a única coisa que acontece em seguida. Aí depois a vida que segue, né? depois você fatura, enfim, ou se ele quiser bloquear, ele também tem o fluxo de bloqueio. Mas é essa única etapa, por isso que eu falei, você fez falou 90%,

**Ronaldo Dias:** Boa.

**Gustavo De Paschoa Nolasco De Castro:** falta só esses 10% que é referente à política de ativação.

**Ronaldo Dias:** Да.

**Tatiana Nogueira:** E por que não é a mesma política no lasco?

**Gustavo De Paschoa Nolasco De Castro:** Porque a política de ativação ou é porque assim,

**Tatiana Nogueira:** Tem consultas caras.

**Gustavo De Paschoa Nolasco De Castro:** não, uma uma coisa é quando a gente faz uma elegibilidade, então o cliente tá elegível ali a gente tem o cálculo do limite.

**Tatiana Nogueira:** Uhum.

**Gustavo De Paschoa Nolasco De Castro:** Quando ele faz a ativação da da do cartão, o que pode acontecer é que ele não faz ativação no momento que ele recebeu o que ele recebe recebe o

  
  

### **00:13:32**

  

**Tatiana Nogueira:** Ah,

**Gustavo De Paschoa Nolasco De Castro:** cartão,

**Tatiana Nogueira:** sim.

**Gustavo De Paschoa Nolasco De Castro:** né? Então ele tem outras regras ali até de elegibilidade de limite mesmo para rodar nesse momento, tá? Então, se demorar 5 dias, normalmente não vai mudar tanto, mas se esse cliente demorar, sei lá, tipo 30 dias, 60 dias, aí tem esse recalco.

**Tatiana Nogueira:** Tá. E eu não lembro, esses números não são são das duas esteiras, né? Não é só da nova.

**Gabriela Marques:** Uhum.

**Tatiana Nogueira:** Ah, tá bom. É porque se fosse da nova daí tinha que tirar outros perfis também. Às vezes ia ter elegível gente que a gente não consegue atuar ainda. Perfil. M.

**Gabriela Marques:** Aí, só uma observação, Gustavo, eu acho que a política de adivação ela não deveria interferir aqui, porque assim, eu boa,

**Gustavo De Paschoa Nolasco De Castro:** Concordo.

**Gabriela Marques:** tá?

**Gustavo De Paschoa Nolasco De Castro:** Concordo. É, eu tava só explicando a a jornada, tá, Ronaldo?

  
  

### **00:14:22**

  

**Ronaldo Dias:** E a gente tem esse, eu eu tava tentando montar as queres aqui, a gente já tem alguma fonte de dados onde a gente sabe essas informações, tipo, tive tantos pré-elegíveis de tantos, já tem alguma base com isso que vocês já consultam hoje,

**Gabriela Marques:** Ó,

**Ronaldo Dias:** senão eu tento quebrar a cabeça aqui nas queres.

**Gabriela Marques:** a gente tem, quer ver? Eu mandei uma mensagem, pera aí. É que eu acho que eu não te coloquei.

**Andre Sanches Baliulevicius:** Mas esse é um dos maiores desafios, né?

**Lucas Souza:** Eu achei aqui. Eu vou colocar o Ronaldo nesse canal também.

**Gabriela Marques:** do funil.

**Lucas Souza:** Uhum.

**Gabriela Marques:** Coloca ele lá. Tem, Ronaldo, tem os as bases e o que a gente usa ali.

**Tatiana Nogueira:** Mas assim, ó, do da primeira caixinha pra segunda, 2730 por 2200, isso aqui não pode ser o que o cliente não não tem interesse.

**Gabriela Marques:** Não faz, não faz sentido comparar 1730 com 1 219,

**Andre Sanches Baliulevicius:** Eh

**Gabriela Marques:** porque o 1730 todo mundo já passou pela política do cartão.

**Tatiana Nogueira:** Uhum.

**Gabriela Marques:** Esse 1219 tá tá estranho.

  
  

### **00:15:35**

  

**Gabriela Marques:** Isso é são coisas meio, não, não tem como explicar essa queda. Como é que eu vou pegar contrato pago e vou falar que desses

**Tatiana Nogueira:** des

**Gabriela Marques:** pagos em 219 que 70% dos pagos seguiram paraa política de cartão.

**Andre Sanches Baliulevicius:** mais difícil explicar ainda é a própria explicação que tá ali,

**Gabriela Marques:** falar isso

**Andre Sanches Baliulevicius:** né, Gabi? Porque sem parcerias e sem topap, sem top pode ser, mas sem parcerias não chegaria nada na política de cartão, que é onde tá filtrando ou recusando parceria, nem é onde deveria estar filtrando parceria, né?

**Tatiana Nogueira:** Precis.

**Andre Sanches Baliulevicius:** Mas foi uma gambiarra que a gente fez para todo mundo junto a se ajudar a entregar mais rápido,

**Tatiana Nogueira:** Ah,

**Andre Sanches Baliulevicius:** né?

**Tatiana Nogueira:** precisa pegar esses casos e ver se eles não se perderam lá em formalização, em BSP.

**Gabriela Marques:** Eu acho que a gente precisa olhar o 1730 e o 450.

**Tatiana Nogueira:** Ah, sim.

**Gabriela Marques:** Os outros números eu ignoraria aqui.

**Tatiana Nogueira:** Mas

**Gabriela Marques:** A gente precisa entender porque que eu tenho 450 cartões gerados numa base potencial de 1 730. O que que aconteceu com o restante?

  
  

### **00:16:42**

  

**Gabriela Marques:** M.

**Tatiana Nogueira:** é assim, eu posso tá errado, tá? Mas o que eu enxergo aqui é entender o que que aconteceram lá, o que que aconteceu no topo de funil, porque eles esses casos perderam. Foi em formalização, contratos, política. Que que política tá recusando? Para mim são essas duas coisas que tão que tão fugindo.

**Andre Sanches Baliulevicius:** E acho que tem duplicidade também, filtros em código e em política, que inclusive são os mesmos filtros, porque se o que a tinha trazido, né, que tem esses filtros de idade do veículo, de parcerias, né, em código, não faz sentido ter em código e idade do veículo, mas parcerias talvez Talvez faça sentido só estar em código e não estar numa política, mas idade do veículo e não donos é uma questão de política. Vale a pena. Acho que a gente tem sobreposições, né? Vale a pena entender, mas para ajustar depois também, né?

**Gustavo De Paschoa Nolasco De Castro:** Eh, que que eu ia sugerir? Acho que até pra gente conseguir direcionar aqui esse estudo aqui do com todo mundo, eh, não sei se a gente tem a base analítica, talvez desses dois perfis que a Gabi trouxe, 1730 30. Será que a gente tem um analítico?

  
  

### **00:17:59**

  

**Gabriela Marques:** Угуm.

**Gustavo De Paschoa Nolasco De Castro:** Esses outro por parcel vai até qual data, né? Talvez a gente se basear nisso para conseguir direcionar. E mesma coisa pros 450, né? Porque nada mais aqui a gente tá falando de etapas diferentes de um mesmo funil, né? Se a gente conseguir o analítico desse ou como eu sugeri, talvez a gente pegar um dia, mas acho que como a gente já tá com esses 1 730, acho que a gente conseguir e os 450, a gente poderia partir daqui também. Eh, e a gente usa essa base fechada até entender tudo que tá acontecendo aí. Em seguida, a gente reprocessa pros dias que forem sendo acumulados.

**Gabriela Marques:** que a base que eu tenho aqui, ô Gustavo, ela é uma base viva de autoecity, mas a gente pode filtrar. Cadê aqui, ó? Ok. Aí tem um acumulado de outubro e tem o diário. Aí tem separado já diretos, parceria e top.

  
  

### **00:19:25**

  

**Gabriela Marques:** A gente tá considerando só a aba de diretos.

**Gustavo De Paschoa Nolasco De Castro:** Tá. Esse 1 730. Deixa eu ver se eu acho ele aqui.

**Gabriela Marques:** Eh, esse 1730, quem tinha me passado era o Henrique. Eu também não consegui bater esse número aqui, tá?

**Gustavo De Paschoa Nolasco De Castro:** Ah, tá bom.

**Gabriela Marques:** Porque no dia 25,

**Gustavo De Paschoa Nolasco De Castro:** É,

**Gabriela Marques:** o que a gente tem aqui de pagos, ó,

**Gustavo De Paschoa Nolasco De Castro:** mas não me parece ser acumulado esse número.

**Gabriela Marques:** ele é acumulado, ó. Quer ver?

**Gustavo De Paschoa Nolasco De Castro:** Ле.

**Gabriela Marques:** Ele é o 1730. Sim. É que o outubro aqui agora ele vai tá acumulado, né? Tá 1948, mas não tem problema, a gente pode partir do acumulado de hoje. Pagos direto 1948. Quantos cartões a gente tem emitido hoje? 631. É o número já aumentou desses 450. Eu posso refazer isso aqui e mando para vocês.

**Andre Sanches Baliulevicius:** Mas a emissão do cartão acontece só quando o cliente entra no app para não É,

  
  

### **00:20:37**

  

**Gabriela Marques:** O cartão, não é a emissão do cartão. Sim.

**Lucas Souza:** M.

**Gabriela Marques:** Só que ele ele tendo o Gravame

**Lucas Souza:** Yeah.

**Gabriela Marques:** feito, a gente já disponibiliza para ele a jornada de desbloqueio do cartão.

**Andre Sanches Baliulevicius:** de desbloqueio. E aí quando ele for desbloquear, nesse momento que a gente emite, né? Não, não gerou o número ainda.

**Gabriela Marques:** Não tenho cartões gerados e não desbloqueados.

**Andre Sanches Baliulevicius:** Tá,

**Ronaldo Dias:** M.

**Andre Sanches Baliulevicius:** já tem. Tá,

**Gabriela Marques:** Sim.

**Andre Sanches Baliulevicius:** tá. Ah, é porque tem o não desbloqueando, né?

**Gabriela Marques:** Sim.

**Andre Sanches Baliulevicius:** Tá bom. Então,

**Gabriela Marques:** Então,

**Andre Sanches Baliulevicius:** a gente gera automaticamente para todo mundo que paga e faz o gravam,

**Gabriela Marques:** eu entendo que sim.

**Lucas Souza:** que sim também.

**Andre Sanches Baliulevicius:** tá? Não tem nenhuma outra política de elegibilidade que tem que chamar de novo, que a gente não tá considerando no funil só de desbloqueio,

**Gabriela Marques:** Tem a política de desbloqueio só.

**Andre Sanches Baliulevicius:** né?

  
  

### **00:21:35**

  

**Gabriela Marques:** É, e tem o trigger do Gravame, né? Se não tiver feito o Gravame, essa essa pode ser uma hipótese também. Eu posso ser que eu tenha contratos pagos sem Gravame feito. Eu tenho alguns casos que o Gravame demora mais para sair. São pouquíssimos, mas tem.

**Andre Sanches Baliulevicius:** que eu gravamos minha teimozinha, né?

**Gabriela Marques:** Pode ser,

**Gustavo De Paschoa Nolasco De Castro:** Mas,

**Gabriela Marques:** mas acho que se tiver vai ser muito pouco.

**Gustavo De Paschoa Nolasco De Castro:** mas a mas a gente recusa na política,

**Ronaldo Dias:** né? Não deveria ter esse volume todo.

**Gustavo De Paschoa Nolasco De Castro:** tá? A gente recusa na política se não tá com gravão ativo, tá?

**Gabriela Marques:** Ah, então esquece. Eh,

**Andre Sanches Baliulevicius:** Mas recusa na política de desbloqueio, né?

**Gustavo De Paschoa Nolasco De Castro:** na política de desbloqueio.

**Andre Sanches Baliulevicius:** Ou ou qual política de desbloqueio?

**Gustavo De Paschoa Nolasco De Castro:** Isso aí, exatamente isso aí. Ele não consegue ativar o cartão sem o gravamento ativo.

  
  

### **00:22:22**

  

**Andre Sanches Baliulevicius:** Bom, se é na de desbloqueio, significa que o cartão foi gerado mesmo sem gravam e e o filtro tá no desbloqueio, então não deveria ser um problema para ver cartões emitidos, né? Nossa,

**Gabriela Marques:** Ô, desculpa, deixa eu mudar de assunto aqui rapidinho. Ô, Lucas, não, depois eu, desculpa, depois eu falo.

**Gustavo De Paschoa Nolasco De Castro:** Ô, Gabi, posso dúvida? Qual que é a diferença entre a coluna CDE e a coluna QRS? É só segregação de jornada?

**Gabriela Marques:** Qual? Pera aí. Qual coluna?

**Gustavo De Paschoa Nolasco De Castro:** Não,

**Gabriela Marques:** C.

**Gustavo De Paschoa Nolasco De Castro:** já, já me respondi aqui, já me respondi.

**Gabriela Marques:** Ah.

**Gustavo De Paschoa Nolasco De Castro:** É que é total, jornada atual e jornada nova.

**Gabriela Marques:** Что? Что?

**Lucas Souza:** Так.

**Andre Sanches Baliulevicius:** Todo mundo calado assim me assusta.

**Gustavo De Paschoa Nolasco De Castro:** Eu acho que a gente não vai conseguir responder todas as dúvidas agora,

**Andre Sanches Baliulevicius:** Boa noite,

**Ronaldo Dias:** O

  
  

### **00:23:44**

  

**Gustavo De Paschoa Nolasco De Castro:** mas eu tenho algumas dúvidas sobre os triggers para acionar as políticas de cartões. É, aí eu não sei se a gente marca uma outra ou a gente vai desenvolvendo cada um do se lado, mas eu acho que seria importante a gente ter uma sala só pra gente desvendar esses números. e tentar fazer esse funil inverso.

**Ronaldo Dias:** arquitetura. É que aqui a gente não tá restringindo pela arquitetura nova, tá? Mas na arquitetura nova eu consigo te dizer quando acontece

**Gustavo De Paschoa Nolasco De Castro:** Uhum. Do para acionar a política de cartão de crédito ou

**Ronaldo Dias:** isso.

**Gustavo De Paschoa Nolasco De Castro:** tá? Você conseguem me falar quais são?

**Ronaldo Dias:** Pera aí, deixa eu pegar aqui certinho.

**Lucas Souza:** A jornada da nova esteira e da antiga, elas são parecidas, né, os momentos que as políticas acontecem. Então, acho que se entendendo aqui da da nova,

**Andre Sanches Baliulevicius:** Deveria será

**Ronaldo Dias:** É,

**Lucas Souza:** a gente consegue

  
  

### **00:24:36**

  

**Ronaldo Dias:** é pós-formalização também, né, que roda a política.

**Gustavo De Paschoa Nolasco De Castro:** Isso. Ч.

**Lucas Souza:** Uhum.

**Ronaldo Dias:** Ah,

**Gabriela Marques:** igual como que a gente fica aqui de

**Ronaldo Dias:** então não

**Lucas Souza:** Что?

**Gabriela Marques:** de próximos passos. Então, eu marquei uma outra agenda amanhã de manhã. Eu tinha até colocado outras outras pessoas. Eu posso incluir vocês. Não sei se até amanhã de manhã a gente vai ter alguma coisa para poder para poder olhar. Que que vocês sugerem?

**Ronaldo Dias:** Eh, Ja.

**Gabriela Marques:** É porque assim, eu tô, eu, eu particularmente eu tô com com bastante dificuldade porque eu eu não

**Andre Sanches Baliulevicius:** Mm.

**Gabriela Marques:** sei onde pegar esses dados dessas quebras, entendeu?

**Andre Sanches Baliulevicius:** Угуm.

**Gabriela Marques:** Não sei que base que o óleo não, a gente realmente vai todo mundo aqui precisar de ajuda até a gente chegar nessa primeira análise. Feito isso aí, pronto.

**Tatiana Nogueira:** M.

**Gabriela Marques:** Aí a gente automatiza tudo aqui e de vida que segue. Mas pra gente sair dessa dessa inércia aqui, esse primeiro passo vai ser mais difícil.

  
  

### **00:25:55**

  

**Gustavo De Paschoa Nolasco De Castro:** É isso que eu ia falar, ô Gabi, eu acho que a gente não tem como a gente fugir, talvez de ficar focados aqui entendendo os números é não sei se em conjunto, paralelo, enfim, mas para sair dessa nércho que a gente vai ter que pegar alguns casos e e ir olhando caso a caso na mão até conseguir ver todo o contexto para chegar no nesse funil. Pelo menos essa é minha percepção.

**Gabriela Marques:** Tipo, a gente pode pegar uma amostra dentro desse. Com quem que eu consigo esses 1700 contratos ou os 100 que estão pagos? A gente tem a relação deles. Eu acho que eu tenho. Pera aí.

**Tatiana Nogueira:** É, era o que eu ia perguntar. Rô, a gente consegue levantar os que deram optim no cartão lá na nossa jornada?

**Ronaldo Dias:** Sim.

**Tatiana Nogueira:** Aí eu pegaria uma amostra desses, Gabi.

**Gabriela Marques:** É, pega na esteira nova. Então, tipo assim, quantos contratos pagos a gente teve?

**Tatiana Nogueira:** Uhum.

**Gabriela Marques:** 100 contratos.

  
  

### **00:26:46**

  

**Gabriela Marques:** Tá bom. Desses 100, eh, quantos quantos eh eram elegíveis a cartão? 50.

**Tatiana Nogueira:** Isso.

**Gabriela Marques:** Quantos cartões saíram?

**Tatiana Nogueira:** A gente bate com Nolasco lá.

**Gabriela Marques:** cinco. Então, a gente tem que entender essa quebra de 50 pro CCO.

**Tatiana Nogueira:** Ok.

**Gabriela Marques:** Peguem esses contratos e aí a gente vai quebrar a cabeça em cima desses desses cont

**Andre Sanches Baliulevicius:** Mas vou vou vou colocar um um ponto,

**Gabriela Marques:** aqui.

**Andre Sanches Baliulevicius:** Gabi,

**Gabriela Marques:** Hum.

**Andre Sanches Baliulevicius:** nessa primeira o primeira quebra que você falou, quantos são elegíveis? Vale a gente quebrar o por são elegíveis ou por não são elegíveis pra gente entender se tá funcionando ou não esse filtro? Porque é aquela questão ali da política, né? Eles não são elegíveis, mas estão caindo na política e a política tá recusando ou ou ou alguma coisa não está sendo elegível e deveria ser, né? Acho bom quebrar os motivos tanto em política quanto em qualquer outra regra. Amen.

**Gabriela Marques:** Se vocês toparem amanhã de manhã, deixa eu ver um negócio aqui.

  
  

### **00:27:43**

  

**Gabriela Marques:** Eu eu acho que eu consigo chutar todas essas reuniões que eu tenho aqui e focar com vocês, tipo, até meio-dia. Eu tenho só umas 10:30 que talvez eu tenha que sair, mas às 11 eu volto, as outras eu consigo declinar.

**Tatiana Nogueira:** Que isso? Nosso one chefa. Brincadeira. Eu

**Lucas Souza:** É, a gente tem uma importante dearte na acho que é 10 horas, mas é a única que a gente também tem mais crítica. as outras a gente consegue dar Угуm.

**Gabriela Marques:** É, aí tipo quem precisa sair sai meia hora, depois volta. A gente fica pelo menos das 9 até meio-dia. Aí o único eh pré-trabalho que eu eu peço aqui pra gente tentar fazer é chegar amanhã de manhã com essa lista de contratos. Olha, vamos pegar um período, sei lá, até dia, vou chutar, acho que tanto faz o período, né? Até dia 25 de outubro, beleza? Ou até dia 15 de outubro. Aí vocês que mandam quantos contratos pagos?

**Lucas Souza:** Угуm.

**Gabriela Marques:** Vamos pegar a lista desses contratos aí.

  
  

### **00:28:52**

  

**Lucas Souza:** Вот

**Gabriela Marques:** A partir disso aí a gente começa, beleza? Desses pagos, quais são elegíveis? Aí a gente faz essa esse essa análise que o André sugeriu. Vamos lá. Quando aí vamos indo. Aí a gente faz isso amanhã de manhã. Se vocês toparem,

**Andre Sanches Baliulevicius:** Eu acho bom. Eu acho bom. Eu eu eu tenho duas MRs amanhã, então vou me juntar vocês só depois das 11, mas eu acho bom. Eu gusto, eu gus.

**Ronaldo Dias:** É,

**Andre Sanches Baliulevicius:** Não sei se tá sim,

**Ronaldo Dias:** eu acho acho que o gás ou alguém de motores ajudaria bastante.

**Gustavo De Paschoa Nolasco De Castro:** Eh M.

**Andre Sanches Baliulevicius:** acho que é importante.

**Ronaldo Dias:** Acho que tem como consultar na base de part experience decisioning o resultado, mas é mais fácil olhar pelo a extração do crio,

**Andre Sanches Baliulevicius:** Sim.

**Ronaldo Dias:** o o que saiu das políticas.

**Gustavo De Paschoa Nolasco De Castro:** É, não, mas amanhã eu foco aqui, puxo o Henrique aqui do meu time também, ficar ficamos nós dois olhando em conjunto aqui.

  
  

### **00:29:48**

  

**Gustavo De Paschoa Nolasco De Castro:** Esses números também são importantes aqui pra gente colocar nos nossos dashboards, até para conhecer as bases também que a gente tem, mas a gente acompanha e o que vai acontecer, provavelmente eu saio em algum momento, talvez o Henrique sa, enfim, a gente viu não, mas aí eu fico focado aqui também,

**Gabriela Marques:** Uhum.

**Gustavo De Paschoa Nolasco De Castro:** não tem problema nenhum.

**Gabriela Marques:** Então eu coloco o Henrique também

**Gustavo De Paschoa Nolasco De Castro:** Pode colocar o Henrique Carreira, por favor.

**Gabriela Marques:** aí, pessoal. Obrigada aí pela ajuda. É o que eu falei, é mais pra gente dar esse esse primeiro passo aqui.

**Andre Sanches Baliulevicius:** É,

**Gabriela Marques:** Aí a gente entendendo o que acontece aí aí já era.

**Andre Sanches Baliulevicius:** a gente tá todo mundo do mesmo barco,

**Gabriela Marques:** Aí a gente sozinho.

**Andre Sanches Baliulevicius:** né? E a gente tá todo mundo meio vendido e e se a gente chegar de novo pro Sérgio sem certeza, a gente vai

**Gabriela Marques:** E tá sendo difícil cruzar auto equity com cartão.

  
  

### **00:30:35**

  

**Andre Sanches Baliulevicius:** é

**Gabriela Marques:** parte de cartão, as métricas de cartão, a gente já tá legal com elas, sabe? A gente já consegue entender transação, MCC, desbloqueio, isso, aquilo, blá, isso tá tá tá caminhando bem. O problema é até chegar no cartão,

**Andre Sanches Baliulevicius:** até chegar no cartão.

**Gabriela Marques:** aí misturam dois produtos e aí vira essa salada, mas nós vamos chegar lá.

**Andre Sanches Baliulevicius:** Boa.

**Gabriela Marques:** Então, quem quem quem pode levar pra gente amanhã essa essa listinha de contratos ou se tiver algum lugar para extrair, vocês Ah.

**Tatiana Nogueira:** É, ô, você acha que é fácil conseguir esses casos de opin?

**Ronaldo Dias:** Nova esteiras. Sim.

**Tatiana Nogueira:** É, é, dá para pegar então? Eh,

**Ronaldo Dias:** Dá.

**Tatiana Nogueira:** eu te dando trabalho, desculpa.

**Ronaldo Dias:** Não,

**Andre Sanches Baliulevicius:** Mas assim,

**Ronaldo Dias:** mas tudo que for nova esteira eu é fácil de Oi.

**Andre Sanches Baliulevicius:** OPTIN não é contrato, hein? Optim não é contrato, hein?

**Tatiana Nogueira:** É, então,

**Ronaldo Dias:** Não,

**Tatiana Nogueira:** mas o que que eu faria paraa reunião de amanhã?

**Ronaldo Dias:** não.

  
  

### **00:31:29**

  

**Tatiana Nogueira:** O Rô levantaria aqui esses casos que deram optim na nova arquitetura.

**Andre Sanches Baliulevicius:** О.

**Tatiana Nogueira:** A gente manda pro Nolasco já dar uma olhada ali na política de tipo tava legível, não tava, já faz, já faz essa marcação.

**Gabriela Marques:** E além disso,

**Tatiana Nogueira:** Não sei o que que vocês acham.

**Gabriela Marques:** Tati, o que o que mais a gente precisa são os contratos pagos.

**Tatiana Nogueira:** Ah, tá bom. Daí então pode ser isso.

**Gabriela Marques:** Conto P.

**Tatiana Nogueira:** Acho que pô, acho que pode ter uma lista com lapid opt in aí, uma coluna pro Nolasco marcar ali se tava elegível ou não e outra se tava pago ou não. E a data, sei lá.

**Andre Sanches Baliulevicius:** Só que a gente precisa entender todos os pontos,

**Tatiana Nogueira:** Não precisar, se não tiar a data, não precisa. M.

**Andre Sanches Baliulevicius:** eh, todos os pontos onde tem elegibilidade e onde cada um consegue contribuir. Mas se a gente puser uma lista de vai 1000 contratos até o de auto equity até o dia tal pagos, né? Ah, daí a gente marca do lado, ah, de política de crédito, né?

  
  

### **00:32:20**

  

**Andre Sanches Baliulevicius:** Ah, ah, não, primeira coluna, gerou cartão ou não gerou cartão? Aí depois a gente vai marcando as outras coisas para aqueles que não geraram cartão.

**Gabriela Marques:** Eu

**Andre Sanches Baliulevicius:** Eh, tava, tinha optin,

**Lucas Souza:** О.

**Andre Sanches Baliulevicius:** não tinha optin, tava elegível, não tava elegível. quando passou na política de cartões, recusou e se recusou por qual motivo?

**Gabriela Marques:** acho que se deente,

**Andre Sanches Baliulevicius:** Eh,

**Gabriela Marques:** André, a gente cruzar três coisas, a gente vai conseguir investigar. Ó, me acompanhem. Vejam se faz sentido. Contrato pago sem distinção.

**Andre Sanches Baliulevicius:** contrato pago e cartão gerado. Что?

**Ronaldo Dias:** Yeah.

**Gabriela Marques:** Não, qual?

**Andre Sanches Baliulevicius:** Não,

**Gabriela Marques:** Contrato pago. Optin. Então, uma coluna do lado. Esse contrato que foi pago, ele tinha optin, sim ou não? E a terceira coluna é o cartão foi gerado?

**Andre Sanches Baliulevicius:** isso,

**Gabriela Marques:** Porque aí eu consigo ver se a pessoa deu optim e o cartão não foi gerado.

**Andre Sanches Baliulevicius:** isso aí é que eu preciso entender o motivo.

  
  

### **00:33:19**

  

**Andre Sanches Baliulevicius:** Isso,

**Gabriela Marques:** Exatamente.

**Andre Sanches Baliulevicius:** isso,

**Gabriela Marques:** É aí que a gente tem que atacar. Aí a gente vai investigando.

**Andre Sanches Baliulevicius:** isso,

**Gabriela Marques:** Acho que assim fica legal pra gente começar.

**Andre Sanches Baliulevicius:** é show.

**Ronaldo Dias:** Eh, Gus,

**Andre Sanches Baliulevicius:** É isso.

**Ronaldo Dias:** dúvida aqui só para saber que tipo de dado que talvez se a gente for cruzar ali, eu não tô trazendo Gus, mas eu não talvez seja por mais urgente também. Principal referência que eu tenho de identificador na estera nova é o lap id funciona?

**Gustavo De Paschoa Nolasco De Castro:** funciona. Eh,

**Ronaldo Dias:** Ah,

**Gustavo De Paschoa Nolasco De Castro:** em algumas políticas o Lipid tá com um nome de campo, em outras de cartão tá com outro nome, mas funcionam bem.

**Ronaldo Dias:** tá.

**Gustavo De Paschoa Nolasco De Castro:** Aí se quiser puder mandar para mim três informações.

**Ronaldo Dias:** Então,

**Gustavo De Paschoa Nolasco De Castro:** A primeira é a a LAP, acho que o CPF, se você tiver também ajuda, só pra gente e a data que esse cliente passou pela esteira ou criação de lead ou enfim, alguma data que eu consegui relacionar a esse cliente.

  
  

### **00:34:10**

  

**Gustavo De Paschoa Nolasco De Castro:** Essas três informações eu já consigo correr atrás das outras informações da

**Ronaldo Dias:** p\*\*\*\*, a criação do lead é mais fácil, tá? Eh,

**Gustavo De Paschoa Nolasco De Castro:** Pode ser,

**Ronaldo Dias:** o único ponto é que ela não é exata,

**Gustavo De Paschoa Nolasco De Castro:** pode ser.

**Ronaldo Dias:** porque não necessariamente o lead chegou naquele ponto no mesmo dia, tá?

**Andre Sanches Baliulevicius:** M.

**Gustavo De Paschoa Nolasco De Castro:** Não concordo.

**Ronaldo Dias:** Pode ser aqui.

**Gustavo De Paschoa Nolasco De Castro:** É, é mais para eu tentar fazer um range aqui de filtro para ficar mais fácil para achar isso no no na extração. É só por conta disso.

**Ronaldo Dias:** Perfeito. Então eu vou pegar,

**Gustavo De Paschoa Nolasco De Castro:** Mas

**Ronaldo Dias:** eu vou gerar uma base dos pagos no volto equity desse mês. Deve ser em torno de uns 160 e poucos clientes. E aí a gente extrai essas informações de eh Laped, CPF, criação do lead. Eu consigo pegar aqui, acho que acredito que fácil se ele foi ou não elegível naquela primeira checagem da política de crédito, se ele deu optim opt out no na tela de oferta e aí eu fico na dependência da informação de política, de como foi ali na na análise da política, porque eu eu teria mais trabalho de pegar e se efetivamente pegou o cartão ou não,

  
  

### **00:35:05**

  

**Gustavo De Paschoa Nolasco De Castro:** Uhum. Tá bom.

**Ronaldo Dias:** tá?

**Gustavo De Paschoa Nolasco De Castro:** Combinado aí.

**Ronaldo Dias:** É,

**Gustavo De Paschoa Nolasco De Castro:** F.

**Ronaldo Dias:** eu não sei se você tem essa informação ou se eu é outra pessoa que tem essa informação, se o cliente, se o cartão foi emitido, efetivado.

**Gustavo De Paschoa Nolasco De Castro:** Tá. Eu eu consigo, eu acredito que iss aqui é justamente o conceito da política de cartão de crédito. Eh, então acho que a gente tem aqui, mas eu consigo marcar isso certinho. Aí a única coisa que eu ia te pedir, se você puder fazer com alguma data fechada, 26, 27, alguma coisa assim, aí eu, assim que você me mandar, eu já consigo fazer as extrações aqui. A gente já vai mais preparado para amanhã.

**Ronaldo Dias:** 26 27.

**Andre Sanches Baliulevicius:** Oh.

**Ronaldo Dias:** Como assim? Você tá falando data fechada, um dia fixo.

**Gustavo De Paschoa Nolasco De Castro:** É, é isso.

  
  

### **00:35:43**

  

**Ronaldo Dias:** É que o volume é muito pequeno,

**Gustavo De Paschoa Nolasco De Castro:** Vai ser só um dia.

**Ronaldo Dias:** né? A gente vai analisar sete clientes, seis, sete clientes no dia.

**Lucas Souza:** Não,

**Gustavo De Paschoa Nolasco De Castro:** Pode até dia 27.

**Lucas Souza:** eu acho que do começo do mês até até É.

**Ronaldo Dias:** É,

**Gustavo De Paschoa Nolasco De Castro:** É dia 27,

**Ronaldo Dias:** eu ia,

**Gustavo De Paschoa Nolasco De Castro:** por exemplo.

**Ronaldo Dias:** ia do dia 1 até o dia 27,

**Gustavo De Paschoa Nolasco De Castro:** Isso. Show.

**Ronaldo Dias:** que eu fecho o dia fechado,

**Gustavo De Paschoa Nolasco De Castro:** Pode ser. Ótimo.

**Ronaldo Dias:** tá? M.

**Amanda Rieth Torbes:** Ô Igor, tem mais alguma informação que seria válida paraa gente monitorar daqui ou essas a gente já consegue também se precisar para ver alguma mudança resultado.

**Igor F A Rodrigues:** Hum. Não sei de falar, mas dá pra gente ver na base de de cartão a relação desses contratos e puxar em em

**Lucas Souza:** Se tiver Да.

  
  

### **00:36:24**

  

**Igor F A Rodrigues:** contrats a todos os todos os contratos que estavam elegíveis e que foram pagos também. Não é possível.

**Amanda Rieth Torbes:** Tá, mas consegue casar com os dados, já que o Ronaldo vai levantar suficiente para nós também, tá? M.

**Andre Sanches Baliulevicius:** surgiu uma dúvida aqui para mim. Eh, eu não sei em que momento isso acontece, mas tem os clientes que deram um optim e tudo mais, segue na esteira de auto equity e em algum momento na assinatura ou pouco antes da assinatura, ele declara que quer tirar o OPT in, que não quer mais, que não quer o cartão. Não, isso fica gravado em algum lugar, como que é no atendimento? Vocês sabem?

**Gabriela Marques:** Ele tem que voltar pro início da esteira.

**Andre Sanches Baliulevicius:** Ah, ele tem que voltar pro início da esteja. Ah, tá,

**Ronaldo Dias:** Eh, no.

**Gabriela Marques:** Então aí ele volta como um lead sem optim.

**Andre Sanches Baliulevicius:** tá bom. Ah, então a gente tem que tomar cuidado para não ter tirar essas duplicidades também, porque eu não sei quantos acontecem,

  
  

### **00:37:31**

  

**Lucas Souza:** Угуm.

**Andre Sanches Baliulevicius:** mas esse cliente não é um cliente que sim e depois um cliente que não. É, é simplesmente um cliente que não deu optimin,

**Ronaldo Dias:** É a mesma pessoa.

**Andre Sanches Baliulevicius:** né?

**Gabriela Marques:** Mas eu acho que não vai ter problema porque o contrato dele não foi pago.

**Andre Sanches Baliulevicius:** Ah,

**Gabriela Marques:** Então a gente vai tirar ele,

**Andre Sanches Baliulevicius:** o contrato do OP não foi pago.

**Ronaldo Dias:** Eu vou, a gente vai partir dos pagos.

**Andre Sanches Baliulevicius:** Boa.

**Gabriela Marques:** tirar ele do número, entendeu?

**Gustavo De Paschoa Nolasco De Castro:** É, a LAP também alteraria, né? Eu tô falando bombeira.

**Gabriela Marques:** Sim,

**Ronaldo Dias:** Se ele der um pedido novo,

**Gabriela Marques:** sim,

**Ronaldo Dias:** é uma lap.

**Gabriela Marques:** sim.

**Gustavo De Paschoa Nolasco De Castro:** Tá bom.

**Gabriela Marques:** Acho que não vai dar duplicidade não, André. Mas beleza, gente. Então, fechou.

**Andre Sanches Baliulevicius:** Valeu, pessoal.

**Gustavo De Paschoa Nolasco De Castro:** Valeu. Obrigado, hein?

**Ronaldo Dias:** Valeu, Eu

**Gustavo De Paschoa Nolasco De Castro:** Yeah.

  
  

### **A transcrição foi encerrada após 00:38:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr