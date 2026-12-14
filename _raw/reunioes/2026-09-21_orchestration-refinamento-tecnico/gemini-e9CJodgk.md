# **ð Observações**  

 set. 21, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA5MjFUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?usp=drive_web&tab=t.d9nsux8nqxuc) 

  
  

### **Resumo**

Apresentação da inteligência artificial com testes de usabilidade e alinhamento do chat.  
  
**Estratégia do Chat**  
Definição do botão no cabeçalho com visibilidade temporária de 5 segundos. Ajuste das réguas de comunicação para priorizar o autoserviço.  
  
**Solução de Descarte**  
Implementação provisória de lista fixa no código do backoffice para motivos de descarte. Planejamento futuro de migração para o orquestrador.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Arquitetura para registro de motivos de descarte** A definição da estrutura técnica para o registro de motivos de descarte de propostas foi debatida entre uma solução paliativa com categorias personalizadas ou o uso completo do modelo de análises, ficando pendente de consenso definitivo.

  

## **Alinhada**

  - **Padrão de exibição e posicionamento do botão de chat** O botão de chat será posicionado no header e configurado para exibir o texto de suporte por cinco segundos antes de colapsar para o ícone do WhatsApp.
  - **Adoção de solução paliativa para motivos** O grupo alinhou adotar uma solução paliativa fixando a lista de títulos e descrições de motivos de descarte diretamente no código do backoffice.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Revisar Jira: Revisar o épico no Jira criado para o novo botão de chat.
  - \[Tatiana Nogueira\] Compartilhar protótipo: Compartilhar o protótipo do botão com Lucas Esperanzini para obter feedback.
  - \[Raul Sobota\] Validar estratégia: Validar a estratégia de ênfase do botão com stakeholders como Lucas e Gabi.
  - \[Mateus Alcova\] Configurar métricas: Configurar eventos de rastreamento no Mixpanel para metrificar cliques no novo componente.
  - \[Raul Sobota\] Validar Header: Validar com Lucas e Pilha a configuracao do header e avisar o grupo sobre a decisao.
  - \[Raul Sobota\] Organizar Estudo: Registrar o estudo da tela de notificacao no board e agendar uma reuniao com Erika para definir a solucao.
  - \[Kauan Takeda\] Implementar paliativo: Implementar a lógica de motivos de descarte fixa no código do backoffice. Evitar o desenvolvimento de estruturas complexas de categorias neste momento.
  - \[Kauan Takeda\] Informar equipe: Comunicar Tati e Erika sobre a implementação da solução paliativa fixa. Esclarecer que o sistema não passará por evoluções adicionais por enquanto.

  
  

### **Detalhes**

  - **Épico do Botão de Chat e Alinhamento Inicial**: Tatiana Nogueira informou que criou o épico no Jira utilizando nuvem e adicionou o link do Figma para o botão flutuante de chat, embora precise de revisão. Raul Sobota destacou que o design foi inicialmente pensado para a tela de oferta, a qual ainda não utiliza o novo design system. Renan Santos e Tatiana Nogueira discutiram com Lucas Esperanzini sobre deixar o botão mais evidente para estimular o contato direto do cliente com a inteligência artificial, alinhando a interface com a nova estratégia de conversão.
  - **Contexto de Negócio e Priorização do Atendimento por Inteligência Artificial**: Tatiana Nogueira explicou a estratégia de negócios onde a prioridade é o autoserviço, seguido pelo agente de inteligência artificial, e por fim o atendimento humano como exceção. Devido à baixa adesão inicial ao assistente virtual, a equipe ajustou as réguas de comunicação no Customer IO e planeja expor o botão de contato diretamente na experiência do usuário em todas as telas, redirecionando o cliente para o WhatsApp com o contexto da etapa em que parou para facilitar a continuidade ([00:06:58](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.dfn7o44cwxv2)).
  - **Resultados dos Testes de Usabilidade para a Posição do Botão**: Raul Sobota apresentou os resultados de testes de usabilidade para três versões do botão de contato, localizadas no cabeçalho, de forma flutuante e no rodapé. As opções de cabeçalho e rodapé obtiveram boas taxas de sucesso, enquanto a versão flutuante apresentou o pior desempenho de usabilidade e foi descartada por atrapalhar outras interações na tela. O rodapé apresentou maior tempo médio de navegação, pois os usuários demoravam mais para localizá-lo, restando a decisão entre o cabeçalho e o rodapé ([00:10:23](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.kt4qkgb71ije)).
  - **Fluxo de Transbordo e Atendimento Comercial Atual**: Gustavo Bertolino questionou sobre o fluxo de atendimento, ao que Tatiana Nogueira esclareceu que o agente de inteligência artificial tenta resolver as demandas e, caso não consiga, transborda o caso para um consultor humano por meio de uma planilha automatizada via Make, onde o time comercial realiza o contato ativo ([00:13:58](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.2dkqoxqxe3qm)).
  - **Estratégia de Incentivo à Conversão e Resoluções pelo Robô**: Renan Santos destacou que o foco atual mudou para priorizar a conversão e o atendimento por inteligência artificial, visto que o assistente resolve problemas mais rapidamente que a equipe comercial, incluindo casos como o Pix. A inteligência artificial opera após a aprovação do crédito, utilizando cadências próprias de comunicação sem necessidade de repetições excessivas ([00:16:09](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.upfyg42bqx5w)) ([00:19:07](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.oib7otdmtdt0)).
  - **Implementação de Métricas de Cliques no Mixpanel**: Mateus Alcova sugeriu a inclusão de eventos de clique direcionados ao Mixpanel para metrificar a eficácia dos widgets em cada etapa. Renan Santos concordou com a medição de cliques, reforçando que a identificação do cliente no WhatsApp ocorrerá nativamente pela mensagem enviada ao número oficial de atendimento ([00:18:08](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.wi96cv4pbdjb)).
  - **Capacidades e Limitações do Atendimento por Inteligência Artificial**: Renan Santos e Tatiana Nogueira detalharam que o assistente virtual consegue conduzir o processo até a etapa de documentos, faltando apenas a assinatura e o resumo. Procedimentos específicos como biometria, documentoscopia e OTP exigem que o cliente retorne à aplicação web ou envie dados externos, gerando desafios de rastreamento de conclusão que ainda precisam de validação ([00:22:28](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.bmvzg2j697ef)).
  - **Definição do Layout e Microinteração do Botão no Cabeçalho**: Raul Sobota apresentou a ideia de microinteração baseada no benchmark do WhatsApp, onde o botão inicia exibindo o texto de ajuda e colapsa após alguns segundos para exibir apenas o ícone sutil. Renan Santos, Marcelo Rodrigues (Marcelinho) e os demais participantes debateram o tempo de exibição, definindo inicialmente que o texto ficará visível por 5 segundos antes de colapsar no cabeçalho de todas as telas ([00:26:35](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.g2xni3lvh8ae)) ([00:30:41](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.clzt9k6fekwk)).
  - **Tratamento do Estado Global e Comportamento em Telas Múltiplas**: Mateus Alcova sugeriu o uso de estado global entre aplicações para evitar que o texto do botão reapareça a cada mudança de tela. Renan Santos ponderou sobre a experiência, enquanto Erika Miwa Takahama alertou sobre restrições de espaço em dispositivos menores caso o cabeçalho seja fixo. A equipe decidiu avançar inicialmente com o modelo padrão testado de 5 segundos de exibição por tela e reavaliar testes A/B futuros ([00:31:28](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.cqg2cnyu3tzd)) ([00:34:07](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.3yvkfyhps0u2)).
  - **Integração Técnica com a Plataforma do WhatsApp**: Gustavo Bertolino questionou sobre a integração técnica em caso de instabilidades. Renan Santos esclareceu que o botão executa apenas a abertura de uma nova aba com a URL web do WhatsApp contendo o número e o texto parametrizado, delegando ao próprio aplicativo a gestão de sessões e filas sem exigir integrações complexas de backend por parte da empresa ([00:34:53](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.vl3ngb2o2622)).
  - **Notificação de Quitação ou Financiamento Ativo na Tela de Revisão**: Gustavo Bertolino levantou a dúvida sobre a inclusão de uma notificação na tela de revisão caso o cliente possua IQ (quitação ou financiamento ativo). Renan Santos e Raul Sobota discutiram se a exibição de uma mensagem genérica de aviso de débito preveniria frustrações, resultando no acordo de registrar uma tarefa no board para validação posterior com Erika Miwa Takahama ([00:39:02](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.qaepcnhgdrp0)).
  - **Apresentação da Solução Paliativa de Descarte de Propostas no Backoffice**: Renan Santos e Erika Miwa Takahama apresentaram a nova funcionalidade no backoffice para descartar propostas, que atuará de forma paliativa devido à ausência de uma estrutura robusta de descarte na LAP. A ferramenta permitirá selecionar um motivo e um comentário que serão gravados nas notas da operação ([00:41:52](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.7csnyrfxpsdx)).
  - **Proposta de Utilização da Estrutura de Decisão Assistida**: Renato Filippelli sugeriu reaproveitar o fluxo de análises e a estrutura de motivos de análise da LAP para registrar os descartes de forma estruturada, permitindo parametrizar motivos e registrar status finais. Renan Santos ponderou que a entrega definitiva precisará considerar regras de lista de bloqueio para CPFs bloqueados por fraude ou restrições temporárias ([00:43:28](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.bq1b2fubw01g)) ([00:45:50](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.5faqq2oi26sp)).
  - **Debate Técnico sobre Modelagem de Dados e Amarrações de Etapas**: Gustavo Bertolino, Vinicius Rodrigues, Kauan Takeda e Renato Filippelli discutiram a complexidade de atrelar o descarte a uma tarefa de backoffice e a dependência do campo de categoria na estrutura de motivos de análise, que atualmente está fortemente associada a etapas do sistema. Vinicius sugeriu estender a estrutura para apontar diretamente para um motivo sem criar uma tarefa comercial dedicada ([00:48:02](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.7dynynn50j3k)) ([00:50:02](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.rucx2z90stxf)).
  - **Definição do Caminho para o Descarte Paliativo no Backoffice**: A equipe debateu se deveria usar strings puras no BFF, criar um campo genérico na LAP ou flexibilizar o campo de categoria no domínio de motivos de análise. Renan Santos e Mateus Alcova alinharam que é viável filtrar por categoria no backend sem criar uma etapa formal, permitindo que a solução paliativa utilize a listagem de motivos cadastrados enquanto avaliam uma arquitetura unificada definitiva para o futuro ([00:52:50](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.2bqk744915yw)) ([00:54:59](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.t28rfb3lic8)).
  - **Flexibilidade da Categoria de Motivo de Descarte e Vínculo com Steps**: O problema discutido foi a necessidade de filtrar os motivos de análise e descarte sem que houvesse uma amarração rígida e exclusiva de um para um com as etapas ("steps"). Mateus Alcova argumentou inicialmente que os motivos estariam sempre atrelados a um "step", mas Gustavo Bertolino explicou que para jornadas fora do contexto de decisão assistida, seria ideal ter uma categoria específica e flexível desvinculada de um "step" fixo. Vinicius Rodrigues questionou se uma categoria que não é um "step" funcionaria atualmente, ao que Gustavo Bertolino respondeu que não funciona de forma nativa hoje, pois o cadastro do motivo exige uma categoria vinculada a um "step" existente ([01:03:46](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.g3z1qqagy5op)). O consenso alcançado foi que o modelo atual exige essa dependência estrutural, motivando a busca por uma alternativa de categorização ([01:05:28](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.y1az1lsmqqdr)).
  - **Centralização do Motivo de Descarte da LAP no Orquestrador**: O problema central abordado foi como estabelecer uma fonte única e padronizada para o motivo de descarte da LAP. Marcelo Rodrigues (Marcelinho) argumentou que o "step" é algo transitório e que a decisão de descarte é tomada pelo orquestrador, defendendo que o motivo de descarte deveria ser tratado de forma independente dos "steps", através de um sinal do orquestrador com um identificador oficial na LAP ([01:06:34](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.b1b30fqyjg1)). Marcelo Rodrigues (Marcelinho) propôs que a LAP deveria registrar formalmente o motivo do descarte em sua raiz, em vez de buscar status em "steps" transitórios. O grupo alinhou que a gestão do descarte precisa de clareza estrutural para evitar perda de controle operacional, embora a implementação imediata dependesse de definições arquiteturais futuras ([01:07:34](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.rn8ib8g75qak)).
  - **Revisão da Nomenclatura e Escopo da Entidade de Motivos de Análise**: O problema girava em torno da reutilização da entidade "análise reason" para abranger os motivos de descarte da LAP e de outras áreas. Renato Filippelli levantou preocupações sobre expandir a categoria para algo genérico mantendo o termo "análise", argumentando que a entidade é específica para análises de backoffice, sugerindo alternativas como "XPPO reason" ([01:08:30](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.fdi5cvq2p50n)). Marcelo Rodrigues (Marcelinho) concordou que a entidade aponta para análises de backoffice e não para fluxos como políticas de descarte ou crédito, gerando divergências sobre se a mesma tabela de razões deveria unificar aprovações, rejeições e descartes ([01:09:25](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.ob55zwvlm9m)). Renan Santos defendeu que a entidade foi criada com foco genérico e que campos como tipo de resolução poderiam distinguir os casos, mas o debate evidenciou que a separação conceitual entre análise e descarte comercial ainda carecia de refinamento ([01:11:47](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.gtppegipq5tz)).
  - **Implementação de Solução Paliativa com Lista Fixa de Motivos no Código**: O problema imediato era a falta de uma estrutura definitiva para registrar os motivos de descarte comerciais, cujo volume Erika Miwa Takahama especificou em 41 motivos distintos ([01:15:06](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.ov8tsvs84goi)). Renato Filippelli sugeriu deixar temporariamente um campo de texto livre ou ID fixo no front-end para contornar a falta de estrutura, enquanto Vinicius Rodrigues questionou onde essa informação seria persistida. Renan Santos e Kauan Takeda concordaram em adotar uma solução paliativa com uma lista fixa de títulos e descrições diretamente no código do backoffice, evitando modificações complexas na arquitetura neste momento. Renan Santos orientou Kauan Takeda a registrar claramente para a equipe de tecnologia que essa estrutura é temporária e não deve evoluir para subcategorias até que exista uma arquitetura definitiva no orquestrador ([01:14:15](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.yn16y2hkcjla)) ([01:17:23](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.4m7dn7fhy2n4)).
  - **Atendimento Comercial de Ponta a Ponta e Perspectivas Futuras no Orquestrador**: O problema debatido foi a complexidade operacional gerada pela coexistência de múltiplos fluxos de atendimento comercial (entre a LAP e decisão assistida) e a ausência de uma estrutura unificada ([01:18:02](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.aetdse5bc6s1)). Renato Filippelli questionou por que a operação assistida não foi criada desde o início para o comercial, ao que Marcelo Rodrigues (Marcelinho) e Renan Santos esclareceram que a decisão assistida foca em aprovações e consultorias pontuais, enquanto a nova realidade de automação (como em CJ Tools) exige que o consultor comercial acompanhe o lead de ponta a ponta, desde a transbordagem até o fechamento ou descarte ([01:18:40](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.wyidfi51xw6c)). Renan Santos concluiu explicando que o plano futuro envolve migrar a estrutura de descarte da LAP para o orquestrador, englobando listas de bloqueio e outras regras de embargo, substituindo a entidade de análise atual por uma solução unificada definitiva ([01:20:30](https://docs.google.com/document/d/1Msnpsr4F43TDyqoUbkz9bErHXqKagbcq80ve9CJodgk/edit?ouid=108913238464406425154#heading=h.4u8br01qyp44)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=fd2wYu3W60fsuwzibXkcDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 21, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:06**

  

**Renato Filippelli:** มา

  
  

### **A sessão foi encerrada após 00:00:06**

  

### **00:04:30**

  

**Mateus Alcova:** T.

**Tatiana Nogueira:** A gente sai das reuniões,

**Renan Santos:** Boa.

**Tatiana Nogueira:** vai lembrando das coisas.

**Renato Filippelli:** Ja.

**Renan Santos:** Ah, não. Eu tenho que sair e anotar as coisas lá. Por isso que eu ainda dou uns minutinhos porque senão não vai.

**Tatiana Nogueira:** Ah, eu tô até criando aqui Renan no Gira. Deixa eu ver se eu Ah, acho que deu tempo. Não tá nem na plan. Ah, calma. A gente vai falar de outra coisa ou é só desse aqui?

**Renan Santos:** Não, a gente tem o perfis da Lap para falar aqui hoje,

**Tatiana Nogueira:** Ah. Ver no botão.

**Renan Santos:** mas tem um tema lá que você comentou que a gente até chamou Raul ali para falar do botão de chat, tá? Não sei se tá alealtado para esteira nova já,

**Tatiana Nogueira:** Eh,

**Renan Santos:** Raul.

**Tatiana Nogueira:** tá,

**Renan Santos:** Eh,

**Tatiana Nogueira:** ele já tem o protótipo.

**Renan Santos:** tá. Você puder mostrar então,

**Tatiana Nogueira:** Eu criei, eh, eu criei o épico aqui, eh, mas eu criei com cloud, então vou dar uma revisada, tá, pessoal, que não deu tempo de revisar.

  
  

### **00:05:19**

  

**Tatiana Nogueira:** E aí, o Figma, ai que feio, ele não colocou. Vou, ah, colocou sim. Tem até o link do Figma aqui, tá? na no épico já.

**Renan Santos:** boa, boa, boa.

**Raul Sobota:** Mas só não tá na, como ele é na tela de, ele foi inicialmente e pensado paraa tela de oferta. A tela de oferta ainda não tá no novo design system, então teria que ver isso daí também,

**Renan Santos:** Aí é um problema,

**Raul Sobota:** mas posso Pois é.

**Renan Santos:** né? Aliás, tem um outro problema aqui pra gente pensar antes. Eu acho que eu tô travando, não sei seor,

**Tatiana Nogueira:** Não tá não. Fala aí,

**Renan Santos:** entendeu? Então é só minha tela que tá confirando. Ah, que abriu o Figma. Esse Figma também cada vez mais pesado, né, cara? falou antigamente abri rapidinho. Aí acho que mais até pro Mateus, tá? É um botão flutuante, Mateus em teoria ficaria em todas as telas, né, Raul? ele começar em oferta e apareceria em todas as telas no cantinho ali

**Tatiana Nogueira:** Então, só um só um ponto,

  
  

### **00:06:17**

  

**Renan Santos:** padrão.

**Tatiana Nogueira:** eh, eu vou ver aqui, o Raul vai mostrar o protótipo, mas eu queria dar uma olhada e compartilhar com o Lucas Esperanzini também, tá? Porque ele falou:"Putz, vamos deixar escancarado esse botão pro cliente". Eh, e aí eu não sei se você deixou escancarado, Raul. Eh,

**Renan Santos:** Que que é isso?

**Tatiana Nogueira:** tá.

**Renan Santos:** Que encarado tampa a tela,

**Mateus Alcova:** 5 m de botão na tela.

**Tatiana Nogueira:** Isso pode ser,

**Mateus Alcova:** 50% WhatsApp gigante no meio da

**Renan Santos:** deixa o botão no meio, propaganda.

**Tatiana Nogueira:** pode ser. Tipo,

**Mateus Alcova:** tela.

**Tatiana Nogueira:** ele falou:

**Mateus Alcova:** Ah.

**Tatiana Nogueira:** "Ah, eh, a gente tem a ordem lá, autoserviço, depois a gente, por último, humano, mas ele falou:"Ah, vamos deixar mais escancarado para para ele usar o agente mesmo".

**Renan Santos:** Ah,

**Tatiana Nogueira:** Eh,

**Renan Santos:** entendi. É que tá aqui em cima.

**Tatiana Nogueira:** ah,

**Raul Sobota:** É,

**Renan Santos:** Aí,

**Tatiana Nogueira:** tá em cima.

**Renan Santos:** aí eu concordo.

**Raul Sobota:** na verdade é assim,

  
  

### **00:06:58**

  

**Renan Santos:** não tá tão escancarado.

**Raul Sobota:** gente, vou vou tentar recapitular porque já faz um mês,

**Tatiana Nogueira:** Boa. Tá,

**Raul Sobota:** um mês e pouco que Oi,

**Tatiana Nogueira:** só deixa eu dar o contexto antes,

**Raul Sobota:** não.

**Tatiana Nogueira:** então.

**Raul Sobota:** Claro,

**Tatiana Nogueira:** Aí você passa protótipo.

**Raul Sobota:** tá,

**Tatiana Nogueira:** Aí se você quiser vai dando uma revisada aí para você relembrar.

**Raul Sobota:** tá bom.

**Tatiana Nogueira:** Eh,

**Raul Sobota:** Oh. Yeah.

**Tatiana Nogueira:** aí só para eu dar o contexto para vocês de negócio, qual eh qual que é o ponto? a gente tem essa essa estratégia, né, de do cliente seguir via autoserviço. Se ele não seguir, ele vai pro agente e se o agente não conseguir tratar, ele cai no humano como exceção. E aí? Eh,

**Renan Santos:** M.

**Tatiana Nogueira:** que que a gente reparou que a gente não tá incentivando muito o cliente a usar a IA, então a gente tá nesse movimento de fazer ele usar mais a IA. Eh, e aí quais são os canais? Régua de comunicação, né? A gente na no textinho lá tá mais ah, quer falar com alguém, né? Tem uma mensagem mais direcionada e aí seu time de CRM já ajustou na comunicação de crédito aprovado e aí eles estão com esse de revisar a régua como um todo.

  
  

### **00:07:54**

  

**Tatiana Nogueira:** O outro canal que a gente pensou foi na experiência. Então e a gente, a régua tá no customer IO, então tem falha de entrega, nem sempre o cliente vai ver, não vai interagir. Então a gente entendeu que ele estando na experiência e tendo lá a opção dele falar com com a gente, pode ser que ele use mais. Então eh é isso que a gente quer priorizar, viabilizar o cliente entrar em contato com com a gente também direto ali na experiência. E aí poderia ter em todas as telas. Sim. Um ponto importante que eu coloquei que o pessoal de IA falou que ajudaria bastante eles é no momento que o o cliente for clicar no botão e aí e aí vai aparecer lá que ele vai ser jogado pra conversa no WhatsApp. Então não é na tela, tá? A conversa, a gente redireciona o cliente pro WhatsApp. A mensagem que a gente vai tipo jogar ele pro WhatsApp tá falando a etapa que ele parou, tá? Aí o Raul ajuda a pensar no textinho aqui, mas por o agente sabendo a etapa que o cliente parou, pegando já na conversa, vai ser muito mais fácil ele dar continuidade naquela conversa, tá? Então, acho que eram só esses pontos que eu tinha para compartilhar.

  
  

### **00:09:07**

  

**Gustavo Bertolino:** É como que é a experiência atual? Ele só consegue em contato com a gente pelo WhatsApp, o número M.

**Tatiana Nogueira:** Isso. Hoje o único canal de entrada é quando ele recebe a a régua de comunicação. Se ele responder a mensagem, ele cai no agente e aí, né, continua ali no WhatsApp.

**Mateus Alcova:** Boa. Eh,

**Renan Santos:** Tô, tô te seguindo aqui. Ah, desculpa que você tá dúvida. Eu tô seguindo você aqui, Raul. Se quiser mexer, vai lá,

**Raul Sobota:** Ah, boa,

**Renan Santos:** vai te sal.

**Raul Sobota:** boa.

**Mateus Alcova:** é, se quiser apresentar, acho que é melhor. Depois tira as dúvidas. Ah.

**Raul Sobota:** Tá, gente, eu vou tentar dar um contexto assim, um passo atrás, porque eu acho que vai ajudar na na discussão assim. Por que que a gente decidiu testar essas três versões? Tô pegando a colinha aqui porque já faz um mês e e eu não tô com isso na na cabeça, mas a gente pensou em três cenários para rodar um teste de usabilidade e daí foi isso daqui. Então era header eh flutuante, que é o que a gente tá chamando, que é esse do meio, e o último seria tipo no footer, no qual qual que era a ideia de cada um deles, né?

  
  

### **00:10:23**

  

**Raul Sobota:** no header, porque ele não atrapalhava nenhum elemento. E por e o outro ponto positivo é que ele poderia ser usado em qualquer página. Então, tendo esse lance de primeiro na tela de oferta, mas depois a gente poderia escalar para em toda a experiência a pessoa poder acionar o agente. O ponto negativo é que poderia acabar chamando muita atenção. Então, a gente sabe que é um caminho previsto, né, o agente, mas ainda ele o principal é o auto serviço, depois vem o agente, depois o consultor. Aqui talvez poderia acabar tirando muitas pessoas do aos serviço e levando pro agente, né? Isso seria uma decisão mais de de negócio, né, de de produto. Aí o flutuante, que é o do meio, né, ele acaba sendo mais consistente com que a pessoa vê em outros lugares. Então tem não não digo assim players de de crédito, mas ah, Gmail, WhatsApp, tem muitos aplicativos que as pessoas usam que tem, né? Então a gente decidiu testar também, mas o ponto negativo é que ele poderia atrapalhar outras interações da da tela. Então, por exemplo, ah, se ele ficasse ali em cima do slider, vai atrapalhar se se fica em cima ali da onde que a pessoa vai clicar para escolher uma opção. Então, daí a gente ficou nessa dividida entre isso, né?

  
  

### **00:11:35**

  

**Raul Sobota:** Pô, é consistente com que veio outro lugar, mas pode atrapalhar e ser uma experiência ruim, mas a gente resolveu testar mesmo assim, acho que até para para comparar. E o último ali, só para fechar, do footer, eh, também ele não atrapalha nenhum elemento, mas daí seria o inverso lado do header, né? Ele poderia chamar atenção de menos, então poucas pessoas acharem. E o que que a gente encontrou ali? que é essa que são os resultados do teste. Então, o sucesso do header e do futem os dois ficaram iguais, então ambos tiveram uma boa taxa de sucesso.

**Vinicius Rodrigues:** Yeah.

**Raul Sobota:** O flutuante foi o pior de todos. As pessoas não conseguiram completar a tarefa era tipo, ah, se você precisasse entrar em contato para tirar alguma dúvida, alguma coisa assim, eh, como você faria? E o do flutuante foi o que menos pessoas conseguiram fazer. Então, nesse ponto do sucesso, a gente estaria muito dividido entre header e footer, aonde colocar o o botão. E na parte de ali de duração média, eh, o do Foter ele demora mais assim, então realmente as pessoas precisam, né, óbvio, ela precisam navegar mais para encontrar, então não tá tão na cara ali.

  
  

### **00:12:52**

  

**Raul Sobota:** Então acho que aqui é mais uma decisão nossa e acho que de de produto assim de onde colocar, porque o flutuante acho que tá descartado nesse sentido, porque a a usabilidade é ruim e o tempo até ele era relativamente tranquilo, mas o, né, como a usabilidade foi ruim, a gente já descarta. Então a gente tá meio que entre o header e footer, ambos o sucesso é bom. Eh, mais em relação ao quanto que a gente quer dar de ênfase para essa informação, se a gente quer levar as pessoas mesmo, né, pro pro agente, acho que deixar mais na cara lá. Yeah.

**Renan Santos:** Eu

**Raul Sobota:** e é mais fácil de replicar para outras páginas e no footer no caminho inverso, né? Acho que daí tem a dificuldade, talvez de você ter que incluir ele em todas as páginas ali no no final. Eh, e essa questão do de não ter tanto impacto, né? As pessoas demoram mais para para achar. Então, é mais esse contexto assim. Não sei o que que vocês acham.

**Renan Santos:** já dei meu voto aí, tá?

**Raul Sobota:** Ah, boa. Deixa eu ver aqui.

**Renan Santos:** deixar o time comentar também o que acham.

**Mateus Alcova:** Não é muito mais fácil no header mesmo ter

  
  

### **00:13:58**

  

**Gustavo Bertolino:** É,

**Mateus Alcova:** M.

**Raul Sobota:** Boa.

**Gustavo Bertolino:** aí mais entendimento do de negócio. O, uma vez que o agente ali é acionado, ele pode levar o cliente para um atendente, um atendimento comercial, para um atendente mesmo, ou ele só fica tirando dúvidas ali sobre a proposta?

**Tatiana Nogueira:** Não pode. Ele vai fazer o atendimento ali e via gente. Eh, se ele não conseguir resolver, ele vai indo até onde ele conseguir.

**Gustavo Bertolino:** Certo?

**Tatiana Nogueira:** Aí se chegar algum momento que ele não consegue mais porque ele não desconhece ali, aí ele transborda pro consultor.

**Gustavo Bertolino:** Isso. Esse fluxo a gente já tem.

**Tatiana Nogueira:** Sim. eh, tá via planilha e aí a gente tá lá em CJ desenvolvendo para ter a carteira e bonitinho no portal de operações, mas hoje tá via planilha.

**Gustavo Bertolino:** Que que havia planilha?

**Tatiana Nogueira:** Eh, chega,

**Renan Santos:** Так.

**Tatiana Nogueira:** a gente identifica o lead que o consultor, que o agente não conseguiu atender, aí sobe esse lead numa planilha, numa automação do make e aí o consultor pega lá e liga pro cliente,

**Gustavo Bertolino:** Ah,

**Tatiana Nogueira:** manda mensagem.

**Gustavo Bertolino:** não. Tá,

  
  

### **00:15:04**

  

**Mateus Alcova:** Entendi.

**Gustavo Bertolino:** entendi.

**Mateus Alcova:** Qual Qual a sua ideia, Marcelinho? É, se colocasse um delay para exibir o botão no header.

**Marcelo Rodrigues (Marcelinho):** Isso, ele vem sem aí, espera um tempinho, sei lá, o cliente reagindo, aí de repente vê que ele não tá avançando, aparece o botão em cima.

**Gustavo Bertolino:** Hum. por conta do tempo ali, né, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Isso eu já vi algo semelhante,

**Gustavo Bertolino:** tipo,

**Marcelo Rodrigues (Marcelinho):** eu não sei se era por tempo em alguns sites que às vezes você ficava assim e tal, aí meio que pum, aparecia alguma coisa assim.

**Gustavo Bertolino:** é, e dá até para contar comparar o tempo de de que foi feito aí, né, tipo os 90 e ver o comparar o tempo com essa abordagem aí, né? Se ele leva menos tempo, é porque esse esse aparecer aí do botão eh resolveu alguma coisa. melhorou a experiência pro cliente, pelo menos.

**Marcelo Rodrigues (Marcelinho):** Porque evitaria chamar essa atenção logo de cara, né?

**Renan Santos:** Mas é sobre isso, tá? Acho que o Raul pode até confirmar. Eh, a gente já não tá tão focado em outros serviços quanto a gente estava no início, tá?

  
  

### **00:16:09**

  

**Renan Santos:** Querer favorecer principalmente outros serviços. Eh, agora que a gente tá correndo atrás de conversão, cara,

**Mateus Alcova:** É,

**Renan Santos:** eh,

**Mateus Alcova:** vamos,

**Renan Santos:** vai para vai para vai para quem converte melhor,

**Mateus Alcova:** vamos para cima.

**Renan Santos:** sabe? Então, esse incentivo para a ideia é justamente incentivar, tá? a gente já modificou comunicação,

**Gustavo Bertolino:** M.

**Renan Santos:** então a gente tinha comunicações muito mais direcionadas para outro serviço. A gente modificou elas para serem direcionadas para para conversa com a EA. a gente acelerou a IA para resolver problemas, porque é mais rápido de resolver na IA do que pro consultor, né, pro ali. Então a IA já resolve pelo cliente mais coisas até do que a gente tava prevendo ter pro comercial. Eles resolvem até o Pix lá e tal. Tipo, a única coisa que eles não fazem hoje, que eles não vão fazer, a princípio, é o OTP. O restante tudo vai seguir, tá? Eh, não, a comunicação é as regras lá de comunicação de customer mesmo, tá? que a gente modificou para incentivar teoria não tem repetições porque quando a IA atende o cliente a IA tem sua própria cadência ali para alguns cenários, tá?

  
  

### **00:17:03**

  

**Renan Santos:** Pode acontecer da IA falar, mas é sempre depois que ela já tá atendendo o cliente. Seria basicamente o que o comercial faz assim, tipo de agendar uma uma mensagem nova para cobrar a pessoa, tá? Mas é no campo que a gente alterou. Então o incentivo agora é esse mesmo, tá? A ideia é incentivar eh a conversa com EA, caso o cliente não queira seguir pelo serviço. Só que esse não queira, a gente não vai ficar dando opção para ele tentar seguir primeiro e tal, vai est sempre ali disponível, o cliente decide por onde ele quer seguir.

**Raul Sobota:** Eu acho só interessante a gente dar um double check assim com talvez ali igual a Tati falou, o Lucas, não sei se a a Gabi, porque eu ia trazer uma informação aqui, mas talvez tá tá desatualizada. Na época que a gente tava discutindo isso, a Carol, né, que é a red de design lá, ela tinha levado pra Gabi e o feedback tinha sido esse assim, que talvez não fosse não fosse tão bom a dar tanta ênfase a esse botão. Só que isso aqui, por isso que eu falei que tá desatualizado, isso aqui é de um mês e pouco atrás. E acho que o jogo virou agora para, cara, quem sabe vale a gente dar ênfase, bota para testar, ver como que vai converter isso e depois qualquer coisa a gente a gente muda,

  
  

### **00:18:08**

  

**Gustavo Bertolino:** M.

**Raul Sobota:** né? Então acho que é só é só validar pra gente ter eh segurança disso, sabe? M.

**Mateus Alcova:** É, até sobre esse ponto da validação em métricas também acho que seria ideal a gente colocar uns eventos de clique lá, né, mandando pro pro que chama? O mix panel.

**Raul Sobota:** Aham.

**Mateus Alcova:** A gente pode criar alguma coisa lá para metrificar,

**Raul Sobota:** M.

**Mateus Alcova:** né? Eh, e ver também qual é o texto que vai ser para cada widg, cada etapa que ele vai tá, né? Seria ideal ter a lap também, né? Eh, faz sentido ter a LAP ou não? Não precisa, né? Porque o CPF do cliente ali,

**Renan Santos:** Aí a vai identificar,

**Mateus Alcova:** ele vai mandar uma mensagem, a Ia vai filtrar,

**Renan Santos:** é,

**Mateus Alcova:** vai saber

**Renan Santos:** a gente não passa nesse cenário, tá? Até até um bom ponto, tá? O que a gente vai fazer, basicamente quando clicar nesse botão é abrir uma conversa do WhatsApp com o nosso número,

**Mateus Alcova:** isso.

**Renan Santos:** direcionada pro número aqui que a gente atende.

  
  

### **00:19:07**

  

**Mateus Alcova:** Aham.

**Renan Santos:** Eh, a na métrica acho que funciona lá o que você falou, isso não faz sentido. Tem que ter no Mixper para saber a quantidade de clique e tal, mas a gente não vai enviar para ninguém assim porque não tem muito essa necessidade de anotar em nada no nosso lado aqui que aquela

**Mateus Alcova:** Uhum.

**Renan Santos:** lap identificou, não se no de produto, tá? Porque a própria IA vai identificar pela pelo pela mensagem que ela receber mesmo, se já tem uma lápta e tudo mais e vai começar a conversa a partir dali, tá? Como aqui é sempre depois de crédito aprovado, acho que esse é o único ponto que a IA não atende. Antes do crédito aprovado, a IA não atende o cliente, se eu não me engano, ó, eles têm uma uma travinha lá para ignorar a cliente, fica no limbo lá, se o cliente mandar mensagem enquanto não tá aprovado em crédito. Isso regra da antiga mesmo, tá? O Iaso atende depois é aprovado e aqui no site qualquer cenário que a gente vê depois aqui é pós, então funciona bem.

**Mateus Alcova:** Perfeito, né? Será que no futuro eu aposto que o pessoal vai querer tipo uma uma métrica de tipo quantos leades converteram mais por pessoal de comercial do que por conta própria, sabe?

  
  

### **00:20:06**

  

**Mateus Alcova:** E a gente não consegue diferenciar isso, né?

**Renan Santos:** a gente consegue levantar se o cliente teve conversas com a IA ou teve atendimento comercial. É mais ou menos isso que é feito na ser antiga lá de outras formas, mas eh assim que eles até o conceito de outro serviço lá que eles têm varia muito em relação a isso, né?

**Mateus Alcova:** Aha.

**Renan Santos:** Se se quando a conversa com o cliente dá para considerar ainda que foi autoserviço. Eh, porque o auto eu tenho duas definições do auto, né? Auto eu mesmo e auto automático.

**Mateus Alcova:** Sim.

**Renan Santos:** Então vai de como você interpreta o auto que tá vendo, né?

**Mateus Alcova:** Pero.

**Renan Santos:** pela IA não passou por um ano, então foi de forma entre aspas automática. Mas brincando aqui, eh, em teoria ainda tava nessa conversa lá, mas o outro serviço da estria antiga era não teve atendimento comercial, pessoas seguiam sozinha até a formalização. Formalização mesmo que tivesse passado por alguém para mando ali, considerava outro serviço, porque o cliente não teve auxílio, né, para fazer nada. Eh, e é o conceito que a gente trazia trazia para nova, né? Então, tem como identificar, tá? a gente consegue identificar depois se aí atendeu, a gente consegue identificar se o comercial atendeu aquele cliente.

  
  

### **00:21:10**

  

**Renan Santos:** Eh, isso de formas melhores depois, né? Hoje, hoje a gente hoje é meio precário para identificar, mas tem como, tá? A gente sabe que aí atendeu porque a bota uma nota lá nas notas, não tem nada na lap dizendo assim, tipo, não tem nada em plataforma,

**Mateus Alcova:** É origem,

**Renan Santos:** sabe?

**Mateus Alcova:** né? Tipo,

**Renan Santos:** O comercial,

**Mateus Alcova:** não tem como.

**Renan Santos:** a mesma coisa. a gente tem um comercial atendendo, a gente sabe porque jogou para uma planilha, a gente sabe porque tá no log, não tá registrado num lugar muito concreto assim, tá?

**Gustavo Bertolino:** Perdão, pessoal. Eh, no caso o a o escopo não vai o escopo é só eh provisionar esse botão, mas sem mexer naquela automação lá da planilha, então, né?

**Renan Santos:** É, o escopo disso aqui é só isso aqui, só essa tela, só o botão na tela aqui, tá? A gente não mexe mais nada a internet.

**Gustavo Bertolino:** Tá bom.

**Raul Sobota:** Gente, dúvida sobre como que seria essa interação. A pessoa, ela ela tá na tela de oferta, ela clicou e vai pro WhatsApp. Se ela se ela tirar alguma dúvida, mas se ela falar:"Não, eu quero seguir por aqui".

  
  

### **00:22:28**

  

**Raul Sobota:** Ela consegue escolheu uma oferta pelo pelo WhatsApp ou ela voltaria para essa tela depois depois de

**Tatiana Nogueira:** consegue escolher com a agente.

**Raul Sobota:** tirar consegue? Tá.

**Tatiana Nogueira:** Uhum.

**Raul Sobota:** Isso para qualquer

**Tatiana Nogueira:** O agente ele consegue até a parte de documentos, só falta ele conseguir a parte de assinatura, tela de resumo, né? Validar ali e eh direcionar o cliente paraa assinatura. Basicamente é isso que falta. De documentos faltam algumas coisinhas,

**Raul Sobota:** Mas,

**Tatiana Nogueira:** né, Renan? Mas já conseguem alguns.

**Raul Sobota:** mas e documento? Para alguns documentos a pessoa enviaria pelo WhatsApp, mas tipo eh biometria, documentoscopia, volta pro pra experiência.

**Tatiana Nogueira:** É, não.

**Renan Santos:** Sobe

**Tatiana Nogueira:** Sim. Tudo que é em pro cliente fazer ou a gente fala, ó, acessa aqui o link, faz.

**Raul Sobota:** Ah, tá.

**Tatiana Nogueira:** Aí ele faz e volta pra conversa,

**Raul Sobota:** Vistoria.

**Tatiana Nogueira:** né?

**Renan Santos:** não, não,

**Raul Sobota:** Tá beleza.

**Renan Santos:** não. o eh o que o cliente, o que o AIA não consegue fazer, que é a biometria que a pessoa tem que fazer.

**Tatiana Nogueira:** Isso carregar não consegue fazer isso.

  
  

### **00:23:17**

  

**Renan Santos:** Isso. E vistoria,

**Raul Sobota:** Vistoria.

**Renan Santos:** eh, e OTP, é vistoria, OTP e biometria. O restante ela consegue fazer tudo,

**Raul Sobota:** Tá,

**Renan Santos:** tá? Ela não faz ainda porque não foi implementado ainda, mas só o que falta agora é documento de renda e residência. Então,

**Raul Sobota:** tá boa.

**Renan Santos:** uma vez tendo isso, é OTP vistoria, que é opcional, né, que tem e biometria. Esses três ela tem que mandar link.

**Raul Sobota:** Boa. Beleza.

**Renan Santos:** Na verdade, ela nem manda o link, cara. No final lá, ela fala:

**Gustavo Bertolino:** Então,

**Renan Santos:** "Volta pro site e faça as coisas que tem que fazer lá".

**Gustavo Bertolino:** eh,

**Renan Santos:** Agora uma coisa assim.

**Gustavo Bertolino:** atualmente ela não faz nada, nem se quer o link, certo?

**Renan Santos:** Não,

**Tatiana Nogueira:** Eu mando o link.

**Renan Santos:** ela tem, ela tem o link, ela consegue mandar o link da aplicação lá. Eh, é que biometria, ela faz com o link externo, que é aquele link de crust. Então ela não manda pra aplicação para fazer, ela manda o link, não sei como é que chama, o link, link de biometria, lá tá eh OTP, ela não tem link para mandar, então ela não manda.

  
  

### **00:24:05**

  

**Renan Santos:** E o Vistoria, eu não sei se a gente já implementou alguma coisa lá, mas ela ela poderia mandar o link externo também do Autovist, tá?

**Gustavo Bertolino:** Sim. da plataforma do fornecedor.

**Renan Santos:** Funciona. Só que daí tem um problema, tá? Se ela manda o link externo de Autovist, ela não sabe que o cliente concluiu. A gente não sabe que o cliente concluiu sem ele voltar pra tela, então vai ser mais problemático, tá? A princípio ela teria que mandar sempre o cliente paraa nossa aplicação. Esse é o único eh que tem algum problema em relação a isso. Ficaria o TP, vistoria pro site, biometria como link, o restante ela pede os dados para cliente ou documentos.

**Marcelo Rodrigues (Marcelinho):** Mas será que a visto já não tem uma hook lá?

**Renan Santos:** Ela tem mais a gente que escuta, cara.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Lá atrás a gente teve essa ideia de a partir da confirmação da autovist concluir a step de customer automaticamente. A gente falou que step de customer não poderia ser concluído automaticamente, tem que ser na tela. Então, qual que é o problema? Mesmo que eu faça a misturia por fora, o cliente no mínimo tem que acessar a tela para ele dar um clique no botão lá para falar que ele terminou a bimetria, que daí é o customer concluído, sabe?

  
  

### **00:24:57**

  

**Renan Santos:** Isso é um problema que nem a consegue resolver porque ela, ela até consegue, tá? Porque ela pode ouvir o o end point lá e ela conclui como ela tá fazendo pelo cliente, ela consegue concluir. É, então ela poderia fazer, tá? Mas o ideal, vamos dizer assim, seria mandar pra aplicação, né? Não sei se eles já implementaram tipo vistoria, não fiz nenhum caso lá ainda.

**Marcelo Rodrigues (Marcelinho):** É, eu só não entendi essa restrição, né? Por que que foi determinado isso?

**Renan Santos:** Ah, a gente pode entrar no detalhe depois lá, para não tomar muito tempo aqui.

**Marcelo Rodrigues (Marcelinho):** Uhum. Beleza.

**Renan Santos:** Mas era uma tradiga lá que a gente tinha em outro cenário, tá? não tinha nem a na época ainda,

**Marcelo Rodrigues (Marcelinho):** É. Uhum.

**Renan Santos:** então pode ser que a gente revise e tenha uma ideia diferente hoje em dia

**Marcelo Rodrigues (Marcelinho):** M. M.

**Renato Filippelli:** É, tem até um case disso que já estamos usando uma forma que que não precisaria dessa etapa de customer contract.

**Renan Santos:** e mais alguma dúvida?

**Mateus Alcova:** Bom,

**Renan Santos:** Mais algum ponto?

**Mateus Alcova:** não, perfeito.

  
  

### **00:25:51**

  

**Mateus Alcova:** Eh, isso aí vai ser em todas as telas, então a gente vai ter colocado em todas as telas. Ao clicar, vai ter um texto voltado paraa etapa onde o cliente tá. É isso, né?

**Renan Santos:** Quando eu clicar, vai ter o quê? Desculpa.

**Mateus Alcova:** Quando clicar, vai abrir o WhatsApp com um textinho padrão de acordo com a etapa que ele tá.

**Renan Santos:** Ah, boa. Eh, vai ser assim mesmo. R tem esse texto já. Não tinha

**Raul Sobota:** Não, não. A gente só tinha feito da da tela de oferta mesmo,

**Mateus Alcova:** Ah, tá.

**Raul Sobota:** mas acho que era tipo, ah, oi. Não, mas acho que a gente nem tinha feito na real mesmo. Acho que era só tipo, oi, preciso de ajuda com o meu processo. Uma coisa, ele era mais genérico,

**Mateus Alcova:** Ah, então beleza,

**Raul Sobota:** sabe?

**Mateus Alcova:** perfeito.

**Renan Santos:** a Iá consegue adivinhar, tá? Em qual etapa ele tá lá os dados.

**Raul Sobota:** É.

**Renan Santos:** Ela pega pelas steps, né?

**Raul Sobota:** Hum. Boa. Ah,

**Renan Santos:** Вот

  
  

### **00:26:35**

  

**Raul Sobota:** tinha tem um outro negócio que eu que eu esqueci que acho que até o Marcelinho deu uma ideia aqui que eu acho que até melhor do que que a gente tinha pensado do lance do delay. Quando a gente fez o teste, ele tinha, agora não vai dar para simular aqui, mas ele é, ele tinha tipo uma microinteração que quando a pessoa entrava tinha esse precisa de ajuda completo e depois de uns segundos ele colapsava e ficava só o iconezinho do WhatsApp. Então, tipo, sabe, ah, precisa de ajuda, mas depois ele fica mais sutil. Ele Isso aqui, o benchmark é o WhatsApp. É o WhatsApp, o o aquela o a AI do do WhatsApp. Então ele fica lá tipo:"Ah, fale com a meta AI". Daí daqui a pouco ele some e fica só o logo. Então, a ideia era fazer algo parecido aqui. Então, acho que isso é legal a gente ver se se é viável e daí também esse esquema que o Marcelinho trouxe. Talvez mesmo mesmo tendo isso daqui, ele demorar alguns segundos para para aparecer, né? Acho que vale a gente ver isso. Mas é isso, gente. Desse desse ponto do do botão.

**Renan Santos:** Mas já vamos definir então que der melhor.

  
  

### **00:27:38**

  

**Raul Sobota:** É isso.

**Renan Santos:** A gente já sai sem dúvida. A ideia é ficar com o ícone de WhatsApp escondidinho, passa 30 segundos, aparece o precisa de ajuda, alguma coisa assim.

**Raul Sobota:** É, então agora eu tô tentando adaptar para essa ideia do do Marcelinho, porque na inicial ele já nascia com precisa de ajuda, ele já aparecia e depois ele colapsava e ficava daí fica só assim,

**Renan Santos:** Ah,

**Raul Sobota:** tipo depois de uns segundos ele fica assim e daí fica sempre assim,

**Renan Santos:** entendi.

**Raul Sobota:** só um ícone mais sutil do WhatsApp aqui em todas as telas. Eh, então ele nascia assim e depois ia para cá.

**Renan Santos:** Vamos começar assim,

**Gustavo Bertolino:** Eh, Ja.

**Renan Santos:** depois a gente testa alguma coisa diferente.

**Raul Sobota:** Pode ser.

**Renan Santos:** Isso já foi testado assim, né? O teste que você mostrou benar era desse modelinho,

**Raul Sobota:** Isso.

**Renan Santos:** né?

**Raul Sobota:** O teste de usabilidade foi assim.

**Renan Santos:** Tá, fechou. Vamos seguir então que já tá definido. Depois se você achar que vale testar alguma coisa diferente, a gente faz a B. Daí tenta para validar um pouquinho melhor. Daí você faz o mesmo teste que você fez habilidade com o cliente final, com AB e V clica, quem não clica, né?

  
  

### **00:28:40**

  

**Renan Santos:** Que é.

**Raul Sobota:** Boa.

**Renan Santos:** Então,

**Gustavo Bertolino:** E

**Renan Santos:** quanto tempo o preciso de ajuda ficaria ali?

**Raul Sobota:** Eu tenho que dar uma olhada aqui como que tava no teste, Renan, deixa eu ver aqui. Mas acho que era tipo, cara, coisa de 3 segundos, 5 segundos no máximo. Era mais para que desse para ler e já fechava o tempo da leitura. Mais uns segundos assim, acho que era 5 segundos, se eu não me engano. Eu vou ver aqui, eu já já falo. Mas pode,

**Renan Santos:** Segundo tá falendo, né?

**Raul Sobota:** deixa eu ver. Não sei se era 3 segundos. Vou puxar aqui.

**Renan Santos:** Qual mente marca a gente usa para saber tempo de leitura?

**Raul Sobota:** É,

**Renan Santos:** Tem uma zegrinha,

**Raul Sobota:** deixa eu ver aqui.

**Renan Santos:** né? Porque tem site que coloca lá 3 minutos de leitura, ele deve pegar quantas palavras tem e tal, mas aqui, pô, duas palavras que é dá para desconsiderar. 5 segundos seria bom já, né?

**Raul Sobota:** É, eu só não tenho certeza se é três ou se é cinco. 3 segundos dá para ler com certeza.

  
  

### **00:29:41**

  

**Raul Sobota:** Em acho que em um segundo você lê, né? Mas é mais para tipo, tá, não sumir, né? Tipo, acabou, o pessoal acabou de ler já some do nada. Então, dá esse delayzinho assim.

**Renan Santos:** Tá, vamos cinco, então. Se a gente achar que 10 é muito.

**Raul Sobota:** Pode deixar cinco. Enquanto isso eu vou vendo aqui no no mês aqui. Não tá entrando aqui, daí eu já confirmo para vocês. Mas acho que tá tá tranquilo.

**Renan Santos:** Senti, vai a V comunicação.

**Vinicius Rodrigues:** Pô, então você sentivo aí tá sentido colapsar o botão. M.

**Raul Sobota:** Tem isso, né? Tem isso também, essa atualização aí da do direcional,

**Renan Santos:** É assim, pensando em sentir, é o que o Ro falou, esse teste foi feito com outro contexto.

**Raul Sobota:** Eh,

**Renan Santos:** Isso é mais sutil. Se a gente quer incentivá, talvez o flutuante, por pior que tenha sido o benchmark dele lá, seja o que chama mais atenção, vai forçar talvez a pessoa ficar que mudar mais. Eh, eu começaria assim, só para ter, tá? Como já foi testado, a gente já incrementa.

  
  

### **00:30:41**

  

**Renan Santos:** Eh, e putz, vai ser muito mais fácil colocar no headerton do que qualquer outro posição, porque a não ser que seja 100% flutuante, aí é basicamente chamar ele vai flutuar por cima de qualquer coisa. Pode ficar em cima do botão, pode ficar em cima de qualquer coisa, não vai ter nenhum tratamento, porque eu vi que no teste você fez, tipo, esse filter ele é já é fixo embaixo, você colocou o botãozinho em cima do fter fixo.

**Raul Sobota:** Isso.

**Renan Santos:** Se a gente não for ficar entrando em detalhezinho desse em cada tela,

**Raul Sobota:** Uhum.

**Renan Santos:** é fácil fazer, tá? Com um botão por cima, só ele pode ficar por cima de alguma informação, tá?

**Raul Sobota:** Uhum.

**Renan Santos:** Eh, o flutuante, aliás, os dois, né? Flutuante e o futer. O futer, o problema é que ele não é padronizado, né? Cada tela pode ter um fluoter diferente, então nem consideraria como uma opção. É flutuante versus header. Aí o flutuante tem esse problema de talvez ficar sobre alguma coisa, tá? Como o do R já tá meio pronto, testado, começaria com ele e faz com esse molde.

  
  

### **00:31:28**

  

**Renan Santos:** Talvez, igual o Vini falou, nem colapsa, deixa sempre lá ou precisa da ajuda, até simplifica agora, depois a gente testa

**Raul Sobota:** É, com esse, acho que com essa, acho que bem lembrado, V assim, acho que com esse direcional agora de, cara, vamos conversão e vamos tentar passar por cima desse do self service assim mesmo. O importante é converter. Vamos assim. Eu mas eu valido com o Lucas ali, igual a Tati falou, só para confirmar e depois qual coisa entra como uma melhoria esse lance do colapsar.

**Mateus Alcova:** Ô Raul, qualquer coisa a gente pode ir também no header fixo, cara. E aí o WhatsApp vai tá fixo, né? Então, ele scrollou, a gente pode diminuir o header para ficar menor a altura dele, mas ele mantém fixo com o logo e o e o WhatsApp do lado scrollando ali, entendeu? Tipo,

**Renan Santos:** Colá quando esa daí,

**Mateus Alcova:** aí, entendeu?

**Renan Santos:** né?

**Mateus Alcova:** Ele tá sempre fixo em tela, podendo clicar, tipo,

**Raul Sobota:** O Header já ele ele já ele já tem esse comportamento ou não?

**Mateus Alcova:** não, não. Dependendo, cara, se eu não me engano, eu acho que não.

  
  

### **00:32:28**

  

**Mateus Alcova:** Deixa eu pegar um teste aqui. Eu acho que não,

**Raul Sobota:** Tá.

**Mateus Alcova:** tá?

**Raul Sobota:** Não, porque é uma boa mesmo e até É isso.

**Renan Santos:** Nunca reparei, mas eu acho que não também,

**Mateus Alcova:** Eu não tá.

**Renan Santos:** tá?

**Mateus Alcova:** Eu acabei de testar aqui. Não tá não.

**Erika Miwa Takahama:** Eh, eu só tenho um ponto sobre essa sugestão de deixar o radio fixo, eh, é que o footer já é fixo, né? Em devices menores, talvez a área de espaço ali no meio vai ficar muito pequena.

**Mateus Alcova:** É ótimo ponto, Erica. Por isso que eu comentei de deixar ele menor com scrollar, sabe?

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** Tipo,

**Erika Miwa Takahama:** tá.

**Mateus Alcova:** deixar ele fininho mesmo, até trocar o tirar o creditas, a palavra escrita e deixar o ícone só. Tipo assim,

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** uma animação que você scrola,

**Erika Miwa Takahama:** eu tenho de ver.

**Mateus Alcova:** ele sabe, colapsa e sei lá,

**Raul Sobota:** Ah,

**Mateus Alcova:** dá para brincar com essas coisas.

**Raul Sobota:** quando você quando você scrolla ele diminui o header.

  
  

### **00:33:11**

  

**Mateus Alcova:** Isso.

**Raul Sobota:** Isso. Ah,

**Mateus Alcova:** Dá para fazer algo desse tipo.

**Raul Sobota:** isso é legal.

**Renan Santos:** Mas aqui Vai diminuir quanto esse header? Porque, cara, ele já é muito pequeno já.

**Raul Sobota:** É,

**Renan Santos:** Não tem o que diminuir.

**Mateus Alcova:** Tirar pelo de ovo aqui.

**Renan Santos:** É só logo. Você vai ganhar cinco pixel ali,

**Raul Sobota:** é, tem isso.

**Renan Santos:** 10 pixel. Vamos de botãozão fixo para simplificar o escopo. Aliás, confirma com o Lucas lá o que você ia confirmar, eu acho. Porque daí, Tati, eh pensando em incentivo ou eh a gente incentiva uma coisa só. Se a gente for, ah, tá certo? É que ela mandou ali, tipo, os dois seguindo a prioridade de outerviço, mas daí então é outro serviço. Isso é prioridade de outerviço. E a o agente vem depois, né? Aí eu concordaria e deixar que falou, mas sutil, tá?

**Raul Sobota:** E outra, acho que a gente tá tá é uma hipótese, a gente não sabe se só porque a gente colocou isso, todo mundo vai começar clicar e já vai direto pro whats.

  
  

### **00:34:07**

  

**Renan Santos:** Sim,

**Raul Sobota:** Cara,

**Renan Santos:** exato. Então eu começaria com ele aí. Faz a B depois se D que não tá aqui do clique,

**Raul Sobota:** é exato.

**Renan Santos:** repensa. Vamos fazer esse modelinho que você propôs mesmo. Então ali deixa inteiro, 5 segundos depois fica só o ícone do WhatsApp.

**Raul Sobota:** Uhum.

**Renan Santos:** Só que isso vai acontecer em cada tela,

**Raul Sobota:** Fechou.

**Renan Santos:** né? Toda hora que trocar de tela vai aparecer. Acho que não é um problema, tá? Mas só um ponto. né? Quando trocar de tela, vai recarregar um header, ele vai contar 5 segundos de novo e fechar de novo.

**Mateus Alcova:** Não, a gente tá indo pro caminho de estado global entre aplicações. Já stories aí, ó.

**Renan Santos:** Vai botar no storage.

**Mateus Alcova:** É, velho. Pensei nisso agora. Já tava pensando nisso agora já, infelizmente.

**Renan Santos:** Então eu nem sei se é ruim, porque você você reincentiva o tempo todo ali,

**Mateus Alcova:** Não é front end ali.

**Renan Santos:** mas talvez fique estranho.

**Mateus Alcova:** É exato.

  
  

### **00:34:53**

  

**Mateus Alcova:** A gente pode testar algo, he? Так.

**Gustavo Bertolino:** E esse botão, ele depende de uma integração ali com algum alguma plataforma do tipo, se ficar indisponível a conversação via WhatsApp e como que ficaria a exibição do botão?

**Renan Santos:** Acho que ele mantém, né? Não muda nada.

**Mateus Alcova:** Aí acho que é no próprio WhatsApp mesmo, Gu, que é uma mensagem de instabilidade. Daí acho que é a própria automação, deveria ter sua própria mensagem, eu diria, sabe?

**Gustavo Bertolino:** Mhm.

**Mateus Alcova:** Tipo, pô, não consigo te atender agora. Você tá na fila 1000, sei lá.

**Renan Santos:** Aí você disse a mensagem chegar para Iar não responder.

**Gustavo Bertolino:** Não, do tipo, eu aperto o botão, quando eu aperto o botão, eu vou direto para essa tela do WhatsApp. E qual que é a integração que tá ali por trás dos panos? A gente tá chamando uma API do WhatsApp ou a gente tem alguma interface aqui da Credit?

**Renan Santos:** Não, cara. Você abre, você abre uma aba nova rlweb.com/ com/ interrogação 100 de cabeça e o número da pessoa mais uma interrogação depois em texto.

  
  

### **00:35:59**

  

**Gustavo Bertolino:** Ah.

**Renan Santos:** É um web mesmo. Aí o que o que a integração está dizendo o próprio WhatsApp fil, se você abrir esse web num computador que tem WhatsApp, ele já interpreta e abre o aplicativo. E se for no celular, mesma coisa, ele já interpreta e abre o aplicativo.

**Gustavo Bertolino:** Ah,

**Renan Santos:** Se a pessoa não tiver WhatsApp nem nada,

**Gustavo Bertolino:** tá.

**Renan Santos:** daí ele vai pro web normal, fica no próprio navegador e ele tem que clicar lá. Acho que para é igual se você tiver o WhatsApp web daí.

**Gustavo Bertolino:** Não entendi. É, é a própria, a própria plataforma do WhatsApp depois que vai ser chamado alguma coisa do do nosso lado aqui, né?

**Renan Santos:** É, mas do nosso lado não chama nada também não.

**Gustavo Bertolino:** ou a gente não

**Renan Santos:** A gente vai responder o WhatsApp. A, ó, o cliente vai mandar mensagem, vai chegar no telefone lá do comercial,

**Gustavo Bertolino:** isso.

**Renan Santos:** a IA passa a responder ele na na mensagem. A gente não precisa falar nada para não precisa passar na minha informação. Ela vai identificar a, vai identificar step, não tem integração nossa com A nesse caso aqui, tá? É só um botão que abre uma aba nova com o RL do WhatsApp.

  
  

### **00:36:58**

  

**Renan Santos:** Resumindo bastante assim, aliás, nem tô resumindo, cara. É literalmente X.

**Gustavo Bertolino:** É, eu quis dizer que tem conversação, tem integração com a gente depois que essa tela do WhatsApp já foi aberta, depois que a integração com o WhatsApp já já foi feita.

**Renan Santos:** É, aí é WhatsApp cual não é não é no nosso scope. Boa. Vamos então de 5 segundos e colapsa. Pode ser? Ou você prefere confirmar com o Lucas lá, com Pilha? Acho que a opção é deixar fixo. no header ou fazer essas de palapsar. Eu abriia só essas duas para

**Raul Sobota:** É, eu acho que header que a gente bateu, né? Acho que é mais assim, COP, daí eu vou validar ali com ele se é se precisa de ajuda mesmo, mas isso aqui acho que é mais tranquilo e se colapso ou não.

**Gustavo Bertolino:** Eu

**Raul Sobota:** Acho que essa que é a questão, porque talvez, né, com essa nova abordagem aí de querer ser mais agressivo nessa levar pro agente, eles queiram deixar sempre aberto. Mas daí depois eu aviso vocês, hein, eu tenho um papo daqui a pouco com eles, daí eu já vejo isso.

**Renan Santos:** beleza.

  
  

### **00:37:58**

  

**Gustavo Bertolino:** deixaria o negócio meio que,

**Renan Santos:** Fechou.

**Gustavo Bertolino:** sabe, piscando.

**Mateus Alcova:** Ah, o cara vai dar out F4.

**Renan Santos:** Fazer o boto bota o marqu lá ficar passando ali, ó.

**Gustavo Bertolino:** Ah.

**Renan Santos:** O WhatsApp com ó geração tem que conhecer o marqu também. Não podemos deixar o nome dele. Eh, fechou. Então, nesse assunto, tá, foi mais longo do que eu imaginava, mas pelo menos a gente já tirou todas as dúvidas aqui. Aí tem um ponto aqui, tá? A gente ia falar do esquema de lápis lá, perfis e tal, eh, mas acho que é pouco tempo aqui esses 20 minutos, tá? Não sei, Renato, você quer trazer aquele ponto que a gente tava discutindo lá com o Kauan pra gente falar aqui? E eu posso ver se o consegue entrar e se ele tiver disponído.

**Gustavo Bertolino:** Pelo pelo que eu vi, ele remarcou lá a reunião.

**Renan Santos:** Mas é, ele remarcou porque a gente não ia conseguir naquele horário, mas se a gente conseguir bater aqui em 20 minutinhos, acho que Ou você prefere falar mais tarde mesmo, né?

**Renato Filippelli:** Acho que pode ser.

**Renan Santos:** Pode ser aqui.

  
  

### **00:39:02**

  

**Renato Filippelli:** Oi,

**Renan Santos:** Eu vou ver se ele consegue entrar, mas a gente já pode começar se quiser. O Cau já tem o contexto, se quiser ir passando o contexto do que que era a conversa ali. Eh, aí aqui acho que Érica e Raul é opcional daí, tá? Se quiserem continuar para discutir também, mas é mais técnico daí o que a gente pode tratar, né?

**Gustavo Bertolino:** É, deixa eu só perguntar uma coisa que aí envolve a o Raul.

**Renan Santos:** à vontade para

**Gustavo Bertolino:** Aquela tela, aquela questão lá do da notificação, caso o cliente tenha IQ lá na tela de revisão, a gente vai eh falar agora também no nessa reunião, nessa nesse refinamento ou a gente fala assim. Aí, Renan, até pergunto para você que a gente questionou isso mais cedo, né?

**Renan Santos:** Foi mal, cara. Eu tava escrevendo, eu achei que a pergunta não era para mim.

**Gustavo Bertolino:** Lá na eh tem aquela a gente precisa tomar um

**Renan Santos:** Eh,

**Gustavo Bertolino:** uma decisão sobre aquela tela de revisão, ter a notificação, se o cliente tem IQ ou não.

**Renan Santos:** ah,

**Gustavo Bertolino:** E como que isso vai ficar?

**Renan Santos:** boa, boa. Acho que é mais,

  
  

### **00:39:59**

  

**Gustavo Bertolino:** Como e como que isso vai ficar isso?

**Renan Santos:** é mais layout, né, que a gente tava na dúvida, mas existia, existia dúvida se ia ser necessário ou não. Tá aí, Renan que dar o contexto, foi uma sugestão da Bruna lá de Erika gente se resguardar em relação ao cliente, na visão dela, tá? eh se resguardar em relação ao cliente ser cobrado pro IK depois assinar o contrato. Porém, como não vai cair dinheiro nenhum para ele, a gente não vai seguir com contrato enquanto ele não mandar o IQ pra gente, vai ter essa trava de solicitar o IQ. Yeah. Não tem muito o que ele reclamar ali, sabe? Não é um contrato fechado, vai ser só uma frustração, talvez, tá? Aí eu não sei se vale um estudo aí para ver se te coloca ou não coloco esse essa essa mensagem em tela

**Raul Sobota:** Acho que foi um pouco do que a gente discutiu no imperson lá, né?

**Renan Santos:** também.

**Raul Sobota:** É mais essa questão da da frustração, eu acho, porque a gente tá falando ali que tem que descontar tanto da pessoa, mas depois se tiver IQ vai descontar ainda mais, porque a gente não consegue informar nesse momento o valor exato,

**Gustavo Bertolino:** Valor.

**Raul Sobota:** né?

  
  

### **00:41:00**

  

**Renan Santos:** Isso dá para ser meio aberto assim, tipo, a gente só mostra para quem tem, mas fala, se houver financiamento ativo, esse esse valor será debitado,

**Gustavo Bertolino:** M.

**Renan Santos:** sabe? Como se fosse uma mensagem que aparece para todos.

**Raul Sobota:** Ah,

**Renan Santos:** Pode ser alguma coisa assim também.

**Raul Sobota:** como se Mas acho que a gente precisa, eu e acho que a gente precisa, acho que olhar com calma. Eu vi que você tinha me mandado lá, mas eu não tinha parado para para ver no detalhe.

**Renan Santos:** É por isso que eu até falei de criar tesque, cara. Não sei como é que vocês estão usando board aí,

**Raul Sobota:** Aham.

**Renan Santos:** porque senão a gente não tem muito tracking de porque eu, cara, eu vou jogando coisa, eu falo:"Putz, é com a Erika, faz isso aqui, fica no slack lá, só sabe,

**Raul Sobota:** Não,

**Renan Santos:** é legal começar a registrar talvez em bord."

**Raul Sobota:** vamos criar assim e eu puxo com a ali uma agenda pra gente fechar isso daí, pra gente pensar no que no que fazer.

**Renan Santos:** Boa, fechou. Eh, hoje já vai entrar aqui. Eu queria mostrar primeiro a solução. Você tem, aproveitando, tá aí, você tem fácil fma?

  
  

### **00:41:52**

  

**Renan Santos:** de do backoffice lá para descartar a proposta ou se

**Erika Miwa Takahama:** Tenho só um segundo,

**Renan Santos:** tiver na no se tiver no épico também estão

**Erika Miwa Takahama:** vou mandar aqui no chat.

**Renan Santos:** bom. Valeu, tão dando contexto que já já entrou, a gente tem uma uma feature nova que a gente vaientar no BOS para descartar lá, só que ele é um descarte paliativo, tá? Porque a gente ainda não tem uma estrutura de descarte estruturada na LA, especificamente da LA. Então, passando aqui o que seria, a gente teria aqui um botão para descartar, parecido com o que a gente tem lá nas propostas já, né? Vai escolher um motivo do descarte e um texto que vai para as notas ali. Eh, mesmo molde, tá? Vai ter um motivo, quando selecionar o motivo, aparece um texto preenchido automaticamente, a pessoa pode editar e o que ela confirmar aqui vai para as notas. Eh, então que exemplo, selecionou motivo, selecionou comentário, depois de salvar, aqui não mostra, né, mas vai ficar comentado lá na na nas notas lá e a opção de caso dê algum erro aqui. Então, a gente tem essa demanda aqui. O Renato trouxe um ponto daí da gente talvez eh usar a estrutura de decisão assistida, criar uma step específica ali para decisão assistida, só para registrar, porque daí fica ficaria registrado esse descarte, não só nas notas, né, como é a proposta aqui,

  
  

### **00:43:28**

  

**Renan Santos:** M. ficaria registrado em uma decisão assistida, só que não que a pessoa vai de fato atuar nessasão decisão assistida. Acho que seria automático, né, Renato, pela ideia lá. Aí se quiser detalhar um pouquinho qual foi a tua ideia, eu vou abrir aqui o o aqui,

**Renato Filippelli:** Ah, você vai abrir. Boa.

**Renan Santos:** ó. É isso aqui.

**Renato Filippelli:** Boa. Hoje a gente tem o fluxo ali de análises dentro da LAP e ela funciona justamente para cenários onde a gente quer que uma operação seja aberta e analisada. pensando nesse fluxo de descarte, a gente poderia reaproveitar ela no na criação dessa desse descarte, como o Renan mostrou ali, já fazer essas operações de criar a análise e finalizar a análise com motivo de rejeição. Usando essa estrutura que a gente tem, a gente ganha o benefício de usar análisis reasons, que a gente conseguiria parametrizar lá todos os motivos de descarte. E o orquestrador ele já entende isso como um status final. Na verdade, talvez a gente precisa só incluir esse step novo para ele identificar que ele precisa terminar a LAP. Eh, em resumo, é isso que eu trouxe provocação ali pro pro Kauan, porque a gente tava querendo abrir análises reason para outras categorias.

  
  

### **00:44:34**

  

**Renato Filippelli:** Não fez muito sentido para mim. Pensando num end to end com pouco investimento, acho que a gente consegue fazer essa abordagem. Aí vem uma provocação que talvez até encurte esse caminho aqui. Eh, Renan, cometou paliativo, a gente precisa cadastrar o motivo em base de dados ou poderia ser no BFF, um texto puro lá por enquanto, até ter a solução final. Aí uma pergunta mais em qual Eh

**Renan Santos:** A solução paliativa não precisa gravar em base. Eu preciso só ter essa informação assim, eu preciso ter gravado em algum lugar, preciso saber, ter um histórico disso, tá? Eu não preciso no paliativo que isso seja num campo óbvio, vamos dizer assim. Então eu não preciso ter um campo na láp descard reason e lá tá anotado reason hoje, mas eu preciso ter em algum lugar que eu consiga voltar nessa lap e saber porque que ela foi descartada. Então por isso que a ideia era no notas, tal, a gente não salva, não registra em nenhum lugar eh o reason específico que foi selecionado ali, mas eu coloco nas notas qual foi o motivo a partir do texto, né? Eu consigo fazer um uma engenharia reversa ali para saber qual que era o resum naquele momento

**Renato Filippelli:** Tá, mas desculpa, dando mais uma volta para trás, a gente precisa ter o reason em algum sistema.

  
  

### **00:45:50**

  

**Renan Santos:** paraa definitiva. Sim, cara, eu deveria ter esse reason de algum sistema, até porque isso não para aqui, né? Quando eu quando eu descartar uma proposta, eh, dependendo do motivo do descarte, eu tenho uma block list, pessoal chama lá, ó, se é um descarte por fraude, esse lead entra numa block list, eu não deixo mais ele criar leads. Eu vou ler essa blockist lá na criação de leads também, que é o que a gente chama de embargo. Eh, pode ser que o lead nunca possa ser criado, pode ser que o lead não pode, a pessoa não pode criar para aquele meso CPF com uma proposta por X dias. Eh, então tem esses dois cenários de eh absoluto e relativo ali, né? o absoluto nunca vou aceitar esse demais. E tem até um cenário de outras de outras beus também, né, para acreditaria mais. E tem o cenário de temporário, a pessoa tem uma um um dardo temporário ali, tá? Eh, então assim, para essa definitiva em que eu vou ter uma blocklist e tudo mais, o ideal seria eu registrar esse reason e eu saber quais reasons tem eh alguma regra de blocklist associadas com ele. Eh, pode ser que nesse modelo aqui que a gente tá fazendo, que é o comercial descartando, eu nunca tenha uma opção que um comercial descarte seja fraude, por exemplo.

  
  

### **00:47:03**

  

**Renan Santos:** Sempre essa decisão de fraude teria que passar por risco, formalização, alguma coisa assim, por crédito, sei lá, por uma outra etapa, tá? Então a gente não tem muito essa essa visão ainda, tá? Eh, mas assim, essa entrega paliativa tá em CJ Tools. A estrutura de descart é aqui de orcestra. A gente só não queria trazer para cá ainda o a estrutura completa, tá? Eh, então por isso que tem essa ideia do paliativo. O paliativo hoje é porque o comercial vai passar a atender mais os clientes, tá? Eu preciso ter uma opção de descarte viável para eles ali nesse modelo em que eu não tenho eh decisão assistida, que é o modelo que a gente tá seguindo lá, tá?

**Renato Filippelli:** É, minha dúvida é se a gente pode de fato marcar a LAP como descartada e salvar em notas ou a gente precisa ter esse rastreamento, sabe? Eu entendo que essa solução aqui não é complexa, mas ela já abrange esse talvez end to end em políticas via driver, sabe? porque já vai tá tudo materializado. Aí eu só queria entender o que que faz mais sentido e até abrir para dúvidas aí do pessoal que participou mais dessa conversa. Eu peguei isso aqui em uma PR, tá gente?

  
  

### **00:48:02**

  

**Renato Filippelli:** Foi só isso. vi no meu e-mail uma PR, fui atrás e comecei a a discutir sobre

**Gustavo Bertolino:** É porque o problema é atrelar uma tarefa. com essa com essa com essa funcionalidade de descartar a lap, né, e também criar um step de descarte, né, pelo que eu entendi.

**Renan Santos:** É porque para criar para criar tarefa tem que ter a step,

**Gustavo Bertolino:** Por que que eu preciso amarrar essas coisas?

**Renan Santos:** né, hoje.

**Gustavo Bertolino:** É, por que que a LAP não pode ter um campo onde ele armazena esse motivo do descarte? Porque é relacionado a à LAAP, não é relacionado a a uma tarefa.

**Renato Filippelli:** análise, né? Na verdade,

**Gustavo Bertolino:** essa essa essa necessidade.

**Renato Filippelli:** alguém fez alguma análise e precisa descartar. Essa minha provocação e hoje a gente já tem estrutura para isso. Querendo ou não, comercial tá fazendo uma análise, ele tá olhando o lead e vai fazer alguma coisa em cima do lead, né? É mais esse contexto que eu trouxe, sabe?

**Gustavo Bertolino:** Então,

**Renato Filippelli:** E hoje a gente já tem estrutura para isso.

**Gustavo Bertolino:** certo.

**Renato Filippelli:** Seria de fato ter um step solto ali para ele ser um terminal,

  
  

### **00:48:56**

  

**Gustavo Bertolino:** Aí é o que me

**Renato Filippelli:** sabe?

**Gustavo Bertolino:** gera, o que me, o que me o que me gera estranheza é ter um step do tipo Scart ou Long application, não sei como que ficou o nome ali.

**Vinicius Rodrigues:** O gap que queremos resolver é que a gente quer identificar o motivo pela qual lá foi descartada, porque da forma a que tá, ela descartaria, a gente não saberia o motivo.

**Renan Santos:** Ja. Isso que eu vou ter aqui uma lista de motivos.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Eh, eu vou selecionar e fazer o descarte aqui. O que eu conseguiria identificar aqui não tem a nota de exempa identificar aqui é nas notas qual foi o motivo do descarte. Na verdade, o que eu preciso é só descartar hoje, tá? O motivo é um combo aqui que a gente trouxe, né? Porque para eu não descartar aleatoriamente, eu preciso ter alguma informação do por que foi descartada a lápid para poder ter algum rastreio, tá? Eh,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** e esse rastreio não é nem auditoria, né, nem nada do tipo assim,

**Vinicius Rodrigues:** Não,

**Renan Santos:** tipo,

**Vinicius Rodrigues:** perfeito.

**Renan Santos:** é, se for revivido, eu sei porque que ele foi descartado anteriormente,

  
  

### **00:50:02**

  

**Vinicius Rodrigues:** Ah,

**Renan Santos:** sabe? Mais esse histório.

**Vinicius Rodrigues:** como a gente tinha na esteira antiga, na estera antiga a gente tinha estrutura de descarte que trazia junto ali o motivo pelo qual ele foi descartado. Então, era baseado nisso que a gente tinha as regras de revive e tudo mais. Aí uma provocação, tá? Eh, eh, derivando do que o Gu falou, eh, a gente poderia é só estender a estrutura de descarte pro descarte também passar a apontar para um reason. Ou seja, o reason ele ia ele ia ele ia ser ele ia ser usado tanto para as tarefas como também para essa estrutura de descarte. Inclusive, eh, quando a gente rejeitar através de de uma tarefa comercial, esse reason poderia ser propagado para essa estrutura de descarte, sabe? Então, a gente não precisaria criar uma tarefa comercial só para ter a marcação da razão. A própria estrutura de descarte já teria uma referência para isso.

**Renan Santos:** Boa. Até um ponto aí, tá? Que eu mandei agora ali. Eh, isso aqui já seria na estrutura de análises reason lá, tá?

**Vinicius Rodrigues:** E exato,

**Renato Filippelli:** Acho que o ponto é esse,

**Vinicius Rodrigues:** a gente tá preocupado onde amarrar,

  
  

### **00:51:02**

  

**Renan Santos:** So

**Renato Filippelli:** gente.

**Vinicius Rodrigues:** né?

**Renato Filippelli:** Análisis reason. Hoje tá chumbado isso no domínio. Análisis reason. Ele é filho de análise. Se a gente quer criar alguma coisa por fora, a gente precisa evoluir esse modelo.

**Gustavo Bertolino:** Não,

**Renato Filippelli:** Hoje ele tá associado a análises

**Gustavo Bertolino:** mas lá em Não, mas não necessariamente, porque lá na estrut ele existe como superrecurso, ele tem uma amarração, porque a para toda análise é salvo um análise de reason, um ID,

**Renan Santos:** acho que é só pelo nome aqui,

**Gustavo Bertolino:** né? reason ID,

**Renan Santos:** no caso, né?

**Gustavo Bertolino:** mas ele não tem amarração nenhuma com análise. É que é é a análise que acaba se amarrando com o motivo sempre, mas o o recurso, o subrecurso análisis reason, ele é ele é independente. qualquer outra estrutura, qualquer outro subrecurso pode utilizá-lo também, referenciando ele.

**Renan Santos:** Boa. Mas mais ou menos, tá? Ele não é necessariamente amarrado com análises além do nome, nome, análise de vez, beleza, mas ele não é necessariamente amarrado, mas ele foi feito para lá, tá?

  
  

### **00:51:56**

  

**Renan Santos:** Então hoje cada análise, por exemplo, tem uma step que eu marco ali, uma step de backofice, que eu marco para aquela análise para poder ter um filtro. Eh, aqui eu não teria uma step de backf para colocar, tá? Inclusive, é uma coisa que a gente discutiu lá, seria um uma a evolução ali para ele ser global,

**Gustavo Bertolino:** Isso aí.

**Renan Santos:** genérico, ser opcional, campo de de tarefa, enfim, eu preciso de alguma forma identificar que para vir aqui ele não tá associado com uma tarefa, tá?

**Renato Filippelli:** Então é para mim

**Renan Santos:** ou dá um nome diferente.

**Gustavo Bertolino:** Isso aí é porque lá tem essa amarração

**Renan Santos:** Dá um nome diferente. é categoria o nome lá do cantão.

**Renato Filippelli:** Так.

**Gustavo Bertolino:** de step com categoria do da análise do do motivo. E aí, Atualmente isso tá realmente eh amarrado mesmo. A ideia seria tipo flexibilizar a o cadastro de de motivos e flexibilizar o que eu posso colocar de categorias ali, né, para não ter justamente essa amarração com análises.

**Renan Santos:** Isso.

**Renato Filippelli:** É,

**Renan Santos:** Obrigado.

**Renato Filippelli:** acho que a gente tá alterando muita coisa para ser um um paliativo.

**Renan Santos:** Ah, não é muito,

  
  

### **00:52:50**

  

**Renato Filippelli:** Então eu tentaria

**Renan Santos:** né, cara? Porque na prática eu não vou nem alterar o análisis lá,

**Gustavo Bertolino:** Ah.

**Renan Santos:** tá? Eu só preciso que o category ele já aceita porque ele não é número.

**Kauan Takeda:** Угу.

**Renan Santos:** Eu vou ter que colocar um nome diferente dele que não seja uma step.

**Gustavo Bertolino:** É o o que aí o que que eu que eu alertei pro pro Kauan Kaua, ó, flexibilizar, mas tipo, eh, se a gente colocar como string, tem esse risco de poder ser cadastrado qualquer coisa lá e isso acaba sendo ruim também. Tipo, aí a gente passa a ter um campo que qualquer coisa aqui que você que você cada qualquer cadastro que você fizer de motivo, você pode colocar qualquer coisa lá no category. Aí eu também eu acho que tem que ter um um cuidado ali de analisar certinho para ver se isso é um bom caminho.

**Vinicius Rodrigues:** Desculpa, só um ponto aqui. É o o Renato comentou que é essa é uma solução paliativa,

**Kauan Takeda:** Ка.

**Gustavo Bertolino:** Bom,

**Vinicius Rodrigues:** pô.

**Gustavo Bertolino:** paliativo era só fazer a coisa no fronto, sem sem o back endro, pelo que eu entendi do paliativo. Aí num trabalho subsequente teria toda essa estrutura do análisis reason servindo esse essa nova tarefa que o Renato propôs.

  
  

### **00:53:54**

  

**Renan Santos:** É, mas não seria 100%, tá? A ideia já era usar o a tabela de análisis reason para ter as razões ali. Quer dizer,

**Vinicius Rodrigues:** B

**Renan Santos:** a gente usaria a estrutura de análisis reason até se se você tiver que aquele desenhinho que a gente fez lá dos do do output, né, que que a gente usaria, mas é quase tudo lá, cara. Acho que o que a gente não teria o category, só que é o único que que a gente achou que era string, né? Então, mas sendo enumu, teria que incluir no enum.

**Kauan Takeda:** É qual desenho?

**Renan Santos:** Não é desenho, é o aquele retorno do da lista de campos lá do do análisis reason.

**Kauan Takeda:** Ah, tá.

**Renan Santos:** A gente tinha você tinha pego de um get que você fez lá, acho que só para ter um exemplo mais claro, tá? Mas a única mudança seria no próprio catégre, tá? todos os outros campos seriam preenchidos praticamente com a mesma informação que é preenchido lá pro paraas tarefas, eh, que é o internal description, que é esse texto que aparece aqui. O title é esse título aqui, que é o nome carro em nome de terceiro que tá aqui. Eh, carro em nome de terceiro, o texto.

  
  

### **00:54:59**

  

**Renan Santos:** Boa. Então, seria o title, o producte. É o mesmo. AT type a gente usaria o rejected, que é sempre rejeição. Category, é o que é o problema aqui, tá? Resolution type sempre interno, porque nesse caso aqui é descart ou acho que tá até ali discard. É que esse aqui é é bom, enfim, interno script externo descrip. Esse aqui, se eu não me engano, é o antigo lá, né, Kauan? Que era aquele do você tinha pego o primeiro lá, né? Ele tava tava um pouco diferente do retorno oficial lá, mas enfim. É,

**Kauan Takeda:** Ah,

**Renan Santos:** resumido é isso,

**Kauan Takeda:** é o interno e external,

**Renan Santos:** tá?

**Kauan Takeda:** né? M.

**Renan Santos:** É, mas não tem problema, a gente usaria o internal description aqui, que é o textinho que vai ali, tá? O único ponto é que o category, que não é uma regra, né? Daí é o que a gente que eu falei lá, Renato, que acho que é a única amarração que tem com analisismo isso, tá? Todo categor ele é uma tarefa de backofice, porque tem essa eh influência ali do do análise tem uma tarefa de backofice,

  
  

### **00:55:47**

  

**Gustavo Bertolino:** É, ele ele tem amarração com os steps e e com o nome ali

**Renan Santos:** tá?

**Gustavo Bertolino:** com o é com o nome da de uma de uma tarefa. Então é essa amarração que acaba impedindo que a pessoa cadastre um motivo com uma outra categoria.

**Renato Filippelli:** E se em algum momento a gente precisava plugar uma política alguma tarefa para quem o Marcial descartou por algum motivo ter que ter uma avaliação,

**Renan Santos:** Não sei se eu entendi eh uma política Ка.

**Renato Filippelli:** tipo, não efetivar um descarte, mas ter uma aprovação ou alguma coisa por detrás que aí de fato efetiva esse processo.

**Gustavo Bertolino:** Não, mas aí a gente vai ter um step que aí dentro desse step a gente pode condicionar ele a criar uma tarefa, né? Igual é feito pros outros já.

**Renato Filippelli:** Então aqui a ideia é a gente já deixar estruturado no no orquestrador.

**Gustavo Bertolino:** Угу.

**Renan Santos:** Estant nos outros produtos tem algo assim, tipo, está chutando com base em alguma coisa que pode acontecer, né?

**Renato Filippelli:** É,

**Renan Santos:** ou tem alguma coisa do tipo já hoje que poderia acontecer isso. Tipo, eu eu tô falando com o cliente, cliente falou:"Ah, não quero seguir a taxa tá muito alta, por que que eu rodaria uma análise nesse caso?""Eu vou descartar o L,

  
  

### **00:56:59**

  

**Renan Santos:** vou colocar lá:"O cliente achou que o valor tá muito alto e quis descar, quis não quer seguir." Aí que tá risco,

**Renato Filippelli:** mas e se ele fala que é risco?

**Renan Santos:** descarte comercial não entra risco, tá?

**Renato Filippelli:** Mas vai ter opção ou não vai ter?

**Renan Santos:** Talvez tenha, mas aí seria não pro time comercial. Hoje a gente tá incluindo só opções que o comercial já pode escolher lá no MDO, na antiga. São opções mais comuns para atendimento comercial. A gente pode alimentar isso aqui depois com opções de descarte para outras outras áreas. Só que essas outras áreas elas atuam obrigatoriamente por tarefas, análise do risão, desculpa, análises lá, né? Tarefas de decisão assistida. Aí no caso deles não é necessário, porque aí sim, eles têm as tarefas lá para ter a análise marcada, tá? Mas o que eu imagino pro futuro é a gente ter uma marcação da LAP mais clara do porque que a LAP foi descartada, descard coisa assim. E quando for uma um descarte lá de análises, por mais que esteja registrado no análises, a gente copiaria para lá. Eu sei que teve uma análise lá que descartou, aquela análise específica foi a que descartou a lap.

  
  

### **00:58:05**

  

**Renan Santos:** Eu vou copiar aquela aquele análise reason pro discard reason da lap, sabe? Mas o o reason em si, ele pode ser o mesmo. A gente pode usar um a estrutura hoje, né? Isso que imagino para futuro, tá? Mas a gente tem que discutir se faz sentido campo na lap para isso.

**Gustavo Bertolino:** É,

**Renan Santos:** Sim,

**Gustavo Bertolino:** é duplicar dessa maneira,

**Renan Santos:** toda a estrutura ali.

**Gustavo Bertolino:** como você tá falando aí, talvez a gente tem que avaliar mesmo se faz sentido ou não, tá? Porque se o se lápis foi descartada por uma tarefa, a gente já consegue eh o o nosso fluxo já é apto a saber qual que é a tarefa que gerou esse descarte.

**Renato Filippelli:** É, e tem as auditorias ali por trás também, né, de quem descartou, enfim.

**Gustavo Bertolino:** Não não precisaria replicar para um campo ali da Lap o motivo, esse motivo do descarte, sendo que já tem a estrutura ali de qual foi a análise, qual foi a tarefa e o o motivo correspondente ali, que é um que foi um motivo de descarte, né?

**Renato Filippelli:** É, o menos pior para mim seria usar o a estrutura de análises, pessoal. Mas ainda tenho dúvida se se é ali que deveria estar.

  
  

### **00:58:59**

  

**Gustavo Bertolino:** Hum, eu acho que não precisa dessa estrutura.

**Renan Santos:** Mas cara,

**Gustavo Bertolino:** Eu acho que poderia ter simplesmente a flexibilização desse campo aí e a gente usar

**Renan Santos:** ó,

**Gustavo Bertolino:** o o análisis reason para popular o a lap diretamente ali,

**Renan Santos:** mas penseando no que você trouxe,

**Gustavo Bertolino:** dado que é uma

**Renan Santos:** Gustavo. É, se eu tenho essa estrutura aqui que não tá numa análise e eu vou descartar e eu quero registrar ele de uma forma mais estruturada, que não seja só nota,

**Gustavo Bertolino:** pronto.

**Renan Santos:** eh, não faz sentido eu ter um campo descard reason genérico da LAP, onde eu vou preencher isso aqui e quando for descartado por outro fluxo ficar só na análise. Eu deveria ter uma fonte na verdade única. Aí você, pelo que você falou, eu já o caminho que o Renato trouxe já faria mais sentido. Se todo descarte tem que ficar numa análise, eu deveria gerar uma análise aqui também. Aí, aí o fluxo que o Renato trouxe faz sentido, tá? Mas eu não acho. Para mim a Lap deveria ter o central dela,

**Gustavo Bertolino:** Não.

**Renan Santos:** tá? E aí a Lap você precisa falar de a verdade, seja uma análise vindo daqui do descarte manual, descarte, até um exemplo, tá?

  
  

### **00:59:56**

  

**Renan Santos:** A gente tem o descarte por desistência lá, por tempo. Esse descarte por tempo eu não colocaria numa análise reason para gerar um descarte para ficar lá registrado,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** mas a LAP deveria saber que ele foi descartado porque me inspirou a proposta por coisa assim.

**Gustavo Bertolino:** É,

**Renan Santos:** Então,

**Gustavo Bertolino:** eu só pontuei a questão que se é se ocorre hoje um descarte pelo análise por uma tarefa, ele sempre vai ter registrado ali o motivo que gerou esse descarte, entendeu?

**Renan Santos:** perfeito.

**Gustavo Bertolino:** Nesse caso, agora se é um descarte fora do decisão assistida, fora da das tarefas, aí tudo bem. Aí parece fazer mais sentido mesmo gravar nesse outro campo.

**Renan Santos:** É, é que daí eu fico com duas fontes da verdade, cara.

**Gustavo Bertolino:** É,

**Renan Santos:** Se eu não for replicar o que foi feito no análise,

**Gustavo Bertolino:** entendi,

**Renan Santos:** o campo vai ficar vazio para aquele descarte da lá,

**Gustavo Bertolino:** entendi.

**Renan Santos:** sabe?

**Gustavo Bertolino:** Talvez para,

**Renan Santos:** F1 L.

**Gustavo Bertolino:** talvez para ter essa consistência de ter uma fonte única, sempre replicar lá pro campo de motivo do descarte dentro da lap, né, diretamente ali, tipo, ela passa a ter um status de descarte e também o motivo.

  
  

### **01:00:48**

  

**Gustavo Bertolino:** M.

**Renan Santos:** Isso. Mas então aqui acho que resumindo pra gente fechar, acho que Renato para agora talvez eu não faria desse formato, porque eu pelo menos eu não tô convencido de que é a melhor opção a princípio. Eh, a não ser que a gente decida que o definitivo vai ser isso, tá? Todo descarte sempre vai ter uma análise associada, mesmo com futuro. Daí eu concordo que a gente pode fazer,

**Renato Filippelli:** Sì.

**Renan Santos:** mas acho que depende de uma discussão mais ampla aqui. Eh, e sobre considerando que a gente não seguiria com esse modelo,

**Renato Filippelli:** Eu

**Renan Santos:** a gente seguir só com o o paliativo aqui, que é o front e tal, mas já usando o análisis reason, tá? Para cadastrar as razões lá.

**Gustavo Bertolino:** M.

**Renan Santos:** Zo. OK, eu pegar o category, que hoje é um enumir o enum lá que não seja uma step.

**Renato Filippelli:** acho que não, porque ele tá hoje amarrado nesse cenário. Eu não sei qual que é o impacto que ele pode ter de não estar amarrado nesse cenário.

**Gustavo Bertolino:** É,

**Renato Filippelli:** Acho que avaliar.

**Gustavo Bertolino:** eu eu acho que não

**Renato Filippelli:** Por isso que acho que a estrutura já inicial já para mim já nasceria numa análise que a gente tem outros prós em cima disso.

  
  

### **01:01:53**

  

**Renato Filippelli:** A gente consegue saber quem que fez,

**Gustavo Bertolino:** É,

**Renato Filippelli:** tem um um identity ali para saber quem que executou a tarefa.

**Gustavo Bertolino:** é, tem impacto pro análises, tá? Se deixar ele ele não ser, não ficar amarrado com step, aí eu entendo que realmente tem problema. Mas pro análisis reason, eu entendo que o category não precisa ter essa eh essa associação um

**Renan Santos:** Eu preciso,

**Gustavo Bertolino:** para um com os steps ali,

**Renan Santos:** ô, mas eu preciso ter um catégre,

**Gustavo Bertolino:** que eu já tenho porque eu já tenho eu já tenho o ID fazendo essa amarração, né? Então,

**Renan Santos:** mas eu preciso ter um catégre para filtrar,

**Gustavo Bertolino:** para todo

**Renan Santos:** cara. O catégre hoje a gente usa para filtrar em qual tarefa vai aparecer aquele descarde, aquele reason lá que eu cadastrei. Eh, eu vou ter que saber filtrar para mostrar aqui nessa tela, nessa nesse modal. Eu tenho que saber que é, sei lá, descarte comercial, por exemplo, a categoria para poder pegar tudo que é descarte comercial e trazer a lista aqui, entendeu? Eu não posso deixar vazio porque eu não posso dizir que tudo que tá vazio pode vir para cá.

  
  

### **01:02:50**

  

**Renan Santos:** Eu tenho que ter uma categoria para sucética, né? pelo menos pela estrutura hoje da análise o category,

**Gustavo Bertolino:** Eh,

**Renan Santos:** que seria o campo para isso. S.

**Kauan Takeda:** É, mas a gente tá falando de tentar flexibilizar, né, esse campo categ categóico.

**Gustavo Bertolino:** exato.

**Renato Filippelli:** Cara, eu faria o menos do menos, já que a gente não Tenho certeza. Para mim é um PEF direto na LAP e talvez tem um mapeamento de motivos

**Renan Santos:** Ja.

**Renato Filippelli:** hardcoded no BFF.

**Mateus Alcova:** Ah, e um filtro por eh category, daí você passa uma lista de categorias e aí um filtro em análise reasons filtrando todas que você passou. Aí o Kauan no backofice filtraria.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** É, essa é minha ideia.

**Mateus Alcova:** О.

**Renan Santos:** o catégory ser alguma outra categoria, só que ela não vai ser uma step. E é o que eu falei, o campo é catégor, tá? Não é um campo chamado step, então ele é passível de ser genérico. É que hoje a gente usa só para steps, né?

**Renato Filippelli:** Boa.

**Renan Santos:** Mas na prática esse campo de category,

  
  

### **01:03:46**

  

**Renato Filippelli:** Что?

**Renan Santos:** ele hoje só é usado para poder filtrar lá quando eu for fazer uma análise, saber qual análise eu coloco. Ele busca pela pelo mesmo nome da step,

**Gustavo Bertolino:** M.

**Renan Santos:** né, que a análise tem.

**Mateus Alcova:** Renan. Eh, o que eu quis dizer, não sei se se eu entendi bem. Então, eh, o que quiser, tipo, ele mantém sendo um step, só que na hora de buscar eu abro um filtro, aí eu passo uma lista de steps que eu quero, entendeu?

**Renan Santos:** Ah, tá. Não,

**Mateus Alcova:** Entendeu?

**Renan Santos:** mas é que ele não entendi.

**Mateus Alcova:** Como se fosse uma carry string, passa um uma lista de steps, ele vai filtrar o os análisis para pro select ali,

**Gustavo Bertolino:** É, ele vai ele vai filtrar os motivos que ele tem ali disponível.

**Mateus Alcova:** entendeu? Isso.

**Gustavo Bertolino:** Se a gente coloca um que não tá atrelado ao step, mas ele existe lá no Enum, na lista de enums, ele vai buscar apenas aquele aqueles motivos daquela categoria, né? Então,

**Renan Santos:** Só,

**Gustavo Bertolino:** por isso que não precisa ter essa amarração um para um com step.

**Renan Santos:** só para eu entender aqui antes de vocês comentarem, então se é isso, eu tenho essa lista aqui.

  
  

### **01:04:39**

  

**Renan Santos:** Cada item dessa lista vai ter uma step própria dele ali e eu vou ter um filtro falando qual é o É,

**Mateus Alcova:** Isso.

**Renan Santos:** mas aí tem dois problemas,

**Gustavo Bertolino:** Não, não.

**Renan Santos:** tá?

**Gustavo Bertolino:** Veja aí para todas as para todos os motivos que estão sendo listados aí vai ter uma categoria única para eles.

**Mateus Alcova:** Isso que é o step.

**Gustavo Bertolino:** Porque você porque você já vai trazendo na querer aí que vai rodar por trás os panos.

**Renan Santos:** Mas, mas qual step? Se for,

**Gustavo Bertolino:** Não,

**Renan Santos:** se for essa,

**Gustavo Bertolino:** não vai ser não vai ser o step, vai ser a o a categoria que você criou para esse para essa jornada aí.

**Renan Santos:** espera aí,

**Mateus Alcova:** Pera aí.

**Renan Santos:** que você tá falando é minha ideia. Que o Mateus tá falando é outra coisa.

**Mateus Alcova:** É, eu acho que a gente tá se confundindo aqui, então. Ah, então beleza. Então, acho que eu tô entendendo errado, então é beleza.

**Renan Santos:** Mas ma, a tua ideia seria ter uma step ali, mas qual step seria? Sabe?

**Mateus Alcova:** Eh, eu achava que como foi criado, o análise visado para ser em cima de um step, né?

  
  

### **01:05:28**

  

**Mateus Alcova:** Eu achava que sempre teria um motivo atrilado a um step, né? Por isso que eu falei do filtro, mas

**Renan Santos:** É, às vezes tá mais prático e fica a solução ideal direto,

**Gustavo Bertolino:** Então, a solução,

**Renan Santos:** né?

**Gustavo Bertolino:** a solução ideal é só ter um uma um catégor diferente.

**Mateus Alcova:** verdade.

**Gustavo Bertolino:** ente que vai ser acionado só nessa jornada aí.

**Mateus Alcova:** Ah, perfeito.

**Gustavo Bertolino:** E aí ele vai trazer exatamente os motivos dessa jornada porque tá fora de uma de um contexto de decisão assistida. Então ele vai quando quando o usuário acionar essa esse modal aí estando fora do decisão assistida, a gente vai embutar eh embutir ali o a categoria específica dessa dessa jornada. E aí ele vai trazer os motivos só dessa só dessa dessa categoria.

**Vinicius Rodrigues:** Mas a premissa disso é eh isso, isso eu entendi, faz sentido. Mas a a premissa que a gente tava querendo entender é se ter uma uma categoria que não é uma step funciona hoje.

**Gustavo Bertolino:** Não, não funciona porque tá tá tá amarrado, entendeu?

**Vinicius Rodrigues:** Ah, não.

**Gustavo Bertolino:** Para eu cadastrar o motivo,

**Vinicius Rodrigues:** Beleza. Perfeito.

**Gustavo Bertolino:** eu tenho que ter uma categoria que é algum que é algum step existente.

  
  

### **01:06:34**

  

**Vinicius Rodrigues:** Tô tipo step.

**Renan Santos:** Só, só um ponto, tá? Se é o Enum que tá lá, não é obrigatoriamente ser uma step, a não ser que eu tô verificando se é uma step que existe na AP, uma step cadastrada, tá? É o enum que eu posso colocar um outro campo, não necessariamente uma step, mas enfim. Eh, vamos lá, Marcelinho, primeiro e depois é Renan.

**Marcelo Rodrigues (Marcelinho):** Então, foi mal, só queria recapitular um pouquinho. Eu tava aqui ajudando aqui com as coisas que eu tô perdendo os pedaços. Eh, o fato aqui é como que a gente eh tem uma fonte única do motivo do descarte da Lápis. Seria isso?

**Renan Santos:** Resumindo muito,

**Gustavo Bertolino:** a gente quer ter querer uma a gente quer ter uma categoria mais eh flexível que não

**Renan Santos:** seria isso, tá?

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** esteja eh vinculado com steps necessariamente.

**Marcelo Rodrigues (Marcelinho):** boa.

**Gustavo Bertolino:** É isso.

**Marcelo Rodrigues (Marcelinho):** Não, eu acho que faz sentido a gente ter uma categoria na Lap ali de descarte, o descarte da Lap mesmo, porque que era um teste O step é uma coisa transitória, porque inclusive não é ele que faz, é o orquestrador que vai determinar se vai descartar ou não.

  
  

### **01:07:34**

  

**Marcelo Rodrigues (Marcelinho):** Lembra que quem olha o discard reason lá dentro é o orquestrador? Então ele que vai tomar a decisão quando é discard de replicar para lá. Então eu acho que isso daí deveria ser feito através do desse sinal do orquestrador de discard. A gente passar, sei lá, um ID de discard reason e colocar lá independente do step. Eu acho que realmente seriam duas coisas separadas. Eu acho que não tem atrelado com step. Acho que precisaria de um cadastro oficial na LAP para falar qual foi o discard reason dele, porque senão a gente vai se perder, realmente vai ficar difícil de controlar isso, né? Ah, tem que olhar o step, mas se o step tiver aberto, enfim, sei lá, fica meio esquisito, né? Eu acho que é uma coisa transitória. A ideia do step era para poder amarrar por causa do backoffice, que ele foi e voltou a comunicação para cá. E a gente só precisa fazer essa perninha aí do descarte agora. a não ser que a gente modificasse a lap para ela se autodescartar, entendeu?

  
  

### **01:08:30**

  

**Marcelo Rodrigues (Marcelinho):** Ah, quando o motivo se já manda um step de discard lá, ela bota, aí seria totalmente automático. Mas mesmo assim eu acho que ela deveria replicar isso para lá e não ficar no step. Acho que não tem, não faz sentido realmente você ficar caçando steps para ver o status. Tinha que tá na raiz da lap.

**Renan Santos:** Renato.

**Renato Filippelli:** Não, a minha preocupação foi de fato abrir o category para uma coisa que a gente não sabe o que que é. Acho que acho que foi essa a minha provocação inicial.

**Renan Santos:** Tá. Se se manter como enum, você acha que funciona? Desde que o enum não seja uma step? Paliativo, tá? E e de novo paliativo não, porque para definitivo eu precisaria disso também, tá? Se eu for usar o análisis reason para popular um campo na lap, a mesma coisa. Precisaria de qualquer forma não tá associado com análises lá, né?

**Renato Filippelli:** É que para mim análises reason,

**Renan Santos:** Você

**Renato Filippelli:** gente, é uma análise. É esse esse que tá pegando, tá pensando em com em nomenclatura mesmo.

**Marcelo Rodrigues (Marcelinho):** Verdade, hein?

  
  

### **01:09:25**

  

**Renan Santos:** acha que criaria uma estrutura separada para discard reason?

**Renato Filippelli:** Eu acho que criaria uma estrutura para compor os dois, que não é análise reason, seria XPPO reason.

**Gustavo Bertolino:** Ah,

**Renan Santos:** Ah,

**Gustavo Bertolino:** muda o nome não,

**Renan Santos:** me dá.

**Gustavo Bertolino:** mas eu acho que é só a questão de de terminologia que foi usada. muda para reason, tipo,

**Renato Filippelli:** É,

**Gustavo Bertolino:** eu posso usar isso.

**Renato Filippelli:** talvez sozinho. Não,

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** mas para dar mais contexto em cima em cima desse Sì.

**Marcelo Rodrigues (Marcelinho):** vou tentar.

**Renan Santos:** Ja.

**Marcelo Rodrigues (Marcelinho):** É, mas eu acho que não pode fazer referência de volta, porque assim, a gente tem uma entidade, certo? análise reason e a gente aponta só a ID dela.

**Gustavo Bertolino:** a gente tem uma entidade, é, quem quem aponta é o o análise que aponta para um para um ID de motivo.

**Marcelo Rodrigues (Marcelinho):** Exato. Então, então assim, não faz sentido a gente apontar para uma entidade análise, entendeu? Análise reason. Aí eu concordo com esse ponto que talvez seja algo mais abrangente ali, né?

  
  

### **01:10:15**

  

**Marcelo Rodrigues (Marcelinho):** Ou desnormalizado.

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** De repente,

**Gustavo Bertolino:** mas não tem esse apontamento não.

**Marcelo Rodrigues (Marcelinho):** eu acho que a gente precisa ver aqui as coisas.

**Gustavo Bertolino:** Não vai ter esse apontamento nessa solução que a gente tá falando. esse apontamento contrário de um motivo apontar para uma análise.

**Marcelo Rodrigues (Marcelinho):** Então, mas como é que você vai fazer? Você vai normalizar? Você vai, ao invés de colocar o ID dela, você vai puxar todos os dados lá para dentro de descrição,

**Gustavo Bertolino:** Tipo,

**Marcelo Rodrigues (Marcelinho):** tudo.

**Renato Filippelli:** Não, não mudaria a estrutura.

**Gustavo Bertolino:** não, não, não.

**Renato Filippelli:** A gente só tá abrindo uma chave eh estrangeira lógica, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** Seria mais isso.

**Marcelo Rodrigues (Marcelinho):** referenciando, mas tá a chave estrangeira referenciando. Eu tô apontando para um análisis reason, o discard lá eu tô apontando para uma análise reason.

**Renato Filippelli:** Uhum.

**Gustavo Bertolino:** A LAP pode apontar para um análisis reason,

**Marcelo Rodrigues (Marcelinho):** E então,

**Gustavo Bertolino:** assim como o análise também pode apontar para um análisis reason.

  
  

### **01:10:57**

  

**Gustavo Bertolino:** Não, não vejo e isso,

**Marcelo Rodrigues (Marcelinho):** só que o a entidade análises é análise de backofice.

**Gustavo Bertolino:** mas não é ela que a gente tá discutindo. A gente tá discutindo a a entidade motiva, ou seja, a entidade análisis reason. É ela que a gente tem que flexibilizar o campo category.

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** É só isso.

**Marcelo Rodrigues (Marcelinho):** então, mas ela é análise reason e não discard reason,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** entendeu? O conceito é diferente.

**Gustavo Bertolino:** Perfeito. O status de scarte tá lá na lap. Aí a gente quer saber o motivo desse descarte. Aponta para um para um para um determinado análisis reason que foi cadastrado lá.

**Marcelo Rodrigues (Marcelinho):** Então, mas só que aí você tá remetendo a sempre ter um descarte com um único motivo de análise de backoffice, o que não faz sentido. Se eu tenho uma política, eu também descarto. Ela não é entidade análise, ela nem existe.

**Renan Santos:** Mas só um ponto, tá? O analisis reason ele foi criado com a ideia de ser genérico, separado do análise ali.

  
  

### **01:11:47**

  

**Gustavo Bertolino:** Exato.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renato Filippelli:** Não,

**Marcelo Rodrigues (Marcelinho):** então entend,

**Renato Filippelli:** não, eu entendo que não,

**Marcelo Rodrigues (Marcelinho):** então esse é o ponto exato.

**Renato Filippelli:** porque o nome dele é análisis.

**Renan Santos:** então talvez a gente já pegou a nomenclatura,

**Gustavo Bertolino:** Mas assim, a gente se apegou à nomenclatura,

**Renan Santos:** Considero.

**Gustavo Bertolino:** mas eu acho que são coisas diferentes. Eu tenho um motivo que ele pode ser usado para qualquer coisa,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** para para lap ou para análise,

**Marcelo Rodrigues (Marcelinho):** deveria ser,

**Gustavo Bertolino:** que é a tarefa, né? Mas elas são coisas,

**Renato Filippelli:** Então a gente tem que alterar esse nome aí.

**Gustavo Bertolino:** não, tudo bem, a gente pode eh depois ver o a o melhor termo e etc, mas entendo que ela tem essa flexibilidade, até porque ela tá existindo como uma entidade à parte ali e os outros que precisam dela apontam para ela, para um ID dela.

**Marcelo Rodrigues (Marcelinho):** mas só que, mas eu acho que não funciona, Gas, porque lá dentro você Não tem só descarte, você temenciamento também.

  
  

### **01:12:26**

  

**Marcelo Rodrigues (Marcelinho):** O análise reason, lembra que ele tem um motivo se é para descartar ou pendenciar?

**Renan Santos:** Mas daí você separa, né, cara? Você tem o campo lá type para dizer se ele vai ser rejeição ou não. E você tem um campo de resolution type que também dá para ser usado para indicar algum tipo de descarte interno.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Mas o type seria o campo também.

**Marcelo Rodrigues (Marcelinho):** mas você percebe que não é o discard reason, ele não é, ele é uma decisão. Você tá usando uma entidade de decisão para tentar encaixar no discard reason. Uma coisa, o motivo de descarte da Láp. Por que que essa Láp foi descartada? Eh, se você tem uma análise, ela pode não ser descartada, ele só pendencia ela a vida que segue, entendeu?

**Renan Santos:** Tá,

**Marcelo Rodrigues (Marcelinho):** É outra entidade, né?

**Renan Santos:** mas é que se é se a gente separar a gente vier um outro problema.

**Gustavo Bertolino:** É, eu acho que são campos opcionais que alguma algum tipo de de eh entidade pode utilizar esses outros campos aí, mas pro descarte da LAP basta saber o motivo ali, se é se tem algum outro campo mais específico, não precisa, ela não precisaria dessa informação, mas eu não precisa,

  
  

### **01:13:25**

  

**Marcelo Rodrigues (Marcelinho):** Jo.

**Gustavo Bertolino:** eu acho que não, não precisaria separar em duas entidades separ em duas entidades distintas de motivo para resolver.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Inclusive um dos resolution typing já é o discard,

**Marcelo Rodrigues (Marcelinho):** o que que eu acho?

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** um dos resolution type, sim, mas é por análise, é resolution type da análise, qual é a resposta para aquela análise, certo? Eu eu fiz uma análise,

**Gustavo Bertolino:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** certo, em cima. Aí eu coloco o motivo da análise. Aí algumas vão ser discard e algumas vão ser penciar.

**Renato Filippelli:** Qual quantos tipos a gente tem de desse descarte aí? Gente,

**Vinicius Rodrigues:** três interno descarte e vendenciar.

**Renato Filippelli:** não digo perdão, eh, da Lap aí que a gente tá propondo em fazer.

**Gustavo Bertolino:** Ah, eu já não sei. Você sabe,

**Renan Santos:** essa essa lista que tá aqui em tela.

**Gustavo Bertolino:** calos motivos.

**Renato Filippelli:** É o Quais, quantas quantos registros a gente tem hoje?

  
  

### **01:14:15**

  

**Kauan Takeda:** S não nenhum

**Renato Filippelli:** Não dá para deixar como o texto ID e a gente tratar isso sem análise e sem reason por hora,

**Kauan Takeda:** deixar no frontf1 dá

**Vinicius Rodrigues:** Mas vai persistir onde o meu time?

**Renato Filippelli:** porque hoje ele chamaria LAP para descartar e salvaria o a Ron no notes ali. O BFF isso.

**Renan Santos:** Pode ser,

**Vinicius Rodrigues:** Hum.

**Renan Santos:** cara.

**Vinicius Rodrigues:** M.

**Renan Santos:** Vamos, vamos deixar fixo então.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** é que a gente só fica apanhando com esse negócio aí de não ter algo centralizado para depois analisar, né?

**Renan Santos:** isso é débito. Aí fica assim.

**Marcelo Rodrigues (Marcelinho):** Aí tem que ficar caçando No.

**Renan Santos:** Perfeito. Ficamos, não é nem débito técnico porque a gente tem essa demanda para falar do status da Lap, né? Estatus não, motivo de descarte da MAP. Mas vamos seguir então, Kauan fixo no backoffice.

**Kauan Takeda:** Угуm.

**Renan Santos:** Daí a gente não precisa se preocupar com essas modificações agora. Eh, deixa claro lá daí para Tati Érica ali, tá?

  
  

### **01:15:06**

  

**Renan Santos:** E a gente não vai evoluir isso agora. Putz, pensei em mais 20 motivos, quero fazer categoria com subcategoria. Nada disso a gente vai fazer até que tenha a estrutura final do Então vai ser um paliativo eh mais restrito. E eu tô um pouco na dúvida porque que a sua sex, tá? A lista deles era maior lá, mas depois a gente pode falar disso, mas vamos resumir assim. A gente precisa falar agora ali, tá? Aí sobre a estrutura da Tá boa mais,

**Erika Miwa Takahama:** Não é sete não.

**Kauan Takeda:** อ

**Erika Miwa Takahama:** Não é sete não.

**Renan Santos:** né?

**Erika Miwa Takahama:** Perdão. É 41 motivos.

**Renato Filippelli:** Caramba, o cara vai ler 41 motivo.

**Mateus Alcova:** Caraca,

**Renan Santos:** Agora faz mais sentido para mim.

**Mateus Alcova:** mano.

**Renato Filippelli:** M.

**Mateus Alcova:** 41 motivos para descartar um L.

**Renan Santos:** Isso só do comercial, tá? Eh, enfim, mas não faz diferença, tá? O que a gente,

**Kauan Takeda:** da lista.

**Renan Santos:** o que a gente vai ter lá é título e descrição. Só se vai ficar fixo no código, seria só título de inscrição, todo seu descarte e é, enfim, seria só uma lista de título de descrição.

  
  

### **01:16:04**

  

**Renan Santos:** Dá para deixar ali paliativo, depois a gente rediscute aqui qual que seria a estrutura correta, tá? Só que a gente vai ter que conversar um pouco sobre esse análisis reason aí, porque não dá para eu ter duas eh por mais que eu tenha o campo da LAP, eu não posso considerar com a análise só análise. Eu tenho que ter uma lista única, porque senão vou ter que fazer um deparo do que que é um análise reason para um discard reason. Quando eu tiver análise, se ele não for o mesmo, se não tiver na mesma tabela, sabe? Para mim é a mesma tabela de razões. E ali nas razões vou ter razão para provar, razão para rejeitar, razão para descartar qualquer coisa. Aí é para mim é tipo de razão,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** mas seria uma tabela de razões.

**Marcelo Rodrigues (Marcelinho):** mas eu eu concordaria se a análise de crédito também desembocasse ali, mas a análise de crédito não cria uma análise. Eu posso ter uma análise de crédito que dá um motivo terceiro aí,

**Renan Santos:** Análise de descarte.

**Marcelo Rodrigues (Marcelinho):** um quarto motivo que não tá na lista.

**Renan Santos:** Você disse?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** entendeu?

  
  

### **01:16:47**

  

**Renan Santos:** não tá na lista hoje porque hoje não tem cenário,

**Gustavo Bertolino:** É, não tem exato.

**Renan Santos:** mas para mim seria criado ali quando eu tiver uma análise de crédito seria.

**Marcelo Rodrigues (Marcelinho):** Então, precisaria um deparo do mesmo jeito,

**Renan Santos:** Não, não.

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renan Santos:** Para mim seria dentro da mesma lista. Eu teria uma categoria ali que não é um step, uma categoria que é uma análises de crédito, crash análises, por exemplo. E ali desculpa, poderia ser na poderia ser uma step,

**Gustavo Bertolino:** Não é a é a step de de crédit análises.

**Renan Santos:** só que não é uma step backofice,

**Gustavo Bertolino:** Como que não tem?

**Renan Santos:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Hoje todas são backoffs,

**Marcelo Rodrigues (Marcelinho):** mas não é não é backofice,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** é não é a entidade não tem entidade análise de, entendeu?

**Renan Santos:** Isso. Mas eu concordo, né? Porque a gente abrindo category para ser um enum genérico,

**Marcelo Rodrigues (Marcelinho):** É sim.

**Renan Santos:** que às vezes é uma step backfice, às vezes uma step no backofice, às vezes não é nada nem step.

  
  

### **01:17:23**

  

**Renan Santos:** Eh, mas é um enum, é um anum novo,

**Vinicius Rodrigues:** direito.

**Renan Santos:** é mais para juntar, tá? Mas vamos discutir isso pro futuro lá quando tiver tô preocupado com do paliativo.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** Eu acho que seria mais simples se tivesse até a análise de crédito tem uma análise e pronto. Aí só tem um indicador se vai para befice ou não e vai embora.

**Renan Santos:** se tivesse fácil decidir o definitivo, viida, nós não precisava de tanto paliativo,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** né? Pelo definitivo,

**Marcelo Rodrigues (Marcelinho):** é verdade.

**Renan Santos:** mas difícil.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Eh, só que esse é ruim, tá?

**Kauan Takeda:** Угу.

**Renan Santos:** Esse é um bom é um bom ponto do ali.

**Renato Filippelli:** Так.

**Renan Santos:** Quanto mais que a gente tá falando de paliativo, a gente tá fazendo paliativo ruim aqui. Vai ser código fixo lá direto no no backofice, tá? Esse é o que eu falei, tem que ficar muito claro que ele não deve evoluir, cara. A gente vai colocar ali como paliativo, não tem que gerar categoria.

  
  

### **01:18:02**

  

**Renan Santos:** Eu tô reforçando para pegar aqui pra gente lembrar, ficar na memória.

**Renato Filippelli:** Isso funciona, Renan?

**Renan Santos:** Vai funcionar. A gente que decide agora que eh

**Renato Filippelli:** Não, mas nunca sempre a gente sempre fala quando vai não vai fazer evoluir e a gente tá evoluindo

**Renan Santos:** vamos para evoluir vai ter que escalar

**Renato Filippelli:** aquilo.

**Marcelo Rodrigues (Marcelinho):** Como é que atende o comercial hoje, hein?

**Renan Santos:** só.

**Marcelo Rodrigues (Marcelinho):** Como é que o comercial atende hoje mesmo?

**Renan Santos:** É, então vamos lá.

**Marcelo Rodrigues (Marcelinho):** É com decisão assistida, né? Opa.

**Renato Filippelli:** Pior que não.

**Renan Santos:** Esse é o paliativo Lucas.

**Renato Filippelli:** Ele tá vindo direto na Lap agora. Criou mais um monstrinho para ele,

**Renan Santos:** Agora, agora é pior porque tem os dois,

**Renato Filippelli:** ó.

**Renan Santos:** cara. Tem hora. Inclusive o Lucas me perguntou na na sexta justamente isso, cara. Falou, a gente tá um pouco confuso aqui. Ele fala calma, né? A gente tá um pouco confuso aqui que às vezes é por um jeito, às vezes é pelo outro.

**Renato Filippelli:** Mas eu acho que vocês discutiram, mas eu vou trazer aqui.

  
  

### **01:18:40**

  

**Renato Filippelli:** Por que que a gente não criou um uma operação assistida desde o começo para comercial e ele faz o que quiser durante a vida da LAP?

**Renan Santos:** Desculpa,

**Renato Filippelli:** Foi discutido isso?

**Renan Santos:** não entendi a pergunta.

**Marcelo Rodrigues (Marcelinho):** É que decisão assistida, a ideia é aprovar, reprovar, né? Isso que foi pensado. Decisão assistida. O comercial não faz decisão, ele faz consultoria, ele faz, ele resolve as tarefas do cliente. Ele não tem uma tarefa própria de aprovação.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** A decisão assistida era uma tarefa própria.

**Renan Santos:** mas foi foi discutido sim,

**Marcelo Rodrigues (Marcelinho):** Proprio.

**Renan Santos:** Renato. Tem o time que defende que no futuro a gente vai ter decisão assistida para comercial, aí não existe carteira, não existe nada e o comercial vai atender tarefinhas. É uma tarefa de auxiliar o cliente com oferta, concluir a tarefa. Aí o cliente pede ajuda com bometria, gera uma tarefa nova, alguém vai lá e ajuda ele com a biometria. Seria quase um atendimento ali de CX, né? tipo de que o pessoal costuma tirar mais tirar dúvida, né?

  
  

### **01:19:27**

  

**Renan Santos:** Eh, e tem um cenário em que a gente entende que vai precisar de uma caracterização que o lead vai lidar com esse, eh, desculpa, consultor vai lidar com esse lead de ponta a ponta, que a gente tava falando, ele vai pegar o lead lá do início, talvez eh a gente nem jogue para IA e o lead vai atender o caminho completo, tá? Isso pode variar de até para outros produtos, tá? Mas isso dentro de auto já é uma realidade. Então auto já entende que em alguns cenários vai ter um atendimento comercial que vai pegar la inteira e levar o cliente até o contrato. E aí a gente tá desenvolvendo mais nesse sentido, tá? Inclusive em CJ Tools, a o que a gente tá fazendo lá é carterização comercial mesmo desse desse ponto assim de pegar do início, desde que a transborda até até fechar o contrato ou descartar. Aí que entra um pouco essa questão dos motivos, né? a gente já tem necessidade hoje do comercial descartar, porque ele já sabe que pode ser descartado. Então é isso, tá? Eh, e aqui seria paliativo muito porque a gente não tem ainda uma estrutura pronta, tá? Porque não deu tempo de trazer pro orchestration,

**Kauan Takeda:** Всё.

**Renato Filippelli:** Boa.

  
  

### **01:20:30**

  

**Renan Santos:** mas a ideia é que exista, tá? Em orchestration a gente escuta uma estrutura de descarte da LAP que vai envolver blockist e vários outros temas ali que a gente até desconsiderou aqui na na no assunto, tá? que inclusive o análisis reason hoje não tem,

**Renato Filippelli:** Boa.

**Renan Santos:** eu não tenho lá marcação, um campo que eu possa marcar se aquilo ali vai gerar um embargo ou não. A gente tem que pensar nisso também no futuro.

**Renato Filippelli:** E talvez nem seja lá também, né?

**Renan Santos:** Talvez não seja lá,

**Renato Filippelli:** Mas vamos discutir

**Renan Santos:** talvez a gente vai criar uma estrutura nova que vai usar abraçar todo mundo e aí o análise deixa de ser usado no futuro. Enfim,

**Renato Filippelli:** Вот.

**Renan Santos:** vamos ver. Boa. V. Valeu. Então, galera,

**Kauan Takeda:** Beleza.

**Renan Santos:** a gente resolveu aqui. Qualquer dúvida lá com me traga, a gente alinha ali com eles ali. Mas acho que agora ficou até simplificou pra gente,

**Kauan Takeda:** Uhum.

**Renan Santos:** né?

**Kauan Takeda:** Sim. Tá uma simplificada. Valeu, gente.

**Renato Filippelli:** V

**Renan Santos:** Valeu, pessoal.

**Gustavo Bertolino:** Valeu,

**Renan Santos:** Até mais.

**Mateus Alcova:** Valeu,

**Erika Miwa Takahama:** Ol,

**Mateus Alcova:** galera.

**Gustavo Bertolino:** pessoal.

**Vinicius Rodrigues:** Eu

**Erika Miwa Takahama:** pessoal.

  
  

### **A transcrição foi encerrada após 01:21:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr