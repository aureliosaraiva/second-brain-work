---
title: Padrão de eventos de CDP e Mapeamento de traces (Segment.identify)
date: 2026-03-24
datetime_madrid: "2026-03-24 14:01"
datetime_brt: "2026-03-24 10:01"
source: gemini-meet-notes
drive_id: 17ILKO05EMPB3hIvbZYhW91_0AI-5l85Ax5xZptlxlUo
drive_url: "https://docs.google.com/document/d/17ILKO05EMPB3hIvbZYhW91_0AI-5l85Ax5xZptlxlUo/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Damares Gois, Daniely Luz Santos, Fabricio D'Morison Da Silva Marinho, Leonardo Sciola, Lucas Satiro, Marina Prevot, Mauricio Adriano Fontes, Max Barroso, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Vinicius Gomes Felipe]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-24_padrao-de-eventos-de-cdp-e-mapeamento-de-traces-segment-iden/gemini-ZptlxlUo.md
raw_id: reu-2026-03-24-padrao-de-eventos-de-cdp-e-mapeamento-de-traces-segment-iden
---

# Padrão de eventos de CDP e Mapeamento de traces (Segment.identify)

## Resumo

Definições de padronização de eventos CDP foram debatidas com a complexidade da estrutura de eventos, tipos de eventos e seus impactos nas ferramentas de negócio.

**Padronização de Eventos e Complexidade**
A necessidade de finalizar a estrutura de eventos foi estabelecida, com Aurelio Saraiva defendendo uma padronização, mesmo que aumentasse a complexidade da CDP em vez de transferir o problema para a plataforma.

**Eventos Identify vs. Track**
Foi levantada a preocupação de que a modelagem dos eventos deve incluir os eventos 'Identify' para traços de perfil, pois eles são cruciais para o CRM e para a segmentação das réguas de comunicação.

**Metadados e Parâmetros Chave**
Foi acordado que todos os parâmetros necessários seriam incluídos nos eventos, e o time de CRM forneceria a lista de detalhes necessários, enquanto os metadados de BU seriam incluídos para gestão de custos.

## Detalhes

- **Abertura e Contexto da Reunião**: A reunião começou com saudações e comentários sobre o retorno de férias. O principal objetivo era finalizar as definições sobre a padronização dos eventos, que estavam sendo discutidas em um documento liderado por Aurelio Saraiva. O time de CDP (Customer Data Platform) destacou que só há uma pessoa dedicada na equipe, o que torna complexo o aumento da manutenção e custo da CDP.
  - **Padronização e Estrutura de Eventos**: Aurelio Saraiva afirmou que a discussão sobre a estrutura dos eventos não estava finalizada, mas precisava ser concluída o mais rápido possível (naquela semana) para que começassem o cadastro e a emissão. Aurelio Saraiva expressou a necessidade de criar uma estrutura padronizada de eventos para a plataforma, em vez de adaptar eventos existentes, mesmo que isso aumentasse a complexidade para a CDP. Para Aurelio Saraiva, reaproveitar eventos apenas para reduzir a complexidade da CDP transferiria o problema para a plataforma.
  - **Considerações sobre o Padrão Atual da CDP e Ferramentas Consumidoras**: Marina Prevot observou que o padrão atual da CDP atende às necessidades de plataformas de produto e negócio, e é consumido por diversas ferramentas, incluindo Mix Panel, CRM e plataformas de mídia. Embora fosse possível mudar, as configurações existentes nessas ferramentas precisariam ser refeitas e alteradas, o que requer planejamento.
  - **Tipos de Eventos (Identify vs. Track) e Traços de Perfil**: Marina Prevot demonstrou preocupação porque a conversa sobre eventos CDP não envolvia apenas eventos de \*track\* (comportamentais), mas também \*Identify\*, que tratam de traços de perfil. \*Identify\* é crucial para o CRM, pois exige que parâmetros específicos dentro dos eventos se tornem traços ou perfis para segmentação das réguas.
  - **Preocupação com Eventos Genéricos**: Marina Prevot destacou que as plataformas não lidam bem com eventos muito genéricos, como \*app element interacted\* ou \*communication message status change\*. A experiência com eventos genéricos não é positiva, pois eles podem quebrar APIs, gerar custos elevados e dificultar o desligamento seletivo.
  - **Localização de Eventos e Atributos de Proposta**: Marina Prevot enfatizou a necessidade de uma nomenclatura que atenda às necessidades técnicas e de governança, mas que também facilite a localização do evento no espaço-tempo para as plataformas de negócio e produto. Aurelio Saraiva expressou confusão sobre o que estava sendo considerado o "padrão" e o que estava diferente em sua proposta, mencionando que havia comentários duplicados no documento.
  - **Diferença de Modelagem: Informação da Proposta vs. Informação do Usuário**: Houve uma discussão sobre a inclusão de informações da proposta (como razão do empréstimo ou última aprovação) no perfil do usuário (\*person\*). Aurelio Saraiva considerou isso uma divergência de modelagem, pois, para eles, essa é uma informação da proposta, não do usuário, e múltiplos perfis abertos complicariam a gestão.
  - **Modelo da CDP e Perfis de Pessoa**: Fabricio D'Morison Da Silva Marinho explicou que a modelagem não é interna, mas das ferramentas de marketing e da CDP, onde existe sempre um perfil de pessoa associado a um evento. Fabricio D'Morison Da Silva Marinho e Marina Prevot levantaram dúvidas sobre a inclusão de \*Personal ID\* e \*Principal Applicant ID\* nos eventos, questionando se o perfil da pessoa deveria se basear no \*Principal Applicant ID\*.
  - **Limitações do CRM e Parâmetros de Eventos**: Marina Prevot esclareceu que as limitações na plataforma de CRM exigem que certas informações sejam enviadas como "traços de usuário" (\*last\*), mesmo sendo redundante. Marina Prevot afirmou que a plataforma final precisa receber o dado dessa forma por uma limitação dela, e que os parâmetros (como taxa aprovada, valor, parcelas) devem estar dentro dos eventos, ou serem enviados em um \*identify\* para a Segment, para que as réguas funcionem.
  - **Acordo e Próximos Passos para Atributos de Eventos**: Aurelio Saraiva concordou que podem ser enviados quantos parâmetros e atributos fossem necessários dentro do evento, mas solicitou que o time de CRM fornecesse a lista de detalhes necessários. Foi combinado que Aurelio Saraiva enviaria a lista de todos os atributos disponíveis (que são mais de 40) para validação.
  - **Definição sobre Metadados e Identify**: Daniely Luz Santos confirmou que os metadados, especialmente de BU, seriam incluídos, o que é importante para a gestão de custos. Foi acordado que o evento \*Identify\* chegaria antes dos outros eventos, mas não seria enviado como \*traces\*. Fabricio D'Morison Da Silva Marinho e Marina Prevot explicaram que o \*Identify\* deve ser enviado toda vez que um dado chave do perfil (como telefone ou e-mail) for alterado, para que a Segment possa associar o \*Person ID\* e retornar o \*User ID\*.
  - **Volume de Eventos Genéricos de Step e Impacto no Custo**: Marina Prevot levantou a preocupação de que receber todos os eventos de \*step\* de forma genérica poderia gerar um alto volume e custo, além de dificultar o trabalho das plataformas. A sugestão era ter eventos chave de \*steps\* separados para facilitar o consumo das ferramentas. Aurelio Saraiva concordou que o volume poderia ser alto e que é possível filtrar o que é relevante, mas enfatizou que todos os eventos de \*step\* podem ser necessários para o time de BP (Business Process) construir funis e analisar o fluxo do cliente.
  - **Abstração do Identify e User ID**: Fabricio D'Morison Da Silva Marinho explicou que a Segment traduzirá o \*Person ID\* para \*User ID\* automaticamente se eles usarem o \*event tracking\*. Renan Santos expressou preocupação sobre o sistema interno ter que saber a diferença entre \*identify\* e \*track\*, ligando-o excessivamente ao Segment, mas Aurelio Saraiva e Fabricio D'Morison Da Silva Marinho confirmaram que o \*event tracking\* permite enviar o \*person\* e a Segment recupera o \*User ID\*. No entanto, \*Identify\* ainda é necessário para atualizar dados pessoais (nome, e-mail, telefone).
  - **Flexibilidade e Futuro dos Eventos de Person**: Aurelio Saraiva informou que, embora no momento o time precise fazer a atualização do \*Identify\* quando houver mudança nos dados da pessoa, o plano futuro é que essa comunicação seja abstraída e automatizada por uma estrutura centralizada (Person V2). Fabricio D'Morison Da Silva Marinho reforçou que a intenção de enviar um atributo para um perfil (\*Identify\*) deve ser clara e não pode ser adivinhada pelo SDK, citando como exemplo a data de aniversário.
  - **Volumetria e Escopo Inicial dos Eventos**: Foi esclarecido que o volume de dados se aplica a \*auto\* e \*benefícios\* (futuramente \*home\* também). Aurelio Saraiva sugeriu que, para evitar o estouro de limites iniciais, o foco seria apenas em \*auto\* no início, deixando \*consignado\* e outros produtos para depois. Tatiana Nogueira reforçou que os eventos devem ser pensados para todas as BUs (Business Units) e para o autosserviço.
  - **\*\*Eventos \*Step\* como Base para Funis e Jornadas Multicanal\*\***: Aurelio Saraiva explicou que os eventos de \*step\* contam a história do cliente e são agnósticos ao canal, cobrindo etapas concluídas no funil, independentemente de terem sido feitas via web, WhatsApp ou outro meio. A arquitetura foi projetada para funcionar em multicanal e lidar com fluxos de funil não fixos e dinâmicos.
  - **Necessidade de Manter Parâmetros Chave para o Mix Panel**: Marina Prevot enfatizou a importância de preservar os parâmetros \*BU\*, \*application\* e \*journey\* para o Mix Panel. Esses parâmetros são cruciais para diferenciar eventos de diferentes BUs, identificar qual aplicação gerou o evento em caso de erro e diferenciar jornadas ou testes A/B.
  - **Desafio do Parâmetro "Journey" na Nova Plataforma**: Aurelio Saraiva apontou que o conceito de \*journey\* não existe na nova estrutura, que usa um orquestrador dinâmico. A pessoa pode começar em uma jornada na web (Jornada A) e concluir no WhatsApp (Jornada B) na mesma proposta, dificultando a inferência de um \*journey\* fixo. A aquisição (lead generated) seguirá uma estrutura de evento separada por enquanto.
  - **Próximos Passos e Documentação**: Daniely Luz Santos propôs que fosse criada uma nova planilha para registrar o histórico dos eventos, incluindo como estão hoje, como virão e como serão transformados dentro da Segment (e para onde iriam, como Braze e Mix Panel). Ficou acordado que todos os envolvidos (Daniely Luz Santos, Marina Prevot, Fabricio D'Morison Da Silva Marinho, Vinicius Gomes Felipe, Tatiana Nogueira, Aurelio Saraiva) precisariam validar os eventos e parâmetros necessários. Daniely Luz Santos compartilharia os dados da \*Low Application\* com todos para começar a discussão.
  - **Reagendamento de Reunião**: Tatiana Nogueira reagendou a reunião para sexta-feira às 11h, informando que se o horário não fosse conveniente, as pessoas deveriam comunicar no canal para que pudessem alterá-lo. Um outro horário que estava disponível era às 16h, mas Aurelio Saraiva mencionou que isso seria complicado para eles, especialmente a partir de abril, devido ao horário de verão.
  - **Discussão sobre Funil e Consumo de Dados**: Aurelio Saraiva levantou a necessidade de reservar 20 a 30 minutos para discutir funil e outras questões relacionadas ao consumo de dados transacionais. Daniely Luz Santos sugeriu a criação de um encontro separado para este tópico, pois precisariam trazer CA e discutir o que o pessoal precisa em termos de dados e como será feita a modelagem, o que exigiria mais de 20 minutos.
  - **Compromisso de Acompanhamento**: Daniely Luz Santos se comprometeu a agendar a reunião separada para a discussão do funil e modelagem de dados. Tatiana Nogueira instruiu que, até sexta-feira, as pessoas deveriam continuar evoluindo o tema e enviar atualizações no canal de comunicação.

## Próximos passos

- Aurelio Saraiva irá passar a lista de todos os parâmetros para Daniely Luz Santos, Marina Prevot e Fabricio D'Morison Da Silva Marinho para que eles validem o que precisam.
  - Daniely Luz Santos irá compartilhar o documento que tem agora no canal da CBT e a planilha da LOL Application com o grupo.
  - The group irá criar uma nova planilha para a migração e garantir o fechamento de todos os eventos nesta semana.
  - Daniely Luz Santos irá puxar uma reunião separada para discutir funil, modelagem de dados e o que a equipe precisa de dados transacionais.
  - Tatiana Nogueira irá remarcar o 'Papo de Quinta' para sexta-feira às 11h e avisar o grupo no canal se a data ficar ruim.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qtgwqBRnwzN5-8aWTE4qDxIPOAIIigIgABgFCA&detailid=standa
