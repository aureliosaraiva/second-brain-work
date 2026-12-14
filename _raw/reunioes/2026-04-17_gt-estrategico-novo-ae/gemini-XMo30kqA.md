# ð Observações  

 abr. 17, 2026

## GT Estratégico Novo AE

convidado [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Luccas Speranzini~~](mailto:luccas.speranzini@creditas.com) [~~Renato Gonçalves~~](mailto:renato.goncalves@creditas.com.br)

Anexos [GT Estratégico Novo AE](https://calendar.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjA0MTdUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?usp=drive_web&tab=t.2lhatepu2nsk) 

  
  

### Resumo

O planejamento do teste Family and Friends focou na definição de critérios para o perfil ouro, com a decisão de realizar testes internos em produção em etapas e priorizando o controle de usuários específicos.  
  
**Planejamento e Pré-requisitos do Teste**  
A equipe planeja agendar o teste Family and Friends para a próxima semana e definiu um checklist de pré-requisitos para maximizar as chances de os voluntários serem perfil ouro. Foi acordado que é viável forçar o perfil ouro por lista de CPF, ignorando outras políticas (bypass), se necessário.  
  
**Estratégias de Teste e Descarte**  
Foi decidida a realização de um teste interno fechado em produção até a fase de contrato emitido, evitando a assinatura, para observar o comportamento das políticas. O mecanismo de fallback será desenvolvido para descartar leads com problemas na nova esteira e recriá-los na esteira antiga, jogando-os de volta ao início do funil.  
  
**Automação e Otimização da Documentação**  
A equipe está implementando o OCR e a validação antifraude no componente de residência para automatizar a extração e o tratamento dos comprovantes, visando reduzir a intervenção manual dos analistas. Os testes de usabilidade indicaram que o cliente precisa de telas de erro mais claras para evitar o envio de documentos inválidos, como contratos de aluguel.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Refinar Requisitos: Traduzir lista de regras do perfil ouro. Validar lista refinada com Nolasco, preparando para repasse.
  - \[Gustavo De Paschoa Nolasco De Castro\] Configurar CPFs: Implementar controle de CPFs específicos para forçar o retorno como perfil ouro na política PQ.
  - \[Andre Sanches Baliulevicius\] Solicitar Apoio: Falar com Vitinho para obter suporte no backtest do OCR, usando sua base de comparação existente.
  - \[Guilherme Malinski\] Testar OCR: Iniciar teste de performance do OCR, enviando documentos para backtest e avaliar a viabilidade de implementação.
  - \[Guilherme Malinski\] Calcular Custos: Chamar Lucas para calcular o custo operacional da automação da esteira versus o trabalho manual do analista. Apresentar os resultados na próxima reunião.
  - \[Guilherme Malinski\] Acelerar Contrato: Acelerar o processo de aditivo contratual para inclusão do OCR do fornecedor Certa.
  - \[Carolina Gancev\] Estudar Erros: Estudar o volume e tipos de erros na leitura de documentos para dimensionar a solução necessária para o refluxo de clientes.
  - \[O grupo\] Reavaliar Documentos: Verificar a possibilidade de aceitar outros tipos de documentos, como contrato de aluguel. Incluir no fluxo automatizado de checagem.
  - \[O grupo\] Definir Refluxo Greyzone: Conversar com time de orchestrator e API para resolver a consulta da política de Greyzone. Analisar onde o refluxo será tratado (hub ou experiência de residência).
  - \[O grupo\] Mensurar Melhorias: Mensurar os resultados após o plantio das melhorias. Entrar em processos de melhorias contínuas da experiência.
  - \[O grupo\] Fechar Pré-requisitos: Finalizar a lista de pré-requisitos para os temas discutidos.
  - \[Tatiana Nogueira\] Reagendar Reunião: Antecipar a reunião que está conflitando com a reunião da área.

  
  

### Detalhes

  - **Início do Teste Family and Friends**: Eduardo Maçan iniciou a reunião destacando a necessidade de desenvolver o teste "Family and Friends" e estabelecer os pré-requisitos para o perfil "ouro". Eles sugeriram agendar o teste para a próxima semana e usar o BPM para listar possíveis candidatos. Marcos Masuchi expressou interesse em tirar dúvidas sobre a migração do cliente ouro, especialmente em relação ao CJ Tools, mas concordou em adiar a discussão.
  - **Visão Geral da Primeira Entrega e Evolução Semanal**: Tatiana Nogueira propôs um panorama geral da primeira entrega, focando nos progressos da semana. Renan Santos detalhou que a equipe passou por todas as etapas até a fase de contrato, mas enfrentou problemas pós-assinatura, o que levou a correções visuais e melhorias na experiência do cliente. A tela de oferta está funcional, mas há uma pendência em uma tela de Pix para um cenário específico, além de uma alteração de experiência no contrato ([00:01:10](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.v2d70ue8l81k)).
  - **Alterações no Texto do Contrato e Teste Interno em Produção**: A equipe alterou o texto do contrato para alinhar com a experiência de alta, visto que o visual era o mesmo dos contratos de benefícios, e a alteração está pronta para reteste. Renan Santos afirmou que um teste interno em produção seria possível até a fase de contrato emitido, mas evitariam a assinatura real. A equipe planeja testar em produção no final da tarde, desligando o recurso durante o feriado e o fim de semana, com foco em acompanhar poucos "leads" ([00:02:18](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.ns2h2xezul09)).
  - **Sugestão de Teste Interno Fechado e Contido em Produção**: Ronaldo Dias sugeriu realizar um teste interno fechado, como um "Family and Friends" Prodtech, para observar a política rodando em produção, já que as políticas de \*staging\* são apenas um simulacro ou "dublê" da realidade ([00:03:20](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.8rf0glyq6l4b)). Um teste mais fechado, seguido por um "Family and Friends" expandido na quarta-feira seguinte ao feriado, seria mais interessante para entender o comportamento das políticas em produção ([00:04:35](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.i91tf1szu60y)). Andre Sanches Baliulevicius concordou, mencionando que a equipe de motores de risco tem uma regra de evitar mudanças de política nas sextas-feiras devido a riscos de falhas no fim de semana ([00:05:35](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.vrmob4gejnh5)).
  - **Critérios para o Perfil Ouro e Controle de Usuários para Teste**: Para avançar bem na esteira de testes, os \*leads\* devem ter características específicas, como não ter débito e ser um exemplo de vistoria. A ideia é gerar o contrato e ver as condições, mas cancelar o \*lead\* antes da assinatura. Ronaldo Dias e Andre Sanches Baliulevicius discutiram a necessidade de controlar usuários específicos para o teste, sugerindo usar CPFs internos na PQ para retornar o perfil ouro ([00:06:46](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.g9l1xz4lv7bn)).
  - **\*\*Mecanismos para Forçar o Perfil Ouro e \*Bypass\* de Políticas\*\***: Gustavo De Paschoa Nolasco De Castro confirmou que é possível controlar o perfil ouro por lista de CPF ou presumir o perfil ouro usando uma variável RDG ([00:07:46](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.idt4zokghwcz)). Renan Santos perguntou se seria possível forçar o perfil ouro na PQ e, ao mesmo tempo, ignorar outras políticas (como as que pedem vistoria ou comprovante de renda), um processo chamado de \*bypass\*. Gustavo De Paschoa Nolasco De Castro confirmou que isso é viável, especialmente com o controle por lista ([00:08:52](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.pqcr5nspew)).
  - **\*\*Estratégia de Teste Gradual e \*Checklist\* de Pré-requisitos\*\***: Ronaldo Dias preferiu usar o \*bypass\* como plano B, priorizando ver a política rodando, mas Renan Santos sugeriu um plano gradual: se os primeiros testes rejeitarem todos os \*leads\*, eles poderiam usar o \*bypass\* para testar o restante da experiência ([00:09:50](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.e71uj970xpen)). Eduardo Maçan ressaltou a importância de um \*checklist\* de pré-requisitos para maximizar as chances de os voluntários passarem pelas políticas, a fim de gerar um grupo de \*leads\* que tenham 90% de chance de serem perfil ouro ([00:10:39](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.1jmicvqlyaq3)).
  - **Disponibilidade da Lista de Regras para Perfil Ouro**: Gustavo De Paschoa Nolasco De Castro mencionou que a lista de regras necessárias para o perfil ouro está disponível, e a PQ possui uma variável que tenta prever a chance de um \*lead\* ser perfil ouro ([00:11:40](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.k01bd0jxr6dc)). Tatiana Nogueira se comprometeu a traduzir e refinar essa lista de regras básicas em um formato mais simples para ser compartilhado com os potenciais voluntários ([00:12:38](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.t2dh0nga52xq)).
  - **\*\*Visão Geral do Segundo Marco e Dúvidas sobre Migração de \*Leads\*\*\***: Tatiana Nogueira apresentou o segundo marco de migração, que envolve migrar 1% dos \*leads\* PQ com perfil ouro. Marcos Masuchi questionou o que aconteceria se um desses \*leads\* enfrentasse um problema no meio do processo. Tatiana Nogueira esclareceu que, na primeira semana de teste, o \*lead\* será descartado por falta de estrutura de \*fallback\*, mas esta estrutura começará a ser desenvolvida na semana seguinte ([00:14:25](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.7m2qkls7kbqw)).
  - **\*\*Regras de Descarte e Transição para \*Fallback\*\*\***: Aurelio Saraiva questionou os momentos em que o \*lead\* será descartado ([00:15:15](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.90oacnhys2nq)). Tatiana Nogueira e Renan Santos explicaram que o descarte ocorrerá em caso de rejeição óbvia (como reprovação de crédito), erros no sistema (como falha na biometria ou estouro do limite de tentativas de Pix), ou quando for um \*lead\* "grayzone" (zona cinzenta). No futuro, os \*leads\* "grayzone" serão direcionados para o fluxo de \*fallback\* em vez de serem descartados ([00:15:56](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.gr9ko23ubjcy)) ([00:19:49](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.squuowgiub4f)).
  - **\*\*Mecanismo de \*Fallback\* e Recriação do \*Lead\*\*\***: A equipe discutiu como o \*fallback\* funcionará na prática, especialmente quando houver a formalização na esteira nova e as vendas na antiga ([00:18:36](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.fca266vsce0c)). Renan Santos esclareceu que, no processo de \*fallback\*, o \*lead\* da esteira nova é descartado sistemicamente, e o \*fallback\* cria uma nova ficha na esteira antiga, como se um \*lead\* tivesse acabado de entrar nela ([00:23:52](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.etlw6acpw8c8)). Isso evita que o consultor tenha que trabalhar com duas ferramentas simultaneamente, pois o \*lead\* é tratado na esteira antiga pelo MDO ([00:24:32](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.g2qv3i1vfblc)).
  - **\*\*Impacto do \*Fallback\* na Jornada do Cliente e Conversão\*\***: Eduardo Maçan enfatizou que, ao usar o \*fallback\* para a esteira antiga, o cliente é jogado para o início da esteira novamente, pois as fases não são equivalentes entre as duas ([00:27:21](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.y4gxmhet0lat)). Marcos Masuchi expressou preocupação de que isso possa ser um problema de conversão que precisa ser monitorado ([00:28:17](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.12zkfsyix1wi)). Tatiana Nogueira confirmou que isso será acompanhado de perto, pois a decisão de jogar o \*lead\* para o início se deve à complexidade de replicar o \*core\* da nova esteira na antiga ([00:34:03](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.fwq3xwsv7xt3)).
  - **\*\*Reaproveitamento de Informações no \*Fallback\*\*\***: A equipe discutiu o potencial de reaproveitar dados dos \*leads\* da nova esteira ao serem recriados na antiga ([00:28:17](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.12zkfsyix1wi)). Renan Santos detalhou que, no cenário de \*fallback\*, o consultor pode acessar a ficha no \*backoffice\* da nova esteira e baixar documentos (como RG ou CNH) para enviá-los manualmente ao MDO da esteira antiga, evitando que o cliente precise enviar novamente ([00:31:07](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.cq2lr8s7kbvt)). O único ponto que necessitaria de atenção seria a biometria, cuja solução manual não foi detalhada ([00:33:12](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.bzpfsn7u701a)).
  - **Necessidade de Melhorias no Processo de Documentoscopia**: Andre Sanches Baliulevicius apontou que as dificuldades na documentoscopia (tentativas esgotadas ou falhas) que levam a descartes devem ser analisadas, citando a experiência anterior com o consignado onde se ajustaram os \*timeouts\* e a quantidade de tentativas ([00:29:07](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.1sko6g6esek9)). Aurelio Saraiva perguntou sobre a estimativa de volume de \*leads\* que entrariam na nova esteira, com Tatiana Nogueira informando que a expectativa é de 1.100 a 1.200 \*leads\* PQ por mês no 1% de migração, com uma possível perda de 1 milhão ([00:30:17](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.tndm6jtluidg)).
  - **Componente de Residência e Otimização do Refluxo**: Guilherme Malinski apresentou o componente de residência, projetado para tratar o refluxo de clientes ([00:39:44](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.cxvl90dwzy1e)). Atualmente, 3,3% dos comprovantes estão fora da política, exigindo que os analistas de formalização transcrevam manualmente os dados para o MDO. O objetivo é utilizar o OCR (Reconhecimento Óptico de Caracteres) e a validação antifraude da fornecedora Certa para automatizar a extração de dados e a identificação do tipo de documento, minimizando a necessidade de intervenção manual ([00:40:52](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.hrt8ush8res6)).
  - **Desafios e Testes do OCR para Comprovante de Residência**: Há preocupações sobre a performance do OCR em diferentes documentos, já que o produto é novo e não foi testado internamente ([00:41:59](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.pcz2z5ojoahq)). Andre Sanches Baliulevicius e Eduardo Maçan sugeriram realizar um \*backtest\* para verificar o desempenho do OCR e sua capacidade de identificar o tipo de documento enviado ([00:43:07](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.s4rv21rksp09)). Aurelio Saraiva destacou a necessidade de agilizar o aditivo no contrato para incluir o OCR, já que o processo de contratação de fornecedores é demorado ([00:49:51](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.i90n1siep6bk)).
  - **Proposta para Autocorreção do Cliente e Automação da Esteira**: Discutiu-se a possibilidade de permitir que o cliente edite ou confirme seus dados de residência após o OCR. Aurelio Saraiva e Carolina Gancev argumentaram que a melhor usabilidade seria permitir que o cliente se autocorrigisse, evitando que o \*lead\* caísse em um fluxo manual. Andre Sanches Baliulevicius concordou que isso daria mais autonomia ao cliente e automatizaria a validação, já que a política poderia aprovar automaticamente após a correção do cliente ([00:50:30](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.t5gcebebq6vi)) ([00:53:21](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.onv7c3mm4znw)).
  - **Análise de Custos e Roadmap de Entregas**: Tatiana Nogueira solicitou a Guilherme Malinski uma análise de custo mensal entre manter o processo manual com analistas versus implementar as soluções automatizadas (OCR e validação) para o próximo encontro ([00:45:57](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.1dj41rtjf72l)). O \*roadmap\* prevê o fluxo de \*fallback\* no início do Q2 e a entrega completa, incluindo o componente de renda, até o início do Q3 ([00:39:44](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.cxvl90dwzy1e)).
  - **Necessidade de Inclusão do Cartão de Crédito no Q2**: Renan Santos levantou a necessidade de mapear a inclusão do cartão de crédito no Q2 devido a questões contratuais, embora Fabio Zveibil tenha tranquilizado a equipe, afirmando que a falta da oferta de cartão na nova esteira não é uma grande preocupação neste momento inicial de testes. O foco é garantir que o cartão não apareça na jornada original e não seja replicado na nova jornada, visto que a oferta de cartão ainda é um teste ([00:36:00](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.fficatd80zk)) ([00:37:52](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.kzl9k66eyp98)).
  - **Protótipo da Experiência do Cliente no Componente de Residência**: Guilherme Malinski apresentou um protótipo da experiência de captura do comprovante de residência, que inclui uma tela de introdução, a seleção e envio do documento, e uma tela de carregamento. Caso o OCR identifique um documento fora da política (como um boleto de negociação), o cliente será solicitado a enviar um novo comprovante imediatamente, evitando um refluxo manual ([00:56:34](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.zic8gznpfdbn)).
  - **Discussão sobre Contrato de Aluguel como Comprovante**: Guilherme Malinski iniciou a discussão sobre a construção de uma funcionalidade na \*hub\*, observando que ela adiciona muita complexidade ao componente, mas não especificou qual funcionalidade. Aurelio Saraiva levantou a curiosidade sobre o recebimento de contrato de aluguel como comprovante, e Rafaela Grochewski explicou que eles não recebem esse documento porque ele não possui dados de consumo, que são necessários juntamente com dados pessoais. Erika Miwa Takahama e Rafaela Grochewski confirmaram que a categoria do comprovante (como o boleto) deve ser especificamente de consumo ([00:59:06](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.5xfpbf376hs)).
  - **Reavaliação da Aceitação de Contratos de Aluguel**: Aurelio Saraiva questionou se o contrato de aluguel é relevante e se, ao identificarem um cliente enviando-o, deveriam encaminhar para análise manual, caso não fosse possível automatizar. Andre Sanches Baliulevicius apontou que, historicamente, a validação de contratos de aluguel era difícil devido à dificuldade em detectar adulterações, tornando contas de consumo o padrão mais fácil para verificar a autenticidade e o vínculo de endereço. Eles concluíram que é um bom ponto para reavaliar a aceitação de outros tipos de documentos e tentar incorporá-los ao fluxo automatizado de checagem ([00:59:54](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.7wiuhixacsrz)).
  - **Estratégias para Evitar Refluxo e Detalhar Erros**: Tatiana Nogueira mencionou que, para evitar o refluxo, haverá um detalhamento na tela de erro que permitirá atuar diretamente ali. Guilherme Malinski introduziu outro potencial refluxo, o do \*Greyzone\*, que ocorre quando um documento é enviado e é considerado "não passante". Para resolver isso, eles teriam que conversar com os times de \*orchestrator\* e API para tentar resolver o \*Greyzone\* na experiência de residência, antes da \*hub\* de envio, garantindo que a consulta à política não fique no componente \*trust\*, já que a política não é universal ([01:00:49](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.23kiojm9zm7y)).
  - **Flexibilidade da Política e Experiência do Cliente**: Tatiana Nogueira sugeriu que, se não for possível resolver o refluxo do \*Greyzone\* imediatamente, a \*hub\* deve ter um mecanismo para que o cliente envie um novo comprovante, sendo direcionado para o componente. Aurelio Saraiva reforçou que a política não deve ser vinculada à experiência e deve ser flexível, permitindo que eles executem a política antes da assinatura do contrato, se desejarem. Guilherme Malinski confirmou que o sistema não segura o cliente pelo resultado da política, apenas garante que o documento foi enviado, permitindo que eles sigam para as próximas etapas, como residência, renda e contrato ([01:02:09](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.sps15pjqf5qj)).
  - **Resultado do Teste de Usabilidade e Regras de Comprovante**: Erika Miwa Takahama compartilhou os resultados do teste de usabilidade, indicando que as pessoas não leem as regras sobre o tipo de comprovante, o que pode levar a erros de envio. Eles planejam resumir o texto das regras e dar mais destaque ao que é importante e à seleção do arquivo, além de deixar as mensagens de erro mais claras. Tatiana Nogueira e Andre Sanches Baliulevicius concordaram que o ganho pode estar na tela de erro, que as pessoas leem quando algo realmente dá errado ([01:02:55](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.5pmb194t6rrn)).
  - **Próximos Passos e Agenda**: Tatiana Nogueira encerrou a discussão confirmando que a evolução das frentes do Q2 está em andamento. Na próxima semana, eles planejam apresentar como evoluir o percentual de \*lead\* no Q2 e Q3, dar um foco no tema de agentes de IA, e se possível, discutir o componente de vistoria ([01:03:50](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.s76k6rosjp4d)). Eduardo Maçan mencionou uma reunião de alinhamento posterior e solicitou o fechamento da lista de pré-requisitos. Aurelio Saraiva pediu para antecipar o horário da reunião de \*core components\*, conflitando com um compromisso ([01:04:35](https://docs.google.com/document/d/1IcnIhdrZaBNuXN9uCrjmpglmNRVQP3RkBqbXMo30kqA/edit?ouid=108913238464406425154#heading=h.3jk6dso52arl)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=q7gg5N_RkXRr_zNM5UQvDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 17 de abr. de 2026

## GT Estratégico Novo AE - Transcrição

### 00:00:00

   
**Eduardo Maçan:** a gente vai começar a desenhar o teste de eh family and friends. Eh, acho que seria legal a gente já ter um elenco ali do dos pré-requisitos que essas pessoas eh precisam eh satisfazer para ser considerado o perfil ouro, né? E a gente já agendar para semana que vem. Se eu acredito que semana vai ser mais curta, mas dá pra gente fazer, sei lá, de repente pegar no BPM uma lista ali de de candidatos para ajudar a gente no no teste e tentar já fazer isso na na próxima semana. A gente pode discutir mais pro finalzinho da da reunião depois do dos detalhamentos que  
**Tatiana Nogueira:** facilitaria bastante.  
**Eduardo Maçan:** eu Sim. M.  
**Ronaldo Dias:** Masuk, você quer  
**Marcos Masuchi:** Eu eu quero rapidinho, não sei se agora é o melhor momento,  
**Ronaldo Dias:** publicar?  
**Marcos Masuchi:** mas senão eu pergunto depois quando vocês estiverem falando sobre imigração. Eu tenho algumas dúvidas sobre migração do cliente ouro, tá? Aí vinculando na discussão que a gente teve ontem do de CJ Tools, tá? Mas pode ser depois. M.  
**Tatiana Nogueira:** Acho que a gente pode dar então um overview aqui da primeira entrega, que daí não tem nem slide, mas a gente falar o que evoluiu essa semana.  
   
 

### 00:01:10

   
**Tatiana Nogueira:** Daí o Renan entrou agora e aí a próxima, o próximo slide é o que eu mostrei para você, masuk contrando e aí acho que entra no zoom do perfil ouro se encaixa com a sua pergunta. Eh, Renan, você quer dar um overview aqui?  
**Renan Santos:** Sim, a gente a gente já tava funcionando ontem, a gente chegou até a etapa de contrato, conseguiu passar por todas as etapas, tá? Eh, teve um probleminha na pós assinatura, então a gente conseguiu gerar o contrato, contrato emitido, a gente recebeu os dados ali para tirar isso tudo testem staging, tá? E e de ontem, final da tarde, a gente tava puxando algumas correções, correções visuais, algumas correções para ter alguma melhoria de experiência pro cliente ali. E a gente tá aplicando agora cedo, o time tá em sala lá. Ah, retestando, tá? Então, a gente aplicou essas correções, vai retestar agora. Eh, tela de oferta, tá funcional. O, acho que todas ali tem um pequeno probleminha de uma tela de Pix para um cenário específico só que a gente tá investigando ainda, que acho que é um um dos itens que tá pendente, tá? e de contrato. O contrato tá funcional, mas tem uma alteração de experiência que a gente vai testar ainda.  
   
 

### 00:02:18

   
**Renan Santos:** A gente já fez alteração. Eh, como a gente tá usando o mesmo visual de contrato de benefícios, o texto que tá lá, que é um texto mais voltado para benefícios, não comporta muito bem o a experiência de alta, né? Tipo, com texto de alta. E então a gente tá fazendo uma alteração lá textual, a gente já bateu com designers ali para fechar. Seria só retestar mesmo. Eh, não surgindo nada novo e algum problema novo agora seria só no contrato mesmo, pós assinatura, emissão. A gente quer fechar um contrato primeiro, assinar ele para ver se o o trâmite ali de onboarding, que a gente chama para glow, né, para pós-ordenação, tá funcional. Eh, a gente já teria finalizado assim para para o teste de produção. Já até seria possível já testar em produção, tá? Mas como o contrato se bem que é eh porque o a gente testou até a fase do contrato emitido, tá? Um possível teste em produção interno seria até essa fase que a gente iria. A gente obviamente não assinaria o contrato para evitar fechar de fato o o uma contratação ali, tá?  
**Tatiana Nogueira:** Boa. Mas a ideia é a gente testar hoje mais pro à tarde em produção e aí a gente desliga por conta do final  
   
 

### 00:03:20

   
**Renan Santos:** Eh,  
**Tatiana Nogueira:** de semana, feriado e a gente religa,  
**Renan Santos:** isso a gente tem essa possibilidade daí de abrir pra produção para cliente final já,  
**Tatiana Nogueira:** né? Amen.  
**Renan Santos:** eh, deixar passar alguns leads e acompanhar, tá? Como é um primeiro teste, eh, eu sugeriria passar poucos leads, mesmo que ele não chegue até o perfil ouro, porque a gente sabe que é difícil que ele vá até o final da esteira, né? né, num r tão pequeno de de pessoas ali. Eh, e aí a gente pode listar só esses links que passarem para, sei lá, talvez na semana que vem com um consultor puxar na estantiga para para tratar, porque o mais provável é que esse lad seja descartado em alguma fase, tá? Mas a gente consegue já ter uma noção assim de até que até que etapa esse cliente chegou, enfim.  
**Ronaldo Dias:** Eu tava até conversando antes com maçã. Eu tem uma sugestão aqui que vai numa linha eh um pouco diferente. Eu acho que hoje à tarde a gente poderia fazer um teste interno nosso, tipo um um Fring Friends, eh, Prodtech, alguma coisa assim, tá? Eh, pra gente ver em produção, porque assim, as políticas em stagem, elas não são as políticas de verdade, elas são uma uma versão, a gente chama de moque, né?  
   
 

### 00:04:35

   
**Ronaldo Dias:** É um simulacro. Eu não sei qual que é a tradução exata de moque, o português aqui, desculpa aí,  
**Tatiana Nogueira:** protótipo.  
**Ronaldo Dias:** gente.  
**Tatiana Nogueira:** Não sei se é isso.  
**Ronaldo Dias:** O quê? Qual seria? Um dublê.  
**Tatiana Nogueira:** Acho que é um protótipo  
**Ronaldo Dias:** É um dublê. É um dublê do que seria de verdade ali, né? Então, eh, eu acho que seria um teste mais fechado nosso, seria mais interessante, tá? Eh, paraa gente ver a política rodando, se a gente conseguir alguém com perfil, eh, seria bem legal. Eu acho que talvez, sei lá, o meu pode bater aqui, acho que tem que entender mais o detalhe. Eh, dando certo, eu acho que talvez seria legal a gente avançar talvez com Family Friends, eh, um pouco mais expandido, que acho que é na linha do que o Maçã trouxe. Eh, ficou um dia, sei lá, deu tudo certo hoje no nosso teste aqui, na quarta, terça-feira e feriado, né? Talvez na quarta a gente roda esse FM frames um pouco mais expandido e aí se lá depois a gente expandiria num público maior, porque acho que isso também vai dando insumo pra gente entender como as políticas também estão se comportando em produção.  
   
 

### 00:05:35

   
**Ronaldo Dias:** Acho que o André, não sei a visão dele ali, mas eh timeores é bem complexo,  
**Andre Sanches Baliulevicius:** Sim.  
**Ronaldo Dias:** né? é difícil de testar realmente pela pela natureza eh da da solução. Então, ter esse acompanhamento mais contido em produção, eu acho que é melhor.  
**Andre Sanches Baliulevicius:** É, sua fala me deu bastante conforto, na verdade, eu ia comentar, porque a gente tem até uma regra aqui em motores, não muda nada para de política em produção na sexta-feira, porque antes a gente fazia isso e faz pouco mais de seis meses que não faz mais, porque já aconteceu da gente virar, achar que tá tudo Tudo bem, porque não pegou algum erro, algum problema marginal e no final de semana estoura alguma coisa, né? Então a gente quando chega na sexta-feira a gente sempre evita, a não ser que seja combinado, a gente vai fazer o room,  
**Tatiana Nogueira:** Bom,  
**Andre Sanches Baliulevicius:** vai ficar todo mundo no sábado, no domingo acompanhando, daí a gente vira. Mas é o caso, né?  
**Tatiana Nogueira:** não. Tá bom. Então daí à tarde eu vou dependendo a gente tenta até com comigo. Não sei se dá certo a gente tenta lá.  
   
 

### 00:06:46

   
**Ronaldo Dias:** Boa. Eh, acho que aqui o o detalhe é tem que ter as pra gente poder avançar bem na esteira,  
**Tatiana Nogueira:** É,  
**Ronaldo Dias:** teria que ter as características de batede,  
**Tatiana Nogueira:** não pode ter que não pode ter débito, né? Não, dono.  
**Ronaldo Dias:** tem que ser exemplo de vistoria, todo o processo ali pra gente conseguir passar a esteira como um todo. a gente não assinaria porque aí aí já tá em produção, né? Então é de verdade mesmo, não dá para assinar, senão se compromete. Mas acho que até o momento de gerar o contrato, ver as condições e a gente cancela o leíd ali, tá? Eh,  
**Eduardo Maçan:** que eu tava sugando.  
**Ronaldo Dias:** e aí a ideia seria faz isso e desliga depois, tá? Aí depois, André, eu acho que a gente precisaria até a gente até pensou em aproveitar um pouco do fórum aqui para combinar onde como que a gente poderia fazer esse controle de usuários específicos. A gente pensou numa ideia de colocar CPFs específicos na PQ retornando como perfil ouro. Aí não sei se eu acredito para vocês, talvez seja até um ajuste simples. Se vocês não conseguirem fazer, a gente tenta puxar do nosso lado aqui, tá?  
**Andre Sanches Baliulevicius:** infelizmente o tá aqui,  
   
 

### 00:07:46

   
**Ronaldo Dias:** pra gente ter uma lista visto ele na Cal a gente consegue responder  
**Andre Sanches Baliulevicius:** ó. já levantou a mão, mas acho que dá para fazer uma lista.  
**Gustavo De Paschoa Nolasco De Castro:** Pô, e aí, gente? Eu tô conectando o PC aqui, aí eu já ligo a câmera. Mas acho que dá, dá pra gente fazer via lista e dá pra gente fazer também, aproveitando aquela variável que a gente colocou de presumir o cara que ele é perfil ouro com RDG pequeno também. Qualquer uma das duas eh linhas que a gente seguir, acho que a gente vai estar bem seguro, tá? O único ponto é que quando a gente faz previsão do CPF, provavelmente esses CPFs vão ser internos, né? Então, talvez só isso que eu fico um pouco preocupado de como a gente consegue forçar ou testar em si, mas de resto, qualquer uma dessas duas soluções são super simples da gente fazer aqui do nosso lado, tá? Mas aí, enfim, é só um ponto que eh é aquela coisa, a gente liga e aí ao final do dia a gente desliga ou depois do período de teste, a gente já segue com o rollback da das regras, tá?  
   
 

### 00:08:52

   
**Ronaldo Dias:** Essa seria essa ideia mesmo, tá? que eu tava sugerindo.  
**Renan Santos:** Boa. Uma dúvida, considerando que agora a gente tem tudo com política ali na Estra Nova, né? Se a gente precisasse forçar, a ideia seria o IPS primeiro pelo pelo CPF na PQ, né? PQ decide ali se o senhor vai para ou não. Eh, pelo menos ela decide eligibilidade, né? Seria um primeiro momento, só que a gente pode colocar um CPF, alguém interno, passar pela análise de crédito, mas chegar lá e sei lá, pedir vistoria ou pedir comprovante de renda, a gente consegue dar um bypass nessas outras políticas também ou daí fica muito complexo mexer em mais de  
**Gustavo De Paschoa Nolasco De Castro:** Não dá para fazer sim. Não dá para fazer sim.  
**Renan Santos:** M.  
**Gustavo De Paschoa Nolasco De Castro:** Eh, o único ponto é que assim o se a gente fizer no controle de lista é mais fácil. A gente fizer para fazer alguns mini deploys aqui, mas dá para fazer, não é nada fora da da caixinha. Eh, no RDG fica um pouco mais difícil de fazer, mas dá para fazer também. Mas de qualquer forma, qualquer uma das duas soluções é bem tranquilo da gente fazer, não tem problema nenhum.  
   
 

### 00:09:50

   
**Ronaldo Dias:** Eh, eu só usaria essa como plano B, Renan, porque eu queria ver a política rodando também, né? Então,  
**Renan Santos:** Sì,  
**Ronaldo Dias:** se a gente se a gente força muito ali na política para cair no cenário,  
**Renan Santos:** sì,  
**Ronaldo Dias:** a gente acaba não testando ela, né?  
**Renan Santos:** isso, isso.  
**Ronaldo Dias:** Eu acho que é legal prevalidar a solução como um todo. Se a gente conseguir, se não tiver jeito, é melhor melhor do que nada. Mas se a gente conseguisse um cenário  
**Renan Santos:** É, mas eu pensei, eu pensei em algo gradual mesmo, tipo, faz o primeiro teste, se ninguém passar, putz, a gente viu que as a rejeição tá funcionando, né? A política tá observando que tem que observar para rejeitar, mas pra gente poder ver o rest da experiência, política de contrato, outras políticas, a gente conseguiria fazer um bypass, né?  
**Eduardo Maçan:** Por isso que eu tava  
**Gustavo De Paschoa Nolasco De Castro:** É, é, antes por um primeiro teste mesmo, porque a gente já tá com as telemetrias funcionando com as variáveis novas, né? Aí, então tudo que for de teste a gente já consegue colocar isso dentro para acompanhar. Já tá sendo feito uma parte, já já foi feita, né?  
   
 

### 00:10:39

   
**Gustavo De Paschoa Nolasco De Castro:** Mas a gente consegue consegue acompanhar bem rápido, tá? Vocês acompanhando via data do Dog ali com que vocês já tem, mas seja na telemetria da própria política que a gente já pega isso de forma online. He.  
**Eduardo Maçan:** E é por isso que eu tava perguntando para vocês. a gente tenha um checklist do que a pessoa precisa ter pra gente maximizar a chance dela passar pelas políticas que a gente tem, porque eu acho que esse é eh a gente precisa ter esse grupo que a gente meio que tem certeza que vai passar e alguns que eventualmente não vão, a gente pode estender para poder, né, fazer a, não digo para testar uma política específica, tal, mas pra gente ver esse fluxo funcionando inteiro, né? Eh, a gente tem essa lista, tipo, se a pessoa tiver isso, isso, isso, isso, isso e isso, ela é um candidato com 90% de chance de ser perfil ouro pra gente para poder gerar essa massa, né?  
**Gustavo De Paschoa Nolasco De Castro:** Boa.  
**Eduardo Maçan:** Que de repente até no próprio BBM que tem um, é um lugar que tem bastante gente, a gente poderia até pedir, como já foi feito no passado, alguns voluntários.  
**Gustavo De Paschoa Nolasco De Castro:** Uhum.  
   
 

### 00:11:40

   
**Gustavo De Paschoa Nolasco De Castro:** Acho que previsão, eh, a gente tem a lista do que que é necessário. Eh, previsão a gente talvez consiga gerar, talvez seja um pouco mais difícil, mas a gente consegue gerar também. Eh, mas na política, uma só para você ficar sabendo, ali na PQ, a gente colocou uma variável também que ela tenta prever a chance do cara ser perfil ouro ou não. E a gente deixa e são composta por regras que fazem parte do perfil ouro, só que a gente colocou na PQ que são regras gratuitas, ou seja, não tem nenhum impacto dentro do fluxo. A gente colocou essa variável e a ideia dela é a gente tentar chegar o mais perto possível, desde que não tenha impacto no na esteira. no no funil no geral, né? E aí a gente utilizar isso pro pro para até como um direcionador da arquitetura. Então, prever é um pouco mais difícil, mas ali dentro da PQ a gente já consegue utilizar essa variável também como um balizador para nova arquitetura,  
**Eduardo Maçan:** É porque eu também não queria chegar a gerar, sei lá, 1000, exagerando aqui, 1000 voluntários,  
   
 

### 00:12:38

   
**Gustavo De Paschoa Nolasco De Castro:** né?  
**Eduardo Maçan:** sabendo que a gente só precisaria 10 ali dos 1000 que vão passar. Então, se a gente pudesse falar, olha, quem tiver nessas condições, pudesse voluntariar pra gente fazer o teste, acho que seria uma coisa mais direcionada e menos frustrante para todo mundo.  
**Aurelio Saraiva:** Че?  
**Gustavo De Paschoa Nolasco De Castro:** Tá, a lista, essa lista de regras e componentes, enfim, a gente também tem. Eu só atualizo aqui e compartilho com o pessoal.  
**Tatiana Nogueira:** É, eu tava,  
**Gustavo De Paschoa Nolasco De Castro:** Pelo menos isso n Ah,  
**Tatiana Nogueira:** eu já abri aqui,  
**Gustavo De Paschoa Nolasco De Castro:** beleza.  
**Tatiana Nogueira:** acho que é esse aqui. Eh, eu, eu vou tentar deixar ela de um jeito mais eh que dê para entender, porque tem bastante política que roda, né? Então, isso aqui acho que a gente pode traduzir, mas tem as regras básicas de tipo, ah, não precisa vistoria, mas quem que vai saber a se eu preciso de vistoria ou não, né? Então, acho que a gente pode tentar dar uma traduzida. Eu vou usar o o cowork lá, o a Cláudia e aí eu falo com você.  
   
 

### 00:13:31

   
**Tatiana Nogueira:** no lasco qualquer coisa só para você me ajudar a refinar,  
**Gustavo De Paschoa Nolasco De Castro:** Fechou. Fechou.  
**Tatiana Nogueira:** tá bom? Boa.  
**Gustavo De Paschoa Nolasco De Castro:** Mas aquela lista que você abriu aí da nova arquitetura tá completinha já.  
**Tatiana Nogueira:** É,  
**Gustavo De Paschoa Nolasco De Castro:** Tá.  
**Tatiana Nogueira:** é, eu acho que ela tá redonda, tá bom?  
**Gustavo De Paschoa Nolasco De Castro:** Yeah.  
**Tatiana Nogueira:** Mas aí eu dou uma traduzida nela e valido com você, tá? Para repassar pros paraas pessoas.  
**Eduardo Maçan:** É, se a gente conseguir, sei lá, cinco regras principais pra gente poder passar para as pessoas também numa lista muito grande,  
**Tatiana Nogueira:** Eh,  
**Eduardo Maçan:** nem  
**Tatiana Nogueira:** isso tem que ser alguma coisa bem simples. Pode deixar. E aí, hoje, Ronaldo, Renan, a gente tenta ver se os nossos aqui daria certo, sei lá. Vamos ver se só para já conseguir testar hoje. Então beleza. Primeiro milestone, é isso. Avançamos essa semana, tiveram alguns pontos de correção, conseguimos sair do outro lado. Agora é de fato, finalmente a gente colocar a introdução ali para coletar ali a experiência do cliente e ver se tem alguma outra oportunidade.  
   
 

### 00:14:25

   
**Tatiana Nogueira:** Falando do segundo Melson, eu fiz esse slide aqui só para tangibilizar um pouquinho melhor o nosso planejamento. Então, eh, a nossa ideia aqui. E aí, Mazu, quando você achar que for o momento para fazer sua pergunta, pode.  
**Marcos Masuchi:** Deixa eu fazer agora. Então,  
**Tatiana Nogueira:** Quer fazer? Então,  
**Marcos Masuchi:** a gente faz no Q1,  
**Tatiana Nogueira:** bora.  
**Marcos Masuchi:** a gente vai migrar 1% dos leads PQ, certo? Com perfil ouro.  
**Tatiana Nogueira:** Isso, isso mesmo.  
**Marcos Masuchi:** É isso. Eh, aí a minha dúvida era a seguinte, se esse, eu tenho dúvida, duas dúvidas, na verdade. Se esse lead ele tem algum problema no meio da da da etapa, o que que vai acontecer com ele? Ele vai ter o fall para ser atendido pelo MDO nesse  
**Tatiana Nogueira:** Hoje, essa semana,  
**Marcos Masuchi:** caso.  
**Tatiana Nogueira:** ele vai ser descartado, então que é o que eu coloquei aqui, porque a gente não vai ter a estrutura de falla,  
**Marcos Masuchi:** Tá bom, beleza.  
**Tatiana Nogueira:** a gente vai desenvolver isso semana que vem.  
**Marcos Masuchi:** Que ela fica no T2 aí, como tá pouquinho,  
**Tatiana Nogueira:** Vai começar a desenvolver semana que vem.  
**Marcos Masuchi:** tá tá validado.  
   
 

### 00:15:15

   
**Marcos Masuchi:** Aí Webber e o Lucas estão tranquilos de que de que a gente descarta.  
**Tatiana Nogueira:** Pode ter uma pedra.  
**Marcos Masuchi:** Beleza? Aí quando a gente desenvolver a estrutura de fallback na semana que vem,  
**Tatiana Nogueira:** Isso,  
**Marcos Masuchi:** aí sim, aí ele cai pro ele cai pro FBC para ser atendido pelo MDO.  
**Tatiana Nogueira:** exatamente.  
**Marcos Masuchi:** Aí quando tiver a formalização na na esteira nova, ele vai paraa formalização na estera nova, certo? Por um conor formalização na estera nova e quando tiver o vendas na estera nova, ele vai para vendas na esteira nova. Esse fallback ele vai ele vai mudando, ele vai transicionando ao longo do tempo. Fala aí,  
**Tatiana Nogueira:** Isso mesmo. M.  
**Marcos Masuchi:** Auréliia.  
**Aurelio Saraiva:** Ô, ô, Tati, uma dúvida. Eh, eh, e que o momento que a gente vai descartar o lead, sabe? Aí eu que eu entendi isso.  
**Tatiana Nogueira:** Tá, vai depender, tá?  
**Marcos Masuchi:** E Tati,  
**Tatiana Nogueira:** por exemplo,  
**Marcos Masuchi:** desculpa,  
**Aurelio Saraiva:** Mir  
**Marcos Masuchi:** desculpa,  
**Tatiana Nogueira:** pode falar  
**Marcos Masuchi:** porque minha pergunta tem tem a ver com essa do Aurélio.  
   
 

### 00:15:56

   
**Marcos Masuchi:** O a minha dúvida é só para você já responde as duas coisas juntas, é nesse processo nosso de migração, como que você vai identificar que um lead ele precisa cair pro atendimento paraa formalização? Porque eu tô falando daquele período onde você vai ter formalização novo e vendas no antigo. Como que você sabe que o cliente é um lead que você vai pescar para formalização no antigo e para vendas novo? Aí tem eu só interrompi você porque acho que tem a ver com esse ponto que o Aurélio falou,  
**Tatiana Nogueira:** Tá,  
**Marcos Masuchi:** como é que você identifica o lead, né? M.  
**Tatiana Nogueira:** tá. Eu vou responder aqui, mas Renan vai me ajudando aqui, tá? Eh, então quando o LD primeiro, né, o Aurélio perguntou aqui, eh, quando que ele vai ser descartado, né, enfim, vai depender da etapa. Então ele, se ele foi descartado em Greyzonia, deu, passa por análise de crédito, deu Greyzonia, eu vou ter essa regra cadastrada inicialmente que deu grezone é descartado. Na próxima entrega, quando eu tiver fallback eu vou ver que ele é grayzone, eu não vou mais descartar, eu vou jogar pro fluxo de fallendo.  
**Aurelio Saraiva:** Tá, mas mas mas assim de só comentar,  
   
 

### 00:16:57

   
**Tatiana Nogueira:** Pode falar que pode ser.  
**Aurelio Saraiva:** mas OK. do Grayzone, o de Grayon, tá claro pro meu descarte,  
**Tatiana Nogueira:** Tá bom.  
**Aurelio Saraiva:** tá? Eh,  
**Tatiana Nogueira:** Uhum.  
**Aurelio Saraiva:** mas a gente vai deixar o lead seguir até a etapa de contratação final.  
**Tatiana Nogueira:** Pode. E aí outros cenários que ele pode ser  
**Aurelio Saraiva:** A gente não vai descartar, a gente não vai descartar propositalmente antes de,  
**Tatiana Nogueira:** descartad.  
**Aurelio Saraiva:** por exemplo, antes do pagamento do cliente.  
**Tatiana Nogueira:** Posso descartar se tiver refluxo.  
**Aurelio Saraiva:** Se não, se tiver refluxo,  
**Tatiana Nogueira:** Se Isso não.  
**Aurelio Saraiva:** mas se tiver tudo certo, se ele se ele ele ele vai seguir,  
**Tatiana Nogueira:** Daí ele vai isso aí.  
**Aurelio Saraiva:** vai pagar para passar, né? Ah, tá. Não, beleza. Porque eu acho que esse que é o ponto aqui,  
**Tatiana Nogueira:** Sim.  
**Aurelio Saraiva:** né? Eu acho que a gente tem que deixar passar o leíd para poder eh pegar o fluxo completo,  
**Tatiana Nogueira:** Não, a gente vai deixar isso.  
   
 

### 00:17:30

   
**Aurelio Saraiva:** né? É que deu a entender que a gente vai descartar,  
**Tatiana Nogueira:** Isso não.  
**Aurelio Saraiva:** né? Eh,  
**Tatiana Nogueira:** Ah, tá. Não, só vai descartar.  
**Aurelio Saraiva:** em detalhe momento e não vou deixar chegar até o final,  
**Tatiana Nogueira:** Sim. Bom ponto. Eu vou colocar aqui o detalhamento quando que vai ser descartado,  
**Aurelio Saraiva:** sabe?  
**Tatiana Nogueira:** né? Eh, eh, são leitads grezone, não elegível ao perfil ouro ou eh com refluxo, refluxo na nova esteira, tá? E aí eh como que a gente vai identificar isso? que o Renan pode explicar um pouquinho mais tecnicamente, mas eh a gente vai identificar que o que o cliente teve o problema e ele vai ter a marcação que ele é um lead da nova esteira. Então ele vai ser descartado com motivo genérico, eh a gente vai saber que ele é da nova esteira para sinalizar na esteira atual que deu problema e a gente vai eh tratar ele na no fluxo de fall.  
**Marcos Masuchi:** Então, Tati, mas mas imagina a situação eu tenho formalização no portal de operações novo, estera nova e eu tenho Tenho vendas no MDO antigo. Eu tô nessa situ tô no tô no final do Q2 que vai ser assim.  
   
 

### 00:18:36

   
**Marcos Masuchi:** Aí eu entendi eu eu eu identifiquei que esse lead ele teve um problema. Ele vai derivar para um para um ser humano que vai ter acesso a essas duas ferramentas. É isso? E aí o ser humano identificar se ele  
**Tatiana Nogueira:** Isso, isso mesmo. É, isso a gente não alinhou ainda com o comercial, tá? Eh, não sei se o comercial vai querer ter um time que vai ficar cuidando da nova esteira e um time que vai ficar com a esteira atual, tá? Eh, mas a gente vai conseguir identificar. por exemplo, é um lead que deu problema na biometria. Aí eu vou ter o portal de operações para tratar um refluxo de de biometria. Eh, eu vou ter cadastrado essa regra que quando for refluxo desse dessa desse ponto de vistoria, biometria, enfim, dá para ir pro para para continuar na nova esteira. Agora, é um grayzone que eu só vou resolver lá na frente, continua sendo eh derivado para esteira a atual. Fala aí, Renan.  
**Renan Santos:** Boa. Indo primeiro na linha do que o Aurélio trouxe ali, a princípio a gente tava planejando descartar em qualquer erro, rejeição, né? Eh, geralmente, e assim, pessoa foi reprovada em crédito, rejeitada em crédito, essa é mais óbvio, a gente não consegue nem passar pela experiência porque que foi reprovado em crédito, não consegue passar, não tem opção de oferta disponível também não vai passar,  
   
 

### 00:19:49

   
**Renan Santos:** então seria um descarte inicial ali. Eh, qualquer isenção que ele não seja isento, então não é dono do veículo, não é isento de renda, residência e vistoria, vai ser descartado e eh vai dar erro, né? da rejeição ali na de alguma política, a gente vai descartar. A gente chegou até a tela de oferta. Na tela de oferta não tem erro, tá? Ela é uma oferta, é uma, é uma tela de cliente ali, documentoscopia e biometria, que são as telas seguintes. A gente tem o ATP, documentoscopia e biometria. Essas telas também são basicamente do cliente, não tem erro ali. Documentoscopia é a única que vai ter uma análise rodando em background ali, enquanto o usuário tá em tela, tá? Eh, e o Pix também. Eh, aliás, desculpa, a biometria pode ter erro, né? Porque biometria tem a questão das tentativas e tudo mais. Então, se der erro ali na tentativa de biometria, a gente teria que descartar. Não tem como reiniciar, né? Tipo, uma nova intenção. Eh, tela de Pix também é possível que dê erros. A gente tem uma limitação de quantas vezes a pessoa pode tentar e tal.  
   
 

### 00:20:47

   
**Renan Santos:** Então, esse tipo de erro de tela que o cliente retenta e acaba as tentativas disponíveis, vai gerar um erro no sistema. a gente vai descartar esse cliente. Eh, no geral, se ele passar por tudo isso, o descarte geralmente vai acontecer ali no neuromer, que pode descartar esse cliente automático ou política de contrato, que é a que vai confirmar mesmo que o lead é um perfil. Seria o eh qualquer desses cenários a gente descarta, tá? Vai variar um pouquinho eh pelo momento que ele tá, né? Mas a princípio a gente pegou os três ali, erro, rejeição, agorizou. O erro eu tô colocando aqui é se eu bater no birô externo, o birô tá fora, vai retornar um erro. Se tá com erro, a gente não retenta. Descarte. Primeira versão vai ser isso, tá? Aí, entrando um pouco na dúvida do Mazuk, acho que na prática sempre que o lead precisar de uma feature que eu ainda não tenho na nova, eu tenho que direcionar a plantilha. Eh, então no começo aqui qualquer refluxo, eu ainda não tenho formalização, por exemplo, qualquer refluxo, qualquer GR zone, eu não consigo atender. Eh, uma vez que eu tenho a estrutura para formalização, GRON, eu já consigo atender, consigo que alguém tipo, ah, beleza, preciso uma pessoa humana ali validar se o documento tá certo, validar a vistoria, consigo atender.  
   
 

### 00:21:54

   
**Renan Santos:** Se formalização entender que eh eu preciso de informação do cliente, que hoje eu preciso de um de alguém de comercial para entrar em contato com o cliente, eh, ele teria que descartar a ficha. descarta a ficha. Essa ficha teria que ser passar pelo processo de fallback, né, ser recriada na esteira anterior, porque é uma fature que eu não tenho, ainda não tenho a feature de entrar em contato com o cliente via um ser humano. Se a gente tiver uma feature ali junto com a formalização de resolver em tela, por exemplo, n serviço, eu posso, sei lá, marcar alguma coisa no backoffice. Essa marcação de pendência, né? Preciso de uma foto nova de comprovante de renda. marca essa pendência e a gente tem alguma automatização que manda pro WhatsApp, e-mail, cliente volta pra hub, sobe na hub de novo, eu não preciso de uma atuação do comercial para esse processo. Então acho que conseguiria seguir. Se eu não tivesse a feature, eu teria que voltar para est anterior. É basicamente sempre que eu não tiver a feitature ali, a gente tem que ter esse processo de fallback. E aí isso vai sendo adaptado, né? O fallback inicialmente vai ser para qualquer cenário de grone, qualquer cenário que dê erro ou grayzone daí, né?  
   
 

### 00:22:52

   
**Renan Santos:** que rejeição, se a gente já rejeitou aqui, a probabilidade de rejeitar na esteira antiga é grande. Então qualquer cenário de erro ou grezone, eu posso recriar o leit e a gente vai adaptando essa regra conforme novas features dentro.  
**Marcos Masuchi:** É, é que a minha dúvida é se, é que quando for, quando você jogar para est antiga, ele cai no fall e cai numa pessoa, imagino que essa pessoa, imagina que a estratégia seja uma uma pessoa de cair, né? Voltou?  
**Renan Santos:** Não tá, tá, estamos ouvindo.  
**Marcos Masuchi:** Tá legal. Imagina que a estratégia seja não segmentar a operação, não especializar. Todo mundo ali vai ter, imagina que todo mundo vai ter acesso ao portal. Pera, deixa, desculpa, deixa eu só explicar direito, não passo para trás. final de Q2, quando o portal de operações estiver polugado já na na nos componentes novos, tá? De formalização, só formalização, vendas não. Você identificou um lead que tem que jogar para fallck, aí você jogou para fallck. Aí vai ter um ser humano lá que eu imagino que vai ter que abrir duas telas, então uma para formalização nos componentes novos e uma o MDO na esteira antiga para dúvidas de vendas.  
   
 

### 00:23:52

   
**Marcos Masuchi:** E aí essa pessoa é quem vai identificar qual o problema do cliente, certo?  
**Renan Santos:** Não, quando a gente fizer o fall, o lead da esteira nova, ele é descartado. Então, o que tem de informação no backoffice, o que tem de coisas do backoffice ali, isso já não tem mais.  
**Marcos Masuchi:** Não,  
**Renan Santos:** que a gente faz  
**Marcos Masuchi:** mas tô falando no fim de Q2.  
**Tatiana Nogueira:** Sim,  
**Marcos Masuchi:** Mas tô falando no final de  
**Tatiana Nogueira:** mas ele vai ter que trabalhar com duas ferramentas. Assim, por exemplo,  
**Marcos Masuchi:** Q2.  
**Tatiana Nogueira:** vamos supor que não tem separação de time.  
**Renan Santos:** não.  
**Tatiana Nogueira:** O mesmo consultor, ele pode tratar um lead da nova esteira quanto um lead da esteira atual.  
**Marcos Masuchi:** Perfeito.  
**Tatiana Nogueira:** Ele vai ter que acessar MDO e portal de operações  
**Marcos Masuchi:** Só que, só que o Renan falou agora que vai ser descartado, mas eu entendo que no final de Q2 não vai poder ser descartada, porque a gente vai começar a aumentar o percentual, certo?  
**Tatiana Nogueira:** nesse  
**Renan Santos:** É que o é que o descarte ele é sistêmico, tá? Eu vou descartar uma ficha que é a ficha na esteira nova e o callback ele cria uma ficha,  
**Marcos Masuchi:** Ah, tá bom, entendi.  
   
 

### 00:24:32

   
**Renan Santos:** ele cria uma ficha na esteira antiga.  
**Marcos Masuchi:** Tá bom, beleza.  
**Tatiana Nogueira:** no cenário de descarte daí ele não precisa ficar trabalhando com dois eh do dois duas ferramentas,  
**Renan Santos:** Aí é isso.  
**Tatiana Nogueira:** né? Yeah.  
**Renan Santos:** Vai ser como se tivesse entrado um link na esteira antiga,  
**Marcos Masuchi:** Tá bom.  
**Renan Santos:** normalmente. ser exatamente como ela é  
**Marcos Masuchi:** Mas e aí, desculpa, vou parar de falar já. É um segundo.  
**Renan Santos:** hoje.  
**Marcos Masuchi:** Aí esse lead entra na esteira antiga, cai no fallo. Aí esse ser humano é quem vai ver se ele vai abrir o portal novo ou MDO antigo a depender do problema ou  
**Tatiana Nogueira:** Não, aí ele vai usar o ndo.  
**Marcos Masuchi:** não.  
**Tatiana Nogueira:** Tipo,  
**Renan Santos:** Até  
**Tatiana Nogueira:** para ele é como se tivesse chegando um lead da esteira atual para ele, só que vai ter lá a marcação,  
**Marcos Masuchi:** Não.  
**Tatiana Nogueira:** ó, esse lead veio da nova esteira e eu descartei  
**Renan Santos:** contigo.  
**Marcos Masuchi:** Então, mas mas e quando a gente tiver o portal de operações novo nos componentes novos para  
**Tatiana Nogueira:** ele.  
**Marcos Masuchi:** formalização?  
**Tatiana Nogueira:** Aí ele vai ter que os leads da nova esteira, ele vai atuar no portal de operações para fazer o desembolso, né, até a ponta.  
   
 

### 00:25:20

   
**Tatiana Nogueira:** E quem tiver ainda na esteira atual, ele vai ter que usar o MDO.  
**Renan Santos:** É,  
**Marcos Masuchi:** Não,  
**Renan Santos:** eu entendi que a preocupação é tipo alguém de formalização ter que saber usar as duas ferramentas ali,  
**Marcos Masuchi:** mas aqu não não  
**Renan Santos:** né? ponto de fabilização.  
**Marcos Masuchi:** não não. O ponto é assim, você tem um lead que ele entrou pela estira nova. Falando le que entrou pela nova de vocês estão me ouvindo que tá minha conexão tá ruim.  
**Eduardo Maçan:** Sì.  
**Marcos Masuchi:** O L entrou para estra nova,  
**Tatiana Nogueira:** Sim,  
**Marcos Masuchi:** aí a gente identificou algum problema. Aí esse LD o que que vai acontecer? você descarta o lead da estera nova e cria um lead na esteira antiga, certo?  
**Renan Santos:** Certo.  
**Tatiana Nogueira:** isso.  
**Marcos Masuchi:** E proback.  
**Ronaldo Dias:** Isso.  
**Marcos Masuchi:** Aí quando ele cair no fall, se for uma situação onde já está pronto o portal de operações novo de formalização,  
**Renan Santos:** Eu  
**Marcos Masuchi:** o que que vai  
**Aurelio Saraiva:** É que aí não tem,  
**Tatiana Nogueira:** Aí ele continua no portal de operações.  
**Marcos Masuchi:** acontecer?  
**Aurelio Saraiva:** é que aí não tem fallback, tá? Ô maç, aí não tem fallback nesse caso.  
   
 

### 00:25:59

   
**Tatiana Nogueira:** Isso.  
**Aurelio Saraiva:** Aí a pessoa atua direto no nosso  
**Marcos Masuchi:** Ah, entendi. Aí que você tá falando assim,  
**Aurelio Saraiva:** portal.  
**Marcos Masuchi:** é um lead novo que teve um problema. Não, não,  
**Tatiana Nogueira:** Mas eu já tenho a estrutura do portal.  
**Marcos Masuchi:** não,  
**Renan Santos:** não descarto ele na na final de Q2.  
**Marcos Masuchi:** não. Ah, tá bom. Você você não descarta,  
**Renan Santos:** Eu eu não descarto ele se ele tiver.  
**Marcos Masuchi:** você não descarta, ele tá seguindo, beleza? Ele você não descarta, ele tá seguindo, então ele não tá no fluxo de fallback, ele vai cair para um ser humano que vai estar com portal de operações novo para tratar de formalização. Beleza?  
**Renan Santos:** Isso aí não tem o que fazer.  
**Marcos Masuchi:** Mas e se o problema dele for vendas?  
**Tatiana Nogueira:** Aí ele é  
**Renan Santos:** Aí ou a gente tem que ter um um processo para descartar automático ou própria formalização identifica,  
**Tatiana Nogueira:** descartado,  
**Marcos Masuchi:** Tá bom.  
**Renan Santos:** falar: "Ó, não, de vendas, não tem o que fazer, eu descarco aqui e ele é  
**Tatiana Nogueira:** mas vamos tentar estimular serviço e a gente guar para ele seguir.  
   
 

### 00:26:38

   
**Ronaldo Dias:** E aí,  
**Renan Santos:** recriado."  
**Marcos Masuchi:** Ah, mas como que você vai saber que é um problema de formalização logo não tenho que descartar e é um problema de vendas logo tenho que descartar. Como que você sabe isso?  
**Renan Santos:** Depende de cada problema, cada problema é mapeável ali, né? Tipo,  
**Tatiana Nogueira:** Vai cadastrar. Vamos.  
**Renan Santos:** então é é a gente vai ter que ter algum algum tipo de regra,  
**Marcos Masuchi:** Você cria uma regra. Tá bom.  
**Renan Santos:** né? Então, a gente sabe, por exemplo, que eh eu dependo do consultor geralmente,  
**Marcos Masuchi:** Per  
**Renan Santos:** e aqui simplificando bastante, quando eu preciso entrar em contato com o cliente para alguma coisa. Então, os refluxos que eu tenho que vão para vendas, é quando eu tenho que entrar em contato com o cliente. Tem refluxos que eu não preciso entrar em contato com o cliente, normalmente eu consigo tratar de outras formas,  
**Marcos Masuchi:** que é de formalização do usualmente.  
**Renan Santos:** que a formalização consegue tratar ou alguém de crédito,  
**Marcos Masuchi:** Entendi.  
**Renan Santos:** por exemplo,  
**Marcos Masuchi:** Boa.  
**Renan Santos:** consegue tratar sem entrar em contato com o cliente.  
**Marcos Masuchi:** Tá claro?  
**Renan Santos:** Então esse tem que ter esse tipo de mapeamento mesmo para saber, tá?  
   
 

### 00:27:21

   
**Marcos Masuchi:** Tá claro. Bu.  
**Renan Santos:** Normalmente a própria pessoa deformalização que tá atuando, ela já tem um contexto já tipo de putz, esse problema eu não vou conseguir resolver sistemicamente, precisa de vendas. a gente pode dar uma orientação, né? Fácil. E nessa etapa que a gente tá aqui na Q2, Q2, se tiver um problema que depende de vendas, descarta o lead e ele  
**Tatiana Nogueira:** Ó, ou a gente deixa de fazer o processo de mandar para alguém e aí vai aparecer a mensagem falando,  
**Renan Santos:** recrea  
**Tatiana Nogueira:** ó, ainda não temos essa funcionalidade, o lead foi descartado, entendeu? É.  
**Renan Santos:** isso.  
**Eduardo Maçan:** E acho que esse,  
**Renan Santos:** Tá.  
**Eduardo Maçan:** desculpa atravessar, André, que eu deixei eh o assunto fluindo, mas acho que é só para ter certeza,  
**Andre Sanches Baliulevicius:** Não pode ir porque eu vou voltar num outro ponto.  
**Eduardo Maçan:** é que só para ter certeza, mas o que quando a gente fala também de fallback para esteira antiga, etc. a gente tá colocando o cliente no início da esteira de novo. Isso é muito importante ter eh todo mundo, porque assim, não tem hoje como a gente colocar o cliente para continuar na esteira antiga, na mesma fase.  
   
 

### 00:28:17

   
**Eduardo Maçan:** Não existe a mesma fase nos dois lados. Então a gente tem que jogar ele pro início da esteira outra vez. Isso é muito importante que todo mundo tenha em mente o tempo todo.  
**Andre Sanches Baliulevicius:** sem reaproveitamento de dados nem nada. É, é isso que você quer dizer.  
**Tatiana Nogueira:** O reaproveitamento vai dar um pouco.  
**Ronaldo Dias:** São duas linhas que a gente segue. Uma linha da esteira nova, que ela não tem comunicação com a esteira antiga.  
**Andre Sanches Baliulevicius:** el  
**Ronaldo Dias:** Então, quando ele ele cai da esteira nova e a gente recria na esteira antiga, a gente do início, tá? Isso.  
**Marcos Masuchi:** Mas eu acho que isso é um problema de conversão.  
**Tatiana Nogueira:** É, a gente vai ter que acompanhar isso, se isso tiver impactando,  
**Marcos Masuchi:** É.  
**Tatiana Nogueira:** for, né, for impactar a originação, a gente não pode mexer no percentual de  
**Marcos Masuchi:** E e Tati, e e depois qualifica melhor o que você falou,  
**Tatiana Nogueira:** le,  
**Marcos Masuchi:** vai dar para aproveitar um pouco as informações,  
**Tatiana Nogueira:** tá?  
**Marcos Masuchi:** tá? Depois, depois,  
**Tatiana Nogueira:** É bom.  
**Marcos Masuchi:** mas vamos abrir uma, a gente abre uma parte depois sobre isso, só para não atrapalhar aqui.  
   
 

### 00:29:07

   
**Andre Sanches Baliulevicius:** Tá, eu só só para para não perder o ponto.  
**Aurelio Saraiva:** Ja.  
**Andre Sanches Baliulevicius:** Quando a gente estava falando da documentoscopia, que é um pedaço dos descartes, por causa das tentativas sem conseguir e tal, eh lembrei aqui que no consignado a gente teve a mesma dificuldade e a gente acabou mudando e testando parametrizações para mudar time out, mudar a quantidade de tentativas para minimizar esse problema. E eu acho que é uma oportunidade da gente olhar aqui também, tá? para para diminuir descarte, pelo menos por isso, porque é um gargalo forte, é o momento da foto do documento, tal, aumentar a quantidade de tentativas possíveis e assim por diante.  
**Tatiana Nogueira:** Boa. aí  
**Andre Sanches Baliulevicius:** Ele é um gargalo estreito.  
**Aurelio Saraiva:** Eh, ô Tati, eh, supondo que a gente passou a primeira fase aí do do CPF que a gente quer passar em produção, tá? A gente vai abrir para Mar aberto. Mar aberto, no caso, 1% ali, esse 1% de lead PQ com perfil ouro, eh, qual que é a estimativa de leads em quantidades absolutas que entraria por dia no L esteira?  
   
 

### 00:30:17

   
**Tatiana Nogueira:** Eh, o Zé tá aqui, mas eu não, deixa eu pegar aqui o slide. Eu lembro que, tipo, a expectativa é que 1 2 L passa em ponta a ponta, tá? Mas que de volume é mais, tá? Deixa eu pegar aqui. Tem um no slide. Você tem de cabeça, Zé? Não, eu pego aqui. Aqui,  
**Lucas Satiro:** Acho que aqui ponto a ponta tem aí certinho.  
**Tatiana Nogueira:** ó. aqui esse,  
**Lucas Satiro:** Boa.  
**Tatiana Nogueira:** né?  
**Lucas Satiro:** Isso mesmo.  
**Aurelio Saraiva:** Esse esse é mensal esse número aí ou  
**Lucas Satiro:** Isso é mensal.  
**Tatiana Nogueira:** Isso no meio.  
**Lucas Satiro:** Isso mesmo.  
**Aurelio Saraiva:** Eh,  
**Tatiana Nogueira:** Então aqui seriam os lits pequ, né? Mas que entraria paraa nova esteira seriam 100 1200  
**Aurelio Saraiva:** tá,  
**Tatiana Nogueira:** L.  
**Aurelio Saraiva:** seria 1000 e 1200 lead, né? Isso aí, isso aí seria 1% mensal. Tá,  
**Tatiana Nogueira:** Até menos.  
**Aurelio Saraiva:** tá, entendi.  
**Lucas Satiro:** M.  
   
 

### 00:31:07

   
**Aurelio Saraiva:** Não, beleza. É porque é só pra gente ver essa se tá fazendo sentido, porque a gente tem que ter uma uma certa volometria, né? Não,  
**Tatiana Nogueira:** Isso.  
**Aurelio Saraiva:** uma volumetria grande pra gente perder pra gente perder muito,  
**Tatiana Nogueira:** A gente aqui a gente estima possível perda de 1 milhão,  
**Aurelio Saraiva:** né?  
**Tatiana Nogueira:** mas aí a gente vai acompanhar bem de perto aqui. No começo o Zé já fez alguns acompanhamentos ali pra gente eh ver se vai precisar aumentar percentual, diminuir, enfim. Tá boa?  
**Aurelio Saraiva:** Perfetto.  
**Tatiana Nogueira:** Aí, voltando aqui pro ponto do Mazuk, então o o Renan até respondeu aqui, né, que a gente eh reaproveita os dados dele de forme e aí, Renan, me confirma se eu tiver errada, mas eh até onde é o cliente chegar lá na etapa, vai tá registrado no portal de operações. O que tiver lá, o consultor pode entrar, pegar e ele mesmo imputar no MDO depois, né?  
**Renan Santos:** poderia. poderia, é, mas é que de dado, dado estático, tá, que a gente tem ali depois do lead, é só o patrimônio e o Pix. São esses dois dados que a gente pega estáticos que a pessoa tem que preencher em tela, tá?  
   
 

### 00:32:09

   
**Renan Santos:** Então, seria bem simples ali para replicar. A questão é é biometria,  
**Tatiana Nogueira:** para então, mas daí ele, tipo, por exemplo, aí eu vou puxar essa essa discussão ainda de reaproveitamento de documentos,  
**Renan Santos:** documentoscopia.  
**Tatiana Nogueira:** o prazo, né? Até bate um papo com o André rapidinho no corredor, né? Eh, se tiver lá anexado já o o documento RG, CNH, o consultor pode pegar o anexo, o o documento e anexar na MDO, né, sem ter que fazer de novo.  
**Renan Santos:** É mais ou menos,  
**Tatiana Nogueira:** No.  
**Renan Santos:** tá? Porque eu não eu não sei bem como é o processo manual lá de formalização da esteira atual, mas eu acho que acho que funciona, tá? Não é obrigatório passar por uma documentoscopia que vai no Serasa se tipo se formalização consegue eh passar por cima disso, pelo pelo que eu me lembro, né? Alguém pode confirmar ali. Então daria funcionaria. Ele pode nester a na no backoffice, ele consegue ver essa ficha de cliente, consegue baixar esse documento ali eh e subir esse documento na esteira antiga. Funcionaria aí formalização, eh, faria o processo com base no documento que tá ali e não pela análise de documentoscopia.  
   
 

### 00:33:12

   
**Renan Santos:** Eh, a questão de passar por documentoscopia e biometria é mais para pra política de contrato que vai ver se o lead é perfil ouro. Mas eu entendo que para est antiga não é um problema,  
**Andre Sanches Baliulevicius:** Ja.  
**Renan Santos:** tá?  
**Andre Sanches Baliulevicius:** Всё.  
**Renan Santos:** a gente poderia fazer esse processo manual, mas a bombetrina teria que ser feita de alguma forma. Não sei como que é feito hoje quando o cliente, o comercial eh tá em contato com o cliente, se ele manda um link, como é que eles fazem, tá? Isso ainda seria necessário.  
**Guilherme Malinski:** É a documentoscopia. Os analistas sobem manual também, tá? Quando não é possível passar pela experiência do autoserviço, eles pegam e sobem manual. Então, pera para super reaproveitar, sim, tá? que vai ter que subir manual lá na ceria de novo.  
**Tatiana Nogueira:** É, é, então foi isso que eu quis dizer, Mazuk, que dá para aproveitar um pouco, né? Então, Lid aproveita tudo porque não altera nada, mas a o que já tiver no portal de operações, o consultor pode reaproveitar e colocar no MDO sem ter que pedir de novo pro cliente.  
**Marcos Masuchi:** Mas aí por que que o Maçan falou que volta no início da esteira?  
   
 

### 00:34:03

   
**Marcos Masuchi:** Eu não entendi  
**Tatiana Nogueira:** Volta, porque a gente não consegue conectar a esteira nova com a esteira antiga,  
**Marcos Masuchi:** essa.  
**Tatiana Nogueira:** então eu não consigo. Ele ter parou em,  
**Marcos Masuchi:** Ah, tá bom,  
**Tatiana Nogueira:** né?  
**Marcos Masuchi:** entendi.  
**Tatiana Nogueira:** E aí ele volta, ele já vai ter o lead criado, então ele não precisa preencher ele de for de novo,  
**Marcos Masuchi:** Tá,  
**Tatiana Nogueira:** mas ele vai rodar crédito de novo, vai passar por documentoscopia, biometria, tá?  
**Marcos Masuchi:** tá bom.  
**Eduardo Maçan:** E  
**Tatiana Nogueira:** É ruim,  
**Marcos Masuchi:** M.  
**Tatiana Nogueira:** tá? Mas é o que deu para fazer e o percentual é baixo.  
**Eduardo Maçan:** a  
**Tatiana Nogueira:** A ideia é a gente ir tirando a necessidade do descarte, enfim. M.  
**Eduardo Maçan:** e a razão técnica por trás disso, mas o que é que tem vai ter diferenças nas políticas e que vão ser rodadas ao longo da das duas esteiras e também tem uma dificuldade muito grande pra gente replicar tudo que acontece no core para inserir um novo lead no meio do caminho. Então a gente, a melhor opção que a gente é colocar no começo  
**Tatiana Nogueira:** Não vale a pena esforço, né? Boa.  
   
 

### 00:34:50

   
**Tatiana Nogueira:** Ah, eu vou resumir esse slide, gente, porque a mensagem que eu queria passar, e aí para dar tempo do Gui falar também aqui do componente de vistoria, a mensagem que eu queria passar aqui era eh, ah, desculpa, gente, descer aqui. A mensagem que eu queria passar aqui é conforme a gente vai expandindo aqui eh os novos componentes, a gente tem o fluxo de fall, a gente vai se conectando com a gente já, aí a gente consegue começar a evoluir no percentual de lad nova esteira. E aí na próxima semana o Zé já tá fazendo o exercício para falar quantos por cento em Q2 que a gente consegue esticar pro perfil ouro, quantos por cento eu com incluo já do das novas garantias de vistoria, renda e residência, né? Então eh essa mensagem que eu queria passar e e deixar claro também que nessa primeira entrega, né, são esses esses componentes para perfil ouro e que então a gente não tem fluxo de de fallback, então os leads são descartados. A a única coisa que eu fiz foi o alinhamento com o time de CX. Então, se o cliente ligar, eles vão saber atender o cliente ali. Então, eles já fizeram um script. Eh, e aí em Q2 a gente começa a ter o fluxo de fallback que vai permitir eu evoluir eh expandir os públicos do perfil ouro e dos outros componentes.  
   
 

### 00:36:00

   
**Tatiana Nogueira:** E aí eu já entro também com portal de operações pro time de formalização para ele poder atuar nesses componentes. Eh, e questões de refluxo, o que eh o que não der certo via auto serviço aqui na hubé com a gente de que é uma outra pauta que eu vou puxar na semana que vem, aí tem o fluxo de fall atual. E aí em Q3 a ideia é a gente expandir ainda mais, fazer rollout do perfil ouro, expandir eh mais esses novos perfis e trazer novos perfis de débitos e que não donos. E aí entra o portal de operações já completo ali pro time de formalização e mais também pro time comercial e pro time de crédito poderem atuar ali no no cliente. Pode falar,  
**Renan Santos:** Eh, eu eu colocaria aí,  
**Tatiana Nogueira:** Renan.  
**Renan Santos:** tá? Agora, só pra gente não esquecer, mas é legal ver depois. A Nalu comentou sobre o cartões, tá?  
**Tatiana Nogueira:** Ah,  
**Renan Santos:** Cartões foi feito na esteira atual a princípio.  
**Tatiana Nogueira:** verdade. P3,  
**Renan Santos:** Eh,  
**Tatiana Nogueira:** né?  
**Renan Santos:** mas ela comentou sobre uma questão do contrato de até junho, junho, julho, eu lembro agora aquele esquema de contrato mãe lá,  
**Tatiana Nogueira:** componente  
   
 

### 00:37:00

   
**Renan Santos:** ele teria que tá disponível, tá? E aí talvez a gente tenha que pensar isso em Q2 ainda, Tati.  
**Tatiana Nogueira:** é dois. Vixe.  
**Renan Santos:** É porque se for até junho teria que ter alguma integração.  
**Tatiana Nogueira:** Vixe. Tá  
**Renan Santos:** Não necessariamente fica com a gente, tá? Não é gente desenvolvendo,  
**Tatiana Nogueira:** bom.  
**Renan Santos:** mas é bom ter mapeado aí porque algum uma ou outra coisa que a gente vai precisar ajustar, tá? para que eles consigam ter esse experimento.  
**Eduardo Maçan:** e especialmente à medida que a gente for colocando mais gente nesse nesse fluxo na cisteira nova, a gente vai ter que ter a os pontos de contato do cartão de crédito replicados nela,  
**Tatiana Nogueira:** Tá bom. Ah.  
**Eduardo Maçan:** porque a gente não vai poder chegar com o lead que eh que é o o mesmo, né, que é o mesmo perfil ouro, etc. para um mostrar o cartão, para outro não. Então, a gente vai ter que replicar esse fluxo do nosso  
**Tatiana Nogueira:** Tá bom, combinado.  
**Eduardo Maçan:** lado.  
**Fabio Zveibil:** Mas por um bom tempo pode tá quando a gente tiver na esteira nova não vai ter oferta de cartão para esses clientes. Tá tudo bem, tá?  
   
 

### 00:37:52

   
**Eduardo Maçan:** Ah, é, é.  
**Fabio Zveibil:** Ah, lógico,  
**Eduardo Maçan:** M.  
**Fabio Zveibil:** pô. Cartão é teste ainda. Estamos aprendendo, não sabemos para quem que a gente vai oferecer. Se na esteira nova com o perfil ouro, com um mix pequeno X que a gente vai direcionar, esses clientes não tiverem experiência do do cartão, tá tudo bem. A gente tem que garantir que ela não aparece na jornada lá original do lead, que ele não viu isso. Depois ele a gente não replica, mas me preocupa pouco. Eh, fal assim: "Ah, não, mas eu quero que esses clientes tenham a oferta do cartão. Não, tem muita pista aqui pra gente fazer o rolagem do cartão, tá?  
**Eduardo Maçan:** Bom saber. Obrigado por compartilhar, sabe,  
**Tatiana Nogueira:** É,  
**Fabio Zveibil:** O principal ponto da Carol fala disso,  
**Tatiana Nogueira:** que Eh,  
**Fabio Zveibil:** eh,  
**Tatiana Nogueira:** eu  
**Fabio Zveibil:** ele esse negócio aparecer na jornada de do forme da contratação e depois não replicar na jornada de essa é a preocupação, tá? para não oferecer me preocupa pouco.  
**Carolina Gancev:** Eh, hoje até dando mais contexto, a gente tá mostrando a oferta de cartão de crédito para todo mundo, porque no momento da tela de oferta a gente não sabe se a pessoa é elegível ao cartão ou não.  
   
 

### 00:38:51

   
**Carolina Gancev:** A gente só sabe quando ela fecha a pasta, porque é quando a gente sabe que ela é perci ouro. Então, a gente tá mostrando para todo mundo. Se a pessoa não é não é elegível, mas ela deu o aptin na tela de oferta, ela só não vai assinar um contrato contendo um cartão e a gente vai trabalhar.  
**Tatiana Nogueira:** Tranquilo.  
**Carolina Gancev:** A gente nem sabe se vai existir uma frustração aqui, porque tem que dar um um scroll na tela. a gente acha que as pessoas talvez nem vejam a oferta do cartão com tanta atenção assim. Então a gente tá oferecendo para todo mundo, mas não é todo mundo que vai ser elegível. Para quem for elegível, que a gente fechar a pasta, entender que a perfil Ori é elegível, aí a pessoa vai receber um contrato em que ela vai ter o contrato da da do empréstimo e do cartão. E aí se a pessoa assinar o contrato do cartão, ela vai ver a experiência no app, tá? Então, hoje a gente já tá mostrando para todo mundo, mas não tá eh fechando o cartão para todo mundo.  
**Tatiana Nogueira:** Maravilha. Eu deixei aqui em Q3, então Q2 a gente valida aqui a o cartão de crédito e aí depois pluga na nova experiência.  
   
 

### 00:39:44

   
**Tatiana Nogueira:** Vou pular esse slide que é mais um resumão do que que a gente vai fazer no segundo milon. E aqui eu fiz um roadmap, pessoal, é só para tangibilizar quando que a gente vai fazer cada coisa, né? Tem coisa que é com a Squad, tem coisa que é Squad do Gui, do Lucas. Então vão ter entregas ao longo de Q2, mas a entrega completa a gente tá estimando aqui até comecinho de Q3, né, que a parte do da do componente de renda. Vamos ver se a gente consegue antecipar, mas eh ao longo a gente já vai ter o fluxo, no comecinho aqui já vai ter o fluxo de fallback, eh hubo também do fluxo de fallup já estão trabalhando, componente de vistoria também já o time do Luca já tá atuando de residência que o Gui vai mostrar agora também, então e o time de CJ T que tá fazendo o discovery desse portal aqui de operações com as decisões assistidas que é o novo nome do tarefador, tá Gui? Vou passar para você para dar tempo de passar seu tema.  
**Guilherme Malinski:** Boa, galera. Eh, então vou trazer aqui um pouco do componente de residência que a gente tá fazendo e o intuito dele, ele já é para ser construído pensando em tratar o refluxo que o cliente pode ter na experiência também, tá?  
   
 

### 00:40:52

   
**Guilherme Malinski:** Então, explicando bem bem rapidamente aqui, o comprovante é uma é um uma experiência de captura no qual a gente coleta o documento de residência desse cliente. Quando a gente confirma que a gente coletou, a gente vai passar esse documento. Na verdade, a gente pode passar esse documento por duas etapas. Uma é o OCR, que vai ser a extração dos dados desse documento de endereço, a validação antifraude que vai acontecer pela fornecedora, que é a certa que a gente tá utilizando, tá? Como que o refluxo ele vai ser evitado? Hoje a os 3.3% que a gente tem de comprovante de residência que o comprovante ele tá fora da política. Então, não é um comprovante enviado pelo cliente que a gente aceita. Quais são? Boleto de negociação, um comprovante que tá em nome de pessoa jurídica, entre alguns outros que podem acabar chegando em pequeno percentual, mas chegam, tá? E aí, como que esse refluxo ele vai acontecer, vai ser tratado? Então, hoje os analistas de formalização, eles precisam abrir o documento manualmente. Eles transcrevem o que tá nesse documento de residência pro MDO, porque é o precisa estar o endereço atualizado do cliente para vincular o Gravam.  
   
 

### 00:41:59

   
**Guilherme Malinski:** E eles fazem tudo isso manual no MDO e teria provavelmente que fazer no portal de operações se a gente não tivesse o OCR. Aí só para dar o contexto do porque que tem uma tabela aqui no meio também. Na primeira, no primeiro contrato que a gente fez com a certa era só pro antifraude do documento. Eles não tinham ainda o OCR desenvolvido do lado deles e agora eles têm. A gente tá negociando ali, a gente tava em R$ 2 de OCR, também em 80. Só que a gente ainda não sabe essa performance do OCR. A gente não sabe se ela é boa paraa imagem, se é boa só para PDF, como que ela vai se comportar em documentos variados ali, né? Porque pode ser conta de luz, água, gás, pode ser conta de telefone, fatura de cartão de crédito dos grandes bancos. Então a gente tem que ver como que essa funcionalidade traz performance para não precisar de um analista de formalização transcrevendo os dados de forma manual. E nesse OCR, ele também tem uma feature que eu também já tentei negociar para desacoplar, que é o quê? Que é justamente a validação de qual que é o documento que o cliente me enviou. Do nosso lado, a gente fala: "p\*\*\*, cara, tô te mandando uma renda aí".  
   
 

### 00:43:07

   
**Andre Sanches Baliulevicius:** O juiz federal,  
**Guilherme Malinski:** Ele tem que me falar,  
**Andre Sanches Baliulevicius:** o juiz federal aqui  
**Guilherme Malinski:** ele tem que ver se é uma renda mesmo que eu acabei enviando lá para ele e me dá um OK: "p\*\*\*, cara, isso aqui é uma renda mesmo, tô te devolvendo aí." Ou p\*\*\*, mandei uma residência. Não, o cliente não enviou uma residência. ele acabou enviando uma certidão de nascimento. Então isso tá dentro do produto de OCR. Sem o OCR fica totalmente inviável sub em produção. Então a gente tá discutindo lá com a fornecedora também, tá? Quer querem falar?  
**Andre Sanches Baliulevicius:** Se é é sobre esse assunto. Não sei se os outros vão falar desse assunto também do OCR, não. Então só tirar uma dúvida ali, porque eu sei que o time de fraude ali acabou escolhendo, ajudando na escolha desse OCR, porque fizeram um back test com esse outros fornecedores. Então eu imagino que até o resultado para identificar em diferentes documentos, esse é a melhor opção que a gente tinha newway, né?  
**Guilherme Malinski:** Então eu acho que a Certa não tinha o produto de OCR, por isso a gente não realizou um back test, se eu não me engano, eles lançaram recente, tá?  
   
 

### 00:44:12

   
**Andre Sanches Baliulevicius:** Ah,  
**Guilherme Malinski:** Então esse ponto que você trouxe é uma das pautas que eu vou puxar lá com time de risco. Eu já falei um pouco no inerson,  
**Andre Sanches Baliulevicius:** tá  
**Guilherme Malinski:** pra gente começar a testar essa performance,  
**Andre Sanches Baliulevicius:** bom.  
**Guilherme Malinski:** mandar uns documentos lá, fazer o backtest para ver se é viável a gente implementar,  
**Andre Sanches Baliulevicius:** Tá bom. Não vou falar então com Vitinho para ele apoiar,  
**Ronaldo Dias:** É  
**Guilherme Malinski:** tá?  
**Andre Sanches Baliulevicius:** porque como ele fez vários testes, ele já tem uma base de comparação,  
**Guilherme Malinski:** Ele comentou outros fornecedores lá com a gente também que no passado tinha testado também. Então esse ponto é é real, só que esse dá certo, ele é novo, a gente não testou mesmo.  
**Andre Sanches Baliulevicius:** tá? Silêncio  
**Eduardo Maçan:** Se se não tem nenhuma análise envolvida de tipo a veracidade do documento que foi se foi só um OCR,  
**Guilherme Malinski:** Beleza?  
**Eduardo Maçan:** uma transcrição, etc., Eu acho que vale a gente fazer um benchmark contra algumas ferramentas  
**Andre Sanches Baliulevicius:** mas é esse é o ponto antifraude maçã o e que é o produto que a gente já tem contratado  
   
 

### 00:44:57

   
**Guilherme Malinski:** Ele valida.  
**Eduardo Maçan:** de  
**Andre Sanches Baliulevicius:** aqui em fraude ele valida se o documento teve qualquer tipo de alteração e assim por diante. A gente a gente testou bastante coisa de mercado e eles são muito bons, né?  
**Eduardo Maçan:** Tá.  
**Andre Sanches Baliulevicius:** É antiga  
**Eduardo Maçan:** Não, perfeito.  
**Andre Sanches Baliulevicius:** CF.  
**Eduardo Maçan:** Mas eu tô dizendo se a gente só precisa da funcionalidade do CR em alguma fase. Ah, tá. Porque aí a gente deveria fazer um benchmark com as ferramentas de a que a gente tem, que acho que seriam para dizer que esse é um um CPF ou um não é um um documento de identidade ou não é um documento de identidade. e o que tá escrito nele é isso. Eh, daria para fazer com outras coisas, né? Mas eu entendi agora que tem mais envolvido  
**Andre Sanches Baliulevicius:** Ah, beleza. Não faz sentido.  
**Eduardo Maçan:** nisso.  
**Andre Sanches Baliulevicius:** Faz sentido porque são coisas complementares, não precisa estar no mesmo fornecedor, tá?  
**Tatiana Nogueira:** É igual aqui, né, no segundo exemplo aqui, cenário que precisaria do preenchimento manual. A gente pode automatizar isso, não precisa de alguém fazendo isso, né?  
   
 

### 00:45:57

   
**Tatiana Nogueira:** Boa. Eh, Guia, não sei se você vai falar aqui, mas acho que eh aqui tem dois dois temas aqui que era legal a gente discutir, né? Tem a questão de como que a gente vai evitar o refluxo, que eu acho que depois no próximo slide no protótipo dá para ver melhor. Mas o outro aqui que a gente queria discutir de tomada de decisão é hoje isso esse esse fluxo é manual ali, depende do consultor. A gente tá trazendo uma proposta para não depender mais do consultor. E aí, Gui, não sei se você conseguiu fazer ali, tipo, o IRR de quanto vai custar a gente fazendo, continuando com o consultor, com analista, né? Não é nem consultor, um analista hoje versus quanto vai custar com essas soluções aqui no mês, né?  
**Guilherme Malinski:** Não, essa daí eu não consegui.  
**Tatiana Nogueira:** Ah, tá bom.  
**Guilherme Malinski:** Depois eu chamo o Lucas ali para me apoiar depois também pra gente poder bater se eu automatizo essa esteira, quanto que eu consigo diminuir de operação necessária pra gente seguir aqui, né, para não precisar do analista fazendo isso de forma manual, tá? Daí eu consigo trazer melhor na próxima agenda lá, tá? Mas aqui é mais o comparativo dos cenários que a gente pode ter também, tá?  
   
 

### 00:46:54

   
**Guilherme Malinski:** Então, se o documento tá legível, ele tá aprovado na validação, a gente gasta 80 centavos no CR, 1,90 no antifraudde, tem o custo total, esteira toda automatizada, não precisa do analista. O segundo ponto é o que eu trouxe, né? Pode ser que o OCR ele tenha uma baixa performance, dependendo se é uma imagem, se é um PDF, a gente não sabe essas variações ainda. Eu vou gastar com o OCR, vou gastar com o antifraude. Então, pô, pro antifraude ele pode estar lá que tá aprovado, que não tem alteração, não tem nada, mas o OCR pode trocar uma letra por outra. Isso a gente teve problema em documentoscopia. Daí ele trocava uma letra, um número por outro, a gente não conseguiu usar aqui em autoecit. Aí a gente começou a negociar com legal para não usar as informações e deu tudo certo no fim,  
**Andre Sanches Baliulevicius:** É,  
**Guilherme Malinski:** tá?  
**Andre Sanches Baliulevicius:** esse é o risco do contrato ficar errado se você confiar nesse autopreenchimento,  
**Guilherme Malinski:** E aí a gente gastaria Exato. Isso.  
**Andre Sanches Baliulevicius:** né?  
   
 

### 00:47:44

   
**Guilherme Malinski:** Exatamente. E aí esses dados eles são importantes pro vínculo do gravam, então vai paraa barra lá na frente também, né? E pode ser que colete o dado, consiga vincular e vincular errado. Aí é pior ainda, né? Então pode chegar algum cenário que tá certo o endereço, mas enfim, deu algum problema lá. vinculou gravando também pode ser perigoso aqui, mas acho que é só esses pontos aqui de atenção que pode ter esses cenários e a gente vai escalar para testar o OCR para implementar, tá? E aí tá em discussão sobre o valor também ali,  
**Andre Sanches Baliulevicius:** É.  
**Guilherme Malinski:** se a gente consegue melhorar com fornecedor para contratar também. Na verdade, antes a gente testa e depois viabiliza o valor aqui.  
**Andre Sanches Baliulevicius:** Aurélio, só vou vou pular a fila só para todo mundo eh só trazer pra mesma página um um básico assim, né? Na quando a gente roda a política, a gente coleta dados com ACR e tem os dados cadastrados e a gente fica, caramba, né? Então, por que que teve que pedir para cadastrar se eu coletei os dados? É isso, o Gui já explicou porque nem sempre fica exato, mas a gente faz uma comparação fonética também, o Mcode para ver se os dados digitados são equivalentes aos dados do documento ou não.  
   
 

### 00:48:57

   
**Andre Sanches Baliulevicius:** E aí tem uma margem de erro justamente por causa dessas falhas em algumas letras e tudo mais. É uma é uma comparação de aproximação, tá? Só pra gente validar, cara, o que ele cadastrou é o que ele validou com documento. E isso faz com que a gente possa automatizar todas as etapas de que de alguém que fazia o cara crachar, né? Amen.  
**Aurelio Saraiva:** Tá. Eh, tá, já esqueci de falar, tá? Lembrei. Eh, fornecedores, tá? Eh, qual que são os prazos aí pra gente contratar? Tá, contratar fornecedor demora para caramba. A gente tá contratado, já passou por LIGO, passou pelo processo.  
**Andre Sanches Baliulevicius:** contratado já. M.  
**Guilherme Malinski:** Já tá com contrato até assinado e o back end todo pronto.  
**Aurelio Saraiva:** Hã?  
**Guilherme Malinski:** Tá aqui do nosso lado de cust.  
**Aurelio Saraiva:** Ah, tá. Já,  
**Guilherme Malinski:** Aí seria só o o OCR que teria implementar um outro end point, mas já tá tudo dentro de casa, tá?  
   
 

### 00:49:51

   
**Aurelio Saraiva:** tá. Então, já tem todo já. Então, basicamente é só a gente desenvolver as fites,  
**Guilherme Malinski:** Já já.  
**Aurelio Saraiva:** tudo mais,  
**Guilherme Malinski:** Isso,  
**Aurelio Saraiva:** né? Tá?  
**Guilherme Malinski:** isso de validação já tá tudo pronto, tá? Só para deixar alinhado, tá tudo pronto de validação de risco já.  
**Aurelio Saraiva:** Eh,  
**Guilherme Malinski:** Só falta a criação das telas mesmo, front end, mas o back tá tudo pronto. E aí o ponto é o OCR, se a gente vai incluir um aditivo no contrato para contratar ele e implementar. É  
**Aurelio Saraiva:** tá.  
**Tatiana Nogueira:** M.  
**Aurelio Saraiva:** E aí é importante eh ver essa questão do aditivo no contrato, porque também pode trazar bastante,  
**Guilherme Malinski:** isso.  
**Aurelio Saraiva:** tá? Então, eh, tem que tentar acelerar isso quanto antes, tá?  
**Andre Sanches Baliulevicius:** É um bom ponto isso aqui  
**Aurelio Saraiva:** O outro ponto aí eu ia falar do OCR, tá? Eh, ali que a gente fala preenchimento manual necessário,  
**Andre Sanches Baliulevicius:** também.  
**Aurelio Saraiva:** né?  
   
 

### 00:50:30

   
**Aurelio Saraiva:** Eh, ou seja, preenchimento manual necessário do analista ou do  
**Guilherme Malinski:** Analista, tá? Porque o depois que o cliente envia um comprovante,  
**Aurelio Saraiva:** cliente.  
**Andre Sanches Baliulevicius:** M.  
**Guilherme Malinski:** se ele tá diferente em algum cenário que o cliente me informou lá, um CEP da rua de baixo, que é a casa da mãe, não a dele, a gente pega de acordo com o comprovante que ele envia e atualiza na ficha,  
**Aurelio Saraiva:** Tá, a gente não pode pegar os dados de OCR aí,  
**Guilherme Malinski:** tá?  
**Aurelio Saraiva:** Carol, para você. Eh, tipo, depois que fizer o OCR, a gente identificou que tem algum problema, mostrar uma telinha com os dados, o endereço e o cliente confirma e edita se precisar, porque do nosso lado,  
**Carolina Gancev:** Pode.  
**Aurelio Saraiva:** porque ao nosso lado só cairia uma G zone pro pro consultor no máximo aprovar ou rejeitar, sabe?  
**Andre Sanches Baliulevicius:** Pois é.  
**Aurelio Saraiva:** Eu eu eu tiro ação do manual do consultor de ter que ficar corrigindo manualmente as coisas,  
**Carolina Gancev:** Sim. É,  
**Aurelio Saraiva:** né?  
**Guilherme Malinski:** Confirme seu endereço.  
**Carolina Gancev:** o ideal é que a própria pessoa usuária de confirme, né, se o dado tá correto ali também.  
   
 

### 00:51:26

   
**Carolina Gancev:** Então, se tiver a possibilidade de trazer o que leu no R paraa experiência, aí a pessoa confirma. O a gente tem que considerar uma possibilidade aqui, é pra pessoa ter que editar esse dado. Daí eu não sei como é que fica, porque eu não sei se na política a gente precisa que o dado venha eh obrigatoriamente do documento ou se a pessoa pode editar esse dado. Aí a gente tem que pensar, porque se a gente só der uma tela pra pessoa confirmar e se o dado tá errado, a gente não der para editar, a usabilidade não é boa. A gente precisaria permitir que ela confirme ou edite. Mas não sei como que funciona aí. no se André, se você sabe se precisa vir do documento ou se a pessoa pode editar.  
**Andre Sanches Baliulevicius:** Eh, o só que eu acho estranho que o documento assim, o caminho feliz é o documento confirmando o que foi declarado, né? Se eu tenho uma diversa, manda um, declara a e o documento diz B, eh, não é um caminho feliz. E na verdade a gente nunca tinha pensado nisso, porque o documento, esse Matcode, OCR e tudo mais, é só paraa gente confirmar o que foi declarado, dado que aquela declaração a gente não conseguiu confirmar de forma automática em birôs, os birôs dizem que é outra coisa, né?  
   
 

### 00:52:36

   
**Andre Sanches Baliulevicius:** E aí a gente pode fazer outros cruzamentos, comparar o birô com documento também e assim por diante.  
**Aurelio Saraiva:** M.  
**Andre Sanches Baliulevicius:** O é é ilimitado o que a gente pode fazer nas regras, mas a gente sobrepor, seja automático um consultor reescrevendo o que foi declarado, porque depois o cliente assina, acho que vale um tem tem uma avaliação. Não, eu não não sei  
**Renan Santos:** Eu vou passar.  
**Aurelio Saraiva:** Tá? Porque ah,  
**Andre Sanches Baliulevicius:** responder.  
**Renan Santos:** Ah,  
**Eduardo Maçan:** Oh.  
**Renan Santos:** desculpa.  
**Aurelio Saraiva:** é porque assim eh é que assim hoje o cliente informa um negócio lá no lead form, tá? Aí aí ele avança, né?  
**Andre Sanches Baliulevicius:** É,  
**Aurelio Saraiva:** Eh, ele avança e aí ele quer mudar o dado, sabe? ele não tem opção de de ele corrigir o próprio endereço dele.  
**Andre Sanches Baliulevicius:** dele editar, né? Eu  
**Aurelio Saraiva:** Então assim, aí aí é o que acontece,  
**Andre Sanches Baliulevicius:** entendi.  
**Aurelio Saraiva:** aí eu tô rejeitando o cliente, tô mandando ele pro para um fluxo manual, né?  
   
 

### 00:53:21

   
**Andre Sanches Baliulevicius:** Uhum.  
**Aurelio Saraiva:** Porque eu não criei uma um recurso na experiência que permite o cliente se autocorrigir.  
**Andre Sanches Baliulevicius:** para ele poder corrigir. É, não, eu sim,  
**Aurelio Saraiva:** Então é isso que a gente tem que tem que pensar,  
**Andre Sanches Baliulevicius:** eu gostei da sua ideia.  
**Aurelio Saraiva:** sabe? Beleza, a gente tem os birô para confirmar,  
**Andre Sanches Baliulevicius:** É,  
**Aurelio Saraiva:** né? Mas eu acho que assim, a gente precisa dar opção pro cliente se autoresolver e aí no máximo,  
**Andre Sanches Baliulevicius:** concorda,  
**Aurelio Saraiva:** né? É, e talvez a gente tenha uma tarefa,  
**Guilherme Malinski:** Tú  
**Aurelio Saraiva:** no caso de do nosso lado aqui,  
**Andre Sanches Baliulevicius:** concordo.  
**Aurelio Saraiva:** que é de uma formalização. No máximo um ser humano vai só vai dar um cheque ali assim, tipo aprovar ou rejeitar, mas eu não deveria ter uma pessoa corrigindo os dados dele, né, e fazendo esse processo,  
**Andre Sanches Baliulevicius:** É isso.  
**Eduardo Maçan:** Até porque o próprio Cre pode falhar,  
   
 

### 00:53:50

   
**Andre Sanches Baliulevicius:** E assim, esse eu cri,  
**Aurelio Saraiva:** né?  
**Andre Sanches Baliulevicius:** hein?  
**Eduardo Maçan:** né? Às vezes a gente vai fazeramente errado.  
**Andre Sanches Baliulevicius:** É, é verdade, verdade. Mas se o próprio cliente, se o próprio cliente corrige, eh, eu só rodo uma política de validação de novo e,  
**Aurelio Saraiva:** Угуm.  
**Andre Sanches Baliulevicius:** e aceito a correção dele, porque nessas diferenças de OCR, de birô, é uma diferença percentual. Então eu é só para garantir que não tá completamente diferente. Eu posso aprovar automático, né? Não precisa nem derivar para alguém conferir olhando o cara craxar,  
**Aurelio Saraiva:** Uhum.  
**Andre Sanches Baliulevicius:** muito menos para alguém digitar, né?  
**Aurelio Saraiva:** Não, perfeito.  
**Renan Santos:** Ja.  
**Andre Sanches Baliulevicius:** Concordo com você.  
**Aurelio Saraiva:** Porque eu acho que o caminho que a gente tem que seguir,  
**Renan Santos:** M.  
**Aurelio Saraiva:** tá? Eu acho que entregar autonomia na mão do do cliente, né, o máximo possível,  
**Andre Sanches Baliulevicius:** Concordo.  
   
 

### 00:54:30

   
**Aurelio Saraiva:** considerando que assim, ele não teve a opção de editar esse isso no formulário,  
**Andre Sanches Baliulevicius:** Concordo.  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** Eu queria, na verdade, antes da gente eh que a gente já tá falando aqui em termos de solução, né? Qual a solução a gente vai dar caso o documento não não tenha a leitura correta. Eu acho que vale a gente talvez estudar o volume eh de erros que a gente tem nessa leitura pra gente entender o tamanho do problema também, né? que às vezes a gente tá falando aqui de um super corner case, uma coisa que acontece que é 1% dos usuários e aí nem talvez nem vale a gente expressar tanto uma solução, eh, se não é um problema grande. Então, acho que vamos tentar entender qual é a porcentagem de erro que a gente tem, quais são os tipos de erro. E a partir desses tipos de erro, a gente trabalha ou na experiência ou numa numa retentativa de política. M.  
**Tatiana Nogueira:** Bom, que daí entra na gente pensar como é que vai ser esse eh esse refluxo, né? Hub, direciona pro componente de novo, podendo editar, enfim, daí a gente repensa. Eh, aí deu o horário, Gui, não sei o que você queria falar mais, mas eh acho que aqui faltou então essa parte pra gente saber o custo mensal, né?  
   
 

### 00:55:35

   
**Tatiana Nogueira:** Quanto que vai ser com com analista, quanto que vai ser com essas soluções e aí dessa segunda, de repente a gente ter a nossa inteligência que nossa automação, né? E aí a gente toma a decisão na semana que vem se por qual caminho seguir. Mas eu acho que a gente tem o negócio do contrato que o Aurélio falou, né, que pode demorar. Enfim, eu acho que a gente não vai fugir de ter que ter a experiência com analista também, né? Ah, pode dar algum erro, alguma coisa. Então, eu acho que ela vai ter que existir. Então, eh, espero que seja pro menor percentual possível. Mas então, acho que não trava o seu time aqui de desenvolvendo já essa solução sem ter eh, essa automação, né? CR que seja. Eh, mas daí a gente em paralelo vai avaliando se também eh entra com essa solução que seria melhor na nossa visão.  
**Guilherme Malinski:** Boa. É, o Pode,  
**Tatiana Nogueira:** Posso passar o slide só para mostrar o protótipo rapidinho?  
**Guilherme Malinski:** pode.  
**Tatiana Nogueira:** Fala aí.  
**Guilherme Malinski:** Boa.  
**Tatiana Nogueira:** M.  
**Guilherme Malinski:** Aí, galera, aqui eu a gente já fez o estudo, já rodamos até a pesquisa de usabilidade ali no impur pro pessoal ir testando, tá?  
   
 

### 00:56:34

   
**Guilherme Malinski:** Aqui eu trouxe só o principal porque a gente tem os estudos da squad ali sobre cada cenário, tá? Mas como que vai funcionar? Primeira tela introdução, detalhe ali qual documento o cliente tem que enviar. Ele vai ser parametrizável todo esse e-mail ali paraa gente poder, para cada buer, né, para cada componente, porque a verify valida tudo na verdade, né? Renda, residência, matrícula, certidão de nascimento, são vários documentos que ela pode validar. Depois vai ter o momento que o cliente seleciona um arquivo, ele envia, ele vai aparecer e certinho qual foi o arquivo enviado e ele clica em enviar o comprovante. Vai ter essa tela de load que é o momento que a gente tá enviando o documento lá paraa certa para eles receberem o documento. Caso eles não consigam receber o documento, de alguma estabilidade no end point, a gente não conseguiu passar, vai ter essa tela de erro que tá pro cliente fazer um um retrai ali, tentar novamente enviar o documento dele, tá? Nesse período que eu tô enviando o documento e eu consegui enviar um documento lá paraa certa, a gente consegue rodar um OCR que valida o tipo de documento enviado pelo cliente. Então, se ele já for um boleto de negociação, p\*\*\* cara, tô falando aqui que o cliente pode enviar para você água, luz, internet, telefone, fatura de cartão de crédito.  
   
 

### 00:57:45

   
**Guilherme Malinski:** Se a certa me devolver que ele me enviou um boleto de negociação, me enviou um outro tipo de comprovante, eu já consigo pedir para esse cliente enviar novamente um aqui, sem precisar um analista, olhar manual, documento enviado, fazer um refluxo para coletar. Isso é o que a gente consegue fazer agora. O que eu mais queria fazer era que nesse loading de estamos enviando o seu documento, fosse consultado o resultado pela política de contrato sobre a decisão final desse dessa consulta.  
**Andre Sanches Baliulevicius:** Sì.  
**Guilherme Malinski:** O problema é essa complexidade não deveria ficar dentro do componente de trust, porque cada BU hoje tem a sua própria regra de política,  
**Andre Sanches Baliulevicius:** Ups.  
**Guilherme Malinski:** quando roda, em qual momento, né? Então eu acho ruim. Aí tem a próxima tela, Tati, que eu coloquei só de sucesso, que é quando o cliente passar, consegue passar para mim? Passar tela, passar o slide aí, que é só a tela de sucesso que não cobe no outro, que é esse essa tela de sucesso é quando eu conseguir enviar para certo e não necessariamente que eu já tenho esse resultado pronto lá na política e deu tudo certo para esse cliente, né? Se a gente quisesse, do jeito que é hoje, a política de contratos viria após essa tela aqui pra gente consultar o crio e pedir novamente pro cliente num zone ou algo do tipo, né?  
   
 

### 00:59:06

   
**Guilherme Malinski:** Isso vai acontecer na hub, que é o que a gente tá pensando em construir. Queria antecipar, mas pelo que eu vi não dá, tá? Porque traz muita complexidade pro componente. Mas se quiserem ir falando aí, fala aí, Or.  
**Aurelio Saraiva:** Tá, era mais uma curiosidade mesmo. O a gente não recebe contrato de aluguel.  
**Guilherme Malinski:** Deixa eu ver  
**Aurelio Saraiva:** Não sei se a gente tem algumas estatísticas aí de comprovante,  
**Rafaela Grochewski:** Eu acho eh não recebe porque  
**Aurelio Saraiva:** porque contrato aluguel é comprovante e  
**Guilherme Malinski:** aqui.  
**Rafaela Grochewski:** precisa ter dados pessoais e dados de consumo.  
**Aurelio Saraiva:** aceito.  
**Rafaela Grochewski:** Então o contrato de aluguel não tem dados de  
**Tatiana Nogueira:** Ah, é bom delegado.  
**Rafaela Grochewski:** consumo.  
**Erika Miwa Takahama:** É, a própria categoria do boleto tem que ser de  
**Rafaela Grochewski:** É.  
**Erika Miwa Takahama:** consumo.  
**Guilherme Malinski:** Boa.  
**Aurelio Saraiva:** No, boleto.  
**Guilherme Malinski:** É.  
**Andre Sanches Baliulevicius:** Mas não que não seja um ponto para para reavaliar, né, Aurélio? Eu acho um bom bom bom ponto para ela.  
   
 

### 00:59:54

   
**Aurelio Saraiva:** Uhum. É, não, mas mas é mais se se se a gente recebe hoje, né? Eu não sei, tá? Eh, que eu não sei qual o percentual se a gente recebe ou não, se é relevante, né? Porque se for relevante, eu devia talvez não rejeitar, né? Quando eu identificar que é um cliente, eu talvez eu deveria derivar para uma mesa para fazer análise manual se eu não conseguir fazer, né? Mas é só para ficar no radar aí.  
**Andre Sanches Baliulevicius:** né? É que aí assim, eu vou vou vou até explicar por isso, né? Eh, é muito mais difícil, pelo menos era no passado, sem essas ferramentas de A, CR e tal, você validar que um contrato ele foi adulterado ou não. Então, o padrão da conta de consumo com consumo era mais fácil pro cara craxar e validar a autenticidade do documento, né, e não só o vínculo do endereço. E ao longo do tempo talvez isso não tenha evoluído. Acho que é um bom ponto que você coloca aqui pra gente ver se dá para aceitar outros tipos de documento e colocar no  
   
 

### 01:00:49

   
**Aurelio Saraiva:** Всё.  
**Andre Sanches Baliulevicius:** fluxo automatizado de checagem.  
**Tatiana Nogueira:** Aí, só pra gente não passar muito do tempo também, gente, que já deu. Eh, então aqui em relação a evitar refluxo, né, vai ter aqui vai ter um detalhamento, mas quando der o refluxo, né, já tem essa melhoria de detalhar um pouquinho melhor e já conseguir atuar ali em tela. Eh, Gui, tem mais alguma coisa aqui que você queira falar?  
**Guilherme Malinski:** É, aí só voltando ali, aí tem um outro refluxo que pode acontecer que é o do Greyzone, tá? No momento que eu consigo enviar o documento para certo, eles recebem lá e ele tá não passente, ele vai ser um GR zone. Isso se desse para resolver após a experiência de residência já em tela, antes de chegar na hubia de envio. Mas aí a gente tem que conversar lá com o time de orchestrator e lapi essas telas, porque não pode ficar no componente de trust essa consulta na política, né? Porque hoje não é uma universal, ela é uma por BU. E aí a gente ter que, enfim, tem uma conversa legal pra gente puxar para ver se como que a gente quer esse refluxo de Gone vai ser na hub, se ele vai ser na experiência, só pra gente defender.  
   
 

### 01:02:09

   
**Tatiana Nogueira:** É, se não der para fazer isso, que é o ideal, daí vai ser, acho que esse esquema na hubo que tenha, que não foi aceito, que ele tem que enviar um novo comprovante e aí ele é direcionado pro seu componente para reenviar.  
**Aurelio Saraiva:** É, mas já deixando aqui,  
**Tatiana Nogueira:** M.  
**Aurelio Saraiva:** tá? Eh, não pode estar vinculado, tá? Eh, isso é tem que ser flexível, tá? Eu deveria poder rodar a política final aqui. Eh, por exemplo, antes da assinatura do contrato, eu deveria talvez coletar o documento, deixar o cliente passar, né? E antes da assinatura do contrato eu executar a polícia, se eu quiser, tá?  
**Guilherme Malinski:** Não.  
**Aurelio Saraiva:** Então, só para ter esse,  
**Guilherme Malinski:** E você pode Ah,  
**Aurelio Saraiva:** só para ter recimente, não não deveria estar amarrando da experiência, né?  
**Guilherme Malinski:** não, não tá. Ela não aguarda resultado de nenhuma política. Ele terminando, ele aqui a gente só tem que garantir que ele conseguiu enviar para certa só. E aí ele pode seguir a experiência pro resto da vida.  
**Aurelio Saraiva:** Uhum.  
   
 

### 01:02:55

   
**Guilherme Malinski:** Ele vai pra residência, renda, vai assim, vai lá pro contrato também, se ele quiser. A gente não segura ele pro resultado da política, tá? Já tá assim já.  
**Aurelio Saraiva:** Perfetto.  
**Tatiana Nogueira:** E aqui acho que é só o resultado do teste de usabilidade, né? Então,  
**Erika Miwa Takahama:** Eh, eu acho que só posso comentar rapidinho sobre esse slide.  
**Tatiana Nogueira:** acho que lógico.  
**Erika Miwa Takahama:** Um ponto importante é que a gente testou duas opções aqui de texto, mas a gente percebeu que as pessoas não leem as regras do tipo de comprovante, tá? Então eu acho que os erros que acontecem hoje ainda podem acontecer assim, o envio errado. Eh, a gente vai tentar fazer o máximo para tentar enxutar um pouco o texto e deixar mais destaque ali da do que realmente é mais importante e dar o destaque ali no selecionar o arquivo, né? Mas acho que isso ainda pode acontecer e também durante as mensagens de erros, deixar mais claro o que que a gente precisa, eh, o que que deu realmente de errado nessas consultas, né? Então, eh, era só isso mesmo que eu queria adicionar rapidão.  
**Tatiana Nogueira:** Talvez o ganho seja naquela nessa tela que vocês vão criar, né, de detalhar um pouquinho melhor.  
   
 

### 01:03:50

   
**Erika Miwa Takahama:** Exato.  
**Tatiana Nogueira:** Essa eles leram.  
**Erika Miwa Takahama:** Sim.  
**Tatiana Nogueira:** Você chegou a passar essa no?  
**Erika Miwa Takahama:** Quando deu erro, quando as pessoas chegaram nessas de erro, elas começaram a prestar atenção de que alguma coisa realmente deu errado e retornam assim para fazer o certo.  
**Tatiana Nogueira:** Ah, legal. Boa aí.  
**Erika Miwa Takahama:** Só que aí até esse momento elas não questionaram.  
**Tatiana Nogueira:** Bom, então vamos mensurar isso quando a gente plantar também para, né, entrar em melhorias contínuas aqui da experiência.  
**Andre Sanches Baliulevicius:** Ninguém lê nem o contrato que tá assinando,  
**Erika Miwa Takahama:** Perfeito.  
**Tatiana Nogueira:** Fechado. É, também não lei não.  
**Andre Sanches Baliulevicius:** né?  
**Tatiana Nogueira:** Fechou, gente.  
**Andre Sanches Baliulevicius:** Vai na tentativa e erro,  
**Tatiana Nogueira:** É,  
**Andre Sanches Baliulevicius:** né?  
**Erika Miwa Takahama:** Exato.  
**Tatiana Nogueira:** acho que é isso. Então, eh, já estamos evoluindos nas nas frentes de de Q2. Na semana que vem a gente traz ali eh, como que a gente quer evoluir o percentual de lit estando nessa nova nessa nova esteira em Q2, depois Q3. Eh, e a gente também quer dar um zoom no tema de agentes de A, tá bom?  
   
 

### 01:04:35

   
**Tatiana Nogueira:** Que aí a gente foca nesses temas na semana que vem e se der o Lucas já saiu, mas trazer o componente de vistoria, tá bom?  
**Eduardo Maçan:** E aí, Tati?  
**Tatiana Nogueira:** M.  
**Eduardo Maçan:** né? A gente tem um outro uma outra reunião no final da tarde ainda dentro desse eh desse tema aqui. Depois vamos fechar essa a listinha lá no dos pré-requisitos lá para  
**Tatiana Nogueira:** Ah, tá bom. Beleza. Já vou fazer isso agora. Então, vou pedir pr pra Claudinha  
**Eduardo Maçan:** E mais uma coisinha,  
**Tatiana Nogueira:** aqui.  
**Eduardo Maçan:** ela tá conflitando com uma reunião nossa de área de com todos os os LS e e  
**Tatiana Nogueira:** Mas é, é Ah,  
**Eduardo Maçan:** Gl,  
**Tatiana Nogueira:** tá bom. Que é da 1:30 às 3:50, né?  
**Eduardo Maçan:** não é? umas das quatro asinhamento é  
**Tatiana Nogueira:** Ah, ah, do core components.  
**Eduardo Maçan:** de component no auto né  
**Aurelio Saraiva:** Eh,  
**Tatiana Nogueira:** Isso eu posso  
**Aurelio Saraiva:** se puder adiantar uma hora, eu agradeço, tá gente?  
**Eduardo Maçan:** assunto.  
**Aurelio Saraiva:** para 9  
**Tatiana Nogueira:** até posso,  
**Aurelio Saraiva:** km.  
**Tatiana Nogueira:** mas aí eu vou pular métricas, mas tá bom, acho que pode ser. Eu vou antecipar ela, então.  
**Eduardo Maçan:** Valeu,  
**Tatiana Nogueira:** Valeu, gente.  
**Aurelio Saraiva:** Ча.  
   
 

### A transcrição foi encerrada após 01:05:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr