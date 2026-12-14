---
title: "[User Account] Daily"
date: 2026-03-20
datetime_madrid: "2026-03-20 14:55"
datetime_brt: "2026-03-20 10:55"
source: gemini-meet-notes
drive_id: 1sCKRClcRBUHGd74Tze6u4VB1BIVK4aDRrEbyPvspH_8
drive_url: "https://docs.google.com/document/d/1sCKRClcRBUHGd74Tze6u4VB1BIVK4aDRrEbyPvspH_8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, David Alves Pereira, Erika Miwa Takahama, Lucas Souza, User Account Squad]
absent: [Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-20_user-account-daily/gemini-yPvspH_8.md
raw_id: reu-2026-03-20-user-account-daily
---

# [User Account] Daily

## Resumo

Roadmap adjustment was signaled for the Pix delivery due to architectural dependencies and integration complexity, with initial component logic defined but key technical uncertainties remaining.

**Arquitetura e Prazo do Pix**
O roadmap foi ajustado e o prazo de entrega do Pix foi adiado devido a definições pendentes e trabalho em curso, com a equipe optando por sinalizar o atraso antecipadamente. Foi definida a intenção de usar uma ideia de proposal para orquestrar a lógica de negócio do componente no LAAP.

**Estratégia de Integração e Websocket**
A equipe decidiu usar pulling em vez de WebSocket neste primeiro momento, priorizando a entrega de um componente funcional antes da implementação de AB testing para escalabilidade. O componente não terá a funcionalidade de retentativa implementada inicialmente, ficando essa responsabilidade a cargo do orquestrador.

**Gargalos Técnicos e Pendências**
Muitos pontos permanecem em aberto, incluindo o local de armazenamento das informações na LAAP, com a orquestração e a arquitetura do produto ainda não prontas. Foi concluído que a data de entrega de 6 de abril é praticamente impossível de ser cumprida devido aos gargalos técnicos e à falta de alinhamento estratégico.

## Detalhes

- **Aviso Prévio sobre o Roadmap do Pix**: Lucas Souza informou que fez um ajuste no roadmap da Auto Equity, comunicando que a entrega do Pix não ocorrerá no final da próxima semana, pois ainda há definições pendentes e trabalho em andamento. Eles sentiram ser melhor sinalizar o atraso antecipadamente do que esperar a data de entrega e não cumprirem o prazo.
  - **Atualizações sobre a Arquitetura do Componente e LAAP**: Rudolfo Borges Oliveira compartilhou informações de uma reunião sobre tendências de arquitetura e Aurélio. Foi definida a intenção de usar uma ideia de \*proposal\*, com um serviço responsável por orquestrar a lógica de negócio do componente e atualizar os dados no LAAP. O único ponto em aberto é a necessidade de um banco de dados, que não seria necessário inicialmente, pois o controle de retentativas não será implementado agora.
  - **Estratégia para o WebSocket e AB Testing**: A equipe decidiu usar \*pulling\* para o usuário neste primeiro momento em vez de WebSocket (AB), que seria mais complexo de configurar em tempo hábil devido a exigências de sessão e segurança. A implementação do AB (WebSocket), necessário para escalabilidade, será tratada em uma etapa posterior, permitindo que o componente funcional seja entregue primeiro.
  - **Dúvidas Pendentes e Complexidade da Integração**: Existem muitos pontos ainda em aberto, incluindo o local de armazenamento das informações na LAAP, que requer a definição de Aurélio. Rudolfo Borges Oliveira notou que outras equipes também estão com pendências, como a orquestração e a arquitetura do produto, e há dúvidas sobre o comportamento dos componentes. A definição sobre como o \*web\* orquestrará os \*steps\* do \*baselayout\* também não está finalizada, levando à conclusão de que fechar todos os detalhes em uma semana é "praticamente impossível".
  - **Progresso do Board e Próximos Passos**: Rudolfo Borges Oliveira planeja criar a parte do módulo \*web\* do componente Pix e ajustar a integração com a parte de eventos que Thiago Kido está desenvolvendo. Eles confirmaram a criação das telas, com o objetivo de adiantar duas telas ainda hoje para tê-las prontas no início da próxima semana. Thiago Kido relatou que a implementação dos eventos de \*front\* está terminada, faltando apenas a adição dos testes unitários.
  - **Discussão sobre o Alinhamento da Tarde (OTP) e Testes Integrados**: Andre Da Silva Cardoso perguntou sobre o alinhamento da tarde e se a equipe precisava de suporte para a conversa sobre os componentes e o OTP. O ponto principal levantado foi a necessidade de realizar testes integrados, que ainda não ocorreram. A parte de eventos é considerada um \*plus\* e não um impedimento para o funcionamento inicial do componente.
  - **Definição da Política de Retentativas para o Pix**: Lucas Souza e Rudolfo Borges Oliveira alinharam que o componente não terá a funcionalidade de retentativa implementada inicialmente. Eles discutirão à tarde a visibilidade com a equipe, sugerindo que a retentativa fique a cargo do orquestrador, que pode seguir a lógica de \*steps\* usada em benefícios.
  - **Esclarecimento sobre o Processo de Retentativa Manual**: Erika Miwa Takahama buscou entender se a retentativa ficaria com o orquestrador, o que foi confirmado, com o componente retornando um erro para que o orquestrador decida reprocessar. Lucas Souza mencionou que no \*decisioning\* de benefícios há um fluxo manual para retentativas em caso de falhas, mas Thiago Kido sugeriu que o "manual" pode se referir a mensagens que vão para o DLQ (Dead-Letter Queue) após esgotadas as tentativas, necessitando de reprocessamento manual.
  - **Preocupação com Múltiplos Procedimentos de Retentativa**: Andre Da Silva Cardoso expressou preocupação com a possibilidade de ter dois procedimentos distintos para o mesmo componente, onde o orquestrador interviria em caso de falha, questionando como isso seria percebido pelas outras equipes. Eles concordaram que é crucial sinalizar claramente que a retentativa não estará disponível no componente inicialmente, embora o controle interno fosse uma alternativa a considerar. Lucas Souza antecipou que a equipe pode perguntar sobre o impacto no prazo se a retentativa for adicionada, dada a fidelidade deles com a data de 6 de abril.
  - **Ausência de Prontidão da Arquitetura e Orquestrador**: Rudolfo Borges Oliveira reiterou que a data de 6 de abril parece "praticamente impossível" de ser cumprida devido a muitas pendências, incluindo o orquestrador e a arquitetura do produto que não estão prontos. Ele destacou que o componente da equipe será o primeiro a ser testado. Andre Da Silva Cardoso e Erika Miwa Takahama endossaram a preocupação com a data limite, que parece ser tratada com alta confiança, apesar dos gargalos técnicos.
  - **Discussão sobre Dados Adicionais e Reutilização de Componentes**: Rudolfo Borges Oliveira levantou a preocupação sobre o formulário de dados adicionais, inicialmente pensando em reutilizar dados de \*auto\*, mas a discussão evoluiu para a customização dos campos. Lucas Souza confirmou que o tema dos dados adicionais só começará a ser discutido tecnicamente na próxima semana, o que reforça a percepção de que a data de entrega é irrealista. A equipe concordou que, se cada BU precisar de customizações diferentes (como salário/patrimônio ou Pessoa Politicamente Exposta), pode ser mais sensato cada BU desenvolver sua própria solução, em vez de tentar criar um componente genérico e customizável.
  - **Necessidade de Alinhamento e Foco Estratégico**: Lucas Souza planeja levar a dúvida sobre a arquitetura dos dados adicionais para a reunião com Aurélio, buscando um componente básico que consolide o que cada produto precisa. Andre Da Silva Cardoso concluiu que a estratégia técnica (orquestrada por Aurélio) não está alinhada com as necessidades do produto, gerando desencontro. A equipe precisa de mais foco e direção, idealmente 90% de clareza, para investir recursos de desenvolvimento de forma eficaz.

## Próximos passos

- Rudolfo Borges Oliveira irá rodar o generate e abrir PR hoje, para começar a criar as telas e adiantar umas duas telas.
  - Thiago Kido irá adicionar os testes unitários na implementação dos eventos de front que já está terminada.
  - Lucas Souza irá chamar a Miriam para saber se a retentativa de Pix é um processo manual.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=li9G2-n86id3CwRa6AIQDxIOOAIIigIgABgFCA&detailid=standa
