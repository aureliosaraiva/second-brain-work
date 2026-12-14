# ð Observações  

 5 de mar. de 2026

## Novo AE \<\> dados

Convidados [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Elisama Santana Freitas](mailto:elisama.freitas@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [](mailto:cintia.soares@creditas.com) [Ana Peres](mailto:ana.peres@creditas.com.br) [Matheus Andrade](mailto:matheus.andrade@creditas.com) [Mauricio Adriano Fontes](mailto:mauricio.fontes@creditas.com) [~~Kauann Henrique De Oliveira~~](mailto:kauann.oliveira@creditas.com) [~~Mirella Rodrigues~~](mailto:mirella.rodrigues@creditas.com) [~~Damares Gois~~](mailto:damares.gois@creditas.com)

Anexos [Novo AE \<\> dados](https://www.google.com/calendar/event?eid=MDNncWZlaGU2M21ubm5hZ3RoZjQxY2R2bGVfMjAyNjAzMDVUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Kick-off Novo Auto Equity ](https://docs.google.com/presentation/d/1bPj8T_oQUCuTjFNliyPBT3dyjdh9WYHYUnZlTi2fXCI/edit?usp=drivesdk) [Notes - Novo AE \<\> dados](https://docs.google.com/document/d/1SnqlzrFuSxyoUo7LRa1FwFG5oXtNe-6w5-ek9mRO6dk/edit) 

Registros da reunião [Transcrição](?tab=t.1jtty1hsquk) 

  

### Resumo

Daniely Luz Santos iniciou a discussão sobre a nova arquitetura "user track" (substituindo a "eventra") com o objetivo de eliminar a duplicação de dados, embora Marina Prevot tenha levantado preocupações sobre a perda de processos de marketing durante a transição, levando a um acordo para continuar usando a "eventra" por enquanto. Aurelio Saraiva propôs uma camada de abstração para enviar eventos simultaneamente para "user track" e "eventra", e enfatizou com Marina Prevot a necessidade crítica de manter a comunicação dos eventos de conversão (*lead generated*, *pre-qualification analysis performed* e *credit analysis performed*) para as plataformas de mídia (Meta e Google), com Mateus Andrade concordando que um baixo volume inicial de testes não comprometeria os relatórios oficiais de Marketing. Renan Santos e Vinicius Gomes Felipe discutiram a estrutura de *leads* e o uso do Segment no frontend e MDM, e Vinicius Gomes Felipe se comprometeu a mapear todos os eventos consumidos hoje, classificando-os e compartilhando a lista com Renan Santos e Aurelio Saraiva até quinta-feira, para que eles possam avaliar a viabilidade para o prazo de abril.

### Detalhes

  - **Nova Arquitetura User Track e Eventos de Backend**: Daniely Luz Santos iniciou a discussão sobre a nova arquitetura "user track" que substituirá a "eventra", buscando eliminar a duplicidade de envio de dados para Kafka e Redshift. A parte de backend, que envolve o processamento de eventos e o envio para Segment, já está funcionando, mas o envio de dados de Kafka para Redshift está pendente e será finalizado neste trimestre. A preocupação é definir o melhor caminho para os dados de frontend, com uma proposta inicial de que os times construam a parte de frontend dentro da biblioteca, evitando o envio direto de eventos para Segment para maior flexibilidade ([00:01:25](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.jb5hld8m7ivd)).
  - **Preocupações de Marketing com a Troca de Arquitetura**: Marina Prevot expressou preocupação de que a troca para user track no primeiro teste não permitiria tempo hábil para refazer todas as integrações de marketing, o que poderia levar à perda de processos e de uma parte da originação. Foi feito um acordo para continuar usando a eventra por enquanto para evitar essas perdas ([00:01:25](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.jb5hld8m7ivd)).
  - **Estratégia de Abstração para User Track e Eventra**: Aurelio Saraiva sugeriu criar uma camada de abstração para que os eventos possam ser enviados simultaneamente para user track e eventra, permitindo validações sem comprometer a dependência exclusiva da user track. Eles também discutiram os impactos nos algoritmos de plataformas como o Facebook, enfatizando a necessidade de garantir a continuidade dos produtos ([00:02:50](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.lp7bijkfm2n)).
  - **Uso do Segment no Frontend**: Renan Santos perguntou sobre o uso do Segment no frontend de benefícios, e Aurelio Saraiva confirmou que ele se conecta diretamente. Aurelio Saraiva desaconselhou a substituição do SDK do Segment no frontend, mas propôs criar uma abstração que acesse o Segment dentro do navegador, instalando a biblioteca de abstração e o Segment lado a lado ([00:04:23](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.fbt9qzxrcd8s)). Essa abordagem visa evitar o acoplamento direto com o fornecedor ([00:05:21](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.uoy75ujpo2nx)).
  - **Vantagens da Biblioteca Track do Frontend**: Renan Santos destacou que a principal vantagem da biblioteca track no frontend é a padronização, visto que ela usa o Segment por trás, mas padroniza o envio de dados com tipagem ([00:05:21](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.uoy75ujpo2nx)). Sem essa padronização, cada time ou projeto teria que definir a estrutura de dados a ser enviada, o que poderia gerar inconsistências, embora o Segment atualmente não bloqueie chaves arbitrárias ([00:06:31](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.nrozrrszyxif)).
  - **Necessidade de Mapeamento de Eventos Prioritários**: Daniely Luz Santos levantou a necessidade de mapear os eventos que serão necessários para os times de CRM e Marketing. Eles precisam definir se o primeiro teste com 5% dos clientes ativará 100% das campanhas existentes ou se focarão nas campanhas de maior conversão, para entender os padrões de eventos necessários ([00:07:38](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.x6nyxic97fkm)).
  - **Eventos Mapeados e Complexidade de Orquestração**: Vinicius Gomes Felipe mencionou que já existe um mapeamento prévio de eventos principais, como descarte, aprovação de crédito e fechamento de contrato, mas o mapeamento precisa ser revisado para a nova complexidade do projeto ([00:08:57](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.rrhsk3p7dsrj)). Aurelio Saraiva esclareceu que não é necessário envolver o time de Comunicação para orquestrar os eventos antes de chegarem ao Segment, pois a Event Track já serve como essa abstração, resolvendo o problema de conectar o SDK do Segment diretamente em muitos locais ([00:10:12](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.86ghbwr86cuh)).
  - **Revisão da Estrutura de Eventos pela Perspectiva de Plataforma**: Aurelio Saraiva sugeriu que certas estruturas de eventos devem ser revistas e vistas sob uma perspectiva de componente de plataforma, e não como eventos isolados ([00:11:00](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.blnwyw3veix4)). O objetivo é que componentes da jornada, como a Long Application, emitam eventos automaticamente e padronizados, eliminando a preocupação de integração com o Segment ([00:12:05](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.s67jhabw0wrg)). Aurelio Saraiva tem uma tarefa de estruturar exemplos de eventos para enviar a Fabrício ([00:13:10](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.yscc0adhrisi)).
  - **Problemas Estruturais de Marketing e CRM**: Marina Prevot resumiu que existem três problemas distintos: CRM, mídia paga e a reestruturação dos eventos de Créditas. A primeira prioridade é atualizar a tabela central de marketing, que depende da estrutura de dados que será alterada, para evitar a perda de leads nos relatórios e a quebra dos ETLs reversos para a Braze ([00:14:39](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.63g0b3323ko4)).
  - **Complexidade da Tabela Funil e Leads Retornados**: Daniely Luz Santos declarou que a tabela "funil", que serve de base para as estruturas atuais, será descontinuada na migração por ser complexa de reestruturar, o que afeta a tabela do Mateus ([00:16:09](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.pz1alylbzg7k)). Eles precisam decidir se a informação de "leads retornados" (leads return) será transformada em um evento ou se será criada uma nova tabela em Data, ressaltando que mexer nos ETLs reversos será inevitável se todos os eventos necessários não forem gerados ([00:17:29](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.tkwfomo2nktq)).
  - **A Estrutura de Leads e a Dependência do Core**: Renan Santos explicou que os novos leads não terão dados no Core, sendo todos gerenciados pela plataforma e centralizados na \*low application\*. A tabela de \*raw data\* de marketing continuará existindo, mas o enriquecimento dos dados terá que ser feito com base nas tabelas da \*low application\* e não mais no Core ([00:21:01](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.h3k8iif9hyip)).
  - **A Importância da Estrutura de Tabela para Marketing e o Problema do ETL Reverso**: Marina Prevot afirmou que Marketing continuará precisando de uma tabela de leads que detalhe a evolução por canal e a etapa na esteira ([00:19:49](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.1j0o19sx7y16)). Eles consideram que criar uma nova tabela para os novos leads implicaria refazer todos os ETLs reversos para a Braze, um trabalho que levou meses. Eles precisam de uma solução rápida para os primeiros testes, visto que o refazer completo dos eventos é um projeto de longo prazo ([00:18:50](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.2gdf1o978swg)) ([00:23:06](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.g8zfo8l89s7)).
  - **Prioridade Crítica: Eventos de Conversão para Algoritmos de Mídia Paga**: Marina Prevot e Aurelio Saraiva concordaram que a prioridade crítica é manter a comunicação dos eventos de conversão para as plataformas de mídia (Meta e Google) para evitar que os algoritmos de campanha sejam comprometidos. Os eventos cruciais são: \*lead generated\*, \*pre-qualification analysis performed\* e \*credit analysis performed\* ([00:24:00](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.rw51se1n5z8e)) ([00:26:17](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.szm2vt13wgou)).
  - **Acordo de Baixo Volume Inicial de Teste**: Aurelio Saraiva tranquilizou o time ao garantir que o volume inicial de leads (talvez 1000 por mês) não será suficiente para quebrar os relatórios oficiais de Marketing, e que o teste AB não será na camada de Marketing ([00:25:19](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.v2uvbr7wneze)) ([00:29:34](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.2f8bd3fv7tsk)). Mateus Andrade concordou que um volume baixo (500 a 1000 leads) não afetará drasticamente a otimização de campanhas ou relatórios e que, no início, eles podem fazer consultas mais simples para extrair dados mínimos para o acompanhamento ([00:27:33](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.bcztaer43i95)).
  - **Disponibilização da Tabela Low Application para Analytics**: Daniely Luz Santos confirmou que a tabela \*low application\* (LAAP) será disponibilizada para Analytics no momento zero, resolvendo o problema de dados analíticos para os leads da nova esteira ([00:30:33](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.wyq0he4cta9l)). Eles priorizarão definir os eventos essenciais para o impacto no algoritmo (\*momento zero\*), seguidos pelos eventos para a expansão do MVP (\*momento dois\*) ([00:31:45](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.ljdxjfpznpz0)).
  - **Eventos Críticos e Escopo da Primeira Entrega**: Renan Santos revisou os eventos críticos: \*lead generated\* e PQ continuarão os mesmos ([00:35:35](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.cm7nw05m6hqt)). \*Lead AC\* (aprovação de crédito) será um evento novo, pois a AC será nova, e os eventos de descarte e \*lead revivido\* podem não existir na primeira entrega por falta de atuação humana. Eventos como aprovação de crédito, contrato assinado e contrato finalizado precisam ser gerados, embora o \*contrato finalizado\* esteja fora do escopo da \*low application\* ([00:36:42](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.6xrsoo1p8soo)).
  - **Tratamento de Dados de Contato e MDM**: Vinicius Gomes Felipe levantou a preocupação sobre o fluxo dos eventos afetar a injeção de dados no Master Data Management (MDM). Daniely Luz Santos esclareceu que a nova arquitetura visa que a \*Person\* seja o MDM (Personacta MDM), e a Segment gera o \*User ID\*, desacoplando-se do MDM ([00:43:20](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.5g8vhpldre6j)) ([00:45:17](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.qfgac65yw7mx)). Aurelio Saraiva adicionou que, embora o MDM possa ser alimentado para comunicações relacionais, as comunicações transacionais (como aprovação de crédito) devem ser em tempo real (real time) e não depender do fluxo de MDM/CDP ([00:44:25](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.5vy1ljbmltzp)).
  - **Próximos Passos e Definição de Eventos**: Marina Prevot propôs duas reuniões futuras: uma técnica para definir eventos e outra para relatórios. Daniely Luz Santos sugeriu que a reunião de relatório pode ser substituída pelo envio da tabela \*low application\* para Mateus ([00:53:54](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.5sd6g0pi2pa6)). Vinicius Gomes Felipe se comprometeu a mapear todos os eventos consumidos hoje, classificando-os em essenciais, importantes e menos importantes, e compartilhar a lista com Renan e Aurelio Saraiva até quinta-feira, para que eles avaliem a viabilidade e priorização para o prazo de abril ([00:55:51](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.sh6l5agibqrq)). Eles reconheceram que o volume total de eventos (possivelmente mais de 10) é grande e que as próximas etapas dependem da definição clara de eventos críticos para a primeira entrega (Momento Zero) ([00:56:44](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.lg76h57e0cu4)) ([00:58:32](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.o2w5igrkkrmr)).
  - **Alinhamento e Influência da Business Unit (BU)**: Renan Santos observou que a pauta pode se tornar menos extensa no futuro, mas o alinhamento continuará conforme novas datas surgirem, com a participação de alguém da área, embora a identidade exata não tenha sido confirmada. A decisão final sobre aumentar o compartilhamento de leads permanece com o time, mas a BU tem influência sobre prioridades e necessidades ([00:59:38](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.nq7tlqsbtznh)).
  - **Tarefas de Engenharia para Core Components**: As responsabilidades da Engenharia para os componentes centrais foram delineadas, incluindo a emissão do evento com a estrutura atual da C, a sinalização de um novo evento e seu direcionamento para a nova esteira. Isso também envolve o envio de eventos essenciais, como CRM e "track", para garantir a entrega ([00:59:38](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.nq7tlqsbtznh)).
  - **Uso de Eventos no Frontend e Integração com Segment**: Houve uma discussão sobre o uso de eventos do frontend, com Marina Prevot esclarecendo que eles são usados, mas principalmente para SMS institucional nesta etapa. Renan Santos mencionou a necessidade de eventos para monitoramento de produto e design (como a experiência do usuário), o que exige a continuação do uso da biblioteca que já envia dados para o Segment ([01:00:31](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.49mfikxd4diu)).
  - **Coleta de Dados de Formulários (Form Fields)**: O tema da coleta de dados de campos de formulário (form fields) foi abordado, com Victor Valar questionando se a coleta havia sido interrompida. Renan Santos confirmou que o envio para o Amplitude foi parado devido ao alto custo, mas o Segment ainda coleta os dados, os quais estão sendo enviados para o Mixpanel para que o time de design monitore a perda campo a campo ([01:00:31](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.49mfikxd4diu)).
  - **Definição de Eventos Prioritários e Próximos Passos**: Foi levantada a possibilidade de discutir se o volume de eventos coletados, incluindo a análise campo a campo, é realmente necessário, embora Marina Prevot tenha afirmado que esse é o dado oficial. Na prática, a equipe estava priorizando apenas eventos básicos de clique, como botão e troca de tela, com a equipe concordando em fechar este tópico por enquanto e seguir para o próximo escopo, e Marina Prevot se comprometeu a trabalhar no arquivo e enviá-lo ao canal para que a equipe possa acompanhar ([01:01:15](https://docs.google.com/document/d/1jsoDNmc2FSDTfT-xYxvvlJslrkhukitfMhxhjhLbqnQ/edit?ouid=108913238464406425154#heading=h.8w0gop1f7gk2)).

### Próximas etapas sugeridas

  - Aurelio Saraiva irá estruturar e enviar exemplos de estrutura de eventos para Fabricio D'Morison Da Silva Marinho, e checar se o evento \`closer probability\` tem dependência com o core.
  - Aurelio Saraiva irá mandar um evento novo de atualização para sinalizar que o lead entrou na esteira nova.
  - Vinicius Gomes Felipe irá mapear o que o time de CRM consome da \`Lid do Etern\` via ETL reverso, priorizando os eventos, e compartilhar com Renan Santos e Aurelio Saraiva até quinta-feira.
  - Marina Prevot irá adicionar os eventos de mídia ao documento de mapeamento de eventos junto com os eventos de CRM.
  - Marina Prevot vai trabalhar no arquivo e enviá-lo para o canal "novo deve ser novo a dados" para que a conversa continue com mais evidência e base.
  - Renan Santos vai procurar o nome da pessoa da área na BU para enviar para os participantes.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=NLXXd0Gb57u8MkquS9DiDxIWOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 5 de mar. de 2026

## Novo AE \<\> dados - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** Eh, a gente até começou na última reunião sobre a utilização eh do da nossa nova user track, que é a que substitui a event, que é acho que não sei se todo mundo tem o contexto, a evento, alinhado ali com acquisition. E aí ali eh, a gente fez um uma refaturação barra melhorias que a gente precisava. Eh, essa user track, ela a gente ainda tem uma parte que é pegar o dado que vem e disponibilizar em tópicos do CFCA pro time para poder disponibilizar no headshift. E aí, basicamente, a ideia é que eh vocês não precisariam ter aquela duplicidade de manda pro CAFCA e manda pro, tipo, no caso, né, quando não precisar mandar, se mandar para segment, a gente consegue mandar pro headshift, que era um ponto que a gente gerava de retrabalho. Eh, isso a gente tá apaziguado aqui, a gente vai focar para finalizar nesse quarter. Então, e a parte de back endos dados, os eventos, eh, e gerar lá dentro da segment, isso já tá fechado, né, Fabrício? Já tá funcionando. O que não tá é a parte de mandar do cf pro headshift. E aí o que a gente tava discutindo é sobre os dados do front end, qual seria o melhor caminho?  
   
 

### 00:01:25

   
**Daniely Luz Santos:** Eh, para passar para vocês dois, porque eu acho que é importante eu fechar esse aqui, é a nossa proposta de passar o chapéu é teria como eh vocês construírem a parte do frontend de dentro da a lib, né,  
**Aurelio Saraiva:** Угуm.  
**Daniely Luz Santos:** do frontend. É liberando na seara mais complexa para mim, a libendro dessa user track pra gente não mandar os eventos diretos para segment. Isso na visão de que se a gente tá fazendo uma arquitetura nova, se ela começar já não indo para segment, a gente tem uma flexibilidade muito maior aqui dentro da creditas, né? Senão o cenário vai ser começar lá na segment até que a gente consiga entender porque a gente não é o expert para fazer essa parte de frontend, então não gostaria que fosse a gente também aqui. Pronto, falei minhas partes, Marina.  
**Marina Prevot:** Ô, Adani, a gente teve uma conversa no começo da semana porque aqui em marketing a gente tava bem preocupado eh com essa esse primeiro teste, porque se a gente trocasse para user track já agora para esse primeiro teste, a gente não ia ter tempo de fazer refazer todas as integrações de novo. Então, a gente tinha até feito um combinado de continuar usando a eventra, eh, pra gente não ter perda de perda dos processos aqui de marketing e perder eh um pedaço significativo ali da originação.  
   
 

### 00:02:50

   
**Marina Prevot:** Então, Segunda,  
**Aurelio Saraiva:** Eh, esse é um ponto, a gente teve uma reunião, acho que foi na, não lembro agora se foi essa semana, tá com marketing,  
**Marina Prevot:** segunda-feira.  
**Aurelio Saraiva:** é justamente por causa disso aí, né? o dos impactos, isso lá no em todos os algoritmos envolvendo Facebook, e tudo mais aí, né, para garantir algumas continuidade do dos produtos, né, porque uma simples distribuição de de elite de um canal pro outro, né, poderia impactar os algoritmos, né? Eh, então assim, se se der, a gente vai pela user user track, não, user API, user track. E aí, senão o ideal seria via track, tá? O que a gente pode fazer? A gente pode criar alguma, talvez camada de abstração ali já no processo que eh a gente consegue talvez mandar para user track, para event ao mesmo tempo quando precisar ali, né, para ir validando os testes, sabe? Alguma, algum modelo que a gente consiga ir validando, né, sem que eu esteja comprometido com a user track ali, tá? A gente pode pensar no modelo parecido com isso aí, tá?  
**Renan Santos:** Eh, Aurélio, pro fronte de benefícios, você sabe se foi enviado evento pro segment, se foi usado o event track ali pelo menos mesmo?  
   
 

### 00:04:23

   
**Aurelio Saraiva:** foi usado o segment direto.  
**Renan Santos:** O front se conecta direto com o segment,  
**Aurelio Saraiva:** Sim, sim. Tá o É o que eu o o ponto é o seguinte,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** tá? Eu até tava conversando esse esse ponto aí com o Fabrício, tá?  
**Renan Santos:** M.  
**Aurelio Saraiva:** Eh, eu acho que é o seguinte, eh, substituir o SDK do segment a gente não deveria fazer, tá? No front end, tá? No back end a gente pode substituir tranquilamente, tá? Mas no front end eu acho que não, porque elas são otimizados, né, para frontend. Não significa que a gente não possa criar uma abstração ali para acessar o segment dentro do navegador, sabe? Ou seja, eu instalo lado a lado, eu instalo a libstração mais o segment de lado a lado, ou seja, as duas sempre funciona junto ali, né? Só que em vez da dos eventos serem enviados diret, eu chamar o segment para enviar o evento, né? Eu vou chamar essa liba lib chama o segment dentro da mesma da mesma página ali, tá? Isso a gente consegue fazer e criar essa abstração aí, tá?  
   
 

### 00:05:21

   
**Aurelio Saraiva:** Eh, até pra gente evitar esse acopulamento com com o fornecedor,  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** né?  
**Renan Santos:** Eu vou só comentar que a maior vantagem da LIB track do front é padronização. Na prática, ela não ela ela não substitui o segment porque ela usa o segment. A aplicação tem que instalar o segment, tem que ter o segment como pacote e o o event track não carrega a lib, ele usa a lib, né? Então é é um é público ali. Então na prática, o que ele faz é eh apesar de você chamar ali, né, uma instância do event track, ele tá usando o segment por trás, só que ele padroniza com tipagem,  
**Aurelio Saraiva:** Так.  
**Renan Santos:** né, no geral. Então ele tem tipos pré-definidos que não vão impedir que eu use um tipo errado, mas vai marcar no meu projeto ali que eu consigo burlar isso, tá? Mas na prática eu sei que eh eu conheço a estrutura, ele me traz a estrutura de eh que foi definida para para eventos de frontend  
**Aurelio Saraiva:** M.  
**Renan Santos:** segment. Essa é a maior vantagem. Se não tiver ela, sem problema, eh daria para usar só o segment livre do segment no fronte.  
   
 

### 00:06:31

   
**Renan Santos:** O problema seria a padronização, que qual estrutura de dados enviaria? Cada projeto, cada time teria que saber implementar isso no código ali para limitar, sabe? E aí eu tô dizendo isso com base no que existia. Eu não sei se a gente o segment não bloqueia. Eu posso enviar o que quiser pro segment como como chave, desde que ele aceite os dados ali, né?  
**Aurelio Saraiva:** Por enquanto,  
**Renan Santos:** Eh,  
**Aurelio Saraiva:** por enquanto,  
**Renan Santos:** ah,  
**Aurelio Saraiva:** logo logo Fabrício vai  
**Renan Santos:** então, exato, é esse que o ponto. Esse bloqueio aí,  
**Aurelio Saraiva:** bloquear.  
**Renan Santos:** essa essa estruturação a gente deveria continuar tendo. Eu deveria continuar lá com um campo BU, um campo projeto, esqueci o nome lá, eh,  
**Fabricio D'Morison Da Silva Marinho:** M.  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** e campos muito específicos para os quais eu posso enviar ou deveria, eu poderia ter essa liberdade de escolher a estrutura dos agendos, sabe? Acho que isso que depende assim se a gente vai ter uma libonada a estraqueamento de dados ou não. Eu posso usar o segment direto. M.  
**Daniely Luz Santos:** É, eu vou aproveitar, eu tô com a mão levantada e começar já puxar essa brecha pro que você trouxe, que acho que é muito importante, que é a minha dúvida aqui é pro time de CRM, eh, e marca esse aqui com a com a Marina,  
   
 

### 00:07:38

   
**Daniely Luz Santos:** que é a gente já tem uma lista olhando pro que tem, o que vai precisar dos eventos, quais são os eventos que a gente vai precisar aqui. E e uma outra dúvida é, a gente vai ativar para esses 5% 100% das campanhas que já existem ou vai selecionar as que têm maior conversão? Porque se a gente tiver isso, a gente consegue entender quais são os padrões que vão precisar ser gerados, né? Quais são, como que vai ser a nomenclatura correta dos eventos. E acho que dá pra gente criar um plano, mas aí eu aproveito que o Vini tá com a mão levantada e já passo para vocês que é tipo quais são os eventos que a gente vai precisar e se a gente vai precisar de começar já momento zero com 100% dos eventos, sendo que é 5%. Eu tenho algumas dúvidas, tipo o que que é crítico, que não pode e o que se se vocês decidiram alguma coisa sobre isso.  
**Vinicius Gomes Felipe:** Ainda não, não temos ainda os eventos mapeados. O que que a gente já tem, tá, só para vocês entenderem, a gente já tinha feito inicialmente eh um primeiro levantamento do que eram os eventos principais pra gente criar ali as nossas principais réguas. Ah, inicialmente a gente tinha passado já inclusive ali paraa TAT, eh, mas no começo do ano, tá?  
   
 

### 00:08:57

   
**Vinicius Gomes Felipe:** H, com esse projeto acabou não evoluindo tanto, mas a gente já tem, por exemplo, o evento de eh descarte, evento de eh aprovação de crédito, fechamento de contrato, esse tipo de coisa. Então, a gente já tem uma prévia de mapeamento, mas a gente vai precisar se debruçar um pouco mais aqui, entendendo agora essa nova complexidade do projeto como um todo e se esses já suprem a nossa necessidade. Então, a gente ainda não teve tempo assim hábil desde a semana passada paraa gente conseguir evoluir tanto, mas é o que a gente vai fazer aqui nos nos próximos passos em tanto de CRM quanto aqui junto com a Mari em Martec e tal. Mas eu tinha uma outra dúvida assim, não sei se eu vou trazer aqui. Eh, Aurélio, você tinha comentado em algum momento e eu posso tá falando muita besteira aqui no no Technase aqui, eh, que esses eventos gerados da BU de Auto, eles deveriam passar, por exemplo, por communication ou algum outro time que orquestrasse isso antes de chegar na segment. Eu não sei se a Event Track é esse orquestrador aqui ou se a gente tem que estender essa conversa ali para communication também ou algum outro time para não acoplar direto aqui no fornecedor. Lembro que você tinha trazido algum ponto em relação a isso.  
   
 

### 00:10:12

   
**Vinicius Gomes Felipe:** Eu não sei se a gente vai precisar evoluir essa conversa também antes da gente bater esses martelos aqui,  
**Aurelio Saraiva:** Tá?  
**Vinicius Gomes Felipe:** sabe?  
**Aurelio Saraiva:** Eh, nesse ponto aí da communication segment, eh, a gente não precisa envolver eles, não, tá? Eu acho que assim, eh, isso que a gente já tá falando de eventer tracking aí, tá? Eh,  
**Vinicius Gomes Felipe:** Já é o a solução.  
**Aurelio Saraiva:** já são já são o assunto de abstração,  
**Vinicius Gomes Felipe:** Então,  
**Aurelio Saraiva:** tá? O que eu o que eu não gostaria é que a gente conectasse,  
**Vinicius Gomes Felipe:** boa.  
**Aurelio Saraiva:** chamasse o SDK do do segment diretamente em vários locais, sabe por quê? Porque a hora que eu tiver que trocar,  
**Vinicius Gomes Felipe:** M.  
**Aurelio Saraiva:** eu não vou conseguir trocar com velocidade, tá? Então isso tá tá resolvido já. Eu alinho com o time de comunicação que é assim. E aí nas conversas que eu tive também com o Fabrício, eh,  
**Renan Santos:** อ  
**Aurelio Saraiva:** tava nesse ponto também. E eu acho que nesse ponto tá tá resolvido, tá?  
   
 

### 00:11:00

   
**Vinicius Gomes Felipe:** Boa.  
**Aurelio Saraiva:** A gente vai precisar de comunicação, então a gente vai mandar os eventos pro segment também e eles vão parar lá na braz lá. Aí depois ter que fazer mapeamento o que vai paraa braze e o que não vai paraa braze, né? O, e aí, aproveitando também a palavra já, eh, o que eu ia comentar é que talvez a gente tenha que rever algumas estruturas de eventos, tá? Eh, aí, tá? Eh, eu tive conversando com o Fabrício há um pouco tempo atrás, eh, o vereador hoje de manhã cedo, né? Eh, já tem a gente tem alguns eventos ali, assim, eu concordo 100% ali com uma visão que a gente deveria, tem poucos CV compartilhados com textos com iguais, né? Eh, só que talvez a gente tenha que rever e alguns eventos que têm caráter caráter eh já nesse momento que são compartilhados, tá? Por quê? Porque eu tenho que olhar ele de um ponto de vista de componente de plataforma e não do ponto de vista isolado, como um evento isolado, tá? por exemplo, eh, vou pegar ali talvez o de lead lead completo, né?  
   
 

### 00:12:05

   
**Aurelio Saraiva:** Tipo, qual é o contexto dentro de acreditas, né, que responsável por enviar esse esse tipo de coisa, né? Talvez seja que existe ou talvez não, né? Tô dizendo, eu tenho que olhar as aplicações dentro ali assim e mandar essa esses eventos de acordo com alguns padrões de plataforma também. Então, talvez a gente tenha que rever essas estruturas, tá? pra gente organizar, porque eh uma coisa que eu gostaria de fazer eh é a é que esses componentes assim, a gente tá construindo a jornada de auto baseado em vários grandes blocos de componente, tá? E que cada grande bloco de componente já emitir esse evento naturalmente. Então se BUXPTO fosse usar aquele componente, né, ela não precisa se preocupar em mandar evento, porque assim, já tá tudo pronto, já padronizado, já tá organizado e tudo mais. E é o que a gente quer fazer, por exemplo, com a Long Application. A Long Application, ela tem uma estrutura de um monte de informação lá dentro. Ela tem eh uma timeline gigante de step do que vai acontecendo ao longo da jornada, né? Então eu quero conectar long diretamente na camada de evento já. Ou seja, né?  
   
 

### 00:13:10

   
**Aurelio Saraiva:** Quem se conectar longe se preocupar em integrar com segment, sabe? É, basta utilizar e já vai ter emitido o evento automaticamente, padronizado, todo mundo igual, independente do produto, tá? Então, eu acho que é um ponto pra gente avançar algumas conversas depois aí, tá? E e ver como que a gente pode estruturar, tá? Eu tenho uma tarefa aí de casa aí que eu com o Fabrício de estruturar alguns exemplos de estrutura para mandar para ele, né?  
**Marina Prevot:** Boa, gente. Eu vou voltar vários passos aqui pra gente separar, porque tem muita coisa para fazer, então pra gente separar o que que é cada coisa e eu consigo responder várias dúvidas que surgiram aqui. Eh, eu vou, tem gente que já viu isso daqui que foi da conversa de segunda-feira, mas eu vou mostrar de novo só para todo mundo tá na mesma página. Deixa eu ver se foi a minha 1000 abas abertas aqui, mas a gente consegue ver aqui. Essa é a estrutura de dados em marketing para auto hoje, tá? Então, o que que acontece? A gente tem aqui uma, a gente tem aqui uma série de tabelas que a gente manda eh informações via tanto e via event track para segment e que a gente são usadas como base para nossa principal tabela aqui dentro, que é a tabela que o Mat cuida, que é a temp testes BI leads returning.  
   
 

### 00:14:39

   
**Marina Prevot:** Ah, pera aí, deixa eu carregar tudo. A gente tem problemas distints, tá? A gente tem o problema eh CRM, a gente tem o problema mídia paga e a gente tem o problema reestruturação, eventos créditos, que precisa ser reestruturado. Então são três coisas diferentes. Eu vou separar. Quando a gente fala de CRM e dos nossos reportes oficiais de marketing, hoje a gente depende 100% dessa tabela aqui e ela consome a estrutura que vai mudar. Então, a preocupação, a primeira preocupação, a coisa mais importante que a gente tem que avaliar aqui é a gente precisa atualizar essa tabela eh com essa nova estrutura. Então, acho que a primeira coisa que a gente tem que fazer é pessoal tem que eh mostrar essa nova estrutura de tabelas pro Mateus, para ele conseguir planejar o ajuste dessa tabela para acontecerem duas coisas. a gente não perder esses leads dos testes dentro dos nossos reportes e dois para que a gente não perca os ETLs reversos aqui que a gente montou para braze. A ideia é a gente tem que pensar numa solução em, se possível a gente não tenha que reconstruir esses detalhes reversos a primeiro momento, porque a ideia é, a gente não quer mais depender das detalhes reversos. A gente quer que tudo seja via evento, mas isso vai demorar para acontecer, porque isso precisa que que a BU implemente todos os eventos que a gente precisa e aí tem a user track para sair, tem uma série de coisas que a gente precisa para isso acontecer.  
   
 

### 00:16:09

   
**Marina Prevot:** Hoje CRM depende disso aqui. Então a primeira tarefa é a gente precisa Mateus e pessoal da nova arquitetura ver como que a gente resolve essa tabela. Tudo bem esse ponto?  
**Daniely Luz Santos:** É, é. Daí o problema veio para mim, a gente tem que escolher quem vai ficar com o problema, porque isso aqui é grande, tá? Eu acho que aqui a gente tem que talvez fazer algumas discussões de vamos abstrair tempeste. O que que são os dados que vocês hoje pegam lá da quais são os indicadores que vocês precisam? como que a gente poderia transformar esse evento e chegar na visão de, tá, isso aqui é complexo mesmo, gerar um evento disso. Por que que eu tô falando isso? Porque aqui do nosso lado a gente tá falando de pegar a estrutura que não é simples do core e fazer um depara dentro da funil que o Mateus consome hoje os dados da funil que é a nossa tabela que é o monolito. Então isso pra gente ali, infelizmente a gente assim, gente, a funil ela conta a história inteira da tabela. A chance da gente quebrar tentando fazer isso é muito grande. A gente dentro de data que ele tá que ele mete ontem tava escutando isso comigo, que é eu estou declarando que eu não vou ter mais a funil nessa migração.  
   
 

### 00:17:29

   
**Daniely Luz Santos:** Eu vou matar a funil porque não tem condição da gente gerar esses reapontamentos de uma forma simples. Eh, eu teria que como se eu tivesse que recriar as estruturas do core aqui para poder fazer a  
**Marina Prevot:** Bob.  
**Daniely Luz Santos:** funil. Ela tem peculiaridades, inclusive temp testes dentro da funil que não deveriam existir. Então aqui eh que eu que é uma temp testa, pode ter uma core por trás. Então o que que eu vejo aqui? Eh talvez um olhar de tá eh a leads return, quais são os dados que a gente pega aqui? dá para transformar ela em evento ou a gente vai ter que criar aqui dentro de data uma tabela  
**Marina Prevot:** Boa.  
**Daniely Luz Santos:** que represente aquilo?  
**Marina Prevot:** É,  
**Daniely Luz Santos:** Eh, gente,  
**Marina Prevot:** eu acho.  
**Daniely Luz Santos:** é preocupante, mas assim,  
**Marina Prevot:** Sim,  
**Daniely Luz Santos:** acho que tem que a gente vai ter que olhar porque para mim o tempest tá tá cinzento  
**Marina Prevot:** sim.  
**Daniely Luz Santos:** ainda. Se a gente não tiver claro quais são os dados, quais são os, se aquilo poderia ser um evento ou eh poderia ser uma eh uma visão, tipo, a gente tava ontem falando com M, a gente ter as marcações de return dentro das nossas tabelas, a gente construir isso tudo para que a tempo teste do MAT seja mais uma abstração, pegando o que ele precisa, a quebra que ele precisa.  
   
 

### 00:18:50

   
**Daniely Luz Santos:** Só que eu tô um pouco preocupada com mexer no ET reverso. Tipo, para mim, eu acho que assim, eh, a gente não mexe no ET reverso se a gente conseguir gerar todos os eventos que precisam.  
**Marina Prevot:** Sim.  
**Daniely Luz Santos:** Eh,  
**Marina Prevot:** Eh,  
**Daniely Luz Santos:** senão a gente com certeza vai mexer,  
**Marina Prevot:** a gente a gente a gente tem um projeto de  
**Daniely Luz Santos:** porque é começar do zero, sabe? Tipo em  
**Marina Prevot:** CRM, exatamente porque a gente não quer mais ter reverso.  
**Daniely Luz Santos:** dados.  
**Marina Prevot:** A gente vem conversado com as BU já faz alguns meses sobre esse projeto. A gente mapeou paraa CRM tudo que é necessaria necessário de virar evento. Já tá mapeado, já tem as docs, a gente pode compartilhar com vocês. Só que é muito trabalho. Os be já sinalizaram que é muito trabalho, é muita coisa e a gente tem uma reestruturação agora. Então, dito da maneira, a gente vai aproveitar essa reestruturação das das Bus para reenviar tudo como evento. Só que a gente tá falando de um primeiro teste agora já em abril. Não dá tempo de mandar todos os eventos em abril. Não, não, não tem tempo hábil pra gente fazer isso.  
   
 

### 00:19:49

   
**Marina Prevot:** Mas tá mapeado, tá? O que que a gente precisa para CRM? Para reporte oficial de marketing. Basicamente, que que a gente vê na tempestes? A gente pega os leads aqui da RAW para pegar dado de UTM de campanha. O Mar vai agregando informações aqui no meio do caminho para entender como esse lead evoluiu na esteira dele. Então ele vai entendendo se ele foi descartado, se ele teve PQ, se ele foi aprovado e aí ele pode dizer melhor até que ponto vai, mas acho que tem vistoria também. Mas é basicamente as fases da esteira desse lead pra gente entender como os canais performam ali na evolução da esteira da pessoa. Então sim, não é não é simples isso daqui, tá? Mas ah eu entendo que como essas tabelas vão morrer, vão surgir novas. O que a gente tem que entender, eu acho que é exatamente o ponto mais preocupante é que tabelas novas são essas? Tem como a gente puxar essa informação para cá? Porque marketing vai precisar de toda forma de uma tabela de leads que quebre pro por canal e mostre até onde a pessoa foi nesteira. Isso é uma necessidade que a gente precisa ter independente de como a gente vai fazer, sabe? E eu concordo que o caminho del evento, eu tô comprada com ideias, só que hoje não é possível a gente fazer isso tão rápido.  
   
 

### 00:21:01

   
**Marina Prevot:** A gente tem um tempo muito eh complexo para fazer isso. Pessoal, vocês querem tem ter mão levantada aí faz tempo.  
**Renan Santos:** Eu queria dar uma visão de dados do core, tá? Não, li novo da esteira nova não vai ter dados do core, não vai ser preenchido nenhuma tabela do core com dados desse lead, não, não existe, tá? Eh, o o lead, os leads novos vão ser todos plataforma. Aí acho que eles vai explicar melhor, talvez até a Dani ali, tá? onde vai ficar essa informação, porque é na low application, vai ficar tudo centralizado na low application, nada vai ser sincronizado com o core, então vocês não vão ter nas tabelas core dados desse leite para colocar se, por exemplo, se a ideia é colocar no nesse teste de return ali, eh, talvez o que você comentou agora do how mediator, que são dados de marketing, que acho que fica só em acquisition hoje, não vem pra LAAP, isso continua porque a LAP não tem dados de marketing mesmo, vai ter que manter ali. E esse processo a gente não mexe. Então tudo que vem entra por acquisition até o final ali do escopo de aquisition a gente não mexe. Deve continuar funcionando da mesma forma.  
**Marina Prevot:** Boa.  
   
 

### 00:22:07

   
**Marina Prevot:** O problema não é raw, tá? A gente começa,  
**Renan Santos:** Ah,  
**Marina Prevot:** a gente pega o lead da RAW, mas a gente enriquece com as informações que a gente precisa. Aí sim, usando outras tabelas aqui dentro.  
**Renan Santos:** isso aí. Esse enriquecimento teria que ser sem o corpo, vai ser com outras tabelas de llication,  
**Marina Prevot:** Exato. Exato.  
**Renan Santos:** desse tipo. Eh, a minha dúvida era essa, assim, se, tipo, esse caminho de ter uma tabela de leades ali é é, vamos dizer assim, é obrigatório, vocês precisam que seja nessa estrutura ou tem outras formas de fazer? Porque para pra primeira entrega eu eu até vejo assim que tipo, putz, ok, alguns eventos não precisa, a gente não precisa enviar muita comunicação pro cliente, só que pra gente ter uma visão de que le foi pago, L passou por todas as etapas, esses eventos têm que existir, né? Então acho que até mais analíticos lá, né, que dão esse reporte paraa BU, por exemplo, eles precisam ter essa informação que eles também teriam que pegarap, não vai ter cor mais. Daí eu não sei se para analític é as mesmas tabelas aqui e tudo mais, mas acho que é um problema parecido com o que teria ali, né?  
   
 

### 00:23:06

   
**Renan Santos:** A minha dúvida é mais essa assim estrutural. Vocês precisam que seja a mesma tabela.  
**Marina Prevot:** A tem que ser  
**Renan Santos:** Tem que ser essa, tem que ser junto com esteira antiga ou pode ser uma separada,  
**Marina Prevot:** boa. A BU já vai ter que mudar de toda forma, certo? Eles vão ter que mudar os Kis deles. Eles não vão deixar de acompanhar esses 5% de leads. Eles não vão ficar cegos em relação a esses leads. Então esse dado vai estar em algum lugar. A gente precisa puxar esse dado para as nossas visões, porque se a gente não puxar, a gente vai fazer reporte oficial com 5% menos de originação, né? Não só 5%, é muito mais do que isso, porque são lides ouro ainda. Então isso, esses dados vão sumir aqui dos nossos reportes, de tudo que a gente se programou aqui para fazer. Isso precisa est aqui também, porque hoje o ETL reverso consome dessa tabela. Então a gente poderia fazer uma nova tabela, mas aí a gente teria que refazer todos esses eteles reversos que foi o projeto Brazy, tá? a gente demorou meses para fazer isso daqui, então eu não acho que é uma coisa tão simples.  
   
 

### 00:24:00

   
**Marina Prevot:** E de novo, a gente não quer mais ser até reverso. Então o ideal seria, se for para uma solução a longo prazo, a gente faz todos os eventos. Só que o que a gente precisa aqui é uma coisa rápida, porque além de estudo, tá? Aí tem o outro ponto aqui que é da eventrack para plataforma de mídia. A plataforma de mídia não pode deixar de receber essa informação, porque se a tabela de mídia, as plataformas de mídia deixam de receber essa informação,  
**Aurelio Saraiva:** M.  
**Marina Prevot:** o algoritmo ele buga, ele entende que ele não tá entregando quando ele tá e aí ele muda toda a estratégia de das campanhas que estão rodando até para outras outros lugares, não só para esse 5% de lead, porque ele acha que ele perdeu performance. Então a gente não pode deixar de mandar, são principalmente três informações aqui pela event, que é o lead generated, o pré-qualification analysis performed e o credit analisis performed, que eu acho que nesse primeiro momento só impactaria esse último. Eh, e a gente precisa dessa tabela para não ter que refazer esses detalhes e para não perder esses leads. Acho que o pode me complementar aqui.  
**Aurelio Saraiva:** Eh, tá, eu tenho algum alguns pontos aqui, tá? Eh, eu sei eu sei que eu não sei exatamente onde é que chegou o 5%, né?  
   
 

### 00:25:19

   
**Aurelio Saraiva:** Talvez a Tática tenha comentado algum outro ponto 5% aí, tá? Mas assim, gente, uma coisa que eu eu posso deixar com todo mundo com tranquilidade, tá? Vamos supor, dia 6 de abril, gente, a gente não vai simplesmente ligar 5% ali, sabe, gente? a gente não vai fazer isso. Então assim, os relatórios oficiais de marketing ali, gente, não vai quebrar porque a gente passou 10 leads ali, eh, eh, 1000 leads, que seja 1000 leads no mês, cara. 1000 a gente 1000 leads não é nada dentro do da volumetria que chega ali, tá? Eh, então assim, é, acho que é só a gente ter essa visibilidade que assim que eu talvez eu tenha uma uma diferença de 1000 L ali que talvez eu não vou reportar dentro do relatório de marketing, tá? E tá tudo e eu e eu acho que comunicar todo mundo e tá tudo bem, sabe? Porque assim, não é agora se a gente quiser expandir isso aqui, aí sim eu concordo com você, tá, Marina? Eu acho que aí a gente tem que tá eh resolver esses pontos para garantir que os relatórios estão estão OK, tá?  
   
 

### 00:26:17

   
**Aurelio Saraiva:** Então, só para querer deixar esse ponto aqui tranquilo, gente, porque a gente pode acertar esse esse número aqui para não ser ofensivo nos relatórios, né? E não seja um bloqueante pra gente lançar, tá? Então, eh, a gente faz esse acordo depois aí dessa volumetria, tá? O, o outro ponto, né, eh, a, assim, o único o único item aí que que eu que eu vejo para mim que é extremamente crítico, tá? E eu concordo com você, é a gente reproduzir os eventos de conversão pros algoritmos de da meta e do Google ali, tá? Isso aí é extremamente importante, porque a gente tem que sinalizar lá e isso eh quebra o algoritmo, né? Eh, eu acho que não faz sentido a gente perder essa essas informações aí, tá? E aí eh o outro ponto que eu tinha para comentar era, não tá claro para mim, eu acho que um trabalho que tem que ser feito aqui, né? Eh, que dados realmente a gente manta via ETL, né? Tipo, o que que é, o que que é esses eventos? Porque a gente tem que ter, claro, eh, eu preciso ter visibilidade disso aí para saber se a gente consegue enviar, se tem tudo ou não tem tudo, né, para saber onde que a gente vai conseguir reproduzir.  
   
 

### 00:27:33

   
**Aurelio Saraiva:** Talvez, talvez, tá, a gente dado ao trabalho, né, eh, a gente já consegue preparar isso aí. Eu tenho 90% desses eventos já sendo enviados, né, sem precisar do do ETL, sabe? Então a gente tem que organizar e ter essa essa visibilidade. Então se puder compartilhar comigo depois aí ou se tiver um trabalho para ser feito ainda, eh vou mandar para mim aí, né? E acho que é isso, gente.  
**Matheus Andrade:** E acho que só acho que forçando ponto dos dois lados, eu acho muito, acho que nessa linha que Paul ele trouxe eh a gente sabendo isso, não vai ser uma virada tipo brusca, a gente sabe como é que se falar 5, 10% direto ali pra esteira sem saber se ela vai funcionar, sem ter uma forma de acompanhar. Então nesse ponto acho que a gente tá mais tranquilo que é isso, sabe? Vamos começar virando aos pouquinhos, virou ali 500.000 leads. Isso de fato é uma coisa que vai representar ali 05 1% ali do total ali do nosso resultado. Então não é uma coisa que vai ferir acho que nem relatórios e nem otimização de campanha. Se emin tiver 500, você pesar menos para falar ali no mês também acho que não vai ser muita coisa ali.  
   
 

### 00:28:39

   
**Matheus Andrade:** A medida que a gente for escalando, eu entendo que de alguma forma a gente vai ter que ter os eventos ali, então a criação do lead,  
**Aurelio Saraiva:** Mhm.  
**Matheus Andrade:** a evolução dele na esteira para acompanhar essa jornada nova tá funcionando ou não. E aí isso acho que é só tipo a enquanto a gente vai ter um trabalho mais estruturado de modelagem ali do lado da Dani para poder trazer todos os dados, tudo da forma mais correta pra gente poder consumir depois, de alguma forma a gente vai estar acompanhando isso, vai est sendo colocado em algum lugar. Então a gente pode num primeiro momento fazer uma só, uma quer mais simples para trazer esses dados mais ou menos no formato que a gente precisa lead return, faz uma união ali e a gente consegue trazer os leads também com os principais eventos que a gente precisar ali. Então acho que eh num primeiro momento de virada, eu acho que essa não seria uma preocupação assim tão tão grande na no receio de quebrar aqui as nossas visões. Acho que é mais isso. Como a gente tiver acompanhando ali a esteira nova, a gente vê só como que a gente traz os dados mínimos aqui para poder ficar junto à análise de return, mesmo que não seja 100% completos, só o básico ali pra gente poder continuar operando em cima desses leads ali depois.  
   
 

### 00:29:34

   
**Matheus Andrade:** Então eu acho que é mais fácil a gente sentar e entender tipo comentou a esses dados vão não estar mais na cor, vão estar sendo armazenados em algum lugar, qual lugar é esse e como que a gente depois só puxa e casa aqui as duas coisas. Só a gente fazer esse trabalho também de entendimento de onde vão estar as informações.  
**Aurelio Saraiva:** Tá.  
**Daniely Luz Santos:** Eh, primeiro  
**Aurelio Saraiva:** Só, ô, ô, Dan, só vou rapidinho só com lembrar a um negócio que eu acho que você tinha perguntado também aqui que sobre o como é que ia ser feito o teste AB, tá? O teste AB não vai ser feito na camada de marketing, tá? Não assim, não tem bifurcação lá na na estratégia de marketing. Marketing eh vai continuar fazendo a estratégia dela, dele para cair na esteira normal, como acontece hoje, tá? A bifocação não é no momento do zero que o cliente entra na nossa página, é num determinado momento na esteira que a gente vai transformar ele de A para B, tá? Então, só para para explicar que a gente não tem percentual de de mídias pagas trabalhando em soluções diferentes, aí tá, sempre vai cair na mesma página,  
**Marina Prevot:** da aprovação. Eu,  
   
 

### 00:30:33

   
**Aurelio Saraiva:** tá?  
**Marina Prevot:** minha preocupação só da aprovação de crédito, tá?  
**Daniely Luz Santos:** Eh, aí eu poder voltar naquele desenho que eu acho que ele tava ajudando até mesmo uma visão primeiro. Eh, a gente, como eu falei lá no início, eh a gente vai liberar a application, eh, se tudo der certo na trust, no prazo certinho já bonitinho, porque tem uma bendita de uma coluna, né? Low applicationo, aquela coluna deita me quebrou, viu? Tenho gigante.  
**Aurelio Saraiva:** É onde? É onde é o  
**Daniely Luz Santos:** A gente vai liberar pro,  
**Aurelio Saraiva:** mongo?  
**Daniely Luz Santos:** mas a gente vai liberar bonitinho, eh, na trânsit se tudo der certo até o o prazo. Acho que a gente tem que olhar aqui dentro do nosso ambiente, mas a gente quer, a gente já abriu, acho que a gente até abriu um ticket para fazer as inestões da da LOA para garantir isso. E aí, Mateus, no momento zero, a gente vai liberar para você essa tabela que você consegue ver certinho, tudo que foi pago vai est disponível. Então isso não é um problema para analítics. E aí o que que eu pensei aqui?  
   
 

### 00:31:45

   
**Daniely Luz Santos:** Eh, a gente menos sobre de onde vem os ETLs reversos, ô Mari, e mais sobre quais os eventos são necessários, porque é um pouco diferente de a, e aqui a gente tá olhando para buildo, quais os eventos essenciais, lembra que a gente fez esse trabalho lá na po da Brazy? os eventos essenciais, os eventos eh que podem esperar no segundo momento para toque eh momento um isso impacta o algoritmo, porque eu acho realmente que a gente precisa trabalhar do que eu,  
**Aurelio Saraiva:** Oh.  
**Daniely Luz Santos:** assim, não existe não ter trabalho. Então, e eu tava olhando aqui, tipo, algumas coisas aqui, eu acredito que pelo documento que vocês mandaram, muitas coisas aqui daria para mandar pela Luan Application, naquele cenário que são eventos que são gerados ali, tipo, se o lead chegam em tal posição, leva, manda um evento. Eh, então ali na etapa da esteira, eh, eu acho que aqui vale a gente considerar primeiro a vocês trazerem pra gente essa zona cinzenta do que são os eventos prioritários que vocês precisam pro momento zero de poc, que é impacto algoritmo. Para mim, o zero é o impacto do algoritmo. Momento dois éonde realmente vai ter, acho que a gente poderia, momento um, né?  
   
 

### 00:33:12

   
**Daniely Luz Santos:** Não sei se faz sentido para todo mundo aqui. A gente pode ter um momento zero, é ligou para 10 pessoas ou 1000 pessoas, vamos dizer assim, qual onde que impacta o algoritmo? Momento dois, eh, olhando o momento um, eh, vamos começar a expandir a POC, a, a o MVP. Na expansão do MVP, o que que tem que ter? Se a gente tiver isso muito claro, a gente vai entender que daí eu consigo falar, tá? a gente precisa mostrar uma origem e tipo a lo application vai ser essa a origem e a gente vai realmente continuar com a tempest ou não vai ser um a gente vai criar um evento lá em em no no ambiente vai mandar esse evento para dentro do para para dentro da segment depois. Então assim, acho que menos não é sobre a gente não refazer, eu eu que refaço os etérios reversos aqui, né? no caso, é o meu time que vai refazer o ET Reverse e é o meu time que faz refaz os produtos de dados. Eh, é mais sobre a gente olhar com o que é prioritário e avançando junto com eles. A nossa prioridade vai ser avançar junto com eles aqui na em alto.  
   
 

### 00:34:22

   
**Daniely Luz Santos:** Se a gente conseguir saber o que que é crítico, a gente pode ir tentando já fazer do jeito ideal, menos sobre manter as coisas só agora, sabe? Tipo, a gente tem um mês e pouco para pegando os eventos e definindo o que que dá para fazer. E a gente achando os meios do caminho. Eu não acho que aqui já é o momento da a gente precisa só reajustar, porque não não existe só reajustar entre eu e o Mateus, porque a funil impede muita coisa ali no meu só reajustar para entregar pro Mateus. É, vai ser bem complexo mesmo. E aí se o Mateus for fazer, vai ficar toda a complexidade na mão do Mateus numa de refazer tudo que a funil faz para ele mais do que ele precisa fazer. Então a gente precisa, tipo, acho que se vocês conseguissem a gente usar o imperson para vocês trazerem quais são os eventos críticos, acho que a gente consegue sair do outro lado do Benza, esses são os críticos. da mesma forma que a gente fez no na Braz, eu acho que funcionou super bem assim, agora depois a gente precisa desses, depois desses e aí pode ser que, pô, o time do Aurélio consegue gerar todos esses ou outros que são ali em acquisition, a gente consegue priorizarão ali junto com o time da Cléo em Acquisition.  
   
 

### 00:35:35

   
**Daniely Luz Santos:** Então acho que dá pra gente conversar e tentar fazer primeiro antes de tentar fazer um puxadinho, sabe? E Analytics vai ter os dados, tá gente? A gente não vai deixar os 5%, eles não vão reportar se nem os 1000 lá vai tá errado.  
**Renan Santos:** Boa. Eh, eu queria falar desse recorde também, tá? Primeira entrega, 6 de abril, eh, MVP para poucos leades, talvez nem chegue a 1000, talvez chegue, depende de quanto tempo a gente vai deixar ligado ali. Eh, em relação aos eventos, tá? Eu entendi que vocês têm que olhar se tem outros eventos, que esses seriam os essenciais. Eh, minha dúvida, tá? Então, acquisition não muda, PQ não muda, PQ ainda esteira antiga, olhando para evento de marketing ali, tá? Lindad completo, aquisition, vai continuar sendo o mesmo evento, não vai mudar. L PQ continua o mesmo evento, não vai mudar. e envia da mesma forma. Back enviando, front enviando. A gente não vai mexer nisso. Lead a C. Esse vai mudar. Esse evento vai ser novo porque vai ser uma C nova já na esteira nova.  
   
 

### 00:36:42

   
**Renan Santos:** O evento em si. Aí olé tá podendo corrigir, tá? Poderia ser o mesmo. Se for um problema trocar, por exemplo, a gente pode usar o mesmo nome de evento que vai chegar no seg com o mesmo nome. Eh, eu coloquei um outros ali porque eu não sei se tem outros, tá? Mas eu lembro que era três que a gente tinha para sinalizar ali para pra marketing normalmente, né? Chegava só até a C. Eh, os outros ali que a gente tem, tá? Descarte vai existir. Aliás, eu tenho até dúvida, tá, se vai existir descarte e lead revivido na primeira entrega, porque não tem atuação humana. O lead não se descarta de forma automática. Hoje é só é só com atuação humana para descartar e para reviver ele tem que ser descartado. Então, na prática esses dois eventos praticamente não existiriam, tá? Pode ser que a gente pode ser que tenha, tá? E mude, enfim, mas minha visão agora aqui é que não teria. Eh, aprovação de crédito tem que ter, a gente vai fazer de qualquer forma, né? Eh, e aí é tudo lá, tá? aprovação de crédito é lá porque contrato assinado é lá porque contrato finalizado.  
   
 

### 00:37:33

   
**Renan Santos:** A gente até tinha conversado, né? Por isso que tá linha aliar com o time de collection, porque esse finalizado que vocês querem é lá no quando terminou de pagar, né? Alguma coisa assim,  
**Marina Prevot:** deixou de ser cliente.  
**Renan Santos:** deixou de ser cliente. Isso sai do escopo de low application. Então a LAP não tem isso porque a LAAP é a solicitação de empréstimo. A page low é um outro time lá de collections que vai ver essa questão do contrato posta. E se eu não esqueci de copiar nenhum, ah, tem atualização do score do lead ali. Isso também eu acho que nem lap tem, né, Aurélio? Atualização de score roda em motor. Nem sei se tem evento hoje para isso.  
**Aurelio Saraiva:** Não, não tem não tem essa informação de score,  
**Renan Santos:** Como é que funciona?  
**Aurelio Saraiva:** por exemplo, não, não chega hoje na L application, né?  
**Renan Santos:** Boa. E aí?  
**Aurelio Saraiva:** Assim, pode ter pode ter,  
**Renan Santos:** Eu não tenho certeza.  
**Aurelio Saraiva:** tá? A gente precisa avaliar aí se for um item importante, a gente tem que ver ou se é um evento disparado de algum outro contexto.  
   
 

### 00:38:21

   
**Renan Santos:** Boa. Acho que dá para tentar entender. Eu coloquei aliar com Eu não foi colocado alinar com Price porque eu falei na época lá, né? Tipo, é o time de price, o time de crédito ali junto com motores que faz essa definição de mudança de score, tá? E aí varia bastante porque tem, se for o score, score mesmo lá que a gente chama que não, aliás, tem outro nome que eles chamam lá que não score, que é uma letra lá, eu esqueci agora.  
**Marina Prevot:** OP e o CP que a gente usa aqui basicamente.  
**Renan Santos:** É, mas tipo,  
**Marina Prevot:** E agora tem o Aso,  
**Renan Santos:** o AP é o ASA,  
**Marina Prevot:** tem um novo, né?  
**Renan Santos:** o AP e CP eles eles são calculados em outro local, acho que uma coisa de não sei se é Trust lá, não lembro agora, mas não é necessariamente motores. Motores hoje pelo menos ter atual, ele só consome eh ASA, mesma coisa, é calculado, eh, creditas, mas é calculado motor isótico, pede para ser feito o cálculo em algum local e recebe. Então, não é calculado no no fluxo de auto. E tem o rating, que é o outro que eu esqueci, tá? rating também caso, imagino que não faz diferença aqui para eventos para vocês agora, mas só para contexto também é algo calculado lá do lado de crédito, não chega a passar pela Lap, não tem relação com a LAP.  
   
 

### 00:39:21

   
**Renan Santos:** Pode ser que a LAP tenha salvo lá, sei lá, um score. Hoje não acontece, tá? Mas é como Muralho falou, se precisar, se a gente entender que é necessário, OK? E aí eu entendi que a gente cobre os eventos CRM paraa primeira entrega. Eh, desde que eu envie isso como evento, esse evento vai chegar. E aí eu tô considerando event mesmo, tá? Saindo da discussão lá de se a gente vai migrar, tudo, putz. Mandamos event track agora temporário até ter uma estrutura melhor. Poderia mandar esses eventos via event track. Entendi que eles vão chegar na segment, eles podem chegar na braze e isso em teoria substituiria o processo de tel reverso que você tem que fazer dependendo de tabela. Eh, a dúvida aqui fica em relação à tabela ainda,  
**Aurelio Saraiva:** M.  
**Renan Santos:** acho se tem mais dados além dos eventos que vocês precisam por algum motivo, para alguma outra comunicação que que não tá aqui listada e tal, que talvez o evento não carregue, né? Sei lá, preciso saber o CPF do lead. Esse CPF nunca é listado em nenhum evento, é só um  
**Marina Prevot:** Nesse,  
**Renan Santos:** ID.  
**Marina Prevot:** nesse documento também tem traços, tá?  
   
 

### 00:40:16

   
**Marina Prevot:** Também tem trades de usuário que a gente precisa mandar.  
**Aurelio Saraiva:** M.  
**Marina Prevot:** Identifies, né? que aí você não manda o evento da ação, mas você altera ali os traços no perfil da pessoa, dependendo do da etapa ali da esterca.  
**Renan Santos:** Boa. Perfeito. Aí a curto prazo a gente pode buscar esses traços para enviar. Talvez não seja o ideal. Aí Aurélio pode falar de arquitetura, tá? Da gente ficar buscando informação, carregando na Lap ali ou a Láp já pode ter essa informação que fica fácil, a gente entende melhor forma. Mas para uma primeira entrega talvez não seja tão problemático. Acho que a gente não vai entregar esse MVP com a arquitetura toda perfeita e tal. Dá para se dá dá para conviver na primeira ali com algumas coisas ainda não 100% do jeito que a gente acha que seria o ideal, né? Acho que é mais para tranquilizar assim, tá? Para abril a gente não quer que vocês tenham toda uma estrutura pronta de marketing e tudo mais. O ideal talvez não perder, como a Dani falou, putz, seja 1%, seja 5%, se a gente conseguir mapear, legal. Eh, e aí muda a tabela só, tipo, não tem mais nada no core, mas essa informação existe, tá?  
   
 

### 00:41:10

   
**Renan Santos:** Em alguma tabela é mais interesse essa tabela já tem réplica, já tá pode ser acessível e tudo mais, que é a LAP. Eh, informação que a LAP não tem, person. Person tem uma tabela, imagina que vocês tenham como pegar também de lá. Asset, que é a terceira que a gente tem e document, não sei da se vocês usam, mas também tem lá. Ficaria tudo plataformizado, sabe? Acho fechando escopo de uma primeira entrega com esses itens que eu passei aqui, acho que a gente consegue eh tranquilamente ali para pra entrega de abril eh emitir esses eventos, tanto os que estão listados com marketing como os de CRM ali. Aí vocês vem lá se tem outros que são importantes também, mesmo para um cenário com poucos leads. Eh, e a gente usar o eventos modos que tem hoje, tá? para não precisar se preocupar também com toda uma padronização eh para para esse prazo. Eh, usamos a libr track, como tem hoje, dá para usar também, depois é simples tirar ali também se a gente quiser se conectar com o segment direto ou se for um caminho que não vou nem ter a libro segment, vou bater no end point interno da Creditas e Acreditas, esse sistema interno vai fazer ir pro segment, a gente decide depois.  
   
 

### 00:42:14

   
**Renan Santos:** Eh, e no backend, mesma coisa. a gente tem o Vitrack API, o atualmente a gente enviar eventos para lá não é um absurdo assim, tipo, a gente consegue poucos eventos ali, a gente consegue mapear também, tá? Então eu estaria confortável em não ter tudo perfeito ali paraa primeira entrega, mas a gente ter pelo menos os dados mais básicos ali que a gente precisa ter para seja para analíticos, para CRM, marketing, enfim, para tudo aí. Não sei se para vocês OK. Aí, aí entrando no que a Marina falou, tá separando os assuntos que eu tô falando primeira entrega, a gente tem um outro assunto que é reestruturação mesmo, que daí acho que é mais amplo,  
**Vinicius Gomes Felipe:** Bom,  
**Renan Santos:** tá?  
**Vinicius Gomes Felipe:** Ana, acho que eu fico mais tranquilo com essa sua fala, até porque pensando no volume de leads que vai ser baixo, a gente recebendo pelo menos esses principais eh indicativos ali dele, se ele parou na PQ, se ele foi aprovado, a gente não necessariamente precisa fazer um p\*\*\* segmentação de perfil desse cara. É aprovado o PQ e a gente sabe aqui que a gente pode mandar certas comunicações para eles, então acho que sem problema nenhum. Então eu acho que eu fico mais tranquilo com isso também em relação a a esse ponto.  
   
 

### 00:43:20

   
**Vinicius Gomes Felipe:** Mas minha dúvida é aqui a gente tá falando muito de evento, né? Evento chega na segment, evento chega na braze, mas esse fluxo todo ele impacta alguma coisa na injeção de dados no MDM?  
**Renan Santos:** M.  
**Vinicius Gomes Felipe:** Por que que eu falo isso? Porque basicamente evento chega na Braze, só que se não existir o dado de contato no MDM, esse estado de contato não vai chegar na braz, a gente nunca vai conseguir comunicar esse cara, mesmo que o evento chegue. Aí é mais uma levantada de mão para dúvida mesmo, tá?  
**Daniely Luz Santos:** a a beleza dessa nova arquitetura e vai ser a beleza do futuro nosso. O futuro é para ser assim, ó. Se tá na personacta MDM,  
**Vinicius Gomes Felipe:** Ah,  
**Daniely Luz Santos:** se chama personacta MDM. Isso que tem que ser todas as nossas arquiteturas do futuro, que é tipo, a gente já lê hoje da da Person, mas aquision vai começar a salvar na person também. Eu vou aproveitar só fazer essa pergunta porque daí no futuro eu posso matar a a mediator lá  
**Aurelio Saraiva:** Ela  
**Daniely Luz Santos:** no meu cenário. A Mediator ainda vai salvar eh dados nesse cenário de pessoas.  
**Vinicius Gomes Felipe:** E tem que ser  
   
 

### 00:44:25

   
**Daniely Luz Santos:** Aurélio  
**Aurelio Saraiva:** vai salvar aí diz referências de marketing e referência dos adi dos componentes,  
**Daniely Luz Santos:** perfeito.  
**Aurelio Saraiva:** mas ela vai continuar existindo ainda, tá?  
**Daniely Luz Santos:** É assim, não, mas ela mas ela não vai ter os dados de pessoas,  
**Vinicius Gomes Felipe:** real  
**Daniely Luz Santos:** né? Que daí a gente pode,  
**Aurelio Saraiva:** Isso,  
**Daniely Luz Santos:** daqui a pouco a gente vai abstrair complexidade dentro do MDM e direcionando mais paraa person.  
**Aurelio Saraiva:** isso, isso.  
**Daniely Luz Santos:** Beleza.  
**Aurelio Saraiva:** O um ponto aí sobre só o MDM alimentando a Braz com comunicações, tá? Eh, assim, uma coisa é a comunicação CRM, tá? Ou ser relacional, tá? Beleza? MDM pode ser alimentado tranquilamente ali, tá? Agora, a comunicação transacional. Ela a gente precisa eh comunicar braz sem passar pela CDP, sem passar pela MTM. A gente não pode ter essa dependência.  
**Vinicius Gomes Felipe:** time, né?  
**Aurelio Saraiva:** Sim, tem que ser real time. Por quê? Porque o cliente acabou de mudar o e-mail dele.  
   
 

### 00:45:17

   
**Aurelio Saraiva:** Eu já manto o evento, eu já tenho uma campanha entregada parabéns. Se o crédito foi aprovado, eu já tenho que mandar isso para caixa da entrada do cliente.  
**Marina Prevot:** Só,  
**Aurelio Saraiva:** Então só ajuste nesse ponto aí,  
**Marina Prevot:** só tem,  
**Aurelio Saraiva:** tá? Eu tenho alinhado esse ponto com comunicação,  
**Marina Prevot:** só tem um só tem um ponto hoje.  
**Aurelio Saraiva:** tá? Já  
**Marina Prevot:** A informação ela só entra na braze hoje se ela tiver um user ID do IMDM. A gente vai conseguir persistir esse user ID mesmo em transcional.  
**Daniely Luz Santos:** Não é o user ID do MDM, né? Da segment, não é?  
**Marina Prevot:** Eu acho que é o  
**Daniely Luz Santos:** Porque o user ID é da segment hoje.  
**Fabricio D'Morison Da Silva Marinho:** É da  
**Daniely Luz Santos:** O MDM a gente fez essa é a beleza. Tem hora que a gente tem que gloriar,  
**Fabricio D'Morison Da Silva Marinho:** segment.  
**Daniely Luz Santos:** né, gente? Porque assim,  
**Marina Prevot:** das  
**Daniely Luz Santos:** ó, no passado é o MDM que todo ID só era gerado pelo MDM. A gente desacoplou isso é a segment que gera.  
   
 

### 00:46:01

   
**Daniely Luz Santos:** Então é real time também é gerado o user ID na verdade. Então, não  
**Fabricio D'Morison Da Silva Marinho:** É,  
**Marina Prevot:** ainda usa BFF ali, aquela consulta,  
**Aurelio Saraiva:** Eh,  
**Fabricio D'Morison Da Silva Marinho:** usa.  
**Marina Prevot:** tá?  
**Fabricio D'Morison Da Silva Marinho:** E agora a IPI que gera os adis,  
**Marina Prevot:** M.  
**Fabricio D'Morison Da Silva Marinho:** ela tá com suporte para person. Você pode fazer o lookup do por person, tá?  
**Aurelio Saraiva:** e aí o ponto ali, por exemplo, nesse primeiro momento, tá, eh, a comunicação eh atualização dos dados de contato da pessoa, tá, ainda vai passar pela por pelo time de comunicação, tá? eh, e não pegar diretamente de de persona, tá? Então, toda vez que eu rolar uma atualização em person, a gente vai comunicar o time de comunicação. O time de comunicação é que vai se comunicar com a braze ou a segmit ou que for necessário para autorizar o contato. Aí, se lá, se eles estão pegando o ID da segmit aí, o ID do MDM, né? Ele tá dentro do processo deles, tá?  
   
 

### 00:46:51

   
**Aurelio Saraiva:** Mas ali eles garantem que chega em real time só com as informações que eu mando de CPF do cliente, né, ou da Personal ID.  
**Marina Prevot:** Boa. Eh, bom, então, só para resumir aqui os pontos que a gente conversou, então, eh, a gente vai ter para eh prioridade a gente manter os eventos aqui que chegam nas plataformas de mídia, que são poucos, não são muitos, eh, para não perda de algoritmo mesmo neste primeiro teste, certo?  
**Renan Santos:** Só uma dúvida, são poucos, não muitos. É só esses três que eu mandei ali, né? Ou tem mais? Eh, completo, PQ,  
**Marina Prevot:** Ele generator que você falou que não altera é o pré qualification analysis perform que você falou que não  
**Renan Santos:** C.  
**Marina Prevot:** altera. Então teria que continuar mandando um credit analised com o resultado da aprovação da pessoa, né?  
**Renan Santos:** Origination  
**Marina Prevot:** Tem um result ali dentro se ela foi aprovada, rejeitada, acho que tem um ray zone também, enfim, mas tem que mandar esse resultado. Eh, e a gente tem mais dois eventos que a gente usa para cálculo de valor, que é o closing probability. E o ai, o que que é o AP? É o origination probability.  
   
 

### 00:48:01

   
**Renan Santos:** probability.  
**Marina Prevot:** Esses eventos também são usados hoje para gerar um valor ali pro algoritmo. Então são seriam esses cinco a  
**Renan Santos:** O Aurélio pode confirmar, mas não sei se ele sabe também,  
**Marina Prevot:** M.  
**Renan Santos:** mas acho que não é a gente que emite aqui também, tá? Isso origination probability lá onde quem gera ele emite o evento, se eu não me engano, tá?  
**Aurelio Saraiva:** É,  
**Renan Santos:** Aí não  
**Aurelio Saraiva:** eu tenho quase certeza que não vai ter o closer probability aí tá nessa nova estea porque ela é tá integrada  
**Renan Santos:** mudaria.  
**Aurelio Saraiva:** com core. Se eu tenho quase certeza,  
**Marina Prevot:** Так.  
**Aurelio Saraiva:** tá? Eu tenho que dar uma double check aí, mas eu quase certeza que ela tem uma dependência com core e aí eh o time que fez o closer paraabit vai ter que se comunicar de outra forma aí para receber esses eventos. Não sei, ter que dar uma uma checada,  
**Marina Prevot:** Tá. Ah, mas não tem problema.  
**Aurelio Saraiva:** tá?  
**Marina Prevot:** Hoje a gente, eu posso arrumar aqui. Acho que hoje já tá alto, já tá pelo OP, não tá pelo CP, então não tem problema.  
   
 

### 00:48:51

   
**Aurelio Saraiva:** Tá bom.  
**Marina Prevot:** Não  
**Aurelio Saraiva:** Uma coisa que eu eh posso ficar como tarefa aqui, tá, Renan, é a gente mandar um evento,  
**Marina Prevot:** Угуm.  
**Aurelio Saraiva:** um evento novo, tá? Eh, ou de atualização falando que aquele lead entrou na esteira, na esteira nova, tá? Porque senão vocês não vão ter uma forma aí de craquear, por exemplo, que o reporte ali oficial de marketing de vocês, tá? Ele vai trazer 100% dos leads que entraram na esteira, tá? Independente da esteira nova, esteira. O ponto é, ele vai ficar incompleto em alguns pontos porque não vai conseguir pegar dados do corpo. Mas aí eu acho que é importante vou ter ser ter essa sinalização do lado de vocês, né, que o lead passou na esteira antiga, né, para pelo menos vocês criarem alguma forma ali. Olha, eh, o o resultado é esse, né, mas a gente teve aqui 500 leades, né, que foram foi presteira nova, que talvez tá em outro relatório, só para vocês acompanhar aqui, tá? para vocês não ficarem perdidos ali, né? No que  
   
 

### 00:49:46

   
**Marina Prevot:** Boa. tiver, por exemplo, um evento que diz que a pessoa entrou na esteira nova,  
**Aurelio Saraiva:** acontece,  
**Marina Prevot:** ou se você mandar um parâmetro dentro desses eventos, que não são todos, né, mas a pessoa já tá na esfera nova quando ela é aprovada ou ela ela entra emanova depois que ela é aprovada?  
**Aurelio Saraiva:** ela entra na esteira nova antes mesmo de aprovar um  
**Renan Santos:** É depois da  
**Marina Prevot:** Então,  
**Aurelio Saraiva:** crédito.  
**Marina Prevot:** se se mandar na dentro do evento de de AC e de PQ a pessoa tá na estera  
**Renan Santos:** PQ  
**Marina Prevot:** nova  
**Renan Santos:** a pequena não sabe ainda,  
**Aurelio Saraiva:** Eh, eu eu prefiro mandar um evento um evento novo,  
**Marina Prevot:** também.  
**Renan Santos:** né?  
**Aurelio Saraiva:** tá? Eh, porque como é um parâmetro que ele deveria ser temporário, tá? Eh,  
**Marina Prevot:** Tá  
**Aurelio Saraiva:** eu acho que não é legal a gente talvez só poluir com valores que deveriam morrer no futuro,  
**Marina Prevot:** bom,  
**Aurelio Saraiva:** né? Aí eu mando o evento e a gente mata o evento depois no  
**Renan Santos:** A gente já tem,  
**Marina Prevot:** tá bom.  
**Renan Santos:** Aurélio,  
   
 

### 00:50:27

   
**Aurelio Saraiva:** futuro.  
**Renan Santos:** a gente já tem uma piada pro time de arquitetura, tá? Na segmentação, a própria segmentação em evento, mas daí se quiser entrar no detalhe ali  
**Aurelio Saraiva:** Ah, tá beleza, então. Não, beleza,  
**Marina Prevot:** Bom, eh,  
**Renan Santos:** também.  
**Aurelio Saraiva:** fechou.  
**Marina Prevot:** a minha outra preocupação só em termos de CRM, é que você comentou que não vai ter descarte.  
**Aurelio Saraiva:** He.  
**Marina Prevot:** Hoje CRM só comunica se a pessoa for descartada. A gente teria que repensar alguma coisa ali, Vini, se você quisesse falar com essa pessoa do auto serviço, porque ela também pode abandonar o a jornada no meio e seria interessante que CRM falasse para essa pessoa voltar, né? mesmo que seja um auto serviço. Então hoje a gente fala, se tem descarte, a gente pode comunicar. Então eu não sei como que a gente faria nesse caso.  
**Aurelio Saraiva:** É,  
**Vinicius Gomes Felipe:** É,  
**Aurelio Saraiva:** então acho que esse esse que é um ponto rapidinho assim,  
**Vinicius Gomes Felipe:** pensando em  
**Aurelio Saraiva:** esse que é um ponto eh é que eu acho que assim a gente sinalizar os leads para vocês que entrar na esteeira nova é que é  
   
 

### 00:51:12

   
**Vinicius Gomes Felipe:** Não,  
**Aurelio Saraiva:** importante para vocês talvez filtrarem na anestéria de vocês,  
**Vinicius Gomes Felipe:** isso  
**Aurelio Saraiva:** tá? Porque talvez não faça sentido nesse primeiro momento mandar as comunicações de relacionamento para esses clientes que entraram nessa esteira, porque eles são testes. Talvez eu não tenha recurso suficiente para mandar um e-mail, ele clicar no botão e ele continuar da onde parou, por exemplo, né? Então, só para vocês ter esse mapeamento aí, né? Talvez não faça sentido nesse eh pelo menos nesse inicial aí, né? Mandar essas relacionamentos,  
**Marina Prevot:** Tá,  
**Aurelio Saraiva:** né?  
**Marina Prevot:** só a aponta em termos analíticos pro teste, tá? Que talvez tenha uma conversão menor por conta disso, tá? Porque se você for comparar com o controle, a pessoa no controle recebe uma comunicação, isso dá uma diferença aí na hora de analisar o teste.  
**Aurelio Saraiva:** Não.  
**Renan Santos:** Ah,  
**Marina Prevot:** simplesmente  
**Renan Santos:** esse esse é um bom ponto até que eu queria citar que eu esqueci antes ali,  
**Aurelio Saraiva:** Ле.  
**Renan Santos:** tá? Apesar da gente tá chamando de teste AB, não é um teste AB, tá?  
   
 

### 00:52:07

   
**Renan Santos:** A gente não tá testando a testeira atual como controle e a testeira nova como B. Eh,  
**Marina Prevot:** Ah,  
**Renan Santos:** até porque seria um teste muito grande, cara. É uma mudança completa de esteira. Você nunca saberia o que que foi melhor em uma, o que que foi melhor em outra para poder decidir se ela tá performando.  
**Marina Prevot:** boa.  
**Renan Santos:** A gente chama até Xavar claro para negócio, principalmente que é uma bifurcação, que é o comum que a gente usa nomenclatura, né? Eu vou botar um percentual para uma, um percentual para outra. Eh, o que que dá para testar é se eu pegar um perfil muito parecido com que eu tô direcionando paraa nova esteira que caiu na esteira atual e pode acontecer, tá? A gente não vai pegar todo o perfil ouro eh e jogar paraa nova porque a gente não tem como fazer isso com tanta antecedência, tá? Eh, mas pode ser que caia nos dois, então eles podem testar,  
**Marina Prevot:** He.  
**Renan Santos:** por exemplo, ah, qual foi a performance, quanto tempo levou, se teve dúvidas, se teve fluxo, enfim, eles podem comparar, mas não é um teste AB, tá? a gente não tá e essa preocupação também de perder leads, a BU tá comprada com a ideia de que a gente pode perder leads nesse primeiro momento, tá?  
   
 

### 00:53:03

   
**Renan Santos:** testes, tanto que a  
**Marina Prevot:** Ah, sim. Tem que alinhar com marketing também, porque marketing também responde por essa perda. Então é só a Ana, o o Felipe e o Vini Goromar estarem cientes de acordo que tudo  
**Renan Santos:** Pô, acho que agora tem uma reunião que a gente faz ali que é mais com a BU,  
**Marina Prevot:** certo.  
**Renan Santos:** a área de negócio que a gente incluiu alguém de marketing, não sei exatamente quem foi, tá? Se foi a Ana ou outra pessoa ali para ficar ciente também dessas opções,  
**Marina Prevot:** Tá  
**Renan Santos:** tá? Mas isso foi a BU que trouxe pra gente assim,  
**Marina Prevot:** sim.  
**Aurelio Saraiva:** Eu  
**Renan Santos:** tipo, que o objetivo é ter uma arquitetura melhor do que a gente tem hoje para sair do legado. Enfim, eh se a gente perder lead no começo para testar essa arquitetura, não tem problema. Eh, volume vai ser baixo, a gente controla o volume para passar poucos leads. Eh, o objetivo da primeira entrega é justamente testar arquitetura. Então, a gente não quer entregar mais rápido, a gente não quer converter o lead melhor, não quer uma experiência melhor,  
**Marina Prevot:** Ah, sim.  
**Renan Santos:** a gente só quer só ver se essa arquitetura nova vai funcionar.  
   
 

### 00:53:54

   
**Marina Prevot:** questão da arquitetura.  
**Aurelio Saraiva:** quero. Quero pagar o,  
**Renan Santos:** Ela funcionando.  
**Marina Prevot:** Eh,  
**Aurelio Saraiva:** eu quero pagar um cliente  
**Renan Santos:** É,  
**Marina Prevot:** sim.  
**Renan Santos:** fechou um contrato por ela.  
**Marina Prevot:** Não, justo, just.  
**Aurelio Saraiva:** só.  
**Marina Prevot:** Só porque tá acabando o nosso tempo, só para deixar os próximos passos aqui alinhados, eu acho que a gente precisava de uma reunião técnica, então só para falar de evento e como a gente vai fazer e o que que a gente vai definir de eventos ali. E uma para falar de report mesmo, para entender onde esses dados vão estar, como que a gente reporta essas pessoas, se a gente alinha que não vai reportar essas pessoas, enfim, que eu acho que são os pontos que ficaram ali.  
**Daniely Luz Santos:** Ó, a de a de report já pode economizar. Eu mando pro Mat assim que cair a ingestão, porque vai ser a tabela de low application. Acho que não sei se m você já conhece ela, porque ela tá em benefícios, eh, no contexto de benefícios ali,  
**Matheus Andrade:** Tem bastante tempo que eu não uso ela, mas tem um pouco de contexto.  
**Daniely Luz Santos:** mas a gente consegue te apoiar também porque a gente fez um ba de um estudo ali nela,  
   
 

### 00:54:42

   
**Marina Prevot:** Tá,  
**Daniely Luz Santos:** então acho que report a gente passa para você assim que estiver liberado.  
**Marina Prevot:** tá bom.  
**Daniely Luz Santos:** Acho que nem porque vai ser só isso que a gente vai conseguir fazer, né? Então,  
**Marina Prevot:** E e o único ponto, só que não ficou claro para mim, a gente vai transformar já então os detalhes em eventos.  
**Aurelio Saraiva:** Vocês  
**Marina Prevot:** É isso ou não?  
**Daniely Luz Santos:** precisa, acho que precisa de ter todos eles que são da jornada de alto com a priorização e  
**Marina Prevot:** se reunir aqui.  
**Daniely Luz Santos:** aí o pessoal daqui, né, o Renan Curelho consegue analisar o que é da do contexto deles que dá para transformar e o que não for do contexto deles não vai ser provavelmente impactado. a gente pode validar, tipo acidition, por exemplo, e aí a gente vai validando e aí pode ver até mesmo da gente tentar ver se faz essa rodada de de irá, mas acho que se tiver a lista com todos os eventos que precisam, acho que daí já ajuda bastante. Gzie?  
**Vinicius Gomes Felipe:** Então, Dani, seguindo esse fluxo, eu já vou puxar aqui um mapeamento de tudo que a gente consome hoje da Lid do Etern via tel reverso e vou priorizar igual a gente tinha feito lá na migração da Braz do tipo essencial, importante, menos importante ali.  
   
 

### 00:55:51

   
**Vinicius Gomes Felipe:** E aí compartilho com principalmente com o Renan, com a Aurélio aqui, que a gente vai avaliando ordem de prioridade, o quanto é simples e menos burocrático ali para gerar esses eventos, porque entendo que aí futuramente a gente vai precisar de todos eles,  
**Marina Prevot:** E compartilha comigo também,  
**Vinicius Gomes Felipe:** né?  
**Marina Prevot:** Vini,  
**Vinicius Gomes Felipe:** Claro,  
**Marina Prevot:** que eu adiciono em outra aba os eventos de mídia,  
**Vinicius Gomes Felipe:** claro.  
**Marina Prevot:** que a gente deixa tudo no mesmo documento.  
**Vinicius Gomes Felipe:** Perfeito. Pode deixar.  
**Aurelio Saraiva:** conseguem mandar até quando isso aí para mim?  
**Renan Santos:** K  
**Vinicius Gomes Felipe:** Acho que consigo trabalhar a é bastante coisa assim que a gente consome, acho que até quinta-feira ali no final do Impéon acho que eu consigo.  
**Renan Santos:** Você  
**Vinicius Gomes Felipe:** Eu tento focar ali junto com o Max aqui pra gente fazer esse levantamento e tal.  
**Aurelio Saraiva:** Tá  
**Vinicius Gomes Felipe:** Acho que não é tão rapidinho assim, mas era uma semaninha.  
**Renan Santos:** tem uma ideia de quantos eventos são,  
**Aurelio Saraiva:** bom.  
**Renan Santos:** cara?  
**Marina Prevot:** É bastante coisa, cara.  
**Renan Santos:** No total não?  
**Vinicius Gomes Felipe:** Bastante coisa. A gente consomeou bastante coisa dali do Eterne, assim, tipo, desde informação da esteira como informação do lead.  
   
 

### 00:56:44

   
**Vinicius Gomes Felipe:** Eh, então eu vou mapear tudo isso só para ficar um pouco mais palpável assim,  
**Renan Santos:** Boa.  
**Vinicius Gomes Felipe:** sabe?  
**Marina Prevot:** É o projeto de migração braze quase inteiro que tá lá.  
**Renan Santos:** Eu eu eu pergunto porque,  
**Aurelio Saraiva:** Mhm.  
**Vinicius Gomes Felipe:** É.  
**Renan Santos:** cara, se a gente tem, sei lá, 100 eventos, pode ser. Eu não consigo entregar 100 eventos novos, mapeados com os dados que precisa até o final de março. Então é muito pouco provável que a gente tenha tantos.  
**Vinicius Gomes Felipe:** Ah, não,  
**Renan Santos:** Professor 10, 15.  
**Vinicius Gomes Felipe:** mas se a ideia a gente não precisar comunicar esses leads eh em março,  
**Renan Santos:** Isso.  
**Vinicius Gomes Felipe:** aí eu também mais tranquilo, porque é uma premissa de que não precisaria efetivamente então chegar esses eventos ali, tá? Acho que já sendo bem transparente.  
**Marina Prevot:** Qual que é, qual que é a segunda data, gente, assim, que já começa a ter um sher significativo, só pra gente trabalhar com uma data que já precisaria ter  
**Renan Santos:** A,  
**Marina Prevot:** tudo?  
**Renan Santos:** a gente não tem uma segunda data ainda. Eh, a princípio a gente tá mapeando para Q2, tá?  
   
 

### 00:57:31

   
**Renan Santos:** Q2 a gente vai dividir entregas,  
**Marina Prevot:** Так.  
**Renan Santos:** só que vai ser um pouquinho menor. A gente vai aumentando features para poder aumentar o volume de leads que vão acessar ali. Então, vão ser entregas um pouco menores. No ponto de vista de dados acho que não precisa sincronizar necessariamente.  
**Aurelio Saraiva:** M.  
**Renan Santos:** Vocês podem ter uma data de vocês lá e quando vocês finalizarem a gente puxa para cá, tá? Mas é é um bom ponto, tá? É o a questão de aumentar o volume do leads. Auréli até trouxe uma visão no V, se quiser confirmar de que talvez em Q2 ainda a gente não vai aumentar tanto assim o SH leads, porque por mais que eu já tenha as features necessárias, pode ser que eu tenha que tratar return, tratar top, tratar várias outras coisas. essa questão dos dados aqui que ainda não me permitem aumentar o volume de leads eh em Q2, mesmo que eu já tenha em eh na experiência pro cliente já tenha mapeado coisas para poder aumentar esse volume de leads, tá? Talvez a gente vai aumentar isso mais pro final lá, vai ser gradativo de qualquer forma, mas não querendo prometer, né?  
**Daniely Luz Santos:** Eu  
**Renan Santos:** Mas talvez lá para Q3, talvez a gente vai começar a pensar nisso, tá?  
   
 

### 00:58:32

   
**Daniely Luz Santos:** acho que se a gente fizer o a quebra entre momento zero e momento precisamos comunicar com essas pessoas porque o volume é grande, se tipo momento precisamos comunicar, eu acho que já ajuda, porque daí vocês também sabem, tipo, ah, esses eventos precisam estar aqui e a gente vai entendendo, tipo, ah, isso aqui dá para fazer como evento isso efetivamente, porque tem coisas ali que podem ser campos calculados, tem alguma inteligência, aí tem que ser deita mesmo,  
**Renan Santos:** M.  
**Daniely Luz Santos:** tem que CTL Reverso aí é comigo. Então se a gente todo mundo tiver essa visão de zero e precisamos comunicar e o terceiro que é tipo talvez esse vai ser em algum momento, a gente consegue sair do outro lado. É, tem, eu sei que tem. E aí a gente tá priorizando do nosso lado.  
**Renan Santos:** Boa.  
**Daniely Luz Santos:** A gente alinou com com o Mateus também ontem, tipo, o que que é calculado a gente já vai fazer no produto final. Fechou,  
**Renan Santos:** Boa. Eh,  
**Daniely Luz Santos:** gente.  
**Renan Santos:** mas acho que essa segunda data tá em aberto ainda, tá? Eh, em relação aos dados ali, quando que a gente vai precisar, tal, eh, aqui tá semanal, tá? essa conversa.  
   
 

### 00:59:38

   
**Renan Santos:** Pode ser que em algum momento a pauta não não seja tão extensa igual igual hoje, que hoje a gente tá muito no começo ainda,  
**Aurelio Saraiva:** M.  
**Renan Santos:** mas a gente vai se alinhando. Então, conforme surgiu uma data nova, vai ter alguém da área ali, eh, eu não sei quem, cara, queria procurar o nome, depois vou procurar para mandar para vocês na conversa com a BU. Então, a ABU tem uma influência também sobre isso, tá? a gente a decisão é aqui, né, de quando a gente consegue aumentar o share de leads, mas abre uma influência ali de eh necessidades, prioridades, o que que a gente puxa antes ou não. E bom, eu só ia comentar,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** eu anotei aqui então o que que ficaria do lado da engenharia aqui de core components, tá? que é a emissão do evento da C começo estrutura do evento atual. Sinalizar é um novo evento e foi direcionado para nova esteira que a gente conversou ali. Enviar os eventos. Eu coloquei aqui os essenciais, tá? Que é o que tá na lista acima ali, eventos essenciais, CRM viram track para entrega. E no front eu tô até na dúvida, tá?  
   
 

### 01:00:31

   
**Renan Santos:** Porque no fronts não usam os eventos do front.  
**Marina Prevot:** a gente usa,  
**Renan Santos:** Eh,  
**Marina Prevot:** mas é não nesse nessa etapa que vocês vão mexer, tipo,  
**Renan Santos:** é,  
**Marina Prevot:** é mais SMS institucional ali,  
**Renan Santos:** não é boa,  
**Marina Prevot:** não é? É,  
**Renan Santos:** mas a gente talvez use para produto aqui,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** para design,  
**Marina Prevot:** tem os form os form field lá da  
**Renan Santos:** para poder acompanhar. Então, a gente vai precisar de qualquer  
**Marina Prevot:** vida que vão pro mix panel,  
**Renan Santos:** forma.  
**Marina Prevot:** tá? Que precisa estar na segment também, mas aí eu não sei qual que é a urgência, tem que ver com o time de design.  
**Renan Santos:** É, para eles poderem monitorar, sei lá, experiência, esse tipo de coisa, a gente vai precisar dos eventos nesse cenário.  
**Marina Prevot:** Gente,  
**Renan Santos:** Por isso que eu coloquei ali, tá? que a gente segue com a librack e que já tá pronto ali, tá? que ela já envia pro segment, então resolve esse problema agora com com o produto ali.  
**Victor Valar:** A gente não tinha parado de coletar esses formarm field  
**Renan Santos:** E o formeld a gente parou porque o apitude tava muito caro,  
   
 

### 01:01:15

   
**Victor Valar:** interacted.  
**Marina Prevot:** Não.  
**Renan Santos:** o segment coleta ainda, mas é, não era direcionado proitude por causa do que tava muito o custo lá tava muito  
**Victor Valar:** ди  
**Marina Prevot:** É,  
**Renan Santos:** alto.  
**Marina Prevot:** mas a gente coleta ainda porque o pessoal de design acompanha perda campo a campo, então eles coletam hoje. Isso a gente tá mandando pro mixpion, inclusive.  
**Renan Santos:** É isso,  
**Marina Prevot:** M.  
**Renan Santos:** isso é discutível, tá? eh se realmente aquele volume de todo de todos os eventos,  
**Marina Prevot:** Não.  
**Renan Santos:** se eles vão analisar campo a campo mesmo.  
**Marina Prevot:** digo que o que o que é oficial,  
**Renan Santos:** Mas enfim,  
**Marina Prevot:** o dado oficial é esse, né?  
**Renan Santos:** boa, boa. Mas eh na enfim, na prática a gente tava considerando só eventos de clique mesmo,  
**Marina Prevot:** Угу.  
**Renan Santos:** botão, trocar de tela, os mais básicos ali, não entrando tanto no detalhe. Detalhe pode ser interessante pontualmente, tá? Mas enfim, é papo para outra outro escopo, outra gênica. Acho que aqui fechamos, então.  
**Marina Prevot:** Combinado, a gente vai trabalhar no arquivo,  
**Renan Santos:** Eh,  
**Marina Prevot:** aí a gente continua a partir desse arquivo que eu acho que dá para conversar com mais evidência e base.  
**Renan Santos:** beleza? Manda lá no canal novo, novo deve ser novo a dados, alguma coisa assim lá que tá o nome dele quando tiverem essa planilha que daí a gente acompanha junto. Fechou? Valeu, pessoal.  
   
 

### A transcrição foi encerrada após 01:02:35

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr