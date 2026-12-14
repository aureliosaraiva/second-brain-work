# **ð Observações**  

 jul. 2, 2026

## **Quinzenal Estruturação e Reestruturação \<\> Business Platform**

convidado [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Quinzenal Estruturação e Reestruturação \<\> Business Platform](https://calendar.google.com/calendar/event?eid=OW83a2EzODEycmYxc2oxZGZxaXNvajA2cGlfMjAyNjA3MDJUMTczMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?usp=drive_web&tab=t.97w20hxf29t3) 

  
  

### **Resumo**

Reunião alinhou automação de pagamentos, padronização de dados e critérios de elegibilidade para nova arquitetura de crédito.  
  
**Fluxo de Pagamento Integrado**  
Automação da formalização de débitos visa otimizar processos através da integração com o orquestrador e plataformas de decisão. A estratégia inclui consultas estaduais para quitação eficiente.  
  
**Governança e Padronização Dados**  
Decisão tomada de manter a nomenclatura existente para assegurar rastreabilidade e integridade dos dados de saída. Todos os campos detalhados serão disponibilizados para consumo das plataformas.  
  
**Elegibilidade e Fluxos Canal**  
Identificação via Cédula de Crédito Bancário mãe define o direcionamento correto entre arquiteturas. Casos envolvendo garantidores devem ser direcionados para o fluxo comercial antigo temporariamente.

  
  

### **Próximas etapas**

  - \[Gustavo De Paschoa Nolasco De Castro\] Entrega da Política: Definir e comunicar a data de entrega final da política de débitos parametrizada. O responsável deve informar os demais envolvidos sobre o cronograma de conclusão.
  - \[Marcelo Lucio Onofre Nogueira, Filipe Zonatto Gusson, Aurélio\] Alinhamento Técnico: Reunir com Aurélio e Zonato para definir a localização e os detalhes técnicos da implementação dos outputs de débitos. Este encontro visa alinhar a arquitetura necessária antes do desenvolvimento.
  - \[Gustavo De Paschoa Nolasco De Castro\] Enviar Lista Campos: Enviar para Zonato a lista contendo todos os campos que serão utilizados como output. A ação visa garantir a governança e a rastreabilidade das informações no sistema.
  - \[The group\] Ajustar LAN Simulation: Ajustar o sistema de gerenciamento de esteiras para incluir uma marcação específica para Top Up, garantindo que estes leads não sejam direcionados incorretamente para a esteira antiga.
  - \[The group\] Atualizar Aplicativo: Atualizar a consulta do aplicativo para considerar tanto a nova experiência quanto a antiga ao verificar se um lead é Top Up, garantindo o direcionamento correto.
  - \[Gustavo De Paschoa Nolasco De Castro\] Verificar Indicador: Verificar com a equipe se existe um indicador disponível para a incidência de casos de Top Up com garantidor.
  - \[Gustavo De Paschoa Nolasco De Castro\] Confirmar Regras: Confirmar com o Fer se a lista de regras para a nova esteira já contempla a exclusão de leads que são Top Up.

  
  

### **Detalhes**

  - **Fluxo de Pagamento de Débitos Veiculares**: Tatiana Nogueira apresenta o problema no fluxo atual de pagamento de débitos veiculares, que exige a atuação manual tanto da equipe de formalização quanto da equipe de BSP ([00:00:53](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.yciwujumhoxp)). A proposta discutida consiste em automatizar a parte da formalização, mantendo a equipe de BSP responsável pela quitação dos débitos, e implementar a consulta de regras específicas por estado dentro da política de contratos para detalhar os débitos a serem quitados ([00:02:19](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.irtfz44h8rzf)).
  - **Integração Técnica e Orquestração do Fluxo**: A discussão aborda a necessidade de ajustes técnicos para integrar o sistema de contratos, a plataforma de Decision e o orquestrador ([00:03:28](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.4fwvlfmulyfh)). Renan Santos esclarece que, independentemente da implementação, haverá uma alteração no orquestrador devido à nova etapa de consulta à política, e Ronaldo Dias reforça a necessidade de considerar essa mudança tanto para o produto de Topup quanto para novas aplicações ([00:04:45](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.o5bpn7bthblh)).
  - **Tratamento de Débitos Superiores ao Saldo do Empréstimo**: Gustavo De Paschoa Nolasco De Castro levanta a questão de cenários em que o valor dos débitos do cliente excede o valor a ser recebido no crédito ([00:06:49](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.m76b72pxgng1)). O procedimento atual envolve derivar esses casos para o time comercial ou rejeitar o lead, sendo considerado uma exceção rara ([00:07:47](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.jvbwomhd1mu)). Tatiana Nogueira e Gustavo De Paschoa Nolasco De Castro concordam em deixar essa discussão em paralelo, focando na criação de uma regra automática de negativa para evitar fluxos incorretos futuramente ([00:08:39](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.vrwen2fozo2)).
  - **Status e Parametrização da Política de Débitos**: Gustavo De Paschoa Nolasco De Castro confirma que a versão 1 da política de débitos está pronta e que o time está parametrizando as regras específicas por estado ([00:10:33](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.uevfqw7sw35v)). Os participantes discutem a implementação técnica, decidindo que a consulta deve ocorrer dentro da política de contratos para otimizar chamadas de API e manter a eficiência do cache ([00:11:48](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.gda6elnmnnw9)).
  - **Padronização de Outputs e Governança de Dados**: O debate gira em torno da estrutura de dados e da nomenclatura de saída (outputs) que serão consumidos pelas plataformas de Decision e outras áreas ([00:14:20](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.rk78g7f8j18n)). Marcelo Lucio Onofre Nogueira defende o uso de padrões de nomenclatura existentes para evitar a criação desnecessária de novos prefixos, enquanto Gustavo De Paschoa Nolasco De Castro enfatiza a importância da rastreabilidade dos dados . O consenso final é manter a padronização atual, mas disponibilizar todos os campos detalhados como outputs para garantir a integridade da informação .
  - **Prazos para a Política de Débitos**: Tatiana Nogueira solicita a definição de um cronograma para a entrega da política de débitos parametrizada, com o objetivo de concluir o desenvolvimento o mais breve possível, preferencialmente próximo aos dias 7 ou 9. Ficou alinhado que os ajustes de integração e o suporte para o "inner source" serão coordenados com as equipes de estruturação e orquestração ([00:24:09](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.n5wt39op8e63)) ([00:26:09](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.n1jp8ufy1yrg)).
  - **Elegibilidade e Identificação de CCB Mãe**: Rodrigo Silva De Carvalho e Tatiana Nogueira discutem a importância de utilizar o RDA como fonte de dados para identificar contratos com a estrutura de "CCB mãe" ([00:27:13](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.qfqekrh2gb8n)). Essa identificação é essencial para direcionar os clientes corretamente entre a nova arquitetura e a esteira atual, devendo ocorrer preferencialmente na etapa de pré-qualificação (PQ) para evitar que o lead avance para um fluxo incompatível ([00:30:20](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.aey6t9ezfavu)).
  - **Direcionamento de Canais e Experiência do Usuário**: Renan Santos explica como o sistema segmenta leads de diferentes canais, como Web e B2B, garantindo que sejam marcados corretamente para a nova ou antiga esteira ([00:35:01](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.daj4bx57nyyj)). A equipe alinha que, no caso do aplicativo, a verificação da CCB mãe deve ocorrer antes de oferecer o Topup, garantindo que o cliente inicie apenas a experiência compatível com o seu perfil ([00:36:57](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.t2yy8xyaupye)).
  - **Restrições para Garantidores e Próximos Passos**: O grupo identifica que leads com garantidores apresentam restrições que impedem o processamento pela nova arquitetura neste momento ([00:39:27](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.9k5wcyksp8ap)). Renan Santos orienta que esses casos devem ser bloqueados ou direcionados para o fluxo comercial antigo, até que uma solução específica para garantidores seja implementada no terceiro trimestre. Os participantes concordam em monitorar esse cenário, reconhecendo que se trata de uma limitação temporária enquanto o novo fluxo é consolidado ([00:40:14](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.j0magkd3vv5j)) ([00:42:00](https://docs.google.com/document/d/1bOEt608RO0izIOtve7HkN05gU8M_EjKl5ztlCMibg9E/edit?ouid=108913238464406425154#heading=h.wz5hgj2i1rx5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NUnACdJqN62gFgtPAahnDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Quinzenal Estruturação e Reestruturação \<\> Business Platform - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** Eh, acho que você já tá par disso, não sei, mas se você quiser já ir levantando aí quais são os pontos para depois falar. Eh, acho que te dou um tempinho porque eu não deixei, não te falei antes para você se preparar até. Me desculpa.

**Marcelo Lucio Onofre Nogueira:** Não, mas eu eu tô por dentro aí do na eh na verdade é mais a

**Tatiana Nogueira:** É de acho que você tá por dentro, né?

**Marcelo Lucio Onofre Nogueira:** gente definir eh se vão ser aquelas quatro variáveis de output ali somarizadas ou se se vai ser o detalhamento,

**Tatiana Nogueira:** Tá bom.

**Marcelo Lucio Onofre Nogueira:** né?

**Tatiana Nogueira:** Tá aí,

**Marcelo Lucio Onofre Nogueira:** E aí onde vai salvar.

**Tatiana Nogueira:** tá, só tá bom. Só só me ajuda aí. Eu vou até mandar esse link para Aurélio, se ele conseguir entrar. Deixa eu ser que esse horário não é bom para ele. Eh, mas enfim,

**Marcelo Lucio Onofre Nogueira:** Vamos dar um ping no zonato,

**Tatiana Nogueira:** vou mandar.

**Marcelo Lucio Onofre Nogueira:** tá? Tá que tá tocando.

**Tatiana Nogueira:** Quer pôr ele aqui? Pode pôr. Você consegue chamar ele por gentileza?

**Marcelo Lucio Onofre Nogueira:** Acho que é se ligou.

  
  

### **00:00:53**

  

**Tatiana Nogueira:** entrar aqui da que vou orar. Boa. Eh, vou explicar aqui eh então a o problema e aí o que que a gente tá pensando. Eh, então, eh, qual que é a questão aqui? Eu desenho o fluxo bid. como funciona o fluxo de pagamento de débitos veiculares eh na esteira atual, tá? Então, hoje tem atuação do time de formalização e também tem a atuação do time de BSP. O time de formalização, ele fica responsável por eh identificar ali que ele tem que o cliente no crio mesmo, né? Vem que o cliente tem algum débito e aí ele faz a consulta desses débitos, já vem lá falando quais são esses débitos, né? Mas ele faz a consulta na na ZPEI e aí ele sinaliza a e ele consulta algumas regras específicas também para aí discriminar na linha do tempo quais são os débitos específicos que precisam ser quitados. E aí o a já tem uma integração ali com o banquinho que chega pro analista de BSP eh o valor somado desses débitos. Então ele sabe que tem débitos, mas para ele saber qual débito ele tem que quitar, ele vai até o MDO, vai na linha do tempo, pega esse débito, adébito, gera o boleto de quitação e aí ele quita esses débitos veiculares.

  
  

### **00:02:19**

  

**Tatiana Nogueira:** Eh, qual que foi a proposta que eu falei? Bom, para por que que eu já não automatizo essa parte de de formalização e e por enquanto deixa ainda o time de BSP quitando, né? E depois a gente evolui também para melhorar essa estrutura de banquinho, BSP, né? E não só focado nisso, mas na estrutura como um todo. E aí começa que o time aqui de motores já criou uma política de débitos que fica dentro aí no Lásco me corrige qualquer coisa, tá? Ela fica dentro dessa política de contratos. E aí eu só queria pegar de certinho as datas, que não sei se tá concluído mesmo ou não, mas daí daqui a pouco a gente fala disso. Mas então já existe uma política de débitos que vai cuspir, né, eh quais são esses eh débitos que tm que ser quitados. Só que ele não faz a consulta das regras específicas. Então a ideia é que a gente adicionasse e a essas regras específicas para serem consultadas. E aí noas entendi que o Aurélio está de acordo com isso também. Então, teria esse trabalhinho a mais, né, de acrescentar essa consulta, que é tipo, ah, Rio Grande do Norte, Mato Grosso do Sul, tem essas particularidades.

  
  

### **00:03:28**

  

**Tatiana Nogueira:** E aí essa informação subiria direto no banquinho eh já discriminada detalhadamente. Ao invés de est somado, já viria eh, detalhadamente. Eu coloquei aqui consumir dados da Lápio, mas daí tem um pontinho de amarração que os débitos detalhados vão estar vão estar em decision, né? Então, não sei se de decision tem que ir para lápis da como é que seria esse meio termo de esse meio aí entre lap e decision é verdade.

**Marcelo Lucio Onofre Nogueira:** Tem na jogada também.

**Tatiana Nogueira:** Então tá tá tá bom. Então tem essa questão da gente amarrar certinho. É, né? Eh, enfim. Eh, mas enfim, estaria disponível no ambiente que chegaria ali no banquinho discriminado e aí o analista de BSP já ia saber lá mesmo eh para poder gerar os boletos de equitação e quitar. E aí que eu coloquei o que precisaria de ajuste. Então esse ajuste na política que eu falei, eh essa questão de eu coloquei na lap, mas não sei se é user, eh, onde que é user ens, onde que é certinho, teria esse ajuste. Eh, e aí aqui a gente faria eh pelo time de estruturação, mas aí acho que é algo que tem que tá bem amarrado aqui com o time de orquestração, que seria o o, né, desse tema.

  
  

### **00:04:45**

  

**Tatiana Nogueira:** Eh, no banquinho a gente tem que criar esses campos novos. E aí, Zanata, até falando com o Gui, seria algo que ficaria em contracts, mas ele falou: "Putz, não consigo encaixar, mas poderia disponibilizar o Natã para fazer o inner source e o o Zonato tem domínio desse tema". Então, de repente, a gente poderia combinar ali de fazer mais pelo time de estruturação, mas lá com o apoio deles. E aí, time de orquestração, acho que aqui eu fiquei na dúvida, Renan, eh, você que tá mais mergulhado nesse tema também, se a gente não precisaria ajustar o orquestrador, porque a política vai devolver Greyzonia e aí eu, até onde eu sei, tudo que dá Greyzone eh tá caindo para fall, né? E aí o L tá sendo descartado, só que esse caso não deveria ser descartado. Então falei aqui o fluxo como todo. Então tem esses pontos paraa gente discutir, alinhar quem faria o quê, se é isso mesmo e pôr os pingos nos

**Renan Santos:** sobre o ponto do orquestrador, vai ter alteração de qualquer forma para caus da step, né? Vai ser uma step nova, vai ter uma consulta política, mesmo que seja dentro de proposo ou fora de propôso, ali, eh, precisaria ter essa alteração no adquestrador também.

  
  

### **00:05:57**

  

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Tá, mas aí a gente Ah,

**Ronaldo Dias:** eu acho que aí é só não esquecer que a gente tem duas mudanças,

**Tatiana Nogueira:** lá.

**Ronaldo Dias:** provavelmente, tá? uma na PQ,

**Tatiana Nogueira:** Hum.

**Ronaldo Dias:** porque hoje, ah, talvez isso não seja um problema para para Top, né?

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** Mas eh,

**Tatiana Nogueira:** Então, mas aqui era o que queria sentar, tá? Rô, desculpa te cortar. A gente tá falando do top,

**Ronaldo Dias:** tá,

**Tatiana Nogueira:** mas é um componente de débit, então a gente já pode deixar para Perch Loan também.

**Ronaldo Dias:** valeria para todos, né? Tá? Eh, acho que débito na PQ a gente olha só pro que a pessoa declarou que tem dívida, né, no veículo. Acho que não necessariamente o veículo tem algum débito do tipo multa, alguma coisa assim, que acho que é o que a gente tá verificando agora. Além disso, acho que a gente só vai olhar de novo pra questão de débitos na política de contratos. E aí teria ajuste nessa política, porque é onde a gente faz a chamada lá pros API, né?

**Tatiana Nogueira:** Então, mas isso acho que Zonata já tá zonata não,

**Ronaldo Dias:** Mas a gente continua o G já deve estar no

  
  

### **00:06:49**

  

**Tatiana Nogueira:** desculpa. O Nolasco já tá alinhada.

**Ronaldo Dias:** radar.

**Tatiana Nogueira:** Ah.

**Gustavo De Paschoa Nolasco De Castro:** É, então alteração lá na política de contrato mesmo, eh, a gente vai discriminar e colocando essas regras específicas, que é aquela tabela lá daquele PDF, tá, Tati, que que a gente passou aí, isso era o acho que o segundo ponto daquela lista de prioridades que a gente tava vendo. Fer já tá fazendo isso também. Eh, só tem um ponto, tá, que aí respondendo um pouco sua pergunta, que ela conversa com esse tema também, daquele cenário em que o cliente tem mais débito do que o valor que ele vai receber, né? O que que acontece? Falei com o Gui ontem e aí ele comentou que o que que nesse cenário ele falou que assim, cara, ele nunca viu acontecer. O máximo que ele conseguiu ver que assim é um cliente que ele tava com acho que 70% do valor que ele ia receber eh do do valor que ele ia receber, ele tava em débitos. Ele deu o exemplo aqui de R$ 20.000, o cara tava tinha um saldo de 14.000.

  
  

### **00:07:47**

  

**Gustavo De Paschoa Nolasco De Castro:** Mas usualmente o que que eles fazem neste cenário, tá? Eles basicamente derivam esse cara no pro derivam o lead pro comercial. O comercial entra em contato com o cliente novamente para ver se ele mesmo vai fazer o pagamento dos débitos. Se o cliente não aceitar, aí eles rejeitam lá no final da da esteira, né? Senão, se o se o Lid aceitar, aí ele segue pr pra contratação, tá? Aí eu não sei como que a gente faria isso, tá? Mas ele falou que é um cenário extremamente assim, é uma exceção. Ele mesmo falou que nunca viu acontecer, foi mais esse exemplo que ele trouxe.

**Tatiana Nogueira:** Tá.

**Gustavo De Paschoa Nolasco De Castro:** O que a gente pode fazer e depois alinhado com eles é se a gente vê,

**Tatiana Nogueira:** M.

**Gustavo De Paschoa Nolasco De Castro:** coloca um percentual, sabe, valor valor versus saldo total de dívidas e a gente coloca alguma coisa para tentar blindar, isso já recusa direto, entendeu?

  
  

### **00:08:39**

  

**Gustavo De Paschoa Nolasco De Castro:** ao invés de mandar para formalização, mas isso teria que ser alinhado lá com

**Tatiana Nogueira:** Tá. Eh,

**Gustavo De Paschoa Nolasco De Castro:** eles.

**Tatiana Nogueira:** acho que a gente pode olhar esse case aí apartado. Talvez realmente seja uma preocupação menor para agora, mas eu acho que para depois vai ser uma preocupação,

**Gustavo De Paschoa Nolasco De Castro:** Sim.

**Tatiana Nogueira:** por essa estrutura de CCB mãe, a tendência é que o cliente começa a pegar créditos menores. Então, tipo crédito de R$ 5.000, de R$ 2.000, né? Então, aí eu acho que pode esbarrar nesses cenários, né? Esses cenários começarem a aumentar. Mas acho que a gente pode, tipo, para agora não ser uma preocupação, mas eu só pensaria, dado que nesse começo não vai ter atendimento de consultor, né? Eh, e esqueci o outro cenário que você falou, mas enfim, nenhum dos dois cenários a gente vai conseguir contemplar.

**Gustavo De Paschoa Nolasco De Castro:** Comercial.

**Tatiana Nogueira:** É,

**Gustavo De Paschoa Nolasco De Castro:** Comercial.

**Tatiana Nogueira:** é comercial, mas você tinha falado algum outro também que eles fazem.

  
  

### **00:09:32**

  

**Ronaldo Dias:** é que deriva paraa formalização.

**Gustavo De Paschoa Nolasco De Castro:** Opcel é formeção para ele deriva

**Ronaldo Dias:** Provavelmente formalização manda pro comercial e o comercial faz o contato com o cliente,

**Tatiana Nogueira:** É, aí, tá,

**Ronaldo Dias:** né?

**Tatiana Nogueira:** então isso a gente não vai ter ainda. Então assim,

**Gustavo De Paschoa Nolasco De Castro:** S.

**Tatiana Nogueira:** a gente não conseguiria contornar se tiver algum cenário desse. Acho que só vale a pena a gente prever eh ali alguma negativa assim pro cliente, sabe? Daí eu não sei aonde que deveria estar essa negativa, se se a que eh não sei, daí a gente tem que pensar, porque daí, tipo, a política vai dar que eh que ele tem, sei lá, eh 2.000 de débito, não vou pôr um valor maior, que ele tem 10.000 de débitos e que ele pediu eh R$ 9.000, R$ 1000, então aí não daria nesse caso. Então, tipo, a, não sei se é o orquestrador, mas enfim, alguém pegaria que o valor tá mai cadastraria essa regra que o valor tá maior do que o que dá eh não seria o saldo suficiente para quitação do e aí a gente daria uma negativa pro cliente, sabe?

  
  

### **00:10:33**

  

**Gustavo De Paschoa Nolasco De Castro:** Sim, sim. Não,

**Tatiana Nogueira:** Eh,

**Gustavo De Paschoa Nolasco De Castro:** a ideia é essa. Talvez alguma coisa de comprometimento,

**Tatiana Nogueira:** não sei se na política

**Gustavo De Paschoa Nolasco De Castro:** comprometimento ou um percentual,

**Tatiana Nogueira:** isso.

**Gustavo De Paschoa Nolasco De Castro:** mas é o que eu comentei, né? A gente pode olhar isso paralelo com o time de formalização nesse cenário,

**Tatiana Nogueira:** Tá bom, então vamos continuar.

**Gustavo De Paschoa Nolasco De Castro:** tá?

**Tatiana Nogueira:** Mas daí é só, bom, vamos falar disso depois, então se é o que menos impacta. Mas daí eu só queria entender se a gente não fizer nada o que vai acontecer com o cliente. Mas beleza, vamos deixar isso na gaveta. E aí, falando da política de débitos, então ela está pronta, não está?

**Gustavo De Paschoa Nolasco De Castro:** V1 sim, que é aquele aquela versão que o pessoal faz,

**Tatiana Nogueira:** Tá.

**Gustavo De Paschoa Nolasco De Castro:** mas aquelas regras específicas o FER ele tá começando a parametrizar agora em contato com o time de formalização.

  
  

### **00:11:09**

  

**Tatiana Nogueira:** Uhum. Tá.

**Gustavo De Paschoa Nolasco De Castro:** Então que aquele aquelas regras específicas dos estados.

**Tatiana Nogueira:** Ô, Rodrigo. Uhum.

**Gustavo De Paschoa Nolasco De Castro:** Eh,

**Tatiana Nogueira:** Ah, ele já tá puxando a questão daquelas regras específicas,

**Gustavo De Paschoa Nolasco De Castro:** e aí também parte já já tá olhando.

**Tatiana Nogueira:** então. Também. Ah, maravilha.

**Gustavo De Paschoa Nolasco De Castro:** É que naquele naquele materialzinho que a gente falou na terça, esse era o segundo ponto que entrava junto com débitos, né?

**Tatiana Nogueira:** Eh, não sei.

**Gustavo De Paschoa Nolasco De Castro:** Então a gente termina esses

**Tatiana Nogueira:** É porque a gente tava em definição, mas daí beleza,

**Gustavo De Paschoa Nolasco De Castro:** dois.

**Tatiana Nogueira:** então, porque daí a definição que eu cheguei com Aurélio de realmente fazer a consulta na política e vocês já estão endereçando, tá? Ô, Rodrigo,

**Gustavo De Paschoa Nolasco De Castro:** Uhum.

**Tatiana Nogueira:** tinha algum ponto em aberto da política ou Marcelo? Enfim, que daí a gente já alinha aqui.

**Rodrigo Silva De Carvalho:** quer reagir aí, Marcelo, primeiro fala aí,

  
  

### **00:11:48**

  

**Marcelo Lucio Onofre Nogueira:** O primeiro é é uma dúvida se a gente vai usar a política de contrato e vai usar o driver das API lá dentro ou se vai ser a consulta, porque tem uma política específica dos API, né?

**Gustavo De Paschoa Nolasco De Castro:** Eu posso olhar aqui?

**Marcelo Lucio Onofre Nogueira:** Porque senão seria senão seria dois chamadas,

**Gustavo De Paschoa Nolasco De Castro:** Eu acho que a política desapia. Sim,

**Marcelo Lucio Onofre Nogueira:** sabe?

**Gustavo De Paschoa Nolasco De Castro:** eu acho que a política desapei. Eu já confirmo para você

**Marcelo Lucio Onofre Nogueira:** Porque aí a gente precisa chamar duas políticas,

**Gustavo De Paschoa Nolasco De Castro:** aqui.

**Marcelo Lucio Onofre Nogueira:** uma para a de contrato e a outra para de a outra para executar os AP, né? Aí se fosse se pudesse adicionar a mesma lógica que naapen como driver da política de contrato, acho que poderia ser melhor,

**Gustavo De Paschoa Nolasco De Castro:** Tá bom. Eu eu acho que é na própria colítica de cada,

**Ronaldo Dias:** Acho que Marcelo acho que só tem só tem um ponto.

**Marcelo Lucio Onofre Nogueira:** tá?

**Gustavo De Paschoa Nolasco De Castro:** tá?

  
  

### **00:12:27**

  

**Gustavo De Paschoa Nolasco De Castro:** Mas eu já te

**Ronaldo Dias:** Desculpa, Furafil e Felipe. Eh, a Zap é uma chamada, uma consulta bem cara,

**Gustavo De Paschoa Nolasco De Castro:** confirmo.

**Ronaldo Dias:** por isso que a gente faz ela no final da esteira. Eh, se a gente for fazer duas chamadas, acho que teria que ver a questão do cash, né, pra gente não bater duas vezes, porque tem um custo mais alto, porque em contratos a gente bateria, acho que de qualquer forma, por um guardreio ali. E se a gente for antecipar muito na jornada, tem que entender se isso não vai trazer um custo muito elevado, tá?

**Gustavo De Paschoa Nolasco De Castro:** Eu eu acho que a dúvida do Marcelo tá relacionada a se ele vai chamar política da Zap que tá no crio ou a política de contrato.

**Ronaldo Dias:** diretamente.

**Gustavo De Paschoa Nolasco De Castro:** É, ele não vai consultar diretamente apeita.

**Ronaldo Dias:** Não, não, mas é de qualquer forma, mas cacheia nesse caso,

**Gustavo De Paschoa Nolasco De Castro:** Tá cheia, tá

**Ronaldo Dias:** tá? Então, perfeito.

**Gustavo De Paschoa Nolasco De Castro:** cheia.

**Marcelo Lucio Onofre Nogueira:** E e eu chamar duas vezes, tá Ronaldo? Não precisa chamar o ponto era não chamar a política de contrato exapo ponto que a gente decide que a gente vai ter que mostrar os débitos.

  
  

### **00:13:24**

  

**Marcelo Lucio Onofre Nogueira:** Então se ela tiver dentro da política de contrato é a chamada só e ele mais seria mais simples,

**Gustavo De Paschoa Nolasco De Castro:** Já te confirmo.

**Marcelo Lucio Onofre Nogueira:** tá?

**Filipe Zonatto Gusson:** É, mas a gente a gente já combinado de ser na política de contrato, né?

**Marcelo Lucio Onofre Nogueira:** Mas é essa mesmo. É o que é o que é o que tá tá levantando aí.

**Filipe Zonatto Gusson:** Porque

**Marcelo Lucio Onofre Nogueira:** Mas é o que tem que ser combinado mesmo.

**Filipe Zonatto Gusson:** não, mas o que a gente tinha combinado era ser na política de contrato, né? É, na política de contrato retornar o ter os débitos.

**Gustavo De Paschoa Nolasco De Castro:** Sim. Sim. É que eu não lembro, Zonato, se na política de contrato eh a gente faz a consulta diretamente da Zi ou se a gente chama a política das API dentro da política de contrato. Aí eu não eh como elas não se conversam diretamente, né? Por mais que a gente chame a política desapio dentro de contrato, eu não sei se as variáveis já estão evoluindo. Aí é só isso que eu vou confirmar com o FER.

  
  

### **00:14:20**

  

**Marcelo Lucio Onofre Nogueira:** Aí o outro ponto era eh, a gente foi, voltou, foi, voltou, foi, voltou, foi, voltou, mas quais são as saídas ali? Porque o Zonato precisa desse detalhamento lá na frente. Eh, o que vai ser mostrado na tela, o que é que vai ser persistivo em AS precisa ter todo o detalhe. Então, o que é que vai retornar da política? Só pra gente entender o que que tá sendo planejado de output, o que é que tá sendo planejado de dados da política de variáveis que vai retornar ou nenhum dos dois ou um dos dois, enfim, é só para bater esse martelo.

**Gustavo De Paschoa Nolasco De Castro:** da política. Eu acho que só as quatro informações ali, pelo que eu entendi, a gente não vai precisar criar os outputs para as outras 80 variáveis. Entendi que isso ia ser pego diretamente do do RDA. Eu tô com isso na cabeça. Eh, então o que eu imagino aqui são somente aqueles quatro outputs que a gente falou. Aí só o nome do output que aí eu pedi, ô Marcelo, para Miriam falar com você.

  
  

### **00:15:26**

  

**Gustavo De Paschoa Nolasco De Castro:** falou na F ris Risk leads ontem sobre o os impactos daquele limeters lá que a gente tava falando.

**Marcelo Lucio Onofre Nogueira:** limites ou ou aquela aquele outro prefixo é porque eu não tô

**Gustavo De Paschoa Nolasco De Castro:** Aquele outro prefixo Sim.

**Marcelo Lucio Onofre Nogueira:** enxergando motivo nenhum pra gente que criar um outro prefixo, tá? É porque o prefixo o prefixo que já tem de output já é para ter uma diferenciação de tratamento tanto em motores quanto quanto nas plataformas. Então a a vocês já teriam essa visão. O problema é que foi construindo, tem políticas que tá usando esse padrão, tem políticas que não. E aí criar mais um outro prefixo, aí amanhã muda um time inteiro vai criar mais outro prefixo. Aí não é necessário,

**Gustavo De Paschoa Nolasco De Castro:** Mas qual que qual que é a diferença?

**Marcelo Lucio Onofre Nogueira:** entendeu?

**Gustavo De Paschoa Nolasco De Castro:** Qual que seria a diferença pro output limiters, por exemplo?

**Marcelo Lucio Onofre Nogueira:** O o é é output, é output. Os limiteres é porque são usados em price como limitadores de decreto. Output, o perfil de risco é usado, output score type é usado, output carência é usado, output mle é usado.

  
  

### **00:16:34**

  

**Marcelo Lucio Onofre Nogueira:** e output limiter seus limitadores de crédito são autoops do mesmo jeito, sendo que são usados em todo o

**Gustavo De Paschoa Nolasco De Castro:** Então, mas mas aí conceitualmente essa adição desse desse desse limiter É

**Marcelo Lucio Onofre Nogueira:** processo

**Gustavo De Paschoa Nolasco De Castro:** para eu ter uma ideia de que aqueles limit aqueles output são usados.

**Marcelo Lucio Onofre Nogueira:** para ser uma rei. É para ser um rei, porque como o Crev não trabalha com com a rei, com lista, então a gente pegou esse padrão para que o jeon que a gente monte depois seja um rei. Da mesma forma que o workf handles, ele tem ele tem se se pegar o retorno do crio, é limiters, max termos, limiters, min termos. Então a gente trata esse limits, ele é um output também,

**Gustavo De Paschoa Nolasco De Castro:** อ

**Marcelo Lucio Onofre Nogueira:** ele é diferenciado, mas a gente pega o limits e volta isso dentro de uma lista, dentro de uma arre para quem tá consumindo viaj da mesma forma ou for rendo, sendo que é um arrei que a gente pega ali para para transformar esse e é o que as nossas APIs internas usam,

**Gustavo De Paschoa Nolasco De Castro:** Não,

  
  

### **00:17:31**

  

**Marcelo Lucio Onofre Nogueira:** entendeu?

**Gustavo De Paschoa Nolasco De Castro:** eu entendi. É que a ã para mim o output limiters e aquele output integration no final do dia eles para para mim eles têm a mesma mais a mesma função aqui. Primeiro uma de segregar. Aí eu tô falando mais como motores, tá? segregar os dados para saber se eu uso integração, se eu uso, por exemplo, hoje pra gente o output limitada assim, a pra gente é só um um campo, alguma uma adição ali dentro daquele prefixo que a gente utiliza para saber, opa, esses esses dados aqui são utilizados em pr toda alteração que a gente tem ali, a gente vai levantar a mão, falar: "Marcelo, eh, Lu, Karina, esses outputs aqui vão ter uma alteração porque a gente tá fazendo uma alteração na política.

**Marcelo Lucio Onofre Nogueira:** Esse é o ponto, não é só pr tem os outros outputs que não são limitas que são us perfil de risco que é carência não são limiter, mas são usados por não,

**Gustavo De Paschoa Nolasco De Castro:** Mas deveriam per limiters

**Marcelo Lucio Onofre Nogueira:** não são limitadores de crédito,

  
  

### **00:18:31**

  

**Gustavo De Paschoa Nolasco De Castro:** também.

**Marcelo Lucio Onofre Nogueira:** eles são variáveis que a gente quer obter para fazer uma classificação, para achar uma taxa de juros, para para consultar ele de vetor do modelo, para adicionar na na na simulação, que é o tipo de score, perfil de risco é para achar uma taxa de juros. Então não tem relação com limitadores. Limitadores são limitadores de crédito, são percentuais máximos e valores máximos e mínimos. Esses são limites. Agora, output pra gente, ó, uma coisa é pr outra coisa decision e cxpil são as duas plataformas que obtado. Esses outputs já são tratados de forma diferente, que são justamente variáveis que a gente entende que são variáveis que vão ser usadas durante o processo. Então, na minha na minha visão, não precisa, mas se tá travando muito, cara, vamos colocar, mas amanhã vai existir outras variáveis que vocês vão querer colocar também.

**Gustavo De Paschoa Nolasco De Castro:** Não é que a o ponto é que amanhã, honestamente, amanhã a gente quer desligar tudo que é output para consumo de dados, porque a gente vai ter as bases do crio.

**Marcelo Lucio Onofre Nogueira:** Mas o problema tá sendo,

  
  

### **00:19:34**

  

**Gustavo De Paschoa Nolasco De Castro:** Eu

**Marcelo Lucio Onofre Nogueira:** Luiza, porque existem políticas que não foram mapeadas dessa forma, colocaram outputos com consumo de dados.

**Gustavo De Paschoa Nolasco De Castro:** concordo.

**Marcelo Lucio Onofre Nogueira:** Aí tá errado a política tá errada.

**Gustavo De Paschoa Nolasco De Castro:** Eu eu

**Marcelo Lucio Onofre Nogueira:** É,

**Gustavo De Paschoa Nolasco De Castro:** concordo.

**Marcelo Lucio Onofre Nogueira:** é preciso higienizar a política do que criar um outro prefixo, entendeu?

**Gustavo De Paschoa Nolasco De Castro:** Eu eu eu concordo. Eu não tô falando que você tá errado. Eu concordo. Só que hoje eu não consigo fazer isso. Como que eu vou? Eu tenho que falar com 10 times para saber. Eu não tenho tempo, cara. Entendeu?

**Marcelo Lucio Onofre Nogueira:** E aí meu ponto e aí meu ponto é de toda forma se você adicionar um ki agora, um prefixo agora numa política nova que tá começando do zero, que já pode começar certinho, você só vai, você vai ter que voltar em algumas políticas para voltar e adicionar o Q também, não vai?

  
  

### **00:20:11**

  

**Gustavo De Paschoa Nolasco De Castro:** Vou ter que fazer isso futuramente,

**Marcelo Lucio Onofre Nogueira:** Então pronto,

**Gustavo De Paschoa Nolasco De Castro:** sim.

**Marcelo Lucio Onofre Nogueira:** vamos esperar isso aí que você higienize, botec, só não bota outro prefixo, esse é o ponto, entendeu?

**Gustavo De Paschoa Nolasco De Castro:** É,

**Marcelo Lucio Onofre Nogueira:** Eh,

**Gustavo De Paschoa Nolasco De Castro:** eu tinha

**Marcelo Lucio Onofre Nogueira:** eu não queria começar essa política nova, zerada,

**Gustavo De Paschoa Nolasco De Castro:** ideia,

**Marcelo Lucio Onofre Nogueira:** começar com um padrão que não precisa, não tem necessidade.

**Gustavo De Paschoa Nolasco De Castro:** não. Não. Então, beleza, vamos com os outputs. Mas, mas eu concordo, tá, cara? Se a gente premissa a gente deveria, o output ele deveria ser utilizado somente para um fim. Hoje não é o que tá acontecendo, né? E aí a gente, o Integration ele serve para integration, o que que seja, ele ele serve pra gente da mesma forma que o limiters ele também, opa, é alguma coisa mais arriscada, mas tem esse ponto, né?

  
  

### **00:20:56**

  

**Gustavo De Paschoa Nolasco De Castro:** Ponto é que a gente tem que parar, olhar tudo aqui que a gente não consegue parar hoje. A gente começa a fazer uma uma começa a deixar isso um pouco mais complexo, né? Mas de fato tem esses dois pontos,

**Marcelo Lucio Onofre Nogueira:** Tem hoje hoje tem uma mistura,

**Gustavo De Paschoa Nolasco De Castro:** né?

**Marcelo Lucio Onofre Nogueira:** tem tem dados que são consumidos durante a esteira que não sãoos.

**Gustavo De Paschoa Nolasco De Castro:** Exatamente isso aí.

**Marcelo Lucio Onofre Nogueira:** A política, os times vão lá e buscam do da da análise,

**Gustavo De Paschoa Nolasco De Castro:** Exatamente.

**Marcelo Lucio Onofre Nogueira:** daí estaria errado, entendeu? Mas enfim, é eu acho que é que refever as políticas e não tentar fazer um outro padrão em cima do padrão, entendeu?

**Gustavo De Paschoa Nolasco De Castro:** Verdade. Verdade. Isso que você falou é importante, porque agora esses outros que a gente não vai passar como output, eles não vão ser, desculpa, aqueles tirando esses quatro, exceto esses quatro, né, que a gente vai colocar como output, independente do nome.

  
  

### **00:21:39**

  

**Gustavo De Paschoa Nolasco De Castro:** Outras informações para colocar dentro do front, eles não vão estar com a discriminação de output, né? Mas vão ser dados das API, mesma

**Marcelo Lucio Onofre Nogueira:** Isso aí não ser aí pode ser consultado na política para popular o o por exemplo ou

**Gustavo De Paschoa Nolasco De Castro:** forma.

**Marcelo Lucio Onofre Nogueira:** LAAP, algo do tipo que vai ser usado,

**Gustavo De Paschoa Nolasco De Castro:** É,

**Marcelo Lucio Onofre Nogueira:** enfim.

**Gustavo De Paschoa Nolasco De Castro:** mas mas aí por essa linha eu acho que é melhor pra gente colocar esses campos também como output.

**Marcelo Lucio Onofre Nogueira:** Sim, sim. Esse sumarizado, sim. Aí até se vocês quiserem colocar esses 80,

**Gustavo De Paschoa Nolasco De Castro:** Até o puro. Até os puros. É porque se se em algum momento esses campos puros,

**Marcelo Lucio Onofre Nogueira:** né?

**Gustavo De Paschoa Nolasco De Castro:** tô falando que são puros, tá? Porque a gente vai fazer a gente perder, vamos supor que todo mundo aqui neressa sala saia da Acreditas e vem outras pessoas, a gente não vai saber que são, falar: "Opa, não é o output,

  
  

### **00:22:19**

  

**Marcelo Lucio Onofre Nogueira:** É,

**Gustavo De Paschoa Nolasco De Castro:** não tenho

**Marcelo Lucio Onofre Nogueira:** faz até mais sentido,

**Gustavo De Paschoa Nolasco De Castro:** tanta,

**Marcelo Lucio Onofre Nogueira:** porque aí o Zonato precisa inclusive para colocar em esses todo esses detalhamento que depois vai aparecer lá na formalização, certo?

**Gustavo De Paschoa Nolasco De Castro:** porque senão a gente pode alterar depois esses campos, eh, e aí a gente perder um pouco dessa rastreabilidade e a gente ter uma, vamos supor, e passar por fronte que não tem débitos, mas na verdade Porque é um campo que a gente não tem tanta visibilidade porque tá com output e alterou.

**Marcelo Lucio Onofre Nogueira:** e alterou, né? Ah, faz sentido.

**Gustavo De Paschoa Nolasco De Castro:** Exatamente.

**Marcelo Lucio Onofre Nogueira:** Vai ser

**Gustavo De Paschoa Nolasco De Castro:** Aí só dando um resumo aqui,

**Marcelo Lucio Onofre Nogueira:** feito.

**Gustavo De Paschoa Nolasco De Castro:** Leonato. Então, além daqueles quatro, a gente vai passar todos os todos os campos, os 80x campos para você com out também, tá? uma questão de governança.

  
  

### **00:23:02**

  

**Filipe Zonatto Gusson:** Além daqueles quatro, não.

**Gustavo De Paschoa Nolasco De Castro:** Sim, eu eu tenho toda a lista, eu te

**Marcelo Lucio Onofre Nogueira:** É,

**Gustavo De Paschoa Nolasco De Castro:** mando.

**Marcelo Lucio Onofre Nogueira:** é aquele XML Zonato que eu te mandei que tem tod todas aquelas ocorrências. O o ponto é que é só definir a nomenclatura para ficar fácil para você obter essa informação.

**Gustavo De Paschoa Nolasco De Castro:** É, e também tem esse ponto zonato que a gente tava falando, porque se amanhã se a gente não coloca como output, o output pra gente é um uma chave, entenda como uma chave, a gente tem que tomar um uma cuidado em dobro para esses campos. Se a gente não coloca como isso como output e vem de alguma forma pegada política, a gente não tem essa visibilidade, se a gente altera isso de alguma forma, a gente pode perder perder o rastreio em algum momento e pode quebrar a experiência do fronte. Так.

**Filipe Zonatto Gusson:** Beleza.

**Rodrigo Silva De Carvalho:** Eh, não vai dar tempo falar, mas precisamos alinhar como é que vai ser ali sobre a esteira atual, né, elegibilidade. Acho que esse assunto acabou ficando na sequência.

  
  

### **00:24:09**

  

**Rodrigo Silva De Carvalho:** Aí entendo que as essas duas políticas são as críticas até para destravar o desenvolvimento, por isso que a gente tem desprendido tanto esforço nelas. Mas esse tema da esteira atual é é bem importante

**Tatiana Nogueira:** Ah, tá. Eh, eu sei que deu tempo, mas só para fechar esse,

**Rodrigo Silva De Carvalho:** também.

**Tatiana Nogueira:** então, rapidinho, tá? Eh, então o Nolasco já tá fazendo aqui a inclusão das consultas específicas aí, Nolasco,

**Rodrigo Silva De Carvalho:** h

**Tatiana Nogueira:** só preciso entender quando que você consegue entregar política redondinha aqui pra gente, tá? Incluindo esses pontos aí. Depois você me responde no. Eh, aí a esse parte, essa parte do ajuste para disponibilizar o valor, o valor dos débitos separados. Daí, Marcelo, você conseguir ajudar, de repente a gente puxa o Aurélio amanhã rapidinho, só para fechar certinho ali já junto com o Zonato, né, que provavelmente vai ficar com essa frente de aonde que tem que ficar certinho, user e tal. Daí se tiver necessidade de puxar o Renan aqui, a gente puxa também. E aí esse nerce também a gente puxar para aparecer lá no banquinho zanato. Daí a gente também nesse mesmo papo pode ser organizar certinho para isso.

  
  

### **00:25:19**

  

**Tatiana Nogueira:** Aí só fiquei com essa a dúvida do ajuste em cont de ajuste em orquestração. Daí Renan ou Ronaldo, se puderem me direcionar melhor ali o que que precisa ser feito para eu também eh entender se a gente faz Inersce ou se a gente põe para alguém do time de orquestração fazer.

**Renan Santos:** Eu tinha confundido.

**Filipe Zonatto Gusson:** Isso daí, só te interromper, deixa eu pular na tua frente,

**Renan Santos:** Pode

**Filipe Zonatto Gusson:** Rena, rapidão.

**Tatiana Nogueira:** Desculpa,

**Filipe Zonatto Gusson:** Isso aí com o que a Valéria tá fazendo, Tati, já tá resolvido. Não tem, não tem o que faz,

**Renan Santos:** falar.

**Tatiana Nogueira:** tá ótimo.

**Filipe Zonatto Gusson:** não, não tem o que fazer porque ela já tá Eu já pedi para ela fazer uma lógica lá de se só

**Tatiana Nogueira:** Então,

**Filipe Zonatto Gusson:** tem GR Zone por conta dos débitos veiculares,

**Tatiana Nogueira:** tá bom.

**Filipe Zonatto Gusson:** ele ele ignora o GR zone e aprova, né?

**Tatiana Nogueira:** Tá. Então, no PR vai pegar qualquer coisa,

**Filipe Zonatto Gusson:** Então,

**Tatiana Nogueira:** tá bom?

**Filipe Zonatto Gusson:** é isso.

**Renan Santos:** É, eu ia comentar isso que eu tinha confundido ali porque eu achei que ia ser uma política nova, pelo que tava descrito ali, né?

  
  

### **00:26:09**

  

**Renan Santos:** Mas como vai ser na política de contrato, não muda nadaor mesmo.

**Tatiana Nogueira:** Vai, é uma perninha dela. Tá bom, fechado. Então, acho que conseguimos fechar esse assunto. É mais eh a gente endereçar aqui em todos os lados no lasco da data redondinha pra gente. O us lá zonato, que até surgiu na nossa dele, Zonato Marcelo, de ah, e se o débito for maior e tal, então não vamos preocupar com esse case por agora. Mas aí depois acho que a gente precisa pensar ali em minimamente por uma regra. Se der pra gente já cadastrar uma regra noco, na política ali, a gente a gente coloca. Mas acho que não precisamos nos preocupar agora para essa primeira entrega, que daí provavelmente não vai ser mais dia 6, mas espero que seja o mais breve possível, dia 7, dia ou dia 9, não passar muito ali, tá? 9 é feriado, né? Mas enfim, a gente vai chegar nessa nova data. E aí, então, Rodrigo, além disso, tem esse tema do da elegibilidade,

**Rodrigo Silva De Carvalho:** da este atual. Sim, é que a gente puxa um uma parte aqui.

**Tatiana Nogueira:** mas aí a gente já não fez.

  
  

### **00:27:13**

  

**Rodrigo Silva De Carvalho:** Não, isso não.

**Tatiana Nogueira:** Hum.

**Rodrigo Silva De Carvalho:** Esse foi aquela nossa sugestão da política atual bater lá no RDA, saber que regist

**Tatiana Nogueira:** Ah, que daí foi o que eu mandei aqui no chat. Verdade. Aí, Nolasco, acho que foi eu que você me perguntou. Não entendi direito. Eh, eu vou, quem precisar aí, desculpa, vai lá, mas no vou passar bem rápido aqui só para tentar te explicar melhor e Rodrigo, fica à vontade aí para me corrigir, me complementar, tá? O que que a gente tava, fiz o rabisco aqui, tá? Hoje existe já uma política de pré-aprovado para top, que é aquele tabelão. Eh, a gente tá criando essa nova política com drivers, né, já ligada aos drivers, eh, na estrutura de RDA para saber que ele tem um pré-aprovado. É, e aí quando quando a gente vai, essas duas tabelas deveriam consumido RDA para lá ser a fonte de verdade de eu saber se ele tem CCB mãe ou não, porque é isso que vai eh jogar a jornada do cliente ou pro widget do appu essa nova jornada dessa nova arquitetura. E aí, pelo que eu entendi, assim, paraa nova política tá tranquilo, já tá conectado certinho, mas a antiga não está conectada no RDA.

  
  

### **00:28:23**

  

**Tatiana Nogueira:** Então, se não fizer essa construção, a gente pode impactar ali a campanha de leita, que vão ter que continuar seguindo na esteira atual, porque eles não têm CCB mãe

**Rodrigo Silva De Carvalho:** É, e aí só um complemento,

**Tatiana Nogueira:** ainda.

**Rodrigo Silva De Carvalho:** não só para arranc mãe, né? que é para a a o lead de top e a a fonte única ser a partir da base de

**Tatiana Nogueira:** Isso. Isso.

**Rodrigo Silva De Carvalho:** pré-análise e aí evitar aquele trabalho manual que existe hoje.

**Tatiana Nogueira:** Porque a gente vai continuar convivendo com os dois. Isso, a gente vai continuar convivendo com os dois, tá? Na OlasC. Então, vão ter clientes que tcb mãe, vão fazer o topup, aí vai ser na estrutura nova. E tem clientes que tem o pré-aprovado ali, vão querer um topup, mas eles não têm CCB mãe e eles vão poder continuar fazendo o topup, porém na estrutura atual. Yeah.

**Gustavo De Paschoa Nolasco De Castro:** Beleza. Dúvida aqui. Eh, quando vocês dizem de driver de top, é utilizar aqueles drivers novos que a gente tá construindo para consultar essa informação no topo de funil e aí a gente direciona, beleza?

  
  

### **00:29:23**

  

**Gustavo De Paschoa Nolasco De Castro:** Eh, e aí quando você fala assim, tem que construir os dados do RDA, na verdade é exclusivamente desse driver, né, que o RDA é a fonte que vai mandar e esse daqui é a informação do Sagem Maker lá, que a gente roda por trás e etc. É esse processo.

**Rodrigo Silva De Carvalho:** as campanhas. Вот.

**Gustavo De Paschoa Nolasco De Castro:** Fechou? Eh, aí outra dúvida, no momento da da PQ, a gente já vai saber se esse cara ele tem uma CCB mãe. Eu lembro que eu tinha ficado com essa dúvida ali numa numa das conversas. na PQ a gente já vai receber essa informação. Dentro do driver a gente já vai ter essa

**Tatiana Nogueira:** Eu acho que vai tá na Rais, né? Quer dizer,

**Gustavo De Paschoa Nolasco De Castro:** informação.

**Tatiana Nogueira:** não sou eu que tenho que responder isso, mas eu acho que na PQ não vai saber ainda, né?

**Marcelo Lucio Onofre Nogueira:** É, eu acho interess se souber pelo menos o CPF, eh, já conseguiria já conseguiria entender se ele tá dentro de do CD ou não.

  
  

### **00:30:20**

  

**Gustavo De Paschoa Nolasco De Castro:** É, então porque assim tem tinha um ponto que a gente tinha falado até com o Ivan. Ivan acho que era Ivan. Ah, isso que eu tava falando com o Ivan de tipo se eu receber essa informação, independente do local que seja, que esse cara já já tá com a configuração do CCB mãe, tá para mim ótimo, porque eu posso usar a política para direcionar ele, fluxo novo, fluxo antigo, um pouco como a gente fez ali com aqueles outputs de esteira nova. se a gente consegue fazer aí. Lembro que numa outra conversa eh surgiu, posso entend ter entendido errado também, mas eu tinha entendido que talvez no momento que esse cara, que o lead de top passar pela PQ ali no topo de funil, eu talvez não tenha esta informação se ele está com a configuração de de arranjo CCB mãe. Se eu não tiver nessa etapa, eu não vou conseguir direcionar no momento da PQ. eu teria que fazer alguma coisa durante a vida do lead quando ele tá um pouco mais para frente, né?

  
  

### **00:31:21**

  

**Gustavo De Paschoa Nolasco De Castro:** Este aí é só essa a única dúvida que eu tenho se nessa etapa a gente já vai ter essa informação. Eu acredito que no momento da APQ por esse lead já ter passado por aqui ter um contrato ativo, eu imagino que na PQ eu já tenho essa informação, mas eu não consigo confirmar.

**Renan Santos:** O ideal é que seja PQ, tá? Não dá para deixar ele avançar muito mais antes de direcionar ali,

**Gustavo De Paschoa Nolasco De Castro:** É, eu concordo.

**Renan Santos:** porque se se avançar a partir da PQ,

**Gustavo De Paschoa Nolasco De Castro:** Concordo.

**Renan Santos:** ele já vai criar uma application lá no core,

**Marcelo Lucio Onofre Nogueira:** Mais

**Renan Santos:** já vai gerar um lead, vai gerar, enfim, não não vai, não dá,

**Gustavo De Paschoa Nolasco De Castro:** Uhum.

**Renan Santos:** tem que ser pós PQ mesmo. Eh,

**Gustavo De Paschoa Nolasco De Castro:** Não,

**Renan Santos:** e não acho,

**Gustavo De Paschoa Nolasco De Castro:** tem que ser na PQ, né?

**Renan Santos:** é isso,

**Gustavo De Paschoa Nolasco De Castro:** Na PQ.

**Renan Santos:** tem que ser é o direcionamento pós PQ,

**Gustavo De Paschoa Nolasco De Castro:** Ah,

  
  

### **00:32:02**

  

**Renan Santos:** eu digo, né?

**Gustavo De Paschoa Nolasco De Castro:** ah,

**Renan Santos:** A PQ tem que tem que sinalizar e o direcionar pós PQ,

**Gustavo De Paschoa Nolasco De Castro:** tá bom.

**Renan Santos:** que é o que a gente faz na est antiga. E, pô, a gente não faz muita diferença entre PQ e AC, não vai? surgir informação ali também, porque elas são bem sequenciais, né?

**Gustavo De Paschoa Nolasco De Castro:** É, então a minha dúvida é só essa, se nessa nesse momento da PQ,

**Renan Santos:** Oh.

**Gustavo De Paschoa Nolasco De Castro:** ao meu ver, pensando no no na vida do lead, faz sentido já ele já o lead de top já nascer com essa informação, mas eu não tenho certeza, tá?

**Marcelo Lucio Onofre Nogueira:** Ô, ô, Nolas,

**Gustavo De Paschoa Nolasco De Castro:** Por isso que é a única dor Hoje ele

**Marcelo Lucio Onofre Nogueira:** tira uma dúvida. Hoje na PQ ele tem uma lista customizada, não tem?

**Gustavo De Paschoa Nolasco De Castro:** tem uma lista customizada. Sim.

**Marcelo Lucio Onofre Nogueira:** Boa. Essa lista customizada a gente, se a gente remover hoje, vocês se identificam por conta dessa lista, né?

  
  

### **00:32:41**

  

**Gustavo De Paschoa Nolasco De Castro:** Isso.

**Marcelo Lucio Onofre Nogueira:** Se a gente remover e é justamente esse ponto que o Tega falou,

**Gustavo De Paschoa Nolasco De Castro:** Exatamente.

**Marcelo Lucio Onofre Nogueira:** essa lista customizada hoje vai tá no FDA.

**Gustavo De Paschoa Nolasco De Castro:** Essa lista customizada vai ter no RDA.

**Marcelo Lucio Onofre Nogueira:** Então aí se vocês consultarem pelo CPF da pessoa,

**Gustavo De Paschoa Nolasco De Castro:** Sim.

**Marcelo Lucio Onofre Nogueira:** vocês já vão consultar e vão ter identificação se ele tá na na CBM.

**Gustavo De Paschoa Nolasco De Castro:** Então, não, eu concordo, mas essa informação a gente já vai ter eh seja nos drivers, essa variável já tem nos drivers, por exemplo, ou

**Marcelo Lucio Onofre Nogueira:** Vai ter no vai ter no driver do do genérico especialista que a gente tá criando ali,

**Gustavo De Paschoa Nolasco De Castro:** nos

**Marcelo Lucio Onofre Nogueira:** né?

**Gustavo De Paschoa Nolasco De Castro:** Ah,

**Marcelo Lucio Onofre Nogueira:** informação

**Gustavo De Paschoa Nolasco De Castro:** beleza. Acontece só isso. Tipo, vai, se tiverem alguma dessas, algum desses drivers novos,

**Marcelo Lucio Onofre Nogueira:** del

  
  

### **00:33:19**

  

**Gustavo De Paschoa Nolasco De Castro:** fechou, dá para fazer por lá. Eu tinha entendido que essa informação ela era populada durante a esteira, mesmo lad sendo topup, mas se ele nascer já com essa informação no driver, eu consigo, tá? Minha dúvida era

**Marcelo Lucio Onofre Nogueira:** é porque eu tô entendendo que o o o caminho que a gente vai seguir com esse com essa

**Gustavo De Paschoa Nolasco De Castro:** essa.

**Marcelo Lucio Onofre Nogueira:** construção da pré-análise agora é remover essas listas de customizar remover o tabelão que tem ali e colocar esse esse esse essa consulta diretamente pelo pelo RDA, né? Então, a ideia vai ser essa aí que termine tirando essas essas listas de estáticas que tem hoje no crio,

**Gustavo De Paschoa Nolasco De Castro:** Sim.

**Marcelo Lucio Onofre Nogueira:** né?

**Renan Santos:** Boa. Aí tem uma coisa só adicional que eu tinha falado pro Ivan também já tá. Eh, a PQ ela vai segmentar, você vai dizer ali se aquele lead é top na esteeira, por exemplo. Só que para direcionar paraa nova esteira de fato, tem que ter um ajuste ali no pós também para você, para esse lead não ir pra esteira antiga.

  
  

### **00:34:15**

  

**Renan Santos:** Que que a gente faz, tá? A gente pega essa marcação da da de esteira nova ali que vem da PQ. Se é esteira nova, a gente bate numa flag e hoje a gente pega um percentual só de esteira nova. Então dois estea nova que tem de first low, 35% vai pra nova, o resto vai pra antiga ainda. Para top, eu tô entendendo que você não pode colocar para esteira antiga, então não dá para usar a mesma marcação que a gente tem por causa da flag. Vocês vão ter que ter uma marcação específica para TopAUAP para que todos os que vierem com Top façam o mesmo isso é uma alteração que tem que ser feita lá no LAN Simulation da estreia antiga ainda. Eh, porque é ele que gerencia isso,

**Marcelo Lucio Onofre Nogueira:** A flag tá lá,

**Renan Santos:** tá?

**Marcelo Lucio Onofre Nogueira:** né? A flag tá lá,

**Renan Santos:** A flag tá lá, é ele que consulta a flag.

**Marcelo Lucio Onofre Nogueira:** né?

**Renan Santos:** Vocês vão ter que consultar talvez uma flag diferente ali para topar, vocês vão deixar 100%, mas é só um ponto de de ajuste aí que vocês tem que fazer também, tá? Não é só

**Marcelo Lucio Onofre Nogueira:** Ó,

  
  

### **00:35:01**

  

**Renan Santos:** PP.

**Marcelo Lucio Onofre Nogueira:** eu creio que eu acho que o o Ivan colocou isso em board na bord tarefa. Eu acho que não tem, né?

**Renan Santos:** Ah, eu não sei. Eh, só

**Rodrigo Silva De Carvalho:** Acho que não.

**Marcelo Lucio Onofre Nogueira:** Mas precisa. É. Tá

**Renan Santos:** conversei

**Rodrigo Silva De Carvalho:** Mas aí uma dúvida, Renan, isso resolve para quem vier de diferentes canais?

**Renan Santos:** isso resolve para eh o litform,

**Marcelo Lucio Onofre Nogueira:** beleza.

**Renan Santos:** que é o comum ali, seu usuário virform e resolve pro agora eu descobri, né, que resolve para Bappi também, tá? Quando a gente faz um lead B2B via PI, eles criam um lead. O lead ele é criado de forma automática, ele é direcionado pra esteira. Eh, o que que acontece, na verdade, se o se o leader não tiver na tela, não tem problema, ele não precisa estar no momento ali. O que acontece é que a gente marca lá no core que aquele lead nova esteira. Então a gente, essa flag que a gente pega, a gente também marca no core lá que ele foi segmentado como nave esteira. Então, se esse LG entrar por outra fonte ali, outra login e tal, a gente vai consultar na tela de validação da esteira antiga e não vai deixar o link seguir.

  
  

### **00:36:01**

  

**Renan Santos:** Então, pensando em experiência web, a gente resolve paraa LFIA, resolve para B2B. B2B direciona pra web. Tem uma ponta de B2B que é via portal que eles fazem lá, que esse não dá para resolver, só que o percentual bem baixo. Eh, eh, não dá para resolver porque o cliente não não tem experiência, é tudo manual. É um consultor que é tipo um autofim, não sei se vocês conhecem como é que é autofim, lá é um consultor, uma empresa ali que cadastra o cliente, o cliente não vê a experiência nossa aqui e não faz nada. é o consultor que fica repassando isso pro cliente. Então esse esse é bem pequeno, o share que tem ali,

**Rodrigo Silva De Carvalho:** Так.

**Renan Santos:** acho que é menos de 4% ou 0 4% é bem baixo. Eh, então não seria uma preocupação. E o outro canal que a gente tem é o app, só que o app eu entendo que vocês vão resolver porque vocês fazem isso antes lá, né? O app, a pessoa, o app a gente só mostra, só deixa a pessoa iniciar a experiência eh se elas se ela for um top. A gente não mostra a opção de gerar um top se ela já não tiver numa lista eh PA, por exemplo, ali, que é a lista que define que ele pode solicitar um top.

  
  

### **00:36:57**

  

**Renan Santos:** Então ali pelo app não teria problema assim, tipo, uma marcação ineválida ter de qualquer forma, mas não tem risco de você direcionar ele para uma experiência incorreta.

**Marcelo Lucio Onofre Nogueira:** Mas precisaria, Renan,

**Renan Santos:** Estante

**Marcelo Lucio Onofre Nogueira:** no no app fazer uma atualização da quer que ele faz hoje para descartar o que tivesse receber mãe,

**Renan Santos:** cartal. Não sei,

**Marcelo Lucio Onofre Nogueira:** porque senão pode ter o risco de aparecer os dois casos de top,

**Renan Santos:** cara.

**Marcelo Lucio Onofre Nogueira:** da experiência antiga e do da

**Renan Santos:** Isso, isso é onde você oferece a experiência de top,

**Marcelo Lucio Onofre Nogueira:** nova.

**Renan Santos:** você tem que olhar as duas coisas. se ele é top. Beleza, vou mostrar. Só que eu tenho que ver se ele é, vou resumir aqui, se ele deveria ir paraa experiência nova ou paraa antiga. Se ele for paraa nova, você vai mudar o link basicamente ali, né, da experiência para onde ele vai. Se for paraa antiga, mantém o que já tem. É basicamente isso que tem que ser feito no app ali. Mas o app acontece antes, né? O lead só é criado depois. Lá é um pouquinho diferente a como doform.

  
  

### **00:37:48**

  

**Renan Santos:** Lid a pessoa punta os dados, cria o link, depois a gente identifica que ele não top. Opp é o contrário ali, né? a gente já sabe que ele não top antes porque ele tá numa experiência de top. E o último canal que seria problemático é MDO, tá? Mas o MDO é raro uso ali para criar le, tá? Eles conseguem criar top no MDO, mas é mais para resolver alguns problemas de esteira, tá? Não é um fluxo comum ficar criando lead no MDO manualmente um consultor lá e criar o lead, mas é possível, tá? Então pode acontecer de alguém no MDO e criar um lead na mão que, sei lá, tem uma estrutura de CCD mã e não deveria estar sendo criado ali. Então isso é um outro risco que eu acho que dá para mitigar com comunicação, com treinamento ali do time comercial.

**Marcelo Lucio Onofre Nogueira:** No.

**Gustavo De Paschoa Nolasco De Castro:** Eu vou só esse daqui, eu vou precisar sair para outra, mas a gente tá esperando fazer isso mesmo, tá? A solução aqui, Renan, é ter uma outra variável, não sei do nome, tá? Mas provavelmente um output, top, enfim, que seja,

  
  

### **00:38:42**

  

**Renan Santos:** M.

**Gustavo De Paschoa Nolasco De Castro:** que ela vai ser complementada a esteira nova, tá? Aí o cara que nesse cenário ele ele vai ter eh é o que eu falei para você, eu concordo com você que eu tenho que olhar de forma paralela. Então o top vai usar essa variável e o cara do first loan utilizar o esteira nova, por exemplo, tá? Mas eu o que a gente vai precisar fazer aqui, eu acho que isso já tá na query ali daquelas daquela lista de regras que o Fer passou, mas eu confirmo com ele. Mas acho que naquela lista a gente já, aquela esteira nova a gente já tira hoje todo mundo quer top, aí a gente passa a consum essa informação já tira,

**Renan Santos:** Hoje é,

**Gustavo De Paschoa Nolasco De Castro:** né? É, então acho que é

**Renan Santos:** mas Tem, mas tem um cuidado aí, né? Tipo, a gente tá segmentando. Hoje a gente vai tirar, né? Mas ainda vai ficar lead que não é titular, por exemplo.

**Gustavo De Paschoa Nolasco De Castro:** isso.

  
  

### **00:39:27**

  

**Renan Santos:** Se se for um garante, se ele tiver garantidor, a nossa experiência nova não eh não consegue resolver garantidor. Se vier um garantidor que é CCB mãe, por exemplo, que acho que não sei se vai acontecer, né, porque depende como vai ser criado esse CB mãe, eh não daria para jogar ele para experiência nova também, tá? Aí ele não pode ir paraa nova porque ele tem garantidor, não pode ir para antiga porque serve mãe. Esse vídeo não dá para criar. Tem esse cenário também,

**Gustavo De Paschoa Nolasco De Castro:** O,

**Renan Santos:** tá?

**Gustavo De Paschoa Nolasco De Castro:** a informação de garantidora a gente já tem depois do form ou

**Renan Santos:** Aí depois a gente só pega depois a confirmação de que ele não é titular,

**Gustavo De Paschoa Nolasco De Castro:** não?

**Renan Santos:** né? Se for um top, você consegue ver antes, obviamente você consegue saber se o contrato dele anterior foi gerado para um garantidor. Você já sabe que ele não poderia entrar, tá? É que a gente não consegue resolver porque não tem atendimento comercial.

**Gustavo De Paschoa Nolasco De Castro:** Tá.

**Renan Santos:** O garantidor hoje é só comercial. a gente vai criar uma experiência e tal, mas eh ao longo do Q3 a gente vai fazer isso, tá?

  
  

### **00:40:14**

  

**Renan Santos:** É o mesmo cenário para débito Q, tá? Se ele tem é que toparap interno muda um pouco, vocês vão resolver e a questão do débito vocês vão resolver também, né? Débito para topar, tá? Então ficaria só o ponto de garantidor, que é um um tipo de lead que a gente não trata ainda, tá?

**Gustavo De Paschoa Nolasco De Castro:** É, eu não sei como que a gente

**Renan Santos:** O restante é o restante agora com a entrega do dia 6 a gente passa a comportar todos os outros que era eh não isentos de vistoria, renda e residência. Então esses seriam problemáticos também. E agora não vão ser porque a gente vai passar tendências deles também de criar só garantidor como pendência, mas não sei, cara, qual que é a incidência de top com garantidor,

**Gustavo De Paschoa Nolasco De Castro:** Tá,

**Renan Santos:** então eh,

**Gustavo De Paschoa Nolasco De Castro:** não sei também tem que olhar de cabeça.

**Renan Santos:** talvez, talvez seja baixo assim,

**Gustavo De Paschoa Nolasco De Castro:** Não tem esse indicador,

**Renan Santos:** mas acho que é o único que poderia ser problemático,

**Gustavo De Paschoa Nolasco De Castro:** mas é bom você levantar aqui.

**Renan Santos:** né?

  
  

### **00:40:54**

  

**Gustavo De Paschoa Nolasco De Castro:** Importante saber que provavelmente a gente perca esse

**Marcelo Lucio Onofre Nogueira:** Mas a gente também tá filtrando, tá? Topar filtrando nova estilha.

**Gustavo De Paschoa Nolasco De Castro:** vídeo

**Marcelo Lucio Onofre Nogueira:** A gente tá filtrando que precisa ter se mãe e não ter garfidor.

**Gustavo De Paschoa Nolasco De Castro:** isso lá no na no Ah,

**Marcelo Lucio Onofre Nogueira:** Estruturação nova,

**Gustavo De Paschoa Nolasco De Castro:** não tá.

**Marcelo Lucio Onofre Nogueira:** né?

**Gustavo De Paschoa Nolasco De Castro:** A gente vai ter que Mas aí a gente vai ter que colocar no motor

**Renan Santos:** Mas assim,

**Gustavo De Paschoa Nolasco De Castro:** também.

**Renan Santos:** se ele tem ser mãe e ele é garantidor, ele pode criar uma estéria antiga. Eu entendi que a o fato de ter receber mãe é uma limitação para estira antiga também.

**Marcelo Lucio Onofre Nogueira:** É, eu acho que aí não pode nem ter aparecer nada para ele,

**Renan Santos:** Isso aí.

**Marcelo Lucio Onofre Nogueira:** né?

**Renan Santos:** Exato. Ele não vai conseguir pedir o topo. Tipo, esse é o ponto.

**Marcelo Lucio Onofre Nogueira:** Ah.

**Renan Santos:** Esse esse tem que ser bloqueado

  
  

### **00:41:31**

  

**Gustavo De Paschoa Nolasco De Castro:** Hoje esse caso,

**Renan Santos:** mesmo.

**Gustavo De Paschoa Nolasco De Castro:** hoje a gente já perde esse elad. É

**Renan Santos:** Hoje eu acho que atende,

**Gustavo De Paschoa Nolasco De Castro:** isso.

**Renan Santos:** cara. Não sei. Acho que o que não tem CCD mãe, se tem garantidor ou tem garantidor, ele pode pedir um top pap. Não sei se tem limitação para isso, tá?

**Gustavo De Paschoa Nolasco De Castro:** Ah, então a gente quando ser antiga,

**Renan Santos:** Mas é que a esteira antiga,

**Gustavo De Paschoa Nolasco De Castro:** ser antiga atende, né?

**Renan Santos:** eu tô entendendo que ela não atende CCB mãe. Esse é o ponto.

**Gustavo De Paschoa Nolasco De Castro:** Ah, verdade, verdade.

**Renan Santos:** Foi gerado mãe.

**Gustavo De Paschoa Nolasco De Castro:** A gente tá criando um terceiro,

**Renan Santos:** Então ele é tipo,

**Gustavo De Paschoa Nolasco De Castro:** uma terceira vertente aí. Tá bom,

**Renan Santos:** ele fica bloqueado nas duas por motivos diferentes.

**Gustavo De Paschoa Nolasco De Castro:** tá bom.

  
  

### **00:42:00**

  

**Renan Santos:** Mas é temporário, tá? a gente vai ter experiência para garantidor em algum momento,

**Gustavo De Paschoa Nolasco De Castro:** Eu

**Renan Santos:** seja eh auto serviço ou seja comercial atendendo como é feito na est antiga. Então é

**Gustavo De Paschoa Nolasco De Castro:** posso ver com te se eles têm esse indicador aqui,

**Renan Santos:** maisorável.

**Gustavo De Paschoa Nolasco De Castro:** só para, né, todo mundo tá mais

**Renan Santos:** Mas é,

**Gustavo De Paschoa Nolasco De Castro:** confortável.

**Renan Santos:** eu falo que é baixo, cara, porque CBA é novo, imagino que não tem ninguém contrato,

**Gustavo De Paschoa Nolasco De Castro:** Hum.

**Renan Santos:** não tem muito contrato com mãe ainda. Então vai ser, vai ter que gerar um contrato receber mãe com garantidor agora e essa pessoa queria top,

**Gustavo De Paschoa Nolasco De Castro:** Verdade.

**Renan Santos:** sabe? Então pode ser que demore um pouco para cair nesse cenário, né?

**Gustavo De Paschoa Nolasco De Castro:** Beleza. Show. Tem que ir para outro lado. Valeu, gente.

**Renan Santos:** Valeu.

**Rodrigo Silva De Carvalho:** Beleza, valeu.

**Renan Santos:** Aqui fechando também ou mais dúvida?

**Rodrigo Silva De Carvalho:** Fechou. Fechou. Valeu. Falou.

**Renan Santos:** Beleza,

**Rodrigo Silva De Carvalho:** Так.

  
  

### **A transcrição foi encerrada após 00:42:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr