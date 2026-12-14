# ð Observações  

 14 de jan. de 2026

## \[Parte 2\] Ownership do Workflow de Reestruturações

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [André Paz](mailto:andre.paz@creditas.com)

Anexos [\[Parte 2\] Ownership do Workflow de Reestruturações](https://www.google.com/calendar/event?eid=MHZuN3A1bHJpMGtiYzc4a2RidWY5YzJrdWEgYW5kcmUucGF6QGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.ei3p1fa02uh5) 

  

### Resumo

Manoel Jose De Freitas Neto, André Paz e Ana Lucia discutiram questões contábeis relacionadas ao cartão de crédito e faturas, incluindo a necessidade de envolvimento da contabilidade para definir contas e reporte da cédula, e a rota alternativa para inserir informações de faturas adimplentes na SCD. André Paz apresentou o componente de reestruturação para centralizar o fluxo de trabalho e suas interações com LAAP e BSP Contracts, que passará a absorver a responsabilidade de diferenciar propostas de CCB de aditivos, enquanto Ana Lucia solicitou uma representação arquitetônica visual para o processo. O grupo, incluindo Aurelio Saraiva, debateu a propriedade do *workflow* de reestruturação entre FOPS (Lending as a Service) e Collections (Negociation Platform), decidindo que a plataforma de negociação, que gerencia os canais (como o Green Care) e centraliza o conhecimento para uma experiência unificada, deve ser responsável pelo subdomínio de negociação, o que levará à consolidação do material para uma próxima reunião. Alexandre Santos e Douglas Oliveira Apolinario confirmaram que a negativação é gerenciada pela Negociation Platform e que o projeto existente será renomeado para "Negociation Platform".

### Detalhes

  - **Contabilidade e Cartão de Crédito** Manoel Jose De Freitas Neto informou a equipe que as questões relacionadas ao cartão de crédito envolverão a contabilidade. Segundo Manoel Jose De Freitas Neto, a Creditas pode ser responsável por pagar a fatura, e não o cliente, o que exige a participação da contabilidade para definir as contas e o reporte da cédula. André Paz esclareceu que isso ocorre quando o cliente atrasa, levando à quitação do atraso e conversão em Cédula de Crédito Bancário (CCB), embora Manoel Jose De Freitas Neto ainda considere essencial o envolvimento da contabilidade para entender o processo de reporte ([00:00:00](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.85ndycj5u5ed)).
  - **Envolvimento da Contabilidade em Faturas** Ana Lucia confirmou que o time de contabilidade está envolvido nas discussões de cartão de crédito e que há pontos em aberto, especialmente em relação à fatura de um cliente adimplente ([00:01:25](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.wkutq7n9usoo)). Ela mencionou que o fornecedor indicou que a SCD da empresa precisa receber o pagamento dessa fatura, o que gera impacto contábil e questões que estão sendo analisadas. No entanto, ela sugeriu focar na agenda atual, abordando o cartão em outro momento ([00:02:11](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.ei7qjulzy6ih)).
  - **Abordagem Alternativa para Contabilidade de Faturas** André Paz identificou que o problema é a contabilidade da fatura e que não se trata de uma integração normal; será necessário inserir a informação na SCD, exigindo uma rota alternativa para direcionar os dados para a contabilidade. Tanto André Paz quanto Manoel Jose De Freitas Neto concordaram que esta rota deveria evitar o "banquinho" para a construção de um novo componente, garantindo que o processo não entre em BSP Contrax para essa parte da fatura ([00:03:22](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.8vpxj2lmj88a)).
  - **Contexto dos Domínios do Componente de Reestruturação** André Paz apresentou o contexto sobre os domínios do componente de reestruturação, centralizando o fluxo de trabalho de reestruturação neste novo componente ([00:05:22](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.75lef44rrxcv)). Ele detalhou que esse componente gerenciará a seleção de opções e as decisões sobre a proposta para o cliente. O componente encaminhará informações para a LAAP e, posteriormente, para BSP Contracts via BSP Contracts, que passará a absorver a responsabilidade de entender se o processo envolve um aditivo ou uma CCB complementar/nova CCB ([00:06:31](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.d541uddvzzd2)).
  - **Responsabilidades de BSP Contracts** André Paz explicou que o BSP Contracts precisará diferenciar entre gerar uma proposta de CCB inteira ou um aditivo, que é uma mera modificação no contrato da mesma CCB, uma responsabilidade concentrada hoje no "long restructuring". Isso exigirá que o BSP Contracts trigge um *update* de contrato em FOPS, em vez de apenas um *create* nova CCB. Ana Lucia solicitou um desenho visual para evitar conversas improdutivas sem representação arquitetônica ([00:08:06](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.83cvgeek1i6k)).
  - **Impasse sobre a Propriedade do Workflow de Reestruturação** André Paz apresentou duas possibilidades para a propriedade do fluxo de trabalho de reestruturação: dentro de FOPS, na futura tribo de Landing as a Service, ou sob o domínio de Collections como um componente de reestruturação ([00:09:26](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.259zagro2von)). O Collections Platform (também referido como Negociation Platform) precisaria interagir com o hub de reestruturações, juntamente com Green Care (para clientes adimplentes) e Mobile App ([00:12:41](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.rogoq5axq7n4)). Aurelio Saraiva expressou a necessidade de considerar que Green Care não deveria ser parte da equação, sugerindo a construção de um novo *frontend* padronizado ([00:16:49](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.2x92u6r0zle5)).
  - **Questão do Green Care e o Escopo das Tribos** André Paz esclareceu que a representação do Green Care no diagrama (V1) serve para contextualizar o atendimento de clientes adimplentes e definir que a migração desse *frontend* ficaria sob o escopo de FOPS na V1, enfatizando que a discussão principal é sobre a propriedade (*ownership*) do trabalho ([00:17:56](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.q8kznx6olvob)). No desenho V1, o hub de reestruturações seria gerido por FOPS, integrando com Pricing e Funding Eligibility para decisões de crédito e viabilidade de alteração contratual versus nova CCB ([00:19:00](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.tcz30e88c1fm)).
  - **Complexidade e Domínio de Funding Eligibility** Ana Lucia questionou a necessidade de o hub de reestruturação conhecer a complexidade de *Funding Eligibility*, sugerindo que essa decisão deveria ser resolvida por *Loan* e não impactar o tipo de proposta apresentada ao cliente ([00:21:50](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.br3i9pflx60q)). André Paz diferenciou a proposta (*o que* será feito) da forma de implementação (*como* será implementado, se via aditivo ou nova CCB) ([00:23:11](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.inkww4m2aabb)). Aurelio Saraiva sugeriu adiar a decisão sobre o tipo de contrato (aditivo vs. nova CCB) para o momento do *onboarding*, se possível legalmente, visando reduzir a complexidade no início do fluxo, com André Paz concordando em mover essa lógica para BSP Contracts ([00:25:37](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.neelod95gl64)).
  - **Proposta do Hub de Reestruturações sob Collections (V2)** André Paz apresentou o desenho V2, onde o hub de reestruturações fica sob o domínio de Collections (ou Negociation), simplificando o escopo ao centralizar o atendimento ao cliente e multicanalidade na mesma tribo ([00:27:29](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.1tpp0jnf882n)). Ele observou que essa mudança para BSP Contracts na V2, se a sugestão de Aurelio Saraiva for aceita, moveria a lógica de *Funding Eligibility* para a tribo de Landing as a Service, que já conhece o domínio ([00:28:45](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.q9zw9sbea8f6)).
  - **Quebra de Escopo por Ciclo de Vida ou Capacidades** André Paz enquadrou o impasse como uma escolha entre quebrar o escopo das tribos por ciclo de vida do cliente ou por capacidades (com uma tribo lidando com atendimento unificado ao cliente e outra com serviços financeiros, Lending as a Service) ([00:30:03](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.pgtchj9wikc8)). Ana Lucia alertou contra se limitar pela Lei de Conway, defendendo que a arquitetura deve priorizar o subdomínio de negociação, independente do status do contrato (adimplente/inadimplente), e que a Negociation Platform deve ser abstrata aos canais como Green Care ou Recupera ([00:31:14](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.hur87pz93dfa)).
  - **Centralização do Conhecimento e Experiência do Cliente** André Paz reforçou que centralizar a multicanalidade e o atendimento ao cliente em Collections (ou a tribo de Negociações) evita a duplicação de conhecimento com Lending as a Service e garante uma experiência unificada ([00:34:12](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.xxd3pkkz82oh)). Aurelio Saraiva concordou que o hub de reestruturação deve ser agnóstico, com as regras de cobrança centralizadas, e que o time de Collections deveria apenas conectar os canais ([00:37:00](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.kce2b9rmb8lw)).
  - **Definição de Negociação e Próximos Passos** Ana Lucia concordou que o subdomínio a ser trabalhado é a negociação, independente do tipo (incluindo *top-up* como reestruturação, embora não seja uma negociação tradicional) ([00:38:08](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.kzv0zvu50gvt)). Ela indicou que o time de Negociation dentro da tribe de Collections deve ser responsável, mas sugeriu reavaliar a nomenclatura da tribo posteriormente. Os próximos passos definidos por Ana Lucia incluem consolidar o material e agendar uma reunião na sexta-feira para fechar uma visão técnica, mas acessível a não técnicos, sobre a iniciativa ([00:40:57](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.5rrhhvtgbqfa)).
  - **Fluxo de Negativação** Manoel Jose De Freitas Neto levantou a necessidade de regras de negativação antes da reestruturação. Alexandre Santos e Douglas Oliveira Apolinario confirmaram que a remoção da negativação já ocorre quando o cliente faz uma renegociação e retorna a adimplência, sendo um processo gerido pelo Negociation Platform ([00:42:37](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.5n7k16s1cugs)). A equipe decidiu renomear o projeto existente para “Negociation Platform” em vez de criar um novo ([00:43:43](https://docs.google.com/document/d/1gsX_oisRCUbO7k_SaLF9HEzVYDfAOruQm0DKqVEju7c/edit?ouid=108913238464406425154#heading=h.1tdotd9kpvgz)).

### Próximas etapas sugeridas

  - Ana Lucia irá agendar uma reunião sobre o negócio na sexta-feira para tentar fechar um material, criando um rascunho de alto nível e adicionando-o ao material.
  - André Paz irá juntar e enviar o material para Ana Lucia e Aurelio Saraiva no chat de conversa existente.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Ni-u4aA_D6h04AiAqOyQDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 14 de jan. de 2026

## \[Parte 2\] Ownership do Workflow de Reestruturações - Transcrição

### 00:00:00

   
**Manoel Jose De Freitas Neto:** E aí,  
**Douglas Oliveira Apolinario:** E beleza  
**Manoel Jose De Freitas Neto:** gente? Paz, só um um um uma coisa aqui antes da gente começar. acabei de descobrir ali no na parte de cartão que a gente não vai ter,  
**André Paz:** Hum.  
**Manoel Jose De Freitas Neto:** que a gente vai precisar envolver contabilidade muito nisso aqui.  
**André Paz:** Cartão. Por quê?  
**Manoel Jose De Freitas Neto:** É porque me, eu não sei se chegou para ti já, mas me parece que vai ser, me fala, a Miram tava falando ali que a Creditas que vai precisar pagar o cartão, não é o cliente. Aí como é que isso vai ser?  
**André Paz:** Quando a gente gerar CCB, sim,  
**Manoel Jose De Freitas Neto:** Eu não sei.  
**André Paz:** quando a gente gerar CCB.  
**Manoel Jose De Freitas Neto:** Ah, então quando a gente Não, ela falou que era a fatura do  
**André Paz:** Quando o cliente atrasa,  
**Manoel Jose De Freitas Neto:** cartão.  
**André Paz:** a gente quita o atraso dele e converte numa CCB.  
**Manoel Jose De Freitas Neto:** Ah, entendi. Então a gente, então ainda assim precisa da contabilidade, porque a gente vai precisar entender como é que a gente, para qual conta a gente vai fazer mandar isso daí, de qual conta a gente vai tirar, como é que a gente vai reportar esse essa cédula pro bacin  
   
 

### 00:01:25

   
**André Paz:** Cara,  
**Manoel Jose De Freitas Neto:** também.  
**André Paz:** é uma geração normal de CCB. Eu não não entendi muito bem aonde tão as peculiaridades. É como se a gente gerasse uma CCB de um produto novo. Para mim,  
**Alexandre Santos:** Mas você Qu não  
**André Paz:** só isso.  
**Alexandre Santos:** é?  
**Manoel Jose De Freitas Neto:** Não sei,  
**André Paz:** É.  
**Manoel Jose De Freitas Neto:** bicho. Eu acho interessante falar com alguém da contabilidade. Quando envolve contabilidade é muito diferente do que de quando de como a gente do que a gente sabe,  
**Ana Lucia:** Do que que vocês estão falando?  
**Manoel Jose De Freitas Neto:** sabe?  
**Douglas Oliveira Apolinario:** M.  
**Ana Lucia:** Desculpa, peguei o bom de andando, só para ver se eu ajuda.  
**André Paz:** nada do do dessa reunião.  
**Manoel Jose De Freitas Neto:** Não é cartão de crédito.  
**André Paz:** É o lance do cartões ali que  
**Ana Lucia:** Ah,  
**Manoel Jose De Freitas Neto:** É.  
**Ana Lucia:** carta eh eh contabilidade tá envolvida,  
**André Paz:** tal.  
**Ana Lucia:** tá nas discussões, inclusive  
**Manoel Jose De Freitas Neto:** Show de bola.  
**Ana Lucia:** tal,  
**Manoel Jose De Freitas Neto:** Então é isso aí. Elas estão Tá  
**Ana Lucia:** elas estão e temos pontos em aberto ainda em discussão,  
**Manoel Jose De Freitas Neto:** suave.  
   
 

### 00:02:11

   
**Ana Lucia:** tá? principalmente quando a gente fala do da fatura, entre aspas, cliente, adimplente ainda, tá? Eh, o fornecedor virou e falou várias vezes pra gente: "Ah, então a gente como IP é responsável, a gente como IP é responsável". Aí depois que a gente já tava quase assinando o contrato,  
**Alexandre Santos:** M.  
**Ana Lucia:** a gente é responsável, mas a gente terceiriza para vocês.  
**Manoel Jose De Freitas Neto:** É, acabei de descobrir isso.  
**Ana Lucia:** É a SCD de vocês que tem que receber o pagamento dessa fatura. E aí a gente tem impacto contábil, tem algumas questões que a gente tá analisando, tá?  
**Manoel Jose De Freitas Neto:** Acabei de descobrir exatamente isso  
**Ana Lucia:** Eh, a gente também descobriu isso quinta-feira da semana passada,  
**Manoel Jose De Freitas Neto:** daí.  
**Ana Lucia:** tá? Eh, com o time de contabilidade numa agenda com fornecedor. Mas, eh, vamos um dia de cada vez para não desviar o foco dessa agenda.  
**André Paz:** Agora  
**Ana Lucia:** Depois a gente fala de cartão.  
**Douglas Oliveira Apolinario:** M.  
**Manoel Jose De Freitas Neto:** Uhum.  
**Ana Lucia:** Eu preciso de 30 segundos.  
**André Paz:** eh, não sei se Aurora ele vem. Ele deu o A7 na reunião. M. Mas entendi o Brol.  
   
 

### 00:03:22

   
**André Paz:** Então, ô Manuel, o problema é a gente vai precisar fazer a contabilidade da fatura. Aí não é não é aquele ponto de integração. A gente vai ter que enfiar na scd scd e aí tem que lembrar essa história, tal, BSP, SCD, aquela história toda lá, um controle disso daí.  
**Manoel Jose De Freitas Neto:** 30 40 414  
**André Paz:** Então, diria para você que a gente tá falando de um canal totalmente alternativo.  
**Manoel Jose De Freitas Neto:** Qu  
**André Paz:** Não, não entra em BSP Contrax nada dessa parte de fatura. a gente tem que construir uma uma rota alternativa de de entrada disso daí só para direcionar para contabilidade.  
**Manoel Jose De Freitas Neto:** sim, também diria a mesma coisa.  
**André Paz:** E quero muito que a gente nem considere a possibilidade de enfiar isso no banquinho ao invés de fazer um componente de novo.  
**Manoel Jose De Freitas Neto:** Também quero.  
**André Paz:** Boa. Estamos alinhados, então.  
**Manoel Jose De Freitas Neto:** Por isso que eu não gosto de falar essas coisas, velho. Que eu só troco coisa que não que demora uma reunião inteiro. Toca o pau aí.  
**André Paz:** Não sei se o Aurelho vem, mas deixa na Lu voltar a Че? Bom, não sei se o Aurélio vem na Lu, mas vamos aí falando,  
   
 

### 00:05:22

   
**Manoel Jose De Freitas Neto:** Tá aí o homem,  
**André Paz:** falou três vezes o nome dele,  
**Manoel Jose De Freitas Neto:** ó.  
**André Paz:** aí ele chegou,  
**Aurelio Saraiva:** Por quê? É ruim.  
**André Paz:** tava falando aqui, ah,  
**Aurelio Saraiva:** Olha aí,  
**André Paz:** não sei se bem aí quando falou a terceira  
**Aurelio Saraiva:** gente.  
**André Paz:** vez,  
**Aurelio Saraiva:** Eh, tiro, é tipo, como que é o lá? O Bus, você fala três vezes, ele sai das trevas e chega até  
**André Paz:** Bir é isso  
**Alexandre Santos:** Райде.  
**Manoel Jose De Freitas Neto:** Famoso Bouro suco.  
**Aurelio Saraiva:** você.  
**André Paz:** aí. Bom, vamos vamos lá, vamos falar trazer o contexto da da reunião aqui. A gente tá no impasse ali em relação  
**Aurelio Saraiva:** Угуm.  
**André Paz:** aos domínios do componente de resturação. Só para você a analista, eu não sei se você tá com esse contexto, então só para você não cair de para-quedas no assunto, tá? Que que acontece ali? a gente tem ali até um certo grau ali de entendimento desenhado, planejado ali como é que são as divisões das responsabilidades, a integração, aquela coisa com a Lap. A gente discutiu ali vários daqueles pontos e a gente colocou então o que seria o workflow das reestruturações centralizada num componente, certo?  
   
 

### 00:06:31

   
**André Paz:** Aquele desenho anterior ali, inclusive dizia que a gente ia terminar com componente de de long restructuring, fazer um componente novo e aí ficou uma questão de se faz sentido, se não faz sentido, mas para todos os efeitos a gente vai concentrar o workflow da reestruturação nesse componente. Isso significa então que todo esse ciclo ali de seleção ali das opções, eh, o que que vai ser ofertado pro cliente vai tá sendo gerido por esse componente. eh as decisões ali, então se ele vai ou não vai ter acesso a uma proposta de resturação, vão ficar dentro desse componente. esse componente em algum momento vai fazer um encaminhamento paraa LAAP, para que a LAAP eh seja puxada pelas Bius, para que elas façam os complementos ali necessários, né? deem o cheiro do produto delas ali para que isso não não precise entrar dentro do componente então de reestruturações, peculiaridades de cada produto. Elas vão encaminhar isso ao final, então, para BSP via BSP Contracts que vai puxar os dados da LP nesse desenho todo que a gente falou. Então todas as informações ali relativas à proposta que ela tem que construir vão estar na LAP. E aí a gente inclusive aumentou um pouco a complexidade o escopo do que seria o componente de BSP contracts. Componente de BSP contracts até então ele falava, ele entendia proposta paraa geração de nova CCB e aí ele encapsulava ali a ideia de se precisa fazer um IQ, se é um refinanciamento de uma CCB anterior ou não.  
   
 

### 00:08:06

   
**André Paz:** Ele vai precisar absorver também o entendimento sobre se ao invés de a gente est fazendo uma proposta de uma CCB inteira, a gente possivelmente esteja fazendo um aditivo que pode ser aquela história da CCB complementar ou pode ser o próprio aditivo paraa alteração contratual que a gente vai aplicar no mesmo fundo, que hoje é o workflow que tá concentrado em long restructuring. Deu para pegar o o o Boom.  
**Aurelio Saraiva:** Deu, deu, deu sim. Obrigado.  
**André Paz:** Tá.  
**Aurelio Saraiva:** Ja.  
**André Paz:** E aí BSP Contracts absorve essa responsabilidade de entender então se é aditivo ou não. E BSP Contracts na hora de onbordar para FOPS vai ganhar uma responsabilidade a mais que é antes o BSP Contra simplesmente ia lá e fazia um create la low em FOPS e vamos embora. Nesse desenho, como o BSP Contraps assume o papel de eventualmente também gerar o termo aditivo, que é uma mera modificação no contrato da mesma CCB. Ele vai precisar saber diferenciar e eventualmente trigar em FOPS um update de contrato e não mais simplesmente um create nova CCB. Pode  
**Ana Lucia:** Não, eu ia falar se a gente não pode abrir um desenho.  
**André Paz:** falar.  
**Ana Lucia:** Gente, eu fico muito perdida nos papos sem a gente olhar para um desenho de arquitetura.  
   
 

### 00:09:26

   
**Ana Lucia:** Eu acho que às vezes até um pouco improdutivo. A gente fala muito e chega em poucas conclusões porque não tem algo visual. M.  
**André Paz:** Eu preparei alguns desenhos aqui que eu vou dar um vou ver se eu vou conseguir abrir aqui de qualquer forma, mas é porque eles já estão um pouco mais direcionados com o problema que a gente vai discutir aí. Eu não queria abrir antes para não dar spoiler, mas vou vou vou chegar no desenho. Eh, o que que é o o o ponto da discussão aqui? Porque que tem dois desenhos então pra gente comparar? Eh, como a gente tá falando do workflow das reestruturações, surgiu um impasse ali sobre quem ficaria como o dono desse workflow, certo? E aí a gente tem duas possibilidades, fica dentro de FOPS na futura tribo ali de Landing Esa Service, que eu me embananei e deu o nome errado no desenho ali e tal, coloquei um outro nome, mas fica sob o escopo então de FOPS, FINOPS como plataforma para prover toda essa gestão então da alteração contratual, da da alteração da da da das CCBS, etc. Então o workflow completo dessa restituração poderia ficar em Fops. Ou se a gente não colocaria isso sob o domínio de collections como um componente de reestruturações. collections, nesse caso ali, como sendo o principal, vamos, vamos chamar de interessado no fluxo ali, administraria esse componente, embora a gente naquele desenho falou que ele teria algumas integrações das BIUS ali, porque elas precisariam passar a rotear por esse componente também os topups que elas tivessem vendo.  
   
 

### 00:11:06

   
**André Paz:** Certo? Deixa eu ver se eu vou conseguir dar um share legal aqui, porque eu acho que o Zoom vai me pegar. Nós vamos tentar aqui.  
**Manoel Jose De Freitas Neto:** Qualquer coisa eu tô com ele aqui também.  
**André Paz:** Pera aí. Boa. Se você ti, se se falhar daqui do meu lado, você você puder compartilhar, Manuel. Vamos ver. Tá. Ai que saco. Ele não vai me deixar compartilhar. Eu compartilhei essa tela hoje de manhã com o Manoela, mas não foi nesse formato. Tenta aí, Manuel, porque da última vez que eu comecei com essa novela, cara. Vê se você consegue abrir o o PNG aqui  
**Manoel Jose De Freitas Neto:** Deixa eu abrir aqui. Vai tá aí.  
**André Paz:** do do diagrama.  
**Manoel Jose De Freitas Neto:** Deixa eu focar. Você quer nesse? Você quer no vi um ou vi dois?  
**André Paz:** Vamos começar com a V1.  
**Manoel Jose De Freitas Neto:** Vou por um. Vai me vai me mostrando aí que eu navego aqui. Sem problema.  
**André Paz:** Então, na verdade, ele tá sendo o o diagrama saiu chamando hub de reestruturações, o nosso componente de reestrurações.  
   
 

### 00:12:41

   
**André Paz:** Você pode dar o zoom nele ali, tá no meio ali.  
**Aurelio Saraiva:** M.  
**André Paz:** Aí para cima. Teoricamente a gente tá falando então de um desenho em que a gente tem Greenc,  
**Manoel Jose De Freitas Neto:** Aqui,  
**André Paz:** o aplicativo e mais ali para cima nesse desenho, se você subiu um pouco,  
**Manoel Jose De Freitas Neto:** ele mudou.  
**André Paz:** ele sacaneou. Eu acho que ele deu o ESC do tela.  
**Manoel Jose De Freitas Neto:** aqui para  
**André Paz:** Eh, é, então, pera aí.  
**Manoel Jose De Freitas Neto:** cima.  
**André Paz:** o Collections Platform, que na verdade seria a integração com o recupera no nosso desenho final, precisaria falar com o hub de reestruturações, a gente teria integrações do mobile ali, que na verdade vai passar para alguns BFFs, não tá representado no desenho, mas enfim, múltiplos clientes do hub de reestruturação. Green Care tá aqui porque existe hoje ainda a necessidade de suportar CX quando a gente, como a gente tem essa, essa discussão sobre se collections trabalha com clientes adimpinentes ou só inadimplantes, a gente ainda assim precisa dar suporte para clientes adimplantes. E aí tá hoje numa outra interface que se a gente deixa tudo sobre o domínio de FOPS, landing as a service na no desenho aqui, que que vai acontecer?  
   
 

### 00:14:08

   
**André Paz:** a gente vai ter o atendimento do cliente direcionado pelo green care enquanto a gente não faz a mudança, o atendimento do cliente adimplint direcionado pelo green care enquanto a gente não faz a mudança. O atendimento do auterviço no app e aí tem uma bola compartilhada, mas que eu me lembro a gente falou que isso ficaria no escopo de negociação, negotiation, então essa parte do app ali estaria no domínio de collections. Então, por isso que tem a caixinha separada lá em cima. E mais para cima a gente tem o Collections Platform com a integração do Recupera também sobre o domínio de Collections. Nesse desenho aí eu tava  
**Ana Lucia:** Vamos usar um nome novo só para não confundir. Collections Platform é o Negociation Platform,  
**André Paz:** negotiation platinum.  
**Ana Lucia:** é isso?  
**André Paz:** Tá bom.  
**Ana Lucia:** Tá bom.  
**André Paz:** Não troquei esse como a gente tava chamando CP, que até foi engraçado no resumo do Gemini, ele ele deduziu que CP chamava central platform. Não sei se alguém chegou a ler o resumo do Gemini lá. Eh, mas beleza. Negociation platform então seria o o a integração com o recupera pros produtos. a gente teria o mobile que poderia bater no BFF e a gente tem o Green Care que deveria evoluir para um outro backoffice, mas de qualquer forma para fazer o atendimento de adins.  
   
 

### 00:15:26

   
**André Paz:** Então a gente precisa manter três interfaces diferentes que estão inclusive sob escopos  
**Aurelio Saraiva:** M.  
**André Paz:** de tribos diferentes nesse desenho aqui. E aí como é que o fluxo funcionaria? o hub de reestruturações, então faria as integrações,  
**Ana Lucia:** Pera aí, pera aí, pera aí, pera aí. Passa rapidinho. Tenho uma dúvida aqui. Collections platform a app quanto a recupera,  
**André Paz:** vai  
**Ana Lucia:** né? Eu não tô vendo aqui essa,  
**Alexandre Santos:** É, é uma evolução. Hoje não atende, mas é uma evolução.  
**Ana Lucia:** mas é é só pra gente pensar  
**Alexandre Santos:** Sim.  
**Ana Lucia:** nisso.  
**André Paz:** app estar apontando em collections platform ao invés de direto pro hub de reestruturações. Isso.  
**Alexandre Santos:** É isso.  
**Ana Lucia:** E a conexão que o recupera tem que ter um adapter, alguma coisa ali. Imagina um futuro onde a gente decide sair do recupera. a as nossas funcionalidades de plataforma de negociação tem que se manter e entre aspas é só trocar a conexão com o fornecedor, né? Certo? Então eu deveria ter recupera, um recupera gate xpto, eh, um collections platform e o app falando com collections platform e collections platform falando com o hub de reestruturação.  
**Alexandre Santos:** Всё.  
**André Paz:** No desenho da arquitetura interna de collections, eu diria que sim, mas aqui eu tô tentando uma representação mais simplificada pra gente não poluir demais o diagrama.  
   
 

### 00:16:49

   
**Ana Lucia:** O Green Care aí é uma dúvida também.  
**André Paz:** Então,  
**Ana Lucia:** O Green Care ele tem que bater no hub de reestruturação. Qual que é o relacionamento do green com o com que a gente tá falando  
**André Paz:** o Green Care,  
**Ana Lucia:** aliation?  
**André Paz:** especificamente,  
**Aurelio Saraiva:** M.  
**André Paz:** o Green Care especificamente hoje ele é, na verdade, o Green Care ele é uma uma shell ali para vários vários microfronts, mas especificamente nesse desenho aqui, a gente tá falando do fronte de reestruturações que existe hoje no Green Care, que ele é usado justamente pro atendimento de CX, os clientes adimplantes que ligam aqui, falam com a gente aqui, negociam ou interagem com a gente ali com os nossos consultores e eles estão a de implentes. Os nossos consultores eventualmente vão lançar essas reestruturações e vão fazer as simulações e o trabalho todo usando o green care. Então, a gente tá falando do fronte de renegociação para adinentes.  
**Aurelio Saraiva:** Eh, eu acho que assim, né, dado que a gente tá trabalhando novo por estrutura de registração, eu acho que a gente tinha que considerar que o Gen Care não é parte da equação, sabe? Eh, se a gente fosse, a gente deveria estar construindo um novo frontend de reestruturação padronizado com a nova estrutura.  
   
 

### 00:17:56

   
**Aurelio Saraiva:** Por quê? Tá? Porque esse hub de reestruturação, ele vai evoluir, ele vai evoluir um monte de regras, um monte de de coisas. E a gente vai ter que evoluir esses componentes lá dentro do CER, dentro de uma plataforma que eh não é padronizada, não é estruturada, que assim que vai que ela precisa ser desligada e ser desidratada no futuro, né? Então assim, gostaria que a gente viria estar trabalhando numa numa visão de de já ir  
**André Paz:** Então,  
**Aurelio Saraiva:** pra estrutura de backoffice, né?  
**André Paz:** sem problemas. A aqui é é só porque assim,  
**Aurelio Saraiva:** aqui.  
**André Paz:** se a gente já põe a estrutura de backoffice, eu tenho que fazer todo um overhead de tradução de o que que foi que foi migrado para lá, tá? Não, não tô dizendo que a visão é que isso continue dessa forma.  
**Aurelio Saraiva:** Mhm.  
**André Paz:** É só pra gente saber aonde estão as coisas de hoje, porque o objetivo, na verdade, da gente discutir aqui é muito mais o escopo. Eh, esse trabalho específico, ele ficaria sob o domínio de qual tribe, qual qual qual? Então assim,  
**Aurelio Saraiva:** Угуm.  
**André Paz:** a preocupação maior aqui é muito mais a ownership do trabalho do que especificamente qual é o trabalho a ser executado.  
   
 

### 00:19:00

   
**André Paz:** Por isso que eu não tô entrando em detalhes ali do nível de de abstração ali que a gente vai colocar dentro de collections, em torno de collections, platform, os adapters, etc. E eu tô me referindo ao Green Car especificamente pra gente lembrar que a gente tá falando de um fronte que existe hoje, por mais que ele vá ter um trabalho de migração, a gente estaria dizendo que esse trabalho de migração ele é do escopo de FOPS nesse desenho aqui. Só por isso que ele tá tá representado assim. Não que a gente pretenda continuar com Green Care, tá? Só só separando as  
**Aurelio Saraiva:** M.  
**André Paz:** discussões, beleza? Hub de reestruturações integra. Então tá, tá simplificado com pricing, se eu não me engano, se você subiu um pouquinho o desenho aí, Manuel, mas é toda aquela integração com fin Risk, aonde a gente precisa lidar com Decision engine, a gente precisa lidar com pricing para fazer a nova simulação. Tudo isso tá tá tá planejado para ser escopo do hub de reestruturações. E nesse desenho a gente tá falando que toda essa lógica tá sendo construída e mantida por FOPS. nessa proposta, certo? Hub de reestruturações, uma vez feita a decisão de créditos, bate em funding eligibility para verificar se existe a possibilidade de ser feita uma simples alteração contratual, eh, ou se a gente de fato precisa ir para uma nova CCB.  
   
 

### 00:20:32

   
**André Paz:** Então tem um um detalhe ali sobre a decisão se a gente precisa fazer uma inovação ou não a depender ali das condições do fundo aonde o contrato tá,  
**Aurelio Saraiva:** Так.  
**André Paz:** mas isso é abstrato pro pro cliente, né? Então a gente já decidiu se ele pode, se não pode. A gente só tá verificando a mecânica de implementação.  
**Manoel Jose De Freitas Neto:** Что?  
**André Paz:** Uma vez decidido tudo isso, ele vai pra lá embaixo, que a gente precisa terminar de desenhar o mecanismo para isso chegar nas bius. BIUS pegam então o lead de um novo contrato, uma nova proposta que precisa ser trabalhada, enriquece o que falta da Lap ali, que são características do produto dela, e encaminha paraa BSP Contracts, que vai fazer o onboard em e vai seguir a a esteira tradicional. Esse ficaria o desenho. O foco aqui, realmente, ele tá muito mais na parte final da esteira e um pouco menos na no no ponto de entrada, tá? A gente não colocou aqui o WhatsApp, não colocou ali as outras as outras formas de comunicação. Esse desenho ali do ponto de vista de quem ficar com esses atendimentos, ele precisa evoluir. O objetivo desse desenho aqui é mostrar aonde ficam a quebra dos escopos e aonde a gente eventualmente fica com o escopo compartilhado entre as tribes, certo?  
   
 

### 00:21:50

   
**André Paz:** Porque ali, se você parar para pensar, a gente tem atendimento ao cliente sendo eh feito tanto pela tribo de landing as a service, quanto pela tribo de collections, certo? As duas tribes estão tendo que lidar com interfaces para esse componente. As duas tribes estão precisando casar roadmap para fazer essas entregas funcionarem. Se a gente quer dar uma experiência unificada pro cliente, pode falar.  
**Ana Lucia:** Ah, eh, voltando, por que que esse componente conhece Fanding eligibility? Por que que ele precisa dessa complexidade? Isso não tem que ser um problema que Loan tem que resolver? Que que eu quero dizer? Eu quero reestruturar. Para mim, onde é que o contrato tá,  
**Manoel Jose De Freitas Neto:** M.  
**Ana Lucia:** tanto faz. No contexto de hub de reestruturação, Luan sabe que se a o fundo permitir, a gente vai fazer dentro do fundo, senão Lan vai ter que fazer uma recompra desse contrato e uma troca de fundo.  
**André Paz:** Então não é LOAN quem faz isso. Luan hoje pelo desenho tá enfiado dentro do workflow de reestruturações. Conhecer isso, mas essa foi uma discussão que a gente teve pra gente retirar. Foi inclusive uma sugestão sua, Na que o domínio de elegibilidade dos  
**Ana Lucia:** de executar.  
**André Paz:** credores fosse de funding e não de  
   
 

### 00:23:11

   
**Ana Lucia:** Eu concordo.  
**André Paz:** lua.  
**Ana Lucia:** Concordo. E tem que ser. Meu ponto não é low a executar no lugar de funding, é low em chamar funding.  
**Manoel Jose De Freitas Neto:** Yeah.  
**Ana Lucia:** Por que que o hub de reestruturação tem que conhecer num detalhe tão baixo qual que é o fundo e se isso é permitido pelo fundo?  
**André Paz:** Porque a decisão de o tipo de proposta que vai ser apresentada pro cliente, ela acontece muito antes da gente entrar lá em L.  
**Ana Lucia:** Não, o tipo de proposta vai independer de fundo. É aquela restrição que o próprio Sérgio falou,  
**André Paz:** Não. M.  
**Ana Lucia:** a gente vai mostrar qualquer opção pro cliente, depois a gente vai resolver se a gente troca de fundo ou se a gente para poder fazer o processo ou não. Existe um uma prerrogativa de negócio forte aqui. Eu não quero mostrar pro cliente as opções que o fundo que ele está hoje permita.  
**André Paz:** Então, na Lu, o que tá acontecendo aqui é falha de comunicação. O que eu tô chamando de proposta é um entendimento diferente do que você tá tendo com proposta, porque isso sim a gente vai tá fazendo no hub de reestruturação. O que que muda? A forma de implementação, depois que a proposta foi feita, que o cliente selecionou, que ele fez a simulação de como ele quer que o contrato dele fique, a gente tá colocando aqui uma etapa que é: dá para eu mudar o seu contrato dentro do fundo atual?  
   
 

### 00:24:32

   
**André Paz:** Dá. Se não der, o que tá combinado com você vai ser feito via uma nova CCB. É essa a decisão que tá sendo delegada para Fin eligibility e não mais detalhes sobre a proposta. Aí a questão é lá no final o documento que o cliente vai receber para assinar, para materializar a negociação que foi feita, a proposta como ela foi feita, que a gente combinou que ela tá idêntica, ela vai ser um aditivo ao contrato dele ou ela vai ser um contrato de uma CCB nova, referenciando a CCB anterior que vai ser quitada no processo. Como a gente tem diferenças de implementação ali no instrumento que vai ser apresentado pro cliente para ele assinar, a gente tem essa etapa aqui. Mas isso não tá influenciando na proposta que foi feita para ele. A decisão de proposta que foi feita para ele foi tomada antes. É um detalhe de como é que vai ser implementada a modificação da proposta que foi combinada.  
**Aurelio Saraiva:** Tá. E a gente precisa saber disso aí antes. A gente não pode só saber isso depois lá na hora que eu tiver fazendo o onboard desse novo contrato. Se  
**André Paz:** É porque o cliente assinou um documento diferente,  
**Aurelio Saraiva:** por  
**André Paz:** se foi um aditivo de contrato ou se foi um um uma CCB nova com o  
   
 

### 00:25:37

   
**Aurelio Saraiva:** tá, mas o cliente em qualquer situação,  
**André Paz:** IQ.  
**Aurelio Saraiva:** o cliente vai ter que assinar um documento, tirando os casos de consignado lá que que poderia fazer reestruturação, né?  
**André Paz:** Isso,  
**Aurelio Saraiva:** Qualquer caso,  
**André Paz:** ele vai ter que assinar um documento.  
**Aurelio Saraiva:** ele tem uma assinatura, certo?  
**André Paz:** Isso. Só que o documento dele é diferente. Então eu preciso saber que documento apresentar para ele assinar.  
**Aurelio Saraiva:** Não, beleza. Mas aí é talvez o que a gente possa eh ver, né, com time de Lua é se a gente consegue ter um documento genérico independente da situação, sabe? Porque e aí eu tomar essa decisão lá na frente, porque aí eu não preciso eh tomar essa decisão nesse momento para saber qual é o tipo de contrato que eu vou. Não, eu tenho um contrato de reestruturação, independente do que que vai, se tiver uma recompra de mudança de fundo, né, pode às vezes estar inscrito no contrato. Não sei se é possível legalmente, mas eu acho que é uma eh um ponto importante, porque isso reduz complexidade e e simplifica o que que a gente pode fazer numa etapa anterior, né,  
**André Paz:** Cara, eu concordo.  
**Aurelio Saraiva:** etapa mais paraa frente,  
   
 

### 00:26:31

   
**André Paz:** O que que estaria acontecendo nesse cenário?  
**Aurelio Saraiva:** né?  
**André Paz:** A gente estaria mudando a setinha, saindo do hub de reestruturações, consultando funding eligibility para BSP Contracts.  
**Aurelio Saraiva:** Isso. Beleza.  
**André Paz:** A gente tá procurando lugaronde aidade vai existir,  
**Aurelio Saraiva:** A gente joga para a gente joga paraa frente.  
**André Paz:** mas assim, eh, não removeria, por exemplo, uma caixa e um um uma coisa desse desenho. A gente só tá transportando ele de lugar. Se a gente tem essa possibilidade de liga, eu também não vejo problema, tá? Eu acho que dá pra gente fazer. A parte legal disso é que nesse cenário a gente tá falando que é basicamente uma complexidade que saiu do hub de reestruturações e foi para BSP Contracts. Nesse desenho aqui nós estamos falando de um trabalho que tá na mesma tribe. Eventualmente a gente trocou o escopo do time que executou, mas tá dentro da mesma tribe.  
**Aurelio Saraiva:** Não, não. Sim, sim.  
**André Paz:** M.  
**Aurelio Saraiva:** Pode, pode até estar dentro da mesma tribe, né? Pode assim, não, não seramente significa que a gente vai ter que eliminar, sabe? Mas eu acho que eh talvez seja muito cedo pra gente começar a interagir com coisas de funding no no fluxo, né?  
   
 

### 00:27:29

   
**Aurelio Saraiva:** Para mim deveria depois que eu assinar o contrato, talvez eu deveria tomar as regras, né? Eh, saber se eu deveria comprar, se eu deveria mover, se eu deveria fazer o quê, né? Eh, eh, assim, eu já assinei o contrato, já fiz a reauração, finalizei o processo,  
**André Paz:** Concordo. Se der para fazer nesse formato,  
**Aurelio Saraiva:** né?  
**André Paz:** é melhor ainda, tá? Eh, como a gente sabe que existe essa essa complexidade, o desenho hoje tá tá tá feito como se ela ela precisasse ser contornada,  
**Aurelio Saraiva:** Ok.  
**André Paz:** mas se a gente contornar por liga, sem problema. Tem o outro desenho que eu queria mostrar como ele fica um pouco mais simples quando a gente troca os escopos e entende o hub de reestruturações como escopo de collections, que é o avi do lá, mano. Nos dois casos, a gente fez um desenho que tá bastante streamlined. Cada componente, cada cada pedaço ali tem a sua responsabilidade. Ele faz um trabalhinho e passa pro próximo, certo? Hub de reisturações, foi lá, interagiu, falou com Credit Experience, fez um trabalhinho, encaminhou alguma coisa que foi paraa LAP, que foi pego pela Bi, que fez um trabalhinho, encaminhou para BSP Contracts, que fez o seu trabalho, encaminhou paraa LOW, que fez o seu trabalho, sincronizou com service e acabou, entendeu?  
   
 

### 00:28:45

   
**André Paz:** Então assim, tá bem sequência sequencial. Cada um vai lá e faz um trabalho e passa pro próximo. A esteira ela funciona muito bem. A diferença desse desenho pro outro é uma vez que a gente colocou todo mundo embaixo do da mesma tribe, a gente inclusive tem algumas coisas que ficam mais simples de fazer. Green Care app. Ó lá, nesse desenho aqui o app mobile já tá apontando para collection. do desenho passado eu não tinha feito, mas dava para ter feito. Green Care poderia, que é o front separado para atendimento de adinates, pode estar inclusive falando com Collections Platform, tá dentro do escopo da mesma tribe. A gente precisa avaliar se isso precisa existir ou não, mas tá tudo sendo gerido. É o atendimento ao cliente como um todo e não especificamente só o de Nadimples. O Recupera tá ali também apontando no Collections Platform. Todo mundo tá centralizado no Collections Platform falando com o hub de reestruturações e tá tudo isso gerido pela mesma tribe, certo? O resto da esteira ela fica igual. Eh, a gente tem uma integração ali que tá desenhada com funding eligibility. Eventualmente a proposta sua, Aurélio, ela fica mais legal nesse desenho, porque a gente pega essa integração com fing eligibility que teve que ser feita no escopo de collections e move para dentro de BSP contrix, que tá no escopo de LAN esa service, entendeu?  
   
 

### 00:30:03

   
**André Paz:** Então é a galera que conhece do domínio conversando entre eles ali no dia a dia das dos mesmos problemas que eles estão lidando, reduzem em complexidade cognitiva realmente se a gente consegue fazer essa mudança. Mas aqui a gente tá trabalhando a proposta do é e eu tenho minhas dúvidas também, mas enfim. E aqui a gente tá trabalhando a proposta de o hub de reestruturações, como tá tá chamado no desenho, o componente então de reestruturações, ele fica sobre o domínio de collections. Ele anda um pouco em linha com aquela conversa que a gente precisa resolver, que é collections é uma tribe que só lida com inadins. E aí foi legal, eu mandei para vocês até no no chat ali, Aurélio e e Naula ali, eu tava carregando o contexto no Gemini e ele fez essa separação dos dos cenários. ele começou a me fazer perguntas sobre ali e ele fez a a separação. A gente tá basicamente decidindo se a gente quebra o escopo das tribes por life cycle do  
**Aurelio Saraiva:** M.  
**André Paz:** cliente. Então, a depender ali do do ciclo de vida dele, tem uma tribe que cuida disso ou a gente tá quebrando ele. Como é que foi o outro nome que ele deu que agora até esqueci? Eu mandei o o esquema para vocês, esqueci o  
**Manoel Jose De Freitas Neto:** as plataform, né?  
   
 

### 00:31:14

   
**André Paz:** nome capacidades. Ele usou o termo de capacidades. A outra é, a gente tem tribes gerindo capacidades. Então, basicamente é uma tribe que lida com a atendimento ao cliente unificado, que era era mais próximo inclusive de uma visão que existia. antes ali, mas não é exatamente a mesma. E a gente tem Lending as a service como plataforma de serviços financeiros, concentrada no trabalho de serviços financeiros e não tendo que lidar diretamente com o relacionamento com o cliente.  
**Ana Lucia:** É,  
**André Paz:** É a discussão  
**Ana Lucia:** eu eu só acho que a gente tem que tomar cuidado para não cair na famosa lei de Conway e aí a gente se limitar pela nossa estrutura para tomar uma decisão de arquitetura, nem que a gente altere a nossa estrutura pra gente se adaptar à arquitetura que faz sentido. Na minha cabeça, não sei. Eh, o hub de reestruturação e o negotiation platformas inerentes, independente do status do contrato. Stad implant, está inadir. Eh,  
**André Paz:** M.  
**Ana Lucia:** e aí eu tenho canais de distribuição dessas renegociações. Quando o cliente na Gimplente recupera, é o que tem hoje, né? Assim, e não sei se isso vai mudar, tá? O recupera é um sistema de cobrança, não é um sistema de negociação. A negociação que acontece no recupera é um efeito colateral de uma cobrança.  
   
 

### 00:33:01

   
**Ana Lucia:** Quando a gente fala de adimplentes, a gente não tá cobrando o cliente. A gente tá fazendo uma renegociação de algo que não é uma cobrança ainda, é um fluxo de pagamento. Uma coisa é fluxo de pagamento, outra coisa é cobrança. Cobrança cliente não adimplente, fluxo de pagamento, cliente adimplente. E aí pode ser que eu tenha dois dois frontes. Não tô dizendo que é o mundo ideal, mas assim, eu posso ter isso conectando com recupere, eu tenho que ter essas abstrações no meio, porque Negociation Platform não tem que conhecer recupera. Negociation Platform não tem que conhecer qualquer outra coisa, Green Care na minha cabeça, não tem que conhecer nada, ele tem que ser abstrato a canal de comunicação e a gente adapta pro canal aquilo que faz sentido ser levado para aquele canal, né? Agora, qual é o time que vai desenvolver?  
**Aurelio Saraiva:** Yeah.  
**Ana Lucia:** é um segundo ponto que a gente discute depois, entendeu?  
**André Paz:** Mas então, a solução ela é um ponto que eu acho que ela tá mais direcionado na Lu. Tem pontos ali e tal. Aurélio levantou então ali algumas sugestões de coisas que a gente poderia estar mudando, mas a questão aqui é mais realmente o escopo, porque o que que acontece?  
   
 

### 00:34:12

   
**André Paz:** Tudo bem, a gente pode falar que vai cair em times diferentes, só que o que que tá acontecendo a depender do desenho? Eh, tão caindo em times diferentes, de tribos diferentes, certo? E aí, o que que é o ponto? O que que é a proposta aqui? É o escopo de concentra e trabalha com multicanal. É uma responsabilidade que ela já existe, já tá existindo em Collections hoje ali. Collections já tá lidando com o Multicanal, Collections já tá lidando com o Recupera e tá tendo que lidar com o app, tá tendo que lidar com, enfim, ali a a vai ter tem o atendimento, WhatsApp, etc. Já é um domínio conhecido de collections. A partir do momento que a gente fala que collections não atende os adimplentes, o que que acontece? Boa parte desse conhecimento, ele também precisa existir dentro da tribe de landing as a service, porque ela tá lidando com o resto do atendimento ao cliente e a gente tá tendo que duplicar o nível de conhecimento nas duas tribes. E aí a gente tem um problema que é features novas, manutenções, modificações, alterações que a gente precise fazer no nossos nas nossas estruturas, elas impactam o escopo de duas tribos. Porque tem uma tribo que lida com parte dos canais que lidam, que que interagem com os clientes e tem uma tribo que lida com o resto.  
   
 

### 00:35:26

   
**André Paz:** E aí as duas tribos precisam se alinhar pra gente não dar uma experiência fragmentada pro cliente.  
**Ana Lucia:** Deixa eu mandar o nome da tribo de negociation e repossession.  
**André Paz:** Então,  
**Ana Lucia:** Pronto.  
**André Paz:** o nome tá esquisito,  
**Aurelio Saraiva:** M.  
**Ana Lucia:** Ah.  
**André Paz:** mas essa essa é a proposta, tá? Essa é a questão. E aí esse é o desenho que a gente, inclusive conversando na segunda-feira, é o que a gente acha que faz mais sentido, tá? Na verdade, reestruturações passa a ser um escopo de collections, que na verdade lida com os canais de atendimento ao cliente. E aí a gente tem uma divisão em que esse relacionamento com o cliente e essa parte toda de negociações, seja ela nova, CCB ou etc, é uma coisa que o componente, a collections conhece, lida, foca então na experiência completa do cliente, tem autonomia para tomar todas as decisões e trabalhar com todas essas essas frentes, certo? E a gente deixa landing esa aerfice focado no trabalho de financeiro, certo? que é prover o suporte para tudo isso acontecer e depois fazer o o Babá ali de gestão do empréstimo. M.  
**Aurelio Saraiva:** Eh Eh, eu acho que até até para para analô, né? Eh, eu acho que aqui talvez entre um ponto um pouco do de alguns assuntos que a gente vem falando sobre plataforma, reestruturação, né?  
   
 

### 00:37:00

   
**Aurelio Saraiva:** Eh, e tudo mais, que parece que hub de reestruturação é um business component, é um business platform, ele deveria ser eh funcionário de forma agnóstica, com todas as regras de cobrança, independente se é inadiplente ou adiplente, né? Eh, ele proveia o recurso a feature, né? Eh, e por exemplo, o time de collection aqui, né, ou sei lá, qualquer outro time, ele tá fazendo uso desse desses componentes e disponibilizando nos canais, né? Aí tá disponibilizando no mobile, disponibilizando, sei lá, no greenc, no recupera, né? Mas eu tenho um time, né, responsável, talvez eh pela regra de forma centralizada, aquele time só tá utilizando, né? Ou seja, eu abstraio essa complexidade aqui, né? Eh, não sei, é uma coisa que talvez vale uma uma reflexão, uma discussão, né? Porque aí quem sabe a gente consegue tirar esse problema aqui de que, ah, vamos colocar o negócio recupera por causa de base de conhecimento de geração, mas talvez o time de collection só deveria conectar as pontas com os canais, né? É isso. Eu, gente, eu preciso vou ir para outra.  
   
 

### 00:38:08

   
**Aurelio Saraiva:** Só queria deixar esse final.  
**Ana Lucia:** É,  
**André Paz:** Não.  
**Ana Lucia:** na Sim,  
**Alexandre Santos:** Tô refletindo  
**Ana Lucia:** eu também preciso. Para mim tem um subdomínio, domínio, sei lá, alguma coisa ali que é negociação. O hub de reestruturação, ele não é só para negociação, né? Quando eu tiver falando de um top,  
**André Paz:** Topup não é uma negociação.  
**Ana Lucia:** é uma reestruturação, mas não é uma negociação, né?  
**André Paz:** A gente tá negociando com o cliente um aumento do LTV dele. Uma outra coisa que fica interessante quando a gente centraliza isso no na tribo de negociações, então, né, vamos dar um nome diferente para não não conflitar tanto assim, é que a gente centraliza inclusive a possibilidade de fazer ofertas combinadas. A gente pode ter durante uma negociação com o cliente que ele que ele ele entra em contato com a gente para fazer qualquer coisa, a gente tem a possibilidade de fazer ofertas para ele que levem em consideração a entrega de um troco para ele, porque tá tudo centralizado num componente que tá sendo gerido e é conhecido por todo esse pessoal. A gente não precisa ter eh os topups como ofertas dedicadas de mero aumento de LTV. Vamos simplesmente botar mais dinheiro na na mão do cliente.  
   
 

### 00:39:31

   
**Ana Lucia:** Não.  
**André Paz:** Vamos botar mais dinheiro na mão do cliente, fazendo junto uma alteração da estrutura do contrato dele, modificando o plano de parcelas dele e colocando tudo. Por isso que o componente é centralizado e ele faz tudo. Então assim, nessa nessa proposta tá faltando nesse desenho aí realmente as esteiras das BiS. As esteiras das BIUS, elas são como canais de oferta de aumento de de ticket só,  
**Ana Lucia:** Não  
**André Paz:** mas tá tudo centralizado num lugar onde a gente pode fazer ofertas mais complexas.  
**Ana Lucia:** necessariamente.  
**André Paz:** E essa mesma capacidade pode ser pode ser disponibilizada depois paraas BIOS, elas também podem trabalhar a mesma coisa. Eh,  
**Ana Lucia:** Não necessariamente, tá? Esse, por exemplo,  
**André Paz:** ofertas  
**Ana Lucia:** consignado faz renegociação na jornada hoje. Então,  
**André Paz:** Sim.  
**Ana Lucia:** é, beleza, entendi. Eu acho que o ponto que tá deixando a coisa confusa é que a gente criou em engenharia uma quebra que existe em negócio, que é CX e Collections. E a gente tem uma tribo chamado Collections. E collections é cobrança de inadimplantes.  
**André Paz:** Угу.  
**Ana Lucia:** que a gente tem uma questão de definição de nomenclatura que eu acho que a gente nos próximos dias conversa um pouco mais e etc. Mas tá claro que a gente o o subdomínio que a gente tem que trabalhar é de negociação, independente do tipo da negociação.  
   
 

### 00:40:57

   
**Ana Lucia:** A gente tem um time embora dentro da tribe de collections, que é o problema, o nome da tribe chamada negotiation, certo? Então na minha cabeça é OK, sabe? time de negociation ficar responsável por isso e aí no paralelo a gente vai entendendo se a gente deveria renomear tribe e mexer a tribo para dentro de las enfim, não sei. A gente vai falando.  
**André Paz:** Beleza. Eu só tô confuso aqui. O que que a gente faz então de próximos passos?  
**Ana Lucia:** Em termos do quê? Ó, sexta-feira eu vou tomar uma agenda sobre esse negócio para tentar fechar eh um material, porque a gente não fechou. Eu vou pegar esse seu material.  
**André Paz:** Угуm.  
**Ana Lucia:** Passa, me manda o material, por favor. Vou trocar assim aqui com você e com Aurélio que eu vou transpor tudo isso meio que a gente falou para uma ideia técnica, mas não tão profunda, para que pessoas não técnicas entendam o que estamos falando. e a gente fecha e a gente vai levar a iniciativa em si, ela ainda não está priorizada para ser iniciada, mas a gente vai discutir isso em breve também, beleza?  
**André Paz:** Tá beleza. Vou juntar o material. Então eu mando naquele naquele papo que tem você  
**Ana Lucia:** Tá bom.  
**André Paz:** Aurélio.  
   
 

### 00:42:37

   
**Ana Lucia:** Aí eu vou fazer o rabisco alto nível e a gente põe lá no material. Negativação continua na tribo de negociação de  
**André Paz:** Beleza.  
**Ana Lucia:** collection.  
**André Paz:** ativação  
**Alexandre Santos:** Tá vendo de vocês?  
**Manoel Jose De Freitas Neto:** É,  
**André Paz:** colégos.  
**Manoel Jose De Freitas Neto:** é que eu acho que precisa, às vezes a gente precisa entender também aqui e o antes de fazer a reestruturação, a gente precisa ter algumas regras de negativação, né?  
**André Paz:** Não, na reestruturação não.  
**Manoel Jose De Freitas Neto:** Não tinha,  
**André Paz:** Eventualmente pode acontecer de um evento de reestruturação  
**Manoel Jose De Freitas Neto:** velho. M.  
**Douglas Oliveira Apolinario:** M.  
**André Paz:** concluída, eh precisar trigar um componente dentro de collections. Nesse desenho ali, como a gente condensou tudo no negotiation platform, tá certo? Eh,  
**Alexandre Santos:** Mas eu  
**André Paz:** negativ pl eventualmente consome o evento e remove a  
**Alexandre Santos:** já Mas isso já acontece hoje,  
**André Paz:** negativação.  
**Alexandre Santos:** né? O cara tá negativado, ele faz uma uma renegociação,  
**Douglas Oliveira Apolinario:** Já.  
**Alexandre Santos:** a gente já tira a negativação dele, porque ele volta ficar de implente,  
**André Paz:** Isso,  
**Alexandre Santos:** né?  
**Manoel Jose De Freitas Neto:** É, era, era essa parada aí mesmo.  
   
 

### 00:43:43

   
**André Paz:** isso  
**Manoel Jose De Freitas Neto:** Era essa parada aí mesmo. tava tava meio  
**Alexandre Santos:** Quando  
**André Paz:** teoricamente é em negotiations platformar  
**Manoel Jose De Freitas Neto:** confuso.  
**Douglas Oliveira Apolinario:** É no negociation hoje.  
**André Paz:** traduzindo mais.  
**Douglas Oliveira Apolinario:** É no negociation. negocie  
**Alexandre Santos:** é, vamos propagar esse esse nome e começar a tratar com  
**Douglas Oliveira Apolinario:** só  
**Alexandre Santos:** isso.  
**Manoel Jose De Freitas Neto:** Aí só uma coisa, vocês vão criar uma, vocês vão criar outro projeto,  
**André Paz:** Yeah.  
**Alexandre Santos:** Não, só vai renomear o o projeto.  
**Douglas Oliveira Apolinario:** vai ter que vai só renomear e manter tudo.  
**Manoel Jose De Freitas Neto:** tá?  
**Alexandre Santos:** Só renomear.  
**Douglas Oliveira Apolinario:** Ah, então beleza.  
**Manoel Jose De Freitas Neto:** Vai.  
**Douglas Oliveira Apolinario:** Porque se fosse se fosse fazer de cabo a rabo ia dar um pronto.  
**André Paz:** Para fazer de novo agora.  
**Alexandre Santos:** Não,  
**André Paz:** Inclusive, tem que pedir bênção pro Aurélio e pro Zanão.  
**Douglas Oliveira Apolinario:** Eh Ja.  
**Alexandre Santos:** é isso aí.  
**Manoel Jose De Freitas Neto:** Ah, caraca.  
**Alexandre Santos:** É,  
**Manoel Jose De Freitas Neto:** O o aí aí se eu fosse criar outro projeto, eu ia eu já ia falar aqui, mano.  
**Alexandre Santos:** deixa eu só,  
**Manoel Jose De Freitas Neto:** Ah, fala fala aí,  
**Alexandre Santos:** deixa eu só parar a  
**Manoel Jose De Freitas Neto:** fala  
   
 

### A transcrição foi encerrada após 00:44:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr