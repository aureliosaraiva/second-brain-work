---
title: "[Orchestration] Refinamento Técnico"
date: 2026-07-29
datetime_madrid: "2026-07-29 19:44"
datetime_brt: "2026-07-29 14:44"
source: gemini-meet-notes
drive_id: 1Fqymg2zlb_kMNKvCBo06Erh-bTTi3EYm2oHgv7mc83M
drive_url: "https://docs.google.com/document/d/1Fqymg2zlb_kMNKvCBo06Erh-bTTi3EYm2oHgv7mc83M/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Gustavo Bertolino, Kauan Takeda, Marcelo Rodrigues (Marcelinho), Mariana Munari Sampaio, Mateus Alcova, Naionara Ramos De Maceda, Raul Sobota, Renato Filippelli, Ronaldo Dias, Vinicius Rodrigues]
absent: [Aurelio Saraiva, Erika Miwa Takahama, Renan Santos, Tatiana Nogueira, Thiago Kido]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-29_orchestration-refinamento-tecnico/gemini-gv7mc83M.md
raw_id: reu-2026-07-29-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

Revisão de problemas técnicos em staging alinhada com ajustes estruturais de dados e refatoração de capacidades.

**Falhas no pipeline Staging**
Falhas no pipeline de staging impedem deployments efetivos devido a restrições no roteamento de tráfego do gateway Kong. O tráfego permanece direcionado exclusivamente ao canal master.

**Padronização de mapeamento dados**
Identificou-se divergência no uso dos campos de comentário internos e externos. A equipe decidiu padronizar movendo dados incorretos para o campo interno, reservando o externo para clientes.

**Estruturação técnica e refatoração**
Definiu-se o armazenamento de textos dinâmicos em formato JSON no banco de dados. Enums de capacidades de produto foram refatoradas para melhorar a legibilidade e documentação.

## Detalhes

- **Problemas no Pipeline de Deploy em Staging**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli discutiram uma falha no pipeline de deployment em ambiente de staging, onde o sistema simula um deploy bem-sucedido sem efetivamente realizar as alterações no ambiente. A equipe ressaltou que esse comportamento é crítico, pois impede a validação adequada das funcionalidades em staging, que é um ambiente necessário para os testes.
  - **Diagnóstico de Roteamento em Staging**: Vinicius Rodrigues compartilhou uma solução paliativa utilizada para testar os endpoints, que envolvia a remoção de serviços para forçar o roteamento para o canal master. Renato Filippelli esclareceu que o gateway Kong não direciona o tráfego para os canais de preview ou staging, apenas para o canal master, o que explica a dificuldade técnica observada pelos desenvolvedores.
  - **Alinhamento de Escopo para Hubos Dinâmicos e Refluxo**: Renan Santos verificou a pauta para a reunião de refinamento, momento em que Mateus Alcova questionou sobre as expectativas de entrega da tela de introdução dos "hubos dinâmicos" e os detalhes do processo de "refluxo".
  - **Divergência no Mapeamento de Dados de Refluxo**: O grupo identificou uma divergência no mapeamento dos campos de comentário "internal" e "external" utilizados nos cadastros. A equipe determinou que o cadastro atual foi feito incorretamente, utilizando o campo "external" para comunicações internas. A decisão foi padronizar a estrutura, movendo os dados que atualmente estão marcados como "external" para o campo "internal", destinando o campo "external" exclusivamente para comunicações voltadas ao cliente.
  - **Estruturação de Conteúdo Dinâmico**: Mateus Alcova e Renan Santos discutiram a necessidade de textos dinâmicos (título e descrição) para as telas de feedback do processo de refluxo. Ficou definido que esses textos serão armazenados como JSON no banco de dados para permitir flexibilidade e gestão via backoffice.
  - **Riscos de Integridade no CRUD de Motivos**: Renan Santos e Gustavo Bertolino debateram os riscos associados à criação de uma interface de cadastro (CRUD) para os motivos de refluxo. Eles destacaram que a remoção de itens que são referenciados pelo orquestrador poderia comprometer integrações existentes, concordando que o CRUD deve ser implementado com precaução para garantir a integridade das referências.
  - **Plano de Migração de Dados**: A equipe estabeleceu o fluxo operacional para a correção dos dados: primeiro, realizar a cópia das informações do campo "external" para o campo "internal"; em seguida, ajustar o backoffice para considerar o campo "internal"; e, por fim, remover o conteúdo do campo "external". Ficou acordada a criação de uma tarefa para registrar e executar essa operação sequencial.
  - **Especificações de Banco de Dados**: Gustavo Bertolino confirmou que o campo no banco de dados já suporta o formato necessário para armazenar o JSON, sendo definido como tipo texto.
  - **Refatoração de Capacidades de Produto**: Marcelo Rodrigues (Marcelinho) apresentou a refatoração das enums de "product capabilities", que foram organizadas de forma modular. A nova implementação visa melhorar a legibilidade e a documentação técnica por meio de JavaDoc, facilitando o entendimento sobre o racional de negócio das funcionalidades. Gustavo Bertolino confirmou que está realizando a revisão do código (Pull Request).

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wND5xLkFvvX1VLpRaLp9DxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
