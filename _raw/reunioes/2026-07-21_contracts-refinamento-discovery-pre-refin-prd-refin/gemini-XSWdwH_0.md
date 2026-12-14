# **ð Observações**  

 jul. 21, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)** 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin) ](https://calendar.google.com/calendar/event?eid=b2J2YjY1b3I4cWU5N3V0OGJkamQzOHFqNWtfMjAyNjA3MjFUMTcwMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

  
  

### **Resumo**

A equipe definiu a arquitetura de assinatura via orquestrador e rejeitou atalhos para evitar débitos técnicos.  
  
**Arquitetura de assinatura definida**  
O fluxo foi estabelecido com a interface solicitando a assinatura ao backend, utilizando a verificação de webhooks para garantir a conclusão segura do processo.  
  
**Priorização do orquestrador mantida**  
A abordagem estrutural via orquestrador foi escolhida para evoluir o serviço, priorizando a estabilidade do fluxo contratual em vez de soluções rápidas que criariam débitos técnicos.  
  
**Cronograma de entrega consolidado**  
O plano de desenvolvimento foi validado com data de entrega para o dia 14 de agosto, mantendo soluções alternativas apenas como contingência.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira, Renata Dias Batista\] Dividir tarefas 2.6 e 2.7: Realizar o desmembramento das tarefas 2.6 e 2.7 em eventos distintos para o fluxo de assinatura.
  - \[Natan Rodrigues De Oliveira, Renata Dias Batista\] Criar evento de assinatura: Implementar o evento signature completed para monitorar a finalização da assinatura pelo usuário.
  - \[Guilherme Malinski\] Priorizar Orquestrador: Solicitar apoio a Tati e Renan para a priorização de novos passos no orquestrador. Garantir que as alterações necessárias para a integração do contrato estejam no planejamento.
  - \[A equipe\] Desenvolver Fluxos: Prosseguir com o desenvolvimento das tarefas de contrato que não dependem do orquestrador. Implementar os eventos e integrações necessários para a assinatura enquanto aguarda o suporte da equipe de orquestração.
  - \[Guilherme Malinski\] Alinhar Tati: Falar com a Tati para garantir o suporte necessário na criação dos passos técnicos. Assegurar o apoio da equipe dela para evitar travas no desenvolvimento.
  - \[Guilherme Malinski\] Enviar Mapeamento: Enviar o mapeamento detalhado das tarefas solicitadas para viabilizar a execução da atividade pelo time de apoio. Realizar este envio até o inicio da manhã seguinte.
  - \[O grupo\] Atualizar Fluxo: Atualizar o desenho do fluxo e compartilhar com todos os envolvidos. Executar a revisão final para garantir o alinhamento completo entre as partes.

  
  

### **Detalhes**

  - **Bate-papo inicial e problemas técnicos no Google Meet**: Natan Rodrigues De Oliveira, Maicon Barbosa Fiuza, Renato Filippelli, Renata Dias Batista e Henrique Luiz Sousa discutem mudanças no som de notificação ao entrar no Google Meet após uma atualização de sistema. Natan Rodrigues De Oliveira compartilha detalhes sobre uma viagem recente para Campos do Jordão, mencionando atividades como trilhas e a experiência de assistir ao anime "Full Metal Alchemist: Brotherhood" na Netflix.
  - **Status da assinatura do termo de Júlia**: Guilherme Malinski informa que Júlia retornou de férias e foi orientada a assinar um termo necessário, com prazo de vencimento para o dia 12. Maicon Barbosa Fiuza confirma ter assinado o documento e Guilherme Malinski esclarece que o departamento jurídico será acionado para orientar Júlia sobre o processo de assinatura.
  - **Premissas para adaptação do orquestrador**: Renata Dias Batista inicia a pauta técnica sobre a adaptação do orquestrador e da aplicação LAAB para suportar "autoequity" e viabilizar a assinatura em tela. A pré-condição principal estabelecida é a criação de um contrato baseado na versão V3 da Clicksign, visto que versões anteriores não possuem a "provider key" necessária para a interface.
  - **Arquitetura de fluxo e orquestração**: O time discute o funcionamento do SQS (Simple Queue Service) e o gatilho de eventos no orquestrador. Natan Rodrigues De Oliveira e Renata Dias Batista explicam que o sistema consome eventos como "contract onboarding" de uma fila SQS e, a partir disso, o orquestrador gerencia os próximos passos do processo.
  - **Definição da Tela de Revisão do Contrato**: Renata Dias Batista detalha o fluxo da "tela de revisão", onde o usuário visualiza o resumo e confirma a solicitação. O grupo debate sobre a responsabilidade de marcar o status como "completed", com Renato Filippelli questionando se a ação deve partir do "widget" (front-end) ou do backend, visando a quebra da tarefa atual em três partes distintas.
  - **Responsabilidades entre Front-end e Back-end**: Renato Filippelli, Natan Rodrigues De Oliveira e Renata Dias Batista discutem a separação de responsabilidades. O consenso é que o "CJ Web" (atuando como interface e BFF) deve realizar a solicitação de assinatura ao backend, garantindo que o Widget não execute chamadas diretas que deveriam ser geridas pela aplicação de "autoequity".
  - **Mapeamento das etapas de assinatura**: O time revisa as etapas do contrato, distinguindo o "contract review" da "assinatura". Renato Filippelli sugere simplificar o fluxo, mantendo apenas as etapas essenciais de assinatura, enquanto Natan Rodrigues De Oliveira propõe quebrar o escopo de "contract signature customer" em dois momentos: a experiência do cliente na tela e a solicitação de assinatura via backend.
  - **Ajustes no fluxo de assinatura**: O grupo define que o passo de "contract signature customer" deve ser mantido para a experiência do usuário. Decidem que a etapa de revisão não precisa ser um evento separado se puder ser simplificada. Renata Dias Batista e Natan Rodrigues De Oliveira concordam em configurar os novos eventos necessários no orquestrador posteriormente.
  - **Integração com Clicksign e fluxo de eventos**: O time discute como os eventos de assinatura serão processados. Renato Filippelli questiona por que a solicitação de assinatura é delegada ao backend. Natan Rodrigues De Oliveira esclarece que cada Unidade de Negócio (BU) deve gerenciar seus próprios templates, tornando necessária a chamada via backend para solicitar a assinatura, evitando que o widget controle todo o processo.
  - **Webhooks e disparo de eventos**: Renata Dias Batista e Renato Filippelli alinham que o sistema reagirá a webhooks da Clicksign. Após a assinatura, o orquestrador receberá a confirmação e liberará o processo de pagamento. O grupo discute a necessidade de um evento de "signature completed" para sinalizar que o contrato foi assinado.
  - **Tratamento de erros e expiração**: Guilherme Malinski e Maicon Barbosa Fiuza debatem cenários de erro, como o vencimento de links de assinatura. Concluem que a interface da Clicksign já previne erros ao impedir que o cliente prossiga com links expirados, tornando desnecessária, neste momento, a implementação de telas complexas de erro.
  - **Etapas de assinatura e confirmação**: Renato Filippelli insiste na necessidade de um evento de "signature completed" para garantir a integridade do processo. O grupo decide que, após a finalização da experiência na tela, o sistema deve aguardar a confirmação para garantir que o contrato foi devidamente registrado antes de prosseguir.
  - **Emissão e desembolso**: Guilherme Malinski, Renata Dias Batista e Natan Rodrigues De Oliveira esclarecem o significado da etapa de "emissão" (issuance). O grupo define que a emissão do contrato ocorre após a assinatura. Discussões sobre falhas no desembolso (como chaves Pix incorretas) revelam que a plataforma BSP (Banking) gerencia essas correções sem criar novas solicitações de pagamento.
  - **Consistência da assinatura via Loop no Widget**: Renato Filippelli alerta para o risco de prosseguir sem a confirmação oficial da Clicksign. O time concorda que o componente widget deve possuir um mecanismo de verificação (loop) para consultar o SGM (Sistema Gerenciador de Movimentações) e confirmar o recebimento do webhook antes de finalizar a etapa de assinatura e exibir a tela de sucesso ao cliente.
  - **Experiência assíncrona do usuário**: Henrique Luiz Sousa, Renato Filippelli e Natan Rodrigues De Oliveira discutem a experiência do cliente durante o processamento. Decidem que, ao invés de manter uma tela de carregamento infinita, o sistema pode exibir uma mensagem de que o pagamento ocorrerá em instantes, enquanto o processamento da assinatura ocorre de forma assíncrona.
  - **Consenso final do fluxo**: O time estabelece que o fluxo final terá duas etapas paralelas: uma de assinatura do usuário na tela (finalizada pelo frontend) e uma de assinatura no backend (finalizada pelo webhook da Clicksign). O orquestrador aguardará a conclusão de ambos os eventos para seguir para a etapa de "issuance pending", garantindo que os fluxos sejam sequenciais e seguros.
  - **Visão Geral das Soluções**: Renato Filippelli e Renata Dias Batista discutiram as opções para implementar a assinatura de contratos em tela. A discussão centrou-se em uma abordagem ideal envolvendo o Orquestrador versus uma abordagem alternativa, a "Solução B", que evitaria alterações no Orquestrador e dependeria de lógica de front-end e interações diretas com o back-end.
  - **Detalhes e Riscos da Solução B**: Renata Dias Batista detalhou a Solução B, que utiliza interações de front-end, chamadas de "polling" e comunicação direta com o back-end para gerenciar assinaturas. Renato Filippelli levantou preocupações técnicas sobre esta abordagem, destacando que o back-end ficaria sem visibilidade dos passos do Orquestrador, o que poderia comprometer o processo de Auto Loans.
  - **Direção Estratégica para Evolução de Contratos**: Guilherme Malinski enfatizou que o objetivo da entrega não é apenas a assinatura em tela, mas evoluir o serviço de Contratos, separando-o do processo de desembolso para destravar evoluções futuras. O grupo concluiu que, embora a Solução B pudesse ser uma entrega rápida, ela deixaria um débito técnico indesejado, tornando a implementação correta via Orquestrador a prioridade.
  - **Engajamento com a Equipe de Orquestração**: Renato Filippelli e Guilherme Malinski concordaram em solicitar suporte de Tati e da equipe de Orquestração para criar os passos necessários no Orquestrador. O esforço estimado para essa colaboração é de três a cinco dias de dedicação de um integrante da equipe de Orquestração, o que permitiria uma implementação completa sem a necessidade de atalhos técnicos, apesar da complexidade inerente ao gerenciamento de versões e testes.
  - **Opções de Contingência**: O grupo decidiu manter as Soluções B e C como planos de contingência, caso o apoio do Orquestrador não seja viabilizado a tempo. Renato Filippelli observou que a Solução C, que envolveria a Plataforma de Aplicação Local (LAP), é menos viável, pois o back-end é reativo e depende da orquestração para funcionar corretamente.
  - **Cronograma e Plano de Desenvolvimento**: Natan Rodrigues De Oliveira revisou as estimativas de tempo, apontando que o plano original de sete dias úteis de desenvolvimento e três dias de validação resulta em uma data de entrega para 14 de agosto. Ficou decidido que a equipe iniciará imediatamente as tarefas comuns a todas as soluções enquanto aguarda a confirmação sobre o suporte da equipe de Orquestração.
  - **Alinhamento Final e Próximos Passos**: Guilherme Malinski comprometeu-se a alinhar com Tati, Renan e Ronaldo até a manhã seguinte para confirmar o apoio na criação dos passos do Orquestrador. O time manterá o mapeamento das tarefas necessário para que, uma vez aprovado o apoio, a equipe de Orquestração possa iniciar a atividade rapidamente.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=hq0-DK5ifyPBtqtRivTGDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis