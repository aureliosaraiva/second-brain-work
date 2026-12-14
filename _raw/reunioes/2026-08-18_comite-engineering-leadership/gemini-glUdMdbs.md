# **ð Observações**  

 ago. 18, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Ricardo Forcano Garcia~~](mailto:ricardo.forcano@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA4MThUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?usp=drive_web&tab=t.rg46sw35t535) 

  
  

### **Resumo**

O encontro abordou automações de revisões com Inteligência Artificial e governança contratual e melhorias na infraestrutura técnica.  
  
**Automação e Revisão Técnica**  
A implementação de Inteligência Artificial para revisões de código automatizadas em sistemas de nível 3 otimiza fluxos. Revisões humanas permanecem obrigatórias para alterações críticas e garantia da arquitetura.  
  
**Governança Contratual e Infraestrutura**  
A centralização da gestão de certificados e credenciais visa evitar incidentes de expiração. A falha jurídica na emissão de Cédulas de Crédito Bancário exigiu a implementação de travas sistêmicas de segurança.  
  
**Entregas e Escopo Operacional**  
O projeto da Cédula de Crédito Bancário Mãe foi finalizado com sucesso, unificando linhas de crédito e reduzindo custos. A liderança estratégica focará na diversificação de fornecedores de assinaturas digitais.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Automatizar Code Review: Criar mecanismo de revisão de código automatizado para aplicações tier 3, focando na aprovação de impacto de negócio por humanos.
  - \[Aurelio Saraiva\] Rollback Automático: Desenvolver instrumentação para rollback automático em aplicações para aumentar a confiança no processo de merge.
  - \[Thiago Goncalves\] Validar Projeto Comunicação: Confirmar com Julia Shiba se o levantamento do projeto de comunicação está maduro para discussão na sexta-feira.
  - \[Thiago Goncalves\] Convidar Participantes: Adicionar Tom e Carlos na reunião de sexta-feira sobre o projeto de comunicação.
  - \[Ana Lucia\] Incluir em Discussões: Incluir Eduardo Maçan nas conversas sobre deleção de contas, anonimização de dados e políticas de consentimento.
  - \[Fabricia Doria\] Estruturar Processos TI: Compartilhar o plano estruturado de processos de TI com a equipe para obter insumos e feedback.
  - \[Thiago Goncalves\] Testar Databricks Apps: Testar o uso de aplicativos no Databricks para proporcionar autonomia às áreas de negócio na construção de dashboards.
  - \[Thiago Goncalves\] Solicitar Lista Dashboards: Obter a lista de dashboards com Edu e Rodrigo para realizar os testes de integração no Databricks.
  - \[Ana Lucia\] Mapear Fluxos Críticos: Envolver Fabricia Doria no mapeamento de fluxos críticos para a Creditas para garantir o alinhamento dos requisitos.
  - \[Ana Lucia\] Formalizar fluxo CCB: Documentar processo paliativo para alterações em CCBs e enviar texto padrão no canal da equipe para alinhamento.
  - \[Eduardo Maçan\] Configurar campos obrigatórios: Implementar enforcement nos contratos para garantir o preenchimento de campos obrigatórios. Revisar configurações para evitar falhas em campos novos ou modificados.
  - \[Eduardo Maçan\] Revisar assinadores digitais: Investigar a integração com um segundo fornecedor de assinatura além do Click Sign. Avaliar a viabilidade de diversificar os provedores de serviços de assinatura.
  - \[Fabricia Doria\] Agendar reunião apps: Marcar uma reunião de 30 minutos para tratar da exposição de apps. Verificar a disponibilidade na agenda dos participantes.
  - \[Eduardo Maçan\] Indicar representante evento: Escolher e enviar o nome de um representante do time para o Data Dog Summit. Encaminhar os detalhes para a equipe responsável pela inscrição.

  
  

### **Detalhes**

  - **Revisão de Código Automatizada com Inteligência Artificial**: Aurelio Saraiva expressou preocupação com o volume crescente de Pull Requests (PRs), que está gerando gargalos no processo de revisão de código de desenvolvedores. Como mitigação inicial em conjunto com o time da IA Factory, Aurelio Saraiva implementou regras de \*rulesets\* diferenciadas para aplicações Tier 3, onde a aprovação da Inteligência Artificial (IA) possibilita a realização do \*merge\* automático, liberando a revisão humana estritamente para tarefas mais críticas de Tier 0 e Tier 1. Renato Zannon argumentou que o principal gargalo atual não reside em erros de digitação (\*typos\*) ou na qualidade do código gerado pelo agente, mas sim no tempo de contextualização que um ser humano necessita para analisar estrategicamente o impacto das mudanças no todo e nas consequências do projeto ([00:01:13](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.zdb7ju3s31ng)). Eduardo Maçan demonstrou preocupação no médio prazo sobre o nível de compreensão que o time manterá sobre a arquitetura dos sistemas caso fiquem focados apenas em aprovações e revisões superficiais. Aurelio Saraiva propôs formalizar um fluxo com a IA Factory onde o PR só seja encaminhado ao humano após a validação completa da IA; dessa forma, o revisor humano focará unicamente na lógica de negócio e no impacto da \*feature\* ([00:02:28](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.arfyxu6easvo)). Ana Lucia demonstrou otimismo, pontuando que o histórico de revisões humanas na empresa frequentemente apresentava baixa qualidade e deixava passar problemas para produção, estimando que a IA atualmente possui capacidade superior de varredura comparado a 90% dos desenvolvedores. Contudo, Ana Lucia ressaltou que cerca de 10% das entregas são extremamente críticas e devem passar obrigatoriamente por controle humano caso alterem componentes sensíveis, visto que o volume de código produzido pela IA superará a capacidade de revisão humana ([00:03:34](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.ldmumhr11v8c)).
  - **Sincronização com Produto e Padronização de Histórias**: Thiago Goncalves compartilhou que conversas na comunidade técnica e com equipes da Sierra e Anthropic revelam uma tendência global de descontinuar revisões de código exaustivas e focar os seres humanos estritamente na validação de funcionalidades. Em decorrência disso, Thiago Goncalves, Eduardo Maçan e Daniel estão planejando a expansão da IA Factory para a área de produto. O grupo identificou que a escrita estruturada de histórias e a definição clara de critérios de teste no início do fluxo são determinantes para manter a coerência do que é gerado pelo \*Hernes\* ou pela IA ([00:06:26](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.bwf4w7q4s3ta)). Thiago Goncalves sugeriu que essa integração e padronização das histórias facilitarão as automações e os testes. Renato Zannon alertou que, devido à velocidade de desenvolvimento impulsionada por agentes autônomos, o entendimento orgânico dos sistemas por parte dos times se tornou inviável, exigindo uma responsabilidade explícita dos humanos na validação da integração das peças e na prevenção de \*breaking changes\* em APIs que afetam serviços \*downstream\* ([00:07:53](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.dw0lps6piorc)).
  - **Monitoramento Pós-Merge e Ferramental de Rollback Automático**: Aurelio Saraiva pontuou que, no modelo de desenvolvimento anterior, as falhas de revisões ruins eram mitigadas organicamente porque a pessoa autora do PR acompanhava o Datadog logo após o \*merge\* para atuar em eventuais quebras ([00:09:18](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.b2dq2dspl15)). Diante do cenário de aprovações e \*merges\* automáticos por IA, esse acompanhamento humano direto no Datadog deixa de ocorrer. Como solução de segurança para viabilizar o processo de automação em aplicações Tier 2 e mais críticas, Aurelio Saraiva defendeu a necessidade urgente de desenvolver ferramentas para instrumentar as aplicações com \*rollback\* automático e bloqueio imediato da esteira de deploy até uma intervenção manual ([00:10:35](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.hn0esfxlzlnq)). Eduardo Maçan encerrou o tópico sugerindo a transição para a pauta do \*backlog\* e solicitando atualizações pendentes sobre comunicações com operadoras de telefonia ([00:11:58](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.c4crosmoo7b2)).
  - **Transição de Liderança e Alinhamento em Comunicação**: Thiago Goncalves informou que Júlia Shiba assumiu a função de Product Manager (PM) de \*Communication\* e está liderando o mapeamento e refinamento técnico do setor, preenchendo a vaga que o antigo PM não conseguia absorver por restrição de capacidade. O afastamento temporário de Léo Cruz devido a um luto familiar forçou Júlia Shiba a acelerar o entendimento do contexto de forma independente, realizando reuniões preliminares com os times de \*Legal\*, Marketing e Negócios. Thiago Goncalves recomendou que Júlia Shiba consulte Aurelio Saraiva por estar familiarizado com o tema e estendeu a oportunidade de inclusão a Renato Zannon, Ana Lucia e Eduardo Maçan ([00:13:13](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.d10oehplzz4o)). No dia seguinte, Júlia Shiba apresentará os dados levantados para Thiago Goncalves e Carol para verificar a maturidade das informações. Caso o cenário esteja consolidado, a discussão ocorrerá na sexta-feira com a adição de Júlia Shiba, Tom e Carlos à agenda; caso contrário, a reunião será postergada para o início da semana subsequente para garantir maior profundidade ([00:14:22](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.qvm8te132tnf)).
  - **Retomada do Time de Core Components e Identificação de Usuários**: Eduardo Maçan propôs iniciar discussões com Aurelio Saraiva e Renato Zannon para reestruturar o escopo de \*Core Components\*, com foco em restabelecer a célula dedicada a \*users\* e \*accounts\*, além de \*Persons\*. Esse time havia sido reduzido a um único integrante devido a desligamentos recentes na empresa e foi alocado temporariamente dentro do time de Orquestração. Eduardo Maçan ressaltou que essa iniciativa é fundamental para conectar a base de usuários identificados com as frentes de \*acquisition\* e anonimização de dados ([00:15:37](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.ty6cyqrsyo62)).
  - **Diretrizes de Governança sobre Remoção de Contas e Opt-in por Canal**: Ana Lucia relatou que o departamento de \*Legal\* tem solicitado frequentemente atualizações sobre as regras de remoção de contas, destacando que esse fluxo jurídico difere significativamente do processo de anonimização de dados ([00:15:37](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.ty6cyqrsyo62)). Carol e Igor foram acionados para compor essa frente junto ao time de produto, porém ainda não conseguiram priorizar a demanda. Ana Lucia propôs incluir Eduardo Maçan no alinhamento e reforçou que o time de produto necessita de uma definição formal do \*Legal\* para esclarecer se o consentimento (\*opt-in\*) deve ser associado estritamente à conta corporativa ou ao indivíduo (\*person\*). Thiago Goncalves demonstrou ceticismo sobre a capacidade do \*Legal\* de fornecer essa especificação técnica de forma proativa, uma vez que eles agruparam o \*opt-in\* em uma única categoria genérica. Thiago Goncalves instruiu Júlia Shiba a estressar o tema junto ao jurídico para avaliar se o consentimento deve ocorrer de forma granular por canal de comunicação, incluindo WhatsApp, e-mail e SMS ([00:16:55](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.2139g97xu5bz)). Eduardo Maçan e Renato Zannon concordaram que o papel do time de produto deve ser definir uma proposta de mínimo viável para a experiência do usuário e submeter ao jurídico apenas para validação regulatória, evitando que o escopo cresça excessivamente com demandas subjetivas, visto que a empresa possui uma base legal sólida por tratar de contratos de financiamento e direitos de cobrança ([00:18:07](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.wv8y85ks77qn)). Aurelio Saraiva acrescentou que os times de tecnologia precisam desenhar e detalhar minuciosamente a arquitetura de dados e os fluxos reais para o jurídico, pois as restrições iniciais frequentemente são flexibilizadas quando os riscos técnicos são explicados com clareza ([00:18:59](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.rfle389pb76b)).
  - **Gestão Centralizada de Credenciais e Certificados de Aplicação**: Ana Lucia relembrou um incidente ocorrido na semana anterior com a expiração de certificados em um dos birôs integrados ao ecossistema do Crio ([00:20:12](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.1ou3cfiwtngs)). O problema gerou discussões operacionais lideradas inicialmente pelo time do Rodrigo para mapear o \*ownership\* dessas atualizações. Renato Zannon propôs que a gestão de certificados e credenciais de aplicação produtivas seja totalmente centralizada pelo time de \*IT Operations\* (IT Ops), embora o \*ownership\* técnico permaneça distribuído com as áreas de negócio (como o time de \*Risk\*, que gerencia as chaves do Sioc). O modelo visa consolidar alertas com antecedência mínima de um mês para evitar incidentes por lapso de renovação ([00:21:27](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.p71u79rhwyom)). Wagner estruturou uma planilha inicial para consolidar essas informações. Fabricia Doria confirmou que esse modelo já havia sido pré-alinhado com Ana Lucia e que trabalhará com Leandro no desenho de um plano estruturado de governança de TI para formalizar os processos cruciais ([00:23:09](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.23lv5cg5lvnc)) ([00:26:46](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.jue0wsnhrap4)). Renato Zannon alertou que o fluxo atual de integração com fornecedores terceiros é descentralizado e informal, ocorrendo muitas vezes por mensagens de WhatsApp ou e-mail diretamente com desenvolvedores, que inserem chaves de longa duração de forma isolada no AWS Systems Manager (SSM) sem o conhecimento de outras equipes ([00:24:11](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.efy3ivd7ck5d)). Ele sugeriu uma discussão futura para avaliar a obrigatoriedade de fazer todas as credenciais produtivas tramitarem formalmente pelo time de \*Information Security\* (Infosec). Adicionalmente, Aurelio Saraiva destacou os riscos severos associados à descentralização de certificados CNPJ da Creditas e da SCD, utilizados para assinar documentos digitais em cartórios e sistemas governamentais, como a Dataprev, sem uma auditoria transparente de uso ([00:25:21](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.vnuddio9hypu)).
  - **Homologação do Databricks Apps em Operações**: Thiago Goncalves sugeriu realizar uma Prova de Conceito (PoC) da solução \*Databricks Apps\* em conjunto com a equipe de Ana Lucia para avaliar a viabilidade de conceder autonomia às áreas de negócio na criação de visões analíticas, permitindo integrá-las diretamente nos portais de operação e plataformas de crédito. A solução técnica está sob validação do time de Alê, sob a liderança de Dani e Dani A, e o modelo comercial é vantajoso por cobrar estritamente pelo processamento utilizado e não por licenças de produto ([00:28:10](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.q3lb45gfk63d)). Ana Lucia endossou a iniciativa e relatou um incidente grave ocorrido durante suas férias: a implementação de regras de tratamento de dados sensíveis (como ocultação de CPFs) quebrou de forma silenciosa os painéis do Datadog utilizados pelas áreas de Motores e Formalização. A falha fez com que a operação aprovasse propostas às cegas por cerca de um mês, até que o problema fosse detectado por Rômulo ([00:29:28](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.wu7q971t2jwt)). Como as áreas de Motores e Formalização possuem autonomia para construir seus próprios painéis no Datadog, a quebra não foi percebida imediatamente pelos times centrais de engenharia. Ficou acordado que Thiago Goncalves alinhará a PoC com Edu (que possui o inventário dos painéis afetados) e Rodrigo para validar a alternativa tecnológica antes de remover os acessos legados da operação ([00:30:52](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.6v6oned02yi)). Renato Zannon alertou para o risco sistêmico de contratos implícitos firmados sem o consentimento dos desenvolvedores, onde mudanças no esquema de tabelas da aplicação ou na estrutura de logs impactam diretamente pipelines analíticas ou painéis construídos via CDC com consultas SQL complexas, padrão que deve ser evitado ou rigidamente governado no Databricks ([00:31:59](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.ceun76kum8is)).
  - **Restrições de Custos com o Segment no Ambiente Analítico**: Aurelio Saraiva relatou que desenvolvedores da área de modernização têm evitado o envio de métricas para o Segment sob a justificativa de que a ferramenta possui custos proibitivos, recorrendo a soluções contornáveis para disponibilizar os logs aos times analíticos ([00:33:18](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.htqda3o9xcoo)) ([00:36:33](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.dncu27ltynde)). Thiago Goncalves desmistificou o argumento, explicando que a precificação do Segment é indexada por Usuários Rastreados Mensalmente (MTUs) e não por volume bruto de eventos. Ele detalhou que, após a geração de um \*lead\*, eventos adicionais na jornada não geram custos extras. A única exceção crítica são páginas institucionais ou blogs, que inflam os MTUs com tráfego anônimo volumoso sem conversão no funil ([00:34:27](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.450o2hq7spgy)). Thiago Goncalves revelou que o real impacto financeiro decorre da exportação de microdados do Segment para o Amazon Redshift, sugerindo que caminhos como o BigQuery ou segregação de jornadas em novos fluxos controlados devem ser avaliados para mitigar custos de consulta. Ficou definido que Aurelio Saraiva acionará Thiago Goncalves diretamente quando esse empecilho for alegado pelas equipes ([00:35:29](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.y4wfat440co4)).
  - **Mitigação de Impacto Jurídico e Processo Emergencial para CCB com Garantia**: Ana Lucia detalhou uma falha crítica discutida no Business Performance Management (BPM): a Dataprev disponibilizou há cerca de três meses a emissão do produto de consignado privado com garantias vinculadas ao saldo do FGTS e verbas rescisórias em caso de demissão ([00:36:33](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.dncu27ltynde)). Esse modelo é altamente prioritário para mitigar perdas financeiras em relação ao consignado comum e atende a pedidos diretos de Sérgio para precificação e controle de riscos diferenciados. Contudo, identificou-se que o produto foi comercializado por meses sem a inclusão física da cláusula de garantia no template da Cédula de Crédito Bancário (CCB) assinado pelos clientes, expondo a instituição a riscos de contestações judiciais de repasses financeiros recebidos recentemente ([00:37:38](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.qlm3wzbidssv)). Diante da gravidade do tema, que será pauta central no próximo \*offsite\*, Ana Lucia alinhou com Rômulo Massuk a necessidade de mapear exaustivamente todos os fluxos críticos com risco de perda financeira para a Creditas. Camila Bianco já iniciou um levantamento semelhante, e Fabricia Doria será integrada a essa frente para consolidar o mapeamento de impactos de negócios (BIA) ([00:39:10](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.siqp5frux369)).
  - **Configuração de Campos Obrigatórios e Fluxo Provisório de Validação**: Em resposta às discussões sobre automações de testes capitaneadas por Aurelio Saraiva com Inteligência Artificial, Ana Lucia alertou que o erro na CCB ocorreu por falha de especificação de produto (ausência de requisitos de novos campos no template) e não por falhas no código-fonte, o que impossibilitaria a detecção por algoritmos de IA sem as diretrizes de negócio adequadas ([00:39:10](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.siqp5frux369)). Aurelio Saraiva validou o funcionamento de sua ferramenta automatizada em reunião prévia com Eduardo Maçan, reforçando que o sistema mapeia condicionais (\*IFs\*) e gera propostas de cenários de testes faltantes para o desenvolvedor. Contudo, concordou que a integração de histórias de usuário bem descritas na IA Factory é premissa obrigatória para coberturas de testes eficientes em ambientes de \*staging\* e produção ([00:40:27](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.hsf6kjz4s6up)). Eduardo Maçan reportou que consultou o time de \*Contracts\* para apurar a falha e identificou que, embora existam listas de validação de campos obrigatórios, as novas variáveis de garantia não foram configuradas para esse cenário específico. Ele determinou que a equipe de engenharia implemente uma trava sistêmica de segurança que gere erros explícitos e bloqueios automáticos caso um contrato seja cadastrado sem campos obrigatórios definidos ou sem marcações explícitas de isenção ([00:43:10](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.tudnz2xdn2ok)).
  - **Estratégia de Multi-fornecedores para Assinaturas Digitais e Processo Provisório**: Com o objetivo de suportar a projeção de crescimento do volume de contratos em até três vezes, Eduardo Maçan abriu investigações para quebrar o monopólio da ClickSign no fluxo de assinaturas digitais ([00:44:43](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.y4lcu7le8f66)). Embora tentativas passadas tenham falhado, o alinhamento com Rômulo indicou que não há impeditivos técnicos para operar com um modelo híbrido. Eduardo Maçan propôs dividir o volume futuro em duas partes mantidas com o parceiro atual e direcionar uma terça parte para um novo fornecedor homologado, aumentando a resiliência operacional. Como medida paliativa imediata de conformidade, aplicável a partir do dia seguinte para mitigar riscos jurídicos em instrumentos assinados por clientes (incluindo CCBs e seguro prestamista), Ana Lucia propôs estabelecer um fluxo provisório e manual ([00:45:46](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.sut3hh8a2vsy)). Qualquer alteração estrutural em templates de documentos exigirá obrigatoriamente uma agenda coletiva de validação visual entre Produto e \*Legal\* antes do deploy em produção. Após a publicação, um canal dedicado no Slack notificará os times de Formalização e \*Legal\* para inspecionar manualmente as primeiras minutas emitidas na operação real ([00:41:41](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.h46ca3zoqse)). O texto padrão com as regras desse fluxo emergencial será distribuído por Ana Lucia no canal de comunicação do grupo para ajustes finais ([00:46:55](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.m4lebiew4y0v)).
  - **Planejamento do Rollout de Migração do CMS**: Fabricia Doria atualizou o status da migração do sistema de gerenciamento de conteúdo (CMS), informando que os times de \*Foundation\* e Infosec concluíram as rodadas de testes e refinamentos em conjunto com Léo Cruz e Otávio ([00:46:55](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.m4lebiew4y0v)). O plano de contingência (\*rollback\*) foi atualizado com sucesso e a janela de manutenção oficial para a virada foi agendada para a noite do dia seguinte, às 20 horas, contando com o monitoramento contínuo das equipes responsáveis ([00:48:03](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.t9k1jx4cg8dj)). Devido às limitações de tempo da reunião, Fabricia Doria reservará uma agenda dedicada de 30 minutos na grade dos participantes para detalhar a exposição técnica do ecossistema do Databricks Apps ([00:46:55](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.m4lebiew4y0v)).
  - **Engajamento Institucional no Datadog Summit**: Fabricia Doria convidou os líderes de engenharia a indicarem representantes técnicos para o \*Datadog Summit\*, evento corporativo integrado ao calendário do encontro presencial (\*In Person\*) que ocorrerá no dia 15 de setembro, em São Paulo, a duas quadras do escritório central da Creditas. O time de Observabilidade confirmou presença com dois integrantes, e Ana Lucia já forneceu a indicação de sua área de produto ([00:48:03](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.t9k1jx4cg8dj)). Thiago Goncalves passará o nome de seu liderado técnico e Eduardo Maçan avaliará junto a Ronaldo e Toca qual engenheiro direto se beneficiará mais do evento para preenchimento das vagas ([00:49:27](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.363mx62hlvsl)). Fabricia Doria tentará negociar ingressos extras com a conta comercial do fornecedor devido ao volume financeiro dos contratos vigentes, orientando o time a centralizar os nomes com ela para envio oficial das inscrições sem firmar promessas prévias aos indicados ([00:50:20](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.tsfike8xxhyj)).
  - **Conclusão das Entregas do Projeto CCB Mãe e Logística do Offsite**: Thiago Goncalves parabenizou formalmente Ana Lucia, Aurelio Saraiva e Eduardo Maçan pelo encerramento e entrega ágil do projeto de arquitetura da "CCB Mãe", destacando que a complexidade inicial estimada dava sinais de prazos muito extensos ([00:50:20](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.tsfike8xxhyj)). Ana Lucia contextualizou que a entrega exigiu alterações profundas nos sistemas de \*Banking\*, Formalização e Legal, impactando inclusive as previsões da célula de Cartão de Crédito. Ela ressaltou o ganho estratégico da mudança, que permitirá unificar linhas de crédito distintas sob um único instrumento contratual guarda-chuva, reduzindo expressivamente os custos operacionais e viabilizando o plano de \*topups\* de baixo valor (como operações piloto de R$ 200 monitoradas por Islabel) ([00:51:13](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.l9nuops8qd03)). Respondendo a questionamentos de Aurelio Saraiva sobre as auditorias contratuais das cláusulas da CCB Mãe, Ana Lucia atestou que todas as minutas foram detalhadamente inspecionadas por profissionais jurídicos e as primeiras emissões seguem monitoradas por canais conjuntos com a operação. O encerramento da sessão foi marcado pelo alinhamento de caronas interestaduais para o \*offsite\* institucional das semanas seguintes ([00:52:25](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.p4qm0yq14v7p)). Renato Zannon disponibilizou vaga em seu veículo particular para Aurelio Saraiva saindo da região de Vila Mariana, e Fabricia Doria endossou o comportamento prudente de direção do condutor com base em experiências de viagens em eventos anteriores. Thiago Goncalves ironizou as regras internas de segurança corporativa sobre o transporte simultâneo de múltiplos executivos vitais no mesmo automóvel, encerrando a chamada em clima descontraído ([00:53:28](https://docs.google.com/document/d/1urKHHsp7hwEkxsvwpvJCh2RRht4f5wkAF_EglUdMdbs/edit?ouid=108913238464406425154#heading=h.23kblbrpbyv7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=WkHbtFqUM5seK2c3CEGYDxITOAIIigIgABgFCA&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 18, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** quantidade de P tá cada vez maior, né, para revisar e a gente tá virando gargalo em vários pontos aí, né? E aí, tanto é que aí junto ali com time de effect, né, eu tenho feito também alguns outros testes aí que a gente criou umas regras diferentes de rol sets, tá? para aplicações tier 3,

**Thiago Goncalves:** Over

**Aurelio Saraiva:** pra gente flexibilizar o processo de revisão, né, do tipo eh, se a IA aprovou, eu já consigo fazer o merge automaticamente sem precisar do do humano, né, para algumas aplicações que é 3. Então isso já reduz uma uma um pouco de carga aí, né, em pelo menos em tarefas menores, né? E aí a gente deixa tarefas tipo tia zero, eh, tia um, né, para ter realmente revisão humana mesmo e tentar subir, talvez tier três e e qu três e dois, né, a gente conseguir flexibilizar o o rev, né?

**Renato Zannon:** Pô, acho que o ponto e e um argumento que eu tenho visto eh na na comunidade e tal, de modo geral, não é nem tanto achar erro no código do agente, que isso tem cada vez diminuído, né?

  
  

### **00:01:13**

  

**Renato Zannon:** Se se ele tá bem instruído, tem bom contexto. Mas eh o ser humano se contextualizar sobre a estratégia e garantir que aquilo tá fazendo sentido. Eh, e aí eu entendo que quando a gente fala de code review até no passado, a gente misturava os dois. Certo? Então eu tô ao mesmo tempo vendo se não tem nenhum typle e entendendo a estratégia que você seguiu, o caminho que você colejou e vendo se isso faz sentido. Eh, eu acho que a gente tem que achar um mecanismo só de não perder esse segundo, sabe? por mais que a gente abra a mão de fazer um code review linha a linha pro pro primeiro, porque eu percebo isso em Lindo, tipo, cara, se eu reviso o código, eh, fico 5 minutos só para revisar o o pé de um agente, eu posso até entender e falar: "Beleza, não tem nenhum problema". Só que é mais difícil para eu estudar e analisar as consequências daquela mudança e tá

**Aurelio Saraiva:** Угуm.

**Renato Zannon:** bem interado sobre o projeto, saca? Eh, onde eu tô querendo chegar é talvez a questão do 1000 Ps por semana, o gargalo não seja exatamente code review, seja o o quanto os seres humanos que estão envolvidos e responsáveis por aqueles projetos conseguem entender todo aquele volume de mudança.

  
  

### **00:02:28**

  

**Eduardo Maçan:** Não,

**Renato Zannon:** M.

**Eduardo Maçan:** eu eu fico preocupado no médio prazo, nem no longo, no médio prazo,

**Aurelio Saraiva:** Eh,

**Eduardo Maçan:** o enquanto a gente continua entendendo os projetos que a gente tem, uma vez que a gente vai ficar concentrado em revisões superficiais e aceite de código.

**Aurelio Saraiva:** eu tava justamente conversando uma parte desse problema aí ontem com com o time de afector, né, que era eh a gente precisa criar algum mecanismo de code review, tá? automatizado, tá? que o PR só deveria cair pro humano revisar se a Ia já revisou, se Ia já revisou e aprovou, que aí quando o humano entra, ele vai analisar eh fluxo de negócio, saber se qual que é o impacto daquela alteração, se aquilo ali tá esperado dentro daquela feature, que é uma feature maior, né? Eh, e não gastar tempo revisando o código, né? Eh, código, estilo, outras coisas, né? não ficar se apegando assim, ah, porque a IA escreveu com verbo diferente do que eu escreveria. Eh, assim, cara, se a Ia já aprovou o código, né? OK, então agora eu posso revisar.

  
  

### **00:03:34**

  

**Aurelio Saraiva:** Então, talvez tirar esse gargalo inicial aí que de review de código e passar a review de eh digamos assim conceitual, né? Saber se qual que é o impacto e se a Fature realmente tá fazendo o que deveria fazer, né?

**Ana Lucia:** Eu não sei se eu já tô mais otimista com a vida. E vou trazer o outro ponto de vista. Eu nesses anos que eu tô aqui, não geral, óbvio, tá? Não tô generalizando, mas eu eu vi uma recorrência alta de code reviews com baixa qualidade também, assim, muita coisa indo paraa produção com problema, a galera vi,

**Aurelio Saraiva:** Ja.

**Ana Lucia:** sabe? Nesse momento eu prefiro a IA rodando porque eu acho que ela tá vivendo mais coisa do que 90% dos dev, tá? Eh, mas obviamente tem 10% de coisas que são muito críticas. Eu até coloquei uma um tópico aqui de um problemão que tivemos. Inclusive hoje já tive reunião sobre isso com o Rômulo de novo, mas tem uns 10% da de entrega que eu acho que a gente tem que ter um controle para falar. if é estamos alterando tal tipo de coisa, precisa passar por um humano. E o outro ponto é com o avanço da IA não dá pra gente achar que a gente vai conseguir revisar tudo.

  
  

### **00:05:07**

  

**Ana Lucia:** Eh, a capacidade da IACOSP código a partir de agora se torna muito maior do que o nosso poder de revisão. Eh, então eu acho que a gente vai ter que encontrar essas alternativas mesmo, sabe? eh, de tentar entender os riscos e separar uma pequena parte onde o risco é muito alto pra gente ter um critério mais aguçado ali e o resto a gente investir na IA para revisar mesmo. No.

**Eduardo Maçan:** E acho que essa, desculpa atravessar, mas conect o que você tá dizendo. Eu acho que essa coisa da gente manter o contexto, manter o controle sobre o que foi produzido, a gente deveria materializar num papel, seja no nos staff, seja nos principles, enfim, alguém tem que ser responsável por entender o macro do dos nossos sistemas e Tak. conhece a arquitetura?

**Thiago Goncalves:** É, não, eu só ia comentar aqui, acho que alguns pontos. Eu concordo com a Lu, assim, eu confesso que eu também tô otimista, porque eu acho que aí a gente não fazia um belo code review aí, tirando alguns casos de muita exceção. Eh, no final era só alguém apertando OK ali pro negócio seguir. Eh, muita gente, inclusive acho que nem olhando o código que tava tava aprovando.

  
  

### **00:06:26**

  

**Thiago Goncalves:** Sendo bem honesto, era um sentimento que eu tinha aqui em alguns momentos. Eh, então, nesse aspecto acho que eu também tô mais otimista. E uma outra coisa que eu venho conversando, igual o Zanon também trouxe, né, na comunidade e também falando ali com o pessoal da Sierra, falando com o pessoal da Antrópic mesmo, eh, a maioria tá parando de continua sim processo de revisão de código e afins, mas com um foco muito maior em validação das funcionalidades e garantir que a coisa tá funcionando do ponto de vista do que precisa ser entregue em alguns momentos eh do que necessariamente uma uma um PR, um code review muito extensivo ali para entrar muito no detalhe e tudo mais, sabe? Eh, e tem um outro ponto que é super importante, que eu tava conversando com o Maçan e com com o Daniel, eh, a gente na IA Factory a gente tá começando a pensar já em expandir de fato ali pro lado de produto, começar a expandir daqui a pouco pro lado de produto também. Eh, porque tem uma coisa que a gente tá percebendo que tá fazendo bastante diferença no uso do Hernes ou no uso mesmo da IA, é a própria história bem escrita e definida para você conseguir manter a coerência do que tá sendo construído, sabe?

  
  

### **00:07:53**

  

**Thiago Goncalves:** E aí acho que o o Maçan tá tocando esse tema meio que à parte ali, tentando sincronizar algumas coisas e afins, mas eu acho que precisa começar a ter uma padronização mais clara sobre isso. E provavelmente se a gente tiver bem descrito também como testar e afins, várias várias outros aspectos que a gente não faz hoje na criação de uma história, isso facilitaria também bastante o processo de code review. validação das funcionalidades e, enfim, provavelmente daria para automatizar bem mais esse processo. Acho que é um próximo passo natural ali a gente começar a integrar mais o lado de produto também dentro da dos desafios aqui nosso de factory ali, principalmente, né?

**Renato Zannon:** É, eu acho que não só produto ti, mas eu acho que a gente tem que exigir um nível de entendimento do todo que antes podia vir de forma mais orgânica, porque a velocidade era compatível. Então, antes você conseguir ia pegar isso, sei lá, numa reunião do time por osmose, sei lá, tinha uma uma sprint review, beleza. Ah, eu não tinha visto que isso aí subiu, agora eu entendi que subiu, cara. Se a premissa é que a gente vai ter agentes autônomos desenvolvendo código, isso não existe mais. assim, de uma semana para outra pode ter revirado o negócio de conta cabeça.

  
  

### **00:09:18**

  

**Renato Zannon:** Eh, e aí assim, eu a nível de de achar bucks no código, tô bem confortável de imaginar um futuro que a gente consiga não depender mais de humanos para isso, exceto em casos muito críticos ou muito complexos. Eh, mas sobre ver como aquilo se encaixa no todo, consequências de ter uma breaking change nessa PI, eh, que que muda se isso aqui muda para aquilo e tal, e vai ter o serviço downstream que tava esperando outra coisa. Eh, assim, com seres humanos a gente já se perde nisso. Se a gente aumenta a velocidade, eh, eu não acho que a gente tá preparado, sabe? E não acho que vai ser o code revivil b que vai ajudar. eh, talvez no sentido de tirar o workload do humano e forçá-lo a focar em outros aspectos, mas acho que isso não vem naturalmente. Acho que a gente tem que ter bem direto nesse ponto assim sobre essa essa responsabilidade do humano de garantir que as peças estão se encaixando, porque isso aí só vinha nos code reviews de alta paridade que eu concordo com você, eram raríssimos. Tá no

**Aurelio Saraiva:** Eh, esse esse é o ponto ponto crítico no COD review, né, que assim, eh, o nosso COD review no geral já era ruim, né?

  
  

### **00:10:35**

  

**Aurelio Saraiva:** Eh, não era bom, as pessoas só aprovavam, mas existia um fator que contornava esse review ruim, que era a pessoa que era aluno do do PR, ela mergeava, né? E em cenários crítico, ela acompanhava o datadog para ver se tava quebrando, fazer alguma alguma coisa assim. Com o volume de de perge que a gente tem, né? É, é difícil acompanhar o datadog de tudo, né? Se a se a I tá revisando o código e aprovando, emergendo automaticamente, né? Eu tô mandando code para produção e não tem nenhum humano verificando data doog, né? Eh, então tem esse esse acompanhamento pósmerge, né, que era feito mesmo de forma orgânica, que reduzia um pouco o impacto do review ruim, né? Eh, se a gente ter o review automático, né, e o devin vai mais acompanhar o data do Dog, né? Aí eu acho que aí eh a gente precisa eh acelerar na verdade, né? é o outro ponto que é o roback automático, né? Como é que eu consigo instrumentar as aplicações, né, para fazer roback automático e bloquear esteira de deploy daquela aplicação até que um humano resolva, né, eh, manualmente, claro, ouai em algum outro momento, né, mas a gente só vai conseguir ter realmente confiança no processo de merge automático em aplicações um pouco mais críticas, né?

  
  

### **00:11:58**

  

**Aurelio Saraiva:** Yeah. Não tô falando de de TI zer, sabe? Ou TI1, mas assim, até mesmo TI2, se eu tiver o Rback automático, porque se eu dependendo da aplicação TI2, eu eu derrubo uma parte da empresa fácil, né? Então, a gente precisa construir alguns ferramental aí, ferramentais para poder avançar nisso.

**Eduardo Maçan:** Levantei a mãozinha só para ver se a gente queria dar uma passada pelo pelo backlog ali de temas que ficaram da da semana passada. E aí a não, o papo tá ótimo. É onde eu gosto de conversar do que eu mais gosto, mas eu acho que é só pra gente ver o backlog lá. E aí uma coisa que eu não adicionei, vou deixar pro final. Thiago, se você tiver algum update naquela história que a gente falou na sexta-feira da de communication lá com os te etc, seria interessante a gente ter, mas fica pro fim se rolar, se der tempo.

**Thiago Goncalves:** Vou colocar aqui só para não esquecerem, tá bom?

**Eduardo Maçan:** Aí se se não der tempo a gente na próxima.

**Thiago Goncalves:** Ah, eu posso falar um minuto disso porque eu acho que não vai ser nenhum minuto, tá? Eh, só, mas só para trazer contexto, tá?

  
  

### **00:13:13**

  

**Thiago Goncalves:** A gente passou a missão de fazer o levantamento e o refinamento. Acho que eu acho que eu mandei em algum canal, se eu não mandei, eu escrevi e ficou no rascunho. Esqueci de dar enter, tá? Achei que eu tinha mandado aí. vai ser a Júlia Shiba que vai fazer, que é a PM de Comunication. Acho que aquela discussão que a gente falou, né, que é o lugar certo, a gente só não tinha colocado lá por causa do do PM que tava lá, que não dava conta naquele momento. Inclusive também a gente aproveitou que, infelizmente, o Léo ali, né, eh, Cruz, teve uma perda na família e precisou ficar afastado. Aí a Júlia tá fazendo o refinamento, então ela já falou com Legal, ela falou com algumas pessoas também de marketing, de negócio e afins. E eu queria até ver com vocês quem aqui seria importante também ela falar. Eu eu recomendei falar com Aurelio, tava um pouco a par do tema e afins, mas não sei se também seria bom falar com o Zannon, com você, Naluco, você maçã, eh, para fazer a a conversa.

  
  

### **00:14:22**

  

**Thiago Goncalves:** E aí, amanhã ela vai fazer uma apresentação, mais do que ela levantou de tudo aqui para mim e para para Carol de todas as informações do contexto que ela pegou também, eh, paraa gente ver se tá suficiente paraa gente ter a discussão na sexta-feira. E aí na sexta-feira eh acho que melhor do que ela do que eu levar ao que ela tá montando, seria adicionar ela, o Tom e o Carlos que tá participando desse levantamento também. na nossa reunião que a gente teria sexta-feira em algum horário que eu confesso que eu não sei. Sei se eu tô no como eu tô no convite com

**Ana Lucia:** que ia falar. Eu acho que essa agenda ainda tá na quinta de

**Thiago Goncalves:** você.

**Ana Lucia:** manhã.

**Thiago Goncalves:** Tá,

**Ana Lucia:** A gente precisa alterar paraa sexta e adicionar as pessoas. M.

**Thiago Goncalves:** mas aí o que que eu posso fazer? Deixa eu só confirmar se ela vai ter todas as informações, porque como o Léo tava afastado, ela não conseguiu pegar todo o contexto que o Léo tinha, então ela teve que correr atrás eh de de várias coisas. Então eu acho que pode levar um pouco mais para ela ter uma boa informação pra gente discutir. Então talvez eu confirmo com vocês amanhã depois que eu ter o papo com ela, se a gente tá maduro o suficiente para ter a discussão na sexta, senão a gente talvez possa colocar ela pro começo da próxima semana.

  
  

### **00:15:37**

  

**Thiago Goncalves:** Aí dá mais uns dias para ela para ela conseguir mergulhar um pouco

**Eduardo Maçan:** Boa.

**Thiago Goncalves:** mais.

**Eduardo Maçan:** Porque isso isso é importante para mim. Então, tendo uma conversa também com a Aurelio e com Zanon sobre o tema de accounts, eh, de como reiniciar esse tema dentro do time, que foi era parte de core components. Aí a gente teve saídas lá, ficando com uma pessoa só, colocamos para dentro de orquestração temporariamente, mas eu quero destacar esse time de volta com eh e de usuários e accounts, né, além do Persons. E acho que isso mais do que tangencia, eu acho que é uma parte importante da discussão também que diz respeito a, pelo menos na parte dos usuários que são identificados, né? A parte dos anônimos é uma coisa que fica ali em adquisition,

**Thiago Goncalves:** Boa.

**Eduardo Maçan:** etc. E a gente tem que fazer essas duas coisas conversar, né?

**Ana Lucia:** Eh

**Thiago Goncalves:** Legal.

**Eduardo Maçan:** também nesses papos.

**Thiago Goncalves:** Beleza. Eu vou pedir para para ela puxar você, Maçan, para conversar.

**Ana Lucia:** Esse ponto aí que você trouxe, Massa, se for retomar lá, acho que é uma visão importante, porque no paralelo, Ligam, não para de me pingar aqui sobre a discussão do remover conta, que é diferente de anonimizar dados e etc.

  
  

### **00:16:55**

  

**Ana Lucia:** Eu conversei com o Maçan para entender quem de produto deveria entrar nesse tema comigo para sentar lá com de liga ou entender melhor a demanda, etc. e tal. Eu envolvi a Carol e o Igor, eles ainda não conseguiram puxar isso, mas se a gente vai retomar essas discussões ali,

**Eduardo Maçan:** No.

**Ana Lucia:** eh, eu posso te incluir nessas trades e tal e depois a gente entender ali como é que vai avançando.

**Eduardo Maçan:** Eh, eu

**Ana Lucia:** Um ponto que eu tinha só comentado com o Thiago especificamente sobre o OPTIN,

**Eduardo Maçan:** acho

**Ana Lucia:** na minha cabeça, é que a pessoa de produto precisa falar com legal. Le tem que trazer se opin é de conta ou de pessoa. Eh, e aí com esse direcionamento aí acho que a gente consegue direcionar um pouco mais a solução,

**Thiago Goncalves:** Eu eu

**Ana Lucia:** né?

**Eduardo Maçan:** É, concordo.

**Thiago Goncalves:** só sobre esse ponto, eu confesso que eu não tô otimista com legal de dizer isso pra gente, tá bom? Porque eles colocaram o OPTIN num negócio só. E aí a gente, aí eu pedi para ela puxar essa discussão, ó, fala com legal se precisar ser e optim da conta, eh, optim por canal, sabe?

  
  

### **00:18:07**

  

**Thiago Goncalves:** Se eu quero falar no WhatsApp, se eu quero falar e-mail, se eu quero falar por celular e afins, qual que é o caminho aqui? E aí acho que ligou,

**Eduardo Maçan:** A minha não,

**Thiago Goncalves:** falou assim: "p\*\*\*, eu não faço a mínima ideia,

**Eduardo Maçan:** a minha experiência,

**Thiago Goncalves:** mas tô tentando estressar esse assunto ali, pedir pra Júlia tentar dar uma estressada, tá?

**Eduardo Maçan:** a minha experiência com Lag nesse tema em outros lugares foi sempre assim, não, mas a gente tem que fazer por canal ou por não? Sim, se for Liga sempre vai colocando mais e mais e mais, pelo menos sempre colocou mais requisitos. Eu acho que a gente tem que, tipo, o nosso trabalho nesse tema, eh, vai ser encontrar o mínimo viável dentro do tema pra gente implementar.

**Thiago Goncalves:** Sim.

**Eduardo Maçan:** Se a gente for depender de liga ou especificar, cara, esse negócio fica gigantesco.

**Thiago Goncalves:** É, é, mas aqui eu tô vendo o contrário, tá?

**Renato Zannon:** É.

**Thiago Goncalves:** Tô vendo que ligam não tem muita visão assim do que deveria ser.

**Eduardo Maçan:** Que bom, cara, tipo, vai ver,

**Thiago Goncalves:** Então tá sendo um pouco contrário, curiosamente.

  
  

### **00:18:59**

  

**Eduardo Maçan:** vai ver que vai ver que o pessoal não tá tão ligado nisso porque a gente tem muito muita base legal para apoiar, porque aqui a pessoa tá pedindo um financiamento, a gente tem que ter o direito de cobrança. Em outros lugares em que as bases legais são mais fracas, você tem que justificar muito. Eu eu já vi que eu era bem mais receoso com isso.

**Renato Zannon:** É, comentário super rápido, assim, minha impressão é liga o sempre vai ser subjetivo, né? Eh, e vai ajudar a ver qual que é o cara daqui não pode, mas não é produto. Então, a gente tem que assim ter as nossas regras e perguntar paraa legal se isso atende a regulamentação, ao invés de pedir para legal falar pra gente quais deveriam ser as regras. pelo menos é é a forma que eu tô tô enxergando.

**Aurelio Saraiva:** Eh, comentário rápido também, mas eh eu também já tive vários embates comigo, né, de coisas que ele pede, né, tem que ser assim, mas a galera às vezes não entende como é que é o nosso processo, não entende base de dados, não entende fluxos, né? E quando a gente para para explicar um pouco mais intensivamente com eles, n, OK, agora entendi, OK,

  
  

### **00:20:12**

  

**Thiago Goncalves:** Ora

**Aurelio Saraiva:** então tem uma brecha aqui pra gente não precisar fazer tal coisa, né? O ponto é que eles não são tecnologia, então eles não compreendem uma série de de assuntos, né? Mesmo uma pessoa de ligo especializada em digital, né? O conhecimento dela é bem limitado com relação ao que realmente acontece no dia a dia, né? Então, às vezes precisa gastar um tempo eh explicando, desenhando, por sabe, se e achar uma alternativa com eles, né?

**Ana Lucia:** Eu

**Thiago Goncalves:** Boa. Vamos pro próximo tópico.

**Renato Zannon:** Налоша Tak.

**Thiago Goncalves:** Já que eu tô na

**Renato Zannon:** Yeah.

**Ana Lucia:** queria Ja. trazer uma, mas é muito importante o Maçan,

**Thiago Goncalves:** aí.

**Ana Lucia:** tá? Que é, não é nem da semana passada, é dessa semana, que é um tema bem quente, muito, muito mesmo explodindo. Mas passando rapidinho sobre temas da semana passada, é bem rápido mesmo. Certificados de aplicação só eu acho que vale socializar, que eu nem vi depois, Aurélio, se rolou a agenda. Você participou dessa agenda?

**Aurelio Saraiva:** Eh,

  
  

### **00:21:27**

  

**Ana Lucia:** É, mas eu acho que só socializar,

**Aurelio Saraiva:** sim.

**Ana Lucia:** né, que a gente teve um problema num dos birôs que a gente consome, questão de certificado em específico, né? E aí eu acho que a gente teve uma questão de tentar descobrir de quem que teria que cuidar dessa questão do certificado, saber que vai expirar e etc, né? Porque tem as questões ali dos birô dentro do crio, que acho que é de repente é um recorte e tem outros recortes. Aí eu ia trazer só que o Rodrigo ia como era na semana passada, né, que o Rodrigo como foi o time impactado lá por último, tava puxando, mas não sei Aurélio, como você participou, se tiver algum ponto que você queira socializar, Zannon falou que quer trazer também. Yeah.

**Renato Zannon:** Ah, tô assim, minha minha visão sobre primeiro a gente chegou à conclusão que lá eh a gestão do e aí eu queria generalizar de certificado também, tá? falar de credencial de aplicação, eh, até para separar de outros cases, eh, credenciais de aplicação precisam ter uma gestão centralizada, não necessariamente ownership centralizado. Então, por exemplo, eu posso ter uma credencial lá do Civil que, cara, eu sei lá, só o time de Risk vai saber como mexer naquele negócio, mas eu tenho um lugar que me diz que aquela credencial está para inspirar daqui a um mês e aí tem um clima que é responsável por garantir de achar o de algum jeito e garantir que a campo seja renovado antes que cause um incidente.

  
  

### **00:23:09**

  

**Renato Zannon:** Eh, o direcional ali tava aparecendo pra gente centralizar isso em Ops. Eh, até o o Wagner montou ali uma uma visão inicial, uma planilha e tal, que a gente vai evoluir para ir trazendo algumas das credências que a gente já falou que estão rolando. Eh, também teve um tema lá sobre centralização a nível de infraestrutura, mas isso não avançou tanto e acho que não é necessário para essa discussão. O ponto é localizar a responsabilidade de garantir que essas renovações não passem em branco. É, e aí isso ficaria em Ops, a princípio.

**Fabricia Doria:** Esse é um tema que eu já tinha conversado com a Analu no passado. A gente já tava com um alinhamento, né, de que isso precisava ir para Etiópes. Acho que agora é só acelerar, porque tem que avisar com tempo de antec. cedência, né? Tem que ser alguma coisa que tenha um fluxo claro e dê tempo de atuar em cima disso.

**Renato Zannon:** Sim.

**Ana Lucia:** repede sua frase de efeitos,

**Renato Zannon:** O ponto que acho que ainda tem.

**Ana Lucia:** Anão, porque eu tô até anotando. Eu sei que vai ter a transcrição depois,

**Renato Zannon:** Opa,

**Ana Lucia:** mas enfim.

  
  

### **00:24:11**

  

**Renato Zannon:** qual que foi minha frase direita? Não

**Ana Lucia:** Como você começou? Ah, aqui o que é responsável,

**Renato Zannon:** sei.

**Ana Lucia:** o que vamos centralizar pá cada time aula, né?

**Renato Zannon:** É, é, é.

**Thiago Goncalves:** da tão centralizada,

**Renato Zannon:** e gestão centralizada,

**Thiago Goncalves:** né?

**Renato Zannon:** não necessariamente erership centralizada. Eh, e aí esse é um ponto, inclusive que acho que a gente vai ter que discutir mais sobre como operacionalizar, tá? Eh, quando a gente fala de credencial de aplicação, eh, é muito descentralizado hoje. Então, por exemplo, a um time lá da na tá fazendo a implementação, trust, tá integrando com um fornecedor novo. Aí esse fornecedor novo manda uma API aqui pra gente que a gente tem que colocar na nossa aplicação. Qual outro time fica sabendo que existe essa IPI do fornecedor tal que tá tal na chave no SSM, na WS? e que esse negócio inspira daqui 5 anos. Absolutamente ninguém. Eh, isso sem falar do jeito que normalmente chega, né? Se não é por WhatsApp, é por e-mail, é por algum jeito, na mão de o dev lá que vai e coloca isso na AWS.

  
  

### **00:25:21**

  

**Renato Zannon:** Eh, acho que tem uma segunda discussão aqui que é, cara, será que a gente não deveria mudar esse processo e colocar esse tipo de gestão de credenciais centralizado também? eh colocar, por exemplo, o Infossec no no jogo e falar que qualquer tipo de credencial produtiva, na verdade, só só passa pela mão de Infosc. Isso é uma segunda discussão, tá? Eh, e se a gente não for por esse caminho, como que a gente garante que essas credenciais aleatórias elas ficam registradas em algum lugar? Eh, não a credencial em si, mas enfim, o fato de que essa credencial existe fica mapeado nesse nessa gestão centralizada.

**Aurelio Saraiva:** É, e vale também, a gente também falou sobre o os certificados CNPJs que rolam pela Creditas de formas descentralizadas, né? Esse era outro problema também aí que é usado para acessar cartório, acessar ponto golv, acessar uma série de ferramentas do governo e assinar eh a data

**Ana Lucia:** Data pré Yeah.

**Aurelio Saraiva:** prév, assinar qualquer documento em nome da Creditas e ou em nome da SCD, né? Eh, não tá muito claro que que as pessoas conseguem fazer isso, né? Mas é uma um risco que pode ser feito, né?

**Thiago Goncalves:** Ô Fá, não sei se tem muita relação aqui um pouco com o tópico que a gente tava conversando esses dias de começar a amadurecer mais governança de IT governance, né?

  
  

### **00:26:46**

  

**Thiago Goncalves:** eh para definir bem esses processos, definir eh acho que que tem um pouco de relação do que a gente tava falando também. Acho. tem relação com o ops, sim, que a gente estava falando, né, total aqui, mas também do lado de governanças, esses pontos de de processo padrão aí que a gente precisa ter e tudo mais,

**Fabricia Doria:** É,

**Thiago Goncalves:** pode ser interessante,

**Fabricia Doria:** tem a ver sim.

**Thiago Goncalves:** né?

**Fabricia Doria:** E eu acho que foi até com a Malalu que eu conversei que no passado tinha um histórico de ter tido, né, eh, uma estrutura de governança de TI para olhar esses processos, mas eu acho que isso acabou se perdendo e ficou na responsabilidade de cada área e aí cada um tá fazendo do seu melhor jeito ali. Mas Cint tá assim e eu tô conversando com o Leandro sobre esses processos aqui. vou fechar com ele um plano mais estruturado, algo assim mais materializado aqui dos principais processos para poder compartilhar e aí vocês também trazem insumos, tá?

**Ana Lucia:** quer falar o ponto de vocês aí.

**Thiago Goncalves:** Se quiser eu posso ir para um bem rápido aqui.

**Fabricia Doria:** Vai pro teu, depois eu falo aqui. M.

**Thiago Goncalves:** Não, o meu é do data bricks apps lá.

  
  

### **00:28:10**

  

**Thiago Goncalves:** A gente tava falando, acho que semana passada a gente acabou falando também sobre uso de dados transacional data doog na operação e tudo mais, né? Eu acho que bom, a gente tá rodando lá com data briefs e afim estamos conversando bastante com eles. Acho que tem várias soluções lá que possam ser excelentes e uma delas que eu vejo com bastante potencial de ajudar a gente nesse tipo de resolução, que inclusive dá autonomia para as áreas do próprio negócio construir essas visões e a gente integrar isso nos nossos backoffs e no portal de operações ou na plataforma de de crédito e afins, seria o apps. E aí eu queria ver com com vocês, talvez na Lu, vocês usam muito isso, vocês têm muito esse mix de engenharia e de negócio tendo que ver às vezes a as mesmas métricas. E eu queria ver com vocês se a gente conseguiria talvez testar o apps junto com vocês para ver se de fato poderia ser uma solução que a gente deveria tá tá considerando. Independente de qualquer coisa, a gente tá rodando o data bricks lá e ele tão tão tá sendo bem promissor. Eh, a gente não paga lá por produto, né? Então, se a gente não conseguir testar agora, OK, pode ser que depois, se a gente fechar um contrato, a gente teste e se der bom é só a gente utilizar que a gente só paga processamento, né?

  
  

### **00:29:28**

  

**Thiago Goncalves:** Eh, mas seria legal, seria legal ter uma visão porque poderia ser algo promissor aí pra gente testar.

**Ana Lucia:** Ah, quem que do seu time tá liderando isso? A

**Thiago Goncalves:** Tá Dani com A aqui que é um mix dos dois para para essa frente,

**Ana Lucia:** Dani,

**Thiago Goncalves:** mas quem tá mais técnico ali é o time do Alê que tá tá rodando os testes.

**Ana Lucia:** tá bom. Eu acho uma boa. Eh, inclusive rolou um strress semana passada que interrompeu meu cochilo da sessão da tarde. Eu ainda tava de férias e eu tive que entrar por conta de data do Dog. Os dashboards que a formalização usa e que eu nem sabia e os dashboard de motores param de funcionar. O Rômulo descobriu que a galera tava há um mês as cegas aprovando coisas e aí ele aí do nada, né, meu celular falei: "Meu Deus, alguém morreu". Aí fui ver, eram os dashboards que tinham parado de funcionar porque a gente colocou algum tratamento de dados sensível, CPF e tal, e quebrou os dashboards deles, tá?

**Thiago Goncalves:** Ah, e aí minha visão lá é que é muito, dá para dar muita autonomia pro,

**Ana Lucia:** E eles têm,

**Thiago Goncalves:** pra área de negócio.

**Ana Lucia:** tá, isso que me admirou, porque eu falei assim, gente, como é que a gente criou esses dashboards todo para essas áreas?

  
  

### **00:30:52**

  

**Ana Lucia:** A gente não sabia, foi a gente que criou, né? Ah, eu fui ver, não, o time de motores tem acesso para criar dashboards no data do Dog. Acho que formalização também. Então eles conseguem criar os próprios dashboards.

**Thiago Goncalves:** Ah, tá.

**Ana Lucia:** Eh,

**Thiago Goncalves:** Mia não é um problema, então para isso.

**Ana Lucia:** autonomia não é o problema, eles que estão criando, tá?

**Fabricia Doria:** Revisão de acesso.

**Ana Lucia:** Eh, mas independente disso, né, o ponto que eu até trouxe na tradica lá quando deu o problema, que o pessoal começou assim, é um problema de acessos e tat tá tá. Aí eu envolvi uma galera aqui, Zannon achando que era acesso. Não, não, não é. É o dashboard que quebrou. Eh, antes da gente tirar acesso, falar e tal, acho que a gente tem que fazer essa poque, validar que a gente tem uma alternativa paraa galera, para eles também não trabalharem as cegas, isso não é viável. Funcionou, a gente começa a tombar. Eh, aí eu acho que é só pedir para procurar o Edu e o Rodrigo ali do meu timity que eles, o Edu trabalhou super. O Edu tá com a lista de dashboards que a gente pediu para essas áreas, tá?

  
  

### **00:31:59**

  

**Ana Lucia:** e aí consegue apoiar pra gente fazer uns testes. Sim.

**Thiago Goncalves:** Boa. Legal. O Edu e o Rodrigo, né?

**Renato Zannon:** pegando a carona nesse tema aqui, só para comentar algo, acho que importante pra gente pensar na alternativa também. Eh, acho que o ponto pacífico que o Data Dog não não há solução para isso, mas eu acho que esse e esse incidente que a gente, entre aspas aqui, que a gente teve eh mostra um ponto que a gente tem dor inclusive na pipeline analítica, tá? que é um contrato implícito que os deves não enxergam, que é entre detalhes de implementação da aplicação e algo que dá visibilidade sobre a aplicação na outra ponta. Então, seja fazer um CDC com base na no esquema da tabela direto, implicitamente montar um dashboard depois com 10 kg de SQL, seja consumir o log da aplicação, esses dois é tipo, cara, Yeah. Eu não assinei esse contrato e você tá assumido que eu vou cumprir ele. Eh, eu vejo como um risco eh se a gente continuar com esse pattern no data bricks. Por mais que a gente, cara, seja mais rápido, lindo, maravilhoso, se a gente se basear no esquema da tabela sem avisar os de que a gente tá se baseando naquilo, isso é um problema.

  
  

### **00:33:18**

  

**Thiago Goncalves:** Não, sem dúvida nenhuma. Essa é esse é um ponto que a gente tem que que endereçar. Na verdade, é isso que vai mudar boa parte do jogo, né? Ah, a gente só tá mudando alguns elementos, né? E aí dentro do pensamento sistêmico, se a gente muda elementos, é onde a gente tem menor impacto. Quando a gente muda processos, os fluxos ou propósito, é onde a gente tem maior impacto. Então esse esse é um um bom ponto aí, tá?

**Aurelio Saraiva:** Ô, ô Ti, eh, prazendo também, cara, eu tenho ouvido de alguns devs, tá, que estão tendo que buscar alternativa para métricas de analíticas, né, porque a justificativa é segue Segment é muito caro, então a gente só pode mandar para lá o que é muito, sabe? Ou seja, não sei, a gente tem alguma limitação aí com segment, com custos, né? Eh, não tenho tanta visibilidade sobre isso, tá? Mas eh tá sendo colocado como impecílio para mandar métricas pro pro segment para dar visibilidade, tá? Aí o time tá tendo que contornar isso de outras formas, né?

  
  

### **00:34:27**

  

**Aurelio Saraiva:** Eh, porque a gente não quer enviar alguma coisa pro para lá para mostrar no Mixpin, seja para fazer qualquer coisa.

**Thiago Goncalves:** É, essa é bem estranha, tá? Aí, Aurélio,

**Aurelio Saraiva:** Isso em modernização,

**Thiago Goncalves:** se você tiver um cara,

**Aurelio Saraiva:** tá? Bastante ali que a gente tá criando muitos eventos lá e e tem gerado esse tipo de coisa,

**Thiago Goncalves:** mas a gente não paga,

**Aurelio Saraiva:** tá?

**Thiago Goncalves:** a gente não paga por eventos na segment, a gente paga por MTUs, né, que é o Monc Tracker User. Então, a partir do momento que o cliente criou um lead com a gente, qualquer coisa que a gente coloque na jornada, qualquer evento que a gente coloque depois, a chance dele gerar um custo extra pra gente é muito pequena, porque a tendência é que nos 30 dias ele entre na página, ele continue vendo e o nosso volume é relativamente pequeno nessas etapas. Então, basicamente a gente já tem esse funil como um todo. O que impacta a gente muito em custo lá na segment, por exemplo, blog. blog é um problema, porque aí blog eu posso ter um volume gigantesco com ninguém no funil e aí eu aumento muito o meu MTU porque é tudo anônimo, sem identificação.

  
  

### **00:35:29**

  

**Thiago Goncalves:** E aí esse é um problema. Então esse esse esse é um ponto se alguém tá dando essa desculpa e afins, eu acho que não faz sentido. E aí você me envolve ali quando o pessoal trouxer esse esses pontos. O que a gente tem problema sim é trazer os dados da segment pro R shift é uma coisa, é é um custo absurdo, porque Yeah. é tudo o evento muito pequenininho, afins, isso tem um gera um custo muito alto ali pra gente conseguir analisar esses dados. Então, às vezes é melhor ser big queer, por exemplo, ou uma outra solução depois que a gente ainda precisa estudar,

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** mas o custo de eventos ali da nova jornada, isso não deveria ser um problema, mas me envolve nesse negócio

**Aurelio Saraiva:** Ah, talvez, talvez,

**Thiago Goncalves:** aí.

**Aurelio Saraiva:** talvez seja esse, esse daí, tá? É que assim que é, ou seja, é capturar eventos via segment de navegação e outras coisas assim, né? e disponibilizar isso no ambiente analítico, tá? Eh, talvez não seja não, talvez não seja só o segmento, tá?

**Thiago Goncalves:** А,

  
  

### **00:36:33**

  

**Aurelio Saraiva:** Talvez seja talvez de liberar esse ver no ambiente analítico. E aí tá sendo criado alternativas, né, para poder disponibilizar isso pro pro time analítico conseguir fazer as queres corretamente,

**Thiago Goncalves:** esse pode ser um problema,

**Aurelio Saraiva:** né,

**Thiago Goncalves:** mas acho que dá pra gente tentar fazer isso de maneira um pouco mais controlada, pelo menos pra nova pra nova jornada, assim, talvez.

**Aurelio Saraiva:** tá?

**Thiago Goncalves:** coisa segregar e afins pra gente ter uma visibilidade de custo melhor sobre

**Aurelio Saraiva:** É porque Ah,

**Thiago Goncalves:** isso.

**Aurelio Saraiva:** beleza. Depois a gente fala mais sobre isso.

**Ana Lucia:** Massa voltou. Ai, desculpa. Você ia falar?

**Fabricia Doria:** Não, não,

**Ana Lucia:** Fala.

**Fabricia Doria:** eu ia falar, termina o teu assunto que daí eu falo aqui da da migração do semestre. M.

**Ana Lucia:** Eu vou tentar falar rápido. Não sei quem acompanhou o BPM da última segunda-feira, mas tivemos um problema daqueles assim, ó, né? Resumo, eh, data préve lançou a possibilidade da gente trabalhar, já tem meses, isso tá, com garantias no produto de consignado. Tem uns três meses já, mais ou menos.

  
  

### **00:37:38**

  

**Ana Lucia:** Isso aí, dois, três meses. Tô perdido. Eh, até então a gente não tinha garantia. Se o cliente perdesse o emprego dele, a gente tomava o prejuízo, tentava cobrar pessoa física e etc. Essa questão da garantia, a gente tem direito a parte do FGTS ou parte das rescisões da pessoa e etc para ajudar pagar essa dívida que ficou aqui, caso ele seja desligado, tá? Do da empresa dele. Então é um produto muito importante pra gente e que a gente e e o Sérgio, inclusive pede pra gente separar em dois produtos, né? Tem o consignado com garantia e o consignado sem garantia. a forma de precificar, os riscos são diferentes e afins. E a gente tem visto muito mais a aceitação do consignado com garantia, inclusive, né, pelo pelo nosso público. O fato que é é que passamos meses no ar com esse produto e no na CCB, no documento, contrato que o cliente assina, não tinha a cláusula de garantia, ou seja, originamos milhões que a gente não tem um instrumento jurídico que nos respalde para fazer depois eh o recebimento disso. Menos pior que a gente registra isso na data prévia, independente do nosso contrato aqui. Então, a gente acabou de receber a primeira leva de repasse de garantias, mas pode sempre ter um cliente chato que fala: "Não, você tá puxando aqui meu FGTS, minhas arolas recisórias" e não tinha nada no contrato, né?

  
  

### **00:39:10**

  

**Ana Lucia:** Eh, então assim, a a o problema que teve não foi pequeno, é um problema bem grande, bem grave, inclusive deve vir no offsite que a gente vai ter alguma discussão sobre como a gente melhora os nossos processos e governanças de fluxos como esses, tá? Que são bem críticos. Ponto um, hoje eu tive uma conversa com Rômulo Massuk, inclusive sobre isso. Eh, falamos do mapeamento de fluxos críticos para acreditas, basicamente onde a gente pode ter prejuízo e etc e tal. Parece que a Camila Bianco tá fazendo alguma coisa já sobre isso, já vinha fazendo. Eu sinalizei a importância de te envolver, Fáb, porque eu acho que também tem uma questão do BIA pelo nosso lado aqui, que complementa essa visão e tudo mais. Eu falei que era importante você tá envolvida. Eh, muita discussão se teve, né, e tá na cabeça de todo mundo. Ah, vamos automatizar as validações, volta um pouco no começo da nossa agenda, tá? Automatizar testes, etc e tal. E aí também conforme o começo da nossa agenda, eu já bati na tecla de que aí o pessoal tá empolgado com seu robozinho. Eduardo Maçan tá fazendo várias propagandas que você tem um robozinho que fica rodando o

**Aurelio Saraiva:** M. Eu fiz uma

  
  

### **00:40:27**

  

**Ana Lucia:** sistema e criando cenários de teste que não existem e

**Fabricia Doria:** Só por Deus.

**Aurelio Saraiva:** call antes dessa reunião aqui com ele,

**Eduardo Maçan:** Что?

**Ana Lucia:** etc.

**Aurelio Saraiva:** tá? que ele queria ver detalhes.

**Ana Lucia:** Exato. E aí eu falei o negócio que o Aurélio criou, ele vê lá um IF. Quantas possibilidades aquele IF vai dar? Basicamente aí ele fala: "Olha, tem 10 cenários aqui de teste, mas para cobrir tudo o decif precisava de 30. Ô Dev, toma aqui, ó, 20 para você aprovar porque tá faltando." Agora a IA, ela não vai adivinhar alguma coisa que ela não tem input. O bug que a gente teve eh eh foi um bug de uma feature que tem que tá mapeado em algum lugar que aquilo era esperado, senão não tem como aí avalidar que eh faltou o negócio de garantias, etc. Então, esse ponto que a gente tava falando também mais cedo sobre os avanços da EA Factory para que a gente trabalhe com as histórias, com os requisitos, é fundamental para que a gente consiga rodar suitches de teste em staging e depois em produção, porque a gente sabe que em staging tudo funciona, vai pra produção buga, a gente tem que conseguir inclusive rodar em produção.

  
  

### **00:41:41**

  

**Ana Lucia:** Mas eu acho que isso é uma discussão que a gente vai ter agora neste exato momento. Por isso que eu tava esperando você voltar em maçã, porque como você cuida do time de contrats, especificamente sobre CCBS, que que eu quero levar de direcionamento pros times? Mas a gente precisa, esse grupo tá alinhado. dessa direção até a gente ter algo automatizado, supímpano, né? Não dá para amanhã a gente ter de novo uma CCB no ar com um problema que não tem um campo que é importante, que depois um cliente vai entrar com um processo aqui entre com a gente, etc. E aí o que que eu queria trazer de proposta é até a gente ter esse cenário ideal automatizado, quando a gente tratar especificamente de alterações em CCBS, a gente tem um processo diferente, a gente não liberar esse negócio em produção sem uma agenda de review com o time de produto e o time de liga todo mundo validando isso, beleza, vai pra produção. Ainda indo pra produção, não quer dizer que tá certo. Então tem que ter também um Slack com o time de formalização, o time de legal, que os primeiros casos saindo com a nova versão da CCB, eles têm que validar pra gente não passar três meses emitindo CCB errada e depois falar: "Olha, originei tantos milhões e a CCB estava errada e depois eu posso tomar um processo do cliente", etc e tal.

  
  

### **00:43:10**

  

**Ana Lucia:** Era isso. Eu queria meio que separar em dois cenários, sabe? o emergencial, porque não, a gente não pode amanhã ter de novo esse problema, senão aí a casa cai.

**Eduardo Maçan:** É, eu ia comentar até na no momento que a gente estava discutindo ali sobre os 110% automáticos do do Aurélio. que assim, isso nunca seria pego, eh, porque não é uma questão de código, isso aí é uma questão do template do contrato que não tinha não sei o quê. Está num nível de abstração bem acima do do sistema ali. Então, eu acho que no alguma coisa, algum alinhamento, algum check, double check, eh enquanto a gente não tem uma uma alguma coisa um pouco mais robusta, é inevitável. Agora também eu perguntei pro pro pessoal de contacts como é que como é que isso aconteceu? existe não, a gente não tem uma lista de campos obrigatórios que precisam ser preenchidos para que o eh, pelo que eu ouvi, a gente tem, mas eles não tinham sido configurados para esse caso. E aí eu falei para eles eh olharem e fazer um enforcement de eh de coisas que que assim estejam configuradas e não tenham um uma classificação de de sei lá, algum alguma marcação de revisão daqu da obrigatoriedade ou não daqueles campos ou que estejam sem campos obrigatórios assim eh eh assim declaradamente isento de campos de campos obrigatórios.

  
  

### **00:44:43**

  

**Eduardo Maçan:** sabe, alguma coisa tipo campos obrigatórios, nenhum, que isso gerasse um erro, que a gente deveria do nosso lado também ter um enforcement de para ter certeza que esse tipo de coisa não passe por um erro, sei lá, alguém que esqueceu de marcar um campo Yeah.

**Thiago Goncalves:** Yeah.

**Eduardo Maçan:** como obrigatório ou esqueceu de marcar campos obrigatórios num novo contrato. Então, eu também já puxei isso com eles lá. Eh,

**Ana Lucia:** é que foram novos campos, tá?

**Eduardo Maçan:** legal.

**Ana Lucia:** Tentando também ajudar o time, foram campos novos, eram campos que não existiam mesmo, que é os campos da garantia.

**Eduardo Maçan:** E aí eles não foram configurados nessa. Pois é. Então,

**Ana Lucia:** A demanda era ter novos campos,

**Eduardo Maçan:** a gente,

**Ana Lucia:** entendeu? Yeah.

**Eduardo Maçan:** entendeu? E e a gente também ficou, eu acho que a gente deveria ter um double check nas duas pontas. E isso eu já pedi pro pro time olhar como é que a gente faz. E, aliás, aproveitando, não era tema aqui, mas uma coisa que que eu tô começando a investigar também, a gente tá falando de aumentar esse volume para três vezes.

  
  

### **00:45:46**

  

**Eduardo Maçan:** A a negociação lá com a Clix ainda tá também tá rolando. Eu tava checando aqui, o Rômulo disse que ele não viia problema. Hora diz que já se tentou no passado, mas não foi paraa frente. Tô tentando puxar esse fio de novelo pra gente ter mais de um assinador também, porque eu acho que em vez da gente tentar pegar e fazer três vezes com a Click Sign, eu preferi, sei lá, fazer duas vezes com ele e uma vez com um novo entrante pra gente poder ter. Então eu acho que tem uma série de coisas que a gente tem ali que eu acho que merecem uma revisão geral. Sim, concordo com você.

**Fabricia Doria:** M.

**Ana Lucia:** Super de acordo, mas a gente já vinha puxando isso aí há um tempo, tá? Se você conseguisse seria ótimo. Eu também sou a favor da gente ter dois fornecedores para assinatura. Só não sei hoje quais são as consequências disso. Que que eu vou fazer? Se vocês estiverem de acordo, eu vou meio que transcrever esse processinho por hora, só pra gente começar já tipo a partir de amanhã rodar alguma coisa, toda vez que alguma CCB for alterada como um paliativo, até a gente estruturar isso tudo.

  
  

### **00:46:55**

  

**Ana Lucia:** Aí eu vou mandar para vocês no nosso canal. Se vocês discordarem, tiverem uma outra opinião, aí eu peço que vocês mandem lá pra gente ter um textinho padrão pra gente mandar pros times. Falar: "Galera, qualquer alteração de documento que o cliente vai assinar, voule CCB, seguro prestamista, documentos que o cliente assina, né? Tem vários documentos, não é só ACB, dependendo do fluxo. Por hora, a gente vai seguir esse fluxo. A gente tá imaginando como é que a gente passa por uma automação, uma evolução disso, mas dado risco de alteração em instrumentos, a gente por hora vai atacar dessa forma. Tudo bem?

**Fabricia Doria:** Tudo bem?

**Ana Lucia:** A gente não assim que vai ajustando o texto. Так.

**Fabricia Doria:** Eh, bom, vou vou utilizar os 4 minutos que restam. Acho que a gente vai ter que começar a colocar um time box ali, senão a gente sempre tem bastante assunto, não adianta. Eh, hã exposição de apps vibe coded. Vou puxar 30 minutos separado porque não vai dar pra gente falar em 4 minutinhos,

**Aurelio Saraiva:** M.

**Fabricia Doria:** tá? Então eu vou puxar, vou ver a agenda de vocês.

  
  

### **00:48:03**

  

**Fabricia Doria:** Eh,

**Eduardo Maçan:** Mas libera,

**Fabricia Doria:** oi.

**Thiago Goncalves:** Угу.

**Eduardo Maçan:** libera noite,

**Fabricia Doria:** Eh, como não, não é assim, eh, com relação à atualização da migração do do CMS, tá? Então os times ali, o time de foundation, Fossec fizeram toda uma revisão ali com o Léo Cruz e oit que tá conduzindo, tá? Eh, fizeram alguns testes, validações e o atualizaram o plano, o plano de Hback e a migração tá programada para amanhã às 20 horas, tá com acompanhamento ali dos times envolvidos, então tá tudo organizado, tá? Eh, o Jefferson compartilhou ali em um canal, eu vou também reforçar em outros. Então, só para avisar vocês aqui do que que foi feito e que tá programado para amanhã, tá bom? Eh, e aí, Maçã, eu já falei com o Ti e com a Analu e aí Aurélio também super convidado. Vai ter um evento da Data Dog no durante o In Person, que é o Data Dog Summit, tá? Eh, o as duas pessoas do nosso time de observabilidade vão estar lá. E eu queria saber se você tem alguém do seu time que você gostaria de indicar para participar também, que eu acho que ia ser muito legal e importante aí ter um representante de cada uma das áreas, tá bom?

  
  

### **00:49:27**

  

**Fabricia Doria:** Aí a Lume passou o nome ali de um representante do time dela, o Ti vai passar do dele, se você puder passar do seu pra gente encaminhar ali a inscrição. Aurélio, sinta-se convidado, tá? Eh, você também se quiser aí avisa, vai ser um dia só e vai ser, segundo o Thiago, eh, que é o meu MEPs, ele falou que é perto do Acreditas.

**Thiago Goncalves:** É no cara ficar duas ruas para trás, acho. É naquele grato lá.

**Fabricia Doria:** Ótimo.

**Aurelio Saraiva:** É de setembro.

**Fabricia Doria:** Oi.

**Aurelio Saraiva:** setembro.

**Fabricia Doria:** Eh, no dia 15 vai pegar bem ali no Winperson,

**Aurelio Saraiva:** Não, mas mas setembro ou

**Fabricia Doria:** de setembro, desculpa. Comunicação ruim.

**Aurelio Saraiva:** set.

**Fabricia Doria:** 15 de setembro durante o person em São Paulo. A duas quadras da

**Aurelio Saraiva:** Ah, tá.

**Eduardo Maçan:** Tá,

**Fabricia Doria:** Creditas.

**Aurelio Saraiva:** Eh, te respondo

**Eduardo Maçan:** eu vou eu vou ver quem tá mais envolvido com quem poderia se beneficiar mais de Cheg

**Aurelio Saraiva:** depois.

**Fabricia Doria:** É,

**Eduardo Maçan:** com Ronaldo e com o ou um representante,

  
  

### **00:50:20**

  

**Fabricia Doria:** é, acho que ia ser legal.

**Eduardo Maçan:** quantas a gente tem?

**Fabricia Doria:** Olha, eh, eu até acho que consigo um pouco mais, tá? Até pelo caminão de dinheiro que a gente paga para ele, sendo bem sincera, deveria ser quantos ingressos a gente quisesse,

**Eduardo Maçan:** Não,

**Fabricia Doria:** né?

**Eduardo Maçan:** só para ver se de repente tiver um do Toca e um do Ronaldo.

**Fabricia Doria:** Bom, se tiver, que nem eu falei para Lu, mandem os nomes, só não prometam nada ainda, manda o nome, a gente vê o que consegue e aí a gente encaminha.

**Eduardo Maçan:** Beleza.

**Fabricia Doria:** Mas acho que ia ser bem bem importante ter alguém lá, tá? Ufa, um minuto.

**Thiago Goncalves:** Deu bom.

**Fabricia Doria:** Dá para pegar um café aí no banheiro ainda?

**Aurelio Saraiva:** Ja.

**Fabricia Doria:** Yeah.

**Ana Lucia:** T M.

**Fabricia Doria:** Tá bom, gente. Mais algum

**Thiago Goncalves:** Não,

**Fabricia Doria:** tema?

**Thiago Goncalves:** só embora tenha dado problema nos negócios da CCB, só dar parabéns aí para quem tava envolvido. Acho que era na Lu. Não sei se Aurelio também nesse tema da CCB.

  
  

### **00:51:13**

  

**Thiago Goncalves:** p\*\*\*, esse negócio da CCB mãe, eu confesso que quando a gente começou a discussão, não sei se Maçan também tá envolvido, eu falei: "p\*\*\*, esse negócio aqui vai vai ser treta, vai ser um bom tempo pra gente fazer". Foi bem mais rápido que eu imaginei. Acho que é uma entrega que muda bastante a forma que a gente opera daqui paraa frente. para mim estratégico.

**Fabricia Doria:** Boa.

**Ana Lucia:** muito estratégico, muito louco. Entrou no meio do cartão de crédito que, coitado, não tinha nada a ver com isso, não tava estimado para para esse aumento de scor, mas o time trabalhou muito bem nessa frente e ainda vamos ter problema, gente. É um tema crítico, eu não tô assim tão otimista, que a gente vai só ligar e ser feliz. Eh, porque a gente teve que fazer muita alteração estrutural,

**Fabricia Doria:** Não vai.

**Ana Lucia:** tanto na parte de banking, na parte de formalização ali, de formalização, parte de banking, na parte de L para poder lidar com isso. Eh, e ainda vai ter sinas do próximo capítulo, mas é um primeiro passo para acreditas é muito bom. a gente consegue começar a pendurar outros empréstimos do cliente em cima de um instrumento único, guarda-chuva, reduz custo, reduz problema.

  
  

### **00:52:25**

  

**Ana Lucia:** O Islabel tá esperando que agora os topup dele vão bombar,

**Aurelio Saraiva:** Eu

**Ana Lucia:** que agora ele vai dar topup de R$ 200 porque a operação se paga e vamos embora.

**Aurelio Saraiva:** queria saber se a gente revisou os contratos da CCB mãe para ver se as cláusulas elas estão batendo com tudo que a gente espera

**Ana Lucia:** Sim.

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** antes que que a gente descubra que a CCB mãe não existe.

**Ana Lucia:** Não, olha, cartão de crédito. A gente tava com tanto medo de dessas alterações que eu acho que foi onde a gente rodou bem esse negócio. A todas as alterações de CCB,

**Aurelio Saraiva:** M.

**Ana Lucia:** a gente fez review com o time, passou no pente fino e tem um canal com time de formalização, LOL e uma galera acompanhando tudo que os clientes, os primeiros clientes estão assinando. Então lá tá OK. Não quer dizer que daqui a pouco não escorregue, né? Por isso que a gente tem que formalizar um processinho, falar: "Galera, tem que ser assim agora até que se resolva, tá? Valeu,

**Fabricia Doria:** Valeu. Todo mundo preparado para offsite,

**Thiago Goncalves:** Boa.

**Ana Lucia:** beijo."

**Fabricia Doria:** né?

  
  

### **00:53:28**

  

**Fabricia Doria:** daqui a duas

**Eduardo Maçan:** Ja.

**Fabricia Doria:** semanas

**Thiago Goncalves:** Eu não tô nem preparado para Monfle que é daqui dois dias quem

**Ana Lucia:** Mas eu preferia domingo.

**Aurelio Saraiva:** Ó, ó,

**Thiago Goncalves:** tirar.

**Aurelio Saraiva:** alguém fal falando nisso,

**Ana Lucia:** Eu eu fiquei pensando que eu preferia domingo porque vai tá um trânsito na segunda para chegar lá.

**Fabricia Doria:** do

**Renato Zannon:** É

**Aurelio Saraiva:** eu também. Ó,

**Renato Zannon:** verdade.

**Aurelio Saraiva:** alguém vai sair de São Paulo aí para me dar carona?

**Fabricia Doria:** É.

**Aurelio Saraiva:** Eu vou estar na Vila Mariana ali por ali.

**Renato Zannon:** Eu tô saindo de São Paulo. Eh, saio do lado da Vila Baiana, que é Iran.

**Fabricia Doria:** Hum.

**Aurelio Saraiva:** Posso que você vai de carro? Você ou você vai cor?

**Thiago Goncalves:** Ah,

**Fabricia Doria:** Eu também tava pensando

**Thiago Goncalves:** eu acho que é risco.

**Aurelio Saraiva:** Ai,

**Thiago Goncalves:** C. Operacional para acreditas os dois no mesmo

**Ana Lucia:** Eu também acho que não pode ser doer Да.

**Fabricia Doria:** nisso.

**Aurelio Saraiva:** Mas o que que Mas pera aí,

  
  

### **00:54:01**

  

**Fabricia Doria:** Não dá para ir os dois no mercado.

**Aurelio Saraiva:** mas o que que é pior?

**Thiago Goncalves:** carro.

**Aurelio Saraiva:** Olha só, o que que é pior?

**Fabricia Doria:** É questão de

**Aurelio Saraiva:** Pegar o avião, o Sérgio, o Forcano,

**Fabricia Doria:** segurança.

**Aurelio Saraiva:** a Maria, a Chirle e eu no mesmo no mesmo voo. Que que é pior?

**Thiago Goncalves:** Se o Zannon tivesse lá ia ser catástrofe.

**Fabricia Doria:** É,

**Aurelio Saraiva:** Catacho.

**Fabricia Doria:** é,

**Thiago Goncalves:** Deveria ser proibido pelo seguro da

**Aurelio Saraiva:** Falei:

**Fabricia Doria:** é. Eu,

**Aurelio Saraiva:** "Então,

**Thiago Goncalves:** Creditas.

**Fabricia Doria:** eu ia fazer uma piadinha que piora é vocês dois juntos. Essa é a piada.

**Ana Lucia:** Valeu, gente.

**Aurelio Saraiva:** eu me gasguei\!

**Thiago Goncalves:** p\*\*\*\*,

**Eduardo Maçan:** PR

**Renato Zannon:** Eh,

**Ana Lucia:** Aí aqui.

**Thiago Goncalves:** mas aí vocês combin é brincadeira,

**Ana Lucia:** Beijo. Tchau. Tá.

**Aurelio Saraiva:** Valeu,

**Thiago Goncalves:** tá?

**Aurelio Saraiva:** gente. Tchau.

**Thiago Goncalves:** Pode ir de caramba,

**Aurelio Saraiva:** Tchau.

**Thiago Goncalves:** pelo amor de

**Aurelio Saraiva:** É,

**Thiago Goncalves:** Deus.

**Renato Zannon:** dirijo bem, dirijo bem,

**Aurelio Saraiva:** é. O pode me levar se quiser.

**Renato Zannon:** pô.

**Fabricia Doria:** Não. E o Zanão dirige com segurança porque no offsite passado eu fui de carona com ele,

**Aurelio Saraiva:** Então,

**Fabricia Doria:** tá? Então eu fui super tranquila.

**Renato Zannon:** É,

**Aurelio Saraiva:** então tá, combinamos depois.

**Renato Zannon:** valeu,

**Fabricia Doria:** Tchau,

**Aurelio Saraiva:** F.

**Fabricia Doria:** gente.

**Renato Zannon:** fechou. Valeu,

  
  

### **A transcrição foi encerrada após 00:54:59**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr