# **ð Observações**  

 nov. 4, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Luiz Morais](mailto:luiz.morais@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjExMDRUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?usp=drive_web&tab=t.43u74mipbrfl) [Gravação](https://drive.google.com/file/d/1U15g4r8HJWpa30JpmCW1OfJgOfRWVHSg/view?usp=drive_web) 

  
  

### **Resumo**

Desenho do fluxo do garantidor com validação de biometria e regras de aprovação e contratos.  
  
**Fluxo inicial do garantidor**  
Desenho inicial do fluxo substitui verificação anterior para coletar dados do proponente principal.  
  
**Validação e biometria**  
Documentos e biometria rodam via sistema Trust com envio manual do link pelo comercial.  
  
**Simplificação do escopo**  
Primeiro rollout opera com aprovação e reprovação, delegando fluxos complexos para análises manuais.

  
  

### **Decisões**

## **Alinhada**

  - **Tarefa para coleta de dados do garantidor** Ficou alinhado que o primeiro bloco abrirá uma tarefa para o comercial coletar dados cadastrais, de endereço e de vínculo do garantidor.
  - **Uso da versão V1 no cadastro de person** Ficou definido que o cadastro de person do garantidor será realizado utilizando a versão V1 do sistema.
  - **Envio manual do link de biometria** O comercial gerará o link de biometria e o enviará manualmente ao garantidor via chat do WhatsApp.
  - **Processamento da biometria via eventos de backend** Uma aplicação backend escutará o evento de conclusão da biometria para marcar automaticamente o step de customer como concluído.
  - **Postergação da rejeição por falha biométrica** Ficou alinhado que falhas ou esgotamento de tentativas na biometria não rejeitarão o lead imediatamente, deixando essa ação a cargo da política de contratos.
  - **Validação de dados pela política do garantidor** A política do garantidor será responsável por validar a identidade, documentoscopia, biometria e residência.
  - **Exclusão temporária do fluxo de pendenciamento** Para a primeira entrega da iniciativa do garantidor, o escopo de pendenciamento será cortado, contando apenas com aprovação ou rejeição.
  - **Notificação do consultor via CJ2** A notificação para o consultor atuar na tarefa de análise do garantidor será alinhada e puxada junto ao CJ2.
  - **Geração de link para intenção de biometria** A intenção de biometria gerará um link no backoffice para que o consultor envie ao garantidor realizar o processo.
  - **Abertura de step de coleta para residência rejeitada** Caso a checagem do comprovante de residência falhe, um step de coleta será aberto, mantendo a tarefa de análise unificada ao final.
  - **Vinculação dupla de documentos e uploads** Os documentos enviados nos uploads do garantidor deverão possuir links tanto para a person do garantidor quanto para a LAAP do solicitante principal.
  - **Descarte de reabertura de step na assinatura** A reabertura de step de coleta e garantidor na assinatura de contrato será descartada.
  - **Fluxo sequencial de políticas** A execução da política de garantidor e a subsequente política de contratos ocorrerão de forma estritamente sequencial.

  
  

### **Próximas etapas**

  - \[O grupo\] Criar termo de tarefa: Definir uma nomenclatura específica para diferenciar as tarefas do comercial das tarefas de decisão assistida.
  - \[Mateus Alcova, Gustavo Bertolino\] Enviar documentos para Trust: Implementar o envio dos documentos coletados do garantidor para a ferramenta Trust, permitindo a validação automática.
  - \[Luiz\] Provisionar tipo documento: Adicionar novo tipo de documento para gravações de voz no sistema. Realizar pequena analise tecnica para verificar a parametrização necessária.
  - \[O grupo\] Confirmar escopo tarefa: Validar na thread de comunicacao o escopo da tarefa de analise de formalizacao para garantidor. Esclarecer a necessidade de edicao de dados e o uso de relatorios.
  - \[Gustavo Bertolino\] Verificar coleta voz: Investigar junto aos responsáveis o processo de coleta e armazenamento de arquivos de gravação de voz. Definir o fluxo para evitar reinventar procedimentos existentes.
  - \[Ronaldo Dias\] Verificar contatos: Investigar junto ao comercial como contatar o garantidor para envio de links de biometria e outras solicitações.
  - \[Gustavo Bertolino\] Ajustar contratos: Verificar internamente se a plataforma de contratos suporta múltiplas participações e se existem ajustes de template necessários.
  - \[Luiz Morais\] Validar vínculos de documentos: Consultar a documentação sobre a capacidade de realizar múltiplos vínculos para documentos na plataforma.
  - \[Gustavo Bertolino\] Planejar continuidade: Reunir-se com Ronaldo Dias para definir a divisão das tarefas e o plano de continuidade do projeto antes das férias.
  - \[The group\] Revisar prioridades: Revisar as prioridades da iniciativa com a equipe para alinhar as entregas restantes antes do início das férias dos membros.

  
  

### **Detalhes**

**Reprocessamento e Limpeza da Fila DLQ no AWS**: Mateus Alcova relata a necessidade de excluir mensagens diretamente na fila DLQ (Dead Letter Queue) da Amazon Web Services após o reprocessamento manual de uma lap para evitar reprocessamentos indesejados, com confirmação de Mariana Munari e Ronaldo Dias sobre o procedimento manual.

-----

**Monitoramento de Erros e Conversão de Top Up**: Ronaldo Dias e Mateus Alcova apontam que há entradas de top up com erro de solicitação de valor não encontrado (amount not found), registrando 6 propostas ativas no momento, de um total de 39 entradas e 7 assinaturas convertidas.

-----

**Visão Geral do Fluxo do Garantidor**: Gustavo Bertolino apresenta o desenho inicial do fluxo do garantidor, que substitui a verificação anterior de veículo rejeitado pela abertura de um passo de cliente (customer) para coletar os dados do garantidor a partir do proponente principal.

-----

**Diferenciação de Tarefas Comerciais para Coleta de Dados**: Gustavo Bertolino, Ronaldo Dias e Tatiana Nogueira alinham que a coleta de dados do garantidor será realizada por meio de uma tarefa comercial aberta no visualizador de propostas (similar ao fluxo de boleto bancário), distinta do conceito de decisão assistida ([00:00:37](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.pxl39gur0t5w)) ([00:02:28](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.6777hplf6cgu)).

-----

**Escopo de Dados Coletados do Garantidor**: Gustavo Bertolino, Tatiana Nogueira e Mateus Alcova definem que o primeiro bloco de tarefas abertas para o comercial coletará dados pessoais, telefone, endereço, CPF e o vínculo do garantidor junto ao proponente principal ([00:02:56](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.2l8ntrgi46td)).

-----

**Validação de Residência e Documentoscopia**: Tatiana Nogueira e Gustavo Bertolino especificam que, caso o garantidor não seja isento de renda, a política de residência será acionada, permitindo que o comprovante de residência e os documentos de identidade sejam obtidos por meio do proponente principal e anexados via backoffice ([00:03:53](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.z2pj6fplro50)) ([00:06:49](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.r5fzfxfz1gqm)).

-----

**Utilização da Versão de Cadastro de Pessoas**: Aurelio Saraiva questiona se a versão 2 do cadastro de pessoas (Person V2) será utilizada, ao que Mateus Alcova esclarece que o cadastro do garantidor foi implementado utilizando a versão 1 (Person V1) ([00:04:59](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.5gedhrk05poy)).

-----

**Envio de Documentos para Análise no Trust**: Mateus Alcova, Luiz Morais e Gustavo Bertolino identificam que os documentos de identidade coletados precisam ser enviados e vinculados à pessoa (person) do garantidor na plataforma Trust para a validação automática ([00:10:23](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.s6v0fphiwq6f)).

-----

**Geração e Envio Manual do Link de Biometria**: Gustavo Bertolino, Tatiana Nogueira e Aurelio Saraiva discutem a geração do link de biometria, estabelecendo que, para a primeira entrega (rollout), o comercial copiará o link gerado no sistema e o enviará manualmente ao garantidor via chat do WhatsApp, replicando o modelo atual ([00:12:02](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.pt5d176bfcnu)) ([00:17:24](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.pdfvn95xsiu4)).

-----

**Conclusão da Etapa de Biometria e Visualização de Foto**: Gustavo Bertolino, Ronaldo Dias e Mateus Alcova determinam que a etapa de biometria permanecerá em aberto até que a biometria seja concluída pelo garantidor, e Marcelo Rodrigues (Marcelinho) aponta que a visualização da foto do rosto já existe na aba de biometria das propostas para o solicitante, devendo ser ajustada para o garantidor em entregas futuras ([00:17:24](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.pdfvn95xsiu4)) ([00:19:17](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.afimkjekcnb6)).

-----

**Tratamento de Assincronicidade e Eventos para Conclusão da Biometria**: Luiz Morais, Mateus Alcova e Gustavo Bertolino discutem a arquitetura para finalizar a etapa de biometria, decidindo que uma aplicação de backend escutará o evento de conclusão emitido pelo sistema para marcar o passo do cliente (customer) como concluído, dado que não há um orquestrador de jornada ativo nesse fluxo externo ([00:32:32](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.l7yqig3q19ms)).

-----

**Coleta de Gravação de Voz via Twilio**: Gustavo Bertolino, Ronaldo Dias e Luiz Morais abordam a coleta da gravação de voz realizada via Twilio, alinhando que o arquivo de áudio será inserido manualmente no backoffice, com Luiz Morais confirmando a necessidade de parametrizar um novo tipo no sistema de documentos (documents) e respeitar o limite de 50 megabytes ([00:36:14](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.223a2rbl4b2f)).

-----

**Tratamento de Expiração de Tentativas de Biometria**: Gustavo Bertolino, Marcelo Rodrigues (Marcelinho) e Ronaldo Dias debatem o tratamento para o esgotamento de tentativas de biometria (vinculado ao tempo de expiração do link de S3 de 30 minutos), alinhando com as diretrizes do time antifraude que o fluxo não deve rejeitar o cadastro imediatamente na tela para evitar dar feedback a fraudadores ([00:39:25](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.jj64ai8h0pno)) ([00:41:35](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.gceml04p5ly2)).

-----

**Diretriz Final sobre Falhas de Biometria e Validação de Contrato**: Gustavo Bertolino, Ronaldo Dias e Luiz Morais concluem que, em casos de esgotamento ou falha nas tentativas de biometria, o sistema marcará a etapa como concluída (completed), delegando a reprovação final para a política de contratos, conforme a preferência do time antifraude ([00:46:09](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.muwqn7jgxku)).

-----

**Validação de Identidade e Política do Garantidor**: O participante Gustavo Bertolino levantou dúvidas sobre se a validação de identidade, documentoscopia, biometria e residência estariam incluídas na política do garantidor. O participante Mateus Alcova esclareceu que se trata de uma separação lógica e que todos esses itens integram a mesma política. Além disso, Gustavo Bertolino apontou que, caso a política apresente alguma indecisão ou resultado inconclusivo, o caso será direcionado para uma zona cinzenta (\*greyzone\*) para análise manual de formalização, consolidando o entendimento de que a política automatiza a validação inicial e delega pendências para analistas humanos ([00:48:13](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.1dex32p7j9u0)).

-----

**Escopo da Tarefa de Análise do Garantidor**: Gustavo Bertolino questionou o escopo da nova tarefa específica de análise do garantidor no backoffice e se esta apenas espelharia a análise de formalização atual. A participante Tatiana Nogueira sugeriu confirmar com a equipe de negociação (\*trade\*), acrescentando que a edição de dados pessoais deve ser tratada como uma iniciativa separada e não vinculada ao garantidor. O participante Ronaldo Dias reforçou que os documentos de gravação, comprovante de residência e identidade estarão visíveis, ficando decido que a tarefa seguirá a estrutura básica dos relatórios da política, pendente de confirmação final com a equipe de negociação ([00:49:47](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.ki2i0adfxdm5)).

-----

**Visualização de Biometria e Decisões Assistidas**: Ronaldo Dias expressou dúvidas sobre a exibição da biometria na interface, ponderando se seria necessário exibi-la no visualizador de propostas. O participante Aurélio Saraiva sugeriu disponibilizar um link de acesso direto via \*Person\*, o que Marcelo Rodrigues (Marcelinho) apoiou para simplificar o processo. Mateus Alcova mencionou a existência de três novas etapas de decisão assistida, mas diante da complexidade, Ronaldo Dias propôs cortar o fluxo de retorno e pendências no primeiro momento, focando estritamente em aprovação ou rejeição para acelerar a entrega de valor ([00:51:53](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.kwcde7hi0gmt)) ([00:54:34](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.bw9kdlx7z502)).

-----

**Contato com o Garantidor e Notificações**: Ronaldo Dias apontou a necessidade de verificar se o sistema cria um contato no Hermes para o consultor conseguir falar com o garantidor, visto que a biometria exige comunicação direta e não por intermédio do solicitante principal. Tatiana Nogueira e Ronaldo Dias alinharam que a notificação ao consultor quando a tarefa for aberta será resolvida por meio de integração com o CJ2, enquanto Mateus Alcova ponderou que isso também envolve integrações com o CM Bridge. Ronaldo Dias encerrou o ponto comprometendo-se a confirmar com a equipe comercial os detalhes sobre o acesso ao contato do garantidor ([00:56:07](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.ej1jv44fuf0z)).

-----

**Etapas de Biometria, Residência e Identidade**: Ronaldo Dias detalhou o fluxo operacional informando que a intenção de biometria gerará um link no backoffice para envio ao garantidor, escutando um evento de segurança (\*trust\*). Para o comprovante de residência, caso a validação automatizada falhe, abrir-se-á uma etapa específica de coleta. Em relação à identidade, Ronaldo Dias e Luiz Morais confirmaram que a documentoscopia rodará através de um bureau externo, gerando pontuação (\*score\*) e dados consultados via sistema de segurança (\*trust\*) ([00:59:36](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.rerbd3lnavzq)) ([01:01:28](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.689llcgg7d2y)).

-----

**Comprovação de Vínculo e Regras de Aprovação**: Gustavo Bertolino apresentou documentação detalhando os tipos de documentos necessários para comprovar o vínculo familiar ou legal, o que exigirá tipagens correspondentes no front-end para o uso da equipe comercial. Ronaldo Dias e Mateus Alcova convergiram no entendimento de que a política do garantidor gerará sempre zona cinzenta (\*greyzone\*) e análises manuais para itens complexos como áudio e vínculo, descartando aprovações totalmente automáticas nesta fase inicial devido ao risco de fraudes ([01:03:33](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.t0zm8e2pi4hh)).

-----

**Integração de Contratos e Vínculo de Documentos no Backoffice**: Gustavo Bertolino levantou questões sobre os modelos de contrato, enquanto Ronaldo Dias afirmou que o sistema de contratos suporta múltiplos participantes. Mateus Alcova identificou um problema crítico em que os documentos enviados do garantidor estavam vinculados apenas à pessoa e não à aplicação do empréstimo (\*LAAP\*), impedindo que o analista de formalização os visualizasse. Aurélio Saraiva confirmou que o sistema suporta múltiplos relacionamentos simultâneos, permitindo associar o documento tanto à pessoa quanto à aplicação do solicitante principal ([01:07:24](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.f0bvri5vzwpm)) ([01:09:11](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.qmfw6n9p6t8q)).

-----

**Simplificação do Escopo e Sequenciamento de Políticas no Primeiro Rollout**: Gustavo Bertolino confirmou que o fluxo do primeiro lançamento (\*rollout\*) operará exclusivamente com aprovação e reprovação, descartando fluxos de pendência e reaberturas na etapa de assinatura de contratos, conforme concordaram Mateus Alcova e Marcelo Rodrigues (Marcelinho). Adicionalmente, Gustavo Bertolino esclareceu que a verificação de identidade (\*KYC\*) rodará apenas para o solicitante principal, uma vez que a política do garantidor já possui validações próprias, e que a execução entre a política do garantidor e a política de contratos ocorrerá de forma estritamente sequencial ([01:16:08](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.te5ug7yi2gys)).

-----

**Planejamento de Prazos, Férias e Distribuição de Tarefas**: Gustavo Bertolino alertou que sexta-feira será seu último dia de trabalho antes de entrar de férias na segunda-feira, necessitando de um alinhamento urgente com Ronaldo Dias sobre a divisão das tarefas pendentes. Vinicius Rodrigues observou que Mateus Alcova também tirará férias no mesmo período, restando apenas Vinicius e Mari na equipe técnica, enquanto Marcelo Rodrigues (Marcelinho) focará em edições e Vinicius na análise de crédito. Diante do déficit de capacidade, Gustavo Bertolino combinou puxar Ronaldo Dias para revisar o planejamento e definir os próximos passos da iniciativa ([01:19:10](https://docs.google.com/document/d/1jY4YcMKp9Z29wsvBtQNYHSy4aHgSE26PGi3TS-qovsw/edit?ouid=108913238464406425154#heading=h.387z8xagqj5n)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=xjDIL0-TssHSuqdFzSonDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 4, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** e aí lá ele vai pegar os dados do garantidor, até comprovante de residência, se for o caso, eh, grau de parentesco lá também. Aí depois disso que vai criar person do garantidor e abrir. Não sei se é outra tarefa, mas daí que a gente vai conseguir habilitar para entrar em contato com o garantidor, pedir biometria e assinatura.

**Mateus Alcova:** Então, tá na fala aí,

**Ronaldo Dias:** A pode lá,

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** Ronaldo.

**Ronaldo Dias:** eu ia só confirmar.

**Gustavo Bertolino:** eu acho

**Ronaldo Dias:** A gente tá abrindo uma tarefa tipo bank slip ali, certo? Um step novo. Customer só pro só pro backf.

**Mateus Alcova:** Isso só pro garantidor, não,

**Ronaldo Dias:** Isso.

**Mateus Alcova:** só pro não,

**Ronaldo Dias:** Próprio consultor.

**Mateus Alcova:** não pro backoffice. É isso. É, não, calma, calma.

  
  

### **00:00:37**

  

**Mateus Alcova:** Ela é um step de customer, eh, e tem a marcação de uma tag na lap, tá? Eu tinha falado com sobre esse tópico, aí o Renan tinha comentado que inicialmente a gente não acho não lembrou ao certo que ele tinha comentado, mas eh a gente tinha tocado nesse assunto mesmo. Eh isso aí ficou pausado, tá, Tati? acabou que a fiture do garantidor ela avançou e esse ponto de como o consultor iria ficar sabendo se é um garantidor ou não, eh, ficou como pós, né? E no caso ele iria saber com eh, como que chama aquela fila de eh de a que o pessoal de CJ Tá implementando, que é o transbordo, né?

**Tatiana Nogueira:** transbordo,

**Mateus Alcova:** Eh, eles iriam ficar sabendo dessa, essa seria a única forma, né? Com transbordo de A, tá? Ou seja,

**Tatiana Nogueira:** mas não a primeira etapa,

**Mateus Alcova:** o cliente que entraram

**Tatiana Nogueira:** a etapa do garantidor em si. A primeira etapa pro consultor saber que existe garantidor e tem que entrar em contato para pegar os dados dele vai ser uma tarefa mesmo.

  
  

### **00:01:47**

  

**Tatiana Nogueira:** O que vai ser transgordo é tipo, vamos mandar uma mensagem pro garantidor falando, ó, você tem que fazer biometria, você tem que fazer assinatura. Aí se ele eh não fizer, ele fica no limbo. Se ele responder, transborda e o consultor poderia atuar. É isso?

**Gustavo Bertolino:** Nossa,

**Mateus Alcova:** não.

**Gustavo Bertolino:** eh,

**Mateus Alcova:** Isso ainda tá T.

**Gustavo Bertolino:** acho que vamos separar por blocos,

**Mateus Alcova:** Eh,

**Tatiana Nogueira:** É isso.

**Gustavo Bertolino:** tipo,

**Mateus Alcova:** exato.

**Gustavo Bertolino:** vamos focar primeiro nessa etapa do garantidor para coletar de para coleta de dados. Aqui é só isso.

**Tatiana Nogueira:** Com o proponente principal,

**Gustavo Bertolino:** A gente só vai coletar dados do garantidor.

**Mateus Alcova:** Isso,

**Tatiana Nogueira:** tá?

**Gustavo Bertolino:** Isso é,

**Mateus Alcova:** isso.

**Tatiana Nogueira:** Perfeito.

**Gustavo Bertolino:** vamos tirar da jogada aqui a assinatura aí.

**Mateus Alcova:** Vamos o backoffice ali,

**Tatiana Nogueira:** Tá bom.

**Mateus Alcova:** a decisão.

**Gustavo Bertolino:** Beleza.

**Mateus Alcova:** Eh,

**Tatiana Nogueira:** E isso é decisão assistida.

**Mateus Alcova:** o Zorro CRM. Não, não é,

**Gustavo Bertolino:** Isso.

**Mateus Alcova:** não é decisão assistida.

  
  

### **00:02:28**

  

**Tatiana Nogueira:** Hum.

**Mateus Alcova:** É em tarefas lá no backofice, na, sabe,

**Tatiana Nogueira:** Ah,

**Mateus Alcova:** o comercial quando ele,

**Tatiana Nogueira:** é isso.

**Mateus Alcova:** isso você chama de decisão assistida também.

**Tatiana Nogueira:** Aham.

**Gustavo Bertolino:** Tá.

**Ronaldo Dias:** Não,

**Tatiana Nogueira:** Tarefa é decisão assistida.

**Gustavo Bertolino:** Vamos,

**Ronaldo Dias:** não, não,

**Gustavo Bertolino:** vamos.

**Ronaldo Dias:** não, não.

**Gustavo Bertolino:** Não,

**Ronaldo Dias:** É, vamos dividir os conceitos.

**Mateus Alcova:** É diferente.

**Gustavo Bertolino:** não.

**Tatiana Nogueira:** Eita.

**Ronaldo Dias:** É diferente.

**Mateus Alcova:** É,

**Ronaldo Dias:** É diferente.

**Mateus Alcova:** vamos dividir.

**Gustavo Bertolino:** Eh,

**Tatiana Nogueira:** Humã.

**Ronaldo Dias:** Decisão assistida é lá gerenciador de tarefas e fica na estrutura de decisão assistida.

**Mateus Alcova:** É isso,

**Tatiana Nogueira:** Isso não vai tá lá.

**Ronaldo Dias:** Não vai tá lá.

**Mateus Alcova:** isso.

**Ronaldo Dias:** Vai tá igual a do boleto.

**Tatiana Nogueira:** Onde que vai tá?

**Ronaldo Dias:** Do boleto de quê?

**Tatiana Nogueira:** Ah, tá bom.

**Mateus Alcova:** É.

**Ronaldo Dias:** Que é uma tarefa que fica na aba de tarefas do visualizador de propostas. É isso. Correto?

**Gustavo Bertolino:** isso aí, vamos chamar de tarefas abertas aqui.

  
  

### **00:02:56**

  

**Tatiana Nogueira:** Tá bom.

**Gustavo Bertolino:** Tarefa. Eh,

**Ronaldo Dias:** Tarefas.

**Gustavo Bertolino:** aí fica fica fica inclusive um

**Mateus Alcova:** tarefas pro comercial.

**Tatiana Nogueira:** Tá

**Gustavo Bertolino:** pronto, fica inclusive como uma uma missão, criar um termo pra gente diferenciar essa tarefa do comercial paraa tarefa de decisão assistida.

**Tatiana Nogueira:** boa,

**Mateus Alcova:** Eh Так.

**Gustavo Bertolino:** São duas coisas diferentes, tá?

**Tatiana Nogueira:** boa.

**Gustavo Bertolino:** Então aqui esse primeiro bloco vai abrir uma tarefa do comercial aberta para

**Tatiana Nogueira:** Beleza.

**Gustavo Bertolino:** ele coletar os dados do carentidor através do contato dele com o solicitante,

**Tatiana Nogueira:** Propon.

**Gustavo Bertolino:** certo?

**Tatiana Nogueira:** Perfeito.

**Gustavo Bertolino:** Então, beleza. Aí, eh, qual que é o escopo aqui? Quais são os dados? Dados de telefone, dados pessoais, de endereço, certo?

**Tatiana Nogueira:** O vínculo.

**Mateus Alcova:** O vínculo.

**Gustavo Bertolino:** Tá,

**Mateus Alcova:** Isso mesmo.

**Gustavo Bertolino:** o vínculo já vai ser marcado aqui também,

**Mateus Alcova:** CPF vai ser marcado também.

**Tatiana Nogueira:** Uhum. M.

**Gustavo Bertolino:** tá bom? Eh, beleza. Aí, feito isso, ele vai concluir essa tarefa de coleta dos dados do garantidor.

  
  

### **00:03:53**

  

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** Com isso,

**Mateus Alcova:** Criando a persa.

**Gustavo Bertolino:** com beleza?

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** Aí criando e completada essa essa essa etapa, ele vai abrir essas quatro esses quatro principais blocos aqui, cinco, na verdade, né? Pode falar.

**Tatiana Nogueira:** Tá, do primeiro bloco ainda, se ele for não for isento de renda, a gente vai rodar política de renda, não, residência, vai rodar política de residência. Se falar, ah, não mora junto, né? Se ele não for isento, precisar mandar o comprovante de residência, pode ser através também e do solicitante

**Gustavo Bertolino:** Tá bom? Aí, tipo,

**Tatiana Nogueira:** documentoscopia também.

**Gustavo Bertolino:** isso vai, tá? Eh, entendo que vai ter essa etapa aqui para ele justamente abrir a a o step de isenção de de residência. Na verdade, é esse aqui, ó. vai abrir o step de insenção de residência, se precisar do comprovante, vai abrir essa step de customer.

**Tatiana Nogueira:** Ah, boa. Tá bom.

**Gustavo Bertolino:** E aí lá no backoffice vai ter o vai ter o modal pro

**Tatiana Nogueira:** Espaço para anexar.

  
  

### **00:04:59**

  

**Gustavo Bertolino:** comercial entrar em contato com um garantidor ali via solicitante para pegar esse comprovante até aí tudo certo. Pode falar, Auréliia.

**Aurelio Saraiva:** Eh, não, não, eu só fazer uma pergunta simples aí, é se a gente já vai considerar já usar a pera V2 aí para simplificar esse o fluxo depois de edição, né?

**Gustavo Bertolino:** Boa,

**Mateus Alcova:** Ah, bora,

**Gustavo Bertolino:** boa pergunta.

**Mateus Alcova:** eu já

**Gustavo Bertolino:** Eu não tô contemplando isso por agora assim, porque eu entendi que isso seria feito de maneira separada.

**Mateus Alcova:** é Orélio,

**Tatiana Nogueira:** até desse ponto.

**Mateus Alcova:** eu já até cadast,

**Tatiana Nogueira:** Fala aí, Mati,

**Mateus Alcova:** eu só ia falar que eu já cadastrei na V1 mesmo,

**Tatiana Nogueira:** desculpa.

**Mateus Alcova:** tá, Orélio? Tá, a person já isso é,

**Aurelio Saraiva:** Ah, já tá, já tá na V1 já o garante do já. Ah, tá.

**Mateus Alcova:** ele é cadastrado como V1,

**Aurelio Saraiva:** Não, não. Beleza, beleza.

**Mateus Alcova:** tá bom?

**Aurelio Saraiva:** Tá beleza. Então,

**Tatiana Nogueira:** É, até que tem que ver isso, Aurélio, por conta do problema em TPUAP, né, que daí não encontra.

  
  

### **00:05:49**

  

**Tatiana Nogueira:** Eh, depois a gente fala de top, tá?

**Aurelio Saraiva:** se depois a gente fala desse ponto aí. Uhum.

**Mateus Alcova:** Eh, Tati, ontem também eu e Cug a gente fez o repasse, né? E acho que seria bem importante a gente se passar como um papel do comercial que ele vai entrar em contato com o solicitante para ter esses dados de person, certo? Nesse momento já é uma gravação DCH aí, certo? ou não. Ele vai ligar prosso,

**Tatiana Nogueira:** da gravação de voz. Você tá falando? Não. Eh,

**Mateus Alcova:** a gravação de voz é somente com

**Tatiana Nogueira:** aí tem que ser com com garantidor. A gravação é as é assim de toda a listinha de coisas que

**Mateus Alcova:** o garantidor. Então, tá,

**Tatiana Nogueira:** a gente precisa do garantidor, tem coisas que são exclusivas que só o garantidor pode fazer, que é a parte de biometria, assinatura e gravação de voz.

**Mateus Alcova:** tá? Eu só quis dizer paraa gente, porque assim, o workflow ele ele precisa ter os dados essenciais para cadastrar person primeiro e aí depois que ele abre os novos steps.

  
  

### **00:06:49**

  

**Mateus Alcova:** É isso que eu tô querendo trazer aqui. Então, como que fica o fluxo pro comercial? Talvez o comercial já possa, tudo que não roda, roda uma validação, eh, eh, no caso, por exemplo, o comercial, ele poderia pedir os dados de para cadastrar person ali o documento de de identidade já no primeiro contato pro solicitante, né, Gu, que que você só tô querendo trazer esse ponto,

**Gustavo Bertolino:** É,

**Mateus Alcova:** né, da gente se passar como

**Gustavo Bertolino:** po, se ele tiver um lugar para ele guardar esses esses arquivos e não somente precisar já anexar,

**Mateus Alcova:** Ja.

**Gustavo Bertolino:** ele poderia fazer isso já na primeira ligação. No. Agora, se vocês falarem, não, ele não tem onde guardar, ele tem que ter o step ali aberto com o modal ali de anexar para então pedir pro cliente já fazer o anexo imediatamente. Aí a gente precisa decidir isso também, tá, pessoal?

**Tatiana Nogueira:** Não, assim, o que eu alinhei com o time de risco é para deixar pro proponente principal tudo, tudo isso, documentoscopia, eh documento de residência, se precisar, eh, vínculo, documento de vínculo, eh, quer dizer, não sei se precisa de documento de vínculo,

  
  

### **00:07:52**

  

**Ronaldo Dias:** Так.

**Tatiana Nogueira:** acho que o vínculo é só Não, precisa do documento de vínculo, acho. Eh, e os dados, tudo pode ser com proponente principal, mas que que eu acho? Eu acho que a gente tem que deixar o espaço nesse eh para anexar esses documentos, tanto quando for via proponente principal quanto for garantidor, porque assim, pode ser que ele fala: "Ah, eu não tenho, pede, pede lá pro paraa minha esposa ou pede lá", sabe?

**Gustavo Bertolino:** Угу.

**Tatiana Nogueira:** Então,

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** eu acho que eu deixaria

**Ronaldo Dias:** mas gente, eu acho que é indiferente esse ponto, porque a tarefa vai existir. Se o consultor tá falando com garantidor ou com proponente, a gente não tem nem como controlar. Eh, ele pode falar com um, falar com outro, pedir documento para um, ele que vai imputar ali na onde tem que colocar.

**Gustavo Bertolino:** Tudo bem, mas ele vai precisar abrir, ele vai precisar ter a a a step ou a etapa aberta para então ele fazer essa solicitação?

**Ronaldo Dias:** Eu entendo que sim.

**Gustavo Bertolino:** Acredito que não.

  
  

### **00:08:45**

  

**Ronaldo Dias:** Não, eh, sim, ele precisa ter a uma um step para poder fazer o para ele saber até o que ele precisa pedir e, por exemplo, né? Então vai, sei lá, entre falei inicialmente, eu vou falar com o solicitante, vou pegar todos os dados.

**Gustavo Bertolino:** Não, mas por exemplo,

**Ronaldo Dias:** Eu acho pouco provável que a pessoa já vai ter um RG do garantidor ali na lata.

**Gustavo Bertolino:** por porque ele já poderia pedir o o RG aqui nesse momento para então depois imputar o RG nesse step de customer aqui. Não,

**Ronaldo Dias:** Sim,

**Mateus Alcova:** Assim que a step abrir.

**Ronaldo Dias:** ele já pode pedir,

**Mateus Alcova:** É,

**Ronaldo Dias:** ele já pode pedir e ele vai completar essa tarefa porque o que ele precisa fazer, ele completou, ele vai na outra e anexa. Acho que é isso. Não tem,

**Mateus Alcova:** é, é boa.

**Ronaldo Dias:** se ele tá em contato com o solicitante ou com garantidor, ele precisa resolver, ele precisa garantir que ele recebe o documento e ele anexa.

**Mateus Alcova:** É, nesse primeiro contato é impossível ser com garantidor, eu acho, Ronaldo, sempre com solicitante.

  
  

### **00:09:38**

  

**Ronaldo Dias:** É,

**Mateus Alcova:** Aí é isso que eu tô querendo dizer.

**Ronaldo Dias:** não tem nenhum contato ainda, né?

**Mateus Alcova:** É exato.

**Ronaldo Dias:** Não ten nem o dado dele ainda.

**Mateus Alcova:** Se já se a gente já emenda uma outras perguntas pedindo mais dados futuros, entendeu? Só pro comercial não precisar ligar de novo. Ah, agora eu preenchi aqui. Você me dá o RG, por favor? Aí depois liga de novo agora, tal. Entendeu?

**Ronaldo Dias:** É,

**Mateus Alcova:** M.

**Ronaldo Dias:** mas acho que o comercial, acho que como atendimento comercial é importante ele saber o que ele precisa mandar, né? Talvez o que mude ele vai precisar ver depois a isenção da do documento de residência. Esse é o único que ele precisa checar com mais calma. Mas ele já deveria saber de que ele precisa do RG, que ele precisa de tal coisa, que ele isso aí já dá para deixar brifado. Mas o preenchimento no sistema, eu acho que é da forma como tá desenhado aqui. Ele completa a primeira parte e a gente abre as demais.

  
  

### **00:10:23**

  

**Gustavo Bertolino:** Tá. E deixa eu entender uma coisa aqui para então pular pro pro link de biometria, que é uma das dúvidas principais aqui minhas. Esse de coletar o documento de identidade, uma vez que ele coletou, ele vai anexar lá no backoffice e vai ter alguma validação automática que vai rodar em sequência. A gente precisa colocar alguma validação automática em seguida ou isso vai ser usado lá só na frente na política de garantidor?

**Mateus Alcova:** Eu tinha entendido só lá na frente,

**Ronaldo Dias:** Oh. Ela

**Mateus Alcova:** tá? Quando a pasta fecha, tanto do garantidor quanto do solicitante,

**Gustavo Bertolino:** Так.

**Mateus Alcova:** aí roda a política do garantidor que já vai analisar. Essa até uma dúvida minha, como a política faz isso, né? Se ela pega o documento, como ela valia isso?

**Ronaldo Dias:** pega o resultado da análise de Trust. Quando você sobe a biometria, Trust já tga uma execução de política ali. O que ela faz,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** Não,

**Ronaldo Dias:** na verdade,

**Gustavo Bertolino:** mas

**Mateus Alcova:** entendi.

**Ronaldo Dias:** ela olha o resultado dessa política.

  
  

### **00:11:15**

  

**Mateus Alcova:** Ela só olha o resultado da política, tá?

**Ronaldo Dias:** Isso

**Gustavo Bertolino:** então, uma vez que coletou vai ter que ter o envio desse documento para trust em algum momento.

**Ronaldo Dias:** é,

**Gustavo Bertolino:** Mas em em que momento que vai ocorrer isso?

**Ronaldo Dias:** tem que passar por trush logo após a coleta.

**Gustavo Bertolino:** a gente Então aí esse ponto,

**Ronaldo Dias:** Não.

**Gustavo Bertolino:** tipo, então nessa caixa aqui, ó, não tá só o não deve ter só o step de customer,

**Mateus Alcova:** Eh, faltou isso. Faltou enviar para trush.

**Gustavo Bertolino:** deve ter também é tem que enviar para trush que é a valida o é a validação automática

**Mateus Alcova:** É,

**Gustavo Bertolino:** lá.

**Mateus Alcova:** é, vacile. Eu, eu só refinei de subir em documents link com a lá.

**Luiz Morais:** É, na verdade tem que subir isso, isso que eu ia falar, tem que enviar para documentar a análise.

**Mateus Alcova:** É, desculpa.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Vinculando com a person do garantidor,

**Gustavo Bertolino:** então,

**Mateus Alcova:** tá? A gente vai fazer isso, tá? dois sobem documents vinculando com a person do garantidor.

  
  

### **00:12:02**

  

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** porque nas tarefas que foram quebradas aqui, eu acho que não tem essa parte, né, de também acionar a validação automática, né?

**Mateus Alcova:** não, não tem go.

**Gustavo Bertolino:** Tá, tá bom.

**Mateus Alcova:** Ah.

**Gustavo Bertolino:** Boa aí. Eh, beleza. Vamos pro pro link de biometria. Então, hoje eu perguntei pro pessoal lá da operação formalização e eles falaram que perguntaram se era possível enviar esse link de maneira automática, mas eu tinha entendido que nesse primeiro rollout a gente simplesmente vai eh delegar isso pro comercial, ou seja, o comercial vai ter o step aberto lá, ele vai clicar no link aqui, esse link de biometria vai ser gerado e ele precisa eh levar eh levar esse link até o o garantidor, dado que ele já vai ter o contato aqui do garantidor nesse momento, ele poderia até mandar esse link diretamente para o para o garantidor pelo pelo pelo chat ali pelo WhatsApp,

**Tatiana Nogueira:** What?

**Gustavo Bertolino:** né?

**Tatiana Nogueira:** É,

**Gustavo Bertolino:** Aí podemos seguir assim,

**Tatiana Nogueira:** eu é,

**Gustavo Bertolino:** Tati?

**Tatiana Nogueira:** eu tô até vendo a trad que eles falaram: "Ah,

  
  

### **00:13:15**

  

**Ronaldo Dias:** Hai

**Tatiana Nogueira:** para ser automático e tal,

**Gustavo Bertolino:** É,

**Tatiana Nogueira:** né?" Aí falaram até de documentoscopia,

**Gustavo Bertolino:** eu acho que

**Tatiana Nogueira:** nada a ver documentoscopia. documentoscopia. Eu entendo que a gente vai pegar o proponente principal,

**Ronaldo Dias:** بس

**Tatiana Nogueira:** pede pede lá, eh, a gente pede para ele, ele envia a identidade lá do do garantidor e aí no momento que anexar lá no portal de operações, rodaria ali a validação, né? Eh, acho que eu tô entendendo isso. Só queria confirmar se vai validar o a documentoscopia do garantidor sobre a biometria. Eh, eu acho que pode ser isso mesmo, tipo, o comercial vai ter que mandar o link lá pro pro cliente. Eh,

**Ronaldo Dias:** Eh Eu eu não

**Tatiana Nogueira:** eu só não sei se é fácil a gente criar uma mensagem automática disso. Se for aí eu f É

**Ronaldo Dias:** acho que é uma boa mandar automático, tá? Opinião aqui, porque a gente mandaria logo depois do solicitante principal fornecer os dados ali em cima.

**Tatiana Nogueira:** uhum não,

**Ronaldo Dias:** Imagina você como cliente,

  
  

### **00:14:07**

  

**Tatiana Nogueira:** mas eu posso dar um delayzinho,

**Ronaldo Dias:** nada brota uma mensagem de biometria para mim da Acreditas,

**Tatiana Nogueira:** né? É,

**Ronaldo Dias:** que eu nem sei do que se trata direito.

**Tatiana Nogueira:** mas a mensagem foi: "Olá, acabei de falar com fulano". Aí bom o nome da pessoa, né?

**Ronaldo Dias:** É,

**Aurelio Saraiva:** Não,

**Ronaldo Dias:** é isso.

**Aurelio Saraiva:** mas pera aí só eh mas a gente tá falando de automático.

**Gustavo Bertolino:** É, eu não queria

**Aurelio Saraiva:** É assim, automático ele dispara sozinho ou eu tenho o botão de enviar e ele manda o link, a mensagem e tudo sozinho. Assim, é que a gente tem alguns processos que eu posso simplificar, né? Uma coisa eu copiar o link e ter que escrever a mensagem,

**Tatiana Nogueira:** Uhum.

**Aurelio Saraiva:** mandar pra pessoa, outra coisa só clicar em enviar,

**Tatiana Nogueira:** clicar no botão

**Aurelio Saraiva:** né?

**Ronaldo Dias:** Botão enviar.

**Aurelio Saraiva:** E manda pra pessoa que pode simplificar, né? Porque esse primeiro, né? Tipo, clicar no link, mandar mensagem, isso é o que a biometria já faz, né?

  
  

### **00:14:47**

  

**Aurelio Saraiva:** Se eu não me engano, né?

**Luiz Morais:** Não, mas a biometria a gente faz, mas eh Tá para mudar para que o próprio a própria BU envie o link.

**Aurelio Saraiva:** Ah, tá.

**Luiz Morais:** Próprio adulto envi

**Aurelio Saraiva:** Mas é que a gente tem lá na Mas a gente tem aquela aba de biometria, né, em personal que faz isso, né?

**Luiz Morais:** daí, para ser sincero, eu não conheço essa aba ainda.

**Aurelio Saraiva:** É lá na em Persa.

**Gustavo Bertolino:** que aba que Ja.

**Aurelio Saraiva:** Eh, se vou digitar um CPF aí em Person, né? Eh, em produção tem ou qualquer lugar aí, né?

**Luiz Morais:** Esse a gente manda hoje para Autofim. E aí eles vão mudar.

**Aurelio Saraiva:** Ali, ó. Biometria. Quer ver? E aí tem esse esse ponto aí, tá? Eh, ali, ó, criar, tá? Clica ali em criar biometria. Ah, tá. que aí você seleciona, por exemplo, o externo ID, por exemplo, né? Eh, você seleciona BU, você manda o fluxo ali, quer ver? Clica no fluxo ali, só para ver o que que é.

  
  

### **00:15:48**

  

**Gustavo Bertolino:** Esse aqui.

**Aurelio Saraiva:** Não, no fluxo em cima, na para criar isso,

**Marcelo Rodrigues (Marcelinho):** Um segundo.

**Mateus Alcova:** no campo fluxo ali.

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Bertolino:** Ah, ok. Ok.

**Aurelio Saraiva:** ó, consignado, sei lá, qualquer coisa do gênero, não sei o que que é significa cada um deles,

**Tatiana Nogueira:** Ah.

**Aurelio Saraiva:** né? E sei lá, digita XX aí e mandar criar. É, não funcionou aí, mas eh o processo aí ele mandava mensagem automaticamente já ele pegava as dados do contato da person, né, e já mandava isso para eh isso aí,

**Gustavo Bertolino:** já mandava pro cliente.

**Aurelio Saraiva:** tá? Já mandava pro cliente, tá? Yeah. É, não sei se tem ali,

**Mateus Alcova:** Лок.

**Aurelio Saraiva:** tá? Mas é assim, esse é um livro de automação que isso aí faz sentido às vezes ter, sabe? Em vez de só mandar o link, tá?

**Gustavo Bertolino:** É,

**Aurelio Saraiva:** Porque isso certa forma evita fraude,

**Gustavo Bertolino:** mas meu meu medo é isso aqui.

**Aurelio Saraiva:** tá?

**Gustavo Bertolino:** Tudo tá baseado na V2 e a gente tá com a lap lá apontando para V1, né?

  
  

### **00:16:39**

  

**Gustavo Bertolino:** Então pode ser que os dados não estejam corretos aqui quando aparecer aqui, entendeu? Esse é o problema também.

**Aurelio Saraiva:** Sim,

**Mateus Alcova:** É sim.

**Tatiana Nogueira:** É,

**Mateus Alcova:** Tem que tá sempre lembrando disso.

**Gustavo Bertolino:** o

**Tatiana Nogueira:** eu acabei de acabei de desculpa,

**Aurelio Saraiva:** isso aqui é VT2 também.

**Tatiana Nogueira:** acabei de responder uma mensagem que a Bruna tava falando ah de ter o uma hub pro garantidor para ter para fazer biometria, não sei que elá. Isso é alto serviço, né? Daí eu falei para ela, não vai ter agora esse back log. Então acho que a gente pode ir no geral, nessa linha assim, tipo garantidor não vai ter alerviço. É como é hoje, é manual. Então tem que pegar a biometria, comercial vai falar com ele, vai mandar o link. Ah, tem que pegar a assinatura. Comercial vai mandar o link, ele vai assinar, sabe? Tipo, então do jeito que é hoje, a gente vai replicar. Então, respondendo, Gu, eh, se for até mais fácil o desenvolvimento, a gente disponibiliza o link lá da biometria, que já tem, acho, né?

  
  

### **00:17:24**

  

**Tatiana Nogueira:** Não sei se vai ficar pro garantidor também. E bora. O comercial manda

**Gustavo Bertolino:** É,

**Luiz Morais:** Quando cria a intenção da biometria,

**Gustavo Bertolino:** aí ele

**Luiz Morais:** já devolve o link, é bem fácil.

**Tatiana Nogueira:** esse

**Gustavo Bertolino:** é porque a gente tinha eh pensado isso mesmo. Ele clica lá no copiar link, isso vai disparar a geração do link, ele vai pegar esse link e mandar pro garantidor ali via chat do WhatsApp, tá? Isso. E tipo,

**Tatiana Nogueira:** boa.

**Gustavo Bertolino:** se vai ter alguma comunicação por trás, isso também a gente não colocou no scopo agora.

**Tatiana Nogueira:** Eu fui, eu é, eu fui até falar com o CRM, não tem nenhuma comunicação hoje na esteira atual para garantidor, então vai continuar não tendo e a gente vê quando for viabilizar outro serviço a gente melhora.

**Gustavo Bertolino:** E aí um ponto importante aqui, esse step ele só vai concluir quando ele de fato concluir a biometria lá, não é quando o comercial concluir a tarefa ali dentro do backoffice,

**Mateus Alcova:** Eh, exato.

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** É até importante isso pro consultor saber se o garantidor fez ou não, porque se se ele completasse quando o consultor enviasse, ia, na prática, a gente só ia poder completar quando ele fizesse a biometria.

  
  

### **00:18:30**

  

**Ronaldo Dias:** Então é, até pro consultor ficar cobrando, é importante ficar em aberto mesmo.

**Gustavo Bertolino:** É, é. Aí no caso, ô Max, você sabe como que vai ficar o botão ali de concluir tarefa?

**Luiz Morais:** M.

**Gustavo Bertolino:** Se ele ele vai ainda concluir a tarefa, mas aquela aquele aquele modal vai continuar aberto ou como que vai ficar? Como ficou ali?

**Mateus Alcova:** na parte de biometria você diz, né?

**Gustavo Bertolino:** Isso.

**Mateus Alcova:** Só existe o botão de copiar link mesmo.

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** Seria algo meio que automático assim.

**Gustavo Bertolino:** tá,

**Ronaldo Dias:** Так.

**Gustavo Bertolino:** entendi.

**Mateus Alcova:** O complicado que a gente não tem, a gente não pensou na experiência, né, de ficar fazendo um pulling ali, alguma coisa do gênero, sabe? Eh,

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** o comercial precisaria ficar dando F5 ali por hora. A gente não pensou essa parte,

**Ronaldo Dias:** É,

**Mateus Alcova:** né, de uma atualização,

**Ronaldo Dias:** mas já é assim hoje pro solicitante.

**Gustavo Bertolino:** Para us. É.

**Ronaldo Dias:** O solicistante é exatamente desse jeito. as tarefas,

  
  

### **00:19:17**

  

**Mateus Alcova:** eh, Eh,

**Ronaldo Dias:** porque não é o consultor que conclui diretamente,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** ele pode orientar e dar o link que é que até o que tá aí, ó. Eh, ele tem como copiar o link, né, e ver se o cliente fez, mas não tem pulling, não tem nada do tipo.

**Mateus Alcova:** boa, Ronaldo. Só uma coisa, aproveitando o tópico, olha aquele botão ali e visualizar foto. Isso aí eh isso requer uma boa permissionamento referente a isso, né? Eu não sei se eu fiquei com dúvida sobre isso aí,

**Gustavo Bertolino:** Então, isso aqui

**Mateus Alcova:** eh, de ver a foto que ele fez a biometria lá.

**Gustavo Bertolino:** Isso aqui já tá dentro do escopo desse primeiro rollout terçil,

**Mateus Alcova:** Eh, não, Go, acabei não adicionando, tá?

**Gustavo Bertolino:** tá? Então acho que é bom alinhar já com com a Tati que a gente não vai ter esse essa visualização de foto por agora.

**Tatiana Nogueira:** Foto do quê?

**Mateus Alcova:** Do do rosto. Tá, Tati. da pessoa que ela fez a biometria.

**Gustavo Bertolino:** Ó,

  
  

### **00:20:17**

  

**Tatiana Nogueira:** Mas vai tá validado.

**Gustavo Bertolino:** esse bot se ele

**Marcelo Rodrigues (Marcelinho):** Mas é que já tem lá, já existe isso daí lá na quando você vai em person lá e olha em person tem a foto.

**Mateus Alcova:** Ah, eu consigo ver então,

**Tatiana Nogueira:** Não.

**Ronaldo Dias:** Eh,

**Mateus Alcova:** Marcelinho,

**Ronaldo Dias:** na aba de na aba de biometria tem também.

**Mateus Alcova:** sem permissionamento.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Sim.

**Ronaldo Dias:** Na biometria tem pro solicitante,

**Marcelo Rodrigues (Marcelinho):** Geometria.

**Ronaldo Dias:** eu não sei se tá com for para exibir do garantidor também.

**Mateus Alcova:** Tá beleza.

**Ronaldo Dias:** É exatamente esse bloco que aparece ali na aba de biometria, onde você clica na abinha de biometria, como o cliente já fez.

**Gustavo Bertolino:** E no caso ele, qual que é a fonte? dessa dessa desse botão aqui é documents

**Mateus Alcova:** Acho que é mais trush, né, Luiz? É isso. Como que a gente conseguiria saber dizer a o Você tá mutado, tá? Fonto

**Luiz Morais:** Para visualizar, sim, tem que pegar o documento lá de trust. É, tem essa área aí que já puxa a biometria.

  
  

### **00:21:09**

  

**Luiz Morais:** Dá até para para jogar o Kauan para ver onde tá puxando, mas vai ler de document mesmo.

**Gustavo Bertolino:** para simplificar, a gente poderia deixar isso para por uma V2 ou é necessário isso aqui agora paraa primeira entrega?

**Mateus Alcova:** importante.

**Tatiana Nogueira:** Não tenho certeza. Você tem opinião rolar aqui?

**Ronaldo Dias:** para esta parte,

**Mateus Alcova:** é que assim,

**Ronaldo Dias:** pro comercial, é indiferente isso.

**Mateus Alcova:** eh,

**Ronaldo Dias:** O que talvez tenha algum uso é para risco,

**Tatiana Nogueira:** Risco.

**Ronaldo Dias:** mas risco não vai olhar nessa tela.

**Mateus Alcova:** então isso que eu fiquei pensando, porque assim, ó, ele vai fazer a biometria, o garantidor, e esse step ele vai ser finalizado e o comercial não vai conseguir abrir ele de novo, porque ele já vai est finalizado, sabe? Isso que eu por isso que eu deixei para depois e até ver com vocês.

**Ronaldo Dias:** É, é, na prática ele não vai ver,

**Mateus Alcova:** É na prática. Exato.

**Ronaldo Dias:** ele não vai ver.

**Luiz Morais:** A Kira tá fazendo lá em Trust,

**Gustavo Bertolino:** Так.

**Luiz Morais:** eh, paraa biometria de Grzone aparecer aí em no backoffice.

  
  

### **00:22:09**

  

**Luiz Morais:** Então, se a gente deixar para depois, a gente pode até aproveitar alguma coisa que ele quiser, alguns componentes de visualização, etc.

**Mateus Alcova:** Ah, tá. que é quando sobe a biometria, aí roda uma uma análise voltada essa subida da biometria.

**Luiz Morais:** Quando cair on vai gerar uma tesque para análise, igual a hoje, como é para residência, por exemplo, entendeu? Então,

**Mateus Alcova:** Mas

**Luiz Morais:** ele vai acabar criando algumas coisas para visualizar a biometria, vai acabar criando alguns componentes que a gente pode reaproveitar se deixar para fazer isso depois.

**Mateus Alcova:** uma dúvida, eh a forma que a gente criou a intenção é de uma forma externa, não via fluxo de autoecity ali no orquestrador. Ah, então isso, isso mesmo assim vai funcionar, Luiz, pressionar.

**Luiz Morais:** É porque tudo vai vir de document, então ele vai colocar algum botão para quando clicar lá ele ler de document. Então de repente pode aproveitar alguns componentes ali, entendeu?

**Marcelo Rodrigues (Marcelinho):** Então, mas aí eu fiquei em dúvida. Esse link que o Ronaldo mandou já tem lá visualizar foto do rosto na aba biometria.

  
  

### **00:23:16**

  

**Marcelo Rodrigues (Marcelinho):** Seria esse daqui?

**Mateus Alcova:** Isso

**Marcelo Rodrigues (Marcelinho):** Porque o que eu tinha falado inclusive seria aquele outro na busca de pessoas, mas o detalhe de proposta não tinha visto que realmente tem biometria.

**Luiz Morais:** Aí, é verdade. Podia aproveitar esse daí já.

**Mateus Alcova:** é acho que era isso mesmo.

**Ronaldo Dias:** Aqui só tem do requestter. Talvez teria que adicionar o do garantidor. Eu não sei se tiver mais de uma person associada a lápis já vai

**Marcelo Rodrigues (Marcelinho):** Eh, clica nesse link aqui, ó,

**Ronaldo Dias:** tá no no chat aí.

**Marcelo Rodrigues (Marcelinho):** do no chat.

**Ronaldo Dias:** Eu mandei o Só que é de Pro, né?

**Mateus Alcova:** É. É, eu acho que teria que fazer algum ajuste para trazer o garantidor, né?

**Ronaldo Dias:** Eh

**Mateus Alcova:** É que o garantidor, Luiz, ele não estaria um fluxo no no workflow, sabe? É isso que eu tô querendo dizer, tipo, não teria steps lá para ele eh referente à biometria em si, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas imagino que é personal ID, não é a chave que a gente coloca aqui para ir lá consultar.

  
  

### **00:24:04**

  

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** É para para gerar pelo menos a biometria é por personal ID, não é?

**Mateus Alcova:** Isso, isso mesmo.

**Gustavo Bertolino:** Então, para consultar, imagino que seja o mesmo identificador

**Mateus Alcova:** E a gente vai passar lápis também, né? Eu acho. Gu não vai para gerar intenção.

**Marcelo Rodrigues (Marcelinho):** Ah, a gente passa o B ID, ó. Bio ID, né? P carro, é o Biometric ID lá.

**Mateus Alcova:** Ah, é só a persa mesmo que vai precisar. Entendi.

**Marcelo Rodrigues (Marcelinho):** Chama esse end point, Dá um get no capture. Dá um barra capture. Ó,

**Gustavo Bertolino:** Tá, mas isso é pra gente pegar tudo isso é pra gente ter a o a visualização de foto já na do modal.

**Marcelo Rodrigues (Marcelinho):** isso. O clique do botão chama um get nesse capture. E aí ele volta com a URL do S3.

**Mateus Alcova:** Olha, eu deixaria anotado para uma forma posterior, né? Tipo, além em biometria ter a pessoa que é garantidor. Ah, isso num num próximo entregável assim.

  
  

### **00:25:14**

  

**Ronaldo Dias:** Eh para tarefa do comercial é indiferente, tá gente?

**Mateus Alcova:** É.

**Gustavo Bertolino:** É, eu acho

**Marcelo Rodrigues (Marcelinho):** Concord para depois Não.

**Ronaldo Dias:** Vamos só confirmar se a gente, se o time de formalização precisa dessa informação da foto ou só precisa saber que tá aprovado pela política. Se eles fazem um cara crachar da foto com documento, se eles fazem alguma coisa assim. Eh, porque se precisar aí a gente coloca lá na aba de biometria, não é na aba da parte de tarefa,

**Mateus Alcova:** Boa.

**Ronaldo Dias:** porque tarefa vai fechar aquele bloco.

**Mateus Alcova:** É, talvez precise que o Google já vai chegar que é decisões assistidas pro Greyzone da política, né? eh,

**Gustavo Bertolino:** da política de garantidor,

**Mateus Alcova:** de garantidor,

**Gustavo Bertolino:** como que vai ser como que vai ser essa tarefa?

**Mateus Alcova:** Ronaldo.

**Ronaldo Dias:** Ah.

**Mateus Alcova:** Aí a formalização vai, acho que esse é o ponto principal, né, G? Vamos tentar chegar nesse ponto aí que

**Gustavo Bertolino:** É, acho que já é o próximo a próxima dúvida que eu ia levantar aqui, mas eu quero primeiro entender esse bloco da biometria, porque uma vez que ele gerar o link, eh, ele vai repassar esse link pro cliente, o cliente vai fazer a biometria, mas por trás dos planos já vai rodar.

  
  

### **00:26:18**

  

**Gustavo Bertolino:** o a inteligência lá de Trust para validar essa biometria, né? Não precisa de nenhum outro step do tipo automático aqui, certo? ou precisa também se o pessoal de o Luiz tiver mais contexto

**Mateus Alcova:** K.

**Ronaldo Dias:** Acho que hoje não existe um step, né?

**Luiz Morais:** Ô,

**Ronaldo Dias:** Uma materializado.

**Luiz Morais:** ô,

**Ronaldo Dias:** A gente derruba na polícia de contrato,

**Luiz Morais:** não,

**Ronaldo Dias:** né?

**Luiz Morais:** desculpe, quando você tava falando, tava lendo aqui o ação do GOFs, mas até abrir aqui a você poderia repetir novamente?

**Gustavo Bertolino:** eh que nessa nessa nesse bloco aqui de biometria, eu entendi que uma vez que é gerado o link de biometria, o cliente vai lá, faz a biometria e tudo isso já vai ficar eh dentro ali de Trust, ou seja, Trust já vai ter a inteligência de validar essa biometria e retornar ali eh o o fluxo para biometria validada ou não. E aí uma vez que tiver validado, a gente vai pega esse resultado para completar o step de biometria do do tipo customer aqui.

**Luiz Morais:** Isso.

**Gustavo Bertolino:** Entendo que seja aqui.

  
  

### **00:27:22**

  

**Luiz Morais:** Você mandando o link pro cliente, ele vai cair no na URL, ele vai fazer toda a biometria e você pode pegar só o resultado lá, se foi aprovado, se for rejeitado.

**Gustavo Bertolino:** Boa. É porque eu tô assumindo aqui que não vai ter nenhum step automático aqui pra gente prover eh dentro dessa desse bloco aqui, né? Vai ser tudo dentro desse step de customer.

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** É,

**Gustavo Bertolino:** Beleza?

**Marcelo Rodrigues (Marcelinho):** mas não são,

**Mateus Alcova:** foi isso que eu pensei,

**Luiz Morais:** Isso é a

**Marcelo Rodrigues (Marcelinho):** não é validação,

**Mateus Alcova:** ó.

**Marcelo Rodrigues (Marcelinho):** não é separado,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** não tem uma política exclusiva.

**Gustavo Bertolino:** então esse que é essa é a dúvida.

**Luiz Morais:** validação, po, é, a validação pode ter isso,

**Mateus Alcova:** Mas,

**Marcelo Rodrigues (Marcelinho):** Isso tá separado.

**Mateus Alcova:** mas a validação

**Marcelo Rodrigues (Marcelinho):** São dois steps.

**Luiz Morais:** não. Na verdade, a biometria, a biometria, ela vai gerar o resultado eh completo da biometria, que é a análise do fornecedor.

**Mateus Alcova:** isso. Что?

**Luiz Morais:** Vai tirar a foto, vai fazer análise, vai validar se tem fraude, se tá tudo OK e aí vai dar o resultado da biometria.

  
  

### **00:28:09**

  

**Luiz Morais:** É. E aí você precisa fazer alguma. Você pode acionar política.

**Ronaldo Dias:** É, mas acho que nesse caso a política ela fica centralizada na política de garantidor, não é isso?

**Mateus Alcova:** Isso,

**Luiz Morais:** Yeah.

**Ronaldo Dias:** Porque hoje, fazendo um paralelo do sem garantidor, né, o dono do veículo, eh, a gente faz o step de customer de coleta biometria, mas não existe um step de biometric validation no orquestrador.

**Gustavo Bertolino:** Exato.

**Marcelo Rodrigues (Marcelinho):** Então,

**Ronaldo Dias:** Então isso,

**Marcelo Rodrigues (Marcelinho):** mas tava aí, tava sendo criado, não tava?

**Ronaldo Dias:** esse guardreio é travado lá na política de contrato.

**Gustavo Bertolino:** Então, só que

**Luiz Morais:** Isso é porque hoje a política de contrato é quem escuta biometria. Ele usa os metadados da biometria.

**Gustavo Bertolino:** porém porém a gente tava tava com a iniciativa de separar,

**Marcelo Rodrigues (Marcelinho):** Mas não tava mudando isso.

**Luiz Morais:** É, tá mudando isso daí.

**Gustavo Bertolino:** certo?

**Luiz Morais:** Isso.

**Gustavo Bertolino:** A gente já vai reaproveitar isso ou a gente vai manter eh da forma como tá hoje? que é deixar tudo paraa política de contrato.

  
  

### **00:29:06**

  

**Luiz Morais:** Olha, é recomendável já utilizar da nova forma porque vai ficar separado a política de biometria, então não adianta amarrar na forma antiga. Isso aí pode ficar emuso.

**Gustavo Bertolino:** Hum. Então aqui tem mais coisas dentro dessa caixa, certo?

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** é que aí vai acionar motores, né? Aí a gente tem que olhar talcid também com prazo. Então, a gente pode fazer o imediato ou ver com eles lá se eles já vão fazer o definitivo aí separado.

**Gustavo Bertolino:** É porque pro imediato tô entendendo o seguinte, eh, como eu falei, o cliente vai fazer a biometria dele, o step de customer tá lá pendente. Uma vez que ele conseguir realizar essa biometria e aí essa biometria estiver validada por trust, a gente vai receber esse retorno. E aí vai ficar gravado isso, em algum lugar para que o o modal ali de biometria no backofice possa ser completado quando a step de quando esse step de customer se completar também.

**Luiz Morais:** Isso como é hoje, né?

**Gustavo Bertolino:** É.

**Luiz Morais:** Est de

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** Então, mas essa análise aí, ela é síncrona, Luiz?

  
  

### **00:30:17**

  

**Gustavo Bertolino:** Então eu queria entender exat

**Luiz Morais:** qual análise você tá falando? Porque temos duas análises. Tem a análise do fornecedor de biometria que examina a foto, se é uma pessoa real, se é lives, etc. E depois tem a análise que tá sendo, tá finalizando o desenvolvimento que é a da política. Tá falando de qual dela?

**Marcelo Rodrigues (Marcelinho):** dessa primeira, porque a política entendi que é assíncrona, né? A gente vai chamar, ele roda síncrona, tal,

**Luiz Morais:** E isso

**Marcelo Rodrigues (Marcelinho):** mas dessa primeira ela é síncrona. Tipo, o ID fica preso na tela lá em loading até finalizar todo esse processo.

**Luiz Morais:** para a experiência é síncrona. internamente é que acontece alguns procedimentos assim,

**Marcelo Rodrigues (Marcelinho):** Вот

**Luiz Morais:** a gente faz poli interno, mas assim pro para experiência mesmo, quando a pessoa ent tá no hub, por exemplo, no hub clica em biometria,

**Gustavo Bertolino:** É tudo síncrono, né?

**Luiz Morais:** entra na biometria, isso aí ela lê as instruções, ela tira a foto do rosto dela, depois ela vai para uma tela de load enquanto ela fica aguardando e aí a gente vai se comunicar com fornecedor, a gente vai obter o resultado da análise, tem web hooks, eh, para por questão de resiliência Tem po também, mas paraa experiência ele não vê nada simpl fica só aguardando o load e aí já recebe o resultado.

  
  

### **00:31:31**

  

**Gustavo Bertolino:** Boa.

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** No.

**Marcelo Rodrigues (Marcelinho):** nesse momento o collect encerra, então tá se dá certo.

**Luiz Morais:** Isso porque o MF de biometria ele recebe o resultado no lá do back do nosso back de trust que conversou com o fornecedor. E aí ele, a a callback dele chega lá pro pro orquestrador da jornada e a orquestrador da jornada finaliza o step.

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Desculpa,

**Mateus Alcova:** Ô,

**Marcelo Rodrigues (Marcelinho):** acabei tindo aqui. Playat.

**Mateus Alcova:** não, acho que respondeu. A dúvida era se mesmo a criando a intenção de biometria de uma forma eh como posso falar? Externa, né? se iria ter esse processo também, Luiz,

**Luiz Morais:** É,

**Mateus Alcova:** acho

**Luiz Morais:** mas deixa eu fazer uma pergunta para você. Tô entendendo a forma que vocês vão mandar hoje. Ele na de Auto por exemplo, ele entra na hub, clica lá em biometria e cai no link da biometria. Vocês vão mandar pro WhatsApp como é que vai o cliente vai entrar nessa tag.

  
  

### **00:32:32**

  

**Gustavo Bertolino:** É, seria a gente seria a gente mandaria pro cliente ver o WhatsApp esse link

**Luiz Morais:** É,

**Gustavo Bertolino:** aí.

**Luiz Morais:** então nesse caso é diferente porque o que fez isso que eu acabei de escrever é o CJ web, é o orquestrador da jornada,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Luiz Morais:** é quem faz isso.

**Mateus Alcova:** É, é externo.

**Luiz Morais:** Então nós nesse cenário nós não temos um orquestrador fazendo,

**Mateus Alcova:** No.

**Luiz Morais:** escutando, se já terminou e finalizando o step. Aí a gente precisa criar alguma peça que substitua esse papel que eu já feito pelo orquestrador da jornada depocar

**Marcelo Rodrigues (Marcelinho):** É, até para concluir a tesque, né, realmente.

**Luiz Morais:** escutando o MFE, vendo a o callback do MFE e aí quando biometria disol tá tudo OK, terminou é ele finalizar o step, que é o que CJ Web faz hoje. CJ Web recebe callback de trust e manda um post lá para finalizar o step.

**Marcelo Rodrigues (Marcelinho):** Bom ponto bem observado, né?

**Gustavo Bertolino:** Tá. Então aqui a gente vai ter que fazer o, o que que a gente faz aqui?

  
  

### **00:33:38**

  

**Gustavo Bertolino:** manda o link do

**Luiz Morais:** A gente pode analisar callback de do nosso MFA. Nosso MFA quando ele terminar, ele vai mandar um callback de sucesso. A gente pode colocar um trigger aí para receber esse callback, ele finaliza o step.

**Mateus Alcova:** Mas, mas o trigger de sucesso não é o próprio evento. Vocês emitem o evento também. Eu tinha refinado isso assim que ele finaliza a biometria e eu escutar esse evento para finalizar o step. Então, uma eu tinha refinado de uma aplicação backend nossa, escutar esse evento e finalizar o step, entendeu?

**Luiz Morais:** É,

**Mateus Alcova:** Que possivelmente é o lan products agora.

**Luiz Morais:** pode ser o trigger funciona também.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Mateus Alcova:** Então,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Mateus Alcova:** ele Eh,

**Gustavo Bertolino:** É porque assim, como a gente não vai ter a o widget ali eh,

**Luiz Morais:** É melhor ainda, mais forte, mais resiliente ainda.

**Gustavo Bertolino:** gerenciando esse esse esse fluxo,

**Luiz Morais:** Uhum.

**Gustavo Bertolino:** a gente vai ter que ter um evento de back ends possa pegar

**Mateus Alcova:** isso

**Gustavo Bertolino:** esse evento de domínio ali que a biometria foi concluída e a gente marcar o step de customer concluído.

  
  

### **00:34:41**

  

**Mateus Alcova:** é isso mesmo. Ah, essa essa é a subtarefa mesmo.

**Luiz Morais:** Morto.

**Mateus Alcova:** que tinha enfinado

**Gustavo Bertolino:** Boa. Porque entendi que aqui esse link inclusive não é o link do widget, né? É um link, uma plataforma externa, certo?

**Mateus Alcova:** isso. Só que essa plataforma externa carrega o nosso também. O Luiz conseguiu fazer isso.

**Luiz Morais:** Na verdade, a nossa é um app de Trust.

**Mateus Alcova:** O nosso

**Luiz Morais:** É, bate no app de Trust e o app de Trust vai lá injeta o nosso WID, mesmo ID de Autoc, por exemplo.

**Gustavo Bertolino:** M.

**Mateus Alcova:** é o mesmo que só que ele não tem o workflow ali de andar,

**Luiz Morais:** É,

**Mateus Alcova:** né?

**Luiz Morais:** é só o shell.

**Mateus Alcova:** Como é um garantidor que tá na ele é ele é um ele é um link externo, né?

**Luiz Morais:** Ele tem um shell diferente.

**Mateus Alcova:** Que tr

**Luiz Morais:** Ele tem um shell próprio. Você manda, ele bate direto naquele shell. Aí o Shell injeta o mesmo

**Gustavo Bertolino:** Mas beleza,

  
  

### **00:35:28**

  

**Marcelo Rodrigues (Marcelinho):** Mas, mas não é o externo do fornecedor,

**Gustavo Bertolino:** por mais Ah,

**Marcelo Rodrigues (Marcelinho):** ele é um rapper nosso, né?

**Luiz Morais:** é nosso.

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto.

**Luiz Morais:** É nosso.

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Alcova:** Is

**Gustavo Bertolino:** Então ele teria capacidade de eh de acionar esse callback mandando o completed ali do step.

**Luiz Morais:** Teria,

**Mateus Alcova:** é melhor trabalhar por eventos.

**Luiz Morais:** mas como Mateus eh quando o Mateus escreveu aí,

**Mateus Alcova:** Eh, go

**Luiz Morais:** é melhor trabalhar por eventos porque a gente tá no navegador do usuário,

**Gustavo Bertolino:** É, eu acho mais isso,

**Luiz Morais:** né?

**Gustavo Bertolino:** eu acho mais seguro mesmo.

**Luiz Morais:** Então a gente teria que controlar algumas coisas.

**Gustavo Bertolino:** Boa. Eu acho mais seguro pelo backend mesmo, até por conta de essas esses esses obstáculos de depender do navegador do usuário e tudo isso acaba eh dificultando um pouco o fluxo

**Luiz Morais:** Eh,

**Gustavo Bertolino:** pra gente.

**Luiz Morais:** e autoe active funciona porque ele tá questando a jornada ali. Se a pessoa voltar novamente, ele vai lá e corrige.

  
  

### **00:36:14**

  

**Luiz Morais:** Agora, como a gente precisa de um processo que vai levar outras coisas de back to back ali pra frente, não vai negociar.

**Gustavo Bertolino:** Boa. Beleza. Eh, então, deixa eu ver aqui. Acho que a gente já consegue chegar lá no no fluxo do da política de garantidor,

**Mateus Alcova:** БКО.

**Gustavo Bertolino:** tá? Eh, bom, feito eh esses concluído esses essas essas etapas aqui, ã, bom, eu preciso ainda verificar lá com o pessoal como que vai ser esse essa gravação aqui de voz, como que vai ser a coleta disso e etc. Não vou entrar aqui pra gente não.

**Ronaldo Dias:** Eu acho que pela Tuilho eles conseguem gravar,

**Tatiana Nogueira:** Não.

**Ronaldo Dias:** gera um arquivo e anexam o arquivo,

**Gustavo Bertolino:** É porque eu queria justamente isso,

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** tipo encurtar caminho, não fazer tipo um fluxo que eles estavam pedindo lá já para essa primeira entrega de fazer algo automático e coisas do tipo,

**Ronaldo Dias:** Não é a não precisa reinventar a roda.

**Gustavo Bertolino:** entendeu? É pegar o é é pegar o arquivo,

**Ronaldo Dias:** é próximo do que ele tem hoje.

  
  

### **00:37:13**

  

**Ronaldo Dias:** Ч.

**Gustavo Bertolino:** pegar o arquivo lá da Tuío e manualmente inserir no backoffice lá para para essa caixinha aqui de de gravação ficar com a gravação lá. a anexada, tá? Então,

**Mateus Alcova:** É só só um ponto,

**Gustavo Bertolino:** tipo,

**Mateus Alcova:** acho que em documents não tem o type de gravação de voz ali,

**Gustavo Bertolino:** é,

**Mateus Alcova:** então acho que iria até salvar como er,

**Luiz Morais:** Tem não.

**Mateus Alcova:** sei lá, a

**Gustavo Bertolino:** você sabe se é possível,

**Luiz Morais:** Na verdade, ele nem aceita hoje.

**Gustavo Bertolino:** Luiz?

**Luiz Morais:** Ele dá um erro se você não dá hoje

**Gustavo Bertolino:** Tá. E tem alguma forma de contornar isso?

**Luiz Morais:** tem. Tem que fazer a parametrização lá. adicionar o tipo. Eh, tem que fazer um pequeno spike para verificar, mas tem que adicionar o tipo, fazer algumas parametrizaçõezinhas lá.

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** Так.

**Ronaldo Dias:** Mas aqui a gente tá falando de documents, né? É só tipagem de documents,

**Mateus Alcova:** Isso para subir o a gravação.

**Ronaldo Dias:** porque tá, porque essa parte aqui a análise é manual, depois não tem uma análise automatizada para fazer.

  
  

### **00:38:09**

  

**Ronaldo Dias:** Só precisa garantir que ele tá em documents e que ele vai aparecer na binha de documento lá.

**Luiz Morais:** Aí bom ver também o tamanho do arquivo você trabalhar com limite massa.

**Gustavo Bertolino:** limite de 50 mby, né?

**Luiz Morais:** É isso aí é o atual. Se for maior é bom verificar porque senão ele vai ficar rejeitando.

**Gustavo Bertolino:** E ele não corta, ele não trunca, ele simplesmente rejeita.

**Luiz Morais:** Ele eu tenho que confirmar essa informação, mas pelo que vem de memória assim, ele não faz nenhum tratamento, nenhum tipo de compressão com nenhum arquivo. não aceita uma válidação.

**Gustavo Bertolino:** Tá? Então vocês do lado de vocês aí de Trust vão provisionar um um tipo um type novo ali, se precisarem. Ô ô Luiz,

**Luiz Morais:** Isso. Isso.

**Gustavo Bertolino:** tá? Tô tô anotando aqui, por isso que eu tô tô parado. Beleza. Eh, tá bom.

**Luiz Morais:** Já que estão falando em arquivos, eh, se prchar rapidinho,

**Gustavo Bertolino:** Pode falar.

**Luiz Morais:** só para mostrar a questão da biometria, que eu ont a gente estava conversando, abri aqui, vou mostrar rapidinho o já viu com aumento aí,

  
  

### **00:39:25**

  

**Gustavo Bertolino:** Uhum.

**Luiz Morais:** tiramento de foco. Pronto, a biometria aqui, como a gente tinha falado na visualização da dos dados da peça, a gente vê na biometria, se procurar alguns, a gente vê a visualização da foto. Isso aqui, por exemplo, a minha, não repare que a foto tão estranha, eh, mas ele vai lá em dotas, depois ele gera esse link do S3, ó. Aí ele fica por um tempo. Se depois você, depois de um certo tempo você recarregar e ele não aceita mais. Então vai trabalhar dessa forma aqui.

**Ronaldo Dias:** É que o S3 ele gera o link com tempo de inspiração, né? Eu não lembro quantas horas são.

**Luiz Morais:** Isso.

**Ronaldo Dias:** É, o padrão dele é é 30 minutos.

**Mateus Alcova:** que é 30 minutos ou é algo bem rápido ali ou 3 horas aí agora não lembro também.

**Gustavo Bertolino:** Ah, e Trust vai ter inteligência de reaproveitar uma uma intenção que já existe caso o cliente M. no link novamente, né?

**Mateus Alcova:** Ja.

**Luiz Morais:** Depende e dependendo do estado da situação. Você ao criar a intenção, você coloca lá, por exemplo, a quantidade de tentativas que você quer e a quantidade de tempo.

  
  

### **00:40:38**

  

**Luiz Morais:** Aí ele pode entrar, voltar, tentar dar problemas,

**Gustavo Bertolino:** Mm.

**Luiz Morais:** ele pode não ser aceito também se desde isso ele tentar fraudar ou então a qualidade tiver ruim. Tudo isso ele pode tentar novamente, seja fechando o navegador e voltando de novo enquanto tiver essas tentativas, enquanto essas tentativas tiverem, enquanto sobrar alguma tentativa, entendeu?

**Mateus Alcova:** Hugo, eu segui exatamente autoacte act, tá? Na época.

**Gustavo Bertolino:** Так.

**Mateus Alcova:** Então ele pega o pend que tá ativo, ó. Eu segui essa a risca essa regra. Então tem uma verificação lá.

**Luiz Morais:** enquanto tiver,

**Mateus Alcova:** Quando você clicar várias vezes, ele vai pegar sempre o a intenção que você criou ali, que tá Entendi. Tá.

**Luiz Morais:** mas isso daí na hora que você tá criando é só um cash de 5 minutos só. você tentar criar depois, ele vai criar uma símbola biometria. He.

**Gustavo Bertolino:** Beleza? Mas, por exemplo, esse fluxo ele vai se resolver de alguma forma, esse fluxo da biometria aqui, porque eu penso assim: "Ah, esgotou todas as tentativas, aí ele vai tentar criar uma nova, uma nova validação.

  
  

### **00:41:35**

  

**Marcelo Rodrigues (Marcelinho):** Não deveria,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** não deveria. Assim,

**Ronaldo Dias:** Так.

**Marcelo Rodrigues (Marcelinho):** esse é um ponto que a gente tem discutido lá, que o pessoal não tem essa visão técnica. Isso aí é justamente para evitar fraude. Cara, esgotou as tentativas é descartar o lead. É uma política que foi definida pelo time antifraude.

**Mateus Alcova:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Então o time antifraude tem que resolver isso daí lá com a operação. Se a regra é essa daí é essa e pronto. Não adianta chorar depois porque reviver o lead. Ou a gente descarta o lead ou a gente aumenta a quantidade de retentativas.

**Ronaldo Dias:** E na e na prática hoje ele segue,

**Luiz Morais:** É, faz mais sentido aumentar a quantidade de retentativa do tá recriando intenção.

**Ronaldo Dias:** hoje ele segue semia,

**Luiz Morais:** Oh.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Ronaldo Dias:** hoje ele tá seguindo sem biometria pro solicitante principal e aí ele cai mais paraa frente.

**Marcelo Rodrigues (Marcelinho):** Senão a gente burla. Exato.

  
  

### **00:42:14**

  

**Marcelo Rodrigues (Marcelinho):** E assim, o problema é que o fraudador vai conseguir tentar n vezes até conseguir se você ficar recriando e ele descobrir o mecanismo. Por isso que a gente não pode ficar recriando o mecanismo lá.

**Mateus Alcova:** Тро,

**Marcelo Rodrigues (Marcelinho):** aquele ponto que a gente estava falando de estender, inclusive até se vale até pro prazo de validade, da gente estender o prazo de validade e não ficar recriando por causa dessa quantidade retentativa também.

**Gustavo Bertolino:** Tá bom. E entendi que não tá mapeado aqui também, né, Mate? esse esse fluxo, né, de rejeitar o lead caso as tentativas se esgotem, né?

**Mateus Alcova:** isso é bem importante mesmo.

**Gustavo Bertolino:** Tá, tô anotando aqui também.

**Mateus Alcova:** Beleza.

**Marcelo Rodrigues (Marcelinho):** O, qual o sinal que dá se esgotar tentativa?

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** Ele dá um erro no.

**Gustavo Bertolino:** boa.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Ronaldo Dias:** Pode ser.

**Gustavo Bertolino:** Trust devolve algum algum algum evento específico, Luiz?

**Luiz Morais:** na estreia de auto devolve o callback e tem também uns eventos de erro. Se você consultar a a biometria, vai ter o o status lá de inspirado também com tentativas.

  
  

### **00:43:17**

  

**Gustavo Bertolino:** M.

**Luiz Morais:** Agora, pensando nesse cenário aí,

**Gustavo Bertolino:** Ok.

**Luiz Morais:** ele vai estar no nosso shell. O nosso X não tem um um tratamento,

**Mateus Alcova:** Amen.

**Luiz Morais:** uma resposta para caso de sucesso ou de erro.

**Mateus Alcova:** Tu eventos mesmo, Luiz? Você teria eventos para isso?

**Gustavo Bertolino:** É porque a gente vai partir tudo do evento de back end,

**Luiz Morais:** Então, os eventos já tem os eventos,

**Gustavo Bertolino:** né?

**Luiz Morais:** eh, já tem uns eventos quando acontece a conclusão.

**Mateus Alcova:** Não é o evento que a gente vai olhar mesmo.

**Luiz Morais:** Agora, paraa experiência,

**Gustavo Bertolino:** Boa.

**Luiz Morais:** o que que vocês querem que acontece, que aconteça com ele? Se você mandar pro pra biometria link lá, ao terminar ele vai só pra tela de eco. Paraa experiência, vocês precisam de algum de algo diferente?

**Mateus Alcova:** O garantidor,

**Luiz Morais:** Se for,

**Mateus Alcova:** né?

**Luiz Morais:** tem que tratar aí também.

**Gustavo Bertolino:** É,

**Mateus Alcova:** É,

**Luiz Morais:** Isso

**Gustavo Bertolino:** eu

**Mateus Alcova:** o garantidor vai informar o comercial que tá dando erro, tipo,

  
  

### **00:43:56**

  

**Ronaldo Dias:** Eh Ja.

**Mateus Alcova:** eh, não tem muito para onde fugir.

**Gustavo Bertolino:** é aí com o evento de backing.

**Luiz Morais:** pro pro usuário pode parar até pode acabar na tela de erro, né?

**Gustavo Bertolino:** Boa.

**Luiz Morais:** Ele recebeu o link,

**Gustavo Bertolino:** É.

**Luiz Morais:** nós deu erro para lá, ó. Pronto.

**Gustavo Bertolino:** Exato.

**Mateus Alcova:** Isso.

**Luiz Morais:** Então já é assim.

**Gustavo Bertolino:** Aí no backend vai rolar o evento de de expirado.

**Luiz Morais:** Aí você vai pode escutar o evento.

**Gustavo Bertolino:** E aí eu vou descartar, vou vou marcar como rejected aqui. Na verdade, vou fazer o descarte do lead, né? Porque esse esse esse step de customer ele é ele só tem dois dois status, né? Pending ou completed, né?

**Ronaldo Dias:** O certo seria marcar como completed e derrubar na política.

**Gustavo Bertolino:** E de e não e gerar o descarte, né? Porque porque já tem a a o evento de Trust dizendo que foi inspirado, que que já esgotou as tentativas.

**Marcelo Rodrigues (Marcelinho):** Então,

**Ronaldo Dias:** É que hoje a gente deixa pro pra política derrubar.

  
  

### **00:44:45**

  

**Gustavo Bertolino:** Ah, tá,

**Marcelo Rodrigues (Marcelinho):** então pior que acho que não,

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** Ronaldo,

**Ronaldo Dias:** É o documentoscopia não,

**Marcelo Rodrigues (Marcelinho):** lembra aquele pressure test que a gente marretou?

**Ronaldo Dias:** mas biometria sim.

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Ronaldo Dias:** Documentoscopia cai no document validation.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** A e aí é questionável se sim ou não. Eu já eu já disse antes que eu não concordo muito de postergar, mas é o direcional que a gente recebeu.

**Marcelo Rodrigues (Marcelinho):** pois é.

**Gustavo Bertolino:** Então vamos postergar,

**Ronaldo Dias:** Mas biometria posterga.

**Gustavo Bertolino:** não vai rejeitar o Lídia. Tá.

**Ronaldo Dias:** É,

**Gustavo Bertolino:** Tá.

**Ronaldo Dias:** não rejeita na hora.

**Marcelo Rodrigues (Marcelinho):** É porque é um conflito de visão,

**Ronaldo Dias:** Deixa pra política derrubar.

**Marcelo Rodrigues (Marcelinho):** né? O time antifraude fala pra gente postergar, só que a gente tem a questão do custo. A gente já sabe que vai ser rejeitado porque a gente não rejeita antes.

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** Só que a contrapartida é o quê? Pal, a gente tá dando feedback pro fraldador para ele.

  
  

### **00:45:21**

  

**Marcelo Rodrigues (Marcelinho):** Ah, é aqui, ó. Esse é o ponto aqui que me rejeitou.

**Ronaldo Dias:** é isso que eu fiz,

**Marcelo Rodrigues (Marcelinho):** Então vou tentar de outra forma.

**Ronaldo Dias:** que eu tô caindo. É.

**Mateus Alcova:** Boa. Aí a gente vai coletar métricas aí no futuro, talvez no V2 aí, né? Tati, a gente queira trocar o garantidor, não descartar, né, o lead, o solicitante,

**Gustavo Bertolino:** Como que é o que você falou por último?

**Marcelo Rodrigues (Marcelinho):** Exato. Já dá para desenhar no fluxo.

**Mateus Alcova:** porque assim, a gente tá descartando o solicitante que não tem nada a ver com o garantidor,

**Gustavo Bertolino:** Uhum.

**Mateus Alcova:** porque ele tá vinculado. Eh, talvez, eu lembro que o Renan tinha falado disso, né,

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** no futuro de trocar a Exato.

**Gustavo Bertolino:** de permitir a troca e não descarte o garantidor.

**Mateus Alcova:** O garantidor fazer a troca, entendeu?

**Gustavo Bertolino:** Sim.

**Mateus Alcova:** para conseguir o solicitante seguir ali, né? Aí teu dinheiro.

**Ronaldo Dias:** Bom, mas aqui caminhos aqui,

**Mateus Alcova:** É, desculpa, né?

  
  

### **00:46:09**

  

**Ronaldo Dias:** tá? Eu acho que fez a biometria, deu sucesso, marca com completo, fez a biometria,

**Gustavo Bertolino:** Beleza.

**Ronaldo Dias:** deu erro.

**Gustavo Bertolino:** S.

**Ronaldo Dias:** Aí tem essas duas visões, tá? Biometria hoje do solicitante principal não derruba. E é o que o pessoal de fraude prefere.

**Gustavo Bertolino:** entende como certo.

**Ronaldo Dias:** É,

**Gustavo Bertolino:** Uhum.

**Ronaldo Dias:** então talvez eu seguiria nesse caminho, tá? Apesar de também não concordar tanto com ele, eu prefiro derrubar na hora. Mas enfim, acho que aqui o time de fraude é quem segura o rojão quando tem fraude. Não sou eu, então entendo o lado deles.

**Gustavo Bertolino:** Tá, eu só quero entender que, tipo, a gente consegue diferen Trust consegue diferenciar o que é uma um esgotamento de retentativas por conta de indisplibilidade e um esgotamento de retentativas por conta de não estar adequado a a biometria.

**Ronaldo Dias:** É, se esgotou pra gente é indiferente, cara. a gente deveria derrubar qualquer qualquer motivo.

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** a gente completa e manda o step paraa frente.

  
  

### **00:47:01**

  

**Marcelo Rodrigues (Marcelinho):** É.

**Luiz Morais:** por causa de indisponibilidade que você fala. Como assim? Nesse primeiro, nessa primeira opção

**Gustavo Bertolino:** caso o Trust não retorne um um evento de eh de validação, tipo, se se a se o serviço de de biometria estiver indisponível, o cliente vai ficar tentando ali e vai esgotar e vai e vai esgotar as tentativas,

**Marcelo Rodrigues (Marcelinho):** fornecedor, né?

**Gustavo Bertolino:** né, de biometria. Aí queria entender esse trust consegue diferenciar isso, né?

**Luiz Morais:** tem inspirado por tentativa e tem o rejeitado. ado eh porque ele tenta,

**Gustavo Bertolino:** Hum,

**Luiz Morais:** tenta e não é aprovado. Por exemplo,

**Gustavo Bertolino:** entendi,

**Luiz Morais:** o eu de lives, que é quando não reconhece uma pessoa viva,

**Gustavo Bertolino:** entendi,

**Luiz Morais:** aí é separado ação por tentativa da

**Gustavo Bertolino:** entendi.

**Luiz Morais:** respiração por rejeição,

**Gustavo Bertolino:** Tá boa.

**Luiz Morais:** aliás.

**Gustavo Bertolino:** É, em ambos os casos eu vou vou o fluxo vai marcar com completed e vai deixar a cabo da política de contratos. Beleza, pessoal? Entendi que vai ser isso, a decisão de se a biometria é válida ou não.

  
  

### **00:48:13**

  

**Gustavo Bertolino:** Ah, aí eu chego no ponto lá da tarefa de backoffice paraa análise da do garantidor, que é justamente quando deriva para pra análise a execução da a execução automática da política de contrato, eh, que é bem nesse ponto aqui, né? Hã. E aí eu queria entender eh esse primeiro ponto aqui, se isso aqui vai tá dentro da política de garantidor, essa validação de identidade, documentoscopia, biometria, residência,

**Mateus Alcova:** Su,

**Gustavo Bertolino:** porque parece que tá em caixas. Ah, entendi. Então é só uma separação lógica aqui, mas na verdade elas vão estar na mesma na mesma política,

**Mateus Alcova:** é isso.

**Gustavo Bertolino:** certo?

**Mateus Alcova:** E esse desenho da Erika é um pouco antigo também, aí complica um pouquinho,

**Gustavo Bertolino:** Tá,

**Mateus Alcova:** mas a ideia é a política validar isso,

**Gustavo Bertolino:** tá bom.

**Mateus Alcova:** sim.

**Gustavo Bertolino:** Beleza? Aí, eh, entendi que a política então vai validar essa questão dos dados que foram inicialmente coletados lá naquelas etapas que a gente viu. E aí, a política vai tomar uma decisão diante de desses dados e aí tendo eh alguma indecisão, alguma incapacidade de não conseguir fornecer um resultado, a política vai dar greyzone e aí cabe ao analista de formalização eh fazer análise desse dessa dessa pendência, desse dado inconclusivo.

  
  

### **00:49:47**

  

**Gustavo Bertolino:** Aí eu queria entender eh quais são qual vai ser o escopo dessa tarefa, né? E porque assim, entendi que a gente vai criar um uma tarefa de análise garantidor lá no backoffice, inclusive vai ter um nome diferente da tarefa que já que já existe hoje lá de eh análise formalização backoffice, tendo que vai ser um uma análise específica para garantidor que vai tá inclusive marcado lá com um nome diferente. E aí eu queria entender o escopo dessa tarefa, qual qual quais vão quais vão ser as análises que o analista vai precisar fazer dentro dessa tarefa e se ele tem todos os insumos já, de maneira que a gente só espelharia o que já tem na análise de formalização backoffice.

**Tatiana Nogueira:** Eu acho que você perguntou isso lá na trad,

**Gustavo Bertolino:** Aí não sei se isso.

**Tatiana Nogueira:** né? Daí eles falaram que é só olhar o crio, não é?

**Gustavo Bertolino:** Então eu eu acho que não.

**Tatiana Nogueira:** Acho que pode confirmar lá na trade.

**Gustavo Bertolino:** Eles falaram que também precisam imputar dados,

**Tatiana Nogueira:** Ah,

**Gustavo Bertolino:** fazer inserção de dados ali.

  
  

### **00:50:49**

  

**Tatiana Nogueira:** então verdade. Da edição que pode vir errado, né?

**Gustavo Bertolino:** É.

**Tatiana Nogueira:** Da edição eu colocaria no escopo da da iniciativa de edição, sabe? Não coloca junto com o garantidor. Tipo, beleza,

**Gustavo Bertolino:** M.

**Tatiana Nogueira:** tá? editando. Vai possibilitar editar dados pessoais depois do veículo. Aí um outro do garantidor, sabe?

**Gustavo Bertolino:** Hum. Mas assim, tirando edição de dados da jogada,

**Tatiana Nogueira:** Uhum.

**Gustavo Bertolino:** então ele só vai ele só vai fazer análise baseado no que tiver no relatório ali da política e do que já existe de abas aqui do da análise

**Tatiana Nogueira:** Eu

**Gustavo Bertolino:** de de formalização. poderia, eu, eu quero dizer o seguinte, eu posso simplesmente espelhar o que tem aqui para essa tarefa de formalização e fazer o mesmo para essa análise de garantidor?

**Tatiana Nogueira:** entendi que sim, mas eu confirmaria lá na trade.

**Ronaldo Dias:** Ó,

**Tatiana Nogueira:** Ja.

**Mateus Alcova:** é Yeah.

**Ronaldo Dias:** porque documento a gente já vai ter o documento da gravação aí e já vai ter o documento do comprovante de residência, se for necessário, e o documento de identidade.

  
  

### **00:51:53**

  

**Ronaldo Dias:** Certo? Esses já vão aparecer aí. O único que eu fico na dúvida é a biometria.

**Tatiana Nogueira:** Так.

**Ronaldo Dias:** Se eles olharem paraa biometria, a gente teria que garantir que ela aparece e para eles analisarem. Não precisa nem estar no decisão assistida,

**Mateus Alcova:** Bornad.

**Ronaldo Dias:** talvez é só lá no visualizador de proposta mesmo,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** porque acho que hoje a gente já não mostra biometria aí.

**Mateus Alcova:** Então,

**Aurelio Saraiva:** Mas em último caso ela tá em perso,

**Mateus Alcova:** No.

**Aurelio Saraiva:** tá Ronaldo?

**Ronaldo Dias:** Boa.

**Aurelio Saraiva:** assim assim, pode ter só o link lá e abrir. Peron, cara, na biometria,

**Ronaldo Dias:** E eles eles visualizam a person por lá,

**Aurelio Saraiva:** tá lá a validação.

**Ronaldo Dias:** né? Pode ser.

**Aurelio Saraiva:** Sim.

**Ronaldo Dias:** Eles podem enchar um pouquinho aí da usabilidade,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** mas funciona.

**Aurelio Saraiva:** É, inicialmente resolve. M.

**Ronaldo Dias:** É,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** mas tá meio enrolado.

**Marcelo Rodrigues (Marcelinho):** mas não dá para fazer link direto.

  
  

### **00:52:36**

  

**Mateus Alcova:** Acrescando. Ah, falei, Marcelinho. Fou.

**Marcelo Rodrigues (Marcelinho):** É só fazer link direto aí, né? Já abrevi um monte.

**Ronaldo Dias:** é,

**Mateus Alcova:** Ah,

**Ronaldo Dias:** já tem um o nome da Cstal.

**Mateus Alcova:** já vai direto, né?

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Mateus Alcova:** Mas eh, Ronaldo, sobre decis assistidas, é importante enfatizar ali que seriam três três contexts novos, né, três steps novos que conforme você trouxe esse exemplo, né? Então, seria, por exemplo, formalização teria três linhas de tabela ali para ele analisar arquivo por arquivo, né? etapa por etapa ali.

**Ronaldo Dias:** Eh Ja.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Ja.

**Gustavo Bertolino:** e outra dúvida que eu ainda vou Vou engatar aqui é essa questão do penciamento. Se ele penciar, eu vou abrir uma etapa de cliente de novo para ele, como se fosse um refluxo para ele ir lá e fazer aquela etapa novamente do tipo, ah, eh, eh, reanexar um documento de identidade ou coisa do tipo,

**Mateus Alcova:** Ja.

**Gustavo Bertolino:** ou eu vou reabrir uma tarefa de comercial, igual existe para esse fluxo aqui de análise e formalização backoffice que abre o comercial.

  
  

### **00:53:37**

  

**Gustavo Bertolino:** Comercial volta e e abre de novo análise de formalização backofice

**Ronaldo Dias:** É, eu acho que se a gente pendar e abrir um contato contato comercial, só vai dar para fazer alinhamento com cliente, não vai dar para imputar nada. Eh, se a gente quiser refazer alguma coisa, teria que abrir o os steps de

**Gustavo Bertolino:** o step de cliente, né?

**Ronaldo Dias:** cliente.

**Gustavo Bertolino:** Aí ele vai lá pela hubidit respectivo por

**Ronaldo Dias:** É, não,

**Gustavo Bertolino:** lá.

**Ronaldo Dias:** não pela hubor,

**Mateus Alcova:** Não tem, não tem.

**Ronaldo Dias:** né?

**Mateus Alcova:** É o consultor, ele teria que abrir o step de customer e na aba de tarefas ter lá pendente não

**Ronaldo Dias:** Isto.

**Gustavo Bertolino:** Ah, entendi, entendi.

**Mateus Alcova:** envolve experiência,

**Gustavo Bertolino:** Então,

**Mateus Alcova:** né?

**Gustavo Bertolino:** na na parte de de de detalhes da proposta, visualizador de lápis, teria lá todas as tarefas abertas, né?

**Mateus Alcova:** Isso na aba tarefas lá teria essa tarefa que que foi pendenciada,

**Gustavo Bertolino:** Entendi,

**Mateus Alcova:** ela estaria aberta. A questão é como que ele vai ficar sabendo disso,

**Gustavo Bertolino:** entendi.

**Mateus Alcova:** né?

  
  

### **00:54:34**

  

**Gustavo Bertolino:** É,

**Mateus Alcova:** também.

**Gustavo Bertolino:** e outro ponto,

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** quais são os itens que ele vai poder que ele vai poder abrir, né?

**Ronaldo Dias:** silenciar.

**Gustavo Bertolino:** Isso que o pessoal lá não me respondeu de maneira muito clara, tá? E aí eu tô apertando eles para responderem.

**Ronaldo Dias:** Vamos fazer a entrega,

**Mateus Alcova:** Faz sentido.

**Ronaldo Dias:** galera. Vamos, pra gente conseguir já trazer valor mais rápido, sem penciar no primeiro momento, tipo, não vai ter refluxo, é aprovar, rejeitar.

**Mateus Alcova:** descartado aí se

**Ronaldo Dias:** E aí a gente vai estressando melhor essa questão das pendências, tá?

**Mateus Alcova:** dá,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** que a gente já cobre, não sei qual vai ser o percentual, mas a gente deve já cobrir a maior parte dos casos e aí a gente estressa esse assunto com mais calma de porque já já é uma entrega grande complexa. Se a gente conseguir cortar um pouquinho do escopo dela aqui, eu acho que simplifica.

**Mateus Alcova:** eu nem tinha conseguido chegar nesse escopo. É,

**Marcelo Rodrigues (Marcelinho):** Se não ia ter outra questão,

  
  

### **00:55:17**

  

**Mateus Alcova:** já fui atacando já.

**Marcelo Rodrigues (Marcelinho):** né? Acho que ia ter mais uma questão, né? que é você tem mais de uma análise ou é análise só da biometria? Não tem, né? Ele tá condensad condensado toda etapa ali, né?

**Ronaldo Dias:** É aqui a gente tá condensando tudo.

**Marcelo Rodrigues (Marcelinho):** Uma mesma.

**Ronaldo Dias:** Ou aprova tudo ou não aprova nada.

**Gustavo Bertolino:** É isso mesmo.

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** Não tem nenhuma coisa mais específica aqui, tá?

**Marcelo Rodrigues (Marcelinho):** e aí o pendenciar, você não tem uma lista de coisas, você não consegue penciar um, você pen, né?

**Gustavo Bertolino:** É, pend um item só por um motivo, por um motivo só. É um para um mesmo.

**Marcelo Rodrigues (Marcelinho):** Enfim,

**Mateus Alcova:** É por isso que o por isso que o Ronaldo tinha falado das três etapas,

**Marcelo Rodrigues (Marcelinho):** isso que é verdade.

**Mateus Alcova:** né? São três decisões assistidas para o comprovante, residência, vínculo. É, o outro eu não lembro agora.

**Ronaldo Dias:** Talvez teria que pendenciar pra tarefa inicial ali, que é aquela que capturou os dados, porque foi dela que desdobrou as outras.

  
  

### **00:56:07**

  

**Mateus Alcova:** Ja.

**Ronaldo Dias:** Mas aí, mas é refazer tudo, né? refazer todo o fluxo do garantidor. Às vezes, sei lá, você pode estar voltando por uma questão de comprovante,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Ronaldo Dias:** endereço, você vai fazer o cliente fazer biometria de novo nesse formato.

**Marcelo Rodrigues (Marcelinho):** Sim,

**Ronaldo Dias:** Então, acho que vamos ver com mais calma depois essa parte das tendências a parte aqui, tá? Vamos focar em a gente conseguir pegar o caminho crítico. Belê? Então, só para recapitular aqui os pontos que a gente fechou do plano, né? A gente já tem a edição inicial, a o preenchimento inicial de dados. Um ponto importante, tá? Não sei se vocês colocaram isso no radar. A gente tá gerando uma person. A gente chegou a avaliar como que o consultor vai falar com o garantidor depois.

**Mateus Alcova:** Eh, não,

**Ronaldo Dias:** Cria-se um contato,

**Mateus Alcova:** não chegamos não. Também não, não cria nada daí, tá, Ronaldo?

**Ronaldo Dias:** tá? Eu não sei. Eu talvez eles consigam pegar o telefone e colocar lá na tela e fazer acontecer.

  
  

### **00:57:03**

  

**Ronaldo Dias:** Se for, não é um problema. Agora, se eles não conseguirem, a gente vai ter que gerar um contato no Hermes. É importante só pra gente pensar, porque a primeira parte é o solicitante, então não tem erro. O solicitante vai lá ter a tarefa. Aqui o que a Tati tinha perguntado, eu alinho com CJ2 pra gente notificar o consultor. Então quando abrir essa tarefa para ele, ele recebe a notificação para saber que ele precisa atuar.

**Mateus Alcova:** Pô, legal.

**Ronaldo Dias:** Isso aí a gente puxa lá para CJ.

**Mateus Alcova:** É isso que eu tinha deixado de lado com É, isso envolve integração com CM Bridge e tal. Eu acabei deixando de lado no refinamento.

**Ronaldo Dias:** Boa. Então, perfeito. Isso aqui a gente resolve lá pro CJ2. E aqui o garantidor pega os dados. a gente pega os dados do garantidor via solicitante. As próximas etapas a gente vai, algumas delas a gente pode pegar via solicitante que é o documento,

**Mateus Alcova:** RG ali, né?

**Ronaldo Dias:** RG, o comprometiz de coisa a gente pode pegar pelo solicitante ou pode pegar pelo garantidor.

  
  

### **00:57:53**

  

**Luiz Morais:** Так. Yeah.

**Ronaldo Dias:** Aí é a critério do consultor ali. Só que tem os que são específicos do garantidor. Para gravar a voz tem que ser com garantidor idealmente, né? Dá para pegar o principal e pedir para ele gravar, mas eu acho que não vai funcionar em todos os casos. Eh, e tem menos segurança. Só que a biometria em específico, ela tem que ser feita conversando com o garantidor e fazer esse telefone sem field de mandar pro solicitante que o solicitante mandar pro garantidor, não. No. funciona. Eh, o ideal é falar direto com o garantidor.

**Gustavo Bertolino:** Mas aqui eu tô assumindo que ele vai entrar em contato direto com o garantidor, porque ele já tem um contato nesse momento aqui

**Ronaldo Dias:** É, aí esse é o ponto que eu levantei. Se eles conseguem entrar em contato. Eu acho que sim.

**Gustavo Bertolino:** de eh de novo eu tô assumindo que isso já tá meio que implementado lá

**Ronaldo Dias:** Tá.

**Gustavo Bertolino:** pela estrutura da Tuel ou pelo chat que o comercial consegue fazer com solicitante, ele também conseguiria fazer com garantidor.

  
  

### **00:58:49**

  

**Ronaldo Dias:** É,

**Mateus Alcova:** É o número.

**Ronaldo Dias:** é que o solicitante a gente cria contato.

**Mateus Alcova:** O número ele tem ali em tela. A questão é como o acesso para mandar um oi no WhatsApp,

**Ronaldo Dias:** É,

**Mateus Alcova:** né? Eh,

**Ronaldo Dias:** é,

**Mateus Alcova:** isso eu não sei como é feito,

**Ronaldo Dias:** vou,

**Mateus Alcova:** Ronaldo,

**Ronaldo Dias:** eu pergunto pro comercial e trago assim que essa informação, tá, galera? Eh,

**Mateus Alcova:** tá?

**Ronaldo Dias:** então, só esse é um ponto que importante pra gente ter, porque senão a gente tá partindo uma premissa que eles têm como entrar em contato com o contato que a gente uma pessoa que a gente não criou contato e às

**Gustavo Bertolino:** Eh Да.

**Ronaldo Dias:** vezes não é uma verdade, tá? Eh, então vamos lá. Da biometria, primeiro item da biometria. Aqui a gente vai gerar a intenção de biometria, vai ter o link dessa intenção lá no backoffice, na tarefa ali de coleta da biometria. E o consultor manda isso pro garantidor. Garantidor realiza biometria ou falha tentando, né?

  
  

### **00:59:36**

  

**Ronaldo Dias:** E a gente escuta um evento de trust eh em autoacte long para completar o step. eh, documento de residência, a gente vai pegar o endereço que a gente recebeu do do garantidor na etapa anterior e a gente vai rodar a a checagem que de isenção de eh comprovante de

**Mateus Alcova:** A política.

**Ronaldo Dias:** residência.

**Mateus Alcova:** Isso.

**Ronaldo Dias:** Se for aprovado, segue barco. Se não for aprovado, a gente tem que abrir uma uma a coleta. a gente abre um step de coleta aqui em específico, né? Que aí coleta e tem que abrir uma tarefa de backoffice para ou vai ser a

**Gustavo Bertolino:** anexo o documento lá.

**Ronaldo Dias:** mesma, na verdade vai ser a mesma final.

**Gustavo Bertolino:** Não vai ser a tarefa do comercial. Entendi.

**Ronaldo Dias:** É o comercial,

**Gustavo Bertolino:** Não vai ter nada de

**Ronaldo Dias:** o comercial vai ter a tarefa de coleta e a tarefa de análise é uma sola no final do garantidor como

**Mateus Alcova:** Isso

**Ronaldo Dias:** um todo, certo?

**Gustavo Bertolino:** Isso

**Ronaldo Dias:** Não vai ter uma específica para esse pacotinho.

  
  

### **01:00:33**

  

**Ronaldo Dias:** Acho que foi esse o combinado, correto?

**Mateus Alcova:** eh vai ter uma específica para esse pacotinho.

**Gustavo Bertolino:** não, pera aí. Vai

**Mateus Alcova:** Sim.

**Ronaldo Dias:** Tá,

**Mateus Alcova:** Eh,

**Ronaldo Dias:** vai ter

**Mateus Alcova:** vai rodar a política. Se deu rejeitado, abre o step de coleta do comprovante de residência.

**Ronaldo Dias:** e a validação dessa coleta.

**Mateus Alcova:** Ah, tá aí. Ah, entendi. Aí fica paraa política validação.

**Ronaldo Dias:** Perfeito. Então, beleza. Então, não tem uma backoffice in, sei lá,

**Mateus Alcova:** Isso não é,

**Ronaldo Dias:** incomidence proof, não existe isso.

**Mateus Alcova:** não existe.

**Ronaldo Dias:** Vai ser no final. Perfeito.

**Mateus Alcova:** É.

**Ronaldo Dias:** Eh, depois documento de identidade. Documento de identidade. A gente vai fazer um esquema que a gente faz o padoffice, né? Então, a gente vai receber o arquivo, faz o padoffice e aqui a gente vai rodar o step de validation, certo? Assim como a gente faz pro solicitante, porque esse tem ou Vai rodar tudo junto lá no final.

**Gustavo Bertolino:** É, eu entendi que aqui rodaria o o a validação automática também,

  
  

### **01:01:28**

  

**Ronaldo Dias:** Eu é,

**Gustavo Bertolino:** não? já nesse momento aqui.

**Ronaldo Dias:** eu acho que é melhor

**Luiz Morais:** A documentoscopia manager. Claro.

**Ronaldo Dias:** isso.

**Mateus Alcova:** É isso. esse fluxo. Eu realmente eu não tinha pensado nisso, então eu não posso

**Luiz Morais:** Tem que tem que enviar pro backofice rodado cometoscopia manager. Depois se quiser roda com

**Ronaldo Dias:** É, eu acho que aqui vale porque a gente já tá fazendo pro principal essa checagem, né? Então, teria a caixinha ali de checagem do da documentoscopia.

**Gustavo Bertolino:** Mas veja aqui, tá descrito que a documentoscopia rodaria também na política de garantidor.

**Ronaldo Dias:** Ah,

**Gustavo Bertolino:** Será que a gente precisa rodar a validação automática nesse momento aqui?

**Ronaldo Dias:** não é que é que acho que são coisas diferentes, tá? lá ele deve olhar só o guardreio de que ela foi executada, porque aqui a gente tá batendo num birô externo,

**Gustavo Bertolino:** Hum.

**Ronaldo Dias:** pegando um score e isso fica em trust. A política, ela vai consultar trust para ver se isso foi executado, qual foi a classificação.

  
  

### **01:02:33**

  

**Ronaldo Dias:** Então a gente precisa rodar,

**Gustavo Bertolino:** Boa,

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** boa.

**Ronaldo Dias:** Eh, então beleza, a gente passou por biometria, residência, eh, identidade. O voz, a gente já conversou aqui, é, é basicamente é o arquivo faz o pilot desse arquivo, não tem mistério. Talvez o mistério é o tipo do arquivo ali que a gente tá falando,

**Gustavo Bertolino:** É

**Ronaldo Dias:** mas não tem maiores análises. análise é puramente manual aqui e esqueci de

**Gustavo Bertolino:** a do vínculo,

**Ronaldo Dias:** algum de vínculo.

**Mateus Alcova:** o comprovante de o vínculo.

**Gustavo Bertolino:** né?

**Ronaldo Dias:** Boa. Aqui também é um documento sem nenhuma outra análise adicional,

**Mateus Alcova:** Isso.

**Ronaldo Dias:** correto?

**Mateus Alcova:** Eh, esse é até um ponto que o Gu, eh, não tem uma análise adicional, só tem a própria regra dele ali que não envolve política, tá, Ronaldo? É só, por exemplo, se for cônjugue e precisa ter o comprovante, eh, roda um step de validação, sabe?

**Ronaldo Dias:** Mas a gente checa o documento ou é o é a própria mesa aqui?

**Mateus Alcova:** Não é de acordo com a opção mesmo que o garantidor

  
  

### **01:03:33**

  

**Ronaldo Dias:** Olha,

**Mateus Alcova:** respondeu.

**Ronaldo Dias:** tá? Então, conforme as respostas,

**Mateus Alcova:** O Isso,

**Ronaldo Dias:** a gente muda muda como aparece ali, não?

**Mateus Alcova:** isso.

**Ronaldo Dias:** Beleza.

**Gustavo Bertolino:** É, e aqui eh, a gente tem o os tipos de documento que são que são necessários para comprovar o vínculo,

**Luiz Morais:** Yeah.

**Gustavo Bertolino:** tá? Eu achei essa documentação aqui também, ó,

**Mateus Alcova:** p\*\*\*\*.

**Gustavo Bertolino:** porque a dúvida era,

**Ronaldo Dias:** B.

**Gustavo Bertolino:** em caso de necessitado do comprovante de vínculo, qual é o tipo de documento que precisa ser enviado, entendeu? Coletado aqui, na verdade. E aí aqui essa doc especifica quais são os documentos.

**Mateus Alcova:** Ah, legal.

**Gustavo Bertolino:** Isso aqui é importante pra gente saber qual é o tipo de documento que vai ser exigido aqui nessa etapa, tá? na coleta, caso ele não seja isento,

**Mateus Alcova:** Ah, tá,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** entendi. Então, teria que ter uma no front change do backoffice ali, teria que ter casar essas tipagens pro comercial escolher que tipo de arquivo que é e subir

  
  

### **01:04:31**

  

**Gustavo Bertolino:** É,

**Mateus Alcova:** para documents.

**Gustavo Bertolino:** é. E ele precisa tipo verificar que o documento é de é de fato uma certidão de nascimento,

**Mateus Alcova:** Ah.

**Gustavo Bertolino:** né, para então ele inserir lá

**Ronaldo Dias:** ou vai ser invalidado na hora de por formalização,

**Gustavo Bertolino:** do É,

**Ronaldo Dias:** na hora de analisar, vai ser negado. Да.

**Gustavo Bertolino:** mas a etapa aqui é só de coleta, tá? Então ele vai verificar ali o vínculo que foi cadastrado no momento aqui que foi criada a person pro garantidor. Aí depender do vínculo que for que estiver lá gravado, ele vai dar um approved ou ele vai exigir a coleta do comprovante. Mais tarde isso vai ser verificado ali ou pela política. Eu eu entendi isso, tá? ou pela política ou de maneira manual ali pela mesa.

**Luiz Morais:** Так. M.

**Ronaldo Dias:** Isso é a política. Eu acho que ela não vai aprovar, tá gente? Porque eu acho que ela não consegue bater o

**Gustavo Bertolino:** Ela não vai verificar vínculo.

**Ronaldo Dias:** tipo o detalhe do que tá no documento, a gravação de áudio, eles não vão deixar ela provar automático.

  
  

### **01:05:31**

  

**Ronaldo Dias:** Ela vai analisar algumas coisas, gerar o PDF do crio e a mesa vai ver o detalhe disso depois.

**Gustavo Bertolino:** Não, mas em caso de a política de garantidor aprovar diretamente, não gerar grayzone,

**Ronaldo Dias:** Eh, eu acho que ela vai gerar grison sempre.

**Mateus Alcova:** sempre.

**Ronaldo Dias:** Não, não boto fé,

**Mateus Alcova:** sempre Grisone.

**Ronaldo Dias:** não boto fé de que eles vão deixar passar por enquanto a aprovação automática,

**Mateus Alcova:** Ah, então a gente a gente precisa de decisão assistir então,

**Ronaldo Dias:** tá?

**Mateus Alcova:** Ronaldo.

**Ronaldo Dias:** Não, mas vai ter o a tarefa.

**Gustavo Bertolino:** não, mas vai ter a tarefa, a tarefa de análise garantidor.

**Ronaldo Dias:** Vai ter a tarefa. Eu eu tô falando aqui sem ter certeza,

**Gustavo Bertolino:** Мать.

**Ronaldo Dias:** tá? Eu eu vou posso confirmar, mas eu não acho que eu eu acho que eu ouvi por alto que não ia ter aprovação nessa nessa política. Ela ele ela roda para gerar insumo para análise manual,

**Mateus Alcova:** Entendi.

**Ronaldo Dias:** tá? É um ponto bem complexo, cheio de fraude. E tem coisas que é difícil de aferir.

  
  

### **01:06:18**

  

**Ronaldo Dias:** Como é que eles vão aferir que o áudio tá gravado correto, que não é alguém fingindo voz? Eh, isso é uma análise que hoje é muito humana, então eu acho difícil eles quererem automatizar isso, tá? nesse nível agora, talvez um tempo. Sim, mas acho que agora ela tá mais com uma decisão automática, mas com um automatizador do processo. Eu conforme trago para vocês, mas pro nosso cenário aqui muda pouco, tá?

**Gustavo Bertolino:** Uhum.

**Ronaldo Dias:** A gente já vai ter que ter a tarefa de qualquer forma.

**Gustavo Bertolino:** Boa. Eh, bom,

**Mateus Alcova:** Faz sentido.

**Gustavo Bertolino:** aí não,

**Mateus Alcova:** Ah, fal faligo.

**Gustavo Bertolino:** aí concluído esses blocos aqui, o cliente e o garantidor t insumos necessários para para rodar a política de contrato, política de garantidor.

**Mateus Alcova:** Isso aí.

**Ronaldo Dias:** Isso. E aí,

**Mateus Alcova:** A

**Ronaldo Dias:** só que aí sendo aprovado, quando chega em contrato,

**Gustavo Bertolino:** É,

**Ronaldo Dias:** a gente tem normal,

**Gustavo Bertolino:** aí vai rodar a análise de formalização que já existe hoje. Aí vai rodar isso.

**Ronaldo Dias:** isso passando dela, aí chega no contrato e aí M.

  
  

### **01:07:24**

  

**Gustavo Bertolino:** É,

**Ronaldo Dias:** que é ajuste que a gente precisa para gerar os dois os dois

**Gustavo Bertolino:** é, aí é uma coisa,

**Ronaldo Dias:** contratos.

**Gustavo Bertolino:** é um ponto também que eu vou verificar se tem alguma coisa pendente pra gente ajustar em termos de template ou coisa do

**Luiz Morais:** M.

**Gustavo Bertolino:** tipo, porque eu entendi que o MAT também não conseguiu ver essa parte, tá?

**Mateus Alcova:** Exato. É, sua parte eu não consegui ver. Eu eu para você tá fechado ali o a parte de greyzone na política do garantidor e o que que o analista vai ver em tela? O que que formalização vai ver?

**Gustavo Bertolino:** Cara, entendi que sim, porque assim, se a gente vai espelhar o que já existe hoje para para análise de formalização backoffice, se a gente vai seguir o mesmo padrão dessa tarefa,

**Mateus Alcova:** Ah, é que hoje, ah,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** eu acho que eu perdi o fio da meada aí.

**Ronaldo Dias:** Ela

**Mateus Alcova:** É que hoje formalização, formalization análisis, ela é um agrupamento de coisas, né? Ela verifica várias coisas,

  
  

### **01:08:18**

  

**Gustavo Bertolino:** Isso

**Ronaldo Dias:** olha várias coisas.

**Mateus Alcova:** né? É isso que eu esqueci. Entendi. A gente utilizaria essa mesma step para esse para esse ponto.

**Gustavo Bertolino:** é

**Mateus Alcova:** Então, quais são, tipo, eu fiquei na dúvida, tipo, ah, quais são as tabs que vai ter, entendeu, no backoffice para esse cenário?

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** entendi que vai ser a mesma TEB aqui dessa dessa dessa tarefa aqui.

**Ronaldo Dias:** eu acho que dá para ir a É,

**Mateus Alcova:** Ah, legal, cara. Entendi. Então,

**Ronaldo Dias:** daria para ir pelas mesmas. Eu acho que o mais que eles poderiam precisar adicional é da biometria. E aí a gente ou enriquece lá no visualizador de propostas ou joga eles no backoffice de person, tá? Mas aí dá paraa gente fechar no nos combinados ali com eles.

**Mateus Alcova:** boa. E aí, Gu, tá vendo essa aba de documents aí? Isso que seria importante. Eu acho que essa aba ela tá linkcando com base na lap, não é? A a relation do do doc, né?

  
  

### **01:09:11**

  

**Gustavo Bertolino:** M.

**Mateus Alcova:** E a gente vai linkar com a person. Então aí não exibiria. Eh, seria bom a gente ver. Ah, por isso que eu tinha falado de acrescentar a LAP também, sabe? É isso de todos os

**Gustavo Bertolino:** aap no relation do do documento. É isso?

**Ronaldo Dias:** Certeza que esses documentos,

**Gustavo Bertolino:** Bem-vindo.

**Mateus Alcova:** comprovantes,

**Ronaldo Dias:** esses documentos não são da Laps, são de person que já tá listando aí hoje.

**Mateus Alcova:** cara. Eu acho que é filtrado pela LAAP,

**Luiz Morais:** Ja.

**Mateus Alcova:** pel tipo você tá analisando essa proposta aqui, aí você joga o filtro que é relacionado à LAAP.

**Ronaldo Dias:** É, não, mas aí se for, ele vai trazer todas as persons ou deveria, pelo menos?

**Mateus Alcova:** É que depende. É que assim, Ronaldo, na hora de subir os comprovantes na etapa anterior ali,

**Ronaldo Dias:** Aham.

**Mateus Alcova:** a gente tá relacionando o doc que subiu somente com a personando com a lápid do solicitante,

**Ronaldo Dias:** Tá.

**Mateus Alcova:** entendeu?

**Gustavo Bertolino:** Parece que é com a lap, sim.

  
  

### **01:10:06**

  

**Gustavo Bertolino:** Ó, relation with lap e tarari tarará.

**Mateus Alcova:** É, a gente teria que fazer um ajuste para colocar a e a person dos do garantidor também, entendeu,

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** ou fazer mais uma relação. Você sabe, Luiz, você aceita mais de uma relação eh tipo person. Esse doc aqui tá relacionado a essa person.

**Luiz Morais:** Cara, eu não tenho esse informação de cabeça,

**Mateus Alcova:** Acho que era dá para o MCP

**Luiz Morais:** mas eu vou correr atrás e lá no Такч.

**Aurelio Saraiva:** Eh, suporta assim,

**Gustavo Bertolino:** Mas,

**Aurelio Saraiva:** tá?

**Gustavo Bertolino:** mas veja,

**Mateus Alcova:** suporta a

**Aurelio Saraiva:** Suporta, pode. Você pode botar um relacionamento lá que é ele pertence aquela aquela

**Mateus Alcova:** Belong.

**Aurelio Saraiva:** long, aquela uma ou duas pessoas, quantos quiser, na verdade, tá? Eh,

**Mateus Alcova:** Hum.

**Aurelio Saraiva:** dá para verificar um asset também, ou seja, na verdade dá para ter os três, tá? É low application asset e a e pers

**Mateus Alcova:** Na sua visão, você vê que faz sentido, Aurélio? É, por exemplo, aqui, ó, aqui a gente tá falando de garantidor.

  
  

### **01:11:06**

  

**Mateus Alcova:** Eh, faz sentido ter esse link com a LAP do solicitante,

**Gustavo Bertolino:** Угу.

**Mateus Alcova:** os docs que ele subiu,

**Aurelio Saraiva:** do solicit não,

**Mateus Alcova:** os compromos que ele subiu dele?

**Aurelio Saraiva:** assim, eh, assim, se o documento é do proponente principal, tá? Ele tá vinculado a person proprio principal e a LAAP que tá vinculada, tá? Se não for o garantidor, né, por exemplo, de algum adicional, ele tá vinculado a perto do garantidor, mas a LAAP que tá associada também. Ou seja, então quando eu busco a LAP, né, eh todos os documentos que são naquela lap, né, ele vai me retornar todos os documentos independente da person que eu tiver vinculado,

**Mateus Alcova:** Ah, legal.

**Aurelio Saraiva:** tá?

**Mateus Alcova:** Então,

**Aurelio Saraiva:** E aí se eu quiser filtrar, eu quero só principal, não, agora me retorna. da lap X do proponente principal ou do garantidor,

**Mateus Alcova:** legal. Então,

**Aurelio Saraiva:** tá?

**Mateus Alcova:** nos uploads que a gente for fazer, ô Mari, também é importante para você saber, né? Aí nos uploads seria legal a gente linkar também com a lap do solicitante principal, entendeu?

  
  

### **01:12:08**

  

**Gustavo Bertolino:** com a person, né?

**Mateus Alcova:** Eh, a Perso a gente já tá fazendo o link, né? a gente sobe o arquivo e já linka com a perso. Aí agora seria ideal linkar com a LAAP também, dois links, né, pro o o comprovante de residência, documento, eh vínculo, se precisar, todos eles terem um link tanto em na person do do garantidor e a LAAP do solicitante.

**Gustavo Bertolino:** Porque aqui eu vou ter a tarefa do de análise garantidor. Eu vou ter que ter a sua preocupação é a gente mostrar só os documentos concernentes ao garantidor.

**Mateus Alcova:** Não,

**Gustavo Bertolino:** É isso.

**Mateus Alcova:** a minha a questão é assim se der greay zone na política do garantidor e o analista de formalização tá nessa tela, ele não vai ver os os comprovantes do garantidor, entendeu? Os documentos. Ele não vai ver, Gu, porque a gente fez o pad linkando com a person, entendeu?

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** Aí ele vai ver a a os docs do solicitante e não do garantidor.

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** Eh, esse é o ponto. Eu acho, acho que é só em documents, né, que vai precisar desse.

  
  

### **01:13:21**

  

**Mateus Alcova:** Acho que é só isso mesmo.

**Gustavo Bertolino:** Deixa eu anotar aqui então. Boa. Eh, mas em termos de escopo geral aqui dessa parte da tarefa de garantidor, ele vai seguir então o mesmo padrão dessa tarefa de análise backofice, análise formalização backofice. Ah, e aí eu vou levar esse esse ponto lá de volta pro pessoal pra gente simplificar e não e não ficar travado aqui nessa parte, tá? E aí,

**Mateus Alcova:** Aí poderia.

**Gustavo Bertolino:** quanto ao pendenciamento, a gente não vai ter,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** a gente só vai ter aprovação e reprovação.

**Mateus Alcova:** tá. M.

**Gustavo Bertolino:** E aí seguimos dessa forma também pro pro primeiro rollout. Pode. Você ia falar alguma coisa, Mat?

**Mateus Alcova:** Não era essa dúvida mesmo se a gente não ia ter o pendenciamento. Você matou aí.

**Gustavo Bertolino:** Boa. E aí a parte de contrato, eu vou ter que eh também correr atrás ali eh enquanto puder para ver se tá tudo adequado,

**Ronaldo Dias:** Eu

**Gustavo Bertolino:** pra gente já ter o contrato do garantidor e o contrato do cliente ali, tá?

  
  

### **01:14:54**

  

**Ronaldo Dias:** acredito que está certo, porque eu já ouvi contracts já comentando, né, de que é é capaz de lidar com múltiplos participantes, mas é importante ver se tem algum detalhe a mais que a gente precisa fazer, tá?

**Mateus Alcova:** Jesus.

**Ronaldo Dias:** Mas controle que suporta Так.

**Gustavo Bertolino:** Boa. Eu quero só ver um último ponto aqui, ó, disso aqui, ó. Reabrir step de coleta e garantidor no contract signature customer.

**Ronaldo Dias:** Ja.

**Gustavo Bertolino:** Você sabe o que que seria isso, Mati?

**Mateus Alcova:** Ah, reabrir step de coleta e garantidor no

**Gustavo Bertolino:** se tá previsto a gente reabrir algum step no na etapa de assinatura.

**Mateus Alcova:** era muito mais essa dúvida do pós ali, né? Como ia ficar a questão de formalização, sabe? Mas agora acho que tudo mudou, né? Que a gente tá decidido aqui. Ah,

**Gustavo Bertolino:** é que o step de de signature é é depois da já é depois da política da etapa de formalização, né?

**Mateus Alcova:** quando ela tá toda aprovada,

**Gustavo Bertolino:** Então aí a gente é,

**Mateus Alcova:** né? Não tá fazendo muito sentido não,

  
  

### **01:16:08**

  

**Gustavo Bertolino:** então a gente vai ter alguma reabertura? Ficou alinhado alguma coisa com o pessoal sobre isso?

**Mateus Alcova:** cara. Eu acho que não. Acho que é era esse escopo e eu acho que aí deu uma alucinada ali nessa no step em si,

**Gustavo Bertolino:** Так.

**Mateus Alcova:** tá? Porque se você for ver ali os cenários, é muito que aquilo que a gente falou, né? Cenário um ali para você ver, ó. Residência reprovada, dado que formalização reprovou o comprovante, quando workerflow recebe, eh, volta a ficar pender. E não é isso, né, que a gente vai fazer, entendeu? Então, algo que eu tinha refinado pensando que o step de customer ia ficar como como pend, né? Entendeu?

**Gustavo Bertolino:** Так.

**Mateus Alcova:** Acho que dá para cancelar isso aí.

**Marcelo Rodrigues (Marcelinho):** É, a princípio vamos descartar direto, né? Não tem reprovando na política já é como funciona hoje,

**Mateus Alcova:** Eh Ja.

**Marcelo Rodrigues (Marcelinho):** né? Já descarta.

**Gustavo Bertolino:** Boa. Então, deixa eu anotar aqui. Ah, um último ponto aqui de dúvida, eh, a política de que UIC a gente vai rodar pros dois.

  
  

### **01:17:52**

  

**Gustavo Bertolino:** Como que vai ser isso?

**Mateus Alcova:** Eh, somente pro solicitante, tá?

**Gustavo Bertolino:** Ah, tá.

**Mateus Alcova:** Aí ela, se você vê no workfow, no do no fluxograma ali, ela precisa ser aprovada pra política do garantidor rodar, que até eu queria um step para isso,

**Gustavo Bertolino:** Boa,

**Mateus Alcova:** tá? que abstrai a política do garantidor,

**Gustavo Bertolino:** boa,

**Mateus Alcova:** que é o war análisis automó ele.

**Gustavo Bertolino:** boa. Lembrei, lembrei. Tá certo.

**Mateus Alcova:** Boa aí a política do garantidor já tem que o IC

**Gustavo Bertolino:** Boa.

**Mateus Alcova:** dentro dele. O pessoal garantiu lá.

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** Aí não precisa ter um KC para pro garantidor, tá?

**Gustavo Bertolino:** Beleza, fechou. Ah, um outro ponto que eu alinho com o pessoal lá da operação hoje é que esse esse bloco aqui de rodar a política de garantidor e depois rodar a política de contratos, ela vai ser sequencial, tá? Não vai ser em paralelo. Então, primeiro roda a política de garantidor, uma vez que tem o garantidor ali, eh, para essa proposta. E aí, uma vez que rodou esse fluxo aqui, sendo aprovado, ele cai para pra etapa de formalização e aí sim vai rodar a política de de contratos que vai fazer de fato pente fino ali pro solicitante, tá?

  
  

### **01:19:10**

  

**Gustavo Bertolino:** Então esse fluxo, esse fluxo aqui é sequencial, não tem nada em paralelo, tá bom?

**Mateus Alcova:** Pegar o gol. Beleza.

**Gustavo Bertolino:** Acho que a gente se estendeu bastante. Eu queria só o não sei se o Ronaldo tá aí.

**Mateus Alcova:** Não, ele acabou de sair, cara.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Precisou ir para uma outra.

**Gustavo Bertolino:** eu eu vou precisar também alinhar uma divisão de tarefas aqui, pessoal, porque sexta é o meu último dia. sai de férias na segunda e a gente precia se dividir aqui quanto a atacar esses blocos, sabe? Eu vou puxar o Ronaldo para ter uma conversa com ele para gente ver como que a gente se divide, tá? Mas já antecipando a questão de a gente se planejar para dar continuidade nessa iniciativa, tá?

**Vinicius Rodrigues:** O Mat entra de férias quando Mat?

**Gustavo Bertolino:** Aí eu vou

**Mateus Alcova:** No mesmo dia que o Gu,

**Vinicius Rodrigues:** Ah, é,

**Gustavo Bertolino:** Да.

**Mateus Alcova:** a gente não sabia disso.

**Vinicius Rodrigues:** então no fim é vai ter eu e a Mari,

**Mateus Alcova:** É no fim, cara.

  
  

### **01:20:01**

  

**Mateus Alcova:** Да.

**Vinicius Rodrigues:** porque acho que o Marcelin vai tá focado na edição. E aí já hoje eu finalizo a análise de crédito e aí talvez se eu e aí inclusive o Renan tinha comentado sobre priorizar aquela outra iniciativa de ter as tags, então seria teria mais iniciativas do que por pessoas, né? Então a gente tem que revisar isso também.

**Gustavo Bertolino:** É exato. Eu vou puxar o Ronaldo pra gente ver o que como que vai como que a gente vai seguir, tá? Nessa questão também.

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** Bog.

**Vinicius Rodrigues:** Mas tu termina até sexta, pô. Não é possível.

**Mateus Alcova:** Isso aí. Falei, a Person já tá criada,

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** né?

**Gustavo Bertolino:** cara.

**Mateus Alcova:** Fale aí.

**Gustavo Bertolino:** Nossa, cara.

**Mateus Alcova:** Primeira etapa ali já tá criada. Só falta o resto.

**Gustavo Bertolino:** Poxa,

**Mateus Alcova:** Bastante coisa, né, gente?

**Gustavo Bertolino:** bastante coisa,

**Mateus Alcova:** Legal,

**Gustavo Bertolino:** cara.

**Mateus Alcova:** não foi bem legal fazer o refinamento disso aí. Gostei bastante.

**Gustavo Bertolino:** Boa. Eu, bom, então vou puxar o que precisa puxar lá com o pessoal para levar de volta o que a gente definiu aqui lá pro pessoal de operação e tal. E vou ver com o Ronaldo a questão de próximos passos ali com quem a gente vai poder dividir a iniciativa aqui. Valeu, pessoal.

**Mateus Alcova:** Valeu, Gu.

**Gustavo Bertolino:** Bom trabalho.

**Mateus Alcova:** Top demais.

**Vinicius Rodrigues:** Beleza,

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** gente.

**Mateus Alcova:** tchau, galera. Ah.

**Marcelo Rodrigues (Marcelinho):** Bom,

**Luiz Morais:** Valeu, valeu.

  
  

### **A transcrição foi encerrada após 01:21:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr