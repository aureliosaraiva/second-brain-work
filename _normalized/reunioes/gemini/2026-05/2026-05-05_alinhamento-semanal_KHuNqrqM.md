---
title: Alinhamento Semanal
date: 2026-05-05
datetime_madrid: "2026-05-05 16:08"
datetime_brt: "2026-05-05 11:08"
source: gemini-meet-notes
drive_id: 1ZNGEEUgL-mR-nqo1vY0z3B9vdOL34tc3WyeKHuNqrqM
drive_url: "https://docs.google.com/document/d/1ZNGEEUgL-mR-nqo1vY0z3B9vdOL34tc3WyeKHuNqrqM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: ana.lucia@creditas.com
language: null
guests: [Alexandre Santos, Ana Lucia, Anderson Goncalves Alves, André Paz, Aurelio Saraiva, Eduardo Costa, Rodrigo Silva De Carvalho, Sergio Orugian Scudelari Telles]
absent: [Leandro Zacarias]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-05_alinhamento-semanal/gemini-KHuNqrqM.md
raw_id: reu-2026-05-05-alinhamento-semanal
---

# Alinhamento Semanal

## Resumo

Reunião abordou atualizações de cartões, desafios em contratos e estratégias de inteligência artificial.

**Status do Cartão Crédito**
Cartão está operacional com funcionalidades básicas, embora testes com empréstimos enfrentem dificuldades técnicas. Estrutura de CCB mãe e filhote foi definida para escalar operações.

**Gargalo no Contracts**
Componente de contratos é o principal gargalo para suportar a esteira de auto equity. Equipe deve ser reforçada para viabilizar as entregas necessárias.

**Estratégia de IA**
Liderança planeja explorar IA para otimizar processos e criar produtos separados de RH tech. Canal de discussão foi estabelecido para disseminar conhecimento técnico.

## Detalhes

