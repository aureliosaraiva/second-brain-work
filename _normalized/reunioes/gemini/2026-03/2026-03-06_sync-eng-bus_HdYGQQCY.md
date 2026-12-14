---
title: Sync Eng BUs
date: 2026-03-06
datetime_madrid: "2026-03-06 21:03"
datetime_brt: "2026-03-06 17:03"
source: gemini-meet-notes
drive_id: 1pAwjDY0z7_mN-a5c2mzz-hiHBdLXSthAtqJHdYGQQCY
drive_url: "https://docs.google.com/document/d/1pAwjDY0z7_mN-a5c2mzz-hiHBdLXSthAtqJHdYGQQCY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Bel Reis, Eduardo Maçan, Henrique Luiz Sousa, Renan Santos, Ronaldo Dias, Thyago Ranzula Nemeth]
absent: [Aurelio Saraiva, Gabriel Mocelin, Jonattas Pedroso, Rafael Poltronieri Xavier Borges, Renato Zannon, Victor Benjamin]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-06_sync-eng-bus/gemini-HdYGQQCY.md
raw_id: reu-2026-03-06-sync-eng-bus
---

# Sync Eng BUs

## Resumo

Thyago Ranzula Nemeth iniciou a reunião atualizando sobre a organização de times e fluxos, e Eduardo Maçan mencionou a licença-maternidade de Tátia, sendo Lucas Esperanzini o novo *Business de Home*. Ronaldo Dias pediu desculpas pelo atraso devido a um alinhamento semanal dos *core components*, e Eduardo Maçan enfatizou a necessidade de um resumo desse alinhamento para o seu encontro com Ricardo sobre o *roadmap*.

Ronaldo Dias e Renan Santos relataram que o projeto está *on track*, com exceção da orquestração e arquitetura Auto, e Renan Santos detalhou que já estão desenhando o *workflow*, mas a parte de oferta e *front* é mais complexa, sendo que a equipe já trabalhará na reestruturação do *front* e *back*. Os participantes debateram a simplificação do processo de *Top-Up* para clientes existentes devido à análise de crédito mais fácil, com Eduardo Maçan e Ronaldo Dias concordando que a nova arquitetura pode priorizar o *Top-Up*, mas Renan Santos alertou sobre o baixo volume inicial de *Top-Up* na esteira nova e o desafio de clientes da esteira antiga.

Eduardo Maçan e Ronaldo Dias discutiram a necessidade de consultar o *Servicing* para contratos ativos e concordaram que o processo de *Top-Up* deve utilizar dados do contrato anterior como insumo antes de cair no *onboard* da *BU*, com a validade de documentos sendo uma política a ser tratada pelo Orquestrador, levando à discussão de componentes de experiência versus componentes validadores que alteram o estado da *Loan Application*.

Eduardo Maçan propôs o *download* assíncrono do SDK *web* da Serasa durante a espera do usuário para ganhar performance, levando à sugestão de Ronaldo Dias de um componente de espera comum e universal que pudesse ser parametrizável para diferentes serviços. Renan Santos, Henrique Luiz Sousa e Ronaldo Dias alertaram sobre o risco de o *download* ser interrompido em *Single Page Applications* (SPAs) quando componentes são desmontados.

Finalmente, Eduardo Maçan informou que está consolidando o *roadmap* de Renan Santos para o próximo *monthly review*, e Andre Da Silva Cardoso se comprometeu a verificar com Rodolfo e retornar a Ronaldo Dias sobre os casos legados de migração de *Person* relacionados a contratos com *Garantidor*.

## Detalhes

- **Organização Inicial dos Times e Fluxos**: Thyago Ranzula Nemeth comunicou que as coisas estão menos caóticas do que antes e que eles estão organizando os times, focando em questões de \*hits\*, fluxos e como a equipe irá lidar com o trabalho.
  - **Nova Liderança de Business Home**: Eduardo Maçan mencionou que Tátia está de licença-maternidade e Lucas Esperanzini assumiu o cargo de \*Business de Home\*. Thyago Ranzula Nemeth confirmou não ter tido contato direto com Lucas Esperanzini ainda, mas percebe que a área \*Home\* é um negócio grande.
  - **Alinhamento Semanal de Core Components**: Ronaldo Dias pediu desculpas pelo atraso devido a um alinhamento semanal com todos os \*core components\*, onde as equipes estavam se alinhando. Ele mencionou que as notas do alinhamento foram registradas.
  - **Avanço do Roadmap e Alinhamento com a Liderança**: Eduardo Maçan expressou a necessidade de receber um resumo do alinhamento para preparar o próprio encontro com Ricardo na terça-feira. Ele especificou que o Ricardo tem cobrado o andamento do \*roadmap\* e o \*status\* de cada item.
  - **Status Geral do Projeto e Componentes Críticos**: Ronaldo Dias relatou que o projeto está \*on track\* em tudo que foi perguntado, exceto orquestração e arquitetura Auto. Renan Santos confirmou que eles já estão desenhando o \*workflow\* e que a orquestração em si não é tão custosa, mas a parte de oferta e o \*front\* são mais complexos devido à necessidade de adaptar o \*Auto\* e trabalhar o \*loan\* em conjunto.
  - **Reestruturação e Fluxo de Autosserviço**: Renan Santos indicou que o time já vai começar a trabalhar em projetos de \*front\* e \*back\* olhando para a reestruturação e que já possuem um \*layout\*, mesmo que isso não entre na primeira entrega. Eduardo Maçan sugeriu que a reestruturação no fluxo de autosserviço tem uma grande probabilidade de sucesso para clientes que já possuem um contrato.
  - **Simplificação da Análise para Clientes Existentes**: Ronaldo Dias notou que o cliente que já conhece o produto simplifica muito o processo. Ele explicou que a análise de crédito é mais simplificada devido ao conhecimento prévio do perfil de pagamento e das características do produto por parte do cliente Top-Up.
  - **Impacto da Nova Arquitetura no Top-Up**: Eduardo Maçan levantou a hipótese de que a nova arquitetura e o orquestrador possam acabar fazendo mais \*Top-Up\* do que novas origens em um determinado momento, pois permitiria pular várias etapas do processo de \*onboarding\*. Renan Santos concordou em relação à conversão, mas acredita que o volume de \*leads\* externos ainda será maior.
  - **Desafio do Top-Up de Esteiras Antigas**: Renan Santos identificou que, como o \*Top-Up\* deve ser feito por alguém que entrou na esteira nova, haverá pouco volume inicialmente. Ele apontou o desafio futuro de como lidar com \*Top-Ups\* de clientes que vieram da esteira antiga, cujos dados só estão no \*Core\*.
  - **Necessidade de Servicing para Contratos Ativos**: Eduardo Maçan e Ronaldo Dias debateram se o \*Top-Up\* deveria passar pelo \*Core\* novamente, com Ronaldo Dias sugerindo que deveria consultar o \*Servicing\*. Ronaldo Dias esclareceu que o \*Servicing\* gerencia o portfólio e a fonte da verdade sobre contratos ativos, sendo necessário consultá-lo para obter o saldo devedor e outras características do contrato, o que é vital para a política de crédito.
  - **Integração de Top-Up no Onboard e Validade de Documentos**: Eduardo Maçan e Ronaldo Dias concordaram que os dados do contrato anterior poderiam ser insumo para a tela de oferta. Após a oferta, o processo cairia para o \*onboard\* da \*BU\*, onde a responsabilidade seria avaliar o que pode ser reaproveitado. A regra de validade de documentos (como uma vistoria de mais de um ano) deve ser uma política de produto, o que sugere que o Orquestrador deve lidar com ela.
  - **Componentes Sem Experiência e Reações do Orquestrador**: Renan Santos explicou que uma política que verifica a necessidade de comprovante de residência pode deixar de ser um \*blocker\* e se tornar uma tarefa separada no Orquestrador. Eduardo Maçan definiu que existem componentes de experiência (interação com o usuário) e componentes que interagem com o Orquestrador (validadores) que alteram o estado da \*Loan Application\* (LA), e o Orquestrador reage a essa mudança de estado para seguir para o próximo passo.
  - **Questão de Status: Skiped vs. Approved**: Foi discutido o status \*Skipped\* (pulado) \*versus Approved\* (aprovado) em relação à vistoria, pois, para o usuário, não precisar de vistoria é um tipo de aprovação. Renan Santos observou que, desde que o significado esteja claro na divisão de \*status\*, o nome é secundário.
  - **Aproveitamento de Tempo de Espera para Download Assíncrono**: Eduardo Maçan mencionou problemas com a SDK \*web\* da Serasa, que tem um download de 10 megabytes, e propôs que, durante um momento de espera do usuário, como preencher um formulário, um \*download\* assíncrono do Serasa pudesse ser disparado, aproveitando o \*prefetch\*. O objetivo seria que, quando o usuário chegasse ao componente de biometria, o download já estaria no \*cache\* local do navegador.
  - **Componente de Espera Comum e Universal**: Ronaldo Dias sugeriu a criação de um componente global e compartilhável de espera que fosse genérico o suficiente para injetar tarefas, o que poderia ajudar a ganhar performance em várias telas, mantendo a governança. Este componente poderia ser parametrizável para esperar o retorno de diferentes serviços, como \*multicálculo\* ou biometria, dependendo do contexto.
  - **Biometria e Diferença nos Fluxos de Produtos**: Thyago Ranzula Nemeth informou que a biometria de \*Rentals\* (Locações) é totalmente diferente do resto da Creditas porque o processo de biometria não é deles, mas do Serasa. O fluxo de \*Rentals\* é B2B, com o \*lead\* gerado pela imobiliária, e eles redirecionam para um link do Serasa para a biometria.
  - **Desafios Técnicos do Download Assíncrono em SPAs**: Renan Santos alertou que no \*front-end\*, quando um componente é desmontado e outro é montado (em SPAs), a \*thread\* (processo) some, e o download seria interrompido. Henrique Luiz Sousa e Ronaldo Dias destacaram que o problema é garantir que o download seja concluído.
  - **Funcionamento do Script em Memória (DOM)**: Renan Santos esclareceu que, uma vez que um \*script\* é baixado, ele fica guardado na memória do DOM (Document Object Model) e não é removido, mesmo que o HTML e o CSS sejam. Ele sugeriu que se o \*script\* for baixado antecipadamente, o componente seguinte não precisaria baixá-lo novamente, mas o Orquestrador do \*front\* precisaria ter essa lógica.
  - **Experiências de Espera e Sentido de Complexidade**: Os participantes discutiram que as telas de espera (como aquelas com \*carrosséis\* ou mensagens informativas) são uma tática de UX para dar a impressão de que algo elaborado está acontecendo, especialmente quando a análise de crédito é complexa e exige tempo, ou para reduzir o \*drop\* de usuários.
  - **Unificação de Telas de Loading**: Renan Santos argumentou que seria difícil unificar o componente de espera em um micro \*front-end\*, pois cada componente (biometria, documentoscopia, contrato, análise de crédito) tem sua própria tela de espera dentro de seu contexto e experiência. A unificação poderia dar mais trabalho do que deixar cada um seguir seu próprio padrão.
  - **Organização do Material para a Reunião Mensal**: Eduardo Maçan informou que está preparando o documento para o próximo \*monthly review\*. Ele planeja usar apenas uma apresentação, movendo o \*deck\* apresentado anteriormente para o final, para manter o histórico em um só lugar e evitar a geração excessiva de arquivos.
  - **Atualização do Roadmap e Histórico**: Eduardo Maçan solicitou que o \*roadmap\* do Renan Santos fosse incluído na apresentação, criando \*snapshots\* e movendo-os para anexos com data, mantendo o documento vivo para ser embutido na apresentação do \*Monthly Review\*. Renan Santos confirmou que editou o mesmo \*Gantt\* (gráfico de Gantt) que já estava lá, incluindo a integração com SP \*contX\* e ajustando etapas.
  - **Dúvida sobre Migração de Person e Garantidor**: Ronaldo Dias perguntou a Andre Da Silva Cardoso sobre um \*gap\* na migração de \*Person\* relacionado a contratos com um \*Garantidor\*. Andre Da Silva Cardoso esclareceu que a causa raiz dos problemas que geravam novos casos foi corrigida, mas ainda existe uma base legada de casos mais antigos que não foram totalmente corrigidos e precisam ser vistos manualmente.
  - **Acompanhamento de Casos Legados de Person**: Andre Da Silva Cardoso se comprometeu a obter mais informações com Rodolfo e retornar com uma resposta mais confirmada para Ronaldo Dias no \*one-on-one\* na segunda-feira. A preocupação de Ronaldo Dias era se o impacto do residual não resolvido era aceitável ou se exigiria mais esforço.

## Próximos passos

- Eduardo Maçan tentará fazer o máximo possível para direcionar o fluxo de topup/reestruturação para dentro da nova estrutura.
  - Andre Da Silva Cardoso irá obter informações sobre o status da correção dos problemas de migração de 'person' com garantidor com Rodolfo no daily e passar a resposta confirmada para Ronaldo Dias no one on one de segunda-feira.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Z8TLXPlC1-_NMfpPaR12DxISOAIIigIgABgFCA&detailid=standa
