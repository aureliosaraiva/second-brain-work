# **ð Observações**  

 jul. 8, 2026

## **Repasse processos Natan**

convidado [Renata Dias Batista](mailto:renata.batista@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Repasse processos Natan](https://calendar.google.com/calendar/event?eid=MXA5bnJ2NWJ1ZjFiMWRlOWQ2cWd1dmdpMjcgcmVuYXRhLmJhdGlzdGFAY3JlZGl0YXMuY29t)

Registros da reunião [Gravação](https://drive.google.com/file/d/18ESqPCzBv3H35kc1-EGjm0Zv9ieWFRpi/view?usp=drive_web) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/19v9Roxmcjjq8NV7RVYXXarTzfVu0JyJ4H9A75e7yltE/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião detalhou o novo fluxo de estados contratuais com a estratégia de rollout para CCB Mãe.  
  
**Fluxo de estados contratuais**  
A implementação da flag de pagamento intencional separa a gestão de assinaturas do desembolso financeiro. A transição para o estado issued agora utiliza débitos atualizados e comunicações independentes entre sistemas.  
  
**Arquitetura e implementação técnica**  
A lógica de ativação contratual via fila SQS foi otimizada para simplificar o recálculo de parcelas. A CCB Mãe permite a abstração de múltiplas garantias sob um contrato principal, mantendo fluxos padronizados.  
  
**Rollout da CCB Mãe**  
A estratégia define testes iniciais com 20 leads para garantir a estabilidade do vínculo contratual. O monitoramento de contratos no limbo continuará via análise individual de logs até o rollout definitivo.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Agendar Reunião CCB Mãe: Agendar reunião com o PAIS após o dia 20 para discutir a visão de negócios da CCB Mãe.
  - \[O grupo\] Monitorar Rollout CCB Mãe: Realizar um War Room na segunda-feira pela manhã para monitorar o rollout da CCB Mãe e identificar possíveis contratos no limbo.
  - \[Renata Dias Batista, Maicon Barbosa Fiuza\] Validar Acesso BSP: Verificar se o acesso ao BSP originate payments está ativo e atualizado na plataforma.
  - \[Natan Rodrigues De Oliveira\] Publicar resumo: Publicar o resumo dos testes integrados e as responsabilidades de cada frente no canal de desenvolvimento. Adicionar as mencoes aos envolvidos para facilitar o acompanhamento da equipe.

  
  

### **Detalhes**

  - **Gestão do estado de assinatura e flag de pagamento intencional**: Natan Rodrigues De Oliveira detalhou o fluxo de processamento de contratos após a assinatura, explicando que a alteração entre os estados "signed" e "issued" agora aparta a gestão de assinatura da solicitação de pagamento. Foi implementada uma flag de \`intentional\_payment\`, seguindo o padrão \`is\_enable\_for\_product\`, que permite segregar as esteiras de "auto equity" (antiga e nova) e facilita a independência entre a gestão de documentos e a solicitação de pagamentos.
  - **Transição para o estado "issued" e atualização de débitos**: Natan Rodrigues De Oliveira explicou o fluxo de transição para o estado "issued", que inclui o "refresh" dos débitos da LAP para garantir que o contrato utilize os dados mais atualizados após a assinatura. Este processo envolve um serviço dedicado e um "enforce" para assegurar que a versão mais recente dos débitos seja capturada, seguida pela comunicação com a Sociedade de Crédito Direto (SCD).
  - **Arquitetura de comunicação entre sistemas**: Natan Rodrigues De Oliveira descreveu a separação lógica entre as caixas de contratos, banco ("banquinho"), pagamentos bancários e a Sociedade de Crédito Direto. O fluxo envolve o envio dos documentos assinados do envelope para a plataforma de documentos e a comunicação com o "banquinho" para a criação da aplicação, mantendo a independência entre a formalização da assinatura e a solicitação de desembolso.
  - **Status de aplicações e monitoramento de formalização**: Natan Rodrigues De Oliveira apresentou os status das aplicações, como "under review" (análise de crédito) e "awaiting signature". Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira discutiram como identificar contratos na mesa de formalização e a necessidade de validar o status da aplicação para verificar se o pagamento foi solicitado, distinguindo entre a aprovação de crédito e a revisão da formalização (time da Fernanda, Titol e Isa).
  - **Identificação de contratos e análise de débitos veiculares**: Natan Rodrigues De Oliveira demonstrou como utilizar queries para encontrar contratos e verificar o status de formalização. Foi discutido o cenário de débitos veiculares pendentes, onde uma tarja indicando "débitos API" aparece, e a necessidade de confirmar o pagamento desses débitos para prosseguir com o desembolso.
  - **Processamento de pagamentos em ambiente de staging**: Natan Rodrigues De Oliveira realizou uma demonstração de como atualizar o valor das dívidas para zero no ambiente de staging para fins de teste, e como executar pagamentos manuais utilizando IDs da tabela de pagamentos. Foram mencionados os status \`greyzone\` e \`on\_going\`, essenciais para quando um pagamento precisa ser realizado manualmente.
  - **Ativação de contratos via fila SQS**: Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza discutiram a comunicação após o pagamento, onde o "banquinho" envia uma mensagem via SQS para o serviço de ativação. O fluxo de ativação, realizado pela classe \`activate\_contract\`, inclui o recalculo do plano de parcelas e ajuste do IOF. Foi mencionado que Marcelo, do time de risco bancário, criou um novo endpoint para simplificar esse processo, evitando a necessidade do modo legado anterior.
  - **Máquina de estados e fluxo de onboarding**: Natan Rodrigues De Oliveira revisou o método \`determine\_next\_state\` na máquina de estados, que finaliza com o estado de "onboard". Foi reforçado que a flag \`intentional\_payment\` será aplicada a todos os produtos no futuro para garantir a padronização do fluxo de solicitação de pagamento.
  - **Estratégia de rollout da CCB Mãe**: Guilherme Malinski propôs uma estratégia para o rollout da "CCB Mãe" para todos os usuários, sugerindo testar 10 a 20 leads na segunda-feira pela manhã, verificando o vínculo entre a "CCB mãe" e a "CCB filha" para garantir que não haja represamento de pagamentos, com o objetivo de realizar o rollout definitivo até terça ou quarta-feira.
  - **Contexto de negócio e visão futura da CCB Mãe**: Natan Rodrigues De Oliveira esclareceu que a "CCB Mãe" permite a abstração de garantias, possibilitando a operação de múltiplos contratos sob uma única garantia, ganhando flexibilidade. Natan informou que, embora o rollout prossiga, há a necessidade de uma reunião mais profunda sobre a visão de negócio da "CCB Mãe" com Gabi e Pais, prevista para após o dia 20 de julho.
  - **Implementação técnica da CCB Mãe**: Natan Rodrigues De Oliveira detalhou que a implementação ocorre no router \`root\_contract\_generation\_use\_case\`, validando a elegibilidade via flag controlada pelo Flagsmith. A lógica difere na criação da "CCB mãe" e no vínculo da garantia e proponente, enquanto o restante do fluxo de estados e pagamentos permanece inalterado.
  - **Monitoramento e identificação de erros ("limbo")**: O time discutiu a dificuldade de identificar contratos presos no "limbo" (processados no SGM mas não internamente). Guilherme Malinski sugeriu a criação de uma sala de guerra ("war room") para acompanhamento conjunto na segunda-feira. Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza concordaram que, por enquanto, o acompanhamento depende da análise de logs e da verificação individual de cada caso (contrato a contrato) através da LAP.
  - **Trabalho das frentes de reestruturação e auto equity**: Natan Rodrigues De Oliveira atualizou sobre o progresso das frentes de trabalho. Felipe e Carol estão testando o fluxo de "CCB Mãe" na reestruturação (ER) através do caso de uso \`credit\_certificate\_use\_case\`. André Neri está trabalhando sozinho na esteira antiga de "auto equity", tratando débitos e garantidores, com suporte na resolução de um erro no Payload enviado ao "banquinho", já endereçado por Zagueto.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wUs-WaT7iLsjZy6rqhp6DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis