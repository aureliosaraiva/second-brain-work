---
title: Semanal CJ Tools <> Business Platform
date: 2026-08-25
datetime_madrid: "2026-08-25 17:31"
datetime_brt: "2026-08-25 12:31"
source: gemini-meet-notes
drive_id: 1ZAmMDZfiap47mEDuevO33jhXazv2Jc4lGFpy95vqflA
drive_url: "https://docs.google.com/document/d/1ZAmMDZfiap47mEDuevO33jhXazv2Jc4lGFpy95vqflA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Leonardo Sciola, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-25_semanal-cj-tools-business-platform/gemini-y95vqflA.md
raw_id: reu-2026-08-25-semanal-cj-tools-business-platform-2
---

# Semanal CJ Tools <> Business Platform

## Resumo

Reunião de planejamento definiu o escopo do novo portal de operações com cronograma dividido em 4 fases.

**Estrutura do Portal Operacional**
Desenvolvimento focado em checklist e edição de dados adaptado do modelo Auto-equity. Interface exibirá propostas e condições, mantendo validações via links externos.

**Regras de Processo e Integração**
Decidido que arquivos de documentos rejeitados permanecem como histórico e a autenticação via código é mantida. Integração consumirá etapas diretamente da Loan Application para evitar replicação de lógica.

**Roadmap e Gestão Técnica**
Entregas organizadas em 4 fases, utilizando um épico de tarefas com subtarefas. Implementação de botões de descarte com motivos estruturados garantirá qualidade nas futuras análises estatísticas.

## Detalhes

- **Objetivos do Portal de Operações**: Tatiana Nogueira e Renan Santos estabeleceram que o objetivo é integrar funcionalidades ao portal comercial, dividindo o desenvolvimento em um bloco de documentos e outro de edição de dados, começando pelo checklist para guiar o consultor.
  - **Estrutura de UI e Fluxo de Trabalho**: Erika Miwa Takahama apresentou uma proposta baseada na estrutura de "Auto-fin", adaptada para o "Auto-equity", incluindo filtros de status, colunas de etapas do funil e uma barra lateral para tarefas, com uma possível funcionalidade de "próximo contato" a ser validada com Paula.
  - **Visualização da Proposta**: Foi definido que a interface exibirá as condições escolhidas e a calculadora de detalhes da proposta, permitindo ao consultor realizar a escolha e concluir a tarefa.
  - **Gerenciamento de Links e Validações**: Para etapas como OTP (autenticação), vistoria e Pix, foi decidido que o sistema disponibilizará um link para o cliente realizar a ação, em vez de realizar a validação direta no sistema (Netrin), simplificando a jornada do consultor.
  - **Riscos de Fraude e Pix**: Aurelio Saraiva e Ronaldo Dias alertaram sobre os riscos de fraude e a necessidade de validação para evitar problemas de desembolso no contrato (ECD), concluindo que, embora a validação automática seja complexa, ela é obrigatória para evitar retrabalho manual.
  - **Reabertura de Tarefas**: O grupo discutiu a necessidade de permitir a reabertura de tarefas, concordando que etapas como "Ofertas" e "Documentos" devem ser reabertas caso ocorram erros ou refluxos, enquanto outras podem não exigir essa funcionalidade.
  - **Autenticação (OTP)**: Renan Santos e Aurelio Saraiva debateram a necessidade do OTP (autenticação) se o consultor já estiver em contato com o cliente; foi concluído que manter o OTP é essencial para garantir a validade dos dados de contato (e-mail/telefone) para assinaturas contratuais.
  - **Status de Autenticação**: Erika Miwa Takahama sugeriu e o grupo concordou em considerar melhorias futuras para a autenticação, permitindo a confirmação via clique no link enviado em vez de apenas código, dependendo de alinhamento com a equipe de autenticação.
  - **Gerenciamento de Documentos**: Foi definido que a interface de documentos mostrará os arquivos anexados, filtrados por tipo, permitindo a adição e visualização. O sistema não terá automação em tempo real sem atualização de página.
  - **Refluxo e Histórico de Documentos**: Ronaldo Dias e Renan Santos decidiram que, em casos de refluxo (rejeição de documentos), os arquivos anteriores devem ser mantidos como histórico, com a adição de data e hora para clareza na análise.
  - **Dados Adicionais**: Renan Santos e Erika Miwa Takahama discutiram a inclusão de dados de patrimônio e renda nos campos adicionais, decidindo postergar essa implementação para fases posteriores do projeto.
  - **Consistência de Dados Profissionais**: Ronaldo Dias levantou a preocupação sobre a necessidade de preencher dados profissionais antes do upload de documentos de renda para evitar inconsistências, sugerindo que essa regra seja aplicada na plataforma.
  - **Responsável pela Proposta**: Renan Santos esclareceu que a visualização do consultor responsável ainda não está disponível porque a LAP (Loan Application) não possui campo para essa associação, dependendo de integração futura com o sistema Zorro.
  - **Descarte de Propostas**: O grupo identificou a necessidade de um botão para descartar propostas, com a obrigatoriedade de selecionar um motivo estruturado (evitando texto livre) para permitir análises estatísticas futuras.
  - **Transição de Decisões Assistidas**: Renan Santos reforçou o objetivo de migrar tarefas que hoje estão em "Decisões Assistidas" (como refluxos e ajustes de renda) para o novo portal, visando unificar a experiência do consultor.
  - **Confirmação de Ações**: Kauan Takeda sugeriu a implementação de modais de confirmação para ações de concluir ou reabrir tarefas, visando evitar cliques acidentais e erros no orquestrador.
  - **Roteiro de Entregas (Roadmap)**: Renan Santos estruturou o cronograma: Fase 1 (rotas para abas, checklist e status), Fase 2 (cópia de links), Fase 3 (oferta completa) e Fase 4 (documentos e dados adicionais).
  - **Organização das Tarefas (Épico)**: Foi decidido agrupar as entregas em um único épico de "tarefitas", utilizando subtarefas para organizar as histórias de usuário de forma eficiente.
  - **Integração com LAP**: Renan Santos esclareceu que o front-end consumirá as etapas (steps) diretamente da LAP. Tarefas como "Assinatura de Contrato" só aparecerão quando forem geradas pelo sistema, evitando a necessidade de o front-end possuir uma réplica da lógica do backend.
  - **Escopo de Auto-equity vs. Top-up**: O grupo reconheceu que a solução atual é focada em Auto-equity. Casos de "Top-up" possuem workflows distintos que deverão ser tratados separadamente em futuras interações.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NHhvLvAwd2Fcl7L94MW1DxIXOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
