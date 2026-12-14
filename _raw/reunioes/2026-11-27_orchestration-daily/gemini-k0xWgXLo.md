# **ð Observações**  

 nov. 27, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMjdUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?usp=drive_web&tab=t.yege89b22hh6) 

  
  

### **Resumo**

Revisão de renda e alinhamento de tarefas para a entrega de segunda-feira via orquestrador e BFF.  
  
**Ajustes de Renda e Validação**  
Debate sobre a propagação da renda confirmada na isenção. Decisão de priorizar a renda confirmada na precificação.  
  
**Desenvolvimento do BFF e Placas**  
Alinhamento sobre a troca de placa e validação de conflitos. Centralização da gravação de assets em LAN Products.  
  
**Cadeia de Crédito e Prazos**  
Reabertura de etapas de crédito e reestruturação da cadeia única. Organização da distribuição de atividades para segunda-feira.

  
  

### **Decisões**

## **Alinhada**

  - **Diretriz de uso da renda confirmada em isenções** Definiu-se que a renda informada em políticas de isenção e skip validation seja tratada como renda confirmada para uso em precificação e refluxos.
  - **Atualização da renda confirmada nas etapas do fluxo** Estabeleceu-se a propagação da renda informada para a confirmada nas etapas de isenção, análise automática do comprovante e análise manual.
  - **Implementação de triagem por inteligência artificial no backoffice** Alinhou-se o uso da plataforma de decisão para direcionar tarefas de comprovantes de backoffice para triagem por inteligência artificial antes do envio a analistas humanos.
  - **Validação de placas em trocas de garantia** Determinou-se a verificação de conflitos de placas de veículos em operações ativas na esteira e em contratos vigentes durante trocas de garantia.
  - **Adiamento da validação automática de placas** Ficou acordado adiar a validação automática de placas para a versão V2, adotando validação manual temporária pela equipe comercial para a entrega de segunda-feira.
  - **Centralização da validação e criação de assets** Ficou decidido que a validação e criação de assets serão centralizadas no Loan Products para evitar conflitos e concentrar as regras de negócio.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar Renda Confirmada: Executar o ajuste da renda confirmada na aplicação de empréstimo conforme alinhado, garantindo a remoção do registro antigo.
  - \[Mateus Alcova\] Priorizar Precificação: Priorizar a alteração do Proposal Plane para garantir que a renda confirmada seja utilizada corretamente durante a precificação.
  - \[Vinicius Rodrigues\] Validar Pendenciamento: Validar com o time de crédito e Erika o cenário de pendenciamento interno para garantir que o motivo correto seja disparado apenas no fluxo de refluxo.
  - \[The group\] Padronizar Cadastros: Padronizar o cadastro de novos motivos de pendenciamento através do repositório, delegando a operação ao Cláudio.
  - \[Gustavo Bertolino\] Estruturar Cadeia Renda: Estruturar a cadeia de validação de renda sequencial, reaproveitando a classe de validação criada pelo Vinicius e integrando o fluxo de reanálise de crédito.
  - \[Gustavo Bertolino\] Solicitar Revisão PR: Solicitar que o Cláudio revise o PR criado para garantir que as alterações de validação de renda sejam consideradas na nova estrutura.
  - \[Vinicius Rodrigues\] Alinhar com Victor: Confirmar com o time de vendas se a implementação da IA conversacional terá impacto no fluxo existente.
  - \[Marcelo Rodrigues (Marcelinho)\] Adaptar CRM Bridge: Configurar a escuta para o evento de mudança na entidade de análise para suportar o novo fluxo de escalation.
  - \[Marcelo Rodrigues (Marcelinho)\] Criar evento changed: Implementar o evento de mudança na entidade de análise para viabilizar o controle de regras de negócio.
  - \[Marcelo Rodrigues (Marcelinho)\] Implementar lógica condicional: Desenvolver o direcionamento para o sistema de decisões ou setar nulo dependendo do status do step de residência.
  - \[The group\] Criar endpoint de consulta: Desenvolver funcionalidade no Loan para buscar aplicações por placa e status de ativo.
  - \[The group\] Unificar consulta de placas: Criar uma consulta que percorra as versões V0 e V1 para retornar a lista completa de casos sem conflitos.
  - \[The group\] Atualizar Toolkit: Adicionar o novo método de busca de placa no Microsoft Toolkit para propagar a funcionalidade.
  - \[The group\] Criar endpoint Loan Products: Disponibilizar a regra de verificação de conflitos de placa para consumo pela interface.
  - \[Marcelo Rodrigues (Marcelinho)\] Criar endpoint placa: Criar endpoint para gravar a placa no Loan Products. Deixar a validação para uma segunda versão.
  - \[Gustavo Bertolino\] Implementar orquestrador: Implementar a lógica de orquestrador para a cadeia de renda e validar a integração com o backoffice.
  - \[Vinicius Rodrigues\] Corrigir renda: Corrigir a persistência da renda confirmada na Loan Application para evitar resquícios de propostas anteriores.
  - \[Mateus Alcova\] Refinar proposal: Preparar a alteração na proposal para utilizar a renda confirmada e realizar o refinamento da Loan Application.
  - \[Mariana Munari\] Limpar Creditas Lab: Remover a alteração feita no Creditas Lab para a criação do asset, pois o endpoint será centralizado no Loan Products.

  
  

### **Detalhes**

**Lógica da Renda Confirmada e Isenção**: Mateus Alcova levantou dúvidas sobre a política de renda e a isenção, esclarecendo com Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues que o skip validation e a isenção significam que a renda informada foi aprovada sem comprovação adicional ([00:03:11](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.edbswbbbi8w3)). Vinicius Rodrigues explicou que a isenção baseia-se na renda presumida para confirmar a renda do cliente, permitindo o uso dessa renda confirmada para o proposal plan e refluxos para precificar melhor ([00:05:20](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.did9xkawq3wh)).

-----

**Recuperação de Valores de Renda via LAP e Persona**: Mateus Alcova questionou como recuperar o valor exato da renda quando a política recusa no backoffice, ao que Marcelo Rodrigues (Marcelinho) esclareceu que cada step possui chumbada a versão da LAP, permitindo consultar a versão da Persona para resgatar o valor correto ([00:06:00](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.lawkidv4rs5w)). Vinicius Rodrigues apontou que a tela de análise de renda é pré-preenchida com a renda informada, e Marcelo Rodrigues (Marcelinho) acrescentou que os dados são mantidos separados em campos distintos, aplicando uma ordem de precedência que prioriza a renda confirmada para evitar atrasos ([00:06:58](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.e0eu144l40us)).

-----

**Atualizações no BFF para Troca de Placa**: Mariana Munari informou que finalizou o desenvolvimento do BFF para troca de placa e está aplicando ajustes indicados pelo code review do Harness antes de abrir os pull requests (PRs) junto com o front-end ([00:10:41](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.zi9e8z4w15nz)). Marcelo Rodrigues (Marcelinho) comentou sobre a criação de quatro sub-tarefas simples para alterar Asset, Microsoft Stit e Loan Products, destacando a necessidade de criar um índice gin com cuidado para evitar impactos devido ao grande volume ([00:09:47](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.gx7s25eqhmg8)).

-----

**Fluxo de Orquestração e Cadeia de Validação de Renda**: Gustavo Bertolino relatou que as tarefas estão em desenvolvimento, mas avaliou que a edição de dados profissionais no backoffice exige aguardar o fluxo do orquestrador, optando por cancelar o PR atual do backoffice e recriá-lo posteriormente. Gustavo Bertolino estruturou a cadeia única sequencial baseada no artefato de Marcelo Rodrigues (Marcelinho), reutilizando a classe de chain de validação de renda aberta por Vinicius Rodrigues e solicitando revisões ao Cláudio ([00:13:18](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.4yol0tz77w50)).

-----

**Ajustes de Refluxo no Proposal Choice e Web Guard**: Vinicius Rodrigues explicou que o maior problema enfrentado foi a alteração do guard do custom journey web, exigindo uma exceção para redirecionar para a hub em casos de refluxo com proposal choice como pending, permitindo explicar aos clientes a mudança na renda. Vinicius Rodrigues enviou o PR correspondente para Mariana Munari e Mateus Alcova, mantendo o redirecionamento padrão para leads novos ([00:15:36](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.o199nsz1c6b6)).

-----

**Pendências e Tipos de Resolução Internos**: Erika Miwa Takahama e Vinicius Rodrigues debateram no canal sobre os motivos de pendência aplicáveis quando a renda confirmada diminui e precisa de recálculo ([00:17:48](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.ek3qu4qtpxed)). Vinicius Rodrigues expressou preocupação sobre o uso do resolution type internal para esse motivo específico, e Marcelo Rodrigues (Marcelinho) sugeriu criar uma skill e utilizar o Cláudio para cadastrar novos motivos via repositório, evitando erros manuais ([00:19:35](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.sdjlwvinpnyd)).

-----

**Priorização da Renda Confirmada e Tarefas Associadas**: Marcelo Rodrigues (Marcelinho) e Mateus Alcova discutiram a necessidade de remover resíduos de renda confirmada de leads anteriores para evitar bugs na precificação ([00:21:58](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.99p51oglmydv)). Mateus Alcova detalhou a divisão de tarefas em long products, abordando a propagação da renda informada para confirmada na isenção e na análise automática do comprovante ([00:24:25](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.iknkm05vmlin)).

-----

**Reestruturação da Cadeia de Crédito e Reset de Fluxo**: Gustavo Bertolino levantou a necessidade de reabrir limitadores e evitar recadastrar dívidas do Bassem na reanálise de crédito dentro da cadeia de renda ([00:29:18](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.wkzxtslsr8o1)). Marcelo Rodrigues (Marcelinho) propôs reiniciar a cadeia do zero utilizando condicionais para pular etapas não sujas, enquanto Vinicius Rodrigues pontuou que a chain específica de Gustavo Bertolino executará em contexto isolado ([00:30:41](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.lhmv2bz5ptrd)).

-----

**Integração de IA para Escalation no Backoffice**: Marcelo Rodrigues (Marcelinho) apresentou a solução do factory para escalation de atendimento por IA em shadow mode, especificamente para comprovante de residência ([00:37:48](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.ox1lwm9rsfvc)) ([00:42:24](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.begsx7lm5pke)). Long products passará a acionar a plataforma de decisão (10), que atua como gateway para a IA, decidindo se aprova, rejeita ou envia para a gray zone para escalation humano via CRM bridge ([00:40:28](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.uryes8nqmceq)).

-----

**Arquitetura de Interceptação e Escalation via IA**: Marcelo Rodrigues (Marcelinho) detalhou que a esteira de Long products verificará se o step é controlado por IA, chamando a plataforma de decisão (10) e tratando o retorno para completar a tarefa ou disparar o escalation ([00:47:56](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.3pxc27bghsyc)). Vinicius Rodrigues, Gustavo Bertolino e Mateus Alcova discutiram as diferenças entre a análise determinística tradicional do Trust e a capacidade da IA de lidar com exceções de dados incorretos e atualizar a persona ([00:52:40](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.rfzdoi2l2b0b)).

-----

**Validação de Substituição de Garantia e Placa de Veículo**: Marcelo Rodrigues (Marcelinho) explicou o conjunto de quatro tarefas para validar a troca de placa de veículos em andamento ([00:56:01](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.z6tarcuencwo)). O sistema verifica se o veículo já consta em outra LAP ativa ou em contratos ativos, garantindo que operações duplicadas ou veículos vinculados a garantidores em outras operações sejam bloqueados com o retorno de conflito para o front-end ([00:57:14](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.uogogbk67sab)).

-----

**Consultas por Placa em LAN e Diferenças entre V0 e V1**: A ausência de consultas diretas por placa utilizando o identificador de colateral em LAN gerava lentidão e múltiplas buscas ineficientes na esteira antiga. Marcelo Rodrigues (Marcelinho) indicou a criação de um endpoint GET com filtro de status ativo para simplificar o processo de verificação ([01:02:01](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.b6u8ax6ubkv7)). Vinicius Rodrigues e Marcelo discutiram que a versão V1 possui uma chave única natural para placas, enquanto a versão V0 exigia a varredura em todos os assets, gerando complexidade em versões anteriores. Gustavo Bertolino observou que a versão V1 já conta com essa busca estruturada, aproveitando os critérios existentes ([01:04:07](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.75cz3ij5qgwj)) ([01:05:37](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.hwmlyachxpbj)).

-----

**Endpoints em L Products e BFF para Validação de Conflitos**: O gerenciamento de conflitos de placas e propostas ativas exigia uma abordagem simplificada devido ao prazo restrito de entrega. Marcelo Rodrigues (Marcelinho) detalhou que L Products precisa fornecer um endpoint para o BFF avaliar conflitos de placas e IDs de propostas ativas, simplificando as regras complexas anteriores para verificações de conflito binárias ([01:06:07](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.bcidj2e7vgb2)). Marcelo sugeriu priorizar as funcionalidades principais do orquestrador em detrimento de validações estritas para garantir a entrega na segunda-feira, aceitando verificações manuais temporárias se necessário ([01:07:19](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.tfr2lyg8v7jq)). O grupo concordou em focar nos fluxos essenciais e tratar validações avançadas como secundárias ([01:08:14](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.zce0br2d42pi)).

-----

**Substituição de Asset e Reações Assíncronas no Orquestrador**: A alteração de um asset veicular em LAP impacta diretamente a análise de crédito e a precificação, exigindo etapas de back-end dedicadas. Vinicius Rodrigues pontuou que trocar o asset modifica imediatamente a titularidade e requer nova análise de crédito ([01:09:10](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.70zqipmttaq9)). Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) esclareceram que a validação da placa deve ocorrer durante a gravação em LAN Products, fornecendo feedback imediato na tela enquanto processos como vistorias e verificações de titularidade rodam de forma assíncrona ([01:10:03](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.wotit8qjzx9g)) ([01:12:13](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.spi97fsl9urs)). A validação será executada na gravação, retornando erros diretamente ao front-end caso a placa não possa ser alterada ([01:11:34](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.7wnvia6aty8y)).

-----

**Distribuição de Tarefas e Prazos para Segunda-feira**: O prazo apertado para segunda-feira exigiu reavaliar o escopo e organizar a distribuição de atividades entre a equipe de desenvolvimento. Marcelo Rodrigues (Marcelinho) propôs postergar validações complexas de placa para a versão V2 se o tempo for insuficiente. Vinicius Rodrigues relatou estar finalizando os PRs de renda confirmada, restando apenas um ajuste na comunicação com Pricing ([01:12:51](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.re2xue1cn827)) ([01:14:24](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.y55ix7ndypuv)). A equipe alinhou que Vinicius apoiará Gustavo Bertolino ou atuará em tarefas de renda informada e orquestração após concluir as pendências atuais ([01:13:40](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.r9830tamxl9l)).

-----

**Reabertura de Etapas de Dívidas BASIN e Limitadores**: Edições de renda no fluxo exigem a reabertura da análise de crédito e da etapa de recuperação de dívidas BASIN de forma idempotente ([01:15:15](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.kv6b70iw7lgz)). Gustavo Bertolino explicou que alterações de renda reabrem a análise de crédito, tornando necessário reinserir a etapa de busca de dívidas BASIN em Loan Products, garantindo idempotência para aplicar um bypass caso os dados já estejam cadastrados ([01:16:04](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.7gb6jqqe7sjh)). Marcelo Rodrigues (Marcelinho) realizou a limpeza de itens duplicados na planilha de tarefas comerciais ([01:16:57](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.kdcxkbgwpykp)). Ficou acordado que Gustavo incorporará essas etapas na iniciativa do orquestrador ([01:15:15](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.kv6b70iw7lgz)).

-----

**Ajustes de BFF e Criação de Assets via LAN Products**: As alterações desenvolvidas no front-end precisavam de alinhamento com os recursos de back-end para validação e criação de assets ([01:17:42](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.lmmldq1b2wk5)). Mariana Munari relatou a criação de um recurso no BFF utilizando mutações em Creditas Lab ([01:18:38](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.s5vi2xj2ylbl)). Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) esclareceram que a validação e a criação de assets devem ser centralizadas em LAN Products no momento da gravação para evitar condições de corrida e garantir idempotência, tornando redundante a lógica isolada no BFF ([01:20:24](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.kwjwdwy5z2qi)). Mariana removerá o código específico de Creditas Lab e integrará a chamada com o novo endpoint unificado ([01:22:02](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.e8fpgrkwip2l)).

-----

**Conflitos de Múltiplas Chains e Sinalização de Bloqueio no Orquestrador**: A execução simultânea de chains de análise de crédito motivadas por mudanças de placa ou renda apresentava riscos de conflito operacional ([01:22:51](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.q8wy7qkfajno)). Vinicius Rodrigues propôs um mecanismo de sinalização via orquestrador, onde um estado pendente bloqueia edições em campos relacionados a crédito enquanto uma chain estiver ativa, reabrindo após a conclusão ([01:25:06](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.y2yy85ceafwm)). Marcelo Rodrigues (Marcelinho) confirmou a necessidade de endpoints de consulta para sustentar esse controle no back-end. A equipe decidiu centralizar as gravações em LAN Products e utilizar sinais do orquestrador para gerenciar as permissões de edição no front-end ([01:26:01](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.1wl8rnwhjmr9)).

-----

**Finalização dos Endpoints de Placa e Entrega Inicial**: A prioridade para a entrega de segunda-feira consiste em garantir a gravação da placa, delegando validações automatizadas para etapas posteriores. Marcelo Rodrigues (Marcelinho) reforçou que a versão V1 focará na gravação da placa, enquanto a validação automatizada ficará para a versão V2, contando com conferências manuais pelo time comercial caso necessário ([01:27:58](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.m4k0tfo989at)). O grupo validou os pontos remanescentes sobre os endpoints de gravação de placa e reabertura de recursos no orquestrador antes de uma pausa temporária na reunião ([01:26:47](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.qzpu1jney8qa)) ([01:28:57](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.w3pp05mbiect)).

-----

**Correção de Renda Confirmada e Limpeza de Dados de Proposal**: A passagem de renda confirmada para a precificação exigia corrigir comportamentos indesejados relacionados a resíduos de dados de pessoas anteriores. Mateus Alcova e Vinicius Rodrigues discutiram o ajuste em propostas para priorizar a renda confirmada em vez da informada ([01:30:08](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.adw8zo3gvl1)) ([01:32:59](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.9ubpqrgbg5gc)). Vinicius destacou que requisições do tipo PUT mesclam dados ausentes com o banco em vez de sobrescrevê-los com nulos, dificultando a limpeza de campos específicos como a renda confirmada. Gustavo Bertolino e Vinicius debateram alternativas para zerar campos de renda mantendo dados pessoais reutilizáveis ([01:32:59](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.9ubpqrgbg5gc)).

-----

**Alinhamento Final de Tarefas entre Mateus, Gustavo e Vinicius**: O encerramento da reunião definiu o direcionamento das frentes de trabalho pendentes entre os participantes. Mateus Alcova encarregou-se de preparar PRs para propostas utilizando renda confirmada, enquanto Vinicius Rodrigues assumiu as complexidades da aplicação de empréstimos por possuir maior contexto ([01:35:35](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.s0bwjuql3lk9)). Gustavo Bertolino focará na construção das chains do orquestrador e validações de edição, alinhando a priorização das tarefas restantes com a equipe ([01:36:30](https://docs.google.com/document/d/1AlXdAnNB3p8t-KPEkaOdXT-9YaZhImfbvYUk0xWgXLo/edit?ouid=108913238464406425154#heading=h.1ns40wfoew4y)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=C9l9xcmzTjwUv6pOCYKVDxIWOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 27, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:03:11**

  

**Mateus Alcova:** Fala aí, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** diem M.

**Mateus Alcova:** Marcelinho, rapidinho, eh, sobre o que você respondeu ali, né, que a ideia da renda confirmada, eh, quando tem uma aprovação por parte da política de renda, né,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** eh, desenrolou ali, eh, que, qual é essa política em que etapa? Tipo, é na incoming é skip validation mesmo,

**Marcelo Rodrigues (Marcelinho):** validation não é a é a é a validation

**Mateus Alcova:** não é? Então, é, ficou claro isso para mim agora.

**Marcelo Rodrigues (Marcelinho):** depois é que tem skip validation que é

**Mateus Alcova:** Beleza.

**Marcelo Rodrigues (Marcelinho):** só isenção, né?

**Mateus Alcova:** É só a isenção.

**Marcelo Rodrigues (Marcelinho):** Só para ver se é isso.

**Mateus Alcova:** Exato. E aí, então assim, a o que eu fiz morre assim, tipo, não faz sentido focar na isenção. Eh, precisa ser lá na política de renda mesmo.

**Vinicius Rodrigues:** He.

**Marcelo Rodrigues (Marcelinho):** Então depende. A isenção, ela também é considerada. Na verdade são as duas. Quando você isenta, quer dizer que eu já provei, eu já rodei uma política que falou: "Não, beleza, tá aprovado, eu não preciso pegar uma validação, entendeu?" O skip também é a é o skip,

  
  

### **00:04:36**

  

**Marcelo Rodrigues (Marcelinho):** a política ou é o skip é uma política também,

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** porque ele rodou lá a a política e falou: "Não, não precisa comprovar não, tá aprovado já". Entendeu?

**Vinicius Rodrigues:** M.

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** O skip é porque é isento.

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** Se você fala que é isento quer dizer que já tá aprovado, né? Porque eu subentendi que tá pro

**Mateus Alcova:** Não faz sentido. É, eu tava indo nessa linha mesmo, mas aí com a trad do Henrique lá, acho que como não comprova nada, né, na naquela política em específico que o Renato trouxe, eu fiquei na dúvida.

**Vinicius Rodrigues:** A de isenção.

**Marcelo Rodrigues (Marcelinho):** É que eles é que eles não conhecem,

**Mateus Alcova:** Dizem são

**Marcelo Rodrigues (Marcelinho):** eles não conhecem dentro da política.

**Vinicius Rodrigues:** É isso.

**Marcelo Rodrigues (Marcelinho):** Para eles é assim, é renda informada só. É só isso.

**Vinicius Rodrigues:** E é aquela tr ficou muito confusa, cara. A política de isenção,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** ela só olha paraa renda informada e e aí ela,

  
  

### **00:05:20**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** se ela aprovar, significa que aquela renda que o cliente forneceu tá certa. Pra gente isso significa que a renda tá confirmada. Não é que eles não é que eles conhecem a renda confirmada. Nós que entende que quando ele é ele é isento confirmou a renda.

**Mateus Alcova:** isso, isso. E a gente vai precis usar essa renda confirmada pro proposo plan para caso de refluxos e conseguir precificar melhor o

**Vinicius Rodrigues:** Isso,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** isso aí.

**Mateus Alcova:** cliente. Cara, valeu, Vin.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Mateus Alcova:** Putz, velho,

**Vinicius Rodrigues:** É, é,

**Mateus Alcova:** tava ficando travado aqui já,

**Vinicius Rodrigues:** é, é,

**Mateus Alcova:** velho.

**Vinicius Rodrigues:** é loucura, cara. Se começa a misturar os assuntos,

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** né? Então, política de intenção se baseia na renda presumida. Pô,

**Mateus Alcova:** sim.

**Vinicius Rodrigues:** confirmado renda do cliente.

**Mateus Alcova:** Aham.

**Vinicius Rodrigues:** Próxima política de A próxima política de de automática se baseia no comprovante, pô, também pode eh parar por ali.

  
  

### **00:06:00**

  

**Vinicius Rodrigues:** E aí o por fim é a análise manual, que aí é quando nenhum dos dois conseguiu confirmar, que é a é o a terceira camada de validação.

**Mateus Alcova:** É, o conflito é o quê? na etapa de backoffice ali, quando a política recusa, não só quando ela confirmar, eh, e a renda confirmada eh for de uma de um antiga ou algo do tipo, como que eu vou pegar o valor exato? Porque a política não retorna o valor para inserir na persona.

**Vinicius Rodrigues:** Lá lá tá inserindo na Persona.

**Marcelo Rodrigues (Marcelinho):** na persona. Não é como assim? Porque toda todo o step tem chumbado nele qual que é a version da lap. Então, o que você mandou paraa política é a version do step que tá na lap.

**Mateus Alcova:** Certo?

**Marcelo Rodrigues (Marcelinho):** Então, se você olha para esse caso aí, você vai lá na lap e pega essa version, você consegue saber qual a versão da person valor

**Mateus Alcova:** Tá, Pers. E aí eu consigo pegar o valor. E eu consigo pegar o valor.

  
  

### **00:06:58**

  

**Marcelo Rodrigues (Marcelinho):** exato.

**Mateus Alcova:** Ah, entendi o caminho.

**Vinicius Rodrigues:** Isso. Inclusive,

**Mateus Alcova:** Legal.

**Vinicius Rodrigues:** mas quando abre a tela de análise de renda, a o campo lá, renda confirmada, ele é pré-preenchido com a renda, a o campinho de renda de renda confirmada é pré-preenchido com a renda informada.

**Mateus Alcova:** Sim, tem uma condicional ali,

**Vinicius Rodrigues:** E aí ele clica em salvar e isso aí,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** mas aí pode mudar para baixo, né, que é o que é o que eles costumam fazer.

**Mateus Alcova:** Tá boa. Угуm.

**Marcelo Rodrigues (Marcelinho):** Isso e a gente não coloca, não sobreescreve no mesmo campo porque a gente quer ter essa informação de forma separada na tela, entendeu? É só por isso, mas na prática a semântica é a mesma. E aí a gente faz aquela ordem de precedência. Se eu tiver uma renda confirmada, cara, ignora o que você falou. Importa a minha confirmada. Aí eu mostro a oferta sempre para confirmada, porque tem um delay, entendeu, entre o que a pessoa falou e e como ela confirmou.

  
  

### **00:07:48**

  

**Marcelo Rodrigues (Marcelinho):** Então, por isso que a gente também tem esses dois campos, porque se a gente altera ali, pô, a gente não validou essa renda ainda, será que alguém vai pegar errado isso?

**Mateus Alcova:** É, ficou claro.

**Marcelo Rodrigues (Marcelinho):** E a confirmada é a única que eu tenho certeza da coisa, né? É a última foto da da última renda trovada.

**Gustavo Bertolino:** Bom dia, galera.

**Mateus Alcova:** Bom dia, pessoal.

**Marcelo Rodrigues (Marcelinho):** Vem, vem.

**Vinicius Rodrigues:** E aí, nem de bom dia, né?

**Mateus Alcova:** Bom dia, galera.

**Vinicius Rodrigues:** Pelo amor de Deus.

**Mateus Alcova:** Cheguei com bomba já.

**Marcelo Rodrigues (Marcelinho):** A gente já entra discutindo já. Tá tanta coisa,

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** cara.

**Vinicius Rodrigues:** que eu sabia que a gente ia falar dessa trad, cara. Quando quando eu passei o olho ali, eu falei:

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** "Eita, saiu pela tangente aqui, hein". Bugou.

**Mateus Alcova:** você viu lá também,

**Vinicius Rodrigues:** Vai, é,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** vai bugar todo mundo agora.

**Mateus Alcova:** Vai bugar geral agora.

**Marcelo Rodrigues (Marcelinho):** pior que eu não vi a trad ainda, cara.

  
  

### **00:08:37**

  

**Marcelo Rodrigues (Marcelinho):** Tanto assunto tá rolando, velho.

**Vinicius Rodrigues:** É. Ah, é. Hoje, hoje somos apenas nós,

**Gustavo Bertolino:** Es é aquela aquela trad que o pessoal puxou se é

**Vinicius Rodrigues:** né? Fala aí, G.

**Gustavo Bertolino:** top ou não naquela nova entrega.

**Mateus Alcova:** Não é da da renda confirmada,

**Marcelo Rodrigues (Marcelinho):** Renda foi confirmada.

**Mateus Alcova:** informada que a gente tá alterando aqui.

**Gustavo Bertolino:** Ah, tá. Ah, da sobreposição lá do do que tiver em renda informada

**Mateus Alcova:** É o

**Gustavo Bertolino:** sobrepõe, desculpa, o que tiver de renda confirmada sobrepõe a informada. Seria isso?

**Marcelo Rodrigues (Marcelinho):** Isso para fazer lá na nas calculadoras para alterar.

**Vinicius Rodrigues:** Boa. Vamos fazer um uma dele e deixar os pontos de Dude. Bom, que a gente já desempata, né?

**Mateus Alcova:** Bora Ч.

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** Boa. Bora lá. Acho que o Renan tá com uma tesque ali de Ah, já até mandou pra Dôia.

**Gustavo Bertolino:** Não, já foi. Já foi.

**Vinicius Rodrigues:** É só para poder dar permissão ali pro time comercial poder editar os dados pessoais, abrir aquele drawer lá, né?

  
  

### **00:09:47**

  

**Vinicius Rodrigues:** Então tá feito. Então já pode ir pro Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Bom, eu foquei nessa parte aí. Eu tô fazendo eh já criei ali, deram cinco tesques, tá? São tesques simples, apesar do número ser grande. Eh, aliás, quatro tesques, quatro subtesques, né? Eh, são cinco contando com essa daí só de levantamento. Eh, pra gente alterar lá. Já conversei com o time de lança. Eh, eles concordo fazer essa consulta, então tá de boa. Eu só confirmei com eles lá porque porque precisa criar um índice gin lá. Isso coisa chata aí da entrega, né? E o volume é grande. A gente tem que tomar cuidado lá para que ela concur e e ver se não vai impactar, né, essa criação do índice lá. Eh, mas aí a ideia é esse daí já tá mais encaminhado, tá? Tá? Então eu vou terar la Asset, Microsoft Stit e Lon Products. São esses sistemas aí.

  
  

### **00:10:41**

  

**Marcelo Rodrigues (Marcelinho):** Tem uma tesc para cada. Depois a gente pode falar aí no pós dele um detalhe. Eu tô também vendo lá a solução que vai chegar aí do time Factory, tá? Da parte de análise lá, o escalation de atendimento que a gente combinou lá com eles lá. Tem umas conversas lá de escalation. Então vai mudar um pouquinho a abordagem. Eu posso falar no post dele também sobre isso aí se vocês quiserem. Vamos para contexto.

**Mariana Munari:** Bom dia. Eu já finalizei o desenvolvimento da parte do BFF da troca de placa. Eu só tô corrigindo, fazendo os ajustes que eu rodei aquele comando de code review do Harnes. Aí ele já trouxe alguns pontos para ajustar e aí eu já vou abrir os PRs para mandar para vocês. Aí eu mando do front junto, tá? E é isto.

**Mateus Alcova:** Boa, turma. Eh, eu coloquei como bloque agorinha, mas já vou tirar de bloque, que tá fazendo exatamente o que a gente falou aqui no Long Protects, né, que é eh gravar a renda confirmada eh com base na informada ali do do cliente.

  
  

### **00:11:59**

  

**Mateus Alcova:** Gente, eh mesmo assim eu criei uma spike para até para entender melhor ali como que vai ser a questão que a gente acabou de falar aqui, né, até do caso futuro quando eh ele chegar na comprovação de renda mesmo por parte do backoffice ali, outra política e e se aprovar. Eh, então como que também eu vou atualizar a renda confirmada? Eh, ficou claro o caminho, né? Com base a step a versão da Lap. Aí eu pego eh essa versão da Lap e consigo a versão da Personal e consigo o dado ali para atualizar se for necessário. Eh, e é isso. Tô acompanhando as trads ali e tudo mais.

**Gustavo Bertolino:** Mas bom, deixa propósito dele. Eu vou tirar uma, tiro uma dúvida depois. Mat,

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** é, as três estão em desenvolvimento. E essa dos steps novos eu posso eu já posso colocar para cor de review. Só do backofice que eu entendo que eu não poderia colocar a edição lá de campos dados profissionais já no backoffice, né?

  
  

### **00:13:18**

  

**Gustavo Bertolino:** Eu tenho que esperar o fluxo do orquestrador para então habilitar isso. Aí eu tô pensando ou eh cancelar esse PR do backoffice e só quando estruturar ali certinho o PR, a solução do orquestrador que eu faria de novo, abriria de novo do backoffice. Então eu acho que eu vou seguir por esse caminho, tá? E aí a solução lá da cadeia de de renda, Marcelinho colocou e fez um um artefato ali e aí eu tô dando uma olhada aqui para para já seguir nesse caminho que a gente conversou ontem e que ele estruturou nesse desenho, nesse desenho novo de ter uma cadeia única, sequencial e aí a gente teria o tempo de espera ali para validar os dois sinais. E a partir desses dois sinais, a gente abrir a validação de isenção de renda e abrir mesa de crédito, se sinal de situação profissional estiver habilitado e também acionar ali a reprficação. Eu entendo que seria eh basicamente na mesma estrutura daquela classe de chain de validação de de residência. E o Vini também abriu essa esse PR criar a validação, aquela cha de validação de renda.

  
  

### **00:14:38**

  

**Gustavo Bertolino:** Não, acredito que eu poderia reaproveitar a mesma classe, pelo que eu entendi. Não,

**Vinicius Rodrigues:** Isso. A mesma classe,

**Gustavo Bertolino:** tá,

**Vinicius Rodrigues:** você pode trabalhar nela.

**Gustavo Bertolino:** tá bom. Então, eu vou eu vou estruturar dessa forma. Vou pegar o artefato do Marcelinho, já meio que eh pedir pro Cláudio para ele olhar o PR que você criou já para eh reaproveitar o que que você já vai emergiar ali no naquele PR.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** É, eu tô pedindo já pro Cláudio aqui atualizado, ó, que tá considerar esse PR do que aqui,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** boa.

**Marcelo Rodrigues (Marcelinho):** como eu tô com feb aqui, ele pega detalhe bem grande.

**Gustavo Bertolino:** É a bom depois falando pós dele também algumas coisas que ainda precisam eh que eu que eu que eu eh levantei que eu acho que precisa, a gente precisa também mapear.

**Vinicius Rodrigues:** Boa. Beleza. Boa. Então, tô finalizei a parte ali de edição de renda confirmada. Eh, a gente só precisa dar um gás ali no review dos PRs, né?

  
  

### **00:15:36**

  

**Vinicius Rodrigues:** Porque combinamos aí com o Ronaldo de entregar isso hoje, mas eh ficou bem simples, tá? Não é, é, é o, é um dos fluxos mais simples. A gente basicamente roda só pro Pop Plem e manda para refluxo. O maior problema que eu tive foi que eu tive que alterar aquele guard aquele aquele guarde do do do web, do custom journey web, porque hoje toda vez que pinga um proposal, um proposal choice como pending, ele sempre me redireciona a batalela de oferta. Isso é uma regra. Aí agora a gente teve que acionar um caso de exceção, né, que é se tiver proposal choice, mas tiver marcado como refluxo, aí ele permite mandar para hubido eu redirecionar pra tela de oferta, porque tem que passar pela hub para entender o que aconteceu. A gente fez todo esse trâmite de vir paraa hub justamente porque é o lugar que a gente tem ali para poder explicar pro cliente que ele tem que escolher uma nova oferta, porque a renda mudou. Então aí, Mate Mari, eu mandei o PR lá, tá?

**Gustavo Bertolino:** О.

  
  

### **00:16:37**

  

**Vinicius Rodrigues:** E aí eu deixei eh um PR para cada ajuste de exceção que que eu entendi que ele era necessário. Só afeta first lowan, tá? Eh, tem esse tem essa garantia e também é só para refluxo. Se você se você vier criar um lead novo com a com a com proposal choice como pending, ele ainda vai ele ainda vai redirecionar pra oferta sempre, só depois que pinga um refluxo que aí ele deixa ir para Humber. Beleza? E na tela da hub agora já tem um cardzinho lá de escolha de oferta que aparece como validado na primeira vez e e é tratado como refluxo se tiver uma pendência para resolver.

**Mateus Alcova:** Boa, Vin. Beleza.

**Marcelo Rodrigues (Marcelinho):** Inclusive,

**Vinicius Rodrigues:** Beleza?

**Marcelo Rodrigues (Marcelinho):** Vini, o Val não tinha comentado que ia trocar aquele ícone que parecia erro.

**Vinicius Rodrigues:** Pois é. Então, eh, cara, eu acho que a gente acho que sim, dá para alinhar com Raul. Eu vi, eh, eu acabei indo pelo padrão, que é o padrão que a gente tem lá hoje, né? Vamos, vamos mandar assim, v, tipo assim, podemos seguir assim, mas na sequência eu já troco para ficar mais de fato eh não parecer que é um erro, né?

  
  

### **00:17:48**

  

**Vinicius Rodrigues:** Igual igual são os outros. Aí a única pendência que eu tenho para subir é é o ponto que tava alinhando com a Érica. Desculpa aí, gente. Já já entrou no pós dele aqui, tá? Só para dar um gás aqui nessa entrega. Aí, Érica, acho que a gente ainda tem que aquele ponto para tratar da qual a pendência que vai ser escolhida, né?

**Erika Miwa Takahama:** Sim. Eh, mas você chegou a ver a mensagem que eu mandei lá no canal? Eh,

**Vinicius Rodrigues:** Ah, desculpa, não vi.

**Erika Miwa Takahama:** eu tinha eu tinha mandado paraa Júlia ontem a sua dúvida e ela falou que tá eh pode ter acontecido alguma confusão ali e aí eu mandei um pouco da resposta dela na trad. Eh, se você conseguir dar uma olhada e se aquilo realmente é uma confusão ou não,

**Mateus Alcova:** Ja.

**Erika Miwa Takahama:** ou eh e se realmente não for e é um ponto que a gente precisa resolver com crédito, eu dou uma pingada na Vilca ou na Lilia. Porque a Júlia tá off hoje.

  
  

### **00:18:35**

  

**Vinicius Rodrigues:** Boa. Eu acho que o que a gente, se elas entendem que aquele que aquele motivo pode ser usado, elas só precisam saber que ele deve ser usado somente para esse cenário, que é tá tudo OK, comprovante tá OK, a renda confirmada diminuiu, né? É, ela ela é menor do que a renda informada. E aí precisa recalcular. É um caso diferente do do que você havia comentado anteriormente, que é a eh ele não conseguiu atingir a a oferta escolhida, eh, precisa de uma renda mínima que é maior do que a renda de corte e aí precisa voltar para escolher uma oferta menor. Ja.

**Erika Miwa Takahama:** Então é que ela falou na mensagem aqui, eh, porque se ele atinge a renda mínima, ele segue sem precisar de contato. E aí, nesse caso, é quando não atingiu a mínima, mas pode alterar a proposta. Aí eu preferi mandar no canal porque eu não tava entendendo mais nada.

**Vinicius Rodrigues:** Esse sim. É, agora agora quem tá confuso sou eu.

**Marcelo Rodrigues (Marcelinho):** Nem eu entendi também.

  
  

### **00:19:35**

  

**Erika Miwa Takahama:** É,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Erika Miwa Takahama:** então eu falei:

**Gustavo Bertolino:** Vamos.

**Vinicius Rodrigues:** É,

**Erika Miwa Takahama:** "Não, Júlio, vamos vamos abrir um grupo, uma atletic, sei lá". Aí eu mandei lá,

**Vinicius Rodrigues:** tá.

**Erika Miwa Takahama:** acho que vale discutir lá com crédito para ver se tá todo mundo na mesma página.

**Vinicius Rodrigues:** É, vamos seguir por lá então. Não, beleza. Aí, só um ponto aqui, é só queria ver a opinião de vocês. Eu eu tô com esse motivo específico que a que a Júlia, que a Éca tá falando, ele foi cadastrado eh esse esse motivo foi cadastrado com o internal, resolution type internal, só que hoje a gente só trata customer, não eh não sei porque que esse motivo tá lá do tipo interno. E aí me gerou me gerou um um um medo que é que a gente fez para simplificar, tá? Eu sei que todos os motivos deenciamento hoje no na análise de renda sempre vão pro custom. Esse é o primeiro, esse esse é o primeiro caso que a gente tá fazendo agora que é interno.

  
  

### **00:20:26**

  

**Vinicius Rodrigues:** E aí eu combinei com Marcelinho, com Renand por por simplicidade, quando lá no orquestrador ele vai ver se o resolution type é interno, se o se se o penciamento é interno e aí eu mando pro proposal plem. Mas aí eu tô com receio de alguém, cara, cadastrar um motivo aqui sem querer com tipo interno e esse motivo ser usado, mas não ser, mas não ser o motivo que deve trigar o recálculo, sabe? Porque vai aparecer uma mensagem,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Mas não somos nós que criamos os motivos,

**Vinicius Rodrigues:** então não somos nós.

**Marcelo Rodrigues (Marcelinho):** eles não têm acesso, certo?

**Gustavo Bertolino:** o

**Vinicius Rodrigues:** Eh, então a garantia então fica fica nessa, né?

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** lembrar que que hoje tem essa regrinha muito fraca lá que só olha se é interna ou não, não olha pro não olha proenciamento pro proenciamento específico.

**Mateus Alcova:** Ah, isso. Nossa,

**Vinicius Rodrigues:** Porque é é porque que é porque a gente combinou sobre isso,

**Mateus Alcova:** é bem perigoso.

**Vinicius Rodrigues:** né? Eu que que eu teria que fazer?

  
  

### **00:21:12**

  

**Vinicius Rodrigues:** O orquestrador teria que conhecer o ID desse desse desse motivo.

**Gustavo Bertolino:** o para saber os detalhes.

**Vinicius Rodrigues:** E tem um detalhe e tem um detalhe que o Marcelin levantou o ID de stage é diferente de Prod, né? É um ID auto incrementado. Aí eu teria que fazer tudo isso no orquestrador, cara. ia ficar, ia ficar muito estranho. Aí a gente foi por essas,

**Mateus Alcova:** N.

**Vinicius Rodrigues:** por esse m para essa,

**Marcelo Rodrigues (Marcelinho):** Eu acho que a gente pode criar uma skill e e não fazer

**Vinicius Rodrigues:** por esse caminho mais simples.

**Marcelo Rodrigues (Marcelinho):** na mão essas coisas. E a gente manda o Cláudio fazer esse tipo de operação de cadastrar, sabe? Motivo,

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** porque aí ele faz todos esses cheques aí.

**Vinicius Rodrigues:** Boa, boa. Já deixa, já deixa, já deixa na lembrança ali da ali que, que que não deve ter outro motivo interno,

**Mateus Alcova:** do processo, né?

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Isso. Verionado no repositório. Então a gente tem a regra aqui, a gente só faz lá por dentro o repositório através do cloud.

  
  

### **00:21:58**

  

**Vinicius Rodrigues:** Boa. V não. Beleza.

**Marcelo Rodrigues (Marcelinho):** que aí ele não vai errar, ele vai lembrar disso, ele vai ler lá.

**Vinicius Rodrigues:** Boa. Então é isso. Do meu lado,

**Mateus Alcova:** Что?

**Vinicius Rodrigues:** acho que agora só confirmar essa parte do pendenciamento ali com a time de crédito e com a Érica, a gente já consegue entregar. Ah, desculpa, não consigo entregar não. Eh, essa iniciativa toda, ela só faz sentido se a gente já passou a usar renda confirmada com como prioridade no no pricing.

**Mateus Alcova:** É, e sim.

**Vinicius Rodrigues:** Isso já tá feito.

**Mateus Alcova:** Não, ainda não, V.

**Marcelo Rodrigues (Marcelinho):** Não,

**Mateus Alcova:** No,

**Vinicius Rodrigues:** E é,

**Marcelo Rodrigues (Marcelinho):** você quer que eu puxo aqui para fazer?

**Vinicius Rodrigues:** então é,

**Marcelo Rodrigues (Marcelinho):** Então eu posso parar que eu tô fazendo aqui e puxo isso.

**Vinicius Rodrigues:** a gente só depende disso, tá?

**Marcelo Rodrigues (Marcelinho):** Então é que o problema é que eu fiquei assim,

**Vinicius Rodrigues:** Era

**Marcelo Rodrigues (Marcelinho):** eu segurei esse negócio porque a gente não podia, né, mexer aqui, impactar alguma coisa.

  
  

### **00:22:47**

  

**Marcelo Rodrigues (Marcelinho):** Eu ia ver com vocês o que que era mesmo que a gente tinha conversado.

**Vinicius Rodrigues:** o lance que o levantou, né? Que vem renda hoje, tá vindo resquíço de renda confirmada de de do lead do da da P anterior.

**Mateus Alcova:** do isso da parte anterior. Ah.

**Marcelo Rodrigues (Marcelinho):** Então precisa corrigir isso antes para depois a gente fazer,

**Vinicius Rodrigues:** Putz.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** olha,

**Marcelo Rodrigues (Marcelinho):** então a é que o Renato tá falando ali,

**Vinicius Rodrigues:** p\*\*\*.

**Marcelo Rodrigues (Marcelinho):** ó. Tá vendo, ó? Ah, agora que eu vi, ó, que respondeu, ó. Quando a política de renda aprova nessa LAP, ó, a renda aprovada vira confirmada, escrever na anterior. Se eu não removeria da personada que já existe até essa aprovação. O nosso fluxo usa a informada, inclusive na precificação. Só que acho que ele não entendeu meu ponto, né?

**Mateus Alcova:** Ne, Tipo,

**Marcelo Rodrigues (Marcelinho):** que se você usar o coiso vai bugar,

**Mateus Alcova:** eh,

  
  

### **00:23:37**

  

**Marcelo Rodrigues (Marcelinho):** né? Uma renda de 2020, a pessoa eh formou outra renda já que tá atualizada,

**Mateus Alcova:** exatamente.

**Marcelo Rodrigues (Marcelinho):** eu acho que não funciona,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** tá?

**Vinicius Rodrigues:** tá zoado.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que confirmando isso daqui, eu posso puxar, então, tá?

**Vinicius Rodrigues:** Beleza,

**Marcelo Rodrigues (Marcelinho):** Eu vou eu vou colocar aqui na minha lista, já puxo na sequência.

**Vinicius Rodrigues:** p\*\*\*\*.

**Mateus Alcova:** Eh, sobre isso, Marcelinho. E aí eu te passo a tarefa que eu tinha cadastrado sobre a low application. Então você vai puxar da low application. É isso.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Tá beleza.

**Marcelo Rodrigues (Marcelinho):** O que você me manda eu que eu coloco as tarefas aqui, né, de

**Mateus Alcova:** Tá. A gente salia então pós a dele aqui. Não sei se faz sentido.

**Marcelo Rodrigues (Marcelinho):** Beleza. Beleza. Já, já, já estamos na posta dele.

**Gustavo Bertolino:** Eh,

**Mateus Alcova:** Ah, beleza.

**Gustavo Bertolino:** M.

**Mateus Alcova:** Tô beleza. Eh, sobre as tarefas, então, deixa eu pegar aqui.

  
  

### **00:24:25**

  

**Mateus Alcova:** Qual coisa é? Ó, Marcelinho, essa aqui a L 1524. E aí quando resolver ela, a gente consegue daí eh realmente pegar a alteração do proposal plane eh 1000 502. O que eu posso fazer, que a gente pode se dividir, então, eh, eu posso pegar em seguida a 1502. Daí isso,

**Marcelo Rodrigues (Marcelinho):** 1502. Cadê? Deixa eu ver.

**Mateus Alcova:** deixa eu te mandar aqui. Pera aí. tava trocando os IDs

**Marcelo Rodrigues (Marcelinho):** Ah, 152. Ah, já tô achando aqui.

**Mateus Alcova:** isso.

**Marcelo Rodrigues (Marcelinho):** Priorizar renda. Ah, boa. Já tem criado, né? Ah, perfeito.

**Mateus Alcova:** Isso. Eh, então, visto que a visto que o income eh skip validation já tá em review, né, que é quando ele aprova ali a isenção, eu pego a renda informada e coloco como confirmada. Eu já mando para vocês dar derem uma olhada também. Esse é o primeiro ponto, né?

**Marcelo Rodrigues (Marcelinho):** Eh, eh, você fala da remoção.

**Mateus Alcova:** O

**Marcelo Rodrigues (Marcelinho):** Primeiro ponto, desculpa, é remoção.

  
  

### **00:26:19**

  

**Marcelo Rodrigues (Marcelinho):** Você falou aí, primeiro precisa fechar remoção. Quando terminou aquela questão da remoção, aí a gente pode fazer a precedência, né?

**Mateus Alcova:** é, acho que dá para ir em paralelo. Eh,

**Marcelo Rodrigues (Marcelinho):** É só a entrega, né? Segurar.

**Mateus Alcova:** isso é, acho que dá para ir em paralelo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** que é o quê? O que que seria em pano paralelo? Eh, eh, se skip validation, income skip validation retornar aprovado, eh,

**Gustavo Bertolino:** O que

**Mateus Alcova:** eu já altero aço ali pegando a renda informada, eh, pegando a renda informada e inserindo como confirmada e atualizando o ponteiro da LAP, né, da versão da Personal. Isso aí, beleza. É, é isso, né? Ficou claro, né? M.

**Marcelo Rodrigues (Marcelinho):** No, três atividades que a gente tem que fazer sobre isso,

**Mateus Alcova:** Isso,

**Marcelo Rodrigues (Marcelinho):** tá?

**Mateus Alcova:** isso.

**Marcelo Rodrigues (Marcelinho):** Eh,

**Mateus Alcova:** Essa aí é uma que eu eu iniciei nela,

**Marcelo Rodrigues (Marcelinho):** ah, tá, entendi.

**Mateus Alcova:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Ah, esse aí, beleza.

  
  

### **00:27:06**

  

**Marcelo Rodrigues (Marcelinho):** Você pode mandar paraa frente,

**Mateus Alcova:** Perfeito. Exato.

**Marcelo Rodrigues (Marcelinho):** realmente atualização,

**Mateus Alcova:** Aí em segundo é a alteração na lap,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** né? Eh,

**Marcelo Rodrigues (Marcelinho):** A precedência,

**Mateus Alcova:** que é esse ponto,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** é precedência. Isso. Precedência. Não, desculpa. O o a precedência eu deixaria por último, né?

**Marcelo Rodrigues (Marcelinho):** Por isso, por último, a remoção, né,

**Mateus Alcova:** É isso,

**Marcelo Rodrigues (Marcelinho):** da renda confirmada, na verdade, desculpa, falei errado.

**Mateus Alcova:** exatamente. Não, tranquilo. Eh, e tem um ponto que o Vin eh enfatizou ontem, que é também eh mais paraa frente ali no step de renda, né? Se ele eh na política lá se passar na parte automática, na step automática, né, Vini? Se aprovar ali,

**Vinicius Rodrigues:** Isso,

**Mateus Alcova:** a gente precisa tá relembrar de também atualizar para confirmada do a renda confirmada do cliente na persona, né? É isso, né?

**Vinicius Rodrigues:** isso é propaga do informada para confirmada, né?

**Mateus Alcova:** Propaga isso.

  
  

### **00:27:56**

  

**Vinicius Rodrigues:** É, teoricamente é bem simples ali, né? É só você eh é mais uma é mais uma ação para fazer na hora de tratar o na hora de tratar o approveit de cada uma dessas steps.

**Mateus Alcova:** Ah, sobre esse ponto, acho que eu vou cadastrar uma quarta tarefa daí. Acho que é melhor para separar o os temas.

**Gustavo Bertolino:** É Sempre que tiver um approve de no skip de validação de renda, eu tenho que sobrescrever o renda o

**Vinicius Rodrigues:** Confirmada.

**Gustavo Bertolino:** renda confirmada.

**Mateus Alcova:** é pegar informada e colocar como confirmada.

**Vinicius Rodrigues:** O ponto do mate é que é é na isenção e na análise automática do comprovante. Se analisar se se tiver se dá como aprovado, tem que fazer a mesma coisa,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** na análise do comprovante de renda também.

**Vinicius Rodrigues:** Isso também são três são três níveis, né? Tem a isenção, análise automática e por fim, se se as duas forem rejeitadas, análise manual, que é onde acontece a o update da renda confirmada na mão. M.

**Gustavo Bertolino:** É, todas as mudanças vão ser ali em em low products, não, porque ele vai justamente reagir a esses eventos e é nesses eventos que ele vai conseguir acionar a person.

  
  

### **00:29:18**

  

**Mateus Alcova:** Isso aí, Gaz.

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** A alteração foi lá mesmo.

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** Só esse ponto de eh de histórico aí eh da de renda, né, que veio de uma outra Lap, que é um pouco mais complexo, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** E aí eu acho que não seria em long. Esse é o ponto.

**Marcelo Rodrigues (Marcelinho):** Eh, vocês querem falar do das tes ou será que vai misturar muito, né, contexto?

**Gustavo Bertolino:** É, eu queria falar de duas coisas sobre a minha iniciativa aqui.

**Marcelo Rodrigues (Marcelinho):** Boa. Podemos falar

**Gustavo Bertolino:** Eh, primeiro ponto é sobre naquela cadeia de validação eh de renda vai ter a o acionamento, pode ter o acionamento da da reanálise de crédito. E aí, nesse caso, eu preciso garantir que ah aquele status dos limitadores eh eles sejam eles sejam de alguma forma reabertos, né? Esse é o primeiro ponto. O segundo ponto é sobre as dívidas BENM, né? Eu tenho que incluir uma tarefa também para ele não eh recadastrar essas dívidas eh uma vez que ele reexecutar a aquele fluxo ali do da análise de crédito.

  
  

### **00:30:41**

  

**Gustavo Bertolino:** Então, tipo, deixa eu mostrar aqui.

**Marcelo Rodrigues (Marcelinho):** Mas se ele já tá numa chain separada, você pode simplesmente não falar pending, né? Ele não é a chain principal que você tá rodando, certo?

**Gustavo Bertolino:** é uma cadeia específica de de renda.

**Marcelo Rodrigues (Marcelinho):** É só não chamar. Você chama só análise de crédito. Aí você pula esse, chama o outro.

**Gustavo Bertolino:** Hum. Mas o Bom, entendi. Então, nessa Sim.

**Marcelo Rodrigues (Marcelinho):** Por isso que por isso que a gente falou que tem diferença de essa anuça que é complicada. A gente não, a gente tava indo nessa ideia de, pô, uma cadeia única, tipo, né, que que nem, né, Vini, que a gente discutiu lá, tipo, fazer um tipo um templo dentro do templo. É um, você tem um método que faz de ponta a ponta a visão caminho feliz, certo? Então, você tem só o caminho feliz lá, ó, primeiro essa atividade, depois essa, depois dessa, depois, beleza, eu tenho um caminho feliz. Agora vamos fazer refluxo. Pô, como é que a gente faz refluxo?

  
  

### **00:31:45**

  

**Marcelo Rodrigues (Marcelinho):** Então, ao invés de criar uma cadeia separada de fluxo, a gente poderia simplesmente chamar toda a cadeia do zero, entendeu? Só que a gente colocaria ifs para ele não reabrir o que não precisa. E todos indicando,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** cada stepzinho ia ter um ifjo. Se tiver sujo roda, senão passa batido. E ele ia pulando e rodava só o que precisava da esteira, entendeu? O problema disso assim funciona até nesse coisa ainda funciona. Se você não marcar como no sujo,

**Gustavo Bertolino:** Mhm.

**Marcelo Rodrigues (Marcelinho):** então como é que faria? Pô, eu vou fazer um reprocessamento. A gente sabe aquele return al retorno agora, eu vou dar um return agora e vou sair agora imediatamente porque encontrei um problema. Mas também faça isso, ó. E aí você roda de novo a cadeia do zero, entendeu?

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Você faz meio que um recursivo ali e aí você resolve. Então isso simplificaria bastante o a modelagem como um todo.

  
  

### **00:32:35**

  

**Marcelo Rodrigues (Marcelinho):** Só que pode ter essas nuances aí, ah, quando for o retrocessamento, eu quero fazer um pouco diferente quando for refluxo, entendeu? Aí, nesse caso, a outra abordagem da gente criar duplicar o fluxo, duplicar o método, seria melhor. Se ele tem muita variação, é melhor duplicar do que fazer uma mão de if, né?

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Causa da complexidade. Então, são várias abordagens que ele pode fazer.

**Vinicius Rodrigues:** No fim, Marcelinho, agora no fim, esse esse isso que isso que a gente falou, né, de de voltar lá do início e e entendendo o que executa e o que não executa, é o que a gente vai já vai fazer na chain do do Gus, né? Can do G vai ter duas edições.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Então, em vários momentos, você vai decidir o que ele executa, que não executa, que é o mesmo, é a mesma,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** é o mesmo princípio.

**Marcelo Rodrigues (Marcelinho):** Mesmo princípio. Só que a gente não roda o inteiro inteiro, a gente roda só a chain, né?

  
  

### **00:33:24**

  

**Vinicius Rodrigues:** Isso roda ali um contexto isolado.

**Marcelo Rodrigues (Marcelinho):** Isso. A gente interrompe, cancela aquela tinha que tá rodando e roda uma nova do zero, né? Só com os itens marcados.

**Gustavo Bertolino:** É porque aí é porque aí vai ter vai ter esses itens isolados na cadeia de na cadeia específica que a gente criou, que vai querer dizer que a gente vai eh incrementar ali, né, que é a cadeia de renda. É isso que eu pensei,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** entendeu? Então, dentro das cadeias vai ser um fluxo sequencial também, vai repetir alguns steps que estão lá no workflow principal.

**Vinicius Rodrigues:** Assim vai Угу.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** É isso,

**Marcelo Rodrigues (Marcelinho):** Isso mesmo.

**Gustavo Bertolino:** tá? Então, por exemplo, nessa reabertura da análise de crédito, eu não precisaria abrir aquele step de limitadores e mandaria direto pra mesa. Então, não, limitadores não, de coleta de bassen, né?

**Marcelo Rodrigues (Marcelinho):** Dívidas, né?

**Gustavo Bertolino:** É, deixa eu ver aqui.

**Marcelo Rodrigues (Marcelinho):** Dívidas do Bassem. Então é complicado porque essa essa tinha aí é só de refluxo, né?

  
  

### **00:34:21**

  

**Marcelo Rodrigues (Marcelinho):** exclusivo de refluxo,

**Gustavo Bertolino:** É só seria só para refluxo.

**Vinicius Rodrigues:** Yes.

**Marcelo Rodrigues (Marcelinho):** então funcionaria porque quer dizer que ele já passou uma vez, né? É, na verdade ele já passou uma vez na análise de crédito, né? Essa fin já tá depois, né? Então funcionaria.

**Gustavo Bertolino:** É, eu tô assumindo que ela sempre vai ser acionada depois da análise de da análise de crédito,

**Marcelo Rodrigues (Marcelinho):** Sim, funciona, né?

**Gustavo Bertolino:** porque antes, havendo uma edição antes, eh, a os dados de personidos, a análise de crédito já vai rodar com esse dado alterado, né? Então eu tô eu tô entendendo que essa team só faz sentido para depois da

**Marcelo Rodrigues (Marcelinho):** Sì.

**Gustavo Bertolino:** da análise de crédito. E aí no caso, então se for pra mesa, eu não eu não abriria esse step e abriria diretamente o o step aqui de backoffice,

**Marcelo Rodrigues (Marcelinho):** Então, mas você fala eh o o que você não faz é ah,

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** entendi. É porque já rodou o credit análise antes.

  
  

### **00:35:21**

  

**Gustavo Bertolino:** porque é vamos isso aí teria que abrir,

**Marcelo Rodrigues (Marcelinho):** Isso é credit análises direto depois backoffice. Isso. Aham.

**Gustavo Bertolino:** tipo, podendo abrir de novo análise de crédito dentro da cadeia.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Eu eu teria a possibilidade de dar gray zone nacer e aí ele cair pra mesa. Aí, tipo, eu não vou seguir o mesmo fluxo de um primeiro de uma primeira rodada, certo? Eu vou direto encaminhar paraa mesa.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Se a gente fosse naquela outra abordagem que a gente tinha falado, né, tipo como se fosse um fluxo como um todo e aí reaproveitaria aquela lá de crédito que tá lá na frente, eh, daria para botar um if aí também, entendeu, né? M.

**Gustavo Bertolino:** Sim,

**Vinicius Rodrigues:** У

**Marcelo Rodrigues (Marcelinho):** você botaria um if nessa do aí do do coleta, né, debits,

**Gustavo Bertolino:** do Bassen Debits Retrieval,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Aí ele pularia. Então você dá o mesmo efeito também.

  
  

### **00:36:08**

  

**Marcelo Rodrigues (Marcelinho):** Ele vai rodar a credit análise,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** mas ele vai pular essa porque agora não tá sujo, não precisa tal. Mas a ideia é que lá no início da esteira a gente marca todo mundo com um sujo, então todo mundo roda. Aí conforme você vai completando, você vai limpando ele, né? Aí quando chega lá na frente que você tem um refluxo, opa, chegou um sinal X aqui, opa, eu vou lá e marco como sujo. Em algum momento oportuno você fala: "Não, quero resetar os problemas, quero que faça refluxo e tudo". Voltaria para início, fácil. Mas vamos pelo lado mais simples aí que a gente vai ter mais controle, que é só essa chain mesmo, fazer esse reset, né? Vamos fazer o reset completo do fluxo, não.

**Gustavo Bertolino:** E aquele subrecurso de crédito análises, eu vou precisar deixar ele com status diferentes também, porque assim, se cair paraa mesa, ele vai se ele a mesa vai ter a possibilidade de alterar os o ele deve ter a possibilidade de alterar os limitadores, né?

  
  

### **00:37:03**

  

**Gustavo Bertolino:** Mas pensa,

**Vinicius Rodrigues:** Sì.

**Gustavo Bertolino:** os limitadores estão com aquele status, aquele subrecurso credit análisis dentro da LAP, tá com status já approved, né?

**Vinicius Rodrigues:** Boa. É para não aquele a a tesc ainda tá comigo, né? Que a gente tem que preparar aquele subrecurso para ele saber lidar com o refluxo de crédito. Ele tem que voltar,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** ele tem que voltar para o GR,

**Gustavo Bertolino:** isso, isso tá com você. Então,

**Vinicius Rodrigues:** tá?

**Gustavo Bertolino:** eu não preciso

**Vinicius Rodrigues:** Tá. Então, até tá comigo. Aí eu foi aquele contexto que eu dei, né, da gente ter um ano a ID lá dentro da da do subrecurso para poder ter esse

**Gustavo Bertolino:** isso,

**Vinicius Rodrigues:** controle. Aí a gente vai tocando o barco aqui.

**Gustavo Bertolino:** tá? Tá.

**Vinicius Rodrigues:** Aí se sobrar tempo,

**Gustavo Bertolino:** Isso, dependendo de como for, aí eu pego essa tesquec também, tá vind? Porque ela,

**Vinicius Rodrigues:** beleza.

**Gustavo Bertolino:** eu entendo que ela é necessária também aqui para esse fluxo da da cadeia de renda.

  
  

### **00:37:48**

  

**Vinicius Rodrigues:** Boa. Isso aí.

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** Eh, vocês querem falar rapidamente do ah do contexto lá também da IA lá? Eh,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** que que o pessoal tá fazendo? Tá o time de factor tem, lembra que a gente tem sales, né, que é a parte de o do comercial, né, aquela automação do comercial, que seria a conversacional mesmo, né? Aí a conversacional, então sei lá com aquele time da ISA, né, que tá tá vindo lá. Eh, e aí por isso, V lá na lá pedi para você alinhar lá com o Victor lá,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** só para eles saberem que tá subindo, tal, para ver se não tem impacto nenhum lá nesse conversacional da IA.

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Beleza? Essa é uma IA. Aí tem a outra IA que é aquela do escalation, sabe? Que fica no backoffice.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Automatiza as atividades do backofice. A gente já tá com isso em shadow mode, tá?

  
  

### **00:38:53**

  

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** O time lá já pega esse sinal e já tá, já testou e já falou: "Pô, tá funcionando". Quando a prova. Ó, lindo, vamos poder aprovar e não precisa nem mandar pra mesa. Se for Greyzone, qualquer outra reprovado, qualquer outra coisa, a gente vai só jogar GR zone e vai o vai fazer o escalation pra mesa. E aí, como que isso se comporta dentro do fluxo? Não tem mexida no orquestrador, porque esse cara vai rolar um escalation dentro da atividade de backoffice, que é o que a gente tinha falado antes lá, né?

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** A atividade de backoffice, ela é autocida.

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** Ali eu tenho uma única atividade, ó. Eu preciso fazer uma análise de backfice, seja humano, seja pessoa, mas é uma atividade backfice. Então o escalation tá contindo ali dentro. É, qual que é o problema que a gente tem hoje? Hoje na hora que você cria a atividade, então relembrando, né?

  
  

### **00:39:40**

  

**Marcelo Rodrigues (Marcelinho):** Cria o step como backoffice. A application escuta que criou step como backoffice, ela vai lá e cria uma entidade análises, né? Essa entidade de análises hoje ela tá sem a saini a saini nulo. Nisso o CRM Bridge escuta esse evento de análisis created. Eu nem sei se ele faz o if por esse CNU. Eh, não tenho certeza, mas ele deveria fazer. E aí ele fala: "Ah, tá no opa, eu vou lá e carterizo". Ele manda pra carterização.

**Gustavo Bertolino:** No.

**Marcelo Rodrigues (Marcelinho):** Então ele já tá fazendo o escalation automático já direto pro humano, porque não tem a hoje. A gente vai ter que adequar esse fluxo. Então, qual que seria a ideia lá que eu tinha combinado contigo? A gente vai pegar, recortar isso, ó. Vamos criar um evento novo que é não é só o create, a gente vai criar um evento novo que é o changed, né? Para controlar qualquer mudança que tiver na entidade de análise, né?

  
  

### **00:40:28**

  

**Marcelo Rodrigues (Marcelinho):** Aí essa entidade de análise quando nós temos uma mudança, eu escuto esse evento. Então a ideia é o quê? O autoact passar a escutar isso, porque ele vai, ele que vai ter essa regra, né, de escalation, acho que o lado dele, acho que faz sentido ali, porque é uma regra de negócio que varia conforme a esta, né? Então, ao invés de diretamente o CM Brid escutar o N lá e já sair abrindo, ele na verdade a L application, ao invés dela setar nulo no ela setaria LAN Products. Ela acertando a sign Luan Products no create, o nosso Luan Products escuta isso, falar é comigo, é produto alta, comigo, pega essa essa atividade para analisar e olha o step dela. Essa essa atividade aqui é um step que eu controlo? Não, não é. Eu não tenho IA habilitada para ela. Então eu faço como é hoje. Eu seto nulo, entendeu? Eu faço uma perninha a mais. Então, ao invés de setar no na criação, eu seto, eu seto products e depois products joga para nulo e o meu CRM build volta a funcionar.

  
  

### **00:41:35**

  

**Marcelo Rodrigues (Marcelinho):** O único detalhe que eu tenho que adaptar o CRM build para parar de escutar o CRED e escutar o updated, né? Porque agora ele não vai ser o primeiro,

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** vai ser uma edição, segundo na sequência. Beleza?

**Gustavo Bertolino:** Mas LAN Prod que que escutaria esses eventos de alteração da do análise da tarefa. É isso.

**Marcelo Rodrigues (Marcelinho):** Ele escutaria, ele não precisa, ele pode escutar só o print por enquanto. Por enquanto a gente não tem problema de o L não precisa assumir uma edição, tá? M. futuro, pode ser que a gente troque para isso, mas hoje serve. Hoje o LPR já escuta o Great, então a gente já vai aproveitar essa perninha de que tá construído hoje. Eh, única coisa é o quê? Ele vai reagir ao CRAT, ele vai reagir e vai mandar pro, vai tomar essa decisão se ele joga nulo ou se ele aciona o 10.

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** A gente tá usando a plataforma 10, não significa que tá no CB, tá?

  
  

### **00:42:24**

  

**Marcelo Rodrigues (Marcelinho):** a gente chama o 10 e ele vai chamar a integração Pactory. Então o 10 já tá atuando como se fosse um grande gateway ali que ele pode ter vários provedores, não necessariamente o crime, então ele já é um provedor da factory lá dentro que roda, entendeu? Então com isso a gente chama então olhando para esse outro cenário, não é um controlado nosso que eu acho que vai ser o de renda, se eu não me engano, eles vão colocar aqui. Eu até esqueci, cara. Então, até vai vem aqui. Eh, depois eu confirmo aqui. Deixa eu ver. Ver se eu tenho aberto aqui. Ah, tem. É, é isso mesmo. Ah, não, é, desculpa, é residência. É o de residência que eles estão testando. Então, esse comprovante de residência, eh, se ele vê que, ah, tá, é, é o de residência, o step é de residência, é, então eu não vou mandar direto nulo para S Bed, eu vou primeiro chamar o 10. Aí a gente chama o 10, 10 vai fazer o processamento lá com a IA.

  
  

### **00:43:18**

  

**Marcelo Rodrigues (Marcelinho):** Aí a vai falar: "Olha, tá aprovado, reprovado, tal". Se ele falar tá aprovado ou tá pendado reprovado com pendência, o 10 simplesmente vai pegar isso aí e vai chumbar no resultado da análise. Pronto, acabou a tarefa dele. Ele já encerra por ali, porque aí vai a própria L application, ela já faz aquele caminho de volta, né? Quando você atualiza a entidade de análise, ele volta, ele já atualiza um step com o mesmo status. E aí a questão do disputa e vai ver que dependência foi e resolve, né? Ou se for aprovado, ele continua em fluxo. Agora, se ele falar que foi aprovado, mesma coisa também, se for aprovado, ele vai chumbar como a approve no na entidade de análise do applicationará. Então esse é o funcionamento. Então é só esse esse if que vai ter ali no products. Ou ele olha se tá eh se é um step que ele controla. Se ele, se não for, ele só joga saindo em nulo.

  
  

### **00:44:19**

  

**Marcelo Rodrigues (Marcelinho):** Se for que ele controla, ele chama o 10 primeiro e depois quando vi a resposta, ele atualiza a resultado na análise.

**Mateus Alcova:** Então, em Long Products vai ter uma condicional bem específica pro step de comprovação de endereço. Então,

**Marcelo Rodrigues (Marcelinho):** Isso. Exato.

**Mateus Alcova:** então a gente vai ter por hora a gente vai ter essas essas condicionais conforme a IA vai para a EA.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Mateus Alcova:** É muito legal que daí você o L Progress conhece só somente 10, né? Aí 10 como igual você falou é o Gator que chama I.

**Marcelo Rodrigues (Marcelinho):** isso ele chama como se fosse uma política,

**Mateus Alcova:** Legal cara.

**Marcelo Rodrigues (Marcelinho):** né? Ele é como se fosse uma política ele chama.

**Mateus Alcova:** É nossa cara surpresa agora.

**Marcelo Rodrigues (Marcelinho):** Então ele já sabe todo o caminho. Ele tem geto e já tem tudo, cara. T desconectando.

**Vinicius Rodrigues:** Yeah.

**Mateus Alcova:** Fiquei surpreso com 10 agora chamando a Iala. Bem legal.

**Marcelo Rodrigues (Marcelinho):** O,

**Mateus Alcova:** Faz sentido.

  
  

### **00:45:05**

  

**Marcelo Rodrigues (Marcelinho):** então ele funciona. Aí, por exemplo, a única coisa é ah, ele respondeu o escalation. Então, a regra principal a regra que a gente vai ter agora por hora, eh, na verdade, quem tá fazendo só são eles, tá? Tô só falando que vai chegar per aí pra gente provar. Eh, vai chegar ali, eles vão só colocar uma regrinha ali um pouco diferente, que a doc é essa daqui, ó, que é por causa da ativação, tá? Só por causa da ativação deles, ó. Então aqui, ó, eh, quer ver que tá aqui, aqui, ó. Ó. Então, se aprova, eh, se eles aprovam lá, eles aprovam pela IA. qualquer outra coisa eles jogam paraa fila humana, ou seja, eles vão cravar saindo em nulo. Então, o jeito de fazer escalation é sair em nulo. Eh, a IA ela vai responder. É, na verdade assim, isso aqui já vai tá um, já é um código já vai tá meio pronto, né?

  
  

### **00:46:03**

  

**Marcelo Rodrigues (Marcelinho):** Eh, se a Ia responder greayon, é, enfim, é que eu não sei que eles vão fazer, se eles vão colocar lá o if, é, talvez o if em autoact, né? Porque a IA, a resposta da IA fica gravada no 10, né? Então você não conseguiria saber se ele aprovaria ou rejeitaria. Então eu imagino que aqui eles vão dar o resultado certo, ó. Ah, rejeitado e grayone, só que nesse primeiro momento ele vai fazer escalation, ele não vai aprovar. Então acho que essa regra vai ficar em one products. Se vier aprovado, eh, rejeitado ou greayone, ao invés dele ir lá e completar teste, a princípio, eu acho que eles vão só chumbar nulo, tá? Ele é parte desse rollout deles, tá? Para eles ganharem confiança ainda. Só esse detalhe aí. Como o IF é pro step, é bem de boa. Então eles fazem para esse step, depois quer ativar outra step, faz outro para outro step, você consegue ter variação, né?

  
  

### **00:47:01**

  

**Marcelo Rodrigues (Marcelinho):** Beleza? Acho que esse é o contexto aí da da coisa aí.

**Vinicius Rodrigues:** Uhum. E aí vocês preferiram fazer esse intercept para poder não para poder mandar para IA antes e mandar pro pros pros analistas em vez de criar uma step nova, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Para quê?

**Marcelo Rodrigues (Marcelinho):** Uhum. Na verdade, a proposta inicial que o Aurélio colocou lá no início já era essa. A gente usa a mesma step, o escalation rolar dentro da step, porque senão a gente fica controlando micro e macro, entendeu? Isso tem que tomar cuidado.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** A step, a gente tem sempre que lembrar que é uma atividade da esteira para avançar na esteira. Então ela pode ter uma microorquestração. Tanto que lembra que a gente tava com aquela discussão, ah, o macro e o micro tal, né? E tipo, cara, se a gente tá com esse negócio aí, essa dor, pode ser que o a gente tá fazendo microorquestração. Talvez a gente pudesse condensar num step só.

  
  

### **00:47:56**

  

**Marcelo Rodrigues (Marcelinho):** E alectas com com conduzir essa microorquestração para concluir a

**Gustavo Bertolino:** Yeah.

**Marcelo Rodrigues (Marcelinho):** tarefa.

**Vinicius Rodrigues:** Uhum. E esses eventos de mudança na análise que você vai usar para poder identificar quando manda pro analista, você tá pensando em que em quando que esse evento seria acionado?

**Marcelo Rodrigues (Marcelinho):** É na resposta do 10, né?

**Vinicius Rodrigues:** A resposta do 10.

**Marcelo Rodrigues (Marcelinho):** São dois pontos. Eu tô eu vou mandar esse cara é monitorado por I? Não, então ele já dá saída em nulo direto.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Beleza? Como funciona hoje?

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Só fez uma perninha mais só para ele processar, fazer o if lá do step e já mandar para de volta para CM Bridge. Ah, não, ele é controlado por IA, ele chama o 10. Aí o conforme o resultado do 10,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** ele vai lá e toma a decisão. Se o 10 retorna pro e eh se o 10 é se o 10 retorna approved ou rejected, ele vai lá e completa a tarefa.

  
  

### **00:48:58**

  

**Marcelo Rodrigues (Marcelinho):** Se ele retorna gray zone, ele vai lá e faz o escalation. Ele joga nulo na. Então ele jogando nulo na nossa B já sabe fazer o tramp. Ele faz o escalation lá.

**Vinicius Rodrigues:** Ah, tá, entendi.

**Marcelo Rodrigues (Marcelinho):** Só que nesse primeiro momento a gente não vai fazer isso assim,

**Vinicius Rodrigues:** A gente que vai,

**Marcelo Rodrigues (Marcelinho):** tipo, a gente considerar e não provar na lata. A gente também vai fazer o GR por enquanto, só para eles ganharem confiança. É só o rollout deles,

**Vinicius Rodrigues:** não,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** boa. Mas é a gente que vai orquestrar esse esse esse escalate aí. Então aí é primeiro manda para manda pro 10,

**Marcelo Rodrigues (Marcelinho):** E esse processo

**Vinicius Rodrigues:** manda para via 10. Com o retorno do 10 a gente manda para pro sem bridge dando sinalzinho de nu ali, que o ser bridge já sabe que tem que carteiriar para alguém. Isso tudo products porque é uma regra específica

**Marcelo Rodrigues (Marcelinho):** não isso ela é conforme o produto,

  
  

### **00:49:42**

  

**Vinicius Rodrigues:** nossa.

**Marcelo Rodrigues (Marcelinho):** né? É como eu trato essa step, né? Ele tem uma regra de como eu trato essa step, tanto que vai ter o inf do step. Isso aí só vai acontecer se for o step de comprovante de residência hoje, né?

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** No futuro você vai agregando mais, aí vai ter mais coisas nesse IF. Mas percebe que é uma um jeito de você lidar com essa tarefa? Por mais que ela seja de backoffice, eu preciso ter alguém com a regra de negócio, né, para ajudar a fazer essa ponte. E aí, putz, não encaixa em outro lugar que não products, né?

**Vinicius Rodrigues:** Uhum. Boa.

**Marcelo Rodrigues (Marcelinho):** pra gente manter essa ideia da regra de negócio sempre ser o controle ali.

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** Então não só automático,

**Vinicius Rodrigues:** Não. Boa. Não,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** mas faz sentido no no na prática é a gente reagindo a uma step que acabou de ser criada. E depois reagindo a uma conclusão de análise,

  
  

### **00:50:33**

  

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** que aí no caso vai ser a conclusão da análise da IA via 10,

**Marcelo Rodrigues (Marcelinho):** isso,

**Vinicius Rodrigues:** né? Por que 10, hein? Porque decision.

**Marcelo Rodrigues (Marcelinho):** isso é uma decisão. Isso, exato.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** É uma plataforma de decisão.

**Vinicius Rodrigues:** legal.

**Marcelo Rodrigues (Marcelinho):** Então ela não é só política do crio,

**Vinicius Rodrigues:** Ah, ah,

**Marcelo Rodrigues (Marcelinho):** ele não é uma ponte do crio,

**Vinicius Rodrigues:** legal.

**Mateus Alcova:** Ah, legal. E iar por trás,

**Vinicius Rodrigues:** Olha aí.

**Marcelo Rodrigues (Marcelinho):** é uma plataforma de decisão.

**Mateus Alcova:** né? e use a por trás,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** porque é o para facilitar

**Marcelo Rodrigues (Marcelinho):** Na verdade,

**Vinicius Rodrigues:** Olha.

**Marcelo Rodrigues (Marcelinho):** ele consegue usar qualquer coisa por trás. O cri é um dos providers. Você pode usar qualquer coisa, você pode plugar por Eles fizeram isso.

**Gustavo Bertolino:** Obrigado.

**Marcelo Rodrigues (Marcelinho):** Ah, eu quero trocar agora. Não quero mais cri. Beleza,

**Vinicius Rodrigues:** Hum.

  
  

### **00:51:02**

  

**Marcelo Rodrigues (Marcelinho):** você troca bem fácil.

**Vinicius Rodrigues:** Faz sentido.

**Mateus Alcova:** Não, legal. E o

**Gustavo Bertolino:** Mas qual qual que é qual que é a funcionalidade aqui no caso? É, caso venha um comprovante de renda de uma IA anexada de residência anexado

**Mateus Alcova:** residência residência Fal

**Gustavo Bertolino:** pela IA, a gente vai ter essa essa inteligência do lado aqui de Long Products para saber se é anexado, se o anexo foi oriundo de um AIA ou de um cliente normal,

**Marcelo Rodrigues (Marcelinho):** Não, não é só o cliente. O cliente sobe o comprovante,

**Gustavo Bertolino:** certo?

**Marcelo Rodrigues (Marcelinho):** aí a gente dá aquela tarefa de backoffice para validar, certo?

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Então a tarefa de backofice para validar, ela ao invés de mandar direto pro consultor, ela vai mandar para IA primeiro. Aí a Ia vai decidir, ela vai. Então é como se fosse uma outra que nem a gente faz automátic backofice,

**Mateus Alcova:** Uma aprovação ali é

**Gustavo Bertolino:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** a gente faz exato e a e

**Gustavo Bertolino:** Entendi.

  
  

### **00:51:50**

  

**Gustavo Bertolino:** É uma tarefa automática de backofice.

**Mateus Alcova:** automática pela I pela Iago.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** humano. É isso aí.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Subscalation dentro do step. Se a consegue resolver sozinha, ela nem manda pro humano, entendeu? E ela já encerra o step ali.

**Vinicius Rodrigues:** Legal.

**Mateus Alcova:** E aí o termo escalation é o fato ah do sistema conseguir eh escalar para uma outra pessoa ou escalar para ir e aprovar. É isso o termo,

**Marcelo Rodrigues (Marcelinho):** Isso é isso, isso é racional.

**Mateus Alcova:** Marcelin ou racional.

**Marcelo Rodrigues (Marcelinho):** Eu eu escalo porque eu não consegui na minha alçada resolver essa parada.

**Mateus Alcova:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** Tipo,

**Mateus Alcova:** Por isso que eu

**Marcelo Rodrigues (Marcelinho):** a ideia de escalation é isso. Eu vou escalando a alçada, não consigo. Manda pra próxima alçada. Ela não consegue a banda para outra, ela vai subindo.

**Mateus Alcova:** Ah, entendi. Ela vai,

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** ela mesmo direciona.

**Marcelo Rodrigues (Marcelinho):** eh, qu conceitualmente ela começa até no no skip, né?

  
  

### **00:52:40**

  

**Marcelo Rodrigues (Marcelinho):** O skip eu posso pular? Não, não pode pular. Eu preciso desse comprovante, tá? Ela subiu escalation. Então ele mandou lá o comprovante. Segundo escalation, eu faço uma análise automática agora em cima. Consegui? Não, não consegui. Então, mando pro humano, né? A gente só tá colocando mais um no meio. A invés de mandar pro humano, manda para Iá. Aí ela não conseguiu, ela vai pro mano.

**Vinicius Rodrigues:** Essa análise automática que Trust faz, ela é ela é toda baseada em birô.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Porque qual a diferença da análise da IA versus a análise automática do Trust?

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** Porque Trust hoje não tem essa inteligência que a IA vai tentar usar para poder aprovar.

**Marcelo Rodrigues (Marcelinho):** a gente tinha muito essa dúvida,

**Mateus Alcova:** Porque não Ja.

**Marcelo Rodrigues (Marcelinho):** realmente, porque é muito parecido, né? Qual que é a diferença entre elas? É porque a gente eh usa determinismo na outra, na automátic, né?

  
  

### **00:53:27**

  

**Marcelo Rodrigues (Marcelinho):** E ela não pendencia, por exemplo, ela aprova ou reprova, ela não pencia porque não tem atidade de análises, uma tomada de decisão mais complexa, né? A de aprovação automática, ela só joga greayone, ela não tendencia e a gente não tem como fazer esse, ah, quero reabrir para mandar um novo comprovante, não tem. Foi mais por esse fluxo como é que funciona hoje. Mas realmente é uma coisa que seria um automátic,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** né, no fundo, né?

**Gustavo Bertolino:** M.

**Mateus Alcova:** comprovante ou documento?

**Vinicius Rodrigues:** sim.

**Mateus Alcova:** O documento, né? Se você quiser,

**Marcelo Rodrigues (Marcelinho):** Quer ver se vou mudar?

**Mateus Alcova:** ó,

**Marcelo Rodrigues (Marcelinho):** Vou que você fez upload.

**Mateus Alcova:** o documento é o comprovante. É o documento. É, entendi.

**Vinicius Rodrigues:** É boa.

**Mateus Alcova:** Só para ficar claro.

**Marcelo Rodrigues (Marcelinho):** Uhum. Mas é uma boa pergunta. Eh, ficamos nessa semântica aí, vai ser no automédica? Ele até perguntar, vai ser no automátéico aí, mas eu lembrei que eu a já tinha falado isso de separar as coisas, que é uma tomada mais complexa, né?

  
  

### **00:54:13**

  

**Marcelo Rodrigues (Marcelinho):** Inclusive a gente não conseguia colocar isso no automático porque não tem a o penciamento e aí a vai fazer penciamento. Então, pelo menos o que que a gente separou assim, que que ficou assim pelo menos funcionando? Ele é mais determinístico, geral, não sei, né? Porque às vezes ele pode chamar iala na o fornecedor pode ter Iala do lado dele, entendeu? Então necessariamente é determinício.

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** Mas realmente ficou meio meio estranho, né, essa questão aí porque é uma mesma atividade, né? É, no fundo,

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** cara, é aquela abordagem, sabe, do B que seja,

**Vinicius Rodrigues:** É, mas eu acho que, por exemplo, acho que eh uma coisa que essa que a validação de Trust eh não faz, talvez seja eh pô, o documento tá certo, tá no nome do cliente, só o número que que tá errado, o número que a gente tem registrado no backoffice. Aí trust não fazia sentido atualizar a peça, mas a IA a I o consultor IA pode fazer isso.

  
  

### **00:55:06**

  

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** Então ele vê que não tá não tá coerente, mas é é um número que tá errado. atualiza peçon e segue em frente, que é o que o consultor faz hoje,

**Marcelo Rodrigues (Marcelinho):** Exato,

**Vinicius Rodrigues:** né? Esses caras de exceção de dado incorreto que que acabou não passando nas análises automáticas, né? Boa,

**Marcelo Rodrigues (Marcelinho):** isso mesmo.

**Vinicius Rodrigues:** pô. Legal, cara. Acho que logo logo vai ter uma esteira totalmente automática com I

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** birou.

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** vai mesmo, cara.

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** questão de tempo.

**Vinicius Rodrigues:** Mas vai escalar bem,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** hein?

**Marcelo Rodrigues (Marcelinho):** escala alguém. Eh, vocês ainda têm energia ainda para falar do outro assunto ou não? Deixa falar depois do do daquelas

**Gustavo Bertolino:** Qual que seria o outro?

**Vinicius Rodrigues:** Qual que é?

**Marcelo Rodrigues (Marcelinho):** quatro tescas lá que eu falei do de comprovante de troca de garantia. como que a gente analisa se pode ou não colocar, usar aquela placa.

  
  

### **00:56:01**

  

**Marcelo Rodrigues (Marcelinho):** Então, a, a pessoa tá fal tá na garantia lá, certo? Ela vai querer trocar garantia. O consultor vai trocar garantia, ele abre a tela e coloca uma placa. Só que a gente não pode atar colocar aquela placa porque isso aí pode virar outra operação. Então, a gente precisa fazer essa validação. Essas quatro tarefas resolvem essa validação. Como que eu faço essa validação? Deixa eu ver aqui.

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** Eu coloquei aqui no board, eu movi elas para cima, tá? Eh, então aqui, ó, são essas daqui. Elas estão como filhas daquela que eu que tá comigo, mas elas também estão aqui, ó. Eh, então aqui em Lua, ó, primeiro ponto aqui, a primeira ideia em Lua. Deixa eu só, acho que é melhor mostrar esse outro aqui, ó. Ч. que é o primeiro a regra de negócio, né, para entender melhor qual que é a treta. Eh, que acontece, a gente já tem um filtro na entrada lá do lead na esteira, certo?

  
  

### **00:57:14**

  

**Marcelo Rodrigues (Marcelinho):** Eh, aí essa, esse filtro aqui de entrada de lead na esteira, eh, ele já tira pra gente algumas coisas que a gente não quer de repetição. Então, o que que ele faz aqui, ó? Ele filtra lá top com CCB MAN, ele vê se a segmentação é de repetição, então ele já arranca esses leads. Então a gente não precisa se preocupar com alguns leads que estão lá, né? Aqui tem todos os detalhes tudo que ele olha lá dentro, só que tem um porém que ele não olha, ele não verifica. Eh, quando você troca a coisa, a placa, você ainda pode acontecer, você pode ter ainda algumas situações. Deixa eu pegar aqui. Acho que tá na Ah, tá na própria tesque. Quer ver que eu tava procurando antes que eu tinha que colocar própria tesque spike, na verdade tá o detalhamento aqui, ó. Então, qual que é a ideia? O quando você troca a placa,

**Vinicius Rodrigues:** Вот.

**Marcelo Rodrigues (Marcelinho):** eh, pode ser que esse veículo já esteja em alguma outra L application em andamento, né?

  
  

### **00:58:30**

  

**Marcelo Rodrigues (Marcelinho):** Tem alguns cenários aqui embaixo e aqui dá para ver melhor, né? Quais são esses casos? Eh, paraa maioria não vai ter problema, porque eh se tiver no CPF da pessoa tá tranquilo, porque é um seria um leader de repetição, né? ele já conseguiria identificar com autopapo e tudo mais e aí ele já não entraria aqui. Só que dependendo de se a pessoa for um se a pessoa for um garantidor em outra operação, ele não conseguiria identificar. Então aqui precisa desse tratamento. Então ó, o que que qual que é a ideia verificar aqui? A gente vê se já tem na hora que você trocou a placa, vê se esse veículo, essa placa, ela já tá em outra lap que tá ativa, tanto na esteira nova quanto na antiga. Ela não pode ter. Se ela tiver, ele vai retornar, ó, tem conflito aqui, não pode seguir com essa operação que já tem o lead ativo. E aí vai fornecer o lapend lá pro front.

  
  

### **00:59:27**

  

**Marcelo Rodrigues (Marcelinho):** O front vai falar que já tem uma operação X ali, ó, que já tem andamento. Você não pode seguir com essa placa. Aí se ele falar, se o veículo tiver eh cenário dois contrato ativo, né? Eh, é, no fim é a mesma coisa, né?

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Uma pilha e o mo são lugares diferentes aqui.

**Vinicius Rodrigues:** não necessariamente, né? né? Porque você consulta em lugares diferentes, né?

**Marcelo Rodrigues (Marcelinho):** É porque assim, lembrando o fluxo, tava até para explicar, porque acho que senão fica até difícil para entender, né? A gente fez, a gente vem na esteira evoluindo.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** do lead, né? Então a lap tá ativo, ela não foi completa ainda. O leid tá na esteira ainda, ele não fechou. Certo? Então eu tenho um, esse é um tipo de paralelismo. Outro tipo de paralelismo é o Líd foi até o final e ele encerrou. E aí o que acontece?

  
  

### **01:00:13**

  

**Marcelo Rodrigues (Marcelinho):** Quando ele encerra o le, lembra que a gente faz um boarding lancer? Ele fica com contrato ativo. Então quando a gente termina a nossa lication, um pouquinho antes da gente dar o finish, a gente faz um boarding loance. Deu sucesso um boarding lo a gente completa a lap. Então, uma coisa a gente olhar os leads da que estão em andamento na esteira, outra coisa a gente olhar o lead que foi pago. São duas coisas diferentes que aí a gente vai olhar em luas. Então a gente consulta LAN application para olhar os ativos e consulta em Luanas para olhar os que já estão ali em andamento, né? Só que aí o que acontece? Luan também tem a vigência dela, né? Quando termina lá dentro, ele quita empréstimo. Quando quita empréstimo, ele dá baixa. Então, por isso que tem o essa ideia do active ou repaid, né? Eles tm o status também repaid lá, que é quando o cliente repaga.

  
  

### **01:01:02**

  

**Marcelo Rodrigues (Marcelinho):** Então, a gente paga pro cliente, o cliente repaga pra gente, que seria que tá o empréstimo, né, essa nomenclatura lá dentro de Londres. Então o primeiro cenário, olha isso, lap andamento que é essa daí aqui, pô, eu tenho uma outra operação que ele já tá sendo negociado em outra longation, talvez até na esteira antiga, pô, você não pode usar essa placa, então você não pode mexer nele. Outra outro caso, veículo lá em Mons. Então, beleza, ele já quitou o contrato, isso daqui é seria um topup, ele vai pegar todas essas coisas de top, essas outras coisas. Ah, beleza. Aqui é o cenário onde, beleza, não tem conflito nenhum, ele retorna conflito vazio. Esse cara ele fala: "Não, não tem isso aí, beleza, você pode seguir com essa operação porque essa placa não tem leite". E aqui é a mesma ideia. E aí a questão do legado aqui, só explicando, né? Que o cenário de teste multiplicando, né? Aqui é a consulta no legado também, tanto a esteira nova quanto da antiga.

  
  

### **01:02:01**

  

**Marcelo Rodrigues (Marcelinho):** A gente precisa ter essa visão também lá. né? E que mais? É, e aqui só se tiver indisponível, ele vai lançar um erro na tela. Então são esses cenários que a gente tem, tá? E aí, ah, o que que a gente precisa fazer de atividade aqui, né? Eh, primeiro a gente vai ter que ir lá em LAN. Ah, tá. Eh, é, tá aqui, ó. Primeiro a gente tem que ir em Loan, ir lá e criar um end point para fazer uma consulta por placa, porque hoje a gente não tem, na verdade, por asset ID, né, que eles chamam de colateral ID lá dentro. Então a gente faz, ele só tem essa informação de colateral ID aqui, né? Então a gente teria que fazer um source lá para criar esse get aqui, ó, getans que já existe, mas o filtro de colaterals aqui, ó, dentro para você consultar junto com o status active. E aqui você consegue ver se tem algum lan com aquela placa.

  
  

### **01:02:59**

  

**Marcelo Rodrigues (Marcelinho):** Isso aqui simplifica várias batidas, porque hoje a esteira antiga não tinha isso aqui, eles ficavam fazendo várias batidas ficando todo zoado. E por isso que teu pap demora bastante e fica consultando um por um. Aqui você consulta aquela placa e pronto, ele tudo bem, mas vão ter várias batidas ainda que você pode encontar mais de um colátero que você quer pesquisar, mas ele já é direto, ele já retorna se tem ou não o Luan, tá? É isso, tá? O outro que a gente precisa fazer é no lá no a gente precisa eh criar uma umpul dupla tanto na V0 quanto na V1, porque senão a gente tem tem que fazer a consulta V0, consulta V1, eh, enfim, tem que retornar a lista completa aí de todos os casos, tá? Para facilitar aí as coisas aí para evitar batida. Esse esse aqui tem inclusive até eh eu não eu não vou eu vou dar uma olhada melhor aqui se ele agora parando para pensar ele ah, é que ele nem tem, ó.

  
  

### **01:04:07**

  

**Marcelo Rodrigues (Marcelinho):** Esse que é o ponto, ó. V Z0 não consulta, ó. Ah, é por isso aí, já que tinha que mexer, realmente, aí faz mais sentido criar um que já faça os dois, né?

**Vinicius Rodrigues:** Mas por que que a gente precisa buscar em asset?

**Marcelo Rodrigues (Marcelinho):** para saber que a gente tem na tela a placa. Então a gente precisa percorrer asset.

**Vinicius Rodrigues:** Ã, ah,

**Marcelo Rodrigues (Marcelinho):** Asset diferente de person ela não tem uma só.

**Vinicius Rodrigues:** tá. Não,

**Marcelo Rodrigues (Marcelinho):** A gente precisa vasculhar todos os assets que tem um veículo com aquela placa.

**Vinicius Rodrigues:** pera.

**Marcelo Rodrigues (Marcelinho):** Isso é zoado

**Vinicius Rodrigues:** Em algum momento existiu a existe, podia duplicar as pra mesma placa?

**Marcelo Rodrigues (Marcelinho):** no AV1. Pode V0.

**Vinicius Rodrigues:** Não. Ah, na vez Ah,

**Marcelo Rodrigues (Marcelinho):** O V0 pode da esteira antiga.

**Vinicius Rodrigues:** vz zero pode. Bom, cara.

**Marcelo Rodrigues (Marcelinho):** Lembra que tinha aquela treta lá de top? Inclusive dava até em top porque Luance fazia um if no asset.

  
  

### **01:04:55**

  

**Marcelo Rodrigues (Marcelinho):** Ah, você só pode fazer top em cima desse asset. O asset tem que bater. Você tá me falando que vai fazer top nessa operação aqui dessa lap. Tem que bater com um asset e daquela lap. Mas às vezes ele criou outro asset, aí não batia, aí dava erro.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Então eu que tinha maior treta,

**Vinicius Rodrigues:** Nossa Senhora.

**Marcelo Rodrigues (Marcelinho):** cara. E aí você tem 300 para a mesma placa. Então hoje a gente já tem isso na história antiga, né? Aí, esse é um ponto aqui para como a gente tá com prazo apertado, talvez a gente possa até reduzir aqui e simplificar e fazer só na V1, só que aí a gente precisa combinar o risco com a galera que acho que a maioria vai estar na V0 lá naira antiga, né?

**Vinicius Rodrigues:** Pois é.

**Gustavo Bertolino:** Mas como que a esteira antiga resolve isso?

**Marcelo Rodrigues (Marcelinho):** Eh,

**Gustavo Bertolino:** Ela percorre todas as placas em V0 sem

**Mateus Alcova:** Что?

  
  

### **01:05:37**

  

**Marcelo Rodrigues (Marcelinho):** isso aí, por isso que papo demora trocos

**Vinicius Rodrigues:** Aí a gente vai ter que criar um índice para poder na V0 para poder nas duas na verdade, né? Porque dada uma placa na V1 você também precisa,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** mas já deve.

**Marcelo Rodrigues (Marcelinho):** Mas,

**Vinicius Rodrigues:** Será que não tem?

**Marcelo Rodrigues (Marcelinho):** mas hoje já tem porque ele tem,

**Gustavo Bertolino:** na V1 já tem essa busca,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** ó,

**Gustavo Bertolino:** né? Eu acho que V0,

**Marcelo Rodrigues (Marcelinho):** ele já tem,

**Vinicius Rodrigues:** boa.

**Marcelo Rodrigues (Marcelinho):** ó.

**Vinicius Rodrigues:** Isso.

**Mateus Alcova:** Yeah.

**Gustavo Bertolino:** que tem esse problema de fazer um É,

**Vinicius Rodrigues:** Quer a chave um?

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Vinicius Rodrigues:** né? Então já tem até uma chave natural ali.

**Marcelo Rodrigues (Marcelinho):** Isso aí é que ele tem um unique.

**Gustavo Bertolino:** é que para ver a Vzeric

**Marcelo Rodrigues (Marcelinho):** Isso por causa da chave unique,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ele já tem um Isso.

**Vinicius Rodrigues:** Pô,

**Gustavo Bertolino:** não tem essa chave forte pra placa,

  
  

### **01:06:07**

  

**Vinicius Rodrigues:** agora na boa,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** Да.

**Marcelo Rodrigues (Marcelinho):** Então, beleza. Esse é esse é o ponto lá pra gente fazer esse esse coisa aqui. Aí a outra é só mexer no Microsoft to kit porque ele precisa propagar isso, né? Então, tipo, eh, tá, precisa fazer esse getans aí, ó, que a gente fez lá do Lance, fazer esse get aí no Microsoft to kit também. E por último, L Products, que aqui o L Products e proveria o end point pro FF, né, para ele fazer essa consulta, FF consultaria e aí eu posso consultar essa placa ou não, né? ele bateria aqui e aplicaria a regra. Então ele basicamente vai lá e chama. Aqui é quando ele vai ter toda a regra que é chamar o o LED lá dentro. E aqui vai ter aquela regra que a gente vai copiar em certa de certa forma aquela classe classificador de top que tem no sistema lantig. sistema topup que ele tem um classificador lá completo para falar o que que é operação.

  
  

### **01:07:19**

  

**Gustavo Bertolino:** Так.

**Marcelo Rodrigues (Marcelinho):** Aqui acho que vale a gente ir mais simplificado porque a gente não vai precisar classificar.

**Vinicius Rodrigues:** binária aqui,

**Marcelo Rodrigues (Marcelinho):** Então a princípio,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** vamos falar só na pegada de conflitos, né? Quais conflitos tem de placa que eu não posso seguir em forum? Seria tipo isso, né? E aí ele ele só fala qual é a lo application ativa, então ele vai passar o lo application id. A saída é uma lista de lo application ids, né? Eh, pode vir não tem conflito ou uma lista de no application pendentes ali, né?

**Vinicius Rodrigues:** Boa. No.

**Marcelo Rodrigues (Marcelinho):** Acho que é isso. Acho que é esses 10 pontos aí que a gente tem que fazer nessa parte aí, tá? É o que conecta ali na na coisa e aí na aí vai ter as tarefas de back end lá dentro do orquestrador. Por isso que eu acho que vale mais a gente priorizar aquelas de como que vai fazer lá dentro do que essa validação aqui, né?

  
  

### **01:08:14**

  

**Marcelo Rodrigues (Marcelinho):** que se é para cair alguma coisa melhor pelo menos ter a funcionalidade, né? E a gente seguir com risco, né? Ocional aí que aí qualquer coisa a galera fica lá olhando lá, consulta na mão se não tem um lead, né?

**Gustavo Bertolino:** Hm.

**Marcelo Rodrigues (Marcelinho):** Acho que essa validação aqui pode ficar um pouco mais secundária, né?

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** E isso só isso cobre só é só é só a primeira parte de avaliar se uma placa pode ser usada ou não.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Pô,

**Marcelo Rodrigues (Marcelinho):** Só avaliar essa placa pode ser usada ou não tem a parte de orquestrador que tem que olhar,

**Vinicius Rodrigues:** nossa,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** já deu um trabalhinho,

**Marcelo Rodrigues (Marcelinho):** Aí eu não sei,

**Vinicius Rodrigues:** hein?

**Marcelo Rodrigues (Marcelinho):** acho que você não chegou a pegar, né? tá com backend para você, mas f

**Vinicius Rodrigues:** Mas e a parte ainda? Tem uma parte de back que é poder trocar o substituir o asset na lap, né? E apontar pra nova asset, se se passar nesse crio aí, que aí entendo que é uma nova step, né?

  
  

### **01:09:10**

  

**Vinicius Rodrigues:** Porque é um é um trampo de back end,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Vinicius Rodrigues:** porque quando você quando você troca o asset, imediatamente tudo muda, né? Não seria nesse mesmo momento você já não teria que reprcificar, fazer toda todo análise de crédito,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** tudo de uma vez só.

**Marcelo Rodrigues (Marcelinho):** mas o step foi por causa daquele dado que nem a gente fez do person que alguém alterou,

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** certo? É o assess lá que a gente combinou.

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** Só só essa step teria, mas ela só serve para sinal, né? O front manda complitter, certo?

**Vinicius Rodrigues:** Entendi. É que o pro Entendi. Você salva e aí manda depois manda o Sim,

**Marcelo Rodrigues (Marcelinho):** Mas entendi.

**Vinicius Rodrigues:** né? É. É.

**Marcelo Rodrigues (Marcelinho):** A gente tem que eh deu pronto.

**Vinicius Rodrigues:** Entendeu? O aumento que vai ter esse essa parte de de assumir a nova assumir a nova placa na na na loa, né? na lap na na no no no no no na na na proposta na proposta na verdade que é pô agora é uma é um asset novo, tem que rodar análise de crédito,

  
  

### **01:10:03**

  

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Vinicius Rodrigues:** eu tenho que rodar isso,

**Gustavo Bertolino:** Então, mas é a partir desse sinal, mas asset já teve a validação toda aí que que inclui essas quatro tarefas aí de validação,

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Sim, passou no crio que você pode usar a placa.

**Marcelo Rodrigues (Marcelinho):** Isso mas não tem atualização.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Aí agora a gente vai Eh,

**Marcelo Rodrigues (Marcelinho):** Precisa de uma step realmente, porque como é que a como é que lan products vai conseguir atualizar essa parada sem ter uma step pend? Quem precisa atualizar é o product,

**Gustavo Bertolino:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** Ah, não, não é o Fronte,

**Vinicius Rodrigues:** é se Ah,

**Marcelo Rodrigues (Marcelinho):** cara. É o front que fez isso. É o BFF. É verdade.

**Gustavo Bertolino:** É na mesma na mesma pegada que BFF integrando se integrando com person.

**Vinicius Rodrigues:** mas é não

**Marcelo Rodrigues (Marcelinho):** É, tem razão mesmo.

**Gustavo Bertolino:** Ou seja, eu atualizo renda e aí depois que atualizou,

  
  

### **01:10:42**

  

**Marcelo Rodrigues (Marcelinho):** Isso corre

**Gustavo Bertolino:** poxa,

**Vinicius Rodrigues:** é isso é aí.

**Marcelo Rodrigues (Marcelinho):** atrás.

**Gustavo Bertolino:** então aí manda o sinal para fazer as os refluxos ali que forem pertinentes,

**Vinicius Rodrigues:** Mand, mand o sinal e vai.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** É isso aí.

**Marcelo Rodrigues (Marcelinho):** Primeiro validação. Passou da validação, eu vou lá e gravo. Aí eu faço refú.

**Vinicius Rodrigues:** É, aí roda tudo, né? titularidade.

**Gustavo Bertolino:** É, mas a validação de mudança da placa, ela vai ficar ali eh ficar encapsulada, ficar centralizada dentro desse ciclo aí de fronte batendo lá em acet, né?

**Vinicius Rodrigues:** A a atualização pura do dado,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Aí se não puder,

**Vinicius Rodrigues:** É real.

**Gustavo Bertolino:** aí já retorna um erro ali pro pro próprio fronte. Só não pode mudar essa placa porque por X

**Vinicius Rodrigues:** Então, sim.

**Marcelo Rodrigues (Marcelinho):** Então, será que não é na gravação direto que ele tem que fazer e ela lançar o erro e já retornar isso daí?

  
  

### **01:11:34**

  

**Marcelo Rodrigues (Marcelinho):** É que eu não pari para pensar nesse fluxo do front porque eu acho que já é a gravação. A gente manda uma operação só, tipo, tenta gravar essa placa.

**Gustavo Bertolino:** isso aí.

**Marcelo Rodrigues (Marcelinho):** Aí ele vai fazer a validação na gravação.

**Gustavo Bertolino:** Ele ele ele busca ele busca e ah,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** não achei, sei lá, deu algum problema. ele já retorna e não permite a gravação.

**Marcelo Rodrigues (Marcelinho):** Retorna ele. Isso.

**Vinicius Rodrigues:** Ah, não. Sim.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Vinicius Rodrigues:** Ah, eu tava achando que era sim, que era tipo, era uma regra de validação do back end.

**Marcelo Rodrigues (Marcelinho):** I Isso. Uma regra de valçada.

**Vinicius Rodrigues:** Não deixa essa placa não.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Essa placa tá tá sendo usada.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** aí se se efetivar a gente aí você manda o sinalzinho do front, pô. A estrela vai faltar lá do início, né? A titularidade, eh, vistoria,

  
  

### **01:12:13**

  

**Marcelo Rodrigues (Marcelinho):** É tudo o impacto é grande.

**Gustavo Bertolino:** Nossa,

**Vinicius Rodrigues:** putz,

**Gustavo Bertolino:** é tudo, cara.

**Vinicius Rodrigues:** é muita coisa.

**Marcelo Rodrigues (Marcelinho):** É.

**Gustavo Bertolino:** Mas,

**Marcelo Rodrigues (Marcelinho):** Aí. Aí.

**Gustavo Bertolino:** mas vai ser assíncrona então,

**Marcelo Rodrigues (Marcelinho):** É. Não, não é essa

**Gustavo Bertolino:** tipo o fluxo.

**Vinicius Rodrigues:** Não é, é, não é essa não. O o cinco para salvar assim,

**Marcelo Rodrigues (Marcelinho):** porta.

**Vinicius Rodrigues:** né? É. Porque tem que ter feedback em tela, né? Quando você clica,

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** o usuário tem que ter um feedback em tela.

**Marcelo Rodrigues (Marcelinho):** Isso pode parte sempre

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** E agora a outra parte não aí de fato não tem como, tem que ser, tem que ser assíncrono, né?

**Gustavo Bertolino:** Que é a busca e validação.

**Vinicius Rodrigues:** A reação,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** não,

**Gustavo Bertolino:** É isso que você tá Ah,

**Vinicius Rodrigues:** a reação da mudança de placa na lap.

**Gustavo Bertolino:** tá.

**Vinicius Rodrigues:** Depois que você efetivou a mudança do do na lapis, você tem que reagir a essa mudança.

  
  

### **01:12:51**

  

**Gustavo Bertolino:** Ah, sim. É.

**Vinicius Rodrigues:** É boa.

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**Mateus Alcova:** Nossa, isso pode dar erro, né? Digo, pode não conseguir trocar, né? De certa forma.

**Marcelo Rodrigues (Marcelinho):** É, essa ideia era bloqueada, só que eu tô em dúvida, cara. Tô achando que é melhor a gente tirar essa validação e fazer na mão com eles a princípio, porque a gente não vai conseguir entregar tempo essa parada. Ele tá falando de segunda-feira, cara.

**Vinicius Rodrigues:** Olha só. Pois é, cara. Eu eu ia falar isso agora. Eu tô agora tô aguardando o review dos PRs. Eh, a gente tem essa pendência para resolver aí da troca do do da precificação lá do

**Mateus Alcova:** Isso aí dá renda, né?

**Vinicius Rodrigues:** da da confirmada versus informada, mas fora isso, eu tô eu tô livre. Aí você já precisar já quer algum apoio para tentar

**Marcelo Rodrigues (Marcelinho):** É, Vinícius, você pudesse pegar essa daí, porque eu acho que essa de back aí eh é meio cabulosinha também.

**Vinicius Rodrigues:** essa aí?

  
  

### **01:13:40**

  

**Mateus Alcova:** Eu sei qual.

**Vinicius Rodrigues:** Você fala essa da de mudar a renda confirmada ou ou já de asset?

**Mateus Alcova:** Ah.

**Vinicius Rodrigues:** É que tu tu ia pegar de lembra?

**Marcelo Rodrigues (Marcelinho):** A de isso.

**Vinicius Rodrigues:** Se combinou com Deixa eu pegar então e aí tu é melhor que aí assim que eu terminar talvez eu consiga te

**Marcelo Rodrigues (Marcelinho):** Ah, ah, pode ser.

**Vinicius Rodrigues:** apoiar em alguma coisa.

**Marcelo Rodrigues (Marcelinho):** E eu pego a do artistador, então você fala, né?

**Vinicius Rodrigues:** Pera.

**Mateus Alcova:** É, é,

**Vinicius Rodrigues:** E eu eu

**Mateus Alcova:** eu fiquei confuso também.

**Gustavo Bertolino:** É, você poderia me apoiar nessa parte do orquestrador que eu vou implementar,

**Marcelo Rodrigues (Marcelinho):** Ah, aqui

**Gustavo Bertolino:** Marcelinho, e o Vini poderia pegar essa de asset para troca de garantia já para adiantar essas essas essas tarefas, não é isso?

**Vinicius Rodrigues:** vixe, agora agora que agora eu fiquei com força.

**Marcelo Rodrigues (Marcelinho):** é que eu pensei, é que eu pensei assim em adiantar do orquestrador a outra parte, a do desse refluxo aí da troca de plaga.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** tá.

  
  

### **01:14:24**

  

**Vinicius Rodrigues:** então são três iniciativas aqui em paralelo, né? É renda,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** renda confirmada,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** renda informada do GZ e placa. Eu já tô finalizando renda confirmada,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** mas eu só tenho essa pendência para resolver da troca da na comunicação com Pricing lá que tem que trocar da prioridade para confirmada em vez de informada. Resolvi isso aí, eu fico livre de novo. Aí eu vou apoiar aí é melhor apoiar o Gus ou apoiar o Marcelin? Apoiar renda informada ou placa.

**Marcelo Rodrigues (Marcelinho):** Eu acho que é r informada que tava antes,

**Vinicius Rodrigues:** Eu tô pensando se dá para

**Marcelo Rodrigues (Marcelinho):** não era? para gente já fechar isso.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** paralisar alguma coisa. informada Gus for tipo fora orquestrador o que mais que a gente tem para fazer do

**Gustavo Bertolino:** Então, teria aquela questão lá dos do de reabrir

**Vinicius Rodrigues:** backoffice, né,

**Gustavo Bertolino:** o os limitadores lá, né?

**Vinicius Rodrigues:** pô? Cara, verdade, eu foco nisso.

**Gustavo Bertolino:** O porque eu incluí no meu no

  
  

### **01:15:15**

  

**Vinicius Rodrigues:** Eu já já tô com plano aqui. Verdade.

**Gustavo Bertolino:** eu incluí nessa inclusive nessa iniciativa essa tarefa,

**Vinicius Rodrigues:** Não. Sim.

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** É. Não,

**Gustavo Bertolino:** Que você já tinha criado agora.

**Vinicius Rodrigues:** mas faz sentido.

**Marcelo Rodrigues (Marcelinho):** Vamos atualizar a planilha lá.

**Vinicius Rodrigues:** É porque ela ela nasceu na na minha iniciativa porque a gente achou que ia precisar rodar análise de

**Gustavo Bertolino:** Isso. Exato.

**Vinicius Rodrigues:** crédito, mas aí eu pausei porque não precisava mais. Mas pra tua precisa.

**Gustavo Bertolino:** Mas agora agora vai precisar.

**Vinicius Rodrigues:** Aí eu retomo não. Bom ponto. Aí eu dis aí é bom que tu destrava.

**Gustavo Bertolino:** É. E a com relação às dívidas BA 100, cara, eh, a gente tinha falado aqui inicialmente que não precisa reabrir esse step, mas eu entendo que sim, porque assim, eh, se for uma primeira análise de crédito que rodou a mesa e precisou a coletar as dívidas BEM, nesse refluxo, por uma edição de renda, ele vai reabrir a análise de crédito de novo.

**Vinicius Rodrigues:** Uhum.

  
  

### **01:16:04**

  

**Gustavo Bertolino:** E aí o orquestrador não sabe se ele se ele derivou pra mesa ou não. Então eu preciso reabrir esse step lá em Low on products, eu preciso garantir e a ID potência,

**Vinicius Rodrigues:** É isso aí.

**Gustavo Bertolino:** ou seja, ah, já tem débito, já tem dívida bassinho cadastrada, então eu só dou um bypass ali e concluo o step de de bassin retrieval, sabe? Mas eu tenho que ter o step de novo ali naquela cadeia.

**Vinicius Rodrigues:** Tu tem que lançar o step.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** não tem

**Vinicius Rodrigues:** Isso aí. Sim. Isso é isso é verdade.

**Marcelo Rodrigues (Marcelinho):** Boa. Então vamos ver redistribuindo aqui que acho que tá faltando item aqui que

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** seria legal a gente colocar aqui mesmo. Então tarefa de renda, então vamos priorizar o o review, né? E a gente fecha a tarefa de renda.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Aí que que tem aqui? Time comercial altera renda na Lap. a validação do Guz,

  
  

### **01:16:57**

  

**Vinicius Rodrigues:** Quer do Gus?

**Marcelo Rodrigues (Marcelinho):** né? Vou ter que colocar aqui, né?

**Vinicius Rodrigues:** Ah, não. Mas é que tem ficou duplicado, né? Esse essa linha com a com lá de baixo.

**Marcelo Rodrigues (Marcelinho):** Eh, tá ali,

**Vinicius Rodrigues:** Excluir essa linha daí.

**Marcelo Rodrigues (Marcelinho):** eh,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** eu não entendi essa.

**Vinicius Rodrigues:** hã,

**Marcelo Rodrigues (Marcelinho):** Time comercial altera lá pelo sistema, valida a renda e faz análise de crédito. É mesmo,

**Vinicius Rodrigues:** é a mesma coisa.

**Marcelo Rodrigues (Marcelinho):** tá duplicado.

**Vinicius Rodrigues:** По

**Marcelo Rodrigues (Marcelinho):** Que esse número três aqui que eu não entendi.

**Mateus Alcova:** Acho que é uma separação de tarefas mesmo.

**Marcelo Rodrigues (Marcelinho):** É ordem.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Tanto três aqui. Putz. Enfim.

**Mateus Alcova:** É,

**Gustavo Bertolino:** Ah.

**Mateus Alcova:** ficou confuso.

**Marcelo Rodrigues (Marcelinho):** Eh, atualiz tarefa de renda, endereço já tá completo. Garantia. Opa, pode falar.

**Vinicius Rodrigues:** não, falei, desculpa, falei check aí, mas tá de desculpa.

**Marcelo Rodrigues (Marcelinho):** Ah, beleza.

  
  

### **01:17:42**

  

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** Eh, garantia. Time comercial altera a placa do veículo e faz reanálise, né? Isso. Então é que é esse aqui é o Isso aqui é o é o nome aqui, né? Certo?

**Mateus Alcova:** Sei.

**Marcelo Rodrigues (Marcelinho):** Aí, Láp, o que que a gente tem que alterar? Que que era a alteração da lap? É gravar na lap, né? Não, que que é na lap?

**Vinicius Rodrigues:** Na LP, a Lápis não precisa fazer nada, né?

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** É Luan Products que você vai ter que ter esse esse recurso para poder validar e substituir o asset na Lap.

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Acho que a Láp acho que não precisa, né?

**Marcelo Rodrigues (Marcelinho):** é,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** então eu não entendi porque que esse item de lap que é esse que estava com você, Mar de Lap. Lap tava laper placa. Aí ficou meio genérico. Acho que a gente não atualizou o nome, ficou confuso.

  
  

### **01:18:38**

  

**Marcelo Rodrigues (Marcelinho):** Você tá fazendo só o front,

**Mariana Munari:** Hum.

**Marcelo Rodrigues (Marcelinho):** não é?

**Mariana Munari:** É o front,

**Marcelo Rodrigues (Marcelinho):** Front BFF.

**Mariana Munari:** o BFF.

**Gustavo Bertolino:** Так.

**Mariana Munari:** Acho que o, acho que o Renan foi alterar ele, talvez não completou, não sei.

**Vinicius Rodrigues:** Como que a Mari já tá fazendo BFF sem o recurso para acionar a substituição da para validar a nova placa.

**Marcelo Rodrigues (Marcelinho):** Então não tá validando ainda.

**Vinicius Rodrigues:** Ah, é só só a casquinha ali.

**Marcelo Rodrigues (Marcelinho):** Ela ela vai só esteja em homem,

**Mariana Munari:** É isso.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** né? Sem validação,

**Vinicius Rodrigues:** tá beleza.

**Marcelo Rodrigues (Marcelinho):** né?

**Mariana Munari:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Mário inclusive não tem não tem validação,

**Mariana Munari:** Isso eu fiz a eh

**Marcelo Rodrigues (Marcelinho):** né? Você simplesmente salva. que a gente falou, né?

**Mariana Munari:** eu fiz aquela criação que eu comentei com você que era para criar um novo as, né? não substituir.

**Mateus Alcova:** อ

**Mariana Munari:** E mais algumas coisas aqui.

**Marcelo Rodrigues (Marcelinho):** Ah, então teve essa alteração aqui de criar um novo asset no BFF.

  
  

### **01:19:28**

  

**Mariana Munari:** Isso é porque lembra que eu perguntei para você se precisava criar um novo ou substituir, né? Aí você falou que só dava para criar um novo. Aí eu fiz, criei uma uma PR também lá no Creditas Lab para eu poder fazer essa criação que não tinha ainda a parte lá, né? Aí eu fiz para não ser o rest, eu fiz o graph lá só para poder fazer essa criação. Aí não sei se é isso, né?

**Marcelo Rodrigues (Marcelinho):** O asset a gente usa um V1 na esteira nova, né?

**Vinicius Rodrigues:** É só ver um.

**Marcelo Rodrigues (Marcelinho):** Ele tem create our update. Ele tem a

**Vinicius Rodrigues:** Pera para alterar aqui informação. Não,

**Marcelo Rodrigues (Marcelinho):** placa não deixa não.

**Vinicius Rodrigues:** a placa não. Placa é identificador único, né?

**Marcelo Rodrigues (Marcelinho):** Então create your update. Então pra gente por isso, porque ele é um identificador único. No V1 eu tinha confundido, eu acho, mas tipo na V0 é essa vársia, então que a gente usa a V1. A V1 ele tem identificador, identificador único.

  
  

### **01:20:24**

  

**Vinicius Rodrigues:** Isso não,

**Marcelo Rodrigues (Marcelinho):** A gente tem que fazer um creator update para depois associar na lap.

**Mariana Munari:** M.

**Vinicius Rodrigues:** se você só é você cria um novo asset, você não atualiza o asset não. Ó, vamos lá. Ou ou ou o asset ou ele já vai existir ou você vai precisar criar.

**Marcelo Rodrigues (Marcelinho):** Isso. Então, create update. Desculpa. Find your crate. Eu falei errado.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Desculpa.

**Vinicius Rodrigues:** boa.

**Marcelo Rodrigues (Marcelinho):** Find your crate. É, desculpa.

**Vinicius Rodrigues:** Mas aí aí aí tem um detalhe,

**Marcelo Rodrigues (Marcelinho):** Eu

**Vinicius Rodrigues:** né? Eh, você vai em qual ideia de de o BFF ter um recurso para validar e aí se tiver OK ele

**Mateus Alcova:** M.

**Vinicius Rodrigues:** chama outro recurso para criar o asset ou o BFF vai chamar um recurso único do LAN Product valida e já cria o asset.

**Marcelo Rodrigues (Marcelinho):** tinha pensado em fazer separado, mas eu acho que é melhor junto, né,

**Vinicius Rodrigues:** É melhor junto.

**Marcelo Rodrigues (Marcelinho):** pra gente não deixar gravar

  
  

### **01:21:06**

  

**Vinicius Rodrigues:** É uma fica isso fica uma coisa, é fica único, né? Viram a regra de validação para você poder fazer aquela atualização.

**Marcelo Rodrigues (Marcelinho):** isso. Tanto que a vai tomar toco também se ela tentar gravar, tipo, no futuro se, ah, eu quero trocar placa,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** não sei o quê.

**Vinicius Rodrigues:** Isso,

**Gustavo Bertolino:** é melhor ficar em longs porque que tu qualquer pron ou ya que cliente que chamar já tem a regra ali centralizada, né?

**Vinicius Rodrigues:** isso é isso é útil, Marcelinho, porque se você deixa a regra de validação fora, o que que impede de por acaso por algum bug você chamar a criação de asset sem validar antes? O bec precisa conhecer essa regra,

**Marcelo Rodrigues (Marcelinho):** Né? Isso.

**Vinicius Rodrigues:** sabe?

**Marcelo Rodrigues (Marcelinho):** Sim. Sen a gente vai chamar duas vezes, inclusive.

**Vinicius Rodrigues:** É, é bom ponto. Isso até garante depotência, né? Se clicar duas vezes ali, a segunda gravação já vai acusar conflito.

**Marcelo Rodrigues (Marcelinho):** Então, Maria, voltando a esse ponto, na verdade é um, sabe, é um find your create, seria o ideal, beleza?

  
  

### **01:22:02**

  

**Marcelo Rodrigues (Marcelinho):** sempre criar um asset, isso tá certo, mas só que acontece, se você tentar criar um asset, ele já existe, ele vai dar pau. Então,

**Mariana Munari:** А Ja.

**Marcelo Rodrigues (Marcelinho):** seria uma ideia de find.

**Vinicius Rodrigues:** Não vai dar. A Mari não tem que se preocupar com isso. A Mari vai, a Mar vai chamar um end point na hora que você clicar no botão cadastrar.

**Marcelo Rodrigues (Marcelinho):** Ah, isso,

**Vinicius Rodrigues:** E esse indep vai trazer se se deu se deu OK ou se deu conflito.

**Mateus Alcova:** Esse de point é de long products.

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** Aí,

**Vinicius Rodrigues:** que vai que vai ser usado na hora que você clica no botão em salvar.

**Marcelo Rodrigues (Marcelinho):** verdade.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** meio que o que a Mara tava fazendo meio que não precisa mais,

**Mateus Alcova:** então não precisa mesmo.

**Vinicius Rodrigues:** né?

**Mariana Munari:** Beleza.

**Marcelo Rodrigues (Marcelinho):** entendi. Tá, é verdade. One products, eh, para gravar.

**Mariana Munari:** Posso posso tirar o da do Creditos Lab, então, né, que eu tinha feito,

  
  

### **01:22:51**

  

**Vinicius Rodrigues:** Boa. É, é, não vai precisar, né?

**Mariana Munari:** tá? Yeah.

**Marcelo Rodrigues (Marcelinho):** Isso. Vocês vão precisar chamar esse end point novo aqui que a gente pode de repente acordar o qual que é o coiso para não te travar. Qual que é o a interface?

**Mariana Munari:** بس

**Marcelo Rodrigues (Marcelinho):** E aqui é chama, né? Sh,

**Vinicius Rodrigues:** A gente tava falando ontem, né, do do duas chains que roda análise de crédito. Aí que vai virar confusão. Agora pode acontecer isso, né? Eh, mudança de placa, roda análise de crédito, mudança de renda,

**Marcelo Rodrigues (Marcelinho):** é mesmo,

**Gustavo Bertolino:** Mm.

**Marcelo Rodrigues (Marcelinho):** é mesmo, hein? Ih, rapaz.

**Vinicius Rodrigues:** cara. É doideira, hein?

**Mateus Alcova:** Eh, Eh

**Marcelo Rodrigues (Marcelinho):** Se ele mudar a placa, a gente vai precisar acumular. Mas sabe o que eu tava pensando nisso? Sabe como é que dá para resolver? eh colocando, trocando essa essas aí por por uma classezinha lá de sujo ou não.

  
  

### **01:24:07**

  

**Marcelo Rodrigues (Marcelinho):** À vezes a gente mexer lá direto na e mandar rodar porque ele olha uma vez só. Aí só tem uma instância de classe lá que é só uma que consegue rodar e o sinal de refluxo fica preparado dentro dela mesmo. Mas enfim, a gente vai ter que ver aqui. Por isso que eu queria logo tocar essa parte aqui, porque acho que eu mais tem só o orquestrador. Então essa validação aqui, cara, eu acho que vale a gente ir 100 por enquanto, que senão não vai dar tempo.

**Vinicius Rodrigues:** Uhum. É, não vai aberto. E aí, até porque, cara, eh, eh, a edição é feita por uma pessoa só, né, com consultor comercial, pô. Ele não vai,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** ele não vai ficar fazendo essa zona com a com a lapando renda, correndo, alterando placa, saber? Eh, vai ser um corn case aí,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** mas depois a gente pensa de como evitar isso.

**Marcelo Rodrigues (Marcelinho):** É exato. É, a gente pode, é, pode simplesmente, é, é, não pode simplesmente não.

  
  

### **01:25:06**

  

**Vinicius Rodrigues:** Inclusive, cara, ontem, ontem a gente tava brincando de, pô, o Gans não vai dormir pensando nisso, né? Ontem eu tava deitado,

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** eu falei assim: "Caramba, por que que a gente não faz o seguinte, ó? quando começar a você, você você orquestrad eh abriu abriu eh passou da da escola de oferta, manda um eh cria um step de pending dizendo que você pode eh atualizar dados relacionados à análise de crédito. Quando quando a gente iniciar chain, pô, trava esse cara, a gente já manda um sinal travando e o front usa isso toda hora para controlar se ele pode editar informação ou não. Então, por exemplo, se você tentasse editar a placa enquanto tivesse rodando a chain, que tem relação com crédito,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** você saberia que não pode,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** porque o alcador já deu um sinal dizendo que tá naquela fase de análise de crédito, né?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** De análise.

**Marcelo Rodrigues (Marcelinho):** mas sempre gravando pro Long Products

**Vinicius Rodrigues:** Sempre gravando por L. Quem gravando por L Products?

  
  

### **01:26:01**

  

**Marcelo Rodrigues (Marcelinho):** todo mundo. Então, a gente tem que centralizar a gravação da LAP para não permitir ninguém gravar. Só Lan Prodia gravar para ter essa regra.

**Vinicius Rodrigues:** Não, mas que não precisa, né? Porque assim que a gente começar a a reagir à edição que você acabou de fazer, eu já eu já eu já lanço eu já lanço um sinal dizendo que tá pendente, que tá a análise cr tá rodando. Aquela step que tava aberta, agora ela tá fechada, você não pode mais editar nada que envolva análise de crédito. Depois que eu terminar a minha chain que que de crédito, aí eu mando outro sinal reabrindo a step e eu aí o backofice sabe toda hora se tá aberto ou fechado. Aberto ou fechado. Mas outro é só,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** é só um,

**Marcelo Rodrigues (Marcelinho):** entendi. Então,

**Vinicius Rodrigues:** é,

**Marcelo Rodrigues (Marcelinho):** mas eh tem que fazer esse get ali, né?

**Vinicius Rodrigues:** é, tem,

**Marcelo Rodrigues (Marcelinho):** Tem que fazer esse gatinhozinho.

**Vinicius Rodrigues:** é, teria que ter o get, um get pelo menos no back end, né?

  
  

### **01:26:47**

  

**Vinicius Rodrigues:** Opa, pera. Ah, aí que entendi seu ponto. A tela pode estar desatualizada quando a gente mandar o back, ainda tem que capturar. Opa,

**Marcelo Rodrigues (Marcelinho):** É isso aí.

**Vinicius Rodrigues:** você não pode alterar não. Tá, tá bloqueado. É loucura. Mas vamos, vamos, vamos,

**Mateus Alcova:** Что?

**Vinicius Rodrigues:** vamos em frente.

**Marcelo Rodrigues (Marcelinho):** Central.

**Vinicius Rodrigues:** Toca aí.

**Marcelo Rodrigues (Marcelinho):** ação. É, é outro problema. Eh, então vamos voltar aqui. L products. L products a gente tem que criar o end point. Então, criar end point para gravar a placa. Deixaremos usar a validação para V2, tá? Vou falar assim, ó. V1 seria agora pra gente entregar ali em segunda. V2 é logo na sequência. E aqui a gente precisa combinar com tá com comercial para validar a placa na mão para continuar na mão adiciona end point para gravação da placa. Aciona essa, adiciona end point aí back orquestrador para reabrirs curso.

  
  

### **01:27:58**

  

**Marcelo Rodrigues (Marcelinho):** A identificação de lead stop return era que eu tava fazendo aqui, ó. Mas é, mas aí já tá em cima, né? Acho que são só essas atividades, certo? Que acho que a gente pode remover, né?

**Gustavo Bertolino:** Então, a validação se existe aquela placa ou não, vai ser feito manualmente, mas a gravação vai ser feita ali já nessa primeira eh nessa nesse primeiro

**Marcelo Rodrigues (Marcelinho):** na na primeira versão não vai nem validar que você falar de placa, ele tá enfiando lá dentro.

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** Essa ideia que eu pensei, porque senão não vai dar tempo, entendeu? Se é para deixar uma coisa cair, é melhor deixar essa validação cair, porque a gente não pode deixar o esse aqui cair, entendeu? É só por ordem assim de como que a gente vai fazer as coisas pra gente garantir que segunda-feira a gente vai conseguir ligar a parada.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Então é melhor deixar por último a questão da validação. Se dá para entregar, perfeito. Se não der, galera, vai validando na mão aí que a gente já tá fazendo a validação aqui.

  
  

### **01:28:57**

  

**Marcelo Rodrigues (Marcelinho):** Mas a gente já pode ligar, entendeu? Eu acho que isso ajudaria, mas claro, a gente vai tentar fazer a parada. Então acho que é isso, né? Se vocês verem mais alguma coisa que falta, criar end point para gravar a placa. A gente deixa a validação para segundo ponto. Front BFF point para gravação da placa. Back reabre. Isso aqui sempre fica bem. Eu acho que chegaram meus móveis,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** eu vou ter que parar aqui para receber.

**Vinicius Rodrigues:** Não, vai lá, vai lá.

**Gustavo Bertolino:** อ

**Marcelo Rodrigues (Marcelinho):** Mas acho que é isso.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Vinicius Rodrigues:** Fechou.

**Marcelo Rodrigues (Marcelinho):** A gente depois quando a gente diz

**Vinicius Rodrigues:** Ô ma, tirar uma dúvida.

**Mateus Alcova:** Le sim

**Vinicius Rodrigues:** Você você já você você já tá puxando a parte de corrigir o da o corrigir para não vir a informação, a renda confirmada da person anterior?

**Mateus Alcova:** eh, Uh.

**Vinicius Rodrigues:** Yeah.

**Mateus Alcova:** É, ainda não antes disso, eh, puxar a renda confirmada pro pro pro proposal play, né?

  
  

### **01:30:08**

  

**Mateus Alcova:** Você tá falando?

**Vinicius Rodrigues:** É, então pera. Eh, tem é que tem um ponto, né? A gente quer na lá na lá no prop lá no no low application proposal, na hora de chamar pricing, eh, passar a renda confirmada, se ela existir, caso contrário a informada. Isso para isso,

**Mateus Alcova:** Isso,

**Vinicius Rodrigues:** mas para fazer isso, a gente tem que corrigir esse bug aí primeiro de que para não ter resquíço de uma peça anterior.

**Mateus Alcova:** isso,

**Vinicius Rodrigues:** Aí você já tá puxando esse ponto ou não?

**Mateus Alcova:** isso. Eh, ainda não, não tô vini. Eh, foi decidido agora de manhã. O Henrique respondeu lá toda a trad. Aí, finalizando aqui, eu vou organizar tudo e ver os próximos passos, sabe? Eh, essa acho que você quis dizer até da da alteração da low application, né,

**Vinicius Rodrigues:** Dá, dá lá.

**Mateus Alcova:** de exaço da LAP,

**Vinicius Rodrigues:** Isso aí.

**Mateus Alcova:** né? Eh, não, ainda tô refinando isso como irei fazer, sabe?

**Vinicius Rodrigues:** Boa. Acho que isso isso é mais importante até mesmo do que do do do antes de

  
  

### **01:31:06**

  

**Mateus Alcova:** Sim.

**Vinicius Rodrigues:** poder de poder

**Mateus Alcova:** antes da última tarefa ali de do propos pleno utilizar daí a confirmada, né?

**Vinicius Rodrigues:** é até é ela até mais importante do que a do que a sincronização da renda confirmada nas políticas também.

**Mateus Alcova:** Ah, legal.

**Vinicius Rodrigues:** Garantir uma uma peção, uma peção, vá, uma peção limpa é é mais importante agora, né?

**Mateus Alcova:** Sim. Ah, dá para ir em paralelo, né? Eh,

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** tipo,

**Vinicius Rodrigues:** essa essas dá só só de só a de proposo que não rola.

**Mateus Alcova:** é a minha, a Isso é por isso que eu mantive em code review e tal e testei, sabe? Já tá em code review essa essa parte,

**Vinicius Rodrigues:** Quer Aham.

**Mateus Alcova:** entendeu?

**Vinicius Rodrigues:** As a parte do da da política de inenção.

**Mateus Alcova:** Isso da isenção,

**Vinicius Rodrigues:** Ah, perfeito.

**Mateus Alcova:** só a isenção e não mais paraa frente na Ah,

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** como que chama mesmo?

**Vinicius Rodrigues:** a de análise automática do comprovante,

**Mateus Alcova:** na análise de comprovante.

**Vinicius Rodrigues:** né?

**Mateus Alcova:** Isso.

  
  

### **01:31:59**

  

**Mateus Alcova:** Não posso esquecer do comprovante.

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** Isso mesmo.

**Vinicius Rodrigues:** E aí,

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** você quer quer paralelizar isso ou ou você já vai focar na na correção da da Pon?

**Mateus Alcova:** cara, eu acho que legal, eh, se der, se der para fazer isso, porque, por exemplo, eu tenho algumas dúvidas de como a gente vai fazer essa limpeza eh na low application,

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** você entende? Tipo,

**Vinicius Rodrigues:** Вот.

**Mateus Alcova:** mais por falta de contexto mesmo ali, acho que vai ser interessante a gente definir.

**Gustavo Bertolino:** É, acho que isso é basicamente criar uma person, eh, uma versão nova, né?

**Mateus Alcova:** É um, é, a gente usa V1, né? Então, seria o problema é que o put ele ele realmente, enfim, tem que ver. Eu vou até rever o documento que o Aurélio criou lá e sobre as diferenças V1, V2 e tá bem alinhado com isso, sabe?

**Vinicius Rodrigues:** Mas é, mas é porque eu não sei se tem um é porque não tem um não tem um end point em person que que te dá Yeah.

  
  

### **01:32:59**

  

**Vinicius Rodrigues:** uma uma versão nova de tudo, uma versão limpa. Eh, por isso que a aí a gente tentou fazer isso meio que sobrescrevendo todas as informações,

**Gustavo Bertolino:** Eh

**Vinicius Rodrigues:** mas algumas, pelo jeito, não você não você não sobrescreve se ela tiver ausente na requisição que você faz, que é o que aconteceu com o renda, né? A gente não a gente não tem a gente não tem como mandar nu pra renda confirmada.

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** Aí a gente a gente falou assim: "Ah, vamos tirar da lista para ver se a lista volta só com o que eu mandei, mas na verdade não, ele mescla com o que tá no banco." Aí é,

**Gustavo Bertolino:** Aham. Ele faz um pet dentro do put. Então,

**Mateus Alcova:** É,

**Vinicius Rodrigues:** ficou muito zoado.

**Mateus Alcova:** tipo, ele mesclou.

**Vinicius Rodrigues:** É.

**Mateus Alcova:** Eh, eu acho que é mais definir como a gente vai fazer isso. Então,

**Vinicius Rodrigues:** Será que seria será que seria eh

**Mateus Alcova:** ah,

**Vinicius Rodrigues:** ruim? É, mas aí é zoado, né?

**Gustavo Bertolino:** zerar tudo.

  
  

### **01:33:49**

  

**Vinicius Rodrigues:** Mas não tem como zerar as usar, mandar para zero.

**Gustavo Bertolino:** É, a lista continua com os valores lá,

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** mas eu tô atualizando esses valores que vão permanecer lá.

**Mateus Alcova:** cara, eh, esse é um problema, Gas, porque o Lead, ele já preencheu vários dados. antes de chegar na nossa esteira, né? Ele preencheu aquela pré-esteira dele ali de de auto equity, né? O lead form ali em si, né?

**Vinicius Rodrigues:** Mas o G tá falando de zerar a renda, né?

**Gustavo Bertolino:** Isso, zerar só a renda,

**Mateus Alcova:** Ah, só a renda,

**Vinicius Rodrigues:** A renda.

**Mateus Alcova:** desculpa, entendi.

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** isso que é o campo que a gente tem tá interessado em realmente deixar ele na estaca zero,

**Mateus Alcova:** E não,

**Vinicius Rodrigues:** é.

**Mateus Alcova:** isso,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** perfeito, foi mal.

**Vinicius Rodrigues:** eh eh inclusive tem uma separação aqui, né, que eh da eh dados pessoais de fato, boa parte deles são reutilizáveis,

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** só que renda confirmada tem mais a ver com a proposta em si.

  
  

### **01:34:43**

  

**Vinicius Rodrigues:** Inclusive, talvez renda confirmada talvez não deveria estar dentro da lápis, sabe? Porque é uma coisa da da da proposta, por exemplo, score o scorasa hoje tá na pson. Eh, eu mas eu não, eu não eu não deveria eh receber um score de de um de um lead, porque o score pode tá totalmente diferente, sabe? Essas coisas que é da da que é da Loan, que a gente deveria ter na Loan, sabe?

**Mateus Alcova:** Sim,

**Vinicius Rodrigues:** Deixar a peça com dados pessoais,

**Mateus Alcova:** cara.

**Vinicius Rodrigues:** porque aqueles dados não mudam, mudam com o tempo, mas eh mas são dados dele, né?

**Mateus Alcova:** Nossa, a gente teria até o versionamento da própria LP, né? Claro, na person tem também,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** né? Mas tipo, ficaria bem explícito que é para aquele momento ali da Lap, né? Faz sentido,

**Vinicius Rodrigues:** Ah,

**Mateus Alcova:** cara.

**Vinicius Rodrigues:** pois é. Mas acho que foi uma decis. É,

**Mateus Alcova:** É, não sei também, mas é,

**Vinicius Rodrigues:** boa,

**Mateus Alcova:** eu acho que esse tá claro que é muito importante, sabe, Vini?

  
  

### **01:35:35**

  

**Vinicius Rodrigues:** boa,

**Mateus Alcova:** É, é mais essas indefinições e tudo que o Renato trouxe ali,

**Vinicius Rodrigues:** boa.

**Mateus Alcova:** mas eu acho que foi falta de contexto mesmo, né? De tipo, pô, a gente tá numa edição de dados agora. Eh,

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** e aí eu falei: "Pô, então será que é um caminho errado que a gente tá tomando aqui?" Até o pessoal de o Henrique lá de 10 respondeu também. Mas eu vou fechando a reunião aqui. Eu vou reunir o que a gente conversou e já deixa que eu tento refinar. Legal, então, a application.

**Vinicius Rodrigues:** Beleza, pode ir lá.

**Mateus Alcova:** Eh, beleza.

**Vinicius Rodrigues:** Boa. Então é isso. Vamos tentar sair do outro lado ainda. Ainda hoje, né?

**Mateus Alcova:** É, a gente tenta se se planejar ou se você achar melhor,

**Gustavo Bertolino:** Так.

**Mateus Alcova:** se quiser pegar L application e eu pego de já preparo uma PR do propos sabe, para pegar o confirmado e deixo quietinho lá.

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** Posso ir avançando nessa linha também,

  
  

### **01:36:30**

  

**Vinicius Rodrigues:** Pô,

**Mateus Alcova:** Vini?

**Vinicius Rodrigues:** você que sabe o que você que que é mais confortável com o quê?

**Mateus Alcova:** Eh, po, pode pegar a lap, acho que você tem muito mais contexto. Eh, e aí eu daí eu depois eu vejo como você resolveu. Acho que daí eu aprendo com esse processo.

**Vinicius Rodrigues:** Pode ser,

**Mateus Alcova:** Pode ser?

**Vinicius Rodrigues:** pode ser. Fechou.

**Mateus Alcova:** Fechou?

**Vinicius Rodrigues:** Eu vou tentar tirar esse bloque.

**Mateus Alcova:** Então,

**Gustavo Bertolino:** Tá?

**Mateus Alcova:** beleza.

**Gustavo Bertolino:** Então eu sigo no orquestrador aqui pra cadeia de renda e pego aquela tarefa também do do de reabrir os limitadores dele,

**Vinicius Rodrigues:** Pode ser, pode ser.

**Gustavo Bertolino:** porque você vai

**Vinicius Rodrigues:** Mas você você, por exemplo, mas eh quando que você acha que você vai chegar nessa nessa etapa de precisar de reabrir a o credit análisis? Você ainda vai você ainda vai passar pelo orquestrador, ainda vai passar pelas telas do backofice, né?

**Gustavo Bertolino:** exato. É, não vai, não vai ser, não vai ser tão cedo mesmo, mas também, tipo,

**Mateus Alcova:** Work.

  
  

### **01:37:21**

  

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** também não é uma coisa que eu vou demorar tanto,

**Vinicius Rodrigues:** mas é sim,

**Gustavo Bertolino:** mas assim, acho que dá para dá para segurar um pouco essa essa tarefa. Eu não vou, eu não vou trabalhar nela imediatamente. Vou focar no orquestrador para ter o,

**Vinicius Rodrigues:** sim.

**Gustavo Bertolino:** a cadeia de steps ali e conseguir fazer o a validação edit, né,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** que é bater lá no backoffice alteração e ver as reações aqui no no orquestrador. É, esse é o meu foco hoje.

**Vinicius Rodrigues:** Ah, não,

**Gustavo Bertolino:** Agora questão dos limitadores,

**Vinicius Rodrigues:** fechou.

**Gustavo Bertolino:** eu não vou pegar por agora.

**Vinicius Rodrigues:** Ah, não. Beleza. A gente o quem quem destravar primeiro a gente se alinha e pega.

**Gustavo Bertolino:** Pronto, fechou.

**Vinicius Rodrigues:** Vamos assim.

**Mateus Alcova:** Perfeito,

**Gustavo Bertolino:** Beleza.

**Mateus Alcova:** mano.

**Vinicius Rodrigues:** Boa,

**Mateus Alcova:** Perfeito.

**Vinicius Rodrigues:** pô. Valeu, gente.

**Gustavo Bertolino:** Valeu, pessoal.

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** Tem mais coisas.

**Mateus Alcova:** gente.

**Gustavo Bertolino:** Braho.

**Mateus Alcova:** Até mais aí, então. Valeu,

**Vinicius Rodrigues:** Valeu,

  
  

### **A transcrição foi encerrada após 01:38:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr