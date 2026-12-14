# ð Observações  

 5 de mar. de 2026

## \[User Account\] Refinamento Técnico

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Refinamento Técnico](https://www.google.com/calendar/event?eid=MGlhYjhsMXJ1bWg2cWtkZTZzc205dG9xZGtfMjAyNjAzMDVUMTgwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.22xi81tlu2gj) [Anotações do Gemini (Espanhol)](https://docs.google.com/document/d/1WeM-1rPsJ4ymKOfOuqxVvaw-3d4i2WIp0EPYeg4SsTU/edit?usp=meet_tnfm_email) 

  

### Resumo

Os participantes, Andre Da Silva Cardoso, Rudolfo Borges Oliveira, Erika Miwa Takahama, Lucas Souza e David Alves Pereira, discutiram e definiram o fluxo de autenticação, focando na atualização do diagrama de sequência e na validação inicial por e-mail, com Rudolfo Borges Oliveira esclarecendo que o primeiro acesso seria identificado pela ausência do atributo *verified* na base *Person*. O grupo decidiu incluir a validação por telefone na primeira versão, seguindo o padrão de validação dupla (*e-mail* e telefone) do fluxo de *benefício* para garantir a qualidade dos dados, além de concordar com a necessidade de uma tela de login para lidar com o fluxo de retorno e a chamada para o *Account Recovery* em casos de mudança de *claim* pós-OTP. Rudolfo Borges Oliveira se comprometeu a criar as atividades no Jira, separando tarefas para BFF e *App*, e Lucas Souza ficou responsável por levantar a governança e a estrutura da infraestrutura de eventos (*Segment* e *Mixpanel*) com as lideranças de *core components*.

### Detalhes

  - **Discussão Informal e Comentários Iniciais**: Os participantes iniciaram a reunião com saudações e comentários informais sobre o café, incluindo uma piada sobre o café de escritório e uma menção ao café especial que Andre Da Silva Cardoso comprou, que era "horroroso" ([00:00:00](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.ouic8r1g5012)). Andre Da Silva Cardoso também comparou o café ruim com o café do exército, que seria pior ([00:05:08](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.uq2m4mayoi8j)).
  - **Revisão do Material e Fluxo**: Rudolfo Borges Oliveira retomou a discussão sobre o material iniciado na reunião anterior e sugeriu que o diagrama de sequência e as telas existentes precisavam ser atualizados com base nas discussões nas \*threads\*. Eles concluíram que as telas atuais não eram mais necessárias, pois o Figma já continha o que era preciso, focando a necessidade em mapear os fluxos ([00:05:08](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.uq2m4mayoi8j)).
  - **Atualizações no Fluxo e Condições de Login**: Erika Miwa Takahama informou que Raul havia criado a versão atual do fluxo, mas que ela adicionou a parte de login que faltava, que parecia ter sido esquecida. Rudolfo Borges Oliveira indicou que a primeira condição a ser verificada no fluxo era se a pessoa usuária era nova ([00:06:14](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.oe40pp508x7y)).
  - **Validação de Celular vs. E-mail**: Andre Da Silva Cardoso perguntou sobre o ponto de validação do celular, e Rudolfo Borges Oliveira esclareceu que, nesta primeira versão, a validação seria apenas por e-mail, embora no login (retorno) a pessoa usuária pudesse escolher entre celular ou e-mail. No primeiro acesso, a pessoa usuária precisaria passar pelos dois fluxos de validação (e-mail e celular), mas por enquanto, seria implementada apenas a validação de e-mail ([00:07:15](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.plhm3lmx3ia2)).
  - **Identificação de Primeiro Acesso (Verified)**: Rudolfo Borges Oliveira levantou a questão de como identificar se era o primeiro acesso, já que o preenchimento do \*Bitform\* cria automaticamente uma conta. Eles propuseram identificar a primeira autenticação consultando a base \*Person\* e verificando o atributo \*verified\* do contato, onde a ausência desse atributo indicaria que a pessoa usuária nunca se autenticou ([00:08:05](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.6bi2dckkuftg)).
  - **Esclarecimento sobre "Verified"**: Andre Da Silva Cardoso buscou um esclarecimento sobre o termo \*verified\*, e Rudolfo Borges Oliveira explicou que \*Person Verified\* (V2) é a base, mas o atributo \*verified\* que eles estavam discutindo se referia ao contato, marcado quando a pessoa usuária faz o primeiro login ([00:09:21](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.tea2tw3bszi4)). A ausência de qualquer conta \*verified\* indicaria uma pessoa usuária nova ([00:10:13](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.pqzkqgyo94d)).
  - **Discussão sobre Redução de Escopo e Tela de Login**: Erika Miwa Takahama questionou se a tela de login seria necessária, dado o plano de focar apenas na verificação por e-mail inicialmente. Lucas Souza e Rudolfo Borges Oliveira concordaram que a tela de login deveria existir para lidar com a regra de retorno, permitindo que as pessoas usuárias que já realizaram o login uma vez sigam um caminho diferente e voltem para a esteira se não concluírem o processo na primeira tentativa ([00:10:13](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.pqzkqgyo94d)).
  - **Implementação de Telefone na Validação**: O grupo discutiu a inclusão da validação por telefone, e Lucas Souza questionou se o esforço de desenvolvimento seria significativamente maior. Rudolfo Borges Oliveira sugeriu que o fluxo é semelhante e as telas são idênticas, então não aumentaria muito o esforço ([00:12:21](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.qm6utlaycxzp)). Eles concordaram que, se possível, incluir o telefone agora seria melhor para evitar revisitas futuras, pois a necessidade de telefone é certa para manter o mesmo comportamento do aplicativo existente ([00:13:21](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.yza1loc1duig)).
  - **Remoção de Regra Inapropriada**: Rudolfo Borges Oliveira questionou uma regra de fluxo que exigia a finalização de uma etapa se existisse um telefone ou e-mail do tipo \*personal\* cadastrado, o que parecia estranho ([00:13:21](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.yza1loc1duig)). Erika Miwa Takahama explicou que essa regra provavelmente veio de um contexto de \*benefícios\*, onde fazia sentido, mas não para o fluxo atual, e se prontificou a removê-la ([00:14:53](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.fopiz6gqam8b)).
  - **Verificação Adicional e Fluxo de Preenchimento de E-mail**: Rudolfo Borges Oliveira mencionou uma segunda regra para verificar a existência de um contato do tipo \*account\* para seguir diretamente para a tela de OTP ([00:14:53](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.fopiz6gqam8b)). Se não houvesse, a pessoa usuária iria para a tela de preenchimento de e-mail, e Lucas Souza sugeriu preencher previamente o e-mail do \*lead\* ([00:15:58](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.ubgyj0chyv9v)). Rudolfo Borges Oliveira concordou que preencher o e-mail faria sentido, mas o fluxo de não ter um e-mail parecia estranho, visto que a informação já viria do \*Lead Form\* ([00:17:05](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.532eorrxvwj)).
  - **Verificação de E-mail e Opção de Mudança**: O consenso foi que a verificação de existência do e-mail é desnecessária, mas é fundamental a opção de mudar o e-mail, caso a pessoa usuária tenha digitado errado no \*Lead Form\* ou queira modificar a informação. Se a pessoa usuária quiser mudar o e-mail sem ter feito OTP, eles seguem um fluxo para edição, batendo na autenticação para mudar a \*claim\* ([00:18:05](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.isclxemeusvi)) ([00:26:59](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.jp52dpkn5n71)).
  - **Verificação por Tipo de Contato e Claims**: Rudolfo Borges Oliveira esclareceu que a validação por tipo de contato era importante porque uma pessoa usuária poderia ter um telefone verificado e um e-mail não verificado ([00:18:51](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.90984wx0egy9)). A chave para identificar a pessoa usuária seria o CPF, obtido através da \*Person\* usando o \*personID\* e \*assetID\* da \*LAP\* ([00:24:25](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.mxogke4haygu)).
  - **Fluxo de Mudança de E-mail e Account Recovery**: A discussão se concentrou no fluxo de mudança de e-mail quando a pessoa usuária já realizou o OTP, o que os levaria ao \*Account Recovery\*. Rudolfo Borges Oliveira explicou que o \*Account Recovery\* pode levar a um processo manual de até 11 dias se a pessoa usuária não for aprovada na validação de biometria ou nos critérios ([00:28:07](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.snf64zn7csih)) ([00:30:06](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.xmrpafpgxxtb)).
  - **Account Recovery e Retorno ao Fluxo**: A equipe concordou em assumir que o \*Account Recovery\* funcionaria sem problemas. Erika Miwa Takahama e Lucas Souza discutiram o desafio de fazer a pessoa usuária retornar automaticamente para o ponto exato do fluxo após a recuperação ([00:30:53](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.i11rib61bkcz)). Eles concluíram que seria possível customizar o \*Account Recovery\* para retornar a pessoa usuária para o início do fluxo de autenticação ([00:32:13](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.jtji9t2h40d7)).
  - **Detalhes da Chamada ao Account Recovery**: David Alves Pereira levantou a preocupação de que, ao direcionar para o \*Account Recovery\*, a pessoa usuária poderia alterar o e-mail em vez do telefone, ou vice-versa ([00:33:15](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.3err8hiylte5)). Rudolfo Borges Oliveira respondeu que o \*Account Recovery\* precisaria ser chamado para uma tela específica, após a seleção do \*claim\*, para preencher um novo e-mail ou telefone, sem passar pelo início do processo de \*Account Recovery\* ([00:34:20](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.ga3i3r3jrmkd)).
  - **Validação Sequencial de Claims**: Lucas Souza levantou a dúvida se a pessoa usuária precisaria realizar as duas validações (e-mail e telefone) em sequência, ou se seria suficiente apenas uma. Rudolfo Borges Oliveira indicou que o fluxo de \*benefício\* exige as duas validações (contato \*personal\* e \*verified\* para ambos) e, portanto, eles deveriam seguir esse padrão ([00:35:13](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.golk35fr94df)).
  - **Decisão sobre Validação de Dados (Veracidade vs. Autenticação)**: A equipe questionou se o objetivo era garantir a veracidade dos dados informados no \*Lead Form\* ou apenas fazer a autenticação ([00:38:52](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.i2tv7ry6buch)). Rudolfo Borges Oliveira argumentou que a validação dos dois \*claims\* era importante para evitar informações "sujas" na base e garantir a comunicação futura com a pessoa usuária ([00:42:16](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.rh3r1j3viuge)). Eles decidiram seguir o fluxo de \*benefício\*, validando ambos, o que geraria menos atrito e não atrasaria o escopo ([00:43:19](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.be2wqgumrerj)).
  - **Limitações do Account Recovery**: David Alves Pereira perguntou sobre as limitações do \*Account Recovery\*, e Rudolfo Borges Oliveira confirmou que existem quatro tentativas de biometria antes do bloqueio ([00:44:06](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.26gxv1j7uq0u)). Eles também esclareceram que o \*Account Recovery\* só é chamado se a pessoa usuária já tem um OTP e deseja alterar o e-mail/telefone, e não para o primeiro acesso ([00:45:10](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.svkjvvp743xg)).
  - **Próximos Passos e Documentação**: Rudolfo Borges Oliveira informou que continuaria a escrever as atividades e as regras do fluxo, e levaria isso para o Jira. Eles concordaram em não focar em discussões que não são fundamentais no momento ([00:48:06](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.oiy3eqgttwfx)). Rudolfo Borges Oliveira também se comprometeu a criar um diagrama de sequência para cada cenário de fluxo ([00:49:08](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.xthc6iiw115t)).
  - **Criação de Atividades de Desenvolvimento**: David Alves Pereira sugeriu a divisão das atividades por BFF (Backend For Frontend) e \*App\*, e que as regras de negócio de tela deveriam ser devolvidas pelo BFF, usando \*flags\* de \*true\* ou \*false\*, para que a tela não contivesse a lógica de negócio ([00:50:03](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.sfmzuykupimt)). Rudolfo Borges Oliveira concordou e disse que criaria tarefas separadas para BFF e tela ([00:50:55](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.jpo28lw47o5s)).
  - **Eventos de Front-end (Segment/Mixpanel)**: Lucas Souza levantou a importância de implementar o envio de eventos para o \*Segment\* para garantir métricas de usabilidade e iterar nas melhorias ([00:52:43](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.rqth4dwl51gz)). Erika Miwa Takahama e Rudolfo Borges Oliveira concordaram, citando o alto custo e as limitações do \*Data Dog\*, e a maior autonomia que o \*Segment\* e o \*Mixpanel\* oferecem para produto e design ([00:55:09](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.58zvf9pwgo7i)). Lucas Souza mencionou que levantaria a questão com as lideranças de \*core components\* para entender a governança da implementação ([00:58:11](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.etl9b8ut5rru)).
  - **Divisão de Responsabilidades e Estrutura de Eventos**: Rudolfo Borges Oliveira e David Alves Pereira discutiram a divisão de responsabilidades, onde o mapeamento e documentação dos eventos ficarão no componente interno, enquanto a Unidade de Negócios (BU) cuidará dos dashboards e métricas. David Alves Pereira levantou a questão de verificar se já existe algo que possa ser aproveitado para a implementação, pois, caso contrário, será necessário criar a estrutura base. Lucas Souza ficou encarregado de levantar como a infraestrutura de eventos, incluindo o Mixpanel, será estruturada dentro do "core components" e quem será o responsável por esse componente genérico ([00:59:38](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.af9ddehk2uks)).
  - **Governança da Infraestrutura de Eventos**: Lucas Souza confirmou que perguntará sobre a governança da infraestrutura de eventos no Mixpanel para garantir que não haja equívocos durante a comunicação ([00:59:38](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.af9ddehk2uks)). David Alves Pereira e Rudolfo Borges Oliveira concordaram que esta é a abordagem correta. Rudolfo Borges Oliveira sugeriu começar imediatamente com a implementação dos eventos, mencionando que a área de benefícios não possui uma implementação ativa no momento ([01:00:37](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.5q3su1doexum)).
  - **Status da Implementação de Eventos em Benefícios**: Erika Miwa Takahama observou que o Figma de Benefícios possui alguns eventos mapeados e acredita ter visto um dashboard da área no Mixpanel, sugerindo que eles podem ter feito a transição. Rudolfo Borges Oliveira mencionou que Benefícios começou com 'run', removeu-o e atualmente está sem nada, mas indicou que pode ser possível aproveitar o código existente de lá para acelerar a implementação. Lucas Souza concluiu o tópico, indicando que levará as dúvidas sobre a obrigatoriedade de desenvolver dois aplicativos em sequência e a infraestrutura de eventos para a equipe no dia seguinte ([01:00:37](https://docs.google.com/document/d/1TAJI6sJ5QCh1Ck6oRJC3wvZmPSzvBhQv4pvkPgGieTM/edit?ouid=108913238464406425154#heading=h.5q3su1doexum)).

### Próximas etapas sugeridas

  - Erika Miwa Takahama vai remover a regra do fluxo que verifica se existe um telefone e um e-mail de contato do tipo 'personal', a qual finaliza o step.
  - Lucas Souza vai levantar a dúvida com o time de Auto se é necessário realizar as duas validações (e-mail e telefone) em sequência no fluxo de login.
  - Rudolfo Borges Oliveira vai continuar o preenchimento e levar as atividades para o Jira, além de criar diagramas de sequência para os fluxos autenticado e não autenticado, e remover as telas irrelevantes do Figma.
  - Rudolfo Borges Oliveira e David Alves Pereira vão se dividir para escrever as tarefas e definir os fluxos de implementação para o desenvolvimento do BFF e do app.
  - Lucas Souza vai questionar o grupo de lideranças de 'core components' sobre a implementação e governança de eventos do Segment/Mixpanel.
  - Lucas Souza vai levantar a governança da infraestrutura de eventos do Mix Panel em core components, incluindo quem criará a estrutura base e quem será responsável pela biblioteca genérica de eventos.
  - Lucas Souza vai mandar a dúvida sobre a infraestrutura de eventos no canal e atualizar o grupo.
  - Lucas Souza levará para a turma amanhã a dúvida relacionada à obrigatoriedade de fazer os dois apps da sequência.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-kekPLsF7vktL1hS059iDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 5 de mar. de 2026

## \[User Account\] Refinamento Técnico - Transcrição

### 00:00:00

   
**Andre Da Silva Cardoso:** M.  
**David Alves Pereira:** Boa tarde,  
**Rudolfo Borges Oliveira:** Boa tarde, pessoal.  
**Lucas Souza:** E aí,  
**Rudolfo Borges Oliveira:** Opa.  
**Lucas Souza:** turma?  
**Rudolfo Borges Oliveira:** ou será que h de cantar também.  
**Lucas Souza:** Cara, acho que podemos começar. Deixa eu ver aqui. Acho que ela confirmou.  
**Erika Miwa Takahama:** E aí, galera?  
**Lucas Souza:** Ja.  
**Andre Da Silva Cardoso:** Perdão, pessoal. Tava tomando um café  
**Lucas Souza:** necessário.  
**Andre Da Silva Cardoso:** no eh não no calor do Rio de Janeiro necessariamente, mas  
**Rudolfo Borges Oliveira:** Tô aqui no Red Bull já, cara.  
**Andre Da Silva Cardoso:** e infelizmente não é o café maneiro do que a gente toma, Érica, mas é um é o que é o que dá. Cara, eu comprei comentário pra gente começar. Eu gosto de comprar café especial, geralmente compra mo e tudo mais. Aí eu comprei, eu tava, não ia dar tempo, meu, eu não prestei atenção quanto tinha ainda no meu café, não ia dar tempo de eu comprar no cara que eu geralmente compro, que leva uns quatro dias. Aí eu comprei na Amazon que dizia que chegava no dia seguinte, eu comprei o café, meu irmão, cara, eu e minha esposa tomamos falando assim, cara, não é possível que estejam vendendo isso de verdade, então tipo assim, a gente acha que ele teve algum e as notas no na Amazon 5, 4,5, eu falei: "Cara, eu peguei um lote azarado, alguma, algum problema deu, cara, era possível, cara. Tinha,  
   
 

### 00:04:12

   
**Andre Da Silva Cardoso:** o gosto era horroroso, não é aquele gosto horroroso do tipo, ah, é um café que não é tão mano, não, não, gosto ruim mesmo, parecia que tava podre". Eu falei: "Cara, não tem sentido isso, cara".  
**Erika Miwa Takahama:** do que do escritório.  
**Lucas Souza:** Você  
**Andre Da Silva Cardoso:** O do escritório é um clássico café de escritório, aquele café meio aguado, meio sem graça, mas não é horrível.  
**Lucas Souza:** não  
**Andre Da Silva Cardoso:** Esse café era horrível. Era horrível. É, é aquele que é aquele que você toma metade, você fala assim: "Não,  
**Lucas Souza:** criativa.  
**Andre Da Silva Cardoso:** cara, não tá certo isso, cara. Muito ruim." Mas perdão, galera, não queria aprender, não. Podem, por favor.  
**Rudolfo Borges Oliveira:** per escritório, você não paga, né? Tá tudo  
**Andre Da Silva Cardoso:** pelo menos  
**Lucas Souza:** É aquele negócio para você ficar acordado,  
**Rudolfo Borges Oliveira:** bem.  
**Lucas Souza:** pô.  
**Andre Da Silva Cardoso:** isso.  
**Lucas Souza:** Tá um susto no organismo, né? Ele fala: "Caramba, tem um negócio  
**Andre Da Silva Cardoso:** Eh, cara,  
**Lucas Souza:** esquisito  
**Andre Da Silva Cardoso:** você não é porque você nunca Eu trabalhei no exército durante muito tempo.  
   
 

### 00:05:08

   
**Andre Da Silva Cardoso:** Não fui militar, mas eu trabalhei no exército durante muito tempo. Café do exército é muito pior,  
**Lucas Souza:** é a máxima, né, cara? Não dá para ser bom sempre, mas aparentemente sempre dá para ser pior.  
**Andre Da Silva Cardoso:** p\*\*\*\*. Vou te falar. Perdão.  
**Rudolfo Borges Oliveira:** Bom, eh, acho que na última a gente conversou aqui sobre esse material, né, que a gente tinha iniciado. Ol, tem muita coisa para alterar aqui. Acho que esse diagrama de sequência aqui já não faz mais sentido. outras mudanças que nós tivemos ali, né? O fluxo. Acho que as telas também que estão aqui, acho que já vale atualizar ali com base no que foi discutido ali nas trads, né? Acho que nem vale mais ter essas telas aqui, na verdade era mais pra gente iniciar a discussão. Acho que no Fedman já tem tudo ali, é mais mapear mesmo nos fluxos, né? Eu comecei a escrever aqui algumas atividades,  
**Lucas Souza:** Ah.  
**Rudolfo Borges Oliveira:** né? Não trouxe as atividades que a gente já tava puxando, mas entendendo ali agora o fluxo e as regras, etc. Aí acho que vale a pena a gente puxar o Figma para começar a discutir em cima dele.  
   
 

### 00:06:14

   
**Rudolfo Borges Oliveira:** Eu acho que tem uns pontos interessantes pra gente discutir aqui. Bom, ah, eu não sei quem que tá, você sabe quem que tá atualizando isso aqui, Lucas? que eu vejo que sempre mudam aqui as regras, as eh as  
**Erika Miwa Takahama:** Esse, na verdade, quem fez essa versão foi o Raul, só que essa essa partezinha aqui do fluxo,  
**Rudolfo Borges Oliveira:** condições.  
**Erika Miwa Takahama:** ele não tinha adicionado antes. Meu até perguntei o que que pode ter rolado, né? Se eles consideraram alguma coisa diferente, mas parece que foi só esqueceram mesmo. Então eu adicionei nesse fluxo essa parte desse do dessa parte do login, né?  
**Rudolfo Borges Oliveira:** Bom,  
**Erika Miwa Takahama:** M.  
**Rudolfo Borges Oliveira:** então, eh, acho que a primeira condição que nós temos aqui é se o usuário ele é um usuário novo.  
**Andre Da Silva Cardoso:** Perdão, Rodolo, mil perdão de te interromper, é porque eu tô, cara, eu tô chegando, sentando na janela, então peço desculpa se eu tiver essa minha pergunta for muito estúpida. A gente tá tendo uma discussão muito grande no México e eu acho que essa discussão veio pro Brasil também. Eh,  
**Rudolfo Borges Oliveira:** No.  
   
 

### 00:07:15

   
**Andre Da Silva Cardoso:** como é, onde, em que ponto vai ficar a validação de celular?  
**Rudolfo Borges Oliveira:** Ela fica, na verdade que não vai ter celular agora, né? Acho que é só email essa primeira versão,  
**Andre Da Silva Cardoso:** Ah, é porque é porque é isso, né?  
**Rudolfo Borges Oliveira:** né?  
**Andre Da Silva Cardoso:** Uma pessoa pode escolher celular ou e-mail. Não.  
**Rudolfo Borges Oliveira:** Não, no login sim.  
**Andre Da Silva Cardoso:** Ah,  
**Rudolfo Borges Oliveira:** No login é celular ou e-mail.  
**Andre Da Silva Cardoso:** tá.  
**Rudolfo Borges Oliveira:** Aí quando você já tem uma conta cadastrada, no caso, não é não é o seu primeiro acesso, né? No primeiro acesso ele obrigatoriamente teria que passar pelos dois fluxos de validação,  
**Andre Da Silva Cardoso:** Tá,  
**Rudolfo Borges Oliveira:** de e-mail e depois celular.  
**Andre Da Silva Cardoso:** tá  
**Rudolfo Borges Oliveira:** Eu acho que agora só o e-mail, né?  
**Andre Da Silva Cardoso:** bom.  
**Rudolfo Borges Oliveira:** Acho que foi isso que eu entendi ali da trad. Agora a gente implementa só a validação de e-mail,  
**Andre Da Silva Cardoso:** Tá bom.  
**Rudolfo Borges Oliveira:** mas a opção fica aqui nesse ponto onde ele já teria um login, já seria um segundo acesso, um retorno, e aí de fato ele poderia escolher um dos dois aqui para fazer o login.  
   
 

### 00:08:05

   
**Rudolfo Borges Oliveira:** E aí até falando aqui, acho que eu parei nesse ponto aqui do primeiro acesso que acho que umas coisas que nós discutimos ali durante as conversas iniciais, como identificar que é um primeiro acesso do usuário, né? Eh, porque quando você preenche o Bitform de Autocut, automaticamente ele já cria uma um account e já cria uma personal, né? Então você já vai com um account personal ali. E aí como identificar que aquele aquela account foi criada naquele exato momento,  
**Andre Da Silva Cardoso:** M.  
**Rudolfo Borges Oliveira:** né? Ou que é uma account antiga que o usuário só tá retornando? Bom, o que eu consegui mapear aqui de opção pra gente identificar seria consultando a base de person. E aí person tem ali o evento de person recebe, né, de de account ali o evento de create accounted e marca após o login como verified. Então eh daria pra gente, acho que nós, não sei se nós temos data lá, data de criação, mas temos essa possibilidade de verificar o verified. Se não tem nenhum tipo de account verified, é porque ele nunca logou, que eu acho que já atenderia essa regra aqui. Faz sentido para  
**Andre Da Silva Cardoso:** Deixa eu te perguntar aí.  
**Rudolfo Borges Oliveira:** vocês?  
**Andre Da Silva Cardoso:** Eu novamente eu vou fazer perguntas só para eu também me situar.  
   
 

### 00:09:21

   
**Andre Da Silva Cardoso:** Quando o verified a gente não vai ter pessoas que tinham, porque aí eu tô compando com o que eu lembro mais ou menos e o David e a Érica pandemia corrigir da época do Altofim. Tinha gente que já tinha parado no autofim, mas não estava necessariamente na person verified ou tinha sempre foi.  
**Rudolfo Borges Oliveira:** Aí, aí são dois conceitos diferentes.  
**Andre Da Silva Cardoso:** Beleza,  
**Rudolfo Borges Oliveira:** A person verified,  
**Andre Da Silva Cardoso:** então isso.  
**Rudolfo Borges Oliveira:** que também chama de V2, é a base, né? E o atributo verified do do contato é outra coisa.  
**Andre Da Silva Cardoso:** Uhum. Ah,  
**Rudolfo Borges Oliveira:** Esse verified,  
**Andre Da Silva Cardoso:** desculpa.  
**Rudolfo Borges Oliveira:** eu tô falando aqui,  
**Andre Da Silva Cardoso:** Então aí o contato.  
**Rudolfo Borges Oliveira:** é o atributo lá do do contato que a gente marca como verified quando a gente recebe um isso, quando a gente recebe o primeiro,  
**Andre Da Silva Cardoso:** Beleza.  
**Rudolfo Borges Oliveira:** o usuário faz o primeiro login, aí ele marca esse atributo como verified, né?  
**Andre Da Silva Cardoso:** Desculpa, cara.  
**Rudolfo Borges Oliveira:** É,  
**Andre Da Silva Cardoso:** Valeu,  
**Rudolfo Borges Oliveira:** não, tudo bem, sem problema. Ah, então acho que aqui a gente teria condições de olhar pro verified.  
   
 

### 00:10:13

   
**Rudolfo Borges Oliveira:** Se não tiver nenhum tipo de account ali verified, daria para entender que esse usuário nunca logou e que ele seria um usuário novo, né? que aí ele seguiria aqui nesse nesse fluxo. Então o fluxo do não pode pode não,  
**Erika Miwa Takahama:** Posso fazer um só um questionamento?  
**Rudolfo Borges Oliveira:** né?  
**Erika Miwa Takahama:** Eh, só porque a gente tava falando sobre aquele diminuição de escopo, né, de tentar fazer só uma verificação em vez de duas, que seria acho que o do e-mail e deixar o do telefone para depois. Eh,  
**Lucas Souza:** Eu  
**Erika Miwa Takahama:** a gente decidiu se a gente vai fazer isso,  
**Andre Da Silva Cardoso:** Так.  
**Erika Miwa Takahama:** porque eu acho que com essa decisão impacta um pouco do que que a gente prioriza aqui, né? Porque com isso eu acho que essa tela aqui de login não precisaria ser feita. Ou estou  
**Rudolfo Borges Oliveira:** Eu acho que sim,  
**Erika Miwa Takahama:** enganada.  
**Rudolfo Borges Oliveira:** Porque  
**Lucas Souza:** acho que talvez essa tela não precisaria existir,  
**Rudolfo Borges Oliveira:** Sì.  
**Lucas Souza:** mas só que a regra ela continua precisando existir,  
**Erika Miwa Takahama:** Ah.  
**Lucas Souza:** porque dependendo se o se é um novo usuário ou se é um usuário que já tem já realizou login alguma vez, a gente vai e apresentar um comportamento diferente, né?  
   
 

### 00:11:21

   
**Lucas Souza:** Se o cara já realizou algum login, ele ele não vai se ele não vai ter o precisar ter aquele edição de dados, né, alguma coisa  
**Rudolfo Borges Oliveira:** Exato. Se se ele já fez login,  
**Lucas Souza:** assim.  
**Rudolfo Borges Oliveira:** ele cai aqui na tela para eh visualizando os frames, né, que já foram autenticados ali em algum momento. E acho que a única opção aqui é recuperação de conta, que acho que é o fluxo que tem na no e no. Então eu tô aqui, não consigo logar com esses tremers que estão aqui, eu tenho que recuperar minha conta, passar pelo fluxo, recuperação de conta. Se é um usuário novo que nunca fez login aí que não tem lá aquele atributo defí ele esquerando esse fluxo de cá. Eu acho que faz sentido a tela justamente por conta esse retorno,  
**Erika Miwa Takahama:** Tá.  
**Rudolfo Borges Oliveira:** né? Se o cara não conclui o processo naquele momento, mas quer retornar em outro momento.  
**Erika Miwa Takahama:** Ah.  
**Rudolfo Borges Oliveira:** Então ele volta pra esteira, acho que aí ele faz faz sentido ele passar pelo login aqui. Por mais que tenha aquela questão de refresh token, token mais longo, refresh token, etc. Mas pode ainda cair nessa necessidade de ter um uma segunda autenticação, né?  
   
 

### 00:12:21

   
**Erika Miwa Takahama:** É, é que eu acho que se a gente quisesse diminuir escopo, nesse caso específico que você comentou por último, eu tinha pensado, p\*\*\*, a gente podia, como só vai ter o e-mail, né, a gente poderia só fazer ele voltar pro fluxo de validação de e-mail normalmente. Eh, mas assim, eu acho que no médio prazo ali a gente vai ter que fazer de todo jeito essa tela. Então, acho que tudo bem se a gente conseguir puxar isso.  
**Lucas Souza:** É, eu também não acho que a gente vai conseguir empurrar a implementação do telefone para muito paraa frente. Acho que é só uma questão de faseamento de entregas  
**Rudolfo Borges Oliveira:** É,  
**Lucas Souza:** aqui.  
**Rudolfo Borges Oliveira:** também acho. E acho que também não faz sentido não ter o telefone, sabe?  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** Acho que não faz sentido.  
**Lucas Souza:** Sim.  
**Rudolfo Borges Oliveira:** Então,  
**Andre Da Silva Cardoso:** No.  
**Lucas Souza:** É assim, a dúvida geral, assim,  
**Rudolfo Borges Oliveira:** bom,  
**Lucas Souza:** questão de de esforço de desenvolvimento, a gente aumenta muito o esforço para já implementar também o telefone?  
**Rudolfo Borges Oliveira:** eu acho que não, cara. Eu acho que o é o fluxo é semelhante, as telas são idênticas, né?  
   
 

### 00:13:21

   
**Rudolfo Borges Oliveira:** É, o geração de OTP é a mesma coisa. Acho que não aumenta muito  
**Lucas Souza:** Porque se é assim,  
**Rudolfo Borges Oliveira:** não.  
**Lucas Souza:** se a gente entender que faz sentido dentro do prazo que a gente conversou com o Aurélio ali também trazer o telefone, aí eu já traria o telefone no É porque aí a é uma coisa menos  
**Rudolfo Borges Oliveira:** Sim,  
**Lucas Souza:** pra gente revisitar depois.  
**Rudolfo Borges Oliveira:** sim.  
**Andre Da Silva Cardoso:** Mas é para trazer o telefone ou é para implementar a validação de telefone também?  
**Lucas Souza:** implementar validação de telefone.  
**Andre Da Silva Cardoso:** Tá. E aí, uma dúvida aí, eu novamente eu tô tentando contexto. Eh, a gente vai controlar se essa validação por feiture flag ou ou vai botar com certeza, porque é uma coisa que eles querem com certeza ou ainda tá em dúvida?  
**Rudolfo Borges Oliveira:** Não é uma coisa que é que é certeza, né? A gente tá tentando trabalhar só com e-mail para reduzir escopo,  
**Andre Da Silva Cardoso:** Ah,  
**Rudolfo Borges Oliveira:** mas necessitado de telefone é é manter o mesmo comportamento da do app,  
**Andre Da Silva Cardoso:** tá.  
**Rudolfo Borges Oliveira:** né?  
**Andre Da Silva Cardoso:** Tá beleza.  
**Rudolfo Borges Oliveira:** a gente tem as duas opções ali. Bom, aí tem uma regra aqui que eu acho que eu não preciso entender, na verdade, o motivo dela, eh, que é essa regra aqui, onde se existe um telefone de contato do tipo personal, se existe um um e-mail, né, de contato cadastrado em do tipo personal, a gente finaliza o a finaliza o step, a gente não avança.  
   
 

### 00:14:53

   
**Rudolfo Borges Oliveira:** Não, não consegui ainda entender o motivo da regra, mas eu vou desculpa. Perguntei quem é que tava alterando isso aqui para validar se de fato isso aqui faz sentido. Para mim não faz sentido,  
**Erika Miwa Takahama:** Eh,  
**Rudolfo Borges Oliveira:** sabe?  
**Erika Miwa Takahama:** eu acho que o Raul pegou isso daí do de benefícios, então acho que era uma regra que existia lá em  
**Rudolfo Borges Oliveira:** Ah, tá. Tá bom. Então agora entendi.  
**Erika Miwa Takahama:** benefícios.  
**Rudolfo Borges Oliveira:** É porque de fato benefício necessita de um telefone do tipo personal e ele cria no momento da UTP. Então aí faz sentido não ter. acha que pra gente isso não faz sentido,  
**Erika Miwa Takahama:** Ah,  
**Rudolfo Borges Oliveira:** principalmente porque ele passa pelo esse fluxo aqui de verificação se é um novo usuário ou não.  
**Erika Miwa Takahama:** tá.  
**Rudolfo Borges Oliveira:** Se é um novo usuário, eu não deveria ter de fato um contato e-mail do tipo personal.  
**Erika Miwa Takahama:** Tá,  
**Rudolfo Borges Oliveira:** Então acho que isso aqui de fato não faz sentido.  
**Erika Miwa Takahama:** eu posso tirar já esse esse daí.  
**Rudolfo Borges Oliveira:** Beleza?  
**Erika Miwa Takahama:** Amen.  
**Rudolfo Borges Oliveira:** Aí avançando aqui, tem uma segunda regra que é para identificar se de fato tem um um tipo de contato ali do tipo account, né, em off, só para poder seguir pra tela de de ATP direto.  
   
 

### 00:15:58

   
**Rudolfo Borges Oliveira:** Se não tiver, ele segue pra tela aqui de preenchimento do e-mail.  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** Bom, acho que isso aqui me parece um pouco estranho também, porque se ele já passou por esse processo de validação aqui, ele teoricamente isso aqui já deveria existir. Mas tudo bem, acho que faz sentido fazer um double check, especialmente por ser sistemas diferentes, né? Aqui a gente tá falando de person, aqui a gente tá falando de alfa, acho e é alf que tem ali os cimes, então faz sentido a gente de fato verificar em off. E aí já inicia o fluxo de de autenticação. E aí é geração do da OTP, validação de OTP e aqui que entra depois a parte de de telefone. Então se repete aqui mesmo fluxo que nós temos ali de validação. E mais uma vez isso aqui não faz sentido, mas o fluxo nós temos validação de e-mail. a gente tem as mesmas regras aqui para validação de de telefone, né?  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** Eh,  
**Lucas Souza:** Uma dúvida no nessa setinha para baixo aí, verificação do tipo account, o que que acontece? Ele vai pra tela de cadastro,  
**Rudolfo Borges Oliveira:** ele vai, ele dá a opção de preenchimento do  
   
 

### 00:17:05

   
**Lucas Souza:** né?  
**Rudolfo Borges Oliveira:** e-mail.  
**Lucas Souza:** Dá pra gente já trazer preenchido o e-mail que vem do lead, porque teoricamente ele passou pelo lead e caiu nessa tela. Validamos que ele não tem uma conta, ele não teve nenhum login, pelo menos. e não tem uma conta. Daria pra gente já trazer isso preenchido com o e-mail que ele colocou no  
**Andre Da Silva Cardoso:** Seria bom até para ele,  
**Rudolfo Borges Oliveira:** Então, eh,  
**Andre Da Silva Cardoso:** desculpa,  
**Lucas Souza:** leador?  
**Andre Da Silva Cardoso:** seria bom até caso ele tenha colocado um e-mail errado. Quando você repetir, ele vai mostrar, ele vai orar. Putz, escrevi o d errado. Entendeu? Por  
**Rudolfo Borges Oliveira:** É,  
**Andre Da Silva Cardoso:** exemplo.  
**Rudolfo Borges Oliveira:** então acho que eu eu acho que essa regra é meio estranha porque eh ele passa peloform, ele obrigatoriamente preenche o e-mail. Então aqui ele vai ter um account do tipo e-mail,  
**Andre Da Silva Cardoso:** Uhum.  
**Rudolfo Borges Oliveira:** a não ser que ele saia,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** não entre nesse ponto, porque aqui ele já vem do lead, né? Passou por essa regra, não tem, é o primeiro acesso, vem um para cá, então muito difícil.  
   
 

### 00:18:05

   
**Lucas Souza:** Ele já existe na person verified,  
**Rudolfo Borges Oliveira:** Exato. Já existe. Exato.  
**Lucas Souza:** né? Ele só não tá,  
**Rudolfo Borges Oliveira:** Autenticado.  
**Lucas Souza:** não tem o a verificação do das paradas.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Lucas Souza:** Ah, é, realmente não faz sentido ter essa  
**Rudolfo Borges Oliveira:** É, o que faz sentido é ter isso aqui,  
**Lucas Souza:** verificação.  
**Rudolfo Borges Oliveira:** né? Mostrar o e-mail e mostrar a opção de mudança de e-mail. Aí isso aqui faz sentido. Cheguei aqui, não é o meu e-mail,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** foi o que eu preenchi lá no forma e digitei alguma coisa errada. Eu de repente eu não não sabia que ia ter um processo de validação, coloquei e-mail qualquer, quero modificar meu e-mail. Aí faz sentido entrar nesse fluxo de mudança de e-mail que entra nessa condição aqui de baixo, né? Verificar se ele já fez o ATP em algum momento, se não, aí cai naquela tela lá que é editado e-mail. Aí acho que faz sentido.  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** Agora esse fluxo aqui não.  
   
 

### 00:18:51

   
**Lucas Souza:** Ah, então a única verificação que precisa é essa anterior que a gente falou,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Lucas Souza:** né? Se tá verificado ou se não  
**Rudolfo Borges Oliveira:** Exatamente. Se tá verificado ou não.  
**Lucas Souza:** tá.  
**Rudolfo Borges Oliveira:** Talvez essa aqui faz sentido da verificação, porque eh eu posso ter um telefone verificado e um e-mail não verificado. Então, por isso eu posso eu posso cadastrar meu e-mail e meu telefone,  
**Lucas Souza:** Kom.  
**Rudolfo Borges Oliveira:** gera dois claims lá, um account com dois claims. A gente recebe em person esse evento, cria esses contatos do tipo account lá não verificados. Então os dois ficam não verificados. Se eu saio desse fluxo e vou pro app,  
**Lucas Souza:** Угу.  
**Rudolfo Borges Oliveira:** aí eu escolho um para logar. Aí vou sei lá, vou escolher o telefone. Escolhi o telefone, aí eu logo com telefone no e o meu e-mail continua como não verificado. Entendeu? Então eu acho que faz sentido ter a validação aqui por tipo de contato para daí a gente redirecionar. Ó, tem e-mail verificado, OK? Não preciso verificar.  
   
 

### 00:19:53

   
**Rudolfo Borges Oliveira:** Tem um account aí, eu vou pro telefone. Então, o telefone verificado, já tô com todo o fluxo verificado, né? Senão, aí eu tenho que verificar um deles, né? Caso não tenha. Agora, a mudança do mudança do do contato aqui nesse ponto acho que não faz  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** sentido, porque de fato ele já vem ali do leit for, né, com com a informação preenchida. O que o que ele pode fazer é mudar essa informação aqui, né?  
**Erika Miwa Takahama:** Será que não foi por causa de benefícios mesmo? Tem isso até aí também, porque eu lembro que naquela na conversa que a gente teve com eles na segunda, eles falaram, né, que às vezes vinha sem preencher algumas informações. Eh, e aí acho que talvez eles fizeram essa regra para validar,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Erika Miwa Takahama:** mas eh não sei se a gente achar que não precisa,  
**Rudolfo Borges Oliveira:** Ть.  
**Erika Miwa Takahama:** porque realmente faz sentido, né? Vai vir todo mundo do lady deform, né? tecnicamente vai ter todo mundo preenchido isso.  
**Rudolfo Borges Oliveira:** Sim. É que o liforme tá aqui, né?  
   
 

### 00:20:50

   
**Rudolfo Borges Oliveira:** O Lforme tá aqui,  
**Erika Miwa Takahama:** É,  
**Rudolfo Borges Oliveira:** né?  
**Erika Miwa Takahama:** se a gente achar que não precisa,  
**Rudolfo Borges Oliveira:** É,  
**Erika Miwa Takahama:** eu acho que dá pra gente tirar mesmo essa validação.  
**Rudolfo Borges Oliveira:** eu acho que esse fluxo aqui não deveria existir, não,  
**Lucas Souza:** É como não acho que como tem esse corner case que o  
**Rudolfo Borges Oliveira:** Lucas.  
**Lucas Souza:** Rudolfo falou, se por um acaso a gente não conseguir incluir o telefone no escopo agora, aí eu acho que tem que ter essa validação. Agora, se a gente conseguir incluir o telefone nesse escopo que a gente tá trabalhando agora,  
**Rudolfo Borges Oliveira:** Não  
**Lucas Souza:** assumindo que vai caber aí, aí não precisa dessa validação, que a gente já vai conseguir visualizar o cliente que tá ativado, verificado, que não tá, né? já vai ter as duas opções para ele seguir, porque a gente vai conseguir, só para eu tentar entender a a organização aqui, se o ele tem o claim de telefone eh verificado e e-mail não, a conta dele de qualquer forma já tá com um verified lá.  
**Rudolfo Borges Oliveira:** deveria passar aqui,  
**Lucas Souza:** O é,  
**Rudolfo Borges Oliveira:** né?  
**Lucas Souza:** ele já já iria direto para esse fluxo de baixo,  
**Rudolfo Borges Oliveira:** Porque não é o primeiro login,  
**Lucas Souza:** né?  
   
 

### 00:22:00

   
**Rudolfo Borges Oliveira:** né? Não, usuário novo. Eu entendo assim,  
**Lucas Souza:** É.  
**Rudolfo Borges Oliveira:** se o primeiro, se é um o primeiro acesso,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** independente do claim que ele usou, se ele acessou algum algum momento, já não é mais primeiro acesso, a não ser que a gente tenha um entendimento diferente. Não,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** primeiro acesso tem que ter um primeiro acesso de cada um dos crimes ser a primeira vez com e-mail ou se a primeira vez com o telefone. Mas eu acho que não faz sentido, né?  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** Muita gente vai cair nessa regra de só usar o telefone para ser mais fácil só usar e-mail.  
**Lucas Souza:** Não é.  
**Rudolfo Borges Oliveira:** Não sei.  
**Lucas Souza:** E a gente tá meio que partindo do pressuposto que o e-mail é o que a galera mais usa, né?  
**Rudolfo Borges Oliveira:** É, então eu imagino que  
**Lucas Souza:** É,  
**Rudolfo Borges Oliveira:** sim.  
**Lucas Souza:** e esse é um pressuposto meio arriscado que a gente tá assumindo aqui,  
**Rudolfo Borges Oliveira:** É, então eu acho é  
**Lucas Souza:** mas vamos trabalhar com a ideia de ter telefone, e-mail. Acho que é melhor do que a gente  
   
 

### 00:22:51

   
**Rudolfo Borges Oliveira:** melhor assumir alguma coisa, né?  
**Lucas Souza:** eh prefiro trabalhar nessa segurança. necessário, a gente sinaliza pra turma que vai ter um tempinho a mais de desenvolvimento, mas só que a gente entrega o negócio já com pacote  
**Rudolfo Borges Oliveira:** Então vamos voltar aqui. Então a gente aqui primeiro acesso validou se existe algum tipo de eh contato do tipo account  
**Lucas Souza:** completo.  
**Rudolfo Borges Oliveira:** verified. Se tiver vem pra tela de login, independente do tipo account que ele tiver.  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** Se não tiver um tipo account eh verificado, aí entra aqui. Aí essa regra aqui para mim é importante que aqui eu consigo identificar se ele já passou pro meu TP, se aquele e-mail que eu tô que usário tá informando está como verificado.  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** Eu acho que não faz sentido mostrar essa tela de verificação para ela, para ele, a não ser que a gente tenha um e-mail diferente. Gente,  
**Lucas Souza:** Não consigo imaginar esse cenário acontecendo. Ele passar no lead de um produto de benefícios e depois passar por aqui com outro e-mail.  
**Rudolfo Borges Oliveira:** É, faz.  
**Lucas Souza:** Vocês conseguem imaginar esse cenário?  
**Rudolfo Borges Oliveira:** É porque essa regra aqui já garante muita coisa, né? se ele tem uma claim diferente não verificada.  
   
 

### 00:24:25

   
**Rudolfo Borges Oliveira:** Eu informei um e-mail a não verifiquei, entrei nesse fluxo, cheguei aqui de forma feiu o o endereço B também não verificado. Então eu passo nessa regra de não verificado como passando como o meu primeiro acesso aqui. Eu vou entrar e vou ter um e-mail diferente do que tá lá no no account. Aliás, não vou ter vou ter o o eu vou ter o mesmo e-mail lá.  
**Andre Da Silva Cardoso:** Ja.  
**Rudolfo Borges Oliveira:** É, vejo também essa essa possibilidade  
**Lucas Souza:** É, a gente vai identificar o que é a mesma pessoa pelo CPF, né?  
**Rudolfo Borges Oliveira:** pelo CPF.  
**Lucas Souza:** Pelo CPF e pelo person  
**Rudolfo Borges Oliveira:** Isso, pelo exatamente. Eh,  
**Lucas Souza:** ID.  
**Rudolfo Borges Oliveira:** eu até coloquei aqui, coloquei ali lá no no confluence, mas esse início aqui a gente pega a LOA.  
**Lucas Souza:** Так.  
**Rudolfo Borges Oliveira:** A loa, a gente pega um personage, que é o início da LOA da Lap, desculpa, da Lap é personage ID assets, é o que vai dar origem a lap. Então,  
**Lucas Souza:** Mhm.  
**Rudolfo Borges Oliveira:** sai do Lid já com person e assets e eu ganho a lap. Então aqui a gente pega LAAP, consulta person para obter o CPF e do CPF a gente tem que bater lá no authentication para para verificar se ele já tem ou não verificado.  
   
 

### 00:25:48

   
**Rudolfo Borges Oliveira:** Então CPF que seria a chave aqui para para conectar as coisas.  
**Lucas Souza:** O, acho que vale a gente deixar mapeado o que que a gente tá puxando da tá recebendo da Lap também, porque eh é escrever mesmo, né? Colocar lá na documentação bonitinha o que que a gente tá considerando em cada um deles para não gerar dúvida depois. Mas assim, como o CPF vai ser o mesmo, eu entendo que esse cenário é quase não vai existir,  
**Rudolfo Borges Oliveira:** não vai existir, né?  
**Lucas Souza:** não vai existir.  
**Andre Da Silva Cardoso:** A gente recebe a lap inteira,  
**Rudolfo Borges Oliveira:** Sim,  
**Andre Da Silva Cardoso:** não? O o usuário chega com a lap junta, não? Ou a gente não tem acesso à lap inteira? perguntando mesmo.  
**Rudolfo Borges Oliveira:** temos temos acesso a tudo,  
**Andre Da Silva Cardoso:** M.  
**Rudolfo Borges Oliveira:** mas acho que quando ele passa pelo leador, né, ele tem a primeira etapa é o authentication, então é o person e e o assets, né? Acho que só tem dado de persons,  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** né? Eh, aqui não sei se essa proposta, essa proposta também deve ficar na lap, eu não tenho certeza, mas basicamente seria person e assets ali na na lapicialmente  
   
 

### 00:26:59

   
**Andre Da Silva Cardoso:** Quais acids? ou só é o nome da genérico que a gente  
**Lucas Souza:** M.  
**Rudolfo Borges Oliveira:** o Aet, né, que é o o carro que ele tá colocando ali como garantia ali no no no Ritform. Então aqui a gente já tem ali o person ID e o asset ID. A Sinh. Bom,  
**Lucas Souza:** Угу.  
**Rudolfo Borges Oliveira:** então aqui a gente entra no fluxo de e-mail. Então no caso onde ele já tem o e-mail preenchido, se ele não reconhece esse e-mail, tem a opção de mudar o e-mail aqui e aí cai no fluxo, esse fluxo aqui, né? Verifica se ele já fez ATP em algum momento. Com ATP a gente não tem a opção de alteração. Sem ATP a gente a gente entra aqui nesse fluxo de emissão de edição de de telefone. Aí aqui a gente tem o deil, perdão.  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** Aqui a gente tem que bater em em authentication para poder mudar a claim. Então se eu tenho uma claim A, eu aqui eu quero mudar para B, então tenho que bater lá e alterar essa claim. E aí automaticamente muda também person que a gente consome evento lá de de autentication.  
   
 

### 00:28:07

   
**Rudolfo Borges Oliveira:** Então acho que esse fluxo aqui tá bem fechadinho para mim. Não sei se vocês concordam, não sei se vocês tem alguma dúvida.  
**Lucas Souza:** Угу.  
**Rudolfo Borges Oliveira:** Eu acho que o ponto que vale discutir agora é sobre esse sim aqui,  
**Lucas Souza:** Траколь.  
**Andre Da Silva Cardoso:** Угуm.  
**Rudolfo Borges Oliveira:** né? Eu mudei, quero mudar meu e-mail, já tem o TP. Aí hoje a gente fala account cobre,  
**Lucas Souza:** Recovery.  
**Rudolfo Borges Oliveira:** né?  
**Lucas Souza:** Ach recovery.  
**Rudolfo Borges Oliveira:** Agora,  
**Lucas Souza:** Mhm.  
**Rudolfo Borges Oliveira:** o aco de recover eh tem um uma situação onde se ele não passa pela validação, se ele não é aprovado na na validação de biometria, na verdade, se ele não é aprovado no crivo, né? nem necessariamente na biometria. Acho que deve ter outros parâmetros, eu não conheço todos,  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** mas se ele não passa pelo crivo, ele cai numa numa mesa que demora até 11 dias para poder fazer essa validação. É uma mesa eh é processo manual. E aí eu fico pensando se faria sentido pro usuário nesse momento. Mas acho que esse esse essa tela já faz isso, né?  
   
 

### 00:29:08

   
**Rudolfo Borges Oliveira:** Pelo que eu entendi, essa tela já remete o cara ali pro pro Só que ele remete pro app, né? hoje acho que ele manda o usuário pro acho que acho que ir direto pro para counto.  
**David Alves Pereira:** Só que eu acho que eles resolvem na hora, sabe? Tipo, você fala com um atendente, né? Aí para tocar o e-mail.  
**Andre Da Silva Cardoso:** Não, eu acho quando fica Greyzone, David,  
**David Alves Pereira:** Não, não,  
**Andre Da Silva Cardoso:** quando vai para Greyzone Ah,  
**David Alves Pereira:** no app mesmo eu digo porque é porque o Rodo falou que tipo são 11 dias para poder  
**Andre Da Silva Cardoso:** tá.  
**David Alves Pereira:** resolver, né? Quando eu cheguei em e o motor não responde no app. é um pouquinho diferente, que eu acho que eu já tive que trocar meu e-mail da Creditas no app e, tipo assim, o meu atendimento foi na hora assim,  
**Andre Da Silva Cardoso:** Угуm.  
**David Alves Pereira:** eu entrei em contato, aí informei meus dados lá e tudo que eu precisava de trocar o e-mail, né? Eles fizeram algumas confirmações e logo depois trocaram assim meu e-mail foi bem real time, como se dizia assim.  
**Rudolfo Borges Oliveira:** Mas foi atendimento humano  
**David Alves Pereira:** Foi.  
   
 

### 00:30:06

   
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** mesmo.  
**Lucas Souza:** Mas tu no tu seguiu o fluxo de de account cover e fez biometria,  
**David Alves Pereira:** tá um chatzinho. Não,  
**Lucas Souza:** esses negócios?  
**David Alves Pereira:** não,  
**Lucas Souza:** É que agora mudou,  
**David Alves Pereira:** eu é,  
**Lucas Souza:** né?  
**Rudolfo Borges Oliveira:** É agora.  
**Lucas Souza:** Agora tem fluxo de account cover de auto servviço.  
**David Alves Pereira:** entendi.  
**Lucas Souza:** Aí quando esse cara não é aprovado na na no account cover ali ou na biometria que ele fez ou alguma coisa do crio,  
**David Alves Pereira:** Uhum.  
**Lucas Souza:** ele fica, se eu não me engano, bloqueado e cai numa mesa. Aí essa mesa demora 11 dias em média para  
**David Alves Pereira:** Ah, entendi.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Lucas Souza:** responder.  
**David Alves Pereira:** Beleza. Então, porque agora é automático, né?  
**Rudolfo Borges Oliveira:** É, exatamente.  
**Lucas Souza:** Uhum.  
**Erika Miwa Takahama:** Eh,  
**Rudolfo Borges Oliveira:** É o mesmo fluxo.  
**Erika Miwa Takahama:** só um pouco. Eh,  
**Rudolfo Borges Oliveira:** Fif,  
**Erika Miwa Takahama:** eu ia mudar um pouco de assunto. Só você quer terminar aí?  
**Rudolfo Borges Oliveira:** não acho que ah a acho que seria redacionar pro recover aqui. Faz sentido exibir a  
   
 

### 00:30:53

   
**Lucas Souza:** É, eu entendi aver porque a gente tá falando de começar esses ter sem nenhuma atuação  
**Rudolfo Borges Oliveira:** tela?  
**Lucas Souza:** de backoffice, de atendimento nem nada. Então, vamos assumir que auncovery vai funcionar, a pessoa vai ser aprovada em biometria e aí quando a gente começar a trazer atendimento pra esteira,  
**Andre Da Silva Cardoso:** M.  
**Lucas Souza:** a gente começa a pensar em outras opções para essa essa jornada. se o cara quer se autosservou ou quer ser atendido por alguém, sei lá, dá para pensar nisso no futuro.  
**Erika Miwa Takahama:** Eh, eu ia perguntar se usando o account recover, teria como o usuário retornar automaticamente para esse fluxo aqui depois de finalizar o processo lá ou ele Não teria como, ele teria que voltar para, sei lá, para, não sei,  
**Rudolfo Borges Oliveira:** Hoje não,  
**Erika Miwa Takahama:** não sei onde ele volta,  
**Rudolfo Borges Oliveira:** hoje a gente não tem essa opção. Так.  
**Erika Miwa Takahama:** tá? Então ele teria que tentar de novo, tentar volar de novo.  
**Lucas Souza:** Ele na verdade ele ele cai logado,  
**Erika Miwa Takahama:** M.  
**Lucas Souza:** não cai não cai numa área logada depois do account cover não.  
**Rudolfo Borges Oliveira:** Não, account recovery, ele tem um callback que redireciona para onde direciona pro início do fluxo que você determina ali no  
**David Alves Pereira:** Так.  
   
 

### 00:32:13

   
**Rudolfo Borges Oliveira:** callback. É uma forma de você startar de volta o ponto que te chamou, sabe? Aí, só que eu acho que não não sei se a gente teria essa opção de voltar exatamente pro ponto que voltaria para cá. Acho que teria que voltar na verdade para cá, né? É onde ele recebe ali o onde ele inicia de volta o próxo.  
**Lucas Souza:** É, acho que era aí.  
**Rudolfo Borges Oliveira:** É exato.  
**Lucas Souza:** Aí.  
**Rudolfo Borges Oliveira:** Tem que voltar para cá. É,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** acho que talvez adaptando ali o account de cover, daria para retornar para cá. Daria sim. Porque eu não sei se teria como passar um parâmetro para identificar se é o a tela de ATP de e-mail ou tela de ATP de telefone, né? Mas acho que dá pra gente customizar ali o account cover e fazer essa alteração, né? Tem complexo, não, mas ok. A gente voltaria para cá.  
**Andre Da Silva Cardoso:** Tá.  
**Lucas Souza:** É, senão a gente tá só perdendo o cara mesmo, né? A gente a gente recupera a conta dele,  
**Rudolfo Borges Oliveira:** Sim.  
**Lucas Souza:** mas fala: "Tá aí sua conta,  
   
 

### 00:33:15

   
**Erika Miwa Takahama:** Adeus.  
**Rudolfo Borges Oliveira:** É,  
**Lucas Souza:** valeu."  
**David Alves Pereira:** Fiquei numa dúvida aqui agora.  
**Rudolfo Borges Oliveira:** é.  
**David Alves Pereira:** Eh, a gente vai direcionar quando tá aí no telefone e no e-mail também tem essa opção de direcionar o pacout recovery.  
**Rudolfo Borges Oliveira:** Os dois.  
**David Alves Pereira:** Os dois têm, tá?  
**Lucas Souza:** Mhm.  
**Andre Da Silva Cardoso:** Só no comentário.  
**David Alves Pereira:** Aí ele foi fez a primeira autenticação e-mail, aí ele chegou na segunda e precisa de alterar o telefone, né, no account recover, vamos se vamos supor,  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** mas por algum acaso ele altera o e-mail.  
**Rudolfo Borges Oliveira:** Č.  
**David Alves Pereira:** Como é que a gente vai ficar sabendo?  
**Lucas Souza:** Não entendi a sua dúvida.  
**David Alves Pereira:** Eh, eu tô pensando assim como um usuário, né?  
**Lucas Souza:** Uhum.  
**David Alves Pereira:** Eh, beleza, você se autenticou por e-mail e agora você tem que colocar o telefone aí. Você viu que não é o seu telefone e você quer alterar o o telefone, mas por algum remoto motivo,  
**Lucas Souza:** Угуm.  
**David Alves Pereira:** quando ele tá lá dentro do recovery, em vez dele mudar o telefone, ele muda o e-mail, por exemplo.  
**Andre Da Silva Cardoso:** Pode no account de recover só vai dar a opção específica de mudar o e-mail ou mudar o telefone.  
   
 

### 00:34:20

   
**Rudolfo Borges Oliveira:** Ele pode a gente e e o account cob mostra exatamente essa tela aqui, né,  
**Andre Da Silva Cardoso:** Hum.  
**David Alves Pereira:** Pode.  
**Rudolfo Borges Oliveira:** que ele bate no authentication e lista todos os cim do usuário. Que que a gente teria que fazer? chamar o account cover num ponto específico. A gente tem essa primeira tela onde seleciona o clim e aí a partir daqui a gente vai para uma segunda tela onde ele preenche o e-mail, um novo e-mail ou um novo telefone. Ter que chamar essa tela para que ele possa preencher um novo e-mail ou um novo  
**David Alves Pereira:** Hum,  
**Rudolfo Borges Oliveira:** telefone.  
**David Alves Pereira:** entendi.  
**Rudolfo Borges Oliveira:** Aí dá certo. Só não poderia chamar o início do account.  
**David Alves Pereira:** Beleza.  
**Rudolfo Borges Oliveira:** Poderia chamar ali já o processo depois da seleção do do clim.  
**David Alves Pereira:** Uhum.  
**Erika Miwa Takahama:** no final do fluxo do account recover,  
**David Alves Pereira:** Tá.  
**Erika Miwa Takahama:** quando a gente tá falando em retornar, será que não faz sentido ele retornar para essa tela de login, não é verdade? Porque seria como se ele tivesse saído o fluxo e tá retornando, né? Ao invés de ser o ou o código do e-mail ou o código do celular,  
   
 

### 00:35:13

   
**Rudolfo Borges Oliveira:** Eu  
**Erika Miwa Takahama:** a gente envia pro login aqui e ele seleciona qual que quer validar primeiro. Ja.  
**Rudolfo Borges Oliveira:** acho que não, porque a gente pode cair aqui na situação do a pode ter um account cover aqui na validação do e-mail e aí ele teria que passar pelo processo de validação de de telefone na sequência, né? Eu acho que a gente teria que voltar para cá. Ele faz a validação do e-mail e aí ele segue com fluxo para validar o telefone.  
**Lucas Souza:** Eu  
**Rudolfo Borges Oliveira:** M.  
**Lucas Souza:** tenho dúvida se ele tem que realizar as duas validações aí, a validação dos dois clients. Eu acho que é importante ter as duas opções, mas será que é ele precisa realizar as duas validações na tipo em sequência?  
**Rudolfo Borges Oliveira:** É, se a gente for olhar pro flu de de benefício, sim,  
**Andre Da Silva Cardoso:** S.  
**Rudolfo Borges Oliveira:** ele precisa ter um contato do tipo personal e verified para telefone e  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** para e-mail. Então, eu acredito que sim  
**Lucas Souza:** Tá,  
**Rudolfo Borges Oliveira:** também.  
**Lucas Souza:** eu vou levantar esse essa dúvida no papo de amanhã com alto para pra gente ter certeza, porque eu tô pensando se o pensando no cenário de account recovery aqui, por mais que a gente consiga voltar pra jornada, a gente encontre um caminho para voltar pra jornada.  
   
 

### 00:36:39

   
**Lucas Souza:** ele voltar e precisar fazer o OTP do telefone já aí vai ficar ainda mais com com mais ficção ainda na na experiência dele. Então, se a gente puder escolher um um clin ou outro para ser autenticado nesse momento, eh, ficaria melhor e aí deixaria como parametrizável essa essa experiência, né? É tipo, ó, para benefício precisa dos dois, beleza? Benefício parametriza para usar um em sequência do outro. Ah, mas alto só precisa de um.  
**Rudolfo Borges Oliveira:** Uhum.  
**Lucas Souza:** Aí eles podem escolher essa essa regra.  
**Rudolfo Borges Oliveira:** É, é, eu concordo com você. E se a gente for nessa linha aí, honestamente, acho que não faz sentido ter essas telas aqui. Se a gente for seguir essa linha que tá comentando, acho que o usuário preencheu ali de forma, colocou um telefone e colocou um e-mail, gerou a já tá gerando o account, já cria o account com os clientes que ele preencheu lá, ele cai aqui, tá de login.  
**Lucas Souza:** Да.  
**Rudolfo Borges Oliveira:** Putz, preenchi um telefone válido, não era esse. Eu preenchi porque achei que não mudaria nada e e agora eu quero mudar aí. Account recover. Account recover volta para cá.  
   
 

### 00:37:54

   
**Rudolfo Borges Oliveira:** E aqui ele selecionou um que ele vai logar. E o login funciona semelhante ao que a gente já tem hoje, né? Que aí o login sim vem aqui, seleciona,  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** vai, manda o ATP, valida OTP, segue em frente. É que isso aqui se conecta com isso, né? No final você seleciona aqui e ele chama um fluxo, um desses dois fluxos, né? Que é o que você tá falando, eu seleciono um dos dois, só que eu teria que ter essa tela no início e ela não seria opcional, ela seria obrigatória, né? Eu teria estaria passando sempre por aqui. Seleciono qual quero autenticar e e autentico. Agora, se eu quero garantir que a informação que o usuário preencheu lá no no leit de fato é da do usuário mesmo, né? Se eu tenho que ter certeza que aquele telefone, aquele e-mail de fato pertence ao usuário, aí sim,  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** aí faz sentido passar pelos dois fluxos e ter essas telas, sabe? Acho que esse é um ponto que realmente vale discutir, porque daí eu acho que já não é authentication. Acho que já não é authentication.  
   
 

### 00:38:52

   
**David Alves Pereira:** É louquinho,  
**Rudolfo Borges Oliveira:** É, aí já não é mais login.  
**David Alves Pereira:** né?  
**Rudolfo Borges Oliveira:** Aí a gente tá garantindo a velocidade dos dados que foram informado ali no Lform.  
**David Alves Pereira:** Sim. É, essa sugestão de já começar com aquela tela ali sempre, ela vai ficar bem mais simples de fazer, eu acho, porque a gente já vai ter, né, o telefone ali e o e-mail do cliente. Então, vai aparecer, ele vai escolher o que ele quer selecionar, ele vai fazer o OTP e depois vai marcar ali como verified, né? Mas assim, teoricamente,  
**Rudolfo Borges Oliveira:** Isso,  
**David Alves Pereira:** sempre que ele vai fazer o login, ele tem que escolher um dos dois e mandar, né? Isso não muda teoricamente.  
**Rudolfo Borges Oliveira:** isso.  
**David Alves Pereira:** Eh, então, tipo assim, eu não não tô vendo o sentido de ter aquela aquela segunda opção ali, né? É, é mais para quando não tem os dados, né, de de account.  
**Rudolfo Borges Oliveira:** Na verdade, os dados de sempre vão existir, né? É para quando ele não tem dados verificados,  
**David Alves Pereira:** É, é porque assim,  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** eu entendi. Eh, mas porque tipo assim, ó, qual que é a diferença do primeiro fluxo pro segundo?  
   
 

### 00:40:12

   
**David Alves Pereira:** Tipo, do que ele já acessou uma vez e do que ele não acessou?  
**Rudolfo Borges Oliveira:** que ele já tem um account verificado, um contato tipo account  
**David Alves Pereira:** Tá,  
**Rudolfo Borges Oliveira:** verificado.  
**David Alves Pereira:** mas assim, ele vai clicar aí no e-mail e ele vai receber um SMS ou um e-mail, um código, vai preencher igualzinho ele faz na segunda vez.  
**Rudolfo Borges Oliveira:** Volta para cá. Isso. Volta para cá.  
**David Alves Pereira:** Então, tipo assim,  
**Rudolfo Borges Oliveira:** Cliquei aqui em chamo isso  
**David Alves Pereira:** eh, até teoricamente não tem tanta diferença assim,  
**Rudolfo Borges Oliveira:** aqui.  
**David Alves Pereira:** né?  
**Rudolfo Borges Oliveira:** Do ponto de vista de autenticação. Não. Agora do ponto de vista de validação de dados.  
**David Alves Pereira:** Aham,  
**Rudolfo Borges Oliveira:** Sim.  
**David Alves Pereira:** entendi.  
**Rudolfo Borges Oliveira:** E aí acho que é um ponto que vale, acho que vale até eh conversar com você vai puxar essa ponta ali,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** se se realmente faz sentido validar os dois,  
**David Alves Pereira:** Entendi.  
**Rudolfo Borges Oliveira:** é se a gente tá de fato garantindo a autenticidade dos dados ou se a gente tá só fazendo autenticação, sabe?  
**Andre Da Silva Cardoso:** Fico curioso também com uma situação do a gente chegando nessa tela depois do se o cara nunca acessou, ele tá chegando aí logo depois de preencher o leador.  
   
 

### 00:41:15

   
**Andre Da Silva Cardoso:** Ele manda receber código por e-mail com vários asterísticos e telefone com vários asterísticos. Ele não necessariamente vai ter certeza se ele preencheu errado. Ele, caraca, será que eu preenchi errado? De repente ele manda, clica ali, vou mandar pro e-mail, não chega. Putz, será que eu preenchi errado ou ou o número ou o e-mail,  
**Rudolfo Borges Oliveira:** de um erro,  
**Andre Da Silva Cardoso:** né?  
**Rudolfo Borges Oliveira:** né?  
**Andre Da Silva Cardoso:** É só comentando isso pra gente pensar nesse buraco aí de possibilidades. Se um cara fez o escrever, eu tô falando isso que meu e-mail pessoal é escroto para caramba, então eu erro às vezes. Então, eh, o cara pode ter escrito errado, mas ele não vai ter certeza absoluta. Só comentando mesmo, só pensando nessa possibilidade. Acho que deve ser bem pequena,  
**David Alves Pereira:** Uhum.  
**Andre Da Silva Cardoso:** mas não custa imaginar que ela existe.  
**David Alves Pereira:** Eh, eu tava pensando aqui porque, tipo assim, a gente meio que se baseou na experiência de benefícios, né? Mas é porque benefícios tem os casos onde não tem conta, vamos se dizer assim, né? Não tem. Eu acho que é por isso que existe essas duas etapas, entendeu?  
   
 

### 00:42:16

   
**David Alves Pereira:** Eh, tanto aquela primeira tela ali, né, de dele escolher o SMS e o e-mail, quanto essas duas aí para fazer a verificação, porque aí ele tem a opção de digitar o que ele quer, né, e o e-mail que ele vai cadastrar, certo? Mas tipo, do ponto de vista de auto equity,  
**Rudolfo Borges Oliveira:** Sim.  
**David Alves Pereira:** eu não tô vendo o sentido a gente ter essa variação.  
**Rudolfo Borges Oliveira:** Eu acho que faz sentido se porque também se a gente seguir  
**Lucas Souza:** M.  
**Rudolfo Borges Oliveira:** aqui só com a validação de só com log com usando um dos claims, a gente teria na base um outro claim,  
**David Alves Pereira:** Mhm.  
**Rudolfo Borges Oliveira:** uma outra informação que não necessariamente é daquele usuário, sabe? Não vai tá, vai tá como no verified, mas a gente teria uma informação suja ali.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** Então vamos supor lá na frente o a gente precisa fazer a recuperação, precisa compartilhar esses dados com recupera,  
**David Alves Pereira:** Tá.  
**Rudolfo Borges Oliveira:** precisa fazer um um sei lá, um acordo.  
**Lucas Souza:** Угуm.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** A gente não tem um contato verificado desse cliente para garantir ali essa comunicação. Então eu acho que para mim esse é o ponto, sabe?  
**David Alves Pereira:** Uhum.  
   
 

### 00:43:19

   
**David Alves Pereira:** Eu  
**Rudolfo Borges Oliveira:** A gente tá, a gente tem os dois fluxos porque a gente tá querendo garantir a veridade dos dados ou são,  
**David Alves Pereira:** entendi.  
**Rudolfo Borges Oliveira:** a gente só quer garantir a autenticação?  
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** Independente,  
**David Alves Pereira:** se a gente  
**Rudolfo Borges Oliveira:** eu acho que não atrasam,  
**David Alves Pereira:** quiser.  
**Rudolfo Borges Oliveira:** não muda muito escopo, porque implementar essas telas aqui é independente de se o fluxo começa aqui ou se tem essa possibilidade de pular,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** a gente vai ter que implementar do mesmo jeito, porque daqui a gente viria para cá, né? Daqui a gente viria para cá. Então acho que não muda, a gente vai ter que implementar da mesma forma. É só entender qual vai ser o a sequência ali dos passos.  
**David Alves Pereira:** É, as telas vão ser implementadas de qualquer jeito, né? Então não vai fazer tanta diferença mesmo.  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** Vai ser só mais fluxo de tela dentro da aplicação mesmo, tipo assim, regra dentro da tela, vamos se dizer assim, né?  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** Talvez a gente pode pensar num jeito menos oneroso de fazer isso e não fazer tipo lá no app, sei lá, só pegar uma resposta do BFF de acordo com o que vim, a gente vai para um fluxo diferente,  
   
 

### 00:44:06

   
**Rudolfo Borges Oliveira:** Eu  
**David Alves Pereira:** né? Mas pensando, sei é, mas assim, de qualquer jeito, a gente tem que fazer as telas, né? Essa decisão aí não necessariamente precisa de ser tomada agora.  
**Rudolfo Borges Oliveira:** acho que eu seguiria o fluxo aqui do, honestamente, acho que eu seguiria o fluxo de benefício,  
**David Alves Pereira:** de fazer os dois.  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** só passando pelos dois Acho que vai gerar menos atrito.  
**David Alves Pereira:** Uhum. Beleza.  
**Rudolfo Borges Oliveira:** A gente tem um prazo curto até a gente conseguir sair do outro lado com relação a essa definição aqui. Acho fevereiro,  
**David Alves Pereira:** Uhum. Beleza.  
**Rudolfo Borges Oliveira:** acho que 6 de abril.  
**David Alves Pereira:** Acho que dá para seguir assim. Eh, aí um segundo ponto que eu tenho de dúvida em relação a esse fluxo e a gente direcionar para count recovery também. Eh, o cliente ele pode acessar o account recovery quantas vezes ele  
**Lucas Souza:** Acho  
**David Alves Pereira:** quiser,  
**Rudolfo Borges Oliveira:** Não, a gente tem uma regra,  
**David Alves Pereira:** tá?  
**Rudolfo Borges Oliveira:** acho que são quatro tentativas.  
**Lucas Souza:** quatro vezes,  
**Rudolfo Borges Oliveira:** Isso, quatro tentativas.  
**Lucas Souza:** né?  
**David Alves Pereira:** Ah, são quatro.  
   
 

### 00:45:10

   
**David Alves Pereira:** Beleza.  
**Rudolfo Borges Oliveira:** Exato.  
**David Alves Pereira:** Não,  
**Rudolfo Borges Oliveira:** Se ele passou pelo pela biometria quatro vezes,  
**David Alves Pereira:** menos mal.  
**Rudolfo Borges Oliveira:** se não teve sucesso,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** aí ele é bloqueado. Acho que depois de um  
**David Alves Pereira:** Não, eu pensei tipo no no sentido assim, é,  
**Rudolfo Borges Oliveira:** mês.  
**David Alves Pereira:** ele foi lá e é a primeira vez que ele tá logando e ele vai ter que autenticar o e-mail e o telefone,  
**Lucas Souza:** Угуm.  
**David Alves Pereira:** né, que a gente vai seguir por esse fluxo. E aí ele veio a primeira vez e o e-mail não é dele. Aí ele vai fazer a recuperação. Aí como a gente vai direcionar direto pra recuperação de e-mail, ele não vai saber que o telefone dele tá errado ainda. Aí ele vai fazer a recuperação de e-mail. Quando ele chegar no telefone aí tiver errado também, ele vai ter que fazer de novo. É  
**Lucas Souza:** Então, eu tô eh eu tô um pouco em dúvida.  
**David Alves Pereira:** difícil.  
**Lucas Souza:** A gente vai chamar o account cover quando ele não tiver logado nenhuma  
**Rudolfo Borges Oliveira:** Não,  
**Lucas Souza:** vez?  
**Rudolfo Borges Oliveira:** é só quando ele tem é esse fluxo aqui, ó.  
   
 

### 00:45:57

   
**Rudolfo Borges Oliveira:** É só na no c.  
**Lucas Souza:** É só quando ele já logou uma vez pelo menos,  
**David Alves Pereira:** Ah, tá,  
**Rudolfo Borges Oliveira:** Isso é só quando já tem um TP.  
**David Alves Pereira:** entendi.  
**Andre Da Silva Cardoso:** Tá.  
**Lucas Souza:** né?  
**Rudolfo Borges Oliveira:** Se  
**Andre Da Silva Cardoso:** Então eu tinha eu tinha entendido mais ou menos o que o David tinha ter entendido.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** ele  
**Andre Da Silva Cardoso:** Eu acho que eu tinha entendido que depois do leador a gente entraria nessa tela para validar os dados tanto de e-mail quanto de de senha.  
**David Alves Pereira:** Sim, eu também. Mas é verdade, quando não tá validado,  
**Lucas Souza:** Угуm.  
**David Alves Pereira:** ele só vai voltar pra tela de cadastro e colocar um e-mail novo, né? Ah, então beleza.  
**Rudolfo Borges Oliveira:** exatamente.  
**David Alves Pereira:** Esquece o que eu falei.  
**Rudolfo Borges Oliveira:** Ficar mais barato,  
**David Alves Pereira:** Beleza.  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** Aham. Sim.  
**Rudolfo Borges Oliveira:** pensando ali que o account cover tem biometria,  
**David Alves Pereira:** É, tem bimetria,  
**Rudolfo Borges Oliveira:** tem custo,  
**David Alves Pereira:** cara.  
**Rudolfo Borges Oliveira:** etc e tal. Então a gente fica ele entra por aqui,  
**David Alves Pereira:** Uhum.  
   
 

### 00:46:30

   
**Rudolfo Borges Oliveira:** aqui ele já volta para o TP.  
**David Alves Pereira:** Tá.  
**Rudolfo Borges Oliveira:** Ele só entra aqui se ele tiver aquele e-mail ali com verificação, né?  
**David Alves Pereira:** Se tiver um verified aí entra aí,  
**Rudolfo Borges Oliveira:** E aí a mesma coisa,  
**David Alves Pereira:** né, nesse fluxo.  
**Rudolfo Borges Oliveira:** mesma coisa pro telefone.  
**David Alves Pereira:** Beleza.  
**Rudolfo Borges Oliveira:** Então eu posso alterar de repente eu posso alterar o e-mail e ter um telefone verifi existir essa possibilidade, mas a verificação é por claim.  
**David Alves Pereira:** Aí assim, ah, entendi. É por clim. Beleza. Perguntar. Então, tipo,  
**Rudolfo Borges Oliveira:** Eu  
**David Alves Pereira:** se ele fez o e-mail, o e-mail não tinha verified, ele foi lá, adicionou, beleza? E quando ele chegou no telefone, o telefone tinha, aí ele vai cheg fluxo do recupero, mas vai ser só o telefone, né? Do recupero não, do account recovery. Beleza.  
**Rudolfo Borges Oliveira:** acho que essa situação não vai acontecer porque a gente já tinha definido que aqui se ele tiver um  
**David Alves Pereira:** É qualquer um, né?  
**Rudolfo Borges Oliveira:** verificado,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** a gente entra aqui no flu autenticação, então não iria acontecer,  
   
 

### 00:47:15

   
**David Alves Pereira:** É verdade.  
**Rudolfo Borges Oliveira:** mas é por validação aqui,  
**David Alves Pereira:** Bom.  
**Rudolfo Borges Oliveira:** é por por CL também.  
**David Alves Pereira:** Uhum. Tá. Então, basicamente, uma a gente vai fazer para qualquer um e as outras duas mais vai ser por clan,  
**Rudolfo Borges Oliveira:** Eu  
**Andre Da Silva Cardoso:** Так.  
**David Alves Pereira:** né? Tipo por telefone, por e-mail, tá?  
**Rudolfo Borges Oliveira:** acho que eu seguiria o fluxo que tá aqui. Acho que não cabe mais discutir.  
**David Alves Pereira:** Beleza.  
**Rudolfo Borges Oliveira:** Acho que já já tá tem prazos aí.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** Mas que se que tá aqui  
**David Alves Pereira:** Tá.  
**Andre Da Silva Cardoso:** Vai lembrar que também na hora da implementação, quando a gente tiver desenvolvendo a implementação ou testando, a gente pode pensar na hora numa parada, caraca, a gente não pensou nisso. Eu acho que também a gente gastar muito, muito, cara, só um comentário para vocês que eu acho isso muito maneiro. Eh, eu gosto de programar jogo, nunca terminei nenhum, mas eu gosto de programar jogo. Tem uma galera quando faz game jam,  
**Rudolfo Borges Oliveira:** M.  
**Andre Da Silva Cardoso:** eles falam muito sobre não gasta tempo discutindo o que que você não vai fazer, não gasta tempo.  
   
 

### 00:48:06

   
**Andre Da Silva Cardoso:** Sabe por quê? Porque de repente você começa a implementar, chega lá na frente, essa pergunta é completamente i\*\*\*\*\*. Porque a galera às vezes fala assim:  
**Rudolfo Borges Oliveira:** Verdade.  
**Andre Da Silva Cardoso:** "E se a gente botar o boneco para trocar de arma quando ele tiver no ar?" Aí a galera começa a desenvolver o jogo, chega lá na frente, essa pergunta nem cabe mais. Então, na lista de opções,  
**David Alves Pereira:** Угуm.  
**Andre Da Silva Cardoso:** cara, você joga pro lado direto. Então, às vezes vai deixando essa as discussões que não são fundamentais, um pouco mais paraa frente, porque a gente chega lá na frente, essa pergunta nem se encaixa mais. A gente não fica aqui gastando muito tempo elocubrando coisa que não vai não vai tocar a gente de forma praticamente nenhuma.  
**David Alves Pereira:** Sì.  
**Rudolfo Borges Oliveira:** Perfeito. Bom, acho que umas dúvidas aqui sobre o fluxo, aí eu comecei a escrever aqui, mas eu acho que aí vale, já tem mudanças aqui que eu tinha começado hoje, mas eu comecei a identificar aqui as atividades e entender o que cada uma faz, né, as regras que estão dentro de cada um. E acho que aí agora vale, eu vou continuar aqui com essa com esse preenchimento e já vou levar lá pro gira, que aí daí a gente já tem tudo que a gente precisa para para seguir com o desenvolvimento.  
   
 

### 00:49:08

   
**Andre Da Silva Cardoso:** Boa.  
**Rudolfo Borges Oliveira:** Acho que não existe mais necessidade de finamento ali,  
**Andre Da Silva Cardoso:** Maravil.  
**Rudolfo Borges Oliveira:** a não ser que venha alguma alguma coisa nova ali. Acho que o Lucas tinha comentado de trazer alguma coisa para cá também, Lucas. Não lembro agora.  
**Lucas Souza:** Ah, não. Como eu ia, eu tinha falado da gente mapear o que que a gente tá recebendo da LAP,  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Lucas Souza:** mas vocês falaram que recebe tudo, então não tem se é tudo é tudo.  
**Rudolfo Borges Oliveira:** Beleza.  
**Lucas Souza:** Depois eu tenho que entender um pouquinho melhor esse fluxo, o que que é, que que vem da Lap, o que que tem em cada coisa pr pra gente ter para eu principalmente ter mais clareza de como a gente tá se conversando com os outros  
**Rudolfo Borges Oliveira:** É,  
**Lucas Souza:** componentes.  
**Rudolfo Borges Oliveira:** eu acho que vale também eh faz eh criar um diagrama de sequência para cada um dos  
**David Alves Pereira:** Угу.  
**Rudolfo Borges Oliveira:** fluxos, sabe? Ah, esse esse essa situação onde já tá autenticada,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** a situação onde não tá autenticada, aí aqui ficou meio genérico. Eu vou fazer isso também. Vou criar um para cada um dos looks aqui que a gente tem essa.  
   
 

### 00:50:03

   
**Rudolfo Borges Oliveira:** E aí vou remover essas tus aqui porque acho que não faz mais sentido.  
**Lucas Souza:** Uhum. Acho só deixar o link do Figma já.  
**David Alves Pereira:** Sim.  
**Rudolfo Borges Oliveira:** Já já atende, né?  
**David Alves Pereira:** Eu não sei como é que a gente vai fazer em relação à criação das atividades,  
**Andre Da Silva Cardoso:** Ja.  
**Lucas Souza:** Uhum.  
**David Alves Pereira:** né? Mas acho que tu deve dividir, tipo, por bff e app, né, assim,  
**Rudolfo Borges Oliveira:** Isso.  
**David Alves Pereira:** de tela e e consulta.  
**Rudolfo Borges Oliveira:** Isso.  
**David Alves Pereira:** E aí, eh, não sei depois se tu quiser fazer em call junto, mas a gente tipo pensar num jeito da gente tentar, tipo, deixar todas essas regras de de tela, tipo assim, do que que eu vou mostrar e o que que não, tipo, devolvendo do BFF, sabe? Tipo assim, eh, por exemplo, aquela primeira lá tem algum clan? Aí a gente colocar um uma flagzinha de true e false ali, porque se vier e tipo, para não ter que fazer essa regra, vá realista lá no fronte,  
**Rudolfo Borges Oliveira:** Ah, sim, sim,  
**David Alves Pereira:** entendeu?  
**Rudolfo Borges Oliveira:** sim.  
**David Alves Pereira:** E ver se tem algum verify de a gente colocar um campinho assim, tipo, só para ele olhar para esse campo e ver para onde ele vai, sabe?  
   
 

### 00:50:55

   
**David Alves Pereira:** Esse tipo de coisa assim, que aí eh a gente consegue deixar a regra de negócio,  
**Rudolfo Borges Oliveira:** Perfeito.  
**David Alves Pereira:** vamos se dizer assim, de tela também no BFF e a tela realmente só ter tela, vamos se dizer assim, né? não ficar com aquele tanto de coisa naquela naquele pacote do app  
**Andre Da Silva Cardoso:** Boa.  
**David Alves Pereira:** lá.  
**Rudolfo Borges Oliveira:** Eu não vou entrar em detalhes ainda até sobre eh padrões de planetação,  
**Andre Da Silva Cardoso:** Ja.  
**Rudolfo Borges Oliveira:** que acho que aí mais da do desenvolvimento mesmo.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** Mas é como você falou, vou criar tesques para BFF, como eu fiz ali no account, né? Separar BFF, separar tela, tentar quebrar o máximo ali pra gente ter pequenas entregas aí, pequenos PS  
**David Alves Pereira:** Beleza?  
**Rudolfo Borges Oliveira:** também.  
**David Alves Pereira:** Eh, eh, essas definições só são às vezes interessantes porque elas são, eh, meio que dependentes, né? Vamos se dizer assim, uma atividade da outra. Por exemplo, eh você vai pegar uma tela ali que vai ter que fazer alguma coisa e ela tem alguma regra, tipo, essa regra vai ter que tá no BFF, né? Então, tipo, ah, eu, por exemplo, eu só colocar assim, ó, vou esperar em um parâmetro tal do BFF, quando você tiver na tela lá, que para mim poder seguir determinado fluxo, sabe?  
   
 

### 00:51:59

   
**David Alves Pereira:** Tipo, mais esse tipo de coisa assim, só pra gente não tentar deixar regra na tela mesmo.  
**Rudolfo Borges Oliveira:** Tá beleza, fechado.  
**David Alves Pereira:** Mas se quiser, tipo assim, a gente pode se dividir também para ir escrevendo, se tu achar melhor, quiser juntar também e pensar,  
**Rudolfo Borges Oliveira:** Eu acho que vale,  
**David Alves Pereira:** né,  
**Rudolfo Borges Oliveira:** cara.  
**David Alves Pereira:** como é que a gente faz.  
**Rudolfo Borges Oliveira:** Acho que vale a gente se dividir simtinha.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** Eu tenho uma com o Henrique logo na sequência, mas depois dá pra gente voltar e ou amanhã de manhã se a gente entra saída,  
**Andre Da Silva Cardoso:** É,  
**David Alves Pereira:** Beleza.  
**Rudolfo Borges Oliveira:** a gente volta e vai quebrando.  
**David Alves Pereira:** Uhum.  
**Andre Da Silva Cardoso:** eu tenho uma do México agora,  
**David Alves Pereira:** Pode ser.  
**Andre Da Silva Cardoso:** infelizmente não consigo participar dessa de de É mais implementação,  
**David Alves Pereira:** Ah, não, tranquilo. Mas aí acho que é desenvolvimento e implementação mesmo,  
**Andre Da Silva Cardoso:** né?  
**David Alves Pereira:** de pensar no fluxo no geral e ver tipo quais campos que a gente vai mandar mais,  
**Andre Da Silva Cardoso:** De boa,  
**David Alves Pereira:** quais que não vai, etc.  
**Andre Da Silva Cardoso:** boa,  
**David Alves Pereira:** Esse tipo de coisa assim.  
**Andre Da Silva Cardoso:** maravilha.  
   
 

### 00:52:43

   
**Lucas Souza:** Gente, eu ia tocar numa num num ponto que a gente acabou não falando ainda, mas é relacionado a eventos de fronte. Eh, a gente tem um costume, tem costume, não, a boa prática que a gente tá seguindo aqui na Creditas agora é de usar eh fazer o envio dos eventos pra plataforma segment, né,  
**Andre Da Silva Cardoso:** Braz,  
**Lucas Souza:** Érica?  
**Andre Da Silva Cardoso:** segment braze. Na verdade,  
**Rudolfo Borges Oliveira:** Segment.  
**Andre Da Silva Cardoso:** o alimenta o segment que alimenta o braze, eu acho. Não é isso?  
**Lucas Souza:** Segment mix panel. Não sei como que tá a braze,  
**Erika Miwa Takahama:** Isso.  
**Andre Da Silva Cardoso:** Ah,  
**Lucas Souza:** tá?  
**Andre Da Silva Cardoso:** é o mix panel. É verdade.  
**Lucas Souza:** É, mas a gente manda os events pro segment.  
**Andre Da Silva Cardoso:** Ч.  
**Lucas Souza:** Eu não sei e se a gente já tem algum tipo de integração com o segment aqui da nossa squad, porque lá em Ramples a gente não tinha nada disso e aí era uma um chavozinho extra. Se a gente não tiver isso disponível, que eu já pela reação do do percebi que não tem,  
**Rudolfo Borges Oliveira:** M.  
**Lucas Souza:** eu acho que vale a gente mapear isso para incluir também como como requisito pra gente fazer essa implementação, porque a gente precisa ter esse mapeamento também do do que tá acontecendo ali no fronte,  
   
 

### 00:53:50

   
**Rudolfo Borges Oliveira:** Eu  
**Lucas Souza:** até pra gente ter as métricas de usabilidade bonitinho e a gente conseguir terar na nas melhorias da jornada.  
**Rudolfo Borges Oliveira:** tinha até colocado aqui  
**Andre Da Silva Cardoso:** Vamos falar disso depois. Vamos,  
**Lucas Souza:** Так.  
**Andre Da Silva Cardoso:** vamos falar disso depois com um pouco mais de tempo. Explico. Geralmente os eventos o pessoal usa muito para marketing, para acompanhar quantas pessoas clicam aonde, que não sei quê. A gente tem muita coisa disso já no no próprio data do Dog, entendeu? Eh, o evento geralmente é para quem continua, quem segue o fluxo.  
**Rudolfo Borges Oliveira:** Eu  
**Andre Da Silva Cardoso:** E aí eu acho que fica com o pessoal da do Lad Form. Não tô falando que não é para fazer, eu tô falando que tem que ver a aplicabilidade da parte mais de dentro, né? Porque talvez não tenha essa tanta aplicabilidade pro lado de dentro. Nossa Senhora, todo mundo tem pontos a respeito disso.  
**Lucas Souza:** Tava essa reação. Não.  
**Andre Da Silva Cardoso:** Falei m\*\*\*\* para c\*\*\*\*\*\*, pelo visto. Á.  
**Rudolfo Borges Oliveira:** acho que sobre esse lance do Let do Dog, acho que acho que faz sentido sim ficar sobre eh controle ali de quem tá startando a jornada, só que acho que a gente tem uns problemas ali com trust justamente com com relação a run, né, do data Dog, quem starta o SDK.  
   
 

### 00:55:09

   
**Rudolfo Borges Oliveira:** Então, se vai startar dentro do nosso componente, se a gente vai startar dentro do se se é o o orquestrador que vai startar. Então, acho que esse é um ponto pra gente discutir e depois o custo, né? Outra ponto o custo do run que é bem caro. Então, pelo que eu entendi, o direcionamento era levado realmente pro segment  
**Erika Miwa Takahama:** Eu ia comentar algo parecido. O custo, o Dog tem muita limitação e é muito custoso pra gente. Eh, no outro segment a gente usa um tipo de evento para vários lugares e aí isso faz com que a gente economiza muito, muito e utilizar o Mixpen dá muito mais autonomia pra gente de produto e design aqui, né, engenharia também, mas principalmente produto e design, a fazer análises eh nós mesmos, né, sem precisar de engenharia. Dia de Dog é muito mais difícil. Então, a recomendação assim de acreditas como um todo é sempre nascer com métricas e tentar colocar o segment mixper.  
**David Alves Pereira:** Beleza. Eh, é importante consegue mentir o mix panel, mas acho que a gente tem que eh, só para explicar, a gente tá mexendo em contextos de aplicação que são não só de uma equipe, né?  
   
 

### 00:56:26

   
**David Alves Pereira:** É, corponos num geral. Eh, eu não sei se eu não tô participando dessas reuniões que são gerais assim, isso já foi comentado, Dro, mas assim, eu acho que tem que ser uma coisa que tem que ser levantada ali com o pessoal de com Aurélio e essa galera ali que tá por cima de tudo para saber tipo como que isso tem que ser implementado e tipo quem que vai implementar. Não tô dizendo que não pode ser a gente, pode também, né? Claro, mas assim, eh, eu não sei como que vai ser e nem quem que vai, vamos se dizer assim, né? que vai fazer essa implementação, tipo, no geral para tudo, porque pelo que eu entendi, vai ser uma parada que todo mundo vai ter que fazer. Então, tipo, provavelmente deve ficar em algum lugar compartilhado onde a gente vai também utilizar, entendeu? mais ou menos igual o Rodolfo fez ali, o widget, né, que que ele puxou e tal para poder fazer genérico. Eh,  
**Rudolfo Borges Oliveira:** É,  
**David Alves Pereira:** então eh  
**Rudolfo Borges Oliveira:** vai ser exatamente que você você respondeu a sua pergunta.  
**Andre Da Silva Cardoso:** M.  
**Rudolfo Borges Oliveira:** É quem for,  
**Lucas Souza:** Alguém vai fazer,  
**David Alves Pereira:** assim,  
**Lucas Souza:** alguém tem que ver isso aí,  
   
 

### 00:57:18

   
**Rudolfo Borges Oliveira:** quem quem  
**David Alves Pereira:** não, mas assim,  
**Lucas Souza:** né, meu?  
**David Alves Pereira:** eh,  
**Lucas Souza:** Alguém tem que ver  
**David Alves Pereira:** eu, eu entendo, mas tipo assim,  
**Lucas Souza:** assim.  
**David Alves Pereira:** eh, o, o Rudolfo fez o widget porque a gente foi o primeiro a fazer, vamos se dizer assim, entende? Mas, por exemplo,  
**Lucas Souza:** Uhum.  
**David Alves Pereira:** o web não foi a gente que fez, foi alguma outra pessoa e lá provavelmente vai ter que usar também. Então, tipo assim, eh, não tô dizendo que tem certeza gente que vai fazer, pode ser que seja, eh, mas essa, esse levantamento de responsabilidade talvez tenha que vir, porque vai ser algo muito genérico. Então, provavelmente todo mundo vai usar e não acho que não vai caber para cor component se todo mundo de cada equipe implementar em cada projeto, vamos se dizer assim, talvez seja algo mais como anib alguma coisa nesse sentido que a gente consiga importar e usar, talvez, não sei.  
**Lucas Souza:** É, ali em Rals funcionou da seguinte forma,  
**Rudolfo Borges Oliveira:** No.  
**Lucas Souza:** a gente, na verdade não funcionou. Eu eu ia falar besteira, a gente tava com um plano de fazer funcionar e não funcionou. Esquece, eu ia falar besteira aqui. É que eu ia falar da integração com a os eventos de fronte de Dat,  
   
 

### 00:58:11

   
**David Alves Pereira:** No.  
**Lucas Souza:** na verdade, que lá o time de B2B, que é responsável pelo portal, fez a implementação dos eventos lá da para dar as chamadas bonitinho. E isso propagou pra gente porque a gente basicamente construiu tudo na estrutura deles. Eh, pensando aqui, eu acho que seria uma responsabilidade mais centralizada ali, talvez em na galera de de orquestrador, sei lá. Mas a gente tem um grupo com as lideranças de de core components. Eu vou lançar essa pergunta lá como quem não quer nada, tipo, gente, e o mix panel assim, só para entender se vai ter uma implementação para cada componente, se é uma implementação geral e como que fica essa a governança dessa implementação. Mas pergunta bem genérica para tentar extrair alguma informação da galera.  
**David Alves Pereira:** Boa.  
**Rudolfo Borges Oliveira:** a gente a gente vai conversar sobre isso. Eh, eu acho que esse ponto que o dá pra gente dividir em duas partes.  
**David Alves Pereira:** Вот.  
**Rudolfo Borges Oliveira:** Ali o comentário do David sobre eh infraestrutura para coleta de eventos. Eu acho que quem pegar primeiro ali vai ter que implementar como foi ali o base layout. Eu imagino que seja dessa forma. Agora eventos.  
**David Alves Pereira:** Угу.  
**Rudolfo Borges Oliveira:** os eventos fica dentro do do componente, o componente pertence a alguém e esse então seria responsável por criação desses eventos,  
   
 

### 00:59:38

   
**David Alves Pereira:** Sì.  
**Rudolfo Borges Oliveira:** entender o que é necessário, o que não é. O que a BU ali vai ficar é vai ficar com mapeamento ali, dashboards, essas coisas desses eventos. Então a gente mapeia, documenta e a BU entende o que faz sentido para eles e monta ali métricas,  
**Lucas Souza:** Угуm.  
**Rudolfo Borges Oliveira:** etc. Mas a criação dos eventos fica dentro do do componente  
**David Alves Pereira:** É isso mesmo.  
**Rudolfo Borges Oliveira:** comíno.  
**David Alves Pereira:** Eh, mas entender se hoje tem algo que a gente já consiga fazer isso, entendeu? Tipo assim, porque aí depois é só incluir.  
**Rudolfo Borges Oliveira:** Uhum.  
**David Alves Pereira:** Eu acho pouco provável que tenha em core components, então, tipo, alguém vai ter que fazer essa, né? Aí acho que é bom, Lucas, levantar lá como é que vai ficar em core component mix panel, eh, quem que vai criar a estrutura base,  
**Lucas Souza:** Угу.  
**David Alves Pereira:** etc., né? E quem que vai ficar tipo responsável por esse, vou chamar de componente, mas esse esse esse algo que vai ser genérico aí,  
**Rudolfo Borges Oliveira:** essa líbia,  
**Lucas Souza:** Uhum.  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** essa libérica pra gente usar.  
**Lucas Souza:** Para eu não perguntar besteira, eu vou perguntar como que fica a governança da infraestrutura de eventos, certo?  
   
 

### 01:00:37

   
**Lucas Souza:** Só para eu não perguntar besteira.  
**Rudolfo Borges Oliveira:** Acho que funciona.  
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** Funciona. Funciona assim.  
**Lucas Souza:** Funciona? Porque para não chegar lá e pagar um papelão,  
**Rudolfo Borges Oliveira:** Funciona sim.  
**David Alves Pereira:** é,  
**Lucas Souza:** né, meu? Também ajuda nós.  
**Rudolfo Borges Oliveira:** É claro.  
**David Alves Pereira:** é fetura de eventos do Mix Panel, né?  
**Rudolfo Borges Oliveira:** É,  
**Lucas Souza:** Fechou.  
**Rudolfo Borges Oliveira:** eu acho que vale começar com os eventos porque benefícios não não fez  
**David Alves Pereira:** mesmo.  
**Rudolfo Borges Oliveira:** isso. Na verdade, benefícios começou com run e depois tirou run e hoje não tem nada. Então acho que vale já começar com os eventos, né? A gente não volta para imposentar depois.  
**David Alves Pereira:** Sim.  
**Erika Miwa Takahama:** vendo o Figma de Benefícios e tem alguns eventos mapeados lá e eu  
**Rudolfo Borges Oliveira:** Eu acho que eles começaram com run.  
**Erika Miwa Takahama:** acho.  
**Rudolfo Borges Oliveira:** Não sei se eles mudaram depois para se, mas Renal também falou que eles estavam sem nada ou estavam tirando run agora e estavam sem  
**Erika Miwa Takahama:** É,  
**Rudolfo Borges Oliveira:** nada.  
**Erika Miwa Takahama:** é porque eu lembro que eu já vi um dash dele no Mix Penel,  
**Rudolfo Borges Oliveira:** Ah,  
**Erika Miwa Takahama:** então talvez eles fizeram  
**Rudolfo Borges Oliveira:** então dá até para aproveitar o código de lá,  
**Erika Miwa Takahama:** transição.  
**Rudolfo Borges Oliveira:** que é o que eu tô fazendo também com boa parte das coisas que eu tô puxando para cá.  
**Erika Miwa Takahama:** É. Yeah.  
**Rudolfo Borges Oliveira:** Beleza,  
**David Alves Pereira:** Tá.  
**Rudolfo Borges Oliveira:** pessoal.  
   
 

### A transcrição foi encerrada após 01:02:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr