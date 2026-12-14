# **ð Observações**  

 ago. 10, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) <rafaela.grochewski@creditas.com>

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA4MTBUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?usp=drive_web&tab=t.n20ynefit4zk) 

  
  

### **Resumo**

O grupo definiu a nova aba de débitos e padronizou o fluxo de documentos com automatização futura.  
  
**Estrutura de Débitos Definida**  
Foi decidida a implementação da aba de débitos centralizando informações e documentos, utilizando a tipagem para diferenciar boletos. O sistema permitirá edição de dados pelos analistas e visualização consolidada de arquivos.  
  
**Regras de Edição e Fluxo**  
O fluxo comercial manterá a inserção manual de documentos, enquanto a formalização poderá editar dados complementares sem remover arquivos anexados. Erros operacionais na formalização serão tratados via pendências para o comercial.  
  
**Responsabilidades e Execução**  
A equipe atual manterá a responsabilidade pela demanda, sem alocação imediata para outros times. As alterações estruturais serão implementadas e compartilhadas ainda hoje.

  
  

### **Próximas etapas**

  - \[Erika Miwa Takahama\] Verificar preenchimento data: Perguntar na trader sobre a necessidade de preencher manualmente a data de vencimento dos boletos.
  - \[Renan Santos\] Validar motivos: Confirmar com o time se existem outros motivos necessários para os casos de aprovação ou reprovação da atividade.
  - \[Erika Miwa Takahama\] Ajustar interface débitos: Implementar a tabela de débitos consolidando as informações em um único campo e permitindo a visualização dos documentos em nova aba.
  - \[Vinicius Rodrigues\] Confirmar Associação Ativos: Verificar a lógica de associação de ativos para garantir que os documentos estejam vinculados corretamente aos ativos e propostas.
  - \[Erika Miwa Takahama\] Atualizar Interface: Realizar as alterações de design na interface de usuário conforme discutido e compartilhar a atualização com a equipe.
  - \[Vinicius Rodrigues\] Realizar Spike: Analisar tecnicamente a implementação da aba de débitos e a criação dos itens associados.

  
  

### **Detalhes**

  - **Formalização e Comercial V0**: O grupo discutiu a implementação da formalização na versão zero (V0), com concordância geral sobre a reutilização da tarefa de análise de formalização sem alterações na visualização inicial, adicionando apenas a aba de débitos na lateral. A funcionalidade permitirá visualizar débitos da proposta, um recurso que, embora planejado para o visualizador de LAP, precisará ser implementado especificamente na ferramenta de Decisões Assistidas.
  - **Integração da Aba de Débitos**: A proposta é centralizar as informações de débitos em uma única aba, eliminando a necessidade de tratar documentos de débitos separadamente na aba de documentos geral. Tatiana Nogueira esclareceu que a aba deve englobar tanto débitos veiculares quanto outras modalidades, visando unificar a experiência e garantir que os dados sejam consumidos corretamente pelo sistema ([00:01:06](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.k8c4qfj0m1u)).
  - **Detalhes dos Débitos e Dados Necessários**: Foi definido que a tabela de débitos exibirá dados como ID, tipo de débito, valor, vencimento e descrição ([00:02:10](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.tfaj4i2t5tp7)). Renan Santos destacou a importância de incluir a data de vencimento, que deve ser extraída do boleto, sendo uma informação adicional relevante para o registro e preenchimento comercial ([00:03:15](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.rwl6ezuhmhxb)).
  - **Funcionalidade de Visualizar e Detalhes**: Os participantes decidiram manter dois botões distintos na interface de débitos: "Visualizar" para acessar o documento anexado (aberto em nova aba) e "Detalhes" para exibir um modal com as informações preenchidas pelo comercial, como nome da instituição, CNPJ e valor do IQ ([00:04:05](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.pnlncsai91eq)).
  - **Edição de Dados pelos Analistas**: Foi acordado que o analista terá a capacidade de alterar informações em caso de inconsistências detectadas ao comparar os dados preenchidos com o documento anexado ([00:04:05](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.pnlncsai91eq)). Após a alteração, o botão "Salvar" será habilitado para que os dados corrigidos substituam as informações originais fornecidas pelo comercial ([00:05:09](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.r5pvkcpv6ws2)).
  - **Fluxo Comercial para Adição de Documentos**: O fluxo de trabalho comercial utilizará a tarefa existente de contato comercial com a nova aba de débitos. Ao clicar em adicionar, um componente de drawer lateral abrirá para a seleção de arquivos, e o sistema carregará campos adicionais apenas se o tipo de documento for "boleto" ([00:06:01](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.i6ocor4g5t6y)).
  - **Lógica de Campos Obrigatórios**: Ficou definido que o preenchimento de dados adicionais como nome da instituição, CNPJ e valor de IQ será obrigatório apenas para documentos categorizados como "boleto" e relacionados a IQ externo. Para outros tipos de documentos, como extratos, esses campos extras não serão exigidos ([00:07:19](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.jfyn849r0asb)) ([00:10:03](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.xotpkqouoppp)).
  - **Categorização de Grupos e Tipos**: Discutiu-se a necessidade de usar os conceitos de "Grupo" e "Tipo" de documento para definir comportamentos de interface ([00:07:19](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.jfyn849r0asb)). Renan Santos sugeriu que o modal de upload pode ser genérico, mas que a categorização deve permitir identificar quando exibir os campos de dados adicionais de débitos ([00:09:15](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.kj7aytymcxvq)).
  - **Filtros e Dependência de Documentos**: Vinicius Rodrigues e Renan Santos debateram se seria possível filtrar documentos de débitos diretamente na interface de documentos ([00:10:55](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.ljnkcbndmtwo)). Renato Filippelli pontuou que documentos não possuem contexto de débitos, mas débitos requerem o contexto de documentos, justificando a criação de uma sessão específica para débitos ([00:11:51](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.b5z9nmqymr0i)).
  - **Visualização de Documentos na Lista**: O grupo discutiu o desafio de gerenciar vários documentos associados a um único débito ([00:20:54](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.6negguyqehod)). Renato Filippelli sugeriu que o recurso de débitos pode conter vários documentos, mas o sistema pode filtrar para enviar apenas o boleto para o banquinho, mantendo a visualização dos outros arquivos para a formalização ([00:22:31](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.mq14rtepxd43)).
  - **Solução para o Botão Visualizar**: Para evitar confusão com múltiplos documentos, decidiu-se que o botão "Visualizar" não deve abrir apenas um arquivo, mas sim direcionar para uma visualização ou modal que liste todos os documentos associados àquele processo, permitindo que a formalização analise o conjunto completo ([00:24:43](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.muqnrc7lnoe6)).
  - **Automatização vs. Atuação Manual**: Aurelio Saraiva e o restante do grupo discutiram o futuro do atendimento comercial. Embora a meta a longo prazo seja substituir a atuação manual do consultor por processos automáticos ou self-service, a equipe concordou que, no curto prazo, a opção de preenchimento manual pelo comercial deve ser mantida ([00:30:14](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.d96x4nx5pluc)).
  - **Consenso sobre a Estrutura de Débitos**: Definiu-se que será utilizado um grupo de documentos chamado "débitos". O "Type" será o diferenciador para exibir os campos de boleto. A equipe concordou que, ao salvar, o sistema deve registrar apenas o que for do tipo boleto, que é o essencial para o pagamento ([00:32:50](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.wxwegay4zkh5)).
  - **Vinculação de Asset e Application ID**: Aurelio Saraiva destacou a necessidade de vincular documentos à Application ID e, se aplicável, ao Asset ID, para evitar problemas de poluição de dados caso o veículo mude na proposta ([00:36:34](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.re9ybcazc9ef)). A marcação dupla em "relations" no momento de salvar o débito foi identificada como o procedimento correto ([00:37:42](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.f3wnijbo07cg)).
  - **Regras de Edição e Remoção de Documentos**: Erika Miwa Takahama propôs a funcionalidade de remover documentos em caso de erros operacionais. O grupo concordou que, na tarefa de comercial, deve ser possível substituir ou remover documentos, mas essa permissão não deve ser estendida de forma livre à etapa de formalização para garantir a integridade dos dados durante a análise ([00:41:54](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.6xttkctaihtx)) ([00:45:01](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.cpt7llwfp72q)).
  - **Restrições na Tarefa de Formalização**: Vinicius Rodrigues e Renan Santos alinharam que, durante a formalização, o analista poderá editar dados complementares, mas não deve remover documentos anexados, evitando que a tarefa avance sem os arquivos necessários ([00:52:15](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.9s2a1i4lu8q)) ([00:54:11](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.7oaqgkf0paz5)). Em casos de erros, a formalização deverá utilizar o mecanismo de pendência para que o comercial corrija a documentação ([00:53:10](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.b492hsdsc332)) ([00:55:13](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.easpebbz4y92)).
  - **Validações Futuras e Política**: Tatiana Nogueira reiterou que, futuramente, a política do sistema deve determinar automaticamente quais débitos precisam ser quitados, reduzindo o erro humano ([00:49:56](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.6nk7um4056dx)). Renan Santos concluiu que, embora o modelo atual seja paliativo, ele atende às necessidades imediatas de formalização, com espaço para evoluir conforme a automação for implementada ([00:55:13](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.easpebbz4y92)).
  - **Otimização do processo de formalização**: Erika Miwa Takahama propõe que a solução discutida permita o encaminhamento direto para a equipe comercial, eliminando a etapa de formalização e evitando o retrabalho de solicitar documentos que já são conhecidos pelo processo ([00:56:57](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.bov8h91vo9ug)).
  - **Evolução para o autoatendimento**: Tatiana Nogueira sugere a criação de um componente de débitos que possibilite ao cliente realizar procedimentos via autoatendimento, garantindo que as informações sejam recebidas pelo back office de forma completa e pronta para processamento ([00:56:57](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.bov8h91vo9ug)).
  - **Definição de escopo e responsabilidade de execução**: Vinicius Rodrigues solicita esclarecimentos sobre quem será responsável pela condução da Spike e pela criação da aba de débitos, questionando se o time de CJ2 estaria envolvido ou se a equipe atual possui capacidade para assumir a demanda. Renan Santos esclarece que o escopo permanece sob responsabilidade da equipe atual e que a demanda não será alocada no board de CG0, sendo que a decisão sobre a participação do time de CJ2 ocorrerá posteriormente ([00:56:57](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.bov8h91vo9ug)).
  - **Compromissos de entrega**: Erika Miwa Takahama compromete-se a realizar as alterações discutidas na reunião ainda no dia de hoje e compartilhar os resultados com os demais participantes ([00:56:57](https://docs.google.com/document/d/1KKELSAuwMAp1RvhJ0U9pgFuQzm9GnRJ2GoBUrrxeXO4/edit?ouid=108913238464406425154#heading=h.bov8h91vo9ug)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Z5AQ0_KerDCGz6NUVqdyDxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 10, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:00**

  

**Erika Miwa Takahama:** É isso.

**Marcelo Rodrigues (Marcelinho):** Tak.

**Erika Miwa Takahama:** Para uma V0, eu acho que tá todo mundo de acordo. Fmalização comercial e a a Raquel de legal, né?

**Renan Santos:** boa. Fechou. Você consegue passar pelo layout ou o vídeo que você fez lá?

**Erika Miwa Takahama:** Consigo,

**Renan Santos:** Acho que o que fica mais

**Erika Miwa Takahama:** consigo sim.

**Renan Santos:** fácil.

**Erika Miwa Takahama:** Só um segundo para eu compartilhar aqui a tela. Eu vou começar com formalização, tá? Eh, então, só relembrando, né, que formalização a gente vai reutilizar a tarefa de análise de formalização. Eh, e aí aqui na primeira tela de da tabela, né, na tarefa não tem nenhuma alteração, fica só com nome mesmo de análise de formalização. Já eh, a tarefa em si aqui, a visualização inicial também não vamos alterar. Eh, depois que clica em atribuir a mim, aparece as ações aqui embaixo. Eh, a única coisa que a gente vai eh adicionar é a tarefa, não, é a aba de débitos que tá aqui na lateral.

  
  

### **00:01:06**

  

**Erika Miwa Takahama:** Eh, quando eu clico nessa aba de débitos, eh, opa, foi, eh, vai ter aqui a visualização de todos os débitos dessa, dessa proposta, né? Eh, eu tinha mostrado para vocês também que a gente tinha pensado essa visualização pro visualizador de LAP. Eh, só que eu confirmei com o Renan e realmente ela não foi implementada, tá?

**Renan Santos:** Deixa

**Erika Miwa Takahama:** Então a gente teria que implementar ela e trazer aqui pro eh ela eh implementar ela aqui no Decisões assistidas. Eh, quer

**Tatiana Nogueira:** Não, só tenho uma dúvida.

**Erika Miwa Takahama:** comentar

**Tatiana Nogueira:** Quando você chama de débitos, é tanto a parte de débitos veculares quanto quê?

**Erika Miwa Takahama:** isso?

**Tatiana Nogueira:** Tá bom.

**Erika Miwa Takahama:** Acredito que sim.

**Renan Santos:** eu aproveitar a demanda, Tati, para já fazer aquela tela de débito, porque eles já tinham feito a proposta e eu acho que vai unir, né? Então já fica com as duas coisas.

**Erika Miwa Takahama:** É, aí dá só para dar um contexto para você, Tati. A gente conversou semana passada que a gente tinha feito uma proposta dentro da aba de documentos, só que aí como esses dados que iriam ser imputados em documents, a gente teria que fazer uma alteração para também levarem para para débitos, para serem consumidos pelo banquinho.

  
  

### **00:02:10**

  

**Erika Miwa Takahama:** Então, a gente achou melhor juntar tudo para ser em débitos e aí lida tudo que é débitos, documento de débitos aqui nessa aba. Eh, e aí fica uma coisa só. Eh, aí então nessa visualização a gente teria, né, a visualização de todos os débitos. Eh, aqui ainda não teria o exemplo do IQ, né? Mas enfim, ignorem. Eh, aí aqui clicando em adicionar abriria aquele modal que a gente já tinha falado antes, né? Eh, com Opa, perdão, gente. Eu tô fazendo de Ah, é formalização. Perdão, eu me confundi com o de comercial. Eh, formalização não tem que adicionar nenhum tipo de documento. É isso. Por isso que eu me confundi. É, então o documento que o comercial anexou ali na tarefa dele de contato comercial sobre e vai aparecer aqui. E aí eu tentei juntar aqui na tabela os mesmos valores que a gente já tinha mapeado para débitos e os mesmos valores aqui que a gente precisa para IK externo. Então ficaria o ID e o tipo de débito aqui, né, que eu coloquei como IK Stern, mas a gente pode ver se faz sentido outra coisa.

  
  

### **00:03:15**

  

**Erika Miwa Takahama:** Eh, o valor desse débito, o vencimento, a descrição no IK. Eu, como não é utilizado para para IQ, né, por formalização, eu coloquei só um tracinho para não ter que pedir mais uma outra informação adicional comercial. Eh, e aí, especificamente do de a gente vai ter esse botão de visualizar e o de detalhes. Pode falar,

**Renan Santos:** Essa data de vencimento,

**Erika Miwa Takahama:** Renan.

**Renan Santos:** ela é um dos campos que comercial vai

**Erika Miwa Takahama:** Ah, é verdade. É,

**Renan Santos:** preencher.

**Erika Miwa Takahama:** não podemos tirar também. É que essa a gente mapeou para débitos. Tinha me esquecido disso.

**Renan Santos:** Então, porque na verdade até não é ruim ter uma data de vencimento,

**Erika Miwa Takahama:** Verdade.

**Renan Santos:** porque acho que alguém perguntou sobre isso e alguma das trades lá, a Raquel inclusive para não confundir quando tiver a data, acho que até importante ter a data, só que o problema de ter é que teria que preencher na mão também,

**Erika Miwa Takahama:** Ah,

**Renan Santos:** né?

**Erika Miwa Takahama:** é mais uma outra informação para comercial preencher. Só um ponto.

  
  

### **00:04:05**

  

**Renan Santos:** que assim, tá lá, tá, tá no boleto,

**Erika Miwa Takahama:** É.

**Renan Santos:** é olhar o boleto e pegar a informação dali e preencher, tipo, não é nada muito absurdo para fazer, mas é um item a mais, né, que ele já não queria tivesse

**Erika Miwa Takahama:** Uhum. Como já é importante para outro tipo de débitos,

**Renan Santos:** comercial.

**Erika Miwa Takahama:** talvez faça sentido perguntar mesmo para eh pedir o preenchimento mesmo, assim, a gente deixa todo registrado, né? Mas eu posso perguntar isso pro naquela trader esse preenchimento também dessa data, mas acho que acredito que não,

**Renan Santos:** Beleza. M.

**Erika Miwa Takahama:** tá? Eh, beleza? Aí aqui clicando em visualizar, ele vai abrir o documento do IK numa nova aba e ele vai poder visualizar certinho, baixar, etc. Eh, e clicando em detalhes é onde aparece o modal com todas as informações que o comercial comercial preencheu. Eh, aí a gente tem eh a informação aqui do documento, né, o nome, o grupo, o tipo de documento, o nome da instituição, CNPJ e o valor de que. Caso a pessoa, o analista viu que tá alguma coisa errada, uma consistência com o documento em si, eh ele pode clicar aqui no campo e tentar fazer algum tipo de alteração.

  
  

### **00:05:09**

  

**Erika Miwa Takahama:** Quando eh existe algum tipo de alteração nesse campo, a gente habilita o botão de salvar para que ele possa eh salvar. E aí os dados são sobre, né, os dados sobrepõe aos dados que foram preenchidos pelo comercial. E aí o restante aqui da tarefa permanece a mesma, o comportamento do botão de aprovar atividade, reprovar eciar. E aí só ficou pendente o que eu comentei hoje de manhã, que é validar com ele se precisa de algum outro motivo para esses dois casos aqui. E aí eles falaram que hoje à tarde já mandou pra gente aí para comercial. Opa, quer falar antes?

**Vinicius Rodrigues:** Ô Érica, você pode só só dizer qual que é a diferença de visualizar?

**Erika Miwa Takahama:** Uhum.

**Vinicius Rodrigues:** Eh, desculpa, voltar lá. São dois botõezinhos que vão aparecer para pro débito de qu, né? Visualizar e detalhes.

**Erika Miwa Takahama:** Isso.

**Vinicius Rodrigues:** Qual qual que será a diferença entre os dois?

**Erika Miwa Takahama:** O visualizar é o documento em si que foi anexado. pelo time de comercial,

**Vinicius Rodrigues:** Ah, boa. Em detalhes é a tela que tu mostra aí em seguida,

  
  

### **00:06:01**

  

**Erika Miwa Takahama:** tipo o Exato.

**Vinicius Rodrigues:** né?

**Erika Miwa Takahama:** Não quis deixar tudo em uma coisa só, só pra gente tentar manter o padrão lá do que a gente tem na aba de débitos, né, que é é aba de documentos, que é um visualizar.

**Vinicius Rodrigues:** Beleza.

**Erika Miwa Takahama:** Aí aqui na na tarefa de comercial, eh, também a gente vai reutilizar, né, a mesma tarefa que a gente tem hoje, contato comercial. Então aqui o nome fica o mesmo. Eh, aqui também a primeira carinha dele também fica igualzinho que a gente tem hoje. Só adicionamos a aba débitos aqui. Eh, aí clicando em débitos, a gente tem a mesma visualização que eu mostrei agora para pra formalização, tá? eh a tabela com todos os débitos. Eh, a gente já confirmou com o pessoal de eh com a Ana, né, de Comercial. Eh, e tá tudo bem, eles terem acesso a essa informação. Eh, e aí no fluxo do comercial, eles clicando em adicionar, eles vão fazer aquele aquele mesmo fluxo, né, o componente que a gente até tem hoje de adicionar um documento aqui no drawer lateral. Eh, clicou em selecionar, selecionei o arquivo, eh, carregando ele e se carregou com sucesso, a gente carrega embaixo as informações adicionais que a gente precisa desses documentos.

  
  

### **00:07:19**

  

**Erika Miwa Takahama:** Eh, se caso, né, ele eh ele sempre vai ter que ter um boleto, né, mas colocando aqui um boleto, o grupo e o tipo de documento que é um boleto, a gente pede as informações adicionais, que é o nome de nome da instituição, CNPJ e o valor de Q e outros tipo de documentos que não são boleto, a gente não pede mais nenhuma informação adicional, só o grupo e o tipo de documento mesmo. Quer falar?

**Renan Santos:** Sim, quando tava na aba de documentos para adicionar esse modal e era um modal de documentos, a gente tinha entendido que precisava ter o grupo para selecionar, porque o grupo poderia, como é uma tarefa genérica, genérica para documentos, poderia ser qualquer grupo, né? Agora que a gente especificou na aba de débitos, em teoria o modal de débitos, eh,

**Erika Miwa Takahama:** Não

**Renan Santos:** daria para daria para fazer um bypass, né?

**Erika Miwa Takahama:** precisaria.

**Renan Santos:** Porque o grupo, imagino que os dois sejam, não sei se o no vai ser que externo, né? Mas imagino que o grupo é o mesmo, é relação a IQ. Talvez só o tipo de documento que um vai ser IQ,

**Erika Miwa Takahama:** É,

**Renan Santos:** outro boleto precisaria diferenciar.

  
  

### **00:08:16**

  

**Renan Santos:** Só,

**Erika Miwa Takahama:** essa era até o ponto do Dalton na trad lá.

**Renan Santos:** só isso eu lembrei porque ele ele perguntou se não poderia ser igual e lá na na hora eu não sei se eu respondi, mas eu eu pensei que não, porque é genérico, a tarefa genérica. Só que se o modal for específico de débitos aí daria, porque eu sei que tá falando de quê? O problema é que nós estamos falando de débito, já tá incluído débito. Você subir um documento do tipo débito, ele tem que ser o grupo IQ,

**Erika Miwa Takahama:** Eu

**Renan Santos:** pensando em futuro, sabe? Acho que aí não daria para para considerar. E outro ponto, esse modal vai ser específico de débitos ou se for anexar o documento, isso também funcionaria?

**Erika Miwa Takahama:** tentei colocar no mesmo tipo de o comportamento, né, esses campos adicionais no mesmo componente de modal aqui na lateral. Porque a gente pelo menos já segue o mesmo padrão que a gente tem hoje em documentos e se a gente quiser rotilizar esse mesmo modal para lá, a gente poderia. Então acho que fica a cargo da gente entender a necessidade mesmo. Se for necessário a gente sempre pedir o grupo e tipo de documento, a gente usa o mesmo para todo

  
  

### **00:09:15**

  

**Renan Santos:** Boa. que acho que então mantém assim, só que já faz isso geral,

**Erika Miwa Takahama:** mundo.

**Renan Santos:** eh, tanto para quando for subir documento quando for para subir aqui. Na verdade, na minha cabeça, vai ser o modal de sob a gente clicar aqui, ele abre o modal modal de sobo. Acho que isso que seria a ideia aqui. E para todo doc teria essa opção de colocar grupo e tipo, é isso.

**Erika Miwa Takahama:** Não sei se eu entendi a parte. Eh, você diz aqui, quando for adicionar, mesmo estando em débito ou em documento,

**Renan Santos:** A gente sempre abrir um modal.

**Erika Miwa Takahama:** a gente vai sempre abrir ou anexar um documento,

**Renan Santos:** Isso, abrir o modal de anexar documentos,

**Erika Miwa Takahama:** tá?

**Renan Santos:** porque daí ele não vai ser específico,

**Erika Miwa Takahama:** Tá.

**Renan Santos:** né? Tipo, é a mesma experiência eu posso ter para os dois, então eu posso ser, pode ser um genérico de documento.

**Erika Miwa Takahama:** Acho que faz

**Renan Santos:** O único ponto é como que a gente associa se for genérico,

**Erika Miwa Takahama:** sentido.

**Renan Santos:** porque eu lembro que a gente tem que guardar, aliás, desculpa, acho que você vai complementar ali, né, que a gente tá no comercial aqui já, né?

  
  

### **00:10:03**

  

**Renan Santos:** Eh, a parte que o comercial tem que digitar, isso que eu esqueci que tem também, né?

**Erika Miwa Takahama:** É,

**Renan Santos:** Depois.

**Erika Miwa Takahama:** é que a combinação é que para pedir esses campos adicionais de nome CNPJ e

**Renan Santos:** Ah, legal.

**Erika Miwa Takahama:** valor de Q, eu acho que é sempre quando é Q que externo e o tipo de documento bolet boleto. Nossa, f tudo errado. Eh, quando for esses dois, aí sim a gente pediria essas informações. O restante não precisaria. Tipo,

**Renan Santos:** Ah,

**Erika Miwa Takahama:** se for o extrato aí aqui não não faz sentido perguntar,

**Renan Santos:** boa,

**Erika Miwa Takahama:** né?

**Renan Santos:** boa. Então, ainda poderia ser genérico.

**Erika Miwa Takahama:** Acho que sim. É, só teria essa que ter essa regrinha aqui.

**Renan Santos:** Uhum.

**Vinicius Rodrigues:** Alguém falar alguma coisa? Boa.

**Kauan Takeda:** Pode falar antes.

**Vinicius Rodrigues:** Beleza. Eh, eh, deixa eu ver se entendi a a tela. Vai pergun, então, a gente vai ter alguma alteração aqui em tela. Essa eu entendi essa eu entendi essa de genérico aqui.

  
  

### **00:10:55**

  

**Vinicius Rodrigues:** Então vai continuar a mesma coisa,

**Renan Santos:** Não continua a mesma coisa.

**Vinicius Rodrigues:** né?

**Renan Santos:** É que é que eu tô pensando assim, ó. A gente já tem o modal de subir documento. A gente não precisa criar um novo modal de subir documento específico para débitos.

**Vinicius Rodrigues:** Tá,

**Renan Santos:** É o mesmo modal de documentos. Eh, como vai ter esse esquema aqui, seria a mesma coisa que eu ir lá em documents,

**Vinicius Rodrigues:** beleza.

**Renan Santos:** subir lá em documents e marcar, tipo, ele poderia ter lá o grupo para eu colocar. Se eu selecionar lá grupo e que é externo e tipo de documento boleto, sempre para esse cenário a gente poderia pedir os dados adicionais desse grupo específico, porque

**Vinicius Rodrigues:** Então você tá dizendo que vai ter duas formas de de criar um de subir um débito,

**Renan Santos:** lá

**Vinicius Rodrigues:** tanto pela aba de documents quanto pela aba de

**Renan Santos:** é na minha cabeça o modal é o único jeito de fazer,

**Vinicius Rodrigues:** débito.

**Renan Santos:** mas o mesmo modal é aberto das duas adas, tá? Não sei se faz sentido.

**Vinicius Rodrigues:** Tá?

**Renan Santos:** É que eu tô, enfim, tentando reduzir um pouco, repetir coisas aqui, né? Mas daria para deixar específico também, se entenderem que fica muito confuso.

  
  

### **00:11:51**

  

**Vinicius Rodrigues:** Eh, eh, acho que é esse, esse foi o ponto em que a gente eh estressou e questionou ali na hora que a gente achou melhor. Ok. criar a sessão de débitos, né, a aba de débitos, justamente para não ter essa confusão. Eh, porque a gente entendeu que débito é um é um recurso próprio, eh, onde onde ele referencia um documento, né? Então, por isso que a gente entendeu que era melhor a criação do débito, o anexo documento acontecer nessa aba de débitos. Se a gente move, se a gente ter ter esse mesmo recurso em documents, pô, aí para fazer sentido ter os dois, ou é um ou é em outro, sabe? Eu não consigo eh achar isso. Não sei se se isso pode ser útil ou

**Renato Filippelli:** É, não faz sentido documentos falar de débitos.

**Vinicius Rodrigues:** reaproveitar.

**Renato Filippelli:** Na verdade, é débitos falar de documentos. Documents não tem contexto de débitos. débitos tem contexto de documentos porque é uma informação necessária.

**Renan Santos:** Pô, então tô quendo se mandar ser específico para débito mesmo. a gente não reaproveitaria,

**Renato Filippelli:** Pode reaproveitar,

**Renan Santos:** não seria o mesmo só

  
  

### **00:12:53**

  

**Renato Filippelli:** mas ele é cru o suficiente. Pode ser ter propós que deixa fixo alguma coisa,

**Renan Santos:** visual, não. Beleza,

**Renato Filippelli:** né?

**Renan Santos:** pode ser.

**Erika Miwa Takahama:** Tá? Então,

**Renan Santos:** Então

**Erika Miwa Takahama:** nesse caso, a gente não precisaria desse grupo. Tô entendendo,

**Renan Santos:** isso seria, aliás, não sei, desculpa,

**Erika Miwa Takahama:** né?

**Renan Santos:** como tá numa aba de débitos, existe um easy case futuro em que eu tenho um grupo débito? Imagina que não, né? Aliás, só uma outra dúvida antes,

**Erika Miwa Takahama:** Anexar débito,

**Renan Santos:** tá?

**Erika Miwa Takahama:** é anexar boletos,

**Renan Santos:** O grupo IQ é o grupo IQ externo existe?

**Erika Miwa Takahama:** né?

**Renan Santos:** Ele é, ele tem esse nome mesmo hoje, existe hoje,

**Vinicius Rodrigues:** Louis

**Renan Santos:** sabe?

**Erika Miwa Takahama:** É, eles é meio complicado, tá?

**Tatiana Nogueira:** Que você quer dizer com um grupo?

**Erika Miwa Takahama:** Eu

**Renan Santos:** El dentro de document a gente a gente categoriza o documento com grupo e tipo. Eh, aí eu não sei se a gente vai criar um grupo novo, se a gente vai usar os grupos que já tinham lá, tá?

  
  

### **00:13:40**

  

**Erika Miwa Takahama:** tá

**Renan Santos:** Se ele já for um grupo genérico que existe hoje, tipo, sei lá, de documento de débito, aluma coisa assim, daria para aproveitar.

**Renato Filippelli:** Acho que só para tentar responder, na minha visão, se tiver aqui,

**Erika Miwa Takahama:** M.

**Renato Filippelli:** a gente vai trazer um componente de documents com eh default, né? A gente vai reutilizar um componente documents aqui dentro de débitos. Ele pode tá e o campo pode existir, mas ele pode ser ele e não possibilitar a edição se ele for um grupo específico, se for um para um. Mas eu entendo que débitos pode ter depois em algum momento algum outro tipo de documento, né, que pode subir.

**Renan Santos:** Pode ter uma feature para eu subir um boleto de débito no futuro, por exemplo,

**Renato Filippelli:** É.

**Renan Santos:** alguma coisa do tipo. Mais fácil.

**Vinicius Rodrigues:** E dá não,

**Renan Santos:** Então, desculpa.

**Vinicius Rodrigues:** tranquilo.

**Erika Miwa Takahama:** M. ter é me cortou aqui,

**Vinicius Rodrigues:** M.

**Erika Miwa Takahama:** eu não ouvi.

**Renan Santos:** é manter o manter o grupo igual o Renato falou,

**Erika Miwa Takahama:** Tá.

**Renan Santos:** tipo, ou mantém bloqueado, eh, para não poder editar,

  
  

### **00:14:44**

  

**Erika Miwa Takahama:** Uhum.

**Renan Santos:** mas ou já vem prenchido, pelo menos, alguma coisa assim. Só que olhando,

**Gustavo Bertolino:** É porque se tá na se tá nesse componente de débito,

**Erika Miwa Takahama:** Pode ser.

**Renan Santos:** só que olhando a lista

**Gustavo Bertolino:** não tem por mexer nessa nesse tipo, né, nesse grupo.

**Erika Miwa Takahama:** É.

**Renan Santos:** É, mas

**Erika Miwa Takahama:** Mas é que o grupo é débito ou o grupo ele seria para que externo?

**Renan Santos:** o

**Erika Miwa Takahama:** Esse também fiquei em dúvida

**Renan Santos:** é olhando pra lista que o Ka trouxe,

**Erika Miwa Takahama:** agora.

**Renan Santos:** não tem nada que me pareça ser nem de um nem de outro. Ele tem vehicle document que não, acho que não é contracts receipt,

**Erika Miwa Takahama:** É.

**Renan Santos:** eu não sei o que que significa. Financial communication, clean process. Nada, nada que me diga assim que é documentos de veículo, alguma coisa do

**Gustavo Bertolino:** Não, mas aí eu tô partindo da premissa que vai criar um novo item ali no Enum.

**Renan Santos:** tipo.

**Gustavo Bertolino:** específico para débito.

**Renan Santos:** Isso. Se for criar um novo item, a gente pode ser genérico, que valia para qualquer débito, considerando que é o débito, considerando que os dois são débitos, por exemplo, que já é mais ou menos o que a gente tá fazendo lá na na Lapi, né?

  
  

### **00:15:38**

  

**Renan Santos:** Na Lap é isso, né, Renato, tanto IQ quanto débito vai ficar na mesma estrutura lá, né,

**Renato Filippelli:** Угуm.

**Renan Santos:** de de débits lá, né? Poderia ser um grupo débits. Aí eu concordo que nem precisa ter, tá? o grupo a gente marca só débito, não precisa ter o campo para mexer.

**Tatiana Nogueira:** Eu fico na dúvida de fazer isso junto, porque assim, eh, e que vocês estão me ouvindo, tá falando que eu tô desconectada aqui,

**Renan Santos:** Estamos

**Tatiana Nogueira:** eh,

**Renan Santos:** ouvindo?

**Tatiana Nogueira:** e que a gente sempre vai ter que quitar, seja interno ou externo. Débitos, eu acho que tem alguns que tudo bem não quitar,

**Gustavo Bertolino:** S

**Tatiana Nogueira:** entendeu?

**Renato Filippelli:** Na prática, eles estão tudo no mesmo subrecurso, Tati, que é débitos da Lap. Aí por dentro, para cada registro, ele tem esse status e os motivos dele, sabe? Aí a regra é do da aplicação se vai fazer ou não. Mas hoje o local pra gente armar armazenar os débitos é dentro da low application com subcurso chamado débito.

**Tatiana Nogueira:** Tá, por trás acho que não tem problema, mas pro comercial, backofice visualizar isso, entendeu?

  
  

### **00:16:39**

  

**Tatiana Nogueira:** Não sei se eles visualizarem tudo como débitos, teria um problema. A gente só vai apresentar o que precisa ser quitado, né? Então acho que não teria problema. Tô pensando alto, tá,

**Renan Santos:** É que beleza, o débito,

**Tatiana Nogueira:** pessoal?

**Renan Santos:** o o falando que o débito no futuro pode pode ser que o cliente não queira que a gente quite, é isso, né? que a gente faça a

**Tatiana Nogueira:** Tem tem esse cenário, mas tem cenário que, tipo, a gente não eh segue sem quitar mesmo,

**Renan Santos:** equação.

**Tatiana Nogueira:** pelo que eu entendi, porque quando a gente define quais débitos tem que ser quitados, tem uma regra para isso, tipo, ah, esse quita, esse não quita, entendeu? Além disso que você falou,

**Renan Santos:** Bom,

**Tatiana Nogueira:** que pode ter a opção do cliente eh quitar. M.

**Renan Santos:** é, mas acho que a gente tá complicando um pouco porque a princípio a gente tá falando de document aqui, não tem hoje documento de débito. A gente não tem essa opção hoje. Eh, olhando pro futuro, como a gente pega direto das API e só recebe aqui a guia, não recebe um boleto, só um número, né? Talvez nem tenha um documento do tipo débito se diferente do do que vai ser de Q, sabe?

  
  

### **00:17:44**

  

**Renan Santos:** Eh, tô um pouco na dúvida. Ah, e e teria uma dificuldade para nós se fosse o mesmo grupo aqui, né? Porque a gente tá considerando olhar esse grupo de Q para mandar para lá. Poderia mandar, é, se bem que dá no mesmo contexto, né? Mandar para BSP, poderia mandar débit também.

**Vinicius Rodrigues:** ponto. E a gente hoje tá usando o atributo de grupo para entender se trata de um de um IKE interno para então habilitar os campos adicionais e quando a gente clicar em salvar,

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** isso salva um débito. Eh, mas isso não precisaria necessariamente ser o grupo. Pode ser, não daria para ser só um campo ali nessa, nessa nessa aba de anexo de débito, porque você especifica o tipo de documento, seja lá o que fosse, um dia vai surgir PVA e qu interna, externa, enfim. E esse é esse atributo de fronte que determina o comportamento quando a gente clicar em salvar,

**Renan Santos:** Sì.

**Vinicius Rodrigues:** sabe? A gente aproveitou o grupo, eh, mas agora a gente tá ficando limitado, né? Porque a gente teria que criar um grupo para cada tipo de documento que possa surgir, enquanto que hoje a gente tá mais na estrutura de ter um grupo por por eh por contexto, né?

  
  

### **00:18:50**

  

**Vinicius Rodrigues:** é um grupo para veículo. Então, talvez se se o objetivo for só para decidir o que o comportamento depois de salvar, talvez não precisa ser grupo, dá para ser outro campo.

**Tatiana Nogueira:** Beleza. Aí, só mais um ponto. Eh, pensando no futuro de pagamento automático, muda alguma coisa?

**Renan Santos:** Não, porque aqui o pagamento automático tá depende, vai pagar automático, a pessoa manda o boleto ainda, né?

**Tatiana Nogueira:** P na no caso de

**Renan Santos:** A pessoa manda o boleto e a gente a partir do boleto da pessoa faria o pagamento

**Tatiana Nogueira:** débitos não,

**Renan Santos:** automático.

**Tatiana Nogueira:** mas no caso de que sim.

**Renan Santos:** Então dá na

**Gustavo Bertolino:** Tu, sua preocupação é identificar o documento para garantir que aquilo é um IQ externo. É

**Renan Santos:** mesma

**Gustavo Bertolino:** isso?

**Tatiana Nogueira:** É isso.

**Renato Filippelli:** É, aí a operação precisa criar esse débito na LAP automático. A gente tá fazendo consultor fazendo isso na mão. Não mudaria no meu ponto de vista respondendo sua pergunta.

**Renan Santos:** é que se for a partir de um boleto do cliente, de qualquer forma teria o documento, né? É que aqui a a questão é documento. Se a pessoa sobe um documento, a gente guarda em document.

  
  

### **00:19:52**

  

**Renan Santos:** documente que tem essa categorização. Eh, não vejo problema da gente criar um grupo débitos mesmo ali genérico, eh, porque a gente a princípio não vai usar para nada, tá? O Vin até falou que, ah, o grupo é o que define se vai aparecer os campos, na verdade é o tipo ali, que é esse type boleto. Se colocar boleto aparece os campos para complementar, se colocar outro tipo que seja, não aparece, porque é só o boleto que teria essas informações que a gente precisa. E em teoria é só um boleto por vez que a pessoa coloca ali.

**Vinicius Rodrigues:** É,

**Renan Santos:** Os outros documentos são outras coisas, nunca vai ter dois boletos. Essa aqui é a ideia.

**Vinicius Rodrigues:** é comp é composição dos dois ali,

**Renan Santos:** L.

**Vinicius Rodrigues:** né? Ou não,

**Renan Santos:** É sim.

**Vinicius Rodrigues:** tem que ser tem que ser q externo e Ah,

**Erika Miwa Takahama:** Tak.

**Vinicius Rodrigues:** tá.

**Renan Santos:** Exato. Só que se for sempre IQ externo, a gente omite o grupo, não precisa, sempre salva ele como IK ou débito, enfim, qualquer que seja o nome do grupo. Só faz o os campos aparecerem quando for boleto.

**Vinicius Rodrigues:** Bom, da daí me surgiu outra dúvida. Aqui nessa tela de anexo, a gente pode anexar então o boleto, que é o próprio o próprio eh externo e e alguns outros, né, como estratas.

  
  

### **00:20:54**

  

**Vinicius Rodrigues:** Então, é como se esse grupo de documentos pertencesse à aquele débito. Na hora que a gente cria o débito, a gente precisa referenciar os documentos. Hoje a gente referenciaria apenas o boleto, correto? Porque é esses documentos que serão enviados para banquinho. Então, quando a gente salvar, o que a gente faria, né? Os eh de todos os documentos anexados ali, apenas o boleto seria anexado ali no débito. Quando a gente fechar essa tela e abrir de novo, a gente não consegue mais recuperar eh eh esses outros documentos anexados, porque débito não não os referencia. Entende? Eh,

**Renan Santos:** Ele não, ele não, ele não vai aparecer mesmo na,

**Vinicius Rodrigues:** como

**Renan Santos:** na lista livre. Eu entendo que o visualizar que tá ali vai abrir só o boleto,

**Vinicius Rodrigues:** Ah, não. Perfeito.

**Renan Santos:** que é o que tá associado.

**Vinicius Rodrigues:** Então,

**Renan Santos:** Eh, se a pessoa quiser ver o o extrato,

**Vinicius Rodrigues:** já

**Renan Santos:** por exemplo, ela vai ter que na aba de documentos lá vai est o extrato. É um documento

**Erika Miwa Takahama:** Mas para formalização também não vai dar.

**Vinicius Rodrigues:** boa.

**Renan Santos:** final.

  
  

### **00:21:47**

  

**Vinicius Rodrigues:** Não daria porque a gente pede a referência. O débito só conhece o boleto de de que é externo. É, é, é. Porque é é,

**Erika Miwa Takahama:** Então,

**Vinicius Rodrigues:** eu entendo, Renan, que realmente, né, vai est além na sessão de documentos, mas, pô, é é estranho você criar um débito e referenciar um grupo de documentos e na hora de visualizar você não ter mais isso, sabe? Fica até parecendo que é um bug, né, que tipo, pô, né, que sei três aqui, abrir de novo, só tem um. Eh, eh, não faz um pouco assim, do ponto de vista design faz não faz muito

**Renan Santos:** Mas é que aqui,

**Vinicius Rodrigues:** sentido.

**Renan Santos:** ó, essa tabela, ela não é uma tabela do documento,

**Erika Miwa Takahama:** S

**Renan Santos:** ela é uma tabela do débito do IQ. Talvez o visualizar aqui, Érica, não precisa ter. Seja leva para document,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** sei lá, tipo, abre aba de document, alguma coisa assim, que é para ver os documentos, né?

**Erika Miwa Takahama:** Mas

**Renan Santos:** É que a gente tá misturando as coisas, né? Tipo, a gente tá fazendo uma aba de débitos,

  
  

### **00:22:31**

  

**Erika Miwa Takahama:** é,

**Renan Santos:** quando clicar abre um doc, como o documento faz.

**Erika Miwa Takahama:** mas é que é estranho também porque o time de formalização quando ele vai analisar e tem um outro tipo de documento, então boleto, extrato contrato os três. Eh, tecnicamente eles estão analisando tudo junto, né? E aí eles vão ter que acessar um aqui e outro lá. E aí isso pode gerar uma certa confusão também pro lado do da experiência de formalização. Acho que mais formalização é minha preocupação, porque até comercial, beleza, eu adicionei e já foi, né? Mas formalização, eh, tem que acessar em vários lugares um mesmo arquivo para analisar o IK. Acho meio ruim.

**Renato Filippelli:** A gente pode deixar a BSP contra fazer essa esse filtro, né? Não vejo o problema não. O débito ele tem n documentos, mas o que a gente vai mandar para para banquinho é só do tipo boleto, que é o que interessa para eles. Aí eh, respondendo o Vini, né, no indebitos teria n documentos anexados ali e formalização vai conseguir ver esses nes documentos anexados porque o documento editar dentro do do desse recurso. Só que quando chegar em no banquinho, aí a gente tem um filtro lá de só e mandar pro banquinho o boleto de fato.

  
  

### **00:23:50**

  

**Renato Filippelli:** Ou se eles precisarem, a gente pode mandar todos também.

**Renan Santos:** Boa. Eu acho que só visualmente ainda vai faltar uma uma etapa aí,

**Vinicius Rodrigues:** M. Yeah.

**Gustavo Bertolino:** Yeah.

**Renan Santos:** Porque quando clicar no visualizar, se eu tenho três documentos, eu tenho que mostrar três

**Erika Miwa Takahama:** É, aqui eu fiz o exemplo como se fosse um,

**Renan Santos:** documentos,

**Erika Miwa Takahama:** mas eh se tivesse vários arquivos eh acho que eu não cheguei a fazer exemplo com vários. Eh, mas se eu tivesse vários arquivos de ter várias linhas diferentes,

**Renan Santos:** mas não dá porque é é é o problema que a gente tá é o problema que a gente tá misturando.

**Erika Miwa Takahama:** é um débito só.

**Renan Santos:** A gente tá numa tabela de débitos falando de documentos. Por isso que eu falei, para mim os documentos tem que ficar nos documentos. E aqui a gente tá listando débitos. O visualizar ele pode ou abrir a aba de documentos lá para ver documentos ou abrir um modal e ter a lista dos documentos, sem problema. Eh, mas ele ele é o IK é um só. Não importa quantos documentos você se o IQ é um só. É uma linha só aqui na aba de débitos. Eh, por isso que eu tô falando, tem que diferenciar.

  
  

### **00:24:43**

  

**Renan Santos:** Uma coisa é a gente tá numa tabela de débitos que a gente tá falando que tem que exibir documentos, talvez não. Ou ela tem que ser uma tabela de Q, então específico, uma tela de Q. Eu falo só de que lista os documentos de que que a pessoa subiu, bem mais específico, sabe?

**Renato Filippelli:** Esse visualizar não pode abrir um modal que abra por de fora documentos passando os IDs que já estão na propriedade.

**Renan Santos:** Isso

**Renato Filippelli:** É, então acho que resolve,

**Renan Santos:** Вот.

**Renato Filippelli:** né?

**Erika Miwa Takahama:** Pode ser. Então, eh, podemos até colocar uma visualização.

**Renato Filippelli:** É, pode ser cantinho direito.

**Erika Miwa Takahama:** Eh,

**Renato Filippelli:** Ele vai trazer só os IDs que de fato fazem parte desse processo.

**Erika Miwa Takahama:** exato. Posso colocar o botão visualizar aqui, eh, e aí eu, eh, a partir do clique daqui que abra pra próxima aba com todo o documento. Pode ser.

**Renan Santos:** Boa. Eh, antes do V falar só originalmente, Érica, a formalização, onde que eles vão ver mesmo os dados que estão aí? Nome da instituição CNPJ e valor de

**Erika Miwa Takahama:** Aqui na na tabela, eu tinha colocado a mesma coisa dos detalhes que tem lá no no de comercial e quando ele clicasse,

  
  

### **00:25:41**

  

**Renan Santos:** quê?

**Erika Miwa Takahama:** ele abriria essa parte aqui. Mas se a gente for fazer essa questão do da eh visualizar, abrir aqui e daqui abrir o uma aba nova com documento, eu repito o mesmo o mesmo comportamento aqui. Eh, coloco só um botão aqui nessa tabela, sei lá, se detalhes o visualizar.

**Renan Santos:** Vai isso que eu falar.

**Erika Miwa Takahama:** E aí aqui eu coloco todos os documentos que tá dentro desse débito. E aí eu coloco um botão aqui e daqui ele abre uma nova

**Renan Santos:** Boa.

**Erika Miwa Takahama:** aba.

**Renan Santos:** Isso que eu ia falar para não ter os dois botões da podia ser uma coisa só com toda informação.

**Erika Miwa Takahama:** Fechou?

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Perfect.

**Vinicius Rodrigues:** Eh, eh, sobre esse ponto ainda do do do dos débitos, né? Quais documentos ele precisa conhecer? Eu não sei se se filtrar isso em BSP é a melhor é a melhor forma, tá? Porque cara, acho que e sei lá, mostra um pouquinho daqui um tempo, tem um cenário que além do boleto é enviado também em outros documentos com sabe, não para de ser escalável assim. Eu acho que se se eh acho que originalmente o recurso de débitos eh referencia os documentos que precisam eh ser passados pro pagem pagar, né?

  
  

### **00:26:54**

  

**Vinicius Rodrigues:** que no caso aqui é é para quem BSP.

**Gustavo Bertolino:** Yeah.

**Vinicius Rodrigues:** manda.

**Renato Filippelli:** Oh.

**Vinicius Rodrigues:** Agora a gente por uma questão de frontend, por uma questão de exibição ali, é, a gente tá fazendo esse filtro lá. Talvez isso seja um indicativo de que a gente não tá indo na direção certa. Eh, aqui aqui n nessas telas,

**Renato Filippelli:** É de novo,

**Aurelio Saraiva:** uma uma dúvida.

**Renato Filippelli:** comercial anexado,

**Aurelio Saraiva:** A

**Vinicius Rodrigues:** tá?

**Renato Filippelli:** perdão, mas o comercial anexar documento,

**Aurelio Saraiva:** gente

**Renato Filippelli:** gente, é paliativo. A gente tá no paliativo aqui, não é? Não tá no definitivo, não. Tá.

**Vinicius Rodrigues:** Tá.

**Aurelio Saraiva:** não, mas o comercial aí que tá eh a gente a gente consegue aumentar a quantidade de de classificação desse documento como document para deixar corretamente lá. Eu não preciso me apegar somente a a ao

**Gustavo Bertolino:** Ja.

**Aurelio Saraiva:** type em si, ao grupo a vinculado a Ligation, né? A gente tem tags ali, sabe? Eu posso aumentar o nível de classificação do documento para listar corretamente, para eu bater diretamente só em document pelo pela longation ID, asset ID e me retornar os documento correto.

  
  

### **00:27:58**

  

**Renan Santos:** Eu

**Aurelio Saraiva:** Eu não preciso de toda essa essa volta toda,

**Renan Santos:** eu não entendi por que não daria.

**Aurelio Saraiva:** tá?

**Renan Santos:** Desculpa, Vini, acho que eu não peguei o que você falou lá, porque a gente tá marcando como grupo débitos, por exemplo. Eh, e eu tô na aba de débitos, seria só listar tudo que é de débitos, né? A diferença é que eu vou ter que ter um if no front ali para se for do tipo boleto. E aí eu tô deduzindo que a gente já tem lá um type boleto também em document. Se o type for boleto, eu vou ter que mostrar mais campos que daí eu vou buscar de de de da Lap, né, que são os dados da LAP. E o restante é só document. Então, get para document. Se o type de um dos documentos é boleto, eu exibo abaixo dele dados do débits que eu vou buscar da lá. Seria algo assim,

**Vinicius Rodrigues:** É porque tá,

**Renan Santos:** né?

**Vinicius Rodrigues:** então deixa eu deixa eu alinhar aqui. Então, é que a gente combinou de que de que débitos vai receber o os identificadores de todos os documentos anexados aqui, correto? pra gente conseguir resolver essa essa essa esse gap aí de quando eu abrir eu conseguir

  
  

### **00:28:56**

  

**Renan Santos:** Tá bem.

**Vinicius Rodrigues:** recuperá-las. Então aí beleza. Então isso significa que débito tá tá tá atrelado a vários documentos, mas o BSP só precisa enviar um. Então foi foi a a Cívia a sugestão de filtrar isso lá em BSP. Aí o meu questionamento aqui foi, pô,

**Renan Santos:** Certo.

**Vinicius Rodrigues:** não sei se se é o ideal fazer em BSP o filtro só para acomodar isso que a gente tá tentando resolver aqui,

**Renan Santos:** Você disse para ajustar a visualização de tela.

**Vinicius Rodrigues:** sabe?

**Renan Santos:** A gente tá mudando qual o sistema envia,

**Gustavo Bertolino:** อ

**Renan Santos:** como o sistema envia para poder,

**Vinicius Rodrigues:** Exato. É, não sei.

**Renan Santos:** né?

**Vinicius Rodrigues:** Eh, só um estresse aqui do do da da sugestão, tá?

**Renan Santos:** É,

**Vinicius Rodrigues:** para entender se a gente não tá só encontrando um paliativo para para resolver isso.

**Renan Santos:** eu entendo.

**Vinicius Rodrigues:** E aí, outra coisa, eh, aqui a gente tá trabalhando aqui, eh, tá, eh, a gente vai ter o o consultor comercial fazendo o anexo num numa decisão assistida.

**Gustavo Bertolino:** Oj.

**Vinicius Rodrigues:** Isso é um paliativo. O esperado é que isso esteja lá na Lap, né, na nos dados da proposta, quando quando a um consultor for carteirizar um cliente e tudo mais, mas essa essa essa parte do consultor coletar o IQ vai permanecer?

  
  

### **00:30:14**

  

**Vinicius Rodrigues:** Porque se permanecer não muda nada, né? O componente aqui vai vai continuar da mesma forma, só muda que não vai ser uma decisão assistida, vai ser uma carterização via Zorro e ele vai ele vai fazer esse anexo na proposta e não a decisão

**Erika Miwa Takahama:** é que a gente tem a ideia de passar isso pro alto serviço.

**Vinicius Rodrigues:** assistida.

**Erika Miwa Takahama:** Então, ao invés de um consultor pedir pro nosso cliente, ele mesmo vai passar por um componente que vai pedir o documento e enviar pra gente. Eu acho que ainda vai existir casos onde o consultor vai talvez atuar para engajar, né, tentar converter ali, mas acho que a ideia é sempre passar por serviço.

**Vinicius Rodrigues:** Mas isso talvez anula o atendimento comercial de do comercial fazer isso?

**Renan Santos:** Se o usuário fizer, não precisa comercial

**Vinicius Rodrigues:** Não. Sim, para esse caso sim,

**Renan Santos:** fazer.

**Vinicius Rodrigues:** mas talvez ainda a gente ainda vai ter cenários onde o é o consultor fazendo isso por ele, né?

**Aurelio Saraiva:** É que eu só vou substituir o consultor no médio e longo prazo, né? No curto prazo a gente não vai fazer isso. No curto prazo a gente é obrigado a ter

**Renan Santos:** É substituir,

**Vinicius Rodrigues:** você

**Renan Santos:** a gente nem sabe,

  
  

### **00:31:11**

  

**Aurelio Saraiva:** ainda.

**Renan Santos:** né, se vai substituir mesmo no longo, né, tipo de não ter, nunca ter essa opção do comercial estar ali subindo um boleto.

**Aurelio Saraiva:** Não, não, eu eu posso eu posso substituir o posso substituir ali, tá? do tipo, no caso, o cara tá mandando via WhatsApp e o próprio agente tá fazendo o processo automaticamente, tá? Eh, eu posso mandar o link pro cliente e ele cai numa tela só para ele fazer o upload, né? Eu ainda tenho o consultor trabalhando, né? Mas eh não necessariamente eh eu não sei se a gente vai ter esse nível de de todas as interfaces no curto prazo, no médio no médio longo prazo, eu acho que dá para substituir completamente, né?

**Renan Santos:** Boa. É, eh, eu ainda tenho a visão de que sempre vai ter, sempre tem que ter opção do comercial fazer o Becof. sempre tem, sempre tem que ter opção de fazer alguma coisa que a gente consegue fazer automaticamente,

**Aurelio Saraiva:** Isso. Então,

**Renan Santos:** pelo menos

**Aurelio Saraiva:** por isso que eu tô dizendo, sabe? É no médio longo prazo. Eu acho que esse médio longo prazo a gente tá falando de pelo menos um ano aí,

  
  

### **00:32:04**

  

**Renan Santos:** boa.

**Aurelio Saraiva:** né?

**Renan Santos:** Tá

**Aurelio Saraiva:** Não,

**Renan Santos:** boa.

**Aurelio Saraiva:** para assim, eh,

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** considerem que até eh até final do ano,

**Renan Santos:** Esse é,

**Aurelio Saraiva:** gente, até final do ano é curto prazo, não é não é mais longo prazo, não, tá?

**Renan Santos:** então é bom,

**Aurelio Saraiva:** Tem que

**Renan Santos:** bom complemento, né? Porque médio o prazo para mim às vezes é um mês,

**Aurelio Saraiva:** matar

**Renan Santos:** cara. Dependo muito da conversa que a gente tá tendo.

**Aurelio Saraiva:** semana que vem já é médio prazo, tá

**Renan Santos:** Melhor, melhor.

**Aurelio Saraiva:** bom?

**Renan Santos:** Eh, pô, eu mandei aqui, Vini, acho que dá para manter a questão que você falou ali de contract, tá? Por mim, acho que a gente não precisa gravar todos os documentos lá em débito, pode ser só o boleto, porque a gente consegue trazer nessa tela pelo type só, só de docum, só que foi categorizado em docum e com a categorização que tem hoje, tá? Se a gente categorizar tudo como débito, você traz tudo que é débito de lá.

  
  

### **00:32:50**

  

**Renan Santos:** Eh, e aí dá para fazer essa diferenciação do que que é boleto lá por lá também tem classificação para poder exibir o restante das informações. não precisa gravar todos em déébitos e a gente não precisa mexer em contract agora acho que resolve o primeiro ponto. O segundo eu até já esqueci o que que

**Vinicius Rodrigues:** Então,

**Renan Santos:** era.

**Vinicius Rodrigues:** sua proposta é ter uma um você vai categorizar como débito, então vai aparecer ali, né? Eh, eu essa categorização seria por onde? O grupo seria o grupo,

**Renan Santos:** É o group o grup do do lcum seria débits.

**Vinicius Rodrigues:** né?

**Renan Santos:** E aí é o que eu trago sempre que clicar nesse visualizar eu trago tudo que tiver débits lá no futuro. Pode ser que eu tenha débitos que são débitos mesmo, e aí não tem problema porque no escopo aqui faz sentido. Então não teria problema, tá? Mas não é para acontecer a médio prazo pro próximo ano aí,

**Vinicius Rodrigues:** Tá,

**Renan Santos:** por exemplo.

**Vinicius Rodrigues:** tá beleza.

**Renan Santos:** E aí na na questão de salvar em débitos lá no lap débito, salva só o que é só o boleto, que é o que precisa mandar, né? E a gente reduz um pouco isso.

  
  

### **00:33:48**

  

**Gustavo Bertolino:** Só o boleto de que é externo,

**Renan Santos:** Só boleto de que externo,

**Gustavo Bertolino:** certo?

**Renan Santos:** né? Só o que for tipe e boleto. E de novo, type confirmar em documento, tá? Se se existe esse type boleto lá. O Kauan tava com group fácil, não sei se tem o do type também lá mais a mão aí, mas tem na PI lá de D,

**Kauan Takeda:** Tem, pera aí, deixa

**Renan Santos:** porque aqui a gente já tá falando de alterar doit para criar um item novo. Então já tem que alterar.

**Gustavo Bertolino:** M.

**Renan Santos:** Daí se tiver que colocar um type já coloca outras coisas.

**Kauan Takeda:** type é tem um monte de coisa,

**Renan Santos:** Corrência vai quebrar.

**Kauan Takeda:** mas geralmente, tipo, um grupo tem n types, sabe? E esse type é meio que exclusivo de um

**Renan Santos:** Ah,

**Kauan Takeda:** grupo.

**Renan Santos:** entendi. Eu tenho que cadastrar, se eu cadastrar um grupo novo,

**Kauan Takeda:** É.

**Renan Santos:** eu tenho que cadastrar os types daquele

**Kauan Takeda:** É, apesar de não ser fechado assim, tipo,

**Renan Santos:** grupo.

**Kauan Takeda:** totalmente forçado, os que eu vi tão assim, sabe?

  
  

### **00:34:41**

  

**Kauan Takeda:** Eh, o type sempre tem é de um grupo só, a não ser o types, que daí aparecem vários, vai tirando o todos eles e relacionado a um grupo só.

**Renan Santos:** Beleza, batendo o olho aqui, faço a menor ideia qual que é o que a gente usa hoje, cara. Seria uma opção também, tá? Olhar na MDO lá quando sobe um boleto de que, que grupo e que tipo ele tá usando hoje. Não que a gente tem que copiar,

**Kauan Takeda:** Так.

**Renan Santos:** tá? Mas só para ter de referência assim para se já existir, porque não se para mim se já existe um type que eles usam para boleto e o nome dele faz sentido, dá para usar o mesmo. Só acho que associa com o grupo

**Erika Miwa Takahama:** que a gente tem que ver eh só um pouco fora disso,

**Renan Santos:** novo.

**Erika Miwa Takahama:** eh, os outros tipos de documento também, né? Porque tem extrato, tem contrato e tem uns que é bem específico lá. Eh, talvez a gente vai ter que adicionar de toda forma um tipo

**Kauan Takeda:** M.

**Erika Miwa Takahama:** diferente.

**Renan Santos:** Que há tipo novos types também para para esse grupo novo.

**Erika Miwa Takahama:** Exato.

  
  

### **00:35:35**

  

**Erika Miwa Takahama:** Ou a gente deixa esse ers mesmo, que eu não sei se talvez é a melhor prática,

**Renan Santos:** Iso.

**Erika Miwa Takahama:** né?

**Gustavo Bertolino:** E de novo tem o recurso de tags ali dentro, então dá para especificar de uma maneira mais granular por essa por esse outro campo ali de de docums.

**Renan Santos:** É, mas acho que com um grupo e Type, a gente tá resolvido aqui. Se tudo for debito, grupo, o type vai diferenciar se é extrato ou boleto para não ser.

**Aurelio Saraiva:** Uma

**Renan Santos:** Aí não precisa da tag, mas eu concordo.

**Gustavo Bertolino:** M.

**Renan Santos:** Se precisar daí se a gente vê que tem alguma coisa específica, já tem o tag lá

**Aurelio Saraiva:** uma dúvida rápida aqui. Eh,

**Renan Santos:** também.

**Aurelio Saraiva:** quando a gente tá salvando esse documento aí, a gente tá vinculando a L application e asset lá na em document?

**Renan Santos:** Boa pergunta. A gente tinha falado alguma coisa de tin aqui que tinha que ter o valor do boleto, alguma coisa lá, né? Valor de Q, mas

**Aurelio Saraiva:** Não, não, não, não lá em, né? Mas é que assim, em document o documento, né?

**Renan Santos:** não

  
  

### **00:36:34**

  

**Aurelio Saraiva:** Em relacionamento a gente relaciona a aquele documento, aquela Laped, né? Eh, a mesma coisa para person ID e Acert ID. A gente tá salvando longet ID, né, como um vínculo.

**Renan Santos:** precisa. Essa é uma dúvida, tá? Se o IQ a gente tem que associar com o asset mesmo.

**Aurelio Saraiva:** Sim, porque se o se rola um refluxo,

**Renan Santos:** M.

**Aurelio Saraiva:** muda o veículo, eh esse documento deveria sumir dessa proposta.

**Gustavo Bertolino:** Mas eu preciso marcar quando for salvar, eu preciso marcar lá em relations belã eh que ele pertence à aquela lap e pertence à aquele asset específico.

**Aurelio Saraiva:** Isso, isso. Todo documento que eu soubo, tá? Eh, todo documento que eu soubo relacionando aquela proposta, sempre tem a application id, tá? Se é um documento de um cliente, eu tenho aon application id o person ID, tá? Se o documento é relacionado a um veícula, eu subo aon application mais o asset ID, tá? E quando eu vou mostrar esses documentos na tela,

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** tá? em qualquer local, eu sempre vou usar duas variáveis para me retornar toda a lista de documento.

  
  

### **00:37:42**

  

**Aurelio Saraiva:** Eu vou me retorno a todos os documentos da Long Application, né, que perten a pertence a esse asset ou me retorno todos os documentos que me pertencem a essa pessoa,

**Gustavo Bertolino:** Entendi.

**Aurelio Saraiva:** porque se eu tiver mais de um participante na operação, eu sei que aqueles documentos pertencem ao person A e esse documento pertence ao pé B, sabe? e eu consigo fazer o relacionamento e isso automaticamente vai resolver algum outros pontos que é eh é eu ter documento na proposta quando o asset mudou de de da proposta, tá?

**Vinicius Rodrigues:** Okay.

**Aurelio Saraiva:** Então sempre que eu tenho que buscar busco por essa por essas informações aí que senão a gente começa a ter poluição

**Renan Santos:** M.

**Aurelio Saraiva:** aí de informação, né?

**Gustavo Bertolino:** Uhum.

**Aurelio Saraiva:** Não não é um ponto para esse aqui, tá?

**Gustavo Bertolino:** É,

**Aurelio Saraiva:** Acho que é só um ponto que eu levantei agora aqui. Depois vocês podem dar uma olhada com calma aí,

**Gustavo Bertolino:** é, é uma estrutura que já existe. Tô vendo aqui.

**Aurelio Saraiva:** tá?

**Gustavo Bertolino:** Então, tem um lá nessa nesse campo relations, tem o belongs to long, belongs to asset e belongs to person. Então, dá para marcar, usar essa marcação no momento que for salvar os débitos ali na no backox.

  
  

### **00:38:47**

  

**Aurelio Saraiva:** Isso.

**Renan Santos:** Boa. Eu achei o type do IKE antiga. Não sei qual que é o group. Tá? Eh, mas eu subi um documento aqui, se vocês conseguirem avaliar lá em documento. O problema é que eu não ID dele. Ele salvou com esse nome aqui, ó, que é o do core. Ele tem um ID antes. Aí tem esse débitos, aquela pira do core fazer os esquemas lá, né? Então ele tem esse ID primeiro, da dois pontos, esse segundo ID. Eu vou chutar que o segundo ID aqui seria o ID em document da esse 264. Começa com 264. Ele eh ele tem um campo lá no MDO, boleto de equitação, então é um modalzinho, um grupinho específico para AQ. Eh, não tem nada de débitos veiculares lá, tá? Eu acho que imagino que nem nem estantiga eles subam débitos na mão hoje. Então não existe esse. Ah, desculpa, tem outros documentos do veículo, talvez eles usem esse, tá? Mas não consegui nenhum exemplo. Aí o DK grava com esse type, tá? Não sei qual group.

  
  

### **00:39:56**

  

**Renan Santos:** Eh, essa associação acho que vale confirmar, dá para anotar, Vini, para confirmar a questão de associar o asset. A gente ainda não tem esse case de trocar o veículo, mas a gente vai ter que ter logo, né? Porque se a gente tá falando de olhar para home que é 4, é um case que faz parte de tá de edição de

**Aurelio Saraiva:** É, é, mas é um ponto importante para olhar agora,

**Renan Santos:** dados.

**Aurelio Saraiva:** porque senão o, eh, É, senão vocês vão deixar várias pequenas pontinhas soltas e depois eu vou conseg mostrando vários documentos. Ah, agora não tá mostrando um documento, agora tá poluído. Aí começa a ter que caçar um monte de local, né, para fazer os filtros e armazenar corretamente,

**Renan Santos:** É, mas pelo que eu tô entendendo que você tá falando,

**Aurelio Saraiva:** né?

**Renan Santos:** eu vou ter que bater em document, passar a lap, mas nesse cenário aqui, além da lap, eu tenho que ver se o ID que eu tô marcando na lapi, ele também é o mesmo ID daquele documento.

**Aurelio Saraiva:** Não, você faz o filtro já com os dois parâmetros já, ele já retorna já automático isso.

**Renan Santos:** Lap, tá? Boa.

  
  

### **00:40:48**

  

**Renan Santos:** Mas isso é, então não sei se é para todo documento, se é para uns assim, outros não. Como é que a gente faz isso? Mas tô entendendo que para déb você teria que fazer sempre,

**Gustavo Bertolino:** É sim,

**Renan Santos:** sempre ter o de jogo.

**Gustavo Bertolino:** porque você tá dentro do modal ali de débitos, né? Então,

**Renan Santos:** Isso.

**Gustavo Bertolino:** para esses para esses docs,

**Renan Santos:** Tá.

**Gustavo Bertolino:** eles seriam eles sempre iriam com essa marcação dupla em relations, pelo que eu entendi.

**Renan Santos:** Beleza.

**Erika Miwa Takahama:** Podemos avançar ou tem mais algum ponto sobre sobre isso?

**Renan Santos:** Eh, podemos avançar.

**Erika Miwa Takahama:** Eh, só tem um ponto adicional aqui que é só para falar do depois salvar esse documento, né? Teria a visualização aqui igual que eu vou alterar o negócio do botão aqui, mas eh eu tinha deixado a opção de editar. Eh, clicando aqui em detalhes, abriria o modal da mesma forma que tem o informalização. Eh, e caso ele precisar editar alguma informação aqui, errou, né, o CNPJ, sei lá, ele poderia salvar essa edição enquanto tivesse com a tarefa aberta, tá? E aí depois que a tarefa for finalizada, ele não poderia mais editar nenhuma informação sobre esse documento do IQ.

  
  

### **00:41:54**

  

**Erika Miwa Takahama:** Eh, e aí a outra janela de tempo que pode digitar é durante a tarefa de formalização. Quando ele tiver analisando o documento, restante não teria como. Eh, e aí o restante da tarefa aqui continua a mesma coisa, tá? A questão dos botões aqui de aprovar, reprovar e penciar não muda nada. É só isso mesmo.

**Vinicius Rodrigues:** Eição só só é permitido ajustar os os dados os dados ali de complementares, né? O o anexo tem que permanecer o mesmo

**Erika Miwa Takahama:** Isso. Ah, eu deixei a opção aqui também de remover,

**Vinicius Rodrigues:** sempre,

**Erika Miwa Takahama:** tá? remover documento, caso eu queira colocar outro, remover esse e aí depois eu adiciono

**Vinicius Rodrigues:** tá?

**Erika Miwa Takahama:** outro.

**Vinicius Rodrigues:** Nessa visão que tu trouxe aí é porque só tem o documento de boleto, né? Mas

**Erika Miwa Takahama:** Mudando,

**Vinicius Rodrigues:** e

**Erika Miwa Takahama:** eu vou mudando a questão que a gente conversou agora que ficaria os dois. Exato.

**Vinicius Rodrigues:** aí em vez de aí não Aham.

**Erika Miwa Takahama:** Os dois ou outros, né?

**Vinicius Rodrigues:** Aí não teria mais remover o documento ali embaixo, né?

  
  

### **00:42:46**

  

**Vinicius Rodrigues:** teria que tem um remover ao lado do documento

**Erika Miwa Takahama:** Perfeito. É isso. Eu faço essa alteração.

**Renan Santos:** Qual que é o cenário em que eles removeriam?

**Vinicius Rodrigues:** respectivo.

**Erika Miwa Takahama:** Eu fico pensando só no caso de anexar alguma coisa errada mesmo ou sei lá, mandando duas versões do boleto e aí eu anexei anterior, sabe? coisas mais de erro humano mesmo no processo de anexar um

**Renan Santos:** Tá. Tá.

**Erika Miwa Takahama:** documento.

**Renan Santos:** Que daí eles teriam que remover e fazer tipo uma pendência de novo para pedir de novo o documento certo, alguma coisa desse tipo, né?

**Erika Miwa Takahama:** Exato.

**Renan Santos:** Tá,

**Erika Miwa Takahama:** para evitar isso.

**Renan Santos:** fechou.

**Vinicius Rodrigues:** Daí uma pergunta, é, é possível remover um documento na aba de documents hoje? Não, né? Porque isso é importante, porque você pode estar removendo um documento que é o que tá sendo associado no débito, então isso não deveria acontecer. Vocês sabem se é possível?

**Renan Santos:** Aqui eu tô entendendo que é para remover, além de remover, é, é que eu não sei como é que é remoção de documento, se existe em document lá um remover documento, como é que a gente desassocia, né?

  
  

### **00:43:42**

  

**Aurelio Saraiva:** Existe remover o documento.

**Renan Santos:** Você tem um tem um delite lá que eu que é como é que ele chama?

**Aurelio Saraiva:** Sim. Tá.

**Renan Santos:** Lógico, né? Que se não der não remove o documento, mas ele fica lá alguma coisa assim.

**Aurelio Saraiva:** Não tem não.

**Renan Santos:** ou ele remove 100%.

**Aurelio Saraiva:** Não tenho certeza não. Tá. Eu não tenho.

**Renan Santos:** Não, também não faz diferença.

**Gustavo Bertolino:** เอ

**Aurelio Saraiva:** Pode ser que ele deleta, mas isso tem o recurso só usa.

**Renan Santos:** Tá beleza? Então,

**Aurelio Saraiva:** Éor problema de daquele

**Renan Santos:** acho que aqui,

**Gustavo Bertolino:** No backoffice. No backoffice,

**Renan Santos:** Vini,

**Gustavo Bertolino:** pelo que eu tô vendo da aba de documentos, não tem como remover, tem como tem como visualizar.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** pô, mas acho que não foi colocado a feature mesmo lá,

**Gustavo Bertolino:** Só

**Renan Santos:** talvez eh se existe delite em document, a gente poderia usar, mas teria que remover em documento e remover em débitos também.

**Gustavo Bertolino:** isso, é isso que eu ia comentar. Tipo, tem que ser transacional aí, né?

  
  

### **00:44:20**

  

**Renan Santos:** Aí tem que ver se débits também permite remover lá. Não sei, Renato, o se tem mais contexto ali.

**Renato Filippelli:** Pet, pet ou put de

**Renan Santos:** Não dá, não dá para remover. É porque eu preciso É bom, mas dá para fazer um pet vazio,

**Renato Filippelli:** ter.

**Gustavo Bertolino:** É, faz um soft delete ali,

**Renan Santos:** uma coisa assim. Aham.

**Gustavo Bertolino:** desconsidera aquele e aí o novo débito passa a valer,

**Renato Filippelli:** Não,

**Renan Santos:** É,

**Renato Filippelli:** mas não vai não tá alterando o débito inteiro,

**Gustavo Bertolino:** né?

**Renan Santos:** então vai ser tá tá

**Renato Filippelli:** né, gente? não tá criando um débito novo, ele só vai alterar algumas informações

**Vinicius Rodrigues:** Eh,

**Renan Santos:** criando um débito novo.

**Renato Filippelli:** ali.

**Renan Santos:** Se eu remover o documento, pode ser o valor errado, ser PJ errado, pode tá tudo errado.

**Gustavo Bertolino:** Exato.

**Renan Santos:** As formas certas.

**Renato Filippelli:** Não, mas você vai atualizar a informação do débito, não tá excluindo o débito.

**Renan Santos:** É sim, mas é que é que é isso que eu ponto. Vou remover aqui. Como que eu sei que eu não exibo mais aquele débito na tabela?

  
  

### **00:45:01**

  

**Renan Santos:** Porque eu removi. Em teoria, eu sou removendo o débito, sabe?

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Não,

**Marcelo Rodrigues (Marcelinho):** vai remover um item do débito.

**Renan Santos:** só o documento.

**Marcelo Rodrigues (Marcelinho):** É uma lista,

**Renan Santos:** Eu dev, é,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** eu deveria remover ele da linha lá, remover ele da lista. Acho que esse é o

**Marcelo Rodrigues (Marcelinho):** Se não tiver, eu acho que tem que ter o end point de delite lá mesmo

**Renan Santos:** ponto,

**Vinicius Rodrigues:** É um problema.

**Renan Santos:** porque eu vou vou remover e recadastrar, né? São

**Vinicius Rodrigues:** É, então esse é o problema, né? Eh, eh,

**Renan Santos:** novo,

**Vinicius Rodrigues:** eh, a Éca até deixou claro ali, né? É dentro do círculo de vida ali da decisão assistida, eh, uma vez que a gente concluiu, a gente não deveria mais alterar o débito. O que acontece é que por fora,

**Renan Santos:** certo.

**Vinicius Rodrigues:** via documento, se alguém, sei lá, se a gente expor a opção de deletar o documento,

**Renan Santos:** Ah,

**Vinicius Rodrigues:** se aquele documento tiver atrelado ao débito,

**Renan Santos:** entendi agora.

  
  

### **00:45:42**

  

**Vinicius Rodrigues:** pô, o que que vai acontecer? Essa é a parte chata. Eu acho que não deveria, inclusive. Eh, pô, não dá. Esse documento não pode ser deletado. Tem um teria teria um erro ali. Eh, não

**Renan Santos:** É que complica daí, né, cara? Se se rolar o que a Érica usou de exemplo,

**Vinicius Rodrigues:** sei.

**Renan Santos:** eu subi, sei lá, uma foto do meu gato lá, em vez de mandar o boleto e comercial não viu. Não sei da onde que ele tirou a informação, mas ele preencheu e seguiu.

**Renato Filippelli:** Ja.

**Renan Santos:** Eh, chegou aqui, eu preciso subir um boleto certo. Eu não posso listar os dois. Eu não posso ver um boleto, um, boleto dois, sendo que um não tem nada a ver com o com,

**Gustavo Bertolino:** Ja.

**Renan Santos:** sabe? Teria que ter essa opção de remover para recriar, colocar outro no lugar,

**Renato Filippelli:** Mas, eh, o boleto é fígado da do débito.

**Renan Santos:** né?

**Renato Filippelli:** Por que que a gente tá falando de remover débito? Não entendi. É só atualizar os documentos do débito, não

  
  

### **00:46:27**

  

**Renan Santos:** É que pensa na pensa nessa tela aqui,

**Renato Filippelli:** é?

**Erika Miwa Takahama:** É

**Renan Santos:** Renato. Eu vou remover esse item aqui, ó. É um é um documento e tem várias coisas associadas a documento.

**Erika Miwa Takahama:** porque

**Renan Santos:** Removi ele.

**Renato Filippelli:** Tá.

**Renan Santos:** Eh,

**Renato Filippelli:** O débito existe sem documento.

**Renan Santos:** modal fecha. Aí eu continuo mostrando lá um débito ali embaixo,

**Renato Filippelli:** Tá.

**Renan Santos:** sendo que eu já removi o documento.

**Renato Filippelli:** Tá.

**Renan Santos:** Eh, para isso para eles pode só um bug, pode ser que não funcionou a remoção, porque não tem não tá tão clara essa divisão entre o que que é document, o que que é um débito aqui, pelo menos para pr pro usuário final, né?

**Renato Filippelli:** Entendi. Então se

**Renan Santos:** Aí a ideia seria remover a linha.

**Vinicius Rodrigues:** Bom,

**Renato Filippelli:** for

**Renan Santos:** Eu tenho que remover o débito lá da lista de débitos do IQ.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** Eu não tô removendo só o documento, eu tô removendo o débito aqui,

**Aurelio Saraiva:** Что?

**Renan Santos:** sabe? Porque o débito tá incorreto,

  
  

### **00:47:06**

  

**Renato Filippelli:** tá aqui tá escrito remover documento,

**Renan Santos:** alguma coisa assim.

**Renato Filippelli:** mas eu tô entendendo que vai ter outro botão.

**Marcelo Rodrigues (Marcelinho):** Is

**Renato Filippelli:** Então excluir débito.

**Renan Santos:** É, então esse é o ponto. No caso do boleto tem essa associação, né? Não é só o

**Kauan Takeda:** Oh.

**Erika Miwa Takahama:** é que aqui o se aqui tiver mais de um documento,

**Renato Filippelli:** Isso

**Erika Miwa Takahama:** será um boleto e o extrato, né? Eh,

**Renan Santos:** documento.

**Erika Miwa Takahama:** essa informação aqui ele preencheu enquanto ele tá preenchendo o boleto. Então, se a gente tirar o boleto tecnicamente aqui no no fronte, ele estaria tirando essas informações aqui de boleto, né? Aí acho que o não sei se o caminho aqui é de então a gente partir do separar mesmo. A gente tá coloca as informações primeiro que são do débito, aí os dois documentos embaixo. Não

**Kauan Takeda:** Eh,

**Erika Miwa Takahama:** sei.

**Renato Filippelli:** O o documento é um figo do débito.

**Kauan Takeda:** Eh,

**Renato Filippelli:** Ele não deveria ser a parte principal, ele sempre é um n zero,

  
  

### **00:47:48**

  

**Renan Santos:** Вот.

**Renato Filippelli:** inclui dos documentos e não interferem no débito. Agora, se a gente não tem recurso de delite de débito hoje, se precisar ter, a gente precisa criar. E falando de back end,

**Kauan Takeda:** colocar.

**Renato Filippelli:** tá?

**Kauan Takeda:** A Éca falou que ia colocar multitos documentos, o botão de excluir do lado do documento, né? Daí isso já já tira essa ambiguidade, né? Tipo, tem uma lixeirinha ali do lado do nome boleto.jpeg. Já tira essa ambiguidade tá excluindo um documento ou excluindo de débito, né?

**Renato Filippelli:** É que o o as informações do débito não tem que tá associada ao anexo, tá?

**Kauan Takeda:** Isso. O anexo tem que tá associado ao débito, né?

**Renato Filippelli:** Isso. Então,

**Kauan Takeda:** É o inverso,

**Renato Filippelli:** a tela tem que abrir só com informações de nome de instituição,

**Kauan Takeda:** né?

**Renato Filippelli:** eh, Eh,

**Renan Santos:** Acho que então a tua a tua ideia funciona, separar as coisas ali, tipo, deixa os dados, isso, deixa os dados separados do que é o documento, né? Aí eu posso excluir o documento, a gente mantém o débito.

  
  

### **00:48:59**

  

**Renan Santos:** O problema de manter o débito é que eu corro o risco. Vamos dizer que a pessoa excluiu o documento aqui. É que legal, posso fazer validações na tela, tá? Mas se a pessoa excluir o documento e aprovar a tese, eu tô com débito cadastrado que não tem um documento associado mais porque eu excluo o documento. Aí acho que é só esse cuidado, tá? De de não é nem permissão aqui, é de é de regra de validação mesmo.

**Marcelo Rodrigues (Marcelinho):** Да.

**Renan Santos:** Tipo, a tela não pode ser concluída a tarefa, só que de novo, a gente cai no problema com uma tarefa genérica. Eu tô eh, vamos dizer que não tem IQ. Eu não posso impedir que aprovechidos. a gente causa um pouco alguns outros problemas aqui,

**Renato Filippelli:** É, eu vejo que o o comercial pode selecionar errado também isso aí,

**Renan Santos:** tá?

**Renato Filippelli:** criar, ele quer excluir. Se não tem nenhum documento, acho que tem que aparecer aí. Não existe nenhum documento associado. Desejo excluir o débito. E aí a gente queria esse recurso para excluir o

**Tatiana Nogueira:** Então, gente,

**Renato Filippelli:** débito.

  
  

### **00:49:56**

  

**Tatiana Nogueira:** eh, eu tô tô ouvindo aqui para tentar entender tudo, não sei se eu tô entendendo certo, mas não vai ter a opção dele excluir um débito. Ele pode excluir o documento porque ele anexou errado,

**Renato Filippelli:** E se ele começou do zero,

**Tatiana Nogueira:** mas o débito que tem que ser citado vai vir,

**Renato Filippelli:** Tati?

**Tatiana Nogueira:** vai vir direto da Lap. A LAP já vai falar, já vai ter constado as regras e não sei se futuramente a política, mas de AAP, ela fala: "Ó, esses são os débitos que precisam ser quitados. O comercial não vai poder mudar isso." Quem que tá cadastrando?

**Renato Filippelli:** É que é ele que tá cadastrando, que tá subindo o documento do JQ.

**Tatiana Nogueira:** o o documento. Beleza, mas qual débito vai ser quitado ou não?

**Renato Filippelli:** É ele hoje não tem nada automático.

**Tatiana Nogueira:** Não, mas hoje o que o Edu criou foi a eh as regras estão no código de quais são os débitos que devem ser quitados e isso sobe na lap.

**Vinicius Rodrigues:** Mas isso é para débitos de IPVA,

**Renan Santos:** Mas é

**Vinicius Rodrigues:** licenciamento.

**Renan Santos:** E é que

**Tatiana Nogueira:** Isso.

**Vinicius Rodrigues:** Agora para IQ externo é o é o comercial coletando junto com o cliente.

  
  

### **00:50:48**

  

**Tatiana Nogueira:** Exatamente.

**Renan Santos:** a gente tá falando débitos aqui, tá? mais pela estrutura, tipo, eu posso, eu talvez eu não devo excluir débitos dos dos outros débitos que não se esse é outro problema,

**Tatiana Nogueira:** Isso. Todos.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Isso.

**Tatiana Nogueira:** Isso.

**Renan Santos:** Esse é um outro problema de eu criar um recurso de delite lá no débit deveria poder deletar

**Tatiana Nogueira:** Tá bom. Agora tá bom. Agora falando de quê? Então, seja interno, externo. Não é o consultor que tem que falar se tem ou não.

**Renan Santos:** os

**Tatiana Nogueira:** A gente roda a política e sabe se ele tem ou não o IQ.

**Marcelo Rodrigues (Marcelinho):** Mas essa política não é só lá em contese e roda.

**Renan Santos:** é que saber que tem Q não não inclui o valor.

**Tatiana Nogueira:** Não,

**Renan Santos:** Tati aqui a gente tem que compar a gente tem que complementar com dados.

**Tatiana Nogueira:** não vou ler.

**Renan Santos:** Esse é o ponto.

**Marcelo Rodrigues (Marcelinho):** Não.

**Tatiana Nogueira:** Mas aí isso vem do

**Renan Santos:** Eu tô isso, mas todos são obrigatórios. Eu preciso colocar os três dados,

**Tatiana Nogueira:** documento.

**Renan Santos:** quatro, se a gente for colocar a data aqui, mais o documento de boleto.

  
  

### **00:51:34**

  

**Renan Santos:** Eles são todos obrigatórios. Se eu excluir o documento de boleto, eu não posso deixar salvar.

**Renato Filippelli:** Угу.

**Tatiana Nogueira:** Uhum.

**Renan Santos:** Eu não posso ter um débito cadastrado lá.

**Tatiana Nogueira:** Uhum.

**Renan Santos:** Não que eu não possa, tá? Eu não deveria ter um débito cadastrado que não tenha o documento associado.

**Tatiana Nogueira:** Não vai gerar um

**Renan Santos:** Não só isso,

**Tatiana Nogueira:** refluxo.

**Renan Santos:** não. Pior que isso, porque o aprovar aqui dessa tarefa, ele não passa por política de novo.

**Tatiana Nogueira:** Uhum.

**Renan Santos:** A gente vai chegar e BSP que vai descobrir lá que documento não tá lá.

**Tatiana Nogueira:** Uhum. Uhum.

**Renan Santos:** um não existind docum et e a gente teria que ter validações nessa nessa tela que hoje é difícil

**Tatiana Nogueira:** Sim.

**Renan Santos:** fazer porque é uma tela genérica para várias várias várias coisas, várias análises,

**Tatiana Nogueira:** É. E validações não deveriam estar na tela,

**Renan Santos:** né?

**Tatiana Nogueira:** né?

**Renan Santos:** Não. Validação que eu digo, eu te pedir impedir que você salve um alguma coisa,

**Tatiana Nogueira:** Ah, tá bom. Beleza.

**Renan Santos:** conclua a tarefa sem terminar o que terminar tarefa, esse tipo de coisa.

  
  

### **00:52:15**

  

**Tatiana Nogueira:** Uhum.

**Renan Santos:** A gente teria essa dificuldade, tá? Por isso que para mim acho para eu entendi que faz sentido que o Renato trouxe ali, não faz não deveria excluir débito nem nada do tipo. O que no caso, né, descobrir o o que lá da lista de débitos, mas se permitir só remover documento sem deixar adicionar outro, sem obrigar a adicionar outro aqui, é um problema. Talvez o que dá para fazer, Érica, é substituir. A gente tem que deixar substituir um boleto, sabe? sem ter o delite dele.

**Erika Miwa Takahama:** Tá,

**Renan Santos:** Aí é o que a gente reassocia

**Erika Miwa Takahama:** mas aí só o boleto ou todos os documentos?

**Renan Santos:** desse.

**Erika Miwa Takahama:** Não posso deletar nenhum.

**Renan Santos:** Aí me quebra, hein? Seria só boleto. Os outros eu não, não, os outros não tem problema de deletar porque os outros não estão associados aqui. Aí eu teria tipo opção de deletar alguns e o do boleto especificamente só substituir.

**Erika Miwa Takahama:** substituir.

**Renan Santos:** Só que não é, tô só jogando ideia, tá? Não acho, ainda não acho que é uma boa ideia. Só tô

  
  

### **00:53:10**

  

**Erika Miwa Takahama:** É só para pensar que

**Vinicius Rodrigues:** Eh, de toda forma, depois que o comercial eh criar o débito e anexar os os arquivos ali,

**Renan Santos:** pensando

**Vinicius Rodrigues:** o time de formalização vai validar isso, né? Se tiver qualquer informação ausente, entendo que formalização deveria voltar de novo pro comercial para, pô, faltou, faltou o anexo, faltou tal informação. Então tem, a gente já tem esse gate, né? Já tem essa validação ali. Eh, então por isso que eu acho que faz sentido deixar substituir um arquivo outro, né? Que você pode ter mandado feito o piloto do gato em vezes do boleto. E aí, pô, quero quero trocar, mando, mando, mandando um novo arquivo e salva.

**Renan Santos:** Acho que entendi teu ponto, cara. Eh, a gente tá falando de tarefa comercial, né? Então, não teria E é problema o comercial remover. O problema é se formalização remover, que não deveria, né?

**Vinicius Rodrigues:** Ah, não deveria.

**Renan Santos:** Sim.

**Vinicius Rodrigues:** Eu entendo que não, né? Nesse nesse primeiro momento, acho que nenhum momento, né?

**Renan Santos:** Tá.

**Vinicius Rodrigues:** Porque a gente comentou que ou é o consultor coletando ou é um processo automático fazendo isso, né?

  
  

### **00:54:11**

  

**Vinicius Rodrigues:** Formalização só deve validar a os dados, não deveria interferir ali ou apagar ou ou mas a gente tem pessoa em que ele pode modificar

**Renan Santos:** Tá.

**Vinicius Rodrigues:** os dados complementares, né? Mas os anexos, eu entendo que talvez ele não deveria ter ter acesso a

**Erika Miwa Takahama:** É, mas o formalização em si,

**Vinicius Rodrigues:** isso.

**Erika Miwa Takahama:** não sei se eu entendi seu ponto, tá? Mas formalização em si, eu acho que não deveria remover documento também, tá? só alterar as informações que são essas daqui de débito,

**Vinicius Rodrigues:** Perfeito.

**Erika Miwa Takahama:** porque pode ter eh ocorrido um erro humano mesmo de de teclin. Eh, mas comercial e eu acho que pode ter um erro humanozinho de pegar os arquivos errados

**Vinicius Rodrigues:** Sim,

**Erika Miwa Takahama:** mesmo.

**Vinicius Rodrigues:** sim. Aí deveria substituir, né? poder

**Erika Miwa Takahama:** É exato.

**Renan Santos:** Acho que funciona. Então, cara, vamos manter só a remoção de documento mesmo, do jeito que a É desenho, acho que aí separado,

**Vinicius Rodrigues:** substituir.

**Renan Santos:** eh, na tarefa de comercial e não permitir remover na tarefa de formalização. Aí a gente não corre o risco de avançar a formalização sem o documento e obrigatoriamente, se tiver errado ali, o formalização teria que ouciar para não ou rejeitar a proposta ou penciar para voltar pro comercial.

  
  

### **00:55:13**

  

**Renan Santos:** Comercial pode remover. A gente ainda não teria validação aqui, tá? Mas a validação, como a formalização já vai validar, não precisa ter em tela, então dá para vai passar. Acho que

**Vinicius Rodrigues:** Boa. E sou a provocação da Tati ali, né, de que ah, que a gente deveria passar por uma política para entender se tem que ou não.

**Renan Santos:** funciona.

**Vinicius Rodrigues:** Hoje a gente faz isso, só que a gente não tem o a informação completa, né? Por isso que a gente tem essa parte de coleta. Mas eu acho que depois a gente poderia entender se a se a gente se a política traz insumos suficientes para a gente entender que o débito deve ser criado e o consultor ou qualquer outro processo automático só complementar as informações. Ou seja, o débito, quem cria o débito não é uma pessoa, ela só complementa os dados. Quem criou foi o foi o resultado da política, sabe? Se a gente pode chegar nesse nesse patamar se se um dia for for

**Renan Santos:** Não sei se não sei se eu entendi.

**Vinicius Rodrigues:** possível.

**Renan Santos:** Você quis dizer o comercial não precisa subir os dados do

**Vinicius Rodrigues:** Não, não, perdão. E o o comercial não precisa criar o débito.

  
  

### **00:56:03**

  

**Renan Santos:** boleto.

**Vinicius Rodrigues:** O débito já vem criado. Ele só tem que complementar as informações faltantes ali que a política não poôde fornecer, entende? Mas a fonte de verdade,

**Renan Santos:** Tipo,

**Vinicius Rodrigues:** se um débito deve ou não existir, deve ser a política, assim como é para os outros

**Renan Santos:** é, no MDO acontece assim,

**Vinicius Rodrigues:** débitos.

**Renan Santos:** né? No MDO ele não sobe o ele não cria um débito, ele sobe um boleto de quê? No documento. Ele só o comercial só coloca em document quando vai pra formalização. Aí é que é que formalização não tem essa etapa de complementar dados, né? Esse que é o ponto que isso é coisa hoje, né? Est antiga não tem. Mas eu concordo da no futuro faz sentido, até porque não vai ter tarefas do futuro pro comercial, né? No futuro faz sentido comercial só subir o boleto e na informalização faz o processo de ver se o boleto tá ali, se tá certo, pegar os dados e imputar os dados nos campos corretos, né? Acho que é um bom bom ponto futuro.

**Erika Miwa Takahama:** É, eu concordo. C'est sonat.

  
  

### **00:56:57**

  

**Erika Miwa Takahama:** também que tem a questão de com essa solução que você falou, V, a gente até poderia direcionar diretamente para para comercial sem ter que passar por formalização, que isso é uma coisa muito ruim assim, porque a gente táciando algo que é óbvio, né, que a gente sabe que a gente a gente precisa que ele envie o documento, mas a gente como a gente tá reutilizando a tarefa, né, a gente vai se faz esse vai e volta.

**Tatiana Nogueira:** É, e é assim, pensando em evolução, é alto serviço, né? Então é ter um componente de débitos pro cliente para ele fazer tudo eh via serviço. Éí complemento que o Vini falou, né? Então, a gente já sabe da informação, o cliente passa, complementa paraa gente e isso chega redondo já no backoce.

**Renan Santos:** Boa. Fechamos mais alguma dúvida? A gente tem uma outra agenda agora.

**Vinicius Rodrigues:** Eh, só só para eh eh formalizar aqui o Renan. Então eu vou tocar Spike e aí eh o time é o time de CJ2 que vai tocar essa parte de

**Renan Santos:** Eu

**Vinicius Rodrigues:** criação do do da aba de débitos ou ou nesse momento vai ser pode ser os dois times. Eu eu queria saber disso para entender se eles têm se eles estão com capacity agora para fazer isso,

**Renan Santos:** entendo que o escopo aqui é todo nosso, cara.

**Vinicius Rodrigues:** tá?

**Renan Santos:** Aí na tenda tesque pronta,

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** depois a gente decide se eles puxam lá ou não, mas não não vai cair nada. tipo num board de de CGo aqui.

**Vinicius Rodrigues:** Tá.

**Renan Santos:** Aa deve ser nossa também,

**Vinicius Rodrigues:** Não,

**Renan Santos:** tá?

**Vinicius Rodrigues:** não necessariamente precisa ser eles, né?

**Erika Miwa Takahama:** É,

**Renan Santos:** Exato.

**Erika Miwa Takahama:** e só para complementar aqui,

**Vinicius Rodrigues:** Tá.

**Erika Miwa Takahama:** eu vou fazer as alterações ainda hoje do que a gente conversou e eu compartilho com vocês.

**Vinicius Rodrigues:** Boa. Muito bom. Valeu.

**Renan Santos:** Beleza.

**Erika Miwa Takahama:** Valeu, pessoal.

**Vinicius Rodrigues:** Tem mais.

**Gustavo Bertolino:** Valeu,

**Vinicius Rodrigues:** Co?

  
  

### **A transcrição foi encerrada após 00:58:49**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr