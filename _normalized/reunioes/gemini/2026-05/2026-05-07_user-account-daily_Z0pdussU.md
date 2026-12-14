---
title: "[User Account] Daily"
date: 2026-05-07
datetime_madrid: "2026-05-07 15:45"
datetime_brt: "2026-05-07 10:45"
source: gemini-meet-notes
drive_id: 1ZEFjOtkzwqWqi1Cp0Pkhv70zjfBN9by5X3TZ0pdussU
drive_url: "https://docs.google.com/document/d/1ZEFjOtkzwqWqi1Cp0Pkhv70zjfBN9by5X3TZ0pdussU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-07_user-account-daily/gemini-Z0pdussU.md
raw_id: reu-2026-05-07-user-account-daily
---

# [User Account] Daily

## Resumo

Reunião de alinhamento técnico para discutir status de produção, implementação de spike e configurações de polling.

**Status de produção e Spike**
Problemas de acentuação foram corrigidos em produção. Implementação do spike exigirá substituição de 2 endpoints e criação de novo cliente.

**Análise da aba vistoria**
Análise da aba de vistoria está em curso. Status detalhados serão enviados para conferência posterior.

**Configurações de polling**
Decisão de definir tempo máximo para polling via variável de ambiente. Refinamento técnico foi remarcado para amanhã às 15h.

## Detalhes

- **Ajuste de Acentuação e Status de Produção**: O DAVID ALVES PEREIRA informou que o problema de acentuação foi resolvido e o \*Pull Request\* já foi concluído e está em produção. A ERIKA MIWA TAKAHAMA questionou sobre o problema de acentuação, sugerindo conferir se o componente ATP (Autenticação pelo Menos) também apresentava o mesmo problema, mas DAVID ALVES PEREIRA confirmou que apenas a página em questão estava sem acentuação.
  - **Implementação do Spike e Atividades Associadas**: O DAVID ALVES PEREIRA detalhou que o \*Spike\* resultou em apenas uma atividade e será necessário trocar dois \*endpoints\* e criar um novo cliente. O desenvolvimento exigirá a remoção de chamadas e clientes existentes, e a parte mais demorada será o teste em \*stage\*, onde a autenticação pode ser realizada. O DAVID ALVES PEREIRA planeja começar o desenvolvimento e os testes imediatamente, desde que isso não atrapalhe os testes do pessoal de \*auto-equity\*.
  - **Análise da Aba de Vistoria e Status de Trabalho**: O THIAGO KIDO mencionou que eles ainda estão analisando a aba de vistoria do portal de operações e se comprometeu a enviar à ERIKA MIWA TAKAHAMA todos os \*status\* para a conferência dos status detalhados.
  - **Discussão sobre o Uso de Polling e a Retirada da Credito**: O ANDRE DA SILVA CARDOSO levantou uma preocupação sobre a ambiguidade no uso futuro do \*polling\*, citando uma resposta de Renan que indicava que eles ainda o usariam. O ANDRE DA SILVA CARDOSO planeja buscar esclarecimentos com Aurélio, pois há incerteza sobre se devem manter o \*polling\* ou aguardar uma nova solução, o que poderia resultar em retrabalho posterior.
  - **Desafios na Configuração do Polling**: O DAVID ALVES PEREIRA e o ANDRE DA SILVA CARDOSO discutiram a dificuldade em definir as configurações do \*polling\*, como o tempo de espera e a quantidade de requisições, já que não há como saber quanto tempo o cliente levará para realizar a vistoria. Eles concordaram que a solução provável seria definir um tempo máximo para o \*polling\* via variável de ambiente, permitindo alterações futuras. O ANDRE DA SILVA CARDOSO notou que a equipe interna ainda menciona o uso do Waly, enquanto Aurélio parece ser o único a afirmar que não será utilizado, criando confusão.
  - **Mudança na Reunião de Refinamento Técnico**: O DAVID ALVES PEREIRA informou que eles não conseguiriam participar do refinamento técnico no horário programado devido a uma consulta médica para o filho deles. O ANDRE DA SILVA CARDOSO concordou em remarcar o refinamento para amanhã, às 15h, com a ressalva de que se os \*spikes\* de hoje não identificarem a necessidade de refinamento, a reunião será cancelada.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=tydoVu4dnFUJTpj9F1zzDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
