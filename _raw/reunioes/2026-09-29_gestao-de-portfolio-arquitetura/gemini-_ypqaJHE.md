# **ð Observações**  

 set. 29, 2026

## **Gestão de Portfólio - Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Gestão de Portfólio - Arquitetura](https://calendar.google.com/calendar/event?eid=MmVoN2M2dW9rc284NWh2bXVzb3VzdHN0MWYgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?usp=drive_web&tab=t.zg0484ilieq8) 

  
  

### **Resumo**

Apresentação da gestão de portfólio e definição da arquitetura ideal com Decision Hub.  
  
**Arquitetura de Gestão de Portfólio**  
Estruturação da arquitetura em camadas de dados, inteligência e apresentação. Foco no modelo ideal de longo prazo sem restrições atuais.  
  
**Decisão e Canais de Comunicação**  
Centralização da oferta no Decision Hub para voz única do cliente. Separação entre decisão de negócio e canais de distribuição.

  
  

### **Decisões**

## **Alinhada**

  - **Liderança de negócio da gestão de portfólio** Ficou definido que Zandoná assumirá a liderança de negócio responsável por comandar a gestão de portfólio na Creditas.
  - **Adopção de arquitetura ideal de longo prazo** O grupo alinhou que a modelagem arquitetural deve ser desenhada a partir de um cenário ideal de longo prazo, sem se prender inicialmente a limitações técnicas atuais ou atalhos de MVP.
  - **Foco das discussões nas camadas três e quatro** Ficou estabelecido que o foco das próximas conversas da semana deve concentrar-se nas camadas três e quatro do desenho de arquitetura.
  - **Remoção de elementos marcados no diagrama** Ficou acordado a remoção dos elementos pintados de verde no diagrama atual, referentes ao primeiro caso de uso.

  
  

### **Próximas etapas**

  - \[Felipe Dias\] Revisar Materiais: Ler os documentos compartilhados no canal da equipe para compreender o contexto da gestão de portfólio.
  - \[Aurelio Saraiva\] Atualizar Arquitetura: Incorporar as sugestões discutidas na reunião, incluindo MDM, CDP e a estrutura de gatilhos, ao desenho arquitetural.
  - \[Thiago Goncalves\] Alinhar Estratégias: Conversar com a equipe de IA Factory para garantir a convergência das estratégias de portfólio com a visão de futuro desenhada.
  - \[O grupo\] Avaliar Desenho: Revisar o desenho da arquitetura e sugerir adições conceituais ou ajustes necessários para a solução de longo prazo.
  - \[Ana Lucia, Aurelio Saraiva\] Atualizar desenho: Atualizar o desenho do Decision Hub, removendo gatilhos internos, esclarecendo o output da camada e ajustando as camadas 3 e 4 conforme discutido.
  - \[Aurelio Saraiva\] Remover elementos: Remover do desenho os elementos pintados de verde que se referiam ao primeiro caso de uso, pois o projeto não avançou.
  - \[Ana Lucia\] Adicionar participante: Adicionar Felipe Dias às próximas agendas de reunião para garantir o alinhamento da equipe.
  - \[The group\] Comparecer reuniões: Garantir o comparecimento de todos nas próximas reuniões para manter o progresso do projeto.

  
  

### **Detalhes**

  - **Visão Geral da Gestão de Portfólio na Creditas**: Ana Lucia apresenta o problema de negócios relacionado à gestão de portfólio, destacando que atualmente a empresa realiza apenas a originação e, em seguida, oferece apenas top-ups (upsell) ou fluxo de cobrança ([00:05:26](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.7u28p6lv3d21)). Uma nova liderança do lado de negócio, assumida por Zandoná, comandará a gestão de portfólio para aprimorar o perfil do cliente, cross-sell, renegociações e cobranças ([00:06:32](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.edybi3i10ud2)).
  - **Camadas da Arquitetura de Alto Nível**: A arquitetura proposta para a gestão de portfólio é estruturada em três camadas principais: camada de dados, camada de inteligência e camada de apresentação para entrega da próxima melhor ação via aplicativo, e-mail, SMS ou WhatsApp ([00:07:43](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.hgv5kw1cc5hp)). A camada de dados abrange entidades como pessoas, ativos, empréstimos e novas categorias de controle para negociações e interações ([00:09:09](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.ynbzuv15zh1)). Thiago Goncalves e Ana Lucia reforçam que o objetivo é fornecer contexto para contactar clientes no momento correto para recuperação de crédito, top-ups e cross-sells ([00:10:23](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.8vhnu2tho2me)).
  - **Visão 360 do Cliente e Camada de Inteligência**: Aurelio Saraiva explica que a visão 360 do cliente combina MDM e CDP de forma independente das frentes de portfólio. A camada de inteligência executa modelos preditivos sobre propensão de pagamento e scores, alimentando o Decision Hub, que consome esses dados e predições para acionar ações como novos produtos, descontos ou trocas de parcelas ([00:11:46](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.q8hjnqb9tg3b)).
  - **Visão de Longo Prazo versus Restrições Atuais**: Aurelio e Ana Lucia enfatizam que o foco deve ser o modelo arquitetural ideal de longo prazo, desconsiderando limitações técnicas imediatas ([00:14:11](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.hqmyktasm8xb)) ([00:17:22](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.g8ttpy5vxu0r)). Caio Quini conecta a discussão a um estudo de otimização de valor presente líquido conduzido com a equipe de Karina e André, utilizando dados e modelos para tomada de decisão sobre descontos, o que se encaixa no Decision Hub ([00:15:07](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.m320u6yi16u7)). Ana Lucia e Thiago Goncalves concordam que o grupo deve definir o cenário ideal antes de mapear a realidade atual ([00:17:22](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.g8ttpy5vxu0r)).
  - **Escalabilidade e Abstração de Ferramentas Atuais**: Thiago discute a estruturação de eventos de negócio no CDP e a integração com a fábrica de inteligência artificial de portfólio ([00:18:43](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.yzjnxscctqtp)). Aurelio alerta contra o apego a casos de uso isolados que não escalam, defendendo uma arquitetura em que novos casos de uso possam ser lançados em até uma semana ([00:21:07](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.ai5s2zptb34n)). Felipe Dias menciona componentes existentes como Feature Platform e Loan Bricks Postgres API, enquanto Thiago insiste em abstrair as ferramentas e custos atuais para pensar como uma startup que constrói uma solução escalável globalmente ([00:22:01](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.mccllkzac8bl)) ([00:26:16](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.5lcqx4eh7k3j)).
  - **Atualizações de Dados e Mecanismos de Gatilhos**: Ana Lucia e Aurelio debatem a necessidade de dados em tempo quase real, propondo um lote diário que processa a base interna juntamente com gatilhos para eventos como pagamentos de clientes ou atualizações externas de birôs ([00:28:13](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.t5khjy25j1hp)). Esses gatilhos atualizam os dados internos e reprocessam o Decision Hub, evitando situações constrangedoras, como cobrar um cliente que acabou de quitar uma dívida ([00:30:24](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.ydzf8t2f0gzp)).
  - **Regras de Conflito e Tratamento de Múltiplos Gatilhos**: Thiago e Caio discutem regras de conflito para assegurar uma comunicação única e gerenciar gatilhos como pagamentos ou marcações de endividamento via Open Finance ([00:32:42](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.804o7l5zvso7)). Felipe questiona como lidar com múltiplos gatilhos, e Thiago propõe uma solução combinando um modelo em lote diário com atualizações em tempo quase real ou regras rígidas, como o pagamento interrompendo ligações de cobrança ([00:35:05](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.ve0obum3hfsa)). Felipe também introduz conceitos de topologia de dados com encadeamento de eventos ([00:38:54](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.mtzfs6hvm3r3)).
  - **Definição de Output e Voz Única para o Cliente**: Ana Lucia aponta incertezas sobre o formato do output e a distribuição por canais para manter a voz única do cliente e evitar o envio simultâneo de mensagens desconexas ([00:41:09](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.e9iun62ho68l)) ([00:46:59](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.ktqksgskpc60)). Aurelio e Thiago debatem se a seleção de canais pertence ao Decision Hub ou a uma camada inferior ([00:42:17](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.bsza41oadw9b)). Ana Lucia argumenta enfaticamente, citando o caso de mercado da Pega, que um Decision Hub centralizado deve determinar a oferta única para impedir que diferentes áreas realizem disparos desorganizados ([00:46:59](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.ktqksgskpc60)).
  - **Separação entre Decisões de Negócio e Canais de Distribuição**: Aurelio e Thiago refinam o modelo arquitetural separando a validade da oferta de negócio das regras de distribuição por canal, enquanto Thiago destaca que o Decision Hub deve alinhar-se aos objetivos internos da Creditas, como otimização de margem de curto prazo ([00:49:04](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.wgr71i5oh1f2)). Ana Lucia e Thiago concordam que o Decision Hub define a oferta principal, cabendo à camada de comunicação a personalização da abordagem e a otimização de taxas de contato e horários ([00:52:53](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.5qt7xgtrnyo6)).
  - **Personalização na Camada de Comunicação**: Thiago detalha que a camada de comunicação é responsável pela personalização da abordagem (tom, contexto local) e pela definição de canais e horários para maximizar a taxa de sucesso de contato, complementando a decisão de oferta realizada pelo Decision Hub ([00:54:03](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.uy034h3ozbrv)).
  - **Próximos Passos e Alinhamento de Agendas**: Ana Lucia estabelece como próximos passos a participação de todas as pessoas nas agendas futuras para evitar retrocessos antes da apresentação ao Sérgio na semana seguinte. Aurelio compromete-se a atualizar o diagrama arquitetural com os pontos discutidos, e Ana Lucia coordenará a inclusão de participantes nas reuniões pertinentes ([00:56:34](https://docs.google.com/document/d/1mLv_7wdolGOnZt-NNg9QbJahunOTA_bz4sh_ypqaJHE/edit?ouid=108913238464406425154#heading=h.z5q26wyb6cnt)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=RBY9d6U3cdPHO-nfpJamDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 29, 2026

## **Gestão de Portfólio - Arquitetura - Transcrição**

### **00:00:50**

  

**Ana Lucia:** Oi, Felipe, tudo bom?

**Felipe Dias:** Bem, você tá tomando café da

**Ana Lucia:** Tudo bem?

**Felipe Dias:** tarde,

**Ana Lucia:** Bom, você tá por dentro dessa conversa ou caiu de paraquedas?

**Felipe Dias:** mais ou menos, porque eu tive uma com se for a mesma coisa, eu tenho ideia do que que é.

**Aurelio Saraiva:** É, gente.

**Felipe Dias:** E aí,

**Ana Lucia:** E aí,

**Felipe Dias:** beleza?

**Ana Lucia:** tudo bom? Deve ter a ver com o que o Caio te falou. Deixa ele chegar que a gente descobre aí, ó. Fala, cai três vezes, ele apareceu.

**Caio Quini:** Pô, é a segunda vez hoje que me falaram isso. Já tô sendo sumonado de reunião em reunião. Bom dia.

**Aurelio Saraiva:** Bom dia.

**Felipe Dias:** Bom dia. Batalha.

**Caio Quini:** Ah, boa tarde, né, F? É, boa tarde. A Aurélio também, né, Aurélio? Você também tá perto do filha.

**Aurelio Saraiva:** Boa tarde. Quase boa noite.

**Felipe Dias:** É, eu sempre dou bom dia. Boa tarde. Tá. Boa noite, galera.

  
  

### **00:02:00**

  

**Ana Lucia:** Fala. Oi, né?

**Caio Quini:** É, né?

**Ana Lucia:** Mais fácil.

**Caio Quini:** E aí,

**Ana Lucia:** Oi,

**Caio Quini:** galera,

**Ana Lucia:** gente. Tudo bom?

**Caio Quini:** você tá em Santos,

**Aurelio Saraiva:** Oi gente,

**Caio Quini:** né,

**Aurelio Saraiva:** tudo bom?

**Caio Quini:** Lu?

**Ana Lucia:** E aí? Uhum.

**Caio Quini:** Você tá em Santos, né, Lu?

**Ana Lucia:** Tô tô em Santos só aqui com o meu cloud fazendo conta de crio. Minha vida é só essa, gente. Impressionante.

**Caio Quini:** Ponta de cri

**Felipe Dias:** A gente chama de Crevitas.

**Aurelio Saraiva:** M.

**Ana Lucia:** Deus me livre.

**Caio Quini:** essa essa essa tradição é sua, cara.

**Felipe Dias:** Não,

**Caio Quini:** Sei aqui.

**Felipe Dias:** não é minha. Não é minha. Mas assim, aqui na Espanha Oré pode falar melhor que eu, mas aqui tem itens e entrou cantas coisas. Vira e mexe tem itens aqui. Eu tava na França, aí tinha o carro de segurança lá, Securitas. Ja. É uma empresa de segurança espanhola, entendeu? P até aqui, mano.

  
  

### **00:03:03**

  

**Aurelio Saraiva:** Não. Eh, aqui a gente já matou esse negócio, gente. Assim, se aparecer algum projeto com it no final, não vai para prod.

**Ana Lucia:** É um wifi do Aurélio.

**Aurelio Saraiva:** É, é literalmente o if meu mesmo.

**Ana Lucia:** Um do Aurelo.

**Caio Quini:** Caramba.

**Rodrigo Silva De Carvalho:** Olá,

**Caio Quini:** Aí a galera fica pensando, né, pô, que que será que o Distinguish usa para selecionar os projetos que vão para produção e os que não vão, né? Deve ser uma técnica muito rebuscada. É,

**Aurelio Saraiva:** É só botar um nome decente que vai para Prod.

**Caio Quini:** é isso. Não tem erro.

**Rodrigo Silva De Carvalho:** bom dia. Ja.

**Aurelio Saraiva:** Bom dia,

**Ana Lucia:** Bom dia,

**Aurelio Saraiva:** Rodrigo.

**Caio Quini:** E aí,

**Ana Lucia:** tudo bom?

**Caio Quini:** Rodrigo? M.

**Ana Lucia:** Eh, dá mais um minutinho, ver se a também vai entrar. Eu acho que dá pra gente começando aí. Não sei o que que eu pensei, Aurélio, vê se você concorda. Eu dei uma evoluída no desenho, aí você deu uma evoluída.

  
  

### **00:04:01**

  

**Felipe Dias:** M.

**Ana Lucia:** talvez a gente abrir a sua versão, que eu acho que é a última, pra gente ir repassando aqui. A gente também começando a aterrizar o Felipe,eh, porque ainda tenho dúvidas, olhando no desenha, como que a gente define participação de temas como MDM, CDP e outras coisas naquele desenho e que eu acho que provavelmente deve surgir como pergunta lá na nossa agenda depois, sabe?

**Aurelio Saraiva:** OK, eu vou compartilhar minha tela então aqui. Anavai esperar mais alum mais alguém?

**Ana Lucia:** Ah, vamos começando, gente, porque senão Oh.

**Aurelio Saraiva:** Tá? Eh, bom, eu tenho esse desenho aqui, tá? Ele é um pouco do que o Caio tinha feito ali, um pouco do que a Lulu fez e juntando todas as outras informações de acreditas também aí que eu fui consolidando aqui, tá? Eh, eu acho que assim, se mantém ainda dentro de algumas de alguns grupos que a gente tinha comentado, tá? Eh, e aí eu acho que um ponto aqui é a gente tem um grande grupo aqui de estruturas, né, de Não sei, o o Felipetá aterrizado já na no tema.

  
  

### **00:05:26**

  

**Thiago Goncalves:** Cheguei,

**Ana Lucia:** Eu acho que vale a gente dar uma geral assim só pro Felipe,

**Felipe Dias:** Uhum.

**Thiago Goncalves:** cheguei na hora certa,

**Ana Lucia:** talvez.

**Thiago Goncalves:** porque eu ia pedir isso porque eu falei, eu coloquei o Felipena reunião, mas eu não tive tempo de falar com ele e explicar um pouco.

**Ana Lucia:** Caio.

**Felipe Dias:** O,

**Aurelio Saraiva:** Tá,

**Felipe Dias:** o adiantou algumas coisas só,

**Aurelio Saraiva:** tá.

**Felipe Dias:** mas assim, o que o adiantou basicamente que a gente conversou foi tipo assim, um tabelão de decisão. É isso que eu tenso, tá?

**Aurelio Saraiva:** Tabelão de decisão. Muito, é muito boa a simplificação. Ana,você quer dar overview aí de negócio do que que é isso esse tema?

**Ana Lucia:** Então, vamos lá. Eh, a gente vem discutindo em alguns fóruns, Felipe,uma questão de como a gente cuida melhor do nosso portfólio. Vou tentar fazer um resumo dessa forma. Então, hoje a gente basicamente tem uma inteligência para fazer proposta de um portfólio,de uma originação pro cliente. E basicamente depois disso, as únicas coisas que a gente oferta para esse cliente é um topup, que é uma upsel, ou a gente vê que esse cliente não pagou uma conta nossa aqui e a gente faz um fluxo de cobrança.

  
  

### **00:06:32**

  

**Ana Lucia:** Então a gente entende que tem uma oportunidade enorme que a gente tá perdendo se a gente tivesse uma melhor gestão de portfólio na Creditas, né? Essa melhor gestão de portfólio, ela tem a ver com uma estruturação do ponto de vista de negócio que tem sido debatido. Tem um nome de uma pessoa do lado de negócio que vai ficar responsável por comandar a gestão de portfólio na Creditas que vai ser usando oná, tá? Isso foi definido recentemente. Eh, e aí tem um tiudo nosso aqui que é entender tecnicamente quando a gente fala de uma arquitetura que permita a gente ter uma melhor gestão do portfólio, ou seja, a gente entender o perfil do cliente, o perfil da garantia, se esse é o momento de eu ofertar um crossell para esse cliente, se esse é o momento de eu ofertar uma renegociação antes que ele fique na implant ou se ele já tá inad, eu tenho que fazer uma cobrança. ou se a cobrança dele já tá avançada, eu preciso negativar, ou se eu já negativei, tenho que iniciar um fluxo de retomada.

  
  

### **00:07:43**

  

**Ana Lucia:** Basicamente entender o que tá acontecendo com aquela pessoa, com aquela garantia, com aquele empréstimo e várias outras coisas e propor produtos para esse cliente, tá? Esses produtos podem ser de cobrança, de negociação, pode ser crossell, pode ser várias coisas. Então, eu te adicionei num canal, eu acho. Deixa eu confirmar se eu te adicionei,

**Felipe Dias:** Adiciona assim.

**Ana Lucia:** né? Lá tem alguns materiais com essas discussões. Recomendo depois você dá uma lida para você aterrizar, mas o que que a gente já definiu em alto nível que a gente precisa quando a gente fala de uma arquitetura, de uma gestão de portfólio, para onde a gente quer ir? A gente precisa de uma camada de dados, a gente precisa de uma camada de inteligência e a gente precisa de uma camada de apresentação, basicamente, tá? Então, que que é essa camada de apresentação? O que que o cliente vai ver no app? O que que eu vou mandar por e-mail para esse cliente ou SMS ou numa interação no WhatsApp? Então, essas decisões que a gente vai tomar, que tá chamando de next, next best, action, né, que a gente tá falando, próximo melhor ação para esse cliente, a gente precisa entregar isso em canais, né, em alguma coisa ali pro cliente.

  
  

### **00:09:09**

  

**Ana Lucia:** Eh, então, em linhas gerais, é isso. A gente começou a ali por cima, né, a discussão a parte de dados. O que a gente chegou até agora, se puder subir aí, Auréli, a gente tá tentando trazer uma questão de que existem dados cadastrais, existem dados enriquecidos que vem de birô e afins, e existem dados calculados. E a gente tá tentando trazer as nomenclaturas nossas mesmo aqui para aterrizar, né? Então, persons, assets, loans e categorias novas que hoje não existem, mas que a gente entende que seria importante criar, que seria de negociação, a gente ter tracking de todas as negociações. Hoje a gente não tem interactions, que são todas as interações com o cliente, tá? E aí a gente precisa começar a aterrizar um pouco mais daí para baixo, eu acho.

**Aurelio Saraiva:** Eu

**Felipe Dias:** Uma dúvida que eu tenho na essa interação com o cliente, ela vai ser por feita por algum agente conversacional ou vai ser uma uma pessoa que vai entrar em contato?

**Aurelio Saraiva:** acho que seria independente, tá Felipenesse momento, né? Eh, de certa forma eu tenho que tá com os dados estruturados, processados, né, e com as informações organizadas,

  
  

### **00:10:23**

  

**Felipe Dias:** Uhum.

**Aurelio Saraiva:** né?

**Felipe Dias:** Uhum.

**Aurelio Saraiva:** Eh,

**Felipe Dias:** Amen.

**Aurelio Saraiva:** e aí como eu vou distribuir isso pro cliente, né, se é pro agente interface consultor, né, eh, seria um filtro na camada de apresentação ali, né, tá?

**Thiago Goncalves:** Só recapitular aqui também um um ponto de entendimento. É, o objetivo da plataforma é conseguir falar eh eh é trazer quem deve ser contactado, qual é o motivo e enfim. Então, entendo aqui que um dos objetivos é conseguir trazer todo o contexto necessário pra gente eh contactar o cliente no momento correto para melhor gestão do portfólio como todo, seja tanto recuperação de crédito quanto também top e coisas do tipo e

**Ana Lucia:** tudo,

**Thiago Goncalves:** negociação,

**Aurelio Saraiva:** Eh

**Ana Lucia:** inclusive ofertar crossell, inclusive ofertar outras coisas pro cliente.

**Thiago Goncalves:** certo? Угуm.

**Ana Lucia:** é entender neste momento o que que eu devo ofertar pro cliente.

**Aurelio Saraiva:** É isso. E e por isso que assim eu até tinha comentado em outro ponto ali que essa parte de cima aqui, né, que é dados de visão 360 do cliente, né, que é um mix de tudo que a gente já tem hoje, MDM, né, CDP e tudo mais, eh, tudo isso aqui é é independente de portfólio, sabe?

  
  

### **00:11:46**

  

**Aurelio Saraiva:** Isso não tem relação com essa frente de portfólio. Isso é o que a gente deveria ter de certa forma estruturado. Tudo que eu sei sobre aquele cliente, tudo que eu sei sobre aquele asset, né? Eh. E e ele de certa forma ele poderia ser ser consumido, né, por outras camadas, né, como, por exemplo, ah, eu tenho uma camada aqui, uma vez que eu tenho os dados, né, de certa forma do cliente estruturado, né, eh eu tenho uma camada de inteligência. essa Ca de inteligências aqui, né, eu tenho diversos modelos, né, de aí fazendo algum tipo de predição sobre aquele cliente, né, qual que é o score, qual que é a propensão dele pagar, qual que é a propensão dele atrasar, sei lá, coisas assim, né? Consumindo, estruturando e retroalimentando de certa forma o o a camada de visão 360, né? Para quê, né? Para que numa outra numa outra camada, esse aqui sim é a camada de inteligência, tá? que é a Decision Hub, né, que a gente deu um nome diferente aqui por enquanto,

  
  

### **00:12:47**

  

**Thiago Goncalves:** M.

**Aurelio Saraiva:** eh, que ela que basicamente vai consumir de que certa forma as predições, né, os gatilhos, as informações do da visão 360 de cliente, né, e aí sim a gente conseguir trabalhar com algum tipo de ação, ou seja, ofertando o cliente, né, uma um produto novo, um desconto, sei lá, uma opção de troca de parcela, sei lá, vou, tô, tô chutando várias coisas aqui, tá? Mas eu poderia estar ofertando o cliente no momento certo que a gente identificou aquela eh aquela oportunidade, né? E aí, beleza. Aí depois até a camada de apresentação que eu posso devolver isso de várias formas diferentes, né?

**Thiago Goncalves:** Na prática,

**Felipe Dias:** Eu

**Thiago Goncalves:** deixa só recapitular com o universo conhecido na prática. Não vou, deixa o feio, deixa o caio primeiro aí eu dou

**Felipe Dias:** não, eu só ia perguntar é como isso se conecta com o universo conhecido. Quero que você começou a falar eh que essa conhecido porque

**Thiago Goncalves:** universão.

**Felipe Dias:** a gente já tem, né, eh já teve também algumas iniciativas relacionadas à visão 360. E aí, ah, o que eu fico com dúvida, se a gente tem algum caso de uso específico já direcionando essa o uso desses dados, tipo 360, eh, porque isso eu acho que ajuda a ver o que que a gente já tem e o que falta para conseguir chegar nesse nesse objetivo, nesse caso de uso, certo?

  
  

### **00:14:11**

  

**Felipe Dias:** Eh, outra coisa que queria comentar eh falando ali da até dos modelos, né? Aí eu já tô trazendo problema aqui, mas é o que a gente não olhou muito a fundo. Eh, se a gente vai ter algum ID unificando esse contexto ali nos modelos, por exemplo, de data science, a gente tem um monte de ids ali, dependendo dependendo do modelo que você escolher, vai ser um ID diferente, né? inclusive uma chave para se relacionar com algum outro dado. Eh, e eu acho que olhando pra parte dos modelos que você tinha comentado ali, acho que essa é a parte que a gente não tem pronta ainda, tá? Mas no contexto de MDM já tem, dependendo do contexto, a gente já tem alguma coisa pronta.

**Aurelio Saraiva:** Não,

**Felipe Dias:** M.

**Aurelio Saraiva:** tranquilo. Mas eu acho, eu acho que a gente pode olhar aqui talvez para uma ótica. né, de eh qual que é o modelo arquitetura ideal,

**Thiago Goncalves:** Yeah.

**Aurelio Saraiva:** qual que é o desenho ideal que a gente deveria ter, tá? Independente da talvez das limitações que a gente tenha.

  
  

### **00:15:07**

  

**Aurelio Saraiva:** E olhamos olhamos para ele e depois a gente olha para trás e vê talvez o que que o que que eu reaproveito, o que que eu preciso modificar, né? E o que que eu tenho que criar novo, né? E aí a gente fazer as entregas, né? Mas eu eu olharia assim o que que é o nosso norte aqui em termos de arquitetura aqui para para ter esses dados sendo processados assim, não só d-1, né, mas como é que eu trato isso de certa forma quase em real time, né?

**Caio Quini:** Eh, eu eu acho que devagarinho a gente tá convergindo, né, para pro mesmo ponto aqui. E até eu tinha que dar a mão pro para Anapara falar do para conectar isso que o Aurélio tava falando com o ponto que o Anae o Zandoná trouxeram ali na nossa conversa, que eu acho que é isso que você tava falando também, foi de conectar isso com a realidade. E tem aquele ponto ali daquele estudo que a gente tá fazendo junto com o time da Karina ali, com o André, de usar alguns inputs conhecidos de de dados e até de inputs de modelos para decidir se a gente dá ou não desconto para uma pessoa baseado num sistema de otimização para otimizar o NPV.

  
  

### **00:16:18**

  

**Caio Quini:** E ali é muito parecido com assim, um caso muito simples, mais ou menos o que a gente tá discutindo aqui, né? Porque ali eu preciso olhar pro LTV, pro quanto que a pessoa já pagou, pro tamanho do contrato dela, para se ela já ficou atrasada no passado. A gente tá discutindo como que a gente coloca a informação do score de collection score lá dentro. E aí isso entra num sistema de otimização que me parece muito que cabe dentro desse quadradinho aqui de decision hub que a gente tá falando, que aí é uma regra de otimização que vai definir baseado nos inputs que a gente tá dando, qual que é a próxima ação para aquela pessoa, ainda sem falar como que essa ação vai ser feita, se vai ser uma ligação, se vai ser um agente, se vai ser uma pessoa, se vai ser um desconto, né? Mas acho que a gente tá convergindo. E eu acho que esse podia ser o nosso primeiro primeiro case. Ele é mais simples, mas ele já trata de puxar dados, puxar rodar isso periodicamente, puxar um um score de um modelo e sugerir uma uma próxima ação também, tá?

  
  

### **00:17:22**

  

**Ana Lucia:** Eh, além disso, só ponto que ia falar a Orelha acabou falando, mas eu acho que não é o momento da gente se prender no que a gente tem aqui. É o momento da gente falar o que a gente deveria ter. O quão perto ou longe estamos, a gente vai descobrir no meio do caminho. Mas só reforçando, eu acho que o ponto é onde a gente gostaria de chegar. Depois a gente volta paraa realidade. Aí a gente fala: "A realidade hoje é essa". E aí temos um caminho. E aí, como que a gente estrutura esse caminho para chegar lá, tá?

**Thiago Goncalves:** Não, eu só ia trazer aqui dois pontos. Eu concordo. Eu acho que vão ter coisas que a gente tem, vão ter coisas que são completamente novas, mas eu buscaria aqui cenário ideal de onde a gente quer chegar. E aí o que eu tava tentando entender também é essa parte de inteligência, se isso na realidade seria um, tudo bem que tem um mix de modelos, mas na prática eu também tô criando meio que audiências, né, que tem eh então é a forma da gente encaixar todo o nosso portfólio em determinadas audiências que podem ser 5, 10, 20, 30. Aí vai depender um pouco de cada coisa, que também tem outros outros cenários.

  
  

### **00:18:43**

  

**Thiago Goncalves:** Eh, independente da gente também ter, eu acho que a gente não tem um olhar intencional para as informações que estão lá. Eh, então, por exemplo, quando a gente fala mesmo de CDP e FN, todos os eventos que são criados, eu tenho um monte de coisa lá, mas também tenho um monte de lixo, como eu também tenho talvez informações incompletas pra gente conseguir criar essa visão que a gente quer, porque falta ter ali um ownership de negócio, por exemplo, eh, o produto tentando entender quais são todos os eventos que são relevantes para dentro da jornada para eu conseguir eh ter os gatilhos para disparo, por exemplo. exemplo desses modelos e e afins, né? Então, é uma é uma revisita ao que a gente tem que eu acho muito interessante pra gente até discutir, componentes que são de fato estratégicos, componentes que não são estratégicos, olhando para essa visão de futuro. Só tem um ponto aqui que eu acho que antes dessa conversa a gente precisa se incar que é com a IA factory de portfólio, porque num desenho futuro de plano tinha muita coisa aqui de maneira de certa maneira sobrepondo, tipo eh, next best call, pensar em ofertas e afins.

  
  

### **00:20:01**

  

**Thiago Goncalves:** Eles estavam tentando pensar isso também no universo agêntico. Eu acho que a gente casando também com com essa visão de futuro que eles estavam desenhando lá e e tendo alinhado também, acho que é um ponto importante ali pra gente casar as a as estratégias. Beleza? Mas ficou bom esse desenho aí, né? Confesso que ficou interessante.

**Aurelio Saraiva:** Desenho original foi do Caio, na Lu melhorou e O Claudinho aqui pegou as informações e melhorou aí em HTML, tá? Eh, mas vamos o que eu queria entender,

**Thiago Goncalves:** Amen. Угу.

**Aurelio Saraiva:** eu acho que a gente tem que casar essa parte da da IA Factory também aí, tá? Thiagoum ponto que que eu pelo menos assim, se a gente pudesse eh eu não gostaria me apegar tanto a gente fazer um use case funcionar, sabe? Porque se a gente pegar um us para funcionar hoje, a gente vai fazer funcionar. Sabe, eu vou ficar lá, a gente vai ficar lá montar um time, vai ficar dois meses e vai fazer, vai fazer ele funcionar do jeito que tá hoje aqui assim.

  
  

### **00:21:07**

  

**Aurelio Saraiva:** Só que aí quando eu for pegar o segundo user case, eu vou precisar de mais de dois meses. Quando pegar o próximo user case mais dois meses, porque assim, a gente não fez nada aqui que realmente a gente pode escalar, né? Eu acho que a gente precisa melhorar muito essa parte aqui de cima, tá? Eh, de como é que eu injeto dados novos, né? de certa forma fácil para ser consumido. Essa parte aqui tem que tá muito bem azeitada também, né? Eh, junto com Decision, decision Hubble, né? Para quê? Para que a criação de um novo um novo us case, né,

**Thiago Goncalves:** M.

**Aurelio Saraiva:** ele seja de certa forma simples, né? E não, toda vez que eu quiser um novo usate, eu preciso de um projeto novo, porque assim, se toda vez eu apresentar o projeto novo para cada user case, né, gente, a gente vai levar porrada aqui nesse nesse processo aqui, tá? Então, por isso que é legal a gente olhar pro um pouco mais pro futuro, né?

  
  

### **00:22:01**

  

**Aurelio Saraiva:** eh e ver como é que a gente organiza essa esse desenho, né, essa esse serviço de forma que seja um projetinho kick win de assim no máximo uma semana assim para colocar mus case no ovo no ar, né, coisa simples, né, que a gente possa escalar, né?

**Felipe Dias:** do ponto de vista de dados, eh, a Future Platform, ela já consegue expor o que tiver ali no analítico, então quando vai voltar eu pegar e falar assim: "Olha, essas cinco tabelas aqui desses cinco modelos pode disponibilizar no aplicação, tá? Aí a gente consegue subir o dado para testar. Eh, além da Platform, a a Lon Brick tem um componente para semelhante que é o, eu esqueci o nome, eh, do componente, mas basicamente eles põe uma API para uma instância de postes, tá? Eh, e a gente só consegue trabalhar ali com P. O Edu ele fez um teste de escalabilidade ali no nesse componente da L braks e passou no teste que ele fez, tá? Só que e ali na feature pelo menos a gente tá utilizando db,

**Thiago Goncalves:** и

  
  

### **00:23:19**

  

**Felipe Dias:** então a escala é mais trivialta. Então só tô comentando o que que a gente já tem ali para usar e o que que dá para escalar, tá? Eh,

**Thiago Goncalves:** Felipe.

**Felipe Dias:** o que tá no o que tá no em MDM também a gente consegue expor o de eu acho que é só entender aqui só, né, tipo assim o que a gente quer exp não tá muito claro assim pra gente ter esse primeiro assim.

**Thiago Goncalves:** Mas eu acho que a gente não tá procurando kick win aqui, velho. Eu acho que eu queria que você fizesse a seguinte abstração. Esquece o que existe. Não temos nenhum componente. Deleta da sua memória qualquer coisa relacionada a à nossas

**Aurelio Saraiva:** No.

**Thiago Goncalves:** plataformas e as nossas ferramentas do que a gente tem. Pensa num cenário de aula. Você tá começando uma startup hoje do zero que tem, você não tem nada, você não tem nada e a gente quer criar uma solução que vai escalar globalmente para tomar de decisão relacionada ao portfólio. T fazer esse exercício de abstração para não enviezar do ponto de vista de decisões arquiteturais baseado no que a gente tem.

  
  

### **00:24:29**

  

**Thiago Goncalves:** Eu sei que é complexo de fazer isso às vezes, porque a gente fica amarrado ao exercício que a gente tem, mas tenta pensar nisso e pensar, cara, quais são os componentes que são de fato relevantes aqui pra gente e que a gente precisa pra gente construir eh essa plataforma, tanto de uma perspectiva de dados, como a gente organiza para gerar essa visão 360 que tá ali no desenho, como também pra tomada de decisão em cima, tá? Eu só alinhando eu esse mindset, que é uma palavra que eu não gosto muito, porque eu sei que é difícil a gente fazer esse exercício de abstração e esquecer o que a gente conhece,

**Felipe Dias:** e para mim, tá? É, tô com dúvida. Eh, o falou de PQ, por isso que eu tava pensando que a gente já tem. Aí eu não sei se, tipo assim, é para repensar a arquitetura, mas assim, olhando para esse problema que a gente tem aqui, a gente tem os mesmos problemas que a gente sempre teve, mesmo se fosse para fazer uma startup. Então assim, não fugiria muito das soluções padrões que a gente já tem.

  
  

### **00:25:28**

  

**Felipe Dias:** Eh,

**Thiago Goncalves:** Tá tudo bem?

**Felipe Dias:** e aí eu eu só não sei se tipo assim, se é pra gente repensar a a arquitetura, tipo propor algo novo, eh, sei lá, de repente em cima da data brids, eh, ou se a gente vai pegar algum caso de uso para ir para esse caminho de Kwin que o Aureliocomentou. Então, tipo assim, eu tô em dúvida, tem ou não tem por Wi, sabe?

**Ana Lucia:** Esquece, quick win, não tem.

**Thiago Goncalves:** Esquece que tem que não é o falado.

**Felipe Dias:** V.

**Aurelio Saraiva:** Да.

**Ana Lucia:** A gente não tá falando de MVP, a gente não tá falando de quickin,

**Thiago Goncalves:** Eh,

**Ana Lucia:** a gente tá falando da solução de arquitetura de longo prazo pra gestão de portfólio da Creditas. Como que a gente vai chegar lá? São outros 500. a gente ainda vai desenhar esse caminho, entendeu?

**Felipe Dias:** Mhm.

**Aurelio Saraiva:** É o que o kikim,

**Thiago Goncalves:** ja.

**Aurelio Saraiva:** o kikim é é do futuro, tá? Não é de agora.

**Felipe Dias:** Ja.

**Aurelio Saraiva:** O kicin é tipo assim, uma vez que eu tenho arquitetura montada, né?

  
  

### **00:26:16**

  

**Aurelio Saraiva:** Eu quero,

**Felipe Dias:** Mhm.

**Aurelio Saraiva:** eu quero, eh, criar um novo us case como se fosse um kicin num futuro,

**Felipe Dias:** Tá.

**Aurelio Saraiva:** sabe? Eh, eu não quero criar um kicin agora, eu quero criar no futuro. Uma vez que eu tenho arquitetura montada, eu quero um projetinho assim de no máximo uma uma semana, eu deveria colocar um negócio no ar.

**Felipe Dias:** Uhum.

**Aurelio Saraiva:** Fácil, né?

**Felipe Dias:** Aham. Tá. Ah, assim, eu acho que o que a gente muito do que a gente já tem, já dá para seguir nesse club que você monitora, eu só fico na dúvida, eh, do ponto de vista de, e aí é mais pro ti ali do ponto de vista de custo assim, porque a gente tem algumas opções novas de de arquitetura, né? Super para tipo assim, a repensar e colocar aqui novos componentes, só que a gente teria eh um custo maior do que a gente já tem hoje.

**Thiago Goncalves:** Eh,

**Felipe Dias:** E aí eu só fico com dúvida, tipo assim, a gente vai considerar eh nesse desenho de arquitetura custo ou não?

  
  

### **00:27:12**

  

**Felipe Dias:** Tipo assim, a gente tem gerente de luta,

**Thiago Goncalves:** esquece, esquece o que você conhece e esquece custo. Eh,

**Felipe Dias:** tá?

**Thiago Goncalves:** acho que a gente não tá pensando aqui o que usar agora, sabe? Tipo, o que usar de tecnologia para resolver isso. A gente tá pensando quais são os componentes fundamentais do ponto de vista de de arquitetura. Aí depois a gente pode ir pro como de cada um,

**Felipe Dias:** Uhum.

**Thiago Goncalves:** né? O que o que exato agora é mais o que eu preciso ter e menos nesse sentido.

**Felipe Dias:** Uhum. Aham. E uma dúvidas,

**Thiago Goncalves:** Aí nessa nessa segunda fase a gente vai entrar nesses detalhes de tipo, put,

**Felipe Dias:** tá?

**Thiago Goncalves:** isso aqui também não pode custar um bilhão. Isso daqui a gente já tem um componente que funciona e tal, sabe?

**Felipe Dias:** Ah, uma dúvida que eu tenho eh do ponto de vista de de arquitetura, experiência que o cliente vai ter lá na frente, eh, e a gente vai dar, vocês tinham comentado de near real time, só que nesse contexto de near real time, eu fico na dúvida se a gente vai trabalhar com uma experiência dinâmica com o cliente.

  
  

### **00:28:13**

  

**Felipe Dias:** né? Então, por exemplo, o cliente tá interagindo e a gente tá tomando decisão muito mais próximo do que a gente tem eh ali no dinamitas, cai porque tipo assim, em real time mesmo, tipo, a gente tem variáveis dinâmicas eh relacionadas à tomada de decisão e conforme a gente interage com o cliente a gente vai tomando decisões. É isso. Entra

**Ana Lucia:** Era isso que eu ia falar. Desce um pouquinho, Aurélio. Eu acho que assim, a parte de dados a gente já debateu bastante. Acho que vale depois ti vocês darem uma olhada no desenho, ver se vocês têm alguma coisa para acrescentar ali, eh, conceitualmente. Depois disso, a gente tem essa camada de inteligência que a gente entende que a gente precisa de uma decision hubar tanto dos dados que estão lá em cima, quanto dos modelos paraa tomada de decisão sobre essa próxima eh oferta melhor ali pro cliente. E a gente falou de gatilhos até eu fiz um rascunho Aurélio num outro desenho, eu não compartilhei com vocês. Eu tirei os gatilhos dessa camada de inteligência.

  
  

### **00:29:20**

  

**Ana Lucia:** Na verdade, eu deixei ela pra lateral, fora de tudo, porque os gatilhos eles podem tanto acionar diretamente a decision hub para rodar alguma coisa, quanto, na verdade, elas podem acionar a estrutura de dados e por uma atualização dos dados a gente acionar decision hub. Então, o que que a gente falou que a gente vai ter um ciclo diário que é um bet rodando a nossa base inteira. Imagina isso, tá? que todo dia a gente tem um bet que processa a nossa base interna e entende qual que é a próxima oferta, né, a melhor ação pra gente ofertar pro cliente e que deixa isso Yeah.

**Thiago Goncalves:** M.

**Ana Lucia:** lá meio que pré- pronto, pré-preparado. Então, a gente tá falando de um gatilho que vai direto na Decision Hub. A decisão hub se alimenta dos modelos e dos dados para chegar nessa conclusão. E a gente falou de que tem outras eventos que é, por exemplo, a gente pode ter numa madrugada, por exemplo, calculado alguma coisa pro cliente, só que quando deu 10 da manhã, ele pagou uma dívida que ele tinha em atraso com a gente.

  
  

### **00:30:24**

  

**Ana Lucia:** O fato dele fazer esse pagamento precisa alterar tanto um dado que a gente tem aqui internamente, que é baixar uma negociação e etc.

**Thiago Goncalves:** M.

**Ana Lucia:** E esse dado precisa refletir de novo na decision hub para aquele caso em específico, pra gente parar de ofertar pro cliente uma coisa que agora que ele pagou a dívida dele não faz mais sentido, entendeu? São a questão dos gatilhos ali.

**Aurelio Saraiva:** Hum. É. E e ainda tem os gatilhos de enriquecimento e externo, né? Tipo, a pessoa compra um novo carro, vamos supor, eh pessoa compra um imóvel, sei lá, dá para custar muita coisa via birô aí como que a gente fica sabendo de informações, né? Então enriquecimento de também pode uma fonte externa também de gatilho, né?

**Thiago Goncalves:** Ô, Nalu, eu só entendi uma coisa aqui.

**Ana Lucia:** Exato.

**Thiago Goncalves:** A gente tá querendo saber quais são os gatilhos relevantes ou aqui é uma eh

**Ana Lucia:** Aqui são exemplos. A gente sabe que um diário provavelmente a gente vai ter. A gente parte dessa premisa já lá do documento do Ricardo, tá?

  
  

### **00:31:40**

  

**Thiago Goncalves:** Uhum.

**Ana Lucia:** que é esse batizão. Só que a gente sabe que esse batizão ele pode ficar desatualizado ao longo do dia com as ações que o próprio cliente faça ou dados que a gente recebe externamente. Então, essas ações que o cliente faça ao longo do dia ou de dados que a gente receba, a gente precisa de um gatilho que vai atualizar a camada de dados. E a gente sabendo que essa camada de dados foi atualizada, eu tenho que para esses casos que foram atualizados fazer o reprocessamento.

**Aurelio Saraiva:** É tipo, tipo assim, cara, a gente tá recebendo ligação de cobrança, sendo que no boleto que você já acabou,

**Thiago Goncalves:** S

**Aurelio Saraiva:** já acabou de pagar, sabe? Só que não deu tempo de atualizar ainda. Então, como é que a gente garante que a gente faça esse negócio? acontecer e não gera um constrangimento com cliente até também.

**Thiago Goncalves:** Sim. É, aqui a gente tá partindo de dois problemas. Um é porque as regras de comunicação elas não são near real time hoje, então porque elas, boa parte delas também dependem muito de Foi mal, Caio, eu tô cortando aqui, tá?

  
  

### **00:32:42**

  

**Thiago Goncalves:** eh porque elas dependem muito também de informações que tão no analítico para criar todas as segmentações e afins, mas existe um desejo óbvio de que todas essas regras Yes. tendem a ter dados mais near real time paraa criação de audiências, por exemplo, para para comunicação. Um caminho e uma forma de bloquear isso é essa a gente partir para essas criações de audiência de quem eu vou estar impactando com comunicações ali diariamente. É esse esse seja o caminho de atualização aqui. Não sei se se na verdade eh essas réguas de comunicações, sejam ela gêntica, sejam ela por pessoas, sejam elas eh CRM ou o nosso fluxo de atendimento, elas consomem informação da decision hub, né?

**Ana Lucia:** Eu acho que a gente já tá avançando pro próximo,

**Thiago Goncalves:** Mas o que que eu vejo a gente tá avançando,

**Ana Lucia:** que é a camada de baixo, que é como é que a gente chega no cliente.

**Thiago Goncalves:** tá?

**Ana Lucia:** Porque eu acho que uma coisa é como a gente chega no cliente,

**Caio Quini:** De boa.

**Ana Lucia:** outra coisa é a gente garantir esse cálculo acontecendo através desses gatilhos, sabe?

  
  

### **00:34:03**

  

**Ana Lucia:** Essa camada de baixo, inclusive a gente vai precisar muito da sua ajuda com essa visão do CRM, etc. Então, por exemplo, que que a Brazy faz e tudo, mas eu acho que é da camada três em diante,

**Thiago Goncalves:** Quero matar para nada.

**Ana Lucia:** sabe?

**Caio Quini:** É, eu eu ia falar isso também.

**Thiago Goncalves:** Não, mas entendi, entendi, entendi.

**Caio Quini:** É, até tem uma caixinha ali que eu imaginava que era no meu entendimento do dos nossos desenhos aqui, era isso, tia, a caixinha da regra de conflito ali. É exatamente isso, pra gente ter uma comunicação única ali,

**Thiago Goncalves:** Qual que é a caixinha?

**Aurelio Saraiva:** aqui embaixo.

**Caio Quini:** a segunda ter uma comunicação única com a com a pessoa.

**Thiago Goncalves:** Regra de conflito.

**Caio Quini:** Se de repente ela tá numa lista do score de cobrança, mas ela fez o pagamento ontem à noite, isso deveria ser um gatilho para rodar de novo. e atualizar tudo isso. E aí eu acho que só voltando no que você tava falando dos gatilhos, eu acho que devem ser esse tipo de coisa, pagamento, pode ser modelo, o modelo foi atualizado, gera, pode ser um dado externo.

  
  

### **00:35:05**

  

**Caio Quini:** E aí acho que isso vai vir muito de hipóteses que a gente vai ter, né? Sei lá, a gente já falou daquela hipótese do Ricardo lá, pô, tem uma marcação de que a pessoa tá endividada no cartão de crédito pelo Open Finance. No momento que essa marcação chega pra gente no Openf, isso poderia ser um gatilho pra gente, mas antes a gente tem que testar, ver se isso de fato é um trigger que aumenta a conversão para isso virar um gatilho ou não. Então também vai ter um processo de descoberta por si só dentro dessa camada, né?

**Felipe Dias:** que eu ia comentar eh ali na nessa parte de engatilhos da entender que o único gatilho vai ser acionado, só que a gente pode ter múltiplos gatilhos também, né?

**Thiago Goncalves:** อ

**Felipe Dias:** Eh, e aí, por exemplo, eu ter que esperar vir um outro gatilho para tomar alguma decisão, por exemplo. É, isso vai ser considerado também ou ou não? Tipo, a gente vai considerar que vai ser gatilhos únicos. Então, uma vez que eu recebo um gatilho, eu tomo alguma decisão ou eu vou ter que esperar, sei lá, três gatilhos acontecerem para tomar uma decisão, sabe?

  
  

### **00:36:13**

  

**Thiago Goncalves:** Essa é uma boa pergunta, F. E eu tava pensando na solução para isso, tá? Eh, na realidade, o que que eu tô pensando aqui, tá? A gente tem aqui um um sample de modelos, na minha visão, tá? a gente tem o modelo bet que roda ali de men1, por exemplo, fala: "Cara, todas essas pessoas são as pessoas que eu preciso contactar, tá? Eh, e o que eu posso ter é ao longo do dia podem ir acontecendo determinadas eh fatores na minha esteira que impactam a minha decisão final sobre aquele cliente. Isso já é uma versão mais obuscada para mim de uma primeira versão que deveria ser totalmente bad, por exemplo. O que eu deveria ter muito provavelmente, na minha visão aqui seria o modelo bet que tá rodando diário, mas o score final ou best call action para aquele cliente, ele tá rodando em real time, só que ele é alimentado por esse modelo bet e por um outro modelo que tá sendo atualizado de forma near real time, que pode ser, cara, atualizou um gatilho aqui, ele pagou, eu já vou atualizar o score desse esse cara, eu vou tirar ele da fila de prioridade, entendeu?

  
  

### **00:37:36**

  

**Thiago Goncalves:** Então, na verdade, esse esses modelos do decision rub, por exemplo, rub, eu posso ter vários modelos ali, mas eu tenho uma composição final, que é o de fato que vai tomar a decisão sobre a ação. E aí esse modelo de decisão final, ou ele pode ser um modelo de fato que ele vai se atualizando, parecido lá com dinamitas e afins, que vai atualizando o o score, ou ele só pode ser um modelo de regras duras também. a partir do momento que você recebeu um pagamento, você eh não vai fazer a ligação. Eh, então o o que eu vejo aqui de cenário para solucionar esse tipo de problema que a gente tá falando, que a gente tá trabalhando com dados que são bets, eh, e com dados que podem ser atualizado ao longo do dia, eu vejo esse, esse cenário de solução, tá? Não sei se faz sentido para vocês aí.

**Felipe Dias:** Ah,

**Thiago Goncalves:** E não sei se ficou claro, tá?

**Felipe Dias:** o que eu só comentar,

**Thiago Goncalves:** A explicação aqui informal.

**Felipe Dias:** é, eu acho que o caras contexto assim dos modelos que a gente tem ali de aprendizagem má, eh, a gente tem cenários equivalentes ao que a gente tá discutindo aqui.

  
  

### **00:38:54**

  

**Felipe Dias:** Eh,

**Thiago Goncalves:** Esquece o que a gente tem. Okay.

**Felipe Dias:** Não, eu sei. É que tipo assim, eu tô, você tá trabalhando aqui com mente autista, então tô tentando atender seus requisitos, tá? Eh, o coisa que a gente não tem é de a gente não tem definição de topologia eh em dados. Eh, a gente nunca parou para olhar para isso no contexto de crédito, eu acho. Então, não sei se eu tô certo ou não, mas topologia, por exemplo, assim, eh, eu tenho um mapa de encadeamento de eventos e eu posso trabalhar com muitos eventos. Eh, hoje no contexto de science a gente tem um cenário que é o dinâmico, que é o que o Caio comentou, eh, a gente tá interagindo e tá tomando decisões,

**Thiago Goncalves:** M.

**Felipe Dias:** mas é dentro de uma janela de tempo prédeterminada. A gente dando para conta colologia, por exemplo, tem outras arquiteturas que a gente não tem dados. Você tá aqui só uma que a galera costuma utilizar bastante, utilizou bastante pelo menos passado que é um storm que é um é componente para você para melhar com esse tipo de cenário e aí você consegue garantir de que tipo um evento vai acionando outro, sabe?

  
  

### **00:39:59**

  

**Felipe Dias:** Eh, e eu acho que isso seria mais complexo para trabalhar dentro de de engenharia de dados, tal. Eh, mas eu vejo como um cenário ideal, né? pensando no ideal que Aurélio comentou ali, já começou a definir essas topologias com o encadeamento das decisões acontecem.

**Ana Lucia:** Tá bom,

**Caio Quini:** Thiagogostou tanto que ele foi até embora.

**Ana Lucia:** né? Ele foi agora que eu precisava dele que é assim,

**Aurelio Saraiva:** Vou

**Ana Lucia:** aí a gente,

**Thiago Goncalves:** Voltei, voltei, voltei.

**Ana Lucia:** né? Aí ali embaixo tem um ponto. Você ia falar Aurélio? Perdão, desculpe.

**Aurelio Saraiva:** não, não, não. ia comentar pra gente tentar convergir aqui próximos passos aqui.

**Thiago Goncalves:** Так.

**Ana Lucia:** É o que eu ia falar,

**Thiago Goncalves:** Yeah.

**Ana Lucia:** que eu acho que ainda tá bastante nebuloso, até as mensagens do próprio Zandoná e do Lucas ali, eu concordo com eles, é o output, a gente entender se vai ser uma oferta, n ofertas, eh entender a questão da distribuição por canais, porque para mim isso aqui tem impacto na web, isso tem impacto no aplicativo, o que que a gente vai exibir pro cliente?

  
  

### **00:41:09**

  

**Ana Lucia:** E aí eu não tô falando de banner no aplicativo, eu tô falando o cliente entrar na área de gestão do empréstimo e o que que ele vai ver ali, por exemplo, de uma ação que a gente vai renderizar para ele, né? Eh, aí isso tem a ver também com toda a parte de CRM, de régua de comunicação e etc. Para mim, essa parte é a que tá mais nebulosa ainda de como é que a gente define o output e como é que a gente distribui isso nesses canais com a questão da voz única que a gente tá falando. Eu eu confesso que eu não entendi o que que é o control 10, que eu não tava na reunião ali com Zandonai e com Lucas.

**Aurelio Saraiva:** Eh, deve ser, eu não sei,

**Ana Lucia:** Ja. Yeah.

**Aurelio Saraiva:** tá? Mas assim, o contr que me tá me remetendo a mesma coisa do torre de controle que nem a gente falou ali pra backoffice. Tá? Tipo, como é que eu tenho uma torre de controle de comunicação, né, do tudo que acontece com cliente em termos de distribuição de de comunicação e a gente não tem hoje, né, se a gente for analisar, né, eu imagino isso.

  
  

### **00:42:17**

  

**Thiago Goncalves:** Eh, deixa eu só bom, essa divisão tá muito boa para mim, tá? Que é a divisão, é, tá? Eu preciso, eu tenho uma camada de dados, isso vão ser informações tanto transacionais quanto informações analíticas que de certa maneira tem enriquecimento e traz ali quanto eventos e afins. Então, aí é tudo uma camada de dados para eu saber onde o cliente tá. Embaixo eu tenho todo todo um caminho sobre inteligência e decisão, que eu não sei se é só decisão, tá? Mas é inteligência no final. uma decisão assim, inteligência e decisão com determinado determinadas informações. Eu tenho dúvida se a plataforma ela tem que entregar uma decisão no sentido de cobrar agora, fazer X, Y, Z, ou se isso deveria estar numa camada de baixo que é a inteligência de comunicação, a inteligência de contactar aquele aquele cliente, tá? Eh, o que que muda essa plataforma? Ela não entrega para mim uma decisão, mas ela entrega um score de várias possibilidades do que eu posso fazer com aquele cliente em determinado momento. A prática é a mesma coisa?

  
  

### **00:43:41**

  

**Thiago Goncalves:** Quase que sim. Mas o que muda para mim é a em qual etapa eu tô na etapa três para mim, que é aquilo que eu falei de criação de das audiências, né? Como eu vou criar essas audiências? Aí isso vai depender muito de regras de negócio, de coisas que devem ser consideradas em cada um do dos casos, que para mim isso tá muito numa numa camada, sei lá, marketing, cobrança e afin do ponto de vista de de criação de de

**Aurelio Saraiva:** Угу.

**Thiago Goncalves:** réguas e audiências. Eh, porque eu preciso chegar nessa camada, na minha visão, com as informações necessárias para eu criar eh criar as audiências e ter uma tomada de decisão sobre elas, sabe? Não sei, acho que eu viajei aqui, tá bom? Mas falei C e também não sei se eu não falei nada, sendo bem honesto, que tô refletindo aqui na minha comunicação agora.

**Aurelio Saraiva:** Tá muito bom.

**Thiago Goncalves:** Acho que eu não falei nada.

**Aurelio Saraiva:** Eh, assim, para mim, tá, eh, toda essa parte aí, assim, eh, todas as decisões que o vai tomar tem que estar de certa forma armazenados e estruturados.

  
  

### **00:44:58**

  

**Aurelio Saraiva:** Yeah. dentro dessa camada de inteligência, el tipo ela uma fonte única de decisões, né, que foram, por exemplo, a se eu quiser consultar um person, eu tenho uma oferta com esse cliente, eu tenho um atraso, eu tenho tal coisa, tal coisa. Tudo isso que foi um grande conjunto de várias decisões que foram tomadas sobre aquele cliente, tá? Isso para mim deveria estar aqui dentro aqui.

**Thiago Goncalves:** Mas decisão. No.

**Aurelio Saraiva:** E aí aqui embaixo, de acordo com o canal, eu vou eu vou realmente fazer a a fazer a distribuição, né? Porque dependendo do canal vou tratar isso de forma diferente, né? Dependendo do canal, né? Eu vou dar uma opção que o cliente às vezes não tem. Por exemplo, o consultor vai ter opções de relacionada a ofertas que talvez o meu cliente não tenha, sabe? Então, ou níveis de de de customização que ele não vai ter. Então eu acho que essa essa camada de baixa de comunicação, né, ou a parte que eu tô interagindo com o cliente, ele tá consultando uma base de dados, né, eh, com tudo que já foi decidido e acordado para aquele cliente.

  
  

### **00:46:01**

  

**Thiago Goncalves:** Mas o decidido é o que eu vou fazer agora com aquele cliente ou decidido é eu posso ofertar uma proposta, eu posso comunicar ele pelo um canal X que ele tem maior chance de de aprovação. Eu posso ofertar um outro produto também? Tipo assim, o que que é decisão aqui quando a gente tá falando? Ou é uma decisão dura, cara? Você vai oferecer um top de R$ 20.000, vai comunicar pelo canal ou Y.

**Aurelio Saraiva:** Eh, eu imagino que assim, a gente vai dizer: "Olha, o cliente tem um top, né? Essa, essa é uma decisão. Cliente que tem um topup habilitado com uma oferta.

**Thiago Goncalves:** Uhum.

**Aurelio Saraiva:** O canal que eu vou que eu vou ofertar isso para mim tá embaixo. Isso não tá em cima. A parte de decisão,

**Thiago Goncalves:** Tá.

**Aurelio Saraiva:** ela não ela não conhece canal. Ela não deveria saber. Olha, eh, olha, oferta em e-mail, oferta em WhatsApp.

**Thiago Goncalves:** Tá. E aí a decisão,

**Aurelio Saraiva:** Eu imagino isso, tá? Sim.

  
  

### **00:46:59**

  

**Thiago Goncalves:** ela pode ser múltipla ou vai ser sempre uma decisão única?

**Aurelio Saraiva:** Ah, não sei. Fala aí, Nel. Não sei. Thaago, para lá pra próxima aí.

**Ana Lucia:** Eu também não sei,

**Thiago Goncalves:** No.

**Ana Lucia:** mas eu eu tenho uma visão diferente. Eu acho que se a gente não tiver um ponto que determina,

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** a gente não tem a questão da voz única do cliente. Se cada camada continuar arbitrando sobre o que vai ofertar, a gente pode ficar num frankstin que cada um, né, a gente continua disparando 300 coisas diferentes pro cliente.

**Thiago Goncalves:** Perfeito.

**Ana Lucia:** Na na minha visão,

**Thiago Goncalves:** Так.

**Ana Lucia:** quando a gente fala voz única, é uma coisa só. E assim, uma coisa só pode ser duas coisas, três coisas, mas assim que que vem prédeterminada. Eu vou ofertar um topup no app para esse cliente e vou ofertar um pulo parcela. ela eh através eu não vejo como Decision Huber canal também. Até olhando cases de mercado que eu fiz ali análise e compartilhei com vocês,

  
  

### **00:48:06**

  

**Aurelio Saraiva:** He. Угуm.

**Ana Lucia:** que aí tem um exemplo da Pega. A PEG é uma empresa que justamente tem uma indine de decisão, que eh toma decisão do que vai ser entregue por canal para garantir que em todos os canais a gente tem essa unicidade. Eu acho que o problema que a gente tem hoje é justamente não ter esse controle. Cada canal decide o que faz. E aí, por exemplo, eu mesma, como uma pessoa que já fiz um lead de auto equity, recebo coisas nada a ver com nada, com muita frequência,

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** tá? M.

**Aurelio Saraiva:** Tá.

**Thiago Goncalves:** Deixa.

**Aurelio Saraiva:** Deixa eu só só rapidinho,

**Thiago Goncalves:** M.

**Aurelio Saraiva:** deixa eu só corrigir isso aí rapidinho. Ô Nalo, assim, o ponto assim, eh, não significa que na camada de baixo eu estaria delegando para cada canal fazer o que ele quer por conta própria. Significa que eu ainda poderia ter uma uma estrutura de decisão de canal, mas essa decisão de canal estaria na parte de baixo. Eu acho que a gente precisa separar o que que é decisão de negócio, né?

  
  

### **00:49:04**

  

**Aurelio Saraiva:** Tipo, oferta tá válida pro cliente, o que que tá disponível para aquele cliente, o que que eu deveria tá em termo de ação e do canal de distribuição, né? Eu acho que eu tenho, eu tenho dois modelos de decisões aqui e eu acho que não deveria estar misturando decisão decision hub aqui, né? Tipo, ah, oferta topup no canal de e-mail, não. Oferta top. Eu posso ter uma segunda camada de decisão, que é uma outra regra, que que vai me dizer qual que é o melhor canal para ofertar o para esse cliente. Mas eu acho que são dois dois dois motores diferentes aqui, tá? Ó,

**Thiago Goncalves:** É,

**Aurelio Saraiva:** a palavra motor aparecendo aqui.

**Thiago Goncalves:** ele, deixa só pegar esse gancho aqui bem rápido. Eu concordo com essa visão e inclusive, na verdade, a gente quer ir para uma estratégia cada vez mais multicanais. Então eu posso ter o canal que eu tenho maior chance de contactar aquele cliente e afin para ter ação com ele. Mas na prática eu posso posso tentar todos os canais possíveis, principalmente se a gente tiver escala com eh agora o que a gente precisa garantir é a unicidade da mensagem, que é o que a gente não tem hoje, na minha visão, que é hoje você tem um cliente que recebe uma oferta de home auto ao mesmo dia porque tem pré-aprovado pro as duas possibilidades.

  
  

### **00:50:23**

  

**Thiago Goncalves:** Isso. Entendo que o Decision Hub vai resolver, vai endereçar. Cara, essa é a oferta e esses são os canais, tá? E para mim só essa essa pergunta sobre se o decision hub ele vai dar uma uma decisão única sobre a cliente cliente com múltiplas decisões é uma das discussões talvez mais relevantes para mim do ponto de vista de negócio do que a gente quer pra gente deixar isso claro porque isso muda a ótica de como de fato as áreas operam Come? que é, eu tenho os meus leads aqui, as views, né? Eu tenho os meus leads, tenho esse pool de clientes creditas aqui. Eu posso agora trabalhar em ofertas para para esse cliente. Eh, posso tentar trazer esse cliente para dentro da minha base nesse sentido, né? E e aí muda bastante essa lógica. O que eu concordo que tem que ser mudado, porque inclusive esse decision hub ele pode ter um gatilho do que é mais interessante pra gente, de otimização de produto baseado no nosso nossos objetivos. Se eu quero otimizar margem no curto prazo, eu vou ofertar um tipo de produto.

  
  

### **00:51:39**

  

**Thiago Goncalves:** Então esse Decision Hub tem que olhar também pros objetivos internos creditas e tomar essa decisão desvinculada com a mente unitária de cada negócio, né, que é o pensamento hoje de cada o líder de comunidade. Eu quero otimizar o meu o meu portfólio, eu quero otimizar a minha a minha decisão. Então eu concordo que acho que tem que ir para uma decisão mais única, talvez ali, mas com outras probabilidades ali de eh segunda opção, terceira opção ou algo do tipo. Eh, caso uma delas não converta e o canal eh separado, talvez qual canal, na verdade, gente, eh eu vou poder ficar mais três minutinhos, tá? Só só para avisando, tenho uma com o Ricardo aqui, eu vou ter que sair 5 minutinhos antes, tá?

**Felipe Dias:** Não,

**Aurelio Saraiva:** Eu

**Felipe Dias:** eu tava agora pensando no falso de convergência fora comentado e de próximos passos. Eu acho que uma coisa que eu faria do zero é modelagem de dados na crditas, né? E aí eu não sei se a gente vai poder fazer isso aqui, eh, olhando até para unir tudo que a gente desativa.

  
  

### **00:52:53**

  

**Aurelio Saraiva:** olharia paraa modelagem com do zero. Sim. Se ela for habilitadora da dessa

**Felipe Dias:** Sim.

**Aurelio Saraiva:** Sim.

**Ana Lucia:** É, o outro ponto que eu ia falar, eh, eu acho que no desenho a gente tem que deixar explícito o que que sai do decision hub, senão na conversa vai ficar difícil de explicar. E aí eu vou confiar no GMI que ele tá transcrevendo tudo isso, eu vou jogar no cloud, ele vai atualizar esse documento com que a gente falou. Eh, e eu tô entendendo que quando a gente desce paraa camada de comunicação, tem uma espécie de um segundo decision hub, mas em termos de canal, que é uma camada ali cross, que recebe o output do decision hubribuir isso nos canais. e que vai é o que vai garantir essa voz única do cliente.

**Thiago Goncalves:** Eu acho que ele não vai garantir a voz

**Ana Lucia:** Seria isso?

**Thiago Goncalves:** única. Eu acho que o que garante a voz única é o de Joh Hub, que é qual é a oferta que eu preciso fazer? Eh, eu acho que a camada abaixo Acho, ela decide, tá, quais são os canais que eu tenho mais chance, sabe?

  
  

### **00:54:03**

  

**Thiago Goncalves:** Eh, cara, qualquer a Brazy, se a gente tivesse utilizando ela corretamente, por exemplo, eu entregaria isso, né? Qual é o canal que eu tenho mais chance de contactar o cliente? Tipo discadores também tem esse tipo de coisa, sabe? tal horário eu tenho maior chance de falar com aquele cliente. Então isso vai tá otimizando esse tipo de coisa, que é qual abordagem, eh, que horas e quais canais eu posso falar com aquele cliente, qual que aumente a minha taxa de contact rate,

**Ana Lucia:** Rate.

**Thiago Goncalves:** não é? Eu acho que é contact rate, se eu não me engano, né? aumenta a minha taxa de sucesso de contact rate. Eh, isso ele vai tá falando. Tem uma outra camada que aí a gente precisa discutir na minha visão, que é personalização dessa comunicação. Como eu deveria abordar cada um dos clientes baseado em informações sobre aquele cliente. Isso pode estar nessa camada de comunicação, isso pode estar, por exemplo, em CDP, isso pode estar em históricos. sobre sobre aquele cliente e conversas, que é o que a gente tá discutindo de memória transversal, por exemplo, que é como eu personalizo cada uma das comunicações, eh, baseado naquela oferta.

  
  

### **00:55:25**

  

**Thiago Goncalves:** Então, eu conheço Aal Lu, eu sei que ela mora em Centos e que eh perto dela tem uma padaria super famosa que ela adora, ou ela nem adora, mas sabendo onde Anala, eu sei que tem uma padaria muito boa. E a forma de abordar e começar aquela conversa pode ser: "Ah, ô, Nalu, tudo bem? já foi na padaria X trazer uma intimidade dentro da conversa e uma personalização extra do que aquele cliente personalização da da comunicação, tá? Não da oferta e o que é melhor para aquele cliente naquele momento. Eu acho que isso é papel do decision hub. Dentro de comunicação,

**Ana Lucia:** Tá. M.

**Thiago Goncalves:** eu vejo personalização da comunicação, que é a abordagem que eu vou utilizar para falar com aquele cliente, e quais são os canais e horários ali. Então, seriam duas coisas que nessa camada teria sim uma tomada de decisão, na minha visão, Так.

**Ana Lucia:** Tá, acho que você tem que sair. Próximos passos. Eu ia pedir, gente,

**Aurelio Saraiva:** Угу.

**Ana Lucia:** o comparecimento de todos nas próximas agendas pra gente não ficar dando passo para trás.

  
  

### **00:56:34**

  

**Ana Lucia:** Depois eu mando o áudio pro Thiagoe fala a mesma coisa. eh, pra gente não ficar dando passos para trás, dado que o nosso tempo é curto, eh, até a apresentação semana que vem pro Sérgio. É. E aí, Aurélio, eu vou tentar ajudar e a gente vai se ajudando para ver se a gente consegue só dar uma atualizada nesse desenho. Talvez tirar os gatilhos daqui de dentro, deixar mais para fora.

**Aurelio Saraiva:** M. Угу.

**Ana Lucia:** eh entender exatamente, deixar explícito qual que é o output da decision hubar mexer nessas camadas três e quatro. Eu acho que o nosso objetivo paraa semana que vem deveria ser talvez mexer mais nessas camadas três e quatro. Eu acho que para cima não tá perfeito, mas acho que para uma primeira conversa, OK, sabe? A gente pode até mandar uma prévia pro Ricardo na sexta-feira, eh, para ele fazer alguma algum algum ajuste, mas eu eu faria isso, tá? Para amanhã a gente tenta dar uma atualizada aqui com o que a gente falou e a gente focar as conversas do resto da semana da camada 3 e 4.

  
  

### **00:57:36**

  

**Aurelio Saraiva:** Tá bom,

**Ana Lucia:** Faz sentido?

**Aurelio Saraiva:** faz sentido. Eu vou, eu pego tudo que a gente discutiu também aqui e atualizo o desenho também e eu mando já em seguida para vocês ali, então, e tento colocar alguns elementos a mais aqui no no projeto, tá?

**Ana Lucia:** Fe, eu vou ver se você tá nas outras agendas. Se você não tiver, vou te adicionar,

**Felipe Dias:** Tá bom,

**Ana Lucia:** tá bom?

**Caio Quini:** Ó,

**Felipe Dias:** tá tranquilo.

**Caio Quini:** Aurélio, são

**Felipe Dias:** Eu consigo discutir com Aurélio também aqui se precisar de algum d também.

**Aurelio Saraiva:** Vamos tomar um café no ali e aí a gente desenha no quadro.

**Felipe Dias:** Tá.

**Ana Lucia:** Nada como serem vizinhos,

**Caio Quini:** no caféitas.

**Ana Lucia:** né? Yeah.

**Aurelio Saraiva:** Sim,

**Caio Quini:** Ô ô,

**Aurelio Saraiva:** gente,

**Caio Quini:** Aurélio,

**Aurelio Saraiva:** preciso ir para buscar minha filha na na escolinha.

**Caio Quini:** só uma coisa,

**Aurelio Saraiva:** Tchau,

**Caio Quini:** Aurélio,

**Aurelio Saraiva:** tchau para vocês.

**Caio Quini:** rapidão para você. Pera aí, pera aí,

**Aurelio Saraiva:** Fala,

**Caio Quini:** pera aí.

**Aurelio Saraiva:** fala fala, fala.

**Caio Quini:** tira os verdinhos pintados de verde, porque o Clou fez isso na primeira vez, que era para um possível primeiro caso de uso, só que isso nunca nunca foi pra frente. Então, aí esses verdinhos pintados de verde,

**Aurelio Saraiva:** É isso, eu sinalizei.

**Caio Quini:** eles não tá levando em lugar nenhum.

**Aurelio Saraiva:** Inclusive ele tem aqui primeiro caso de os descontos. Aí eles falam uma série, mas beleza, eu vou tirar eles aqui então. E eh Ginai, anota isso.

**Ana Lucia:** Tá bom. Beijo.

**Caio Quini:** Valeu,

**Ana Lucia:** Tchau.

**Caio Quini:** gente.

**Ana Lucia:** Tchau. Jáí.

**Aurelio Saraiva:** Lá gente.

**Caio Quini:** Obrigado.

**Felipe Dias:** C

**Rodrigo Silva De Carvalho:** Valeu pessoal. Até mais.

  
  

### **A transcrição foi encerrada após 00:58:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr