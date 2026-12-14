# ð Observações  

 abr. 30, 2026

## \[User Account\] Refinamento Técnico

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[User Account\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MGlhYjhsMXJ1bWg2cWtkZTZzc205dG9xZGtfMjAyNjA0MzBUMTgwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião de alinhamento técnico sobre migração de dados, fluxos de vistoria e integração com parceiros externos.  
  
**Migração e Dados Consignados**  
A equipe confirmou que dados migrados dependem do status no sistema recupera. A análise atual foca em solucionar inconsistências no cadastro de clientes consignados.  
  
**Fluxo de Vistoria Inspection**  
O desenho do fluxo de vistoria prioriza o uso de iframes e integrações assíncronas com parceiros. Foi decidido adotar uma implementação inicial baseada no processo atual.  
  
**Requisitos e Integração Parceiros**  
Definiram-se requisitos para o produto Auto Equity e a necessidade de consultar parceiros sobre credenciais. A estratégia evita customizações complexas antes da validação interna.

  
  

### Próximas etapas

  - \[Lucas Souza\] Falar Samara: Contatar Samara Ferreira sobre quem gerou a base do consignado.
  - \[Lucas Souza\] Comunicar Cobrança: Repassar à equipe de cobrança a ausência de endereço para emissão de boleto.
  - \[Lucas Souza\] Investigar Migração: Investigar falhas na migração de dados ou a causa da falta de endereço.
  - \[David Alves Pereira\] Planejar Polling: Falar com Aurélio sobre solução de polling se parceiros negarem alternativas.
  - \[Lucas Souza\] Enviar Dúvidas: Enviar email aos parceiros com as dúvidas sobre novo produto e credenciais.

  
  

### Detalhes

  - **Discussão Sobre Clientes de Consignado e Base de Dados**: David Alves Pereira e Lucas Souza discutiram o envio de informações de clientes consignados, mencionando que Samara Ferreira gerou a base necessária. Eles revisaram que houve divergência anterior em relação a esse tema e lembraram que a Samara olhou apenas o que estava no \`recupera\` para economizar, visto que eram dados legados. Thiago Kido esclareceu que a Samara focou nos dados que estavam de fato no \`recupera\`, que se refere a clientes que foram rescindidos e estão sendo cobrados.
  - **Análise da Migração e Data de Corte**: Lucas Souza confirmou que a premissa importante era a presença do cliente no \`recupera\`, o que indicava se eles haviam sido migrados ou não, com a migração tendo ocorrido em 4 de março. Eles levantaram a hipótese de que clientes que entraram no \`recupera\` após essa data poderiam não ter sido migrados. O problema atual era que um time de cobrança (cobrança/collection) mencionou não conseguir emitir boletos para um cliente por falta de endereço, e eles vão investigar se a ausência na migração é a causa, embora isso saia do escopo de modernização.
  - **Organização da Discussão Sobre Vistoria (Inspection)**: Thiago Kido propôs iniciar a discussão sobre Vistoria (Inspection) e perguntou se havia um quadro Miro para desenhar o fluxo. Lucas Souza compartilhou um link para um Miro que estava sendo usado informalmente para centralizar as informações. Andre Da Silva Cardoso se juntou à reunião e confirmou que a pauta era sobre Vistoria, o que eles chamam de \`inspection\`.
  - **Fluxo de Telas e Criação da Vistoria**: Thiago Kido sugeriu seguir as telas do Figma para identificar o que precisa acontecer no BFF e no backend de \`inspection\`. A primeira tela do fluxo seria genérica, e o botão "começar" seria o ponto provável para criar a vistoria. Eles discutiram as regras para solicitar fotos específicas, como a foto do chassi, que dependem da idade do veículo (antes de 2016) e exigirão uma chamada para a \`L application\` para obter informações do veículo, como o ano.
  - **Processo Assíncrono de Criação da Vistoria**: David Alves Pereira levantou dúvidas sobre o momento da criação assíncrona da vistoria no parceiro (Planet ou Autovist) e o tempo de espera. Ele sugeriu que pode ser necessário adicionar uma tela de carregamento (loading) ou uma tela de status enquanto o processo assíncrono ocorre e o link é gerado. Andre Da Silva Cardoso sugeriu uma combinação de telas de status, como "estamos buscando" que atualiza para "encontrado", ou um carrossel de status.
  - **Mecanismos de Comunicação e Pulling**: David Alves Pereira explicou que a criação da vistoria é assíncrona e feita através de uma fila que aciona o parceiro, que então disponibiliza um link. Após obter o link da vistoria (seja iframe da Autovist ou outro), eles enfrentarão uma "zona cinzenta" onde não se sabe se o iframe dará uma resposta direta. Será necessário implementar um \`pulling\` (busca periódica) atrás da tela do iframe para verificar quando a vistoria for finalizada, pois os parceiros devem responder via \`webhook\`.
  - **\*\*Discussão Sobre a Tela de Finalização e o Status \`Performance\`\*\***: Eles discutiram se a tela de "aguardando" faria sentido, já que o parceiro (Planet ou Autovist) sinaliza quando a vistoria termina. Thiago Kido revisou os status e notou que o status \`performance\` indica que a vistoria foi feita, mas está em triagem, e o status \`validated\` (validado) é quando o time da Creditas entra em ação. David Alves Pereira concluiu que, como a próxima etapa é a validação interna da Creditas, a tela de "Estamos processando as imagens" talvez não faça sentido.
  - **Fluxo de Erro e Sucesso da Vistoria**: David Alves Pereira mencionou a necessidade de telas de sucesso e erro, sendo que a tela de erro deve ter um botão "tentar novamente" que direciona o cliente de volta para o início do fluxo de vistoria. Lucas Souza e David Alves Pereira concordaram que a tela de erro deve ser genérica e a validação só deve ocorrer após a experiência do parceiro ser concluída. Eles concluíram que as dúvidas restantes eram sobre a necessidade da tela de espera e do \`loading\` inicial.
  - **\*\*Dúvidas Técnicas Sobre \`Pulling\` e Implementação do \`Inspection\`\*\***: David Alves Pereira reiterou a dúvida sobre o \`pulling\` estendido, dada a incerteza de quanto tempo o cliente pode levar para concluir a vistoria. Eles decidiram incluir uma conversa com o Aurélio sobre uma possível solução para evitar o \`pulling\` de longa duração. Em relação ao \`inspection\`, David Alves Pereira identificou a necessidade de um novo produto (Auto Equity) no serviço e discutiu a obtenção do ID do \`asset\` do veículo.
  - **\*\*Discussão sobre Criação de Steps no \`L Application\`\*\***: Lucas Souza e David Alves Pereira discutiram a criação de \`steps\` (etapas) no \`L Application\` para controlar o fluxo, lembrando que isso foi necessário em "dados adicionais" e não apenas a finalização de uma etapa. Eles debateram se a responsabilidade de criar o próximo step é do componente ou do orquestrador. A conclusão parcial foi que eles retornam a finalização e o orquestrador define a próxima etapa, mas a necessidade de criar um step em "dados adicionais" levanta a dúvida de novo.
  - **\*\*Requisitos de Implementação para o \`Inspection\` e Novos Produtos\*\***: Thiago Kido e David Alves Pereira listaram os requisitos para o \`inspection\`, que incluem a criação de um novo produto (Auto Equity) e a definição do comportamento na criação do cliente (\`customer\`). Eles precisam definir se o sistema aceitará os dados da requisição ou buscará em \`Personss\`, além de configurar as credenciais para o novo produto. David Alves Pereira sugeriu replicar o fluxo do \`auto refim\` para evitar a mistura de eventos e usar \`feature flags\`.
  - **Dúvidas a Serem Apresentadas aos Parceiros (Autovist e Planetum)**: Eles listaram as dúvidas cruciais para serem discutidas com os parceiros, como a possibilidade de clonar um produto existente, a criação e configuração de novas credenciais, a desabilitação do envio de SMS e a resposta do iframe sem depender de \`webhook\`. Lucas Souza afirmou que o compromisso de usar iframe foi dado por um contato comercial, e eles pretendem agendar a reunião e adiantar as dúvidas por e-mail.
  - **Visão Futura para o Portal de Operações**: Lucas Souza mencionou que o objetivo ideal é migrar o portal de operações para o sistema interno, centralizando a análise de fotos e eliminando a necessidade de usar os portais dos fornecedores. Ele explicou que a Autovist não envia as imagens facilmente, citando vários motivos técnicos que sugerem que a integração precisaria ser revisada. Eles decidiram que, para a primeira entrega, a implementação será "as is" (como está) e a melhoria da experiência do \*backoffice\* será feita posteriormente.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4SPQDICAPb7vSr3XkrC3DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis