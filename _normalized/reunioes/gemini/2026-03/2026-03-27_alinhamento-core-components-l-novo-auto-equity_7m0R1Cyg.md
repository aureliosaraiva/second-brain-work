---
title: Alinhamento Core Components l Novo Auto Equity
date: 2026-03-27
datetime_madrid: "2026-03-27 19:42"
datetime_brt: "2026-03-27 15:42"
source: gemini-meet-notes
drive_id: 1XwBwUdkEj746HO2aKI_k4WgzWR0igfe9ADv7m0R1Cyg
drive_url: "https://docs.google.com/document/d/1XwBwUdkEj746HO2aKI_k4WgzWR0igfe9ADv7m0R1Cyg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, Andre Da Silva Cardoso, André Paz, Aurelio Saraiva, Daniel Gonçalves, Eduardo Maçan, Erika Miwa Takahama, Guilherme Malinski, Henrique Luiz Sousa, Jovana Caetano, Leonardo Sciola, Lucas Souza, Marcelo Rodrigues (Marcelinho), Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Rudolfo Borges Oliveira, Tatiana Nogueira, Tulio Coelho Lemos Freitas]
absent: [Eduardo Costa, Gabriela Marques, Miriam Komatsu, Rafaela Grochewski, Raul Sobota, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-27_alinhamento-core-components-l-novo-auto-equity/gemini-7m0R1Cyg.md
raw_id: reu-2026-03-27-alinhamento-core-components-l-novo-auto-equity
---

# Alinhamento Core Components l Novo Auto Equity

## Resumo

Reunião de alinhamento revisou o roadmap do Q2 e o controle do PMO, definindo a responsabilidade do CJ Tools no Portal de Operações e debatendo a necessidade urgente de testes end-to-end.

**Roadmap Q2 e PMO**
Foi apresentado o roadmap de Q2, incluindo o fluxo de fallback para consultores e o Portal de Operações. Tatiana Nogueira iniciou a revisão do controle PMO, solicitando que os PMs atualizem as descrições e o status dos itens.

**Portal de Operações Estruturado**
O papel do CJ Tools no Portal de Operações foi alinhado, sendo responsável apenas pela V1 de visualização de propostas. A descontinuação do backoffice existente é o objetivo, mas 1 perfil ainda poderá utilizar a interface antiga.

**Urgência de Testes End-to-End**
A equipe deve focar na resolução de ajustes para garantir testes de ponta a ponta na próxima terça-feira. Aurelio Saraiva enfatizou que os testes são cruciais para validar o orquestrador e o fluxo de navegação com dados mockados.

## Detalhes

- **Assuntos Iniciais e Abertura da Reunião**: Tatiana Nogueira abriu a reunião, inicialmente aguardando mais participantes e pedindo um recado de Ronaldo Dias. Ronaldo Dias informou que precisaria se ausentar às 15h30 e lembrou a todos sobre a necessidade de completar o treinamento rápido de prevenção ao assédio.
  - **Alinhamento do Controle de PMO e Roadmap de Q2**: Tatiana Nogueira comunicou que está estruturando um controle de PMO em Sheets e que na próxima segunda-feira alinhará com o Léo de PPMA para integrar tudo no Jira. Antes de revisar o PMO, eles compartilhariam o roadmap de Q2, que foi apresentado aos principais stakeholders (Lucas Esperanzini e Spabel) e pode passar por ajustes.
  - **Definição do Papel do CJ Tools no Portal de Operações**: Tatiana Nogueira buscou alinhar o papel do CJ Tools (Customer Journey Tools) no portal de operações, esclarecendo que eles serão responsáveis apenas pela primeira entrega, que é a visualização. As demais partes, como personalização e abas específicas (vistoria, comprovação de renda), serão desenvolvidas por \*squads\* específicas.
  - **Detalhes da Visualização do Portal de Operações (V1)**: Erika Miwa Takahama detalhou a primeira entrega, mostrando a tela de busca para o usuário pesquisar clientes e propostas, com uma pequena alteração para incluir um \*dropdown\* para cenários de seguros. Na V1, a visualização se concentrará nas informações básicas da proposta, um resumo, \*status\*, condições, taxas e histórico.
  - **Próximas Versões e Responsabilidades do Portal de Operações**: Erika Miwa Takahama explicou que a V2 do portal já considera incluir dados pessoais e de veículos. Reforçando o alinhamento, ela confirmou que todas as entregas iniciais serão apenas de visualização, e a responsabilidade pela edição e implementação de novas abas (como vistoria ou biometria) caberá a cada time.
  - **Escopo e Continuidade do Portal de Operações**: Lucas Souza confirmou que, por enquanto, o objetivo é descontinuar o \*backoffice\* existente e migrar para o portal de operações. Tatiana Nogueira observou que a descontinuação total talvez não seja possível, pois um perfil ainda utilizará a interface antiga, e Guilherme Malinski questionou se o foco inicial no Q2 seria apenas na formalização. Aurelio Saraiva esclareceu que o portal será para tudo relacionado ao cenário, mas a formalização é a prioridade no momento, sem edição.
  - **Roadmap de Q2 e Pontos de Discussão**: Tatiana Nogueira apresentou o roadmap: Q1 foca no perfil ouro, e Q2 incluiria um fluxo de \*fallback\* para o consultor, novos perfis (assinatura, vistoria, etc.), o portal de operações e o desenvolvimento do \*hub\*. O portal de operações para atendimento ao cliente e a régua de comunicação completa são pontos em discussão para Q2 ou Q3, sendo que a régua de comunicação pode ser antecipada.
  - **Estratégia para o Fluxo de Fallback (Q2)**: Aurelio Saraiva buscou esclarecimento sobre o fluxo de \*fallback\* para o consultor, confirmando que o direcionamento seria para a esteira antiga. Tatiana Nogueira indicou que a solução seria temporária e, portanto, poderia ser algo de baixo ou zero esforço, como uma fila em Google Sheets, especialmente se o atendimento ao cliente for implementado no Q2. Ronaldo Dias sugeriu explorar soluções \*low code\* ou gerar o \*application\* na esteira antiga para simplificar a operação.
  - **Revisão e Acompanhamento do PMO**: Tatiana Nogueira iniciou a revisão do controle PMO, solicitando a colaboração de cada PM para preencher a descrição dos itens e atualizar os \*status\*. O componente da tela de oferta está em desenvolvimento, e o OTP está na fase de testes, aguardando testes integrados.
  - **Status da Documentoscopia e Biometria**: Guilherme Malinski informou que a evolução da documentoscopia (incluindo a solução adicional de validação Certa) começou em Q1 e será finalizada em Q2. Renato Filippelli questionou se o componente de documentoscopia atualizaria os dados em \*person\*, e Aurelio Saraiva esclareceu que os dados são enviados para \*document\* e não há processo para alimentar \*person\*.
  - **Discussão sobre a Necessidade de RG no Contrato**: Renato Filippelli levantou a necessidade de dados do documento, como RG, para gerar o contrato. Guilherme Malinski argumentou que o contrato para perfil ouro (auto) requer apenas nome completo e CPF e que o OCR não é usado na documentoscopia para esse perfil. Eles concordaram que Guilherme Malinski fará um \*double check\* com a Elisa (PM de Finops) e Miriam para confirmar a necessidade do RG em outros produtos, como consignado, antes de qualquer ação adicional.
  - **Discussão e Antecipação de Dados Adicionais**: Lucas Souza confirmou que o Pix está em desenvolvimento e Dados Adicionais começam na sequência, sem novidades. Dada a semana mais curta devido ao feriado, Rudolfo Borges Oliveira sugeriu que a equipe se divida, com eles puxando Dados Adicionais, enquanto outros concluem o Pix.
  - **Atualização do Componente de Resumo e Contrato**: Tatiana Nogueira confirmou que o componente de resumo (sem opção de edição) está pronto, sendo uma parte do componente de contrato. Guilherme Malinski informou que o componente de contrato está quase pronto para uso, necessitando apenas de um ajuste que está em validação. Aurelio Saraiva confirmou que o fluxo de \*token\* continua para o \*click sign\*.
  - **Alinhamento de Políticas e Integração BSP Contract**: Renan Santos esclareceu que a "política de contrato" é, na verdade, uma etapa de análise de formalização, e a integração com BSP Contract pode ser excluída do planejamento. Ele apontou a necessidade de parametrização no BSP para evitar o pagamento automático, uma tarefa que Guilherme Malinski verificará com o Natã.
  - **Ajustes na Chamada BSP Contracts e Políticas**: Ronaldo Dias e Renato Filippelli confirmaram que a chamada para o BSP Contracts já está implementada para receber apenas o \*laiped\*. Renan Santos pediu que a "Política de Contrato" e "Política no Customer" fossem tratadas como etapas distintas, e ambos os itens foram classificados como "A iniciar".
  - **Itens Adicionais no PMO e Acompanhamento**: Tatiana Nogueira confirmou a inclusão de itens adicionais na planilha PMO, como as evoluções em \*loan application\* e o fornecedor \*Tempro\*. Eles adicionaram um item para a segmentação do público/esteiras para chavear o fluxo para a nova esteira, que já está em desenvolvimento.
  - **Status Geral e Foco em Testes End-to-End**: A planilha de PMO indicou 27% do projeto concluído, com metade em desenvolvimento. Aurelio Saraiva enfatizou a urgência de realizar testes de ponta a ponta (end-to-end) na terça-feira seguinte, mesmo com dados \*mockados\*, para garantir que as peças se encaixem e que a navegação funcione, priorizando o orquestrador e o orquestrador \*frontend\*.
  - **Comprometimento da Equipe e Próximos Passos**: Aurelio Saraiva e Renan Santos solicitaram que a equipe cancelasse reuniões na segunda-feira para focar totalmente em resolver os ajustes e garantir os testes. Tatiana Nogueira agendou uma reunião para a quarta-feira à tarde para realizar os testes.
  - **Consideração da Administração de Features (Build and Own)**: Eduardo Maçan trouxe um ponto conceitual, sugerindo que a administração de uma nova \*feature\* deveria ser parte da entrega do produto, evitando a dependência do time de desenvolvimento para ajustes ou relatórios. Ele reforçou a filosofia de que cada time deve ser responsável pela administração daquilo que constrói dentro do portal de operações.

## Próximos passos

- Guilherme Malinski irá confirmar com a Miriam e Elisa sobre a dependência de RG para contrato no consignado e avisar no canal.
  - Guilherme Malinski irá verificar com o Natã a parametrização na BSP para (1) não pagar automaticamente, e (2) definir onde o contrato deve chegar (SMS ou e-mail).
  - Rudolfo Borges Oliveira irá se dividir com o time (Kid e David) para concluir o que tiver de Pix, e puxar a parte de dados adicionais na próxima semana.
  - Renan Santos irá organizar a squad para cortar refinamentos e focar na garantia da entrega da navegação da esteira na segunda-feira.
  - Tatiana Nogueira irá puxar uma reunião e enviar um convite para a quarta-feira à tarde para o teste da esteira.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=vTBh5h6Nd07Pber221M0DxIPOAIIigIgABgFCA&detailid=standa
