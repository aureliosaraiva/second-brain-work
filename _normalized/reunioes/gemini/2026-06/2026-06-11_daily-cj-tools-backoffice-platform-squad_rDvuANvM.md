---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-06-11
datetime_madrid: "2026-06-11 16:41"
datetime_brt: "2026-06-11 11:41"
source: gemini-meet-notes
drive_id: 1u2hbthAOVfGxwyw7hmy36GK-qkKQOXxYzOfrDvuANvM
drive_url: "https://docs.google.com/document/d/1u2hbthAOVfGxwyw7hmy36GK-qkKQOXxYzOfrDvuANvM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Andre Da Silva Cardoso, Eduardo Alves Leonardo]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-11_daily-cj-tools-backoffice-platform-squad/gemini-rDvuANvM.md
raw_id: reu-2026-06-11-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião abordou atualizações de permissões e estratégias técnicas para modelos de distribuição de propostas e tarefas.

**Status de permissões técnicas**
A correção de acesso no Portal de Operações foi concluída com sucesso. O processo de migração do Green Care permanece pendente por falta de alinhamento com a equipe responsável.

**Análise modelos de caracterização**
Decidiu-se pausar a implementação do modelo de empurrada para aguardar alinhamento sobre causas de dimensionamento de equipe. O time deve dominar os três modelos de caracterização para garantir flexibilidade operacional.

**Integração de decisões assistidas**
O fluxo de decisões assistidas focará no reuso de conexões existentes para envio de tarefas. A gestão de configurações na Azorro contará com supervisão direta da equipe técnica.

## Detalhes

- **Migração do Green Care e MDOs**: Naionara Ramos De Maceda relata que a tarefa de permissionamento para a migração foi finalizada, restando apenas a conclusão relacionada ao Green Care. Apesar das tentativas de alinhamento com André, não houve progresso por parte da equipe responsável, mantendo essa parte pendente.
  - **Estudo de Distribuição de Propostas**: Naionara Ramos De Maceda e Kauan Takeda avançaram nos estudos de caracterização, avaliando novas alternativas para a distribuição de propostas (fluxo de filas) para as demandas de AutoFin e AutoE.
  - **Desenvolvimento da Página de Tarefas**: Kauan Takeda informa que a página de tarefas está finalizada e testada em staging. O time de User Assets (time de Kido e Lucas) demonstrou interesse em utilizar a página, embora o estágio atual dessa integração e a página específica de destino ainda precisem ser confirmados.
  - **Permissionamento no Portal de Operações**: Naionara Ramos De Maceda confirma que a tarefa de correção de permissionamento, que impedia o acesso direto a rotas específicas, foi concluída com sucesso na terça-feira. Kauan Takeda detalha que a implementação utiliza Grupos do Google e componentes desenvolvidos por Alcova, permitindo uma gestão granular de acesso a abas e botões.
  - **Clarificação sobre Criação de Roles**: O grupo discute a necessidade de "Criar Roles" nos serviços de autorização e IAM, conforme mencionado na documentação técnica. Tulio Coelho Lemos Freitas instrui a equipe a validar com Aurélio se a responsabilidade de criar e gerenciar essas permissões é do time de CJ Tools ou se o processo deve ser transferido para os times de negócio, garantindo que o conhecimento seja documentado e assimilado pela equipe.
  - **Caracterização de Propostas**: Tulio Coelho Lemos Freitas esclarece a distinção entre a caracterização de propostas (leads, utilizando CRM Bridge e Azorro) e a caracterização de decisões assistidas (tarefas). Atualmente, a caracterização de propostas para AutoFin opera via um modelo de "puxada", onde o consultor clica para obter uma proposta.
  - **Análise do Modelo de "Empurrada"**: Kauan Takeda realizou um estudo preliminar via Gemini que aponta a viabilidade técnica de implementar um modelo de "empurrada" (push) na Azorro. Tulio Coelho Lemos Freitas orienta a não atuar nessa implementação no momento, citando uma reunião com o VP de CEX e Vendas, Renato Gonçalves, onde se levantou a possibilidade de que as reclamações dos consultores sejam decorrentes de problemas de dimensionamento de equipe, e não de falhas do modelo de "puxada". A equipe aguardará alinhamentos com André Titol para definir a real necessidade.
  - **Estratégia de Modelos de Caracterização**: Tulio Coelho Lemos Freitas enfatiza a necessidade de o time dominar os três modelos de caracterização (puxada, empurrada e híbrida) para estar preparado para demandas futuras, independentemente de qual unidade de negócio solicite, garantindo flexibilidade para alternar entre os modelos conforme necessário.
  - **Caracterização de Decisões Assistidas**: Tulio Coelho Lemos Freitas introduz a próxima etapa focada em formalização, que envolverá reuniões com a WebC (Mônica) para definir como as tarefas serão enviadas para a Azorro. O objetivo é reaproveitar as conexões existentes (evitando refazer a integração com a CRM Bridge) e focar na operacionalização do envio dessas tarefas.
  - **Fluxo de Trabalho de Tarefas**: O fluxo proposto para decisões assistidas envolve o envio das tarefas para a Azorro, a definição de regras e filas pelos times de negócio (com supervisão do time de CJ Tools) e a exibição das tarefas no Portal de Operações. Tulio Coelho Lemos Freitas ressalta que, embora o suporte de especialistas como Mocelin esteja disponível, é fundamental que o time mantenha o controle e conhecimento técnico sobre o processo.
  - **Responsabilidade Técnica**: Sobre a gestão das configurações na Azorro, Kauan Takeda e Tulio Coelho Lemos Freitas concordam que, embora o ideal seja que os times de negócio ou WebC gerenciem as definições, o time de CJ Tools deve supervisionar e, se necessário, intervir diretamente para garantir a qualidade, como ocorreu em projetos anteriores.
  - **Tópicos de Backlog e Futuro**: Tulio Coelho Lemos Freitas menciona dois tópicos adicionais: a funcionalidade de edição de dados em propostas (atualmente no backlog) e uma nova provocação trazida por Maçã sobre o monitoramento de agentes de IA no Portal de Operações, que poderá se tornar um escopo grande de monitoramento centralizado.
  - **Próximos Passos**: Tulio Coelho Lemos Freitas sugere que, como etapa imediata, a equipe se aprofunde tecnicamente através de conversas com Aurélio e Mocelin, focando especificamente em entender o mecanismo de envio de tarefas para a Azorro, que é a peça chave para o próximo projeto.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=r4mOGYN2fkuZQge4W8fKDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
