# ð Observações  

 jun. 22, 2026

## Semanal Contracts, Trust \<\> Business Platform

convidado [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [Semanal Contracts, Trust \<\> Business Platform](https://calendar.google.com/calendar/event?eid=c2k3YWw3cWo0dTAzcmRsOXFkb3A3ZDlybTNfMjAyNjA2MjJUMjAwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Semanal Contracts, Trust \<\> Business Platform](https://docs.google.com/document/d/1vjn4Ammqo_GSGK3kyNcJ9NguYFHkMPb2MvnZ2V6IYH4/edit)

  
  

### Resumo

O encontro debateu ajustes na arquitetura e priorizou o backoffice para superar bloqueios operacionais no projeto.  
  
**Arquitetura e Fluxo Tecnico**  
A equipe decidiu centralizar o serviço de topup para permitir especializações. Foi definido que a validação de documentos pela Certa ocorrerá em paralelo sem bloquear a experiência do usuário.  
  
**Priorizacao do Backoffice**  
A prioridade máxima tornou-se o desenvolvimento do backoffice para decisões assistidas. Para viabilizar a entrega, a equipe pausou outras migrações e realocou recursos internos.  
  
**Gestao de Debitos e Comunicacao**  
Definiu-se que o pagamento de débitos veiculares será automatizado enquanto outros exigem intervenção manual. Ajustes nos templates do hub de comunicação foram solicitados para permitir a automação necessária.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Alinhar Arquitetura Topup: Conversar com Marcelo sobre a construcao do componente de Topup na nova arquitetura.
  - \[Guilherme Malinski\] Revisar Telas: Agendar reuniao com Henrique para validar o design das telas desenvolvidas.
  - \[Henrique Luiz Sousa\] Contextualizar Backoffice: Reunir com Gustavo e Quido para obter contexto sobre o funcionamento do backoffice de decisoes assistidas.
  - \[Tatiana Nogueira\] Apresentar Roadmap Q3: Compartilhar o planejamento de entregas do terceiro trimestre com os times de motores e fraude.
  - \[Guilherme Malinski\] Mapear Regras Driver: Definir junto ao time de risco todas as regras necessarias para o funcionamento do driver.
  - \[A equipe\] Priorizar Backoffice: Focar no desenvolvimento do backoffice iniciando pelo componente de residencia, seguido pelo de renda.
  - \[Tatiana Nogueira\] Solicitar Templates: Abrir conversa com Yasmin e Renan para ajustar o template de Call to Action na ferramenta.
  - \[Ronaldo Dias\] Ajustar Alocação: Alinhar com Renan a alocação de profissionais para suporte aos projetos de Trust.
  - \[Natan Rodrigues De Oliveira\] Verificar Banquinho: Consultar Igor do time de Banquinho para confirmar a implementação do recebimento de document ID.
  - \[Tatiana Nogueira\] Obter Nomes: Solicitar a Renan a lista dos nomes dos novos passos da Application para atualizar a régua de comunicação.
  - \[Natã\] Finalizar Componente: Colaborar com Renata para concluir o componente de assinatura após a liberação de outras atividades.

  
  

### Detalhes

  - **Arquitetura do Topup**: Tatiana Nogueira e Aurelio Saraiva discutiram a construção da nova arquitetura para a funcionalidade de "topup" (reabastecimento), expressando preocupação sobre a necessidade de uma solução agnóstica para diferentes unidades de negócio. Aurelio Saraiva explicou que, embora o objetivo final seja a unificação, o momento atual exige especializações (como para produtos de auto, casa ou consignado), pois a complexidade entre os produtos impede uma abstração total imediata. A decisão foi centralizar tudo no mesmo serviço para, posteriormente, mapear a cardinalidade e definir a estratégia de unificação, mantendo a criação de \*widgets\* separados.
  - **Status do Componente de Residência**: Guilherme Malinski informou que o componente de coleta de residência está pronto, com testes de \*staging\* sendo conduzidos por Vini. A validação é realizada pelo fornecedor Certa, que devolve o resultado para o \*driver\*. Embora o componente esteja pronto, o portal de operações não está, o que impacta a capacidade de gestão dos dados.
  - **Fluxo Técnico e Validação de Documentos**: Henrique Luiz Sousa e Guilherme Malinski detalharam que o cliente faz a ingestão do documento e uma API solicita a análise à Certa. O processo de validação pela Certa é assíncrono e leva aproximadamente 26 segundos. Ronaldo Dias pontuou que a experiência do usuário não deve ser bloqueada, permitindo que o cliente siga o fluxo enquanto a validação ocorre em paralelo.
  - **Necessidade de Validação Manual (Backoffice)**: Foi estabelecido que, para a primeira entrega, mesmo com automação, será necessária uma decisão assistida via portal de operações por, pelo menos, um mês. Guilherme Malinski e Aurelio Saraiva concordaram que a falta do \*backoffice\* pronto bloqueia a liberação do componente de residência, pois não haveria onde validar os documentos.
  - **Recursos para o Backoffice**: Henrique Luiz Sousa propôs redirecionar Luiz, que trabalha na migração de biometria e documentoscopia, para focar no \*backoffice\* de decisões assistidas, dada a criticidade desse item. Ronaldo Dias sugeriu consultar Gustavo Bertolino e Kido, que já possuem experiência com decisões assistidas em outros projetos, para acelerar o desenvolvimento.
  - **Bloqueio do Driver (Certa)**: Houve uma discussão sobre a falta de priorização do \*driver\* (conectado à Certa) para as regras de negócio. Aurelio Saraiva criticou a demora em solicitar essa peça fundamental, tratando-a como uma falha de proatividade. Guilherme Malinski explicou que o pedido foi feito em 12 de maio, mas houve desencontro na comunicação e execução, e comprometeu-se a acompanhar a priorização, com estimativa de entrega de 10 dias úteis.
  - **Lições Aprendidas sobre Processos**: A equipe reconheceu falhas na comunicação com as áreas de risco e fraude. Tatiana Nogueira, Henrique Luiz Sousa e Ronaldo Dias concordaram em incluir a gestão de dependências externas (como \*drivers\*) nas lições aprendidas, sugerindo maior transparência e cobrança nas reuniões semanais de planejamento.
  - **Estratégia para o Componente de Renda**: Guilherme Malinski detalhou que Gustavo está trabalhando na \*spike\* (investigação técnica) do componente de renda, priorizando o perfil CLT para permitir liberações graduais assim que as regras e o \*driver\* estiverem prontos.
  - **Reorganização do Time de Desenvolvimento**: Para otimizar a entrega, a equipe decidiu pausar a migração de biometria e documentoscopia e focar no \*backoffice\* de decisões assistidas. Thiago apoiará na criação das telas de renda, enquanto Luiz foca nas decisões assistidas, com a possibilidade de integrar mais pessoas para acelerar o processo.
  - **Prazos e Escopo**: Henrique Luiz Sousa reafirmou a meta de encerrar o desenvolvimento da renda e residência nesta semana, embora o \*backoffice\* possa levar mais tempo. Tatiana Nogueira sugeriu revisitar o escopo caso seja necessário simplificar para cumprir os prazos.
  - **Histórico do Discovery**: Guilherme Malinski mencionou que o processo de descoberta (\*discovery\*) demorou devido às frequentes mudanças e ajustes solicitados pelo time de crédito e testes de usabilidade, o que contribuiu para o cenário atual de atraso. Aurelio Saraiva reforçou a necessidade de fechar definições com mais rapidez para evitar que o trabalho se arraste por semanas.
  - **Status da Cédula de Crédito Bancário (CCB)**: Guilherme Malinski confirmou que a parte de contratação de CCB está pronta, restando apenas uma implementação pequena relacionada à consulta de débitos na aplicação (LAP), que o time de contratos assumirá.
  - **Gestão de Débitos e Pagamentos**: Tatiana Nogueira e Aurelio Saraiva discutiram a necessidade de distinguir três tipos de débitos: veiculares, financiamento externo (terceiros) e IQ (interno). O pagamento dos débitos veiculares será automatizado, enquanto os outros exigem processos específicos. Ficou definido que a estrutura de "banquinho" é responsável pelo pagamento manual, recebendo os dados via contratos.
  - **Migração Técnica de Contratos**: Guilherme Malinski mencionou a necessidade de migrar a API de contratos da versão 1.9 para a 3.0 para permitir a assinatura em tela, um ganho de experiência, mas que não é um bloqueador imediato para os novos perfis.
  - **Alinhamento com o Banquinho**: Natan Rodrigues De Oliveira confirmou que o fluxo de pagamento para débitos e IQs deve ser alimentado por contratos via LAP, mas ressaltou a necessidade de confirmar se o time do "banquinho" está preparado para receber os novos campos de dados, sugerindo uma verificação com Igor.
  - **Hub de Comunicação e Template**: Tatiana Nogueira apontou problemas com o \*call to action\* (chamada para ação) do "hub" de comunicação que não aceita variáveis. Ronaldo Dias orientou que a equipe (Yasmin) deve gerar novos templates para permitir essa automação.
  - **Ajustes na Política de Decisão**: Henrique Luiz Sousa sinalizou que o time de risco não conseguirá realizar alterações na política de \*decisioning\* agora, sendo necessário que um desenvolvedor da equipe de \*trust\* realize os ajustes necessários (chamados de \*ners\*) no consumo dos eventos.
  - **Encaminhamento Final**: A equipe reforçou o compromisso de manter o foco no \*backoffice\* como principal prioridade, com acompanhamento próximo nas reuniões diárias para desbloquear qualquer impedimento imediato e garantir a entrega, mantendo um tom de otimismo em relação à superação dos obstáculos atuais.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AeDrrkm0C7rYDKw9r76ZDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis