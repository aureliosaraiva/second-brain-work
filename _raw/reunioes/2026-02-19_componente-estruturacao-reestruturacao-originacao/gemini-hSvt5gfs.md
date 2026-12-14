# ð Observações  

 19 de fev. de 2026

## Componente Estruturação/Reestruturação+Originação

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Rafaela Alcantara Dalevedo](mailto:rafaela.dalevedo@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Vinicius Villar](mailto:vinicius.villar@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Cintia Soares Da Silva](mailto:cintia.soares@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Valeria De Fatima Machado](mailto:valeria.machado@creditas.com) [Cadu Shintani](mailto:carlos.shintani@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Douglas Oliveira Apolinario~~](mailto:douglas.apolinario@creditas.com) [~~Alexandre Santos~~](mailto:alexandre.santos1@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com)

Anexos [Componente Estruturação/Reestruturação+Originação](https://www.google.com/calendar/event?eid=NzVpbG1obG00cWlrNzFpNzU0N3QzamNybzAgYW1hbmRhLmNhc3RhbmhlaXJhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.f3uqbfifxiq) 

  

### Resumo

Amanda Martins Castanheira iniciou a reunião para alinhar a arquitetura de dados do programa de reestruturação de empréstimos com o fluxo de originação (*first loan*), visando eficiência na análise. Eduardo Costa levantou a necessidade de padronização, sugerindo o uso de ferramentas de orquestração como Tempor IO e o Low Application para ambos os fluxos, enquanto Aurelio Saraiva destacou as diferenças no início do processo e nas políticas de qualificação.  
  
Ronaldo Dias questionou sobre o recálculo de ofertas, e Aurelio Saraiva e Eduardo Costa concordaram que o Low Application deveria ser a primeira entidade preenchida, tornando o *Acquisition* opcional. André Paz e Vinicius Villar expressaram preocupação com a criação de Low Applications a partir de *Persons* não verificadas, com Renato Filippelli sugerindo a biometria como critério de pessoa *trusted*.  
  
Renan Santos alertou sobre os prazos para a implementação da arquitetura baseada em orquestração, e Eduardo Costa sugeriu incluir a equipe de *Acquisition* nas próximas discussões para tratar de questões de campanhas de marketing e comissões.

### Detalhes

  - **Contexto Inicial e Objetivo da Reunião**: Amanda Martins Castanheira iniciou a reunião para discutir a arquitetura de dados do programa de estruturação e reestruturação de empréstimos e como isso se alinharia com o fluxo de originação de novos empréstimos (first loan). A discussão visa alinhar o fluxo de originação com o programa de estruturação para que a análise seja mais eficiente, envolvendo todos os participantes para obter uma visão completa desses temas ([00:00:00](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.gpmvik3265ww)).
  - **Visão Macro do Fluxo de Reestruturação**: O fluxo proposto começa com a chegada dos clientes (adimplentes ou inadimplentes) e passa por um Processo de Qualificação (PQ) de elegibilidade para determinar quem pode seguir na jornada de estruturação ou reestruturação ([00:00:56](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.63fln7ba4ckh)). Após a elegibilidade, o fluxo engloba canais de comunicação (App, Web, WhatsApp, CRM), backoffice, cobrança e a parte central de estruturação/reestruturação, Negotiation Hub, análise de crédito, Low Application, e banking ([00:03:36](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.oaped0khjb2b)).
  - **Diferenciação entre Estruturação e Reestruturação**: Eduardo Costa levantou a questão de por que o fluxo de reestruturação seria tão diferente da primeira originação (estruturação), questionando o uso de diferentes sistemas para cada cenário ([00:03:36](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.oaped0khjb2b)). Em ambos os fluxos (first loan e reestruturação), é necessário executar políticas de elegibilidade e crédito, calcular ofertas de juros e parcelas, e, em seguida, formalizar e avançar para o Banking ([00:05:14](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.2quvstg48rbc)).
  - **Proposta de Padronização de Sistemas**: A discussão tendeu à necessidade de usar os mesmos componentes e estruturas de sistema tanto para o *first loan* quanto para a reestruturação. Aurelio Saraiva, contudo, observou que, embora a esteira final seja semelhante, o início do processo é distinto devido a diferentes políticas de qualificação (PQ) e a necessidade de coletar dados adicionais (como contratos atuais e informações de inadimplência) para a reestruturação ([00:06:39](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.sfwb158febqw)).
  - **Uso de Orquestração e Loan Application**: Eduardo Costa propôs a padronização do fluxo usando uma ferramenta de orquestração padrão, como Tempor IO, que seria integrada ao Loan Application. A ideia é que o orquestrador defina as próximas etapas e crie tarefas no Loan Application, com sistemas separados reagindo a essas tarefas para realizar as atividades específicas de *first loan* ou reestruturação ([00:10:46](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.116gdifjesfr)).
  - **Componente de Reestruturação Dedicado**: Para a reestruturação, foi sugerido um componente separado, possivelmente chamado *Loan Restruct*, que reagiria às tarefas do Low Application para coletar dados, executar políticas no *Decision* e calcular a oferta ([00:12:11](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.jttkadgufyf9)). Esse componente, assim como os do *first loan*, terminaria sua função após o cálculo da oferta, permitindo que o orquestrador direcione a proposta para o componente de *Business Unit* (BU) para formalização ([00:15:04](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.40pu7gddgamy)).
  - **Recálculo de Ofertas e Mutabilidade de Dados**: Ronaldo Dias questionou se haveria um fluxo que acionaria o recálculo da oferta, comum em produtos como *Home Equity*, quando as condições mudam ao longo da esteira ([00:17:48](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.d5r7g0ltow1f)). Aurelio Saraiva confirmou que, nesse caso, a mesma tarefa de recálculo chegaria ao componente de reestruturação, que atualizaria o Low Application e permitiria que o fluxo da BU seguisse novamente ([00:18:57](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.uqfly8o5m521)).
  - **O Papel e a Opcionalidade de Acquisition**: Surgiu uma dúvida sobre o papel de *Acquisition* (Aquisição), especialmente em cenários como a reestruturação, onde o cliente já está na base ([00:24:33](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.u15tir853jbv)). Aurelio Saraiva afirmou que a nova jornada está sendo desenhada para ser independente de *Acquisition*, que hoje é usado para registrar informações de origem e marketing, mas não é uma dependência obrigatória para iniciar o fluxo ([00:23:07](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.fcsqufg6o65p)).
  - **Início do Fluxo em Low Application**: Eduardo Costa e Aurelio Saraiva concordaram que, se a etapa de *Acquisition* se tornar opcional, o Low Application poderia ser a primeira entidade preenchida, nascendo com uma subcategoria que definiria se é *first loan* ou reestruturação ([00:33:31](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.dlogxbrp2arj)). Para rastrear a operação de ponta a ponta, o ID do Low Application deveria ser propagado para todas as ações do sistema, fazendo sentido que ela seja criada antes mesmo da PQ ([00:37:40](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.civsv8dk3tg2)).
  - **Validação de Person e Risco de Dados Não Confiáveis**: O grupo discutiu a criação de Low Applications com referências a *Persons* (pessoas) não verificadas, o que acontece no *first loan*, mas não seria ideal na reestruturação ([00:39:53](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.4he2pmwxabsd)) ([00:42:51](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.yr9ahpqvy1w9)). A preocupação de André Paz e Vinicius Villar é que permitir que pessoas não verificadas iniciem o fluxo pode pulverizar o ônus da validação para os componentes subsequentes e introduzir riscos de manipular dados de um contrato ([00:47:17](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.jw34teifhne4)) ([00:53:00](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.hj133ahfy2jl)).
  - **Definição de Pessoa Verificada (Trusted)**: Foi debatido o conceito de *Person* verificada, onde a Person V2 pode não ser *trusted* (confiável). A validação de biometria foi citada por Renato Filippelli como um critério para marcar uma pessoa como *trusted* ([00:48:57](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.oj4ve920dke8)).
  - **Próximos Passos e Alinhamentos de Prazos**: Devido ao horário, a equipe decidiu agendar uma nova conversa para finalizar a proposta de arquitetura ([00:54:20](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.56awzt1nfxe7)). Renan Santos alertou sobre a questão dos prazos, pois a arquitetura baseada em orquestração ainda será construída e pode não estar pronta para receber todos os leads quando o projeto de reestruturação for lançado, mantendo a dependência de *Acquisition* no *first loan* por um tempo ([00:55:44](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.9n4uxv2ao81h)).
  - **Necessidade de Alinhamento com a Equipe de Acquisition**: Para resolver questões de campanhas de marketing para *Top Up* e evitar o pagamento de comissões indevidas a parceiros, Eduardo Costa sugeriu que a equipe de *Acquisition* seja incluída nas próximas discussões, pois eles atuarão diretamente no contexto de *Acquisition* ([00:56:48](https://docs.google.com/document/d/1ZoC0NrM3o4w2KEpiqdNc0N387ykZtoXGEC-hSvt5gfs/edit?ouid=108913238464406425154#heading=h.823pnfmzsqb2)).

### Próximas etapas sugeridas

  - Amanda Martins Castanheira agendará uma conversa para dar continuidade à discussão sobre a padronização das arquiteturas de estruturação e reestruturação, incluindo a presença de alguém do time de Acquisition.
  - O grupo discutirá a obrigatoriedade do Acquisition no fluxo e o problema da criação de leads Top-Up através do Lead Form para que não sejam criados leads Top-Up para os parceiros.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XGx582gxYRVQVvBHTWriDxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 19 de fev. de 2026

## Componente Estruturação/Reestruturação+Originação - Transcrição

### 00:00:00

   
**Amanda Martins Castanheira:** Bom, obrigada pessoal por entrarem nessa conversa. A ideia a gente falar, a gente começou a falar aqui no programa de estruturação e reestruturação de empréstimos junto com o timec, muito sobre a arquitetura que a gente tá pensando para essa pr colocar dados aqui. Aí a gente ficou em dúvida como isso vai ser também com a originação first, tá? Por isso que a gente pensou em trazer todo mundo aqui para falar,  
**Ivan Domingos Francisco:** Tá dando,  
**Amanda Martins Castanheira:** a gente pode não precisa colocar,  
**Ivan Domingos Francisco:** Opa, opa, minutinho só,  
**Amanda Martins Castanheira:** tá?  
**Ivan Domingos Francisco:** mana. Tá dando um retorno aí.  
**Amanda Martins Castanheira:** Barulho,  
**Ivan Domingos Francisco:** Isso vai tá melhor.  
**Amanda Martins Castanheira:** que talvez na hora de criar você Ah, e aí apareceu só aqui em resposto que a gente alinha esse fluxo de originação com o programa de estruturação para que a gente consiga analisar. Eu tenho aqui o vou compartilhar se tiver muito barulho você me fala que você abriu aqui a relator  
**Aurelio Saraiva:** É,  
**Amanda Martins Castanheira:** precisa ver o responsável.  
**Aurelio Saraiva:** tá, tá bastante barulho, Amanda. A gente tá escutando bastante a pessoa atrás aí.  
   
 

### 00:00:56

   
**Amanda Martins Castanheira:** Tá bom, eu vou mudar aqui de sala, aí eu já volto, tá?  
**Aurelio Saraiva:** Obrigado.  
**Ivan Domingos Francisco:** Tranquilo.  
**Amanda Martins Castanheira:** Voltei. Acho que agora tá melhor, né, Elisa? Bom, então nosso programa de estruturação, reestruturação, estamos pensando no fluxo, na arquitetura disso e como que vai ser junto com a originação, com a nova estrutura também que tá sendo criada. Por isso que chamamos todo mundo aqui para ter uma visão eh desses dois temas. Nós começamos a fazer esse desenho aqui. Vou apresentar que tá aqui no M que é como vai chegar os clientes até nós. Então, a gente tem aqui alguns usas fortilap, eh estruturar um cliente adimplente, reestruturar inadimplente, são alguns exemplos, tá? Teríamos um PQ de elegibilidade, então a gente precisa entender quem é elegível para essas ações para poder seguir na jornada. Então, quem tá elegível para um postil, um tupá, para estruturar, reestruturar. Depois disso, a gente tem eh a parte de canais, então teríamos uma jornada via app, via web, WhatsApp, CRM, parte de comunicação, backoffice recupera, a parte de cobrança que a gente usa, eh, seria também essa alimentado pela elegibilidade dos contratos.  
   
 

### 00:03:36

   
**Amanda Martins Castanheira:** E aí, onde que vocês entram? E porque a gente tem essa conversa, nós temos uma parte de acquisition que antes até a gente num desenho anterior tava mais para cá no fluxo e a gente tem uma parte de estruturação, reestruturação, que é realmente o nosso nosso maior componente aqui que vai ser o coração, vamos dizer, da reestruturação. Depois Negociation Hub, toda a parte de oferta, análise de crédito, long Bus, workfold das Bus, banking, tá? Um um fluxo simples, mas pra gente ter uma ideia macro. E o tema principal aqui é a conversa mesmo de acquisition, como que a gente encaixaria eh parte de aquisição junto com for antes da parte de estruturação, depois, como que vocês também estão pensando na originação do lado de vocês. Eh, a conversa, acho que é isso. Paz, o Edu não sei se Edu tá aqui para dar também um contexto mais técnico. Quiserem complementar, a gente fala.  
**Eduardo Costa:** Eh, bom, é isso. A gente tava começando a fazer algumas conversas focado em muito como seria a experiência de reestruturação, quais seriam os sistemas que a gente usaria. E a gente já recebeu alguns questionamentos nos nas nos primeiros desenhos que a gente compartilhou, que era justamente por que o fluxo de reestruturação ele vai ser tão diferente de estruturação, no sentido de por que que um cenário ali de primeira originação ele vai por um caminho,  
   
 

### 00:05:14

   
**Eduardo Costa:** ele usa X sistemas e quando é reestruturação, a gente vai por um outro caminho e usa outros X sistemas. Considerando que existe meio que um padrão de antes de chegar paraa BU ou até chegar lá para contrato e banking, tem um processo que é muito parecido entre essas duas operações, que é uma vez que um cliente, um lead, ele demonstrou interesse, seja em first low ou reestruturação, a gente precisa rodar algumas políticas de elegibilidade, de crédito. Depois a gente precisa fazer um cálculo da oferta para de fato mostrar para essa pessoa quais seriam as condições, né, da operação interno de taxa de juros, parcelas e tudo mais. Isso vai existir nos nos dois fluxos, né, de estruturação e estruturação. E só depois que de fato tiver oferta, já tiver feito todos os critérios de crédito, a gente meio que vai avançar. Isso vai chegar numa esteira da BU, no sentido que a BU ela pode executar verificações de formalização, etapas de validações adicionais para no fim chegar numa etapa ali de contrato que a gente também quer deixar isso padronizado, né? O o fluxo de contrato de bank e assim sucessivamente. Então, eh a gente começou a ter essas dúvidas, né? se a gente não conseguiria ter um fluxo mais próximo, né, de uma primeira originação e reestruturação.  
   
 

### 00:06:39

   
**Eduardo Costa:** E a gente trouxe algumas pessoas porque a gente sabe que eh agora a partir desse trimestre, né, e ao longo do ano, a gente vai começar a reescrever algumas experiências de primeira originação, começando por autoequity. Então, eh, acho que seria legal a gente, eh, só compartilhar essa visão para a gente tentar chegar numa solução mais próxima, né? Então, que que que os dois fluxos eles pudessem passar ali por sistemas eh parecidos, que a gente tivesse de fato uma padronização e para que eles não fossem tão separados. Acho que acho que de contexto é isso.  
**Aurelio Saraiva:** Bom, eh, eu acho que assim, em termos de sistemas, a gente deveria estar realmente caminhando para ser usar os mesmos componentes, mesmas estruturas, assim, sabe, mesmo, eh, as mesmas aplicações, tá? Eh, só que eh por mais assim, no final a esteira ela acaba sendo igual tanto para first low quanto para para reestruturação, tá? Acho que muda é o começo. Só que o esse começo, né, eh, para mim ele ainda ele ainda é distinto, tá? De um first long e de um eh e de uma reestruturação, tá? Por quê? Eh, porque eu não vou ter a mesma PQ analisando first law e reestruturação.  
   
 

### 00:08:08

   
**Aurelio Saraiva:** Eu tenho critérios diferentes para analisar o que que é um first law, o que que é uma eh uma reestruturação, sabe? Então, eu já tenho bifcação aí em termos de política. Aí depois é eh para eu fazer o first low, basta eu ter uma um ID de uma garantia, uma placa de um carro. Para eu fazer reestruturação, não. Para reestruturação eu ten que bater na estrutura de contract, pegar o contrato atual, pegar informações talvez de fundo, né? E informações sobre nadencia e aí então usar essas informações para fazer uma oferta. Então assim, a parte, então assim, eu tenho um uma pequeno um pequeno fluxo aí, né, de de regras, sabe, que são distintos entre reestruturação e longão. Por mais que a nível de interface pro cliente pareça a mesma coisa, no final o cliente tem uma uma oferta, no final eu apresentei uma oferta pro cliente, né? O cliente selecionou, a partir de eu selecionar a oferta, eu sigo o fluxo que tecnicamente é aí sim é igual, né? Mas esse ponto por baixo aí, eh, eu ainda vejo com uma distinção aí, tá, desse, dessa, desse ponto aí, tá?  
   
 

### 00:09:18

   
**Aurelio Saraiva:** Eh, o que a gente tem que fazer é aproximar os componentes em si, sabe? Não criar soluções separadas aí que não se conversa, tá? E aí eu acho que entra o orquestrador e entra lication no caminho aqui, né? Fala, Ed.  
**Eduardo Costa:** Eh, eu posso compartilhar a tela? É no mesmo board, mas eu fiz um desenho mais para baixo.  
**Aurelio Saraiva:** Угу.  
**Eduardo Costa:** Eh, eu acho que é mais fácil eu compartilhar por aqui.  
**Amanda Martins Castanheira:** Vai lá,  
**Eduardo Costa:** Então, eu tava fazendo um rascunho e eu também consegui conversar um pouco antes essa agenda com Aurélio. Eh, nada disso tá definido. Acho que isso é para ajudar a gente a ter essa discussão. Eu imaginei que acho que nesses dois fluxos de estruturação e estruturação, a gente vai ter meio que a parte de aquisição, aí depois a gente vai ter a parte de, sei lá, elegibilidade, crédito e oferta que vai ser comum, né? Aí depois a gente tem uma esteira de BU e depois a gente tem a parte de banking fund, né? Eh, acho que como a Amanda mostrou, a gente vai precisar ter uma pré-P, digamos assim, que muitas vezes é uma parte de eh principalmente reestruturação para ver quem que já vai tá, quem que vai ter disponível, né, determinadas opções, né?  
   
 

### 00:10:46

   
**Eduardo Costa:** Então isso vai acontecer até offline de antes de das pessoas iniciarem o fluxo. Uma coisa que eu concordo que a gente tem que conversar melhor é se o sistema que hoje a gente armazena os leades do first law que a aquisição, se faz sentido a gente deixar armazenado também solicitações que venham de reestruturação, nem que sejam só como uma padronização do fluxo, mas acho que isso a gente precisa conversar. Mas eu entendo que se a gente seguisse para esse caminho de de ter um como se fosse um lead padronizado, né, seja fortil reestruturação, a gente iria entrar nessa bifurcação que a gente teria os dois cenários. Quando a gente fala de primeira originação, tem uma coisa que tá sendo discutida e meio que já tá eh decidido e por esse caminho, que é a gente usar uma ferramenta de orquestração padronizada, tá? E a ideia não é criar um sistema do zero, escrever todo um um fluxo de orquestração ali, regras de orquestração, mas sim usar uma ferramenta de mercado. E a ideia é que a gente vai usar o Tempor IO, que ela é uma ferramenta openar, mas você também consegue contratar ela no modo enterprise aí ter vários benefícios. E a ideia é que esse orquestrador do temporalo, ele ele seja integrado a low application para que ele faça as regras ali de quais são as próximas etapas que tm que ser feitas.  
   
 

### 00:12:11

   
**Eduardo Costa:** Eh, isso vire tarefas que vão ser cadastradas em low application. E aí a ideia é que tenha sistemas que reajam a essas tarefas pendentes de low application para de fato fazer ali as atividades. Então isso já tem sido discutido e a ideia é que na primeira originação vai ser feito dessa forma. Então, acho que vale a gente conversar aqui se a gente não deveria usar o mesmo padrão para reestruturação. Só que como Aurélio falou, por mais que a gente tenha uma etapa meio parecida aqui, que é, ah, beleza, eu preciso verificar critério de elegibilidade, crédito e oferta, na prática é diferente, né? A rodar essas políticas e calcular a oferta no first low de de home é de um jeito, de alto é outro. em reestruturação é diferente porque eu preciso eh coletar dados adicionais. Então, eh por mais que tivesse uma padronização em relação a aonde vão estar as regras de orquestração e aonde vão ser criadas as tarefas,  
**Aurelio Saraiva:** Ja.  
**Eduardo Costa:** que seria esse orquestrador e a application, a gente poderia ter sistemas separados, tá? para que eles reajam a essas atividades e eles executem de fato o que precisa ser feito. Então, por exemplo, paraa estruturação, a gente tava dizendo que a gente teria que ter um sistema que ele de alguma forma ali trigasse alguns componentes para que conseguisse coletar os dados necessários, executasse as políticas, calculasse a oferta.  
   
 

### 00:13:44

   
**Eduardo Costa:** Inclusive a gente tem tá com dúvidas em relação ao nome desse componente, mas um dos que foi cotado é esse long restruct. Então imagine que por mais que passou num fluxo de orquestração, a gente já criou a low application e tem tarefas que precisam ser feitas, é esse sistema que é o long restructor queria reagir a essas tarefas e aí ele poderia se integrar ali com os componentes que são necessários, eh dados ali de negociação, ele poderia eh executar políticas no decision, né, que aí vai no crio, ele poderia calcular a oferta. Então, eh, isso seria meio que padronizado. Do mesmo jeito que quando chega um for low, né, ou seja, a primeira originação aqui é mais claro que é até mais fácil justificar uso de aquision, mas enfim, vai chegar aquision, vai chegar um first low, a ideia é que assim que chegar um pedido de first la low, vai ser criado o valor application e aí vão ter tarefas a serem feitas, como por exemplo, ah, se chegou um first load autoe equity, eu preciso rodar uma política de elegibilidade. Então, teria um componente eh específico para isso da BU, né? Por exemplo, o nome aqui tanto faz, tá? Mas o componente que ele vai reagir essa tarefa que tem que ser feita e aí ele que vai executar de fato qual que é a política que tem que ser executada.  
   
 

### 00:15:04

   
**Eduardo Costa:** Eh, ele vai fazer o cálculo da oferta, assim como o componente de reestruturação fez algo parecido. O que tem comum é que tanto no first low quanto em low restructure, eles vão reagir a tarefas que vão vir de low application e uma vez que eles terminam essas tarefas eles não precisam se preocupar em como isso vai chegar na BO, porque a ideia é que o orquestrador junto com o application que faça eh esse fluxo. Então, eh, uma vez que esses temas terminaram de realizar as tarefas, o orquestrador ele vai definir: "Ah, agora que essas tarefas terminaram, a gente pode mandar essa proposta para BU." E aí imagine que o orquestrador ele cria uma tarefa em lw application, que é, não sei, eh, eu tenho aqui uma proposta com crédito e oferta calculada. Isso, seja de fertilow, seja de reestruturação. Para essa nova tarefa, caberia os componentes da BU reagirem a isso, não mais reestruturação, porque nesse contexto reestruturação já fez o seu papel. E aí são esses componentes da BU que eles vão fazer o que a gente tá falando de as etapas de formalização, né? Só conferir se precisa fazer de novo biometria, documentos, tem que fazer vistoria, seja lá o que for. É algo que a BU vai definir ali, né? Eh, e aí essas tarefas também podem entrar nesse orquestrador para no final a mesma coisa.  
   
 

### 00:16:27

   
**Eduardo Costa:** Uma vez que a BU terminou as tarefas, isso volta para um fluxo de orquestração, vai ser gerada uma nova tarefa que agora é a parte de contrato. E aí o componente de contrato, ele vai reagir a isso, ele vai de fato executar alguma política, ele vai gerar experiência de contrato para no fim terminar ali em banking, que eh isso vai ser meio que padrão, né? Então, independente de ser primeira ordinação e estruturação, a ideia é que isso aqui não vai mudar, né? Ou seja, vai chegar algo paraa BU, uma proposta que já tá aprovada e já tem as condições. Ela vai construir a experiência pro cliente, vai fazer etapa de formalização e depois vai seguir para contrato e bem. Então, o que a gente tá tentando chegar um consenso e conversar é se essa etapa aqui de elegibilidade, crédito e oferta, a gente consegue se aproximar mais. Não é que vai ter um sistema que ele vai saber executar fortilon, reestruturação, todos os produtos, mas que a gente se aproxime em relação a padrão de orquestração, no application como entidade de ponta a ponta, eh, mas que ainda tem alguma autonomia de ter um um componente menor que ele de fato vai pregar algumas ações. Então, isso aqui é um rascunho, né, que que eu comecei a fazer depois eu conversei com Aurélio e até pra gente ser mais produtivo aqui na conversa, mas enfim.  
   
 

### 00:17:48

   
**Eduardo Costa:** Eh, acho que a gente pode agora tirar dúvidas e tentar evoluir em cima disso.  
**Ronaldo Dias:** Boa.  
**Aurelio Saraiva:** Ah.  
**Ronaldo Dias:** Eu acho que faz bastante sentido, tá, Edu? Eh, acho que só um ponto, talvez até por simplificação do desenho aqui, você colocou mais linear, né? Eh, acho que só um ponto que a gente precisaria pensar, eh, sei lá, em revisões da oferta, coisas, eu não sei se isso acontece em todos os produtos, mas em home é bem comum, né, as condições irem mudando ao longo da esteira. Eh, e a gente precisar recalcular essa oferta, não teria um fluxo que eventualmente acionaria de novo esse cálculo de de oferta ao longo da esteira, uma vez que já de certa forma embarcou na BU, né? Aí para não ter duplicidade, acho que faria sentido acionar o o serviço que calculou a oferta inicialmente ali, né? A gente não tem isso replicado.  
**Aurelio Saraiva:** É, eu acho que aí é é a tarefa, né? e tal assim, a mesma tarefa vai chegar talvez duas vezes, tá? Talvez com recalcule da vida, né? Quem vai recalcular é a o long restruct ali que tá fazendo o cálculo da oferta de reestruturação, né?  
   
 

### 00:18:57

   
**Aurelio Saraiva:** E aí uma vez que chegou a tarefa, ele vai atualizar a lli e segue a vida. A única a única ação que ele tem que fazer é executar a tarefa e atualizar no application. Depois aí segue o fluxo na B novamente, né?  
**Ronaldo Dias:** Boa.  
**André Paz:** pensando na ideia dos componentes reusáveis para eles serem orquestrados, aí eu ia fazer uma sugestão da gente, na verdade avaliar se não faz sentido a gente entender esse fluxo como descarta a oferta vigente, mas cria uma nova oferta, refaz o o fluxo reaproveitando dados da anterior, porque o o problema da gente criar o fluxo com essa mutabilidade dos dados ali, é porque de fato a gente tem que depois retrigar uma série de reanálises e etc. Aí é é uma das fontes da das confusões que acho que a gente tem hoje, já que a gente tá redesenhando tudo, talvez fosse o momento da gente repensar se de fato uma oferta deveria ser recalculada ou se não deveria ser calculada uma nova oferta, já que a anterior no meio da esteira foi entendida como necessidade com necessidade de alteração.  
**Aurelio Saraiva:** Ah, aí essa é estratégia da execução ali, tá? Para mim pode ser um ou outro aí, né? O único ponto porque assim, no final qualquer uma das as soluções aí vai atualizar a L application com a oferta para seguir o fluxo, né?  
   
 

### 00:20:20

   
**Aurelio Saraiva:** Qualquer um do cenário vai atualizar Long Application que tem que seguir o fluxo da BU, formalização e outras informações para saber se tem que reagir de alguma forma diferente,  
**André Paz:** Угуm.  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** Eh, no caso do novo consignado, tem a etapa que entra no canal da CTPS, né, que é o aplicativo do governo. Ele não passa por acquisition hoje. Então, não sei se se isso tava mapeado, mas pelo que eu tô entendendo, todo mundo passaria por acquisition ali, né? Não sei se é uma premissa atual ou não, mas só dizendo que tem etapas ali do não vou conseguir nada que hoje não passam por aqui no caso de de entrada de proposta via carteira de trabalho,  
**Eduardo Costa:** É, eu tenho  
**Renato Filippelli:** né? Mas no fluxo dentro da IF que a gente tem o Lid Form,  
**Eduardo Costa:** Uhum.  
**Renato Filippelli:** aí sim passa. Yeah.  
**Eduardo Costa:** É, eu tenho bastante dúvida mesmo sobre acquisition ser um pré-requisito, porque tem cenários que é útil entrar por ele, né? quando é a primeira originação, principalmente quando vem pela web ali ou até fluxos de parceiros. Eh, é um sistema que ele armazena várias informações de origem. No caso da web, ele armazena informações de marketing, de campanhas que são feitas.  
   
 

### 00:21:42

   
**Eduardo Costa:** São informações que a gente não tem outros sistemas que t onde armazenar, né? Então tem seu valor. Eh, mas tem outros cenários que ou a gente tá jogando em acquisition só para meio que ter registrado. Então o caso de f de consignado é meio assim, né? a gente joga em aquisição, mas se não passasse por lá não teria, não mudaria nada no fluxo. E os casos de reestruturação, também tenho muita dúvida se deveria ser uma obrigação passar por lá, porque é meio é um cliente que já tá dentro de casa, a gente já consegue saber qual que é a origem dele, etc. Eh, mas assim, tem vantagens também de ter tudo em acquisition, pelo menos pro pessoal lá de marketing, de campanhas e tudo mais, uma vez que tudo tá centralizado o mesmo sistema, a mesma base, eles têm um acompanhamento melhor, assim, mais padronizado. Então, eh, qualquer, qualquer proposta que seja criada de qualquer produto, se isso tá vinculado a um link de aquisição, eles conseguem fazer alguns estudos ali e tudo mais, mas eh eu tenho muita dúvida eh dessa parte aí de aquisição, né? Mas é é algo pra gente entender aí se seria algo opcional ou não, porque pelo menos na primeira ordinação de out home existe proposta sem um leading acquisition.  
   
 

### 00:23:07

   
**Eduardo Costa:** Inclusive ele é o trigger para começar a a proposta, criar um application e tudo mais. Essa não é uma verdade e é consignado, né? Porque na IF não é obrigatório e também na CPF não tem.  
**Aurelio Saraiva:** Eh, acho que tem Edu comentou, tá? Mas a o a jornada que tá sendo feita nova, tá, ela ela não depende de aquisition, tá? Ela foi feita para ser para ser independente, tá? Ela funciona 100% ainda, cara? Não funciona porque eu preciso de alguns dados que vem ali, tá? Mas eu poderia imputar eh informar os dados, por exemplo, CPF da pessoa eh e outras informações de placa do carro. De qualquer forma, poderia abrir no app um novo formulário, né, que pergunte perto da pessoa, qual que é a placa do carro, qual que é a renda e start e inicia o fluxo. Eu não preciso de aquisition aqui, tá? Esse é um ponto que tá sendo desenhado, tá? Eh, via WhatsApp, qualquer canal aí eu poderia iniciar. Eh, hoje a gente acaba passando por ali porque tem uma série de de fluxo de dados que tá sendo coletado e a gente tá reaproveitando, tá?  
   
 

### 00:24:33

   
**Aurelio Saraiva:** Mas não existe uma dependência, tá? Não é uma etapa seosa, eu sou obrigado a passar para aquisition para começar a nova jornada. Não, eu posso iniciar a nova jornada sem passar proquisition. Não significa que a hora que a gente iniciar a jornada a gente não vai não não registre aquis uma informação que entra no lead, como documentou, né, o Ronaldo também para ficar trackado, né, como acontece consignado. Consignado o lead não começa em aquisi em nenhum em nenhuma em nenhuma situação, nem mesmo a situação que o que vem por fora da carteira. Primeiro se cria a jornada e em paralelo a gente registra e aquis. Não é uma obrigação, né?  
**André Paz:** Essa foi uma das dúvidas que surgiu ali da conversa passada que trouxe trouxe a gente aqui. É até uma uma coisa que eu queria entender melhor ali, o que que é o papel de acquisition e o que que é o papel de long. Aí foi uma das dúvidas, porque quando a gente começa a falar que a gente vai registrar um lead para um pedido de alteração de parcela, a minha cabeça dá uma bugada. Eh, seria o cenário da gente falar que tudo estaria passando, todas as jornadas teriam que estar passando por acquisition. Eh, me parece estranho a gente querer armazenar um lead de um cliente que abriu o app e pediu uma uma simulação de um pula parcela, por exemplo.  
   
 

### 00:25:50

   
**André Paz:** Eh, fica estranho para mim. Eu queria entender o que que que é o papel de cada um dos dos componentes, porque parece que a gente tá misturando  
**Aurelio Saraiva:** Eh, eu não sei te responder, tá? Eh, Aquis realmente tem essa esse ponto de de dúvida aí, tá? Para mim ele faz sentido no lead que vem de mar aberto web, né? Eu tô captando via lead page, né? E aí entra no nosso site experiência. Mas uma vez que eu tô dentro do aplicativo, para mim não faz muito sentido. Por que que eu vou dentro da Quisition? Sabe, eu já conheço a pessoa, já sei quem ela é, né? Eu já sei que o canal é o é o mobo, né? Então fica meio estranho, né? Talvez é uma conversa que a gente tem que ter evoluir ainda com o time de aquis. Não vamos responder aqui, né? Por isso que a gente tá fazendo o processo nov aqui sem depender de aquisio, sabe? Eu poderia startar sem pisto. Eu continuo registrando em paralelo lá porque eu ainda não sei o futuro, mas eu não tô querendo uma dependência com com essa com essa com esse componente, né?  
   
 

### 00:26:56

   
**Aurelio Saraiva:** Tipo, até porque reestruturação,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** por exemplo, reesturação, eu tô partindo de uma pessoa que eu já conheço. Eu não tenho que perguntar o CPF, o nome da pessoa e qual que é o a placa do carro da pessoa. Já tenho isso internamente. Eu vou simplesmente pegar essa informação e vou criar uma LOL application com essas informações que eu já conheço. Ou seja, vou iniciar o fluxo a partir da da jornada, não através de aquis.  
**André Paz:** Então, a confusão nasce quando a gente chama topup de reestruturação também e lembra que a gente faz campanha, que aí eu foi acho que aonde a coisa deu uma bugada.  
**Aurelio Saraiva:** É, é por causa da estrutura como tá hoje, né, que aí é acaba tendo as campanhas, né, e acaba entrando pelo pelo lead form e do mesma forma que tá hoje, né? Por quê? Porque a gente não tá padronizado, não tem uma estrutura centralizada, né?  
**André Paz:** Uhum. Mas aí a ideia  
**Eduardo Costa:** É, eu lembro, por exemplo, de conversas que eu não tenho certeza, mas em autoequity antigamente a pessoa ela já tem um contrativo e na verdade ela é um topup.  
   
 

### 00:27:55

   
**Eduardo Costa:** Ela se ela entrar no lead ela iria preencher tudo até o final, a gente iria deixar aí quando entrar na esteira a gente ia falar: "Opa, é um top, deixa eu tratar de jeito diferente". Tinha até uma ideia de se ele preenche a primeira tela, eu já tenho os dados mínimos ali, eu já conseguiria ver se ele é um top. E aí construir uma experiência diferente ou até mesmo direcionar ele pro app, alguma coisa assim. Não sei se isso evoluiu, mas eh é um problema. Hoje a gente não tem as jornadas separadas, né? Mas o PAP deveria ter essa diferença de fluxo.  
**Ronaldo Dias:** อ  
**Renan Santos:** Boa. Essa ideia ainda existe, tá? Acho que não foi 100% implementado, assim, a gente chegou a avançar um pouco no ano passado, eh, para tentar tratar melhor o que a gente chama de returning, né? Le returning, que a gente já tem os dados. L return é um exemplo de o que já preencheu os dados comigo, não tem contrato ativo, mas eu já tenho esses dados registrados e eu não precisaria pedir de novo. E o top é um outro exemplo já de alguém com contrato que é mais forte ainda, porque eu já tenho todos os dados validados dessa pessoa, dependendo do prazo, obviamente, de qualidade essas formações.  
   
 

### 00:29:08

   
**Renan Santos:** Eh, mas existia essa ideia, a gente não avançou muito, tá? Hoje ainda é possível uma pessoa que tem contrato com acreditas acessar de for preencher os dados dependendo do cenário. E quando ele vai pra low application que deixo que o André comentou a diferença,  
**Ronaldo Dias:** M.  
**Renan Santos:** né? Então são fases ali, ele vai criar primeiro aquision, a criação daquisition vai disparar um evento pra gente iniciar a criação da low application, resumindo bem. E ali nessa antes de criar a low application a gente vai verificar se a pessão top ou não, ao invés de verificar lá no início, sabe? E mas é uma coisa que a gente discutiu bastante ao longo do tempo aí, não avançou sobre o fato de acquisition existir,  
**Ronaldo Dias:** Ja.  
**Renan Santos:** tá? Eu acho que é uma coisa muito mais histórica essa p de aquisi aí, tipo, no passado fez sentido e eu tô com o que o Aurélio comentou, tá? Tipo, eh, não é necessário, ela existe, tá ali, a gente usa porque ela ela tá ali, tipo, é um é uma estrutura que a gente tem, mas ela não é totalmente necessária, né? Na prática, hoje a gente copia a maioria dos dados de acquisition para L application. A gente faz uma cópia dos dados para L application.  
   
 

### 00:30:08

   
**Renan Santos:** E aí é o que o Edu comentou, tá? Tem dados que a gente não copia, dados de marketing, dados, alguns dados que não existem na L application, que só existem em Acquisition, que talvez podem ser úteis, principalmente para essa questão de marketing, de eh identificação de onde o lead veio de origem para sinalizar campanhas, esse tipo de coisa que hoje a gente não teria no application. Então tirar aition acho que é profissional, mas teria que entender o que fazer com isso, se isso passaria para application, se isso passaria para, sei lá, um componente novo só para armazenar dados de marketing ou qualquer quaisquer outros dados que a gente tem ali  
**Ronaldo Dias:** อ  
**Renan Santos:** que que não estejam nesse escopo, tal, mas é discutível mesmo ter ou não ter essa esse serviço também. M.  
**Marcelo Rodrigues (Marcelinho):** É, essa questão de top dá para criar até pelo parceiro, né? E inclusive a gente paga o parceiro quando o lead entra pelo top lá, tipo um lead nosso já e ele pega top ali e tem indicador de parceiro. O que que eu vejo ali de acquisition, né? Ele serve muito como um padronizador de início de esteira. Eu acho que basicamente isso. Mas eu concordo com essa visão que, pô, de repente a gente só estrutura para melhor como é que é esse início de esteira e padronizar e tudo se resolve.  
   
 

### 00:31:14

   
**Marcelo Rodrigues (Marcelinho):** Porque, por exemplo, nem a ele tem um a regras de embargo, por exemplo, ele depende da BU, então uma configuração da BU para ele saber se pode ou não abrir esse lead ou se reaproveita um lead  
**Ronaldo Dias:** อ  
**Marcelo Rodrigues (Marcelinho):** existente já. Então, acho que realmente é uma funcionalidade que ficou meio ali histórica, né? Eh, aí só um cuidado que a gente tem que ter com top é que tem uns fluxos também que não são autenticados.  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** Então, a gente não pode simplesmente chegar e falar: "Ah, você tem um top aqui". que você tá abrindo para uma pessoa que você não sabe se realmente é ela, ela pode estar jogando a placa de uma outra pessoa e de repente você falou que ela tá em empréstimo, entendeu? Você vazou informação do que ela tem um empréstimo na acredita. Então tem umas coisas que tem que olhar mesmo meio da jornada. Então a gente tem essas limitações, tá? M.  
**Ronaldo Dias:** Boa. Ia trazer só que em home a gente avançou nesse ponto que vocês comentaram de do plano de auto. Então, quando o lead vem pelo app, ele não, e ele é um top, por exemplo, ele já cai numa tela de oferta que a gente já tem uma oferta pré-definida ali numa lista que Credit Strategy gera, né?  
   
 

### 00:32:16

   
**Ronaldo Dias:** A gente mostra uma oferta inicial de valor pré-aprovado para ele. E aí a gente manteve porque acho que, sei lá, não se questionou tanto, talvez por padronização, coisa do tipo. Eh, cria-se um lead aquis, um lead bem magro. Acho que ele basicamente deve ter, sei lá, o CPF do cliente, algum identificador do cliente, alguma coisa assim, e emite um evento específico paraa BU. E aí a gente cria o lead com base no contrato anterior. Então o trabalho ficou todo do lado da BU, tipo Acquisition tem só o papel de sinalizar e mandar um evento pra gente de que um lead de top foi criado, né? Na web tem um fluxo semelhante também. Então, o cliente Topap quando ele preenche a primeira tela, eh, o lead form ele pergunta se ele quer reaproveitar o cadastro que ele já tem no contrato anterior ou criar um novo. Se ele cria um novo, ele entra bem semelhante a Fertilow, mas se ele quiser reaproveitar, ele cai exatamente nesse cenário. Então ele cria um dado de um cliente bem magro, né, em acquisition e a gente recria com base no contrato anterior, ignorando o que o cliente eventualmente preencheu no step do lead form. Então tem um pouco desse efeito. A gente fez alguns testes para return também home de recriar automático com base no último cadastro, mas não foi positivo.  
   
 

### 00:33:31

   
**Ronaldo Dias:** A recência do dado no caso de return teve um efeito melhor de conversão em crédito do que eh o ganho que a gente talvez teve de usabilidade ali. Então, só para dividir com vocês, pelo menos a gente não conseguiu encontrar um resultado legal eh de reaproveitamento de dados do lead form.  
**Eduardo Costa:** É, mas eu acho que a gente tá indo mais concordando que a a aquisição tem muito contexto histórico das coisas como são hoje. Eh, ele pode continuar existindo no curto médio prazo, mas ele não precisaria ser algo obrigatório, pelo que eu entendo, principalmente no cenário de reestruturação, que eu concordo com o pais, assim, é bem estranho um cliente que tá dentro de casa e ele quer fazer uma mudança e um contrato, a gente criar um lead, né? É como se a gente tá rebaixando ali o nível do da pessoa, né? Ela já é um cliente, ela não precisa voltar a ser um leader para começar uma proposta. Então, acho que pode ser algo opcional, né? Não, pode ser um lugar onde a gente deixe alguns dados separados inicialmente, mas eu entendo que se acquisition ele passa a ser opcional, aí talvez a primeira entidade ali que ela vai ser preenchida desde o começo seria a própria low application, né? E lembrando que hoje ela é bem flexível, a gente consegue preencher com dados bem resumidos.  
   
 

### 00:35:01

   
**Eduardo Costa:** Eh, talvez o que a gente vai ter que evoluir é que hoje na L application a gente basicamente informa qual que é o o produto. A gente fala se é auto, se é home, se é consig, se é autofim, autoequit, mas a gente não tem assim um como se fosse uma subcategoria, né, que a gente falaria, ah, isso é uma reestruturação com uma operação X ou isso é um first low, etc. Então acho que se a gente evoluir para logo do início, a gente ela já nascer com uma subcategoria, né? Eh, sei lá, a gente já poderia criar já no caso de reestruturação já falar qual que é o contrato original, qual que é o produto, qual que é a operação, alguma coisa assim. Aí eu entendo que talvez entraria nesse fluxo, né? Toda vez que entrou uma L application nova, a gente teria alguns processos de orquestração, aí iria entrar no processo A, B ou C e aí começariam a ser criadas essas tarefas em low application e a gente teria os sistemas reagindo essas tarefas e fazendoas como se fosse o microfluxo ali, né? Então, orquestrador e allication é mais para definir o macro, mas o micro ali aí seria separado ainda. Eu eu talvez ainda precisaria ter um componente de reestruturação, porque calcular crédito e oferta para reestrução é bem diferente do que seria em first low.  
   
 

### 00:36:28

   
**Eduardo Costa:** Mas é isso aí, reagiria as tarefas e conforme ele vai completando as tarefas em low application, o orquestrador ele vai seguindo e pedindo novas tarefas. A diferença é que talvez a próxima tarefa já não seja algo que esses componentes aqui vão reagir. Long restruct não vai fazer nada. Talvez já vai ser uma tarefa que a BU já vai reagir e entrar dentro da esteira dela. Pelo entendi conversando com Aurélio, né, tentando trazer o que tá sendo esperado para a nova esteira de autoequit, tentando adaptar aqui paraa reestruturação. Acho que poderia funcionar mais ou menos dessa forma.  
**Aurelio Saraiva:** E aí, ô Marcelinho, até aproveitando que que a gente conversou antes ali, eh, essa primeira etapa aqui talvez se encaixe muito bem como um subworflow. sabe? Então, como é que é o workflow de first flow, workflow de reestruturação e depois segue o workflow principal novamente, né? Eh, com fluxo da B, né? Assim, só pra gente explorar essa essas opções aqui, né? Mas eu acho que se encaixa bem no que a gente tinha conversado.  
**Renan Santos:** Eu ia tirar uma dúvida só, voltando um pouquinho no assunto da LAP versus Aquisition ali.  
   
 

### 00:37:40

   
**Renan Santos:** Hoje em alta a gente só cria LAP e depois da PQ é aprovada. Eh, isso a gente faz só por contexto histórico ou tem alguma limitação? Porque, por exemplo, eu posso não ter PI de aquision, mas eu ainda preciso de um canal de aquisição lead form, que eu preciso perguntar os dados paraa pessoa. Eh, eu poderia já começar a low application lá no início, perdendo os primeiros dados para essa pessoa, já eh iniciar uma low application. Existe alguma limitação nesse sentido de alguma aprovação já?  
**Aurelio Saraiva:** Não, a gente tava até falando sobre isso aí. Provavelmente a gente deve criar long, talvez faça sentido, a gente tem que discutir um pouquinho mais eh antes da l da PQ já tá  
**Renan Santos:** Вот.  
**Aurelio Saraiva:** por tá. Isso é acho que é um ponto importante, é que a gente gostaria de que o ID da L application daquela solicitação, ele fosse propagado para todas as ações que existe eh para qualquer sistema de acreditas, sabe? Então quando eu vou rodar uma PQ mais é que uma política e eu tenho uma externo IDOID vai ter qualquer política, qual que é a L application que tá associado elegibilidade, qual que é a Long application coletor de documento, qual que é a Long Application associado.  
   
 

### 00:38:50

   
**Aurelio Saraiva:** Então assim a gente consegue rastrear, né, eh, naquela operação, né, tudo que foi executado na plataforma. Por quê? Porque tem um ID único de ponta a ponta. Então faz bastante sentido a gente ter a a Long Application, inclusive antes da da PQ ser executada,  
**Marcelo Rodrigues (Marcelinho):** É, e além de manter o histórico,  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** né? Porque hoje a gente não tem histórico para trás. Application, ela nasce com um monte de dados que na verdade foram evoluídos em acquisition, né? Por exemplo, quando você chega na application falando de auto, por exemplo, ela tá parcialmente incrementando. Aí quando terminou no lead, ele cria uma application completa, mas você não tem um histórico de qual sistema, colocou, qual a informação, por exemplo. E a LAP é incremental, né, para ela ser mutável. K.  
**Eduardo Costa:** E talvez a gente tá sendo meio envieszado olhando pra experiência de first law, olhando muito pra auto equity e home equity. Autofim nunca usou acquisition, até hoje não usa. E Acquisition eh Autofim começa criando a Low application antes de executar um APQ.  
   
 

### 00:39:53

   
**Eduardo Costa:** Então todo mundo que já é reprovado na PQ tem uma low application. Então, talvez é porque assim, Autofim foi o primeiro produto que nasceu usando todos os companhas de plataforma, né, o application ass personal e ele já nasceu fora de acquisition, né? Então ele ele tem seu componente interno como se fosse esse aqui, né? que aí ele eh serve ali para fazer algumas etapas adicionais, mas ele funciona bem hoje sem ter aquisição. Então acho que não é a restrição não.  
**André Paz:** Tô tentando juntar as pontas aqui do que vocês estão falando. Não é muito minha minha área, então eventualmente eu se tiver perguntando besteira, vocês me avisam. Do que eu tô entendendo que a gente tá tá tá propondo ali, deveriam existir longs, com referências a persons não verificadas e, possivelmente, persons, cópias de dados de persons verificadas ainda. Eh, faz sentido?  
**Aurelio Saraiva:** Law application sempre tem uma person numa versão, tá? Na e pode ser verificada, pode ser da V1 ou pode V2. Eh, o versionamento ele tá independente de versão.  
**André Paz:** Não, não. Eh, é, é mais ou menos o seguinte. E a partir do momento que a gente falou que a gente cadastra em low on application os dados que a gente pegou do le do leadform, mas que a gente ainda não necessariamente confirmou que é a pessoa, não foi autenticado, a gente não identificou o cliente, ele não se logou, como é que a gente vai cadastrar esses dados nessa long?  
   
 

### 00:41:37

   
**André Paz:** A gente vai jogar isso em campos separados, que depois em algum momento a gente vai pendurar qual é a person que de fato a gente identificou ali, ou a gente vai pendurar uma person pré-cadastrada que ainda não foi verificada, mas que talvez já seja um cliente que tem um conjunto maior de dados, mas a gente ainda não validou, entendeu?  
**Aurelio Saraiva:** Sim. É, nesse momento eu vou ter vou ter pers V1 no começo e depois eu vou mudar para pers V2. Eu vou começar L application aplication com uma V1, tá?  
**Ronaldo Dias:** Porque hav um permite  
**Aurelio Saraiva:** Com a V1, que no caso é que a person que a person não verificada,  
**Ronaldo Dias:** criar.  
**Aurelio Saraiva:** né? E em algum momento da esteira ela vai ser convertida para verificada. A partir do momento que eu talvez o cliente fez autenticação, não sei.  
**André Paz:** Tá, mas o a person mesmo V1, por exemplo, não permite duplicidade de CPF. Como é que você vai começar a ol de forma e pedir o CPF da pessoa e e fazer esse processo ainda sem ter garantido que o resto dos dados que ele forneceu além do CPF são daquela pessoa?  
**Aurelio Saraiva:** Esse é um problema que a gente já tem hoje. Não sei, a gente já rola esse problema hoje já.  
   
 

### 00:42:51

   
**Aurelio Saraiva:** Por isso que esse é o ponto da gente não ter não ter uma autenticação centralizada para começar as operações. Eh, gera de problema pra gente. Pra parte de reestruturação, isso não gera um problema, tá? Pra parte de reestruturação, sempre vai existe uma peção, uma peça V2 já verificada. Isso é um problema vai gerar para quem é desconhecido. First long.  
**André Paz:** É, então, mas é daí que eu tô puxando mesmo,  
**Aurelio Saraiva:** Угуm.  
**André Paz:** porque como eu tô com a visão mais envieszada do lado de reestruturação, a LAN application para mim faria total sentido que ela só tivesse persons que a gente já sabe que são referências a persons que a gente já sabe que estão com os dados validados. E aí, como a gente tá discutindo essa parte da entrada, tá me parecendo que isso não vai ser uma verdade. Eventualmente uma low application pode chegar ali e ela ainda não tem a os dados validados daquela person. Existe uma person vinculada a ela, mas é uma person que não necessariamente a gente pode confiar nos dados ainda.  
**Aurelio Saraiva:** Isso. Aham. Isso mesmo. Ele vai ter que se se virar.  
   
 

### 00:43:48

   
**Aurelio Saraiva:** Não dá para resolver tudo esse é um outro problema que ele é muito mais estrutural.  
**Eduardo Costa:** É, hoje é isso mesmo, né? Dado o mesmo CPF, eu posso ter só uma ID de person, mas eu tem a N versões, né? Mas pro mesmo ID de em person, eu posso ter versões não verificadas e versões verificadas. E eu cons eu consigo ir lá na PI e falar assim: "Olha, para esse CPF aqui me retorna a última versão verificada, né?" Então, se se talvez se tem algum cenário que eu preciso ter certeza que o dado que eu vou obter ele já foi verificado, dá para restringir isso na hora de consultar, mas a gente vai ter que pensar nisso mesmo, né? Ao longo do ciclo de vida da Low Application vão ter nões. As primeiras, os dados da pessoa não vão ser confiáveis e a partir de um momento vão ser confiáveis. Imagino que alguma coisa mais ou menos assim. Hoje no econsignado a gente tem um uma validação de OTP, né, que a pessoa ela valida o e-mail e o CPF, não, o e-mail e o telefone. E essa validação é algo que a gente já entende que é suficiente para já começar desde o começo como uma pessoa verificada, que pelo menos a gente sabe que ela tem acesso a esses dados.  
   
 

### 00:45:11

   
**Eduardo Costa:** Mas em outros produtos, eu não sei se a gente vai conseguir colocar validações como essa já no topo de funil. Hoje em auto e home não tem nenhuma verificação, né? Eu posso pegar o CPF de qualquer pessoa aqui, criar um lead com esse CPF, colocar qualquer outro dado, um nome diferente, tal. Aí hoje tem esse problema, né? Só que também a gente tem experiências nas Bus que quando é um cliente que ele já passou por aqui alguma vez, ele já tem uma conta já para autenticação, é o que a gente chama de returning, né, que é um cliente que ele tá voltando, não é a primeira vez, e aí a gente meio que força ele a se logar,  
**Ronaldo Dias:** A gente cria o lead mesmo sem logar,  
**Eduardo Costa:** né?  
**Ronaldo Dias:** acho que pelos em home não sei acho que deve ser semelhante, né? Porque mesmo se ele abandonar a jornada,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Ronaldo Dias:** o L entrou.  
**Renan Santos:** É, varia, tá? Tem cenários de auto, é bem confuso, existe acho que talvez alguém de aquis consiga explicar melhor ali, mas tem cenários que na primeira tela, onde eu preencho só CPF e eles já conseguem identificar aqui um lead que existe e já direciona esse lead pro login. A pessoa não segue no lead form, ela vai, ela é obrigada a fazer um login.  
   
 

### 00:46:20

   
**Renan Santos:** Eh, e tem cenários em que isso acontece na última tela, inclusive tem cenários que acontecem na segunda, tá? São três telas e tem cenário que acontece nas três. Não sei exatamente quais são os cenários. Já me passaram isso. Tem na última também, porque a última é onde a gente pede a placa. Então, cenário de top, por exemplo, eu só consigo confirmar que a pessoa é um top, porque para eu saber se ela topup, eu tenho que saber a placa na terceira tela do uniforme. Então, tem cenários que na terceira tela ela vai ser forçada a fazer login, só que porém ela já preencheu dados que ela não precisava preencher. Então, tem alguns pontos assim confusos ali, tá? Mas eh eu até comentar isso que o André comentou ali, tenta resolver ou resolve parcialmente algumas dessas coisas com essa questão de identificar os dados de pessoas que já t eh eh já tem já cadastrou esses dados antes aqui, mas eu acho que eles só usam a base de acquisition mesmo para fazer essa verificação. Então se já existe aquele CPF na base aquis, eu não lembro agora se eles olham outras informações,  
**Marcelo Rodrigues (Marcelinho):** Não, autenticação.  
**Renan Santos:** né,  
**Marcelo Rodrigues (Marcelinho):** Eles batem e-mail e CPF em autenticação.  
   
 

### 00:47:17

   
**Renan Santos:** na PID. que também  
**Eduardo Costa:** Eu ia fazer uma pergunta  
**Cintia Soares Da Silva:** P  
**André Paz:** Gente,  
**Eduardo Costa:** pro pais. Eh, se a gente seguir nesse cenário, né, eu vou ter application com várias versões, as primeiras versões vão estar vinculad a uma pessoa não verificada e a partir do momento vai ter uma pessoa verificada. Mas lembrando que toda vez que chegar nessa etapa mais à frente aqui de contrato, consequentemente bem que os dados da pessoa vão ser verificados, né? Você acha que se dessa forma teria algum problema? Você consegue imaginar algum outro caso assim?  
**André Paz:** Cara, o design tá me levantando ali um um risco, na verdade, que eu não sei se ele é ele vai acontecer ou não, mas de, por exemplo, você começar um fluxo com dados de uma pessoa não verificada e algum alguma coisa acontecer no meio do caminho que a gente processa essa pessoa e acaba usando a última versão, por exemplo, dos dados verificados dela. Entendeu? Então, de certa forma, você se abre uma uma vulnerabilidade ali de eu conseguir, por exemplo, manipular um contrato de uma pessoa que eu sei o CPF dela, aproveitando um um cenário ali que de eu entro por um lead e peço alguma coisa específica e a gente de repente reordena para uma reestruturação. Eu tô tentando imaginar alguma coisa que poderia dar errado mais nesse sentido do que especificamente lá em contracts.  
   
 

### 00:48:57

   
**André Paz:** contracts. De fato, a gente deveria bloquear em contracts e falar daqui paraa frente só pessoa verificada. A dúvida é a partir de qual momento a gente já deveria estar falando assim, cara, aqui tem que ser pessoa verificada porque se dá para entrar na lo application uma pessoa não verificada, eu acho que a gente vai pulverizar o ônus de ficar fazendo essas validações. Mas esa aí, entrou como verificada? Não entrou como verificada? Eu posso confiar nesses dados ou eu tenho que forçar? eventualmente a gente vai pulverizar isso nos nos restante dos componentes que estão sendo orquestrados. E aí é uma coisa que me preocupa um pouco. Tô tentando entender ainda. Não, não fechei um um cenário que talvez isso isso isso se torne problemático.  
**Marcelo Rodrigues (Marcelinho):** Eu fiquei só em dúvida eh o que que a gente considera de pessoa verificada, porque tem várias coisas diferentes, né? Por exemplo, biometria, uma, a gente tem algumas verificações de dados hot, né, para ver se o dispositivo da pessoa é realmente o mesmo IP, enfim. Eh, porque, por exemplo, a formalização, naquela etapa de formalização, que é um pouco antes de gerar o contrato, a gente já faz biometria facial. Isso é uma garantia já de pessoa verificada.  
   
 

### 00:50:10

   
**André Paz:** Então, eu tô entendendo pessoa verificada a pessoa que apareceu na V2, né? Eu não sei se a gente precisa expandir o conceito.  
**Marcelo Rodrigues (Marcelinho):** É que eu fico em dúvida até no critério assim da V2, vocês sabem exatamente qual que é o critério para entrar na V2?  
**Renato Filippelli:** Cara, V2 basicamente é um content type diferente V2 ali, mas ela tem um trusted, né? Então eu entendo que seja o conceito de trusted dentro da person. Então pode nascer sem ser aí. Eu não sei se eu tô tando um terceiro item para de complice de novo consignado. Na verdade a gente marca como uma pessoa verificada, trusted, que eu tô entendendo que seja esse o termo certo, depois da biometria. Então, depois de rodar a política de biometria aqui, a gente identifica aquele CPF, aquele documento e aquela face é daquela pessoa. Aí sim, é uma pessoa verificada.  
**Eduardo Costa:** que eu acho que tem dois conceitos. Eu acho que a pessoa acho que vai piorar agora. Acho que ela pode estar na V2 e não ser trusted.  
**Renato Filippelli:** É, não, mas é isso que eu trouxe.  
**Eduardo Costa:** A diferença é que a listar na V2 eu eu tô garantindo que quem inseriu os dados foi a própria pessoa minimamente ou algum consultor na Creditas.  
   
 

### 00:51:33

   
**Eduardo Costa:** Eh, então no e consignado, desde o começo ela nasce na V2 porque ela já passou por OTP de validar acesso a e-mail e telefone. Aí como quando ela chega aqui num conceito mais ou menos de formalização, quando ela faz a biometria, a gente consegue garantir que essa pessoa é ela mesma. Ela não é uma pessoa que só tem os dados em mãos, ela é ela de verdade. Aí de fato seria uma pessoa trusted. Eh, mas aí acho que só tem que entender quando a gente faz todo aqueles processos lá em pós-originação e tudo mais, se a gente tá olhando só para um dado que tá na V2, certo? Trusted, né? Porque senão a gente poderia pegar um lead que acabou de entrar no Econsignado ali na jornada IF. Ele ele tem acesso ao e-mail e ao telefone, mas pode ser outra pessoa, não sei, né?  
**Marcelo Rodrigues (Marcelinho):** Comum, viu?  
**Eduardo Costa:** Falta m,  
**Marcelo Rodrigues (Marcelinho):** Parente pegar e depois negar na na biometria?  
**Eduardo Costa:** tá? Mas eu acho que é é um ponto de preocupação mesmo. A gente sempre teve esses problemas de quando que um dado é confiável, não, personal, não, mas eu acho que esse esses projetos novos a gente vai se deparar com esses problemas, talvez vai ter que fazer melhorias que a gente ainda nem sabe o que vai ser na na prática.  
   
 

### 00:53:00

   
**Eduardo Costa:** M.  
**Vinicius Villar:** a gente a gente tem muita dor hoje com person aqui no no pós-originação, principalmente nos truques de long restructuring aqui, né? Eh, e aí eu fico um pouco na dúvida até, por exemplo, dados que são usados aqui, que são importantes ali pros fundos, né? Um um score do Serasa e tudo mais. Então, se a gente começa um fluxo de reestruturação e tudo mais com ofertas, passando pela elegibilidade, né, e considerando que esse cara no momento ele tá elegível, mas a person tá desatualizada ainda e esse cara chega lá num contrat já num momento de validação e tudo mais, eh, eu eu fico um pouco preocupado assim desse vai e volta e e da questão do ofertar alguma coisa pro cliente que ele não tá apto num primeiro momento por conta de uma person desatualizado. Eh, não sei. Eu, por já ter sofrido um bocado aqui na parte de renegociação com dados de person, eu sou mais inclinado a a gente ter os dados mais garantidos no início do processo do que mais paraa frente. Me parece que faz mais sentido. Uma vez que a gente vai renegociar um contrato de alguém que tá dentro da Creditas e é um lead nosso, não faz sentido esse cara não ser um cara com dados confiáveis pra gente aqui.  
   
 

### 00:54:20

   
**Vinicius Villar:** É, acho que vai um pouco na linha ali da preocupação do paz ali, do risco envolvido no processo. Sim.  
**Eduardo Costa:** Bom, eh, você vai falar, Amanda.  
**Amanda Martins Castanheira:** É, ia comentar querem agendar mais uma conversa. Eu sei que tá chegando aqui no teu horário.  
**André Paz:** É, eu ia dizer que eu precisava sair também, gente. Se a gente puder continuar esse papo,  
**Amanda Martins Castanheira:** Tá  
**André Paz:** tá? Tá bom. precisava ser no outro horário.  
**Eduardo Costa:** Boa. Eu eu fiz esse desenho no mesmo miro, tá? A gente tava olhando para alguns que inclusive é várias versões.  
**Amanda Martins Castanheira:** várias versões,  
**Eduardo Costa:** Aí eu gerei esse aqui mais para baixo,  
**Amanda Martins Castanheira:** tá?  
**Eduardo Costa:** mas vamos vamos falando. Eu acho que acho que foi bom. para falar bastante coisa nova, expandir um pouco horizonte aí de tentar aproximar essas duas jornadas, mas acho que ainda a gente precisa talvez ter mais uma conversa só para fechar mesmo a proposta, né, do como que a gente vai seguir.  
**Amanda Martins Castanheira:** Sim.  
**Renan Santos:** Bom,  
**Amanda Martins Castanheira:** Aí eu tento marcar com as mesmas pessoas.  
**Renan Santos:** e ah,  
**Amanda Martins Castanheira:** Mais alguém a falar?  
**Renan Santos:** desculpa, eu ia só comentar também para ver a questão de alinhamento de prazos, tá?  
   
 

### 00:55:44

   
**Renan Santos:** Porque a gente tá falando de uma arquitetura ali, todo aquele desenho de arquitetura com com temporal e tal, são coisas que a gente vai construir ainda, a gente não iniciou, então a gente vai ter uma primeira versão em algum momento mais cedo, tá? para leads bem específicos. Então, para um um cenário de leades bem específicos, a gente vai aumentando o range de quais tipos de lead a gente consegue compor nessa estrutura ao longo do ano. Então, pode ser que chegue um momento ali que vocês já estão com a ressuração pronta e a gente ainda do nosso lado aqui da orquestração e tal, a gente ainda não esteja preparado para receber, tá? Ou orquestração ou algum dos componentes ali, contrato, enfim, outros itens. Então, acho que é legal também pensar um pouquinho nesse nesse desenho, porque a gente falou de tirarquisition, tá? Hoje a gente não tá contando no nosso roadmap aqui ainda com não depender de aquis. A gente vai, inclusive, o nosso fluxo vai começar após PQ, mesmo a PQ roda hoje para alto, a gente manteria a mesma. Então aquisi vai continuar existindo para nós, né, pra arquitetura aqui do first low, por um bom tempo ainda, eh, até a gente revisitar essa questão de começar direto com a Low. Eh, acho que é bom considerar isso, tá?  
   
 

### 00:56:48

   
**Renan Santos:** também no desenho.  
**Eduardo Costa:** É, eu eu acho que não vai ser um problema porque aquis é uma etapa antes de da L application, então se ela for algo opcional, acho não tem problema, né?  
**Renan Santos:** É, pra reestruturação acho que não.  
**Eduardo Costa:** Aí  
**Renan Santos:** Você já pode começar direto na no application porque você já tem os dados de no application anteriores até para  
**Eduardo Costa:** sim,  
**Renan Santos:** usar.  
**Eduardo Costa:** acho que o fluxo padronizado aqui que a gente quer fazer é começa a partir de uma low application. Pronto.  
**Renan Santos:** Mas um mas um cuidado do é tipo a questão da campanha, né? A gente faz campanha de marketing para Topapit. Eh, então a gente tem que alinhar com aquision para que elite topup não sejam criados pelo LFB mais em algum momento, eles passem a sempre direcionar pro app. Então esse problema talvez vocês já teriam que tentar resolver quando forem lançar de vocês. Acho que relacionado que existe.  
**Eduardo Costa:** Entendi.  
**Marcelo Rodrigues (Marcelinho):** É, esse é um bom ponto mesmo, porque aí lembra que eu falei também que às vezes entra ali de top como se fosse for estilo e do parceiro e a gente paga para eles a comissão, entendeu? De top. Como é que funciona esse ponto de pagar comissão de top? Porque tipo o lead é nosso, mas tá pagando comissão lá. Cara, é um nó que dá na minha cabeça também. É um contexto muito de acquisition, né?  
**Renan Santos:** Boa. E aí eu sugeri incluir alguém, tá, deles lá.  
   
 

### A transcrição foi encerrada após 00:58:37

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr