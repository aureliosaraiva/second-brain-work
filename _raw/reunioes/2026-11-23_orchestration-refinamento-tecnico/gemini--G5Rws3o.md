# **ð Observações**  

 nov. 23, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Kauan Takeda~~](mailto:kauan.takeda@creditas.com.br) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com) [~~Luiz Morais~~](mailto:luiz.morais@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjExMjNUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?usp=drive_web&tab=t.8t7uju6i7v77) 

  
  

### **Resumo**

Revisão de PRs e priorização de fluxo de renda e regras de precificação  
  
**Análise de PRs e Prioridades**  
Revisão inicial dos PRs apontou tarefas pendentes sobre edição de endereços. Definiu-se o uso obrigatório do drawer lateral e a priorização da adição de renda.  
  
**Fluxo de Renda e Divergências**  
Qualquer divergência de renda acionará a execução completa da cadeia. A consulta de IDs ocorrerá online pelo nome do motivo.  
  
**Precificação e Prazos do Projeto**  
Cálculos de pricing utilizarão obrigatoriamente a renda confirmada. Estabeleceu-se o prazo de entrega para o dia 30.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adoção de tipo de resolução customizado** O grupo concordou em adotar uma opção customizada de resolução além de interno e externo, com a implementação condicionada à validação prévia com o Aurélio.

  

## **Alinhada**

  - **Reprocessamento completo em caso de alteração de renda** Ficou acordado que qualquer divergência entre a renda confirmada e a informada pelo cliente desencadeará o fluxo completo de reavaliação, independentemente do sentido da variação.
  - **Seleção de nova proposta via pendência** Ficou decidido que, em caso de alteração de renda, o sistema criará uma tarefa de escolha de nova proposta para o cliente estruturada como pendência com motivo específico.
  - **Utilização de renda confirmada na precificação** Ficou decidido que a renda confirmada deve ser utilizada nos cálculos de precificação aplicando uma regra de precedência.

  
  

### **Próximas etapas**

  - \[Mariana Munari\] Confirmar PRs: Verificar com Luiz o status das tarefas de edição de endereço e aprovação dos PRs pendentes.
  - \[O grupo\] Implementar Validação Frontend: Desenvolver lógica de comparação no frontend entre a renda confirmada e a renda informada pelo usuário.
  - \[Vinicius Rodrigues\] Investigar Carterização: Investigar se a tarefa de edição de renda aciona automaticamente a carterização do lead para o comercial.
  - \[Renan Santos\] Atualizar Planilha: Atualizar a planilha de controle de fluxo com os detalhes do step de coleta de renda.
  - \[Renan Santos\] Validar Conteúdo: Validar com Erika o conteúdo e as informações que podem ser comunicadas ao cliente durante o processo de pendência.
  - \[Renan Santos\] Confirmar Abordagem: Confirmar com Aurélio a implementação de uma opção customizada para Resolution Type, em vez de apenas interno e externo.
  - \[A equipe\] Atualizar Resolution Type: Cadastrar o novo enum de Resolution Type no código e na base de dados, garantindo que o orquestrador o reconheça.
  - \[Marcelo Rodrigues (Marcelinho), Mário\] Aprovar PRs: Revisar e aprovar os três PRs do backend de residência para permitir a sequência das entregas.
  - \[Luís\] Habilitar Frontend: Habilitar o campo editável no frontend após a finalização e aprovação dos PRs de backend, utilizando uma verificação de ambiente.
  - \[Marcelo Rodrigues (Marcelinho)\] Analisar garantidor: Avaliar as pendências do garantidor com a equipe amanhã.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar precificação: Implementar a lógica de precedência entre renda informada e confirmada nos cálculos de precificação.
  - \[Marcelo Rodrigues (Marcelinho)\] Criar card Jira: Abrir um novo ticket no sistema para formalizar a tarefa de correção de leitura de renda.

  
  

### **Detalhes**

**Revisão de PRs e Campos Editáveis de Endereço**: Mariana Munari relatou que analisou alguns PRs de Luiz e apontou que a primeira tarefa está parada em relação à edição de endereço. Vinicius Rodrigues confirmou que os campos editáveis foram definidos e que a edição deve acontecer obrigatoriamente no drawer lateral ([00:01:21](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.3m7jd6co5cb)).

-----

**Definição de Prioridades da Pauta**: Erika Miwa Takahama indicou que havia assuntos para refino, e Vinicius Rodrigues destacou a necessidade de finalizar a adição de renda e debater o F divergente ([00:02:46](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.f053ak2vevfy)). Renan Santos mencionou a perda de tempo inicial devido ao esquecimento do contexto anterior pela equipe ([00:08:16](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.qub09u7ulu36)).

-----

**Fluxo Atual de Renda e Nova Cadeia Proposta**: Vinicius Rodrigues detalhou o fluxo atual de renda que engloba AC proposal pleno, proposal choice, análise de renda no backoffice, aprovação e eventual pendenciamento para o cliente ou comercial. Foi acordado que, caso os dados de renda sejam alterados, o fluxo passará por uma nova cadeia envolvendo AC, credit limits, mesa de crédito, proposal pleno e proposal choice ([00:09:35](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.cvuhdlw01doh)).

-----

**Uso da Renda Confirmada e Comparações**: Vinicius Rodrigues confirmou com Júlia que a renda confirmada deve ser utilizada na chamada para pricing. Foi apontado que a renda confirmada é sistematicamente ajustada para baixo pelos analistas quando difere da comprovação ([00:10:42](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.vr6q3s7j515k)). Vinicius Rodrigues explicou que o sistema precisará verificar se a renda informada difere da confirmada, embora o orquestrador receba apenas um sinal genérico de edição ([00:11:47](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.o4iftwe41u57)).

-----

**Regra de Alteração de Renda para Mais ou para Menos**: Renan Santos ponderou sobre a existência de cenários onde a renda informada é maior, e ficou decidido que qualquer divergência (seja para mais ou para menos) acionará a execução completa para simplificar as regras ([00:13:58](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.y5vurtf7th59)).

-----

**Impacto da Reabertura da Seleção de Oferta para o Cliente**: Erika Miwa Takahama questionou se reabrir a tela de escolha de oferta de maneira abrupta geraria estranheza para o cliente self-service ([00:15:39](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.ovfe63i5gjow)). Renan Santos explicou que a alteração da precificação torna obrigatória a seleção de uma nova oferta ([00:17:47](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.dhl0di6zalar)).

-----

**Alternativas de Encaminhamento para o Canal Comercial**: Vinicius Rodrigues e Renan Santos discutiram se os casos com divergência deveriam ser direcionados ao consultor comercial via decisão assistida ou se gerariam tarefas para o cliente. Marcelo Rodrigues (Marcelinho) ressaltou que a confirmação é fundamental para evitar o descarte do lead na geração do contrato ([00:20:19](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.21lmrsbs8gvc)).

-----

**Estruturação de Tarefas e Carterização no Fluxo**: Vinicius Rodrigues e Renan Santos debateram o funcionamento das filas do comercial e o mecanismo de carterização por transbordo ou tarefas específicas ([00:23:07](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.9z9685hfv690)) ([00:24:45](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.2fg0mpx0v0tv)). Marcelo Rodrigues (Marcelinho) avaliou o uso de uma step específica apenas para direcionar a um canal como uma solução paliativa adotada por rapidez ([00:26:45](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.fa0l55vx7ob)).

-----

**Mapeamento de Telas na Hub para o Cliente**: Erika Miwa Takahama, Renan Santos e Vinicius Rodrigues analisaram a visibilidade das telas na Hub durante etapas de collection e backoffice. Renan Santos esclareceu que steps de backoffice do tipo customer não possuem telas mapeadas para visualização do usuário final ([00:27:38](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.eigzhgaq78zd)) ([00:32:41](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.tclyujr6m6a4)).

-----

**Alinhamento de Tipos de Execução e Nomes de Steps**: Renan Santos, Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutiram a nomenclatura de steps como Incamp Proof Collection backoffice e identificaram que o tipo de execução configurado é do tipo customer ([00:28:27](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.ns61ryqpj2yr)) ([00:30:58](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.1euo4jfq6fit)).

-----

**Cenário Ideal versus Solução Viável para o Cliente**: Renan Santos descreveu que o cenário ideal permitiria ao cliente saber que a renda comprovada é menor e daria a opção de complementar com outra renda ([00:36:26](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.56oqgtlt4chp)). Erika Miwa Takahama concordou que o modelo de refluxo com orientações na Hub seria o caminho adequado ([00:37:13](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.wbkzwftxlpdg)).

-----

**Consulta Dinâmica de Motivos e Identificadores (Reason ID)**: Vinicius Rodrigues, Renan Santos e Marcelo Rodrigues (Marcelinho) debateram como solucionar a divergência de IDs entre staging e produção ([00:39:41](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.5oelhih73o6t)). Ficou definido que a consulta ocorrerá online pelo nome ou título do motivo, eliminando dependência de IDs fixos ([00:40:26](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.g9ewaw72zjq9)).

-----

**Tratamento de Comentários Internos e Externos pela Inteligência Artificial**: Marcelo Rodrigues (Marcelinho) alertou sobre os cuidados com a inteligência artificial na leitura de comentários, estipulando que apenas dados externos devem ser lidos para evitar o vazamento de informações sensíveis ([00:43:49](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.roxuucxe39fd)).

-----

**Transformação da Análise de Renda em Pendência**: Renan Santos sugeriu que a análise de renda no backoffice resulte em um pendenciamento em vez de aprovação direta, permitindo selecionar o motivo específico de renda alterada ([00:44:48](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.8tnl4ck72rt7)). Vinicius Rodrigues confirmou que apenas o motivo associado ao recálculo de oferta acionará o novo fluxo ([00:46:28](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.qvoe7wnenx7k)).

-----

**Propagação de Identificadores e Comportamento do Orquestrador**: Vinicius Rodrigues e Renan Santos alinharam que o orquestrador armazenará o reason ID gerado na pendência da análise para reutilizá-lo na criação da etapa de proposal choice ([00:47:18](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.5pchrhgnllcj)). Marcelo Rodrigues (Marcelinho) e Renan Santos examinaram o comportamento da máquina de estados do orquestrador em relação a tarefas rejeitadas e concluídas ([00:50:56](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.cdfu6u93abiw)).

-----

**Riscos Operacionais e Validação de Resolution Types**: Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues e Renan Santos discutiram riscos de falhas operacionais na seleção do combo box de motivos e como estruturar os resolution types internos e externos para assegurar o direcionamento correto dos fluxos ([00:52:58](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.9jfnrepzxpr9)) ([00:56:01](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.3kz4ng87287s)).

-----

**Fluxo de Resolução Interna e Externa no Orquestrador**: Vinicius Rodrigues explica que o novo fluxo interno de renda exige tratar pendências de maneira diferente dos fluxos externos tradicionais que retornam ao cliente. Renan Santos e Marcelo Rodrigues (Marcelinho) debatem se o orquestrador precisa saber se o tratamento é interno ou externo para decidir se abre uma nova etapa para o cliente ou executa uma tratativa sistêmica ([00:58:40](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.3trm4mmb9jsg)). Marcelo aponta que a premissa original de correspondência um para um entre pendência e etapa está quebrada, pois uma análise de renda pode desencadear o ajuste em outras etapas do processo, como a seleção de ofertas ([01:00:24](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.dc62jq80k45o)).

-----

**Granularidade dos Tipos de Resolução e Enums**: Marcelo Rodrigues (Marcelinho) argumenta que a semântica binária de apenas interno ou externo é genérica e insuficiente para a complexidade do workflow atual ([01:04:15](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.uacfxljxnph7)). É sugerido que o sistema utilize um identificador mais granular ou um tipo de resolução específico, como o recálculo de renda, permitindo que o orquestrador saiba exatamente qual cadeia abrir ([01:05:02](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.92ygif23c96p)). Renan Santos avalia a necessidade de que tanto o orquestrador quanto a LAP reconheçam esses identificadores e enums específicos ([01:07:45](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.fzgsynrdqyv1)).

-----

**Edição de Dados e Regras de Renda**: Renan Santos argumenta que a alteração de renda realizada pela mesa de crédito funciona como uma edição de dados e confirmação de informações, diferindo de um pendenciamento tradicional ([01:12:04](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.pnybpztut07t)). Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutem se a análise de renda deve preceder a análise de crédito quando há divergência de valores. A equipe identifica que edições de renda impactam diretamente o fluxo de recálculo de ofertas e exigem validações estruturadas na esteira ([01:10:38](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.78mi4dlw33an)) ([01:12:42](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.rye6vdwlc8xm)).

-----

**Implementação de Tipos Customizados e Validação com Aurélio**: A equipe debate a fragilidade de manter apenas os tipos interno e externo no código, concordando em adotar uma opção customizada e específica para o tipo de resolução ([01:14:11](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.ujckh98938ul)). Renan Santos sugere confirmar essa abordagem com Aurélio antes de prosseguir com a alteração ([01:14:45](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.fqq3vt02e7i)). Para garantir agilidade na entrega imediata, Vinicius Rodrigues e Renan Santos discutem se devem buscar o identificador específico ou chumbar o valor temporariamente no código, optando por entregar rapidamente e avaliar melhorias em paralelo ([01:15:23](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.aj6evckfww2s)).

-----

**Interação Comercial e Validação do Renditas**: Renan Santos e Vinicius Rodrigues abordam cenários onde o setor comercial atua para solicitar novos comprovantes ou tentar viabilizar limites maiores para os clientes ([01:19:31](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.2f6yfdw7vd8n)). É avaliado o funcionamento do componente Renditas para verificar isenções e a necessidade de reprificação automática quando a renda é alterada ([01:21:09](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.eoemtx80704m)) ([01:23:49](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.5l316n6hyqps)). A conclusão é que, caso o Renditas aponte isenção, a esteira deve seguir o fluxo de reprificação, enquanto valores divergentes que exijam novos comprovantes direcionam o caso para o fluxo de pendência ([01:23:49](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.5l316n6hyqps)) ([01:25:17](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.2qxnav9tco4b)).

-----

**Prazos do Projeto e Capacidade da Equipe**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutem o cronograma e as estimativas de entrega, mencionando o prazo estipulado para o dia 30, correspondente ao último dia do mês. A equipe aponta dificuldades operacionais decorrentes da saída de Luiz e da chegada de Gus e Mate sem contexto prévio no projeto ([01:27:02](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.i8s5s1l9prhw)). Marcelo comenta sobre a sazonalidade no volume de pendências relacionadas a edições de dados de e-mail e telefone ([01:27:52](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.dhn84w2z6eb7)).

-----

**Dependências de PRs de Backend e Frontend para Residência**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) alinham o status dos PRs de backend e frontend para a funcionalidade de residência ([01:28:27](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.o0o5g2u3usx1)). Fica estabelecido que o backend é a prioridade absoluta e deve ser revisado e mesclado primeiro para garantir que a etapa responda corretamente antes de habilitar o frontend em produção ([01:29:16](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.3uill4t3hjq5)). Marcelo menciona que revisará os PRs pendentes do orquestrador, mas opta por postergar a análise do PR de biometria do garantidor devido à alta demanda de trabalho ([01:30:50](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.f8cgbnng37nx)).

-----

**Consideração da Renda Confirmada para Precificação**: Vinicius Rodrigues aponta que os cálculos de pricing precisam obrigatoriamente utilizar a renda confirmada pela formalização, e não apenas a renda informada inicialmente ([01:32:45](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.gkzr2p4rrutc)). Marcelo Rodrigues (Marcelinho) questiona se não seria mais simples sobrescrever o campo original, mas Vinicius argumenta que manter campos separados preserva a referência histórica para auditorias e controle ([01:34:57](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.6op1ckid0e8c)). A equipe acerta a implementação de uma regra de precedência, priorizando a renda confirmada e recorrendo à informada caso necessário, visando corrigir um bug atual de precificação, com Marcelo se dispondo a auxiliar na implementação ([01:36:44](https://docs.google.com/document/d/1taYFnH2imMQhBM-oU4QpUh8Ik_3Uyuge5hp-G5Rws3o/edit?ouid=108913238464406425154#heading=h.t99c4dwda0yo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=E1P4wNfrvPj9B8wtVzNHDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 23, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:01:21**

  

**Vinicius Rodrigues:** Boa tarde, Mari.

**Mariana Munari:** Eu

**Vinicius Rodrigues:** Mara, você conseguiu olhar os perrs do Luiz?

**Mariana Munari:** olhei alguns, só que eu vou mandar mensagem para ele. Tem algumas tarefas lá, tipo, tem a primeira tá parada. Eu acho que não me lembro se tem com a tarefa de vocês que é a edição do endereço.

**Vinicius Rodrigues:** Boa.

**Mariana Munari:** Ela tá flag. Aí eu fui almoçar, ia mandar mensagem para ele para perguntar se falta mais alguma coisa também, tipo se seria só realmente aprovar os PRS ou não.

**Vinicius Rodrigues:** Boa. Não, beleza. É, acho que não tem bloco algum, hein? É, já era. Deixa eu lembrar. É, a gente não tem bloco. Acho que a gente definiu quais campos devem ser editáveis.

**Mariana Munari:** Mhm.

**Vinicius Rodrigues:** Eh, acho que a única coisa que tinha para fazer, mas acho que isso não entra como bloco, era garantir de que a edição acontecesse sempre no drawer lateral, mas eu não sei se isso já tá, se ele já fez dessa forma ou se ele deixou para depois, mas o que a gente precisa agora é só do campo editável, seja ele da forma que tiver, sabe?

  
  

### **00:02:46**

  

**Mariana Munari:** Sim, eu vou confirmar com ele. Já tô mandando mensagem aí. Qual coisa eu te eu te falo.

**Vinicius Rodrigues:** Beleza, pode falar sim. Valeu, Boa tarde, Erica. M.

**Erika Miwa Takahama:** A gente tinha assunto para hoje, para refinar.

**Vinicius Rodrigues:** Temos, tô, acho que o pessoal deve, acho que o pessoal tá na call e Factory, mas deve tá chegando.

**Erika Miwa Takahama:** Não entendi.

**Vinicius Rodrigues:** A gente tem que finalizar tanto a parte de adição de renda e falar mais sobre o F divergente, tá bem confuso.

**Erika Miwa Takahama:** Tá beleza. Boa. É, eu tava vendo aqui o invite. O, além da gente, quem aceitou foi Marcelinho e a Tati.

**Vinicius Rodrigues:** Isso. Ah, o Renan não.

**Erika Miwa Takahama:** Ele não respondeu.

**Vinicius Rodrigues:** Boa. Deixa eu dar um ping neles aqui.

**Renan Santos:** Tá, ó. Primeiro dia de volta das férias já tô atrasando paraas agenda, já tá tudo normal.

**Vinicius Rodrigues:** Uhum. Vou fingir que eu não vi, hein.

**Marcelo Rodrigues (Marcelinho):** SP Так.

  
  

### **00:08:16**

  

**Renan Santos:** Esse não é o novo normal. Achei que é acabou passando um pouco ali

**Vinicius Rodrigues:** Ha.

**Renan Santos:** que a gente estava falando um tema que ninguém lembrava. Ninguém tinha lembrança do contexto, que que a gente decidiu lá atrás. Ainda bem que a galera achou os links ali, a gente se resolveu, mas acabamos perdendo um tempinho.

**Vinicius Rodrigues:** Querem começar a falar, querem terminar de falar de renda ou vamos falar de divergente?

**Renan Santos:** Eh, vamos focar no que a gente tá mais com prioridade agora. Eh, eu não sei se os dois estão igual, porque a gente falou dos dois na dele, né? Mas acho que o que tava mais na dúvida era divergente ali, né? Por enquanto.

**Vinicius Rodrigues:** É, renda é a prioridade de em relação à edição, né? Eh, o F divergente é porque o pessoal do do tem do do precisa da da da funcionalidade eh funcionando.

**Renan Santos:** Tá. A aquele aquele fluxo que o Ronaldo mostrou mais cedo, você tem o link fácil que é o da renda aquele, né?

**Vinicius Rodrigues:** Tenho, eu tenho uma versão, uma outra versão aqui que eu acho que pode ajudar com mais detalhes e fica mais claro do que a gente vai fazer.

  
  

### **00:09:35**

  

**Vinicius Rodrigues:** Então esse aqui é o fluxo que a gente tem hoje até chegar em renda. Então AC proposal pleno abre para depois do proposal pleno abre em paralelo proposal choice e aí já vem paraa análise de extensão de renda. Se for rejeitado, coleta análise automática do comprovante, que hoje sempre responde Grayzone. E aí quando responde Greyzone, cai para análise de renda no backofice. Backoffice se aprovar fechou renda, renda aprovada, mas eles podem penciar. Primeiro penciamento vai pro cliente, segundo segundo penciamento em diante a gente abre uma tesque pro comercial. Então o cliente deixa de fazer os anexos. Nossa,

**Renan Santos:** Isso,

**Vinicius Rodrigues:** que não,

**Renan Santos:** isso tudo tá implementado já, né,

**Vinicius Rodrigues:** isso é o fluxo padrão hoje de renda.

**Renan Santos:** atual. Beleza, fechou.

**Vinicius Rodrigues:** Isso o nosso que a gente combinou é que a gente vai depois que aprovar a análise de renda identificar se tem um dado de alter se o dado de renda foi alterado. Se foi alterado, a gente vai abrir uma cadeia aqui que passa pela pela AC, credit limites, mesa de crédito, proposal plame e por fim a gente abre novamente proposal choice pro cliente.

  
  

### **00:10:42**

  

**Vinicius Rodrigues:** Beleza? que eu eu fui falar com a Júlia porque eu fiquei na dúvida de como que eles usam o campo. Cadê? Deixa eu até mostrar para vocês a tela.

**Renan Santos:** Renda confirmada.

**Vinicius Rodrigues:** A renda confirmada. Exato. Então é esse aqui. Eh, então na análise de renda, eles têm acesso aqui no resumo da proposta, cadê? A renda que o cliente forneceu, que é essa aqui, renda mensal. E aí eles podem alterar essa renda. Eh, na verdade não alterar, né? Eles definem outra renda que a renda confirmada. Hoje renda confirmada a gente não usa para nada. Confirmei com a Júlia que ela e essa essa é a renda que deveria ser usada na precificação, tá? Eh, na chamada para pricing. E aí tem um detalhe, renda confirmada, eles sempre alteram, eles sempre eh mudam para baixo. Vamos supor que o cliente diz que ganha 10, mas ele mais nos comprovantes mostra que ele ganha 14. ganha 12, 14 ficou muito fora. Ganha 12, eles ainda mantém 10.000.

  
  

### **00:11:47**

  

**Vinicius Rodrigues:** Agora, se o cliente falou que ganha 10, mas conseguiu comprar só sete, aí eles alteram a renda confirmada para 7.000. Então é sempre para baixo. Eh, a gente tem que lembrar desse detalhe. M. Outro ponto, essa renda aqui, eles eh eles sempre vão clicar em salvar, tá? Vem vem pré-preenchido com a renda do cliente ou a renda informada e ele sempre clica em salvar. Então esse p\*\*\*, perdi aqui meu Então esse, essa verificação que a gente faz aqui para entender se a renda foi alterada, ela sempre vai acontecer se a gente for se basear na renda confirmada, né, que é a renda que eles alteram. Então, toda, então, em todo o cenário vai ter essa atualização, mesmo quando a renda é eh é equivalente ao que o cliente informou. Aí, que que a gente vai ter que fazer? A gente teria que fazer um depara da informação, que é, pô, alterou a eh teve edição de de renda confirmada, mas a renda bate com a do cliente que o cliente formou. Se bate, a gente é como se a gente é como se não tivesse feito nada.

  
  

### **00:12:56**

  

**Vinicius Rodrigues:** Mas se for diferente, aí a gente tem que abrir essa cadeia aqui, porque tem que fazer toda a AC e reprficação baseada nessa nova renda. Qual que é o problema? A gente não tem um lugar exato para poder fazer esse essa comparação da renda informada versus renda confirmada, porque hoje o alquestrador ele só recebe um sinalzinho dizendo, ó, editado, editado. Quer dizer, a gente não tem um um a gente teria que levar por fronte essa essa checagem de que a renda foi alterada e difere do que o cliente informou. Beleza? Então, temos esse detalhe extra aí que a gente vai ter que levar pro fronte. Então, eh, aí não vai, a gente não precisa habilitar um novo campo para edição. O campo já é editável. O que a gente tem que fazer aqui é só é só é só ser verificação para comparar esse valor com o valor que o cliente informa. Ah, beleza. Alguma dúvida quanto a isso? Alguma ressalva? Ficou claro para todos? Se faz sentido também.

  
  

### **00:13:58**

  

**Renan Santos:** Eu respondi com meu silêncio para ela, mas agora eu fiz um belezinho ali que eu vi que você esperou. Tá tudo tudo OK, faz tudo sentido, cara.

**Vinicius Rodrigues:** Tá beleza, cara. Fechou. Então

**Renan Santos:** Aí a gente fechou a questão do proposal choice. Eh, não tinha ficado uma dúvida na dele sobre usar o choice ou não? Não lembro agora. Ou era,

**Vinicius Rodrigues:** se eh misturou os assuntos,

**Renan Santos:** ou era por causa do F lá que a gente control.

**Vinicius Rodrigues:** mas acho que paraa renda a gente entendeu que o melhor cenário é abrir pro cliente escolher a oferta de novo

**Renan Santos:** Perfeito.

**Vinicius Rodrigues:** da E aqui a gente assume que eh vai ser uma renda menor, então então ele já vai ele vai ter um valor menor liberado, né? Por isso que talvez é interessante ele.

**Renan Santos:** Mas se for, se for, existe o cenário para mais também, cara. Não, não esse, mas existe o cenário de da pessoa,

**Vinicius Rodrigues:** Isso,

**Renan Santos:** ah, eu tenho um outro comprovante de renda, eu tenho uma outra renda, eu quero somar, enfim, eles também podem ir para mais, talvez não seja comum,

  
  

### **00:14:57**

  

**Vinicius Rodrigues:** perfeito.

**Renan Santos:** mas pode acontecer. Yeah.

**Vinicius Rodrigues:** Perfeito. Isso pode acontecer sim, mas aí vai ser uma edição feita antes, que é feita pelo comercial, porque é é o que vai abrir a cadeia. A aqui inclui a coleta, a isenção e a e a coleta.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Aqui não tem coleta,

**Renan Santos:** entendi. Tá, entendi.

**Vinicius Rodrigues:** mas bom ponto tem de fato tem esse cenário também de o cliente conseguir fornecer uma renda

**Renan Santos:** Isso é, eu eu trouxe mais,

**Vinicius Rodrigues:** maior.

**Renan Santos:** eu trouxe esse ponto mais porque eu eu não focaria nisso, tá? se se é menor, se é maior, se não é, só no igual.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Se não for igual,

**Vinicius Rodrigues:** É indiferente.

**Renan Santos:** a gente roda tudo que tem que rodar, independente de ser mais ou menos,

**Vinicius Rodrigues:** É perfeito.

**Renan Santos:** para não precisar ter essa regrinha adicional, né?

**Vinicius Rodrigues:** Fechou. Bele, acho que renda é isso. Então,

**Renan Santos:** Boa.

**Vinicius Rodrigues:** já vou dar início aqui a a ao refinamento.

  
  

### **00:15:39**

  

**Renan Santos:** Perfeito.

**Erika Miwa Takahama:** Eh, você comentar um ponto só que me surge uma dúvida. A questão de eh toda vez o cliente vai passar pela escor da proposta. Acho que vocês discutiram na dele ou não tava. Eh,

**Vinicius Rodrigues:** Uhum.

**Erika Miwa Takahama:** todas todos esses casos aqui que tiver uma diferença, então o cliente vai voltar pro step de etapa da escolha. Eh, eu vendo assim, se tiver o consultor tudo bem, não parece ter um problema, mas se ele não tiver um consultor me parece meio estranho, né? que a gente não vai avisar nada ele.

**Vinicius Rodrigues:** Então, eh, bom, exatamente isso. Eh, na verdade, o que que a gente, que que a gente imaginava na a princípio? Se eh se esse cliente estiver sendo atendido por um consultor comercial, o consultor comercial vai eh a nossa ideia era que o consultor comercial alterasse a oferta pelo cliente e só e aí e o cliente não veria a tela de oferta de novo. E aí e aí toda a a decisão de qual oferta escolher seria no contato comercial entre cliente e consultor, porque o consultor tem acesso à calculadora.

  
  

### **00:16:45**

  

**Vinicius Rodrigues:** Nesse cenário aqui, a gente não tem o papel do consultor comercial, potencialmente não tem o papel do consultor comercial, tá? Porque esse lead pode ter chegado aqui via self servicing. E aí que a gente aí que vê o problema, pô, ele tem que alterar renda, como que a gente vai fazer isso? Ou aí a gente teve teve algumas alternativas que é mando pro comercial de novo e aí aí fica similar ao que eu comentei aqui agora que é deixar o comercial alterar a a proposta negociar com o cliente ou abre a tela para ele e aí ele vai ter que escolher de novo. Agora que a Érica falou é é meio é meio abrupto mesmo, né? Tipo, ele acabou de escolher a, ele acabou de escolher a oferta porque vai ser literalmente isso. Ele escolhe a oferta, passa, passa um tempo depois, a tela de oferta abre de novo com um valor menor e aí a gente não tem nenhum COP, não tem nenhuma informação que justifique aquela tela de oferta ter sido reaberta.

**Erika Miwa Takahama:** É, então eu acho que a gente tem que pensar um pouco se vai ter comunicação, se a gente vai ter alguma explicação no topo, porque eu não lembro, né?

  
  

### **00:17:47**

  

**Erika Miwa Takahama:** Esse aí não é um é um refluxo. Eu não sei nem se é um refluxo, né? E a gente consegue dar aquela mensagenzinha lá de alguma coisa precisa ser consertada, né? ou se é uma coisa também opcional. pode passar batido. Eh, não sei. Acho que eu não sei.

**Vinicius Rodrigues:** Sì.

**Erika Miwa Takahama:** Tô um pouco em dúvida.

**Renan Santos:** Ó, é, a ideia original até era deixar e seguir até a revisão, tá? Só que como a precificação muda, a gente tem que obrigatoriamente selecionar uma nova oferta para ele. A gente consegue fazer isso de forma automática em alguns casos.

**Erika Miwa Takahama:** M.

**Renan Santos:** Eh, em outros é um pouco problemático porque a gente tem que trocar a oferta literalmente. Então, se ele escolheu 60 em um valor específico,

**Erika Miwa Takahama:** Угу.

**Renan Santos:** pode ser que aquele 60 não esteja disponível mais. Aí ou tenho que baixar a parcela ou tenho que baixar o valor. Então eu vou acabar mudando sem o usuário saber de qualquer forma, que também é ruim para ele.

  
  

### **00:18:38**

  

**Renan Santos:** Eu preciso que seja selecionada uma nova oferta. Aí eu entendo o ponto que você trouxe que o ideal é que passasse pelo comercial. A gente até pode, esse cenário aqui, o que não necessariamente o comercial tá atuando, né? A gente pode ver talvez algum ponto ali de no meio do entre proposal plan e proposal choice ali ou até não lá no fundar, né? Tem que pelo menos ter passado pela mesa de crédito já depois da mesa de crédito, professor pleno ter concluído, a gente jogar pra fila do comercial. Só que eu vou jogar pra fila do comercial com proposal choice aberto, pavil, que o usuário pode acabar vendo antes do comercial chegar nele, sabe? ou comercial para ligar pro cliente no atelê.

**Erika Miwa Takahama:** Só que só que o que me preocupa é o que que ele vai ver realmente na

**Renan Santos:** Tem vários cenários, né?

**Erika Miwa Takahama:** hub, porque não não é um refluxo, né, tecnicamente. Então, a gente não tem uma mensagem ali falando para ele, ai, a gente encontrou uma nova condição, você tem que escolher aqui.

  
  

### **00:19:27**

  

**Renan Santos:** Bom ponto. Não é não é necessariamente refluxo. A gente poderia transformar aí, Marcelinho, talvez possa me confirmar ali que a gente não tem ainda hoje refluxo. A gente tem refluxo vai pro cliente, né? Mas se eu transformasse lá análise de renda, que a gente falou disso, né? a gente tava falando de aprovar e não de marcar como como refluxo. Se aprovar, um orquestrador hoje não entenderia que existe um refluxo, mesmo que eu marque um talvez seja algo que dê para mudar, tá? Ou a gente volta pra ideia do penciar ao invés de aprovar. Aí tem que entender sócio perenciar o que que acontece na frente lá depois se eu preciso rodar de novo. Enfim, perfeto, né?

**Marcelo Rodrigues (Marcelinho):** Mas oencial é só em atividade de backofice, né?

**Renan Santos:** Isso. Tô falando do análise de renda lá em cima. Be,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** eles ele poderia ser foi até o Ronaldo falou mais cedo,

**Marcelo Rodrigues (Marcelinho):** tá,

**Renan Santos:** né? Ao invés de aprovar ele ser uma pendência.

  
  

### **00:20:19**

  

**Marcelo Rodrigues (Marcelinho):** é verdade.

**Renan Santos:** Resolveria parcialmente o que a Érica trouxe. Eu falo parcialmente porque hoje é direto,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** né? Hoje eu faço uma pendência e já abro na sequência uma tarefa pro customer. Aqui eu tô falando de uma tarefa customer que vai surgir lá depois de vários, sabe?

**Marcelo Rodrigues (Marcelinho):** Sim. Não, um ponto só que eu ia ressaltar é que assim, a gente precisa fazer essa confirmação de novo, Érica, porque na hora que gera o contrato a gente não consegue cancelar. Então, se chegar lá na frente e aí o cliente, putz, tô lendo o contrato, tá diferente, aí é pior, a gente vai descartar o lead. Acho que é só esse ponto também que é o agravante,

**Erika Miwa Takahama:** Concord. Tá.

**Marcelo Rodrigues (Marcelinho):** mas realmente tem que colocar, a gente precisa ver alguma forma de avisar o cliente que Algo mudou, né, na análise. Aí mudou a condição.

**Vinicius Rodrigues:** Aí vocês não acham que é mais, acho que eu falei isso mais cedo, não é mais barato derivar isso pro consultor comercial em vez de abrir uma tesque pro cliente, porque o comercial é nosso canal de é é um é um canal de comunicação com cliente, né, para explicar o que aconteceu e e explicar porque que vai ter que alterar a oferta, porque ele não conseguiu comprovar aquela renda.

  
  

### **00:21:28**

  

**Vinicius Rodrigues:** Acho que a gente até consegue fazer todo esse cópia, essa explicação via o title ali que, né, do refluxo, só que vai dar um pouquinho mais de trabalho, né, porque mudaria tudo, tipo, a gente não seria não, a gente não trataria mais como approvia que ser pendenciamento, como o Renan comentou aí.

**Renan Santos:** É sobre isso, eu acho que Davini, daria, tá? Eh, mas qual que é o ponto aqui? Aqui é o caso perfeito da decisão assistida.

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Era criar uma tarefa de decisão assistida, ia atender só para fazer a alteração da oferta, para falar com o cliente sobre alteração da oferta. Só que a gente tava caminhando paraa carterização em ter só carterização sem decisão assistida. Eh, e nesse caso a gente tá criando uma nova necessidade de decisão assistida, tá? Então, acho que é mais só para ter esse alinhamento. A gente ainda quer que o comercial atenda tarefas de decisão assistida? Se sim, para mim é perfeito. A gente tira o proposal choice ali e coloca uma sales contact lá, né?

  
  

### **00:22:23**

  

**Renan Santos:** Aí só tem que tentar como que eu deixo claro na tarefa do salta que a tarefa que ele tem que fazer é alterar a oferta, porque hoje ela é genérica. Ele não tem, não tem como ele saber,

**Vinicius Rodrigues:** Sì.

**Renan Santos:** né? talvez colocar uma nota, alguma coisa, nota automática, enfim, a gente tem que pensar ali o que que deria para fazer.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Eh, aí funciona. Se a gente tiver por um caminho que eu não quero decisão assistida pro comercial, porque, sei lá, eles vão olhar só um uma tela e não vou mais olhar duas, eu não quero que eles fiqu olhando lá, aí a gente tem um problema aqui que é a questão do customer, que a gente resolve, né, os o comercial saber que tem uma pendência ali daquele cliente com aquela aba de tarefas nossa, aquela aba de tarefas é baseada em tarefas customer, né? Então acho que é muito mais essa definição. O que que a gente quer daqui paraa frente para poder escolher aquilo?

**Vinicius Rodrigues:** Mas deixa eu só reagir esse ponto.

  
  

### **00:23:07**

  

**Vinicius Rodrigues:** Eh, o lance é, a gente quer que um consultor olhe para esse cliente. A única forma da gente fazer isso hoje é a gente não consegue eh forçar esse contato. Hoje ele só acontece hoje hoje a carterização só acontece via transbordo.

**Renan Santos:** carterização hoje só via transbordo a gente consegue fazer a carterização. Só que se eu fizer uma carterização, eu tenho dois problemas. Eh,

**Vinicius Rodrigues:** Não com atterização,

**Renan Santos:** ele não gera isso,

**Vinicius Rodrigues:** né? Bota jogar na fila, na verdade, né? Jogar paraa fila.

**Renan Santos:** mas é,

**Vinicius Rodrigues:** Aham.

**Renan Santos:** vou jogar numa fila de carterização.

**Vinicius Rodrigues:** Isso. Ah, beleza.

**Renan Santos:** Aí eu tenho dois problemas.

**Vinicius Rodrigues:** Aham.

**Renan Santos:** O orquestrador não sabe que eu tô aguardando algo ser feito. Então vamos dizer que eu vou no proposal plan e não tenho proposal choice.

**Vinicius Rodrigues:** Tá.

**Renan Santos:** O fluxo poderia seguir até o final e vai tá errado porque eu vou estar com uma oferta que não faz sentido mais lá. Eu preciso ter uma reseleção, preciso remover, enfim.

  
  

### **00:23:54**

  

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Então tem esse problema. E o segundo problema é que o comercial não vai saber. Por que que aquele lead, qual que é a pendência daquele lead? Ele vai tratar aquele lead como um lead, tipo, pense assim, ó, ele vai acessar o backoffice desse lead, vamos dizer que esse lead personalizou tudo que ele tinha que fazer além do do cenário de que ele foi penciado aqui, né? E rolou isso aqui. O comercial vai chegar lá e não vai saber que teve uma troca de oferta e teve uma troca de renda com repricação. Não que ele não saiba, pode ver no histórico, né? Mas não sabe com clareza.

**Vinicius Rodrigues:** Sì.

**Renan Santos:** Então pode ser que ele trate o lead da mesma forma. Ele siga com o lead com oferta errada. Ja.

**Vinicius Rodrigues:** Boa. Não faz sentido. E aí a outra alternativa é hoje, hoje o pessoal lá aqui, na verdade aqui, ó, e hoje eles já abrem tesque de coleta pro pro comercial. A gente não poderia fazer o mesmo paraa escolha de proposta.

  
  

### **00:24:45**

  

**Vinicius Rodrigues:** E aqui acredito que já deve ter, acho que quando a gente abre uma tesque dessa pro comercial, isso já deve forçar uma carteirização, né?

**Renan Santos:** É, hoje eu não sei como é que tá esse fluxo, cara.

**Vinicius Rodrigues:** É,

**Renan Santos:** se ele tá carterizando ou se ele tá gerando tarefa.

**Vinicius Rodrigues:** é bom ponto. Foi feito enquanto estava de férias, mas hoje quando atinge esse limite de pendenciamento, eles derivam pro comercial. E eu aqui eu acho que é é a nossa nossa nossa nossa alternativa.

**Marcelo Rodrigues (Marcelinho):** Tā.

**Vinicius Rodrigues:** Acho que hoje ele já ele já deve ter uma estrutura em que através de uma tesque já tem a carterização por trás. Já tem caracterização não, né? Já já leva esse lídead pra fila do comercial. E aí se, mas se funcionar assim, talvez a gente consiga ter criar uma tesque só pro comercial eh negociar a oferta com com o cliente nesse nessa nessa cadeia aqui de de edição. Aí aí responde eh resolve o gap que tu comentou, né, que é o comercial receber um lead e não saber o que não saber o que tratar com ele.

  
  

### **00:25:43**

  

**Vinicius Rodrigues:** Como vai ser uma tes que dedicada a a oferta, ele vai ele ele vai ter um contexto ali de que se caiu para ele é porque tem que renegociar a oferta com o cliente, né?

**Renan Santos:** Boa. Se nesse fluxo a gente tá caracterizando, faz sentido o que vocês falaram. O mesmo consultor teoricamente vai atender esse lead. ele saberia, vamos dizer assim,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** que o ID passou por esse processo e precisa reprficar. Se tiver como decisão assistida, se a gente tiver gerando uma tarefa sal contact e alguém atende lá e conclui ela, aí não necessariamente vai ser o mesmo consultor que vai atender na segunda rodada.

**Vinicius Rodrigues:** Boa. É, eu acho aqui não tem relação com seus contact não, tá? Eles criaram um step dedicada para isso. Então, tem uma step dedicada paraa renda, tem um step dedicada para residência, que é quando ultrapassa o limite de pendenciamento e eles derivam pro comercial. Foi feito.

**Renan Santos:** que é uma steping customer

**Vinicius Rodrigues:** É uma, é, ficou um misto, né? Ô, Marcelinho me relembra, é um step custom, mas que quem atende é o é o comercial.

  
  

### **00:26:45**

  

**Marcelo Rodrigues (Marcelinho):** Pilo.

**Renan Santos:** isso. Mas tá certo. Você é essa a ideia mesmo, o comercial atender step customer mesmo que o cliente não veja step, né?

**Vinicius Rodrigues:** Boa. Mas eu vou procurar entender se tem esse se essa tese que já automaticamente traz essa carterização, tá?

**Marcelo Rodrigues (Marcelinho):** É só, só que assim, só um ponto sobre isso. Eu acho que a gente fez isso daí para ter a solução rápida, tá? Não acho que seja ideal. Não faz sentido ter um step só para derivar para um canal específico, tá? Eu acho que aqui a gente tinha que fazer essa divisão de outra forma, mas para ser rápido a gente jogou step, tá?

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Só esse ponto de vista, porque assim, o workflow, quando a gente pensa ali no, ele é agnóstico, a ponto de entrada, é o que que eu tenho que fazer como próxima atividade. Ele não, a gente tá meio que forçando uma experiência através do workflow, entendeu? Não é por isso que eu acho que não é o ideal.

  
  

### **00:27:38**

  

**Renan Santos:** Boa. Só para Ah, desculpa, Erika, vai, vai você primeiro ali que eu tô tô fazendo muita pergunta porque eu não sei o que que foi feito nos últimos aqui, mas depois eu pergunte,

**Erika Miwa Takahama:** É, na verdade é sobre isso, mas só uma outra dúvida que eu tive, porque se a gente derivar pro consultor, o que que o cliente consegue ver ainda na esteira? Ele não vai ver mais nada na hub.

**Vinicius Rodrigues:** consegue.

**Erika Miwa Takahama:** Eu não sei também como isso foi definido na nas outras tarefas.

**Vinicius Rodrigues:** Uhum. Boa isso.

**Renan Santos:** tá? Eh, tem steps que a gente mapeia telas pro cliente. Então, nesse caso da oferta que a gente tá falando, se o cliente acessar a hub vai tá lá, vai ter oferta. Tem steps que a gente não mapeia a tela pro cliente, steps customer que a gente não mapeia a tela. As do garantidor que a gente tava fazendo, por exemplo, são steps customer que o cliente nunca vai ver.

**Vinicius Rodrigues:** M.

**Erika Miwa Takahama:** Mas,

**Renan Santos:** É só o comercial que atende.

  
  

### **00:28:27**

  

**Erika Miwa Takahama:** mas aí nesse caso, então se a gente for colocar pro comercial, a gente ainda vai ter que fazer algum ajuste ali na hubir alguma coisa. Então o esforço já vai tá aí, né?

**Renan Santos:** É, aconteceria isso, tá? usuário poderia ver a tela de oferta na na solução que o Vini comentou ali, que eu na verdade não não entendi completamente, pelo que eu tô vendo aqui no mapeamento, a gente já tem a tarefa que é, por exemplo, residence proof e collection, é que é de não, deixa eu pegar o de renda aqui que acho que também tem aqui, ó, proof collecting custom, essa que a gente já tem que é dele subiu o documento.

**Vinicius Rodrigues:** É isso.

**Renan Santos:** Aí tem um automático validation e tem o backofice, que você tá mostrando. Tem um comentário do Kauan aqui que é para adicionar, eu acho que foi colocado em produção, mas não tá na listagem ainda, que é isso aqui, encamblectofice. Isso que vocês estão falando que é step nova, né?

**Vinicius Rodrigues:** Isso é step nova já tá em produção, tá?

  
  

### **00:29:20**

  

**Vinicius Rodrigues:** Isso já tá.

**Renan Santos:** Tá beleza?

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** E aqui e esse Incame Proof Collection backoffice ele gera uma tarefa de decisão assistida que é o comercial que tem,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** certo?

**Vinicius Rodrigues:** é uma tarefa de desão assistida.

**Renan Santos:** Todo backoffice vai gerar uma tarefa de assistida,

**Vinicius Rodrigues:** Ah, é uma tesque do tipo backoffice.

**Renan Santos:** não é a carterização.

**Vinicius Rodrigues:** Você chegou confirmar aí se se o backofice não tá só no nome?

**Renan Santos:** Não, não, não confirmei. Tá só na sugestão que o Colocou aqui, tá? Não sei se foi pro código ou não.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Ele deixou um tipo um comentário. Ah, um comentário em cima lá do desses aí, ó. Esse é onde eu tô verdinho. Onde tá verdinho? Não, desculpa. Onde tá verdinho? Yeah. 22,

**Vinicius Rodrigues:** A linha 22 aqui.

**Renan Santos:** ó, ele deixou esse comentário em cima ali, ó. Eh, adicionar encamb collection. Eu tô achando que ele não tem acesso de edição aqui, cara.

  
  

### **00:30:09**

  

**Renan Santos:** a planilha pode ser isso. A gente tinha restringido, né, só pro nosso time. Então, por isso que eu tô deduzindo que ele criou uma defice, se for de precofice, é uma decisão assistida, ele gera uma análise, tem que concluir análise de padrão.

**Vinicius Rodrigues:** Ага.

**Renan Santos:** Aí talvez tenha sido criado até a questão das motivos de pendência, porque ele pode ser pendiciado, enfim, todo todo o processo lá, tá? Nesse caso, não necessariamente envolve carterização, tá? Aí o que eu falei, pode ser que um um consultor atenda aqui e outro atenda depois. Aí não, ele não vai ter esse histórico completo.

**Vinicius Rodrigues:** Boa. É esse aqui. Tá boa.

**Marcelo Rodrigues (Marcelinho):** Tem certeza?

**Vinicius Rodrigues:** Nossa,

**Marcelo Rodrigues (Marcelinho):** Eu não lembro se tá definido como,

**Vinicius Rodrigues:** é esse aqui,

**Marcelo Rodrigues (Marcelinho):** eu acho que eu acho que atendimento era customer,

**Vinicius Rodrigues:** ó. É, qual que é?

**Marcelo Rodrigues (Marcelinho):** não era?

**Vinicius Rodrigues:** É, também tô achando que é esse aqui que na ó,

**Renan Santos:** Deixa eu dar uma olhada no

  
  

### **00:30:58**

  

**Vinicius Rodrigues:** quando o consultor edita endereço solicitante. Ah, não, esse aqui é é que a gente criou.

**Marcelo Rodrigues (Marcelinho):** Acho que é mais pro final, não é? Da esteira

**Vinicius Rodrigues:** Ó, mas tem que ser de residência, por exemplo, ó.

**Marcelo Rodrigues (Marcelinho):** a residência,

**Vinicius Rodrigues:** Residência,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** residência ou renda. Ó, residência. A gente tem o collecting custom,

**Marcelo Rodrigues (Marcelinho):** Eu

**Vinicius Rodrigues:** beleza? É o cliente, a validação automática, tarefa de backoffice e a nossa. Acho que o Acho que na verdade ele não adicionou aqui na planilha ainda.

**Renan Santos:** Ah, cara,

**Vinicius Rodrigues:** É.

**Renan Santos:** ó, o Marcelinho deixou uma mensagem no Slack aqui. E ó, Cloud, a pedido do Marcelinho. Adicionei a página do de Step explicando paliativo do step. Acho que foi criado com o nome backoffice, mas o type lá na step tá customer, Marcelinho.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** É por isso,

**Vinicius Rodrigues:** pode crer. Então é isso.

**Marcelo Rodrigues (Marcelinho):** lembro que tinha alguma coisa Nesse sentido,

**Renan Santos:** tá?

  
  

### **00:31:47**

  

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Não é por isso.

**Vinicius Rodrigues:** Então é isso.

**Renan Santos:** Então, é que não foi criado aqui, mas eu vou criar agora então para não ficar, para não confundir esse comentário.

**Marcelo Rodrigues (Marcelinho):** boa.

**Renan Santos:** Deixa eu adicionar uma L aqui em cima. que é

**Marcelo Rodrigues (Marcelinho):** É, não sei se vocês vem sentido de abrir isso paraa edição, que eu ve acho que meio que a gente perde o controle.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** não não abrir predição, mas aí que dá já foi editado do código, ele só tava refletindo aqui,

**Marcelo Rodrigues (Marcelinho):** É, então

**Renan Santos:** tipo, editar aqui, se a gente permite no código, não é aqui que vai segurar alguma regra, né?

**Vinicius Rodrigues:** Pô, mas confirmado, tá? É uma tesque que leva backofice no nome,

**Renan Santos:** Eu vou deixar um comentário aqui daí para

**Vinicius Rodrigues:** mas o seu execution type é de custom.

**Renan Santos:** ficar deixar uma nota do Betofice.

**Marcelo Rodrigues (Marcelinho):** eu não lembro porque não ficou customer mesmo. mesmo. Ela devia ser custom.

**Renan Santos:** É porque é o mesmo nome do customer lá.

  
  

### **00:32:41**

  

**Marcelo Rodrigues (Marcelinho):** Ah, é a mesmo,

**Renan Santos:** O customer é resof collection customer e ficou resof

**Marcelo Rodrigues (Marcelinho):** né? Ah, entendi.

**Renan Santos:** collection.

**Vinicius Rodrigues:** aqui, ó.

**Marcelo Rodrigues (Marcelinho):** Entendi. É verdade. É para a gambiarra mesmo. Foi como é gambiarra tudo valia.

**Renan Santos:** É isso aí.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Nesse caso, então,

**Vinicius Rodrigues:** Mas Угуm.

**Renan Santos:** eh, É o que acontece, tá? E essa tarefa não gera decisão assistida quando ela é criada. O usuário não vê, que daí acho que era dúvida da Érica ali. Usuário ele não ele não vê porque não tem tela mapeada para esse para essa step nova, né? O usuário não vê nada. Para esse caso aqui do Incambol Becost, tá? Eh, só que a gente de alguma forma deve estar fazendo, além de criar step, a gente deve estar colocando na carteira do consultor, porque senão o consultor também não ia saber disso aqui, tá? é bem provável que tá indo pra carteira dele em alguma outra parte do do fluxo que foi entregue ali.

  
  

### **00:33:33**

  

**Renan Santos:** Aí ter que entender como é que ficou, tá? Aí nesse caso,

**Vinicius Rodrigues:** Ja.

**Renan Santos:** sim, cara, uma vez que ele tá carterizado, deveria ser sempre o mesmo consultor atendendo, tá? E o consultor vai atendendo até o final. Só que ainda assim, pensa como é que era na esteira antiga, ia cair pro crédito, o crédito ia aprovar, ia mexer numa tarefa, alguma coisa lá, e aquilo ia chegar na fila do comercial de novo. Ele ia ver que trocou de status lá na naquela tela deles lá de carteira, né? Ele ia ver que aquele L trocou de status, ele ia saber de alguma forma que aquele L avançou para uma etapa diferente. Nesse caso aqui, ó, o comercial atendeu, tá na carteira dele lá, eh, rodou tudo isso aqui. Quando chegar ali no proposal choice, eu não tenho nada que avisa o comercial que isso aconteceu hoje. Não tem status na tela dele lá. Não foi feito isso, né, Erika, na A gente não mudou nada na tela do comercial lá de carteira da Nova.

  
  

### **00:34:26**

  

**Renan Santos:** Não muda, não muda ordem,

**Erika Miwa Takahama:** Não,

**Renan Santos:** não muda nada, né? ele ele que tem que ficar proativamente acompanhando,

**Erika Miwa Takahama:** não é exato.

**Renan Santos:** ver se trocou alguma coisa, né? Então é mais por isso, é uma experiência ruim nesse caso, pro consultor também, não só pro usuário ali. Então, o aí eu tô falando de não deixar o proposal choice, a gente pode tirar o proposal choice eh, que resolveria pro comercial, só que não resolveria pro pra orquestração, tá? Workflow ainda poderia chegar até o final, porque workflow não saberia que tá pendente uma escolha de oferta aqui. M.

**Vinicius Rodrigues:** Não, mas na verdade não vai chegar até o final, tá? Eh, por que não? Porque quando a gente identifica que tem edição, a gente abre essa cadeia aqui. A gente só vai pro pro estado logo antes do que o IC, que é quando a pasta tá completa, depois que essa cadeia forada. Então, e essa step aqui, ó, que a gente vai, que por enquanto tá do propol choice, é ela que vai segurar isso antes,

  
  

### **00:35:24**

  

**Renan Santos:** Isso.

**Vinicius Rodrigues:** antes de antes de da renda ser dada como finalizada. Por isso que a gente precisa, por isso que a gente precisa de um step aqui, tá? Não dá para não dá para deixar sem.

**Renan Santos:** Dá para deixar sem aí se a gente não for usado o customer,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** tem que criar uma nova,

**Vinicius Rodrigues:** Você fala criar uma nova pro comercial.

**Renan Santos:** uma nova step pro comercial, só que da gente tá praticamente criando uma categoria nova, cara, que é uma tarefa backoffice que não é backofice, é um execution type novo,

**Vinicius Rodrigues:** É que foi o que que foi o que aconteceu.

**Renan Santos:** né?

**Vinicius Rodrigues:** É, zoou zoou a parada.

**Renan Santos:** Isso.

**Vinicius Rodrigues:** É, cara, não tem. Tá? É, o problema é que Quais as alternativas que a gente tem aqui até agora? Essa que é estranha, que é uma tesque de uma tesque pro de pro para pro comercial escolher a oferta pelo cliente, na verdade negociar com o cliente. A outra solução era de abrir a tesque de proposal choice pro cliente, porém a gente a gente ainda não apiou a comunicação, né, para o cliente entender o que tá acontecendo.

  
  

### **00:36:26**

  

**Vinicius Rodrigues:** Não sei.

**Renan Santos:** Aí seria um proposal recho Choice e o recho e o cliente não vê,

**Vinicius Rodrigues:** Rohoice,

**Renan Santos:** né?

**Vinicius Rodrigues:** cara. Um red choice. Isso qual que seria a solução ideal? Às vezes a gente fica tanto preocupado em cortar caminho, né? Qual que seria a ideal aqui na opinião de vocês se a gente tivesse o tempo infinito?

**Renan Santos:** minha visão. Tá bom, ter filido foi muito, mas eu vou vou vou vou pegar se a gente tivesse tempo.

**Vinicius Rodrigues:** Não é não. Por absurdo. É. Vamos provar por absurda.

**Renan Santos:** Para mim acho que, cara, o ideal era o usuário saber que por conta da alteração de renda dele, a gente comprovou que a renda dele é menor do que a renda que ele que ele informou inicialmente. a gente confirmou que ele não tem menos valor para receber e dá opção para ele se ele quiser complementar essa renda com alguma outra renda dele que ele tem e se ele quiser aumentar de novo. Isso seria o ideal.

  
  

### **00:37:13**

  

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Então o cliente tem que saber que acho que é o que falou na tela seria igual o refluxo, né? Na tela eu mostrar pro cliente,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** ó, você tem que reselecionar uma oferta como pendência mesmo, cara. Deveria ser uma pendência, ó. Talvez a gente possa criar essa step de proposal choice como pendência aqui, porque eu consigo fazer isso. É basicamente botar um reason ID, né?

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Eu consigo colocar o R ID, só que daí o ponto é quanta informação eu poderia falar pro cliente, né? Eu não sei, porque hoje hoje é falado, hoje a gente explica pro cliente. Eu não sei se eu posso botar em tela que, tipo, a comprovante de renda dele, por causa do comprovante de renda, ele vai pegar menos valor, sabe? Não sei, se dá para fazer isso. Então, tem esse estudo para fazer eh eh mais entender o que que é viável, o que que faz mais sentido falar pro cliente. Tem algumas coisas pra gente avaliar.

**Erika Miwa Takahama:** Eh, eu concordo com essa visão.

  
  

### **00:38:04**

  

**Erika Miwa Takahama:** Eu acho que tem que ser isso mesmo. Só que eu até tava pensando aqui, ainda pensando no lado de backoffice, né, pro comercial, as pessoas, alguns desses casos que já estão com o consultor, o consultor também tem que ter essa possibilidade de fazer esse ajuste ele mesmo, assim. Então, eu vejo na na minha visão que deveria ser ou o cliente ou o backoffice mesmo,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** Mas hoje,

**Renan Santos:** Ele ele ele poderia ele poderia

**Erika Miwa Takahama:** tá? Ah, tá. Beleza.

**Vinicius Rodrigues:** ah, hoje por default tesques do cliente, o consultor pode fazer por ele, né?

**Renan Santos:** se o cliente tiver não todas, né? Mas a oferta é uma delas. Se o cliente, se ela tiver pending, ela fica aberta, vamos dizer assim, pro consultor alterá-la também.

**Vinicius Rodrigues:** Beleza? Então, nessa solução, a todo COP, toda a explicação ficaria aqui, né, nessa mensagem explicando que a renda, a renda foi alterada se você precisa escolher uma nova oferta. E aí a justificativa?

**Renan Santos:** Algo nessa ali.

  
  

### **00:38:53**

  

**Vinicius Rodrigues:** Não,

**Erika Miwa Takahama:** É, e também tem na própria hub, né? Um eh isso,

**Renan Santos:** Isso.

**Erika Miwa Takahama:** esse negócio a indo conversar

**Vinicius Rodrigues:** isso. Perfeito. É para ir para usar essa estrutura, como vocês falaram aí tem que usar o esquema de pendamento, porque a gente amarrou tudo isso dentro de um reason ID.

**Renan Santos:** Não, não necessariamente, cara. Para mostrar em tela aí é o que a gente quer que o orquestrador saiba e que a tela mostra, tá? Mas para mostrar em tela,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** você poderia criar aquele proposal choice lá embaixo com a criar step, né? Você vai criar uma step agora. Lembra quem cria step aí? é o próprio flow que tá criando essa step ali.

**Marcelo Rodrigues (Marcelinho):** Porque senador.

**Vinicius Rodrigues:** É, o V tá querendo aqui.

**Renan Santos:** Bom,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** então o orquestrador criaria essa step, só que daí regra de negócio que fica no orquestrador, ele criaria essa step com reason ID.

**Vinicius Rodrigues:** Ah.

**Renan Santos:** Se ele criar step com reason ID, na tela a gente mostra a informação que aquele resid tem cadastrado, né?

  
  

### **00:39:41**

  

**Renan Santos:** Então, se eu tiver um res ID lá de oferta,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** eh, recálculo de oferta por causa de, sei lá, de alteração de renda e o texto for específico, poderia ficar aqui já, tá? Não precisaria desse, não é obrigatório que role uma pendência para que isso aconteça, né? Você conseguiria fazer na mão aqui também,

**Vinicius Rodrigues:** Ah, tá. É aí.

**Renan Santos:** só que aí a gente quer que seja assim,

**Vinicius Rodrigues:** É sim.

**Renan Santos:** eu não tenho certeza.

**Marcelo Rodrigues (Marcelinho):** É, mas não é um problema tão grande, eu acho que porque assim, é uma informação que o orquestrador já tem, né?

**Renan Santos:** Sim,

**Marcelo Rodrigues (Marcelinho):** A única coisa é que ele ia ter o a gente já ter parametrizado,

**Renan Santos:** ele vai ter que conhecer o ele vai ter que conhecer o ID do reason que ele vai colocar.

**Marcelo Rodrigues (Marcelinho):** é o reason. Isso,

**Vinicius Rodrigues:** É, vai ter que conhecer.

**Marcelo Rodrigues (Marcelinho):** isso é o único ponto ali. Mas cara, dos problemas eu não vejo como problema de acupamento ou coisa assim.

  
  

### **00:40:26**

  

**Vinicius Rodrigues:** É, beleza. Tá. É de fato pendência pro pro

**Marcelo Rodrigues (Marcelinho):** Só que aí tem outro problema, né? O reason ID é o mesmo entre Stage e Prod. A gente consegue equalizar?

**Renan Santos:** Não deve ser.

**Vinicius Rodrigues:** Não consegue.

**Renan Santos:** Não é uma ideia diferente.

**Vinicius Rodrigues:** É auto gerado.

**Marcelo Rodrigues (Marcelinho):** Então essa é outra treta,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** porque aí como é que funciona?

**Vinicius Rodrigues:** mas é.

**Marcelo Rodrigues (Marcelinho):** Stage project.

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** Eu ten que ter if stage, if pro

**Vinicius Rodrigues:** É.

**Renan Santos:** Vai ter que ter um mappingzinho ali. Ele tem de onde consultar? Não tem onde de consultar porque não tem fluxo, não vai ter nada.

**Marcelo Rodrigues (Marcelinho):** e vai consultar por quê? Por nome do do motivo, descrição do motivo.

**Vinicius Rodrigues:** É, é, é cada, é porque cada, eh, teria que ser pelo title. A gente tem um title principal, né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Deixa eu ver se lembrar aqui,

**Renan Santos:** É, o nome é ruim, mas o title teoricamente, teoricamente ele não é ID único lá na base, né?

  
  

### **00:41:12**

  

**Vinicius Rodrigues:** cara.

**Renan Santos:** Eu eu posso ter mais de um,

**Marcelo Rodrigues (Marcelinho):** Eh

**Renan Santos:** cara. Eu posso ter mais de um,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** não dá.

**Vinicius Rodrigues:** tô na dúvida, hein? É, pode,

**Renan Santos:** Eu posso ter mais de um por produto e eu posso ter de um nos produtos se fortalefa diferente.

**Vinicius Rodrigues:** pode, porque é porque a gente tava essa porque a gente tava duplicando alguns porque cadastrava mais de uma vez.

**Renan Santos:** Sim, sim.

**Vinicius Rodrigues:** Então,

**Renan Santos:** É.

**Vinicius Rodrigues:** de fato aqui seria seria esse nome aqui,

**Renan Santos:** Não, não daria isso.

**Vinicius Rodrigues:** né?

**Renan Santos:** Com esse nome a gente conseguiria chegar lá no,

**Vinicius Rodrigues:** É iso aí.

**Renan Santos:** eu não sei se tem G por, tá? Mas era só criar se precisasse daí. Mas realmente não acho que é o ideal, tá?

**Vinicius Rodrigues:** É isso. É porque isso aqui ajuda o gap que o Marcelin comentou, né? Aí fica indiferente stage em prod. A gente vai consultar na base pelo nome e independente você tem stage a produção,

  
  

### **00:41:52**

  

**Renan Santos:** aqui.

**Vinicius Rodrigues:** ele vai chegar em algum reason ID. A gente não precisa saber o ID do ID previamente. A gente vai fazer essa consulta online. Boa.

**Renan Santos:** Eh,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** seguindo o exemplo lá da Iá, Marcelinho, que a gente vai fazer uma transcrição do que a IA retorna para poder gerar um motivo. A gente não fechou lá o escopo, tá? Mas tô pensando em pendência automática, nossas ideias lá que a gente tinha de pendência automática, que nunca a gente chegou perguntar nenhuma. Acho nesse caso o próprio sistema teria que fornecer pro orquestrador. É que daí é por análise, né? Outra outra pegada. A gente queria a gente queria uma análise,

**Marcelo Rodrigues (Marcelinho):** É outra coisa

**Renan Santos:** análise fecharia com uma pendência pendência com ID e ele pegaria, né?

**Marcelo Rodrigues (Marcelinho):** isso aí. Vira step lá e o step. Opa, é, tem o resid step.

**Renan Santos:** seria seria o paralelo aqui para ao invés de eu criar uma step de de cliente, criar uma nova step de backoffice, que aí é decisão assistida de comercial, né?

  
  

### **00:42:55**

  

**Renan Santos:** Não faz sentido eu criar uma step de poof para outro time, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Ali que teria um reason, né? Faz sentido.

**Marcelo Rodrigues (Marcelinho):** é que eu acho que o bicho tá pegando porque assim, a gente só falou de, ah, não, só vai terenciamento a partir de uma análise. Isso não é verdade. Acho que aqui que tá pegando.

**Renan Santos:** É,

**Vinicius Rodrigues:** pendência, mas naturalmente você só pendia análises, não pendenciaria o quê? Mais

**Marcelo Rodrigues (Marcelinho):** Nesse caso aí não é uma análise.

**Renan Santos:** comercial pode penciar por outros motivos também.

**Marcelo Rodrigues (Marcelinho):** Nesse caso é a gente assim indiretamente é verdade. Um bom ponto, ó, teve umenciamento lá de um reason. Ele não pode propagar o mesmo ID que ele recebeu lá na análise.

**Renan Santos:** poderia, mas ele ter que propagar por tudo ali, né?

**Marcelo Rodrigues (Marcelinho):** Não necessariamente,

**Renan Santos:** todas as steps na é não necessariamente. Sim, ele poderia lá na última pegar o lá do análise.

**Marcelo Rodrigues (Marcelinho):** é isso.

**Renan Santos:** Aí a gente volta a dizer que a análise vai ser uma pendência e veja uma aprovação.

  
  

### **00:43:49**

  

**Marcelo Rodrigues (Marcelinho):** Exato. É, é um bom ponto, viu, Vini? Porque é isso mesmo, é verdade. Foi, desmembrou de uma análise, a análise já penciou, ela já tem o reason lá chumbado. E aí, aí é um ponto que até falei com o time da EA, tá? Teve uma conversa até puxando um gancho. Teve tem um time da IA, o o de atendimento aí é atendimento, né, comercial. Eh, eles estavam lendo internal, external e comentário para falar com o cliente, para ir a conversar com o cliente. Cara, aí é aí zoado. Eu falei, cara, o ideal é internal, aliás, eh,

**Vinicius Rodrigues:** Externa

**Marcelo Rodrigues (Marcelinho):** external só. Aí é só ler external e ler o comentário, porque realmente o comentário vai dar o detalhe e não o internal.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Aí, putz, mas ó, não tem detalhe aqui. Eu falei, ó, então é um jeito que a gente vai ter que editar, entendeu? Mas eu acho que a gente precisa padronizar melhor isso.

  
  

### **00:44:48**

  

**Marcelo Rodrigues (Marcelinho):** O que que é internal, o que que é external? E cara, internal não propaga para ninguém, nem para IA, porque se ela deixa vazar essa parada é ruim.

**Vinicius Rodrigues:** Zoado isso aí, hein,

**Marcelo Rodrigues (Marcelinho):** e externo.

**Vinicius Rodrigues:** cara. M.

**Marcelo Rodrigues (Marcelinho):** A gente tem confiança total, que é o que a gente pode mostrar na tela.

**Renan Santos:** Bom, então, voltando aqui pra ideia, uma análise de renda ali em cima do backoffice viraria uma pendência invés de uma aprovação. Essa pendência teria o motivo dela ali que é renda alterada, alguma coisa assim, né?

**Vinicius Rodrigues:** Ah, pera. Como é que é?

**Renan Santos:** Esse análise de renda aí, esse backs,

**Vinicius Rodrigues:** Tá.

**Renan Santos:** ele teria uma uma seria uma pendência, uma aprovação. Então, onde tá ali saia reppendência reject.

**Vinicius Rodrigues:** E então, então, então o o analista vai pendenciar em vez de aprovar e e vai escolher aquela aquela opção

**Renan Santos:** vai periciar e vai de provar.

**Vinicius Rodrigues:** específica lá que que é referente a E aí a gente tem que alinhar alinhar isso com eles, né?

  
  

### **00:45:41**

  

**Renan Santos:** Sim, sim.

**Vinicius Rodrigues:** Que tá beleza.

**Renan Santos:** Eles teriam que escolher uma pendência de tipo, ah, por que que penciou? Porque a renda é de fé.

**Vinicius Rodrigues:** Tá beleza.

**Renan Santos:** É isso. Renda alterada,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** alguma coisa assim.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Vai ficar claro que a renda foi alterada.

**Marcelo Rodrigues (Marcelinho):** Isso é de fato uma pendência que o cliente vai ter que aceitar essa nova proposta.

**Renan Santos:** Isso aí a gente vai abrir todo o fluxo ali e lá na hora de criar o proposal choice a gente teria que pegar do histórico das análises, né? É porque você passou de falou de repassar em todos bercerinho, mas tem coisas que a gente vai fazer que nem a step, né? Tô na dúvida se aí o orquestrador vai ter essa inteligência de tipo já teria que ter inteligência de gravar, né? Também entre gravar e puxar é melhor puxar. Então, mas aí na hora de criar proposal choice, ele tem que saber quem foi o a tarefa de início para poder pegar esse reason lá, né?

  
  

### **00:46:28**

  

**Vinicius Rodrigues:** Não, na verdade, na verdade, na verdade é o contrário, né? Eu só eh dentre todos osciamentos que pode ter na análise de renda, apenas o que se refere a recalcular a oferta é o que tga essa cadeia aqui. Então, a primeira coisa que eu faço quando recebociamento é olhar pro pro ID. Se for o isand que eu tô esperando, que é o que a gente vai criar, aí abre essa cadeia que passa pela C e chega até a a escola de propósito.

**Renan Santos:** Mas eu ainda precisaria do ID lá,

**Vinicius Rodrigues:** Ah, desculpa, Renan, você fala propagar, né?

**Marcelo Rodrigues (Marcelinho):** поя

**Renan Santos:** é propagar propagar o ID.

**Vinicius Rodrigues:** É, cara,

**Renan Santos:** Eu preciso que aquele proposal choice seja criado com o ID. que é o mesmo ID que eu percei aqui, sabe?

**Vinicius Rodrigues:** não, mas eu tenho, eu tenho esse défic, eu não preciso propagar, né? Eu conheço ele. Se eu se eu se eu tô se eu preciso conhecer ele para para abrir esse fluxo,

**Renan Santos:** Se for assim,

**Vinicius Rodrigues:** então já tem ele guardado em algum lugar.

  
  

### **00:47:18**

  

**Marcelo Rodrigues (Marcelinho):** Isso. Então, só precisa confirmar se tem esse ID lá.

**Vinicius Rodrigues:** Você tem que sair de onde?

**Marcelo Rodrigues (Marcelinho):** Só precisa olhar se ele tem. Eu acho que tem esse ID. Se aquela entidade ela traz também o ID, não tenho certeza.

**Renan Santos:** mas é que o Vini tá falando assim, tipo, eu vou ter uma pendência, essa pendência vai vai pro orquestrador com ID e a partir disso ele começa esse

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** fluxo. Então ele tem um ris lá no início já. É só ele guardar esse reason ID que tá ali e só usar no final.

**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim. É, dá lá. Se ele já tem esse reason a ID.

**Vinicius Rodrigues:** Isso. Isso.

**Marcelo Rodrigues (Marcelinho):** É porque ele é, então essa essa é minha dúvida, porque tecnicamente eu não sei se ele tem Porque que acontece? É numa camada só de consulta, lembra, V? Você passa qual que é o step?

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** Ó, o step é esse daqui, se eu não me engano, ele falou: "Me dá o reason desse step".

  
  

### **00:48:10**

  

**Marcelo Rodrigues (Marcelinho):** Aí lá dentro ele faz uma consulta, pega esse ID só para ver o motivo. Ele vai pegar o valor lá de dentro, só para saber se é ou se é para eh para pegar o resultado. Na verdade, ele consulta o motivo, só que ele só pega o que fazer, descartar o lead ou pendenciar.

**Renan Santos:** Ele leva o motivo, Marcelinho, porque ele coloca o motivo na step seguinte que ele cria de customer. Se eu faço,

**Marcelo Rodrigues (Marcelinho):** Hoje já tá assim.

**Renan Santos:** se eu faço uma pendente de renda,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** eu e eu coloco ali, ah,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** tem que refazer renda, ele coloca esse reason ID,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renan Santos:** já o reason, ele nem pega o da análise,

**Vinicius Rodrigues:** Isso,

**Renan Santos:** ele pega o reason ID e já coloca direto na step que ele vai criar, step que ele vai criar.

**Vinicius Rodrigues:** isso.

**Marcelo Rodrigues (Marcelinho):** Tá.

**Vinicius Rodrigues:** E é é através desse ID que vai para step de custom, é que a gente consegue mais tarde eh consultar o o external, como é que é o nome?

  
  

### **00:49:01**

  

**Vinicius Rodrigues:** O external, a gente falou agora os comentários,

**Marcelo Rodrigues (Marcelinho):** Extra reason, né?

**Vinicius Rodrigues:** o external. Isso para poder mostrar aqui.

**Marcelo Rodrigues (Marcelinho):** É o boa.

**Vinicius Rodrigues:** Então é tudo via consulta.

**Marcelo Rodrigues (Marcelinho):** Aí eu acho que é o caminho mais correto mesmo.

**Vinicius Rodrigues:** Boa. Não fechou. Eh, acho que de fato não a gente não tá vazando domínio, tá? Porque esse Wison, ele vai est dentro dessa cadeia específica para tratar tratar essa edição de renda. Então, tá OK. Eh, o único ponto que a gente tem que, acho que a gente fechou essa questão de de que a gente vai abrir uma tesque de refluxo aí,

**Renan Santos:** Desculpa,

**Vinicius Rodrigues:** Renan.

**Renan Santos:** cara, eu não entendi a dúo.

**Vinicius Rodrigues:** Deci, é só para a gente fechou, então vai ser uma uma proposal choice pro custom

**Marcelo Rodrigues (Marcelinho):** com reason.

**Vinicius Rodrigues:** mais refluxo, né?

**Renan Santos:** Isso aí. Eu só tenho uma dúvida.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Eh, o fato de você ter pendado aquela tarefa lá em cima, workflow não vai esperar uma nova dela ou o que você coloca daqui pra frente que é o que vale?

  
  

### **00:50:06**

  

**Renan Santos:** Eu tô penciando, quer dizer que eu rejeitei, ele esperava um approv dela, ele ainda vai estar esperando ou esse superfow novo que a gente tá criando aqui, ele sobrepõe a isso, sabe? Tipo, ele não vai esperar no final que seja concluída essa tarefa na sequência.

**Marcelo Rodrigues (Marcelinho):** É, na verdade depende de como é que você desenha o fluxo, né?

**Vinicius Rodrigues:** Eh, eh.

**Marcelo Rodrigues (Marcelinho):** Mas ele realmente não vai voltar semanticamente, ele não vai atualizar o step de Olha, não, agora tá tudo beleza.

**Renan Santos:** Fechou? Porque ele tá perfurcando, né? Eu entendi que, tipo, isso aqui é uma perifurcação, tenho várias steps, tem uma step de escolha de oferta, step de subir renda,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** subir Pix e tudo mais. O usuário vai fazendo todas elas,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** mas essa aqui ele vai amarrar essa pendência até acabar o workflow aqui, né?

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Então enquanto enquanto eu tiver testes que ainda estão pendentes, o workflow sabe que tem uma sequência, o eu não vou chegar em customer. É isso, né?

  
  

### **00:50:56**

  

**Renan Santos:** Então, nesse caso aqui, eu vou abrir

**Vinicius Rodrigues:** เอ

**Marcelo Rodrigues (Marcelinho):** O O que daria para fazer é simplesmente artificialmente a gente só dar um update no step, o orquestrador de repente completar o step. Então provavel,

**Renan Santos:** Boa. Era mais dúvida se ia precisar ou não,

**Marcelo Rodrigues (Marcelinho):** sabe?

**Renan Santos:** né?

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Só virar para não ficar zoado lá o story.

**Vinicius Rodrigues:** é, mas é, mas é, ah, você você fala do fato de não ter um um approve de um reject para essa tarefa de

**Renan Santos:** É,

**Vinicius Rodrigues:** renda.

**Renan Santos:** não, ele vai ter um rejector.

**Marcelo Rodrigues (Marcelinho):** Isso ele vai tá com rejected.

**Vinicius Rodrigues:** Não vai tá com É, é verdade.

**Marcelo Rodrigues (Marcelinho):** O cliente vai lá e seleciona uma proposta.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Ele já resolveu em teoria,

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Porque na verdade é complite,

**Renan Santos:** Ha dúvidas.

**Marcelo Rodrigues (Marcelinho):** ele não é approve nem nada, é complite. Se ele fez o compete,

  
  

### **00:51:31**

  

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** ele já despendenciou pro orquestrador, ele não tá nem aí, só vai pra frente,

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** ele vai ficar lá como rejected, só que aí vai ser zoado porque não condiz com a verdade.

**Renan Santos:** É, é que na minha cabeça é sempre de trás paraa frente, né? Não sei se é assim que é workflow lá. Então o customer, o orquestrador só vai criar essa step customer quando eu concluir todas essas aqui.

**Vinicius Rodrigues:** Isso.

**Renan Santos:** E e no e no meio de todas essas aqui,

**Vinicius Rodrigues:** Sim,

**Renan Santos:** ele tem uma que foi rejeitada.

**Vinicius Rodrigues:** sim, sim.

**Renan Santos:** Então ele não vai gerar o Norc porque foi rejeitado.

**Marcelo Rodrigues (Marcelinho):** Então é que ele é que ele não tecnicamente ele não usa o step,

**Vinicius Rodrigues:** Eh, eh.

**Renan Santos:** Entendi.

**Marcelo Rodrigues (Marcelinho):** o orquestrelador ele usa uma uma maquininha de estado, é como se fosse uma linha de código, né? Ele vai avançando a próxima linha de código.

**Renan Santos:** Tá na prática, então o que ele vai fazer é tipo, tá rejeitado em como está rejeitado, ainda não tá aprovado, eu vou seguir.

  
  

### **00:52:16**

  

**Renan Santos:** Só que essa rejeição vai gerar um outras steps e é quando concluir essas steps, que é o que ele tá esperando que aconteça, ele vai liberar o customer.

**Marcelo Rodrigues (Marcelinho):** Vai pra linha. Isso aí.

**Vinicius Rodrigues:** Imagina,

**Renan Santos:** Fechou?

**Vinicius Rodrigues:** é, esse aqui é um,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Vinicius Rodrigues:** esse aqui é um método que, que, que ele só tem, só precisa ficar pronto antes, antes de avançar para cá, né? Mas é uma caixa preta, a gente não sabe o que foi executado antes, né? A gente só olha pra frente.

**Renan Santos:** Boa. Fechou.

**Vinicius Rodrigues:** Boa. Então, acho que de renda tá OK, né? É, pô, bem bem maior do que um Kikin, mas acho que a gente tem um desenho aqui.

**Renan Santos:** A a nossa a nossa parte. Sim, cara. Aí tem que ver com a Érica depois só a questão do conteúdo lá,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** O que que a gente pode falar pro cliente e como que a gente coloca esse conteúdo na pendência lá?

  
  

### **00:52:58**

  

**Vinicius Rodrigues:** Boa, boa,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** boa.

**Marcelo Rodrigues (Marcelinho):** ele só tem que tomar cuidado, né? que dependendo do que ele selecionar lá, se ele errar a mão e pendenciar errado, vai uma mensagem nada a ver pro cliente.

**Renan Santos:** Não, porque cada, acho que cada pendência a gente trata diferente lá, né? A se nesse caso, a gente vai criar uma pendência que é external. Então essa a gente sabe que vai pro cliente. Se for internal não cria, né? Essa aqui seria ah, se bem que é, isso aqui é uma pendência externa, ó.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** mas você associa na renda.

**Vinicius Rodrigues:** mas é é

**Marcelo Rodrigues (Marcelinho):** Quais podem, né? Agora que eu lembrei. É por step que aparece lá, né? Nessa step você pode ter essas coisas, só esses reasons, não é?

**Renan Santos:** Isso. Então, nesse step de renda,

**Marcelo Rodrigues (Marcelinho):** Ah, então tá seguro.

**Renan Santos:** especificamente pro de renda,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** a gente vai criar uma step nova, que é essa step aqui, e ela vai ser externa.

  
  

### **00:53:40**

  

**Renan Santos:** Outras steps de renda são internas, por exemplo, ou pode ser externa também, tá? Mas daí cada uma tem seu sua liberação diz assim do que que eu posso informar pro cliente ou não. Acho que não vai ter problema de vazar informação, a não ser que a gente coloque no texto

**Marcelo Rodrigues (Marcelinho):** Não é que não. Meu receio era ele selecionar errado no combo e mandar uma mensagem. Nada a ver. Mas é um problema operacional que já pode acontecer.

**Renan Santos:** ele. É,

**Marcelo Rodrigues (Marcelinho):** Ojo.

**Renan Santos:** ele pode selecionar errado no combo, tipo, em vez de gerar todo esse processo, sei lá, pede pro cliente subir uma renda nova, errado. Confirmou a renda, confirmou que a renda era nova e chegou pro cliente solicitar uma nova porque ele escolheu o motivo errado.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Pode acontecer ele operacional

**Vinicius Rodrigues:** isso é a gente só abre esse fluxo se bater com o ID que a gente tá esperando, né?

**Renan Santos:** isso

**Vinicius Rodrigues:** Se ele acelerou um rado no combo.

  
  

### **00:54:19**

  

**Marcelo Rodrigues (Marcelinho):** Eita, tá olhando ID.

**Vinicius Rodrigues:** Você não tem Foi o que a gente combinou aqui,

**Renan Santos:** é não tem,

**Vinicius Rodrigues:** né?

**Renan Santos:** não vai ter o DIF. sem o DIF.

**Vinicius Rodrigues:** É a ideia.

**Renan Santos:** É que se a gente se a gente usar o DIF de forma genérica,

**Vinicius Rodrigues:** É.

**Renan Santos:** aí não importa o que ele selecionar, que acho que era a ideia, né, antes ali do do quando fosse aprovado, né, a gente faria um DIF e verificaria.

**Marcelo Rodrigues (Marcelinho):** Mas a treta.

**Renan Santos:** Agora a gente tá indo para um caminho de que tem que ser uma agora entendi teu pouco tá indo para um negócio específico que pode gerar eu um ano ali, né?

**Marcelo Rodrigues (Marcelinho):** Não, não, só isso. É que eu tinha pensado só mais na mensagem, mas eu não me liguei do if reason, cara. Porque aí aquele problema de staging e prod que a gente falou também, né?

**Vinicius Rodrigues:** Ah, volta para cá.

**Marcelo Rodrigues (Marcelinho):** Ifid.

**Vinicius Rodrigues:** Exato. Volta para cá.

**Marcelo Rodrigues (Marcelinho):** Então esse esse if Ah, entendi.

  
  

### **00:55:05**

  

**Marcelo Rodrigues (Marcelinho):** E não vai ter tem mais de um motivo. Isso.

**Vinicius Rodrigues:** E não é porque ele ele aqui na análise de renda, ele pode penciar por vários motivos. Um motivo específico vai ser o que vai entregar esse fluxo, que é que precisa recalcular. Outros motivos vai abrir a a coleta, a coleta pro cliente, porque ele não conseguiu confirmar a renda ainda. Comprovante é só até se meses o cliente formou um comprovante de um ano atrás. Então tem que voltar pro cliente mesmo, mas só esse específico que que trigaria esse esse fluxo aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Eu acho que o if não tem que tá aí, então tem que tá no resolution type

**Vinicius Rodrigues:** O resolution type aí seria o resolution type do tipo qu

**Marcelo Rodrigues (Marcelinho):** então ou algum detalhamento de algum campo novo no resolution type, porque até então a gente tinha um para um, certo? Ah, essa daqui gerou pendência. Pendenciário é um para um.

**Vinicius Rodrigues:** isso?

**Marcelo Rodrigues (Marcelinho):** Agora aqui eu acho que a primeira que a gente tem que abrir para n motivos e chegou o segundo motivo que a gente precisa colocar aqui.

  
  

### **00:56:01**

  

**Renan Santos:** M.

**Vinicius Rodrigues:** Mas é o motivo é um só, né? Ele tá pendiciando por um motivo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** É porque isso,

**Marcelo Rodrigues (Marcelinho):** Então é reason e resolution, certo?

**Vinicius Rodrigues:** perfeito.

**Marcelo Rodrigues (Marcelinho):** O reason aponta para um resolution.

**Vinicius Rodrigues:** Isso pode ser interno ou externo.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. Aí, beleza. Eu quero resolver external, mas tá faltando algum campo para falar qual tipo de resolução que eu quero que o cliente faça, resolução A, B ou C, porque aí você desvincula o reason, entendeu? Uma coisa é o motivo que pro orquestrador não interessa. Outra coisa é o tipo de resolução. Como eu resolvo?

**Vinicius Rodrigues:** Entendi.

**Marcelo Rodrigues (Marcelinho):** é um identificador de resolution,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** na verdade.

**Vinicius Rodrigues:** eh, então é, você quer criar uma nova camada de detalhe ali do do E a gente só tá tendo esse problema porque perceba naturalmente isso aqui já tá aprovado, é que a gente tá tentando forçar um ID para poder gerar um recurso pro cliente.

  
  

### **00:56:59**

  

**Renan Santos:** S. Só para, só para poder gerar o refluxo, né?

**Vinicius Rodrigues:** Por isso que não tá casando aqui o pendenciamento,

**Marcelo Rodrigues (Marcelinho):** Então, mas

**Vinicius Rodrigues:** porque no andade não é um pendenciamento, porque pendenciamento quando você pencia você volta, você volta o fluxo para trás.

**Renan Santos:** E ó,

**Marcelo Rodrigues (Marcelinho):** tá voltando.

**Vinicius Rodrigues:** É um você não é,

**Renan Santos:** eu acho que é o penciamento, cara.

**Marcelo Rodrigues (Marcelinho):** é o penciamento. O preço tem que escolher a proposta ou não.

**Vinicius Rodrigues:** mas é é então

**Marcelo Rodrigues (Marcelinho):** Se ele não quiser, ele vai ser rejeitado. A única diferença,

**Renan Santos:** É o penciamento,

**Vinicius Rodrigues:** é, mas

**Marcelo Rodrigues (Marcelinho):** ele vai ter que escolher de novo a proposta.

**Renan Santos:** porque depende depende de recálculo, cara. Depende de eu recalcular todo o histórico dele, a análise de crédito, tudo mais. Não é posso.

**Vinicius Rodrigues:** então mas a a mas aí se fosse o penciamento simples era eh eh resolution type internal. Se for internal eu abro toda essa cadeia. Não precisaria de um campo a mais para entender o que fazer com esse resolution type.

  
  

### **00:57:42**

  

**Renan Santos:** E eu concordo que ele tem que ser interno nesse caso, porque é análise de renda, não vai pro cliente, não necessariamente.

**Vinicius Rodrigues:** Por enquanto é que funcionaria porque hoje tudo é tudo é volta pro cliente. Esse esse seria esse seria o primeiro motivo com resolution type interno que a gente a gente trataria internamente e aí abriria esse fluxo aqui. Mas se amanhã o pessoal fala: "Não, pô, eu quero que isso aqui volta pro pro backoffice", aí complica, né? Porque o interno é só um e você tem dois dois caminhos a seguir com aquele interno.

**Marcelo Rodrigues (Marcelinho):** Então é, mas é porque no fundo são dois resolutions, né? Se você tem dois tipos de resolução que você precisa atender, não é um resolution só. O internal realmente internal é se você falar assim, ó, resolution type internal ou external.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Eu só tenho dois tips.

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** E aí, tá? Ah, mas o interno eu posso ter mais de um, então já não tá atendendo. A gente precisa segregar isso aí,

  
  

### **00:58:40**

  

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Mas por enquanto só um vai funcionar, né? Porque eh de resolução interna a gente só tem a gente só teria esse novo fluxo. Hoje Hoje todas as as resoluções são externas. A gente volta pro cliente. Essa é a primeira tratativa interna que a gente vai fazer pra renda. Tá vendo? O fluxo aqui hoje é assim, ó. Pendencia, volta pro cliente sempre ou pro backofice,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Vinicius Rodrigues:** né? Então aqui

**Renan Santos:** O que que muda no orquestrador se for externo?

**Marcelo Rodrigues (Marcelinho):** Na verdade é semântica para ele saber se ele trata,

**Renan Santos:** Só se

**Vinicius Rodrigues:** é ou se

**Marcelo Rodrigues (Marcelinho):** se ele tem que abrir pro consultor mesmo ou se na real assim é exato.

**Vinicius Rodrigues:** descarta, né?

**Marcelo Rodrigues (Marcelinho):** É meio que assim, tipo, ah, eu não pode resolver externamente. Isso aqui tem que ser resolvido internamente por algum motivo interno, mas não vi muita vantagem nisso,

**Renan Santos:** não

**Marcelo Rodrigues (Marcelinho):** porque eu acho que o ideal seria ter um várias categorias, né?

  
  

### **00:59:30**

  

**Marcelo Rodrigues (Marcelinho):** Não só interna ou externa, eu achei muito genérico.

**Renan Santos:** é não, isso que eu falar não tá não vejo muito que que o orquestrador tenha para decidir essa informação, né? Eh, a não ser que eu queira garantir que se for se for internal, eu nunca leve informação pro pro cliente, mas não tem como ele garantir isso.

**Marcelo Rodrigues (Marcelinho):** Não é, é que assim, o pensamento inicial era um para um sempre. Esse é o que tá matando.

**Renan Santos:** Sì,

**Marcelo Rodrigues (Marcelinho):** Então, por exemplo, ah,

**Renan Santos:** se

**Marcelo Rodrigues (Marcelinho):** eu quero, ó, análise de renda, vamos supor, análise de residência, análise do provante de residência. Se você falar que é resolution external, eu abro pro ah pro cliente, ô, sobe de novo aí. Aí tá zoado. Se você abre interno, quer dizer, não, não vai ter como. Consultor, vai ver a parada aí porque azedou.

**Renan Santos:** Mas é que, tipo, o orquestrador ele não precisa de informação, porque ele já sabe que se o backoffice de residência marcar como uma pendência, aquela pendência específica, ele tem que criar uma estética,

  
  

### **01:00:24**

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** ou ele não olha a pendência específica.

**Marcelo Rodrigues (Marcelinho):** não, ele ele não olha a imperiência específica,

**Renan Santos:** Entendi. Ah, vai,

**Marcelo Rodrigues (Marcelinho):** ele só olha o resolution,

**Renan Santos:** faz sentido. Fechou.

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Vinicius Rodrigues:** Iso.

**Renan Santos:** Faz sentido.

**Vinicius Rodrigues:** S.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Não importa a pendência,

**Marcelo Rodrigues (Marcelinho):** O orquestrador por isso que fica atendo.

**Renan Santos:** se for interna, ele vai criar uma step irmã dele ali, customer.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Ele não, ele não quer saber o que que é o motivo. Ele quer saber como que ele resolve a parada. Por isso que tem motivo e resolution.

**Renan Santos:** É,

**Vinicius Rodrigues:** Так.

**Renan Santos:** eu tô entendendo aqui que a gente tá certo, cara. Ah, em teoria deveria deveria rodar aqui a pendência. Essa pendência já poderia criar um proposal choice para reselecionar a oferta. Só que como eu tenho que reprficar primeiro todo o processo que é o problema que a gente tá,

  
  

### **01:01:05**

  

**Marcelo Rodrigues (Marcelinho):** É isso.

**Renan Santos:** ele é um para um porque eu tô perenciando oferta, é pra tela de oferta. Ele sabe que step que ele teria teria que ajustar, só que vai ter esse problema, né?

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Aliás,

**Marcelo Rodrigues (Marcelinho):** mas assim,

**Renan Santos:** não é não é um para um, né? Porque hoje o backofice ele é para tarefa de renda, né? Se se você marcar o internal, o que que o orquestrador vai criar? Vai fazer? Não, desculpa. Se eu criar esse reason como external,

**Vinicius Rodrigues:** M.

**Renan Santos:** o que que ele vai fazer? Ele vai criar uma step de renda nova, pending por aquele motivo. Ele não vai criar uma de oferta, sabe?

**Marcelo Rodrigues (Marcelinho):** exato.

**Renan Santos:** A gente vai ter esse problema também.

**Marcelo Rodrigues (Marcelinho):** Exato. É verdade. Exatamente. É,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** é,

**Vinicius Rodrigues:** é que é

**Marcelo Rodrigues (Marcelinho):** é um bom ponto. Análise é de renda, mas por que que ele tem que mexer no proposal choice?

  
  

### **01:01:47**

  

**Marcelo Rodrigues (Marcelinho):** É realmente é parando para pensar nisso aí. Foi o que o Vin falou. Agora tem que ter o ponto. V,

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** tipo, não é a mesma tarefa, né? Você nãoou a mesma tarefa, né?

**Vinicius Rodrigues:** É,

**Renan Santos:** Mas a gente precisaria de uma pendência intermediária em algum lugar aí,

**Vinicius Rodrigues:** é isso.

**Renan Santos:** cara.

**Vinicius Rodrigues:** É.

**Renan Santos:** Propôs ao plen sabendo que rodou de novo,

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** alguma coisa assim, mas difícil.

**Vinicius Rodrigues:** Hã, a gente pode recarar da seguinte forma, né? Hoje é sempre para é sempre para tare é sempre para tarefa no mesmo contexto, né? Eu pendio renda para coleta de renda. Aqui agora é um cenário novo que você tá pendando para uma outra step. Na prática é só isso, é só um um cenário novo que a gente não tá que hoje a gente não tá acostumado e geralmente é uma pendência direta, né? Aqui vai ser um pendenciamento indireto. A gente pend uma cadeia, né?

  
  

### **01:02:36**

  

**Marcelo Rodrigues (Marcelinho):** В

**Vinicius Rodrigues:** Enfim.

**Renan Santos:** Isso é,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** mas a minha tabela de reason vai ter que ter além da step onde o reason aparece, a estética que tem que ser aberta quando aquele reason for marcado, por exemplo. Senão o orquestrador tem que ficar a lógica nele também. Tipo, como é que o orquestrador vai saber que não é a tarefa original ali da step e sim é uma de proposal choice, sabe?

**Marcelo Rodrigues (Marcelinho):** моде Yeah.

**Renan Santos:** Yeah.

**Marcelo Rodrigues (Marcelinho):** o dele, você modela ele. Esse é o ponto, você faz o que você quiser, né, registrador. M.

**Renan Santos:** Mas aí a gente tá ignorando aquela questão interna ou externa,

**Vinicius Rodrigues:** É,

**Renan Santos:** entendeu?

**Vinicius Rodrigues:** não, não tá. A a a a o a o o Wison ID ele carrega quem é step, você conhece o contexto, né? Então ela continua sendo da respectiva análise de renda. Quando a gente, quando a gente penciar, quando a quando o alcançador receber que receber esse sinal, né, de uma tarefa que tá com resolution type interno, ainda é respectiva ela.

  
  

### **01:03:31**

  

**Vinicius Rodrigues:** O que muda é a forma como a gente reage a isso. Antes a gente sempre reagia abrindo uma teste de coleta para renda. Aqui agora a gente vai abrir uma cadeia paraa resolução interna, né?

**Renan Santos:** Mas é que você vai marcar internal,

**Marcelo Rodrigues (Marcelinho):** É Ok.

**Renan Santos:** o orquestrador vai, se você vai marcar externador vai ver que é externo, só que da ter uma verificação adicional. Ele não pode criar uma tarefa de renda nova,

**Vinicius Rodrigues:** Não,

**Renan Santos:** ele tem que saber qual que é a tarefa,

**Vinicius Rodrigues:** mas Ah, perfeito. Mas isso aí é dentro do case lá,

**Renan Santos:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Да.

**Vinicius Rodrigues:** né? Se for internal, eu eu eu continuo fazendo como eu faço hoje, que abrir uma tesque pro cliente. Se for external, eu abro essa cadeia.

**Renan Santos:** Os dois são os dois são de externa,

**Vinicius Rodrigues:** Se for descal,

**Renan Santos:** né? Ah, entendi.

**Vinicius Rodrigues:** outro é o outro é external. interna ou é internamente não, não t falando internamente assim,

**Renan Santos:** Eu entendi.

  
  

### **01:04:15**

  

**Vinicius Rodrigues:** é uma resolução interna que o próprio sistema se resolve. Tesque do que vai pro cliente.

**Renan Santos:** Mas é que aí aí o que o Marcelinho falou, é uma resolução interna externa. Eu tenho a parte interna que é o recálculo automático que vou fazer e eu tenho parte externa que é seleção de ofertas.

**Vinicius Rodrigues:** Sim, mas é sempre um ou outro. Aí vai depender da de qual opção ele selecionou na hora de pendar. Tem pendências que que se que levam pro external, tem pendências que só levam para pro internal.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Não tem uma pendência que leva pros dois.

**Marcelo Rodrigues (Marcelinho):** é que essa essa semântica eu acho que ficou meio vazia, sabe? Não, não tá batendo com a evolução que a gente teve. Se fosse bonitinho um para um, como a gente viu lá atrás, beleza, funciona, mas não é um para um,

**Renan Santos:** Já,

**Marcelo Rodrigues (Marcelinho):** já quebrou a premissa.

**Renan Santos:** já, já não dá, né?

**Marcelo Rodrigues (Marcelinho):** Eu acho que já não tá encaixando.

**Renan Santos:** Ele já tem que ser mais, nem dá para falar stab, porque aqui a gente tá indo num cenário que é bem mais complexo, né?

  
  

### **01:05:02**

  

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Não é nem eu falar qual que é a step que vai abrir,

**Marcelo Rodrigues (Marcelinho):** pode ter vários motivos.

**Renan Santos:** é um workflow novo que vai abrir por causa daquela alteração.

**Marcelo Rodrigues (Marcelinho):** Isso. O, a ideia do penciamento é assim, olha, é tipo um grayzone, né? O penciamento quando abre, né?

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Olha, beleza,

**Vinicius Rodrigues:** Só

**Marcelo Rodrigues (Marcelinho):** eu não rejeitei, mas você precisa ajustar um uma paradinha aqui. E essa ajustar isso aqui é o Aí você tem vários jeitos diferentes, dependendo do motivo. E não é só um motivo interno externo. Eu acho que foi no interno externo, mas tá faltando algum identificador ali, tá? de que poderia substituir inclusive externa interno, entendeu? Se você tem um motivo, eh, sei lá, um identificador que você acorda ali e esse motivo tá ali associando qual que é o resolution type, funciona, não precisa de interno a externo, fica até mais semântico. Então você fala assim, por exemplo, eh eh análise de renda, como é que era mesmo?

  
  

### **01:05:55**

  

**Vinicius Rodrigues:** Mas,

**Marcelo Rodrigues (Marcelinho):** Incâmbe,

**Vinicius Rodrigues:** mas para pra gente alcançar isso,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Marcelinho, a gente teria que olhar Ja. pro pro eh pro motivo daquele pendenciamento para chegar nesse nível de granularidade que você quer.

**Marcelo Rodrigues (Marcelinho):** Não, mas aí é o é o aí o motivo eh na verdade você é que assim, uma coisa é um motivo, por que aconteceu, outra coisa é o que que eu tenho que fazer.

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** O que eu tenho que fazer é mudar a tipo eh, renda, eh, renda alterada, tipo isso.

**Vinicius Rodrigues:** Isso

**Marcelo Rodrigues (Marcelinho):** O resolution type é renda alterada. O motivo é a renda estava incorreta. Qual que é resolution type? Eh, atualizar a renda. Seria mais ou menos isso. Tem uma pequena diferença ali.

**Vinicius Rodrigues:** mas quem Mas então,

**Marcelo Rodrigues (Marcelinho):** Atualizar a renda.

**Vinicius Rodrigues:** mas quem vai carregar toda, toda essa informação não é não é a opção que você selecionou na hora deciar Porque isso

**Marcelo Rodrigues (Marcelinho):** Então,

  
  

### **01:06:52**

  

**Vinicius Rodrigues:** tem que estar guardado em algum lugar.

**Marcelo Rodrigues (Marcelinho):** pode ter mais de um motivo apontando pro mesmo resolution type. Se o meu resolution type é recalcular renda, certo? Eu qual que é o motivo de resolução do conflito?

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** recalcular renda, eu posso ter alguma outro, algum outro momento ali, alguma outra coisa que também me gere esse recálculo da renda,

**Vinicius Rodrigues:** Tá,

**Marcelo Rodrigues (Marcelinho):** mas por um motivo diferente,

**Vinicius Rodrigues:** entendi.

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Vinicius Rodrigues:** Sim. Você Aham.

**Marcelo Rodrigues (Marcelinho):** O motivo ele realmente é mais granular,

**Vinicius Rodrigues:** Sim, entendi.

**Marcelo Rodrigues (Marcelinho):** mas o que interessa pro orquestrador é o que que eu faço? O que que o orquestrador tá fazendo nesse bloco aí apontilhado? Isso aí entendo que é um recálculo de renda, certo?

**Vinicius Rodrigues:** Ah, entendi. Entendi seu ponto. Você não quer o Você não quer só tá, entendi. Você quer, você já quer deixar previamente conhecido o que deve ser feito para aquele penciamento.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato.

  
  

### **01:07:45**

  

**Vinicius Rodrigues:** Então, por exemplo, para cá, para esse para esse para essa opçãozinha que a gente tá considerando aqui, já já viria a opção, né, que seria tipo um resolution type, eh, recalcular renda.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Esse esse motivo poderia ter esse esse resolution.

**Marcelo Rodrigues (Marcelinho):** Tipo isso,

**Vinicius Rodrigues:** Outro motivo também, eh, ficar a cargo do ficar a cargo da opção ali e decidir como que vai se vai se resolver aquele problema, né?

**Marcelo Rodrigues (Marcelinho):** é porque interno, externo aqui já vê que ele não atende direito. Aqui fica mais claro recalcular renda. Ele atua como se fosse o interno externo, né?

**Vinicius Rodrigues:** S.

**Renan Santos:** Nesse caso aí é o que eu comentei ali,

**Marcelo Rodrigues (Marcelinho):** É que

**Renan Santos:** né, Marcelinho, o resolution type seria praticamente workflow, que eu tenho que rodar steps a partir disso, né?

**Marcelo Rodrigues (Marcelinho):** isso o como que responde,

**Renan Santos:** A minha,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** a minha dúvida é a minha dúvida só a relação que a gente vai ter aqui entre lápis e orquestrador,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** porque eu preciso que o orquestrador conheça esse N1 e a LP conhece um.

  
  

### **01:08:35**

  

**Renan Santos:** Não tem problema.

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Isso não é assim,

**Vinicius Rodrigues:** teria teria que conhecer

**Marcelo Rodrigues (Marcelinho):** a solução inicial, aí a gente tem que voltar com a ele e ver se ele enxerga algum problema aqui, é que isso aí pode acabar multiplicando os resolution type, mas cara é inerente a complexidade do workflow de cada produto. Não dá pra gente amarrar internal, external, sabe? Interno, external já não tá atendendo, certo? Então,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** por que não abre esse?

**Vinicius Rodrigues:** porém เอ É,

**Renan Santos:** Aqui não tem. M.

**Vinicius Rodrigues:** por enquanto,

**Marcelo Rodrigues (Marcelinho):** Cristo é na gambiarra.

**Vinicius Rodrigues:** por enquanto tá atendendo, né? Aqui ainda tá atendendo, ó. Não, não é gambiarra. Você, você tem uma forma de reagir a external e você tem outra forma de reagir quando é interno.

**Marcelo Rodrigues (Marcelinho):** É isso.

**Vinicius Rodrigues:** A gente é,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Vinicius Rodrigues:** a gente ainda não tem, a gente não tem, não tem outro cenário que, pô, esse cenário também é interno,

  
  

### **01:09:14**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** eu queria diferir qual que é qual. Então,

**Renan Santos:** Mas eu acho que semanticamente tá errado,

**Vinicius Rodrigues:** por não você não deve Ah,

**Renan Santos:** cara. A gente tá falando que é interno e eu dep usuário pra escolha da oferta.

**Vinicius Rodrigues:** tá.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Depois de customer,

**Marcelo Rodrigues (Marcelinho):** mas é que é uma consequência.

**Vinicius Rodrigues:** É uma Eh,

**Renan Santos:** isso consequência.

**Marcelo Rodrigues (Marcelinho):** É uma consequência, na verdade é assim, é que é que distanciou, que tem uma porrada de step no meio, né? Distanciou, mas é uma consequência. Mas realmente a resolução é a interna. Eu entendi o ponto de vista do Wini.

**Renan Santos:** Mas aí então,

**Marcelo Rodrigues (Marcelinho):** O fato de resolver

**Renan Santos:** pô, mas aí eu então eu tô entendendo que aqui é interno e quem deveria ter um resolution type

**Marcelo Rodrigues (Marcelinho):** isso,

**Renan Santos:** diferente é o outro da frente que é o meso de crédito. Então é ele que de fato tá alterando oferta, não é aqui, entendeu?

  
  

### **01:09:53**

  

**Renan Santos:** Aqui eu tô alterando renda.

**Marcelo Rodrigues (Marcelinho):** a mesa de crédito backofice tá alterando a oferta.

**Renan Santos:** a mesa de crédito que tá alterando o máximo ao pleno, né, o que ele vai poder escolher ali que é a consequência mais direta, né? Só que ali eu não posso colocar uma, não posso beneciar, por exemplo, ali eu tenho que aprovar, tô aprovando uma nova novo crédito, mas sempre que eu aprovar o novo crédito, eu tenho que escolher uma nova oferta, não quando eu alterar a renda, é quando aqui eu posso alterar renda.

**Vinicius Rodrigues:** Eh Ne.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Hoje a gente alterar a renda e não vai,

**Marcelo Rodrigues (Marcelinho):** mas não,

**Renan Santos:** entendeu?

**Marcelo Rodrigues (Marcelinho):** mas quem penciou foi a análise. Quem foi a primeira análise que identificou que tem problema? aja de renda.

**Renan Santos:** Não, mas a gente tá tratando o problema porque a gente entendeu agora qual o problema. Até agora a pouco a gente tava tratando como aprovado. Não era um problema, era uma aprovação. Estou aprovando uma renda maior ou menor.

  
  

### **01:10:38**

  

**Renan Santos:** Estou aprovando com uma renda menor. A gente tava indo mais para uma uma edição de dados do que uma pendência. Estou editando dados. Sabe como eu editei o dado de renda,

**Marcelo Rodrigues (Marcelinho):** Ah, sim,

**Renan Santos:** estou caminhando.

**Marcelo Rodrigues (Marcelinho):** verdade.

**Renan Santos:** Aí o quem quem tá de fato eh causando essa necessidade de trocar oferta

**Marcelo Rodrigues (Marcelinho):** É interna.

**Renan Santos:** não é não é necessariamente a renda, é o a alteração de da renda, é a alteração do crédito na mesa de crédito ali. Porque aqui porque aqui aqui a gente tá falando de renda,

**Marcelo Rodrigues (Marcelinho):** Entendi o ponto.

**Renan Santos:** por exemplo. Só que se eu alterar o crédito lá porque o comercial trocou a renda, eu vou ter o mesmo problema. Eu vou ter que ir lá na oferta falar,

**Marcelo Rodrigues (Marcelinho):** Então é,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** então, mas só que na verdade é assim, eh, é, entendi o ponto. É que assim,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** Se

**Marcelo Rodrigues (Marcelinho):** não impactou a análise de crédito,

  
  

### **01:11:16**

  

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** realmente não impactou. Quem começou tudo foi a análise de renda. Análise de renda encontrou um problema. Eu não posso aprovar com essa renda que você tá me informando agora. Eu preciso editar a renda. Então já tem um motivo, né? Aí esse motivo acaba desencadeando outras coisas. E aí, realmente, ah, por mais que seja a mesa de crédito que vai recalcular essa coisa, quem identificou ainda foi lá análise de renda, porque a análise de renda também é do time de crédito,

**Renan Santos:** Isso é,

**Marcelo Rodrigues (Marcelinho):** tá?

**Renan Santos:** mas que eu tô falando, a gente tem análise de renda para Vamos, vamos dizer que eles vão fazer análise de renda para mais. Tipo,

**Marcelo Rodrigues (Marcelinho):** Mum.

**Renan Santos:** hoje a regra é se o comprovante for maior, eu não mudo. Mas ele mundo. Ah, pera, agora muda uma regra de negócio aqui ou outro produto vai ter uma regra de negócio diferente.

**Vinicius Rodrigues:** Sì.

**Renan Santos:** Vou mudar para mais.

  
  

### **01:12:04**

  

**Renan Santos:** Já muda talvez o texto que eu vou mostrar na tela. Já um motivo diferente, já pode ser uma uma outra alteração, entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso aí você seleciona outra opção porque você vai, o teu parecer não vai est na análise de renda. É análise de renda que vai falar: "Ó, eu quero subir, eu quero diminuir, não sei."

**Renan Santos:** Por isso que eu acho que aqui é mais edição de dados, cara, do que pendência.

**Marcelo Rodrigues (Marcelinho):** É. É verdade.

**Renan Santos:** Ele não tá pendando.

**Marcelo Rodrigues (Marcelinho):** Entendi. Ponto.

**Renan Santos:** Eu não tô pedindo para alguém fazer nada. Eu tô, o que que a minha tarefa tá fazendo? Tô confirmando alteração de dados.

**Vinicius Rodrigues:** Eh,

**Renan Santos:** Provei,

**Vinicius Rodrigues:** perfeito.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** terminei minha tarefa.

**Marcelo Rodrigues (Marcelinho):** a renda tá OK.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** é.

**Marcelo Rodrigues (Marcelinho):** mas é que depende. A renda tá OK. Você aprova tua renda como tá agora? Exatamente.

  
  

### **01:12:42**

  

**Marcelo Rodrigues (Marcelinho):** Agora não. Eu preciso editar, eu preciso reduzir a renda,

**Vinicius Rodrigues:** Isso

**Marcelo Rodrigues (Marcelinho):** certo? Porque eu não aprovo essa renda. Essa renda aqui que passou, não, não aprovo. Eu preciso ajustar porque ela não tá OK. Então é um penciamento,

**Renan Santos:** Entendi. É, as coisas válidas.

**Marcelo Rodrigues (Marcelinho):** é difícil,

**Vinicius Rodrigues:** é é muito tênio ali,

**Marcelo Rodrigues (Marcelinho):** é uma leitura que na verdade é é

**Renan Santos:** É boa.

**Vinicius Rodrigues:** né?

**Renan Santos:** Aí então a gente volta pro problema de como levar esse rila pra frente da melhor forma possível.

**Marcelo Rodrigues (Marcelinho):** porque o outro lado, por exemplo, não, eu quero ofertar mais, tá aprovada a renda, mas eu quero ofertar mais. Aí é uma edição. Então para cima tá aprovado, você me pediu, tá aprovado, mas olha, você poderia pegar mais.

**Vinicius Rodrigues:** ter

**Marcelo Rodrigues (Marcelinho):** Aí ele entraria com uma edição, se a gente for purista ali na teoria, né? Porque, ó, você me aprova essa renda atual,

  
  

### **01:13:26**

  

**Renan Santos:** Tá boa.

**Marcelo Rodrigues (Marcelinho):** aprovo, mas você pode pegar mais. E aí, como é que a gente trata de forma diferente?

**Renan Santos:** Mas daí fechou. Mas daí eu não faria esse if que ficou por último living, ifal type interno,

**Vinicius Rodrigues:** F seria

**Renan Santos:** porque se eu se eu tiver algum outro motivo que seja interno, já ferrou aqui.

**Vinicius Rodrigues:** Ah, então si,

**Marcelo Rodrigues (Marcelinho):** É, é o ponto que a gente falou,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Acho que dá para subir assim por enquanto.

**Vinicius Rodrigues:** esse é o lance,

**Renan Santos:** Tem que ser por é eu iria por um específico, cara.

**Vinicius Rodrigues:** cara.

**Renan Santos:** E eles têm que pereniciar,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** obrigatoriamente pereniciar sempre que alterar a REN.

**Vinicius Rodrigues:** não, mas isso aqui já é considerando penciamento. Só que nessa ideia de você olhar pro motivo, você o o orquestrador olhar para motivo específico, é o que o P Marcelin falou. Eh, você a gente vai ter o overhead de lá no eh bater no end point que traz as análises para mim capturar qual que é o ID respectivo a ele.

  
  

### **01:14:11**

  

**Vinicius Rodrigues:** Ou outra forma,

**Renan Santos:** Mas será que já não tem algum interno hoje?

**Vinicius Rodrigues:** eu já já

**Renan Santos:** Se tiver o interno hoje, já não dá para fazer assim, cara.

**Marcelo Rodrigues (Marcelinho):** interna vi nível viu que não tem,

**Vinicius Rodrigues:** oi,

**Marcelo Rodrigues (Marcelinho):** né? Só tem uma externa.

**Renan Santos:** Não tem pendência interna hoje.

**Vinicius Rodrigues:** cara.

**Marcelo Rodrigues (Marcelinho):** Todas são externa

**Vinicius Rodrigues:** Deixa eu. Não deveria, né? Se tiver, o problema é se cadastrar, né? É. Aí é o problema, né, Renan?

**Renan Santos:** Isso é é isso que eu tô falando.

**Vinicius Rodrigues:** Se alguém cadastrar um com resolution type de eh com internal,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** porque a semântica é baixa.

**Renan Santos:** é frágil isso.

**Marcelo Rodrigues (Marcelinho):** É isso aí.

**Renan Santos:** É frágil,

**Vinicius Rodrigues:** eh,

**Marcelo Rodrigues (Marcelinho):** Semântica é frágil.

**Renan Santos:** é muito frágil. Aí eu vou dar ideia do Marcelinho. A gente aceita interno, externo e um custom.

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** E a gente já segue aqui com essa ideia do custom.

  
  

### **01:14:45**

  

**Renan Santos:** Só que eu tô entendendo que tem que bater com o Aurélio daí se ele concorda.

**Vinicius Rodrigues:** é, pô, de pronto.

**Renan Santos:** Então vamos vamos nessa linha.

**Marcelo Rodrigues (Marcelinho):** acho,

**Renan Santos:** Vamos nessa linha então.

**Marcelo Rodrigues (Marcelinho):** galera.

**Renan Santos:** Só confirmar com Auréli.

**Vinicius Rodrigues:** É tudo tudo refluxo para cliente,

**Renan Santos:** OK.

**Vinicius Rodrigues:** tá?

**Renan Santos:** Boa. Fechou. Mas eu não iria com. interno, cara, nem temporário, tá? Porque a gente, se deixar isso com dívida técnica, a gente não puxar, alguém vai criar o interno futuro, não lembra que é isso,

**Marcelo Rodrigues (Marcelinho):** É vertebral.

**Renan Santos:** vai quebrar uns negócios estranho que ninguém vai saber o que que é.

**Vinicius Rodrigues:** Ué, mas aí a pessoa não testou, né? É porque não vai não vai não vai reagir como ele esperava.

**Marcelo Rodrigues (Marcelinho):** Ah, e quem cria somos nós, né?

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** Aí,

**Renan Santos:** Mas eu posso usar esse argumento para,

**Marcelo Rodrigues (Marcelinho):** mas a gente não vai lembrar.

**Renan Santos:** eu posso usar esse argumento para qualquer gambiarra que eu fizer e tiver no código sem sentido.

  
  

### **01:15:23**

  

**Renan Santos:** Hoje a gente pegou uma, né, Marcelin? Tem uma detop lá que tá marcando errado.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Marca first low se dê erro. É só testar.

**Marcelo Rodrigues (Marcelinho):** se tiverem disponível o serviço,

**Renan Santos:** É só

**Marcelo Rodrigues (Marcelinho):** retorna e

**Vinicius Rodrigues:** Paber é, né,

**Marcelo Rodrigues (Marcelinho):** return.

**Renan Santos:** boa. Eu vou precisar pular para outra aqui. Eh, acho que vamos seguir com essa ideia então de pendência mesmo. Acho que faz mais sentido do que a edição de dados ali. É pendenciar porque tem que refazer algo. E só não concordo com o interno, tá? Para mim, se a gente segue, se for o específico, o internals,

**Vinicius Rodrigues:** a

**Renan Santos:** passa a gente subir interno agora para atender o prazo e e já na sequência alterar, tá? Deixar uma tesquezinha pronta alterar sem sem dívida pro futuro, sabe?

**Vinicius Rodrigues:** mas então só só para decidir, vocês preferem consultar Tá para olhar para olhar o pelo consultar pelo T específico ou vocês preferem já deixar marretado no código, mas aí tem que tratar stage inversa produção.

  
  

### **01:16:13**

  

**Vinicius Rodrigues:** Um tem o overhead da busca, o outro é é chato ter isso no código, né? Esse stage versus prod.

**Renan Santos:** Para mim, o mais se pensando em velocidade de entrega aqui é chumbado.

**Vinicius Rodrigues:** Ah, se vou falar velocidade para mim, eu vou usar interno. Ô Renan,

**Marcelo Rodrigues (Marcelinho):** É internal é mais rápido.

**Renan Santos:** Mas você precisa do ID de qualquer forma. Ah, não precisa dar.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Não precisa dar.

**Vinicius Rodrigues:** não é que hoje é é não,

**Renan Santos:** Não precisa sim,

**Marcelo Rodrigues (Marcelinho):** já tá na mão.

**Renan Santos:** cara. Como é que você vai lá no proposal choice?

**Marcelo Rodrigues (Marcelinho):** Não tá na mão.

**Renan Santos:** Como é que você vai colocar? Que que você vai colocar lá?

**Vinicius Rodrigues:** é que eu é é que eu é que eu sei que o que se é interno, eu eu sei que aquele ID é o que eu preciso, porque só existe ele hoje.

**Renan Santos:** Ah, tá. Entendi. Entendi. Você vai ter acesso ao ID de qualquer forma, só precisa você saber se ele é o ID certo ou não,

  
  

### **01:16:48**

  

**Vinicius Rodrigues:** Isso é só preciso, só preciso diferenciar se vem se vem se vem para baixo ou se vai ou se vai pro lado.

**Renan Santos:** cara. Vai assim, então. Vamos assim. Vamos assim para entregar e no paralelo a gente já vê qual que é qual que é a melhor forma

**Vinicius Rodrigues:** Ai,

**Marcelo Rodrigues (Marcelinho):** Cara,

**Vinicius Rodrigues:** beleza.

**Marcelo Rodrigues (Marcelinho):** é tanta isso que tá pegando,

**Renan Santos:** de

**Marcelo Rodrigues (Marcelinho):** é tanta coisa pra gente falar, cara. Tá. Nossa, tá muito, muito top,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** muito assunto.

**Renan Santos:** eu eu pediria desculpa, cara, sinceramente, eu faria a ideia do Marcelinho agora e se o Aurélio não concordar, a gente a dívida é voltar porque o Aurélio concorda depois, mas eu iria pelo que a gente acha que é melhor, que é o interno não ser só interno externo, ele tem uma opção customizada.

**Marcelo Rodrigues (Marcelinho):** Na base enum. É que eu não sei o impacto técnico disso.

**Vinicius Rodrigues:** É, não é não,

**Marcelo Rodrigues (Marcelinho):** É num,

**Vinicius Rodrigues:** porque dois, né?

  
  

### **01:17:27**

  

**Vinicius Rodrigues:** Até para controlar.

**Marcelo Rodrigues (Marcelinho):** mas o problema é que tá lá na na lap, né?

**Vinicius Rodrigues:** na lap. Na lap.

**Renan Santos:** Lap reason lá,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** né?

**Vinicius Rodrigues:** Todo,

**Marcelo Rodrigues (Marcelinho):** A lap.

**Vinicius Rodrigues:** todo novo resolution type a gente teria que cadastrar lá, né?

**Marcelo Rodrigues (Marcelinho):** É, então isso que vai ficar meio zoado.

**Vinicius Rodrigues:** Ah, desculpa. É,

**Renan Santos:** Se ele é no já,

**Vinicius Rodrigues:** é, é. Se for,

**Renan Santos:** se ele já é o item novo do Num lá,

**Vinicius Rodrigues:** é,

**Renan Santos:** né?

**Vinicius Rodrigues:** é, mas o f que é um, você tem que você tem que cadastrar ele na hora, você tem que lembrar dele na hora de cadastrar e lembrar de de cadastrar o Enum no código também, né? São dois pontos.

**Renan Santos:** Sim, ele tem que existir no O código, nesse caso do orquestrador, né?

**Marcelo Rodrigues (Marcelinho):** Vaiador os dois lápis e

**Renan Santos:** Orquestrador tem que conhecer só

**Marcelo Rodrigues (Marcelinho):** orquestrador porque a LP propaga

**Vinicius Rodrigues:** Lapestrador.

**Renan Santos:** lá. Não, a lata tem propaga o ID, ela não vai saber não.

  
  

### **01:18:11**

  

**Marcelo Rodrigues (Marcelinho):** O ID. É verdade.

**Renan Santos:** Não importa não.

**Marcelo Rodrigues (Marcelinho):** Ela não paga o resolution.

**Vinicius Rodrigues:** Não,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** mas aí não,

**Marcelo Rodrigues (Marcelinho):** É mesmo?

**Vinicius Rodrigues:** mas aí a Lap vai ter que conhecer esse novo, esse novo resolution type.

**Marcelo Rodrigues (Marcelinho):** Ah, por causa do point.

**Vinicius Rodrigues:** É, não.

**Marcelo Rodrigues (Marcelinho):** Por causa do point de gata dela, lá.

**Vinicius Rodrigues:** Ah.

**Renan Santos:** Mas cara, a gente tá falando lap aqui raiz ou reason lá da lap.

**Marcelo Rodrigues (Marcelinho):** Tá o end porque tem um end point lá,

**Renan Santos:** O que que é lá? O end point. O end point é reason.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** É um sobre recurso reason. Análise reason.

**Marcelo Rodrigues (Marcelinho):** Isso. Reason. Aí tem um N1 lá, provavelmente é N1,

**Renan Santos:** Beleza?

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Aí a gente aí que vocês estão falando alterar código,

**Marcelo Rodrigues (Marcelinho):** Resolution type.

**Renan Santos:** tem que alterar o enum no código,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** né?

  
  

### **01:18:44**

  

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** Altera o no código, ele vai passar a reconhecer esse enum novo que a gente vai colocar, que eu esqueci o nome aqui, que é o recalcular oferta. Não é bem isso, na verdade, né? Mas enfim, a gente dá o nome correto ali para ele. O ele vai ter esse no código e a gente vai cadastrar esse na base. Aí o orquestrador tem que conhecer esse Num para saber que ele tem que abrir esse flop aí.

**Vinicius Rodrigues:** Sim, mas e só lembrando, tá, que esse aqui seria um recalcular a oferta para pro pra edição que comercial faz. Se a gente for tentar, se a gente for tratar, ah, não, mas para aqui tá aqui tá tranquilo, né? Porque é a gente já encara esse aqui com refluxo para pro cliente, né? para ele fornecer um novo comprovante.

**Renan Santos:** vai ter o vai ter o mesmo problema, cara. Se ele trocar a renda lá, vai abrir um proposal choice de novo pro cliente. A diferença é que nesse caso, o cliente provavelmente sabe que vai acontecer isso.

  
  

### **01:19:31**

  

**Renan Santos:** Provavelmente, não necessariamente,

**Vinicius Rodrigues:** É,

**Renan Santos:** né?

**Vinicius Rodrigues:** não, mas se mas se ele pediu um novo comprovante, não, isso é história pro futuro, tá? Mas você tá pedindo um novo comprovante, ele não deveria alterar a renda, né, pô?

**Renan Santos:** Ao ao não,

**Vinicius Rodrigues:** É.

**Renan Santos:** o novo comprovante é que tem um cenário de comercial, eu posso pedir pro cliente para aumentar a renda dele, tipo, ah, eu só liberou 30.000, eu queria 40. Aí eu posso falar para ele:

**Vinicius Rodrigues:** Isso.

**Renan Santos:** "Não, mas se você me mandar um comprovante de X, se você ganha mais, eu consigo talvez liberar esse valor para você." E vai ter todo esse processo igual, seja para mais um comprovante que comprove mais dinheiro quanto comprove menos.

**Vinicius Rodrigues:** Então, mas a trigger para poder a gente reprficar vai vir da análise de renda, porque a análise de renda que é aqui que a gente confirma aquela nova renda.

**Renan Santos:** Ah, sim, sim, entendi o ponto. O comercial vai tá alterando a renda manualmente ali, sem comprovação nenhuma.

**Vinicius Rodrigues:** Não, ele não vai alterar, ele vai instruir o cara a conseguir comprovar uma renda maior.

  
  

### **01:20:25**

  

**Vinicius Rodrigues:** Mas quem dá o aval que aquela renda realmente tá aprovada é aqui, né, na análise de renda.

**Renan Santos:** Mas a edição de a edição de renda do comercial não é editar direto na na lap.

**Vinicius Rodrigues:** Então essa, então por isso que a gente vai ter que conversar de novo, porque de fato precisa alterar alguma coisa, porque quem quem comprova a renda é é análise de renda. comercial não deveria ter o poder de de botar uma renda aleatória pro cliente.

**Renan Santos:** Se isso tá no escopo, tá?

**Marcelo Rodrigues (Marcelinho):** Ué,

**Renan Santos:** No comercial poder ter a renda do cliente,

**Marcelo Rodrigues (Marcelinho):** é a edição de renda que a gente tava falando.

**Renan Santos:** edição de renda.

**Vinicius Rodrigues:** Então,

**Renan Santos:** É isso.

**Vinicius Rodrigues:** mas mas pegou o contexto aqui, quem quem dá o aval que aquela renda tá OK, é a é que a renda confirmada.

**Renan Santos:** Análise É análise de crédito, cara.

**Marcelo Rodrigues (Marcelinho):** para nós de renda.

**Vinicius Rodrigues:** A na análise renda.

**Renan Santos:** Não, não. Quando o comercial, quando o comercial alterar renda, eu vou para análise de crédito, não análise de renda, né?

  
  

### **01:21:09**

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Não, mas Да.

**Marcelo Rodrigues (Marcelinho):** mas só por só para para recalcular. Primeiro você tem que aprovar a renda, né, para depois ir para crédito ou não?

**Renan Santos:** Então, não sei.

**Marcelo Rodrigues (Marcelinho):** Você precisa comprovar a tua renda primeiro,

**Renan Santos:** No fluxo hoje, o fluxo hoje,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** na verdade, só roda renditas de novo. Ele roda renditas para ver se exento,

**Marcelo Rodrigues (Marcelinho):** Então, só rodo renditas,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** mas esse é um um bug hoje lá,

**Renan Santos:** Sim,

**Marcelo Rodrigues (Marcelinho):** porque rodo renditas,

**Renan Santos:** sim.

**Marcelo Rodrigues (Marcelinho):** aí você precisa recalcular a oferta depois.

**Renan Santos:** É, e o time de crédito falou que o ideal seria rodar análise de crédito de novo,

**Marcelo Rodrigues (Marcelinho):** Isso porque pode Isso exato.

**Renan Santos:** automática mesmo.

**Vinicius Rodrigues:** Isso.

**Renan Santos:** Então, se comercial altera,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** a gente pode colocar no meio, igual o Marcelinho falou, quando o comercial alterar a oferta, ao invés de eu alterar a oferta, comercial alterar renda,

**Marcelo Rodrigues (Marcelinho):** renda

  
  

### **01:21:48**

  

**Renan Santos:** ao invés de eu já ir direto paraa análise de crédito, eu abrir uma tarefa de renda.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** Abre uma tarefa de Não,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Análise de renda que a renda

**Vinicius Rodrigues:** não. Sim,

**Renan Santos:** não, análise,

**Vinicius Rodrigues:** é isso mesmo.

**Renan Santos:** não, de análise de customer, customer subir essa renda.

**Marcelo Rodrigues (Marcelinho):** não.

**Vinicius Rodrigues:** No,

**Marcelo Rodrigues (Marcelinho):** Beleza. Ele sobe a renda,

**Vinicius Rodrigues:** na

**Marcelo Rodrigues (Marcelinho):** mas tem que validar.

**Renan Santos:** Isso daí vai todo o processo que é igual o que tá aqui.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Aí eu concordo.

**Marcelo Rodrigues (Marcelinho):** Só depois você calcula a análise de crédito.

**Renan Santos:** Isso daí sim. Beleza. Só que a edição de renda que eles estão esperando não é isso, tá? Só para ficar claro, eles estão esperando que eu vou editar a renda, vai rodar uma área de crédito naquela renda e dá. Depois vai ver se precisa comprovante ou não, porque pode ser que eu edite a renda, não precisa de comprovante, entendeu?

  
  

### **01:22:20**

  

**Renan Santos:** Não obrigatória, não é obrigatório que o fato de alterar renda seja, o cliente precise me eh enviar um comprovante, justamente por causa do renditas. Eu posso rodar o renditas de novo e naquele valor novo de renda que alguém colocou ali, o renditas passou.

**Marcelo Rodrigues (Marcelinho):** Não, beleza. É a chain.

**Renan Santos:** Foi isso?

**Marcelo Rodrigues (Marcelinho):** É o ponto. Ah, entendi. Ele não entendia análise, né?

**Renan Santos:** Então eu não preciso comprovar para editar a renda.

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Renan Santos:** Eu edito a renda,

**Marcelo Rodrigues (Marcelinho):** Aí o reason cai por água baixo.

**Renan Santos:** isso. Edito a renda, rodo o rendidas. Se o renditas falar que precisa comprovante, vai. Se ele falar que não precisa, segue. Só que como eu editei a renda para surtir um efeito pro cliente de fato, eu tenho que rodar na área de crédito de novo e refazer todo esse processo aqui.

**Vinicius Rodrigues:** Ja.

**Renan Santos:** Senão não faz diferença nenhuma botar uma renda maior igual a gente tá fazendo, renda confirmada. Confirma uma renda maior, não assim.

  
  

### **01:23:05**

  

**Marcelo Rodrigues (Marcelinho):** E mas você quebrou essa solução aí. Então é porque se ele é isento,

**Vinicius Rodrigues:** quebrou.

**Marcelo Rodrigues (Marcelinho):** se você troca a renda,

**Renan Santos:** Vai

**Marcelo Rodrigues (Marcelinho):** ele vê que é isento, ele não vai chamar esse cara aí para validar a renda. Análise de renda não vai acontecer.

**Vinicius Rodrigues:** Mas é porque é porque esse cenário aqui é o cenário em que

**Renan Santos:** ser diferente.

**Vinicius Rodrigues:** a a a o cliente não conseguiu comprovar a renda que ele informou. Aí eles descem a renda.

**Renan Santos:** Aqui o cliente já não é isento de renda.

**Vinicius Rodrigues:** Isso já não é.

**Marcelo Rodrigues (Marcelinho):** Certo.

**Vinicius Rodrigues:** Aí,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** pô, vai ter que diminuir, tá? Você não conseguiu comprovar os 10.000 que você comentou, você provou sete, aí o time, o time de formalização altera para sete. A gente tem que reprficar baseado no sete.

**Renan Santos:** Isso. Então,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** no cenário do comercial, eu também tenho que reprficar, eu tenho que rodar o renditas.

  
  

### **01:23:49**

  

**Renan Santos:** De qualquer forma, o Renditas pode dar isento ou não.

**Vinicius Rodrigues:** 100 isso,

**Renan Santos:** Ele dando isento, se ele der isento, teoricamente a gente deveria repricar ali. Eu deveria rodar na área de crédito,

**Vinicius Rodrigues:** isso.

**Renan Santos:** fazer toda a repressão.

**Vinicius Rodrigues:** B Uhum.

**Renan Santos:** automática. Se ele não der isento, aí não precisa reprficar porque ele vai cair nesse fluxo de comprovante primeiro. E aqui que a gente confirma se vai precisar repassificar ou não,

**Marcelo Rodrigues (Marcelinho):** Então, mas aí ele fez análise de renda, viu que tá baixo, pendenciou, recalculou. pro cliente selecionar a oferta, certo? De novo.

**Renan Santos:** certo?

**Vinicius Rodrigues:** Uhum. Mas é pode falar

**Marcelo Rodrigues (Marcelinho):** Aí entendi.

**Renan Santos:** Pode cair pro comercial e o comercial a gente tá rendo de novo.

**Marcelo Rodrigues (Marcelinho):** Ele só vai passar batido se a renda bater mesmo, né?

**Vinicius Rodrigues:** isso.

**Marcelo Rodrigues (Marcelinho):** Entendi. E aquele cenário que você quer fazer opção lá é quando? Não lembro.

**Renan Santos:** Ol nem a gente nem tá falando muito disso, tá?

  
  

### **01:24:39**

  

**Renan Santos:** Mas é o cliente que tá em contato com o comercial e pede quer mais dinheiro. É uma forma de Não é nem,

**Marcelo Rodrigues (Marcelinho):** Hum,

**Renan Santos:** né? É uma forma de conhecimento,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renan Santos:** né? Tipo, ah, eu não quero porque a parcela tá muito alta. Não, eh, não tenho, sei lá, só ten disponível 24 vezes, não consigo fazer em mais ou menos, sei lá. Ah, não, menos, né? Só tem 60, mas eu quero em menor parcela. Geralmente tá relacionado a comprometimento de renda. Se eu comprovar uma renda maior,

**Marcelo Rodrigues (Marcelinho):** Boa.

**Renan Santos:** eu conseguiria uma parcela diferente, sabe? Então, tem essas coisas que o comercial poderia fazer.

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** Não, mas aí funciona mesmo, né? Só que aí a treta é que não vai recalcular. A gente vai ter que rever o fluxo depois, mais para frente, né?

**Renan Santos:** Isso que daí é um problema lá da edição de dados. Quando for falar de edição de renda,

  
  

### **01:25:17**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** Efito.

**Renan Santos:** vai ter todo esse problema de reversificação que a gente tem que ter lá também.

**Marcelo Rodrigues (Marcelinho):** Uhum. Sim, sim. Entendi o ponto.

**Renan Santos:** Só que naquele caso, possivelmente o usuário sabe que a gente tá alterando a renda dele, que daí não precisaria ser uma pendência, sabe, para de oferta ou o próprio comercial já faria.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Acho que esse que é o é a dificuldade aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Mas ele vai ter que escolher uma uma oferta de qualquer forma.

**Renan Santos:** De

**Marcelo Rodrigues (Marcelinho):** Ó, tua condição vai ser essa. Qual que você quer?

**Renan Santos:** isso.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** O fato é deixar claro pro cliente que ele tem que escolher uma oferta nova.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** O que a gente tá deixando para deixar claro aqui, a gente tá refazendo todo o esquema com pendência

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Vinicius Rodrigues:** É, beleza, cara. Fechou. É, a talvez, talvez, talvez no futuro a gente tem que realmente eh, para não ter que fazer todo esse esse paranauí que a gente fez aqui, talvez entender se esse fluxo de esse refluxo deve vir sempre de uma pendência ou se também deve vir de outros cenários, como é o que aconteceu aqui.

  
  

### **01:26:14**

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** A gente tem que redesenhar aquela solução.

**Marcelo Rodrigues (Marcelinho):** No fundo,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** você tem uma pendência de edição de dados, porque teve a edição de dados ali na mesa de crédito, que nem você falou.

**Vinicius Rodrigues:** verdade. né? E que é o que você comentou, né,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** agora que eu falei que só tinha pendência de análise, mas tem uma uma pendência sistêmica, né? Uma pendência que o sistema identificou.

**Marcelo Rodrigues (Marcelinho):** sim. No fundo, quem desencadeou tudo foi esse daí, que aí você vai ter o motivo exato, mas na verdade mesmo, se você for ver, é uma de edição de dados.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** É. Aí a gente resolve na segunda, então na segunda mexida,

**Vinicius Rodrigues:** Beleza, fechou.

**Renan Santos:** Segunda que vem.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Fechou.

**Marcelo Rodrigues (Marcelinho):** segunda

**Renan Santos:** Boa.

**Vinicius Rodrigues:** 24.

**Renan Santos:** Não.

**Vinicius Rodrigues:** É, é só lembrando aqui, tá Renan, a gente negociou 24 horas com o Aí é que a gente falou assim, um dia para terminar, um dia, cara.

  
  

### **01:27:02**

  

**Vinicius Rodrigues:** Um dia pro Kimin,

**Marcelo Rodrigues (Marcelinho):** um dia

**Vinicius Rodrigues:** um dia. Só que aí eu até zoei no comentário, né? É 24 horas, não é um dia de trabalho, tem que saber negociar,

**Marcelo Rodrigues (Marcelinho):** três dias.

**Renan Santos:** 20 24 horas corrida

**Vinicius Rodrigues:** pô. 24 horas corrida, aí dá tempo. Inclusive aí, como aumentou o esculpa aqui, a gente vai ter que entender se vai se vai afetar aquele aquele estimativo lá, tá, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** É, com certeza.

**Vinicius Rodrigues:** Pode ser que pede de prazo pro dia 30,

**Renan Santos:** de prazo Vai

**Marcelo Rodrigues (Marcelinho):** Apertadaço,

**Vinicius Rodrigues:** na verdade.

**Marcelo Rodrigues (Marcelinho):** cara.

**Vinicius Rodrigues:** Oi,

**Marcelo Rodrigues (Marcelinho):** É, tá apertadaço porque a o Luiz saiu, o Gus vai chegar sem contexto, o Mate também vai chegar sem contexto até eles esquentarem os motores. A gente já chegou na segunda que vem.

**Renan Santos:** tá puxando.

**Vinicius Rodrigues:** e a gente tinha estimado dia 4, aí o Ronaldo chorou, não sei nem se ficou, ficou assim,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** né, pro dia 30, que o último dia do mês.

  
  

### **01:27:52**

  

**Marcelo Rodrigues (Marcelinho):** é, é porque a gente precisa aumentar, entendeu? Por isso que eles querem ser edição de dados pra gente aumentar o percentual lá.

**Renan Santos:** e a edição de dados, o que vai liberar esse percentual agora.

**Marcelo Rodrigues (Marcelinho):** Pois é, eu falei que o principal 80% era a edição de e-mail, que inclusive pingou um lead aqui já de edição de de e-mail lá de

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** telefone.

**Renan Santos:** É, eu não,

**Vinicius Rodrigues:** Pingou um só.

**Marcelo Rodrigues (Marcelinho):** Apareceu um até agora só.

**Vinicius Rodrigues:** Caramba.

**Marcelo Rodrigues (Marcelinho):** Só um.

**Vinicius Rodrigues:** Caramba. Sério?

**Marcelo Rodrigues (Marcelinho):** É o primeiro agora.

**Vinicius Rodrigues:** E esse é E esse é o 80% do volume de edição. É, é esse,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** rapaz do céu.

**Renan Santos:** eu vou eu vou pular para outro ali que eu já trazei.

**Marcelo Rodrigues (Marcelinho):** é sazonal, cara.

**Vinicius Rodrigues:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** Isso que é complicado.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Não é,

**Vinicius Rodrigues:** Vai lá, Renan.

**Marcelo Rodrigues (Marcelinho):** não é aí. Valeu.

  
  

### **01:28:27**

  

**Marcelo Rodrigues (Marcelinho):** É sazonal. Tipo,

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** teve uma época lá que, cara, um atrás do outro, atrás do outro, agora não, agora parou. Não sabe se é levas, entendeu? É meio difícil fazer essa análise. Parece que tem umas safras ali que gera esse tipo de pendência.

**Vinicius Rodrigues:** Hum. Pode ser, pode ser isso. A, a gente só tem que estar preparado, né?

**Marcelo Rodrigues (Marcelinho):** É, tá difícil, mas é isso.

**Vinicius Rodrigues:** Boa. Beleza. Só uma pergunta, eh, a, eh, Mari, o, o, o Luiz, o Luiz me perguntou se acho que o bloque ele comentou é o bloque do back end, se ele perguntou se eu já tinha avançado com back end para ele seguir com os pers deles do front de residência. Só que a gente a gente já tinha entendido que é indiferente, né? Front tá aqui, tá aqui. Só tenho só tenho que é que talvez o PR dele já liga em produção,

**Marcelo Rodrigues (Marcelinho):** Não, o front liga para isso.

**Vinicius Rodrigues:** né?

  
  

### **01:29:16**

  

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Para onde liga o botão.

**Vinicius Rodrigues:** por isso, cara, tinha que ser desassociado, porque senão perde ele vai ficar

**Marcelo Rodrigues (Marcelinho):** É, tem que deixar um if. E é que o PR dele é justamente só habilitar, não é?

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Ou não,

**Vinicius Rodrigues:** o PR dele já é de habilitar, ele já tinha o campo, o campo editável.

**Marcelo Rodrigues (Marcelinho):** não tenho certeza. Dá uma olhada. Será que era? É, mas é uma boa, né? Tipo do split, né? Qualquer coisa a gente bota um if aí, em merge para R dele.

**Vinicius Rodrigues:** Inclusive, a gente já até aprovou, a gente tá falando, meu Deus,

**Marcelo Rodrigues (Marcelinho):** Ah, já não lembro. É quanta coisa.

**Vinicius Rodrigues:** não muita coisa, cara, não tava nem fazendo ideia.

**Marcelo Rodrigues (Marcelinho):** A gente bota um if stage emergia, depois a gente liga, né?

**Vinicius Rodrigues:** E a ordem é primeiro back, depois front.

**Marcelo Rodrigues (Marcelinho):** É porque senão ele não vai responder ao step,

  
  

### **01:30:02**

  

**Vinicius Rodrigues:** Não vai perfeito não.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Boa. Tá sentido.

**Marcelo Rodrigues (Marcelinho):** O back é a prioridade.

**Vinicius Rodrigues:** Primeiro back.

**Marcelo Rodrigues (Marcelinho):** A gente tem que revisar todos de back. Deixa de fronte aí cantando um pouquinho.

**Vinicius Rodrigues:** Boa. Boa. Inclusive o do backend de residência. Tá, Marcelinho, eu te pinguei lá novamente.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Acho que as os comentários que deixou no PR eram mais dúvidas gerais.

**Marcelo Rodrigues (Marcelinho):** boa. Eu já tinha provado,

**Vinicius Rodrigues:** E aí não até que não,

**Marcelo Rodrigues (Marcelinho):** acho. Não tinha.

**Vinicius Rodrigues:** são três PRs.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Aí você e Mário,

**Marcelo Rodrigues (Marcelinho):** boa, boa,

**Vinicius Rodrigues:** se puderem aprovar lá,

**Marcelo Rodrigues (Marcelinho):** boa.

**Vinicius Rodrigues:** a gente segue com ele. Na sequência já liga o PR habilitar o Jardin em produção. E aí eu a gente dá sequência nos PRs do do Luís, então e aí amanhã talvez potencialmente a gente já tem residência no ar, tá? para conseguir também se livrar de algumas coisas para poder ficar mais tranquilo.

  
  

### **01:30:50**

  

**Marcelo Rodrigues (Marcelinho):** É, ele mandou até aqui dois PRs do orquestrador, né? Acho que são esses, não são? 520, 521.

**Vinicius Rodrigues:** 520. Mas será que são os meus? Ele quem ele? O Luís mandou.

**Marcelo Rodrigues (Marcelinho):** Luiz mandou no direct aqui falando, cara, consegue dar uma força aqui, ó, no resto de sexta-feira. Dois perros do orquestrador. Deixa eu ver. adicionar biometria no garantidor.

**Vinicius Rodrigues:** Ah, nossa, ele ele já pegou. É, ainda não precisava, né? Enfim.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** então o problema é isso,

**Vinicius Rodrigues:** pô.

**Marcelo Rodrigues (Marcelinho):** cara. A gente tinha que tá analisando uma página,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** mas aí não tem contexto e aí a gente não tinha preparado. A gente tá se tropeçando, tropeçando e tropeçando.

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** Tem definição de produto. Então a gente fazer workflow, cara, é difícil. Chegaremos lá.

**Vinicius Rodrigues:** Não, beleza. Vou vamos adiantar esse esse back end de residência então pro Luiz poder já habilitar os os PRs dele.

  
  

### **01:31:59**

  

**Vinicius Rodrigues:** Então, quando o Luiz subir já tá valendo, né? Aí já tem que sincronizar com a release ali pro pessoal.

**Marcelo Rodrigues (Marcelinho):** É O, mas isso do garantidor, né? A gente vai ligar quando garantidor?

**Vinicius Rodrigues:** Não, eu tô falando de residência ainda.

**Marcelo Rodrigues (Marcelinho):** Ah, residência. Ah, as de residência.

**Vinicius Rodrigues:** É garantidor.

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Vinicius Rodrigues:** Ixe,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** garantidor.

**Marcelo Rodrigues (Marcelinho):** eu vou jogar lá pra frente. Vou falar para ele aqui que nós vamos ver,

**Vinicius Rodrigues:** Pode jogar, cara. Pausou.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Tem muita. Mas garantidor enquanto enquanto for no orquestrador, tá OK? Tá, porque ele fica numa ele fica apartado ali numa cadeia apartada, então não tem problema.

**Marcelo Rodrigues (Marcelinho):** É, mas é parar para fazer review, entendeu? Então não leva tempo.

**Vinicius Rodrigues:** Ah, é? Aí é f\*\*\*.

**Marcelo Rodrigues (Marcelinho):** Então eu vou falar para ele, cara. Eh, putz, tá bem puxado aqui. Eh, vamos olhar amanhã.

  
  

### **01:32:45**

  

**Marcelo Rodrigues (Marcelinho):** OK. Paciência. gente corre atrás.

**Vinicius Rodrigues:** Boa. Acho que é isso então, né?

**Marcelo Rodrigues (Marcelinho):** Acho que é isso. Vamos lá. Vamos, vamos pra frente aí. Eu vou ver o que que eu consigo adiantar aqui também, porque eu tava na ponta aqui da das coisas, né? Vou deixar de lado meu PR aqui pra gente focar isso aí, senão a gente não vai fechar não, mano.

**Vinicius Rodrigues:** É, é bom fechar os bloquinhos, né, para ir avançando juntos.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Boa, fechou. Mas em paralelo já tá correndo aqui.

**Marcelo Rodrigues (Marcelinho):** deixa ver.

**Vinicius Rodrigues:** Logo logo a gente também já consegue trabalhar.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Ah, pera aí. Um, cara, falta um detalhe que eu não que eu não coloquei no escopo. É, a gente agora vai ter que passar a considerar a renda confirmada pros cálculos de pricing, senão nada, senão nada disso vai fazer sentido

**Marcelo Rodrigues (Marcelinho):** É, então a gente vai aí aqui, tá?

  
  

### **01:34:09**

  

**Marcelo Rodrigues (Marcelinho):** Eu tô em dúvida. A gente vai colocar renda confirmada ou a gente vai atualizar na ficha?

**Vinicius Rodrigues:** na na renda confirmada,

**Marcelo Rodrigues (Marcelinho):** A gente só vai utilizar a renda confirm.

**Vinicius Rodrigues:** na na na análise de renda, eles só podem editar o renda confirmada. A renda que o usuário colocou, ela ela ela ela é a é a referência. Se ele conseguiu provar mais do que aquilo, mantém aquela. Eles não mexem. Mas se eles perceberem que, na verdade, não, a renda dele é é menor, aí eles alteram renda confirmada. E é o renda confirmada que deve ser usado para as precificações, que é o que hoje não tá acontecendo, tá? Então,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** o mesmo cliente que

**Marcelo Rodrigues (Marcelinho):** mas por que não sobreescreve o mesmo campo? Eu confirmei a renda, eu quero gravar em cima. Por que não pode gravar em cima do renda informada?

**Vinicius Rodrigues:** porque eu não posso gravar. É, não sei, não sei se qual o motivo.

  
  

### **01:34:57**

  

**Vinicius Rodrigues:** Será que não é para ter um um um controle ali do do imperson do que o cliente forneceu?

**Marcelo Rodrigues (Marcelinho):** Por quê? Porque senão essa regrinha aí a gente vai ter que fazer em todos os pontos da esteira que consultar, né? Porque depois dessa renda confirmada é o que a gente vai usar lá na frente. Depois a gente passa essa informação para algum lugar.

**Vinicius Rodrigues:** Ô, então essa renda confirmada deveria ser só deveria ser a a o papel dela deveria ser ser usado para parametrizar pring apenas isso.

**Marcelo Rodrigues (Marcelinho):** Só só Vai.

**Vinicius Rodrigues:** E não é feito hoje. Isso. Ô Marcelinho, acho acho que não dá para sobrescrever o mesmo campo porque você vai perder a referência, né? Se amanhã alguém falar: "Pô, papai deu m\*\*\*\* aqui, ó, deu mais, deu um, deu um valor mais alto pro cliente". Aí se a gente escrever no renda do na renda informada, você não vai não vai dar para saber, tipo, a gente perdeu a referência de quanto que era de quanto o cliente falou que ganhava versus de quanto que o que o que formalização confirmou.

  
  

### **01:35:54**

  

**Marcelo Rodrigues (Marcelinho):** Mas dá, é só voltar no histórico da Lap.

**Vinicius Rodrigues:** Pois É,

**Marcelo Rodrigues (Marcelinho):** É que é difícil, né? M. Dá,

**Vinicius Rodrigues:** é difícil.

**Marcelo Rodrigues (Marcelinho):** o dado não é perdido, né?

**Vinicius Rodrigues:** Hã, mas eh mas você acha que não dá?

**Marcelo Rodrigues (Marcelinho):** É só olhar no step.

**Vinicius Rodrigues:** eh

**Marcelo Rodrigues (Marcelinho):** Qual que é a version que tá no step antes de a de ter mudança, antes da análise de renda, qual que era o valor do step? Na verdade, análise de renda pending, qual que era o número do step? Tal. Beleza, pega qual que era a versão, né? Versão 15. Versão 15. Como é que tá o dado lá? Tá assim. Você consegue ver? O step referencia qual é a versão que tava da LAP.

**Vinicius Rodrigues:** sim. É, mas será que né de forma inferita dá para saber, né?

**Marcelo Rodrigues (Marcelinho):** É só não é fácil de

**Vinicius Rodrigues:** Mas será que a plataforma não foi construída para justamente você ter essa diferenciação?

  
  

### **01:36:44**

  

**Marcelo Rodrigues (Marcelinho):** Ah, mas a gente vai ficar multiplicando o campo, entendeu? Aí eu tenho renda inferida, renda não sei o quê, renda não sei o que lá. E qual campo que eu uso? Não sei, a renda que a gente atualiza a ficha com a renda e pronto. Não sei que precisa segregar a renda inferida, nada.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** Tipo,

**Vinicius Rodrigues:** E aí?

**Marcelo Rodrigues (Marcelinho):** ele confirmou uma análise, entendeu? Não sei porque que tem que ficar variando tanto, porque aí você tem outro problema. Você pode escorregar nesse bug aí. Se a gente não faz esse if maroto aí para mandar para pring, como é que ele faz?

**Vinicius Rodrigues:** Não é, não sei. É, é porque para pring você na hora que você, você viu que lá a gente pega o first new lá, né? É o que aparecer na frente. A gente daria prioridade pro renda informada. Se não houver renda, a renda informada, ó, renda confirmada.

**Marcelo Rodrigues (Marcelinho):** firmadas.

  
  

### **01:37:32**

  

**Vinicius Rodrigues:** Se não houver a renda informada, se não houver nenhum dos dois,

**Marcelo Rodrigues (Marcelinho):** Entendi,

**Vinicius Rodrigues:** aí capota porque não tem, não declarou renda.

**Marcelo Rodrigues (Marcelinho):** cara. Eu posso ajudar com esse então, porque eu tava justamente com cadê? Aqui, ó. correção, leitura de renda. Ó, eu tava com ele tudo certinho, ó. Inclusive, ó, para fazer aquele jeito mais simples, é só editar a solução para fazer esse jeito mais complexo, que é fazer o a precedência antes. Lembra que eu ia trocar o fort pelo

**Vinicius Rodrigues:** Ah, é, pode seguir com a, então acho que dá para seguir com a precedência. Precedência já resolve. resolve inclusive o bug que tem hoje, que é hoje a gente tá dando mais dinheiro. Hoje a gente tá dando um limite maior do que deveria, tá?

**Marcelo Rodrigues (Marcelinho):** é,

**Vinicius Rodrigues:** Se parar para pensar.

**Marcelo Rodrigues (Marcelinho):** né? Deixa eu perguntar aqui se já tem. É, deixa eu ver se já tem card no giro aqui. Já não lembro se eu criei ou não.

**Vinicius Rodrigues:** Ih, rapaz, o pessoal já tá querendo reverter a solução lá de F divergente, hein? É, coitado da da É da Ah,

**Marcelo Rodrigues (Marcelinho):** Querendo reverter por quê?

**Vinicius Rodrigues:** o lance daáa, né? Porque é que a gente ficou de teve numa solução,

**Marcelo Rodrigues (Marcelinho):** Ah, de novo lá, né?

**Vinicius Rodrigues:** né? A na zero contexto, enfim. A gente, o Ronaldo deu um ping ali falando que tava que reuniu com a gente para discutir esse problema, mas não deu uma alternativa. Enfim,

**Marcelo Rodrigues (Marcelinho):** É outro outra treta,

**Vinicius Rodrigues:** é, é, é outra.

**Marcelo Rodrigues (Marcelinho):** mas eu vou dar continuidade nesse aqui, então, cara.

**Vinicius Rodrigues:** Beleza, fechou. Pode ser.

**Marcelo Rodrigues (Marcelinho):** Vou pedir para criar lá.

**Vinicius Rodrigues:** Beleza,

**Marcelo Rodrigues (Marcelinho):** Fechou, então. Valeu, pessoal.

**Vinicius Rodrigues:** valeu, gente. Tem mais?

  
  

### **A transcrição foi encerrada após 01:39:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr