---
title: Alinhamento Backoffice Seguros
date: 2026-04-02
datetime_madrid: "2026-04-02 19:13"
datetime_brt: "2026-04-02 14:13"
source: gemini-meet-notes
drive_id: 18Szme5PGZfYXp4uHtIKiuxoO_VRABk76t8Ttiuu12PM
drive_url: "https://docs.google.com/document/d/18Szme5PGZfYXp4uHtIKiuxoO_VRABk76t8Ttiuu12PM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: fabiana.mendes@creditas.com
language: null
guests: [Aurelio Saraiva, Fabiana Mendes (Fabi), Jonattas Pedroso, Nathalie Lopes]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-02_alinhamento-backoffice-seguros/gemini-tiuu12PM.md
raw_id: reu-2026-04-02-alinhamento-backoffice-seguros
---

# Alinhamento Backoffice Seguros

## Resumo

A reunião abordou o desenvolvimento da tela de busca e filtros de propostas de seguro, definindo escopos de equipe e a estrutura de dados na LEP para status e tipos de produto.

**Desenvolvimento da Tela de Propostas**
A equipe de Nathalie focará em adicionar filtros e informações de seguros na tela base, enquanto a equipe de Jonattas cuidará da implementação do *back-end*. O filtro de status da proposta estará disponível, mas a especificidade dos status de seguros exige cautela na busca por campos prontos na LEP.

**Status, Steps e Estrutura de Timeline**
Foi esclarecido que 'status' é universal, e 'steps' (etapas) detalham o progresso, sendo o ponto de filtragem das propostas. A equipe foi orientada a usar os 3 tipos de *steps* da LEP (classificação, *backoffice* e automáticas) para estruturar a visualização da *timeline* do histórico.

**Filtros de Tipo e Mapeamento de Funções**
O tipo de seguro (novo, congênere, renovação) será tratado como *tags* ou marcadores, evitando inflar o *Enum* de produto, pois a mudança é operacional e não de *workflow*. A LEP deve ser usada para mapear múltiplos papéis (roles) específicos de seguros para as pessoas envolvidas no processo.

## Detalhes

- **Desenvolvimento da Tela de Busca de Propostas e Filtros de Seguro**: Nathalie Lopes esclareceu que a equipe de CJ Tools é responsável pela tela base de busca de propostas, acessada por "buscar proposta". A equipe de Nathalie e Fabiana Mendes (Fabi) focará em adicionar informações específicas do produto de seguros na segunda linha, como os filtros. Jonattas Pedroso confirmou que a equipe adicionará as informações e filtros, já que os componentes da tela base estão prontos, e o esforço principal será no \*back-end\*.
  - **Implementação de Filtros de Status da Proposta**: Foi confirmado que o filtro de busca por status da proposta estará disponível. Aurelio Saraiva sugeriu que a equipe verifique se todos os filtros necessários estão na LEP (Lap) para evitar a criação de novos campos adicionais, mas Fabiana Mendes (Fabi) e Filipe França acreditam que os status de seguros são muito específicos e podem não estar presentes.
  - **Diferença entre Status e Steps (Etapas)**: Aurelio Saraiva explicou que o "status" é universal para todas as propostas (em andamento, finalizada com sucesso ou descartada), enquanto "steps" (etapas) detalham o progresso, como negociação ou envio à seguradora. A equipe de Jonattas Pedroso deverá notificar o \*step\* na aplicação a cada mudança, pois é onde a filtragem é realizada.
  - **Tipos de Steps (Etapas) e Estrutura de Timeline**: Aurelio Saraiva informou que existem três tipos de \*steps\* que podem ser criados na LEP: classificação (ações do cliente), \*backoffice\* (ações manuais internas) e automáticas (ações de \*background\*, como precificação). O time de Jonattas Pedroso foi encorajado a utilizar essa mesma estrutura para visualizar a \*timeline\* e o histórico da proposta, que será carregada automaticamente.
  - **Discussão sobre o Status do Step e Estrutura de Lead**: Nathalie Lopes questionou se existe um status para os \*steps\* (como \*pending\*, concluída, ou falha), e Aurelio Saraiva confirmou que isso é opcional na estrutura. A equipe decidiu que não será necessário o status de \*lead\* no início, focando no controle por nível de \*step\*. O status principal na lista (na tela de listagem) continuará sendo o status do \*lead\* (em andamento, finalizado/emitido ou descartado) já definido, e os \*steps\* representarão o status da venda.
  - **Filtros por Tipo de Produto (Seguro Novo, Congênere e Renovação)**: Fabiana Mendes (Fabi) levantou a necessidade de filtros por tipo de seguro (novo, congênere e renovação), que não se encaixam como etapas (\*steps\*). Aurelio Saraiva afirmou que, se houver diferentes classificações de produto, deve-se criar entradas no \*Enum\* (listagem) de produto, mas Jonattas Pedroso sugeriu que isso poderia inflar a categoria "Seguro".
  - **Implicações de Negócio do Filtro de Tipo e Resolução**: Filipe França defendeu que o tipo de seguro é crucial para o consultor, pois muda o fluxo de negócio e as especificações importantes, por exemplo, o filtro é vital porque diferentes equipes de vendas lidam com diferentes tipos de seguro (novo versus renovação). Aurelio Saraiva concordou que, se a mudança for apenas operacional (\*tags\*) e não de \*workflow\*, não faria sentido criar três tipos de produto. A conclusão foi que esses tipos seriam tratados como \*tags\* ou marcadores, mantendo o produto principal como "seguro".
  - **Definição da Área de Desenvolvimento e Componentes Padrão**: Fabiana Mendes (Fabi) perguntou sobre o escopo do trabalho após clicar no cliente, e Jonattas Pedroso e Aurelio Saraiva confirmaram que a equipe terá autonomia para desenvolver a área do \*header\* para baixo, que consiste em painéis React. Filipe França informou que a base desses componentes já está sendo padronizada com Érica. Nathalie Lopes e Aurelio Saraiva esclareceram que algumas abas, como a \*timeline\* de histórico de \*steps\* e a aba de dados pessoais do cliente, são genéricas (padrão/default) para todos os produtos.
  - **Mapeamento de Funções de Pessoas na LEP**: Filipe França perguntou como lidar com informações específicas de seguros, como a distinção entre o titular do seguro e o motorista principal. Aurelio Saraiva explicou que a LEP permite definir múltiplos papéis para diferentes pessoas envolvidas no processo, como tomador do empréstimo, proprietário do veículo ou responsável pelo pagamento. A equipe de Jonattas Pedroso deve garantir que esses papéis ("rolas") estejam cadastrados na LEP.
  - **Questões Técnicas sobre a Criação de Novas Abas**: Fabiana Mendes (Fabi) questionou a aplicação técnica para a criação de abas personalizadas, como "Cotações". Aurelio Saraiva indicou que a criação ocorreria dentro do pacote de seguros no \*back-end\* como um componente React. Ele sugeriu uma reunião técnica futura para abrir o código e detalhar essas estruturas, pois o tópico se tornaria muito abstrato para a reunião atual.
  - **Revisão da Estrutura do Header e Tags**: Filipe França e Nathalie Lopes concordaram que precisam verificar as informações de dados pessoais construídas por Érica e as necessidades específicas de seguros. Eles também devem alinhar como funcionará a funcionalidade de adicionar \*tags\* no \*header\*, pois o desenho original de Érica não incluía essa opção, embora o time de Filipe tenha visto um desenho com tags em \*Cool Tools\*.
  - **Agendamento de Reunião Técnica de Acompanhamento**: Aurelio Saraiva se comprometeu a agendar uma reunião técnica para a próxima segunda-feira, se possível, com Filipe França, Fabiana Mendes (Fabi) e Jonattas Pedroso, com o objetivo de abrir o código-fonte e revisar as estruturas em mais detalhes.

## Próximos passos

- \[Fabiana Mendes (Fabi), Jonattas Pedroso, O grupo\] Desenvolver Filtros: Desenvolver filtros de status da proposta. Verificar se todos os filtros necessários estão disponíveis na LAP, criando campos adicionais se for preciso.
  - \[Jonattas Pedroso\] Verificar Papéis: Encontrar e verificar as rolas (papéis) necessárias para o produto seguros na LAP.
  - \[Filipe França\] Alinhar Dados: Verificar as informações e dados pessoais padrão que estarão disponíveis versus as necessidades específicas de seguros.
  - \[Nathalie Lopes\] Validar Tags: Verificar com Érica o formato das tags no cabeçalho e confirmar se a funcionalidade de adicionar tags existe em outros produtos.
  - \[Aurelio Saraiva\] Agendar Reunião: Agendar uma reunião técnica (possivelmente na segunda-feira) com Fabi e Jonathan para abrir o código e entender as estruturas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6W8Py4gGO8uAWnbJeoh3DxIQOAIIigIgABgDCA&detailid=standa
