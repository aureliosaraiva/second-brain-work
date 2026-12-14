# ð Observações  

 jun. 22, 2026

## Visão Geral - Backoffice decisões assistidas

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Visão Geral - Backoffice decisões assistidas](https://calendar.google.com/calendar/event?eid=M3Q4cGZmaDlwaDlzaHJ0azRzcXRldWk5bnQgaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) [Visão Geral - Backoffice decisões assistidas - 2026/06/22 16:01 GMT-03:00 - Recording](https://drive.google.com/file/d/1l7EGnFw5WyjI_KW1NYfhBbJGXNC-TV5t/view?usp=drive_web) [Visão Geral - Backoffice decisões assistidas - 2026/06/22 16:01 GMT-03:00 - Chat](https://drive.google.com/file/d/1yq9HEaTNf8POK7Czd04DZempRGhPCW49/view?usp=drive_web)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?usp=drive_web&tab=t.g9muqx99jnvk) [Gravação](https://drive.google.com/file/d/1l7EGnFw5WyjI_KW1NYfhBbJGXNC-TV5t/view?usp=drive_web) 

  
  

### Resumo

Reunião focou na padronização documental, fluxos de decisões assistidas e priorização técnica para entregas trimestrais.  
  
**Padronização e Integração Técnica**  
Equipes definiram a padronização de comprovantes como salary slip para evitar erros de tabulação. Integração via sistema Trust foi priorizada para centralizar consultas e facilitar decisões automáticas.  
  
**Fluxo de Decisão Assistida**  
Backoffice permitirá análise manual para casos de zona cinza. Analistas poderão aprovar ou reprovar tarefas consumindo motivos pré-mapeados diretamente na plataforma.  
  
**Prioridades de Desenvolvimento**  
Desenvolvimento seguirá a ordem de residência, seguida por renda, biometria e documentoscopia. Decisão consolidada foca na conclusão dos produtos até o dia 6.

  
  

### Próximas etapas

  - \[Henrique Luiz Sousa\] Alinhar contexto técnico: Conversar com Gustavo Bertolino e Kido para entender o contexto das decisões assistidas, o armazenamento de motivos e a estrutura de notas do backoffice.
  - \[Gustavo Akira Uekita\] Analisar thread: Verificar a discussão marcada na thread sobre o score de identidade retornado pela Único.
  - \[Guilherme Malinski\] Atualizar épico: Registrar os responsáveis pela construção do backoffice e as definições técnicas levantadas no épico do projeto.
  - \[Guilherme Malinski\] Consultar sobre anexos: Entrar em contato com Tati e André para validar o funcionamento do anexo da comprovação da análise.
  - \[O grupo\] Desenvolver backoffice: Implementar os componentes de decisões assistidas para comprovantes de residência e renda priorizando as entregas definidas.

  
  

### Detalhes

  - **Introdução e Carga de Trabalho**: Erika Miwa Takahama e Gustavo Akira Uekita iniciaram a reunião discutindo o aumento da carga de trabalho prevista para as próximas semanas, em decorrência do encerramento do trimestre ([00:00:29](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.vf9jyc4e50i3)).
  - **Alinhamento de Biometria e Comprovantes de Renda**: Henrique Luiz Sousa e Gustavo Akira Uekita confirmaram a estrutura da biometria 1:1 e 1:N utilizando o provedor Único. Além disso, Guilherme Malinski e Gustavo Akira Uekita alinharam que todos os comprovantes de renda, sejam fixos ou variáveis, devem ser padronizados como "salary slip" para evitar erros de tabulação pelo cliente, mantendo a mesma padronização para comprovantes de residência ([00:01:39](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.qfexsi1remy5)).
  - **Integração com Sistema de Confiança e Tipificação**: Guilherme Malinski explicou que a especificação dos documentos virá da tipificação realizada pelo CR, permitindo que a política de crédito tome decisões automatizadas. Gustavo Akira Uekita destacou que essa padronização facilita o trabalho técnico, pois elimina a necessidade de seleção manual de tipos de documento na chamada do serviço de confiança (Trust) ([00:03:51](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.iwnxx0oybib)).
  - **Validação de Score de Identidade da Único**: Henrique Luiz Sousa questionou se o score de risco da Único, retornado em casos inconclusivos, está sendo repassado à política de crédito. Gustavo Akira Uekita esclareceu que esse score só é obtido quando o sistema realiza uma consulta (poll) na Único, procedimento que ocorre apenas em cenários de respostas assíncronas. Em chamadas síncronas, o score não está disponível, e a equipe decidiu verificar se o score mencionado refere-se à Único ou a outro parceiro ([00:05:21](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.5hwyd07lu2be)).
  - **Cronograma e Prazos de Entrega**: Guilherme Malinski informou que a data final para a entrega dos produtos da nova esteira em produção é dia 6. Para cumprir esse prazo, a equipe precisa ter as funcionalidades prontas para testes na semana anterior ao dia 26 ([00:07:24](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.4u5qluzdtezv)).
  - **Contexto sobre Decisões Assistidas no Backoffice**: Guilherme Malinski detalhou a funcionalidade de "decisões assistidas" no backoffice, que consiste em um sistema de visualização de documentos e status. Luiz Morais e Thiago Lobo Da Silva solicitaram esclarecimentos sobre o conceito, e Guilherme Malinski explicou que se trata de uma interface onde analistas de formalização tomam decisões manuais para casos que a política de crédito classifica como "zona cinza" (grey zone) ([00:08:19](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.alulcbhsdd85)).
  - **Fluxo de Trabalho de Decisões Assistidas**: Guilherme Malinski esclareceu que, quando um documento é coletado e validado, a política de crédito classifica o resultado como aprovado, zona cinza ou recusado. O fluxo de decisões assistidas é acionado especificamente para casos de zona cinza, permitindo que um analista avalie manualmente o documento sem solicitar uma nova análise ao fornecedor ([00:11:20](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.4t8dkj2by8ir)).
  - **Visualização de Documentos no Backoffice**: Guilherme Malinski confirmou que os analistas terão acesso à visualização dos documentos (residência, biometria) no backoffice a partir da integração com a base de documentos. Erika Miwa Takahama mencionou que a interface frontal está pronta, necessitando apenas da conexão para recuperar os motivos de pendência ou reprovação ([00:13:36](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.d50n1f6h1x3d)).
  - **Funcionalidades de Aprovação e Reprovação**: Guilherme Malinski descreveu que, após visualizar o documento, o analista poderá aprovar, reprovar ou pendenciar a tarefa. Para os casos de reprovação e pendência, será necessário consumir uma lista de motivos pré-mapeados e exibir notas de operação correspondentes. Gustavo Akira Uekita e Henrique Luiz Sousa se comprometeram a investigar a localização técnica dessas bases de dados e a estrutura de persistência para as decisões ([00:15:11](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.2n3smxjzvshz)) ([00:21:13](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.q2371c2to59n)).
  - **Registro de Status e Notas de Operação**: Guilherme Malinski explicou que qualquer decisão manual tomada no backoffice deve refletir a atualização do status da tarefa. Erika Miwa Takahama observou que, embora existam estados de "pendenciado" e "reprovado", o sistema atualmente unifica esses resultados sob o status de "reprovado" (ou rejeitado), com planos de melhoria para segregação de status no futuro ([00:17:26](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.9q28s3m4pokf)).
  - **Funcionalidade de Anexo de Documentos**: Erika Miwa Takahama levantou a questão sobre a funcionalidade de anexar comprovantes de análise. Guilherme Malinski sugeriu adiar esse tópico para o terceiro trimestre (Q3), comprometendo-se a validar o contexto com a equipe responsável ([00:20:29](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.95wpmrvw3dzk)).
  - **Fonte de Dados para Resultados de Política**: Gustavo Akira Uekita e Luiz Morais discutiram a melhor fonte para consultar os resultados das políticas de crédito, ponderando entre utilizar o sistema "10" ou o sistema de "Trust". A equipe concordou que, para simplificar e evitar consultas cruzadas (cross-squad) ou implementações complexas, a utilização do Trust é a estratégia preferencial para persistir e consultar as decisões dos analistas ([00:23:02](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.z25mume4xzdw)).
  - **Priorização de Residência e Renda**: Guilherme Malinski estabeleceu que a prioridade de desenvolvimento para a nova arquitetura é concluir primeiro o fluxo de comprovante de residência e, em seguida, o de renda. O comprovante de residência é considerado uma entrega imediata que não bloqueará a nova arquitetura, pois já possui componentes prontos ([00:27:15](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.dr51joispdrj)).
  - **Roadmap para Biometria e Documentoscopia**: Guilherme Malinski informou que a biometria e a documentoscopia serão tratadas após a conclusão de renda e residência. Para a biometria, o orquestrador já possui mecanismos para lidar com resultados automáticos e retentativas, e para a documentoscopia, o fluxo de zona cinza poderá temporariamente utilizar o redirecionamento para a esteira antiga ([00:29:24](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.4sc80ngd3xp7)).
  - **Plano de Implementação de Renda**: Guilherme Malinski definiu que a equipe dedicará desenvolvedores para criar as telas de renda, com o objetivo de entregar quatro produtos distintos: renda fixa (CLT, funcionário público, aposentado/pensionista) e renda variável. Gustavo Akira Uekita notou que o fluxo de renda precisa de um alinhamento adicional, pois envolve a possibilidade de anexar múltiplos arquivos, diferentemente do fluxo de residência ([00:27:15](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.dr51joispdrj)) ([00:30:31](https://docs.google.com/document/d/1qFJ27AstIcn1EfpG3FbmCesyBG2lGQ-4EwfuE_VKkAs/edit?ouid=108913238464406425154#heading=h.szbdyu3ywiqq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=E9GrSuTfvHXmOYEJfk8LDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 22, 2026

## Visão Geral - Backoffice decisões assistidas - Transcrição

### 00:00:29

  

**Erika Miwa Takahama:** Boa tarde.

**Gustavo Akira Uekita:** Boa tarde.

**Erika Miwa Takahama:** Tudo bom?

**Gustavo Akira Uekita:** Vamos

**Erika Miwa Takahama:** Bom demais.

**Gustavo Akira Uekita:** só corrida.

**Erika Miwa Takahama:** Spoiler, vai ficar mais corrido nas próximas semanas. Tá foto.

**Gustavo Akira Uekita:** Uhum. As próximas semanas, é até finalizar as próximas semanas, assim, tudo que a gente tem que fazer. Você vai ser

**Erika Miwa Takahama:** Adoro sind quarter.

**Gustavo Akira Uekita:** já.

**Erika Miwa Takahama:** Nossa, melhor coisa do

**Gustavo Akira Uekita:** Nossa,

**Erika Miwa Takahama:** mundo.

**Gustavo Akira Uekita:** melhor ainda quando o quarter tá tão curto que Opa aí,

**Erika Miwa Takahama:** É.

**Guilherme Malinski:** E aí,

**Gustavo Akira Uekita:** pessoal.

**Erika Miwa Takahama:** E aí,

**Guilherme Malinski:** bom ou não?

**Erika Miwa Takahama:** M.

**Gustavo Akira Uekita:** É relativo a class.

**Guilherme Malinski:** Depende de quem tá perguntando,

**Gustavo Akira Uekita:** Exato.

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** Se for para dar mais trabalho, tá bom. Não, gente, aquela eu

**Guilherme Malinski:** Pior que é mais, hein? Tem mais.

**Gustavo Akira Uekita:** sei

  
  

### 00:01:39

  

**Henrique Luiz Sousa:** Ô, ô, só para aproveitando que que eu tinha te mandado mensagem lá,

**Gustavo Akira Uekita:** falá

**Henrique Luiz Sousa:** mas aí já fica todo mundo por dentro. Então a gente tem a biometria um para um e um para n com a único

**Gustavo Akira Uekita:** o único.

**Henrique Luiz Sousa:** também.

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** Ah, beleza.

**Gustavo Akira Uekita:** a gente tem tanto, a gente chama de único onbard e único transacional,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** que é que tem a diferen a gente diferencia pelo

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** provider,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** mas FR perguntou.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** Hum.

**Henrique Luiz Sousa:** Eu

**Guilherme Malinski:** esperar o pessoal entrar. Eu tô mandando a mensagem para certa aqui,

**Gustavo Akira Uekita:** Eu

**Guilherme Malinski:** tá? pro Luiz vem hoje. V se tá por aí

**Henrique Luiz Sousa:** vou dar um ping nele. Você sabe se ele tá off, Kira?

**Gustavo Akira Uekita:** eu não pelo menos, eu eu sei que ele tá ele saiu uma hora,

**Guilherme Malinski:** hoje.

**Gustavo Akira Uekita:** né? Eu acho que tinha saído umas 9 ou 9:30, eu acho.

  
  

### 00:02:36

  

**Henrique Luiz Sousa:** Eu

**Gustavo Akira Uekita:** Aí eu não tive mais notícias dele, então eu acho que ele tá off. Mas eu posso até conferir agora.

**Henrique Luiz Sousa:** tô vendo aqui já.

**Gustavo Akira Uekita:** A única a única pessoa que eu conversei do time foi de de dev,

**Henrique Luiz Sousa:** Aham.

**Gustavo Akira Uekita:** foi o Thiago Ah, aproveitando também, ã, eu conversei com o Gui, né, Gui? A gente tava falando com ele sobre os tipos de documento que agora são os tipos de documento de renda, né? E a gente combinou de deixar tudo como salary slip, que é oler traduzindo, né?

**Guilherme Malinski:** o slip, né, para todos os os comprovantes de renda, né, pro de variável fixa. Eu acho legal manter o padrão.

**Gustavo Akira Uekita:** Isso

**Guilherme Malinski:** Falei com o Henrique ali, uma vez que a gente quer definir muito específico, pode ocorrer um erro, né, do cliente, ele mesmo anexar errado, a gente tá bola errado lá e a gente nunca vai saber,

**Gustavo Akira Uekita:** sim.

**Guilherme Malinski:** né? Então, só tá bolar como comprovante de renda. A gente tem o tabulação do de residência também lá em documento se deixa padrão, tá?

  
  

### 00:03:51

  

**Guilherme Malinski:** E aí a especificação vai vir da tipificação lá do CR da certo,

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** tá? Que daí vem depois, aí a gente usa isso para tratar dentro do crio alguma regra, antecipar alguma coisa já para tomar decisão pela política,

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** Isso facilita também para quem for chamar trust, né, que ele não vai ter que ficar especificando,

**Guilherme Malinski:** É.

**Gustavo Akira Uekita:** não vai ter que pegar o o trabalho do cara e a partir disso escolher o tipo. A gente cuida disso internamente.

**Henrique Luiz Sousa:** Ah, o Luiz tá tá vindo aqui também.

**Guilherme Malinski:** Boa.

**Gustavo Akira Uekita:** Oh.

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** Ô, ô, Akira, aproveitando também vai. Eh, a gente tem uma, no retorno da Único tem uma verificação de identidade, né, que tem sim,

**Gustavo Akira Uekita:** S.

**Henrique Luiz Sousa:** não em conclusivo. Pessoal de fraude tá perguntando,

**Gustavo Akira Uekita:** Uh.

**Henrique Luiz Sousa:** no caso que é inconclusivo, eh eles retornam um score também de risco, né?

**Gustavo Akira Uekita:** Mm.

**Henrique Luiz Sousa:** E aí eles estão falando que acho que eles não estão recebendo isso na política.

  
  

### 00:05:21

  

**Henrique Luiz Sousa:** Você sabe se a gente tá repassando?

**Gustavo Akira Uekita:** Eh, tá. Temos um ponto,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** eh, esse score ele só acontece quando pós resposta da único. Que que acontece? A gente tem dois cenários, certo? A gente tem o cenário de resposta síncrona da único,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** em que elas retornam a resposta pra gente e beleza, a gente tá fazendo esse cenário. E temos a resposta síncrona, que é quando a gente tem o a gente faz o pól lá na único, né?

**Henrique Luiz Sousa:** Uhum. Tá.

**Gustavo Akira Uekita:** A gente tá fazendo os dois cenários certinho. O que que acontece? A gente mapeou duas coisas. A gente mapeou em caso de inconclusivo lá no como único no único mapper, né,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** que lá que a gente quando for inconclusivo a gente faz o pó, se não for inconclusivo a gente não faz. Só que o inconclusivo ele não depende só dessa variável que você falou,

**Henrique Luiz Sousa:** Aham.

  
  

### 00:06:19

  

**Gustavo Akira Uekita:** que é a fruter, alguma coisa assim.

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** Eu não vou lembrar especificamente qual o nome do campo. Ele é conjunto de fatores que fazem aquilo ser um zone pra gente, né? Ser a gente fazer o pó.

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** Quando a gente faz o pollen, a gente realmente tem esse score do da Único. Isso é verdade. Quando a gente recebe uma resposta que a gente acha que não tem que fazer o pó e a gente já toma uma decisão em cima disso, a gente não faz o get na único. E como a gente não faz o get na único, a gente não recebe o score que é retornado via GET, tá? H, a gente já,

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** a gente fez vários testes em relação a isso e sincronamente, né, viac, né, não tem o score que eles falam, né, que é o score. Mas também pergunta para eles se eles estão falando do score. É, é, não é score serpa, né?

**Henrique Luiz Sousa:** Hum. Não,

**Gustavo Akira Uekita:** É o score serasa. Não, score serasa não,

  
  

### 00:07:24

  

**Henrique Luiz Sousa:** eh,

**Gustavo Akira Uekita:** score único, vamos falar assim.

**Henrique Luiz Sousa:** eu marquei você na trad. Depois você dá uma uma olhada, por favor.

**Gustavo Akira Uekita:** Uhum. Sim, sem

**Henrique Luiz Sousa:** Valeu, cara.

**Guilherme Malinski:** Boa. Vou puxar aqui então.

**Gustavo Akira Uekita:** problemas.

**Henrique Luiz Sousa:** Boa,

**Guilherme Malinski:** O o Luiz entrou Thaago também agora. Eh,

**Henrique Luiz Sousa:** boa.

**Luiz Morais:** Ô pessoal,

**Guilherme Malinski:** só para compartilhar.

**Luiz Morais:** desculpem aí o atraso,

**Guilherme Malinski:** Imagina, Luiz. Tranquilão.

**Luiz Morais:** tá?

**Guilherme Malinski:** Eh, boa, galera. A gente teve uma reunião aqui com o time de orquestração e aí passando rapidamente, só pra gente não perder tempo precisar fazer.

**Henrique Luiz Sousa:** Tranquilo.

**Guilherme Malinski:** Eh, a data final ali pra gente poder entregar os produtos da nova esteira é até dia 6, estourando, considerando em Prod. Tá? Então, eh, alinhando muito assim, né? A gente teria que ter as coisas prontas até o dia 26 ali dessa semana pra galera poder ter a semana inteira da semana que vem para testes e liberar no dia 6 ali o produto, tá?

  
  

### 00:08:19

  

**Guilherme Malinski:** Então, por conta dessa dessa dessa data ali que a gente recebeu aí, uma dúvida, essa data a gente sabe desde sempre, só para a gente soube recente a data também, né?

**Luiz Morais:** Так.

**Henrique Luiz Sousa:** É, eles eles acho que foi na na semana passada que eles falaram ali que era a data final ali para fazer a validação,

**Guilherme Malinski:** Tá,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** tá

**Henrique Luiz Sousa:** É, mas ô Gui,

**Guilherme Malinski:** bom.

**Henrique Luiz Sousa:** eu queria sugerir pra gente aproveitar ao máximo a agenda, já passar pelo pelo portal lá de operações e aí no fim e no fim a gente bate um papo sobre a alguma repriorização,

**Guilherme Malinski:** Pode ser boa.

**Henrique Luiz Sousa:** reorganização dentro do

**Guilherme Malinski:** Aí a única tarefa que a gente não tem puxado ainda é a de backoffice, tá? Que a gente teria que ter a tarefa aqui pra gente fazer. E aí o backoffice, eu tô detalhando um pouco mais isso daqui ali no épico, ela se divide em duas etapas, tá? a gente tem o visualizador de laps, é a visualização do status sobre aquele documento. E aí é um título do documento e o status que o documento se encontra nessa esteira, se ele tá ainda pendente de análise, se ele foi pendenciado para algum analista resolver algum refluxo, aprovado ou recusado.

  
  

### 00:09:33

  

**Guilherme Malinski:** Eu vou mostrar ele já já. Fala aí,

**Henrique Luiz Sousa:** Vamos,

**Guilherme Malinski:** Henrique.

**Henrique Luiz Sousa:** vamos gravar.

**Guilherme Malinski:** Pode gravar.

**Henrique Luiz Sousa:** Pera aí, então.

**Guilherme Malinski:** Eu boto aqui. Botei já.

**Luiz Morais:** Se você conseguir dar um zoom, porque eu tô dando zoom do meu lado,

**Guilherme Malinski:** Boa.

**Luiz Morais:** mas fica desfocado.

**Guilherme Malinski:** Não, tranquilo. Eu não tô mostrando nada. Esse daí eu tô só comentando, tá? Eu vou mostrar o do backoffice agora. Eu vou dar um zoom aqui pra gente ver, beleza? Só tô falando aqui para vocês pegarem o contexto. O backoffice ele se divide em dois,

**Luiz Morais:** О.

**Guilherme Malinski:** o visualizador de LAP e o backoffice para decisões assistidas, tá? O de decisões assistidas a gente,

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** sobre cada documento nosso, que é o de residência, o de documento de identidade, biometria e o de renda que tá em outra página aqui na de crédito, a gente vai ter que criar esse escopo aqui, tá? A fim de priorização para esse momento, a gente puxa primeiro o de residência e o de renda que eu vou mostrar, tá?

  
  

### 00:10:22

  

**Guilherme Malinski:** Eu vou passar pela de residência para vocês entenderem o contexto, tá? No backoffice para decisões assistidas, que é esse aqui que eu tô comentando, a gente vai ter que desenvolver o quê? Esse miolo aqui do backofice, tá? Esse cardzinho aqui do comprovante de residência. Fala

**Henrique Luiz Sousa:** Gu, desculpa aí interrompendo, só é importante a gente garantir que tá claro para todo mundo. Eh,

**Guilherme Malinski:** aí,

**Henrique Luiz Sousa:** vocês sabem o que é decisões assistidas, o que é o que que é esse backoffice, qual o objetivo? Tá claro para vocês, Luiz Akira e Thiago?

**Luiz Morais:** sobre decisões assistidas. Eu eu já tava guardando a pergunta aqui, caso não explicasse backoffice. Eu tenho uma noção porque eu já naveguei nesse backoffice aí para consultar algumas coisas. Uma ele falou que é só o miolo, imagino que vai criar os componentes que vai consultar nossa PI e apresentar na tela aí, né? Mas sobre decisões assistidas, zero contexto.

**Thiago Lobo Da Silva:** É, sigo mesmo que o que o Luiz, eu sei o que é o Beovs,

**Guilherme Malinski:** Boa.

**Thiago Lobo Da Silva:** né?

  
  

### 00:11:20

  

**Thiago Lobo Da Silva:** Nós fizemos lá em alta fim, a gente ajudou a construir aí, mas eu não sei o que é essa decisão assistida, não.

**Guilherme Malinski:** Boa. Eu vou passar aqui, tá? Acho que eu vou, conforme eu tô apresentando, a gente vai conseguir repassar nisso, tá? Mas o Decisões assistidas é o quê? Nada mais é de quando um comprovante nosso, a partir do resultado que ele devolver pela política, ele for um zone, ele vai gerar uma tarefa para um analista de formalização olhar manualmente para essa tarefa e tomar uma decisão. Beleza? Então, só para refinar

**Luiz Morais:** É, basicamente deixar eles poderem eh fazer alguns alguns mandar alguns posts na nossa

**Guilherme Malinski:** o

**Luiz Morais:** PI a partir do beco né, falando mais embaixo

**Guilherme Malinski:** eles não, na verdade não. Aí é assim, como que vai funcionar? Só para explicar a esteira, tá? A gente vai ter o nosso comprovante de residência que ele vai coletar esse documento, correto? Uma vez que ele coleta, a gente eh eh solicita uma validação na certa desse

**Luiz Morais:** Mm.

**Guilherme Malinski:** documento. Quando tudo no mundo perfeito, a gente vai ter uma política que vai receber esse resultado lá da certa e vai dar um aprovado, um gray zone, um recusado pra gente.

  
  

### 00:12:27

  

**Guilherme Malinski:** Perfeito. Tudo que foi grey zone, ou seja, a certa não conseguiu validar direito, tava borrado, aconteceu qualquer problema, vai gerar um grayzone na política. Esse Gray Zone, ele vai gerar uma tarefa aqui para um analista olhar manualmente para aquele documento e tomar uma decisão manual, sem solicitar novamente uma análise do fornecedor. Ele mesmo vai tomar essa decisão. Então, pros casos que a automação não funcionar, o analista vai precisar trabalhar manual aqui. Beleza? uma vez que tá aqui com essa análise pendente, ou seja, devolveu um gray zone lá pela política pra gente, que num primeiro momento todas vão ser devolvidas como grayzone para que tenha uma validação de formalização manual com o que a fornecedora devolveu. Isso aconteceu com biometria e documentoscopia, beleza? Só para alinhar os contextos aqui. Boa. Uma vez que tem esse comprovante de residência aqui como análise pendente, o analista vai atribuir para ele aqui. Isso aqui já tá pronto também pelo time de CJ Tools, tá? Ele vai atribuir essa tarefa para ele. Uma vez que ele atribui, ele pode fazer algumas funções que a gente vai ter que desenvolver aqui, tá?

  
  

### 00:13:36

  

**Guilherme Malinski:** Uma delas é esse negocinho aqui. Ele é para abrir a visualização desse documento a partir de documents, tá? o documento que a gente salvou, o analista tem que conseguir olhar ele aqui e aí eu imagino que a gente apontando para documents isso já funcione. Faz sentido? Perfeito.

**Gustavo Akira Uekita:** Sim,

**Guilherme Malinski:** Maravilha. Isso tanto para residência, biometria, a gente salva em document a face ou não? Soma.

**Gustavo Akira Uekita:** sim.

**Guilherme Malinski:** Então, biometria também, caso gere a biometria, a gente consegue automatizar a maioria lá pelo orquestrador, não deve cair nada aqui, tá?

**Luiz Morais:** está só transcrevendo, não tá gravando.

**Guilherme Malinski:** Mas tá gravando a tela

**Luiz Morais:** Eh, vocês queriam gravar também?

**Guilherme Malinski:** também aqui para mim?

**Luiz Morais:** Ah,

**Guilherme Malinski:** Para você não tá?

**Luiz Morais:** apresentando lá em cima tá aparecendo apresentando e fazendo anotações.

**Gustavo Akira Uekita:** aqui para mim tá gravando

**Guilherme Malinski:** É que se você se você clica ali na setinha do lado,

**Henrique Luiz Sousa:** tá gravando.

**Luiz Morais:** Tá gravando?

**Gustavo Akira Uekita:** também.

  
  

### 00:14:21

  

**Luiz Morais:** Ah,

**Guilherme Malinski:** se você clica na setinha do lado ali,

**Luiz Morais:** então beleza,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** Luiz, que tá vermelhinho, dá para você ver o que ele tá fazendo. Aí aparece os dois.

**Luiz Morais:** beleza.

**Guilherme Malinski:** Boa. Beleza. Eh, aí a partir desse documento que residência vai ser apenas um envio para cada vez que ele passar no componente, ele vai poder tomar três decisões manuais aqui. Ou ele vai pendenciar, ou seja, ele vai fazer um refluxo pro cliente mandar um novamente, tá? Ou ele vai reprovar ou aprovar esse documento. Aí, Érica, uma dúvida, tá? Isso aqui já tá pronto, né, pelo time de CJ, né? Isso aqui.

**Erika Miwa Takahama:** Já tá

**Guilherme Malinski:** Boa. Beleza. No aprovar,

**Erika Miwa Takahama:** pronta.

**Guilherme Malinski:** galera, a gente vai ter que desenvolver esse miolo aqui, certo? Isso aqui a gente faz, né, Eric? Isso

**Erika Miwa Takahama:** Eh, a interface,

**Guilherme Malinski:** aqui.

**Erika Miwa Takahama:** na verdade, já ela tá ela tá feita, tá?

  
  

### 00:15:11

  

**Erika Miwa Takahama:** Teve algumas algumas alterações que a gente teve que fazer com pessoal deação que eles adaptaram paraa vistoria, mas o a o fronte deveria estar feito,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Tá.

**Erika Miwa Takahama:** mas a conexão ali puxar os nossos motivos é a gente.

**Guilherme Malinski:** Tá? Então, ó, o aprovar, galera, a gente tem esse double check depois para fazer, tá? O Gustavo Bertolino já tá puxando de vistoria para fazer em orquestração.

**Henrique Luiz Sousa:** Eu

**Guilherme Malinski:** Ele deve ter mais contexto sobre essa tela aqui, tá? Aí, só para deixar grav.

**Henrique Luiz Sousa:** vou puxar depois um papo com ele para pra gente já pegar contexto ele e o Kido.

**Guilherme Malinski:** Ah, tá beleza. Considerando que o aprovar tá pronto, a gente não tem que fazer mais nada aqui. Eu acho que a única que a gente tem que fazer é esse notas para operação aqui. Uma vez que digita alguma coisa, ele tem que apontar pro lugar que a gente deveria apontar aqui, tá? Aí, aí eu não sei se isso aqui, é que isso aqui era muito CJ da minha cabeça também, pensando agora. Mas enfim, eu acho que isso daqui já tá pronto, esse escopo todo aqui, tá?

  
  

### 00:16:09

  

**Guilherme Malinski:** do aprovar, da tarefa de aprovar, porque ela vai ser igual para todos os comprovantes, tá? Então eu imagino que pra gente não tenha nada específico para fazer. Aí pro reprovar, o que a gente vai ter que criar é a partir do momento que seleciona o motivo que o time de orquestração já criou, esse motivo ele tá salvo em alguma base. Eu não sei se é na Lap, eu não sei qual lugar que é, mas eles têm esse contexto também técnico, aonde que tá salvo esses motivos. Uma vez que eu seleciono o motivo, ele vai ter os motivos aqui mapeados que a gente vai ter que eh consumir essa lista e fazer ela aparecer aqui. E aí acontece o seguinte, dessa lista que a gente seleciona, todos esses motivos, eles já têm uma nota para operação creditas mapeado dentro da LAP também. Essa informação já tá cadastrada a partir de um de um motivo, né? Então tem um motivo e um comment lá que vai ter esse isso daqui que ele deve ser preenchido automaticamente aqui também a partir do momento que seleciona o motivo, tá? E esse daqui ele é opcional, vai ser um analista, vai digitar manualmente, ele também tem que apontar para algum lugar lá que a galera vai conseguir dar mais detalhe aqui, tá bom?

  
  

### 00:17:26

  

**Guilherme Malinski:** Beleza? E proenciar é a mesma coisa. proenciar ele já criar, a gente conseguiu mapear aqui em produto os motivos que pode ocorrer dessa pendência, então residência fora da política, pendente terceiros e ilegível. E desse motivo a gente vai ter uma nota para a operação crdita já cadastrada também. Eu acho que é na Lapi, cara. Eu esqueci o lugar lá onde tá salvando, mas já tá salvando em algum lugar. já vai tá vinculado esse comentário a esse motivo. O que a gente tem que fazer é selecionou o motivo, a gente consome o motivo lá da da lista onde tá sendo salvo, vai ter que reproduzir também aqui o comentário aqui embaixo que esse motivo tá vinculado, beleza? E da mesma forma o texto opcional aqui embaixo, uma vez que o analista digita manualmente alguma coisa, a gente vai ter que apontar ele aqui para essa aba de notas aqui, que a galera vai saber explicar melhor, tá? Beleza, galera? Resumindo muito, é isso. Uma vez que você toma uma decisão aqui manualmente, essa decisão ela deve ser refletida como um status aqui em cima, tá? Ó, do tudo a pendência dele aqui.

  
  

### 00:18:30

  

**Guilherme Malinski:** Esse aqui é pendenciado ou é reprovado,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** esse fido. Esse aqui é

**Erika Miwa Takahama:** Eh, é que quando vocês falarem com Gustavo, vocês vão entender um pouco melhor,

**Guilherme Malinski:** pendência.

**Erika Miwa Takahama:** tá? Mas é que a gente todos os status que tão aí de pendciado e reprovado, eles vão criar um tipo de status que é o rejeitado, que é esse reprovado. Então, por enquanto,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** o status vai ficar como reprovado, só que no futuro a gente vai fazer uma melhoria, né? Espero paraa gente conseguir colocar um espaço diferentes

**Guilherme Malinski:** Tá.

**Erika Miwa Takahama:** aqui.

**Guilherme Malinski:** Então, por mais que esteja uma pendência, ele vai ser um reprovado aqui,

**Gustavo Akira Uekita:** Sento.

**Guilherme Malinski:** tá bom? Perfeito. Galera, resumindo muito, é isso aqui da residência, tá? É, é esse miolo. A gente vai validar, só para ficar na gravação, a gente vai validar o aprovar, se essa estrutura tá pronta. Eu imagino que tá, porque não é nada específico do componente, tá?

  
  

### 00:19:22

  

**Guilherme Malinski:** O aprovar aqui a gente vai checar também o o Ah, o reprovar a gente tem que fazer, tá? reprovar. A gente consome a lista de motivos, vai devolver aqui os motivos que a gente tem vinculado à residência e para cada motivo ele vai ter um um detalhamento fixo pro motivo e um detalhamento opcional que o analista pode preencher. O opcional ele vai aqui para sa deixar um texto para as operações que estão passando ali entenderem o que que tá acontecendo nesse víde, tá bom? o penciar. Da mesma forma, eu consulto o motivo lá, eu vou falar lápid, tá? Mas daí a gente revisa. Consulta a lista na Lap dos motivos. Partir do motivo, tem um uma descrição fixa referenciada ao motivo e um opcional que vai parar aqui na notas depois, beleza? Proenciar e reprovar, o status sempre vai ser reprovado final aqui. Pro status de aprovado a gente deve refletir o resultado aprovado aqui. É só isso. Beleza? Pode

**Erika Miwa Takahama:** Eh, Gui, tem um ponto que eu esqueci de falar com você antes,

**Guilherme Malinski:** falar.

  
  

### 00:20:29

  

**Erika Miwa Takahama:** que é o do anexar documento, que eu não sei se vai ser a gente que vai puxar, mas se for a gente, acho que a gente pode ver de entregar separado, talvez numa uma entrega,

**Guilherme Malinski:** É agora não que é

**Erika Miwa Takahama:** tá? Então, acho que nem vale a pena entrar em no assunto agora, né?

**Guilherme Malinski:** consultor, né? Acho que é Q3, mas a gente vê isso para Q3,

**Erika Miwa Takahama:** Não, eh,

**Guilherme Malinski:** tá?

**Erika Miwa Takahama:** essa é para formalização também. Lembra?

**Guilherme Malinski:** Anexar.

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** Ah, anexar o o da onde ele validou lá o Isso é a

**Erika Miwa Takahama:** lembra que eles então isso eu

**Guilherme Malinski:** gente,

**Erika Miwa Takahama:** não sei, por isso que talvez acho que nem vale a gente falar aqui,

**Guilherme Malinski:** tá?

**Erika Miwa Takahama:** mas só pra gente não esquecer também que tem essa funcionalidade.

**Guilherme Malinski:** Tá bom. Eu acho que não, mas daí eu posso falar com a Tati lá, tá? Só para anotar aqui. É o anexo da comprovação da análise, tá?

  
  

### 00:21:13

  

**Guilherme Malinski:** Depois eu vejo isso. Vou anotei aqui. Vou chamar um papo com a galera lá agora. Nem sei quem eu procuro desse jeito. O Zé o André, o El é, né?

**Erika Miwa Takahama:** É o André. É. Yeah.

**Guilherme Malinski:** Chamo ele lá depois, tá bom? Boa. Aí, galera, quer falar, Luiz, antes?

**Luiz Morais:** Ah, você falou que essas notas, essas coisas já estão a algum lugar, algum lugar dá a entender que tá indefinido. Vai procurar, mas só para checar, eh, você vai levantar isso pra gente ou já tem ideia de onde tem pra gente checar?

**Guilherme Malinski:** Não, então a gente o a gente vai precisar marcar essa agenda com o Gustavo para ver aonde que essas coisas estão sendo salvas, tá? E aí o o A Henrique você vai puxar ou se quer que eu puxo aqui essa agenda com o

**Luiz Morais:** Ja.

**Guilherme Malinski:** Google.

**Henrique Luiz Sousa:** Já tô puxando, já mandei para ele pro Kid aqui. Vou puxar, vou ver se eles para amanhã cedo já primeiro horário que

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** der.

  
  

### 00:22:10

  

**Guilherme Malinski:** Aí a gente tem que saber se o aprovar tá pronto, né? Se esse componente de aprovar tá pronto, se a aonde tá a lista de motivos com o seu comentário referenciado aqui e para

**Henrique Luiz Sousa:** Oh.

**Guilherme Malinski:** onde eu devo mandar o detalhe do motivo interno, uma vez que ele é escrito aqui manual pelo analista. Vai aqui para essa notas, mas eu não sei onde essa nota está. Não sei se é Lap, eu não sei o que é. Eles conhecem mais a estrutura do backoffice, eles vão saber dizer, tá? Eh, boa. E o status também já deve ter algum lugar que a gente deve apontar esse status aqui. Eu não sei onde que é tecnicamente.

**Henrique Luiz Sousa:** Esse status ele a gente vai pegar da política. O resultado da política,

**Guilherme Malinski:** É só que uma vez que eu tomo uma decisão manual,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** eu vou ter que atualizar esse status aqui. Aí não é para política,

**Henrique Luiz Sousa:** Ah, boa. Entendi.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** Entendi.

**Guilherme Malinski:** O resultado da política,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** a gente vai olhar para esse primeiro momento aqui quando ele for gerar uma tarefa, tá?

  
  

### 00:23:02

  

**Guilherme Malinski:** Então a gente olha lá se ela foi aprovada,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** recusada

**Henrique Luiz Sousa:** Entendi. Quando tiver uma análise pendente é o da política,

**Guilherme Malinski:** zone.

**Henrique Luiz Sousa:** mas aí depois o resultado da ação que foi tomada tem vai ser salvo em algum lugar e a gente vai ter que exibir isso uma vez que já teve o resultado.

**Guilherme Malinski:** Boa. E só gera tarefa no decisões assistidas quando é GR zone,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** tá? Aprovado e recusado não gera nada aqui, tá bom?

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Fala aí, Gu.

**Gustavo Akira Uekita:** Eh, na verdade era esse ponto que eu queria levantar, que é,

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** primeiramente a gente ia pegar a parte da política, né? Eu ia perguntar sobre o resultado que o analista tiver, né? Porque, por exemplo, a gente aprova, eu não sei se a gente pegaria de 10 ou a gente faria sobre trust, porque na teoria, como a gente vai ser um proxy para essas essas decisões, né, ou seja, a parte de decisioning, a gente podia pegar o resultado, o status a partir de trust e a gente fazer a partir de trust essas

  
  

### 00:24:04

  

**Luiz Morais:** Isso que eu pensei. E Trust já tem tudo.

**Gustavo Akira Uekita:** eh é exato.

**Luiz Morais:** Seria barato

**Gustavo Akira Uekita:** Mas aí seria uma discussão se a gente poderia mudar o o evento o

**Luiz Morais:** pegar.

**Gustavo Akira Uekita:** estado também dentro de Trust pra gente apontar só para trust ficar mais simples. Mas aí a gente pode discutir sobre isso.

**Luiz Morais:** Tem algo que pode ajudar nessa decisão. É aonde a gente vai persistir essa futura decisão do Greyzone. Se for em trust também,

**Henrique Luiz Sousa:** Você

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** faz sentido a gente já consultar tudo de trust porque vai pegar já o resultado final numa única fonte de verdade.

**Henrique Luiz Sousa:** fala futura decisão seria o resultado da política.

**Luiz Morais:** É isso.

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** A decisão do analista aí partir do Gre

**Gustavo Akira Uekita:** Decisão da analista.

**Henrique Luiz Sousa:** ah,

**Gustavo Akira Uekita:** É posse.

**Henrique Luiz Sousa:** dona lista. Tá.

**Gustavo Akira Uekita:** Isso. Posse política.

**Henrique Luiz Sousa:** Eu eu tenho a vaga impressão de que tem uma

**Luiz Morais:** Grezone.

**Henrique Luiz Sousa:** estrutura já definida para para isso.

**Luiz Morais:** Eu imagino que deve existir mesmo,

  
  

### 00:24:53

  

**Henrique Luiz Sousa:** É lá eu não sei se tá na LP ou se tá no mesmo projeto,

**Gustavo Akira Uekita:** S.

**Luiz Morais:** porque isso é algo que

**Guilherme Malinski:** É, já tem pronto.

**Henrique Luiz Sousa:** mas é já é por

**Guilherme Malinski:** Boa. Isso.

**Luiz Morais:** já não deve ser novo isso.

**Henrique Luiz Sousa:** lá.

**Guilherme Malinski:** Isso.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Aí já tem pronta essa estrutura pra gente falar se vai estar aprovado ou não esse comprovante de

**Luiz Morais:** Sì.

**Guilherme Malinski:** residência. A gente só tem que falar aonde que vai se mudar esse status, entendeu? Ele vai vir como um gzone pela política e quando o analista for tomar uma decisão de aprovar, reprovar ou pendenciar, esse resultado que ele vai selecionar no backoffice, a gente tem que salvar em algum lugar da dessa estrutura aqui, tá?

**Gustavo Akira Uekita:** Ah, então é mais fácil a gente fazer por trusth,

**Guilherme Malinski:** A gente não o que que

**Gustavo Akira Uekita:** então por causa que aí a gente não tem que pegar nenhuma coisa de 10, a gente não teria que fazer.

**Guilherme Malinski:** é fazer por

**Gustavo Akira Uekita:** Ah, não, que por exemplo,

**Guilherme Malinski:** tr,

  
  

### 00:25:31

  

**Gustavo Akira Uekita:** quando vocês falam a a decisão da política, eu só tô falando pelo meio que a gente vai pegar a decisão da política, tá? Eu só tô falando assim,

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** se a gente pode pegar tanto por 10 quanto por trust. Eh, eu prefiro pegar por trust por causa que a gente não tem que fazer nenhum tipo de um discover em

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** É, com certeza.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Inerce nem nada. Depois que vier o resultado deles,

**Henrique Luiz Sousa:** acho que a gente pode.

**Gustavo Akira Uekita:** DS.

**Henrique Luiz Sousa:** Desculpa,

**Luiz Morais:** a gente depois que vier o resultado dele,

**Henrique Luiz Sousa:** fala Al. Fala aí.

**Luiz Morais:** aproveitando o tá falando, quando vier o resultado dele, a gente vai persistir em algum lugar e aí a gente passa. A partir daí é só consulta.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** A gente não tem que ficar nem fazendo consulta lá cross em outra squad, nem ficar fazendo winer.

**Henrique Luiz Sousa:** É boa.

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** A minha internet tá dando umas uns atrasos e aí algumas vezes eu vou falar e acabo falando junto junto com os outros.

  
  

### 00:26:20

  

**Luiz Morais:** No.

**Henrique Luiz Sousa:** Gente, desculpa. Eh, rapidinho,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** a gente pode dar uma olhada na arquitetura, né, do backoffice e ver como que já tá sendo implementado, né? Hoje eles estão fazendo para pro componente de vistoria e pode ser que já tenha integração ali com Decision e eles já estejam com listener pronto escutando os eventos de decisão de resultado de política de decision.

**Luiz Morais:** Oh.

**Henrique Luiz Sousa:** Aí eh, vamos entender o o a a forma que a gente consegue ganhar tempo também.É, então, se já tiver alguma coisa implementada lá, a gente reaproveita. Se se for possível a gente determinar, eu também gosto de de pegar aqui em trust, que é é só um ponto, né, para nós pegarmos.

**Luiz Morais:** Qual foi o lugar que você falou que já tá que já tá uso?

**Henrique Luiz Sousa:** Mas olha,

**Luiz Morais:** Foi contrax, não é?

**Guilherme Malinski:** vistoria.

**Henrique Luiz Sousa:** não é vistoria,

**Luiz Morais:** Pronto,

**Guilherme Malinski:** Eu vou eu vou colocar eu vou colocar no épico a os

**Henrique Luiz Sousa:** é,

**Luiz Morais:** pronto.

**Henrique Luiz Sousa:** eles estão implementando, né? É.

**Luiz Morais:** Sì.

  
  

### 00:27:15

  

**Guilherme Malinski:** principais envolvidos ali dessa construção do backofice tá de engenharia ali, que é o Gustavo e tem o Quido também tá apoiando, mas é mais nas telas ali pelo que a Arica comentou. Então é o o Gustavo tá bem próximo do backoffice e o Renan da da de orquestração ali também,

**Erika Miwa Takahama:** sobre só uma outra pessoa também que talvez seja interessante.

**Guilherme Malinski:** tá?

**Henrique Luiz Sousa:** Uhum.

**Erika Miwa Takahama:** Eh, o Renato, ele tá fazendo, ele que fez o spike da de onde vai morar os motivos.

**Guilherme Malinski:** Tá,

**Henrique Luiz Sousa:** O Renato

**Guilherme Malinski:** é o Renato.

**Luiz Morais:** el

**Erika Miwa Takahama:** Isso.

**Henrique Luiz Sousa:** Felipelli.

**Guilherme Malinski:** Boa, boa. Eu vou colocar isso ali no e aí fica detalhado. Aí, galera, o de renda é a mesma coisa, é a mesma estrutura. O único ponto que a gente tá definindo paraa renda, que eu marquei a agenda rapidinho amanhã, é para esse cenário aqui, porque renda ele vai poder anexar mais de um arquivo. A gente não sabe se eles tomam uma decisão para cada arquivo ou se vai ser uma decisão única igual é no de residência. Sim, sabe?

  
  

### 00:28:14

  

**Guilherme Malinski:** Ele toma uma decisão para vários arquivos anexados aqui de renda, tá? A gente não sabe qual que é. Amanhã já tem agenda marcada, vai mudar só isso no geral, mas daí eu aviso isso também, tá? Aí, só para alinhar no backoffice, eu já tô colocando certinho ali também no épico. A gente vai puxar primeiro de residência, que o componente de residência já tá pronto. Uma vez que eu consigo liberar o backs, também não é um blocker residência mais lá paraa nova arquitetura, certo? Porque coletou a residência, por mais que não tenha política pronta, vai cair num gray zone sempre. O analista vai lá e vai poder tomar uma decisão manual e segue a esteira, como é hoje, sem problema. e não bloqueia a nova arquitetura de fazer a segunda entrega. Depois de residência, a gente vai puxar a renda, que é outro blocker hoje, porque não tem backofice e não tem as telas ainda, mas uma vez que eu terminei a tela e tem o backoffice, não é mais um blocker também para liberar a segunda entrega. Beleza? Depois a gente vê para biometria e documentoscopia, beleza? Porque hoje biometria consegue tomar uma uma decisão automática a partir do resultado já da política.

  
  

### 00:29:24

  

**Guilherme Malinski:** A gente já consegue solicitar uma nova retentativa. A gente fez isso para autoecity antigo, dá para reproduzir para autoecity novo. E isso é tudo via orquestrador, tá? Uma vez que eles entendem os resultados lá que a gente vai ter de política, eles podem solicitar uma nova pro cliente. Eu só vou alinhar isso lá com a TAT que o time de insc mandou semana passada. e documentoscopia também. A gente já consegue confiar plenamente no aprovado, apenas no Grayzone que não. Num primeiro momento, o GR zone de documentoscopia, ele pode ser um refluxo lá de callback pra antiga esteira, sem problema. Mas para seguir a linha de entrega é renda, residência, documentoscopia e biometria. A gente olha depois porque não vai precisar, tá? Fala aí, Luiz.

**Luiz Morais:** Eh, nós zeramos a migração de, aliás, a validação da migração. Estamos vendo agora produção, que seria coisa rápida, um dia dois, talvez, mas mesmo assim a gente pausa tudo e já foca aí.

**Guilherme Malinski:** Boa. É, é esse o ponto que o Henrique falou pra gente deixar por último, porque olhando aqui o nosso roadmap, o ideal seria a gente focar no decisões assistidas e na tela de renda aqui, tá?

  
  

### 00:30:31

  

**Guilherme Malinski:** E aí a sugestão do Henrique foi ficar dois devs aqui na criação de tela de renda e apoiando aqui no driver também, tá? A gente vai ter que apontar lá pro driver de política de contrato de política de renda e residência para cada um, né? Paraa residência e pra renda. E um dev foca na construção das telas aqui de renda. E aí, conforme o spike lá também, a gente foca primeiro na renda fixa, a gente entrega o CLT, depois a gente entrega o funcionário público, depois o aposentado e pensionista. Aí depois que a gente terminar essas, a gente constrai as de renda variável, que é que tem lá também, e libera aos pouquinhos vários entregáveis assim, tá? Para renda, só para alinhar, seriam quatro entregáveis.

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** uma tela de renda fixa, mais duas de renda fixa para cada profissão e mais uma tela de renda variável, quatro entregáveis, mas a política de residência e renda,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** né, o contato ali do componente com a política, né, consultar o resultado da política e ter o end point para orquestrador poder chamar esse resultado também. Eh, e é isso.

  
  

### A transcrição foi encerrada após 00:31:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr