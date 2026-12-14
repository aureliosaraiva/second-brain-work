# **ð Observações**  

 nov. 5, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMDVUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?usp=drive_web&tab=t.77e5r6xkvmiv) 

  
  

### **Resumo**

Revisão de arquitetura e validação de tokens com alinhamento sobre estratégias de entrega de dados.  
  
**Verificação de Renda e Tokens**  
Validada a verificação de renda mínima no Pricing e a propagação correta de tokens de usuário entre sistemas.  
  
**Arquitetura de Edição de Propostas**  
Debateu-se o uso de steps segregados para edição de dados visando conversão, aceitando débito técnico temporário.  
  
**Planejamento de Entregas Mínimas**  
Definida a separação da entrega de dados e o adiamento de demandas complexas do garantidor para refatoração futura.

  
  

### **Decisões**

## **Alinhada**

  - **Reaproveitamento de grupo de crédito** O grupo de crédito configurado para regras de permissões do backoffice será reaproveitado para as regras de escrita e leitura das requisições.
  - **Quebra de entregas com steps separados** As entregas de alteração de dados serão quebradas e enviadas para produção utilizando steps separados para cada tipo de dado alterável.
  - **Descarte do uso de DIF** A abordagem baseada em DIF será descartada no orquestrador por questões arquiteturais.
  - **Manutenção temporária de regra no front-end** A regra de emissão do step completed ficará inicialmente no front-end para agilizar a entrega, registrando-se um débito técnico para futura refatoração.
  - **Sequenciamento da entrega mínima de dados** A equipe alinhou a execução da entrega mínima focada inicialmente nos dados pessoais, isolando o ADR para um momento posterior.
  - **Estratégia de reabertura no orquestrador** Ficou acordado que o orquestrador aguardará a conclusão de steps vigentes para executar o refluxo e reabrir etapas afetadas por modificações de dados.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Lançar PR: Realizar o lançamento da PR de correção posteriormente.
  - \[Vinicius Rodrigues\] Investigar propagação: Analisar a perda da referência do usuário inicial durante a propagação de requisições entre backoffice e proposal. Garantir que a cadeia de chamadas mantenha os tokens de segurança corretamente.
  - \[Vinicius Rodrigues\] Testar permissões: Executar testes assertivos para validar o controle de permissões no ambiente de estágio. Implementar as travas de segurança necessárias em estágio para espelhar o comportamento de produção.
  - \[O grupo\] Criar Spike Refatoração: Criar um item no backlog para o refatoramento futuro da lógica de negócio que atualmente está no front-end para o sistema Long Products, visando eliminar o débito técnico.
  - \[Marcelo Rodrigues (Marcelinho)\] Consultar Aurélio: Validar a proposta de arquitetura para a centralização da regra de negócio com o colega Aurélio.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar Pull Request: Ajustar o Pull Request para realizar apenas a entrega dos dados pessoais.
  - \[Marcelo Rodrigues (Marcelinho)\] Reabrir step de residência: Desfazer o step de residência para permitir a reabertura e análise correta.
  - \[Luiz Morais\] Pausar garantidor: Colocar o garantidor em pausa enquanto se realiza a análise de dados.
  - \[O grupo\] Criar step no application: Criar o segundo step dentro do application.
  - \[O grupo\] Diagramar regras de fluxo: Diagramar as regras de fluxo de negócio para facilitar a análise de efeitos colaterais.
  - \[Marcelo Rodrigues (Marcelinho)\] Reabrir proposal: Reabrir o step de proposal para garantir a consistência dos dados.
  - \[Luiz Morais\] Analisar garantidor: Realizar a análise para solicitar o step de edição de dados do garantidor.
  - \[Luiz Morais\] Analisar placa: Realizar a análise para solicitar o step de edição de dados da placa.

  
  

### **Detalhes**

**Verificação de Renda Mínima em Pricing**: Vinicius Rodrigues levantou a necessidade de garantir o funcionamento em produção de uma verificação de renda mínima realizada pelo sistema de Pricing, que atua como um gate para requisições disparadas pelo grupo de crédito. Marcelo Rodrigues (Marcelinho) questionou se essa verificação seria responsabilidade da LAP, ao que Vinicius Rodrigues esclareceu que acabou ficando em ambas as pontas. Luiz Morais apontou que a renda mínima possui relação com a proposta e pode sofrer alterações conforme a proposta, corroborando que o Pricing realiza essa consulta. Marcelo Rodrigues (Marcelinho) explicou que existe uma sobrescrita (override) onde o time de crédito consegue ajustar os valores gerados pelo motor, tornando a preocupação do Pricing válida para evitar burlar políticas de crédito ([00:00:59](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.qbimffpkjb3)).

-----

**Propagação de Tokens e Identidade de Usuário**: Vinicius Rodrigues discutiu a importância de testar em produção para verificar se a propagação do grupo de crédito ocorre corretamente ao longo do fluxo que sai do backoffice, passa pelo proposal e chega ao Pricing ([00:01:45](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.k5gj8658z20)). Marcelo Rodrigues (Marcelinho) pontuou que o processo depende do Microsoft Toolkit e de seu interceptor para enviar o cabeçalho de segurança. Caso algum sistema faça uma requisição externa e esqueça de incluir o interceptor, o nome de usuário principal (initial user) é perdido, pois o sistema diferencia o usuário inicial do usuário atual ([00:02:44](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.1cyhhv89x6ab)).

-----

**Configuração de Permissões e Grupos de Crédito**: Marcelo Rodrigues (Marcelinho) questionou sobre a manutenção e o travamento do grupo de crédito no Kong. Vinicius Rodrigues esclareceu que é utilizado o mesmo grupo configurado para permissões dentro do backoffice. Gustavo Bertolino corrigiu que o controle não é feito pelo Kong, mas por um repositório separado chamado authorizations, embora o Kong utilize suas próprias configurações padrão ([00:03:23](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.y94vasqu9jh8)). Vinicius Rodrigues destacou que o grupo fica atado à conta da pessoa através do sistema do GoToit, tornando-o reaproveitável para qualquer uso do token ([00:04:08](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.g130tfpqcqfb)).

-----

**Validação de Permissões em Ambiente de Stage**: Marcelo Rodrigues (Marcelinho) questionou quem valida se a pessoa possui o grupo necessário, apontando vulnerabilidades se o endpoint estiver exposto no front-end ou em requisições externas. Gustavo Bertolino indicou que a validação ocorre até o nível do BFF e que o gateway também poderia realizar tal verificação ([00:04:49](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.njgc067u20tq)). Vinicius Rodrigues admitiu que em ambiente de stage as permissões amplas dão uma falsa sensação de funcionamento, concordando em realizar testes mais assertivos. Marcelo Rodrigues (Marcelinho) sugeriu replicar a trava de permissão em stage para testes adequados, exigindo cadastro em grupos específicos ([00:05:37](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.5z2aqsp6h4ta)).

-----

**Propagação de Tokens no Fluxo de Proposta**: Vinicius Rodrigues expressou preocupação quanto à requisição do backoffice para o proposal, onde não havia o Toolkit, levantando dúvidas sobre a propagação do usuário inicial. Mateus Alcova observou que o proposal utiliza GraphQL e security contact, o que propaga o usuário inicial automaticamente. No entanto, Vinicius Rodrigues pontuou que o proposal foi construído via REST desde o início, exigindo a propagação manual do token nesse canal, conforme apontado por Mateus Alcova ([00:07:07](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.ls4eqsmpun8k)). Vinicius Rodrigues comprometeu-se a garantir o funcionamento correto dessa propagação ([00:07:57](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.2vam3uepcgsd)).

-----

**Proposta de Quebra de Entregas para Edição de Propostas**: Marcelo Rodrigues (Marcelinho) sugeriu quebrar as entregas e enviá-las para produção com o stage ativado para avaliar o comportamento do botão de edição ([00:07:57](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.2vam3uepcgsd)). Após alinhamento posterior à daily, Marcelo Rodrigues (Marcelinho) explicou que existem dois grupos de dados alteráveis na tela: dados pessoais (data de nascimento e nome do titular) e dados complementares (endereço residencial) ([00:08:43](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.6w7hbs4tl2ky)). A alteração de endereço pode impactar o comprovante de residência e disparar novamente a validação de isenção, gerando atrito na conversão do cliente caso seja utilizado um único passo (step) unificado ([00:09:31](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.135f2fklkypp)).

-----

**Comparação com Fluxos de Reabertura de Tarefas de Backoffice**: Gustavo Bertolino comparou a situação ao comportamento atual do proposal, onde edições sensibilizam o diff e reabrem a formalização, gerando reabertura de tarefas e reclamações do time de backoffice por retrabalho ([00:10:19](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.oulpnp1z4ivf)). Marcelo Rodrigues (Marcelinho) argumentou que o problema reside na falta de inteligência da política de crédito, que deveria reconhecer aprovações anteriores por meio de bypass ([00:11:51](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.3maun3max2lc)). Gustavo Bertolino e Luiz Morais concordaram que reabrir tarefas desnecessariamente gera retrabalho e impacto na conversão ([00:12:27](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.idxjh6tme0rr)), reforçando a necessidade de separar os fluxos ([00:13:18](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.508h7ipf79ym)).

-----

**Análise de Refluxos e Criação de Novos Steps**: Mateus Alcova sugeriu utilizar um fluxo de refluxo com um reason ID para gerenciar a experiência do cliente ao solicitar novos comprovantes ([00:15:00](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.w7ti5l8clcz3)). Marcelo Rodrigues (Marcelinho) esclareceu que no sistema não existe atualização de step, mas sim a criação de um novo (create) sobreposto com marcação de motivo ([00:16:04](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.74nywni57ssa)). Vinicius Rodrigues recapitulou as opções de criar novos steps específicos por tipo de alteração ou realizar um refluxo para o início, o que refaria tarefas irrelevantes. Marcelo Rodrigues (Marcelinho) confirmou que a solução adotada será por step específico (como coleta de dados pessoais e de residência) para evitar acionamentos incorretos ([00:16:47](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.izwmpjcjrf0o)).

-----

**Debate sobre o Uso de Diff versus Steps no Orquestrador**: Gustavo Bertolino questionou o motivo de não utilizar o diff para reabrir os steps automaticamente. Marcelo Rodrigues (Marcelinho) explicou que utilizar o diff aumentaria a complexidade do orquestrador e exigiria que testadores conhecessem a LAP, seguindo diretrizes alinhadas com Aurélio ([00:18:29](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.nc8hd3xobr3m)). A estratégia adotada optou por abandonar o diff para novos casos e utilizar steps de controle, onde a emissão de um sinal de conclusão (completed) pelo front-end indica ao orquestrador que houve alteração ([00:20:45](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.53339vl7z4h6)).

-----

**Desafios Arquiteturais na Emissão de Sinais de Conclusão**: Vinicius Rodrigues questionou como o orquestrador saberia qual step abrir especificamente ao receber um sinal genérico de conclusão ([00:22:10](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.953jkrgw5wqc)). Marcelo Rodrigues (Marcelinho) e Luiz Morais apontaram que a responsabilidade de emitir o sinal específico acaba vazando para o front-end, gerando um vazamento de domínio ([00:25:58](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.njgmv2ryikkh)). Marcelo Rodrigues (Marcelinho) alertou sobre o risco de esquecimentos na emissão do completed pelo front-end, diferentemente do diff que opera de forma automática ([00:26:50](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.j1jtqhpe3cs5)).

-----

**Avaliação de Débito Técnico e Soluções Temporárias**: Luiz Morais ponderou que, devido ao prazo apertado e à prioridade de conversão, a opção de utilizar steps específicos agora, aceitando um débito técnico temporário para refatoração futura, é viável ([00:27:38](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.75jsi99283xf)). Vinicius Rodrigues concordou que a solução com steps é mais rápida para o canal web, embora não seja escalável a longo prazo ([00:28:38](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.gyp7aqprm91v)). Marcelo Rodrigues (Marcelinho) destacou que transferir a lógica para o orquestrador violaria o desacoplamento arquitetural em relação às aplicações de domínio ([00:29:23](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.5qsvj6zeabqa)).

-----

**Discussão sobre Centralização de Regras no Orquestrador ou BU**: Gustavo Bertolino e Luiz Morais debateram se o orquestrador deveria manipular domínio ou apenas fluxo ([00:30:22](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.f76vvirkp9zu)). Marcelo Rodrigues (Marcelinho) argumentou que regras de campos e semânticas de alteração pertencem ao domínio da BU (Long Products), e não ao orquestrador ([00:31:05](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.lytvj77ydf4l)) ([00:32:28](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.chalqgg3iktf)). Gustavo Bertolino ponderou sobre como a BU notificaria o orquestrador caso o diff ficasse centralizado no sistema da BU ([00:33:17](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.gvjm7esogmr4)). Luiz Morais sugeriu a utilização de um spike para investigar melhor a arquitetura após a entrega inicial ([00:34:10](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.ypprofdyql7j)).

-----

**Emissão de Eventos pelas Plataformas e Reação das BUs**: Vinicius Rodrigues propôs que as próprias plataformas emitissem eventos de alteração de dados para notificar os sistemas interessados, eliminando a dependência do front-end ([00:36:22](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.hcjacuhpbwth)). Marcelo Rodrigues (Marcelinho) argumentou que as aplicações (low, person, asset) operam de forma independente e carecem de um hub centralizador ou guarda-chuva ([00:37:26](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.a6xxvhmfywpu)) ([00:38:51](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.9u7a0oemktvi)). Luiz Morais e Gustavo Bertolino analisaram que a BU interessada poderia escutar os eventos da plataforma, cruzar com o diff e notificar o orquestrador ([00:41:59](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.2po9fewohimd)).

-----

**Granularidade de Steps e Análise de Processos**: Marcelo Rodrigues (Marcelinho) defendeu a manutenção de steps segregados (como coleta de dados pessoais e de residência), pois facilitam análises futuras de processos (process mining) via inteligência artificial ao mapear inícios e términos ([00:43:53](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.gw7vbmivz5jn)). Vinicius Rodrigues e Gustavo Bertolino discutiram a necessidade de a BU cruzar o evento da LAP com o diff de person para identificar alterações específicas ([00:45:13](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.fcrpq8kcnwh)). Marcelo Rodrigues (Marcelinho) sugeriu consolidar essa visão e consultar Aurélio posteriormente ([00:46:37](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.bte1n0vvxsx1)).

-----

**Deliberação sobre Entrega Imediata e Refatoração Futura**: Luiz Morais defendeu que a equipe realize a entrega imediata com o front-end abrindo os steps para subir para produção em um ou dois dias e melhorar a conversão, registrando um spike técnico para refatoração posterior ([00:47:24](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.2u2wy3mwvdxp)). Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) concordaram que o custo de subir a solução antecipadamente compensa o ganho de conversão, sendo a refatoração subsequente relativamente simples ([00:48:01](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.3vioze087an)).

-----

**Validação do Estado Completed para o Orquestrador**: Vinicius Rodrigues questionou se conceitualmente faz sentido um step nascer já no estado completed ([00:49:42](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.6bumtafeij14)). Marcelo Rodrigues (Marcelinho) e Luiz Morais explicaram que iniciar como pending geraria estados falsos caso o usuário cancelasse a edição ([00:50:19](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.y1bk4dfcerc1)). Marcelo Rodrigues (Marcelinho) concluiu que o orquestrador possui barramento restrito a steps e eventos de criação, validando o uso do estado completed como sinalizador viável ([00:50:58](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.m413535dzezk)).

-----

**Alinhamento da Entrega de Dados Pessoais e ADR**: Marcelo Rodrigues (Marcelinho) apontou a necessidade de separar a entrega de dados pessoais da entrega do ADR, pois Marcelo Rodrigues (Marcelinho) precisará ajustar o pull request e realizar um rollback, visto que as duas entregas foram feitas juntas. Luiz Morais mencionou que já possuía um pull request alinhado e que colocaria o item em espera (\`hold\`) para o garantidor. Marcelo Rodrigues (Marcelinho) solicitou que Gustavo Bertolino criasse o item correspondente na aplicação ([00:52:25](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.n1iuaqnhrwgp)).

-----

**Funcionamento do Orquestrador e Gatilhos de Fluxo**: Vinicius Rodrigues questionou o funcionamento do lado do orquestrador quanto aos disparos de etapas e ao fluxo unidirecional. Marcelo Rodrigues (Marcelinho) explicou que o processo funciona de forma similar ao tratamento de divergências (\`DIF\`) no orquestrador, onde a trativa é capturada, a trilha é pausada temporariamente para resolução e depois retomada ([00:53:12](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.avbem0ajmd6n)). Marcelo Rodrigues (Marcelinho) detalhou que, devido a esse modelo, o sistema precisa aguardar o término de etapas pendentes — como a análise de formalização — para reagir a edições de dados, pois a política pode ter capturado dados desatualizados antes da alteração ([00:54:03](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.sub70cr2jmwo)).

-----

**Complexidade na Reabertura de Etapas e Histórico**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutiram os impactos operacionais e os efeitos colaterais de reabrir fluxos automaticamente com base em sinais de edição, comparando a abordagem manual com o funcionamento automatizado do Core MDO ([00:56:36](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.9wb6fgw6ft5g)). Marcelo Rodrigues (Marcelinho) esclareceu que, se ocorrerem múltiplas alterações sucessivas, o orquestrador reagirá a cada sinal e poderá entrar em loop até a resolução ([00:58:12](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.c00zw8eywa8e)). Ficou estipulado que, enquanto o contrato não for assinado, as edições podem ocorrer, mas a geração automática de contratos pendentes gera erros monitorados ([00:59:58](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.tw3r246luhpz)). Luiz Morais sugeriu diagramar essas regras posteriormente, o que teve o apoio de Vinicius Rodrigues ([01:01:41](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.90tkw5l1yaou)).

-----

**Planejamento de Entregas Mínimas e Dados do Garantidor**: Marcelo Rodrigues (Marcelinho) propôs prosseguir com a entrega mínima estruturada. Luiz Morais indicou que continuaria atuando no backoffice e levantou a necessidade de uma análise para adicionar etapas referentes à alteração de dados do garantidor e da placa ([01:02:43](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.zid8iedhhxdr)). Mateus Alcova pontuou que a alteração de dados do garantidor tratada pelo comercial é uma funcionalidade delicada que exige sinalização externa, sendo sugerido o adiamento dessa demanda ([01:03:29](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.1i19s6jm93ha)). Luiz Morais explicou que havia separado o endereço do garantidor justamente para isolar essas frentes ([01:04:11](https://docs.google.com/document/d/1TW7KSTTNMy4tXR27x3IoBsjuQtqtBwwDfClKFTxjlME/edit?ouid=108913238464406425154#heading=h.90kbxxhtgjb3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wS7tqCNCghdHGGj3f-NaDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 5, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Vinicius Rodrigues:** eu quero garantir que em PRO tá funcionando bem, tá? E aí eu fazer essa pr release mais tarde.

**Marcelo Rodrigues (Marcelinho):** Mas Vin, eu fiquei em dúvida aí por que Pricing faz essa verificação? Não é responsabilidade da lápida.

**Vinicius Rodrigues:** Eh, ficou, acabou ficando as duas pontas, tá? Eh, eles fazem mais como um gate para garantir de que aquela aquela requisição de simulação foi disparada por alguém do grupo de crédito. Eh, assim,

**Gustavo Bertolino:** É atrapalhar não vai,

**Vinicius Rodrigues:** não sei se eh eh é é uma garantia mais,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** He. Так.

**Vinicius Rodrigues:** né? É, acho que ele acho que ele, o o perceba que o pessoal de pricing ficou muito eh essa solução de ler ler da LAAP. Eh,

**Luiz Morais:** É a renda ou a renda mínima, Vini?

**Vinicius Rodrigues:** oi,

**Luiz Morais:** É a renda ou a renda mínima?

**Vinicius Rodrigues:** é renda mínima.

**Luiz Morais:** É porque, se eu não me engano, a renda mínima ela tem uma relação com a proposta. Dependendo a proposta ela pode mudar.

  
  

### **00:00:59**

  

**Mateus Alcova:** Всё.

**Luiz Morais:** Eu acho que por isso que price consulta lá. Quando eu fui colocar a consulta da rendamina no backofice, teve que fazer essa leitura em price também.

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Não, é que é overhide,

**Vinicius Rodrigues:** mas А

**Marcelo Rodrigues (Marcelinho):** é sobrecrita.

**Gustavo Bertolino:** Ah, é, acho que é um outro ponto,

**Luiz Morais:** Hum.

**Gustavo Bertolino:** Luiz.

**Marcelo Rodrigues (Marcelinho):** Sai do motor os valores e o time de crédito consegue ajustar,

**Luiz Morais:** А

**Marcelo Rodrigues (Marcelinho):** fala: "Não, não quero esse valor, eu quero mudar essa coisa". E aí esse overhi é meio delicado mesmo, porque você pode burlar uma política de crédito, né? Então faz sentido a preocupação de pricing lá, mas um ponto é que a gente obrigatoriamente tem que fazer isso na LAP, né? Mas na LP a gente já tá fazendo igual,

**Vinicius Rodrigues:** tem até é bo bom ponto,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Marcelinho. A tesque, a tesque tá porque como isso eu não não como eu tava testando em stage, eu queria eu não podia lançar essa essa tes que antes.

  
  

### **00:01:45**

  

**Vinicius Rodrigues:** Então a a regra escrita a gente já tem, eu já vou subir, mas não atrapalha o rollout, né? Eh, mas aí ficou ficou essas duas verificações, tá? uma na ponta paraa escrita e pricing na na outra ponta, garantindo que a requisição foi disparada por alguém do grupo de crédito. Eh, mas acho que assim, por isso que é interessante testar em produção para ver se essa lógica e esse essa propagação do do grupo tá acontecendo, né? Porque olha só, vem, sai de backofice,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** passa por por propôo e vai paraa price. Quero garantir de que a de que nessa cadeia não se perca a referência de quem disparou a requisição inicial, sabe?

**Marcelo Rodrigues (Marcelinho):** Um ótimo ponto.

**Vinicius Rodrigues:** Eu acho que não, né? Eu acho que a gente hoje ela ela vai ela é propagada de fato, mas é bom garantir.

**Marcelo Rodrigues (Marcelinho):** É para OK.

**Vinicius Rodrigues:** Não, ela é natural,

**Gustavo Bertolino:** Já vai?

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** Entendi,

**Vinicius Rodrigues:** Ela é natural pelo token do do chamador do início da cadeia.

  
  

### **00:02:44**

  

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** É, não é bem natural. Na verdade, quem faz é o Microsoft Tool Kit. Se você chama pelo tool kit, ele tem um interceptor que manda o header.

**Vinicius Rodrigues:** Ah, ah, desculpa. É, eu falei natural, sim, já acontece hoje. É,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Vinicius Rodrigues:** mas alguém é,

**Marcelo Rodrigues (Marcelinho):** Isso já acontece.

**Vinicius Rodrigues:** mas já é feito.

**Marcelo Rodrigues (Marcelinho):** Mas se você usa o tok kit,

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** se tiver algum sistema fazendo uma request por fora, esqueceu de fazer esse interceptor para pegar o header e mandar paraa frente,

**Vinicius Rodrigues:** Ah, bom ponto,

**Marcelo Rodrigues (Marcelinho):** você perde o principal,

**Vinicius Rodrigues:** cara.

**Marcelo Rodrigues (Marcelinho):** você perde o principal username,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** entendeu? Porque o token lembra que tem dois, né? O initial user e o current user. Ele perde o initial se você não mandar o header de segurança que vem lá do início. É assim que ele consegue saber quem que é o initial em várias chamadas, né?

  
  

### **00:03:23**

  

**Vinicius Rodrigues:** Putz. Então vou dar uma olhada nisso, hein?

**Marcelo Rodrigues (Marcelinho):** Mas aí o ponto é é que assim, a gente tá travando isso lá no Cong, V, o grupo. Eu queria saber como é que fica a manutenção desse grupo. Por exemplo, vai ter um grupo do

**Vinicius Rodrigues:** Já tem um grupo, é o mesmo grupo que hoje a gente tem, a gente tem configurado, por exemplo, para as regras de permissões dentro do backoffice. É um grupo de crédito.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Então, a gente vai usar esse mesmo grupo para para regra de escrita e regra de leitura das

**Gustavo Bertolino:** É isso.

**Vinicius Rodrigues:** requisições.

**Gustavo Bertolino:** Isso não é via cong, Marcelinho. Isso é via authorizations, que é um outro repositório à parte para controlar esses permissionamentos, esses grupos, na verdade.

**Marcelo Rodrigues (Marcelinho):** O Kong consegue fazer também.

**Gustavo Bertolino:** Ah, não,

**Marcelo Rodrigues (Marcelinho):** E na verdade é até melhor o Kong fazer.

**Gustavo Bertolino:** mas a gente a gente não tá fazendo pelo Cong, tá? Tudo é feito pelo pelo por esse repositório de autorizations.

  
  

### **00:04:08**

  

**Vinicius Rodrigues:** Não, então é porque autor, esse autorizations é o repositório que a gente configura as regras que hoje são lidas pelo backoffice pra

**Gustavo Bertolino:** Exato.

**Marcelo Rodrigues (Marcelinho):** Mas paraa fronte.

**Vinicius Rodrigues:** fronte. Boa.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Mas esse mesmo grupo que foi configurado para para uma determinada pessoa, é o grupo que fica atado na sua conta, né? É o grupo do Não é isso,

**Mateus Alcova:** G suitch lá do

**Vinicius Rodrigues:** do Gutitch.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Então ele é reaproveitável para para qualquer coisa que que envolva seu token, né?

**Mateus Alcova:** Entendi.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Gustavo Bertolino:** se o Kong faz alguma algum tipo de uso,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Gustavo Bertolino:** ele já faz pelas configes default dele que ele tá que ele tá parametrizado lá.

**Marcelo Rodrigues (Marcelinho):** Isso vai ter o parâmetro do grupo na config do Cong.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Olha,

**Gustavo Bertolino:** então

**Marcelo Rodrigues (Marcelinho):** para essa request passar, você precisa ter esse grupo X, entendeu?

**Mateus Alcova:** Ah, legal.

**Marcelo Rodrigues (Marcelinho):** Onde que tá?

**Gustavo Bertolino:** é

  
  

### **00:04:49**

  

**Marcelo Rodrigues (Marcelinho):** Tá na aplicação ou tá no Cong? Esse é são dois duas pontas, né? Uma coisa,

**Gustavo Bertolino:** Aham.

**Marcelo Rodrigues (Marcelinho):** a pessoa tem o grupo. Beleza, eu tenho o grupo, mas quem que tá validando se a pessoa tem ou não o grupo?

**Mateus Alcova:** É tipo assim,

**Vinicius Rodrigues:** Ja.

**Mateus Alcova:** é só só a camada só tá no front end, né? Se ela vaza, é isso que você quer, você quer dizer, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** O end point tá exposto e a pessoa consegue,

**Marcelo Rodrigues (Marcelinho):** Você fez um request fora.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** É, até o nível do BFF,

**Vinicius Rodrigues:** eu vou.

**Gustavo Bertolino:** isso é essa essa validação é feita,

**Mateus Alcova:** Não faz sentido,

**Gustavo Bertolino:** mas depois que passa aí realmente tem a tem a interceptação do Gatorway ali que

**Mateus Alcova:** Marcelinho.

**Gustavo Bertolino:** realmente o Gatorway precisa ter essa ter essa ele poderia também ter essa Essa verificação eu não sei se ocorre atualmente.

**Vinicius Rodrigues:** Eh, vou ver isso com carinho, tá? Eh, principalmente em stagem, eh, a gente tem permissão para tudo, né?

  
  

### **00:05:37**

  

**Marcelo Rodrigues (Marcelinho):** No.

**Mateus Alcova:** Verdade.

**Vinicius Rodrigues:** Aí pode ter causado uma sensação de que tá funcionando,

**Mateus Alcova:** Seria bom.

**Gustavo Bertolino:** É aí eh realmente em stage não dá para

**Vinicius Rodrigues:** mas na verdade em PROD não vai, não vai. É,

**Gustavo Bertolino:** saber de de bate pronto assim.

**Vinicius Rodrigues:** mas eu vou vou vou ver com carinho aqui e tentar fazer um teste mais assertivo também.

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que vale tá e colocar em stage essa trava também, tá? Com.

**Vinicius Rodrigues:** Secret.

**Marcelo Rodrigues (Marcelinho):** É porque aí a única coisa que você vai ter que fazer é entrar lá e cadastrar se você quer ou não a pessoa dentro do desse grupo. É a mesma coisa, funciona da mesma forma. Stage em prod, né?

**Mateus Alcova:** É, coloca oss lá no grupo.

**Marcelo Rodrigues (Marcelinho):** Aí em stage você pode isso é, você pode colocar os deves no grupo aí, ó, eu sou aprovador em stage,

**Mateus Alcova:** Ne.

**Marcelo Rodrigues (Marcelinho):** então não te impede de testar. E aí se eu quero testar 100, eu vou lá e tiro esse permissionamento e testo 100. Entendeu?

  
  

### **00:06:20**

  

**Marcelo Rodrigues (Marcelinho):** Stage é uma réplica de pródigo.

**Vinicius Rodrigues:** Hum. E aí para para eh colocar a gente nós comoos deve no grupo, tem que abrir um chamado também, né?

**Mateus Alcova:** Eh Ja.

**Marcelo Rodrigues (Marcelinho):** Então não funciona. Como é que funciona aquela parte lá? É, é. É, então é que tá. É centralizado lá porque aí não tem vocado, né? É real. Então tem que ver com IAM.

**Vinicius Rodrigues:** Não é essa essa parte chata,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** mas é uma boa ideia eh ter o mais próximo de prodível para conseguir fazer as simulações adequadas, né?

**Marcelo Rodrigues (Marcelinho):** Não viu?

**Gustavo Bertolino:** Угуm.

**Mateus Alcova:** О.

**Vinicius Rodrigues:** Boa. Beleza. Vou vou atacar isso.

**Marcelo Rodrigues (Marcelinho):** Porque senão vai passar dessa barreira e vai tomar toco lá na frente. Aí ó,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** a tela tá dando erro para abrir ticket pra gente.

**Vinicius Rodrigues:** meu boa.

**Marcelo Rodrigues (Marcelinho):** O sniper vai atuar.

**Vinicius Rodrigues:** Não, beleza. Vou garantir de que isso tá tá tá OK.

  
  

### **00:07:07**

  

**Vinicius Rodrigues:** Eh, eu achei que seria mais simples.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Vinicius Rodrigues:** Minha preocupação agora é da requisição do backoffice pro proposal, porque não havia tok kit. Aí pode ser que nesse nesse nesse nesse trechinho não propaga logo no início não propaga o o inicial ali, né?

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Mateus Alcova:** bom, bom ponto, tá, Vini? Eh,

**Gustavo Bertolino:** Será que o é é via é via graphical ou é

**Mateus Alcova:** e isso.

**Vinicius Rodrigues:** Uma

**Mateus Alcova:** E ele usa o eh,

**Gustavo Bertolino:** HTT?

**Mateus Alcova:** via graphic e ele usa o security contact, tá? Então, acho que o initial user vai ser propagado, sim. Tá,

**Vinicius Rodrigues:** triste. Eh, o chato é que proposal desde o início a gente fez via West, não é via GFC.

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** ah, então você vai ter que colocar,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** se for virar Rash, você vai ter que realmente propagar esse token aí, cara.

**Vinicius Rodrigues:** boa.

**Mateus Alcova:** Porque se fosse o vi a plataforma grafical,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** ele iria fazer automático, né?

  
  

### **00:07:57**

  

**Vinicius Rodrigues:** boa. Já ele já.

**Mateus Alcova:** Você pode até se se espelhar no que ele faz lá, porque é frontend,

**Vinicius Rodrigues:** Sim.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** Perfeito. Não, boa.

**Mateus Alcova:** Pode até ver o que ele faz.

**Vinicius Rodrigues:** Então, fechou. Vou vou tentar garantir que tá funcionando certinho. Valeu, gente.

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** О.

**Mateus Alcova:** Bom, acho que Renato também. Eh, bom, beleza, pessoal. Fechamos. Eh, o Marcelinho tem um póst dele, né?

**Gustavo Bertolino:** Você

**Marcelo Rodrigues (Marcelinho):** Ah, isso. Então, eh, faz sentido a gente quebrar em duas, então, né? Vamos quebrar as entregas ali para e mandando pra Prod mesmo, né? Que que vocês acham?

**Luiz Morais:** Eh,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Só que assim,

**Mateus Alcova:** so

**Marcelo Rodrigues (Marcelinho):** mandar para Prod stage only, né? Aí, como é que a gente vai fazer com front, né? que o botão editar para ficar aparecendo, né?

**Vinicius Rodrigues:** Recapitula aí,

**Gustavo Bertolino:** tá falando,

**Vinicius Rodrigues:** Marcelinho, por favor,

  
  

### **00:08:43**

  

**Gustavo Bertolino:** você tá,

**Vinicius Rodrigues:** com as quebras.

**Gustavo Bertolino:** você tá falando da edição de proposta, da edição de edição de dados,

**Marcelo Rodrigues (Marcelinho):** Isso propósito.

**Gustavo Bertolino:** quer dizer,

**Marcelo Rodrigues (Marcelinho):** SK Угу.

**Mateus Alcova:** front change você coloca uma envivar lá e

**Luiz Morais:** é, pode deixar ele oculto por enquanto,

**Mateus Alcova:** oculta.

**Luiz Morais:** mas eu acho que mas eu acho que faz sentido parar para evitar fricção na na conversão, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Mas qual quebra que a gente tá,

**Marcelo Rodrigues (Marcelinho):** então é porque assim,

**Gustavo Bertolino:** que o Marcelinho tá falando?

**Marcelo Rodrigues (Marcelinho):** a princípio a gente tinha combinado ali, foi rápido, foi meio na daily, né? No pós daily ali a gente já fez um refinamento no pós daily ali dessa dessa alteração, né? que acontece, a gente tem dois, a gente tem dois dados, na verdade, né? Dois grupos de dados para alterar. É que na tela ele fica tudo reunido no mesmo, né? Mas no fundo são dois dados diferentes, são os dados pessoais, que é a data de nascimento.

  
  

### **00:09:31**

  

**Marcelo Rodrigues (Marcelinho):** Aí Luiz, me ajuda que eu lembro de cabeça.

**Luiz Morais:** Isso. Titular. Nome do titular. Dacimento.

**Marcelo Rodrigues (Marcelinho):** E aí tem os dados complementares, são os dados de endereço, né, que é o endereço lá da pessoa.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** E aí o dado de endereço da pessoa residencial, eh, se você alterar, eu posso impactar no comprovante de residência, né? Então são duas informações que impactam de forma diferente. E aí a princípio eu tinha imaginado, eu não tinha pensado nesse cenário mesmo que o Luiz trouxe. Eh, se a gente usa o mesmo step, vai abrir tudo. Então eu vou pedir comprovante de Ah, mandou a data de nascimento dele ou o nome do titular, ele vai me pedir com provante de residência lá de novo para eu subir.

**Luiz Morais:** Eh

**Marcelo Rodrigues (Marcelinho):** Se ele não for isento, eu vou rodar isenção. Se a isenção não for isto de novo, que a primeira vez não foi, a segunda também não deve ser, vai pedir para subir de novo.

  
  

### **00:10:19**

  

**Marcelo Rodrigues (Marcelinho):** F aconteceu na minha experiência que eu tava testando em stage

**Gustavo Bertolino:** É o que acontece hoje com proposal, né? Inclusive com edição de proposta. A gente é,

**Marcelo Rodrigues (Marcelinho):** edição de proposta ele altera o qual dado que vem.

**Gustavo Bertolino:** deixa eu tentar explicar a similaridade, toda vez que tem uma edição, o DIF é sensibilizado e ocorre o refluxo lá paraa formalização, certo?

**Marcelo Rodrigues (Marcelinho):** Isso. Mas o dif é assertivo, né?

**Gustavo Bertolino:** Isso aí, porque ele tem um parâmetro ali, sabe o que que o que o que o que mudou, porque a gente passa o que mudou.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** Mas eu tô falando o seguinte, toda vez que é reaberto formalização, se deu greayone, sempre vai dar greyzone e sempre vai abrir a tarefa de backoffice. Aí o pessoal lá de backofice reclama: "Pô, mas eu já aprovei aqui, por que que eu preciso aprovar de novo?" Então acho que é o mesmo cenário aí, tipo,

**Marcelo Rodrigues (Marcelinho):** Humum.

**Gustavo Bertolino:** o step,

**Marcelo Rodrigues (Marcelinho):** diferente.

**Gustavo Bertolino:** o step é reaberto e ele o cliente precisa,

  
  

### **00:11:08**

  

**Marcelo Rodrigues (Marcelinho):** É um pouquinho diferente.

**Gustavo Bertolino:** vai precisar reenviar o comprovante de novo. É nesse sentido, entendeu?

**Marcelo Rodrigues (Marcelinho):** É um pouquinho diferente, porque isso é um problema na política. Isso é um problema que a política lá não é inteligente suficiente.

**Gustavo Bertolino:** É exato. Mas eu falo da, eu falo do eu falo só do bloco da tarefa. A tarefa reabriu e o e o analista precisa ir lá reaprovar uma coisa que ele já aprovou anteriormente, entendeu?

**Luiz Morais:** refazer o que ele já fez,

**Gustavo Bertolino:** É,

**Luiz Morais:** né?

**Gustavo Bertolino:** faz sentido,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Mas é que nesse caso é diferente. Eu não deveria nem chamar a tarefa de isenção de residência porque ele não alterou nada, ele não alterou o endereço, entendeu? A gente tá usando um único step. É por isso que é a diferença da do problema.

**Luiz Morais:** No caso do Bertolino, parece que ele fez uma parte e vai ter que fazer tudo no

**Gustavo Bertolino:** É tipo ele no no caso do da tarefa de backup é a mesma coisa.

  
  

### **00:11:51**

  

**Luiz Morais:** retrabalho.

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** Eu já,

**Marcelo Rodrigues (Marcelinho):** mas tá certo.

**Gustavo Bertolino:** ele já fez, ele já fez a tarefa anteriormente.

**Marcelo Rodrigues (Marcelinho):** Não, mas tá certo. Ele deveria chamar. Ele deveria chamar. Porque que acontece? Esse dado a gente não sabe se impacta ou não. Depende da política lá dentro. A gente não tem a caixa preta na política,

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** então preciso rodar. Isso não tá errado. O que tá errado é a política não reconhecer que não, não, eu já tinha aprovado, posso dar bypass e falo que aprovo de novo. Entendeu? É problema da política, mas eu preciso rodar esse cara porque se mudar a política lá e agora ele passar a olhar outro dado, se eu não chamar política, ele vai passar sem rodar política, entendeu?

**Gustavo Bertolino:** Sim,

**Marcelo Rodrigues (Marcelinho):** é diferente.

**Gustavo Bertolino:** sim.

**Marcelo Rodrigues (Marcelinho):** Esse é outro cenário.

**Gustavo Bertolino:** Não, mas assim,

**Marcelo Rodrigues (Marcelinho):** Agora esse

  
  

### **00:12:27**

  

**Gustavo Bertolino:** eu tô falando só do bloco da tarefa em si, tipo, beleza, a política tinha que ter uma inteligência para rodar ou não. E se altera alguma coisa, ela precisa rodar rodar de novo para verificar os parâmetros novamente. Mas eu falo da tarefa em si de um cenário que não mudou nada, tipo, reabriu a tarefa de novo. O cara precisa lá às vezes colocar o mesmo o inserir o mesmo dado que ele já inseriam, o mesmo comprovante, sendo que ou às vezes, tipo, ele só precisa fazer os mesmos as mesmas ações que ele fez anteriormente.

**Marcelo Rodrigues (Marcelinho):** Então é só terar o orquestrador se esse é o ponto, entendeu? É que eu lembro que tá feito assim no orquestrador que precisava de alguma validação que o pessoal pediu, entendeu? Porque senão não faz sentido, é só você falar pro orquestador, não, olha, quando tiver refluxo desse tipo, não abre de novo, não precisa abrir a cadeia completa, entendeu? Aí é problema de desenho.

**Gustavo Bertolino:** Não, eu acho que não é um problema de desenho, porque assim,

**Marcelo Rodrigues (Marcelinho):** É que é que essa situação aqui é diferente.

  
  

### **00:13:18**

  

**Gustavo Bertolino:** aí tem que ter um parâmetro, aí teria que ter um parâmetro dentro do, sei lá, do resultado da política pra gente saber quando não abrir de novo e quando quando deve abrir o o step ali, né?

**Marcelo Rodrigues (Marcelinho):** Não, mas é que assim, o conto aqui é diferente. Aqui ele não deveria porque ele não alterou esse tipo de dado. A gente tem um dado diferente, entendeu?

**Gustavo Bertolino:** É, enfim, mas entendi. É um é um é um fluxo que vai reabrir sem necessidade do cliente atuar de novo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Luiz Morais:** seria mais grave ainda,

**Marcelo Rodrigues (Marcelinho):** Esse de foto.

**Luiz Morais:** até porque é um esforço maior, né?

**Marcelo Rodrigues (Marcelinho):** Isso. E eu vou gastar com política toda de novo para ver isenção e vou incomodar o cliente subindo. M.

**Luiz Morais:** Isso eu acho que faz sentido separar sim, porque eu acho que isso faz impacto,

**Gustavo Bertolino:** É,

**Luiz Morais:** eh,

**Gustavo Bertolino:** se for se for se se forem coisas diferentes,

**Luiz Morais:** pode impactar na conversão.

**Gustavo Bertolino:** embora seja relacionado à pessoa, não tem porque deixar no mesmo no mesmo balde, né?

  
  

### **00:14:15**

  

**Gustavo Bertolino:** Eu vou reabrir um step que ele que ele não tem necessidade de reabrir por conta de uma outra de um outro dado do da pessoa.

**Luiz Morais:** É, imagine altera a data de nascimento,

**Vinicius Rodrigues:** อือือ

**Luiz Morais:** ter que mandar outro comprovante de endereço.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** É, é que assim, a treta é que a gente tá aumentando a quantidade de de steps para cada dado alterável, só que isso aí impacta no fluxo, né? Ele precisa subir um comprovante.

**Mateus Alcova:** Eu pensei muito num refluxo

**Marcelo Rodrigues (Marcelinho):** Então acho que realmente é necessário. Não tem jeito.

**Mateus Alcova:** quando você fala subir comprovante, mas aí é o comercial em contato com o cara, né? E não ele se resolvendo sozinho, né, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Não pode. Vocês vão ver pela tela.

**Mateus Alcova:** Pode ser. Seria legal, né?

**Marcelo Rodrigues (Marcelinho):** A tela vai abrir de novo.

**Mateus Alcova:** Marc.

**Marcelo Rodrigues (Marcelinho):** Mas o que aconteceu comigo aqui? Eu fiz o testing stagion. Aí apareceu depois que eu terminei lá o confirmar a proposta.

  
  

### **00:15:00**

  

**Marcelo Rodrigues (Marcelinho):** confirmar a proposta.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Ele me pediu de novo o comprovante de de endereço,

**Mateus Alcova:** Então, mas aí poderia ir pro refluxo,

**Marcelo Rodrigues (Marcelinho):** presidente

**Mateus Alcova:** cara, né? Seria legal a gente encaixar um refluxo aí, né? Faz sentido?

**Marcelo Rodrigues (Marcelinho):** ou refugo

**Mateus Alcova:** Aí o o refluxo daí seria, pô, colocar o complicado é a gente setar na mão daí, né? um, como posso falar? Um um motivo do refluxo, né? Aí tem aquela, lembra do external description lá que tem toda aquela telinha explicando pro cliente o que que ele precisa fazer. Aí casaria com essa experiência e ele é e aí ele o reason e aí

**Marcelo Rodrigues (Marcelinho):** reason.

**Mateus Alcova:** ele conseguiria ir para para onde ele deve ir corretamente, sabe? Mas eu acho que é um pouquinho mais complexo.

**Luiz Morais:** O refluxo não alteraria o histórico não, porque seria bom ter que ele criou, depois ele fez alteração endereço, depois ele teve que mandar novo endereço

**Marcelo Rodrigues (Marcelinho):** Não, não existe o assim, não existe update de step, é sempre create.

  
  

### **00:16:04**

  

**Luiz Morais:** Ah, boa, boa. Nossa,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Aí ele é conceitual, só assim, quando fala em refluxo, na verdade, ele tá criando outra step. Pendem por cima,

**Luiz Morais:** máximo.

**Mateus Alcova:** depende por cima com a marcação do reason ID lá.

**Marcelo Rodrigues (Marcelinho):** mas não perde.

**Mateus Alcova:** Entendeu? Do motivo do refluxo L.

**Luiz Morais:** Então,

**Mateus Alcova:** E aí ele veria uma experiência,

**Luiz Morais:** que for mais prático aí,

**Marcelo Rodrigues (Marcelinho):** É o É o ponto é interessante,

**Luiz Morais:** então que for mais prático.

**Mateus Alcova:** ele veria uma é

**Marcelo Rodrigues (Marcelinho):** só que a gente ia falar, alguém alterou no Bef dado que você precisa mandar de novo para comprovar?

**Mateus Alcova:** isso. É complicado, é sensível, né?

**Marcelo Rodrigues (Marcelinho):** É, mas é um bom ponto. Acho que faz sentido. Acho a questão é um motivo, né? Seria um motivo nesse refúo a gente já vai fazer.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Falem

**Vinicius Rodrigues:** Boa. É, deixa eu ver se eu entendi a o lance aqui é que vai acontecer uma mudança no backoffice.

  
  

### **00:16:47**

  

**Vinicius Rodrigues:** E aí a gente tá estudando duas formas de reagir a isso, que é ou eu crio novas steps e eu reajo indo indo em direção a essas novas steps que são criadas para essa determinada mudança. Ou eu faço um refluxo e volto e volto ali pro início. Só que o problema dessa de voltar é que eu vou ter que refazer eh tarefas que não t relação com a mudança que aconteceu, correto?

**Marcelo Rodrigues (Marcelinho):** É, na verdade a solução já vai ser por step, tá? A gente não vai fazer daquele jeito que a gente fez lá por dif. Aí a questão é, a gente queria, a gente tinha pensado no início, pelo menos eu tinha entendido, que a gente só ia ter personal data collecting customer,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** esse novo step que eu que eu criei lá.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** O problema é que ele dados, quando se eu alterar alguma coisa de endereço de residência, eu preciso abrir a tarefa de residência também.

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** E aí o problema é que nem sempre ele altera residência.

  
  

### **00:17:45**

  

**Marcelo Rodrigues (Marcelinho):** Então, qual que seria a ideia? a gente criar uma nova aqui que é específico para

**Mateus Alcova:** para endereço,

**Marcelo Rodrigues (Marcelinho):** para coletar os dados de lá,

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** personal, address, tipo isso, eu esqueci o nome aqui, viu? Yeah.

**Mateus Alcova:** Acho que a gente usa residência, viu? É Marcelin?

**Marcelo Rodrigues (Marcelinho):** residence,

**Gustavo Bertolino:** É,

**Mateus Alcova:** É.

**Gustavo Bertolino:** eu entendi que cada tipo de alteração de dado, se é um dado pessoal, vai abrir o step de personal eh personal data collecting. Se for uma alteração de dado de endereço, vai abrir aquele outro step de endereço. Entendi que seria isso.

**Marcelo Rodrigues (Marcelinho):** não. Então o problema assim não é o problema é quem que vai disparar. A gente não tem o DIF para disparar, entendeu?

**Gustavo Bertolino:** Ué,

**Marcelo Rodrigues (Marcelinho):** A gente não vai ter DIF,

**Gustavo Bertolino:** a gente aí a gente aí a gente teria o dif para cada tipo de dado.

**Marcelo Rodrigues (Marcelinho):** não. Então a ideia é não usar o DIF.

  
  

### **00:18:29**

  

**Vinicius Rodrigues:** Mas

**Marcelo Rodrigues (Marcelinho):** Qual que é o problema do DIF?

**Gustavo Bertolino:** Mas por que não usar o DIF? Não entendi. O DIF que vai fazer o step reabrir na hora certa.

**Marcelo Rodrigues (Marcelinho):** Então se a gente chamar o DIF, a gente tá levando uma complexidade por testador que não é a responsabilidade dele. Ele só deveria conhecer a LAP. Ele teria que ter um DIF para fazer um DIF dentro de personou.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Percebe que aumenta com flexibilidade inteira?

**Luiz Morais:** ficaria mais organizado também,

**Gustavo Bertolino:** mas não Mas assim,

**Luiz Morais:** viu?

**Gustavo Bertolino:** a complexidade já tá já tá posta, né? Porque assim, de alguma forma ele precisa saber quando que ele vai reabrir esse step.

**Marcelo Rodrigues (Marcelinho):** Não, então, mas calma, assim,

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** rolou uma conversa lá quando a gente tava em person com o Aurélio sobre isso. Daí, como é que a gente faz? A gente explicou essa questão do DIF e eu levei para ele justamente essa complexidade. Aí se a gente for para esse caminho do DIF, é excelente, que é o todo automático.

  
  

### **00:19:14**

  

**Marcelo Rodrigues (Marcelinho):** Você editou um dado lá, você não precisa avisar ninguém, ele já sai lá e dispara automático. Só que qual a contrapartida disso?

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** aumenta a complexidade do orquestrador. Aí para você mexer no orquestrador lá vai ser mais difícil.

**Gustavo Bertolino:** Então a do ponto vista de estratégia,

**Marcelo Rodrigues (Marcelinho):** Aí

**Gustavo Bertolino:** a gente não vai seguir com DIF para nenhuma outra coisa. Então o DIF que tá em proposal lá,

**Marcelo Rodrigues (Marcelinho):** isso,

**Gustavo Bertolino:** ele a gente vai manter porque a gente já fez daquele jeito.

**Marcelo Rodrigues (Marcelinho):** isso o e o dif do proposal,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** na verdade ele tem uma característica um pouco diferente também. Não daria pra gente fazer com step, ele tem uma nuance ali, porque é o dado dele é um dado que eh tipo alterado meio que fora do step. É meio é meio doido o negócio ali na tipo ele ele é um outro step,

**Gustavo Bertolino:** Tá,

**Marcelo Rodrigues (Marcelinho):** né? Enfim, só revisitar para explicar direito isso, né?

  
  

### **00:19:59**

  

**Marcelo Rodrigues (Marcelinho):** Tão contextuando.

**Gustavo Bertolino:** beleza. Aí tiramos o DIF da jogada,

**Luiz Morais:** Agora ficaria,

**Gustavo Bertolino:** então, por questões arquiteturais. Aí a gente vai fazer o que então?

**Marcelo Rodrigues (Marcelinho):** Você quer comentar aí? Enfim.

**Luiz Morais:** eu falo que o DIF, eu entendi que a complexidade e o esforço é maior. não combina muito com a a meta agora de prazo, mas pelo que eu entendi, ficaria bem claro, né? bem fácil de entender e de manter.

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Então, mais ou menos é que assim, o DIF existe hoje, a Low Application, a gente chegou a criar o end point de DIF, existe lá dentro. E em persons, eu não lembro se era person, tem dif também lá dentro. Tá pronto. Exato. Já tá pronto. O problema é o quê?

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** Eu tenho dois níveis de dif e aí aumenta a complexidade dentro do orquestrador pra gente lidar com isso. Foi esse ponto que o Aurélio trouxe.

  
  

### **00:20:45**

  

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Achou que seria interessante a gente trabalhar com step ao invés de dif. Então, a gente tem step controlando. Então, ah, eu vou fazer uma edição. Toda vez que eu vou editar alguma coisa, eu boto o meu step pending,

**Gustavo Bertolino:** Mhm.

**Marcelo Rodrigues (Marcelinho):** faço a minha edição, termino, dou completed. Aqui para simplificar, a gente só jogou completed direto. Pode ver que o único status aqui é completed, senão a gente vai dar problema que é muito rápido, vai dar problema de coar, tal, que abreviamo o negócio.

**Gustavo Bertolino:** Mas quem reabre para pending,

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** o step, então é outro sistema, não é o orquestrador mais.

**Marcelo Rodrigues (Marcelinho):** ninguém reabre nada. A ideia, ele só emite completed. Esse aqui é ele sobre um sinal aqui, ó, personal data collection completed.

**Vinicius Rodrigues:** A próxima step vai para prend,

**Marcelo Rodrigues (Marcelinho):** Então aí na verdade quem vai quem vai

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** reagir o orquestrador para reagir a esse completed.

  
  

### **00:21:35**

  

**Marcelo Rodrigues (Marcelinho):** Então não tinha persona,

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** collecting customer, certo? Não tinha esse step. Ela nasce completed,

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** ela é diferente das outras, ela não nasce pendo.

**Vinicius Rodrigues:** Uhum.

**Luiz Morais:** Só para constar que já aconteceu.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** É o sinal que o canador vai receber para falar: "Opa, houve alteração aí". Mas aí ele precisa reagir.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** E e de que forma ele vai fazer isso? O que que ele vai fazer?

**Marcelo Rodrigues (Marcelinho):** Isso aí ele ele vai isso da forma que a gente já conhece,

**Luiz Morais:** Só para trigar o próximo mesmo.

**Marcelo Rodrigues (Marcelinho):** né? A gente vai pegar aqui o step aqui que precisa reabrir e dá para vir nele.

**Gustavo Bertolino:** Ele vai esperar,

**Vinicius Rodrigues:** Also esse äh

**Gustavo Bertolino:** ele vai esperar o step completed. Não vai esperar, não vai, ele ele vai, ele vai, ele não vai ter, ele não vai ser responsável por abrir o step. Ô, ô Vini, pelo que eu tô entendendo aqui,

  
  

### **00:22:10**

  

**Marcelo Rodrigues (Marcelinho):** Não, não. Okador vai ser isso.

**Luiz Morais:** Ele vai ser trigado complet aí vai só trigar o próximo

**Marcelo Rodrigues (Marcelinho):** Ele vai ser trigado pelo computer.

**Luiz Morais:** step.

**Vinicius Rodrigues:** ee sinal é o alquestrador recebendo o sinal. Olha, houve alteração. Agora eu tô na dúvida.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** é ele receber esse sinal e ele tem que reagir abrindo a as steps ali, por exemplo, de residência para pending.

**Marcelo Rodrigues (Marcelinho):** isso aí.

**Vinicius Rodrigues:** Como ele vai saber que essa é a step que precisa ser aberta?

**Marcelo Rodrigues (Marcelinho):** Esse é o exato. Esse é o problema que a gente tá falando, porque o personal data, se a gente tiver um step só, não tem granalidade suficiente para saber qual que é.

**Mateus Alcova:** Ficou bem claro agora.

**Marcelo Rodrigues (Marcelinho):** E a proposta de quebrar em dois é justamente isso, para ele saber qual que se trata.

**Gustavo Bertolino:** Não, mas

**Vinicius Rodrigues:** Mas mas perceba que que o DIF e eh e eh eh entender qual step precisa ser aberta, ela vai ter que ter em algum lugar.

  
  

### **00:22:52**

  

**Vinicius Rodrigues:** Então ou ela vai tá ter aqui no orquestrador ou ela vai ter que ter na camada mais acima de que foi onde aconteceu a mudança de dados. Então de certa forma um DIF ainda vai ter que acontecer, né? Porque precisa entender da dentro daqueles dados quais dados foram modificados e interferem em determinado step. Não.

**Luiz Morais:** que o sistema executor é quem vai entender, fazer esse discí eh eh informar o que aconteceu.

**Gustavo Bertolino:** Não, Mas assim, vai ser vai ser o o step vai abrir vai ser aberto como pending.

**Vinicius Rodrigues:** Qual step?

**Gustavo Bertolino:** Qual os step os steps de customer?

**Mateus Alcova:** Qual step pegou?

**Vinicius Rodrigues:** É essa a questão.

**Gustavo Bertolino:** Pelo que eu não tô entendendo,

**Vinicius Rodrigues:** Não, mas aí acho que não abre todos, né?

**Marcelo Rodrigues (Marcelinho):** É que assim, a gente tá falando de trigger ou de reação?

**Vinicius Rodrigues:** de reação. Eu quero entender como que como que vai reagir, porque eu entendi que o complit vai chegar só como sinal de um sinal dizendo:

**Marcelo Rodrigues (Marcelinho):** Normal.

**Vinicius Rodrigues:** "Olha, mudou,

**Gustavo Bertolino:** exat

  
  

### **00:23:40**

  

**Vinicius Rodrigues:** houve alteração de dados".

**Marcelo Rodrigues (Marcelinho):** Isso. Ele vai reabrir normal.

**Mateus Alcova:** За

**Marcelo Rodrigues (Marcelinho):** Ele vai botar pend onde ele precisa.

**Vinicius Rodrigues:** Beleza?

**Marcelo Rodrigues (Marcelinho):** Então, por exemplo, ah, mudou dados aqui, eu preciso refazer a formalization análise. Ele vai jogar a formalization análisis pending para refazer a análise de formalização. Tá. E aí ela deu ela deu o greyzone abref.

**Gustavo Bertolino:** Não, mas assim,

**Vinicius Rodrigues:** Ah.

**Gustavo Bertolino:** a gente tá falando de dois steps de dados pessoais, dados pesso dados eh priv dados eh da pessoa e dados de interesse.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Quando que eu vou abrir esse step de resid de de endereço?

**Marcelo Rodrigues (Marcelinho):** Então, só aí, isso é o ponto que a gente tava conversando ali, né? O Luiz lá tem dois pontos na tela. Tem uma região que é endereço e uma região que é dados pessoais. Aí minha dúvida é na tela vai ficar um blocão inteiro editar tudo ou blocos separados editar editar separado, endereço e dados pessoais.

  
  

### **00:24:31**

  

**Luiz Morais:** Acaba que acaba que quem não controla isso não é o orquestrador.

**Gustavo Bertolino:** Exato. Tipo,

**Marcelo Rodrigues (Marcelinho):** Isso

**Gustavo Bertolino:** mas assim, o o step vai ter que ser aberto de qualquer maneira. Ele vai ficar pending ali, mas eu posso não ter uma edição de endereço.

**Marcelo Rodrigues (Marcelinho):** não, não, calma. O o step quem abre é o orpestador. Peng quem abre é o orquestador.

**Gustavo Bertolino:** Isso, ele ele vai abrir. Beleza,

**Luiz Morais:** Mas quem pede para abrir?

**Gustavo Bertolino:** ficou pending lá.

**Marcelo Rodrigues (Marcelinho):** Mas o pulo do gato é o complicaded.

**Luiz Morais:** Quem pede para abrir?

**Marcelo Rodrigues (Marcelinho):** Exatamente. É quem emite. O problema é a trigger, não é quem reage. O problema é a trigger. O personal data collecting customer. A gente tá jogando essa complexidade pro front end realmente emitir esse sinal quando ele alterar.

**Luiz Morais:** Isso é o aí o front vai ganhar essa responsabilidade aí.

**Marcelo Rodrigues (Marcelinho):** Exatamente isso. E aí se eu mandar para I vai ter que fazer a mesma coisa.

  
  

### **00:25:11**

  

**Luiz Morais:** E isso aí é considerado orquestração, ou seja, o fronte vai vazar um pouquinho da responsabilidade de orquestração pro fronte.

**Gustavo Bertolino:** Não, ele só ele só tá ele só tá cravando o step como completed,

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** mas quem vai quem vai eh ordenar o próximo passo é o

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** orquestrador.

**Luiz Morais:** Ele só tá emitindo o sinal,

**Marcelo Rodrigues (Marcelinho):** isso.

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** Z um problema

**Gustavo Bertolino:** Dado é dado esse dado esse essa etapa completada,

**Vinicius Rodrigues:** iso

**Luiz Morais:** Boa.

**Gustavo Bertolino:** qual que é o próximo passo? Erquestrador que dita.

**Marcelo Rodrigues (Marcelinho):** perfeito. É, do ponto de vista orquestração, realmente não ofende, tá certo? O orquestrador, a a grosso modo, é quem abre pendquestrador, então tá valendo ainda

**Gustavo Bertolino:** É, mas ainda eu quero entender, tipo, vai abrir os dois steps ali de edição, certo? Nesse cenário em que a gente vai ter os dois steps,

**Marcelo Rodrigues (Marcelinho):** isso. Eu editei assim a falar que abre pend, né? Eu falei assim, mas depende muito do step, né?

  
  

### **00:25:58**

  

**Marcelo Rodrigues (Marcelinho):** Muito grosseiro falar isso que tá errado. Eu cheguei lá e editei a grosso modo. Esse cara seria pending complicated, né? Só que para para simplificar aqui, para não ter problema técnico, vamos só mandar o completed, tá? Esse personal data collecting customer completed quer dizer que alterou alguma coisa. O orquestador vai se virar para alterar isso, tá beleza? Só que qual que é o problema que eu tô vendo aqui? É a questão de que quem tá gravando o dado tem essa coisa vazada da necessidade de emissão do step.

**Vinicius Rodrigues:** Угу.

**Luiz Morais:** Eh,

**Marcelo Rodrigues (Marcelinho):** Concordo.

**Luiz Morais:** pode ter vazamento de domínio.

**Marcelo Rodrigues (Marcelinho):** É o vazamento. É um vazamento de domínio, porque se a pessoa esquece, passa batido. Aí a, sei lá,

**Luiz Morais:** Ele vai ter que controlar regras.

**Marcelo Rodrigues (Marcelinho):** por algum motivo ela é exato.

**Luiz Morais:** Ele vai ter que controlar regras do lado do front.

**Marcelo Rodrigues (Marcelinho):** E por exemplo a Ia a Ia chegou e fez com mandou aqui, ó.

  
  

### **00:26:50**

  

**Marcelo Rodrigues (Marcelinho):** esqueci de mandar o, alterei o dado do, o, a data de nascimento lá e não mandei o completed.

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** Ele não faz refluxo, é um é um risco,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** né? É diferente de de um DIF, por exemplo, que o DIF el não tem onde escapar. Se avançou, o DIF bate lá, olha, fala: "Não, eu vou fazer luxo porque eu já vi que tava alteração." Só que o problema é que você gera uma complexidade maior lá dentro do

**Luiz Morais:** O que protege mais o domínio.

**Marcelo Rodrigues (Marcelinho):** orquestrador. Isso você abarca um domínio que não era inicialmente o orquestrador. Orquestrador só conhece o application, não conhece a person. Esse é o ponto lá que a gente tava falando, é o tradeof do dos steps, né?

**Vinicius Rodrigues:** para um ponto. Ficou claro.

**Marcelo Rodrigues (Marcelinho):** Aí essa questão do step realmente é mais simples, só que a gente vai ter que lidar com essa coisa estranha que tá aí no fonte.

**Luiz Morais:** gera um débito técnico aí para quando ficar escalando, escalando, escalando, mais à frente pode vazar muito domínio.

  
  

### **00:27:38**

  

**Marcelo Rodrigues (Marcelinho):** Exato. Não. E criar um monte de step. Imagina também acaba multiplicando, né? Mas só que assim,

**Luiz Morais:** Ja.

**Marcelo Rodrigues (Marcelinho):** ainda o step ainda tá de certa forma controlado porque a ideia do do orquestrador é só carregar o que realmente impacta o fluxo e essa mudança de endereço impacta o fluxo. Então realmente faz tipo tá separado, né?

**Luiz Morais:** Eh, como tem a questão do prazo, a prioridade é resolver o problema do negócio de de aumentar a compensão, uma opção é continuar com step agora e deixar um cart de de de débito técnico aí para refaturar depois, né?

**Marcelo Rodrigues (Marcelinho):** Isso é, eu acho que é o mais simples mesmo pra gente seguir, né? Não sei se vocês viam alguma outra questão aí, mas é esse é um ponto, né? É a questão de ter os dois steps aqui.

**Gustavo Bertolino:** É, eu ainda queria entender tipo o fato de ter dois os dois steps, o orquestrador vai abrir os dois.

**Luiz Morais:** Mas nem sempre é os dois,

  
  

### **00:28:38**

  

**Gustavo Bertolino:** Aí eu tenho que nem 100.

**Luiz Morais:** tá?

**Marcelo Rodrigues (Marcelinho):** É um ou outro.

**Luiz Morais:** Ele vai ver qual dado vai ser alterado. O problema é que essa responsabilidade vai ficar no pronto e não no dif

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** exatamente.

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** então é o próprio fonte que já vai emitir a step respectiva ao conjunto de dados que foi alterado.

**Luiz Morais:** Eh, Eh,

**Vinicius Rodrigues:** Então não vai ser só esse peço. Ah, tá, entendi. Eh, dados pessoais dados. Entendi.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Ã, eh, eu assim, acho que essa ideia é mais rápida de fato, porque eh primeiro a gente vai est resolvendo o canal web ali, né, que é o canal onde a gente tá querendo aumentar a conversão. Só só que não é escalável, né? Eh,

**Luiz Morais:** Não.

**Vinicius Rodrigues:** am pros próximos passos a gente já tem que ir pela solução ideal de que ter uma coisa mais robusta e tal. Eh,

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** mas como o div tá?

  
  

### **00:29:23**

  

**Marcelo Rodrigues (Marcelinho):** mas o ponto é que arquiteturalmente a robusta não faz muito sentido. Esse é o ponto que a trouxe, entendeu?

**Vinicius Rodrigues:** Mas agora vamos vamos vamos questionar o Aurélio. Eh, será mesmo que o DIF não é a melhor opção pro orquestrador? Porque veja bem, ele recebe o o DIF tá funciona bem porque o DIF consegue extrair exatamente que campos alterou e aí a gente leva da L,

**Marcelo Rodrigues (Marcelinho):** Tá no aplication.

**Vinicius Rodrigues:** mas a gente consegue estender isso pros outros prosos do outros dois pilares,

**Gustavo Bertolino:** É О,

**Vinicius Rodrigues:** né, que é

**Marcelo Rodrigues (Marcelinho):** É, então aí o problema é que o instador hoje ele não conhece nemet, a gente vai alterar o domínio do orquestrador para conhecer as três, entendeu?

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** A ideia da do orquestrador era manipular os steps da application,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** só isso. Essa era ideia inicial dele.

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** Então ele só conhece application. Por quê? Ah, eu não quero que o testador quando menos acoplado, melhor, porque inclusive eu não tenho vendor locking, eu quero trocar, não quero mais o tempo.

  
  

### **00:30:22**

  

**Vinicius Rodrigues:** Uhum.

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** É simples de

**Luiz Morais:** então realmente isso aí já vai regra pro orquestrador e aí já ele já vai lidar com domínio e não apenas apenas com a situação.

**Gustavo Bertolino:** É que assim,

**Vinicius Rodrigues:** Mas eu eu eh também não entendi.

**Gustavo Bertolino:** eu não entendi o lock, o loquin com com vendor, tipo, não faz não tem relação, Marcelinho, a gente tá fazendo o quê? Uma busca de dados em person que faz parte dos dados plataformizados.

**Marcelo Rodrigues (Marcelinho):** mas não é não é uma uma coisa do orquestrador,

**Gustavo Bertolino:** A única ué como,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Gustavo Bertolino:** tipo,

**Marcelo Rodrigues (Marcelinho):** Por que estrador?

**Gustavo Bertolino:** ele ele precisa ele precisa de um insumo, ele precisa de um insumo para saber onde houve um DIF, para então ele fazer eh a o direcionamento de steps.

**Luiz Morais:** Mas aí é domínio.

**Gustavo Bertolino:** Eu não tô

**Luiz Morais:** O orquestrador ele ele pretende eh manipular domínio ou não?

**Vinicius Rodrigues:** Mas ele não tá. tá manipulando,

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** então tá.

**Vinicius Rodrigues:** Ele tá reagindo a mudanças.

  
  

### **00:31:05**

  

**Marcelo Rodrigues (Marcelinho):** não deveria.

**Luiz Morais:** Mas aí não é regra, ele não vai ter entender essa regra.

**Marcelo Rodrigues (Marcelinho):** E tá misturando. Exato. São dois níveis diferentes, ó. Um nível é saber campo a campo,

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** certo? Isso é um micro.

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** É um po campo. Ó, eu conheço a Láp, eu sei que o campo X.

**Luiz Morais:** Outro é saber a regra daquele campo, né?

**Marcelo Rodrigues (Marcelinho):** Exatamente. Eu quero saber, olha,

**Luiz Morais:** Aí já é domínio,

**Marcelo Rodrigues (Marcelinho):** se eu alterar esse campo aqui,

**Luiz Morais:** mais orquestação.

**Marcelo Rodrigues (Marcelinho):** se esse campo alterar, eu vou lá e mexo. Isso é uma regra mais ali no detalhe, entendeu? Deveria estar no administrador. O administrador tá pegando, conhecendo no micro, entendeu? Por que que a gente joga a bola para um sistema de processamento do produto fazer isso?

**Vinicius Rodrigues:** Pode ser.

**Marcelo Rodrigues (Marcelinho):** Porque regra de negócio ficaria produto.

  
  

### **00:31:44**

  

**Vinicius Rodrigues:** Pode ser.

**Marcelo Rodrigues (Marcelinho):** AT Long Products,

**Vinicius Rodrigues:** Ло прогу.

**Marcelo Rodrigues (Marcelinho):** Long Products teria a regra de produto, regra de negócio. Ah, eu terei esse esse aqui. Só que isso é complicado porque aí tem o dado da plataforma. O dado da plataforma ele significa endereço, então ele pode traduzir, entendeu? Então é uma coisa, por isso que o DIF também do jeito que eu coloquei lá, ele o DIF não é campo a campo,

**Luiz Morais:** É o Dif.

**Marcelo Rodrigues (Marcelinho):** exatamente, ele é meio agrupamentos, né? Ele tem semântico. Ele eu coloquei campo para facilitar a princípio, mas ele é híbrido. Tanto que você quando chega no end point,

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** você fala para ele qual que você quer monitorar. Eu quero o DIF, me dá o DIF, mas de quais campos? Então, dependendo do que você informa para ele, ele você consegue manipular a granularidade dele. Se você fala com uma precisão de campo, ele vai te responder com precisão de campo.

  
  

### **00:32:28**

  

**Marcelo Rodrigues (Marcelinho):** Se você falar de forma macro, ele vai te responder de forma macro se alterou ou não. Entendeu? Então, com esse ajuste de granidade móvel ali, você consegue ter esse desacoplamento aí de trabalhar com ele de uma forma mais maleável, né? e vou ficar campo a campo ali. Vi sant?

**Gustavo Bertolino:** Mas se o DIF ficar no no sistema da BU no long no long products, por exemplo, ele teria que ele teria que verificar, escutar esse DIF e e notificar o o orquestrador.

**Vinicius Rodrigues:** Não, o orquestrador eh perguntaria pro Lux.

**Luiz Morais:** É bem complexo.

**Vinicius Rodrigues:** É porque hoje o orquestrador pergunta pro DIF, então a gente vai trocar, né? O orquestrador vai perguntar pro Luan Products e o Luan Products pergunta pro DIF.

**Marcelo Rodrigues (Marcelinho):** Então, mas é outro problema aí.

**Gustavo Bertolino:** E acho que não é,

**Vinicius Rodrigues:** Oi?

**Marcelo Rodrigues (Marcelinho):** Outro problema.

**Luiz Morais:** ficaria ficaria correto arquitetonicamente,

**Gustavo Bertolino:** acho que não é esse o o acho que não é essa a visão.

**Luiz Morais:** mas bem complexo,

**Vinicius Rodrigues:** Não,

  
  

### **00:33:17**

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** mas hoje hoje não é hoje não é o orquestrador que que chama o DIF.

**Marcelo Rodrigues (Marcelinho):** Tem que comprometo gigante. Então, mas o orquestrador, ele não pode chamar L Prox. Acho que é pior ainda.

**Vinicius Rodrigues:** Verdão. Ah, não. Beleza. Sim. É.

**Luiz Morais:** mas a regra tem que tá lá.

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** posso trazer

**Gustavo Bertolino:** então eu tô entendendo o seguinte, eu tô entendendo que a regra vai ficar lá em Long Product Products, no sistema da BU. A, e aí esse é o ponto que eu quero que eu quero entender. Uma vez que estiver lá e o orquestrador não pode sequer bater em L Products para conhecer algum algum DIF, então esse DIF vai ficar centralizado no sistema da BU e ele uma vez que ele escutou o DIF, ele precisa notificar o orquestrador de alguma para ele abrir algum step. Como que vai ser esse processo? Aí que eu queria entender.

**Marcelo Rodrigues (Marcelinho):** esse

**Luiz Morais:** a menos que o orquestrador emitisse o evento do da alteração e o o escutasse e lidasse com isso através da regra.

  
  

### **00:34:10**

  

**Gustavo Bertolino:** Hum,

**Marcelo Rodrigues (Marcelinho):** é que é é que esse é um ponto que a gente não discutiu, né?

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** Eh, assim, eh,

**Luiz Morais:** Eu

**Marcelo Rodrigues (Marcelinho):** é uma dor que a gente tá percebendo agora que a gente tá discutir, entendeu? Para qual caminho que a gente vai. É uma novidade assim,

**Luiz Morais:** acho que um spike aí por enquanto.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** É,

**Luiz Morais:** Acho que a gente liberar dessa forma e fazer um spike.

**Marcelo Rodrigues (Marcelinho):** Eh,

**Mateus Alcova:** sobre esse caminho, tem uma trazendo uma outra visão também que talvez a gente esteja esquecendo uma possibilidade que é o campo reference também, né, Marcelinho, nesse step de personade dea collecting de você trazer insumos pro orquestrador. tá um Jumbi ali, entendeu?

**Luiz Morais:** Mas o problema é a regra. O problema é que ele vai ter que conhecer a regra.

**Mateus Alcova:** Não, isso beleza.

**Gustavo Bertolino:** Ш.

**Mateus Alcova:** Eh, beleza. Eu entendo que visto que o orquestrador ele só conhece a LAP, né,

**Marcelo Rodrigues (Marcelinho):** Então,

  
  

### **00:34:55**

  

**Mateus Alcova:** entendeu?

**Marcelo Rodrigues (Marcelinho):** mas quem emite esse evento é o front.

**Vinicius Rodrigues:** Eh né?

**Marcelo Rodrigues (Marcelinho):** Como é que o Front vai saber o que preencher aí no source?

**Luiz Morais:** É, que por questador

**Vinicius Rodrigues:** E o o e o maior problema é é o canal que onde a autoração foi feita não emiti o evento, não emitir a step. Se se isso for gas garantido,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** a gente poderia até ter mais steps para cada contexto, né? Pô, vai chegar ninguém ninguém vai passar direto,

**Mateus Alcova:** Ага.

**Vinicius Rodrigues:** mas acho que tem esse risco do da IA, por exemplo, vacilar, alterar e não e não avisar o orquestrador.

**Luiz Morais:** E o problema da regra fica no fronte também,

**Marcelo Rodrigues (Marcelinho):** É,

**Luiz Morais:** da forma que a gente tá indo hoje.

**Vinicius Rodrigues:** Eh,

**Luiz Morais:** A regra vai ficar no f no cliente.

**Mateus Alcova:** É, talvez a gente tenha que,

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** exato.

**Mateus Alcova:** sei lá, por exemplo, é, isso é complicadíssimo mesmo, eu entendi.

**Marcelo Rodrigues (Marcelinho):** E vai ficar duplicada,

  
  

### **00:35:35**

  

**Mateus Alcova:** Ponto.

**Marcelo Rodrigues (Marcelinho):** porque cada canal que você criar novo vai duplicar essa regra,

**Luiz Morais:** Vai

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Então você pode colocar,

**Marcelo Rodrigues (Marcelinho):** E vai correr o risco de

**Mateus Alcova:** será que tem que colocar como se fosse um Nossa, mas eu centralizar em uma em uma mutation dentro do Citas Lab, por exemplo?

**Marcelo Rodrigues (Marcelinho):** então. Mas aí já vai chamar esse cara também quando for mexer. Então,

**Mateus Alcova:** É,

**Luiz Morais:** de toda forma,

**Mateus Alcova:** é.

**Luiz Morais:** o cliente vai conhecer

**Gustavo Bertolino:** Так.

**Marcelo Rodrigues (Marcelinho):** É, então, eh, assim,

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** por hora,

**Mateus Alcova:** Legal, legal,

**Marcelo Rodrigues (Marcelinho):** acho que faz sentido a gente seguir,

**Mateus Alcova:** legal.

**Marcelo Rodrigues (Marcelinho):** mas acho que aqui vai uma discussão mais profunda de de arquitetura que talvez o caminho seja, cara, paciência, vamos abraçar ali no orquestrador para ele no person.

**Luiz Morais:** aceitar o débito técnico temporário.

**Marcelo Rodrigues (Marcelinho):** É, não e aceitar,

**Vinicius Rodrigues:** E

**Marcelo Rodrigues (Marcelinho):** por exemplo, de repente Person e asset aceita como um domínio ali que ele vai ter que conhecer por causa do dif, que o dif é mais seguro.

  
  

### **00:36:22**

  

**Marcelo Rodrigues (Marcelinho):** Pode ser umativo.

**Luiz Morais:** Agora é bom já deixar um spike no backlog para evitar que esse débito vá acumulando aí. lá na frente vai precisar de uma refatoração muito grande.

**Vinicius Rodrigues:** e se as plataformas emitissem um evento ficasse dentro de cada plataforma o papel de, opa, houve uma mudança e eu tenho que avisar, porque a gente a gente tá caminhando para uma direção de ter orquestrador em tudo e e ser em volta das das três principais plataformas, né? Personas eh eh seria a própria a a própria plataforma, a próprio própria person que foi atualizada ficaria encarregada de opa, houve uma mudança, vou notificar. E aí a gente reagir a essas notificações. Então que que ela resolve? Alguns problemas que a gente citou aqui. Não tem não tem como não tem como vazar eh eh, por exemplo, uma uma mudança que não teve reação, porque é um gate dentro da dentro da própria plataforma. Então o front não precisa fazer isso, a IA não precisa fazer isso porque é uma reação da própria mudança de na escrita da informação.

  
  

### **00:37:26**

  

**Vinicius Rodrigues:** Não tem vazamento de domínio porque é o próprio não,

**Luiz Morais:** Aí Você propõe, por exemplo, ficar em pér isso daí

**Vinicius Rodrigues:** cada plataforma teria que teria que emitir esse evento,

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** né? É,

**Marcelo Rodrigues (Marcelinho):** Mas o problema é que elas não se conversam.

**Gustavo Bertolino:** cada plataforma forma

**Vinicius Rodrigues:** é cada quem não conversa.

**Marcelo Rodrigues (Marcelinho):** Esse é o problema é que ele não se conversa. Esse é o problema. A gente não tem uma colinha. A grande dor que eu vejo já há um tempo é a gente não tem uma colinha das três.

**Luiz Morais:** a regra.

**Marcelo Rodrigues (Marcelinho):** São três aplicações independentes, low, person.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** A gente não tem um um hubzinho que agrupa o gerenciamento das três,

**Mateus Alcova:** um guarda-chuva, né?

**Marcelo Rodrigues (Marcelinho):** um guarda-chuva para as três. E essa é uma dor que a gente tem de corrente. Então, por exemplo, beleza, eu teria a person, mas quem que emitiu o evento?

**Vinicius Rodrigues:** A person não,

  
  

### **00:38:05**

  

**Marcelo Rodrigues (Marcelinho):** Cson não conhece a Lápid para ela é

**Vinicius Rodrigues:** mas ela não precisa. Mas a ideia aqui era era é ser independente mesmo.

**Luiz Morais:** Se a, tipo,

**Vinicius Rodrigues:** Você emite um evento a cada mudança.

**Luiz Morais:** se a Pon alterou o dado, se a Pon alterou o dado, ela emite o evento e aí o o L Escuta

**Vinicius Rodrigues:** E aí a gente não aí a então aí aí é que aí falta

**Luiz Morais:** e

**Vinicius Rodrigues:** falta o ponto centralizador que o Marcelinho comentou, né? Mas eh cada plataforma emite evento de alteração e a gente só vai reagir a reagir a isso. É um DIF automático na no regra fica dentro da própria dentro da própria

**Luiz Morais:** a regra ficaria onde?

**Vinicius Rodrigues:** plataforma de cada uma delas.

**Luiz Morais:** de person,

**Marcelo Rodrigues (Marcelinho):** Qual application?

**Luiz Morais:** por exemplo.

**Vinicius Rodrigues:** Vai.

**Marcelo Rodrigues (Marcelinho):** Não pode.

**Luiz Morais:** Mas se a regra for diferente para home para

**Marcelo Rodrigues (Marcelinho):** Uma não conhece a outra não.

**Vinicius Rodrigues:** Tá, entendi.

**Marcelo Rodrigues (Marcelinho):** Mas mas uma não conhece a outra.

  
  

### **00:38:51**

  

**Vinicius Rodrigues:** Seu ponto

**Marcelo Rodrigues (Marcelinho):** Por exemplo, no application não conhe assim, conhece Persono ID, mas ela não se comunica com person.

**Luiz Morais:** Eh, eh.

**Marcelo Rodrigues (Marcelinho):** Lembra que a gente até o Aurélio fez fez aquele a rollback daquela

**Vinicius Rodrigues:** não. Sim. M.

**Marcelo Rodrigues (Marcelinho):** funcionalidade que houve uma tentativa de agrupar as três,

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** lembra que era um end point só que você criava, ele já criava nas três. Aí esse point foi descontinuado.

**Vinicius Rodrigues:** na boa.

**Luiz Morais:** Quem se quem de quem é a responsabilidade de saber o que fazer com essa alteração?

**Gustavo Bertolino:** orquestrador,

**Luiz Morais:** Estador, mas da regra, por exemplo,

**Gustavo Bertolino:** ele ele ele precisa ter um insumo para dizer qual que é o próximo passo.

**Luiz Morais:** se quando muda o endereço,

**Gustavo Bertolino:** O insumo aí é uma mudança de dados.

**Luiz Morais:** quando muda o endereço, tem que fazer isso.

**Gustavo Bertolino:** Eu

**Luiz Morais:** Quando muda o nome tem que fazer aquilo. Quem que tem que saber isso?

**Marcelo Rodrigues (Marcelinho):** Então não é que tá é um gap.

  
  

### **00:39:33**

  

**Gustavo Bertolino:** entendo que é o orquestrador.

**Marcelo Rodrigues (Marcelinho):** Não, porque é uma gag de negócio,

**Luiz Morais:** É isso.

**Marcelo Rodrigues (Marcelinho):** vai variar, entendeu?

**Luiz Morais:** Esse é o ponto principal.

**Marcelo Rodrigues (Marcelinho):** Alguém precisaria sinalizar.

**Gustavo Bertolino:** Então é regra, é regra de processo, não é regra de negócio. Eu preciso saber, dado um uma mudança, eu preciso saber qual é o próximo passo do fluxograma.

**Luiz Morais:** Tá aí um argumento forte aí, ó.

**Marcelo Rodrigues (Marcelinho):** Beleza,

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** dada a mudança. Mas como é que eu sei que rolou aquela mudança exatamente? O que que é um dado de endereço?

**Gustavo Bertolino:** o DIF,

**Marcelo Rodrigues (Marcelinho):** O dado de endereço,

**Gustavo Bertolino:** o DIF parametrizado.

**Marcelo Rodrigues (Marcelinho):** se eu mudo,

**Gustavo Bertolino:** Aí é,

**Marcelo Rodrigues (Marcelinho):** se eu mudar,

**Gustavo Bertolino:** eu entendo que a gente poderia continuar dessa com essa abordagem.

**Marcelo Rodrigues (Marcelinho):** então,

**Gustavo Bertolino:** Já tem tudo pronto.

**Marcelo Rodrigues (Marcelinho):** mas se eu mudar dado de endereço, eu sei lá, o dado de endereço, eu coloquei lá o complemento. Esse complemento aí eu tenho que refazer tudo de novo.

  
  

### **00:40:11**

  

**Marcelo Rodrigues (Marcelinho):** É uma regra de negócio, você saber quais dados,

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** quais campos.

**Luiz Morais:** o problema é esse vazamento aí.

**Marcelo Rodrigues (Marcelinho):** Exato. Essa essa decisão de quais campos microcampos compõe essa semântica de alteração de residência de endereço. Essa semântica varia. Uma coisa é o fluxo de residência direcionado.

**Luiz Morais:** Essa regra tem que tá em LAN Prod. É.

**Marcelo Rodrigues (Marcelinho):** É porque na no fundo, sendo bem honesto assim, onde que tá essa regra? Novas políticas. A política de, o que interessa é a política de residência, por exemplo. Aliás, aqui, ó, residência, sabe o skip lá, aquela política do skip? A política do skip que sabe, na verdade, o residence skip validation lá dentro dele, do crio, dependendo dos campos que ele usa para fazer análise, eu tenho que rodar lá de novo. Se mudar algum input, eu tenho que rodar de novo, entendeu? Então, a grosso modo, é uma polí depende da política. O que que a política tá andando, tá mudando lá dentro?

  
  

### **00:41:10**

  

**Marcelo Rodrigues (Marcelinho):** Se eu passar a olhar mais um campo para fazer a validação de residência, esse outro campo também tem uma alteração nele também tem que trigar esse cara, entendeu? Tu percebe que é meio que é é un bem a intercepção da regra de negócio com o com a regra do processo. Por isso que não é fácil a gente decidir assim, né? Tem que olhar prós e contras aqui que é onde tem a curva do rio aqui, né?

**Vinicius Rodrigues:** É, mas aí é, mas veja bem, ó, a gente não tem como levar isso para dentro da plataforma porque real o que o Luiz falou faz sentido, né? Vai ter regra, tem regra de cada bu lá dentro,

**Gustavo Bertolino:** Ah, exato.

**Vinicius Rodrigues:** é auto home,

**Marcelo Rodrigues (Marcelinho):** За

**Vinicius Rodrigues:** pô,

**Gustavo Bertolino:** Não escala.

**Vinicius Rodrigues:** não escala. Eh, e aí, eh, outro outro ponto centralizador de domínio é o long products. É,

**Luiz Morais:** que deveria ficar uma próxí.

**Vinicius Rodrigues:** a única outra opção que a gente tem é lá.

**Luiz Morais:** Yeah.

  
  

### **00:41:59**

  

**Vinicius Rodrigues:** E a única e aí se não for no low products,

**Luiz Morais:** Ja.

**Vinicius Rodrigues:** qual a única que resta? É quem é quem fez alteração, que é o canal o canal front end, o canal IA.

**Gustavo Bertolino:** Origin.

**Vinicius Rodrigues:** Então, pô, a gente só tem que decidir entre essas duas, né?

**Luiz Morais:** E se a plataforma emitir, como Vini falou, e aí o sistema da B escutar e lidar com essa regra, aí o sistema da B que emitir o evento certo do a questador.

**Marcelo Rodrigues (Marcelinho):** Oh.

**Gustavo Bertolino:** É, vai ter que ser um evento, um evento crued de alguma dessas plataformas lá ou

**Vinicius Rodrigues:** como já tem hoje, né? Hoje emite evento.

**Gustavo Bertolino:** personal.

**Vinicius Rodrigues:** Так.

**Gustavo Bertolino:** Aí a BU pega isso e ela procura qual que é o dado específico que mudou. Ah, é um dado de complemento. Ah, beleza. Então, preciso eh notificar o orquestrador para ele abrir o step lá de mudança de endereço, de coleta de compra.

**Luiz Morais:** Boa aí o backoffice e o cliente aí a tudo não. não ficaria com regra lá no fronte, ele simplesmente alteraria o dado da peça, a peça emitiria, a própria BU ou todas as BU escutariam, a BU que tiver que reagir, reage e manda o o step pro orquestrador.

  
  

### **00:43:05**

  

**Luiz Morais:** Eu acho que assim obedece todas as as regras de arquitetura e tudo,

**Gustavo Bertolino:** Então,

**Luiz Morais:** né?

**Gustavo Bertolino:** mandar o step pro orquestrador. Entendo que é mandar um evento pro orquestrador abrir o step como pend.

**Luiz Morais:** Isso, isso, isso, isso.

**Marcelo Rodrigues (Marcelinho):** Não é aqui

**Luiz Morais:** Mas aí o o sistema da Buk deveria saber essa regra, qual evento mandaria

**Gustavo Bertolino:** Isso, isso,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** isso aí.

**Vinicius Rodrigues:** mas aí pode abrir até a própria step específica ali, né? Aí já, aí já resolveu parte do caminho.

**Marcelo Rodrigues (Marcelinho):** Isso, exato. O orquestrador já vai escutar a step específica do que rola ali, né?

**Vinicius Rodrigues:** Ah.

**Luiz Morais:** sem regra, sem lidar com regra,

**Mateus Alcova:** Então,

**Luiz Morais:** né?

**Mateus Alcova:** nessa linha a gente poderia muito ir somente em um step, que é o person ali collecting, Marcelinho, e talvez com reference,

**Vinicius Rodrigues:** Угуm.

**Mateus Alcova:** dizendo pro crustador quais quais steps ele quer abrir, sabe? na naquela visão que você teve de não de ficar começando a criar muitos steps para alteração de dados, entendeu?

  
  

### **00:43:53**

  

**Marcelo Rodrigues (Marcelinho):** Mas eu acho menos pior a gente fazer isso,

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** ó. Eu acho melhor a gente fazer segregado.

**Mateus Alcova:** Tá?

**Marcelo Rodrigues (Marcelinho):** Por quê? Imagina que eu vou pegar depois esses steps. Eles têm lá, cada step vai ter start em finish, start finish, né? Pega isso aqui tudo manda para uma IA que é o process mining. Eu consigo fazer uma análise de processo. Se ela tiver separada aqui, ah, ó,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** foi porque teve um collecting customer que abriu esse cara. Então fica para ir a que isso aqui gerou aquele refluxo.

**Mateus Alcova:** Perfeito. Ficou claro.

**Marcelo Rodrigues (Marcelinho):** Então uma análise de processo fica melhor assim. Realmente acho que não a dor ter os steps.

**Mateus Alcova:** Legal. M.

**Marcelo Rodrigues (Marcelinho):** É que o único cuidado que a gente tem que ter é que o step ele deve impactar pra gente tomar cuidado com essa nuance de não misturar o macro com micro.

  
  

### **00:44:33**

  

**Marcelo Rodrigues (Marcelinho):** A gente tem a visão macro do workflow, que inclusive é agnóstico a canal.

**Luiz Morais:** Não tem regra no step aí, né? O principal é o step não lá com regra.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. E e agnóstico a canal. Esse é um ponto importante. Tem que funcionar para IA, pra front end, para tudo. Por isso que a gente abre um monte em paralelo.

**Luiz Morais:** É porque se mudar a data de nascimento, uma BU pode ter uma regra, outra BU pode ter outra regra. Não pode ficar aí no computador. Ela

**Gustavo Bertolino:** Ev.

**Marcelo Rodrigues (Marcelinho):** Bem essa questão não

**Gustavo Bertolino:** Mas cada bu vai saber o que fazer com aquele com aquele dado que foi alterado. Aí se ela precisar se ela precisa abrir um step específico,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** é ela que vai se encarregar de criar um step diferente.

**Luiz Morais:** que sabe. que sabe isso

**Gustavo Bertolino:** O orquestrador ele só ele só acata o que vem de step para ele para ele abrir o próximo.

  
  

### **00:45:13**

  

**Vinicius Rodrigues:** mas é aí aí entra entra um ponto interessante, tá? Quando a gente recebe um evento de person updated, a gente não, essa person pode pertencer a mais de uma BU, ela não carrega dentro dela qual que é a o producte.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** A gente ainda tem que resolver entender como fazer essa diferenciação, né?

**Gustavo Bertolino:** Não,

**Luiz Morais:** acho que é por isso que o evento funciona,

**Gustavo Bertolino:** mas aí cabe cabe a é aí a BU que

**Luiz Morais:** porque a beki precisar ela Escuta o evento.

**Gustavo Bertolino:** vai absorver essa regra de ver qual que é a person, se tá atrelado à lap dela ou não e qual que é o campo que foi alterado e qual, tipo, qual que é o DIF que ela tem interesse, sabe? Eu entendo que aí a ABU vai precisar se resolver quanto a isso, ao sistema da BU,

**Marcelo Rodrigues (Marcelinho):** Na verdade, acho que ela vai escutar a lap, né? E vai,

**Gustavo Bertolino:** não acho.

**Vinicius Rodrigues:** Oi,

**Marcelo Rodrigues (Marcelinho):** ela vai escutar mudança porque não interessa mudança de não interessa.

  
  

### **00:46:01**

  

**Luiz Morais:** Ela escutaria a plataforma,

**Gustavo Bertolino:** Ah, entendi.

**Luiz Morais:** não?

**Gustavo Bertolino:** Pode ser também por essa abordagem, tipo, vê se teve mudança da LAP, mas aí, tipo,

**Vinicius Rodrigues:** pode ser.

**Gustavo Bertolino:** pode ser uma mudança outra que não de person, né?

**Marcelo Rodrigues (Marcelinho):** Aí você faz um dif.

**Luiz Morais:** É, na verdade ela precisa saber da LAP mesmo,

**Vinicius Rodrigues:** Ah, boa. Faz sentido.

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** Oi, desculpa.

**Vinicius Rodrigues:** Verdade.

**Luiz Morais:** Ela precisa saber da LAP mesmo, senão ela vai escutar uma alteração de preço, ela vai saber quem tá alterando,

**Vinicius Rodrigues:** Ah,

**Luiz Morais:** né? Por quê? Por que motivo,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** É,

**Luiz Morais:** veio de onde,

**Gustavo Bertolino:** é,

**Luiz Morais:** né?

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** é

**Vinicius Rodrigues:** Boa. É, aí a combinação de evento mais if dá para dá para ver o todo o insumo necessário para

**Gustavo Bertolino:** isso.

**Vinicius Rodrigues:** ele reagir, né?

**Marcelo Rodrigues (Marcelinho):** É. Aí aí a BU realmente vai lá, beleza. Tem dessa alteração na LAP.

  
  

### **00:46:37**

  

**Marcelo Rodrigues (Marcelinho):** Teve esse DIF aqui de person. Deixa eu ver o que que é altera em person.

**Gustavo Bertolino:** Mum.

**Marcelo Rodrigues (Marcelinho):** Faz o dif em person e aí traduz isso daí se realmente precisa impactar alguma coisa.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** É, acho que

**Vinicius Rodrigues:** E é legal que já tem as duas versões ali, né? A a o a version, por exemplo, a tropon ou asset, você tem a version anterior versus a version nova que acabou de chegar. Aí tu tem as duas versões ali de referência, né?

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** Cara, eu acho que vale a gente consolidar essa visão aí, a gente conversar ali qual é o que ele acha dessa desse ponto, mas eu acho que já melhora um bocado aí as coisas.

**Luiz Morais:** clareou bastante. Agora se for fazer isso, impacta na minha tesca aqui,

**Marcelo Rodrigues (Marcelinho):** Eu acho

**Luiz Morais:** porque vai tirar do fronte o conhecimento dessa regra,

**Marcelo Rodrigues (Marcelinho):** que não tem como a gente fazer agora. É uma coisa mais a longo prazo. Eu iria por esse caminho mesmo que nem você sugeriu.

  
  

### **00:47:24**

  

**Luiz Morais:** dessa daí, né?

**Marcelo Rodrigues (Marcelinho):** E vamos embora.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** A gente bota aqui o completed.

**Luiz Morais:** Bora. Vamos fazer a entrega e deixar esse spike aí. Acho que vale até um spike depois. Algar

**Marcelo Rodrigues (Marcelinho):** É porque vai ter uma discussão

**Gustavo Bertolino:** Mas nessa entrega de agora, o front que vai abrir os steps.

**Marcelo Rodrigues (Marcelinho):** isso.

**Luiz Morais:** rápido tem que ter assim,

**Marcelo Rodrigues (Marcelinho):** Ele abri Uhum.

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** abrir em termos, né?

**Luiz Morais:** Senão isso aí vai esperar uma semana ou mais duas semanas.

**Gustavo Bertolino:** É abrir,

**Marcelo Rodrigues (Marcelinho):** Manda com que

**Gustavo Bertolino:** tipo, eh, ele que vai dar o start inicial ali

**Luiz Morais:** Eh, ele vai ter que conhecer essa regra aí. É, o pior que é uma regra de, sei lá, de autoe ex lá no no portal de operações,

**Marcelo Rodrigues (Marcelinho):** é abrir.

**Gustavo Bertolino:** Ja.

**Luiz Morais:** é um vazamento terrível aí.

**Vinicius Rodrigues:** Non de VI É

**Marcelo Rodrigues (Marcelinho):** Yes.

**Gustavo Bertolino:** É, vai abrir e vai fechar mesmo.

  
  

### **00:48:01**

  

**Gustavo Bertolino:** E também vai fechar,

**Vinicius Rodrigues:** zoado.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Não dá para esperar mesmo. Tipo, o pessoal tá com muita pressa para essa edição de nome da mesma.

**Luiz Morais:** Não, porque assim, fazer um spike, fazer essas discussões, fazer tudo é de uma a duas semanas, né, até tá rodando produção.

**Marcelo Rodrigues (Marcelinho):** É,

**Luiz Morais:** Isso daí aí vai é um atraso de duas semanas na entrega ao que a gente poderia

**Marcelo Rodrigues (Marcelinho):** e o código já tá pronto, né?

**Luiz Morais:** amanhã já tá de amanhã para segunda-feira subindo paraa produção e já melhorando

**Marcelo Rodrigues (Marcelinho):** É a única concepção.

**Vinicius Rodrigues:** Não, mas é,

**Luiz Morais:** a conversão.

**Vinicius Rodrigues:** então é que tá essa essa uma semana em produção vale a gente gastar tempo fazendo o o que vai ser revestido logo na outra semana, que logo que a gente tiver,

**Luiz Morais:** a revaloração,

**Vinicius Rodrigues:** desculpa, eu falei que logo quando a gente tiver um mecanismo no Long Products, essa parte do fronte não precisa mais, né?

**Luiz Morais:** ó, a refaturação lá no decop seria bem pequena PR. Então o tradeof é vale a gente subir uma semana,

  
  

### **00:48:47**

  

**Marcelo Rodrigues (Marcelinho):** É só remover a chamada do ST, né?

**Luiz Morais:** vale a gente subir a solução uma semana antes para já impactar na conversão e em seguida faz uma repação pequena. Talvez faça sentido, entendeu? O custo não é não é grande e o ganho de uma semana antes você já melhorar a conversão, acho que faz sentido.

**Vinicius Rodrigues:** Não, boa. Fácil funcionar. Não vai ter um ganho. Ganho, né?

**Luiz Morais:** É, não é esse ganho,

**Vinicius Rodrigues:** Porque eh a eu vi os números ali,

**Luiz Morais:** mas pelo menos alivia a pressão aí da da expectativa.

**Vinicius Rodrigues:** já dá para ver o orquestrador reagindo a isso,

**Marcelo Rodrigues (Marcelinho):** He

**Vinicius Rodrigues:** né? Já é interessante ver ele trabalhando em edição de dados. A gente depois que vai mudar é só o canal que emite a step, mas a o procastrador nada mudou, né?

**Marcelo Rodrigues (Marcelinho):** É, a gente só não pode usar o register,

**Vinicius Rodrigues:** É transparente o

**Marcelo Rodrigues (Marcelinho):** então, né?

**Vinicius Rodrigues:** regist.

**Marcelo Rodrigues (Marcelinho):** Porque como é que eu eu vou alinhar o funcionamento do pestrador com o funcionamento da reação nova?

  
  

### **00:49:42**

  

**Vinicius Rodrigues:** Mas é porque o orquestrador é transparente.

**Luiz Morais:** Não vai mudar não,

**Vinicius Rodrigues:** Não, não,

**Luiz Morais:** né?

**Vinicius Rodrigues:** não.

**Luiz Morais:** Não vai mudar depois.

**Marcelo Rodrigues (Marcelinho):** É porque o testador vai parar de ver isso aqui e vai,

**Luiz Morais:** Eu acho que

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** deixa eu pensar. É, não é verdade,

**Vinicius Rodrigues:** Não, ele já vai.

**Marcelo Rodrigues (Marcelinho):** por vez tá bem transparente,

**Luiz Morais:** não,

**Vinicius Rodrigues:** É,

**Luiz Morais:** Marcelinho.

**Vinicius Rodrigues:** ele já vai reagir a step.

**Marcelo Rodrigues (Marcelinho):** né? É.

**Luiz Morais:** Só vai mudar que a regra que hoje tá no backoffice,

**Vinicius Rodrigues:** Isso.

**Luiz Morais:** ela vai ser mudado pro lan, eu acho.

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Vinicius Rodrigues:** Pronto.

**Marcelo Rodrigues (Marcelinho):** Low product. É só como que isso se aplica imediatamente, né? Sem intersecção

**Vinicius Rodrigues:** Uhum. Agora deixa só fazer outro questionamento. A gente, a ideia aqui é usar esse esse step com completed como sinal procrador. Mas na teoria é estranho você ver um step já nascer completed, né?

  
  

### **00:50:19**

  

**Vinicius Rodrigues:** É, acho que não tem nada que impede na ali na na regra de de de domínio de a gente fazer isso, mas esse é o melhor sinal. Esse é o único a única forma que a gente tem de notificar o orquestrador ou é a mais barato aí,

**Marcelo Rodrigues (Marcelinho):** aqui.

**Vinicius Rodrigues:** pelo menos, né? Porque já tá, já tem já tá feito.

**Marcelo Rodrigues (Marcelinho):** É porque na prática eh você ia mandar ping,

**Luiz Morais:** ali não faz muito, não tem muita necessidade,

**Marcelo Rodrigues (Marcelinho):** é, entendeu?

**Luiz Morais:** né?

**Marcelo Rodrigues (Marcelinho):** O pen lá,

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** imagina você clica lá no botão de editar.

**Vinicius Rodrigues:** o Pen nem pode, né? Hã?

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** É,

**Luiz Morais:** seria seria uma informação falsa.

**Marcelo Rodrigues (Marcelinho):** então é exato.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Tipo, porque o pend é você clica em editar, mas aí você clica em cancelar. Que que eu boto? Cancel.

**Vinicius Rodrigues:** não. Aí eu ia questionar se não tem outros outro tipo.

**Marcelo Rodrigues (Marcelinho):** Yeah.

  
  

### **00:50:58**

  

**Vinicius Rodrigues:** tipo de sinal que a não ser step.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi. E outra.

**Vinicius Rodrigues:** Eh, não, mas é só um questionamento, tá?

**Marcelo Rodrigues (Marcelinho):** Sim, sim.

**Vinicius Rodrigues:** Só para só pra gente cobrir tudo aqui e entender se realmente a gente tá na na direção correta.

**Marcelo Rodrigues (Marcelinho):** Hoje não.

**Vinicius Rodrigues:** Mas

**Marcelo Rodrigues (Marcelinho):** O orquestrador ele é inalcançável. O único jeito de chegar nele é com o step.

**Vinicius Rodrigues:** é,

**Marcelo Rodrigues (Marcelinho):** Poxa,

**Vinicius Rodrigues:** tá, o único barramento de sinal é steps, né?

**Marcelo Rodrigues (Marcelinho):** isso que ele escuta, ele faz consulta end points,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** mas de sinal mesmo,

**Vinicius Rodrigues:** Não, boa não.

**Marcelo Rodrigues (Marcelinho):** único step ou e no application created.

**Vinicius Rodrigues:** Só.

**Luiz Morais:** Mas eu acho que eu acho que conceitualmente faz sentido porque os outros steps você tá pedindo para algo

**Vinicius Rodrigues:** Aham.

**Luiz Morais:** acontecer, aí você já tá informando que aconteceu.

**Marcelo Rodrigues (Marcelinho):** Isso como se fosse evento, né?

**Vinicius Rodrigues:** Sim,

**Luiz Morais:** É.

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** É semanticamente isso aqui é pending completed.

  
  

### **00:51:45**

  

**Marcelo Rodrigues (Marcelinho):** Tão rápido que ficou só completed.

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** É que meu rec a gente emitiu pending completed tão rápido que aí passa na frente e fica pending lá e o arquestador não reage.

**Vinicius Rodrigues:** Ah, não, com certeza. Acho que não. Acho que o Pen acho que não dá, pô. Justamente porque a ordem dos eventos pode confundir o orquestrador, né?

**Marcelo Rodrigues (Marcelinho):** É o testador mesmo. Não tem ignorar o pend, né, para não pensar, mas vai ficar zoado o estado,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** né, final.

**Vinicius Rodrigues:** é,

**Luiz Morais:** Eh,

**Marcelo Rodrigues (Marcelinho):** Vai falar que tá pend lá no estado final lá.

**Vinicius Rodrigues:** é. Não é, não. Vamos de complit.

**Marcelo Rodrigues (Marcelinho):** Se olhar lá é,

**Vinicius Rodrigues:** Vamos de complitos.

**Marcelo Rodrigues (Marcelinho):** não é fácil não.

**Luiz Morais:** Então, então a gente fecha assim,

**Marcelo Rodrigues (Marcelinho):** Tá vendo o negócio quea?

**Luiz Morais:** né? Por enquanto a regra fica no backoffice e depois a gente muda pro long prod. dependeu da conversa aí com Aurélio.

  
  

### **00:52:25**

  

**Marcelo Rodrigues (Marcelinho):** Isso. Vamos só alinhar então a entrega. Vamos fazer primeiro a entrega desse aqui dos dados pessoais e depois a gente vai pro ADR. Certo? Vamos fechar esse primeiro isolado,

**Gustavo Bertolino:** H

**Marcelo Rodrigues (Marcelinho):** que aqui eu vou ter que fazer o rollback porque hoje a solução

**Luiz Morais:** Agora esse do eu já tô com o PR aqui em dá uma linha. Aí já tá dependendo isso aí.

**Marcelo Rodrigues (Marcelinho):** é que eu vou ter que quebrar no a entrega porque eu fiz as duas juntas.

**Luiz Morais:** Vai, né? Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** Eu vou ter que ajustar o PR lá para mandar só para isso aqui.

**Luiz Morais:** p\*\*\*\*.

**Marcelo Rodrigues (Marcelinho):** Vou ter que desfazer só o o step lá para reabrir o residência para olhar esse que aí vou ter que mandar outro PR na no application desse aqui, ó.

**Luiz Morais:** Tranquilo. Vou botar ele um hold aqui pro pro garantidor aqui.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Oh. Oh.

**Marcelo Rodrigues (Marcelinho):** se você puder ir criando esse então no application,

  
  

### **00:53:12**

  

**Luiz Morais:** Что?

**Marcelo Rodrigues (Marcelinho):** esse segundo.

**Gustavo Bertolino:** É porque vai ter que criar já lá dentro da L application,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** né? Стапно.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Vou tentar criar uma tesquinha.

**Vinicius Rodrigues:** agora do do lado do orquestrador, tá OK também? Tipo do do que a step vai trigar e como isso vai acontecer, porque hoje a gente hoje a gente tem workflow, ele trabalha só pra frente, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Eh, aí que que a gente tá pensando fazer aqui? a abre uma tradência capturada pela mudança de dados. Como como similar que a gente fez pro DIF no orquestrador, lembra? Quando a gente identifica um DIF, a gente meio que para ali o o a a trada, tem a tratativa daquela da do que a gente do do DIF. E aí a gente volta.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Depo. retovam.

**Vinicius Rodrigues:** retoma.

**Marcelo Rodrigues (Marcelinho):** É isso.

**Vinicius Rodrigues:** Vai ser é a mesma coisa, né?

**Marcelo Rodrigues (Marcelinho):** Tá funcionando assim hoje.

  
  

### **00:54:03**

  

**Vinicius Rodrigues:** Ai,

**Marcelo Rodrigues (Marcelinho):** É por isso meu questionamento lá se é assim que a gente vai fazer ou se a gente vai fazer totalmente em paralelo, entendeu? Porque qual que é o problema disso daí?

**Vinicius Rodrigues:** totalmente parado.

**Marcelo Rodrigues (Marcelinho):** Seguindo dessa forma que a gente fez lá, eu tenho que esperar alguma movimentação do workflow. Então, por exemplo, foi o teste que eu tava fazendo aqui.

**Vinicius Rodrigues:** Verdade.

**Marcelo Rodrigues (Marcelinho):** Eu tô com a tela de edição aberta.

**Vinicius Rodrigues:** Aham.

**Marcelo Rodrigues (Marcelinho):** Beleza, mas ele, esse step já tá pending, ele já foi lançado.

**Vinicius Rodrigues:** Verdade.

**Marcelo Rodrigues (Marcelinho):** Eu não sei se esse step pending já começou a ser trabalhado nele e então eu vou ter que esperar ele terminar para eu reagir. Então eu capturei esse sinal de edição.

**Vinicius Rodrigues:** Putz.

**Marcelo Rodrigues (Marcelinho):** Beleza? Eu sei que eu vou ter que mexer. Quando esse step concluir, eu paro tudo, faço a minha reabertura aqui, meu refluxo, terminei meu refluxo, aí retoma o normal. Esse é o jeito que eu coloquei lá, entendeu?

  
  

### **00:54:51**

  

**Vinicius Rodrigues:** Uhhuh.

**Marcelo Rodrigues (Marcelinho):** E aí ele fica esperando nesse grupo aqui,

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** ó, desde o formalization analisis até o contation. É nesse espectro aqui que ele atua. Então, tipo, se o formalization analis nem rodou ainda, beleza, ele não faz nada. Mas formalization analisar na pending, pode ser que alguém já tá trabalhando nesse cara, né? Pode ser que ele já pegou ali para a política pegou o dado sujo.

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** Então não tem essa garantia. A política já pode ter pego o dado sujo antes da alteração e se eu não reabrir ele vai ficar desatualizado.

**Gustavo Bertolino:** Okay.

**Marcelo Rodrigues (Marcelinho):** Vamos supor que ela dá prove no formalization análisis, mas aí o dado novo deveria dar deveria dar pend. Então por garantia eu vou ter que esperar ele terminar e reabrir ele de novo. Então se for aqui nesse formalization análisis, espero ele terminar, completou, eu vou lá, abro de novo o formalization análisis.

**Vinicius Rodrigues:** Entendi.

**Marcelo Rodrigues (Marcelinho):** É assim que tá funcionando hoje, mas ele depende disso.

  
  

### **00:55:47**

  

**Marcelo Rodrigues (Marcelinho):** Aí no caso aqui, como isso aqui foi muito rápido, na hora que eu fiz o teste, onde que ele parou? No customer, né? Cadê o customer que é aqui embaixo,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ó? Proposal review customer. Ele foi, só foi parar aqui, ó, tudo automático. Propos review customer.

**Vinicius Rodrigues:** Ej.

**Marcelo Rodrigues (Marcelinho):** Aí quando ele parou aqui,

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** ele apareceu dados de proposta na tela. E aí? Ah, beleza. Dados de proposta na tela. Mas aí a proposta na tela também não precisa nem reabrir, né? Não impacta. Ele vai me impactar só a formalization análise. Aí é que tá. Se impacta a formalization análise, eu tenho que reabrir também porque pode ser que mudou a condição.

**Vinicius Rodrigues:** Putz

**Marcelo Rodrigues (Marcelinho):** Não, formalization análise não mudou a proposta. Muda. Muda, né? Que que era que tinha de output que ela podia impactar na seleção da proposta?

  
  

### **00:56:36**

  

**Vinicius Rodrigues:** formalization análise. Muda débito.

**Marcelo Rodrigues (Marcelinho):** Débito, né? Então, pode ser que impacte aqui a proposta. Então a gente não pode reabrir só isso. A gente vai ter que reabrir mais.

**Vinicius Rodrigues:** Caramba,

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** isso vai dar trabalho, hein?

**Marcelo Rodrigues (Marcelinho):** É, né? Rela o fluxo de negócio aqui tem que olhar com carinho,

**Vinicius Rodrigues:** p\*\*\*,

**Marcelo Rodrigues (Marcelinho):** cara.

**Vinicius Rodrigues:** nossa, eu tô passei a admirar ainda mais o Core MDO, hein, cara. Porque agora que a gente tá tentando replicar aqui usando o temporo, mano, é muito detalhe assim e ele lida muito bem,

**Marcelo Rodrigues (Marcelinho):** Admirar,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** todo mundo faz na mão lá, cara. Quem que você admira?

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** como se fosse automático,

**Mateus Alcova:** Que isso,

**Vinicius Rodrigues:** tem isso.

**Mateus Alcova:** não fala um negócio desse,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Eh, se vem,

**Mateus Alcova:** cara.

**Vinicius Rodrigues:** é, se bem que lá tem isso, né? A chance de dar errado é muito alta,

  
  

### **00:57:16**

  

**Mateus Alcova:** É.

**Vinicius Rodrigues:** né? Se ninguém, se não for um, se não for bons analistas, né?

**Marcelo Rodrigues (Marcelinho):** Quem faz tudo na mão lá,

**Luiz Morais:** Quando

**Marcelo Rodrigues (Marcelinho):** cara. Por isso que não funciona.

**Vinicius Rodrigues:** Ah, mas a gente tá querendo fazer a mesma coisa aqui. Não, tudo na mão. Não.

**Marcelo Rodrigues (Marcelinho):** Não é automático, né? Isso aqui quem tá fazendo orquestrador, tá reabrindo o step sozinho.

**Luiz Morais:** quando surgiu esses quando surgiu

**Vinicius Rodrigues:** É, não, verdade. É, vacilei. É verdade.

**Luiz Morais:** Quando iniciou a febre de microsserviço, todo mundo xingava monolítico e não presta mais. Isso aqui é o é a antiguidade. Agora todo mundo voltando para monolítico modular.

**Marcelo Rodrigues (Marcelinho):** Querendo voltar.

**Mateus Alcova:** Ja Так.

**Vinicius Rodrigues:** Pô, pô, Marcelinho. Mas acho que vai ser interessante estruturar, pensar bem nisso aí, né, cara? Porque a gente não tá conseguindo ver os efeitos colaterais da do momento em que a gente reage à edição, pode zoar todo ou às vezes às vezes executar várias vezes a a formalização e cair toda hora para um analista.

  
  

### **00:58:12**

  

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Eh

**Vinicius Rodrigues:** sem contar as mudanças que o pessoal pode fazer em seguida, né? O cara, pô, mudei o nome aqui, João. João Silva, pô, mas vacilei. É João de Silva. Aí é outra mudança. Aí percebe que é dois sinais chegando e aí o alcançador vai reagir duas vezes.

**Marcelo Rodrigues (Marcelinho):** É isso aí.

**Vinicius Rodrigues:** Eh, eh,

**Mateus Alcova:** Ne, cara.

**Marcelo Rodrigues (Marcelinho):** Ele vai reagir duas vezes. Se alterou de novo,

**Vinicius Rodrigues:** talvez.

**Luiz Morais:** Tem que verificar.

**Marcelo Rodrigues (Marcelinho):** ele Opa,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** preciso entrar de novo aqui.

**Vinicius Rodrigues:** Uhum.

**Luiz Morais:** Pode verificar se Mas só se não tiver aberto ainda, né?

**Marcelo Rodrigues (Marcelinho):** Se tiver aberto, é, se tiver aberto, ele vai ter que Mas é que a a aqui o que não tiver aberto,

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** beleza, né? Isso aqui tanto faz. Isso aqui ele ignora realmente. Ah, nem chegou em formalization análise, então ele deixa passar. Agora, a partir da hora que você criou formalization analis pending, o que estrador entrou aqui, criou pending, já era.

  
  

### **00:59:00**

  

**Marcelo Rodrigues (Marcelinho):** A partir daqui, se tiver alguma mudança lá, ele vai reabrir. Não importa o step que esteja, ele vai reabrir. Então, se você tá aqui, ó, nessa formalization analis backofice, no meio desse cara aqui, que ele não mandou ainda pro, ele jogou lá e alterou o dado, o orquestrador vai só esperar ele retornar. Quando eu der cominted, ele não vai abrir o sales, ele vai primeiro fazer o refluxo, reabrir aquele toda o chain aquele que fizer, vai interromper a programação normal lá, o plantão da Globo, aí depois volta e retoma da onde ele parou. A não ser que aqui nesse meio tempo ainda altere, pode ser que ainda que ele esteja fazendo, ainda tem uma alteração, ele fica em loop lá até resolver essa parada.

**Vinicius Rodrigues:** uma mudança pode acontecer a qualquer momento. Eh,

**Marcelo Rodrigues (Marcelinho):** Um botão da tela,

**Vinicius Rodrigues:** ela teoricamente,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** mas mas na teoria não seria dentro de um contexto de uma decisão assistida, por exemplo, de uma tarefa.

**Marcelo Rodrigues (Marcelinho):** Em teoria sim, mas me deu é aberto.

  
  

### **00:59:58**

  

**Marcelo Rodrigues (Marcelinho):** Carrega. Regra que a gente colocou é, cara, enquanto não assinou o contrato, pode mexer. A partir da hora que gerou um contract generation automatic pending, aí abraço meu aqui. Inclusive não tenho nem muito o que fazer, só tô dando erro e a gente vai monitorar essa parada, porque se você alterou bem nesse momento que teve control generation automatic e pending, já era. Aqui é bem o o ponto complicado porque nem deu tempo de travar a tela, porque a tela vai tá travada nesse aqui, né? Contract genero automático. Você tem um contato de genero automático e trava a tela e tira o editário.

**Luiz Morais:** No histórico já dá para ver tudo isso aí.

**Marcelo Rodrigues (Marcelinho):** Só que no no onde

**Luiz Morais:** No histórico lá da lá. Dá para ver tudo isso?

**Marcelo Rodrigues (Marcelinho):** tá todo tudo exatamente como aconteceu, fechou, reabriu, para tudo. Você tem um parâmetro que você sumariza ou não. Se você não sumarizar, ele te mostra o histórico acontecendo. Ó, abriu, fechou, abriu, fechou, abriu, fechou.

  
  

### **01:00:57**

  

**Marcelo Rodrigues (Marcelinho):** E se tem um parâmetro que você bota lá que ele te dá foto qual que é o último

**Vinicius Rodrigues:** Так.

**Luiz Morais:** Seria massa se aninasse,

**Marcelo Rodrigues (Marcelinho):** está.

**Luiz Morais:** né? O Seria massa aqui no no histórico se aninasse ver qual foi o ST que chamou o outro. Mas enfim, isso aí a melhoria com

**Marcelo Rodrigues (Marcelinho):** Então, mas é que não tem como, porque não tem como você saber qual step chamou o outro, né? Ele não é linear. Exatamente. Ele pode abrir vários em paralelo.

**Luiz Morais:** ser um grafo, só se fosse um grafo,

**Marcelo Rodrigues (Marcelinho):** É,

**Luiz Morais:** mas enfim,

**Marcelo Rodrigues (Marcelinho):** então assim,

**Luiz Morais:** isso aí já é para outro outro fórum.

**Marcelo Rodrigues (Marcelinho):** é que a gente não tem isso amarrado, entendeu? A gente não tem isso fixo, é um código, né? Então você não tem como inferir isso. Tem como é que as e as inferem isso? Pelo tempo ele abriu imediatamente próximo ali do outro.

  
  

### **01:01:41**

  

**Marcelo Rodrigues (Marcelinho):** Então isso aqui é dependente desse, é assim que ele olha pelo pelo tempo, mas não quer dizer que foi isso que liberou também. Pode ser coincidência, enfim, é complexo o negócio. Não é fácil, né? Desenho do fluxo. É, mas eu acho que é isso aí. Então vamos seguir dessa forma aqui e a gente vê as tretas que vai dar aqui, que eu vou ter que pensar em cada item desse mesmo, porque isso que é complicado, porque envolve a regra de cada um, né? Ei, você aí, ó, nesse step você mexe com esse dado X. Você nesse step você mexe com esse dado X? Se você mexer,

**Luiz Morais:** Acho que vale depois,

**Marcelo Rodrigues (Marcelinho):** eu tenho que criar.

**Luiz Morais:** acho que vale depois diagramar essas regras aí.

**Marcelo Rodrigues (Marcelinho):** Exato. Tem que ver tudo isso daí. É, então esse é o problema ficar no crio já a regra. Então tem que ver várias dessas automáticas.

**Vinicius Rodrigues:** Nossa, cara, real Eh,

  
  

### **01:02:43**

  

**Marcelo Rodrigues (Marcelinho):** Enfim, beleza. Vamos seguir. Vamos vamos colocar aqui.

**Luiz Morais:** Então,

**Marcelo Rodrigues (Marcelinho):** Vamos fazer esse entrega mínima.

**Luiz Morais:** por enquanto eu sigo aqui com sigo aqui no backoffice, né? Backofice fazendo essas chamadas aí agora.

**Marcelo Rodrigues (Marcelinho):** Isso. Eu vou reabrir só proposo. Acho que é só um propôo que precisa mesmo.

**Mateus Alcova:** M.

**Gustavo Bertolino:** M.

**Luiz Morais:** Ja. Eu não queria chatear, mas aqui do garantidor a gente, eu vou ter que fazer uma análise para você ter que pedir outro step para você aqui, mas eu tô verificando aqui.

**Marcelo Rodrigues (Marcelinho):** Do garantidor,

**Luiz Morais:** Aind. Aham.

**Gustavo Bertolino:** Non.

**Marcelo Rodrigues (Marcelinho):** mas a gente já vai fazer do garantidor

**Luiz Morais:** Vai fazer a alteração dos dados do garantidor e também a placa depois ainda nessa edição de dados desse época.

**Marcelo Rodrigues (Marcelinho):** ainda. É. Ah, tá. Então ela antes é garantidor, depois placa. Eu achei que era invertido.

**Mateus Alcova:** Ô, mas calma aí, o gredor nem tá em Pode é que

  
  

### **01:03:29**

  

**Marcelo Rodrigues (Marcelinho):** Tá esteirando o que aí? Só bora subir aí que o Luiz aí ele tá de brincadeira.

**Luiz Morais:** Mas tem aqui a edição de dados do garantidor no e

**Marcelo Rodrigues (Marcelinho):** Tem mesmo, né? Tem que fazer. Mas é que eu não sabia quando.

**Luiz Morais:** da placa.

**Marcelo Rodrigues (Marcelinho):** Eu achei que era depois.

**Mateus Alcova:** caraca,

**Luiz Morais:** Aí vai que é mais dois steps aí.

**Mateus Alcova:** muito bom,

**Luiz Morais:** Vai preparando o coração.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Vai

**Mateus Alcova:** Mas isso é Ev total. Eh, mas isso aí a gente tem que conversar bem, porque também é uma troca de Ah, se é só a troca de dados dele, né? Tá, faz sentido.

**Luiz Morais:** Essa alteração

**Mateus Alcova:** Su alteração não quer dizer que é uma troca de da do próprio garantidor, né? Isso aí é uma outra fiture ainda.

**Marcelo Rodrigues (Marcelinho):** É, só que esse é mais delicado, hein?

**Luiz Morais:** é só alteração de dados,

**Mateus Alcova:** É isso aí.

**Luiz Morais:** né? Troca de grátis.

  
  

### **01:04:11**

  

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Mas o problema é que quem altera o dado dele é o comercial. A gente vai ter que mandar um sinal lá pro comercial atuar, entendeu? Esse é mais dolorido. Eu deixaria para depois. Esse

**Mateus Alcova:** Isso aí é massa. Mas fechou, galera. Vou avançar com as coisas aqui.

**Marcelo Rodrigues (Marcelinho):** é

**Mateus Alcova:** Valeu.

**Luiz Morais:** Por isso que eu quebrei, tava junto com o endereço aqui. até quebr garantidor para tirar esse ess três

**Mateus Alcova:** Ouv.

**Vinicius Rodrigues:** Quero nem saber disso não.

**Marcelo Rodrigues (Marcelinho):** o carro tá engrossando,

**Mateus Alcova:** Acamparo.

**Vinicius Rodrigues:** Só quero ver.

**Marcelo Rodrigues (Marcelinho):** cara.

**Mateus Alcova:** Acamparo.

**Vinicius Rodrigues:** Só quero ver. Pronto. Quero. Deixa. Quero ser sniper.

**Mateus Alcova:** Muito bom. Valeu,

**Marcelo Rodrigues (Marcelinho):** Desse jeito.

**Mateus Alcova:** turma. Abraço aí.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.

**Vinicius Rodrigues:** Valeu, gente.

**Marcelo Rodrigues (Marcelinho):** Вай.

**Luiz Morais:** pessoal,

**Vinicius Rodrigues:** Tem mais.

**Gustavo Bertolino:** Bom trabalho.

**Vinicius Rodrigues:** M.

**Luiz Morais:** tchau. No.

  
  

### **A transcrição foi encerrada após 01:04:53**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr