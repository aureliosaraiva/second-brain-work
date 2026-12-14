# ð Observações  

 jun. 24, 2026

## \[Orchestration\] Refinamento Técnico

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA2MjRUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?usp=drive_web&tab=t.q3imvzovyc4) [Gravação](https://drive.google.com/file/d/13-zAZX0lSrWsrAHHfj509sbNbLHDIfcY/view?usp=drive_web) 

  
  

### Resumo

Reunião definiu estrutura de motivos de análise e priorizou entregas técnicas para simplificar a orquestração de fluxos.  
  
**Estrutura de motivos análise**  
Foi criada uma estrutura para motivos de rejeição e pendência por produto, utilizando enumerações para garantir tipagem forte. Essa modelagem permite que o orquestrador processe fluxos de retrabalho com consistência.  
  
**Integração backoffice e orquestrador**  
A decisão foi tratar a interface de edição no backoffice como prioridade baixa para focar na funcionalidade principal. O alinhamento dos nomes das tarefas garante a comunicação fluida entre o cliente e os sistemas internos.  
  
**Refatoração e implementação técnica**  
Ajustes em APIs e no orquestrador viabilizam o rastreamento de dados de análise através de identificadores globais. A adoção de desenvolvimento orientado a testes visa garantir a robustez da solução antes da entrega.

  
  

### Próximas etapas

  - \[Erica\] Revisar material design: Realizar a revisão final do conteúdo mapeado junto aos times.
  - \[Tatiana Nogueira\] Responder Slack cartas: Enviar resposta no canal de comunicação sobre o alinhamento de cartas com Gabi.
  - \[O grupo\] Realizar carga dados: Executar a migração das informações de motivos a partir da planilha consolidada para o ambiente de produção.
  - \[Renato Filippelli\] Criar Spike Backoffice: Abrir uma nova tarefa para investigar e planejar a manutenção dos motivos no painel administrativo.
  - \[Renan Santos, Ronaldo Dias\] Criar slide executivo: Elaborar uma apresentação executiva detalhando o fluxo de orquestração para os stakeholders. Preparar o material para a reunião da próxima sexta-feira.
  - \[Gustavo Bertolino\] Ajustar enums backoffice: Atualizar a lista de enums no sistema de backoffice para garantir a compatibilidade com os nomes das etapas. Ajustar o mapeamento para que o sistema reconheça corretamente as tarefas.
  - \[Renato Filippelli\] Refinar mapeamento planilha: Realizar a mineração e o refinamento campo a campo da planilha da Erika. Determinar precisamente quais informações são necessárias para a inserção dos dados.
  - \[Renan Santos\] Ajustar filtro: Ajustar o nome da step no filtro de category de motivos do backoffice para corresponder exatamente ao nome da step definida.
  - \[Marcelo Rodrigues (Marcelinho)\] Refatorar eventos: Incluir o campo reference source e refatorar as interfaces de evento para que o step utilize o objeto completo em vez de uma string simples.
  - \[Marcelo Rodrigues (Marcelinho)\] Refatorar orquestrador: Realizar o refactor no orquestrador para incluir o resolution type e adaptar o step created para manipular o objeto completo.
  - \[Marcelo Rodrigues (Marcelinho)\] Atualizar Microsoft Tool Kit: Alterar o Microsoft Tool Kit para incluir o campo Reason Detail e cadastrar os novos enums necessários.
  - \[Marcelo Rodrigues (Marcelinho)\] Discutir DR: Levar a discussão sobre as restrições de uso do Microsoft Tool Kit para a DR para definir se o acesso deve ser controlado via API ou via lib.
  - \[Marcelo Rodrigues (Marcelinho)\] Implementar includes API: Implementar a funcionalidade de includes na API de loan application para permitir a consulta do campo Reason Detail.
  - \[Marcelo Rodrigues (Marcelinho)\] Validar tarefas: Revisar e validar a quebra de tarefas gerada automaticamente pelo Super Power para garantir que todos os detalhes técnicos e TDD estejam corretos.

  
  

### Detalhes

  - **Início da reunião e alinhamento de pauta**: A reunião começou com uma verificação informal de áudio e a identificação das pautas, que incluíram a revisão do "refluxo" (processo de retorno) e a lista de pendenciamento/análises.
  - **Alinhamento sobre cartas e contratos**: Tatiana perguntou sobre o alinhamento de cartas com a Gabi, e Renan respondeu que a thread estava aberta sem resposta; Renan também relatou que Vini testou três contratos, com um sucesso e dois erros.
  - **Introdução ao escopo de "Analysis Reasons"**: Renato explicou a criação de uma estrutura para armazenar motivos de rejeição e pendência por produto e componente, denominada tecnicamente como "analysis reasons".
  - **Gerenciamento de histórico de motivos**: O grupo discutiu o uso de um conceito de ativo/inativo para os motivos, permitindo que descrições obsoletas sejam desativadas sem perder o histórico das informações ([00:01:11](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.led8gqb9zb87)).
  - **Campos de descrição interna e externa**: Renan questionou sobre a necessidade de campos para textos explicativos; Renato confirmou que os campos de "descrição interna" e "descrição externa" no escopo de análise atenderiam a essa demanda ([00:02:38](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.xd1z2b2oc6bh)).
  - **Categorização por produto**: Renato esclareceu que os motivos serão categorizados por produto, citando o exemplo de "Renda", garantindo que motivos específicos de um componente não se misturem com outros ([00:03:35](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.b1q30gycuar2)).
  - **Classificação de tipos de resolução**: Foram definidos os três tipos de resolução para as análises: rejeição, pendência e aprovação, com o intuito de padronizar o fluxo de retrabalho ([00:04:44](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.r5id5di52bv)).
  - **Orquestrador e carga inicial de dados**: Foi discutido que o orquestrador reagirá a essas informações para definir o fluxo do processo; como não haverá tela de backoffice neste momento inicial, a carga de dados será feita manualmente ([00:05:54](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.y3ciik8zcc8g)).
  - **Rigidez das categorias (Enums)**: Renan perguntou se as categorias seriam restritas a Enums (enumerações), e Renato confirmou a necessidade de forte tipagem para que o orquestrador consiga processar os dados corretamente ([00:07:18](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.wdoi20m44p1i)).
  - **Mapeamento de tarefas e motivos**: Renato explicou que, estruturalmente, o sistema prevê a possibilidade de uma tarefa ter múltiplos motivos, embora no momento o mapeamento esteja sendo desenhado de forma simples (um para um) ([00:09:28](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.23b1bq38kwaj)).
  - **Detalhamento do modelo de dados (Payload)**: Marcelo apresentou o modelo da entidade de análise, detalhando como o \`reason ID\` e o \`resolution type\` apontam para o cadastro global de motivos ([00:12:50](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.sarpbun6zest)) ([00:14:41](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.5k3z8br0o5s8)).
  - **Aprovação de análises**: Mateus questionou como fica o cenário de aprovação de renda; Marcelo e Renato esclareceram que aprovações não exigem necessariamente a seleção de um motivo, mas a estrutura permite essa configuração caso desejado ([00:15:32](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.1vsl3vm7pj4m)).
  - **Divisão das tarefas de desenvolvimento**: O escopo foi dividido em quatro sub-tarefas: persistência de domínio, criação de APIs, refatoração de análises (incluindo \`reason ID\`) e a carga manual dos dados baseada na planilha existente ([00:18:18](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.rxrp2xj0m17w)).
  - **Decisão sobre CRUD no backoffice**: Renan e o grupo decidiram tratar a criação de um CRUD (interface de edição) no backoffice como uma prioridade baixa ou um "spike" futuro, priorizando a entrega da funcionalidade principal agora ([00:19:36](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.crjn9xvm30h6)).
  - **Manutenção da lista de motivos**: Tatiana e o grupo discutiram a autonomia para editar os motivos no futuro; concluíram que soluções simples, como low-code ou scripts de atualização, seriam suficientes, evitando esforços de desenvolvimento desnecessários dado o caráter temporário do portal de operações ([00:23:23](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.pui9vlmbezo)).
  - **Execução da carga de dados**: Para a migração dos dados da planilha, Ronaldo sugeriu utilizar um script ou chamadas HTTP (via Make) em vez de alterações diretas no banco de dados (DML), o que foi aceito pelos participantes ([00:28:09](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.w8ejm4ismdzb)).
  - **Acesso ao Microservice Toolkit**: Ronaldo solicitou esclarecimentos sobre as permissões de aprovação de mudanças no Microservice Toolkit, sendo informado que o acesso parece restrito a "principals" e decidindo procurar Jonathan para auxílio ([00:33:42](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.qux4nipnlmq1)).
  - **Segmentação e filtragem por produto**: O grupo confirmou que o sistema será capaz de filtrar os motivos disponíveis no combo box do backoffice, garantindo que apenas as categorias relevantes para a tarefa em questão sejam exibidas ([00:31:56](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.zcpra354qyen)).
  - **Comunicação executiva**: Tatiana sugeriu a criação de uma apresentação executiva para explicar o refluxo e a orquestração para stakeholders como Lucas e Maçã ([00:34:33](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.pkv79ysfakjd)) ([00:36:20](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.joyzjua7v4a4)). O grupo decidiu adiar essa apresentação para a semana seguinte para maior refinamento ([00:37:17](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.udulre6dy0dc)).
  - **Flexibilidade da ferramenta de orquestração**: Marcelo destacou que, ao contrário de ferramentas anteriores, a solução baseada em código não possui limitações de fluxo, embora exija esforço técnico de implementação ([00:38:56](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.gsldutx60l4z)).
  - **Fluxo de dados do orquestrador**: Marcelo detalhou o fluxo: o sistema cria a entidade de análise, o agente aprova ou reprova, e o orquestrador reage com base no status (aprovado/rejeitado) e no \`resolution type\` associado ([00:40:37](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.wt8lqqnquwtv)).
  - **Responsabilidades técnicas finais**: As ações imediatas incluem a atualização de eventos para ler o \`reason ID\`, adaptação da consulta no backoffice para evitar múltiplas chamadas e a refatoração do orquestrador para passar o \`analysis ID\` para a engine ([00:46:05](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.3qjpi4t6z7wu)).
  - **Orquestração de fluxos entre Customer e Backoffice**: Renan Santos questionou a lógica do orquestrador quanto à criação automática de tarefas entre o fluxo de cliente e o de backoffice. Marcelo Rodrigues (Marcelinho) confirmou que a lógica é explícita no código: a conclusão de uma tarefa de inspeção do cliente dispara a criação de uma tarefa de backoffice, e o processo inverso ocorre caso haja uma rejeição, garantindo que o orquestrador gerencie as transições de forma fixa ([00:50:23](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.alijcjjrfd8a)).
  - **Alinhamento de nomes de tarefas e enums**: O grupo discutiu como o backoffice lê os nomes das tarefas, identificando que o sistema depende de enums específicos, como "veículo inspection". Gustavo Bertolino observou que seria necessário adaptar o backoffice caso o nome do step não coincidisse com o enum esperado. Renan Santos reforçou que o nome da tarefa deve corresponder ao nome do step para evitar que o backoffice precise de mapeamentos adicionais complexos ([00:51:22](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.tm3318t8ho7t)).
  - **Modelagem e Experiência de Desenvolvimento**: Marcelo Rodrigues (Marcelinho) explicou que a modelagem no orquestrador é flexível, permitindo configurações paralelas e cadenciadas. Eles concordaram que, embora melhorias na experiência de desenvolvimento sejam desejáveis futuramente, o foco atual deve ser manter uma implementação simples que permita testes eficazes antes de evoluir para padrões mais complexos ([00:53:21](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.q0obq59hgq8r)).
  - **Padronização de nomenclaturas entre sistemas**: Houve um debate sobre a necessidade de adaptar os enums do backoffice para coincidir com os nomes dos steps utilizados no orquestrador. Gustavo Bertolino, Renan Santos e Renato Filippelli concluíram que, para simplificar a manutenção, o ideal é que o nome da categoria no backoffice seja idêntico ao nome da step. Ficou decidido que a alteração necessária no backoffice para suportar essa nomenclatura será realizada pela equipe responsável .
  - **Refatoração do Orquestrador e atualizações no Microsoft Toolkit**: Marcelo Rodrigues (Marcelinho) detalhou as mudanças técnicas necessárias, que incluem a adição do campo "reference source" aos eventos e a refatoração do orquestrador para substituir o mapeamento baseado em strings por objetos. Adicionalmente, o Microsoft Toolkit precisará ser atualizado com novos enums e suporte ao formato "includes" para serialização de dados .
  - **Acessibilidade e restrição de uso do Microsoft Toolkit**: Renato Filippelli levantou preocupações sobre incluir entidades de análise específicas no Microsoft Toolkit, argumentando que isso poderia expor detalhes de microsserviços a aplicações não autorizadas. Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram que, embora o toolkit padronize a serialização, o controle de acesso e as permissões devem ser tratados via políticas de segurança na API, permitindo o uso do toolkit enquanto se bloqueia o acesso indevido .
  - **Ajustes adicionais em APIs e Kafka**: Marcelo Rodrigues (Marcelinho) pontuou a necessidade de realizar ajustes no listener do Kafka para propagar o campo "reference source" e atualizar a API de "loan application" para suportar a funcionalidade de "includes". Essas medidas visam garantir a correta integração e consulta dos dados de análise ([01:11:41](https://docs.google.com/document/d/1qNrnsUbH03Q3dgMk1w2V-DLC8jG6M5zdUQ7l7fWb_3k/edit?ouid=108913238464406425154#heading=h.2ele6jxpxkyd)).
  - **Lógica do campo Reference Source**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) esclareceram que o campo "reference source" já existe no domínio do step e está operacional. Ele atua como o ID da análise e permite o rastreamento reverso, garantindo que, ao concluir uma atividade de análise, o sistema atualize o step corretamente. A equipe confirmou que não é necessária uma nova implementação, apenas a garantia de uso contínuo desse campo .
  - **Planejamento e execução de tarefas**: Marcelo Rodrigues (Marcelinho) informou que possuem uma proposta de quebra de tarefas detalhada, orientada a TDD, e planejam distribuí-la com o time para evitar sobrecarga. Eles também discutiram problemas técnicos com o ambiente de sandbox, que está bloqueando a abertura de pull requests, exigindo que Marcelo Rodrigues (Marcelinho) execute um comando manual para contornar a restrição temporariamente .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mi9DYqluVLcNcmMUUPXpDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 24, 2026

## \[Orchestration\] Refinamento Técnico - Transcrição

### 00:00:02

  

**Renato Filippelli:** Melhorou? Tá dando para ver?

**Ronaldo Dias:** Sim.

**Renato Filippelli:** Acho que é importante perguntar agora.

**Ronaldo Dias:** Tá, tá. Agora tá.

**Renan Santos:** Aceita assim melhorou. M.

**Renato Filippelli:** Boa. Eh, então, a Spike aqui a gente trouxe um contexto de criar uma estrutura dentro da low application. É um recurso à parte que a gente vai utilizar eh métodos de API para conseguir atualizar essas informações. Eh, o que que eu fiz? Eu fiz o mapeamento junto com com as planilhas que foram disponibilizadas ali de eh pela TAT e pela Érica, né, de de pendências. e chegamos numa estrutura basicamente contendo esses campos. Eh, o ponto importante é que essa informação ela vai ser persistida por produto. Então, cada produto e a ideia é ser alimentado os motivos eh de acordo com a liberação ali de produto e também por componente, né? Vamos dizer assim, estamos falando de renda. Então, renda vai ter os motivos específicos de renda de AutoCT. que aí vai ter motivo de de renda de home.

  
  

### 00:01:11

  

**Renato Filippelli:** Depois essa estrutura já prevê essa evolução. Eh, como forma de a gente manter a informação única, eh, a gente vai utilizar um conceito ali de ativo desativado, né? Então a ideia do ativo aqui, ele vai ser possível que o usuário selecione, mas caso a gente desative algum motivo por, sei lá, ou descrição errada, descrição não, né, mas aquele aquele motivo específico não vai ser mais utilizado, a gente vai deixar ele como desativado, não vai ser possível mais selecionar, porém todo o histórico fica eh fica disponível, então não vai se não vai se perder a informação. Ah, boa. Um outro ponto importante é que nessa lista, pode ir falando, gente.

**Renan Santos:** Eh, eu eu eu levantei a mão porque você já tá naquela lista do a de cima ali que você tava antes e e tem relação com isso. Acho que vai ficar mais fácil de eu falar agora, tá? Eh, a gente acabou decidindo lá seguir com aquele esquema de preencher automaticamente um dos campos lá, tá? a gente combinou do esquema de notas, eh um campo que vai para notas e um campo que vai para observations. Um desses campos vai ser preenchido automático com textos padronizados que o pessoal vai passar pra gente um texto para cada motivo, eh, que não é necessariamente da descrição interna ou externo, ele é tipo uma resolução, uma coisa um pouco diferente, tá?

  
  

### 00:02:38

  

**Renan Santos:** Aí não sei se você vai entrar depois no detalhe desse terno externo. Acho que vale a gente ver se não precisa de um campo mais para esse

**Renato Filippelli:** Não, eu justamente é esse campo,

**Renan Santos:** cenário.

**Renato Filippelli:** descrição interna e descrição externa. O que que a gente vai colocar dentro do do escopo de análise, né? E o que que a gente vai disponibilizar em notas? Eu entendo que esses dois campos já comportam isso.

**Renan Santos:** Ah, entendi.

**Gustavo Bertolino:** E aí,

**Renan Santos:** Tá.

**Ronaldo Dias:** M.

**Gustavo Bertolino:** nessa V1 a gente preencheria o campo de externo para replicar lá no painel de notas.

**Renan Santos:** Não, esse campo vem preenchido já, Gustão. Eh, esse campo vem daqui do motivo e esse esse valor que tá aqui no motivo vai ser imputado lá no no comitário.

**Gustavo Bertolino:** vai preencher comentário e vai imputar lá em

**Renan Santos:** Isso. Isso. Eh,

**Gustavo Bertolino:** notas.

**Renan Santos:** mas então, Renato, depois a gente pode falar no final sobre os campos que a gente tinha combinado de texto para explicativo para IA, para cliente final. Talvez precise de um campo com essa

**Renato Filippelli:** É, o que a gente decidiu é que no momento não vai ser criado e pode ser criado

  
  

### 00:03:35

  

**Ronaldo Dias:** F.

**Renan Santos:** informação.

**Renato Filippelli:** posteriormente. Então essa essa estrutura ela evolutiva,

**Mateus Alcova:** Renato,

**Renato Filippelli:** né?

**Mateus Alcova:** boa.

**Renan Santos:** Beleza.

**Mateus Alcova:** Uma dúvida rápida, aproveitando que você tá com esse B aí, eh, você falou sobre renda,

**Renato Filippelli:** Oi,

**Mateus Alcova:** né? No caso, sobre renda, como que seria aí, cara? Eh, ele ele entraria no producte. É isso ou não? Não, né? A tipagem referente à renda, como que seria?

**Renato Filippelli:** categoria e ele é um N1 que

**Mateus Alcova:** Categoria boa. Análise reason. Ah, tá. Fechou então.

**Renato Filippelli:** Acho que vai ter aqui embaixo mais ou menos um deparable do que a gente já

**Mateus Alcova:** Ah, obrigado, cara.

**Renato Filippelli:** tem.

**Mateus Alcova:** Valeu,

**Renato Filippelli:** Beleza? Bom, eh, falando do escopo de análisis reason, que é o que a gente tá chamando aqui, eh, ele vai ter a capacidade de dizer se o motivo eh é rejeição, se é pendência e também vai possibil.

  
  

### 00:04:44

  

**Renato Filippelli:** Então, pensando no fluxo completo, a informação eh de respons. Quem que vai dizer que aquele motivo é uma pendência pro cliente? é a é o motivo que foi selecionado aqui, então vai tá persistido nessa tabela também, tá? Não sei se ficou claro

**Gustavo Bertolino:** e de recusa também,

**Renato Filippelli:** isso.

**Gustavo Bertolino:** né, para um um possível descarte também, certo?

**Renato Filippelli:** Isso aí. Beleza. Que mais que eu posso falar? O type a gente vamos ser três tipos, né, de que de fato eh eh uma rejeição. Aqui eu mapei também aprovação, tá, gente? Eh, qual que é a intenção? A gente tem um motivo de aprovação. Acho que se for usado algum internal description ou external description, a gente tem essa estrutura que ele comporta também, tá? Então, os tipos de pendência ou é rejeição ou aprovação ou um retrabalho. Então, retrabalho possivelmente é o que vai cair ali para cliente interno ou externo, tá? E aí a gente tem o descarte, que é rejeição, o customer, que é uma uma um uma pendência pro cliente fazer alguma operação.

  
  

### 00:05:54

  

**Renato Filippelli:** Então o orquestrador ele vai receber essas informações, né? E aí a gente pode entrar um pouco no detalhe mais paraa frente, mas a partir dessa informação, se cria um fluxo de um refluxo no no processo do cliente ou se é interno? Por enquanto a gente não tem o cenário de interno, mas a gente já tá mapeando aqui, tá? trazendo as categorias. Eh, aí, Mati, é o que você comentou, ele vai seguir o padrão que o orquestrador tem. Então, se não me engano, o domínio que a gente tá usando, que que foi documentado ali, né? Eh, o Enum será conforme o domínio. Então, essa parametrização vai ser fortemente acoplado a um domínio do orquestrador. Isso pra gente possibilitar todo o refluxo, né? Boa, cara. Acho que para essa. Bom, aqui a gente tem API, né, alguns eh recursos que a gente vai disponibilizar. Eh, lembrando que nesse primeiro momento a gente não vai ter telas backoffice para fazer a o ajuste ou a parametrização ou a manutenção dessas informações. Então, na história que eu criei, eh, tá previsto fazer uma carga manual dos dados ali, enquanto a gente não não cria isso no backoffice, vai ficar manual mesmo.

  
  

### 00:07:18

  

**Renan Santos:** Eh, mas não tá nem previsto para fazer agora esse segundo ponto assim, tipo, não tá nem mapeado como uma tarefa futura,

**Renato Filippelli:** Não,

**Renan Santos:** tá?

**Renato Filippelli:** boa. Alguma dúvida aqui? Senão vou ir para pro gira mostrar como que ficou as

**Renan Santos:** Eu tenho uma dúvida ali sobre o

**Renato Filippelli:** quebras.

**Renan Santos:** Zen se tem ali um guarantory veicle eh alguma coisa era escola para cima ali que era onde tava o guarantel aí. Eh, esses enuns a gente vai ter tipo na base ali. Eu só posso cadastrar se tiver dentro desses enumos. Não posso cadastrar uma uma atividade que tenha um um que tá sistema ali, né? Mas que tenha um análisis reason diferente do que tá

**Renato Filippelli:** Não,

**Renan Santos:** aí,

**Renato Filippelli:** porque nem o orquestrador vai saber lidar. Então é fortemente tipado, sabe? por criado um novo eh um novo Enum,

**Renan Santos:** tá?

**Renato Filippelli:** um novo uma nova categoria, possivelmente a gente precisou fazer o mapeamento no workflow desse step. Então é meio que andando junto,

**Renan Santos:** E essas essas categorias eh ela tem mais relação com

**Renato Filippelli:** sabe?

**Renan Santos:** tarefa ou ela tem mais relação com componente lá que a gente tem?

  
  

### 00:08:33

  

**Renan Santos:** Porque aí tá quase que separado por componente, né? Tirando o vec restrictions ali, que a princípio o nome vem a cabeça um componente dele, o restante são componentes. Mas tarefa eh se bem que a tarefa a gente tem específicas hoje, né? tarefa de eh uma identidade, biometria, mas é que tô pensando, por exemplo, dentro da biometria, eu posso ter mais de uma tarefa. Eh, isso aí seria uma categorização de fato, né? Seriam duas tarefas que é que tu tu tô tentando associar motivo com a com a tarefa pro orquestrador, sabe? como é que o diferencia. Eh, mas de qualquer forma, acho que dá para deixar para depois, tá? Como você falou, faseado a gente revisa

**Renato Filippelli:** Eh,

**Gustavo Bertolino:** é que o orquestrador na outra no outro mapeamento do Marcelinho,

**Renan Santos:** depois.

**Gustavo Bertolino:** ele vai ter esse campo de resolution, né? Então, por ele, ele vai saber diferenciar ali o que que é uma que que vai ser uma atuação do cliente ou

**Renan Santos:** É, é que eu tô pensando numa primeira outra tarefa.

**Gustavo Bertolino:** não.

**Renan Santos:** Eu tenho uma tarefa de eh incrof lá. Eu sei que se eu usar essa categoria,

  
  

### 00:09:28

  

**Gustavo Bertolino:** Uhum.

**Renan Santos:** eu sei que eu vou conseguir listar os itens que eu tenho que mostrar para income proof. Isso que eu falei, não sei se a relação é maior com a tarefa em si para eu poder filtrar na tarefa e exibir ou se a relação dele lá pro pro orquestrador saber ou isso vai servir pros dois sempre, né? Talvez sirva sempre pros dois, né? Tanto para eu direcionar paraa tarefa correta quanto

**Gustavo Bertolino:** É, eu entendo que sim,

**Renan Santos:** para boa.

**Gustavo Bertolino:** tá? Para para ambos.

**Renato Filippelli:** Boa, reagindo a os questionamentos, a gente estruturalmente tá prevendo uma lista, tá, Renan? Mas na prática a gente não tem nada hoje pronto para ser um um para n, mas em questão do da modelagem a gente já tá prevendo isso como uma lista. A gente só precisa entender os cenários quando chegar nesse momento, como você falou. Mas, por exemplo, estruturalmente o uma tarefa pode ter n motivos, uma tarefa pode derivar uma tarefa de, vamos dizer, formalization, como que o Marcelino sempre chama? Guarda-chuva. Eh, uma tarefa de guarda-chuva, ela pode derivar para n, ela tem n categorias, nálise, né?

  
  

### 00:10:46

  

**Renato Filippelli:** Ele pode analisar renda,

**Gustavo Bertolino:** É mais

**Renato Filippelli:** ele pode analisar veículo. E ali cada o o que eu tô dizendo que estruturalmente a gente tá prevendo ser uma lista dessa forma, mas por enquanto a gente tá associado à categoria um para

**Gustavo Bertolino:** Mas, por exemplo,

**Renato Filippelli:** um.

**Gustavo Bertolino:** dentro do análisis eu tenho uma lista de itens analisados. Aí seria isso o n para um que você tá falando?

**Renato Filippelli:** Um para n. Isso,

**Gustavo Bertolino:** Um para

**Renato Filippelli:** exatamente.

**Gustavo Bertolino:** n.

**Renato Filippelli:** A gente tá trabalhando ali falando tecnicamente do escopo de da de análises, né?

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** dentro do itens, do análises a itens.

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** É isso que a gente tá

**Gustavo Bertolino:** Uhum. É, e cada análise items vai ter um ID único ali,

**Renato Filippelli:** trabalhando.

**Gustavo Bertolino:** né? Não vai ter mais aquela aquela lista de ids, né?

**Renato Filippelli:** Isso aí.

**Renan Santos:** Boa.

**Renato Filippelli:** E aí, meu minhas cotas foram normalizadas, eu consegui criar, eu não, né? O Cloud quebrou as atividades em três.

  
  

### 00:11:46

  

**Renato Filippelli:** Três ma ficou ruim a visão aqui, né? Pera aí, deixa eu mudar minha tela. Eu vou perder vocês, tá? Por hora ficou melhor assim?

**Renan Santos:** Sim,

**Ronaldo Dias:** Opa, ficou

**Renan Santos:** se quiser dar um zoom aí, control mais ajuda.

**Renato Filippelli:** Então,

**Renan Santos:** Não, nem zoom mesmo. Se conseguir só aumentar o tamanho do texto lá, que fica mais fácil do que você colocar no zoom aí.

**Renato Filippelli:** é, não sei o atalho disso aqui não. Você falou control e já me perdi.

**Renan Santos:** É isso aí. Comand. Não sei qual que você tem. Como demais,

**Gustavo Bertolino:** Ô Renato,

**Renan Santos:** boa

**Gustavo Bertolino:** tem uma dúvida ainda sobre os enuns ali, só para acertar o entendimento. Você falou que vai ter uma amarração entre o os enuns ali, mas por exemplo, deixa eu só entender. Então, a partir de um type, eu vou só ter alguns, eu vou ter um resolution type específico para esse type aqui. Então, por exemplo, se eu escolho, se eu tenho um type do tipo rework, eu inevitelmente não posso ter um resolution type do tipo descart.

  
  

### 00:12:50

  

**Marcelo Rodrigues (Marcelinho):** É, você quer que eu mostro a tela aqui do do payload?

**Gustavo Bertolino:** Pode ser.

**Marcelo Rodrigues (Marcelinho):** A gente fala em cima. Deixa eu ver. Deixa eu aqui na Ultra Doc, ó.

**Gustavo Bertolino:** É, eu queria só entender essa amarração aí

**Marcelo Rodrigues (Marcelinho):** Mas é isso que você falou, assim, não faz sentido um mesmo item ter dois tipos de resolução,

**Gustavo Bertolino:** do

**Marcelo Rodrigues (Marcelinho):** é uma só, né? Eh, é que aqui talvez confunda um pouquinho, né, mostrar assim, mas vamos lá, vai. Eh, a gente tem, esse aqui é entidade de análises, né?

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** análises, a gente tem aqui a ID, a gente tem análises groups. Isso aqui é mais, não faz muito sentido pra gente hoje, foi mais do que a gente tem da estrutura de autofim, tá? Então o análise group hoje ele vai, cada item de análise group hoje, na verdade sempre vai ter um só. É isso que a gente vai ter assim como visão. E o os dados desse nível ficam todos vazios, só o analyze de itens que fica preenchido.

  
  

### 00:13:46

  

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** E aí hoje a gente aí nessa primeira fase a gente só vai ter um item de analis de itens porque hoje a gente prevê que um item de análise gera uma única, um único artefato, né? A gente por enquanto tá assim, eh, a gente suporta, né? que nem o Renato falou, porque isso aqui é uma lista, ó. A gente já fez em formato de lista,

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** a gente não fez em formato fixo de objeto, tá?

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Então suporta a gente evoluir isso depois, tá? Mas por enquanto a gente vai meter um first aqui, vai ignorar que isso aqui é uma lista. Aí dentro desse cara você vai ter o item type lá, o result, beleza? Aquilo que eh aquilo que foi preenchido ali, né? Tipo aqui seria o step que foi e o resultado, né? Então, se a gente rejeitou ou penciou, vai ser rejected, não importa. Tanto faz botão, vai ter só approved ou rejected aqui. Se aprovou, fica approved.

  
  

### 00:14:41

  

**Marcelo Rodrigues (Marcelinho):** Se você rejeitou ou pendenciou, esse result aqui fica rejected. Beleza?

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** E aí a gente vai ter o reason ID. Esse reason ID é justamente o ID daquela outra entidade que o Renato mostrou, aquela entidade que é mais global, né? Ela tá na raiz da L application, mas claro, ela é por produto, né? Por produto, categoria, né? Eh, então ele aponta a reason lá. Aí aquela reason lá eh,

**Gustavo Bertolino:** Já vai ter as narrações,

**Marcelo Rodrigues (Marcelinho):** é isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Ela vai ter esse detalhe aqui. É que isso daqui é só porque a gente vai ter uma ideia de includes aqui, ó, para ele já enfiar aqui dentro, tá? Mas isso aqui não existe semanticamente aqui dentro, ele é externo, tá? leia isso aqui como se fosse o campo lá daquela outra entidade. Ele vai simplesmente plugar e preencher aqui paraa gente ter essa facilidade não ter que orquestrador ficar buscando isso, tá?

  
  

### 00:15:32

  

**Marcelo Rodrigues (Marcelinho):** E lá dentro ele vai ter, ele tem vários campos, tá? o detail lá tem vários campos que é todo aquele cadastro lá do motivo. Então, naquele motivo global que você colocou, você vai escolher um resolution type para ele. Se ele vai ser o cliente que resolve isso, se ele é interno, putz, o cliente não consegue resolver, tem que ser um consultor entrando em contato com ele, enfim. Ou no caso quando é um descarte mesmo, vai est discard aqui, tá? Então essa seria a estrutura. Aí quando vier pro orquestrador a gente só vai colocar os campos necessar que são necessários pro orquestrador, por isso que tá com essa visão reduzida, tá? Porque essa aqui é a spec do orquestrador lá depois.

**Mateus Alcova:** Marcelinho, uma dúvida. Eh, eu fui atrás aqui com a Érica para pegar o Figma lá do de renda, por exemplo, eh, o backfice de renda. Eu vi que quando ele aprova uma análise, eh, ele informa a renda confirmada do do cliente, sabe? Nesse cenário como que fica ou eu tô viajando muito, eu tô confundindo domínios,

  
  

### 00:16:39

  

**Marcelo Rodrigues (Marcelinho):** Ele aprova e fica uma renda. Mas aí é que aí acho que é tudo domínio separado,

**Mateus Alcova:** pô.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** É, esse é o tema que a gente vai discutir a nível produto mais tarde,

**Mateus Alcova:** É. Ah, tá. É,

**Renato Filippelli:** Mat.

**Mateus Alcova:** eu imaginei que eu estaria confundindo alguma coisa.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Beleza, então.

**Marcelo Rodrigues (Marcelinho):** Isso

**Renato Filippelli:** Mas eh na em teoria não é um pou um escopo fora desse que a gente tá

**Marcelo Rodrigues (Marcelinho):** é

**Renato Filippelli:** discutindo, tá? que você

**Marcelo Rodrigues (Marcelinho):** isso aí, nesse caso, ele só vai ficar resolution type.

**Renato Filippelli:** trouxe.

**Marcelo Rodrigues (Marcelinho):** Aqui na verdade ele vai est approved, né? E o approved aqui eu acho que ele não vai ter uma razão. Ele não vai selecionar uma razão, né, Renato? Confirmando até entendimento. Quando você aprova, você nem seleciona o motivo, né? Porque você aprovou.

  
  

### 00:17:19

  

**Renato Filippelli:** Cara,

**Marcelo Rodrigues (Marcelinho):** Isso aqui tudo fica na

**Renato Filippelli:** eu entendo que poderia é assim,

**Marcelo Rodrigues (Marcelinho):** no

**Renato Filippelli:** vai ter um poderia ter um reason ID de approved, sabe?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** Não vejo o problema ter isso a nível de cadastro e seria interessante até para trazer o internal description ou external description,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renato Filippelli:** como Renan comentou. Então a gente poderia utilizar hoje análise result ele prevê também tem eh motivos de aprovação, sabe? Aleluja.

**Marcelo Rodrigues (Marcelinho):** Uhum. Entendi. É que porque esse aqui não vai fazer sentido, tanto faz, porque se for a pru de o result aqui em cima, ele simplesmente continua, né? Esse de baixo, ele vai servir só para abrir a tarefa de penciamento, né? Aí show. Desculpa interromper. Vamos lá.

**Renato Filippelli:** Boa. Então, na prática, a gente tem quatro, uma história, né, com quatro subtesques. Uma, eh, de criação de e persistência de e domínio, a outra de criação das APIs ali, os crudes.

  
  

### 00:18:18

  

**Renato Filippelli:** um outro ajuste que é o refing análises para incluir o reason ID dentro do items e fazer um processo ali manual de fazer a carga dessas informações em produção com base na planilha que a gente tem hoje, que se eu não me engano eh a Érica aqui consolidou ali. Beleza? Esse aqui é o escopo de motivos linkcado um pouquinho com com a parte de análises ali, tá? Eu acho que nas próximas a gente pode pensar um pouco melhor em se vale a pena separar, é, né, com em spikes separadas essa essas atribuições, porque é um fluxo muito conectado, né? Então, a, eu, eu, Marcelinho, a gente trocou bastante ideia aqui. Se fosse uma só, acho que seria mais fluído, mas fica de melhoria pra gente nos próximos termos. Da minha parte é isso. Algum ponto, pessoal?

**Renan Santos:** Eh, são três tarefas, então, persistência, domínio, API CRUD, quatro, né? Integração, análise, converter planilha de motivos para o sistema VPA. Esse converter é o que? Eh, já é o preenchimento já é o da carga

**Renato Filippelli:** É, como não vai ter tela, né, a gente precisa fazer a carga, então precisa eh tem que transcrever a planilha que a gente tem hoje dos detalhes para colocar no

  
  

### 00:19:36

  

**Renan Santos:** lá,

**Renato Filippelli:** Seria

**Renan Santos:** tá? Eh, eu tô pensando aqui na em duas coisas aí,

**Renato Filippelli:** isso.

**Renan Santos:** tá? a questão do incremento que a gente vai precisar fazer para quando for para hub lá ter os textos, se a gente já deixaria nesse épico ou se ele entraria lá no épico da hubo for falar de refluxo. Eh, é para para ter os textos pro front lá, tá? Porque agora não é esse copo mesmo, porque a gente tá falando da listagem motivos e tudo mais. Eh,

**Renato Filippelli:** Tem um external description aqui,

**Renan Santos:** mas provavelmente depois não, mas eu entendi que ele é o o esquema do backoffice ainda,

**Renato Filippelli:** ó.

**Renan Santos:** né? É voltado pro backofice ali, né? Só para só para acho que deixar mais claro. Deixa eu tentar pegar um Figma rapidão aqui que é o do acho que é o da R lá que tem que é o de

**Renato Filippelli:** Mas não poderia adicionar uma coluna aqui,

**Renan Santos:** reflu.

**Renato Filippelli:** não teria problema não, tá, Renan? Se for um campo à

**Renan Santos:** É,

**Renato Filippelli:** parte.

**Renan Santos:** então a minha dúvida é se a gente já faria algo agora ou se a gente espera.

  
  

### 00:20:46

  

**Renan Santos:** Não sei o que vocês acham, hein. Espera até a gente trazer o hub, por exemplo, e lá na discussão da hubrementa. Talvez seja melhor deixar para depois, né? a gente vai ter mais contexto.

**Renato Filippelli:** Pode ser evolutivo, não vejo

**Renan Santos:** Boa. E o segundo ponto é a questão desse crude ali,

**Renato Filippelli:** problema.

**Renan Santos:** eh, eventualmente vai ter alteração com alguma frequência aí, né, no início paraa edição e tudo mais, pra gente não precisar ficar fazendo edições, talvez vale já deixar como prioridade mais baixa aí a gente criar esse crude no backoffice lá.

**Gustavo Bertolino:** O que eu vou ter

**Renan Santos:** Aí não sei se acha que daria para colocar já aí com o contexto que tá ou se é melhor desenvolver primeiro e depois de pronto caso tenha alguma mudança, a gente bolar um crudezinho lá. Porque sendo um crude baseado em algo novo, imagino que seja até mais fácil de fazer no backoffice lá, porque é do zero. É uma telinha nova do backoffice, instrui lá ser um crude simples, eh, que vai ter que fazer um get para ver informação, poder editar os dados e tudo mais, né? O, talvez o que tenha de regra é o quais dados podem ou não ser editados.

  
  

### 00:21:45

  

**Renan Santos:** Quando eu tiver um enum, da onde vou buscar o Enum? a parte mais chata ali.

**Renato Filippelli:** É, o que eu vejo que eu ganho de fato paraa solução é ter isso disponibilizado, tá? Então eu vejo que essa entrega já tem um ganho e aí a manutenção dela a gente pode fazer depois dessa

**Renan Santos:** Eh

**Renato Filippelli:** entrega. Entregando isso aqui, a gente já destrava outros outros contextos. É isso que eu quis dizer. e a manutenção dessa informação ser criada de fato no no backofice, mas aí seria uma uma subtesque ou uma história a parte desse épico, sabe?

**Marcelo Rodrigues (Marcelinho):** É, eu eu acho

**Renato Filippelli:** Uma coisa é ter a manutenção,

**Marcelo Rodrigues (Marcelinho):** bom.

**Renato Filippelli:** outra coisa é a gente ter a a API disponibilizada.

**Marcelo Rodrigues (Marcelinho):** Exato. É porque assim, a gente já tem em mãos o que que a gente quer. É aquele ponto que a gente falou da já ter a carga, né? Então a gente já vai entregar essa carga no banco de dados, né? Então isso vai num DML no banco de dados lá que vai fazer esse cadastro lá na lá fixo.

  
  

### 00:22:41

  

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** Então isso a gente é um legal,

**Renato Filippelli:** não, não migration, mas enfim,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** pode ser n meos via também dá para fazer

**Marcelo Rodrigues (Marcelinho):** É sim. VIP. É isso, é verdade.

**Renan Santos:** É,

**Renato Filippelli:** isso.

**Renan Santos:** é o meu ponto é poderia ser uma tesque a mais ali para fazer a sequência,

**Marcelo Rodrigues (Marcelinho):** VIP.

**Renan Santos:** sabe? A questão do crud e a gente já mata isso, não deixa ado técnico para depois,

**Renato Filippelli:** É,

**Renan Santos:** sabe?

**Renato Filippelli:** seria um um spike só para isso. No meu ponto de vista aqui,

**Renan Santos:** O spike. Isso.

**Renato Filippelli:** a gente eh eu não eu não olhei perfeito,

**Renan Santos:** Acho que precisa um spike para investigar a melhor forma de fazer ele ainda.

**Renato Filippelli:** porque eu não segui nenhum padrão e não olhei para essa parte de experiência no front ali, sabe? no

**Renan Santos:** Boa, Tati.

**Renato Filippelli:** backof.

**Renan Santos:** Você acha que vai ter edição frequente nessas informações aí? Uma vez que a gente pegue a lista lá, não vai ter tanto motivo novo, né?

  
  

### 00:23:23

  

**Renan Santos:** que a gente vai pegar com os três já principais ali.

**Tatiana Nogueira:** Eu acho que no começo não deveria assim,

**Renan Santos:** Eh,

**Tatiana Nogueira:** mas acho que a gente deveria pensar num formato que de tempos em tempos vai ter alguma revisão, né? E eu gostaria de não deixar isso com a gente, sabe? Tipo, de ter algum mecanismo que eles tenham autonomia. Não sei se é

**Renan Santos:** boa. Acho que então eu deixaria spike aqui já nesse,

**Tatiana Nogueira:** possível.

**Renan Santos:** cara, porque daí a gente já aproveita o escopo que vai estar mexendo nisso e já resolve na

**Renato Filippelli:** Ja.

**Tatiana Nogueira:** É, até lembrando de Rome,

**Renan Santos:** sequência.

**Tatiana Nogueira:** eu lembro que vir e me desses pediam para mudar,

**Ronaldo Dias:** Home.

**Tatiana Nogueira:** sabe?

**Ronaldo Dias:** É,

**Tatiana Nogueira:** E tipo,

**Ronaldo Dias:** a gente tinha um lá não tinha tela também.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Geralmente era fril meu que fazer isso.

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Aí eu cheguei a criar um,

**Tatiana Nogueira:** Aliás, três lá.

**Ronaldo Dias:** eu cheguei a criar um cenário no make e lia o Google Sheets e atualizava motivos

**Tatiana Nogueira:** É,

**Ronaldo Dias:** de pendência descarte.

**Tatiana Nogueira:** é,

**Gustavo Bertolino:** e toda lista vai poder atualizar ou

  
  

### 00:24:12

  

**Tatiana Nogueira:** acho que não,

**Ronaldo Dias:** Não

**Tatiana Nogueira:** acho que vai ter que ter algum permissionamento.

**Gustavo Bertolino:** inserir. Então aí eu acho que

**Tatiana Nogueira:** Éida.

**Marcelo Rodrigues (Marcelinho):** Vai ser algum líder, né?

**Renan Santos:** A gente já tem alguma opção de permissionamento eh do próprio backoffice,

**Gustavo Bertolino:** Ja.

**Ronaldo Dias:** É

**Renan Santos:** tá? Cada cardzinho,

**Tatiana Nogueira:** Tem jeitos.

**Renan Santos:** cada cardzinho que a gente tem lá, dá para escolher a permissão para por pessoa. Então, sendo um card novo de cadastro de motivos,

**Gustavo Bertolino:** M.

**Renan Santos:** de pendência, acho que a gente tá resguardado a princípio,

**Tatiana Nogueira:** Aí,

**Renan Santos:** tá funcionar. Eh, pode

**Tatiana Nogueira:** e aí, gente, só um parênteses assim,

**Renan Santos:** deixar.

**Tatiana Nogueira:** acho que pode ser algo low code, algo simples. Acho que não precisamos, sei lá, só ter um mega esforço para isso, né?

**Ronaldo Dias:** Além que eu não sei assim, eu eu tenho uma sensação de que se a gente jogar pro Cloud,

**Tatiana Nogueira:** Pode.

**Ronaldo Dias:** ele sai do outro lado,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Ronaldo Dias:** Пок.

**Tatiana Nogueira:** Eu gosto. É,

  
  

### 00:25:02

  

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Tatiana Nogueira:** por que que eu tô falando isso? Porque tem uma discussão maior, gente, que o portal de operações ele vai existir por um curto espaço de tempo. Então, a gente tá migrando do MDO pro portal de operações. Eh, mas vai ser uma ferramenta pouco utilizada por o foco é auto serviço, depois agentes e de por último humano. Então, a gente vai tá criando uma estrutura que a gente espera que a maioria dos clientes sigam viaiço, caso não sigam, que o agente possa apoiar ele ali.

**Renato Filippelli:** Ora

**Tatiana Nogueira:** e a chegar no contrato de ponto a ponto e o que o agente não conseguia apoiar a esse entro humano, entendeu?

**Ronaldo Dias:** É,

**Tatiana Nogueira:** Então eu não teria muito esforço.

**Ronaldo Dias:** mas essa parte eu acho que é é até mais configuração, né? Então assim, eh,

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** eu acho que mesmo no cenário de a gente tal a gente nós teríamos ainda que que

**Tatiana Nogueira:** É verdade,

**Ronaldo Dias:** parametrizar, né?

**Tatiana Nogueira:** verdade. Uhum. Concordo.

**Ronaldo Dias:** Eh, mas eu iria numa solução tipo simples funcional, sabe? O menor esforço possível que funcione. Eu acho que já tá valendo,

**Renan Santos:** É,

**Ronaldo Dias:** tá?

  
  

### 00:26:08

  

**Renan Santos:** o backoffice ele é até ele tem essa possibilidade, né? Sendo usando design, usando exemplos que já tem lá, a gente consegue simplificar esse tipo de coisa. Você precisar altar, por exemplo, você precisar fazer algo muito grande, né? Eu vi que você tava tentando mudar o type ali, Renato. Acho que você, ele acabou criando subtestes de uma história, né? Em vez de várias histórias,

**Renato Filippelli:** É,

**Renan Santos:** em vez de quatro histórias.

**Renato Filippelli:** eu queria uma spy que a parte tu não muda ou Não, deixa eu ver.

**Renan Santos:** Não, estamos ouvindo

**Renato Filippelli:** Não,

**Renan Santos:** você.

**Renato Filippelli:** eu queria uma uma spike a parte ali no épico de estrutura e motivo de pendência e recuso para criar a estrutura no backofice para manutenção de análisis

**Renan Santos:** Boa. Mas eu ia, é, eu ia tirar essa dúvida aí.

**Renato Filippelli:** reason.

**Renan Santos:** Vocês acham que mantém uma história, uma pessoa só pega e faz tudo

**Renato Filippelli:** Aqui não tá não tá refinado, tá? Então são duas coisas separadas no meu ponto de vista.

**Renan Santos:** ou

**Renato Filippelli:** Essa que eu mostrei da lista de pendências já tá pronta para dar um barra tesque ali no cloud e ele criar tudo, a maior parte, menos a lista, né?

  
  

### 00:27:08

  

**Renato Filippelli:** De fato. Essa precisaria dar um plan ali para entender qual que é o contexto. Precisa precisa entender um todo

**Renan Santos:** isso. Mas esse é o ponto, ó. Ol7,

**Renato Filippelli:** aí.

**Renan Santos:** que é a história que você mostrou ali, eh, ela, uma pessoa só roda um barra tesc ali e resolve. Não precisam de dividir entre mais pessoas,

**Renato Filippelli:** Sim, entende que sim, mas ela não contém isso do backoffice.

**Renan Santos:** tá?

**Renato Filippelli:** É isso que eu tô dizendo. Ela é focada em low application. Análise reason em low

**Renan Santos:** Ah, sim, sim.

**Renato Filippelli:** application.

**Renan Santos:** Vai ser separado mesmo, não tem problema. Tá certo? E aí, como fica a questão da da carga lá do converter para linha de motivos ali? Tipo, a ideia é que você comentou que tem várias possibilidades, né? Mas como que o o Cloud conseguiria fazer isso ali se ele pegasse esse quark subito, ele consegue tocar sequencial ali também? Porque ele vai à planilha, beleza, ele tem acesso, mas como subir isso lá,

**Marcelo Rodrigues (Marcelinho):** Ele bate em ele consegue,

**Renato Filippelli:** Cara,

  
  

### 00:28:09

  

**Renan Santos:** ele

**Marcelo Rodrigues (Marcelinho):** né, fazer.

**Ronaldo Dias:** É,

**Renato Filippelli:** essa tática é um pouco

**Ronaldo Dias:** se quiser economizar token,

**Renan Santos:** é isso que eu tô pensando.

**Ronaldo Dias:** se se quiser economizar token, gente, é tão fácil ler um um um Google Sheets no make e fazer uma chamada HTP que é 10 minutos a gente faz um script lá que varre a o o arquivo e fica fazendo post no na PI.

**Marcelo Rodrigues (Marcelinho):** É, mas aí o Cláudio C também,

**Ronaldo Dias:** É,

**Renan Santos:** Ele pode, é, ele pode escrever o script para fazer também,

**Ronaldo Dias:** então pode fazer o script,

**Marcelo Rodrigues (Marcelinho):** então ele também pode.

**Renan Santos:** por exemplo.

**Marcelo Rodrigues (Marcelinho):** Ja.

**Ronaldo Dias:** então sei lá.

**Renan Santos:** É que eu fiquei pensando tipo justamente nisso, assim, eu tenho, sei lá, 200 registros e o cloud code ficar ali fazendo point um para um, né? Acho que vai muito destrução de como fazer lá, mas enfim. Eh, era só para ter certeza se o escopo todo ali ele conseguiria encaixar, tá?

**Renato Filippelli:** Mas isso eu entendo que tem bastante atuação ainda nossa, tá? Não é vai precisar pegar os campos para ver se tá tudo mapeado para de fato inserir depois, sabe?

  
  

### 00:29:10

  

**Renato Filippelli:** Ainda tem o trabalho de de meio que refinar a planilha ali da Érica campo a campo para exatamente quais as informações que a gente precisa colocar.

**Renan Santos:** Tá beleza. Acho que

**Renato Filippelli:** Não tá pronto isso. Não tá pronto esse mapeamento. É isso que que eu quis dizer, tá?

**Renan Santos:** d

**Renato Filippelli:** Então tem que fazer esse essa mineração aí, mas não vejo uma coisa de outro mundo, tá gente? Mas é uma atividade um pouco mais com mais carga cognitiva, né? O Laud não conseguiria fazer

**Renan Santos:** Boa. Mas acho que sem problema, cara.

**Renato Filippelli:** sozinho.

**Renan Santos:** Olhando no detalhe aqui, as três primeiras ali, elas têm a descrição, então são testes mais técnicas. CLAD consegue subir de boa, porque ele tem inscrição do subitem. Nessa última, realmente vai ser um pouquinho mais manual. Daí vai dar criatividade do dev ali de como que ele vai instruir o cloud a fazer o registro. Acho que dá para dá para

**Renato Filippelli:** Marcelinho, eu ia via DML, eu falei via não sei o quê, pode ser via postman.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** subir.

  
  

### 00:30:14

  

**Marcelo Rodrigues (Marcelinho):** acho que post é melhor que DML realmente viajia não faz sentido.

**Renato Filippelli:** Vou abrir um chamado para para data fazer um inserto. Eu tô brincando, gente. Desconsidera que eu

**Marcelo Rodrigues (Marcelinho):** DBA,

**Ronaldo Dias:** Antigamente a gente fazia via migration.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Nada, nada contra

**Renato Filippelli:** tô

**Ronaldo Dias:** aí.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Abre,

**Marcelo Rodrigues (Marcelinho):** é que é um domínio,

**Renan Santos:** abre o ti. Não por

**Marcelo Rodrigues (Marcelinho):** mas é que é um domínio tão volátil, né,

**Renan Santos:** um.

**Marcelo Rodrigues (Marcelinho):** que aí fica meio assim, né, para

**Renato Filippelli:** é mig é mais estruturante. Acho que melhor API nesse cenário.

**Ronaldo Dias:** Ja.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Так.

**Renan Santos:** Eh, então aqui principalmente Quido, acho que contexto novo, Kido. Acho que dá para você ter, não sei, você não acompanhou tanto do começo ali, mas Gustavo, Kido, Marcelinho, Renato, alguma dúvida sobre essa implementação? Que aí a Tes para um de vocês ali mais Gustavo e Quido, né? que o Orcelinho vai entrar de férias aí, então vai pegar tesque nova agora.

  
  

### 00:31:03

  

**Renan Santos:** Eh, alguma dúvida ali do de como seguir, algum ponto de que a que faltou ali eu já daria para puxar essa história caso caísse aí para

**Gustavo Bertolino:** É,

**Renan Santos:** vocês?

**Gustavo Bertolino:** acho que já dá para já dá para puxar essas histórias, sim, tá? Acho que o Renato falou que tem uma ou duas ali que precisa de um plan, né?

**Renan Santos:** Não, é uma só.

**Gustavo Bertolino:** Sist.

**Renan Santos:** É só a do do da carga de DF.

**Gustavo Bertolino:** Tá, mas o restante tá tá bem. Para mim a compreensão tá tá

**Renan Santos:** Boa. É, eu pergunto mais para saber se tá claro,

**Gustavo Bertolino:** OK.

**Renan Santos:** eh, principalmente para vocês ali que estão atuando mais no back, né? Mas aí é prioridade, tá? Vocês seguem com que vocês estão fazendo de vistoria. Essa tesca aqui a gente deixa no backlog. Muito provavelmente o o Vini voltando,

**Gustavo Bertolino:** Угу.

**Renan Santos:** terminando o item dele, alelega, ou se a gente terminar a vistoria antes, pega. Então, vou entrar na fila aqui, tá? Não precisa a gente já correr para resolver, mas é uma das prioridades aí, tá?

  
  

### 00:31:56

  

**Renan Santos:** junto com vistoria, a gente tem que ter essa listagem. Eh, e acho que é isso desse tema, tá? A gente teria um outro item aqui, só que a Mari dela lá, ela me avisou aqui.

**Renato Filippelli:** Eu tenho do Marcelinho aqui a continuidade desse,

**Renan Santos:** E é, então isso que eu falar,

**Renato Filippelli:** né?

**Renan Santos:** acho que se a gente quiser trazer já, se tiver eh pronto para trazer já, Marcelinho, a gente pode trazer depois a Mari puxa a questão da da Rob em outro

**Gustavo Bertolino:** É, tem dois pontos.

**Renato Filippelli:** Ah,

**Renan Santos:** fon.

**Renato Filippelli:** entendi. Perdão.

**Gustavo Bertolino:** Eh, um ponto é sobre vai ter alguma segmentação por produto por enquanto nessa listagem ou não?

**Renan Santos:** Tem ali, tem a segmentação ali por produto.

**Gustavo Bertolino:** A gente

**Renan Santos:** vai cadastrar sua auto, mas tem lá um campo para informar qualquer

**Gustavo Bertolino:** é,

**Renan Santos:** produto.

**Gustavo Bertolino:** pensando em evolução para outras BUUS, né? Acho que é interessante ter essa segmentação. E uma segunda dúvida é no Opa,

**Marcelo Rodrigues (Marcelinho):** é o producte.

**Gustavo Bertolino:** é, desculpa aí.

**Marcelo Rodrigues (Marcelinho):** O product type tem o campo product,

  
  

### 00:32:37

  

**Renan Santos:** Po.

**Marcelo Rodrigues (Marcelinho):** né, que tá tá fixo lá. E tem aquela outra categorização que Renato mostrou também. Aí a dúvida também é, a gente vai ter uma categorização múltipla, acho que vai ter, né? Uma para documento de identidade, outro de renda. gestoria, tipo

**Renan Santos:** Multiplique em sentido,

**Marcelo Rodrigues (Marcelinho):** separado,

**Renan Santos:** tipo uma mesma tarefa eu poder marcar mais de um uma mesmo motivo, eu poder marcar mais de uma tarefa.

**Marcelo Rodrigues (Marcelinho):** não. O motivo global ele pode ser categorizado no ele vai aparecer ali no combo só para aquela razão, ele já aparece filtrado. Por exemplo,

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** motivos de documento não aparecem em motivos de historia e vice-versa.

**Renan Santos:** Isso aí no back office a gente filtraria.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** É, tem que prever esse recurso de filtro aí também. Não sei se tá lá, Renato, no porque quando eu fizer o geta

**Gustavo Bertolino:** É, no get,

**Renan Santos:** perfeito.

**Gustavo Bertolino:** pelo que eu entendi, tem um um parâmetro lá para orientar o front, né?

  
  

### 00:33:42

  

**Renan Santos:** Então perfeito. É isso. Por produto e por por eh esqueci o nome category ali. Beleza. Então vamos pro teu tema ali, Marcinho. Quem?

**Ronaldo Dias:** Deixa só furar fila rapidinho,

**Renan Santos:** Ah,

**Ronaldo Dias:** gente, para falar de negócio,

**Renan Santos:** foi bom.

**Ronaldo Dias:** não tem nada a ver com que a gente tá vendo aqui, mas só para ajudar trust. Eh, dúvida mud e aprovação de mudança no Microservice to Kit. Eh, vocês têm acesso ou é só o Aurélio? Eu não sabia que era só o Aurélio,

**Marcelo Rodrigues (Marcelinho):** Eu acho que é só principal,

**Ronaldo Dias:** mas a galera lá em Trust só Prinpôle.

**Renan Santos:** Aí,

**Marcelo Rodrigues (Marcelinho):** porque tem aquele é grupo de líderes,

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** né? Pelo que eu lembro.

**Ronaldo Dias:** Ah,

**Renan Santos:** É bom que o Edu Aurélio estão fora,

**Ronaldo Dias:** então o Eduard, olha,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Ronaldo Dias:** estão fora.

**Renan Santos:** né?

**Ronaldo Dias:** Vou ver pedir ajuda pro Jonathan, então. Mas valeu, gente. É mais só para matar dúvida aqui que eu nunca não lembro de vocês terem passado perrinho com a por aprovação, mas eh o ele tava sempre por perto aqui, né?

  
  

### 00:34:33

  

**Renan Santos:** Mas foi recente isso, né? Não era assim, foi mudado,

**Ronaldo Dias:** Or

**Renan Santos:** operado recente.

**Renato Filippelli:** faz mais acho que um ano.

**Renan Santos:** Ah,

**Ronaldo Dias:** é.

**Renan Santos:** não é recente.

**Ronaldo Dias:** Nossa,

**Renan Santos:** Deixa pegar.

**Ronaldo Dias:** tá ficando velho também, Renan. O tempo passa diferente,

**Renan Santos:** F.

**Ronaldo Dias:** não foi outro dia, 5 anos atrás. Mas beleza, era isso.

**Renan Santos:** Eh,

**Ronaldo Dias:** Valeu pela pela resposta aí.

**Renan Santos:** tranquilo.

**Tatiana Nogueira:** Eh, deixa eu,

**Renan Santos:** Так.

**Tatiana Nogueira:** deixa eu perguntar uma coisa antes.

**Marcelo Rodrigues (Marcelinho):** Pode falar No.

**Tatiana Nogueira:** Eh, tudo bem, vai ter a com isso aí, mas eh toda essa proposta de refluxo que a gente tá fazendo, Marcelinho, que você começou, né, um trabalho ali e agora tem mais pessoas envolvidas. Eh, aí, Renan Ronaldo, não sei lá, não seria legal a gente, tipo, fazer um slide meio executivo explicando como a gente tá pensando de funcionar toda essa parte de refluxo com a orquestração e apresentar para eles?

**Renan Santos:** Eh, acho que sim.

**Tatiana Nogueira:** A gente já tá maduro para isso ou espera mais?

**Renan Santos:** A gente não tem ainda não.

  
  

### 00:35:32

  

**Tatiana Nogueira:** Tá

**Renan Santos:** É que o ponto é que a gente a gente já sabe mais ou menos assim para negócio.

**Tatiana Nogueira:** bom.

**Renan Santos:** Acho que a gente sim, a gente tá maduro, a gente sabe mais ou menos o caminho que a gente quer seguir ali, tá? É, a gente não tem o detalhe implementado ainda.

**Tatiana Nogueira:** Uhum.

**Renan Santos:** O meu ponto é que, putz, pode ser que a gente mude alguma coisa depois que olhar pro detalhe, tem que fazer alguma alteração.

**Tatiana Nogueira:** Tá.

**Marcelo Rodrigues (Marcelinho):** É quando implementar de fato e validar,

**Ronaldo Dias:** É por isso que acho que o é por isso que o teste dame

**Marcelo Rodrigues (Marcelinho):** né, e testar.

**Tatiana Nogueira:** Uhum. É, mas a gente pode comprar o plano, entendeu? Tipo, ó,

**Ronaldo Dias:** M.

**Tatiana Nogueira:** tem o plano desse teste dame, tem, sabe? Acho que para negócio talvez seria legal, não sei, porque é algo que a gente quer puxar para desenvolver já em Juda,

**Renato Filippelli:** Eu acho que já tá

**Tatiana Nogueira:** sabe? Então,

**Marcelo Rodrigues (Marcelinho):** Ча

**Renato Filippelli:** documentado no C4 que o Aga complementou ali dar nova arquitetura ali já tá faz um tempo esse escopo.

**Tatiana Nogueira:** ô, ô, Renan, você consegue puxar isso pra gente fazer algum slide executivo e apresentar depois?

  
  

### 00:36:20

  

**Tatiana Nogueira:** Se ficar em cima para essa sexta, pode ser na outra.

**Renan Santos:** Mas é para apresentar para

**Tatiana Nogueira:** Pro Lucas,

**Renan Santos:** quem?

**Tatiana Nogueira:** pro Sveel, pro Maçã deve est a par, né? Mas o maçã vai tá lá. Eh,

**Renan Santos:** Então, bom,

**Tatiana Nogueira:** Gabi.

**Renan Santos:** eh, eu aproveitar o que estamos falando. Eu até comentei com o Ronaldo sobre assim, porque eu tava um pouco por fora do assunto desse esquema de de Dame que a gente tá fazendo

**Tatiana Nogueira:** Uhum.

**Renan Santos:** e me tava na dúvida sobre tipo quem que é o interessado assim, sabe? se é o se é área de negócio de alta,

**Tatiana Nogueira:** Acho que o Lucas tem,

**Renan Santos:** então se área

**Tatiana Nogueira:** o Lucas, o Lucas sempre fala de tipo como é que a gente vai ter um orquestrador inteligente para n tipos de de cenários, né,

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** sem a gente ter que ficar cadastrando. Então,

**Ronaldo Dias:** o pedido veio pra gente pelo Maçã,

**Tatiana Nogueira:** acho que seria legal dar uma resposta lá.

**Ronaldo Dias:** tá? Eh,

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** mas o Massani tá provavelmente além de querer validar a ideia aqui, né? Eh, querendo dar mais clareza ali pro pro pros stakeholders.

  
  

### 00:37:17

  

**Ronaldo Dias:** Eu acho que Lucas, o Sveel já provocou algumas vezes do GT também.

**Tatiana Nogueira:** Ne.

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** Ja.

**Ronaldo Dias:** e acho que pelo que o Massam me passou no no ar ali, eu acho que até o Sérgio tá bem interessado em pegar esse output do nosso teste Dame aqui, tá? Que ele comentou que provavelmente vai ser um tema que o que o Sérgio deve perguntar se a gente conseguiu ter alguma evolução ali na Monfley Review na sexta-feira, tá? Então, eh, eu acho que pode ser legal a gente citar que a gente tá fazendo e talvez apresentar um pouco do que a gente tem, mas resultado, resultado mesmo só vai ser depois que a gente conseguir rodar para valer,

**Tatiana Nogueira:** Ah, não. Sim.

**Ronaldo Dias:** né?

**Tatiana Nogueira:** Eh, eu acho que, tipo, seria legal a gente apresentar antes de começar a fazer, porque daí às vezes vai surgir algum ponto de negócio ali que daí a gente vai servir de input, mas daí eh, Renan, Ronaldo, vocês conseguem então depois se alinhar aí para montar alguma

**Renan Santos:** Pô,

**Tatiana Nogueira:** coisa?

**Renan Santos:** dá para é, dá para tentar.

**Ronaldo Dias:** Так.

**Renan Santos:** Eu acho que como tem ainda questão manhã do PL que tomar um bom tempo ali, a reunião na sexta, não sei se vai dar tempo de escutar algo pronto para lá,

  
  

### 00:38:20

  

**Tatiana Nogueira:** Deixa no Tá bom.

**Renan Santos:** tá? Eh,

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** Deixa para outra semana,

**Renan Santos:** mas eu é,

**Tatiana Nogueira:** então a outra sexta,

**Renan Santos:** eu deixaria para outra até por conta disso, tá?

**Tatiana Nogueira:** tá

**Renan Santos:** Porque a gente tá eh tá se adiantando com algumas coisas assim,

**Tatiana Nogueira:** bom?

**Renan Santos:** sabe? Tá querendo mostrar para negócio um negócio que a gente ainda não refinou. A gente tá olhando primeiro paraa parte de tarefas manuais, mas tem outras coisas. E igual o Renato falou, o core do que que é o refluxo na esteira já tá desenhado lá naquela doc que o que o Aurélio tem.

**Tatiana Nogueira:** É, mas é tipo um para um,

**Renan Santos:** Eh,

**Tatiana Nogueira:** né?

**Renan Santos:** é, não sei. Ela ela é mais completa e depende muito o nível. Por isso que por isso que eu falei, para mim depende muito quem quem quer saber e o que quer saber,

**Tatiana Nogueira:** Não,

**Gustavo Bertolino:** Eh,

**Renan Santos:** sabe? para poder

**Gustavo Bertolino:** por que um Figma não responde eles do ponto de vista de fluxo? Porque um Figma já mostra para eles como que vai ser a experiência que a gente tá projetando aqui

  
  

### 00:38:56

  

**Renan Santos:** apresentar.

**Gustavo Bertolino:** em termos

**Tatiana Nogueira:** mas eles querem entender o orquestrador, como o orquestrador vai agir a isso, entendeu? Reagir,

**Marcelo Rodrigues (Marcelinho):** É, é, é, é que eu acho que a principal dúvida deles é assim,

**Tatiana Nogueira:** sei lá.

**Gustavo Bertolino:** de

**Marcelo Rodrigues (Marcelinho):** o orquestador consegue fazer e assim o ponto porque aí acho que por causa desse envolvimento mais técnico do Temple, o Temple é um código.

**Tatiana Nogueira:** Угу.

**Marcelo Rodrigues (Marcelinho):** Ponto que você consegue fazer com código tudo. Então dá. Agora a questão é qual que é o deve experience disso de manutenção aí? É outros clientes, entendeu? Esse a gente tem que entrar no refinamento para ver como que a gente resolve. Eh, mas dá para fazer? Dá. Então, se o o receio, a limitação de como fazer, dá para fazer. Tudo dá para fazer um código. É o quanto que você vai despender tempo nisso.

**Tatiana Nogueira:** Boa. Depois a gente se organiza então com calma paraa semana que vem,

  
  

### 00:39:46

  

**Marcelo Rodrigues (Marcelinho):** Eh,

**Tatiana Nogueira:** Renan Ronaldo. E aí é legal compartilhar com o grupo aqui pra gente fechar a ideia final.

**Marcelo Rodrigues (Marcelinho):** isso porque assim, é diferente da da ferramenta que a gente tinha. Cabunda, por exemplo, lá ela tem limitações, não dá para fazer porque ela é diagramada, realmente tem limitações. Agora código não tem limitações, tá? É só esse adendo.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** a gente não tem limitação com a ferramenta, tá?

**Renan Santos:** mas eu eh eu concordo que talvez a gente falta talvez um desenho mais eh fácil de entender assim de orquestração como que ela tá desenhada,

**Marcelo Rodrigues (Marcelinho):** É

**Renan Santos:** porque é é difícil de desenhar de simples, né? ela tem regras complexas mesmo. Então,

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** talvez isso que que seja apresentável ali. Mas eu falei, que eu falei, depende muito do nível de detalhe que a gente quer mostrar,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** se vai ter exemplo, não vai ter exemplo. Eh, mas eu eu entendo o ponto deles lá de focar tanto em refluxo, só que a gente não chegou lá ainda, né?

  
  

### 00:40:37

  

**Renan Santos:** A gente vai ter o primeiro momento agora de refluxo aí para em relação à decisões assistidas e

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** ali já dá para montar um fluxo. A gente já sabe mais ou menos o o fluxo que vai ter, tá?

**Marcelo Rodrigues (Marcelinho):** Beleza. Bom, aí então da da parte assim do do orquestrador que a gente vai ter que entrar, então aqui eh depois compartilhei esse documento, né? Eh, aqui já tá tá dando aquela introdução de novo, né, da como que funciona. Eh, bom, vamos avançar aqui já. Eh, bom, aqui a gente já falou um pouco também dessa estrutura da API, mas vou entrar um pouco mais no detalhe. Eh, a gente tem, deixa eu descer um pouquinho aqui que acho que fica mais claro, ó. O fluxo de dados é esse. Então, primeiro ponto, o orquestrador vai lá e cria step de backofice. Ela quando cria a step de backofice, a própria LAN Application vai lá e a quando quando tá esse status de backoffice pending, a própria L application vai lá e cria esse evento de análises, essa entidade de análise, ela já insere, isso já tá em prod de hoje, tá?

  
  

### 00:41:48

  

**Marcelo Rodrigues (Marcelinho):** Então você criou um step lá que ele é classificado como backoffice, a Lua application vai cria já a entidade de análise. com isso, eh, e fica disponível lá pro pro agente ou tripulante lá através do backofice vê essa, essa opção de análise aí, né? E aí ela fica associada a esse step. Então, lá na entidade de análise, né, que a gente viu no backoffice, ela fica associada a esse step. Então, a gente analisa e decide lá. Então, ele aprova aquilo que a gente falou, né? prove, quando aprova o step fica approved. E aqui eu coloquei como nenhum motivo selecionado, mas é do ponto de vista do orquestrador, tá? Pode ser que tenha no futuro isso. Eh, mas a princípio a gente vai ignorar esse reason edit. Então, a gente vai olhar o step approved. Então, a primeira reação é essa. Quando a pessoa prova lá na tela, ele vai registrar o step approved e isso já é suficiente pro questador falar: "Não, beleza, tá provado, continua no fluxo".

  
  

### 00:42:46

  

**Marcelo Rodrigues (Marcelinho):** Agora, se rolar uma uma reprovação ou penciamento, aí lá dentro tem envolve o envolvimento daquela nova entidade que a gente tava falando até agora da análise de reason. E aí dentro dela vai ter a apontando, né, lá dentro do dentro da análisis, aponta para análisis reason e a análise reason, que é o cadastro global, ela tem o resolution type dentro dela, que é isso que vem indicar pro orquestrador para onde seguir. se ele descarta, se ele abre alguma tesque para uma umenciamento interno, ou seja, algum analista de backoffice vai lá resolver isso daí, vai entrar em contato com o cliente ou o próprio cliente consegue no autoserviço. Aí, eh, depois o sistema defice conclui essa parte toda, nesse cadastro que a gente falou aqui, né? Ele faz o cadastro ali persiste na entidade de análise e também vai lá e cria eh aliás ele completa na nessa entidade de análise, ele dá um um status lá de complete nela. A lo application automaticamente cria de volta pro step que já tá relacionado, ela vai lá e dá um complete no step. Então a própria L application já faz isso hoje também. Se você completou análises lá, ele vê quem que tá relacionado, qual o step relacionado, ele vai lá e completa o step relacionado e aí ele só replica o status que foi dado para análises.

  
  

### 00:44:05

  

**Marcelo Rodrigues (Marcelinho):** Lembrando que o status que a gente dá para análises é approved ou rejected só, é aquele mais superficial, tá? Pode

**Gustavo Bertolino:** Ô Marcelinho,

**Marcelo Rodrigues (Marcelinho):** falar.

**Gustavo Bertolino:** essa parte de concluir a atividade, ela já vai ser feita no approved ou rejected, tá? Não vai ter um uma ação lá no backoffice do cara apertar um outro botão de concluir a atividade, tá? no próprio aprovar ou reprovar, ele já vai persistir no subcurso os status ali,

**Marcelo Rodrigues (Marcelinho):** Isso. Ah, sim. Não é isso. É,

**Gustavo Bertolino:** tá?

**Marcelo Rodrigues (Marcelinho):** é que quis dizer isso. É tipo a entidade, né? Ela vai ser persistida já nesse momento na interface. Isso. Boa. Isso aí. E aí então aprovei approved, rejeitou, penciou, fica rejected. E aí com o reason de apontando pro motivo lá se realmente é uma rejeição, se é um pendenciamento. Aí o orquestrador vai reagir a isso, ele vai colocar, ele vai passar, repassar basicamente pro workflow, tá?

  
  

### 00:45:01

  

**Marcelo Rodrigues (Marcelinho):** Então ele não tem uma regra exatamente dentro do orquestrador assim que vai determinar. Isso vai ser repassado como se fosse um o sinal mesmo lá para dentro do orquestrador e o orquestrador vai conseguir, ele tem uma atividade que você consegue olhar no detalhe o que que é, mas tudo isso depende da modelagem, tá? Então todo o problema vai ser resolvido dentro da modelagem do produto. Então você tem uma flexibilidade total aqui para lhe dar como responder a esse tipo de coisa. Eh, bom, aí os enuns aqui só detalhando, né? Então aqui acho que a gente pode passar, né? Acho que já tá claro, né? Quando a descarte é para descartar o lead mesmo. Então o orquestrador vai descartar a LAP, vai chegar lá descarte na LAP. Eh, isso aqui, claro, dentro da modelagem, né, do produto pode variar para outro produto. Eh, internal, se ele for internal, ele o o ele vai saber qual step de resolução vai ser o adequado para aquele momento que ele tá. e resolução do cliente, ele também vai ver lá eh como que pendencia ali para já abrir pro cliente.

  
  

### 00:46:05

  

**Marcelo Rodrigues (Marcelinho):** Então, é assim que ele vai tomar a decisão lá dentro, tá? Aqui tem só uma lista aqui de responsabilidade, né, para deixar claro o que cada um faz, né? Então, é basicamente o que a gente já falou eh na parte de events, a gente aí a gente começa já entrar na solução, né? O que que de fato a gente precisa mexer? Então aqui dentro a gente vai precisar mexer eh na parte de L application não precisa mexer, isso aqui já funciona, tá? Ele já tá publicando lá dentro. A parte de events a gente vai precisar mexer para colocar esses o valor ali do do reference source, tá? Tá nessa nesse conjunto de atividades aqui, porque a gente vai começar a ler, a gente sempre lê já hoje do step created, tá? orquestrador sempre é movido a evento que vem do step created. Eh, aqui no sistema de backoffice a gente vai ter que só criar eh a consulta ali na fazer uma adaptação na consulta pra gente saber eh já saber ali o através do

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** Reason ID pra gente não precisar fazer duas consultas em dois end points diferentes.

  
  

### 00:47:13

  

**Marcelo Rodrigues (Marcelinho):** A gente mais para frente o detalhe aqui, mas a gente já coloca o includes, ele já resolve de uma maneira mais simples, tá? e do orquestrador, eh, a gente vai continuar consumindo, que a gente já faz hoje isso no orquestrador, mas dali dentro daquele cor do orquestrador, a gente vai ter que só incluir esse análises ID para ser repassado para dentro da engine, tá? Eh, e aí a gente vai eh através desse step info ali, é uma pequena refatoração que a gente tem que fazer ali para passar essa informação lá para dentro. Eh, a gente vai ter que criar também uma atividade aqui dentro do orquestrador,

**Renan Santos:** Eu

**Marcelo Rodrigues (Marcelinho):** uma activity do orquestrador para conseguir fazer aquela busca do detalhamento, né? Porque nesse primeiro ponto a gente só tem uma análise ID. Através do análise ID eu consigo buscar todos os detalhes lá dentro, tá? Pode falar.

**Renan Santos:** tinha levantado uma dúvida aqui, sei que você explicou agora, até responde lá parcialmente, mas eu queria confirmar se se é isso. A tarefa ela tem uma associação direta com a step de backofice então step de backofice é criado.

  
  

### 00:48:19

  

**Renan Santos:** Eu crio uma tarefa e fica anotado ali tarefa de backoffice lá com o nome dela de backoffice.

**Marcelo Rodrigues (Marcelinho):** Iso.

**Renan Santos:** Mas como é que você amarra a tarefa original lá do customer? Só pelo padrão de nome da step ali que a gente tá usando underline customer, underline backoffice e tudo mais. Eh, ou você teria que pegar esse análises ID, porque o, eu até tinha perguntado de um outro exemplo que tava na na DOC antes lá, né, que tava, sei lá, tava com nome diferente do que o nome da Tesc. Então, a Tesque é pegando exemplo da de p\*\*\*, tinha acabado de abrir o link aqui, apaguei. Pera aí, deixa aí. a gente tem a identity document upload, por exemplo, eh,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** enquanto que eu tô falando errado aqui do Ah, é que o exemplo tava dentro do document, né? Mas enfim, o eu vi que a gente tá aqui com as tesques de backoffice, vai ser vehicion collecting customer, vehicle inspection análisis backofice. Você vai guardar ali só esse vehicle inspection e o restante do prefixo você vai sempre usar o mesmo, vai ser padronizado. É assim que a gente associa a o refluxo com a tarefa do customer ou tem que ter alguma lógica a mais aí?

  
  

### 00:49:28

  

**Marcelo Rodrigues (Marcelinho):** Não é assim, ó. Todo o step, o step é padronizado, ele é de forma global e ele fica fixo dentro da L application. Então, dentro da L application, a gente tem um enum determina qual step execution type. Então aqui, ó, os que são backoffice, ó, são esses daqui, ó. Então, independente do nome, do formato do nome, a gente, é claro, a gente padronizou o nome agora, né? Mas a gente consegue marcar como backoffice uma tarefa que não esteja com esse nome específico, tá? Então,

**Renan Santos:** Так.

**Marcelo Rodrigues (Marcelinho):** é obrigatório a gente ter essa evolução de enum aqui dentro, tá? Hoje, na verdade, a gente já travou, tá? A L application, ela deixou de ser step string, solta, você põe o que quer, ela já faz essa validação, então você tem que colocar de acordo com o step que tá aqui cadastrado, tá?

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** Isso pro nosso produto de

**Renan Santos:** Mas vamos olhando aí então para dar um exemplo mais claro ali.

**Marcelo Rodrigues (Marcelinho):** auto.

**Renan Santos:** Acho que você respondeu, mas outra coisa, não é bem o que eu tava perguntando ali.

  
  

### 00:50:23

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Eh, eu tenho ali uma step que é do customer que vai ser deixa ver uma que já existe aí. Eh,

**Marcelo Rodrigues (Marcelinho):** de backoffice. Ah, você fala dessa daqui do customer V com Spect.

**Renan Santos:** pode ser inspection. Então, é, o customer foi lá e concluiu, concluiu essa essa de customer. Eh,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** o orquestrador sabe que quando uma tarefa de customer for completa, você vai criar uma de backups.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Ele sabe como.

**Marcelo Rodrigues (Marcelinho):** Isso é desenhado no ele é desenhado de forma explícita mesmo.

**Renan Santos:** Ah, boa. Isso que eu ia perguntar.

**Marcelo Rodrigues (Marcelinho):** Se você olhar dentro do estrador, ele vai ter o código. Primeiro faça isso, depois faça

**Renan Santos:** Então, sempre que eu tiver veio com inspection collecting customer,

**Marcelo Rodrigues (Marcelinho):** aquilo.

**Gustavo Bertolino:** É.

**Renan Santos:** ele sabe que ele tem que fazer especificamente veio com inspection análisis backoffice, sempre tem que criar, tá fixado pelo nome. É, e o contrário também, quando tiver lá, tipo, backofice foi marcado como rejected, aí vai pro orquestrador, ele também vai ter que tá fixado lá, tipo, ó, se backfice vier rejected, você vai voltar a tarefa velha inspectioning customer para pen.

  
  

### 00:51:22

  

**Renan Santos:** Tipo isso fixo.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Renan Santos:** Ah, boa. Então era essa que era a minha dúvida, se se era se essa regra ficaria fixa lá no no orquestrador ou se dependeria dessas comunicações que a gente tá fazendo. M.

**Gustavo Bertolino:** É uma coisa que é interessante,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Gustavo Bertolino:** a a gente também tem no radar é como que o backoffice tem e tá preparado para o front, né, para olhar esses nomes, tá? Porque lá ele olha, por exemplo, um enum chamado veículo inspection. Então talvez se a gente for seguir nessa linha de a o nome do step vai ser o nome da tarefa ali de backoffice para vistoria, por exemplo. Tem que fazer uma adaptação lá no backoffice para ele entender que isso é uma tarefa de de inspection, né? Porque atualmente tá com esse enum apenas, tipo, então só se vier com enum veículo inspection que ele vai de fato ler aquilo e listar na listagem lá de

**Mateus Alcova:** Eu mesmo coloquei o incoming

**Gustavo Bertolino:** atividades.

**Mateus Alcova:** proof ali, que é a tab nova de residência,

**Renan Santos:** Mas, mas tá certo, cara,

**Gustavo Bertolino:** É.

**Renan Santos:** porque aqui a gente tá falando de step.

  
  

### 00:52:25

  

**Mateus Alcova:** é o residence proof. Foi bom. Yeah.

**Renan Santos:** É, aqui a gente tá falando de step lá, o tarefador, né? O o que a tarefa tem que ter em relação é com aquele enum dos motivos de pendência que é o residence proof e cproof, o nome que tiver lá, Guaranter, porque tava lá no apamento queado fez. O restante do nome da step aqui não faz diferença procops. Ele só precisa saber o escopo da tarefa dele lá, não a step relacionada para aquela tarefa. Essa step é contexto fora da tarefa dele. Então não teria essa esse problema lá, tá? Pro backoffice. O front sim, o front tem que conhecer a step real dele. Front lá pro cliente de o step nel name e o front, por exemplo, não conhece a tarefa. São escopes separados.

**Marcelo Rodrigues (Marcelinho):** É só para ilustrar assim a modelagem, tá? Ó, isso aqui é um exemplo de modelagem do orquestrador, ó. Crie o step pendente,

**Renan Santos:** Ja.

**Marcelo Rodrigues (Marcelinho):** aguarde o step document validation virar, tá vendo? E dessa forma aqui você consegue fazer isso em tradues, por exemplo, ó.

  
  

### 00:53:21

  

**Marcelo Rodrigues (Marcelinho):** Primeiro faz aqui, ó, abre em paralelo isso aqui e roda e você consegue cadenciando. Por isso que eu falo que, na verdade, do ponto de vista de modelagem, dá para você fazer qualquer eh configuração. O ponto que eu falei de Dev experience é o quê? no futuro pode ser que a gente encontre muito claros e aí através desses padrões a gente faz algum facilitador de experience para evitar essa repetição. Mas aqui nem no código, não adianta a gente fazer algo assim, ah, eu acho que vai ser dessa maneira, sendo que a gente não tem nem a diferença entre A e B para testar e otimizar. Primeiro a gente faz do jeito que a gente entende aqui como dá e do jeito mais simples. Depois a gente evolui para fazer uma coisa melhor, com dev experience melhorado, sabe?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Gustavo Bertolino:** minha minha dúvida foi só tipo como que vai ser o nome da tarefa que vai ser criada a partir desse step aí. Essa é a dúvida, porque lá no backoffice ele tá mapeando com os enumuns, tipo, específicos dele.

**Marcelo Rodrigues (Marcelinho):** sim.

**Gustavo Bertolino:** Aí a gente vai ter que adaptar se não for o mesmo nome, entendeu?

  
  

### 00:54:19

  

**Gustavo Bertolino:** tarefa versus o que backoffice está

**Marcelo Rodrigues (Marcelinho):** Ah, desculpa é que eu cruzei os assuntos. Eu tava falando daquele primeiro assunto mesmo que a gente tava falando da questão do de complexidade,

**Gustavo Bertolino:** mapeando.

**Marcelo Rodrigues (Marcelinho):** como que fica no orquestrador e tudo mais. tava lincando com aquele lá, na

**Renato Filippelli:** Ô Gu, quem responde sua pergunta é o Cloud no código. Hoje já tá assim.

**Marcelo Rodrigues (Marcelinho):** verdade.

**Renato Filippelli:** Sinceramente não sei. Tem que ver no código como que tá associação

**Gustavo Bertolino:** É, no código ele tá olhando o nome da tarefa, tá? Não tá olhando,

**Renato Filippelli:** SLP.

**Gustavo Bertolino:** eh, tá olhando o campo, acho que esqueci o nome lá de o na raiz da do sobre recurso análises mesmo. Ele olha esse campo e vê se é um nome, se se o nome for inspection,

**Marcelo Rodrigues (Marcelinho):** Item type.

**Gustavo Bertolino:** ele vai listar lá nas tarefas.

**Marcelo Rodrigues (Marcelinho):** Esse item

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** type

**Gustavo Bertolino:** não é dentro de item type, é na raiz do análisis mesmo.

**Renan Santos:** É,

  
  

### 00:55:10

  

**Renato Filippelli:** É que

**Gustavo Bertolino:** Deixa eu pegar aqui context.

**Marcelo Rodrigues (Marcelinho):** raiz da lá.

**Renan Santos:** na minha cabeça o a gente teria que ter um nome da tarefa,

**Renato Filippelli:** assim,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** context o nome,

**Renan Santos:** né?

**Gustavo Bertolino:** tá? Esse é o

**Marcelo Rodrigues (Marcelinho):** complic.

**Renato Filippelli:** então context ele queria a partir da onde?

**Gustavo Bertolino:** campo.

**Marcelo Rodrigues (Marcelinho):** O contex é o nome do step.

**Renato Filippelli:** Não, perfeito. Então é o nome do step,

**Marcelo Rodrigues (Marcelinho):** Isso. A lápis

**Renan Santos:** Mas então é diferente,

**Renato Filippelli:** então vai ir como hoje já vai ir como como

**Marcelo Rodrigues (Marcelinho):** cria

**Renan Santos:** então,

**Gustavo Bertolino:** Então, mas

**Renan Santos:** mas é diferente do que a gente falou, né?

**Renato Filippelli:** backoffice.

**Renan Santos:** O que o Gustavo tá trazendo é que o nome da step é aquele que a gente falou completo lá,

**Marcelo Rodrigues (Marcelinho):** vem isso aqui,

**Gustavo Bertolino:** no

**Marcelo Rodrigues (Marcelinho):** ó.

**Renan Santos:** veicionálises backofice.

**Marcelo Rodrigues (Marcelinho):** Esse aqui.

**Renan Santos:** Esse nome não é o nome da tarefa.

  
  

### 00:55:41

  

**Renan Santos:** O nome da tarefa é só V inspection,

**Renato Filippelli:** Não

**Renan Santos:** por exemplo.

**Marcelo Rodrigues (Marcelinho):** Então, a gente tem que corrigir porque senão não vai funcionar mesmo.

**Gustavo Bertolino:** é exato. É esse o ponto que eu tô levantando lá no backoffice.

**Marcelo Rodrigues (Marcelinho):** É isso aí.

**Gustavo Bertolino:** Ele tá,

**Renato Filippelli:** sei.

**Gustavo Bertolino:** ele tá olhando para veícul, para esse nome que vem lá em análises como context,

**Marcelo Rodrigues (Marcelinho):** de

**Gustavo Bertolino:** o campo na raiz mesmo de análises, que é que é a tarefa que vai ser criada pelo step aí, entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso a gente tem que seguir a nomenclatura do da planilha.

**Renan Santos:** Mas aí tá, o nome da tarefa é o nome da da o nome da tarefa é o nome da step da tarefa sempre.

**Gustavo Bertolino:** É, é isso que eu quero entender.

**Marcelo Rodrigues (Marcelinho):** Isso é isso aí. O context é exatamente o nome da do step.

**Renan Santos:** О.

**Marcelo Rodrigues (Marcelinho):** Nesse ponto aqui que eu falei que a lo application é criada, ó. Opa, cadê o aqui embaixo, ó? Nesse momento aqui que a L application persiste, ela replica através do context.

  
  

### 00:56:31

  

**Marcelo Rodrigues (Marcelinho):** Então, ela pega o nome do step e coloca no context. Por isso que ela consegue fazer essa vinda para cá, criando, relacionando e depois completando de volta o step através do campo

**Gustavo Bertolino:** Tá? Então, se a gente for seguir isso,

**Marcelo Rodrigues (Marcelinho):** context.

**Gustavo Bertolino:** tem que ser o que tá no no na planilha e no e no backend. Tem que adaptar lá no backo

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** É, mas um ponto,

**Marcelo Rodrigues (Marcelinho):** Isso

**Renan Santos:** você tem um get É funcional desse já,

**Marcelo Rodrigues (Marcelinho):** aí.

**Renan Santos:** Marcelinho, pra gente ver ele só um dado real.

**Marcelo Rodrigues (Marcelinho):** Eu tenho que pegar aqui.

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** Eu não, eu tenho um antigo aqui, mas eu perdi o ID,

**Renan Santos:** não,

**Marcelo Rodrigues (Marcelinho):** mas eu eu posso fazer depois.

**Renan Santos:** de boa,

**Marcelo Rodrigues (Marcelinho):** Mas eu

**Renan Santos:** porque acho acho que isso vai afetar lá a lista de pendências também, tá? O enum lá da lista de pendências, Renato, vai ser vai ter que ser o nome da step,

**Marcelo Rodrigues (Marcelinho):** validez

**Renan Santos:** não aquele enum só como domínio igual falou ali,

  
  

### 00:57:15

  

**Gustavo Bertolino:** É.

**Renan Santos:** né? Porque senão o backofice vai ter que fazer um depara para cada uma das steps. Não faz

**Gustavo Bertolino:** é que é o category que ele colocou lá,

**Renan Santos:** sentido.

**Gustavo Bertolino:** né? Entendi isso.

**Renan Santos:** Isso.

**Gustavo Bertolino:** O catégor tem que ser o mesmo nome do do que foi criado por tarefa aí,

**Renan Santos:** Isso.

**Gustavo Bertolino:** né?

**Renan Santos:** É.

**Marcelo Rodrigues (Marcelinho):** a categoria é para aquele caso ali.

**Renato Filippelli:** Okay.

**Marcelo Rodrigues (Marcelinho):** É

**Gustavo Bertolino:** É por isso que eu eu acho que mais é mais interessante o a partir do step criar uma tarefa de com os mesmos

**Marcelo Rodrigues (Marcelinho):** assim.

**Gustavo Bertolino:** nomes que estão sendo utilizados lá no backoffice, tipo, ah, é uma é um step de backoffice de de inspeção veicular, crie uma tarefa com o context veicle

**Renan Santos:** Ah,

**Gustavo Bertolino:** inspection.

**Renan Santos:** eu evitaria o isso aí agora porque você vai ter um depara adicional. Você vai ter que fazer ficar fazendo depara para todo step, todo step de backoffice você vai ter que ter um depara pro nome dela sem o backofice no nome assim,

**Marcelo Rodrigues (Marcelinho):** Да.

  
  

### 00:58:05

  

**Renan Santos:** sabe? Eh,

**Gustavo Bertolino:** Hum.

**Renan Santos:** eu acho mais interessante manter o nome da Step mesmo, porque daí você não precisa ter um deparar novo.

**Gustavo Bertolino:** Hum.

**Renan Santos:** E teoricamente toda a tarefa, todo step backofice está relacionado a uma tarefa backofice, né? A princípio pode ser que mude no futuro,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** tá? Mas hoje pelo menos a modelagem diz

**Gustavo Bertolino:** É, então aí eu já ve já eu já previ uma tarefa para ajustar o backoffice lá,

**Renan Santos:** isso.

**Gustavo Bertolino:** tá? O a lista de NS lá.

**Marcelo Rodrigues (Marcelinho):** importante.

**Renan Santos:** Você acha que precisa mudar lá, Renato? ou tem outra forma ali de de

**Renato Filippelli:** Eu não entendi que que a gente decidiu.

**Renan Santos:** contorná? É, eu queria o exemplo para ficar para deixar mais claro,

**Renato Filippelli:** Vai usar o mesmo step,

**Renan Santos:** tá? Eh,

**Renato Filippelli:** vai ficar o mesmo step.

**Renan Santos:** mas ficar o mesmo nome do step,

**Renato Filippelli:** Aí precisa alterar

**Renan Santos:** porque o back,

**Marcelo Rodrigues (Marcelinho):** precisa ser. É, precisa ser,

  
  

### 00:58:51

  

**Renan Santos:** tá?

**Renato Filippelli:** lá.

**Marcelo Rodrigues (Marcelinho):** porque hoje

**Renan Santos:** Porque o backoffice ele ele vai gerar uma tarefa de acordo com análise dos itens dali. Então ele vai saber que a tarefa dele é tal coisa backoffice.

**Marcelo Rodrigues (Marcelinho):** é

**Renan Santos:** Quando ele for filtrar a lista de motivos, é esse nome que ele tem para passar lá como filtro. Ele não vai ter um nome só sem o backof no nome, sabe? Então teria que ser exatamente o nome da step lá na na no filtro de category lá de motivos.

**Renato Filippelli:** Boa.

**Renan Santos:** Acho que seria só a sua

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** alteração.

**Marcelo Rodrigues (Marcelinho):** Uhum. Aí fica tudo linkado automático

**Renan Santos:** E essa que você comentou, Gustavo,

**Marcelo Rodrigues (Marcelinho):** já.

**Renan Santos:** acho que tem que alterar no backofice, acho que vale já criar a tesque também ali pra gente não não esquecer ali, tá?

**Gustavo Bertolino:** Já tem criado,

**Renan Santos:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Gustavo Bertolino:** tá?

**Marcelo Rodrigues (Marcelinho):** Eh, bom, aí então vamos entrar aqui mais no detalhe ali do que a gente de como que seria a alteração, né? para ficar mais palpável aqui, eu vou passar rapidinho.

  
  

### 00:59:45

  

**Marcelo Rodrigues (Marcelinho):** Então, alteração no events, alteração no events é a gente incluir esse campo referência sort, tá? Que é justamente o ID lá, né, do análises, né, da análise feita, né, da na Low Application, né, isso precisa passar lá por dentro. Na L application, a gente vai precisar eh criar esse campo novo aqui, reference source, que é o que a gente recebe dali para poder passar paraa frente. No orquestrador a gente vai precisar fazer aquela pequena refatoração que eu falei, né? Então, a gente vai ter que colocar o resolution type, ó, criar esse num, tem todo exemplo aqui, tá? Eh, e basicamente trocar, porque hoje é uma chave simples, ó. Hoje é um mapa de chave e string, se eu não me engano, ou eh step type string, se eu não me engano. E a gente vai ter que mudar para ser uma um objeto agora, tá? Isso aqui não tem problema, não afeta as coisas anteriores, tá? Quando ele der o evento lá de replay, ele não vai bagunçar porque ele é isolado, tá? Porque muda a forma que como o evento de replay ele aciona só nossas interfaces, tá?

  
  

### 01:00:54

  

**Marcelo Rodrigues (Marcelinho):** E aí as nossas interfaces já vão construir esse objeto de outra maneira. Então ele não quebra, tá? Ele não mantém estado de objetos privados. Essa é a vantagem do temporal, tá? Ele só fica chamando nossos métodos até para recompor toda todo o objeto. Então não tem problema esse refractor, tá? Eh, aqui o step created que eu falei, ó, que a gente vai ter que adaptar, ó. Agora ele ao invés dele preencher a string que ele recebe, agora ele vai criar esse objeto mais completo, tá? Quando ele tiver o step created. Eh, que mais? Leitura de status aí, step, eh, enfim, é só refatorar todos esses pontos aqui onde é usado o step para ser objeto agora e deixar de ser string, tá? E aí lá depois na modelagem do produto, aqui eu não entrei no detalhe da modelagem do produto, tá? Eu acho que aqui eh vai depender mais ali do do desenvolvimento mesmo de testar, que tem muita relação com aquele dame que a gente tava falando, que aí é, mas já tem uma ideia de como fazer, tá?

  
  

### 01:01:52

  

**Marcelo Rodrigues (Marcelinho):** Eh, mas é testar se essa é uma maneira mais eficiente e tal. Enfim, depois a gente pode melhorar com o tempo. Eh, mas ele basicamente a gente vai ter que fazer esse handle. Aí a proposta inicial é isso, ó. A gente busca lá, ó, nas activities o step análisis, qual que é o detalhe da lo application e do análisis idou nesse campo aqui em cima do reference source.

**Renan Santos:** No.

**Marcelo Rodrigues (Marcelinho):** Lembrando que o reference source é o nome do análise ID lá, ele vai preencher o anális ID dentro. Então, pegou esse campo lá dentro e e faz essa consulta aqui, você consegue saber qual que é o resolution. E aí com esse resolution você consegue fazer as diferentes coisas. Ó, discard você pode lançar exception, o interno você pode fazer algum tratamento, abra tal step, o externo customer a gente pode fazer outro tratamento. Imagino que a princípio a gente só vai ter interno, não vai ter customer. Eh, enfim, aliás, o contrário, né? A gente só vai ter customer, não vai ter internal, né? Imagino que a gente não tem atendimento ainda, né, de coisa de cliente.

  
  

### 01:02:53

  

**Marcelo Rodrigues (Marcelinho):** Enfim, o interno pode ser até um discard nessa primeira versão, tá? Eh, e aqui a nova interface, tá? A gente vai também ter que alterar o Microsoft Tool Kit, porque hoje o tudo é usado pelo Microsoft Tolit. Como a gente criou aquele campo lá do Reason Detail que eu falei, a gente vai ter que criar lá dentro também, tá? O Microsoft Tool Kit. Aqui estão os detalhes do que a gente precisa mexer lá dentro, criar esses anunos novos, porque o analyze não tem hoje lá, então precisa cadastrar na live e também aproveitar já e colocar já essa informação nova, tá? Eh, trabalhando naquele formato do includes, ó, aqui já tem também a o formato do includes aqui, ó, a sugestão de como fazer também lá dentro, ó, no to kit, pra gente conseguir pedir esse includes aqui para ele já incluir naquele formato que a gente mostrou aqui em cima, ó. Porque a princípio esse reason ID ele vai estar com ID aqui. Você teria que buscar um segundo get lá para não para evitar isso. Se você coloca o includes, ele já colocaria o reason detail aqui dentro. Ó, essa a proposta lá.

  
  

### 01:03:55

  

**Marcelo Rodrigues (Marcelinho):** Pode falar.

**Renato Filippelli:** Cara, eh, em teoria esse análisis ele só vai ser usado

**Renan Santos:** M.

**Renato Filippelli:** pelo FF e pelo orchestrator, né? Assim, vale. A minha dúvida principal é, será que isso eh eu acho que é mais doloso incluir isso no

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** microservice que usar por fora, porque não é estendível a outras aplicações, sabe? Isso é tem contra que eu tô falando,

**Marcelo Rodrigues (Marcelinho):** Mas é que assim,

**Renato Filippelli:** né? Se a gente

**Marcelo Rodrigues (Marcelinho):** mas é que a gente tem uma DR, né? Toda integração deve ser pelo Microsoft Toolit. A gente já tem isso na

**Gustavo Bertolino:** Não,

**Renato Filippelli:** não

**Gustavo Bertolino:** mas quem vai quem vai usar primordialmente vai ser o backoffice,

**Marcelo Rodrigues (Marcelinho):** DR.

**Gustavo Bertolino:** né, que e o BFF que não utiliza esse esse essa abstração. Acho que esse é o ponto, né, ô Renato.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** Mas noastrador queador vai fazer um get lá noquestrador.

**Marcelo Rodrigues (Marcelinho):** mas o orquestrador é o orquestrador que vai fazer o get.

  
  

### 01:04:51

  

**Renato Filippelli:** é o orquestrador,

**Gustavo Bertolino:** Hum.

**Renato Filippelli:** mas assim,

**Marcelo Rodrigues (Marcelinho):** Isso não,

**Renato Filippelli:** só ele, né? Mas nenhuma aplicação poderia.

**Marcelo Rodrigues (Marcelinho):** mas o Long Application ele mesmo já tem. O L application também tem dentro dele até o Microsoft to

**Renato Filippelli:** Não, não, eu entendo. Eu acho que todas os as plataformas a gente tem que disponibilizar no microservice,

**Marcelo Rodrigues (Marcelinho):** kit.

**Renato Filippelli:** mas esse específico é uma função somente da Low Application e do BFF, sabe? Mas nenhum outro cliente Cotlin vai precisar precisaria usar isso.

**Renan Santos:** por

**Renato Filippelli:** Acho que essa é a minha provocação, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas eu não entendi tua proposta.

**Renan Santos:** hora.

**Marcelo Rodrigues (Marcelinho):** Seria a gente fazer por fora.

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** Como fazer por fora?

**Renato Filippelli:** eu não vejo motivo para fazer no microservice to kit colocar esse

**Gustavo Bertolino:** não ter essa tarefa de Microsoft de de Toolit.

**Renato Filippelli:** cara. Não, mas espera,

**Marcelo Rodrigues (Marcelinho):** Mas aí a gente vai jogar para dentro do

**Renato Filippelli:** não é a execução.

  
  

### 01:05:39

  

**Renato Filippelli:** Eh,

**Marcelo Rodrigues (Marcelinho):** orquestrador.

**Renato Filippelli:** a minha meu ponto de dúvida,

**Gustavo Bertolino:** Marcelin

**Renato Filippelli:** Marcelinha, se qual que é o ganho de colocar isso no microsservice do kit ou a nova estrutura de

**Marcelo Rodrigues (Marcelinho):** Você falou include, certo?

**Renato Filippelli:** análises?

**Marcelo Rodrigues (Marcelinho):** É porque o to kit sempre que você quiser consultar uma análise você vai precisar serializar ele aqui. Hoje ele não tem o tokit, ele desceraliza qualquer coisa da lo application, inclusive o análisis, né? O análisis ele é uma coisa do lado da L application. Ele referencia uma L application, mas ele é uma entidade raiz também, né?

**Renato Filippelli:** Perfeito. Eh, mas o Microservice veio para facilitar o uso das APIs das plataformas. pelos consumidores, que no caso são os backends a princípio, certo? Eh,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** aí que que eu vejo o análisis nenhum backend poderia saber dele. Não faz sentido nenhum backend saber sobre a entidade de análise, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas por

**Renato Filippelli:** a minha provocação,

**Marcelo Rodrigues (Marcelinho):** quê?

**Renato Filippelli:** porque não faz parte do escopo.

  
  

### 01:06:40

  

**Renato Filippelli:** Quem gerencia isso é só o

**Marcelo Rodrigues (Marcelinho):** Então, mas pode ter alguma consulta,

**Renan Santos:** Se a estrutura não fica,

**Marcelo Rodrigues (Marcelinho):** né? Porque não pode ter uma con Não,

**Renan Santos:** ela não fica no corpo da lica no corpo da lápizer um get na láp não teria acesso.

**Renato Filippelli:** arcrador.

**Marcelo Rodrigues (Marcelinho):** não.

**Gustavo Bertolino:** Não é um recurso de API separado,

**Marcelo Rodrigues (Marcelinho):** Isso é uma entidade do lado.

**Renan Santos:** Ela tá num conso separado,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** tá?

**Gustavo Bertolino:** inclusive ningém vai

**Renan Santos:** O ponto do Renato então é que se eu colocar no Microservice to kit, por exemplo, esse recurso e outras não,

**Gustavo Bertolino:** usar.

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** mas outras pessoas poderiam ter acesso e não deveria porque não faz sentido.

**Gustavo Bertolino:** poderiam ter acesso.

**Renan Santos:** Mas é uma dúvida mais de restrição,

**Renato Filippelli:** É,

**Gustavo Bertolino:** Ja.

**Renan Santos:** Renato, tipo,

**Renato Filippelli:** é,

**Renan Santos:** ah, talvez é melhor que não fique acessível para outras

**Renato Filippelli:** sim.

**Renan Santos:** pessoas.

**Renato Filippelli:** Ninguém pode usar isso no meu ponto de vista.

**Marcelo Rodrigues (Marcelinho):** Mas aí a gente joga então a complexidade para dentro do orquestrador para ele fazer o

  
  

### 01:07:22

  

**Renato Filippelli:** Eh, não, eh, tem pró e contras, né?

**Marcelo Rodrigues (Marcelinho):** get.

**Renato Filippelli:** Eh, acho que é esse motivo, mas

**Marcelo Rodrigues (Marcelinho):** É que aí ele fica sabendo esses detalhes da LP, n? Ele vai ter que fazer, a gente vai ter que fazer um serizador que hoje não existe dentro

**Renato Filippelli:** Eh

**Renan Santos:** O tu kit hoje, pergunta de Lego aqui, tá? O tu kit hoje que vocês estão falando, tipo, ao invés da o orquestrador ir lá e fazer um análisis group e

**Marcelo Rodrigues (Marcelinho):** do

**Renan Santos:** zero ponas de itens zero pon alguma coisa para ele saber o nome de cada um desses campos, o o teu kit faria isso de forma seralizada para ele já receber a informação que ele quer específica. É isso que ele faz ali no ou

**Marcelo Rodrigues (Marcelinho):** não, ele serializa pra gente.

**Renan Santos:** não?

**Marcelo Rodrigues (Marcelinho):** Aliás, LD serializa pra gente hoje. Como é que a gente tem que fazer? A gente tem que chamar, se a gente for fazer na mão, a gente tem que fazer um get e vai ter que chamar o Jackson para ler os Jon e transformar isso em objeto.

**Renan Santos:** Certo.

**Marcelo Rodrigues (Marcelinho):** Ele já faz esse trabalho pra gente e já tem todos os enuncios,

  
  

### 01:08:13

  

**Renan Santos:** Ah, só tá,

**Marcelo Rodrigues (Marcelinho):** todas as declarações de campos que são possíveis colocar lá dentro.

**Renan Santos:** ele descereializa e já deixa meio padorizado. Você precisa saber de campo ou menum. Você precisa ter as strings certas lá

**Marcelo Rodrigues (Marcelinho):** Isso. Todo o domínio de todas as respostas que vão ter,

**Renan Santos:** para

**Marcelo Rodrigues (Marcelinho):** as classes que materializam esse negócio, eles já ficam dentro do to kit

**Renan Santos:** é indo indo pelo caminho ali de padronização,

**Marcelo Rodrigues (Marcelinho):** hoje.

**Renan Santos:** eu concordo com tu kit, faz mais sentido. Eh, mas essa questão de acesso fica um pouco na dúvida da tá se como é que funciona. Tipo, se eu tiver um backend, por exemplo, eu tenho um backend, que é um backofice lá separado,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** é só backend analyed itens lá que eu tenho que uma só área de risco vai acessar, tá lá no meu front. Eh,

**Marcelo Rodrigues (Marcelinho):** isso.

**Renan Santos:** vamos dizer que o meu front passa para um backend porque tem regra de negócio ali. Esse backend teria que buscar os dados da LAP.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Aí nesse cenário, por ser algo restrito,

  
  

### 01:09:03

  

**Renato Filippelli:** Угу.

**Renan Santos:** ele não poderia usar o to kit e teria que fazer direto na lapid também.

**Marcelo Rodrigues (Marcelinho):** Então, mas é que meu ponto de vista é que acho que não faz sentido. Se a gente não pode usar o recurso, a gente tem que colocar um forbiden lá na IPI e não no tool kit. Acho que são coisas diferentes. Todo mundo pode acessar tudo. Agora o controle permissionamento, acho que tem que ficar na IPI. A IPI tem que falar assim: "Pera aí, você quem é você? Você é o orquestrador?" Eu autorizo. Ah, não, você é o internal clite de qualquer outro. Não, não autoriza.

**Renato Filippelli:** Acho que faz sentido.

**Marcelo Rodrigues (Marcelinho):** Imagino que tá tá no fundo,

**Gustavo Bertolino:** Mas acho que o relat

**Renato Filippelli:** É mais é mais nesse ponto mesmo, Marcelinho, porque hoje,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** por exemplo,

**Gustavo Bertolino:** M.

**Renato Filippelli:** a gente tem um contexto ali de migração de Person para V2, eh, que não tá no tool kit porque a gente não quer que ninguém use, mas isso não quer dizer que alguém pode chamar por fora.

  
  

### 01:09:57

  

**Marcelo Rodrigues (Marcelinho):** Então

**Renato Filippelli:** Mas a gente não colocou no to kit porque não faz sentido outros outras beus utilizarem.

**Marcelo Rodrigues (Marcelinho):** é,

**Renato Filippelli:** É esse meio que eu tô sentindo aqui.

**Marcelo Rodrigues (Marcelinho):** entendi.

**Thiago Kido:** Não, mas person o o end point de de migrate,

**Marcelo Rodrigues (Marcelinho):** M.

**Thiago Kido:** se você não tiver permissão de escrever dentro da aplicação de persons,

**Renato Filippelli:** Contras

**Thiago Kido:** ele ele bloqueia. É que a é que a a restrição tá em person, não tá ali na tipo no cong, entendeu?

**Renan Santos:** Mas aí acho que vai a definição, Renato, do que que o t\*\*

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** tem que resolver, cara. Se se a C a DR que o Marcelinho comentou é toda a integração entre back ends deveria usar a to kit, aí essa questão de segurança fica para igual a gente falou, né, para pros APIs ali controlarem cada uma. Eh, se tiver algum desvio lá de tipo, só precisa passar por outro kit se, sei lá, mais de um for usar, alguma coisa assim, aí é uma definição diferente. Acho que vai muito da definição de quando usar ou não to

**Renato Filippelli:** E eu não sei se a DR vai responder isso.

  
  

### 01:10:53

  

**Renan Santos:** kit.

**Renato Filippelli:** Talvez seja um novo um novo desdobramento.

**Marcelo Rodrigues (Marcelinho):** É um novo item, né? Sim,

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** eu acho que sim.

**Renan Santos:** É, eu eu eu tô falando só com base no que vocês trouxeram,

**Marcelo Rodrigues (Marcelinho):** deção

**Renan Santos:** tipo, nunca li a DR lá, tá? Mas imagino. Então, ela não detalhou isso. Vale o detalhe. É, cara, mas é normal. Eh, acho que vale levantar essa dúvida lá e isso.

**Gustavo Bertolino:** É, o ideal seria, como o Marcelinho falou,

**Marcelo Rodrigues (Marcelinho):** evolutivo.

**Gustavo Bertolino:** seria uma restrição do lado da PI, né? Porque ela, independente de qual caminho o cliente vai tomar um forbiding se ele não tiver autorização, né? Para esse para essa se o o objetivo é esse,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** né, de não não permitir

**Marcelo Rodrigues (Marcelinho):** É porque a a gente a gente tem até um outro problema.

**Gustavo Bertolino:** acesso.

**Marcelo Rodrigues (Marcelinho):** Se a gente não coloca isso daqui, dois backends, a gente sabe que vai ter.

  
  

### 01:11:41

  

**Marcelo Rodrigues (Marcelinho):** Tudo bem, o BFF ele não usa cotlin hoje, né?

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** Então realmente hoje a gente não tem esse problema, mas se a gente tiver alguma outra consulta aí vai ter que duplicar código. Mas é um bom ponto, é bem observado. A gente precisa levar isso na na DR lá, tá?

**Renan Santos:** Bom, então segue segue com teu kit,

**Marcelo Rodrigues (Marcelinho):** Enfim. Ah, boa. Uhum. Eh, aí no orquestrador a gente vai ter que mexer lá no Cafalistner também para repassar isso lá, ó. A gente vai ter que escutar o evento que a gente criou lá do reference source, puxar o reference source e mandar pra frente na mensagenzinha. A gente tem como se fosse um evento de domínio interno. A gente vai ter que mandar isso aqui pra frente, tá? ele é Nibble, então não tem problema com mensagens em voo também, tá? Eh, aí tem um item adicional, tá? Que é justamente eh a gente falou aqui de como usar no Microsoft to Kit, só que essa mesma alteração do Microsoft Stit a gente precisa fazer lá na IPI também, né?

  
  

### 01:12:44

  

**Marcelo Rodrigues (Marcelinho):** que o do essa alteração aqui do includes. Opa, tá aqui mais para baixo aqui. Essa do includes, ó, a gente precisa alterar a IPI lá de auto de LAN application para colocar essa funcionalidade do includes, que é esse aqui, ó, que a gente pede o includes para ele colocar aquele campo, tá? Então essa é uma atividade extra que não tá listada aqui, tá? Eu vou complementar aqui também. Mas no geral acho que é isso. A solução não toda

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** essa

**Gustavo Bertolino:** eu tenho uma dúvida sobre o resource lá, aquele campo que na verdade é o análisis aí de Marcelinho.

**Marcelo Rodrigues (Marcelinho):** análises

**Gustavo Bertolino:** É, se você lá no evento KFC,

**Marcelo Rodrigues (Marcelinho):** o

**Renan Santos:** Eu

**Gustavo Bertolino:** acho um dos primeiros itens aí você colocou research como sendo o análisis ID.

**Marcelo Rodrigues (Marcelinho):** sourcing.

**Renan Santos:** acho que era resurse alguma coisa com sece,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** mas era outra palavra antes. Reference

**Marcelo Rodrigues (Marcelinho):** é reference.

**Renan Santos:** C.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Isso, isso.

  
  

### 01:13:49

  

**Marcelo Rodrigues (Marcelinho):** Reference source.

**Gustavo Bertolino:** ele vai ser o o próprio análisis.

**Marcelo Rodrigues (Marcelinho):** Isso. Esse campo reference source, ele já existe hoje, tá? é que aqui não tá representado.

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** Eu vou incluir depois aqui também. Eh, aqui dentro, ó, ele tem reference source aqui, ó. É que eu não representei, eu coloquei só o ID, mas tem ID, reference source e análises groups. Esse reference source, opa, deixa eu ver. É, não é isso. O, pera aí, deixa eu só carregar aqui para não falar besteira.

**Gustavo Bertolino:** É porque esse isso que você tá mostrando aí é o quê? É o seria o análises, o análisis, né? O sobrecurso da da lapis, certo?

**Marcelo Rodrigues (Marcelinho):** Isso. Esse aqui é o da análise. Vamos pegar direto aqui na IPI porque senão vou falar besteira e vai confundir mais

**Gustavo Bertolino:** Porque existe o source lá que é um enum,

**Marcelo Rodrigues (Marcelinho):** ainda.

**Gustavo Bertolino:** tá?

  
  

### 01:14:43

  

**Gustavo Bertolino:** Mas esse reference source eu não achei

**Marcelo Rodrigues (Marcelinho):** Eh, deixa eu pegar aqui no application, não é o análisis.

**Gustavo Bertolino:** não.

**Marcelo Rodrigues (Marcelinho):** Nossa, a gente já explorou todo o tempo de todas as precisar aí à vontade. Ó, o campo análise ele tem aqui, ó. Ó, esse aqui é o context que a gente falou lá. Context, context resum. Isso aqui é o step. Context é o step, beleza? Né? Resolvido. Aí, análises groups,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** a gente tem, pera aí, deixa eu ver. Ah, código do step do evento de step,

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** reference source type status reference. Ah, tá. É porque no evento é que eu falei errado, não é o análisis em si, aquele ali é do step. Se você pegar aqui o domínio do step, hoje já existe esse campo reference source, ó. Ó aqui, ó. Reference source,

  
  

### 01:15:45

  

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** que é um ID, tipo um externo ID. é um ID que olha quem que gerou esse step. Então ele é o caminho reverso disso que a gente tava falando aqui em cima

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** do do análises ID ali que a gente coloca. Eh, aqui a gente coloca o análise ID, então análise ID que gerou esse essa alteração no step. Então, quando você completa, quando a Long Application, lá na Long Application, você vai lá e fala completa essa análise, approved na análise ou rejected com penciamento, ele vem aqui e preenche o reference source com o ID da análise,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** o análisis ID. É assim que a gente sabe através do step quem que mexeu naquele step. Ah, foi esse analis aqui que mexeu naquele step.

**Gustavo Bertolino:** Então é na ponta final, né? Concluiu a atividade ali, a análise vai ser sobre recurso, vai ser atualizado e isso vai eh atualizar o step nesse campo aí.

**Marcelo Rodrigues (Marcelinho):** Isso. Vou atualizar aqui nesse campo. Exatamente.

  
  

### 01:16:44

  

**Marcelo Rodrigues (Marcelinho):** É no domínio do step mesmo. E é esse campo reference source que a gente precisa incluir em alguns lugares que hoje não tem, apesar de já existir lá.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** que eu acho que lá lá no application ele não eh ué, ele não ser ali ou ele ixe, eu vou ter que revisar isso. Eu achava que ele já preenchia, ó, porque ele tá até aqui escrito reference source. Eu vou conferir isso se precisa de uma tesque a mais para preencher esse reference source,

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** tá?

**Renato Filippelli:** É, o comentou que isso já tava sendo feito, né?

**Marcelo Rodrigues (Marcelinho):** Ah, o ref já tá,

**Renato Filippelli:** De fato.

**Marcelo Rodrigues (Marcelinho):** não tá? Eh, eu não entendi porque aqui ele colocou no application como Ah,

**Renato Filippelli:** Sim.

**Marcelo Rodrigues (Marcelinho):** tá. É que isso é dentro do Acho que isso aqui dentro do domínio do orquestrador.

**Renato Filippelli:** Do orquestrador, né?

**Marcelo Rodrigues (Marcelinho):** Talvez ele deve ter misturado. Eu vou só rever isso aqui. Fou meio confuso mesmo, mas em teoria o reference source já existe, ele é nun

  
  

### 01:17:38

  

**Renato Filippelli:** já existe, já tá em outras BUUS.

**Marcelo Rodrigues (Marcelinho):** mesmo.

**Renato Filippelli:** E o orá comentou que o análisis já gera um step com reflex do análisis quando ele aprova o rejeito.

**Marcelo Rodrigues (Marcelinho):** Vou analisar. Então beleza.

**Renato Filippelli:** Só só precisa dar uma confirmada nesse último que eu falei,

**Marcelo Rodrigues (Marcelinho):** Só

**Renato Filippelli:** mas o referenci já existe.

**Gustavo Bertolino:** já existe no

**Marcelo Rodrigues (Marcelinho):** que isso no step e já já tá preenchido.

**Gustavo Bertolino:** step.

**Renato Filippelli:** Isso.

**Marcelo Rodrigues (Marcelinho):** Hoje já tá funcionando esse negócio na você completa lá, ele já volta ele e já grava, tá?

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Já funciona.

**Gustavo Bertolino:** Então, completa uma análise, uma tarefa,

**Marcelo Rodrigues (Marcelinho):** Ótimo.

**Gustavo Bertolino:** ele já preenche o step com esse ID da

**Marcelo Rodrigues (Marcelinho):** Isso hoje ele já faz.

**Gustavo Bertolino:** análise.

**Marcelo Rodrigues (Marcelinho):** estão tanto a ida quanto a volta. Ele gera através do step, ele gera o análisis referenciando ali,

**Gustavo Bertolino:** Hum,

**Marcelo Rodrigues (Marcelinho):** quanto na volta ele também referencia da onde veio, qual análise

**Gustavo Bertolino:** legal.

  
  

### 01:18:24

  

**Marcelo Rodrigues (Marcelinho):** veio. É, não é complexo, mas é cheio de detalhezinho, né? Mas acho que é isso.

**Gustavo Bertolino:** Aí tem uma alguma quebra de tare Opa,

**Renato Filippelli:** Será que o Cláudio não desviar o

**Gustavo Bertolino:** desculpa, Renato, perdão. Eh, tem alguma quebra de tarefas já quanto a isso,

**Renato Filippelli:** continua?

**Gustavo Bertolino:** Marcelinho? Ou ainda precisa fazer essa

**Marcelo Rodrigues (Marcelinho):** Não, ainda preciso fazer essa quebra,

**Gustavo Bertolino:** quebra?

**Marcelo Rodrigues (Marcelinho):** mas eu já tenho o documento. Na verdade, esse documento aqui, ele é só um macro, né?

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Ele tem um documento detalhado inclusive de querer só mandar pro Cloud, tipo, ele tem quebras aí, acho que até o ponto do Renato que ele falar, né? Ah, que não dá para mudar pro Cláudio, ele consegue fazer porque a gente tem um outro documento mais completo com todos os detalhes técnicos, inclusive uma pegada TDD, assim, é muito detalhada assim.

**Gustavo Bertolino:** É, você mostrou para mim no nosso one lá, né, que ele já tinha o brainstorm,

**Marcelo Rodrigues (Marcelinho):** Isso,

  
  

### 01:19:17

  

**Gustavo Bertolino:** depois logo em seguida ele já fez uma uma quebra, né, inclusive orientado a TDD,

**Marcelo Rodrigues (Marcelinho):** exatamente,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** exatamente. Tem tem essas quebras aí, eh,

**Gustavo Bertolino:** Beleza,

**Marcelo Rodrigues (Marcelinho):** que é

**Gustavo Bertolino:** mas aí vale a pena rodar isso e já deixar uma quebra,

**Marcelo Rodrigues (Marcelinho):** o

**Gustavo Bertolino:** uma um uma primeira quebra de tarefas já

**Marcelo Rodrigues (Marcelinho):** Dá sim.

**Gustavo Bertolino:** pronta.

**Marcelo Rodrigues (Marcelinho):** É que a gente só precisava ver isso. Daí eu não confio muito nessas quebras. Da última vez que eu vi as quebras, eu ficou meio esquisito, sabe? Ele não conseguiu reconhecer bem as dependências,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** mas dá para fazer sim essa quebra. É porque questão de tempo mesmo que eu tô dividido com aquele projeto, aquele dan lá também. Mas ó, só ilustrando, ó, a gente já tem, ó, tesque um, ele já tem uma proposta até de tesque, na verdade,

**Gustavo Bertolino:** Não.

**Marcelo Rodrigues (Marcelinho):** já tem uma proposta de quebra, ó, tesque um, isso aqui, ó, e ele vai falando, ó, você roda isso aqui e roda o teste, esperado um feio, aí depois você vai lá e cria isso aqui.

  
  

### 01:20:05

  

**Marcelo Rodrigues (Marcelinho):** Então, já tá falando passo a passo com TDD, como criar. É bem interessante, né, isso do brainstorm do do da skill lá do Super Power,

**Gustavo Bertolino:** Super

**Marcelo Rodrigues (Marcelinho):** né? Ó,

**Gustavo Bertolino:** power.

**Marcelo Rodrigues (Marcelinho):** tesque dois, ó. Enriqueceu o DTO. Então ele já tá, falando. É que eu não parei para revisar isso aqui. Por isso que eu não mostrei aqui, que eu preciso olhar mais o detalhe ali, que ele ele tava editando, mas eu preciso ver se ele me deixou escapar algum de detalhe ali, alguma coisa errada.

**Gustavo Bertolino:** Beleza.

**Renato Filippelli:** Acho que em uma hora já tava as terras abertas,

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** É que assim, não é legal a gente fazer a tesque por si só porque a gente vai ter que testar e aí não vai ter braço para testar, vai ter interrupções, tudo mais. Então é legal dividir com o time, né? E até para contexto também,

**Renato Filippelli:** Yeah.

**Marcelo Rodrigues (Marcelinho):** né? Pois é, a gente precisa evoluir essas coisas aí, cara. E o outro tor tá apanhando com o meu sandbox aqui. Ele tá bloqueando muita coisa. Não sei se para você está assim. Ele não consegue abrir PR, cara. Ele fala: "Ó, não consigo abrir PR. Eu tenho que chegar aqui, só dar um comando do disable do Sandbox para abrir PR e abre ligo de volta".

**Renato Filippelli:** Não tô não.

**Marcelo Rodrigues (Marcelinho):** Enfim,

**Renato Filippelli:** Fechou.

**Marcelo Rodrigues (Marcelinho):** um problema aqui tem que configurar. Beleza, acho que é só isso aí.

**Renato Filippelli:** Eu tô indo para outra.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.

**Mateus Alcova:** Fechou.

**Ronaldo Dias:** Tô na mesma,

**Mateus Alcova:** Valeu, galera.

**Ronaldo Dias:** gente.

**Gustavo Bertolino:** Valeu,

**Ronaldo Dias:** Fou,

**Mateus Alcova:** Abraço.

**Marcelo Rodrigues (Marcelinho):** Valeu, até mais.

  
  

### A transcrição foi encerrada após 01:21:37

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr