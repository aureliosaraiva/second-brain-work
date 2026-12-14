# **ð Observações**  

 set. 8, 2026

## **Renato / Aurelio**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com)

Anexos [Renato / Aurelio](https://calendar.google.com/calendar/event?eid=MDhkZDBlZnZucGJjYTFyaDY4c2hrdGUwOTYgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?usp=drive_web&tab=t.ocfabqqgdm54) 

  
  

### **Resumo**

Análise de estratégia para produtos Home e Auto com alinhamento de políticas de crédito e reestruturação contratual.  
  
**Estratégia de Crédito Home**  
Simplificação da análise do funil é necessária, focando no formulário de leads para alinhar a representação de ativos. Evitar diagramas complexos auxilia no entendimento do fluxo inicial.  
  
**Desempenho Crédito Auto**  
Performance da nova arquitetura está abaixo das expectativas, demandando adaptações nas políticas de crédito para viabilizar a operação. Integração de inteligência artificial é uma frente para melhorar a adesão.  
  
**Reestruturação de Contratos**  
Centralização da regra da Cédula de Crédito Bancário mãe no sistema Lans foi definida para facilitar o desacoplamento e a evolução dos produtos.

  
  

### **Decisões**

## **Alinhada**

  - **Análise inicial de home focada no formulário de lead** A estruturação da análise do fluxo de crédito de home deve começar pelo mapeamento do formulário de lead.
  - **Manutenção do formulário de lead atual para home** O fluxo de home manterá o formulário de lead atual para evitar impactos negativos na conversão durante a transição de esteiras.
  - **Centralização temporária da regra de CCB mãe em LOS** A regra de negócio da CCB mãe foi alocada em LOS para simplificar a evolução e evitar o acoplamento excessivo com o BSP Contracts.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Mapear Lead Form: Mapear o fluxo inicial do lead form de home para entender a coleta de dados e a bifurcação para a nova esteira.
  - \[Renato Filippelli\] Consultar especialistas: Entrar em contato com Kauan Taqueda, Thaís Duarte e Gustavo para obter informações técnicas sobre o workflow de home.
  - \[Renato Filippelli\] Verificar aquisição: Investigar a integração com o serviço de aquisição de leads no backend de home.
  - \[Aurelio Saraiva\] Revisar modernização: Revisar as estratégias de modernização e os gargalos de crédito que impedem a migração para a nova esteira.
  - \[Aurelio Saraiva\] Investigar top up: Questionar o time responsável sobre o motivo do não funcionamento da esteira top up.
  - \[Aurelio Saraiva\] Alinhar com liderança: Agendar uma reunião com Rebeca, líder da comunidade de home, para acelerar a estruturação do projeto.

  
  

### **Detalhes**

  - **Estratégia de Crédito para o Produto Home**: Renato Filippelli solicitou orientação de Aurelio Saraiva sobre como estruturar a análise e o fluxo de crédito para o produto Home ([00:04:56](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.u6798kphe7hx)). Aurelio Saraiva recomendou não tentar mapear o processo completo de imediato devido à complexidade, sugerindo focar inicialmente no "Lead Form" para entender os campos coletados, o momento de execução de PQs (Perguntas de Qualificação), a interação com a operação e como gerar ofertas ([00:07:17](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.rahbra4kspj9)). Aurelio enfatizou a necessidade de definir como o ativo (imóvel) será representado dentro do serviço, dado que as versões V0 e V1 apresentam estruturas divergentes que precisam de alinhamento ([00:08:27](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.tqvwmhrycvp)).
  - **Investigação do Fluxo de Home e Colaboradores**: Renato Filippelli questionou sobre o uso de "Acquisition" no produto Home, com Aurelio Saraiva esclarecendo que, embora o serviço utilize o "Lead Form" de frontend, não há certeza sobre o uso do "Acquisition" na camada inferior, recomendando a verificação no serviço ([00:09:44](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.l0kj6pne13ti)). Aurelio desaconselhou o uso dos desenhos BPMN existentes por serem excessivamente complexos, sugerindo, em vez disso, o contato com os desenvolvedores de frontend Kauan Taqueda e Thaís Duarte para entender o fluxo inicial do funil ([00:10:44](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.wz03syc3xh74)). Aurelio indicou que, embora Ronaldo seja a pessoa com maior conhecimento técnico sobre o workflow, este está de férias até o dia 14, sendo Gustavo uma alternativa para contato ([00:12:50](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.rg8c6igj6xe5)).
  - **Desempenho da Nova Esteira de Crédito Auto**: Renato Filippelli relatou dificuldades na performance da nova esteira "Auto", o que impede o aumento do transbordo de leads ([00:14:08](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.1j75oh70kyd8)). A meta de conversão, desde a entrada no lead até o desembolso, está em torno de 5% a 6%, valor que a nova arquitetura ainda não atinge de forma consistente ([00:15:08](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.fq0oxl2a0a0)). Aurelio Saraiva questionou a autonomia dos consultores na nova esteira e a migração do "Top-up", com Renato esclarecendo que os consultores já atuam, mas enfrentam limitações, e a entrega do IQ está prevista para a semana corrente, reforçando a necessidade de melhorias operacionais para migrar 100% da operação ([00:16:13](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.q40xdj66zgk8)).
  - **Integração de IA e Políticas de Crédito em Auto**: Renato Filippelli mencionou o uso de Inteligência Artificial para interagir com usuários como uma das frentes para melhorar a adesão à nova arquitetura ([00:18:18](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.ogm7h8mwd8we)). Aurelio Saraiva expressou preocupação sobre por que o crédito na nova esteira exige customizações adicionais, já que deveria ser equivalente ao "Auto" atual. Renato explicou que a derivação para consultores requer adaptações nas políticas de crédito que hoje não são atendidas, demandando o envolvimento das equipes de motores e risco. Aurelio comprometeu-se a priorizar o entendimento dessa questão durante os checkpoints de modernização da semana ([00:19:27](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.ub24lwz84786)).
  - **Reestruturação da CCB e Contratos**: Renato Filippelli discutiu a reestruturação da "CCB mãe" (Cédula de Crédito Bancário) realizada com Edu Costa e a equipe de "Lans" e "Contracts". O sistema atual, descrito como um "Frankenstein" que integra BSP, Contracts e Collections, não atende adequadamente ao produto Home. Foi alinhado com Gabi, diretora de produtos, centralizar a regra da CCB mãe no "Lans" para facilitar a evolução e o desacoplamento, apesar de não ser o local ideal segundo a estrutura atual de LOS ([00:20:37](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.yprrbffw5n53)). Aurelio Saraiva planeja questionar a equipe sobre a falta de evolução do "Top-up", que deveria ter sido migrado no segundo trimestre, e reforçou que buscará alinhar os próximos passos com Rebeca, líder da comunidade de Home, na semana seguinte ([00:21:40](https://docs.google.com/document/d/1Tv45kRS5rk-c8O7IwB9vyp8nLszFNpG0_isB6lEVYHI/edit?ouid=108913238464406425154#heading=h.ff6fyhutm7xh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fFYS0C8cnYu68YxpeZ9IDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 8, 2026

## **Renato / Aurelio - Transcrição**

### **00:04:56**

  

**Aurelio Saraiva:** E aí, Renato?

**Renato Filippelli:** Beleza.

**Aurelio Saraiva:** Tá bom. Beleza.

**Renato Filippelli:** Tá onde?

**Aurelio Saraiva:** Ah, já tô em Valência já.

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** É de volta,

**Renato Filippelli:** Tá.

**Aurelio Saraiva:** Rotin.

**Renato Filippelli:** Aparentemente você fica com mais saúde aí.

**Aurelio Saraiva:** Hã?

**Renato Filippelli:** Fica com mais saúde. Aparentemente você fica com mais saúde quando você tá em Valência.

**Aurelio Saraiva:** Ah, você acha? É, é. tal. Tô sendo menos. É assim, tô morrendo menos.

**Renato Filippelli:** É boa.

**Aurelio Saraiva:** Ai, ai. Mas ah, mas é porque essa semana é uma semana que vai ter no Brasil novo já.

**Renato Filippelli:** Quase um nômade.

**Aurelio Saraiva:** É o nômade, é o nômade de digital. É, é isso que significa, né?

**Renato Filippelli:** É mais ou menos isso. Boa,

**Aurelio Saraiva:** E aí, manda lá.

**Renato Filippelli:** cara. Eh, tava conversando com Maçã e com Ronaldo, ah, das estratégias de meta de creditas ali, né, nos oas que a gente tem, se vale a pena já começar a puxar algum os temas, principalmente de home, pra gente entender o que que precisa ser feito para para as plataformas,

  
  

### **00:06:05**

  

**Renato Filippelli:** na verdade é assim, entender os dados, né? O que que a gente consegue,

**Aurelio Saraiva:** Mhm.

**Renato Filippelli:** que que a gente vai precisar eh customizar low application, por exemplo, ou ass, alguma coisa assim, para encaixar o fluxo de home aqui dentro.

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** E pelo que eu entendo, tá bem explorado. Na verdade não tem ninguém puxando, pelo que eu entendi, assim, nem de produto.

**Aurelio Saraiva:** Não tem ningém não tem ninguém.

**Renato Filippelli:** E eu queria tomar essa frente aí, mas eu sinceramente eu tenho eh aí a minha conversa com você é mais algumas sugestões que você poderia me dar para comoçar a estruturar essa análise, sabe? Eh, isso faz sentido na sua visão.

**Aurelio Saraiva:** E eu acho que assim mapear todo o processo, tá? vai ser bastante complexo, né? Então não vale a pena você se aprofundar nesse item aí de de cara, tá? Mas eu acho que a gente existem algumas coisas que são macros, a gente já sabe como resolver, tá? Coleta de documento, biometria, né? E assim por diante, né? É para eh para vários cenários aqui, tá?

  
  

### **00:07:17**

  

**Aurelio Saraiva:** E só que acho que talvez um ponto que gere mais a fundo, independente do fluxo, é lead form, tá? Mesma estratégia que a gente fez com com Autocit. Então eu acho que por onde começar, eu começaria olhando o lead form, tá? Cara, como que o lead form? Qual que é a aplicação? Quais são os campos que a gente coleta, em que momento que a gente roda a PQ? Em que momento que vai paraa operação, né? Eh, em que momento que eu gero uma uma oferta, assim, até uma uma etapa básica ali, assim, sabe? Como é que eu como que a gente conseguiria eh bforcar para uma nova esteira? Independente de como ela como ela vai ser. Eu acho que a gente precisa entender isso aí, tá? E quais são os dados que eu tenho disponível no começo da esteira, né? Eh, e se eles são o suficiente para criar paron, para estruturar mal um aplication corretamente, talvez para gerar um price, né, ou talvez gerar um asset ali de homeing, né, e a gente conseguir ter esse mapeamento aí, tá?

  
  

### **00:08:27**

  

**Aurelio Saraiva:** E aí só aqui já tem bastante complexidade envolvida, tá? Porque é um cenário completamente caótico, né, de pouca gente deve saber como funciona esse fluxo aí. hoje, tá? Aí a gente tem um outro outro problema aí, tá? Eh, que a gente problema não é uma necessidade que a gente vai precisar resolver asset, né? Tem home lá, V0 tem home, V1 não tem home. Então talvez a gente tenha que pensar como é que como que a gente quer representar asset, né, home, um imóvel dentro de dentro de do serviço, né? Então eh eu começaria por esse ponto aí, tá? Independente de como vai funcionar a esteira, de como vai ser o orquestrador, independente de quanto é tela, fluxo, se vai ter operação ou não, trabalho manual, política. Cara, eu acho que a gente precisa eh desbravar esse começo aí, que esse começo a gente tá cego, né?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Sei se que você acha

**Renato Filippelli:** Não, acho que faz sentido. Acho que o que a gente fez em autoact, né, de derivar ali do lead form e a gente criou a toda a estrutura com base em um ponto, né, em uma bifurcação.

  
  

### **00:09:44**

  

**Renato Filippelli:** Acho que acho que a estratégia do de home vai se manter o de for atual, né, até porque criar um novo putz eh eh

**Aurelio Saraiva:** uma discussão, sabe?

**Renato Filippelli:** comunicação.

**Aurelio Saraiva:** No é no final deveria deveria unificar tanto home quanto alto, né? De uma forma ali, né? Simplificar.

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Só que essa é uma eh é um pouco mais complexo porque afeta afeta a conversão, né?

**Renato Filippelli:** M.

**Aurelio Saraiva:** Afeta a conversão de cara. Agora, quando todo mundo tiver utilizando a a esteira nova, aí sim, né? Eu consigo mudar alguma coisa no ali, né? E isso não vai impactar de certa forma. Eh, eu consigo ver o impacto na na originação rápida, né? O problema é fazer uma mudança do leador, né? E ao mesmo tempo fazer a bifurcação de esteiras.

**Renato Filippelli:** Uhum. Boa. Eh, você sabe dizer se usa exition home?

**Aurelio Saraiva:** Eh, cara, não tenho 100% certeza. Eu. Nossa, caramba, apareceu uma tela para minha minha cara aqui.

  
  

### **00:10:44**

  

**Aurelio Saraiva:** É, ô Cláudio, abrindo o artefato.

**Renato Filippelli:** Ah, com certeza.

**Aurelio Saraiva:** Eh, é assim, se você não dá atenção, eu vou abrir a tela para você aqui. Eh, cara, eu eu arriscaria dizer que não deve tá utilizando, tá? Eh, eu acho que usa o leit formal de front end, mas eu tenho dúvida se usa o acquisition por baixo, tá? Mas assim, eh, dá para dá para ver isso relativamente tranquilo lá no serviço,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** tá? Mas eu não tenho certeza não, tá?

**Renato Filippelli:** Boa. Você conhece alguma documentação no Confluence ou um desenho de arquitetura, diagrama de sequência do de home que eu poderia me basear já de início ou também não?

**Aurelio Saraiva:** também não. Assim, existem uns desenhos, tá? Eu posso até achar e te mandar, mas são uns fluxo cabeludo gigante de de homens, ou seja, é o BPMN, né?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Só que eu acho que vai te confundir mais do que te ajudar, tá?

**Renato Filippelli:** Nem nessa camada inicial você acha que ajudaria Nie.

**Aurelio Saraiva:** Da camada inicial, tá?

  
  

### **00:11:52**

  

**Aurelio Saraiva:** Eh, eu trocaria uma ideia, cara, com Kauê. Acho que é Cauê, né? lá de CJ. E a, deixa eu ver aqui, como é que é o nome da menina que trabalhava lá também? A Thaí, isso, a Thaís Duarte, cara. São os dois frontend que tava ali. Como esse como esse fluxo que envolve muito frontend no começo do funil, tá? Eh, cara, muito provavelmente eles devem eh eles devem ter um pouco mais de flamelidade que muita gente aí.

**Renato Filippelli:** Tá, tal. Você sabe o o nome certinho para eu anotar aqui? Ah, taís,

**Aurelio Saraiva:** O de sujet é o Kauan,

**Renato Filippelli:** eu achei.

**Aurelio Saraiva:** desculpa. Kauan Taqueda é do ali de ele tá tudo agora,

**Renato Filippelli:** Ah, tá. Ah, boa. Show.

**Aurelio Saraiva:** tá? Eh, e aí assim, tipo, cara, a pessoa que hoje tecnicamente talvez que mais conhece da do workflow de de home

**Renato Filippelli:** Угуm.

  
  

### **00:12:50**

  

**Aurelio Saraiva:** é o Ronaldo, mas o Ronaldo saiu de férias, né? Só que talvez o Ronaldo não seja a pessoa que vai te ajudar no entender qual que é a aplicação, a bifurcação, tudo mais, né? Tá? Então eu acho que, cara, o desafio meu aí é achar as pessoas certas, tá?

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Deixa eu ver aqui o home PR, deixa eu ver que que tá sentindo, tá? É a pessoa que a pessoa que mais manda perre aqui é a Thaí no lá no home exit per, né? Deixa eu ver quem mais tá aqui. Caramba, praticamente só tem ela trabalhando.

**Renato Filippelli:** É, o time tá bem chuto ali. Nem sei se tem. É verdade. Pelo menos você falou que tem ela, né? Mas eu eu achei que não tinha ninguém.

**Aurelio Saraiva:** Ah, é, tem aqui, ó. Eu vou mandar para aquiar. Ah, tá. Nossa, até tá de férias, volta dia 14 só.

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** Ah, ó, tenta falar com uma dessas três pessoas, tá?

  
  

### **00:14:08**

  

**Aurelio Saraiva:** O Gustavo também pode falar também, tá? Ele é só indanil,

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** tá?

**Renato Filippelli:** Beleza.

**Aurelio Saraiva:** É, eu acho que E aí, tá? Tá. Eu acho que tem que começar por esse por esse ponto que eu comentei, tá? Cara, como é que a gente começa a iniciar o processo? Independente de como é que ele vai seguir,

**Renato Filippelli:** Uhum. Fechou.

**Aurelio Saraiva:** tá? E autoet queria comentar também, né?

**Renato Filippelli:** É, auto a gente tá com uma dificuldade, não sei se é dificuldade ou não, mas a esteira não tá performando como se pensava, por isso a gente não aumenta o transbordo paraa nova esteira, mas aí a gente fica nesse ponto, né, de eh de não atingir a meta porque não tá performando bem. Estamos tentando fazer o máximo de coisas. coisas para tentar fazer que na nova esteira o contrato saia assinado ali,

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** mas não vejo evolução nisso, sabe?

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** T

  
  

### **00:15:08**

  

**Aurelio Saraiva:** É, eu eu perdi o ritmo nas últimas duas semanas por causa do de das viagens aí, né, do offside. Eh, consegue me atualizar o que que o que que el tá performando aí exatamente o que tá impedindo a gente?

**Renato Filippelli:** a gente precisa na nova esteira performar pelo menos quase eh, o que acontece na esteira antiga, né? Não,

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** não sei o número exato, acho que é 6% do dos leads, 5%. Ou seja, quando cai na nova esteira até o desembolso, a porcentagem de de propostas desembolsadas e mais ou menos esses 5%. Eu não sei ao certo se eu tô falando um número errado, tá? Mas essa é a meta inicial pra gente conseguir aumentar o filtro que a gente faz no lead para derivar paraa nova esteira. Por que disso? Porque a gente também tem que se preocupar com volume de originação, né? Não é só de fato mudar a galera paraa nova arquitetura,

**Aurelio Saraiva:** Mas a gente botou um consultor para resolver o problema do cliente ainda,

**Renato Filippelli:** mas tem tem consultores já atuando,

**Aurelio Saraiva:** mas ele consegue editar os os dados da pessoa, fazer tudo o processo sozinho.

  
  

### **00:16:13**

  

**Renato Filippelli:** cara. Ainda não. Ele tá conseguindo fazer algumas coisas, se eu não me engano, eh, o F do da garantia que dá uns problemas lá na frente, mas enfim, não são todas, tá?

**Aurelio Saraiva:** Tá,

**Renato Filippelli:** De fato,

**Aurelio Saraiva:** porque talvez is seja o a limitação,

**Renato Filippelli:** não.

**Aurelio Saraiva:** né? Porque o consultor lá e tinha autonomia para fazer bastante coisa, né?

**Renato Filippelli:** Sim, mas o ponto é que hoje a gente não tá com com o fluxo de consultor ideal, né? A gente tá a gente fez um puxadinho ali em operações assistidas.

**Aurelio Saraiva:** Mas e a já tá conseguindo atender para cablu, exceto garantidor. O IQ a gente já tá atendendo.

**Renato Filippelli:** Exato.

**Aurelio Saraiva:** Eh, eh, débito,

**Renato Filippelli:** IQ tá para ser entregue essa semana.

**Aurelio Saraiva:** tá? Top,

**Renato Filippelli:** Kena que o top não rodou nenhum lead

**Aurelio Saraiva:** top. A gente não migrou 100% nova este ainda.

**Renato Filippelli:** ainda.

**Aurelio Saraiva:** Então o top tem que rodar também 100% também, né?

  
  

### **00:17:14**

  

**Renato Filippelli:** É, é.

**Aurelio Saraiva:** Tá.

**Renato Filippelli:** Aí, mas são essa é mais, eu não sei se tá tendo, estão comentando, né, nas agendas que você participa, mas é mais ou menos por conta desses desses desses critérios que a gente não tá aumentando a adesão paraa nova arquitetura. Mas acho que você trouxe pontos que de fato, cara, tem que fazer virar os os user cases, né, na nova arquitetura. Quanto, mas o Renan tá puxando isso com a Tati, tá? Eles estão desbravando esses corner cases pra gente conseguir aumentar eh de fato a atuação na nova esteira.

**Aurelio Saraiva:** Sim. É, cara, o f\*\*\* é que o pessoal deveria ter sido mais agressivo desde o começo, né? Tipo, no começo a gente tinha muito mais margem para queimar queimar lige, né? Sabe para aumentar esse percentual e queimar que queimar lado, né? Só que agora tá chegando perto do final do ano e assim, cara, a galera não vai querer queimar tanto lead, né? Ou ou a conversão tá muito próxima ou a gente não aumenta, né?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Só que antes a gente não precisava desse desse ponto,

  
  

### **00:18:18**

  

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** né?

**Renato Filippelli:** E tem um, eu não tô acompanhando, tá? com o Marcelinho, a parte de de A, né, o pessoal tentando ajudar de alguma forma nas comunicações e até IA interagindo com o usuário ali, não sei o como você tá sabendo disso também. É um dos do curvas que eles estão eh que a gente tá focando para talvez aumentar a a adesão paraa nova arquitetura, sabe?

**Aurelio Saraiva:** Tá? É, eu tô acompanhando ali as mensagens lá no canal de Aut e a e a modernização, né? eh sobre os testes e o transbordo que estão fazendo lá, né? Mas eh também tô um pouco desatualizado, né? Tem que pegar o que rolou nas últimas duas semanas também.

**Renato Filippelli:** Cara,

**Aurelio Saraiva:** Tava fiquei bem off.

**Renato Filippelli:** eu eu não sei o quão você consegue entrar no O Massa tá participando bastante, tá, das agendas, principalmente com crédito, que é onde a gente enxerga que a gente precisa o quanto antes se alinhar ali para conseguir essas entregas, porque depende de política. Eles têm um, um, pelo que eu entendi, um time reduzido, não conseguem atender a gente de ponta a ponta, né?

  
  

### **00:19:27**

  

**Renato Filippelli:** Então, a gente tá priorizando algumas eh

**Aurelio Saraiva:** Mas o que que crédito tem a ver com isso? Teoricamente o crédito ali é o mesmo de de alto ex atual, né?

**Renato Filippelli:** esse é o ponto. Eh, pra gente conseguir derivar para um consultor, a gente precisa ter algumas customizações que as políticas de hoje não atendem. Então, precisa de atuação do pessoal de motores para e risco para conseguir entregar isso na nova arquitetura, sabe?

**Aurelio Saraiva:** Tá, entendi. Vou trocar uma ideia com sobre isso, então.

**Renato Filippelli:** E seria uma boa que você tenha uma visão e e consegue direcionar para os próximos passos. É, de fato, se você conseguir entrar um pouco nesse nesse fluxo aí, nesse nesse modelo, acho que vai trazer um ganho pra gente de sair de sair do outro lado, sabe?

**Aurelio Saraiva:** Tá bom. É, eu acho que, cara, eu vou dar eu vou dar uma aprofundada nesse nessa questão da Aí tem alguns checkpoint essa semana sobre modernização. Eu vou vou dar uma priorizada nessas frentes aí para ver o que que eu consigo ajudar aí.

**Renato Filippelli:** Boa. Fechou. A gente tem um também tá rolando ali com o Edu Costa e o pessoal de Lans e

  
  

### **00:20:37**

  

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** Contracts. Cara, foi criado ali a CCB mãe, né? Então a gente tá reestruturando um pouco da CCM porque ela foi feita um puxadinho em contracts que hoje não atende nem home, né? Aí ficou um Frankstein com três sistemas envolvidos precisando fazer o syc.

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** na prática que a gente tá, a gente alou, alinhou com a Gabi, né, diretora de produtos, para dar um passo atrás, pelo menos eh deixar em Lance essa regra de CCB mãe. Não é o ideal estar em LOS, né, linha de crédito, mas tando no lugar único, a gente entende que facilita a evolução e talvez a do desacoplamento dessa informação para outra aplicação. Por quê? Hoje tá muito amarrado BSP Contracts e eu não lembro qual outra, acho que collections. Então, BSP Contrax tá com a regra de negócio de CCB mãe entender se vai pro novo fluxo ou não e não deveria. A gente tá também trabalhando não reestruturar isso, tá?

**Aurelio Saraiva:** Tá,

**Renato Filippelli:** Só te dando um autom.

**Aurelio Saraiva:** mas esse é que tá impedindo talvez o é esse que tá bloqueando o top e tem alguma coisa bloqueando.

  
  

### **00:21:40**

  

**Aurelio Saraiva:** Você ver,

**Renato Filippelli:** Não, não tá bloqueando o top não.

**Aurelio Saraiva:** tá? Éando com top ainda. O topup deveria est funcionando. O galer não fez esteira funcionando.

**Renato Filippelli:** Eh, acho que no quarter passado já deveria ter algum lead. Eles não conseguiram, não. Não sei o motivo, tá?

**Aurelio Saraiva:** Tá,

**Renato Filippelli:** Não sei porque eles não ligaram,

**Aurelio Saraiva:** eu vou eu vou questionar o pessoal,

**Renato Filippelli:** mas a Tati acabou puxando isso também, né?

**Aurelio Saraiva:** tá bom?

**Renato Filippelli:** acabou que para Tati.

**Aurelio Saraiva:** Porque é porque esse deveria ter sido mais simples, deveria ter sido migrado 100% eh cara em Q2 ainda.

**Renato Filippelli:** É, sim. Fechou.

**Aurelio Saraiva:** Fechou? Então eu vou perguntar aqui e já já te aviso. Então

**Renato Filippelli:** Beleza, eu vou puxar esses temas, as sugestões que você trouxe e vou atrás do de home e pelo menos ter o fluxo ali, como você sugeriu.

**Aurelio Saraiva:** fechou. E aí cara, na próxima vai buscando esse ponto aí, tá? nas próxima, na próxima semana eu devo ver com a Rebeca, que é a líder de comunidade de home, tá? Pra gente começar a acelerar esse ponto. Ela, ela quer muito acelerar isso aí e talvez a gente deve puxar mais agendas aí para realmente começar a envolver BP, PM e tudo mais, né? Mas e independente desse cenário, cara, se você puder já ir olhando essa parte do lut, cara, isso já vai dar um bom norte pra gente, tá?

**Renato Filippelli:** fechou.

**Aurelio Saraiva:** Fechou? Valeu,

**Renato Filippelli:** Eu vou compartilhando com você.

**Aurelio Saraiva:** Renato.

  
  

### **A transcrição foi encerrada após 00:23:17**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr