---
title: "[CJ Tools] Refinamento"
date: 2026-09-08
datetime_madrid: "2026-09-08 20:12"
datetime_brt: "2026-09-08 15:12"
source: gemini-meet-notes
drive_id: 1pQ4td_tIpTT6hgb8w5JQEgjQj4XF0DuzmUyBfz6Ff18
drive_url: "https://docs.google.com/document/d/1pQ4td_tIpTT6hgb8w5JQEgjQj4XF0DuzmUyBfz6Ff18/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-08_cj-tools-refinamento/gemini-Bfz6Ff18.md
raw_id: reu-2026-09-08-cj-tools-refinamento
---

# [CJ Tools] Refinamento

## Resumo

Reunião de alinhamento com foco na adoção do atendimento via decisão assistida

**Estratégia de Atendimento e Testes**
Decisão de iniciar com o modelo de decisão assistida como padrão para testes comerciais.

**Integração e Ajustes no Sistema**
Alinhamento sobre a criação de filas específicas no sistema Zorro para otimizar o fluxo de tarefas.

**Revisão do Backlog**
Discussão sobre a criação de novas tarefas no Jira para o contrato e validação de propostas.

## Detalhes

- **Teste de agendamento e integração de IA**: Renan Santos iniciou a reunião comentando sobre testes realizados em uma funcionalidade de agendamento de tarefas via nuvem, discutindo com Naionara Ramos De Maceda sobre possíveis integrações externas e a necessidade de validar o funcionamento do agendamento.
  - **Consumo de tokens e limitações de IA**: Naionara Ramos De Maceda relatou que o uso de tokens da IA atingiu o limite máximo, possivelmente devido a uma varredura extensa feita anteriormente para o feriado. Renan Santos observou que, embora o consumo tenha sido alto, o time da IA priorizará soluções para o transbordo de tarefas, eliminando a necessidade de notificações manuais no futuro.
  - **Mudança na estratégia de comunicação comercial**: Renan Santos explicou que a empresa está alterando sua comunicação, deixando de redirecionar usuários para o site ou aplicação e incentivando o contato direto via WhatsApp. O objetivo é permitir que a IA ou consultores resolvam as dúvidas dos clientes de forma conversacional, com o comercial atuando apenas quando necessário.
  - **Modelos de atendimento e transbordo**: A equipe debateu dois modelos principais para o futuro atendimento: o "ponta a ponta", onde um consultor acompanha o lead até a conclusão, e o modelo de "decisão assistida", focado em tarefas pontuais. Foi decidido começar com a decisão assistida como modelo padrão para testes.
  - **Gestão de notificações e transbordo**: Renan Santos esclareceu que, enquanto a IA não estiver apta a realizar o transbordo automaticamente, as notificações atuais no Slack serão mantidas. Posteriormente, o sistema passará a utilizar notificações nativas da própria aplicação para informar o time sobre novas tarefas.
  - **Desafios dos modelos de atendimento**: Erika Miwa Takahama e Renan Santos discutiram a produtividade dos modelos, expressando dúvidas sobre se o modelo de "tarefas pontuais" realmente oferece uma boa experiência. Eles debateram como o atendimento fragmentado pode impactar a eficiência do consultor e a satisfação do cliente.
  - **Integração técnica com Zorro e Bridge**: Kauan Takeda e os participantes alinharam as mudanças necessárias no sistema Zorro para criar uma fila específica de atendimento comercial. Foi confirmado que o sistema já possui eventos (como \`step created\` e \`analysis updated\`) que podem ser usados para disparar a criação dessas tarefas.
  - **Fluxo de reengajamento e encerramento de tarefas**: A equipe discutiu a necessidade de a IA saber quando retomar a conversa após a conclusão de uma tarefa por um humano. Renan Santos enfatizou que, para o modelo de tarefas, a IA deve ser capaz de interceptar e retomar as mensagens do cliente assim que o consultor finalizar o atendimento.
  - **Eficiência operacional e tempo de resposta**: Renan Santos estabeleceu que o modelo de tarefas deve funcionar como um "call center", onde os consultores lidam com um lead por vez e encerram tarefas rapidamente. Ele sugeriu a implementação de limites de tempo (como 5 minutos) para garantir a agilidade, evitando que o atendimento fique estagnado.
  - **Alinhamento com stakeholders e restrições de teste**: O grupo discutiu a importância de alinhar esses modelos com a liderança (Paula), reconhecendo que ainda não houve uma validação formal. Eles planejaram usar uma reunião futura para definir os critérios de teste entre o modelo de "ponta a ponta" e o de "tarefas".
  - **Priorização de leads e ordenação**: Os participantes debateram como o time comercial prioriza seus leads. Eles concluíram que a ordenação manual baseada no conhecimento do consultor sobre a temperatura do lead (quão "quente" o cliente está para fechar) é mais eficaz do que sistemas de ranking automatizados baseados apenas em regras.
  - **Recuperação de dados no Zorro para priorização**: Para otimizar a priorização, a equipe discutiu a possibilidade de buscar metadados adicionais, como datas e horários, diretamente no Zorro. Kauan Takeda e Renan Santos confirmaram ser tecnicamente viável realizar consultas adicionais no Zorro para trazer essas informações à tela do consultor.
  - **Critérios para teste AB**: A equipe analisou como definir o sucesso dos modelos. Definiram que critérios como o perfil do cliente e o histórico de solicitações por atendimento humano (via IA) servirão de base para decidir se o atendimento será direcionado para o modelo de "tarefas" ou "ponta a ponta".
  - **Gestão de carga de trabalho**: Renan Santos e Kauan Takeda abordaram o risco de sobrecarga de consultores. Eles concordaram que é necessário monitorar a distribuição das tarefas para garantir que um consultor não fique sobrecarregado enquanto outro permanece ocioso, embora o modelo atual de "tarefas" ajude na distribuição pontual.
  - **Revisão do backlog e próximos passos**: A reunião encerrou com uma verificação do status do quadro de tarefas. Renan Santos revisou o progresso dos desenvolvimentos atuais (biometria e vistoria) e a equipe identificou a necessidade de incluir uma etapa de "contrato" no backlog para refinamento futuro.
  - **Preferência de Templates no Jira**: Renan Santos explica que prefere utilizar o template Tech Story em vez do template Story, apesar deste conter campos que não são utilizados pela equipe, por considerar que o Tech Story já possui as informações de negócio necessárias.
  - **Gestão de Tarefas de Design e Vinculação no Jira**: Erika Miwa Takahama menciona que a tarefa para a criação do botão "descartar proposta" foi discutida no refinamento, mas a tela ainda precisa ser implementada. Como Erika Miwa Takahama utiliza um board de design separado, Renan Santos sugere criar uma tarefa específica para o botão e status e associá-la à história principal utilizando a funcionalidade "blocks" no Jira, garantindo visibilidade da dependência de design mesmo em boards diferentes.
  - **Criação da Tarefa de Contrato**: Erika Miwa Takahama aponta a ausência da tarefa referente ao "step contrato" no épico. Renan Santos decide criar uma tarefa em branco, solicitando que Kauan Takeda ou a pessoa que assumir a tarefa primeiro insira o link do layout ou a descrição básica do que se trata, sem a necessidade de um detalhamento excessivo inicialmente.
  - **Revisão de Propostas e Validação de Dados**: Sobre o "step de revisão de propostas", a equipe confirma a inclusão das condições escolhidas e a utilização do layout já pronto. Erika Miwa Takahama levanta uma preocupação sobre a precisão do valor líquido, especificamente se o sistema está subtraindo corretamente o valor do débito. Renan Santos propõe realizar uma sessão de revisão com Erika Miwa Takahama para validar as informações com exemplos reais, incluindo cenários com débitos, antes de concluir a etapa.
  - **Redirecionamento para Twilio e Itens do Backlog**: A equipe discute a necessidade de um botão para redirecionamento para o Twilio, um ponto levantado anteriormente por Lucas. A dúvida persiste sobre se o redirecionamento deve ocorrer para a página do cliente na ferramenta ou para a home do Twilio, visto que esta última oferece pouco valor agregado. Renan Santos planeja adicionar uma nota na tarefa e marcar os desenvolvedores de comunicação (Francisco, Jéssica, Vittor e Washington) para esclarecer os requisitos e a complexidade da implementação.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=AG1-cp55AFiAO-PY4uj2DxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
