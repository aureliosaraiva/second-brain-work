# ð Anotações  

 22 de jul. de 2025

## Reestruturações - Tech

Convidados [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com) [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Cezar Gabriel Heinen Zaleski](mailto:cezar.zaleski@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [~~Manoel Jose De Freitas Neto~~](mailto:manoel.neto@creditas.com)

Anexos [Reestruturações - Tech](https://www.google.com/calendar/event?eid=M3J1dTlyMTZjbzQwZWo2dmVuYTgwZHB0cmYgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.tuuiyjla8me4) [Gravação](https://drive.google.com/file/d/1osQU_1Xwe6sCmpdnnf1jBomaaUTNMvXC/view?usp=drive_web) 

  

### Resumo

Ana Lucia, Renato Zannon, Marcelo Lucio Onofre Nogueira, Pedro Correia, Cezar Gabriel Heinen Zaleski, Andrew Edberg e Aurelio Saraiva discutiram a centralização de regras na "decision engine", as diferenças entre reestruturação de empréstimos e "long account restructuring", e o papel dos limitadores de crédito. Foi enfatizada a necessidade de flexibilidade da arquitetura para novas regras e a volatilidade das regras de negociação, que mudam semanalmente para benefícios. Ana Lucia propôs que o time de "financial risk", juntamente com César e Andrew, apresente o funcionamento da "decision engine" para alinhar o entendimento e discutir as diferenças entre "long restructor" e "reestruturação de empréstimo", o papel da "Collections Platform" e a visão do "backoffice".

### Detalhes

  - **Entendimento do Cenário Atual e Futuro (To-Be)** Ana Lucia iniciou a reunião destacando a necessidade de entender as diferenças entre reestruturação de empréstimos e "long account restructuring" e o papel da "Collections Platform" no novo desenho. Eles propuseram usar um exemplo existente e o desenho "to-be" para esclarecer dúvidas e encaixar os conceitos ([00:01:29](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.s20olnn9q4b7)). Renato Zannon questionou como os limitadores se encaixariam na divisão de papéis entre a decisão e o pricing ([00:03:03](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.kqupafp16osj)).
  - **Função dos Limitadores de Crédito** Ana Lucia explicou que os limitadores de crédito, como LTV (Loan-to-Value) e comprometimento de renda, são definidos no motor da "decision engine" ([00:04:22](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.s0j8on3fgpco)). Marcelo Lucio Onofre Nogueira complementou, mencionando outros limitadores como taxa de juros e ticket máximo/mínimo. Pedro Correia acrescentou que o "cribo" é responsável por essa validação ([00:05:51](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.ah8d2fvzx1fo)).
  - **Relação entre "Decision Engine" e "Pricing"** Ana Lucia detalhou que a "decision engine" define os limitadores, mas é o "pricing" que os utiliza para gerar a simulação do empréstimo ([00:04:22](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.s0j8on3fgpco)). Marcelo Lucio Onofre Nogueira reforçou que, mesmo aprovado na política, o cliente pode não ter uma simulação que se enquadre nos limitadores ([00:07:01](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.rdxn6wmjk622)).
  - **Reestruturação de Empréstimos e Políticas de Risco** Ana Lucia enfatizou a necessidade de rodar políticas de risco na "decision engine" para reestruturações de empréstimos, da mesma forma que ocorre na originação ([00:08:02](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.ir9k9m3ay9eq)). Ela levantou a questão se um segundo bloco de regras, atualmente em um "quadrinho azul", deveria estar na "decision engine" ou ser análogo ao que o "pricing" faz no contexto de pós-originação ([00:09:25](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.xx3vjkwhpiqf)).
  - **Tipos de Reestruturação e Análise de Crédito** Cezar Gabriel Heinen Zaleski sugeriu separar as reestruturações: as que exigem uma nova análise de crédito robusta (como extensão de prazo, verificando saúde financeira) e as mais simples (como flexibilização de parcela ou alteração de vencimento), que não demandariam todo o motor de regras ([00:09:25](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.xx3vjkwhpiqf)). Ana Lucia reforçou que a "Decision Engine" é um motor para rodar políticas, não um motor exclusivo de crédito ou risco ([00:10:49](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.c4vl0en3dmmu)).
  - **Reaproveitamento de Soluções e Dados** Ana Lucia destacou que o uso da mesma solução na originação e pós-originação, por meio da "decision engine", traria reaproveitamento de soluções e dados, como o acesso à base de risco da Boa Vista na Creditas. Ela questionou se o segundo bloco de regras se encaixaria na "decision engine" ou se seria necessário algo diferente ([00:12:54](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.226ney9m4zlu)).
  - **Flexibilidade da Arquitetura e Evolução de Regras** Ana Lucia ressaltou a importância de ter flexibilidade para plugar novas regras na "decision engine" conforme a necessidade de evolução. Ela notou que a facilidade de alterar regras com ferramentas pode levar a uma maior frequência de mudanças, o que foi observado com as alterações de preço ([00:15:33](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.ytcvk1kzkscw)).
  - **Volatilidade das Regras de Negociação** Andrew Edberg explicou que, para benefícios, as regras de negociação mudam semanalmente devido à eficiência de recuperação da Tribe, diferentemente de auto e home, que possuem restrições mais duras ([00:18:34](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.ojeehap010i1)). Ele deu o exemplo de renegociação avançada, onde as regras de entrada (30% ou 50%) dependem do status da retomada e incluem todas as parcelas vencidas e a vencer ([00:21:40](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.chzxq8dizods)).
  - **Múltiplas Políticas e Contextos de Negociação** Andrew Edberg apresentou exemplos de regras detalhadas para renegociações, incluindo um score customizado de "collection score" que influencia a entrada mínima ([00:23:02](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.eb1kgqt8yzex)). Pedro Correia e Andrew Edberg confirmaram que o "output" dessas regras seria o percentual de entrada ([00:24:27](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.2vq0zgvg4ne)). Andrew Edberg também mencionou tabelas de benefícios com faixas de desconto por consultor e supervisor, e alçadas de aprovação ([00:25:38](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.elg5zc9x54n5)).
  - **Regras Sazonais e Cenários Excepcionais** Andrew Edberg destacou que as políticas de desconto podem variar drasticamente em momentos sazonais, como feirões ou Black Friday, onde os descontos podem ser muito maiores, exigindo aprovações específicas ([00:26:59](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.6j9jbm1jx6ch)) ([00:33:17](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.ymlpuumf833r)). Renato Zannon observou que essa variabilidade reforça a ideia de um serviço separado para aplicar essas regras, permitindo flexibilidade e bypass quando necessário ([00:29:36](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.3hth2e4gnwk8)).
  - **Centralização de Regras na "Decision Engine"** Aurelio Saraiva defendeu que todas as regras, incluindo tabelas de desconto, deveriam estar centralizadas em uma política na "decision engine". Ele sugeriu a possibilidade de usar um segundo fornecedor para "collections" para evitar um único ponto de falha ([00:31:10](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.egqsf1v4q3tz)). Ele também mencionou a expansão de ideias que surgirão se a política for flexível, como consultar birôs externos para decisões ([00:32:10](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.vm9yzyyi5ve3)).
  - **Impacto da "Decision Engine" nos Canais Omnichannel** Cezar Gabriel Heinen Zaleski questionou se as configurações de regras deveriam ser específicas de "collections" ou se seriam aplicáveis a todos os canais (omnichannel) ([00:37:19](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.pj6gpntr9poh)). Aurelio Saraiva sugeriu que, se o canal for um fator importante para o desconto, ele deveria ser um parâmetro para a execução da política, não uma decisão separada no BFF ([00:38:20](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.lwhqiuyn84bo)).
  - **Sinergia com o Cri e Gerenciamento de Versões** Marcelo Lucio Onofre Nogueira afirmou que o "cribo" (crio) como um motor de regras e decisões faz sentido para a facilidade de mudanças e rastreamento de versões ([00:36:07](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.uwzxf4rxv00u)). Ele reforçou que regras complexas e específicas de canais (como ferirões) se encaixam bem na "decision engine" ([00:37:19](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.pj6gpntr9poh)).
  - **Desconexão do Recupera e Necessidade de um Serviço Próprio** Andrew Edberg expressou o desejo de tirar os portais conectados ao "Recupera" e plugá-los em um serviço próprio para melhor gerenciamento de políticas e flexibilidade, especialmente considerando a agressividade do Serasa ([00:39:02](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.ht3akgf9mowm)). Ele ressaltou que o "Recupera" hoje atua como um "front-end" para auto e home, necessitando de batidas em serviços internos para cálculos e negociações ([00:43:01](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.fb3qz6v7m7ia)).
  - **Limitações do Recupera** Ana Lucia esclareceu que o "Recupera" é uma ferramenta de cobrança, atendendo apenas a clientes inadimplentes, o que geraria um "gap" para clientes adimplentes em reestruturações ([00:47:05](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.gq0fbln5cswl)). Ela destacou que o "Recupera" permite o cadastro de regras, mas não as compartilha de forma "omnichannel" ([00:41:47](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.3gdlsc7hx0a)).
  - **Próximos Passos e Dúvidas** Ana Lucia propôs que o time de "financial risk", juntamente com César e Andrew, apresente o funcionamento da "decision engine" (crio) para alinhar o entendimento. Ela também sugeriu discutir amanhã as diferenças entre "long restructor" e "reestruturação de empréstimo", o papel da "Collections Platform" e a visão do "backoffice" ([00:50:23](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.o8z03m9e40pr)) ([00:54:08](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.5fz2ddi6apr9)).
  - **Revisão de Terminologias e Responsabilidades** Aurelio Saraiva comentou que "Long restructor" deveria ser descontinuado e suas funcionalidades incorporadas ao "LoAn" ([00:52:06](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.btchxie1xbns)). Ele explicou que a "reestruturação de empréstimo" foi separada do "LoAn" para evitar que este se tornasse um monolito e para gerenciar a complexidade crescente das manipulações de contrato em um componente à parte. Renato Zannon complementou que a reestruturação de empréstimos lida com múltiplos "Loans" e um conceito separado abstrairia melhor ([00:53:07](https://docs.google.com/document/d/1tqW0xwaKAkjxmi-SeuWK1rG4fbKkU2TbBaMVtfShEJg/edit?ouid=108913238464406425154#heading=h.yrjtgxc187nb)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qsnTdUTtiFvOeL3M-oBdDxIOOAIIigIgABgFCA)

# ð Transcrição  

 22 de jul. de 2025

## Reestruturações - Tech - Transcrição

### 00:00:00

   
**Ana Lucia:** tem um output esperado. Obrigada quem tá gravando. Ela tem um output esperado que é uma decisão de fato. E essa decisão ela tem três saídas possíveis. Dentro dessa política, eu posso ter usado uma combinação de dados que quando eu retorno à decisão, quem tá usando o resultado dessa decisão precisa de algum dado mais detalhado do que rodou dentro dessa política, que são os output datas da da das políticas. E aí a gente puxa, então sei lá, ah, por algum motivo eu preciso saber com qual score pá aconteceu uma análise da, né, que aprovou esse cliente. Tá bom, o resultado da política foi aprovado, mas eu quero saber um dado que rodou dentro da política. Eu puxo o output data ali, por exemplo, do score, mas ali e é toma decisão, sim ou não, basicamente, sabe? É bem duro, sim ou não, pá, diante de várias regras. Agora, a partir desse sim ou não, quais são as condições do empréstimo que eu vou oferecer? Não tá na desse Joini, tá em pricing. Embora se chame pring, eu falo que o nome tá errado, tio. Era alguma coisa, tinha que ser alguma coisa simulação, porque o output do motor de pricing não é preço. O output do motor de pricing é a simulação.  
   
 

### 00:01:29

   
**Ana Lucia:** Pricing é uma das coisas que compõe a simulação, né? Então, eh, pring, de acordo com o risco analisado do cliente, vai entender qual que vai ser a taxa de juros, quanto que vai cobrar de seguro e etc. ele vai cuspir a simulação. Quando a gente olha para aquele exemplo que a gente tava vendo ontem, eh, e a gente começa a falar, tem um conjunto de regras que vai habilitar aquela operação, mas tem um outro conjunto de regras que a eu coloquei ali até como azul, eu vou compartilhar aqui com vocês pra gente falar em cima de aula que eu de fato ainda fiquei um pouco na dúvida eh se isso encaixa na decisão indine ou seria alguma uma coisa no futuro similar ao que a gente tem em Pricing, mas numa esteira de pós- originação, não sei mesmo, tá? Ah, chegou, pô, Marcelo, agora que eu terminei de falar tudo, Marcelo de F risco, Marcelo,  
**Marcelo Lucio Onofre Nogueira:** Não, pode continuar.  
**Ana Lucia:** falei  
**Marcelo Lucio Onofre Nogueira:** Chegas,  
**Ana Lucia:** tudo, Marcelo.  
**Marcelo Lucio Onofre Nogueira:** chegou atrasado, pego o gême  
**Ana Lucia:** Então, mas basicamente é isso. O que que eu pensei da gente fazer? a gente pegar esse exemplo, que é o único que a gente tem, a gente pegar esse desenho do TB e tentando encaixar, como é que isso aqui se daria pra gente ir sanando algumas dúvidas que eu mandei ali no canal ontem, né?  
   
 

### 00:03:03

   
**Ana Lucia:** Então, qual que é a diferença de reestruturação de empréstimo para long account, eh long restructor? Acho que foi uma das principais pontos que eu fiquei de dúvida, depois parando para pensar. Eh, Collections Platform existe, qual que vai ser o papel dele aqui nesse desenho e esse lance da decisão engin? Alguém levanta a mão. Eu não tô vendo. Pode falar, Z. Yeah.  
**Renato Zannon:** Eh, na nessa nessa essa sua divisão aí de eh papel e e comportamento da decision versus versus pricing ali, como que você encara os limitadores? Porque para  
**Ana Lucia:** Trabalho.  
**Renato Zannon:** mim e essas essas regras tem algumas coisas aí que me lembram que a gente tem de limitador em price, certo? e que hoje até onde entend foram delegados parcialmente ali para decisão Gente,  
**Ana Lucia:** Eh, é bom que Marcelo entre. Obrigada, Marcelo. Deixa eu te dar um abraço. Marcelo vai me ajudar se eu falar qualquer groselia aqui, né, Marcelo? É, nós. Eh, mas eu entendo que limitador de crédito, caso alguém aqui não sabe o que que é, mas basicamente quando você tem uma garantia, né, dá um exemplo, o seu carro tem um limitador de crédito que é o LTV, certo? Tô falando de alguma maneira.  
   
 

### 00:04:22

   
**Ana Lucia:** O LTV é uma das coisas que a gente tem ali de desses parâmetros. E aí, então, seu carro vale 60.000, a gente trabalha num valor de LTV menor  
**Renato Zannon:** Ora  
**Ana Lucia:** do que esses 60.000. A gente não libera os 60.000, por melhor que seja o seu perfil de risco. Normalmente vai até 80, 90%, não lembro por quê. Porque se você não pagar alguma coisa, acontecer, a gente ainda tem as custas da retomada. Então a gente não fica trabalhando no 100%. tem comprometimento de renda também, é o limitador de crédito, né? Na hora da gente fazer a simulação do motor de pricing, a gente considera eh a porcentagem de comprometimento de renda para entender quanto que a gente libera e o plano de parcelas, né, para caber dentro do comprometimento de renda que o cliente já tem e o quanto que a gente quer trabalhar hoje. E aí o Marcelo tá aqui, ele pode me corrigir. Eu entendo que os limitadores são definidos dentro do motor da decisione. As políticas rodam para tomar decisões em cima disso, mas quem usa esses limitadores para cuspir a simulação é pricing. Então tem uma comunicação entre a decision e pricing para trafegar esses parâmetros que são programados na decisão em din, mas que no final do dia pring usa para fazer a composição da simulação.  
   
 

### 00:05:51

   
**Marcelo Lucio Onofre Nogueira:** É isso mesmo.  
**Apresentação de Ana Lucia:** Tur  
**Marcelo Lucio Onofre Nogueira:** Hoje, hoje ainda foram criados outros limitadores, mas os principais são LTV e e comprometimento em renda, mas tem limitador de taxa de juros, ticket de máximo, ticket mínimo, tem outros limitadores aí que foram criados.  
**Renato Zannon:** Eu  
**Pedro Correia:** Eu não sei se eu vou chovendo uma molhada aqui, não, não sei se você sabe ou não, mas só um ponto, a gente não define esses limitadores dentro de tá a definir do cribo. Então o cribo faz esse essa validação. Tá bom.  
**Renato Zannon:** boa. Não, é só porque a gente tava dando uma discussão aqui ehente sobre qual que poderia ser o papel da decision nesse escopo aqui eh de restração de crédito. E aí eu eu perguntei pros limitadores porque eu vejo bastante analogia, né, dessa desse quadrinho azul, eh, do que seria esse complemento de uma aprovação, tipo, pô, beleza, você foi aprovado eh em risco, mas são esses os critérios dessa aprovação, esses critérios adicionais que eu vejo analogia com os limitadores de price.  
**Aurelio Saraiva:** É, é,  
**Renato Zannon:** A, não sei  
**Aurelio Saraiva:** é  
**Renato Zannon:** se  
**Aurelio Saraiva:** isso que  
   
 

### 00:07:01

   
**Renato Zannon:** Sì.  
**Aurelio Saraiva:** acontece, é isso que acontece no conseguin também já hoje, eh, a gente usa esse mesmo estrutura, né? A gente vai lá, rola uma política, ela devolve com output, né, com algum  
**Marcelo Lucio Onofre Nogueira:** E e  
**Aurelio Saraiva:** algumas  
**Marcelo Lucio Onofre Nogueira:** aí só  
**Aurelio Saraiva:** informações  
**Marcelo Lucio Onofre Nogueira:** um ponto  
**Aurelio Saraiva:** e é  
**Marcelo Lucio Onofre Nogueira:** aqui,  
**Aurelio Saraiva:** usado  
**Marcelo Lucio Onofre Nogueira:** tá?  
**Aurelio Saraiva:** depois.  
**Marcelo Lucio Onofre Nogueira:** Eh, ele pode ser aprovado na política, mas ele não pode, digamos, não, a gente não pode achar uma simulação para ele. Não necessariamente que ele foi aprovado na política, a gente conseguiu achar uma simulação que se enquadre nos limitadores, por exemplo. Digamos que ele passou na política com 10% só de de comprometimento em renda. E aí a a de fato a gente vai conseguir achar uma simulação. Então é uma coisa não exclui a outra.  
**Aurelio Saraiva:** Mm.  
**Ana Lucia:** Mas só explicando Marcelo e Pedro que entraram depois, que que eu tava falando pro pessoal, a gente tá discutindo muito aqui na na visão de arquitetura Tubi das reestruturações, eh, o uso da decisão indígeno, né?  
   
 

### 00:08:02

   
**Ana Lucia:** Porque no final do dia a gente tem necessidade de rodar políticas de risco no momento de fazer a reestruturação de um empréstimo. O ponto que eu tava só compartilhando com o pessoal que eu ainda fiquei com algumas indagações na minha cabeça e aí puxei você também, Marcelo e Pedro, eu acho que faz sentido vocês estarem aqui. É que é esse ponto, né, que o que a gente o Zan não tava puxando. Tem um primeiro bloco nesse exemplo que a gente tem em termos de regras, que na minha cabeça encaixa muito dentro da política, né, quando a gente faz um paralelo ali com a originação. Então são regras gerais e duras que no final me retorna basicamente um sim ou não. Eu libero essa operação de reestruturação para esse cliente ou não. Assim como na originação a gente determina um sim ou não para liberar o empréstimo pro cliente. Aí depois que eu tomo a decisão do sim ou não, bom, não é não encerrou o fluxo do cliente ali. Quando é o sim, é assim como na originação, é um sim, mas vamos analisar mais coisas. E aí lá na originação é um sim, mas eu vou definir qual vai ser a simulação de acordo com os limitadores e o perfil de risco do cliente e tal. E aqui a gente tem algo análogo.  
   
 

### 00:09:25

   
**Ana Lucia:** E aí a minha dúvida foi só se eh o que tá nesse quadrinho azul também entraria dentro de uma política ou se isso aqui seria algo análogo ao que Pricing faz, mas que não é pricing porque não é a simulação ali, mas no contexto de pós-originação, sabe? É dúvida mesmo.  
**Cezar Gabriel Heinen Zaleski:** É, eu tava pensando que você tava falando, eu acho que vale separar um pouquinho, né, meu ponto de vista, né, para pensando nos limitadores, né, para poder gerar uma nova proposta de crédito, né, que é meio que isso que eu a gente tá tentando fazer ali. Porque se você tiver, vamos falar assim, evoluindo esse contrato para  
**Aurelio Saraiva:** M.  
**Cezar Gabriel Heinen Zaleski:** uma restituração em que, por exemplo, você vai ter que validar se o cliente ainda tem condições de honrar com esse com esse novo contrato, aí talvez enxergia fazer sentido rodar uma nova política. Então, por exemplo, ah, eu quero estender o prazo desse contrato aqui, então eu quero saber se ele tem eh saúde financeira para poder honrar com esse crédito. Mas eu acho que por uma situação em que simplesmente eu quero flexibilizar uma parcela, eu quero alterar um vencimento de uma parcela, eu enxergo que eh não precisaria de toda esse motor de regras, né?  
   
 

### 00:10:49

   
**Cezar Gabriel Heinen Zaleski:** são coisas mais simples, que é, na minha visão, é coisa de pós-originação e não necessário, não eh referente a uma análise nova de crédito para esse cliente, né? Porque no final eu acho que você quer validar aqui o risco no aspecto de tipo esse cliente ele consegue honrar com essa dívida dele ou não? E aí eu vejo que são duas situações, né? é o lance da de eu tentar manter o contrato que hoje eu tenho uma situação eh saudável para ele poder pagar. E a outra é: "Ah, eu vou dar mais crédito para esse cara ou eu vou estender esse contrato". E aí sim, eventualmente eu iria para uma situação de validar política  
**Aurelio Saraiva:** Eu  
**Cezar Gabriel Heinen Zaleski:** de crédito, né?  
**Ana Lucia:** Mas é que a Decision indí, vou reforçar, acho que foi o Aurélio que falou ontem ou foi usar não, perdão, não lembro.  
**Aurelio Saraiva:** vou ter que a política,  
**Ana Lucia:** A Decisionine,  
**Aurelio Saraiva:** né?  
**Ana Lucia:** ela não é um motor de crédito, ela não é um motor de risco, ela é um motor de rodar políticos, entendeu?  
**Cezar Gabriel Heinen Zaleski:** Entendi.  
   
 

### 00:11:47

   
**Cezar Gabriel Heinen Zaleski:** Só que é porque ela ela  
**Pedro Correia:** Aí tu  
**Cezar Gabriel Heinen Zaleski:** usa,  
**Pedro Correia:** falou  
**Cezar Gabriel Heinen Zaleski:** como ela  
**Pedro Correia:** justamente  
**Cezar Gabriel Heinen Zaleski:** usa pirosa,  
**Pedro Correia:** sobre,  
**Cezar Gabriel Heinen Zaleski:** né?  
**Pedro Correia:** não é? é que você falou justamente sobre quando quando você comentou sobre risco, eh, literalmente um dos core componentes ali de de decision de quando você falou de calcular riscos para ver se realmente faz sentido ou não, a gente a gente dá esse essa possibilidade pro cliente é assim, você tá basicamente traduzindo o que a gente faz ali. M.  
**Marcelo Lucio Onofre Nogueira:** Não, não necessariamente precisa de uma simulação, mas poderia coletar todos os dados de risco que a gente já tem naquele cliente, né? Hoje, hoje o ecossistema ele tem, a gente tem uma uma aplicação que é resource data análisis, que é justamente o tudo que é de dado de risco que que foram passados pelas análises, a gente a gente tem armazenado. Então, poderia ser uma política que já valida todo o  
**Aurelio Saraiva:** M.  
**Marcelo Lucio Onofre Nogueira:** risco do cliente e aprova a aprova, não necessariamente precisa ter a simulação.  
**Ana Lucia:** É, e um ponto, gente, por exemplo, eu já fiz essas perguntas pro Víor.  
   
 

### 00:12:54

   
**Ana Lucia:** Vittor, para um cliente que tá negativado no mercado, você quer limitar alguma alguma questão aqui de reestruturação? Quero. Mas como é que você sabe que o cliente tá negativado no mercado? Precisa consultar um birô. A gente tem a base full da Boa Vista na Creditas. Todo mês eu acho que passa por atualização. Então a gente sabe, né? Minimamente olhando para Boa Vista, a gente tem a base inteira do Brasil em termos de risco analisado dentro do RDA, do Resortate Analis. Então, compartilhada a mesma solução na originação e na pós-originação em termos de motor traz um reaproveitamento também, não só de solução, mas de dado, né? E a gente rompia um pouco essa questão oscilada. A minha dúvida mais era só de fato se esse segundo bloco aí também entraria na decisão indí ou se a gente precisaria pensar em algo diferente,  
**Pedro Correia:** Só um pedido, alguém  
**Renato Zannon:** Deixa,  
**Pedro Correia:** pode  
**Renato Zannon:** deixa  
**Pedro Correia:** explicar  
**Renato Zannon:** só,  
**Pedro Correia:** um pouco?  
**Renato Zannon:** perdão, deixa só, só para pegar um, um gancho aqui com, eu fiquei com uma dúvida com a fala do César, eh, que eu acho que Putz, para mim tá tá claro o a potencial al vantagem de usar desse engine, principalmente por esse tipo de regra aqui, mas eu tô pensando se a gente aplicaria ela globalmente para qualquer tipo de reestruturação.  
   
 

### 00:14:21

   
**Renato Zannon:** Então, por exemplo, um cliente que tá  
**Aurelio Saraiva:** Tak.  
**Renato Zannon:** adimplente, ele quer fazer uma mudança, cara, paga o dia 10, queria pagar dia 15, a gente precisaria envolver a decision nesse caso também. ou tem casos que são mais operacionais, mais de regra de negócio do contexto, que talvez o ganho não seja tão grande e faria sentido a gente manter a a tomada de decisão aqui dentro eh do do contexto final.  
**Cezar Gabriel Heinen Zaleski:** Eu enxergo dessa forma,  
**Ana Lucia:** Yeah.  
**Cezar Gabriel Heinen Zaleski:** Zanon, que é tipo o componente ali, ele tem que entender, ah, isso aqui eu preciso de uma análise mais robusta ou isso aqui não, isso aqui é um update, né, um contrato, uma coisa mais simples, né? Então ele vai ter essa inteligência mínima, meu, na minha visão, que não ficaria na endinga, né? Até pensando em custo, né, para isso, né? tem um custo para alterar uma data de vencimento  
**Ana Lucia:** Eu  
**Cezar Gabriel Heinen Zaleski:** ali.  
**Ana Lucia:** concordo. Me minha visão, tá gente? Mas de novo, acho que volta pro começo da reunião. Assim, tem várias questões sobre entendimento do problema e que que a gente vai querer fazer no futuro que tá em aberto.  
   
 

### 00:15:33

   
**Ana Lucia:** Então isso é o que eu acho agora. Talvez com outras informações eu mude, tá? Só para falar para vocês que eu mudo de ideia e mudo com frequência também. Eh, mas eu acho que a gente tem que ter essa flexibilidade. O importante é é ter essa conexão. Por que que eu tô falando isso? Também conversando um pouco com o Vittor, a gente tava comentando que a gente não sabe quem nasceu primeiro, o ovo ou a galinha, né? Lá no passado, quando crédito, a gente não tinha motor e ficava nas bi, a gente ficava naquela. A gente não sabe se a gente não altera tanto as regras, porque é, entre aspas, difícil, tem que abrir, né, tem que abrir uma demanda, alguém entrar lá e etc, etc, e agora, né? A gente não sabe se a gente altera pouco as regras de crédito por causa disso. Preço também era uma coisa que dependia completamente do time de desenvolvimento para fazer alteração de preço. Eh, a gente não sabe se é pela falta de de ferramental para alterar isso com frequência e incrementar regras ou se de fato a gente não precisa. O que se mostrou no tempo é que a gente quer alterar quase todo dia esse negócio, eh, porque agora tem ferramenta paraa galera não depender de desenvolvimento para alterar, né?  
   
 

### 00:16:56

   
**Ana Lucia:** Mas então assim, talvez essa necessidade de incrementar com mais regras e evoluir, ela vai surgindo conforme a galera vai vendo que tem mais, entre aspas, facilidade de fazer isso. Então, pode ser que para algumas operações a gente não plugue, mas eu acho que tem que estar fácil. Se em algum momento for detectado que a gente quer evoluir para ter uma política, tem que ser fácil de plugar na política, entendeu? M.  
**Pedro Correia:** Eu vou mudar um pouco de assunto, mas só falando sobre esse tema ainda, eh, eu acho que assim que que a comentou bem bem claramente assim, a gente tem que validar se esse esse tipo de dado ou esse tipo de regra ele vai ser muito mutável, porque por mais que a gente precise validar esses dados internamente, o próprio Kir ele consegue fazer isso. A gente consegue validar essas regras batendo em bases internas. Eu acho que é só a gente precisa validar se se a gente vai precisar mudar muitas vezes. E também é importante delimitar bastante putz, o quanto isso é para para não ficar muito meio meio cá, meio lá assim, sabe? Putz, o que que fica em um contexto, que fica em outro? Seria legal a gente delimitar. Eh, o meu pedido também é com relação a a explicar um pouquinho esse quadro azul, até pra gente conseguir entender um pouco mais ele, porque não sei se não tem tanto contexto assim para conseguir opinar.  
   
 

### 00:18:34

   
**Ana Lucia:** Acho que aqui a pessoa que mais manja desse quadro é o anjo.  
**Andrew Edberg:** Eh, hoje, hoje não muda com tanta frequência porque hoje é uma caixinha fechada, né? Mas quando a gente fala, por exemplo, até eu vou dar exemplo de benefício, tá? Ontem a gente descobriu, né, entendeu ali com com o portfólio de benéfica. eles estão muito mais maduros em relação a auto e home, essas questões de políticas e o que que funciona pro cliente e que não funciona para outro, tá? Então, por isso que eu até colei a tabelinha do lado aqui e e muda muda com muda semanalmente praticamente que você vai oferecer para um determinado grupo, não necessariamente aquele mesmo grupo da semana passada que tava com uma oferta X, com uma possibilidade Y, ela vai permanecer na semana seguinte. Isso varia de acordo com a eficiência de recuperação da da Tribe, né? Então, quanto menos eficiente, de certa forma eh está sendo a recuperação para um determinado grupo baseado alguns critérios estabelecidos, eh mais mutável é as abordagens ali em relação ao que você vai fazer com esse público, né? Então acho que isso é um é um é um ponto que que precisa ser levado em consideração com o passar do tempo, assim.  
**Ana Lucia:** Mas eh é porque eu acho que o Pedro tá bem por fora da discussão.  
   
 

### 00:20:12

   
**Ana Lucia:** Eh quando a gente fala de reestruturação de empréstimo aqui, Pedro, num geral, a gente tá falando de alteração de um contrato ativo, sendo ele adimplente ou inadimplente. E essa frente é um pouco para rediscutir eh a visão como um todo das reestruturações. Isso inclui renegociação, que é um tipo de reestruturação, mas top e outras coisas. A discussão é um pouco isso, eh, na solução que junto com os meninos o Aurélio propôs aqui. Vou voltar no desenho. Eh, tem um momento aqui onde a gente plugaria, passaria a usar desse Joendini agora, não só na originação, mas também no portfólio para rodar algumas políticas no que tange ao escopo de portfólio.  
**Andrew Edberg:** M.  
**Ana Lucia:** E aí a discussão é um pouco isso, tá bom? Mas eh pra gente tentar usar um exemplo para para estressar esse cenário aqui, aí a gente vem para esse caso aqui do lado, que é um cenário que foi desenhado com líder de comunidade de portfólio de auto e a red de cobrança, que é dentro de reestruturação. Então tem um tipo de reestruturação que é uma renegociação. E dentro de renegociação a gente tem uma operação chamada renegociação avançada.  
   
 

### 00:21:40

   
**Ana Lucia:** É um tipo de renegociação que hoje, qual é a regra hoje mesmo, Andrew? da renegociação avançada, só pro pessoal ter uma dimensão.  
**Andrew Edberg:** Dependendo da dependendo do status da retomada, você oferece uma entrada obrigatória de 30 ou de 50%. Além de que esse valor da entrada é considerado todas as parcelas vencidas mais A vencer. Aí você soma essas parcelas, elas tiram o proporcional da entrada em relação a a esse contrato. Pode ser 30 ou pode ser 50%. Ой.  
**Ana Lucia:** Mas hoje, basicamente são regras bem chumbadas e que, por exemplo, eh, não analisa tantos pontos. E aí quando a gente vai para esse to be que o pessoal montou, a gente tem essas regras gerais. Então, por exemplo, a gente só vai permitir renegociação avançada uma vez a cada 12 meses. A gente é obrigatório que este contrato tenha pelo menos seis parcelas pagas. O contrato ele deve ter no máximo seis parcelas restantes. Não pode ter limite de atraso para solicitação. Não, isso aqui eu acho que é outra coisa, não chega a ser uma regra de política. É necessário ter no mínimo x meses de parcelas pagas desde a última renegociação.  
   
 

### 00:23:02

   
**Ana Lucia:** Então tem uma série de regrinhas que ainda não, eu não, não, pelo menos eu não considero ainda fechadas, Andre. Eu não sei se você entende que tá fechada, mas entendo que isso aqui é uma V1, essas regras elas ainda podem crescer bastante para determinar que esse tipo de renegociação vai ser liberada. Uma vez essa renegociação sendo liberada, porque a gente analisou o perfil, o risco e entendeu que para aquele perfil tá fazendo sentido, a gente tem regras eh da operação de renegociação em si. Então, se é a primeira renegociação, eu vou permitir que seja feita uma entrada de 15% sobre o valor total em atraso mais próximo a parcela ainda senda. Putz, eu dei o sim lá em cima, mas já é a segunda renegociação, a entrada é de 30%, alguma coisa assim. E aí tem outras regras. Então, o time de DS eh tá criando ou já criou um score customizado com MLI ali chamado collection score, que avalia esse risco ali na fase de cobrança. Então, se no se o collection score retorna a um, a entrada mínima aqui nessa renegociação é 10%. E e assim vai. E tem outras regras que é por tempo de atraso. Então, se o atraso tem mais de 180 dias, a entrada mínima tem que ser de 40% e por aí vai.  
   
 

### 00:24:27

   
**Pedro Correia:** Aí daí o output vai ser esse percentual de entrada. É isso. É isso.  
**Andrew Edberg:** Entendo que sim,  
**Pedro Correia:** Hum.  
**Andrew Edberg:** mas  
**Pedro Correia:** Assim.  
**Andrew Edberg:** o  
**Pedro Correia:** Ô Marcelo, ô, desculpa.  
**Ana Lucia:** Isso aqui é um  
**Andrew Edberg:** não,  
**Ana Lucia:** exemplo, tá? Aí o que  
**Andrew Edberg:** isso  
**Ana Lucia:** o Andrew trouxe, me corrige aí, Andre. A gente tem um outro exemplo aqui,  
**Andrew Edberg:** é  
**Ana Lucia:** é outra  
**Andrew Edberg:** essa, por  
**Ana Lucia:** coisa.  
**Andrew Edberg:** exemplo, é uma tabela de de benefícios. Então, tipo assim, ontem, né, a gente conversando lá com a Vivem, com a com a Isa, né, o Vitor, a gente tá puxando aqui um umas outras conversas relacionadas ao que a gente já tá fazendo hoje, né, de desenvolvimento ali. Eles estão são muito benefícios sempre foi muito mais flexível em relação a essas coisas, né, sempre se poôde fazer tudo, entre aspas assim. Então, eh, as restrições hoje que são bem duras hoje pro produto de alto e home, nós não temos essas restrições duras ali para BNEF, né? E aí é de desejo deles ali que isso permaneça. Então, se você observar aí o desconto, né, a com o passar do tempo, com o valor da entrada, ele diminui drasticamente aqui, né, aqui na tabelinha da direita.  
   
 

### 00:25:38

   
**Andrew Edberg:** Então ali você tem uma faixa por consultor e uma faixa por supervisor. Então existem também as alçadas de aprovação tanto pro produto e home exif e benefício também. É que ali não tá ilustrado, mas não necessariamente 15% tem que ser a entrada. Só pode ser 15%. Se uma negociação que tá sendo feita ali, foi identificado que esse cliente ele pode dar mais, né, ou o consultor entende que ele pode oferecer um pouco mais de desconto, isso vai para uma alçada de aprovação, que aí é um supervisor, uma liderança mais sênior que aprova. Então, a nível de consultor é permitido, por exemplo, aqui um desconto no valor principal da dívida do cliente de 15% só. Então, ele, o máximo de desconto que ele pode dar é 15%. Se numa numa negociação for permitido 25%, que é o teto, por exemplo, ali para uma faixa de zero atrasos, por exemplo, se o cliente quiser fazer alguma coisa, isso vai para uma alçada de aprovação cuja a liderança mais senor pode aprovar ou não essa solicitação do consultor e aí é um desconto a mais aplicado, né? Então aqui você tem uma tabela em que você fica ali eh com as opções, né, de uma negociação simples.  
   
 

### 00:26:59

   
**Andrew Edberg:** E na tabela da direita você tem ali para uma negociação onde você já tem uma reestruturação, né, com uma entrada fornecida com um prazo a ser cumprido ali. Então você percebe que para benéf isso já tá um pouco mais maduro. que essa tabela em específico, ela ela não tem tanta eh modificação. Então, se houver uma nova modificação, a próxima modificação dessa tabela vai ser daqui a 4 5 anos, por exemplo, e vai permanecer assim até ou mudar algum contexto que ditas ou mudar alguma coisa. Fora as tabelas agressivas em momentos de feirão que aí precisa de de uma aprovação de fundo, etc. em que você pega aí um desconto de um de um cliente que tá de 70, no máximo 85, isso sobe para 95, 94% época de feirão, né? Então são regras aprovadas ali, o cliente vai entra lá pel ou interno ou serasa e ter lá um belíssimo desconto por ele de quitção de 95%. Então essas variações elas acontecem, né? Elas são meio que sazonais assim. Yeah.  
**Pedro Correia:** Boa. Eu vou, é claro, assim, é uma resposta meio de bate pronto, tá? Então pode ser que eu mude opinião também, tá?  
   
 

### 00:28:19

   
**Pedro Correia:** Então, posso mudar de opinião tranquilamente, mas eu acho que o o intuito é bem próximo do que a gente tem ali em price, Marcelo. Se se você for ver, são entradas e a gente aplica algumas regras e a gente tem eh o output ali, só que no nosso caso a gente fala sobre plano de parcelas e até eh taxa. a a ideia em si é bem próxima do que a gente possui, só que o contexto como um todo não se encaixaria dentro de Priceon. que são outros tipos de regras que a gente tá tá tá falando aqui, regras de desconto principal e assim por diante. Ele é basicamente um tabelão, se a gente for ver aqui, eh, é bem bem próximo de um tabelão, só que não tá, ele não é cabe dentro do escopo de pricing. O que que eu acho que a gente poderia explorar é a gente poderia pegar talvez o conhecimento que a gente possui ali de pricing e aproveitar para criar talvez o serviço ou se vocês já possuem eh mantendo esse serviço. Mas dentro de pricing essas regras não vejo ficando e a gente poderia começar a expandir ou o nosso contexto ali pra gente também poder apoiar nisso, ou eh isso daí continuar dentro de fins, tá? Mais uma vez eu não acho que isso daí deveria ficar dentro de pron.  
**Renato Zannon:** Tam  
**Pedro Correia:** E daí tem só uma vírgula  
   
 

### 00:29:36

   
**Renato Zannon:** Eu  
**Pedro Correia:** aqui. Isso daí também poderia ficar dentro de de eh do crio, tá? Também existe essa possibilidade, mas eu acho que essa possibilidade a gente não deveria também eh levantar porque ela tem um pouco mais de a gente tem um vender lock um pouco mais alto ali se a gente colocar essas coisas dentro do cribo, tá?  
**Renato Zannon:** ia eu ia pegar um ponto que o comentou, eh, que é o fato de essas regras aqui valem exceto quando não valem, né, que tem caso de ferão, etc. que cara, talvez isso aqui seja um argumento a favor de um ponto da arquitetura que propôs, que é separar uma reestruturação que tá ligada à decisão engine, talvez leve em conta essas regras do LAN mais baixo nível, mais flexível, porque se a gente embeda isso de um jeito que essas regras ficam impossíveis de violar ou ou fazer um bypass, aí você tá convidando pastel e update do banco para quando eventualmente vem essas negociações e tal. Então a gente, a própria arquitetura tem que levar em conta que essas regras existem, mas elas não se aplicam em 100% dos casos. E aí acho que isso reforça a ideia de ter um serviço separado, uma camada separada que aplica elas que e tem formas de você ir direto e e atualizar quando necessário.  
   
 

### 00:31:10

   
**Aurelio Saraiva:** Eh, eu ia comentar que eh de tudo que eu escutei até agora aqui, tá? Eh, ainda tudo tudo indica que o melhor  
**Marcelo Lucio Onofre Nogueira:** Alo.  
**Aurelio Saraiva:** local seria gente colocar dentro de uma política todas essas regras aí, tá? Inclusive esses tabelões aí, vou até ler tudo lá, tá? Eh, eu tô e assim tem o tem esse esse ponto, né, o que você comentou de loquinho de fornecedor, tá? Mas eu acho que a Nalu comentou um ponto interessante com uma outra ali, que é eh eu acho que a gente não pode colocar collection, por exemplo, e originação tudo do mesmo fornecedor. Então aqui se eu eh uma possibilidade seria a gente olhar o segundo fornecedor, tá? Eh, não necessariamente a crias decisões, até para se não cair, não quebrar tudo. Eh, e a gente teveção, tá? Lado, né? Por quê? Tá, porque a gente tá falando só de recol de cálculos aqui nesse momento. Mas eu posso expandir isso aí, gente. Isso isso isso com certeza vai expandir, né? Eu posso querer consultar um Serasa no terá momento depois para tomar uma decisão aqui.  
   
 

### 00:32:10

   
**Aurelio Saraiva:** Por mais que eu tenha decisão aí em cima de sim ou não, né? E onde até consultar o Serasa, mas eu posso consultar o Serasa ali ou consultar outras pontas externas, né, para mudar os parâmetros conforme a eh conforme a fonte externa que eu que eu tô consultando, eh a partir do momento que ele colocar isso lá, vai surgir um monte de ideia, um monte de coisa que a operação vai querer fazer, tá? que isso vai ficar eh assim, vocês vão ver que vai expandir para caramba o leque de de ideias que a operação vai vai ter, né? Então assim, eh trazer isso para dentro da aplicação, eu acho que é meio ruim, sabe? Eh, eu até boa solução. O ideal é a gente manter isso uma estrutura flexível mesmo, tá? Mesmo que a gente não faça os velos em price, tá? Eu acho que assim, a política a gente roda política isolada lá, né? depois que eu tô usando os valores dela separado, né? Tem problema. Mas eu centralizei um ponto único aí, tá? Porque isso tem que acrescer bastante. E aí sim, comão, né?  
   
 

### 00:33:17

   
**Aurelio Saraiva:** Se ele coloca um ponto único ali, né? A gente cria um outro meio caminho aí também de criar um bypass, né? Eu posso dar um bypass na política por causa que, sei lá, rolou um mega feirão aí, né? E a gente precisa pular todo, né?  
**Andrew Edberg:** E e apesar de não termos um feirão ativo, mas nós temos o a Serasa ativa, né? Então hoje o cliente ele pode entrar lá no portal da Serasa diretamente e ver a dívida daquele tempo. Acreditas lá. Hoje a tabela que tá lá é a mesma tabela de operação, mas isso muda com o tempo, tá? Então, eh, inclusive a gente fez alteração agora semana passada lá, eh, voltou a a a política, a mesma política do operador que tá configurada lá no Reero, por exemplo, é a mesma política que reflete para Seria, mas isso muda também a depender do período. Ou você tem feirões muito grandes, que são os famosos feirões serasa ali panome. Geralmente são três por ano ali. Ou você tem algum, alguma coisa extra que tá rolando aí numa semana do consumidor, alguma coisa específica. E aí volta lá a configuração de uma tabela de política serasa, por exemplo.  
   
 

### 00:34:47

   
**Ana Lucia:** Só respondendo aqui o Zanon, sim, né? Coloquei aqui no chat. Zanon, a gente tem, eu não sei, Marcelo, aquele lance da tabela, como é que é? Flat table que a gente tinha criado junto com DE, que é um resumo de dados de servicem alimentando crio pra gente quando a gente fez a princípio para alto, mas eu não sei se o pessoal configurou política em cima disso faz bastante tempo já. Eh, lá atrás a gente tinha feito uma conexão entre cri e servicing através de um de uma flat table com de para que o crio, na originação acessasse dados de service esse CPF já existisse na nossa base e analisasse se o cliente tem alguma coisa já com a gente, se tá de implente, etc, para tomar decisão. Mas eu não sei se avançou no uso de política essa parte.  
**Marcelo Lucio Onofre Nogueira:** Eu acho que não.  
**Ana Lucia:** A Go. Bom.  
**Marcelo Lucio Onofre Nogueira:** Eu posso eu posso dar uma olhada, mas eu acho que não. Mas eh mas voltando ao ponto de de eu tô vendo aqui uma DMN aqui, né?Essa aqui. Eh, se a gente pensar que o crio não é só um um motor de decisão, mas também um rollers engine ali, né?  
   
 

### 00:36:07

   
**Marcelo Lucio Onofre Nogueira:** De regras também faz sentido, tá? essas regras até por facilidade de mudança também, por mais que a gente se fique mais vendo loquim, né?  
**Aurelio Saraiva:** Ja.  
**Marcelo Lucio Onofre Nogueira:** Mas eu acho que qualquer motor de decisão que a gente for pensar em trocar, eles eles têm essas características, né, de execução de regras e execução de decisão, não só só workflow, né, mas eh isso aqui é a execução do ADMN. Se amanhã muda, a gente vai ter, por exemplo, fácil de enxergar qual foi a a versão, quando mudou. Eh, e saber que, sei lá, 5 anos atrás a gente tinha um desconto e que foi mudado agora recentemente, mas a gente sabe que a tabela antiga ainda tá ainda se mantinha, né? Então, por mais que seja vendo loquinho, eu ainda acho que tem muito tem muita sinergia com com com cri, né? E até pegando o gancho da Aurélio, né? Amanhã vai ter cera, amanhã o pessoal não quer só essa tabelinha, mas o sei lá, o supervisor só pode dar 100% se for em uma em uma em uma Black Friday aí, né?  
   
 

### 00:37:19

   
**Marcelo Lucio Onofre Nogueira:** Um em um feirão. Ou só pode dar 100% se o cliente não tiver negativado. Então, pode existir essas regras aí. que aí também casa bem, já vai est no já vai est no no lugar certo ali para fazer essas alterações e ajustes.  
**Cezar Gabriel Heinen Zaleski:** Aurélio, eh, fiquei curioso quando você falou da dos motor da ficar das regras ficarem ali no motor e tudo mais, porque eu acho que a gente explorou também um ponto quando a gente estava discutindo ali, a questão dos canais, né, que ele é Omnel, né? Então você enxerga então que talvez essas configurações também seria importante ficar na decision ou é algo mais específico ali de collection, né? Porque acho que é uma discussão que a gente também teve ali. Meu ponto de vista, eu acho que isso é mais específico de de cobrança ali, só que tem um detalhe, né? Eventualmente pro canal de comunicação Y, eu vou dar um percentual a mais ou a menos, né? Então acho que não sei se essa complexidade ficar aí também acho que não sei se já estaria vazando de collections para cá.  
   
 

### 00:38:20

   
**Aurelio Saraiva:** É, eu não sei, eh, não pensei nisso aí não, tá? Mas é se o canal é importante pra gente diferenciar o desconto ou a gente deveria fornecer qual que é o canal na hora que tá executando a política ali, né?  
**Cezar Gabriel Heinen Zaleski:** Ah, você passa, né, qual o canal e eventualmente  
**Aurelio Saraiva:** Deveria  
**Cezar Gabriel Heinen Zaleski:** a  
**Aurelio Saraiva:** executar  
**Cezar Gabriel Heinen Zaleski:** política leva  
**Aurelio Saraiva:** o  
**Cezar Gabriel Heinen Zaleski:** em  
**Aurelio Saraiva:** canal,  
**Cezar Gabriel Heinen Zaleski:** consideração.  
**Aurelio Saraiva:** né? Então o canal seria importante  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Aurelio Saraiva:** para tomar uma decisão ali de não sei se é o caso, tá? Se a gente vai ter, mas se for importante a gente deveria informar.  
**Cezar Gabriel Heinen Zaleski:** Entendi.  
**Aurelio Saraiva:** Eu não colocaria isso  
**Renato Zannon:** Ah,  
**Aurelio Saraiva:** no BFF  
**Renato Zannon:** tá.  
**Aurelio Saraiva:** lá com uma decisão à parte, sabe?  
**Renato Zannon:** Talvez outro jeito de modelar aqui sera seja pensar que eu tenho múltiplas políticas possíveis e aí talvez encaixe essa questão do ferão também.  
   
 

### 00:39:02

   
**Renato Zannon:** Então, por exemplo, eu tenho cri uma nova política que é a política ferão 2025. E aí para esse e aí a gente tem que decidir exatamente qual que é o ponto que decide qual que é a política aplicável, né, que é que é o ponto sensível aqui, mas talvez seja um pouco mais flexível do que você pensar numa mega política cheia de condicionais, se o cara tá em Apple ou Android, sabe? que aí eu acho que já pode ficar no 15.  
**Andrew Edberg:** É essa  
**Aurelio Saraiva:** Ne.  
**Andrew Edberg:** essa, desculpa, não  
**Ana Lucia:** Qual?  
**Andrew Edberg:** é complementar que eh isso daí é legal, mas a gente ter que também, por exemplo, arrancar o era uma  
**Aurelio Saraiva:** Да.  
**Andrew Edberg:** coisa que eu que eu queria fazer h algum tempo, né, mas ainda não consegui ali. Mas acho que agora com com isso que o Z não falou, acho que vai ser possível a gente tirar esses portais do recupera e já plugar em um serviço nosso aqui, né? por exemplo, eh, eu acho que a Seras deveria estar plugando em algum serviço nosso aqui, não diretamente ali no Recupera, por exemplo, onde é onde essa tabela de política está cadastrada lá para ele hoje. E aí a galera tem toda uma facilidade ali de recorte, tem rotinas automatizadas que faz o envio do que vai ser cobrado e vai ser oferecido, porque a gente não trabalha com mar aberto, né, com a CERAS, por exemplo, e a gente não trabalha porque a gente não sabe se a gente vai aguentar a porrada porque o negócio é muito agressivo.  
   
 

### 00:40:27

   
**Andrew Edberg:** E e tem essas questões, né? Então, para que isso funcionasse corretamente, a gente tinha que tirar todos esses portais que estão conectados hoje lá no Recupera e trazer aqui para um serviço nosso para funcionar corretamente, porque senão a gente ia ter que ter muito desenvolvimento com o fornecedor para ele passar um monte de de de informação pra gente. A gente vai ter que trafegar aos subida e e descida de contratos já renegociados na Serasa pelo fornecedor. Então, a gente ia ter que ter, a gente ia ia ter que desenvolver alguma certa complexidade adicional aqui para que esse fluxo todo se conversasse ponto a ponto.  
**Renato Zannon:** Só que pela aqui rapidinho, né? fazer uma pergunta rápida pro Andy. Eh, então a gente tem casos hoje que o contrato é renegociado no recupera e depois a gente só aceita o que foi o que foi negociado lá. Tipo, nenhuma política dos nossos sistemas é aplicada.  
**Andrew Edberg:** Não tô renegociação hoje que é feita no recupera para alto é tudo feito aqui para benefícios  
**Renato Zannon:** Так.  
**Andrew Edberg:** é tudo feito no recupero. recupera forte lá e a gente só aceita e e manda pro admin e o admin reflete lá as renegociações. Что?  
**Ana Lucia:** Mas eh eu acho que o ponto é qualquer coisa me corrige aí, Indro, posso entender alguma coisa errada.  
   
 

### 00:41:47

   
**Ana Lucia:** É que o recupera como ferramenta ele permite que sejam cadastradas esse tipo de coisa que a gente tá falando aqui. Ele também por trás  
**Andrew Edberg:** permite  
**Ana Lucia:** tem o seu motor. A questão  
**Andrew Edberg:** He.  
**Ana Lucia:** é que o que fica cadastrado não recupera, o recupera é só uma ferramenta, entre aspas, é ferramenta só para operação para um público inadimplante com vários parênteses e aspas e afins aí, tá? Mas é isso. Então, se a gente cadastra essas coisas lá, a gente não tem essas regras compartilhadas de forma OMN channel. a gente, né, fica bem restrito ao que a operação faz e etc, mas eles conseguiriam ter liberdade lá de fazer as alterações, só que ficaria restrito a esse público que a gente tá falando. M.  
**Andrew Edberg:** Tem um outro adicional também que já aumentando um pouquinho a complexidade, nós temos políticas para assessorias. Então você ter uma política creditas operacional, alçadas, consultores, supervisores, portais, seras, etc. E você tem uma política de assessorias, o que é permitido a elas forneceros. Então tem esse outro ponto. Hoje quem usa muito mais isso é benefício do que alto, né? Benefícios é um produto difícil de recuperar o crédito, né?  
   
 

### 00:43:01

   
**Andrew Edberg:** Então é uma das cobranças mais difíceis que existe no mercado. Você tem pouquíssimos plays que consegue fazer isso. E acredita fez uma parceria com uma delas que é a Exen. E a Exen tem uma política específica para ela, por exemplo, o que que é permitido a ela em determinados critérios. Então isso tudo é configurado hoje no Recupera também. né? Então, e aí feito lá, reflete aqui, reflete não pera que reflete para cá, por exemplo. Então isso tem tem várias perninhas aí que vão trazendo essas complexidades pra gente.  
**Renato Zannon:** E isso fica meio Não sei, me parece que não sei se seria muito produtivo a gente pensar em substituir isso por uma política dentro dos sistemas, né? Parece que a gente perderia muito do recupera se a gente pensasse nisso. Que que você acha?  
**Andrew Edberg:** para benefício funciona bem porque benefício na seu não existe de tombamento por conta do cob mais mas para alto e home hoje o recupero ele uma palavra muito forte mas é como se ele fosse apenas um front end porque tudo que ele faz ele precisa bater algum serviço nosso aqui tudo, né? Cálculo de saldo devedor, saldo atualizado da dívida, renegociação, eh, o que que ele pode aplicar desconto ou não, precisa est aqui, né?  
   
 

### 00:44:20

   
**Andrew Edberg:** precisa bate aqui sempre para fazer alguma coisa. Então ele não ele não tem uma autonomia, entre aspas assim para tudo. As autonomias que ele possui é relacionado ao aos aos outros serviços que plugam nele. Porempasa, ele tem uma autonomia lá que ele faz um recorte de política. A assessoria, por exemplo, em relação ao processo de retomada, ele tem um uma autonomia que faz o recorte desses contratos para lá pr para Sho ou pra GRB, que tá plugada lá também. Então, mas não para tudo, né? De maneira geral, eh políticas de desconto que são configuradas dentro do recupera para up home, elas não se aplicam porque os motores são nossos, né? que bate na gente, que vai bater lá em Lowan, que vai que devolve ali os mínimos e máximos permitidos para uma RENG, por exemplo. Ah.  
**Ana Lucia:** Eu fiquei confusa agora com essa parte final. Se a gente entrou num consenso sobre a Deendini ou de Gendi, depende da sua pronúncia. Eh, ou se ainda tem alguns temas como esses que você trouxe entre das assessorias e afins, que a gente precisa deixar numa caixinha que talvez não faça sentido ou faça. Eu fiquei na dúvida nesse finalzinho com qual que é a visão da gente aqui como grupo.  
   
 

### 00:45:58

   
**Cezar Gabriel Heinen Zaleski:** A minha  
**Ana Lucia:** E  
**Cezar Gabriel Heinen Zaleski:** visão  
**Ana Lucia:** é inclusive,  
**Cezar Gabriel Heinen Zaleski:** aqui, eu acho,  
**Ana Lucia:** ah, desculpa.  
**Cezar Gabriel Heinen Zaleski:** perdão, a minha visão com a fala do foi meio que a gente tá construindo o que o recupera faz aqui dentro. Então eu dia o recupera não vai ter mais, porque, pô, a gente tá falando de políticas, a gente tá falando de vários canais e tudo mais, né? Então a gente tá meio que construindo aqui, eventualmente recuperanda, não vai se prestar mais a ao trabalho que ele faz hoje, né? Me parece que ele assumiu muita coisa, eh, por exemplo, pro produto de benefícios ali que não tinha nada e agora pro produto de alta em que a gente tem as coisa aqui dentro de casa, não, ele não tem suporte, né? É com peritos.  
**Pedro Correia:** Eu vou comentar sobre sobre a questão de de vendors lá que o Aurélio falou que não faz sentido ter um um vender para faz sentido ter um vendor para originação e outro para portfólio. Talvez manter as coisas dentro do recupera seja essa forma de da gente ter vendors por cada uma das estruturas.  
   
 

### 00:47:05

   
**Ana Lucia:** Só um ponto, gente, recupera é ferramenta de cobrança.  
**Pedro Correia:** Всё.  
**Ana Lucia:** Restruturação vai além de cobrança. Cobrança é cliente com dívida em atraso. As reestruturações a gente vai aplicar para adimplentes e na implentes. Então o recupero ele atende um recorte, tá? Mas ele não atende o público todo que a gente tá falando aqui. É, é, é só, eu entendi teu ponto, Pedro, mas é só que ainda vai ficar um gap,  
**Cezar Gabriel Heinen Zaleski:** Yeah.  
**Ana Lucia:** tá? Se a gente usar eh crio na originação e fazer as coisas no recupera na pós-originação, vai ter um gap aqui que não vai ter solução para isso, tá? M.  
**Renato Zannon:** Vou vou arriscar uma síntese aqui, mas fiquem fiquem eh à vontade para discordar. Eh, o que eu tô entendendo é que é a gente vai ter vários cenários que não chegam a nem tocar, não recupera, porque são pessoas adimplentes. Vai ter casos que talvez a gente não queira depender do recupera, mesmo para ir na plans, porque a gente quer, sei lá, fazer uma política que a pessoa se autoresolve, por exemplo, sei lá, criar WhatsApp. E vai ter casos que a gente vai contar com recupera para que, sei lá, a gente quer que quer manter essa autonomia para casos de assessorias e e sei lá mais o que que talvez a gente não queira aber em que a gente tem políticas, só que essas políticas variam para caramba, né?  
   
 

### 00:48:44

   
**Renato Zannon:** E e acho que a dificuldade  
**Apresentação de Ana Lucia:** O  
**Renato Zannon:** aqui é homogeneizar isso, eh, de um jeito que a gente não deixe nada  
**Apresentação de Ana Lucia:** que  
**Renato Zannon:** hard codage,  
**Apresentação de Ana Lucia:** é  
**Renato Zannon:** mas também não precisa recair a a pastel quando casos excepcionais acontecerem. Eh, aí eu acho que a arquitetura que tá, como ela tá desenhada, ela ajuda bastante nisso de separar essas duas camadas, que eu tenho uma camada de reestruturação que é bem focada em políticas que tão na decision engine. E aí a gente pode fechar os os a aplicabilidade disso, mas talvez pensar em componentes um pouco mais baixo nível e mais pecinhas de Lego e  
**Aurelio Saraiva:** M.  
**Renato Zannon:** que consigam ser aplicados mesmo em casos como esse que eu recupero, que a gente não perca tudo que foi implementado só porque a gente saiu desse eh desse Golden PEF aí.  
**Ana Lucia:** E acho que tudo bem, a gente ficar meio confuso agora pelo nível de abstração que a gente tá trabalhando, tá gente? Acho que só eh trazer esse ponto. Eh, acho que para uma primeira versão, porque eu tô considerando que estamos numa primeira versão desse futuro to be, a gente mantém esse plug aqui, porque a gente, eu tô entendendo que a gente entende que faz sentido o uso da decision pra gente estabelecer políticas ali no âmbito da reestruturação, mas só quando a gente também tiver cenários mais explícitos, a gente vai ver se tem coisa que não vai encaixar aqui e a gente vai precisar pensar em alguma outra coisa.  
   
 

### 00:50:23

   
**Ana Lucia:** Eh, pensei em trabalhar dessa forma. Eh, o outro ponto que eu queria sugerir, eh, talvez o time de financial risk, que aí o Pedro e o Marcelo, puxarem o César, o Andrew e quem mais eles acharem que faz sentido ali, que trabalha em Finopolis e Collections, para apresentar o que a gente tem hoje de decision, o que que é o crio e etc e tudo mais. Eh, acho que é, talvez fosse uma agenda interessante, porque aí vocês vão começar a enxergar talvez as mesmas coisas, sabe, na cabeça de vocês. Talvez fosse interessante.  
**Pedro Correia:** A gente tem algumas conversas  
**Aurelio Saraiva:** M.  
**Pedro Correia:** que que  
**Ana Lucia:** เอ  
**Pedro Correia:** a gente vem falando sobre isso, mas é que tem tanta coisa ali, muito sincero, tem desde birôs, decisões, tudo mais, então ainda tá um pouco disperso assim o que a gente tá falando. M.  
**Ana Lucia:** Beleza. O que acho que só faltou aqui pra gente discutir e tentar fechar amanhã, é um pouco essa visão aqui. Eh, eu eu cheguei a comentar com vocês que eu eu não entendi muito a diferença de long restructor e reestruturação de empréstimo, por exemplo. E por que que esses canais não poderiam estar plugados diretamente Lowen Low orquestrar aqui financial riscando depois os meus botões, se se Lon cuida do contrato e da gestão do empréstimo, meio pra gente entender a gente definindo que as políticas vão estar aqui, que isso aqui vai responsável, qual vai ser a responsabilidade da desses outros componentes, sabe?  
   
 

### 00:52:06

   
**Ana Lucia:** só paraa gente revisitar, mas não queria passar muito horário.  
**Aurelio Saraiva:** Tá? Eh, acho que vale comentar o o ponto que é o seguinte, tá? Eh, na conversa tive com o pai, o Long restou que ele deveria morrer, tá? Ele deveria tudo ir para dentro de LOL, tá? E aí quando a gente pensou nesse componente aí, reestruturação de empréstimo, na verdade não era esse nome antes, né? Aí acabou ficando meio um nome bem parecido, só que  
**Ana Lucia:** era  
**Aurelio Saraiva:** em português,  
**Ana Lucia:** reestruturação  
**Aurelio Saraiva:** né,  
**Ana Lucia:** de dívida,  
**Aurelio Saraiva:** que é  
**Ana Lucia:** né?  
**Aurelio Saraiva:** é só que é o nome que aí é precisa ser pensado. Não necessaramente pode ser qualquer outro nome aí que a gente tem que dar para dentro, tá? Do do serviço. Então por isso que não existe long restrict ali para deixar existir, porque ele deveria estar todo dentro de long, tá? E a gente separou isso aí, né, para não estar dentro de long, porque senão o long vai se tornar um grande projeto que vai fazer de tudo, né? ele vai ter que se comunicar com com a lication, vai ter que se comunicar com Decision, vai ter que se comunicar com eh todas as regras de reestruturação também, ou seja, ele vai ficar um serviço que vai ser  
   
 

### 00:53:07

   
**Aurelio Saraiva:** difícil no futuro, ele dar manutenção, ele vai tá expandindo muito a responsabilidade dele, né? Então, por isso que é deixa ele eh gerenciando contrato, parcelas, empréstimo, eh, do de forma bruta, né? E deixa toda a parte de manipulação dele para um componente à parte, tá? Então, por isso que tá separado esse esses contextos aí, tá? Que ele tende a a crescer e aumentar a complexidade, né? Vai virar monolit ficar todo lá.  
**Renato Zannon:** Tem tem o ponto que você comentou também, Aurélio, que lembrei agora, eh, que é esse processo de restauração de empréstimo, ele lida com mais de um lô ao mesmo tempo, né, no fim do dia, tipo lá, eh, quando se você precisa de morar CCB, enfim, dependendo no caso de top, no fim do dia você vai ter um novo LAN e aí ter isso dentro de Luan que vai gerar outro LAN, talvez acabe gerando uma confusão maior se você tiver um conceito separado que meio  
**Aurelio Saraiva:** Sim,  
**Renato Zannon:** que abstrai os dois ao mesmo tempo.  
**Aurelio Saraiva:** é isso. Mas o nome a gente tem que pensar, tá?  
   
 

### 00:54:08

   
**Aurelio Saraiva:** O nome tá tá estranho, tá? Eu também não não curti não aí  
**Ana Lucia:** Eh,  
**Andrew Edberg:** perguntar  
**Aurelio Saraiva:** se baixando cabeça para pensar aqui.  
**Andrew Edberg:** reestruturação de impression, né? Tradução de low restructure.  
**Aurelio Saraiva:** Então é  
**Ana Lucia:** É,  
**Aurelio Saraiva:** que é sim,  
**Andrew Edberg:** Так.  
**Aurelio Saraiva:** mas  
**Ana Lucia:** é,  
**Aurelio Saraiva:** daquela finalmente, né?  
**Ana Lucia:** eu acho que vale a gente, minha sugestão para amanhã, que a gente tem uma agenda amanhã, é a gente falar sobre isso, a gente falar sobre Collections Platform, porque ela foi criada, existe, tá lá, qual que é o papel de Collections Platform nessa visão aqui de TOB e essa questão de backoffice também. Eh, hoje a gente tem Green Care, tem o recupere MDO Service. A gente tá falando aqui de um outro backoffice. A gente tá, que que a gente tá falando quando a gente põe esse backoffice aqui? Eu ia sugerir a gente fechar esses pontos no papo de amanhã. Vocês acham que vale? Yeah. Hoje a gente estressou bastante a parte de políticas e regras e a gente estressar  
**Cezar Gabriel Heinen Zaleski:** Eu  
**Ana Lucia:** um pouco essa parte.  
**Cezar Gabriel Heinen Zaleski:** acho que vale, né, que era justamente os os dois pontos de dúvida, né, que você tinha colocado lá.  
**Ana Lucia:** e  
**Cezar Gabriel Heinen Zaleski:** Acho  
**Ana Lucia:** que  
**Cezar Gabriel Heinen Zaleski:** que passou  
**Ana Lucia:** são meus  
**Cezar Gabriel Heinen Zaleski:** por um,  
**Ana Lucia:** pontos  
**Cezar Gabriel Heinen Zaleski:** agora  
**Ana Lucia:** de  
**Cezar Gabriel Heinen Zaleski:** vamos  
**Ana Lucia:** dúvida,  
**Cezar Gabriel Heinen Zaleski:** para outro.  
**Ana Lucia:** tá gente? Mas vocês podem ter o de vocês também. Então, se vocês acharem que tem algum ponto que não tá de comum senso e que vocês querem abordar agenda é nossa, tá?  
**Aurelio Saraiva:** Tá, eu não consigo entrar no horário ali, tá no conflito de agenda.  
**Ana Lucia:** Eita\! Sugere um horário pra gente porque eu acho que vai ser bem importante tua participação, tá bom?  
   
 

### A transcrição foi encerrada após 00:55:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr