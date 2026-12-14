---
title: GT Estratégico Novo AE
date: 2026-04-01
datetime_madrid: "2026-04-01 20:37"
datetime_brt: "2026-04-01 15:37"
source: gemini-meet-notes
drive_id: 1qLtWgAGamQRdMERaxowAdb1vmJDNF9TJVYS-cb18Uws
drive_url: "https://docs.google.com/document/d/1qLtWgAGamQRdMERaxowAdb1vmJDNF9TJVYS-cb18Uws/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, Andre Sanches Baliulevicius, Aurelio Saraiva, Eduardo Maçan, Fabio Zveibil, Gabriela Marques, Guilherme Malinski, Igor Oliveira, Karina Lima Guimarães Firmino, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Marcos Masuchi, Paula Carolina Silva, Rafaela Grochewski, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Tulio Coelho Lemos Freitas, Vinicius Goromar]
absent: [Carolina Gancev, Eduardo Costa, Guilherme Dekker, Marcela Haehling, Renato Gonçalves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-01_gt-estrategico-novo-ae/gemini--cb18Uws.md
raw_id: reu-2026-04-01-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

O resumo executivo da reunião discutiu as visões do mercado sobre o futuro da moeda e os cronogramas de entrega para o primeiro marco da política de crédito, estabelecendo a estratégia de refluxo para leads problemáticos com foco no autoatendimento.

**Futuro da Moeda e Regulamentação**
Foi discutida a comunicação de instituições sobre o futuro da moeda e transações, sendo mencionado que a consulta pública para aumentar o capital do FGC é prejudicial para bancos pequenos e médios. Foi esclarecida a necessidade de formalidades para encontros com o pessoal do Bassem e o trabalho durante o feriado de Páscoa.

**Atualização do Cronograma de Entrega**
O primeiro marco de entrega (política de crédito e estrutura de dados) foi estendido do dia 6 para o dia 8 de abril devido à dependência da TransUnion, mantendo-se um plano de contingência para os dados. A estratégia de dados foi alterada para enviar menos dados inicialmente, permitindo que o sistema busque o restante, o que oferece um ganho estrutural futuro.

**Estratégia de Refluxo para Leads**
Foi decidido que o fluxo de fallback priorizará o autoatendimento, sendo o consultor uma opção de segurança para leads complexos (Greyzone) e evitando o descarte para não impactar a originação. Para leads em refluxo, um novo campo será criado no MDO, permitindo uma régua de comunicação exclusiva para esse público.

## Detalhes

- **Discussão sobre o futuro da moeda e do mercado**: Andre Sanches Baliulevicius e Tatiana Nogueira discutiram palestras sobre o futuro da moeda, transações, e governança, mencionando que estas visões são apresentadas pela CREF e a Associação dos Funcionários do Bassem. Estas interações podem servir como um meio para as instituições comunicarem ao mercado e avaliarem a opinião do mercado sobre as suas ideias. Andre Sanches Baliulevicius também mencionou uma consulta pública para aumentar a participação de capital no FGC, o que é visto como prejudicial para as instituições de médio e pequeno porte.
  - **Confirmação de presença e agendamento de trabalho durante o feriado**: Tatiana Nogueira antecipou a reunião devido ao feriado e confirmou a presença de alguns participantes, mencionando a programação de trabalho da equipe para a sexta-feira e até mesmo no domingo de Páscoa. Ronaldo Dias confirmou que algumas pessoas estarão trabalhando no domingo de Páscoa, após ter questionado a disponibilidade e o impacto familiar. Andre Sanches Baliulevicius, com a menção de Gabriela Marques, relembrou os períodos intensos de trabalho no início do consignado, que se estenderam por meses.
  - **Notificação de saída e envolvimento da comunicação**: Andre Sanches Baliulevicius informou que precisaria sair às 15h30 para participar de uma reunião sobre cartões. Tatiana Nogueira mencionou o envolvimento de Paula Carolina Silva na parte de comunicação de autoatendimento, mas indicou que a discussão detalhada seria adiada devido à limitação de tempo. Tatiana Nogueira tentou confirmar a presença de outros participantes importantes, como Lucas e SV, antes de iniciar o conteúdo principal.
  - **Esclarecimento sobre reuniões em paralelo e formalidades do Banco Central**: Gabriela Marques esclareceu que estaria na mesma reunião que Andre Sanches Baliulevicius (que seria sobre fraude e treinamentos, mas Gabriela Marques estava em uma capela), indicando que as equipes se dividiram para atender a diferentes encontros. Andre Sanches Baliulevicius mencionou que uma das partes mais incômodas em encontrar o pessoal do Bassem é a necessidade de usar camisa social devido às formalidades.
  - **Atualização do primeiro marco de entrega e cronograma**: Tatiana Nogueira forneceu uma atualização sobre o primeiro marco (milestone), que incluía a política de crédito e a estrutura de dados. O cronograma foi ligeiramente estendido do dia 6 para o dia 8 de abril devido à dependência da TransUnion, que prometeu um retorno até o dia seguinte. A equipe de motores consegue atender o novo prazo, permitindo que a arquitetura ideal seja implementada, mas um plano de contingência para os dados será mantido.
  - **Estratégia para envio de dados para a política de crédito**: Ronaldo Dias explicou a mudança na estratégia para o envio de dados da política de crédito, que passará a enviar menos dados inicialmente, focando em identificadores da aplicação. Esta nova abordagem permitirá que o sistema busque os dados necessários através de um "driver", oferecendo um ganho estrutural futuro ao evitar o mapeamento constante de novas variáveis no lado de Prodtec. A equipe optou por retornar ao modelo inicialmente concebido, que traz esses ganhos futuros, após a TransUnion garantir um retorno antecipado.
  - **Estrutura de dados e priorização da régua de comunicação transacional**: Tatiana Nogueira confirmou que a estrutura de dados inicial focará nos dados de funil, com o evento de AC sendo crucial para não impactar as campanhas de marketing. Em relação à régua de comunicação, a régua transacional será priorizada para a primeira entrega, mas será implementada via Customer IO, e não pela Braze, pois esta não está preparada para comunicações transacionais. A régua relacional, menos urgente, será priorizada em um momento posterior.
  - **Fluxo de fallback para consultor e não impacto na originação**: O próximo tema a ser priorizado é o fluxo de fallback do consultor, pois qualquer lead com problema na primeira entrega será descartado. O objetivo do fluxo de fallback é evitar o descarte, encaminhando os leads para o atendimento de um consultor na esteira atual. Serão elegíveis para este fluxo clientes que caírem em \*Greyzone\* no crédito, que não forem elegíveis para a nova esteira, ou que tiverem algum refluxo no processo (como problemas na biometria).
  - **Estratégia de refluxo: autoatendimento versus consultor**: Foi discutido que o tratamento do refluxo será feito prioritariamente via autoatendimento (auto-serviço), sendo o consultor uma opção de segurança para não impactar a originação em cenários mais complexos, como os casos de \*Greyzone\*. Gabriela Marques esclareceu que a ação inicial seria não alterar o fluxo atual do consultor, apenas direcionar leads problemáticos para serem tratados como novos leads, garantindo assim que a originação não seja perdida. O objetivo é garantir o avanço da nova arquitetura sem impactar a originação.
  - **Comunicação e tratamento de clientes que precisam de atendimento humano**: Fabio Zveibil e Tatiana Nogueira discutiram o desafio de clientes que não conseguem ou não querem se resolver via autoatendimento e solicitam contato humano, como nos casos de levantada de mão. Foi decidido que a equipe irá controlar o percentual de leads na nova arquitetura para evitar o descarte massivo. A ideia é primeiro incentivar o autoatendimento e só derivar para o consultor se o cliente sinalizar a necessidade.
  - **Fluxo de fallback e tratamento de leads na esteira atual**: Para o fluxo de fallback, o lead será criado no MDO, com o histórico sendo informado na linha do tempo para aproveitamento de dados, e seguirá para a análise de crédito. Paula Carolina Silva sugeriu uma automação para "carterizar" o lead para um consultor específico, o que é preferível ao método antigo de "puxada". Tatiana Nogueira sugeriu não estimular o autoatendimento para perfis que caíram na esteira atual via fallback devido ao risco de o cliente se perder e ter que refazer todo o processo.
  - **Desafio da comunicação diferenciada para leads em fallback**: Fabio Zveibil levantou a preocupação de que a criação de um novo lead no MDO ative os fluxos de comunicação normais, o que seria confuso para um cliente que teve problemas no final do processo, como na assinatura do contrato. Renan Santos confirmou que é possível filtrar esses leads, pois um novo campo será criado indicando que o lead esteve na nova esteira. Paula Carolina Silva sugeriu que, com esse filtro, é possível criar uma régua de comunicação exclusiva para esse público, retirando-os do fluxo de autoatendimento padrão.
  - **Discussão sobre a manutenção da oferta e o recomeço do processo**: Fabio Zveibil minimizou o impacto para o cliente, comparando a experiência ao recomeço de um carrinho de compras online. Eles concluíram que, como o processo na nova esteira é muito expresso (perfil ouro), o cliente estará mais propenso a refazer o processo via autoatendimento. Rafaela Grochewski levantou a questão crítica de não necessariamente manter a oferta de crédito, o que pode gerar reclamações, mas a nova análise de crédito (que poderá ser dinâmica) pode alterar a precificação.
  - **Próximos passos e alinhamentos finais**: Tatiana Nogueira resumiu o fechamento da proposta, incluindo a régua de comunicação para estimular o autoatendimento. Paula Carolina Silva concordou em refinar a proposta da régua e criar a automação para a carterização do consultor. O próximo encontro abordará o pós-implementação, a régua de comunicação e a discussão mais aprofundada sobre o atendimento ao cliente.

## Próximos passos

- \[Tatiana Nogueira\] Refinar Comunicação: Chamar Paula Carolina Silva para detalhar comunicação de alto serviço. Compartilhar dados refinados pela Yasmin e combinar proposta da régua de comunicação.
  - \[Tatiana Nogueira\] Filtrar Perfis: Discutir com Renan Santos, Ronaldo Dias e Aurélio Maçã como filtrar perfis de clientes que necessitam de atendimento consultor.
  - \[Paula Carolina Silva\] Criar Automação: Desenvolver automação para carterizar leads da nova esteira (fluxo fallback) para consultores específicos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=p8RBAEhObB6NulhRV7r3DxIYOAIIigIgABgFCA&detailid=standa
