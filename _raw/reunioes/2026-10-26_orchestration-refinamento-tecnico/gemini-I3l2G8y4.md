# **ð Observações**  

 out. 26, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjEwMjZUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?usp=drive_web&tab=t.zh0qb1f15xh0) 

  
  

### **Resumo**

Reunião de alinhamento sobre arquitetura e migração de tags para novos fluxos de crédito  
  
**Investigação de falhas e tags**  
Equipe identificou problemas em consultas de aplicações e discutiu conceitos de leads de repetição e cross sell.  
  
**Arquitetura da nova etapa**  
Decidiu-se criar uma etapa dedicada para coleta de tags e exclusão de seguros do escopo inicial.  
  
**Padronização e nomenclaturas**  
Participantes discutiram a padronização de nomenclaturas de tags e a execução em paralelo no orquestrador.

  
  

### **Decisões**

## **Alinhada**

  - **Criação de etapa workflow para tags** Criação de uma etapa dedicada no workflow antes da análise de crédito para buscar e gravar as tags de cross-sell na LAP, enviando-as como input para a política.
  - **Escopo inicial limitado apenas a tags** Definição de que o escopo inicial abrangerá apenas as tags, excluindo saldo e parcelas devedoras.
  - **Comportamento padrão de erro na etapa** O sistema deve reter o fluxo em caso de erro na obtenção da segmentação, exigindo reprocessamento manual em vez de seguir sem a marcação.
  - **Suporte a lista de tags** Ajuste para que o endpoint aceite uma lista (array) de tags para envio múltiplo.
  - **Status concluído para nova etapa** Definição do status da etapa de coleta de tags como concluído (completed) por se tratar de uma rotina de coleta e não de uma decisão.
  - **Execução paralela da etapa de tags** Execução da etapa de computação de tags em paralelo com a etapa do Bacen logo após a criação da LAP.
  - **Posicionamento da computação de tags no orquestrador** Ficou definido que a computação de tags será realizada no orquestrador em vez de ser embutida na criação da LAP.
  - **Meta de latência para etapa paralela** Foi estabelecida a meta de latência máxima de um segundo para a etapa paralela de tags no orquestrador.
  - **Padrão de nomenclatura para tags de crossell** Definiu-se que o termo 'crossell' será utilizado como prefixo principal e o termo 'new' será substituído por 'active' na estrutura das tags.

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Alterar PR de Tags: Modificar o pull request para que o endpoint aceite uma lista de tags em vez de um único item. Esta alteração deve suportar o formato de array para o envio de dados.
  - \[Renan Santos\] Enviar Documentação TopAP: Compartilhar o link do sistema TopAP para que os membros da equipe possam consultar como o funcionamento atual de repetição é executado.
  - \[Maria\] Refinar Demanda: Assumir a liderança do refinamento da nova demanda de tags, utilizando o contexto técnico já apresentado pelo time.
  - \[Renan Santos\] Atualizar Descrição Épico: Atualizar a documentação do épico no Confluence com as informações detalhadas sobre a implementação das tags e o fluxo de trabalho discutido.
  - \[Renan Santos\] Atualizar Documentação: Atualizar a descrição do épico e criar uma spike no Cloud com base nas definições clarificadas durante a reunião.
  - \[Mari\] Finalizar Tarefas: Finalizar as tarefas do épico após a conclusão da spike técnica.
  - \[Renan Santos\] Desenhar Fluxo: Solicitar a criação de um desenho de fluxo mais claro e detalhado para a esteira.
  - \[Mariana Munari\] Analisar latência: Verificar o tempo de resposta do endpoint Luan para garantir que a latência esteja dentro do limite de 1 segundo.
  - \[Mariana Munari\] Ajustar nomenclatura de tags: Alterar o padrão das tags utilizando o prefixo Crossell e substituindo o termo New Asset pelo termo Active.
  - \[Mateus Alcova\] Enviar padrões de nomes: Encaminhar para Mariana a tarefa ou o documento referente aos padrões de nomenclatura de passos definidos anteriormente.
  - \[O grupo\] Investigar consignado legado: Verificar se o consignado antigo ainda está em operação e como ele impacta as chamadas para a API de crédito.

  
  

### **Detalhes**

**Investigação de Falhas em Aplicações de Leads Recentes**: A pessoa participante Ronaldo Dias relata que encontrou um problema em consultas de aplicações do núcleo de leads a partir do dia 22, onde o fluxo de orquestração de lap (\`lap orchestration flow\`) aparece como falso e o identificador da aplicação de lap (\`lap application id\`) está vazio. A pessoa participante Vinicius Rodrigues e a pessoa participante Renan Santos discutem se o cenário indica um erro de registro ou uma alteração recente no fluxo, visto que esses dados servem para correlacionar e posicionar o lead na linha do tempo ([00:01:14](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.fzwx13qrlhdc)) ([00:06:46](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.1konheudg3lr)).

-----

**Busca por CPF no Núcleo de Pessoas**: A pessoa participante Ronaldo Dias menciona que tentou buscar sem sucesso por placa no backoffice e planeja cruzar os dados com a tabela de pessoas do núcleo utilizando o CPF do solicitante ([00:04:31](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.navp6oqt9zph)). A pessoa participante Gustavo Bertolino aponta que os dados de pessoa ficam normalizados em uma tabela própria (\`person\`) e não desnormalizados na aplicação ([00:05:54](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.poywjrkia2ov)).

-----

**Análise de Status de Orquestração e Fallback**: A pessoa participante Renan Santos e a pessoa participante Vinicius Rodrigues debatem os status de fluxo e o comportamento do application ID em fluxos de fallback e esteiras alternativas ([00:07:41](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.meejzvyadxnr)). A pessoa participante Ronaldo Dias filtra os registros e obtém inicialmente duzentos e quinze registros, refinando posteriormente para nove ocorrências para investigar o descarte e o retorno à esteira antiga ([00:04:31](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.navp6oqt9zph)) ([00:11:17](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.3thk67bxv7su)).

-----

**Conceito de Leads de Repetição e Cross-sell**: A pessoa participante Renan Santos apresenta a pauta central sobre leads de repetição, classificados como aqueles que já possuem ou tiveram contrato ativo com a Creditas no mesmo produto ou em outros produtos (cross-sell) ([00:12:14](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.k4m0d0lelj48)). No mesmo produto, existem três derivações na esteira antiga: top-up (contrato ativo com mesma placa/pessoa), segunda garantia (contrato ativo com placa diferente) e quitado (sem contrato ativo) ([00:13:15](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.es6w2c1lwlwx)).

-----

**Processamento e Análise de Crédito para Clientes Internos**: A pessoa participante Renan Santos explica que fichas de repetição são criadas do zero pela pessoa cliente e passam por todas as validações e análises de crédito completas. A pessoa participante Mateus Alcova indaga sobre a mudança de veículo, e a pessoa participante Renan Santos esclarece que a vantagem reside no histórico conhecido de cliente, enquanto a análise de crédito combina dados externos do Bassem com dados internos para verificar o comprometimento de renda ([00:14:59](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.s57y6z6y2f7t)).

-----

**Mapeamento de Tags para a Nova Esteira**: A pessoa participante Renan Santos detalha a proposta de nomenclatura de tags para a nova esteira, utilizando prefixos como \`new asset\` para novas garantias, \`paid off\` para quitados, e \`cross sell\` para os demais casos ([00:17:52](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.o5jjfqvdsj94)). A implementação buscará dados no serviço de empréstimos (\`loans/service\`), onde propostas pagas geram cópias para rastrear contratos ativos e histórico de pagamentos ([00:19:13](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.t9j28m3jhch5)).

-----

**Exclusão de Seguros e Produtos Específicos do Escopo Inicial**: A pessoa participante Renan Santos e a pessoa participante Mateus Alcova abordam produtos sem garantia ou sistemas legados, como antecipação de salário e seguros ([00:20:08](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.rg88fobd7c3p)). Fica decidido que a integração com o sistema de seguros ficará de fora do escopo inicial por não operar na mesma dinâmica de tags de repetição e exigir chamadas adicionais complexas ([00:21:05](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.7x3mt9c96mbp)) ([00:36:06](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.ot5u6jtznu7o)).

-----

**Criação de Etapa Dedicada para Coleta de Tags**: A pessoa participante Renan Santos explica que a arquitetura exigirá a criação de uma etapa (\`step\`) anterior à análise de crédito no fluxo do produto para buscar informações no serviço de empréstimos, calcular as tags, gravá-las na lap e passá-las como parâmetro de entrada para a política de crédito ([00:22:52](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.pxjuawe8y5uo)) ([00:26:29](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.fnd0p4ypylam)).

-----

**Justificativa da Solução Temporária com Envio via Input**: A pessoa participante Renan Santos relata que o motor de crédito encontrou limitações técnicas para consultar diretamente os dados de empréstimos, solicitando que a equipe envie as tags explicitamente como parâmetro de entrada. A expectativa de longo prazo é que o motor realize essa consulta diretamente, tornando esta etapa temporária ([00:24:45](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.79pfvoxi3sdp)).

-----

**Tratamento de Erros e Comportamento em Falhas de Consulta**: A pessoa participante Gustavo Bertolino e a pessoa participante Renan Santos discutem o comportamento caso ocorra uma indisponibilidade na consulta ao serviço de empréstimos ([00:28:02](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.k8md7vh0cchz)). A pessoa participante Renan Santos determina que a etapa deve falhar e travar o fluxo para evitar o envio de dados incompletos ou o aumento indevido do volume de análises manuais na mesa ([00:29:06](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.kdw814kg6glb)) ([00:47:28](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.1o4zdkm3klcp)).

-----

**Suporte a Lista de Tags no Endpoint**: A pessoa participante Mateus Alcova e a pessoa participante Renan Santos discutem o endpoint de adição, decidindo que o sistema deve aceitar um arranjo (\`array\`) de tags para contemplar casos em que a pessoa cliente possua múltiplos perfis ou produtos ativos ([00:31:47](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.og74xjklfjfm)) ([00:38:11](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.zh5nzrpbjwou)).

-----

**Definição dos Estados Possíveis da Etapa de Coleta**: A pessoa participante Gustavo Bertolino e a pessoa participante Vinicius Rodrigues questionam os estados da nova etapa, e a pessoa participante Renan Santos conclui que, por se tratar de uma coleta de dados e não de uma decisão de negócio, os estados devem ser apenas pendente (\`pending\`) e concluído (\`completed\`), descartando aprovação ou rejeição ([00:41:46](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.cy288a3666kf)).

-----

**Exibição de Tags no Backoffice**: A pessoa participante Renan Santos, a pessoa participante Mateus Alcova e a pessoa participante Vinicius Rodrigues discutem a exibição das tags no backoffice ([00:43:08](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.ipjdi12p1zko)). A pessoa participante Mateus Alcova aponta que será necessário um depara para nomes amigáveis voltados à equipe comercial, e a pessoa participante Vinicius Rodrigues ressalta a necessidade de alinhar a ordem e a cor de exibição com as tags já existentes ([00:43:54](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.qyneh8ljs6nr)).

-----

**Execução em Paralelo da Etapa de Coleta**: A pessoa participante Vinicius Rodrigues sugere que a etapa de coleta de tags execute em paralelo com a etapa do Bassem para otimizar o tempo de processamento ([00:52:21](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.ffeqdj802wqg)). A pessoa participante Renan Santos confirma que, por não possuir dependência direta do Bassem, a execução em paralelo reduz o tempo total de processamento, embora continue bloqueante para a análise de crédito ([00:53:05](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.2riulpghknkp)).

-----

**Identificação de Ativos e Tratamento de Leads Top-up**: A pessoa participante Renan Santos e a pessoa participante Vinicius Rodrigues abordam a utilização da placa do veículo para identificar ativos em empréstimos de automóveis e o tratamento de leads top-up ([00:54:34](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.b22a5yp7ytn0)). A pessoa participante Renan Santos esclarece que leads identificados como top-up legítimos no fluxo correto devem ignorar a geração de tags extras, enquanto o motor de política (PQ) deve barrar o envio incorreto de leads de repetição pelo canal incorreto ([00:56:26](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.1j5dq5w21nkz)).

-----

**Tratamento de Links e Reestruturação de Leads**: Renan Santos explicou que o RDA deixa de ser alimentado diretamente pela lista e que o link top é criado via campanha, não passando por fluxos incorretos. O problema apontado por Renan Santos foi como tratar esses links e direcioná-los para o ecto, exigindo uma reestruturação do processo ([00:59:49](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.3vleeum7bp9c)). Ficou acordado que, ao pegar o spike, a equipe deve avisar caso haja dúvidas ([01:00:32](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.oad4l1glikv0)).

-----

**Definição de Tags e Validações em Fluxos de Leads**: Gustavo Bertolino questionou se o lead top seria ignorado e se isso determinaria o fluxo, ao que Renan Santos respondeu que não haverá variação de fluxo para nenhum dos dois leads por enquanto ([01:00:32](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.oad4l1glikv0)). Renan Santos detalhou que dados como renda e residência não precisariam ser validados novamente caso exista um contrato ativo para uma placa nova ou um cross-sell recente de home, dependendo da decisão da unidade de negócios, embora o processo atual passe por todas as etapas ([01:01:39](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.cbxibkz2nbbx)).

-----

**Decisão sobre a Criação da Step de Computação de Tags**: Vinicius Rodrigues questionou o motivo de criar uma etapa separada para a computação de tags em vez de integrá-la à criação da LAP, conforme planejado inicialmente. Renan Santos leu a explicação enviada por Renato, justificando que a simulação de empréstimo chama o mesmo ponto final (endpoint) e que a criação da LAP faz parte da entrada da plataforma, enquanto as tags de cross-sell são regras de negócio específicas ([01:02:25](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.wrb5irfisoh2)) ([01:06:38](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.fux7s3xlbc4r)). Vinicius Rodrigues e Gustavo Bertolino debateram se a criação da LAP poderia embutir a segmentação, mas o consenso liderado pelas explicações trazidas por Renan Santos foi de manter a etapa separada por questões arquiteturais e de separação de fluxos ([01:03:18](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.jh3u6dxn1yut)) ([01:05:11](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.yz9o7amm40u6)).

-----

**Impacto de Latência no Orquestrador**: Mateus Alcova questionou se a execução em paralelo da autorização base com a etapa de tags no orquestrador aumentaria o tempo de espera do usuário na tela de processamento ([01:07:22](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.1f7jyxnio49j)). Gustavo Bertolino e Renan Santos avaliaram que o impacto na latência seria pequeno, estipulando uma meta máxima de um segundo, enquanto Vinicius Rodrigues recomendou verificar o tempo de resposta do ponto final do sistema de empréstimos (Luan) para evitar atrasos superiores a cinco segundos ([01:08:17](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.vqlcs5w06b97)).

-----

**Fontes de Dados, Legado Dexter e Reusabilidade**: Renan Santos e Mateus Alcova discutiram as chamadas feitas para aquisição e empréstimos, levantando dúvidas sobre sistemas legados ([01:09:17](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.8bomvvbdxvau)). Ronaldo Dias introduziu o histórico do sistema legado de benefícios "Dexter", desenvolvido em PHP na época da Credit, o qual ainda é utilizado para consignados antigos ([01:10:38](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.gadkr6gdw5y0)). Vinicius Rodrigues sugeriu implementar as consultas de forma extensível para garantir a reusabilidade do código entre diferentes unidades de negócios ([01:13:10](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.ha6eyf9dcurb)).

-----

**Padronização e Alteração na Nomenclatura de Tags**: Renan Santos propôs remover o prefixo "crosssell" de todas as tags para simplificar a nomenclatura ou estruturar com o grupo como prefixo principal, como \`crosssell active produto\` e \`crosssell paid off produto\` ([01:14:17](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.3xf4eu18byqt)) ([01:18:17](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.t8xa8nfst2pj)). Gustavo Bertolino, Mateus Alcova e Renan Santos discutiram a semântica dos enuns, decidindo substituir o termo "new asset" por "active" para refletir clientes com produtos ativos, mantendo a clareza para o motor de políticas sem sobrecarregar o back-office ([01:16:08](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.4to68ie1m0rx)) ([01:18:17](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.t8xa8nfst2pj)).

-----

**Próximos Passos e Alinhamentos Futuros**: Renan Santos orientou Mariana Munari sobre a divisão do trabalho, indicando que as alterações no fluxo são rotineiras e simples, enquanto o desafio maior será compreender as regras de segmentação da aplicação legada de topo ([01:23:41](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.jekz4p2nhy6m)). Por fim, Renan Santos lembrou a equipe sobre a reunião de alinhamento e retrospectiva agendada para quarta-feira às 17 horas ([01:24:44](https://docs.google.com/document/d/1v_n2cy4_vkTSLV7Wvx_qsS0uAG8EDsuakZwI3l2G8y4/edit?ouid=108913238464406425154#heading=h.wxulxxx58jql)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HXAfYjHvCz3cDOoGVA6hDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 26, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:01:14**

  

**Vinicius Rodrigues:** Bom dia, boa tarde,

**Mateus Alcova:** Boa tarde, galera. Eh, deu um pico de energia aqui. Desculpa, galera. Caiu a internet.

**Renan Santos:** voltou já ou tá No.

**Mateus Alcova:** Voltou. É, tava aguardando votar, mas demorou uns 3 minutos ali, eu acho. Так.

**Renan Santos:** Acabei de montar, nem li, tá? Talvez eu vá por ele, talvez eu vá pela Doc do Conin. Deixa eu ver se aqui. Угу.

**Ronaldo Dias:** Tarde,

**Vinicius Rodrigues:** Tard

**Ronaldo Dias:** Enquanto o Renan tá concentrado aí, deixa eu aproveitar que talvez o Vini manja. Eh, Vini, fiz a querer lá para pegar da application do core do lead.

**Vinicius Rodrigues:** Угуm.

**Ronaldo Dias:** Eh, só que eu achei curioso, eu achei vários clientes com orchestration, pera aí, como é que é o nome do mesmo? Eh, Larp Orchestrator Flow igual a false. Só o valor da low application de zerado. Tem algum cenário específico? Será que a gente deriva antes de ter criado o application?

**Vinicius Rodrigues:** pensando o certo é porque o esperado era ter a L application preenchida junto com o a flag, né?

  
  

### **00:03:30**

  

**Vinicius Rodrigues:** Quando o LED é derivado para este nova. Agora, por que que tá vazio? Será que a gente será que a gente tá limpando esse esse esse valor? Tem que olhar o Lu application de

**Renan Santos:** Qual o campo que tá vazio?

**Ronaldo Dias:** Ja.

**Renan Santos:** Privado que não manda um application de Mas tem. Todos estão assim ou não?

**Vinicius Rodrigues:** lá.

**Ronaldo Dias:** Cara, do dia 22 para cá, todos,

**Vinicius Rodrigues:** Ah,

**Ronaldo Dias:** mas eu peguei um preenchido num range mais amplo.

**Vinicius Rodrigues:** eita.

**Ronaldo Dias:** Peguei um preenchido.

**Vinicius Rodrigues:** Sim. Vou ver se a gente mudou alguma coisa. Угуm.

**Renan Santos:** A gente, a única mudança que a gente fez recente lá no no nessa parte do core ali e tal, teve uma que a gente mexeu que não é necessariamente nesse fluxo, que foi o até o Gustavo também pode confirmar que da naquela telinha lá para criar o lead na mão lá no MDO, tá? Então não deveria ter relação com isso aí. E acho que o time de pap talvez tenha feito alguma coisa, cara,

  
  

### **00:04:31**

  

**Ronaldo Dias:** Hum.

**Renan Santos:** para por ser pós pequo deles ali e tal.

**Ronaldo Dias:** Eu vou tentar pegar o a people person, eu não lembro como é que é o nome da tabela ali do do core, que tem o CPF do solicitante e aí eu tento chegar a partir do CPF. Tentei buscar no backoffice por placa, mas não retornou nada. Então, não sei o que que eu posso estar fazendo de errado aqui,

**Gustavo Bertolino:** Que que seria o problema?

**Ronaldo Dias:** não é? Aquela aquela análise que eu perguntei na dele do fall. Eh, eu fiz uma query, ó, vou roubar ela rapidinho aí, ó. Eu fiz uma query pegando a application e cruzei com a CRM leads pelo lead. E aí eu filtrei quem tem o lap orchestration flow igual a false, o status flow closed e o a data de criação do application

**Vinicius Rodrigues:** Угу.

**Ronaldo Dias:** posterior ao dia 22, que eu queria pegar um público mais recente. E aí ele retornou 215 registros. Eh, só que aí o L application ID não vem. E aí eu tava justamente pensando nele para cruzar com com a estera nova e saber tipo em que ponto que caiu e tudo mais.

  
  

### **00:05:54**

  

**Vinicius Rodrigues:** Ja.

**Ronaldo Dias:** Aí eu peguei a placa, eu falei: "Às vezes pela placa no becoffice se eu chego lá, né?

**Gustavo Bertolino:** Você

**Ronaldo Dias:** Mas não dei sorte não. Peguei aqui, ó. Tem que ter até umas duas diferente. Não foi?

**Gustavo Bertolino:** não consegue trazer o CPF dessas aplications,

**Ronaldo Dias:** É, então era o que eu tava comentando, que eu vou cruzar com a tabela de pessoas e pegar o CPF dela.

**Gustavo Bertolino:** mas application não não sei se tem dentro da application.

**Ronaldo Dias:** É, eu tô me baseando pelo menos do do home core. Do homecore não tem, fica na tabela de pessoas lá,

**Gustavo Bertolino:** Tá. Ah,

**Ronaldo Dias:** person.

**Gustavo Bertolino:** sim,

**Ronaldo Dias:** Imagino eu que a do de alta deve ser bem semelhante.

**Gustavo Bertolino:** sim.

**Ronaldo Dias:** Aposta enganado. Deixa eu custar um control F aqui, né?

**Gustavo Bertolino:** Não, mas é, eu acho que é isso mesmo. É normalizado, né? Tipo,

**Ronaldo Dias:** É, não tem não.

**Gustavo Bertolino:** o que é de person fica numa tabela personal mesmo,

  
  

### **00:06:46**

  

**Ronaldo Dias:** É

**Gustavo Bertolino:** não fica desnormalizado no application.

**Ronaldo Dias:** não, mas de boa, gente. Era mais para entender se tinha alguma característica maluca que eu poderia não estar vendo e que vocês tivessem alguma coisa no radar, mas algum registro no passado tinha, tá? Eh, são esses casos mais recentes aqui que eu não realmente não vi.

**Renan Santos:** Mas é é para ser bug, tá? Porque deveria ter o registro. Acho que a gente não tomou nenhuma decisão para mudar isso, tá? Alguma coisa aconteceu que ele passou,

**Ronaldo Dias:** Aham.

**Renan Santos:** parou de registrar,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** né?

**Ronaldo Dias:** Barul de registrar.

**Vinicius Rodrigues:** e basicamente o registro da da Low Application eh serve também pra gente publicar na linha do

**Renan Santos:** M.

**Vinicius Rodrigues:** tempo. Então, lá naquela primeira mensagem que aparece na linha do tempo de lead criado, a gente coloca a lap da do lead da na da nova esteira, que era uma forma deles conseguirem correlacionar, né, e e chegar até o primeiro lead. Daí vale um teste. Tenta tenta achar um um exemplo de lead e

  
  

### **00:07:41**

  

**Renan Santos:** Ronaldo, desculpa, Vini, não é le top não? Ou você tá tirando o filtro top? Porque o top faz muito sentido eles não terem esse fluxo, tá? Que a gente fez bem específico pra nossa flag.

**Vinicius Rodrigues:** sim.

**Ronaldo Dias:** Ó,

**Vinicius Rodrigues:** Угу.

**Ronaldo Dias:** achei um que tem. É, eu não consigo nem não sei se tem algum campo top ali na application,

**Renan Santos:** Aplique,

**Ronaldo Dias:** mas esse aqui tem. Mas é estranho ser top aqui.

**Renan Santos:** mano.

**Ronaldo Dias:** É um ter é nenhum não top,

**Renan Santos:** Top não tem.

**Ronaldo Dias:** né?

**Renan Santos:** Top não tem não deriva, né?

**Mateus Alcova:** Motherf

**Ronaldo Dias:** Depende do tipo de top.

**Renan Santos:** É que você comentou de ser mais recente, Topap entrou recente, começou a ter um volume grande recente, né? Só que Topap não, teoricamente o descarte dele não gera teoricamente não gera fallback porque eles não podem seguir com fallback alguma coisa assim.

**Ronaldo Dias:** Pô, na verdade, eu acho que o que eu vi foi exceção, viu?

**Renan Santos:** Tá, a maioria tem.

**Ronaldo Dias:** A maioria não tem.

  
  

### **00:08:35**

  

**Renan Santos:** A maioria não tem mesmo.

**Vinicius Rodrigues:** Mas você tá olhando com lapistration flow igual a false.

**Ronaldo Dias:** É isso.

**Gustavo Bertolino:** Então,

**Vinicius Rodrigues:** Mas lá pelo que seja chegou a flus significa que não foi pra nova esteira,

**Ronaldo Dias:** Ah,

**Vinicius Rodrigues:** é o contrário.

**Ronaldo Dias:** então é true.

**Renan Santos:** Ah, é,

**Vinicius Rodrigues:** Тол.

**Renan Santos:** não é nulo, então porque true é enquanto tá na esteira, né? Por isso que eu perguntei mais cedo lá dos três estatus,

**Gustavo Bertolino:** Não. Ok.

**Renan Santos:** né? Eu tenho o que foi derivado, não foi derivado pra nova e eu tenho o lead que foi pra nova e depois foi

**Vinicius Rodrigues:** Aham.

**Renan Santos:** descartado.

**Vinicius Rodrigues:** Bom,

**Renan Santos:** Não dá pr os dois ser falso.

**Vinicius Rodrigues:** bom ponto.

**Renan Santos:** Os dois for false, talvez só o campo application que definiria mesmo.

**Vinicius Rodrigues:** É, é, eu tô, eu tô vendo aqui que a gente escreve a LAAP e escreve false Sì.

**Gustavo Bertolino:** É, quando vai para fall de novo para false, né?

**Renan Santos:** Mas a chave do lead que vem e não vai pra nova esteira é falso também?

  
  

### **00:09:29**

  

**Renan Santos:** Essa que é a dúvida. Se ele for falso aí é o problema.

**Vinicius Rodrigues:** Eh.

**Renan Santos:** Pode ser que nesse volume todo que o Ronaldo tá pegando elite que foi direto pra antiga.

**Vinicius Rodrigues:** Mhm.

**Gustavo Bertolino:** Qual que é o cenário? Eh, lead que não foi paraa nova esteira

**Renan Santos:** É o que não foi derivado para no foi paraa antiga.

**Gustavo Bertolino:** aí é nulo, né?

**Renan Santos:** Então essa que é a dúvida.

**Ronaldo Dias:** É como truno. Não tem ninguém, tá?

**Vinicius Rodrigues:** Sério?

**Ronaldo Dias:** É só se for nu. Deixa eu ver.

**Renan Santos:** Deixaria

**Vinicius Rodrigues:** Ô louco.

**Ronaldo Dias:** Ó, eu desvirtuando o refinamento aqui, ó. Mas vocês estavam tão concentrado.

**Gustavo Bertolino:** Porque ele nem entrou no fluxo ali de de de filtrar para nova esteira e esteira antiga. É,

**Ronaldo Dias:** Não sei.

**Gustavo Bertolino:** eu tô querendo entender ainda qual que é o cenário. Assim, é um lead que não foi pra esteira nova e ele deveria cair pra esteira antiga.

**Ronaldo Dias:** Eh, não. O que eu quero é o LD que tomou uma lápid descartada na Estera nova e foi pra antiga.

  
  

### **00:10:21**

  

**Gustavo Bertolino:** É fallback. Então,

**Ronaldo Dias:** Isso.

**Vinicius Rodrigues:** Ó, como tá no código,

**Renan Santos:** É que o o slot nu ali,

**Vinicius Rodrigues:** tá

**Renan Santos:** né?

**Gustavo Bertolino:** a princípio ele deveria ele ele vira para falso, não? Se bem que isso mexe com métrica, né? Se virar para falso, não lembro como que ficou isso no FB.

**Vinicius Rodrigues:** isso? É, é, é exatamente métrica pro pessoal de analytics. Então, mas como tá no código aqui, tá? Quando a gente faz o a a o roteamento para nova esteira, a gente marca o laporestration igual a true.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Quando quando ele é descartado e a e a gente e ele volta pra esteira antiga, a gente investe, manda para fals e grava a lap. Então,

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** eh,

**Gustavo Bertolino:** Ah, então deveria ter a láp ali para esses leads, não?

**Vinicius Rodrigues:** eh, então, basicamente, Ronaldo, um um ponto que vai funcionar, se tem a lap significa que é um lead que veio, que foi descartado, que foi que foi pra antiga.

**Ronaldo Dias:** Talvez não preciso nem olhar pro lá porque é estreito aqui se tá falso ou não.

  
  

### **00:11:17**

  

**Vinicius Rodrigues:** Isso é, acho que só o Laped já responde a sua a sua pergunta, né, que é entender quem quem são esses leades que foram descartados.

**Ronaldo Dias:** Boa. Ó, estão já respondendo aqui. Eu filtrei pelo, Deixa eu refinar melhor o filtro aqui para não por enquanto deu nove. Vamos ver se tá um pouquinho mais piriri.

**Gustavo Bertolino:** Não, mas aí por que por que tirar o filtro ali? Não entendi. Vaií trazer da da esteira antiga e da esteira nova, porque da esteira antiga Diz que nem passaram ali pelo pelo fluxo da nova esteira. Também tem a

**Renan Santos:** É por causa da linha da linha oito ligado que aquele campo low application edit só tem no que

**Gustavo Bertolino:** Ah,

**Renan Santos:** teve fallback.

**Gustavo Bertolino:** só tem para leads da nova esteira.

**Ronaldo Dias:** Só não foi fullback.

**Vinicius Rodrigues:** Isso,

**Gustavo Bertolino:** B isso isso

**Renan Santos:** É só os nova esteira que foram pro fallos que não estão ativos na nova esteira.

**Vinicius Rodrigues:** isso. É porque no porque no roteamento a gente não tem a lapinda,

  
  

### **00:12:14**

  

**Gustavo Bertolino:** mesmo.

**Vinicius Rodrigues:** né? A gente passa a ter a lap depois que o le foi criado.

**Gustavo Bertolino:** criado.

**Ronaldo Dias:** Boa.

**Vinicius Rodrigues:** Aí deu 12 é o número que você imaginava.

**Ronaldo Dias:** Deu nove. A gente sempre sonha que é mais, né? Mas eh já dá para ter um insight aqui.

**Vinicius Rodrigues:** Ав.

**Ronaldo Dias:** Já dá para ter um insite.

**Vinicius Rodrigues:** Угу.

**Ronaldo Dias:** Já vou analisar melhor. Mas show, gente. Já me deu um caminho aqui. Deixa eu parar de desvirtuar o refinamento.

**Renan Santos:** Boa. Tem que dar uma instrução para mim não fazer essas frases defeita aqui também, que o pessoal já falou mal aind. a demanda e uma tanga. Se bem que esse não tá tão perfeito. Boa. Então, eh, que que é essa demanda aqui, tá? A gente tem leads que a gente chama de lead repetição. Lead repetição é o lead que já teve contrato ou tem um contrato ativo com acreditas. Esse é o que a gente chama de repetição, seja no mesmo produto ou seja em outro produto creditas.

  
  

### **00:13:15**

  

**Renan Santos:** Quando é no mesmo produto, pegando esteira antiga, a gente tem duas definições para ele que eu vou falar depois. E quando é um produto diferente, chama de crossell. Então a gente resume normalmente tudo isso aqui chamando tudo de crossell, tá? Fala que é tag de crossell, eh perfil de crossell, enfim, mas no geral na esteira antiga, a gente tem repetição. Dentro de repetição eu tenho cross cell, que é o cross produtos. E eu tenho upcell, que não é um melhor nome lá, tá? Mas é o que eles chamam de de opcelo. Então dentro do mesmo produto, eu tenho três derivações na ser antiga. Um é top que é o que tem contrato ativo. Então eu tô pedindo um novo empréstimo pro mesmo produto e eu tenho contrato ativo, mesma pessoa, mesma placa, né? Mesma pessoa barra placa. Eh, isso que a gente chamaria de top e hoje a gente trata como reestruturação. Aí a gente tem um perfil que é cliente que é o tem o contrato ativo por meso produto alto e solicita um novo, uma nova proposta em alto com uma placa diferente.

  
  

### **00:14:12**

  

**Renan Santos:** Aí esse é o que a gente chama na es antiga de segunda garantia. Quer dizer que ele tem um contrato e vai ter dois contratos porque é um contrato para cada garantia. E aí tem o terceira definição que é o quitado, que é a pessoa que não tem mais um contrato ativo, essa pessoa tem um contrato que já fechou e tá solicitando um novo empréstimo. Eh, então não é topap porque não tá ativo, entra como quitado, tá? A diferença desses dois do desse que ele tem um relacionamento já com acredita, já critou e tal. Eh, e o segundo garantia ele tem um relacionamento ativo, tá? Tirando oup, todos os crossis que a gente fala aqui, esses outros dois perfis de upscell aspas são first low na prática, porque só o top que é uma reestruturação de fato ali, tá pegando o mesmo contrato e modificando. Os outros são uma um novo contrato, seja do quitado ou do segunda garantia. Então são essas tags que a gente tem, tá? M. Ele não trouxe aqui porque ele também não deve saber.

  
  

### **00:14:59**

  

**Renan Santos:** Eu colocou mais para baixo também que tá aqui embaixo. Ele fez uma listona gigante aqui. Mas eh que como que a gente trouxe isso para esteira nova dele? Tá. Pode perguntar primeiro. Não.

**Mateus Alcova:** Eh, rapidinho, Renan, eh, sobre o Upell, que eh ele teve uma diferença de veículo ali, então quer dizer o quê? Que o lead ele sempre preenche o formulário antigo eh requisitando um novo empréstimo, né? Então ele preenche todas as informações de novo. Aí se o asset ali, a placa mudou, é ali que você verifica. É isso. Então ele sempre tá voltando,

**Renan Santos:** Isso é uma ficha do zero que o cliente é o cliente costuma criar do zero ali de form

**Mateus Alcova:** tá?

**Renan Santos:** ou enfim, às vezes pode ser por antigo quem é melhor e tal, mas ele normalmente cria do zero lá uma ficha nova só com uma placa diferente. Eh,

**Mateus Alcova:** Amen.

**Renan Santos:** ou o pessoal, sei lá, a pessoa quer um top, não tem valor liberado, o pessoal sugere que ele use um outro carro, por exemplo, faça segundo e dá para cadastrar tanto no MDO, no MDO quanto no BFM.

  
  

### **00:15:56**

  

**Renan Santos:** Então, via de regra, as fichas podem ser diferentes. Eu posso estar com o mesmo CPF, mesmo e-mail, né? Tipo, o mesmo usuário. Eu sei que é o mesmo usuário, mas ele pode estar com endereço diferente, uma renda diferente, todos os dados. Então, tudo a gente passa do zero em fres por todas as validações, passa para análise de crédito, processo completo. A diferença é que é uma uma placa diferente, uma garantia diferente vai ser de acordo com essa garantia, eh, que pode ser IQ, enfim, normal, ver comum daí, tá? Eh, a única vantagem que esse cliente tem hoje é que a gente tem um histórico dele de de acreditas e para nós o bom é que ele já conhece a Creditas também, então é um é um cliente mais provável de fechar, né? A gente já tem conhecimento. E aí o risco que a gente tem é ser um cliente ruim, cliente que não foi um bom pagador, né? Eh, a gente a gente não, por exemplo, a análise de crédito, ela considera dados externos do Bassin para ver se a pessoa tem crédito disponível, score e tudo mais.

  
  

### **00:16:50**

  

**Renan Santos:** E se e a questão do da dívida dela, se ela tem um CR, né, um comprometimento de renda ali suficiente para seguir cooperação. Quando o cliente é interno, eh, que seria o segunda garantia, por exemplo, no caso do top também, ou, enfim, um crossell que esteja ativo o contrato ainda, a análise de crédito não pega essa informação porque a gente não fala pro Bassen, a maioria dos produtos da Credita, a gente não dispõe pro Bassem lá, então não tá disponível no BEN. Aí a gente soma a questão externa mais o que ele tem interno para ver se prometimento de renda bate para ser um com pagador spor. A gente não tem necessariamente o score interno, tá? Mas eles fazem essa comparação para ver se o cliente pagou certinho ou se ele foi um cliente ruim que a gente não quer seguir. Então em resumo, é para isso que a gente usa essas tags, tá? pegando do ponto de vista de crédito ainda. Eh, aí a gente conversou lá com eles, né, para fazer uma divisão entre quitados, que é esse quitados aqui, cliente ativo e o crossel que não tem essa nomenclatura, tá?

  
  

### **00:17:52**

  

**Renan Santos:** Qual que que essa que que diferencia aqui? Deixa eu pegar uma outra tabela. Se ele tem aqui que é mais fácil. mais fácil de mostrar porque ele fez um um jamb ali que eu não entendi para que boa. Então aqui, deixa eu só fazer um expandir um pouco aqui para não ficar tão quebrado. Isso aqui que a gente tem, tá? Então, a gente tem aqui, ó, o payf aqui, ele é o cliente que já foi quitado. O New Asset é o cliente que tá solicitando um novo, uma nova garantia, né, um empréstimo para uma nova garantia. Então isso aqui é o que a gente chamava de segunda garantia e esse aqui é o que a gente chama de quitados. E o Crossell, basicamente o que sobrou aqui, tá? Que não entra nenhuma dessas definições lá pro time de crédito. Eh, mas na prática eles a gente tá chamando tudo de crossell agora aqui, tá? Então eles sugeriram essas tags aqui com prefixo new asset quando for new asset prefixo paidof e o os outros aqui só com prefixo de crossell aqui todos com concluindo crossel e depois entra o nome do produto basicamente tá eh essa lista aqui é exatamente a lista que tem na ex antig lá é top que faz tá então a gente não mudou nada mudou só a nomenclatura das tags, mas a os itens são os mesmos que a gente tem na na estetina só foi renomeando aqui, tá?

  
  

### **00:19:13**

  

**Renan Santos:** Então é isso aqui que a gente tem que implementar. A gente tem que buscar na esteira antiga. Este antiga não, buscar em servic a a loans barra service, né? Que é o serviço que armazena dados contratos que a gente já tem ativo com acreditas, né? Então quando a gente quita um contrato, quita, não. Quando a gente finaliza um uma uma proposta aqui e paga o cliente, a gente faz uma cópia dos dados da low application para low. FL é o sistema lá de service. É nesse sistema que a gente sabe se um cliente tá pagando certinho, contrato tá ativo, não tá ativo. É dali que o pessoal de Topap pega os dados, porque a gente fala eh dados do contrato, dados do link de ativo, enfim. Eh, essa essa aqui é a base, tá? a gente tem que bater nessa base para identificar se para aquele CPF daquele cliente, né, no caso de Crossel aqui, outros produtos, se ele tem um produto ativo, eh, um produto não, um contrato ativo em algum produto da Creditas e a gente marca a tag conforme isso.

  
  

### **00:20:08**

  

**Renan Santos:** Eh, e o paidof é prosquitados aqui, tá? Então, new asset é sempre quando ele tem um contrato ativo em qualquer produto, paidof é quando ele já teve um, ele tem um contrato quitado nesses outros produtos. Pode acontecer da pessoa ter os dois, então, ter, sei lá, um contrato ativo e um quitado. Já quitou benefícios, mas tem um ativo em autofim e tá pedindo um autoepit agora. Pode acontecer. Então ele teria mais de uma dessas tags aqui, tá? Ele pode ter múltiplas tags de crossel pro mesmo lí. E aí chegando no último item aqui, que ele é só ele é um crossel que não verifica essa questão de asset novo, pego off, ou porque não tem asset envolvido necessariamente, eh, ou porque a gente não tem uma integração muito clara com longan, tá? Então, esses dois de pay aqui, eh, eu nem sei explicar o que que Mas a gente tem a lista lá, tá? O Brol é do time de benefícios, né? Mas boa,

**Mateus Alcova:** Isso é, isso aí é uma antecipação de salário, tá?

  
  

### **00:21:05**

  

**Renan Santos:** perfeito. Ele não tem garantia envolvida, né? E o Creditos Store era o Creditos Store que não existe mais lá.

**Mateus Alcova:** Nossa,

**Renan Santos:** O Exem é o antigo,

**Mateus Alcova:** não é é bem antigo.

**Renan Santos:** né? Boa. Então esse aqui vai ser pouco usado. E o Crossell tem um um caso diferente, né? a gente é, ele tem uma garantia paralela porque é seguro, só que não é de empréstimo, não é que ele tem uma garantia, né? Ele não é um um asset, o carro lá para seguros, ele é o não é um asset, né? A gente não considera um asset, né? Mas enfim, ele não tá em loan hoje, né? E o o a estrutura de seguros contratada fica no sistema próprio de seguros. Essa integração na esteira antiga que a gente fez foi integrada especificamente com esse sistema de seguros. Então, por isso que a gente deixou fora aqui, tá? fora do scopo inicial esse item aqui, porque ele não roda na mesma dinâmica de tags ali de repetição que a gente tem, tá?

  
  

### **00:21:58**

  

**Renan Santos:** Então isso aqui, isso aqui são as tags, eh, essa estrutura que a gente tem que pegar, tá? Voltando aqui pro pro artefato, o que que a gente já tem definido e em aberto também tem bastante coisa. Eh, então eu vou passar aqui rapidão, tá? Perfil de tag. Perfil é tag da Lapada. Deixa eu mandar esse link para vocês, caso alguém queira ver direto também. Eu acho que tá já deixa ver agora. Tá. Eh, não é novo valor de operation type. Acho que é só para falar que não é operation type aqui, né, que a gente trouxe tags. Vão política como input. Ah, esse aqui é um bom ponto que eu não trouxe ainda, tá? Mas eu vou focar aqui primeiro na parte das tags. Aliás, n porque acho que boa parte aqui vai ser é vamos comporar aqui. Formato de envio é uma lista. A gente vai mandar um arrei lá pr pra desta. um arrei com cada chave, um dos das strings ali desse anum.

  
  

### **00:22:52**

  

**Renan Santos:** Eh, seguro está fora do corpo inicial com a parte de inurici ativo. Esse aqui a gente pode manter, mas ele já explico ele com mais detalhe depois. Ah, e aqui acho que entra, é, vou ter que dar o contexto primeiro ali, tá? Então, a gente vai identificar se é crossell batendo lá em low, a gente vai saber se é crosscel para tagar na láp que vai funcionar essa questão da tag. só tagar na lap não é o suficiente. A política precisa receber esse input também. Então a ideia é ter uma step antes da análise de crédito, uma step que vai fazer esse processo. Vai, a gente vai criar uma step, workflow vai ser configurado ali. Essa step vai a long vou considerar aqui, tá? Depois a gente não depois vai mudar, mas vou usar essa equat vai bater lá em Low, pegar essas informações, gravar na lap concluir a step. Aí ele para step de análise de crédito, a gente vai mandar isso como input. Aí que entra aqui a questão do formato de vídeo que a gente colocou aqui, tá?

  
  

### **00:23:48**

  

**Renan Santos:** A gente vai mandar esse input para política. a política vai usar isso para decidir se deriva pra mesa ou não. Eh, na provavelmente na primeira entrega, sempre que for croacé ou sempre que tiver uma dessas tags, a política vai derivar pra mesa. Eh, mas a longo prazo, a política mesmo consegue tratar algumas coisas que a mesa trata, que é olhar o contrato anterior para saber se a pessoa pagou, se não tem nada atrasado, que é basicamente isso que a análise manual faz, tá? Eles vão tentar levar isso pra política de crédito, mas até lá provavelmente eles vão derivar paraa análise manual nesses cenários, tá? Então, nosso escopo aqui é identificar se é Crosscelo, né, para qual que é a tagcel, marcar na lap e passar paraa política política de análise de crédito, tá? São essas três coisas basicamente ali que a gente tem que fazer aí vindo aqui, tá? Então, ã, tags vão paraa política como input até os drivers devolverem. Ah, isso aqui é importante, tá? A gente tá criando essa step aqui.

  
  

### **00:24:45**

  

**Renan Santos:** Por que que por que que vê isso agora, tá? A gente combinado com motores de que não precisava o nosso fluxo mandar tags, porque motores poderia ser, o LOA já tem um driver, motores podia ir nesse driver da LOA, bater com o CPF lá, identificar quais produtos t ativo, quais produtos já existiram, enfim, quitados ou não. Então eles não precisavam da nossa tag, eles poderiam fazer, só que eles encontraram alguma limitação técnica lá que não permitiu, tá? Então eles pediram pra gente mandar a tag para simplificar a entrega agora, senão eles não conseguirem entregar no prazo que a gente queria. Eh, mas a ideia que a gente focou com eles é que seja temporário. Em algum momento eles vão pegar essas tags de long diretamente e não precisaria mais dessa step, tá? É uma step relativamente temporária. Eh, como muita coisa temporária nossa tá definitiva há anos aqui, pode ser que continue a estética, mas a expectativa é que eles façam em algum momento tudo dentro do motor. Fechou?

**Gustavo Bertolino:** Então,

**Renan Santos:** Ah,

  
  

### **00:25:39**

  

**Gustavo Bertolino:** uma step pra gente buscar a segmentação do lead ali. Então,

**Renan Santos:** isso. Buscar e gravar na lap de

**Gustavo Bertolino:** antes da da análise de crédito,

**Renan Santos:** C.

**Gustavo Bertolino:** o futuro é a própria própria C lá dentro do do crio fazer essa essa busca, essa obtenção.

**Renan Santos:** Exato. Essa esse era o nosso objetivo, tá? A gente só não seguiu assim porque eles não conseguiram fazer lá por limitação, mas a ideia é que seja feito direto na política.

**Gustavo Bertolino:** Hum.

**Renan Santos:** Por que que Por que que a gente colocaria direto na política isso, tá?

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Porque para automatizar a o que a análise manual faz, eles já vão ter que fazer a mesma coisa. Eles vão ter que bater em LAN, pegar o contrato de LAN e olhar os dados. Então se eles já vão ter acesso a LAN para poder ver se as informações já pode ser mais de uma Tra, já tem que bater para mais de um produto, eles já já poderiam ali mesmo identificar, entendeu? Fazer um get inicial e tudo mais.

  
  

### **00:26:29**

  

**Renan Santos:** Não tinha por a gente mandar. Então é muito mais por limitação deles, tá? Por isso que a gente espera que fique lá depois.

**Gustavo Bertolino:** А

**Renan Santos:** Ah, definido que fica no num époco aqui específico. Ah, identificação de uma step workflow do produto antes da política. Orquestrador abre step. Long products. Ele já pegou Long Product. Consulta o histórico do lead, calcula as tags, grava na Lap. E aí a criação da LAP não muda. Ele tá falando a criação da Lap não muda porque eu tinha aberto duas opções, tá? a gente já criar lá com as tags. buscar as tags antes de criar lap. Só que eu falei com o Renato, ele explicou que é melhor dessa forma da tá com step. Então, já que já foi, já foi dúvida tirada daí. Que que tá em aberto ainda? Vou ver aqui, vou tentar ver se tá em aberto mesmo ou não. Eh, escopo só de tag, sem saldo e parcelas. Ah, isso aqui é bom.

  
  

### **00:27:15**

  

**Renan Santos:** Eu perguntei na trad e não responderam lá, tá? Sobre esse ponto. Eu tô considerando que é só tags, tá? Pode ser que eles precisem que a gente mante saldo e parcelas também. Só que isso aqui da já é mais problemático, porque não faz sentido eu guardar isso na láp. E aí já quebra um pouquinho o nosso processo aqui, tá? Então o ideal é que a gente mande a tag e essa informação eles considerem só quando eles puderem pegar direto da via política lá, tá? Direto de low. Isso aqui é necessário justamente pro que eu falei ali, tá? Para identificar automaticamente se o lead pode seguir ou não de acordo com o histórico dele interno. Com o histórico dele interno aqui é parcelas que foram pagas e tal, o histórico da parcela e o saldo devedor aqui. Eu acho que também considera ali, tá? A, o saldo acho que é mais para rendimento de renda da não sei se é o valor da parcela que eles usam, enfim, são informações que eles precisam para automatizá-la.

  
  

### **00:28:02**

  

**Renan Santos:** Em aberto detalhes da step, em quais workflows ela entra? Contrato entre orquestrador, non products, fet é o padrão a gente para criar uma nova step, tá? Ele entra na antanálise de crédito, então acho que é mais definir certinho se vai ser uma antes, que seria basicamente entre Ben Alfs e depois de BAC ALF, né? Tem bassin alf crédito hoje queria bassin essa step e crédito vai vai rodar para first throne e top os dois tem que ter eh porque pode ser top com crossell também pode fazer diferença pro top, tá? Contrato entre orquestrador e long. Eh, é a questão da estética que eu falei lá, não tem muito muito segredo aqui. F retry é o padrão ali, que a gente já faz de se der erro, fica ali, retry, tudo mais. Nesse caso não tem automação, né? É mais lógica nossa interna. Ainda pode dar erro, mas é um pouco diferente a pegada de retring.

**Gustavo Bertolino:** Mas, por exemplo, se der erro e eu não e a essa etapa não conseguir obter a segmentação ali, Porque entendi que vai vai ser uma busca lá em LAN, né?

  
  

### **00:29:06**

  

**Gustavo Bertolino:** Tá aí.

**Renan Santos:** Boa.

**Gustavo Bertolino:** Não conseguiu. Entra em erro e fica segurando ali ou vai pra mesa e a mesa resolve.

**Renan Santos:** O nosso padrão é ficar em erro, porque senão eu teria,

**Gustavo Bertolino:** ไป

**Renan Santos:** se eu não soubesse se é se é crossel ou não, eu teria que derivar todo mundo pra mesa, porque eu não tenho como saber, eu não posso passar automático, entendeu? Pela regra. Então, o ideal é que dê erro e trave mesmo, mesmo mesmo com cenário dos outros lá, tá? Que a gente sempre trava no erro para não aumentar muito o volume da mesa por às vezes um problema temporário, tá?

**Gustavo Bertolino:** supondo que é uma indisponibilidade, né?

**Renan Santos:** Isso.

**Gustavo Bertolino:** É bom colocar na fila de erro e ter um reprocessamento manual depois, né?

**Renan Santos:** Boa. Perfeito. Então, para isso aqui, ó, para esse em aberto aqui, listando os dois, depois eu pego do do resumo aqui para atualizar, tá? Desculpo, é só de tags mesmo, que é o primeiro item aberto aqui. Esse aqui é 10 que ele tá colocando.

  
  

### **00:29:54**

  

**Renan Santos:** Ah, ele tá linkando com uma lista aqui embaixo de para comentar do

**Gustavo Bertolino:** Ô Renan,

**Mateus Alcova:** Você

**Gustavo Bertolino:** mas ele ele não pode ir para C sem essa marcação nesse nesse fluxo novo aí.

**Renan Santos:** Não pode para ser sem a marcação,

**Gustavo Bertolino:** Entendi.

**Renan Santos:** fica parado na naquela estética.

**Gustavo Bertolino:** Tá bom.

**Renan Santos:** Então,

**Gustavo Bertolino:** Eu

**Mateus Alcova:** acha que vale a pena,

**Renan Santos:** desculpa só de texto.

**Mateus Alcova:** vale a pena ter alguma tarefa para alerta aí? Ren bem explícito.

**Gustavo Bertolino:** eu acho que na hora que for quebrar ali em em tarefas, coisas,

**Mateus Alcova:** Tem tarefas já tem,

**Gustavo Bertolino:** entrar mais na implementação,

**Mateus Alcova:** né?

**Gustavo Bertolino:** aí dá para dá para mapear isso sim,

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** ma. Mas acho que aqui aqui é mais uma visão eh de fluxo mesmo, né?

**Renan Santos:** É, é macro ainda, dá para ter aqui, tá? Mas como eu não tô na história,

**Gustavo Bertolino:** Вот.

**Renan Santos:** tô num artefato só, eu acho ruim deixar no artefato isso.

**Mateus Alcova:** А

**Renan Santos:** O ideal é que quando a gente for refinar mesmo aí detalhe melhor lá, tá?

  
  

### **00:30:48**

  

**Renan Santos:** Ã, então vai ser para first low e top. Vai rodar antes da análise de crédito. Contrato entre o crestrador e autoacte acts aqui ele vai ser só de step. O autoactou o low products responde a step buscando lap e conclui step. Se tiver falha fica parado aqui. E o retry cíica padrão de retry que a gente tiver ali para esses cenários. O que e topap devolve imparativo que tá de origem do leader? Que loop devolve imparativo que tá de origem do lead? Não tenho certeza o que que é essa dúvida aqui, tá? Depois a gente pode passar pelo para esse questionário do para comentário. Eu olho a parte aqui. Então, eh, nossa, tá cheio de coisa aqui. Deixa eu voltar aqui. Contrato do end point de adição. Agora com Long Produ, uma tag por chamada ou lista o evento da LAP atualizada. Não sei como é que ficou a LAP. Ele é por item, um item de cada vez ou eu posso mandar vários na tag?

  
  

### **00:31:47**

  

**Mateus Alcova:** Cara, é isso que eu ia comentar. Eh, tá um por vez agora, tá, Renan, mas tá em PR aqui. Eu consigo alterar isso agora. Já vou vou adicionar para ser uma lista,

**Renan Santos:** Não,

**Mateus Alcova:** então não precisa,

**Renan Santos:** não precisa do do do teu cenário. Não precisa lá, né? Do teu cenário é um só.

**Mateus Alcova:** tá?

**Renan Santos:** Não,

**Mateus Alcova:** É isso.

**Renan Santos:** a gente modifica aqui se precisar daí, cara, se fizer mais sentido,

**Mateus Alcova:** Perfeito. Beleza.

**Renan Santos:** porque é bom, é melhor que o pante aceite mais de um mesmo. Ia falar que não tem problema fazer trem seguido, mas eh faz sentido.

**Mateus Alcova:** Ah, é melhor aceitar um arrei mesmo. Não custa nada.

**Renan Santos:** Exato.

**Gustavo Bertolino:** É o ideal. já deixa preparado para esse cenário que vai vir em breve,

**Mateus Alcova:** É,

**Gustavo Bertolino:** né?

**Mateus Alcova:** eu já consigo alterar na em PR aqui mesmo. Já consigo alterar. Acho que é melhor.

**Renan Santos:** É, se conseguir for simples, OK.

  
  

### **00:32:29**

  

**Renan Santos:** É que daí eu não quero desvirtuar do teu PR, você vai est modificando uma estrutura da LAP ao invés de estar só cadastrando, sabe? Aí por isso que eu falei que se quiser deixar para cá, a gente faz quando for entregar essa aqui, porque aí a necessidade fica aqui, né?

**Mateus Alcova:** Perfeito.

**Renan Santos:** Ah, em aberto, quem envia as tags da política? O orquestrador lê da lat, monta lista, não? Eh, aqui o própria o próprio AT La ou products vai buscar na LP para passar como input para política. Estrador não lê da Láp para montar a lista treinada ou 10 láp também não. A gente sempre que passa como input nesse caso poderia a política pegar direto da LAP em algum momento, só que aí a gente precisaria criar um driver lá, um campo no driver para trazer que é um campo novo, daria mais trabalho também. Então não vale a pena. Ideal hora que a gente passe via input direto na chamada da política que o Long Products vai fazer ali na L em aberto autorizar descrição do L que ainda deixa coração é beleza.

  
  

### **00:33:28**

  

**Renan Santos:** Isso aqui é coisa de tag. Eh, puts, é isso aqui o resumo, tá? Aí eu abro para dúvidas aqui. Ele tem mais informações que quiser dar uma olhada direto nele aí. Eh, porque eu peguei vários materiais e só criei aqui para ver se ajudava na apresentação, tá? Eu tenho um link aqui também, deixa eu fazer o update só dele para mandar para vocês, que eu tô colocando no confluis, daí tende a ficar mais atualizado, tá? Eh, também tá todos os links ali, trads e tudo mais sobre registrado. E o já tá definido. O Apple, eu só não atualizei a descrição ainda, porque ele é mais antigo, ele não tinha informação nenhuma lá ainda de mais detalhada do que a gente ia fazer, tá? Então, mas já a gente já sabe qual que é o épico ali. Eh, próximo passo aqui seria refinamento técnico mesmo, tá? Dar uma olhada aqui no que que falta de definição técnica, ver se o fluxo tá certinho, anotar aí o que que vai ser esse desenho que a gente tá falando, né?

  
  

### **00:34:25**

  

**Renan Santos:** Step nova e tudo mais. E é isso. Padrão de refinamento ali, tá? A ideia, Maria, era que você puxasse agora que você tá voltando de sniper. Aí qualquer contexto que você precisar me chama, me avisa. O pessoal também, o acho que o Vini conhece bem da estrutura de lá. O mat tá tá da estrutura de tags ali, né? O mat também tá bem por dentro. Eh, e a maior dificuldade aqui que eu acho, tá, a gente colou muito da parte fácil aqui, mais de forma mais técnica, tá? Que é a questão de mais comum pra gente, que é orquestrador, é lap, é eh auto long política, isso aí é o fácil de fazer, tá? Eh, o chato aqui vai ser Ls, criar essa régua aí de bater em Londas e filtrar a lata. O que a gente faz na ser antiga fica na peditop, que é o, deixa eu pegar aqui,

**Gustavo Bertolino:** Ah, eu acho que aquele comentário de dúvida que ficando definido é mais do que que o legado faz, não é, Renan?

  
  

### **00:35:20**

  

**Renan Santos:** qual deles?

**Gustavo Bertolino:** Lomas e Topapitados ou uma coisa assim que

**Renan Santos:** Ah, pode ser, pode ser. Cadê ela aqui? Esse aqui, né? Contrato não.

**Gustavo Bertolino:** é o L.

**Renan Santos:** O que topup devolve o imparativo que tá doig do Lit. Boa. É isso mesmo. É mais investigar como é que TopAP faz isso hoje. Eu vou mandar o link do TopAP aqui para quem dar uma olhada. Isso aqui que é o sistema, tá? Ele ainda funciona lá ativo, tá? Na esteira antiga. Ele faz mais coisas do que isso só, tá? Mas dentro dele tem um recurso lá que a gente chama de repetição, não vou saber o nome, deve ser repetition, alguma coisa, tá? repetition é o termo que a gente usa ali. E ele gera essas tags de repetition para gerar ele. Ele faz a mesma coisa na na no corte, ele gera tags no cor também, lá. Eh, e para gerar essas tags, ele bate já e traduz isso de alguma forma pr as tags, tá?

  
  

### **00:36:06**

  

**Renan Santos:** A maior parte tá no lans ali, que é o que eu falei de maioria dos produtos que a gente tem. A única coisa que não é Lans lá, que eu tenho certeza é o paracel de seguros.

**Gustavo Bertolino:** seguros.

**Renan Santos:** Esse não é loas. Esse aí tem dois cenários daí, tá? que a gente pode falar no detalhe depois, mas não faz parte do scopo o cenário de buscar lá na page de lance, mas tem um que é esse crocel que não tá escrito active, ele vem da do leit formis traz uma informação lá, eu não vou lembrar exatamente onde o campo tá, mas o top lá vai ter essa informação. Ais traz já essa tag pra gente e de alguma forma lá, tá? Talvez não com esse nome aqui, mas ele traz um campo lá que a gente gera essa tag. Isso dá pra gente experimentar porque a gente tem dados de aquisi a gente consegue colocar nesse scopo ali, tá? Eh, bater no na peit seguros também daria para fazer, só que daí é uma uma ração a mais que a gente tem que fazer aqui que acho que complica um pouco, porque daí bater em longe e bater no apit seguros para pegar uma tag de corcel ativo que não é tão relevante para crédito, que é o cenário aqui, tá?

  
  

### **00:37:06**

  

**Renan Santos:** Ele seria mais relevante, talvez, nem lembro bem para que, tá? Mas era para comercial nesta antiga, só para eles saberem se tem um coração ou não. Então isso aí talvez a gente não se preocupe tanto agora, tá? dúvidas.

**Vinicius Rodrigues:** Boa, Renan. Eh, deixa eu ver, deixa eu ver se eu entendi o fluxo aqui. Então, antes da análise de crédito, a gente vai ter um step para coleta de tags. Coleta de tags para computação das tags, né?

**Renan Santos:** Isso.

**Vinicius Rodrigues:** E aí lá mais à frente tem a etapa cinco, é enviar a lista ao 10. E então a gente vai enviar as tags como parâmetro da política de crédito.

**Renan Santos:** Isso.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Eles vão ter um parâmetro novo lá. Pode, eu dei o exemplo de Crosscel aqui mesmo, tá? Aí não precisa depender de política aqui, tá?

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** A gente pode definir eh pode ser Crossel mesmo ou Crosscels, para ficar mais claro, né? Só para saber on que são as tags ali. Eh, e a gente manda como arrei.

  
  

### **00:38:11**

  

**Renan Santos:** Eh, o próprio DAS vai transcrever isso paraa lista lá para eles, tá? Lista separada, campos separados. Então, a gente pode mandar como arrei. Marcelo mandou um exemplo lá numa trad, deve tá aqui no meio, porque eu usei essa trad, tá? Ele deve ter colocado o código em algum lugar, mas ele mandou um exemplo lá de como funciona da tá, como que o motores vai receber isso daí. Então, do nosso lado é só mandar como input ali a política. Depois o pessoal de motores ajusta lá para receber essa informação também.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** E eh a outra alternativa seria eles próprios consumirem isso via Drive. Acho que vocês comentar sobre isso, né?

**Renan Santos:** Isso seria uma alternativa, mas para isso a gente precisaria passar pela transúion,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** porque são campos novos que a gente teria que criar.

**Vinicius Rodrigues:** verdade. Eh, então eu tenho outro ofensor que é a lista, né? Eh, como que eles eh eles não lidam muito bem com lista, né? crio dependendo da do canal que não.

  
  

### **00:39:02**

  

**Renan Santos:** Boa. Quando Quando é quando é driver,

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** a gente já resolve esse problema, né? O próprio próprio, eu não vou chamar de driver aqui para resumir, tá? Não sei bem qual que é o sistema exato,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** mas o próprio driver já transcreve em lista, eh, já pega o campo que a gente quer que possivelmente uma lista e já transcreve em listas. Por exemplo, se eu falar que pode ter até 10 tags, o driver vai ter lá tag um, tag 2, tag 3, até 10. vai ter sempre esses campos, mas eles vão ser nulos na maior parte do tempo. Aí a um vai ter informação, a dois vai ter informação, não tá treta em diante, não, por exemplo, já sei,

**Vinicius Rodrigues:** Entendi.

**Renan Santos:** ele já faz essa transcrição, que é o que 10 vai fazer pra política del aí para nós não importa.

**Vinicius Rodrigues:** Boa. Legal.

**Renan Santos:** para nós é mandar uma lista qualquer. Quem define quantas tags é possível ter lá é o próprio a própria política na hora de buscar de 10. 10 vai simplesmente mandar tudo e a política decide qual que ela quer buscar de do que vem de input lá para eles.

  
  

### **00:39:56**

  

**Gustavo Bertolino:** E a gente pode mandar mais do que uma segmentação, mais do que um perfil.

**Renan Santos:** Sim, a gente pode mandar ilimitado, né? Não, não deve ter mais de dois assim, deve ser incomum ter mais de dois,

**Gustavo Bertolino:** É,

**Renan Santos:** né? Mas pode acontecer. uma pessoa bem que gosta muito de acreditas aí, pede bastante empréstimo com vários produtos, pode ter várias tags.

**Gustavo Bertolino:** é, por exemplo,

**Mateus Alcova:** antecipação de

**Gustavo Bertolino:** ele tem seguros e ele tem e ele tem, sei lá, eh, já um empréstimo ativo aqui em em Autore

**Renan Santos:** Exato.

**Mateus Alcova:** antecipação de salário também as pessoas usam bastante.

**Gustavo Bertolino:** também.

**Mateus Alcova:** É.

**Renan Santos:** Boa. É que que ele colocou aqui como definido? Então, criar a lap. Criar a lapication cria de forma sincrona em byition em as tagas de crossel. Caminha no Google. Abrir step de crossell. Um step no flow do produto, blá blá blá. Qu flows ele entra. Ah, daí tem que tirar as dúvidas lá embaixo depois para atualizar.

  
  

### **00:40:56**

  

**Renan Santos:** Calcular o perfil do lead. Aí são quais tags tem que é o que a gente tava falando agora que é longas lá e tal e buscar os dados. Era várias tags na lap. Ele tá como proposta aqui, mas exatamente isso. Ele põe só de adição e pênoso da jornada.

**Gustavo Bertolino:** M.

**Renan Santos:** É isso aqui que a gente falou dela permitir criar rei lá também para criar várias tages de uma vez. Enviar a lista pro 10, tá definido, tá certo? CR análises. Traduzir a lista em campos. O cri não aceita, já vai ser automático. É isso aqui. Decidir é a política. Então a política decide se vai ser GR zone ou não com base das informações aqui. Tá certinho, tá? Quais são as etapas que a gente tem aqui para fazer? Muito pouco detalhe, mas é isso aqui mesmo, tá?

**Gustavo Bertolino:** E quanto ao step, qual que vai ser o status dele, os status possíveis pending e depois vai ser o approved ou rejected ou é completed?

  
  

### **00:41:46**

  

**Renan Santos:** Eh, bo bom ponto, cara. Acho que a gente não tem nenhuma step hoje que só faz, a gente tem, na verdade, aquela, aquela que a gente faz lá que é de skip, de qu, que que a gente considera lá completa approved para ela?

**Gustavo Bertolino:** Approve, approve se ele skipou e rejecta de se ele não pode skipar dessa dessa validação de

**Vinicius Rodrigues:** É porqueensão,

**Gustavo Bertolino:** Q.

**Vinicius Rodrigues:** né?

**Renan Santos:** É,

**Vinicius Rodrigues:** Eu tô com esse mesmo ponto aqui paraa step de coleta dos débitos do Bassen. Eh, eu entendo que não é decisão, né? É,

**Gustavo Bertolino:** É exato.

**Vinicius Rodrigues:** é só uma coleta,

**Gustavo Bertolino:** É uma coleta.

**Renan Santos:** deveria ser,

**Vinicius Rodrigues:** então talvez seja só um completed,

**Renan Santos:** deveria ser,

**Gustavo Bertolino:** Exato.

**Renan Santos:** eu acho que é completed. Aí assim,

**Gustavo Bertolino:** Exato.

**Renan Santos:** eu seguiria a semântica, tá?

**Vinicius Rodrigues:** né?

**Renan Santos:** A gente tem um histórico de que Autometic sempre tem uma decisão, mas não é não é sempre verdade, né?

**Gustavo Bertolino:** É isso.

**Renan Santos:** Então eu eu seguiria com complet

  
  

### **00:42:27**

  

**Gustavo Bertolino:** Caiu por terra agora, né? A gente tá vendo. É uma step automática só, só só que é para coleta apenas.

**Vinicius Rodrigues:** Olha

**Renan Santos:** de skip, eu concordo que o approve faz sentido ainda, tipo, ele foi aprovado, seria aquele aisento, né, que a gente considera,

**Gustavo Bertolino:** É exato.

**Renan Santos:** que é o mesmo que a gente usa para as outras,

**Gustavo Bertolino:** Isso faz sentido.

**Renan Santos:** mas esse do Bac e esse aqui acho que é complic mesmo, cara. Não tem por ser aproveita,

**Gustavo Bertolino:** Boa. Então seria pend e completed os dois possíveis estados.

**Renan Santos:** aqui tem um bom exemplo de como que o Crio vai receber lá, cara. que se apega muito em algumas mensagens. Ele fez um bloco inteiro de exemplo aqui, ó. Se eu mandar vários,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** como que a gente vai mandar,

**Gustavo Bertolino:** Olha que legal.

**Renan Santos:** como que o 10 vai receber e como que vai chegar no crio lá. Só que já tá errado aqui, né? Por que que crossel?

  
  

### **00:43:08**

  

**Renan Santos:** Cadê o crossel três aqui?

**Gustavo Bertolino:** Ah,

**Renan Santos:** Ah,

**Gustavo Bertolino:** mas você tá tá exigente.

**Renan Santos:** porque é o activa do scope.

**Mateus Alcova:** Aí, ó.

**Renan Santos:** Não, mas tá,

**Mateus Alcova:** Tá pronto.

**Renan Santos:** tá certo.

**Mateus Alcova:** Tá pronto.

**Renan Santos:** Tá certo. É que na prática não vai acontecer isso que ele tá falando. Se eu mandar coração ativo, mesmo que esteja fora do scopo, 10 tá c\*\*\*\*\*\*. Ele vai pegar o que mandar. e vai mandar pra política. Eh, mas é isso, ó. Pegar o exemplo que a gente falou ali, participation. É isso.

**Vinicius Rodrigues:** M.

**Renan Santos:** Boa. Catálogo de tags. Ah, boa. Ele trouxe aqui também. Qual que é cada um e o texto que Ah, desculpa, tem backoffice aqui também, tá? Que dá para colocar no escopo dessa tarefa, mas fica como segunda etapa ali. Eh, uma vez que a gente coloca nas tags, a gente pode levar pro backofice essas marcações, tá? Aliás, a tua MAT já tá prevendo levar pro backofice, não, né?

  
  

### **00:43:54**

  

**Mateus Alcova:** Eh,

**Renan Santos:** A do garantidor vai então vai pegar

**Mateus Alcova:** já uma tagzinha garantidor lá. Sim.

**Renan Santos:** automático aqui, né? Você tá pegando todas as tags que tem na lap e vai levar fazer uma lista lá ou

**Mateus Alcova:** Eh,

**Renan Santos:** é uma específica do garantidor?

**Mateus Alcova:** uma específica não vai pegar automática.

**Renan Santos:** Ah, então ele não vai pegar automático, né? Tá.

**Mateus Alcova:** É, a gente vai ter que fazer sempre esse depara, né? Infelizmente, né? Um depara só se a gente é,

**Renan Santos:** Dá para pegar a lista completa.

**Mateus Alcova:** mas qual o nome amigável fica pro comercial, os consultores, né?

**Renan Santos:** Ah, tá. Tem um depara de nome.

**Mateus Alcova:** Entendeu?

**Renan Santos:** Entendi.

**Mateus Alcova:** Tem deparo de nome.

**Renan Santos:** Isso fica,

**Mateus Alcova:** Isso que eu quero dizer.

**Renan Santos:** Isso fica no no backf daí.

**Mateus Alcova:** É exato. Eh,

**Renan Santos:** Tá certo.

**Mateus Alcova:** hoje leva pra base de dados. Isso. Não sei se é trivial ter esse depara,

**Renan Santos:** Não, não tem problema.

  
  

### **00:44:35**

  

**Renan Santos:** faz um isso pode deixar no backofice mesmo.

**Mateus Alcova:** né?

**Renan Santos:** A a ideia inicial tinha uma ideia de ter uma mais informação em cada técnico.

**Mateus Alcova:** Ja.

**Renan Santos:** O Aurélio que cortou para ser só o Lenum mesmo, cara, para ficar bem simplificado.

**Mateus Alcova:** Beleza.

**Vinicius Rodrigues:** Além disso,

**Mateus Alcova:** Yeah.

**Vinicius Rodrigues:** essas tags no back fala no backofice é a exibição da tag, né?

**Renan Santos:** Exat.

**Vinicius Rodrigues:** Vai competir com com as tags que nós já temos lá,

**Renan Santos:** Isso vai.

**Vinicius Rodrigues:** né? A gente tem algumas tagzinhas. lá. Então tem que entender como a ordem, a ordem também importa a cor, porque senão fica muito zoado.

**Renan Santos:** Fechou. Eh, então ele trouxe aqui a definição, tá, do que é o ativo, do que é optado e do que é o o para ser adicional aqui. Para desculp as tesor, escrever as tes na criação. É os contextos que não precisa colocar aqui, tá? de de decisão, mas ele traz o contextinho no contexto do porquê da decisão, caso vocês tenham dúvidas, tá?

  
  

### **00:45:32**

  

**Renan Santos:** Ó, exção no backofice, cara.

**Mateus Alcova:** Caraca,

**Renan Santos:** Qual que é? Ah, é o exemplo que eu coloquei lá em cima.

**Mateus Alcova:** da hora.

**Renan Santos:** p\*\*\*\*, ficou legal até é aqui, ó, que eu marquei aqui, ele tá considerando lá embaixo. Cadê? Vai ter cílio aqui embaixo. Aí o detalhe quantos eu quero mostrar, ó. Se eu quiser mostrar só dois, ele tira e mostra só dois com mais um. Olha só, hein? Que não dá para deixar tão aberto. Eu gastei um monte de token para fazer isso aqui, cara. Eu nem sabia que ele ia fazer. Regras de exibição, ó. Regra de exibição a gente não definiu. Não sei da onde que ele tirou, tá? Bota ele separado valor técnico. A tela mostra o roto e o valor técnico só aparece em apoio. Mas não vou, cara, ele inventou totalmente isso aqui, tá? Essa ideia do tip aqui, tipo, não tem nenhuma conversa que foi falado sobre isso, tá? É uma ideia que ele tá dando aqui mesmo.

  
  

### **00:46:22**

  

**Renan Santos:** Então, ah, eu desconsideraria, tá? A gente falaria com design primeiro aqui para entender como ficaria. Ó, cor por categoria que o Vini colocou aqui, tipo,

**Mateus Alcova:** Aí

**Renan Santos:** é legal até, cara. É legal pegar do processo que ele tá tentando ajudar a resolver um problema aqui, mas fez isso por conta própria, assim, ou a gente comentou poucas coisas numa reunião sobre o pegou nessas que aqui onde fica tradução, catálogo na lap. Ah, inclusive ele pegou de exemplo a tua, cara, você já tinha criado, porque eu dei exemplo do código, tá aqui, ó, colátero guaran um returning perdido aqui.

**Mateus Alcova:** Ah,

**Renan Santos:** Ele já sabe que existem essas tags lá também.

**Gustavo Bertolino:** É, Renan, uma dúvida que me surgiu,

**Renan Santos:** Oi.

**Gustavo Bertolino:** ele pode mandar o a segmentação incompleta? E se pode pode existir esse cenário do tipo,

**Renan Santos:** Que que seria a segmentação completa?

**Gustavo Bertolino:** vamos supor assim, ele é um,

**Mateus Alcova:** M. Yeah.

**Gustavo Bertolino:** ele tem um contrato ativo aqui já de autoe e ele tem seguro lá na minuto. Aí a segmentação vai aqui e ela tenta, ela busca, ela consegue identificar que o lead é que o lead tem contrato ativo,

  
  

### **00:47:28**

  

**Renan Santos:** M.

**Gustavo Bertolino:** mas não consegue identificar lá em seguros que ele tem um seguro. a gente nesse caso segura ali, dá erro ou vai enviar parcialmente o a segmentação?

**Renan Santos:** Cara, ótimo ponto. Eh, no caso de seguros, a gente vai pegar aquisition. ainda tem uma request para fazer, que não deveria dar erro, mas eh é mais é menos provável que ela quebre ali e ela é uma informação mais estática, né? A, já tá na estrutura ali de de de acquisition, mas pode acontecer de dar o erro mesmo, tá? Eu desconsideraria Crossel ali, tá? Seguros como erro.

**Gustavo Bertolino:** M.

**Renan Santos:** Se ele não funcionarse, bater emquisition e falhar, é que é ruim, né, cara, a gente passar com erro, né? O ideal seria parar em qualquer erro, mas não sei, cara. Esse problema eu levaria pro para uma decisão de nem trazer tag de cela de seguros da nem a que vem de aquis. Mas considerando que a gente vai trazer, que a gente combinou de trazer, acho que o ideal é que dê erro mesmo.

  
  

### **00:48:31**

  

**Renan Santos:** Se não der, se funcionar loan ideiaquisition deveria travar a gente reprocessar para ficar certinho,

**Gustavo Bertolino:** อื M.

**Renan Santos:** só para não ficar passando tag mesmo com erro, sabe? Tipo, ficar um contrato meio estranho. Eh, a longo prazo, se por algum algum problemático que a gente vê que acontece com frequência, a gente corta essa tag de Crossel, cara. Ela é muito mais útil para comercial do que para do que aqui, tá?

**Gustavo Bertolino:** M.

**Renan Santos:** Lá na antiga a gente tem uma fila de pessoas do comercial tinham, né, não sei se tem ainda que atendiam especificamente essa tag, é pessoas que, sei lá, sabem que é um processel seguro, sabem onde olhar em seguros lá para ver alguma informação, enfim, não sei bem o que que eles usam e como que isso ajuda eles ali no pit ou no no processo, mas era exclusivamente para isso, para ter uma tag pro comercial saber que veio, é um rente que veio de seguros, que já passou por seguros. Então não acho que seja importante para essa estrutura nova que a gente tem aqui, tá?

  
  

### **00:49:22**

  

**Renan Santos:** principalmente essa específica que é mais de crédito que a gente tá fazendo. A gente não tá se preocupando tanto com essas segmentações para comercial nesse momento.

**Gustavo Bertolino:** M.

**Renan Santos:** Aí então resumindo a resposta, acho que sim, cara, se der erro, quebra a step igual, mesmo que dê erro em uma request só, tá? E a gente deveria focar em transformar tudo isso numa request só em algum momento. Mas assim, eu tô considerando que é temporário, tá? Acho que vale o forcing lá em motores com frequência até eles conseguirem resolver isso internamente. A gente teria esse problema por menos tempo, tá? Seria menos crítico. Eh, ah, legal. Ele já trouxe uma quebra também de possíveis tesques aqui, tá? Que vai ajudar naquilo que vocês falaram, tá? Aqui seria ilegal já ter um aviso dizendo para olhar erro, para alertar em caso de erro, esse tipo de coisa. Seria nesse momento aqui, tá? Então, tá bem completinho aqui. Eu só não avancei meio mesmo nesse desenho, tá? Porque eu só fui discutindo regras por enquanto em trades.

  
  

### **00:50:19**

  

**Renan Santos:** Acho que o que falta amarrar aqui é desenhar mesmo ali como vai ficar o fluxo. Pode ser Miro, pode ser aqui mesmo. Pedir para ela fazer um desenho mais claro de fluxo aqui e gerar as tesques.

**Vinicius Rodrigues:** e

**Renan Santos:** Aí a gente refina com visão mais técnica já tá nome da step, pronto, fluxo certinho aí de qual vai ser a ordem, nome dos campos lá que a gente vai mandar. Acho que o que tá mais fechado aqui é o nome das tags mesmo. Isso já tá fechado lá com com crédito, tá? Então, o que vai partir, o que vai partir daqui é mais essa definição. Fechou? Tem muita informação aqui mesmo, tá? Porque eu não, como eu falei, fiz meio que em cima da hora aqui. É fisco com o Sonetê. Então, só para lembrar de falar mal do Sonetê aqui de novo. Eu acho que se fosse o ópulos, ele não faria,

**Gustavo Bertolino:** Ja.

**Renan Santos:** não jogaria tanto formação jogada aqui, tá? Mas enfim, eh, tá bem completo de formação, tá?

  
  

### **00:51:09**

  

**Renan Santos:** Provavelmente porque eu usei o isso aqui, porque esse aqui tá completo, tá? Só que tem mais informação ali, mais eh coisinhas ali no no artefato do que aqui. Mais detalhes no artefato, tá? Mas eu tô tentando deixar essa documentação mais clara aqui. Aí eu vou atualizando conforme eu vou fazendo eh colocando mais informação aqui no do refinamento, tá? Mas daí a partir de agora eu vou pegar lá o então esse épico aqui mar, vou criar uma spike nele que eu acho que não existe ainda não. Eu vou criar direto ali melhor. Vou criar do do do cloud porque daí ele já eu já quero atualizar essa descrição também, tá? Vou pedir para ele atualizar a descrição aqui com base no que a gente já clarificou, do que precisa clarificar e criar spike. Aí assim que você finalizar ali as testes, então você a próxima é essa aqui.

**Vinicius Rodrigues:** Uma uma pergunta, a step de que vai computar essas tags, ela pode ser criada em paralelo junto com as outras ou ela depende de alguma?

  
  

### **00:52:21**

  

**Vinicius Rodrigues:** Porque ali no no fluxo você viu que ele falou cria lá app na sequência já é computar as tags. Eh, a gente não tem dependência, né? Então acho que a gente já podia adiantar esse processamento para quando chegar na na etapa de análise de crédito, a gente já tá pronto, já tá com as tags prontas, né?

**Renan Santos:** Eu não entendi tua dúvida,

**Gustavo Bertolino:** É, eu também não entendi.

**Renan Santos:** cara.

**Gustavo Bertolino:** Vin.

**Vinicius Rodrigues:** É, é porque a gente vai, a gente vai ter uma step dedicada para computar as tags.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** Certo.

**Vinicius Rodrigues:** O orquestrador vai poder eh eh marcar essa essa step como pending. Em que momento?

**Renan Santos:** Boa. Agora entendi.

**Vinicius Rodrigues:** Temos alguma dependência?

**Renan Santos:** Ela não depende diretamente do Bassin alfo,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** que é a primeira step que a gente tem,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** e ela não tem custo necessariamente.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Então não preciso esperar o bacem alfa passar. Ela pode rodar em paralelo com bacem alfa a partir da criação da lápis.

  
  

### **00:53:05**

  

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Pode ser.

**Renan Santos:** que daí a análise de crédito passa a depender das duas, doen alf e da dessa estética.

**Vinicius Rodrigues:** Boa. Legal.

**Gustavo Bertolino:** Dá para usar um we ali no no orquestrador, então, né, V?

**Vinicius Rodrigues:** Isso. Em vez de guardar o Bacen, agora passa a guardar as duas, né?

**Renan Santos:** Boa bom ponto. Pode ficar na tesca daí do

**Mateus Alcova:** Mas será que Mas será que não vai aumentar muito a o tempo de processamento da lap ali dos steps?

**Renan Santos:** vai reduzir, né? Se a gente rodar em paralela, reduz um pouco.

**Gustavo Bertolino:** É o gargala é quem é quem executa mais.

**Renan Santos:** Vamos dizer,

**Gustavo Bertolino:** É porque é paralelo mate. Então tipo,

**Mateus Alcova:** É,

**Gustavo Bertolino:** pô,

**Mateus Alcova:** se Lan,

**Gustavo Bertolino:** vai rodar.

**Mateus Alcova:** se Lowans demorar muito, né? Eu falo, é mais esse quesito, porque ele vai guardar Luan responder e top,

**Gustavo Bertolino:** É, mas tem que aguardar.

**Renan Santos:** tá,

**Vinicius Rodrigues:** Ja.

**Renan Santos:** tá.

**Gustavo Bertolino:** Ele é pré-hrec para seguir adiante,

  
  

### **00:53:51**

  

**Mateus Alcova:** entendeu?

**Renan Santos:** É isso.

**Gustavo Bertolino:** né?

**Renan Santos:** Esse é obrigatório. Ele tem que aguardar mesmo essa step. Não tem muito o que fazer. Ok. a gente ganha aqui fazendo em paralelo é que sei lá a 100 al leva um segundo e essa step leva um segundo, eu vou sempre levar 2 segundos para rodar na área de crédito.

**Mateus Alcova:** Isso.

**Renan Santos:** Se eu paralisar eu levo um só. Então rodar em parela faz sentido,

**Vinicius Rodrigues:** É,

**Renan Santos:** mas ele é blocker para análise de crédito, tá? precisa primeiro identificar para depois chamar a análise de crédito.

**Vinicius Rodrigues:** mas é bem bem provável que ele seja bem mais rápido do que o Bassen, né? Eh,

**Renan Santos:** Sim,

**Vinicius Rodrigues:** pô,

**Gustavo Bertolino:** M.

**Renan Santos:** é interno.

**Vinicius Rodrigues:** a não ser que seja muito mal estruturado, sem índice e tal, mas eh vai ser, acho que eu acredito que seja uma consulta simples.

**Renan Santos:** Eh, não tenho a menor ideia de métrica desses de point específico lá do da TopAP lá, né?

**Vinicius Rodrigues:** É,

  
  

### **00:54:34**

  

**Renan Santos:** esse processo em topup é CPF,

**Vinicius Rodrigues:** acredito que a chave da busca é CPF, né, pô? Não é possível que não esteja indexada.

**Renan Santos:** acho que é CPF placa, cara,

**Vinicius Rodrigues:** Hum.

**Renan Santos:** porque ele ele topup pelo menos identifica também o cara agora se foram um bom ponto, tá? Deixa eu até voltar aqui. A gente fechou já, mas acho que é só para ficar registrado. Fica no resumo aqui também na cabeça da Mari ali que a Mari vai lembrar de tudo que nós falamos aqui, né? Eh, tem uma das tags aqui, cadê minha lista de tags? que ela essa aqui, ó, que é a autoect. Para identificar isso aqui, a gente usa a placa, tá? Todos os outros aqui é só com CPF. Não importa todo o crosscel que não é alto, né? É um crosscel mesmo que é de outro produto, é só o CPF. Eu só vejo se o meu CPF é o mesmo que tá lá em low. No caso do KED Autoe, eh, a gente precisa olhar a placa.

  
  

### **00:55:29**

  

**Renan Santos:** Eu tô um pouco na dúvida agora do new New Asset, é o segunda garantia. Tá faltando uma tag de segunda garantia de auto aqui também que precisa ter que ele não estou, na verdade, o time de crédito não estou lá, não sei porquê. Ou ela me explicou, eu não lembro,

**Mateus Alcova:** Ка.

**Renan Santos:** tá? Mas segundo a garantia de auto, ele teria que tá aqui, ó. New assel, né? Mas eu eu preferi deixar tudo crocel para não ficar estranho. Se bem que, enfim, tô pensando e e falando ao mesmo tempo. Deixa eu só falar. Eh, teria que ter um new asset crossel autoact aqui também, tá? Que ele é o segundo a garantia de fato aqui de autoacte act que faltou para esse New Asset Autoct e esse paidof Autoact. Eh, ele usa a placa, então a placa é default ali para essa para esse registro, tá? Eh, CPF, placa. Então, mas deve ser de novo índice, tá?

**Vinicius Rodrigues:** Sim.

**Renan Santos:** No na prática, provavelmente o que ele faz é rodar a CPF primeiro.

  
  

### **00:56:26**

  

**Renan Santos:** Se vier um com o mesmo produto, ele usa a placa para diferenciar, para saber se é top ou não. E uma coisa que eu não sei exatamente ainda a decisão aqui, tá? Se por acaso ele pegar um top nesse processo, que o topup aqui seria um mesma placa, tá? Eh, em teoria ele não precisaria taguear esse mesma placa,

**Gustavo Bertolino:** M.

**Renan Santos:** porque não é pra gente ter uma uma tag dessa,

**Gustavo Bertolino:** Eu ia,

**Renan Santos:** porque esse seria o aí E

**Gustavo Bertolino:** eu ia perguntar alguma coisa parecida, tipo se ele identificado como top. Isso não tem não tem que interferir em nada no workflow que ele vai seguir, né?

**Renan Santos:** é, ele tem que ignorar se for top, cara, porque não é para ele criar tag para top. A gente não vai mexer em nada na lap para trocar para para nada. É que o por padrão não deveria acontecer. A PQ já deveria não deixar eh a PQ deveria, deixa eu ver, não é que eu tô falando que o L top vai passar por aqui também, né?

  
  

### **00:57:21**

  

**Renan Santos:** Então,

**Gustavo Bertolino:** Exato.

**Renan Santos:** quase que obrigatoriamente ele vai acontecer isso pros litopac. Aliás, obrigatoriamente vai acontecer isso pro Litopac.

**Vinicius Rodrigues:** É, vai, vai, é que na esteira antiga acontece isso hoje, né? O, o, ele entra pelo canal de first low e a gente identifica como top, sobe a tag. E é assim, é um número significativo de leads que vem pelo canal errado, né?

**Renan Santos:** Isso, mas isso aí é um problema que ressuscitação vai ter que resolver lá.

**Vinicius Rodrigues:** Certo?

**Renan Santos:** A gente não deveria deixar passar o lead aqui, tá?

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Porque lá a gente resolve na mão. Le passa com first low, alguém cancela, cria na mão topo para poder resolver aquele lead. A gente não deveria resolver dessa forma aqui, tá? Só que quem tem que tomar essa decisão não é essa step. Isso que eu queria dizer. Então, se a gente pegar por acaso um top aqui, ele não gera tag, só ignorar essa tag, tá? Eh, ou na PQ vai falar alguma coisa diferente ou análise de crédito vai identificar ali alguma coisa diferente aqui.

  
  

### **00:58:14**

  

**Renan Santos:** A PQ não deveria deixar passar se não tiver no fluxo certo. Quando for o fluxo certo, ele vai passar nessa step e ele vai taguear ali, né, tipo as outos outros cross e esse não precisa taguear porque não faz sentido. A gente já sabe que é um topup. Eh, e é isso, tá? São esses dois cenários. O lead que vem errado, a PQ deveria resolver. o lead que vem certo, que é o do fluxo de top mesmo, tá passando por essa step, ele só deveria ignorar a a tag, tá?

**Vinicius Rodrigues:** Mas como a PQ sabe que o Lid,

**Gustavo Bertolino:** Mas eh não pode falar,

**Vinicius Rodrigues:** desculpa, é,

**Gustavo Bertolino:** V.

**Renan Santos:** A PQ sabe,

**Vinicius Rodrigues:** é, é.

**Renan Santos:** a PQ tem um tem algum recurso lá que é do próprio motores, tá? Que a própria política consegue identificar essa top,

**Vinicius Rodrigues:** Hum.

**Renan Santos:** inclusive é o que a gente usa para não deixar top vir para isso já existe na PQ lá, ele consegue identificar. Não sei agora a efetividade disso, tá?

  
  

### **00:59:04**

  

**Vinicius Rodrigues:** Tá.

**Renan Santos:** Não sei qual que é informação. Eu acho que eles usam o tal do RDA agora, Vini, que é o novo lá, que seria o que substitui a planilha lá,

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** a lista,

**Renan Santos:** tabela lista PA,

**Gustavo Bertolino:** né?

**Renan Santos:** que eles chamava isso, esse RDA que é que substitui.

**Gustavo Bertolino:** P é eles

**Renan Santos:** Então, a motores usa esse RDA para identificar seu top.

**Vinicius Rodrigues:** Ah, é, é um bom.

**Gustavo Bertolino:** têm somos via cri mesmo, sabe? De eles imputam essa lista de de 15 em 15 dias

**Vinicius Rodrigues:** Sim. É legal. Mas é é, mas acho que é importante eh questioná-lo sobre a efetividade efetividade da da dessa desse crio deles,

**Gustavo Bertolino:** e porque tem uma defasagem de

**Vinicius Rodrigues:** né? Desse dessa restrição, desse filtro.

**Gustavo Bertolino:** 15 dias, inclusive.

**Vinicius Rodrigues:** Pois é, exato, né? É por isso que caiu tanto lead pra gente.

**Renan Santos:** Então essa defasagem aí é histórico da hista, tá? Essa nova não deveria ter esse problema.

**Gustavo Bertolino:** Ah, tá.

  
  

### **00:59:49**

  

**Renan Santos:** Pelo que eu entendi,

**Gustavo Bertolino:** Entendi.

**Renan Santos:** esse RDA, ele deixa de ser uma assim, pode ser que ele é aquele negócio, né? Pode ser que eu construi um RDA que ele tá sendo alimentado da lista e agora ninguém vê a lista, mas a lista existe lá ainda. Pode acontecer, mas em teoria ele não deveria ter esse problema, tá?

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Até tem um esquema agora que o leit top ele só é criado via campanha. Não sei se é pro futuro é isso que eles querem, tá? Mas ele ele tem que é mais ou menos como a gente fazer com né? O link top só é criado dessa campanha.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Então o link top que cadastra via ele não passa mesmo, não deveria passar. O ponto é como tratar esses links, tá? a gente deveria direcionar ele pro ecto de alguma forma, que é o que a gente queria fazer na est antiga também, nunca fez, mas é isso aí. É reestruturação que tem que entender ali o processo, tá?

  
  

### **01:00:32**

  

**Renan Santos:** Eu só queria citar isso para que isso não interfira aqui na nossa definição de tags, tá?

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Fechou aí, Marita. Quando pegar spike, só avisa a gente que não tiver dúvidas lá dentro.

**Gustavo Bertolino:** Ô, ô, ô, ô,

**Renan Santos:** Ah, você mandou uma dúvida aqui,

**Gustavo Bertolino:** Renato,

**Renan Santos:** desculpa, eu não vi.

**Gustavo Bertolino:** não,

**Renan Santos:** É isso.

**Gustavo Bertolino:** a dúvida que eu mandei é mais é sobre o que a gente falou agora, né, do tipo se é top, ele vai ignorar, ele não vai marcar ele esse lead. Eh, e isso não também, isso tampouco vai determinar o fluxo desse lead, né? Porque isso já tá meio que definido lá nos workflows respectivos, né? For tem o seu e top tem o seu.

**Renan Santos:** Perfeito. Não vai ter nenhuma variação de fluxo para nenhum dos dois leads, tá?

**Gustavo Bertolino:** Hum.

**Renan Santos:** Todos, pelo menos por enquanto. Em teoria é uma coisa que Topap aproveita, tá? a gente não aproveita nesses aqui. Em teoria, um segundo a garantia, eu não precisaria pegar documentoscopia, talvez não precisaria pegar biometria.

  
  

### **01:01:39**

  

**Renan Santos:** Biometria, acho que é mais por segurança para saber se na alteração é a mesma, é a pessoa que tá solicitando, né? Isso talvez. Mas renda não precisaria. Residência, cara, por mais que seja não isento com os dados, não precisaria. Eu tenho todos os dados dessa pessoa num contrato ativo e ele tá pedindo para uma placa nova. Eu não deveria validar nada além da placa, sabe?

**Gustavo Bertolino:** M.

**Renan Santos:** Não precisaria. Só tenho que garantir que é a pessoa. A gente não faz isso na esteira antiga e não pretende fazer agora. Vai continuar sem fazer. Só que a gente viabiliza isso com o tempo por ter essas formações já mais padronizadas, tá? Então, pode ser que no futuro a gente faça algum desvio para esses leads. Mesmo caso um Crossel, se eu tenho um Crossel de home, seja ativo ou quitado recente, eu posso tratar um quitado mesmo, né? Que quitou faz um mês e eu tô chamando de novo. p\*\*\*\*, só validar alguns dados, não precisa pegar comprovante, eu sei quem é a pessoa, talvez eu não precisa, ou talvez sim, enfim.

  
  

### **01:02:25**

  

**Renan Santos:** Aí o a a BU decide, sabe? Mas a gente pode aproveitar essas vantagens do futuro.

**Gustavo Bertolino:** Sì.

**Renan Santos:** Hoje não muda nada. Hoje vai ser, vai passar por todo o processo. Bom,

**Vinicius Rodrigues:** Ô Renan, uma só uma pergunta rápida. Eh, por que que a gente decidiu eh criar uma step para fazer a computação das tags em vez de fazer isso junto com a criação da LAP, como a gente havia planejado lá no início?

**Renan Santos:** boa. Eh, peguei sem questionar uma definição do Renato, tá?

**Vinicius Rodrigues:** Entendi.

**Renan Santos:** Vou vou colar aqui que é mais fácil do que eu ler, mas vou colar e vocês podem ler junto, tá? Essa aqui é a resposta completa.

**Mateus Alcova:** А

**Vinicius Rodrigues:** Não. Ah, não é não.

**Renan Santos:** É pergun

**Vinicius Rodrigues:** Já tô já tô imaginando a criação da LAP lá no no L Products mesmo.

**Renan Santos:** isso é é nesse ponto de vista, tá? Então ele colocou aqui, ó, para filter está no low application.

**Vinicius Rodrigues:** Aham.

**Renan Santos:** Low simulation auto refinim chama o mesmo PF no con.

  
  

### **01:03:18**

  

**Renan Santos:** Então hoje o low and simulation auto refin ele chama lap.

**Vinicius Rodrigues:** Sì.

**Renan Santos:** Se eu fosse criar uma regra de antes de criar lap, teria que ficar nele. No futuro, quando ele não existir, vai ser direto de aquisition e aí a regra teria que ficar em Inquisition. Então, por isso que talvez tem que ficar interno, tá? Eh, aí ele colocou a recomendação, né? não mexer noquisition. Eh, tag de crossell são regras de negócio. Enfim, no modelo em que eu, se fosse o modelo em que sempre acquisition gera só o evento e o long products cria poderia ser antes. Eu poderia colocar uma regra antes, só que faz sentido estar no orquestrador porque ele já é uma regra de orquestração, sabe? Eu posso definir em algum momento criar essas tags só no final,

**Vinicius Rodrigues:** Так.

**Renan Santos:** não precisa desistir já nascer com elas, né?

**Vinicius Rodrigues:** Sim, mas eh eh é eh eh para mim para mim isso dá na mesma eh a gente porque para mim LAN Products tá eh hoje Auto Lowans cria eh de certa forma depois que L Simulation e roteia pra gente.

  
  

### **01:04:22**

  

**Vinicius Rodrigues:** Só que isso acontece logo depois que a gente recebeu o evento de acquisition. A gente só passa por L Simulation, mas é só porque é o caminho que a gente tem para passar. para low products e vai ser a mesma coisa, só que agora vai ter um buy, mas a em síntese o fluxo é o mesmo, é o evento chegando. O que muda é só quem é só quem reage a esse evento.

**Renan Santos:** Mas pela mensagem do Renato aqui,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** ele tá me falando que Long Simulation ref chama o end point,

**Vinicius Rodrigues:** não,

**Renan Santos:** tá?

**Vinicius Rodrigues:** não, LAN Simulate. Hoje hoje a gente tem a flag para rotear, então a gente tem o a flag flag smith para entender, pô, vai pra nova esteira ou não. Quando a gente, quando a gente decide pra nova esteira, a gente já tga um evento assíncrono que vai criar a LAP. Então, todo o processo acontece dentro do auto do autoec.

**Renan Santos:** Boa. Mas aí pega essa primeira frase aqui que o Renato me mandou.

  
  

### **01:05:11**

  

**Renan Santos:** O AOAS não cria lápis desde 210. Pode ser uma alteração recente, tá?

**Gustavo Bertolino:** Ah, é que agora passou para low application essa criação, Vini. Acho que é nesse ponto que ele tá.

**Renan Santos:** É isso. Isso que eu Isso que eu entendi,

**Gustavo Bertolino:** Ele tá tá de chama.

**Vinicius Rodrigues:** Ah.

**Renan Santos:** tá? que ele já modificou pro Auto AT Lons não criar, porque senão não viabilizaria lá o o esquema dele lá,

**Vinicius Rodrigues:** Sim, sim.

**Renan Santos:** né?

**Vinicius Rodrigues:** Não, mas de boa.

**Gustavo Bertolino:** Mas ainda assim,

**Vinicius Rodrigues:** Entendi.

**Renan Santos:** Mas eu mas assim,

**Gustavo Bertolino:** ainda assim o Vini tem um ponto do tipo, ah, beleza, agora no aplication que faz essa criação, por que que ela já não embute ali a segmentação também?

**Renan Santos:** a Lô,

**Gustavo Bertolino:** Assim,

**Renan Santos:** entendi, entendi.

**Gustavo Bertolino:** eu aí contraargum

**Vinicius Rodrigues:** É independente de quem cria,

**Renan Santos:** Ela poderia,

**Vinicius Rodrigues:** né?

**Renan Santos:** ela poderia buscar na hora da criação,

**Vinicius Rodrigues:** É.

**Renan Santos:** mas é que daí acho que é feito colateral também,

**Gustavo Bertolino:** isso é,

  
  

### **01:05:50**

  

**Renan Santos:** né?

**Vinicius Rodrigues:** É.

**Renan Santos:** Você fazia mais de uma coisa.

**Gustavo Bertolino:** eu acho que é por uma questão de latência e separar mesmo o fluxo de uma criação da segmentação para

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** lápis.

**Vinicius Rodrigues:** mas é eu eu acho que essa ideia de de criar na lap se a gente identificar que o workflow que vai ser acionado vai depender dessa identificação da tag, que é justamente o ponto que a gente tá falando aqui, né, de lead stop que entra pelo canal de first low, porque hoje se a gente, por exemplo, hoje, se a gente se cai no nosso workflow e a gente identifica que é top, a gente vai ter que encerrar esse workflow e criá-lo. no workflow de reestruturação.

**Gustavo Bertolino:** M.

**Renan Santos:** Sim,

**Vinicius Rodrigues:** Se se a gente faz isso antes de gerar a própria LAP, a gente tem a gente tem o controle para decidir de qual workflow vai nascer. Então fica só com uma dica se for por esse caminho,

**Renan Santos:** só que pensa,

**Vinicius Rodrigues:** né?

**Renan Santos:** pensa que Topap cria lápis de forma diferente.

  
  

### **01:06:38**

  

**Renan Santos:** Eles teriam que fazer a mesma regra que a gente faria, sei lá, no low, por exemplo, para criar, sabe? Porque não é o act que cria o link de top hoje, a lapis é um processo,

**Vinicius Rodrigues:** Sim,

**Renan Santos:** nem sei quem que cria hoje lá,

**Vinicius Rodrigues:** sim.

**Renan Santos:** é um processo que roda um app lá,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** não sei onde passa.

**Gustavo Bertolino:** Mas entra pelo por lli.

**Renan Santos:** Sim, o application sim, mas não, se fosse fazer antes, é outro sistema,

**Gustavo Bertolino:** Ah, sim.

**Renan Santos:** não é o mesmo sistema que tá criando a laparia a regra. Mas assim, ó, eu concordo com a ideia da step, tá? Eh, eu acho, eu eu propus, na verdade, antes já na criação da LAP, que foi a pergunta que eu fiz para ele ali, eh, e aí ele explicou, mas eu entendi, cara,

**Vinicius Rodrigues:** Não,

**Renan Santos:** olhando pro futuro,

**Vinicius Rodrigues:** boa.

**Renan Santos:** como é aquisition que criaria, não faz sentido aquisi essa regra. E aí ele colocou uma frase aqui também, ó, tipo,

**Vinicius Rodrigues:** Ah,

  
  

### **01:07:22**

  

**Renan Santos:** a criação da LAP é parte de entrada de plataforma e as tags de Crossel são regras de negócio da W.

**Vinicius Rodrigues:** boa.

**Renan Santos:** Pode ser que eu tenha um produto que não vai criar tag, que não quer, não precisa, não faz diferença para análise de crédito dele ali.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Eh, autofim, por exemplo, não precisa saber o crossel lá porque não faz diferença para eles e eles puxam para cá. Então, não faz sentido na criação, entendeu?

**Vinicius Rodrigues:** B.

**Renan Santos:** Eu cria lápis sempre do do de uma fonte que não se aquision tivesse essas

**Vinicius Rodrigues:** Uhum. Dá um boom.

**Renan Santos:** regras. Perfeito. Aí eu acho que daria para para ter na criação.

**Vinicius Rodrigues:** Não, boa. Legal. Acho que é mais para estressar a solução mesmo. É para sentido, sim. Yeah.

**Mateus Alcova:** Boa. E aí, uma dúvida sobre o o orquestrador ali, eh, vocês comentaram de ser então o paralelo pós eh bassen autorization, certo? Aí o Gu falou do AL, certo? O A seria mais pro final mesmo, nos steps finais ali, né?

  
  

### **01:08:17**

  

**Mateus Alcova:** ou até onde ele aguardaria. Sim,

**Gustavo Bertolino:** Ah, que ele seriam duas dois steps em paralelo, né? O Bassen e esse step de de de tag.

**Mateus Alcova:** tá? Então,

**Gustavo Bertolino:** Aí tem que esperar os dois para para então abrir o step de crédito análise.

**Mateus Alcova:** ah,

**Gustavo Bertolino:** Seria isso,

**Mateus Alcova:** essa era essa era a dúvida se esperaria mesmo.

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** É, isso pode aumentar então o número de aguardando pros próximos passos, né? Tipo, o usuário ficar muito ali na tela de processando dados, né?

**Renan Santos:** É, pode aumentar um pouco.

**Gustavo Bertolino:** pode aumentar um pouco, mas acho que não vai ser assim,

**Mateus Alcova:** muito, né?

**Gustavo Bertolino:** não vai ser um um aumento tão tão grande pegando

**Mateus Alcova:** Pô,

**Gustavo Bertolino:** assim, eh,

**Renan Santos:** 1 msundo.

**Gustavo Bertolino:** é, eu acho que não teria um impacto relevante assim.

**Mateus Alcova:** perfeito, gente.

**Renan Santos:** Vamos, vamos botar essa meta então na na tarefa aqui. No máximo um segundo. Pode rolar com mais de um segundo aí, imagina.

**Vinicius Rodrigues:** Eh, primeira coisa, Maria, olha o tempo de latência desse end point do do Lance.

  
  

### **01:09:17**

  

**Vinicius Rodrigues:** Se se for muito alto,

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** pô, apareceu lá 5 segundos. Aí a gente tem que aí a gente tem que repensar, né?

**Mateus Alcova:** É uma boa mesmo.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** Mas é,

**Mateus Alcova:** V.

**Vinicius Rodrigues:** se bem que a gente também não tem muita alternativa,

**Renan Santos:** Não tem alternativa,

**Vinicius Rodrigues:** né?

**Renan Santos:** cara.

**Mateus Alcova:** É,

**Renan Santos:** Se eu rodar antes,

**Vinicius Rodrigues:** É.

**Renan Santos:** rodar depois,

**Mateus Alcova:** cara, o problema,

**Renan Santos:** não dá.

**Mateus Alcova:** o problema que, pelo que eu entendi, é, a gente vai bater em Lowans e a gente vai bater em top também, né?

**Renan Santos:** Não, não,

**Vinicius Rodrigues:** Não,

**Renan Santos:** top não existe.

**Mateus Alcova:** E tenta só Luan.

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** só Só

**Gustavo Bertolino:** só long e a

**Renan Santos:** É,

**Mateus Alcova:** É sempre Lance. É que vai ter tudo lá, né? Verdade. Tudo tá tá em Lance.

**Renan Santos:** é o o top o top ali,

**Vinicius Rodrigues:** Ja.

**Mateus Alcova:** Faz sentido.

**Gustavo Bertolino:** Mas tem

**Renan Santos:** cara, ele só usei ele de exemplo porque ele carrega a regra hoje para pegar essas informações da low e transformar em tags.

  
  

### **01:09:50**

  

**Renan Santos:** É mais ou menos.

**Mateus Alcova:** Ah,

**Renan Santos:** É só para usar como exemplo ali mesmo.

**Mateus Alcova:** tá perfeito. Beleza.

**Gustavo Bertolino:** eh tem o a busca emquisition para pro crossell de seguros, né?

**Renan Santos:** Ah, tá. A de acquisition. Sim.

**Gustavo Bertolino:** Eh,

**Renan Santos:** Aí você tem uma chamada para acquisition. Deixa eu pensar. É porque a Step tá fazendo, então você tem uma chamada paraquisition para pegar essa informação do CREL de seguros e uma chamada para Lowan para pegar o restante.

**Gustavo Bertolino:** isso.

**Mateus Alcova:** Ah, mas daí é um promal ali, né? Os dois ao mesmo tempo.

**Renan Santos:** É, e aqui eu tô chutando,

**Mateus Alcova:** É legal.

**Renan Santos:** cara, eu tô chutando que é só uma chamada para low que teu papo faz, tá? Eu não conheço o código, eu tô chutando que tudo tá em low. Talvez essa antecipação de salário não fica em longo e ele pega de alguma outra chamada. Aí acho que vale o que você falou dev latência lá, querido, o que que o anterior faz, porque pode ser que ele faça mais chamadas, tá?

  
  

### **01:10:38**

  

**Renan Santos:** Eu tô deduzindo aqui que boa parte vai est no London, mas pode ser que não. Então só para confirmar

**Ronaldo Dias:** em trazendo histórico, tá? Eu acho que em home a gente batia em Luan para tudo, menos para o consignado antigo, porque eu acho que aí tinha que bater no Dexter.

**Renan Santos:** em Ah,

**Mateus Alcova:** É,

**Ronaldo Dias:** Eu lembro de alguma coisa do tipo.

**Renan Santos:** mas mata isso aí, né? Existe isso aí, né?

**Mateus Alcova:** cara, ainda existe.

**Renan Santos:** Put, que triste, hein, cara?

**Mateus Alcova:** É, mas eu acho que a, se não me engano, o pessoal tá migrando agora o a antecipação de salário para para longas daí, eu acho, sabe? ou jáou, não sei.

**Renan Santos:** Mas da nossa lista de tags aqui não tem esse, né, que você tá falando. Cadê pay?

**Mateus Alcova:** Tem é o salar e a não, pera aí, deixa eu ver.

**Renan Santos:** Porque tem payroll só aqui.

**Mateus Alcova:** Você não tá mostrando no artefato,

**Ronaldo Dias:** Yes.

**Renan Santos:** Pay low não tô mesmo seu nome.

**Mateus Alcova:** tá?

  
  

### **01:11:29**

  

**Mateus Alcova:** Você tá no tranquilo. É o

**Renan Santos:** P low que é o corel que tá consignado. E aqui também tem para o tira o mesmo esquema, mas não tem outro além desse? Ah, cara, eu acho que elas já reduziram isso aqui, tá? Deixa eu dar uma olhada no original, né?

**Mateus Alcova:** Como assim?

**Ronaldo Dias:** É,

**Renan Santos:** Pera aí.

**Ronaldo Dias:** mas Vin explicando enquanto isso o que é o Dexter. O Dexter é o legado de benefícios,

**Mateus Alcova:** É verdade.

**Ronaldo Dias:** acho que da época de Credit ali em PHP. Aí detalhe também.

**Vinicius Rodrigues:** Ô louco.

**Mateus Alcova:** Eu sou dessa época aí, Ronaldo. Que doideira,

**Ronaldo Dias:** Então,

**Mateus Alcova:** né?

**Ronaldo Dias:** mas você não vê credit não? Você acredita?

**Mateus Alcova:** Sim,

**Ronaldo Dias:** Credito.

**Mateus Alcova:** eu sou da Cit.

**Ronaldo Dias:** Você vê de crédito.

**Mateus Alcova:** Eu sou da Cit.

**Ronaldo Dias:** Ah,

**Mateus Alcova:** Caraca,

**Ronaldo Dias:** então é um PHP da

**Mateus Alcova:** ma é um PHPão lá, Vini faz tudo lá.

**Ronaldo Dias:** massa.

**Mateus Alcova:** Que faz tudo lá.

  
  

### **01:12:16**

  

**Mateus Alcova:** É um core. É o core.

**Ronaldo Dias:** É o core da da época da Credit.

**Mateus Alcova:** É.

**Vinicius Rodrigues:** Pô, Mat, você tá aqui há muito tempo, hein?

**Mateus Alcova:** Caraca, surreal, gente. Agora vocês fez parecer um

**Ronaldo Dias:** Pô, é agora. Agora fato curioso. Quanto tempo você tinha de crédito? Porque o tempo que conta seu aqui é acreditas.

**Mateus Alcova:** eh, eu tinha poucos meses,

**Ronaldo Dias:** Ah,

**Mateus Alcova:** eu acho que é acho que em torno de uns se meses a 8 meses

**Ronaldo Dias:** então não soma tanto não.

**Vinicius Rodrigues:** Ah.

**Mateus Alcova:** assim.

**Ronaldo Dias:** Aí o Mat vem e fala assim: "Não, porque eu já tava, sei lá, 5 anos na Credit." Aí

**Mateus Alcova:** Imagina 15 anos de créditos. Muito bom.

**Ronaldo Dias:** ai boa.

**Renan Santos:** Ah. Achei aqui, cara. Esse aqui que eu peguei de base lá, tá? Da antiga, então já já não tinha mesmo, tá? Porque pay lá era só esse creditas story long. Aí se for esse que se esse crossel consignado aqui for o que o Ronaldo tá falando, talvez ele, o teu faça alguma coisa do tipo lá, tá?

  
  

### **01:13:10**

  

**Renan Santos:** Porque tem o novo consignado e não existe uma tag novo consignado, pelo pelo que eu vi. Eh, então talvez nessera antiga ninguém atualizou para esse novo consignado. Parecer como coracel lá, tal. que daí imagino que seja uma PI nova. Se o antigo ainda é válido, pode ser que esse processo consignado seja isso daí. Mas a gente confirma ali do que top faz, tá?

**Ronaldo Dias:** Ou o consignado novo bate em low e foi meio transparente.

**Renan Santos:** É, não sei.

**Ronaldo Dias:** É,

**Renan Santos:** Vamos descobrir olhar.

**Ronaldo Dias:** tem que olhar.

**Mateus Alcova:** Ja.

**Vinicius Rodrigues:** cara no fim é é a essa essa consulta ela é muito reaproveitável entre as BUUS, né? Eh, então já dá para tentar quando for implementar isso de uma forma bem extensível, né? Eh, para garantir a reusabilidade desse desse mesmo código depois.

**Renan Santos:** Isso. Por isso que eu mudei o nome até cara do crossell autoact, porque originalmente ele seria tipo, ele não é crossell, então ele seria paydo off ou o outro lado. Seria isso que é o K crédit que eu trouxe lá.

  
  

### **01:14:17**

  

**Renan Santos:** Só que daí você tem que ficar,

**Vinicius Rodrigues:** M.

**Renan Santos:** se for home, eu tenho que tirar o prefix crossell de home e tal. Uma sugestão que eu queria fazer, que eu não quis fazer agora no coiso, é que como tudo vai ter crossel no nome agora escrito, tirar o crosscel do porque se você Ah, eu parei de compartilhar,

**Ronaldo Dias:** Bom,

**Renan Santos:** né? Mas se você olhar a lista aqui completa,

**Ronaldo Dias:** ó, eu trazendo trazendo exemplos de home de novo. Em home a gente listava os produtos que esse cliente tinha.

**Renan Santos:** é isso, ó. Se você olhar aqui, ó, todos t crossel no nome.

**Gustavo Bertolino:** M.

**Renan Santos:** O que é crossel, o que é o ativo, tudo tá com crossel. Aí o que eu manteria crossel, talvez esses aqui para não ficar perdido, uma tag insurance escrito lá. Esses aqui seria paid off sem crossel. O que importa é o produto na prática. Falta de ser crossell não faz diferença porque todos eles tm o mesmo prefixo paf crossell. E aí aqui eu acho que crossell.

  
  

### **01:15:09**

  

**Renan Santos:** Então também é uma opção não botar crossel nome na tag. O que não significa que no texto não coloque, tá? Eu posso tirar da tag, mas lá no texto do Becof, como o Becof traduzir, aí fica o que é melhor para BU. Se a BU entender que é croacel é mais, é melhor aqui em alto e lá em home o pessoal entender que só colocar consignado já tá bom, é o texto do backofice, tá? A diferença. Então fica de sugestão também aí sugestão não, que que vocês acham? Dá para diminuir, né? Porque tag é coisa nossa, não importa para eles lá. É a gente que vai registrar na lap. que importa para eles é o texto só aqui, tá? Faz sentido não ter esse croaccel no nome de todo mundo aqui. Um,

**Gustavo Bertolino:** São os Isso aí são os os enuns.

**Renan Santos:** um voto sim, eu boto marcado.

**Gustavo Bertolino:** Isso aí são os enuncios pra gente classificar o o lead, né?

**Renan Santos:** Isso é nunca a gente vai cadastrar na Lap e vai passar pra política.

  
  

### **01:16:08**

  

**Renan Santos:** Aí a política vai traduzir também BCNUM para uma decisão deles lá.

**Gustavo Bertolino:** É, parece que se tá em todos ali, a gente não precisa dele para diferenciar nada. Até porque são as outras, os outros termos que acabam sendo em sumo pra gente diferenciar. Então acho que daria para tirar assim. É parecido com o cenário ali do do dos map dos enuns de garantidor, né?

**Mateus Alcova:** Sì.

**Gustavo Bertolino:** A gente tinha colátero em todos. Aí a gente entendeu que tava mais copan do que algo para para diferenciar para diferenciar o o lead com garantidor ou não, né?

**Renan Santos:** Nossa, mais um negócio aqui perdido. Ah, que é o histórico da ver o nome também.

**Mateus Alcova:** Так.

**Renan Santos:** Boa. Fechou. Então eu vou deixar aqui como sugestão já, Mari, apesar da documentação provavelmente ainda trazer esse crossel em algum lugar, a gente tratar como sem crossel, tá? Ou pelo menos abrir a dúvida lá pro pessoal. Deixa eu ver se Não, não precisa abrir a dúvida, não. Fica a decisão nossa.

  
  

### **01:17:18**

  

**Renan Santos:** Como eu falei, a tag é só nossa. O que importa é que motor tem que saber qual que é a taga que a gente definir aqui. Isso que é que importa ali. E como já tem o prefixo paof new asset, que são prefixos que vão ficar comuns a todos, a gente já sabe do que se trata, não precisa ficar tudo marcado como procel na lata. Meu único receio é se a gente fosse agrupar tudo isso aqui numa coisa só lá no no back, por exemplo, assim, para tipo para lá para saber que isso tudo tem relação com o outro. Mas como são tags abertas que a gente tá trazendo na lápis, acho que não vejo muita necessidade, tá?

**Gustavo Bertolino:** Mas, por exemplo, se a gente tira crossell, o termo ali dos enuns, ainda assim todos vão ter payoff, por exemplo. Mas isso é necessário para diferenciá-lo do new do new asset,

**Renan Santos:** Todos esses aqui,

**Gustavo Bertolino:** né?

**Renan Santos:** isso, eles querem diferenciar o que é Newácf.

**Gustavo Bertolino:** Ah.

**Renan Santos:** E esses aqui são os que não tem nem o nem pidrófil.

  
  

### **01:18:17**

  

**Renan Santos:** Não faz sentido prefixo fica cross

**Vinicius Rodrigues:** Acho que começou interno, né, na no Enum. Será que

**Renan Santos:** é cara, eu tô pensando em semântica mesmo. Deveria ter, cara, só que a semântica tá errada. Deveria ser crossell, pido off, crossell, eh, new asset, alguma coisa. Porque olhando pras tags, que que eu vou ter lá nas tags? Eu vou ter o return coletor guarantor. Para eu ter uma relação entre o grupo de tags, eu usaria o prefixo. Aqui eu tô relacionando como se fossem três coisas diferentes, entendeu? Mas eu não tenho uma relação única entre as três coisas aqui também de novo pode não ser necessário. Só tô pensando alto aqui. Vamos manter assim melhor.

**Mateus Alcova:** Eh, quer seguir?

**Renan Santos:** Vamosar essa discussão.

**Mateus Alcova:** Ah, boa. Fech. Perfeito. Ia falar,

**Renan Santos:** Tia dar uma sugestão diferente.

**Mateus Alcova:** não ia falar se você quer seguir a mesma questão do padrão de nomes de steps, né? Tem um tem uns domínios, tem domínio, ação e alguma coisa assim.

  
  

### **01:19:19**

  

**Renan Santos:** Isso.

**Mateus Alcova:** É,

**Renan Santos:** Exato.

**Mateus Alcova:** a gente criou.

**Renan Santos:** Teria uma relação mais clara.

**Mateus Alcova:** Aham. Eu lembro que o Marcelinho tinha fechado uma tarefa dessa, tentar achar aqui.

**Renan Santos:** Isso porque eh trazendo pela taxonomia aqui,

**Mateus Alcova:** Depois eu mando paraa Mari.

**Renan Santos:** vamos dizer assim, eh crosscel é o grupo,

**Mateus Alcova:** Aham.

**Renan Santos:** né? Deveria ser crossel primeiro, depois o subtipo, depois o produto. E nesses casos aqui, como não tem subtítulo, seria crossel e produto para para ser uma estrutura única,

**Mateus Alcova:** Perfeito.

**Renan Santos:** né? que é mais ou menos o que a gente quer que seja aqui. Aí nesse caso eu manteria o crossel que dacho que faz sentido para agrupar tudo, tá? Só que ficaria ao contrário. Crosselline asset a line, por exemplo.

**Mateus Alcova:** É, o Vin tem um ponto aí também, né? O new new asset.

**Renan Santos:** É que esse new, eu eu entendo o ponto ali, né? Não é não é muito bom mesmo, cara. Mas eh porque não é necessariamente a segunda garantia, sabe?

  
  

### **01:20:21**

  

**Renan Santos:** Que a gente chama lá. O enum atual é secondarti, tá escrito em inglês. Primeiro que ele chama de garanti na na tag lá, tipo segunda garantia literalmente, né? Só que não é nem sempre nem sempre a segunda, né? Poderia ser, sim. Na época do estudo tinha essa opção lá também. Outra garantia,

**Mateus Alcova:** Odset.

**Renan Santos:** different garante, tipo, tinha alguns nomes lá que a gente tava pensando e o New ficou mais,

**Mateus Alcova:** Tier 2.

**Renan Santos:** é,

**Mateus Alcova:** Tier dois.

**Renan Santos:** o New ficou mais claro, mas pense que que é o novo asset, né? Já tem um, agora é um novo. Mas o Ronaldo trouxe um ponto interessante, talvez, pra gente até desfazer esse new, tá? que é a questão de que a tradução eu nem tô colocando nova, eu tô colocando ativo. Poderia ser crocelo, crocelof produto, que é o quitado, né? Pido off também é muito bom, tá? Se tivesse um termo, um uma palavra só. E tô tô aberto aqui, tá?

  
  

### **01:21:32**

  

**Renan Santos:** a sugestão aqui de alteração também, se quiserem já trazer alguma coisa. Mas eu acho legal a ideia do Active, tá? Pelo texto que a gente colocou aqui,

**Gustavo Bertolino:** Hum. Ao invés de ser new, colocar o active asset, alguma coisa.

**Renan Santos:** não, nem precisa do asset,

**Gustavo Bertolino:** É isso.

**Renan Santos:** né? Porque daí eu não tô falando que é uma nova garantia, eu tô falando que é um cliente que tem um um produto ativo.

**Gustavo Bertolino:** Ah,

**Renan Santos:** Eu tô mudando a a dinâmica,

**Gustavo Bertolino:** tá.

**Renan Santos:** né, de como informa seria o contrato ativo, né? Ao invés de a gente pode separar em contrato ativo, contrato quitado, por exemplo.

**Gustavo Bertolino:** Boa.

**Mateus Alcova:** Так.

**Gustavo Bertolino:** Ficaria active active alto fim,

**Renan Santos:** Só que o quitado

**Gustavo Bertolino:** active refim do off fim e assim por

**Renan Santos:** é um para cada um aqui.

**Gustavo Bertolino:** diante.

**Renan Santos:** Uhum. Mas eu coloquei a curacel, tá? Aí,

**Gustavo Bertolino:** Ah,

**Renan Santos:** nesse caso,

**Gustavo Bertolino:** você colocaria o coração

**Renan Santos:** eu acho que eu tô com a ideia de botar o Curacel como prefixo principal, eh, e o subprefixo se ele é ativo ou se ele é quitado.

  
  

### **01:22:33**

  

**Gustavo Bertolino:** é, eu acho melhor do que Newton.

**Renan Santos:** Boa. Eh, não vou atualizar aqui, Mari, mas acho que leva isso em mente daí para pra gente trocar, tá? onde tá ali o eh, croacel e o nome do produto, a gente modificar a ordem, tem um curacel primeiro para ser o prefixo e no lugar de new ass colocar active. Então, ficaria curacel active produto e no paido off ficaria curacel paid off produto. Paidof dá para manter porque só paid vai ficar meio estranho, ficar muito solto ali, né? sem W off, até como termo inglês, que o WF é mais ou menos a ideia de que tá mesmo paidof e não tem uma outra definição muito mais clara. Fechou? É isso. Passamos um pouquinho, mas acho que deu para dar um contexto completo. Não é uma entrega tão grande, tá? Mas o contexto dela, principalmente Mate, Mari, que não tem o contexto de alto, acho que eu queria passar muito isso assim, tá? Isso já acontece na estira de alto,

**Mateus Alcova:** Bem legal.

  
  

### **01:23:41**

  

**Renan Santos:** por isso que a gente conhece. Então é legal para e tem muitas mudanças aqui também. Acho que é legal para vocês pegarem esse essa essa visão completa. E aí, Mari, partir aqui é mais fazer o desenho ali. Acho que como eu falei, o que a gente discutiu aqui é a parte fácil teoricamente, apesar de ter bastante coisa, que é a parte de só alterações no no nosso fluxo. Eu falo fácil porque é comum, tá? É alteração corriqueiro, a gente já sabe como fazer, a gente faz com frequência. E a parte chata vai ser pegar a regra de top mesmo,

**Gustavo Bertolino:** Всё.

**Renan Santos:** entender ela, tá? Porque é uma, como eu falei, uma P que faz mais coisas do que só fazer essa segmentação. Essa segmentação é um recurso que ela tem dentro dela. Então, quando você for olhar a PI, tenta focar mais nessa parte do do da segmentação mesmo. Acho que com esse contexto aqui a a IA entende lá. Eh, e a nossa preocupação é basicamente qual point de lon ele bate, como que ele filtra, quais informações ele consegue dali e principalmente se é só longo, porque se tiver esse deck, essas outras coisas já complica um pouquinho, mas assim, faz parte, tá?

  
  

### **01:24:44**

  

**Renan Santos:** Talvez a gente tenha que trazer aqui eh pro fluxo novo também.

**Mariana Munari:** Не.

**Renan Santos:** Show. Era isso. Então, galera, aí na quarta-feira a gente tem um outro refinamento, não tem um outro tema novo, tá? Se quiser, Mário, trazer algo na quarta-feira de dúvida ou já apresentar algo, eh, você já tenha puxado ali, à vontade, tá? Se não conseguir tempo até quarta-feira, outros testes e tal, a gente pode fazer um extra depois, tirar dúvida, enfim, eh, ou se não quiser esperar até quarta-feira assim que show. Mais algum ponto mudou?

**Mateus Alcova:** Acho que é isso aí.

**Renan Santos:** Beleza, eu mudei a retro que a gente tinha as duas, tá? Eu avisei lá no, mas só para reforçar aqui que era o único horário que eu consegui para todo mundo participar ali que tava na agenda, que basicamente a Tati e eu acho que tinha dificuldade maior de agenda. Quarta-feira às 17 horas, tá? Se ficar ruim para alguém, avisem aí que eu remarco, né? Eh, a retrospectiva não dá para reduzir o tempo, refinamentos a gente reduz. Essa não dava para reduzir, por isso que eu peguei esse horário. O único horário que eu consegui uma hora cheia daí tava com todo mundo ali. Eh, e acho que é só isso que eu tinha para trazer. É boa. Revisei aqui. Aí eu não avisei. Deixa eu aparar aqui para não ficar atualizando o livro.

  
  

### **A transcrição foi encerrada após 01:26:24**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr