---
title: "[Weekly] - User Account tática"
date: 2026-03-09
datetime_madrid: "2026-03-09 14:33"
datetime_brt: "2026-03-09 10:33"
source: gemini-meet-notes
drive_id: 1HJ4dbi7d31Qb9dxODx4PxJelinrB3NKGs7wkY1Y1L00
drive_url: "https://docs.google.com/document/d/1HJ4dbi7d31Qb9dxODx4PxJelinrB3NKGs7wkY1Y1L00/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Daniely Luz Santos, Erika Miwa Takahama, Lucas Souza, Rudolfo Borges Oliveira]
absent: [Eduardo Costa, Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-09_weekly-user-account-tatica/gemini-kY1Y1L00.md
raw_id: reu-2026-03-09-weekly-user-account-tatica
---

# [Weekly] - User Account tática

## Resumo

Lucas Souza e Rudolfo Borges Oliveira discutiram sobre a definição das regras do próximo foco do projeto (ATP) em dados bancários, incluindo o funcionamento do Pix e a necessidade de criar uma chave por segurança. Rudolfo Borges Oliveira apresentou os resultados do estudo de Assets (V1), confirmando a unicidade dos dados via "buy operation" e a limitação na alteração manual de campos específicos. A equipe concordou em criar um componente separado para dados bancários para o fluxo de validação e discutiu a comunicação de fornecedores de Pix aos clientes. O refinamento foi ajustado para quinta-feira, das 14h às 15h.

## Detalhes

- **Dificuldade Técnica e Configuração Inicial**: Os participantes tiveram dificuldades técnicas ao tentar configurar e conectar a reunião à TV, com Lucas Souza tentando usar a funcionalidade de "airdrop" ou "Transmitir" sem sucesso, resultando na decisão de usar a câmera do laptop. Rudolfo Borges Oliveira afirmou que a configuração atual estava satisfatória para eles.
  - **Definição de Regras e Próximo Passo do Projeto (ATP)**: Lucas Souza observou que o tema do ATP foi pacificado, com todas as regras definidas para iniciar o trabalho. O próximo foco de trabalho será em dados bancários, referindo-se à experiência de Pix.
  - **Funcionamento e Detalhes do Pix**: Lucas Souza compartilhou um insight de que a empresa realiza transferências Pix mesmo quando os dados fornecidos são para TED, e que é possível para a pessoa receber um Pix mesmo sem ter uma chave Pix, pois a empresa é quem realiza a transação. Rodolfo Borges Oliveira confirmou que este fluxo funciona na prática. Lucas Souza também mencionou a importância de fazer uma chave Pix por questões de segurança (CPF em risco).
  - **Resultados do Estudo de Assets (V1)**: Rudolfo Borges Oliveira apresentou as conclusões do estudo sobre Assets na V1, mencionando que há duas notícias boas e uma não tão boa. A estrutura V1 garante unicidade e duplicidade não ocorre, pois a inserção de dados ocorre via "buy operation" usando apenas a placa. A chave (placa e Renavam) é imutável.
  - **Limitações na Alteração de Dados de Assets**: A notícia "não tão boa" é que a alteração de dados do Assets só é possível de duas maneiras via "buy operation": alterando apenas o valor (usando FIP/Molicar) ou alterando todos os dados novamente através da Infocar. O sistema não permite a alteração manual de campos específicos (como cor ou modelo), o que pode ser uma limitação caso a Infocar traga informações incorretas. A V1 não atende ao caso de uso de edição manual do valor do carro.
  - **Organização e Comunicação do Estudo de Assets**: Lucas Souza sugeriu que Rudolfo Borges Oliveira criasse uma página no Confluence para documentar o estudo de Assets, permitindo que a equipe evolua as regras juntas. Rudolfo Borges Oliveira confirmou que prepararia um texto para publicar no canal Prodtech, resumindo o estudo.
  - **Estrutura do Componente de Dados Bancários**: A discussão sobre a criação de um componente de dados bancários focou se este deveria ser uma entidade separada ou integrada ao componente "Person". Eles concordaram que faz sentido ter um componente separado para tratar do fluxo de validação de dados bancários (conexão com terceiros), publicando em um Kafka para que a informação final seja associada à pessoa (Person), de forma semelhante ao fluxo de documentos e biometria.
  - **Validação de Pix e Questões de Fornecedores**: Lucas Souza levantou que a equipe de fraude estava negociando um novo fornecedor para a validação de Pix, o que impacta o fluxo atual de envio de 1 centavo via Netrin. A preocupação é como comunicar o fornecedor do Pix na jornada, dado que a Netrin não permitiu que o nome da origem do pagamento fosse Creditas, apenas que a descrição mencionasse a validação. Eles consideraram avisar o cliente na segunda tela ou no carregamento, mas decidiram que é um ponto a ser revisitado após a visão clara do fluxo.
  - **Planejamento de Refinamento e Agendamento**: A equipe discutiu a viabilidade de realizar um refinamento na quinta-feira, mas devido aos conflitos de agenda (viagem de Lucas Souza e o retorno de Quido na quinta), a data foi ajustada para sexta-feira, com a possibilidade de adiar para segunda-feira caso o material não esteja pronto. O refinamento foi agendado para quinta-feira das 14h às 15h, e a reunião terminaria com o início do daily.

## Próximos passos

- Rudolfo Borges Oliveira fará um estudo amanhã sobre os componentes de benefícios para trazer as integrações necessárias.
  - Rudolfo Borges Oliveira fará um resumo do estudo de Asset em texto e o publicará no canal de Prodtecch para comentários do Marcelo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=J887iN3T_pTgHauz069mDxITOAIIigIgABgFCA&detailid=standa