- **Atualizações sobre a Tabela V4 e o Shadow Molde**: A V4 da tabela foi carregada durante a noite, e o Shadow Molde está planejado para o dia seguinte. Ana Lucia incentivou os participantes a adicionarem tópicos relevantes à agenda, mencionando que a reunião não havia ocorrido por cerca de duas semanas devido a desafios com o cartão e um feriado.
  - **Questões de Acesso e Tópicos Críticos**: Eduardo Costa e Aurelio Saraiva solicitaram acesso à agenda, e Ana Lucia se desculpou, pensando que o acesso já estava disponível para todos os listados. Ana Lucia abriu espaço para a discussão de qualquer tema super crítico que os participantes gostariam de apresentar, especialmente considerando o hiato de duas semanas nas reuniões, mas não houve tópicos urgentes imediatos.
  - **Atualização do Status do Cartão de Crédito**: Um cartão limpo ("clean"), sem empréstimo ou garantia vinculada, foi emitido em 27 de maio, sendo a primeira compra uma coxinha. O produto ainda tem funcionalidades básicas, como compra e transação, mas falta a parte de fatura (revisão e pagamento) e contestação de compra.
  - **Funcionalidades Atuais e Desafios do Cartão**: As funcionalidades existentes incluem bloqueio temporário do cartão e auto serviço para redução de limite. O principal objetivo de cumprimento foi a emissão do cartão, mas o maior desafio é a dificuldade em obter testadores de "family and friends" para o produto principal, que combina empréstimo e cartão. A ideia de longo prazo é que o pagamento do empréstimo aumente o limite global de crédito do cartão.
  - **Preocupações com a Estrutura de CCBs e Arraste**: Ana Lucia expressou preocupação com a questão do arranjo de Cédulas de Crédito Bancário (CCBs) e o risco de soluções provisórias ("gambiarrando demais") para fazer o produto funcionar. Foi discutida a necessidade de revisar a marcação de CCBs e empréstimos ("loans") para diferenciar se são \*first loan\*, \*top up\*, ou geradas por não pagamento de fatura. A questão do cartão acelerou a discussão sobre um novo arranjo de CCBs, envolvendo uma CCB mãe de abertura de crédito e CCBs filhotes para alterações de condição.
  - **Implicações do Novo Arranjo de CCBs na Auto Equity**: A expectativa de negócio é que, até o final de junho, todas as operações de \*auto equity\* elegíveis saiam com um cartão de crédito. As operações não elegíveis a cartão, ou todas as operações de \*auto equity\*, devem sair com a nova estrutura de CCB mãe/filhote, pois espera-se que isso facilite os \*topups\*. A adoção da nova estrutura de CCBs em \*auto equity\* é um desafio separado, mas interligado, ao projeto do cartão.
  - **Gargalo no Suporte a Contratos (Contracts)**: Aurelio Saraiva e Eduardo Costa concordaram que o gargalo principal não é a nova esteira de \*auto equity\* nem o cartão de crédito, mas sim o componente de \*contracts\*. O \*contracts\* precisa ser evoluído para suportar todos os casos de uso (\*use cases\*) de \*auto equity\*, como \*per loan\*, cliente ouro, cliente com dívida, e diversas combinações de templates de contrato. Eduardo Costa mencionou que a evolução do \*contracts\* foi planejada para ocorrer até o final de maio ou início de junho.
  - **Necessidade de Acompanhamento do Time de Contracts**: Aurelio Saraiva sugeriu agendar uma reunião com o time de \*contracts\*, incluindo Gabi Maçã (se não estiver de férias), para avaliar a necessidade de reforço da equipe devido à grande demanda. Ana Lucia concordou em agendar uma conversa durante a semana para organizar o plano de ação, pois o prazo de dois meses para a implementação em toda a esteira de \*auto equity\* é curto. Foi sugerido que alguém do time de Catel ou Collections poderia ser cedido para ajudar a aumentar a capacidade de \*contracts\*.
  - **Status Incompleto do Cartão de Crédito e Desafio do Teste com Empréstimo**: Ana Lucia reiterou que o cartão de crédito não está totalmente pronto, apesar de haver três cartões em circulação. Ainda estão em desenvolvimento a revisão da fatura, que inclui o pré-cálculo da oferta de \*auto equity\* em caso de não pagamento, e a contestação de compra. O teste do cartão combinado com o empréstimo (\*first loan\*) está em dificuldade devido à baixa adesão de \*family and friends\*.
  - **Dificuldades no Caso de Teste de First Loan (Massuk)**: O único teste de \*first loan\* com cartão, realizado por Massuk, não funcionou 100%, pois o contrato não foi cedido, o \*rating\* não foi calculado, e o contrato não apareceu na área de gestão de empréstimo. Aurelio Saraiva questionou a possibilidade de aumentar a adesão aos testes isentando custos após o pagamento, mas Ana Lucia explicou que o teste deve ser completo, incluindo etapas como o registro de garantia (\*gravame\*) e a cessão do contrato.
  - **Acompanhamento e Resolução de Pendências do Caso Massuk**: Ana Lucia solicitou que o grupo (incluindo Alexandre Santos, Rodrigo Silva De Carvalho e Anderson Goncalves Alves) valide como o contrato do Massuk está sendo visualizado no aplicativo e nos sistemas internos (\*service\* e \*back-end\*), reforçando que a estrutura de CCBs e o disparo para empréstimo foram alterados. Uma reunião sobre \*contracts\* com Aurelio Saraiva será agendada, e o grupo será atualizado sobre a discussão da validação de dados bancários.
  - **Atualizações sobre a Netrin e Validação de Dados Bancários**: Rodrigo Silva De Carvalho informou que o tópico Netrin está avançando em várias frentes, incluindo a avaliação da TU sobre o \*driver\*. A Netrin relatou que a maioria dos incidentes recentes estava ligada a instabilidades no \*back-end\* e que o \*downtime\* diminuiu consideravelmente. A única frente que não avançou é a revisão da jornada de \*fallback\*.
  - **Discussão sobre o Domínio de Validação de Dados Bancários**: A validação de dados bancários, atualmente no \*driver\* e condicionada à ferramenta da TU, será discutida em uma reunião subsequente para definir quem seria o responsável por este domínio, sendo \*contracts\* uma das possibilidades. Rodrigo Silva De Carvalho se comprometeu a agendar esta discussão com Aurelio Saraiva, Eduardo Costa, Ronaldo e outros.
  - **Nova Estratégia de HR Tech (Soluções para RHs)**: Ana Lucia compartilhou que a nova estratégia é criar uma frente de HR Tech, visando soluções para RHs, operando como uma startup apartada da Creditas. A ideia é que essa HR Tech gere \*leads\* para os produtos principais de empréstimo da Creditas no futuro, utilizando IA e possivelmente com um aplicativo separado.
  - **Desafios Regulatórios e de Infraestrutura para Antecipação e Cartão Benefício**: Ana Lucia expressou preocupação com os produtos de antecipação e cartão de benefícios, que são produtos da SCD e, portanto, regulados. O Cartão de Benefícios enfrenta um problema regulatório, pois precisa migrar da trilha pré-pago para a trilha \*voucher\* em um curto prazo. A processadora atual, Orbital, provavelmente será substituída devido a questões operacionais.
  - **Planos de Migração e Estrutura da Equipe HR Tech**: Será necessário um movimento rápido para migrar o Cartão de Benefícios para novos fornecedores, o que exige o aumento da equipe de engenharia de dois para quatro desenvolvedores para focar na migração. A expectativa é que o novo produto de antecipação opere através da \*fintech\* securitizadora, e o Cartão de Crédito já foi implementado via \*fintech\*.
  - **Convite para Estudar Métricas e Processos de Times de IA**: Ana Lucia incentivou o grupo a dedicar tempo para estudar métricas e formatos de trabalho de times que utilizam Inteligência Artificial (IA). Foi observado que algumas empresas maduras com IA têm desconstruído processos tradicionais, como o uso de JIRA ou Daily Stand-ups.
  - **Disseminação do Conhecimento sobre IA e Brainstorm Presencial**: Foi criado um canal para lideranças para discutir temas relevantes de IA, motivado por uma conversa sobre métricas. Aurelio Saraiva sugeriu uma sessão presencial de \*brainstorm\* para discutir ideias de IA nos processos. Ana Lucia se ofereceu para ajudar a organizar o encontro, sugerindo o uso de IA no \*Catel\* como ponto de partida para a discussão.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=W3ixfUCykttYmb_o3bb2DxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
