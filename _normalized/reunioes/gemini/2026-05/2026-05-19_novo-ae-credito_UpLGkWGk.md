---
title: Novo AE - crédito
date: 2026-05-19
datetime_madrid: "2026-05-19 21:06"
datetime_brt: "2026-05-19 16:06"
source: gemini-meet-notes
drive_id: 1ohcN1ROu2oigEssm2V7qzDefaAZsqI4P6GnUpLGkWGk
drive_url: "https://docs.google.com/document/d/1ohcN1ROu2oigEssm2V7qzDefaAZsqI4P6GnUpLGkWGk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Amanda Martins Castanheira, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Eduardo Maçan, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Miriam Komatsu, Raquel Freitas, Renan Santos, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vinicius Rodrigues, Vitor Ribeiro]
absent: [Eduardo Costa, Guilherme Malinski, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Renato Filippelli]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-19_novo-ae-credito/gemini-UpLGkWGk.md
raw_id: reu-2026-05-19-novo-ae-credito
---

# Novo AE - crédito

## Resumo

Reunião discutiu otimização de políticas de crédito e fluxos de comprovação de renda com modernização sistêmica.

**Regra de descarte alterada**
Redução do prazo de descarte de leads de 30 para 7 dias visa otimizar a conversão. A medida é temporária até a implementação do novo portal de operações.

**Melhorias no top-up**
Simplificação do fluxo de top-up removerá redundâncias utilizando dados centralizados. A experiência focará em fluidez com edição opcional de informações pelo cliente.

**Modularização do motor**
Decisão estratégica prioriza a criação de módulos específicos no motor de políticas para permitir chamadas seletivas. Isso aumenta a eficiência sem reprocessar toda a esteira.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Introdução e Agenda**: Tatiana Nogueira abriu a reunião com a presença de Fernando Guimaraes De Andrade Ferreira Dos Santos e outros membros, estabelecendo três pautas principais: a simplificação do fluxo de comprovação de renda, a flexibilização da política de "top-up" e a definição da data de descarte de leads.
  - **Ajuste da Regra de Descarte de Leads**: Tatiana Nogueira propôs reduzir a regra de descarte de leads de 30 dias para 7 dias, visando evitar a perda de clientes que possam acessar a campanha após um período inicial. Fernando Guimaraes De Andrade Ferreira Dos Santos confirmou que o time de motores tem capacidade para implementar essa alteração rapidamente.
  - **Verificação de Gatilhos para Reavaliação de Políticas**: Foi debatido o comportamento do sistema quando um cliente fica inativo. Renan Santos esclareceu que, atualmente, não existe um gatilho automático na aplicação para chamar a política de crédito novamente dentro da janela de 30 dias. O grupo concordou em realizar uma verificação detalhada dos procedimentos internos para garantir que a reavaliação só ocorra quando necessário, evitando processos desnecessários.
  - **Portal de Operações e Cronograma**: A equipe discutiu a implementação de um portal de operações, com previsão para o terceiro trimestre. A expectativa é que, com a entrada desse portal, a regra de descarte temporária de 7 dias possa ser revertida para o padrão de 30 dias.
  - **Discrepância nas Taxas de Aprovação de Crédito**: Tatiana Nogueira levantou uma preocupação sobre leads aprovados na nova esteira que são reprovados em crédito ao cair no fluxo de "fallback" para a esteira antiga. Renan Santos informou que a taxa de aprovação na última semana foi de 81% e comprometeu-se a analisar os dados, dado que as estruturas lógicas deveriam ser consistentes entre si.
  - **Simplificação da Experiência de Top-up**: O time avaliou a oportunidade de simplificar a experiência do cliente no "top-up", removendo exigências redundantes de documentos e biometria sempre que possível. A conclusão foi que o processo deve utilizar dados existentes, mas incluir uma tela para que o cliente possa editar informações caso necessário, garantindo que o fluxo seja fluido.
  - **Integração de Dados e Auditoria no Top-up**: Durante a discussão sobre a simplificação do top-up, os participantes alinharam que não é necessário replicar integralmente as informações de leads antigos, desde que os dados fundamentais estejam vinculados ao CPF do cliente no sistema central (MDM). Tatiana Nogueira e os demais concordaram em realizar um "check" na experiência atual para validar esses pontos.
  - **Fluxo de Comprovação de Renda**: Tatiana Nogueira sugeriu um novo modelo onde a renda presumida é utilizada para oferecer uma proposta inicial. O cliente só precisaria comprovar renda caso desejasse um valor superior ao ofertado. A equipe reconheceu que essa mudança exige ajustes no motor de políticas, já que o cálculo da renda passaria a ser integrado ao motor principal, em vez de ser externo.
  - **Orquestração de Políticas e Modelos Especializados**: A discussão final focou na necessidade de tornar o sistema de políticas mais modular. Foi decidido que a criação de módulos específicos (ex: apenas renda, apenas vistoria) permitirá que o orquestrador chame apenas a parte necessária da política, caso um cliente altere algum parâmetro, sem a necessidade de reprocessar toda a esteira de crédito. Essa abordagem visa aumentar a eficiência e permitir a adaptação a cenários complexos de exceção.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=u4q3LbgOAiA3fYBWW3rODxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
