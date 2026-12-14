# **ð Observações**  

 jun. 26, 2026

## **MR Modernização de Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [MR Modernização de Arquitetura](https://calendar.google.com/calendar/event?eid=NTFrZWdhMDd1OXU1NHNqdWJ0YXZmaTZyY2EgZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?usp=drive_web&tab=t.yqto0upyfhfp) 

  
  

### **Resumo**

Revisão estratégica da arquitetura e desempenho de produtos com foco na jornada do cliente e prazos.  
  
**Arquitetura e Desempenho**  
Projetos de Auto Equity e Seguros falham em atingir metas devido a bloqueios na implementação. Arquitetura evoluirá para permitir propostas iniciais sem aplicação formal de crédito.  
  
**Alinhamento de Produto**  
Definiu-se que cenários de múltiplos produtos não serão priorizados devido à complexidade estrutural. Apresentação focará na experiência do usuário e fluxos conceituais de jornada.  
  
**Roadmap e Entrega**  
Atrasos no cronograma geraram cobrança por maior rigor na gestão de entregas. Implementação de controle via Escritório de Gestão de Projetos deve mitigar o otimismo excessivo.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Explicar metas: Explicar a estratégia de atingimento das metas de contratos para Autoequity e Seguros, justificando a priorização do uso atual da arquitetura antes da expansão percentual.
  - \[Eduardo Maçan\] Ajustar slides: Ajustar os slides de apresentação para incluir cenários de uso como o Autoequity hoje suportado pela arquitetura e a possibilidade futura de múltiplos produtos.
  - \[Eduardo Maçan\] Cobrar entregas: Pressionar as equipes responsáveis (Renan, Ronaldo e Tati) para garantir a entrega das metas e atualizar os status de projetos atrasados no PMO.

  
  

