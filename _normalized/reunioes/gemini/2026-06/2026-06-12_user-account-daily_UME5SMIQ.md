---
title: "[User Account] Daily"
date: 2026-06-12
datetime_madrid: "2026-06-12 16:11"
datetime_brt: "2026-06-12 11:11"
source: gemini-meet-notes
drive_id: 1yVRIp2yIm5KC6WN_XT5wwdi9vODjbB8JPWcUME5SMIQ
drive_url: "https://docs.google.com/document/d/1yVRIp2yIm5KC6WN_XT5wwdi9vODjbB8JPWcUME5SMIQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Erika Miwa Takahama, Gustavo Bertolino, User Account Squad]
absent: [Lucas Souza]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-12_user-account-daily/gemini-UME5SMIQ.md
raw_id: reu-2026-06-12-user-account-daily
---

# [User Account] Daily

## Resumo

Revisão da migração da plataforma com refinamento do fluxo de design e definição da orquestração de tarefas.

**Migração e fluxo visual**
A migração da plataforma para a V2 exige ajustes na retenção de dados cadastrais. O design da interface foi simplificado para centralizar decisões no rodapé da tarefa.

**Escopo da decisão assistida**
O sub-recurso da plataforma serve para registrar análises e não para criar vistorias. Essa definição resolveu a confusão sobre o escopo de integração entre os sistemas.

**Orquestração dispara análise**
A equipe de orquestração atua como o gatilho para a criação da tarefa de análise de vistoria. O sistema de interface apenas listará a tarefa conforme necessário.

## Detalhes

- **Migração da Negotiation Platform**: Thiago Kido explicou que a Negotiation Platform está sendo migrada da V1 para a V2, o que impacta os clientes de consignado que estavam no sistema de recuperação. Além da necessidade de revisar a base desses clientes, é preciso implementar uma trava para evitar que usuários deletem o endereço de faturamento (Billing), tarefa que será acompanhada por Lucas.
  - **Atualizações do Kanban e BFF**: Thiago Kido revisou as pendências do quadro, incluindo a tarefa de Code Review de Gustavo Bertolino e o fechamento do BFF do backoffice. Após concluir os testes atuais, Thiago Kido focará no componente de iframe, utilizando um novo link (IRL) fornecido pela Autovist.
  - **Estudo de Decisão Assistida**: Gustavo Bertolino apresentou um estudo realizado no Miro sobre as integrações de backend para a decisão assistida. Foi esclarecido que o sub-recurso na LAP serve para registrar a análise feita pelo analista, e não para criar vistorias com fornecedores, o que resolveu uma confusão anterior sobre o escopo. Gustavo Bertolino pretende realizar um refinamento técnico com a equipe de orquestração para validar a quebra de tarefas e as integrações necessárias.
  - **Design e Fluxo da Tela de Vistoria**: Erika Miwa Takahama apresentou ajustes no design, removendo as ações de aprovar, reprovar e pendenciar de dentro dos itens individuais para centralizá-las no rodapé da tarefa. O objetivo é permitir que o analista tome a decisão final após verificar os dados, simplificando o fluxo que antes exigia ações duplicadas.
  - **Integração do Status de Vistoria**: Thiago Kido e Gustavo Bertolino alinharam que o status de vistoria exibido no front-end será derivado da Autovist, passando por um mapeamento no BFF. Gustavo Bertolino ressaltou que ocorrem dois mapeamentos: um da Autovist para o sistema de inspeção (Inspection) e outro da Inspection para o BFF do portal.
  - **Criação de Tarefas e Orquestração**: A equipe discutiu quem é responsável por disparar a criação da tarefa de análise de vistoria. Ficou alinhado que a equipe de orquestração deve atuar como gatilho, visto que eles gerenciam o fluxo e reagem aos resultados da inspeção. Andre Da Silva Cardoso confirmou que, contanto que o sistema de orquestração defina o status correto, o sistema de interface apenas listará a tarefa conforme necessário.
  - **Implementação de Notas e Motivos**: Erika Miwa Takahama demonstrou que, ao reprovar ou pendenciar uma tarefa, o analista deve selecionar um motivo, o que gera o autopreenchimento de um campo de nota. Gustavo Bertolino informou que o backend já está preparado para persistir essa informação na LAP, permitindo que o sistema de orquestração utilize esses dados posteriormente para fluxos de decisão.
  - **Padronização dos Botões de Ação**: Foi identificado que os botões de aprovar e reprovar precisavam ser ajustados para incluir o campo de motivo, similar ao botão de pendenciar. A equipe discutiu a necessidade de verificar se os componentes do rodapé já foram implementados pelo CJ Tools para evitar trabalho duplicado.
  - **Estrutura das Abas e Abas de Informação**: Erika Miwa Takahama confirmou que as abas de "Resumo da Proposta" e "Histórico" já estão desenvolvidas e refletem os dados da proposta, enquanto a aba de "Consultas" ainda está em desenvolvimento.
  - **Próximos Passos e Alinhamento**: Gustavo Bertolino planeja agendar uma reunião técnica com Thiago Kido e o pessoal de orquestração para validar o destino dos eventos de atualização de análise e definir a origem dos motivos de reprovação/pendência. Erika Miwa Takahama disponibilizará o mapeamento dos motivos acordado com a área de formalização para auxiliar nessa definição.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rGrEE3FqTjBYLQMdpa6EDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
