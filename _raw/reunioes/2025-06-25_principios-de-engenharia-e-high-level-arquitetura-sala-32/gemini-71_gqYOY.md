# ð Anotações  

 25 de jun. de 2025

## Princípios de Engenharia e High-level Arquitetura - sala 32

Convidados [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Ann Williams](mailto:ann.williams@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Sergio Furio](mailto:sergio@creditas.com.br) [Pedro Freitas](mailto:pedro.freitas@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Princípios de Engenharia e High-level Arquitetura - sala 32](https://www.google.com/calendar/event?eid=Mm9rZWIzb3NwcGRpcHJwZnY1djFsMmNyNjAgYW5uLndpbGxpYW1zQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.6iu5gdy3d2xk) 

  

### Resumo

Thiago Goncalves iniciou uma discussão abrangente sobre a distinção entre tipos de times, a clareza de domínios, padronização de processos, arquitetura de alto nível e a importância do alinhamento com o negócio, defendendo uma cultura de pensamento a longo prazo e um framework para avaliar o custo da divergência. Ana Lucia complementou a discussão com pontos sobre a construção de times, a necessidade de diferenciar inovação de melhoria e a importância de métricas para priorização de bugs, com ambos concordando sobre a necessidade de frameworks mais claros para diversas áreas e a evolução da arquitetura junto com o negócio. Os participantes, Thiago Goncalves e Ana Lucia, abordaram a necessidade de definir melhor o que é inovação e como ela se diferencia de melhorias, além de discutirem sobre o uso de ferramentas de apresentação e a importância da clareza na comunicação.

### Detalhes

  - **Discussão sobre Tipos de Times e Soluções** Thiago Goncalves iniciou a discussão sobre a distinção entre times cross, times de plataforma e modos de colaboração ([00:00:00](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.94ojwuclgoi5)). Ele questionou a clareza na dicotomia entre plataforma e soluções cross, argumentando que isso impacta a forma de trabalhar e a tomada de decisões ([00:01:07](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.2u786msvktjh)). Thiago Goncalves ressaltou que componentes reutilizáveis não necessariamente constituem uma plataforma e que a definição está mais associada ao tipo de atuação do time ([00:02:29](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.za6d05iqxk)).
  - **You Build It, You Run It e Domínios** Thiago Goncalves levantou a questão de quem desenvolve também ser responsável pela manutenção (You Build It, You Run It), observando que não está claro na lista e é difícil de implementar ([00:03:37](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.79651s3dt2o)). Ele também apontou a falta de clareza entre domínios funcionais e domínios de produto na Creditas, com reflexos na tecnologia, sugerindo uma tentativa de explicação e como eles interagem ([00:05:06](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.s5mnhggykvk9)).
  - **Criação de Horizontais e Padronização** Thiago Goncalves questionou o processo de criação de horizontais (como Create Strategy e Pring) versus a não criação para outras áreas como marketing, buscando entender se há um processo pensado ou se é reativo ([00:05:06](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.s5mnhggykvk9)). Ele também abordou a redução da carga cognitiva e a padronização de processos, como no Discovery, para evitar inconsistências e aumentar a mobilidade dos engenheiros ([00:06:07](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.8uc5z33unbnv)). Thiago Goncalves enfatizou que novos desenvolvimentos deveriam seguir a stack definida e que a padronização de processos traria benefícios ([00:07:27](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.2mecgq6tqozq)).
  - **Arquitetura de Alto Nível e Contextos** Thiago Goncalves destacou a importância de representar os contextos de negócio em alto nível e as conexões entre eles como primeiro passo para uma arquitetura de referência. Ele enfatizou a necessidade de alinhar essa visão de contexto com a visão de produto e negócio, considerando também o contexto evolutivo ([00:08:46](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.pbjtziyupl5)). Thiago Goncalves mencionou o valor de abstrair soluções específicas para contextos maiores, como no exemplo da mudança da data de vencimento do boleto ([00:10:19](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.qbq9cwnleuj)).
  - **Alinhamento com o Negócio e Visão de Futuro** Thiago Goncalves mencionou um case do Nubank sobre segurança no celular, ligando à discussão sobre como trazer discovery baseado em necessidades reais dos clientes e como o software se adapta a isso. Ele também ressaltou que a estrutura de responsabilidades e de equipes deve evoluir junto com a arquitetura ([00:11:48](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.84n141g7n8hi)). Thiago Goncalves defendeu a importância de construir na base mesmo sem uma demanda específica imediata, pensando no longo prazo ([00:13:01](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.vd8oss60vxwx)).
  - **Equilíbrio entre Curto e Longo Prazo e Responsabilidades** Thiago Goncalves enfatizou a necessidade de equilibrar ciclos de curto prazo com uma visão de longo prazo, um desafio em plataformas onde cada cliente tem uma visão local de custo e problema. Ele abordou a dificuldade de equilibrar a fragmentação de responsabilidades com a condução da arquitetura da empresa, mencionando o problema da tragédia dos comuns ([00:14:26](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.vvdz7ub7oeb4)). Thiago Goncalves acredita que a tipologia macro ajudará a definir quando algo se torna um time cross ou uma plataforma ([00:15:48](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.x7g7aaw3k56l)).
  - **Evolução da Arquitetura e Tomada de Decisão** Thiago Goncalves observou que o caminho para a arquitetura de referência está começando a ficar mais bem definido e que as discussões sobre o que é time cross e o que é plataformizado ainda estão em andamento ([00:17:25](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.nvg6724es855)). Ele levantou a dúvida sobre como tomar decisões entre plataforma/cross/build e curto/longo prazo, sugerindo a necessidade de formalizar essas definições. Thiago Goncalves acredita que essa tomada de decisão é mais uma questão de cultura do que de processo ([00:18:41](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.3u4vuzit0xgu)).
  - **Cultura de Pensamento a Longo Prazo e Custo da Divergência** Thiago Goncalves compartilhou a experiência da área de dados em internalizar a cultura de que tudo deve ser feito com uma visão de médio/longo prazo ([00:19:55](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.avwx50d0jc7h)). Ele mencionou um protótipo de framework apresentado por Zanon para avaliar o custo da divergência entre padronizar soluções ou ter soluções diferentes para o mesmo problema ([00:21:03](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.9syrexfhrdqs)). A ideia é equilibrar a complexidade de padronizar com o custo de manter soluções diferentes ([00:22:03](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.qf44f2aod3p8)).
  - **Princípios de Qualidade, Testes e Visão de Mercado** Thiago Goncalves citou a necessidade de um princípio associado à qualidade e testes, com uma filosofia estabilizada e métricas de qualidade conectadas. Ele também mencionou a importância de considerar as tendências de mercado e como a tecnologia evolui ao longo do tempo ([00:22:03](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.qf44f2aod3p8)). Ana Lucia complementou sobre a construção de times que alavancam outros times e a discussão sobre Inteligência Artificial ([00:26:40](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.2l66rffskjsf)).
  - **Enabler Teams e a IA** Thiago Goncalves discutiu o conceito de Enabler Teams, como os Tiger Teams, e como o papel de enabler pode estar intrínseco nos times de plataforma ([00:26:40](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.2l66rffskjsf)). Ele observou que, embora os times de plataforma possam não conseguir fazer tanto enablement hoje, em tese eles deveriam evoluir a plataforma junto com outros times ([00:27:35](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.7kqs2brcdpnx)). Thiago Goncalves apontou que a IA representa um paradigma novo para os times de engenharia, com uma forma de trabalhar diferente, mais científica e experimental ([00:28:59](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.d5b24bzgcdtq)).
  - **Estratégias para IA e Capacitação** Thiago Goncalves mencionou diferentes estratégias para lidar com a IA, como a criação de times de IA Engineer, parcerias estratégicas e o desenvolvimento interno dos times ([00:28:59](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.d5b24bzgcdtq)). Ele citou a estrutura do time de Data Science como um exemplo de Enabler Team e a visão de ter um braço específico para IA ([00:30:07](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.hlin11nnupf3)). Thiago Goncalves também levantou a questão de como capacitar as áreas de produto, negócio e design para pensar e construir produtos com IA ([00:31:13](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.1ysm2kizzace)).
  - **Build vs Buy e Abstração de Ferramentas** Thiago Goncalves afirmou que não há um framework de decisão de Build vs Buy hoje, mas que estão trabalhando nisso. Ele mencionou o direcionamento existente de que, ao comprar uma ferramenta externa, é necessário criar uma abstração para desacoplar do fornecedor ([00:31:13](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.1ysm2kizzace)). Ana Lucia concordou com a necessidade de um framework e mencionou exemplos de decisões passadas ([00:32:51](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.1tx0gbef36zo)). Thiago Goncalves ressaltou que a decisão de Buy depende da arquitetura de referência ([00:34:03](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.jfmp8v21l6rc)).
  - **Eficiência da Engenharia como Argumento de Investimento** Thiago Goncalves questionou se a eficiência da engenharia pode ser usada como um argumento de negócio para investimentos, assim como user count e customer journey ([00:35:28](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.p2vstq1g3jx)). Ele argumentou que reduzir o custo de manutenção e desenvolver melhores produtos são resultados indiretos da eficiência da engenharia. Thiago Goncalves também abordou a diferença entre OPEX e CAPEX em tecnologia ([00:37:09](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.k559o9frcdp9)).
  - **Uso de Ferramentas de Apresentação (Miro vs PowerPoint)** Thiago Goncalves iniciou uma discussão sobre as ferramentas ideais para diferentes contextos de apresentação, defendendo o Miro para desenho de arquitetura e o PowerPoint para ilustrar conversas e focar a audiência ([00:37:09](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.k559o9frcdp9)). Ele criticou a prática de copiar e colar visuais do Miro em slides do PowerPoint devido à baixa legibilidade ([00:40:35](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.ugcbcsurx8qm)). Thiago Goncalves enfatizou o trade-off entre o esforço de translação entre ferramentas e o impacto na audiência ([00:41:30](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.nsjh5s9jafbq)).
  - **Melhores Práticas com Miro e PowerPoint** Thiago Goncalves sugeriu que o PowerPoint com as perguntas certas pode ser eficaz para apresentar arquitetura, desde que sem muito texto nas caixas do Miro ([00:42:27](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.esd5ejg5l82a)). Ele mencionou que as pessoas são visuais, mas nem toda visualização é igualmente boa. Thiago Goncalves citou exemplos de como outras empresas usam PowerPoint para visões de alto nível, mantendo o detalhe no Miro ([00:43:23](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.jo0civjfktqi)). Ele defendeu que reportes visuais são importantes, mas não se deve usar Excel o tempo todo ([00:45:36](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.lqc6s1lummf2)).
  - **Narrativas e a Teoria da Pirâmide na Comunicação** Thiago Goncalves enfatizou que o conhecimento deve ser repassado de forma clara, simplificando informações em vez de apenas enviar um link do Miro. Ele mencionou um debate sobre o nível de detalhe em apresentações e defendeu a Teoria da Pirâmide da comunicação, começando com uma mensagem central e quebrando em mais detalhes ([00:46:38](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.iep9l7eypn52)). Thiago Goncalves reconheceu ter sido vocal na migração para modelos de narrativa, mas observou dificuldades ([00:47:39](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.tml4ctk8eqnc)).
  - **O Framework C4 Model e Níveis de Apresentação** Ana Lucia mencionou o framework C4 Model como bom para trabalhar com os times, mas concordou com a necessidade de abstração para apresentações ([00:47:39](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.tml4ctk8eqnc)). Thiago Goncalves sugeriu que o primeiro nível do C4 Model (contexto de negócio) é ideal para PowerPoint, enquanto o segundo nível (componentes) pode ser usado com cautela ([00:48:46](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.4lppakqf8obc)). Ele deu exemplos de como apresentar o conceito de "Person" em diferentes níveis de detalhe, começando pela sua interação com o ecossistema da Creditas ([00:49:43](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.bcvm3l5i6j51)).
  - **Foco na Discussão e Entendimento Comum** Thiago Goncalves esclareceu que o objetivo das apresentações não é apenas mostrar, mas sim fomentar a discussão e identificar possíveis falhas na abordagem ([00:51:50](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.11xutzcomnaz)). Ana Lucia confessou ter uma carga cognitiva extra para entender diagramas complexos sem a representação dos fluxos de informação. Ela sugeriu que talvez a mesma solução esteja sendo usada para diferentes objetivos (diagrama de referência vs apresentação) ([00:52:45](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.aq08tii4e1i4)).
  - **Inovação vs Melhoria e Modelos de Inovação** Ana Lucia introduziu a distinção entre inovação e melhoria, que não estava na lista de princípios, usando a analogia do transatlântico (melhorias) versus jetski (inovação). Ela questionou se a Creditas trabalha da mesma forma em ambos ([00:53:55](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.ivof8wfiyoj6)). Thiago Goncalves concordou que a forma como fazem isso hoje não está escrita e mencionou a perda da função de fast track e shots como modelos de inovação ([00:55:12](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.d19h39ttph4n)). Ele expressou preocupação em ter um framework adequado para microinovações dentro do "transatlântico" ([00:56:28](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.m3ri2keifgc1)).
  - **Tipos de Inovação e Frameworks de Trabalho** Thiago Goncalves mencionou o conceito de "J-skill" usado em outras empresas para inovação, que envolve montar um time dedicado. Ele ponderou que a Creditas provavelmente continuará focando em pequenas inovações dentro do negócio principal. Thiago Goncalves enfatizou a importância de escrever e garantir as melhores práticas para essas microinovações, com feedback loops e métricas ([00:56:28](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.m3ri2keifgc1)). Ana Lucia concordou com a necessidade de definir o que a Creditas considera inovação ([00:57:35](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.weo3o3e4um1)).
  - **Definição e Separação de Inovação** Thiago Goncalves iniciou a discussão sobre o significado de inovação e a dificuldade em separá-la de melhorias incrementais dentro da AutoCity ([00:57:35](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.weo3o3e4um1)). Ele mencionou a importância de frameworks para monitoramento, alocação de times e orçamentos distintos para projetos de inovação, contrastando com melhorias contínuas ([00:58:49](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.lhiirsb60tc7)). Ana Lucia concordou com a parte teórica do orçamento, mas questionou a execução e a separação entre "valor creation" e inovação tática, apontando uma possível confusão na escolha dos budgets ([01:00:27](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.90d56670ph7u)).
  - **Exemplo do Chef Bot e Plataforma de IA** Ana Lucia questionou como o Chef Bot foi tratado como inovação dentro do time, sendo feito de forma separada com pessoas do time do contexto. Ela contrastou isso com melhorias contínuas, como otimização de funis de conversão e correção de bugs ([01:01:39](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.61jonemykc89)). Ana Lucia também citou a plataforma de IA como um exemplo de inovação que não foi inicialmente classificada como tal, mas que demandou despriorização de outras atividades e agora enfrenta competição por recursos com a plataforma de ML ([01:02:44](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.am3eky15z750)).
  - **Necessidade de Framework e Conscientização** Thiago Goncalves expressou a necessidade de um melhor processo para mapear o que é inovação, notando um receio nos times em classificar projetos como tal. Ele também levantou a questão de como trabalhar para reduzir o "light zone" para liberar recursos para inovação e infraestrutura. Ana Lucia complementou falando sobre a importância de equalizar o formato de trabalho de sustentação dos times e definir metas para baixar o "Kip Daylight Zone" ([01:05:04](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.shyeaxb79gqm)).
  - **Métricas e Impacto de Bugs** Ana Lucia e Thiago Goncalves discutiram a dificuldade em mensurar o impacto de bugs e a necessidade de um framework para priorizá-los, mencionando a métrica Dora MTTR como relevante. Thiago Goncalves lembrou de uma tentativa passada com Bernardini de quantificar clientes impactados por bugs. Ana Lucia sugeriu focar em bugs com maior impacto ao invés de tratar todos igualmente, ressaltando a falta de um framework claro para essa decisão ([01:06:23](https://docs.google.com/document/d/1XlXJUHPoYmkRpjXhEEv1VTpHmW_L9iBQiEf71_gqYOY/edit?ouid=108913238464406425154#heading=h.8kkxo2381yfm)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=FfFC0ViGzNfDMRWti6oFDxIOOAIIigIgABgDCA)

# ð Transcrição  

 25 de jun. de 2025

## Princípios de Engenharia e High-level Arquitetura - sala 32 - Transcrição

### 00:00:00

   
**Thiago Goncalves:** Isso. Legal. É o quatro ponto qu é o quatro da pênice do Não, não, não, desculpa. Já no documento mesmo. No documento tenho no detalhe só na lado. Tenho. Mas qual é o número que você fala? 43. 43. Perfeito. Aí o segundo ponto. Não, não precisamos entrar, tá? Só só só listar. É, ele não foi capturado no resumo aqui, mas assim, a gente tenta falar que existem os times cross, os times de plataforma e os modos de colaboração em que você oferece produto interno a service ou você faz inersourcing ou no caso de um tipo de time que foi que a gente mapeou também o Tiger team que é um time temporário e como é que a gente é poderia estar aqui nesse ponto quatro como se fala não que e a decida estrategicamente de plataformas e soluções locais não avalia o curso de divergência ao plataformas reutilizábles ou soluções específicas para produtos abordó que isto está feito com genérico, mas gente vees coisas que não são para produto, não são para um produto, senão son para múltiplos produtos, mas não são plataformas, senão que são soluções cross e não plataformas.  
   
 

### 00:01:07

   
**Thiago Goncalves:** Essa dicotomia para mim não fica clara e acho que condiciona muito o jeito de trabalhar. Eh, então acho que isso é algo que deveria ser aprofundado e definido por vocês, como a gente quer trabalhar e como fazemos a escolha. Não, para se se eu entendo bem a isso, para fechar esse ponto aí, eh, a plataforma é quando estamos entregando uma fundação para um time para que o time desenvolva acima disso versus a solução cross onde o time não desenvolve. Quem desenvolve é o chime cross, não o chime que que vai estar usando isso. Não tá aí 4.2 e acho que a gente podear um pouco isso depois. Perfeito. Legal. Aí depois tem outro outro, eu só posso assim, posso eu entendo que além do que senor falou, a parte da plataforma tem a com componente utilizados. Não é só uma plataformacional, mas a plataforma, a definição também inclui componentes que são reutilizadas diferentes, que podem ser componentes fundacionais ou componentes eh de de um nível mais alto de de Mas é que eu acho que times cross podem ter esses componentes compartilhados também. É, é, é, é um conceito um pouco mais complexo mesmo, mas cross podem ter soluções locais e podem ter soluções para conformidad, depende da necessidade.  
   
 

### 00:02:29

   
**Thiago Goncalves:** Então, por exemplo, collections é uma área de cobrança, é que as BIOS, por exemplo, não precisam fazer uma orquestração da plataforma de componentes ali pelo trabalho. Então a gente provê mais o serviço de cobrança paraas BS, essa diferenciação trouxe, mas ali a gente vem conversando sobre discutir conceitos de plataformalização para que a gente aumente o reuso do que o time tá fazendo e eu fique fazendo coisas específicas para o fim, atlético, etc. Mas não que seja uma plataforma em si, né? Exatamente. Um componente reutilizável não necessariamente é uma plataforma. Exato. É, talvez tá mais associada ao tipo de atuação daquele time, né? Exato. Aí tem um segundo ponto que eu também me parece que está sentindo falta que é aquele conceito de e a quem desenvolve também faz a manutenção e a quem para mim não fica claro run que não está nessa lista e me parece que tangibilizar isto, desculpe só um passo antes disto, o que você acabou de falar dá 10 vezes mais cord do que está aqui no texto. Por quê? porque está refletindo a nossa realidade.  
   
 

### 00:03:37

   
**Thiago Goncalves:** Exemplos específicos de componentes reutilizáveis que não são plataforma, mas que tem que ser desenvolvidos também. Isso nos ajuda muito a que a pessoa não veja algo com o que lê no livro. Todo que lê no livro tudo está certo, tudo está maravilhoso, mas depois quando leva no dia a dia, o que queremos é condicionar e garantir que todo mundo estamos interpretando o mesmo no contexto nosso de acreditar, não? Então essa riqueza é necessário trazer ao princípio, né, para dar aí o o for. Então, a aí esse esse you build you running, que quer dizer isso exatamente? Porque não é é fácil falar, me parece que é difícil fazer porque o time faz a história, um time de app entrega, acho que não não é melhor exemplo, tá? Mas é um time de pring e teoricamente deveria entregar e a e e vai para outra coisa, só que aí depois já não tem recursos alocados para fazer a manutenção de isso. Isso fica lá no limbo, quem faz a manutenção é ele ou é o chime daquela vertical que está usando aquele negócio. Então fica meio que um pouco confuso, não? E acho que seria legal também atacar isso aí depois. E a e a tem um tema aí quando falamos isto da arquitetura no negócio e h eu acho que o ponto eu gosto de trazer aí esse eh a esse esse tópico e só que para mim continua ficando no claro o que é os domínios funcionais versus os domínios de produto e a e tem uma grande bagunça na acreditas que me parece que também se reflete na tecnologia e a a gente no mínimo teria que fazer  
   
 

### 00:05:06

   
**Thiago Goncalves:** uma tentativa de explicar aquilo que que nós estamos referindo quando falamos de domínio de negócio, é de um domínio horizontal, é de um domínio vertical e a e como interagem uma coisa com a outra, porque isso me cria complexidade no código. Eu posso criar código vertical e posso criar código horizontal, tá? E tal como interagem umas coisas com a outras, não? Sabéis os pontos de fricção? Qual é nosso approach a eles? Como coordinamos chimes verticais com chimes horizontais? Quando está no meio, quem é o responsável? A horizontal ou a vertical? Né? que são coisas do dia a dia que nos acontecem e que sempre tem perguntas sobre isto. Às vezes tomamos uma decisão, outras veces tomamos outra decisão. Isto nos acontece também, por exemplo, não quando a gente cria uma horizontal como create strategy, como pring e aí a pergunta que vem na sequência e porque não temos o mesmo para formalização? Porque não temos o mesmo para marketing, para growth e temos communication. Mas como funciona essa escolha de quando cria uma horizontal versus quando não cria uma horizontal?  
   
 

### 00:06:07

   
**Thiago Goncalves:** Tem um processo pensado ou simplesmente vamos reagindo porque tem um cara que grita no lado de negócio e e que então a gente vê que tem que ser tem que ser feito, não? um pouco sobre isso. E e depois a última que me parece que tem um pouco de reminiscência e mas que não é exatamente o mesmo conceito, que é a de a redução da carga cognitiva, padronização de processos e a mas aqui está falando um pouco mais no lado de e a de por exemplo de de de e a linguagens a ser usados se todo o mundo chama mesma linguagem legal a trouxe isto recente onte de facto na penación de procesos por exemplo para o discovery o discovery a ser feito sempre exatamente igual não deveria ser a escolha do time descobrir o formato A formato B porque senão depois aí cria cria bagunça, não? Então trazer esse conceito e que a gente defina queremos ser xita na nos discover e que todo mundo exatamente o mesmo template com a mesma fonte de letra, com a mesma profundidade, com os mesmos envolvidos ou queremos deixar o negócio solto? É, para é, eu acho que a nossa realidade atual é muito mais do contexto histórico que foi eh agrupando. Já existe uma convenção de desenvolvemos em Cotlin e se a gente tivesse conseguido expandir isso paraa empresa toda, a mobilidade dos nossos engenheiros seria muito maior, muito mais fácil, né?  
   
 

### 00:07:27

   
**Thiago Goncalves:** Então, acho que uma das coisas que a gente tentou capturar e colocar ali no texto mais completo foi qualquer novo desenvolvimento deveria obrigatoriamente ser feito segundo essa stack de objetivo que a gente tem que fazer. Isso sen insistindo, é tá perfeito o negócio da linguagem e também tem uns processos associados, não? E e precisamente por o mesmo motivo, se eu sou un cara que está no contexto de seguros e estou acostumado a fazer discoveres de um jeito e aí quero fazer uma pegar ese cara e levar para o contexto de autoequity que trabalha de jeito diferente, meu, aí tem um processo de adaptação, conseguimos estandarizar processos e e jeitos de pensar seria moito melhor isso me acontece analytics, non? Se analytics en autos se toca diferente analíticuros e piensas prosex menos porque é máis horizontal, non? Mais ese tipo de cousas, non? que são esses quatro pontos que que eu tinha para é essa parte sobre os domínios funcionais e de produtos, a gente tem um ch ainda para fazer, né, uma lição de casa que nos próximos passos, que é de fato conseguir fazer uma visão de arquitetura alto nível em cima de contextos. Uhum. E aí eu sei que o material tá grande, mas depois quem tiver tempo e dar uma lida, a gente aprofunda, inclusive em algumas nomenclaturas que a gente usa e aí a gente explica um pouco de contexto.  
   
 

### 00:08:46

   
**Thiago Goncalves:** Então contexto são essas representações mais alto nível, né, que a gente vem tentando representar em domínio contexto de negócio. Então, quando a gente fala pra gente ter uma arquitetura de referência, entende que o primeiro passo é esse, a gente conseguir representar os nossos contextos em alto nível e as conexões entre esses contextos. Depois disso, a gente quebra para componentes, que a gente não vai detalhar todos os componentes numa arquitetura de referência, mas os componentes principais que a gente tem, como a gente vem fando de persos e outras coisas nessa arquitetura. E aí pra gente de fato ter essa visão dos contextos na arquitetura macro, não é uma coisa que a gente tem pode se fechar na nossa casinha aqui tec e fazer. a gente tem que bater essa visão de contexto com a visão de produto e negócio para ver se isso faz diferente e e especialmente os contextos quando e a onde vem onde eu encontro muitos desafios e quando o contexto não é só o contexto hoje, senão que a gente tem que pensar no contexto evolutivo para onde a gente está indo, porque às vezes a gente cria uma solução, só que essa solução está atacando um problema muito específico, muito pontual, que a gente tem que pensar, pera um segundo, eu tenho um problema pequeno e tenho uma solução, só que agora tenho que abstrair esse contexto de ese problema está relacionado conos problemas que alguns están hoy identificados mapeados que não están priorizados e outros que están ainda mapeados só que van estar relacionados dentro des embrolo, não como posso abstraires para um contexto maior para projetar a futuro?  
   
 

### 00:10:19

   
**Thiago Goncalves:** O exemplo disto é o que falávamos das e a da mudança da data de vencimento do boleto. Mudança de data de vencimento do boleto é um problema e tem um contexto esse problema, mas é um problema muito específico. O jeito diferente de atacar esse problema é isso implica que uma restriução de contrato eleva esse problema, entendeu todo e aí você vai conseguir desenvolver um código que este com uma visão de futuro que te vai permitir não só resolver aquele problema de mudar uma data de vencimento, senão também fazer uma restrução em contrato, se o crédito está vencido ou não vencido, você vai poder fazer um pulo à parcela, vai conseguir lidar com uma banguela.  
**Thiago Goncalves:** e a que não está bem treinado na arquitetura e a referência cara não não aparece daí. Então por isso essa junção a polização de vocês com símes de produto e com os cimes de negócio são os que têm que trazer essa esse contexto um pouco mais elevado. O valor de isso infinito porque é a diferença entre codar algo que depois vai jogar no lixo e codar algo que você reduz a necessidade de jogar no lixo. Posso só falar um 15? Depois eu queria queria colocar três pontos também que eu que eu senti falta na lista, mas acho que ele comentou deixa fazer um comentário em cima desse tópico então ah eu ia fazer também comentário em cima do tópico, mas eu faço eu faço aí você faz e depois eu volto nos três que eu perdi o time.  
   
 

### 00:11:48

   
**Thiago Goncalves:** O que eu vou comentar você que você falou a a Carol acho que não não conseguiu hoje, mas ela mandou um case do do Nubank que o Nobank identificou via pesquisa com o cliente que os clientes queriam mais segurança no celular. É um modo de segurança. Eles perceberam lá que o cliente p\*\*\* saia, tá em casa no celular, aí ia sair pra rua, pegava um celular dois ou criava alguma coisa ali para não ser roubado, tudo mais. E aí eles começaram a desenvolver produto e software em cima dessa pesquisa que tem. Então eles começaram a pensar arquitetura pro futuro baseado numa numa pesquisa. Enfim, eh eu tô vinculando também um pouco a discussão que a gente teve ontem, né? Como é que a gente traz discovery baseado em necessidade real de gente aí? Como é que o software ele vai ele vai se adaptar a isso e como é que a gente olha isso pro futuro? Eh, o comentário que eu quero fazer é que não só o software, a arquitetura, mas a estrutura de responsabilidades e de equipes evoluir junto com a arquitetura. Essas coisas elas não são dissociadas, né? Só só relevando nesse ponto específico, porque acho que eh assim no geral a gente tenta fazer esse modelo que reage a input externo e a gente tenta adaptar o software a isso.  
   
 

### 00:13:01

   
**Thiago Goncalves:** Eh, só que nesses tem casos que isso é talvez insuficiente ou ou é limitado para a gente conseguir fazer mudanças grandes. Então dor, que tomar dor porque a gente solta, né? Eu tenho os produtos, os produtos imprementados de forma independente, eu penso no meu processo mal abso. Sendo que para você ter isso de forma nativa, você precisa que sua arquitetura seja voltada para isso. Só que aí se você considera o trocos como uma funcionalidade potencial e considera o custo que você teria para repensar que o processo fosse nativo, você não vale a pena. Vou fazer uma gambear direito de outro e copio o dado de um lado pro outro. Hum. Então, eh, tem casos em que a gente precisa ser um pouco mais, eh, pegar o nosso princípio e falar, não, eh, apesar de eu não ter um fé específico sobre eu precisar disso, eu vou construir isso na minha base. É isso. E como faço e e como faço tradeof? sempre temer todo generalizar e embora alguém não me pede algo, não, mas como penso sobre esse que a a grande eh o grande ponto do da princípios é como podemos tomar melhores decisões como time, como podemos tentar tomar decisões.  
   
 

### 00:14:26

   
**Thiago Goncalves:** É uma coisa que que o o Gemini pegou ali que eu achei interessante foi eh o ágil ciclos de curto prazo com uma visão de longo prazo. Sim, isso é uma coisa que a gente precisa ter. E assim, e isso é um problema que eu trabalhei com plataformas também bastante tempo e sempre via porque cada cliente tem uma visão local do do custo e do problema. às vezes fala assim: "Olha, se eu fizer mudar a companhia inteira desse modelo para esse modelo aqui, criando esse componente, whatever, eh, isso vai me economizar paraa companhia x milhões." Só que para cada um dos envolvidos de negócio na na mudança, a economia é é muito menor. Eu falo: "Poxa, eu para eu economizar 100.000 eh, não compensa esse esforço que eu vou fazer, mas esse esforço é parte do esforço da empresa de economizar milhões. Então, essa essa coisa entre equilibrar a a fragmentação das responsabilidades ali com essa condução da arquitetura da empresa, eh, é um ponto que é bem delicado de encontrar o equilíbrio e e de trazer as pessoas pro barco. Tem problema da tragédia dos comuns, né? éem que você tem um compartilhado que precisa ser eh dividido em todo mundo, só que ninguém tem um interesse individual de lá e resolver, só o coletivo.  
   
 

### 00:15:48

   
**Thiago Goncalves:** Eu acho que um pouco responde a à pergunta de quando quando eh algo vira um time cross que gera componentes ou um ou uma plataforma e quando não que você perguntou, né? Eu acho que esse tipologia macro que a gente quer colocar no papel vai ajudar a ver isso, mas a gente tem o exemplo agora de customer journey to. Então tem que ser um aquele momento da gripe moment, sabe? onde esses diferentes interesses também vão ver eh um retorno legal isso e também que a arquitetura eh geral está pronto para fazer isso. Então tem um novo TR agora do Maçã e Gorel estão liderando ali customer journey tool, seja que olhar esses vários CRMs que a gente tem que ser force Pardo MDO e tal, isso é algo que a gente gostaria de ter feito há muito tempo, mas não estávamos prontos para isso. E hoje a gente se acha num momento ali que dá pra gente começar a a desidratar algumas coisas, criar outros e eh benefícios veio acho que para nos ajudar muito em tudo isso, né? Porque com novo consignado a gente começou de zero e aí a gente tem alguns cases de componentes que, né, que que foram desenvolvidos que a gente começa a poder oferecer nas outras nas outros peros. Então acho que não não dá para forçar, mas também tem que estar constantemente com radar de de se dá pra gente fazer isso agora, que é eu acho que o caso de communication é um pouco assim, né?  
   
 

### 00:17:25

   
**Thiago Goncalves:** tipo, totalmente distribuído, uma loucura completa, começou a organizar o melhor do ponto de vista de plataforma, consolidou bem um cas e e negociação. E a gente tá entendendo que o caminho agora paraa nossa arquitetura de referência tá começando a ficar mais bem definido, estão começando a a convergir todas as para arquitetura de referência, né? Pelo menos pode ser de plano e aquele aquele necessidade que o Renato senti muito que a gente perguntou, mas lemas especial não tem ninguém que atende, né? E e ontem teve uma conferência super interessante sobre marketing de também para entender que que aqui é que aqu que é um time cross, que que faz parte desse desse contexto, o que que é plataformizada que vocês vão ainda ter a conversa toda, mas havia começa da conversa ontem. Acho que está nos princípios e declarado. Eh, começa a ser o nosso mindset do dia a dia, como o exemplo do do que o Sérgio deu da das parcelas. É, é ótimo. Como que a gente instiga todo mundo a sempre puxar o fio para achar essa raiz e pensar de uma forma mais global, né? Às vezes a gente vai fazer, às vezes a gente não vai fazer, mas pelo menos a gente vai fazer o exercício de entender até onde que vai esse esse problema pra gente criar essas arquiteturas mais globais.  
   
 

### 00:18:41

   
**Thiago Goncalves:** A gente posso buscar al comentário, eu entendo que então a gente sempre tem que tomar uma decisão entre plataforma cross ou bu. Eu acho que essa é uma das dúvidas de como a gente toma essa decisão. E outra decisão sobre curto prazo ou longo prazo, porque mesmo na plataforma às vezes a gente direto tem que tomar decisão se fazer algo meio puxadinho para resolver um problema ou um negócio mais longo prazo. Eh, aí não sei se vocês pensaram como que a gente toma essas decisões, que eu acho que era uma pergunta do Sérgio, como que a gente padroniza a tomada de decisões, mas pelo menos na prática eu vejo que não sei se tem como ter uma resposta única. Cada caso a gente vai lá quebra a cabeça e mas mas você tem mas acha que o ponto é que a gente agora provavelmente não vai poder chegar uma conclusão isso tem que escrever e validar, tá? E a porque senão a gente meio que se perde e aí cada dia estamos pedindo perguntando exatamente o mesmo, não? E e deveria deveríamos poder ter uma linha de definição de como faço o longo, quando faço o curto. Normalmente você sempre quer fazer o curto com a visão do longo, onde eu sei junta duas coisas. É, acho que só e eu não acho que isso vai ser exatamente um processo, tipo, vai ter um círculo fluxograma que vai acontecer.  
   
 

### 00:19:55

   
**Thiago Goncalves:** Isso é uma questão de cultura, na verdade. Eh, trazendo um pouco do contexto aqui de dados, a gente, sei lá, um tempo atrás o que a gente fazia era microprodutos, né? todo mundo chegava com uma dor ali, o analítica chegava ou uma pessoa chegava e falava assim: "Ah, faz isso para mim e é isso que eu preciso". A gente virou isso de uma maneira muito forte do ponto de vista de cultura. Então a gente falou: "Cara, nada do que a gente vai fazer aqui deve ser pontual, tem que tá olhando para uma visão de médio longo prazo, entendendo aquilo se encaixe com a nossa estratégia de dados como eh como um todo, né? Eh, e aí a gente acabou tendo que trabalhar também em algumas features da própria plataforma de dados como para empoderar as áreas que elas consigam construir, consumir seus próprios dados ali também com um pouco mais de facilidade para não travar o negócio, né? Eh, e aí isso veio também muito de provocações do Sérgio tava falando assim, pô, eu não quero que ninguém fica pedindo aqui para vocês ficarem desenvolvendo uma carry e a galera tem que ir lá e analisar e e e entender os dados e e tomar umas decisões, né?  
   
 

### 00:21:03

   
**Thiago Goncalves:** a gente conseguiu internalizar isso muito bem, não temos um princípio escrito lá, mas isso acabou virando cultura dentro do time que hoje toda demanda que chega, primeira pergunta que eles fazem, a gente deve desenvolver isso está alinhado com o que a gente precisa fazer ou isso é só uma necessidade pontual aqui que eu não tenho realmente um ganho específico. Quem tem que fazer é quem tá sofrendo, quem tá sofrendo com isso. Acabou a voz aqui. Então eu acho que para mim é muito uma questão cultural que a gente vai criar dentro dos times também a partir do momento que a gente escrever isso, né, e menos de processo. E eu convido depois a gente ler o dedicou um tempo para ler o documento inteiro porqueudos pro Zanon que trouxe na discussão acho que um protótipo de framework muito interessante que é observar o o custo da não eh diferenciação. Se a gente fizer, aliás, custo da diferencia da divergência. Da divergência. Muito obrigado. Explica um pouquinho. Tá. Eh, vamos lá. Eh, total rascunha aqui, tá?  
   
 

### 00:22:03

   
**Thiago Goncalves:** Mas a ideia é a seguinte, tá lá na página cinco para seis, tá? Eh, mas resumo que eh a ideia é tentar avaliar a complexidade de padronizar Uhum. eh ter uma solução única para um problema versus o custo que a gente tem em ter os produtos com soluções diferentes para aquele mesmo problema. Então, dando um exemplo aqui, eh, um exemplo extremo, eh, pra gente é super custoso se cada produto tiver sua própria infraestrutura cloud, né? Absolutamente não faz sentido e é muito relativamente barato a gente padronizar isso. Então, é no braer, vamos padronizar e acabou. Não tem, não tem discussão. Outros extremos é por exemplo, sei lá, uma jornada super específica de autof sobre, sei lá, vistoria. Cara, não faz sentido tentar padronornizar isso para acredit inteira porque deu potencial de visitoria, tanto se um carro quanto um imóvel. Exato. Exato. Deixa ter experiências diferentes, cada um faz o seu, porque o custo de eu tentar padronizar isso vai ser muito alto e o ganho vai ser muito pequeno, né?  
**Thiago Goncalves:** O tema, acho que o tema acho que você citou que é como que a gente coloca um princípio associado à qualidade, né, e teste que eu ainda vejo que a gente tem acho que não tem uma informação, uma filosofia de teste estabilizada, é algo que a gente vinha discutindo ano passado e tal.  
   
 

### 00:26:40

   
**Thiago Goncalves:** E como é que a gente conecta nisso métricas de qualidade, né? A gente falava outro dia sobre, ah, é um bug, mas qual que é a quantidade de clientes impactados com esse bug? Se é gigantesco? voltar, eu vou olhar para esse programa de uma maneira diferente do do do outro tema. E o terceiro ponto, acho que talvez a gente tenha tocado aqui, mas eh essas conversas que a gente tem feito de A no mercado e aí vou vou acreditar no que que a gente ouve, né? Muitos falam e o NAS acho que trouxe esse ponto também  
**Ana Lucia:** neighbors, a para tecnologia, né? Agora nós vamos falar que já daqui a 5 anos pode ser outra coisa. Como que a gente  
**Thiago Goncalves:** será que tá dentro de plataforma isso? Eu tenho um time que  
**Ana Lucia:** é  
**Thiago Goncalves:** é  
**Ana Lucia:** um conceito?  
**Thiago Goncalves:** topólog também, né? Como é que eu tenho team neighbor? Porque só para voltar no ponto da IADA, eu tenho ouvido muito que  
**Ana Lucia:** E estamos construindo times que alavancam os outros times para usar. E se isso não é uma pergunta para se isso tá contemplado no nos pontos.  
   
 

### 00:27:35

   
**Ana Lucia:** A gente começou a escrever aqui uma uma parte de AI, né? a gente acabou colocando mais a parte de pro desenvolvimento, mas eu acho que faz todo sentido a gente discutir.  
**Thiago Goncalves:** a gente fez com Enabler Teams aqui talvez tenha sido pelo menos que eu Isso por esses disfarming, né, que a gente fez Tigers, Tiger Teams para resolver um problema em uma área que não é a deleslativa, né? Tipo, eu eh eu vou em outra área, resolver o problema, depois eu volto. É uma coisa se explorar. É muito mais parecido com um núcleo, por exemplo, ter um núcleo de onde todo mundo vai lá e vou pegar suas. tem o brain, na verdade é o Brain. E aí o o próprio geralmente esse esse papel do enabler, ele já tá intrínseco nos times de plataforma. meio que o time de os times de plataforma hoje, os nossos não acreditou ou não, ou às vezes até por um capacitado não consegue fazer tanto isso, mas em tese esses times eles entram junto com com o time para desenvolver, para para evoluir até a plataforma junto com aquele time. Acho que um ótimo exemplo é seguros aqui, porque seguros a gente discute todo dia o time de MLE, discute todo dia praticamente com o time de seguros o que precisa fazer, qual tá os problemas e as dores ali ajudando a construir eh a solução.  
   
 

### 00:28:59

   
**Thiago Goncalves:** Então eu vejo que o papel do enabler ele meio que tá intrínseco no jeito de trabalhar os times de plataforma, talvez não entre não em todos, como a Lu comentou antes, né? Eh, times de plataforma, mas na grande maioria, eu acho que sim. Acho que Comunication também atua bem assim, alguns times atuam bem nesse formato. E eu gostei bastante daquela reunião com o Ner que a gente saiu com aquela coisa, primeiro eu faço mesmo. Eu primeiro eu faço e você e você olha faz, eu olho e depois você faz, eu nem olho mais. Agora, o grande desafio para mim em relação a IA, ele é um pouco diferente porque é uma é um paradigma novo pros times de engenharia. A forma de trabalhar e de atuar é completamente diferente. Eu tava conversando um pouco isso agora cedo com time de seguros. Não é a mesma coisa que você desenvolver um software. É como se você tivesse aprendendo novamente a programar novas ferramentas, novos componentes, nova maneira de pensar. Eh, para quem já tá acostumado há mais tempo a trabalhar com machine learning, conhece um pouco mais desse processo, que é um processo mais científico e mais experimental.  
   
 

### 00:30:07

   
**Thiago Goncalves:** Eu acho que hoje ainda a gente não tem muito bem consolidado eh quem deveria ser o time ou qual é o time que tem um pouco mais de expertise hoje, na nossa visão acaba sendo o data science que entra para ajudar com esse a a modelar os times de engenharia, a conseguir pensar como trabalhar com o desenvolvimento de modelos ali de ar e coisas do tipo. Eu acho que esse é esse para mim é um gap ainda em aberto que eu acho que a gente tem que discutir e pode pensar em como fazer isso. Aí tem vários várias eh estratégias diferente. Tem gente criando time de a engineer que é um pouco mais focado nisso. Tem times, trazendo parceiros igual estratégicos que a gente fez com com a Compasso. Tem o próprio time trabalhando e se desenvolvendo. Então, tipo, dentro de, eu venho conversando um pouco com o Caio sobre a estrutura do time de DS e a gente tá pensando ali, tem um braço específico só voltado para para Iá para ter um pouco desse perfil mais eh enable dentro dos times, né? E data science é é um caso bastante comum no mercado de enabler team, né? Porque é o data science é um enable team.  
   
 

### 00:31:13

   
**Thiago Goncalves:** Você gostaria de ter um data scientist dentro de cada time? É muito caro fazer isso. Então você tem um enbler team que vai e na nossa e na na nossa visão tem um papo até sexta com a para falar um pouquinho mais dessa estrutura do time de data science. Eh, um uma das visões nossa é que alguns times vão precisar ter um cientista de dados alocado lá. adta pensar e como construir as coisas pela IA, mas também tem do nosso lado aqui em produto e design, como que a gente pensa em construir os produtos a partir da EA também, porque muda muito a o jeito de conceber, né? Uma coisa é uma interface eh que reage a comandos de clique, outra coisa é uma interface que reage à voz ou a texto. Então, eh é isso também acho que se transporta paraaedade de produto, de negócio e de design. como que a gente capacita essas pessoas para pensar pela pela por esse novo jeito de fazer as coisas, né? E aí acho que a gente tá um pouco mais longe inclusive dessa realidade de até tá aprendendo, né? Então, com engeninho e com produto, eu eu falei o mesmo movimento. Sobre o item que você falou do Builder BYU, eh, não, não temos um framework de decisão hoje de build or buy.  
   
 

### 00:32:51

   
**Thiago Goncalves:** Estamos trabalhando para melhor atendê-los. a gente tá tá vendo como fazer e um framework para ajudar nessa tomada de decisão, mas a gente tem sim direcionamento. Toda vez que a decisão é por comprar. A a o direcionamento é se a gente vai comprar uma ferramenta externa, a gente precisa criar uma abstração em cima dessa ferramenta externa. Esse é um direcionamento que a gente tem uma abstração nossa em cima para poder desacoplar desse fornecedor e colocar outro. Isso, isso a gente tem de direcionamento. Agora a gente tem um prêmio para a tomada de decisão. Isso é um tema que a gente  
**Ana Lucia:** precisa puxar ainda, né, com os times técnicos aqui representados, PVM também para ajudar na questão da governança, mas a gente tá trabalhando. Acho que o importante é que tem tem o princípio que o princípio defina que a gente tem um frameor de tat. Você coloca uma frase e dá que você pega simplesmente um exemplo, a última decisão de build  
**Thiago Goncalves:** tem um exemplo você tomou  
**Ana Lucia:** uma decisão de não ter uma uma conexão um middle map entre agente data pr você fez uma uma avaliação sobre várias ferramentas de mercado, né? Mas saiu, mas saiu com  
   
 

### 00:34:03

   
**Thiago Goncalves:** E essa decisão foi tomada provavelmente tempo limitado con recursos limitados e volver a todas limitadas mas no mínimo punto de partida como ter melhorado esse processo de toma de decisão para querer mais robusto con framework que seja escalado  
**Ana Lucia:** Eu acho que a gente tem um exemplo bom que foi na época que a gente optou por manter o crio. A gente já tinha o crio e a gente falou: "Vamos fazer com políticas", etc. a gente olhou eh outras ferramentas de mercado, comparou a nossa que a gente tinha e a gente fez um estudo de temas técnicos e de negócio com escoragem, pontuação de valores e etc. Não é que isso foi a única coisa que faz a gente tomar decisão, porque naquele momento tinha várias outras questões rolando, custo, que isso envolveria, trocar de fornecedor e etc. Mas a gente tem um documento mesmo que agora vocês falando, eu tô aqui pensando, acho que a gente pode depois socializar melhor. tem um de, mas não acho que todos os itens que deveria ter de arquitetura pode ser a  
**Thiago Goncalves:** Não, provavelmente vai dizer a mesma coisa que a gente tá tendo essa discussão bastante dentro do Journey Tools, né? a gente tá falando muito sobre como é que a gente racionaliza o número de ferramentas que a gente tem, como é que a gente operacionaliza a integração delas com arquitetura da Creditas e dentro de um framework desse históri, é, o pedaço dessa história vai estar lá dentro, tem um outro que vai escapar nesse nosso contexto.  
   
 

### 00:35:28

   
**Thiago Goncalves:** É, e não e não tem como tomar uma decisão ter um processo de tomar decisão para isso, a meu ver, sem ter resolvido arquitetura de reverança, porque você vai decidir em cima do quê, se você vai fazer de for ou não. E outro que eu acho que é o que tem tem desenvolvido é um processo para eh qual que a gente vai comprar. Isso sim, acho que foi super bem feito com o com e tal, mas não tomar a decisão, né, de comprar já tomar o que a gente comprar. Aí eu acho que um recurement comento técnico junto com essas coisas que est conversando faz um bom trabalho disso junto com os times. Agora builder bi acho que tem quiser aqui que que amar eu tenho duas coisas que eu queria muito que o Sérgio desse um pra gente, tá? Pode to servir você. Você você enxerga quando a gente fala sobre argumento para investimento, tomar decisões sobre um novo quar de um novo momento e tal, se enxerga eficiência na engenharia, que seria um pouco que os anunos estava trazendo aqui como um argumento do negócio, porque eu tenho falado aqui, gente, que estamos falando de de o negócio, o pianal o negócio. Então, quando a gente fala sobre o algo que é bom para o negócio, mas eu acabei falando sobre o nosso os nossos serviços e produtos que a gente oferece ou a saúde no nosso negócio.  
   
 

### 00:37:09

   
**Thiago Goncalves:** E se fosse o segundo, você acha que é relevante a gente usar eficiência na engenharia como dos argumentos? Quando a gente traz, por exemplo, user count seria um que que viria aqui vários que customer to você acha que não tem? Não, tem que ser, tem que ser. Eu acho que sim. Acho que ao final o ponto é se e a desenvolvendo persono ter um menor custo de manutenção, eu tenho que fazer o person e porque se não faço a operson eu vou ter complexidade. Essa complexidade primeiro vai aumentar o meu custo operacional, meu OPEX de tecnologia, que esse é outro ponto, tá? A diferença que a gente falou sobre isto, a diferença entre o PEX e PEX dentro de engenharia e quando tem uma manutenção associada aqui que tenho que entregar isto tá c\*\*\*\*\*, tenho que iso Puro, isso vai direito no nicho, se consigo investir para reduzir isso a futuro e que perfeito. E depois tem outro lado que se consigo desenvolver um melhor e uma melhor produção técnica, por exemplo, eu consigo desenvolver melhores produtos, que esse é um lado aí de de inovação. as coisas ele ele traz um resultado, mas indiretamente você não tem uma metrificação, né?  
   
 

### 00:38:18

   
**Thiago Goncalves:** Mas a experiência, tá certo? Que isso traz? Tá certo. Segundo é sobre eh ferramentas, ou seja, de apresentação. Então a gente o debateiro. Eh, não, não errou não. Eu queria posso, não posso. Primeiro, primeiro deixar claro e depois entender em qual, acho que a pergunta é em qual contexto, qual situação a gente precisa de qual eh suporte, né? Suporte. Então, por exemplo, para desenhar arquitetura, Mir é o super ferramento, porque até vocês estavam explicando, tem até embutido níveis, né, de É assim, porque Sim, sim. Não, não, já tua converter. É, agora para esse tipo de conversa que estão passando aqui, esse tipo tá aí, aí e quando que você gostaria de ter slides? Sim. É a mesma comparação que e a bom exatamente isso. Excel é uma baita ferramenta. Baita ferramenta. Agora não posso usar ex para tudo. Tem um momento eu pego o Excel me dá uma potência absoluta e a e levo isso para um contexto diferente.  
   
 

### 00:39:33

   
**Thiago Goncalves:** Esse contexto diferente pode ser um Word quando eu quero criar uma narrativa onde as pessoas entrem, mergulhem elas facinhas, entendam-no todo para depois ter uma discussão ilustrada. Esse é um suporte. Estou pegando o Excel como exemplo, tá? E depois já vamos ao miro, tal. E a ent criação de uma narrativa, contextualizar todo mundo, começamos a discussão. Não é uma boa ferramenta para apresentar um papo. Para apresentar um papo e ilustrar uma conversa é muito melhor PowerPoint. Por quê? Porque não tem que fazer um scroll da tela. É uma té cheia, completa, onde você tem a capacidade humana quando você começa a tirar coisas do meio, mas est tentando fazer referência. Já não me lembro do que estava no escol anterior. Estou só com isto presente. Quero ter foco da audiência e o PowerPoint é insuperável. Fazer o foco da audiência insuperável. É numa conversa ao vivo onde estou querendo ilustrar. No caso do Miro acontece o mesmo. O Miro como ferramenta de back me parece perfeito.  
   
 

### 00:40:35

   
**Thiago Goncalves:** Como a discurão de pessoas que só se dedican a isso me parece perfeito. Onde están criando tem 400 caixinhas no miro? Como vou colocar isso no PowerPoint? Não dá. Agora se você está querendo ter uma conversa de 30 minutos sobre um contexto eh limitado, já pode ter 400 caixinhas. Eu sei que a potência é máxima. É como se eu abro um Excel de 400 aba e tento navegar lá dentro de uma conversa de 30 minutos, não vou conseguir ser produtivo no meu tempo. Então cada ferramenta tem um objetivo específico. Se vocês me abrem no miro e tem aí o pobre cara que está com a tela lá e expanded e mirror, não da da da tela e aí começa a fazer aí leva para um lugar a caixinha e ruim para c\*\*\*\*\*\*. Para ver aí na tela a gente não consegue entender. Não levanta e explica. p\*\*\*, levanta e explica. Se eu levanto, não consigo mexer aqui. Então não consigo é muito difícil. Então sim, você tem que abstrair do Miro e levar para um PowerPoint SL você consiga ver e normalmente funciona muito bem.  
   
 

### 00:41:30

   
**Thiago Goncalves:** E eu faço isso. Eh, eu uso Excel, eu uso o Word, eu uso o PowerPoint e vou misturando em função de qual é o meu objetivo, de qual é a audiência, qual é o contexto, etc. Tá? Isso era bem específico. Mas só para aqui nesses documentos você vê que tem alguns visuais de miro que são tipo como se fosse uma imagem copy paste. Sim, sim. Isso eu acho que é um horror. Por quê? Porque o miro e o miro está feito para o que está feito. Não está feito para apresentar em uma slide. Então o texto, a fonch, o tamanho dela é muito ruim para uma leitura em um PowerPoint. E eu eu teño que fazer o meu esforço, isso eu faço isso. Eu pego o Excel e eu tampouco pego copio o Excel, bolo o Excel. Por quê? Porque a definição na tela é ruim. E resulta que a minha audiência naquele momento para mim é importante do c\*\*\*\*\*\*. Preciso que essa audiência me ajude a pensar se eu não faço esse esforço na translação de um lugar para outro eu vou perder a audiência.  
   
 

### 00:42:27

   
**Thiago Goncalves:** Acho que a gente tem que ser ciente. E tem sempre um tradeof. É um tradeof entre p\*\*\* o esforço que me leva de levar de um contexto para outro versus o impacto que eu vou causar naquela audiência. Eu já te falo, eu não vi ainda uma apresentação com Miro onde fosse eficiente, onde eu consegui ler e entender o que estava lá. Não, não existe. Sabe, tem um momento onde prefiro que a turma se levante aqui e me escreva isso lá na hora. É muito mais eficiente. Não, não dá. Que não dá. Dá. É, mas eu acho que no jeito que você gosta de entrar no detalhe, power vai ser muito fechado, mas acho que é porque a pessoa não fez as perguntas certas. Se a pessoa se fez as perguntas certas, como são as que eu faço? Então aí  
**Ana Lucia:** Então,  
**Thiago Goncalves:** já teria o PowerPoint que tivesse as respostas certas, tá? Eh, acho que a gente só tem que pensar um pouco porque eu eu já pensei muito nisso. Vocês também, mas podemos ter uma divergência.  
   
 

### 00:43:23

   
**Thiago Goncalves:** Se vocês me mostran que en uma reunião de 30 minutos vocês me conseguem dar o contexto sobre uma arquitetura e a gente realmente entrar na conversa perfeito, mas então não me coloquem texto nessas caixinhas, não coloquem nada de texto porque eu não consigo ler o texto. Vocês tampouco está lendo o texto porque vocês já conhecem. Então vou ter uma caixinha que vou ter bosso, porque não me importa, eu não consigo ler o que está no texto. Eu não consigo também de longe, mas eu gosto no justamente porque eu consigo expandir e ver. Mas vamos pensar em como acho que a gente vai ter que testar alguns.  
**Ana Lucia:** os até encontrar um me parece que é mais um storyting  
**Thiago Goncalves:** A gente tá discutindo  
**Ana Lucia:** e parece um detalhe, talvez parece algum, mas eu é porque  
**Thiago Goncalves:** você quase não. Senor  
**Ana Lucia:** você ganha espaço, você grande autonomia eu não tinha Outra, outro dia.  
**Thiago Goncalves:** quer saber para a gente outro dia tava com as pessoas são visuais, óbvio. as pessoas se conectam muito mais visualmente. Então é mas mas não toda a visualização é igualmente boa, tá?  
   
 

### 00:44:23

   
**Thiago Goncalves:** Eh, oui, tenho a certeza de que de que mirou, certeza certeza absoluta, mas eles também têm documentos que están em PowerPoint que estão dedicados à audiência. Outro dia estava uma mentoria com eles sobre a Então, as slides são esse tipo de slides. Desculpe que não dá para ver porque eu fiz screenshot daquele titi. Não façam isso porque mas isto é a arquitetura de referência de fintech em dados ei.I. Tem aqui as caixinhas e os contextos do negócio é o supply, a parte demanda do growth as operations ou delivery ou customer service em cada um deles. Tá usando os diferentes os diferentes bloquinhos, não? Os diferentes bloquinhos. Cara, tipo, isto é 5 segundos de você ver. 5 segundos. Você entendeu? 5 segundos se demora nisto. Nós agora depois te passo mas aqui tem outro, não? E a os eh bom um case que fizeram aí dos platos para dividir, não? E a aí onde tem o Belch, que é uma plataforma que eles usam e aí os componentes. Então PowerPoint, obviamente que isso tem muito mais detalhe no miro mas tem coisas que são incunáveis, não se fala incunáveis, não é aquela coisa que vem do passado a pré-história que você este lá porque é aquela coisa que está tão bem feita que você precisa preservar, porque isso é a transferência de conhecimento, não?  
   
 

### 00:45:36

   
**Thiago Goncalves:** Então é diferente, pô. E a sabe esta outra daqui e bom isto é uma visualização de novo, tá? Mas isto para que era para ilustrar que o que o o código de machine learning que ao final a gente faz machin todo o tempo, mas ao final tem toda a infraestrutura que vai em volta que é muito mais relevante que o próprio código, não? Os repórtes visuais são importantes para que as mensagens fiquem cravadas. Eu entendo, claro, Excel é importante, claro que Excel é importante, mas não estou mando de Excel turma o tempo todo, senão vou perder o tempo da turma. Há, então você que é aqui das reuniões que eh você pode compartilhar isso? Faz com você traz eh é num formato de reunião executiva. Vamos fazer o teste porque eu acho que você vai querer mais detalhe. Mas, mas cuidado com a reunião executiva, porque a reunião executiva me está dando a sensação de ah p\*\*\* é como o Sérgio quando vai preparar para o conselho, mas também tenho que não são executivas e que me faz o meu diagrama, um diagrama de PowerPoint para me ajudar a pensar e a e a e então leio as coisas de um lugar para outro.  
   
 

### 00:46:38

   
**Thiago Goncalves:** Então tampouco pensaria nisso como a vou fazer uma reunião executiva. Não me parece que não não seria o approach. Acho que dentro dos times também vai acontecer isso. Quando você tem uma complexidade grande e você quer repassar um conhecimento com um single message, esse single message se você pode fazer de dois jeitos, com uma narrativa ou com uma imagem. Dois jeitos de não se dá o o conteúdo com um miro de vou mandar um link do Miro e se vira. p\*\*\*\*, aí fodeu. Aí não, aí não estou repassando o conhecimento. Simplifico. E em vez de 20 caixas colocam quatro. Sim. Então, eh, acho que parece muito mecânica, mas a gente precisa entender porque a ideia é que cada vez mais a gente mostra a design de arquitetura. Então, a gente precisa ter um pouco aquilo combinado de como que a gente vai fazer isso. É, e a gente teve um grande duelo de narrativas entre a gente das lideranças de como você gostaria de ver. Sendo me honesto eu fui a favor de ser detalhado porque eu gosto de entrar no detalhe, então vamos abrir e mostrar analógico já tá aí.  
   
 

### 00:47:39

   
**Thiago Goncalves:** Tem princípios de comun, mas tem princípios de comunicação. A teoria da pirâmide de comunicação. Teoria da pirâmide você começa com single message e vai quebrando, vai aprofundando para isso. Não quer dizer que você começa com todo o negócio de embaixo. Pirâmide começa com single message e quebra entre três mensagens. Cada mensagem quebra entre três mensagens. Normal. Isso é válido para sempre. E era o que queria dizer, tipo assim, a gente não demonizar o Miro pelo pelo Miro, mas tipo, eh, chegou num ponto em que a gente precisa ir com mais detalhes que foi preparado naquela apresentação, porque aqui mostrar nesse Mas de novo, eu não quero eu não quero eh demonizar de verdade, não é, não é meu objetivo ao mesmo tempo que tampouco quero demonizar as narrativas, só que que a gente e eu mesmo fui uma pessoa que foi muito vocal em migrar para modelo de narrativas e e às vezes me estou contando com estupidezes onde a gente entra aí. Tá, tá, tá, tá bem complicado. que  
**Ana Lucia:** eh, framework que a gente usa para mod, mas eu entendo que o problema realmente é mais no pensar na apresentação, né?  
   
 

### 00:48:46

   
**Ana Lucia:** user arco, acho que foi muito malado da apresentação. Acho que é porque a maneira como a gente pensou, tinha um desenho ali de arquitetura, as caixinhas e tudo, depois a gente imaginou uma pessoa lendo no computador dela, dava para ler. Aí quando a gente falou, "Ah, não, apresenta já não já não foi pensada E mais de novo.  
**Thiago Goncalves:** um diagrama que a pessoa leia e a vocês também avaliem quanto tempo que uma pessoa demora em entender ela suinha um diagrama sem explicação. Pensem um pouco nisso. Então avaliem isso. É que a narrativa funciona muito bem. A narrativa, um diagrama não é tão simples. E aí um diagrama com 14 caixinhas lá e um testinho é difícil. Foi foi mais o não pensar nisso. Ah não, a gente vai querer projetar. Você quer projetar? Putz, aí aí a gente tava nem usando era o print no doc. Aí eu acho que é se fosse mil, na verdade ia ter sido bom, porque a gente dava zoom ali e tal, então acho que a gente não pensou nisso. Ah, vai ser uma apresentação, então tem que ser formar.  
   
 

### 00:49:43

   
**Thiago Goncalves:** É, mas na realidade é menos sobre o milho e mais o nível. É porque o C4 modas é só uma um framework de como construir e mostrar arquiteturas, né? Sim. Quando a gente traz para essas reuniões, as últimas que a gente teve, que foram boas discussões, a gente acabou trazendo também, acho algo parecido para user account, é que a gente acaba criando um mix entre o primeiro nível da arquitetura do C4 módulos com o segundo nível, que é um nível de o primeiro nível é o contexto do negócio, então são caixinhas mais alto níveis de como as coisas se comunicam. Esse nível me parece que é o ideal para o nível de PowerPoint. O segundo nível, que já é um nível de componentes, que é a gente acaba às vezes fazendo o mix do primeiro com o segundo para entrar nesse nível de detalhe. Eh, e aí a gente acaba trazendo essa versão meio mixada com um nível mais de contexto de negócio, com nível de arquitetura também, né? Mais ou menos porque mais ou menos porque depende muito do objetivo da reunião que que estamos buscando. Então, deixa deixa-me dar o exemplo disso e como eu faria isso e como eu faria, como eu pensaria por se ajuda para vocês, tá?  
   
 

### 00:50:47

   
**Thiago Goncalves:** Se eu vou discutir o person primeira reunião, tá? Ou segunda reunião, meu que já feito aí um trabalho, o o primeiro que eu mostraria seria como o pers no person para baixo, senão como o person interage com o resto de creditas, como estamos pensando, como o person se contextualiza, a gente não viu nada disso, tá? E por que falo disso? Porque e estou acotando o person. O person se relaciona com um empréstimo, se relaciona com um assets, se relaciona, sabe, tem algumas coisinhas e tem as interrações. A gente tem uma reunião no outro préo que a gente escreveu isso. A gente fez essas caixinhas onde mostramos o asset, a agenda, a o person, a unidade familiar. Lembra daquelas coisas? A mim me dá muita pena quando isso falou, quando a gente gera conhecimento e depois perde esse conhecimento. Isso deveria ser o incunável. E a relação do person com o ecossistema acreditas são as caixas que estão por acima do person só é uma caixinha não tem mais do que isso. Uma vez entendido onde eu contextualizo o person e o que não é o person porque são outras caixinhas diferentes.  
   
 

### 00:51:50

   
**Thiago Goncalves:** É como uma arquitetura microsserviços qual é o job deste carinha? E isto está limitado e ele se vai interagir com estes outros carinhos. Aí deo para um nível por embaixo do person que é o person que vai tem. E vocês até que resumiram na fala, não? O person vai ter dados cadastrais, o person vai ter dados de X e depois uma que acho que tem uma divergência, por exemplo, dados de renda, que aí a conversa é legal. Eu falaria, cara, a renda eu não botaria dentro do person, eu tiraria isso e vamos fazer a extração de renda em outro bloquinho que vai estar a par com persona, a par com as vai ser renda. Por quê? Pela relevância da renda. A gente terá uma reunião separada sobre essa renda. Aí dentro dá os cadastrais. Aí vocês podem aí abrir aí as diferentes caixinhas, entendeu? Então você pode ir descendo no nível, mas me parece que são conversas tão relevantes e que te podem mudar tanto o camino que você adopta que merecem o tempo dedicado a botar essas casinhas no slide.  
   
 

### 00:52:45

   
**Thiago Goncalves:** E a mim me aparece achar que talvez tinha essa imagem, mas aí teve um problema. Mas a imagem era justamente isso, porão, uma caixinha. Mas eu tenho achar que  
**Ana Lucia:** é o C4 model, que é o framework que a é muito bom pra gente com os times, etc. Mas acho que a gente tem que fazer uma abstração mesmo do primeiro nível para as apresentações. Eh, tal, talvez é o que você Massa falou, a gente pode trazer o Miro para se a discussão, né, entrar a gente ter onde consultar, mas mesmo primeiro nível acho que é é num detalhe muito técnico que não necessariamente linca com o contexto de negócio que a gente tá trazendo paraa discussão. e pensou sobre  
**Thiago Goncalves:** E o objetivo não é apresentar para mim ou para ou para quem seja, senão é comentar uma discussão para que vocês se identifiquem se tem alguma cagada no approach que estão pegando, sabe? Porque aí a gente tem um pouco mais de contexto noutras coisas e aí a gente traz esse esse negócio, né? Não, não é uma não é um adjetivo apresentação executiva, não é isso. É uma conversa, é uma discussão e aí estamos buscando o melhor suporte para garantir que a sala inteira consiga contribuir.  
   
 

### 00:53:55

   
**Thiago Goncalves:** É, e acho que tem uma diferença grande entre um diagrama que é usado um diagrama para referência do Eu quero saber agora  
**Ana Lucia:** quem  
**Thiago Goncalves:** Sì.  
**Ana Lucia:** fala com quem? Eh, e uma apresentação que você tá tentando em pouco tempo contextualizar várias pessoas para que participem da discussão e e talvez a dificuldade tá sendo que a gente tá tentando usar a mesma solução pros dois. Pode ser. Eu vou fazer uma confissão pública aqui. Eu sou engenheiro de software, mas eu tenho uma uma uma carga extra cognitiva para entender diagramas de caixinhas e caixinhas, porque assim eles não refletem os fluxos de informação e eventualmente que eu tenho vários ouvindo jornadas, já? Então assim, é uma carga extra para você entender às vezes essa caixinha fala com essa, depende dessa, né? Qual que é a relação entre ela? É que às vezes nem tem esse objetivo, nem tem esse objetivo, né? Aí, então, dependendo do contexto, realmente falta algo. Eu acho que a Dan tava fazendo, não sei se eu acho que eu vou mostrar para você, acho que a tava fazendo uma dessa de personnada e aí tipo ontem a gente fez, ah, não, não deu para é diagramas de fluxo é uma coisa, não é o que estamos falando aqui. Aqui estamos falando os contextos, tipo qual é a responsabilidade daquele bloco.  
   
 

### 00:55:12

   
**Ana Lucia:** é a alocação de responsabilidades, é garantir que a gente entende quais são as coisas que têm que ser desenvolvidas. Depois as interações entre elas não estamos eh entrando nesse detalhe que mais eu tinha aqui inovação versus melhoria que não estava nos na lista de princípio. Ah, deixa anotar. né? E a e h e a tinha uma uma boa para eh para esse negócio que sempre ficava. Então não tinha não tem nada a ver com diagramas, mas mas era aquela do transatlântico. Eh, vocês já viram essa? Ah, essa eu já conheço do transatlântico, os barcos e os jetskis, não? E transatlântico, barcos e e e jetskis, não? Ó, normalmente aqui você onde faz as melhorias, aqui onde você faz a aquela maior inovação, não? E e continua pensando que a gente trabalha exatamente igual em fazer melhorias que em fazer a gente foi estudou escrever, mas desabafando aqui.  
**Thiago Goncalves:** Se a gente, se eu te perguntou como a gente faz isto hoje, onde está escrito, não está escrito. Aí a gente toda função de fast track e shots, é, morreu. A gente definiu dois mo shots e aí aí, né? A vida vai mudando, tal, a gente vai segurando.  
   
 

### 00:56:28

   
**Thiago Goncalves:** Mas enfim, não tô, mas lembrando que a gente falou, mochot uma coisa, shot não é a única forma de inovar. Um shots é uma coisa que eu não tenho e que vou estar criando separado, tá? Mas eu tenho a impressão de que essas discussões elas não avançam, não é nem tanto pelo modelo, mas é por questão de priorização mesmo. A gente  
**Ana Lucia:** Acaba é um modelo  
**Thiago Goncalves:** você consegue ver perdendo  
**Ana Lucia:** a gente define, mas a gente não consegue seguir. A gente vai se atropelando com uma sabe o que acontece.  
**Thiago Goncalves:** quando você não sabe como se ofrecer algo, aí fica mais difícil de progressizar, sabe? E fica mais difícil de acotar. que é o que me está acontecendo em a que que bom que é um medio mhot inteiro mas no caso da Rebeca e às vezes é difícil a gente tem que estar alineando todo o tempo em coisas que são para mim muito básicas e que são por falta de framework de trabalho de como ataco essas coisas não de como e como defino as conversei com várias pessoas lá do clube que inclusive que vieram acredit que estão lá eles falam cara a gente pega se a gente vai fazer alguma coisa, a gente monta um time e deixa esse time lá a gente chama J skill Hum. Que não tem muito rocket.  
   
 

### 00:57:35

   
**Thiago Goncalves:** Sim, mas é que isso são isso é um tipo de inovação que a gente faz pouco e que provavelmente vai continuar fazendo pouco, tá? Porque não temos muito para trabalhar no transatlântico. Só que dentro do transatlântico tem um monte de coisas para fazer que são pequenas inovações. Não é break, né? Não é isso. Então eu eu falei isso quando a gente estava fazendo budget. Me preocupa muito mais ter um framework adequado para fazer essas microinovações dentro do do corpo mais o que os mos que os mos e acho que micr comentar, mas fazemos bem se podemos somos world class em fazer isso. Acho que isso é uma ponto sabe e e e realmente estamos escrevendo isso direito para ter garantir que estamos melhor prática, estamos melhorando isso constantemente que estamos feedback loop é certo, estamos metrificando, sabe? processo completo, me parece que temos capacidade de melhoria eh sempre que criamos os adequados. É, é, eu eu só ia falar também, para mim também não é muito claro o que que é o conceito de inovação ou o que que você que eu acho que é um negócio que a gente precisa definir também, o que que a gente tá chamando de inovação, porque para mim a gente faz várias inovações, talvez a gente não é um morto class, mas eh o vários times estão inovando constantemente ali, pensando em algumas coisas, fazendo coisa fora do horário para conseguir dar um jeito de encaixar aquilo e tudo mais.  
   
 

### 00:58:49

   
**Thiago Goncalves:** Mas acho que também tentar escrever o que que significa inovação para acreditas também ajuda a gente a buscar um pouco melhor esse framework. Pode ser, pode ser. Sabe o que eu acho, eu acho que o que a gente pensa em inovação como um novo negócio ou um novo, por exemplo, e onde que a gente erra esse? A gente não coloca esse matriz que o Zanão falou que justamente seria o exemplo de Cel. Eu acho que a maneira que estamos fazendo com Rebet não vai para nenhum lugar. Rebeca não está falando com quem precisa falar para fazer mudanças para poder fazer com a cela. Então ela vai fazer um monte de coisas engrementaris, puxar a base de dados aqui e tal. E mesmo assim esses dois desenvolvedores que estavam trazendo um para ficar dentro de um time em seguros pelo mas estão falando com as pessoas que sabem que precisa fazer para realmente poder começar. Bom, por exemplo, o person, então assim, eh, person seria o Castell talvez seja um dos maiores argumentos para para personando, mas assim, a gente na superfície, não dá para não dá para ignorar o transatlântico e e construir moto foca porque o pai dos pais que Tenho certeza que faz muita inovação dentro do translântico também, mas o que eles fazem, o que eles te falam quando faz o eu meu business e aí eles pegam e jogam um time e desenvolvem.  
   
 

### 01:00:27

   
**Thiago Goncalves:** Isso não aplica gente hoje muito pouco porque mesmo no business de salto e seguros não é no business estamos super alinhados e aí o ponto é como podemos fazer melhores inovação no corpo aí eu estou aí estou tentando atacar mas a Rebeca não tem nada a ver isso não tem nada a ver com isso mata a Rebeca não é a Rebeca o que estou falando que é que não é a Rebeca é que não é iso é a innovação que facemos dentro de autoecity que auto o que que estamos facendo inovación é que temos que mellorar que que non son melorías E que que são inovações, como separamos uma coisa de outra e como criamos os frameworks de monitoramento, de alocação de chimes, de é que tem muitas coisas que são muito incrementais e são coisas que são novas. Quando tem uma coisa nova é o mesmo time, é um time diferente. Alogo o time desde o começo até o final com um orçamento separado ou não aloco, como monitoro essas métricas, como regulo as dependências entre umas coisas e outras? Então aí aí onde tá o orçamento, aí onde tem 300 pessoas orçamentos buckets bem separados que é light e infraelow creation inclusive com super segmentações no valor creation. Então a inovação do core deveria estar no valor creation e tem um developation chama inovação.  
   
 

### 01:01:39

   
**Thiago Goncalves:** Então developation chama tática.  
**Ana Lucia:** Acho que a a parte teórica do orçamento, sim, que eu acho que onde a gente talvez se pergunta é na execução. É tipo assim, será que o time ali realmente, eu não sei nem se isso seria a forma correta, né, mas o time tá conseguindo separar certinho o valor creation, inovação do valor creation tático. Eh, então, total, mas eu acho que é hipótese. Eu não, eu até queria ouvir quem tá mais na linha diferente ali. E separar antes e antes que você fale a mim separar e você pode separar ou não separar, mas o ponto é se o que estou buscando é que a gente execute do melhor jeito possível. Mas tá na minha frente. É, eu acho que tem uma confusão sim do do quando a gente escolhe o bu de inovação, buet creation normal, porque às vezes eles se confundem, às vezes tem uma inovação que tá no tático e tem uma um tático que mais inovação ainda, mas tem um pouco de como na discussão de ontem que a gente tava falando do discover contínuo, de como padronizar essa esse jeito de conhecer os problemas, de botar na est desenvolvimento, acho que tudo se conecta nesse nessa história. Exatamente. De como ter esse plano contínuo de aprender e evoluir.  
   
 

### 01:02:44

   
**Ana Lucia:** Mas deixa uma pergunta específica. Vamos ver o exemplo. Chef Bot de auto que enfim até abrando parênteses nem tá na de referência. Isso é isso é inovação. Como tá sendo feito estado dentro do time ali? Igor maçã. Como que foi? Normalmente como outra iniciativa. Eh, mas separado. Separado com pessoas x trabalhando na Mas as pessoas são pessoas do time do time do contexto. Perfeito. Não. Sim. Não, que está sendo feito, para mim está clarísimo, está sendo feito door jeito posible que a gente, sabe? Temos claro qual é o framework, onde a gente faz esse tipo de coisas, onde eu estou retirando. O que é que é melhorias? Melhorias é tem um fun de conversão, tem uma um botão que não está sendo clicado e então a gente tem que estimular que esse botão se clique, tem que melhorar o coto action, tem que reduzir um campo que está aqui, tem um bug que tem que ser tratado, isso são bugs e melhorias, tá? Isso bem continuista. Isso, cara, é trabalho, trabalho, trabalho. Tem pouca pensamento às vezes que tem que ser feito. Sim. Aí quando a gente fala, não, agora vou a reemplaçar a uma pessoa que está trabalhando com MDO, com um agente que não está trabalhando com MDO.  
   
 

### 01:03:50

   
**Ana Lucia:** Cara, isso é outro bicho, é um contexto completamente diferente. Aí o que que fazemos? Quanto orzamento colocamos? Quais são as persoas? Como se regulan as dependencias, como trifico, quais são os tempos, como defino o proyecto, como quebro un proyecto em pedaciños? E isso são perguntas que os chimes deveriam de forma estándar se fazer para garantir que a execução seja melhor possível. E às vezes dá sensação que não estamos fazendo e que simplemente não estamos deixando levar por mais um projeto que tenho que trabalhar, que às vezes um projeto de mudar um botão de lugar e às vezes é criar algo completamente novo que não tinha eh lá dentro do car. Eh, eu acho que trazendo um exemplo para mim que é um caso de inovação que a gente não apeiou como inovação e aí foi um erro provavelmente de classificação. Eh, e também a gente não atuou de uma maneira tão separada, mas a gente conseguiu priorizar isso, que é a plataforma de IA, por exemplo. Hum. Eh, a gente começou isso antes de muitas empresas estarem começando a falar de plataforma. começamos no final do ano passado, né? Ali, eh, a gente pegou o próprio time de que já cuida da plataforma de MLE, despriorizamos algumas frenas da da plataforma de MLE para conseguir dedicar tempo eh a realizar essa inovação.  
   
 

### 01:05:04

   
**Ana Lucia:** O que tá acontecendo agora e o que começou a acontecer é tudo bem. Agora a gente tem uma plataforma aqui que tá crescendo para caramba e que o negócio tá dependendo muito mais, mas também tem a plataforma de mle que todos os modelos de DS e agora com as discussões de lá sempre desde sempre tava lá e é o mesmo time, as mesmas pessoas estão lendo atenção nas duas coisas e trabalhando evolução, só que com as discussões de preço dinâmico, por exemplo, cada vez mais a plataforma de ML vai ficar mais relevante ainda, então vai começar a ter uma competição em algum momento aqui. Eu acho que a gente não tem mesmo esse framework um pouco bem bem estabelecido do ponto de vista de put, será que agora eu deveria pensar aqui em trazer novas pessoas que vão olhar para esse contexto de maneira mais específica depois que eu conseguir consolidar aquele período de inovação. Eu acho que seguros também é a mesma discussão que a gente tá começando a ter. Então talvez tá no momento da gente parar e pensar um pouco sobre isso, porque tem vários casos com a mesma dor, né? Tem a plataforma de de tem seguros, como que a gente vai manter todo o ecossistema lá?  
**Thiago Goncalves:** a de de chatbot, talvez lá dentro dele. Exatamente. Acho que talvez agora a gente possa pensar um pouco nesses, mas eu acho que a gente do ponto de vista de processo ali, de mapear o que é inovação, eu acho que a gente não faz isso bem ainda, porque eu ainda acho que até tendo receio no time de colocar como inovação e ser despriorizado alguma coisa e colocar como valor creation.  
   
 

### 01:06:23

   
**Thiago Goncalves:** Pode ser certo. É. E aí, tipo, put, se eu colocar como inovação, vai que isso vai ser despriorizado. Deixa eu colocar como um val aqui, é com IRR calculado que aí a coisa não vai correndo uma coisa que me surgiu nessa discussão, tem um ponto também que a gente muito que é como que conscientemente a gente busca trabalhar mais para levar a zero light zone, porque aí libera recurso pra gente trabalhar mais em infra e em valoration. Eu tiro essa conversa é que é quase impossível, né?  
**Ana Lucia:** No lance do you build Runner ali dentro, a gente tem que detalhar, eu acho que primeiro a gente precisa equalizar o formato de trabalho de sustentação dos times. A gente tem alguns modelos que os times aplicam, mas a gente precisa equalizar e a gente tem que em conjunto produto e engenharia ter como meta baixar o Kip Daylight Zone e conseguir classificar direito também no dia a dia e fazer escolhas de de CEX que vão reduzir o que vão ser investimentos pro futuro. Tem que tem super pouco, tem times que chega a 50% quase. Não, a 15,  
**Thiago Goncalves:** e ten bags e ten que outras coisas Tem bug, tem técnico, tem um par, tem que parar para  
   
 

### 01:07:38

   
**Ana Lucia:** mas a gente também tem é que tipoante  
**Thiago Goncalves:** o jeito de baixar o que é deixar o devido técnico e f\*\*\*-se oito técnico. Isso não tem como nem acontecer, mas a gente tem uma classificação interessant  
**Ana Lucia:** que é o tempo que é consumido pelos times por falta de feature às vezes pro time operacional executar algumas coisas. Isso são coisas que a gente consegue levantar melhoria. Bem legal, bem legal  
**Thiago Goncalves:** de clientes empatadados, com certeza a gente gasta  
**Ana Lucia:** com que não deveria. Talvez porque se eu tenho um bug que tá que tem um cliente impactado versus um bug que tem 1 milhão de clientes impactados, você deveria focar neles. Talvez a gente aquele posse, tá? Não sei se é isso. Talvez a gente foque nos dois e tá gastando um recurso que não deveria. É mim sem um framework. Claro, a gente faz obviamente o um pensamento do que acontece, mas existe um frame, tipo, como é que eu meço o impacto para decidir? É uma coisa muito mais orgânica. Minut, não trazendo mais uma vez o mesmo martelo, mas Dora MTTR incidentes, é muito importante o processo porque é o tipo de métrica que é impactada por isso. É, e concent deveria ter uma meta assim, qual o cap que eu preciso ter para poder reduzir? Lá no passado a gente tentou fazer isso lá com o Bernardini.  
**Thiago Goncalves:** e tentar ter um prox de saber quantos clientes eramados por por bugs e coisas do tipo. Foi algo que na época a gente não conseguiu mensurar muito bem, mas talvez agora a gente tá um pouco mais maduro.  
   
 

### A transcrição foi encerrada após 01:09:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr