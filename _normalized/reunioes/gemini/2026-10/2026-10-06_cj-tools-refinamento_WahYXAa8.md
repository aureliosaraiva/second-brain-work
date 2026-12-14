---
title: "[CJ Tools] Refinamento"
date: 2026-10-06
datetime_madrid: "2026-10-06 20:06"
datetime_brt: "2026-10-06 15:06"
source: gemini-meet-notes
drive_id: 12zZKRfE6Iy2vFeHeIi4I8x17If4KMuyPEPbWahYXAa8
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-06_cj-tools-refinamento/gemini-WahYXAa8.md
raw_id: reu-2026-10-06-cj-tools-refinamento
---

# [CJ Tools] Refinamento

## Resumo

Problemas de conexão e novas funcionalidades discutidos via alinhamento técnico.

**Erro de acesso no sistema**
Falhas de permissão no Zorro impedem testes e exigem abertura de chamado BOP.

**Design da funcionalidade comercial**
Proposta de agendamento e carterização apresentada com foco no sistema MDO.

**Customização de calendário e regras**
Componente Material UI selecionado com atalhos de data definidos.

## Detalhes

- **Problema de Conexão com o Origination Board**: Naionara Ramos De Maceda relatou um problema técnico em que o Origination Board não está conectando e retorna um erro de acesso proibido (forbidden), impedindo os testes no fluxo. Tatiana Nogueira explicou que o problema pode estar associado a falhas na tratativa de carterização e no direcionamento de leads para as filas corretas nos sistemas Zorro e Tilo.
  - **Abertura de Chamado BOP para Falhas de Permissão no Zorro**: Na discussão sobre o encaminhamento de leads, Tatiana Nogueira detalhou que o sistema envia a fila informada pela equipe de Isa, mas a aplicação de Zorro está barrando as chamadas. Diante da constatação de que o erro ocorre por questões de permissão ou endpoint, o grupo definiu em consenso que Naionara Ramos De Maceda abrirá um segundo chamado BOP para investigar o incidente com o suporte responsável.
  - **Desenvolvimento da Funcionalidade de Agendamento de Próximo Contato**: Tatiana Nogueira apresentou a proposta de design para a funcionalidade de carterização e agendamento do próximo contato no portal, alinhando o comportamento ao sistema MDO. A interface prevê uma coluna de contato e um botão de agendamento acionando uma gaveta lateral, além de contemplar a funcionalidade comercial de desmarcar o contato para limpar o agendamento e retornar o lead ao topo da lista prioritária.
  - **Escolha e Customização do Componente de Calendário**: Tatiana Nogueira e Kauan Takeda avaliaram a implementação do componente de calendário para a seleção de datas, comparando o uso do Lemon Pai com o Material UI. Foi apontado que o Material UI possui os componentes necessários e aceita customizações de tokens visuais. Em relação aos atalhos de seleção rápida, decidiu-se manter apenas "hoje" e "amanhã" por serem os mais relevantes para o uso diário da equipe comercial.
  - **Configuração do Campo de Horário e Alertas**: Kauan Takeda esclareceu que o campo de data e hora no Zorro funcionará como entrada livre, enquanto Tatiana Nogueira enfatizou a importância de padronizar o formato de 24 horas e os intervalos. Sobre alertas de agendamento, Tatiana Nogueira descartou notificações imediatas via Slack por ora, sugerindo avaliar posteriormente uma aba de notificações dedicada no portal de operações, e validou o fluxo de confirmação para desmarcar o contato.
  - **Regras de Ordenação e Limpeza de Agendamentos no Portal**: Kauan Takeda levantou dúvidas sobre a existência de automações para expirar agendamentos vencidos, ao que Tatiana Nogueira confirmou que todo o processo é estritamente manual. A ordenação da carteira prioriza os leads sem data no topo, seguidos pelos vencidos e pelas datas futuras agendadas. Outras opções de ordenação sugeridas pelo comercial foram pontuadas como melhorias futuras sem obrigatoriedade de entrega imediata.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nvXBUPyYz6o-Zt3-k4IHDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
