# **ð Observações**  

 out. 22, 2026

## **Enriquecimento de Dados - Case Assets e CarBigData**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Enriquecimento de Dados - Case Assets e CarBigData](https://calendar.google.com/calendar/event?eid=MmhyMGhiMGJja2NlMm4wbmtlc3J2cWtscTQgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?usp=drive_web&tab=t.mwdtl4ozw3pj) 

  
  

### **Resumo**

Reunião de arquitetura discutiu centralização de dados, integração de fornecedores e propriedade de domínios.  
  
**Gestao de dados externos**  
Eduardo Costa apresentou cenários para integrar dados de veículos via API e bases offline. A centralização em hub enfrentou desafios históricos de escopo e governança.  
  
**Modelos arquiteturais discutidos**  
Aurelio Saraiva e Renato Zannon defenderam centralização para governança. Ana Lucia e Thiago Goncalves apoiaram autonomia por domínios de aplicação.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Estratégia arquitetural para integração de dados externos** O grupo debateu modelos de integração de dados externos e acordou que Eduardo Costa elaborará uma proposta arquitetural híbrida, unindo ponto de acesso centralizado e autonomia por domínio, para validação posterior.

  

## **Alinhada**

  - **Mapeamento prévio de domínios e responsabilidades** Os participantes alinharam desvincular a estrutura de times dos domínios da empresa em um primeiro momento para mapear as responsabilidades e ownerships antes de definir o modelo organizacional.

  
  

### **Próximas etapas**

  - \[O grupo\] Definir padrão de dados: Definir o padrão arquitetural para a centralização e integração de dados externos. Avaliar os cenários propostos para padronizar o acesso aos dados de fornecedores como o CarBigData e outros.
  - \[Eduardo Costa\] Proposta arquitetura: Desenvolver uma proposta técnica de arquitetura de dados que integre os modelos A e B para garantir autonomia aos times e centralização do acesso. Validar a proposta com os demais membros após a elaboração.
  - \[Thiago Goncalves\] Agendar reunião: Marcar uma reunião com Igor e Renato Zannon para alinhar visões sobre a estrutura de times e operações até segunda-feira.
  - \[O grupo\] Preparar proposta: Montar uma proposta estruturada sobre divisão de responsabilidades e times para apresentar ao Ricardo. O grupo deve realizar uma reunião interna na terça-feira para consolidar a visão antes da apresentação.

  
  

### **Detalhes**

**Fluxo de acionamento e incidentes da SISOPEN**: Rodrigo Silva De Carvalho questionou o fluxo de acionamento para a equipagem da SISOPEN em casos de incidente. Ana Lucia esclareceu que o procedimento combinado consistia em abrir chamado no Mantes e ligar no celular, processo que deveria estar sob a responsabilidade da equipe liderada por Leandro Razia. A conversa abordou incidentes recentes ocorridos na terça-feira e problemas associados à migração de admin para servicing que afetaram o banco de dados MDB, com Eduardo Costa relatando que a recuperação estava em andamento ([00:00:11](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.3v72j5e3l1tw)).

-----

**Contextualização de dados externos em ambientes transacionais e analíticos**: Eduardo Costa apresentou um caso envolvendo dados de asset e o fornecedor CarBigData para ilustrar a gestão de dados externos, dividindo-a nos contextos transacional e analítico offline. No contexto transacional, existe um ADR recente determinando que integrações com parceiros sejam feitas via API com padrões de adapters ([00:05:44](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.dfg8nfj9nljz)). No analítico offline, bases compostas por dezenas de milhares de registros de fornecedores precisam estar acessíveis para suporte à tomada de decisões, havendo dores estruturais em ambas as frentes de coleta de birôs ([00:06:57](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.oz8e4royqujo)).

-----

**Distinções conceituais sobre ingestão em lote e consultas transacionais**: Thiago Goncalves ponderou que a ingestão em lote não implica necessariamente um dado estritamente analítico, uma vez que o uso final pode ocorrer no lado transacional, sugerindo uma redefinição para dados em lote versus dados consultados um a um ([00:08:03](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.nt07oknghqyv)). Eduardo Costa complementou abordando o uso do motor de regras Crio para consultar birôs de crédito e fraude, destacando que, apesar da entrega do Crio, a Creditas carece de um padrão consolidado para persistir e reaproveitar os dados coletados, embora a plataforma de decisão armazene os retornos do motor ([00:09:23](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.qbxdf79qpvz3)).

-----

**Fragmentação no armazenamento de dados externos e falhas de centralização**: Eduardo Costa apontou que as tentativas de centralização via RDA (Risk Data Analysis) têm falhado, resultando em dados dispersos em bases isoladas, como o componente ZAPI para dados de veículos integrados a garantias, o fornecedor Enfoque, o processo mensal de base de veículos FIP e Molicar no external data, vistorias de veículos e o componente trust ([00:10:43](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.x4s55fxrudyh)). Para evitar acessos diretos das unidades de negócio (BU) aos fornecedores, a evolução do componente asset busca abstrair o acesso a débitos e restrições de veículos, enquanto tentativas anteriores como o external data e o Alexandria foram descontinuadas ou reduzidas ([00:13:03](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.ikx88aghsouj)).

-----

**Novos requisitos e casos de uso com o fornecedor CarBigData**: Eduardo Costa introduziu o fornecedor CarBigData como uma nova fonte de dados de veículos, destacando dois casos de uso principais: um transacional, exigido para gerar dossiês e laudos em operações de top via integração por API, e um offline para gestão de portfólio e análise antecipada de garantias ([00:15:14](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.96mu27uadcs7)). Ana Lucia complementou que a CarBigData fornece dados de fotos e registros de trânsito em pedágios, atendendo fluxos de originação, pós-originação e a equipe de retomada para validação de localização de veículos ([00:16:28](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.oebsvd8zthp4)).

-----

**Processamento em lote offline e automação de decisões de portfólio**: Eduardo Maçan ponderou que validações em lote para status de itens pendentes de retomada não podem ser serializadas em chamadas massivas de API, exigindo acesso a uma base local ([00:17:43](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.e6r25ctccfe6)). Eduardo Costa definiu o conceito offline como dados já internalizados na Creditas por ingestão em lote ou histórico acumulado, formando um cache local pré-carregado que antecede chamadas quentes de API ([00:19:06](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.lr0hh8rrfw91)). Ana Lucia ressaltou que a equipe de portfólio está construindo um motor de decisão para automatizar regras em vez de depender de análises manuais, alinhando-se ao ponto de Thiago Goncalves sobre a redução de dependências manuais do analítico ([00:20:11](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.lsls7q1buch4)).

-----

**Avaliação de modelos arquiteturais para centralização de dados externos**: Aurelio Saraiva questionou se a nova proposta assemelha-se ao modelo do Alexandria e indagou sobre a persistência de dados estruturados versus dados não estruturados em JSON bruto ([00:22:31](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.p49r2rjouxmt)). Eduardo Costa apresentou três modelos arquiteturais: o Cenário A (centralização via RDA onde tudo passa por um único componente, gerando riscos de gargalo ou armazenamento de JSON não estruturado), o Cenário B (integrações distribuídas nos domínios com dados estruturados, porém com gestão de data lake complexa), e um modelo híbrido ([00:23:54](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.v2r0wc1j4rdw)).

-----

**Debate sobre a centralização do Hub e abstração de fornecedores**: Renato Zannon defendeu o modelo centralizado (Cenário A) para evitar a duplicação de mecanismos de circuit breaker, logging e controle de cotas, questionando se falhas anteriores decorreram de falta de disciplina ou de engenharia insuficiente ([00:27:22](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.fljkox1f96s)). Eduardo Maçan ponderou que os cenários B ou C podem ser preferíveis devido à dificuldade histórica de estabelecer um único proprietário (owner) e uma padronização que atenda a todos os domínios ([00:28:41](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.qssynb750kmi)). Aurelio Saraiva corroborou a opção centralizada citando ganhos em governança, rastreabilidade e rateio, apontando que falhas no Alexandria ocorreram por falta de imposição de padrões como fonte única da verdade e pelo vazamento de dados brutos não estruturados ([00:31:08](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.79e8y59nkgoq)).

-----

**Desafios de engenharia e autonomia nos contratos de API**: Renato Zannon sugeriu que exigir camadas de abstração complexas (ACLs) no hub central pode elevar a resistência das equipes, propondo dois níveis de API (uma resposta bruta operacional e uma refinada opcional) ([00:33:23](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.omdalbs67ts)). Aurelio Saraiva argumentou que a criação de pull requests para definir contratos fixos de dados essenciais é viável, desde que haja padronização na nomenclatura por fornecedor, a exemplo de consultas ao Serasa ([00:34:40](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.itqetxpj7t3l)). Thiago Goncalves expressou inclinação pelo Cenário B focado em domínios de aplicação e dados, questionando a atribuição de propriedade (ownership) no Cenário A ([00:36:25](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.3oj5w1235f9i)).

-----

**Responsabilidade de domínio versus centralização de plataforma**: Ana Lucia defendeu o modelo B, sustentando que a centralização em um único sistema falhou no passado devido à sobrecarga de responsabilidades sobre múltiplos domínios em uma única equipe. Defendeu que a equipe responsável por um domínio específico (como asset ou person) deve possuir autonomia e gestão sobre os dados cadastrais, enriquecidos e calculados correspondentes, utilizando uma biblioteca distribuída para padronizar conexões externas em vez de depender de um sistema monolítico central ([00:38:54](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.kw3bjkjjdgce)). Adicionalmente, pontuou que o Alexandria nunca resolveu dados offline, sendo esta uma premissa introduzida no RDA ([00:40:27](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.mil8l4in4370)).

-----

**Definição de padrões de engenharia independentes da estrutura de pessoal**: Aurelio Saraiva argumentou que o fracasso do Alexandria decorreu de desorganização da engenharia e ausência de imposição de padrões, afirmando que decisões arquiteturais não devem ser ditadas por estruturas de equipes transitórias, sendo viável o uso de monorepositórios centralizados sob a tutela de donos de domínio ([00:42:37](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.th9qqgxw1x05)). Rodrigo Silva De Carvalho ponderou que o desenho da solução técnica deve ponderar o planejamento da estrutura de times futura para assegurar a sustentabilidade da manutenção ([00:46:07](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.odhotmiinap3)). Aurelio Saraiva reiterou que a arquitetura deve operar de forma independente das flutuações organizacionais de pessoal ([00:47:15](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.nhqkao6byyno)).

-----

**Convergência para solução híbrida e próximos passos**: Thiago Goncalves sintetizou um consenso sobre a necessidade de manter uma camada de abstração com proprietários (owners) definidos para cada informação, citando o exemplo de dados de fundos geridos pela equipe de Ana Lucia ([00:50:44](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.ldt8mtgq7bi2)). Aurelio Saraiva e Renato Zannon concordaram que a unidade de propriedade pode coexistir com um serviço centralizado ou monorepositório de ownership modular ([00:54:16](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.yic71m85b6w)). Eduardo Costa encerrou comprometendo-se a elaborar uma proposta integrando ambas as abordagens, evoluindo o RDA como uma plataforma que ofereça autonomia aos times para configurar integrações e modelar dados por domínios, simplificando também o consumo pelo lado analítico ([00:56:41](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.mjfdgzksmi2a)).

-----

**Análise de Dados e Estrutura Offline**: Eduardo Costa levantou o problema de que a frente de gestão de portfólio carece de uma estrutura adequada para acessar dados no mundo analítico, ficando atrasada na estruturação de bases para análises offline. Thiago Goncalves argumentou que reduzir a quantidade de passos na informação diminui as regras analíticas e gera efeitos colaterais positivos. Eduardo Costa ponderou que juntar ideias (caminho A mais B) pode trazer melhores resultados, mas exige maior esforço de curto prazo, enquanto a opção B foca em alinhamento e padronização, e a opção A carece de evolução. O consenso estabelecido foi de que Eduardo Costa revisará a transcrição e estudará soluções para priorizar a facilidade de análise offline ([00:59:26](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.j3xy1t9wjih4)).

-----

**Ownership e Manutenção de Aplicações para 2027**: Aurelio Saraiva apontou um problema estrutural referente à delegação de aplicações e integrações para 2027 a um time de catálogo (Cataló), gerando desorganização sobre o ownership, respostas a incidentes e monitoramento ([01:00:39](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.nrboy5nn9y6d)). Ana Lucia concordou com a complexidade e destacou que rejeitar totalmente o catálogo ou retornar ao modelo produtizado são abordagens improdutivas, sendo necessário encontrar um equilíbrio para manter aplicações, definir donos claros e distribuir desenvolvedores em projetos estratégicos ([01:01:44](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.jfhpa07l8x4o)). Thiago Goncalves sugeriu desvincular o catálogo da operação diária, nos moldes do que foi feito com o KLOC, para reduzir sobrecargas ([01:02:43](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.cyp4se8y8nwr)). O consenso foi de que o grupo precisa elaborar uma proposta equilibrada para apresentação posterior a Ricardo ([01:01:44](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.jfhpa07l8x4o)).

-----

