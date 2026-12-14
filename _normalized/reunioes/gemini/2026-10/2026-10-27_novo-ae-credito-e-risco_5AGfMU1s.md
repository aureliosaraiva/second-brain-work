---
title: Novo AE - crédito e risco
date: 2026-10-27
datetime_madrid: "2026-10-27 19:50"
datetime_brt: "2026-10-27 15:50"
source: gemini-meet-notes
drive_id: 1IUJGXZuJL6MxIPR3ElP8FoxyDxQyFWJaa3k5AGfMU1s
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Adrielly Pacheco, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Henrique Carreira, Julia Santos, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Mateus Alcova, Miriam Komatsu, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thais Matos, Vilka Beckler, Vinny Albuquerque, Vitor Ribeiro]
absent: [Carolina Panissa, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Gustavo Bertolino, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Natasha Barros, Renato Filippelli, Silvio Luiz Gualberto Junior, Vinicius Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-27_novo-ae-credito-e-risco/gemini-5AGfMU1s.md
raw_id: reu-2026-10-27-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Revisão operacional cobrindo CCB e zona de risco e arquitetura de First Loan.

**Operação de CCB**
Redução de carência para 30 dias operando em esteiras.

**Zona de Risco**
Desenvolvimento da análise manual de crédito em andamento.

**Arquitetura First Loan**
Identificado refluxo como principal gargalo devido a reenvio de documentos.

## Detalhes

**Operação de CCB e Redução de Carência**: Tatiana Nogueira relatou problemas nas esteiras na semana anterior, enquanto Francisco Tega (Tega) comentou sobre o fluxo de clientes com CCB mãe após ajustes. Francisco Tega (Tega) informou que a redução de carência para 30 dias está operando para ambas as esteiras, com acompanhamento de Marcelo, conforme discutido por Tatiana Nogueira, Francisco Tega (Tega) e Julia Santos.

-----

**Status do Desenvolvimento da Zona de Risco de Crédito**: Tatiana Nogueira introduziu a pauta sobre a zona de risco (GR zone) de crédito e garantidores. Renan Santos explicou que o desenvolvimento da análise manual de crédito e preços utilizando informações da LAP está em andamento e deve ser finalizado entre quarta e quinta-feira, mas a repetição ainda depende de tags.

-----

**Validação de Tags e Dados do Driver para Cross-Sell**: Lilian Celeguim e Fernando Guimaraes De Andrade Ferreira Dos Santos discutiram o uso do modo sombra no motor e a necessidade de tags em comparação com dados do driver para identificar cross-sell. Renan Santos e Tatiana Nogueira avaliaram que é possível iniciar testes utilizando o driver e ajustar as tags em paralelo para evitar esforço duplicado.

-----

**Complexidade de Regras e Impacto no Volume da Mesa**: Fernando Guimaraes De Andrade Ferreira Dos Santos, Gustavo De Paschoa Nolasco De Castro e Renan Santos debateram a complexidade de manter validações detalhadas por tags versus categorias simplificadas de contratos ativos ou quitados no motor. Flávio Costa Schechter e Lilian Celeguim questionaram se a simplificação para ativo ou quitado atende às regras específicas de produtos como antecipação de salário ou seguros.

-----

**Estratégia de Direcionamento para a Mesa de Análise**: Renan Santos apontou que o motor poderia derivar casos para a mesa com base em informações de contratos ativos ou quitados, embora Francisco Tega (Tega) e Andre Sanches Baliulevicius tenham alertado sobre o risco de sobrecarga na capacidade operacional da mesa sem regras automatizadas completas. Tatiana Nogueira alinhou que o processo seguirá com os dados disponibilizados por Fernando Guimaraes De Andrade Ferreira Dos Santos e validação de Lilian Celeguim, mantendo o desenvolvimento das tags em paralelo.

-----

**Atualização sobre a Iniciativa de Garantidor**: Tatiana Nogueira e Renan Santos atualizaram o status da iniciativa de garantidor, com previsão de fechamento de desenvolvimento na semana corrente e testes na semana seguinte. Adrielly Pacheco e Gustavo De Paschoa Nolasco De Castro confirmaram o número do card (494) e a inclusão de validações de Know Your Customer, biometria, documentoscopia e comprovante de residência na política automatizada.

-----

**Priorização de Ajustes no Backlog de Motores**: Tatiana Nogueira e Fernando Guimaraes De Andrade Ferreira Dos Santos revisaram os itens prioritários, incluindo o garantidor, a correção de renda para Top-up buscando dados do RDA em vez de Lalua na etapa de renda, e secundariamente o ajuste na data de expiração da proposta de sete para 15 dias. Tatiana Nogueira definiu priorizar o garantidor e o tema de Top-up para mitigar erros e evitar o aumento desnecessário de volume na mesa.

-----

**Volume e Gargalos na Nova Arquitetura de First Loan**: Guilherme Mello Santos questionou sobre o volume de First Loan na nova arquitetura, e Tatiana Nogueira apresentou dados para a revisão mensal com Sérgio, apontando conversão de 4.5% versus 6.9% na arquitetura atual, ou 5.4% versus 6.1% excluindo o Know Your Customer externo. Tatiana Nogueira identificou o refluxo como o principal gargalo devido ao reenvio incorreto de documentos de renda e residência, detalhando planos de mitigar o reenvio automático após múltiplos erros e alinhar a priorização de atendimento com o time comercial.

-----

**Planejamento de Expansão e Funcionalidades Futuras**: Tatiana Nogueira projetou o início da expansão de públicos em novembro e rollout completo em dezembro, adicionando a priorização da troca de garantia e ferramentas de edição de dados como telefone e e-mail para reduzir casos de fallback.

-----

**Segregação de Permissões nas Tarefas de Risco e Formalização**: Raquel Freitas questionou sobre a permissão das tarefas, e Renan Santos confirmou que o ajuste já foi realizado para segmentar o acesso, garantindo que o time comercial visualize apenas tarefas comerciais, a formalização visualize apenas formalização, e o crédito visualize apenas crédito.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zqDT2KC0o4-MIw7g-H_cDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
