---
title: Novo AE - crédito
date: 2026-04-28
datetime_madrid: "2026-04-28 21:11"
datetime_brt: "2026-04-28 16:11"
source: gemini-meet-notes
drive_id: 19u8-qe1CahAmraBsxub9W7CWyana8An82rGdws0mMbg
drive_url: "https://docs.google.com/document/d/19u8-qe1CahAmraBsxub9W7CWyana8An82rGdws0mMbg/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Julia Santos, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Raquel Freitas, Renan Santos, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vinicius Rodrigues, Vitor Ribeiro]
absent: [Gabriela Marques, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Renato Filippelli]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-28_novo-ae-credito/gemini-dws0mMbg.md
raw_id: reu-2026-04-28-novo-ae-credito
---

# Novo AE - crédito

## Resumo

A reunião abordou limites contratuais, pendências técnicas de Know Your Customer e regras de validade de crédito.

**Regra de limite contratual**
Manutenção da regra de 30.000 reais definida por risco, mantendo o ticket médio atual abaixo do limite. O modelo passará por revisões para expandir a aprovação automática no futuro.

**Resolução de pendências técnicas**
Política de Know Your Customer finalizada e funcional em produção. Equipe de tecnologia investiga discrepâncias de renda entre sistemas para garantir consistência nas aprovações de leads.

**Validade de carta crédito**
Decisão de implementar prazos diferenciados por produto, retornando o período de validade pelo motor de crédito. O sistema será agnóstico para permitir flexibilidade conforme a necessidade do negócio.

## Detalhes

- **Discussão Informal e Introdução à Agenda**: Houve uma breve conversa introdutória sobre o clima e fantasias, seguida pela apresentação da agenda da reunião por Tatiana Nogueira, que incluiu três pontos principais: pendências da primeira entrega, a regra de limite de R$ 30.000,00 na política de contrato e a regra de validade da carta de crédito. O time estava completo para a reunião, e foi decidido iniciar com a discussão sobre o limite de R$ 30.000,00, tema que Renan Santos considerava ser o de maior preocupação.
  - **Análise da Regra de Limite de R$ 30.000,00**: Renan Santos observou que a análise indicou um baixo impacto em termos de volume, mas alertou que isso poderia atrasar a conclusão do primeiro contrato na nova esteira, pois exigiriam o processamento de mais leads. Francisco Tega (Tega) informou que o ticket médio atual é de R$ 20.427,00, e um corte de R$ 30.000,00 capturaria apenas uma parcela menor do público.
  - **Manutenção e Impacto da Regra de R$ 30.000,00**: Vitor Ribeiro confirmou que a regra seria mantida no curto prazo, pois foi baseada no ticket médio, mas a equipe planeja revisar o modelo para expandir a aprovação automática no médio prazo. Lucas Satiro complementou que 75% dos perfis Ouro em contrato estão abaixo de R$ 30.000,00, mas a regra impacta 25% deles, o que dificulta o fechamento de contratos no autoatendimento durante o primeiro marco.
  - **Próximos Passos para a Regra de Limite**: Em resposta à manutenção da regra, Tatiana Nogueira sugeriu levar uma proposta de aumentar o percentual de impacto para acelerar o aprendizado, já que o parceiro pode estar disposto a aceitar um impacto maior na originação. Vitor Ribeiro reiterou que o ponto de corte permanecerá em R$ 30.000,00 por questões de risco, mas a equipe está trabalhando para rever o novo perfil.
  - **Status da Primeira Entrega (Know Your Customer)**: Renan Santos relatou que a pendência da política Know Your Customer (KYC) da primeira entrega foi resolvida. Eles duplicaram a política e a adequaram ao novo sistema (o 10), e os testes em produção já foram concluídos com sucesso, indicando que toda a esteira de produção está funcional.
  - **Discrepância na Política de Renda e Testes em Produção**: Um problema foi identificado nos testes de produção: um lead que era isento de política na esteira antiga foi rejeitado na nova, especificamente nos itens de residência e renda. Silvio Luiz Gualberto Junior explicou que uma regra de filtro duro para renda presumida/informada foi desativada, mas o caso do lead em questão ainda apresentava uma diferença de 25%. A equipe de tecnologia decidiu comparar os resultados de renda presumida entre o sistema antigo (backend) e o novo (crio) para entender a discrepância.
  - **Análise das Diferenças de Regras e Fontes**: Gustavo De Paschoa Nolasco De Castro destacou que a migração da regra foi feita com base em documentação e, em teoria, não deveria haver mudanças, mas atualizações no modelo de renda ou nas fontes de dados poderiam causar as diferenças observadas. Francisco Tega (Tega) concordou que a API e a chamada são as mesmas, mas mudanças temporais ou na fonte (CODEM) podem gerar valores diferentes, e ofereceu-se para ajudar a revisar o tema com Silvio. Como solução temporária para os testes, Gustavo De Paschoa Nolasco De Castro propôs usar a flexibilidade do crio para aprovar temporariamente esses clientes e permitir a continuidade dos testes.
  - **Discussão sobre a Validade da Carta de Crédito**: A pauta seguinte tratou da validade da carta de crédito, que é de 30 dias no Home Equity (Home) e 60 dias no Auto Equity (Auto). Renan Santos explicou que, na esteira antiga, o descarte automático de LAPs após 30 dias era feito pela Business Unit (BU) no código, mas na nova esteira isso não ocorrerá, gerando a necessidade de definir um novo processo. Eles propuseram que a data de expiração fosse fornecida como um \*output\* da política de crédito para automatizar o descarte, permitindo flexibilidade na regra.
  - **Definição da Regra de Descarte e Flexibilidade**: A equipe discutiu se o descarte automático deveria ocorrer mesmo para leads muito engajados ou próximos da assinatura. Ronaldo Dias e Francisco Tega (Tega) concordaram que o descarte automático é complexo e sugeriram usar a data da última alteração do lead, em vez da data de criação, como gatilho, especialmente para Home Equity, que tem etapas manuais e custosas. Foi acordado que a validade deve ser diferenciada por produto (Home e Auto) e que a plataforma deve ser agnóstica para permitir flexibilidade (ex: validades diferentes para públicos diferentes).
  - **Implementação Técnica do Prazo de Validade**: Em vez de passar a data efetiva, Francisco Tega (Tega) sugeriu que o motor retornasse um prazo de validade (ex: 15 ou 20 dias), para simplificar o processo e não complicar feriados ou finais de semana. Renan Santos aceitou a proposta, mas alertou que a regra ainda estaria vinculada ao conceito de "prazo a partir da data de criação do lead". Renan Santos destacou a urgência em resolver essa frente nos próximos 30 dias, já que a nova esteira não tem esse prazo e continuará com leads ativos indevidamente.
  - **Próximos Passos e Encerramento**: Tatiana Nogueira adiou a discussão sobre o roadmap para a próxima semana, visando mapear quaisquer dependências pendentes com o time de motores de risco para as próximas entregas.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-ZclFlhHHK2vbq4nPTuYDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
