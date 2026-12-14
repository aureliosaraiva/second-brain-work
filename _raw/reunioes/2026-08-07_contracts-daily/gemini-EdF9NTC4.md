# **ð Observações**  

 ago. 7, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MDdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?usp=drive_web&tab=t.qets6fhcn5q) 

  
  

### **Resumo**

Atualização do backend alinhada com ajustes de interface e estratégias de infraestrutura para otimização de integração.  
  
**Atualização backend e funcionalidade**  
Tarefas de backend para rotas de assinatura foram finalizadas. Implementação de identificador de plataforma na funcionalidade de flag assegura consistência no cache durante o processo de distribuição.  
  
**Padronização visual e interface**  
Discrepâncias de layout foram identificadas na interface de gestão de documentos. A equipe decidiu contatar o suporte externo para esclarecer limites de customização visual e de nomes.  
  
**Infraestrutura e estratégias técnicas**  
A trava para criação de contratos de primeiro empréstimo foi removida. O desacoplamento de comunicação via Serviço de Fila Simples continua sendo desenvolvido dentro do épico atual.

  
  

### **Próximas etapas**

  - \[Renata\] Atualizar Feature Flag: Adicionar identificador de plataforma para manter a persistência do valor no cache durante a transição.
  - \[Renata\] Concluir Front end: Finalizar o desenvolvimento da tarefa e realizar a validação junto com Natan.
  - \[Natan\] Gravar Teste: Registrar em vídeo o teste de ponta a ponta até terça feira e compartilhar com Erika e o time de benefícios.
  - \[Natan\] Pesquisar Versionamento: Investigar opções de versionamento nas telas externas e verificar a necessidade de suporte técnico.
  - \[Renata\] Configurar Branding: Ajustar a identidade visual da conta de produção para corresponder aos padrões da marca.
  - \[Guilherme\] Criar Epico: Estruturar um novo épico para a atividade de integração bancária.
  - \[Maicon\] Ajustar Comunicacao SQS: Implementar mudanças no desacoplamento de comunicações e validar com as áreas de negócio.
  - \[A equipe\] Revisar Cards: Verificar todas as tarefas pendentes no quadro e garantir que contenham as descrições adequadas.
  - \[Guilherme Malinski\] Discutir alteracoes Click Sign: Abrir uma thread no canal do Slack entre Creditas e Click Sign para tratar das alteracoes observadas na interface. Compartilhar evidencias com a equipe da Click Sign para entender o impacto.
  - \[Natan Rodrigues De Oliveira, Renato Filippelli\] Listar documentos: Puxar a lista de documentos ativos e enviar no canal do grupo. Viabilizar a definicao de nomes mais amigaveis para os arquivos.
  - \[Henrique Luiz Sousa\] Criar card backlog: Adicionar um card no backlog referente a parametrizacao dos nomes de exibicao dos documentos. Priorizar o item para um momento futuro.

  
  

### **Detalhes**

  - **Conversa Inicial e Saúde**: O time iniciou a reunião com trocas de cumprimentos e conversas informais sobre saúde, com Renato Filippelli mencionando que estava se recuperando de um quadro de sinusite e rinite, o qual apresentou melhoras desde o dia anterior ([00:02:36](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.a2891kfhj17a)).
  - **Atualização do Backend**: Renata Dias Batista reportou o progresso nas duas tarefas de backend relacionadas às rotas de assinatura e ao orquestrador, confirmando que as correções após as revisões de código foram concluídas e que os testes finais estavam sendo executados para a entrega das atividades ([00:07:59](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.3ggagqf55mh0)). Renata esclareceu que três tarefas seriam fechadas em conjunto e que o desenvolvimento do frontend, sob responsabilidade de Cláudio, também estava em fase de conclusão ([00:09:30](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.wbx49tt0ntf9)).
  - **Implementação de Feature Flag**: Renata Dias Batista e Henrique Luiz Sousa discutiram a necessidade técnica de incluir um identificador de plataforma (platform ID) na Feature Flag para assegurar consistência no cache, evitando que usuários recebam valores diferentes durante o processo de rollout ([00:11:00](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.f49xuckx1vr1)).
  - **Status de Desenvolvimento Frontend**: Renata Dias Batista confirmou que a conclusão das tarefas de frontend estava prevista para ocorrer no mesmo dia, com Natan Rodrigues De Oliveira pronto para auxiliar na validação dos testes no ambiente de staging, caso necessário ([00:12:06](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.73kd0b2buwri)).
  - **Ajustes de Garantia FGTS e Layout**: Natan Rodrigues De Oliveira detalhou o progresso no ajuste do ID para o contexto de garantia do FGTS e relatou uma discrepância de layout na tela de gestão de documentos do Click Sign, onde o padrão de cores da Creditas não estava sendo aplicado corretamente ([00:12:59](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.9w5tc3yszb0z)). Natan planejou realizar testes fim a fim, abrangendo cenários de primeiro empréstimo, refinanciamento e garantia do FGTS, pretendendo compartilhar os resultados com Érica Miwa Takahama e o time de benefícios até terça-feira ([00:14:05](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.6wbcbbjf1t8t)).
  - **Investigação de Versionamento na Click Sign**: Henrique Luiz Sousa questionou a possibilidade de utilizar versionamento explícito na plataforma Click Sign para evitar que mudanças na experiência do usuário quebrassem a integração existente, e Natan Rodrigues De Oliveira concordou em pesquisar se seria necessário abrir um chamado de suporte para garantir a estabilidade ([00:15:12](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.mlryez7p2n3)).
  - **Padronização de Tokens e Layouts**: Erika Miwa Takahama levantou preocupações sobre a padronização do layout da Creditas em todas as telas da Click Sign, evitando a necessidade de ajustes manuais específicos para cada integração, enquanto Natan Rodrigues De Oliveira e Renata Dias Batista discutiram as limitações de permissão e configuração das contas de staging ([00:16:03](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.461ibjeknbqh)).
  - **Remoção de Regra no First Loan**: Maicon Barbosa Fiuza informou que a trava que impedia a criação de contratos de "primeiro empréstimo" com I\_Q havia sido removida e que a correção já estava implementada e testada nos ambientes ([00:18:19](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.mek9lhwitkhv)).
  - **Infraestrutura e Pequenas Evoluções**: Maicon Barbosa Fiuza atualizou o time sobre tarefas de infraestrutura, incluindo a necessidade de enviar o endereço do Gravan e realizar ajustes solicitados pela equipe bancária, confirmando que esses itens seriam organizados em um novo épico de trabalho ([00:19:24](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.au9xol4zqzkp)).
  - **Conectividade com Banco de Dados**: Maicon Barbosa Fiuza e Henrique Luiz Sousa abordaram a comunicação com o time de banco de dados sobre a infraestrutura da Fintech, destacando a necessidade de confirmar se os IPs de saída do cluster estavam devidamente liberados no cluster do Atlas ([00:20:18](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.ddzl4bvap33o)).
  - **Estratégia de Desacoplamento SQS**: Maicon Barbosa Fiuza e Henrique Luiz Sousa definiram que a estratégia para desacoplar a comunicação entre aplicações via SQS continuaria a ser desenvolvida dentro do épico atual, com a intenção de consultar a equipe de risco bancário após a definição da abordagem técnica ([00:21:27](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.ui1mrecpotk8)).
  - **Demonstração da Interface Click Sign**: Natan Rodrigues De Oliveira compartilhou a tela para demonstrar o fluxo de gestão de documentos no Click Sign, explicando que a interface apresentava uma lista sequencial onde múltiplos documentos podiam ser lidos e assinados de forma consolidada ([00:23:36](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.w0shcritsz5c)).
  - **Investigação de Configurações no Staging**: Renata Dias Batista demonstrou que as opções de customização no ambiente de staging estavam limitadas devido à ausência de recursos de personalização que já estavam ativos na conta de produção, o que explicava as diferenças visuais observadas ([00:31:28](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.4zjhmnz788hw)).
  - **Análise de Inconsistências Visuais**: O grupo analisou a interface exibida durante o compartilhamento de tela, observando cores e elementos de cabeçalho que não condiziam com o padrão visual da Creditas e investigando se esses comportamentos eram alteráveis via API ou restritos pelas configurações da Click Sign ([00:34:14](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.r5rvsgovw7gt)).
  - **Planejamento de Suporte e Comunicação**: Guilherme Malinski e os demais membros decidiram, após verificar as configurações no staging, que abririam um canal de comunicação com o suporte da Click Sign para esclarecer as possibilidades de customização da interface e reportar as inconsistências identificadas ([00:38:23](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.r5ztvoms8n8e)).
  - **Padronização de Nomenclatura de Documentos**: Renato Filippelli propôs a investigação de uma forma de customizar, via API, os nomes dos documentos exibidos na interface, substituindo identificadores internos por nomes mais amigáveis e contextuais para o cliente ([00:40:19](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.dyt9y0jzwetr)).
  - **Conclusão da Reunião**: Henrique Luiz Sousa sugeriu a criação de uma tarefa no backlog para tratar a nomenclatura dos documentos em um momento futuro, e, com o alinhamento concluído, o time encerrou a reunião ([00:41:47](https://docs.google.com/document/d/1wz-HgxrOyLpegh_Eaiu0MY2AUPnTBeKke6yEdF9NTC4/edit?ouid=108913238464406425154#heading=h.cc6950gj036l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-7QZ_Mj965MYr-DZttZxDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 7, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:02:36**

  

**Maicon Barbosa Fiuza:** E aí, Renato? Bom dia.

**Renato Filippelli:** Beleza. Да.

**Maicon Barbosa Fiuza:** Belezita.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia,

**Renata Dias Batista:** Ja.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** Ja.

**Renato Filippelli:** Yeah.

**Henrique Luiz Sousa:** E aí, pessoal, bom dia.

**Renato Filippelli:** Bom dia,

**Maicon Barbosa Fiuza:** E aí, Henrique? Bom

**Henrique Luiz Sousa:** Ja.

**Renata Dias Batista:** Bom dia.

**Maicon Barbosa Fiuza:** dia,

**Natan Rodrigues De Oliveira:** Bom dia, gente. Desculpa

**Renata Dias Batista:** Bom

**Renato Filippelli:** Boa

**Henrique Luiz Sousa:** Ja.

**Renato Filippelli:** tarde.

**Natan Rodrigues De Oliveira:** demora.

**Renata Dias Batista:** dia,

**Renato Filippelli:** Amizade não, a intimidade é uma desgraça, né?

**Natan Rodrigues De Oliveira:** Pois é, mano. Como é que você tá, Renato?

**Renato Filippelli:** Tô melhor,

**Natan Rodrigues De Oliveira:** Melhor

**Renato Filippelli:** mano. Tô tomando sinusite, né? Rinite sinusite. Mas desde ontem já tô melhor. Já só tampado aqui,

  
  

### **00:05:29**

  

**Maicon Barbosa Fiuza:** M.

**Natan Rodrigues De Oliveira:** que no muito ruim ess muito ruim,

**Renato Filippelli:** mas tá diminuindo.

**Natan Rodrigues De Oliveira:** mano.

**Renato Filippelli:** Aí eu tenho essas crises aí.

**Henrique Luiz Sousa:** Eh

**Renato Filippelli:** Quando vem, eu esqueço o que eu tenho. Parece que eu tô morrendo.

**Natan Rodrigues De Oliveira:** Eu

**Renato Filippelli:** Cada três, se meses mudou. O vento bateu do um pouco mais forte. Já era.

**Henrique Luiz Sousa:** Eh, sei como é sinusit não, mas rinite me quando M. Pega também, pelo amor de Deus, cara.

**Natan Rodrigues De Oliveira:** fui abençoado, mano. Não tem esse problema, não é?

**Henrique Luiz Sousa:** Bom demais, cara. Bom

**Natan Rodrigues De Oliveira:** Oxe,

**Renato Filippelli:** E quais você tem?

**Natan Rodrigues De Oliveira:** tá doido,

**Henrique Luiz Sousa:** demais.

**Renato Filippelli:** Que algum tem que ter?

**Natan Rodrigues De Oliveira:** cara. Cara, são poucos, viu? Tô falando sério.

**Renato Filippelli:** Ah,

**Natan Rodrigues De Oliveira:** Pessoa falando sério. A minha saúde é de ferro.

**Renato Filippelli:** é,

**Natan Rodrigues De Oliveira:** Falando

  
  

### **00:06:22**

  

**Renata Dias Batista:** É fazer crossfit, né, Renato?

**Natan Rodrigues De Oliveira:** sério.

**Renata Dias Batista:** Você fica aí no quarto escuro aí.

**Renato Filippelli:** é verdade. Tem que fazer o Cross City. Então é isso.

**Renata Dias Batista:** Eu acho que

**Renato Filippelli:** Agora tem o tem o novo nome,

**Natan Rodrigues De Oliveira:** Será que essa é a regra?

**Renato Filippelli:** né? Tem o novo, como chama? Com H, tipo a evolução do

**Natan Rodrigues De Oliveira:** Ixe, eu nunca vi esse

**Renato Filippelli:** Crossit.

**Maicon Barbosa Fiuza:** Deixa o Nat ver.

**Natan Rodrigues De Oliveira:** não.

**Maicon Barbosa Fiuza:** Não, gente, pelo amor de Deus, que já é da seita

**Natan Rodrigues De Oliveira:** Para,

**Renato Filippelli:** Evolução do

**Maicon Barbosa Fiuza:** já.

**Guilherme Malinski:** Esse esse aí não chegou aqui ainda não,

**Natan Rodrigues De Oliveira:** mano.

**Renato Filippelli:** Crossfit.

**Guilherme Malinski:** mano. No interior. Esse aí não chegou para cá ainda não.

**Natan Rodrigues De Oliveira:** É, deve ser uma coisa da capital,

**Guilherme Malinski:** Deve ser daí.

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** Não conheço aqui não.

**Henrique Luiz Sousa:** Crossfit tem, né,

  
  

### **00:06:59**

  

**Guilherme Malinski:** Crossfit tem.

**Henrique Luiz Sousa:** Gui?

**Guilherme Malinski:** Tem academia lá que aqueles equipamento tudo antigo lá, pesado para c\*\*\*\*\*\*.

**Henrique Luiz Sousa:** É, eu vi uma galera virando pneu lá no Serrone

**Guilherme Malinski:** É,

**Henrique Luiz Sousa:** lá.

**Guilherme Malinski:** mas lá tem um e tem um ali no centro também. Tem. Esses dois são os mais famosos daqui dos crossfish que tem. Pô, mano, pagar para correr na rua tá pago não.

**Natan Rodrigues De Oliveira:** Nossa, eu nunca ouvi falar desse Herox aí, mano.

**Maicon Barbosa Fiuza:** Parece Pokémon, né?

**Guilherme Malinski:** Kirox.

**Natan Rodrigues De Oliveira:** É, parece Pokémon, né?

**Renato Filippelli:** É isso. Nunca fiz, tá?

**Renata Dias Batista:** pela rinite,

**Henrique Luiz Sousa:** Vamos ver aqui.

**Renata Dias Batista:** a gente não vai perceber, né?

**Natan Rodrigues De Oliveira:** Oi, bom demais. Alguém manda aí hoje? Renato não quer fechar a semana não? Não tem.

**Renato Filippelli:** Não.

**Natan Rodrigues De Oliveira:** Vamos que vamos.

**Henrique Luiz Sousa:** Deixa comigo hoje aqui. Pera

**Renato Filippelli:** Ixe.

**Henrique Luiz Sousa:** aí,

  
  

### **00:07:59**

  

**Renato Filippelli:** Aí agora semana que vem vou ter que puxar uma então fica a dica,

**Maicon Barbosa Fiuza:** aí.

**Henrique Luiz Sousa:** fica a dica aí.

**Maicon Barbosa Fiuza:** Ok.

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** Eh, pera aí. Vamos lá. Ah, eu vou fazer um pouquinho diferente, tá? Eh, Renata, manda a bala aí.

**Renata Dias Batista:** Ah, vamos lá. Eu tenho essas duas do backend de andamento, que é a rota do Barra Assinatura e o Barro. Eh, ontem eh, os meninos me chamaram ali para conversar do orquestrador paraa gente poder alinhar ali a questão do do rollout para poder ver também o questão do dos PRs ali, né, que tava em p review. Eh,

**Henrique Luiz Sousa:** Так.

**Renata Dias Batista:** aí a gente conversou ali, apontaram algumas coisas, já fiz a correção, tô fazendo agora o último teste aqui para poder já liberar esse código mesmo e já já finalizar mesmo a a entrega desses dois.

**Henrique Luiz Sousa:** Tá bom. Aí da da do da adaptação do orquestrador ainda vai faltar essa aqui.

**Renata Dias Batista:** Essa aí é a pai, né, deles.

**Henrique Luiz Sousa:** Hum.

**Renata Dias Batista:** Então essa aí vai fechar junto.

  
  

### **00:09:30**

  

**Henrique Luiz Sousa:** Ah, vai fechar as três. Vai fechar as três juntas.

**Renata Dias Batista:** Isso. Uhum.

**Henrique Luiz Sousa:** Tá bom.

**Renata Dias Batista:** Tem uma história e as outras são pescas,

**Henrique Luiz Sousa:** E ah,

**Renata Dias Batista:** eu acho. São

**Henrique Luiz Sousa:** tá, tá bom.

**Renata Dias Batista:** tescas

**Henrique Luiz Sousa:** Não tinha reparado. Fala aí,

**Renato Filippelli:** Essas são as a é tem mais alguma ou são só essas

**Henrique Luiz Sousa:** Renato.

**Renato Filippelli:** mesmo?

**Renata Dias Batista:** do do backend. Sóquestrado.

**Renato Filippelli:** Ah, do backend.

**Renata Dias Batista:** É,

**Renato Filippelli:** Mas mas aí tem do front,

**Renata Dias Batista:** aí tem isso,

**Renato Filippelli:** né?

**Renata Dias Batista:** tem uma do front que o Cláudio já tá acabando de desenvolver aqui. E aí eu já entrego essas duas e já já vou testando as a outra validando,

**Henrique Luiz Sousa:** Mas a do front não tem,

**Renata Dias Batista:** né?

**Henrique Luiz Sousa:** não tem card para ela.

**Renata Dias Batista:** Tem na para mim aqui tá

**Henrique Luiz Sousa:** Ah, tá. Não deve est com os Hum.

**Renata Dias Batista:** aparecendo.

  
  

### **00:10:16**

  

**Renata Dias Batista:** Ah,

**Henrique Luiz Sousa:** Será que Vamos ver aqui.

**Renata Dias Batista:** não deve tá meu nome. É,

**Maicon Barbosa Fiuza:** apareceu no pequeninho,

**Renata Dias Batista:** não tá meu nome não.

**Henrique Luiz Sousa:** Ah, tá.

**Maicon Barbosa Fiuza:** né?

**Henrique Luiz Sousa:** Você não deu assign nelas, né?

**Renata Dias Batista:** É,

**Henrique Luiz Sousa:** Aqui.

**Renata Dias Batista:** deixa eu colocar aqui para mim.

**Henrique Luiz Sousa:** Essa aqui indui.

**Renata Dias Batista:** Coloquei,

**Henrique Luiz Sousa:** Colocou.

**Renata Dias Batista:** coloquei. Ela só faltou meu nome ali.

**Henrique Luiz Sousa:** E essa? E tem mais uma pendente ainda. Essa

**Renata Dias Batista:** Aí essa ali já é a entrega mesmo que já vai ser,

**Henrique Luiz Sousa:** aqui.

**Renata Dias Batista:** sei lá, a gente vê ali como é que vai fazer rollout para poder eh e e aos poucos, né, habilitar na Ferf e tudo mais.

**Henrique Luiz Sousa:** Uhum. Tá bom. Tá.

**Renata Dias Batista:** E aí, só uma coisa que a gente eh os meninos olharam ontem e tudo mais, que foi a questão da Future Flag, que hoje a gente passa só o tru falso, né, Renato?

  
  

### **00:11:00**

  

**Renata Dias Batista:** E aí eles falaram que tem que passar um um ID na Future Flag para poder quem tiver no meio do caminho não se não não na hora que que pesquisar de novo não não se perder dar um valor diferente do que deu no começo. Então eh passando o plataforma ID ali, quando for de novo, ele vai ter o mesmo valor que que ele olhou das outras vezes no no hat.

**Henrique Luiz Sousa:** M.

**Renata Dias Batista:** Então ele vai manter aquele fluxo, sabe? quando for virando aos poucos ali. Ele falou, esse falando que é muito mais eh uma questão de voltar, tipo tava 50% volta para 30 do que para ir evoluindo, mas só mesmo para ter uma garantia ali a mais na no rollout

**Renato Filippelli:** Tá. Isso seria nessa atividade aí que o Henrique tá mostrando.

**Henrique Luiz Sousa:** fica nessa daqui,

**Renata Dias Batista:** na na do back enda, é só alterar a fature flag, né?

**Henrique Luiz Sousa:** tá?

**Renata Dias Batista:** É do jeito que eu uso ela aqui vai ser igual.

**Henrique Luiz Sousa:** Tá, a ideia é adicionar um ID para que para que bata no cash da da Future Flag e receba a mesma

**Renata Dias Batista:** mesmo retor.

**Henrique Luiz Sousa:** resposta,

**Renata Dias Batista:** É

**Henrique Luiz Sousa:** tá bom?

  
  

### **00:12:06**

  

**Renata Dias Batista:** isso.

**Henrique Luiz Sousa:** Tá, essas duas aqui tão já estão em em code review. Tem não tem mais nenhum ponto, né? A tendência é tá pode ter algum comentário ainda,

**Renata Dias Batista:** Não,

**Henrique Luiz Sousa:** mas já vai pro

**Renata Dias Batista:** não. Eh, eu acredito que não tenha mais não,

**Henrique Luiz Sousa:** merg.

**Renata Dias Batista:** que a gente já passou por tudo. Uhum. Eu

**Henrique Luiz Sousa:** H e ah, tá. E aí, essa a que você tá fazendo agora de de que o Ah, é a de fronte que você tá fazendo agora, você tem expectativa já de concluir como que

**Renata Dias Batista:** acredito que hoje já dá para concluir,

**Henrique Luiz Sousa:** tá,

**Renata Dias Batista:** porque já tá, já vai chamar as rotas ali direitinho, então acredito que não demore não.

**Henrique Luiz Sousa:** tá? Aí você vai fazer um teste full no

**Renata Dias Batista:** E aí o Natan também já Isso. E o Natan também já passou pelas telas,

**Henrique Luiz Sousa:** instage.

**Renata Dias Batista:** né? Qualquer coisa ele já consegue dar um apoio ali se travar aqui.

**Henrique Luiz Sousa:** Boa, boa. Beleza.

  
  

### **00:12:59**

  

**Henrique Luiz Sousa:** Ã, só pra gente ir na sequência, Natan.

**Natan Rodrigues De Oliveira:** Boa. Eh, eu tô no processo, eu tô no processo de ajustar o ID ali. Tem um último PR component por

**Henrique Luiz Sousa:** Угуm.

**Natan Rodrigues De Oliveira:** consignado no contexto ali do FGTS, da garantia do FGTS, né? E aí eu abri um outro card eh ali embaixo, o 283, para fazer um ajuste no layout, tá? Eu tava com dúvida na questão do layout, mas parece que a Click mesmo alterou, né? Como é que funciona ali o layout? Antes a gente carregava a tela dos documentos, todos os documentos apareciam, o cliente scrollava para ler tudo, tal, mas parece que eles colocaram uma tela anterior de gestão desses documentos. Então você consegue separar, né, ter todos os documentos separados, tem o status do documento, se já foi assinado ou não, se já foi visto ou não por aquele usuário. Então mudou um pouquinho ali. Eu tava achando que era algum erro, mas parece que não. Aí só tem um ajuste para fazer na questão da cor mesmo. Parece que a gente tá carregando o default da Click Sign que tá tudo laranja ali.

  
  

### **00:14:05**

  

**Natan Rodrigues De Oliveira:** Aí eu só vou tentar ver como é que faz o ajuste pra gente colocar o layout da Creditas.

**Henrique Luiz Sousa:** Угуm.

**Natan Rodrigues De Oliveira:** Eh, com isso eu já consigo ali rodar um um teste fim a fim. Eh, eu vou gravar a tela ali, tá? No no mais tardar terça-feira, depois de fazer todos os ajustes, para ver se tá tudo certinho, tudo dentro do lugar. Aí eu mando ali paraa Érica, eu vou mandar pro time de benefícios também, o Gui, para dar uma uma uma bisolhada e eh testar os três cenários principais, né, que é o cenário first long, que a gente já conhece, mas tem o cenário de refinanciamento também, que muda alguns textos ali. E o novo cenário que eu nunca testei, que é da garantia FGTS, tá? Garantindo esses três, a gente já consegue ir habilitando ali testes AB em produção na semana que vem.

**Henrique Luiz Sousa:** Beleza. Uma uma dúvida rápida. Eh, a gente não tem nenhum tipo de versionamento nessas telas para que a gente fique mais protegido de alterações do lado da Click Sign, que é bem ruim essa eles mudarem a experiência e quebrar o nosso quebrar o que a gente tem, né?

  
  

### **00:15:12**

  

**Henrique Luiz Sousa:** Eu não sei se eles permitem um uma versão explícita, alguma coisa assim pra gente utilizar.

**Natan Rodrigues De Oliveira:** Pô, eu não conheço. Mas não, mas assim, essa mudança não quebra não. Era mais uma quebra de expectativa que a gente tem, né? A gente tava achando que ia ter uma tela,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** uma tela que já iria direcionar para os documentos, mas tem uma tela anterior que vai fazer a gestão desses documentos, mas eu não conheço não, tá? Eu posso dar uma

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** pesquisada.

**Henrique Luiz Sousa:** Acho que vale a gente pesquisar e até abrir um chamado com eles para garantir que não vai quebrar o que a gente tá apresentando pro cliente, né? Então, se tem uma evolução,

**Natan Rodrigues De Oliveira:** Uhum.

**Henrique Luiz Sousa:** o o correto, o caminho correto é a gente eh decidir se vai partir para ela ou não. E se se escolhemos partir, vamos testar primeiro, né? Então, mas é uma depois você me avisa e aí qualquer coisa a gente abre uma

**Natan Rodrigues De Oliveira:** Tá boa.

**Henrique Luiz Sousa:** trades. Fala aí,

**Natan Rodrigues De Oliveira:** Ja.

  
  

### **00:16:03**

  

**Erika Miwa Takahama:** Eh,

**Henrique Luiz Sousa:** Érica.

**Erika Miwa Takahama:** acho que um ponto. Eu queria ver como que é essa tela para entender um pouco melhor como que fica a experiência, porque ela vai ser a primeira tela que vai abrir ali na no na no iframe, né, do da Click Science, pelo que eu tô entendendo. E aí depois que ele vai selecionar um documento pro contrato para assinar, tá? Mas aí tá,

**Natan Rodrigues De Oliveira:** Så

**Erika Miwa Takahama:** é, depois eu queria dar uma olhada. E aí acho que um outro ponto que eu fiquei em dúvida, não tem como padronizar para que todos os tipos de tokens da Click Signados da da para dar Creditas sem ter que ficar tela por tela, porque aí acho que é se tiver alguma outra alteração, a gente já fica seguro de que vai tá indo pro nosso token, né?

**Natan Rodrigues De Oliveira:** Então, eu entendo, eu entendo que todas as telas se adequam ao layout, inclusive pela experiência do SMS e o e-mail, todas as telas ali já estão dentro do layout, só a questão do frame aí,

**Henrique Luiz Sousa:** Okay.

**Natan Rodrigues De Oliveira:** eu não sei se tem uma alguma diferença entre a configuração do do wireframe que a gente tá usando hoje lá no edit e configuração para telas via link, né?

  
  

### **00:17:10**

  

**Natan Rodrigues De Oliveira:** embeded link que a gente usa por fora, tá? Mas é, esse é um dos pontos que eu vou pesquisar pra gente ter certeza ali.

**Renata Dias Batista:** Eh, o Nathan já comentou isso comigo, né? E aí eu fui dar uma olhada, eh, para poder ver se tinha alterado ou não. Eh, antes da gente tava com esse problema, inclusive no e-mail, né, no no link. Então, eu acredito que seja uma questão única entre os dois. Eh, lá na nossa conta de stage, eh, eu fui no menu de personalizar e tá para poder comprar. Então, provavelmente nessa nessa eh conta de staging, a gente não tem mais essa essa feiture, essa esse essa coisa aí paga, sabe, para poder personalizar. Aí eu dei uma olhadinha de produção ainda, tá? Aí tem que conferir de quem que é a conta. M. né? O nome de quem? Alguma coisa assim para para conferir ess eh a nossa assinatura mesmo no pacote que a gente tem.

**Natan Rodrigues De Oliveira:** Boa. Vou ver isso também. Eh, Érica, se você quiser, eu posso puxar um um pós dele mesmo aqui pra gente ver.

  
  

### **00:18:19**

  

**Natan Rodrigues De Oliveira:** Eu te apresento a tela, tá?

**Erika Miwa Takahama:** Pode ser.

**Natan Rodrigues De Oliveira:** M.

**Erika Miwa Takahama:** Beleza.

**Henrique Luiz Sousa:** Boa. Ô Renato tinha levantado a mão já. Tudo certo também. Boa. Vamos lá. Opa, Maicon.

**Maicon Barbosa Fiuza:** Pá, boa. Tem aquele ali em Ry. Pode mandar esse cara para Andon, por favor. Esse daí,

**Henrique Luiz Sousa:** Esse aqui

**Maicon Barbosa Fiuza:** isso,

**Henrique Luiz Sousa:** M.

**Maicon Barbosa Fiuza:** esse cara aí era uma um uma trava que a gente tinha aqui que não tava permitindo criar first low com IQ, né? Aí a gente viu que não fazia muito sentido mais essa regra. A gente tirou ela, aí já tá funcionando. Só que esse cara ontem o Git tinha dado uma caída, né, nas actions, aí só consegui subir ele pra produção agora de manhã, mas já tá nos dois ambientes e testado

**Henrique Luiz Sousa:** Beleza.

**Maicon Barbosa Fiuza:** já.

**Henrique Luiz Sousa:** Eh, pedi para vocês só eh darem uma revisada nos cards que estão sem descrição e

  
  

### **00:19:24**

  

**Maicon Barbosa Fiuza:** Uhum.

**Henrique Luiz Sousa:** preencher, por favor. Eu sei que tá don, né?

**Maicon Barbosa Fiuza:** Isso.

**Henrique Luiz Sousa:** Beleza.

**Maicon Barbosa Fiuza:** Boa. Aí tem esse uing ali no pequenas evoluções. Ele é o primeiro referente a aquele ajuste que a gente tem que fazer de

**Henrique Luiz Sousa:** Uhum.

**Maicon Barbosa Fiuza:** começar a mandar o endereço lá do Gravan, né, do AS.

**Henrique Luiz Sousa:** Uhum.

**Maicon Barbosa Fiuza:** Aí eu vou mandar ele para stage agora para testar e tando tudo certo, já subi ele.

**Henrique Luiz Sousa:** Tá.

**Maicon Barbosa Fiuza:** Aí ontem o IBAN devolveu ali a devolutiva do que a gente tinha mapeado ali para fazer no banquinho. Ele pediu só alguns ajustes, pediu pra gente colocar uma flag também quando for subir. Aí eu já fiz esse ajuste no plano de desenvolvimento, né? E vou gerar as tesques aí para fazer essa parte do banquinho também.

**Henrique Luiz Sousa:** Beleza. Ô Gui,

**Maicon Barbosa Fiuza:** Tá

**Guilherme Malinski:** Pode

**Henrique Luiz Sousa:** a gente vai ter um épico para esse para essa atividade aqui.

  
  

### **00:20:18**

  

**Guilherme Malinski:** falar.

**Henrique Luiz Sousa:** Acho que faz sentido separar do do Pequenas Evoluções,

**Maicon Barbosa Fiuza:** com

**Henrique Luiz Sousa:** que você acha?

**Guilherme Malinski:** Ah, vai sim. Beleza. Vou criar ele aqui. Eu vou rodar skill aqui.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Já já vinculo ela nesse nesse spike que o que o M puxou.

**Henrique Luiz Sousa:** Beleza. Valeu.

**Maicon Barbosa Fiuza:** eu abri o chamado lá com time de Fation, o pessoal respondeu. Eu acho que o Rafa Léel até deu uma olhada lá para onde tava a questão do Mongo, né?

**Henrique Luiz Sousa:** Mhm.

**Maicon Barbosa Fiuza:** Ele só pediu para confirmar lá com outro time. Acho que eu time de database, mas aparentemente não seria um problema a gente estar utilizando o banco que tem a gente tem hoje em dia estando na FTEC. Então acho que é coisa boa.

**Henrique Luiz Sousa:** Boa. É, eu, ele falou que precisa revisar os IPs de saída do cluster da Fintex,

**Maicon Barbosa Fiuza:** Угу.

**Henrique Luiz Sousa:** se tão liberados lá no no cluster da Atlas, tá? Então, eh, ele falou que não teria problema, mas acho que tem que tem que ter essa liberação.

  
  

### **00:21:27**

  

**Henrique Luiz Sousa:** Aí, eh, eu fiquei na dúvida se a o a galera que ele marcou lá naquela pergunta se são eles quem vão fazer essa verificação. Mas só a gente ficar de olho para para já garantir isso ou de repente ter que abrir um, se precisar abrir outro chamado.

**Maicon Barbosa Fiuza:** Boa. Aí eu tava pensando em talvez fechar esse Spike,

**Henrique Luiz Sousa:** Boa.

**Maicon Barbosa Fiuza:** mas já abri uma tarefa que tem um ponto que o Natan falou que é bem interessante, que é da gente parar de se comunicar, né, por por SKS ali com as outras aplicações, né, que até o a questão que o o Aer tinha comentado,

**Henrique Luiz Sousa:** M.

**Maicon Barbosa Fiuza:** né? Eu acho que daria para ter uma tarefa já pra gente quebrar essa comunicação do banquinho, né, que a gente tem de SQS e já tá desacopado nessa parte,

**Henrique Luiz Sousa:** Tá,

**Maicon Barbosa Fiuza:** né, para tá certo.

**Henrique Luiz Sousa:** mas aí é,

**Maicon Barbosa Fiuza:** Um K fica no

**Henrique Luiz Sousa:** você acha que não faria parte do Spike ainda a gente já definir a estratégia que vai

**Maicon Barbosa Fiuza:** lugar.

**Henrique Luiz Sousa:** seguir? Já tá, já tá claro o que o que nós temos que fazer.

  
  

### **00:22:29**

  

**Maicon Barbosa Fiuza:** É, eu acho que vale mais.

**Henrique Luiz Sousa:** É,

**Maicon Barbosa Fiuza:** Faz sentido. Faz sentido.

**Henrique Luiz Sousa:** boa, boa. Então, acho que ainda mantém nesse nesse spike, né, até a gente ter bem bem definido qual vai ser a nossa estratégia. E aí esse ponto pode a gente pode precisar lá do pessoal do banquinho, eh, de lá, não sei bem, é banking, né? É risk banking. E a gente precisa vai precisar talvez bater um papo com eles quando a gente tiver essa estratégia definida. Aí sim a gente parte pra para um pro card. Boa.

**Maicon Barbosa Fiuza:** Boa.

**Henrique Luiz Sousa:** Beleza. Alguém tem mais algum ponto, galera? Acho que de daily fechou, né?

**Maicon Barbosa Fiuza:** Acho que sim.

**Henrique Luiz Sousa:** Boa. Então, eh, além disso, alguém tem mais alguma coisa? Dúvidas, bloqueios, reclamações, frustrações, elogios? Fiquem à vontade aí também.

**Natan Rodrigues De Oliveira:** Só um ponto aqui.

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** Érica, você quer ficar no póstil pra gente ver a tela?

  
  

### **00:23:36**

  

**Natan Rodrigues De Oliveira:** Beleza.

**Erika Miwa Takahama:** Pode ser.

**Natan Rodrigues De Oliveira:** Aí quem quiser ficar

**Erika Miwa Takahama:** M.

**Maicon Barbosa Fiuza:** É que eu sou curioso.

**Natan Rodrigues De Oliveira:** também

**Henrique Luiz Sousa:** Boa. Manda a bala aí, Nat.

**Renato Filippelli:** Todo mundo gosta de você,

**Natan Rodrigues De Oliveira:** tá forte,

**Renato Filippelli:** vai ficar todo

**Natan Rodrigues De Oliveira:** tá? Aspas forte, ó. mandar a tela aqui. tão vendo todo o meu browser, né? Então, ó, eu vou abrir aqui um contrato para

**Renato Filippelli:** Tô tô vendo o WhatsApp.

**Natan Rodrigues De Oliveira:** visualizar

**Renato Filippelli:** Tô brincando. Eu já fiz essa piada. Erika deve tá de nova para

**Natan Rodrigues De Oliveira:** aqui. Eh, então, realmente essa é a primeira tela que aparece também pela experiência. A, a que eu tô abrindo pelo e-mail, tá? Mas a experiência é exatamente a mesma. É que eu não queria rodar um contrato agora, mas a gente tem a primeira tela aqui. Pera aí, gente, tô perdido.

  
  

### **00:24:39**

  

**Natan Rodrigues De Oliveira:** Aqui a gente tem essa primeira tela certinho lá pelo edit, né? Quando eu clico em assinar contrato, não vem mais para essa tela de documentos que todos os documentos ficavam aqui. É uma experiência antiga. Eu tô falando isso, eu tô assumindo isso, na verdade, que é uma experiência antiga da ClickSign. Isso realmente acontecia tanto pro e-mail, SMS, eh, que a gente tinha, né? Agora tá aparecendo essa primeira tela aqui com os documentos listado, com esse menuzinho aqui, né? Meio que uma pipeline aqui, né? Uma uma coisa sequencial. Aí o cliente pode acessar cada documento separado para ler os documentos e pode assinar todos aqui embaixo. Aí eu tava achando que era algo só de web, né? Mas quando a gente troca aqui para para mobile também fica a mesma experiência, o menuzinho aqui e tal e os documentos aqui aparecendo, né?

**Renato Filippelli:** Deixa só furar a fila.

**Natan Rodrigues De Oliveira:** Aí só manda aí,

**Renato Filippelli:** Desculpa, gente, mas desde quando eu comecei a mexer em V3 já tava assim,

**Natan Rodrigues De Oliveira:** manda aí,

  
  

### **00:25:37**

  

**Renato Filippelli:** tá, Natã? Aí só trazendo.

**Natan Rodrigues De Oliveira:** então não faz eh faz um tempinho que tá assim mesmo, tá?

**Renato Filippelli:** Tá bom.

**Natan Rodrigues De Oliveira:** Mas eh bom ponto, não sei se se a V1 é diferente,

**Renato Filippelli:** Eu fiz bastante teste V1,

**Natan Rodrigues De Oliveira:** né? Pode ser que seja isso também, né?

**Renato Filippelli:** V3 e toda vez que mudava a forma, a origem, né, ele muda o layout. Mudava o layout, sim. Yeah.

**Natan Rodrigues De Oliveira:** Ah, então beleza. Então deve ser isso

**Renata Dias Batista:** Eh, eu acho que quando aparece só um documento é que ele mostra direto,

**Natan Rodrigues De Oliveira:** mesmo.

**Renata Dias Batista:** sabe? Se não for um documento só, aí ele mostra a opção de ler.

**Erika Miwa Takahama:** Eu ia perguntar isso.

**Renata Dias Batista:** Eu acho que essa também acho que isso também tá confundindo.

**Erika Miwa Takahama:** S.

**Natan Rodrigues De Oliveira:** Não, eu eu vi eu eh eu lembro que quando eu tava testando autoe equity esteira

**Renata Dias Batista:** Não.

**Natan Rodrigues De Oliveira:** antiga, que era um documento só antes da gente fazer a migração, já com a V3 também aparecia um documento aqui só, se eu não tô enganado,

  
  

### **00:26:23**

  

**Renata Dias Batista:** É porque os últimos testes que eu fiz,

**Natan Rodrigues De Oliveira:** tá?

**Renata Dias Batista:** como eu já tinha passado por essa tela, eh, aparecia só tipo assim, não conseguimos carregar esse esse contrato porque o jeito que eu tava gerando lá, sabe? Eu não tava conseguindo testar direito, mas aí eu suprego, né, porque tava aparecendo, mas nesse caso quando era só um, quando era mais de um, eles tinham que clicar em um para poder aparecer esse erro que não ia conseguir cadastrar.

**Natan Rodrigues De Oliveira:** Boa.

**Renata Dias Batista:** Yeah.

**Natan Rodrigues De Oliveira:** Mas tem esse um ponto também que a partir de agora a gente vai ter CCB Mã, então obrigatoriamente a gente vai ter mais de de um. Então provavelmente essa tela aqui meio que se torna padrão aqui da nossa jornada aí. Yeah.

**Henrique Luiz Sousa:** Quando você,

**Natan Rodrigues De Oliveira:** Quando eu quando eu clico aqui,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** eu consigo carregar aquela mesma tela, né? Essa mesma experiência aqui. Deixa eu voltar paraa web rapidinho.

**Henrique Luiz Sousa:** Ô, ô, Natã, rapidinho só. Como que a gente faz a customização dessas telas?

**Natan Rodrigues De Oliveira:** Hum.

**Henrique Luiz Sousa:** A gente faz, eles dão os parâmetros para customizar ou a gente faz o overhide de CSS?

  
  

### **00:27:14**

  

**Natan Rodrigues De Oliveira:** Eu não faço ideia. Eu não faço ideia.

**Renata Dias Batista:** Eh,

**Natan Rodrigues De Oliveira:** Ô Renato,

**Renata Dias Batista:** a tela a tela de Wigit já é elice que manda pra gente pronta.

**Natan Rodrigues De Oliveira:** você consegue?

**Henrique Luiz Sousa:** Não.

**Renata Dias Batista:** Então, a gente não mexe nelas,

**Natan Rodrigues De Oliveira:** A gente só

**Renata Dias Batista:** a não ser eh alt botão,

**Henrique Luiz Sousa:** Ah,

**Natan Rodrigues De Oliveira:** invoca.

**Renata Dias Batista:** algumas coisas assim,

**Henrique Luiz Sousa:** tá.

**Renata Dias Batista:** a gente consegue

**Henrique Luiz Sousa:** Tipo,

**Renata Dias Batista:** mexer.

**Henrique Luiz Sousa:** esse e esse iconezinho creditas em cima aí não foi a gente que colocou, já tava assim.

**Renata Dias Batista:** Esse eu acho que é nosso. E acho que tá quebrado, tá? Ele é do cantinho,

**Erika Miwa Takahama:** Mas ele não era com esse fundo verde.

**Renata Dias Batista:** não é? Sem fumar.

**Erika Miwa Takahama:** Mas é porque esse aqui você, Natã, você eh acessou pelo e-mail também, né?

**Natan Rodrigues De Oliveira:** Sim, mas é essa mesma experiência,

**Erika Miwa Takahama:** Você falou:

**Natan Rodrigues De Oliveira:** tá?

**Erika Miwa Takahama:** "Ah,

  
  

### **00:27:57**

  

**Natan Rodrigues De Oliveira:** pelo edit no e-mail aparece isso

**Erika Miwa Takahama:** no e-mail eu também tenho esse header." Ué, é porque eu ia eu ia falar que talvez esse header não era nosso,

**Natan Rodrigues De Oliveira:** aqui

**Erika Miwa Takahama:** mas será que é? F Não lembro dele.

**Renato Filippelli:** Não é, acho que é o layout da Click Sign.

**Erika Miwa Takahama:** Tá assim. É.

**Renato Filippelli:** A gente consegue ajustar algumas coisas.

**Natan Rodrigues De Oliveira:** consegue.

**Renato Filippelli:** Deve ser alguma configuração no na conta específica, sabe?

**Natan Rodrigues De Oliveira:** Eu só não sei, só não sei onde tá aí aqui aparece esse visto aqui, sabe? Tem toda uma gerenciamento.

**Erika Miwa Takahama:** Eh, uma dúvida, Natã, quando você clica nesse documento,

**Natan Rodrigues De Oliveira:** Hum.

**Erika Miwa Takahama:** assina e aí no final ele retorna para essa tela e aí você tem que assinar o segundo documento. É isso, né?

**Natan Rodrigues De Oliveira:** Vamos testar aqui. Dá para assinar todos? Vamos testar assinar. Não, aqui aparece só todos.

**Erika Miwa Takahama:** Ah, tá. É uma assinatura só e vai pro tudo os três,

  
  

### **00:28:50**

  

**Natan Rodrigues De Oliveira:** É.

**Erika Miwa Takahama:** tá?

**Henrique Luiz Sousa:** Aí tem um botãozinho de navegação em cima aí entre os

**Natan Rodrigues De Oliveira:** É,

**Henrique Luiz Sousa:** documentos.

**Natan Rodrigues De Oliveira:** ó.

**Henrique Luiz Sousa:** As chances da pessoa ver o primeiro e clicar e assinar todos é gigantesca.

**Erika Miwa Takahama:** M.

**Natan Rodrigues De Oliveira:** Antigamente,

**Henrique Luiz Sousa:** Aí

**Natan Rodrigues De Oliveira:** antigamente não tinha nem esse botão,

**Renato Filippelli:** Já

**Natan Rodrigues De Oliveira:** eu acho. Era só pelo pelo scroll mesmo, sabia?

**Henrique Luiz Sousa:** é, mas as chan da pessoa assinar todos sem nem ler nada também é grande,

**Renato Filippelli:** fica a dica de qual documento dá para colocar uma fotinha feliz

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** É.

**Renato Filippelli:** só no primeiro documento. Brincadeira, não falei isso, tá gente?

**Erika Miwa Takahama:** Eh, você consegue eh fazer a visão celular, por favor? E aí clica em no documento. Se clicar em assinar todos,

**Natan Rodrigues De Oliveira:** Pokémon.

**Erika Miwa Takahama:** ele já abre o documento ou ele só assina?

**Natan Rodrigues De Oliveira:** Eu acho que ele só assina, tá?

**Erika Miwa Takahama:** Ah, nossa.

  
  

### **00:29:43**

  

**Natan Rodrigues De Oliveira:** Você você quer que eu clique agora ou você quer ver o documento?

**Erika Miwa Takahama:** Eh, ah, será que tá difícil de ver? Calma aí, deixa eu dar um zoom aqui. E aí, quando como que eu faço para ver os outros documentos? Quando eu tô na em um já naquela tela que você tava antes?

**Renato Filippelli:** M.

**Erika Miwa Takahama:** Yeah.

**Renato Filippelli:** Tem setinha lá lá em cima, ó. Isso. As três potões.

**Erika Miwa Takahama:** Ah,

**Renato Filippelli:** Não,

**Natan Rodrigues De Oliveira:** Não, pera aí. Ah, tem aqui,

**Henrique Luiz Sousa:** embaixo.

**Natan Rodrigues De Oliveira:** aqui embaixo.

**Erika Miwa Takahama:** ah, tá.

**Natan Rodrigues De Oliveira:** É

**Erika Miwa Takahama:** Não,

**Renato Filippelli:** a Érica já vai já vai mudar mandar lá para Click uma melhoria de

**Erika Miwa Takahama:** mudou bastante.

**Natan Rodrigues De Oliveira:** aqui.

**Henrique Luiz Sousa:** Ja.

**Erika Miwa Takahama:** Nossa,

**Renato Filippelli:** experiência.

**Erika Miwa Takahama:** mudou muito no que a gente tinha antes. Que que esse clique aí aí?

**Natan Rodrigues De Oliveira:** Nossa, não sei, não faço ideia.

  
  

### **00:30:29**

  

**Henrique Luiz Sousa:** Vai resumir o contrato para você.

**Natan Rodrigues De Oliveira:** Ah, será?

**Renato Filippelli:** Recomendamos você não pegar,

**Natan Rodrigues De Oliveira:** Caramba.

**Erika Miwa Takahama:** contrar.

**Renato Filippelli:** pois está passando o seu limite.

**Henrique Luiz Sousa:** Encontramos uma taxa melhor para você.

**Erika Miwa Takahama:** Nossa, ele resumiu o contrato.

**Natan Rodrigues De Oliveira:** condições financeira,

**Erika Miwa Takahama:** Tipo isso.

**Natan Rodrigues De Oliveira:** pagamento.

**Henrique Luiz Sousa:** Ah, que

**Natan Rodrigues De Oliveira:** Caramba.

**Henrique Luiz Sousa:** legal.

**Erika Miwa Takahama:** Caramba.

**Renato Filippelli:** Deve dar para ativar, desativar,

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** talvez. Quer dizer, espero que dê,

**Erika Miwa Takahama:** É, seria interessante. Deixa eu tirar um print só aqui.

**Natan Rodrigues De Oliveira:** tá?

**Erika Miwa Takahama:** Tire,

**Renato Filippelli:** Aí quando tem no ID é de fato essa telinha dentro do do é

**Erika Miwa Takahama:** tirei.

**Renato Filippelli:** um viw, a gente renderiza ou na ou é coisa

**Natan Rodrigues De Oliveira:** Ô Renato,

**Renato Filippelli:** diferente?

**Natan Rodrigues De Oliveira:** eu tenho quase certeza que é todo igual, tirando aqui essas cores, né, que que não tão não tão com o nosso layout, como eu falei, mas aí eu posso rodar hoje à tarde, eu faço um videozinho e manda para vocês, tá?

  
  

### **00:31:28**

  

**Erika Miwa Takahama:** Boa. preocupada com esse header

**Natan Rodrigues De Oliveira:** pelo manda aí.

**Renata Dias Batista:** Deixa eu só mostrar aqui uma coisinha. Deixa eu roubar a tela aqui. Ontem eu tinha olhado, ó lá, lá vem eu falar que na minha máquina tava diferente a ponta da minha água falar de também. Esse aqui é o o que a gente tem produção. Então a gente tem aqui, ó, na na no menu de API, ele tá assim. Aí quando eu fui ver ontem aqui no na questão de personalizar, tinha um um negocinho aqui, tipo, contrate isso, compre isso e aí parece que alguém já comprou. Aí aqui tava sem o fundo eh verde, eu acabei de colocar e tá vendo que o header tá diferente do do outro, então tem que voltar com a imagem que a gente tinha aqui. Então e aí essa essa aqui são praticamente as únicas eh configurações que a gente consegue fazer aqui para poder ficar com o nosso layout.

**Natan Rodrigues De Oliveira:** Bom,

**Renata Dias Batista:** Então só só esse aqui. Então esse aqui a gente vai conseguir mudar para ficar igual, tá? O de produção que é o certinho.

**Henrique Luiz Sousa:** Ah, tá. É a imagem de de Sand Poxon.

  
  

### **00:32:31**

  

**Renata Dias Batista:** É isso. E aí quem configurou deve ter configurado diferente.

**Henrique Luiz Sousa:** Tá.

**Renata Dias Batista:** Esse cor de fundo também não tava, mas aí agora já tá já tá. Eu vou trocar aqui. Aí a gente já fica com a com a experiência pelo menos essa parte certinha.

**Erika Miwa Takahama:** Mas Rê,

**Natan Rodrigues De Oliveira:** Go.

**Erika Miwa Takahama:** na quando era era a experiência pro iframe, a gente não tinha esse header verde, né, em cima ele não aparecia, pelo menos tava escondido.

**Renata Dias Batista:** Não, não era só esse negocinho aqui,

**Erika Miwa Takahama:** Tá.

**Renata Dias Batista:** ó. Só como é que fala isso aqui? O Isso.

**Henrique Luiz Sousa:** Logo

**Erika Miwa Takahama:** o logo,

**Renata Dias Batista:** Alô, só

**Erika Miwa Takahama:** mas a gente não tava usando o nosso header do do da do componente ao

**Renata Dias Batista:** alô.

**Erika Miwa Takahama:** invés desse da click.

**Renata Dias Batista:** Tava, mas tô falando na questão do do e-mail ali,

**Erika Miwa Takahama:** É, então,

**Renata Dias Batista:** ele aí a gente não tem, né? Ele abre o

**Erika Miwa Takahama:** ah, boa. No e-mail, OK,

  
  

### **00:33:14**

  

**Renata Dias Batista:** dele.

**Erika Miwa Takahama:** assim, mas no do iframe a gente continua não aparecendo esse e aparecendo o nosso,

**Renata Dias Batista:** Vou rodar aqui paraa gente

**Erika Miwa Takahama:** tá?

**Natan Rodrigues De Oliveira:** É, eu acho que vale a pena a gente

**Erika Miwa Takahama:** Beleza.

**Renata Dias Batista:** conferir.

**Natan Rodrigues De Oliveira:** rodar.

**Renata Dias Batista:** Deixa eu parar aqui que enquanto demora um tiquinho para rodar. Você pode apresentar aí de novo, Nat.

**Natan Rodrigues De Oliveira:** Não, acho que aqui já foi. Aqui já

**Erika Miwa Takahama:** Se você conseguir ver naquela primeira tela do do dos documentos,

**Natan Rodrigues De Oliveira:** foi.

**Erika Miwa Takahama:** né, a lista se dá para trocar aquele o token da cor do texto que tá lá meio roxo mesmo. Eu não sei se era isso que você tava falando, que tava

**Natan Rodrigues De Oliveira:** Deixa eu, deixa eu compartilhar aqui de

**Erika Miwa Takahama:** antes.

**Natan Rodrigues De Oliveira:** novo. Aonde, Erica?

**Erika Miwa Takahama:** É na tela anterior, onde tem a lista dos documentos.

**Natan Rodrigues De Oliveira:** Hã?

**Erika Miwa Takahama:** Ainda não carregou. Carregou.

**Natan Rodrigues De Oliveira:** Sim. Aqui carregou.

  
  

### **00:34:14**

  

**Erika Miwa Takahama:** Ah, ah, agora foi.

**Natan Rodrigues De Oliveira:** Oi.

**Erika Miwa Takahama:** Foi. Eh, esse aqui tá escrito três documentos.

**Natan Rodrigues De Oliveira:** Tá.

**Erika Miwa Takahama:** E aí o código do documento,

**Natan Rodrigues De Oliveira:** Uhum.

**Erika Miwa Takahama:** acho que ele tá tipo um beringjela, um roxinho, não é? Um vermelho, não sei.

**Natan Rodrigues De Oliveira:** Aqui, né?

**Erika Miwa Takahama:** Eh, só pra gente ver se consegue mudar também essa cor que não é nossa, né?

**Natan Rodrigues De Oliveira:** Hum. Pelo que a a Renata mostrou,

**Erika Miwa Takahama:** Parece que não, né?

**Natan Rodrigues De Oliveira:** parece que não, porque dá pra gente dá pra gente trocar o logo,

**Erika Miwa Takahama:** Aí

**Natan Rodrigues De Oliveira:** a cor do botão e a cor do texto do botão, mas aqui eu não

**Erika Miwa Takahama:** aí também não tá facilitando pra gente.

**Natan Rodrigues De Oliveira:** vi.

**Erika Miwa Takahama:** Pô, que

**Maicon Barbosa Fiuza:** Parece que tipo tava preto antes.

**Erika Miwa Takahama:** isso?

**Maicon Barbosa Fiuza:** Aí quando clicou já f tipo o link já foi acessado que fica aquela

**Erika Miwa Takahama:** Ele ficou verde, né?

**Maicon Barbosa Fiuza:** cor zoado

  
  

### **00:34:59**

  

**Erika Miwa Takahama:** Depois aí é

**Maicon Barbosa Fiuza:** demais.

**Erika Miwa Takahama:** f\*\*\*.

**Henrique Luiz Sousa:** Érica podia ser pior. Podia ser o Serasa.

**Erika Miwa Takahama:** Não é acerado. Aí não tem como reclamar.

**Guilherme Malinski:** Mas mudou bastante,

**Erika Miwa Takahama:** Tu sai maravilhosa.

**Guilherme Malinski:** né? Ficou bem diferente mesmo das outras. Aí, ó. Ali quando eu tinha mais de uma de um documento para assinar, ficava ali 0/1. Tá vendo ali em cima, ó, da primeira tela?

**Natan Rodrigues De Oliveira:** Aqui não.

**Henrique Luiz Sousa:** M.

**Natan Rodrigues De Oliveira:** Isso aqui eu acho que aqui eu acho que é assinatura aqui.

**Guilherme Malinski:** Isso.

**Natan Rodrigues De Oliveira:** Aqui também, ó. Se eu clico aqui, 0 barra 1.

**Guilherme Malinski:** Ah,

**Natan Rodrigues De Oliveira:** Aqui é

**Guilherme Malinski:** eu acho que era mais de um documento.

**Natan Rodrigues De Oliveira:** assinatura.

**Guilherme Malinski:** Entendi. Curioso para ver como que vai ficar no frame aí que a Renata vai rodar para nós aí.

**Natan Rodrigues De Oliveira:** Beleza. É, a gente vê esse header aqui,

  
  

### **00:35:46**

  

**Guilherme Malinski:** Mudou bem.

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** É.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** Aí aproveitar enquanto a a R tá rodando aí, aproveitar para assinar. É, aqui não mudou muita coisa, só o header ali que é da quê. Beleza.

**Guilherme Malinski:** Ó, aí tá bonitinho, tá vendo? Ó, tá tudo verdinho, as cor, as letras, tá tudo bonitinho.

**Natan Rodrigues De Oliveira:** Só colocar

**Guilherme Malinski:** Tá até melhor que o outro ali.

**Erika Miwa Takahama:** até coisas eh até coisas que antes não dava para editar.

**Guilherme Malinski:** É.

**Natan Rodrigues De Oliveira:** lá.

**Erika Miwa Takahama:** Acho que agora eles deixaram no na cor. Nossa.

**Natan Rodrigues De Oliveira:** Como é que eu respondo isso aqui? aqui. É verdade. Aqui o reenviar token, né?

**Guilherme Malinski:** Sim, os termos aí

**Erika Miwa Takahama:** O botão de voltar ali em cima também.

**Guilherme Malinski:** também.

**Natan Rodrigues De Oliveira:** É,

**Erika Miwa Takahama:** M.

**Henrique Luiz Sousa:** M.

**Natan Rodrigues De Oliveira:** essa essa telinha também apareceu quando eu fiz quando eu finalizei lá pelo pelo iframe.

  
  

### **00:36:51**

  

**Natan Rodrigues De Oliveira:** Deixa eu ver aqui o token que eu recebi. Não tá ainda. É beleza. Isso aí, gente.

**Guilherme Malinski:** Qualquer coisa, Rei, se você depois que você rodar, você quiser mandar um videozinho no canal também, acho que a gente pode tratar a cinc ali também.

**Renata Dias Batista:** É, acho que vai ter que ser porque aqui vai demorar um tiquinho. Ele faz um

**Guilherme Malinski:** sempre se mutou de novo.

**Renata Dias Batista:** tempo que eu não rodo, aí ele tem que carregar tudo de novo e tudo mais. Então tá demorando para baixar as coisinas aqui.

**Guilherme Malinski:** Não, tranquilão, de boa. Mas foi bom ter a gente ter visto o problema ali mesmo, que daí a gente vê se dá para mudar alguma coisa lá. Cara, eu tô eu fiquei com uma dúvida, será que não é porque tá em stage esse ambiente aí, cara, que eles estão testando aí esse esse novo formato ou não tem nada a ver? Será? Porque até ali na na configuração que a Renata mostrou, tem as duas, né? Tem a de prod e tem a de stage ali. Será que em stage eles não estão testando essas feature, implementando ali se a gente dá autorização para alguma coisa, tal, alinhar tudo certinho, porque tinha até esse negócio da IA ali na esquerda, né?

  
  

### **00:38:23**

  

**Guilherme Malinski:** Então fico pensando se talvez o de Prod não tá em outro outro formato que é o que a gente já tinha planejado, sabe? Se não mudou nada, que eles não avisaram nada, sabe? Não mandaram nenhuma mensagem para mim no slack, não foi avisado nada no e-mail aqui, de alteração também. Sei, mas só para deixar

**Erika Miwa Takahama:** Mas é que eu acho que essa alteração já é antiga,

**Guilherme Malinski:** na

**Erika Miwa Takahama:** né? pelo que o pessoal tá falando. M.

**Guilherme Malinski:** É, então eu não sei porque eu fico mais eh pensando mais ali no iframe do da assinatura em tela que a gente tem, sabe? Porque esse daí ele é diferente do link mesmo. Esse sempre vai ser, sabe? Do link pelo e-mail ali, o SMS. Esse eu eu tô com dúvida se ele realmente mudou. Mas daí a gente vê ali pelo que a Renata rodar, tal, e a gente o Natan vai rodar também ali, ele falou à tarde alguma coisa, a gente vê tudo

**Renato Filippelli:** É,

**Guilherme Malinski:** junto.

**Renato Filippelli:** minha sugestão é coletar suas infos e aí, guia ou Érica conversar com a Click direto ali,

  
  

### **00:39:21**

  

**Guilherme Malinski:** Sim,

**Renato Filippelli:** abrir uma trad no né?

**Guilherme Malinski:** sim, sim. A I Aana tem o Slack aqui, que é a moça que eu falei lá durante esse processo, ela consegue apoiar em alguma coisa? Se mudou bastante e tal, eu já mando para elas evidência

**Renato Filippelli:** É, e se a gente consegue mexer alguma coisa,

**Guilherme Malinski:** lá.

**Renato Filippelli:** se afeta o o e-mail também, pelo que eu entendo, é o mesmo, a gente direciona pro mesmo lugar, né? Então acho que só para confirmar

**Henrique Luiz Sousa:** Pô, sugiro abrir uma trada, tá,

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** para para puxar com eles,

**Renato Filippelli:** isso.

**Henrique Luiz Sousa:** que aí a gente consegue até ganhar força escalando se tiver algum ponto ali que é importante para nós e eles não quiserem puxar.

**Guilherme Malinski:** Top. Beleza.

**Henrique Luiz Sousa:** Pronto,

**Guilherme Malinski:** Eu abro no próprio canal na da Creditas com Click Sign para tocar esse tema lá.

**Henrique Luiz Sousa:** boa.

**Renato Filippelli:** Aí, perdão, gente.

**Henrique Luiz Sousa:** Да.

**Renato Filippelli:** tem o ID do documento que aparece na tela, né? A gente não consegue via API, informar o nome do documento, o que que é, não é verdade?

  
  

### **00:40:19**

  

**Natan Rodrigues De Oliveira:** Eu acho que consegue sim.

**Renato Filippelli:** Aparecendo três um um ID interno lá, não é?

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** Não sei se é nosso que a gente manda ou se é

**Natan Rodrigues De Oliveira:** A gente que manda o nome, né,

**Renato Filippelli:** deles.

**Natan Rodrigues De Oliveira:** Renata? Se, se eu não me engano, é a gente que manda o nome, a gente pode alterar esse

**Renato Filippelli:** Faz sentido que eu tô comentando aqui,

**Natan Rodrigues De Oliveira:** nome.

**Renato Filippelli:** Érica e Henrique.

**Erika Miwa Takahama:** Sim, aquele nome todo compridão, feio,

**Renato Filippelli:** É,

**Erika Miwa Takahama:** né,

**Renato Filippelli:** é um é um código interno,

**Erika Miwa Takahama:** COD?

**Natan Rodrigues De Oliveira:** E o

**Erika Miwa Takahama:** É,

**Renato Filippelli:** né?

**Erika Miwa Takahama:** eu pensei,

**Natan Rodrigues De Oliveira:** ID?

**Erika Miwa Takahama:** na verdade, que não foi nada que aquilo seria o nome do arquivo, mas não

**Renato Filippelli:** Não, mas acho que sim,

**Natan Rodrigues De Oliveira:** Pois é.

**Erika Miwa Takahama:** é.

**Renato Filippelli:** mas a gente que manda,

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** quando a gente pede um, gera um documento para assinar,

  
  

### **00:40:58**

  

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** a gente entenda que tem a possibilidade de alterar esse nome,

**Erika Miwa Takahama:** Ah, seria ótimo,

**Renato Filippelli:** sabe?

**Erika Miwa Takahama:** seria muito mais intuitivo saber,

**Henrique Luiz Sousa:** faz sentido sim ter o nome do um nome que já dá o contexto daquele arquivo,

**Erika Miwa Takahama:** mas é amigável também,

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** né?

**Henrique Luiz Sousa:** Sim,

**Erika Miwa Takahama:** Porque monte de letra lá. Yeah.

**Natan Rodrigues De Oliveira:** H

**Renato Filippelli:** E não é tipo CCD mãe.

**Henrique Luiz Sousa:** sim.

**Renato Filippelli:** Aí acho que talvez em paralelo já vale levantar para pros documentos que nome que a gente poderia

**Natan Rodrigues De Oliveira:** Isso

**Henrique Luiz Sousa:** Aliás,

**Renato Filippelli:** dar.

**Natan Rodrigues De Oliveira:** seria

**Henrique Luiz Sousa:** isso poderia ser parametrizável já na hora que cadastra o template lá do documento do dos contratos,

**Natan Rodrigues De Oliveira:** isso.

**Henrique Luiz Sousa:** já parametrizar o nome de exibição, né?

**Renato Filippelli:** Uhum.

**Natan Rodrigues De Oliveira:** Ah, legal.

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Verdade.

**Erika Miwa Takahama:** Eh,

**Henrique Luiz Sousa:** E aí a decisão não é mais nossa,

**Erika Miwa Takahama:** se vocês conseguirem puxar,

  
  

### **00:41:47**

  

**Natan Rodrigues De Oliveira:** É,

**Renato Filippelli:** Вот.

**Henrique Luiz Sousa:** é de quem

**Natan Rodrigues De Oliveira:** exatamente.

**Erika Miwa Takahama:** é verdade,

**Henrique Luiz Sousa:** cria.

**Erika Miwa Takahama:** vocês conseguirem puxar a lista dos documentos e mandar pra gente. no canal, a gente já pensa nos nomes certinho?

**Natan Rodrigues De Oliveira:** Uhum.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Tô bem.

**Natan Rodrigues De Oliveira:** Beleza,

**Henrique Luiz Sousa:** Boa. Essa questão do nome acho que vale a gente abrir um card,

**Natan Rodrigues De Oliveira:** gente.

**Guilherme Malinski:** Yeah.

**Henrique Luiz Sousa:** tá? deixa no backlog e a gente ataca em um próximo momento aí a hora que a gente tiver mais tranquilo.

**Natan Rodrigues De Oliveira:** Concordo. Beleza,

**Renato Filippelli:** Fechou.

**Natan Rodrigues De Oliveira:** fechou,

**Guilherme Malinski:** Deixa eu valeu,

**Natan Rodrigues De Oliveira:** gente. Bom almoço para vocês.

**Guilherme Malinski:** galera.

**Natan Rodrigues De Oliveira:** Falou.

**Renato Filippelli:** Valeu,

**Guilherme Malinski:** Yeah.

**Natan Rodrigues De Oliveira:** Yeah.

**Renata Dias Batista:** Ol,

**Maicon Barbosa Fiuza:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Maicon Barbosa Fiuza:** gente.

**Henrique Luiz Sousa:** gente.

**Renata Dias Batista:** gente.

  
  

### **A transcrição foi encerrada após 00:42:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr