# **ð Observações**  

 jul. 28, 2026

## **\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin)** 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] - Refinamento (Discovery, Pre-refin, PRD, refin) ](https://calendar.google.com/calendar/event?eid=b2J2YjY1b3I4cWU5N3V0OGJkamQzOHFqNWtfMjAyNjA3MjhUMTcwMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

  
  

### **Resumo**

Revisão do épico de consignado priorizando assinaturas em tela com implementação de testes A/B via flags.  
  
**Escopo do projeto consignado**  
O escopo foi reduzido para priorizar a experiência de assinatura em tela sem grandes alterações estruturais. A expectativa é aumentar a originação em 133 mil.  
  
**Arquitetura e testes A/B**  
Implementação de flags no backend garantirá retrocompatibilidade e segurança. Decidiu-se realizar testes A/B com 5% a 10% do tráfego para validar a funcionalidade.  
  
**Monitoramento do fluxo**  
A equipe manterá o rastreamento do funil de conversão e utilizará logs do Datadog para monitoramento técnico. A visibilidade do processo será garantida sem necessidade de novas ferramentas.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Solicitar acesso: Solicitar acesso ao projeto de benefícios para viabilizar a configuração do FlagSmith no fluxo de consignado.
  - \[Natan Rodrigues De Oliveira\] Configurar FlagSmith: Configurar o FlagSmith no projeto de benefícios para permitir testes AB e controle de rollout da nova tela de assinatura.
  - \[Henrique Luiz Sousa\] Aprovar acesso: Aprovar a solicitação de acesso de Natan Rodrigues De Oliveira ao projeto de benefícios.
  - \[Natan Rodrigues De Oliveira\] Avaliar funil: Avaliar a necessidade de atualização dos eventos no funil de dados devido à introdução da nova rota de assinatura em tela.
  - \[Natan Rodrigues De Oliveira\] Confirmar originação: Confirmar com Malu a expectativa de aumento de 133 mil na originação após a implementação da assinatura em tela.

  
  

### **Detalhes**

  - **Escopo e Objetivos do Épico de Consignado**: Natan Rodrigues De Oliveira apresentou o épico focado na adaptação do consignado ao novo fluxo de contratos, informando que o escopo foi reduzido para priorizar a experiência de assinatura em tela sem realizar grandes alterações na estrutura existente. Essa estratégia visa evitar interações complexas com a Platform EDI e possui a expectativa de aumentar a originação em 133K, permitindo que a Creditas garanta a margem salarial junto ao banco mais rapidamente após a confirmação da proposta pelo cliente.
  - **Arquitetura Técnica e Retrocompatibilidade**: A arquitetura atual, composta por um aplicativo (Lead Form), um BFF (Node.js) e o backend de contratos, será mantida. Para gerenciar o novo fluxo, Natan Rodrigues De Oliveira planeja implementar uma flag no aplicativo para condicionar o redirecionamento entre o componente atual e o novo widget, garantindo retrocompatibilidade e evitando a necessidade de revertes extensivos em caso de problemas, preservando assim a experiência do usuário devido à alta volumetria de contratos.
  - **Estratégia de Teste A/B**: Renato Filippelli sugeriu a implementação de uma estratégia de teste A/B para o rollout. Embora o projeto de benefícios não utilize o Flagsmith no frontend, a equipe discutiu que essa ferramenta é o padrão na Creditas para realizar o rollout de porcentagem de tráfego, sendo considerada uma prática recomendada para validar a resiliência da solução antes da implementação total.
  - **Viabilização do Teste A/B e Acesso ao Projeto**: Henrique Luiz Sousa e Renato Filippelli confirmaram que a realização de testes A/B é viável, sugerindo um desvio inicial de 5% a 10% do tráfego para validar a funcionalidade com segurança. Caso não seja possível integrar o Flagsmith no frontend ou no BFF de benefícios, a equipe considerou a possibilidade de configurar a lógica de redirecionamento diretamente no backend. Natan Rodrigues De Oliveira confirmou que irá solicitar o acesso necessário ao projeto de benefícios para dar continuidade a essa implementação.
  - **Detalhamento do Fluxo e Rotas**: Natan Rodrigues De Oliveira esclareceu que o "App" mencionado refere-se ao formulário de leads de benefícios. Com a utilização de flags via BFF, o sistema direcionará o usuário para a tela de revisão de assinatura e, subsequentemente, para a assinatura em tela, o que exigirá a implementação de duas chamadas distintas via rotas para acomodar a nova experiência.
  - **Monitoramento e Métricas do Funil**: Henrique Luiz Sousa destacou a importância de garantir que a adição da nova tela de assinatura não interrompa o rastreamento do funil de conversão de dados do projeto de benefícios. Natan Rodrigues De Oliveira ficou responsável por avaliar se os eventos atuais são suficientes e, quanto ao monitoramento técnico, a equipe utilizará os spans e logs do Datadog, visto que o RUM (monitoramento de usuário real) não está sendo utilizado no momento, o que é suficiente para garantir a visibilidade do processo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rKAvRJ7UwDV4JA2bw40zDxIUOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis