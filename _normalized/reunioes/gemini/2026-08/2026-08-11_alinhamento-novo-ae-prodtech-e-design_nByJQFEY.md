---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-08-11
datetime_madrid: "2026-08-11 16:25"
datetime_brt: "2026-08-11 11:25"
source: gemini-meet-notes
drive_id: 1OrP_H5rTaa37oMpFwfZ0ojrk0IinqIDWJFjnByJQFEY
drive_url: "https://docs.google.com/document/d/1OrP_H5rTaa37oMpFwfZ0ojrk0IinqIDWJFjnByJQFEY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [rafaela.grochewski@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-11_alinhamento-novo-ae-prodtech-e-design/gemini-nByJQFEY.md
raw_id: reu-2026-08-11-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Discussão sobre metas de contratos e otimização da jornada com decisão estratégica de operação comercial manual.

**Arquitetura e metas contratuais**
Análise sobre o desafio de atingir 550 contratos mensais revelou distanciamento da meta. A validade da emissão de contratos com cédula de crédito bancário na nova arquitetura foi pauta de questionamento.

**Desafios na jornada conversão**
Gargalos na vistoria e na aprovação de dados de renda e residência impactam negativamente o desempenho. O fluxo de correção documental para usuários foi validado para implementação técnica imediata.

**Estratégia de conversão manual**
O time priorizou a agilidade para aumentar a conversão acima da automatização ideal. Ficou decidido que a equipe comercial realizará a coleta manual de documentos para clientes desengajados visando destravar o funil.

## Detalhes

- **Arquitetura de Contratos e CCB**: Tatiana Nogueira e Ronaldo Dias discutiram se os contratos na nova arquitetura estão sendo emitidos com CCB, visto que esse modelo foi pausado na arquitetura atual devido a casos de baixa de gravame. Ficou decidido que eles consultarão Gui e Henrique, responsáveis pela gestão de contratos, para esclarecer essa dúvida.
  - **Ajustes de Equipe e Design**: Foi discutida a necessidade de incluir um representante de design na agenda, com a sugestão de adicionar Carol, ou, em caso de indisponibilidade, Raul ou Érica, para auxiliar em questões de dados e front-end.
  - **Objetivo de Contratos**: O time discutiu a meta de atingir 550 contratos no mês, observando que o volume atual está distante. A estratégia para aumentar o público elegível inclui a implementação do "IQ externo".
  - **Agente de Vendas e Calculadora**: Foi relatada uma melhora na escolha de propostas nos últimos dias. O time planeja subir uma calculadora para o comercial, visando apoiar clientes que não escolhem uma oferta imediatamente, auxiliando na conversão.
  - **Limitações na Jornada do Cliente**: Foi pontuado que o processo atual ainda não contempla casos em que o cliente deseja alterar condições, como renda, comprovante de residência ou garantia. Ronaldo Dias observou que, embora o ajuste de comprovante de residência tenha gerado um aumento inicial na aprovação, o desempenho atual parece estagnado em cerca de 15%.
  - **Análise de Dados de Aprovação**: Lucas Satiro e Ronaldo Dias discutiram discrepâncias nos dados de aprovação de renda e residência entre a visão de produção e a visão de safra. Lucas Satiro reportou que, de 14 envios de residência na semana, 7 aguardavam análise e 4 foram rejeitados, enquanto Ronaldo Dias notou números diferentes devido a atualizações de sistema.
  - **Investigação de Rejeições**: O time investigou os motivos das rejeições de documentos. Renan Santos apontou que, embora a renda sempre apresentasse números baixos, houve uma incidência significativa de rejeições desde o dia 7, sugerindo a necessidade de entender os motivos específicos por trás dos descartes.
  - **Implementação do Refluxo**: Ficou definido que o time está pronto para subir o fluxo de "refluxo" (correção de documentos), permitindo que o cliente corrija informações. Renan Santos informou que, apesar de algumas pendências menores, como regras de comunicação e ajuste em três motivos de recusa, a entrega pode seguir sem bloqueios.
  - **Desempenho da Vistoria**: Foi discutido que a conversão da vistoria está baixa, em torno de 20% a 60%. Ronaldo Dias explicou que o cenário é complexo, pois o cliente não realiza a vistoria imediatamente e, se houver qualquer descarte na esteira anterior, a tarefa é cancelada e o cliente não prossegue.
  - **Análise de Chaves Pix**: Ronaldo Dias apresentou dados indicando que 45% dos usuários utilizam CPF, 38% telefone, 14% e-mail e 1,8% chaves aleatórias para validação de dados bancários. Ele sugeriu pré-validar o CPF para reduzir a fricção na jornada.
  - **Melhorias de UX**: Tatiana Nogueira e Renan Santos discutiram a possibilidade de pré-preencher dados ou simplificar a tela de resumo para eliminar etapas. No entanto, houve cautela sobre criar dependências de desenvolvimento muito longas para funcionalidades que podem não impactar a conversão de forma imediata.
  - **Priorização de Demandas**: O grupo debateu se deveriam focar em mudanças na UI de Pix, na edição de propostas ou na aceleração do IQ externo. Decidiu-se priorizar entregas de maior impacto, mantendo o desenvolvimento da revisão de propostas, mas avaliando a necessidade de realocar esforços para refluxos e comercial.
  - **Desempenho do Perfil Ouro**: Lucas Satiro destacou que o "Perfil Ouro" está performando melhor no autoatendimento do que na nova arquitetura, o que gerou discussão sobre a possibilidade de direcionar esse público para a nova esteira sem perda relevante de originação.
  - **Estratégia para o Comercial**: Em resposta à necessidade de aumentar a conversão, o time concordou em não aguardar a solução "ideal" automatizada. Ficou decidido que, a curto prazo, o comercial atuará de forma manual na coleta de documentos (renda, residência, vistoria) para clientes desengajados, utilizando processos rudimentares já existentes para destravar o funil.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=G10nuDUt2e8hYLZPNveLDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
