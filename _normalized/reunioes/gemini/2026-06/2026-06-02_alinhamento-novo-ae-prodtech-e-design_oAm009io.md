---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-06-02
datetime_madrid: "2026-06-02 16:09"
datetime_brt: "2026-06-02 11:09"
source: gemini-meet-notes
drive_id: 1XtV_07JKoPALbLnQhYHSS2DlFQ-bfO32mHaoAm009io
drive_url: "https://docs.google.com/document/d/1XtV_07JKoPALbLnQhYHSS2DlFQ-bfO32mHaoAm009io/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Lucas Satiro, Rafaela Grochewski, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Gabriela Marques, Leonardo Sciola]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-02_alinhamento-novo-ae-prodtech-e-design/gemini-oAm009io.md
raw_id: reu-2026-06-02-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Reunião abordou simplificação da interface do Hub e planejamento estratégico com cronogramas de rollout definidos.

**Simplificação da Interface**
Decidiu-se simplificar o fluxo inicial do Hub removendo elementos visuais complexos para acelerar o desenvolvimento. A equipe adotou uma abordagem sequencial linear, priorizando o botão de ação principal.

**Handoff e Design System**
A equipe planeja utilizar o Modelo de Protocolo de Contexto para integrar Figma e código, com foco em flexibilidade textual dinâmica. O projeto servirá como caso de teste para eficiência técnica.

**Planejamento e Rollout**
Estabeleceu-se o uso de datas regressivas para metas de expansão, focando no perfil Ouro para agosto. Processos complexos serão avaliados para priorizar automação eficiente versus operação manual.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Introdução e Atualização da Equipe**: A reunião começa com uma breve interação casual, seguida por Ronaldo Dias que menciona a evolução positiva da equipe. É notada a presença de Raul Sobota, que retorna ao grupo, e há uma expectativa sobre a possível integração de Malvara, o que completaria o time.
  - **Simplificação da Experiência no Hub**: Ronaldo Dias propõe simplificar a primeira versão do Hub para acelerar a entrega. O desafio técnico envolve um mecanismo de "guardrail" que redireciona o usuário para garantir uma sequência específica de atividades. A sugestão é tornar o fluxo inicial mais linear, possivelmente eliminando a necessidade de setas ou interações paralelas em atividades pendentes, focando apenas no botão de ação principal, o que simplificaria a implementação do front-end.
  - **Usabilidade e Design da Interface**: Raul Sobota e Rafaela Grochewski discutem o impacto da remoção das setas indicativas de atividades pendentes. Rafaela observa que testes de usabilidade indicaram que os usuários tendem a seguir o botão sequencial de "continuar" no topo da página, em vez de interagir com itens da linha do tempo. A equipe concorda com a estratégia de faseamento: remover as setas inicialmente para simplificar o desenvolvimento e reintroduzi-las futuramente, conforme necessário.
  - **Atualizações do Design System**: Raul Sobota esclarece que algumas mudanças na interface do Hub decorrem de atualizações no design system. Ele menciona que os arquivos no Figma serão atualizados em breve para refletir esses novos componentes.
  - **Flexibilidade de Texto no Hub**: Ronaldo Dias levanta uma preocupação sobre a rigidez dos textos na interface, como "próxima etapa", que podem ficar desatualizados caso o fluxo da esteira mude. Eduardo Maçan sugere utilizar chaves identificadoras para carregar textos de forma dinâmica atrelados à próxima etapa, garantindo maior flexibilidade e evitando a manutenção constante de textos fixos.
  - **Piloto de Handoff com MCP e Figma**: Raul Sobota propõe utilizar o Hub como um caso de teste para realizar o handoff direto do Figma para o código utilizando o Modelo de Protocolo de Contexto (MCP). Ronaldo Dias indica que o alinhamento deve ser feito com Mateus e Mariana Munari. Aurelio Saraiva reforça a necessidade de estabelecer um limite de tempo (timebox) para esse experimento; caso a complexidade seja alta ou a geração de código não seja eficiente, a equipe deve retornar ao método tradicional para não comprometer os prazos.
  - **Definição de Prazos e Datas de Rollout**: Aurelio Saraiva expressa preocupação com a falta de datas definidas para os rollouts após a primeira entrega. Tatiana Nogueira explica que a equipe está preenchendo uma planilha com tarefas e prazos. O grupo concorda que, em vez de esperar por um consenso total, é necessário definir datas específicas de forma ativa e trabalhar de trás para frente para atingir as metas.
  - **Estratégia de Rollout e Indicadores de Performance**: Ronaldo Dias argumenta que, além da data de rollout, é crucial monitorar métricas de conversão e elegibilidade da esteira. Ele cita o exemplo da área de seguros, que utiliza marcos chaves como gatilhos para avançar na expansão. Eduardo Maçan corrobora essa visão, lembrando as metas de crescimento de 30% no terceiro trimestre e 90% no quarto trimestre, enfatizando que é necessário desdobrar esses objetivos para planejar os checkpoints de desenvolvimento.
  - **Planejamento do Programa de Modernização**: Tatiana Nogueira revisa os slides de roadmap e identifica a necessidade de ajustar a visão entre os projetos individuais e o objetivo agregado. Ela sugere utilizar a reunião de componentes principais (Core Components) desta sexta-feira, às 11 horas, para atuar como um PMO geral do programa, onde a equipe definirá e comunicará as datas oficiais para todos os squads envolvidos.
  - **Cronograma para Elegibilidade e Expansão**: Tatiana Nogueira e Aurelio Saraiva discutem a viabilidade de ter todos os perfis elegíveis à nova esteira até o final de julho. A estratégia inclui iniciar a expansão em agosto, começando pelo perfil "Ouro" e deixando perfis mais sensíveis para o quarto trimestre. Observa-se que tarefas relacionadas a débitos e parceiros externos devem ser acomodadas ao longo do terceiro trimestre.
  - **Gestão de Usuários de Retorno**: Tatiana Nogueira questiona o tratamento de usuários de retorno ("Return"). Aurelio Saraiva confirma que esse público está incluído na meta de 90%, mas destaca desafios técnicos relacionados à autenticação e recuperação de conta. Ronaldo Dias menciona a funcionalidade de reviver um lead do ponto onde parou, embora pondere sobre as limitações técnicas atuais comparadas à esteira antiga.
  - **Automação versus Processos Manuais**: Aurelio Saraiva sugere que a equipe avalie quais processos não valem o esforço de automatização imediata, podendo ser tratados de forma manual para priorizar a entrega. Ele cita como exemplo burocracias externas que poderiam ser geridas operacionalmente. Tatiana Nogueira encerra a discussão comprometendo-se a refinar as datas e compartilhar os updates via Slack.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=VsZNNEiZlNevCY7VWicODxISOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
