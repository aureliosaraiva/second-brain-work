---
title: "[User Account] Daily"
date: 2026-06-11
datetime_madrid: "2026-06-11 16:07"
datetime_brt: "2026-06-11 11:07"
source: gemini-meet-notes
drive_id: 1elcqndMZk2eN1n6T67O7MVSSFvKgmfX2piq7_1D3N_c
drive_url: "https://docs.google.com/document/d/1elcqndMZk2eN1n6T67O7MVSSFvKgmfX2piq7_1D3N_c/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Erika Miwa Takahama, Gustavo Bertolino, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-11_user-account-daily/gemini-7_1D3N_c.md
raw_id: reu-2026-06-11-user-account-daily
---

# [User Account] Daily

## Resumo

Reunião de alinhamento técnico para fluxos de inspeção e reestruturação estratégica dos times de engenharia.

**Dificuldades técnicas e operacionais**
Desenvolvedores relataram conflitos técnicos persistentes com o GitHub Copilot e gargalos operacionais que impactaram a produtividade no desenvolvimento de Pull Requests.

**Interfaces e fluxos definidos**
Equipe validou o comportamento de botões em telas de inspeção após conclusão. Interfaces foram criadas via Figma e a estratégia de notificação ao orquestrador foi confirmada.

**Reestruturação organizacional do time**
Time de User Assets será absorvido pela Orquestração para otimizar recursos. Profissionais realizarão transição de contexto com foco na entrega final das demandas vigentes.

## Detalhes

- **Comentários informais e rotina de trabalho**: Lucas Souza e Thiago Kido discutiram suas dificuldades de locomoção para o local de trabalho na Creditas, mencionando tempos de deslocamento que variam entre 1 hora e 40 minutos a 2 horas. Eles abordaram a rotina de trabalho no escritório, observando que o ambiente fica mais vazio durante a semana. Lucas Souza relatou problemas operacionais intensos (BOP) que impactaram sua produtividade na semana.
  - **Desafios técnicos com Pull Requests e GitHub Copilot**: Thiago Kido relatou dificuldades técnicas com o processo de Pull Requests (PRs), descrevendo um ciclo infinito causado pela automação do GitHub Copilot. A ferramenta gerava comentários e sugestões de ajuste que exigiam revisões constantes, especialmente após operações de rebase para sincronização com a master. Thiago Kido optou por limitar as permissões de execução automática do Copilot para mitigar esse comportamento.
  - **Atualizações de desenvolvimento e pendências técnicas**: Thiago Kido informou que está ajustando alinhamentos visuais em telas do Qode após ter focado anteriormente apenas na resolução de conflitos de código. Thiago Kido também desbloqueou uma tarefa do Gatory e está utilizando o Copilot para identificar possíveis ajustes adicionais. Gustavo Bertolino esclareceu que a tarefa em desenvolvimento possui dependências relacionadas à inspeção e aos gateways de serviço para liberação de rotas ao front-end.
  - **Integrações e mapeamento de backend**: Gustavo Bertolino realizou o mapeamento das integrações necessárias para as telas de aprovação, reprovação e pendência. O foco está em definir como ocorrerá a atualização do status (step) e dos motivos, consultando a equipe de orquestração sobre a necessidade de intermediação do BFF para persistir essas alterações na LAP (Lógica de Apoio à Produção), ou se a integração pode ser feita diretamente.
  - **Desenvolvimento de interfaces e documentação**: Gustavo Bertolino iniciou a criação das interfaces com base no Figma para avançar na decisão assistida. Lucas Souza admitiu atraso na entrega da documentação devido a problemas operacionais com fornecedores, comprometendo-se a concluí-la no Confluence até o meio-dia. Lucas Souza também está coordenando ajustes de design com Érica.
  - **Decisões de UI/UX para fluxos de inspeção**: O grupo discutiu o comportamento da interface após a conclusão de uma tarefa de vistoria. Lucas Souza propôs remover o botão de ação (aprovar/reprovar/pendenciar) após a conclusão, e Gustavo Bertolino sugeriu que, se a vistoria permanecer na lista, o status deve indicar conclusão com botões desabilitados. A decisão final sobre a experiência do usuário, incluindo a exibição da tela de sucesso, será validada com Érica.
  - **Integração de dados e responsabilidades dos sistemas**: Gustavo Bertolino buscou esclarecimentos sobre a origem dos dados de detalhes do cliente exibidos na interface, como nome do fornecedor e data de criação, identificando que algumas informações provêm da LAP ou do CJU (resumo da proposta). Andre Da Silva Cardoso confirmou que os dados do resumo da proposta já estão desenvolvidos.
  - **Validação da estratégia de notificação de orquestrador**: Gustavo Bertolino e Andre Da Silva Cardoso discutiram a estratégia técnica para atualizar os estados na LAP. A intenção é que o backoffice interaja diretamente com a LAP para atualizar o passo e os motivos, permitindo que o orquestrador seja notificado dessa alteração e prossiga com o fluxo da esteira, evitando redundâncias na arquitetura.
  - **Reestruturação da equipe e transição de contexto**: Andre Da Silva Cardoso anunciou oficialmente que o time de User Assets será absorvido pelo time de Orquestração, liderado por Renan Santos. O objetivo é otimizar o uso de recursos, garantindo que profissionais como Thiago Kido tenham contextos variados e não fiquem restritos a uma única área. A transição envolverá repasse de roadmap e conhecimento.
  - **Movimentação de profissionais e roadmap de transição**: Lucas Souza compartilhou que passará para o time de cartão de crédito, enquanto Érica se juntará à equipe de orquestração. Lucas Souza está realizando a transferência de contexto e priorização de roadmap para a Product Manager (PM), Tati, garantindo que a entrega da vistoria atual seja finalizada antes da transição total. Andre Da Silva Cardoso ressaltou que a estrutura organizacional é flexível e pode ser revista conforme a evolução dos desafios de negócio.
  - **Encerramento e alinhamento final**: Os participantes confirmaram que as dúvidas sobre a reestruturação foram sanadas. Gustavo Bertolino sugeriu a revisão e organização das documentações atuais da equipe antes da transferência completa para o novo time, garantindo que o conhecimento acumulado seja preservado.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZNeAcYtvg7pJiUlzQtAjDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