**Alinhamento de Domínios e Próximos Passos Estruturais**: Ana Lucia alertou sobre divergências em relação às diretrizes superiores, recomendando que Thiago Goncalves converse com Igor e Zan para alinhar o ritmo antes de unificar com o restante do grupo composto por Ana Lucia, Aurélio e Eduardo Maçan ([01:03:49](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.e5sf957etu60)). Eduardo Maçan e Thiago Goncalves defenderam a realização de engenharia reversa estrutural, mapeando primeiro os domínios e responsabilidades dentro da Creditas para depois encaixá-los na estrutura corporativa, evitando criar soluções que reflitam falhas organizacionais ([01:04:37](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.zhkcjax5tmts)). Como encaminhamento, Thiago Goncalves organizará uma reunião com Igor e Zan até o dia seguinte ou na segunda-feira, seguida por uma reunião interna da equipe na semana seguinte para consolidar a proposta que será apresentada a Ricardo na terça-feira ([01:03:49](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.e5sf957etu60)) ([01:05:30](https://docs.google.com/document/d/1QTha2cgetmBLTIRs0oAK09eTe8bAm3NXuIXKZK4Ru_E/edit?ouid=108913238464406425154#heading=h.cr1nnxqu2oeu)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=_e9nnlg8jnrLjOX5ZV-zDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 22, 2026

## **Enriquecimento de Dados - Case Assets e CarBigData - Transcrição**

### **00:00:11**

  

**Rodrigo Silva De Carvalho:** Olá,

**Ana Lucia:** M.

**Rodrigo Silva De Carvalho:** fluxo de acionamento pro pessoal da SISOPEN. Em caso de incidente, é WhatsApp?

**Ana Lucia:** Uhum.

**Rodrigo Silva De Carvalho:** É SLG, o que que é?

**Ana Lucia:** O combinado com eles naquela reunião foi abrir o chamado no Mantes e ligar ligar no celular mesmo. Mas em teoria esse processo deveria já tá lá com o time do Leandro Razia.

**Rodrigo Silva De Carvalho:** É o que eu tô tentando entender aqui. Eu acho que o Gus que eles marcam aqui, o arroba é do time do Leandro.

**Ana Lucia:** Tá fora de novo. Deu problema de novo.

**Rodrigo Silva De Carvalho:** Tem um bop aberto. Teve um terça, né, à tarde e tem um agora.

**Ana Lucia:** Tiveram dois na terça.

**Rodrigo Silva De Carvalho:** Eu vim na terça

**Ana Lucia:** Terça ou segunda. É, acho que foi.

**Rodrigo Silva De Carvalho:** tarde.

**Ana Lucia:** Cam dois no mesmo dia

**Eduardo Costa:** Tô recuperando.

**Ana Lucia:** e eu não sei se o pessoal se foi fogo amigo, eu não sei se foi a migração ali de admin para servicing que deu problema do MDB,

  
  

### **00:01:46**

  

**Aurelio Saraiva:** Oi, pessoal,

**Rodrigo Silva De Carvalho:** A galera tá lá na Ei,

**Ana Lucia:** né? Eu ainda comentei ontem que deixar bem alinhado ali, eles falaram que o Arley tava acompanhando e tal.

**Rodrigo Silva De Carvalho:** não é para ter, né? O volume migrado nem foi muito.

**Ana Lucia:** Foram 10.000.

**Rodrigo Silva De Carvalho:** É, não é muito

**Ana Lucia:** Falta só usar no YouTu eles tinham confirmado. Vou esperar um minutinho e a gente começa, tá pessoal?

**Eduardo Maçan:** Beleza.

**Renato Zannon:** Yeah.

**Ana Lucia:** Zanon ainda tá no escritório.

**Eduardo Maçan:** Ja.

**Ana Lucia:** Zan mudança é complicado. Zan.

**Renato Zannon:** nem te digam como é que tá a casa lá que estão montando os móveis ainda.

**Ana Lucia:** Nossa,

**Renato Zannon:** É,

**Ana Lucia:** aquela poeira fina de quando tá cortando o móvel,

**Renato Zannon:** nossa,

**Ana Lucia:** fica aquela delícia.

**Renato Zannon:** exatamente,

**Ana Lucia:** Ah.

**Renato Zannon:** exatamente. Já era para ter terminado, mas aí vai. Não terminou ainda. A a Ana tá muito feliz. Eh, isso eu te digo. Tá bem feliz.

  
  

### **00:03:51**

  

**Aurelio Saraiva:** A boa notícia é que nunca termina, tá? Assim, sempre surge alguma coisa nova para fazer.

**Renato Zannon:** É exatamente isso. E por algum motivo eles não conseguem fazer todos os cortes. Já tá cortado assim. Não, aqui tem que cortar, tem um risquinho. Ah, não, pede para cortar amanhã, porque aí você limpa hoje, aí amanhã sujou de novo. Fazer assim.

**Ana Lucia:** É isso aí. Você pega dicas com o Thiago que acabou de terminar a casa dele. Olha a parede de tijolos dele. Vocês estão a gente tá precisando de uns livros, Thiago.Tá muito vazio.

**Thiago Goncalves:** Eu não tive tempo ainda de abrir as caixas de livro aqui e coisas do escritório,

**Renato Zannon:** 3

**Thiago Goncalves:** então. E nunca termina mesmo, tá?

**Ana Lucia:** Não termina, gente. E depois da mudança,

**Renato Zannon:** fico feliz sem saber.

**Ana Lucia:** dá uns três, 4 anos, você encontra a caixa em algum canto que você tinha esquecido de coisa que você tinha que guardar. E sabe, é assim.

  
  

### **00:04:42**

  

**Aurelio Saraiva:** Ah, isso é só para quem tem uma casa muito grande, né, Anal? Que assim, com muitas coisas, né, que aí você consegue se perder dentro de casa e não achar uma caixa que você esqueceu, né?

**Ana Lucia:** ou fazer que nem eu, né? Eu acho que eu passei 2 anos e meio com uma caixa do lado da minha mesa de trabalho, ignorando ela completamente. Até que um dia eu não, tá bom, vou criar vergonha na cara e vou esvazer essa caixa aqui.

**Renato Zannon:** Aconteceu.

**Ana Lucia:** Eh,

**Renato Zannon:** Aconteceu comigo.

**Ana Lucia:** mas vamos lá, gente. Por que que eu puxei essa conversa? Puxei essa conversa aqui meio no estilo steiring coming, que o Masso tava puxando com a gente para trazer um tema que eu acho que seria importante a gente como grupo começar. a realmente definir um padrão, tá? E aí eu tô pegando aqui um case recente que a gente vai ter que fazer para ser o case dessa discussão. Quer falar, Edu?

**Eduardo Costa:** Eu montei uma apresentação para

**Ana Lucia:** Ah, o Edu é muito organizado.

  
  

### **00:05:44**

  

**Aurelio Saraiva:** Ah.

**Ana Lucia:** Pode, eu vou ficar quieta, Edu. Tá bom. Cala minha boca. Yeah.

**Eduardo Costa:** fala um pouco do problema. Esse caso dos dados de asset e o fornecedor CarBigDataé um exemplo, mas acho que isso já acontece e vai acontecer para outros eh montejo de manhã, mas acho que vai ser bom. Acho que dá para eu apresentar aqui, é coisa rápida, uns 10 minutos, mas vai trazer bastante contexto pra gente discutir em seguida. Eh, então assim, quando a gente fala de ter um dado externo, eh, a gente pode pensar de cara que existem dois contextos, né? Eu tenho o contexto transacional e o contexto analítico offline. No contexto transacional, a gente tem evoluído algumas padronizações, mas pensando muito em como deve ser construído esse sistema. Eh, a gente a gente tem um ADR recente que a gente só estabelece se quando eu quero construir uma integração com um parceiro, construir via AP PI, o que que eu tenho que considerar para construir um sistema novo, eh, colocar essa integração dentro de um sistema já existente, que aí são os padrões que a gente chama ali de adapter CL.

  
  

### **00:06:57**

  

**Eduardo Costa:** Mas isso aqui é só em relação ao padrão de desenvolvimento. Ele ainda não resolve a parte dos dados, que é onde a gente vai abordar mais. E por um outro lado, existe ali a parte mais do analítico offline, que imagine que é exatamente o caso desse CarBigDataque eu vou explicar, mas a gente tem uma base inteira, né? uma base aí com dezenas de milhares de registros que vem a partir de um fornecedor, seja de uma vez ou é algo que a gente vai coletando aos poucos, não sei, isso precisa estar disponível em algum lugar, tanto para que a gente tome uma decisão olhando para isso, use de alguma forma. Então, hoje a gente tem lá algumas estruturas de flash tables que a gente usa lá nos motores do crio,

**Eduardo Maçan:** Yeah.

**Eduardo Costa:** mas eh eu acho que tem uma dor aqui nos dois lados, tá? no transacional e no analítico em relação a quando a gente fala de um dado externo que a gente coleta ali num seja um birô integração, onde que isso deve ficar aí? Eh, aí vamos já vamos falando.

  
  

### **00:08:03**

  

**Thiago Goncalves:** já posso atrapalhar você, Du.

**Eduardo Costa:** Vou te falar.

**Thiago Goncalves:** Eh, eu não sei se as definições estão adequadas, na minha visão, tá? Eh, porque na realidade, embora seja uma ingestão em lote, não necessariamente esse é um dado analítico. Eh,

**Eduardo Costa:** M.

**Thiago Goncalves:** no final ele vai ser utilizado principalmente do lado do lado transacional, né? Sei lá, um analítico para mim é muito algo que vai ser utilizado só do lado analítico, sei lá, ingestão da dados da segment para dentro do nosso ambiente que vai ser utilizado para estudo de campanhas que a galera analítica faz, sabe? Então, na minha percepção, me parece que o que a gente tá falando são dados eh em lotes ou dados eh dados que não são em lotes, consulta um a um, que a gente vai utilizar do lado transacional. Yeah.

**Eduardo Maçan:** M.

**Eduardo Costa:** Так.

**Thiago Goncalves:** Mas mais para perfumaria, talvez aí para discussão.

**Eduardo Costa:** Tá beleza. Eh, bom, aí trazendo assim, hoje a gente tem um cenário que acontece muito, que a gente tem usado muito o motor de regras, que no caso é o crio, para ser a ferramenta onde a gente consulta e coleta os dados de birôs,

  
  

### **00:09:23**

  

**Eduardo Maçan:** Так.

**Eduardo Costa:** birô de crédito, de fraude e tudo mais. Então, eh, hoje, como crio, como plataforma, ele já entrega isso pra gente, a gente tem adotado isso nos últimos anos, né, de só habilitar integração. Só que mesmo a partir de uma coleta do crio, hoje a gente não tem um padrão assim bem estabelecido sobre como esse dado que o CRIO coletou, eu consigo trazer ele aqui para Creditas e ele tá persistindo de uma forma com que eu consiga reaproveitar. a gente tem algumas formas. Então, hoje a gente tem a plataforma de decisão, que é a partir dela que a gente aciona o crio como motor e pode no futuro acionar outros. E hoje a própria plataforma de decisão, ela já armazena todos os dados que o motor, no caso do crio, retorna e então ele já vira meio que uma fonte de dados. Inclusive a gente tem produtos de dados que foram construídos até recentes, tem um para Decisionn, que é um produto de dados olhando para a plataforma de decisão. Além disso, no passado a gente construiu o componente do RDA que o objetivo dele era de fato ser um centralizador de dados externos, né?

  
  

### **00:10:43**

  

**Eduardo Costa:** Eh, mas assim, sendo bem sincero, a gente começou a fazer isso. Hoje ele tem alguns contextos dentro dele, ele tem crio, ele tem campanhas de pré-aprovação, ele tem alguns fornecedores, tem um de Open Finance lá que é Belvo, mas a gente vem falhando na execução dessa ideia de centralizar, porque tem muito dado eh externo que a gente não tá passando pelo RDA e não tá chegando nele. Então, hoje é muito comum, dado que o crio coletou, eh, às vezes ele não retornou, a gente não tem como, e ou a gente, ou ele foi retornado e ele ficou em um lugar ou no outro. Então, eh, já tá acontecendo um pouco disso de isso não tá centralizado. Eh, vamos lá. Então, por exemplo, eu vou trazer alguns exemplos e todos, a maioria deles são ligados ao contexto de veículo. Hoje a gente tem o fornecedor da ZPEI, que a gente consegue consultar dados por fora do crimo, só que esse dado hoje ele é coletado e salvo em uma base própria. Existe lá um um coletor da ZAPI que ele se integra com componente de que é a garantia, e fica armazenado.

  
  

### **00:11:56**

  

**Eduardo Costa:** Ali a gente tem o outro fornecedor que é enfocado.

**Aurelio Saraiva:** M.

**Eduardo Costa:** que a gente também consegue coletar esse dado por fora do crio e ele fica numa base própria. Existe um componente antigo que é o external data, que a gente tem um processo mensal que a gente coleta toda a base de veículos da FIP, da Moricar e fica na base do external data. E depois tem outros exemplos ali. A gente tem vistoria de veículos que tem uma base própria. O próprio componente de trust acaba virando uma base ali em relação a aos aos aos às operações. E o RDA, como eu disse, ele tem alguns contextos, ele ele armazena alguns dados que o Crio como motor processou. Ele tem um conceito de campanhas de pré-aprovação e ele tem open finance. Mas isso tá tudo um pouco dividido, né? Quando a gente fala ali no offline, aí eu acho que tem essa dificuldade também, né? Porque como a gente tem várias bases de dados com os dados separados, eu entendo que é difícil a gente ter um caminho aonde tudo isso tá centralizado, sabe?

  
  

### **00:13:03**

  

**Eduardo Costa:** Hoje é muito pontual, assim, vários desses dados não às vezes eles não estão disponíveis porque não tem uma réplica. Eh, e também a gente não desenhou um padrão, né? o RDA, quando a gente pensou lá atrás, a gente pensou em ter uma réplica onde isso ficasse acessível por lá. Só que como esses vários outros dados e componentes não estão interagindo com o RDA, meio que a gente não tem isso disponível no offline. Ali, por exemplo, essa base de veículos da FIP Molicar, eh, já teve mais de uma vez que eu tava conversando com o time de crédito e eles falavam que a gente não tem esse dado já disponível ali, porque a gente quer fazer uma análise histórica para algum modelo e tudo mais e aí teria que abrir uma réplica desse banco, tal, e aí não eh acabou nem avançando muito esse assunto. Eh, bom, aí, por exemplo, uma coisa que a gente tem tem feito ultimamente, eh, fazer com que a BU não tenha que conhecer os fornecedores de forma direta, ter alguma abstração, algum componente de plataforma no meio.

  
  

### **00:14:12**

  

**Eduardo Costa:** Então, a gente, por exemplo, tem evoluído o componente de asset para se eu, como BU, eu quero eh ter acesso a débitos, restrições, qualquer outro dado de um veículo, eu peço paraet e ele tem que se virar, né? Então, o Jacet ele já tem uma capacidade de eh acessar as API, acessar enfocar, talvez no futuro acessar a base fria, que talvez é o caso da da Carbig Data, que eles eles têm o modelo de API, tem o modelo de base offline, mas é interessante seguir nesse caminho de ter uma abstração, né? E aí, mas aí a gente precisa resolver a centralização desses dados. Quando a gente fala de centralizar dado a partir de sistemas, não é um assunto novo de critas. Dá para dizer que pelo menos é a terceira vez que a gente tenta fazer isso. O external dat ele foi construído lá no começo e lá no começo ele tinha um monte de integração, ele ia no Será, ia no Bassem. Hoje não tem mais nada, ele só faz atualização mensal da base de veículos FIP Molicar.

  
  

### **00:15:14**

  

**Eduardo Costa:** O Alexandria, ele foi construído depois com o mesmo objetivo, então ele era uma central e aí para vários birôs, integrações. Eh, a gente, por coincidência dessa agenda, né, a gente eh basicamente desligou o uso dele nessa semana, então a gente realmente tá depreciando. E como eu falei, o RDA foi algo que a gente pensou, mas a gente está falhando na execução, porque tem muito dado que a gente tá coletando e passando e não tá centralizando nele. Aí esse assunto, né, que a gente tava conversando e Ana Lu, eh, sugeriu a gente trazer como assunto. Eh, a gente tem um novo fornecedor que é a car Big Data, que ela consegue prover pra gente uma série de dados em relação a eh veículos. E a gente tem imaginado alguns casos de uso que a gente quer fazer sobre isso. Então, um caso de uso no transacional é um caso aonde numa operação de top, por algumas questões ali sobre tipos de tarifa que eu posso cobrar, eu tenho que gerar um dossiê e nesse dossiê que é um laudo, eu preciso inserir informações e hoje parte dessas informações eu vou precisar obter nesse parceiro da Carbig Data.

  
  

### **00:16:28**

  

**Eduardo Costa:** Então é o contexto transacional, porque para um contrato que eu finalizo, eu tenho que lá gerar isso e talvez integrar com a CarBigDatavia PI. Só que de um outro lado eu posso ter o uso offline dessa base, porque esse fornecedor ele pode fornecer a base como um todo pra gente e aí a gente atualizaria essa base de tempos em tempos. nas discussões que a gente tem feito sobre gestão de portfólio, esse poderia ser um caso de uso. Eu quero gerir o meu portfólio, eu quero olhar para todas as minhas garantias, talvez já de forma antecipada saber se essa garantia, esse veículo, ele tá em circulação, se ele tem alguma pendência, se a gente tem fotos dele já numa base para tomar uma decisão. Então aqui é o que a gente tá vivendo nesse momento, sabe, de cenários que tão batendo na porta e a gente vai precisar usar dados desse fornecedor. Opa, pode falar. Yeah.

**Ana Lucia:** Não é só para compartilhar com o grupo. Não sei se todo mundo sabe sobre a Carbig Data. A a Carbig Data, ela tem informação de foto de por onde o veículo tá passando, se passou em pedágio, se não passou.

  
  

### **00:17:43**

  

**Ana Lucia:** Eh, muitas coisas que são pertinentes tanto pros fluxos de originação quanto pros fluxos de pós-originação e até de retomada. uma área que quer muito acessar, começar já a acessar os dados do CarBigDatapessoal de retomada. para entender se o veículo tá onde ele tinha alegado que tava uma série de coisas, tá?

**Eduardo Maçan:** Tô. Eh, e assim, uma boa parte desses cases meio que dependem da gente ter acesso a essa base local, né? Tipo, se a gente for fazer para para fazer uma eh sei lá, uma validação em lote de todo mundo que tá pendente de retomada para ver o status, etc., não é o tipo de coisa que a gente serializaria em um monte de chamadas de API para fazer esse tipo de coisa.

**Eduardo Costa:** Sim.

**Eduardo Maçan:** meio que a gente,

**Eduardo Costa:** É,

**Eduardo Maçan:** desculpa, é, mas meio que a gente tá construindo, a gente também tá construindo uma solução ao redor também dessa necessidade desses dados todos aqui, certo?

**Eduardo Costa:** é, é isso mesmo. É, a gente tem cenários que o transacional é simples porque é API, eu bato lá e pego e processo, mas tem surgido muitas conversas que a gente vai avançar nessa análise em lote offline, né?

  
  

### **00:19:06**

  

**Eduardo Costa:** E acho que quando a gente fala da lá da gestão de portfólio vai acontecer muito disso. A gente vai precisar ter todos esses dados bem definidos do lugar, digamos assim, para que a gente consiga, sei lá, eu vou pegar 100.000 1 contratos e aí eu quero analisar todos eles. Alguma coisa nesse sentido.

**Thiago Goncalves:** Ah, tá. Eu acho que acho que você diferenciou aí a minha minha dúvida, minha pergunta se esses dados já estariam aqui. Aí a gente, por exemplo, faria uma ingestão disso pro analítico e aí a partir do analítico o pessoal analisa, ou sen não é uma busca em lote mesmo na CarBigDatajá para fazer análise, como tiver que fazer aí.

**Eduardo Costa:** É, quando tô usando aqui o termo offline, é um dado que já tá na Creditas.

**Thiago Goncalves:** Ah, tá.

**Eduardo Costa:** Eh, talvez ou teve uma ingestão de lote ou a gente foi coletando ao longo do ano e aí gerou uma base. E aí o transacional é aquela chamada de API ali para um caso.

**Eduardo Maçan:** É, porque meio que a gente teria um praticamente um cash local que pré-carregado a partir dos dados da CarBigDatae o que a gente precisasse que não tivesse ali.

  
  

### **00:20:11**

  

**Eduardo Maçan:** Ali a gente faria chamadas de API quentes.

**Eduardo Costa:** É. E aí daria até para pensar num conceito de funil, né? O que é mais barato, eu eu uso dado offline para já fazer um filtro e depois quando precisar fazer uma chamada ali online na PI aí é uma etapa posterior.

**Ana Lucia:** Acho que tem só um ponto,

**Eduardo Costa:** Yeah.

**Ana Lucia:** quando você fala muito do analítico, porque o pessoal vai analisar, na minha cabeça, cada vez menos as áreas vão ter que ficar analisando essas coisas na mão. Então a gente ali no, por exemplo, em portfólio, a gente tá construindo um motor de decisão, assim como tem na originação. E a ideia é que as regras e várias coisas estejam nesse próprio motor, consumindo desse dado, já saindo eh algumas decisões e algumas probabilidades. Óbvio que eventualmente alguém tem que analisar alguma coisa na mão, mas eh eu acho que cada vez mais a ideia é diminuir um pouco essa questão do usar o analítico na mão, sabe? Yeah.

**Thiago Goncalves:** É, mas eh sim, para tomada de decisão, sem dúvida nenhuma, né?

  
  

### **00:21:20**

  

**Thiago Goncalves:** Eh, eu penso mais nesse caso que você falou, né? Alguém provavelmente teve que olhar esse esse dado, fazer um estudo e definir a regra, né? Então, tipo, nesse processo anterior aí depois paraa tomada de decisão, não, vai ser tudo online, na minha visão ali, buscando a informação que tiver offline no banco da aplicação, né? Mas é mais o estudo da etapa, por exemplo, de criar um modelo para definir uma regra ou alguma coisa do tipo. Agora, pro processo do dia a dia não faz o mínimo sentido mesmo. Cada vez menos, cada vez a gente tem que ter menos esse tipo de dependência do analítico. Concordo 100%. Yeah.

**Eduardo Maçan:** Agora,

**Aurelio Saraiva:** Eh, o Edu,

**Eduardo Maçan:** desculpa,

**Aurelio Saraiva:** eh, eu tô assim, eh, me par me parece que a gente acabar eh tá chegando de volta no eh no Alexandria, né? Tipo, se a gente pode analisar, né, o Axia já eh em parte já fazia isso, né, que era consultava o transacional, né, e armazenava internamente. E depois disso ali ele usava sempre para base de dados fria, no caso né, eh, dessas informações, né?

  
  

### **00:22:31**

  

**Aurelio Saraiva:** Eh, uma coisa que eu acho que que tô na dúvida é se a gente pretende eh evoluir para um modelo muito parecido com isso, né? que que que vai seria diferente de Alexandria. Eh, e outra e se a gente pretende salvar e ter persistido os dados, né, de certa forma estruturados versus não estruturados, né, porque eh alexandria, ele ia lá batia lá na requisição da Alexandria, né, ou seja, era o pelad inteiro da da do fornecedor, a gente salvava no cash, né, tinha algumas estruturas e tava tudo OK, né, só que versus o estruturado. que aí eu tenho que mapear eh os dados, né, corretamente para salvar de forma persistente, né, eh organizados, né, para ser consumido, né? Aí eu fico na dúvida de como é que a gente organizaria esse esse ponto, né, porque versus uma grande estrutura de Jason, né, de um monte de dados, né, versus dados estruturados. E não sei qual sua opinião sobre isso aí.

**Eduardo Costa:** É, eu vou vai ter um slide aqui que vai trazer os possíveis cenários, mas eh eu diria que hoje a gente não tá 100% definido isso.

  
  

### **00:23:54**

  

**Eduardo Costa:** Acho que a ideia era justamente a gente trazer e conversar. Eh, então aqui esse slide era só falando sobre a gestão de portfólio, que é o que a gente já falou que vai ter esse motor, tal, mas é exatamente esse próximo slide aqui, ó. Então, eh, pensei aqui em alguns modelos, né? O primeiro, ele é o que você tá comentando, Aurélio, e é o que o pessoal pensou no passado com o Externo Data e com eh o Alexandria. Ou seja, independente do meu componente ou domínio, tudo vai passar por o mesmo componente ali, o RDA, que ele que acessa qualquer dado externo. Eh, quando o RDA começou a ser feito, o pessoal começou a modelar domínios no banco de dados específicos por fornecedor. Então, o pessoal lá, ah, bast pessoal modelou, criou as tabelas, tudo certinho. Aí teve um segundo que fizeram o mesmo. Na hora que chegou o terceiro, o pessoal desistiu porque o pessoal viu que ia ser um gargalo, né? Porque se isso fosse escalar para eu ter dezenas de fornecedores,

**Aurelio Saraiva:** Так.

  
  

### **00:25:01**

  

**Eduardo Costa:** toda vez que fosse ter uma integração nova teria que ter esse problema. Aí hoje o RDA ele tem uma estrutura que ele guarda um dado não estruturado, assim, ele guarda ou uma chave valor ou um Jason e depois quem for consumir que precisa lidar com isso. Então tem o lado positivo que tudo tá centralizado. E aí nesse cenário A é mais fácil quando pensa ali em dados offline, uma camada de lake, olhar para um lugar só, né? Tanto motores, o le vai ficar em lugar só. O cenário, o segundo cenário, isso tá acontecendo já um pouco hoje,

**Aurelio Saraiva:** Yes.

**Eduardo Costa:** né? que a gente tá começando a criar integrações externas dentro dos domínios sem passar pelo RDA, um centralizador. Tem a vantagem que o dado que é persistido na base, ele é estruturado, ele vai ser mais fácil de ser lido. Só que hoje, se a gente quiser eh construir um leake para acessar tudo isso, esse leake vai ter que conhecer um monte de lugar, né? ele vai ter uma gestão muito complexa disso e é é um pouco complicado.

  
  

### **00:26:12**

  

**Eduardo Costa:** E aí talvez uma outra ideia seria, sei lá, um modelo híbrido, eu não sei se faz sentido. Eh, mas assim, a gente tinha definido alguns anos de continuar esse modelo de centralizar tudo. O RDA ele seria só um sucessor do que foi o Alexandria. Mas é o que eu disse, a gente vem falhando nessa execução e aí por alguns motivos. Então, não tá necessariamente nesse modelo. Eh, e como a gente tá passando por novas integrações, esse assunto tá um pouco mais recente, eh, acho que a ideia era a gente conversar, talvez ouvir a opinião aí de todo mundo sobre o caminho que a gente pode seguir. É porque dependendo do caminho que a gente pode seguir, ele afeta o transacional e o transacional ele afeta muito uma engenharia sobre como os componentes de engenharia conseguem reaproveitar um dado, mas vai afetar também o que eu tô chamando de offline ali, né, que quando a gente quiser rodar um processo de 10.000 registros, eu quero conseguir acessar todos esses dados. E aí como que vai ser esse Lake aí?

  
  

### **00:27:22**

  

**Eduardo Costa:** sei lá, como que a gente vai construir isso, né? Eh, eu acho que é isso aí. Tem até algumas perguntas que acho que a partir daqui é o que a gente pode conversar mais sobre os padrões, os prós e contras. M.

**Renato Zannon:** Boa. Eh, cara, eu acho que a gente reinventou esse padrão do Hubic algumas vezes. Não é por acaso. Eu acho que é porque faz sentido. assim, a gente tem de fato uma um comportamento aí eh que é abstraível eh para consultas externas, não só essa esse ponto de eh de salvar o resultado, de cash, mas também pensando, cara, em circuit breaker, em loging, em cota de acesso, esse tipo de coisa, eh, que faz sentido a gente não ter que reimplementar em vários lugares, sabe? Eh, aí eu não sei se é só uma questão de, sei lá, de falta de disciplina, de apertou a entrega, a gente foge. É ou você tem alguma coisa de cara de formato de implementação mesmo que às vezes faltou uma energia de colocar mais esforço de engenharia para simplificar essas integrações.

  
  

### **00:28:41**

  

**Renato Zannon:** Eh, qual que é a dificuldade de construir uma nova, eh, simplificar a esquima do banco, eh, a questão da da da engenharia do serviço em si, sabe? ao invés de só energia de colocar novas integrações. Eh, talvez isso poderia ajudar a mitigar um pouco essa esse escape, mas eu eu vejo muito eh a a primeira opção aqui como a melhor. A aí tem outras questões aqui também que é cara essa saída de de certa forma essa invasão de camadas, né, que fazer os serviços de domínio eh acessarem dados externos, mesmo que de forma eh abstraída através de um run. eh, que a gente pode discutir, mas falando do acesso em si, para mim o ideal é que esteja centralizado.

**Eduardo Maçan:** Eu não sei, eu não. Eu tava, eu curiosamente eu tava pensando aqui que B ou C seria um caminho melhor, dado o histórico que que eu eu tava eh ouvindo da gente ter várias tentativas de centralização passada e e pela necessidade que eu vejo e não aqui na acreditos, porque eu não passei muito por isso, mas que eu vi em outros lugares da dificuldade da gente conseguir um dono e uma padronização no nessa centralização que atenda todos os diferentes domínios.

  
  

### **00:29:56**

  

**Eduardo Maçan:** Então assim, eh, sei lá, a minha, intuitivamente eu tenderia a discutir B ou C por conta desse dessa dificuldade de manter esses padrões e conseguir um dono que consiga olhar para tudo. Eh, eu não sei se pela experiência de vocês aqui na Acredita, se isso por no passado foi uma uma razão para essas tentativas anteriores, de repente não terem vingado, não terem evoluído. Queria ouvir um pouquinho sobre isso também de vocês.

**Aurelio Saraiva:** É, eu tenho também para paraa opção lá, tá gente? eh de forma de forma centralizada aí, tá? Eh, em termos de de governança e organização aí do ecossistema, gente, é muito mais fácil pra gente gerenciar, tá? O problema da, para mim, da solução B, né, ali é, é a gente começar a distribuir isso nos diferentes locais, né? Eh, e aí toda vez que a gente muda IPI e muda alguma alguma coisa, eu tenho que fazer um esforço de mexer às vezes em 10 aplicações, né? porque elas eh vão quebrar. O fornecedor foi lá e criou uma versão nova eh da IPI e eu tenho que eh traduzir, né?

  
  

### **00:31:08**

  

**Aurelio Saraiva:** Eh, para mim isso gera bastante bastante retrabalho, tá? E eu perco a questão de rastreabilidade aí, né? Que é que é um ponto que a gente busca internamente bastante aqui, que é rateio. Cara, como é que eu gerencio o rateio? Se o negócio é distribuído, eu não consigo fazer o rateio correto, né? Eh, então assim, eu tendo ir muito paraa opção A aqui, tá? Agora sobre dificuldade, que eu acho que rolou aqui para mim no passado, é que eh não sei os alunos se vai lembrar aí, mas assim, eu eh eu não lembro da gente ter definido que o Alexandria, por exemplo, olhando para Alexandria na época que a gente disse assim, ó, o Alexandria é ele é a porta de entrada para qualquer eh acesso a dados externos. Assim, eu não lembro que a gente definiu isso como padrão, não se lemb, ou seja, a gente criou serviço, comunicamos, né, mas não não vejo a gente ter tido um esforço, né, eh, para colocar ele de pé assim como fonte única da verdade, tá?

  
  

### **00:32:10**

  

**Aurelio Saraiva:** Eh, e um outro problema que eu vejo também, que também falhou no na Alexandria, é, eh, a gente recebe uma uma grande estrutura de dados, né, dados desestruturados do dos parceiros, né, e a gente meio que vazava isso aí para todos os domínios, né? Eh, eu não acho que a gente precisa eh persistir no banco de dados uma tabela específica com a a estrutura de de cada de cada fornecedor, tá? Mas pelo menos a camada de IPI, né, deveria pelo menos estar padronizada para para evitar retrabalho pro pros consumidores. Ou seja, se eu vou consumir as APA API, é o mesmo contrato para todo mundo. Ou seja, o próprio serviço tá abstraindo a informação somente daquilo que eu preciso, né? e não um negócio só de eh só um dado desestruturado que chegam e a aplicação ter que decodificar um campo novo que apareceu, né? Não sei. Eh, eu acho que foi mais problema de governança mesmo aí de definir patrão do que eh do que outro, tá? Que técnico.

**Renato Zannon:** Eu eu concordo em partes com você, com você, Aurélio.

  
  

### **00:33:23**

  

**Renato Zannon:** Eu concordo que esse modelo é o ideal da gente também abstrair o fornecedor, mas acho que em parte isso é o que dificulta a gente ter um hubsol. Eh, porque se a gente coloca como pré-requisito que além de você centralizar a integração ali, você também precisa criar uma camada de abstração, uma CL contra aquele fornecedor no mesmo lugar, um serviço compartilhado, eu acho que isso aumenta talvez a demanda pelos times de querer fazer isso no seu cantinho. Eh, aí eu não sei se a gente pode deixar isso e talvez opcional ou sei lá, cara, e em casos mais críticos, ter dois níveis de API, um nível mais rock, você só, cara, tem a a resposta quase bruta, do fornecedor, mas tenho as garantias a nível operacional, que credencial tá num lugar só, que a gente tá logando tudo do jeito certo, eh, que a gente tem cashing, controle de acesso, etc. eh, em um segundo nível refinado que a gente coloca eh idealmente também, mas cara, fica sendo, sei lá, algo que a gente pode despriorizar em casos que a alternativa seria implementar direto no serviço.

  
  

### **00:34:40**

  

**Aurelio Saraiva:** É, vai rapidinho, tá? Tréplicas aqui, né? Mas eh eu não acho que o time ir lá abrir um PR para definir um contrato deveria ser um problema, sabe? Eu acho que naquela época a gente não tinha o conceito de nerce tão mais definido como a gente tem hoje em dia na Credita, ou seja, a gente não tinha padrões tão bem estabelecidos para várias para vários processos aqui, né? E eu assim e aqui eu não tô nem definindo assim, ó, qual que é o o contrato de domínio das API. Eu tô assim, eh, é mais, é, cara, é uma lista, é uma lista fixa às vezes de de estrutura de dados. Olha, só que que eu preciso desap, eu preciso dar placa no carro, eu preciso dar cor no ali, sei lá, o o débito veiculares, ou seja, eu vou expor três dados. O time X PTO aqui precisa agora da quantidade de portas que o veículo tem. Tô dando um exemplo, não sei nem se dados tem lá, tá? Ele vai lá e adiciona, mas essa é uma informação que eu quero agora pegada do fornecedor e eu vou expor no IPI.

  
  

### **00:35:37**

  

**Aurelio Saraiva:** É assim, não vejo tanto problema em nesse nesse processo. Não deveria ser um problema tão grande. Eu não tô removendo campos, né? Eh, eu tô apenas filtrando de certa forma o que que eu tô expondo do fornecedor para IPI, né? Eh, de forma um pouco mais simplificada para para não ficar um negócio tão aberto,

**Renato Zannon:** forte, né?

**Aurelio Saraiva:** sabe? O fornecedor foi lá e trocou o nome do campo de A para B.

**Renato Zannon:** É a nossa vida.

**Aurelio Saraiva:** Pô, é mais fácil eu trocar de A para B, mas eu pelo menos, eu tenho um nomenclatura que tá traduzindo, sabe? É fácil de eu ajustar isso no fornecedor, né?

**Renato Zannon:** Pô, é, nesse ponto eu concordo. Eu só evitaria coisas do tipo tentar generalizar o fornecedor, sabe? Ao invés de falar ser asa, eu falo virou de consulta de crédito e e assumir que é aquilo,

**Aurelio Saraiva:** Ah, não, não é, eu concordo, concordo. É, eu acho que seria Serasa assim,

**Renato Zannon:** né?

**Aurelio Saraiva:** consulta Serasa. Tá aqui os campos do Serasa.

  
  

### **00:36:25**

  

**Renato Zannon:** Uhum.

**Aurelio Saraiva:** Tá aqui a consola mesmo que seja igual assim. concordo com você nesse ponto.

**Renato Zannon:** Yes.

**Thiago Goncalves:** É, eu olhando pro ponto de vista de domínios de de dados e afins, tirando complexidade de manter essas eh despadronizar da forma que a gente consulta e afins, eu também estaria um pouco mais tendencioso pro pro B ali igual o Maçã o Maçan trouxe um ponto, né? que eu acho que tem um ponto para mim que cada vez mais a gente tá se organizando um pouco melhor em relação aos domínios das aplicações, tanto do ponto de vista dos domínios dos dados. Uma dúvida que eu fiquei no cenário a é quem que vai ser o dono dessa desse dado dessa informação? Eh, porque na verdade esse dono que é a pessoa que precisa governar a qualidade dessa desse dado. E aí a minha dúvida é, isso vai ser de responsabilidade do RDA ou o RDA só vai ser uma camada de abstração entre a acreditas e o mundo externo, mas o dono continua sendo o dono do domínio. Vai ser o domínio de Assets,vai ser o domínio de person.

  
  

### **00:37:35**

  

**Thiago Goncalves:** E ele que vai responder por aquele dado, por aquela informação.

**Eduardo Costa:** Eu acho que essa é uma das dificuldades quando a gente centraliza, eh, tem essa questão também sobre como o dado é salvo, né? Porque ou vai ter um custo de modelar para ser bem fácil de ler, ou tem casos que já acontecem hoje que lá no RDA ele salva um Jason crew ou ele salva uma chave valor. E aí depois na hora de acessar isso, eh, acho que é bem complicado porque aí depois quem quem vai acessar vai ter que saber interpretar isso, né? não vai ter ninguém eh lidando com essa informação. Eh, e aí o RD também historicamente, eu confesso que a gente não a gente precisava investir mais para facilitar essa integração, né, como plataforma e também trabalhar nessa questão de comunicar e e e padronizar. Então, ficou meio que um plano no meio termo, mas eu eu também tenho essa eu gosto da ideia de estar tudo no mesmo lugar. Mas eu fico preocupado sobre o time que seria responsável ali por esse contexto e de como que ele passa a ser também responsável por todos os dados que estão sendo salvos ali.

  
  

### **00:38:54**

  

**Eduardo Costa:** Yeah.

**Ana Lucia:** Eu cuido dessa frente, tirei external data que a gente puxou a responsabilidade disso disso recente, mas desde 2021. E a minha visão ela é muito parecida com a do maçã. Eu acho que a gente teve várias tentativas de fazer a mesma coisa, porque não dá certo, na minha visão, ter tudo centralizado não tem funcionado, principalmente por essa questão de responsabilidade de uma gama enorme de domínios dentro de um mesmo time. Eu acho que a gente querer padronizar a forma de conectar com os birôs, eu concordo, mas eu acho que isso uma espécie de uma libre, que a gente distribui. Todo mundo que que conecta com fonte externa tem que se conectar dessa forma, seguindo determinado padrão, né? E aí eu acho que tem várias formas da gente entregar isso sem necessariamente tá tudo dentro do mesmo sistema. Eh, e eu acho que isso estando próximo dos domínios, que é uma realidade diferente do que aconteceu lá atrás, conectando com o Thiago e com o Edu também, que a gente começou agora a se organizar mais forte sobre isso. O time que cuidar, por exemplo, de assets, ele ter a autonomia e a gestão dos de dos dados referentes àquele asset, porque lá atrás a gente tinha uma visão dessas plataformas de asset person, etc., que era um crude, né?

  
  

### **00:40:27**

  

**Ana Lucia:** E um crude ele não é uma plataforma no final do dia. E aí quando a gente fala de dado bruto, a gente tem tem que falar de dado cadastral e a gente tem que falar de dado enriquecido também, do enriquecimento de dados e os dados calculados. Aí a gente ainda nem tá entrando aqui no mérito de dados calculados, mas eu particularmente voto aqui no B com uma camada entre os domínios e esses birôs que padroniza a forma de acesso a esses dados. Eu falei lib, mas licença poética pra gente pensar em soluções, sabe? E de fato o time não ser só um time que cuida do negócio que conecta num birô, mas não sabe exatamente para que que esse dado é usado, faz sentido, não faz sentido, como é que ele vai ser acessado e etc, mas de fato cuidar do domínio e dos dados que envolvem aquele domínio. Um outro ponto que só pra gente não esquecer, o Alexandria nunca resolveu dados offline. Isso já nasceu dentro do RDA. E eu vejo isso como uma tendência forte.

  
  

### **00:41:30**

  

**Ana Lucia:** A gente precisa ter uma solução estruturada. para essas bases offline que converse com tudo isso que a gente tá falando. E eu acho que a gente fez uma estrutura em parceria, né, o time meu ali junto com o do Thiagopara tratar bases offline, mas eu vejo que a gente ainda precisa evoluir um pouco. Então eu acho que assim, a forma de conectar numa base externa, seja no online e no offline, a gente deveria padronizar. Agora, sempre partir do mesmo lugar me preocupa, porque a a eu diria que não funcionou até agora. E aí a gente insistir nesse formato para mim é passar pela quarta versão de um negócio que até agora não funcionou, já tivemos três, não funcionou e a gente buscar de novo repetir esse padrão, sabe? M.

**Eduardo Maçan:** É, foi minha impressão to me.

**Aurelio Saraiva:** É, eh, eu vou eu vou vou discordar em parte, tá na Lua, assim, eh, assim, eh, É, eu acho que o padrão não funcionou por desorganização nossa da engenharia, sabe? De definir o padrão. Olha só, esse é o padrão que deveria deveria funcionar, tá?

  
  

### **00:42:37**

  

**Aurelio Saraiva:** O próprio Alexandria, inclusive ele foi ele foi desenvolvido, tá? Eh, de uma forma que eu, ou seja, eu tenho uma eu tenho uma peça central que deveria ser o hub, sabe? E ele era uma aplicação oca, né? Ela ele não tinha integração com nenhum birô, certo? E aí o que acontece? Eh, cada domínio, por exemplo, cada fornecedor, é uma aplicação, era uma aplicação à parte. Eu tinha uma aplicação do Alexandria Serasa, Alexandria Zapi, Alexandria XPTO, ou seja, cada aplicação tá sempre no seu domínio, ou seja, cada uma delas poderia ficar responsabilidade de um de um time que é o er daquela informação. Só que tudo passava pelo Alexandria, que normalizava os dados como acesso, né, de certa forma centralizava eh toda a governança dessa desse processo aí, tá? Então assim, de certa forma, a gente tinha um padrão já que funcionava funcionava bem, sabe? Eh, a questão para mim é foi desorganização nossa e a gente não estabeleceu esse padrão como fonte da eh de acesso a a a dados externas, sabe? E eu acho que hoje a gente tá muito mais maduro com relação a isso, porque a gente já tá mais calejado, ou seja, a gente sabe que a gente precisa definir os padrões e impor os padrões, porque senão as coisas não andam, né?

  
  

### **00:43:54**

  

**Aurelio Saraiva:** Eh, e a gente tem outros exemplos aqui de estruturação que hoje em dia, antigamente, eh, há uns anos atrás, a gente nem falava de monorpa, hoje em dia a gente já fala de monorr com muito mais, eh, faz parte do dia a dia. Com IA é muito mais fácil eu ter monorpo do que eu ter um monte de aplicação espalhadas, né? Então, eu tenho um único projeto com todas as fontes, mesmo que parte deles, cada time é responsabilizado por um pedaço, né? Eh, ainda faz mais sentido do que eu ter tudo distribuído dentro da da Creditas, tá? Como isso vai pro analítico, aí eu acho que é outra história, tá? Eu tô falando só do ponto de vista de acessar os dados e ter uma fonte única eh para consumir, um ponto único, na verdade, né?

**Renato Zannon:** Eh, eu concordo bastante com Aurélio e e assim, mesmo que fosse uma ou algum outro tipo de camada intermediária, a gente ainda precisaria eleger o dono. E aí eu acho que assim tem tem uma coisa que é o que eu concordo que esse é um pedaço de plata Ah.

  
  

### **00:45:00**

  

**Renato Zannon:** que a gente precisa ter umer, eh, o da enfrentura e do modelo de integração. E aí eu acho que isso, independente se isso se instancia em um serviço, uma camada intermediária qualquer ou uma Líbia, a gente precisa desse HERGIP. E tem uma discussão mais operacional de engenharia, se o jeito melhor de fazer isso é com um serviço ou outro tipo de de estrutura. Eu enxergo que é um serviço, tá? por mais que tenha desafios de escalabilidade, de monitoramento e tal, eu prefiro ter isso colocado na energia de um serviço do que um do que distribuído em vários lugares. Eh, e aí eu concordo que é uma questão de definir melhor eh qual que é o do serviço versus de integrações individuais. E aí que eu acho que vem o ponto de colocar uma energia de engenharia nisso, que é separar bem, modularizar de forma clara, separar com codeers, com eh automação na pipeline, seja o que for, para garantir que a gente consiga separar isso bem, eh mas ainda ter, enfim, um nível de autonomia dos times, eh, de desenvolver suas integrações ali.

  
  

### **00:46:07**

  

**Renato Zannon:** M.

**Rodrigo Silva De Carvalho:** Eh, eu não tenho muito histórico de como foi isso no passado, mas acho que vale a pena trazer um pouco do tema aqui, que é assim, olhando pro desenho de solução, como é que nos organizaríamos, a gente tem ganhos com cada uma das propostas, mas acho que o que vai levar em consideração também, eu sei que isso ainda não tá definido, mas é uma discussão que vai ganhar mais calor agora, que é como as estruturas de times vão ficar para 2027 também. É, porque se a gente pensa em centralizar com times menores, com cada vez mais contextos ali dentro, como é que a gente vai gerir isso? Se a gente distribui um pouco mais, separando por domínios, com pequenos times, com uma ou duas pessoas eventualmente, eh, e aí esse time vai ser responsável só por fazer o ACL e a intermediação com esses parceiros, com esses fornecedores na ponta. e a camada de dados, a gente vai ter uma centralidade, aí vai ter um time que vai ser responsável por isso ou não?

  
  

### **00:47:15**

  

**Rodrigo Silva De Carvalho:** Então acho que o direcionamento do modelo, do desenho em si, da solução técnica, acho que precisa levar um pouco em consideração também como é que vai ser a estrutura de time pro ano que vem, até para que a gente consiga dar continuidade do plano, né? Porque pensando ali em asset, por exemplo, que tem Zap, em focar, daqui a pouco a gente coloca mais um carbig data e e vai acumulando novos fornecedores, novas estruturas de dados que vão ser consumidas por times diferentes aqui dentro. Alguém vai ter que ser dono disso no final do dia, né?

**Aurelio Saraiva:** Pode vou reagir rapidinho. Só de ponto. Eh, assim, eu não me eh olharia a estrutura de pessoas, tá? para...a...a gente definir como que o sistema deveria se comportar, tá? Assim, como vai ficar o time 202 para mim é é irrelevante pra gente tomar uma decisão de de arquitetura, tá? Porque a estrutura de 2027 é uma, ao final do ano é outra estrutura. 2028 eu não faço nem ideia.

  
  

### **00:48:15**

  

**Aurelio Saraiva:** Então, se eu se eu se eu tomo uma decisão de engenharia aqui, né, baseada em estrutura de time, né, eh com toda certeza ela vai ficar defasada, sabe? Então eu acho que a gente tem que pensar eh como que eu organizo a estrutura aqui, né, que ela funcione de forma independente de times, né? E aí a gente precisa eh trabalhar para que isso funcione dentro dos domínios de arquiteturas, né?

**Rodrigo Silva De Carvalho:** É, mas o que eu qu dizer,

**Aurelio Saraiva:** Porque porque a estrutura de times ela muda com frequência.

**Rodrigo Silva De Carvalho:** Aurélio, então, mas o que eu quis dizer, não necessariamente a gente tomar uma decisão de solução baseado na estrutura do ano que vem e sim convergir os temas apenas.

**Aurelio Saraiva:** Sì.

**Rodrigo Silva De Carvalho:** a gente vai tomar uma decisão de a gente vai ter uma solução,

**Eduardo Maçan:** Eu

**Rodrigo Silva De Carvalho:** uma arquitetura de referência, alguém vai ter que sustentar isso ano que vem e isso precisa ser discutido de alguma forma, tem que ser colocado em pauta. Como é que a gente gere isso o ano que vem?

  
  

### **00:49:02**

  

**Eduardo Maçan:** eu vou reagir à reação. Eu concordo. Eu acho que assim, tipo, eh, a questão é muito mais de mapeamento de responsabilidades e depois, independente da estrutura de times que a gente tiver, quem que fica com cada uma dessas responsabilidades, porque eh a gente eh frequentemente pula essa parte da conexão entre times e pedaços de sistema, que é justamente as responsabilidades que precisam ser distribuídas, compartilhadas e e levadas. Quem é dono depois? Pouco importa.

**Thiago Goncalves:** Alguém mais quer reagir? A reação da reação da reação não. Beleza. É o o que eu tava pensando aqui é se na realidade talvez o que a gente tá chegando como um consenso,

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** eu tenho uma camada de abstração, que é o que a Ana Lutava falando, mas que pode ser o RDA. No final, não, não é exatamente o RDA, que o RDA é o riskata análise. para mim é mais relacionada a uma plataforma de aquisição de dados, independente do que que isso seja, que simplifique esse processo, mas eh que dentro, se a gente tem essa camada de abstração, eu tenho que ter owners eh donos daquela informação para fazer toda a gestão que Ana Lu comentou, que para mim é uma gestão super relevante, que é como esse dado vai usar, ser usado, quem que tá utilizando, se pode estar utilizando ou não eh aquela aquela aquela informação, talvez até com o meu modelo aquilo da melhor maneira possível para ser otimizado e afins.

  
  

### **00:50:44**

  

**Thiago Goncalves:** Então, tem tem um ponto no ponto B para mim que ele é super importante, que eu acho que a gente não deveria abrir mão para independente do cenário que a gente fosse, que é a definição, claro, de quem é o owner daquele domínio e quem vai ser o responsável por aquela informação e aquele dado.

**Renato Zannon:** M.

**Thiago Goncalves:** Ah. a gente vá para uma estratégia de ter um um uma plataforma de aquisição de dados monorp, que ele vai ser responsável por aquela partezinha dele, seja que esteja distribuído nas aplicações e afins, da maneira que for uma outra solução. Acho que esse para mim é um um dos pontos mais relevantes aqui da discussão,

**Ana Lucia:** Bom.

**Thiago Goncalves:** porque tem novos domínios sempre surgindo. Por exemplo, eu tenho um exemplo aqui que eu não sei onde ele se encaixa. ele não se encaixa nesse desenho que é a parte de portfólio. Lá em dados a gente traz um monte de informação sobre dados de fundos, por exemplo, que para mim deveria seguir o mesmo o mesmo processo. Provavelmente o o dessa informação deveria ser o time da ANALU lá de LAAS, que traz essa informação para dentro de casa e a gente distribui isso aqui dentro através de uma plataforma de aquisição de dados e afins.

  
  

### **00:51:55**

  

**Thiago Goncalves:** Só que hoje a gente é responsável por todo esse processo aqui como dados, né? Num time bem pequenininho que fica aí. Com certeza o time da Anal tem visibilidade que isso acontece, por exemplo, nem sabe o que ele pode fazer com aquela informação.

**Ana Lucia:** É o outro ponto que eu ia colocar, gente, o RDA não é igual, ele não nasceu para ser igual Alexandria e igual ou external data, tá? Eh, por quê?

**Renato Zannon:** essa marcação

**Ana Lucia:** Existia uma problemática lá atrás no uso do external data e do Alexandria, que é o dado vem cru e cada um transforma esse dado de um jeito. Isso gerava problema, porque aí o dado calculado a partir disso para uma para um

**Renato Zannon:** a gente vai

**Ana Lucia:** usuário saía com uma estrutura pro e havia várias divergências. Então, quando o RDA foi criado, não era para trazer o dado cru,

**Renato Zannon:** conseguir fazer

**Ana Lucia:** era para trazer o dado trabalhado, que foi um negócio que com o tempo a galera perdeu a até a vontade de fazer isso, porque um time para fazer isso para todos os dados de todos os fornecedores fica inviável, né?

  
  

### **00:53:07**

  

**Ana Lucia:** Eh, então assim, acho que a gente precisa só pensar nisso. Quando o dado vem de uma fonte, não necessariamente esse dado tá pronto para uso. Muitas vezes esse dado precisa ser trabalhado. Se a gente tem esse dado sendo trabalhado de diferentes formas, por diferentes áreas, a gente volta pra problemática que a gente tinha antes, tá? Por isso que assim, eu vou ser um pouco mais chata com essa frente, eu sigo defendendo o modelo B. Eh, porque eu acho que tem que ter uma especialização. Se a gente quer partir de algo comum que depois especializa, para mim tá tudo bem. Mas a gente ver os dados que vem de fontes externas como algo que tá pronto e é só usar não é assim, tá? Esse dado ele precisa ser muito trabalhado. E eu acho que quem tem que trabalhar esse dado é quem é responsável por aquele domínio. Person trabalha dado de person. Asset trabalha dado de asset e o ownership e trust trabalha o de trust por aí vai, entendeu?

**Aurelio Saraiva:** Eh, eu acho que a gente tá, gente, a gente tá convertindo na mesma coisa, tá?

  
  

### **00:54:16**

  

**Aurelio Saraiva:** Na minha minha visão, tá? Eh, tipo, a gente sabe que tem que tá centralizado e sabe que eh a gente precisa ter dono, claro, pro domínio, tá? Porque eh eu acho que a solução téc assim, isso a gente tá meio a gente concorda, ou seja, deveria ter tá centralizado, só que ao mesmo tempo eh cada domínio ser responsável pelo seu pedaço. Agora, eh na minha opinião, acho que a gente só tem que pegar isso aí e transformar isso numa arquitetura que faça sentido e que não fique o negócio distribuído, sabe? Eh, não sei. Me parece que a gente tá chegando na mesma solução. Acho que o detalhe é um detalhe técnico aqui, que é, por exemplo, eu posso ter uma aplicação ali assim no processo, eu posso ter um monorrepo, eu posso ter aplicações separadas, cada um com seu domínio ou se comunicando de forma padronizada, cada um com seu com seu escopo, mas ainda assim o ponto de acesso é um ponto único, né? Tem várias estratégias, né? Eu acho que a gente pode chegar nessas soluções aí, eh, eh, para, para resolver isso, né?

  
  

### **00:55:21**

  

**Renato Zannon:** Pô, eh, eu concordo falar quase exatamente a mesma coisa. Acho que a gente tá concordando. Eh, acho que é só enfatizar que a unidade de separação de ownership não necessariamente é só o serviço. A gente consegue encontrar modelos em que eu tenho um único serviço com ownership separado ou modelos de monorap, que eu tenho um único lugar centralizado que eu separo o er dos subserviços que estão ali. É porque eu acho que é desejável a gente ter um pedaço de infraestrutura que serialize e centralize as integrações, mas a gente quer separar o e responsabilidade de cada uma dessas integrações pros times que precisam de fato daquele dado. Aí eu acho que é um trabalho de um desafio de engenharia a gente achar como junta essas duas coisas.

**Eduardo Costa:** É, eu penso que se a gente for unir as duas ideias,

**Aurelio Saraiva:** He.

**Eduardo Costa:** seria manter um lugar centralizado como é o RDA, mas ele precisa evoluir como uma plataforma para que os times tenham autonomia de configurar essas integrações, eh, e definir aonde os dados vão ser salvos, inclusive para que esse dado seja salvo já com uma modelagem, né, que é o que a gente ganharia ali no abordagem B, né, por domínios.

  
  

### **00:56:41**

  

**Eduardo Costa:** Eh, talvez até lembro um pouco como o Alexandria funcionava, né, que ele tinha os coletores, só que o Alexandria ele não resolveu problema na hora de salvar o dado, né, porque ele recebia o dado cruetes e e jogava ali um dado, um JLON não estruturado, né? Eh, talvez teria que ter evoluído também essa parte, porque acho que o Alexandria ele resolveu a questão de integração, desenvolvimento, mas não de dados. Eh, o que eu posso fazer é acho que dado tudo que a gente conversou, eu posso pensar em uma proposta, né, que acho que uniria aí os dois lados, mas eu entendo que pra gente ir por esse caminho, eh, é bom só a gente ter em mente que, de fato, a gente vai precisar evoluir eh algum componente de plataforma, né, que aí, por exemplo, no caso é o RDA, do jeito que ele tá hoje, ele não atende assim um cenário que a gente consiga consiga eh ter um misto ali do que seria o A e o B, né, de dar autonomia pros times, de conseguir modelar, mas ao mesmo tempo, uma vez que a gente queira acessar todos esses dados, eles estão no mesmo lugar, no sentido que é é a mesma porta de acesso, mas pode ser que quando eu abra a porta ainda vai ter outras portas ali dentro.

  
  

### **00:58:01**

  

**Eduardo Costa:** Então, eh, eu posso fazer um exercício para tentar achar uma solução aqui e aí daí eu compartilho com vocês. A gente pode validar.

**Thiago Goncalves:** Bom, gosto da ideia dos próximos passos aí do, eu acho que só trazendo também um ponto assim eh mais para contexto de de todo mundo, essa abordagem também facilita muito do lado analítico. Sei que não é a pauta principal, mas eh simplifica. Cada vez mais a gente tá indo para domínios mais atômicos, no sentido de eh praticamente os domínios de dados até uma determinada camada vai ser um a um com os domínios de engenharia, então trust, Persons e afins, numa camada mais refinada depois ali delivery e aí vira mais um pouco do dos domínios um pouco mais parecidos com negócios. E aí toda essa modelagem que você falou, Edu, eh, às vezes ela ela também vai simplificar bastante o lado analítico no final das contas aqui, porque quando chegava só aqueles jeizãos gigantescos e afins, no final a gente tinha que fazer toda essa modelagem aqui. Então, eh, vai ser, a gente vai até manter uma, um processo mais linear do que os times de negócio vão ver lá na ponta, do que o que realmente tá acontecendo no transacional, né?

  
  

### **00:59:26**

  

**Thiago Goncalves:** Não vai ter tantos passos até essa informação chegar lá. Então a gente reduz a quantidade de regras que vai ter do lado analítico e afinch positivo também um side effect bom aí pro pro lado Dia

**Eduardo Costa:** É, esse caminho do juntar ideias do A + B pode gerar um resultado melhor no final, mas eu também entendo que ele vai gerar talvez um esforço maior de curto prazo para viabilizar, né? O B seria mais uma questão de alinhamento e padronização. Eh, o A seria sem evoluir, acho que a gente continuaria com problemas. E mas realmente acho que o que eu mais me preocupa é justamente essa parte do dado pro mundo analítico, porque eh eu tô vendo que a gente vai começar a fazer muita análise em cima da base, né, que é essa frente de gestão de portfólio. E hoje a gente tá bem atrás assim sobre ter uma estrutura que eu consiga acessar todos esses dados. Então acho que acho que tem que ser uma solução que prioriza eh esse foco aí para ser fácil de analisar no offline depois.

  
  

### **01:00:39**

  

**Eduardo Costa:** Mas é isso,

**Ana Lucia:** Sim,

**Eduardo Costa:** eu vou reunir aqui a transcrição, estudar algumas coisas, tal,

**Ana Lucia:** coitado.

**Eduardo Costa:** e aí eu,

**Ana Lucia:** Edu acho que eu saí daqui com todas as respostas,

**Eduardo Costa:** né?

**Ana Lucia:** voltou com todas as dúvidas.

**Eduardo Costa:** Mas eu acho que foi bom. Acho que eh a gente conseguiu discutir, interagir bastante, né? Então, mas o bom que a gente tá falando sobre, porque é um assunto que já tem um tempo que eu me incomodo assim, porque eu olho o RDA e eu sei que a gente tem um débito ali, que ele não tá atendendo o que a gente precisa.

**Ana Lucia:** Sim. E aí só pegar o gancho. E aí eu concordo. A gente na próxima definir tudo isso, mas o ponto que o Rodrigo trouxe é importante, tá? Depois definir quem cuida das coisas é relevante.

**Aurelio Saraiva:** Então aí vou puxar outro problema aí o que a gente tava discutindo esses dias aí, sabe? Quem que passe a das aplicações de 2027? Tipo, a gente tá delegando todas as aplicações para um time de catócase.

  
  

### **01:01:44**

  

**Ana Lucia:** E sim,

**Aurelio Saraiva:** Ou seja,

**Ana Lucia:** mas aí concordo.

**Aurelio Saraiva:** eh, é só que aí aí a gente gera um problema aí que,

**Ana Lucia:** Ah.

**Aurelio Saraiva:** ou seja, eu criei 20 integrações aqui, quem vai ser dono? Time de Cataló. Ah, por quê? Porque o time de negócio não de plataforma vai est olhando para coisas novas. Então, eh, eu acho que vale essa reflexão aqui, porque e essa estrutura que a gente tá querendo definir como o er do time de CLO, das aplicações, né, ela gera uma bagunça em termos de chip de aplicações, tá?

**Ana Lucia:** Não, eu concordo super, Aurélio. E a gente tem que saber como montar uma proposta e levar pra discussão com o Ricardo, porque não adianta a gente falar: "Tá bom, Capelo não vai fazer e pronto." A gente vai ter que trabalhar em propostas, a gente vai ter que dar soluções.

**Aurelio Saraiva:** Sì.

**Ana Lucia:** Uma coisa que a gente pode bater o pé e nan nã e vai ser em vão, eh, virar e falar que não vamos ter catelhó ou que a gente vai voltar a trabalhar no modelo produtizado.

  
  

### **01:02:43**

  

**Ana Lucia:** As duas conversas, elas vão ser improdutivas. que a gente precisa encontrar numa proposta é o equilíbrio entre ter o catelor, a gente conseguir manter as aplicações e a gente ter claros que consigam de fato cuidar delas e ao mesmo tempo ter um spam grande de desenvolvedores que possam ser distribuídos em projetos estratégicos das unidades de negócio. Então assim, a conta não é fácil de fechar, mas é o que a gente vai ter que pensar para fazer uma proposta, entendeu? Yeah.

**Aurelio Saraiva:** Sim, mas eu acho que é legal pra gente refletir esse ponto, né? Porque as aplicações também não é só distribuição de projetos. Eh, há nesse tipo de aplicação que eu tenho que dar manutenção. Quem responde por incidente, quem responde por monitoramento?

**Thiago Goncalves:** É, mas talvez o que a gente possa tentar fazer para esse ano que eu tô pensando é a gente desvincular o cataló da operação do dia a dia, igual a gente fez esse ano, do KLOC, mais quem tá gerenciando aquela plataforma e a FIN com objetivo de reduzir o o o

  
  

### **01:03:49**

  

**Ana Lucia:** Aí, Thiago, eu aconselho você puxar o Igor e ter essa conversa, porque o caminho não vai ser esse que tá vindo de cima ali,

**Thiago Goncalves:** É.

**Ana Lucia:** entendeu? Assim, você e os anúnci, vocês ainda não participaram da conversa com Igor. Eu acho que pra gente começar avançando nessa conversa, o primeiro passo é Igor, Zan e Thiago se alinharem para est no mesmo passo que Igor, eu, Aurélio e Maçanestamos.

**Thiago Goncalves:** Vou puxar o Vou puxar o Igor aqui dizendo eu e você.

**Ana Lucia:** E aí, a partir disso a gente tem uma conversa todo mundo para começar a evoluir a partir daí, entendeu? M.

**Thiago Goncalves:** Mas uma coisa é o que eles estão pensando e outra coisa é que aqui dá até dor de barriga. É, mas tudo bem.

**Ana Lucia:** Um dia de cada vez. Beleza?

**Thiago Goncalves:** Um dia de cada vez.

**Ana Lucia:** Mas assim,

**Thiago Goncalves:** Vamos,

**Ana Lucia:** ó,

**Thiago Goncalves:** vamos lá. Vamos lá.

**Ana Lucia:** o Edu vai se preocupar, coitado, agora só com essa bagunça toda que a gente fez em termos de solução.

  
  

### **01:04:37**

  

**Thiago Goncalves:** Isso.

**Ana Lucia:** E a gente aqui, Maçan,água, Aurélios, Anô, eu temos lições de casas pensando em estrutura. No final, tudo isso aqui que a gente tá falando depois vai ter que encaixar na estrutura que a gente tá pensando também.

**Thiago Goncalves:** É,

**Ana Lucia:** Acho que é.

**Thiago Goncalves:** mas uma coisa que eu faria aqui seria a gente desvincular, fazer, acho que não lembro quem, alguém falou se foi a Senalu ou Aurélio aqui, vamos desvincular ou maçã, vamos desvincular. a estrutura de time num primeiro momento dos domínios que a gente tem dentro da Creditas. Vamos mapear isso e pensar, pô, quem quem são esses domínios, como que a gente deveria ter ownerships. Aí depois a gente tem que encaixar isso com a estrutura. Aí a gente define se é catalo,

**Eduardo Maçan:** É, pois é,

**Thiago Goncalves:** se não é cató. E aí eu acho que isso a gente jáou bem esse ano,

**Ana Lucia:** Não, mas é isso.

**Thiago Goncalves:** tá? Porque aí eu acho que isso dá embasamento pra gente ter a discussão do capelhor,

**Eduardo Maçan:** esse é o esse é basicamente a receita

  
  

### **01:05:30**

  

**Thiago Goncalves:** entendeu? Eu

**Eduardo Maçan:** para reverse economy maneuver, tipo a gente pegar, pensar as responsabilidad idades e depois mapear isso para uma estrutura e não acabar incidentalmente criando uma solução que mapeia a estrutura da empresa, sabe? Que depois quebra.

**Thiago Goncalves:** sei, eu sei que vocês já estavam pensando nisso,

**Eduardo Maçan:** É isso mesmo.

**Thiago Goncalves:** né? Vocês estavam dando uma discutida nesse, nesse ponto. Você, Nal e, e Aurélio, não é? Vocês já estavam discutindo, tipo, quais seriam os domínios e afins e tudo mais?

**Eduardo Maçan:** Domínios, responsabilidades.

**Ana Lucia:** Não,

**Eduardo Maçan:** Bom,

**Ana Lucia:** tô com Igor ali.

**Eduardo Maçan:** acho que isso é um onoing que a gente tem sempre, né?

**Thiago Goncalves:** Vamos, vamos fazer o seguinte, eu vou tentar puxar essa reunião até amanhã, no máximo segunda, eu, Zanão e o Igor aí, eh, será que vale semana que vem puxar uma entre a gente só aqui? Falou sem sem o Igor, pra gente trazer a nossa visão e aí depois a gente envolveu o

**Ana Lucia:** Vale até pra gente dar seguimento naquilo que em alguma agenda a gente tava falando, eu esqueci qual foi de no imperson a gente chamar o Ricardo com a nossa

**Thiago Goncalves:** terça-feira.

**Aurelio Saraiva:** Угу.

**Ana Lucia:** proposta,

**Thiago Goncalves:** Perfeito.

**Ana Lucia:** tá bom? Beijo, gente. Bom almoço.

**Thiago Goncalves:** Fechou.

**Eduardo Maçan:** Valeu,

**Eduardo Costa:** Tchau.

**Rodrigo Silva De Carvalho:** Valeu,

**Eduardo Costa:** Até mais.

  
  

### **A transcrição foi encerrada após 01:06:44**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr