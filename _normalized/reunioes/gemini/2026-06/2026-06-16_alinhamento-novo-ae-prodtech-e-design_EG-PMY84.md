---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-06-16
datetime_madrid: "2026-06-16 16:46"
datetime_brt: "2026-06-16 11:46"
source: gemini-meet-notes
drive_id: 1OghwpvGZV5jNptqWqLDNKcFjK4J3-aLDB_4EG-PMY84
drive_url: "https://docs.google.com/document/d/1OghwpvGZV5jNptqWqLDNKcFjK4J3-aLDB_4EG-PMY84/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-16_alinhamento-novo-ae-prodtech-e-design/gemini-EG-PMY84.md
raw_id: reu-2026-06-16-alinhamento-novo-ae-prodtech-e-design-2
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Reunião definiu estrutura de decisões assistidas e fluxos de pendência via motivos em vez de botões específicos.

**Arquitetura de fluxos decisórios**
O grupo definiu que a interface utilizará apenas botões de aprovar e rejeitar. O orquestrador identificará o fluxo subsequente com base nos motivos selecionados, garantindo flexibilidade na arquitetura.

**Segurança e dados sensíveis**
Decidiu-se que notas e motivos internos de análise não serão copiados automaticamente para a linha do tempo pública. O acesso a informações confidenciais será restrito e controlado por permissões.

**Interface e formalização futura**
A tela de formalização foi postergada para o lançamento em massa, priorizando ajustes na nomenclatura de observações. O desenvolvimento dependerá da finalização dos controles de permissão por área.

## Detalhes

- **Contextualização da agenda**: Renan Santos, Ronaldo Dias, Tatiana Nogueira, Renato Filippelli e Rafaela Grochewski iniciaram a reunião discutindo a pauta, que envolve o fluxo de decisões assistidas e o processamento de recusas ou pendências em uma tela específica de agenda, aguardando a entrada de Aurélio Saraiva para alinhar os próximos passos.
  - **Apresentação do fluxo de decisões assistidas**: Renan Santos apresentou a proposta de aplicação onde o usuário tem opções de "pendenciar" e "reprovar", sendo que a opção de "aprovar" é mantida como padrão. O objetivo é discutir as ações desencadeadas por essas escolhas e sua conformidade com a arquitetura do sistema.
  - **Definição de pendência e rejeição**: Foi esclarecido que "pendenciar" não equivale a uma reprovação da proposta, mas sim a uma conclusão de tarefa com uma pendência que permite ao usuário refazer a ação ou enviar novos documentos. Em contrapartida, "reprovar" é uma ação que, na visão discutida, levaria ao descarte da proposta.
  - **Exemplos de fluxo de trabalho em Home e operações**: Ronaldo Dias e Aurélio Saraiva trouxeram exemplos práticos, como solicitações de vistoria em operações de "Home" que exigem laudos de parceiros, ou processos manuais de cadastro em seguros, onde tarefas de backoffice são necessárias para avaliar informações antes da decisão final.
  - **Arquitetura e flexibilidade do fluxo**: Eduardo Maçan e Renato Filippelli enfatizaram a necessidade de evitar regras rígidas (hardcoded) no orquestrador, defendendo que o status definido deve permitir que entidades externas resolvam as pendências, mantendo a flexibilidade da arquitetura.
  - **Responsabilidade na gestão de falhas**: Aurélio Saraiva pontuou que, embora componentes (como o de biometria) gerenciem suas próprias tentativas de erro, o orquestrador é quem deve decidir os próximos passos após a conclusão de uma tarefa, como reabrir uma etapa caso haja uma pendência.
  - **Uso de motivos para bifurcação do fluxo**: Renato Filippelli e Aurélio Saraiva concordaram que os motivos (reasons) devem ser a base para a bifurcação do fluxo, com o orquestrador identificando o tipo de motivo para decidir se a proposta deve ser descartada ou se deve haver um refluxo para o cliente ou comercial.
  - **Opções de interface e botões de ação**: Renan Santos discutiu se seria necessário manter um botão separado de "pendenciar" ou se apenas "aprovar" e "reprovar" seriam suficientes, visto que o motivo selecionado é o que define a ação de fundo.
  - **Clareza da interface para o usuário**: Erika Miwa Takahama reforçou que, independentemente da interface, é vital que o analista compreenda claramente a decisão que está tomando, especialmente a diferença entre recusa e pendência. Foi sugerido que a interface deve tornar explícito o impacto da escolha do motivo.
  - **Cenários de fraude**: Erika Miwa Takahama destacou que casos de fraude são distintos, pois geralmente implicam em recusa imediata e definitiva, ao contrário de pendências onde a adição de garantias ou participantes pode salvar a operação.
  - **Decisão sobre a interface de aprovação e rejeição**: O grupo decidiu seguir a proposta de Renato Filippelli de utilizar apenas botões de aprovar e rejeitar, utilizando o motivo selecionado para que o orquestrador determine o fluxo subsequente, mantendo a responsabilidade de tomada de decisão alinhada à arquitetura.
  - **Integração técnica e identificadores de motivos**: Foi discutido que o front-end deve acessar os detalhes dos motivos via IDs na análise. O orquestrador não precisa conhecer o motivo detalhado, apenas o "tipo" de ação que ele gera (ex: descarte, refluxo comercial, refluxo cliente), conforme proposto por Aurélio Saraiva.
  - **Gestão de notas e comentários**: O grupo discutiu a problemática de copiar notas de tarefas para a timeline pública de aplicações, o que geraria exposição de dados sensíveis ou informações privadas de análise.
  - **Privacidade e segurança de dados**: Aurélio Saraiva e Ronaldo Dias concordaram que informações privadas, como motivos de fraude ou análises internas, não devem ser misturadas com o histórico público (notas) acessível a áreas como comercial ou CX, evitando vazamento de dados sensíveis.
  - **Estratégia de visualização e controle de acesso**: Ficou acordado que, para a versão 1, não haverá cópia automática de notas. A visualização de detalhes de análise será restrita e poderá ser implementada futuramente em uma aba específica no visualizador, dependendo da definição dos controles de permissão que estão no roteiro de entrega da equipe.
  - **Necessidade da aba de formalização**: Aurelio Saraiva argumenta que a nova tela de formalização não é necessária para o estágio inicial de testes, dado que uma equipe reduzida de duas pessoas consegue alinhar as tarefas facilmente. Entretanto, para o lançamento massivo, com a expansão para 50% do público e uma equipe de 10 a 15 pessoas, Aurelio Saraiva destaca a necessidade indispensável dessa tela para gerenciar a complexidade do fluxo. Renan Santos concorda com a avaliação e pontua que o desenvolvimento da aba dependerá da finalização do permissionamento.
  - **Sugestão de alteração de interface (UI/UX)**: Renan Santos propõe alterar o rótulo do campo "adicionar nota" para evitar que usuários acreditem erroneamente que o conteúdo será enviado a um bloco de notas, uma vez que a funcionalidade opera em uma estrutura separada. Ronaldo Dias sugere utilizar termos como "observação" ou "descrição" para melhor contextualização, mencionando que o termo "observação" já é aplicado no tarefador de home.
  - **Categorização, permissionamento e encerramento**: Renan Santos esclarece que as dúvidas sobre reprovação e pendência foram superadas, pois ambas as ações geram estruturas semelhantes, e confirma que o permissionamento é definido por área de risco. Renato Filippelli confirma que não há alterações necessárias na estrutura da lista de motivos de experiência. Renan Santos planeja atualizar a documentação com os tópicos discutidos e alinhar os pontos restantes com Gustavo para finalizar o processo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=BdazCxAgF5I1zoC9lfVyDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
