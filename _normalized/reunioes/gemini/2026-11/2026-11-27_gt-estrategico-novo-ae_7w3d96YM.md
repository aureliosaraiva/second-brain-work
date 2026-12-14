---
title: GT Estratégico Novo AE
date: 2026-11-27
datetime_madrid: "2026-11-27 15:17"
datetime_brt: "2026-11-27 11:17"
source: gemini-meet-notes
drive_id: 1f0iCaFYywX6EIqysmDkyXoiSr1azO3hY2pr7w3d96YM
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Felipe Bergamin, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Henrique Luiz Sousa, Karina Lima Guimarães Firmino, Lucas Satiro, Lucas Souza, Maria Moreira, Matheus Costa Dos Santos, Paula Carolina Silva, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Victor Hugo Moreira De Souza, Vinicius Goromar]
absent: [Ana Lucia, Igor Oliveira, Leonardo Cruz, Luccas Speranzini, Marcos Masuchi, Renato Gonçalves, Tiago Corga]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-27_gt-estrategico-novo-ae/gemini-7w3d96YM.md
raw_id: reu-2026-11-27-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Reunião analisou métricas da nova arquitetura e planejou o rollout com ajustes no fluxo

**Resultados da nova arquitetura**
Volume de contratos cresceu 7 por cento com conversão superior na esteira nova. Rollout gradual continuara em dezembro com novos públicos e validação de cronograma.

**Correção e análise de fluxos**
Bug em documentoscopia reduziu temporariamente a conversão de crédito na esteira. Equipe ajustou testes de regressão e retomou índices positivos nas safras atuais.

**Inteligência artificial no atendimento**
Inteligência artificial assumiu tentativas de refluxo de documentos antes da intervenção humana. Primeiro caso prático via WhatsApp foi apresentado com ajustes de risco.

## Detalhes

**Resultados e Métricas da Nova Arquitetura**: Tatiana Nogueira abriu a reunião apresentando um panorama sobre o crescimento do volume de contratos na nova arquitetura, registrando um aumento aproximado de 7%, embora o foco principal de conversão gradual e o rollout completo comecem em dezembro. Lucas Satiro e Ronaldo Dias detalharam que a conversão atual da nova esteira está em 9,5%, o que supera a esteira antiga devido a uma concentração de topup, que possui conversão superior. Ronaldo Dias explicou que a conversão média deve cair e se equiparar à esteira antiga em dezembro com a adição de novos públicos como garantidor e B2B, que convertem menos. Fabio Zveibil questionou o plano de rollout rápido de 5% para 100% a partir de terça-feira, o que levou a uma discussão sobre o cronograma de liberação gradual e a priorização da eficiência do negócio.

-----

**Planejamento do Rollout e Gestão de Riscos**: Tatiana Nogueira e Ronaldo Dias explicaram que o plano de rollout prevê aumentos de 10% a cada semana na primeira quinzena de dezembro para atingir até 30% com os leads de melhor performance, e expandir para 100% no início de janeiro, abrangendo garantidores e B2B se os indicadores se mantiverem estáveis. Flávio Costa Schechter levantou questionamentos sobre o alinhamento de alçadas e problemas em topup, ao que Ronaldo Dias respondeu que as questões de alçadas já foram travadas para envio à mesa quando necessário. Tatiana Nogueira acrescentou que a equipe está realizando um levantamento liderado por Érica para catalogar o que é essencial para o rollout e o que pode ser tratado posteriormente.

-----

**Decisão sobre o Fluxo de Fallback**: Guilherme Dekker propôs desligar o fluxo de fallback da nova para a esteira antiga para evitar mascarar problemas e gerar ruídos na operação. Felipe Bergamin apoiou a remoção, destacando que o fallback gera custo operacional elevado, exigindo que consultores descarte manualmente cerca de 60 contratos por mês com conversão próxima de 3,5%. Ronaldo Dias argumentou que o fallback ainda é necessário para públicos que não são atendidos atualmente e propostas expiradas. Fabio Zveibil reforçou a disposição de investir em dezembro para resolver problemas estruturais e sugeriu criar uma linha de corte para desligar o fallback de funcionalidades, mantendo apenas para casos sem atendimento. Lucas Satiro comprometeu-se a analisar os números de originação e o impacto da remoção do fallback.

-----

**Correção de Bugs e Impacto na Conversão**: Lucas Satiro e Ronaldo Dias relataram uma queda recente na conversão de crédito causada por um bug em documentoscopia e know your customer, que gerou zonas cinzentas (\*grayzones\*) e descartou indevidamente leads em estoque em vez de abrirem tarefas assistidas. Ronaldo Dias explicou que o problema afetou o estoque existente e serviu de aprendizado para aprimorar os testes de regressão (\*pressure tests\*) e garantir a retrocompatibilidade em futuras entregas. Tatiana Nogueira e Lucas Satiro apontaram que as safras atuais já mostram recuperação nos índices de conversão, e que melhorias na mesa de formalização e nas edições de dados estão auxiliando na retenção de leads.

-----

**Análise de Fluxos e Tratamento de Refluxos**: Ronaldo Dias e Lucas Satiro discutiram o impacto do refluxo de renda e residência, mencionando que a adoção de um fluxo forçado para o consultor na terceira tentativa de envio gerou menor coleta de documentos, mas uma taxa de aprovação ligeiramente superior. Com a entrega do tratamento de refluxo de documentos pela inteligência artificial, a equipe decidiu ajustar o momento de transbordo para o consultor, permitindo que a inteligência artificial realize mais tentativas antes da intervenção humana. Guilherme Dekker e Fabio Zveibil debateram aspectos de prevenção à fraude e lavagem de dinheiro associados a perfis de renda complexos, enquanto Flávio Costa Schechter mencionou estudos para estimar renda com base em gastos e comportamento no Open Finance.

-----

**Questões de Topup e Casos de Uso da Inteligência Artificial**: Lucas Satiro apresentou dados sobre o volume de topup com CCB mãe e os desafios relacionados a simulações repetidas e tickets baixos na nova esteira. Fabio Zveibil e Eduardo Costa questionaram a necessidade de permitir que clientes criem múltiplos leads duplicados, defendendo regras de embargo mais rígidas e melhorias na experiência do usuário para evitar sobrecarga no backoffice. Por fim, Victor Hugo Moreira De Souza apresentou o primeiro caso de uso prático do atendimento de refluxo via WhatsApp utilizando a inteligência artificial Antonela, detalhando a jornada de um cliente autônomo e os ajustes em andamento com as áreas de risco e formalização para otimizar as interações e guard rails.

-----

**Resolução da Cauda Longa do Pareto e Atendimento de Leads**: Guilherme Dekker indicou que a questão relacionada ao princípio de Pareto poderá ser solucionada até o mês de dezembro, embora permaneça uma cauda longa que demandará mais tempo para resolução. Fabio Zveibil levantou questionamentos acerca da orientação aos clientes para a solicitação de boletos bancários, recebendo o esclarecimento de Victor Hugo Moreira De Souza de que o procedimento é realizado na primeira ocorrência e em situações de refluxo. Além disso, Victor Hugo Moreira De Souza apontou que o atendimento vigente contempla apenas os leads que mantêm conversas abertas ou fechadas por inteligência artificial (IA), ao passo que os leads de autosserviço sem comunicação prévia já constam no planejamento de expansão, mas o acesso ainda não foi liberado.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lEV__4F89HX1gFq3Iv5IDxIYOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
