# ð Observações  

 19 de fev. de 2026

## Novo Auto Equity - Tech Discovery

Convidados [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Debora Araujo Pereira](mailto:debora.pereira1@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com.br) [Andre Massafra Almeida](mailto:nexmuv.aalmeida@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Lucas De Medeiros Santos](mailto:lucas.santos1@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com)

Anexos [Novo Auto Equity - Tech Discovery](https://www.google.com/calendar/event?eid=N2NvNmxlcHQxbnEzYjNhZjdnOG85aG5hZWYgcmVuYW4uc2FudG9zMkBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.5oz2ikz5zqnr) [Gravação](https://drive.google.com/file/d/1rgiMQGgi9ck44myGTCjExRGhVAolB9gu/view?usp=drive_web) 

  

### Resumo

Aurelio Saraiva apresentou uma nova esteira de execução automática na Creditas, focada em um modelo de desenvolvimento orientado a tarefas (automatizadas, de interação com o usuário e de *backoffice*), em que o orquestrador controla o fluxo total, mas as tarefas são autossuficientes e se comunicam por meio de eventos emitidos pela *Low Application* (LAP). O grupo discutiu a necessidade de criar uma V2 do recurso de *steps* da LAP para incluir regras de transição de estado, conforme questionado por Vinicius Rodrigues, e a importância de Aurelio Saraiva padronizar as nomenclaturas de *steps*, enquanto Marcelo Rodrigues (Marcelinho) ressaltou a importância de padronizar as nomenclaturas de *steps*. O grupo também abordou a responsabilidade do serviço *Auto Equity Loan* na coleta e enriquecimento inicial de dados, a distinção entre resultado de política de crédito e ações subsequentes no fluxo, e a necessidade de envolver especialistas em crédito e *pricing*, com Renan Santos se comprometendo a organizar reuniões futuras para definir o *workflow* completo em um desenho BPMN.

### Detalhes

  - **Novo Modelo de Desenvolvimento Baseado em Tarefas**: Aurelio Saraiva apresentou uma nova esteira de execução automática na Creditas, que visa mudar a forma como os produtos internos são desenvolvidos, focando em um conceito orientado a tarefas. Eles se concentrarão em três tipos de tarefas: automatizadas (como executar políticas em segundo plano), de interação com o usuário (como assinatura de contrato ou coleta de Pix) e de *backoffice* com agentes humanos ([00:00:00](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.lr4yjj9s3wr5)). A sugestão é criar um diagrama de sequência baseado em tarefas para desenhar a esteira perfeita, permitindo que as tarefas sejam autossuficientes e minimizando as dependências entre as equipes ([00:01:12](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.nnqluyr5j4gy)).
  - **Função do Orquestrador e Tarefas Autossuficientes**: O conceito é que as tarefas devem ser autossuficientes, podendo ignorar o orquestrador no que diz respeito à sua execução ([00:03:34](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.ouw5zjbg90rf)). Uma etapa pendente (como *análise de crédito pending*) emite um evento, e um sistema de regras reage a esse evento, executa a tarefa em segundo plano e, ao concluir, informa de volta à *Low Application* (LAP) que a tarefa finalizou com sucesso ou falha ([00:04:42](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.komuhkoa3bt9)). O orquestrador é o responsável por controlar e orquestrar o fluxo total de tarefas, interagindo principalmente com a LAP para determinar a próxima etapa uma vez que as tarefas paralelas foram concluídas ([00:06:36](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.ov45d7i6kgd4)).
  - **Comunicação Orientada a Eventos via Steps**: A arquitetura proposta é fortemente orientada a eventos, onde a emissão de um evento por uma *step* (etapa) funciona como um comando para que outro serviço reaja e execute a ação necessária, sem conhecer o orquestrador ([00:04:42](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.komuhkoa3bt9)) ([00:08:48](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.g59klntmxvqe)). Tanto o orquestrador quanto os sistemas adjacentes escutam os eventos de *step*. O orquestrador reage a *steps* concluídas para definir a próxima etapa, enquanto os executores reagem a tarefas que estão pendentes e precisam ser executadas ([00:09:39](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.kr8n2t9xeee8)).
  - **LAP como Emissor Central de Eventos**: Foi esclarecido que é a LAP, e não o orquestrador, quem emite os eventos de alteração de *step* ([00:11:38](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.xls6ocbn4ncp)). O orquestrador apenas comanda a alteração na LAP, e a LAP, por sua vez, emite o evento tecnicamente, reforçando que os sistemas que reagem à execução de tarefas não precisam conhecer o orquestrador ([00:12:20](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.6j4wtezcc71x)).
  - **Mecanismo de Conclusão de Tarefas Assíncronas**: Para que o orquestrador (como o Temporal IO) saiba que uma tarefa assíncrona foi concluída, o processo utiliza *sinais*. A atividade entra em um estado de espera (*wait*), e quando a tarefa é concluída externamente, a LAP emite um sinal para o Temporal IO, que libera a tarefa e a marca como concluída no *workflow* ([00:13:14](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.rwfca4a0w0xi)).
  - **Abstração e Irrelevância do Orquestrador para a Tarefa**: A tarefa em si (a lógica de execução) não reside no orquestrador, mas sim em um *worker* da *Business Unit* (BU) que executa a tarefa e conversa com os sistemas necessários (como *decision* ou *pricing*) ([00:15:09](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.q81hejgo5fik)). Aurelio Saraiva enfatizou que o orquestrador é irrelevante para o processo da tarefa, pois a lógica de fluxo poderia ser configurada até mesmo em um arquivo YAML que a LAP leria para saber o próximo passo ([00:16:05](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.cq2qre19nxxe)).
  - **Garantia da Transição de Estado e Regras da LAP**: Vinicius Rodrigues questionou onde estaria a garantia da transição de estado da máquina, já que a LAP atualmente permite a transição entre diferentes *steps* sem regras. O grupo concordou que, embora não haja uma regra atualmente, é necessário alinhar as regras do jogo e considerar se sistemas externos ao orquestrador podem criar ou concluir *steps* pendentes, talvez definindo isso no contrato entre o orquestrador e a LAP ([00:19:33](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.y8lfblgrgvfk)).
  - **Versionamento de Steps e Padronização de Nomenclaturas**: O grupo discutiu a possibilidade de criar uma V2 do recurso de *steps* da LAP para incluir regras, já que o modelo atual funciona mais como um histórico. Marcelo Rodrigues (Marcelinho) ressaltou a importância de padronizar os nomes dos *steps* e ser mais opinativo com a nomenclatura, talvez usando um *enum* dentro da LAP para garantir que apenas *steps* conhecidos sejam criados ([00:21:49](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.56s7lrx8ed9u)) ([00:23:37](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.rnhsvcn5c0ks)).
  - **Fluxo de Análise de Crédito e Sincronia de Dados**: O fluxo para a análise de crédito envolve o sistema de regras (CRIVO) que, por ser assíncrono, retorna a decisão em um evento separado, que o *Auto Equity Loan* consumirá, processará e usará para atualizar a *step* da LAP como finalizada ([00:24:40](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.67vwym5js6w)). Discutiu-se que o serviço do lado da BU deve ter a responsabilidade de coletar as informações necessárias para a análise de crédito e enviá-las, em vez de depender que a plataforma de decisão as colete diretamente, devido às limitações do CRIVO e ao aumento da latência ([00:35:24](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.h69acex5655r)).
  - **Início do Processo de Orquestração com LAP Created**: O grupo debateu o ponto de partida do orquestrador, decidindo que ele deve ser acionado automaticamente a partir do evento *LAP created* para a nova esteira, embora isso possa exigir tratar casos excepcionais de produtos que não desejam iniciar o processo imediatamente ([00:26:39](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.74tvorxrwc9l)). Eles decidiram seguir o padrão de automação primeiro e lidar com casos específicos (como produtos existentes) posteriormente ([00:27:42](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.ukyiwuw2whx2)).
  - **Separação de Produtos para Evitar Side Effects**: É uma premissa crucial sinalizar o tipo de LAP, separando os tipos de produtos para a esteira antiga e para a nova, provavelmente criando um novo *Product Name* (como *Auto Equity*) para a nova esteira. Isso é necessário para evitar *side effects* e problemas no ecossistema antigo, que podem estar escutando eventos do *Product Name* original ([00:29:33](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.wqd7ixmtg1gh)).
  - **Documentação dos Dados da LAP**: Eduardo Maçan questionou a documentação dos dados da LAP, além dos *steps*. Embora a LAP seja flexível com a maioria dos campos sendo opcionais (com exceção de *Product Name*), o grupo mencionou que existe o Swagger no Creditas Dev com a especificação Open API, que descreve os campos existentes ([00:31:59](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.sm8o39uz4rhx)) ([00:34:31](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.pjig4n7d6ehv)).
  - **Estratégia de Enriquecimento de Dados a Partir do Acquisition**: O grupo discutiu a coleta de dados, concluindo que o serviço *Auto Equity Loan* precisará, em um momento inicial, consultar o *Acquisition* para pegar dados de telas anteriores, criar ou atualizar *Person* e *Assets* na plataforma e, em seguida, criar a LAP com essas referências ([00:38:48](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.f773r3mt959i)). O objetivo é que, após o início do fluxo, não haja mais dependência de consultar o *Acquisition*, utilizando apenas os dados copiados para os componentes da plataforma ([00:40:36](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.izq1bmwdhbch)) ([00:44:29](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.444wa88u8611)).
  - **Elegibilidade Inicial e Escopo do Auto Equity Loan**: Ronaldo Dias levantou a preocupação de que o novo *Auto Equity Loan* precisa lidar com a inteligência de elegibilidade inicial. Concordou-se que faz mais sentido que essa lógica de elegibilidade e o enriquecimento de dados a partir do *Acquisition* fiquem no *Auto Equity Loan* (que é um serviço de domínio da BU) em um momento inicial, em vez de integrá-la diretamente ao *Acquisition*, para uma evolução mais gradual ([00:47:45](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.etm9vwi9orxh)).
  - **Criação de Steps via Post para LAP**: Foi confirmado que o orquestrador inicia as tarefas fazendo um *POST* na LAP para criar a *step* (etapa), e a LAP então emite o evento *Step Created V2* ([00:51:50](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.w7g6thocxgpe)). As etapas são consideradas imutáveis, seguindo o conceito de que se deve sempre criar uma nova *step* em vez de atualizar uma existente ([00:53:25](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.yb4fmd6can5e)).
  - **Resultado da Política e Ação no Fluxo**: A discussão inicial focou na distinção entre o resultado da política de crédito (rejected, grayzone, approved) e a ação subsequente no fluxo de negócio. Em um primeiro momento, limitações do processo indicam que a *grayzone* será tratada como um descarte do *lead*, destacando que o resultado da política não se traduz em uma ação única (um para um) no fluxo ([00:58:53](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.2ztfhaq9k8pn)). O orquestrador não deve criar um evento de rejeição ao ouvir um evento de crédito rejeitado, pois esse evento já poderia ser usado, mas a *API Auto Lance* ouvir o evento diretamente geraria dores de orquestração ([00:59:46](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.1dmy762q3ldx)).
  - **Descarte da Aplicação (LAP) pelo Orquestrador**: Foi sugerido que o próprio orquestrador deveria ser o responsável por descartar o *application* (LAP), com base em uma série de condições ([00:59:46](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.1dmy762q3ldx)). O descarte nem sempre é o resultado, e o fluxo do orquestrador deve encerrar seu próprio fluxo, podendo ter regras de tempo diferentes por tipo de cliente ([01:00:39](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.m336bb7mhy4p)).
  - **Razão do Descarte e Contexto da Step**: Foi levantado que a razão do descarte está no evento de resultados da política, e se o orquestrador apenas ouvir a *step*, ele não teria como saber a razão do descarte para tomar decisões. Não é o contexto do orquestrador saber esse detalhe, pois envolveria chamar regras de negócio e informações sensíveis da BU ([01:01:31](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.7hqvapmg324e)).
  - **Tradução do Resultado da Política para Evento de Step**: Foi considerado ideal transformar o resultado da política em um evento de *step* para que as regras sejam baseadas somente na *step* e não em resultados intermediários. O orquestrador reagiria à atualização da *Step*, abstraindo o resultado de políticas ou chamadas síncronas ([01:02:26](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.ndhs544ahou)).
  - **Rastreabilidade e Logs de Auditoria**: O rastreamento de ações no sistema foi discutido, e foi afirmado que o *completed* já possui log de auditoria indicando qual sistema *backend* realizou a atualização ([01:03:34](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.ddoeout2mtvn)). O orquestrador deve realizar a foto da etapa de análise de crédito, cujo status deve ser *rejected*, *Grayzone* ou *Approved* (o resultado da política) ([01:04:33](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.3z0lafequ4ga)).
  - **Status da Aplicação (LAP) e Ações de Descarte**: Em um cenário de rejeição de crédito, o orquestrador poderia escutar a rejeição e mudar o status da LAP para descartado, gerando um evento de LAP descartado ([01:05:28](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.afqe0xkzyfaq)). O status da LAP em si não possui *grayzone*, sendo esta uma característica da *step*, e hoje o caminho de *grayzone* é o mesmo do descarte da LAP ([01:06:25](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.hkws6xhzbecg)).
  - **Definição de Novos Steps e Integração com Pricing**: O próximo passo é o evento de aprovado, onde o orquestrador criaria uma nova *step* ([01:07:00](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.oqm6ko77sa64)). Foi discutida a necessidade de atualizar a LAP com as condições de *pricing*, e essa informação não pode ser muito abstraída. A agregação de dados para análise de crédito envolve verificações, incluindo consultas ao *pricing* para determinação de valores ([01:07:50](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.3j3mblwwb7yn)).
  - **Separação de Análise de Crédito e Oferta**: Foi sugerido que a análise de crédito é uma coisa e a oferta é outra, e que o orquestrador deveria ser responsável por chamar o *pricing* para gerar a oferta. A consulta ao *pricing* para verificar se há uma oferta disponível é um pré-requisito para a análise de crédito, pois o resultado desta depende dos valores precificados ([01:13:20](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.5p7jlmfjkx7l)) ([01:15:15](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.qoaee6tbxwsx)).
  - **Sugestão de Segmentação da Precificação em um Step Separado**: Foi sugerido segmentar a precificação em uma *step* separada (ex: *step* de precificação) antes de rodar a *step* de análise de crédito ([01:15:15](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.qoaee6tbxwsx)). No entanto, foi levantada a possibilidade de que a evolução da plataforma *Motores* já faça essa comunicação com *Pricing* e agregue os dados necessários ([01:16:57](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.3407z8vvy07l)).
  - **Necessidade de Envolver Times de Especialistas em Crédito e Pricing**: Foi sugerido que é fundamental envolver o pessoal de *financial risk* e o time de política/estratégia de crédito para definir a melhor abordagem e entender as regras de negócio ([01:16:11](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.b9ldns9zgc54)) ([01:20:23](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.youfa2uqit17)). É necessário confirmar se o *Motores* tem *drivers* suficientes para aprovar o crédito sem dados adicionais e se a regra de negócio exige que o cálculo seja feito antes da análise de crédito ([01:18:32](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.jiwrta1gvlkw)) ([01:20:23](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.youfa2uqit17)).
  - **Próximos Passos e Definição de Workflow Completo**: Renan Santos se comprometeu a organizar agendas futuras, incluindo reuniões separadas com a equipe de *pricing* e crédito ([01:21:16](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.xedrf7xhskqe)). Foi sugerido exercitar o *workflow* de tarefa completo, sem se ater aos detalhes iniciais, para listar tarefas de usuário, automatizadas e identificar se há tarefas muito grandes, possivelmente usando um desenho BPMN ([01:23:03](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.z1t7b72r9j3o)) ([01:25:08](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.jb7ilq1tosax)).
  - **Avanço em Fundacionais e Refinamento Técnico**: Aurelio Saraiva sugeriu que, paralelamente às discussões de arquitetura, o time avance nos refinamentos técnicos fundacionais, como subir o serviço de orquestração (*Temporal*). Esses fundacionais são considerados independentes do detalhe das tarefas e cruciais para evitar impedimentos no refinamento posterior das tarefas ([01:27:16](https://docs.google.com/document/d/12nlikVsS2I3fCRcliaiMoAAhSpKdjx80Bltq5NhVRTM/edit?ouid=108913238464406425154#heading=h.4he24kny2mtw)).

### Próximas etapas sugeridas

  - The group will desenhar a esteira perfeita baseada em tarefas, fazendo um diagrama de sequência baseado em tarefas para entender o fluxo de execuções.
  - The group will alinhar as regras do jogo e definir o contrato entre o orquestrador e a L application, incluindo regras sobre a transição de estado dos steps.
  - The group will criar uma V2 do HP step para incluir o \`product\` e \`product name\`, e padronizar os nomes dos steps, considerando a criação de um \`enum\`.
  - Eduardo Maçan vai dar uma olhada nos links que serão enviados sobre o esquema da L application.
  - Renan Santos tentará incluir Marcelon e Vila em uma próxima agenda para continuar a discussão sobre a precificação.
  - O grupo precisa ter uma conversa com o time de modelagem de crédito para entender até onde é possível ir no patamar atual e se será necessário o uso de dados de entrada para fazer a análise de crédito.
  - Renan Santos marcará uma reunião com a equipe de crédito e pricing para conversar com base no desenho atual e alinhar as responsabilidades de cada serviço.
  - O grupo fará um exercício utilizando BPM para desenhar o fluxo de trabalho completo da esteira, listando tarefas de usuário e automatizadas para ter o esboço dos steps.
  - O grupo deve puxar refinamentos técnicos de serviços fundacionais na próxima segunda-feira, como subir o serviço de orquestração e o Temporal.
  - Renan Santos organizará as agendas para a próxima semana, priorizando reuniões de arquitetura e discussões pela manhã para aproveitar o horário de Aurelio Saraiva.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BQB4RDS339jInrEv6WbNDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 19 de fev. de 2026

## Novo Auto Equity - Tech Discovery - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Eh, eu acho que eu acho que assim a a alteração, por exemplo, a nova est de autoecuting, tá? Ela ela vai trazer uma mudança na forma de desenvolver os produtos internos da Creditas, tá? Que que eu quero dizer com isso, tá? Eh, basicamente, eh, a gente tá tentando trazer um conceito que é orientado a tarefas, tá? E aí eu tenho sempre três tipos de tarefas. Eu tenho uma tarefa automatizada, tá? Pode ser uma tarefa tipo executar uma política em background para alguma alguma ação, né? Eh, eu tenho uma tarefa que depende do usuário interagir, então eu tenho um fluxo inteiro, sabe? Depende do usuário, seja assinatura do contrato, coleta, Pix, coisa do gênero. E eu tenho uma tarefa de backoffice, tá? que aqui eu posso ter duas tarefas de precofice, eu posso ter um agente de ar na ponta interagindo com o cliente, resolvendo o problema dele, ou eu posso ter um agente humano, né, uma pessoa humana resolvendo o problema dele, tá? No nosso caso aqui, a gente vai se concentrar somente no agente humano, tá?  
   
 

### 00:01:12

   
**Aurelio Saraiva:** Então assim, a gente não vai se focar no agente eh de só pra gente delimitar os corpos, porque vai surgir esses dois temas em várias ocasiões, tá? Eh, então se a gente conseguisse, tá, de alguma forma eh fazer um um diagrama, um diagrama de sequência baseado em tarefas, tá? Ou seja, vamos desenhar qual que é nossa esteira perfeita baseada em tarefa, vamos olhar para ela em em termos de execuções, sabe? E aí, eh, dado que são tarefas, as tarefas elas deveriam ser, eh, quase que autossuficiente. Não vou dizer que são 100% al são autossuficientes, porque a gente sempre sabe que tem alguns detalhezinhos ali, tá? Eh, e aí, né, uma vez que a gente desenha a o fluxo de execuções de tarefas, né, aí em si, a gente consegue depois paralisar, porque aí a gente começa a entrar no detalhe, beleza? dada essa caixinha aqui, né? Essa caixinha tarefa automatizada, vamos supor execução como é que eu construo o fluxo? Qual que é o diagrama de sequência para executar o o APQ, né? Ou qual que é o diagrama de sequência para eu fazer o processo de coletar documento do cliente, né?  
   
 

### 00:02:31

   
**Aurelio Saraiva:** E e de backofice, ou seja, eu vou trabalhando esse eh esse fluxo, né? E baseado em tarefas. Então assim, eh, daria tranquilamente para cada um, eh, paralisar, né, e focar numa tarefa no fluxo nem se a gente tem um contrato de entrada e um contrato de saída, sabe? Eh, e acaba simplificando porque a gente acaba tendo que eh menos menos dependência entre uma um time e outro, né? Então, daria para avançar várias coisas em paralelo, se quiser, eh enquanto o outro time tá olhando para para outro tipo de estrutura, tá? Se é uma uma sugestão, tá? Eu acho que vai um pouco na linha que o me comentou aí, né? Eh, também, por exemplo, ó, diagrama de sequência, análise de crédito, né, cara? A análise de crédito é uma tarefa, sabe? É uma tarefa não é manual, né? Ela é automatizada, ela tem um fluxo interno ali dentro, ali de batinha política e tem alguma algumas validações ali. Então, é a gente pode explorar tarefa por tarefa nesse sentido, né? Entenderam?  
   
 

### 00:03:34

   
**Aurelio Saraiva:** Faz  
**Vinicius Rodrigues:** Eu eu eu ent eu acho acho que eu entendi ali o seu conceito de tarefa,  
**Aurelio Saraiva:** sentido.  
**Vinicius Rodrigues:** mas acho que eu ainda tô na dúvida de como o sistemas vão  
**Gustavo Bertolino:** se integrar,  
**Vinicius Rodrigues:** eh se integrar para realizar essas tarefas,  
**Gustavo Bertolino:** né?  
**Vinicius Rodrigues:** sabe? Aonde termina o contexto do orquestrador, por exemplo, e da onde inicia, por exemplo, a ação feita pelo serviço que a gente vai criar, sabe? Exclusivo da BU.  
**Aurelio Saraiva:** Tal. O ponto é que eh você pode ignorar o orquestrador nesse sentido, tá? Nesse sentido de de de tarefa,  
**Vinicius Rodrigues:** M.  
**Aurelio Saraiva:** você pode simplesmente ignorar. Por quê? Tá? Eh, a LAP eh a LAP vai receber um step chamado, por exemplo, eh, análise de crédito de crédito pending, tá? Ou seja, eu vou registrar uma step lá, análise de crédito que o estato penditir um evento, né? Ela vai emitir um evento, algum sistema aleatório, tá? Nesse caso nosso não tão aleatório, né? Auto API ali, né?  
   
 

### 00:04:42

   
**Aurelio Saraiva:** Que é o sistema que vai ter as nossas regras. Ele vai reagir a esse evento da LAP, sabe? Ele vai reagir ao evento da Lap. Olha,  
**Vinicius Rodrigues:** S  
**Aurelio Saraiva:** chegou uma tarefa eh análise de crédito, pende, ele vai executar em background ali, fazer todos os retra, tudo que ele precisa fazer. Uma vez que essa tarefa concluiu, né, ela vai avisar lá para ela só tarefa de análise de crédito, finish. Finish com sucesso, falha, sei lá, a gente tem que ver os contratos aí, tá? E e acabou, sabe? Ou seja, a tarefa ela ela não conhece o orquestrador, não precisa do orquestrador. Eu poderia simplesmente executar ela via point se eu quisesse.  
**Vinicius Rodrigues:** Sim,  
**Aurelio Saraiva:** Eu poderia chamar point executar  
**Vinicius Rodrigues:** seria é então é uma, então seria uma uma arquitetura bem orientada a evento mesmo, né?  
**Aurelio Saraiva:** ela.  
**Vinicius Rodrigues:** Tipo, emite um evento e alguém reage a essa a isso aí. Uma uma pergunta, vocês vão dar uma camada mais acima escutando os eventos da plataforma, correto? por exemplo, da low application, das steps.  
   
 

### 00:05:41

   
**Vinicius Rodrigues:** E aí você, por exemplo, na hora que chegou um evento da step, você entende que precisa executar a análise de crédito,  
**Aurelio Saraiva:** Isso.  
**Vinicius Rodrigues:** que é o exemplo que você citou, você vai emitir um outro evento para tipo uma tipo quase que um evento de comando para alguém reagir e executar essa análise de crédito. Seria isso. Então você vai estar fazendo uma tradução de evento.  
**Aurelio Saraiva:** É,  
**Vinicius Rodrigues:** você recebeu um evento da step e você vai emitir um outro evento como se fosse um comando para alguém  
**Aurelio Saraiva:** não,  
**Vinicius Rodrigues:** reagir.  
**Aurelio Saraiva:** o evento da step já é o  
**Vinicius Rodrigues:** Então essa,  
**Aurelio Saraiva:** comando.  
**Vinicius Rodrigues:** então qual qual que acho que chegou no ponto que eu tô com mais dúvida. Então qual que é o papel do orquestrador nesse momento? Tipo, ele tá consumindo o evento da step,  
**Aurelio Saraiva:** A step,  
**Vinicius Rodrigues:** correto?  
**Aurelio Saraiva:** a step foi criada pelo orquestrador, tá? Eh, deixa eu abrir aqui o Miro. Tem aí, acho que tem aí. Ô, quem que tá compartilhando,  
**Vinicius Rodrigues:** Hum.  
**Aurelio Saraiva:** Renan, né?  
**Vinicius Rodrigues:** Acho que eu acho que eu entendi o ponto.  
   
 

### 00:06:36

   
**Aurelio Saraiva:** Isso. Abre esse aqui. Esse daí do orquestrador Renan. Ó, supondo que eu tenho aqui nesse fluxo aqui, tá? Eu tenho eh cada caixinha nessa aqui só uma tarefa, tá?  
**Vinicius Rodrigues:** Certo.  
**Aurelio Saraiva:** Quem tá controlando esse fluxo inteiro é o orquestrador, tá? Então, por exemplo, a a vai começar ali no começo do funil, né? Ele vai começar o orquestrador e o orquestrador vai dizer o seguinte: "Olha, tem quatro tarefas aqui abertas pro usuário concluir. O usuário tem que concluir, isso é paralelo, tá? Então eu vou ter dentro da da lap quatro step, né? Cada uma com uma uma atividade pend, certo? E aí acontece, né? Conforme o usuário vai finalizando, né, seja o usuário ou seja uma tarefa automatizada, né, eu vou informar a LAP eh de que de que a tarefa foi concluída.  
**Vinicius Rodrigues:** Yeah.  
**Aurelio Saraiva:** Então eu vou avisando lá. Olha só, Lap, já finalizei a coleta do documento, né? Posso avançar?  
   
 

### 00:07:42

   
**Aurelio Saraiva:** O orquestrador vai perguntar: "Não, não posso avançar porque eu dependo de três tarefas ainda." Aí, beleza. O usuário vai lá e conclui agora. Reconhecimento facial finalizado. Posso avançar? Não, não posso avançar porque ainda depende de mais duas. Quando eu receber a última tarefa, né, o orquest quem vai decidir agora pra próxima etapa é o orquestrador, sabe? Olha só, uma vez que as quatro tarefas foram concluídas, então agora eu posso executar uma política de crédito. Uma vez que a política de crédito foi finalizada, eu posso ter bifocações com decisões aqui, tá? Então assim, o orquestrador ele tá orquestrando esse fluxo de tarefas, tá? Esse é o papel dele, só que a basicamente ele tá interagindo somente com a  
**Vinicius Rodrigues:** Hum,  
**Aurelio Saraiva:** LAP.  
**Vinicius Rodrigues:** entendi. E aí na hora que, por exemplo, nesse nesse nesse nesse diagrama, na hora que o orquestrador entende que pode avançar para uma nova uma nova etapa, eh, vamos supor que é o o serviço lá back endo, você precisa dar o comando para esse serviço backend de alguma forma para ele executar análise de crédito.  
   
 

### 00:08:48

   
**Vinicius Rodrigues:** A interação eh do orquestrador com esse serviço back vai ser via evento.  
**Aurelio Saraiva:** Isso ele não f não não o o código que assim o work que  
**Vinicius Rodrigues:** Yes.  
**Aurelio Saraiva:** vai reagir, né? A esse STP não conhece o orquestrador, né? Ele ele escutou o evento, né? Ele escutou o evento, olha, executa e acabou aí, né? E aí quem vai quem vai fazer os comandos de certa forma,  
**Vinicius Rodrigues:** Beleza,  
**Aurelio Saraiva:** chamar price, chamar decision ou coisas assim, né? É o é a  
**Vinicius Rodrigues:** beleza.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Vinicius Rodrigues:** E aí esse é que aí que entrou minha dúvida.  
**Aurelio Saraiva:** tarefa.  
**Vinicius Rodrigues:** O esse evento que esse serviço back vai reagir também é um evento de steps?  
**Aurelio Saraiva:** Sim. É um evento.  
**Vinicius Rodrigues:** Ah, beleza.  
**Marcelo Rodrigues (Marcelinho):** Ele completa,  
**Vinicius Rodrigues:** Tá bom.  
**Aurelio Saraiva:** Sé todo,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Vinicius Rodrigues:** Então é, desculpa.  
**Aurelio Saraiva:** não, todo step,  
**Vinicius Rodrigues:** Ah, bom.  
**Aurelio Saraiva:** né?  
**Vinicius Rodrigues:** é assumir que só o orquestrador consumiria evento de step, mas não.  
   
 

### 00:09:39

   
**Vinicius Rodrigues:** O serviço back endagando alguma ação, também pode escutar esse evento de step,  
**Aurelio Saraiva:** Isso, tanto orquestrador quanto os sistemas adjacentes,  
**Vinicius Rodrigues:** correto?  
**Aurelio Saraiva:** eles são eles eles escutam um evento de step, né?  
**Vinicius Rodrigues:** Legal,  
**Aurelio Saraiva:** Agora vai depender do que que cada um tá esperando de resultado,  
**Vinicius Rodrigues:** legal.  
**Aurelio Saraiva:** né? Por exemplo, o orquestrador ele vai reagir a tarefa de step concluídas para ele saber qual que é a próxima etapa. Agora,  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** do lado da BU, né, ou do lado do de quem tá executando, né, ele vai reagir a a a tarefas que são pend, né, ou a a não sei, né, eh, que ele precisa executar alguma coisa.  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** Então, assim, no final todo mundo escuta o evento do o evento do step.  
**Vinicius Rodrigues:** Então é, tá, a gente vai meio que padronizar que steps vai ser o nosso canal de comunicação, né? tanto para eh emitir comandos ou e também para marcar eventos como concluído, né? Tudo via steps.  
**Aurelio Saraiva:** Isso tudo via step, tá? Mas não seramente a gente precisa marcar step como como evento também, tá?  
   
 

### 00:10:45

   
**Aurelio Saraiva:** Nesse caso, a gente pode fazer eh de forma síncrona para garantir que garantir a escrita da da informação, né?  
**Vinicius Rodrigues:** novo.  
**Aurelio Saraiva:** Eh, direto na LAP,  
**Vinicius Rodrigues:** Perfeito,  
**Aurelio Saraiva:** né? Porque a LAP eu vou lá e escrevo a step. Olha só, a step foi concluída,  
**Vinicius Rodrigues:** perfeito. É que interessante que mais tarde esse esse essa chamada síncrona de escrever vira um evento que que vai  
**Aurelio Saraiva:** tá?  
**Vinicius Rodrigues:** ser consumido pelo orquestrador,  
**Aurelio Saraiva:** Sim.  
**Vinicius Rodrigues:** né?  
**Aurelio Saraiva:** Isso. Quando eu escrever lá na lap, ó, foi finalizado, ele ele vai emitir outro evento eh novamente e aí ele vai ser consumido por orquestrador.  
**Vinicius Rodrigues:** Perfeito.  
**Aurelio Saraiva:** Orquestrador, olha só, finalizei uma tarefa aqui. Qual que é a próxima etapa que eu posso avançar? o orquestrador que vai tomar essa decisão.  
**Renan Santos:** Bom, tenho duas dúvidas. Uma foi mais ou menos respondida aqui, mas vou perguntar mesmo assim. Vou começar por essa. Eh, o beleza, a gente emitiu o evento para tarefa iniciar.  
   
 

### 00:11:38

   
**Renan Santos:** Eh, vou pegar o exemplo aqui de reconhecimento facial, não pegar esse aqui, política crédito mínim aqui, tá? A gente emitiu o evento paraa política de crédito ali rodar.  
**Renato Filippelli:** Renan, desculpa, acho que vale a pena a gente entrar no diagrama de sequência, justamente que você tá falando, né? Aí a gente já,  
**Renan Santos:** Ah, boa. A dúvida pode ser também, tá?  
**Renato Filippelli:** perdão,  
**Renan Santos:** Também também funciona.  
**Renato Filippelli:** que ali acho que fica mais na prática.  
**Renan Santos:** Também funciona, tá? Eh, mas vamos lá. Eh, vou pular, vou pular, então. Vou para a primeira dúvida, que a primeira dúvida casa mais aqui com o diagrama, tá? A gente falou de emissão de eventos da Lap,  
**Renato Filippelli:** M.  
**Renan Santos:** emissão de eventos de orquestrador. Quem de fato vai emitir esses eventos é orquestrador. Lap não vai emitir evento aqui, né, de step alterado, por exemplo,  
**Aurelio Saraiva:** É a,  
**Renan Santos:** ou ambos.  
**Aurelio Saraiva:** é sempre, é sempre a láp que, que  
**Marcelo Rodrigues (Marcelinho):** A LAP, o orquestrador que manda alterar a LAP,  
   
 

### 00:12:20

   
**Aurelio Saraiva:** emito.  
**Marcelo Rodrigues (Marcelinho):** o step da Lap. Mas quem emite hoje o evento é a Lap tecnicamente.  
**Renan Santos:** Tá, ele altera lá, lá permite  
**Aurelio Saraiva:** Isso. Teécnica assim,  
**Renan Santos:** evento.  
**Aurelio Saraiva:** tecnicamente ninguém ninguém conhece o orquestrador, cara. Nem mesmo por evento.  
**Renan Santos:** Boa. Aí que entra a segunda dúvida. Ah,  
**Aurelio Saraiva:** Ja.  
**Renan Santos:** OK. O orquestrador mudou o evento da Lap ali, mudou o status da Lap. lá admitiu o evento e algum back end ouviu esse evento para tomar alguma decisão de algo que tem que ser feito. Esse back end vai ter que emitir um evento no final do que ele terminar eh para para que a LAP seja atualizada de novo ou ele vai modificar a LAP diretamente? Essa é minha segunda  
**Aurelio Saraiva:** Eh, não, a gente o o a própria tarefa que que vai ser executada,  
**Renan Santos:** dúvida.  
**Aurelio Saraiva:** ela tem que ser concluída, certo?  
**Renan Santos:** É isso que eu não fic não entendi porque eu eu no modelo de tarefa do temporal eu entendi. OK. Porque ela é tipo quase que síncrona, né?  
   
 

### 00:13:14

   
**Renan Santos:** Tipo eu mando executar e fico esperando até executar, faço retri, ele executa. Mas a gente comentou sobre fazer isso com eventos. Como que eu faço para que o orquestrador, meu temporal saiba que aquilo lá terminou, se aquilo foi iniciado assíncrono com o evento?  
**Aurelio Saraiva:** Isso a gente manda sinais, tá? É um processo de que ele conhece como sinais.  
**Marcelo Rodrigues (Marcelinho):** F.  
**Aurelio Saraiva:** Então assim, quando eh quando entra uma atividade no temporal IO, né, que ela tá lá aguardando ser concluída, né, ela entra no estado de eh ait, tá? Ela tá ali esperando. Ela tá tá na espera. Nesse momento é que a gente vai mandar um evento, vai avisar lá paraó ter uma tarefa aqui eh para ser completa, tá? Ou seja, e vai ficar parado lá no orquestrador, tá? Essa essa atividade como como pend, tá? Eh, uma vez que essa tarefa foi concluída na na longation, né? A longation vai emitir um sinal pro temporal IO, olha só, essa tarefa foi concluída, sabe? Então, a a L application vai liberar essa tarefa que marcar como concluída ou não.  
   
 

### 00:14:19

   
**Marcelo Rodrigues (Marcelinho):** é que eu acabei não mostrando lá para não estender muito esses detalhes técnicos, mas tem várias coisas, tem sign, tem query, entendeu? Tem várias outras funcionalidades. Esse ponto no workflow ficaria assim, ó. Espere que aconteça esse estado.  
**Lucas De Medeiros Santos:** Eu  
**Marcelo Rodrigues (Marcelinho):** Então ele vai dormir enquanto não alterar esse estado, aí não receber esse sinal que mude esse estado na na classe e ele não vai  
**Aurelio Saraiva:** Ah.  
**Marcelo Rodrigues (Marcelinho):** avançar.  
**Lucas De Medeiros Santos:** eu acabei ficando com a mesma dúvida do Renal. Acho que não ficou muito claro para mim porque beleza, o workflow ele vai ficar esperando o sinal de que acabou e a LAP deveria dar esse sinal que é quando o  
**Marcelo Rodrigues (Marcelinho):** Abu  
**Lucas De Medeiros Santos:** step da Lap é completo. Mas quem completa esse step da Lap é  
**Aurelio Saraiva:** A própria,  
**Lucas De Medeiros Santos:** justamente,  
**Aurelio Saraiva:** a própria tarefa, a própria tarefa, ela completa que tem na  
**Lucas De Medeiros Santos:** mas a tarefa ela não tá no  
**Aurelio Saraiva:** lap.  
**Lucas De Medeiros Santos:** orquestrador.  
**Gustavo Bertolino:** Não, ela tá no worker da BU que vai rodar essa tarefa.  
   
 

### 00:15:09

   
**Marcelo Rodrigues (Marcelinho):** não.  
**Gustavo Bertolino:** Então assim,  
**Lucas De Medeiros Santos:** Tá, tá, tá.  
**Gustavo Bertolino:** programa no temporó  
**Aurelio Saraiva:** É, o orquestrador tem uma representação que assim,  
**Lucas De Medeiros Santos:** Entendi.  
**Aurelio Saraiva:** cara, é uma texto, pode ser uma um texto ali chamado assim coletar documento, né?  
**Lucas De Medeiros Santos:** Agora saquei.  
**Aurelio Saraiva:** Sabe?  
**Lucas De Medeiros Santos:** Так.  
**Aurelio Saraiva:** Ela não ela não ela não conhece o detalhe da da execução da tarefa, sabe? Ela não sabe se você tem que chamar, se tem que consultar banco de dados, se tem que consultar fornecedor, né? Ela não sabe nada disso aí, né?  
**Gustavo Bertolino:** o orquestrador. Certo.  
**Aurelio Saraiva:** O orquestrador, isso, quem sabe a tarefa. A tarefa é que sabe e ela sabe como como coletar sua própria data para poder  
**Gustavo Bertolino:** Isso.  
**Renan Santos:** M.  
**Aurelio Saraiva:** chamar. Ela sabe o processo inteiro, né?  
**Gustavo Bertolino:** E aí, Luquinhas, pela minha na minha visão é programaticamente é uma programação sequencial ali, tipo, mais por trás dos panos, tem um worker da BU, da aplicação ali, que vai rodar essa tarefa e vai conversar com todo qualquer tipo de sistema, decision, pricing, ele vai retornar o resultado dessa tarefa e o orquestrador vai dar continuidade ali no workflow  
   
 

### 00:16:05

   
**Aurelio Saraiva:** M.  
**Lucas De Medeiros Santos:** Uhum.  
**Gustavo Bertolino:** dele.  
**Lucas De Medeiros Santos:** Acho que na real o que ficou confuso para chegar nessa dúvida foi aonde o quê? Aonde cada coisa fica, sabe? Aonde uma tarefa fica,  
**Aurelio Saraiva:** Угуm.  
**Gustavo Bertolino:** É,  
**Lucas De Medeiros Santos:** aonde o orquestrador fica,  
**Renan Santos:** Vamos fazer então  
**Lucas De Medeiros Santos:** quem é workflow? Eh,  
**Gustavo Bertolino:** é porque assim é legal conectar também nessa visão aí de sequência o a visão de Lap, beleza? A gente tá entende que para cada evento emitido a LAP reage eh para cada isso é para cada evento que a que a que a orquestrador comanda, tem uma tarefa para ser executada e depois ela é completada, o orquestrador reage de novo pra próxima tarefa. Porém não tem a visão de temporal ali colada,  
**Lucas De Medeiros Santos:** M.  
**Gustavo Bertolino:** né?  
**Aurelio Saraiva:** Isso. E aí, eh, até pra gente tentar trazer outro exemplo pro pro orquestrador, tá? O quanto que ele é irrelevante pro processo de tarefa, tá? Ele é irrelevante mesmo, tá gente?  
   
 

### 00:17:03

   
**Aurelio Saraiva:** Porque eu poderia, eu poderia ter uma aplicação do lado da LAAP com arquivo Iemo configurado, ser um arquivo IEMO, tava com fluxo passo a passo de qualquer etapa. Daria igual, sabe? Porque eu só preciso saber qual que é a próxima etapa e quem sabe a próxima tarefa é é longation. Então, se eu tenho uma aplicação que tá com o fluxo salvo no IMO e ele persiste a próxima etapa na Lap igual também. Eu poderia inclusive fazer isso manualmente, né? Pode poderia ser humano fazer o processo ali, daria igual também. Então, só para saber que assim que o orquestrador tá, ele é irrelevante, né, nesse nesse na questão de orquestação de tarefa, tá?  
**Lucas De Medeiros Santos:** Você quer falar, Vin? Não,  
**Vinicius Rodrigues:** Á.  
**Lucas De Medeiros Santos:** acho que agora que Aurélio falou dessa parte de abstração do podia ser até um m, eu acho que ficou mais claro na minha cabeça, mas eu gosto da ideia da gente colocar aí no miro mesmo o que é cada sistema. Eu acho que quando a gente fala tipo o orquestrador vai fazer tal coisa, mesmo a gente tendo a outro papo de temporal ou mais cedo, a gente pode tender, achar que, tipo, orquestrador é um serviço só, a tarefa tá em um serviço separado e tal.  
   
 

### 00:18:18

   
**Lucas De Medeiros Santos:** Acho que é bom botar no miro desenhadinho para ter essa visão aí, para não confundir legal.  
**Vinicius Rodrigues:** Um ponto que eu queria trazer que acho que é é uma premissa que eu tinha que do que seria o orquestrador, ao meu ver, o que a gente o orquestrador ele é um serviço que agrega eventos,  
**Aurelio Saraiva:** M.  
**Vinicius Rodrigues:** entende quando um conjunto de eventos foi concluído e toma alguma ação sobre isso. Pode ser um evento, pode ser um conjunto de eventos. Então, na maior parte das vezes, ele vai estar reagindo a eventos de ações concluídas para para então tomar uma próxima ação, né, avançar na esteira. Eh, então esse a steps, o recurso de steps, a gente pode encarar ele como uma máquina de estado, né? Porque ali você entende no em que momento o lead se encontra, mas ele é uma máquina de estado meio que compartilhada entre os sistemas, né? Porque todo mundo tem o poder de definir o status de um lead, né? E a e o e o orquestrador ele só reage. Então, por exemplo, eh, a gente deu o exemplo do de crédito aprovado. O meu worker, quando ele executa análises de crédito, em seguida ele marca essa etapa como concluída e o orquestrador só reage a essa conclusão.  
   
 

### 00:19:33

   
**Vinicius Rodrigues:** Então, eu só eh pensando aqui na definição, né, e pensando também em máquina de estado, eh, gostó tô tô com uma dúvida de onde tá a garantia de dessa transição de estado? vai estar só no orquestrador ou steps vai ganhar um recurso a mais e entender, olha, você não pode sair do do est de um step X para step Y porque a a máquina não permite isso, porque hoje eu sei que lá você pode transitar entre diferentes steps, ele não tem ele não tem nenhuma regra. Eh, a gente vai incluir isso agora nessa nova nessa nova versão, como vai funcionar? justamente para garantir essa confiabilidade, né, dessa máquina de estado.  
**Aurelio Saraiva:** Eh, Eh, podemos incluir, a R não definiu, tá? Eu acho que isso faz parte da hora que a gente definiu o contrato ali da do orquestrador com a com a L application, tá? Eh, a gente pode estabelecer ali, por exemplo, que eu não posso marcar uma tarefa como concluída, eh, por fora do orquestrador, sem passar, sem ter uma tarefa de pé em diante, por exemplo, né? Ou ou a gente pode definir eh que um sistema externo não pode criar uma uma step chamada pend, que somente que pode criar uma tarefa chamada pendja o orquestrador.  
   
 

### 00:20:54

   
**Aurelio Saraiva:** Ou seja, tem que definir, tá? Mas eh não tem outra regra hoje, tá? Hoje qualquer um pode sair escrevendo, tá? Mas eu acho que é bom é bom a gente alinhar eh a regra do do jogo aqui, né?  
**Vinicius Rodrigues:** Beleza.  
**Aurelio Saraiva:** Assim, por mais que a gente tá dentro do nosso controle aqui, né? alguém desavisado pode ir lá e escrever alguma coisa e e ter uma uma reação uma  
**Ronaldo Dias:** É,  
**Aurelio Saraiva:** reação, um side effect que a gente não prevu,  
**Ronaldo Dias:** talvez a gente vai ter que pensar numa V2,  
**Aurelio Saraiva:** né?  
**Ronaldo Dias:** porque já tem aplicações que estão hoje construídas prevendo escrever esses steps, né?  
**Aurelio Saraiva:** Isso. Mas a gente queria ver dois só da parte de step,  
**Marcelo Rodrigues (Marcelinho):** Não.  
**Ronaldo Dias:** É isso,  
**Aurelio Saraiva:** né? Que só muda o contrato, né?  
**Ronaldo Dias:** mas é um controle importante porque alguma hora vai escapar alguém dando uma chamada desavisada aí quebrando nosso fluxo.  
**Lucas De Medeiros Santos:** Eu tinha uma dúvida aqui que era justamente o que o Ronaldo falou aí, se existia alguma ideia de version recurso de steps, né?  
   
 

### 00:21:49

   
**Lucas De Medeiros Santos:** Porque hoje ele trabalha mais como histórico do que como máquina de estado. Você sai jogando histórico lá, tipo, aconteceu tal coisa, pendi completa, você pode fazer o que você quiser lá, né? Para se começar a botar a regra, pode ser que quebre alguma coisa indesejada, né? Você existe aí uma ideia de version ou não?  
**Aurelio Saraiva:** É, então é algo que assim, a gente pode criar uma uma V2 da só do do HP step, sabe?  
**Marcelo Rodrigues (Marcelinho):** É, uma coisa que vai ser muito importante é a gente padronizar esses nomes, inclusive, né? Eu acho que o ponto é importante a gente ser mais opinativo com essa questão de nomenclatura de step, né? Por exemplo, o jeito que a gente já montou lá BSP Contracts, ele já tem um contrato mais ativo lá com o BSP Contracts de qual o nome exato do step e ele vai funcionar para diferentes produtos daquela forma. Aí, por exemplo, esse nome de step, a gente deveria fazer acho que alguma validação para falar, não, isso aqui é reservado para pro serviço tal, por exemplo, sabe? E a gente começar a ser mais opinativo nesses nomes mesmo para não deixar tão orgânico.  
   
 

### 00:22:55

   
**Marcelo Rodrigues (Marcelinho):** Ó, esse nome aqui, enfim, aí alguns são a pela são abertos para BU, né? Acho que a gente não precisa ter cadastro, mas enfim.  
**Renan Santos:** A gente tem uma listinha com as steps assim também,  
**Marcelo Rodrigues (Marcelinho):** Aí hoje em auto equity da esteira  
**Renan Santos:** Marcelinho, de todas as steps isso.  
**Marcelo Rodrigues (Marcelinho):** atual de auto você  
**Renan Santos:** Porque esse aqui que eu peguei é da Tabeline,  
**Marcelo Rodrigues (Marcelinho):** fala  
**Renan Santos:** é uma extração, né? Mas o original de step mesmo, a gente tem todos  
**Marcelo Rodrigues (Marcelinho):** todos.  
**Renan Santos:** status.  
**Marcelo Rodrigues (Marcelinho):** Todos não, mas tem essa página Steps de L application, ó, que é essa página no confluence aqui,  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** ó.  
**Aurelio Saraiva:** Mas eh eu acho que nada impede da gente criar um enum para esses step, tá? Dentro da L application, tá? Mesmo que todo mundo tenha aqui criar ali, ah, surgiu uma step nova, p\*\*\*, tem que lá criar o menu, gente. Tá tudo bem, beleza. Cri um menu,  
**Marcelo Rodrigues (Marcelinho):** Concordo.  
   
 

### 00:23:37

   
**Aurelio Saraiva:** não vai, não é um bicho sete cabeça, né? Eh, e aí a gente passa talvez ter mais visibilidade das steps que realmente existem, sabe? E não um step aleatório que alguém criou, né? E a gente só vai descobrir em algum momento da vida ou nunca descobrir.  
**Renan Santos:** Boa. Depois eu trago a referência, né? Pode vir  
**Renato Filippelli:** Bom,  
**Renan Santos:** falar.  
**Renato Filippelli:** então exercitando aí o que a gente tinha desenhado, eu gosto bastante desse diagrama, tá, Ren? Você perguntou, eu acabei não opinando aqui. Eh, aqui, por exemplo, a gente tem a análise de crédito. Então, na prática, a gente vai chamar decisioning, que é uma plataforma asc. Então, em algum momento, a gente vai receber outro evento da resposta de crédito e a partir desse outro evento que a gente vai eh, deixa eu me achar aqui, aí tem um result aqui embaixo, né? consulta política C. Beleza, foi lá para algum lugar aí tem o resulte.  
**Renan Santos:** Vai crivo.  
**Renato Filippelli:** Boa.  
**Renan Santos:** Crivo. Eu tô abstraindo aqui também,  
**Renato Filippelli:** Aham.  
   
 

### 00:24:40

   
**Renan Santos:** tá? Entra o que você comentou  
**Renato Filippelli:** Boa. Nesse momento,  
**Renan Santos:** aí.  
**Renato Filippelli:** essa resposta só a nível de eh de informação é assíncrona. Então, vem num outro evento de decisão da política. E aí, eh, o Auto equity lo vai de fato consumir esse evento, vai entender, eh, processar, né, o que precisa ser feito dessa tarefa e vai avisar a LAP falando: "Esse aqui foi finalizado, foi aprovado, foi rejeitado ou teve erro". É mais ou menos isso que a gente tinha desenhado, né?  
**Renan Santos:** Isso. Esse aqui seria pro fluxo de análise de crédito. O core só existe ali porque o AB a gente vai fazer no início, né, de porfurção vai depender do core. Eu coloquei core como abstração também, tá? Pode pode ser que não seja o core especificamente, sim o no simulation, mas é mais para abstrair que vai ser na esteira antiga, ah, um evento que vai iniciar o fluxo aqui da da esteira nova inicialmente. Então, seguindo aqui, a gente vai ter um evento que vai indicar que o lead vai ser direcionado paraa nova esteira, autoex low, o vir criar essa lap.  
   
 

### 00:25:47

   
**Renan Santos:** Eh, e aqui seguindo a estrutura que a gente tem hoje, tá? Lap criada após PQ. Então, a gente mantém isso por hora. Cria o criar a lap na no L application, né? Na L application eu criei a L application, permitir um evento de lap created. Aí o orquestrador inicia, tá? A partir da lap criada inicia o step dele. Eh, aqui eu fiquei um pouco na dúvida,  
**Marcelo Rodrigues (Marcelinho):** Acho  
**Renan Santos:** tá? Se ele vai ouvir evento, se vai conseguir reagir.  
**Marcelo Rodrigues (Marcelinho):** que  
**Renan Santos:** Então, quiserem já comentar sobre essa parte.  
**Renato Filippelli:** É, eu perdão.  
**Marcelo Rodrigues (Marcelinho):** eu acho que deveria desculpa falar  
**Renato Filippelli:** Eh,  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Renato Filippelli:** hoje a gente tá falando muito de step. Step, ela não tem o evento de step atual, ele o contrato, né, acho que o Aurélio tá falando que a gente precisa definir é importante porque não identifica qual que é a proposta, qual que é a LAP, sei lá, de qual produto que é. Então acho que partiria a princípio para isso.  
**Marcelo Rodrigues (Marcelinho):** Ja.  
   
 

### 00:26:39

   
**Renato Filippelli:** A gente modelar a LAP já pensando em nesse esquema de de disparo de evento e as e as BU vão ler os eventos dos seus produtos,  
**Aurelio Saraiva:** Eu acho que  
**Renato Filippelli:** sabe?  
**Aurelio Saraiva:** já tem esse já existe um project e pro name na no  
**Marcelo Rodrigues (Marcelinho):** Isso é o step created V2. Ele  
**Aurelio Saraiva:** evento.  
**Renato Filippelli:** Não tinha conhecimento.  
**Marcelo Rodrigues (Marcelinho):** tem  
**Renan Santos:** Mas nesse caso aqui é lap created, né? Isso existe um evento hoje de lap criada que traz o produto também não é uma step necessariamente, né?  
**Aurelio Saraiva:** Sim,  
**Marcelo Rodrigues (Marcelinho):** não,  
**Aurelio Saraiva:** tem um evento.  
**Marcelo Rodrigues (Marcelinho):** mas mas aí só tem um ponto, Renan. Eu acho que esse lap crated não deveria ir pro orquestrador, porque pensando aqui, isso é uma característica da ABU de autoecity que a gente quer agora. Se a gente for falar de outro produto, a LAP vai nascer antes, por exemplo, logo no início, será que a gente quer quando nasce a lap? Eu não entendi se tem essa amarração clara,  
**Renan Santos:** Mas,  
**Marcelo Rodrigues (Marcelinho):** entendeu?  
**Renan Santos:** mas pensando no cenário não agora, não inicial, não, porque a gente tá no AB, quando que Och inicia Ja.  
   
 

### 00:27:42

   
**Marcelo Rodrigues (Marcelinho):** É, esse é o meu ponto de dúvida. A gente vai ter algo configurado automático no orquestrador para quando nascer a lapagir e aí pegar a plataforma. Ou a gente já vai ter uma lap existente, tipo, nascer pelo orquestrador, o orquestrador fala: "Não,  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** agora começa o meu fluxo". e acionar o orquestrador. Por ponto de vista de ergonomia, seria mais fácil a lap, né? Mas eu tô em dúvida se tem algum caso que a gente não quer logo no início da LAP criando esse processo,  
**Aurelio Saraiva:** É, eu criaria pro padrão,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** sabe? Se a gente precisar não criar alguma coisa para algum ed case que é que no processo  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** E abrir sessão,  
**Aurelio Saraiva:** de criação da LAP a gente sinalizasse,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** olha que é eh que o orquestrador não deveria iniciar até que tal coisa aconteceu. Não sei. Eh, eu acho que a gente deveria ir pelo padrão que é automatizado primeiro e tratar o case depois.  
   
 

### 00:28:39

   
**Gustavo Bertolino:** É porque tem a agregação de eventos também, né, Marcelinho,  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Gustavo Bertolino:** que a gente poderia colocar para esses corner cases, né? colocar mais uma mais de um condicional para startar um determinado fluxo que é mais eh, vamos dizer assim, mais específico.  
**Renan Santos:** O corner case que a gente tá falando aqui é uma lap criada antes. A gente tem esse cenário em altofim, tem esse cenário, acho que benefícios também lá, né? Não sei, Renato, lá é é antes, mas eh daí nesses cenários eu faria tipo, ó, orquestrador, ignore se o produto pro SHP for benefícios ou fim, porque para esse produto, na verdade, na prática, nessa entrega aqui,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** a gente vai ignorar todos os outros produtos, né? A gente vai olhar só para  
**Marcelo Rodrigues (Marcelinho):** Então, talvez nem autoect,  
**Renan Santos:** autoe  
**Marcelo Rodrigues (Marcelinho):** né? Porque a gente não quer olhar 100% dos leads. Aí a gente vai depender de algum sinal da BU para falar: "Não, esse lead tá ou a gente vai puxar e vai passar 100% da BU,  
**Renan Santos:** acho que entendi agora.  
   
 

### 00:29:33

   
**Marcelo Rodrigues (Marcelinho):** entendeu?"  
**Renan Santos:** Tipo aqui,  
**Aurelio Saraiva:** Não,  
**Renan Santos:** eu tô  
**Aurelio Saraiva:** acho que, mas eu acho que a gente tem que sinalizar o tipo da láp,  
**Marcelo Rodrigues (Marcelinho):** Não.  
**Aurelio Saraiva:** né? A láp tem que est dividida, né? tipo lápido do da anticira e lápis da nova esteira. A gente tem que separar isso aí,  
**Gustavo Bertolino:** M.  
**Aurelio Saraiva:** né, para não misturar.  
**Marcelo Rodrigues (Marcelinho):** Ah, boa. Isso.  
**Aurelio Saraiva:** Até porque isso,  
**Marcelo Rodrigues (Marcelinho):** Esse é outro ponto.  
**Aurelio Saraiva:** até porque se eu criar uma láp hoje eh do tipo autoec,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né, eu posso ter um side effect na estrutura do core, né, no ecossistema antigo, cara,  
**Marcelo Rodrigues (Marcelinho):** Com certeza vai ter.  
**Aurelio Saraiva:** que eu não sei, tem alguma coisa escutando, alguma coisa lá que dá  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** problema.  
**Marcelo Rodrigues (Marcelinho):** Sim, com certeza vai dar problema. Esse é outro ponto que a gente precisa colocar como premissa  
   
 

### 00:30:02

   
**Renan Santos:** Boa. Só para essa questão de premissa, só antes de Ah, é uma comentar aí,  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Aurelio Saraiva:** Sab  
**Renan Santos:** eu queria anotar é descobrir agora que levantou o uma coisa que o Felipe pergun comentou sobre a lápis também que precisaria ajustar. Ah, acho que não, né? Aí se é o que você falou do producte. A gente descobriu que tem o producte. Então esse ajusto não precisaria. É isso, né?  
**Marcelo Rodrigues (Marcelinho):** Deixa eu confirmar aqui. Não tô confundindo.  
**Renan Santos:** Porque eu já queria anotando essas isso que tá surgindo aqui, tá? de talvez alterações na lap que a gente tenha que fazer para ou em qualquer outro serviço aqui.  
**Ronaldo Dias:** Aí nesse caso a gente talvez teria que criar um product novo pro novo autoact. Acho que seria isso, essa ideia pra gente conseguir diferenciar.  
**Gustavo Bertolino:** É, eu acho que seria algo nessa linha, Ronaldo, pra gente não ter side effects para quem consome esse mesmo evento numa outra esteira,  
**Ronaldo Dias:** É, sim.  
**Gustavo Bertolino:** né?  
**Ronaldo Dias:** Acho que a gente só precisa, acho que é um caminho bom,  
**Marcelo Rodrigues (Marcelinho):** M.  
   
 

### 00:30:56

   
**Ronaldo Dias:** a gente só precisa garantir também que não tenham plataformas que que usem a LAAP e que esteja amarrado por algum enum de producte. Sabe? Sei lá, a gente manda para servicing, por exemplo, integra com com BSP, por exemplo, e eles estão esperando um producto equity, sabe? Na LAP.  
**Aurelio Saraiva:** Ah, isso certeza isso vai acontecer, Ronaldo.  
**Ronaldo Dias:** certeza que vai ter esse pack,  
**Marcelo Rodrigues (Marcelinho):** Tem certeza  
**Aurelio Saraiva:** Assim, certeza. A gente vai colocar em produção e vai descobrir, tá? Aí eu vou eu novamente lá o chatão mandar uma mensagem ali assim ó isso é responsabilidade de vocês que usaram o inum na hora de ser realizar um o objeto não é responsabilidade de quem tá desenvolvendo o componente  
**Ronaldo Dias:** Ai  
**Aurelio Saraiva:** da da da lliation  
**Renan Santos:** Boa. Eh, Mar mandou uma dúvida no comentário. Alguém sabe se a gente tem documentado? A gente falou agora dessa documentação, mas não sei se se isso aqui dá para considerar que uma documentação da low application ali,  
**Gustavo Bertolino:** É,  
**Renan Santos:** né? Ou  
**Gustavo Bertolino:** essa aí é da, essa aí é do dos steps na visão atual de low application.  
**Renan Santos:** sim.  
   
 

### 00:31:59

   
**Gustavo Bertolino:** Ô, ô, Renan, mas a gente tem o o step created V2, que a gente tem mais eventos ali, eh, e acho que até um formato um pouquinho diferente também.  
**Marcelo Rodrigues (Marcelinho):** Mas seria os dados da lá pelo steps. Entendi que são os dados, né,  
**Eduardo Maçan:** Pois é, eu queria ter uma dar uma olhadinha assim no eh se a gente tem,  
**Marcelo Rodrigues (Marcelinho):** Marc?  
**Eduardo Maçan:** né, o esquema o que dados a gente costuma colocar na lap, que campo, tudos, o que eles significam ali,  
**Gustavo Bertolino:** Ага.  
**Eduardo Maçan:** um diceniozinho e o que que é, sei lá, obrigatório, o que que é estendido e tá queria ter uma além da dos steps, obviamente que para mim é par é o estado é parte desse modelo de dados, mas Não  
**Ronaldo Dias:** Tem tem o Sweger no Creditas Dev,  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Ronaldo Dias:** né?  
**Mateus Alcova:** Eh  
**Ronaldo Dias:** Não sei se ele ele não vai ter essa essa tradução exata do que é cada campo,  
**Mateus Alcova:** Ja.  
**Ronaldo Dias:** né? Nem o que a gente preenche, porque ela é bem flexível. Você pode preencher a láp magrinha ou pode fazer ela com mais robusta, mas acho que deu um tem um bom norte lá.  
   
 

### 00:32:55

   
**Ronaldo Dias:** Pera aí que eu tô pegando o link aqui.  
**Aurelio Saraiva:** É, mas o único campo obrigatório é pródico name,  
**Marcelo Rodrigues (Marcelinho):** Isso é  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** tá? Não existe nenhum outro campo obrigatório,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** o resto é tudo  
**Marcelo Rodrigues (Marcelinho):** isso é isso aí.  
**Eduardo Maçan:** tá.  
**Aurelio Saraiva:** opcional.  
**Eduardo Maçan:** Não,  
**Marcelo Rodrigues (Marcelinho):** Não.  
**Eduardo Maçan:** porque isso é uma coisa que de repente a gente podia aproveitar para estruturar um pouquinho melhor, né? Porque a gente tem um dicionário ali do que a gente eh bom, não sei o quão flexível a gente é nesse nas chaves que vão aí dentro, sei lá. Mas pelo menos ali algum tipo de esquima acho que a gente deveria ter, né?  
**Marcelo Rodrigues (Marcelinho):** É, a gente tem um esquema e é forte esse esse banco ele é relacional,  
**Eduardo Maçan:** Tá bom.  
**Marcelo Rodrigues (Marcelinho):** né, que a gente usa. Se bem que é relacional, mas tem a parte de Jon, né?  
**Aurelio Saraiva:** É, é Jason, é Jason B, tá? Eh, toda Jason B,  
**Marcelo Rodrigues (Marcelinho):** Vocês vão ver.  
   
 

### 00:33:39

   
**Aurelio Saraiva:** tá? Mas ela não é flexível, não, tá? Ela é amarrada, tá? Tem um tem um objeto ali que não deixa inserir nada que é diferente.  
**Marcelo Rodrigues (Marcelinho):** É.  
**Eduardo Maçan:** Então seria legal dar uma também para eu conhecer um pouco do que e para um eventual desenvolvedor novo que fosse olhar assim que bateu olho nisso. É legal. Eu vou pegar, vou dar uma olhadinha nos links que vocês mandaram aqui.  
**Renan Santos:** Boa, mas acho que esse é um ponto interessante, mas para futuro, tá? Talvez a gente não tenha uma documentação muito clara hoje, mas talvez a gente deveria ter para esses novos desenvolvimentos que a gente tá  
**Eduardo Maçan:** Cara, eh,  
**Renan Santos:** fazendo.  
**Eduardo Maçan:** eu sugeriria pedir para um agente escrever a a partir do do código, é melhor que ele conseguir e estruturaria a partir daí. Yeah.  
**Renan Santos:** É, acho que é assim hoje, inclusive, né, para alguns cenários. Acho que os o swager lá que a gente comentou é um sisteminha automatizado. Não sei se é uma Iá, mas é um sisteminha  
**Eduardo Maçan:** O Sager é legal.  
   
 

### 00:34:31

   
**Renan Santos:** automatizado.  
**Eduardo Maçan:** A o open API, né?  
**Aurelio Saraiva:** E gente,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** é, relaxa,  
**Renan Santos:** Isso.  
**Aurelio Saraiva:** aí tem tá lá o PPI lá, cara. Tem a descrição de cada campo ali já.  
**Marcelo Rodrigues (Marcelinho):** É, tem descrição geral.  
**Aurelio Saraiva:** Não.  
**Marcelo Rodrigues (Marcelinho):** lá tem tudo.  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** máximo a gente vai pedir para resumir alguma coisa ali,  
**Marcelo Rodrigues (Marcelinho):** Tem em cima ali.  
**Aurelio Saraiva:** mas tá lá isso  
**Renan Santos:** Beleza, voltando aqui, então,  
**Aurelio Saraiva:** já.  
**Renan Santos:** pode falar  
**Renato Filippelli:** Eu geralmente gosto de causar,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renato Filippelli:** não sei se eu já falei isso aqui, peço desculpas se eu vou fazer isso agora. Eh,  
**Ronaldo Dias:** Eu  
**Renato Filippelli:** Crivo, tá preparado pra gente mandar um campo só e ele fazer consultas de driver interno externo? Ou a gente vai partir pro cenário que a Bill vai coletar as informações como input e mandar  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Renato Filippelli:** para pra Decision. Você  
   
 

### 00:35:24

   
**Renan Santos:** A nossa nossa intenção é que eles recebam um campo lá PID e com  
**Renato Filippelli:** sabe?  
**Renan Santos:** isso eles se virem para fazer o que eles precisam fazer. Se isso vai acontecer,  
**Gustavo Bertolino:** Ja.  
**Renan Santos:** se vai ser possível ou não, a gente depende de um retorno deles,  
**Marcelo Rodrigues (Marcelinho):** Não vai,  
**Ronaldo Dias:** acho que pelo time, eu acho, eu não sei como é que tá o 10,  
**Marcelo Rodrigues (Marcelinho):** não vai,  
**Renan Santos:** tá?  
**Ronaldo Dias:** né?  
**Marcelo Rodrigues (Marcelinho):** cara.  
**Ronaldo Dias:** Mas eh experience com certeza não tava pronto para isso.  
**Renan Santos:** É,  
**Marcelo Rodrigues (Marcelinho):** Não, mas o Não,  
**Renan Santos:** vai ser uma política nova.  
**Ronaldo Dias:** É, mas não é a plataforma  
**Marcelo Rodrigues (Marcelinho):** mas o problema não é nem esse.  
**Ronaldo Dias:** forma.  
**Marcelo Rodrigues (Marcelinho):** O problema é o crivo. O crivo, que é a ferramenta usada lá dentro, não é nem o decision. Decision crivo, tem uma limitação grande lá dentro. A gente já conversou muito sobre isso. Então, cara, não, a gente vai ter que coletar dados. Na maioria das políticas, talvez a gente consiga fazer, porque alguns drivers têm, só que esses drivers que tornam uma lista muito grande, por exemplo, é inviável no crio, porque ele não trabalha com lista, ele trabalha com ocorrência de campos,  
   
 

### 00:36:13

   
**Ronaldo Dias:** é chave valor lá só.  
**Marcelo Rodrigues (Marcelinho):** chave valor.  
**Ronaldo Dias:** Então,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Ronaldo Dias:** então, por exemplo,  
**Aurelio Saraiva:** É,  
**Renan Santos:** Mas  
**Aurelio Saraiva:** eu não consideraria não,  
**Marcelo Rodrigues (Marcelinho):** inviável.  
**Ronaldo Dias:** funcional.  
**Aurelio Saraiva:** assim, eu não consideraria isso assim,  
**Renan Santos:** เ  
**Aurelio Saraiva:** se conseguir, gente, beleza, mas eu não consideraria. Eu acho que a gente vai mandar os dados, tá?  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** Eh,  
**Marcelo Rodrigues (Marcelinho):** sim.  
**Aurelio Saraiva:** porque a tem todo ponto aí, tem que criar um drive no crio,  
**Ronaldo Dias:** Depende Júnior.  
**Aurelio Saraiva:** tem que mudar o time de o time que constrói a política, tem que mudar a forma como eles trabalham. Eh, aí tem outro fator que é aumento de latência da política. Por quê? Porque eu vou, para cada coisa que eu tenho que consultar uma IP interna nossa, é assim, tem tem bastante fatores aí, tá? Eh, eu não consideraria que a gente vá para uma execução de política baseado só receber uma LPED, né? E ele sabe o que tem que fazer nesse momento, tá?  
   
 

### 00:36:59

   
**Aurelio Saraiva:** Eh,  
**Renan Santos:** Mas  
**Aurelio Saraiva:** é que é que tem bastante coisa para fazer, sabe?  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** o  
**Aurelio Saraiva:** Então, ter que escolher algumas batalhas. Eu acho que essa não é uma delas,  
**Renan Santos:** é, eu concordo comigo. Se for,  
**Aurelio Saraiva:** né?  
**Renan Santos:** se eles conseguirem fazer, OK, bom pra gente. Se não conseguirem, a gente convive com o que tem que fazer e envia os dados lá, né? Eu só só trouxe isso porque eles estão interessados em fazer algumas melhorias do lado deles. Então, talvez essa mudança de da forma como eles fazem lá seja uma opção eh não sei se viável, mas uma opção que eles querem querem trazer. E eu ia comentar que acho que a maior parte dos dados que a gente envia para uma política de crédito,  
**Aurelio Saraiva:** M.  
**Renan Santos:** por exemplo, ou para uma PQ, são dados que possivelmente a gente consegue dar lápis. Então não, acho que não seria um driver assim, tipo, com muitas fontes de informação que eles tm que puxar. E é algo que eles já fazem hoje para alguns cenários,  
**Aurelio Saraiva:** Ja.  
**Renan Santos:** eles já t drivers lá, esses drivers já buscam informações de algumas APIs. Eh, a gente pegou um exemplo de top, né?  
   
 

### 00:37:47

   
**Renan Santos:** P de logo algumas informações de top que eles precisam e a gente não precisou enviar para PQ, por exemplo. Então é um cenário que assim não é impossível, talvez improvável, mas não é impossível, tá,  
**Aurelio Saraiva:** W.  
**Renan Santos:** de ser unificado.  
**Ronaldo Dias:** Mas eu acho que passa por pela mudança na plataforma de fin risk, porque trazendo, por exemplo, use case de home, que eu acho que talvez acontecer em alto também, né? Que a gente tem múltiplos participantes, por exemplo, tem mais de uma person pro lap. A forma como essa essas persons vão pro crio tem que ser tem que ser formatado para ficar nesse formato chave valor. Então, se você coloca um driver direto do crio, constando uma p que vai ter uma lista, o crio não vai conseguir lidar.  
**Renan Santos:** Pronto.  
**Ronaldo Dias:** Então teria que ser algum processo,  
**Renan Santos:** M.  
**Ronaldo Dias:** sei lá, ou a gente manda ou F ris Risk enriquece esse dado, formata pro formato que o CVO aceita e manda, porque sei lá, você tem que mandar eh pessoa um, nome, aí o valor, pessoa dois, nome, o nome do dessa pessoa dois. Isso para todos os dados de cada pessoa. Um driver, eles teriam muita dificuldade de fazer direto no crio  
**Aurelio Saraiva:** É, fora o versionamento do dado, né?  
   
 

### 00:38:48

   
**Aurelio Saraiva:** Porque assim, eh,  
**Ronaldo Dias:** isso.  
**Aurelio Saraiva:** eles têm que acessar o dado de uma person numa versão específica. Eles não podem acessar uma personatória. Sabe por quê? Porque é uma análise naquele naquele ponto do tempo e não em qualquer ponto do da história,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Ronaldo Dias:** Ne.  
**Aurelio Saraiva:** né?  
**Renan Santos:** vai ter informação que eles não têm como adquirir de qualquer forma que a gente tem que informar de acordo Um momento,  
**Aurelio Saraiva:** É, beleza. Assumimos então que a gente vai mandar esses dados aí até que Sim.  
**Renan Santos:** é, seria nessa etapa aqui, né?  
**Aurelio Saraiva:** Vai Renato.  
**Renan Santos:** O próprio vai falar  
**Renato Filippelli:** Bom, aí a gente tem o Acquisition, que tem as informações de três telas anteriores que foram preenchidas ali, né? Então a LAP vai ter referência a esse acquisition e vai pegar as informações para mandar pra política, né? Acho que a ideia é  
**Renan Santos:** Esse é um ponto que não tá aqui, tá?  
**Renato Filippelli:** essa,  
**Renan Santos:** Eu acho que nesse momento a gente vai precisar pegar emquisition ainda, tá?  
**Aurelio Saraiva:** อ  
**Renan Santos:** Que é o que é feito hoje lá.  
   
 

### 00:39:40

   
**Renan Santos:** Eh Eh  
**Renato Filippelli:** mas minha preocupação é,  
**Renan Santos:** Ja.  
**Renato Filippelli:** já entraria aqui? Não tenho resposta, tá? Tô trazendo para vocês. Nesse momento a gente tem que se preocupar com com a plataforma de assets ou a gente segue do do que foi preenchido em Aquisition?  
**Aurelio Saraiva:** Não, eu acho que aqui segue 100% que tá na plataforma, tá? O que o que que eu que eu vejo ali, tá? Eh, esse ponto que o Renan colocou no desenho ali, o core, por exemplo, lead vai criar nova esteira, tá? Nesse momento que eu tô criando aí, tá? Eu eu ter que ter algum processo, alguma coisa do gênero aí. que vai acessar acquisition, tá? Vai pegar os dados da pessoa, outros dados importantes, outros dados do asset, vai criar o asset, vai criar person se não existir ou atualizar person. Eh,  
**Ronaldo Dias:** Eh Eh,  
**Aurelio Saraiva:** e quando for criar a LAP,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** eu já tô passando o ID com a versão, com tudo pronto já. Ou seja, eu não tenho nenhuma dependência.  
   
 

### 00:40:36

   
**Aurelio Saraiva:** A partir desse momento que eu queria starter o fluxo, né? Eu não dependo mais de aquis, eu já copiei os dados que eu precisava, sabe? Lap tem ainda tem Lap vai ter o ID de referência da do Acquisition sem precisar, mas assim eu não deveria precisar eh bater em nenhum momento e em acquisition para coletar dado adicional, tá? Eu deveria ter tudo já nos componentes de plataforma,  
**Marcelo Rodrigues (Marcelinho):** Até porque a versão um é a foto,  
**Aurelio Saraiva:** OK?  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** E hoje a Láp ela contempla todos os,  
**Aurelio Saraiva:** Eh  
**Renato Filippelli:** eu fiquei de ver isso aí também, tá? Mas eu vou soltar a pergunta. Ela contempla os campos que são pertinentes a esse processo ou a gente precisa incluir talvez?  
**Aurelio Saraiva:** mapar não sabemos  
**Ronaldo Dias:** Lead form.  
**Marcelo Rodrigues (Marcelinho):** Tem  
**Ronaldo Dias:** Eu eu chutaria que sim, mas acho que conforme a gente vai avançando na esteira, enriquecendo o cliente, provavelmente deve faltar dada. A gente viu, viu um pouco disso quando a gente já começou a mexer com a migração de person, né?  
**Marcelo Rodrigues (Marcelinho):** Isso mesmo. Isso aí. Acho que ele acquisition realmente tem.  
   
 

### 00:41:37

   
**Marcelo Rodrigues (Marcelinho):** O ponto é que hoje não acquisition não grava na plataforma e aí a gente faria em acquisition, essa gravação inicial que é o ponto que ele puxou, por exemplo. Acho que o primeiro primeira dúvida aqui é quem que vai fazer essa cópia inicial dos líderes? E para todo, teoricamente, todo produto que entrar em acquisition vai precisar disso, né? A gente já faria direto em Acquisition. Isso.  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** O como assim que vai copiar os dados companhando plataforma?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** Não  
**Marcelo Rodrigues (Marcelinho):** Tipo alguma configuração em Aquisition, por exemplo.  
**Aurelio Saraiva:** sei.  
**Marcelo Rodrigues (Marcelinho):** Eu eu configuro lá em Aquisition que ó, eu quero, eu produto X, quero que faça essa cópia. Aí fica embutido lá dentro, por  
**Aurelio Saraiva:** Pode ser alguma coisa do gênero aí,  
**Marcelo Rodrigues (Marcelinho):** exemplo.  
**Aurelio Saraiva:** sabe? Pode ser o eh que a gente tem o líder completo lá,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Ronaldo Dias:** Eh  
**Marcelo Rodrigues (Marcelinho):** então ele tem exato.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** O compite nasce dele já ele poderia sincronizar, por exemplo, esse tipo de coisa e a gente isolaria essa questão, né?  
   
 

### 00:42:34

   
**Renan Santos:** É, o único ponto aí é que a gente causa uma dependência, né? Ou a gente vai ter que ir em Acquisition, fazer ners lá para resolver isso, ou a gente vai ter que pedir pro time de Acquisition lá priorizar isso do lado deles, né? Mas se a gente entender que é uma opção melhor, eu acho fácil, porque eu eu tava desenhando no sentido aqui de a gente copiar os dados, a partir dos dados que a gente copia, a gente criar, né, person assets para daí gerar lá.  
**Marcelo Rodrigues (Marcelinho):** Mas a gente vai fazer a plataforma conhecer aquision,  
**Renan Santos:** Isso. Exato. Não, mas aqui aqui é L,  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** no caso, né? Ainda seria o W mesmo.  
**Renato Filippelli:** É,  
**Ronaldo Dias:** Eh Так.  
**Renato Filippelli:** pelo que eu tô vendo de conversas, eu acho que essa dependência com a que existir, não. Então, eu entendo que o nosso back end poderia fazer isso e não amarrar dentro de aquisi a criação, sabe? A gente recebe o evento do nosso Auto Lance e a gente bate aquisition, pega os dados e enriquece as plataformas.  
**Marcelo Rodrigues (Marcelinho):** Mas aí eu entendi,  
**Gustavo Bertolino:** Isso tudo.  
   
 

### 00:43:28

   
**Marcelo Rodrigues (Marcelinho):** a premissa é não conhecer aquision. Fazendo dessa forma, a gente conhece Aquisition na BU.  
**Renato Filippelli:** é que pode ou não vir de origem de acquisition, né? Um aqui nesse momento tudo vem deition em algum momento pode não ser verdade.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Ronaldo Dias:** Eh, a gente a gente tava participando de um papo mais cedo sobre estruturação e reestruturação, né? Até surgiu um pouco desse tema de do quanto precisamos realmente de acquisition em todos os cenários. Então, olhando por essa ótica,  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Ronaldo Dias:** eu acho que talvez o a ideia do o autoecity lowance tá integrado com aquisition  
**Renan Santos:** Ah.  
**Ronaldo Dias:** e a LAP não pode ser mais interessante pensando em um cenário de que talvez a gente não tenha acquisition. para algum fluxo específico, né?  
**Aurelio Saraiva:** É assim, eu eu não vejo eu não vejo o problema ter um fluxo inicial ali em auto long, né, que conhece aquisition para completar os dados, sabe? Eh, mas assim, para iniciar o fluxo, né? O que eu o que eu não gostaria é que dentro do Auto a gente para várias situações a gente consultar aquisition para pegar algum dados,  
**Ronaldo Dias:** Não,  
**Aurelio Saraiva:** sabe?  
   
 

### 00:44:29

   
**Vinicius Rodrigues:** M.  
**Ronaldo Dias:** acho que é só o word inicial mesmo,  
**Aurelio Saraiva:** Não,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** não, só só o processo inicial.  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** Eu copiei os dados plataforma, uma vez que eu tô na plataforma é só a plataforma,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** né? Então aí até aí tudo bem, porque aí depois a gente, se a gente tirar que existe da da jogada, né? A gente vai fator esse pedacinho ali e tá tudo bem.  
**Marcelo Rodrigues (Marcelinho):** É porque assim, por que que eu comentei colocado dentro aquis? Porque o problema tá sendo aquisition. Se ele cadastrar na plataforma, ninguém precisa mais saber de aquision, entendeu? automaticamente os produtos já são todos migráveis direto pra plataforma.  
**Renan Santos:** já resolveria para home também, né?  
**Marcelo Rodrigues (Marcelinho):** Exato. Home, todo mundo que usa aquis.  
**Ronaldo Dias:** É, o problema é que nem todo mundo usa em todos os Aí,  
**Marcelo Rodrigues (Marcelinho):** É, então é  
**Ronaldo Dias:** aí vem esse ponto que se a gente for pensar em algo mais agnóstico,  
   
 

### 00:45:08

   
**Marcelo Rodrigues (Marcelinho):** tem  
**Ronaldo Dias:** eh, acquisition não vai  
**Marcelo Rodrigues (Marcelinho):** agnóstico. A gente não tá consumindo em autoect não é exclusivo da BU. Então não é agnóstico,  
**Ronaldo Dias:** É,  
**Marcelo Rodrigues (Marcelinho):** é só para BU.  
**Renan Santos:** Vai ter que ter um home act que vai fazer a mesma coisa,  
**Ronaldo Dias:** teria que o mesmo papel  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** vaiar os dados  
**Marcelo Rodrigues (Marcelinho):** copy paste do código do mesmo jeito.  
**Ronaldo Dias:** Ja.  
**Renan Santos:** aquis.  
**Vinicius Rodrigues:** Talvez no futuro,  
**Marcelo Rodrigues (Marcelinho):** Так.  
**Vinicius Rodrigues:** quando realmente houver mais portas de entrada além de aquision dessas fontes e se traduz isso paraa plataforma, né? E aí ela é agnóstica BU. É um, ele tem ele conhece todas as fontes de entrada de lad e alimenta as alimenta a plataforma. E a BU ela fica agnóstica a a fonte do a fonte de dados, talvez,  
**Marcelo Rodrigues (Marcelinho):** É, é,  
**Vinicius Rodrigues:** né?  
**Marcelo Rodrigues (Marcelinho):** é que o problema é que varia um pouco, né? Essa é uma outra dúvida que eu tenho também. A gente não vai dar acesso direto para qualquer um gravar na lo application.  
   
 

### 00:45:59

   
**Marcelo Rodrigues (Marcelinho):** Toda a porta de entrada vai ser equity e lan, certo? Vai passar por auto equity para ele gravar, certo? A gente não vai direto na plataforma LAP e mexer, porque acho que bom a gente centralizar essas questões de regra de negócio, validações mínimas, etc., né?  
**Gustavo Bertolino:** Так. Yeah.  
**Renan Santos:** Mas pegando,  
**Marcelo Rodrigues (Marcelinho):** na  
**Renan Santos:** por exemplo, um produto autofim lá, que ele não tem acquisition, não usa aquision e já usa láp desde o início, que é até um pouco da conversa mais cedo que a gente teve de reestruturação, tá? Eh,  
**Marcelo Rodrigues (Marcelinho):** Mhm.  
**Renan Santos:** ele teria que ter uma PI intermediária que vai fazer esse processo de buscar os dados de plataforma, não vai poder ele criar lá direto serviço deles lá, tipo, teria que ter um autofim lowance,  
**Aurelio Saraiva:** Mas a a a mas a Lap Mas a Lap ela já é criada com com os dados de plataforma,  
**Renan Santos:** por exemplo.  
**Aurelio Saraiva:** né? Porque a Lap ela tem um ID de Pon, um ID de  
**Renan Santos:** Isso. Então, imagino que a Tofin hoje já faça isso,  
**Aurelio Saraiva:** Acer.  
**Renan Santos:** né?  
   
 

### 00:46:50

   
**Renan Santos:** Tipo, o próprio Trofim já sobe em asset, sobe em person, pega os IDs para daí criar lap com esses IDs.  
**Aurelio Saraiva:** Isso porque assim,  
**Renan Santos:** Eles já fazem esse processo.  
**Aurelio Saraiva:** eh, supondo supondo que eu não tenha eu não tenho aquisition hoje em Autoecity, tá? Como é que eu vou startar um fluxo de vou estar um fluxo de contratação novo sem aquisi? Eu vou ter um person, eu vou escrever em person, eu vou escrever em assets e vou criar uma mal application com essas referências.  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Aurelio Saraiva:** Beleza? Eu criei, iniciei um fluxo. Olha só, é é tão simples quanto, né? E aí assim, aí vai cair o orquestrador. Orquestrador criou uma nova láp aqui. Já tenho P, já tenho qual que é a próxima tarefa que eu tenho que fazer, talvez análise de crédito, talvez executar uma PQ. Então ele já começa o fluxo a partir da criação da LP. Então assim, não necessariamente, né? Não necessariamente, eu preciso começar eh uma originação a partir do autoet long, sabe?  
   
 

### 00:47:45

   
**Aurelio Saraiva:** Eh, eu posso iniciar diretamente via LAP, qual que é o qual que é o estado mínimo dela, né? O estado mínimo é ter essas três condições aqui, né? E eu posso iniciar ali. Agora, o que que vai ter de auto long? A, o processo de reagir às tarefas que precisam ser executado. Eh, é ali que eu vou saber como fazer APQ, ali que eu vou fazer elegibilidade, análise de prédio, tudo mais, né?  
**Renan Santos:** Boa.  
**Gustavo Bertolino:** Ah.  
**Renan Santos:** Acho que mantemos assim,  
**Ronaldo Dias:** Eh,  
**Renan Santos:** Ronaldo.  
**Ronaldo Dias:** pessoal, acho que só um ponto, a gente tava falando de acquisition, tudo tem só o lado, né? A gente, essa lapar, ela vai, ela já vai ter que ter passado por uma eligibilidade inicial, porque a gente falou que ela é do novo autoe equity, certo? Se a gente colocar em acquisition, a gente não tá falando só de winner sece de criar lap,  
**Marcelo Rodrigues (Marcelinho):** Да.  
**Ronaldo Dias:** a gente tá falando de winner se de criar lap e colocar lá toda essa inteligência de elegibilidade, né? Ou pelo menos chamar um serviço, alguma coisa que nos dê isso, né? mas parece fugir do escopo que estaria lá.  
   
 

### 00:48:43

   
**Ronaldo Dias:** Então, talvez pensando nessa nossa evolução mais gradual, eu acho que pode fazer mais sentido tá, nem que seja no primeiro momento, no Autocity Lance, que é um serviço de domínio nosso, pensando nessa questão do da elegibilidade,  
**Marcelo Rodrigues (Marcelinho):** Concordo. Eu tava pensando justamente nisso assim, ó. Não tem. Realmente não dá para fazer esse ponto que eu falei de acquisition porque é inviável até pra gente em autoecut. Concordo.  
**Renan Santos:** Boa. Fechou. Então, ah,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** o Tilans recebe evento lá de esteira, ele vai copiar os datos acquisition, vai criar person e assets. Eh, com os ids, ele vai conseguir criar lápis. Essa lápis vai ser exclusiva da nova esteira. De acordo com essa tarefinha aqui. O evento também vai indicar de alguma forma que é um lead nova esteira. E quem vai ouvir esse evento aqui é o orquestrador. Ah, aqui é um ponto central que eu trouxe, né? Se orquestrador que eu viria esse evento de lá cated ou não? A gente entendeu que sim, né? é quando o orquestrador inicia, quando uma lapi criada.  
   
 

### 00:49:41

   
**Renan Santos:** Então, a gente amarra inicialmente a o início da orquestração aqui com a láp. Eh, a primeira tarefa do nosso orquestrador aqui nesse cenário é iniciar análise de crédito. Então, ele vai fazer um post. Aí eu tô na dúvida, né? Coloquei post aqui, mas não é bem post, né? Vocês falaram que seria eh via eventos aqui, né? Não sei qual que é o termo correto aqui para colocar, tá? se ele vai emitir um evento de tarefa iniciada de análise de crédito e a LAP vai ver esse evento. Como é que fica isso aqui?  
**Marcelo Rodrigues (Marcelinho):** É, é o step created, né? O evento step created. Só que a gente tá falando em criar uma versão nova de lap também, né? Ou ou vai manter a mesma? Agora me confundi. A gente vai manter a mesma.  
**Gustavo Bertolino:** É, eu entendi,  
**Ronaldo Dias:** Ach  
**Marcelo Rodrigues (Marcelinho):** Só muda o produto,  
**Gustavo Bertolino:** entendi que poderia entendi que poderia manter a mesma e criar os eventos específicos.  
**Marcelo Rodrigues (Marcelinho):** mas criar produto diferente,  
**Gustavo Bertolino:** Não,  
**Marcelo Rodrigues (Marcelinho):** porque eu colei aqui, ó, os produtos que tem, ó, e chama auto refim.  
   
 

### 00:50:36

   
**Marcelo Rodrigues (Marcelinho):** Será que é o momento da gente criar autoept?  
**Gustavo Bertolino:** é uma possibilidade, tipo, não cria uma V2, só muda o os o o nome do o producte.  
**Marcelo Rodrigues (Marcelinho):** product นะ  
**Renan Santos:** Tem mais  
**Ronaldo Dias:** Eh  
**Lucas De Medeiros Santos:** Talvez mudar só o producte fica meio confuso, porque tem lugares que a gente usa auto equity e tem lugares que a gente usa autofim. Inclusive, eu acho que em algumas consultas de centro de custo, de algumas coisas, talvez já está aí acho que é meio perigoso fazer desse jeito. Não.  
**Gustavo Bertolino:** Boa.  
**Renan Santos:** É que tem que tem que ser algo para posteridade, né? Então não dá para colocar lá tipo new auto act porque new autoacte act não faz sentido como o status. Tipo autoact faz.  
**Eduardo Maçan:** Cara,  
**Renan Santos:** Aí tem  
**Eduardo Maçan:** tava pensando nisso enquanto você falava,  
**Renan Santos:** que  
**Eduardo Maçan:** né? Novo alguma coisa.  
**Ronaldo Dias:** Tem o novo novo.  
**Renan Santos:** é, então acho que é uma acho que é uma ideia OK. Autoaction, talvez confunda algumas coisas, mas nesse contexto em que existe autorefin não autoaction e a gente sabendo que é assim e a gente sabendo que em teoria no ano que vem o autor refim ali vai deixar de ser usado só auto resistir, acho que é um um como bom caminho, tá?  
   
 

### 00:51:50

   
**Ronaldo Dias:** M.  
**Renan Santos:** Boa. Então aqui o orquestrador vai emitir um evento, então de step só um nome diferente ali, Marcel. Step updated,  
**Marcelo Rodrigues (Marcelinho):** Step created.  
**Renan Santos:** step  
**Debora Araujo Pereira:** Yeah.  
**Ronaldo Dias:** Só que a gente isso,  
**Marcelo Rodrigues (Marcelinho):** Step created V2.  
**Renan Santos:** created.  
**Ronaldo Dias:** a gente falou se todos uma versão nova V2.  
**Marcelo Rodrigues (Marcelinho):** É, mas não é a versão atual F2 já.  
**Ronaldo Dias:** É a V2 atual.  
**Marcelo Rodrigues (Marcelinho):** O nome do do evento,  
**Ronaldo Dias:** Ah,  
**Marcelo Rodrigues (Marcelinho):** o nome do evento é Step Creator V2,  
**Ronaldo Dias:** tá.  
**Marcelo Rodrigues (Marcelinho):** mas é da do do Lication V1.  
**Renan Santos:** Bom, eh, beleza. A Lap, a Lap já escuta esse evento, então hoje, tipo, é um evento, a Lap já sabe que a partir desse evento ela cria,  
**Marcelo Rodrigues (Marcelinho):** Já.  
**Renan Santos:** beleza? Então,  
**Marcelo Rodrigues (Marcelinho):** Eh, na verdade, eh, assim, a  
**Renan Santos:** lap.  
**Marcelo Rodrigues (Marcelinho):** lap um step lá dentro, a LAP emite esse evento  
**Renan Santos:** Ah, boa. Então, o contrário, cara.  
**Marcelo Rodrigues (Marcelinho):** hoje.  
   
 

### 00:52:46

   
**Renan Santos:** Mas aí que tá. Que que é o start para LAP criar essa step literalmente lá? Tipo, é um post para low application.  
**Marcelo Rodrigues (Marcelinho):** Isso é feito um post. Isso é um post. Então, isso é um post.  
**Renan Santos:** E esse post quem quem faria é o próprio orquestrator,  
**Marcelo Rodrigues (Marcelinho):** Isso. Uhum.  
**Renan Santos:** tá? É que eu tinha entendido queator ia fazer só evento,  
**Marcelo Rodrigues (Marcelinho):** Isso aí é um post.  
**Renan Santos:** só emissão de evento. Isso que eu tava na dúvida ali antes,  
**Marcelo Rodrigues (Marcelinho):** É que é conceitualmente é é o evento, é o evento do step, mas ele vai lá fazer um um post lá e falar:  
**Renan Santos:** tá?  
**Marcelo Rodrigues (Marcelinho):** "Cria esse step para mim lá da entitir o evento. Olha, um step foi criado que é o step creator de V2. Então tecnicamente é assim que funciona. Os as os steps são imutáveis. Esse é o conceito. Então por isso que o nome é step created. Você sempre cria um step,  
   
 

### 00:53:25

   
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** você nunca atualiza um step.  
**Renan Santos:** Boa. Perfeito. Eh, eu vou pular a parte do front aqui, tá? Pra gente reduzir um pouquinho a dúvida, só pra gente matar aqui o back. Depois eu volto aqui, tá? O lap criada. Lap vai emitir o evento step created com a step e o status. Imagino pra gente tem que saber que tá pending na do c análisis. Quem vai ouvir esse evento é autoatet lo a partir desse evento ele vai fazer a consulta da política C. E aí abstrair aqui na CRIVO, né? A gente vai fazer essa consulta lá paraa CRIO. É assim que, pelo que o Renato falou, então a gente vai emitir um evento de volta com o resultado ali do da análise. Eh, quem vai ouvir esse evento de resposta em Delta Actualização do status do A, então vou mudar aqui o nome também, tá? Ele vai fazer um post step created  
**Ronaldo Dias:** M.  
**Renan Santos:** V2 crash analysis e resulte. E esse result,  
**Ronaldo Dias:** Yeah.  
**Renan Santos:** dependendo de cada resultado, a LAP, então vai atualizar a LAP, a LAP vai emitir o mesmo evento daqui, né, que é o esse status creator.  
   
 

### 00:54:47

   
**Renan Santos:** Só que aqui éedo ou approach. Eh, a distração aqui também tá rejeitado, vai para uma tela que já existe hoje de outras possibilidades, não a gente consegue. Ray zone, nesse caso aqui cai num cenário que eu não vou não vou lá agora, mas é um cenário que a gente falou de talvez descartar ou talvez voltar para esteira anterior, porque a gente não vai ter mesa aqui, não vai ter quem eh olhe para essa ficha que tá em zone para poder analisar manualmente. E o que importa mais para nós aqui é o appro. E quem que é esse cara aqui? é oquestrador, tá? Aí daqui aqui é um outro ponto de dúvida, tá? O que é a dúvida que o Luquinhas entendeu,  
**Ronaldo Dias:** M.  
**Renan Santos:** mas eu não entendi ainda, tá? O terminei aqui, a LAP mudou para aprovado. Próxima etapa, o orquestrador que tem que me falar, o orquestrador que vai definir, tipo, qual que é a minha próxima etapa. Oador vai ouvir esse evento, eu vou ter que ter uma outra. Eh, só pelo fato de mudar o step, ele orquestrador já sabe, ele segue. É, é dessa forma mesmo.  
**Marcelo Rodrigues (Marcelinho):** É, a ideia é o o toda a comunicação pelo pelo step  
   
 

### 00:56:10

   
**Renan Santos:** Perfeito.  
**Marcelo Rodrigues (Marcelinho):** mesmo.  
**Ronaldo Dias:** O step vai tá como completed, certo? Só que nesse caso é relevante ele saber se foi aprovado o  
**Marcelo Rodrigues (Marcelinho):** Não, não é rejected.  
**Ronaldo Dias:** gris,  
**Marcelo Rodrigues (Marcelinho):** Ele vai falar rejected, gone approved. Isso daí já é o status.  
**Ronaldo Dias:** tá?  
**Marcelo Rodrigues (Marcelinho):** Aí lá dentro do orquestrador ele vai escutar e vai falar: "Olha, para mim interessa de repente o só o approved ou o Greyone". O GRON vai falar: "Não, envie". Vai colocar pending na tarefa da análise manual. O approved vai colocar pending no próximo o step que seria mostrar a oferta.  
**Ronaldo Dias:** Então ele completa o que tem que completar e abre o que tem que completar, o que tem que abrir quando muda o status.  
**Marcelo Rodrigues (Marcelinho):** Isso é porque são status, os status são como se fossem steps diferentes, né? O parzinho, né? Step e esqueci o nome, status. É step e status. Isso. Esse parzinho step e status ele dá uma semântica específica.  
   
 

### 00:57:07

   
**Marcelo Rodrigues (Marcelinho):** Então, credit analiser rejected. Eu faço uma ação, eu posso ir por um caminho que no caso acho que ele vai só descartá application, né? Então, provavelmente a BU já vai escutar isso aí, descartar. Aí, stepate grayone, ele vai criar uma tarefa de usuário de de usuário, não, de backoffice para fazer a análise manual. Ah, não, quando é approved aí vai pra próxima etapa. Então, esse desenho é o é o fluxo desenhado lá no  
**Renan Santos:** Bom, antes do Renato falar ali,  
**Marcelo Rodrigues (Marcelinho):** work.  
**Renan Santos:** eh, uma dúvida aqui. A longo prazo, o orquestrador vai ter que me dizer o que fazer com isso aqui.  
**Ronaldo Dias:** Eu  
**Renan Santos:** De qualquer forma, ele tem que me informar que é o descarte. E e para ele me informar que eu descarte, na prática, é uma step da low application que ele tem que criar me indicando que foi descartado,  
**Marcelo Rodrigues (Marcelinho):** Isso é um ótimo ponto.  
**Renan Santos:** certo?  
**Marcelo Rodrigues (Marcelinho):** O descarte vai ser feito, ele é uma mexida na L application. A gente vai fazer isso por acrescentrador, esse descarte como um fluxo de  
   
 

### 00:58:03

   
**Renan Santos:** É um é um fluxo de negócio,  
**Ronaldo Dias:** acho que acho que é um fluxo porque pode ter,  
**Renan Santos:** né?  
**Marcelo Rodrigues (Marcelinho):** negócio.  
**Ronaldo Dias:** por exemplo, um e-mail de descarte, uma comunicação, alguma coisa do tipo de encerramento da operação. Eu acho que vale um um step aí, mas é só mudar o status  
**Renan Santos:** É, eu eu perguntei porque assim para eu vejo atuação de autoexos aqui,  
**Marcelo Rodrigues (Marcelinho):** Vai.  
**Ronaldo Dias:** Да.  
**Renan Santos:** tá? A partir desse evento,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** só que como é o orquestrador que define, para mim, o orquestrador deveria talvez tomar alguma ação, aí não tenho certeza, tá? Ou ou o auto já poderia ouvir esse evento de rejec e ele mesmo resolver. Dúvida mesmo.  
**Renato Filippelli:** É aqui só um ponto, né? A gente sabe o resultado antes de de atualizar a step da Lap, né? Então ali no um pouco acima a gente já sabe se o resultado.  
**Marcelo Rodrigues (Marcelinho):** Isso não resulta.  
**Ronaldo Dias:** Eh  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renato Filippelli:** Na verdade o que tá desenhado aí é que a gente vai ouvir um evento do que a gente já mandou.  
   
 

### 00:58:53

   
**Renato Filippelli:** Eu não sei se faz sentido, a não ser que tenha um novo step e e o orquestrador direcione para outro  
**Marcelo Rodrigues (Marcelinho):** Não é que  
**Renato Filippelli:** lugar.  
**Marcelo Rodrigues (Marcelinho):** é porque apesar delas serem bem parecidas, se você olhar é do do ponto de vista da regra de negócio,  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** da da regra de fluxo, na verdade, né? Ah, por exemplo, o resultado hoje, rejected grayzone approved. Nesse primeiro momento, o que que a gente vai fazer? por limitações do nosso processo, a gente vai fazer a greyzone e virar um descarte do lead. Então, percebe que não é um para um, ó, sempre que é reject, ele vai fazer isso, não. Depende do meu desenho do fluxo. Então, uma coisa é o resultado da política, outra coisa é ação no fluxo. Então, realmente acho que falta esse gap assim, né? Porque em um determinado momento a gente vai mandar Gone descartar e no segundo momento vai  
**Ronaldo Dias:** M.  
**Marcelo Rodrigues (Marcelinho):** mandar eh jogar pra mesa. Acho que esse é o ponto do Renan, né?  
   
 

### 00:59:46

   
**Renan Santos:** Isso porque eu eu tô porque assim para mim não faz sentido o orquestrador ouvir um evento de crédit  
**Ronaldo Dias:** Угу.  
**Renan Santos:** rejected e criar um evento de rejeição, porque já já esse evento já poderia ser usado. Só que se o meu a minha PI aqui Auto Lance ouvir esse evento direto, eu já tô meio que tendo dores orquestradores, né? A low já sabe sabe o que fazer a partir dos eventos aqui e o orquestrador nesse caso não saberia, sabe? Aí fica um pouco na dúvida assim que que é que que é domínio de cada  
**Ronaldo Dias:** É, será que será que não seria um descart,  
**Renan Santos:** um.  
**Ronaldo Dias:** alguma coisa assim, o step que ele criaria? Porque aí quem ouve esse evento de descarte sabe o motivo e sabe talvez o a ação que ele conduz naquela situação.  
**Marcelo Rodrigues (Marcelinho):** Ah, mas o reason acho que aí não entra na coisa, né? A ideia do step não é carregar uma  
**Ronaldo Dias:** Vai carregar.  
**Renan Santos:** M.  
**Ronaldo Dias:** É, tá certo.  
**Marcelo Rodrigues (Marcelinho):** semântica.  
**Aurelio Saraiva:** Eh, me parece que quem deveria descartar seria o próprio orquestrador, né? Orquestrador deveria descartar o a a application,  
**Marcelo Rodrigues (Marcelinho):** Isso  
   
 

### 01:00:39

   
**Ronaldo Dias:** Ja.  
**Aurelio Saraiva:** né? Dado uma série de condições, tá? Tem condições que na verdade não é um descarte,  
**Marcelo Rodrigues (Marcelinho):** é  
**Aurelio Saraiva:** tá? Até porque, tá,  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Aurelio Saraiva:** a ela tem três step só, né? Ela tem e expired, eu acho,  
**Marcelo Rodrigues (Marcelinho):** Descard descarded acho.  
**Aurelio Saraiva:** né? Não,  
**Marcelo Rodrigues (Marcelinho):** Alôation.  
**Aurelio Saraiva:** acho que acho que tem.  
**Marcelo Rodrigues (Marcelinho):** Tem  
**Aurelio Saraiva:** tem, é, então assim, tem é muito limitado, só que assim, não será muitas vezes a descarte e eu talvez eu tenho que deixar mais claro o que que aconteceu,  
**Marcelo Rodrigues (Marcelinho):** discarded.  
**Aurelio Saraiva:** sabe? Eh, e aí me parece que talvez o fluxo seja do orquestrador. O orquestrador tem que encerrar o seu próprio fluxo, sabe? Você tem que esperar, por exemplo, ah, depois de 7 dias, depois de 30 dias, porque eu posso ter regra diferente pro tipo de cliente. Não sei,  
   
 

### 01:01:31

   
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** tá aparecendo que talvez o orquestrador deveria deveria gerenciar isso aí, tá?  
**Renan Santos:** Um ponto só sobre a razão  
**Aurelio Saraiva:** Ele é o único, ele é o único ponto, acho que não, não é o único ponto, tá?  
**Renan Santos:** do  
**Aurelio Saraiva:** A gente pode chamar e eu posso descartar uma uma lom, mas dentro do fluxo automático deveria estar ali dentro, eu acho. Ó lá.  
**Renan Santos:** boa. Eu ia comentar só que a razão do descarte, quem quem tem é aqui, ó, é esse retorno do evento de resultados. Eh, se eu só fizer uma step e o orquestrador ouvir a step,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** daí o comercinho falou: "Ah, o orquestrador não tem como saber qual foi a razão do descarte para tomar uma decisão, porque a razão ficou morreu aqui, porque aqui não passei para frente."  
**Marcelo Rodrigues (Marcelinho):** É, não é contexto dele saber esse detalhe, porque ele teria que chamar tipo, enfim, regra de negócio, né? Porque ele vai traduzir, porque nem todo o discard reason ele não é tão simples assim, né? Tem coisa que a gente não pode expor. É muito contexto da BU, né?  
   
 

### 01:02:26

   
**Vinicius Rodrigues:** Um um ponto aqui eh sobre esse esse exemplo aí do do resultado da política. Eh, por mais que aqui no serviço de autoecut lo a gente já saiba o resultado da política, é é ideal que a gente transforme isso em um evento de step para que as regras sejam baseadas só na step e não em resultados intermediários,  
**Marcelo Rodrigues (Marcelinho):** Esse ponto ali que eu entendi é  
**Vinicius Rodrigues:** correto?  
**Marcelo Rodrigues (Marcelinho):** o descarte direto e não um evento de step. É o orquestrador ir lá e dá um update descarted.  
**Vinicius Rodrigues:** Não. Então,  
**Marcelo Rodrigues (Marcelinho):** Não era esse ponto,  
**Vinicius Rodrigues:** exato,  
**Marcelo Rodrigues (Marcelinho):** Auréli.  
**Vinicius Rodrigues:** ex, exato. Mas aí no caso aqui foi foi o o Altec Lons pegou o resultado da política, né? Ele ouviu via cáfica e traduziu isso para uma atualização na Step e aí o orquestrador vai reagir a essa atualização, correto?  
**Marcelo Rodrigues (Marcelinho):** Ah, sim, entendi. Ponto.  
**Vinicius Rodrigues:** Então a gente meio que abstraiu,  
**Marcelo Rodrigues (Marcelinho):** É  
**Vinicius Rodrigues:** tipo, ah, podia ser resultado de uma política, de uma chamada síncrono,  
**Marcelo Rodrigues (Marcelinho):** verdade.  
**Vinicius Rodrigues:** no que for, o orquestrador só tá interessado na step que representa aquela ação, aquele aquele aquele evento, correto?  
   
 

### 01:03:34

   
**Vinicius Rodrigues:** Ou não?  
**Marcelo Rodrigues (Marcelinho):** Sim.  
**Vinicius Rodrigues:** Porque eu acho que isso ajuda a delimitar o se a gente executa uma ação no orquestrador ou se a gente executa uma ação no próprio autoecut lan. Sabe? Porque toda vez que a gente amarrar uma coisa na step, a gente tem a garantia de que quem vai fazer aquilo é o orquestrador e que a gente vai conseguir ver via temporário. Se a gente faz isso em background ali no serviço back end, talvez a gente perca essa esse trace, sabe? esse esse track do que aconteceu. Ja.  
**Marcelo Rodrigues (Marcelinho):** Então o completed ele já tem log de auditoria lá justo para justamente para isso, né? Então por exemplo, se uma se um sistema um backend vai ler atualiza, tem lá no audit lá o campo audit falando que foi auto refmpi que fez isso. Ou tipo Luan, ele fala tem o initial e tem o current,  
**Vinicius Rodrigues:** H  
**Marcelo Rodrigues (Marcelinho):** tá? Então ele tem os dois. Olha, Luan, o orquestrador, hoje acontece isso. Luan Simulation, eh, mandou autorfin e atualizar o negócio, entendeu? Ficou o nome dos dois sistemas lá.  
   
 

### 01:04:33

   
**Marcelo Rodrigues (Marcelinho):** Então,  
**Vinicius Rodrigues:** Sim,  
**Marcelo Rodrigues (Marcelinho):** ainda você tem um certo tracking, tá? Acho que isso daí não seria um problema assim saber da onde que foi.  
**Vinicius Rodrigues:** sim, sim.  
**Marcelo Rodrigues (Marcelinho):** Mas esse ponto é interessante mesmo. Eh, o fato ali, a modelagem, acho que a gente precisa só separar as coisas, né? O que que é fluxo de negócio e o que que é aquela etapa específica? Então, por exemplo, análise de crédito. O que que eu sei da análise de crédito? Ela tem esse conceito triplo, eh, approved, on rejected. É isso. Então, isso é específico dessa etapa. Então o step tem que realizar a foto dessa etapa, eu entendo. Tipo, o status dele tem que ser um desses três, que é o resultado da política rejeitado, Gayzon Approved. Aí a reação dele em relação a isso, aí sim vai depender. Aí acho que não faz sentido, por isso que tá tá meio esquisito, né? Ou ele vai lá e descarta a low application, que acho que realmente é o caminho ideal, porque senão ele não tem uma uma step, entendeu?  
   
 

### 01:05:28

   
**Marcelo Rodrigues (Marcelinho):** Não tem o que o sistema reagir para mandar descartar. E vai ficar lá discard pending. Você vai criar uma step discard, discard pending, entendeu? Se a gente seguir nessa linha de totalmente lado da BU para descartar.  
**Renan Santos:** É, olhando pro pra rejeição, eh, pensando no status que vocês falaram, né, que existe um estatus de descarte da LAP, poderia ser isso, né? Então, tipo, o orquestrador escuta a rejeição no cenário de Aft,  
**Marcelo Rodrigues (Marcelinho):** Угуm.  
**Renan Santos:** uma rejeição de crédito significa descartar a LAP, né, que é o descartar. Então, muda o status da LAP para descartado. A LAP vai obtir um evento de LAP descartado, a gente mata isso na BU lo para descartar. Eh, Grayone, daí já fica um pouco em dúvida. Grayone não existe um status da lap de Grayzone,  
**Marcelo Rodrigues (Marcelinho):** Tem, tem.  
**Renan Santos:** da própria LAP mesmo.  
**Marcelo Rodrigues (Marcelinho):** É a prova de rejected zone,  
**Renan Santos:** Ah, boa, boa,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** boa. Aqui, desculpa, aqui é reject, então, né?  
   
 

### 01:06:25

   
**Marcelo Rodrigues (Marcelinho):** Não, em cima tá a Não é não.  
**Renan Santos:** Reject.  
**Marcelo Rodrigues (Marcelinho):** Aí tá certo. Esse aí volta atrás. É que o discard não tem essa. Pera aí, desculpa. Acho que eu que acabei confundindo. Então,  
**Renan Santos:** Estatus é status da Lap.  
**Marcelo Rodrigues (Marcelinho):** na resposta não só discarded on discarded  
**Renan Santos:** A LAAP em si, ela tem ongoi, né?  
**Marcelo Rodrigues (Marcelinho):** ou don.  
**Renan Santos:** ou é então ela não tem o grayone, o que vai ter grayone é esse esse step aqui,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** né?  
**Marcelo Rodrigues (Marcelinho):** Isso aí.  
**Renan Santos:** Então aqui não tem muito sentido voltar para lap criar um step novo de grone que já tá aqui.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Talvez o orquestrador só só decida o que fazer. Hoje seria descartaria mesmo o caminho do  
**Marcelo Rodrigues (Marcelinho):** E tá o mesmo caminho de cima, né? Descardap. O mesmo post ali,  
**Renan Santos:** Isso é simquei aqui para para ficar mais claro.  
   
 

### 01:07:00

   
**Marcelo Rodrigues (Marcelinho):** ó.  
**Renan Santos:** No futuro pode ser que a gente queira que ele inicie outra coisa, não descarte,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** porque daí ele vai bater em, não sei se vai bater,  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renan Santos:** vai meter um evento, enfim, daí a gente decide pro futuro, mas acho que hoje seria o mesmo caminho mesmo.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Seria tipo isso aqui, na verdade iria para cá também.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** Não vou fazer isso aqui para ficar bem confuso o desenho.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** Beleza? Aí o aprovado,  
**Marcelo Rodrigues (Marcelinho):** О.  
**Renan Santos:** o orquestrador vai ouvir o evento de aprovado, ele vai criar uma step nova. A gente passou bastante do horário aqui, não sei se vocês querem seguir. Eu eu tenho agenda ainda, horário disponível até 1330 de boa, mais 15 minutinhos. Eh, mas a gente tava discutindo sobre aqui. Entra um pouquinho a parte do fronte que eu queria discutir também, tá? Como que o front se integra com a LAAP, porque essa step não existe hoje, tá? Deixa eu até pegar o padrãozinho que eu tava fazendo aqui.  
   
 

### 01:07:50

   
**Renan Santos:** Não existe uma step de offer hoje.  
**Renato Filippelli:** É, aí em teoria vai chamar plataforma de pricing ainda,  
**Renan Santos:** E  
**Renato Filippelli:** né? Não é um final no meu ponto de vista. A gente não tem a não tem o plano de parcelas ainda, né? A gente  
**Renan Santos:** a gente já a gente já tem,  
**Renato Filippelli:** tá,  
**Renan Santos:** é que não que a gente não tem, a gente já tem, já existe um plano de parcelas,  
**Renato Filippelli:** mas só rodou política de crédito.  
**Renan Santos:** mas a política de é bom abstração de novo, a gente abstraiu bastante aqui, tá? Hoje, pelo menos, a gente tem um processo de agregação de dados para análise de crédito. Então, essa, nessa agregação de dados, a gente faz várias verificações. Uma delas é bater em price para poder ver esse valor. Aí eu tô tô imbuindo que tudo isso tá acontecendo aqui, tá? nesse fluxo de jogar para crizer o retorno.  
**Gustavo Bertolino:** Ну,  
**Renato Filippelli:** É,  
**Gustavo Bertolino:** só para dar  
**Renato Filippelli:** só tem que tomar cuidado porque a gente precisa atualizar LAAP com as condições de pricing. Então a gente não pode abstrair muito isso aí não, porque a gente já o backend vai precisar fazer isso na lap.  
   
 

### 01:08:48

   
**Marcelo Rodrigues (Marcelinho):** M.  
**Renan Santos:** Boa.  
**Gustavo Bertolino:** É, precisa entender qual momento a gente vai fazer isso, né? Porque atualmente, como o explicou, Renato, a gente tem uma agregação de dados para então rodar a política lá na Crivo, a política de AC. E a gente faz nessa agregação os cálculos com pr de plano de parcelas e tudo mais.  
**Marcelo Rodrigues (Marcelinho):** อ  
**Gustavo Bertolino:** Agora a gente tem que entender nesse fluxo novo como que seria isso, né? Realmente a gente precisa das condições ali sendo eh trazidas para preencher na Lap também.  
**Marcelo Rodrigues (Marcelinho):** Então, mas aí eu tô em dúvida, tá? Como é que Motores faz hoje? Ele tem driver para isso? Eu acho que ele tem driver de pricing. Ele consegue consultar dentro da  
**Renan Santos:** Eu eu fiquei na dúvida sobre dados,  
**Marcelo Rodrigues (Marcelinho):** AC.  
**Gustavo Bertolino:** M.  
**Renan Santos:** tá? E talvez uma dúvida meio boba aí que eu não mexo muito com lap nem no passado. Eh, aqui a gente tá falando muito de steps da Lap, né? Eu tenho só steps, a step é só aquela estrutura padrão, mas a lá pelo application também tem uma base de dados que é a base de dados ali que a gente copia.  
   
 

### 01:09:50

   
**Renan Santos:** Então, nessa base de dados,  
**Marcelo Rodrigues (Marcelinho):** Isso,  
**Renan Santos:** eu também tenho que incluir dados de pricing aqui.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Renan Santos:** Eh, nesse sentido, para mim não é o crio, não é motores que atualizaria a lápis nesse cenário, né? ou OK, se motores atualizar, ó lá, teria que ser a gente.  
**Renato Filippelli:** Teria que ser, gente.  
**Renan Santos:** Então, tipo, eu não tenho muito como fugir disso aqui, né, nessa etapa de autoact em que eu vou chamar a política,  
**Gustavo Bertolino:** e dúvida,  
**Renan Santos:** né?  
**Gustavo Bertolino:** a gente só eh armazenaria um um identificador na LAP da simulação que foi feita com os planos de de parcela ou a gente agregaria tudo na lap, tipo os dados ali abertos.  
**Aurelio Saraiva:** Gente de ponto a palavra  
**Renato Filippelli:** Hoje a hoje a lap pode falar não, hoje a lapic de price, né? De uma simulação e armazena as condições dentro da LAP. Então é pensando em assertive resut, onde tem um plano de parcelas, ele fica salvo na na lap. E se precisar fazer o recálculo, que no novo consignado também tem, tem outro recurso que é max result, se eu não me engano, que aí tem os limites de valor mínimo e máximo que a política devolve, que a gente chama pricing, vai atualizando a lá todo momento que o cliente faz alguma alteração de plano ou de valor.  
   
 

### 01:11:09

   
**Gustavo Bertolino:** Tá bom? Mas a LAP vai guardar todos esses esses campos eh de condições e taxas ali dentro da LAP ou vai ter só o apontamento pro simulation de  
**Renato Filippelli:** Não,  
**Renan Santos:** Price  
**Renato Filippelli:** ele guarda uma simulação,  
**Gustavo Bertolino:** pring?  
**Renato Filippelli:** né, do que ela aquela laphida,  
**Renan Santos:** alguma dúvida.  
**Renato Filippelli:** não várias.  
**Renan Santos:** Boa entrar nessa dúvida também, tá? Ele guarda a primeira simulação, OK? Se o cliente simular e trocar, não sei se acontece, não consegue nada lá, tá? Você atualiza lá com a simulação que a pessoa fez,  
**Renato Filippelli:** Isso.  
**Aurelio Saraiva:** Isso assim,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** só que a a parte de com os dados da de pricing na, tá, ele salva os componentes principais e também salva o pr, o ID ag de pr, sabe? Então, se eu quiser, por exemplo, consultar eh informações completas sobre o plano de parcela que foi gerado, a oferta, né, o ID tá salvo dentro de uma application também. Então, a cada vez, por exemplo, que eu faço um recálculo dos das condições, ah, o cliente mudou as condições, escolheu outra condição, tá? Isso aí vai gerar outro outro price, tá?  
   
 

### 01:12:16

   
**Aurelio Saraiva:** Não é o mesmo price, eu vou pegar esse price e vou salvar na lap. Uma vez que eu salvo esse price ID na lap, esse ID, né? automaticamente a LAP coleta os dados de atualização do endereço, tá? Então a gente não precisa mandar dado a dado ali para para LAP, né?  
**Renan Santos:** Só o price  
**Aurelio Saraiva:** O que eu vou salvar somente o ID o adit price na LAP e LAP sabe se virar para coletar os dados que  
**Renan Santos:** edit.  
**Aurelio Saraiva:** precisa de WordPice e atualizar os seus próprios componentes, né?  
**Renan Santos:** Tá aí. Outra dúvida, pode ser que Price não tem uma oferta para esse cliente aí. É a minha API aqui do Auto Lance que teria que descartar antes de AC ainda, né?  
**Renato Filippelli:** Para mim isso é um step oferta um step de fato, entendeu? que o orquestrador que vai decidir que vai fazer  
**Renan Santos:** É que então não tem isso não vai para não é uma step de low application hoje, né? Essa oferta que a gente faz aqui nessa etapa, né?  
**Renato Filippelli:** no novo consignado.  
**Renan Santos:** Vocês têm uma etapa, uma step e que  
**Renato Filippelli:** Isso.  
**Aurelio Saraiva:** Então eu vou ter a eu vou ter a PQ.  
   
 

### 01:13:20

   
**Aurelio Saraiva:** Uma vez que eu tenho a PQ, eu tenho uma oferta também, né?  
**Renan Santos:** é,  
**Aurelio Saraiva:** Eu entendo que a oferta também é uma step, realmente.  
**Renato Filippelli:** seria um tipo um novo step, um novo recurso que se chama só pringor. Aí se tiver ou não, é o o resultado da step, né, que pode ter  
**Renan Santos:** mas eu tô entendendo então que o eu vou fazer um post lá para pring.  
**Renato Filippelli:** o esse  
**Renan Santos:** Isso aqui é o meu  
**Renato Filippelli:** é que aí a gente tá juntando. Para mim deveria ser separado,  
**Renan Santos:** orquestrador  
**Renato Filippelli:** análise de crédito é uma coisa e oferta é outra.  
**Gustavo Bertolino:** Ferta é  
**Renato Filippelli:** Então, lá embaixo,  
**Gustavo Bertolino:** outra.  
**Renato Filippelli:** lá no que você teve a resposta de do step do orquestrador, esse offer, eu entendo que ele vai ser o responsável em fazer essa chamada para Price.  
**Renan Santos:** Ah, eu entendi, cara. É, é que vocês você faz a você faz a oferta antes. É que eu tô pensando aqui para nós essa esse primeiro get que eu faço em pricing para ver se tem uma oferta disponível, ela é um pré-requisito para análise de crédito hoje tá aqui até onde eu me lembro aí.  
   
 

### 01:14:23

   
**Renan Santos:** Não sei se o Gustavo lembra. Gustavo mexeu bastante com agregate ali. É isso,  
**Gustavo Bertolino:** É, mas não precisa ser desse jeito,  
**Renan Santos:** né?  
**Gustavo Bertolino:** né? Esse é o ponto, eu acho, né? Tipo, a gente faz análise de crédito hoje, porém antes a gente faz na agregação de dados para para ser, a gente faz as chamadas com pricing para fazer os cálculos, mas aí eu eu volto um um pé atrás e um passo atrás e e pergunto: será que a gente pode a gente precisa necessariamente seguir esse essa ordem, né? Tipo, a gente não pode fazer análise de crédito e depois quando for fazer a offer realmente fazer a busca lá dos do plano de parcelas em  
**Renan Santos:** Boa.  
**Gustavo Bertolino:** price?  
**Renan Santos:** Mas aí eu não corro o risco de não ter uma offer para os clientes depois.  
**Marcelo Rodrigues (Marcelinho):** Não, tudo bem,  
**Renato Filippelli:** Kom.  
**Marcelo Rodrigues (Marcelinho):** mas ele vai ser rejeitado, né?  
**Gustavo Bertolino:** É,  
**Marcelo Rodrigues (Marcelinho):** Você não vai aprovar sem  
**Gustavo Bertolino:** aí não tem se não se não tem offer,  
**Marcelo Rodrigues (Marcelinho):** offer.  
**Gustavo Bertolino:** a gente descarta o lead.  
**Renan Santos:** Então vocês estão comentando só de inverter, tipo isso aqui.  
   
 

### 01:15:15

   
**Renan Santos:** Deixa eu recortar aqui.  
**Marcelo Rodrigues (Marcelinho):** É uma premissa da análise de crédito é ter oferta,  
**Renan Santos:** О.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Gustavo Bertolino:** Mas tem que ter a precificação para para rodar a  
**Marcelo Rodrigues (Marcelinho):** Sim. Para rodar C eu tenho que ter o preço lá,  
**Gustavo Bertolino:** C.  
**Marcelo Rodrigues (Marcelinho):** porque aí ele vai decidir a análise de crédito, o risco todo em cima disso daí. o os dados da calculadora são input para pelo menos no autoect hoje que a gente tem  
**Renan Santos:** Isso. Então, essa consulta é isso.  
**Marcelo Rodrigues (Marcelinho):** lá.  
**Renan Santos:** É a primeira valor ali de pr me dizer qual que é. Não é nem só o Não é nem só se tem uma oferta, né? É qual oferta tem, qual que é o limite, a parcela máxima, tem algumas coisas lá que a gente tem disso, né? Que talvez façam diferença  
**Gustavo Bertolino:** É, então,  
**Marcelo Rodrigues (Marcelinho):** Qual é a maior oferta?  
**Gustavo Bertolino:** beleza. Então,  
**Renan Santos:** política.  
**Gustavo Bertolino:** eu concordo em deixar isso segment isso eh eh concretizado. E melhor colocar isso num step separado, então, tipo, ó, step de precificação, sei lá, alguma coisa assim, para então rodar step de análise de crédito.  
   
 

### 01:16:11

   
**Renato Filippelli:** Eu acho que a gente tem conceitos de diferentes produtos. Eu sugiro a gente chamar pessoal de financial risc para eles trazerem pra gente qual que é a melhor plataforma pra gente chamar pro nosso cenário, porque evoluiu bastante do lado do consignado. Eles fizeram um assertive result que tem workflow lá dentro que faz várias verificações.  
**Renan Santos:** M.  
**Renato Filippelli:** E no nosso caso a gente só chama pricing depois da política.  
**Gustavo Bertolino:** Ah.  
**Renato Filippelli:** É aqui eu tô entendendo que às vezes é o contrário, né? Então eu acho que pra gente fechar essa caixinha acho que vale sentar com ele,  
**Renan Santos:** Mas é é contexto histórico mesmo,  
**Renato Filippelli:** sabe? Mas ainda  
**Renan Santos:** talvez, cara, porque é o que você falou, a gente não usa esse assertiv, se eu não me engano, aqui a gente usa o adjust em algum lugar, max, sei lá das quantas em outro e tinha um terceiro que a gente usa que não é esse aqui também, o simple. Simple,  
**Renato Filippelli:** acho  
**Renan Santos:** não sei se é simple, enfim,  
**Gustavo Bertolino:** Simple, se for  
**Renan Santos:** mas é um é tem,  
**Marcelo Rodrigues (Marcelinho):** É para ver os limites.  
**Gustavo Bertolino:** result.  
   
 

### 01:16:57

   
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Renan Santos:** a gente usa isso aí. Pode ser que hoje nesse nesse modelo que você comentou, o próprio motores vai lá em prico, a gente não precisa fazer isso antes para enviar, né? Aí meio que essa etapa aqui talvez não exista aqui.  
**Gustavo Bertolino:** É verdade, é verdade. É, eu falei de separar num step, mas realmente o a evolução lá dentro de motores pode já ter já fazer essa perna com pricing e  
**Renan Santos:** existir.  
**Gustavo Bertolino:** já agregar tudo o lado do lado deles, né?  
**Renato Filippelli:** que a gente vale a pena conversar com o Marcelo,  
**Renan Santos:** Boa.  
**Renato Filippelli:** ele que pelo menos ajudou bastante. Não, o Marcelinho, o o Maronofre, né? Onofre,  
**Gustavo Bertolino:** Marcelon.  
**Renato Filippelli:** acho que é isso.  
**Renan Santos:** O Marcelo, talvez o Vila também consiga.  
**Renato Filippelli:** O Vila também,  
**Renan Santos:** Tá, eu vou tentar incluir então a um ou dois deles aí numa próxima agenda pra gente seguir na  
**Marcelo Rodrigues (Marcelinho):** No.  
**Gustavo Bertolino:** M.  
**Renato Filippelli:** mas aí é a caixinha da eh bem baixo nível,  
**Renan Santos:** discussão,  
**Renato Filippelli:** né? a gente tá indo,  
   
 

### 01:17:48

   
**Renan Santos:** tá?  
**Renato Filippelli:** acho que deu para ter um contexto do como que a gente vai rodar cada step aqui. Acho que foi muito bom a nossa conversa.  
**Renan Santos:** Boa. Mas eu não acho ruim chegar nesse nível mesmo, tá? Acho que tá certo assim ter essa provocação de porque aqui a gente tá simplificando muito no sentido de que ah,  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Renan Santos:** eu vou simplesmente chamar política com lapid e isso vai resolver. Talvez não, talvez a gente tenha que fazer várias outras coisas. Tem vários outros sistemas, várias outras dependências, que é o que tem hoje, tá? Hoje tem a canção do Bassen também, que se não me engano, tá no segreg ou não ser necessário  
**Marcelo Rodrigues (Marcelinho):** Não, não deveria,  
**Gustavo Bertolino:** Угу.  
**Renan Santos:** para isso.  
**Marcelo Rodrigues (Marcelinho):** não deveria. O agregate deve  
**Renan Santos:** Por isso que eu falo o o ideal,  
**Marcelo Rodrigues (Marcelinho):** morrer.  
**Renan Santos:** visão de praia, não existe agregate. Eu tenho só um láped, passo para motor e resolve.  
**Aurelio Saraiva:** Ja.  
**Renan Santos:** Talvez a  
**Marcelo Rodrigues (Marcelinho):** Não, mas é mas é que hoje acho que é quase certeza, tá, Renan?  
   
 

### 01:18:32

   
**Marcelo Rodrigues (Marcelinho):** O agregate hoje ele só usa porque tá duplicado e são 40 regras,  
**Renan Santos:** gente  
**Marcelo Rodrigues (Marcelinho):** a gente nunca parou para revisar. O pessoal já falou lá em motores que eles têm condições de aprovar o crédito sem precisar desse monte de dado adicional, até porque eles já tem drivers, entendeu?  
**Renan Santos:** tá então fechou aí só para Opa,  
**Marcelo Rodrigues (Marcelinho):** Agora não é,  
**Renan Santos:** desculpa,  
**Marcelo Rodrigues (Marcelinho):** acho que um ponto interessante foi esse daí. A gente só toma cuidado com a granularidade, de repente da gente criar dois steps, né? Ah, é rodar calculadora e crédito, sabe? Pra gente ter essa flexibilidade de de talvez disso, eu calcular antes e depois rodar análise de crédito ou análise de crédito antes e depois calcular. Enfim, é que na verdade não sei também se isso vai fazer muito sentido, porque vai depender eh da regra de negócio. Uma aprovação de crédito depende dos dados, dos valores que estão entrando. Se depender, a gente vai ter que fazer antes o cálculo,  
**Renan Santos:** M.  
**Marcelo Rodrigues (Marcelinho):** entendeu? Por mais que tenha todo esse workflow, tem essas coisas de pricing, se a gente tiver pelo menos uma regra que fale, tipo, dependendo do preço, é porque, por exemplo, um valor eh pode tomar como base, é bem, enfim,  
   
 

### 01:19:36

   
**Marcelo Rodrigues (Marcelinho):** isso se expande muitas caixinhas, né? Mas entendeu?  
**Renato Filippelli:** É que eu não vou conseguir nada. A garantia é o salário da pessoa, a margem que ele tem ali, né? Então, querendo ou não, é meio que dessa forma. Aqui eu entendo que no caso de autoecity seria o valor do veículo,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Renato Filippelli:** veja da  
**Marcelo Rodrigues (Marcelinho):** mas tem o valor considerado também. Eu acho que tipo,  
**Renato Filippelli:** margem.  
**Marcelo Rodrigues (Marcelinho):** ah, o valor aprovado, qual o valor aprovado? Eh, tipo, qual o limite da pessoa? Se tiver um limite muito alto, eu entro numa regra X que não pode aprovar desse jeito. Provar diferente. Ah, não, tem que cair na mesa de crédito porque GR zone porque, p\*\*\*, muito arriscado, entendeu? Então tem tem essa avaliação, eu acho. Mas a gente precisa entender realmente se é assim que a gente vai colocar ou se a gente vai ser 100% ou se essa regra é só por causa da questão de automatização que o time de crédito tem receio e eles botam manual para não ter problema, entendeu?  
   
 

### 01:20:23

   
**Marcelo Rodrigues (Marcelinho):** Por limites de drivers que tem lá dentro da política. Acho que a gente tem que ter essa conversa com motores, inclusive, tá? Na verdade, não motores, mas tipo o time que dita as regras, sabe? O de política, o time de política de crédito, eu acho, para entender até onde a gente pode ir, sabe, nesse patamar, se a gente vai precisar desses dados como entrada para fazer análise de crédito ou não, que a gente consegue simplificar, porque motores só faz parametriização, tá? E acho que ele não vai entrar no detalhe, no detalhe como que rola. A política de crédito é o que manda. Então, um time especializado nisso, né?  
**Gustavo Bertolino:** É o time de estratégia de crédito mesmo, né? você tá falando que é o Rafa ali,  
**Marcelo Rodrigues (Marcelinho):** Isso  
**Gustavo Bertolino:** que é o pessoal que modela realmente os o que vai rodar ou não em crédito.  
**Marcelo Rodrigues (Marcelinho):** é isso.  
**Aurelio Saraiva:** Угу.  
**Marcelo Rodrigues (Marcelinho):** É, eu chamo de política de crédito porque eu não sei exatamente o nome ali, como é que eles estão divididos, que às vezes se organizam, né?  
   
 

### 01:21:16

   
**Marcelo Rodrigues (Marcelinho):** Mas é um time de modelagem de crédito ali. Esse time de modelagem de crédito precisa ser envolvido nessa conversa. A gente tá falando em mexer inclusive como que a gente tá alterando as coisas, entendeu? A gente pode esbarrar em alguma regra que a gente não conhece dentro do crio.  
**Renan Santos:** Boa. Vou marcar uma próxima, então. Eh, aí talvez, aliás, antes disso, tá? Eh, amanhã, sexta-feira, normalmente um dia que a gente não faz reuniões. Não sei como que é pra galera aí, Renato, eh, Mateus, Aurélio, quem não é de autoact. Aí a gente costuma evitar reuniões na sexta-feira. Eh, mas eu marcaria mais uma dessa, tá? na sexta ali, tento pegar um horário que caiba. Eu talvez não tenha agenda, mas qualquer coisa vocês puxam aí para discutir. Ah, mas também eu pegaria uma separada, tá? Porque acho que vai ser difícil conseguir agenda com todos daqui, mais a galera de price, mais a galera de de crédito. Aí eu priorizaria aqui também Marcelinho e Renato ali e outras pessoas com opcionais, eh, Aurélio e outras pessoas daqui, só pra gente ter essa conversa com base nesse desenho mesmo, tá?  
   
 

### 01:22:17

   
**Renan Santos:** pegar esse desenho, passar com eles ali e falar tipo, putz, funciona para vocês, motores, funciona, crio receber só um campo, vocês tm driver, dá para fazer time de crédito, pricing, como é que funciona isso? O que que a gente pode usar hoje? Acho que seria uma boa discussão pra gente evoluir aqui e definir um pouquinho melhor responsabilidades, né, de cada de cada serviço. Aí na próxima no nosso fórum daqui, a gente talvez siga pros próximos pras próximas tarefas aqui, né? A gente falou de análise de crédito, vamos para de oferta, entender oferta. E aí acho que entra muita relação com o front end, tá? Como que o front end vai reagir essas essas mudanças da LAP e tudo mais, tá? Se a gente vai criar steps novas. Acho que é um bom ponto de partida, tá?  
**Aurelio Saraiva:** Tá. O, eu acho que uma outra coisa que eu sugiro a gente fazer antes da gente entrar em detalhe aquela tarefa também,  
**Renan Santos:** Você diz  
**Aurelio Saraiva:** né? Eu acho que a gente precisa eh ainda exercitar qual que é o workflow de tarefa completo. Acho que sem se apegar ao detalhe, sabe? sem se apegar o detalhe da tarefa,  
   
 

### 01:23:03

   
**Renan Santos:** de  
**Aurelio Saraiva:** né? Porque senão a gente não enxerga o todo. Aí se a gente não enxerga o todo, eh, a gente não consegue entrar no detalhe da, talvez da tarefa. A gente não vai enxergar, por exemplo, uma tarefa tá tá gigante demais, né? Quando ela deveria estar sendo quebrada, né? Então eu acho que daí eu faria talvez uma exercício pra gente tentar ver essa esse ponto, né? Que que que vai ter de tarefa de usuário, que que vai ter tarefa automatizada, né? Eh, backups a gente não vai ter, né? Vai ser ref direto, né?  
**Renan Santos:** tarefa mais baixo nível, né? Tipo, porque,  
**Aurelio Saraiva:** Mas  
**Renan Santos:** por exemplo, aqui cada tela, vamos dizer assim, é uma tarefa, né? oferta  
**Aurelio Saraiva:** isso para tela uma tarefa até. E aí,  
**Renan Santos:** P.  
**Aurelio Saraiva:** beleza? Eh, entre uma tare entre uma tela e outra, eu ten eu tenho se eu tenho tarefas automatizadas. O que que eu preciso fazer?  
   
 

### 01:24:03

   
**Aurelio Saraiva:** Sabe? Eh, beleza, eu tenho que rodar uma política análise de crédito ou eu tenho que rodar uma política de contrato, não sei, sabe? Eh, talvez isso só ajude a gente a ter uma visão da esteira, a esteira perfeita que a gente quer imaginar, né? E aí a partir disso aí a gente olha, entra no detalhe de tarefa por tarefa,  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
**Aurelio Saraiva:** né?  
**Marcelo Rodrigues (Marcelinho):** Porque tem muita coisa satélite, né? Tem ah, análise de titularidade, tá tudo soltinho ali em várias coisas diferentes. A gente precisa listar isso,  
**Renan Santos:** Boa.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renan Santos:** Beleza. Acho que aí, principalmente pro time de orquestrator, tá, começar a pensar bastante nisso aí de eh quais tarefas a gente tem, sobre tarefa, dependência a gente faz em cada uma. Talvez dá para aproveitar esse desenho aqui. Acho que fica muito amplo, tá? Para incluir aqui nesse molde aqui com telas, talvez um mais simplificado ali só com tarefas, porque isso vai definir acho que o o arquitetura do orquestrador de fato, né? Aí uma versão uma visão simplificada talvez mais nesse molde aqui do que a gente já tem aqui, né?  
   
 

### 01:25:08

   
**Renan Santos:** Quais são paralelas e tudo  
**Aurelio Saraiva:** É, BPN, né? A gente pode tentar desenhar o BPN aí da do fluxo,  
**Renan Santos:** mais.  
**Aurelio Saraiva:** né? Claro, a gente sabe que no dia a dia vai ter refluxo, sabe? Mas o BPM representa bem como que deveria ser o fluxo, sabe?  
**Marcelo Rodrigues (Marcelinho):** Exato.  
**Renan Santos:** Вот.  
**Marcelo Rodrigues (Marcelinho):** E talvez aí já começa porque aí disso daí já sai o esboço de step, né? Que que a gente quer?  
**Gustavo Bertolino:** É, seria pegar essa etapa da análise de crédito e explodi-la. em um fluxograma para deixar bem claro quais são as tarefas ali automatizadas e manuais, certo?  
**Marcelo Rodrigues (Marcelinho):** Não, não crédito,  
**Gustavo Bertolino:** É isso.  
**Marcelo Rodrigues (Marcelinho):** mas da esteira, né?  
**Gustavo Bertolino:** é que a gente táa falando de análise de creche,  
**Renan Santos:** Mas daí todo análise de crédito é uma isso,  
**Gustavo Bertolino:** então fazer para todas as boa  
**Renan Santos:** análise de crédito é uma tarefa a gente listar todas que tem, tipo, ah, eu tenho análise de crédito,  
**Gustavo Bertolino:** Ja.  
**Renan Santos:** oferta como tarefa ali também, que ainda não tá aqui, mas seleção de oferta do cliente, OTP, que entra na sequência e aí vai cada uma tarefa.  
   
 

### 01:26:02

   
**Renan Santos:** Pode ser que tenham coisas que não tem relação com o que o usuário tá fazendo. Daí é o que o Auralho falou, tipo, eh, por exemplo, lá na formalização, na emissão de contrato, a gente tem uma tarefa de, eh, política, política de contrato, que não é uma ação do usuário, mas tá incluso ali também. Acho que começar a ter uma uma lista, uma acho que é o BPN ali que o Maur falou, né? Talvez para começar a clarear isso aí. Talvez amanhã. Não, acho que não vou puxar essa reunião amanhã. fica um pouquinho, acho que um dia aí pra gente fechar o que tem para fechar e começar. Se vocês quiserem se reunir, tá, entre os times ali, acho que fica bem aberto assim para começarem a discutir pontualmente alguma coisa mais estrita de cada time, aí podem me chamar ou chamar o pessoal aí para os steps e tal para ajudar. E enfim, acho que é é isso da a partir de segunda dele, a gente começa a puxar a dele aqui com o grupo de que a gente tem aqui. Ah, e provavelmente algumas reuniões nessa molde aqui da de hoje,  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** tá?  
**Aurelio Saraiva:** eu outra coisa também eu acho que a gente pode puxar talvez para segunda aí, eh, alguns refinamentos técnicos já de fundacionais, sabe?  
   
 

### 01:27:16

   
**Aurelio Saraiva:** Acho que assim, coisas que a gente precisa fazer, que não depende do da gente entrar no detalhe aqui do que tá falando, sabe? Só para todo mundo saber aqui o que a gente precisa fazer, sabe? Porque a gente tem que subir serviço de orquestação, o temporal aí tem que subir o serviço que digo não sabe, eu acho que tem coisas que a gente precisa fazer que são independentes, né? E eu acho que enquanto a gente tá discutindo algumas coisas aqui, né? Eh, nas outras nos outros momentos que a gente não tá aqui parando discutir, a gente tá trabalhando nessas nessas fundações aí, tá? a gente precisa avançar com elas aí porque elas que vão nos travar, porque uma vez que a gente começa a refinar uma tarefa disso aqui, se eu não tiver o fundacional, eu vou ficar preso, né?  
**Renan Santos:** Boa. Beleza. Eh, então, semana que vem eu vou dar um uma organizada nessas agendas, mais discussões aqui de de arquitetura. Vou priorizar reuniões de manhã, tá? para aproveitar o horário do Aurélio ali. Então,  
**Aurelio Saraiva:** Valeu,  
**Renan Santos:** boa boa parte delas eh a gente prefere contar com a presença dele também para para dar esse apoio e no máximo até 2 horas, né, que normalmente a gente marca Jurélio, daí final de tarde provavelmente fica um pouco mais livre aí para acodar mesmo para outras coisas, tá? Fechou? Era isso. Valeu aí. O dia foi cansativo, muita reunião e desculpa alguém falar aí.  
**Mateus Alcova:** Não, fechou. Só isso aí.  
   
 

### A transcrição foi encerrada após 01:28:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr