---
title: Novo AE - crédito e risco
date: 2026-10-13
datetime_madrid: "2026-10-13 21:48"
datetime_brt: "2026-10-13 16:48"
source: gemini-meet-notes
drive_id: 1Ykka7mSVgLGAIeraoOuIvd1LNOkIHkYeIofE4LzxS0s
drive_url: null
owner: null
language: null
guests: [Adrielly Pacheco, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Carolina Panissa, Dalton Concencio, Eduardo Mallet, Eduardo Maçan, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Raquel Freitas, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Vilka Beckler, Vinny Albuquerque]
absent: [Eduardo Costa, Erika Miwa Takahama, Felipe Lopes Cuore, Guilherme Malinski, Gustavo Bertolino, Julia Santos, Leonardo Sciola, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Natasha Barros, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-13_novo-ae-credito-e-risco/gemini-E4LzxS0s.md
raw_id: reu-2026-10-13-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Desenvolvimento do Prodtec e alinhamento de valores com regras de cross-sell e migração

**Tratamento de Crédito e Limites**
Desenvolvimento da Grezone de crédito no Prodtec iniciou. Operação comercial usará valor líquido enquanto funding exigirá o valor bruto.

**Regras de Carência e Pricing**
Negociação de carência permanecerá estritamente sob alçada de crédito. Testes com pricing confirmarão a parametrização do Max Total Value de 150000.

**Política de Cross-sell**
Conceitos da política de cross-sell foram aprovados e priorização junto a motores ocorrerá em breve.

## Detalhes

- **Tratamento da Grezone de Crédito no Prodtec**: Renan Santos informou que o tratamento da Grezone de crédito está em andamento no Prodtec, com início do desenvolvimento programado para a semana corrente e uma primeira versão para testes prevista para a semana seguinte. Vilka Beckler e Renan Santos orientaram que dúvidas podem ser tiradas com Carol ou Júlia, ressaltando que Júlia encontra-se de férias.
  - **Comparação entre os Limitadores Max Ticket e Max Total Value**: Renan Santos explicou que o limitador Max Ticket baseava-se em valor bruto nas telas antigas do MDA, mas gerava erros de cálculo no pricing, o que motivou a criação do Max Total Value, limitador que engloba custos adicionais e taxas (como a taxa do Detran).
  - **Conflito entre Valor Líquido Operacional e Exigências de Funding**: Flávio Costa Schechter detalhou o problema de que a operação sempre priorizou o valor líquido para melhor compreensão da clientela, enquanto o funding exige o saldo devedor bruto preenchido com todas as custas (incluindo IOF, Detran e TC), exigindo bloqueios na raiz para operações que excedam o teto.
  - **Coexistência de Valores Bruto e Líquido na Operação**: Ficou decidido que a operação comercial e as alçadas continuarão utilizando o valor líquido, enquanto o valor bruto atuará como uma regra de elegibilidade e guardrail final para o funding, conforme alinhado entre Flávio Costa Schechter, Vilka Beckler, Lilian Celeguim, Ronaldo Dias e Renan Santos.
  - **Alertas Visuais para Limites Ultrapassados no Sistema**: Carolina Panissa e Vilka Beckler esclareceram que o sistema de cálculo (Middol) já emite alertas visuais em vermelho nas porcentagens (como limites de LTV) e impede aprovações quando os parâmetros preestabelecidos são ultrapassados, o que foi validado como suficiente pela equipe.
  - **Impacto de Alterações de Vencimento e Carência nos Tetos de Crédito**: Francisco Tega introduziu um problema adicional relacionado a solicitações de alteração de data de vencimento e acúmulo de juros que podem estourar o teto máximo. Renan Santos e Francisco Tega discutiram que a nova arquitetura contemplará variações de carência retornadas pelo motor (testadas em faixas de 30 a 92 dias).
  - **Autonomia sobre Condições de Carência**: Luccas Speranzini pontuou que, diferentemente do Home Equity, no Auto Equity a negociação de carência pelo canal comercial nunca foi praticada e não deve ser flexibilizada, devendo permanecer estritamente sob a alçada de crédito e pricing, o que foi apoiado por Ronaldo Dias e Renan Santos.
  - **Proposta de Ajuste na Nomenclatura de Carência**: Flávio Costa Schechter sugeriu alterar o nome da variável "carência" para "dias para o vencimento", argumentando que o conceito técnico de carência difere de parcelas postecipadas padrão de 30 dias. Luccas Speranzini e Renan Santos concordaram sobre a importância de separar conceitualmente a carência da data do primeiro vencimento.
  - **Validação Técnica do Max Total Value no Pricing**: Renan Santos, Fernando Guimaraes De Andrade Ferreira Dos Santos e Gustavo De Paschoa Nolasco De Castro discutiram a necessidade de realizar testes com o pricing para confirmar se o sistema aceitará e parametrizará corretamente o Max Total Value (estipulado em 150 mil) como output.
  - **Desenho da Política de Cross-sell e Repetição**: Vilka Beckler e Lilian Celeguim apresentaram o escopo da política de cross-sell desenvolvida com a equipe de Francisco Tega, estruturando a diferenciação entre clientes com contratos quitados e ativos, além de padronizar nomenclaturas em planilha compartilhada com Renan Santos.
  - **Tratamento de Exceções de Repetição para Casos Especiais**: Lilian Celeguim apontou que dados sensíveis como entrega amigável ou busca e apreensão não são capturados pelo Service, exigindo a criação de uma lista customizada em parceria com o time de Reneg para mapear esse público, com ticket já aberto por Francisco Tega.
  - **Validação e Prazos para Fechamento da Política**: Lilian Celeguim e Francisco Tega confirmaram que os conceitos da política de cross-sell já foram validados e aprovados com André, restando apenas repassar os dados para Gustavo De Paschoa Nolasco De Castro entre o dia atual e o seguinte para priorização junto a motores.
  - **Padronização de Tags e Outputs na LAP**: Renan Santos detalhou as três etapas de implementação técnica (identificação de cross-sell via dados de service, automação de processos manuais e envio de tags de output para a LAP), alinhando com Gustavo De Paschoa Nolasco De Castro a necessidade de prefixos padronizados para distinguir os produtos.
  - **Status da Migração para Top-up (TopAP)**: Luccas Speranzini questionou o cronograma para a migração de TopAP. Renan Santos esclareceu que o andamento depende de Tati (ausente na reunião) e da conclusão da análise manual, ficando combinado que Luccas Speranzini alinhará o tema diretamente com Tati via Slack.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HHA_NPAmVnH0cQIOR_xNDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
