# ð Observações  

 abr. 23, 2026

## Alinhamento Novo AE \[prodtech e design\]

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=NnNwNjJwMzQ2Y3NqNGI5aDcxZ2o2YjlrNzBvbTRiYjI2Z3NqOGJiMjZsZ202b2htNzByNjJjYjJjZ18yMDI2MDQyM1QxMzMwMDBaIHJlbmFuLnNhbnRvczJAY3JlZGl0YXMuY29t) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### Resumo

Revisão detalhada da estrutura do backoffice focada em dados de pagamento, biometria e estrutura de abas, com a principal decisão de restringir o fluxo do analista de crédito a tarefas de Greyzone.  
  
**Dados e Layout do Backoffice**  
A equipe discutiu as informações de pagamento, contrato e biometria no backoffice, destacando a necessidade de ajustes no layout provisório para incluir detalhes de desembolso, como chave Pix, favorecido e status do pagamento. Foi confirmada a implementação de abas para informações bancárias, status de pagamento, biometria e documentos.  
  
**Fluxo Automatizado de Biometria**  
Foi confirmado que o reenvio do link de biometria ao cliente, em caso de negativa ou greyzone, já é automatizado via SMS ou WhatsApp, eliminando a necessidade de intervenção manual do consultor. A aba de documentos precisa de um botão para visualização e do status de análise de documentoscopia.  
  
**Foco do Analista no Greyzone**  
Foi decidido que o fluxo de trabalho do analista de crédito deve ser focado apenas em tarefas de ‘Greyzone’ que requerem intervenção manual, evitando misturar a ficha completa do cliente com ações de tarefas. O analista acessará apenas os resultados de análise de crédito e políticas através da aba Análises, sem acesso direto ao CRIVO.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Trazer Resumo: Trazer resumo das validações para Raul.
  - \[O grupo\] Validar Tabela: Validar a tabela de depar com os times de crédito, comercial e formalização.
  - \[Aurelio Saraiva\] Trazer Comprovante: Integrar o comprovante na tela de pagamento. Incluir botão para baixar comprovante.
  - \[Aurelio Saraiva\] Ajustar Layout: Fazer revisão do layout e normalizar o design. Colocar itens informacionais faltantes na tela.
  - \[Aurelio Saraiva\] Corrigir Bug: Corrigir o bug da aba de notas que está mostrando somente a última nota.
  - \[Aurelio Saraiva\] Solicitar Protótipo: Pedir à Claudinha para criar um protótipo visualizado.
  - \[Aurelio Saraiva\] Enviar Protótipo: Enviar o novo protótipo para o grupo usar como referência.
  - \[Tatiana Nogueira, Erika Miwa Takahama\] Evoluir Apresentação: Conversar para evoluir o protótipo visando a apresentação de amanhã.
  - \[Ronaldo Dias\] Enviar Sugestão: Mandar sugestão de protótipo baseado em ideias próprias.

  
  

### Detalhes

  - **Atualizações de Dados de Pagamento e Contrato**: Tatiana Nogueira e Aurelio Saraiva discutiram as informações que foram criadas no backoffice, incluindo dados de pagamento, contrato e biometria. Aurelio Saraiva confirmou que essas informações seriam visualizadas na tela do backoffice, especificamente no portal de operações, e que um layout provisório já existia, embora precisasse de ajustes. Tatiana Nogueira perguntou sobre o layout, já que o design final ainda não havia sido mostrado.
  - **Ajustes no Layout e Informações de Pagamento**: Aurelio Saraiva detalhou os ajustes necessários no layout para incluir informações de pagamento e desembolso, como a chave Pix e o favorecido, o valor a ser pago e o status do pagamento na BSP. Aurelio Saraiva resumiu que as informações de pagamento incluíam a chave Pix para depósito, o favorecido, o valor do depósito e o status de pagamento. Eles também discutiram a necessidade de ter um comprovante de pagamento e um botão para baixá-lo, o que ainda não estava implementado.
  - **Processo de Biometria e Reenvio de Link**: Foi levantada a questão do reenvio do link de biometria ao cliente, que Tatiana Nogueira sugeriu ser automatizado em caso de negativa ou "greyzone". Erika Miwa Takahama confirmou que o envio dessas mensagens já é feito automaticamente via SMS ou WhatsApp, usando os dados de contato cadastrados, e que o consultor não precisaria de uma tarefa para isso. Aurelio Saraiva concordou, sugerindo que se o cliente precisasse corrigir os dados de contato antes do reenvio, eles teriam que primeiro alterar informações como endereço e e-mail.
  - **Visibilidade da Proposta e Estrutura de Abas**: Aurelio Saraiva resumiu as abas de informação que eles anteciparam para fornecer visibilidade da proposta, incluindo pagamento e biometria, destacando que o layout ainda não era o final. As abas implementadas incluíram informações bancárias, quem receberia o valor, status e data do processo de pagamento. Em relação à biometria, Aurelio Saraiva mencionou que era importante para o time de formalização verificar o status de aprovação e que era possível incluir a lista de todas as tentativas de biometria.
  - **Detalhes da Biometria e Documentos**: Aurelio Saraiva explicou que as informações de biometria validada eram úteis e poderiam incluir todas as tentativas, mesmo que falhas ou pendentes. A aba de documentos foi implementada para mostrar os \*uploads\* feitos pelo cliente, mas ainda faltava o botão para visualizar o documento e o status da análise de documentoscopia. Eles também trouxeram a seção de "Notas" de outro sistema, que funcionava bem e onde constava o e-mail do usuário que escrevia a nota.
  - **Contratos e Análises de Crédito**: A aba de Contratos trazia o número do contrato e as datas importantes, como se ele foi assinado ou não, e havia uma discussão sobre adicionar um botão para baixar o documento. A aba de Análises consolidava todas as análises de crédito e políticas executadas na proposta, permitindo visualizar o resultado e baixar um relatório PDF da CRIVO com todos os detalhes. Ronaldo Dias sugeriu configurar um controle de acesso para restringir a visualização de certas análises/políticas, como era feito em outros produtos.
  - **Fluxo de Trabalho do Analista de Crédito e Greyzone**: Tatiana Nogueira questionou como o analista de crédito faria seu trabalho, já que Aurelio Saraiva não queria que eles acessassem o sistema CRIVO diretamente. Aurelio Saraiva confirmou que, assim como no Consignado, eles teriam acesso apenas aos resultados das análises por meio da aba Análises. A discussão se aprofundou sobre o cenário de "Greyzone", onde o analista decidiria se aprovava ou não com base nos alertas, mas sem manipular cálculos já realizados pelo sistema.
  - **Conceito de Tarefas e Greyzone versus Ficha Completa**: Aurelio Saraiva argumentou contra misturar a ficha completa do cliente com ações de tarefas, pois isso tornaria a tela dispersa e tiraria o foco do conceito de tarefas. Ele defendeu que o fluxo deveria ser baseado em tarefas de "Greyzone" que não puderam ser resolvidas automaticamente (como vistoria ou documentos), e a tela deveria abrir diretamente no que o consultor precisa fazer. Tatiana Nogueira e Aurelio Saraiva concordaram que a tela deveria focar apenas nos itens de "Greyzone" para evitar enviesar a operação com o modelo antigo.
  - **Próximos Passos para Protótipo e Reunião**: Tatiana Nogueira planejou remarcar a reunião para o dia seguinte para dar tempo de trabalhar nos ajustes, possivelmente às 11h, e Aurelio Saraiva se ofereceu para pedir à Claudinha que criasse um protótipo com a visão deles para ser usado como referência. Eles concordaram que o resultado final seria uma mescla dos protótipos existentes e da visão de Aurelio Saraiva, focando em deixar claro o cenário de Greyzone e as ações necessárias para o analista.
  - **Atualização do Primeiro Milestone (Renan Santos)**: Renan Santos forneceu um resumo do primeiro \*milestone\*, indicando que estavam corrigindo um problema na tela de oferta que não estava requisitando informações do \*backend\*. Eles conseguiram corrigir as políticas de análise de crédito e a isenção, e a próxima etapa era resolver a questão da oferta para que pudessem seguir com a esteira, testando OTP, datoscopia, biometria e Pix. O objetivo em produção era chegar até a geração do contrato, e eles continuariam a testar com o lead do Ronaldo por ser mais "limpo" antes de realizar um teste completo com o lead do Thiago.
  - **Validações de Contrato e Políticas**: Lucas Satiro questionou se alguma regra de contrato havia sido removida para que o contrato fosse gerado automaticamente no primeiro \*milestone\*, mas Renan Santos esclareceu que a política de contrato seria a mesma. As mudanças eram na forma como algumas validações eram passadas para a política, seguindo o mesmo padrão da esteira antiga. Renan Santos forneceu um exemplo de que, em cenários onde a verificação de similaridade de \*asset\* com a FIP era necessária na esteira atual, o novo cenário sempre consideraria essa verificação como verdadeira.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=nZOZ3tbHqeJQxRklPCZhDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis