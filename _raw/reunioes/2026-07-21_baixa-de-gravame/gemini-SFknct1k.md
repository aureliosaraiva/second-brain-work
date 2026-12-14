# **ð Observações**  

 jul. 21, 2026

## **Baixa de gravame**

convidado [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com)

Anexos [Baixa de gravame](https://calendar.google.com/calendar/event?eid=NzdsY2k1OGthMTJ0Y2lubjM4MTlhMTFqYWMgZ2FicmllbGEubWFycXVlczFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?usp=drive_web&tab=t.2ruaxva3a8rm) 

  
  

### **Resumo**

A equipe debateu riscos operacionais das garantias de crédito e definiu uma abordagem de duas fases.  
  
**Riscos e soluções paliativas**  
A baixa automática de garantias em Cédulas de Crédito Bancário mãe gera riscos operacionais. Decidiu-se implementar uma trava imediata no Banco de Serviços e Produtos.  
  
**Arquitetura e estratégia estrutural**  
O grupo discutiu a necessidade de centralizar regras de elegibilidade fora do sistema de Banking. Uma solução definitiva focada no conceito de garantia independente será desenvolvida.  
  
**Rollout e plano contingencial**  
O plano de retomar o lançamento de cartões de crédito inclui testes limitados a 50 unidades. A proposta consolidada será apresentada no comitê de quarta-feira.

  
  

### **Próximas etapas**

  - \[The group\] Ajustar regra de baixa: Implementar uma regra no serviço intermediador da BSP que impeça a baixa do Gravame caso o cliente possua uma CCB mãe vigente.
  - \[Gabriela Marques\] Reunir com Ana Lu: Agendar uma reunião com Ana Lu para discutir a estratégia e a alocação de responsabilidades para o desenvolvimento da solução de desalienação.
  - \[Gabriela Marques, Raquel, Eloa\] Fluxo de formalização: Definir os tempos e movimentos para a criação de um ticket no CX que permita a formalização realizar a baixa do Gravame de forma controlada.
  - \[Anderson Goncalves Alves\] Repriorizar desenvolvimento: Pausar o desenvolvimento de ajustes da API de identificação de cliente ativo pelo André para priorizar o trabalho na solução de desalienação.
  - \[Gabriela Marques\] Alinhar volume cartoes: Discutir com Mazuk a proposta de liberar 50 cartoes para testes, alinhando os riscos identificados no processo de baixa de gravame. Definir se o volume de cartoes permite estressar os cenarios necessarios sem comprometer a operacao.
  - \[Gabriela Marques\] Validar riscos operacao: Conversar com Raquel, Romulo, Lucas e Abel para validar a assuncao dos riscos relacionados a desalienacao de garantias em operacoes recentes. Garantir que os responsaveis estejam cientes e acordados com o risco paliativo assumido.
  - \[Manoel Jose De Freitas Neto, Eduardo Costa, Anderson Goncalves Alves\] Estudar cenarios tecnicos: Avaliar e desenhar os cenarios tecnicos para a baixa de gravame, considerando tanto a solucao de curtissimo prazo no componente intermediario da BSP quanto a solucao estruturante. Preparar os pros e contras de cada abordagem para discussao.
  - \[O grupo\] Reunir sobre desalienacao: Participar da reuniao agendada para quinta-feira as 17 horas para revisar os cenarios desenhados e preparar o material estruturado para o comite de cartao de credito. Definir o plano de acao final para a desalienacao.

  
  

### **Detalhes**

  - **Contexto e o Problema da CCB Mãe**: Gabriela Marques apresentou a nova estrutura de "CCB mãe", onde as operações de crédito (CCBs filhotes) estão atreladas a uma CCB principal ([00:03:54](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.11bue3xgea1n)). O problema identificado é que o sistema atual (Loa) dispara automaticamente a baixa do Gravame (alienação do veículo) ao quitar as CCBs filhotes, ignorando se a CCB mãe ainda está vigente ou se o cliente possui outras pendências, como faturas de cartão de crédito em aberto ([00:06:03](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.6lnse1v9jkvm)).
  - **Riscos Operacionais Associados**: A estrutura atual de baixa automática gera dois riscos principais: a perda da garantia (Gravame) enquanto a CCB mãe ainda está ativa, o que deixaria a Creditas exposta em casos de novos empréstimos, e a possibilidade de o cliente quitar as CCBs filhotes mas manter dívidas no cartão de crédito, resultando em uma CCB mãe sem a garantia atrelada ([00:07:42](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.w4en463p6r3r)) ([00:12:08](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.n87uzk2et54t)).
  - **Requisitos do Negócio para a Manutenção do Gravame**: O objetivo de negócio é manter o Gravame na Creditas enquanto a CCB mãe estiver vigente, pois o cliente já pagou pela garantia e esta pode ser reutilizada para novas operações de crédito ([00:09:04](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.ggu5l74jrl73)). No entanto, é necessário permitir que o cliente solicite a baixa da garantia por meio de canais de autoatendimento ou telefone, caso deseje vender o veículo ([00:10:46](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.kkra509uug5d)).
  - **Discussão sobre a Solução Paliativa no BSP**: Eduardo Costa e Manoel Jose De Freitas Neto explicaram que o componente intermediário do BSP (Banco de Serviços e Produtos) é responsável por decidir sobre a baixa do Gravame com base nas notificações do Loa ([00:17:58](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.gpdsnixyyz8n)) ([00:20:24](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.1b78tfwtwcd4)). A solução paliativa imediata consiste em atualizar este componente para incluir uma regra que verifique se existe uma CCB mãe vigente, impedindo a baixa automática do Gravame nesses casos ([00:17:58](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.gpdsnixyyz8n)) ([00:25:43](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.3dbd4wythkkc)).
  - **Fluxo de Atendimento e Formalização**: Tatiana Nogueira e Gabriela Marques discutiram como será o processo de baixa manual. Quando um cliente entrar em contato via CX (Customer Experience) solicitando a desalienação, o CX deverá acionar o time de formalização, que precisará ter visibilidade se o cliente é elegível ou não à baixa, considerando CCB mãe, CCB filha e cartão de crédito ([00:15:16](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.3dr3iupbuvsl)) ([00:23:43](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.2s11epw4his)).
  - **Alocação de Recursos**: Anderson Goncalves Alves confirmou que, para viabilizar a correção, será necessário despriorizar outras demandas dos desenvolvedores, como Igor e André, para que foquem na implementação da lógica no componente intermediário do BSP ([00:27:14](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.41gpuke7mmvk)).
  - **Arquitetura para Solução Definitiva**: Houve um debate sobre a necessidade de uma solução sistêmica robusta, em vez de sobrecarregar o sistema de Banking com regras de negócio ([00:30:04](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.z6zqsofdw5hc)). Miriam Komatsu e Gabriela Marques enfatizaram que deve existir um componente ou serviço centralizado para validar as regras de elegibilidade (crédito, CCBs, cartões), evitando que o Banking se torne um repositório de regras complexas que não pertencem ao seu domínio ([00:33:25](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.59ln62x9kvzo)) ([00:37:42](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.80yqfne0irfq)).
  - **Decisão sobre a Estratégia de Risco**: A equipe concordou em adotar uma abordagem de duas fases: primeiro, a implementação da regra paliativa no BSP para bloquear baixas automáticas de clientes com CCB mãe e, simultaneamente, trabalhar na solução definitiva que orquestra as regras de elegibilidade ([00:40:12](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.81y9b31m4me4)) ([00:43:16](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.fnpzxsdbkaz0)). O grupo reconheceu que essa abordagem paliativa traz um risco operacional, pois o time de formalização terá que realizar verificações manuais sem um sistema automatizado completo neste intervalo ([00:47:37](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.bq4wpca2z1l2)) ([00:51:57](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.3osx1si24hm6)).
  - **Alinhamento e Próximos Passos**: Gabriela Marques reforçou a necessidade de validar o plano com Ana Lucia (Nalu) para garantir que a estratégia de desenvolvimento esteja correta, dado que a estrutura de CCB mãe é fundamental para a expansão dos produtos ([00:41:48](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.f52c8zw1z80q)) ([00:49:00](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.wzvs93uxsn83)).
  - **Contexto Técnico sobre Entidades de Colateral**: Ana Lucia, Manoel Jose De Freitas Neto e Anderson Goncalves Alves discutiram tecnicamente a histórico de como os eventos de Gravame são ouvidos pelos sistemas e a existência de uma entidade de colateral, buscando entender se o histórico de dados existentes pode auxiliar na identificação centralizada dos ativos para a nova solução de validação ([00:55:05](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.ppyy8qyqc3ji)).
  - **Análise da Consulta de Gravame e Estrutura de Colaterais**: Ana Lucia sugeriu a utilização de um endpoint no sistema de colaterais, criado por Mateus, para verificar se um veículo possui alienação, questionando se o controle baseado apenas na Cédula de Crédito Bancário (CCB) mãe é a abordagem mais adequada ([00:59:58](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.q60s4eytfna7)). Eduardo Costa mencionou que o componente de colaterais requer conhecimento sobre contratos e produtos financeiros, e ressaltou que a estrutura atual do componente é complexa e problemática ([01:01:21](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.wc37wegkx5yz)). Gabriela Marques e Ana Lucia debateram se a baixa do gravame deveria ocorrer automaticamente com base na validade da CCB mãe ou através de uma gestão baseada no conceito da garantia (colateral), reconhecendo que a CCB mãe pode sofrer edições ou aditivos, o que complicaria o controle de prazos ([01:03:13](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.w0aj9sbjygcw)).
  - **Urgência no Rollout de Cartão de Crédito e Incidentes Anteriores**: Gabriela Marques expressou preocupação com o rollout de cartões, que está estagnado devido a problemas na emissão da CCB e, agora, com questões de desalienação ([01:06:48](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.tjays09hhxzz)). Manoel Jose De Freitas Neto questionou um caso de desalienação prematura de um cliente, e Anderson Goncalves Alves esclareceu que o problema ocorreu porque um processo automatizado realizou a baixa da garantia para um cliente que tinha o cartão aprovado, mas não ativado, o que não deveria ter acontecido ([01:08:07](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.779yavhi7rvy)).
  - **Desafios Estruturais e Responsabilidade de Componentes**: Ana Lucia argumentou que gerir a garantia como um conceito independente seria mais robusto do que depender de contratos, dado que uma garantia pode assegurar múltiplos produtos. Eduardo Costa manifestou receio em implementar soluções estruturais no componente de colaterais devido à falta de clareza sobre quem é o dono do componente e à complexidade de infraestrutura atual, questionando se é viável investir tempo em uma solução definitiva ou se devem focar em um ajuste no componente intermediário da Banking Service Platform ([01:10:40](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.778ok8hn2em)).
  - **Riscos de Manutenção em Soluções Emergenciais**: Miriam Komatsu alertou sobre o risco de inserir soluções temporárias no contexto de banking que carecem de uma equipe de manutenção clara, comparando com problemas passados onde a equipe teve de corrigir erros de aplicações que não eram de sua responsabilidade ([01:13:41](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.s0yp9e6h8rn8)). Manoel Jose De Freitas Neto e Ana Lucia discutiram o histórico do componente de colaterais, identificando que, embora houvesse um acordo para que a gestão passasse da equipe de collections para a equipe de empréstimos, o serviço permaneceu sem dono e sem evolução por muito tempo ([01:16:37](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.p8c3upj2r0fr)).
  - **Estratégia de Curto e Longo Prazo**: Manoel Jose De Freitas Neto sugeriu, como solução de curtíssimo prazo, ajustar o componente da Banking Service Platform para que verifique a existência de cartões de crédito ativos antes de processar a baixa da garantia ([01:17:44](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.4vwfg6y9klp5)). Gabriela Marques enfatizou a necessidade de desenhar dois caminhos: uma solução rápida e uma definitiva, ressaltando que é necessário alinhar esses cenários com os stakeholders, incluindo Sérgio, Babel e Lucas ([01:19:23](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.9mgtc08n16e9)).
  - **Cronograma para o Comitê de Cartão de Crédito**: Gabriela Marques propôs que o time prepare uma solução estruturada para apresentar no comitê de cartão de crédito agendado para quarta-feira, dia 29 ([01:21:05](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.dcanqi6ninnu)). Eduardo Costa e os demais participantes concordaram em definir uma proposta inicial até sexta-feira, com reuniões na quinta-feira para garantir o alinhamento necessário antes da apresentação ([01:22:41](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.60nrd7c3gqsq)).
  - **Plano para Rollout de Cartões e Testes**: Anderson Goncalves Alves e Ana Lucia debateram a possibilidade de retomar o rollout de cartões de forma controlada para obter volume de testes, sugerindo um limite de 50 cartões ([01:22:41](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.60nrd7c3gqsq)). Gabriela Marques comprometeu-se a discutir esse plano de contingência com Mazuk e a coordenar uma reunião com Rômulo, Vbel e a equipe de formalização para avaliar os riscos de eventuais exceções onde o gravame poderia ser baixado com fatura em aberto, buscando equilibrar a necessidade de testes com o gerenciamento de riscos ([01:27:35](https://docs.google.com/document/d/13yWro6OLKRigd7f4-3PY6Qxswc5xzl1Go2jSFknct1k/edit?ouid=108913238464406425154#heading=h.ultwnesxjabc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nzGVdr9fc8MvBJgST6XoDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 21, 2026

## **Baixa de gravame - Transcrição**

### **00:00:43**

  

**Manoel Jose De Freitas Neto:** Oi, Gabi.

**Gabriela Marques:** Tudo bem, Manu?

**Manoel Jose De Freitas Neto:** Tô bem demais. Você e

**Gabriela Marques:** Também tudo joia.

**Manoel Jose De Freitas Neto:** aí?

**Elisa Basbaum De Souza Vieira:** Tem nossa, faz tempo que eu não te vejo,

**Gabriela Marques:** Lisa

**Elisa Basbaum De Souza Vieira:** Gabi. Verdade. Sempre agora não tem mais.

**Gabriela Marques:** todo dia para uma ausência terrível.

**Elisa Basbaum De Souza Vieira:** Tem um lado bom também, né? Que significa que não tem problema com a gente. Então tá.

**Gabriela Marques:** Por isso que você tá aqui hoje, porque é problema para

**Elisa Basbaum De Souza Vieira:** Ah, então aí eu trouxe o Manô comigo para trazer parte

**Gabriela Marques:** resolver.

**Elisa Basbaum De Souza Vieira:** dele.

**Gabriela Marques:** Você tá no grupo, não tá? Que eu abri lá no Slack. Eu coloquei você, eu acho.

**Elisa Basbaum De Souza Vieira:** Eu tô, mano, não sei. Deixa eu

**Gabriela Marques:** É, não, Manu,

**Elisa Basbaum De Souza Vieira:** ver.

**Gabriela Marques:** eu acho que eu não coloquei ele, mas eu eu dou o contexto aqui rapidinho. Deixa a galera deixa a galera entrar.

**Elisa Basbaum De Souza Vieira:** Manu só para dar uns espetáculo também.

  
  

### **00:01:54**

  

**Manoel Jose De Freitas Neto:** Mas esse tema é importante para mim, sabe? Não sei qual é o tema, mas se for o tema, não é? É porque tipo baixo de gravando é um trem que assim pro caixa da SCD eu escuto desde muito tempo atrás.

**Gabriela Marques:** M.

**Manoel Jose De Freitas Neto:** Caixa da SCD pelo menos não o o gravando não baixa, mas isso tá alto

**Elisa Basbaum De Souza Vieira:** Tá, mas é no oposto aqui. Aqui já é no final do contrato. É,

**Manoel Jose De Freitas Neto:** Ah,

**Elisa Basbaum De Souza Vieira:** é desalienar.

**Manoel Jose De Freitas Neto:** tá.

**Gabriela Marques:** É.

**Manoel Jose De Freitas Neto:** Ah, tá.

**Elisa Basbaum De Souza Vieira:** É tipo liberar o carro de volta para o dono

**Manoel Jose De Freitas Neto:** Ah, tá. Também é interessante para mim,

**Elisa Basbaum De Souza Vieira:** dele.

**Manoel Jose De Freitas Neto:** tá? Eu eu desconheço completamente esse fluxo. Como faz? Não fazia ideia como é que a gente faz. Não faço ideia como é que a gente faz.

**Elisa Basbaum De Souza Vieira:** Eu também não. Eu também

  
  

### **00:02:47**

  

**Gabriela Marques:** Oi. Você vai aprender agora.

**Elisa Basbaum De Souza Vieira:** não.

**Manoel Jose De Freitas Neto:** J

**Gabriela Marques:** Deixa eu ver quem aceitou que eu acho que eu mandei essa reunião meio no susto,

**Anderson Goncalves Alves:** Fala aí, pessoal. M.

**Gabriela Marques:** ó, todo mundo, menos a Ana Lu, mas tudo bem. Ela tava como opcional. Esperar um pouquinho.

**Manoel Jose De Freitas Neto:** Mas eu eu eu tava falando que o a se fosse para fazer baixa gravando de outras empresas, de outras entidades instituições financeiras, a gente que esse é um dos principais problemas no caixa da CD também,

**Gabriela Marques:** O IQ,

**Manoel Jose De Freitas Neto:** né?

**Gabriela Marques:** né, que você tá falando, né? I externa.

**Manoel Jose De Freitas Neto:** Isso,

**Gabriela Marques:** É. Não,

**Manoel Jose De Freitas Neto:** exatamente.

**Gabriela Marques:** mas não é não é isso aqui não, manô. Aqui é outra

**Manoel Jose De Freitas Neto:** Não,

**Gabriela Marques:** coisa.

**Manoel Jose De Freitas Neto:** estamos, né? Tô aqui para ajudar.

**Gabriela Marques:** Cadê o povo, gente?

**Manoel Jose De Freitas Neto:** Você mandou no susto. Eles aceitaram no susto também. Aí, ó.

  
  

### **00:03:54**

  

**Gabriela Marques:** É, tem que esperar pelo menos o Edu Costa. A Miridia, acho que era legal tá aqui.

**Manoel Jose De Freitas Neto:** A Tati tá, a Tati era por conta de alta ali também.

**Gabriela Marques:** É. Uhum. Sim.

**Manoel Jose De Freitas Neto:** A tá com alta também ainda.

**Gabriela Marques:** Vai. Tá com alto, tá com toda a parte de modernização ali de alto e daqui a pouco ela vai pegar home também, né? Deixa eu ir explicando pro Manu, só pra gente aproveitar o tempo, porque eu acho que o resto do pessoal que vai entrar, ele já tá, Manu, é o seguinte, eh, a gente implementou, né, mas ainda não tá em produção, sendo usado de forma abrangente aquela estrutura de CCB mãe, né, que o cliente tem uma CCBzona e à medida que ele vai tomando ali operações,

**Tatiana Nogueira:** Yeah.

**Gabriela Marques:** ele vai tendo as filhotes daquela CCB. E o que que tem de diferente nessa estrutura, né? Acho que talvez o o principal aqui, a a alienação do carro, que é o Gravame, vai na CCB mãe, não vai nos filhotes. Eh, então o que significa isso? significa que é garantido. tia, ela acompanha a CCB mãe.

  
  

### **00:06:03**

  

**Gabriela Marques:** Então, enquanto a gente tem uma CCB mãe que está vigente, né, que ela tem uma data de vencimento que ela é longa, eu acho que as nossas CCBs elas estão com 60 meses, se eu não me engano. Enquanto a CCB mãe ela está vigente, ela está ativa, né, e a gente não baixou ela intencionalmente, o Gravame ele também deveria continuar ativo. E hoje o que que acontece quando um cliente quita tudo que ele tem de CCB, Lowan entende que o cliente quitou tudo. Então vasculha lá o nome do Manu, fala assim: "Ah, beleza, o Manu tinha três CCBs, quitou as três, vou baixar o gravame dele." Aan dispara um comando paraa bank, para BSP, e BSP só executa, não tem uma inteligência dentro de BSP para falar assim: "Pera aí, deixa eu ver se isso que Lowan me mandou, se tá certo, se realmente não tem CCB nenhuma e tal". BSP vai lá, vai na B3 e faz a baixa do gravando. O que que muda nessa estrutura de CCB mãe? O fato de não ter mais CCBS filhotes vigentes não significa que o gravame pode ser baixado, porque o gravame ele não tá mais nas filhotes, ele tá na mãe. Então, se você vai lá na B3 e baixa o Gravame e a mãe ainda tá viva, né, ela ainda tem uma data de vencimento a vencer, a gente corre o risco desse cliente entrar na jornada e ele está eventualmente elegível a pegar algum empréstimo e a gente fazer uma meleca com esse negócio, entendeu?

  
  

### **00:07:42**

  

**Gabriela Marques:** correu o risco de dar uma CCB sem ter o carro gravamado. Então esse é o primeiro risco. E o segundo risco que ele veio junto com essa estrutura de CCB mãe é o cartão de crédito. Se eu tenho um cliente que não tem nenhuma CCB filha, mas ele tem um cartão de crédito na mão dele e esse cartão de crédito ele está ativo, eu corro o risco desse cliente esse mês ou mês que vem não pagar uma fatura. E se eu não tiver levado em consideração o cartão, eu posso ter baixado o Gravame porque ele quitou todas as CCBS, mas ele tem uma fatura pendente em aberto. Eu não sei se ele vai pagar ou não essa fatura. Se ele não pagar a fatura, a gente tem um segundo problema, que é eu vou emitir uma CCB que é filha de uma CCB mãe que não tem mais gravame. O gravame dela foi baixado. Então essa lógica que existe em Low One hoje que é: "Vou ver se não tem CCBS e vou baixar o Gravam". Ela não pode ser mais uma verdade para clientes que têm CCB mãe. Idealmente, nós deveríamos ter tipo um checklist. E esse checklist devia ser assim: Cartão de crédito ativo. Não. Legal. Tem alguma fatura em aberto a vencer?

  
  

### **00:09:04**

  

**Gabriela Marques:** Não. Legal. Tem CCB filha? Não. Beleza. A CCB mãe tá vigente? Sim. Opa, não posso baixar o o gravando. Então, deveria ter uma listinha de coisas pra gente dar double check em todas elas para ir mandar um comando de baixar o gravame ou não. Aí tem algumas discussões em cima disso. A primeira delas é quem deveria ficar com essa inteligência de fazer esses cheques, porque tem informação que tá em lowa das CCBs, tem informação de cartão que tá em cartão de crédito, tem informação de CCB mãe que tá em contracts. hoje não tem uma um componente, digamos assim, ou um domínio que junte todos esses status dessas dessas operações do cliente e passe paraa BSP executar esse comando. Isso não existe hoje. Então tem essa questão que que tá pendente, tem um outro ponto que é comercialmente, e aí é uma decisão de negócio, não é produto, tecnologia, não é essencialmente de negócio. A gente quer que o cliente deixe o Gravame aqui. Então, enquanto essa CCB mãe tiver vigente, esse Gravame deveria estar na Creditas vigente. Ah, Gabi, por quê, cara? Porque é interesse da Creditos, o cliente já pagou pelo Gravam. Se ele voltar no fluxo para pegar uma operação de Auto e ou se ele quiser de novo um cartão, já tá pronto, a garantia já tá aqui.

  
  

### **00:10:46**

  

**Gabriela Marques:** Eu não tenho que fazer de novo a formalização dessa garantia. Só que junto com isso, deveria existir um processo pro cliente conseguir pedir a baixa do Gravame, seja por telefone ou seja através de um canal de autoserviço. Por quê? O cara pode querer vender o carro. Fala, cara, eu quei tudo com acreditas, eu não quero mais, eu quero vender meu carro. A gente não pode segurar o gravame dele aqui. Então, quando ele pedir, a gente deveria baixar. Então, são duas coisas. Nós deveríamos idealmente ter um checklist para saber se aquele cliente ele está elegível ou não a pedir a baixa de um gravame. E aí esse pedido de baixa de gravame deveria ter uma jornada para esse cliente conseguir fazer isso. E a segunda coisa é a gente quebrar essa regra que existe hoje em lowand. Se não tiver CCB, baixa o Gravando. Para quem tem CCB mãe, isso não deveria ser uma verdade. Só que a gente ainda vai ter clientes no modelo antigo. Essa galera continua do jeito que é hoje. Eu não posso segurar o gravame deles. A, a ano tá correto, quitou as CCBs, eu baixo o Gravame porque eles não têm uma CCB mãe para ficar com a garantia atrelada, tá?

  
  

### **00:12:08**

  

**Gabriela Marques:** E e por que que eu chamei essa reunião aqui? Acho que por por uma dependência que o tema de expansão da CCB mãe, tanto na esteira atual quanto na esteira nova, depende disso. Eu não posso abrir a porteira da CCB mãe enquanto existe risco de eu ter um monte de cliente na rua com uma desalienação que pode ser que seja feita de forma errada, senão a gente vai causar um problema. Eu vou ter um monte de cliente com CCB mãe ativa ou com cartão de crédito sem gravam. E aí a gente entra num problema que é acreditas, não vai ter garantia, eu vou est correndo o risco clean de um monte de cliente e vai dar um problemaço. Só que no meio de tudo isso, eu gostaria que nós conseguíssemos fazer duas coisas: colocar uma solução rápida de pé. E aí pode ser que não seja a solução ideal. Aí pode ser que a gente não consiga cumprir o desejo de negócio num primeiro momento, mas a gente traga eh segurança em termos de de crédito ali para acreditas. E aí nós vamos ter que fazer um alinhamento com o time comercial. E aí para eu fazer esse alinhamento, eu preciso que vocês me tragam prazos. Ó, tipo assim, Gabi, eh, a gente achou uma solução paliativa, vai demorar uma semana para ficar pronto e a solução definitiva, que é esse checklist e ter um canal pro cliente solicitar a desalenação, vai demorar mais X tempos.

  
  

### **00:13:50**

  

**Gabriela Marques:** Aí eu vou puxar os Vel, vou puxar o Lucas, vou puxar o Rômulo, que tem risco envolvido e vou falar: "Ó, passo um é esse, a gente entrega escala CCB mãe, passo dois é esse, a gente tira essa solução paliativa do A e aí a gente vem com a solução definitiva." Aí foi por isso que eu chamei vocês aqui, porque tem um grupo aberto. Eu entendi que pelo grupo a Miriam deu algumas ideias legais, mas a gente não chegou em nenhuma conclusão lá. Eu queria que a gente tentasse fazer isso agora, sabe? fazer alguns combinados aqui paraa gente tentar escalar o quanto antes o rollout de CCB mãe.

**Miriam Komatsu:** O que é urgente é a gente não baixar o Gravame quando não pode. Então, primeira coisa lá em Lowan se a naquitação de uma CCB. Se ela tiver uma CCB mãe não pode baixar. Acho que aí a gente cerca o frango desse ponto. É outro ponto, como a CCB mãe, ela tem essa vigência alongada de 60 meses. a gente não teria um problema agora para identificar se a CCB mãe ainda tá vigente para desalocar a o gravame. Então a gente não precisa se preocupar com isso. A gente precisa ter um caminho rápido, paliativo, pro cliente solicitar a baixa.

  
  

### **00:15:16**

  

**Miriam Komatsu:** Será que isso, pelo volume que vocês estão estimando, sei se é possível estimar um negócio desse também, né? Mas eh isso seria possível manualmente? Porque o time de formalização tem acesso à plataforma da B3 para olhar com a situação de gravame, essas coisas. Será que não é um caminho? A gente teria rápido é tirar a baixa do gravame lá em LOA,

**Gabriela Marques:** Eu

**Miriam Komatsu:** identificando se tem CCB mãe e dar um caminho para baixar quando o cliente solicitar.

**Gabriela Marques:** acho que sim. Eu acho que é um caminho. A única coisa que a gente vai precisar fazer é desenhar esse fluxo, tipo, o que que formalização vai precisar fazer e aonde formalização vai ver a informação de que aquele cliente, o gravame dele pode ser baixado.

**Tatiana Nogueira:** É que vai ser para CX, acha, né? Vai primeiro vai cair para CX, porque o cliente provavelmente vai entrar em contato. Acho que a gente tem que dar o caminho para eles lá,

**Gabriela Marques:** provavelmente

**Tatiana Nogueira:** tipo, ah, quando o cliente chegar pedindo baixa, que que você faz, né? E aí eu não sei se o próprio time ali consegue resolver ou se vai ter que derivar para

**Gabriela Marques:** não, mas não vai ter que passar paraa formalização.

  
  

### **00:16:27**

  

**Tatiana Nogueira:** alguém. Tá bom.

**Gabriela Marques:** Eu acho que CX não não deveria CX não deveria fazer baixa de

**Tatiana Nogueira:** Sim, é muito delada.

**Gabriela Marques:** de gravame. É, eu acho que o cliente ele vai ligar e aí CX precisa estar orientado a passar essa demanda para formalização. Aí a gente tem que construir como que vai funcionar isso. Cliente vai ligar aqui, CX tem que tá preparado. Como é que CX vai passar isso para formalização? E aí formalização tem que ter um caminho para eles conseguirem trabalhar. Como é que eles vão checar que a TAT não tem cartão de crédito ativo, não tem CCB ativa e que tá OK para poder fazer a baixa da CCB mãe e do Gravame. A gente precisa dar essas essa essa visualização para eles.

**Tatiana Nogueira:** É, pensando na nova arquitetura num portal de operações que a gente vai ter que colocar isso ali na lap, no visualizador de láp. Aí a gente tem que ver certinho.

**Eduardo Costa:** Ô Miria, sobre o que você comentou da dessa primeira solução de curtíssimo prazo, pelo que a gente tinha feito aqui de levantamento de como funciona hoje, eh o único objetivo de Low é avisar que o contrato foi quitado e cancelado. Ele emite lá uma notificação dizendo que isso aconteceu. E aí, antes de chegar no banquinho, existe uma outra aplicação da BSP que ele de fato faz esse cheque do tipo, ah, esse contrato foi quitado.

  
  

### **00:17:58**

  

**Eduardo Costa:** To. Deixa eu ver se esse contrato faz parte de um long group. Deixa eu ver se tudo que tá atrelado esse contraste tá certo. Então tem meio que um intermediador ali que ele decide se tá tudo bem ou não. Eh, então acho que no curto curto prazo, talvez a gente vai ter que considerar mexer nessa aplicação de BSP e não necessariamente em lowan, que vai continuar avisando que um contrato individualmente ali foi quitado. Mas mas é isso. Concordo que a primeira coisa que a gente tem que fazer é mudar esse fluxo para garantir que não não afete os casos CCB.

**Miriam Komatsu:** Eh, você falou de eu acho que eu me perdi porque nessa existe então o aviso de long que o contrato foi quitado e aí tem uma outra camada que tá em banking que faz que tem uma crítica

**Eduardo Costa:** É.

**Miriam Komatsu:** ainda antes da baixa.

**Eduardo Costa:** Uhum. Então, para chegar no banquinho, ele não escuta o aviso de low andan direto.

**Miriam Komatsu:** Что?

**Eduardo Costa:** Existe um intermediador da BSP que ele acaba já tendo uma regra hoje e aí é ele inclusive decide se segue ou não com esse fluxo de de gravamb, né, de quitação e tudo mais. E aí talvez é algo que já não deveria estar no BSP, não sei, mas hoje hoje tem isso.

**Miriam Komatsu:** Não deveria.

  
  

### **00:19:17**

  

**Miriam Komatsu:** Esse negócio de lan surgiu agora com cartão ou é algo de top

**Eduardo Costa:** É, é o chatinho por causa dos adjetivos,

**Miriam Komatsu:** anterior?

**Gabriela Marques:** Já existou.

**Eduardo Costa:** né? Então, talvez na época foi feita uma solução meio que provisória também para porque você podia quitar um

**Miriam Komatsu:** É.

**Eduardo Costa:** contrato e ter um outro que era um outro aditivo, tal, e aí acabou ficando essa solução intermediária. Então,

**Miriam Komatsu:** Uhum.

**Eduardo Costa:** a gente pode estudar ali para atualizar a regra ali dentro.

**Miriam Komatsu:** Eu queria dar uma checada também, talvez Manuel tenha essa resposta já, né, de tanto tempo de casa aqui com a gente também, mas o evento de LOAN para banking, para baixa de Gravame é uma e paraa quitação de um contrato é outra, né? Porque a gente precisa receber a quitação do contrato por conta do contábil, regulatório, reportes. baixa de Gravame é uma outra consequência de uma quitação.

**Manoel Jose De Freitas Neto:** São são duas coisas diferentes,

**Miriam Komatsu:** Não.

**Manoel Jose De Freitas Neto:** mas é isso que o é isso que o Edu falou mesmo, porque a gente recebe aqui agora. Agora faz sentido. Eu tô olhando o código. Exatamente.

  
  

### **00:20:24**

  

**Manoel Jose De Freitas Neto:** Tô olhando o código aqui e a gente tem um dentro desse serviço. Esse serviço é até muito parecido aqui. Ele pera aí, ele verifica, ele ele verifica isso. Ele só ele só faz ele só tem essa única responsabilidade. E aí ele manda pro banquinho em lugares diferentes.

**Gabriela Marques:** Mas a gente tá falando então de paliativamente talvez atualizar a regra. Yeah. dessa coisa intermediária que tem ali dentro da BSP, que não necessariamente é o ideal, mas a gente poderia colocar um IF ali em relação a CCB mãe. He.

**Eduardo Costa:** Eh, esse componente pela descrição aqui, ele foi criado justamente para converter o que acontece no mundo fintec e business, digamos assim, em notificações para BSP. Então, por isso que o Lowa não conversa direto com o banking, com o banquinho, né? tem esse sistema no meio, eh, pro curto prazo, atende assim, a gente conseguiria pôr uma regra mais ali para garantir que esses casos CCP mãe não sigam adiante.

**Manoel Jose De Freitas Neto:** É, o esse esse serviço ele foi criado lá bem atrás, bem atrás mesmo, quando não tinha quando a FCD foi criada e aí a estrutura uras foram separadas. Aí a existia noção, existia um entendimento até jurídico de que a Sucia conversar com a Fintec, então precisava ser conversado.

  
  

### **00:22:14**

  

**Manoel Jose De Freitas Neto:** E aí esse serviço foi criado numa infraestrutura separada, sabe?

**Gabriela Marques:** Tá? Aí a gente vai precisar pensar em duas coisas. Aí, vejam se eu vou falar besteira ou não. A gente vai ter CCB mãe vindo da estrutura atual e vamos ter CCB mãe vindo da estrutura nova. Independente da esteira que essa CCB mãe vier,

**Manoel Jose De Freitas Neto:** Ah.

**Gabriela Marques:** o canal onde o time de formalização vai trabalhar para poder baixar o Gravame quando o cliente pedir é o mesmo?

**Tatiana Nogueira:** Hum. Não sei aonde que ele vai baixar o Gravame. Qual estrutura?

**Manoel Jose De Freitas Neto:** на

**Tatiana Nogueira:** V. Então,

**Eduardo Costa:** Eu entendo que sim, porque quando a gente fala de esteira antigova,

**Tatiana Nogueira:** se

**Eduardo Costa:** isso é algo que só afeta originação para pro fluxo de pós assim, tanto faz. Ele nem sabe identificar,

**Gabriela Marques:** Так.

**Tatiana Nogueira:** a única coisa é o canal de entrada.

**Eduardo Costa:** inclusive.

**Tatiana Nogueira:** Se for direto pro time de formalização de BSP, aí é tudo no banquinho mesmo. Agora, você precisa passar primeiro para um time de formalização eh da BU ali, né, que não seja de BSP, aí são canais diferentes, porque daí a esteira atual é MDO e a esteira nova é portal de

  
  

### **00:23:43**

  

**Gabriela Marques:** Não,

**Tatiana Nogueira:** operações.

**Gabriela Marques:** mas o time de formalização da BU não baixa Gravame.

**Tatiana Nogueira:** Não,

**Gabriela Marques:** Deveria ser o

**Tatiana Nogueira:** mas assim, a gente vai recepcionar, tipo, vamos lá,

**Gabriela Marques:** time.

**Tatiana Nogueira:** o cliente chegou para CX e falou: "Ó, quero baixar o Gravando". Aí isso vai chegar direto paraa DSP.

**Gabriela Marques:** Gente, deve criar. Eu, na minha opinião, sim, eu acho que formalização da BU seria um cotovelo.

**Tatiana Nogueira:** Sim,

**Gabriela Marques:** Eu não vejo por colocar eles no meio.

**Tatiana Nogueira:** seria.

**Gabriela Marques:** Agora o que a gente precisa pensar é assim, como é que CX aciona o time de BSP formalização,

**Tatiana Nogueira:** Deve ter algum cenário que eles já tenham que acionar.

**Gabriela Marques:** um chamado, é um ticket,

**Tatiana Nogueira:** Eh, eu acho que sim. Eh, eu acho que vale a gente entender se já tem algum cenário que CX já aciona direto da SP.

**Gabriela Marques:** Eh

**Tatiana Nogueira:** Eu chuto que deve existir alguns cenários e a gente faria o mesmo caminho. A única coisa que eu já existe, né? Você sabe dizer qual que é ou é menor? É.

**Manoel Jose De Freitas Neto:** quando o cliente e são dois cenários, na verdade, pelo que eu me lembro, né?

  
  

### **00:24:42**

  

**Manoel Jose De Freitas Neto:** Então, quando o cliente ele tá fazendo autofim e o cliente ele tá com algum problema, deu algum problema no pagamento, tá com alguma demora, time de fech já já aciona direto. E se o cliente também,

**Tatiana Nogueira:** Mas é um chamado. Você já sabe como é que chega para

**Manoel Jose De Freitas Neto:** poxa,

**Tatiana Nogueira:** BSP

**Manoel Jose De Freitas Neto:** eu é eu acho que pelo nesse caso é chamando direto,

**Tatiana Nogueira:** no Slack?

**Manoel Jose De Freitas Neto:** acionando direto no slide,

**Tatiana Nogueira:** Tá,

**Manoel Jose De Freitas Neto:** não tem chamado

**Tatiana Nogueira:** a gente pode construir alguma coisa de chamado, talvez que não deve ser difícil. A única coisa, Gabi, que eu não sei se vai precisar do time de formalização, como cotovelo, como você mencionou, eh, de, por exemplo, como é que vai ser essa validação, se pode ou não, que tem asessas asas regras, entendeu? Eh, de tipo, ah, eu posso ou não baixar o Gravam, quem que vai fazer essa validação? Eu não sei se poderia ser o time de BSP direto ou se precisaria passar por um time de formalização para ele fazer isso, ou melhor, se a gente conseguiria criar alguma automação para dizer se pode ser baixado ou não gravando daquele caso.

  
  

### **00:25:43**

  

**Tatiana Nogueira:** Co?

**Manoel Jose De Freitas Neto:** E tem que esse fluxo de baixar gravando já existe na plataforma da BFSP. Eu tô até tentando entrar nela aqui pra gente dar uma pra gente analisar esse fluxo. Mas esse esse esse fluxo de de cancelar o gravando manualmente, ele já existe,

**Tatiana Nogueira:** É,

**Manoel Jose De Freitas Neto:** ele já é feito pelo

**Tatiana Nogueira:** então a gente papear esse co e tentar reaproveitar ele.

**Manoel Jose De Freitas Neto:** favor.

**Tatiana Nogueira:** É isso que eu não conheço

**Gabriela Marques:** Então vamos lá. a gente vai ter que criar uma regra nova dentro desse serviço intermediador que existe em BSP paraa gente não baixar o gravame do cliente se ele tiver CCB mãe. E aí eu entendo que nesse primeiro momento a gente vai ignorar cartão de crédito com ou sem cartão, se tiver CCB mãe vigente, não baixa o Gravame. Beleza? E aí eu tô entendendo que quem quem vai fazer isso é o time de banking. Sim.

**Miriam Komatsu:** Yeah. São duas perguntas, né? O domínio, pelo que a gente entendeu, já tá aqui, já tá no puxadinho. Vamos só piorar um pouco o puxadinho.

**Gabriela Marques:** Isso

**Miriam Komatsu:** a coisa a gente não tem braço.

  
  

### **00:27:14**

  

**Gabriela Marques:** tá Anderson, a gente conseguiria colocar alguém ali para poder trabalhar?

**Anderson Goncalves Alves:** É, seria, a gente teria que desperiorizar algumas coisas que estão andando, né? Então, tem aqueles ajustes que a gente tá que, por exemplo, quem seria importante fazer isso seria ou o Igor. O Igor tá tocando aqueles ajustes que a gente tá fazendo no MDO. Talvez o André, o André tá fazendo aquele retorno daquela API que vai responder se um cliente pode ou não baixar o Gravam.

**Gabriela Marques:** Tá.

**Anderson Goncalves Alves:** Lembra que a gente na realidade não é é não é bem baixar o gravab, mas é é a identificação de um cliente ativo.

**Gabriela Marques:** Ah, tá,

**Anderson Goncalves Alves:** Lembra que tem aqui tem aquele?

**Gabriela Marques:** tá expondo a inform. Mas aí ele pode parar de fazer isso,

**Anderson Goncalves Alves:** Tá bom.

**Gabriela Marques:** porque isso faz parte da solução final.

**Anderson Goncalves Alves:** Isso é isso aí.

**Gabriela Marques:** Acho que ele pode pausar e pegar o tema aqui.

**Anderson Goncalves Alves:** Tá bom.

**Gabriela Marques:** Aí, obviamente, a gente conversa com ele, tem que explicar para ele o que que precisa fazer, né?

**Anderson Goncalves Alves:** Tá

**Gabriela Marques:** E aí, nesse primeiro momento,

**Anderson Goncalves Alves:** bom,

**Gabriela Marques:** eu entendo que a gente ignora cartão de crédito e a gente só vai levar em consideração CCB mãe.

  
  

### **00:28:32**

  

**Anderson Goncalves Alves:** perfeito.

**Gabriela Marques:** Se tiver CCB mãe, não vai baixar o Gravame. Se cliente não tiver CCB mãe e tiver com as CCBs ativas, baixa o Gravame, porque significa que ele tá na estrutura antiga do legado. E aí, adicionalmente a isso, a gente tem que sentar com a Raquel. Vou puxar uma reunião rápido para amanhã para poder conversar com ela e combinar eh ter tempos e movimentos e com a Eloa também de CX, porque se um cliente ligar aqui pedindo abaixa do Gravame, eh, CX precisa abrir talvez um chamado, um ticket, sei lá o que para formalização de BSP e BSP precisa conseguir fazer a baixa do Gravam. Só que aí BSP, o time de formalização, tem que saber que aquele cliente é elegível abaixador gravame. A gente precisa pensar em como fica essa visualização para formalização também. Como é que formalização vai saber que não tem CCB ativa, não tem? Aí a gente tá transferindo uma regra paraa formalização, né? formalização que vai acabar fazendo a elegibilidade, porque eles vão ter que olhar cartão de crédito, eles vão ter que olhar CCB filho e eles vão ter que olhar CCB mãe. M.

**Miriam Komatsu:** Tá feio isso aí.

**Gabriela Marques:** Tá horrível. Eu não,

  
  

### **00:30:04**

  

**Miriam Komatsu:** Tá muito ruim.

**Gabriela Marques:** eu não gostei também. É, agora que eu falei, eu não

**Miriam Komatsu:** Não recomendamos.

**Gabriela Marques:** gostei.

**Miriam Komatsu:** Tá horrível. Já tinha um puxadinho aqui que eu nem sabia que existia. Beleza. Bota ali no puxadinho. Agora atrás o negócio paraa formalização. A formalização só trabalha na plataforma de banking.

**Gabriela Marques:** É, agora vamos lá, vamos fazer uma outra abordagem aqui. Se a gente parte para uma solução que ela é mais robusta, tá? A gente tá falando no quê? A gente tá falando de esse trabalho que formalização vai fazer ou ou iria fazer nesse cenário que a gente construiu aqui. Isso idealmente deveria estar dentro de um sistema. O sistema deveria varrer aquele cliente, cartão de crédito, CCB mãe, CCB filha e dizer tipo: "Ó, Miriam, Miriam elegível para baixar Gravame". Gabi, não elegível. E aí, no caso de alguma coisa manual, formalização iria talvez ter uma flag, alguma coisa numa tela e falar: "Beleza, posso baixar o gravame" que a Miriam ligou aqui pedindo? Não seria mais fácil se a gente fosse por esse caminho já num primeiro momento? Aí a gente a gente deixa de lado um pouco a experiência do cliente, que eu sei que não é o ideal, tipo, o cliente não vai ter um botão no aplicativo, não vai ser uma coisa ainda eh super bacana, ele vai ter que ligar aqui para pedir, mas pelo menos a gente tira essa essa elegibilidade do time de formalização.

  
  

### **00:31:45**

  

**Gabriela Marques:** Não.

**Miriam Komatsu:** Eh, eu tava aqui conversando com a Fernanda, que é analista de de formalização de autoequity. Já existe um caminho de CX quando o cliente de alto, independente de cartão, de qualquer outra coisa. Em alguns eventos aqui acontece que a gente não faz a baixa e o cliente reclama. e formalização, eh, recebe isso via gira, via ticket do gira para proceder a baixa. Eh, que ela tá ela e também realizamos uma conciliação para conferir o que o banquinho baixão e o que ficou pendente, eles ficam eh conciliando, ó, solicitei, o banquinho fez, não fez, às vezes tem algum retorno de de que vai demorar, que a gente tá tentando fazer abaixo e não consegue coisas desse tipo. É, respondendo, tentando responder sua pergunta, uma solução sistêmica para tirar de formalização a carga de ficar checando, né, anteriormente, se tem que fazer abaixo ou não. Aí eu acho que a gente tem que decidir qual é, em que aplicação fica o domínio. A informação de que é CCB mãe tá em contracts, a informação de quitação de contrato tá em LOA e a informação de cartão e fatura tá em cartão. O que que o que domínio? Quem é que junta isso tudo para poder simplificar, fazer as checagens e só deixar passado esse filtro para banking o que tem que ser baixado, porque aí a formalização continua fazendo o que eles já fazem hoje.

  
  

### **00:33:25**

  

**Miriam Komatsu:** Se o cliente entrar em contato nessa situação ou na situação anterior solicitando uma baixa que ele acha que ele tem eh direito, o filtro já passou, aí a gente aproveita esse lugar, certo? E tira o puxadinho de bank, hein, que ia checar esse Luan Group.

**Eduardo Costa:** É que hoje quando a gente fala de portfólio, a gente não tem assim um time de portfólio, a gente tem um time de LOA, né, de gestão dos empréstimos. Então, uma vez que a gente tem o cartão e talvez possam nascer outros produtos, a gente deveria ter alguma estrutura, algum time que olhe para tudo isso. Ele vai olhar paraa Lô, ele vai olhar para cartões de crédito. Se amanhã tiver um outro produto, ele vai olhar para isso também. Então, por isso que hoje não dá para colocar isso em bom, não dá para colocar lá em cartão, né, em bank. Eu concordo. Tem que nascer, tem que ter um componente novo, mas a gente tem muita dúvida de como seria, principalmente quem faria. né? Quem que seria o time ou a estrutura? Eh, uma dúvida, isso que a gente vai adiar para agora de coletar as regras do cartão, é algo que a gente pode adiar por quanto tempo? A gente pode postegar essa decisão ou não muito?

  
  

### **00:34:39**

  

**Miriam Komatsu:** Eu acho que não, porque essas regras de cartão,

**Eduardo Costa:** Yeah.

**Miriam Komatsu:** elas teriam que nascer em algum lugar paraa formalização saber se pode fazer abaixo ou não do Gravame. Então, ou num componente de um time que nem existe ainda, ou num puxadinho em formalização, tem que existir. Esse componente do time que não existe pode nascer de alguma forma e depois a gente entrega isso para o time que precisa cuidar desse trem.

**Manoel Jose De Freitas Neto:** Eu

**Miriam Komatsu:** Ele vai nascer meio órfão, mas todo mundo vai saber que ele existe, tá lá, precisa ser cuidado e ser acolhido por alguma aplicação depois, mas ele nasce em algum lugar.

**Gabriela Marques:** Isso não deveria talvez estar dentro do portal de operações?

**Manoel Jose De Freitas Neto:** tava pensando aqui que na verdade é algo até mais fácil, Gabi, que é criar, adicionar os dados de cartão ali dentro do da plataforma PSP,

**Gabriela Marques:** Eh,

**Manoel Jose De Freitas Neto:** cara, porque cartões já disponibiliza um get para fazer lá.

**Gabriela Marques:** Mas não é isso que a que a Miriam tava dizendo que No. quer fazer não assim não a mira,

**Eduardo Costa:** É,

**Miriam Komatsu:** Não é que eu não quero.

**Manoel Jose De Freitas Neto:** Ah.

**Eduardo Costa:** a ideia era não adicionar produtos

**Miriam Komatsu:** Eu acho que não fica bonito.

**Gabriela Marques:** né?

**Miriam Komatsu:** A gente tá trazendo regras de acoplamento para bem que não deveria

  
  

### **00:36:16**

  

**Gabriela Marques:** É tipo assim,

**Miriam Komatsu:** existir.

**Gabriela Marques:** a gente precisa criar alguma coisa, um componente ou sei lá o que, como que chama, que que que tenha todas essas regras e esse componente vai falar assim: BSP, baixa o gravame do Manuel ou então vai falar para formalização. Formalização, baixa o gravame do Manuel.

**Miriam Komatsu:** Isso.

**Gabriela Marques:** Só que hoje esse componente ele não existe e além dele não existir, não existe um time, pelo menos pelo que a gente tá conversando, que que a gente tenha certeza que vai ser o dono dele. Então assim, de repente a gente vai criar esse componente, que eu não sei nem que componente é esse, nem como ele chama, ele vai ficar sem dono e vai talvez seja um time aleatório que vai parar e vai criar ele. E depois a gente vai ter que sentar e falar assim: "De quem que é esse domínio aqui?

**Miriam Komatsu:** Ô Manuel, só para esclarecer o por não quero. TSP, ele só deveria receber o pedido baixa o Gravame. Não, a gente não deveria criticar nada se posso, se não posso, porque isso são regras dos produtos, do do da do cartão, do da baixa do contrato, do de contracts com sua CCB mãe. Senão a gente vai trazer contextos de todos os lados e daqui a pouco o cartão tá em home, tem outro outra regra.

  
  

### **00:37:42**

  

**Miriam Komatsu:** Cartão tá em consignado, tem outra regra. E aí, Ben vira um repositório de regras, que não é nosso domínio ficar cuidando.

**Manoel Jose De Freitas Neto:** Não, eu eu sei, eu sei disso aí, Mir. Eu concordo muito com o que você tá falando. É que a minha eu eu da minha cabeça era algo, na minha cabeça tava mais numa visão de front end só do que um acoplamento, sabe? Não queria nem passar pelo banquinho, era só a plataforma da BSP. chamar algum end point e mostrar os dados do cartão ali. Mas eu mas eu entendo isso

**Miriam Komatsu:** Então,

**Manoel Jose De Freitas Neto:** daí.

**Miriam Komatsu:** mas se as regras que a gente vai mostrar paraa formalização proceder. Devo baixar o gravame ou não? A gente não tá transferindo para uma pessoa de PSP, formalização que vá olhar a regra e ainda assim, né, a gente pode incorrer em erro.

**Manoel Jose De Freitas Neto:** Угу.

**Miriam Komatsu:** Ele não passa por ali porque ele faz diariamente baixas de gravando solicitadas por CX. Esse parecia uma coisa boa, mas virou um risco, né, que ele recebe diariamente. Aí um ele checa, o outro não checa e aí ele baixa o gravando e a gente não vai ter nem esse controle.

  
  

### **00:38:49**

  

**Miriam Komatsu:** Então era sistemicamente mesmo. essas regras, bota num componente antes de banking e só deixa chegar aqui o que realmente precisa ser baixado sem que precise um ser humano olhar. Так.

**Manoel Jose De Freitas Neto:** Verdade.

**Gabriela Marques:** Agora sim, né? Só por que que esse assunto surgiu? Porque teve um cliente que pegou um auto equity, passou 15 dias, ele quitou um auto equity de sei lá quantos meses. A gente não tava nem pensando em lidar com isso agora, porque quando a pessoa pega uma operação de vários meses, são dificilmente ela paga. Ah, vou pegar uma operação de 30 meses, deu 15 dias, paguei. Então, assim, a gente pegou esse caso. A sorte é que ele não estava com cartão ativo. Se ele tivesse com cartão ativo e com faturas pendentes, a gente ia ter um problema que a gente ia gerar CCB para quitar a fatura dele, sem ele tá com a garantia alienada. E a CCB mãe dele tá vigente. A gente teve que baixar a CCB mãe depois que baixou o Gravam. E foi por isso que surgiu esse alerta aqui. Porque assim, idealmente, idealmente não, né? Eu acho que a maioria das pessoas pegam auto equity, demora pelo menos alguns meses para poder pagar e fazer a baixa do Gravam.

  
  

### **00:40:12**

  

**Gabriela Marques:** Mas como nós nos deparamos com essa situação, a gente falou: "Cara, pode ser que tenhamos mais pessoas que que façam isso e aí a gente vai ter um problema. Se a gente escalar CB mãe. Então, só pra gente eh tentar fechar aqui o que de repente a gente pode propor. E aí, Anderson, a gente vai ter que sentar talvez com a Nalu para ver a opinião dela, tá? Eh, de repente o time de cartão de crédito, o André, por exemplo, ele vai pegar esse esse essa esse intermediador que existe dentro da BSP, ele vai entender como ele funciona e ele vai acrescentar regras dentro dele. E aí a gente já vai para uma solução mais definitiva, que é cartão de crédito. Então ele vai ter que continuar fazendo o que ele tá fazendo hoje, que é expor o status desse cliente em relação a cartão, CCB mãe e CCB filhote. Então, essas regras vão ter que estar lá dentro desse orquestrador, entre aspas, né? Vamos chamar assim. E daí esse orquestrador ele tem dois caminhos. Eh, ele pode disparar um comando automático para BSP. que aí eu acho que é uma versão dois, porque o comando automático ele só dispararia quando a CCB mãe vencesse. E se esse cliente não tivesse mais nenhuma obrigação com acreditas, a gente tá falando daqui 60 meses, né, um disparo natural.

  
  

### **00:41:48**

  

**Gabriela Marques:** Ou então ele vai ter que dar um um status pro time de formalização. Posso baixar? Não posso baixar. Eu acho que a gente tem que trabalhar nesse cenário. que é formalização fazendo a baixa do Gravame. E aí o cliente ele vai ligar aqui e a gente vai aproveitar esse fluxo que existe hoje de CX. TX vai passar um um chamado pro time de do banquinho formalização. A gente vai ter que expor essa essa informação para eles para eles saberem se aquele cliente é elegível ou não a uma baixa de gravando.

**Anderson Goncalves Alves:** É, eu acho que vale uma conversa com a Nalu, eu porque assim, eu sinceramente tenho minhas dúvidas e até preocupação do time de cartão fazer isso por conta do nohal, né?

**Gabriela Marques:** Mhm.

**Anderson Goncalves Alves:** Porque assim, a gente vai, a gente vai mexer justamente numa parte bem bem específica e sensível. E eu não sei se o o no que a gente tem aí, enfim, pegando todo mundo que a gente tem, se seria a melhor estratégia. me preocupa um pouco que a gente estaria, por exemplo, se a gente fosse pegar o André, por exemplo, eh, é uma alteração bem

**Gabriela Marques:** não concordo.

**Anderson Goncalves Alves:** complexa.

**Gabriela Marques:** Por isso que eu acho que a gente tem que falar com ela para ver se ela tem alguma ideia melhor ou o nome de alguém de algum outro time, porque assim, quanto isso não tiver pronto, a gente não escala nem cartão de crédito e nem CCB

  
  

### **00:43:16**

  

**Anderson Goncalves Alves:** Saiu.

**Gabriela Marques:** no porque o cartão ele obrigatoriamente vem com a estrutura do CCB mãe. Então, a partir do momento, por exemplo,

**Anderson Goncalves Alves:** Entendi.

**Gabriela Marques:** se a gente não ligar na esteira nova, mas ligar na atual, eu vou ter cliente com CCB mãe e com o cartão de crédito. É, é o mesmo problema. E a esteira está parada faz duas semanas, desligada, sem nenhum cliente novo, principalmente por teve, tivemos os problemas lá, né, de geração de CCB da emissão, mas por conta dessa questão da desalienação também. E eu acho que é melhor aqui, pelo que eu tô entendendo da conversa, a gente talvez ir por esse caminho mais robusto, que se aproxima mais de uma solução definitiva, do que a gente deixar na mão de formalização um monte de cheque de elegibilidade de de baixa.

**Eduardo Costa:** é ficar centralizado, né? Porque a gente vai ter um fluxo automático e vai ter um fluxo manual. Então acho que os dois tem que olhar pra mesma regra.

**Manoel Jose De Freitas Neto:** Mas o, mas falando, olhando os dois, olhando pra mesma regra, entra na cabeça, entra na cabeça de novo. Quem vai ser responsável por baixar o manual? Não é, não é bem

**Eduardo Costa:** Sim, mas ele não decide quando, né?

  
  

### **00:44:59**

  

**Eduardo Costa:** Yeah. Ele não valida a regra,

**Gabriela Marques:** Isso.

**Manoel Jose De Freitas Neto:** Mano,

**Eduardo Costa:** ele só executa.

**Manoel Jose De Freitas Neto:** não. Sim, sim, sim, sim. Tudo

**Eduardo Costa:** Aí a dúvida é quem quem que vai validar para dizer pode seguir ou

**Manoel Jose De Freitas Neto:** bem.

**Eduardo Costa:** não. Tipo, o fluxo, o receio é ter um fluxo automático que,

**Anderson Goncalves Alves:** e

**Eduardo Costa:** sei lá, pode ficar nesse componente intermediário aí da BSP, mas tem esse fluxo que surge a partir de uma ação de um cliente que, sei lá, ele quer encerrar o cartão dele porque ele quer dar baixa no grav, porque ele quer vender o o carro e aí vai começar como uma demanda no portal de operações e aí o portal de operações o pessoal vai comear executar e aí alguém tem que validar, dizer pode ou não pode seguir.

**Gabriela Marques:** Agora sim, o que a gente pode combinar também,

**Manoel Jose De Freitas Neto:** Yeah.

**Gabriela Marques:** indo talvez por um caminho menos conservador e um pouco mais agressivo, e aí a gente vai ter que combinar os riscos com as áreas eh certas, a gente pode colocar A regra de não baixar o Gravame se o cliente tivesse CD mãe para todo mundo. Então, de cara não baixa o gravame de ninguém.

  
  

### **00:46:11**

  

**Gabriela Marques:** E se esse cliente ligar aqui, pode ser que a gente não baixe o gravame dele ou a gente faça uma baixa errada, porque o time de formalização não vai ter acesso às a todas as informações que ele precisa ter, entendeu? a gente pode comprar esse risco, até porque eu não sei quando esse cliente vai vir aqui pedir abaixa desse gravando. Eu posso tá falando de 3 meses, 4 meses, se ele pegar uma operação de auto equity. Pode ser que não seja um problema nos nos próximos meses. E em paralelo a gente vai precisar trabalhar para poder colocar de pé essa outra solução que a gente tá comentando aqui.

**Manoel Jose De Freitas Neto:** Esse daí que você tá falando, Gabi, eu acho que é mais simples de se fazer, porque eu tava até comentando com Edu,

**Gabriela Marques:** Sim.

**Manoel Jose De Freitas Neto:** porque o Luan e até essa componente da BSP não sabe o que é CCB mãe. Quem vai saber o que é mãe é o banquinho, é o best colateral. E eu acho que fazer uma alteração ali vai ser mais fácil, mas nisso daí que você tá fando. E aí eu entendo que seria uma seria uma mudança mais ali de regra de de da própria de próprio bem, né, da sua responsabilidade ali.

  
  

### **00:47:37**

  

**Gabriela Marques:** É isso. Isso aí é o puxadinho que a gente comentou, né? A gente deixa, entre aspas, assim esse essa camada intermediária pior do que ela já é hoje temporariamente. A gente fecha a torneira do problema de baixar Gravame com cliente que tem CCB mãe, mas a gente abre um risco de clientes ligando aqui e a gente não sabe o que fazer. Eu não sei se ele é elegível ou não abaixar um gravame. Eu acho que é uma assunção de de risco. E aí eu preciso saber qual é o prazo que isso ficaria no ar pra gente poder estar confortável ou não para assumir esse risco enquanto a gente trabalha na solução definitiva, que é automatizar essas regras de elegibilidade.

**Manoel Jose De Freitas Neto:** É, o prazo eu acho mais difícil. A gente vai ter que desenhar isso daí.

**Eduardo Costa:** É, eu acho que a gente tá mais recio do conceitual do que até o esforço, né? Porque se for para nascer só com essas regras que a gente tá imaginando, é uma regra simples, assim, se cartões já disponibilizar os end points de consulta, de fatura, etc. Acho que não é um grande esforço, mas acho que a dificuldade é entender lá os domínios, separação e tudo mais.

**Gabriela Marques:** Vamos fazer,

  
  

### **00:49:00**

  

**Ana Lucia:** St.

**Gabriela Marques:** vamos.

**Anderson Goncalves Alves:** Não,

**Gabriela Marques:** Desculpa.

**Anderson Goncalves Alves:** eu ia só complementar o que o Edu falou, eh, que na realidade a gente, o que a gente tá fazendo é do é não disponibilizar essas informações para que elas sejam calculadas, enfim, em algum outro contexto, tá? O que a gente entendeu que seria melhor cartões eh fazer os cálculos de de identificação se um cliente tá ativo com base nas faturas, com base nas transações, enfim, eh, e aí expor a essa verificação, tá? Só esse ponto.

**Eduardo Costa:** Melhor é melhor ainda,

**Anderson Goncalves Alves:** Isso é o que a gente tá desenvolvendo.

**Eduardo Costa:** porque aí não expõe muitos detalhes, né?

**Anderson Goncalves Alves:** Isso. Isso. Isso. E fica centralizado também, né? Ч.

**Ana Lucia:** Gente, cheguei no final. Vou pegar o bom de andando na janelinha, mas entrei mais próximo se vocês estão precisando de algum apoio aí, tá? M.

**Gabriela Marques:** Não, acho que aqui na L é assim, a gente tem que resolver rápido esse tema, porque o rollout ele depende disso. E aí o que a gente estava comentando aqui é ainda é incerto quem deveria cuidar desse domínio de decidir se um cliente ele pode ter o gravame baixado ou não, porque tem regra que tá em low, regra não, né?

  
  

### **00:50:19**

  

**Gabriela Marques:** Tem informação que tá em lowen, tem informação que tá em contracts e tem informação que tá em cartão de crédito. Deveria ser uma junção dessas três coisas. E hoje não tem um time que olha para isso e fala elegível abaixaram, não elegível. Então tem essa zona cinzenta e a gente tava comentando aqui de de repente ter essa entrega em duas fases. uma primeira fase que é hoje dentro de de BSP parece que tem já uma camada intermediária que a gente não sabe porque ela está lá e e porque ela foi construída, que recebe informação de low Oh. e meio que toma uma decisão se é para baixar ou não o gravame daquele cliente e aí isso passa lá para BSP e BSP faz a baixa do Gravame. Mas esse domínio hoje parece que ele já está dentro de BSP. A gente não sabe se ele deveria estar. Aí a nossa ideia foi como essa essa camada intermediária recebe esses inputs de lowen, a gente vai a gente iria colocar mais uma regra lá dentro que é cliente com CCB mãe ativa. Sim, não baixa Gravame. Não, também não baixa Gravame. Se cliente tem CCB mãe, não baixaria o Gravame, entendeu? Aí todo mundo na estrutura de CCB mãe não teria o Gravame baixado, independente de cartão de crédito e independente do estado das CCBs.

  
  

### **00:51:57**

  

**Gabriela Marques:** A gente meio que olharia só paraa CCB mãe. Qual que é a consequência disso? A gente não tem um fluxo hoje desenhado pro cliente solicitar a desalienação da garantia. Então o time de CX vai precisar est preparado e ao mesmo tempo o cliente se ele for elegível ele tem o direito de solicitar a baixa do Gravame. A gente não pode deixar o carro dele preso aqui. Aí CX deveria acionar o time de formalização do banquinho e o time de BSP. E o time de formalização BSP manualmente vai lá e faz a baixa do Gravame. Só que o time de formalização de BSP hoje também não tem o cenário completo daquele cliente. Hoje lá num banquinho não tem se tem CCB mãe, se tem cartão, se não tem tudo isso lá. Então a gente assumiria um risco de que talvez tenhamos clientes com alienações sendo baixadas, deserradas. Esse esse seria o cenário um que ele é parece que ele é fácil de ser feito, é a gente colocar mais essa regra nesse intermediador. Só que eu acho que tem um ponto que mitiga esse risco, que é clientes pedindo baixa de gravame em operações muito recentes. É corner case. A gente teve um caso que foi o caso que chamou nossa atenção, por isso que a gente antecipou esse tema, mas ainda na minha opinião é exceção.

  
  

### **00:53:22**

  

**Gabriela Marques:** Então a gente sentaria com Raquel, com Rômulo, com Lucas, com o Abel e traria esses cenários para ver se eles estão comprados com esse risco. E em paralelo, o time deveria estar trabalhando na solução eh eh definitiva, que é a gente ter essa orquestração, né, dessas regras em algum lugar com alguém sendo dono disso para poder automatizar essa decisão se o cliente ele tem gravam para ser baixado ou não, considerando lowen, eh, Yeah. eh cartão de crédito e a CCB mãe e dando um caminho pro cliente fazer essa baixa via auto serviço e formalização, entendeu? Só que aí o que eu tava falando é, a gente precisaria saber quanto tempo essa solução definitiva demora para ficar pronta, porque esse tempo ele meio que vai guiar a nossa decisão de assumir esse risco paliativo ou não. Quanto tempo a gente vai ficar nessa nesse risco aqui de não ter um caminho de baixar o gravame, de correr risco de baixar gravame errado? É o quê? São 15 dias, são dois meses. Então, a gente precisaria ter esse esse cenário.

**Ana Lucia:** correndo o risco de falar grandes grosellias, mas o gravam ele é uma alienação, né? Por quê? Porque a gente trabalha majoritariamente com produtos com garantia. Eh, e eu sei que a gente tem uma amarração que ela é comum em cartão, eu acho, né?

  
  

### **00:55:05**

  

**Ana Lucia:** Aí qualquer coisa, você me corrige, tá? Eu acho que temos uma amarração em comum dentro de longe e de cartão, que é o colátero. Na verdade, o o a alienação, o gravame é um registro de alienação. A alienação, ela é feita em cima de uma garantia, de um colátero. Não teria um caminho meio que por aí da gente buscar o que que aquele colátero tem? facilitaria, complicaria.

**Manoel Jose De Freitas Neto:** Eh, eu não sei como é que tá ali em cartão, mas teria, né, se essas duas, se esses dois caras tivessem ligados. Mas hoje o a própria DFP ela trata, ela não trata garantia como colado, ela trata uma garantia como entidade própria chamada warrant ali, só num serviço muito específico e até trata Gravames como uma entidade muito própria também ali no banquinho. Então, tipo, o colátero que tá dentro do serviço de colátero é o mesmo e não é o mesmo do que tá na BSP, sabe? tem as mesmas informações,

**Ana Lucia:** Eu lembro que a gente

**Manoel Jose De Freitas Neto:** mas não tem as mesmas de trazer assim por diante.

**Ana Lucia:** teve uma conversa dessa em algum momento quando a gente tava discutindo que entidade a gente usava em cartão de crédito.

  
  

### **00:56:41**

  

**Ana Lucia:** para alguma coisa que eu acho que era alguma coisa referente a esse negócio do Luan Group e tal. Eu tenho impressão que a gente já falou sobre isso, dessa questão dos coláteros serem diferentes e a gente tinha que meio que feito um caminho. Ou eu viajei.

**Manoel Jose De Freitas Neto:** Eu não,

**Ana Lucia:** Eu

**Manoel Jose De Freitas Neto:** eu acho que eu não tava nessa ca não. Eu desconheço isso daí.

**Gabriela Marques:** Nossa, eu não eu não lembro na

**Ana Lucia:** acho que a gente já falou sobre isso. Ou eu tô tendo um dejavu, pode acontecer. Meu cérebro bugando. Uhum.

**Gabriela Marques:** Eu não lembro da gente ter falado no detalhe de desalienação de de

**Ana Lucia:** Não, não de desaleniação,

**Gabriela Marques:** garantia.

**Ana Lucia:** não. Eh, só sobre essa questão da amarração.

**Gabriela Marques:** Ah.

**Ana Lucia:** Tanto que, se eu não me engano, eu não, eu não sei se eu tô falando grosélia. Ô, Anderson, a gente lá naquela ledger,

**Gabriela Marques:** Oi.

**Ana Lucia:** a gente grava a informação do coláter, o ID, alguma coisa? Porque a gente a gente fica ouvindo, né,

**Anderson Goncalves Alves:** Não,

**Ana Lucia:** se o por colateral a gente a gente colocou ah, lembrei, a gente expôs colateral paraa

  
  

### **00:57:55**

  

**Anderson Goncalves Alves:** para poder ouvir os eventos de Grav de Gravame.

**Ana Lucia:** política.

**Anderson Goncalves Alves:** Isso. Isso. A gente escuta quando tem o o Gravame.

**Ana Lucia:** É,

**Anderson Goncalves Alves:** E

**Ana Lucia:** a gente puxa em colateral para ver. É,

**Anderson Goncalves Alves:** aí,

**Ana Lucia:** tem uma política no crio que bate em colátero para ver se o veículo tá gravamado pra gente poder desbloquear o cartão, né?

**Anderson Goncalves Alves:** isso?

**Manoel Jose De Freitas Neto:** Escuta,

**Ana Lucia:** Oh.

**Manoel Jose De Freitas Neto:** tem um evento que é gerado por BFP que a gente foi até funding que fez ali para evitar um para fazer que para avisar que foi gravamado alguma coisa. É, é esse evento que vocês escutando? Porque esse é o mesmo evento que o Colá escuta também.

**Anderson Goncalves Alves:** Não,

**Manoel Jose De Freitas Neto:** Daria para ser alguma coisa aí nesse mundo.

**Anderson Goncalves Alves:** não lembro se é eu mesmo de desse que você falou ou não.

**Manoel Jose De Freitas Neto:** Eu me lembro de alguém de cartão falar falar comigo disso daí. Não sei se foi,

**Anderson Goncalves Alves:** que a

**Manoel Jose De Freitas Neto:** talvez foi o Icilo.

  
  

### **00:58:48**

  

**Eduardo Costa:** Eu lembro que loa tinha a referência do colátero.

**Anderson Goncalves Alves:** gente

**Ana Lucia:** A gente teve essa reunião, a gente abriu um miro

**Anderson Goncalves Alves:** não,

**Ana Lucia:** Eu

**Anderson Goncalves Alves:** eu tô até tô até abrindo aqui a a tabela para pegar as informações que a gente persiste direitinho, mas eu acho que não é. Eu acho que é o de coláteras mesmo que a gente escuta.

**Ana Lucia:** acho que colaterals a gente tá amarrando lá no crio. A gente não criou um driver incrível

**Anderson Goncalves Alves:** Falou, né?

**Eduardo Costa:** é essa consulta a partir do crio,

**Ana Lucia:** para colátero.

**Eduardo Costa:** eh, ao invés para um driver de colateros. Ah, não criou um driver de col não pera aí, agora eu fiquei na dúvida.

**Anderson Goncalves Alves:** Então foi o do

**Eduardo Costa:** Eu ou não criou? Eu lembro. Eu tô começando, tô igual no tô começando a lembrar

**Anderson Goncalves Alves:** Mateus que ele tinha criado para ver a questão do Gravame,

**Eduardo Costa:** de

**Anderson Goncalves Alves:** para ver quantos quantas alienações

**Ana Lucia:** Então,

**Anderson Goncalves Alves:** tinha?

**Ana Lucia:** mas eu acho que isso a gente colocou aquela primeira política no momento de desbloquear o cartão,

**Eduardo Costa:** outra

**Ana Lucia:** eh, a gente colocou na política, eu não lembro se a gente fez alguma coisa que por Luan Fade a gente chega em coláter ou a gente expõe com o láter.

  
  

### **00:59:58**

  

**Ana Lucia:** Eu acho que a gente expôs colátero. Eu acho que o Mateus criou um end point em colateral, que a gente eh consegue fazer a consulta do Gravame para entender se por colátero se o veículo tá alienado ou não. E aí a gente usou esse pante que ele criou e expôs dentro do crio. E a política tá olhando isso para ver se o carro foi alienado ou não.

**Anderson Goncalves Alves:** Tô olhando aqui.

**Ana Lucia:** Era uma API que não existia em

**Eduardo Costa:** É,

**Ana Lucia:** colátero.

**Eduardo Costa:** tá configurado para ser exposto pro crio. Sim, tem um caminho para ir direto em coláteros.

**Ana Lucia:** E eu lembro, Manuel, da gente ter tido essa conversa que você falou de que não é a mesma entidade, etc. e que faltava uma API expondo alguma questão. Mateus foi lá e fez esse iners source em colátero. Eu não sei se esse é o caminho, tá? Eu tô aqui trazendo coisas que minha mente lembra bem vagamente, mas o gravame sendo uma alienação, a alienação sendo feita em cima de um colátero, não será que valeria a gente ver se tem um esforço menor ao redor de coláteral pra gente fazer esse controle de alienação e desalienação?

  
  

### **01:01:21**

  

**Anderson Goncalves Alves:** que eu não sei dizer, né?

**Eduardo Costa:** É, esse componente ele vai precisar conhecer contratos, conhecer contratos que receber mãe ou não, e também saber o que é um cartão de crédito se integrar isso aí.

**Ana Lucia:** é que são produtos são produtos garantidos por aquela aliena por aquele por aquela garantia, né? Você precisa saber essa garantia tem quais produtos pendurados? tem um empréstimo, tem um cartão ativo.

**Gabriela Marques:** É isso.

**Ana Lucia:** E aí, se você tiver produtos ativos eh em cima daquela garantia, você não pode desalienar, porque os produtos estão ativos. tem um pré-requisito anterior dessa desalienação, que é a aquitação ou encerramento dos produtos para você poder desalienar, né?

**Anderson Goncalves Alves:** Так.

**Gabriela Marques:** É o caminho ideal deveria ser cliente com CCB mãe ativa não baixa Gravame, independente se ele tem alguma coisa a dever ainda com acreditas e cliente elegível ou não para pedir baixa do Gravam. via um auto serviço. Co?

**Ana Lucia:** Então, o que eu não sei se faz sentido minha provocação, tá? Minha provocação é se a solução é olhar para CCB mãe é olhar pra garantia. Na verdade, a garantia ela, a CCB mãe, ela é o contrato mãe de alienação de uma garantia. A gente pode olhar pro contrato para para garantia.

  
  

### **01:03:13**

  

**Gabriela Marques:** Mas como que você vai olhar paraa garantia se quem define a a validade da garantia é a CCB mãe? Porque se a CCB mãe vence você e e o cliente não tem obrigação com acreditas, você deveria automaticamente baixar o gravame dele. Tipo, a garantia não tem a a garantia não tem vencimento. Você poderia deixar alienada eternamente lá no no Detran. Quem vai dizer e o por quanto tempo essa garantia fica alienada é a CCB mãe e os produtos que estão amarrados ali a ela, que é CCP filhote, né, auto equity, cartão de crédito, sei lá, alguma outra coisa que a gente queira fazer ou eu não tô entendendo. sua ideia.

**Ana Lucia:** esteja entendendo muito minha ideia, Gabi, mas é que para mim a CCB mãe, ela é quase um equivalente de da garantia, né, no final do dia.

**Gabriela Marques:** Mas eu Mas se você

**Ana Lucia:** A CCB mãe tem uma data,

**Gabriela Marques:** olha,

**Ana Lucia:** eu também posso ter uma data na garantia falando que aquela garantia está alienada até data tal,

**Gabriela Marques:** pode,

**Ana Lucia:** a menos que o cliente peça a desalienação,

**Gabriela Marques:** pode Aí essa data você busca da CCB

**Ana Lucia:** entendeu isso?

**Gabriela Marques:** mãe? Pode sim.

**Ana Lucia:** Não sei de novo se eu tô falando grandes groselhas de novo.

  
  

### **01:05:14**

  

**Ana Lucia:** Sentei o bom de andando, sei na janelinha, mas é só para arejar mais alguma ideia, não sei se pode facilitar ou complica aí a vida na ideia dos meninos, tá?

**Gabriela Marques:** Será Sì.

**Ana Lucia:** Mas eu acho que a gente a gente se se guiar por pelo conceito da garantia, ao invés de um contrato, que entre aspas é um documento com número, sabe? Porque a CCB mãe,

**Gabriela Marques:** Eh,

**Ana Lucia:** ela em algum momento vai poder ser recriada?

**Gabriela Marques:** ela pode ser editada,

**Ana Lucia:** Pode, né?

**Gabriela Marques:** pode.

**Ana Lucia:** Ela pode ter um aditamento que amplia o prazo dela,

**Gabriela Marques:** Você Pode,

**Ana Lucia:** não

**Gabriela Marques:** não pode. E aí a garantia ela é automaticamente estendida também.

**Ana Lucia:** É porque se a gente fica se olhando para receber mãe, a gente vai ter esse problema de ficar olhando aditivo, várias dessas coisas, né? Então, eh, vai ter esse esse aditivo de extensão de prazo que vai aditar a CCB mãe. Se eu só tô olhando para CCB mãe e não tô olhando, que na verdade não é a CCB mãe, mas a garantia, ela tá presa comigo por X período, pode ser um controle frágil, né?

**Gabriela Marques:** Eh, provocação aqui um pouco agressiva. Será que a gente consegue ter uma resposta para isso até amanhã, final do dia?

  
  

### **01:06:48**

  

**Gabriela Marques:** Porque eu eu confesso que eu tô bem preocupada com esse rollout de CCB mãe e consequentemente com um cartão de crédito, né? A gente tá a gente tá sem volume. A gente tava com um problema lá da emissão da CCB para quitar fatura. A princípio superamos. Não seria mais um blocker pra gente aumentar a quantidade de cartões na rua. Agora nos deparamos com essa questão da desalienação. Eu acho que a gente precisa rapidamente ter uma solução. E aí eu não vejo problema nenhum de ser curtíssimo prazo para depois a gente trabalhar no médio e longo prazo. A gente senta e alinha os riscos do curtíssimo prazo. Eu gostaria que a gente fizesse isso rápido.

**Ana Lucia:** Yeah.

**Manoel Jose De Freitas Neto:** Eu eu queria antes da gente antes eu vou passar pro Edu essa parte de de prazo, mas eu tava olhando aqui, eu tava até conversando com o Edu, que teoricamente essa questão do do da tentação do Lups e do da deselimenação deveria ter funcionado. Aí Gabi, você falou que teve um cara que quitou 15 dias. Quanto que foi? Por quanto que foi isso? Mas para para eu queria muito ver o por que isso não funcionou, sabe?

  
  

### **01:08:07**

  

**Manoel Jose De Freitas Neto:** Porque teoricamente isso, pelo que a gente já viu, viu aqui, era para ter funcionado, porque às vezes eu acho que a gente tá falando aqui de muita coisa, de algo que já deveria estar funcionando hoje, só que a gente sabe que a gente tem alguns problemas de que recebe cliente que fala que não quitou e não desalienou, mas por conta de algum bug que a gente tem na nossa estrutura.

**Anderson Goncalves Alves:** Mas ô Manu, nesse caso eu se não sei se eu entendi, mas na realidade a desalienação ela funcionou. Olha o que eu entendi. É o contrário. Ela funcionou,

**Manoel Jose De Freitas Neto:** Ah.

**Anderson Goncalves Alves:** mas ela não deveria ter funcionado. Esse é o problema. Ela não poderia ter funcionado, entendeu?

**Manoel Jose De Freitas Neto:** M.

**Anderson Goncalves Alves:** Porque esse cliente era um cliente que ele ele ele tinha cartão de assim Ele estava

**Ana Lucia:** M.

**Anderson Goncalves Alves:** provado, tava tudo pronto para ele usar o cartão de crédito. Ele só não ativou. Essa foi a nossa sorte, porque ele não ativou o cartão de crédito. Aí a gente teve que pausar lá a linha de crédito dele por conta da garantia que não tinha mais.

  
  

### **01:09:14**

  

**Anderson Goncalves Alves:** Então foi o inverso, não deveria ter acontecido

**Manoel Jose De Freitas Neto:** Então, o problema tá no automático, tá?

**Anderson Goncalves Alves:** isso.

**Manoel Jose De Freitas Neto:** Poxa, quando a gente queria achar um bug, a gente não achou, né, cara? Que droga.

**Anderson Goncalves Alves:** Pois é,

**Manoel Jose De Freitas Neto:** Вот.

**Anderson Goncalves Alves:** justo nesse momento, né? M.

**Ana Lucia:** Gente, eu tava na rua, o motorista do Ber falando pelos cotovelos, tentando ignorar ele, conversando com vocês. Eu não sei se deu para entender o que eu falei, tá? Mas eh o eu realmente acho muito, eu particularmente acho muito frágil o controle por CCB. Tem duas coisas na minha cabeça que acontecem na CCB mãe, tá? tem uma abertura de limite de crédito. Esse limite de crédito, ele pode ser aumentado ou baixado ao longo da existência daquele negócio, daquele agrupamento. E a gente já passou por isso, top, o a fatura do cartão quando não é paga e etc. Tudo isso vai majorando esse limite. Então você e aí a gente já tava com esse problema lá. que a gente fica olhando para um negócio que é um contrato, que é um número e um documento, e não necessariamente o conceito de controle de limite de crédito.

  
  

### **01:10:40**

  

**Ana Lucia:** Eu acho que aqui é a mesma coisa, entre aspas, na minha cabeça. Eh, a CCB mãe, ela é um documento, mas no final que que a gente tá controlando ali é a alienação daquela garantia. A garantia é um colátero. Hoje o colátero não tem uma data, entre aspas de vencimento desse colátero, né? Mas eu acho que seria isso. E ao longo da vida dos contratos vai ter essa extensão de período pelo qual, e tem uma outra coisa que é isso, esta garantia ela garante n produtos que até então eram n loans. É que com o cartão a gente tem o cartão que não é uma lã que tá garantida também por por esse colátero, sabe? Me parece que é uma questão de gestão de colátero mesmo aqui.

**Eduardo Costa:** Eh, acho que sobre colocar mais responsabilidade dentro de colatras, a gente precisa conversar e estudar, porque hoje coláteras é um componente bem problemático, seja em estrutura, seja em falta de dono, falta de, sei lá, Yeah. de várias coisas assim. Eh, mas a gente tem que revisar ele como um todo. E eu fico um pouco preocupado de a gente ter um tempo muito curto para tomar uma decisão e e e colocar algo, sabe, mais estrutural, porque fazer algo em colátero já é partir para uma solução não de curto prazo.

  
  

### **01:12:20**

  

**Eduardo Costa:** É meio que guisando que esse é o caminho para onde a gente quer ir. Eh, não sei como a gente já vai ter que colocar uma regra lá nesse componente intermediador da BSP, acho que a gente tem que dosar os dois caminhos de ou esse componente intermediador aí, ele vai precisar ter mais coisas porque a gente precisa até hoje de curtíssimo prazo, ou realmente a gente vai ter que acelerar nessas discussões aí para tentar achar um caminho melhor? Eu acho que independente do caminho, tem uma coisa que me preocupa muito é sobre quem vai fazer essa iniciativa. Porque muito do contexto, por exemplo, da parte de contexto que seria banking, que a Miriam disse que hoje o time não consegue absorver, eh não sei se o time que hoje tá mais próximo de coláteros conseguiria absorver, etc. A gente falou sobre ideia de cartões, fazer isso pode ser um problema porque é algo bem sensível, mas eh enfim, eu acho que a gente vai ter que mesmo sair com duas opções. E acho que uma das opções é é o que a Miram não quer seguir, que é sujar mais o banking, que eu acho que é o de curtíssimo prazo, curto curto curto prazo. E se vale a pena a gente, sei lá, investir dias, uma semana para fazer algo mais estruturante. Eh, eu não consigo dar a resposta agora.

  
  

### **01:13:41**

  

**Eduardo Costa:** Acho que a gente precisa falar melhor amanhã. E eu com Manuel e talvez mais pessoas.

**Miriam Komatsu:** Eh, eu não me oponho às emergências. Tem situação que a gente precisa atender desde que a gente tem acordos, porque uma preocupação maior de quem vai fazer é quem vai dar manutenção nisso, porque mora lá em banking, aí amanhã vem, chega um ticket aqui, ó, eu preciso dar fazer um teste em stage. Não tá funcionando. Não fomos nem nós que enfiamos o trem lá. a gente vai caçar quem é o responsável num contexto dividido como esse. E esse esse negócio ele tem um potencial de virar o 3040. Lembrando, 30 40 não é escopa de banking, está aqui porque não é de ninguém mais. E a gente passa 15 dias do mês corrigindo erros de outras aplicações que não são nossas para emitir um relatório que não deveria ser de nossa responsabilidade. Então assim, nasce pequeno numa emergência, daqui a pouco a gente perdeu o controle e ninguém mais tem histórico. Kom.

**Ana Lucia:** que eu ia falar aqui? Claramente a gente não sabe o que que deveria ser em termos de solução definitiva. Temos muitas ideias, mas a gente precisa de tempo. Qualquer coisa que a gente faça aqui vai ser uma solução intermediária, principalmente no desafio aí corrida do que a gente tem aí.

  
  

### **01:15:11**

  

**Ana Lucia:** Aqui, Edu, eu não sei se eu concordo, não sei, tá? pra gente pensar mesmo. Eh, ah, então a banking já tá ali, vamos mexer em banking porque colátero não deveria nem existir. Eu acho mais fácil lá na frente a gente sentar e rever o relacionamento entreet colateral, que deveria ser a mesma coisa no final do dia, um acet deveria ser promovido a um colátero, blá blá lá. e a gente não esquecer das coisas que a gente colocou, porque ácidete colátero são coisas que na hora que a gente sentar para revisitar, tem que revisitar. Acho que tem menos chance da gente deixar isso pendurado do que isso ir para dentro de banking e um dia quando a gente tiver discutindo outras coisas de cidrar que esse negócio ficou pendurado lá dentro, sabe? Eh, e tirar. Eu não sei. A gente, eu acho que vai ter que sentar e ver mesmo.

**Eduardo Costa:** A gente vai ter que considerar esforço, porque, por exemplo, fazer algo em coláteras vai ser bem mais esforço do que expandir o que tem hoje em BSP, porque Coláteros vai precisar conhecer muitos contextos ali de contrato, de CCB e etc. Alguns desses contextos que hoje bem quem já conhece parcialmente. Eh, talvez a gente tenha que escolher isso mesmo, qual dos dois surgir, sabendo que ambas as soluções vão ser as finais.

  
  

### **01:16:37**

  

**Eduardo Costa:** Mas fala aí, Manuel.

**Manoel Jose De Freitas Neto:** Pô, pior que eu ia com eu eu só vou falar o que você falou também, que é que a gente tava comentando, que além disso o Colateros é um serviço meio esquecido e sem dono hoje que não foi passado para ninguém. Antes era de colar, a era de

**Ana Lucia:** É de l, gente.

**Manoel Jose De Freitas Neto:** luda.

**Ana Lucia:** É de l esse negócio. Quando a gente fala que colátero não tem dono, a gente definiu algumas

**Manoel Jose De Freitas Neto:** Mas eu eu entendo isso aí que você tá falando, na Lua, mas nunca foi passado oficialmente pra Lua tomar conta e até hoje ainda quem toma conta é o time de collection, sabe? Aí meio que fica nesse para cá para lá e e o o serviço não tem evolução há muito tempo. Impressível. evolução também ali dentro. E realmente ninguém tá tomando

**Ana Lucia:** Mas isso é uma informação nova para mim,

**Manoel Jose De Freitas Neto:** conta.

**Ana Lucia:** tá? Eu tinha um acordo já tem mais de um ano que esse negócio tinha saído de collections e tinha ido para Lô. Então assim,

**Eduardo Costa:** Acho que ele saiu e não perdeu para ninguém no meio do caminho.

  
  

### **01:17:44**

  

**Ana Lucia:** não,

**Manoel Jose De Freitas Neto:** Eu

**Ana Lucia:** assim, o combinado era sair de collections ir para L. Tinha destino, tinha combinado, tinha data, tinha tudo. nos perdemos no meio do

**Manoel Jose De Freitas Neto:** eu e eu não sabia que tinha data que tinha Yeah.

**Ana Lucia:** caminho.

**Manoel Jose De Freitas Neto:** nada disso, mas tá bom.

**Ana Lucia:** Mas eu acho que de novo, gente, a gente vai ter que ser um tanto quanto prático aqui. A gente vai ter que achar o meio do caminho e o meio do caminho vai ser uma coisa não ideal em algum lugar que seja menos pior, pra gente ganhar tempo para discutir o ideal, infelizmente.

**Manoel Jose De Freitas Neto:** Ó, na, fala isso indo nessa linha que você tá falando para resolver o problema que a gente teve com esse cliente, se acontecer alguma alguma outra vez esse serviço, esse puxadinho que da BFP que existe, que existe aqui em LOA em em NTEC, ele já existe há muito tempo e ele já funciona muito bem. Tanto que funcionou. Se a gente colocar ali uma requisição para para ele conhecer cartão de crédito no meio desse fluxo, que ele já faz algumas requisições antes de mandar para BSP, já seria uma solução de de curtíssimo prazo, resolveria bem rápido e que resolveria essa questão de que barraria o barraria o cara se ele tiver algum cartão de crédito.

  
  

### **01:19:23**

  

**Manoel Jose De Freitas Neto:** Mas aqui eu tô só chutando que eu só tô só falando que assim não é a melhor solução, evidentemente.

**Gabriela Marques:** É, eu acho que tem que sentar agora e desenhar, né? De repente desenhar dois caminhos, um caminho mais simples, mais rápido e uma solução mais definitiva. E vê se vale a pena fazer primeiro o mais simples. E a gente tira no curtíssimo prazo esse negócio da frente ou dependendo do quão complexo é a solução definitiva, já vai direto nela. E aí eu e na lua aqui vamos ter que fazer os alinhamentos ali com o Sérgio, Babel, Lucas, porque impacta tanto o cartão quanto o CCB mãe, né? Uma coisa puxa a outra. Quanto a gente não tiver com isso desenhado, a gente não consegue aumentar nenhum rollout e nem outro.

**Ana Lucia:** Eu eu entrei, não sei se vocês já tinham combinado próximos passos, é assim, da estabelecido o cenário que existe aqui, temos que se sentar, desenhar e entender os caminhos,

**Gabriela Marques:** Mhm.

**Ana Lucia:** né? Quando é que a gente volta com cenários? Como é que a gente faz?

**Gabriela Marques:** A minha proposta foi amanhã, né? Eu não sei se

**Ana Lucia:** Achou ousado. Achou ousado. Seu frase. Um dia pra gente pensar nisso aí,

  
  

### **01:21:05**

  

**Gabriela Marques:** Eu

**Ana Lucia:** eu acho pouco tempo. Não sei, meninos, que que vocês acham, quanto tempo vocês acham que vocês precisam aqui também sabendo da situação como um todo. Да.

**Manoel Jose De Freitas Neto:** Vou deixar essa então.

**Gabriela Marques:** posso dar uma sugestão?

**Eduardo Costa:** Угуm.

**Gabriela Marques:** Eh, o comitê de cartão de crédito é dia 29, eh, daqui uma semana, quarta da semana que vem. Eu acho que seria muito legal se no comitê a gente conseguisse levar essa questão do rollout de uma forma mais estruturada e mais robusta do que a gente levou no comitê passado. E daí e pra gente conseguir fazer isso, a gente já deveria ter essa solução desenhada e alinhada ali com todo mundo, né? Não pronta. Acho que o prazo é super curto, uma semana para pensar e executar, mas minimamente no comitê de quarta a gente ia conseguir passar uma mensagem mais sólida. Sabe que você acha, Anal?

**Ana Lucia:** e desenhar e executar. Você diz até corta.

**Gabriela Marques:** Não,

**Ana Lucia:** Ah, tá.

**Gabriela Marques:** não, não executar,

**Ana Lucia:** Não, só da gente

**Gabriela Marques:** mas desenhar. E pelo menos no comitê a gente fala: "Olha, o rolout tá parado por primeiro foi isso,

**Ana Lucia:** também.

  
  

### **01:22:41**

  

**Gabriela Marques:** depois foi essa questão da desalienação. O que estamos fazendo?" Isso, encontramos o problema, a solução é tal, quando fica pronto, tal data. Time de formalização, OK, VB, OK, já alinhamos com todo mundo. A partir do dia tal, a gente abre a porteira.

**Ana Lucia:** Ah, eu ia sugerir a gente voltar. Bom, primeiro eu tinha feito uma pergunta pr os meninos, o Edu ia falar. Edu, antes de eu atropelar de novo, fala aí quando, quanto tempo você acha.

**Eduardo Costa:** Acho que se acho que assim o a todas as respostas eh ter isso até sexta-feira, mas a gente pode ter algum talvez uma conversa na quinta, só para ver se a gente não tá muito distante, sabe? Então, a gente tem aí amanhã e na quinta para restudar e já propor um primeiro cenário, mas eu acho que a gente não deveria passar de sexta para seguir esse plano da Gabi aí de na semana que vem ter algo mais estruturado para compartilhar. Ja.

**Ana Lucia:** Uhum. Concordo. M.

**Anderson Goncalves Alves:** É, mas uma dúvida, não fica ruim a gente ficar sem o rollout de cartão até semana que vem. Não vale a pena a gente pelo menos tentar, eu sei que é ruim, mas pelo menos tentar colocar alguma coisa para evitar que que essas aliena que essas desalineações aconteçam, pelo menos até a gente ter uma decisão mais eh uma decisão melhor do que fazer, porque senão a gente vai ficar mais duas semanas praticamente sem ofertar cartão.

  
  

### **01:24:19**

  

**Ana Lucia:** Quantos cartões a gente tem nesse momento e quantos deles estão desbloqueados?

**Anderson Goncalves Alves:** No total são 14 cartões que a gente tem.

**Ana Lucia:** Não é nada. O que tá me preocupando é volume para teste de fatura. A gente só teve dois cenários. o do Massuk de um cliente. Eh, e esse é outro ponto que a gente precisava de mais volume em produção para para testar.

**Anderson Goncalves Alves:** Agora no dia 25 a gente vai ter a oportunidade de testar novamente se a cliente não pagar.

**Ana Lucia:** É, eu iria no conta, Gabi, talvez eh levando os riscos, óbvio, que estão envolvidos aqui e limitar. Chegou num determinado quantidade de cartões, a gente fecha tipo 50. Eu acho que a gente deveria ter uns 50 cartões, independente de coisas a e os riscos aí pra gente ter volume para estressar os cenários que tm que ser estressados, tá?

**Gabriela Marques:** O risco que a gente corre é esse de baixar o Gravame e o cliente ter cartão na rua.

**Ana Lucia:** Mas num volume pequeno ou num ticket baixo,

**Gabriela Marques:** Mas a gente é,

**Ana Lucia:** não sei, entendeu?

**Gabriela Marques:** a gente pode puxar amanhã a Raquel, o o André, eh, Mazuk, os Web. Eu posso puxar um alinhamento amanhã e a gente fala sobre isso, não tem problema.

  
  

### **01:25:58**

  

**Manoel Jose De Freitas Neto:** Mas é eh sobre isso daí ali, né? Eu acho que para resolver essa questão, é o que eu falei, se a gente pegar esse componente que que existe da BSP e fazer ele conhecer ali em cartões para ver antes de dizer que antes de dizer para para baixar ou não que ele foi em cartões, ele verificar que tem cartão esse aquele a gente tira esse risco praticamente porque isso daí é um processo automatizado. né? Ele, esse cara, esse componente, esse componente só não conhece, mas já conhece toda, toda a infraestrutura.

**Ana Lucia:** Eu acho que são cenários, Manuel. Eu acho que aí vai ter que sentar você do Anderson. Vejam se tem mais alguém com algum noal que vocês achem. irrelevante para vocês terem essa conversa. Se vocês acharem que eu ajudo em alguma conversa, me coloquem como opcional. Se vocês acharem que eu atrapalho, não me coloquem na conversa, porque às vezes também eu atrapalho, tá ligado? E e a gente coloca prós e contras lado a lado de cada coisa e a gente toma uma decisão em conjunto aí se precisar, entendeu? Mas no paralelo eu concordo com o Anderson.

**Gabriela Marques:** Mas eu posso posso?

**Ana Lucia:** Aí, Gabi, se você precisar de ajuda, eu possoar ali também com com Rômulo e afins pra gente pelo

  
  

### **01:27:35**

  

**Gabriela Marques:** Uhum.

**Ana Lucia:** menos deixar o fluxo ligado até bater 50 cartões, sabendo que desses 50 não são os 50 que não vão pagar a fatura,

**Gabriela Marques:** Eu

**Ana Lucia:** não vão ser os 50 que eh vai ter que baixar gravame rápido. A gente vai acabar assumindo alguns riscos, entendeu?

**Gabriela Marques:** vou fazer o seguinte, eu tenho um one com o Mazuk. Amanhã eu levo esse tema para ele.

**Ana Lucia:** Não tá de fé.

**Gabriela Marques:** Ah, eu não sei que que ele tá. Eu levo esse tema para ele e aí eu alinhando com ele na quinta de manhã a gente puxa um horário com Rômulo, com os Vbel, com a Raquel de formalização para poder fazer essa proposta dos 50 cartões, sabendo do risco que a gente tem, se eventualmente tiver um caso de uso que seja exceção, pode ser que tenhamos gravames sendo baixados com um cartão estão sendo utilizado e faturas em aberto. Aí é um risco que a gente vai correr. Mas pode ser também que a solução que a gente tá propondo já esteja pronta antes do cliente ter o gravame baixado,

**Ana Lucia:** Já aconteceu alguma coisa?

**Gabriela Marques:** entendeu? Sim.

**Ana Lucia:** Sim,

**Gabriela Marques:** É um risco que assim não dá para mensurar.

**Ana Lucia:** nesse momento não dá.

  
  

### **01:29:06**

  

**Ana Lucia:** Eh, acho que a gente tem que mensurar o pior cenário de assim metade disso aí precisar baixar gravam. Acho que é o pior cenário. Ainda assim, 25, pessoal tá gastando R$ 100 no

**Gabriela Marques:** É, e estamos falando de um risco de fatura,

**Ana Lucia:** cartão.

**Gabriela Marques:** não de CCB, porque o Gravame só vai ser baixado se todas as CCBs tiverem sido quitadas. Então é um risco de ter uma fatura ou mais de compras parcelado em aberto, não é um volume.

**Ana Lucia:** É, é também.

**Gabriela Marques:** Beleza, fechado. Então nos reunimos novamente na quinta, né? Eu vou puxar a agenda pra gente falar de novo sobre o tema e na sexta-feira é o nosso target, né, para poder ter alguma solução mais definida pra gente conseguir Yeah. levar ali na quarta pro Sérgio. Certo?

**Ana Lucia:** Quem tá final do dia?

**Gabriela Marques:** É isso.

**Ana Lucia:** Aí, vou atropelar nosso ano ali umas 5 horas

**Gabriela Marques:** Isso.

**Ana Lucia:** que aí eu remarco meu não é do pelo menos eu e ele a gente já tá

**Gabriela Marques:** Eu já vou puxar para cinco,

**Ana Lucia:** ali.

**Gabriela Marques:** então. Nem eu li a agenda de ninguém.

**Ana Lucia:** Eu sei que tá todo mundo preocupado com essa questão depois quem vai manter, quem vai fazer, mas vamos viver um dia de cada vez, senão a gente fica tudo doido. Vamos primeiro tentar descobrir quais são as soluções, depois a gente sof com a próxima parte, entendeu?

**Gabriela Marques:** Beleza.

**Eduardo Costa:** Boa. Fechado.

**Ana Lucia:** Essa agenda aqui tinha começado 4 horas, quatro

**Gabriela Marques:** Uhum. Não.

**Ana Lucia:** pouco.

**Anderson Goncalves Alves:** E era 30 minutos.

**Gabriela Marques:** Nossa,

**Eduardo Costa:** 4:30.

**Gabriela Marques:** começou 4:30.

**Anderson Goncalves Alves:** E era 30 minutos

**Ana Lucia:** Eu entrei,

**Anderson Goncalves Alves:** só.

**Ana Lucia:** ela já tinha acabado para

**Gabriela Marques:** Meu Deus. Que bom.

**Ana Lucia:** tá bom.

**Gabriela Marques:** Fechou. Já puxei a agenda.

**Eduardo Costa:** Da.

**Ana Lucia:** Beleza,

**Eduardo Costa:** Co?

**Ana Lucia:** gente. Valeu. Beijo. Tchau.

**Gabriela Marques:** Valeu, beijinhos. M.

**Manoel Jose De Freitas Neto:** Valeu,

  
  

### **A transcrição foi encerrada após 01:31:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr