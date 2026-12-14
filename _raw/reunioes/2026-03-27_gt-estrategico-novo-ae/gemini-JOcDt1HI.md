# ð Observações  

 27 de mar. de 2026

## GT Estratégico Novo AE

Convidados [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Marcela Haehling](mailto:marcela.haehling@creditas.com.br) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com)

Anexos [GT Estratégico Novo AE](https://www.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjAzMjdUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit) 

Registros da reunião [Transcrição](?tab=t.6bk2utya40dz) 

  

### Resumo

O planejamento para os marcos Q2 e Q3 discutiu atrasos no primeiro marco devido a dependências críticas, principalmente o driver de política de crédito, e uma divergência de escopo sobre a priorização do atendimento ao cliente e a estrutura do produto top-up.  
  
**Atraso e Conformismo no Prazo**  
O marco 1, previsto para 6 de abril, será adiado devido à ausência do driver unificado para a política de crédito. Preocupação foi levantada sobre o conformismo com o prazo, com a premissa do driver de dados sendo essencial e inadiável para a nova arquitetura.  
  
**Arquitetura e Escopo do Q2**  
A arquitetura do Q2 focará no perfil ouro e autosserviço, com um percentual inicial de 1% dos leads para o teste A/B. A régua de comunicação básica é obrigatória para evitar perda de leads, já que o portal de operações não estará pronto para atender refluxos.  
  
**Modelo Top-Up e Definição**  
A proposta de arquitetura para top-up via refinanciamento e CCB mãe/filhote foi apresentada, mas gerou a decisão de que o modelo do produto deve ser definido antes de avançar na arquitetura. Uma reunião será agendada para avaliar aspectos legal, contábil e de crédito do modelo de produto.

### Detalhes

  - **Visão Geral e Prioridades do Q2/Q3**: Tatiana Nogueira forneceu uma visão geral do planejamento para o Q2 e Q3, com foco no primeiro marco. O objetivo principal é testar a nova arquitetura, buscando um percentual de \*leads\* que não impacte a originação, mas que permita a passagem de dados para teste, sendo que Lucas Satiro e equipe trouxeram uma premissa para discussão ([00:00:00](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.6pa663dq8qvj)).
  - **Atraso na Data de Conclusão do Primeiro Marco**: A data prevista de 6 de abril para o primeiro marco não deve ser atingida, principalmente devido à questão do \*driver\* para a política de crédito. A nova estrutura de crédito exige que o motor de crédito busque \*inputs\* em um único \*driver\*, mas a equipe de Noasco não conseguirá tê-lo pronto até o dia 6 ([00:01:44](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.cu7f1t54xbkj)).
  - **Pontos de Atenção no Desenvolvimento Atual**: Existem outros pontos de atenção no desenvolvimento que estão mais "enroscados", como a estrutura de dados de CRM Martec, onde é necessário definir eventos e como enviar os dados. Componentes como dados adicionais via Entity e o componente de contrato respondendo à orquestração também são pontos de atenção, embora a equipe acredite que os dois últimos cabem no prazo de 6 de abril ([00:02:47](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.ak1e29lkh0oj)).
  - **Discussão sobre o Prazo e Conformismo**: Luccas Speranzini expressou preocupação com o conformismo em relação ao prazo, observando que outros problemas surgiram junto com o atraso e que o projeto pode se estender indefinidamente. Luccas Speranzini enfatizou que o \*driver\* de dados era uma premissa inicial do projeto de arquitetura, e não uma novidade, e que deve-se manter o foco no prazo acordado inicialmente ([00:04:14](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.lwc62tu5zuvu)).
  - **\*\*Responsabilidade pelo Acompanhamento do \*Driver\*\*\***: Foi identificado que o principal gargalo para o \*driver\* de política de crédito é a dependência da TransUnion, e Luccas Speranzini sugeriu que Tatiana Nogueira, como PM, ajudasse no relacionamento com este fornecedor. Tatiana Nogueira se comprometeu a verificar com a equipe e a TransUnion para tentar cumprir o prazo original de 6 de abril ([00:04:14](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.lwc62tu5zuvu)) ([00:05:53](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.748pgqnz74br)).
  - **Cronograma para o Primeiro Marco e Próximas Entregas (Q2)**: O primeiro marco (Q2) está focado no perfil ouro e no autosserviço, envolvendo a criação do orquestrador, componentes de políticas/motor, dados e um portal de operações básico apenas para visualização ([00:06:50](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.n59twolpo87o)). A entrega seguinte no Q2 incluirá novos perfis, a assinatura de contrato em tela, vistoria, e comprovação de renda e residência, com o portal de operações focado na formalização ([00:07:57](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.1ggocglwvvcu)).
  - **Debate sobre Atendimento ao Cliente e Autosserviço**: Fabio Zveibil levantou a preocupação de que esperar até o Q3 para implementar o atendimento ao cliente no portal de operações dificultaria a escalabilidade, já que o foco exclusivo no autosserviço não atende a todos os clientes, especialmente aqueles inseguros ou com dificuldades tecnológicas ([00:07:57](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.1ggocglwvvcu)). Tatiana Nogueira e Fabio Zveibil concordaram que o \*trade-off\* entre criar um fluxo de \*fallback\* ou estruturar o atendimento ao cliente deve ser avaliado em uma discussão futura ([00:10:04](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.g2xmndldgjv2)).
  - **Replicabilidade de Componentes no Portal de Operações**: Fabio Zveibil argumentou que qualquer funcionalidade criada para o autosserviço deveria ser imediatamente replicável para o portal de operações com uma \*front\* diferente, o que não parece estar sendo considerado para componentes como a calculadora de simulação ([00:13:05](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.fg5caew2uobj)). A complicação no simulador é que não há um componente sendo criado para ele, e ele fica dentro da tela de oferta, necessitando de alinhamento com a Miriam ([00:12:05](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.wiskf670l04z)).
  - **Autosserviço e Refluxos na Nova Arquitetura**: Tatiana Nogueira concordou que a lógica de criar um componente para autosserviço para tratar refluxos deve incluir a disponibilização dessa funcionalidade para o consultor no portal de operações. A equipe se comprometeu a agendar uma reunião para discutir a aplicação do autosserviço no tratamento de refluxos e a sua conciliação com o portal de operações ([00:15:45](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.vc6pewdroggx)).
  - **Desenvolvimento de Régua de Comunicação e Eventos**: Uma régua de comunicação básica (aprovado/descartado) será implementada na primeira entrega via Braze, com a régua completa prevista para o Q3 ([00:16:51](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.sa0ofjbv5wjr)). Luccas Speranzini questionou por que a régua completa, que já existe, não poderia ser implementada de uma vez, e Tatiana Nogueira afirmou que a criação dos eventos já está sendo realizada, sugerindo a possibilidade de antecipar a régua de comunicação das principais etapas ([00:17:50](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.3gthr3xby9q1)).
  - **Escopo e Diferenciais do Primeiro Marco**: Guilherme Malinski confirmou que o primeiro marco (Q2) permitirá testar a arquitetura ponta a ponta, incluindo o desembolso via e-mail ([00:19:57](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.xjjug0g8j3om)). O principal diferencial será a saída do \*core\* e a adoção de telas novas, sequenciais e modulares, onde o motor buscará \*inputs\* em um \*driver\* centralizado, em vez de depender de cada BU ([00:20:52](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.u58el69viy7p)).
  - **\*\*Estratégia de \*Fallback\* e Autosserviço para Refluxos\*\***: Para o Q2, a estratégia inclui o fluxo de \*fallback\* para a esteira atual, mas também a implementação da \*hub\* e da régua de comunicação para que o cliente realize o autosserviço para tratar refluxos, como em caso de falha na vistoria ([00:21:52](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.n0um47pknhul)). Luccas Speranzini reforçou que a régua de comunicação é obrigatória no início, já que o portal de operações não estará pronto, e sua ausência resultaria na perda de \*leads\* ([00:22:53](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.wvp3bh2ro02v)).
  - **\*\*Estruturação e Reestruturação de \*Top-Up\*\*\***: Amanda Martins Castanheira detalhou o foco em \*top-up\* para o Q2, com uma proposta de arquitetura via refinanciamento e criação de Cédula de Crédito Bancário mãe (CCB mãe) ([00:23:51](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.w4p55ms6xqb8)). Luccas Speranzini e Fabio Zveibil ressaltaram a necessidade de definir o modelo de produto (\*CCB mãe\*, \*filhote\*, quitação ou aditivo) antes de avançar na arquitetura, citando complexidades legais, operacionais e de custos de capital ([00:24:45](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.2ijx608bmiw4)) ([00:26:46](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.dsiy9uh8adu)).
  - **Impacto da Estrutura de CCB Mãe/Filhote na Experiência do Cliente**: O modelo proposto para \*top-up\* visa criar uma CCB mãe e filhotes para novos pedidos, incluindo a migração de clientes antigos, mas levanta questões sobre inadimplência, diferentes taxas de juros entre contratos e a necessidade de abstrair a complexidade para o cliente, agrupando boletos ([00:27:31](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.4d63gxf196vs)) ([00:33:32](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.ud4fs6i11dra)). Eduardo Costa destacou que a decisão entre manter múltiplos contratos filhotes ou quitar e criar um novo impacta diretamente a complexidade do desenvolvimento ([00:34:31](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.8s6z1u25htpa)).
  - **\*\*Próximos Passos para Definição do Modelo \*Top-Up\*\*\***: Luccas Speranzini sugeriu uma reunião de maior duração na próxima semana para abordar os detalhes do modelo \*top-up\*, garantindo que os aspectos legal, contábil, de retomada, de crédito, de \*pricing\* e de experiência do cliente sejam considerados ([00:35:53](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.u0it8wtjdl1p)). A reunião servirá para determinar o escopo e se o time deve atacar o problema em sua totalidade de início ([00:37:00](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.ayqxbaxabaud)).
  - **\*\*Percentual de \*Leads\* para Teste de Arquitetura\*\***: Lucas Satiro propôs começar com 1% dos \*leads\* do grupo elegível para \*autoequity\* no teste A/B, o que corresponde a 35% do total elegível para o perfil ouro. Este percentual é uma estimativa para garantir pelo menos um contrato fechado, assumindo as taxas de conversão de autosserviço atuais ([00:37:55](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.q7fdrpjn52u2)).
  - **\*\*Análise de Perda de \*Leads\* e Volumetria de Teste\*\***: Lucas Satiro estimou uma perda potencial de 56 contratos, totalizando R$ 1,1 milhão (baseado em um \*ticket\* de R$ 20.000), assumindo a ausência de uma régua de recuperação para \*leads\* descartados por refluxo ([00:39:07](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.1vor016prmmv)). Luccas Speranzini considerou o risco aceitável e sugeriu começar com o percentual proposto, evoluindo a volumetria conforme o aprendizado ([00:40:18](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.his6micyuw8s)).
  - **Priorização da Assinatura de Contrato em Tela**: Guilherme Malinski confirmou que a primeira prioridade no Q2 será o cancelamento do contrato, seguida pela assinatura em tela, que exigirá cerca de um mês de esforço ([00:41:06](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.cjrphb610sws)). A implementação da assinatura em tela exige a migração do ClickSign V1 para o V3, o que foi classificado como uma nova iniciativa, mas que também beneficiará outros produtos ([00:41:59](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.c0got0akuy7q)).
  - **\*\*Continuidade dos Testes e Recuperação Manual de \*Leads\*\*\***: Tatiana Nogueira perguntou se o fluxo de teste de arquitetura deveria ser interrompido após o sucesso inicial, e Fabio Zveibil recomendou que ele continuasse rodando para aprendizado contínuo, a menos que comece a falhar ([00:45:37](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.stibho5kusq3)). Foi sugerido que os \*leads\* perdidos por refluxo pudessem ser recuperados manualmente, direcionando-os ao comercial ([00:46:52](https://docs.google.com/document/d/1CyzZDxfJa5X8WEJIzJRcfklqaZvZZq66GP7JOcDt1HI/edit?ouid=108913238464406425154#heading=h.62a6x0ceeaft)).
  - **Resumo dos Próximos Passos e Agenda**: Os principais pontos de ação incluem a revisão do \*roadmap\* para a priorização do atendimento ao cliente, a reunião separada sobre \*top-up\*, a criação de uma lista de \*leads\* para atuação do comercial e o \*update\* sobre a data de entrega do primeiro marco e o fluxo de \*fallback\* . Lucas Satiro confirmou que os cálculos de perda foram baseados nas conversões do grupo de perfil ouro em autosserviço sem transbordo .

### Próximas etapas sugeridas

  - Tatiana Nogueira ajudará no relacionamento com o fornecedor Transunion para (1) verificar se o time de Tech já passou o detalhamento da demanda, e (2) ver se ainda é possível atingir a data de 6 de abril, informando a nova data assim que tiver.
  - Tatiana Nogueira trará a proposta do fluxo de fallback na próxima semana para discutir o trade-off de priorizar a criação do fluxo ou estruturar o atendimento ao cliente.
  - Tatiana Nogueira alinhará com a área técnica a possibilidade de antecipar a criação da régua de comunicação completa para as principais etapas do fluxo.
  - Amanda Martins Castanheira e Eduardo Costa farão uma reunião longa (uma a duas horas) na próxima semana para discutir em detalhes a estruturação do contrato (CCB mãe/filhote), cobrindo aspectos legais, contábeis, de retomada, crédito, pricing e experiência do cliente.
  - Tatiana Nogueira puxará a conversa com o comercial para criar uma lista (sheets) com os leads perdidos por refluxo na nova esteira e direcionar o comercial para atuar de forma artesanal, criando o lead novamente na esteira antiga.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wzh28KjBE-hB_iNflOOSDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 27 de mar. de 2026

## GT Estratégico Novo AE - Transcrição

### 00:00:00

   
**Tatiana Nogueira:** Então, vou dar um overview do que que a gente tá pensando pro para Q2 já um pouquinho para Q3 também. Eh, e a gente vai discutir também em relação ao percentual de leads que a gente tá pensando pro primeiro milestone, né, que é aquela ideia da gente não impactar a originação, mas ao mesmo tempo conseguir ter algum lead ali passando pra gente testar a nova arquitetura. Então, a gente quer, o Zé vai trazer aqui a a premissa, o que que a gente propôs, eh, que tem um leve, não sei se a gente chama de leve impacto na originação, então a gente quer discutir com vocês. E eu trouxe a Amanda também, a Amanda aqui é da APM de reestruturação, estruturação e reestruturação. Ela tá focada ali na frente de top. Então, pedi para ela trazer também um pouquinho para vocês como que vai evoluir aqui a frente de top na nova arquitetura, tá? Deixa eu compartilhar minha tela. Minha segunda tela morreu, então vou precisar ficar só com uma tela. Boa. Deixa eu baixar aqui. Boa. Vamos lá. Então aqui, né, os temas que a gente vai falar hoje do primeiro milestone. Eu vou trazer um gráfico para vocês, mas eu não vou mostrar hoje porque eu prefiro revisar ele com cada área, tá?  
   
 

### 00:01:44

   
**Tatiana Nogueira:** Mas só para dar um spoilerzinho, é mais ou menos um bem basiquinho, falando quantos por centos tá em andamento a iniciar, tá? Tá um pouquinho disso. O que eu trouxe aqui são os pontos de atenção. Então, não sei se tá todo mundo a par, mas a gente vinha conversando com a data de 6 de abril, mas a gente tá entendendo que a gente não vai conseguir eh atingir essa data. Por quê? principalmente pela questão do driver para política de crédito. Então, a gente combinou de ter uma estrutura eh de crédito em que e a o motor de crédito busque os os inputs necessários para rodar a política em um driver. E aí esse driver eh a gente não vai conseguir, o time do Noasco ali, né, não vai conseguir deixar pronto até o dia 6, ao invés do que a gente faz hoje, que é cada BU mandar lá os inputs eh pro motor e o motor rodar a consulta. Então, a gente não teria esse ganho. Eh, pelo que eu entendi, durante minhas feras já foi alinhado isso. Eh, a gente tá aguardando qual que é essa nova data. a gente espera não escorregar muito, então assim que eu tiver a nova data eu compartilho com vocês.  
   
 

### 00:02:47

   
**Tatiana Nogueira:** E aí eu coloquei aqui outros pontos de atenção que daí eh também tão um pouquinho mais eh enroscados aqui no desenvolvimento. Então, a parte de estrutura de dados de CRM Martec, a gente teve uma definição, tá em andamento, mas a gente precisa ainda definir ali quais eventos que a gente quer, como que a gente vai mandar esses dados para ele. Então esse aqui também eh tá um pouquinho mais enroscado. O componente de dados adicionais ali por enetici eh a gente ainda acredita que cabe no prazo do 6 de abril, mas eh só pontuando aqui que é um ponto de atenção e o componente de contrato também respondendo à orquestração é outro que a gente também não iniciou e aí é um ponto de atenção. Então a gente vai ganhar uma margenzinha ali com essa data por conta desse primeiro item do driver. Eh, então a ideia é com essa nova data todo mundo conseguir atingir ela, tá? Então é, assim que eu tiver a nova data de novo eu trago para vocês. Se alguém tiver algum ponto,  
**Luccas Speranzini:** Ô,  
**Tatiana Nogueira:** pode falar,  
**Luccas Speranzini:** é, eu não tô super alinhado. Acho que a gente falou no começo da semana, né,  
**Tatiana Nogueira:** tá?  
**Luccas Speranzini:** sobre esse prazo, mas principalmente a gente falou que a gente ia tentar fazer aquela nova estrutura que a gente combinou de ter o driver lá que faz que que puxa direto do RDA e sei lá o quê, mas que o principal gargalo poderia ser transúor e a gente ia falar com eles para tentar tirar isso da  
   
 

### 00:04:14

   
**Luccas Speranzini:** frente. Não queria ser tão conformista assim, sabe? Até porque aí junto com esse novo prazo aparecem três outras coisas que também já não estavam dentro do prazo e aí todo mundo ganha uma gordura.  
**Tatiana Nogueira:** É assim, ó.  
**Luccas Speranzini:** Eu eu acho que a gente tem que tocar esse projeto de uma outra forma,  
**Tatiana Nogueira:** Esses três,  
**Luccas Speranzini:** tá Tati? Isso aqui tem que ser p\*\*\*,  
**Tatiana Nogueira:** tá?  
**Luccas Speranzini:** é o prazo. E o prazo é para aquilo que a gente tinha combinado inicialmente, que inicialmente previa que o driver viria de um único lugar que era do RDA. E então isso já tava na premissa inicial do projeto de arquitetura, né? Então não é uma novidade. Eu sei que foi um aprendizado no meio do caminho, mas isso não é uma novidade do projeto de arquitetura. Só não queria ser tão conformista assim, sabe? Senão isso aqui vai ficar eterno, tá?  
**Tatiana Nogueira:** Tá bom? Eh, na verdade, esses três a gente ainda acredita no dia 6 de abril são pontos de atenção. Esse que realmente eh já foi pontuado que não é possível até o dia 6 por conta da dependência da transunion.  
   
 

### 00:05:07

   
**Tatiana Nogueira:** Mas aí eu volto. Eu não sei se noasco tá aqui. Eh, ou alguém eh o André talvez não sei se consegue trazer algum ponto pra gente, senão a gente volta, eu volto com eles nesse ponto, tá?  
**Andre Sanches Baliulevicius:** Tô aqui.  
**Tatiana Nogueira:** Mas os três aqui a gente ainda tá contemplando essa data dos dia 6.  
**Andre Sanches Baliulevicius:** O não,  
**Tatiana Nogueira:** Ups.  
**Andre Sanches Baliulevicius:** o Gus não tá, mas o desenvolvimento do driver, eu acho que ele é tec que faz direto com a BU, né? Então não sei se o Gast tem essa resposta também, tá?  
**Tatiana Nogueira:** É, ele ficou,  
**Andre Sanches Baliulevicius:** É alguém da estrutura de tech,  
**Tatiana Nogueira:** ele ficou de levantar, sim, ele ficou de levantar essa nova data,  
**Andre Sanches Baliulevicius:** tá?  
**Tatiana Nogueira:** tá?  
**Andre Sanches Baliulevicius:** É o Gaz, o o Gaz até acompanha, a gente pode pressionar tu e e isso a gente faz.  
**Luccas Speranzini:** É, é o Edu,  
**Andre Sanches Baliulevicius:** Mas eu não tenho um.  
**Luccas Speranzini:** né, que falou que fazia o contato direto com a Transúion.  
**Tatiana Nogueira:** Isso.  
**Andre Sanches Baliulevicius:** É,  
**Luccas Speranzini:** Então, acho que é o Edu que tem que trazer aqui pra gente depois.  
   
 

### 00:05:53

   
**Andre Sanches Baliulevicius:** então,  
**Luccas Speranzini:** E a gente tem que ajudar o Edu porque o Edu é o Edu é o principal,  
**Andre Sanches Baliulevicius:** e a gente ajuda a pressionar. M.  
**Tatiana Nogueira:** Tá  
**Luccas Speranzini:** né? E aí, p\*\*\*, o Edu não tem que ficar cobrando transúion, mas a gente tem que fazer, alguém tem que ter esse papel. Aí, Tati, talvez você possa ajudar como PM a fazer esse papel para ajudar nesse relacionamento com o fornecedor, tá? porque senão a gente fica super bem aqui no desenvolvimento do código, mas pô, tem um fornecedor que fica sendo gargalo e a gente tá deixando um principle para fazer essa esse contato. Yeah.  
**Tatiana Nogueira:** bom? Eu vou puxar essa frente separada e aí eu converso com eles para ver se realmente a gente não consegue ainda atingir essa data do dia 6, tá bom?  
**Andre Sanches Baliulevicius:** Tá, mas importante é assim a gente começar a cobrar depois que eles têm tiverem recebido a demanda detalhar, o detalhamento da demanda e tudo mais, né? Então precisa ver se se o Edu já passou para ele,  
**Tatiana Nogueira:** Sim,  
**Andre Sanches Baliulevicius:** o Edu ou quem for já passou o detalhamento  
   
 

### 00:06:50

   
**Tatiana Nogueira:** era isso que eu noasco ia ver. Era isso que o Nolasco ia ver com o Edu,  
**Andre Sanches Baliulevicius:** técnico.  
**Tatiana Nogueira:** mas daí eu puxo essa frente então para ver com ele e falar com a Transunion também,  
**Andre Sanches Baliulevicius:** Tá bom. Aí a gente cobra junto.  
**Tatiana Nogueira:** combinado? Aí falando aqui de dos próximos quarts, então deixei aqui um cronograma bem resumido, tá gente? Então aqui do primeiro milestone, só deixando claro que é o perfil ouro, né? é focado em alto serviço. Então, a gente tá criando esse orquestrador, os componentes para esse perfil, eh, LAP, personal assets também, políticas e motor, a gente também tá, né, criando essa nova estrutura, parte de dados e o portal de operações, ele vai existir só no formato de visualização. Então, a gente consegue ver ali a proposta gerada, eh, os dados do cliente. Então, a gente vai ter uma uma ficha básica ali do cliente, tá? Na próxima entrega aqui em Q2, que que a gente vai focar em Q2? Eh, a gente vai começar a trazer novos perfis. Então, a gente além de ter o fluxo de fallback do consultor para este atual, né, pra gente conseguir aumentando o volume de leitad sem impactar a originação, a gente vai trazer novos componentes ali para trazer esses novos perfis.  
   
 

### 00:07:57

   
**Tatiana Nogueira:** Então aí, Lucas, acho que esse já tá parar. A assinatura de contrato não entra nesse primeiro, mas já entra na sequência, né, em tela. E aí a gente traz também vistoria, comprovação de renda e residência. E aí o portal de operações ele também vai precisar existir, mas só paraa formalização, depois que a gente prioriza o portal de operações para atendimento do cliente. Pode falar.  
**Fabio Zveibil:** Ô Tátio, o Real ia me falar do negócio, mas para mim tava difícil de ver e agora com o roap fica mais fácil de ver que essa questão do do que a gente implementa no portal de operações. Vai ser muito difícil escalar esse negócio sem atendimento a cliente e a gente não deveria ter que esperar até Q3. A gente não vai ter nenhum transbordo de atendimento até setembro.  
**Tatiana Nogueira:** Então,  
**Fabio Zveibil:** Ferrou,  
**Tatiana Nogueira:** é,  
**Fabio Zveibil:** né?  
**Tatiana Nogueira:** a gente pode mudar, tá?  
**Fabio Zveibil:** Não dá para escalar.  
**Tatiana Nogueira:** A gente pode mudar. Na verdade, qual que foi a estratégia aqui? Como a gente já vai ter o fluxo de fallback para este atual, a gente e a gente, o nosso objetivo foco é auto serviço, a gente pensou em deixar o atendimento ao cliente só para Q3,  
   
 

### 00:08:54

   
**Fabio Zveibil:** Não, mas pera aí. Qual que é a diferença?  
**Tatiana Nogueira:** porém atual é  
**Fabio Zveibil:** Qual que é a diferença? O fall, vai pra esteira, replica na esteira atual,  
**Tatiana Nogueira:** ruim isso. Mas aqui o que que a gente vai tratar? eh qualquer refluxo,  
**Fabio Zveibil:** ó.  
**Tatiana Nogueira:** qualquer problema, o cliente vai poder se autosservir. Aqui então, todos os componentes aqui que a gente tá criando, a gente já vai, a gente já tá ali olhando quais são os refluxos para tentar evitar esse refluxo e caso não seja possível evitar, a gente vai possibilitar aqui, seja no componente e o hubando com esse componente, ele ter o autoserviço para tratar esse refluxo. Então o foco seria total em alerviços e por último no consultor ajudando nisso, mas de novo podemos mudar.  
**Fabio Zveibil:** É porque o foco em auto serviço é uma visão muito interna, né? eh, ser disponibiliz pro cliente, mas o cliente não quer, ou ele não consegue, né, porque ele é uma pessoa que tem dificuldade com tecnologia, ou ele está inseguro, pegando os exemplos clássicos que a gente conversa aqui. Então, ter a opção de acho que o desenho de autoserviço tá alinhado, que é o que é é o que a gente quer construir, mas não quer dizer que vai atender, né?  
   
 

### 00:10:04

   
**Fabio Zveibil:** Então beleza, talvez o fallback resolva isso, né? Não, eu não sei escolher entre fallback ou ou atendimento no modelo novo. E não sei se é uma questão  
**Tatiana Nogueira:** Esse é um bom ponto, tá? É porque assim, que que vale mais a pena?  
**Fabio Zveibil:** técnica.  
**Tatiana Nogueira:** A gente criar esse fluxo de fallback que um dia não vai existir mais, né? Ou a gente já estruturar um atendimento ao cliente? É um bom ponto pra gente ver esse tradeof, né? Eh, acho que na semana que vem eu consigo trazer a proposta desse fluxo de fall e aí acho que a gente pode ter essa discussão desse ponto que que que a gente ataca, né? É porque a questão do atendimento ao cliente, que daí tá até para Q3, eh, não é só envolve bastante gente aqui, né? Eh, por exemplo, a calculadora, eh, para simular ali com o cliente, ah, quero mudar as condições e tal, eh, pricing, então, a gente tem que alinhar com a Miriam pra gente criar dentro do portal de operações uma calculadora, né? Eh, dentro de dos componentes aqui, ah, refluxo com vistoria,  
**Fabio Zveibil:** Eu  
**Tatiana Nogueira:** eh, comprovação, tal.  
   
 

### 00:11:01

   
**Tatiana Nogueira:** Acho que esse é um pouquinho mais simples, porque eh cada squad já vai criar esse componente, mas sem a funcionalidade do do consultor poder fazer algo. Então daria para revisitar e já contemplar isso, né?  
**Fabio Zveibil:** eu não sei se eu entendo isso, porque vamos lá, se eu tenho opção de autoserviço, qual que é a diferença do cliente falar assim: "Agora me fala em 30 vezes ou em 40 vezes ou em ou mudando a entrada no  
**Tatiana Nogueira:** É  
**Fabio Zveibil:** caso de outros produtos não aqui. Versus o consultor fazer isso ao vivo no portal de operações. Por que que é outro? Por que que é outro produto? Entendeu? Eu não entendo porque eu tenho que pedir pra Miriam disponibilizar uma calculadora na no portal de operações quando o cliente já vai fazer isso sozinho no WhatsApp. E eu pegando esse exemplo só porque é o que você deu,  
**Tatiana Nogueira:** isso que eu ia falar.  
**Fabio Zveibil:** tá? Mas provavelmente tem 10 desses que a gente tem que tem que investigar. Mas eh o passado era difícil porque a gente construía coisas na visão do consultor e era muito difícil criar a versão equivalente do autoserviço, porque ele foi construído numa visão de atendimento de consultor.  
   
 

### 00:12:05

   
**Fabio Zveibil:** A gente sempre teve essa dificuldade. Agora é o contrário. O consultor ele tá fazendo uma coisa em nome do cliente, mas ele podia estar fazendo os negócios dentro do WhatsApp transparente. Então eu eu não entendo porque a gente tem que criar um negócio novo, entendeu? Eh, inclusive eu achava que essa era a magia do portal de operações, que ele aproveita os componentes que a gente tem do CRM ou do pricing ou do ou do que seja de documentos ou, né, para dar a ferramenta pro consultor atender o cliente com as mesmas que ele já faria se ele tivesse se autosservindo,  
**Tatiana Nogueira:** Sim, para esses componentes sim.  
**Fabio Zveibil:** né?  
**Tatiana Nogueira:** É que o o simulador em si, eu não sei como que ele seria, né? Não sei se tem alguém de tec aqui que possa me ajudar, mas o essa calculadora, né, a gente não tá criando nenhum componente para ela, então ele fica dentro da tela de oferta,  
**Tulio Coelho Lemos Freitas:** M.  
**Tatiana Nogueira:** né? Mas eu não sei se ele é reaproveitável ali pro portal de operações. Esse eu preciso preciso entender, tá?  
**Tulio Coelho Lemos Freitas:** É,  
**Tatiana Nogueira:** É que foi um exemplo meio feliz.  
**Tulio Coelho Lemos Freitas:** eu acredito que não seja, tá?  
   
 

### 00:13:05

   
**Tulio Coelho Lemos Freitas:** Acredito que não seja. Hoje no portal de operações não tem nada de calculador criado, tipo,  
**Tatiana Nogueira:** É,  
**Tulio Coelho Lemos Freitas:** não dá para,  
**Tatiana Nogueira:** teria que ser a Mirian, né?  
**Tulio Coelho Lemos Freitas:** né?  
**Fabio Zveibil:** Então,  
**Tulio Coelho Lemos Freitas:** Yeah.  
**Fabio Zveibil:** mas de novo, gente, acho que aqui é uma questão de mentalidade. qualquer coisa, na minha visão, tá? Aí vocês podem me dizer se tecnicamente tem algum blocker ou tem ou é só uma questão de parar e discutir isso. Qualquer coisa que a gente cria no nosso serviço deveria ser imediatamente replicável no portal de operações com um fronte diferente. E esse fronte diferente é o que a gente vem discutido que deveria ser muito mais simples agora do que era no passado. Se não é isso, acho que a gente precisa discutir. Você tá falando assim: "Não,  
**Tatiana Nogueira:** Tá bom.  
**Fabio Zveibil:** não está pensado uma calculadora na versão do consultor na PR". Se isso é verdade, eu tenho certeza que daqui a dois meses a gente fala assim: "Não, o cliente não consegue fazer isso porque não foi pensado, porque deveria ser exatamente a mesma coisa. O consultor não vai fazer nada diferente do que o cliente poderia fazer sozinho.  
   
 

### 00:14:01

   
**Fabio Zveibil:** Ou a gente pelo menos não tá pensando nenhuma funcionalidade mais complexa, mais sofisticada que o consultor deveria fazer do que o cliente não consiga fazer sozinho. Se esse negócio tá nascendo assim, a gente vai se arrepender no futuro. Eu tô falando aqui paraação, mesma coisa as a em cobrança. Eu tô discutindo lá com o Lucas os produtos que a gente quer ter lá em cobrança. Esse negócio, ele deveria ser disponível pro consultor já de de de cobrança, igualmente que deveria estar disponível pro cliente se autoservir no aplicativo em qualquer produto de negociação que a gente quer desenhar. Ah, ele quer fazer uma entrada de X% parcelando lá na frente o resto que tá faltando. Como é que ele vai fazer isso? Putz, não sei. O componente vai estar disponível. A partir do momento que o companente está disponível, ele é disponibilizado no aplicativo para serviço e disponibilizado pro consultor no atendimento. Deveria ser igual, na minha visão, tá? Então aqui tem que ver se se não é isso aonde é o problema pra gente discutir e tentar e  
**Tatiana Nogueira:** M.  
**Fabio Zveibil:** tentar  
**Tatiana Nogueira:** Perfeito.  
**Fabio Zveibil:** atacar.  
   
 

### 00:15:00

   
**Tatiana Nogueira:** Esse da calculadora acho que realmente a gente não discutiu dos outros componentes. Eh, provavelmente é isso mesmo que você falou, tá? Eh, já o que a gente já tá criando para experiência no portal de operações vai ser reutilizado. É mais montar como que vai ser a visualização do consultor,  
**Fabio Zveibil:** É as discussões malucas que a gente tinha lá da biometria no passado.  
**Tatiana Nogueira:** tá?  
**Fabio Zveibil:** Ah, não dá para fazer automação porque o consultor tem que apertar um botão para mandar a biometria pro cliente. Uai,  
**Tatiana Nogueira:** Uhum.  
**Fabio Zveibil:** por que que se o consultor tem que apertar o botão? Por que que a gente não consegue fazer uma automação que quando tem um sinal que o cliente concluiu uma etapa, automaticamente manda a biometria? Ah, não,  
**Tatiana Nogueira:** Ah.  
**Fabio Zveibil:** porque no cor tá pensando assim, aí não tem o sinal. Aí quando tem o sinal, amplitude ou sei lá qual sistema, não consegue escutar esse sinal. Ferrou. três meses de desenvolvimento.  
**Tatiana Nogueira:** Sim,  
**Fabio Zveibil:** A gente tá matando asades,  
**Tatiana Nogueira:** acho que vai est um pouco casado, assim, eh, uma das coisas que a gente tá pensando na criação de cada componente aqui é já evitar refluxo,  
   
 

### 00:15:45

   
**Fabio Zveibil:** né?  
**Tatiana Nogueira:** né? E depois o que não dá para evitar, né? Nem tudo dá pra gente evitar, possibilitar o autoserviço para tratar esse refluxo. Acho que isso casa com o que você disse. Então, se eu vou disponibilizar pro cliente auto serviço para tratar esse refluxo, é disponibilizar no portal de operações também pro consultor fazer isso, né? Então, acho que dá para dá pra gente conciliar aqui. Então, vou trazer eh esse ponto aí pra gente discutir na próxima agenda, daí eu falo melhor com tec, enfim, e a gente fala sobre isso, tá? Eh, a gente também vai criar a hub, né, que nessa primeira versão não tem, então até para direcionar o cliente, para fazer as etapas que estão faltando, tratar refluxo, né, e o topup também, que daí fica para Q2. A Amanda vai dar um zoom nesse nessa caixinha aqui daqui a pouco. A IQ3, então a gente faria a melhoria do componente de resumo, porque hoje o componente de resumo ele não vai ter opção de edição. Então aqui a gente daria opção pro cliente editar alguma condição se ele quiser. A princípio a gente tava falando de ter o atendimento do cliente no portal de operações.  
   
 

### 00:16:51

   
**Tatiana Nogueira:** Eh, e aqui entraria a calculadora também. E aqui a gente falaria de entrar novos perfis também de que débitos e não donos. E aí, régua de comunicação, a gente vai ter uma primeira régua de comunicação na primeira entrega, mas aqui seria a régua completa. A princípio, a gente entende que Q4 estaria disponível, mas estamos sendo otimistas e aí Q4 a gente começaria já olhar paraa home equity, tá? Então é isso que a gente tá mapeando. Eh, eu senti falta aqui de que eu eu mesma fiz esse slide, tá? Mas eu esqueci de colocar a parte de return, então não sei se a gente também teria que colocar aqui Q3, Q4, o público de return. Eh, então é isso, mas beleza. A, eh, vamos rediscutir essa questão de atendimento ao cliente, se a gente faz agora, se faz depois, eu vou estruturar essa discussão. Eh,  
**Fabio Zveibil:** Não entendi o Eu não entendi o da comunicação que você falou.  
**Tatiana Nogueira:** aí o Zé vai falar a régua de comunicação.  
**Fabio Zveibil:** A gente vai ter uma básica agora, depois vai ter a completa.  
**Tatiana Nogueira:** Isso, isso a gente já vai fazer na braze, né? Mas aqui na primeira entrega a gente tá pensando uma, a gente tá estruturando com CRM, tá?  
   
 

### 00:17:50

   
**Tatiana Nogueira:** Mas a ideia é ter uma régua, um uma um WhatsApp de crédito aprovado e se ele for descartado também uma comunicação de que ele foi descartado, tá? Algo bem simples. E aí aqui no final, acho que no meio também a gente vai fazendo, né? Vai complementando já outras comunicações, mas até o final ali a ideia é ter a régua completa ali transacional e relacional já na Brace. Beleza?  
**Luccas Speranzini:** Por que que não dá para nascer já com tudo igual a gente já tem  
**Tatiana Nogueira:** Dá, dá, mas é,  
**Luccas Speranzini:** hoje?  
**Tatiana Nogueira:** o escopo é maior, né? Daí tem que criar todos os eventos, tem que já criar as comunicações, tá? Se vocês acharem isso,  
**Luccas Speranzini:** Criar evento,  
**Tatiana Nogueira:** criar os eventos lá na Braz.  
**Luccas Speranzini:** criar evento não é um trabalho muito Não,  
**Tatiana Nogueira:** Não, não é muito não.  
**Luccas Speranzini:** isso,  
**Tatiana Nogueira:** A gente pode avaliar.  
**Luccas Speranzini:** isso, isso deveria, né, Tati?  
**Fabio Zveibil:** Hoje, hoje não tá na Brace, né?  
**Tatiana Nogueira:** Não. M.  
**Fabio Zveibil:** Então a gente talvez tá misturando aqui uma questão de mudança de plataforma junto com o desafio da arquitetura.  
   
 

### 00:18:54

   
**Fabio Zveibil:** Mas aí esse que ponto do Lucas falou, né, da acho que já deveria nascer com os eventos, a gente isolar o efeito, né? Talvez esteja colocando uma, não de propósito, tá? Mas uma gordurinha aqui dado que a complexidade de a os problemas que a gente vai enfrentar quando a gente mudar de plataforma, né? Eh, ah, eu não  
**Tatiana Nogueira:** É, eu acho que dá para antecipar porque assim, eh, nessa estrutura de dados a gente já tá criando, já vai criar todos os eventos,  
**Fabio Zveibil:** sei.  
**Tatiana Nogueira:** eh, do fluxo ali da esteira, né? Então, eh não, a gente não tá pensando em ter eventos específicos ali, mas da jornada ponta a ponta vai ter. Então, daria pra gente fazer uma régua de comunicação da eh das principais etapas ali, pelo menos. Então, eu posso alinhar isso com eles, tá bom?  
**Fabio Zveibil:** Tem alguma complexidade da integração de braze com tuilho,  
**Tatiana Nogueira:** Eu ainda não é,  
**Fabio Zveibil:** que também teria que esperar ou  
**Tatiana Nogueira:** tem, mas não é do nosso lado.  
**Fabio Zveibil:** não?  
**Tatiana Nogueira:** Daí eu preciso entender com eles ali se se seria viável para fazer de todos. Eu não sei se aumenta a complexidade, se for fazer de todos ou só de um.  
   
 

### 00:19:57

   
**Tatiana Nogueira:** Eu acho que não deve aumentar a complexidade, tá? Dado que eles já vão criar os eventos, mas eu confirmo com eles. Não sei se tem alguém aqui de CRM. Acho que não. Eu confirmo. Então com eh posso passar pro próximo tema? Beleza. Aí aqui a gente quer falar um pouquinho no próximo slide.  
**Luccas Speranzini:** Rapidinho, rapidinho, Tati,  
**Tatiana Nogueira:** Os Pode falar.  
**Luccas Speranzini:** desculpa. Volta ali. Deixa. Vamos só entender o que que a gente vai conseguir fazer então em cada um dos QS. Em tese, no primeiro quarter a gente consegue rodar o sistema do início ao fim. Quer dizer, não do início ao fim, mas do início até o contrato. É isso.  
**Tatiana Nogueira:** Exato.  
**Luccas Speranzini:** Você não vai conseguir testar a o desembolso ainda porque não tem esse negócio do contrato da  
**Tatiana Nogueira:** Não vai, vai ter também.  
**Luccas Speranzini:** assinatura,  
**Tatiana Nogueira:** O Gui tá aqui. Desembolso, acho que entra agora, né?  
**Luccas Speranzini:** mas a assinatura não,  
**Guilherme Malinski:** Entra assim.  
   
 

### 00:20:52

   
**Luccas Speranzini:** mas vai ser aquele negócio do e-mail que manda por e-mail. É isso, né?  
**Guilherme Malinski:** Isso. Isso. Nessa primeira daí.  
**Luccas Speranzini:** Então é só para aqueles poucos que entenderem que tem que olhar o tá bom.  
**Guilherme Malinski:** Isso.  
**Luccas Speranzini:** Tá. Então, do consegue testar do início ao fim com esse novo, componente de orquestração e com já a conexão com políticas e motor. Isso aqui não tem grandes diferentes do que a gente faz hoje.  
**Tatiana Nogueira:** Tem uma diferença,  
**Luccas Speranzini:** Eh,  
**Tatiana Nogueira:** tem uma diferença que eh que daí é o que a gente vai que a gente vai ter o atraso,  
**Luccas Speranzini:** diga  
**Tatiana Nogueira:** né? Então hoje cada BU manda os inputs.  
**Luccas Speranzini:** do RDA.  
**Tatiana Nogueira:** Isso.  
**Luccas Speranzini:** Aham.  
**Tatiana Nogueira:** Cada BU manda os inputs pra política rodar. Não vai ter mais essa dependência, né? A o pessoal de motores vai buscar isso num driver, os inputs necessários para rodar a política. M.  
**Luccas Speranzini:** Tá? Então, o principal aqui é a saída do core e essas telinhas que vão ter aqui de de jornada já vão ser telinhas novas,  
   
 

### 00:21:52

   
**Tatiana Nogueira:** modular.  
**Luccas Speranzini:** sequenciais e modulares,  
**Tatiana Nogueira:** Isso. Mas é modular, então se a gente quiser mudar a ordem, dá para mudar.  
**Luccas Speranzini:** tá bom? Beleza? Então isso é o que a gente espera fazer lá no dia 6 de abril ou na data que a gente entregar. Aí na segunda, eh, você expande isso porque você tá incluindo componentes novos.  
**Tatiana Nogueira:** Exato.  
**Luccas Speranzini:** Então aquilo que seria só do perfil ouro passa a ser perfil ouro mais essas coisas que você colocou aqui. A gente consegue, bom, se seguir nessa nessa lógica, a gente deixa de descartar. Se ele fugir, sair da dropar da tela, a gente passar a fazer um fluxo de fallback paraa esteira atual, você deixa de depender só do da  
**Tatiana Nogueira:** Ja.  
**Fabio Zveibil:** dropar ou ou refluxo, que era o problema que a gente não a gente tava falando que não ia conseguir expandir o volume porque a gente ia ter que  
**Luccas Speranzini:** polí.  
**Tatiana Nogueira:** Iso.  
**Fabio Zveibil:** desperdiçar muito lead ao longo do tempo.  
**Tatiana Nogueira:** Mas também a gente já quer possibilitar o autoserviço para tratar refluxo pro cliente.  
**Luccas Speranzini:** Fala melhor o que que você tá  
   
 

### 00:22:53

   
**Tatiana Nogueira:** Eh, então, tendo a hub aqui, o cliente já vai ver se deu problema em alguma etapa e aí aí a régua de comunicação vai ser necessária aqui para ele  
**Luccas Speranzini:** imaginando.  
**Tatiana Nogueira:** saber. E aí, eh, por exemplo, ah, deu falha na vistoria, aí vai tá lá na hub que deu problema na vistoria, ele vai poder clicar de novo para refazer a vistoria, seja mandar vídeo 360, qualquer outra coisa.  
**Luccas Speranzini:** É, assumindo que você não tem portal de operações no início,  
**Tatiana Nogueira:** Verdade  
**Luccas Speranzini:** régua de comunicação, ela é obrigatório, na minha visão para um, tipo, realmente acho que o F tá certo. Não tem como nascer sem esse negócio,  
**Tatiana Nogueira:** é um bom ponto.  
**Luccas Speranzini:** porque senão você qualquer drop de tela você perdeu,  
**Tatiana Nogueira:** Quer  
**Luccas Speranzini:** perdeu a capacidade de falar com ele. E você já tem um monte de investimento sendo feito para para esse retorno,  
**Tatiana Nogueira:** pular?  
**Luccas Speranzini:** né? E mas na verdade ele não sabe que ele pode retornar e não ajuda. E o topup é um componente aqui sozinho. Eh, o que que tá e aí dentro de top tem um monte de coisa, né?  
   
 

### 00:23:51

   
**Luccas Speranzini:** O que que dá para falar um pouquinho de top? O que que a gente tá imaginando de Ah,  
**Tatiana Nogueira:** Vamos pular então para tu pap para dar o zoom. Você quer? Não.  
**Luccas Speranzini:** desculpa,  
**Tatiana Nogueira:** Se quiser a gente já pode falar se você preferir.  
**Luccas Speranzini:** você vai vai falar tem tem detalhamento de top.  
**Tatiana Nogueira:** Tem é esse aqui, né?  
**Luccas Speranzini:** Ah,  
**Amanda Martins Castanheira:** Aí,  
**Luccas Speranzini:** desculpa, desculpa.  
**Amanda Martins Castanheira:** isso a gente trouxe aqui dentro de estruturação e reestruturação, tá? Então, eu vou falar só Q1, a gente fez toda aquela parte de levantar regras e o fluxo de arquitetura e aí o Q2 que a gente vai focar nos case de topel. Aí a ideia é evoluir na arquitetura fundacional. A gente tem uma proposta de fazer via refinanciamento com criação de CCB, CCB mãe. Tem um asterisco aqui porque a gente ainda vai bater o martelo nisso, mas é uma proposta. Jornada de alto serviço. Oi, pode perguntar.  
**Luccas Speranzini:** É, Manda, eu conversei bastante com o Edu ontem, eu não sei se ele chegou a falar com você,  
   
 

### 00:24:45

   
**Amanda Martins Castanheira:** Fala um pouco.  
**Luccas Speranzini:** mas acho que tem bastante discussão de, qual que é o nome disso? De de produto, né, antes de arquitetura que que é alguém, acho que Fábio também tem falado há bastante tempo, né? Como que vai ser essa nova estruturação de um contrato nesse novo modelo de CCB mãe? se a gente vai quitar. Ah, oi doi se a gente vai quitar ou não vai quitar, se a gente vai abrir uma nova CC mãe e aí você faz um um novo além daquele que já existia. Então isso isso acho que seria legal entender até pra gente tomar a decisão e tava falando se a gente precisa se preocupar ou não com o aditivo, porque eu acho que isso aí também reduz o escopo de vocês. Então antes a gente precisa entender qual que é o modelo que a gente quer para depois a gente tomar as decisões de arquitetura.  
**Amanda Martins Castanheira:** Sim. Eh, essa nossa ideia, a proposta, e aí falta só bater o martelo, seria isso, refinanciar todos os casos de top e aí a gente criaria a CCB mãe desse legado. Então, todos os contratos que existiriam e pediriam um top, opcelitação, quitar o contrato original e criar um novo já vinculado, criando uma CCB mãe.  
   
 

### 00:25:57

   
**Amanda Martins Castanheira:** É uma,  
**Luccas Speranzini:** mesmo pro cartão no  
**Amanda Martins Castanheira:** o cartão ele já vai criar na CCB mãe,  
**Luccas Speranzini:** futuro.  
**Amanda Martins Castanheira:** né? Se ele tiver dentro da CCB mãe, vão criar CCBs filhotes.  
**Luccas Speranzini:** Tá, e eu talvez tenha muito pouco contexto. Fazer um exemplo rápido aqui só para ver se eu entendo. Imagina que eu eh entrei pela primeira vez aqui na jornada de autoe equity, fui lá, eu tenho 50.000 disponível e eu e eu quero 30.000.  
**Amanda Martins Castanheira:** Você  
**Luccas Speranzini:** Eu peguei 30.000 Nesse momento, eh, se constrói uma CCB mãe de 50 e uma CCB filhote de 30.  
**Amanda Martins Castanheira:** tá falando do cartão, né,  
**Luccas Speranzini:** Não, tô falando do do novo modelo com CCB mãe e CCB filhote.  
**Amanda Martins Castanheira:** geral?  
**Luccas Speranzini:** Então, imagina esse esse caso aqui. Falando nada de cartão ainda, né?  
**Amanda Martins Castanheira:** Sim,  
**Luccas Speranzini:** Eu quero 30.000 no empréstimo de autoecity, sendo que eu poderia ter 50.000 por LTV.  
   
 

### 00:26:46

   
**Amanda Martins Castanheira:** sim.  
**Luccas Speranzini:** Nesse caso,  
**Amanda Martins Castanheira:** Ei,  
**Luccas Speranzini:** eu faço um contrato mãe de 50 e uma CCB filhote de 30.  
**Amanda Martins Castanheira:** isso.  
**Fabio Zveibil:** Mais um não, mais ou menos. Vai ser você mãe de 30 e uma filhote de 30.  
**Amanda Martins Castanheira:** S.  
**Fabio Zveibil:** Aí depois quando você pedir mais 10 de top, eles vão alterar, fazer um aditivo na mãe para transformar ela de 30 para 40 e fazer uma outra filha de 10. Eh, e aí por isso que é difícil a gente criar arquitetura quando a, esse é o último update que eu tive de do da forma que ligou está construindo o contrato,  
**Luccas Speranzini:** Ah,  
**Fabio Zveibil:** porque eh não é só o que a gente quer, é o que dá para fazer eh eh legalmente  
**Luccas Speranzini:** isso  
**Amanda Martins Castanheira:** Mas ele  
**Luccas Speranzini:** Yes.  
**Fabio Zveibil:** operacionalmente.  
**Amanda Martins Castanheira:** S.  
**Fabio Zveibil:** Por que que não vai ser uma CCB mãe de 50 e uma filhote de 30? porque senão eu tenho que eu tenho que provisionar limite para 50 e tem custos de custos de de capital,  
   
 

### 00:27:31

   
**Luccas Speranzini:** Ага.  
**Fabio Zveibil:** né? Então, tem que deixar o capital parado, tem eh aí no cartão mesmo tem custos de de capital prudencial, então tem um monte de complexidade lá que na verdade a gente vai ter que se adaptar aqui no  
**Luccas Speranzini:** Так.  
**Fabio Zveibil:** produto para eh tá conforme com a com o jurídico. Mas aí tem é que tem vários cenários, né? Tem os clientes que já vão nascer na CB na lógica de CB mãe e filha, vai ser muito mais fácil. E tem todo o estoque de 150.000 clientes que a gente vai ter que converter pro formato  
**Luccas Speranzini:** Sim.  
**Fabio Zveibil:** novo. Estes eu entendo que sim. qualquer cliente que não está no formato do contrato novo e que entrar, a gente vai querer trocar eh com risco de conversão aqui,  
**Luccas Speranzini:** Isso. Isso.  
**Fabio Zveibil:** porque em alguns lugares tem custo para isso, o aditivo seria mais barato, tal,  
**Luccas Speranzini:** Tá.  
**Fabio Zveibil:** mas vai ser um aí vai ser um custo que a gente vai querer pagar para migrar pro pro formato novo.  
**Luccas Speranzini:** Tá.  
**Amanda Martins Castanheira:** Então é nesse caminho, seriam todos os pedidos top a gente já criasse CCB mãe, tá?  
   
 

### 00:28:39

   
**Amanda Martins Castanheira:** E aí com novas reestruturações,  
**Luccas Speranzini:** Tá bom.  
**Amanda Martins Castanheira:** novas topups, teriam CCBs filhotes vinculados.  
**Luccas Speranzini:** Tá  
**Fabio Zveibil:** que é muito louco, né, que uma quando você for fazer uma CCB filhote,  
**Luccas Speranzini:** bom.  
**Fabio Zveibil:** quando você for fazer um top ou uma reestruturação, qualquer coisa que a gente queira fazer, ele vai ter ao mesmo tempo um contrato novo, que é uma CCB filhote, e um aditivo no contrato antigo, que é na CCV mãe. E a gente vai ter que abstrair essa complexidade do cliente, né? O negócio lá, faz toda assinatura de uma vez só,  
**Luccas Speranzini:** Uhum.  
**Fabio Zveibil:** uma tela, o cliente não vai ler mesmo, menos, não sei, aquele 0,1% que vai ler, vai encher o saco, tal.  
**Luccas Speranzini:** E são dois boletos ou um boleto depois?  
**Amanda Martins Castanheira:** Se for a mesma data de vencimento,  
**Fabio Zveibil:** Então,  
**Amanda Martins Castanheira:** aí vai um só.  
**Luccas Speranzini:** Tá.  
**Amanda Martins Castanheira:** Aí fica num formato de lon group. Até a gente tava falando isso hoje com o time e aí fica um boleto  
   
 

### 00:29:35

   
**Fabio Zveibil:** bom ponto, né?  
**Amanda Martins Castanheira:** só.  
**Fabio Zveibil:** Não, não vai ser a mesma data de vencimento, a não ser que a gente faça ser a mesma data de vencimento.  
**Luccas Speranzini:** Tem que forçar,  
**Fabio Zveibil:** Eh, se o cliente pegou o primeiro contrato do dia 27,  
**Luccas Speranzini:** né?  
**Fabio Zveibil:** a probabilidade dele pegar o top no dia 27 é 130 avos.  
**Luccas Speranzini:** 30. Exatamente.  
**Fabio Zveibil:** Então, a gente vai ter que fazer isso, a gente vai ter que fazer isso acontecer.  
**Eduardo Costa:** Amanda uma dúvida. A gente tava até conversando mais cedo, né? Mas acho que vale trazer a dúvida aqui também. Então, imagine que o cliente já tá nessa estrutura de mãe e filhote e ele tem um contrato de autoativo,  
**Amanda Martins Castanheira:** Eu  
**Eduardo Costa:** né? Se ele chegar até a gente e pedir um opcel, ele quer um valor adicional. Então, a gente criaria uma nova CCB filhote. Então, eu passaria a ter duas CCB filhotes. Digamos que a gente faça na mesma data de vencimento. A gente vai por esse caminho, ao invés de, por exemplo, eu quitar o contrato filhote que já tinha e criar o novo.  
   
 

### 00:30:32

   
**Eduardo Costa:** Então, eu poderia ter dois ou três eh em paralelo, ao invés de eu, digamos assim, ficar renovando ele. Seria isso?  
**Amanda Martins Castanheira:** entendi que sim, seriam vários filhotes vinculados a receber mãe. A gente até perguntou pro time jurídico se tinha um limite de CCB filhotes. Eles disseram que não, que até agora ninguém definiu essa necessidade, tá?  
**Luccas Speranzini:** Mas esse negócio do Fábio, então toda vez que você tiver uma filhote adicional, você tem que botar esse esse adicional dentro da CCB mãe via aditivo, né? É o que você falou.  
**Fabio Zveibil:** É o era o desenho que estava duas semanas atrás.  
**Luccas Speranzini:** Então  
**Fabio Zveibil:** Tem que ver se mudou ou não. Esse era o desenho.  
**Luccas Speranzini:** tá.  
**Fabio Zveibil:** Mas o Edu falou um negócio que agora pensei em outra coisa. Eh, só pra gente não esquecer de ter essa essa possibilidade. Cliente fez a primeira primeira CCB, a original, a uma taxa de 6,67%,  
**Luccas Speranzini:** Isso.  
**Fabio Zveibil:** porque ele era muito ruim naquela época e ele topou. Aí ele performou bem, dois anos depois ele veio e falou assim:  
   
 

### 00:31:31

   
**Amanda Martins Castanheira:** เ  
**Fabio Zveibil:** "Ah, quero mais dinheiro". Eu falei: "Nossa, que legal esse cliente, apesar dele ter recebido a pior taxa lá atrás, porque eu achava que ele era muito ruim, ele era muito bom. Ele pagou todas as 24 parcelas deles em dia, então eu tô disposto a dar para ele agora mais dinheiro com uma taxa muito mais baixa. Como é que eu faço, né? Eu deveria sim quitar a filhote original e fazer uma filhote nova com a taxa nova ou fazer o  
**Luccas Speranzini:** Угуm.  
**Fabio Zveibil:** preço blended. Mas o preço blended é ruim porque o cliente vai ter dois contratos. Ele vai ter um contrato de R$ 20.000 com 6,67 e um outro contrato de 10 de R$ 10.000 R000 que eu vou botar 1,39 pra taxa média da e quatro que é a dele, ou não. Putz, provavelmente esse negócio não funciona. Então, acho que a gente deveria ter previsão pros dois cenários. Sempre empilhar filhotes ou eh ter a possibilidade de cancelar uma filhote e fazer uma filhote nova nas novas condições.  
   
 

### 00:32:28

   
**Fabio Zveibil:** Vai ter vai ter casos, né? E a gente vai ter que ter previsto para fazer os dois, que era a doideira que a gente tava, como é que era o negócio lá que a gente tava falando na semana passada do, ah, na segunda que o Gui falou pra gente aqui que não dá, quando é perfil ouro e o processo já foi, o cliente mudou a condição, não dá mais porque não tem a previsão em em contracts de de cancelar o contrato, ele já foi emitido. Aí eu tenho que ir lá no STF pedir a autorização para cancelamento do contrato que não foi assinado para para fazer um novo para dar mais dinheiro pro cliente. Então aqui é é típico caso de desenho, né, de tenho que prever isto desde o começo, né? Eu não tô É só o mensageiro, Guia.  
**Tatiana Nogueira:** né?  
**Fabio Zveibil:** Eu tô matando o mensageiro aqui, mas fica tranquilo, tá?  
**Tatiana Nogueira:** Acho que desenhar esses uses, né? Porque eu não sei se algum, tipo esse que você falou, eh, entraria numa renegociação e aí fecharia um contrato só, sabe? um novo contrato.  
**Fabio Zveibil:** Isso.  
**Amanda Martins Castanheira:** Tá.  
**Fabio Zveibil:** Ч.  
**Andre Sanches Baliulevicius:** E aí gera uma dúvida para mim também num passo futuro disso.  
   
 

### 00:33:32

   
**Andre Sanches Baliulevicius:** Ele tem dois duas CCBs filhotes e com vencimentos diferentes, taxas de juros diferentes. Para de pagar uma das duas,  
**Amanda Martins Castanheira:** Eu  
**Andre Sanches Baliulevicius:** como que fica o processo de retomada e assim por diante, né?  
**Amanda Martins Castanheira:** vou aprofundar nesses cenários como que vai ficar e inclusive a parte de  
**Andre Sanches Baliulevicius:** Vai tá sempre no mesmo fundo, né?  
**Amanda Martins Castanheira:** retomada.  
**Andre Sanches Baliulevicius:** Mas se a gente retomar para pagar metade do empréstimo que ele não pagou, o outro empréstimo perde a garantia, porque aí não tá mais alienado a nada. Como funciona isso? M.  
**Fabio Zveibil:** Eh,  
**Amanda Martins Castanheira:** Eu vou investigar como que a gente vai ver.  
**Fabio Zveibil:** é a mãe, do que eu entendi, tá com o legal, é a mãe, a mãe que manda, né?  
**Andre Sanches Baliulevicius:** Aí tem que quitar os dois,  
**Fabio Zveibil:** Como na vida, né?  
**Andre Sanches Baliulevicius:** talvez.  
**Fabio Zveibil:** Eh, então, dificilmente que aconteça, né? Que ele pare de pagar um outro, mas pode acontecer um atraso curto lá, ele esqueceu, tal.  
   
 

### 00:34:31

   
**Fabio Zveibil:** Mas sim, eh, como ela tá vinculada na mãe, um inad implemento numa filhote, eh, significa um iná de implemento na mãe e aí ativa o processo. Mas acho que é um bom ponto para validar ali com legal,  
**Andre Sanches Baliulevicius:** né?  
**Fabio Zveibil:** tá?  
**Andre Sanches Baliulevicius:** Porque uma diferença grande numa taxa de juros entre contratos pode forçar, né, a inadinfluência na taxa mais alta até para ele tentar forçar uma renegociação, né?  
**Fabio Zveibil:** Por isso que a gente não, provavelmente não deveria deixar ter dois boletos, né? Ter duas diferentes.  
**Andre Sanches Baliulevicius:** Pois é.  
**Fabio Zveibil:** A gente deveria agrupar isso de novo, sempre transparente pro cliente, agrupar no back, né? abstrai a complexidade do cliente e no fim das contas ele tem o boleto ali.  
**Eduardo Costa:** Eh, e essas decisões vão ser importantes porque dependendo do modelo que a gente adotar, ele traz mais ou menos complexidade na parte de desenvolvimento. Por exemplo, se a gente sempre quitasse o contrato e criasse o novo, eh, tem algumas implicações de questão de caixa, né, e questões até de isso poder mascarar inadimplência, né? Tô sempre quitando, gerando novo, mas do ponto de vista de desenvolvimento ele é mais fácil, porque eu vou quitar um contrato e aí todas as condições novas que que o cliente tá solicitando, eu vou colocar em um contrato novo.  
   
 

### 00:35:53

   
**Eduardo Costa:** Agora quando eu preciso manter várias, aí tem algumas condições que a gente tem que considerar, né? Porque vão ser contratos com características diferentes. Você tem que meio que fazer uma combinação e tudo mais. Eh, mas talvez a gente vá pro cenário que a gente vai usar os dois, né? Igual esse exemplo aí que o que o Fábio trouxe, dependendo do cliente vai fazer sentido por um caminho ou outro. Mas a gente vai puxar conversas com algumas pessoas, né, de e tudo mais para entender se a gente usa os dois, se vai pro um ou pro outro. Acho que a ideia é focar bastante nisso na semana que vem. M.  
**Luccas Speranzini:** Boa. Ô, ô, Amanda e Ed Edu. Acho que vale a pena, então, até pra gente não gastar mais tempo aqui nesses detalhes,  
**Amanda Martins Castanheira:** Так.  
**Luccas Speranzini:** eh, vamos pegar uma reunião assim longa na semana que vem, acho que de uma, duas horas ali para ir nesses pormenores assim. E aí eu acho que tem que pegar todo, tem que ter um um framework que eu consiga garantir que a gente tá eh atacando todos os pontos, né? Porque tem pontos de legal, tem pontos contábeis, tem pontos de retomada, tem pontos de crédito, tem pontos de eh pricing, tem pontos em e tem pontos de experiência pro cliente também esse negócio dos dois bolets.  
   
 

### 00:37:00

   
**Luccas Speranzini:** Então assim, no mínimo seis aspectos diferentes que a gente precisa garantir que a gente tá cobrindo todos para gerar isso que é o output que o Edu precisa no final do dia, que é eh saber qual que é o tamanho do escopo do negócio. E e e a gente tá consciente em qual que é o tamanho do problema que a gente quer atacar de primeira, ou a gente já quer tocar o negócio inteiro. Acho que o timing agora é bom porque Liga conseguiu evoluir,  
**Amanda Martins Castanheira:** Vamos.  
**Tatiana Nogueira:** M.  
**Luccas Speranzini:** né, no que tava faltando. Então acho que deve ter destravado alguma coisa. A gente vale a pena fazer. M.  
**Amanda Martins Castanheira:** Sim, eu vejo uma agenda aqui,  
**Fabio Zveibil:** Acho, acho que tô tô esperando,  
**Amanda Martins Castanheira:** senor.  
**Fabio Zveibil:** tá? Ainda não recebi.  
**Amanda Martins Castanheira:** M.  
**Fabio Zveibil:** E quando que é o cartão? Quem tem a data do cartão aí? 15 de abril. É, tô querendo ver esse contato também.  
**Tatiana Nogueira:** Bó, combinado? Então, a gente puxa um separado. E aí, o outro tema que a gente colocou para falar aqui também é do público, do percentual do público que a gente vai colocar pro teste, né?  
   
 

### 00:37:55

   
**Tatiana Nogueira:** Lembrando que a ideia é testar arquitetura, então a gente tá eh buscando um percentual baixo ali para não impactar a originação. E aí o Zé vai detalhar um pouquinho melhor, mas eu quis trazer esse desenho só para mostrar aonde que a gente tá fazendo esse recorte, né? Então, depois que o lead é aprovado na APQ, a gente tem um pré-filtro ali para ter mais chances dele ser perfil ouro. É aí que vai entrar eh o percentual que o Zé vai explicar, tá? Mas eh aí eu vou deixar para você explicar já esse 1%, tá, Zé? Eh, pulo pro próximo slide,  
**Lucas Satiro:** Pula, pula, por favor.  
**Tatiana Nogueira:** tá bom?  
**Lucas Satiro:** Boa,  
**Tatiana Nogueira:** Bora lá.  
**Lucas Satiro:** gente, tudo bem? Se 1% aí que a Tati tava falando, ele sai desse grupo novo autoect que tá marcado. Então ele seria 35% do que vai ser elegível ali no teste AB, considerado elegível no teste AB e do que também vai ser considerado ali, possivelmente vai ser realmente um perfil ouro ali em aprovação. Então esses 30% 35% seriam suficiente pra gente ter pelo menos um fechado aqui. considerando as conversões etapa a etapa de alto serviço que a gente tem hoje.  
   
 

### 00:39:07

   
**Lucas Satiro:** Então, foi o que eu peguei como base aqui para ter pelo menos esse um fechado. Eh, a gente pode conversar um pouco mais aqui sobre os números e afins, qualquer dúvida remanescente, mas a gente também tem uma opção aqui de talvez, ah, eu quero chegar numa vol de ao invés de ter um fechado, a gente ir para uma certa volumetria em pasto ou alguma coisa do tipo e aí diminuir esses 35% aqui, tá? Mas primeiro,  
**Tatiana Nogueira:** Acho que é isso, a gente vai ter que acompanhar, né? Então assim, na primeira semana acho que a gente já tem que ver, passou algum lead, não passou, né? Eh, para avaliar, porque um realmente é muito pouco, né? E aí acho que um ponto que eu pedi pro Zé trazer, que é importante a gente discutir, que que a gente tá eh levantando aqui de possível perda, tá? Então, o o Zé colocou aqui numa possível perda de 56 contrato, que daria usando ticket de 20.000, daria 1 milhão, né? 1.1. Então esse é um ponto paraa gente alinhar também.  
**Lucas Satiro:** Isso. Esse daqui seria mais ou menos ali a estimativa do que eu fiz de perda, considerando que a gente não teria nenhuma régua de recuperação dos leading que foram ali eh que foram descartados por refluxo.  
   
 

### 00:40:18

   
**Lucas Satiro:** Lembrando que aqui nessa esteira todo mundo que for por refluxo vai ser descartado ali e por isso acaba ficando esse número mais alto.  
**Luccas Speranzini:** É, acho que é boa simulação. E mas aqui, Tati, eu tô bem tranquilo, tá? Eu acho que vocês podem começar com isso. A gente vai aprendendo, a gente vai vai acompanhando essas conversões, elas vão ser, igual o Fábio sempre fala, né? A única coisa que a gente sabe é que os números vão ser bem diferentes do que que tava aqui nessa tela, né? Então, começa desse jeito. E tem uma uma certeza que eu tenho é que depois que o Gui falou que a gente não vai conseguir assinar o contrato em tela, esse um fechado ele não vai aparecer. Você pode botar 1000, 2000, 5.000 nesse grupo, que esse um fechado dificilmente ele vai aparecer. Uma brincadeira parte começa assim,  
**Tatiana Nogueira:** É.  
**Luccas Speranzini:** a gente vai evoluindo, sabe? A gente vai vendo, a gente vai abrindo mais se precisar.  
**Fabio Zveibil:** Yeah.  
**Luccas Speranzini:** O o que o o que o que o que é bom é que independente se ele vai chegar com um fechado lá no fim,  
   
 

### 00:41:06

   
**Tatiana Nogueira:** He.  
**Luccas Speranzini:** o objetivo inicial do do primeiro miles é garantir que a gente tá vendo o lead passando,  
**Tatiana Nogueira:** Perfeito.  
**Luccas Speranzini:** cumprindo as regras necessárias em cada uma das etapas. Então aqui acho que ele é ele é minor para mim o percentual. E esse 1 milhão também tá tá tranquilo aqui,  
**Tatiana Nogueira:** Tá.  
**Luccas Speranzini:** pelo menos do meu lado.  
**Tatiana Nogueira:** OK. Tá bom. Era mais pra gente alinhar mesmo isso. E aí, eh, Guida, acho que é legal a gente priorizar no a primeira prioridade de Q, de Q2 ser essa assinatura em contrato. Não sei se já já tá previsto.  
**Guilherme Malinski:** A primeira vai ser o cancelamento do contrato, tá? Que a gente conseguiu priorizar lá.  
**Tatiana Nogueira:** Tá bom.  
**Guilherme Malinski:** E aí a segunda já é essa. E aí o esforço é um mês, tá? Para implementar lá, pelo que eu vi. Mas a gente já tá com ela priorizada já para assinar em  
**Tatiana Nogueira:** Nossa\!  
**Fabio Zveibil:** Ah, vá. Não fala mais aí.  
**Guilherme Malinski:** tela, tá? Mas aí é uma coisa saborosa, né?  
   
 

### 00:41:59

   
**Guilherme Malinski:** Pro serverviço.  
**Fabio Zveibil:** Não,  
**Guilherme Malinski:** Assinatura em tela,  
**Fabio Zveibil:** não, não, não, não, não vem convencer pela qualidade daí do do negócio que vai ser entregue.  
**Guilherme Malinski:** pô.  
**Fabio Zveibil:** Vamos. p\*\*\*, por que que demora um mês, cara? Já tá, já tá  
**Guilherme Malinski:** é que vai ter que migrar a click lá,  
**Fabio Zveibil:** feito.  
**Guilherme Malinski:** a estrutura da click que a gente usa. A gente usa a V1, ela vai ser descontinuada, vai ter que usar a V3.  
**Fabio Zveibil:** Ah, é outra coisa. Tá, tá misturando as coisas aí.  
**Guilherme Malinski:** Não tô  
**Fabio Zveibil:** Estão me enfiando no enfiando no num no negócio que a gente quer ver na tela a p\*\*\*\*  
**Guilherme Malinski:** mesmo.  
**Fabio Zveibil:** da migração da plataforma.  
**Guilherme Malinski:** Não, mas vai chegar. A gente vai negociar esse prazo aí ainda. É o prazo macro que eles passaram lá. Mas a gente negocia com chocolatinho no imperso, um gradinho ali. A gente  
**Fabio Zveibil:** Uma migração,  
**Guilherme Malinski:** negocia.  
   
 

### 00:42:41

   
**Tatiana Nogueira:** Boa.  
**Fabio Zveibil:** uma migração de click sign V1 para V3.  
**Tatiana Nogueira:** Aí, só mais um ponto que  
**Fabio Zveibil:** Isso é um trabalho de catelor ou um trabalho de arquitetura conceitualmente?  
**Guilherme Malinski:** lá a gente entendeu como uma nova iniciativa,  
**Tatiana Nogueira:** eu  
**Guilherme Malinski:** tá? Porque a gente já não usava a assinatura em tela, só que para usar a gente vai ter que migrar o que tá feito lá hoje, sabe? Então é é um resumo assim,  
**Fabio Zveibil:** Como é que é em benefícios?  
**Guilherme Malinski:** eh, e-mail não tem assinatura em tela também.  
**Fabio Zveibil:** Então o benefício também vai se beneficiar disso.  
**Guilherme Malinski:** Opa. também. Com certeza.  
**Tatiana Nogueira:** queria ver com vocês, assim, a gente testando um contrato ali, arquitetura,  
**Luccas Speranzini:** Mas é que tem um negócio rapidão, Tati,  
**Tatiana Nogueira:** desculpa.  
**Luccas Speranzini:** que tem um negócio lá em benefício que eh lembra que o preço demorava? Pô, eu tenho pouquíssimo contexto, mas o preço demorava para sair. Então ele o cara dropava da tela e a gente ficava muito mais refém dele receber a mensagem lá ou ver no e-mail.  
   
 

### 00:43:39

   
**Luccas Speranzini:** Então meio que ele já dropou da tela. Aqui a tese é um pouco diferente, né? Esse cara continuou, a gente quer que ele vá até o fim. Ir pro e-mail é um problema, né? Mas é,  
**Guilherme Malinski:** Não, mas sai antes, tá? Provavelmente em abril já sai isso, tá? Porque o de cancelamento é rapidinho para fazer ali o end point novo de cancelamento. A gente já levantou o esforço e ainda em abril aqui, se a gente dedicar todo o esforço dos três deves que a gente tem lá, a gente consegue tirar antes, tá?  
**Fabio Zveibil:** É que se a gente pressionar um pouquinho mais, semana que vem tá pronto, né? Porque era Q2, aí virou um mês, aí o Gu já falou que é abril. Ah, vamos continuar aqui.  
**Guilherme Malinski:** Não, abriu é um mês,  
**Fabio Zveibil:** Tem mais 12 minutos.  
**Guilherme Malinski:** pô.  
**Fabio Zveibil:** Estamos mais 12 minutos aqui para você entregar esse negócio semana que vem.  
**Guilherme Malinski:** Não, abril é um mês, pô. Não é botou errado.  
**Fabio Zveibil:** Sim.  
   
 

### 00:44:29

   
**Guilherme Malinski:** abril é um mês.  
**Andre Sanches Baliulevicius:** Só comentando aqui, o Lucas levantou um ponto importante, falou do preço que demorava lá em consignado. No final, esse esse não era o impacto porque o cliente não tava em tela nesse momento. O preço ocorria lá na na primeira fase, onde a gente seleciona sequer ou não enviar o mas demorava de verdade, né? Resumindo, o que importa pra gente é que demorava por causa do pring dinâmico que tava respondendo com certa lentidão. E como tá rolaando pring dinâmico para tudo, vale a pena observar se não vai ter esse mesmo impacto aqui também, Lucas, né? Talvez seja pior aqui demorar o preço do que lá. Porque lá o cliente ainda não sabia se ia receber uma proposta nossa ou não.  
**Fabio Zveibil:** A gente falou com a Karina,  
**Luccas Speranzini:** M.  
**Fabio Zveibil:** com o time, eles falaram que não. Eh,  
**Andre Sanches Baliulevicius:** Então,  
**Fabio Zveibil:** mas vamos perguntar de outros jeitos em com frequência.  
**Andre Sanches Baliulevicius:** é porque porque assim quando a gente conversa com o Caio, caramba, mas o modelo de pricing dinâmico roda três modelos em não sei quantos milissegundos.  
   
 

### 00:45:37

   
**Andre Sanches Baliulevicius:** É verdade. Eh, que eu acredito que seja verdade, só que a integração para essa resposta chegar em alguma coisa que demorava ficava perdido no limbo por algum motivo. E aí eu acho que não era exatamente o modelo. Precisa ficar atento a isso. Mas só para levantar aqui para ir acompanhando.  
**Tatiana Nogueira:** Beleza? Aí a última coisa que eu ia só entender com vocês, a gente testando o primeiro fluxo, a gente fecha ali, então para de ter novos lits passando na nova esteira até virem os novos componentes ali, a gente conseguir aumentar, ter fluxo de fallback ou a gente deixa rodando? Eu gostaria de deixar rodando se não for um problema, tá gente? para a gente ir pegando novos pontos ali.  
**Fabio Zveibil:** Não sei se eu entendi a pergunta.  
**Tatiana Nogueira:** Assim, a gente quer testar a arquitetura ponta a ponta. Eh, consegui um caso lá de sucesso, eu vi que a arquitetura tá funcionando. Posso eh, eu continuo deixando entrar novos leads na nova esteira pra gente continuar testando ali ou a gente fecha a fim depois e só reabre ali a nova esteira quando a gente tiver os novos componentes, fluxo de bback.  
   
 

### 00:46:52

   
**Fabio Zveibil:** Não, não, continua. Só,  
**Tatiana Nogueira:** Fechou?  
**Fabio Zveibil:** só para quando eu tiver ficar c\*\*\*\*\*,  
**Tatiana Nogueira:** Tá bom.  
**Fabio Zveibil:** fala assim: "Putz, não tô,  
**Tatiana Nogueira:** Ah,  
**Fabio Zveibil:** não tô aprendendo nada porque o negócio tá dando pau".  
**Tatiana Nogueira:** sim, sim.  
**Fabio Zveibil:** Mas enquanto tá aprendendo,  
**Tatiana Nogueira:** Não, beleza. É que tá bom.  
**Fabio Zveibil:** eu deixo aberto.  
**Tatiana Nogueira:** Eu só fiz essa  
**Fabio Zveibil:** Agora tem que pensar se tem algum jeito de fazer manualmente.  
**Tatiana Nogueira:** pergunta.  
**Fabio Zveibil:** O Zé falou um negócio lá, isso assume que a gente não vai conseguir aproveitar as vezes. Tem um jeito manual de de fazer isso.  
**Tatiana Nogueira:** Tem de não perder o LD.  
**Fabio Zveibil:** Eh,  
**Tatiana Nogueira:** Você disse? Tem.  
**Fabio Zveibil:** é aí bota lá na no comercial para eles fazerem esse processo de forma artesanal.  
**Tatiana Nogueira:** A gente pode isso aí. Dá para Uhum.  
**Lucas Satiro:** Era  
**Fabio Zveibil:** Cria o lead de novo na esteira antiga,  
**Tatiana Nogueira:** Uhum.  
**Fabio Zveibil:** tal.  
**Tatiana Nogueira:** Dá. A gente pode já criar uma sheets, né, com esses leads e direcionar para um pro comercial.  
   
 

### 00:47:28

   
**Tatiana Nogueira:** Dá pra gente fazer assim.  
**Fabio Zveibil:** O ticket do perfil ouro é maior,  
**Lucas Satiro:** aqui.  
**Fabio Zveibil:** não, Zé, do que 20.  
**Lucas Satiro:** Aqui eu peguei aqui.  
**Fabio Zveibil:** Você pegou a média, né?  
**Lucas Satiro:** Peguei peguei uma médica.  
**Fabio Zveibil:** Perfil ouro. O, a gente tava até vendo lá com o Gui, né, que tava barrando tudo porque tem a regra dos R$ 30.000 lá na emissão do contrato automático, não é? E aí ninguém tava passando porque tudo gosto acima de R$ 30.000. Então aqui o impacto em ticket pode ser um pouco maior, mas a gente fizer processinho artesanal manual por fora, tá beleza.  
**Tatiana Nogueira:** Beleza? Então vou já puxar com o comercial isso. Eh, então acho que ficou aqui resumindo, né? A gente ficou de eh revisar ali o roadmap, a questão se eh se prioriza atendimento do cliente ou não, como é que a gente vai fazer isso. Eh, topup também, puxar uma reunião separada pra gente evoluir nessa frente. E agora essa questão do eh de ter essa lista para o comercial atuar. E aí na próxima agenda eu devo trazer o update ali de como que tá a evolução,  
**Luccas Speranzini:** Oh.  
**Tatiana Nogueira:** se a gente vai conseguir manter dia se realmente vai ter que postergar essa data. E aí a gente já pode conversar do fluxo de fallback ali, essa questão do atendimento do consultor, se a gente faz agora ou depois. M.  
**Luccas Speranzini:** Zé, aquelas conversões ali são de de tela. Qual que é a sua a sua base ali?  
**Lucas Satiro:** São as conversões em desse grupo que seria perfil ouro no alerviço. Isso, isso mesmo.  
   
 

### A transcrição foi encerrada após 00:49:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr