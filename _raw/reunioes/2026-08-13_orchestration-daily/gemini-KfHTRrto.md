# **ð Observações**  

 ago. 13, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com.br) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA4MTRUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?usp=drive_web&tab=t.l0opvor4vwwe) 

  
  

### **Resumo**

Discussão técnica sobre workflow, flags de recurso e estratégia de orquestração para otimizar fluxos de produto.  
  
**Estratégia de Workflow Inicial**  
O registro inicial facilita metadados, mas aumenta complexidade. Decidiu-se limitar a nova implementação apenas ao First Low usando um único identificador de mudança para o rollout.  
  
**Monitoramento e Fluxo Assíncrono**  
Assinaturas ocorrerão em paralelo para evitar bloqueios. Métricas serão isoladas no nível da aplicação para manter o orquestrador desacoplado e garantir a independência entre namespaces.  
  
**Arquitetura e Deploy Futuro**  
A equipe planeja migrar para uma arquitetura baseada em composição para delegar comportamentos. O isolamento de namespaces por produto garante estabilidade durante o processo de implantação.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Confirmar endpoints onboarding: Confirmar se o time de Onboarding implementou a funcionalidade necessária para o novo passo de automação e verificar os endpoints correspondentes.
  - \[Gustavo Bertolino, Marcelo Rodrigues (Marcelinho)\] Criar chaves de identificação: Criar duas chaves separadas de identificação de mudança para diferenciar as operações de fluxo entre First Loan e Restructuring.
  - \[Gustavo Bertolino\] Ajustar paralelismo workflow: Inverter a ordem no fluxo de trabalho para que o Create Pending Step ocorra simultaneamente antes da execução do Wait for.
  - \[Gustavo Bertolino\] Abrir PR: Criar o Pull Request referente ao reestruturamento do fluxo e solicitar a revisão do código para o Marcelinho.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar Código: Realizar o pente fino no código do Pull Request enviado pelo Gustavo.
  - \[Gustavo Bertolino\] Analisar AL: Executar uma análise profunda no sistema AL para verificar a estrutura de onboarding automático. Confirmar se o sistema está reagindo corretamente aos chamados.
  - \[Marcelo Rodrigues (Marcelinho)\] Entregar Relatório: Finalizar o relatório com a visão de negócio sobre o orquestrador. Entregar o documento funcional até amanhã.

  
  

### **Detalhes**

  - **Registro de Workflow e Feature Flags**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino discutem a localização do registro de workflow no início do processo. Embora o registro no início facilite o uso de metadados, o procedimento cria a necessidade de usar chaves de \`feature flags\` desde o começo, o que gera complexidade adicional.
  - **Gerenciamento de Débito Técnico com Feature Flags**: A estratégia atual envolve o uso de \`change ID\` como uma flag de rollout. O consenso entre Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino é que, após a implementação e a estabilização do novo fluxo, o código da flag deve ser removido, juntamente com a branch associada, para evitar o acúmulo de débito técnico no sistema ([00:01:46](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.5qvtlr9d2apj)).
  - **Mudanças no Fluxo de Onboarding**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) revisam o novo step \`load onboarding automatic\`, que substituirá o fluxo de onboarding legado. Marcelo Rodrigues (Marcelinho) relata ter ajustado os detalhes da planilha com auxílio de uma IA para garantir precisão e evitar confusões entre as funcionalidades ([00:03:37](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.bm9wrhu3irc9)).
  - **Dependências na Confirmação de Assinatura de Contrato**: Marcelo Rodrigues (Marcelinho) esclarece que o step \`contract signature confirmation automatic\` depende da conclusão do \`proposal review customer\`. O risco identificado é que a \`ClickSign\` pode enviar um evento de assinatura antes do step estar pendente, o que causaria erro, exigindo cuidado no sequenciamento ([00:04:26](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.7p302ohm462a)).
  - **Paralelização dos Steps de Assinatura**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino definem que o \`contract signature customer\` e o \`contract signature confirmation automatic\` devem ser executados em paralelo. Essa abordagem evita o bloqueio que ocorreria se um step dependesse estritamente da conclusão do outro, resolvendo o problema de assincronicidade ([00:06:20](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.julvdxmkdvtk)).
  - **Monitoramento de Assinaturas e Timeouts**: Gustavo Bertolino levanta a preocupação sobre casos em que o cliente assina, mas o webhook da \`ClickSign\` falha. Marcelo Rodrigues (Marcelinho) sugere que, embora o sistema deva ser robusto, é possível implementar monitoramento ou lógica de timeout dentro do orquestrador (Temporal) para identificar descompassos entre os estados ([00:08:47](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.bazzabr6nd69)).
  - **Visibilidade e Métricas do Orquestrador**: Marcelo Rodrigues (Marcelinho) enfatiza que o orquestrador deve ser uma caixa isolada. Métricas e dashboards devem ser expostos a partir do step da \`Application\` (L\_application) e não diretamente de dentro do orquestrador, mantendo o componente substituível e desacoplado ([00:11:53](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.fpgx3xp9alk5)).
  - **Refinamento do Código e Potencial DSL**: Marcelo Rodrigues (Marcelinho) sugere que a estrutura de código no Temporal, que hoje utiliza \`wait for\`, pode ser otimizada. Existe a possibilidade de criar uma linguagem de domínio específico (DSL) ou funções mais legíveis para substituir o código atual, tornando o fluxo de estados mais claro e declarativo ([00:12:33](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.ublmvowokk4l)).
  - **Integração com o Time de Onboarding/AL**: Gustavo Bertolino precisa confirmar com o time de Onboarding (AL) se eles possuem a estrutura pronta para reagir aos novos steps e aos endpoints necessários. A garantia de que o time do AL está preparado é fundamental para evitar que o fluxo fique em um estado de "limbo" ([00:15:56](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.t8uus8kgn13f)).
  - **Processo de Deploy e Riscos de Concorrência**: O processo de deploy mudou para Git Actions com aprovação direta em PRs, eliminando o merge manual para stage. Marcelo Rodrigues (Marcelinho) alerta que subir PRs concorrentes pode causar \`non-deterministic exceptions\`, pois o Temporal tenta realizar o replay do estado anterior com um código que pode ter sido alterado por outra pessoa ([00:18:36](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.z3ecyskqwfrr)).
  - **Mecânica de Replay e Tratamento de Erros no Temporal**: Marcelo Rodrigues (Marcelinho) explica que o Temporal funciona salvando o histórico de eventos e realizando replays. Caso uma \`activity\` falhe, o sistema gerencia o retry automaticamente, sem necessidade de \`try/catch\` explícito no código do orquestrador, interrompendo e retomando o processo conforme necessário ([00:19:26](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.qhsgj6a6pp56)).
  - **Isolamento de Infraestrutura e Namespaces**: Para garantir estabilidade, a equipe planeja isolar a execução dos workflows por produto (Home vs. Auto) utilizando namespaces distintos no Temporal Cloud. Isso garante que a infraestrutura (pods) seja dedicada e que problemas em um produto não impactem a operação do outro ([00:23:28](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.gtwcfvvv1c76)).
  - **Escopo da Feature e Segmentação de Produtos**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) discutem se o novo fluxo deve ser aplicado tanto ao \`First Low\` quanto ao \`Restructuring\`. A decisão é limitar a ativação ao \`First Low\` inicialmente usando \`if operations\` e chaves de \`change ID\` distintas para evitar interferências indesejadas no fluxo do \`Restructuring\` ([00:26:16](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.96kim3muj49m)).
  - **Estratégia de Refatoração (Composição vs. Herança)**: O código atual utiliza herança de uma classe base, o que é considerado uma solução temporária. Marcelo Rodrigues (Marcelinho) propõe uma futura migração para uma arquitetura baseada em composição (decorators), permitindo que comportamentos sejam delegados de forma mais limpa e mantendo a compatibilidade entre diferentes produtos ([00:29:43](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.u3u0jc94dd9w)) ([00:34:51](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.99ctcmqak3cc)).
  - **Plano de Implementação Imediata**: Gustavo Bertolino vai preparar o Pull Request (PR) hoje para liberar o fluxo no ambiente de stage, focando especificamente no fluxo de \`First Low\`. O código não tocará na classe base para evitar quebra de contratos existentes, implementando a lógica de bifurcação diretamente no workflow específico ([00:32:16](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.n9erlun5qhdb)) ([00:35:50](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.k3u2qptfa4zc)).
  - **Estratégia de Change ID**: O consenso é manter o uso de apenas um \`change ID\` para o rollout da nova funcionalidade. A utilização de um único identificador simplifica o controle das flags de recurso e direciona o fluxo de forma mais direta ([00:36:59](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.1jy6ql9mm0rm)).
  - **Funcionamento Interno das Instâncias no Temporal**: Marcelo Rodrigues (Marcelinho) explica que o Temporal cria uma nova instância da classe para cada "ponto de continuação" (continuation point) de um workflow. O sistema reconstrói o estado interno através do replay de eventos anteriores, o que permite que o código seja refatorado desde que a semântica do comportamento seja mantida ([00:37:46](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.68v4mqlsejq0)).
  - **Contexto de Uso de Máquinas de Estado**: Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) compartilham que o modelo do Temporal é altamente eficaz para sistemas baseados em máquinas de estado, citando experiências anteriores em logística e otimização de rotas, onde a garantia de invariantes de steps e o gerenciamento de eventos assíncronos são críticos ([00:43:00](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.rvn01p5kyldg)).
  - **Comunicando Valor para o Produto**: Marcelo Rodrigues (Marcelinho) informa que compartilhou o teste de pressão e explicações sobre o sistema com Tati (Product) para alinhar a visão de negócio, visando reduzir a ansiedade sobre a nova estrutura de orquestração ([00:45:01](https://docs.google.com/document/d/1HP0pFBvIz4WLxoJgqSJFjfPs4QwKCCqzaS0KfHTRrto/edit?ouid=108913238464406425154#heading=h.flh1gk28vj25)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zG2QT0XPHOo3ub8PUJ-8DxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 13, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Marcelo Rodrigues (Marcelinho):** o Lid entrou agora. P importante isso com muito contexto. O Lid, imagina que o Lid entrou agora, ele não vai chegar tá lá no final, mas como ele já recebe a a flag aqui, ele já recebe flegueado que ele não entrou nesse teste,

**Gustavo Bertolino:** é que ele não vai entrar com workflow com a cara nova,

**Marcelo Rodrigues (Marcelinho):** o que na verdade isso,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** mas não é verdade isso. Porque que acontece quando ele chegar lá? Ah, não, desculpa. Ele vai acabar sendo verdade isso daí, mas por causa dessa chave que a gente consultou no início. Se a gente deixasse para consultar só lá no momento que ele precisa, seria bem melhor, porque aí meu lead ia ficar fluindo,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** fluindo, fluindo. Aí bem aqui ele vai tomar decisão, entendeu? Na verdade, o temporal ele não precisa desse registre no início, tá? Ele já eles já fizeram aquela feature ali para justamente você chamar quando você precisar. É que aí a gente ficou com essa dor de putz, e aí como é que eu filtro isso daí?

  
  

### **00:00:56**

  

**Marcelo Rodrigues (Marcelinho):** A solução foi essa e a gente isso foi deixar no começo

**Gustavo Bertolino:** A solução foi colocar no deixar no começo. Certo?

**Marcelo Rodrigues (Marcelinho):** para poder fazer esse metadado, mas eu acho que tem outro jeito que a gente pode fazer aí.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Eh, mas enfim, eu depois eu vou melhorar.

**Gustavo Bertolino:** Mas você já quer fazer para agora isso?

**Marcelo Rodrigues (Marcelinho):** Então, depois só um comentário aqui paralelo para você ter noção do por que tá no

**Gustavo Bertolino:** Ah, tá. É. Porque senão ia ficar muito complexo aqui já.

**Marcelo Rodrigues (Marcelinho):** início,

**Gustavo Bertolino:** Ia embutir duas duas duas features, duas funcionalidades num numa num

**Marcelo Rodrigues (Marcelinho):** não é? Não é não,

**Gustavo Bertolino:** só.

**Marcelo Rodrigues (Marcelinho):** não faz sentido porque tem um estudo também para

**Gustavo Bertolino:** Mas eu queria mais validar o entendimento mesmo do raciocínio que eu eh construí

**Marcelo Rodrigues (Marcelinho):** fazer.

**Gustavo Bertolino:** para implementar essa eh os changes ID mais o registro deles e isso funcionar como uma como uma flag de rallout, entendeu? Entendi que sim.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** que que dá para fazer desse jeito.

  
  

### **00:01:46**

  

**Marcelo Rodrigues (Marcelinho):** Isso não funciona exatamente assim. É o que ele vai fazer lá no início.

**Gustavo Bertolino:** Aí eu até te mandei o racional ali por mensagem e também lá no

**Marcelo Rodrigues (Marcelinho):** É isso. Workflow.

**Gustavo Bertolino:** comentário,

**Marcelo Rodrigues (Marcelinho):** Uhum. Mas é isso mesmo. É isso. Desse jeito, só que tinha ingredi

**Gustavo Bertolino:** porque eu entendo que é criar os para referir a todos aqueles novos

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Bertolino:** steps. Aí eu posso ver qual que é a melhor maneira. Aí depois tem o if ali que é justamente para usar, chamar esse esses changes ID se eles têm a se eles fazem parte da versão nova ou não. E aí todos os workflows que passarem ali vão ver vão fazer essa verificação. Os que não tiverem vão passar vão passar liso, vão passar reto. Os que tiverem vão entrar no workflow novo. Mas isso depende de eu colocar os team de lá no na lista de registros, porque se eu não fizer isso, todos que passarem ali na verificação vão vão olhar, ah, eu não tenho esse team, então eu vou seguir seguir adiante.

  
  

### **00:02:47**

  

**Marcelo Rodrigues (Marcelinho):** Isso, exatamente por causa do formato que a gente construiu ali, por causa desse ponto que eu te falei ali de de tá no registry, né? Mas é, é, eh eh exato. É, simplificando. É isso mesmo.

**Gustavo Bertolino:** Aí todos, uma vez que todos passarem por ali,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** a gente não tiver nenhum lead de convivência, aí a gente pode remover o change ID ali,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** E o if. Uhum. E a gente remove toda aquela branch do da fiture flag desligada. A partir daí fica sempre ligado. O que é um débito técnico, né? Feature flag em todo o sistema noito técnico. Você usou,

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** beleza, arranca depois essas de rollout,

**Gustavo Bertolino:** Uhum. Agora, uma dúvida que eu entendi que ficou presumido ali,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** ficou que que ficou respondida é a questão lá do logo de onboard eming automatic.

  
  

### **00:03:37**

  

**Gustavo Bertolino:** Eu entendi que vai ter esse novo step, certo?

**Marcelo Rodrigues (Marcelinho):** Isso. Deixa eu pegar a planilha. Acho que vale até a gente repassar aqui, né? Deixa eu pegar

**Gustavo Bertolino:** Porque assim, foi um dos pontos de dúvida, né?

**Marcelo Rodrigues (Marcelinho):** aqui.

**Gustavo Bertolino:** Porque inicialmente eles tinham contemplado até o contract alguma coisa, então ele desembocaria também no load onbarding legado.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Agora não. Agora a gente vai ter esse lo onbard automatic pro fluxo novo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Então esse contract encheu esse automatic antes ele tava fazendo o quê?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** desembocando direto aqui no Long on board, lá no mapeamento que tava naquele naquele card. Como passou um tempo aí, né, de duas semanas, aí a as coisas mudaram,

**Marcelo Rodrigues (Marcelinho):** mudaram.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** É, mas a gente foi mudando um monte de coisa e tinha detalhes na planilha que tava errados também.

**Gustavo Bertolino:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** Eu fui ajustando, eu fiz um bate ali com a IA e ela me apontou várias coisinhas.

  
  

### **00:04:26**

  

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Fui ajustando aqui para não gerar confusão.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** E aí os que transbordaram lá e eu comentei lá, pedi para ela adicionar o comentário lá. Mas é isso mesmo, cara. Eh, o único detalhe que eu falei ali é só para esclarecer ali sobre aquela questão do contract

**Gustavo Bertolino:** Boa

**Marcelo Rodrigues (Marcelinho):** generation. Contract generation não, contract ali

**Gustavo Bertolino:** signature customer que tem os status ali de error,

**Marcelo Rodrigues (Marcelinho):** na

**Gustavo Bertolino:** cancelled, etc.

**Marcelo Rodrigues (Marcelinho):** Ah, também tem essa dúvida. Eu acho que a gente pode ver lá, mas o principal, o ponto que eu ia falar era do contract confirmation, contract signature confirmation. Eh, na verdade o contract signature confirmation,

**Gustavo Bertolino:** Confirmation. Onde? Ah, o confirmation automatic, né?

**Marcelo Rodrigues (Marcelinho):** isso, confirmation automatic, ele, na verdade,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ele depende do proposal review customer completed. Eu acho que isso é importante ressaltar.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Quando você terminou o proposal review customer,

  
  

### **00:05:28**

  

**Gustavo Bertolino:** então entendi. Ah.

**Marcelo Rodrigues (Marcelinho):** você já pode mandar esse cara como pending. Eu acho que é o melhor momento para você mandar como

**Gustavo Bertolino:** Então, eu não entendi muito bem o o racional ali,

**Marcelo Rodrigues (Marcelinho):** pending.

**Gustavo Bertolino:** porque aí o que que você colocou ali de justificativa que ele pod que é a Click Sign poderia mandar um evento de signed ali antes desse desse step estar pending, né,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** antes de ser criado,

**Marcelo Rodrigues (Marcelinho):** antes do Exatamente.

**Gustavo Bertolino:** vamos dizer assim.

**Marcelo Rodrigues (Marcelinho):** Exatamente isso.

**Gustavo Bertolino:** Boa noite,

**Marcelo Rodrigues (Marcelinho):** E aí ele vai acabar tornando pending.

**Gustavo Bertolino:** Mas pode acontecer isso,

**Marcelo Rodrigues (Marcelinho):** Pode,

**Gustavo Bertolino:** cara.

**Marcelo Rodrigues (Marcelinho):** porque que acontece o Isso é tudo assíncrono, certo? Aí imagina só se a gente pendurar esse cara para ele nascer só depois da

**Gustavo Bertolino:** Aham.

**Marcelo Rodrigues (Marcelinho):** tela e se tiver um delay entre chegar esse evento da tela, a click sign for mais rápido,

**Gustavo Bertolino:** Ah, eu tô entendendo agora. Entendi que você falou assim porque é por fora,

  
  

### **00:06:20**

  

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Gustavo Bertolino:** né? Ele faz por fora.

**Marcelo Rodrigues (Marcelinho):** É por fora

**Gustavo Bertolino:** O É igual a questão da da vistoria lá, cara. Eu entendi seu racional,

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** ô Marcelinho, tipo, porque sequencialmente eu ia ter o quê, né?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** O signature customer e depois o signature automatic. E aí, nesse meio tempo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** o cliente pode ser muito rápido, né, assinar e o o signature automatic ainda não ser criado, né, nesse pequeno intervalo de tempo. Seria

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** isso.

**Marcelo Rodrigues (Marcelinho):** na verdade aqui, ó, tô vendo, na verdade, não precisava nem ser proposal review, né? Podia ser o contract generation automatic,

**Gustavo Bertolino:** É, é o que eu tinha,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** acho. É, entendi. É que antes tava depois do signature customer, né?

**Marcelo Rodrigues (Marcelinho):** Isso, exatamente. É o que não pode do custom. É isso mesmo.

  
  

### **00:07:11**

  

**Marcelo Rodrigues (Marcelinho):** Mas pode. É assim, ele, qual que é a ideia? Ele é irmão do customer. Ele, na verdade, é uma ele é uma redundância do customer. Quando você manda lá, tem o contract signature customer para que o cliente assinou só para liberar a tela e falar: "Não,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** você já fez seu trabalho". E tem o outro de back end aqui, que é a confirmação de back end, porque a gente não confia no front end para falar que tá assinado.

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** A gente depende da confirmação da click sign para confirmar. É por isso que tem essa redundância. E a gente não tem mistura de step de dois tipos diferentes. Quando é um step de customer, uma coisa quando automatic é outra. E aí como se ele fosse realmente tudo orquestrado do nosso lado, faria sentido fazer o que você falou. Primeiro o customer, terminei, eu vou lá tentar fazer a confirmação, mas só se eu fosse fazer a confirmação, eu vou lá bater no end point para confirmar.

  
  

### **00:08:07**

  

**Marcelo Rodrigues (Marcelinho):** Não é o caso. A gente vai fazer de forma síncrona, então a gente vai ter que pendurar ele em

**Gustavo Bertolino:** É o,

**Marcelo Rodrigues (Marcelinho):** paralelo.

**Gustavo Bertolino:** é o que eu tinha sugerido inclusive inicialmente do tipo o customer e o signature confirmation ambos serem disparados, soltos em paralelo.

**Marcelo Rodrigues (Marcelinho):** Boa. Ah, então é isso,

**Gustavo Bertolino:** Isso funcionaria também,

**Marcelo Rodrigues (Marcelinho):** cara.

**Gustavo Bertolino:** né? A partir do quê? A partir do generation,

**Marcelo Rodrigues (Marcelinho):** funciona. É que o que não funciona seria o o contract

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** signature confirmation automatic depender do contract sign at yourure customer.

**Gustavo Bertolino:** Beleza?

**Marcelo Rodrigues (Marcelinho):** Isso não funcionaria.

**Gustavo Bertolino:** Que é o que que é o que eu tinha colocado inicialmente mesmo. Eh,

**Marcelo Rodrigues (Marcelinho):** Isso?

**Gustavo Bertolino:** inicialmente não,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** no meio da conversa lá com o Renato, porque no início eu tinha pensado nesse paralelismo,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** tá?

  
  

### **00:08:47**

  

**Gustavo Bertolino:** Eu tinha até pensado,

**Marcelo Rodrigues (Marcelinho):** boa.

**Gustavo Bertolino:** falei: "Não, porque não não precisa segurar mesmo, né? Eh,

**Marcelo Rodrigues (Marcelinho):** Isso aí é um bom ponto.

**Gustavo Bertolino:** porque é só criar os dois pend, né? Não quer dizer que você tá concluindo alguma coisa, entendeu?

**Marcelo Rodrigues (Marcelinho):** Esatto. ele já tá disponível, né, para

**Gustavo Bertolino:** É isso. Mas aí uma dúvida,

**Marcelo Rodrigues (Marcelinho):** fazer

**Gustavo Bertolino:** o contract signature customer quando tá pending aí que vai mostrar a tela pro cliente assinar ainda não tem nada de assinatura feita ainda.

**Marcelo Rodrigues (Marcelinho):** isso. Exatamente.

**Gustavo Bertolino:** Beleza?

**Marcelo Rodrigues (Marcelinho):** Ele nem começou a cena ainda.

**Gustavo Bertolino:** É porque ele vai ser também eh requisito para eu mostrar o estilado de assinatura,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** é o edit assinatura só olha ele,

**Gustavo Bertolino:** O C é beleza.

**Marcelo Rodrigues (Marcelinho):** na verdade, só olha o customer, né?

**Gustavo Bertolino:** Tá

**Marcelo Rodrigues (Marcelinho):** Ele não olha o automatic. O Automatic, na verdade,

  
  

### **00:09:25**

  

**Gustavo Bertolino:** certo.

**Marcelo Rodrigues (Marcelinho):** ele só vai ser usado, isso é outro ponto, né? O Automatic só vai ser usado pra gente dar continuidade no workflow. A gente nem precisa olhar o do customer no workflow, entendeu? A gente pode olhar em caráter assim de,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** ih, tem um descompasso errado, assinou e não veio depois de X tempo, como monitoria, mas a gente não pode avançar enquanto tiver a confirmação da Click Sign. A gente pode ter esse bug aí, tá? Às vezes sinal da Clickstein pode falhar. Se ele não bater no web hook lá por algum motivo ind disponível, não vai chegar e vai ficar parado. A gente vai ter um probleminha aí, tá? A gente vai ter que ver lá depois para monitorar essa parada.

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** É bem de boa, tá? No temporal lá, cara, você pode chamar as coisas, parece um JavaScript, né? Tipo, você chama coisa e dá uma weight, sabe? Tipo a weight, chama uma sy function e dá a weight.

  
  

### **00:10:16**

  

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Ou você fala, chama uma promise, cara. Tem até promisse. Chama uma prome. Se ela retornar aqui, você aciona esse código. Então você pode fazer uma promise com com timer, vai fazer muita coisa. Então você consegue disparar dois fluxos e fazer tipo um fluxo com time out. Tipo, roda esse daqui, ó. Mas se em X tempo não voltou, opa, tem algo de errado, sinaliza lá. Então você faz tudo quanto é coisa aí.

**Gustavo Bertolino:** Mas essa programação a gente colocaria dentro do orquestrador também, se eu quiser restringir um e forçar um time out para aquela espera, para aquela promessa.

**Marcelo Rodrigues (Marcelinho):** Pode ser, pode ser sim.

**Gustavo Bertolino:** Entendi. Bom,

**Marcelo Rodrigues (Marcelinho):** Ou monitoramento.

**Gustavo Bertolino:** aí um ponto não pode falar, pode concluir,

**Marcelo Rodrigues (Marcelinho):** Não, imagina.

**Gustavo Bertolino:** desculpa.

**Marcelo Rodrigues (Marcelinho):** Não, acho que vale mais fazer por monitoramento, né, para não incomodar, porque a gente não vai reabrir a tarefa de customer.

  
  

### **00:11:05**

  

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** O cliente já assinou,

**Gustavo Bertolino:** É, a parte dele ele já fez, né?

**Marcelo Rodrigues (Marcelinho):** é,

**Gustavo Bertolino:** Foi um problema sistêmico lá em BSP,

**Marcelo Rodrigues (Marcelinho):** a parte já fez.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** É um ticket que a gente vai ter que ter pro sniper.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** É isso aí. Então,

**Gustavo Bertolino:** mas é bom você ter,

**Marcelo Rodrigues (Marcelinho):** talvez,

**Gustavo Bertolino:** é bom você ter levantado porque aí já joga a bola para eles lá, eles ficarem atentos, né? Porque às vezes nem esse eles ficaram tão tão atentos assim,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Eu acho que assim, a gente poderia lançar esse de alguma forma ali essa métrica para pegar no de repente no data do Dog.

**Gustavo Bertolino:** Mm.

**Marcelo Rodrigues (Marcelinho):** Aí, aí começam as coisas, tá vendo? A gente começa, ah, tem uma necessidade, a gente faz lá. Só que na hora que a gente for construir, a gente tem que lembrar que isso é uma meta que vai tá no orquestrador.

  
  

### **00:11:53**

  

**Marcelo Rodrigues (Marcelinho):** Aí, como que a gente faz uma estrutura um pouco mais sustentável para falar? falar, não, isso aqui é uma coisa do produto e não do orquestrador,

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** né, para jogar no painel do produto, enfim,

**Gustavo Bertolino:** Sim,

**Marcelo Rodrigues (Marcelinho):** mas a gente pode começar do jeito mais simples possível, joga na métrica do orquestrador e vai,

**Gustavo Bertolino:** é porque já tem aquele dash baseado nos logos de orquestrador,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** né? Daria para aproveitar ele,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** É de step, na verdade da Low Aplication.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** É direto lá no step da L application. Ninguém conhece orquestrador, esse é outro pulo do gato. Orquestrador é uma caixinha isolada,

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** ninguém nem sabe que ele existe. Inclusive, se matar o orquestrador, ninguém sente. Se botar alguém lá para ficar fazendo pet lá, ninguém tá percebendo que o orquestrador saiu da

  
  

### **00:12:33**

  

**Gustavo Bertolino:** É verdade.

**Marcelo Rodrigues (Marcelinho):** jogada.

**Gustavo Bertolino:** É verdade. Se mata o registrador, o fluxo pode poderia continuar em teoria, né?

**Marcelo Rodrigues (Marcelinho):** Sim, exatamente. Ele é uma peça substituível.

**Gustavo Bertolino:** Ô, Marcelinho, aí voltando essa questão aqui do do workflow, o beleza aí o signature poderia, como eu falei, né, poderia ser paralelizado aqui após o o generation, porque aí a gente só libera os dois como pend.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** Eh, mas aqui o waiting pode ficar tipo sequencial dessa maneira, né? Não, não interfere em nada, certo?

**Marcelo Rodrigues (Marcelinho):** Então quando você coloca o wait for, ele vai literalmente parar aí. Ele não vai avançar pra próxima linha.

**Gustavo Bertolino:** Ah, então isso interfere no paralelismo, né?

**Marcelo Rodrigues (Marcelinho):** Enfim, para você fazer o paralelismo, você vai ter que fazer parecido com o que tá lá no,

**Gustavo Bertolino:** H

**Marcelo Rodrigues (Marcelinho):** na verdade você não precisa nem fazer weight, você só pode mandar um outro crate. Tá vendo que tá, o que que a gente tá fazendo, ó? Create pending step e weight.

  
  

### **00:13:27**

  

**Marcelo Rodrigues (Marcelinho):** Você pode mandar outro create aí. Great, great.

**Gustavo Bertolino:** mudar é só só mudar a lógica que a sequência, desculpa, né?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** Porque aqui tudo é um fluxo assíncrono,

**Marcelo Rodrigues (Marcelinho):** Oight é literalmente sper exatamente.

**Gustavo Bertolino:** porém programado de maneira síncrona, né?

**Marcelo Rodrigues (Marcelinho):** Ele fica bem mais limpo, né, de entender,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** é, é. Então, seria só inverter aqui a ordem, né?

**Marcelo Rodrigues (Marcelinho):** Só inverter a ordem, create pending step junto e já

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** era.

**Gustavo Bertolino:** Deixa eu até já colocar

**Marcelo Rodrigues (Marcelinho):** E aí você espera já o step certinho que é o confirmation,

**Gustavo Bertolino:** aqui.

**Marcelo Rodrigues (Marcelinho):** né? Segui. Ó lá, tá lá bem ali na linha 16. Wait for step status contract signature confirmation completed.

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** Então você já espera que chegue o status de completed dele. Dava para fazer até um DSL aí dentro, cara.

  
  

### **00:14:38**

  

**Gustavo Bertolino:** Um DSL em sentido

**Marcelo Rodrigues (Marcelinho):** É tipo,

**Gustavo Bertolino:** Да.

**Marcelo Rodrigues (Marcelinho):** e ficaria totalmente legível ao invz de fazer a função, né, rate, ó lá, tipo, weight for step status, daria pra gente fazer a função por espaço step parará. Yeah. to be step status completed legível o negócio assim de

**Gustavo Bertolino:** Ah, tá, tá, entendi.

**Marcelo Rodrigues (Marcelinho):** uma DSL com aquelas funções

**Gustavo Bertolino:** Você quer deixar mais próximo de uma linguagem natural assim,

**Marcelo Rodrigues (Marcelinho):** de é daria até para fazer

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** um enfim

**Gustavo Bertolino:** Entendi. Ó, ficaria desse jeito aqui, né? Ó, proposal contract generation, depois os dois pendings de os dois signatur como pending. E aí logo em seguida os dois waitings aqui.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Aí contra e o longboarding automatic. Agora uma dúvida, beleza? a gente vai usar o low onboarding automático e não vai jogar mais pro pro low onboarding eh legado, mas isso não é mais da alçada de BSP, pelo que eu entendi, é da alçada lá do time de Longas controlar isso aqui, né?

  
  

### **00:15:56**

  

**Marcelo Rodrigues (Marcelinho):** controlar o o onboarding.

**Gustavo Bertolino:** Controlar não, mas fazer todo o fluxo que vai ser iniciado aqui, que vai ser engatilhado pelo orquestrador para esse step, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas quem vai acionar é autoect,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** a gente vai ter que bater em algum end point deles.

**Gustavo Bertolino:** tá. Então,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** mas isso já isso,

**Marcelo Rodrigues (Marcelinho):** esse é o É,

**Gustavo Bertolino:** isso a gente tem confirmado. Essa essa é minha dúvida, sabe?

**Marcelo Rodrigues (Marcelinho):** então só ver qual que é o end

**Gustavo Bertolino:** Porque o time lá ele,

**Marcelo Rodrigues (Marcelinho):** point.

**Gustavo Bertolino:** o time eles fizeram até contra quem chão. Esse automátic agora precisa ver se em autocilon dado que vai ficar lá também, se eles fizeram também essa perninha, né?

**Marcelo Rodrigues (Marcelinho):** Sim, é verdade. Porque se é, então precisa confirmar com eles mesmo, cara. Bom ponto, porque o contract assim, a gente precisa saber do onboarding,

**Gustavo Bertolino:** Isso para fechar,

**Marcelo Rodrigues (Marcelinho):** a gente precisa saber da volta do onboarding.

  
  

### **00:16:51**

  

**Gustavo Bertolino:** né? Porque senão a a lápis fica ali no limbo,

**Marcelo Rodrigues (Marcelinho):** É.

**Gustavo Bertolino:** né? Porque assim,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** tem dois cenários, Marcelinho, ou ele ele ou o cenário o cenário ideal, a gente já tem ali tudo implementado para esse step em auton e aí a gente simplesmente segue como a gente fez aqui. Mas se eles fizerem, se eles seguirem pelo plano lá que eles tinham inicialmente que era ah, de contra quem chama-se, vai chamar o long onbarding. Aí a gente precia mudar um pouquinho a rota aqui,

**Marcelo Rodrigues (Marcelinho):** Eu, pelo que a gente tinha conversado, ia ficar dessa maneira, ia ter longboarding. Eu entendi que a gente ia ter sim o end point lá para fazer essa

**Gustavo Bertolino:** tá? Tá. Eu só vou confirmar lá,

**Marcelo Rodrigues (Marcelinho):** chamada.

**Gustavo Bertolino:** vou dar uma, vou dar uma olhada no, no código do, do AL ali e vou ver com o pessoal também ali na trado, mas já jogar ali para eles também. pessoal podemos seguir assim,

**Marcelo Rodrigues (Marcelinho):** É isso.

**Gustavo Bertolino:** né?

  
  

### **00:17:54**

  

**Marcelo Rodrigues (Marcelinho):** É, precisava conferir esses end points. Não vi usem de pantes novos, tá? Tá? Eh, aqueles ali da solução, você bateu lá com eles, né? Que são aqueles de points mesmo. É, na verdade já tá construído, né?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Auto long já tá.

**Gustavo Bertolino:** já tá, é, já tá construído.

**Marcelo Rodrigues (Marcelinho):** Ah, beleza.

**Gustavo Bertolino:** Inclusive o AL já tá pronto ali para reagir a esses a esses steps,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** sabe?

**Marcelo Rodrigues (Marcelinho):** Show. Ah, então beleza. É só da parte do orquestrador. Acho que tá tudo certinho mesmo, cara. É para ser simples mesmo. É uma uma alteração tranquila.

**Gustavo Bertolino:** Boa. É porque o foco é liberar o orquestrador para eles testarem o fluxo saindo do orquestrador de fato,

**Marcelo Rodrigues (Marcelinho):** Ai, deixa eu inclusive agora mudou o fluxo,

**Gustavo Bertolino:** sabe?

  
  

### **00:18:36**

  

**Marcelo Rodrigues (Marcelinho):** tá? O orquestrador também tá seguindo aquele fluxo padrão agora com PR lá que você aprova na para mandar você na sua feure você espera rodar o CI

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** e ele aparece para você lá.

**Gustavo Bertolino:** Ele aparece enfileirado, você

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** fala.

**Marcelo Rodrigues (Marcelinho):** ele aparece lá para você aprovar para mandar para stage.

**Gustavo Bertolino:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** Você não manda mais o merge com stage.

**Gustavo Bertolino:** O entendi.

**Marcelo Rodrigues (Marcelinho):** Lembra que a gente fazia antes?

**Gustavo Bertolino:** Você não você não faz isso mais manualmente. Você coloca lá no no Git Actions o o seu approve ali,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** isso. Uhum.

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** Próprio PR fica lá escrito lá.

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** E aí, esse é o problema só que vai ficar meio que mata-mata, né? Tipo, você bota o seu, mata do outro e aí pode dar não determinist,

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:19:26**

  

**Marcelo Rodrigues (Marcelinho):** Não determin. Então se alguém subir um outro PR lá, seu teste dermine exception, provavelmente porque alguém matou sua demanda lá no ambiente. Só esse ponto é atenção,

**Gustavo Bertolino:** é, por exemplo,

**Marcelo Rodrigues (Marcelinho):** tá?

**Gustavo Bertolino:** eu subo o meu e meu PR com os novos os novos steps, alguma lapra com workflow novo, aí alguém vai lá e sobrescreve. Aí essa lap vai tomar um não um erro não determinístico,

**Marcelo Rodrigues (Marcelinho):** Exato. Porque ele vai tentar na hora que ele fizer o replay pra próxima,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** se ele pegar o código novo da outra pessoa, eu falo: "Pera aí, mas tá se comportando de forma diferente aqui para eu rebobinar o meu estado, para eu chegar até onde eu parei para tudo". e da da pau.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Esse non deterministic justamente para garantir que eu vou conseguir retomar da linha onde parou, entendeu? Porque no cotlin não tem mágica. Como é que eu consigo fazer ele parar naquela linha do cotlin? Você viu lá o weight?

  
  

### **00:20:18**

  

**Marcelo Rodrigues (Marcelinho):** Como é que ele faz aquela magia? Ele simplesmente chama do zero. Ele chama do início a função. E aí na hora que você chama activity,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** ele finge que chamou. Ele só coloca o valor que ele tem lá pronto dele. No nosso caso, esses caras são void, né? Mas imagina que fosse um método que tinha retorno. Ele pega o valor da do evento dele,

**Gustavo Bertolino:** Ага.

**Marcelo Rodrigues (Marcelinho):** porque tem ele fica registrando tudo, né? E ele rebobina, ele entra nesse modo replay e fica só retornando para você na hora falando: "Olha, tá aqui o valor, tá aqui o valor". Você chama o activity, ele já te retorna com o valor pronto que ele tava no cash aqui, que ele já pegou do evento que rodou já até ele chegar naquela linha.

**Gustavo Bertolino:** É Porque como que o negócio pode ficar esperando dias ali,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Gustavo Bertolino:** né? Não tem não, não faz sentido,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** né?

  
  

### **00:21:02**

  

**Marcelo Rodrigues (Marcelinho):** Exatamente. Ele não fica,

**Gustavo Bertolino:** Ele não fica,

**Marcelo Rodrigues (Marcelinho):** ele lança uma exceptionna.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** Ele lança uma exception interna de interrupt exception e aí ele mesmo intercepta aquilo. Beleza, ele deixa deixa rolar. Então o processo morre. Aí quando ele tem uma retomada, ele vai lá, entra, ele ativa uma flag de replay e chama no início. E aí quando essa flag de replay tá ativa, ele fica rebobinando esse cara aí de novo até chegar naquele ponto. Chegou naquele ponto, eu tenho agora esgotei meus minha meu histórico, vou chamar de verdade. Eu desligo a flag, não é mais replay. Agora é para valer. Próximo activity, ele chama de verdade e grava no story, que aí quando ele chama activity, a activity também é assivity na verdade ela é a sync. Ela funciona sync do ponto de vista de modelagem,

**Gustavo Bertolino:** Olha,

**Marcelo Rodrigues (Marcelinho):** mas ela é a sync na exção.

  
  

### **00:21:50**

  

**Marcelo Rodrigues (Marcelinho):** Então ela também lança uma interrupt interrupt exception. E aí quem roda essa activity é outro pod que vai chamar lá a parada lá. Por isso que tem retry funcionando certinho. Pode ver que não tem um trycat. Você chama assim nenhum triket.

**Gustavo Bertolino:** Eh

**Marcelo Rodrigues (Marcelinho):** Porque onde que vai dar erro? Vai dar erro naquele retry ali daquela activity.

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** Ele garante de forma isolada que aquela activity vai rodar uma hora. Se ela não rodar, ele vai levantar e falar: "Olha, cara, não consegui mais, ó. Tentei três vezes aqui e não deu certo, né? Enfim, quantas vezes você tiver configurado." Então, os retr também estão embutidos em cada método que você chama de activity. Então tem poridade

**Gustavo Bertolino:** Então, quando eu chamo activity lá para criar a lap com criar o step com status

**Marcelo Rodrigues (Marcelinho):** do

**Gustavo Bertolino:** pending, eu tô fazendo exatamente esse processo aí.

**Marcelo Rodrigues (Marcelinho):** fazer esse processo. Se a lap cair, ele vai ficar dando retry.

  
  

### **00:22:44**

  

**Marcelo Rodrigues (Marcelinho):** Ele não vai lançar para você lá,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** ele vai ficar dando retry. E se não conseguir, ele tentou, esgotou tudo, ele entra em estado de falha.

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** Ou seja, você nunca precisa se preocupar com falha naquele código principal,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** porque vai ser tratado de outra forma. Ele tá interrompendo a parando. É muito doido, né? Ele como se ele parasse a programação assim e fala: "Cara, deu problema. Resolve aí primeiro essa parada, restabelece o serviço." Restabeleceu, beleza. Aí você dá o sinal para ele, continua. E aí ele retoma exatamente onde ele parou, sem nenhum trquet misturando lá naquele código original que orquestra.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** ficar bem poderoso,

**Gustavo Bertolino:** Mas essa essa tentativa eu posso manejar ela,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** configurar ela dentro do

**Marcelo Rodrigues (Marcelinho):** Pode.

**Gustavo Bertolino:** tempo.

  
  

### **00:23:28**

  

**Marcelo Rodrigues (Marcelinho):** Uhum. E eu acho que até por activity você consegue customizar também. Não, quero que essa activity mude e tal.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Você consegue configurar tudo isso. No fim, o Temporal, ele é um grande Cafka. Essa é a ideia. Ele,

**Gustavo Bertolino:** Eh

**Marcelo Rodrigues (Marcelinho):** o Temporal Server, ele trabalha como se fosse um Cafka.

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** é só evento que chega para ele com os dados lá e ele vai distribuindo. Olha, agora tem esses outro evento e aí tem os carinhas que são workers que conectam lá, os pods lá que estão esperando esse worker, eles ficam fazendo fazendo puling lá e falando: "Ô, vim da próxima aí." Acho que ele vai puxando e vai

**Gustavo Bertolino:** E o step ali seria quase que um offset,

**Marcelo Rodrigues (Marcelinho):** rodando.

**Gustavo Bertolino:** né? Ó, eu r pode esse aqui, ah, tá completo, então vai pro pró pulo pro próximo, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Porque o offset ali tem um esquema de você consumir e

**Marcelo Rodrigues (Marcelinho):** Só

  
  

### **00:24:15**

  

**Gustavo Bertolino:** cada partição, né, teria um offset diferente para pular pra próxima mensagem, né?

**Marcelo Rodrigues (Marcelinho):** isso é tipo o que tá disponível para aquele cara lá que aí vai ter várias, vai ser um misturadão, né? e várias instâncias, várias coisas ao mesmo tempo, ele vai tá lá. E aí são dois, são duas visões,

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** um é workflow, outro é activity. Então, workflow e activity são duas coisas diferentes que rodam no client. Então, você pode ter inclusive no mesmo pod ou em pod separados até se você quiser, você pode configurar isso. Não, eu quero um pod exclusivo só paraas activity. Você pode fazer isso. No nosso caso, não, a gente deixa tudo junto. Activity e coisa no mesmo pod. Mas daria para você segregar. Então, workflow só roda nesse pod aqui. Active só roda nesse pod aqui. Mas o que que a gente vai fazer que já tá no nosso roadmap? A gente vai isolar. A gente roda os dois juntos, workflow e activity, mas a gente vai isolar auto equct de home equity.

  
  

### **00:25:17**

  

**Marcelo Rodrigues (Marcelinho):** A gente vai isolar por produto. Então vou ter X pods por produto, sei lá, dois pods, dois pods para home, dois pods para auto separados. Se você bagunçar alguma coisa aqui, não bagunça o outro lá.

**Gustavo Bertolino:** Não bagunça do

**Marcelo Rodrigues (Marcelinho):** É totalmente isolado.

**Gustavo Bertolino:** outro.

**Marcelo Rodrigues (Marcelinho):** Ele tem nenhum space isolado, inclusive é uma infraestrutura WS separada no cloud. Quando você cria uma name space separada, você cria uma infraestrutura separada na WS para rodar aquilo lá. Porque o quando chegar lá no temporal cloud,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** você definir lá, eu quero um novo namespace. Então ele sobe uma infraestrutura para você, tudo configuradinho já pronto com temp server lá. E aí criando um space diferente, ele tá isolado. Então o processamento de home, se você detonar aqui, você vai infra até do de lá, não vai impactar em nada porque a é infraada, é outra máquina rodando.

**Gustavo Bertolino:** Entendi. Ô, Marcelinho, deixa eu te perguntar uma coisa, cara.

  
  

### **00:26:16**

  

**Gustavo Bertolino:** Eh, será que esse fluxo novo serve pros dois tipos de produto que a gente tem aqui? produto não, mas os tipos de de proposta restructuring e first low,

**Marcelo Rodrigues (Marcelinho):** Ótima pergunta, cara.

**Gustavo Bertolino:** porque

**Marcelo Rodrigues (Marcelinho):** A gente vai ter que fazer um if. Eu esqueci desse detalhe. Não podemos ligar

**Gustavo Bertolino:** eu vejo que é porque assim,

**Marcelo Rodrigues (Marcelinho):** ainda.

**Gustavo Bertolino:** eu vi que aqui, ó, é para ambos, né? Ó,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Gustavo Bertolino:** esse esse esse pedaço de workflow

**Marcelo Rodrigues (Marcelinho):** para ambos. Ótimo ponto, cara.

**Gustavo Bertolino:** aqui

**Marcelo Rodrigues (Marcelinho):** Você vai ter que fazer um if operation aí para olhar a chave. Vamos ter que criar a chave separada. A gente vai ter que criar chave separada.

**Gustavo Bertolino:** porque restruct restructing não.

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Bertolino:** What? vai poder rodar esse fluxo de contrato novo, de de steps novos.

**Marcelo Rodrigues (Marcelinho):** Pelo que eu entendi a princípio, não é o que eu acho estranho,

**Gustavo Bertolino:** Uhum.

  
  

### **00:27:08**

  

**Marcelo Rodrigues (Marcelinho):** porque não é autoect que sempre chama lá, mas enfim, pode ser que o fluxo de BSP não esteja preparado ainda pro fluxo de top, né? Mas é um ótimo ponto,

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** cara. Esqueci disso daí. A gente vai ter que criar não uma tag, mas duas tags. E aí vai ter que fazer o if. Aí se operation, olha essa tag, se outra operation, olha essa outra tag. E aí lá na no cadastro de tags, a gente só cadastra lá no início, né? A gente só cadastra a tag de autoec. É como se a gente desligasse a outra tag, entendeu?

**Gustavo Bertolino:** É, poderia poderia ser o mesmo change de ID,

**Marcelo Rodrigues (Marcelinho):** Se você não cadastra,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** então é que se for o mesmo change ID, a partir da hora que você coloca naquela listinha lá de change ID, você ligou a fature flag, porque ela serve tanto para subir o metadado lá no templo quanto para rodar de fato, entendeu?

  
  

### **00:28:06**

  

**Marcelo Rodrigues (Marcelinho):** Se isso, register change ID,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** você pode colocar a verificação lá. is activity. I active, mas se você não colocar ela aí, ela tá desligada. Então você pode mandar o if lá,

**Gustavo Bertolino:** Isso é isso.

**Marcelo Rodrigues (Marcelinho):** mas não colocar aí.

**Gustavo Bertolino:** Aham.

**Marcelo Rodrigues (Marcelinho):** Só que que acontece? A gente já quer ativar o nosso. Então aí a gente vai ter que colocar só a nossa chave de forilona. Então a gente vai ter que criar dois change ids, mas só registrar o nosso aí.

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** Acho que o enum pode ser criado, só não só não cadastra aí dentro. E aí lá no if você já pode até deixar olhando esse cara aí porque sempre vai ficar dando falso falso e

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** falso.

**Gustavo Bertolino:** Ah.

**Marcelo Rodrigues (Marcelinho):** Aí quando o pessoal fala não pode ativar agora eles ativam aí e só vem aqui cria um PR register change ID ele só coloca o PR deles ali. Já era.

  
  

### **00:28:51**

  

**Marcelo Rodrigues (Marcelinho):** Para não ter nem que mexer na nossa. Acho melhor mais fácil porque como a gente já tá com a mão na mapa, a gente já sabe, já testou e tá redondinho, né? a gente já deixa pronto para eles, porque aí eles só vem e mexe no register ali. Inclusive, esse register tá onde?

**Gustavo Bertolino:** Então o register tá só no workflow de de first low.

**Marcelo Rodrigues (Marcelinho):** É, então esse é um outro ponto, né? A gente tá misturando os dois register aí, né? Por que que acontece?

**Gustavo Bertolino:** Na verdade ele tá ele tá só para para long. Por quê? Porque para esse fluxo aqui depois de contrato ainda não tem nenhuma diferenciação, né?

**Marcelo Rodrigues (Marcelinho):** Ele não tem nada, né? Como é que eles fazem lá? Ele não tem nada. Nada mesmo.

**Gustavo Bertolino:** Eu acho que é o mesmo fluxo que que é utilizado, ó. Inclusive, o ABC também tá aqui,

**Marcelo Rodrigues (Marcelinho):** Não é que tem outro restructoring.

**Gustavo Bertolino:** ó.

**Marcelo Rodrigues (Marcelinho):** É que tem outro de restructor, não é que é assim,

  
  

### **00:29:43**

  

**Gustavo Bertolino:** Угу.

**Marcelo Rodrigues (Marcelinho):** não tinha essa classe base antes, tá? Isso aí foi um per do Aurélio lá que ele na verdade não do bote do Aurélio lá. Ele viu duplicidade, ele criou isso daí. Eu falei: "Cara, não é a melhor forma de resolver, mas já melhora". E a gente aprovou e o bote mandou para dentro. Mas na verdade aí não é o ideal fazer esse base aí, tá? Isso aí vai morrer, tá? Não faz sentido essa herança. Essa herança ficou muito estranha. Mas beleza, já melhorou porque evitou duplicidade de código,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** porque tinha duplicidade de código que era pior.

**Gustavo Bertolino:** é,

**Marcelo Rodrigues (Marcelinho):** O sistema de

**Gustavo Bertolino:** tá o o o de BSP tá sendo utilizado por ambos,

**Marcelo Rodrigues (Marcelinho):** resting.

**Gustavo Bertolino:** ó. Tá vendo? A partir desse ponto aqui,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** ó.

**Marcelo Rodrigues (Marcelinho):** Então, mas dá uma olhada lá no outro, no impláfow deles de

  
  

### **00:30:32**

  

**Gustavo Bertolino:** do restor,

**Marcelo Rodrigues (Marcelinho):** restructor. É, dá uma olhada lá,

**Gustavo Bertolino:** certo?

**Marcelo Rodrigues (Marcelinho):** vê se ele tem alguma coisa de se eles usam alguma coisa.

**Gustavo Bertolino:** Então não tem, cara. Ó, deveria tá aqui.

**Marcelo Rodrigues (Marcelinho):** Eles não usam nenhuma fit flag.

**Gustavo Bertolino:** Deveria tá deveria estar aqui no começo, né? Ó,

**Marcelo Rodrigues (Marcelinho):** Eles não usam nenhuma fiture flag.

**Gustavo Bertolino:** pelo que eu tô vendo, não, cara.

**Marcelo Rodrigues (Marcelinho):** Oxe, apareceu um negócio que eu falei: "Eita, um Uber que pediram um Uber para mim?" Não, o negócio do Mercado Livre, cara, parece um Uber, ó. Caramba, velho.

**Gustavo Bertolino:** Ó, você pedindo over

**Marcelo Rodrigues (Marcelinho):** Tá chegando. Caramba, do nada.

**Gustavo Bertolino:** aí.

**Marcelo Rodrigues (Marcelinho):** Então eles ele não tem nenhum registro, não tem nenhum if aí.

**Gustavo Bertolino:** É porque acho que eles não não fizeram nenhum fork,

**Marcelo Rodrigues (Marcelinho):** Então

**Gustavo Bertolino:** né? Não não precisaram fazer nenhum tipo de alteração que que precisava de convivência, né?

  
  

### **00:31:19**

  

**Marcelo Rodrigues (Marcelinho):** hum,

**Gustavo Bertolino:** E a única explicação de não ter é

**Marcelo Rodrigues (Marcelinho):** mesmo, cara. Vamos criar só a nossa feature, então. Porque porque por que que eu perguntei isso?

**Gustavo Bertolino:** isso.

**Marcelo Rodrigues (Marcelinho):** Porque tá vendo que a a quando é quando é restructing workflow imply, se você mexer em alguma coisa aí o code desse cara são os dois times. Então a gente consegue aprovar e eles também conseguem aprovar sem a nossa aprovação.

**Gustavo Bertolino:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Eles conseguem emergir o PR sem nossa aprovação quando é esse arquivo. Agora, quando é todo o resto, só nós conseguimos. Então,

**Gustavo Bertolino:** Não.

**Marcelo Rodrigues (Marcelinho):** de qualquer forma, se eles forem mexer ali, eles vão ter que chamar a gente de novo.

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Então, vamos, vamos pelo caminho mais simples mesmo. Acho que vale até a gente confirmar com o Renato lá. Renato não tá realmente preparado. E se BSP tivesse preparada para lidar com isso, daria pra gente ligar pros dois, né?

  
  

### **00:32:16**

  

**Marcelo Rodrigues (Marcelinho):** Eu lembro que da última vez que ele falou tinha que est desligado mesmo, não podia ativar para restruct.

**Gustavo Bertolino:** É porque assim, na nossa estratégia aqui, cara, ele só vai valer para first low, entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso. Se a gente botar o if operation, só se a gente botar o if operation aí para olhar, senão vai para todo mundo. Pode ver que o o carinha ali tá no base, ó. Wait for step status aí que é onde você vai derivar. Ah, ou você tá chamando antes.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** A ideia é chamar antes.

**Gustavo Bertolino:** é, a ideia é chamar antes, entendeu?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Gustavo Bertolino:** porque assim, eh,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Gustavo Bertolino:** eu vou ter Te os steps aqui, o todos os steps do workfow do de contracts atualmente estão sendo chamados aqui, ó.

**Marcelo Rodrigues (Marcelinho):** Vi,

**Gustavo Bertolino:** Então eu vou bfurcar antes, né? Então eu não vou ter, eu não vou eu não vou interferir,

**Marcelo Rodrigues (Marcelinho):** verdade.

**Gustavo Bertolino:** eu não vou alterar esse cara aqui, entendeu?

  
  

### **00:33:14**

  

**Gustavo Bertolino:** Não vou mexer aqui no base, eu vou mexer no de

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Gustavo Bertolino:** auto

**Marcelo Rodrigues (Marcelinho):** É, se você vai chamar outro ali. É.

**Gustavo Bertolino:** porque assim,

**Marcelo Rodrigues (Marcelinho):** Faz

**Gustavo Bertolino:** ó, olhando aqui pro workflow,

**Marcelo Rodrigues (Marcelinho):** sentido.

**Gustavo Bertolino:** eu tenho que deixar os as lápis em voo antes do deploy, rodando esse aqui e pros novos, assim que eu deploiar o workflow novo,

**Marcelo Rodrigues (Marcelinho):** É, é que aí é só achar uma raiz, né? Quer ver? Entra nele aí, ó.

**Gustavo Bertolino:** isso.

**Marcelo Rodrigues (Marcelinho):** Execute payment boarding. Aí, isso é, a ideia é você colocar aí dentro isso,

**Gustavo Bertolino:** Isso,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** isso, exatamente.

**Marcelo Rodrigues (Marcelinho):** Entendi,

**Gustavo Bertolino:** E aí eu vou ter as verificações de change ID aqui e tudo mais, mas é aqui.

**Marcelo Rodrigues (Marcelinho):** entendi. Ah, então

**Gustavo Bertolino:** Então assim, o workflow restructuring,

**Marcelo Rodrigues (Marcelinho):** beleza.

**Gustavo Bertolino:** ele segue chamando esse cara aqui.

  
  

### **00:34:00**

  

**Marcelo Rodrigues (Marcelinho):** E o novo fluxo você vai implementar aí dentro, não vai ser no base,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** não faz no base. É isso que eu tô dizendo.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Gustavo Bertolino:** Eu vou vou implementar só no no first low,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Gustavo Bertolino:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Isso não show, cara. Vamos por esse caminho. Porque o que que eu tava querendo fazer? Eu tava querendo, já tinha tratado isso tudo com a IA, tá? Mas de uma segurada aqui porque tô priorizando outras coisas, mas reorganizar isso aí, cara, porque a gente tá com a visão inicial para aprender. Vamos fazer sequencial para aprender. Beleza, agora a gente aprendeu. Agora acho que tá na hora. O negócio já vai crescer um bocado e tá na hora da gente melhorar.

**Gustavo Bertolino:** Ага.

**Marcelo Rodrigues (Marcelinho):** Então é isso que a gente vai ter que fazer lá para melhorar, entendeu? olhar ali e eu pensei já numa ideia da gente deixar orientado objeto e o recorte dessa orientação objeto vai ficar bem melhor, porque a gente vai tratar cenários específicos com objetos compartilhados que já fazem o trampo, entendeu?

  
  

### **00:34:51**

  

**Marcelo Rodrigues (Marcelinho):** E retém estado em memória,

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** inclusive.

**Gustavo Bertolino:** É como se fosse um decorator. Ele vai delegando paraas partes que eu quero que eu quero que faça determinada coisa, sem usar herança, por exemplo, usar mais composição,

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Vai ser totalmente composição. Exatamente isso.

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Aí você, por exemplo, ah,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** eu quero fazer uma estrutura de work, ó, quero fazer aquela estrutura da BSP. Isso aí vai virar uma classe. E aí na classe de BSP eu tenho as duas opções. Ou eu conduzo o processo, inicie o processo XPTO controlado por BSP ou inicie o

**Gustavo Bertolino:** Угуm.

**Marcelo Rodrigues (Marcelinho):** processo normal, tipo, né? O, a gente coloca o deprecated no de cima, um @dprecated já nasce deprecado, deixa ele lá e para usar o de baixo, tipo isso. E aí no aí a gente tem a mesma classe, essa mesma classe serve para restructor e para autoepectilons, mas eles migram na no tempo deles.

  
  

### **00:35:50**

  

**Marcelo Rodrigues (Marcelinho):** E aí de novo com aquele IF maroto lá realmente no do lado deles, a torfow deles.

**Gustavo Bertolino:** para BFK pro BS pro pro fluxo de BSP que eles que eles desejarem, né?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Uhum. Entendi.

**Marcelo Rodrigues (Marcelinho):** Так.

**Gustavo Bertolino:** Beleza. Ô, então eu vou levar esse esse eu vou abrir abrir o PR aqui já, Marcelinho. Aí já coloca um code review ali, você já faz um pente fino ali, porque a ideia é ter esse PR pronto ainda hoje para liberar ali para pra stage já para tipo já o pessoal eh liberado para testar e tudo mais. Esse é o meu objetivo hoje.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Gustavo Bertolino:** E aí também já vou já vou dar um fazer um dip ali no AL, porque aí eu vejo se tá chamando, se tem a estrutura para resolver ali o longboard em automatic, se ele tá reagindo,

**Marcelo Rodrigues (Marcelinho):** Na boa, cara.

**Gustavo Bertolino:** chamando algum sistema de L ali já e tudo mais.

**Marcelo Rodrigues (Marcelinho):** Fou muito bom,

**Gustavo Bertolino:** Beleza? Aí uma última dúvida,

**Marcelo Rodrigues (Marcelinho):** cara.

**Gustavo Bertolino:** você acha que é melhor um change ID só ou um change ID para cada step igual o Vem fazendo?

  
  

### **00:36:59**

  

**Marcelo Rodrigues (Marcelinho):** Não, um só mesmo,

**Gustavo Bertolino:** Um só,

**Marcelo Rodrigues (Marcelinho):** porque na verdade quanto menos tinha de ID,

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** melhor.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto.

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** E aí, como você já vai bifurcar, tipo,

**Gustavo Bertolino:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** de direcionar para uma sequência A ou B, aí você usa só um if num change ID só. Se ele tá ligado, ele vai pro novo, senão vai pro

**Gustavo Bertolino:** Beleza, fechou.

**Marcelo Rodrigues (Marcelinho):** outro.

**Gustavo Bertolino:** Então, acho que é isso, cara. Vou focar aí no aqui no PR já para colocar ali para review.

**Marcelo Rodrigues (Marcelinho):** Show. Fechou. É, quando é um assunto só, vale, tá ali. Agora,

**Gustavo Bertolino:** Você

**Marcelo Rodrigues (Marcelinho):** quando são assuntos diferentes, aí vale separar, porque aí você ganha aquela vantagem de, tipo, subir em momentos diferentes, né?

**Gustavo Bertolino:** fala do que exatamente, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Por exemplo, eu tenho uma alteração, eu tenho dois documentos, residência de renda.

  
  

### **00:37:46**

  

**Marcelo Rodrigues (Marcelinho):** Por que que ficou separado?

**Gustavo Bertolino:** Ah, tá,

**Marcelo Rodrigues (Marcelinho):** Porque ainda vou construir o de renda,

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** mas eu tô o de residência já tá pronto, então mando antes. É só para ir.

**Gustavo Bertolino:** Hum,

**Marcelo Rodrigues (Marcelinho):** Agora, se eles fossem até em momentos separados, mas sem não faz sentido e faz sentido ligar só junto,

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** porque só vai funcionar junto, você poderia inclusive criar uma variável aí, tá? Dá para você criar nessa classe, ela é essa do workflow, ela não é compartilhada, ela não é eh singleton, tá? Ela tem estado,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** pode ver que ela tem variável privada aí dentro lá em cima, porque toda vez que ele, toda vez que workflow vai ser reconduzido, ele dá new nessa classe. Aí todas as variáveis nascem vazias e aí ele vai rebobinar todos os eventos, tudo de novo para refazer tudo que tava em memória,

**Gustavo Bertolino:** Mas então ele não é singlon,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Gustavo Bertolino:** ele é para cada request. Ele cria uma

  
  

### **00:38:39**

  

**Marcelo Rodrigues (Marcelinho):** Para cada request, ele cria de novo,

**Gustavo Bertolino:** instância.

**Marcelo Rodrigues (Marcelinho):** da new. para cada volta dessa instância, ele dá new de novo nela. Então ele tem seu overhead, ele dá new na classe de novo,

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** rebubina os eventos. Por que ele rebobina os eventos? para remontar todas esses essas variáveis internas que foram perdidas, o estado delas foram perdido que lembra que matou e foi embora, o processo morreu. Como é que eu retomo ela? Eu retomo rebobinando os eventos e eu fico chamando todos os métodos na ordem que eles foram executando. Então eu chamo o método aqui, pá, ele vai rodar e vai chamar activity. Eu venho aqui e injeto o valor, ele vai reagir e chama outra coisa. Eu injeto o valor e fica nessa. E aí, ah, não, aqui, ó, antes de de chamar essa activity, antes de eu responder essa activity, o que aconteceu antes foi mandar um signal, tal. Ele vem aqui e manda um signal, ele simula.

  
  

### **00:39:27**

  

**Marcelo Rodrigues (Marcelinho):** exatamente na hora que aconteceu as coisas, entendeu? Aí que acontece, esse signal, por exemplo, ele faz,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** ó, pode ver que o signal vai lá e preenche a variável de step, o mapinha aí de steps. Tudo que é externo, o jeito de você trabalhar com ele é tudo em memória. Você teve um sinal externo, você vai lá e atualiza a memória. Vai lá e atualiza a memória. Você só faz isso.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Você não entra em contato com nada. só atualiza o estado da memória. E aí aquele weight, se eu coloco uma condição olhando uma propriedade, toda vez que ele roda lá, aquele aquela condição que você passou para ele como referência, ele vai rodar para ver se alterou, entendeu? Se retornar true para ele, opa, agora posso continuar. Aí ele manda um sinal para continuar o fluxo. Então ele dá um revaluate naquele cara que tá waiting. Toda vez que tem um sinal externo, ele processa o sinal externo, utiliza a memória e depois roda um reprocessar para ver se aqueles waiting que estão parado lá se liberou alguma.

  
  

### **00:40:30**

  

**Marcelo Rodrigues (Marcelinho):** É assim que a mecânica da coisa funciona, né? Vai tudo encaixadinho pelo Window.

**Gustavo Bertolino:** Mas, por exemplo, ele é ele cria uma nova instância por request ou por low ou por ou por proposta, por lap que passa por aqui?

**Marcelo Rodrigues (Marcelinho):** Ele é por ação mesmo, tipo ação de ponto de continuação. É bem agressivo, porque imagina, ó, dei new nele,

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** certo? Tô startando workflow, criei a lap e start workflow. Quando ele se dá o start workflow, o que que ele vai fazer? da new na classe e ele chama o starter flow.

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** Primeira coisa que o starter flow vai fazer, cria o step pending, certo? Só que ele chama activity. Que que vai acontecer?

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Ah, você chamou activity, abort exception, sai para fora, mata todo o objeto,

**Gustavo Bertolino:** Ah, ele termina o processo, né? Eu esqueço disso que tem um

**Marcelo Rodrigues (Marcelinho):** termina o processo.

  
  

### **00:41:24**

  

**Marcelo Rodrigues (Marcelinho):** Aí, ah,

**Gustavo Bertolino:** ali.

**Marcelo Rodrigues (Marcelinho):** vou precisa retomar. Chegou uma mensagem lá, ó. Precisa retomar. Que que ele faz? Dá, chama, dá new de novo na classe,

**Gustavo Bertolino:** Viu de novo,

**Marcelo Rodrigues (Marcelinho):** chama o objeto. Exatamente.

**Gustavo Bertolino:** mas já preenchendo o que ele já rodou anteriormente,

**Marcelo Rodrigues (Marcelinho):** Aí ele vai falar exatamente.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Então ele remonta todo aquele objeto que tá ali internamente na memória. Por isso que não tem nenhum hacking. Inclusive você pode refaturar a vontade que não quebra, desde que você respeite a premissa da questão do comportamento igual. E aí, como a gente tem teste integrado aí em cima, vai valer. validar isso pra gente. Ele valida que não teve nenhuma alteração.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então você só refatório do jeito que você quiser, roda o teste e aí funcionou o teste? Funcionou.

  
  

### **00:42:06**

  

**Marcelo Rodrigues (Marcelinho):** Então tá beleza.

**Gustavo Bertolino:** Agora você muda o workflow, aí você quebra a estrutura. É isso que você tá falando, né?

**Marcelo Rodrigues (Marcelinho):** Isso. Se você não fizer o if maroto aí de change id você vai quebrar porque ele na hora dele rebobinar e falar: "Pera aí, não era o que esperar. Você tá me chamando B, mas eu esperava que você me chamasse A para eu te dar o resultado. Aí ele lança um determinística e para aí.

**Gustavo Bertolino:** Sim, beleza. É, vamos aprendendo aí. A,

**Marcelo Rodrigues (Marcelinho):** E tem bastante usante,

**Gustavo Bertolino:** sei.

**Marcelo Rodrigues (Marcelinho):** tem bastante gente usando, né?

**Gustavo Bertolino:** Ô,

**Marcelo Rodrigues (Marcelinho):** Agora tem

**Gustavo Bertolino:** o eu acho que o Food tá usando, viu, cara? Eu vi pessoal de tec lá em algum blog,

**Marcelo Rodrigues (Marcelinho):** é

**Gustavo Bertolino:** eles mencionaram a questão do eh do temporalo,

**Marcelo Rodrigues (Marcelinho):** muito bom, cara. É muito bom mesmo o

**Gustavo Bertolino:** porque lá tem muito, por exemplo,

**Marcelo Rodrigues (Marcelinho):** tempo.

  
  

### **00:43:00**

  

**Gustavo Bertolino:** eu trabalhei um tempo, eu trabalhei um tempo lá, né? E tem tem todo tem toda a estrutura de otimização de rotas. E o Temporo faz pro temp para eles esse modelo do Tempor faz muito sentido, sabe? Porque tudo lá era baseado em máquina de estado na época que eu tava.

**Marcelo Rodrigues (Marcelinho):** Então facilita muito,

**Gustavo Bertolino:** Inclusive era implementado com a com o framework do Spring,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** a máquina de estado que eles tinham lá no dentro do sistema de otimizador de rotas.

**Marcelo Rodrigues (Marcelinho):** Mas a treta que é por evento,

**Gustavo Bertolino:** E é nossa cara,

**Marcelo Rodrigues (Marcelinho):** né? Não mantém igual, né?

**Gustavo Bertolino:** era um negócio, o sistema mais legal, um dos sistemas mais legais que eu trabalhei assim, cara,

**Marcelo Rodrigues (Marcelinho):** Oi,

**Gustavo Bertolino:** porque era tinha os algoritmos, né, eh, que implementavam as heurísticas e e as soluções de de otimização mesmo, cacheiro viajante e tudo mais. E eles tinham outras abordagens com janela de tempo. Então, aí você muda um pouco a heurística, né? você tem a janela de tempo ali como como restrição da sua função e era tudo baseado em função objetivo mesmo, sabe?

  
  

### **00:44:02**

  

**Gustavo Bertolino:** Buscando solução, buscando soluções. Eh, dentre as soluções que eu montei, qual que é a melhor, né? Tipo,

**Marcelo Rodrigues (Marcelinho):** Olha

**Gustavo Bertolino:** era basicamente essa a estrutura ali do desse sistema,

**Marcelo Rodrigues (Marcelinho):** que

**Gustavo Bertolino:** o a saída, o output, né?

**Marcelo Rodrigues (Marcelinho):** legal.

**Gustavo Bertolino:** Então tinha muito e tinha e ele tinha que ter muita muita cautela ali em qual passo qual qual step, qual o passo que ele ia adiante, né? Então, ah,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Bertolino:** tá, o entregador chegou, ah, não, agora ele pegou o o pacote, despachou, ah, não, agora ele chegou na no residência. Então, tinha um tinha uma invariante de steps ali muito forte, né? Não poderia desvirtuar daquilo, né? Então, na época era feito com spring, né, e muito, muita estrutura síncrona por trás, cáfica e SQS. Mas agora eu recentemente eu ouvi o pessoal falando do do uso do temporol lá, o que Faz muito sentido, sabe?

**Marcelo Rodrigues (Marcelinho):** Oi, que legal, cara. É, então o tranquilo parece que tava usando também,

  
  

### **00:45:01**

  

**Gustavo Bertolino:** Muito massa.

**Marcelo Rodrigues (Marcelinho):** né? Eu vi comentar alguma coisa

**Gustavo Bertolino:** Ah, eu não conheci ele,

**Marcelo Rodrigues (Marcelinho):** assim.

**Gustavo Bertolino:** mas eu ouço ouço bastante dele. Ele trabalha em alguma

**Marcelo Rodrigues (Marcelinho):** Eu não lembro para onde que ele foi,

**Gustavo Bertolino:** fintec,

**Marcelo Rodrigues (Marcelinho):** cara. Foi tanta gente que saiu. Eu não lembro mais quem foi para onde.

**Gustavo Bertolino:** mas ele tem usado também.

**Marcelo Rodrigues (Marcelinho):** Acho que é fintec também. É, ele tá abusando lá também. Parece o pessoal falou lá. Ah, mas é bem legal, cara. Isso aí ajuda demais mesmo. Ah, tanto que você viu lá o pressure test lá, eu tava comentei lá no,

**Gustavo Bertolino:** Ó,

**Marcelo Rodrigues (Marcelinho):** mandei uma mensagem lá no product lá no componentes Prodtech compartilhando.

**Gustavo Bertolino:** eu não cheguei a ver não, ô Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Eu te mandar o link. Eu eu gravei pra Tati,

**Gustavo Bertolino:** M.

  
  

### **00:45:50**

  

**Marcelo Rodrigues (Marcelinho):** né, explicando o que que era essa parada aí e tal, né? Ela tava de férias, ela não pegou nada disso e aí expliquei ali, né?

**Gustavo Bertolino:** E ela conseguiu pegar assim a essência,

**Marcelo Rodrigues (Marcelinho):** Aí tem até o vídeo ali também.

**Gustavo Bertolino:** o espírito da coisa,

**Marcelo Rodrigues (Marcelinho):** Eu fiz a síncrona,

**Gustavo Bertolino:** o valor.

**Marcelo Rodrigues (Marcelinho):** eu só gravei um vídeo solto para ela ver.

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Ainda não viu.

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** Mas é isso aí. Lá eu expliquei do sistema. Aí dá para você pular essa parte aí.

**Gustavo Bertolino:** Massa.

**Marcelo Rodrigues (Marcelinho):** Aí você vê direto lá o pressure test que eu expliquei os cenários que tem, né?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** O que que a gente tá fazendo também de roadmap.

**Gustavo Bertolino:** acho que traduzindo para uma linguagem mais de negócio, pode ser uma oportunidade ali para eles ficarem mais próximos do orquestrador, né, cara? Acho que entend entender um pouco mais e ficar sair um pouquinho dessa dessa ansiedade. Não, mas será que a gente tá indo no caminho certo ali pro pra estrutura nova,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** né, de de orquestração e

**Marcelo Rodrigues (Marcelinho):** exatamente.

**Gustavo Bertolino:** tal?

**Marcelo Rodrigues (Marcelinho):** Eu tenho até amanhã para entregar isso aí funcionando o relatório saindo lá bonitinho.

**Gustavo Bertolino:** Eita\!

**Marcelo Rodrigues (Marcelinho):** Visão de negócio.

**Gustavo Bertolino:** Não vai dar certo, cara.

**Marcelo Rodrigues (Marcelinho):** Mas fechou,

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** cara.

**Gustavo Bertolino:** Beleza, fechou.

**Marcelo Rodrigues (Marcelinho):** Tem outro agora.

**Gustavo Bertolino:** Ô, obrigado pela ajuda, viu,

**Marcelo Rodrigues (Marcelinho):** Imagina,

**Gustavo Bertolino:** cara?

**Marcelo Rodrigues (Marcelinho):** cara. Tamos junto. Precisar aí d um toque.

**Gustavo Bertolino:** Beleza. Dou sim.

**Marcelo Rodrigues (Marcelinho):** Valeu, mano.

**Gustavo Bertolino:** Muito bem,

**Marcelo Rodrigues (Marcelinho):** Até mais.

**Gustavo Bertolino:** valeu.

  
  

### **A transcrição foi encerrada após 00:47:05**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr