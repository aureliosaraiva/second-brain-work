# **ð Observações**  

 out. 19, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjEwMTlUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?usp=drive_web&tab=t.xeny8joobrq8) 

  
  

### **Resumo**

Revisão arquitetural do garantidor com alinhamento de fluxos e validações e contratos  
  
**Visão Macro e Erros**  
Implementação da Fase 1 e gerenciamento de filas de reprocessamento.  
  
**Análises e Políticas**  
Validação de titularidade do veículo e tratamento de erros do garantidor.  
  
**Contratos e Conversão**  
Geração de links de assinatura e desafios de conversão.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação e tratamento de CPF do garantidor** O fluxo de verificação do CPF do garantidor em relação ao proprietário do veículo e o tratamento de eventuais divergências foram deferidos para validação com o time de risco.

  

## **Alinhada**

  - **Definição do nome da etapa do garantidor** Ficou acordado utilizar a nomenclatura específica baseada no enum (colateral garantor) para a etapa do garantidor, mantendo a especificidade em vez de criar um modelo genérico de participantes neste momento.
  - **Tratamento de erros na validação de residência** Acordou-se que, caso ocorra um erro na validação de residência do garantidor, o fluxo seguirá o mesmo comportamento do status rejeitado, exigindo a coleta do documento para evitar que o processo fique travado.
  - **Execução paralela de etapas e validações** Ficou alinhado que as etapas de validação de skip rodarão em paralelo com as etapas obrigatórias logo após a conclusão da coleta de dados pessoais.
  - **Abordagem do contato comercial na versão V0** Decidiu-se que a versão V0 não terá caracterização comercial automática, contando com orientações em tela para que o cliente entre em contato via WhatsApp.
  - **Consolidação da tarefa única de contrato** A equipe alinhou a utilização de uma única tarefa de contrato no layout para gerar links distintos por signatário.

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Verificar Política PEP: Confirmar com a equipe de política se a verificação de PEP para o garantidor deve ser incluída no processo.
  - \[Mateus Alcova\] Atualizar Tags LAP: Alterar a feature de tags na LAP para permitir a adição de tags de forma posterior à criação da proposta.
  - \[Mateus Alcova\] Remover PEP Cadastro: Remover o campo de PEP do cadastro de dados pessoais do garantidor conforme discutido.
  - \[Mateus Alcova\] Alinhar Política Residência: Alinhar com a equipe da política de residência se é necessário algum parâmetro adicional para identificar que a solicitação é para o garantidor.
  - \[Mateus Alcova\] Cadastrar vínculos: Cadastrar novos tipos de vínculo em Person. Registrar novas opções de relacionamento no sistema para atender às regras de comprovantes.
  - \[Erika Miwa Takahama\] Mapear vínculos: Mapear cenários de garantidor sem vínculo com o time comercial. Definir procedimentos para casos onde o vínculo não é identificado automaticamente.
  - \[Erika Miwa Takahama\] Verificar descarte manual: Verificar se já existe uma lista de motivos de descarte manual no código. Confirmar a existência da funcionalidade para evitar retrabalho.
  - \[Mateus Alcova\] Definir evento biometria: Definir a escuta técnica para o evento de biometria. Identificar como o sistema deve processar a conclusão da etapa de biometria pelo usuário.
  - \[Erika Miwa Takahama\] Enviar link Miro: Compartilhar o link do fluxo de garantidor no Miro. Enviar o desenho das políticas de garantidor para acesso dos participantes.
  - \[O grupo\] Mapear erros: Mapear possíveis erros no fluxo de garantidor. Documentar as ações necessárias para o tratamento de falhas durante o processo.
  - \[Mateus Alcova\] Discutir validação garantidor: Consultar Adriel e Dalton sobre a necessidade de validar o CPF do garantidor durante o cadastro. Confirmar se a verificação deve ocorrer antes da criação da entidade.
  - \[Erika Miwa Takahama\] Atualizar links contrato: Adicionar os links de assinatura individual para o proponente e garantidor no protótipo do Figma. Ajustar a visualização para permitir a cópia dos links pelo consultor.
  - \[O grupo\] Agendar reunião refinamento: Marcar uma reunião de alinhamento para quarta feira para revisar o desenho final da esteira. Apresentar os pontos de definição e o fluxo atualizado.

  
  

### **Detalhes**

**Avaliação de Ferramentas de Inteligência Artificial**: Renan Santos relatou problemas ao utilizar um modelo de inteligência artificial específico para gerar resumos, apontando que a ferramenta gerava textos excessivamente longos e lia transcrições desnecessárias. Marcelo Rodrigues (Marcelinho) argumentou que a ferramenta é inteligente e operacional quando recebe instruções claras ([00:00:47](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.delahcqf1k52)) ([00:02:20](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.ccq5oio7u04a)), enquanto Renan Santos defendeu o uso de outro modelo para tarefas semelhantes. Mateus Alcova ponderou sobre os níveis de esforço configurados nas ferramentas ([00:01:47](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.8zn2zrvns8jw)). Marcelo Rodrigues (Marcelinho) acrescentou que usa preferencialmente o modelo citado para todas as tarefas ([00:02:20](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.ccq5oio7u04a)), em contraponto às críticas de Renan Santos e aos relatos de Mateus Alcova sobre comportamentos inesperados de outros modelos. O grupo encerrou a discussão para iniciar a pauta principal da reunião ([00:02:49](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.3zr1ulv5h290)).

-----

**Apresentação da Visão Macro do Garantidor e Fase 1**: Mateus Alcova apresentou um material estruturado em quatro fases para a visão macro do garantidor, destacando que a primeira fase (gatilho) ocorre quando a política de validação de propriedade do veículo (\`vehicle ownership validation\`) retorna rejeitada ([00:02:49](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.3zr1ulv5h290)). A proposta consiste em marcar a aplicação LAP com a tag correspondente ao garantidor e atualizar o status para rejeitado, permitindo que o orquestrador processe o fluxo ([00:03:57](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.slj71mm2rhkr)). Mateus Alcova detalhou que o fluxo anterior consistia em descartar a proposta, prática que será interrompida ([00:05:58](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.iehj4f1qv2n6)).

-----

**Tratamento de Erros e Fila de Reprocessamento**: Marcelo Rodrigues (Marcelinho) apontou que, atualmente, propostas com status de erro são ignoradas pelo orquestrador e deixadas estagnadas. Gustavo Bertolino explicou que existe um mecanismo externo ao orquestrador, implementado por Renato, que direciona propostas com erro para uma fila de reprocessamento (DLQ) para reexecutá-las automaticamente como pendentes ([00:05:13](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.kmawea9v7mis)). Mateus Alcova avaliou positivamente a existência desse mecanismo de quarentena ([00:05:58](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.iehj4f1qv2n6)).

-----

**Criação de Steps e Atualização de Tags na LAP**: Mateus Alcova explicou que o orquestrador iniciará um procedimento assíncrono com cinco novos passos, começando pela coleta de dados pessoais e criação de pessoa para o garantidor. Vinicius Rodrigues esclareceu que a funcionalidade de tags na LAP atualmente só gera tags na criação da aplicação, exigindo uma alteração para permitir a adição de tags de forma posterior ([00:06:56](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.qn3jd1mpqvwk)).

-----

**Fase 2 - Coleta de Dados Pessoais e Validação de Campos**: Mateus Alcova detalhou a segunda fase, onde o setor comercial preenche os dados pessoais do garantidor, realizando a atualização na entidade de pessoa em vez de buscar novos dados. Erika Miwa Takahama e Mateus Alcova discutiram a inclusão de campos como profissão e pessoa politicamente exposta (PEP), concluindo com o apoio de Renan Santos que a profissão não é necessária pois o garantidor não complementa renda em operações de automóveis, mas a verificação de PEP deve ser confirmada na política específica de garantidores ([00:08:15](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.fihgutgv9u5o)) ([00:09:57](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.mesnrnnkia6v)).

-----

**Definição do Nome do Step e Análise de Reutilização para Home**: Renan Santos questionou se o nome "Guarantor" é adequado para o passo, sugerindo um nome mais genérico como "participante" para eventual reaproveitamento no contexto de home ([00:11:02](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.uxwb343623mp)) ([00:14:16](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.k59r4r7ousyd)). Erika Miwa Takahama e Marcelo Rodrigues (Marcelinho) ponderaram que no contexto de home os papéis e limites de participantes são diferentes ([00:11:02](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.uxwb343623mp)) ([00:12:43](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.tkcwczm0xc3y)), e Vinicius Rodrigues afirmou que dificilmente o passo será reaproveitado devido à especificidade dos contextos ([00:14:16](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.k59r4r7ousyd)).

-----

**Alinhamento sobre Tipos de Participantes na LAP**: Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues detalharam que a LAP possui três tipos específicos de participantes no cadastro de pessoas: principal, devedor solidário (\`solidary debitor\`) e garantidor colateral (\`colateral guarantor\`) ([00:15:10](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.aiityzlsj240)) ([00:17:25](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.30v3s32ppvpp)). Renan Santos concordou em seguir com a nomenclatura específica da aplicação (\`colateral\_guarantor\`) para evitar bloqueios temporários e garantir alinhamento com o sistema atual ([00:16:46](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.fkopreecxub3)) ([00:18:12](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.btz8j3o7jen5)).

-----

**Discussão sobre Granularidade de Steps por Papel**: Vinicius Rodrigues e Renan Santos debateram se os passos deveriam ser genéricos para múltiplos participantes ou específicos por papel ([00:18:12](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.btz8j3o7jen5)). Marcelo Rodrigues (Marcelinho) argumentou que a especificidade por papel é necessária do ponto de vista de negócio para rastrear falhas e gargalos específicos, como a ausência de dados de um devedor solidário em comparação a um garantidor ([00:19:56](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.in9hzzaibxr5)). Após divergências sobre a modelagem, Renan Santos sugeriu manter a especificidade atual para não travar o andamento das tarefas ([00:24:15](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.en4t40rxjpzk)).

-----

**Política Dinâmica de Residência e Validação**: Mateus Alcova abordou o acionamento da política dinâmica de residência para o garantidor, confirmada por Vinicius Rodrigues e Renan Santos como reutilizável ([00:25:04](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.wfwkyww9vmy0)). Vinicius Rodrigues complementou que o sistema envia o identificador pessoal da aplicação (\`Personal ID\`), fornecendo insumos suficientes para a política identificar o papel da pessoa parametrizada. Gustavo Bertolino e Renan Santos discutiram se a coleta de comprovante de residência deveria usar o mesmo passo existente, decidindo mantê-lo separado para evitar confusão na interface do cliente ([00:26:43](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.g43uvqo8xss4)).

-----

**Tratamento de Zona Cinzenta e Erros no Comprovante de Residência**: Mateus Alcova questionou o procedimento caso o comprovante de residência retorne zona cinzenta (\`gray zone\`) ou erro ([00:27:42](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.kl1m8x8mjfhh)). Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues esclareceram que a política não retorna zona cinzenta, apenas aprovação ou rejeição ([00:28:40](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.23cxs24tkpvu)). Renan Santos determinou que, em caso de erro, o fluxo deve seguir o mesmo procedimento de rejeição, enviando a tarefa para coleta manual pelo comercial, em vez de deixar o processo estagnado ([00:29:13](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.uo9shmv4359g)).

-----

**Definição do Vínculo entre Garantidor e Solicitante**: Mateus Alcova apresentou o passo referente ao vínculo entre o garantidor e o solicitante, baseado nas regras mapeadas por Erika Miwa Takahama através de um campo de seleção ([00:29:50](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.y0v3572niodw)). Renan Santos e Erika Miwa Takahama identificaram que vínculos inválidos exigem o descarte da proposta, sendo necessário verificar a existência de motivos específicos de descarte no código comercial ([00:30:58](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.27xrtay7339e)). Vinicius Rodrigues e Mateus Alcova confirmaram a necessidade de criar um passo específico para verificar o comprovante de vínculo ([00:33:50](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.392js8lm17e4)).

-----

**Coleta de Biometria e Documentoscopia**: Mateus Alcova explicou que, após a validação do vínculo, o fluxo avança para a biometria (\`Biometric Collecting\`) com regras de intenção e expiração de 7 dias ([00:34:40](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.9zy70ur57amt)). Mateus Alcova apontou pendências técnicas sobre como escutar eventos de conclusão da biometria. Em seguida, o comercial solicita as fotos de documentoscopia pelo backoffice e finaliza o passo correspondente ([00:35:54](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.av6xzkhh5c05)).

-----

**Execução em Paralelo das Etapas e Contato Comercial (Carterização)**: Renan Santos e Vinicius Rodrigues discutiram a ordem de execução dos passos, concluindo que as validações de isenção podem rodar em paralelo com as etapas obrigatórias (biometria e documentoscopia) após a criação da pessoa ([00:37:09](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.4yj4rn1ipoq3)). Sobre a carterização comercial na versão inicial (V0), Renan Santos esclareceu que não haverá atribuição automática proativa, mas sim informações na interface para a clientela entrar em contato via WhatsApp ([00:39:24](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.wuwy9y1thw1t)). Vinicius Rodrigues questionou a dependência da proatividade da clientela, mas o grupo alinhou que não haverá passo comercial automatizado nesta etapa ([00:41:20](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.4juloxsswzk8)) ([00:43:43](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.f2p06eb3fvms)).

-----

**Fase 3 - Execução das Políticas de Análise do Garantidor**: Mateus Alcova detalhou a terceira fase focada nas análises e políticas do garantidor, alinhando que a execução ocorre quando as pastas do solicitante e do garantidor estiverem fechadas. Mateus Alcova especificou que, caso o crédito principal do solicitante seja rejeitado, a proposta é descartada imediatamente sem seguir para as políticas do garantidor ([00:44:31](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.8qeefa5cmvd7)).

-----

**Arquitetura do Orquestrador e Sincronização de Pastas**: Renan Santos, Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues e Gustavo Bertolino debateram a modelagem técnica no orquestrador sobre como unificar e sincronizar os dados do solicitante e do garantidor antes da análise de formalização ([00:46:56](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.8jh5lm9x7wjm)). Marcelo Rodrigues (Marcelinho) sugeriu o uso de variáveis em memória na classe do fluxo para armazenar flags de controle, enquanto Vinicius Rodrigues e Renan Santos discutiram o uso de procedimentos assíncronos e junções paralelas (\`joins\`) ([00:49:44](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.y6nc3k81pgxg)) ([00:52:10](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.ns9r05y55mfe)). Ao final, Erika Miwa Takahama validou através de um diagrama no Miro que a análise de formalização do garantidor deve consolidar todas as etapas antes de prosseguir para a política de crédito ([00:57:48](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.2dtfg6f8b77s)).

-----

**Fluxo de Rejeição de Análise e Garantidor**: Mateus Alcova e Renan Santos discutiram o fluxo aplicável caso a análise seja rejeitada, avaliando se o processo deve ser descartado ou se há troca de garantidor. Vinicius Rodrigues ponderou que a troca de garantidor envolve a alteração da própria garantia, sendo um processo complexo. Renan Santos concluiu que é viável manter o fluxo configurado, exigindo maior complexidade do orquestrador ([00:58:41](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.ityia1kavcb4)).

-----

**Validação de Titularidade do Veículo**: Vinicius Rodrigues e Renan Santos abordaram a necessidade de rodar novamente a política de titularidade para verificar se o CPF do garantidor bate com o CPF cadastrado no veículo. Marcelo Rodrigues (Marcelinho) ressaltou que deve ser uma análise distinta utilizando os dados do garantidor ([00:59:26](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.l72pq7j418ew)). Renan Santos pontuou que a política recebe a tupla de placa e CPF, sendo necessário passar o CPF do garantidor ([01:00:05](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.lizo2hf331ti)).

-----

**Momento e Tratamento da Validação do CPF do Garantidor**: Renan Santos, Erika Miwa Takahama e Vinicius Rodrigues debateram o comportamento do sistema caso o CPF do garantidor não bata com o do proprietário do veículo ([01:00:51](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.mimvm260r2x4)). Renan Santos indicou que seria preciso reabrir a tarefa inicial de dados do garantidor ou recriar a pessoa, gerando complexidade para remover o registro anterior da LAP ([01:01:41](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.86w7wlaktdaa)).

-----

**Consulta Automática e Prevenção de Fraudes na Validação**: Vinicius Rodrigues sugeriu expor o CPF do proprietário nos dados do ativo para o consultor, enquanto Renan Santos argumentou que essa informação já consta na saída da política de crédito ([01:02:23](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.9x4khwfwelwl)). Renan Santos propôs comparar automaticamente o CPF inserido com o retorno da política logo após a criação da pessoa, evitando reexecutar a política inteira e prevenindo fraudes em que o comercial tenta avançar com CPFs incorretos ([01:03:17](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.bmdeod34b55q)).

-----

**Feedback Online e Bloqueio de Cadastro Inválido**: Erika Miwa Takahama, Renan Santos e Marcelo Rodrigues (Marcelinho) alinharam que a verificação de propriedade deve ocorrer logo após o preenchimento dos dados do garantidor, impedindo que o cadastro incorreto seja gravado na base para fornecer feedback online imediato ([01:04:43](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.7svsr649iptd)). Vinicius Rodrigues sugeriu exibir uma mensagem clara indicando que o garantidor informado não é o proprietário do veículo, sem expor o CPF correto ([01:06:54](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.of6jvhxzv5wx)). Renan Santos concordou em alinhar com o time de risco sobre cenários de fontes desatualizadas ([01:07:31](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.cc9ph9gss0d)).

-----

**Tratamento de Fontes Desatualizadas e Consulta ao Risco**: Vinicius Rodrigues e Renan Santos discutiram casos em que fontes de dados públicas (como D+1 ou D+3) podem estar desatualizadas caso o veículo tenha sido transferido recentemente para o garantidor ([01:08:18](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.zgv9qmlhhqyy)). Marcelo Rodrigues (Marcelinho) sugeriu incluir um aviso na tela para que o consultor confirme se a compra foi recente. Renan Santos definiu que o tema deve ser validado com o time de risco, especificamente com Adriel Pacheco (Adri) e Dalton ([01:08:58](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.yrzr8ac4q8l0)).

-----

**Etapa de Contratos e Geração de IDs pela CXN**: Mateus Alcova apresentou a fase pós-análise de formalização, focando no contrato do cliente e do garantidor. Marcelo Rodrigues (Marcelinho) questionou se seria apenas um contrato, ao que Renan Santos esclareceu que a CXN gera um identificador (ID) diferente para cada signatário, embora a minuta do documento possa ser a mesma ([01:11:04](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.lvwz0dvvmm5h)). Os participantes concluíram que uma única etapa de contrato é suficiente, pois a ferramenta de assinatura gerencia os papéis adequadamente ([01:12:05](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.745n4jr9r3g1)).

-----

**Interface e Disponibilização de Links de Assinatura**: Erika Miwa Takahama e Renan Santos discutiram a necessidade de exibir links separados para cada signatário no portal do backoffice ([01:12:44](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.lpwffr4v1xgk)). Renan Santos explicou que a mesma chamada para o contrato gera múltiplos links que o consultor precisará acessar ([01:13:27](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.xsphwwkqk4tw)) ([01:15:39](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.ccsh5pywqbc7)). Erika Miwa Takahama planeja atualizar o layout no Figma para permitir a cópia individual dos links, contando com o apoio do time de contratos (onde Renato atua atualmente) para habilitar a visualização ([01:14:11](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.mkqgrsn1zclp)).

-----

**Desafios de Conversão de Leads e Comparação com a Esteira Antiga**: Renan Santos levantou um problema crítico relacionado às taxas de conversão em comparação com a esteira antiga, explicando que o sistema legado contorna barreiras permitindo edições ilimitadas de renda, enquanto a nova esteira restringe essa prática devido a custos e riscos ([01:18:07](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.89byalk7zf9l)). Renan Santos alertou que, para atingir as metas do programa de modernização, a equipe pode precisar flexibilizar certas regras para equiparar a conversão da esteira antiga ([01:18:57](https://docs.google.com/document/d/1O4SnwK5uusgEoTQCqWbDQJPORhSnkWqVwVomg_0rtG0/edit?ouid=108913238464406425154#heading=h.mvmq5bxpxdso)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=L7G2mWw4_bVLQg5L3-GCDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 19, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:47**

  

**Marcelo Rodrigues (Marcelinho):** E aí, Fati? Não mudou.

**Renan Santos:** Eu falei que eu não gosto do Sonetê, cara. Se é o problema dele.

**Marcelo Rodrigues (Marcelinho):** Ô louco, né?

**Renan Santos:** Ah, son louco. Pedi para ele fazer um resumo e trouxe p\*\*\* de um texto. Respondi para ele e falei assim: "Cara, teu resumo é maior que a conversa. Reduz, manda mais curto, tá louco? Sabe que resumo,

**Marcelo Rodrigues (Marcelinho):** Ко,

**Renan Santos:** pô? é que você tem que explicar muito certinho para ele. Eu eu falei para ele resumir uma conversa aí tinha uma trad da conversa, ele leu a tradu que eu não precisava, só queria resumir da conversa.

**Marcelo Rodrigues (Marcelinho):** mas ele foi completo.

**Renan Santos:** Aí eu pedi Mas não,

**Marcelo Rodrigues (Marcelinho):** Eu acho que todos os outros iam fazer isso.

**Renan Santos:** mas a não, pera aí, pera aí.

**Marcelo Rodrigues (Marcelinho):** O problema é que ele é muito inteligente.

**Renan Santos:** Eu falei, ó, resume a causa do problema discutido na trad. na t não, na conversa, né, que é a conversa que eu mandei que só tava falando da causa, que era a conversa com o Fernando,

  
  

### **00:01:47**

  

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** ela não era polatrédic,

**Marcelo Rodrigues (Marcelinho):** tá.

**Renan Santos:** pô. Se fosse o ópus, a resposta que ele não errava, tá ligado? Às vezes eu faço isso, cara. Eu duplico a mesma coisa pro só para ver se eu estou, se eu tô sendo eh exagerado com soni aqui dele ser burro ou se eu tô certo. E a maioria das vezes eu tô certo, sabe? Entendi.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** Sabe uma coisa que é importante também,

**Marcelo Rodrigues (Marcelinho):** mas

**Mateus Alcova:** Renan? O esforço, cara. Será que tá médio aí?

**Renan Santos:** Tá alto, cara.

**Mateus Alcova:** Tá alto?

**Renan Santos:** Tá alto.

**Mateus Alcova:** Caraca, velho. Não é possível.

**Renan Santos:** Eu uso son alto e o ópus médio.

**Mateus Alcova:** Talvez, cara, Sonet é muito mais para tarefas mesmo,

**Renan Santos:** É,

**Mateus Alcova:** mas sei lá.

**Renan Santos:** é que eu,

**Mateus Alcova:** Isso é uma tarefa também,

**Renan Santos:** cara,

**Mateus Alcova:** né?

**Renan Santos:** é exato.

**Mateus Alcova:** Vai lá,

**Renan Santos:** É que o Soni eu acho,

  
  

### **00:02:20**

  

**Marcelo Rodrigues (Marcelinho):** ele é avançado.

**Mateus Alcova:** resume.

**Renan Santos:** você tem, você tem que dar os comandos certo para ele,

**Marcelo Rodrigues (Marcelinho):** Eu só uso sonê,

**Renan Santos:** sabe?

**Mateus Alcova:** É,

**Renan Santos:** Deixar mais explícito assim.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** cara. Eu sou raramente eu uso outro. Eu uso o sonetê para tudo,

**Renan Santos:** Sério.

**Marcelo Rodrigues (Marcelinho):** cara. Desenvolve tudo, entrega tudo certinho.

**Renan Santos:** Não, mas desenvolver sim, cara. É o que eu falei, se você dar uma história pro son já certinha e pedir para ele desenvolver,

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** ele vai,

**Marcelo Rodrigues (Marcelinho):** sim.

**Renan Santos:** cara, ele segue a instrução. É o que ele falou, ele é operacional, ele segue a discussão certinho.

**Marcelo Rodrigues (Marcelinho):** Não, mas eu faço coisa com ele também.

**Renan Santos:** Os aqueles

**Mateus Alcova:** Ô louco, Marcelinho. Ô louco.

**Marcelo Rodrigues (Marcelinho):** Tudo,

**Mateus Alcova:** Então, com o Opos vai sim ficar bem melhor ainda,

**Marcelo Rodrigues (Marcelinho):** tudo cara.

**Mateus Alcova:** cara.

**Renan Santos:** noss fazos artefatos,

**Mateus Alcova:** Faz o teste aí pr você ver.

  
  

### **00:02:49**

  

**Mateus Alcova:** Umos, eu acho.

**Marcelo Rodrigues (Marcelinho):** O óculos eu acho pior.

**Renan Santos:** tudo que o senhor nê.

**Marcelo Rodrigues (Marcelinho):** Ou eu vou direto pro F. Cara, o eu já peguei o óculos, cara. Quando eu boto lá, nossa, ele que dá umas viajadas, ele bota inglês no meio da conversa.

**Renan Santos:** c\*\*\*\*\*\*,

**Marcelo Rodrigues (Marcelinho):** Parece o supla às vezes falando.

**Mateus Alcova:** Caraca, que loucura.

**Renan Santos:** parece.

**Mateus Alcova:** Bom, velho.

**Renan Santos:** Ele manda um papito no final mais que

**Marcelo Rodrigues (Marcelinho):** É só falta mandar o papiton tá falando português aí.

**Renan Santos:** deixa

**Marcelo Rodrigues (Marcelinho):** Mete inglês no meio. Caramba.

**Mateus Alcova:** Boa, galera, boa tarde. Eh, vocês já querem ir no começando? Que vocês acham? 5 minutos já.

**Marcelo Rodrigues (Marcelinho):** Pode ser.

**Mateus Alcova:** Bom, vamos lá, então. Eh, bom, eu desde sexta eu tô preparando esse material aqui, tá bom? Eh, o intuito dele é mais ser apresentável mesmo para vocês, numa visão mais macro sobre o garantidor, tá? Eh, ainda tem muitas pontas soltas, eh, com as subtesques ali, eu tô indo atrás de cada uma delas, né?

  
  

### **00:03:57**

  

**Mateus Alcova:** Tá sendo bem legal isso aí. Então eu aqui quero apresentar uma visão aqui de quatro fases eh sobre o garantidor em si. Eh, então vamos lá. O o gatilho, né, que é a primeira fase, é quando a nossa política de eh vehicle ownership validation, ela retorna rejected, né? Eh, então a gente a ideia é o quê? que a gente marque a lap com uma tag, eh, guaranter, acho que é isso assim que fala, eh, enfim. Eh, e também após isso atualize, né, a step continua fazendo a mesma coisa, né, para rejected. Eh, então daí o orquestrador ele vai ler, né, como rejected e aí tudo vai iniciar aqui, tá? Eh, então eu tentei trazer um fluxo aqui de como ficaria, né, um desenho, né? Basicamente aqui a gente tem os retornos da da política, né? Eh, hoje quando é erro a gente reexecuta de forma manual, né? Né, Marcelinho? Não lembro como está referente a isso, mas eu coloquei aqui que, tipo, executa de forma manual até não ler.

  
  

### **00:05:13**

  

**Marcelo Rodrigues (Marcelinho):** Erro, erro ele não lê. Erro ele deixa parado lá. Ele finge que não existe.

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Ele só ignora.

**Mateus Alcova:** Mas se se a gente reecutar eh reecutar colocando um pending, talvez.

**Marcelo Rodrigues (Marcelinho):** Então aí ele vai,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** eu vou dar ou approved ou rejected.

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** Aí sim ele segue.

**Mateus Alcova:** Aí,

**Marcelo Rodrigues (Marcelinho):** Mas o orquestrador, o a workflow weight lá no orquestrador ele não olha se o step, se o status é error.

**Mateus Alcova:** hum.

**Marcelo Rodrigues (Marcelinho):** Antes a gente olhava,

**Gustavo Bertolino:** Mas o,

**Mateus Alcova:** Tá,

**Marcelo Rodrigues (Marcelinho):** né, para descartar.

**Mateus Alcova:** tá bom.

**Gustavo Bertolino:** mas eu acho que tem um processo ali na em AutoCheatus erro e depois coloca ele na fila de reprocesso ali, né?

**Marcelo Rodrigues (Marcelinho):** Boa. Tem isso também.

**Gustavo Bertolino:** Isso por fora do orquestrador. Então, o orquestrador de fato, ele não reage e fica ali esperando.

**Mateus Alcova:** Aguardando, né? Mas tem autoas,

**Gustavo Bertolino:** Mas a gente a gente tem um mecanismo ali,

  
  

### **00:05:58**

  

**Mateus Alcova:** tem um

**Gustavo Bertolino:** uma inteligência que acho que o Renato que implementou, que é quando esse status fica error, ele é cravado como error, né? Eh,

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** esse essa proposta em algum momento vai para essa fila de que é uma fila de DLQ, só que para reprocessamento.

**Mateus Alcova:** Ah, legal.

**Gustavo Bertolino:** Então ela vai ficar ela vai ficar retentando como se a gente reabrisse o mesmo step ali como pending para ele acionar de novo a execução. É,

**Mateus Alcova:** Legal demais.

**Gustavo Bertolino:** acho que alguma coisa de quarentena ou se eu não me engano.

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Gustavo Bertolino:** Verdade. M.

**Mateus Alcova:** Pô, legal demais. Beleza. Eh, bom, e aí o fluxo do garantidor, né, ele entra nesse caso aqui quando é rejected. Então, atualmente a gente só descarta, né, a proposta. Então, a gente vai parar de descartar a proposta. Eh, a gente vai marcar a LAP como uma tag. Eh, aqui entra questões de falha, né, que eu preciso eh entrar mais fundo nisso, né? falha a marcação da tag, o que fazer, esse esse tipo de coisa também.

  
  

### **00:06:56**

  

**Mateus Alcova:** Eh, e aí no no o orquestrador em si, eh, inicia ali um fluxo de ass procedury, eh, já com o step inicial, que é a coleta ali de dados pessoais, né, eh, do garantidor, né, e a criação da person dele. Eu vou explicar isso de forma posterior, tá? Então, eu criei um step só voltado para esse passo inicial. São, acho que ao todo, são cinco novos steps, tá? Contando esse. Eh, aí vocês podem trazer as considerações. Eu pensei nisso aqui, tá, pessoal? Porque a gente tem um audit que é bem legal, né? A gente consegue saber eh que foi tal pessoa que eh aprovou e consequentemente criou a persono mais, eh, ou deu update nela, né? tem esse caso novo agora. Eh, bom, eh, sobre o a tag em si, eh, eu conversei com o Vini, né, ele, eh, implementou a parte de tags na LAP, só que atualmente essa featur só só é gerada uma tag assim que a LAP é criada, né? Então aqui a gente vai ter que fazer uma alteração nessa fature, que é criar, adicionar uma tag pós a criação da LAP, né?

  
  

### **00:08:15**

  

**Mateus Alcova:** que é de forma posterior, né? Então aqui já tem as considerações do que muda. Eh, aá já trouxe aqui mapeado com o que eu já trouxe, tá? São os cards do Gira separados. Eh, até aqui tudo certo, essa fase um, então o início do fluxo, tá? Beleza? Eh, a fase dois aqui entra o o workflow ali, de certa forma do consultor, né, do da parte de crédito ali e tudo mais. C não eh comercial, desculpa, olha eu vacilando. Eh, e aí eu eh entre os dados pessoais, que nem eu falei, né? Então o consultor ele vai preencher ali eh endereço, tudo mais. Eh, profissão acho que não, né? E a deu uma viajada aqui, não lembro se tem profissão. Acho que não.

**Erika Miwa Takahama:** Professão não.

**Mateus Alcova:** Não é, ela deu uma viajada, tinha, ela tinha colocado o Pep também. Eu pedi para remover, mas como é dados pessoais, eu acho que ela deu uma viajada, mas eu vou remover. Eh,

**Renan Santos:** PEP não é não é um exemplo ruim,

  
  

### **00:09:22**

  

**Mateus Alcova:** beleza.

**Renan Santos:** tá? Porque se o garantidor é PEP,

**Mateus Alcova:** Eh,

**Renan Santos:** a gente não deveria saber. Normalmente é política que analisa,

**Mateus Alcova:** bom ponto,

**Erika Miwa Takahama:** M.

**Renan Santos:** mas eu não eu não sei se alguma política que tá no nosso,

**Erika Miwa Takahama:** M.

**Mateus Alcova:** né?

**Renan Santos:** talvez a política do garantidor lá, olhe, tem que confirmar com eles lá, tá? Ah,

**Mateus Alcova:** Beleza.

**Renan Santos:** por isso aquela roda mais pro final, né? Hoje a gente vê se é PEP já de crédito, se eu não me engano, só que como não passa crédito pro pro garantidor, talvez tenha que verificar lá nessa de garantidor, né? Na política de garantidor, né?

**Mateus Alcova:** Vou anotar aqui.

**Marcelo Rodrigues (Marcelinho):** Mas a gente não pede pro cliente isso, né?

**Renan Santos:** Não, não, não.

**Mateus Alcova:** É.

**Renan Santos:** Hoje não.

**Marcelo Rodrigues (Marcelinho):** Acho que o é o ponto aqui é o consultor preenchendo, né? Então aqui não, mas é um bom ponto para ver lá na política de contrato,

**Renan Santos:** Exato.

  
  

### **00:09:57**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Exato. Aqui, aqui não precisa mesmo,

**Mateus Alcova:** Ah.

**Renan Santos:** mas é bom para ver na política.

**Erika Miwa Takahama:** Será que talvez a profissão não veia aqui porque a profissão importava pra renda instável ou estável?

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renan Santos:** Não, porque não,

**Marcelo Rodrigues (Marcelinho):** No principal,

**Renan Santos:** o o garantidor não complementa a renda aqui em alto,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** né? Então não faz diferença a profissão dele.

**Erika Miwa Takahama:** É verdade. É,

**Marcelo Rodrigues (Marcelinho):** É que talvez ele replicou do principal, não é? O principal realmente tem,

**Renan Santos:** Pode ser.

**Marcelo Rodrigues (Marcelinho):** né? E aqui garantidor não precisa mesmo.

**Mateus Alcova:** Boa. Eh, bom, beleza. Aí aqui, eh, o próprio comercial, né? eh, vai cadastrar, tudo OK. Eh, é criado a person o update, né, na person. A gente fechou martelo nisso hoje, né, não vai nem eh fazer aquela busca de dados, não vamos ir para essa linha e sim fazer o update, né? E eu cadastro, né, como participante na LAP, o Colateral Warter, guaranter, não sei falar, eh, o ID de person, né?

  
  

### **00:11:02**

  

**Mateus Alcova:** E aí consigo finalizar o step. Após a finalizando step, eh, o orquestrador daí já roda uma um processo automático ali, um step automático, eh, referente ao comprovante de residência, tá? Pode falar, Renan.

**Renan Santos:** Eh, vou prar para falar agora, cara, porque já tá na step aqui.

**Mateus Alcova:** Perfeito.

**Renan Santos:** Acho que Guarantor não é um bom nome para step, tá?

**Mateus Alcova:** Tá.

**Renan Santos:** Porque se a gente for usar a mesma step para quando for home, aí não sei se precisa. Quero abrir pro time aqui, tá? Porque em teoria a gente tem, a gente consegue criar steps diferentes para ver os diferentes. Só que no contexto de home eles, primeiro que eles não chamam de garantidor lá, não é necessariamente esse termo. E lá pode ter múltiplos, né? Eu acho que lá é só participantes,

**Mateus Alcova:** M.

**Renan Santos:** inclusive eles nem colocam um nome específico assim, né? São participantes da operação. Não sei se a gente precisaria se encar com a mesma coisa lá.

**Erika Miwa Takahama:** na operação ele chama de proponente.

  
  

### **00:11:54**

  

**Mateus Alcova:** Bom ponto.

**Erika Miwa Takahama:** Eu acho que

**Renan Santos:** Proponente é o solicitante, né?

**Gustavo Bertolino:** Ja. o solicitante, né, requisitante.

**Erika Miwa Takahama:** não. Ah, não. Calma.

**Renan Santos:** é que lá na prática os dois são solicitantes, eles estão solicitando junto. Eh, porque no esquema de home é muito comum ter dois donos de uma casa, né? Duas pessoas donos de uma casa e eles têm mais opção de de incluir questão de renda, você colocar mais pessoas para ter uma renda maior, para ter um comprometimento de renda menor no caso, né? Tipo, acho que é é questão de esqueci o nome que eles chamam lá, complementar, não é complementar renda, outro nome lá. Mas junta a renda de mais pessoas. Aí pode ter mais de duas. Eu tô falando duas aqui como dois donos, mas uma casa pode ter mais, eu acho, não sei. E lares podem ter mais só para poder complementar a renda. E eu acho que o princípio é o mesmo. A gente pede todos os dados, confirma com a pessoa se ela sabe que o nome dela tá ali.

  
  

### **00:12:43**

  

**Renan Santos:** Enfim, é a mesma pegada de garantidor, só que é para mais pessoas. Eu não sei os detalhes de home, tá? Quem vai conseguir ajudar é o Ronaldo.

**Marcelo Rodrigues (Marcelinho):** Mas,

**Renan Santos:** Acho que o por enquanto.

**Mateus Alcova:** Так. M.

**Marcelo Rodrigues (Marcelinho):** mas pensando como step não deveria ser separado mesmo para cada item,

**Renan Santos:** Então, não sei.

**Marcelo Rodrigues (Marcelinho):** porque se virar depois tela, como é que a gente separa uma coisa da outra, né? Porque eu vou ter o o garantidor, o devedor solidário lá que eles têm, tem vários nomes, né? Cada um vai ter sua tesca.

**Renan Santos:** Tá. Então, mas aí pense que cada um que eles não têm nomes. A gente tem um N possível de pessoas ali que participem. Eu não vou ter uma step underline um,

**Marcelo Rodrigues (Marcelinho):** Não, mas é fixo, né? Não, mas é fixo.

**Renan Santos:** não é fixa a quantidade. Pode ter de um a seis, sei lá. Eu sei qual que é o limite lá para Roma,

  
  

### **00:13:32**

  

**Marcelo Rodrigues (Marcelinho):** Ah, é a quantidade

**Renan Santos:** mas tem bastante. A quantidade tem uma certa quantidade que pode ter, ó, não sei quanto que é,

**Mateus Alcova:** M.

**Renan Santos:** mas enfim, só para revisar depois, tá? essa questão,

**Marcelo Rodrigues (Marcelinho):** já,

**Renan Santos:** se a gente for reaproveitar mais step para home, talvez ela tem que ser mais genérica, alguma coisa como.

**Marcelo Rodrigues (Marcelinho):** mas eu entendo que é por categoria, mais que tenha mais de um, porque uma coisa é garantidor, certo? Eu preenchi o garantidor. Se tem 10 ou se tem um, tanto faz pra gente. Se os 10 não estão preenchidos, não tá com kite.

**Renan Santos:** Eu acho isso.

**Marcelo Rodrigues (Marcelinho):** Mas é o mesmo stat.

**Renan Santos:** Eu concordo. Tem que ser uma STEP para todos, todas as pessoas,

**Marcelo Rodrigues (Marcelinho):** Mas da categoria,

**Renan Santos:** só que

**Marcelo Rodrigues (Marcelinho):** do garantidor, do não sei o quê. Porque uma coisa é o cliente fazendo, outra coisa é o garantidor fazendo.

**Renan Santos:** é, não sei se eu entendi, então.

  
  

### **00:14:16**

  

**Vinicius Rodrigues:** Mas eu acho que dificilmente a gente vai conseguir reaproveitar esse step para home, tá? É, é outro contexto. As pessoas, os participantes de home não necessariamente são garantidores. Eh, como um por exemplo, um imóvel pode ter mais de um dono e todo mundo entra como dono daquele imóvel. E fora fora as pessoas que entram para complementar a renda, né? Então assim, eh, os participantes podem entrar em momento diferentes da esteira, o que é diferente de autoecity, né? Auto entra quando a gente identifica que é o que que o cliente não é o titular, não é o dono do veículo. Então,

**Renan Santos:** Mas aí a gente poderia deixar genérico o nome para participantes, por exemplo, em vez de garantidor usar participantes no nome ali,

**Mateus Alcova:** Так.

**Renan Santos:** participantes residencation. automático, sabe? Que daí eu deixo mais genérico.

**Marcelo Rodrigues (Marcelinho):** O problema é que você vai agrupar num só, né? Porque o cliente também é participante.

**Renan Santos:** Então eu não sei se é um problema, né? Porque você vai ter uma step para cadastrar participantes.

  
  

### **00:15:10**

  

**Renan Santos:** Eu não preciso tomar step para cada um.

**Marcelo Rodrigues (Marcelinho):** Não, mas é um problema.

**Renan Santos:** Eu posso ter

**Marcelo Rodrigues (Marcelinho):** Hoje cliente separado. Hoje, por exemplo, a renda, subrenda, cliente é uma coisa, o garantidor é outra.

**Renan Santos:** não, isso que eu tô falando. Tipo, você pode ter uma step em que eu cadastro n pessoas. Aí a step de residence proof skip, ele vai saber que tem n pessoas para subir o documento de N, sabe?

**Marcelo Rodrigues (Marcelinho):** Então, mas daquela hole, entendeu? Daquele papel, ó, hoje só tem três tipos de participante, ó, na V1, principal, solidary debitor ou collateral garantor, inclusive, esse é o nome aqui, colateral garantor.

**Mateus Alcova:** Isso que é é isso aqui, né?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Mateus Alcova:** É o tipo que eu vou cadastrar em eh fazer,

**Marcelo Rodrigues (Marcelinho):** esse aí.

**Mateus Alcova:** quer dizer, na lap, né?

**Renan Santos:** Isso na Isso na lápis.

**Mateus Alcova:** É aí que eu vou isso,

**Renan Santos:** Tem só esses três.

**Mateus Alcova:** Renato.

**Marcelo Rodrigues (Marcelinho):** Lá p só esses três tem.

**Mateus Alcova:** Isso mesmo.

  
  

### **00:15:59**

  

**Vinicius Rodrigues:** Home ainda não usa não, ainda não usa esse recurso de participantes de pressão tá

**Renan Santos:** Ah, não uso.

**Marcelo Rodrigues (Marcelinho):** E solidary debitor não é é o que ele usa lá.

**Vinicius Rodrigues:** não, acho que acho que ele não consirmar, tá? Mas eu acho que acho que nem todos os participantes ainda ainda estão em persona.

**Renan Santos:** Ah, acho que eu entendi aqui, cara. Então, quem é dono da casa que vai entrar no crédito é é mais de um participante, porque é o rol participante, os dois são os dois solicitant são dois solicitantes, né? Não é que um é garantidor e o outro é é coisa, são dois solicitantes. O esse solidary debitor, que é a terceira lá, tipo complemento a renda, que é uma pessoa que não é necessariamente solicitante, mas tá entrando só para comprimento de renda. Provavelmente são documentos diferentes.

**Marcelo Rodrigues (Marcelinho):** Isso por papel, né? Uhum.

**Renan Santos:** Isso eles devem usar esses outros dois e não conotam guaran por exemplo. Mas então vamos, acho que segue com Guarunter,

**Marcelo Rodrigues (Marcelinho):** Exato.

  
  

### **00:16:46**

  

**Renan Santos:** então a gente deixa mais específico, cara. Acho que é mais fácil mesmo do que tentar prever como vai ser em nome, tá? No pior dos casos,

**Mateus Alcova:** Top,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** galera.

**Renan Santos:** a gente cria um genérico lá e depois só transporta os daqui para lá,

**Mateus Alcova:** Fechou.

**Marcelo Rodrigues (Marcelinho):** Eu não lembro o tamanho da da coisa,

**Renan Santos:** se sentido.

**Mateus Alcova:** Beleza. Bom, beleza.

**Marcelo Rodrigues (Marcelinho):** mas seria interessante seesse colateral garante.

**Mateus Alcova:** Ah, colocaria isso aqui a palavra inteira, né? E não só o warer. É isso.

**Marcelo Rodrigues (Marcelinho):** É, eu só não lembro se tem limite. Qual que é, qual que é o limite do tamanho do step?

**Mateus Alcova:** Já já tá gigante,

**Marcelo Rodrigues (Marcelinho):** Tá enorme,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Sim.

**Marcelo Rodrigues (Marcelinho):** Porque eu lembro que que antes tinha dois dois Garantor, até no cor era assim, tipo tinha Garantor e Colateral Garantor.

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** Tinha os dois nomes no forte

**Mateus Alcova:** Ah, putz.

  
  

### **00:17:25**

  

**Mateus Alcova:** Tá bom. Deixa eu anotar aqui.

**Vinicius Rodrigues:** É que tem tinha o avalista ainda podia.

**Marcelo Rodrigues (Marcelinho):** avalista.

**Vinicius Rodrigues:** É, é eh quando eu entrei aqui eu eu pirei com todo detalhe.

**Renan Santos:** Mas aí o,

**Vinicius Rodrigues:** O cara pode falar

**Renan Santos:** desculpa, o nome colátero aí a gente usa ele como, como é que fala no esqueci a palavra que não não.

**Vinicius Rodrigues:** garantia.

**Renan Santos:** Sim, mas a gente usa esse colátero por padrão porque a gente usa acet em acets, né? A gente não usa colátero. Colátero é usado em lanç, se eu não me engano, o termo colátero lá, eh,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** será que não vale traduzir para algo mais próximo?

**Marcelo Rodrigues (Marcelinho):** é o nome do Enum.

**Vinicius Rodrigues:** É bom ponto.

**Renan Santos:** Pros.

**Vinicius Rodrigues:** Что?

**Marcelo Rodrigues (Marcelinho):** É que é o nome do Enum. O Enum dentro da Lun application que é o participantes RLE, tem o Enum Role Principal Solidary Debitor e Colateral Garanter. São os três tipos que podem ter lá no no person na lista de person de participantes.

  
  

### **00:18:12**

  

**Renan Santos:** É, tá certo. Faz sentido. Melhor seguir o menu.

**Mateus Alcova:** Boa.

**Vinicius Rodrigues:** Mas o, mas o melhor mesmo eh, agora parando para pensar é que essas steps fossem por pessoa, né? Porque veja bem, eh, vamos supor que a gente tem amanhã a gente adiciona um novo tipo de participante, a gente vai criar uma nova step, onde o prefixo carrega o a a o papel daquela pessoa. Talvez a step já deveria ter essa inteligência de de de entender a quem ela tá sendo atribuída, sabe? Então a gente não precisaria ficar criando essas variações de

**Renan Santos:** É, a minha a minha ideia com participantes era isso,

**Vinicius Rodrigues:** nome.

**Renan Santos:** era uma step única para cadastrar n participantes. E aí na no cadastro dele que você diria o nome,

**Vinicius Rodrigues:** Entendi.

**Renan Santos:** o tipo, enfim, as informações. Aí teria que usar as informações de cadastro para saber o como tratar, né?

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Eu posso pedir dados diferentes para para roles diferentes.

**Mateus Alcova:** M.

**Renan Santos:** Eh, mas eu eu concordo, né?

  
  

### **00:19:07**

  

**Renan Santos:** Se criar um novo, teria que criar uma step nova. Só que no caminho que a gente tá seguindo aqui é quase que ser isso mesmo, tá? Porque eu vou ter X steps aqui com o prefixo Guarantor, porque eu preciso pro garantidor. Quando for solidary débit preciso de renda. Guarantor não tem renda. Eu vou criar um específico solidário débit renda, a gente já tá meio que indo para esse caminho. Não sei se ideal, tá?

**Mateus Alcova:** É verdade.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que a gente não vai conseguir assim, não vai granularizar, tipo, qual das pessoas é qual dos três que precisa subir, mas ele englobaria os três de repente, mas isso é uma discussão que a gente precisa ter lá em home, né?

**Renan Santos:** Mas mas funciona para lá, cara. Se a gente fizer genérico aqui, funciona para lá mais do que se fizer específico, né? Se fizer participantes, personal da collection, por exemplo, eu estou coletando dados de participantes, de outros participantes, né?

**Marcelo Rodrigues (Marcelinho):** Não, mas é o principal é um participante, entendeu?

  
  

### **00:19:56**

  

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Esse é o meu ponto.

**Vinicius Rodrigues:** Sì.

**Renan Santos:** É, mas se você for é muito conceitual, daí não dá mesmo. Daí tem que ser parcista, vai ter que botar um nome mais específico.

**Marcelo Rodrigues (Marcelinho):** Não,

**Mateus Alcova:** Será Угуm.

**Marcelo Rodrigues (Marcelinho):** mas não faz sentido assim no fluxo você precisa ter claro porque que não tá avançando. Olha, tá faltando o dado de participante de tipo no caso de colata de garantidor, né? Tá faltando dado de garantidor. Não, tá faltando o dado principal.

**Vinicius Rodrigues:** e

**Marcelo Rodrigues (Marcelinho):** Tá faltando o dado do devedor solidário.

**Renan Santos:** É que não tem, né, cara? Eu posso ter n devedores solidários. Vamos, vamos pensar assim.

**Marcelo Rodrigues (Marcelinho):** Isso. Mas tá faltando.

**Renan Santos:** Não sei se pode ter mais de um

**Marcelo Rodrigues (Marcelinho):** Mas você falando do ponto de vista de processo, por que que não tá avançando o processo? Porque tem esperando dados de devedor solidário, entendeu? Então,

**Mateus Alcova:** ficar aí fácil,

  
  

### **00:20:34**

  

**Marcelo Rodrigues (Marcelinho):** olha isso.

**Mateus Alcova:** né, analisar, né, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Exato. Do ponto de vista de fluxo,

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** por que que o que que tá tendo o drop? Porque não terminou de preencher, não conseguiu coletar soledador do Vidário. Tô embolando tudo.

**Mateus Alcova:** Sì.

**Renan Santos:** Ah, eu não.

**Marcelo Rodrigues (Marcelinho):** Solidare.

**Renan Santos:** Bom, é, eu não vejo muito problema não, cara. Acho que se você precisa pegar dois comprovantes de renda para duas person, eh, quem tá atendendo a tarefa que se preocupa Essa regra precisa ter uma step para

**Marcelo Rodrigues (Marcelinho):** Isso não. Então agrupado é um step para cada,

**Renan Santos:** cá.

**Marcelo Rodrigues (Marcelinho):** mas eu não colocaria um step para tudo. Por exemplo, ah, eh, coleta de de renda que seja coláter ou solidar todo junto, entendeu?

**Renan Santos:** É isso que eu tô falando. Você vai ter o mesmo problema se for específico e nesse específico puder ter mais de menos pessoa. Se eu puder ter dois participantes, eu vou ter o mesmo problema.

  
  

### **00:21:21**

  

**Renan Santos:** Quando seente qual deles é o documento que tá faltando. Se eu puder ter dois solidário, mesma coisa. Eu acho que não é um para um ali, sabe? Só o Guarântra. Agora entrando para um porque é o que o auto usa, você ainda vai ter esse problema. Então não acho que especificar resolve o problema, sabe? Ponto.

**Marcelo Rodrigues (Marcelinho):** Não é que do ponto assim, o que que eu quero dizer do ponto de vista de processo, a quando você pergunta pro step, o step responde para você porque que o processo não avança? Porque eu não coletei dados de solidário, débito, de devedor solidário. É diferente de eu falar que não avançou porque não pegou o dado do garantidor. Agora você coloca num bolo só, ah, porque tem uma coleta aí genérica. Aí você não consegue nem medir isso aí, né?

**Vinicius Rodrigues:** Mas genérica para quem?

**Marcelo Rodrigues (Marcelinho):** para todo mundo. Solidar,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** débitor, garantidor.

**Vinicius Rodrigues:** mas é é porque a ideia de ser genérica é de fato ela não pode ser genérica sem ter uma identificação a que a que participante pertence.

  
  

### **00:22:11**

  

**Renan Santos:** Так.

**Vinicius Rodrigues:** Então,

**Mateus Alcova:** Ah, tá.

**Vinicius Rodrigues:** entende? Acho que a ideia seria essa, né? você step customer, você tem uma referência do participante. Então se amanhã você tiver dúvida, pô, apareceu aqui uma testa de coleta de dados, aí a gente já tem insumos para entender de quem de de que participante a gente tá falando,

**Marcelo Rodrigues (Marcelinho):** Isso. Qual tipo?

**Vinicius Rodrigues:** qual tipo. Então,

**Mateus Alcova:** Такки.

**Renan Santos:** Então que tá é do participante ou é do tipo do participante? Porque se for o participante é que fala isso.

**Marcelo Rodrigues (Marcelinho):** É da hole, né? É da hole, não é que a gente tá falando? Um por hole,

**Renan Santos:** Mas é que eu falei, ó,

**Marcelo Rodrigues (Marcelinho):** um por papel.

**Renan Santos:** se eu tenho se eu tenho X participantes ali, tenho quatro participantes, dois dois, qual que é o nome do principal, mas dois principal, né? Dois príncipe e dois solidários, por exemplo.

**Marcelo Rodrigues (Marcelinho):** É dois princip,

**Mateus Alcova:** Sì.

**Renan Santos:** Eu tenho quatro.

  
  

### **00:22:55**

  

**Marcelo Rodrigues (Marcelinho):** né? Porque é o é o é o que a gente já tem hoje.

**Renan Santos:** Bom, vamos pegar que é três solidários,

**Marcelo Rodrigues (Marcelinho):** Mas beleza.

**Renan Santos:** então.

**Marcelo Rodrigues (Marcelinho):** Aham.

**Renan Santos:** Todo mundo entrando para complementar a renda lá em R. Eh,

**Marcelo Rodrigues (Marcelinho):** Beleza,

**Renan Santos:** eu tenho três solidários dentro do principal da do ST de participantes. Eu não sei qual dos três que tá faltando documento.

**Marcelo Rodrigues (Marcelinho):** beleza.

**Renan Santos:** Só que se eu fizer por devedor solidário, uma step devedor solidário e eu tenho três, tem o mesmo que

**Marcelo Rodrigues (Marcelinho):** Mas o problema não é saber qual que deu o problema, o problema é saber qual sistema falhou. Se eu tenho um sistema que cuida de devedor solidário, é uma coisa. Se eu tenho um sistema que cuida de garantidor, é outra.

**Renan Santos:** é que não tem, né,

**Marcelo Rodrigues (Marcelinho):** A política de de um,

**Renan Santos:** cara?

**Marcelo Rodrigues (Marcelinho):** a política do outro, entendeu? por papel, por hole.

**Renan Santos:** Tá. Entendi.

  
  

### **00:23:30**

  

**Marcelo Rodrigues (Marcelinho):** Por isso que eu acho que misturar as roles me parece meio esquisito do ponto de vista de negócio.

**Renan Santos:** Entendi.

**Mateus Alcova:** Ah,

**Renan Santos:** É que teoricamente a gente entendi.

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** Você é agrupa, né?

**Renan Santos:** A gente tem uma política do garantidor, tem outros casos. É que eu tô pensando muito em coleta de dados. A gente tá falando dos customers aqui.

**Marcelo Rodrigues (Marcelinho):** Isso, né?

**Renan Santos:** M.

**Mateus Alcova:** Ah, entendi,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** também é. Será que tá chegando na hora?

**Marcelo Rodrigues (Marcelinho):** Como é que você replica

**Mateus Alcova:** A gente a gente tem um precho type, né? Será que tá chegando na hora de criar um uma nova variação de sub do customer,

**Marcelo Rodrigues (Marcelinho):** variação?

**Mateus Alcova:** no caso? M.

**Marcelo Rodrigues (Marcelinho):** Tak. É, é do cliente, né?

**Renan Santos:** Aí é cliente.

**Marcelo Rodrigues (Marcelinho):** É o é o cliente que fornece, né? É ele ou alum que ele indique, né?

**Mateus Alcova:** Isso é, eu falo assim, eh, o customer já é claro, mas ah, como posso falar, alguma subcategoria de customer, sabe?

  
  

### **00:24:15**

  

**Mateus Alcova:** Eh, nessa linha de de ter um step meio N para coleta, né?

**Renan Santos:** Boa. Vou dar uma sugestão aqui, tá? Que é não concluir com nada. Não, mentira. Eh, seguir com o gar o que o Marcelinho deu a ideia primeiro ali. Vamos te colar taramper só para não ficar travado nisso por mais tempo,

**Mateus Alcova:** Tá,

**Renan Santos:** você poder seguir o restante ali para para utilizar o horário.

**Mateus Alcova:** com certeza.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Mess não vamos de coláter guaran mesmo,

**Marcelo Rodrigues (Marcelinho):** então a vai mudar,

**Mateus Alcova:** Da hora.

**Marcelo Rodrigues (Marcelinho):** então bota logo.

**Renan Santos:** igual a Marcelin falou, tá?

**Mateus Alcova:** Tá bom.

**Renan Santos:** Especificar por type da do roll person ali, eh, mas porque a gente não tem visão dos outros rollers para que que precisaria. Então a gente tem certeza se dá para reaproveitar ou não, tá? Daí que eu falei, se Rome entender que poderia ser o genérico para todos lá quando for implementar, cria um genérico lá, em algum momento alto adere ao genérico.

  
  

### **00:25:04**

  

**Renan Santos:** Mas a gente, acho que não faz sentido criar o genérico que a gente não tem informação completa aqui ainda.

**Mateus Alcova:** Faz sentido.

**Vinicius Rodrigues:** Eh Ne.

**Mateus Alcova:** Boa, galera. Bom, beleza. Aí a gente vai, a ideia é esse step, rodar a política de eh de residência, né? Eu acho que essa aqui, certo? Ela é dinâmica, né? É isso, né? Vine, Marcelinho, Go. Acho que consigo usar ela, certo?

**Renan Santos:** A política é sim,

**Mateus Alcova:** Para esse caso.

**Renan Santos:** você pode usar mesmo.

**Mateus Alcova:** Perfeito. Eh, essa aqui, então, ã, e aí tem uns três possíveis retornos, né? Eh, se for rejeitado, então, aí entra um novo step de customer, que é a coleta da residência, eh, que aí o a ideia é vai abrir uma nova nova step ali no backoffice e tudo mais. Eh, tá. Ah, falei, Renan.

**Renan Santos:** Não, eu ia falar só o que o V mandou ali, tipo, dá para usar a mesma política, tá? Eles sabem que a gente quer usar a mesma política.

  
  

### **00:25:59**

  

**Mateus Alcova:** Eita, bugou tudo aqui.

**Renan Santos:** Talvez tenha que ter alguma marcação para ficar claro de que é para eles lá que é o garantidor, tá? Eh,

**Mateus Alcova:** Ah, tá.

**Renan Santos:** em teoria eles conseguem pegar essa formação de driver e tal, mas pode ser que eles queiram um um algum parâmetro, porque se eu não tem muito muita lógica, tá? Mas é mais para eles terem isso mapeado de alguma forma lá. Mas eu sei que eles já falaram que daria para usar a mesma, tá? Só que só só alinhar se precisa de algum campo a mais,

**Mateus Alcova:** Cara,

**Renan Santos:** alguma coisa mais.

**Mateus Alcova:** mas a Lapis já tem o a gente já tá enviando o Collectoral Warter aqui,

**Renan Santos:** Tem eles conseguiriam fazer assim pela lápis,

**Mateus Alcova:** né? Eles já teriam, né? É,

**Renan Santos:** eles conseguem identificar que aquela person é um guarantor da lápis, mas só caso eles precisem de algo específico,

**Mateus Alcova:** mas é perfeito.

**Renan Santos:** tá? Mas é um alinhamento mesmo para confirmar. Talvez não precisa.

  
  

### **00:26:43**

  

**Vinicius Rodrigues:** É, só para complementar. Tá? Hoje a gente envia o Personal ID, tá? O próprio 10 e eh obriga a gente enviar o Personal ID.

**Mateus Alcova:** Aha,

**Vinicius Rodrigues:** Então eles têm insumo para entender que qual é a rol daquele daquela pessoa que a gente parametrizou a política. Então já já facilita. M.

**Mateus Alcova:** perfeito. Yeah. Gu,

**Gustavo Bertolino:** Ja. sobre o step step de coleta. Desculpa,

**Mateus Alcova:** tranquilo, mano.

**Gustavo Bertolino:** o step de coleta, eh não poderia ser o mesmo step que já existe,

**Mateus Alcova:** Que já existe de coleta de dados pessoais.

**Gustavo Bertolino:** coleta de comprovante de residência.

**Mateus Alcova:** Ah,

**Renan Santos:** Não dá para ser,

**Mateus Alcova:** de residência.

**Renan Santos:** não dá para ser minhas step porque vai abrir pro cliente daí, né, para ele subir, tipo,

**Gustavo Bertolino:** Угуm.

**Renan Santos:** os dados lá.

**Mateus Alcova:** Ego, ó, eu, ó, eu fui envzado aqui também, tá? Vai abrir isso aqui, né? Eh, no backoffice. Então, de certa forma, tá aqui, ó, são os Aí abriu o novo step de comprovante de residência, né?

  
  

### **00:27:42**

  

**Mateus Alcova:** Ele fica pendente aqui. E aí o documento de entidade aqui, ó. Aí o comercial vai incluir direto aqui, entendeu? aqui no caso, né? Adicionar.

**Renan Santos:** É uma boa provocação, mas pro cliente, cara, não ficaria claro porque a step sendo a mesma, a não ser que o componente lá Widget soubesse falar que é do garantidor ou não, não ficaria claro. Pensando num cenário em que o cliente vai subir dados manualmente outro serviço, sabe? Se usar a mesma step fica meio confuso lá. Al que seja separado mesmo,

**Mateus Alcova:** Uhum.

**Renan Santos:** até pelo que Marcinho falou para especificar também que quem que é o documento que fala

**Mateus Alcova:** Aham. Perfeito. E aí o ponto que eu, cara, eu cadastrei isso aqui antes da reunião, eh, tipo, e se retornar grezone, o que que a gente faz aqui? Eh, fiquei com essa dúvida aí também se o o comprom de endereço aqui do garantidor retornar grezone, eu não sei o que fazer.

**Renan Santos:** lembro onde, mas a gente já tirou essa dúvida falando para levar para para formalização,

  
  

### **00:28:40**

  

**Marcelo Rodrigues (Marcelinho):** Acho que Mas aí não é

**Renan Santos:** para precoce mesmo. Aí é, desculpa isso.

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** o skip,

**Renan Santos:** Não,

**Mateus Alcova:** É isso.

**Renan Santos:** mas para não para não skipar daí quando der gray zone, der erro,

**Marcelo Rodrigues (Marcelinho):** então não.

**Renan Santos:** você pede pro cliente no

**Marcelo Rodrigues (Marcelinho):** Aí eu acho que quando a Gizone pede pro cliente só mesmo. Na verdade acho que tem isso daí ou ele ele não retorna sempre approved ou rejected.

**Vinicius Rodrigues:** Ah, é isso aqui.

**Marcelo Rodrigues (Marcelinho):** Acho que nem tem Grezone.

**Mateus Alcova:** Ah,

**Renan Santos:** é caso de erro,

**Marcelo Rodrigues (Marcelinho):** Tem.

**Renan Santos:** acho. Mat Grzone nesse caso não teria.

**Vinicius Rodrigues:** É verdade.

**Renan Santos:** Ah,

**Mateus Alcova:** não tem não.

**Renan Santos:** ele até é,

**Mateus Alcova:** É que tava aqui.

**Renan Santos:** ele tá aí.

**Mateus Alcova:** Aí eu me baseei aqui. Eu não lei código, tá? Desculpa. Eh,

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** perfeito.

**Marcelo Rodrigues (Marcelinho):** bom ponto.

**Renan Santos:** Se se tá aí,

  
  

### **00:29:13**

  

**Marcelo Rodrigues (Marcelinho):** É, você tá aí.

**Renan Santos:** pode ter, mas é que eu é que eu nunca vi.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** é não. Perfeito.

**Marcelo Rodrigues (Marcelinho):** é.

**Mateus Alcova:** Então acho que é mais é tá

**Renan Santos:** Mas em caso em caso de erro é importante mapear, tá? Se der erro,

**Mateus Alcova:** Ah.

**Renan Santos:** eh, pelo que o pessoal falou, é melhor que vá pro cliente, né? Desculpa.

**Marcelo Rodrigues (Marcelinho):** Então hoje não,

**Renan Santos:** eh que você peça seu documento.

**Marcelo Rodrigues (Marcelinho):** hoje fica parado.

**Renan Santos:** Isso hoje pro solicitante fica parado. Eles falaram que por causa do garantidor é melhor que não fique parado,

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Renan Santos:** que siga como como não exemplo que ele seja obrigado a colocar, porque o processo é vai fugir a regra porque o processo é manual,

**Marcelo Rodrigues (Marcelinho):** Então isso vai fugir a regra importante.

**Renan Santos:** né, do comercial pedindo. Daí para ele é ruim, se der erro, ele tiver que tá no meio da ligação, putz, agora não sei se eu peço, não peço documento, né?

  
  

### **00:29:50**

  

**Renan Santos:** E tipo, ter que esperar alguém resolver, sabe? Aí eles preferiram deixar assim.

**Marcelo Rodrigues (Marcelinho):** Pep já tira a vela aí para alguém lá.

**Mateus Alcova:** Mas pera aí, então. Deu erro. O corre o quê? Então, desculpa, Eh, não ficou claro para mim.

**Renan Santos:** Mesmo cenário de rejeitado.

**Mateus Alcova:** Ah, tá de reject aqui. Manda coletar.

**Renan Santos:** É,

**Mateus Alcova:** Entendi.

**Renan Santos:** eu colocaria rejectone o error manda coletar e o

**Mateus Alcova:** Perfeito.

**Renan Santos:** aprovado é o único que vai pro pra isenção.

**Mateus Alcova:** Fechou. Anotei aqui. Beleza. Ah, bom. Beleza? O consultor aprovou ou a própria a a skip validation retornou pro vídeo aqui. Seguiu paraa próxima que é a essa aqui é um caso legal que é o o vínculo, né? eh, que o garantidor, o solicitante tem com o calma aí, é, o garantidor tem, né, com o solicitante. Eh, e esse vínculo eh, é o, tem uma uma regra aqui que a Erica já foi atrás pra gente. Eh, em tela vai ter, deixa eu pegar aqui, vai ser um select, tá?

  
  

### **00:30:58**

  

**Mateus Alcova:** Então, eu vou ter que ir lá em personados, tá? Acho que Persones tipos de vínculo, né? O relationship, eh, vou ter que cadastrar novos. E aí aqui tem a regra de quais que precisa pedir o comprovante ou não, tá? Eh, então é muito mais condicional ali, né?

**Renan Santos:** Eh, só uma uma parada,

**Mateus Alcova:** Beleza,

**Renan Santos:** aproveitando esse condicional ali, se puder mostrar de novo, não é tec, mas acho que a Érica precisa mapear com eles ali,

**Mateus Alcova:** tá?

**Renan Santos:** porque dependendo do vínculo, Érica, pode ser que o que eu tava pensando, né, a gente não descobre o vínculo automaticamente. Tem que perguntar pro cliente, se o cliente falar que é do vizinho dele, não é nenhum parente, a gente não aceita. Nesse caso, eles terem que descartar a proposta, né, invés de criar o item ali. Eh, só que talvez eles precisem de motivos lá naquela lista de motivos de descarga específicos para falar que é garantidor e eh só que deve ter um motivo próprio lá para isso, né? Garantidor não vinculado, sei lá,

  
  

### **00:32:04**

  

**Mateus Alcova:** Ah,

**Erika Miwa Takahama:** Ah,

**Renan Santos:** coisa assim do comercial.

**Erika Miwa Takahama:** para comercial,

**Mateus Alcova:** o Hum,

**Erika Miwa Takahama:** né? Nossa, é verdade.

**Mateus Alcova:** entendi.

**Erika Miwa Takahama:** Eu só pensei em formaliza eh só pensei para eh formalização. Eu ia falar isso com formalização, mas realmente para crédito precisa também. Crédito não,

**Renan Santos:** Boa.

**Erika Miwa Takahama:** comercial.

**Mateus Alcova:** อื M.

**Renan Santos:** E a gente tem um problema que essa lista de de pro descarte manual tá fixa no código porque a gente falou que ia deixar lá e não ia editar mais, só que a gente vai precisar editar agora, tá? Então, de novo, uma feature que era temporário.

**Erika Miwa Takahama:** Será que já não tem? Vou verificar aqui com eles porque talvez até exista já.

**Renan Santos:** Ah, boa, pode ser. Não cheguei a ver, tá? Como eles sabem que é um parente, é o cliente que informa B, ele fala que é um parente e ele tem que comprovar o vínculo com alguma documentação, né?

**Vinicius Rodrigues:** Ah, tá.

  
  

### **00:32:45**

  

**Renan Santos:** Mas acho que o Mat não sei se ia chegar nesse

**Vinicius Rodrigues:** Aleluja.

**Mateus Alcova:** É, é isso mesmo. É por isso que essa skip validation funciona aqui. Mas, cara, pensando bem aqui, ela não vai rodar uma política, né?

**Renan Santos:** ela não é step não,

**Mateus Alcova:** Eh,

**Renan Santos:** desculpa. Ela pode ser uma ST. Tá, mas ela vai ler do que foi marcado Não.

**Mateus Alcova:** Exato. E na visão de vocês, faz sentido o seu step? Eh, tipo um skip validation para isso? Agora eu fiquei me perguntando, não tinha raciocinado bem.

**Vinicius Rodrigues:** Desculpa, acho que eu não entendi.

**Mateus Alcova:** Tá bom, V. Eh, aqui, ó, eh, nesse campo aqui de, eh, vínculo do solicitante,

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** ele tem todas essas opções aqui, certo? E dependendo de algumas que ele selecionar, eh, vai precisar do comprovante de de residência do garantidor ou não,

**Vinicius Rodrigues:** Certo.

**Mateus Alcova:** entendeu? Aí, por isso que eu tinha pensado em criar uma step que ela verifica se precisa ou não do comprovante de vínculo, tá?

  
  

### **00:33:50**

  

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** eu falei residência, desculpa, é vínculo,

**Gustavo Bertolino:** falou, falou residência.

**Mateus Alcova:** desculpa. É, é,

**Vinicius Rodrigues:** Eu

**Mateus Alcova:** são tantos comprovantes,

**Gustavo Bertolino:** Então,

**Mateus Alcova:** é comprovante de vínculo.

**Gustavo Bertolino:** é basicamente um é basicamente um step para verificar se o cliente, se o garantidor tem vínculo com o cliente.

**Mateus Alcova:** Isso, isso mesmo.

**Vinicius Rodrigues:** acho que acho que a step é necessária, tá? Porque quem eh quem quem quem tá interessado nessa informação de isento ou não é o orquestrador.

**Mateus Alcova:** Uhum.

**Vinicius Rodrigues:** O orquestrador só só sabe disso através da step, né? Não olha para láp. Muito similar com o que a gente fez pro external, pro IK.

**Gustavo Bertolino:** Прой.

**Vinicius Rodrigues:** O que a gente tem uma step que basicamente na no quando esse step é tá eh é tratada, ele basicamente olha para um dado da LAP e aí e aí retorna se é aprovado, rejeitado, porque é só o autoecity Lowans, né, que tem capacidade de consultar LAP e tomar essa decisão. Então acho que faz sentido sim, tá, Mat?

  
  

### **00:34:40**

  

**Mateus Alcova:** Ah, maravilha. Então, cara, perfeito. E aí, então, se retornar rejeitado aqui, ele precisa colocar o o comercial precisa pedir o comprovante de vínculo e vai abrir uma tesc de customer aqui, tá bom? Eh,

**Vinicius Rodrigues:** No.

**Mateus Alcova:** e se aprovado, segue normal, que aí chegamos em biometria. Olha só, né? Então, eh, rodei dois processos automáticos aqui, de certa forma, antes mesmo de biometria, tá, galera? Eh, isso é um que eu vi hoje cedo com a Érica até por conta disso aqui, né, que iria eh não ia ser exatamente esse fluxo aqui, né,

**Marcelo Rodrigues (Marcelinho):** Ка.

**Mateus Alcova:** dependendo um um step pós o outro aqui. Eh, mas porque é mais importante fazer essas verificações antes mesmo, tá? Mas aí a gente pode discutir sobre a ordem de quando executar, mas tudo bem. Eh, bom, chegando em biometria, eh, eu tenho aqui o Biometric Collecting, daí customer. Aí tem todas aquelas regrinhas, né? eh uma inspiração de 7 dias ali passando persigando a intenção. Eh, criei a intenção.

  
  

### **00:35:54**

  

**Mateus Alcova:** Aí, aqui entra um ponto que não tá mapeado, mas Eh, eu tô em discover ali, é como que eu sei que o usuário fez lá a biometria, talvez é por evento, né? Só preciso ver de forma técnica como eu escuto isso e quem fica responsável também por finalizar esse step, né, nessa visão. Eh, só ponto em aberto também ainda. Ã, e aí finalizando esse step, tem um documento de identidade que aí eh, esse link de documentoscopia não é verdade. Isso aqui eu vou remover. Eh, o comercial vai pedir as fotos, né, e vai subir via backoffice ali mesmo. Ahã. Isso aqui vai direto para documents ainda, né, com relation lá. Exato. Com a LAAP e o próprio consultor finaliza a step. Beleza? Então, e aí partimos pra fase três. A, a fase três basicamente é um a de tudo isso aqui rodando, tá?

**Renan Santos:** Você

**Mateus Alcova:** Eh, dúvidas até aqui sobre esses novos. Tudo certo?

**Renan Santos:** perguntou da ordem ali, cara.

**Mateus Alcova:** Aham.

  
  

### **00:37:09**

  

**Renan Santos:** Acho que o que o que é validação de skip pode rodar em paralelo com o que é obrigatório. Então, geometria, documentoscopia é obrigatório. Uma vez que você cria a personar person,

**Mateus Alcova:** Mhm.

**Renan Santos:** já daria para criar essas duas, as que são obrigatórias. Eh, o meu único receio é se a parte do vínculo, só que eu tô na dúvida, mas acho que não existiria ela, o comercial vai ver antes, né? Ele não vai criar a person que o vínculo não dá, não tá dentro do do que a gente aceita. É o único que seria,

**Mateus Alcova:** Uhum.

**Renan Santos:** vamos dizer assim, terminal ali, né? Porque o outro é só de skip, de fato. É um, acho que dá para rodar em paralelo as duas de skip com as duas que são obrigatórias.

**Marcelo Rodrigues (Marcelinho):** Ja.

**Mateus Alcova:** Entendi.

**Vinicius Rodrigues:** Não vai criar a pens

**Renan Santos:** cria person na primeira step lá. Qual, qual que era o nome dela?

**Vinicius Rodrigues:** Ah, tá. Então,

**Mateus Alcova:** Aqui,

**Vinicius Rodrigues:** acho que eu vi errado.

  
  

### **00:38:01**

  

**Mateus Alcova:** ó.

**Renan Santos:** Ah, ele é uma,

**Mateus Alcova:** Personal collector.

**Renan Santos:** ele é uma é ele é uma step que vai coletar os dados de person.

**Vinicius Rodrigues:** Ah, não.

**Renan Santos:** Quando ela concluir,

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** a gente cria as próximas.

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** Isso é isso aí.

**Vinicius Rodrigues:** não. Beleza. Beleza. No.

**Mateus Alcova:** Concluir isso aqui e criar as próximas.

**Marcelo Rodrigues (Marcelinho):** E aí abre tudo em paralelo, né?

**Renan Santos:** Abre tudo em paralel.

**Marcelo Rodrigues (Marcelinho):** residência paraá para tudo.

**Mateus Alcova:** É isso que eu fiquei em dúvida, cara. Se iria step por step ou abriria de forma paralela, tá, Marcelinho? Até em questão de custo. Aí entra talvez coisas que eu não,

**Renan Santos:** Mas não tem não tem mesmo,

**Mateus Alcova:** muita coisa que eu não sei mesmo.

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** Mas é é o collecting,

**Renan Santos:** Não tem questão de curso

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Tá sim.

**Marcelo Rodrigues (Marcelinho):** É que nem a gente faz hoje. A gente não pede tudo em paralelo hoje.

  
  

### **00:38:38**

  

**Renan Santos:** isso.

**Mateus Alcova:** É procur em paralelo,

**Renan Santos:** Isso.

**Mateus Alcova:** né?

**Renan Santos:** E os skip também,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** né? O que é skip,

**Marcelo Rodrigues (Marcelinho):** Mesma ideia.

**Renan Santos:** a gente também roda em paralela com os customer, porque é para identificar se ele vai ser, é,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** é uma decisão para identificar se vou ter mais um customer, sabe? Então ela sempre tem que rodar, não dá para pular ela, né? Então o curso não faz diferença nesse caso.

**Mateus Alcova:** Aham. Perfeito, cara.

**Renan Santos:** Só só se tivesse uma step no meio que ela pudesse eh descartar a proposta, por exemplo. Aí faz sentido talvez redução de custo, mas no nosso caso não tem aqui. M.

**Mateus Alcova:** Beleza.

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** Olv.

**Vinicius Rodrigues:** sobre ordem das steps, acho que no na última vez que a A gente no último encontro a gente falou sobre o contato comercial, né? E aí a gente tava debatendo se ia ser a ter carterização ou uma tarefa de contato comercial, uma decisão assistida.

  
  

### **00:39:24**

  

**Vinicius Rodrigues:** Isso já foi decidido porque eu acho que eh influencia nessa ordem de de criação de steps, né?

**Mateus Alcova:** Ah, bom ponto. Eu, isso a gente deixou meio de lado, né, Renan, no sentido de, eh, vamos sair na V0 sem eh caracterização, né? É isso que ficou decidido lá, que eu entendi na trad, tá, Renan? Não sei se você me corrige aí se tô fui tô sendo errado ali. Eh, então na V0, Vini, a gente não teria a caracterização ainda, sabe? As oportunidades em abertos lá. Clicou e ou não clicou, né? Automático ali pro pro comercial funcional.

**Vinicius Rodrigues:** Mas essa, mas essa V0 é uma V0 funcional.

**Mateus Alcova:** É.

**Vinicius Rodrigues:** Mas mais mas na vez funcional tem que ter o contato comercial, né? Então,

**Renan Santos:** Não, mas não vai ser só não vai ser automático,

**Vinicius Rodrigues:** qual

**Mateus Alcova:** Угуm.

**Renan Santos:** tá? a gente não vai caracterizar de forma automática o o comercial, a gente tem vai ter em tela lá pro cliente entrar em contato. Então, na hubo colocar uma informação lá pro cliente entrar em contato do WhatsApp e ele vai ser carterizado de forma automática ali pela IA ou pelo comercial.

  
  

### **00:40:28**

  

**Renan Santos:** E a gente tem um esquema de notificações que a gente ainda não sabe bem como vai funcionar, tá? que aí seria o que você o que a gente chama aqui de carterização automática, vamos dizer assim, eu carterizar mesmo que a cliente não mande mensagem para mim, que é diferente da empurrada lá, porque nesse cenário a gente teria que ter algum tipo de surprise e é por isso que a gente não tem uma resposta ainda de como que vai ficar. Então, a princípio, ou a gente vai fomentar para que o cliente entre em contato WhatsApp com a gente e aí ele seria caracterizado automático.

**Vinicius Rodrigues:** Então você tá apostando no transbordo, então, pro comercial.

**Renan Santos:** É porque 100% do a nossa visão é que 100% tem que passar pela IA. 100% da comunicação passa por IA e a IA transbor. Eh, hoje a gente não tem, a gente não previu a carteira com puxada, é 100% empurrada. E a nosso conceito de empurrada é isso. O cliente mandou mensagem, eu empurro para um consultor. Se o cliente não manda mensagem,

  
  

### **00:41:20**

  

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** eu nunca e fica sem carterização. Então por isso que a gente tá indo por esse caminho. Tem cenários em que talvez a gente já tenha uma noção aí de que talvez eu precise, tipo o IQ, por exemplo, é um cenário, o IQ eu preciso que passe por um humano, mesmo que o cliente não mandou mensagem. Então, a gente já tem esse problema lá. A gente hoje não empurra e a gente tem que notificar o consultor pro consultor entrar em contato proativamente. Só que o consultor entrar em contato proativamente tem uma conversão mais baixa. A gente não sabe, na verdade, a comparação, né? Tem uma conversão baixa. Então, talvez eu fomentar o cliente para ele entrar em contato comigo, para ele saber que ele tem que entrar em contato, que a única opção que ele tem é via WhatsApp para resolver determinado problema.

**Mateus Alcova:** Че?

**Renan Santos:** Yeah. seja melhor do que a pessoa entrar em contato, sabe?

**Vinicius Rodrigues:** Pô, mas isso é um paliativo até a gente ter a carterização automática, né?

  
  

### **00:42:06**

  

**Vinicius Rodrigues:** Porque sinceramente, cara, não faz sentido a gente eh esperar uma proatividade do cliente para entrar em contato se se o se o próprio sistema já podia fazer isso, pô.

**Mateus Alcova:** Verdade.

**Vinicius Rodrigues:** É,

**Mateus Alcova:** A gente tem a tag,

**Vinicius Rodrigues:** é tipo,

**Mateus Alcova:** né? A gente tem a tag, tem várias marcações que dá para já saber que é possível entrar em contato,

**Vinicius Rodrigues:** então é exato.

**Renan Santos:** Isso é que a gente a gente fala,

**Mateus Alcova:** né?

**Renan Santos:** o cliente conhece o processo por régua de comunicação, né, que a gente manda, que ele pode ou não responder, só que vai ter cenários que o cliente não consegue seguir sozinho. Aí pense um pense eu assim ó, eu não quero receber ligação de ninguém me usar de exemplo.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Eu não quero receber ligação, não quero que me mande mensagem, eu quero fazer sozinho. Só que daí eu peguei um processo que eu não posso fazer sozinho, aí alguém vai entrar em contato comigo. Só que se eu não sei que eu não posso seguir sozinho, eu vou ficar tentando ali, vai ficar no loading, eu posso não responder a pessoa que me mandar mensagem, posso não responder, não atender ligação.

  
  

### **00:43:00**

  

**Renan Santos:** Aí o cliente fica travado sem saber que eu que ele obrigatoriamente precisa ir pelo WhatsApp, sabe? E ele não vai me atender, não vai, não vou conseguir carterizar, porque carterizar não resolve o problema. preciso entrar em contato com o cliente, ele atendeu meu contato e a a gente tem uma taxa de contato sem sucesso gigantesco em comparação a contato com

**Vinicius Rodrigues:** Sim.

**Renan Santos:** sucesso para óbvio.

**Mateus Alcova:** Ah.

**Renan Santos:** Óbvio que aí eu tô falando no geral, né,

**Vinicius Rodrigues:** Sim,

**Renan Santos:** para cliente que tá fazendo várias coisas.

**Vinicius Rodrigues:** sim.

**Renan Santos:** Então no mínimo o cliente tem que saber que, ó, a partir daqui você não pode seguir sozinho, você precisa falar comigo no WhatsApp, precisa me responder uma mensagem que eu vou mandar ou atender a delegação, sabe?

**Vinicius Rodrigues:** Então, mas pô,

**Renan Santos:** Esse esse que é o ponto.

**Vinicius Rodrigues:** eh, mas mas veja que a gente vai ter uma régua de comunicação falando, ó, entra em contato comigo. Mas a Mas eles já tão já tá em contato. É, é tipo, percebe que é um pouco assim,

  
  

### **00:43:43**

  

**Renan Santos:** É a nossa aposta é a nossa aposta é tela.

**Marcelo Rodrigues (Marcelinho):** É estranho, né?

**Renan Santos:** A tela vai ter uma informação lá, tá?

**Vinicius Rodrigues:** não.

**Renan Santos:** A hub vai ter uma informação para dizer que tipo,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** ó, como tem garantidor, você precisa entrar em contato no WhatsApp, chamar a gente no WhatsApp, a régua de comunicação, daí não necessariamente precisa ser esse texto, né?

**Vinicius Rodrigues:** Não.

**Renan Santos:** Mas ela ela teria que ser alguma coisa indicando,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** tipo, ó, você precisa para você seguir no seu processo, você tem que seguir pelo WhatsApp, tem que me mandar mensagem aqui, sabe? Tem que me responder aqui. Esse é o ponto.

**Vinicius Rodrigues:** Tá beleza. Então, facile. Entendi. Bom, então de fato não não vai precisar dar step de comercial aqui, né? Então, dá para paralizar a boa parte mesmo.

**Renan Santos:** Isso não vai ter step comercial, assim como o Nik a gente já não tem, tá? Eh, a gente não faz com step.

**Mateus Alcova:** Boa. Aqui é mais uma descrição de tudo que a gente conversou, eh, mais especificamente as etapas ali, tá?

  
  

### **00:44:31**

  

**Mateus Alcova:** Eh, acho que não precisa passar muito texto. Eh, aí o que muda aqui, mais de forma técnica, né? Isso já vai mudar o nome do step aqui também. Eh, todas as plataformas que todos os nossos microsserviços, né, e tudo mais, tá? Hã, bom, aí a fase três, que é a parte das análises, tá? Eh, que são as políticas ali do garantidor e tudo mais. Ah, e numa reunião a gente concordou ali eh, que seria ideal eh executar a política do garantidor e tudo mais quando toda a pasta eh, né, do solicitante e do garantidor tivessem fechadas e aí sim a gente executa a essas políticas, tá? Eh, aí trazendo mais o desenho técnico dela aqui, mais uma visão de fluxograma mesmo. Eh, então aqui eu tenho o QC, eh, dos solicitantes mesmo, até os clientes normais, né? Eh, aí aqui, Renan, eu coloquei o seguinte, se ele foi rejetado, cara, ele nem segue, ele é já descarta, né, como a partir como é hoje. Eh, e aí ele nem seguiria para pra execução, né, da política do garantidor.

  
  

### **00:45:59**

  

**Mateus Alcova:** Tá bom?

**Renan Santos:** O que que É isso aí que eu não tô enxergando.

**Mateus Alcova:** Eh, esse aí o quê? Exatamente.

**Renan Santos:** Ah, no cord do sol.

**Mateus Alcova:** Isso, isso mesmo, que é a nossa step atual, eh, desde sempre. Aí, então, se ela for aprovada, quer dizer, se ela for rejeitada, já descarta lá e nem segue para para startar isso aqui, tá?

**Renan Santos:** Eu acho que sim, cara. Eu tô pensando. Ah, acho que sim.

**Mateus Alcova:** É isso. É,

**Renan Santos:** É o que no é o atual já faz isso,

**Mateus Alcova:** tem Uhum.

**Renan Santos:** né? Quando dá rejeitado no orco, descartação.

**Mateus Alcova:** Boa. Então daí se no Customer for aprovado, aí segue para pro política do garantidor que já vai ter o Kic dele, né, do garantidor. Isso eu confirmei lá no nosso canal temporário e o pessoal já vai eh embutir dentro dessa política aqui também, tá bom?

**Renan Santos:** Ah, tá. Mas da Ah, entendi. Solicitante ali. Fechou.

**Mateus Alcova:** Eh,

**Renan Santos:** É isso.

  
  

### **00:46:56**

  

**Mateus Alcova:** é que é confuso, né? Mas é, beleza. Ah, e aí?

**Renan Santos:** É que eu não só desculpa eh olhando pro fluxo todo lá, aí acho que o pessoal que manja mais ali que eu vai conseguir ajudar, tá? Eh, eu não sei se deveria ficar depois do nor customer do cliente, cara. Eu tô pensando que a gente vai ter que ter uma step única que espera as duas coisas, dados do solistante e dados do garantidor. Concluir, né? o lituro do garantidor e aí chega nessa stack única, eh, o N Customer ele tá como dados do solicitante. Então, vou rodar no customer.

**Mateus Alcova:** Isso.

**Renan Santos:** Próximo é o formalization, formalization análisis. Para mim, o formalization análisis deveria esperar tudo. Eu não colocaria no meio do customer do cliente. Eu não sei que vocês acham que é melhor ali, porque como é que o como é que o orquestrador vai saber quando ele tem que chamar o guarantor depois do Nor? Teria que ter um skip no meio, alguma coisa assim.

  
  

### **00:47:58**

  

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** é que tudo No orquestrador, na verdade, ele é paralelo, a não ser que você falar assim, aguarde. Por natureza, tudo no orquestrador ele vai sair disparando. Porque qual que é a ação dele? É só acionar o step como um pending. Então ele passou no código ali, step pending, ele vai pro próximo, step pending, step pending, ele sai abrindo tudo em paralelo. Aí para você falar, não é sequencial, você põe uma weight.

**Renan Santos:** Ah, tá, tá, tá.

**Mateus Alcova:** Então é como se no novo change que eu vou criar,

**Renan Santos:** Entendi.

**Mateus Alcova:** né, e eu já passasse o workflow completo e lá vai ter o ait para esse caso aqui, sabe?

**Renan Santos:** Mas vou dar um exemplo. Se o Nor CBestante roda e eu ainda não peguei todos os dados do garantidor, que que acontece aí? Ele não pode chamar o guarant análisis ainda, porque eu ainda não tenho todos os dados. O análisis ele já é um que eu já tenho que ter todos os dados coletados, né?

  
  

### **00:48:49**

  

**Mateus Alcova:** Sim, é por isso que eu tenho um all aqui das duas pastas completas, né?

**Renan Santos:** Ah,

**Mateus Alcova:** Antes.

**Renan Santos:** boa. Ele tá antes.

**Mateus Alcova:** É,

**Renan Santos:** Os dois fecharam daí. Nor tá beleza.

**Mateus Alcova:** cara,

**Renan Santos:** Então,

**Mateus Alcova:** mas é uma dúvida genuína.

**Renan Santos:** entendi agora.

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** Eu também tenho essa dúvida, tá? como vai ficar eh mais paraa frente assim na no ou na sequência do orquestrador ali. Preciso ver certinho também.

**Vinicius Rodrigues:** Mas, mas a deixa deixa falar agora.

**Gustavo Bertolino:** Mas não pode falar.

**Vinicius Rodrigues:** É, mas a pergunta do Renan faz sentido porque a gente vai abrir em paralelo aí, então, ou seja, então a gente vai ter eh eh duas trades aqui, né? a gente coletando dados solicitante e dados do garantidor para fazer essa essa bificação, a gente a gente identificou que tem um garantidor, certo, lá no orquestrador. Daí, pô, de bifurcou.

**Mateus Alcova:** F com isso.

**Vinicius Rodrigues:** Eu entendo que como a gente quer aí tem o que aí que eu entendi que vira um gargalo ali, né, que é onde unifica as duas coisas pra gente abrir depois.

  
  

### **00:49:44**

  

**Marcelo Rodrigues (Marcelinho):** esperar tudo

**Vinicius Rodrigues:** Para se abrir depois, o orquestrador precisa reconhecer novamente de que é um garantidor. Aí, aí a pergunta é como que ele vai fazer isso? Eh, e inclusive eu quero entender como que a gente fez na primeira bifocação.

**Marcelo Rodrigues (Marcelinho):** local A gente não tem variável local.

**Vinicius Rodrigues:** Como é, qual que é o critério?

**Marcelo Rodrigues (Marcelinho):** A gente não tem variável local. Não entendi.

**Vinicius Rodrigues:** Não, mas a gente tá gravando na lap que que é um garantidor proador saber isso.

**Marcelo Rodrigues (Marcelinho):** No orquestrador. O orquestrador na hora que ele retornou, ele não é tudo variável local que ele tem lá dentro.

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** O step e tal chegou, ele deu lá análises lá e falou: "Não, tem garantidor aqui lá. Skip garantor lá na frente falou que é true. Eu pego isso aí, coloco, coloco o true numa variável local da classe.

**Vinicius Rodrigues:** Bom, então você tá dando uma solução,

**Marcelo Rodrigues (Marcelinho):** Aí sempre que eu quiser saber se tem.

**Vinicius Rodrigues:** então, né? Tipo uma solução de como fazer

  
  

### **00:50:31**

  

**Marcelo Rodrigues (Marcelinho):** Não, mas é como a gente faz para tudo, não é? A gente não cria variáveis locais para tomar decisão dentro do

**Vinicius Rodrigues:** variáveis locais.

**Marcelo Rodrigues (Marcelinho):** orquestrador,

**Vinicius Rodrigues:** Eh, o conhece steps? Não,

**Marcelo Rodrigues (Marcelinho):** não?

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** As variáveis locais do orquestrador, as variáveis da classe do workflow.

**Vinicius Rodrigues:** mas a gente usa, a gente eh grava alguma coisa além de steps lá no no no estado global da do workflow.

**Marcelo Rodrigues (Marcelinho):** É, deixa eu ver aqui. Eu não lembro de cabeça mais, né? Foi tanta coisa mex.

**Renan Santos:** A No. Só, só para trazer aqui, Vin eu, como eu levantei a dúvida, eu entendi ali agora como fica o fluxo. Ainda tem um problema possível, mas se puder voltar lá naquele de baixo lá,

**Mateus Alcova:** Com certeza. Aham.

**Renan Santos:** é que só faltou o desenho que vem antes, né, para ficar mais claro.

**Mateus Alcova:** É,

**Renan Santos:** Só que que que eu entendo,

**Mateus Alcova:** faltou aqui, né?

**Renan Santos:** ó, eu tô rodando em paralelo até chegar no customer.

  
  

### **00:51:16**

  

**Renan Santos:** Aí que que o vai fazer? se eh todos os dados de solicitante foram concluídos e eh o skip lá de o skip de orquestrador que a gente tem de garantidor lá, o n é o não donos lá, né? Se o não donos deu,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** por exemplo, approved, que é exemplo, é isso, né? Se ele deu approved,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** passa. Eh, se eu tiver tudo e o não dono deu rejected, eu preciso esperar todas as outras steps aqui disso aqui que tem do do fluxo do solicitante, tá? Beleza? Então, eu indico customer que vai fazer essa lógica. O questador vai fazer isso para abrir o nor customer. Então, se for approved eu só olho solicitante. Se for rejected eu olho solicitante e todos os as steps de garantidor tem que tá concluídas. Só que eu tô entendendo que depois do Nor Customer ele vai ter que fazer a mesma mesma análise de novo para poder saber se ele chama o guarentor, né? Ou no mínimo ele vai ter que ver se foi reject ou não lá de novo,

  
  

### **00:52:10**

  

**Vinicius Rodrigues:** Isso no histórico da step.

**Renan Santos:** né? A step ele vai ter quear o step.

**Vinicius Rodrigues:** Perfeito. Agora, agora você me lembrou que é é o é o resultado da step de análise da titularidade que que bifurca o o fluxo ali, né? Era na primeira vez. Depois que a gente converge no QC, o QC tem que fazer a mesma coisa. Aí, como o Renan falou, ou vai olhar pro histórico de steps ou vai pela pela sugestão do Marcelinho, né, de já de na primeira vez que a gente entendeu que é tem garante de D, já gravar isso ali na no estado global do workflow, porque mais à frente ele tem que ter esse insumo para bifurcar novamente, né?

**Marcelo Rodrigues (Marcelinho):** Operation type, por exemplo,

**Vinicius Rodrigues:** Operation.

**Marcelo Rodrigues (Marcelinho):** é um, a gente carrega, bota lá, fica em memória. Inclusive,

**Vinicius Rodrigues:** Operation.

**Marcelo Rodrigues (Marcelinho):** acho melhor fazer isso do que deixar pendurado no no nos stacks, porque pode causar bug, porque se você muda o desenho do teu workflow,

**Renan Santos:** Mas a gente

  
  

### **00:53:00**

  

**Marcelo Rodrigues (Marcelinho):** muda o conceito. Você tá com a lógica espalhada, né?

**Renan Santos:** a gente já faz isso com os outros skips,

**Marcelo Rodrigues (Marcelinho):** Se você coloca uma flag,

**Renan Santos:** né, Marcelinho? Desculpa, os outros skips,

**Marcelo Rodrigues (Marcelinho):** eu acho que pro skip não.

**Renan Santos:** mas, por exemplo, se eu se eu tô com um skip que não concluiu e eu entrego tudo, Casper, não vai rodar. Normal tá esperando esses skips.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Isso é uma regra manualmente feita ali ou é só porque ele espera concluir tudo mesmo?

**Marcelo Rodrigues (Marcelinho):** mas é, não é por causa do if, né, Vini? Tem um if, né? Se não tiver obrigatório, nem dispara essa parada aí e não adiciona no arrade a,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** Eu tenho uma arrade na memória.

**Renan Santos:** Mas o skip é obrigatório.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Tipo, é assim, o orquestrador vai decidir agora que ele tem que criar no customer. Ele tem que olhar se tá tudo concluído, mas o skip ele olha também, né?

  
  

### **00:53:47**

  

**Renan Santos:** Se o skip for aprovado, ele tem que olhar se tem outro ali criado, que é o da que aquele skip gerou, por exemplo. Se ele for não aprovado, se ele não foi não isento, pegar a residência de exemplo para ficar mais fácil. Yeah. Tem lá o residence skip que tá não concluído.

**Vinicius Rodrigues:** Да.

**Renan Santos:** Eu não vou criar o custer enquanto ele não concluir. Só que se eu concluir ele, o orquestrador sabe que eu também não posso criar o custommer porque ele vai gerar uma tarefa nova que tem que ser concluída. O orquestrador não sabe especificamente.

**Marcelo Rodrigues (Marcelinho):** Não, ele tem um chain, ele tem um chainzinho, certo? Ele tem uma cadeia de aberturas, certo? Ele nem chama aquele método ali de para fazer a sequência.

**Vinicius Rodrigues:** Isso. O que quando a gente quando a gente chega no momento do QSI, por exemplo, o QSI não tem que se preocupar com que já aconteceu. É, a gente a gente e foi com fluxo até aquele ponto do código. Então, e ele não tem histórico, tipo assim, ele não precisa se preocupar se alguma coisa concluiu ou não.

  
  

### **00:54:42**

  

**Vinicius Rodrigues:** Foi o próprio orquestrador ali de de na pipeline que fez com que com que ele chegasse até aquele aquele

**Renan Santos:** Вот.

**Vinicius Rodrigues:** ponto do código.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Imagina que é uma linha mesmo, né? uma linha de código,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** ó, linha um, linha dois, linha três, ele vai descendo. Se você não botar uma weight nele para brecar, ele tá abrindo tudo, ele tá mandando step pendando em paralelo. Chegou ali a weight, tal. E aí alguns que acontece, alguns têm tarefas em paralelo, mas como se fossem trades, por quê? São em paralelo, mas tem uma sequência, né? Aí a gente abre como se fosse trades, que é como se fosse a sync procedure. Lá a gente põe lá uma sync procedure para rodar isso aqui. Por quê? Ele pode ser rodado em paralelo com essa outra syn procedure, mas dentro dela são tarefas que ficam dando a weight, né? Como se fossem trades paralelas,

  
  

### **00:55:25**

  

**Renan Santos:** Bora garantidor funcionaria dessa forma.

**Marcelo Rodrigues (Marcelinho):** você consegue abrindo. Exatamente.

**Vinicius Rodrigues:** E

**Marcelo Rodrigues (Marcelinho):** Ele é uma assim,

**Mateus Alcova:** Iso.

**Marcelo Rodrigues (Marcelinho):** ele é uma syncadzinha ali, né? Ela é um conjunto sequencial, só que é um bloquinho independente também que você pode rodar em paralelo alguma outra análise. Aí você dê um join aqui embaixo esperando essa trad.

**Renan Santos:** Boa. E aí a minha, o meu ponto principal lá, a gente teve bastante contexto em volta aqui, é se esse guarante análise automático não deveria ficar nesse paralelo mesmo, sabe? Ele roda em paralelo junto com o Nor Customer.

**Mateus Alcova:** О.

**Renan Santos:** Talvez só a formalização juntasse tudo,

**Vinicius Rodrigues:** Você fala,

**Renan Santos:** tá? análise de formalização juntarse tudo.

**Vinicius Rodrigues:** você fala eh eh o a ali, né? O join você mover ele ali para logo logo antes da polícia de contrato, né?

**Renan Santos:** Isso. A política não é política isso. ST eu percep,

**Vinicius Rodrigues:** É ST.

**Renan Santos:** mas é isso.

**Vinicius Rodrigues:** Exato.

  
  

### **00:56:14**

  

**Renan Santos:** Step formalization análisis não.

**Marcelo Rodrigues (Marcelinho):** Apo.

**Vinicius Rodrigues:** É,

**Renan Santos:** Formalization análise. Step.

**Vinicius Rodrigues:** mas é formalizar

**Renan Santos:** Ao invés de rodar, ao invés de fazer o Hallo, no antes do Nor Customer analisis, eu fazer o Hall antes do formalization analisis, porque daí eu não tenho nenhum,

**Marcelo Rodrigues (Marcelinho):** que tá lá pra frente.

**Mateus Alcova:** M.

**Vinicius Rodrigues:** isso Yeah.

**Marcelo Rodrigues (Marcelinho):** Onde que ele tá,

**Renan Santos:** é um uma um mais tempo para frente,

**Marcelo Rodrigues (Marcelinho):** por exemplo,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Renan Santos:** Porque daí eu não tenho,

**Marcelo Rodrigues (Marcelinho):** O o customer não olha o garantidor, então.

**Mateus Alcova:** Oh,

**Renan Santos:** ele não precisa, né? Porque é o customer do solicitante que eu tô falando.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Aí eu vou ter uma análise automática do garantidor que vai guarant.

**Marcelo Rodrigues (Marcelinho):** No, your Угу.

**Renan Santos:** Exato.

**Mateus Alcova:** entrar

**Renan Santos:** Mas a minha ideia seria que isso fosse paralelo. Esse guaran análisis também seria paralelo dentro desse escopo todo paralelo de garantidor. E aí só no e até esse resultado da política de garantidor que tá aí,

  
  

### **00:56:58**

  

**Vinicius Rodrigues:** M.

**Renan Santos:** ó. M. ficaria no paralelo também.

**Marcelo Rodrigues (Marcelinho):** Exato. Pode ser.

**Vinicius Rodrigues:** Mas,

**Renan Santos:** Ele fica todo todo no paralelo.

**Mateus Alcova:** Caraca.

**Vinicius Rodrigues:** mas a

**Renan Santos:** Aí se ele for aprovado, que daí é o acho que é o Grayzone dele ali, enfim. Eh, ah, agora agora tem esse ponto do Grayzone dele. É que o Grayzone dele deveria ser uma tarefa dele lá, né? Pelo que a gente tinha conversado, não é? Ele não vai dar gron na tarefa de formalization análisis dentro do garantidor.

**Vinicius Rodrigues:** resposta para essa decisão é, por exemplo, do que é esse ali é custo, né?

**Mateus Alcova:** É, é isso que eu pensei também, porque, pô, você, o solicitante, ele tem que tem o dever de ser aceito, aprovado,

**Renan Santos:** Entendi.

**Mateus Alcova:** tipo, antes de qualquer outra coisa, porque daí é a gente tá tipo, executando as coisas em paralelo e a chance de de gastar recurso à tua é bem alta, né?

**Renan Santos:** Tá.

**Mateus Alcova:** Mas é o os trade do offs,

**Marcelo Rodrigues (Marcelinho):** Да.

  
  

### **00:57:48**

  

**Mateus Alcova:** né? A gente tem é bom analisar mesmo.

**Vinicius Rodrigues:** É,

**Mateus Alcova:** Bem legal.

**Vinicius Rodrigues:** mas tecnicamente a gente pode fazer de todas as formas, tá?

**Mateus Alcova:** É.

**Vinicius Rodrigues:** É fechar,

**Mateus Alcova:** Aham.

**Vinicius Rodrigues:** fazer o join no início, no fim, no meio.

**Renan Santos:** Eh,

**Mateus Alcova:** Muito da hora.

**Vinicius Rodrigues:** Acho que é só modelar de acordo com que o negócio pedir.

**Renan Santos:** mas eu ia aquele link que a Érica apresentou lá ou se a Erikativer para mandar também?

**Mateus Alcova:** Ah, eu acho que tá diretamente na o link que a Erica apresentou.

**Renan Santos:** Eu falo o link porque eu não lembro se era Mir ou Figma.

**Mateus Alcova:** Ah, tá.

**Erika Miwa Takahama:** er tem aqui.

**Mateus Alcova:** É o é o Miro. Ah, não. E tá aqui, ó. Esse aqui, né?

**Erika Miwa Takahama:** ไป

**Renan Santos:** Isso porque aí tem a política do garantidor, pasta, ó, pasta completa, roda, roda política de garantidor. Aí ele tá ali, ó, análise de formalização do garantidor, entendeu? Eh, ele não cairia lá para ele não, ele não avançaria para rodar política de crédito se ele não for aprovado.

  
  

### **00:58:41**

  

**Renan Santos:** Ele não rodaria, desculpa, é, não rodaria formalization análises, né, se ele não for aprovado. Aí não sei se é isso que tá no teu desenho também ali,

**Mateus Alcova:** É, é isso.

**Renan Santos:** porque no teu desenho tem je análise manual,

**Mateus Alcova:** Eh,

**Renan Santos:** GR zone de análise manual tem que aprovar.

**Mateus Alcova:** se ele for rejected, aí eu aí a dúvida, né? Descarta ou troca de garantidor. É isso a sua dúvida, né?

**Renan Santos:** Certo, certo, entendi. Não tá,

**Mateus Alcova:** Se se pô o rejector

**Renan Santos:** cara. Acho que dá, dá para manter o fluxo assim, tá? Eu só acho que fica um pouquinho mais complexo pro orquestrador, mas desde que tá deixo configurado ali é o que o Vini falou, qualquer coisa de fazer.

**Mateus Alcova:** é com Aham.

**Renan Santos:** E assim eu entendi a questão do custo também.

**Vinicius Rodrigues:** É troca de garantidor ali, Mat. A gente sabe que não tem porque garantidor envolve trocar garantidor envolve trocar garantia, né?

**Mateus Alcova:** Faz sentido.

**Vinicius Rodrigues:** Então,

**Mateus Alcova:** Não existe isso, né?

  
  

### **00:59:26**

  

**Vinicius Rodrigues:** eh,

**Renan Santos:** É só se eu errei o dono do carro. É, isso é um bom ponto, tá? Eu a gente valida hoje quem é o dono do carro?

**Vinicius Rodrigues:** pois é, eu ia perguntar isso agora. Na esta antiga, a gente roda novamente a política de de titularidade para ver se bate o CPF do dom do garantidor com o CPF do cadastrado num veículo.

**Mateus Alcova:** Pera,

**Renan Santos:** Ó, tal,

**Mateus Alcova:** então a veicle análisis roda de novo.

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Vinicius Rodrigues:** roda de novo porque,

**Renan Santos:** então talvez teria que ter isso

**Vinicius Rodrigues:** pô,

**Marcelo Rodrigues (Marcelinho):** Isso. Só que diferente, não é a mesma análise, tem que ser outra,

**Mateus Alcova:** Ah, é o Ah,

**Marcelo Rodrigues (Marcelinho):** porque aí ele vai ter que pegar o dado do garantidor,

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Ah, entendi. Aqui é do solicitante, né, Marcelinho? M. Pom ponto você tá falando aí.

**Renan Santos:** é que a a essa política recebe persona,

**Vinicius Rodrigues:** Só isso não, essa política é antiga, né?

  
  

### **01:00:05**

  

**Vinicius Rodrigues:** Ela recebe e ela recebe placa e CPF.

**Renan Santos:** placa CPF. Aí eu tenho que passar um CPF do garantidor.

**Vinicius Rodrigues:** Então isso é a tupla que a gente precisa para entender, né? Se o CPF passa eh passado, bate com o CPF que a enfocar fornece.

**Renan Santos:** Boa. A gente não tinha mapeado isso mesmo,

**Marcelo Rodrigues (Marcelinho):** Sad

**Renan Santos:** Mar. Por isso que não tá no material e tá eh vale levantar para eles lá se é necessário.

**Mateus Alcova:** Tá.

**Renan Santos:** E pra gente fazer isso, a gente tem que rodar. Aí seria um step logo depois de criar o a person ali que é blocker para as outras,

**Mateus Alcova:** tá lá em cima.

**Renan Santos:** que daí não roda paradas outras.

**Marcelo Rodrigues (Marcelinho):** Mas, mas é que tá, se ele tá na tela conversando com o cliente, isso aí não tinha que ser feedback online.

**Vinicius Rodrigues:** Feedback

**Renan Santos:** É que daí não tem, né, cara, política que a gente olha, né? Não é o comercial que não é não é, vamos dizer assim, não é responsabilidade do comercial garantir que aquele CPF que a pessoa tá passando é do dono do veículo.

  
  

### **01:00:51**

  

**Renan Santos:** A gente tem que validar, né?

**Marcelo Rodrigues (Marcelinho):** E aí reabre de novo para ele. Volta para trás se não for.

**Renan Santos:** Não, nem cai para ele ainda, né? Vai ser não. Ah, entendi o que você falou. Sim, vai ter esse problema, vai voltar para trás. Ele vai pegar os dados, salvar. A gente roda uma política. Se a política de que não é da pessoa, ah, se bem que eu não sei, eu entendi um online, você falou agora, não precisa necessariamente porque que vai ser carteira, né? Não é uma stepp do comercial. Ele pode aguardar a análise, por exemplo, ele pode aguardar até step ser criada, sabe?

**Erika Miwa Takahama:** Mas aí se for, se não for eh,

**Renan Santos:** Se não for,

**Erika Miwa Takahama:** se não bater,

**Renan Santos:** ele tem que pedir, tem que avisar o cliente, eu imagino. Não sei como é que eles fazem hoje isso.

**Erika Miwa Takahama:** mas aí ele vai ter que ele tem a opção de editar os dados e tipo, ah, eu errei realmente o SPF dele aqui, vou colocar o novo.

  
  

### **01:01:41**

  

**Erika Miwa Takahama:** Aí eu vou vou voltar lá pros dados pessoais, edito e aí o que que acontece?

**Renan Santos:** precisaria,

**Erika Miwa Takahama:** É, vai ter tudo de novo.

**Renan Santos:** é, a gente precisaria, precisaria talvez reabrir a tarefa primeira lá que é de dados do garantidor

**Vinicius Rodrigues:** É CPF novo,

**Renan Santos:** ou reabrir.

**Vinicius Rodrigues:** Pers nova,

**Renan Santos:** É,

**Vinicius Rodrigues:** né?

**Renan Santos:** é, tem que reabrir porque você tem que salvar de novo, né?

**Marcelo Rodrigues (Marcelinho):** Só vai de novo,

**Renan Santos:** E aí entra entram alguns problemas,

**Marcelo Rodrigues (Marcelinho):** meu

**Renan Santos:** né? Porque a gente tem que salvar de novo, tirar que tava lá antes, tem que garantir que a LAP vai remover o anterior para colocar o tem algumas coisas aí para para fazer,

**Vinicius Rodrigues:** É verdade.

**Renan Santos:** tá? Mas cinco,

**Mateus Alcova:** Nossa\!

**Renan Santos:** três.

**Mateus Alcova:** Da hora esse fluxo,

**Vinicius Rodrigues:** É loucura.

**Mateus Alcova:** hein? Beleza. Tá bom.

**Renan Santos:** Eu, mas assim, vale confirmar com eles lá porque eles não trouxeram pra gente esse ponto. Talvez eles ou não tenham visão ou eles acham que talvez precisam,

  
  

### **01:02:23**

  

**Vinicius Rodrigues:** Uma

**Renan Santos:** não sei. Ou a própria política do garantidor lá no final faz isso, que daí seria problemático, porque a gente espera chegar até o final para descobrir que a pessoa não é dono do do carro, não. fez geometria,

**Mateus Alcova:** É,

**Renan Santos:** fez documentoscopia.

**Mateus Alcova:** cara, gastou todos os nossos dinheiros.

**Renan Santos:** Talvez tenha tem que rodar rodar ali mesmo, tá?

**Mateus Alcova:** Aham. Lá em cima, né? uma verificação. Beleza.

**Marcelo Rodrigues (Marcelinho):** O concorrente vai explorar a brecha aí.

**Vinicius Rodrigues:** uma coisa que a gente já pode já pode adiantar eh antes antes da pessoa já criar a peçon. é o próprio o próprio consultor, eh, a gente expou nos dados da do asset, o CPF do dono. Será que não vale fazer isso?

**Renan Santos:** Isso vem do da política.

**Vinicius Rodrigues:** Tentar enfocar.

**Renan Santos:** Ah, mas já já vem da política de andou no CPF do Nuno.

**Vinicius Rodrigues:** Vem o CPF do

**Renan Santos:** Ah, então não precisa rodar de novo a política, é só comparar o CPF. Eu não, eu assim não

  
  

### **01:03:17**

  

**Vinicius Rodrigues:** então. Mas não aí que tá.

**Marcelo Rodrigues (Marcelinho):** Mas a gente guarda.

**Vinicius Rodrigues:** É, não, mas aí,

**Renan Santos:** entendi.

**Vinicius Rodrigues:** mas aí você atribui ao consultor a responsabilidade de garantir que que aquele garantidor é de fato dono do veículo no olho, entendeu?

**Renan Santos:** Não, não.

**Vinicius Rodrigues:** Não tem política que responde isso.

**Mateus Alcova:** Ja.

**Renan Santos:** Eu eu eu acho que eu acho que não precisa abrir pro consultor que o CPF do cliente, mas a gente usa essa informação para comparar, entendeu? Porque daí não depende de política de novo. Eu posso criou a person, tá? Tô pensando, você cria person, a gente consegue comparar com seu de CPF, né, da política. E a gente já pode falar na hora para ele se tá errado ou não, alguma coisa assim, sabe? Porque daí ele sabe que o CPF que ele tá imputando não é o ele, ele não sabe qual CPF certo, mas ele sabe que o CPF que ele tá imputando não é o certo. Aí ele joga pro cliente de novo, sabe?

**Marcelo Rodrigues (Marcelinho):** Não,

  
  

### **01:04:03**

  

**Renan Santos:** Eu tô falando isso,

**Vinicius Rodrigues:** Então você quer fazer?

**Marcelo Rodrigues (Marcelinho):** só que era uma porção vazia mesmo, CPF.

**Renan Santos:** então eu tô pensando se a gente pode abrir, tô pensando em fraude mesmo, tá? Se eu falo com o CTF da pessoa,

**Marcelo Rodrigues (Marcelinho):** É, é verdade.

**Renan Santos:** o comercial pode simplesmente imputar o CPF da pessoa e tentar seguir, sabe? Não sei se é válido,

**Vinicius Rodrigues:** É aument

**Renan Santos:** por isso que eu levantaria lá pro time de risco, qual que é o caminho, mas se a gente já tem na política o CPF da pessoa que é dona, não precisa rodar política de novo, né? A gente já tem informação, né,

**Vinicius Rodrigues:** se baseia no que tá no output,

**Renan Santos:** para bater se baseia no cult.

**Vinicius Rodrigues:** né? Nem precisa reexecutar a política.

**Renan Santos:** É porque vou resultar,

**Vinicius Rodrigues:** Faz sentido.

**Renan Santos:** resar para ter o mesmo resultado. Eu achei que não tinha, achei que ele só falava se era não, dano e tipo,

**Vinicius Rodrigues:** Não traz o CPF.

**Renan Santos:** tá?

  
  

### **01:04:43**

  

**Erika Miwa Takahama:** Acho que seguindo essa mesma linha, eu tava pensando aqui, por que que não roda essa política de eh essa verificação ali, né, de dono,

**Renan Santos:** Ela

**Erika Miwa Takahama:** não dono quando cria person, porque a gente já acabou de pegar o CPF, né?

**Renan Santos:** meio que faz isso, só que a gente roda depois da análise de crédito da criação da person até o cliente fazer alguma coisa. Eh, nesse meio tempo a gente roda para saber se vereador ou não.

**Marcelo Rodrigues (Marcelinho):** É, é que justamente para saber se é se tem garantidora ou não, precisa dela.

**Mateus Alcova:** É roda aqui,

**Marcelo Rodrigues (Marcelinho):** Isso que precisa rodar antes.

**Erika Miwa Takahama:** Não, não,

**Mateus Alcova:** né?

**Erika Miwa Takahama:** mas quando a o consultor fori preencher o dado do garantidor,

**Renan Santos:** Ah, isso,

**Erika Miwa Takahama:** eh, ah, é isso que vocês estão falando.

**Renan Santos:** entendi.

**Erika Miwa Takahama:** Talvez não entendi certo, então.

**Renan Santos:** É isso. Aham. Depois que depois que ele que preenche os dados do garantidor, a gente valida se o CPF que ele colocou bate com o CPF do que foi retornado pela política de não?

  
  

### **01:05:35**

  

**Erika Miwa Takahama:** Tá. Então é logo depois do preenchimento, né, dos dados. Eu tava pensando que você tava falando que era depois dos documentos de enviar tudo.

**Renan Santos:** Não, não é se ficar tipo na política de garantidor fazendo isso sim.

**Erika Miwa Takahama:** Tá,

**Renan Santos:** Tem ter quear tudo que é ruim,

**Erika Miwa Takahama:** entendi.

**Renan Santos:** mas a ideia é logo depois de putar. Inclusive, eu acho que não deveria nem deixar salvar, cara,

**Marcelo Rodrigues (Marcelinho):** É, então o feedback online.

**Renan Santos:** porque nem grava nem grava a personal se tiver errado,

**Erika Miwa Takahama:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Ne.

**Renan Santos:** faz uma validação antes de gravar a

**Vinicius Rodrigues:** E isso que eu ia perguntar, esse cadastro da não. nova. Eh, você tá cadastrando uma pessoa garantidora ou você tá cadastrando uma pessoa qualquer?

**Marcelo Rodrigues (Marcelinho):** uma pessoa,

**Renan Santos:** uma pessoa especificamente garantidora.

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** Perfil. Eh,

**Vinicius Rodrigues:** então então então então não.

**Mateus Alcova:** isso mesmo, V.

**Marcelo Rodrigues (Marcelinho):** é, na verdade as duas,

**Mateus Alcova:** Garantior.

  
  

### **01:06:12**

  

**Marcelo Rodrigues (Marcelinho):** né? Você tá criando person associando.

**Vinicius Rodrigues:** Sim. É sim.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Mas essa essa associação ela vai acontecer de que forma?

**Renan Santos:** isso é

**Vinicius Rodrigues:** De maneira automática.

**Renan Santos:** automático.

**Vinicius Rodrigues:** Porque a gente porque naquele contexto a gente tá cadastrando uma pessoa garantidora daquela operação,

**Renan Santos:** É, a tarefa ali já teria que fazer essas duas coisas, tá?

**Vinicius Rodrigues:** tá? Beleza.

**Renan Santos:** Ela tem que criar uma person aqueles dados ou atualizar uma puro existente, se o CPF já existir, e associar aquilo ali com a LAAP, marcando que é um garantidor.

**Vinicius Rodrigues:** Ah, não. Então, então a ideia é então faz sentido.

**Renan Santos:** A própria tarefa tem que fazer tudo.

**Vinicius Rodrigues:** Acho que a ideia de dar o check no CPF ali naquele ponto vai funcionar.

**Renan Santos:** Eh,

**Mateus Alcova:** É válido também, né?

**Renan Santos:** a minha a minha única dúvida é se a gente pode abrir pro comercial qual o CPF do dono real do

**Mateus Alcova:** Uhum.

**Renan Santos:** veículo. Isso eu não tenho certeza.

**Vinicius Rodrigues:** Mas agora nem precisa, né?

  
  

### **01:06:54**

  

**Vinicius Rodrigues:** Porque o check é automático. Ó, tem teri cadastrar esse garantidor. Pô, quando eu cliquei em salvar, disse, ó, eh, eh,

**Marcelo Rodrigues (Marcelinho):** errå Eu

**Vinicius Rodrigues:** errou. Tipo o o a pessoa a pessoa eh a pessoa informada não é o dono do veículo.

**Mateus Alcova:** garantidor inválido.

**Vinicius Rodrigues:** Sem sem dizer qual que é o CPF do

**Renan Santos:** Isso. Exato. É a minha proposta. Eu só não sei se que que aconteceria ali, se ele vai perguntar paraa pessoa, ó, não deu certo aqui.

**Marcelo Rodrigues (Marcelinho):** abri um ticket aí pra gente.

**Renan Santos:** Me manda me manda do CPF ou ele vai mandar um ticket falando, ó, deu erro na hora de cadastrado.

**Vinicius Rodrigues:** Não fala assim, pô.

**Mateus Alcova:** Ai,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** Tô dando erro.

**Vinicius Rodrigues:** mas pode acontecer,

**Mateus Alcova:** velho,

**Vinicius Rodrigues:** né? Às vezes, às vezes, sei lá, vai que por um vacilo, acha que tá no nome da pessoa e tá em outra.

**Marcelo Rodrigues (Marcelinho):** Что?

**Mateus Alcova:** cara,

**Vinicius Rodrigues:** Não.

**Mateus Alcova:** isso aqui é muito importante, galera.

  
  

### **01:07:31**

  

**Mateus Alcova:** Muito bom, hein?

**Renan Santos:** É,

**Mateus Alcova:** Nossa, eu passei total nesse aqui.

**Renan Santos:** eu eu eu conversaria com eles para entender se eles já resolveram isso na antiga e como, mas eu concordo que é isso, cara. É na hora ali falar a o CPF não bate com o nome da pessoa que é adorou do veículo. Um erro bem claro para eles ali que eles vão saber que é isso para não perguntar para nós e sei lá. Aí pode falar com o cliente para falar: "Ó, cliente CPF me passou aí não é o dono do veículo."

**Vinicius Rodrigues:** Você quer que eu te diga como é que é feito na história antiga? É bem zoado. É, a gente roda automático. Se rodar automático, a gente grava lá. Pô, ele é o dono. Mas se não, quando não é o dono, a gente não grava. Mas a gente habilita no MDO a opção dele fazer isso. Por quê? Porque a gente estava cobrindo um cenário onde não onde a fonte podia estar disponível,

  
  

### **01:08:18**

  

**Renan Santos:** Sim.

**Vinicius Rodrigues:** não tinha como recuperar quem quem era o dono. Mas aí na prática a pessoa pode o o consultor pode simplesmente dizer que ele é o dono. Eh, é uma brecha, mas é porque a a o MDO ela é bem permissiva, né?

**Renan Santos:** É,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** eu eu ia eu ia perguntar justamente isso. Tipo, o fornecedor que a gente usa no começo da esteira, ele tem ser mais barato e pode ser que ele esteja errado. Será que não tem casos em que ele tá desatualizado?

**Vinicius Rodrigues:** pode acontecer.

**Renan Santos:** Já tá no nome do garantidor de verdade. Fez, alguém transferiu agora,

**Vinicius Rodrigues:** É isso.

**Renan Santos:** acabou de comprar o carro, tá no nome dele já,

**Vinicius Rodrigues:** É isso mesmo.

**Renan Santos:** mas o fornecedor não pegou ainda. Aí não é

**Vinicius Rodrigues:** O debate era todo em relação a inclusive a esse ponto do D do D mais 1, D+ 3 lá de fonte desatualizada.

**Renan Santos:** isso aí.

**Vinicius Rodrigues:** M.

**Renan Santos:** Talvez teria que abrir uma tarefa de formalização.

  
  

### **01:08:58**

  

**Marcelo Rodrigues (Marcelinho):** Acho que é só um ordem. Yeah. né?

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Não, acho que só um ordem na tela. Olha, atenção. Não, esse carro parece não ser o dono. Aí a pessoa confirmou, você comprou recente?

**Renan Santos:** Isso boa perfeita.

**Marcelo Rodrigues (Marcelinho):** Ah, comprei recente. Aí vamos embora. Vai evitar o refluxo depois, né?

**Renan Santos:** É por isso que por isso que eu perguntaria, não sei se o erro é a melhor solução, porque eu não sei se eles têm outros cenários que já acontecem na estra antiga que eles contornam que se deveria.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Aí eu iria para risco, tá? perguntar pro time de risco lá sobre cenário.

**Mateus Alcova:** Legal. Vou.

**Renan Santos:** Acho que ele é ma ali é com a Adri e é tem que ser com ela ali agora porque a Bruna tá fora,

**Mateus Alcova:** Aham.

**Renan Santos:** mas eu não sei, talvez formalização ajude lá. O Dalpon talvez também saiba lá explicar.

  
  

### **01:09:31**

  

**Mateus Alcova:** Tá bom. Dalton e Adri. Adri, Adriel, né? Adri,

**Renan Santos:** Adri é Adriel,

**Mateus Alcova:** Adriel.

**Renan Santos:** Adriel Pacheco.

**Mateus Alcova:** Beleza.

**Renan Santos:** Dalton é só Dalton em Downtown. Tem que falar,

**Mateus Alcova:** Down.

**Renan Santos:** tem que falar o town.

**Mateus Alcova:** Da hora, né? Da eh.

**Renan Santos:** O downtown e o é porque quem a gente é f\*\*\*. A gente tava tratando com cor e com a Bruno. Os dois estão de férias aí agora tá o Dalton e a Adri. E aí pode ser que eles estão menos contexto, mas eles estão respondendo meio rápido. Acho que tá funciona também. Tá

**Mateus Alcova:** Boa. Beleza, já adicionei aqui, tá? Pra gente ficar esperto nisso aí. Ã, boa.

**Renan Santos:** aí, Marcelinho. Refinamento com humanos aqui tá trazendo resultados que o canal não deu, hein, cara. Viu?

**Mateus Alcova:** Eh, exatamente,

**Renan Santos:** Tem que ter humano ainda.

**Mateus Alcova:** exatamente. Não, mas eu que fiz.

**Renan Santos:** O humano já passou.

  
  

### **01:10:14**

  

**Mateus Alcova:** É culpa minha isso aí, né? Eu que fiz o refinamento.

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** Não, pô.

**Renan Santos:** que eu brinquei com o Marcelinho numa outra agenda que o que a gente tinha que você quiser marcar o refinim dele.

**Marcelo Rodrigues (Marcelinho):** Tudo bem?

**Renan Santos:** Não, refinim agora é online. Aí ela faz aqui,

**Marcelo Rodrigues (Marcelinho):** Agora com I eu boto aqui e faz.

**Renan Santos:** a gente resolve.

**Marcelo Rodrigues (Marcelinho):** Não, mas já tá, já tinha refinado tudo. A gente já tinha refinado tudo da solução.

**Mateus Alcova:** Nossa,

**Marcelo Rodrigues (Marcelinho):** Agora é só ver se o código aceita. Aí ela sabe fazer.

**Mateus Alcova:** é muito bom.

**Renan Santos:** Boa, boa.

**Mateus Alcova:** Boa, galera. Então, continuando rapidão aqui, eh, o que falta daí é criar essa política, né, aqui no caso, né, do garantidor. Eu, no canal temporário sobre esse perfil, eu já perguntei como que vai ser isso, eh, se a gente precisa abrir um chamado, como que funciona. Eh, então eles já estão indo atrás dess desse escrito, o que que eu preciso enviar também, né, eh, para essa política.

  
  

### **01:11:04**

  

**Mateus Alcova:** H, e aí entra a fase quatro, que sinceramente eu não estressei muito ainda ela, eh, não consegui chegar nela ainda, porque vocês viram aí, é muito muitos casos para ver antes, né, de requisitos ali antes. Mas aqui foi o que a IA pegou de histórico de todas essas reuniões que a gente teve sobre e tudo mais, que é pós ali o formalization análise, né? E aí entra um fluxo aqui, um step novo, né? Eh, claro, tem a validação manual ainda, né, sobre tudo que foi inserido, eh, e se aprovado, aí entra o contractory customer, né, do collateral ou guardar agora, né, faltou o colater aqui. Você

**Marcelo Rodrigues (Marcelinho):** Então esse ponto que eu fiquei em dúvida não é um contrato só.

**Renan Santos:** Não, o garantidor tem um contrato diferente.

**Marcelo Rodrigues (Marcelinho):** Nossa, é dois separados. Ah, è dif. na esteira. Então, antiga,

**Renan Santos:** Não, est antiga também é diferente. Eu não sei se talvez a minuta seja a mesma.

**Marcelo Rodrigues (Marcelinho):** não era o mesmo. Era, é o mesmo coisa,

  
  

### **01:12:05**

  

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** ela só tem uma assinatura a mais da Click.

**Renan Santos:** não, mas a CXN gera um ID diferente para para cada um.

**Marcelo Rodrigues (Marcelinho):** Isso. Mas é o mesmo documento.

**Renan Santos:** Acho que sim. O documento é o mesmo. Ele vai ler.

**Mateus Alcova:** fala para reutilizar step,

**Renan Santos:** Exato.

**Mateus Alcova:** Marcelinho não

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** tá. Desculpa.

**Marcelo Rodrigues (Marcelinho):** então isso,

**Renan Santos:** Step de contrato não precisa, cara.

**Mateus Alcova:** precisa.

**Renan Santos:** Uma específica pro garantidor?

**Marcelo Rodrigues (Marcelinho):** isso é porque é uma assinatura,

**Mateus Alcova:** Ô,

**Vinicius Rodrigues:** No.

**Mateus Alcova:** legal.

**Renan Santos:** Não preciso, é a mesma.

**Marcelo Rodrigues (Marcelinho):** tipo, a assinatura já compõe todo mundo que precisa assinar lá, né?

**Renan Santos:** Boa. Foi mal. É que eu eu tava com a tela escura aqui, só ouvindo e falando. Não tava vendo nada.

**Mateus Alcova:** Uhum.

**Renan Santos:** Agora voltou a tela.

**Mateus Alcova:** É que de novo eu fui muito guiado também por essa experiência aqui, né?

  
  

### **01:12:44**

  

**Mateus Alcova:** Eh, também tem o step aqui,

**Marcelo Rodrigues (Marcelinho):** Да.

**Mateus Alcova:** mas a gente pode também copiar esse mesmo step, né? É, tudo tá olhando pra láp aqui, tá? Tá OK, né? Eh, deixa eu só ver como que ficou a experiência em tela. Pera aí.

**Renan Santos:** Mas a gente tinha falado disso com a Érica mesmo lá de tá separado porque facilitaria para alguns cenários,

**Marcelo Rodrigues (Marcelinho):** Acho que é

**Renan Santos:** mas acho que não precisa ser mais stepica. Dá para deixar tudo junto mesmo.

**Mateus Alcova:** Ah,

**Erika Miwa Takahama:** É isso que eu perguntar.

**Mateus Alcova:** legal.

**Erika Miwa Takahama:** Eh, o melhor caminho, então, é a gente fazer um só pras pros dois. Aí vai tá tudo aqui dentro.

**Renan Santos:** Isso porque é contra que gerencia isso aí.

**Mateus Alcova:** Ah, legal.

**Marcelo Rodrigues (Marcelinho):** isso. É verdade.

**Erika Miwa Takahama:** Mas aí o link de cada eh contrato a gente vai conseguir diferenciar também para que o consultor consiga copiar e enviar para pessoas.

**Renan Santos:** É, eu acho que são links diferentes, são ideias diferentes.

  
  

### **01:13:27**

  

**Renan Santos:** Se for o mesmo até mais fácil, manda o mesmo pros dois, tá? E a CXIn se vira para identificar.

**Gustavo Bertolino:** Ah.

**Renan Santos:** É que a CSN tem que saber quem tá assinando, por isso que ela gera ideia diferente. Por mais que a minuta seja o mesmo, ela tem que saber quem que tá fazendo aquela assinatura, por isso que ela ela modifica, tá?

**Erika Miwa Takahama:** É,

**Renan Santos:** Eh,

**Erika Miwa Takahama:** eu, eu entendi que sim, realmente tem o o ID vai diferente,

**Renan Santos:** aí conta.

**Erika Miwa Takahama:** mas ali no portal a gente vai ter um step,

**Renan Santos:** É isso.

**Erika Miwa Takahama:** mas a gente vai ter vários links.

**Renan Santos:** Na mesma chamada para contract, ele vai gerar mais de um link.

**Erika Miwa Takahama:** Tá,

**Renan Santos:** E esse esse link que o consultor vai precisar ter acesso ali.

**Erika Miwa Takahama:** tá. Então eu vou colocar o link, talvez na planilha que tá lá embaixo de falando. Eh, não sei se você consegue ir lá no no Figma, Mat.

**Mateus Alcova:** Consigo sim. Eh, aonde exatamente essa parte?

  
  

### **01:14:11**

  

**Erika Miwa Takahama:** Isso é nessa parte mesmo. Aí dá um zoomzinho nessa parte de onde tem as tags.

**Mateus Alcova:** Opa.

**Erika Miwa Takahama:** Isso. Eh, aqui embaixo tem todas as assinaturas que precisam ser assinado, né? E aí tem o signatários, o proposer e o outro nome que eu não sei como, qual é o nome que a gente tem que colocar. E aí do lado eu posso tentar colocar o link de cada um desses contratos para que ele envie, porque é um para pro principal e o outro pro garantidor, né?

**Mateus Alcova:** Cara, mas hum.

**Renan Santos:** Só, só um detalhe aqui,

**Mateus Alcova:** M.

**Renan Santos:** Érica. Eh, eu não sei,

**Erika Miwa Takahama:** Aham.

**Renan Santos:** eu não sei se você tava propondo fazer esse layout do zero, mas ele já existe na tela de contrato.

**Erika Miwa Takahama:** Existe.

**Renan Santos:** Eh, e esse que tá na tela de contrato é contract que mexe lá, tá? Eh, para colocar os links aí, teria que pedir para eles adicionar adicionar.

**Erika Miwa Takahama:** @renato,

**Renan Santos:** Aquela.

  
  

### **01:14:58**

  

**Erika Miwa Takahama:** foi ele que fez essa tela.

**Renan Santos:** O Renato então tá aí, ó. Mas o Renato ele já não é de orquestration mais.

**Marcelo Rodrigues (Marcelinho):** É de home agora.

**Renan Santos:** Agora ele é contra aquilo.

**Mateus Alcova:** Ó,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** agora de home.

**Erika Miwa Takahama:** Droga,

**Mateus Alcova:** Mas esa aí, isso aqui já existe hoje, é isso no backofice?

**Erika Miwa Takahama:** já existe,

**Mateus Alcova:** Essa é a minha dúvida.

**Renan Santos:** Existe no BCO essa visualização.

**Erika Miwa Takahama:** já é numa nova uma outra aba,

**Mateus Alcova:** Ah, legal, cara.

**Erika Miwa Takahama:** acho que ah, só tá como contrato.

**Mateus Alcova:** Aham.

**Renan Santos:** É.

**Erika Miwa Takahama:** Aí a proposta era trazer essa visualização aqui, só que com o link do garantidor, né?

**Mateus Alcova:** aqui, né? Ele ser possível copiar,

**Erika Miwa Takahama:** Isso,

**Mateus Alcova:** né?

**Erika Miwa Takahama:** exato.

**Mateus Alcova:** É, cara.

**Erika Miwa Takahama:** Tá.

**Mateus Alcova:** Por isso que eu criei a subtesque lá para para levantar esses esses requisitos aí, porque eu realmente não sabia desse fluxo.

**Renan Santos:** Boa. Mas daí,

  
  

### **01:15:39**

  

**Vinicius Rodrigues:** Mas aí

**Renan Santos:** resumindo, a tarefa de contrato, ela pode ser uma só para essa com para esse mesmo layout. Aí dentro do layout lá, do que contract já fez, eles teriam que disponibilizar o link separado de cada um,

**Gustavo Bertolino:** o

**Renan Santos:** tá? Pro pro postor poder copiar o link, certo?

**Vinicius Rodrigues:** é de fato abrir uma um step só para poder fornecer informação não é muito escalável, né?

**Mateus Alcova:** Perfeito.

**Renan Santos:** Aí tem um ponto, Érica,

**Marcelo Rodrigues (Marcelinho):** Mas

**Renan Santos:** para colocar o link que não é um link para cada um desses itens, tá? O parente CD e o CCB eles ficam no link só,

**Erika Miwa Takahama:** São dois, né?

**Renan Santos:** se eu não me engano.

**Erika Miwa Takahama:** É,

**Marcelo Rodrigues (Marcelinho):** é por pessoa,

**Erika Miwa Takahama:** então É.

**Marcelo Rodrigues (Marcelinho):** né? É por hole,

**Renan Santos:** É por pessoa isso aí.

**Marcelo Rodrigues (Marcelinho):** né? Por papel.

**Renan Santos:** Talvez eles tenham que adaptar a tabela aí para ficar um pouco diferente também. Nada impede deixar os o copiar link do lado e ser o mesmo link dos dois itens também.

  
  

### **01:16:28**

  

**Erika Miwa Takahama:** Ah.

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** Acho que é mais é o mais fácil para resolver.

**Mateus Alcova:** Ah, boa, galera. Mas eh esse passo aqui final, eu realmente não estressei muito, tá? Como vai ser? Não consegui chegar aqui ainda. Ah,

**Renan Santos:** Tranquilo.

**Mateus Alcova:** bom, mas por hora é isso, tá? Que eu analisei.

**Renan Santos:** Pouca coisa,

**Mateus Alcova:** Só isso.

**Renan Santos:** hein, cara.

**Mateus Alcova:** Pouca coisa,

**Renan Santos:** Pouca coisa.

**Mateus Alcova:** graças a Deus. Muito bom. E tem sido muito da hora, galera.

**Renan Santos:** Boa.

**Mateus Alcova:** Muito massa.

**Marcelo Rodrigues (Marcelinho):** Muito bom,

**Renan Santos:** Fechou.

**Marcelo Rodrigues (Marcelinho):** parabéns.

**Renan Santos:** Aí,

**Marcelo Rodrigues (Marcelinho):** Pou,

**Renan Santos:** cara, acho que a gente não tem outro assunto para quarta-feira. Se você conseguir levantar esses pontos, se quiser fechar alguma coisa na no refin de quarta,

**Mateus Alcova:** Uhum.

**Renan Santos:** a gente pode fazer cinc mais uma cink na quarta deitar com o desenho,

**Mateus Alcova:** Ah, super top.

**Renan Santos:** com o desenho final ali.

**Mateus Alcova:** Uhum.

  
  

### **01:17:14**

  

**Renan Santos:** E aí assim,

**Mateus Alcova:** Beleza,

**Renan Santos:** eh, como é uma é muito extenso, o que a gente já tiver certeza que vai precisar e como vai ficar, já dá para ir adiantando tesques, tá?

**Mateus Alcova:** tá?

**Renan Santos:** Enquanto a gente tá tirando algumas dúvidas, o que já é mais concreto, a gente já pode começar a puxar em paralelo essas revisões, tá? Então, por exemplo, a gente tá falando do final aqui do contrato, cara, criar link do contrato, tal, pô, deixa para depois a gente vai criando o outro começo, eh,

**Mateus Alcova:** Não,

**Renan Santos:** as questões começos, mas acho que o o o que é core ali que ainda falta definição, esse a gente tem que tirar eh definir logo para conseguir gerar tes querido.

**Mateus Alcova:** beleza. Mas como macro assim, tá indo numa linha legal, né, galera? Eh, que vocês beleza,

**Renan Santos:** Sim, sim.

**Mateus Alcova:** fechou. Que esse era o principal. Ah, beleza,

**Renan Santos:** Top.

**Mateus Alcova:** fechou.

**Renan Santos:** Isso aqui que o Vini mandou aqui,

**Vinicius Rodrigues:** Oh.

**Renan Santos:** ó. Esteira antiga, só perde ali se o cliente não tiver interessado, que eles fazem de tudo para converter.

  
  

### **01:18:07**

  

**Renan Santos:** É, é um problema até paraa nova, porque a gente tá tentando bater a conversão da estera antiga. Como a Estera antiga resolve de tudo que é jeito para poder converter um lead, eh, a gente talvez tenha que ter alguma possibilidade de resolver de qualquer jeito. Até a questão que a gente briga muito, tipo, ah, se editar a renda, por exemplo, eh, na antiga, tem como editar a renda do cliente quantas vezes quiser e na nova a gente não quer colocar porque tem custo, tem risco envolvido, várias coisas, cara. é um percentual de litro que eles conseguem resolver lá que a gente não consegue resolver aqui. Então a gente tem esse problema de conversão. Se a gente não bater ali na conversão da estera antiga, talvez a gente tem que abrir tanto quanto a esteira antiga apta,

**Mateus Alcova:** Caraca,

**Renan Santos:** só para ficar no radar assim,

**Mateus Alcova:** velho. Jogar sujo mesmo,

**Renan Santos:** porque não dá para é não dá para trocar não dá para trocar esteira

**Mateus Alcova:** né? Jogar sujo mesmo. Foi mal.

  
  

### **01:18:57**

  

**Renan Santos:** assim. É difícil, cara. A gente vai ter que deixar fazer uns gol de mão aqui também, porque senão a gente não não consegue fechar o a o programa aí de modernização.

**Vinicius Rodrigues:** É, o MDO foi construído sem saber o jeito certo, né, pô? É o jeito que eu preciso para hoje.

**Renan Santos:** Isso a gente nem questionava,

**Vinicius Rodrigues:** Agora é não,

**Renan Santos:** né, menino? A gente nem questionava,

**Vinicius Rodrigues:** pô.

**Renan Santos:** né, se tá

**Vinicius Rodrigues:** É, pareceu um novo caso aqui, cara. Cara, tem um carro voador da da Tesla.

**Marcelo Rodrigues (Marcelinho):** da Tesla.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** Agora

**Vinicius Rodrigues:** vamos suprir.

**Mateus Alcova:** É, vocês viram isso aí,

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** cara? Que absurdo,

**Vinicius Rodrigues:** força do Aí já bota na no MDO.

**Mateus Alcova:** velho.

**Vinicius Rodrigues:** Força do propulsor é novo atributo da da da do asset. Loucura, cara.

**Mateus Alcova:** Mo bom,

**Gustavo Bertolino:** Ja.

**Mateus Alcova:** velho.

**Vinicius Rodrigues:** Ô, ô, Renan e Marcelinho, eh, todo mundo, na verdade. Depois, cara, se puder dar atenção lá na trad de de sobre a mesa de crédito, cara, porque é,

**Marcelo Rodrigues (Marcelinho):** Putz, voltou de novo, né, cara? De novo batendo na trave lá parada.

**Vinicius Rodrigues:** então é porque acho que a gente

**Renan Santos:** Aquela, aquela que o Marcelo ia só trazer a solução pra gente, já tava tudo pronto, agora ele não trouxe solução.

**Vinicius Rodrigues:** então então ela ela acatou a ideia que é a ideia é é

**Marcelo Rodrigues (Marcelinho):** Vamos,

**Renan Santos:** Certo.

**Marcelo Rodrigues (Marcelinho):** vamos parar na são, sen misturar tudo aí da stop.

**Vinicius Rodrigues:** desculpa,

**Renan Santos:** Ah, boa,

**Vinicius Rodrigues:** verdade.

**Renan Santos:** boa.

**Vinicius Rodrigues:** Ne.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Mateus Alcova:** Ô, valeu, galera.

  
  

### **A transcrição foi encerrada após 01:20:05**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr