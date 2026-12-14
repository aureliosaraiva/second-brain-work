# **ð Observações**  

 out. 20, 2026

## **Tracking cliente**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Tracking cliente](https://calendar.google.com/calendar/event?eid=M25uODlqNmE0MnRxMG5kZmo4b3NjazVlbDEgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?usp=drive_web&tab=t.gl0cfjh3d4tp) 

  
  

### **Resumo**

Migração de contratos e arquitetura de dados e alinhamentos jurídicos  
  
**Migração de contratos críticos**  
Realizada a migração de 420 contratos com prazos definidos até 28 de fevereiro. Execução noturna e em finais de semana será mantida para evitar quedas no sistema.  
  
**Arquitetura e dados**  
Kafka foi definido como a tecnologia central para transporte de registros. Estruturas de memória e Agent Core foram alinhadas para otimizar os fluxos.  
  
**Alinhamento jurídico**  
Formalização de contratos de prestação de serviços entre SCD e fintech. A infraestrutura crítica com o Banco Central será mantida separadamente.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Implementação de fluxo oficial de validação de identidade** A necessidade de estabelecer um fluxo sistêmico e oficial de validação de identidade nos canais foi debatida como pré-requisito crítico pendente de alinhamento com o time responsável.
  - **Esvaziamento de processos na SCD e formalização contratual** A proposta de esvaziar a infraestrutura da SCD na AWS, mantendo apenas processos regulatórios essenciais e formalizando contratos de prestação de serviços com a Fintec, foi debatida e depende de validações jurídicas adicionais.
  - **Validação jurídica sobre mascaramento de dados** A decisão sobre a obrigatoriedade de mascaramento ou anonimização dos dados enviados para a Fintec ficou pendente de validação com o departamento jurídico.

  

## **Alinhada**

  - **Adoção do Kafka como centralizador de eventos** A equipe alinhou a utilização do Kafka como a tecnologia central para a timeline de eventos e o plano de reduzir gradualmente a dependência da Segment.
  - **Evolução de elementos visuais dinâmicos no chat** Os participantes alinharam o foco em evoluir a experiência de atendimento via chat (WhatsApp e web) utilizando elementos visuais dinâmicos em vez de apenas texto.
  - **Atualização da arquitetura de memória com Agent Core** A equipe alinhou atualizar o documento de arquitetura incorporando o desenho do Aurélio com Kafka, Dynamo e Agent Core para abstrair a camada de memória.
  - **Estruturação do contrato entre FTEC e SCD** Ficou alinhado que será estabelecido um contrato de prestação de serviços entre FTEC e SCD, com a Fintec responsável pela cobrança e pelo compartilhamento de dados.
  - **Manutenção de ambiente apartado para SCD** A equipe definiu a arquitetura de infraestrutura de dados para manter um ambiente apartado para a SCD, incluindo lake de dados físico e lógico.

  
  

### **Próximas etapas**

  - \[O grupo\] Agendar Reunião: Definir horário para um alinhamento conjunto entre Thiago, Aurélio e Ana Lúcia.
  - \[Ana Lucia\] Atualizar Material: Ajustar o documento da iniciativa de agentes com base nos feedbacks discutidos durante a reunião.
  - \[Thiago Goncalves, Aurelio Saraiva, Ana Lucia\] Discutir Governança Kafka: Avaliar com o time de Foundation a possibilidade de centralizar a governança e o gerenciamento do Kafka.
  - \[Ana Lucia\] Definir Validação Identidade: Alinhar com Massuk o desenvolvimento de um fluxo oficial e sistêmico para validação de identidade.
  - \[Thiago Goncalves\] Agendar Reunião Zanon: Finalizar o agendamento da reunião com Zanon e Mateus para discutir autenticação e memória transversal.
  - \[Thiago Goncalves\] Atualizar Documento: Atualizar o documento de arquitetura incluindo o design do Aurélio e os tipos de memória do Agent Core.
  - \[Thiago Goncalves\] Enviar Documento: Enviar o documento atualizado para a equipe validar durante o horário de almoço.
  - \[Thiago Goncalves\] Agendar Reunião: Agendar uma reunião com a equipe e com a Gabi para discutir o feedback da análise da Camila sobre a SCD.
  - \[Aurelio Saraiva\] Compartilhar Mapeamento: Compartilhar o material do mapeamento de esvaziamento da SCD com o Thiago.

  
  

### **Detalhes**

**Migração de Contratos do Admin e Prazos**: Ana Lucia relata que o time realizou a migração de 420 contratos na noite anterior, restando 110.000 contratos a serem migrados antes do prazo limite de 28 de fevereiro para a transição do Tempus 2 para Peila na Canastra. Devido ao volume, Ana Lucia aponta a necessidade de executar o processo durante noites e finais de semana para evitar a queda do sistema de recuperação ([00:01:32](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.ld65a8gyt0xe)).

-----

**Impacto da Migração no Desligamento do Sistema Dexter**: Aurelio Saraiva questiona se a migração permitirá desligar o sistema Dexter, ao que Ana Lucia esclarece que o Dexter não poderá ser totalmente desativado pois ainda processa antecipações e cartões de benefícios. No entanto, Ana Lucia confirma que todos os contratos consignados serão desvinculados dos sistemas atuais, permitindo o desligamento de uma boa parte do sistema e impedindo operações paralelas ao serviço ([00:02:40](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.z9osb691okep)).

-----

**Discussão sobre Torres de Inteligência e Arquitetura de Memória para Inteligência Artificial**: Ana Lucia aponta a dificuldade de encontrar cases de mercado detalhados sobre arquiteturas de inteligência artificial, comparando a situação à fórmula da Coca-Cola. Thiago Goncalves questiona a real utilidade da torre de inteligência artificial em comparação ao desenvolvimento de uma memória contextual e episódica integrada ([00:03:42](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.mx4nvewdbo2e)). Aurelio Saraiva complementa que muitas soluções de mercado utilizam tecnologias baseadas em modismos sem eficácia comprovada a longo prazo, defendendo que a infraestrutura interna atual atende perfeitamente às necessidades de escala ([00:06:33](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.dqczrrgrvkpm)).

-----

**Domínios Transacionais e Integração com a Braze**: Ana Lucia aborda o domínio de preferências, que Aurelio Saraiva esclarece estar sob responsabilidade do time de aquisição para escopo de comunicação, abrangendo consentimentos de canais, exceto preferência de horários. Thiago Goncalves relata divergências com Goromar sobre o uso da plataforma Braze, argumentando que enviar mensagens via Braze limitaria a arquitetura a ações de marketing do tipo clique para o site e criaria uma visão cega da inteligência de canais por remover o contexto da plataforma proprietária ([00:07:36](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.bqps8mep3bza)).

-----

**Conceito de Interações e Visão Histórica do Cliente**: Thiago Goncalves propõe o conceito de interações como uma combinação de canais, mensagens e dados da plataforma de dados de clientes para compreender a relação da clientela com a Creditas. Aurelio Saraiva alerta que o registro de interações não deve constituir um serviço de armazenamento dedicado para evitar a duplicação excessiva de dados na ordem de terabytes, recebendo concordância de Thiago Goncalves, que define o recurso como uma agregação de informações de múltiplas fontes para contar a história do cliente ([00:10:00](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.w5bnqkk9a4hc)).

-----

**Arquitetura de Memória e Camadas de Dados**: Ana Lucia apresenta uma proposta inicial de arquitetura de memória utilizando banco em memória do tipo Redis, evolução para memória contextual baseada em \*snapshots\*, \*timeline\* em DynamoDB e avaliação da ferramenta Databricks ([00:11:18](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.ld2swbnya1j)) ([00:14:25](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.o6giu3jvj94)). Aurelio Saraiva e Thiago Goncalves ajustam o modelo de desenho, reposicionando o Segment como fonte comportamental e inserindo o Agent Core como camada intermediária de ingestão ([00:12:25](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.301007ok2uwk)). Ana Lucia ressalta a necessidade de definir estritamente o escopo dos dados armazenados no \*snapshot\* para evitar sobrecarga, avaliando ferramentas da Twilio, AWS Agent Core ou desenvolvimentos internos ([00:14:25](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.o6giu3jvj94)).

-----

**Reflexão sobre Perda de Pensamento Crítico nas Equipes**: Ana Lucia relata um episódio em que equipes técnicas tiveram dificuldades para executar uma consulta devido a um filtro não indexado e demonstraram falta de iniciativa analítica ao sugerir uma exportação manual para planilha, evidenciando uma perda de pensamento crítico operacional. Thiago Goncalves corrobora a percepção ao mencionar episódios recentes de falta de raciocínio crítico em resoluções de problemas ([00:16:41](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.31jjzmz7wg0a)).

-----

**Kafka como Protagonista e Redução da Dependência do Segment**: Aurelio Saraiva propõe remover a plataforma Segment do papel de agregador central de eventos e estabelecer o Kafka como a tecnologia central para o transporte de registros e construção da linha do tempo do cliente ([00:18:02](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.tm3842mnwdz)). Thiago Goncalves concorda e alinha a proposta ao plano de longo prazo de padronizar a emissão de eventos via Kafka, utilizando o Segment apenas subsequentemente como agregador para mitigar a dependência da ferramenta ([00:19:09](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.n0r5jltk804w)). Aurelio Saraiva reforça a robustez e alta escalabilidade do Kafka, comparando seu uso ao ecossistema da Netflix ([00:20:27](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.ibsgqpbhyjzr)).

-----

**Escolha de Fornecedores e Riscos de Dependência**: Aurelio Saraiva descarta o uso do Databricks para o armazenamento de memórias e processos centrais de inteligência artificial para evitar dependência de fornecedor, preferindo construir soluções de armazenamento interno ou vincular-se à infraestrutura da AWS ([00:21:22](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.dgyfo2e8wvs5)). Thiago Goncalves aponta que a adoção do Agent Core simplifica as conexões com o DynamoDB ([00:22:19](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.761m3ufilrmw)).

-----

**Maturidade e Monitoramento do Kafka nas Equipes**: Ana Lucia manifesta preocupação com a maturidade das equipes no uso do Kafka, relatando ocorrências de filas paradas sem monitoramento adequado ([00:22:19](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.761m3ufilrmw)). Aurelio Saraiva argumenta que falhas sistêmicas no Kafka são quase inexistentes, sendo os problemas causados por falta de monitoramento nas aplicações ou consumo incorreto de tópicos ([00:23:43](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.a3u6rx8p7ij2)). Thiago Goncalves concorda com a necessidade de capacitação e sugere transferir a custódia do Kafka para o time de fundação, além de avaliar a segregação entre ambientes transacionais e analíticos ([00:24:43](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.p4qrauhinkhj)).

-----

**Tipos de Memória e Agent Core versus Memória da Twilio**: Thiago Goncalves apresenta um estudo comparativo de ferramentas de memória, indicando que o Agent Core oferece estratégias configuráveis de longo prazo para dados estruturados e textuais ([00:25:53](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.jelpsx8xwczv)). No entanto, aponta que o Agent Core possui proposta genérica, enquanto a memória da Twilio foca nativamente em conversas de texto em tempo real ([00:27:30](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.khw9arnknguy)). Thiago Goncalves propõe aprimorar a funcionalidade de resumo de atendimentos da plataforma de comunicação para extrair e salvar dados via Agent Core ao término de cada atendimento como versão inicial ([00:28:51](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.p9oabcehms8r)).

-----

**Estratégia de Canais, Uso do Aplicativo versus WhatsApp**: Ana Lucia compara a estratégia de canais da Creditas focada no WhatsApp com a abordagem de bancos tradicionais que centralizam o atendimento em aplicativos nativos ([00:31:29](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.dd4x2rwnw33v)). Thiago Goncalves relata testes realizados no aplicativo próprio que demonstraram baixa adoção e alta taxa de desistência dos clientes no atendimento por chat em comparação à experiência tradicional, exceto na cobrança de atendimento ao cliente ([00:32:41](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.igtrg186jkzv)). Aurelio Saraiva argumenta que forçar clientes a acessarem o aplicativo para rotinas simples é inviável, tornando a manutenção do WhatsApp indispensável para as etapas de originação e pós-originação ([00:36:50](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.4qgri84z2161)).

-----

**Elementos Visuais Dinâmicos nas Interações por Chat**: Aurelio Saraiva sugere evoluir as interfaces de chat no WhatsApp e aplicativo móvel por meio da inclusão de elementos visuais nativos e interativos, como calendários e campos de preenchimento, para tornar a experiência mais dinâmica e evitar a digitação excessiva de texto ([00:37:54](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.q2034311qufc)). Thiago Goncalves concorda e destaca que essa abordagem evita redirecionar os clientes para sites externos da Creditas para a confirmação de dados ([00:38:49](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.seyjk5xrt1di)).

-----

**Validação de Identidade e Segurança no Atendimento**: Ana Lucia alerta para a ausência de um fluxo formal e sistêmico de validação de identidade nos canais de atendimento como WhatsApp e voz, dependendo atualmente de identificação frágil por número de telefone ([00:39:49](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.gzocl6q8onkx)). Aurelio Saraiva e Thiago Goncalves corroboram que a identificação atual apresenta graves lacunas de segurança, destacando que a implementação de autenticação robusta é um pré-requisito fundamental para o funcionamento do Agent Core e futuras parcerias com fornecedores de inteligência artificial ([00:41:50](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.jafhbvjw277c)).

-----

**Atualização e Formatação do Documento do Agent Core**: Thiago Goncalves e Ana Lucia discutem a consolidação do documento técnico de arquitetura, decidindo incorporar o desenho proposto por Aurelio Saraiva e definir explicitamente o uso do Agent Core e do DynamoDB nas camadas de memória ([00:44:02](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.rj6db5kg5bte)). Ana Lucia solicita que Thiago Goncalves elabore a nova versão por possuir maior profundidade no assunto, e Thiago Goncalves assume a tarefa de atualizar e enviar o material durante o horário de almoço para validação dos participantes ([00:45:06](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.ksno76bo1cls)).

-----

**Alinhamento Jurídico e Operacional entre Sociedade de Crédito Direto e Fintech**: Thiago Goncalves relata o andamento das discussões com o departamento jurídico e de segurança da informação para definir os limites operacionais e regulatórios entre a Sociedade de Crédito Direto e a fintech. É destacado que o jurídico enviou um questionário abrangente para mapear sistemas e fluxos de dados transacionais, sendo necessário esclarecer quais processos de emissão de Cédula de Crédito Bancário devem permanecer estritamente na Sociedade de Crédito Direto e quais podem ser absorvidos pela fintech ([00:47:26](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.tdz0t8ylt1j0)). Aurelio Saraiva aponta que problemas analíticos decorrem da presença de aplicações misturadas indevidamente no ambiente da Sociedade de Crédito Direto ([00:50:25](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.rdvvq4z88o71)).

-----

**Infraestrutura Crítica da Sociedade de Crédito Direto e Conexão via Rede Privada com o Banco Central**: Aurelio Saraiva e Ana Lucia esclarecem que a conta e a infraestrutura da Sociedade de Crédito Direto não podem ser totalmente absorvidas pela fintech devido à obrigatoriedade de manter uma rede de conexão direta e segura com o Banco Central por meio de rede privativa, utilizada por um grupo restrito da controladoria para operações regulatórias e movimentação de contas ([00:51:38](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.19izxy94u6vx)). Aurelio Saraiva conclui que a diretriz é esvaziar serviços desnecessários do ambiente em nuvem da Sociedade de Crédito Direto, mantendo apenas os processos estritamente críticos ([00:53:42](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.o6tjmtdxlh4f)).

-----

**Contratos, Processos de Originação e Gestão de Cobrança entre Sociedade de Crédito Direto e Fintech**: Ana Lucia detalha que o processo de originação de crédito se encerra apenas com a emissão, alienação e desembolso do contrato, seguido pela cessão aos fundos de investimento ([00:54:33](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.png8ywu0k4ip)) ([00:58:09](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.idjldxjn1q4d)). Thiago Goncalves aponta que a profissional Camila identificou a ausência de um contrato vigente entre a Sociedade de Crédito Direto e a fintech, estruturando um novo acordo de prestação de serviços tecnológicos para formalizar a relação e manter na Sociedade de Crédito Direto apenas os processos mínimos exigidos regulatoriamente ([00:55:43](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.rqu93vq5foh9)). Aurelio Saraiva e Ana Lucia discutem o acesso aos dados necessários para a gestão de cobranças pelos fundos, concluindo que os dados fundamentais já estão integrados e serão respaldados por contratos específicos de prestação de serviços ([00:56:56](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.ci7v2y4vs3ik)).

-----

**Estrutura de Contrato e Compartilhamento de Dados entre FTEC, SCD e FINTEC**: Thiago Goncalves abordou a formalização de um contrato de prestação de serviço entre a FTEC e a SCD, estabelecendo que a FINTEC será a entidade responsável por realizar a cobrança da SCD. Essa formatação jurídica permitirá o compartilhamento de dados e informações entre as partes envolvidas ([00:59:03](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.3wteh36p29wi)). Adicionalmente, apontou-se a necessidade de validar junto ao departamento jurídico se o envio de dados para a FINTEC poderá ocorrer sem mascaramento ou anonimização devido à vigência do contrato de serviço ([01:00:09](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.694frkm0fs3w)).

-----

**Cronograma de Análise de Dados e Alinhamento de Reunião**: Ana Lucia inquiriu sobre o direcionamento e a agenda para o andamento do assunto. Thiago Goncalves relatou que combinou com Camila a realização de uma análise baseada nas informações já compartilhadas, com prazo de finalização e retorno até quarta-feira para preencher lacunas de dados. Em seguida, Thiago Goncalves planejou convocar uma reunião interna com a participação de Gabi, destacando que Gabi possui domínio do contexto relacionado à SCD ([00:59:03](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.3wteh36p29wi)).

-----

**Mapeamento de Esvaziamento e Arquitetura de Dados da SCD**: Aurelio Saraiva informou que já vinha executando o mapeamento referente ao esvaziamento da SCD antes mesmo da conclusão do contrato e comprometeu-se a compartilhar o material para detalhar o que pode ser simplificado e esvaziado na estrutura ([00:59:03](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.3wteh36p29wi)). No aspecto de arquitetura e infraestrutura de dados, Thiago Goncalves concluiu que será obrigatório manter um ambiente da SCD completamente apartado, inclusive no plano físico, estruturado com um lago de dados na ECD e informações na ED. Ficou definido que a FINTEC AD gerenciará uma parcela reduzida de responsabilidade para o envio de informações à FINTEC, fornecendo os parâmetros necessários para as decisões de infraestrutura ([01:00:09](https://docs.google.com/document/d/1vp4ZPeG3s305BHfIYHbJdhlMv41tV--bxsQK4EDv2r4/edit?ouid=108913238464406425154#heading=h.694frkm0fs3w)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=dNkSSEOKokfs4Xu6amJJDxIUOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 20, 2026

## **Tracking cliente - Transcrição**

### **00:00:01**

  

**Thiago Goncalves:** E aí, Aurélio?

**Aurelio Saraiva:** E aí, Thiago?

**Thiago Goncalves:** Beleza? Animado.

**Aurelio Saraiva:** Animado. Ah, mais ou menos. Estressando ali só.

**Thiago Goncalves:** Nem me fal.

**Aurelio Saraiva:** Ó, t me estressando tanto que assim, vou começar a mandar frases motacionais lá no na na anotação do do comitê. Eu já coloquei uma frase hoje lá pra gente ler no comitê do do Ricardo, que é que é falta de planejamento, não é inovação.

**Thiago Goncalves:** Graça. Essa é maravilhosa.

**Aurelio Saraiva:** Falta de plasa não é inovação.

**Thiago Goncalves:** Ah, cara, não, pelo amor de Deus, velho. Eu tô eu, eu eu imagino de onde vem seu descompletamento. É inacreditável. Não é possível. Esses dias eu tive uma conversa com ele, né? E aí ele falou: "Não, sendo bem honesto, eu não sei qual que é o futuro de produto. Esse universo da I, eu não sei, eu não sei. Ele acho que produto não vai precisar existir.

**Aurelio Saraiva:** É, eu também acho.

**Thiago Goncalves:** Não precisa de produto.

**Aurelio Saraiva:** Eu eu tô de acordo com isso.

  
  

### **00:01:32**

  

**Aurelio Saraiva:** Você por mim, por mim eu já cortava agora já. tá atrapalhando, atrapalha mais do que ajuda.

**Thiago Goncalves:** Eu concordo. Duro. É, se não tiver produto e ele ficar

**Aurelio Saraiva:** É, aí é,

**Thiago Goncalves:** porque é

**Aurelio Saraiva:** ele vai virar secretário pessoal.

**Thiago Goncalves:** exatamente, exatamente, cara. Olha só, velho. Nossa, tira o foco de coisa importante que é um inacreditável. Já estamos chorando,

**Aurelio Saraiva:** É,

**Thiago Goncalves:** Malu. Já estamos chorando.

**Aurelio Saraiva:** é, tá chorando aí já.

**Ana Lucia:** Bom dia para quem ficou até 11:30 fazendo imigração do admin.

**Thiago Goncalves:** Oh, maravilha, hein?

**Aurelio Saraiva:** Mas migrou pelo menos.

**Ana Lucia:** A gente começou, né?

**Aurelio Saraiva:** Ah, salta.

**Ana Lucia:** A gente fez 420 contratos ontem à noite, só falta 110.000. E a gente tem que migrar todos os contratos antes de tombar o Tempus dois de para Peila na Canastra, que é dia 28. Então,

**Thiago Goncalves:** Всё.

**Ana Lucia:** além da gente fazer a noite, porque senão a gente derruba o recupera, provavelmente a gente vai ter que fazer no final de semana também.

  
  

### **00:02:40**

  

**Aurelio Saraiva:** Mas deixa, deixa eu pegar rapidinho antes da gente entrar no top. E essa migração aí vai permitir a gente desligar o Dexter ou é só uma migração para aleatória?

**Ana Lucia:** Não, não, não vai permitir a gente desligar o Dexter porque ainda tem antecipio e cartão de benefícios no Dexter, né?

**Aurelio Saraiva:** Mas ele vai ficar só isso.

**Ana Lucia:** Então vai ficar isso,

**Aurelio Saraiva:** Ah, graças a Deus.

**Ana Lucia:** essa migração,

**Aurelio Saraiva:** Para m

**Ana Lucia:** tudo que é consignado, a gente vai desligar dos sistemas

**Aurelio Saraiva:** isso já dá para desligar uma boa parte do sistema.

**Thiago Goncalves:** O o o papo OK.

**Ana Lucia:** e não vai ter mais nada acontecendo por fora de service.

**Thiago Goncalves:** o papo,

**Aurelio Saraiva:** Fantas,

**Thiago Goncalves:** o a pauta de scdtec pode ter um pouco de relação com isso que eu queria falar com vocês. Quero descobrir aí o que que tem scd cor e afin que tá lá, mas falamos isso se sobrar tempo, senão eu tentei achar uma agenda na nós três, é impossível tentei com uns anom também, mas a gente combina um horário.

  
  

### **00:03:42**

  

**Aurelio Saraiva:** cada vez que você adiciona uma pessoa, você aumenta Eh, a taxa de a a complexidade

**Thiago Goncalves:** A chance de achar um horário é zero. Exatamente. Exatamente. Ficar entre nós três qual coisa do primeiro. A gente tenta combinar no final dessa daqui.

**Ana Lucia:** Bom, vamos lá. Então, gente, eu mandei lá o material com eu fechei minha agenda ontem um tempinho aqui, comecei a dar uma brincada. Eu não achei, não achei mesmo cases divulgadas de mercado no detalhe assim. É a fórmula da Coca-Cola. Ninguém diz.

**Thiago Goncalves:** Mas eh sabe porque a gente não achou? Você não bé, tirando a torrei, que eu tenho dúvida do que aquela torrei é útil ou não, ou se ela só é legal de ficar olhando as coisas acontecendo em real time. Mas é porque é algumas coisas que a gente quer que sendo bem honesto, eu tenho dúvida real da funcionalidade, da utilidade. E toda essa discussão que a gente tá tendo, para mim, ela é parte do agents. E aí eu falo parte dois, a gente opa, uma feature de discussão lá que é tipo ir acompanhando o atendimento enquanto ele vai acontecendo, que é algo meio parecido com a a torre EAI, mas parte muito grande da discussão de memória para mim, que aí é a criação de memória contextual, memória memória episódica e afins, só que de uma maneira integrada, acredito-se como um todo.

  
  

### **00:05:22**

  

**Thiago Goncalves:** Na prática,

**Aurelio Saraiva:** Так.

**Thiago Goncalves:** boa parte do que eles estão pedindo a gente já faz dentro da factor, mas de uma maneira isolada em cada uma das factors, tanto a criação do primeiro contexto, quanto a criação do do contexto depois, quando o cliente retorna. O que não rola é fazer isso de uma maneira cross e padronizada do ponto de vista de ferramental ou como que que a gente faz. Eu acho que esse para mim é um desafio. E aí, quais são também os domínios? relevantes e importantes para passar esse esses contextos, sabe? Eh, e aí eu tava dando uma olhada no material na que você montou. Acho que tá interessante, tem alguns pontos interessantes, tá bem em linha também com uma discussão que eu até ontem aproveitei o anel com F para recuperar sobre a discussão de memória transversal e também sobre a discussão de agent core, que é algo que a gente quer testar e eu vi que apareceu no seu material agent cor, mas você quer entrar no detalhe aí do material, a gente vai passando por ele como você prefere.

  
  

### **00:06:33**

  

**Ana Lucia:** É rápido. Pera aí, deixa eu achar. M.

**Aurelio Saraiva:** É o até enquanto não vou tá puxando aí, né? Assim, eh, eu até encontrei algumas coisas no mercado, sabe? Mas assim, são de empresa e natives, basicamente. Mas assim, eh, o problema é que são empresas que eh elas estão usando muito de tecnologia que são de hype, né? Eh, que não se aí como como a Luta me trouxe ali, assim, não se provou no tempo ou se ela é eficiente, sabe? E isso aí é que tá atrapalhando, tá gerando ruído nas discussões, sabe? Então, assim, eu acho que o que o que a gente entende de tecnologia aqui eh atende perfeitamente o que a gente a gente precisa fazer,

**Thiago Goncalves:** Ja.

**Aurelio Saraiva:** sabe, para conseguir escalar. Pode ser que daqui a dois anos o negócio mude completamente, mas assim, hoje hoje a gente não tem muitas soluções alternativas no mercado que se provaram que realmente faz sentido. Nem aquele torre ali. Supone que esse torre fique pronto mês que vem.

  
  

### **00:07:36**

  

**Aurelio Saraiva:** Cara, qual é us case de milhões de registro que vai ter, cara? Não vai, não tem, né?

**Ana Lucia:** Sim, mas assim é aqui aqui, né? Material, eh, as plataformas, os domínios transaccionais. Aí eu vi que o preferências, Aurélio, você falou que vocês já estão criando, né?

**Aurelio Saraiva:** É o consentes ali, é que é o time de acquisition tá tocando, mas é escopo de communication, né? A única coisa que ele não tem é preferência de de horário, né?

**Ana Lucia:** Uhum.

**Aurelio Saraiva:** Eh, mas toda a parte de de canais de de comunicação, OPT inim, todo tá tudo lá.

**Ana Lucia:** Eu acho que dá para colocar que esse aqui então meio tá encaminhado, tá em já, né?

**Thiago Goncalves:** Tá, a gente tem até uma discussão com a Brazy também pra gente ver se a gente consegue trazer sem sair da Tuilho, sem mudar muito a arquitetura da nossa plataforma, se a gente consegue utilizar os modelos de inteligência que tem na Braz. Eh, porque a Braz tem vários modelos de inteligência de canal, horário, que são referência de mercado, só que eles estão querendo amarrar isso com envio via Brazy.

  
  

### **00:08:58**

  

**Thiago Goncalves:** M. É, só que se a gente envia mensagem via Brazing, por exemplo, WhatsApp e afins e sai do contexto da plataforma, eles usam o infoip por trás e a gente tem que mudar toda a nossa arquitetura, por exemplo, fica um negócio muito limitado. A única coisa que a gente conseguiria fazer lá enviando mensagem, por exemplo, seria click to site, olhando para marketing. É, se a gente quer fazer alguma coisa um pouco mais inteligente de conectar isso direto com a gente ou a gente começar a falar com eles ali, eh, a gente não consegue, sabe? Tem uma limitação. Essa tá sendo até minha briga com o Goromar. Goromar quer enviar tudo via Braze, só que ele não entende que ele vai ficar extremamente limitado com o que ele vai conseguir fazer e vai ter uma visão muito cega do que da inteligência de canal, sabe? A gente tá vendo isso assim, isso deve deve sair.

**Ana Lucia:** Tá bom.

**Thiago Goncalves:** Eu gostei daquela parte de interactions, tá?

**Ana Lucia:** Uhum.

**Thiago Goncalves:** Isso é um um termo que que você trouxe.

  
  

### **00:10:00**

  

**Thiago Goncalves:** Eu acho que a gente nunca pensou de uma maneira quais são as informações relevantes para eu entender a interação do cliente com Acreditas, que para mim é um mix tanto da parte de de canais, mensagens e afins, mas também de CDP, eh de outros sinais que podem ser relevantes. Gostei disso daí.

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** também. Gostei dessa

**Aurelio Saraiva:** Isso. Eu eu coloquei só um comentário sobre esse interaction, tá? que eh é que eu acho que ele não é um um serviço, né? Porque assim, noal eu é uma composição de múltiplos lugares, né? Porque se eu for criar um serviço para armazenar isso, né? Eu tô duplicando todo o contexto, né? Essa base de dados para chegar a teras de bytes com facilidade, né?

**Thiago Goncalves:** Eu eu eu eu também para mim interactions é uma agregação de informação que vai vir de vários lugares.

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** E aí eu só simplifico isso para construir uma visão que conta a história daquele cliente.

**Ana Lucia:** Tá bom. Bom, as cinco perguntas aqui do agente, sim, Aurélio, depois que a ordem tá.

  
  

### **00:11:18**

  

**Ana Lucia:** Acho que o seu, o seu, a sua I pegou que a ordem tá errada aqui. Tá 1 2 5 tr. Eh, mas aí ele ele, enfim, eu comecei a tentar extrair. Aí eu comecei, né, do Ruts, eu pensei assim: "Ah, e se metesse tipo um banco em memória, tipo um redis da vida?" Aí aí eu comecei a estruturar o material a partir disso, pensando de alguma coisa rápido de ser acessada. Aí foi onde fui chegando nessa criação de memória contextual com esse conceito de snapshot. Eh, e aí aqui diz, né, que o cliente, o seu histórico, a gente pega de um snapshot. Então, que a gente também tem que terminar o que fica nesse snapshot, não adianta o snapshot carregar tudo também. Eh, o que que tá acontecendo agora, que é o a memória contextual e eventos recentes. Quando a gente fala de oferta, a gente tá falando de resumo de conversas. O que eu posso oferecer é uma decisão, vende um motor, né? E aí é na hora. E quais são os limites e regras também?

  
  

### **00:12:25**

  

**Ana Lucia:** vende o motor e a gente toma a decisão na hora.

**Thiago Goncalves:** щ

**Ana Lucia:** E aí o frescor de cada coisa, né? Eh, aqui aí, tanã. Então aqui, né, o a segment continua como CDP de captura e roteamento, mas não é só isso. Aí a gente cria algumas camadas aqui. Eh, então a gente tem os domínios, que são as fontes, a gente tem os apps e os canais, e a gente tem a tuilha aqui com as capturas de mensagem e tudo mais.

**Thiago Goncalves:** Eu

**Ana Lucia:** E entra uma camada intermediária. Aí tem a CDP aqui. Eu não sei se ficaria CDP só aqui. Eu nessa camada intermediária, eu tenho a impressão de que do que a gente tá falando não,

**Thiago Goncalves:** acho que não é. Eu acho que não,

**Ana Lucia:** né?

**Thiago Goncalves:** tá? Mas eu mas eu mostro daqui a pouco uma uma visão aqui.

**Aurelio Saraiva:** Uhum. É,

**Ana Lucia:** Tá bom.

**Aurelio Saraiva:** eu também mantum.

**Thiago Goncalves:** Eu acho que a CDP poderia entrar como uma fonte igual tá ali.

  
  

### **00:13:29**

  

**Ana Lucia:** Uhum.

**Thiago Goncalves:** Eh, e talvez ela possa ser responsável por centralizar aquela visão de interactions, né? Eh, pensando aqui, tá bom? Mas aí.

**Aurelio Saraiva:** É,

**Ana Lucia:** Uhum.

**Aurelio Saraiva:** eu mandei também um desenho lá também de de de mais propostas aí em cima desse desenho, tá? Movendo inclusive o segment como fonte, na verdade, e não como ingestão, né?

**Thiago Goncalves:** Ah,

**Ana Lucia:** Ah,

**Aurelio Saraiva:** É.

**Ana Lucia:** tá bom. Vou passar rapidinho aqui.

**Thiago Goncalves:** e aí?

**Ana Lucia:** A gente abre seu desenho.

**Aurelio Saraiva:** Sì.

**Ana Lucia:** Então, Aurélio.

**Thiago Goncalves:** B. E aí tem esse ingestão para mim no meio é o agent corp. é um dos papéis que a gente corta,

**Ana Lucia:** Hum.

**Thiago Goncalves:** mas eu comento um pouco sobre ele.

**Ana Lucia:** Tá bom. Então, uma memória contextual, uma coisa que de fato armazena tudo, que é essa linha do tempo que fica no dynamo. Aí o tudo também é relativo. Acho que a gente, acho que a maior dificuldade que a gente vai ter é discutir quais são essas regras do que que vai sendo armazenado.

  
  

### **00:14:25**

  

**Ana Lucia:** E a gente tem um snapshot, como a gente tá migrando para data bricks e eu vi que eles têm uma solução ti, aí eu acho que tanto faz, tanto faz assim, temos que testar coisas e o V é opcional, né? Porque a questão de o quão rápido isso aqui tem que ser, pelo menos, né, no exercício que eu fiz aqui, com a ajuda do Clode, entendi que teria mais ganhos, talvez para voz, porque voz tem que responder mais rápido, mas talvez texto um damo da vida ou a solução do Okay. que agora esqueci o nome,

**Thiago Goncalves:** Угу.

**Ana Lucia:** deita, esqueci. Eh, já seria suficiente. E aí, uma outra coisa que eu tava vendo é que tanto a tuilho, que a gente já tem hoje tem uma solução de memória, de conversa e o agent cor que eu acho que é da WS, né, também tem essa solução. Ou a gente poderia ser mais rot para não depender de ninguém e fazer alguma coisa interna.

**Thiago Goncalves:** Угуm.

**Ana Lucia:** Eu acho loucura. Mas tem uma opção aqui, né?

  
  

### **00:15:31**

  

**Ana Lucia:** Eh, então, basicamente, o grande ponto é que no Snapshot a gente tem que definir exatamente o que fica nele, o tempo e tudo mais. E o atendimento em tempo real, né, que aí a gente vai para motor, vai pros agentes e tudo mais e vai carregando as coisas, tá? Não vou passar tudo porque acho que vocês leram o material, mas tem os detalhes aqui. E pro material e paraa agenda com Ricardo, ele pediu um to pager, então eu criei um material mais resumido, com menos detalhes, eh, paraa agenda com ele, mas depois se ele quiser o material mais completo, ele vê esse aqui. Mas eu acho que a ideia agora é pegar os inputs de vocês e depois a gente vai alterando esse material pro acharem que faz mais sentido. Tá aí, Aurélio, se você quiser trazer o seu desenho e as suas considerações, a gente

**Aurelio Saraiva:** No. O meu desenho é igual o seu, tá? Assim, eu fiz só uma alteração ali, né? É basicamente só substituindo. Deixa eu ver se eu consigo abrir aqui.

  
  

### **00:16:41**

  

**Aurelio Saraiva:** Eh,

**Ana Lucia:** Eu posso só desabafar com vocês?

**Aurelio Saraiva:** meu coisa tá rebelde.

**Ana Lucia:** Enquanto isso,

**Thiago Goncalves:** Pode.

**Ana Lucia:** tava falando que eu comecei do rediz, né, que sou uma senhora. Aí eu falei: "Não, vou pensar no rediz aqui como ponto de partida para estruturar alguma coisa". E aí ontem eu peguei, gente, a os times já não pensam mais, tá? Ontem à noite a galera não tava conseguindo executar uma uma query porque o filtro lá não tava indexada um um dos filtros da query, né? Só que o resultado completo da quer vinha. Aí eu falei assim: "Bom, gente, eu não vou acionar data agora se não precisar, né? Vocês não conseguem exportar o conteúdo completo para um CSV e filtrar na mão num cheit? Aí ficou todo mundo com cara de bolinha assim. A galera não tava mais pensando não.

**Thiago Goncalves:** Ai, ai. Nossa.

**Aurelio Saraiva:** Aj.

**Thiago Goncalves:** Mas eu tenho esse sentimento também, tá? Depois sobrar tempo, eu conto um caos aí que aconteceu recentemente, que a galera também não tava pensando muito bem.

  
  

### **00:18:02**

  

**Aurelio Saraiva:** Eh, galera, não, o pessoal não pensa mais agora iar não falar, tá, gente? Eh, mas assim, ó, rapidinho aqui, eu só fiz um pequeno ajuste aqui no teu desenho, tá? Porque eu acho que eh, claro, tem a parte de gestão aqui que acabou ficando fora aqui, tá? Mas eh eu queria só tirar o set como camada central, tá, de de agregador de eventos, tá? Eh, e trazer o Cafca como ponto central aí pra gente ter a timeline, tá? Assim, em ter em termo de tecnologia para prover eh o log de tudo que aconteceu do do cliente, tá? Eh, o Cafka hoje é a tecnologia de mercado para isso, tá? Eh, ele não é a tecnologia pra gente capturar evento de frontend, de de mobile, né? Isso aí eu eu ainda tenho segment, né, que é a questão comportamental. Mas quando a gente tá falando de construir uma timeline do cliente, tá, capturar isso, tá? A gente tá falando de usar o Cafca como meio de meio de transporte dos dos tópicos, né, organizado para isso, tá?

  
  

### **00:19:09**

  

**Aurelio Saraiva:** Então, eh eh eu acho que é mais pra gente trazer o Cafka como protagonista aqui no processo, tá? E começar a tirar o segment aí do processo, né, que eu acho que para funcionar melhor, tá?

**Thiago Goncalves:** É, eu concordo, tá? E aqui tá até alinhado com aquela discussão do agent shops, que a gente tava falando de ter todos os eventos padronizados na criação de um agente sem a gente emite os eventos

**Aurelio Saraiva:** Sor

**Thiago Goncalves:** capcas de uma maneira padronizada pra gente ter tudo que acontece tanto com aquele agente quanto com o processo de atendimento daquele agente, tá bem em linha. Aí depois o Zanon trouxe uma provocação, se tipo a gente deveria usar o capical open telemetry e a para esse tipo de cores e tudo mais. tem um ponto, mas tá tá em linha e também tá em linha com plano de longo prazo da gente também ficar menos dependente da segment e aí a gente padronizar, que aí eu e o Fabrício a gente já discutiu bastante sobre isso, o F também, o Alê, que é a gente padronizar a criação dos eventos via CAF também mesmo pro pros eventos que vão da Segment, a gente usa Segment depois como agregador, sabe?

  
  

### **00:20:27**

  

**Thiago Goncalves:** Então a gente tem um plano meio que de longo prazo ali,

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** que não é de curto prazo, de também ir eliminando essa dependência que a gente tem com a Sagment. Na prática, KFCA é referência de mercado e a plataforma que a gente usa também é muito boa. Então,

**Aurelio Saraiva:** Sim, sim. Cara, Cafica, cara, a gente tá falando que eh todo o ecossistema do Netflix, por exemplo, roda em cima do CAFCA. Cara,

**Thiago Goncalves:** sim.

**Aurelio Saraiva:** olha a quantidade de stream que esse negócio funciona. Eh, e praticamente em real time, tá? E segment eh é uma ferramenta que a gente usa hoje, mas é eh me parece que é uma ferramenta que tende a gente substituir. A gente já tem feito isso algumas vezes, ou seja, daqui a dois anos vai vai aparecer outra solução melhor e a gente substitui o segment. Então a chance da gente sair do segment, trocar para ferramenta alta em relação ao cfa, que é a probabilidade da gente sair do cf aí para solução é quase zero, sabe?

  
  

### **00:21:22**

  

**Aurelio Saraiva:** Eh,

**Ana Lucia:** M.

**Aurelio Saraiva:** e aí, né, eh, trazendo esse ponto também do de vendor aqui, né, a gente tem a data bricks, né, tipo data bricks. Eu também descartaria data bricks pra gente fazer qualquer tipo de coisa, porque me parece que a data bricks funciona, mas é eh eh eu não sei se eu apostaria a memória, a memória e todo o processo disso aí na datab, né? Eu tentaria construir alguma coisa dentro de casa de armazenamento próprio, né? E ou se a dataprix consegue exportar 100% de toda a memória, né? Eh, de uma forma que a gente não fique dependente deles, né? Porque o que acontece com a com a Tuilho, a Tuío tem uma gente cor ali de memory ali, né? Só que cara é é fechado dentro do ecossistema dele. Construir lá já era, né?

**Thiago Goncalves:** É,

**Aurelio Saraiva:** Então acho que a gente só tem que pensar nessa questão de de o vendin aqui, né? Eh, eu prefiro me amarrar a WS do que me amarrar uma empresas eh de fornecedores, né?

  
  

### **00:22:19**

  

**Thiago Goncalves:** ontem eu tava ontem eu tava falando, é tipo assim, Ó, na minha visão, se a gente usa essa linha de memória, a gente só precisaria do do agent core. Eh, porque o agent core faz tudo, simplifica toda a conexão com o dynamo, com tudo que tá por trás do dos panos. Deixa eu compartilhar aqui bem rápido.

**Ana Lucia:** Posso só fazer um um comentário sobre a questão do Cafca? Eu tenho um sentimento que a gente ainda precisa amadurecer muito com relação ao Cafca. Não acreditas? eh como usar melhores práticas, etc. Eu sinto os times um pouco perdidos e também toda a parte de monitorinho em cima do CAFCA. E eu não sei se é falta de noal dos meus times, tá? Que pode ser, mas eu acho muito comum. Ah, estamos com um grande problema. Que que aconteceu, cara? Tem uma fila lá no Cafica que parou tem 300 anos e ninguém reparou. o negócio tá estourando faz dias e ninguém tá vendo. Então acho que se o K fica vai sendo tão estratégico pra gente, a gente precisava colocar um pouco mais de de esforço ali, sabe?

  
  

### **00:23:43**

  

**Ana Lucia:** Ou em trabalhar melhor os times aí. M.

**Aurelio Saraiva:** Uhum. É, eu diria que a gente tem que trabalhar os times, tá na assim. É, olha, de todo o tempo que a gente usou o Kafk aqui, eh, a quantidade de vez que o Kafka saiu do A ou teve algum problema relacionado ao Kafk, é, Eu diria que foi quase zero, sabe?

**Thiago Goncalves:** Ja.

**Aurelio Saraiva:** É muito difícil cáfica dá problema no ecossistema. Quando é o problema assim, ah, a fila parou o eh deu algum erro aí. Eh, todas as vezes é é aplicação que não tem monitoramento ou não não tá fazendo uso do tópico, correto, não tá consumindo, ou seja, trava o processo que lê o tópico, o tópico e ele meio que enfilera tudo lá, sabe? Então, eh, eu acho que talvez a gente tenha que trabalhar os times, né, ou criar alguma camada em termos de mais padronizada para nossas aplicações, para consumir e lidar com casca no dia a dia, né? Mas a tecnologia não é o problema, tá? Eu acho que aqui a gente tá é os times mesmo por falta de de conhecimento.

  
  

### **00:24:43**

  

**Thiago Goncalves:** É, eu concordo com esse ponto de de vista e eu acho que tem um ponto também que o Kafica sempre ficou como custódia do time de DR, até porque a gente tinha algumas pessoas que entendia bastante ali, mas eu acho que a gente pode ter uma discussão no futuro se o Cafka também faria

**Ana Lucia:** deveria foundation,

**Thiago Goncalves:** sentido ser do time de foundation para cada vez mais tá

**Ana Lucia:** né?

**Thiago Goncalves:** mais padronizado com a inclusive na verdade o padrão de mercado é ter dois ambientes CAFCAS, né? Você tem um CAFCA produtivo transacional, geralmente você tem um CAFCA exclusivo para para dados. Eh, a gente não tem isso hoje, é um um ambiente só. eh, reaproveito o que a gente dá para reaproveitar de dados transacional pro analítico. E, isso já é, a gente já teve várias discussões dessa com a própria Confluente, tá, em relação a isso de tipo assim, como que a gente eleva o grau de maturidade, do uso de CAFCA dentro da Creditas. Eh, e a gente já parte do que a gente já falou foi essa questão de segregar os ambientes, de também trazer mais treinamento pra galera.

  
  

### **00:25:53**

  

**Thiago Goncalves:** Eu acho que é um negócio que dá pra gente pra gente pensar. Mas só voltando aqui bem, deixa eu compartilhar isso aqui com vocês. Isso aqui foi um estudo que eu tinha feito já faz um uns dias paraa memória transversal ali que ele apresentou para pra galera da factor pra gente tentar tirar um us case do papel. Na época a gente tava a gente tava comparando algumas ferramentas, né? Tipo assim, como que a gente tava tentando definir na época o que que era o conceito de memória transversal. Aí a gente tava comparando Milvus, Redis Volk aí que que Analou e a gente corre a feature platform que é a o fish que a gente usa hoje a F algumas definições, né? São sete tipos de de memória dentro do contexto de de AI geralmente afins, mas não vou passar muito aqui, M. Acho que que só um exemplo aqui. Aqui no agent core a gente tem alguns tipos de memória que a gente consegue configurar tudo mais facilmente ali. Então, tem o que eles falam de building strategy, tem a building strategy for vari, tem memórias que a gente customiza também e tudo isso cria memória de de longo prazo.

  
  

### **00:27:30**

  

**Thiago Goncalves:** Eu consigo no agent core criar memórias de dados estruturados, como as memórias de eventos e afins, que eu vou alimentando. Eh, e eu também consigo criar memórias de informação textual. O grande ponto que a gente tava discutindo, aí o F tava discutindo ontem, é que a gente não acha que o Agent Core ele tem uma proposta de ser um pouco mais genérico e o memory da Willi ele é mais focado pro para texto. Então, o Agent Core não parece ser tão bom para texto e pros desafios que a gente tem em conversação, que aí é um um caso que a gente vai precisar eh talvez de uma solução interna específica para isso, eh, ou usar o memory da Tilo, por exemplo, tá? Mas o que que a gente precisa, na realidade, que na minha visão não é muito complexo de se fazer, que a gente precisa na memória da conversa que tá acontecendo naquele momento, eh, fazer a extração de informações relevantes. Eh, isso a gente já tem uma uma feature na plataforma de communication que chama resumitase. Ele faz o resumo das conversas como um todo.

  
  

### **00:28:51**

  

**Thiago Goncalves:** Então, termina um atendimento, ela pega e faz o resumo geral daquela conversa que eu conversei com o Tom é se a gente consegue melhorar esse resum, ao invés de fazer o um resumo só, ele faz o resumo e já faz a extração daquela informação e a gente salva ela até usando o agent core, por exemplo, mesmo como base, sabe? Pra gente não ficar preso ao memory da Tilum. A dificuldade que a gente teria ali, que é um diferencial do do memory da Tuilio, é que a gente faria isso só depois que o atendimento finalizasse, eh, aquela conversa pelo menos com o agente já o nosso o memory da William, ele vai fazendo enquanto o atendimento vai acontecendo, sabe? Mas é aquilo que a gente falou, né? o quanto a gente quer forçar um requisito que isso vai acontecendo em tempo de de conversação e execução, de fato é relevante, ou quanto a gente também pode ir para uma V0 Espero sendo um resumo no final da conversa, na transferência da ligação, certo? Mas aqui só um pouco de snap de código para vocês verem como é que funciona.

  
  

### **00:30:09**

  

**Thiago Goncalves:** Então a gente faz toda a configuração lá por decide também o o TTL de cada uma das memórias e afins. Então tem tem o o agent cor parece uma solução bem robusta, tá? é a que a gente pesquisou, que a gente achou mais interessante até o momento. Eh, e aí já resolve uma parte de problema de acesso à aplicação e afins, que são desafios que a gente tem lá. Bom, era mais isso assim, só para tangibilizar para vocês. Então, dá para dá paraa gente usar aquela camada inteira de memória. Para mim pode ser abstraída pelo agent cor primeiro momento. Aí depois a gente pode fazer algo mais proprietário, viagens pra gente nesse

**Ana Lucia:** Eh, eu tenho uma dúvida.

**Thiago Goncalves:** nesse assunto de memória. Desculpa, pode falar.

**Ana Lucia:** Eu tenho uma dúvida só quando a gente fala de tu, porque eu não tenho profundidade mesmo no fornecedor. Eh, porque eu pesquisei muita coisa esses dias aí, né, para para tentar achar alguma coisa de mercado e tal. Eu comecei a ver algumas coisas que estão divulgadas no mercado de alguns bancos dentro, fora do Brasil e tudo.

  
  

### **00:31:29**

  

**Ana Lucia:** E aí, por exemplo, a IA do Itaú, eh, eu ainda não sou um cliente eh, contemplado com a nova IAD do Itaú. Eu pedi lá, tem que fazer uma solicitação, eu pedi para ver se eles me aprovam para usar a nova IA. Mas do texto oficial que eu achei divulgado, eh, você vai conversando com a IA dentro do próprio aplicativo, porque quando tem alguma coisa que é mais fácil ela te direcionar para você fazer de forma

**Aurelio Saraiva:** Вот.

**Ana Lucia:** tradicional no app, você já tá dentro do app, você vai fazendo, né? Eh, eu vejo a nossa muito a nossa estratégia muito em cima do WhatsApp que tem essa questão de que se tem alguma alguma coisa da jornada que a gente não consegue resolver dentro do do WhatsApp, a gente tem que ficar tirando o cliente do WhatsApp e depois ele precisa voltar, né? Eh, não sei se vocês já chegaram a pensar nisso ali em communication ou nos seus times.

**Thiago Goncalves:** a gente já chegou a discutir, inclusive a gente tá fazendo alguns testes dentro do dentro do app.

  
  

### **00:32:41**

  

**Thiago Goncalves:** Eh, aí a gente tem um teste dentro do app de a gente já discutiu até futuro do app, sabe? Tipo, o app vai ser relevante ou não. Ricardo, o Sérgio já até ficou meio bravo com com o MUC nessas discussões. O Massuk falar que o app não vai ser relevante. A gente não deveria gastar energia, não falou, não, o app continua sendo relevante, ninguém nunca falou que não vai ser importante. Eh, mas a gente já fez dois testes, tá? O primeiro teste que a gente fez é colocar o o chat mais exposto ao app paraa gente tentar entender qual é a adoção das pessoas dentro do app em resolver o problema via chat versus resolver o problema via experiência tradicional. Eh, e a gente quer fazer um experimento que é a pessoa entra no chat e ela não vai, ela entra no app e ela não vai ter nenhuma, nenhuma tela. A primeira tela que ela vai ter é um chat usando como eu posso te ajudar. E aí ela vai tentar fazer alguma coisa via chat e enfim.

  
  

### **00:33:57**

  

**Thiago Goncalves:** O que a gente esbarrou aqui foi primeiro fazer as coisas via

**Aurelio Saraiva:** Что?

**Thiago Goncalves:** chat. São mais difíceis do que fazer via experiência. Então, um teste que a gente fez, as pessoas declinavam com muita facilidade para fazer via via experiência. Mas isso para mim é uma limitação do que a gente conseguia fazer ainda dentro do chat e do app. E e a outra também foi que a gente ainda tem poucas funcionalidades que a gente consegue fazer via de modo geral dentro da Credit. Então hoje a gente consegue fazer cobrança CX. Hoje CX usa 100% de a no chat via app. Então hoje o CX já é já é só via e via app. Mas mas toda a parte de vendas, toda todas as outras partes que é de oferecer produto, a gente ainda tem um pouco de limitação. Na prática, o que a gente vem discutindo em appli com o time é que a gente ainda tem pouca pouco motivo pro cliente entrar dentro do app. Eh, e aí a gente a gente quer tentar fortalecer o chat do app, porque a gente enxerga que pode ser até estratégico ter um canal proprietário e não ficar dependendo só da meta, só que a gente tem pouco apelo pro cliente entrar dentro do app gigantesco quando, acho que é mais de 70, 80% quando a pessoa tem que sair do WhatsApp e por exemplo para resolver alguma coisa no app.

  
  

### **00:35:46**

  

**Thiago Goncalves:** Eh, e aí a gente a gente discutindo e aí o maior defensor disso é o IS Vable, que é, cara, eu preciso estar onde o cliente tá. Se o cliente tá no WhatsApp, eu consigo resolver para ele no WhatsApp. acabou resolver no WhatsApp. Eh, o custo de eu perder ele num drop para outro canal não compensa, sabe? Então, a estratégia do app de se transformar no principal canal de interação com uma pouco parecida com o Itaú, ela ainda é bem bem distante aqui na na minha visão, mas principalmente porque a gente não consegue trazer o cliente para dentro do app, a não não tem motivo pro cliente voltar para dentro do app.

**Ana Lucia:** Cartão de crédito.

**Thiago Goncalves:** Esse, esse é forte, tá? Esse é uma

**Ana Lucia:** Esse só esse mês aí a gente já criou mais de 230 cartões até sexta-feira aí, tá?

**Aurelio Saraiva:** Então,

**Thiago Goncalves:** op.

**Aurelio Saraiva:** mas aí que tá eh assim, eu entendo a gente, beleza trabalhar esses pontos aí, né? Mas eh para mim, né, eh por mais que a gente estimule o processo dentro do aplicativo ali,

  
  

### **00:36:50**

  

**Thiago Goncalves:** Угу.

**Aurelio Saraiva:** tá? Eh, isso é um perceitual muito baixo ainda do volume, mesmo que a gente estimule, cara, torre dinheiro para estimular a pessoa a entrar. Ainda assim, eh, o volume que vai entrar aí é baixo, porque a gente tá falando que a gente tem um grande público que é pessoas que estão contratando, que é tudo viajornada, né? Ou eu corto, ou eu corto toda a parte de contratação da hora e eu vou dizer assim: "Não, né? Agora, eh, toda contratação de de qualquer tipo de empréstimo, você via aplicativo e isso não me parece um cenário que vai acontecer,

**Thiago Goncalves:** Ah.

**Aurelio Saraiva:** sabe? Então, ou seja, eh eh eu não vou conseguir fugir do do WhatsApp, sabe? Eu posso melhorar o app para questão de rotina de pós e originação, mas eu não consigo melhorar ele com com a parte de originação, né? E nem mesmo a parte de pós originação, forçar o cliente a entrar no aplicativo só para pedir um boleto é meio f\*\*\* também,

**Ana Lucia:** Vocês me convenceram,

**Aurelio Saraiva:** né? Eh, então,

  
  

### **00:37:54**

  

**Ana Lucia:** gente. Tu gosta muito que não.

**Aurelio Saraiva:** é, mas eu mas eu acho que o seguinte, tá? Eh, o ponto é que o a questão de elementos visuais, tá no na interface, tá? tanto no Mobo quanto no WhatsApp, ambos suportam elementos visuais pra gente conseguir deixar eh deixar a interação um pouco mais dinâmica que não seja só texto eh chato de digitar, sabe? E o ponto aqui é como é que a gente faz para eh para ter o motor de construção de a dentro do chat, tanto para mobo quanto para para WhatsApp, para criar os elementos dinâmicos durante a conversa, sabe? e não só devolver texto.

**Thiago Goncalves:** Ele fala: "Ah,

**Aurelio Saraiva:** Eu acho que aí é que a gente deveria focar em focar em evoluir,

**Thiago Goncalves:** isso é legal".

**Aurelio Saraiva:** sabe?

**Ana Lucia:** A evolução do sistema design

**Thiago Goncalves:** É, não, mas acho que isso não é sendo design,

**Aurelio Saraiva:** Não, esse esse elemento nativo é nativo do do WhatsApp que

**Thiago Goncalves:** isso é é,

**Ana Lucia:** é nativo, né? M.

**Thiago Goncalves:** mas esse é um ótimo ponto, Aurélio.

  
  

### **00:38:49**

  

**Thiago Goncalves:** Eh, cara, bom ponto, assim, acho que é tanto WhatsApp quanto chat, né? Como eu não preciso sair da experiência, por exemplo, sei lá, para fazer uma biometria? para fazer algum tipo de coisa. Acho que biometria é um exemplo drástico que não não sei se tem como não sair, mas eu não preciso ter só chat, né? Eu mando um elemento visual que a pessoa, sei lá, ela clica, ela vai fazer alguma coisa, ela vai confirmar um dado, mas ela não vai precisar sair da experiência dela para ir pro site da Creditas, que hoje a grande maioria leva para algum tipo site,

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** ou para alguma coisa dentro do app. É um um bom ponto, cara.

**Aurelio Saraiva:** É. E assim, cara, eh, mesma coisa. A vai perguntar para cara, qual que é a data do vencimento que eu coloco pro seu boleto? Eu não preciso interagir só com texto, eu posso mostrar um campinho lá assim para ela digitar a data com um calendariozinho para facilitar para ela, sabe? E eu acho que a gente não tá explorando esses elementos aí, sabe?

  
  

### **00:39:49**

  

**Aurelio Saraiva:** E esses elementos dá para ser usado tanto no WhatsApp quanto na na web, claro, com cada um com as suas limitações, né?

**Thiago Goncalves:** Sim, gosto.

**Ana Lucia:** Sim,

**Thiago Goncalves:** Да,

**Ana Lucia:** tem um outro ponto,

**Thiago Goncalves:** да.

**Ana Lucia:** gente, que para cartão já a gente tá atrasado com isso, mas eu acho que é com massa que a gente precisa conversar isso,

**Thiago Goncalves:** Você

**Ana Lucia:** que é a validação de identidade. A gente não tem o fluxo de validação de identidade hoje oficial, sistêmico, que a pessoa passa por etapas que a gente faz sorteios randômico de algumas coisas, enfim,

**Thiago Goncalves:** tá falando no próprio no próprio

**Ana Lucia:** no próprio WhatsApp, o canal que o cliente tiver,

**Thiago Goncalves:** WhatsApp.

**Ana Lucia:** seja no WhatsApp, por voz, etc.

**Thiago Goncalves:** A gente não tem mesmo.

**Ana Lucia:** A gente não tem validação de identidade e a gente tá ligando aí,

**Thiago Goncalves:** M.

**Ana Lucia:** ah, para pegar, tudo bem, quem que vai fraudar um boleto, né? pegar um balete para pagar, então tudo bem. Mas assim, a gente tá habilitando coisas do pós originação que dentro do aplicativo hoje o cliente tem que tá logado sem ter o fluxo de validação de identidade,

  
  

### **00:40:56**

  

**Aurelio Saraiva:** É,

**Ana Lucia:** entendeu?

**Aurelio Saraiva:** eu coloquei esse um trechinho sobre isso aí ali na na mensagem, né, que é o a a gente que tá tá identificando a conversa pelo telefone. E a conversa pelo telefone tem vários furos.

**Ana Lucia:** É muito fraco isso.

**Aurelio Saraiva:** É muito furo.

**Ana Lucia:** É.

**Aurelio Saraiva:** Tem

**Thiago Goncalves:** Telefone PF. Tá,

**Ana Lucia:** É.

**Thiago Goncalves:** depois a pessoa passa também o Mas também continua sendo muito fraco.

**Ana Lucia:** E aí agora assim,

**Thiago Goncalves:** Ja.

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** daqui a pouco a gente vai começar a falar de atendimento de cartão de crédito pelo WhatsApp e aí isso vai puxar esse tema aí, tá gente? Porque eh cartão de crédito é um produto muito sensível em termos de segurança.

**Aurelio Saraiva:** Tá. Eh, eu eu tentaria ver isso aí assim, eh, que a gente tem que envolver os alunos, tá? Eu acho que essa parte de autenticação os alunos tem que tá muito dentro. O problema é que eu acho que e os alunos tá atolado com algumas outras coisas lá e não tá avançando e assim tem um monte de coisa pendurada, né?

  
  

### **00:41:50**

  

**Aurelio Saraiva:** Eu não sei o que que a gente pode fazer para ajudar ajudar ele disperiorizar para poder focar nessas outras outras coisas, né?

**Ana Lucia:** É que eu acho que validação Yeah.

**Thiago Goncalves:** Jo.

**Aurelio Saraiva:** M.

**Ana Lucia:** idade é um uma bolinha dividida de Infosc

**Thiago Goncalves:** Ah, não, mas o eu concordo, tá? Essa essa validação específica tem um que de trust para mim, eh, que é eu preciso saber se aquele cliente que eu tô falando não é o cliente que que eu realmente preciso falar. Esse é um ponto que você já falou, nossa, dezembro do ano passado você cantou essa bola, né? A gente não avançou nada nisso. Eu puxei a reunião com p\*\*\*, mas amanhã acho que tá bem fora do horário aí para você, né, velho?

**Aurelio Saraiva:** Que hora que é o MCP do Alf,

**Thiago Goncalves:** Eus não e o Mateus ainda não confirmaram.

**Aurelio Saraiva:** né?

**Thiago Goncalves:** É,

**Aurelio Saraiva:** É, eu não vou conseguir, mas eu pego a transcrição,

**Thiago Goncalves:** tem que eu mandei mensagem pros dois ontem para ver se eles

**Aurelio Saraiva:** tá?

  
  

### **00:42:51**

  

**Thiago Goncalves:** conseguiam aqui pra gente ver os avanços desse negócio aí, porque isso daí vai travar bastante. E aí eu quero ver o que que eu consigo ajudar eles ali também, sabe? Para ver se a gente tira esse negócio, porque o agent core isso é um pré-requisito, tá? Para pro agent core funcionar. Ocore ele precisa fazer autenticação lá na na API por meio que usuário. Tem um uns boss a mais que o Felipe tava falando para mim que precisa que esse negócio do usan um avance pra gente conseguir utilizar. A gente também tá tendo problema que a gente não vai conseguir fazer nenhum nenhuma parceria com Open AI, Cloud, qualquer outra empresa, se a gente não tiver também 2, eh, de autenticação do cliente, afins para conseguir eh capturar dados do cliente e retornar proposta, por exemplo, que é um dos que a gente tá fazendo. E todo desafio que a gente tá lá nas MCPs também. Isso é um ponto importante da gente conseguir avançar.

**Aurelio Saraiva:** É, e esse tema a gente tá falando desde começando e a gente não conseguiu sair do lugar, né?

  
  

### **00:44:02**

  

**Thiago Goncalves:** S. Sim, sim. B. Eh, acho que só voltando pro assunto, o que que que vocês acham da gente pegar só e alterar o documento um pouco com o desenho do Aurélio e naquela camada de baixo a gente colocar os tipos de memória do Agent Corp? Não sei se é bom a gente vincular hoje de cor com tudo já, né? Mas a gente poderia colocar porque ali a gente deixou meio solto com mais desenvolvimento interno. A gente pode fazer uma proposta com agente corpo.

**Aurelio Saraiva:** Ah, eu acho válido, tá? E eu tiraria opções, né? Eu já deixaria já. Cara, olha só, CFC para isso segue para isso.

**Ana Lucia:** É o Dynamo, é o Cfica.

**Aurelio Saraiva:** Se deixar muito aberto, parece que a gente não sabe que a gente a gente não não validou ainda.

**Thiago Goncalves:** É, exat

**Ana Lucia:** Então a gente fecha com Dynamo,

**Aurelio Saraiva:** Так.

**Ana Lucia:** certo? Кавка. E ali da memória das conversas, o agent core

**Thiago Goncalves:** Não, o o agent core, na verdade, ele é para tudo.

  
  

### **00:45:06**

  

**Thiago Goncalves:** O agent core ele vai criar tudo que a gente teria que construir pra gente criar no o processo com dynam por trás e afins. O agent core abstrai tudo isso. Então eu vou conseguir enviar tudo isso de maneira configurável, simplificada pro pro dynam, pro banco que tiver por trás dos paners. Então, o engem de core seria o local que a gente coloca as memórias. Tanto é a camada de abstração, tanto para consumo quanto para preencher a memória.

**Ana Lucia:** Tá aí, como é que vocês preferem? Eu posso pegar essa nossa transcrição, um pouco dos nossos combinados de jogar aqui no clara uso o desenho do Aurélio com essas considerações que a gente fez com o Thaago gera uma nova versão ou de repente você tá mais por dentro do detalhe da gente cor? Confesso que eu li por cima, estudando ontem, não tenho profundidade. Eh, prefere gerar uma versão nova. Como é que a gente só combina aqui?

**Thiago Goncalves:** Posso fazer? você já fez até o material como um todo aí e o cara tinha colocado para eu puxar esse negócio.

  
  

### **00:46:14**

  

**Thiago Goncalves:** Então, eh, eu faço isso para me sentir um pouco útil e aí eu mendo lá para vocês

**Ana Lucia:** Tá bom.

**Aurelio Saraiva:** Ja.

**Thiago Goncalves:** antes do Vou mandar na hora do almoço, tá? Que manda na hora do almoço ver se vocês dão uma validadinha antes aí. Eh, podemos aproveitar 10 minutos para falar de SCD? Fintec?

**Aurelio Saraiva:** Ah, sim. Achei que você ia chorar de novo.

**Thiago Goncalves:** Não, não, não ia chorar de novo. Não vou chorar em cima do SCD Ftecch. Eh, o não sei se Bom, só eu coloquei na lua a par desse tema, mas é falando, cara, tô tô desbravando, colocando o dedo no formigueiro aí com com essa frente pra gente tentar definir algumas coisas e ser mais pragmático, uma definição específica de legal do que a gente precisa ter em SD, o que que a gente precisa ter em FTEC e na verdade qual que é o contrato ideal entre as duas aí. Infosc, Infosc não, Legal, né, que tinha combinado com Legal algumas semanas atrás. Legal ia preparar um questionário com as informações que eles precisariam para dar as respostas pra gente.

  
  

### **00:47:26**

  

**Thiago Goncalves:** O foco inicial era principalmente em dados, eh, só que a gente estendeu a conversa também para Infossec e infraestrutura como um todo. Então, tipo, pô, a gente precisa ter duas contas de fato apartadas. Eh, a gente precisa ter ferramenta de segurança com contratos específicos para SCD, para fintec, eh, e afins, tá? Eles mandaram um questionário gigantesco feito por IA. Eh, o Felipe conseguiu responder boa parte as perguntas usando com

**Aurelio Saraiva:** Ja.

**Thiago Goncalves:** Iá e virou um grande uma grande conversa com com Iá. Aí eu acho que a questão é mesmo a gente entregando as respostas com tudo que eles pediram, na minha visão, eles não vão dar a resposta que a gente gostaria. eles não vão conseguir chegar nessa nessa nessa resposta, até porque o que eles de fato precisam, na minha visão, é saber quais são os sistemas que tem na SCD, quais são os fluxos que esses sistemas são responsáveis do ser feito e que dado ASCD fornece e retroalimenta fintec. Eh, isso até mais no lado transacional do que no lado no lado de dados, pelo que eu tava conversando com a Camila lá ontem, porque eles precisam saber, tipo assim, ó, putz, eu tenho um contrato com a Fintec que ela faz um papel de Corebank, não, a SD faz o papel de Corbank, se eu não me engano, né?

  
  

### **00:49:05**

  

**Thiago Goncalves:** Eh, e a Fintec me manda o lead, mas depois que ela mandou, eu gerei a CCB. CCB, eu retornei isso para para fintec e uso isso para fazer uma precificação. Isso pode ou não pode. Na prática que eu tava conversando com a Camila ontem, é que ela falou que é a visão deles, como que a gente mantém processo mínimo na SCD, que seja só o que o regulatório de fato determina, então só a geração, por exemplo, da CCB. Eh, e tudo eu posso trazer para a Fintec, simplificar esse processo e criar um contrato que me me garanta que a Fintec é a prestadora de serviço da da SCD, tá? Eh, aí o que que eles ficaram de próximos passos? Eles vão avaliar as respostas que a gente mandou. Eles falaram que eles conseguem andar boa parte com as respostas que que a gente deu, mas que muito provavelmente vai precisar de alguns detalhes mais focados nessa parte de bancarização e afins. Aí eu falei: "Olha, isso daqui é com Ana Lu, ela tem maiores contexto sobre isso".

  
  

### **00:50:25**

  

**Thiago Goncalves:** E aí ela vai saber dizer um um pouco melhor com a Ana Lue a Gabi, como que essa informação chega na SCD, qual é a responsabilidade dela dentro da SCD e para onde essa informação vai depois eh do lado transacional. E aí, tendo um mapeamento do lado transacional do que deveria e tem lá dentro da scd,

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** eu consigo fazer também o mapeamento do lado analítico, que é essa informação vem da scd e a gente tá utilizando ela, sei lá, em marketing, estamos utilizando ela em outros canais ali que talvez a gente não deveria, M. Eh, é isso.

**Aurelio Saraiva:** Tá. Eh, cara, eu tive eu tive algumas conversas com o time de Pauldeixo, com cara Zanon, Rafa Léel ali sobre a questão da SCD, tá, durante o inverso e e eu comecei a fazer um mapeamento aqui da do que que tem na SCD lá, tá? E assim, eh, o problema que a gente tem analítico aí é porque a gente tem um monte de aplicação misturada que não deveria estar na scd, sabe? E aí a galera precisa cruzar a informação e as coisas não se não não não se eh, cara, não consigo juntar isso, tá?

  
  

### **00:51:38**

  

**Aurelio Saraiva:** Eh, a gente já chegou com assim, a conta da SCD a gente vai continuar tendo, eu vou continuar precisando dessa agregação da SCD, tá? Eu não vou conseguir trazer isso para Ftec, não dá pra gente juntar 100%, tá? Por quê? Porque a gente na ECD a gente tem uma tem um contrato lá com a rede RTM, tá? A rede RT rede RTM é uma é uma VPN de conexão direta da WS com o Banco Central,

**Thiago Goncalves:** M.

**Aurelio Saraiva:** tá? Ou seja, cara, é um canal de comunicação extremamente crítico, tá? Que quem se comunica com essa aplicação? o e o e o banquinho, tá? Para fazer a comunicação do cadooc e tudo mais,

**Ana Lucia:** Não,

**Aurelio Saraiva:** tá?

**Ana Lucia:** só tá, tem uma coisa que é muito delicada, que é a manipulação da conta da SCD.

**Aurelio Saraiva:** também

**Ana Lucia:** A conta da SCD é uma conta dentro do Banco Central. O número de acreditas ali, né, que a gente tem, que é três, quatro, não lembro, etc., é um número de conta.

  
  

### **00:52:38**

  

**Thiago Goncalves:** อ

**Ana Lucia:** E aquilo e o pessoal precisa conectar pela RTM. O pessoal ali, time de controladoria, eles conectam pela através da RTM. A gente usa as cabines da JD e aí a conexão se estabelece pela

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** RTM e uma quantidade muito pequena de pessoas vai lá e mexe na conta da Acreditas, manipula o dinheiro que tá lá.

**Aurelio Saraiva:** Sim,

**Ana Lucia:** M.

**Aurelio Saraiva:** isso. E aí o que o que acontece, tá? Eh, assim, eu acho que é difícil a gente dizer que a gente vai trazer a CD direito para dentro aqui,

**Thiago Goncalves:** Угуm.

**Aurelio Saraiva:** tá? Eu acho que a gente tem que eh esvaziar a WS da SCD, tá? eh deixar lá só o que é processo realmente crítico e assim e a maioria dos processos eu não preciso tá lá, tá? Por exemplo, até mesmo, por exemplo, a gente falou a questão da eh pomelo, cara, pomelo traféga via internet, ele não precisa estar no scd, sabe? Porque é um fornecedor e a gente tá atuando.

**Ana Lucia:** Mas a pomela não tá.

  
  

### **00:53:42**

  

**Aurelio Saraiva:** Claro. Não, não, eu tô dando um exemplo,

**Ana Lucia:** Ah,

**Aurelio Saraiva:** né,

**Ana Lucia:** tá. Yeah.

**Aurelio Saraiva:** que é, por exemplo, que a gente conjuntou muito levar lá para dentro também da constru lá dentro, sabe? E aí é a gente leva uma um serviço e começa a construir vários serviços lá dentro da SCD e isso gera problema analítico. Então assim,

**Thiago Goncalves:** Sim.

**Aurelio Saraiva:** eu acho que a gente tem que esvaziar esse CD, deixar o mínimo que a gente tem lá e e deixar lá e tá tudo bem. Ou seja, ninguém ninguém vai pegar o o banco de dados do banquinho, né, e vai jogar no data bricks para consumir os dados. Talvez eu não precise fazer isso. Talvez eu consiga deixar isso um ambiente mais apartado, isolado, né? Porque eh no final do dia eh eu preciso de outros dados que estão na na nas outras aplicações.

**Thiago Goncalves:** É, é o que eu tava conversando, a visão da Camila, pelo menos assim, com a visão dela, É, eu preciso ter lá o que é responsabilidade da geração da SCD, da CCB.

  
  

### **00:54:33**

  

**Thiago Goncalves:** Tipo, isso é o que ela tem certeza que precisa tá lá, porque a gente tava conversando exatamente isso, como a gente esvazia SCD no final e a gente amarra via contrato, eh, prestação de serviço entre Fintec e

**Ana Lucia:** É,

**Thiago Goncalves:** ESP.

**Ana Lucia:** a responsabilidade da SCD é com o contrato

**Thiago Goncalves:** Uhum.

**Ana Lucia:** e alienação, na verdade, contrato, alienação, desembolso. Em linhas gerais, são as responsabilidades que a gente tem, que ainda é fluxo de originação. O pessoal acha que originação já terminou, não terminou.

**Aurelio Saraiva:** Hm.

**Ana Lucia:** A originação ela termina quando emito contrato, alieno e desembolso. E os pagamentos de que, essas coisas também, se a pessoa tem dívida em outro lugar e tudo mais, a gente quita essa dívida, acontece ali. Para mim, isso é o é o ponto central. Todo o resto que a gente tem é fintec. Só tem um detalhe, tá? que liga ou mesmo precisa ajudar a gente. Teve um passado aí que por questões que eu não sei explicar, a galera tava distribuindo os contratos da Creditas.

  
  

### **00:55:43**

  

**Ana Lucia:** Ah, vamos assinar esse contrato pela SCD com fornecedores, tá? Vamos assinar esse contrato pela Fintec, etc e tal. Eh, e aí liga o preciso ajudar a gente a entender esses contratos que foram migrados para ser assinados como contratados pela SCD. Se a gente tiver usando esse fornecedor num fluxo da Ftec, se tem problema ou não. Por exemplo, o CRI é contratado pelo SCD, se eu não me engano. Tenho que confirmar, tá?

**Thiago Goncalves:** Ah, eh, mas o que a Camila, ela tá tentando ajeitar essas questões de contrato, porque, por exemplo, a gente, não sei se sabem, a gente tá sem contrato entre SCD e Fintec. O contrato foi descontinuado faz anos, um, dois anos. E aí a Camila não sabe nem porque foi descontinuada. E na visão dela é por uma questão de custo, mas ninguém tem esse histórico, porque quando você faz um contrato CD fintec, por exemplo, você tem pagamento de comissão, aí tem umas questões ali eh que entra e ela falou: "Cara, ainda bem que você tocou nesse assunto, porque eu tô tentando descobrir isso. Alguém sabe o que que tá acontecendo?" Eu falei:

  
  

### **00:56:56**

  

**Thiago Goncalves:** "Olha, não faço a mínima ideia do porque eles continuaram assim, né? Mas aí o que que ela tá querendo fazer é amarrar um novo contrato agora para colocar colocar a Fintecável de tecnologia dentro do contexto da SCD, mantendo só scd no com o mínimo de processo possível. Acho que a gente tá, isso, isso é um, um bom ponto. Se a gente consegue alinhar isso aqui mesmo, essa questão analítica ou que você trouxe, que eu falei com a com a com a Camila, foi eu sabendo o que eu preciso garantir que esteja dentro da SCD e não pode sair ou não pode sair sem uma anonimização, eu mantenho aquele ambiente isolado e se alguém precisar de informação do banquinho, por exemplo, eu posso trazer isso para FTEC de uma maneira anonimizada.

**Ana Lucia:** Mas esse é pouco realista,

**Thiago Goncalves:** Eh,

**Ana Lucia:** tá? Por quê?

**Thiago Goncalves:** Por quê?

**Ana Lucia:** Eu vou ter que ir para outra. A gente não termina o processo aí onde eu falei. Depois que a gente paga pro cliente, faz o desembolso, a gente entra no processo de ceder esse contrato pros fundos.

  
  

### **00:58:09**

  

**Ana Lucia:** Depois que a gente cede o contrato pros fundos, os fundos contratam a Fintec para fazer a gestão e cobrança desses contratos. Quando a gente entra como fintec para fazer a gestão desses contratos, eu preciso dos dados, não que estavam na fintec, eu preciso dos dados que estavam na SCD para conseguir fazer a

**Thiago Goncalves:** Mas isso

**Aurelio Saraiva:** Mas os dados que tá no SCD,

**Ana Lucia:** gestão.

**Aurelio Saraiva:** mas os dados que estão na SCD tão eh tão na fintec. Tudo que eu tenho lá na CD já tá na Ftec. O ponto é saber onde consultar os dados corretos,

**Ana Lucia:** Então,

**Thiago Goncalves:** É,

**Aurelio Saraiva:** né?

**Thiago Goncalves:** pode ser. Mas isso também não tem problema pelo que a Camila me falou, porque eu consigo amarrar o contrato de cobrança, a Fintec fazendo a prestação de serviço sobre cobrança. Então o que que a Camila falou é tem coisa que eu preciso estar na scd e aí a gente precisa descobrir o que que é, que aí é o que eles estão tentando descobrir, constando bassem de novo e tudo mais.

  
  

### **00:59:03**

  

**Thiago Goncalves:** Tudo o resto em volta eu consigo amarrar vir um contrato de prestação de serviço. Então esse fluxo que você falou, ele é excelente porque a gente vai ter que ter um contrato entre FTEC e SCD com FINTEC sendo a responsável por fazer a cobrança da SCD.

**Aurelio Saraiva:** Угуm.

**Thiago Goncalves:** E aí eu posso ter compartilhamento de dados, posso ter compartilhamento de informação.

**Ana Lucia:** Tá bom. Eu vou precisar aí, tia. Aí você esse assunto, o que que você quer fazer? Você quer puxar uma agenda? Como é que

**Thiago Goncalves:** Eu combinei com a Camila dela trazer, ela fazer análise com as informações que a gente compartilhou e aí ela vai retornar pra gente eh com informações que faltaram e aí acho que ela finaliza até quarta-feira essa análise, tá? E aí eu combinei da gente puxar uma reunião entre a gente aqui e a Gabi também, porque eu falei que a Gabi é uma pessoa que tem contexto de SCD.

**Aurelio Saraiva:** Ja.

**Thiago Goncalves:** Yeah.

**Aurelio Saraiva:** No. coloca nesse ponto aí, ô ti, porque eh e antes dessa questão do contrato sair aí eu já tava fazendo o mapeamento do esvaziamento da SCD, tá?

  
  

### **01:00:09**

  

**Thiago Goncalves:** Boa. Você tem,

**Aurelio Saraiva:** Tá.

**Thiago Goncalves:** você tem isso?

**Aurelio Saraiva:** Do que que tenho,

**Thiago Goncalves:** Você consegue compartilhar comigo?

**Aurelio Saraiva:** tenho, tenho sim. Eu vou eu vou pegar o material aqui, eu compartilho com vocês, tá?

**Thiago Goncalves:** Boa. Legal.

**Aurelio Saraiva:** Do que que a gente consegue esvaziar de lá e e simplificar, né?

**Thiago Goncalves:** Mas na prática, eu acho que a gente tem a resposta que a gente precisa lá de dados também agora, que é a gente vai precisar manter um ambiente apartado SCD, independente de qualquer coisa, até mesmo fisicamente também. Então com um lake lá na ECD, com informação na ED, isso a gente vai precisar ter e a gente vai precisar ter o Fintec. AD vai ser responsável por uma parte muito pequena da qual eu vou poder enviar informação para paraa fintec. A grande questão que a gente vai precisar validar com legal é se eu vou precisar, se eu vou poder enviar sem mascaramento, sem nenhuma tipo de de anonimização, porque eu vou ter um contrato de serviço entre as duas, eh, ou se eu vou precisar mascarar essas informações quando eu enviar para fintec. Acho que aqui a gente já tem as respostas que a gente precisa para tomar decisões do ponto de vista de arquitetura. infraestrutura de dados. Mas boa,

**Ana Lucia:** Tá bom.

**Thiago Goncalves:** fechou.

**Aurelio Saraiva:** Alô, gente.

**Thiago Goncalves:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 01:01:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr