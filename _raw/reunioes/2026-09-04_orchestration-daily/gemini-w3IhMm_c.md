# **ð Observações**  

 set. 4, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA5MDRUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?usp=drive_web&tab=t.4zva42hmcdr2) 

  
  

### **Resumo**

O encontro alinhou atualizações técnicas e melhorias operacionais, além de definir estratégias para atualizações de UF.  
  
**Progresso de tarefas técnicas**  
A equipe avançou no desenvolvimento de funcionalidades de backoffice e orquestração de débitos. Refinamentos de interface e observabilidade foram implementados com sucesso.  
  
**Estratégia para atualização de UF**  
Foi decidido que o sistema deve simular a viabilidade da nova UF antes de atualizar o ativo. Se a proposta for inviável, o caso será direcionado ao atendimento comercial.  
  
**Tratamento de erros operacionais**  
O grupo definiu que erros específicos da Zapay devem encaminhar leads para tratamento manual. A equipe também sinalizou a necessidade de modularizar a política de contrato complexa.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Estratégia para atualização de UF e propostas** A definição da estratégia para lidar com casos onde a atualização de UF invalida condições de empréstimo será direcionada para alinhamento com a equipe de Produto, evitando implementações técnicas unilaterais imediatas.

  

## **Alinhada**

  - **Tratamento de erros sistêmicos da Zapay** O workflow será remodelado para rotear erros sistêmicos da Zapay para o status de "Grayzone", viabilizando a análise manual de formalização e evitando o travamento do processo.
  - **Local de versionamento de scripts** Os scripts de dash serão versionados e armazenados diretamente dentro do repositório do orquestrador.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Alinhar estratégia produto: Confirmar com a equipe de produto (Tati e Renan) a estratégia de tratamento para alterações de UF que impossibilitam a oferta original selecionada pelo cliente.
  - \[Vinicius Rodrigues\] Validar configuração mock: Validar com o time de suporte ou responsáveis pela infraestrutura as condições para a obtenção do valor 'true' para 'has external eq' no ambiente de simulação.
  - \[Marcelo Rodrigues (Marcelinho)\] Tratar erro Zapay: Implementar a correção para direcionar erros sistêmicos específicos da Zapay para a etapa de decisão assistida (Grayzone) em vez de manter o lead travado.
  - \[Marcelo Rodrigues (Marcelinho)\] Monitorar atualização RDS: Acompanhar a atualização da versão do RDS da Lapin em ambiente de produção, garantindo o suporte necessário durante a execução agendada para o período noturno.
  - \[Gustavo Bertolino\] Revisar tarefas: Realizar a revisão e o cheque das tarefas criadas por Mariana Munari relacionadas aos tipos de aplicação no Backoffice.
  - \[Marcelo Rodrigues (Marcelinho)\] Negociar com Svabel: Realizar negociação com Svabel para avaliar a viabilidade de abertura da margem de originação e do budget disponível.
  - \[O grupo\] Versionar dashboard: Incluir o script do dashboard no repositório do orquestrador, garantindo que o versionamento siga as diretrizes de execução de testes unitários.
  - \[Mateus Alcova\] Consultar solução Cloudflare: Conversar com Aurélio para avaliar a viabilidade de implementar a solução de Cloudflare Workers para o processamento de HTML.
  - \[Gustavo Bertolino\] Validar fluxo formalização: Executar testes nas variações do fluxo de assinatura de contrato para assegurar o funcionamento correto das transições entre a equipe comercial e a equipe de liberação.

  
  

### **Detalhes**

  - **Atualizações sobre o refluxo e orquestrador**: Marcelo Rodrigues (Marcelinho) está focado no "refluxo deet" (refluxo automático), realizando tarefas como o refactoring para afastar o workflow do orquestrador da herança e garantir cobertura total de replay. Ele também está trabalhando na construção do endpoint de DIF e implementando melhorias de observabilidade e alertas no orquestrador ([00:00:01](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.7e56fsv38qd)).
  - **Refinamento de tarefas de débitos**: Mariana Munari finalizou o refinamento da tarefa de cadastro e edição de débitos, que está em validação. Ela criou subtarefas relacionadas ao Loan Application (L application), focando inicialmente na adição de tipos de débitos ([00:01:03](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.9ct26ywb4bot)).
  - **Visualização de contratos e normalização**: Renato Filippelli está subindo PRs para corrigir um problema onde contratos assinados não são exibidos no visualizador (especificamente em requisições GET). Ele pausou a tarefa de comunicação com o cliente para normalizar os novos passos no cluster IO, aguardando a descontinuação dos passos antigos que não eram orquestrados por contratos ([00:02:23](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.jbi6fewwu472)).
  - **Backoffice e restrições de visualização**: Gustavo Bertolino enviou para produção o PR do backoffice que exibe a aba de débitos no visualizador com restrições de visualização. Ele também adicionou os motivos de recusa para a tarefa de atendimento comercial relacionada ao IQ ([00:02:23](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.jbi6fewwu472)).
  - **Testes de integração de IQ**: Gustavo Bertolino está focando nos testes em ambiente de stage para a verificação de IQ. Ele confirmou com Vinicius Rodrigues que o mock para o "out" (autenticação) já está disponível ([00:03:57](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.w6j78b3gc653)).
  - **Cronograma do fluxo de assinatura**: Mateus Alcova e Gustavo Bertolino alinharam que o processo de verificação ocorre após a assinatura do contrato, garantindo que o cliente não precise aguardar durante o procedimento ([00:03:57](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.w6j78b3gc653)).
  - **Revisão de proposta e melhorias de UI**: Mateus Alcova realizou o merge da tarefa referente à tela de revisão de proposta. Ele alterou a lógica para somar todos os débitos em vez de filtrar apenas por "vehicle debit", implementou uma altura máxima com barra de rolagem para casos com muitos débitos, e adicionou datas para IPVA e multas utilizando expressões regulares. Ele mencionou a falta de exemplos para casos de licenciamento ([00:06:07](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.yzjbzk23h4x)).
  - **Atualização de UF e recálculo**: Vinicius Rodrigues finalizou o desenvolvimento da nova aba para atualização da UF (Unidade Federativa) do veículo e o recálculo da proposta. Ele também está consolidando problemas relacionados ao Pix em uma única tarefa para garantir a estabilidade do componente ([00:06:07](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.yzjbzk23h4x)).
  - **Upgrade do RDS Lapin**: Marcelo Rodrigues (Marcelinho) informou que o upgrade do RDS Lapin para produção será agendado, provavelmente para o período noturno da próxima semana ([00:07:28](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.ke03kdeky5sv)).
  - **Impacto da atualização de UF**: Vinicius Rodrigues levantou um problema crítico: a atualização da UF altera a taxa de transferência (que varia conforme o estado, podendo ir de 120 reais a 800 reais), o que pode fazer com que o valor total do empréstimo ultrapasse o limite permitido ou invalide as parcelas selecionadas pelo cliente. Ele alertou que o sistema não pode simplesmente alterar o número de parcelas sem diretrizes claras ([00:08:48](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.52i73jet5cec)).
  - **Estratégia para atualização de UF**: O grupo debateu que a atualização de UF e o recálculo exigem um alinhamento com a equipe de produto (Renan e Tati), visto que a mudança pode exigir um novo contato comercial com o cliente. Eles concordaram que não podem assumir sozinhos a decisão de como proceder quando a oferta original se torna inviável após a alteração ([00:11:00](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.vzg956tj17j4)).
  - **Processo atual de atualização de UF**: Vinicius Rodrigues explicou que, atualmente, a atualização da UF ocorre na proposta do ativo seguida de uma tentativa de simulação. Se não for possível recalcular, o sistema retorna um erro, mas o fluxo não bloqueia, gerando um descasamento entre a UF atualizada e as condições de pagamento anteriores ([00:13:48](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.aqqj5vplt13)).
  - **Proposta de solução técnica para UF**: Para evitar transações parciais, foi sugerido que o sistema simule primeiro se existe uma proposta válida com a nova UF antes de atualizar o ativo. Se não houver condições que atendam ao cliente, o sistema não atualizaria a UF e encaminharia o caso para o contato comercial ([00:15:55](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.wsyj1o71j9xa)).
  - **Formalização e decisão assistida**: Foi confirmado que a atualização da UF ocorre durante a tarefa de decisão assistida de formalização. O grupo reforçou a necessidade de garantir que o cliente perceba a mudança na proposta de forma transparente ([00:19:21](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.cnwm4eko2wvx)).
  - **Possibilidades futuras com IA e WhatsApp**: Mateus Alcova e Marcelo Rodrigues (Marcelinho) discutiram o potencial de utilizar disparos via WhatsApp e inteligência artificial para comunicar alterações de proposta ao cliente e permitir que ele aceite novas condições, embora existam limitações na plataforma atual ([00:21:11](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.h756xucqhqvh)) ([00:23:22](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.s7ai9npg1ep9)).
  - **Tratamento de erros da Zapay**: Renato Filippelli e o grupo discutiram como lidar com erros 503 na integração com a Zapay. Eles decidiram que, caso o erro seja específico da Zapay, o sistema deve encaminhar o lead para a "Greyzone" (tratamento manual), evitando que o lead fique preso sem atuação ([00:24:21](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.4q99qznj4o5e)).
  - **Estrutura da política de contrato**: A equipe expressou preocupação com a "política de contrato" ter se tornado um processo monolítico e complexo demais ("goleiro"), o que dificulta a manutenção e a identificação de falhas. Eles enfatizaram a necessidade de separar as responsabilidades em passos dedicados ([00:30:24](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.fjptzxpk3vkx)).
  - **Contexto sobre perda de originação**: Marcelo Rodrigues (Marcelinho) esclareceu que o valor de 3 milhões mencionado anteriormente refere-se ao volume de originação perdida devido ao descarte de leads (que não seguem para esteira de fallback), e não a um custo direto da política ([00:33:59](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.tths1i7fqz8m)).
  - **Permissões BSP**: Vinicius Rodrigues confirmou que as permissões para a equipe de BSP realizar a leitura de débitos no backoffice já foram criadas ([00:36:29](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.s8g6i7pvdvyo)).
  - **Versionamento de scripts**: Gustavo Bertolino perguntou sobre o local para versionar scripts de dashboards. O grupo sugeriu o uso da pasta "scripts" dentro do repositório do orquestrador ([00:36:29](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.s8g6i7pvdvyo)).
  - **Alternativa de infraestrutura**: Mateus Alcova sugeriu a utilização de Cloudflare Workers como uma solução serverless para processamento de dashboards no futuro ([00:37:52](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.q7vvmey7kl5n)).
  - **Testes de fluxo comercial**: Vinicius Rodrigues ressaltou a importância de testar o ciclo entre o time comercial e o time de liberação, garantindo que ambos possam rejeitar ou devolver tarefas conforme necessário durante o fluxo de formalização ([00:39:59](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.1y6ulc6u3lse)).
  - **Bug na API de débitos**: A reunião foi encerrada com a menção de um bug na API de débitos, onde o preenchimento incorreto do campo "document" sobrescreve indevidamente o campo de CNPJ ([00:40:51](https://docs.google.com/document/d/1L7QXEKFzcLBPw8maETYEoBFzOmRyPlzQNByw3IhMm_c/edit?ouid=108913238464406425154#heading=h.jy4y82z3zgjh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ZzYaR5oGdTZhy6VyH2nEDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 4, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:01**

  

**Marcelo Rodrigues (Marcelinho):** Boa. Vamos lá. Eh, tô focado nessa parte aí do refluxo deet, né, para preparar ali o refluxo automático por e aí são todas essas subtesques aí que estão rolando, tá? Eh, tem essa encorre de riv, na verdade já tá Dan, preciso mover para Dan, eh, que é o refectory lá. Já fiz um refactor já mínimo ali, só pra gente já ter um pouco mais orientado a classe ali. Eh, e sai um pouquinho da herança, né, no workflow do orquestrador também aquela parte do replay. Então, a gente tem cobertura total de replay. Agora se der algum problema de replay, a gente vai pegar em não passa nem a compilação, não consegue nem mandar o PR. Eh, aí eu tô focando agora nesse já na construção do end point de DIF. Eu mandei ali no canal aí uma solução, mas já tô adiantando para ir fazendo porque tem um monte de coisa para fazer. Então a gente vai conversando ali, se tiver algum ajuste já ajusto em voo, tá? E acho que é isso.

  
  

### **00:01:03**

  

**Marcelo Rodrigues (Marcelinho):** E aí tô mandando umas melhorias por fora aí também do do orquestrador do essas observabilidades aí que estão rolando os alertas.

**Vinicius Rodrigues:** Boa. Muito bom.

**Mariana Munari:** Bom dia. Eu finalizei o refinamento da tarefa de cadastro e edição de débitos. Ela tá ali em validação. Não sei se mais alguém vai querer dar uma olhada. Acho que o Vini e o Mateus e o Renan já aprovaram.

**Gustavo Bertolino:** Eu

**Mariana Munari:** E aí eu criei as tarefas já por conta disso para até não ficar parada, né? E aí eu puxei essas da do low application primeiro, que é a questão do de adicionar os tipos. E aí tem na L application, acho que no BOFice são duas subtescas, né? E eu tô fazendo essas primeiro. E aí já mando para vocês dar uma olhada e fazer o código e é isso.

**Gustavo Bertolino:** vou dar uma olhada e dou o cheque ali também. Tamar.

**Mariana Munari:** Beleza. Obrigada. É isso.

**Vinicius Rodrigues:** Nat

**Renato Filippelli:** Boa. Não sei que é isso aí não. Eu tô vendo a parte do code review que é com novos steps ali de contracts.

  
  

### **00:02:23**

  

**Renato Filippelli:** A gente não tá conseguindo visualizar na no visualizador de lápis os contratos assinados, mas é só o get, né? A estrutura tá certinho. Aí eu tô subindo umas PRs para corrigir isso. Mapear depara de eventos. Ah, boa. De comunicação. Eh, o pessoal de comunicação com o cliente,

**Vinicius Rodrigues:** Так.

**Renato Filippelli:** né, das etapas, a gente tem o Miro hoje, então eu vou disponibilizar numa documentação pra gente ficar de olho. E eu vou deixar essa tarefa pausada porque Eu preciso retomar quando a gente parar de ter os steps antigos, né, que a gente que não era orquestrado por contracts. A partir disso, a gente precisa normalizar no no cluster IO os steps novos. Por enquanto tá funcionando porque cont está mandando, né, a os states antigos só como conferência, mas aí a gente fazendo esse ajuste, eles podem parar de de ficar em vindo.

**Vinicius Rodrigues:** Bom, perfeito.

**Gustavo Bertolino:** Boa. Eh, teve o PR lá do do backoffice para mostrar a aba de débitos lá no visualizador com as devidas restrições ali, só visualização. Já mandei para pra produção. Também adicionei os motivos lá de recusa para o para a tarefa de atendimento comercial que é relacionada ao IQ.

  
  

### **00:03:57**

  

**Gustavo Bertolino:** quando a gente for eh habilitar ali em Prod. E aí agora eu vou focar nos testes ali em stage dessa parte do de buscar o IK e fazer ali a sequência que de steps relacionados a isso. Ah, verifica IQ. Se tiver IQ, faz ali a abertura dos steps de comercial para adicionar o o o IK externo, né? ali na tarefa do backofse. E aí tendo isso, estando isso OK, aí o lead prossegue com as demais etapas ali de inchamentes.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Vou testar isso aí.

**Vinicius Rodrigues:** É isso.

**Gustavo Bertolino:** Acho que você sabe se no mock tem a o mock do do out já ou tá bom.

**Vinicius Rodrigues:** Já já tem já temos go.

**Gustavo Bertolino:** Beleza.

**Mateus Alcova:** Gus.

**Gustavo Bertolino:** E tem algum algum eh alguma condição para ele conseguir obter o has external e q igual a true?

**Vinicius Rodrigues:** Ah, eu acho que tem sim. Eu vou, eu só, só me esqueci, mas eu tem como olhar pro, pra configuração do mo lá, já te mando.

**Gustavo Bertolino:** Tá beleza? Aí é isso.

**Mateus Alcova:** Ô Gu, rapidinho, você acha que isso pode afetar o cliente lá? Porque como é um step automático, vai ficar aguardando, né?

  
  

### **00:05:15**

  

**Mateus Alcova:** Será que vai demorar muito?

**Gustavo Bertolino:** Cara,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** é o tempo dele assinar e o tempo dele seguir para para desembolso,

**Mateus Alcova:** é.

**Gustavo Bertolino:** né? Então ele tem que pagar isso,

**Mateus Alcova:** Ah, entendi.

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** Tem sim.

**Gustavo Bertolino:** Ele já assinou,

**Mateus Alcova:** Perfeito.

**Gustavo Bertolino:** ele não vai ficar esperando ali,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** tipo,

**Mateus Alcova:** perfeito. Faz sentido.

**Gustavo Bertolino:** acesso.

**Mateus Alcova:** É depois da assinatura, né?

**Gustavo Bertolino:** Isso,

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** certo?

**Vinicius Rodrigues:** Beleza. Всё.

**Mateus Alcova:** Eh, boa, galera. Do meu lado, eu tava aguardando a Mari criar as tarefas para ver se eu conseguiria ajudar em algo. Eu vi ali que eu consigo na parte de autorização, tá, Maria? Acho que eu consigo ir lá criar o coisas. Eh, ou Marcelinho também, se quiser que eu pegue alguma tarefa da low application, alguma coisa assim, eh, eu consigo ajudar, tá? Tô tô meio livre, mas a semana que vem eu vou ser o sniper, então a ideia era eu pegar tarefas rápidas que entrego ainda hoje, eh, ou no máximo segunda-feira ali, né?

  
  

### **00:06:07**

  

**Mateus Alcova:** Eh, bom, eu mergiei a tarefa que eu estava, que é referente à revisão de a nossa tela, né? Revisão de proposta, eh, na parte dos débitos ali, tá? Então eu não tô filtrando mais por vehicle debit, eu tô inteirando, somando, né, todos os débitos mesmo que a a LAP tenha, né? Eh, além disso, a gente pegou um caso em produção que o cara tinha tipo muita multa, gente, R$ 7.000 em multa. E aí a listagem da tela ficou tipo assim, ficou bugado, né? A altura dela ficou proporcional ao quanto ele tinha. E aí eu coloquei uma altura máxima com scroll e uma sombra lá e tal, só para ver se que tem scroll. Eh, e quando é IPVA e multa, eh, eu adicionei as datas agora também, eh, com mat de string mesmo, eh, de expressão regular ali. Eh, eu só tô em dúvida no licenciamento. Eu não achei nenhum exemplo. É isso.

**Vinicius Rodrigues:** Bem, boa. Do meu lado, eu finalizei a parte de desenvolvimento ali para adicionar a nova aba para atualização da UF do veículo e e também do recálculo, né, da proposta.

  
  

### **00:07:28**

  

**Vinicius Rodrigues:** Em paralelo, eu tava vendo, validei aqui que aquele caso do Pix não acontece mais, então já tem mandei para ter mandar aqui pra Doni e também tava vendo outros problemas relacionados a Pix, tá? a gente tem um um compilado de de problemas ali relatados que a gente colocou tudo em uma tesque pra gente conseguir garantir que a que o componente de Pix tá funcionando bem e atende todos os os cenários, tá? Eh, então assim que eu fizer o mandar paraa Proda aba, eu já vou focar totalmente na voltar a dedicar totalmente pro pro Pix. Aí, acho que do meu lado é isso. Só tem um post dele que eu queria tirar eh tratar justamente sobre essa atualização da UF aqui, tá? Mas acho que do Bord é isso. Mais algum ponto? Fechou? Eh,

**Marcelo Rodrigues (Marcelinho):** O pessoal ainda não me respondeu lá da da questão de colocar a versão da LAAP, do upgrade lá da do RDS da Lapin, Prod, mas a gente já vai fazer semana que vem, provavelmente.

**Vinicius Rodrigues:** pô,

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** aí um ponto Marcelinho,

**Gustavo Bertolino:** No.

**Vinicius Rodrigues:** você que tá, você que tá tratando isso, Так.

**Marcelo Rodrigues (Marcelinho):** Isso tava pendente comigo aqui que eu tava combinando no MAP, mas também se quiser também o Snap puxar.

  
  

### **00:08:48**

  

**Marcelo Rodrigues (Marcelinho):** É que assim, vai ser ruim. Pode deixar comigo, porque vai ter que ser tipo 10 horas da noite, entendeu? Vai ser um horário bem ruim. Eu posso puxar aqui? Tá de boa.

**Vinicius Rodrigues:** Hora extra,

**Marcelo Rodrigues (Marcelinho):** É só acompanhar mesmo agora.

**Vinicius Rodrigues:** pô. Sim, boa. Eh,

**Gustavo Bertolino:** No.

**Vinicius Rodrigues:** um ponto sobre o sobre a atualização de UEF, tá? Eh, quando a gente atualiza a UF, muda também a taxa, a taxa cobrada de transferência. E essa taxa ela ela ela tem um valor por estado. Então, por exemplo, em Minas Gerais a taxa costuma ser de R$ 120, mas tem estados que essa que essa taxa chega até R$ 800. Então, dependendo do da dependendo da da UF, né, eh, que a gente for atualizar, pode subir o valor da o valor dessa taxa e consequentemente estourar o valor máximo que o cliente tem permitido.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Inclusive, outros cenários que não ultrapassa o valor máximo, mas pode mas pode não oferecer mais aquela parcela que o cliente tinha selecionado inicialmente.

  
  

### **00:09:56**

  

**Vinicius Rodrigues:** Um exemplo que um exemplo que eu consegui estressar, eu selecionei 60 vezes e escolhi 25.000. Quando eu mudei minha Quando eu mudei a minha a minha UF, subiu a taxa do Detran e aí o valor que o o valor total do empréstimo ficou muito próximo do máximo. Então eu só consegui eh parcelas eh com número menor de parcelas, porque quanto maior o número de parcelas, maior é a taxa. Maior é a taxa de of,

**Mateus Alcova:** Sh.

**Vinicius Rodrigues:** maior é o valor que eu tenho que pagar. daí ultrapassou, ou seja, não não o o simulation não conseguiu mais ofertar 60 vezes para aquele cliente e a gente não pode simplesmente trocar de 60 para 36, por exemplo. Eh, daí é um ponto que eu tenho que deixar bem claro ali, inclusive com o Renan, na hora de de falar pro pessoal. Assertive, então não dá. O assertive não dá porque ele vai tentar ajustar o valor, correto?

**Renato Filippelli:** É, mas que premissa é essa que a gente não pode ajustar

**Gustavo Bertolino:** É isso que eu ia perguntar. Tipo, ele não pode, por que que ele não pode de 60 para 36?

  
  

### **00:11:00**

  

**Vinicius Rodrigues:** Porque foi a gente não pode mudar as taxas de condições escolhidas pelo pelo cliente.

**Gustavo Bertolino:** Ué,

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** da onde?

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** mas ele mudou a mudou as condições.

**Marcelo Rodrigues (Marcelinho):** ele tem que escolher de novo.

**Vinicius Rodrigues:** oi, desculpa,

**Gustavo Bertolino:** Ele mudou as condições,

**Marcelo Rodrigues (Marcelinho):** Mas ele tem que escolher de novo.

**Gustavo Bertolino:** né? Угу.

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** Ele tem que escolher de novo a proposta,

**Vinicius Rodrigues:** ele tem escolhido.

**Renato Filippelli:** eu acho que essa essa essa essa afirmação tem que ser verificada,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Vini.

**Vinicius Rodrigues:** Hum,

**Renato Filippelli:** A gente não pode.

**Vinicius Rodrigues:** boa. Não,

**Renato Filippelli:** Não sei.

**Vinicius Rodrigues:** não. Aí que tá, tem aqui tem um detalhe aqui, uma nuance. Na esteira antiga, quando isso acontece é feito por um contato comercial e com o cliente. Então ele fala, ó, eh, não dá mais para te oferecer a a taxa as taxas de condições antigas, a gente vai ter que escolher outra. Aí ele escolhe junto com o cliente.

  
  

### **00:11:36**

  

**Vinicius Rodrigues:** Aqui não tem mais essa, aqui não tem mais essa opção. Então o que a gente pode fazer é o seguinte, eu posso alinhar com o Renan e falar:"Renan, a chance de não ter como oferecer uma oferta é muito alta. Acho que o ideal seria a gente assim que a gente atualizar o UEF, já abre uma uma um uma atividade comercial, uma atividade de contato comercial para alinhamento com cliente, sabe?

**Marcelo Rodrigues (Marcelinho):** M.

**Vinicius Rodrigues:** Porque, pô, vai acontecer o tempo todo.

**Renato Filippelli:** Mas e eh o cliente já assinou o contrato?

**Vinicius Rodrigues:** Não, antes da assinatura do contrato.

**Gustavo Bertolino:** Ja.

**Renato Filippelli:** Eu acho que a gente tá prevendo o problema que talvez não seja um problema, porque ele vai ir pra tela de revisão.

**Marcelo Rodrigues (Marcelinho):** Mas é o problema,

**Gustavo Bertolino:** Não, mas eu acho que é um problema assim, tipo, eu

**Marcelo Rodrigues (Marcelinho):** ele não vai computar,

**Renato Filippelli:** Então,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** eh, não cabe a nós responder se é um problema ou não. Acho que a gente precisa alinhar com TAT e ver que caminho a gente segue. Eu só não acho que a gente tá ter que assumir isso como um problema.

  
  

### **00:12:23**

  

**Marcelo Rodrigues (Marcelinho):** Não, mas o problema é no componente,

**Vinicius Rodrigues:** Так.

**Marcelo Rodrigues (Marcelinho):** vai dar pau no componente. Aquela oferta que a gente prometeu, se a gente deixar como tá hoje, não vai funcionar.

**Renato Filippelli:** Não, a minha sugestão é recalcular e e fazer caber.

**Marcelo Rodrigues (Marcelinho):** Já é um bug. Então, mas aí para recalcular a gente vai ter que chamar o proposal plan. Plan não precisa, né? Já já tinha mostrado a oferta, né?

**Renato Filippelli:** Mas era isso que a gente tinha conversado na alterar dados de UF já chamaria esse end point.

**Vinicius Rodrigues:** A gente tá hoje a gente tá recomputando, fazendo novamente a simulação. Não.

**Marcelo Rodrigues (Marcelinho):** Então, mas só que a gente tem que deselecionar a opção, porque se ele falar, não, confirmo daquele jeito que tá, ele vai selecionar com pring ID que não pode mais,

**Mateus Alcova:** E até estranho, né? Ele, pô,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** ele escolheu uma proposta no começo, chega na revisão de proposta,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** mudou para 30 vezes, tipo assim, nem fez sentido,

  
  

### **00:13:07**

  

**Renato Filippelli:** Então,

**Mateus Alcova:** ele nem consegue pagar,

**Renato Filippelli:** a gente tem três opções,

**Mateus Alcova:** tá ligado? Yeah.

**Renato Filippelli:** né? Ou não faz nada ou altera pelo cliente e talvez notifique ele. Eu acho que é isso que a gente precisa alinhar com com o produto,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** A gente não pode assumir aqui como não pode.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** A gente tem algumas opções. Indicamos que seja tal, mas não como não pode.

**Vinicius Rodrigues:** Não,

**Marcelo Rodrigues (Marcelinho):** Não é que assim,

**Vinicius Rodrigues:** então acho que isso

**Marcelo Rodrigues (Marcelinho):** não pode deixar como tá hoje. Esse é o ponto, entendeu? Não é assim, ah, não, vamos, estamos criando uma coisa que talvez não seja um problema,

**Mateus Alcova:** Eh Ja.

**Marcelo Rodrigues (Marcelinho):** é um problema, a gente já sabe, entendeu? Isso é um fato. Hoje se a gente deixar vai dar problema,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** porque a gente vai aprovar lá em pricem o ID e provavelmente vai pra frente o ID que não pode, uma condição que já não vale mais.

  
  

### **00:13:48**

  

**Renato Filippelli:** Não, mas Marcelinho, hoje já tá a gente refinou que o recálculo não acontece depois da UF

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Então, beleza. Eu recalculo. Só que aí o que que a gente faz com esse pricing aí da oferta selecionada?

**Renato Filippelli:** é descartado porque tem um novo recálculo.

**Marcelo Rodrigues (Marcelinho):** E o que que a gente mostra na proposta?

**Renato Filippelli:** O novo recálculo. Aí mudou a proposta do cliente,

**Vinicius Rodrigues:** Exato.

**Renato Filippelli:** ele fica cego de fato.

**Marcelo Rodrigues (Marcelinho):** Tipo um adjusted.

**Renato Filippelli:** Mas isso é um problema ou não?

**Marcelo Rodrigues (Marcelinho):** É um adjusted só mostrando.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Entendi o ponto.

**Vinicius Rodrigues:** e então inclusive, deixa eu falar como é que tá hoje, tá? Hoje, eh, quando ele clica em atualizar o F, primeiro passo que a gente faz, atualizar o F na proposta do asset. Então, a atualização vai acontecer inicialmente. Logo após a atualização ser concluída, a gente vai rodar a simulação e vai tentar encontrar se tem uma simulação que bate eh com o valor e com o número de parcelas que ele selecionou anteriormente.

  
  

### **00:14:44**

  

**Vinicius Rodrigues:** Se não for possível, se não encontrar nada, se não encontrar nada assim,

**Marcelo Rodrigues (Marcelinho):** Aleluia.

**Vinicius Rodrigues:** hoje a gente não faz nada e e volta um erro na tela. Então, então a as taxas e condições selecionadas anteriormente não seriam substituídas nesse momento, mas tem um gap a gente já atualizou a UF. Então, hoje as taxas e condições selecionadas elas foram computadas com a UF anterior, enquanto o A está já tá apontando para o F mais recente. Então, já tem um descasamento aqui, sabe? Eh,

**Renato Filippelli:** Mas ele consegue avançar na proposta hoje no nesse processo, tipo, de sair da operação assistida por esse erro?

**Vinicius Rodrigues:** se ele consegue, conseguiria porque a apesar da da de ter o feedback da da que não foi possível recalcular as taxas, nada trava o analista de formalização de concluir aquela aquela decisão assistida, entende?

**Renato Filippelli:** Entendi. Eu

**Vinicius Rodrigues:** Eh, mas acho que na frente ele seria barrado talvez por pro não sei, pro BSP. Porque viria ali, porque eu sei que em BS eh BSP não, mais à frente em Loes faz um double check de tudo, né? E lá daria e lá daria um descasamento eh daquela UF para para taxas e condições selecionadas.

  
  

### **00:15:55**

  

**Renato Filippelli:** acho que não deveria deixar persistir essa transação. Várias camadas aí no paração assistidas. ou tratar isso já nessa camada, sabe?

**Vinicius Rodrigues:** Sim. uma

**Renato Filippelli:** Acho que é um gap de de da transação, né? A gente tá atualizando asset, mas não tá atualizando de fato, não deveria passar paraa frente isso, deixando de atualizar um lugar.

**Vinicius Rodrigues:** coisa que eu pensei, aí vocês podem eh entender se faz sentido. Eu eh concordo realmente acho que deve eh não dá para fazer parcial, né? Uma coisa funciona e a outra não funciona. Pô, isso não é uma transação. Eh, então que que que eu imaginei? a gente podia primeiro simular e entender se tem alguma proposta eh viar uma proposta uma proposta para aquele lead antes de fazer a atualização da do asset. Para isso, o que que a gente faria? Eh, a gente só alteraria ali o proposal para aceitar na na no end point de simulação a UF a UF do veículo. Então, a gente poderia parametrizar com a gente usaria essa UF parametrizada na na hora de rodar a simulação. E aí, se tivesse um retorno que bateria com com o cliente já selecionei anteriormente, aí a gente entende que a que aquela aquela atualização de UEF e recálculo das taxas e condições poderia acontecer automaticamente, porque a gente confirmou que tem um valor e e número de parcelas que bate com que o cliente selecionou anteriormente.

  
  

### **00:17:18**

  

**Vinicius Rodrigues:** O que vai acontecer aqui é um acréscimo da taxa do Detran que, sei lá, aumenta um pouco, mas eh vai depender do da do par de estados ali. E aí, eh, e caso não encontre nenhuma, nenhuma condição, eh, nenhuma condição naquela simulação, a gente não faria nada, tá? Não, eh, não,

**Renato Filippelli:** He.

**Vinicius Rodrigues:** não recomputaria a a as condições também, não atualizaria a UEF, então só emitiria um feedback na tela de que não foi possível atualizar o UEF, porque não tem taxas e condições que atendem aquele cliente e aí teria que derivar pro consultor comercial. Não sei que que vocês acham. E e aí e essa parte do automático, tá gente, ela Ela tá automático agora já na tela, porque a ideia é que ele seja automático também eh via backend. Agora tá sendo via backoffice, mas depois que o time de motores conseguir atuar, eh a ideia é que esse essa UEF já venha no output da política, a gente faz a gente a ideia é fazer o o a atualização da UF, o recalculo automaticamente sem intervenção de um analista. Eh, então o backofice hoje tá só tá só como meio de fazer isso, mas a ideia é que isso seja feito automaticamente mais tarde.

  
  

### **00:18:28**

  

**Marcelo Rodrigues (Marcelinho):** É, eu acho que assim, a gente aí, acho que a gente tá se preocupando aí, acho que o ponto do Renato aqui vale, tipo, a gente tá se preocupando demais com uma coisa que é exceção. Eu acho que a gente deveria ir e aí eu gostei da tua tua sugestão, Vini, cara, joga pro comercial, vamos resolver essa parada no comercial, porque vai ter que entrar em contato para explicar o porquê. Eh, putz, a gente vai gastar um tempão fazendo coisa na tela. Para que isso daí? porta lá comercial para atender um caso ou outro, porque a gente precisa entregar logo e subir a quantidade de lades que a gente vai pagar por enquanto. E na sequência a gente vai aprendendo e vai melhorando esse processo. Acho que querer fazer, resolver tudo agora vai dar problema mesmo.

**Renato Filippelli:** Bom, eu concordo com o Marcelinho e eu acho que as opções a gente tem que são válidas, mas tem que alinhar com Tati e Renan.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** Acho que a gente não pode sair com uma conclusão aqui de como resolver, não. Acho que só a gente precisa ter alinhamento

  
  

### **00:19:21**

  

**Vinicius Rodrigues:** Ah, não. Perfeito. Uhum.

**Gustavo Bertolino:** Vini, essa atualização da UEFA, ela ocorre antes da da revisão de proposta ali?

**Vinicius Rodrigues:** Ela ela

**Gustavo Bertolino:** É na ú, é no,

**Vinicius Rodrigues:** corre isso,

**Gustavo Bertolino:** é depois que rodou a política do contrato, certo?

**Vinicius Rodrigues:** ela corre na na tarefa de decisão assistida de formalização, né, que é logo após a polícia de contrato.

**Gustavo Bertolino:** Hum. Ent.

**Vinicius Rodrigues:** É uma analista de formalização que hoje vai ter o poder de atualizar esse

**Gustavo Bertolino:** Então, quando eu for mostrada a revisão ali para ele, já vai tá com a condição eh ajustada, certo?

**Vinicius Rodrigues:** isso. Hoje pelo menos ele veria ele ele poderia teria a chance de ver que a proposta foi atualizada, né? Qual que era nossa qual que era o nosso nossa ideia? Pô, ele vai ver que alterou só o Detram, porque a gente tava com expectativa de que ele ia poder recomputar, mas eh eu testei e validei que, pô, não vai a chance de não de mudar toda a proposta, sabe? Se a gente quiser mudar, mas aí eu já acho muito abrupto e teria que confirmar com o Renan e com a Tati mesmo.

  
  

### **00:20:17**

  

**Vinicius Rodrigues:** Tem que confirmar com produto, né?

**Renato Filippelli:** É, eu acho que o recálculo deve existir e, cara, o cliente vai ver, não é a melhor experiência, talvez a gente só pode melhorar isso quando a gente descobrir que fez um recálculo automático, mas por enquanto ele tem o poder de alterar, né? Acho que é, eu ia mais nesse cenário, mas acho que é bom a gente alinhar as estratégias com ele assim.

**Mateus Alcova:** Ô Vini, e também a gente tem um agente de agora no no ATS, né? Mas ele tá só mais para pra nossa esteira first lowa, mas tipo, se o usuário iniciou ali no ATS mesmo toda esteira, né? Ele não tá como uma ajuda de comercial, né? Marcelinho, você sabe saberia dizer? Porque seria uma boa,

**Marcelo Rodrigues (Marcelinho):** Não tá.

**Mateus Alcova:** né?

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Mateus Alcova:** Yeah. via formalização mesmo, eh,

**Vinicius Rodrigues:** Угуm.

**Mateus Alcova:** ele vai atualizar lá. Eh, ele viu que não tem uma simulação, né, seguindo nessas nessa sua ideia, tá, Vini? Não tem uma simulação após atualizar, né?

  
  

### **00:21:11**

  

**Mateus Alcova:** a gente já poderia mandar para comercial ali direto e seria muito da hora se tivesse um trigger com a gente do WhatsApp já explicando pro cliente, né, tipo, e se ele aceita ou não. Se ele aceitasse, a gente já mandaria aí o WhatsApp mandaria um sinal pra gente e a gente

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Alcova:** conseguiria eh calcular essa nova proposta para ele, né, com 36 vezes, né, ao invés de 64, por exemplo.

**Vinicius Rodrigues:** Sì.

**Marcelo Rodrigues (Marcelinho):** lembro que o Decker explicou que o primeiro contato é só por template fixo, a gente não consegue mandar uma mensagem customizada.

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Aí eu não sei se a gente já abrindo o canal que já conversou alguma vez depois da recorrência a gente consegue mandar, mas eu acredito que também não.

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** É uma restrição da meta mesmo.

**Gustavo Bertolino:** Então, só para entender o que vai ser alinhado com o produto, eh, no caso esse us case aí de 60 para 36, teria a UEF, por conta da UEF alterada, a condição seria alterada dessa forma. Aí criaria-se uma tarefa do comercial pro comercial entrar em contato com o cliente e explicar para ele, certo?

  
  

### **00:22:21**

  

**Vinicius Rodrigues:** Isso a gente eh a gente vai a gente vai falar relatar o problema,

**Renato Filippelli:** อ

**Vinicius Rodrigues:** né, que é que é que hora ou outra não vai ter não vai ser possível preservar as condições que o cliente selecionou anteriormente e que a maneira de alinhar isso com o cliente é pelo contato comercial ou ser mais abrupto de ele ele vê isso na tela de revisão. Então, acho que dá para abrir ali as as alternativas. Inclusive, a tela de revisão não seria assim, seria chato, mas não seria. Pelo menos ele viu, né, que mudou. O problema é se o cliente não se atentar, né,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** pô. O cliente só tá querendo dinheiro,

**Marcelo Rodrigues (Marcelinho):** Eu

**Vinicius Rodrigues:** já confirmou, dá OK ali, vai pra frente, não se atenta, mas a frente percebe que tá com uma parcela muito mais alta porque saiu de 60 para 36, por exemplo.

**Mateus Alcova:** É, cara, a gente tem vários tipos de perfis de usuário, pelo que eu descobri aí.

**Gustavo Bertolino:** É, de qualquer forma ele vai ter oportunidade de ver,

**Mateus Alcova:** Ah.

**Gustavo Bertolino:** né? Então, tipo, é oportunidade de revisar mesmo a proposta, sabe?

  
  

### **00:23:22**

  

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Não estamos eh não estamos descob 100% descobertos, sabe? Isso que eu quis dizer.

**Marcelo Rodrigues (Marcelinho):** tô mandando no grupo de factor aqui, tá? Para perguntar, confirmar esse ponto aí para mat.

**Mateus Alcova:** Pô, legal, hein? Seria muito massa, velho, se o próprio cliente aceitaria, sabe, tipo, essa mudança, né? Explicaria para ele essa essa questão que a gente mudou a UF e tal, vai ser da hora para caramba. E um case pro comercial também, né? Usando IA. Yeah.

**Marcelo Rodrigues (Marcelinho):** É, na verdade um case para matar o comercial, quis dizer, né?

**Mateus Alcova:** Ferrou,

**Renato Filippelli:** de volta para a meta original de 2026.

**Mateus Alcova:** ferrou. Ô, velho, tira minha ideia aí, Marc. Tirando emprego, deixa quieto.

**Marcelo Rodrigues (Marcelinho):** É, cara, mas eu acho que não vai ter muita escolha não, cara. A gente vai ter que aplicar algumas coisas aí.

**Renato Filippelli:** Eh, eu queria falar de zapay aí no formalization análisis.

  
  

### **00:24:21**

  

**Renato Filippelli:** Zapay, acho que é, né, que dá 503.

**Vinicius Rodrigues:** Isso.

**Renato Filippelli:** Eh, hoje a gente não consegue derivar para GRE zone por conta desse erro e aí com essa entrega de débitos em tela, não poderia ser manual.

**Vinicius Rodrigues:** Inclusive, a ideia dessa entrega de débitos é justamente para isso, quando as AP a eh no escopo inicial era eh precisa de intervenção manual para cadastrar os débitos, quando AP não responde ou não encontra débitos acusados pela política.

**Renato Filippelli:** Mas isso não tá em prod.

**Vinicius Rodrigues:** Então é não,

**Renato Filippelli:** Então,

**Vinicius Rodrigues:** aparentemente não. Hoje tá com erro intermitente ali, né? que em algum momento a gente tem que mandar para GRON porque aí trataria para um uma análise de formalização.

**Renato Filippelli:** bom, entendi. Então, na prática, é um fixo para derivar para Gorzone.

**Vinicius Rodrigues:** Mas aí a gente, qual qual que seria o critério para mandar para GRE zone? Tipo, a gente tentaria para algumas tentativas ali?

**Marcelo Rodrigues (Marcelinho):** É ou ou na modelagem mesmo, se der erro, a próprio modelo do workflow mandar para lá, não precisa ser gris.

**Vinicius Rodrigues:** Não dá.

**Renato Filippelli:** É que hoje a regra tá no código por conta do de várias paradas de débito que não tem política,

  
  

### **00:25:31**

  

**Vinicius Rodrigues:** Угуm.

**Renato Filippelli:** Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Mas o erro não é exaustivo ou é cada erro? Ele fica registrando erro, erro, erro. Tipo, ele só,

**Renato Filippelli:** eu não sei.

**Marcelo Rodrigues (Marcelinho):** só quando ele for para DK, ele carimba como erro lá no step.

**Renato Filippelli:** Hoje acho que tá sim.

**Marcelo Rodrigues (Marcelinho):** E se for dessa forma conseguiria tratar, né? Se ele for para coisa, quer dizer que eu já esgotei minhas tentativas, né? E aí, ao invés do da gente ficar aqui batendo cabeça, ficando reprocessar na mão e tal, ele já mandaria GR zone e já seguiria o fluxo.

**Vinicius Rodrigues:** É, hoje um GRON, hoje um GR na step formalização automaticamente abre uma decisão assistida de formalização. é um modelo hoje.

**Renato Filippelli:** Poderia ser um zone ou um error no na sua sugestão, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Isso porque o error hoje já existe, né?

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Já a gente já sobe a flag error. É só a gente remodelar para falar, não, em caso de erro, então você também vai tratar como se fosse grezone, você também vai mandar para lá.

  
  

### **00:26:34**

  

**Renato Filippelli:** Minha preocupação é se esse se pode ter casos que não rodou absolutamente nada e vai cair para operações assistidas e o consultor vai ficar perdido na hora de tentar pegar alguma informação de resultado, sabe?

**Marcelo Rodrigues (Marcelinho):** Tipo, deu falha até na consulta, né, do incrível.

**Renato Filippelli:** É, não, não deu, cara. Foi erro sistêmico, sei lá. M. crio 10 tava fora.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renato Filippelli:** Não sei, não sei se é um problema ou não. Talvez acho que é melhor a gente tratar um fluxo do que e descobrir, né, se isso vai acontecer, o pessoal vai falar alguma coisa. Gente, não tá aparecendo análise. Eu não não entendi nada desse lead do que deixar ele preso como ele tá hoje.

**Marcelo Rodrigues (Marcelinho):** Isso porque hoje a gente tá de mãos amarrados. A gente tá perdendo o líder aqui porque o tempo tá passando. Угу.

**Renato Filippelli:** Boa.

**Vinicius Rodrigues:** Um,

**Renato Filippelli:** Não concordo.

**Vinicius Rodrigues:** mas um ponto interessante aqui, tá? Eh, hoje a gente só consulta a Zapei quando a gente identificou que deu GR Zone na política de contrato, mas foi um GRON eh exclusivo só porque não consultou, só porque não conseguiu, só por conta do débito.

  
  

### **00:27:43**

  

**Vinicius Rodrigues:** É um GR zone porque acusou débito. E é só por esse motivo. Aí sim a gente aí a gente consulta as API. Então acho que a gente só valeria a pena abrir uma um uma atividade comercial se inicialmente a gente já teve um já teve um grisone na política, né? Entendeu? O não pode ser qualquer erro que vai para que vai que vai pra decisão assistida. A política anteriormente já tem que ter acusado o erro, já tem que ter acusado grezone, perdão, não faz sentido. É a política de contrato.

**Marcelo Rodrigues (Marcelinho):** Qual política?

**Gustavo Bertolino:** contrato

**Vinicius Rodrigues:** A hoje a o que que a gente tá querendo fazer? A gente quer mandar uma abrir uma decisão assistida quando der erro, só que pode o erro pode ser por outro motivo.

**Renato Filippelli:** É isso que eu comentei.

**Vinicius Rodrigues:** Um um Então por isso que é e

**Marcelo Rodrigues (Marcelinho):** Então, mas se a GR já não abre? Não entendi.

**Vinicius Rodrigues:** então como então esse é o detalhe. A gente não pode ser, não pode ser qualquer tipo de erro e mandar pra decisão assistida, porque pode ser que eles não tenham atuação.

**Renato Filippelli:** Não, mas é exatamente o que eu estava comentando.

  
  

### **00:28:42**

  

**Renato Filippelli:** Pelo que eu entendi,

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** é melhor ir para lá do que ficar onde tá hoje.

**Marcelo Rodrigues (Marcelinho):** Isso. Porque hoje a gente também não tem atuação. A gente tem menos atuação que eles nesse caso desapego.

**Renato Filippelli:** Hoje o lead tá perdido, não tem ninguém olhando para ele.

**Vinicius Rodrigues:** Mas para que que a gente vai mandar para para lá se for,

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** você comentou, né, Renato, um erro do 10, por exemplo. Pô,

**Renato Filippelli:** Não sei.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** Não sei que eles,

**Vinicius Rodrigues:** eles vão fazer nada.

**Marcelo Rodrigues (Marcelinho):** mas não,

**Renato Filippelli:** talvez eles consigam fazer alguma coisa.

**Marcelo Rodrigues (Marcelinho):** mas eu acho que esse ponto aí, resgatando até que você tinha falado, Renato, talvez o próprio Auto L realmente possa olhar isso, porque é o PR que eu tô mandando aqui pra gente diferenciar se é um erro das API. Então, se o erro for da Zapay, você mete grayon mesmo. Aí a gente continua o jeito que tá.

**Renato Filippelli:** Sim. uma opção como acho que tem muita regra de negócio em cima desse processo.

  
  

### **00:29:22**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** Formalization análise tá um monstro cara, tá?

**Marcelo Rodrigues (Marcelinho):** grande, né?

**Renato Filippelli:** Mas enfim, tá lá a regra,

**Marcelo Rodrigues (Marcelinho):** É aquela que a gente falou,

**Renato Filippelli:** tá no código.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Acho que a gente tem que manter no mesmo lugar mesmo. Concordo.

**Marcelo Rodrigues (Marcelinho):** É, acho que mais seguro é isso mesmo. Então, realmente, que a gente não manda lixo para lá, né?

**Renato Filippelli:** Aí na prática seria traquete nesse cara e setar um grayzone na mão como step completed, né?

**Marcelo Rodrigues (Marcelinho):** Isso. e o details lá do da resposta aqui que eu tô alterando. aqui vier como esse negócio aí de zapay.

**Vinicius Rodrigues:** Eu

**Marcelo Rodrigues (Marcelinho):** Aí ele, deixa eu ver aqui como que tá. Mas é, eu mostro certinho.

**Vinicius Rodrigues:** acho que a gente vai ter que começar a barrar nova novas entregas que dependem dessa dessa t de formalização, né? Porque cara, a política, o Renato acabou de comentar, né? tá gigante.

**Renato Filippelli:** Eu

  
  

### **00:30:24**

  

**Vinicius Rodrigues:** A gente ainda amarrou o processamento de SAP conecto dentro da step do da política de contrato. Então as coisas estão muito ficando muito confusas ali, sabe? Acho que teveia ter steps dedicadas para fazer isso e a gente a a ficaria muito mais claro, né? Quando um erro ficaria muito mais claro o que aconteceu, porque a step é dedicada. Hoje é uma step única para 100 coisas ali. Então tá.

**Gustavo Bertolino:** Tem que ter uma política de débitos. Eu acho que tá muito, tá muito cara de work around assim, porque aquele aquele

**Renato Filippelli:** acho Acho que foi quando eles criaram, eles pensaram nisso, Gu. Eh, só acho que se perdeu o tema para variar, né?

**Gustavo Bertolino:** é então

**Renato Filippelli:** Mas entrega de curto prazo eles, acho que foi até o time NR que puxou, mas depois teria alguma coisa na política. A gente só precisa tentar resgatar esse tema e não lembro de qual trad. Mas essa dor que a gente vira e mexe, o Marcelinho nas agendas que a gente tem em cross teams, a gente fala lá.

**Vinicius Rodrigues:** O problema é que a todo a todo momento a gente tá no curto prazo, né?

**Gustavo Bertolino:** Exato.

  
  

### **00:31:28**

  

**Gustavo Bertolino:** É, esse é o ponto.

**Marcelo Rodrigues (Marcelinho):** normal

**Vinicius Rodrigues:** Ah, tá zoado.

**Gustavo Bertolino:** A gente tem o gate arquitetural aqui, mas toda hora vem a questão, o constrainte, ah, precisamos aumentar o número de leaders pagados.

**Marcelo Rodrigues (Marcelinho):** é normal,

**Gustavo Bertolino:** Então,

**Marcelo Rodrigues (Marcelinho):** né? Para quem tá perdendo 3 milhões,

**Gustavo Bertolino:** é,

**Marcelo Rodrigues (Marcelinho):** cara, que que você acha que eles iam pedir pra gente?

**Gustavo Bertolino:** mas assim, tem coisas que a gente tem que meio que insistir, né? Falar, ó, pessoal, isso aí tá com tá muito desestruturado, daqui a pouco a gente começa a fazer tudo na política de contrato, as coisas se perdem, sabe? aquele aquela aquela feature do Edu.

**Marcelo Rodrigues (Marcelinho):** Eu

**Gustavo Bertolino:** Ah, se tem débito e eh a gente coloca como aprovado ali mesmo que ele foi, não sei qual que é o fluxo lá que ele fez de chavear ali, dependendo do retorno da política de contrato, aquilo já é tipo um indício de que precisa separar as coisas.

**Marcelo Rodrigues (Marcelinho):** a gente já levantou esse assunto, né, que tá até comentou ali, né? Eh, tipo, ele comentou lá numa reunião, ó, o pessoal tinha que separar as coisas, tal, e aí eu peguei,

  
  

### **00:32:24**

  

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** abri o processo e ilustrei para eles. Falei:"Ó, galera, tá vendo como é que funciona o fluxo novo? Tem que parar com essa mentalidade de esteira antiga". Porque que acontece? Eu até entendi lá o ponto. O time de motores lá abraçou aquela ideia de, ah, tem que unificar numa política só para ser rápido. Mas, cara, essa necessidade de ser rápido é só no início da esteira para provar em crédito. Só, só isso aí precisa ser nãoificado. O resto aqui para trás, cara, tem que fazer tudo separado, porque aí conforme vai subindo o documento, vai mandando informação, eu valido só aquilo ali que mudou. Eles querem abraçar tudo, eles ficaram com essa mentalidade de, ah, tem que ser rápido, não faz sentido. querer resolver um problema que tu não tem, né? Aí eu até comentei isso, eu falei:"Galera, não é assim, ó. Isso aqui só faz sentido no início, mas realmente tem, cara, isso aí normal, a gente vai bater cabeça ali, aprender, volta.

  
  

### **00:33:13**

  

**Marcelo Rodrigues (Marcelinho):** Eh, mas eu acho que assim,

**Vinicius Rodrigues:** M.

**Marcelo Rodrigues (Marcelinho):** não tem muito como escapar, tá? Porque a política de contrato é o goleiro. Eu acho que ela realmente tem que passar o pente fino e ela vai ter coisas lá. Algumas coisas a gente pode antecipar, só que devido ao custo vai acabar caindo pro goleiro. As coisas que são muito caras, só o cliente que passou no funil para compensar.

**Vinicius Rodrigues:** S

**Mateus Alcova:** Cara,

**Marcelo Rodrigues (Marcelinho):** Aí também não vejo tanto o sentido quebrar,

**Mateus Alcova:** os os 3 milhões é daí,

**Marcelo Rodrigues (Marcelinho):** né, em vários.

**Mateus Alcova:** Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Não,

**Mateus Alcova:** que você falou da estrant da

**Marcelo Rodrigues (Marcelinho):** os 3 milhões é por causa do daquilo não que aquele negócio de de que a

**Gustavo Bertolino:** Че

**Mateus Alcova:** Não.

**Marcelo Rodrigues (Marcelinho):** gente fica descartando o lead que a gente não consegue atender, lembra?

**Mateus Alcova:** Ah, putz. OK. Mas é o que a gente deixou de ganhar ou é o que realmente por fato de ter descartado e tal,

  
  

### **00:33:59**

  

**Marcelo Rodrigues (Marcelinho):** É de originação.

**Mateus Alcova:** deixou deixou de originação.

**Marcelo Rodrigues (Marcelinho):** Deixou de fazer originação é o que você paga pro cliente, né?

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Deixamos de pagar 3 milhões ali pro cliente, somando todos, né?

**Mateus Alcova:** Aham. Ou valeu,

**Marcelo Rodrigues (Marcelinho):** pros clientes.

**Mateus Alcova:** cara. Entendi.

**Gustavo Bertolino:** é que não tava claro se era o custo da política. Você era originação?

**Mateus Alcova:** Eh, eu falei, caraca,

**Gustavo Bertolino:** Esse é o ponto.

**Mateus Alcova:** será que é o guso da política? E tá, p\*\*\*\*.

**Marcelo Rodrigues (Marcelinho):** Não é que assim a gente abre mão, lembra que o pessoal falou:"Tudo bem se descarta lead porque a gente não vai fazer esse fallback pra esteira, porque copiar, senão a gente vai gastar maior tempão aqui fazendo sincronismo com core lá, que ia ser mais caótico ainda.

**Mateus Alcova:** Aha.

**Marcelo Rodrigues (Marcelinho):** Então não, não vamos fazer isso, vamos abrir mão. O que acontece? a gente joga para anterior, mas é, cara, é praticamente um descarte porque o não vai querer subir tudo de novo.

  
  

### **00:34:36**

  

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** E aí nessa perda aí que a gente gera esse esse problema.

**Vinicius Rodrigues:** É 3 milhões por mês.

**Marcelo Rodrigues (Marcelinho):** Pelo que eu lembro lá, era alguma coisa assim, cara.

**Vinicius Rodrigues:** Nossa, tô achando inclusive até tô achando até baixo.

**Marcelo Rodrigues (Marcelinho):** Eu lembro desse número de 3 milhões. Eu acho que é por mês, sim, pelo que eu lembro, o gap que dá de originação, né,

**Vinicius Rodrigues:** Mhm.

**Marcelo Rodrigues (Marcelinho):** assim, a margem que a gente tem de apetite, entendeu? Aí, por isso que a gente fica manobrando nesse negócio. Pode ir até 3 milhões. Ah, então pera aí, a gente abre a torneira aqui 18% ou não? É isso que decide. Então, quanto mais feature a gente coloca, mais a gente conseguiria abrir a torneira aqui na entrada,

**Gustavo Bertolino:** Sim.

**Marcelo Rodrigues (Marcelinho):** porque ainda eu tenho esse meu budget de 3 milhões aqui para gastar, entendeu? Então, como a gente já tá chegando nesse patamar que a gente já aumentou, a gente consegue talvez abrir um pouco a torneira.

  
  

### **00:35:24**

  

**Marcelo Rodrigues (Marcelinho):** É isso que vai ter uma negociação ali com o Svabel, né?

**Vinicius Rodrigues:** Legal.

**Marcelo Rodrigues (Marcelinho):** para ver se faz sentido.

**Vinicius Rodrigues:** A

**Gustavo Bertolino:** Mas eh só para fechar esse ponto aí das APEI, eh para retornos de indisponibilidade ou quando AP não responde, a gente faz o a política de contrato retorno GRON para então gerar uma tarefa do decisão de formalização.

**Vinicius Rodrigues:** a step, né? A step, a step que tá com guarda dachuva ali,

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** assumiria Grayzone.

**Gustavo Bertolino:** Entendi. Aí gera uma tarefa para o o para o time de formalização e

**Vinicius Rodrigues:** Isso. Hoje isso já acontece.

**Gustavo Bertolino:** tá aí ele vai acessar a plataforma das API de novo. Não vai tentar acessar mesmo plataforma.

**Vinicius Rodrigues:** Não, eu não, acho que não necessariamente.

**Marcelo Rodrigues (Marcelinho):** Acho que

**Vinicius Rodrigues:** Eles têm outras fontes ali onde eles podem consultar,

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** cadastrar os débitos,

**Gustavo Bertolino:** tá bom.

**Vinicius Rodrigues:** mas é um bom ponto.

**Marcelo Rodrigues (Marcelinho):** não, eles vão tentar revirar nem nem até que ele, cara, às vezes eles botam lá no Detran, porque fazer uma consulta você pode, você bota lá seu CPF, não sei, tem um limite de consulta lá que você bota lá seu CPF, acessa lá e e abre.

  
  

### **00:36:29**

  

**Marcelo Rodrigues (Marcelinho):** Então, até no Detran eles conseguiriam pegar isso aí. Agora para você componentizar isso aí para um sistema ficar batendo, aí eles não disponibilizam. É meio complicado, né?

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** Beleza.

**Vinicius Rodrigues:** Mas é isso,

**Gustavo Bertolino:** Eu tenho tenho dois, não sei se encerrou.

**Vinicius Rodrigues:** fechou.

**Gustavo Bertolino:** Ol, eu tenho dois pontos. Ô Vini, aquela aquela permissão do time de BSP lá pro pro visualizador de lápis, você sabe se já foi feito esse permissionamento?

**Vinicius Rodrigues:** Já já foi feito, já mande já mandei o PR. Eh, nós criamos um grupo novo ali, né, para contemplar os analistas de formal de BSP que vão atuar e a gente já cadastrou a permissão de leitura dos débitos no backoffice.

**Gustavo Bertolino:** Beleza, então, eh, já, eh, já fica concluída essa parte também. Tava com isso na cabeça de tipo, ó,

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** tem que o sol lá.

**Vinicius Rodrigues:** Verdade. Às vezes foco no técnico esquece da dos adjacentes assim, né?

**Gustavo Bertolino:** Pois é. Aí, o segundo ponto é sobre aquele o o script ali do dash do Ronaldo, se vocês entendem que a gente deveria versionar em algum rap ou queria tipo entender com vocês assim se se a gente poderia escolher algum repole para deixar aquilo versionado

  
  

### **00:37:52**

  

**Marcelo Rodrigues (Marcelinho):** É, tem o rappel lá que a gente tá colocando aí na pasta scripts dentro

**Gustavo Bertolino:** dentro de qual projeto?

**Marcelo Rodrigues (Marcelinho):** do orquestrador. A gente tá colocando com tralha lá dentro tem o analisador.

**Gustavo Bertolino:** É, eu pensei no orquestrador também, tá?

**Marcelo Rodrigues (Marcelinho):** É porque também lá é bom porque ele também dá uma podada em algumas

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** coisas, então ele não roda a todos os testes pesados. Quando pasta de scripts, ele ignora. Ele só roda o basiquinho do teste unitário.

**Mateus Alcova:** sabe uma boa?

**Gustavo Bertolino:** บ

**Mateus Alcova:** Sabe uma solução legal também? Eh, que a gente não, eu não tenho muito acesso aqui também. É, seria o Cloud Flir Workers, cara. Acho que o, tipo assim, tem uma solução lá que é de severless, né? Então lá ficaria de o JavaScript dele, né? Que é que basicamente bater nas na na base de cash e tal e buildar o HTML,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Mateus Alcova:** né? Então o servidor na hora do build ele iria requisitar lá, né?

  
  

### **00:38:52**

  

**Mateus Alcova:** F faria o build, geraria o HTML. E o que a gente vê em tela é um é o HTML já processado, entendeu? Nada de requisição e ele já geraria um link, né? Eh, eu acho que eu vi uma PR do Aurelio num repositório que ele criou nesse intuito, tá? Que já é com kit AB action,

**Gustavo Bertolino:** M.

**Mateus Alcova:** já sobe pro, é como se fosse um armazenador de HTML, sabe?

**Gustavo Bertolino:** Sì.

**Vinicius Rodrigues:** M.

**Mateus Alcova:** Só que lá no Cloud Flir, eh,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** aí eu não sei se a gente consegue, talvez a gente consiga dentro desse repositório fazer uma forma de desse né? Eh, tem que trocar uma ideia com ele também para ver, mas é uma outra solução, tá? É trazendo uma outra solução também.

**Gustavo Bertolino:** Boa. No.

**Vinicius Rodrigues:** Ô, ô, Gu, eh, voltando a voltando ao assunto lá de, de que ficou claro que então depois da assinatura de contrato vai ter duas atuações, né, do consultor comercial que manda pro analista para pra outra tarefa deão assistida, que é o de de liberação.

  
  

### **00:39:59**

  

**Gustavo Bertolino:** normalização

**Vinicius Rodrigues:** Perfeito. Do time de liberação. E aí, eh, um ponto importante é que vale testar se o loop tá funcionando certinho, tá? Porque o comercial pode mandar para liberação. Liberação falar:"Pô, pera aí, tá errado,

**Gustavo Bertolino:** errado.

**Vinicius Rodrigues:** não mandou isso.

**Gustavo Bertolino:** O boleto venceu, né? Aí tem que voltar pro comercial de novo.

**Vinicius Rodrigues:** Perfeito. Aí voltar e aí até até convergir para pro analista confirmar ou então descartar mesmo. O consultor comercial também vai ter o poder vai ter o poder de rejeitar, tá? Porque muit muitos clientes vão optar por não seguir depois que descobrir que tem que pagar o IQ. Então é importante fazer essas esses testes esses de variações aí do fluxo,

**Gustavo Bertolino:** Sim, sim. Bem,

**Vinicius Rodrigues:** tá boa.

**Gustavo Bertolino:** bem, bem importante mesmo, cara. Eu tô criando tipo um roteirinho mesmo, tá?

**Vinicius Rodrigues:** Ah, legal.

**Gustavo Bertolino:** até para ter umbook ali e deixar tudo tudo eh mapeado ali para não esquecer nada, tá?

**Vinicius Rodrigues:** Sim, pô. Pô, quem eu quem eu tô querendo enganar, né?

  
  

### **00:40:51**

  

**Vinicius Rodrigues:** Gustavo é o maior testador da Acreditas, cara.

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** Não faça um bug não.

**Gustavo Bertolino:** cara.

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** Ô louco,

**Mateus Alcova:** não passa um bug mesmo,

**Gustavo Bertolino:** que isso?

**Mateus Alcova:** velho.

**Vinicius Rodrigues:** Tua forma aqui é essa, pô. Às vezes você não tá sabendo aí, ó. Mas se quer achar um problema, manda pro Gu que ele que ele vai encontrar.

**Gustavo Bertolino:** Não, que isso?

**Mateus Alcova:** Verdade. Top demais.

**Marcelo Rodrigues (Marcelinho):** O goleirão aí.

**Mateus Alcova:** Muito legal,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Gustavo Bertolino:** Вот.

**Mateus Alcova:** velho.

**Vinicius Rodrigues:** Pô, ontem ele achou um muito aleatório, cara, do tem tem C no como é que é lá? Tem o no débito tem o CNPJ e tem o document. Aí o Gustavo preencheu o document. Quando você preenche o documentescreve o CNPJ. É muito aleatório.

**Mateus Alcova:** Caraca.

**Vinicius Rodrigues:** É, tá tudo zoado.

**Gustavo Bertolino:** Sim,

**Mateus Alcova:** Putz, entendi.

**Gustavo Bertolino:** é um risco, né? Se algum algum front, algum BFF preencher o document ali, ele vai bater no backend. O back end vai fazer essa sobrescrita incorreta ali,

**Mateus Alcova:** Да.

**Vinicius Rodrigues:** p\*\*\*\*.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Gustavo Bertolino:** mas é um bug atualmente lá na P de débitos, tá? O lá na dentro da LAP, não é do front, tá?

**Vinicius Rodrigues:** Fechou então gente,

**Gustavo Bertolino:** Beleza,

**Vinicius Rodrigues:** cestou.

**Gustavo Bertolino:** pessoal.

**Mateus Alcova:** Fechou. Valeu, galera.

**Gustavo Bertolino:** Valeu.

**Mateus Alcova:** Abraço aí. Valeu.

**Vinicius Rodrigues:** Valeu para vocês também.

**Mateus Alcova:** Bom trabalho.

**Vinicius Rodrigues:** Ciaau Ciao.

  
  

### **A transcrição foi encerrada após 00:42:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr