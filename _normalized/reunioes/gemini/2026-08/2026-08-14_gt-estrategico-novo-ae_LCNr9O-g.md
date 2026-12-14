---
title: GT Estratégico Novo AE
date: 2026-08-14
datetime_madrid: "2026-08-14 16:06"
datetime_brt: "2026-08-14 11:06"
source: gemini-meet-notes
drive_id: 1heJRlNCnahnWmKt2dJr_VFoJRYzgnZoxL7oLCNr9O-g
drive_url: "https://docs.google.com/document/d/1heJRlNCnahnWmKt2dJr_VFoJRYzgnZoxL7oLCNr9O-g/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Lucia, Andre Sanches Baliulevicius, Aurelio Saraiva, Carolina Gancev, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Marcos Masuchi, Paula Carolina Silva, Renan Santos, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Vinicius Goromar]
absent: [Igor Oliveira, Leonardo Cruz]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-14_gt-estrategico-novo-ae/gemini-LCNr9O-g.md
raw_id: reu-2026-08-14-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Revisão do funil de conversão e implementação da inteligência artificial para suporte ao cliente com integração comercial.

**Otimização de Funil e IA**
A equipe identificou gargalos na entrega de documentos e decidiu integrar suporte humano ao fluxo de inteligência artificial. O novo agente automatizado focado em negociações será lançado na segunda-feira para estabilizar a operação.

**Infraestrutura Técnica e Arquitetura**
Testes de estresse no orquestrador garantem robustez antes da expansão de funcionalidades. A arquitetura atual agora suporta emissão de Cédula de Crédito Bancário e automação para pagamentos de débitos veiculares.

**Ajustes de Fluxo e Comunicação**
A decisão estratégica foi adotar fluxos de quitação automática para débitos, necessitando revisão na comunicação ao cliente. Equipes monitorarão feedbacks operacionais para otimizar a jornada de autoatendimento futura.

## Detalhes

- **Desempenho do Funil e Gargalos Operacionais**: Lucas Satiro apresentou os resultados da semana, destacando que houve uma melhora na escolha de propostas, atingindo patamares de 30% no topo do funil. No entanto, foi identificado um gargalo significativo na etapa de envio de documentos, onde os clientes frequentemente enviam arquivos ilegíveis, fora da política ou incorretos, o que impede a conversão e resulta em uma taxa de 1,89 de pagamentos sobre aprovações.
  - **Mudança Estratégica para Apoio Comercial**: Tatiana Nogueira e Eduardo Maçan discutiram a necessidade de ajustar a estratégia de atendimento. Dado que o autosserviço na nova arquitetura alcançou 1,95% de eficácia, um valor ainda distante do ideal, a equipe concordou em integrar o atendimento humano comercial para atuar no suporte aos clientes enquanto a inteligência artificial é aprimorada. O objetivo é remover os bloqueios de conversão antes de expandir o autosserviço.
  - **Lançamento do Agente de Inteligência Artificial**: Guilherme Dekker confirmou que um agente de inteligência artificial, em uma versão simplificada, será implementado na próxima segunda-feira. O agente será responsável por negociar ofertas e contornar objeções via WhatsApp. Testes em ambiente de preparação (staging) estão em andamento para garantir a estabilidade da integração em produção.
  - **Racional para o Desenvolvimento Faseado**: Guilherme Dekker e Tatiana Nogueira explicaram que a decisão de usar um agente simplificado é uma estratégia deliberada de engenharia para antecipar a entrega de valor. Embora exija algum retrabalho futuro, essa abordagem de fases permite que a equipe estabilize a funcionalidade principal de negociação de ofertas antes de expandir para outras etapas complexas.
  - **Desafios na Comparação de Métricas**: Fabio Zveibil levantou preocupações sobre a dificuldade de comparar as métricas da nova arquitetura com o fluxo antigo, devido à natureza iterativa e rápida das mudanças. A equipe reconheceu esse desafio e concordou que a prioridade de entregar valor e aprender com o comportamento em produção justifica a complexidade temporária de comparação.
  - **Mecânicas de Transbordo e Atendimento**: Tatiana Nogueira e Ronaldo Dias detalharam que, caso o agente de inteligência artificial não consiga resolver a demanda do cliente, o fluxo será transbordado para um consultor. Inicialmente, isso será feito via tarefas genéricas no portal de operações. A equipe planeja desenvolver funcionalidades futuras para que o consultor possa editar dados e anexar documentos diretamente em nome do cliente.
  - **Governança de Decisão e Autonomia do Agente**: A equipe discutiu como o agente de inteligência artificial decide se deve atuar ou transbordar o atendimento. Foi estabelecido que o agente possui autonomia para avaliar, em cada turno de conversa, se possui capacidade técnica para resolver a demanda do cliente. A decisão de quando o agente atua baseia-se na governança definida pela equipe e não depende de um orquestrador rígido para cada passo.
  - **Arquitetura Técnica do Agente**: Guilherme Dekker esclareceu que o agente de inteligência artificial não é um orquestrador complexo, mas sim um respondedor de turno a turno. Ele processa mensagens do cliente, consulta o histórico do caso e recebe do orquestrador as etapas disponíveis. Essa estrutura garante que o agente responda ao estado atual do fluxo sem tentar gerenciar a orquestração completa da jornada.
  - **Status Operacional da Nova Arquitetura**: Tatiana Nogueira resumiu que a nova arquitetura já suporta perfis de cliente como Ouro, vistoria, renda e residência. O portal de operações foi atualizado para permitir que a equipe de formalização resolva restrições contratuais que antes exigiam intervenção manual excessiva, com planos de expandir esses recursos para o time comercial em breve.
  - **Implementação de Cédula de Crédito Bancário e Ofertas de Cartão**: Gabriela Marques anunciou que foi ativada a sinalização para a emissão de Cédula de Crédito Bancário (CCB) mãe e para a oferta de cartão de crédito para todos os clientes na nova arquitetura. A equipe monitorará os resultados durante o dia para garantir a segurança antes de manter a configuração ativa durante o fim de semana.
  - **Melhorias no Tratamento de Refluxo**: Tatiana Nogueira e Fabio Zveibil abordaram o processo de refluxo para documentos com pendências. O sistema agora envia automaticamente uma mensagem via WhatsApp ao cliente assim que a equipe de formalização identifica uma pendência no portal. Essa comunicação direciona o cliente ao centro de atendimento para regularização, solucionando um problema crítico de abandono observado em fluxos anteriores.
  - **Testes de Estresse do Orquestrador**: Ronaldo Dias concluiu informando que estão sendo realizados testes de estresse no orquestrador para validar sua robustez. Esses testes cobrem diversas combinações de fluxos possíveis, garantindo que o orquestrador consiga lidar com variações e manter a integridade dos estados da proposta, independentemente da etapa em que o cliente se encontra.
  - **Orquestrador e Testes de Pressão**: Ronaldo Dias informa que a equipe está operando no orquestrador e em testes de pressão para cobrir cenários complexos, como a troca de garantias. O objetivo central é validar se a estrutura do orquestrador suporta todos os processos previstos antes que a funcionalidade seja totalmente implementada na experiência do cliente ou no backoffice, facilitando assim o desenvolvimento futuro.
  - **Lançamento do Top-up com Cédula de Crédito Bancário mãe**: Tatiana Nogueira comunica que o produto de crédito conhecido como "top-up" com Cédula de Crédito Bancário mãe será lançado na próxima segunda-feira. Todos os clientes que possuírem uma Cédula de Crédito Bancário mãe e solicitarem o "top-up" serão processados através desta nova arquitetura.
  - **Fluxo Automatizado de Débitos Veiculares**: Tatiana Nogueira detalha que foi implantado um novo fluxo para clientes que possuem débitos veiculares. Quando essa é a única restrição do cliente, o processo ignora a equipe de formalização e segue diretamente para a Business Service Platform (BSP) para execução do pagamento. Existe um planejamento em curso para permitir que clientes com outras restrições adicionais também sejam elegíveis a este fluxo automático.
  - **Comunicação e Experiência do Cliente na Quitação de Débitos**: Luccas Speranzini, Tatiana Nogueira, Ronaldo Dias e Eduardo Costa debatem a experiência do cliente durante a confirmação de débitos. Luccas Speranzini observa que a nova abordagem de quitar débitos automaticamente difere do processo atual onde o cliente tinha a opção de escolha. Eduardo Costa ressalta que, como a consulta de débitos ocorre apenas no final da esteira para otimização de custos e funil, a apresentação desses descontos na tela de resumo pode gerar confusão para o cliente, que pode esperar receber o valor original acordado anteriormente. O grupo concorda sobre a necessidade de revisar a comunicação para evitar atritos nessa etapa da jornada.
  - **Gestão de Débitos e Limite Adicional**: Fabio Zveibil retoma a discussão sobre o uso de limite adicional para cobrir débitos e a possibilidade de permitir que o cliente edite esses valores, algo que ainda não está implementado. Tatiana Nogueira propõe monitorar o feedback das equipes comercial e de formalização para avaliar a necessidade de melhorias antes de realizar mudanças adicionais.
  - **Planejamento de Testes de Pressão e Roadmap**: Tatiana Nogueira compromete-se a apresentar, na próxima reunião, uma visão visual do fluxo de autoatendimento. Eduardo Maçan solicita a inclusão de previsões de datas para os testes de pressão mais importantes. Tatiana Nogueira confirma que trará o roteiro (roadmap) e as datas solicitadas para o alinhamento do grupo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ftCA0nI2vyb2db1U3_ktDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
