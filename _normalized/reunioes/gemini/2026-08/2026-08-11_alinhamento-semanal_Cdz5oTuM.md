---
title: Alinhamento Semanal
date: 2026-08-11
datetime_madrid: "2026-08-11 16:05"
datetime_brt: "2026-08-11 11:05"
source: gemini-meet-notes
drive_id: 1ZnQ6uyHO9mnSPViGxrt201upV-JBBZ45bdVCdz5oTuM
drive_url: "https://docs.google.com/document/d/1ZnQ6uyHO9mnSPViGxrt201upV-JBBZ45bdVCdz5oTuM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: ana.lucia@creditas.com
language: null
guests: [Ana Lucia, Aurelio Saraiva, Eduardo Costa, Leandro Zacarias, Rodrigo Silva De Carvalho]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-11_alinhamento-semanal/gemini-Cdz5oTuM.md
raw_id: reu-2026-08-11-alinhamento-semanal
---

# Alinhamento Semanal

## Resumo

Reunião abordou reestruturações, migrações técnicas e planejamento estratégico para modernização da arquitetura e conformidade regulatória.

**Alinhamento de equipes e liderança**
A equipe confirmou movimentações estruturais e integração de novos membros. O foco atual é fortalecer a liderança técnica para garantir foco em estratégias de longo prazo.

**Operações técnicas e migrações**
A equipe decidiu estender o cronograma de migração de 16.000 contratos para mitigar riscos operacionais. Iniciativas de limpeza de repositórios legados e gestão de certificados estão em andamento.

**Modernização e estratégia de produtos**
O planejamento visa a transição para a Pomelo e adequação regulatória dos cartões de benefícios. A equipe priorizará a modernização da arquitetura e a padronização de interfaces de usuário.

## Detalhes

- **Boas-vindas e panorama da equipe**: Ana Lucia iniciou a reunião verificando o panorama geral do time e o bem-estar de cada participante após o período de férias, estabelecendo um ambiente colaborativo para o alinhamento das atividades pendentes.
  - **Movimentações estruturais nos times**: Rodrigo Silva De Carvalho confirmou que os movimentos acordados na semana anterior foram concluídos com sucesso. Foi registrado o desligamento de Ivan por questões de performance, e a equipe deu início à integração de Vinícius e Ingrid.
  - **Transição de papéis e busca por liderança**: Leandro Zacarias informou que Gus realizou a transição para a área de cobranças, embora ainda forneça apoio pontual. A equipe discutiu a necessidade de contratar um novo líder para a área de cartão, considerando Amanda como uma candidata para a reposição de Anderson, visando fortalecer o perfil técnico da estrutura.
  - **Objetivo da nova estrutura de liderança**: Ana Lucia enfatizou que as reestruturações visam garantir que a liderança tenha capacidade de gerir o cotidiano de forma tranquila, permitindo que a equipe foque em temas estratégicos que atualmente carecem de tempo e atenção.
  - **Status da migração dos contratos de serviço**: Rodrigo Silva De Carvalho apresentou o andamento do processo de migração dos aproximadamente 16.000 contratos ativos do ambiente administrativo para o ambiente de serviço (Servicing). O processo está em fase de lançamento (rollout), e, apesar de pequenos imprevistos superados nas salas de guerra, o fluxo está operando conforme o planejado.
  - **Gestão de legados e repositórios**: A equipe discutiu o desafio de reduzir o número de repositórios legados, identificando 143 repositórios, muitos dos quais inativos. Leandro Zacarias, com o apoio de métricas do Data Dog, destacou que o objetivo é realizar uma limpeza sistemática, utilizando o Backstage como referência para identificar o que pode ser desativado.
  - **Ajuste no cronograma de migração**: Ana Lucia questionou a viabilidade de realizar a migração de 1.000 contratos em um único salto, como proposto inicialmente. A equipe concordou que o volume é muito grande e arriscado, decidindo estender o cronograma por mais alguns dias, evitando a virada de competência e garantindo maior segurança operacional.
  - **Meta de redução de suporte a crédito consignado**: Foi estabelecido que, a partir de setembro, o esforço da equipe em suporte ao crédito consignado legado deve ser reduzido a zero ou próximo disso. Essa transição visa liberar capacidade da equipe para focar em tickets de antecipação.
  - **Modernização da arquitetura e sistemas**: Ana Lucia solicitou apoio para mapear os sistemas de benefícios para a próxima agenda de modernização de arquitetura, marcada para o dia 20. O objetivo é identificar quais aplicações podem ser desativadas e como isolar o cartão de benefícios, reduzindo dependências técnicas.
  - **Desafios de acesso e permissões no sistema Crio**: A equipe debateu a demanda de People (RH) para utilizar políticas no sistema Crio. Ana Lucia expressou preocupação com a infraestrutura e a necessidade de restringir acessos. Foi decidido que a equipe avaliará se existem alternativas simples para atender a essa demanda sem comprometer a estratégia de descontinuação do Crio a longo prazo.
  - **Gestão de certificados e segurança**: Rodrigo Silva De Carvalho introduziu um plano de ação após o incidente com o Crio, visando o mapeamento de todos os certificados de infraestrutura e aplicação. A equipe buscará definir responsáveis (owners) para a renovação e monitoramento, visando institucionalizar o processo e evitar perdas de conhecimento e falhas futuras.
  - **Desafios na emissão do cartão de benefícios**: Leandro Zacarias relatou atrasos na emissão do novo cartão, causados pela baixa aceitação em pontos de venda devido aos ciclos de atualização de software das empresas de sistemas (software houses). A Mastercard aceitou estender o prazo de multa até outubro, dando tempo para novos testes produtivos.
  - **Estratégia de fornecedores para o futuro**: A equipe discutiu as conversas iniciadas com a Swap e a Pomelo. A estratégia definida é estabilizar o produto atual neste ano e intensificar o desenvolvimento com a Pomelo no quarto trimestre, visando uma migração para o primeiro trimestre do próximo ano.
  - **Reutilização de componentes de interface**: Ana Lucia e a equipe exploraram a possibilidade de reaproveitar os componentes de interface (frontend) desenvolvidos para o cartão de crédito no futuro produto de cartão de benefícios, visando eficiência e padronização da experiência do usuário no aplicativo.
  - **Adequação às normas regulatórias**: Leandro Zacarias alertou sobre a legislação do Programa de Alimentação do Trabalhador (PAT), que exige a separação dos saldos de alimentação e refeição. A equipe planeja realizar testes produtivos com essa separação nos depósitos para garantir conformidade regulatória.
  - **Cronograma da integração com a Canastra**: Rodrigo Silva De Carvalho confirmou o prazo de um mês e meio para a conclusão do desenho de solução com a Canastra. O plano inclui entregas parciais para a operação, e a equipe socializará esse cronograma na agenda do dia seguinte com os interessados.
  - **Encerramento e reconhecimento**: Ana Lucia encerrou a reunião reforçando que o sucesso recente da equipe é fruto do trabalho coletivo e agradeceu a todos pela dedicação e resiliência diante dos desafios apresentados.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rdKYmD4Yya0SC8qRQMDnDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
