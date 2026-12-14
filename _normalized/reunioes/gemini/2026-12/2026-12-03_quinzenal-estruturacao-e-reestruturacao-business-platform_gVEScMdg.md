---
title: Quinzenal Estruturação e Reestruturação <> Business Platform
date: 2026-12-03
datetime_madrid: "2026-12-03 19:04"
datetime_brt: "2026-12-03 15:04"
source: gemini-meet-notes
drive_id: 1rv1AxKVGeyscFsZdYYMrxZVRRu_wJCR1Yk_gVEScMdg
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Aurelio Saraiva, Jovana Caetano, Marcelo Lucio Onofre Nogueira, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinny Albuquerque]
absent: [Eduardo Costa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-12-03_quinzenal-estruturacao-e-reestruturacao-business-platform/gemini-gVEScMdg.md
raw_id: reu-2026-12-03-quinzenal-estruturacao-e-reestruturacao-business-platform
---

# Quinzenal Estruturação e Reestruturação <> Business Platform

## Resumo

Revisão de restrições de veículos e avanço do TOPUP, com desligamento temporário da integração B2B

**Restrições de Transferência de Veículos**
Clientes com CCB mãe enfrentam impedimentos operacionais para transferir veículos devido a exigências contratuais complexas. Decidiu-se manter o crédito sem permitir alterações manuais complexas.

**Desenvolvimento TOPUP e B2B**
Iniciativas TOPUP priorizam aditivos para quitação de múltiplos contratos simultâneos. Falhas na API B2B exigiram o desligamento temporário da integração para evitar o consumo de quota com leads inválidos.

## Detalhes

**Restrições de Transferência de Veículos com CCB Mãe**: Tatiana Nogueira levantou um problema operacional em que clientes com CCB mãe que desejam transferir veículos enfrentam impedimentos, pois o fluxo atual exige a baixa da CCB mãe e a criação de um novo contrato. Tatiana Nogueira considerou o procedimento arriscado e propôs alinhar com a equipe comercial o descarte de clientes que solicitarem alterações de endereço incompatíveis com o sistema. Ronaldo Dias sugeriu comunicar de forma direta ao cliente que o procedimento seguirá o padrão estabelecido, sem dar margem para modificações complexas que exijam reestruturação contratual. Ficou acordado que Tatiana Nogueira validará com as áreas de formalização e comercial o direcionamento para manter o crédito sem permitir alterações manuais complexas.

-----

**Atualizações de Desenvolvimento da Iniciativa TOPUP**: Tatiana Nogueira apresentou um panorama das frentes em desenvolvimento para TOPUP, destacando que a validação de UF de licenciamento reutiliza o fluxo de restrições existente para First Loan. A priorização seguinte focará na criação de aditivos para permitir a quitação de múltiplos contratos simultâneos por parte do cliente, superando a limitação atual que restringe o processo a uma relação de um para um. Na sequência, a equipe planeja priorizar integrações envolvendo B2B e garantidores.

-----

**Queda no Volume de Captação de Leads e Bloqueios Operacionais**: Ronaldo Dias apontou uma redução expressiva na captação diária de leads de proprietários de veículos, caindo de cerca de 150 para menos de 100 entradas recentes. Renan Santos ponderou que a queda pode estar relacionada a incidentes de bloqueio de navegadores devido a restrições em versões atualizadas de agentes de usuário como o Chrome, embora a reversão já estivesse em andamento. A equipe discutiu a consulta a painéis de monitoramento, citando ferramentas como Amplitude e Mixpanel, além de mencionar a ausência temporária de responsáveis pela aquisição de leads como Chiba.

-----

**Ajustes na API B2B e Tratamento de Endereços Ausentes**: Ronaldo Dias e Renan Santos discutiram falhas na API B2B, na qual números de endereço informados por parceiros não são repassados corretamente para a aquisição. Renan Santos detalhou que o problema ocorre tanto no recebimento quanto no repasse interno, exigindo correções em sistemas parceiros e na arquitetura de aquisição. Mateus assumiu a responsabilidade de puxar um épico técnico para pendenciar o fluxo quando o número do endereço estiver ausente, com previsão de testes e entrega para o início da próxima semana. Renan Santos ressaltou que alterações adicionais precisarão contemplar ressalvas de análise automática e zonas cinzentas apontadas em conjunto com Gui e Henrique.

-----

**Desligamento Temporário da Integração B2B**: Tatiana Nogueira observou que TOPUP não possui etapas nativas de comprovação de endereço no fluxo de trabalho atual, o que impede que a solução de contorno resolva todos os casos automaticamente. Diante da falha contínua nos dados de B2B e da ausência de correção imediata até a próxima semana, Tatiana Nogueira tomou a decisão de solicitar a Henrique o desligamento temporário da integração B2B em motores e PQ para evitar o consumo de quota com leads inválidos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Mg_nYXLX0JjyLJTiW7-vDxIROAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
