---
title: "Alinhamentos WebPeak: Carteirização Decisões Assistidas"
date: 2026-07-17
datetime_madrid: "2026-07-17 15:35"
datetime_brt: "2026-07-17 10:35"
source: gemini-meet-notes
drive_id: 11Kn7BMHOJrTg0YEZKC_dhIFrRMw-YfNOrwyghr-Cy_A
drive_url: "https://docs.google.com/document/d/11Kn7BMHOJrTg0YEZKC_dhIFrRMw-YfNOrwyghr-Cy_A/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Ana Brun, Andre Da Silva Cardoso, Aurelio Saraiva, Dalton Concencio, Kauan Takeda, Mônica De Paula, Naionara Ramos De Maceda, Paula Carolina Silva]
absent: [Natasha Barros, Ronaldo Dias]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-17_alinhamentos-webpeak-carteirizacao-decisoes-assistidas/gemini-ghr-Cy_A.md
raw_id: reu-2026-07-17-alinhamentos-webpeak-carteirizacao-decisoes-assistidas
---

# Alinhamentos WebPeak: Carteirização Decisões Assistidas

## Resumo

Reunião de alinhamento técnico para integração CRM Zorro estabelecendo infraestrutura modular e protocolos de endpoints.

**Integração e Mapeamento CRM**
A equipe definiu a utilização de funções serverless e o mapeamento de 3 endpoints para input, consumo e finalização. A integração focará no uso de JSON e validações de dados.

**Decisão de Estrutura Modular**
Foi decidido criar um TeamSpace exclusivo chamado Auto Equity para evitar conflitos com o sistema Autofim. Dois novos módulos foram definidos para substituir estruturas anteriores de Deals e Filas.

**Otimização de Processos Técnicos**
A equipe adotou a utilização de um único payload para criação e atualização de registros usando o Análise ID. A lógica de verificação garantirá a consistência dos dados no CRM.

## Detalhes

- **Status do Projeto e Alinhamento Inicial**: Kauan Takeda, Thairinck Silva, Naionara Ramos De Maceda, Dalton Concencio e Mônica De Paula realizaram uma reunião para alinhar os pontos de integração com o CRM Zorro. Kauan Takeda informou que a equipe focou no desenvolvimento do código de conexão e testes com dados simulados ("mocados"), destacando a necessidade de formalizar o contrato dos endpoints. Thairinck Silva apresentou Max, desenvolvedor da equipe, que auxiliará na implementação dos endpoints e na configuração dos módulos no CRM.
  - **Mapeamento de Endpoints**: A equipe discutiu o mapeamento de três endpoints para a integração: um para input de dados, um para consumo e um para concluir o processo. Thairinck Silva esclareceu que, em vez de uma API tradicional, utilizarão uma função "serverless" do Zorro, que requer um padrão de JSON com barras invertidas escapadas.
  - **Ajustes de SLA e Configurações no CRM**: Dalton Concencio mencionou a possibilidade de precisar alterar valores de SLA no futuro. Thairinck Silva confirmou que esses parâmetros podem ser configurados dentro de um módulo de fila, desde que sejam estabelecidas as permissões de acesso para os usuários responsáveis.
  - **Lógica de Conclusão de Análise**: Em relação ao endpoint para finalizar análises, Naionara Ramos De Maceda sugeriu utilizar o mesmo payload do endpoint de criação, enviando o status como "completed" em vez de criar um endpoint separado. Thairinck Silva concordou com a proposta e definiu que o script verificará se o registro já existe no CRM utilizando o "Análise ID"; caso exista, o status será atualizado, e caso contrário, um novo registro será criado.
  - **Estrutura do CRM e Nomenclatura**: Para garantir a modularidade e evitar conflitos com o sistema "Autofim", foi decidido criar um novo "TeamSpace" chamado "Auto Equity" no CRM Zorro. Serão implementados dois novos módulos: "Análises" (substituindo "Deals") e "Fila de Análise" (substituindo "Filas"), conforme proposto por Thairinck Silva e confirmado por Naionara Ramos De Maceda.
  - **Próximos Passos e Cronograma**: O grupo agendou uma reunião para a próxima sexta-feira, com duração prevista de 15 a 20 minutos, para realizar testes de conexão dos endpoints. Thairinck Silva comprometeu-se a fornecer os comandos ("cURL") para facilitar a integração. Kauan Takeda ficará responsável por atualizar a documentação com os pontos discutidos e enviá-la para o grupo.
  - **Regras da Fila de Formalização**: Kauan Takeda adicionou uma regra específica onde a propriedade de contexto deve conter valores determinados para que as análises entrem na fila de formalização. Thairinck Silva confirmou que essa regra será incorporada ao desenvolvimento da fila.
  - **Gestão de Tarefas e Acessos**: Thairinck Silva organizará as atividades do projeto criando tickets nominais para Kauan Takeda no CRM, cobrindo etapas como criação de módulos e scripts. Kauan Takeda providenciará uma lista de e-mails, incluindo a liderança e analistas, para que as pessoas corretas sejam incluídas na cópia dos tickets.
  - **Desenvolvimento Futuro - Fila de Crédito**: A equipe discutiu um requisito futuro para uma fila de crédito, que será filtrada pelo contexto e organizada por uma lógica FIFO ("first-in, first-out"). Este requisito será tratado como um novo registro dentro do módulo de filas já estabelecido.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=PKzXY9Eqa6ngaDGkBuh7DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