### **Detalhes**

  - **Contexto e Planejamento da Apresentação**: Eduardo Maçan e Aurelio Saraiva discutiram a agenda para o dia, mencionando que a semana foi fortemente dedicada ao projeto do Banco Nacional de Desenvolvimento Econômico e Social e à preparação de uma apresentação importante. A pauta principal envolve os resultados de um teste de pressão solicitado por Sérgio, focado na nova arquitetura e em cenários de teste específicos compartilhados pela equipe ([00:00:16](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.6kuz55wfao8o)).
  - **Desempenho de Auto Equity e Seguros**: Eduardo Maçan relatou que o projeto Auto Equity ainda não alcançou a meta de 1% dos contratos. A estratégia acordada é focar em atender uma porcentagem relevante dentro desse 1% de tráfego antes de buscar o crescimento total ([00:01:28](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.1uvc6vx7qjai)). Para o produto de Seguros, a meta era atingir 5% das cotações, mas o desempenho atual é de 0,3% das cotações e 1% do tráfego. O progresso está bloqueado pela falta de regras de comunicação, que o time responsável aguarda a chegada em produção para implementar, em vez de realizar os testes em ambiente de teste ([00:02:53](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.6uy14mboc612)).
  - **Estruturação da Arquitetura**: Eduardo Maçan detalhou o uso de ajuda externa para estruturar as iterações e o mapeamento dos componentes de arquitetura, identificando que a maioria dos cenários impacta os componentes de Proposta, Decisão e Precificação. Foi levantada a necessidade de evolução para permitir a criação de uma proposta sem a necessidade imediata de uma Aplicação de Empréstimo (Loan Application), possibilitando que o cliente interaja antes de formalizar o cadastro ([00:05:22](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.ccnvst4hlgwr)).
  - **Feedback sobre a Aplicação de Empréstimo**: Aurelio Saraiva questionou a abordagem de Eduardo Maçan, argumentando que a aplicação de empréstimo (Loan Application) é essencial para iniciar a interação e que os cenários apresentados podem exigir excessiva interação com todos os componentes simultaneamente ([00:06:38](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.kadjljumgjja)). Aurelio Saraiva enfatizou que a etapa inicial de proposta, sem a presença de um cadastro de pessoa física, requer uma análise cuidadosa para não criar dependências desnecessárias na aplicação ([00:07:43](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.dk7lwh83v2vb)).
  - **Exemplos e Cenários de Simulação**: Eduardo Maçan utilizou o exemplo de um Honda Civic 2021 para ilustrar o uso dos componentes de proposta, Fundação Instituto de Pesquisas Econômicas (FIP), Loan-to-Value (LTV) e o motor de decisão. Foi discutida a necessidade de desenvolver regras mais simples para as propostas iniciais, dada a limitação de informações cadastrais no início do fluxo ([00:09:39](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.7a624ylqortc)). Além disso, foi abordada a inclusão de renda da esposa, sendo esclarecido que, embora não seja uma restrição legal, não está implementado em Auto Equity como está no Home Equity, mas a arquitetura permitiria o desenvolvimento se necessário ([00:10:56](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.5lkgylpt0629)).
  - **Processamento de Dívidas e Validação de Crédito**: A inclusão de quitação de dívidas em propostas, como o caso de quitar uma moto, requer chamadas internas de Interface de Programação de Aplicações (API), como a verificação junto ao Banco Central, o que demanda requisitos cadastrais adicionais ([00:13:08](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.jn3rd6pz7lng)). A validação do escore de crédito também impacta os componentes de Precificação e Decisão, sendo reforçado por Aurelio Saraiva que o Cadastro de Pessoas Físicas (CPF) é um requisito essencial para qualquer análise real, visto que as informações da Boa Vista Serviços (BVS) servem apenas como estimativa ([00:15:00](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.airtlqu633qa)).
  - **Foco na Experiência e Produto**: Aurelio Saraiva sugeriu que a apresentação deve manter um foco conceitual na experiência do cliente e no fluxo do produto, em vez de se perder nos detalhes técnicos dos componentes, que podem ser refinados posteriormente após a definição do desenho da jornada ([00:16:02](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.nxqpfsh1zrc)). Eduardo Maçan concordou, reforçando que a etapa de consideração deve ocorrer antes da criação da aplicação de empréstimo e que essa etapa não envolve vistoria de veículos ([00:17:12](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.8lsymycgyj9d)).
  - **Viabilidade de Cenários de Múltiplos Produtos**: Sobre a sugestão de apresentar cenários de múltiplos produtos, Aurelio Saraiva alertou que tal esforço pode ser desnecessário, pois os fluxos atuais de Home Equity e Auto Equity são isolados e os motores de risco não são compartilhados ([00:18:12](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.uclxviizv3pi)). Aurelio Saraiva explicou que os sistemas operam em uma lógica de "uma transação por vez" e que os cálculos de comprometimento de renda não conversam entre diferentes propostas, o que torna a implementação simultânea complexa e, na visão de Aurelio Saraiva, improvável de ser priorizada ([00:19:18](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.hnpucbclh3ze)).
  - **Direcionamento sobre a Arquitetura Multi-Produto**: Ficou estabelecido que, embora a arquitetura possa suportar múltiplos produtos no futuro, não é um requisito imediato e não deve ser o foco detalhado da apresentação, pois exigiria mudanças estruturais significativas em todas as camadas de onboarding e risco ([00:24:21](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.jl6zp6kcztoy)).
  - **Nova Interface de Simulação**: Eduardo Maçan apresentou um design criado por Carol, que propõe uma experiência de simulação "agêntica" com dois painéis: um para a conversa e outro para o resumo das informações discutidas e parâmetros ajustáveis, visando melhorar a experiência do usuário ([00:26:16](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.59zglt1qiyss)).
  - **Roadmap e Gestão de Projetos**: Foi discutida a atualização dos cronogramas e roteiros (roadmaps) de seguros e Auto Equity. Aurelio Saraiva expressou forte preocupação com a falta de datas e o atraso nas entregas, criticando a falta de urgência e a otimismo excessivo de membros da equipe em relação aos prazos ([00:27:21](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.37h0accurdq9)).
  - **Pressão por Entregas e Gestão PMO**: Eduardo Maçan concordou com a necessidade de cobrar mais rigor da equipe, reforçando que otimismo não substitui a necessidade de estar pronto antes do prazo final. Ambos destacaram que a implementação do Escritório de Gestão de Projetos (PMO) e o uso de planilhas de controle têm facilitado a visibilidade dos projetos e a identificação de status críticos, permitindo uma gestão mais direcionada e a pressão necessária para reverter os atrasos e justificar a alocação de pessoal ([00:30:40](https://docs.google.com/document/d/1S2YQ19ISnZHPuIzh09MCqyLyINAxn4zXK1DGOoC_kdw/edit?ouid=108913238464406425154#heading=h.gf9cuootwnjp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4KirElwhKESq7E2v7e_kDxISOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 26, 2026

## **MR Modernização de Arquitetura - Transcrição**

### **00:00:16**

  

**Eduardo Maçan:** Bom dia, Aurélio.

**Aurelio Saraiva:** Ah, e aí, Ma?

**Eduardo Maçan:** Tudo bem?

**Aurelio Saraiva:** Beleza.

**Eduardo Maçan:** Eu vi que tinha um buraquinho aqui na na sua agenda desse horário pra gente falar. Deixa eu colocar a par do que rolou ali para uma freview de

**Aurelio Saraiva:** Aham. É o único,

**Eduardo Maçan:** hoje.

**Aurelio Saraiva:** o único pedacinho que tem, né? Porque olha, meu dia hoje tá

**Eduardo Maçan:** É, nem me fale. Eu tô até mais tranquilo,

**Aurelio Saraiva:** cáico.

**Eduardo Maçan:** mas eh essa mãofil toma toda a minha semana, cara. olhei muito pouco pros projetos por causa das a basicamente duas coisas principais aqui, né? as últimas duas semanas, o projeto novo lá de BNDS e depois

**Aurelio Saraiva:** Mhm.

**Eduardo Maçan:** começar a arredondar essa apresentação. arrumando as coisas aqui, fechando a porta e e pegando o gato que tava enchendo o saco. Eh, vamos lá, deixa eu pegar aqui a apresentação. Ela, ah, a gente convergiu para falar da da aquela dita arquitetura de

  
  

### **00:01:28**

  

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** consideração. E aí o, basicamente o a maior parte da apresentação aqui é o pressure teste, entre aspas, que o que o Sérgio queria com aquela com aquele exemplo lá que ele compartilhou no

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** canal. Aí o que que a gente que que saiu daquilo, né? Ô as, eu acho que aqui tem um uma notícia ruim que Autoecity ainda não conseguiu chegar em em 1%. A gente vai ter que falar, né, do dos contratos lá. Aqui a gente vai ter que reforçar, se o assunto surgir, a nossa estratégia de primeiro fazer eh mais dentro do da porcentagem que a gente tá desviando para para autoequity lá, paraa nova arquitetura para depois crescer. Acho que é uma uma boa um bom ponto a reforçar, porque assim a

**Aurelio Saraiva:** É, mas o ponto, mas o ponto aqui é 1% a gente já tá, tá?

**Eduardo Maçan:** gente

**Aurelio Saraiva:** O ponto é que assim existe eh a gente tá trabalhando com uma porcentagem dentro do 1%. Então,

**Eduardo Maçan:** então,

**Aurelio Saraiva:** eh, então é, eh, e aí tá, tem que ajustar esses pontos aí para compreender, né?

  
  

### **00:02:53**

  

**Aurelio Saraiva:** Porque eh a gente tem um percentual dentro de 1% no total. É,

**Eduardo Maçan:** Então,

**Aurelio Saraiva:** tô

**Eduardo Maçan:** e só que assim, a métrica que a gente combinou era o número de contratos,

**Aurelio Saraiva:** assim.

**Eduardo Maçan:** né? Então assim, eh,

**Aurelio Saraiva:** Ah,

**Eduardo Maçan:** teoricamente isso deveria ser 1% do todo.

**Aurelio Saraiva:** verdade.

**Eduardo Maçan:** Então,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** aí e a gente vai ter que explicar que a nossa estratégia tá sendo primeiro garantir que dentro do 1% que a gente já desviou, que a gente tá sendo capaz de de atender uma a porcentagem

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** grande para depois aumentar essa porcentagem, a porcentagem total. E seguros, mesma coisa. a gente tinha, a gente se comprometido a chegar em 5% do da cotações. E hoje tá 0,3%. Eh, a gente tá também com 1% do tráfego e brigando para subir para para 5% do do tráfego lá. Falta subir regras de comunicação lá que eh emperraram porque o time que tá fazendo as regras lá, eles só começavam a trabalhar quando os sinais tivessem chegando em produção.

  
  

### **00:04:03**

  

**Eduardo Maçan:** Não não era uma coisa que eles trabalhavam em staging alguma coisa assim. Então tá para subir lá e a gente deve tendo isso já começar a subir a porcentagem. Mas também tem esse mesmo questão do do porcento.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Dentro do porcento. O time de seguros tá tá seguro com a projeção que eles fizeram e ela foi alinhada com o Sérgio, tal, mas ainda assim eu acho que eu vou tomar uma pancada aqui. Eh, se a gente se comprometeu com o número e ele não chegou, aí é jornada de consideração. A Gabi vai retomar aqui a discussão que a gente teve lá no Imperson, que é o o 151 do do Sérgio. Depois a gente já entra com esse pressure test. O que eu fiz? Eu pedi pro Claud eh olhar o diálogo dele, os dois exemplos, os dois cases que ele colocou.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Eh, dei ali o diagrama de de arquitetura que a gente tem e um e algum contexto extra que tinha na nas minhas discussões lá e falei para ele: "Me ajuda a estruturar aqui onde cada uma dessas iterações

**Aurelio Saraiva:** Угуm.

  
  

### **00:05:22**

  

**Eduardo Maçan:** aqui deveria bater nesses componentes." E aí depois peguei o Ronaldo para me ajudar e validei cada um deles, né? Isso aqui é um quadro resumo. Talvez eu movo isso daqui para pro final, não sei. Vamos ver. Que que diz que basicamente a maior parte do do dos cenários que ele tava falando batem em proposal decision e pricing. E aqui isso ficou um pouco confuso, mas assim eh para cada interação que que bateria no

**Aurelio Saraiva:** Ne.

**Eduardo Maçan:** backend lá, né? a inicial, quero meu empréstimo usando a roda Civic, tá tal. Hoje pra gente mostrar uma proposta a gente tem que ter uma lo uma lap criada. Então assim, então nesse caso, para para começar a fazer uma proposta hoje a gente mexeria nesses três componentes aqui, tocaria nesses três. E aí eu coloquei evolução a considerar, né? Hoje a gente precisa de uma láp do orquestrador para apresentar uma proposta. Talvez nesse cenário de experimentação, a gente devesse fazer sem criar uma lapida paraa pessoa ficar interando, interando e só quando tiver uma proposta mais estruturada entrar ali no lap,

**Aurelio Saraiva:** Tá.

  
  

### **00:06:38**

  

**Eduardo Maçan:** etc.

**Aurelio Saraiva:** Vocês chegaram a ouvir a minha resposta pro Sérgio?

**Eduardo Maçan:** Eh, eu vi que você tinha falado que a interação aconteceria antes, etc,

**Aurelio Saraiva:** É,

**Eduardo Maçan:** etc.

**Aurelio Saraiva:** então é porque assim, eh, aquilo aquilo que eu mandei de resposta é o é o cenário para para todos os uses, né? E eu vi que aqui a gente não tá trabalhando eles, né? Porque assim, são momentos diferentes, etapas diferentes, né? E aí minha visão é que eu acho que o Sérgio vai dar vai bater na gente porque vai falar que a gente precisa de uma L application aplication, um orquestrador para poder começar a brincar com o cliente de proposta deação, que é a etapa, que é a primeira etapa lá, a Fazilmo lá, que é assim que é o que a gente não tem, né? Então, eh, eu acho que a gente, eh, faltou trazer, por exemplo, talvez aqueles, eh, existe quatro momentos, né, que isso acontece, né, eh, dentro do do fluxo, né, mas assim, eu acho que para acho que para OK, assim, pra gente funcionar, mas eh eu acho que ele vai questionar, por exemplo, porque que tá batendo todos os componentes proposo longe, né?

  
  

### **00:07:43**

  

**Eduardo Maçan:** Então, porque hoje, hoje tá hoje pra gente, porque o único lugar hoje que a gente tem para mostrar uma proposta e editar essa proposta e interagir com essa

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** proposta é o componente de proposal e e ele depende de uma lap para para para exibir ali e e a gente vai talvez a resposta aqui nem seria, será que a gente precisa ter uma lap? Talvez eh seria se a gente consegue ficar editando essa proposta tempo toda na lápis sem maiores consequências,

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** né? Se a gente tem essa flexibilidade na lápis.

**Aurelio Saraiva:** Beleza.

**Eduardo Maçan:** Mas enfim, aí aí você pode entrar e dar o e dar esse essa questão que eventualmente não

**Aurelio Saraiva:** Não.

**Eduardo Maçan:** seria o proposal atual, seria um um passo antes,

**Aurelio Saraiva:** Uhum. É que eu acho que a gente tem que porque se a gente trouxer tudo para amarrar com a lápera um problema,

**Eduardo Maçan:** né?

**Aurelio Saraiva:** né?

**Eduardo Maçan:** É

**Aurelio Saraiva:** Porque porque assim, porque naquela naquela etapa inicial ali,

**Eduardo Maçan:** a

**Aurelio Saraiva:** tá? Esse aqui eu eu não tenho CPF.

  
  

### **00:08:42**

  

**Aurelio Saraiva:** Se eu não tenho PSBF, eu não tenho uma lap,

**Eduardo Maçan:** Pois é.

**Aurelio Saraiva:** sabe? Então, eh, eu não tenho láp, não, eu não tenho cadastro de cliente, né? Eu tô brincando ali com as propostas. Então, então por isso que a gente tem que, eh, analisar com calma aí,

**Eduardo Maçan:** Eh, então assim,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** eh, talvez colocar aqui na dentro do do tool tip de evolução, considerar falar assim, eh, que assim, eh, ou criar uma etapa anterior, né, ou fazer isso na LAP ou criar uma etapa anterior. onde a gente faz essa brincadeira que a gente não tem. De repente a gente pode colocar isso como eu já mandei, mas o próprio Mazuk falou que tudo bem,

**Aurelio Saraiva:** Так.

**Eduardo Maçan:** pode mudar hoje antes da apresentação.

**Aurelio Saraiva:** Ага.

**Eduardo Maçan:** Por isso que eu quis falar com você cedinho também para pegar um pouco da sua,

**Aurelio Saraiva:** А так.

**Eduardo Maçan:** tá? Então assim, eh, aí pro pros demais, né? Ah, meu Honda Civic 2021 vale bem, né?

  
  

### **00:09:39**

  

**Eduardo Maçan:** Isso aqui é um resumo, não é o que exatamente tá lá na no texto. A gente Civic 2021, 115 da FIP, LTV, não sei o que, não sei o quê. Óbvio que a gente também não expõe esse tipo de coisa pro pro cliente, mas vamos fazer dar uma licença poética aqui para pro diálogo. Isso basicamente é proposal para exibir uma uma proposta e a e consulta Ps internas aqui para ter o a FIP, etc. E aí uma consulta o decision engine para ter a a política de risco e crédito total tal. Só que eu botei em cinza por quê? decidion engine e as regras. Hoje a gente precisa de muito mais informação cadastral do cliente para poder chamar. Então assim, um dos pontos de evolução considerar, a gente vai ter que desenvolver regras mais simples com menos precisas pra gente poder nessa proposta para poder atender isso.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** E aí a a sobre a a geração da proposta inicial, que é essa terceira intereração, eu quero que tá 25% do cartão, proposta inicial 80.000, 60 meses, propos o decision pricing, tipo pra gente saber ali qual que é o limite de crédito, qual que é a quais são as possibilidades e o número de parcelas, a taxa de juros, etc.

  
  

### **00:10:56**

  

**Eduardo Maçan:** E isso acaba valendo para todas as as outras interações praticamente, sempre eh mudando os parâmetros da proposta ali, propôs ou exibindo o resultado e as opções de engine price atuando

**Aurelio Saraiva:** M. Mhm.

**Eduardo Maçan:** para, né? Eh, é, depois ele teve esse, eu deixei aqui, mas marquei que é o cenário inexistente, que é quando ele pediu pro para avaliar se dava para incluir a renda da esposa dele. Pelo que eu peguei lá com com o pessoal, isso só existe em home equity, você compor renda. Em em auto equity, você não consegue compor renda da da esposa, você consegue usar o carro dela como garantia do seu empréstimo, mas não na comprovação de renda.

**Aurelio Saraiva:** É isso não, isso não dá porque não tá implementado, tá? Não existe nenhuma restrição para isso.

**Eduardo Maçan:** É,

**Aurelio Saraiva:** Então isso eh não deveria ser ser um impeditivo, ou seja, se a gente quer fazer, a gente só vai lá e habilita,

**Eduardo Maçan:** então tá.

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** Então eu eh que eu acho que esse retroc ah cenário inexistente aqui talvez não funciona porque é hoje, mas assim hoje na estrutura tal,

  
  

### **00:12:03**

  

**Eduardo Maçan:** hoje

**Aurelio Saraiva:** aí eu se falar: "Não, mas eu não quero olhar, eu quero olhar amanhã, cara. Amanhã pode, né?

**Eduardo Maçan:** hum.

**Aurelio Saraiva:** Não existe nada que impeça a gente legalmente de fazer isso, tá?

**Eduardo Maçan:** É, então eu não tinha esse nível de detalhes ali, só achei interessante a gente colocar colocar essa hoje, porque em home já se em home se faz

**Aurelio Saraiva:** Isso em Rome você faz isso já, tá? As nossas estruturas estão preparadas para isso já.

**Eduardo Maçan:** isso.

**Aurelio Saraiva:** O ponto é que a gente só nunca fez mesmo em alto por causa que desenvolver isso no cor no cor, né? E no MDO é complexo, né?

**Eduardo Maçan:** Então, a gente pode dizer que eh que esse é um cenário inexistente Autoecit hoje, mas a gente tá preparado para fazer isso, se assim definido for.

**Aurelio Saraiva:** Sim, a gente assim, claro, não é instantâneo que significa que tá pronto, mas eh hoje é tranquilamente eu consigo colocar uma nova pessoa na lap, né?

**Eduardo Maçan:** Eh

**Aurelio Saraiva:** E aí assim, né? Tem que alterar as políticas de risco, né? Tem que ter mais uma pessoa assinando o contrato, né?

  
  

### **00:13:08**

  

**Aurelio Saraiva:** Tem algumas coisinhas a mais aí, mas assim não é um algo que complexo que a gente a arquitetura não suportaria, tá?

**Eduardo Maçan:** deixa eu ver. Acho que eu vou colocar aqui, então vou mudar de novo esse esse, cadê? Vou colocar cenário auto hoje suportado pela arquitetura. seguir aqui. Enfim, depois aumento de valor eitação de dívidas. Ah, se eu aumentar 85.000 e quitar também a moto que a pessoa tem aqui. Entraram algumas coisas. O Ronaldo tava falando de de algum de algumas consequências disso. Quando a gente tem eh sabe que tem uma dívida para quitar, não sei o quê. a quitação da dívida aumenta o a disponibilidade da de recursos da pessoa. Então, muitas vezes a gente inclui isso e faz e tem para e tem algumas algumas chamadas a APIs internas para fazer isso, né? Tipo a verificação da dívida junto do não sei se acho que do Bassem, se eu não me engano. Só que tem uma série hoje para fazer esse tipo de avaliação tem uma série de requisitos cadastrais a mais. Então assim aqui seria só, né, um de novo um cálculo simples que precisaria ser implementado em regras de pricing

  
  

### **00:15:00**

  

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** decision.

**Aurelio Saraiva:** Não, beleza.

**Eduardo Maçan:** E aí essa a pessoa falando: "Ah, eu tenho um bom score de crédito.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Acho que foi foi essa daqui. Não, essa daqui acho que é o mesmo comentário, né? a gente não fala assim, né? Eh, tipo, confia no score de crédito que a pessoa disse, não sei o quê, mas pra gente validar o score de crédito de alguém, a gente também vai lá pro pro Decidion Engine para consultar os birôs, etc, etc. e a gente faz a nossa análise de crédito. Então, uma validação do de análise de crédito da da de uma pessoa também acaba batendo, influenciando nesses três elementos

**Aurelio Saraiva:** Sim.

**Eduardo Maçan:** aqui.

**Aurelio Saraiva:** Aí todas esses casos a gente precisa do CPF, né? Já também é requisito,

**Eduardo Maçan:** É, isso é um um bom ponto.

**Aurelio Saraiva:** é requisito escola assim é assim, a gente tem algumas informações de corord da base da

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** BVS que a gente tem internamente, mas eh eh ela não é uma decisão final, né?

  
  

### **00:16:02**

  

**Aurelio Saraiva:** Ela só uma estimativa pra gente trabalhar, né? Mas não,

**Eduardo Maçan:** e aí, e aí assim,

**Aurelio Saraiva:** legal.

**Eduardo Maçan:** sinta-se à vontade para para complementar esses detalhes, tá? porque eu não tinha nível de detalhes para poder. E aí também a gente teve que achar um meio termo entre a entre a visão do que o Mazuk queria levar lá, o que que ele achava que era legal a gente apresentar, o que tem hoje versus o que vai, o que a gente precisa construir. Foi muito difícil colocar, capturar tudo isso em nesses slides. Então,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** acho que isso é uma conversa aberta.

**Aurelio Saraiva:** É, então, mas eu acho que aqui é cara e é é como na ú no último reunião lá do Imperson lá, como tinha comentado, eu acho que a gente tem que muito mais uma linha ainda muito conceitual produto, experiência, né, fluxo assim do que componente, né? Eh, claro, a gente tem os componentes macro que a gente vai aceitando aqui, né? Mas eles pouco importam, né, nessa nessa nessa estrutura. uma vez que a gente desenha o como que deveria ser, aí beleza, aí a gente desce pros componentes, né, com mais detalhes e e vai e vai trabalhando, né?

  
  

### **00:17:12**

  

**Aurelio Saraiva:** Mas até o momento, por mais que a gente esteja citando os componentes aqui, a gente não sabe como é no no detalhe, né? Eh, outras implicações, né, de em termos de fluxo que podem impactar a arquitetura,

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** sim. Bom, aí aqui, né, a etapa de consideração, né, o que que ela tá vendo? Ela acontece antes da criação da Long Application.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Isso aqui todo mundo, todo mundo entendeu que antes da gente comprometer cadastralmente com o cliente, começar a pedir coisas, mas a gente deveria construir essa etapa. Eh, mas de toda forma ela é uma ela é uma coisa que não impacta na no nos outros componentes da arquitetura. Essa etapa de consideração não tem nada a ver com vistoria de veículo, sabe? é anterior a tudo

**Aurelio Saraiva:** Não, não. Sim, sim. É, então esse essa aí que tá essas quatro etapas que tá aí,

**Eduardo Maçan:** isso,

**Aurelio Saraiva:** tá? Ela é baseada no que eu tinha escrito lá pro CES,

**Eduardo Maçan:** tá?

**Aurelio Saraiva:** tá?

  
  

### **00:18:12**

  

**Eduardo Maçan:** E não, perfeito. Isso daqui foi uma coisa que a gente ficou na dúvida se entrava antes, se entrava depois, não sei o quê. Então,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** mas tava aqui também a a E aí o o Mazuk falou is to be, coloca um exis como é hoje a o a proposals e como deveria ser nesse cenário, né? Ah, hoje a gente requer dados cadastrais, suporta um produto por simulação. Lá na no no nos nas cenários dele,

**Aurelio Saraiva:** Ah.

**Eduardo Maçan:** ele fazia uma composição de dois produtos. Aí a gente, se a pessoa, se a gente apresentar uma coisa dessas, a gente teria que criado duas low applications, uma para cada produto. Aí a gente tem a a até eu não coloquei aqui, mas a gente tem até alguns questionamentos sobre o a nossa divisão de um orquestrador pro produto versus eventualmente ter um, sabe? É, aí a gente vai ter que revisar uma série de premissas ali

**Aurelio Saraiva:** Aham. Cara, é esse esse aí, cara, a gente assim,

**Eduardo Maçan:** que

**Aurelio Saraiva:** a gente pode até citar, tá? Mas eh não vale nem a pena a gente gastar qualquer tipo de esforço, tá?

  
  

### **00:19:18**

  

**Aurelio Saraiva:** em em cenários com múltiplos produtos,

**Eduardo Maçan:** então

**Aurelio Saraiva:** tá? Porque assim, se eu tô colocando o home como entrando num processo de home, tá? A entrada do meu carro é irrelevante. Ela além dela comprometer a renda, ela vai ser é só relevante perto do valor do do imóvel, tá? Fora que assim, o outro ponto é eh cenário compostos, né? A gente não tem nenhum tipo de cara nenhum tipo de us case dentro de acredit nenhum, sabe? Então assim, o nosso motor de crédito não funciona, price não funciona, componentes de plataforma não funcionam, eh contrato não funciona, desembolso não funciona, cara. Eh, pós pós originação não funciona, assim, nem processo de sessão funciona. Então, eh, a gente não tem cenários que vai para esse caminho,

**Eduardo Maçan:** Então,

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** mas eh funcionaria se a gente abrisse duas lápis, por exemplo, porque no exemplo que ele colocou ali, a pessoa

**Aurelio Saraiva:** Mas a mesmo assim, entendeu? não funciona porque a gente tem política rodando separada separada, certo? E aí é a proposta de auto, né?

  
  

### **00:20:22**

  

**Aurelio Saraiva:** Ela tá considerando como se não existisse proposta de home. Proposta de home tá considerando que não existe.

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** Então aí isso muda o LTV e muda os cálculos de risco das plataformas,

**Eduardo Maçan:** porque o exemplo que ele colocou no case 2,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** que a gente não incluiu aqui para não ficar extenso demais, mas eu quis colocar um pouco das observações do Case 2, né, que o Case 2 e ele esperava eh uma consideração de diferentes

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** produtos, né, do tipo, eu acho que a intenção dele era muito mais você começar achando que queria pegar uma um auto equity e terminar com o home equity. Acho que esse era o cenário na cabeça dele. O que o o diálogo da LLM lá criou foi um cenário em que a pessoa optava por pegar um consignado para pagar o cartão de crédito,

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** porque o consignado saía rápido e ele precisava fazer uma reforma na casa, não sei o quê, e aí colocar o imóvel no home equity para pegar o dinheiro da reforma. Então ele contratou dois produtos com dois objetivos meio diferentes ali. Então o total que ele precisava, sei lá, era 120.000 no na simulação.

  
  

### **00:21:31**

  

**Eduardo Maçan:** E aí ele pegou 15.000 com o consignado e 85.000 no home,

**Aurelio Saraiva:** Aham.

**Eduardo Maçan:** isso funcionaria teoricamente se a gente abrisse duas

**Aurelio Saraiva:** Sim,

**Eduardo Maçan:** lápis?

**Aurelio Saraiva:** sim, sim. Não abriria duas lá, consideraria, né? O ponto é se elas rodam simultaneamente ao mesmo tempo, sabe?

**Eduardo Maçan:** Não, acho que não. Acho nesse cenário,

**Aurelio Saraiva:** Eh,

**Eduardo Maçan:** cada uma delas seguiria uma seu ciclo de vida do seu

**Aurelio Saraiva:** não, não.

**Eduardo Maçan:** produto.

**Aurelio Saraiva:** O que eu digo é o seguinte, teria que ser o waterfall,

**Eduardo Maçan:** Como assim? Waterfall no tipo, tem que fazer um, depois fazer

**Aurelio Saraiva:** ter que fazer um, depois o outro.

**Eduardo Maçan:** outro.

**Aurelio Saraiva:** Por quê? Porque senão é é isso que é o ponto. Senão os os motores de risco, né, eles não sabem que a pessoa tem um comprometimento de renda que tá sendo congelado na numa etapa num numa outra proposta, sabe?

  
  

### **00:22:18**

  

**Aurelio Saraiva:** É como se eu tivesse fazendo empréstimo com garantia de automóvel, tá? Eh, em dois bancos ao mesmo tempo. Os dois bancos não se conversam. Então, eh, eh, os dois bancos sabe lá que o meu salário é R.000, né? E que eu posso comprometer, digamos assim, R$ 3.000 do meu do meu salário. Só que nenhum deles tá vendo que eh a pessoa tá pegando empréstimo em dois bancos ao mesmo tempo, comprometendo a a margem ali, entende? Eh, e e esse mesmo processo, por mais que a gente esteja dentro de casa,

**Eduardo Maçan:** Да.

**Aurelio Saraiva:** tá? Isso acontece internamente, né? Então, eh, o nosso processo não é compartilhado entre produtos para poder saber que eh que eu tô no meio do processo de home, mas eu tô fazendo consignado ao mesmo

**Eduardo Maçan:** Entendi. Então assim,

**Aurelio Saraiva:** tempo.

**Eduardo Maçan:** o que você tá dizendo é a gente até poderia fazer eh porque a gente eh a arquitetura eh permitiria isso, mas a gente cai num outro problema que é a gente uma vez que um é uma coisa meio quântica, né?

  
  

### **00:23:17**

  

**Eduardo Maçan:** Uma vez que você observa, você muda o estado.

**Aurelio Saraiva:** Mhm.

**Eduardo Maçan:** Eh, você entregou um um empréstimo, você mudou o estado comprometimento de renda da pessoa e você deveria depois de fazer o primeiro, aí sim usar o o que sobrou ali de para avaliar o segundo. na conversa,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** ele meio que fazia essa indicação de que daria nas

**Aurelio Saraiva:** Se não, assim, eu acho que dá para considerar assim, sabe? Mas eu acho que que é assim, OK,

**Eduardo Maçan:** simulações.

**Aurelio Saraiva:** tá ali, né? Mas é eh só que são cenários, cara que cara eh eh para ter uma ideia cara é tão rara. É assim, a gente não tem não acredita dois produtos rolando ao mesmo tempo, assim, sabe? Eh, o nosso todo 100% dos nossos workflow são tudo eh um único produto, né?

**Eduardo Maçan:** Eu

**Aurelio Saraiva:** A pessoa até até pode ter dois produtos, mas assim, são dois momentos diferentes, né? Ela não supou, ela pegou alto hoje, né? E no ano e no ano que venha ela vai pegar home, né?

  
  

### **00:24:21**

  

**Aurelio Saraiva:** Ou seja, por mais aí ela ela tem dois contratos, um de alto de home, né? Mas são em etapas completamente diferentes do momento de vida da pessoa,

**Eduardo Maçan:** eu acho que aqui a mensagem é mais dizer assim eh Eh,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** a gente não tem hoje, mas se a gente seguisse nessa direção à arquitetura não seria um impedimento. Que é que essa é uma provocação dele,

**Aurelio Saraiva:** É, é a arquitetura seria impedimento. Esse é o ponto.

**Eduardo Maçan:** ela seria o

**Aurelio Saraiva:** Sim. Em em todas as camadas,

**Eduardo Maçan:** impedimento?

**Aurelio Saraiva:** cara, seria um impedimento daqui até pelo pelo menos a etapa até a etapa de onboarding, tá? Os nossos componentes estão construídos para ser eh uma transação por vez, né? Eh, pode ter duas transação, pode, mas elas não vão se conversar para que uma eh uma proposta conheça outra ou comprometimento de renda ou risco, né? Por isso que eu acho que assim eh legal, a gente pode citar aqui assim, sabe? Mas eu não levaria tanto detalhes nesse ponto,

**Eduardo Maçan:** Tá.

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** Tá.

  
  

### **00:25:27**

  

**Eduardo Maçan:** Então

**Aurelio Saraiva:** A chance de a chance desse negócio a ir paraa frente, cara, eh,

**Eduardo Maçan:** assim,

**Aurelio Saraiva:** de de múltiplo produto nesse nível aí é baixa, tá? O que home é um produto completamente diferente

**Eduardo Maçan:** tá? Então você acha que eu deveria,

**Aurelio Saraiva:** também.

**Eduardo Maçan:** a gente deveria tirar esse bloco aqui porque o tob suportar múltiplos produtos.

**Aurelio Saraiva:** Pele não é o pode ser, né? Mas assim, mas não significa que não significa que é amanhã,

**Eduardo Maçan:** O só suporta,

**Aurelio Saraiva:** né? Significa que tu be OK,

**Eduardo Maçan:** é,

**Aurelio Saraiva:** no futuro vai pode suportar e a gente teria que rever algumas mudanças, né? Claro, não significa que a gente tem que refazer, significa que a gente tem que aumentar a capacidade da da arquitetura,

**Eduardo Maçan:** pois é,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** acho que essa é a intenção de mostrar o que que hoje já ela já suporta e para que direção a gente precisaria levar ela para suportar esses cenários aqui.

**Aurelio Saraiva:** É, sim. Mas beleza, eu acho que é bom,

  
  

### **00:26:16**

  

**Eduardo Maçan:** E aí?

**Aurelio Saraiva:** bom. Só fica isso no radar, tá? Eu acho que esse é o cenário,

**Eduardo Maçan:** Tá,

**Aurelio Saraiva:** o único que a gente teria problema na arquitetura, tá?

**Eduardo Maçan:** tá. E aqui eh tem um gif aqui que eu incluí, não sei se como é que, mas eu incluí porque, enfim, o pessoal tava fazendo,

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** a Carol fez um design do que seria uma experiência eh agêntica eh de simulação dessa conversa, né, em que ela ela se inspirou num num agente de viagens que ela viu em algum lugar, em que você tinha dois painéis, um painel com a conversa e um painel de resumo com a o com o o resumo daquilo que tava sendo montado e discutido com a pessoa, inclusive com ela possibilidade da pessoa alterar alguns parâmetros aqui de simulação.

**Aurelio Saraiva:** Legal isso aí.

**Eduardo Maçan:** Então isso aqui acho que não,

**Aurelio Saraiva:** Eu nunca tinha visto. Parece

**Eduardo Maçan:** ela fez ontem e então eu já incluí aqui.

**Aurelio Saraiva:** interessante.

**Eduardo Maçan:** Eh, não sei quanto a gente vai comentar ali. Eu acredito que sim.

  
  

### **00:27:21**

  

**Aurelio Saraiva:** O quanto que chega nesse slide,

**Eduardo Maçan:** Acho que ela vai participar.

**Aurelio Saraiva:** né?

**Eduardo Maçan:** É. E depois entra a modernização em las e a gente só colocou a o cronograma de e o roadmap de autoequity. Aí eu botei aqui eh os refluxos de formalização que a gente tá, eu botei o Cloud também para para sintetizar aqueles que estavam priorizados, porque para mim a questão do pressure test era muito mais a gente eh bater na fazer o teste automatizado com produto Dame de todos os cenários e se falhar tal coisa, como é que o orquestrador vai se comportar? E no final das contas, eh, a discussão foi muito menos para esse lado do que para essa simulação e para o pressure teste da arquitetura, segundo aqueles cases que o que o Sérgio colocou. Então o o Mazuk achou que se a gente fosse falar de refluxo ia confundir a cabeça da galera ali. Ah, mas não é refluxo.

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Refluxo é coisa, é antigo, não sei o quê, não sei o quê. Mas eu deixei dentro do bloco de de autos aqui, porque se a gente eh precisar falar um pouquinho mais, eu tenho aqui o os principais refluxos e como eles estão priorizados na implementação aqui da eh dentro da nova arquitetura, né?

  
  

### **00:28:44**

  

**Eduardo Maçan:** Como é que a gente vai tratar? É

**Aurelio Saraiva:** Tá bom. E aí do de modernização,

**Eduardo Maçan:** isso.

**Aurelio Saraiva:** a gente não tem o roadmap

**Eduardo Maçan:** Então esse blueprint de arquitetura aqui

**Aurelio Saraiva:** ali.

**Eduardo Maçan:** de nem tem do roadmap de insurance e o roadmap de auto equity. Tá aqui que foi atualizado pela TAT.

**Aurelio Saraiva:** Tá,

**Eduardo Maçan:** Eu nem olhei, cara. Eu fiquei.

**Aurelio Saraiva:** tá. É, e cara, esse esse é um ponto que eu acho que a gente precisa resolver ainda em agora em

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** K3 com mais força, aquele que eu comentei contigo no outro in person, né, cara? A gente continua não tendo data pras coisas, cara. Assim, a a gente a gente a gente tá atrasado, tá? A gente não entregou, não saiu de 1% por desorganização,

**Eduardo Maçan:** Eu

**Aurelio Saraiva:** cara. A gente tá a gente tá a gente tá desorganizado e a gente não tá cobrando ali. Eu tenho cobrado um monte ali assim, cara.

  
  

### **00:29:40**

  

**Aurelio Saraiva:** Mas assim, eh, o Renan, Ronaldo e Atas tem que correr atrás para fazer as coisas andar. E assim, eles estão cruzando os braços, esperando. Aí isso não é problema meu, eu tô esperando o contract terminar. Isso não é problema meu, tô esperando biometria terminar. Isso não é problema meu, tô esperando o Mark terminar, sabe?

**Eduardo Maçan:** Eu puxei e eu ontem na eh fiz um uma reunião com eles e por conta daquele negócio da métrica ali, eu puxei forte ali a orelha da galera e falei assim: "A gente tem que mexer uma série de coisas aqui. O Ronaldo me me chegou e falou que acho que Trust tava com uma entrega". Falá: "Elesão otimistas e tão e a gente vai entregar na na terça-feira. Sexta-feira é o último dia, né,

**Aurelio Saraiva:** Sim,

**Eduardo Maçan:** da do do trimestre.

**Aurelio Saraiva:** ele estava otimista há dois meses atrás dizendo que ia entregar um mês antes.

**Eduardo Maçan:** Então, e aí eu falei para eles, cara, se eh se a data eh otimista é terça,

**Aurelio Saraiva:** Что?

**Eduardo Maçan:** segunda-feira, você já devia estar pronto.

  
  

### **00:30:40**

  

**Eduardo Maçan:** Não tem essa de E assim, eh, isso só para falar da de hoje para terça, né? fala se o negócio é de hoje até terça, a gente devia estar fazendo um esforço para est pronto na segunda, eh, não esperar acontecer a terça.

**Aurelio Saraiva:** Então, e aí que tá? E eles, cara, eles estão eh eles estão tranquilos, sabe, com com a forma de jeito que tá, sabe, cara. E e a tátic a tática tá cuidando de reestruturação também,

**Eduardo Maçan:** Да.

**Aurelio Saraiva:** cara. São dois programas complexos, assim, OK, ele se eh tem ali intersecção, mas assim, consome capacity. Aí como que ela vai fazer home também, cara? Impossível ela fazer home,

**Eduardo Maçan:** É.

**Aurelio Saraiva:** sabe?

**Eduardo Maçan:** E aí?

**Aurelio Saraiva:** E a gente nem começou home ainda, né?

**Eduardo Maçan:** A é bom,

**Aurelio Saraiva:** E a gente comprometeu lá com 5%.

**Eduardo Maçan:** e de toda forma eu antecipei para eles que muito provavelmente vou tomar uma bela de uma porrada hoje. E na reunião que a gente tem a se no final do do dia lá do grupo, eu vou trazer para eles como foi.

  
  

### **00:31:44**

  

**Eduardo Maçan:** Eu vou dar uma,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** se eu não tomar porrada,

**Aurelio Saraiva:** A porrada igual.

**Eduardo Maçan:** eu vou dar a tonalidade ali.

**Aurelio Saraiva:** Uma porrada igual.

**Eduardo Maçan:** Se eu não tomar uma pancada, eu vou ter certeza de dizer para eles que eu tomei a pancada e a gente vai colocar essa pressão. Eu vou continuar colocando essa pressão lá. Eh, agora com uma coisa que tá ajudando um pouco é que como a Tati colocou agora, a organizado ali no naquela planilha de PMO, ficou mais fácil de acompanhar. Agora eu tô olhando por aquilo e aí eu tô eu tô conseguindo puxar agora todos os tópicos e e entrar em cada um deles ali. Antes tava muito difícil ter um contexto de tudo o que tava acontecendo.

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** Então, até botei um agente para me também para me informar de mudanças ou de não mudanças na no nos status ali. O próprio agente falou que que a gente tá no status amarelo em praticamente tudo. Então, então isso é outra coisa também que tá que tá mudando agora. Mas é fogo, cara. A gente a gente tem, a gente tá fazendo ao mesmo tempo mudança de produto, mudança de arquitetura e redução de capacite.

  
  

### **00:33:03**

  

**Eduardo Maçan:** Eu já eu tô sendo cobrado de eh assim eh eh ao mesmo tempo entregar coisas em cató,

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** né, no time de cató, reduzir o time de cató. E a gente já tá, já tem, já tá, teoricamente, a gente tá com três pessoas a mais em core component do que devia ter na régua ali na curva. Como é que eu vou tirar essas três pessoas de de cor component sabendo que a gente tem tem que paralelizar coisas? A gente tem

**Aurelio Saraiva:** Então, mas aí, mas aí que tá, eh, se a gente não tem visibilidade de como é que tá o programa, que ele tá atrasado e comunicar que tá atrasado,

**Eduardo Maçan:** que

**Aurelio Saraiva:** que a gente tá eh não tá conseguindo executar, né? Eh, você também não consegue defender que consegue tirar trade ali. Por quê? Porque na visão que é passada, por exemplo, no GT ali, né, de sexta-feira ou ou até mesmo, por exemplo, aqui no próprio roadmap, né, parece que tá tudo bem. A gente a gente não tá sinalizando que tá que tá atrasado, ou seja, a gente até tem lá na frente lá os números dizendo que estão atrasados, mas mas assim, cara, eles estão modestos ali, sabe?

  
  

### **00:34:11**

  

**Aurelio Saraiva:** A gente não tá nem sinalizando em vermelho que a gente tá a gente falhou nesse nesse ponto aqui,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** sabe? Ou seja, e a gente não tem data, não tem compromisso aqui na na no slide, sabe? Se não tem data, se não tem compromisso.

**Eduardo Maçan:** É bom. Estamos estamos mexendo

**Aurelio Saraiva:** Então, eu acho que esse eh aí só desculpa terminando aí e aí é se a gente tem esses esses

**Eduardo Maçan:** nisso.

**Aurelio Saraiva:** negócio mais estruturado, fica até mais fácil para você defender porque que a gente não pode tirar pessoas, sabe?

**Eduardo Maçan:** Pois é. Pois é. Não, mas é agora que a finalmente a gente tem essa essa gestão de piemô, acho que isso vai ser o que vai fazer a gente conseguir ter essa primeiro, uma gestão e pressão mais direcionada no nos pontos de de dor ali e nos outros times. pessoal lá de seguro, eu dei uma bronca nele. lá, porque o o a gente precisa da régua

**Aurelio Saraiva:** Ah,

**Eduardo Maçan:** de Valeu,

**Aurelio Saraiva:** eu preciso ir para uma outra ter uma reunião com o Sérgio agora. Valeu,

**Eduardo Maçan:** valeu,

**Aurelio Saraiva:** valeu.

  
  

### **A transcrição foi encerrada após 00:35:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr