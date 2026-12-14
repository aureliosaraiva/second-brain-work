# **ð Observações**  

 jun. 26, 2026

## **Alinhamento do futuro dos componentes de Contracts e Trust**

convidado [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com)

Anexos [Alinhamento do futuro dos componentes de Contracts e Trust](https://calendar.google.com/calendar/event?eid=M3ZrdWpvYzlwZTJ1MDlhYmV1dGtlNTlpb2cgZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?usp=drive_web&tab=t.w05aapdce8oq) 

  
  

### **Resumo**

O encontro abordou melhorias em fluxos de backoffice, a arquitetura de componentes e estratégias para contratos.  
  
**Edição de dados operacionais**  
Decidiu-se reutilizar componentes de interface na tela de decisão assistida para registrar dados de renda confirmada. Essa estratégia evita a duplicação de regras de permissão e organiza melhor os campos.  
  
**Arquitetura de sistemas e biometria**  
A migração da biometria simplifica a comunicação ao expor endpoints de links. Recomenda-se a substituição dos componentes legados pelo widget da plataforma para otimizar a manutenção.  
  
**Estratégia de contratos financeiros**  
O serviço de contratos focará exclusivamente na assinatura, segregando processos de desembolso e bancários para aplicações especializadas. A estrutura visa manter a simplicidade e a clareza nas responsabilidades.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Analisar Renda Mínima: Alinhar com Renan a análise técnica para o cálculo da renda mínima.
  - \[Guilherme Malinski\] Discutir Implementação Renda: Consultar a Érica sobre a implementação do campo de atualização de renda confirmada fora do modal de aprovação.
  - \[Guilherme Malinski\] Desenvolver Atualização Renda: Desenvolver a funcionalidade para atualizar a renda confirmada na Person.
  - \[O grupo\] Definir Arquitetura Dados: Discutir a arquitetura global para atualização centralizada de dados de clientes na próxima reunião.
  - \[Aurelio Saraiva, Guilherme Malinski, Henrique Luiz Sousa\] Liberar endpoint link: Liberar endpoint para geracao de link de biometria e documentoscopia sem vinculo com o servico de comunicacao atual.
  - \[Guilherme Malinski, Henrique Luiz Sousa\] Migrar comunicacao: Mapear times que utilizam o envio de link interno via Trust para migrar a responsabilidade do envio para as proprias areas.
  - \[Guilherme Malinski, Renato Filippelli\] Mapear esforço consignado: Realizar levantamento tecnico do esforço necessario para migrar o produto Consignado para o novo redesenho de contracts e API 3.0.
  - \[Henrique Luiz Sousa\] Migrar componentes: Planejar a migracao dos componentes de biometria e documentoscopia para o CJ Widget e descontinuar os microfrontends antigos.
  - \[Guilherme Malinski\] Reorganizar arquitetura: Agendar reunioes recorrentes para discutir a reorganizacao da arquitetura de contracts e a separacao de dominios entre Fintech e Bank.

  
  

### **Detalhes**

  - **Renda mínima para operação de crédito**: Guilherme Malinski iniciou a reunião explicando uma necessidade do time de crédito de visualizar o campo "renda mínima" no portal de operações, uma informação que atualmente reside no Core e não é devolvida no portal ([00:00:01](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.756vef6kavsp)). Essa informação é necessária para validar se o cliente atinge a renda mínima exigida para a operação solicitada. O time concluiu que, em um primeiro momento, seguirão apenas com o valor de renda informado pelo cliente no processo de aquisição, uma vez que a extração dessa lógica do Core para a precificação ainda é uma discussão pendente ([00:01:31](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.wbiwu0gypvyn)). Aurelio Saraiva questionou a origem desse cálculo, e Renato Filippelli esclareceu que a aplicação de origem é o Core, devendo ser transferida para um componente de precificação futuramente ([00:02:39](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.pqoyp7gnj05t)) ([00:06:13](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.1kixmmgn9c08)).
  - **Campo de renda confirmada no backoffice**: Guilherme Malinski trouxe a necessidade de incluir um campo de "renda confirmada" no backoffice para que o time de crédito possa registrar o valor validado através dos documentos enviados pelo cliente ([00:06:59](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.qcxaq6uvzvwa)). A proposta inicial é manter esse campo dentro do componente de renda, com o objetivo de atualizar os dados do cliente no cadastro (Person) após a aprovação da análise ([00:07:54](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.x9gk51bx9ttp)).
  - **Edição de dados e componentes de interface**: Aurelio Saraiva ponderou sobre a localização do campo de renda confirmada, argumentando contra a inclusão de novos campos no modal de "aprovar/rejeitar", pois isso causaria desorganização na interface conforme o número de campos crescer (potencialmente atingindo dez ou mais) ([00:09:02](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.4pg86no2u8z)). A sugestão consensuada foi criar um formulário ou aba dedicada dentro da tela de decisão assistida, reutilizando componentes existentes de "Person" para evitar a duplicação de regras de permissão e lógica de validação ([00:11:00](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.fnsw1k59iypi)).
  - **Arquitetura de atualização de dados**: Os participantes discutiram a responsabilidade pela atualização de dados no sistema, especificamente se isso deve ocorrer via componente de renda ou via orquestrador ([00:13:30](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.x6lf8n9ugx8y)). Renato Filippelli, Aurelio Saraiva e Henrique Luiz Sousa debateram se o BFF, o orquestrador ou o próprio componente deveria persistir os dados na base "Person" ([00:14:21](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.nw1jyauasqg9)). Aurelio Saraiva destacou que o processo envolve cenários complexos de versões de dados e atualizações em diferentes sistemas (como LAP), sugerindo a necessidade de um estudo mais aprofundado para evitar que a aplicação vire um proxy para tudo ([00:16:20](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.foz7nlgud8o0)) ([00:19:17](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.k0g1gx69f7xt)).
  - **Edição de endereço e residência**: Guilherme Malinski explicou que a edição de endereço não foi mapeada para a tarefa atual porque o time de CJ despriorizou essa funcionalidade ([00:21:31](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.oudxjjaefg6c)). Renato Filippelli e Aurelio Saraiva questionaram a estratégia, argumentando que a edição de endereço deveria seguir o mesmo padrão da renda, permitindo ao analista ajustar o dado caso o comprovante diverja do informado, garantindo a integridade da operação ([00:23:27](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.bi86jptxxuo6)).
  - **Consistência do fluxo de edição**: Guilherme Malinski apontou o desafio de manter a edição de dados disponível em múltiplos pontos, como no visualizador de LAP e na decisão assistida, sem criar redundância de desenvolvimento ([00:26:03](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.fqfer4kc3ku0)). Aurelio Saraiva esclareceu que a solução não implica duplicar código, mas reutilizar os mesmos componentes renderizados em locais diferentes para conveniência do usuário ([00:26:56](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.md6ygdco9sgc)). Ficou acordado que, por enquanto, o fluxo de residência permanece conforme definido anteriormente, enquanto a Spike técnica de renda será iniciada para avaliar a atualização no sistema "Person" ([00:20:21](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.hfqy21ozbk5r)) ([00:30:39](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.glvaayw03upo)).
  - **Migração de biometria para a Iris**: Guilherme Malinski questionou a necessidade de migrar a biometria para o Hermes/Iris dentro do componente "Trust" ([00:30:39](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.glvaayw03upo)). Aurelio Saraiva esclareceu que o componente "Trust" deve apenas expor um endpoint que retorna o link de biometria, sem se prender ao canal de comunicação (WhatsApp, SMS, etc.) ([00:31:39](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.xbnbstigswvv)). O canal utilizado para o envio deve ser responsável por consumir esse endpoint e realizar o disparo, simplificando a responsabilidade do componente ([00:33:39](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.slkkdsg539vy)).
  - **Geração de links via LAP ID**: Renato Filippelli e Henrique Luiz Sousa discutiram a viabilidade de resgatar links de biometria e documentos através do "LAP ID" (ID da aplicação). Henrique Luiz Sousa confirmou que as requisições de biometria já retornam o link, facilitando a centralização da informação pela aplicação, independentemente do contexto ([00:34:31](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.3624hsxisesc)).
  - **Modernização do envio de links**: Henrique Luiz Sousa ressaltou que produtos como "Autofim" e "Home" utilizam o envio de links e enfrentam problemas com a migração Hermes/Iris. Aurelio Saraiva sugeriu uma abordagem em duas fases: primeiro, liberar o endpoint com o link para todos, removendo a dependência de comunicação centralizada; e segundo, instruir os times de produto a gerenciarem seu próprio envio de comunicações ([00:35:24](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.l5buqdql1qy)).
  - **Migração de Contratos para Consignado**: Guilherme Malinski propôs uma iniciativa para migrar o Consignado para a nova API de contratos (3.0) e permitir a assinatura em tela, prevendo um aumento na originação de contratos ([00:37:25](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.mqbmccq682mq)) ([00:41:34](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.yrl4p1pdroww)). Aurelio Saraiva alertou sobre a complexidade ("tamanho do buraco"), citando riscos de afetar a originação devido a integrações específicas de Consignado que não existem na LAP ([00:39:42](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.uxnc72u08kr2)). O grupo decidiu realizar uma Spike técnica para mapear o esforço antes de comprometer-se com a mudança ([00:41:34](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.yrl4p1pdroww)).
  - **Migração de componentes de frontend (Trust)**: Henrique Luiz Sousa questionou sobre a migração dos componentes de biometria e documentoscopia para o CJ Widget para evitar a manutenção de dois frontends ([00:43:28](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.ixonep3paa8y)). Aurelio Saraiva confirmou que a migração é simples e factível, recomendando que o time siga com a substituição ([00:44:37](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.z4ww0meqydtg)).
  - **Acoplamento de Contratos com o banco**: Guilherme Malinski perguntou sobre a visão de futuro de "Contratos" conhecer processos do "banquinho". Aurelio Saraiva enfatizou que a tendência é o oposto: Contratos deve conhecer cada vez menos sobre processos bancários, focando estritamente na assinatura de contratos ([00:45:36](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.j8itdp5ipkjp)). O onboarding de contratos deve ser tratado por outra aplicação ou via orquestrador, não dentro do serviço de Contratos ([00:46:32](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.kkedhwd83pgb)) ([00:48:24](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.5qf54vs31w1r)).
  - **Desembolso e multi-SCD**: Guilherme Malinski discutiu o cenário do case "Home", que utiliza a "Ox" para desembolso, diferentemente de outros produtos ([00:50:05](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.ceotw2gg01mn)). Aurelio Saraiva reforçou que a aplicação de Contratos não deve gerenciar desembolsos, pois essa é uma responsabilidade de uma aplicação especializada em pagamentos, devendo Contratos apenas interagir com essa aplicação quando necessário ([00:51:01](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.9boqsdaqzkdm)).
  - **Segregação de responsabilidades e arquitetura**: Aurelio Saraiva defendeu a segregação clara de responsabilidades: Contratos (Fintech/Originação), Desembolso e Gravame (Bank/Serviços de Empréstimo) ([00:53:34](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.6lysyzpas9u2)) ([00:56:07](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.5iic4ds9o4yy)). O time concluiu que a arquitetura atual está misturando escopos e que é necessária uma reunião futura para reorganizar a arquitetura e definir as fronteiras entre as aplicações, garantindo que o Contratos permaneça simples ([00:54:19](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.eftct15t4hia)).
  - **Migração de Contratos e Futura Manutenção**: Aurelio Saraiva destaca a necessidade de garantir que todos os contratos sejam migrados para o sistema Contras, sugerindo que, após essa etapa, a demanda de trabalho se reduzirá à manutenção. Guilherme Malinski concorda com essa perspectiva, observando que, embora melhorias nas interfaces visuais sejam possíveis, o potencial para grandes evoluções diminuirá com o tempo. Henrique Luiz Sousa propõe um cronograma onde o volume de trabalho intenso continue até o final do ano, seguido por uma fase de estabilização no primeiro trimestre do próximo ano, culminando na sustentação dos sistemas ([00:58:17](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.yy244cdls9cz)).
  - **Modernização do CJ Tools e Simplificação de Componentes**: Aurelio Saraiva estabelece um paralelo com a modernização do CJ Tools, explicando que, após a estruturação da base, as atividades serão focadas na manutenção do ecossistema de plataforma de backoffice, sem a necessidade de grandes evoluções ou de uma equipe dedicada exclusiva para componentes individuais. Eles concordam que, à medida que os processos são consolidados e simplificados, a complexidade técnica dos componentes diminui ([00:59:12](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.azr6c5azjapc)).
  - **Análise de Contratos para Pessoa Física e Jurídica**: Guilherme Malinski levanta uma questão sobre a necessidade de incluir contas de pessoa física nos processos de contratos. Aurelio Saraiva esclarece que o foco atual está em contratos de pessoa jurídica, especificamente relacionados a representantes comerciais da Creditas, e expressa incerteza sobre se o esforço para adaptar o sistema a esses casos isolados seria justificável diante do retorno esperado ([00:59:12](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.azr6c5azjapc)).
  - **Encerramento da Reunião**: Guilherme Malinski agradece a Aurelio Saraiva pela disponibilidade e pelas orientações fornecidas, confirmando que as informações compartilhadas oferecem um direcionamento claro para a continuidade das atividades da equipe ([00:59:12](https://docs.google.com/document/d/1Uv4v-IoVUdtd2DZh6dhQjI-ZO1gvGOgDOGYIkmWU9Sc/edit?ouid=108913238464406425154#heading=h.azr6c5azjapc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=dYgCnBrJkz8eq2NMzJdADxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 26, 2026

## **Alinhamento do futuro dos componentes de Contracts e Trust - Transcrição**

### **00:00:01**

  

**Guilherme Malinski:** Ver se o Henrique vem, senão já começa aqui. Boa, Henrique. Beleza.

**Henrique Luiz Sousa:** Beleza. Boa tarde,

**Aurelio Saraiva:** E aí, boa tarde,

**Renato Filippelli:** Boa tarde,

**Henrique Luiz Sousa:** pessoal.

**Guilherme Malinski:** Boa. Eh, galera, vou começar aqui pelos temas. Então, eu tinha colocado no invite da agenda ali os principais temas, tá? Mas vou começar pelo de renda aqui, que é um que a gente tava discutindo. Eh, surgiu uma necessidade do time de crédito na hora da renda para duas coisas,

**Renato Filippelli:** Ja.

**Guilherme Malinski:** tá? Aí vou passar pela que a a Érica respondeu aqui. Não vai dar para mostrar. Ver aqui embaixo. Acho que aqui dá. Eh, uma delas era sobre uma informação que para eles hoje é importante lá para tomar a decisão, que é a renda mínima para operação, tá? Só ele carregar aqui. Boa. É, hoje a gente tem essas informações aqui que são devolvidas ali por pricing,

**Henrique Luiz Sousa:** Так.

**Guilherme Malinski:** certo?

  
  

### **00:01:31**

  

**Guilherme Malinski:** De acordo com o valor da oferta, o limite que ele pode pedir, as taxas, essas informações todas já vêm ali pra gente a partir de pricing, tá? Só que hoje eles utilizam lá do MDO uma informação que é importante, que é essa daqui, ó. Deixa eu só compartilhar a tela do MDO, que hoje ela não é devolvida aqui pra gente no portal de operações, tá? Que é essa renda mínima aqui, ó. Porque a partir da renda que o cliente informa pra gente, ele tem que comprovar a renda que ele informou no leador e ele também tem que atingir essa renda mínima aqui para fazer essa operação que ele tá pedindo. Ou seja, um prazo de 60 meses a parcela esse valor com essas taxas aqui. A gente entendeu com eles lá que era uma necessidade. já trouxe aqui pro Ronaldo e pro time ali também que a gente precisaria construir esse mecanismo para disponibilizar essa informação ali no backoffice também para consulta, mas a gente alinhou que para um primeiro momento eles vão seguir apenas com o valor informado, que é o que o cliente vai precisar comprovar, que é essa renda mensal aqui que ele nos informa lá em Aquisition, tá? Qual que é o problema? Problema assim, né?

  
  

### **00:02:39**

  

**Guilherme Malinski:** No primeiro momento vai vão ser poucos os leads que vão ser aprovados aqui para poder seguir com comprovante de renda, porque ele vai ter que confirmar a renda que ele informou lá no lead e eles não vão ter o parâmetro da renda mínima paraa operação, para passar mais uma galera também, independente da renda que ele informou, tá?

**Aurelio Saraiva:** Mas, ó, ó, Gu, eh, a renda mínima vem da onde? Quem calcula isso?

**Guilherme Malinski:** Boa.

**Aurelio Saraiva:** O cliente

**Guilherme Malinski:** O Renan não não a renda mínima.

**Aurelio Saraiva:** informa.

**Guilherme Malinski:** O Renan comentou que isso daí vem lá de uma aplicação do core para fazer esse cálculo, tá? Então tem toda uma discussão de remover isso do core, passar para prem poder realizar esse cálculo de renda mínima, tá? Isso não pode

**Renato Filippelli:** É, é, é assim,

**Guilherme Malinski:** falar.

**Renato Filippelli:** core é como funciona hoje. Aí as aplicações hoje plataformizadas que tem que ter esse novo, eu não sei se tem, né? A gente ficou de ver com pricing, mas tem que ter esse contexto de trazer essa informação pra gente ou uma política que hoje não existe essa informação disponibilizada.

**Aurelio Saraiva:** Mas Eu ainda tô lado dúvida por que que a gente precisa da de uma renda mínima que vem de outro lugar, sendo que eu já passei pro price e análise de crédito, sendo que ali já foi calculado quanto deveria inclusive ser a renda mínima,

  
  

### **00:03:56**

  

**Aurelio Saraiva:** né?

**Guilherme Malinski:** Boa.

**Aurelio Saraiva:** Tipo, por que que por que que eu preciso de uma informação que não faz parte de price,

**Guilherme Malinski:** Ja.

**Renato Filippelli:** F.

**Aurelio Saraiva:** sabe? E o que que essa informação ela tem de mais precisa com relação aos cálculos de price ali, sabe? e e análise de crédito, né? Porque a pessoa não tá comprovando. Aliás, eh assim, é um cálculo arbitrário, né? Com base em alguns parâmetros, né? eh que o COR faz fora da política de risco.

**Guilherme Malinski:** Certo? Hoje eles utilizam ela como base para quê, né? Deixa eu tentar lembrar lá que é meio confuso, mas ele o cliente que informa essa renda aqui lá em Aquisition pra gente, certo? a renda que ele ganha e ele tem que comprovar essa renda aqui. Aquela renda mínima, ela eh ela pode ser inferior a esse valor renda mensal aqui que ele me informou, tá? Então, em teoria o cliente teria que, vamos supor que o cliente me informou 20.000 aqui de renda mensal, mas a renda mínima dele, aí compartilhando a tela aqui para aquela operação é apenas de 1500. Se o cliente consegue confirmar até 1500 e não os 10.000, ele consegue seguir com uma contratação dessa operação aqui, sem precisar comprovar os 10.000 lá que ele os 20.000 que ele informou lá no Lead Farming de Acquisition, tá?

  
  

### **00:05:22**

  

**Guilherme Malinski:** Isso eu não sei o por que foi construí.

**Aurelio Saraiva:** Tá, mas mas se o cliente Mas se o cliente comprovar os 20.000 ele segue,

**Guilherme Malinski:** Foi perfeito. Ele segue. Ele segue.

**Aurelio Saraiva:** né? Ou seja, eu vou eu vou mandar ali,

**Guilherme Malinski:** Aham.

**Aurelio Saraiva:** né, na tela de de

**Guilherme Malinski:** Sim.

**Aurelio Saraiva:** renda.

**Guilherme Malinski:** Ele consegue seguir também se ele comprovar o valor total que tá lá. Só que a maioria dos casos não comprova o que tá lá informado em acquisition. Eles informam um pouco menor, né? com prova um pouco menor. E aí essa renda mínima é quase como se fosse uma um risco que eles podem seguir porque tá dentro da operação para contratar, sabe?

**Aurelio Saraiva:** OK,

**Guilherme Malinski:** Então aumenta a elegibilidade pra gente aprovar os leads de confirmar a renda e sem sem precisar

**Aurelio Saraiva:** entendi.

**Guilherme Malinski:** solicitar refluxo, sem nada, entendeu? É mais para isso ali. Mas aqui eu trouxe um parâmetro muito ruim, né? 20.000 renda informada e 1500 renda mínima não vai ser assim, né?

  
  

### **00:06:13**

  

**Aurelio Saraiva:** né? É.

**Guilherme Malinski:** a renda mínima vai ser um pouquinho mais próxima.

**Aurelio Saraiva:** Então, se o cara errar, se o cara errar, ele vai errar por, sei lá, 2.000, 3.000,

**Guilherme Malinski:** Isso é isso. Exato. Não é por tudo isso não, né? Mas é isso, sabe? Então esse é um parâmetro que tem essa discussão que o Renato falou.

**Aurelio Saraiva:** né?

**Guilherme Malinski:** Isso é uma hoje é uma aplicação do core que pega os dados de pricula isso internamente. E aí a sugestão é justamente algum componente, aí a gente entende que o mais certo é price mesmo, ter o domínio disso para que componha isso, tá?

**Aurelio Saraiva:** Tak.

**Guilherme Malinski:** Mas para um primeiro momento não tem problema. O único ponto é, o cliente vai ter que confirmar o que ele informou. Se ele não confirmar o que ele informou ou tiver muito muito longe, não vai aprovar. Então vai ser menos leads ainda sendo passados ali aprovados, tá? Mas num primeiro momento tá tá legal.

**Aurelio Saraiva:** Uhum. Tá legal.

  
  

### **00:06:59**

  

**Aurelio Saraiva:** É,

**Guilherme Malinski:** Beleza,

**Aurelio Saraiva:** acho que vale entender onde que tá esse cálculo lá e ter que levar para outro lugar isso, né? Eh, mas assim,

**Guilherme Malinski:** boa.

**Aurelio Saraiva:** eu já viria com alguém aí já para rodar o o Cloud Code lá nesse local e entender o que que faz de cálculo, né? Entender qual que é a fórmula por da magia por trás

**Guilherme Malinski:** Boa. Eu passei pro Renan, se eu não me engano,

**Aurelio Saraiva:** aí.

**Guilherme Malinski:** ele ficou um tido, mas eu posso alinhar com ele de novo aqui, tá? Para ele poder dar essa análise lá. Aí, boa. O outro ponto é como eu ainda nesse mesmo raciocínio, o cliente tem que me comprovar 20.000 lá que ele informou, ele comprova 21. Quando ele comprova 21, o time de crédito, eles precisam vir aqui e colocar qual que foi a renda confirmada do comprovante desse cliente. Isso, se eu não me engano, influencia aí algum processo de política de TopAP lá para TopAP depois, tá? Essa renda confirmada aqui em algum processo da esteira ela é usada.

  
  

### **00:07:54**

  

**Guilherme Malinski:** E aí paraa nova esteira a gente teria que ter isso em algum lugar aqui. E aí a nossa sugestão foi que ele ficasse dentro do componente de renda mesmo, tá? Então a gente já colocou ele aqui. Aí só para contextualizar, cliente enviou dois comprovantes aqui de renda. Já confirmamos que é uma ação sobre vários documentos que pode ter aqui. No cenário que o analista lá de crédito ele vai aprovar, teria aqui o campo de renda confirmada. E esse renda confirmada, a gente entende que ele deveria atualizar a person desse cliente com a renda que ele realmente tem, que foi confirmada no no comprobante. A gente entendeu na reunião que teria uma teve algum alinhamento prévio de que não poderia atualizar dados a partir de uma aprovação, reprovação ou penciar aqui alguma coisa, né? Mas aí a gente entende que paraa renda principalmente seria legal atualizar lá em terça. A gente só queria ver se faz sentido e se pode seguir assim, tá?

**Aurelio Saraiva:** Sim. Não, acho que faz, faz sentido sim, tá? Eh, assim, acho que a gente pode ter a atualização de outros dados, tá? Por exemplo, endereço também, sabe?

  
  

### **00:09:02**

  

**Aurelio Saraiva:** Ve a pessoa manda comprovante endereço e que a gente não fez OCR e a gente precisa fazer uma correção, sabe? Só que eu acho que o o local onde a gente deveria salvar essas informações deveria ser na eh na tela da decisão assistida e não só no na confirmação aí, tá? Eh, eu acho que se a gente colocar aí, sabe, a gente vai começar a virar uma uma eh disfunção, tá? E bagunça no layout, sabe? Hora a gente vai colocar uma informação no modal, ora a gente vai colocar uma aba dentro desse assistir porque eu vou ter 10 campos. Então quando tem um campo eu boto ali, dois campos boto ali, mas quando eu tiver 10 campos, eu boto lá, ou seja, vai virar uma bagunça, tá? Então eu levaria isso para conversar com a Érica, né, para ver como que a gente coloca isso como não necessariamente dentro dessa aba aí, tá? tal lá mesmo poderia ter dentro da própria decisão assistir poderia ter um formulariozinho ali, editar eh atualizar a renda confirmada, né? Então, e aí ele edita persono que tem que fazer ali, tá? Mas eu só trataria lá dentro e não dentro do modalzinho,

  
  

### **00:10:08**

  

**Renato Filippelli:** É,

**Aurelio Saraiva:** sabe?

**Renato Filippelli:** aí só acho que só no mais detalhe no que eu tô falando, Gui, eh, o modal é a provar e rejeitar.

**Aurelio Saraiva:** E e o motivo, né? provar rejeitar motivo e

**Renato Filippelli:** Exato. Aí se tiver alguma

**Henrique Luiz Sousa:** E o modal é defult, né?

**Renato Filippelli:** atualização,

**Henrique Luiz Sousa:** Ele é default para todos,

**Aurelio Saraiva:** descrição.

**Henrique Luiz Sousa:** todo mundo que usa o componente,

**Renato Filippelli:** isso aí deixar as peculiaridades para pra tela mesmo,

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** sabe? Porque aí cada um pode ter o a sua regra de negócio ou os seus campos, né, como ele falou.

**Aurelio Saraiva:** Sim, poderia ter uma aba ali assim editar renda renda do cliente, sabe?

**Guilherme Malinski:** como tá ou tipo, sei lá, uma coisa muito simples aqui, aqui do lado, editar renda confirmada do cliente para não ficar dentro do modal, mas fazer parte aqui dessa tela de renda, né?

**Aurelio Saraiva:** Isso

**Guilherme Malinski:** Tá bom, eu posso falar com ela lá aí para uma primeira entrega a gente entende que tudo bem.

**Aurelio Saraiva:** sim

**Guilherme Malinski:** uma uma coisa mais simples ali, só para compor o

  
  

### **00:11:00**

  

**Aurelio Saraiva:** é e tal. Não, aí que tá.

**Guilherme Malinski:** o

**Aurelio Saraiva:** Eh, uma coisa mais simples ali vai afetar outros componentes porque tá todo mundo usa aquele modal, tá?

**Guilherme Malinski:** Ah, não, fora, fora mesmo. Tá, já trazendo uma sugestão fora ali do dentro do modal aprovar.

**Aurelio Saraiva:** Ah, tá fora.

**Guilherme Malinski:** Isso é não,

**Aurelio Saraiva:** Eu entendi que simples a gente botava dentro do modal,

**Renato Filippelli:** อ

**Guilherme Malinski:** alguma coisa simples aqui fora, tá? Aqui como o anexo saiu daqui agora, sobra esse espaço aqui também para alguma coisa. Eu vejo com

**Aurelio Saraiva:** tá?

**Henrique Luiz Sousa:** Não poderia ser um item embaixo. A gente tem o comprovante um, comprovante dois e aí uma tarefa aí para eh renda confirmada para ele pra

**Guilherme Malinski:** ela.

**Henrique Luiz Sousa:** pessoa preencher. Não sei se funcionaria bem,

**Aurelio Saraiva:** Eh, dá uma olhada pra gente, talvez colocar numa aba separada,

**Henrique Luiz Sousa:** né?

**Aurelio Saraiva:** tá? Porque aí tá entra na na mesma situação, tá? Eu posso ter um campo agora e depois 10 campos.

  
  

### **00:11:44**

  

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** E aí a gente vai ter 10 campos um abaixo do outro aí em forma de lista,

**Henrique Luiz Sousa:** É,

**Aurelio Saraiva:** sabe? E aí a gente começa a aumentar,

**Henrique Luiz Sousa:** entendi.

**Aurelio Saraiva:** tipo, por uma decisão assistida eu faço de um jeito, por uma outra decisão eu faço de outro, né? Aí eu tenho layouts diferentes,

**Henrique Luiz Sousa:** É,

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** essa aba separada poderia ser até eh, do componente global ali, né? Então, é uma, sei lá, eh, embaixo de notas ali, ações ou alguma coisa assim que criasse uma área para todo mundo poder usar isso, né? Cada componente incluiu seus pontos de ação

**Aurelio Saraiva:** Sim, sim.

**Henrique Luiz Sousa:** aí.

**Aurelio Saraiva:** E eu consideraria utilizar os painéis já pronto de person, tá? São dados de person. Então assim, lá dentro de

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** persono, contato, eh dados pessoais, assim, eu já tenho, né? Então eh não faz sentido eu recriar um formulário aqui. Faz sentido.

  
  

### **00:12:40**

  

**Aurelio Saraiva:** É, eu vou chamar aquele bloco daquele de person aqui dentro, sabe? Então tem que pensar nesse reaproveitamento. Por quê? Porque senão vocês vão ter que repementar a chamada de IPI, validação, controle de permissão, sabe?

**Henrique Luiz Sousa:** Uhum. Quando você fala o bloco é um componente no MFE lá também de de person.

**Aurelio Saraiva:** Então,

**Henrique Luiz Sousa:** É

**Aurelio Saraiva:** isso, isso não chega a ser um MF,

**Henrique Luiz Sousa:** isso.

**Aurelio Saraiva:** né? Mas é, ele é um componente interno que ele é reutilizável, né?

**Henrique Luiz Sousa:** Hum.

**Aurelio Saraiva:** Por exemplo, cada aba,

**Henrique Luiz Sousa:** Tá.

**Aurelio Saraiva:** cada aba do da proposta ali, né, na etapa anterior, né, ele é um componente, né? Então eu tenho componente price, ele vem do componente price,

**Henrique Luiz Sousa:** Mhm.

**Aurelio Saraiva:** os dados pessoais ele vem do componente de person, né? Não vem não é criado o novo componente de person, é o mesmo componente de person, né? Sendo carregado ali, né? Então a mesma coisa aqui,

  
  

### **00:13:30**

  

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** É, mas aí a gente tem o componente para

**Aurelio Saraiva:** Aí eu eh muito provavelmente tem,

**Henrique Luiz Sousa:** edição,

**Aurelio Saraiva:** tá? Tem que dar uma double check ali. Renda, não sei, tá?

**Henrique Luiz Sousa:** tá?

**Aurelio Saraiva:** Não tenho certeza se renda tem lá, tá? Mas tem muitos dados, né?

**Henrique Luiz Sousa:** É que no no caso da renda seria mais simples a gente só pedir pra pessoa digitar a renda aí e nosso backend e fazer a requisição, né, para person, mas aí vai passar pelo que você falou,

**Aurelio Saraiva:** É sim.

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** É a minha

**Aurelio Saraiva:** É, mas pensar, sabe? Por causa e só pra gente não replicar regras de permissionamento,

**Renato Filippelli:** dúvida.

**Aurelio Saraiva:** sabe? Imagine só, eu mudo a permissionamento lá do de um local, afeta outro porque tá diferente, né?

**Henrique Luiz Sousa:** Sim.

**Aurelio Saraiva:** Ou eu libero permissão para quem não devia,

**Renato Filippelli:** Eu

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Fala aí, Renato.

  
  

### **00:14:21**

  

**Henrique Luiz Sousa:** Ah.

**Renato Filippelli:** ia comentar, Orélio, que que você acha melhor a gente estruturar pensando no médio a longo prazo, que n produtos vão fazer mais isso, né? Alterar renda. Então, por exemplo, eh quem seria responsável em chamar a personar eh alterar esses dados? Seria o BFF direto ou componente de renda? que tem que ter essa componente de renda, talvez back

**Aurelio Saraiva:** Não, direto com P mesmo,

**Renato Filippelli:** end,

**Aurelio Saraiva:** tá? Acho que acho que não precisa passar com renda,

**Henrique Luiz Sousa:** Sì.

**Aurelio Saraiva:** não, tá? Eh, até até porque essa informação não é nem usada ali para tomar uma decisão interna,

**Renato Filippelli:** vão ter,

**Aurelio Saraiva:** né?

**Renato Filippelli:** pode ter casos que o componente, o próprio componente de renda, ele pode atualizar essa informação se vier de um, de uma política, eh,

**Guilherme Malinski:** John CR CR

**Renato Filippelli:** de OCR, no

**Aurelio Saraiva:** Угуm.

**Guilherme Malinski:** é entizar os dados e aí a gente toma uma decisão por fora.

**Renato Filippelli:** caso.

**Guilherme Malinski:** agora sem precisar ser do componente, entendeu?

**Henrique Luiz Sousa:** Mas aí não seria o backofice mesmo quem quem teria ter essa responsabilidade de atualizar,

  
  

### **00:15:28**

  

**Guilherme Malinski:** Eh Ja.

**Henrique Luiz Sousa:** uma vez que alguém vai validar e inicialmente ele vai digitar manualmente, né, esse valor, mas a gente pode chegar num ponto de ter esse valor já vindo da política e ainda assim o backoffice já poderia eh recebendo essa informação, cuidar da atualização da person.

**Renato Filippelli:** Mas eu entendo que talvez a gente nem pode nem ter backofice, ser de fato uma política de ponto a ponta,

**Henrique Luiz Sousa:** Hum. Ah, mas vai passar pelo orquestrador de qualquer forma,

**Renato Filippelli:** sabe?

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** Então,

**Henrique Luiz Sousa:** Aí talvez o orquestrador chamar isso,

**Renato Filippelli:** mas aí pensando em é,

**Henrique Luiz Sousa:** não sei. Também tô bem.

**Renato Filippelli:** não, é justamente esse ponto,

**Henrique Luiz Sousa:** Tentando achar o melhor.

**Renato Filippelli:** eh, como pode ser n produtos, isso já poderia ser de responsabilidade do componente de renda.

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** Se ele entender que as aprovações ou o orquestrador,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** não sei, eu tô na dúvida, eu tô pensando alto aqui também,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** mas de já persistir isso automaticamente,

**Henrique Luiz Sousa:** Personal, né?

  
  

### **00:16:20**

  

**Renato Filippelli:** sabe?

**Henrique Luiz Sousa:** Ou seria seguiria uma linha parecida com o que é feito? em biometria, por exemplo, teria um evento ali dessa de renda, alguma coisa assim, e person escutaria esse evento e faz faria atualização, estilo que que acontece hoje com a Trust de lá, né?

**Aurelio Saraiva:** Eh, tô pensando, é que eu não sei, tá? Eh, que talvez a gente tenha uma orquestração de algo que a gente não sabe como resolver ainda,

**Henrique Luiz Sousa:** Угуm.

**Aurelio Saraiva:** tá? Por exemplo, se eu recebo uma atualização de renda via evento, né? Eh, vai ficar uma edição lá dentro de PSO, tá? Ou seja, lá dentro de peça, eu escuto evento, faço a edição ali. Aí eu gerei, eu tô apto pela versão 10 e eu gerei a versão 11.

**Henrique Luiz Sousa:** Угу.

**Aurelio Saraiva:** E aí eu preciso fazer com que essa versão 11, ela seja atualizada na Lap.

**Henrique Luiz Sousa:** na lápid.

**Aurelio Saraiva:** A LAP precisa agora vincular a versão 11,

**Henrique Luiz Sousa:** Verdade.

**Aurelio Saraiva:** só que não sabe qual que é a LAP que ela tá que veio aquela informação.

  
  

### **00:17:25**

  

**Aurelio Saraiva:** E a LAP talvez não tenha referência de que aquela edição em Person referente à aquela

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** operação. Eh, tem um os cenários complexos aí, né? Agora, se eu tiver dentro da própria do próprio BFF ali,

**Henrique Luiz Sousa:** M.

**Aurelio Saraiva:** né, minimamente eu consigo resolver isso, ainda que não é da melhor forma, que é eh eu chamo o IPI de person ali pelo backoffice, faço a edição, ele vai me devolver a versão e depois eu atualizo a L application com a versão quando eu precisar

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** também poderia,

**Henrique Luiz Sousa:** Não faria sentido isso ser um step também, um step de atualização na no

**Renato Filippelli:** Isso é o quê?

**Henrique Luiz Sousa:** orquestrador.

**Renato Filippelli:** É que o orquestrador ele é macroetapas, ele não tem essa micro,

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** por exemplo, ele entende que é renda, sabe?

**Henrique Luiz Sousa:** Aham.

**Renato Filippelli:** E quem

**Henrique Luiz Sousa:** Não, mas eh dig, diria assim, ó, tipo, após a conclusão de renda ali, a gente tem algum step de atualização de dados, por exemplo.

**Aurelio Saraiva:** Mas eu tirei criar criar uma outra tela de backofice para isso.

  
  

### **00:18:25**

  

**Henrique Luiz Sousa:** E aí o orquestrador? Ah, ele ele o a step dele é sempre atrelado a uma tela.

**Aurelio Saraiva:** uma tela.

**Henrique Luiz Sousa:** Ah, tá.

**Aurelio Saraiva:** Sim,

**Henrique Luiz Sousa:** Putz.

**Aurelio Saraiva:** na verdade três três itens, né? Ou é uma política,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** um background, ou é uma tela do cliente,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** ou é uma tela do consultor.

**Henrique Luiz Sousa:** Entendi. Entendi. Se tivesse uma alguma um processamento em background só para ele, ele poderia abstrair isso, já fazer essas atualizações na pers e onde precisar. E ficaria fácil para reaproveitar paraas outras esteiras também,

**Renato Filippelli:** Cara, eu tô eu tô enxergando,

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** Aurélio, que esse recurso faz sentido tá na Lap. A LAP atualiza Person, que atualiza a versão de

**Aurelio Saraiva:** É, mas aí se eu faço isso,

**Renato Filippelli:** Personal.

**Aurelio Saraiva:** eh, É, lap vai ter que ser proxy para qualquer dado inerson.

**Renato Filippelli:** E é o que é,

**Aurelio Saraiva:** Não só não só tá a

  
  

### **00:19:17**

  

**Renato Filippelli:** né? Mas eu entendo que tá faz sentido,

**Aurelio Saraiva:** também.

**Renato Filippelli:** porque de fato a gente precisa dar duas voltas para fazer isso, né? Eh, tando tudo na LAP como proxy, seria uma volta só, uma chamada de API. Ele já faz tudo.

**Aurelio Saraiva:** Sim. É.

**Renato Filippelli:** Mas acho que é é

**Aurelio Saraiva:** Ah, é, a gente precisa conversar melhor, tal, talvez, tá?

**Renato Filippelli:** desculpa.

**Aurelio Saraiva:** Não sei se na laps ali, talvez, não sei. Eh, tem que pensar, mas é meio meio complexo deixar fazer uma aplicação virar proxita hoje. E assim, hoje person já é eh long para par em alguns produtos e a gente tá querendo matar.

**Renato Filippelli:** Beleza.

**Henrique Luiz Sousa:** É,

**Aurelio Saraiva:** Mas vamos conversar, mas eu acho que é uma bom bom ponto aí,

**Henrique Luiz Sousa:** é o o

**Aurelio Saraiva:** tá? A gente tem que resolver esse ponto de vai e volta aí,

**Henrique Luiz Sousa:** é acho que o fator que complica é porque a Luan não precisa saber que teve atualização na person,

**Aurelio Saraiva:** né?

**Renato Filippelli:** É,

**Henrique Luiz Sousa:** né?

  
  

### **00:20:21**

  

**Renato Filippelli:** a gente discutiu de ter eventos ali, mas eh acho que temos mais insumos para retomar esse tema aí.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Mas na prática hoje como ficaria? atualiza direto em personal e tem um end point do back end de auto equity que faz esse merge na lap com alteração de perso. Então seriam duas chamadas aí.

**Aurelio Saraiva:** Sì.

**Guilherme Malinski:** Aí, só para alinhar, então, eh, nesse primeiro momento que a gente coleta essa renda aqui em algum lugar aqui da tela do componente de renda, a gente de touch que desenvolveria para salvar lá em person primeiro, certo? Depois a gente revisita. É isso, dessa forma manual, né?

**Renato Filippelli:** É, não só personal, mas eh como eu posso dar o nome disso?

**Henrique Luiz Sousa:** Угу.

**Renato Filippelli:** Mas também é atualizar personal. Isso já tem um recurso já.

**Guilherme Malinski:** Ah, tá. Tá bom. Atualizar na

**Renato Filippelli:** Pronto, é só atualizar os dados em person.

**Guilherme Malinski:** LP

**Renato Filippelli:** Aí o segundo seria atualizar person atual. Aí você pode colocar aí auto equity lo back end. Acho que fica claro que já tem.

  
  

### **00:21:31**

  

**Aurelio Saraiva:** É,

**Guilherme Malinski:** Lance. Sim.

**Aurelio Saraiva:** mas Uhum.

**Henrique Luiz Sousa:** Ja.

**Renato Filippelli:** Pode ser.

**Aurelio Saraiva:** Mas vamos conversar o na próxima reunião, ô Renato,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** porque eu acho que a gente não vai escapar muito de ter o algum local como um proxy aí, tá?

**Renato Filippelli:** É tipo, se ficar no auto long, aí a gente fica naquele cenário, cada produto vai ter seu back end e a lap já tá meio que evoluindo para ser isso,

**Aurelio Saraiva:** É sim. Não,

**Guilherme Malinski:** Ja.

**Renato Filippelli:** né?

**Aurelio Saraiva:** mas aí é a gente tem o orenário que é talvez auto long a gente renomeie para todos os produtos,

**Guilherme Malinski:** Apertei

**Aurelio Saraiva:** né? Porque no final ele não tem tanta especialização assim.

**Guilherme Malinski:** sem querer. Eh, boa. Beleza. Aí depois a gente decide aqui onde põe essa informação da renda e beleza. Aí, só para alinhar o de residência, a gente não mapeou a tarefa para edição de residência aqui, tá? Porque isso daí tinha ficado previsto lá pro time do Cuz a edição de dados aí ia ser acho que no visualizador de lap lá, alguma coisa do tipo.

  
  

### **00:22:31**

  

**Guilherme Malinski:** Só que daí a gente não pegou mais o status lá com o André como que tava, tá? Mas aí a gente já alinhou com formalização também, tá? O status que eles seguiriam lá. Só ia aprovar da mesma forma que eles identificam que tá aprovado. Se por algum motivo precisasse alterar algum dado, alguma coisa, eles iam fazer a reprova ali, ia ter o fallo antigo, tá? enquanto essa discussão tá pendente

**Renato Filippelli:** Mas Gui, isso é meio estranho.

**Guilherme Malinski:** ali,

**Renato Filippelli:** Tipo, eu entendi a estratégia, mas não faz sentido a gente também já possibilitar nessa tela.

**Guilherme Malinski:** cara. É que eu não sei se faz parte do do da responsabilidade de Trust cuidar dessa edição de dados dentro do da decisão assistida de residência, entendeu? Decidindo com a Érica, ela acha que não faz sentido eu incluir um monte de campo aqui, que é o ponto que a gente tava comentando um tempo atrás e até o que o Aurélio falou e ter, tá? Eu posso ter uma tarefa para residência, mas sei lá, se no futuro eu pego duas, três e ter vários campos aqui para alterar essa residência nessa tela aqui, sabe?

  
  

### **00:23:27**

  

**Guilherme Malinski:** Então

**Renato Filippelli:** Mas renda é justamente o esse ponto que hoje é um campo.

**Guilherme Malinski:** assim,

**Renato Filippelli:** É a mesma coisa para mim,

**Aurelio Saraiva:** Eu

**Renato Filippelli:** sabe? Só tá mudando o tipo de de operação

**Aurelio Saraiva:** não, pera aí, eu não entendi o caso que que

**Guilherme Malinski:** é que pra residência hoje a gente não tá

**Renato Filippelli:** aí.

**Aurelio Saraiva:** é

**Guilherme Malinski:** prevendo nem permitir nenhum tipo de alteração de endereço no componente de residência, tá?

**Aurelio Saraiva:** não. Beleza, mas ok.

**Guilherme Malinski:** Aí,

**Renato Filippelli:** Mas tipo,

**Guilherme Malinski:** o que o Renato?

**Renato Filippelli:** a proposta vai rejeitar. Eh, eu acho que deveria ter a se tomando comprovante, se não for por enquanto a gente não tem OCR, mas aí o analista poderia preencher essas informações também da mesma forma que a

**Guilherme Malinski:** é que a sugestão de design não era que fosse aqui dentro,

**Renato Filippelli:** renda

**Guilherme Malinski:** entendeu? Aí ficou uma um pontinho aberto, era que fosse na lá no aqui, ó, que fosse aqui a própria edição de endereço, sabe? ou lá

**Renato Filippelli:** aqui que

  
  

### **00:24:17**

  

**Aurelio Saraiva:** Não, beleza. A gente pode colocar renda também aí, sabe?

**Renato Filippelli:** Ja.

**Aurelio Saraiva:** E aí a gente coloca um modelo de permissionamento ali, tá? Mas eh o ponto a gente só tem que tomar cuidado é se se aquela atualização ela é importante paraa

**Guilherme Malinski:** no

**Aurelio Saraiva:** aprovação ou se é uma informação que eh tá sempre só persistida no foco, sabe? Então se ela é importante para aprovação, ela deveria estar lá, né? Se ela é a o que eu digo, é em todo caso vai ser importante, né?

**Renato Filippelli:** É,

**Aurelio Saraiva:** Mas é não,

**Renato Filippelli:** ele pode mandar um comprovante que não é o que ele preencheu, mas é um comprovante dele. Aí a informação tem que tá atualizada porque é de fato o endereço que dá operação,

**Aurelio Saraiva:** talvez.

**Renato Filippelli:** sabe?

**Guilherme Malinski:** e vai pro contrato, endereço, vincula Gravame, é para tudo. Mas eh aí o ponto que Designer levantou, que daí até a gente chamou a Carol lá,

**Renato Filippelli:** Exato.

**Guilherme Malinski:** a Carol Ganev para alinhar, era que a edição deveria estar em algum ou aqui ou num primeiro momento no visualizador de lápis, tá?

  
  

### **00:25:13**

  

**Guilherme Malinski:** Só que pelo que eu entendi, o time de CJ despriorizou essa edição de campos, tá? Então, a gente

**Renato Filippelli:** É, é que são coisas diferentes, Gu.

**Guilherme Malinski:** M.

**Renato Filippelli:** É uma operação assistida que a gente que o analista tá analisando uma proposta, o outro é por fora que você tá dizendo que ele vai atuar os dados por fota por fora, não através da proposta. Isso não tem sincronismo nenhum com a proposta atual, com a análise da proposta atual, da tarefa, né? Desculpa, foi muito genérico. Tô no tô no foco da tarefa de residência. Se eu for abrir outra tela para editar os dados do cliente,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** ele não tem vínculo. Tem que ser na, de fato, na tarefa de de endereço.

**Guilherme Malinski:** É, mas tá.

**Renato Filippelli:** A mesma coisa que a gente tá falando pra renda, é o mesmo comportamento.

**Guilherme Malinski:** É, aí aí é a mesma coisa paraa renda. A design também não concorda de ser ali, tá? É, é isso que eu ponto, sabe? A tarefa deveria ser só olhar o documento,

**Henrique Luiz Sousa:** Что?

  
  

### **00:26:03**

  

**Guilherme Malinski:** aprova ou o documento. A alteração do dado deveria ser um um padrão em algum lugar para todo mundo alterar o dado que quiser, entendeu?

**Aurelio Saraiva:** É,

**Guilherme Malinski:** Porque, por exemplo,

**Aurelio Saraiva:** também eu eu não termina,

**Guilherme Malinski:** falar é que é que tipo assim,

**Aurelio Saraiva:** termina aqui.

**Guilherme Malinski:** só por exemplo, p\*\*\*, eu vou atrelar, trocar o endereço apenas enquanto uma atividade estiver pendente pro resto do processo inteiro, sabe? Ou a renda, sabe? Eu acho que essas informações elas deveriam ser permitidas edição enquanto um contrato não foi gerado, sabe? Porque e se o analista trocou errado? E aí ent não não sei,

**Renato Filippelli:** Não, mas são duas coisas. Acho que tem que ter os dois mesmo.

**Guilherme Malinski:** eu não cons Ah, tá. Mas aí é é redundância de desenvolvimento, eu acho. Não sei,

**Aurelio Saraiva:** Não, mas é que tá Não, não é redundância de desenvolvimento,

**Guilherme Malinski:** sabe?

**Aurelio Saraiva:** é a forma como a gente desenvolve, tá? Porque assim, eu posso usar exatamente o mesmo componente lá na tela de visualizador de lap e usar exatamente o mesmo componente aqui.

  
  

### **00:26:56**

  

**Aurelio Saraiva:** Eu tô apenas chamando ele,

**Guilherme Malinski:** Угу.

**Aurelio Saraiva:** sabe? É uma questão só de eu tô eu tô trazendo para cá como eh apenas para conveniência de quem tá fazendo o processo de edição, não significa que não esteja lá, tá? A mesma coisa, ó, a gente tem duas abas aí, tá? Eh, extras em decisão assistida, tá? que é resumo da proposta e histórico. Cara, não é dois, não é duas telas diferentes na visualização. Aqui é exatamente a mesma componente, ou seja, ele tá só apenas renderizando aqui também, tá? Então, eh, tem muito nessa questão de o como a gente desenvolve, né, e não necessariamente duplicar coisa, sabe? Eu acho que a gente poderia trazer algumas coisas para cá para simplificar no que para quem tá editando, que é, cara, eu tô na tela aqui já. Por que que eu tenho que clicar lá em cima naquele botão? Quer ver onde é que tá ali? Tinha um botão aí aperta eh eh outra proposta lá que abre a tela de visap, né? Eh, para poder ir lá e editar.

  
  

### **00:27:57**

  

**Aurelio Saraiva:** Eu poderia trazer informação para cá para poder editar, sabe? Não significa que eu levar para lá, eu não deveria colocar aqui também. Eu deveria colocar aqui também nos dois locais, certo?

**Guilherme Malinski:** Entendi. Permitir os dois lugares para trocar

**Renato Filippelli:** É que assim que é o que o Aurélio tá dizendo é que é um sog,

**Aurelio Saraiva:** Sim.

**Renato Filippelli:** tipo oponente ele é extensível,

**Guilherme Malinski:** os

**Renato Filippelli:** né? Fazendo, né? Na na no principal lá de person é possível a gente fechar só essa abinha de endereço para cá e tecnicamente seria a mesma coisa.

**Guilherme Malinski:** quem puxa.

**Renato Filippelli:** Era um só, sabe?

**Guilherme Malinski:** Boa aí, só para separar o o aí trust puxaria para fazer. Certo?

**Renato Filippelli:** Acho que quem cara eh é meio

**Guilherme Malinski:** Porque aí só Alinando,

**Aurelio Saraiva:** Så

**Guilherme Malinski:** hoje fica pronto já o backofice de residência,

**Renato Filippelli:** e

**Guilherme Malinski:** tá? O time conseguiu correr, o Alcov ajudou e ele tá pronto desse jeito aqui, olhando desse jeito aqui.

**Renato Filippelli:** então,

  
  

### **00:28:48**

  

**Guilherme Malinski:** Tá,

**Renato Filippelli:** mas o ponto de tá fora dessa tela é que o endereço não vai ser persistido numa proposta.

**Aurelio Saraiva:** Угуm.

**Guilherme Malinski:** eu não, eu que eu não consigo dividir ainda. Para mim é a mesma coisa. Você não falou que o que reflete aqui é o que tá lá no visualizador de lápis, que reflete a PSA? Eu não entendo, irmão. Isso aqui é o que tá lá, certo? No visualizador de lápis, esse endereço aqui, dado de endereço, contato pessoal, certo? Uma vez que eu permito uma edição aqui, ele não reflete para lá. Não sei, eu não tô entendendo o que que não persisti na proposta significa, sabe? Não persistir na proposta, tá? Tá querendo dizer o Renato?

**Renato Filippelli:** tá? É hoje essa tela não com não tem a capacidade de chamar a atualizar a Person. Ele só atualizaria a

**Guilherme Malinski:** Entendi. E aí o que vai seguir o,

**Renato Filippelli:** Person.

**Guilherme Malinski:** por exemplo, o que eu vou puxar para gerar o contrato daquele cliente vai ser os dados que estão na láp e não diretamente de person.

  
  

### **00:29:46**

  

**Guilherme Malinski:** Não é isso?

**Renato Filippelli:** É, não tem não, tá? Não tô vendo esse link,

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** Tá? É, isso a gente pode resolver talvez de uma forma global, tá, Renato? Porque a gente vai ter edição de vários locais. A gente vai ter que criar uma forma de atualizar os dados da Lap em todo a cada edição,

**Renato Filippelli:** É, é, é isso que a gente precisa conversar,

**Aurelio Saraiva:** né?

**Renato Filippelli:** mas acho que por enquanto a gente não foge de ter duas chamadas de API,

**Aurelio Saraiva:** Não, não, isso, isso sim,

**Renato Filippelli:** sabe?

**Aurelio Saraiva:** mas eu acho que a gente tem que resolver do ponto de vista do componente frontend aqui do backoffice, como é que a gente cria alguma casca pronta que eu consiga editar os dados, né, fácil e atualizar a laput automaticamente já, né?

**Renato Filippelli:** Entendi.

**Aurelio Saraiva:** Vamos trocar, vamos trocar uma ideia com sobre isso também.

**Renato Filippelli:** Amém.

**Aurelio Saraiva:** Talvez a gente queria algum alguma coisa,

**Guilherme Malinski:** Beleza.

**Aurelio Saraiva:** algum componente por fora do dos componentes básicos que permita com que uma vez que ele editou replique isso para para lap,

  
  

### **00:30:39**

  

**Guilherme Malinski:** Aí depois a gente pode revisitar o de renda lá,

**Aurelio Saraiva:** né?

**Guilherme Malinski:** tá? Acho que pra primeira entrega ali, como renda a gente não chegou a puxar ali ainda, a gente vai puxar a spike hoje após finalizar o de residência, aí a gente coloca para poder atualizar certinho tanto na person ali a informação da renda confirmada para poder seguir o processo de proposta. E esse de residência ele mantém assim enquanto a gente evoluir a discussão, tá? Para poder editar o dado e aí depois no futuro a gente só ajuste de renda confirmada para ficar num padrão para todo mundo essa edição, tá? Beleza? Aí você, eu sei que estourou aqui, eu aumentei um pouquinho mais o tempo. Vocês têm mais meia horinha aqui só para repassar nos outros temas aqui. Bora. Então, assim, rapidão. Eh, aí o outro é sobre Hermes e íris aqui em Trust, tá? Aí, só para explicar um pouco. Hoje Trust faz pass envio de link de biometria sem área logada. E aí a gente tem o Hermes para fazer isso aqui dentro de casa.

  
  

### **00:31:39**

  

**Guilherme Malinski:** A gente não migrou ainda pra IRIS em autoecster antiga, por conta da necessidade de ter o link pela Iris, eles já fizeram lá do lado deles no autoecot antigo, né? Então eles só pegam o link e eles fazem o disparo através da Iris, dessa biometria sem área logada pro cliente. E aí eu queria entender se essa necessidade de migrar, ela tá dentro de trust. ou ela tá dentro do orquestrador e tipo Trus só tem que ter o link e aí quem vai fazer o

**Aurelio Saraiva:** Угу.

**Guilherme Malinski:** disparo não é Trush, sabe? Eu fiz essa pergunta por conta que Contrax eu tinha feito a sugestão da gente ter o link para env a gente usar a plataforma da Iris para mandar o contrato via WhatsApp disponibilizando mais um canal para esse envio, sabe? Mais um canal para esse tipo de assinatura. E aí a gente entendeu que não é do contexto do componente. Aí queria ver se para tr é a mesma coisa ou se tem outra linha.

**Aurelio Saraiva:** Eh, para treste a a mesma coisa, tá?

**Guilherme Malinski:** Вот.

**Aurelio Saraiva:** Eu acho que a gente só deveria ter um end point que retornasse o link, né? Eh, o link e a própria plataforma.

  
  

### **00:32:44**

  

**Aurelio Saraiva:** E tem que se virar em como é que a gente não plataforma, sabe? Mas dependendo do canal, sabe? Se eu tô no WhatsApp, eu tenho um agente lá que vai bater lá no serviço de trust e vai pegar o link e ele vai mandar no WhatsApp, né? Ou seja, se eu disparo por ali, o que que acontece? Eh, o cliente tá conversando no canal de chat,

**Guilherme Malinski:** Tut

**Aurelio Saraiva:** vamos supor, o chat da Tuílio, né, fazendo a proposta e de repente chega o link do WhatsApp com o link da biometria,

**Guilherme Malinski:** Угу.

**Aurelio Saraiva:** sendo que eu poderia estar mandando no próprio canal. Então, eh, meio que, eh, a gente tá ignorando o canal nesse ponto aqui, né? Então, eu acho que a gente deveria só mandar o link, né? Mandar o link, não, tem um point para retornar o link, né? E e o canal que tá utilizando decide o que que ele faz com esse link. V mandar pro SMS, post notification, pro e-mail, sinal de fumaça, não

**Guilherme Malinski:** Não, perfeito. Maravilha.

  
  

### **00:33:39**

  

**Guilherme Malinski:** Aí a gente só vê se depois internamente se tá tudo mapeado esses links,

**Aurelio Saraiva:** sei.

**Guilherme Malinski:** tanto da de todas as jornadas ali, né? Caso a gente for. É que é que a discussão vai aumentar agora em Q3 por conta do consultor, né? Hoje só biometria é enviado o link lá e documentoscopia não. E aí a gente tem que ver, né? se vai ser lá no backox se o consultor anexando ainda esse documento ou se vai ter uma IA pegando

**Aurelio Saraiva:** Mhm.

**Guilherme Malinski:** já fazendo uma intenção de documentoscopia ou biometria para já ter uma análise automática.

**Aurelio Saraiva:** É,

**Guilherme Malinski:** Mas aí a gente consegue prever isso

**Aurelio Saraiva:** então, mas é mas é que tá do do ponto de vista de vocês é simplifica bastante, né?

**Guilherme Malinski:** sim.

**Aurelio Saraiva:** Porque você só tem que gerar um end point para gerar o link,

**Guilherme Malinski:** Não é muito. Sim, sim. Não, fica muito,

**Aurelio Saraiva:** né?

**Guilherme Malinski:** fica muito melhor aqui, tá? Fala aí, ô Renato.

**Renato Filippelli:** Um ponto mais técnico, eu acho que eu não tenho certeza, mas as plataformas de trust elas estão trabalhando com com lap.

  
  

### **00:34:31**

  

**Renato Filippelli:** Você sabe dizer, Henrique? A gente tem as intenções de bio e doy, né? os plataform ali.

**Henrique Luiz Sousa:** Eh, nós já temos os campos que referenciam a lap, né?

**Renato Filippelli:** Então, poderia ser gerado um esse poderia ser resgatado esse link através da

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** LAP lap ID,

**Henrique Luiz Sousa:** é sim.

**Renato Filippelli:** o application ID.

**Henrique Luiz Sousa:** Eh, o link, por exemplo, na biometria, quando você vai fazer um get da biometria, já retorna o link em todas as

**Renato Filippelli:** É,

**Henrique Luiz Sousa:** requisições.

**Renato Filippelli:** mas é tô que eu tô falando é que eu não tô passando o ID de biometria, eu estaria passando o ID da proposta.

**Henrique Luiz Sousa:** É, você consegue fazer pelo ID da proposta também o get lá, né?

**Renato Filippelli:** B,

**Henrique Luiz Sousa:** Então ele retornaria no

**Renato Filippelli:** não, beleza. É que isso facilita,

**Henrique Luiz Sousa:** payload.

**Renato Filippelli:** né, pela LAP. É uma informação, é a informação única que a gente tem em todos os contextos. Era mais essa minha dúvida mesmo.

**Henrique Luiz Sousa:** Boa, né? É. Eh, acho que esse ponto também é importante a gente até fechar e deixar bem definido, porque a gente tem hoje Home e, se eu não me engano,

  
  

### **00:35:24**

  

**Aurelio Saraiva:** Угуm.

**Henrique Luiz Sousa:** Autof que utilizam o envio de link de trust, né, da da biometria. E hoje a gente vive até aquele dilema do da migração Hermes

**Renato Filippelli:** Ja. Yeah.

**Henrique Luiz Sousa:** íris, né? É um é um dos pontos aí que a gente precisa fechar até para decidir se a gente vai migrar, vai fazer a migração ou não, né? Acho que eu acabei perdendo um pouquinho, não lembro não, não sei se o Gui já tinha comentado disso, mas eh uma vez que a gente toma essa decisão, a gente vai precisar solicitar então pro time para quem tá utilizando já esse mecanismo de envio de dentro ali dentro de Trust para migrar pro fluxo deles gerenciado por eles,

**Aurelio Saraiva:** Sim. É,

**Henrique Luiz Sousa:** né?

**Aurelio Saraiva:** mas eu eu dividiria em dois em duas fases, tá, Henrique? Eu acho que uma agora para pro novo modelo,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** né, de modernização, a gente libera o end point com o link,

**Henrique Luiz Sousa:** Угу.

**Aurelio Saraiva:** tá? E aí a gente segue sem amarração com communication, tá? Eh, e aí uma segunda fase, eh, a gente já comunica talvez os times, né, e fala para ele: "Ó, gente, ó, tá aqui o link, tá disponível agora vocês têm que mandar por conta própria a comunicação, sabe? Eu não amarraria a eles terem que emigrar com o processo da gente resolver aqui na modernização,

  
  

### **00:36:42**

  

**Henrique Luiz Sousa:** Uhum. Ah, beleza.

**Aurelio Saraiva:** tá?

**Henrique Luiz Sousa:** Uhum. Tá. N. É, é mais porque home, por exemplo, já questionou a gente bastante que o usuário tá recebendo o a notificação lá de fazer uma biometria e um WhatsApp diferente do que eles iniciaram a comunicação, né, por conta do Hermes.

**Aurelio Saraiva:** Isso é aí. É, aí acontece,

**Henrique Luiz Sousa:** Então a gente é,

**Aurelio Saraiva:** você cria um link, o end point lá com o link lá, né? E fale,

**Henrique Luiz Sousa:** eles têm que mandar.

**Aurelio Saraiva:** gente, ó, a solução, a solução tá aqui.

**Henrique Luiz Sousa:** É,

**Aurelio Saraiva:** Agora você pode mandar pro WhatsApp que você quiser.

**Guilherme Malinski:** Boa. Perfeito.

**Henrique Luiz Sousa:** boa.

**Guilherme Malinski:** Anotei aqui também, tá, Henrique?

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Pra gente poder depois ir puxando e ir trocando com eles lá, tá? É, é autofim,

**Henrique Luiz Sousa:** Uhum. Eu,

**Guilherme Malinski:** home.

**Henrique Luiz Sousa:** se eu não me engano, Autofim usa e é home.

  
  

### **00:37:25**

  

**Henrique Luiz Sousa:** Com certeza autofim. Eu não eh precisa dar uma revisadinha.

**Guilherme Malinski:** Tá bom. Não, beleza. Não tem aqui.

**Henrique Luiz Sousa:** Boa. E é inclusive esse é um dos É esse não,

**Guilherme Malinski:** Boa,

**Henrique Luiz Sousa:** na verdade não. Eh, não. Beleza, pode

**Guilherme Malinski:** boa. Aí a outra pauta, eh, aí só alinhando, hoje consignado,

**Henrique Luiz Sousa:** seguir.

**Guilherme Malinski:** eu tenho a experiência de assinatura de contracts lá, mas ela não tem assinatura em tela, tá? A gente previu aqui paraa Contrax 53 de fazer o inerce lá em consignado para que se adaptem ao novo redesenho que a gente fez aqui no componente de contracts, tá? A gente criou todo um mecanismo para que Contrax se abstenha de toda a regra de negócio de cada produto, ou seja, templates ali, né, de cada produto de contrato, chamada de API, enfim, a gente absteu bastante coisa para que a gente seja cada vez mais flexível como componente de contrato, tá? E aí eu fiz lá uma iniciativa para PI Planing de preven esse esforço de inercer lá em consignado para adaptar esse redesenho, migrar da API que eles usam que é a 1.9 para 3.0 que é a mais atual e eles também poderem utilizar essa experiência de assinatura em tela, que já tá lá em em widgets que o Alcova comentou que é possível utilizar por mais que eles não estejam na orquestração.

  
  

### **00:38:41**

  

**Guilherme Malinski:** Aí eu falei com a Malu, e a Malu falou, comentou com você também que o ideal era a gente não fazer essa migração agora por conta que a orquestração

**Aurelio Saraiva:** Угуm.

**Guilherme Malinski:** não chegou por lá ainda. Isso poderia gerar um pouco de retrabalho depois, né, para usar a orquestração para fazer isso ao invés deles ir chamando end point como é hoje, né? Aí queria ouvir um pouco Orlio, porque eu até peguei os ganhos com a Malu. Eh, ela tá falando que parece que Consignado vai começar as conversas com orquestração para que Consignado também tenha um orquestrador. Daí eles vão fazendo do lado deles, pelo que eu entendi. Mas daí, tipo, eu queria entender os os momentos dessas coisas porque isso aqui tem um ganho muito legal, tá? a gente calculou,

**Aurelio Saraiva:** Tá legal? Eh,

**Guilherme Malinski:** ó,

**Aurelio Saraiva:** assim, se a gente tem migração de IPI, tá? Significa que a gente tá saindo daquele modelo onde contract faz tudo, né? eh para um modelo onde o produto tem que orquestrar o as próximas etapas.

  
  

### **00:39:42**

  

**Aurelio Saraiva:** É isso,

**Guilherme Malinski:** isso. Consignado é exatamente isso que você falou,

**Aurelio Saraiva:** tá?

**Guilherme Malinski:** né? Hoje Contrax cuida de tudo de consignado. Acho que mais específico ainda do que os outros produtos,

**Aurelio Saraiva:** Uhum.

**Guilherme Malinski:** né?

**Aurelio Saraiva:** Isso.

**Guilherme Malinski:** É

**Aurelio Saraiva:** E aí é eh o ponto é eh é que eu não sei não,

**Guilherme Malinski:** isso.

**Aurelio Saraiva:** para mim não tá claro, tá? Que se foi feito o descofre do tamanho do buraco,

**Guilherme Malinski:** Não,

**Aurelio Saraiva:** sabe?

**Guilherme Malinski:** ainda não.

**Aurelio Saraiva:** O tamanho do buraco do iners aqui pode ser bem alto, tá?

**Guilherme Malinski:** Tá

**Aurelio Saraiva:** Por quê?

**Guilherme Malinski:** bom.

**Aurelio Saraiva:** Porque eu tenho status que precisa ser atualizado em em low application corretamente, porque tem que mostrar na tela do backoffice, tá? Porque são etapas que acontec hoje dinamicamente dentro de de BSP, tá? Eh, e aí eu não sei se vai mudar evento, se vai mudar estrutura, ter que mapear, tá? Tô tô trazendo informação aqui, tá?

  
  

### **00:40:27**

  

**Aurelio Saraiva:** Não, não analisei tudo. A,

**Guilherme Malinski:** M.

**Aurelio Saraiva:** a IPA específica de de contrato de consignado leva informações adicionais que não existe na Lap, tá? Ou seja, eu não consigo criar uma proposta somente com a LAAP. Por quê? Porque eu não levo informação de data prév que talvez eu precise lá. Eu lembro que talvez no Pel tinha informações adicionais e aí é a nova IPI de contas, eu tenho certeza que ela não tem as informações de consignado porque a gente recebe somente o a o Laped, tá? Eh, e o outro ponto é, se eu não vou ter o processo de orquestração, tá? Eh, se eu não vou ter o processo automatizado, né, na pós assinatura do contrato, significa que consignado vai ter que orquestrar isso aí. Então,

**Guilherme Malinski:** Eh

**Aurelio Saraiva:** consignado vai passar a ter que fazer a chamada das próximas etapas que são necessárias ali,

**Guilherme Malinski:** M.

**Aurelio Saraiva:** tá? Então, me parece que o o tamanho do do Iners é bem grande, tá? e pode ficar bastante tempo aí até azeitar tudo sobre risco inclusive de afetar a originação, tá?

  
  

### **00:41:34**

  

**Aurelio Saraiva:** Por quê? Porque eu posso falhar no processo de de rollout ali, tá? Então, eh, eu acho que é bom a gente só analisar com calma, eh, entender o tamanho de tudo tudo isso, tá? Porque não é só chamar uma mudança de IPI.

**Guilherme Malinski:** Não, legal. Eh, aí era mais sobre isso, sabe? Para ver se a gente se faz sentido a gente começar as discussões, sabe? para mapear todo o spike técnico aqui do que que a gente vai precisar fazer definitivamente. E aí com a grande ajuda do príncipe Renato aqui pra gente conseguir mapear, acho que ele tem bastante conhecimento consignado lá, acho que foi um dos pontos que a gente trouxe que é um lado positivo para isso. E aí a gente mapeando tudo isso, a gente tem essas conversas só para ir entendendo nos momentos, sabe? para ver se faz sentido puxar, se faz sentido deixar para quando a orquestração chegar a gente apoiar em tudo isso. Aí a gente vai mapeando, porque aí até só para trazer o ganho rapidamente com a assinatura em tela ali,

**Aurelio Saraiva:** Угуm.

**Guilherme Malinski:** pelo que eu estive meio com a Malor, por conta de tá mais fácil assinatura ali, a gente teria mais ou menos 133.000, 133.000 de ganho de originação ali por dia, né?

  
  

### **00:42:38**

  

**Guilherme Malinski:** Dado que teria um acréscimo de mais de 70 contratos ali por conta dessa iniciativa, tá?

**Renato Filippelli:** Isso percentual é quanto?

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** Sabe dizer? De qualquer forma, eu acho que a spike não vai ser perdida porque em algum momento vai ter que ser feita, tá? Então acho que tudo bem, a gente vê o tamanho do buraco, como a Orélio falou, e aí a gente decide se executa agora ou deixa para uma próxima fase.

**Guilherme Malinski:** Ó,

**Aurelio Saraiva:** Sim.

**Guilherme Malinski:** a gente

**Aurelio Saraiva:** É, e eu não isso eu assim eh isso é a informação que eu tenho, tá? Do momento que eu a gente tava mexendo lá, sabe? Não sei o quanto que isso foi alterado, tá? Eu imagino que não foi mudado tão, não tem uma mudança tão brusca, tá? Mas eu eu faria esse descobro um pouco com mais calma antes de assumir um compromisso de que vamos fazer essa mudança,

**Guilherme Malinski:** Não, boa. Perfeito.

**Aurelio Saraiva:** tá?

**Guilherme Malinski:** Eh, ó, ô Renato, eu eu não calculei o percentual, mas eu tenho aqui, tá?

  
  

### **00:43:28**

  

**Guilherme Malinski:** 1372 contratos são assinados e com o ganho de mais 70 contratos assinados ali por dia, tá? É só depois eu eu calculo percentual de ganho sobre isso, tá? Mas chutando muito baixo,

**Renato Filippelli:** É 7%

**Guilherme Malinski:** né? É uma previsão baixa ali. É, beleza. Mas legal. Acho que aqui é só para entender se faz sentido esse esse essa spy pra gente não gastar até esforço de investigação à toa e aí a gente vai vendo ali com o time, tá bom? Boa.

**Henrique Luiz Sousa:** Ô Gu, rapidinho.

**Guilherme Malinski:** Pode

**Henrique Luiz Sousa:** É, ainda dentro da de benefícios,

**Guilherme Malinski:** falar.

**Henrique Luiz Sousa:** a gente tem a questão ali dos dos componentes também de biometria e de documitoscopia, que hoje a gente tá mantendo ali o a conviv a gente tá concluindo a migração lá pro pro CJ Widit, né? E a gente tem o componente também do lado do frontend trust. E a gente precisa considerar eh apontar benefícios para esses componentes que a gente tá entregando em CJ Widit para que a gente possa descontinuar aquele aquele front end, senão a gente vai ter que dar manutenção em dois microfrontends diferentes, né?

  
  

### **00:44:37**

  

**Henrique Luiz Sousa:** E aí em algum em algumas algumas discussões atrás, eu fiquei na dúvida se a gente conseguia viabilizar a a troca do componente ou não. Em alguns momentos eu entendi que sim, mas depois eu não consegui eh entender na minha cabeça se se faz se era possível,

**Aurelio Saraiva:** Em princípio, esse aí é o mais fácil que tem, tá, Henrique?

**Henrique Luiz Sousa:** tá?

**Aurelio Saraiva:** Deveria assim a gente ter um um ID, né, da desse componente que é salvo no tipo no registrador,

**Henrique Luiz Sousa:** Угуm.

**Aurelio Saraiva:** né? Eh, e o registrador é o mesmo, tanto para esteira nova quanto para, quer dizer, quanto para nova, quanto para consignado, né, do processo antigo. Deveria ser trocálio, até porque,

**Henrique Luiz Sousa:** Так.

**Aurelio Saraiva:** se eu não me engano, a migração ela foi feita, eh, a IPA é a mesma, a assinatura é a mesma, o processo é o mesmo, tá?

**Henrique Luiz Sousa:** É.

**Aurelio Saraiva:** Talvez a gente tenha mudanças pequenas no layout que possa ser diferente,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** mas é algo que também quase relevante.

**Henrique Luiz Sousa:** Tá.

**Aurelio Saraiva:** Então assim, a migração deveria ser factível, tá?

  
  

### **00:45:36**

  

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** Tanto para documento, não certei. Documentoscopia lá tem, né? Tem documentoscopia e biometria,

**Henrique Luiz Sousa:** Tem. Uhum.

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** Ah,

**Aurelio Saraiva:** Deveria ser simples,

**Henrique Luiz Sousa:** boa. Beleza.

**Aurelio Saraiva:** tá?

**Henrique Luiz Sousa:** Beleza. Eh, eh, eh, acho que valeu esse alinhamento para eu levar pro time ali, pra gente planejar essa essa mudança depois.

**Guilherme Malinski:** Boa. E aí, só para finalizar, o último tema que tem aparecido bastante para mim aqui, pro Henrique, é sobre uma visão de futuro do, deixa eu ler aqui só para não falar errado, do acoplamento de contracts com o banquinho. E pelo que eu entendi de algumas pessoas, a galera tem comentado que em algum momento o Contrax vai conhecer mais sobre o banquinho ali também para começar a cuidar de alguns processos ali. Isso é verdade pra nossa visão de futuro aqui de contra que só

**Aurelio Saraiva:** Eh, não. Eh, pelo contrário,

**Guilherme Malinski:** tá tá bom.

**Aurelio Saraiva:** contra que vai conhecer cada vez menos de banquinho, tá?

  
  

### **00:46:32**

  

**Guilherme Malinski:** É, eu acho que

**Aurelio Saraiva:** Mas é, mas a gente tem que analisar se a gente não tá falando que a gente deveria talvez ter um outro escopo,

**Guilherme Malinski:** boa

**Aurelio Saraiva:** alguma outra alguma outra aplicação, eh, orbitando contract para fazer essa essa cola, mas não necessariamente contract, o serviço de contract deveria conhecer banquinho, tá? serv de contract, ele deveria conhecer somente o processo de assinatura de contrato,

**Guilherme Malinski:** perfeito.

**Aurelio Saraiva:** independente de qual contrato,

**Guilherme Malinski:** Não, legal. para para ver se

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** Mas aí e o processo que faz o onboarding do contrato. Isso deveria estar em contrax, deveria estar em outro lugar.

**Guilherme Malinski:** eu

**Aurelio Saraiva:** Deveria estar em outro local,

**Henrique Luiz Sousa:** Ah,

**Aurelio Saraiva:** deveria ter,

**Henrique Luiz Sousa:** tá.

**Aurelio Saraiva:** deveria ter alguma aplicação intermediária, tá? eh que faça o processo de onboard,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** porque o processo de onboard não mais é do que copiar de um local para outro, tá?

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** E e esse processo de onboard poderia ser uma aplicação,

**Henrique Luiz Sousa:** Tá.

  
  

### **00:47:26**

  

**Aurelio Saraiva:** mas eu acho que é muito.

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** Eh, eu acho que poderia ser algo inclusive do próprio orquestrador, tá fazendo isso e até dentro ali,

**Henrique Luiz Sousa:** Угуm.

**Aurelio Saraiva:** ô Renato, do próprio Long Application auto ou da ou do da Lap mesmo, tá? Porque poderia ter um processo ali que é fazer o onboarding, tá? A própria L application, uma vez que eu dou ela como done, né? E ela fazer o processo, porque o onboard é chamar uma IP de de fins e passar os dados para lá, tá? Então assim, cara,

**Henrique Luiz Sousa:** Hum.

**Aurelio Saraiva:** é uma é literalmente um processo de copiar e colar, não tem nada assim.

**Henrique Luiz Sousa:** Uhum. Mas aí teria uma aplicação, eh o próprio orquestrador chamaria a lápida daí paraa frente para fazer isso ou teria uma aplicação intermediária ainda que olhe para isso?

**Aurelio Saraiva:** Então, aí que tá, eu acho que daria para simplificar, tá? Tem que fazer um estudo, tá? Eh, ter que entender um pouquinho,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** mas eu acho que a própria low application poderia fazer esse esse ponto aí, tá?

  
  

### **00:48:24**

  

**Guilherme Malinski:** É hoje,

**Aurelio Saraiva:** Eh,

**Guilherme Malinski:** se eu não me engano.

**Aurelio Saraiva:** pode ser pode ter tido pode ser o orquestrador,

**Henrique Luiz Sousa:** Tá.

**Aurelio Saraiva:** tá? Também chamando algum edication para poder fazer a o onboard. Eh, assim como também pode ser um processo automatizado da própria L application,

**Henrique Luiz Sousa:** Mum.

**Aurelio Saraiva:** uma vez que ela finaliza com sucesso, ela já faz o onbard sozinho sem precisar do orquestrador. O arquestrador também não precisaria conhecer desse ponto aí.

**Henrique Luiz Sousa:** Mhm.

**Aurelio Saraiva:** Então, vale a gente discutir esse ponto aí, ô Renato, naquela de de cinc que a gente tem de modernização junto com o Marcelinho, o pessoal, só pra gente trocar umas ideias, tá? Antes de Mas eu acho que contra não deveria fazer um bote, tá? OK, Henrique. Só para

**Henrique Luiz Sousa:** Uhum. Legal. Legal.

**Guilherme Malinski:** Autoister antiga faz isso hoje,

**Henrique Luiz Sousa:** Tá.

**Aurelio Saraiva:** separar.

**Guilherme Malinski:** tá? Se eu não me engano lá.

  
  

### **00:49:09**

  

**Guilherme Malinski:** Eu acho que eles que cuidam também do do onboarding service lá do lado deles, né? Então não sei se der para aproveitar um pouco do que eles já t lá para sei lá.

**Renato Filippelli:** Não, a gente a gente faz isso,

**Guilherme Malinski:** Acho que não dá para aproveitar nada.

**Renato Filippelli:** na verdade,

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** a gente faz isso em BSP Conta, extrair isso para algum outro lugar mais significativo.

**Guilherme Malinski:** Вот.

**Henrique Luiz Sousa:** Uhhum.

**Aurelio Saraiva:** É. E, eu,

**Henrique Luiz Sousa:** Eh,

**Aurelio Saraiva:** eu acho que tem uma um ponto de melhoria também, ô Renato, que é, se eu não me engano, a gente copia todos os dados, né, eh, para longation,

**Henrique Luiz Sousa:** a

**Aurelio Saraiva:** né, para para Finops, né, eu lembro que eu acho que eu lembro que alguém comentou que a gente copia todos os dados, quando na verdade eu poderia só passar o ID de Long Application para Finops e eles fazer o processo de onboard automático, né? Eu lembro que tem um processo aí que dá para bastante, dá para otimizar bastante também.

**Guilherme Malinski:** Boa. E o último, só para me ajudar na descobrir de Q3, a gente tem uma iniciativa em contracts aqui, que é permitir que o contract seja multiCD,

  
  

### **00:50:05**

  

**Henrique Luiz Sousa:** Perfetto.

**Guilherme Malinski:** tá? Aí é só para dar o contexto. Eh, os produtos de auto consignado, hoje o desembolso é ali pela SCD, só que pro case de home, que é o que vai vir lá em Q4, a gente faz o desembolso lá pela Ox, tá? Hoje a plataforma do de cont o direcionamento para esse CD. fazer esses desembolsos desses produtos. Só que para home seria Ox lá e hoje não passa por contract também.

**Aurelio Saraiva:** Угуm.

**Guilherme Malinski:** Aí a nossa ideia é que Contrax tivesse um um sistema que pudesse gerenciar por onde que vai ser o desembolso daquele produto que tá sendo emitido um contrato, tá? A gente vê bastante ganho pro time de contrax fazer isso ali, né? Dentro de cont, mas a gente queria ver se faz sentido isso mesmo, sabe? Só para ver se não tá

**Aurelio Saraiva:** e tal.

**Guilherme Malinski:** fugindo.

**Aurelio Saraiva:** Ah, vamos. É que contract também não deveria fazer desembolso, tá? Deveria só assinar o contrato. E aí, no caso de home ali, né, eu posso talvez ter eh contra de click diferente que cont deveria gerenciar.

  
  

### **00:51:01**

  

**Guilherme Malinski:** Entendi.

**Aurelio Saraiva:** Ou seja, se eu tô falando de auto, eu uso uma click sign. Se eu tô falando de home, eu uso uma ora click sign, né? Ou eu poderia estar falando de de doc sign, tá? Não necessariamente clic poderia ter outros provedores e faz o processo assinatura, mas também contrast não faz o processo de desbolso. Desbols a gente tem uma outra aplicação que é payment bank, eu acho, alguma coisa assim, não lembro. Tem uma aplicação específica que faz o processo de de realmente de desembolso,

**Guilherme Malinski:** Ah,

**Aurelio Saraiva:** tá?

**Guilherme Malinski:** não. Sim, sim, sim.

**Aurelio Saraiva:** Isso aí. Essa aplicação, ela deveria ter eh chamada, por exemplo, a gente faz, eu acho que é a BTG que a gente faz desembolso, né?

**Guilherme Malinski:** Mas

**Aurelio Saraiva:** né? BTG, sei lá, não lembro. A gente tinha um banco aí que a gente faz o desembolso de auto, tá? E lá dentro dessa aplicação a gente deveria ter cadastrado qual que é o outro provider, né, de desembolso da de home, tá?

  
  

### **00:52:04**

  

**Aurelio Saraiva:** Que poderia ser, se eu não me engano, é a CHP, tá? Então lá eu tenho o processo HP, tá? Então contra também não deveria fazer o desembolso, tá? ele não conheceria esse esse

**Guilherme Malinski:** Entendi.

**Aurelio Saraiva:** fluxo.

**Guilherme Malinski:** Hoje, hoje a gente nem conhece ou conhece, só para tirar a dúvida,

**Aurelio Saraiva:** Conhece o

**Guilherme Malinski:** hoje a gente só pede o desembolso,

**Aurelio Saraiva:** quê?

**Guilherme Malinski:** mas não é a gente que definitivamente faz alguma coisa, né? Hoje já é meio assim, né?

**Aurelio Saraiva:** Isso a gente pede o desembolso e tem uma tem uma aplicação nossa que faz esse processo de desembolso, tá?

**Guilherme Malinski:** Entendi. Tá bom.

**Aurelio Saraiva:** Só que eh o desembolso ele não sai a partir de uma conta bancária exclusivamente nossa, que tem todo um processo complexo ali assim, né? A gente tem uma parceria com outro banco, né? E aí que tá, eu não lembro agora exatamente qual banco, eu acho que é BTG, tá? Que aí a gente chama IPI deles e eles fazem uma transferência lá de valores, né, de um local para outro, né?

  
  

### **00:52:59**

  

**Aurelio Saraiva:** A mesma coisa é com a SHP, né? A gente também chama a quem faz eurodesembolso é a SHP,

**Guilherme Malinski:** Entendi.

**Aurelio Saraiva:** né?

**Guilherme Malinski:** CB para quê?

**Aurelio Saraiva:** para home.

**Guilherme Malinski:** para home. E essa Oxi,

**Aurelio Saraiva:** Sim,

**Guilherme Malinski:** que que é isso? É a fornecedora,

**Aurelio Saraiva:** não

**Guilherme Malinski:** pelo que a galera falou,

**Aurelio Saraiva:** sei,

**Guilherme Malinski:** parece que é a fornecedora que faz o o roteamento com alguma financeira para pagar, sei lá, alguma coisa assim.

**Aurelio Saraiva:** não sei

**Guilherme Malinski:** Tá bom. Não, beleza. Legal.

**Aurelio Saraiva:** não.

**Guilherme Malinski:** Só para entender aqui então do do esforço que teria, então esse caso aqui não fica com a gente mesmo. Tá bom. Então, fechou, mano. Acho que era tudo isso. Deu para passar em tudo.

**Aurelio Saraiva:** É. E aí só, só outro ponto também aqui,

**Guilherme Malinski:** Eh,

**Aurelio Saraiva:** tá? a mesma coisa, tá?

  
  

### **00:53:34**

  

**Aurelio Saraiva:** É o Gravame, tá? Contra a gente também não con não deve conhecer Gravame,

**Guilherme Malinski:** tá bom.

**Aurelio Saraiva:** tá? Eu acho que a gente tem que ter eh uma aplicação eh com foco exclusivamente contrato,

**Guilherme Malinski:** Perfeito.

**Aurelio Saraiva:** outra exclusivamente para fazer desembolso, outra exclusivamente para fazer para fazer gravando, tá? Não significa que essas plataformas não tem que conhecer uma uma a outra. Por exemplo, se eu tô fazendo desembolso,

**Guilherme Malinski:** Perfeito.

**Aurelio Saraiva:** talvez eu tenha que passar o número do contrato e garantir que ele tá assinado. Então ela tem que verificar cont, né, se se ela realmente pode fazer o desembolso. Assim como eu tô se eu tô fazendo o desembolso, talvez eu tenha que verificar a aplicação de Gravame, né, para ver se o Gravame foi concluído com sucesso antes de fazer, tá?

**Guilherme Malinski:** E receber esse status,

**Aurelio Saraiva:** Não significa que isso,

**Guilherme Malinski:** né, para passar para trás, tal. Legal.

**Aurelio Saraiva:** isso, isso, né?

**Henrique Luiz Sousa:** Mas aí nesse nessa linha faria sentido contra ter fornecer um um end point para

  
  

### **00:54:19**

  

**Guilherme Malinski:** Perfeito.

**Henrique Luiz Sousa:** solicitar o desembolso?

**Guilherme Malinski:** Esse acho que esse esse acho que sim.

**Aurelio Saraiva:** Não,

**Henrique Luiz Sousa:** Não, né?

**Guilherme Malinski:** Não, esse não também.

**Aurelio Saraiva:** também

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** é que eh acaba que a gente tá tendo conhecimento de lá do banquinho com relação a

**Aurelio Saraiva:** não.

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** isso para para abstrair para pro produto chamar, né?

**Aurelio Saraiva:** É, então porque aí começa a amarrar com banquinho, começa a amarrar com monte de coisa, né?

**Henrique Luiz Sousa:** Eh,

**Aurelio Saraiva:** Enquanto na verdade talvez eu deveria estar levando para uma aplicação que é especializada em desembolso e ter essa amarração do banquinho lá dentro, né?

**Henrique Luiz Sousa:** Uhum. É, aí pensando nesses pontos que a gente falou, acho que vale a gente puxar uma reorganização de arquitetura de contracts,

**Aurelio Saraiva:** Eh,

**Henrique Luiz Sousa:** então, né? Eh, pelo que eu tô entendendo, é algo bem mais amplo do que o que a gente tava olhando, né? A gente tem que pensar eh no definir melhor o que tá no domínio de de contracts mesmo, o que deveria ser uma outra aplicação ou o que deveria ser chamado por outros produtos,

  
  

### **00:55:19**

  

**Aurelio Saraiva:** isso,

**Henrique Luiz Sousa:** né?

**Aurelio Saraiva:** isso. Eu acho que eu acho que vale vale a gente puxar uma outra conversa, tá Henrique, realmente, porque não é só contra aqui,

**Henrique Luiz Sousa:** uma revisão de arquitetura.

**Aurelio Saraiva:** né? É que a gente fala de contra porque tá tudo sempre amarrado a contract, né? Mas a gente tá falando aqui tudo,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** tudo que é assinatura do contrato até o momento do onboard, a gente tem que remodelar, né?

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** E não e não só isso, né? a gente tem que separar algumas fronteiras por eh o que que é

**Henrique Luiz Sousa:** M.

**Aurelio Saraiva:** bank e o que que é fintec, tá? Contract é fintec e

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** desembolso,

**Henrique Luiz Sousa:** E travou. Fui eu.

**Guilherme Malinski:** Travou.

**Henrique Luiz Sousa:** Será?

**Aurelio Saraiva:** né? Eh,

**Guilherme Malinski:** Não voltou.

**Aurelio Saraiva:** então a gente tem alguma algumas coisas assim que tipo que a gente tá

**Henrique Luiz Sousa:** Ô Aurélio, você deu uma travada,

  
  

### **00:56:07**

  

**Aurelio Saraiva:** misturando.

**Henrique Luiz Sousa:** deu uma travada pra gente que a gente perdeu.

**Aurelio Saraiva:** Deu que que você para perdeu aonde?

**Renato Filippelli:** Eh, contracts é

**Aurelio Saraiva:** Ah, tá. Contra Fintec e desembolso é Bink,

**Renato Filippelli:** fintecch.

**Aurelio Saraiva:** sabe?

**Henrique Luiz Sousa:** Давай.

**Aurelio Saraiva:** Eh, então, eh, são, por exemplo, muito provavelmente eh desembolso e gravam deveria ser escopo da analô. que é lend lend service, né? Contra é escopo de fintec porque é camada de originação aqui ainda, né? Só que quando eu tô lidando com dinheiro, scd, isso é escopo da banquinho, né? Eh, deveria ser tudo com a com a Lô, né? Então, a gente tem talvez uma mistura de escopo aqui que a gente não consegue separar hoje porque tá tudo misturado, né? Porque contra deveria ser mais simples do que do que a gente tem hoje, né?

**Henrique Luiz Sousa:** Mhm.

**Aurelio Saraiva:** Mas eu acho que vale mais uma conversa só pra gente definir, talvez, acho que vale a gente puxar essa conversa antes da gente tomar qualquer iniciativa aí de separação.

  
  

### **00:57:13**

  

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Boa. Fechou. Eu anotei aqui também pra gente poder ter uma uma agenda recorrente para ir discutindo essas coisas pra gente poder fazer essa reorganização do de

**Henrique Luiz Sousa:** Ah, boa. Aí,

**Guilherme Malinski:** cont.

**Henrique Luiz Sousa:** beleza, né? A gente tem essa reorganização e e qual que é a visão de futuro para contracts nesse nesse sentido? Porque a gente já tá concluindo ali, né, os componentes que eram necessários. A gente já tem a atualizado a Click Sign e a gente já tá tá tá numa numa, vamos dizer assim, uma fase madura do que a gente tá que a gente tem ali, né? Vai mais, sei lá, um ou dois quarters pra gente estabilizar tudo e e seguir e depois, né, qual que é a sua visão para para esse contexto, para esse squad?

**Aurelio Saraiva:** Eh, eu acho que tem home, tá? Eu acho que vocês têm que implementar home dentro. Eh,

**Henrique Luiz Sousa:** Угу.

**Aurelio Saraiva:** a gente tem que ver como é que a gente implementa antes de chegar na na arquitetura ideal dessa de todo isso, sabe? A gente tem que pensar como unificar.

  
  

### **00:58:17**

  

**Aurelio Saraiva:** Eh, e eu entendo que talvez a gente tenha que eh garantir que todos os contratos que acredita estão passando por contras. Então, trabalhar no processo de migração do do que tá fora ainda, né?

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** Eh,

**Henrique Luiz Sousa:** Так.

**Aurelio Saraiva:** e atuando junto ali com o time para depois disso aí. Aí eu acho que vai ficar só manutenção, quase pelo menos minha visão inicial assim para mim parece que é só manutenção.

**Henrique Luiz Sousa:** Entendi.

**Aurelio Saraiva:** Tem componente pronto,

**Guilherme Malinski:** É porque é porque toda esteira assim a gente pode até melhorar alguma interface

**Aurelio Saraiva:** tem contrato.

**Guilherme Malinski:** visual aqui, mas a gente entende que depois de algum momento aqui se dá para evoluir mais, né?

**Aurelio Saraiva:** É,

**Guilherme Malinski:** Mas legal,

**Aurelio Saraiva:** dá dá para onificar com time porque o escopo vai reduzir,

**Henrique Luiz Sousa:** Seria Uhum.

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** tá bom?

**Henrique Luiz Sousa:** Seria algo tipo, sei lá, até o fim do ano com bastante coisa para fazer, o ano, os primeiro quarter do ano que vem estabilizando ali e já com sustentação de

**Aurelio Saraiva:** É, é a mesma coisa com CJ Tool, né?

  
  

### **00:59:12**

  

**Aurelio Saraiva:** Eh, cara,

**Henrique Luiz Sousa:** repente.

**Aurelio Saraiva:** depois de modernização, CJ Tools também vai construir toda a base ali de estrutura, né? Eh, eu tenho que dar manutenção ainda no ecossistema de de plataforma de backoffice ainda, né? Mas é muito pouco, não tem mais tantas grandes evoluções. Claro, tem um monte de coisa para fazer que a gente poderia fazer viaer sense no componente, não precisa mais de um time dedicado às vezes,

**Guilherme Malinski:** Uma

**Aurelio Saraiva:** né?

**Henrique Luiz Sousa:** Entendi.

**Aurelio Saraiva:** Então tem vários cenários assim parecidos. Conforme a gente vai amarrando as coisas,

**Guilherme Malinski:** dúvida.

**Aurelio Saraiva:** né, e vai simplificando,

**Henrique Luiz Sousa:** Uhum.

**Aurelio Saraiva:** né, a gente torna alguns componentes mais simples, né,

**Guilherme Malinski:** Pessoa física deveria passar por contacts também. Eu sei que tem alguns algumas contas lá.

**Aurelio Saraiva:** jurídica.

**Guilherme Malinski:** É jurídica, é sempre jurídica, é sempre um representante comercial, né, da Creditas ali em alguns casos, né? Tá,

**Aurelio Saraiva:** Ah, eu não sei, cara.

**Guilherme Malinski:** tá bom.

**Aurelio Saraiva:** A gente não tem contratos jurídicos aí e é tão de case, corner case, esses casos aí que eu não sei o quanto que a gente vai evoluir para valer a pena o esforço de adaptar, tá? Muito mais,

**Guilherme Malinski:** Legal,

**Aurelio Saraiva:** mas eu não sei,

**Guilherme Malinski:** mas não,

**Aurelio Saraiva:** tá? Esse é o meu amigo que eu tenho

**Guilherme Malinski:** perfeito. Não, mas já deu um norte legal aqui pra gente.

**Aurelio Saraiva:** hoje.

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** Or, muito obrigado, viu, mano, pela agenda aí. Obrigadão pelo tempo. A gente segue aqui.

**Aurelio Saraiva:** Valeu, gente. Ciao.

**Guilherme Malinski:** Fechou? Valeu.

**Henrique Luiz Sousa:** Valeu,

**Aurelio Saraiva:** Ciao.

**Guilherme Malinski:** Bom final de semana.

**Henrique Luiz Sousa:** Aurélio.

**Guilherme Malinski:** Estamos juntos.

**Henrique Luiz Sousa:** Valeu, gente. Valeu,

**Guilherme Malinski:** Alô.

**Henrique Luiz Sousa:** Gu.

  
  

### **A transcrição foi encerrada após 01:00:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr