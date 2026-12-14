---
title: KTLO Agent Platform
date: 2026-10-06
datetime_madrid: "2026-10-06 16:54"
datetime_brt: "2026-10-06 11:54"
source: gemini-meet-notes
drive_id: 142qJfKk427C9jdNOxps0nupAW-ihxSJ9L4TQF_-oIkg
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Evandro Chimatti de Camargo, Gabriel Mocelin, Henrique Luiz Sousa, Igor Oliveira, Lucas Souza, Mateus Teixeira Castro, Murillo Sampaio Leite, Rafael Leonardo]
absent: []
speakers: []
has_summary: true
has_transcript: true
transcript_words: 17
transcript_duration: null
raw: _raw/reunioes/2026-10-06_ktlo-agent-platform/gemini-QF_-oIkg.md
raw_id: reu-2026-10-06-ktlo-agent-platform
---

# KTLO Agent Platform

## Resumo

Alinhamento arquitetural com cronograma de plataforma e custos definidos.

**Arquitetura e status de agentes**
Desenvolvimento de agentes de Collections em andamento com testes e integração previstos para entrega técnica.

**Metrificação e custos**
Implementação de rastreamento de custos por agente e controle de gastos via chaves de LLM individuais.

**Cronograma e integração**
Definição do dia 16 como prazo limite para maturidade da plataforma e manutenção temporária de registros no Jira.

## Detalhes

- **Arquitetura da Plataforma e Expectativas de Cronograma**: Igor Oliveira inicia a reunião para alinhar a arquitetura da plataforma, o cronograma e as expectativas de atuação com Henrique, Lucas, Gabriel e Mateus Teixeira Castro. Igor Oliveira expressa preocupação com o estado futuro da aplicação (\*to-be\*) em vez do estado atual (\*as-is\*), apresentando um plano de alto nível consolidado a partir de propostas elaboradas por Igor Oliveira e Mateus Teixeira Castro.
  - **Status de Desenvolvimento e Testes dos Agentes de Collections**: Mateus Teixeira Castro relata que a finalização dos agentes de Collections está em andamento, com 8 de aproximadamente 10 agentes (80%) já integrados à plataforma e passando por testes de roteamento e validação de correção. Mateus Teixeira Castro estima entregar os recursos da plataforma à equipe técnica entre quarta e quinta-feira daquela semana. Igor Oliveira e Murillo Sampaio Leite discutem brevemente a logística de salas, enquanto Igor Oliveira estabelece que Gabriel ficará responsável pela manutenção da plataforma de infraestrutura de conexão, e os contextos serão responsáveis pelas capacidades e ações dos agentes.
  - **Premissas de Custo, Chaves de LLM e Metrificação Granular**: Igor Oliveira aponta a necessidade de criar capacidades de metrificação de custos por granularidade de agente, taxa de transbordo e assertividade desde a concepção da plataforma. Mateus Teixeira Castro explica que o sistema de Collections já utiliza registros (\*traces\*) no Legare/Log-fuse para avaliar a qualidade de prompts e modelos, sugerindo que cada contexto utilize sua própria chave de modelo de linguagem de grande escala (LLM) para controlar gastos individuais dentro do teto mensal de 250 dólares. Igor Oliveira enfatiza a exigência de rastrear o custo exato por execução para viabilizar a divisão por contexto, enquanto Mateus Teixeira Castro confirma que o custo por agente já é mensurado na estrutura atual.
  - **Fases de Implementação, Portabilidade e Validação de Agentes**: Igor Oliveira e Mateus Teixeira Castro debatem o fluxo de validação em duas fases, onde a fase inicial exige aprovação humana dos planos de execução gerados pelo agente para conferir confiabilidade antes da autonomia total. Mateus Teixeira Castro e Igor Oliveira destacam que as equipes devem validar rigorosamente seus agentes em Cloud Code antes do embarque na plataforma, citando que a maturação dos agentes de Collections ocorreu entre os meses de março e maio. Igor Oliveira determina que todas as etiquetas tradicionais do Jira (\`SH full\` e \`SH partial\`) continuem sendo obrigatórias em todos os agentes da plataforma para fins de relatórios executivos.
  - **Integração de Etiquetas do Jira e Métricas da Plataforma**: Mateus Teixeira Castro detalha a inclusão de novas etiquetas de agente para discriminar resoluções diretas da plataforma, incluindo \`KTLO agent assisted\` para casos com intervenção humana e \`KTLO agent escalated\` para transbordos fora de domínio. Igor Oliveira, Murillo Sampaio Leite e Lucas discutem o fluxo de trabalho nos quadros de tarefas, a utilização de colunas intermediárias como \`Agent Can Do\` e a eventual integração via protocolo de contexto de modelo do Jira. Igor Oliveira decide manter a duplicidade de registro entre o Jira e o banco de dados da plataforma temporariamente até que a confiabilidade do sistema permita a transição definitiva.
  - **Cronograma do Projeto e Metas para o Final do Mês**: Igor Oliveira aborda o cronograma do projeto e pondera sobre a capacidade operacional da equipe diante do volume de chamados semanais, estimado em cerca de 60 chamados. Igor Oliveira estabelece o dia 16 (sexta-feira da semana seguinte) como prazo limite para que a plataforma esteja madura para receber contextos, visando ter dois contextos operando na plataforma a partir do dia 20. Igor Oliveira e Lucas discutem a evolução posterior da plataforma, a entrega de um kit inicial (\*starter kit\*) de autoatendimento e a transferência de responsabilidades de suporte e melhorias contínuas.
  - **Flexibilidade de Modelos de Linguagem e Observabilidade**: Igor Oliveira questiona Mateus Teixeira Castro se a escolha do modelo de inteligência artificial é vinculada a chaves específicas ou flexível por agente. Mateus Teixeira Castro esclarece que a configuração do modelo pode ser ajustada individualmente por cada contexto ou agente utilizando opções como Opus, GPT-5m ou HQ. Igor Oliveira e Mateus Teixeira Castro discutem a importância da observabilidade do desempenho e custos dos modelos utilizando o DataDog para comparar a eficiência entre diferentes equipes e engenharia de prompts.
  - **Canais de Comunicação e Próximos Passos**: Igor Oliveira organiza os canais de comunicação, determinando o uso de um canal específico de passagem de bastão (\*handover\*) restrito apenas aos participantes estritamente necessários para manter o alinhamento assíncrono. Igor Oliveira reforça os próximos passos, solicitando o envio de cronogramas atualizados e reafirmando o objetivo de concluir a plataforma até o dia 16. Mateus Teixeira Castro confirma disponibilidade para apoiar Murillo Sampaio Leite e a equipe técnica na solução de dúvidas estruturais durante a transição para a equipe de fábrica (\*factory\*).

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=T_x8O_kvMgv8IH7E2rFQDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****
***

## Transcrição

*

 out. 6, 2026

## **KTLO Agent Platform - Transcrição**

### **A transcrição foi encerrada após 00:02:23**
