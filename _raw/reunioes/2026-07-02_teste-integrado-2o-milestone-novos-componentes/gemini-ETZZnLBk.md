# **ð Observações**  

 jul. 2, 2026

## **Teste integrado 2o Milestone - novos componentes**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luiz Morais](mailto:luiz.morais@creditas.com) [Thiago Lobo Da Silva](mailto:thiago.lobo@creditas.com) [Marina Prevot](mailto:marina.prevot@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Vinicius Gomes Felipe](mailto:vinicius.felipe@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [Teste integrado 2o Milestone - novos componentes](https://calendar.google.com/calendar/event?eid=NjRvM2h0NzU2bXV1bWg4OXFpaWVhczFiNGIgdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?usp=drive_web&tab=t.npkf70lzoh92) 

  
  

### **Resumo**

Reunião alinhou testes técnicos, correções de fluxo, e a decisão estratégica de utilizar dados reais em produção.  
  
**Alinhamento de testes técnicos**  
Validou-se a implementação dos novos componentes de backoffice e eventos de monitoramento no ambiente de staging. A equipe confirmou a prontidão para validar as integrações de fluxo e eventos.  
  
**Ajustes de experiência operacional**  
Identificou-se limitações na interface de fornecedores e dificuldades no mapeamento de passos do orquestrador. Foi decidido prosseguir com testes em produção utilizando clientes reais para viabilizar validações eficazes.  
  
**Preparação para produção operacional**  
Confirmou-se o lançamento para o dia 6, priorizando funcionalidades essenciais enquanto demandas de arquitetura e design seguem para avaliações futuras. O foco permanece na estabilidade geral do sistema.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Informar Marina: Comunicar a Marina sobre os novos eventos de criacao de etapas. Explicar quais eventos estarao disponiveis na esteira.
  - \[Mateus Alcova, Gustavo Akira Uekita\] Alinhar padrao load: Padronizar os componentes de carregamento exibidos nas telas. Garantir consistencia visual entre as diferentes etapas da jornada.
  - \[O grupo\] Discutir rotulos: Conversar com a Erica sobre os nomes dos campos de renda e ocupacao. Verificar se os rotulos estao adequados e consistentes com o Figma.
  - \[Ronaldo Dias, Raul Sobota\] Validar ordem validacao: Consultar a Rafa sobre a possibilidade de antecipar a validacao do Pix. Ajustar a sequencia das tarefas para mitigar desistencias na experiencia.
  - \[Renan Santos\] Alinhar fornecedor: Discutir melhorias na experiencia de vistoria com o fornecedor. Solicitar a implementacao de um link de retorno ou callback ao finalizar a tarefa.
  - \[O grupo\] Discutir filtro documentos: Avaliar com design a necessidade de filtrar ou ordenar documentos na tela de vistoria. Decidir se a exibicao de todos os arquivos e necessaria para a tarefa de formalizacao.
  - \[Luiz Morais\] Validar campo nota: Confirmar com Erica se o campo de observacao deve ser opcional no fluxo de aprovacao.
  - \[Mateus Alcova\] Corrigir mapeamento contrato: Investigar e ajustar o mapeamento da etapa atual para geracao de contrato.
  - \[Mateus Alcova\] Merge PR backoffice: Mesclar o pull request referente ao upload de documentos no backoffice.
  - \[O grupo\] Mapear documentos relevantes: Mapear com o time de formalizacao quais documentos devem ser exibidos por tarefa.
  - \[Yasmin Alves\] Ativar jornada cliente: Realizar a ativacao e verificacao das regras de jornada do cliente na ferramenta de customer.
  - \[Ronaldo Dias\] Enviar Query: Disponibilizar a query no canal Slack da tribo para consulta dos membros da equipe.
  - \[Ronaldo Dias\] Atualizar Query: Refazer a query utilizando o arquivo Avro atualizado para garantir que todos os campos novos estejam incluídos.
  - \[Ronaldo Dias\] Discutir Arquitetura de Drivers: Reunir com o Edu e o time de Motores para discutir alternativas na arquitetura de drivers e reduzir dependências externas.
  - \[A equipe\] Criar Roteiro de Testes: Elaborar um roteiro de testes para organizar os fluxos validados, os problemas encontrados e o que ainda precisa de verificação.
  - \[A equipe\] Gravar Testes: Registrar em vídeo os testes de interface realizados para facilitar a análise de detalhes e a identificação de possíveis falhas.
  - \[Vinicius Rodrigues\] Alinhar Política com Risco: Conversar com o setor de risco para definir as diretrizes sobre decisões automáticas e políticas de contrato.

  
  

### **Detalhes**

  - **Testes de novos componentes**: Renan Santos esclareceu a implementação de três novos componentes (vistoria, renda e residência) e novas tarefas de backoffice, destacando que haverá novos eventos "step created" associados a essas etapas. Marina Prevot e Renan Santos discutiram a validação desses eventos no Segment, concluindo que, embora a verificação seja opcional, o debugger permite o monitoramento do histórico, sem a necessidade imediata de intervenção direta da equipe de Marina Prevot.
  - **Configuração de ambiente e acesso**: Tatiana Nogueira e o grupo discutiram a necessidade de acesso ao ambiente de "staging" do Customer.io para a realização dos testes e a verificação dos eventos. Ronaldo Dias pontuou que o Customer possui uma conta própria de staging e que a configuração seria complexa, enquanto Vinicius Rodrigues confirmou ter acesso ao ambiente para apoiar a validação.
  - **Escopo e preocupações do projeto**: Tatiana Nogueira reforçou a importância de validar os novos componentes integrados ao hub, incluindo a régua de comunicação e a parte analítica, expressando preocupação com a integridade da jornada ponta a ponta e o impacto em métricas de mídia. Renan Santos consultou sobre o bypass da biometria para agilizar o fluxo de testes, com Vinicius Rodrigues esclarecendo que o processo é manual, utilizando uma ferramenta desenvolvida por Marcelinho ([00:02:58](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.dgrg5irwj8w7)).
  - **Experiência do fluxo e bypass de OTP**: Gustavo Bertolino e Vinicius Rodrigues esclareceram que o bypass disponível não é na biometria, mas no OTP, utilizando um editor de LAP (L\_A\_P) para manipular os passos e marcar como completados, facilitando os testes end-to-end ([00:04:24](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.3v8yndywtb9a)).
  - **Estados de carregamento e OCR**: Gustavo Akira Uekita explicou que existem estados de carregamento (loading) devido a um processo de OCR futuro, que não é estritamente necessário hoje, mas prepara o terreno para integrações futuras, com Mateus Alcova sugerindo o alinhamento de um padrão de carregamento para toda a experiência ([00:06:36](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.vpnmslddmklw)).
  - **Limites de upload de documentos**: Gustavo Akira Uekita detalhou que é possível enviar até três documentos por upload, totalizando seis no total (três de renda fixa e três de renda variável), enquanto Vinicius Rodrigues confirmou que o comprovante de residência está limitado a apenas um documento ([00:08:29](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.3f2xdc28lcyo)).
  - **Experiência mobile e fluxo de login**: Renan Santos realizou testes via celular para validar o fluxo, observando que o processo de login exige que o usuário, ao trocar de dispositivo, receba um código por e-mail, um comportamento padrão de segurança. Ronaldo Dias ressaltou que esse fluxo de re-login ocorre devido à mudança de dispositivo, sendo inevitável nesse cenário ([00:09:17](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.7gy1yuxypvsh)).
  - **Limitações do Iframe da Autovist**: Renan Santos demonstrou a interface da Autovist, apontando que, por ser um iframe, não possui um botão de conclusão ou redirecionamento nativo, deixando o usuário parado na tela após o envio das fotos. Foi discutida a dificuldade de otimizar essa experiência devido à falta de controle sobre a interface do fornecedor ([00:13:53](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.52q2fw7c86l)).
  - **Melhorias na experiência de vistoria**: Mateus Alcova e Ronaldo Dias sugeriram alternativas para melhorar o feedback ao usuário, como utilizar um mecanismo de "polling" para aguardar a conclusão da vistoria e exibir uma mensagem de processamento em vez de uma tela estática, embora Renan Santos tenha alertado para a dificuldade de comunicação com o fornecedor ([00:16:19](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.szp65scodr0o)).
  - **Fluxo de validação Pix e ordem das etapas**: Ronaldo Dias propôs antecipar a validação do Pix em relação à vistoria para mitigar o risco de desistência do usuário, caso ele encontre dificuldades de retorno na interface da Autovist. Tatiana Nogueira concordou com a lógica de testar essa reordenação, mas sugeriu discutir a modularidade com a equipe de design ([00:21:00](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.guvbnd1dyjz7)).
  - **Geração de tarefas de backoffice**: Renan Santos demonstrou que as tarefas de backoffice (vistoria, renda e residência) são geradas automaticamente. Ele explicou que, no futuro, o fornecedor fará análises automáticas e, caso retorne "greyzone", o sistema gerará a tarefa de backoffice, que deve ser concluída manualmente pela equipe de formalização ([00:24:15](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.yfbj4sum9paw)).
  - **Limitações do laudo da Autovist**: Renan Santos explicou que não é possível automatizar a anexação do laudo da Autovist porque a API gera um arquivo HTML dinâmico que não carrega as imagens corretamente em formatos estáticos, obrigando a equipe a baixar e subir o arquivo manualmente na tarefa ([00:26:31](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.eon3po3tp8cb)).
  - **Gestão e filtragem de documentos**: Renato Filippelli e Mateus Alcova discutiram a necessidade de filtrar os documentos exibidos na aba de documentos, para mostrar apenas os relacionados à etapa atual (vistoria), evitando a exibição de toda a proposta. Foi decidido que esse ponto precisa ser mapeado e discutido com o design ([00:29:41](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.f2ccvbl6p1y8)).
  - **Definições de pendenciar e reprovar**: Renan Santos esclareceu a diferença de status nas tarefas de formalização: "pendenciar" gera um refluxo para o usuário corrigir algo, enquanto "reprovar" encerra a proposta (LAP) sem gerar refluxo ([00:32:30](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.pbodshqhl5wg)).
  - **Erros na validação de campos**: Renan Santos encontrou dificuldades ao aprovar tarefas, constatando que campos de nota estavam marcados como obrigatórios indevidamente no ambiente de teste. Luiz Morais e Gustavo Bertolino confirmaram que a obrigatoriedade da nota é um comportamento que precisa ser revisado com a equipe de design ([00:36:00](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.5cmuikt9s3xa)).
  - **Fluxo de contrato e orquestração**: Após a conclusão das tarefas de backoffice, o orquestrador inicia a etapa de formalização, análise de crédito e, por fim, a geração do contrato. Renan Santos notou que o usuário é redirecionado corretamente, mas há bugs no status exibido na tela, como a mensagem de "processando dados" incorreta ([00:40:35](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.qwswq8wfjy71)) ([00:42:37](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.iskojhw2s6nd)).
  - **Investigação de bugs no mapeamento de passos**: Mateus Alcova e Renan Santos investigaram um erro onde o sistema não avançava corretamente para o contrato. Foi identificado que a inclusão dos passos automáticos causou um problema de mapeamento no orquestrador, e Mateus Alcova iniciou ajustes na lista de passos ([00:43:41](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.p1hv3a73qq5n)) ([00:47:09](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.xe6jwuh2dr2x)).
  - **Sequenciamento de eventos no Customer.io**: Yasmin Alves e Vinicius Rodrigues discutiram a ordem de chegada dos eventos no Customer.io. Renan Santos esclareceu que os eventos são sequenciais, e a notificação ao usuário deve respeitar a conclusão individual de cada tarefa de backoffice, evitando que o usuário receba múltiplas mensagens simultaneamente caso as tarefas sejam finalizadas em sequência ([00:52:25](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.gox3mlx313tt)).
  - **Validação de Eventos de Inspeção**: Vinicius Rodrigues e Renan Santos confirmaram que os eventos de "pending inspection" e "completed" estão sendo processados corretamente, observando apenas um erro na ordem de exibição no visualizador, mas garantindo que a ordem cronológica dos eventos está correta. Não foram identificadas mudanças necessárias no ambiente custom, e o grupo concluiu que o sistema está operante ([00:55:09](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.bpynyf3g9cx7)).
  - **Cronograma de Produção**: A expectativa para a entrada em produção é o dia 6 (segunda-feira da semana seguinte). Embora a liberação exata para o cliente final ainda dependa de definições sobre o controle de volume e a aplicação parcial das flags, o sistema deve estar funcional nessa data ([00:56:42](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.1m1npwcti4ls)).
  - **Estratégia de Testes em Produção**: O grupo discutiu a viabilidade de realizar testes em produção com clientes reais, dado que o orquestrador opera de forma binária (ligado ou desligado), impossibilitando testes parciais. Renan Santos ponderou que, como as restrições atuais filtram muitos leads, o aumento do volume de leads processados permitirá uma validação mais rápida e eficiente, sendo decidido seguir com o uso de dados de clientes reais ([00:57:44](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.2ct6yh6r76cx)).
  - **Status do Backoffice e Ajustes Pendentes**: Luiz Morais confirmou que os ajustes de renda e residência estão disponíveis no ambiente de stage ([00:58:49](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.j6cxsl33ia1q)). Foi identificado um ajuste necessário nas notas dos protótipos, que não marcavam campos como obrigatórios, e Luiz Morais validará essa questão com o time de produto ([00:59:34](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.p1ywj2pag9pe)). Mateus Alcova informou que o upload de documentos no backoffice depende apenas da integração de sua solicitação de alteração (pull request) ([01:00:27](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.8b798euoecn)).
  - **Controle de Volume na Formalização**: Renan Santos expressou preocupação sobre a capacidade operacional da equipe de formalização diante do aumento esperado no volume de leads, caso todas as tarefas avancem na esteira ([01:00:27](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.8b798euoecn)). Eduardo Maçan argumentou que essa transição é um desafio necessário para a evolução do produto e que a equipe deve monitorar o feedback real após a liberação, em vez de se limitar por receio preventivo ([01:01:28](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.4mwwcw9hbvj7)).
  - **Acompanhamento de Métricas e Conversão**: Renato Filippelli questionou a disponibilidade de ferramentas de analytics em tempo real para monitorar o funil de conversão após a liberação. Ronaldo Dias esclareceu que não há uma plataforma de tempo real, mas que os dados podem ser extraídos com um atraso de cerca de 15 minutos via base de eventos, reforçando que ferramentas como o Mixpanel são utilizadas para a experiência de front-end, enquanto dados de negócio dependem de registros em base ([01:03:42](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.ljk9spnqr0ci)) ([01:06:47](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.g3mazkvrbw0t)).
  - **Organização dos Testes**: O time decidiu não realizar reuniões de teste com todo o grupo, optando por testes isolados e alinhamentos focados. Mateus Alcova confirmou a atualização do teste ponta a ponta (end-to-end) para incluir os novos componentes ([01:09:18](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.n7dyynyfvjtg)). Ficou definido que cada participante deve gravar a tela durante as validações para identificar detalhes que possam passar despercebidos ([01:10:24](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.38e435avttz)).
  - **Melhorias no Backoffice**: Ronaldo Dias pontuou que algumas tarefas antigas possuem nomes amigáveis, enquanto as novas utilizam o nome específico do passo, sugerindo uma padronização futura. O time concordou que essa melhoria não é prioritária para o dia 6, mas deve ser mapeada para implementação posterior, conforme a priorização das entregas ([01:11:32](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.yaorfdjoap0i)).
  - **Estratégia de Rejeição e Política de Contrato**: Vinicius Rodrigues trouxe uma demanda da equipe de risco para evitar a rejeição imediata de leads durante etapas intermediárias, propondo que a decisão final ocorra apenas na política de contrato ([01:12:18](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.ckc3l16g49mm)). O grupo concordou que essa mudança não é um bloqueador para a entrega de segunda-feira, podendo ser implementada posteriormente, dado que a correlação de tempo entre o backoffice e a política de contrato não é imediata ([01:13:41](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.h8c3n5plsr9p)).
  - **Dependência de Arquitetura e Drivers**: Ronaldo Dias levantou preocupações sobre a dependência da TransUnion para ajustes de drivers, o que gera gargalos de até duas semanas para mudanças simples ([01:16:45](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.du243r7cr8tk)). O grupo discutiu a necessidade de reduzir essa dependência, seja por meio de drivers mais genéricos ou mudanças na arquitetura, visando aumentar a agilidade das entregas ([01:17:53](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.daes7shl4id2)) ([01:20:04](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.c5meqvp2pz41)).
  - **Integração com Política de Contrato**: O grupo discutiu se a política de contrato deve receber resultados de tarefas do backoffice ([01:23:08](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.qyj8uok80vz7)). Ficou esclarecido por Gustavo Akira Uekita que, embora exista integração com a política de documentos de renda e residência, não há disponibilização de resultados de decisões do backoffice via driver ([01:24:12](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.yj4a3rnr79z1)). Renan Santos concluiu que, embora desejável, essa integração não é obrigatória para o dia 6, e o time buscará alinhar com a equipe de risco a melhor abordagem para o futuro ([01:25:53](https://docs.google.com/document/d/1DkO3REAahTZSeQBpUZUTn61FQJs0-lQPwprETZZnLBk/edit?ouid=108913238464406425154#heading=h.qwgarqx7b9zd)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Urfz7iylDXFxPQmHHG3mDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 2, 2026

## **Teste integrado 2o Milestone - novos componentes - Transcrição**

### **00:00:22**

  

**Eduardo Maçan:** Bom dia, minha gente.

**Tatiana Nogueira:** Bom dia.

**Ronaldo Dias:** Bom dia,

**Renan Santos:** Yeah.

**Ronaldo Dias:** Ja.

**Vinicius Rodrigues:** Bzie.

**Mateus Alcova:** Bom dia,

**Gustavo Bertolino:** Bom dia, No.

**Mateus Alcova:** Ja.

**Tatiana Nogueira:** Vamos esperar mais dois minutinhos. Não sei se tem já todos os representantes aqui. Acho que deve faltar algumas pessoas ainda,

**Renan Santos:** Sì.

**Tatiana Nogueira:** né? Eh, mas acho que a gente já pode tentar ir combinando como vocês querem testar, querem fazer igual ontem. Pode ser, Renan.

**Renan Santos:** Pode

**Tatiana Nogueira:** Você como tá?

**Renan Santos:** ser.

**Tatiana Nogueira:** Eh, se quiser já ir ajeitando aí. Eh, daí chamei a Yasmin também as pra gente testar. Daí, Renan, para testar a régua de comunicação, precisa fazer algum ajuste agora já? Porque eu lembro que ela criou as comunicações.

  
  

### **00:01:10**

  

**Tatiana Nogueira:** Até confirmei ontem com ela, mas não.

**Ronaldo Dias:** O customer é,

**Renan Santos:** PlayStation não pega.

**Ronaldo Dias:** o customer tem uma conta própria de stage, provavelmente não tá configurado lá, Tat.

**Tatiana Nogueira:** E dá para configurar, né?

**Ronaldo Dias:** Ah, eu acho que aí é muito trabalho, acho.

**Tatiana Nogueira:** É,

**Ronaldo Dias:** Replica todo,

**Tatiana Nogueira:** não vale a pena.

**Ronaldo Dias:** acho que não vale a pena,

**Tatiana Nogueira:** Tá bom. Tá bom.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** Mas aí vale só a gente pontuar, então, quais comunicações eh deveriam ter em cada momento paraa Yasmin eh entender ali e aí depois a gente em

**Ronaldo Dias:** É, e você tem acesso ao customer de

**Tatiana Nogueira:** testa.

**Ronaldo Dias:** stage,

**Yasmin Alves:** Eu já pedi, mas não me

**Ronaldo Dias:** tá?

**Yasmin Alves:** deram.

**Ronaldo Dias:** Porque senão era, dava para você ver pelo menos como os eventos estavam chegando lá,

**Tatiana Nogueira:** Eu

**Ronaldo Dias:** tá?

**Yasmin Alves:** Uhum. Mas se alguém quiser compartilhar a tela e tiver acesso, eu consigo ver por aqui também.

**Ronaldo Dias:** Alguém tem acesso aqui, gente? Eu também não.

**Tatiana Nogueira:** lembro que alguém tinha da última vez no a Marcelinha.

**Ronaldo Dias:** Eu também não tenho o de produção.

**Renan Santos:** Marcelinho

**Ronaldo Dias:** Eu tenho.

**Tatiana Nogueira:** Putz.

  
  

### **00:02:05**

  

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Ô Raul,

**Renan Santos:** lá.

**Tatiana Nogueira:** você tem acesso ao customer de staging?

**Ronaldo Dias:** putz.

**Vinicius Rodrigues:** Eu tenho.

**Tatiana Nogueira:** Customer eu? Ah, dale, Vini.

**Ronaldo Dias:** Ah,

**Raul Sobota:** Faz tempo que eu não vejo,

**Tatiana Nogueira:** Valeu.

**Raul Sobota:** Tati. Posso dar uma olhada?

**Tatiana Nogueira:** O Vini falou que tem aqui.

**Ronaldo Dias:** o V tem V tem.

**Tatiana Nogueira:** Obrigada. Então a gente faz isso. A gente vale dos eventos e deixa eu ver se mais alguém aceitou o

**Renan Santos:** A Marina,

**Tatiana Nogueira:** invite.

**Renan Santos:** ela chegou a entrar aí, mas ela falou que se se pudesse ser opcional, ela ia fazer as coisas e a gente chama ela se precisarem.

**Tatiana Nogueira:** Mas aí ela não é legal ela ver os eventos.

**Renan Santos:** A gente até entendeu ali que na prática não, eu consigo ver aqui o que chega no segment,

**Tatiana Nogueira:** É,

**Renan Santos:** se a gente quiser olhar o do segment e o é e os outros lá não tem muito segredo porque

**Tatiana Nogueira:** e repassa para

**Renan Santos:** o evento é o mesmo, n step created ali, ão eventos das novas etapas,

**Tatiana Nogueira:** tá, mas acho importante repassar para ela,

**Renan Santos:** acho que eles eles nem usam muito.

  
  

### **00:02:58**

  

**Tatiana Nogueira:** então, tipo anotar aqui, vai gravar, né?

**Renan Santos:** Sim,

**Tatiana Nogueira:** A gente só repassar para ela, ó,

**Renan Santos:** sim.

**Tatiana Nogueira:** é isso que vai ter, beleza, né? Porque assim, eu tenho algumas preocupações, tem a preocupação da jornada ponta a ponta, obviamente, dela funcionar. E aí, só reforçando aqui pro pessoal que são os novos componentes que a gente tá trazendo de renda, comprovação de renda, residência e vistoria, né? Então acho que são esses principais pra gente validar aqui agora. Eh, e já integrado a hub, né, que foi uma entrega aqui do time de orquestração também, a parte de de acompanhamento do status, eh, régua de comunicação, a gente, né, vê se os eventos estão certinhos e a parte de dados também acho que é uma preocupação, né, de não impactar mídia. Eu coloquei até o Zé aqui,

**Renan Santos:** Вот

**Tatiana Nogueira:** mas acho que ele não conseguiu para depois em analíticas a gente vê ali se vai conseguir ter os dados para acompanhar também. Acho que essas são minhas maiores preocupações, mas beleza, bora lá. Acho que já temos um grupo aqui que dá pra gente testar.

**Renan Santos:** A gente, vocês tinham comentado antes da bypass na na biometria, esse bypass é manual ou era para ter uma regra e tal para pra gente poder pular a biometria aqui só para agilizar o teste cometri que leva mais tempo.

  
  

### **00:04:24**

  

**Vinicius Rodrigues:** É manual usando aquela ferramentinha que o Marcelinho construiu.

**Gustavo Bertolino:** É, mas não é o bypass em biometria,

**Mateus Alcova:** M.

**Gustavo Bertolino:** é o bypass no no OTP.

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** O você fala do LAP, do editor de LAP ou do Skill, porque são são duas coisas.

**Renan Santos:** M.

**Gustavo Bertolino:** Ele criou o editor de lápis pra gente criar a lap e ver o status ali.

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** Ele criou uma skill também que faz o end to end ali por pela C,

**Ronaldo Dias:** Não,

**Gustavo Bertolino:** pelo C.

**Vinicius Rodrigues:** Ah,

**Ronaldo Dias:** não.

**Vinicius Rodrigues:** sim.

**Mateus Alcova:** Eh Ne.

**Ronaldo Dias:** Esse é o visual mesmo. É aquele que você manipula os steps. É só dar como step

**Vinicius Rodrigues:** Isso.

**Renan Santos:** Tá boa.

**Ronaldo Dias:** completed.

**Gustavo Bertolino:** Então é itoritor

**Renan Santos:** Se quiser já se quiserem já marcar como de pressi aqui,

**Vinicius Rodrigues:** Да.

**Renan Santos:** podem marcar.

**Ronaldo Dias:** Mandou a

**Renan Santos:** Mandei a lá para último,

**Ronaldo Dias:** lap.

**Renan Santos:** pra último

**Gustavo Bertolino:** M.

**Mateus Alcova:** Ô Renan, eu atualizei o ended também.

**Renan Santos:** link,

**Mateus Alcova:** Se você quiser, dá para criar um lead até onde você quiser e aí eu te passo o acesso para ele.

  
  

### **00:05:16**

  

**Renan Santos:** mas aí eu não tenho. Bom, dá para colocar o telefone pelo menos lá nele

**Mateus Alcova:** Ah, por que você gostaria de colocar o telefone,

**Renan Santos:** porque para ver o receber o contrato

**Mateus Alcova:** receber alguma coisa?

**Gustavo Bertolino:** recebeu contrato,

**Renan Santos:** SMS.

**Mateus Alcova:** Ah, tá,

**Gustavo Bertolino:** né?

**Mateus Alcova:** entendi. Não, não daria local. D só só você me passar o seu telefone, daí eu coloco ali.

**Renan Santos:** Mas acho que o mais o mais chato aqui é a bimetria mesmo.

**Gustavo Bertolino:** Eu

**Renan Santos:** Eh, pulando ela já tá

**Ronaldo Dias:** Alguém tá com o visualizador de lápis rodando aí?

**Renan Santos:** tranquilo.

**Ronaldo Dias:** De boa,

**Gustavo Bertolino:** tenho uma instância rodando aqui na minha

**Ronaldo Dias:** boa.

**Vinicius Rodrigues:** Ah, já foi aqui.

**Gustavo Bertolino:** máquina.

**Vinicius Rodrigues:** Tá a láp do Renan biometria. Deu,

**Renan Santos:** Beleza,

**Vinicius Rodrigues:** deu pés.

**Renan Santos:** vamos ver o que ele vai fazer aqui. Boa, já funcionou, pulou direto paraas adicionais. Então, primeiro, primeira tela nova aqui comprovante residência depois do adicionais Mais modal aqui funcionando também.

  
  

### **00:06:36**

  

**Renan Santos:** Conseguirar aquela tela que apareceu no load ali apareceu

**Mateus Alcova:** Sim, é o load.

**Renan Santos:** rápido.

**Mateus Alcova:** Eu acho que eu vou aliar com Akira pra gente ter o mesmo padrão de load ali, cara.

**Renan Santos:** O load no botão, né? Esse cenário não era bom,

**Mateus Alcova:** Fel.

**Renan Santos:** né? Aquele loadzinho que o botão fica com load igual a gente tem no Pix lá, sabe?

**Mateus Alcova:** Sim, mas será que ele fez algum pulling aí? Por isso que ele precisou da tela. Eu não entendo a regra de negócio do componente.

**Gustavo Akira Uekita:** Ah, sim. É que seguinte, a gente tem dois passos para tem o primeiro passo que é enviar o documento, né, que é a primeira tela lá de de upload. E a gente tem o segundo que a gente vai ter posteriormente que é a parte do OCR. Eh, esse segundo puding existe só por causa que vai ter o CR futuro, mas não necessariamente hoje ele é necessário que ela tem um.

**Renan Santos:** Ah, beleza.

**Gustavo Akira Uekita:** Então é só uma preparação pro

**Renan Santos:** Fechou.

**Gustavo Akira Uekita:** futuro.

**Renan Santos:** Imagino que o mesmo vai acontecer aqui também com o ler

  
  

### **00:07:35**

  

**Gustavo Akira Uekita:** Exato. É, é o mesmo

**Renan Santos:** perdão.

**Mateus Alcova:** O que dá para fazer é Kirá, a gente já tem um um componente de pulling,

**Gustavo Akira Uekita:** processo.

**Mateus Alcova:** sabe?

**Renan Santos:** Beleza.

**Mateus Alcova:** Eh, daria para também trazer ele, sabe? Mas a gente vai ter uma reunião depois também sobre os loads da experiência inteira aí. Chalinha. Isso.

**Renan Santos:** Beleza.

**Gustavo Akira Uekita:** Beleza?

**Renan Santos:** Tudo funcionando aqui também.

**Mateus Alcova:** Ah, o quero comprovar renda extra. Seria o tipo ou não quero. Qual a diferença

**Gustavo Akira Uekita:** Ah, seguinte,

**Mateus Alcova:** ali?

**Gustavo Akira Uekita:** a gente tem dois tipos de renda, né? Tem a renda fixa e a renda variável do cliente, né? Ah, quando ele coloca que eu quero comprovar uma renda extra,

**Mateus Alcova:** Aham.

**Gustavo Akira Uekita:** ele aparece o segundo que vai caracterizar todos os tipos que ele colocar ali dentro como renda variável, né?

**Mateus Alcova:** Ah, legal.

**Ronaldo Dias:** Eu acabei reparando,

**Mateus Alcova:** Boa.

**Ronaldo Dias:** a gente ajustou o título ou o título tava ainda lá como assalariado?

  
  

### **00:08:29**

  

**Renan Santos:** Ainda

**Gustavo Akira Uekita:** Ah, o título tá com assalariado ainda porque o Figma tá

**Ronaldo Dias:** Tá, tá.

**Renan Santos:** tá

**Gustavo Akira Uekita:** assim.

**Ronaldo Dias:** Acho que a gente tem que conversar com a Érica nesse caso, né? Tá, porque ficou um pouco estranho.

**Gustavo Akira Uekita:** Isso. Mas tá de Mas o Figma, mas tá de acordo com o Figma lá todos os títulos.

**Ronaldo Dias:** О.

**Renan Santos:** beleza? Eh, uma dúvida ali, o na no caso do renda, o cliente consegue colocar mais de um documento ou é só um também para cada um dos inputs

**Gustavo Akira Uekita:** Ah,

**Renan Santos:** ali?

**Gustavo Akira Uekita:** você consegue colocar até três, até três documentos por upload.

**Renan Santos:** Ah,

**Gustavo Akira Uekita:** Então,

**Renan Santos:** beleza.

**Gustavo Akira Uekita:** no são seis no total, três de renda fixa, né? E três de renda variável.

**Renan Santos:** Bom, eu vou testar isso num próximo

**Vinicius Rodrigues:** E aí, Gustavo? Pro de residência,

**Renan Santos:** teste.

**Vinicius Rodrigues:** a gente havia combinado que era apenas um documento, né? Já limitou.

**Gustavo Akira Uekita:** Isso Ja.

**Renan Santos:** Então vamos seguir aqui. Análise de garantia.

  
  

### **00:09:17**

  

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Confirme está apto para ser garantido empréstimo. Escolha local aberto nadação. Três fotos. Tudo certinho? Aqui a gente vai ter esquema do carcode que eu vou ter aquele trabalhinho para fazer, mas agora já tô mais melhor preparado aqui.

**Mateus Alcova:** Pô, mas deu bom até então, né, Renan? Não ficou dando aqueles bugs.

**Renan Santos:** Não, cara, não ficou com os loads, não ficou nenhum bug da tela não carregar.

**Mateus Alcova:** Perfeito.

**Renan Santos:** Precisei fazero um refresh ainda, tá? Eh, happy

**Mateus Alcova:** Tranquilo.

**Renan Santos:** Só um pouquinho que eu tô fazendo no celular agora aqui para logar um pouquinho mais manual. Só um ponto aqui. Isso que eu tô fazendo agora, o usuário vai ter que fazer também, tá? Eh, eu faço um pouco mais devagar porque meu e-mail aqui é um e-mail que a gente gera na hora. Tem que ficar olhando ele para colocar o usuário talvez vai mais rápido, já tem um e-mail meio salvo ali, mas ele tem que fazer o login, eh, digitar o e-mail lá. Depois digitar o e-mail, ele vai receber um código no e-mail para poder validar o login dele de novo, mesmo que ele já tenha feito no ali o a validação, tá?

  
  

### **00:11:27**

  

**Renan Santos:** Eu corro o risco de ter escrito errado

**Ronaldo Dias:** Esse processo acontece porque ele precisa relogar, tá? Como ele tá trocando de dispositivo, a sessão não vai de um dispositivo pro outro. Eh, esse fluxo vai existir quando o usuário tiver fazendo via desktop, né? Se ele tiver no mobile, aí ele já segue no mesmo dispositivo dele. Que seria pouco prático,

**Renan Santos:** Fo.

**Ronaldo Dias:** o Renan, pegar o notebook e ir lá fazer uma vistoria do canal. A garagem.

**Mateus Alcova:** Faltou um iPad aí,

**Renan Santos:** Boa.

**Mateus Alcova:** um

**Renan Santos:** Eh, mas dá para fazer um teste full celular depois também participando da tela.

**Mateus Alcova:** tablet.

**Ronaldo Dias:** О.

**Renan Santos:** A gente pode fazer. Mas vocês estão ah, vocês estão ouvindo a tela e eu não tô. Agora eu loguei primeiro aqui para testar. Ó, como eu já tô logado, que eu fiz login antes, quando eu peguei o Qcode aqui, ele já caiu direto na tela da vistoria. Tira acessório site. Compartilhe dessa vez eu vou tentar. Eu consigo entrar no meet no celular e compartilhar a tela, né?

**Mateus Alcova:** consegue. Só só desativa o som,

**Ronaldo Dias:** Sim,

  
  

### **00:12:54**

  

**Mateus Alcova:** tá? senão vai dar.

**Renan Santos:** Tá.

**Ronaldo Dias:** microfonia.

**Renan Santos:** Deixa eu tirar o meu som daqui então.

**Henrique Luiz Sousa:** Acho que quando você vai entrar,

**Mateus Alcova:** É,

**Henrique Luiz Sousa:** você tem uma opção para acho que é compen alguma coisa que você já entra só compartilhando a tela com ele.

**Renan Santos:** Espero

**Mateus Alcova:** na boa, na minha época não tinha isso aí não. Falei,

**Renan Santos:** é vou vou entrar aqui mutado. Vamos ver. Acho que não vai pegar o áudio do celular daí participar por aqui também. Beleza. Ah, eu me escuto. Deixa eu baixar o volume aqui. Deixa eu devoluir mais. Agora me pegou. Como é que eu sortei a tela aqui? Ã, de configurações, ferramentas,

**Henrique Luiz Sousa:** Ô, ô, Renan,

**Renan Santos:** gravar.

**Henrique Luiz Sousa:** se você sair e voltar de novo, ele tem um usar modo compenion que ele já entra compartilhando a tela.

**Renan Santos:** Então,

**Henrique Luiz Sousa:** Cara,

**Renan Santos:** não, não vi isso, cara. Será que é coisa de iPhone aí? Eu tô usando Ah, boa.

  
  

### **00:13:53**

  

**Renan Santos:** Achei escondidinho aqui embaixo,

**Henrique Luiz Sousa:** achou isso?

**Renan Santos:** né? compartilhar telação próxima continua gravação 35 aí.

**Ronaldo Dias:** Foi

**Renan Santos:** Então aqui a é a nossa tela, tá? Dá para ver rota? Dá para ver rota aqui, ó. Tando app stage entre eh a nossa tela com iframe da autovist aqui, tá? A gente consegue acessar o efeit da nossa tela aqui. Ah, vou começar. Essa aqui é a experiência do fornecedor, tá? A gente não tem muito acesso a nada do que tem aqui em relação à parte visual, tá? Mas ela é um, eu tenho um nome que o pessoal chama que eu esqueci lá. Ela é uma tela específica para acreditos. Eles têm lá eles rumo a cor. Essa cor verde aqui é personalizada acredito. Então soua um pouquinho como se fosse uma coisa mais interna. Eh, aqui então eu posso escolher a foto. Será? Aí eu tenho foto traseira com placa lateral do passageiro. Alguém tinha feito uma pergunta ontem para testar. Ah, mas acho que era antes, né? Era de se eu não desse acesso, né?

  
  

### **00:15:13**

  

**Renan Santos:** Agora eu já dei o acesso aqui. Eu não vou conseguir voltar, mas a gente pode testar depois. Ah, boa. Deixa eu até voltar aqui. Deixa eu cancelar a foto. Tem esse problema aqui, tá? Eh, acho que vale a gente conversar com eles lá, porque eu achei que percebi bem que é stage, mas ontem também tava com esse erro aqui da imagem não tá aparecendo. Teria que testar em algum introdução lá para ver se pode tá acontecendo a produção também, tá? Essa imagem do passo três aqui, eu achei que era um problema de ontem, mas hoje deu de novo. OK. Aqui fechou. A gente vai finalizar, tá? Subir as três fotos. São três fotos só. a gente finaliza, ele vai pedir aqui um satisfação e aí a gente conclui, tá? Eh, como essa tela da Autovist foi feita para ser acessada via link, a ele não tem um botão de concluir nem nada aqui, tipo, o usuário termina aqui e fica parado nessa tela, tá? E hoje é o que a gente consegue fazer com esse modelo de iframe, assim, a gente não tem como eh otimizar muito essa experiência. Pode falar,

  
  

### **00:16:19**

  

**Mateus Alcova:** Eh,

**Renan Santos:** mas não,

**Mateus Alcova:** tem um acesso ali, ó, acreditos.com. É um link. Eh,

**Renan Santos:** mas ele não é clicável, cara.

**Mateus Alcova:** não é clicável.

**Renan Santos:** Não,

**Mateus Alcova:** Caraca,

**Renan Santos:** é só um texto.

**Mateus Alcova:** eles colocaram uma cor aí.

**Renan Santos:** E mesmo que fosse, seria ruim, tá?

**Mateus Alcova:** f\*\*\*.

**Renan Santos:** Porque se o cara for pro site da Creditas, é pior ainda, que ele sai da experiência e vai para fora.

**Mateus Alcova:** Não, mas se é um se é um link, a gente poderia passar um link para ele, sabe?

**Renan Santos:** Cara,

**Mateus Alcova:** Tipo,

**Renan Santos:** tem assim, eu lembro, eu eu eu posso tá muito louco, tá? Mas eu lembro da gente ter feito isso uma vez, de a gente gerar um parâmetro de URL da vistoria que era tipo um linkback, alguma coisa assim, ou a gente solicitou no mínimo para eles para ter algo do tipo e que como era uma RL, ele saía da nossa aplicação, ia para lá. A ideia era que quando finalizasse eles fizeram fizessem um redirect de volta para o RL que a gente passa no parâmetro.

  
  

### **00:17:03**

  

**Renan Santos:** Só que eu não achei nenhum histórico, cara. Eu acho que a gente só pensou nisso, talvez não tenha feito, tá? Mas seria uma opção

**Mateus Alcova:** Sim. Uma coisa legal, cara, é,

**Renan Santos:** ali.

**Mateus Alcova:** talvez é uma regra de negócio nossa, né, que a gente faz um pulling ali. Você viu a tela foi automático, né? Talvez no modal de sucesso a gente trazer para eles, tipo,

**Renan Santos:** Sim.

**Mateus Alcova:** coloca uma mensagem pro usuário, tipo, aguardando, sabe? Eh, que a gente no final a gente tá fazendo um pulling mesmo para aguardar o resultado, né? Entendeu? ao invés de uma mensagem de sucesso,

**Renan Santos:** S.

**Mateus Alcova:** tal, tipo, eh, guarda em telad, igual a gente faz aqui.

**Ronaldo Dias:** sugestão meio doida aqui, tá?

**Renan Santos:** Bo

**Ronaldo Dias:** Mas talvez para contornar o curto prazo ali, não para segunda, tá? Não sei se daria tempo de fazer. A gente consegue saber que o processo terminou via pulling, né? Então, onde fica no pull? Se a gente fizesse um pulling no iframe por fora, né, na aplicação nossa, né, e quando concluísse a gente subisse um botãozinho no embaixo para ele avançar.

  
  

### **00:18:06**

  

**Renan Santos:** A gente,

**Ronaldo Dias:** Eu sei que demora um pouco,

**Eduardo Maçan:** Eu tinha erguido a mão e abaixei.

**Renan Santos:** a gente meio que a gente meio

**Ronaldo Dias:** não é

**Eduardo Maçan:** Eu ia perguntar justamente isso,

**Ronaldo Dias:** automático.

**Renan Santos:** que

**Eduardo Maçan:** se a gente não tinha alguma maneira de capturar algum evento lá do do Frame.

**Renan Santos:** ah do wifame a gente não consegue, a gente não consegue acesso ao wifame para capturar nada dele ali,

**Ronaldo Dias:** É.

**Renan Santos:** mas a gente faz um pulling na tela e a gente espera um evento cfka que vai vir lá do backge. Então a gente tá fazendo um pulling pro nosso backend pra atualização. É, então esse tempo que levou aqui é o tempo da gente ter o primeiro evento de fato que eu vou ter uma confirmação de que a pessoa concluiu no Wifame. Então demoraria o mesmo tempo, sabe? Eu teria que ficar com a tela parada porque eu não tenho como saber se o usuário finalizou ou não. Então hoje é uma limitação que a gente tem aqui. A gente pode tentar melhorar, ter um evento mais rápido. Pode ser que seja um ponto de sterre ser um pouco mais lento. Difícil saber

**Eduardo Maçan:** Acho que o o mais óbvio de mais baixo custo seria ter realmente um

  
  

### **00:18:50**

  

**Renan Santos:** agora.

**Eduardo Maçan:** processando ali enquanto a gente tá fazendo o pin trás, né?

**Mateus Alcova:** É, a gente formar,

**Renan Santos:** Isso teria que ser um combinado com tu visto lá dentro.

**Mateus Alcova:** é, conformar com eles.

**Eduardo Maçan:** Mas isso não,

**Mateus Alcova:** Ah.

**Eduardo Maçan:** mas isso a gente pro pros casos em que a gente envia um link, eh, a gente teria como diferenciar. Eh, porque assim, para quando a gente enviar um link também não seria legal a pessoa ficar vendo processando que eventualmente não vai fechar, né?

**Ronaldo Dias:** É, acho que esse é um outro ponto que o Kid isso que eu acho que mudanças que a gente faz nesse nessa experiência afeta a esteira antiga também. É isso, né, Kid?

**Thiago Kido:** É isso mesmo.

**Ronaldo Dias:** Acho que foi o Kid falou.

**Eduardo Maçan:** Aí,

**Thiago Kido:** As a as configurações elas são compartilhadas. A única coisa que a gente consegue fazer para diferenciar essa esteira é de repente trocar a a sequência das fotos ali e tal, mas aquela telinha final ali é compartilhada.

**Luiz Morais:** Já que tá na experiência dele, seria legal se combinasse com eles uma URL de retorno, né? Quando terminar lá, eles mandar de volta. M.

**Ronaldo Dias:** Só que gente já adiantando, a comunicação com eles é complicado.

  
  

### **00:20:01**

  

**Ronaldo Dias:** complicada. A gente precisou ali eh pedir ajuda para operação, pro pessoal que já tem contato com eles, para dar uma cobrada, porque eles estavam ignorando fortemente todas as vossas

**Renan Santos:** É,

**Gustavo Bertolino:** Eh,

**Ronaldo Dias:** mensagens.

**Renan Santos:** mas acho que o o ajuste tem que ser lá mesmo,

**Gustavo Bertolino:** Inc.

**Renan Santos:** tem que ser acordado com eles, porque é uma experiência deles ali. Eh, e enfim, a gente tem opções, algumas opções para tentar melhorar ali. Acho que vale depois que o Kérica não tá aqui agora nessa agenda, mas alinhar com ela ali para para enfim ver se a gente consegue uma experiência um pouco diferente mesmo com as limitações. Eu vou dar sequência aqui só pra gente finalizar esse primeiro teste que algumas pessoas vão sair na primeira meia hora, tá? Aí pra gente ter abrir para dúvidas no final também. Ali eu acho que aqui falta só o Pix. Eu vou continuar pelo celular mesmo, que já tá mais prático. E agora não lembro, sempre pergunto e nunca sei resposta se tem que ser o CPF, mas eu vou colocar aqui pro

**Ronaldo Dias:** Acho que é melhor ser o CPF.

**Mateus Alcova:** É,

**Ronaldo Dias:** Eu acho que tem que ser.

**Mateus Alcova:** acho que melhor sim do do lead,

  
  

### **00:21:00**

  

**Ronaldo Dias:** M.

**Renan Santos:** 85.

**Mateus Alcova:** né?

**Renan Santos:** Isso. 850 46. Ué, por que que o outro dígito pegou o telefone? É isso. Dear. Certo. Aqui a gente fechou então e vai processando seus dados. Eh, o usuário vai ficar preso nessa tela aqui atualmente porque a gente tá num cenário em que tem tarefas de backoffice. Então esse esse tempo aqui não vai acontecer nada para ele. A não ser que ele seja descartado por conta de alguma análise, né? que aí eu descarto que vem a resposta antes, mas no caso em que o usuário tem ou vistoria ou renda ou residência que gera backoffice, gera uma tarefa de office ou é for analisado em um minuto a tarefa também do backofice também ele recebe as bastantes eh daí daqui acho que eu vou agora pro PC de novo pra gente mostrar a parte do becof, o que que vai rolar lá.

**Ronaldo Dias:** Pô, fico até pensando, hein? Aqui é uma mudança que mexe mais design e produtos, mas dado essa dor que a gente tá da vistoria, da gente ter dificuldade da sequência, será que não faria sentido a gente antecipar a validação do Pix em relação a da vistoria?

  
  

### **00:22:22**

  

**Ronaldo Dias:** E porque aí mesmo se o usuário fizer tudo e ele parar na experiência, ele já fez todas as atividades que ele teria para fazer, fica só backoffice e a gente reengaja ele com com comunicação paraa hora da assinatura do contrato, porque da forma como tá agora, se ele eventualmente dropar por dificuldade de voltar na experiência, a gente vai ficar faltando Pix ainda.

**Mateus Alcova:** Você fala lá no frame, né? Ah, foi mal.

**Tatiana Nogueira:** É,

**Ronaldo Dias:** É, a gente troca as Ah,

**Mateus Alcova:** Sim.

**Ronaldo Dias:** Tati tá aqui. A gente troca a ordem, talvez. Não sei o que você acha,

**Tatiana Nogueira:** é, vamos discutir com design porque eu acho que tem uma discussão maior por detrás disso,

**Ronaldo Dias:** Tati.

**Tatiana Nogueira:** que é a questão de modularidade, né? A gente tá meio que fazendo sequencial, mas eh é isso.

**Ronaldo Dias:** Poderia ser feito a qualquer ordem, mas acho que aqui é curto prazo,

**Tatiana Nogueira:** Não,

**Ronaldo Dias:** enquanto a gente não tem uma solução melhor de vistoria,

**Tatiana Nogueira:** então eu concordo com outro caso. Sim.

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** M.

**Ronaldo Dias:** Ah, o Raul tá aqui também. Eu tô achando que você Eu não tava vendo a carinha de

**Renan Santos:** Mas eu não eu não entendi ali fazer o o fazer o piqus antes era para ganhar tempo

  
  

### **00:23:15**

  

**Ronaldo Dias:** vocês. Não, não.

**Renan Santos:** aqui.

**Ronaldo Dias:** É porque eu tô com receio do usuário dropar pós finalização da vistoria,

**Renan Santos:** Ah,

**Ronaldo Dias:** porque ele não tem um retorno paraa experiência.

**Renan Santos:** entendi. Boa. Acho que faz sentido sim.

**Ronaldo Dias:** Nesse caso você mitiga um pouco desse

**Renan Santos:** Ja.

**Ronaldo Dias:** problema.

**Raul Sobota:** Ohô\! Então, a ideia seria finalizar tudo antes da vistoria e já que ela não tem um retorno, a gente deixaria por último. E daí já como vai ter que resgatar o usuário depois para dar aquele feedback lá que é da das

**Ronaldo Dias:** Exato.

**Raul Sobota:** análises, a gente deixaria para depois da da vistoria, né?

**Ronaldo Dias:** Isso enquanto a gente vê uma solução melhor para ele poder voltar pra experiência, tá? Tipo, não é uma não é uma desistência do de voltar ele para experiência,

**Raul Sobota:** Tá.

**Ronaldo Dias:** não. É só um curta caminho aqui para ficar

**Raul Sobota:** Uhum. Na minha visão faz sentido,

**Ronaldo Dias:** melhor.

**Raul Sobota:** mas acho que é legal a gente validar depois também com o conversar com a Rafa. Acho que a Rafa não tá aqui, né? Não.

**Gustavo Bertolino:** O

  
  

### **00:24:15**

  

**Raul Sobota:** E eu retorno vocês.

**Ronaldo Dias:** О. Yeah.

**Renan Santos:** Boa. Eh, então, indo aqui paraa parte do beco, tá? Peguei a Láp primeiro só para mostrar o histórico aqui. Então, essa aqui é são os dados da Lap, histórico de eventos, tá? Eh, esse aqui são os eventos novos que a gente tem ali de residência, incam e residência, renda e vistoria. O, ele gerou aqui então análises automáticas aqui pros dois eh componentes de de renda de residência ali. E essa sempre que der gray zone, então para esse caso aqui do de residência e renda, a gente vai ter uma análise automática no futuro de um fornecedor. Se esse fornecedor eh retornar como greyzone, que ele não conseguiu fazer essa análise, aí sim a gente gera uma tarefa de backf, tá? A princípio sempre vai ser GR zone,

**Gustavo Bertolino:** Ah.

**Renan Santos:** né? Então a gente sempre vai ter uma tarefa de backofice aqui, porque esse fornecedor ainda não tá completamente integrado ali com essa parte de análise deles lá. Então vai ser esse cenário aqui, vão ser duas tarefas de precoce de n residência e o de inspection sempre gera, tá? Inspection não tem uma análise automática e sempre que sempre que o cliente não for isento, ele vai gerar uma análise backoffice aqui pro pra lapida, alguém vai ter que fazer essa análise de gestoria.

  
  

### **00:25:31**

  

**Renan Santos:** Lembrando que no testing stage a gente tá forçando a rejeição na questão da isenção, tá? Então a gente tá forçando que o usuário não é isento eh de nada. Pode acontecer ainda do usuário ser isento dos três, então não teria nada disso aqui de tarefa de backofice, nada, aliás, nada aqui, ó. Nenhum desses itens aqui existiria, né? E pode ser que o usuário seja isento de alguns e outros não. Pode ser que ele só tenha uma tarefa de renda e não tenha residência em vistoria, por exemplo. Então esses cenários vão vão acontecer em produção, tá? Que a gente tá forçando para poder testar. fluxo completo. Ah, agora indo aqui paraa parte de atividades, tá? Então, as três tarefas de backofice que eu mostrei ali, eles geraram essas três atividades aqui, vistoria, renda e residência, eh, que são atividades que o time de formalização vai puxar lá para para concluir. Elas são independentes, as três, né? Então, se olhar o horário da criação aqui, ela tem relação mais com o usuário subiu lá o documento, eh, elas de forma independente, então são criadas de forma independente e a conclusão delas também independente, tá?

  
  

### **00:26:31**

  

**Renan Santos:** Se eu concluir uma delas aqui, a gente já, o registrador já reage à conclusão dela. E no caso de um refluxo, que a gente não tem ainda, tá? o usuário já poderia receber lá uma notificação de refluxo para poder fazer a refazer o que quer que ele tenha que refazer pro relacionado atividade. Vou começar pelo historia, tá aqui em cima. A parte de historia análise é feita no fornecedor diretamente. A gente coloca aqui o link do processo. Colocar eles não tm rediret também, mas deixa eu pegar aqui. É, vou fazer o esquema que a gente fez ontem de abrir direto aqui. Mais fácil. Então essa aqui é a análise da minha proposta. Ali são as fotos que eu tirei. Eh, eu posso aqui rejeitar, tá? colocar uma anesta, acho que aqui, ó, como iniciar análise de risco. Eu posso solicitar novas fotos se eu entender que a foto não tá boa ou precisa de alguma informação, tá? Eu não, né? O pessoal de formalização vai vai fazer ali. Eh, mas caso de tudo certo, é o cenário que a gente vai testar, eles só precisam concluir. Tinha um aprovado aqui, marca aprovado e finaliza a análise, tá?

  
  

### **00:27:41**

  

**Renan Santos:** Quando eles finalizam a análise, é gerado um laudo. Cadê o laudo? Aqui, ó. visualizar laudo. E esse laudo é o arquivo que eles têm que eh anexar ali na tarefa, tá? A gente queria fazer isso de forma automática, mas por conta de uma limitação que até dá para mostrar aqui, que é dos arquivos, tá? O eles não geram a o aludo da da autovist não gera um PDF pronto, ele gera esse HTML. Só que esse HTML é dinâmico. Deixa eu ver se dá para ver aqui. Ele carrega as imagens aqui, ó. Ele carrega depois ele faz uma requisição para carregar as imagens. E quando a gente faz o gast para tentar automatizar, a gente consegue o laudo sem as imagens. E daí a gente entendeu que não era o suficiente ali, tá? E uma das coisas que a gente combinou com a autovish era para eles analisarem uma forma de melhorar isso, de ter isso aqui de forma estática. Então hoje a gente não consegue automatizar conta alimentação. Eh, no futuro, se eles tiverem, se eles trerem um retorno pra gente ali de acho que eles conseguiram ajustar lá na PI deles uma forma de pegar esse laudo eh 100% estático, aí a gente passaria a poder automatizar, tá?

  
  

### **00:28:45**

  

**Renan Santos:** Mas na prática é baixar o laudo aqui que eles já já tariam já estariam na tela, né? Eles teriam que baixar o laudo e subir o arquivo. Já tem a tela aqui, tem documentos. Subiu o arquivo aqui, tá na na aba de documentos. Eh, eu vou pegar um arquivo qualquer aqui só para Então, vem aqui, inclui o arquivo, salva. Ah, erro.

**Mateus Alcova:** Ah,

**Renan Santos:** OP

**Mateus Alcova:** desculpa, Renan, eu tô subindo um ajuste nisso agora, tá? Eh, eu achava que tinha subido ontem, não deu certo aqui,

**Renan Santos:** boa. Sem

**Mateus Alcova:** mas tá tá em load, tá? É mais uma tipagem do arquivo mesmo que que

**Renan Santos:** problema

**Mateus Alcova:** depois o a gente ajustou isso e tá mandando um step name agora, tá? Basicamente isso. Se quiser até alterar no front é possível mandar no tipo certo ali,

**Renan Santos:** não, não precisa.

**Mateus Alcova:** tá bom?

**Renan Santos:** Era mais exemplo aqui, tá? Não,

**Gustavo Bertolino:** É,

**Renan Santos:** não é,

**Gustavo Bertolino:** não impede não impedeção na TF aí,

**Mateus Alcova:** Aham.

  
  

### **00:29:41**

  

**Renan Santos:** não é obrigatório isso.

**Mateus Alcova:** Não, mas tranquilo.

**Renan Santos:** Pode falar,

**Gustavo Bertolino:** tá?

**Renan Santos:** pode falar, relator.

**Renato Filippelli:** Uma dúvida, a gente abriu todos os documentos da proposta,

**Mateus Alcova:** Ah,

**Renato Filippelli:** né? Eh, acho que a princípio não é um problema, mas daria para filtrar somente de vistoria aí, né? Que a gente a gente tá na etapa de de

**Gustavo Bertolino:** É verdade.

**Mateus Alcova:** verdade,

**Renato Filippelli:** vistoria.

**Mateus Alcova:** é uma boa, viu, Renato?

**Gustavo Bertolino:** Isso aí,

**Mateus Alcova:** A gente só trouxe a aba documentos e não pensamos nisso, cara. Faz sentido,

**Gustavo Bertolino:** é,

**Mateus Alcova:** viu?

**Gustavo Bertolino:** acho que a gente tinha discutido, eu e o Quido tínhamos discutido ali junto com o pessoal de docments e a princípio a ideia é tipo, ah, vamos para para simplificar, vamos trazer todos ali, vamos ver como que vai ser. E aí a gente já tinha meio que discutido sobre esse filtro, mas realmente a gente precisa mapear isso numa tarefa já para para aplicar esse ajuste, tá?

**Eduardo Maçan:** Às vezes, às vezes nem necessariamente o filtro de não mostrar as demais,

  
  

### **00:30:28**

  

**Renan Santos:** Boa.

**Eduardo Maçan:** mas só de de repente clicar uma uma ordenação ali para deixar os em evidência aqueles que estão sendo trabalhados nesse momento, né? Yeah.

**Renan Santos:** Isso. Acho que vale entender com a Érica lá a necessidade de de formalização, tá? Se eles às vezes eles precisam ver os outros arquivos por algum motivo, aí acho que vale manter. Se não precisa mesmo, não é necessário pra tarefa, aí a gente dá para tirar. Limpa, deixa um pouquinho mais tempo.

**Renato Filippelli:** É, eu ia mais nesse sentido. Se para faz sentido vale alguma outra coisa.

**Renan Santos:** Lud.

**Mateus Alcova:** Renato, eh, sobre esse ponto, acho que antes a gente tinha a ideia do anexo, né, que aí virou essa aba documentos em virtude a reutilizar os componentes e tal. E se for nessa linha, cara, eu acho que manter todos aí acho que faz sentido, porque em anexo acho que iria manter todos também, né? Mas dá pra gente conversar com a Érica, acho que é melhor ver com o design.

**Gustavo Bertolino:** Acho que no no visualizador de lápis faz sentido trazer todos porque é MATEB de documentos,

**Renan Santos:** Так.

**Mateus Alcova:** É,

**Gustavo Bertolino:** mas aí é MATEB dentro do contexto da decisão assistida, né?

  
  

### **00:31:32**

  

**Mateus Alcova:** é,

**Gustavo Bertolino:** Então tem tem que ter um filtro para essa tela aí,

**Mateus Alcova:** faz sentido.

**Gustavo Bertolino:** mesmo que o componente seja reutilizado em outras em outros lugares. O o componente

**Renan Santos:** Mas não não a gente pode manter assim, não é um problema, tá? Depois a gente pode só melhorar no futuro aí.

**Gustavo Bertolino:** é,

**Renan Santos:** Sim,

**Gustavo Bertolino:** mas o o Renato tem um ponto realmente

**Renan Santos:** necessidade. Boa. Vou seguir aqui. Então, eh, o analista aqui na vistoria, eu tinha esquecido de falar, né? Mas em teoria ele deveria atribuir para ele primeira tarefa antes de ir lá pra vistoria, tá? Eh, e isso me, isso me trouxe um receio aqui da galera esquecer, tá? Acho que bom, bom, ó, vai ter um treinamento, mas talvez a gente deveria dar alguma blocada ali, se não tiver, se a pessoa não tiver com a tarefa atribuída, ela, enfim, não seguir. Mas de novo, melhoria pro futuro. Uma vez atribuído, eu posso penciar, reprovar ou aprovar. Eu não vou penciar aqui pra gente poder seguir, né, que é o teste de ontem, mas num próximo exemplo a gente pode penciar um para confirmar se a descarte da proposta tá acontecendo e como que isso aparece pro usuário, tá?

  
  

### **00:32:30**

  

**Renan Santos:** Mas aqui eu vou seguir para pro seu primeiro teste aqui. Ah, vai falar.

**Eduardo Maçan:** Eh, qual que é a diferença mesmo entre reprovar e penciar? A gente já falou isso, mas acho que eu não f, eu

**Renan Santos:** O tem resumido bastante.

**Eduardo Maçan:** esqueci.

**Renan Santos:** Se o pendinciar gera um refluxo, o reprovar reprova a lá,

**Eduardo Maçan:** Ah, tá,

**Renan Santos:** não vai gerar um refluxo.

**Eduardo Maçan:** tá, tá. Daí não é o reprovação da tarefa, é reprovação da da tarefa.

**Renan Santos:** É, era isso.

**Eduardo Maçan:** Mas isso implica na na lápida,

**Renan Santos:** Exato. A gente estende para lá hoje que pode ser que no futuro exista, sei lá,

**Eduardo Maçan:** tá?

**Renan Santos:** uma reprovação de tarefa que por algum motivo não precisa reprovar lá, mas hoje não é um cenário assim. Então aqui tá bem condizente com isso. Peniciar é refluxo, reprovar e reprovação da Lap mesmo. Eh, e a ideia é até copiar o motivo,

**Eduardo Maçan:** Tá bom.

**Renan Santos:** né? O motivo que a gente preencher aqui para reprovação da tarefa seria o motivo do descarte da LAP

  
  

### **00:33:15**

  

**Eduardo Maçan:** Tá,

**Renan Santos:** também.

**Eduardo Maçan:** tá bom deixar isso bem claro para para evitar confusões.

**Renan Santos:** Ah, sim, sim. É, para pra formalização eles eles eles até que propuseram ser dessa forma.

**Eduardo Maçan:** Beleza.

**Renan Santos:** Para eles já tá já tá clara a diferença aqui. Aí na aprovação eu tenho aqui a opção de colocar nota eh aprovar. Tá? Vou aprovar pra gente seguir. Vou fazer um pouquinho mais rápido as próximas aqui agora que a gente já passou pelo card tudo aqui. Então se eu voltar, esse aqui é um problema também, tá? Que a gente não grava a informação que tava no filtro antes, mas enfim, coisinhas para melhorar no futuro. Vou pro de renda que tá na sequência aqui. O de renda você tinha finalizado, Luiz.

**Gustavo Bertolino:** Ja.

**Renan Santos:** Acho que não. Não, já, já tá em

**Luiz Morais:** O tá o PR tá aqui.

**Renan Santos:** stage.

**Luiz Morais:** Tá faltando só o M aqui.

**Renan Santos:** Tá,

**Luiz Morais:** Ah, na verdade tá fazendo o build,

**Renan Santos:** você

**Luiz Morais:** já passou do link e tá fazendo o build aqui já h um

**Renan Santos:** bom, eu vou eu vou pelo de residência primeiro,

  
  

### **00:34:10**

  

**Luiz Morais:** tempo.

**Renan Santos:** então se der tempo de finalizar até o a gente voltar pro de renda, a gente mostra ali, senão a gente só aprova para dar sequência aí.

**Luiz Morais:** Boa. Qualquer coisa eu posso fazer pela minha tela aqui também. Tá, tá aparecendo os botões.

**Renan Santos:** atribuir a mimi. Então aqui a gente tem a a análise do comprovante de residência, tá? Eh, esse link aqui ele vai levar pro arquivo de residência que a pessoa assumiu. No meu caso, é um arquivo vazio de PDF que eu coloquei, mas a pessoa de formalização vai confirmar aqui os dados, né? Então, a gente tem aqui o o documento, mas o resumo da proposta com alguns dos dados aqui. Uma coisa que também seria legal futuro também,

**Luiz Morais:** Ô Renan, desculpa te interromper.

**Renan Santos:** tá?

**Luiz Morais:** Eh, ele tá pedindo aqui mais um aprovo, pessoal. Se quem puder olhar aí, dá um check.

**Renan Santos:** Boa. Manda o PR no chat. Ah, você mandou.

**Luiz Morais:** É, já mandei já, já tem três aprovos já.

**Renan Santos:** Beleza.

**Luiz Morais:** Tá te esperando mais.

**Renan Santos:** Tem três aproveit.

  
  

### **00:35:08**

  

**Luiz Morais:** É, deve ser dual, né?

**Renan Santos:** Ah, tá.

**Mateus Alcova:** É que o Wner é CJ to,

**Luiz Morais:** Deve tá pedindo mais.

**Gustavo Bertolino:** É,

**Mateus Alcova:** né?

**Gustavo Bertolino:** eu acho que é,

**Mateus Alcova:** M.

**Luiz Morais:** Uhum.

**Gustavo Bertolino:** tem que pedir para se jeitos dar o approve

**Renan Santos:** Bom, beleza.

**Gustavo Bertolino:** lá.

**Renan Santos:** Eh, eu ia comentar aqui de talvez priorizar, né, só tô falando uma tarefa de residência, talvez aqui na nas condições da proposta seja mais interessante eu mostrar primeiro dados pessoais, que é onde eu vou ter os dados de residência da pessoa. Mas é detalhe também, tá que é isso aqui,

**Gustavo Bertolino:** Esse componente é o mesmo componente que aparece lá no visualizador de lápis,

**Renan Santos:** dados de endereço. Isso. Hoje ele hoje ele é igual, né? Ele é o mesmo para todos.

**Gustavo Bertolino:** tá?

**Renan Santos:** Eh, então a gente vai ter aqui os dados de endereço, outros dados do cliente para confirmar, né, CPF, enfim, para ver se o documento bate ali. Considerando que esse documento não bateu, a gente vai eh aprovar aqui ou periciar. No nosso caso, eu vou aprovar e estou com um pequeno problema aqui que o aprovar tá bloqueado.

  
  

### **00:36:00**

  

**Renato Filippelli:** escreve alguma coisa na tela,

**Renan Santos:** Tem alguma coisa?

**Renato Filippelli:** ver Sì.

**Renan Santos:** Ah, tá. Tem que ajustar aqui então, cara. nota para operação. Acho que não é obrigatório. Não deveria ser

**Luiz Morais:** É porque e no protó tá como obrigatório, então ele só libera quando você

**Renan Santos:** obrigatório.

**Luiz Morais:** digitar.

**Gustavo Bertolino:** Não, mas era tipo no penciar e no reprovar. Aí você precisa colocar um motivo, né? Como já tá pré selecionado, ele já habilita o botão. Mas no aprovar, como a gente não tem o motivo ali para selecionar, ele já deveria mostrar habilitado, né?

**Renan Santos:** É,

**Luiz Morais:** Agora o detalhe tá opcional,

**Renan Santos:** vale?

**Luiz Morais:** a nota tá requi.

**Renan Santos:** É, vale confirmar com a Érica lá, tá? Mas eu acho que os dois deveriam ser opcional mesmo aqui. O o caso aqui do penciar, ele não tá marcado como opcional porque ele, na verdade, vai ser preenchido automaticamente quando selecionar o motivo, tá? No futuro. Hoje não acontece, mas o aqui talvez deveria ser obrigatório, ficar bloqueado, né?

  
  

### **00:36:56**

  

**Renan Santos:** Se eu não selecionasse nada, se eu não tivesse escrito nada. Mas vale confirmar. Mas aprovar,

**Luiz Morais:** Pronto,

**Renan Santos:** aprovar não é obrigatório não.

**Luiz Morais:** confirma com ela. E isso aí é um PR bem rápido.

**Renan Santos:** Boa, fechou. Vou colocar aqui pra gente seguir provar. Aí para não ficar segurando muito, cara, vamos deixar para um segundo teste ver o de renda ali funcional. Eu vou só aprovar ele pra gente conseguir ir lá pro ah bosta. e ali pra tela para ver como que o usuário vai acontecer lá na televisão. Então eu vou concluir aqui a tarefa de renda. Ah, essa aqui nem aprovação tem ainda disponível, né? Agora eu lembrei que tinha eh precisa concluir lá, né?

**Gustavo Bertolino:** Ja.

**Renan Santos:** Tá, na verdade eu não tô tô na dúvida aqui,

**Luiz Morais:** Pronto.

**Renan Santos:** tá?

**Luiz Morais:** Aqui tá tá pedindo prove aqui do do Mateus

**Renan Santos:** Por que por que que tá bloqueado nesse caso aqui?

**Luiz Morais:** ou do c\*, né?

**Renan Santos:** Não,

**Luiz Morais:** Tá lá.

**Renan Santos:** mas eu digo aqui na experiência, por que que quando eu atribuo para mim a tarefa fica bloqueada aqui?

  
  

### **00:37:58**

  

**Renan Santos:** Tipo, o que que é o o que que é a pendência que tem que fazer aqui no caso de renda?

**Luiz Morais:** Ele tem um bloqueiozinho que se não aparecer a TEB também ele não deixa. Se você quiser eu compartilho a minha tela aqui e eu faço esse aprove.

**Gustavo Bertolino:** Falta falta até vi da tarefa.

**Luiz Morais:** Isso.

**Gustavo Bertolino:** Por isso que não tá não tá

**Luiz Morais:** Falta aparecer a TEB da tarefa aí não tá completa. Aí ele considera com erro.

**Renan Santos:** Tá boa.

**Luiz Morais:** Aí cai no ciclo de fallback.

**Renan Santos:** Então no futuro não tá no futuro não vai ter isso aqui

**Luiz Morais:** Fallback do erro. Black Ops.

**Renan Santos:** bloqueado, então teoricamente porque a sempre vai

**Gustavo Bertolino:** Isso porque já teve

**Luiz Morais:** Não, já tô aqui na minha tela desbloqueado na experiência,

**Renan Santos:** existir.

**Luiz Morais:** certo? Se vocês quiserem compartilho, já mostro.

**Renan Santos:** Boa. Pode ser.

**Luiz Morais:** Pronto, compartilhando. Tá carregando aí. Pronto. O PR tá só aguardando mais dois approv. Só assinar para mim

**Gustavo Akira Uekita:** Luiz, para,

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** eu acho que para mandar para stage não precisa dos fazer um merge.

  
  

### **00:38:54**

  

**Gustavo Akira Uekita:** Acho que dá para só aprovar no na própria pipe.

**Mateus Alcova:** É, eu vou aprovar na pipe

**Luiz Morais:** Eh, pode ser que tenha Uhum. Pronto.

**Mateus Alcova:** M.

**Luiz Morais:** Para seguir aqui já vou fazer o aproveis sair dar uma olhadinha aqui. Eh, então de renda esse daqui. Sinar para mim distribuiir para mim. Tribuir para mim. Pronto, liberou. Agora aqui eu estou em stagione. Vou vir paraa outra tela que tá em local host. tirar essa janela aqui da minha frente. Pronto. Deixa eu eh entrar novamente aqui. Pronto, já liberou os botões. Eh, aqui visualiza documento e aprovar. Pronto, tá aprovado.

**Renan Santos:** Boa.

**Luiz Morais:** Renato podear aí.

**Renan Santos:** Vou puxar a tela de novo. Mas é isso. Então, só marca os dois como aprovados. A tarefa é concluída. Então, a gente concluiu as três tarefas de backofice, todas aprovadas. O orquestrador, nesse momento, ele inicia ali a etapa de no customer de eh deixa eu voltar pra minha tela aqui para mostrar.

  
  

### **00:40:35**

  

**Renan Santos:** histórico. Então, a gente tava com as três tarefas de backofice pendente. Agora a gente tem eh elas concluídas aqui, tá? Cadê aqui? Mudou a ordem por causa do horário. Então, elas foram aprovadas as três. O orquestrador iniciou a análise de Nor Cust, que foi aprovado, iniciou a análise de formalização, que é o nosso eh política de contrato lá que a gente fala, tá? foi finalizado. Depois de formalização, ele vai paraa credit card análisis que a gente roda atualmente, tá? Não tem credit card ainda na esteira, a gente não não tem que stage tá ativado ali, né? Mas ele sempre vai rodar essa essa análise aqui e uma vez finalizado, ele vai para o um onboard de contrato, tá? Que ainda é uma tarefa aqui nossa do orquestrador que basicamente é criar uma intenção para gerar o contrato lá com o time de contras e a geração do contrato, que é o etapa de fato de contrato gerado, tá? com isso aqui lá pro usuário, ele já teria disponível o contrato para assinar. Então, voltando paraa experiência aqui, professor fech

**Mateus Alcova:** Esse é o bom ponto, né? Aí no caso, ele já receberia alguma comunicação?

  
  

### **00:41:42**

  

**Renan Santos:** isso. A comunicação deveria estar associada aqui com geração de contrato. A Yasmin é já confirmou.

**Mateus Alcova:** Ah, tá, entendi. Ah, legal.

**Renan Santos:** Então acho que já até isso,

**Mateus Alcova:** Ela tá trilada. É isso. Então, geração de

**Renan Santos:** a gente até fez o ajuste lá, tá?

**Mateus Alcova:** contrato.

**Renan Santos:** Porque ele tava atrelado, a gente tava considerando que era uma assinatura. Quando assinatura tivesse pending, a gente notificaria. Só que a gente descobriu que tem que ser da etapa anterior, geração de contrato.

**Mateus Alcova:** Aham.

**Renan Santos:** A gente já fez o ajuste na comunicação. O cliente receberia essa comunicação com link lá pro, eu vou ter que voltar aqui porque eu fechei a lá pro pegar aqui. Era autorefitação, não é?

**Mateus Alcova:** Não é,

**Renan Santos:** Não,

**Mateus Alcova:** é empréstimo isso.

**Renan Santos:** prático. Isso. Esse aqui o usuário vai receber essa essa tela aqui, ele vai pro redirecionamento. Hoje o redirecionamento tá ajustado para exibir a RAM. Eh, e aqui tem um probleminha que a gente pegou ontem no teste, tá?

  
  

### **00:42:37**

  

**Renan Santos:** Que a gente já anotou aqui para corrigir, que ele tá mostrando o contrato como validado, tá? No caso do contrato, como ele tem steps gerenciadas por contat, ele não é uma step única para isso aqui, essa esse bloquinho aqui, ele é representado por mais de uma step, a gente não tinha essa essa esse cenário ainda, tá uma piada aqui. Então a gente vai fazer esse ajuste. Então na teoria, quando o usuário cair nessa tela, ele vai ter a opção aqui de como pendente, eu esqueci o nome que aparece aqui para ele, tá? Mas seria tipo a ação pendente aqui pro usuário clicar e ser redirecionado para tela de contrato. Da mesma forma aqui no topo também, ao invés desse texto, eu teria o botão ali para ir pro contrato, porque aqui no topo a gente sempre pega a próxima etapa, tá? Vou simular aqui então ele clicando, ele vai para contrato e ele veria ah, foi para processando dados. É contrato a rota

**Mateus Alcova:** é contrato, mas alguma coisa de comunicação eh faltou,

**Renan Santos:** mesmo.

**Mateus Alcova:** talvez, ou tá algo, algum bug mesmo no contador de fluxo.

**Renan Santos:** Vamos pegar aqui o que? Pera aí. Vamos atualizar meu próprio processo.

  
  

### **00:43:41**

  

**Mateus Alcova:** Você me manda a sua para mim dar uma investigada aqui?

**Renan Santos:** É, ele tá pegando current step processo emira. Esse é novo, né? Acho que foi algum ajuste que a gente fez

**Mateus Alcova:** Não tá certo.

**Renan Santos:** e

**Mateus Alcova:** Eh, é, acho que algum map errado mesmo de de step. Renan, c você me manda lap aqui para mim ver. Dar uma olhadinha.

**Renan Santos:** É, mas eu tô, o que eu comentei aqui, meu Deus, é que ontem nesse cenário, cara, a gente tava recebendo onboarding aqui como último step, não processing data. Eh,

**Mateus Alcova:** Aha.

**Renan Santos:** por isso que eu acho que foi algum ajuste que a gente fez aí de ontem para hoje que mudou

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** É o cont aqui já teve contract generation para essa para essa lap.

**Renan Santos:** aí.

**Gustavo Bertolino:** Agora, por que que ele ficou preso? Ficou preso nesse step e processo em data. Aí eu já não sei responder, mas aqui no visualizador editor de lápis aqui que a gente tem o o step de contract generation já foi para completed.

**Renan Santos:** Ele vai sempre forçar com o que tá vindo do step aqui.

  
  

### **00:45:13**

  

**Gustavo Bertolino:** É ma. Da onde que ele pega esse current step? É da LAP.

**Mateus Alcova:** Não, cara. Eh, o orquestrador de fluxo eh, no lado do BFF ali, entendeu? Eh,

**Gustavo Bertolino:** Mas é fixo ou ele baixa no backend

**Mateus Alcova:** não, ele bate no backend, pega toda a listagem de steps e cria a sua orquestração sequencial,

**Gustavo Bertolino:** Ótimo.

**Mateus Alcova:** entendeu? Acho que é só um gap ali de de porque ontem eu adicionei os novos steps para ele ficar propessando dados, entendeu? Eh, então talvez foi um algum erro ali. Tô investigando

**Renan Santos:** Boa.

**Mateus Alcova:** aqui.

**Gustavo Bertolino:** Será que ele tá escornator.

**Mateus Alcova:** Eh, não,

**Renan Santos:** Beleza.

**Gustavo Bertolino:** M.

**Mateus Alcova:** eu só adicionei os novos steps, no os steps que a gente criou, eh, que precisa tá em propressando dados, né, que é o backoffice ali e tudo mais.

**Renan Santos:** Beleza. Eh, com esse problema, a gente não tem como avançar aqui pro contrato agora, tá? Eh, mas a parte do contrato a gente tinha testado ontem, ele não tem nenhuma mudança significativa ainda.

  
  

### **00:46:21**

  

**Renan Santos:** Eh, o que que mudaria, na verdade, não mudaria nada aqui com a acho que não tem ninguém, não sei se tem alguém de conta aí, mas além do do Renato, mas pensando aqui, o que talvez teria, Renato, eh,

**Renato Filippelli:** Tenta acessar esse link,

**Renan Santos:** alguma informação?

**Renato Filippelli:** por favor. Eu mandei, desculpa.

**Renan Santos:** Não, já tentei ele força ir pro processamento

**Renato Filippelli:** É,

**Renan Santos:** também.

**Renato Filippelli:** aqui não tá no componente de contracts, tá? Tá no nosso web. CJ web não não chamou o componente de controx

**Renan Santos:** O é o problema é assim,

**Renato Filippelli:** aí.

**Renan Santos:** o eu digo ali que em relação a contract a gente não passa nenhuma informação adicional, né, por conta dos três componentes novos.

**Gustavo Bertolino:** Você

**Renan Santos:** Ou tem alguma informação a mais que vai para um contrato, por exemplo, porque a pessoa fez historia,

**Mateus Alcova:** Ja.

**Renan Santos:** alguma coisa do tipo, ou comprovo renda, residente, nada, né?

**Renato Filippelli:** Não.

**Renan Santos:** Então não tem mudança ali no no furso de contrato.

**Gustavo Bertolino:** falou que sou matem transparente.

**Renan Santos:** Bom, o que vai mudar talvez é a política de política de contrato,

  
  

### **00:47:09**

  

**Gustavo Bertolino:** Че?

**Renato Filippelli:** M.

**Renan Santos:** que é a etapa de formalização ali, que essa sim a gente vai incluir essas informações lá. Eh, inclusive tem uma conversa hoje com o pessoal ali pra gente bater isso certinho, tá? De que informação a gente vai enviar, como que a gente vai enviar para eles lá.

**Renato Filippelli:** Tenta acessar esse link, Ren que eu mandei aqui, por favor.

**Renan Santos:** É, tirando de

**Mateus Alcova:** Eh,

**Renan Santos:** volta.

**Mateus Alcova:** eu acho que eu sei o que aconteceu aqui. Eu adicionei os steps de Automatic também, sabe? Eu acho que não deveria porque eles vão sempre estar grezona ali, né? Deixa eu ver se eles mudaram o step.

**Renan Santos:** Não, o automático vai tá sempre

**Mateus Alcova:** É, então eu acho que esse é o problema.

**Renan Santos:** preso,

**Mateus Alcova:** Eu não deveria ter colocado ele na lista. Vou fazer o ajuste aqui e já subo

**Renan Santos:** cara. dever até deveria tá pensando aqui porque ele aqui tá sendo

**Mateus Alcova:** rapidinho.

**Renan Santos:** rápido porque a gente tá com com ele mocado, mas se essa análise demorar alguns minutos, por exemplo, uma delas aqui e ficar em por algum tempo,

  
  

### **00:48:20**

  

**Mateus Alcova:** É c

**Renan Santos:** ainda é um cenário em que eu não vou ter o o backoffice criado ainda e eu ainda deveria ficar esperando em tela, tá? E aí, não sei se o Renato vai reforçar de novo aquele ponto da gente não mapear,

**Mateus Alcova:** não vai. A gente tem que tipo, beleza, vamos refinar isso,

**Renato Filippelli:** Calma,

**Renan Santos:** mas

**Renato Filippelli:** ainda não. Eu só ia falar que tem que ver isso aí,

**Mateus Alcova:** mas

**Renato Filippelli:** o automátic mate. Só que, por exemplo, GR Zone é uma resposta, então o seu orquestrador já tem que ignorar esse cara.

**Renan Santos:** a gente olha para status,

**Mateus Alcova:** isso olhamos,

**Renan Santos:** ma do dessas steps ou olha só? Ah,

**Mateus Alcova:** olhamos só para esse cenário que é novo agora.

**Renan Santos:** dois.

**Mateus Alcova:** Mas, eh, Renato, resumo, tem chance dele criar o Greyzone? Claro, eh, de início e não ter novos steps no futuro, tipo backoffice, o análise backofice, demorar um pouco para criar o análise de backoffice. Tipo, ele tem um greyzone, só que ele não tem um análise backofice ainda.

  
  

### **00:49:15**

  

**Renato Filippelli:** Pode,

**Mateus Alcova:** Pode,

**Renato Filippelli:** porque tem todo um orquestrador para entender a necessidade de criação das lápis ali.

**Mateus Alcova:** né? É, então por isso que na experiência eu preciso manter o cara improcessando dados,

**Renato Filippelli:** Sì.

**Mateus Alcova:** entendeu? Eh, mas aí eu coloco uma condição agora que, tipo, se tem steps futuros ali, eh, exato. Aí eu eu dou o bypass, né? É, é só essa nova condição que faltou entrar.

**Renan Santos:** É para mim, cara, o processando dados é que é ruim ser muito absolutor, né? Eh, se ele não tiver uma tarefa customer pending, eh, você deixa processando dados. Se eu não tiver um customer pending, eu não tenho nada para mostrar pro cliente intel. Eh, e e assim, tô mentindo porque lá no contrato vai ter um cenário em que vou est concluído uma das steps de contrato ali e eu posso mostrar pro usuário porque ele finalizou, né? Então, sei lá, contrato assinado e eu ainda tô esperando para pagar, eu posso mostrar uma tela pro usuário. Não faz sentido colocar processando. Vai ter vai ter alguns alguns casos ali que não não essa regra não não abordaria, mas pré-contrato seria isso, cara.

  
  

### **00:50:22**

  

**Renan Santos:** Se eu não tiver um customer pending, eu não preciso mostrar. E aí, no caso do automático, até o que a gente falou, né? Qualquer resposta, qualquer resposta que não seja pending, cara, é uma resposta, é uma conclusão da tarefa, né? Pending é o único status que a gente deveria olhar ali para ver eh nesse cenário. Então, acho que se não estiver pending, a tarefa, você pode concluir, você pode considerar que ela foi concluída. E um outro ponto só que você que a gente comentou do de entre uma step ser concluída e outra ser criada, se eu não me engano, lá atrás a gente fez um teste disso, né, que chegou a ser um problema, você fizeram um teste de carga, alguma coisa, se se ia ter um delay do orquestrador entre uma step e outra. E acho que a conclusão foi que era bem era mínimo assim, tipo,

**Mateus Alcova:** Cara, era mínimo, mas ocorre também.

**Renato Filippelli:** É outra coisa.

**Renan Santos:** era outra

**Mateus Alcova:** É outra coisa.

**Renato Filippelli:** Mas era outra coisa. Yeah.

**Mateus Alcova:** É,

**Renan Santos:** coisa

**Mateus Alcova:** mas aí eu mando para pro dados também nesse nesse cenário.

**Renan Santos:** boa, fechou.

**Gustavo Bertolino:** É, eu acho que é mais de modelagem do que de performance ali nesse meio tempo, galera.

  
  

### **00:51:19**

  

**Gustavo Bertolino:** Tipo,

**Renan Santos:** Eh

**Gustavo Bertolino:** eu acho que não é um problema ali de foi feito esse estudo aí, tipo, mas era uma coisa bem específica que o Marcelinho olhou nessa etapa de contrato ali integrando com BSP e a gente viu que não tinha nenhum delay ali. Eu acho que é mais questão de modelar bem esses status para sa pro garantir que ele vai renderizar as coisas da maneira certa.

**Renan Santos:** ainda acho mais seguro o front e esperar tarefas de customer. a não ser na etapa de contrato. Se tiver alguma etapa de contrato pós contraction bird ali,

**Gustavo Bertolino:** Isso.

**Renan Santos:** aí elas qualquer uma a gente considera, seja pending, seja independente do status, tá? Mas antes delas ali, eh, ele só tem coisas para mostrar pro cliente quando for e customer pain, né? O Vini comentou ali, né,

**Gustavo Bertolino:** Sim.

**Renan Santos:** pra gente ver no customer lá como é que chegou isso em stagement, tá? A gente não tem as campanhas criadas, mas dá para ver os eventos chegando ali, então pode tocar aí.

**Vinicius Rodrigues:** os eventos seriam os eventos de step ali, né?

**Renan Santos:** Isso é aí a vai saber ajudar mais que eu.

**Vinicius Rodrigues:** Tá aí vocês me ajudam que tá eas oi,

**Yasmin Alves:** Oi, pode repetir, por favor.

  
  

### **00:52:25**

  

**Vinicius Rodrigues:** desculpa.

**Yasmin Alves:** Eu ia falar para repetir, por favor, porque eu tava fazendo coisa enquanto vocês estão discutindo.

**Vinicius Rodrigues:** Ah, por então eu abri o customer aqui no no

**Yasmin Alves:** Desculpa.

**Vinicius Rodrigues:** leaden daí acho que vale só a gente conferir aqui se as steps, se as se os eventos chegaram aqui no customer certinho para para respectivas campanhas que vocês vão criar, né, ou já estão criadas. Instage a gente não tem campanha alguma, mas já dá para ver o evento aqui e ver se tá vindo com os dados corretos, tá bem?

**Yasmin Alves:** Tá, as campanhas elas já foram criadas, tá? eh todas em produção com os eventos que o Rener tinha me passado,

**Vinicius Rodrigues:** Угуm.

**Yasmin Alves:** assim, eh, só que não estavam chegando dentro da customer porque não tinha, né, eh, ativo ainda, mas eu já deixei pronto, então para quando chegar eu talvez tenha que só reformular lá e clicar para ele ser ativo, tá? Deixa eu só ampliar a tela aqui.

**Renan Santos:** Eu eu entendi que aí tá na ordem que os eventos chegam, né, Vini? Os últimos eventos,

**Vinicius Rodrigues:** Isso. Então, o último foi eh contract generation,

**Renan Santos:** né?

**Vinicius Rodrigues:** contraction boarding. Eh, esse aqui é de atualização de de de lap,

  
  

### **00:53:31**

  

**Ronaldo Dias:** Tá.

**Vinicius Rodrigues:** tá?

**Ronaldo Dias:** O de baixo também.

**Vinicius Rodrigues:** Também perfeito.

**Ronaldo Dias:** Esse é o completed

**Vinicius Rodrigues:** Contracted generation

**Renan Santos:** Ah, é o generator. Vou ter um burger,

**Vinicius Rodrigues:** onbard.

**Renan Santos:** mas tá na ordem errada, né?

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Chegou antes.

**Vinicius Rodrigues:** tá na hora da errada.

**Renan Santos:** Não, mas olha a data do evento.

**Vinicius Rodrigues:** É,

**Renan Santos:** Mas eu tô achando que o evento chegou na horda errada, cara.

**Vinicius Rodrigues:** pode ser. Olha,

**Renan Santos:** Ele é ordenado por Ele é ordenado

**Vinicius Rodrigues:** esse aqui chegou às 13:43.

**Renan Santos:** pelo

**Vinicius Rodrigues:** dele 1343 e 26. É, chegou, chegou trocado, tá?

**Renan Santos:** não. Tá certo.

**Vinicius Rodrigues:** O competited chegou primeiro.

**Renan Santos:** Tá certo. Porque o de cima era 25, né?

**Vinicius Rodrigues:** Ah, verdade. Perdão.

**Ronaldo Dias:** Esse é 26 receber depois.

**Vinicius Rodrigues:** 26.

**Renan Santos:** É,

**Vinicius Rodrigues:** É, é,

**Ronaldo Dias:** Eh,

**Vinicius Rodrigues:** chegou a ordem aqui que tá errada.

**Ronaldo Dias:** a gente não tá ordenado.

**Renan Santos:** é só a ordem,

  
  

### **00:54:11**

  

**Vinicius Rodrigues:** Boa, boa. Maravilha. Acho que nem tem como ordenar aqui.

**Renan Santos:** pô.

**Ronaldo Dias:** É.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Mas a ordem não faz agora não sei se faz diferença pro customer as porque eu lembro que vocês falavam de um

**Vinicius Rodrigues:** Não, não faz diferença aqui.

**Renan Santos:** evento de início e evento de fim, né?

**Yasmin Alves:** Sim, exato. preciso ter. E aí a minha dúvida era se esses esses eventos são sequenciais ou se eles acontecem todos ao mesmo

**Renan Santos:** Eh,

**Yasmin Alves:** tempo.

**Vinicius Rodrigues:** Oh.

**Yasmin Alves:** Porque se eles acontecem todos ao mesmo tempo, a minha eh o meu receio que o cliente receba todas as mensagens ao mesmo tempo.

**Renan Santos:** eles são sequenciais,

**Yasmin Alves:** Então,

**Renan Santos:** não acontece ao mesmo tempo.

**Yasmin Alves:** então perfeito.

**Renan Santos:** Então, a gente criou três lá,

**Yasmin Alves:** Sim.

**Renan Santos:** tipo um para vistoria, um para renda, para residência. eles estão mais associados ali com a tarefa do backoffice. Então, quando for concluída a tarefa do backoffice, já o evento já vai pro para pro custom e aí a pessoa receberia esse de backofice aí. Olha o que a gente falou, se se no backofice lá tiver as três e as três forem concluídas em sequência, a pessoa vai receber na sequência que for concluído, vai receber três mensagens separadas.

  
  

### **00:55:09**

  

**Yasmin Alves:** Exato.

**Vinicius Rodrigues:** Boa. Mas aparentemente tá chegando tudo, até porque usa a mesma estrutura de steps eh anterior, né? Então,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** eh aqui, por exemplo, esse aqui é o de pending de inspection. Deixa eu ver se eu consigo capturar aqui o de completed se chegou. Hum. Não, pera o jeito também aqui na tá errada. Só para confirmar, ó. A gente tem o grayzone aqui da da validação automática de renda de renda, ó. Não, esse aqui é o completed do

**Renan Santos:** Você tá procurando completo

**Vinicius Rodrigues:** completo?

**Renan Santos:** office?

**Vinicius Rodrigues:** Hum, deveria já ter aparecido, hein?

**Renan Santos:** É, ele tem que ter sido completado.

**Vinicius Rodrigues:** Aqui um exemplo, ó, de a de inspection backoffice aprovada. Perfeita. É só a ordem aqui do do visualizador que tá errada, mas os eventos chegam na ordem de acontecimento mesmo. Tá boa. Então, aparentemente tudo certo, né? Querem invalidar mais algum ponto aqui no custom?

**Renan Santos:** Acho que não.

**Vinicius Rodrigues:** Acho que na prática não mudou nada, né? Beleza.

**Yasmin Alves:** que vai entrar em produção

  
  

### **00:56:42**

  

**Renan Santos:** A expectativa é dia 6 agora, semana que vem, segunda-feira. Eh, não sei se dia 6 exatamente, a gente já vai liberar paraa cliente final e tal, mas a ideia é que tudo esteja funcionando no dia 6, tá? Aí a gente começa porque a gente ainda tem que ver a questão lá do do da flag para entender se a gente vai colocar parcial, se não vai, como é que a gente vai controlar esse volume dos leitos que vão entrar nesse cenário. Eh, mas a dia a partir do dia 6 já poderia começar a surgir esses eventos.

**Yasmin Alves:** Boa, a gente consegue fazer um teste com você em produção,

**Renan Santos:** Eu

**Yasmin Alves:** porque aí eu confirmo se dentro da customer tá funcionando mesmo as regras, né, no no

**Renan Santos:** esperaria primeiro o cliente ali pra gente confirmar,

**Ronaldo Dias:** É,

**Renan Santos:** tá? Não sei se vale a pena, porque para fazer o teste a gente tem que mudar lá. Não sei, Ronaldo, como é que a gente fez para Deus,

**Ronaldo Dias:** eh,

**Renan Santos:** mas era na PQ,

**Ronaldo Dias:** da outra da outra vez a gente fez um teste que a chamou family friend,

**Renan Santos:** né?

**Ronaldo Dias:** né? Botou CPFs específicos para testar. Depois que ligou pro público real, ficou um pouco mais difícil de fazer esse tipo de teste, tá?

  
  

### **00:57:44**

  

**Ronaldo Dias:** O pessoal de motores não teria um jeito muito fácil ali de fazer interno. O que a gente consegue fazer é pegar um cliente de verdade e acompanhar mesmo, tá?

**Renan Santos:** Isso.

**Vinicius Rodrigues:** eh, com um pequeno detalhe, tá? Eh, hoje o orquestrador ou ou ele tá ligado ou tá desabilitado, ou tá ligado ou desligado. Então, quando a gente ligar para passar esse lead de teste em produção, todo o lead criado também já vai ter exerc, tá? Que contempla backofice. Não tem, não tem um, não tem como ligar parcialmente, inclusive.

**Renan Santos:** Boa. Mas acho que dá para seguir tranquilo com teste cliente real. Vai ser mais rápido, IAS, porque em teoria a gente tem pouco lead avançando, porque a gente restringe muito justamente por causa desses três componentes, que são as exceções que a gente faz lá no início. A gente não deixa seguir se se a pessoa eh não for isenta. Eh, considerando que a gente vai pegar essas três eh regras ali e vai deixar o lead passar, mesmo quando ele não for isento, a gente vai ter muito mais leitad entrando na esteira, avançando ali, tá? e mais rápido. Então, a tendência é que a gente tenha um volume maior de leite chegando mesmo, a gente conseguir validar mais rápido essa questão da

  
  

### **00:58:49**

  

**Yasmin Alves:** Perfeito.

**Renan Santos:** comunicação.

**Yasmin Alves:** Beleza,

**Renan Santos:** Boa. Eh,

**Yasmin Alves:** então.

**Renan Santos:** a gente fechou aqui, deu tempo de fazer só um teste, a gente pode fazer outros assim que tal, mas acho que tá meio tranquilo que não sei se a Tati tá por aí, ela já saiu, mas acho que o que a gente acho que tinha para validar era isso, tá?

**Ronaldo Dias:** Eu saí na hora do do backoffice ali,

**Renan Santos:** de quem tava andando.

**Ronaldo Dias:** gente. Volou todos os testes do do backofice

**Renan Santos:** Sim, a gente concluiu, conclu os três ali.

**Ronaldo Dias:** О.

**Renan Santos:** O ainda não tá em stage lá, tava subindo, né? Mas o Luiz mostrou a parte de renda.

**Luiz Morais:** Acabou de aparecer lá, viu?

**Renan Santos:** Ah, boa.

**Luiz Morais:** Se vocês quiserem até olhar.

**Renan Santos:** Agora tem tudo lá em stage. Então, de renda também tem um ajuste para fazer ali na de renda,

**Luiz Morais:** Aham.

**Renan Santos:** né, que a gente pegou, não, acho que não lembro agora se foi renda residência, tá?

**Luiz Morais:** Eh,

**Renan Santos:** Que era a questão do aprovar e do aprovar.

**Luiz Morais:** renda.

  
  

### **00:59:34**

  

**Luiz Morais:** É, os dois, eu vou conferir, mas eu lembro que é os dois. A questão da nota no protótipo não tem escrito opcional, então coloquei require, tá? Vou conferir com o pessoal de produto.

**Renan Santos:** Boa. Então, de backops, acho que foi só isso. O restante ali a gente viu algumas melhorias para fazer, mas nada bloqueiante, né? O Renato comentou ali até que da questão que ele trouxe lá do documento mostrar só o que for relacionado à tarefa, que pro futuro faz sentido. Então, vale a gente já mapear e entender ali com a Érica aí, com formalização. Eh, da experiência da experiência. pegou tudo, né? A gente só tava com problema agora em contrato que o Mateus tá investigando ali, que a gente não conseguiu avançar para tela de contrato por causa de um ajuste que precisa ser feito ali agora. Eh, mas de novo, testar contrato agora não é tão importante, porque em teoria não muda. Eh, a gente não tem mudança nenhuma comidos novos, tá? Então, não não deveria acontecer nada de diferente ali. Eh, eu acho que é isso,

**Mateus Alcova:** É,

**Renan Santos:** tá?

**Ronaldo Dias:** Вот. Yeah.

  
  

### **01:00:27**

  

**Mateus Alcova:** do meu lado tem esse ajuste e o outro também É a o upload do doc lá no backoffice é só mear a minha PR mesmo. Ela não tava em stage atualizada com a última último ajuste que o Kid fez no end point, mas faltou isso só daí,

**Renan Santos:** Boa.

**Mateus Alcova:** Renan.

**Renan Santos:** Em teoria, a gente tá pronto aqui pensando em experiência, beleza? Tati, pensando em experiência aqui, a gente tá pronto já para paraa produção. Ese também tá tudo funcional, né? seria mais treinar pessoal de formalização, ver a questão dos acessos, quem que vai atuar ali e fazer o acompanhamento, tá? Eh, eu tô com um pouco de receio de controle de volume aqui, Ronaldo, eh, porque a gente falou que ia ter, sei lá, duas, três pessoas de formalização para atender, né? Só que em teoria um volume de lídos que a gente descarta agora todos passariam. Se se a galera avançar bastante na esteira, vai gerar um montante de tarefas.

**Ronaldo Dias:** Eu acho

**Renan Santos:** Não sei se é bastante ainda para para precisar de muita gente formalização,

**Eduardo Maçan:** Então,

**Renan Santos:** mas acho que se pegar um bug,

**Eduardo Maçan:** mas a gente não consegue eh estimar Não.

  
  

### **01:01:28**

  

**Renan Santos:** desculpa, dá dá,

**Gustavo Bertolino:** Так.

**Renan Santos:** então dá para tentar fazer uma estimativa ali de de seria o diário.

**Ronaldo Dias:** Да.

**Renan Santos:** Acho que até fizeram, tá, para definir que seriam dois ou três, mas eu digo caso a gente comece a atuar em formalização e eles peguem algum problema, algum bug pra gente segurar. A gente tem a flag, tá, para segurar a esteira ali, mas acho que é mais se tiver algum site quando tiver em produção já rodando e eles não conseguirem fazer alguma coisa ali, ver algum alguma trava,

**Eduardo Maçan:** Ah, cara, mas eu acho que isso é uma uma barreira pela qual a gente tem que passar,

**Renan Santos:** tá?

**Eduardo Maçan:** sabe? Acho que a gente, tipo, vamos ver o o vamos ouvir os feedbacks porque agora o que vai acontecer daqui paraa frente vai ser cada vez mais isso. A gente vai colocar mais coisas em produção,

**Renan Santos:** Вот

**Eduardo Maçan:** liberar mais volume e irando para ver qual que é a próxima coisa que a gente precisa atacar para liberar mais gente em produção, mais volume. Então acho que é é uma, eu não iria com muito receio para essa fase não, porque a gente vai ter que passar por isso e agora provavelmente vai ser o a de menor impacto, né?

  
  

### **01:02:28**

  

**Ronaldo Dias:** É porque a gente ainda antes de mexer no new account ali,

**Eduardo Maçan:** Eh,

**Ronaldo Dias:** que a gente discutiu na terça,

**Eduardo Maçan:** Yeah.

**Ronaldo Dias:** eh, a gente ainda tá com um volume menor. Então acho que mesmo se passar muito mais gente aqui me parece ser um volume absurdo, sabe? Acho que se a gente liberar o new account, pode ser que a gente mude um pouco o cálculo, porque deve aumentar umas duas, três vezes ali, pelo que a gente tava vendo de volume. Aí pode ser que essas duas pessoas não seja o suficiente, tá?

**Renan Santos:** É aqui a antes do Renato falar até A aqui com os três componentes a gente já vai aumentar umas três vezes, né? Porque a gente dropa bastante ali por causa dos três, né? Não sei o valor exato. A gente vai triplicar e o new account triplicaria em cima desse valor. Mas eu concordo. Acho que dá para colocar ali o volume. Não, não acho que sejam tarefas muito complexas também para put 10 tarefas de uma vez é uma coisa que em um minuto, 2 minutos a análise ali deve ser feita. Não, eu não acho que seria muito mais que isso,

**Renato Filippelli:** Bom, eh,

**Renan Santos:** Renato.

**Renato Filippelli:** a gente tem a visão do DataD em questão de, eh, evolução do cliente na jornada, mas a nível técnico, né?

  
  

### **01:03:42**

  

**Renato Filippelli:** Que eu quero dizer assim, são eventos, são logos. A gente tem alguma coisa já de analytics olhando para para Funil

**Ronaldo Dias:** Tem

**Renato Filippelli:** conversão. Acho que talvez vale,

**Ronaldo Dias:** tem.

**Renato Filippelli:** não sei se todo mundo precisa ter acesso, mas eh quem tiver de olho na quando a gente liberar em produção, tem acesso a isso também, sabe? para de fato verificar se se tá se convertendo

**Ronaldo Dias:** Tá. Só não é em tempo real, tá?

**Renato Filippelli:** aí.

**Ronaldo Dias:** Essas bases são com mais atraso, tá? Eh, eu não sei a periodicidade que o o Zé Lucátil ele atualiza o controle dele, tá? Eu tenho acesso a um HTML, acho que até pro pros steps aes aqui vocês já devem ter visto porque eu mostrei ele no na nossa reunião de métricas, tá? que é esse

**Renato Filippelli:** Ah, mas isso é mais é mais processado,

**Ronaldo Dias:** daqui.

**Renato Filippelli:** né? Eu não sei se eu tenho muita visão de analíticos e de benefícios que o pessoal tem um uma plataforma que olha ao vivo, sabe, online.

**Ronaldo Dias:** Ah, não, não, isso a gente não tem, tá?

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Só por não,

**Mateus Alcova:** o que?

  
  

### **01:04:48**

  

**Mateus Alcova:** Foi mal, cortei você.

**Gustavo Bertolino:** só por logs e métricas que a gente tem alguma coisa mais ao vivo mesmo, né?

**Mateus Alcova:** Então,

**Gustavo Bertolino:** M.

**Mateus Alcova:** mas olha que interessante, pessoal, a gente já tá enviando uns page views pro segment, né? Aí agora eu acho que o Renato tá trazendo o que a gente experimentou lá na época era o amplitude, né, Renato, que foi até bacana, né? Não é,

**Renato Filippelli:** Cara,

**Mateus Alcova:** era isso.

**Renato Filippelli:** a ferramenta eu não sei,

**Ronaldo Dias:** Eh,

**Renato Filippelli:** mas eu eu a minha provocação é mais a visão de de funil de negócio da conversão,

**Mateus Alcova:** Aham.

**Renato Filippelli:** sabe?

**Mateus Alcova:** Sim. Eh,

**Renan Santos:** Mas

**Renato Filippelli:** Mas aí,

**Mateus Alcova:** eh,

**Ronaldo Dias:** eh,

**Mateus Alcova:** é que agora parece que esse mix panel, né? Eu não sei.

**Ronaldo Dias:** é o mixel,

**Mateus Alcova:** É, mas

**Ronaldo Dias:** só que assim, tem um ponto, tá gente? dado de evento de fronte,

**Mateus Alcova:** aí

**Ronaldo Dias:** ele é um indicador de tendência, ele não é na vírgula, ele tem muita perda de dados que é natural, sei lá, usuários od blocker perdeu esse request, a gente sempre trabalha com a margem eh de menor assertividade, mas é legal porque é mais em real time, tá?

  
  

### **01:05:39**

  

**Ronaldo Dias:** Eh, eu não sei o quanto o Zé já explorou o mix panel ali para fazer algum funil de fronte, tá? Mas o que eu tenho de controle dele ali é esse que ele apresenta até no no GT que a gente tem com os stakeholders, que é essa visão baseado nos eventos da Lap, tá?

**Renan Santos:** Isso. Eu tava escrevendo essa segunda parte, mas é isso aí. O mixpin ele é mais para front ali, basicamente ver a experiência do cliente na tela, é mais tipo de produto, designers ali que usam para negócio é o baseado com dados de base, tá? Eles até têm uma ideia lá de usar eventos de fronte para complementar esses analíticos lá que vai pra visão de negócio, mas o core ali tem que ser dados gravados em base mesmo, que é mais seguro de

**Renato Filippelli:** Bom, eh, pensando em arquitetura assim,

**Renan Santos:** consumir.

**Renato Filippelli:** Cafca, os eventos da Láp a gente conseguiria montar uma visão. Acho que se tiver com essa base é um caminho que benefício também seguiu, tá?

**Renan Santos:** É bem provável que a gente usa essa, cara, a base de eventos lá mesmo, que é que a gente usa no Nordest.

**Ronaldo Dias:** Eh, eles estão começou com a base de eventos, eh, depois de data criou um produto de dados que encapsula um pouco mais,

  
  

### **01:06:47**

  

**Renan Santos:** Ne.

**Ronaldo Dias:** facilita um pouco mais o consumo ali, tá? Eh, quando você tem uma camada de produto de dado, você adiciona um certo delay no dado, tá? porque tem um pós-processamento ali. Eh, se a gente quiser um acompanhamento mais live, que não seja por logs datad, sempre dá para olhar pro pros eventos. Sim, eu acho que o tempo dele, acho que é uns posso tá chutando errado aqui, mas é coisa de minutos replica o evento na no base analítico. Acho que é uns 15 minutos eu chutaria aqui pro para replicar lá, tá? É near real time. Exatamente, Felipe. Então,

**Renato Filippelli:** Você tem essa?

**Ronaldo Dias:** eh, tenho tenho. Eu eu eu vou mandar no slack para todo mundo ali. Eu tava até fazendo uns exercícios desse ontem, eh, para ver se eu encontrava um porquê de uma queda tão grande ali no nessa

**Gustavo Bertolino:** Tiro

**Ronaldo Dias:** visão aqui, ó. Eu até discuti um pouco com o Renan ontem. No fim a gente descobriu o que que era, tá? Eh, que a gente tem uma queda substancial aqui do know your customer paraa formalização, tá? E aí eu comecei a fazer umas queries. Aqui é o exemplo da query baseada em step, tá?

  
  

### **01:08:01**

  

**Ronaldo Dias:** Eu tava brincando aqui com com select aqui e aí eu encontrei o motivo, é porque a gente tem bastante GRone mesmo, tá? Eh, Rayone negados mesmo é o motivo do da gente não passar tanto mais ali, tá? Não tá certo o controle do Zé, tá? Mas eu passo, eu tenho tanto, o Cláudio me ajudou a gerar, tá? Porque o Spectrum é meio chatinho de extrair dado dele do do esquema dos eventos. Então eu subi o árvore no cloud e pedi para ele gerar query para mim. Aí ele gerou a querer com listando todos os campos, porque não dá para usar asterisco no espectro. Você tem que determinar o campo específico que você quer. Aí tem todos os campos que existem no esquema do do AV, tá? Pode ser que não tá o mais atualizado de todos, porque eu sei que a gente atualizou bastante ali o o application updated, principalmente. Talvez vha a pena até eu refazer esse essa query ali jogando de novo o árvore lá pro cloud para pegar os campos novos,

**Renan Santos:** Вот

**Ronaldo Dias:** tá? Mas da foto do que eu gerei ali, que foi mais pro início da nossa iniciativa, já tem todos os campos listados, tá? Mas pro que a gente mais olha aqui que costuma ser step, step não teve mudança, eu acho.

  
  

### **01:09:18**

  

**Ronaldo Dias:** Então dá para usar tranquilo, tá? Eu mando no canal geral ali da tribo, tá?

**Renan Santos:** Eh, fechamos aqui. A gente teria daily agora, mas acho que dá paraa gente pular aí ou fazer a, tá? Se alguém tiver alguma dúvida de alguma tese, a gente discute assim e ou o show mais tarde, se acharem que precisa de uma C para uma polêmica. A princípio não vejo necessidade de um novo teste, tá? Não sei se vocês acham aí se a gente se vale passar de novo por experiência em algum momento. Eh, teste que eu digo assim em agenda, tá, com todo mundo aqui,

**Ronaldo Dias:** todo mundo, né? É, eu acho

**Renan Santos:** talvez na segunda-feira mesmo,

**Ronaldo Dias:** que

**Renan Santos:** já pensando em liberação da produção aí também.

**Ronaldo Dias:** é, eu acho que eu não sei, eu testaria isoladamente cada coisa e eu já ligaria em produção na segunda se a gente tiver testado tudo.

**Renan Santos:** Não

**Ronaldo Dias:** Eu acho que travar todo mundo assim numa agenda grande, eu acho que é,

**Renan Santos:** precisa

**Ronaldo Dias:** acho que não, não, não vale tanto não,

**Renan Santos:** mais.

**Mateus Alcova:** É,

**Ronaldo Dias:** viu?

**Mateus Alcova:** eu atualizei o end to end para eh subir ali os novos componentes, tá, galera?

  
  

### **01:10:24**

  

**Mateus Alcova:** Então, é possível de forma e e é engraçado que, cara, a lista no backofice já tá grande, tá? Porque ele tá gerando vários steps backofice e tá tá ficando enorme lá de tanto o edit executar na experiência, né? E aí dá para validar, cara.

**Ronaldo Dias:** Eh, acho que esse é um bom o o Vini mandou aqui no canal. Esse é um bom ponto, tá? Acho que talvez vale a gente montar um roteirinho de teste, galera, eh, pra gente organizar o que a gente já validou, o que tá com problema e o que falta testar, até pra gente explorar esses caminhos de não sucesso, né? Eh, talvez vha a pena a gente dar uma mexida no MOC depois pra gente pegar tipo um caminho misturado, sabe? Fui, fui insento de um, não fui insento de outro para validar o orchestrador.

**Gustavo Bertolino:** É a rejeição.

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** rejeição que ele fala, eu acho que é a rejeição e o o pin é isso.

**Ronaldo Dias:** se eu não fui aprovado ou fui penciado lá no backofice, esse tipo de coisa, né?

**Luiz Morais:** Isso eu acho legal também quem for testar,

**Gustavo Bertolino:** Oj.

**Luiz Morais:** se puder gravar a tela, colocar lá, porque de repente a gente pode perceberos alguns detalhes a mais, como a questão da nota lá, né?

  
  

### **01:11:32**

  

**Luiz Morais:** Eu tinha gravado, eu tinha até mostrado paraa Érica aí, pro pessoal aí, ninguém percebeu. A gente vendo aqui outra vez, acabamos percebendo

**Ronaldo Dias:** Boa.

**Renan Santos:** Valeu,

**Ronaldo Dias:** Eu eu vi no histórico, acho que até um detalhe pequeno, tá? Eh, todas as tarefas que eram antigas, elas estão com o nome friendly. as tarefas novas que a gente adicionou, tá, com o nome do step, especificamente. Acho que vale depois deve ter um depara lá no no backoffice. Talvez vha a pena a gente traduzir ali no Isso,

**Renan Santos:** Uhum. A gente comentou sobre isso,

**Ronaldo Dias:** mas é menos prioritário, tá?

**Gustavo Bertolino:** É,

**Ronaldo Dias:** Eu acho que é só um.

**Renan Santos:** né?

**Gustavo Bertolino:** a gente comentou sobre isso ontem. Tá

**Renan Santos:** Ah, tá.

**Gustavo Bertolino:** no

**Renan Santos:** A gente a gente fez um mapping ali de tarefas que não são prioridade pro dia 6, né? Coisas de melhoria que a gente poderia deixar para depois, mas considerando que a gente for finalizando aqui o que é prioritário, dá para puxar essas melhorias já, tá?

**Mateus Alcova:** Boa.

**Ronaldo Dias:** Boa, show de bola.

**Gustavo Bertolino:** Si.

  
  

### **01:12:18**

  

**Mateus Alcova:** M.

**Ronaldo Dias:** E provavelmente a gente vai sair com alguns inputs também eh do da reunião mais tarde com a Rafa da experiência. Acho que esse também é um outro ponto importante pra gente perseguir aqui. Eh, acho que a gente vai olhar tanto para elegibilidade como um todo, né, mais perfis, mas também para que a gente consiga converter bem os perfis que a gente tá adicionando aqui, tá? Eh, então pode ser que tá, a gente fecha um pacotinho da nossa entrega aqui, que seria paraa segunda, talvez de ter um olhar também para esses outros pontos pra gente ver na sequência, sabe?

**Vinicius Rodrigues:** Pô, a gente vai ter uma conversa mais tarde ali com o pessoal de risco para tratar o eh que as decisões, tanto automáticas quanto de backoffice devem ir paraa política de contrato. E a expectativa é que para alguma dessas análises, quando elas forem rejeitadas, a gente não rejeite o lead imediatamente e deixe para rejeitar quando ele for rejeitado na política de contrato. Ou seja, a política de contrato que vai dar que vai dar esse esse output final. Acho que eles sem eles estão querendo mitigar aquele ponto de não dar um feedback rápido pro usuário que ele foi descartado por aquela ação que ele acabou de fazer. Então a gente não descarta, apesar de o lit ser rejeitado em alguma etapa e deixa que a política de a política de contrato tome essa decisão final, tá?

  
  

### **01:13:41**

  

**Vinicius Rodrigues:** Então a gente é uma uma mudança que pode surgir aí dessa

**Ronaldo Dias:** Tá,

**Vinicius Rodrigues:** conversa.

**Ronaldo Dias:** mas eu só não colocaria como um blocker pra gente subir na segunda, tá? Porque na prática essa correlação ela não vai ser exata de tempo, porque como vai hoje tá sendo decidido via backofice,

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** vai ter um delay natural ali de fila de de atendimento, do tempo da pessoa analisar. Então, acho que é algo que daria pra gente subir como tá e melhorar depois, tá? Só meus 5 centavos aí.

**Vinicius Rodrigues:** Isso na é realmente agora não na

**Ronaldo Dias:** Eu não sei se eu tô nessa discussão que vocês vão ter.

**Vinicius Rodrigues:** prática não vai mudar nada. Eh,

**Ronaldo Dias:** Boa.

**Vinicius Rodrigues:** isso vai ficar mais em evidência quando as os processos automáticos estiverem mais rápidos e e passarem a rejeitar. Daí o usuário já teria esse feedback rápido ali de que ele foi rejeitado por aquele documento. Então acho que não, realmente não é bloque para pra semana que vem. Mas a gente vai alinhar esse ponto com risco também, tá? Ô Ronaldo eles sempre pegam nesse pé em relação a a a nunca deixar claro pro usuário e a gente alinha com eles agora que não vai ficar tão tão visível assim, né?

  
  

### **01:14:45**

  

**Vinicius Rodrigues:** A experiência da forma que tá.

**Ronaldo Dias:** Boa.

**Renan Santos:** É, eu vejo um pouco a diferença na prática. Porque o o cliente a gente acho que o problema maior é o esquema de backoffice a em que a pessoa, sei lá, fez renda e residência, por exemplo, e tá com a vistoria pendente, a gente vai gerar tescas de backoffice para renda e residência. Se ele for rejeitado por renda nesse cenário, antes de terminar a tarefa, a gente já descartaria a proposta hoje, né? Pela regra que a gente tem, mesmo que ele não tenha feito a vistoria, a gente já geraria um descarte. Aí seria um problema que é o que você comentou, ele pode saber que, ah, beleza, foi rejeitado, então foi por causa de renda porque sei lá, eu só subi renda e parei, então eu sei que foi aqui que parou, poderia ter essa dedução, né? Eh, isso resolveria. Só que a gente teria um problema futuro de experiência que é relação a se eu esperar ir tudo para contrato e a pessoa tem as três para fazer, por exemplo, eu posso pedir para ele fazer o refluxo de um negócio, pedir para ele fazer o refluxo do outro e aí no terceiro eu vou bloquear ele.

  
  

### **01:15:42**

  

**Renan Santos:** Só que daí ele tá fazendo refluxo ainda que ainda tá ativo, ele vai terminar isso, vai para office, eu já saberia que ele poderia ser descartado, o usuário tá ali ainda fazendo, subindo documento, gerando coisas,

**Ronaldo Dias:** a gente a gente posterga um custo que a gente poderia matar naquele momento.

**Renan Santos:** sabe isso? Então acho que

**Ronaldo Dias:** Eu acho que esse é um tradeoff bom. Eh, tem que ver o argumento também.

**Renan Santos:** é

**Ronaldo Dias:** Acho que vale discutir ali o argumento deles se eles querem essa informação no crio, se esse é o motivador.

**Vinicius Rodrigues:** Isso.

**Ronaldo Dias:** Pode ser esse um ponto.

**Renan Santos:** esse,

**Vinicius Rodrigues:** Eles querem ter o histórico.

**Renan Santos:** esse é um desses.

**Vinicius Rodrigues:** Eles querem ter o histórico no criel.

**Ronaldo Dias:** É. tem formas diferentes de fazer isso que não seja enviando paraa política de contrato,

**Vinicius Rodrigues:** Isso.

**Ronaldo Dias:** sabe? Eh, eles poderiam consultar a informação do decisões assistidas, por exemplo,

**Gustavo Bertolino:** É via driver, por exemplo,

**Ronaldo Dias:** via driver.

**Gustavo Bertolino:** driver lá.

**Ronaldo Dias:** Eh, e aqui acho que basta até voltando eu aproveitar aqui quando o Edu voltar de férias, eu nem vi se ele voltou ainda, que essa semana tá mais corrida. Vou puxar um papo eu, você, o Aurélio, o Edu, pessoal de Motores, para discutir essa questão dos drivers, porque, por exemplo, ó, esse é um cenário que a gente tá esbarrando, por exemplo, eventualmente, né?

  
  

### **01:16:45**

  

**Ronaldo Dias:** Eh,

**Eduardo Maçan:** Volta

**Ronaldo Dias:** volta segunda-feira. Boa.

**Eduardo Maçan:** segunda-feira.

**Ronaldo Dias:** Perfeito. O, se o time de motores falar assim: "Ah, precisamos do dado das decisões assistidas, tá? Isso a gente tem na LAP, só que requer um ajuste no driver. O que a gente resolveria em um em horas de desenvolvimento aqui mandando como input na política, vira uma demanda de duas semanas para transunion ajustar o driver.

**Luiz Morais:** Dessa vez mesmo se Crush não tivesse feito um bypass para enviar GRON,

**Ronaldo Dias:** Então,

**Luiz Morais:** tava bloqueada essa entrega 16 ainda, né?

**Ronaldo Dias:** então assim, eu eu vou eu puxei um pouco a conversa antes ali no numa reunião com a Miriam,

**Gustavo Bertolino:** Yeah.

**Ronaldo Dias:** né? Eh, ela disse que esse já é um problema que eles já estão tentando enfrentar uns dois anos já de tentar contornar essa questão dos drivers. Então, o que eu talvez vou pôr na mesa é ou a gente pensa numa solução melhor ou a gente muda um pouco o caminho de arquitetura. de reduzir um pouco a dependência de driver e realmente aceitar que as coisas têm que ser por input, porque senão a gente limita muito agilidade. Coisas surgem, né, que nem surgiu essa essa demanda que a gente teve agora de mandar para política.

  
  

### **01:17:53**

  

**Ronaldo Dias:** E se a gente for seguir o guideline de usar driver, a gente posterga uma uma mudança que deveria ser coisa de horas para duas semanas, né? Então esse é o ponto que eu

**Eduardo Maçan:** Quem é o quem é o a pessoa eh é o Edu que tá à frente da da design

**Ronaldo Dias:** vou,

**Eduardo Maçan:** arquitetural ali em

**Ronaldo Dias:** eu acho que ele tá na mais à frente de frame risk e de certa forma de um pouco do direcional ali com

**Eduardo Maçan:** motores,

**Ronaldo Dias:** motores. Esse direcional dos drivers eu acho que vem mais de motores, tá?

**Eduardo Maçan:** tá?

**Renato Filippelli:** Ja.

**Ronaldo Dias:** Por isso que eu vou envolver o Gustavo noco ali, talvez o Flávio, não sei, tá?

**Eduardo Maçan:** aquela ideia que a gente tava discutindo de de repente ter assim uma meio que um um canhão, né? Ter tudo tudo entregue e a gente trabalhar só no no nos dados não não

**Ronaldo Dias:** Eh, pelo que a galera me explicou,

**Eduardo Maçan:** funcionaria.

**Ronaldo Dias:** o crio, ele não trabalha com objetos complexos, então ele tem campos fixos nos drivers. Então, vamos dizer que eu tenho campo um, campo dois, campo três, campo quatro. E é, e é isso, é chave valor. Então, mas tem, eu pensei numas soluções meio gambiarrentas aqui, eh, de, sei lá, a gente pode ter um driver com campo um,

  
  

### **01:18:58**

  

**Gustavo Bertolino:** Ja.

**Ronaldo Dias:** campo dois até o campo 100. O crioo fala o que que ele na hora de chamar, fala o que ele quer no campo um, no campo dois e no campo três. E a gente devolve esse campo populado, sabe? Fica genérico e pro crio funcionaria mesmo para essa restrição de

**Eduardo Maçan:** Eh

**Ronaldo Dias:** estrutura. O o Flávio me trouxe que a Transú tem um certa resistência com isso, que eu acredito que eles ganham dinheiro criando drivers pra gente. Então não é de todo o interesse deles que isso fique muito transparente, sabe?

**Eduardo Maçan:** Ah, bom. Mas aí me desculpe,

**Ronaldo Dias:** Aí

**Eduardo Maçan:** aí é aí a gente vai ter que levar um pouco o tom de voz e

**Ronaldo Dias:** complica.

**Eduardo Maçan:** entrar com o cliente sem tem sempre razão ali, se é possível fazer eh eles fazerem corpo mole porque porque para ele seria uma

**Ronaldo Dias:** Eles alegam que é o modelo de negócio deles ter essa customização pro cliente e tudo mais.

**Eduardo Maçan:** eh

**Ronaldo Dias:** Um pouco que o Flávio trouxe.

**Luiz Morais:** Eles vão monetizar menos agora.

**Ronaldo Dias:** É o pior argumento,

**Eduardo Maçan:** eu acho que essa de todas foi a menor é tipo

**Ronaldo Dias:** né?

**Eduardo Maçan:** a o argumento de menor peso que eu já vi na vida.

  
  

### **01:20:04**

  

**Eduardo Maçan:** Tipo, chega lá numa reunião pro Sérgio e fala isso. Ah, não, porque o o fornecedor não quer fazer uma solução que a gente tá propondo porque a gente vai pagar menos para eles. Cara,

**Ronaldo Dias:** É aí.

**Eduardo Maçan:** acho que a gente como cliente tá na obrigação de tentar pagar menos pros fornecedores, entendeu? a gente não faz isso. Eh, e o fornecedor também,

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** se se existe uma possibilidade técnica que viabiliza o nosso trabalho, eles também deveriam fazer. Aí assim, sai do da questão técnica, entra numa questão relacional importante ali. Então, cara, se vamos não,

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** óbvio, não vamos colocar todas as nossas fichas na mesma aposta, mas vamos explorar essas possibilidades.

**Ronaldo Dias:** É porque, sei lá, se o crio suportasse objetos complexos, lista, um Jason, alguma coisa do tipo, a gente conseguiria criar um driver mais genérico e mandar qualquer coisa lá e o crivo trabalhar em cima disso com mais facilidade, né? Então, mas é uma discussão mais ampla, tá? Eu vou puxar todo mundo que tá envolvido. O Renato toca a mão dormente ali, coitado, ansioso para falar,

  
  

### **01:21:12**

  

**Eduardo Maçan:** Ear

**Ronaldo Dias:** deixar ele falar, mas é um assunto que a gente deve explorar um pouco mais, tá? tá me incomodando bastante essa questão, esse esse delay que a gente gera sempre que a gente precisa mandar alguma coisa pro crio agora, tá?

**Eduardo Maçan:** Combinado. M.

**Renato Filippelli:** Eh, eu acho Acho que a gente tem que antecipar quando tem alteração de driver. A gente tá alterando driver porque tá criando uma nova arquitetura e tá disponibilizando as informações no driver. Então, em algum momento a gente vai ficar no linear que não vai precisar mais fazer isso. É só o time de motores fazer assim. Mas pensando em plataforma, a gente já tem a estrutura pensada no nosso lado. A gente poderia antecipar a criação desse driver, sabe? Eu acho que é, talvez você pensa a forma como a gente tá priorizando a as demandas com motores. Eu entendo que daria para importar antecipar esse tempo de drivers logo no começo, sabe? Mas é um tem n possibilidades. Eu eu acho que essa atuação de para drivers facilita para motores. Então por isso que a arquitetura tá dessa forma,

**Ronaldo Dias:** Sì.

**Renato Filippelli:** mas a gente consegue de alguma forma minimizar esse tempo quando a gente fala de da transúnel tá pendente de alguma coisa assim.

  
  

### **01:22:18**

  

**Renato Filippelli:** Yeah.

**Ronaldo Dias:** É, mas eu tenho tenho receio quando a gente começar evolução mais evoluções de produto,

**Renan Santos:** Boa.

**Gustavo Bertolino:** Ah.

**Ronaldo Dias:** mesmo se essas dependências ainda não vão continuar, Renato, acho que essa é minha preocupação também,

**Renan Santos:** É, nesse caso é um campo novo, né? É um campo novo que a gente tem que enviar pra política. É um campo que o driver ainda não tem. Eh, teria que passar pelo processo. É um campo que o driver não disponibilizou quase quase 100% assim,

**Gustavo Bertolino:** Угу.

**Renan Santos:** né, de certeza, né, que ele não conseguiria pegar essa informação de outra forma. Então, acho que esse é o é o ponto porque ele não tem inteligência lá, né? Você tem que ter inteligência antes para gerar o campo já com a resposta inteligente e só consumir. Não dá para passar tipo um campo de status. Por exemplo, se ele se ele conseguisse ler steps, ele poderia pegar se determinar step tá com status tal concluir. Só que eles não tm como ter essa lógica, né? A gente tem que fazer isso, sempre fazer isso para mandar para lá nesse desse exemplo aqui. Mas enfim, acho que vale ter essa conversa três três aí.

  
  

### **01:23:08**

  

**Renan Santos:** Eh, eu vou precisar sair também, tem a próxima ali com o pessoal para falar justamente do do aí que tá sendo conversado na nas mensagens aqui, tá? Eh, mas o ponto lá que eles querem, tá? Não sei bem qual que é a se tem que ser dessa forma, tá? Mas dando dando um resumão do que a gente estava conversando aqui, eles querem que a política de contrato receba o status da conclusão ali da tarefa de BOPS, se foi, seja rejeitado ou seja aprovado para eles terem esse controle, tá? Aí eu não sei se tem que ser especificamente na política de contrato ou se qualquer política que detém esse resultado serviria. Só que eu vi que você estava falando que tem a política específica ali de cada um,

**Gustavo Akira Uekita:** Угу.

**Renan Santos:** só que não é bem isso, né? Porque essa política pode dar greyzone, gerar uma tarefa de backoffice e ele ser descartado na tarefa de backoffice. Eles querem que isso vá para uma política que seria a política de contrato para ficar registrado ali que esse na política de contrato que ela testou e o retorno dela foi rejeição porque foi rejeitado na TRF BCOPS. Algo nessa linha aí é isso que eu tava na dúvida se no caso de PRUST, os componentes de renda e residência a gente já tava fazendo essa integração com a política de contrato.

  
  

### **01:24:12**

  

**Vinicius Rodrigues:** Tur

**Renan Santos:** Imagino que não. Então, né? Boa.

**Luiz Morais:** Aqui ainda tem informações mais atualizadas.

**Renato Filippelli:** É só para não cair Ah.

**Luiz Morais:** quiser

**Gustavo Akira Uekita:** Basicamente o que que acontece?

**Luiz Morais:** complementar.

**Renan Santos:** Beleza.

**Gustavo Akira Uekita:** a gente fez a integração com a política de documentos, né, que a gente tem a política de documento de renda e residência, mas a gente não tem nenhum tipo de resultado em trust em relação à decisão do backoffice. Então a gente realmente não tá disponibilizando isso no driver que a gente tá fazendo. Realmente qual transúnion.

**Renan Santos:** Boa. É, acho que resultado da política eles já conseguiriam pegar, tá? na crível, se a política aprovar automaticamente,

**Gustavo Akira Uekita:** Hum.

**Renan Santos:** ficaria meio redundante eu copiar esse resultado e passar paraa política lá. Acho que o ponto deles ali é sobre backofice, mas a gente vai entender com eles certinho se esses casos de backofice também é necessário ou se, enfim, se seria só para para análises automáticas ali, tá? Mas enfim, só queria saber se já tinha feito integração, porque daí provavelmente eles vão querer com as três componentes ali, se for necessário, mas depois a gente

  
  

### **01:25:08**

  

**Renato Filippelli:** Tô entendendo que isso é uma capacidade de low application mais genérico.

**Renan Santos:** alima

**Gustavo Bertolino:** É,

**Renato Filippelli:** Pode,

**Gustavo Bertolino:** eu entendo que é do driver da lap que isso poderia ficar

**Renato Filippelli:** pode ser para alguma coisa

**Renan Santos:** isso.

**Gustavo Bertolino:** disponível.

**Renan Santos:** Se fosse driver, é, se fosse driver,

**Renato Filippelli:** mais.

**Renan Santos:** a gente teria que ter um campo de tarefa de renda, eh, status dela, né? Tarefa de renda. O status dela qual foi? Foi aprovado, rejeitado e são três campos. Prenda, residência, vistoria. Eles poderiam consumir nesses três campos do driver. Eh, se a ideia do driver não for viável por conto de prazo, seriam inputs na política. A gente teria que enviar o input disso, que é o pior cenário. Pô, é exatamente isso que a gente não

**Renato Filippelli:** É isso. Contra

**Gustavo Bertolino:** que não faz sentido porque a gente já tem o driver da Lap e é tipo é justamente para não ter esses gargalos

**Renan Santos:** queria.

**Renato Filippelli:** arquitetura.

**Gustavo Bertolino:** de imputar políticas específicas, né?

**Renan Santos:** Isso. E o e o ponto que o Ronaldo trouxe é exatamente isso, cara.

  
  

### **01:25:53**

  

**Renan Santos:** Se eles falarem pra gente agora ali, cara, eu preciso disso já no dia 6. Tem que ser assim. a gente e a gente quiser fazer do jeito certo, seria via driver, a gente não consegue fazer no dia 6. Então esse

**Ronaldo Dias:** que apesar do driver existir, esse campo não tá mapeado lá no

**Renan Santos:** eu

**Ronaldo Dias:** crio.

**Renato Filippelli:** Mas aí deveria ter sido conversado antes.

**Ronaldo Dias:** É, não concordo. É, é um problema que daria pra gente ter discutido antes, mas tudo surge,

**Gustavo Bertolino:** Ja.

**Renan Santos:** isso, mas eu exato.

**Ronaldo Dias:** surgiu agora pra gente.

**Renan Santos:** Mas eu dei um exemplo,

**Renato Filippelli:** meio do caminho,

**Renan Santos:** tá?

**Renato Filippelli:** né? Acho que é meio no caminho.

**Renan Santos:** Isso. Mas eu eu dei um exemplo,

**Gustavo Bertolino:** Ja.

**Ronaldo Dias:** Yeah.

**Renan Santos:** eu não acho que eles vão falar que putz, obrigatoriamente tem que ter isso. É coisa nova, eles sugeriram, vai ser melhor assim, mas não é um blocker, tá? É bem provável que a gente consiga alinhar com eles ali para deixar isso pro futuro e fazer via driver mesmo, caminho certo. Fechou? Valeu, pessoal.

**Ronaldo Dias:** Valeu,

**Renan Santos:** Até a próxima aí.

**Ronaldo Dias:** galera.

**Gustavo Bertolino:** Próximo.

**Gustavo Akira Uekita:** pessoal.

**Mateus Alcova:** Valeu,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Tem Так.

**Mateus Alcova:** pessoal.

**Renato Filippelli:** Parabéns,

**Mateus Alcova:** Abraço.

**Renato Filippelli:** né, pessoal?

**Mateus Alcova:** Top, top.

  
  

### **A transcrição foi encerrada após 01:26:49**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr