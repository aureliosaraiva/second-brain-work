---
title: Comitê ProdTech Leadership
date: 2026-08-25
datetime_madrid: "2026-08-25 20:07"
datetime_brt: "2026-08-25 15:07"
source: gemini-meet-notes
drive_id: 1IFIWYrtlHIwFDm9Rhf0kSijvnwrLrGbvOrMvDSoNd5k
drive_url: null
owner: ricardo.forcano@creditas.com
language: Portugués
guests: [Ana Lucia, Aurelio Saraiva, Carolina Gancev, Eduardo Maçan, Igor Oliveira, Marcos Masuchi, Nubia Basso, Renato Zannon, Thiago Goncalves]
absent: [Fabricia Doria, Gabriela Marques, Ricardo Forcano Garcia]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-25_comite-prodtech-leadership/gemini-vDSoNd5k.md
raw_id: reu-2026-08-25-comite-prodtech-leadership-2
---

# Comitê ProdTech Leadership

## Resumo

Discussão sobre governança de dados, separação de ambientes de IA e controle de custos orçamentários estruturados.

**Governança de acessos**
A governança de dados será centralizada nos donos de domínios, permitindo que a engenharia foque em suporte estratégico. O uso de clientes externos foi adotado para aumentar a visibilidade de acessos a sistemas internos.

**Arquitetura de agentes**
Foi decidida a separação arquitetural dos ambientes de desenvolvimento de agentes e fluxos de produção para mitigar riscos operacionais. Esta medida evita que experimentos internos causem falhas nos serviços transacionais.

**Gestão de orçamentos**
A introdução de tags obrigatórias viabilizará a gestão de custos de infraestrutura por tribo e repositório. O monitoramento de tokens de inteligência artificial será formalizado para substituir o modelo de crescimento orgânico.

## Detalhes

- **Revisão de acessos para Principles**: Eduardo Maçan levantou o tópico sobre a revisão de acessos dos \*principles\* para a criação de novos repositórios e aplicações, observando que a necessidade pode ter sido mal interpretada, mas que, dado o pequeno número atual de \*principles\*, é possível disciplinar esse processo de forma diferente.
  - **Solicitações de acesso a APIs por pessoas não técnicas**: Renato Zannon abordou o aumento recorrente de solicitações de pessoas de áreas de negócio pedindo acesso a APIs internas da Creditas, muitas vezes para uso em automações \*low-code\* como o Make. Renato Zannon destacou preocupações com a falta de práticas de engenharia, documentação e o risco de negócios assumidos por pessoas que não possuem o contexto técnico necessário.
  - **Gestão técnica de acessos e visibilidade**: Para mitigar riscos, Renato Zannon explicou que estão implementando um novo tipo de usuário, o \*external client\*, que é liberado explicitamente no Kong para garantir maior visibilidade. Foi mencionado que o uso de logins de consultores via SSO é uma alternativa segura para fluxos automatizados, evitando o uso de senhas expostas em ferramentas de terceiros.
  - **Uso de bancos de dados para projetos de CX**: Eduardo Maçan relatou que, no caso de solicitações de acesso a bancos de dados para projetos de \*Customer Experience\*, a recomendação tem sido direcionar os usuários para bancos analíticos (como Redshift), o que resolveria a maior parte dos casos que não exigem consultas transacionais em tempo real.
  - **Governança de dados e domínios**: Thiago Goncalves e os demais participantes discutiram a necessidade de uma governança mais estruturada, onde os donos de cada domínio de dados definam as políticas de acesso e restrições, em vez de deixar essa responsabilidade apenas para os times de engenharia ou plataforma. Renato Zannon reforçou que, atualmente, os times de plataforma acabam atuando como anteparo indevido nessas decisões.
  - **Riscos de automação e impacto nos negócios**: O grupo debateu os perigos de permitir acesso de leitura ou escrita em APIs sem filtros adequados, o que poderia levar à extração indevida de dados ou ações não autorizadas. A discussão enfatizou que é necessário definir claramente qual é o resultado desejável antes de implementar controles técnicos de \*enforcement\*.
  - **Fenômeno "Vibe Code" e aplicações locais**: Aurelio Saraiva observou que colaboradores estão criando aplicações próprias ("vibe code") que consomem APIs internas e tentando disponibilizá-las para os times, o que gera desafios de suporte e segurança. O grupo concordou que, embora seja uma iniciativa de produtividade, sem a infraestrutura e governança adequadas, isso pode se tornar um risco crítico se essas aplicações passarem a suportar processos de negócio.
  - **Modelos de mercado e integração de times**: Thiago Goncalves trouxe exemplos de empresas como Nubank, onde times de produto e design passaram a integrar habilidades técnicas e de engenharia de dados, em vez de fragmentar a responsabilidade em aplicações isoladas. O consenso foi que a multidisciplinaridade dentro das \*squads\* é um caminho mais seguro do que delegar responsabilidades técnicas para áreas que não estão preparadas.
  - **Desafios na gestão de agentes autônomos**: Aurelio Saraiva levantou preocupações sobre a execução de agentes autônomos de desenvolvimento e agentes de produção na mesma instância do Light LLM, alertando que uma sobrecarga nos agentes de desenvolvimento pode impactar a disponibilidade dos serviços transacionais que atendem clientes.
  - **Necessidade de separação arquitetural para IA**: Os participantes concordaram com a importância de separar os ambientes de desenvolvimento de agentes dos fluxos transacionais de produção, evitando que instabilidades em experimentos de \*low-code\* ou agentes internos prejudiquem o produto final.
  - **Segregação de custos e visibilidade**: Aurelio Saraiva explicou que a equipe está trabalhando para segregar os custos do Bedrock por tribo e repositório, utilizando \*tags\* dinâmicas no Terraform para identificar exatamente o que está gerando consumo. Foi mencionado que o uso de \*tags\* adicionais de contexto no Light LLM permitirá distinguir custos entre chamadas de IA para clientes versus operações de \*backoffice\*.
  - **Controle de orçamento e limites de segurança**: O grupo discutiu a implementação de controles financeiros para agentes autônomos, como limites de orçamento por interação e bloqueios de tempo (\*timeout\*), para evitar que falhas em código entrem em \*loops\* infinitos e gerem custos excessivos.
  - **Restrição de Tags para Rastreabilidade de Custos**: Aurelio Saraiva propõe a implementação de tags obrigatórias para as iniciativas em andamento, visando aprimorar a capacidade de rastrear e controlar os custos associados a cada projeto.
  - **Gestão de Orçamento para Inteligência Artificial**: Thiago Goncalves enfatiza a necessidade de estruturar melhor o orçamento destinado à IA, uma vez que os gastos mensais estão se aproximando de 100.000, influenciados pelas licenças de nuvem e pelo aumento exponencial no consumo de tokens. Thiago Goncalves planeja promover uma discussão sobre este tema com Ricardo em breve, visando sair do modelo de crescimento orgânico não estruturado para um controle financeiro mais definido.
  - **Métricas de Investimento em Engenharia**: Thiago Goncalves menciona a importância de segregar os gastos com tokens específicos para a área de engenharia, atendendo a solicitações de Sérgio para entender o custo por \*headcount\* (HC). A equipe iniciou o acompanhamento desse indicador de desempenho, comparando os custos internos com referências de mercado de empresas de alto desempenho.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9Cdwu-9ulDGZAY14Fc36DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
