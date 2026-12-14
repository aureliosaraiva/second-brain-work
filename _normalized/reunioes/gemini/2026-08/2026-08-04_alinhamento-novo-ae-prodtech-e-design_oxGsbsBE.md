---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-08-04
datetime_madrid: "2026-08-04 16:08"
datetime_brt: "2026-08-04 11:08"
source: gemini-meet-notes
drive_id: 1r7ym5peXjr51FyRlT9-Iie5vatxmGC6dGSboxGsbsBE
drive_url: "https://docs.google.com/document/d/1r7ym5peXjr51FyRlT9-Iie5vatxmGC6dGSboxGsbsBE/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Rafaela Grochewski, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-04_alinhamento-novo-ae-prodtech-e-design/gemini-oxGsbsBE.md
raw_id: reu-2026-08-04-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

A reunião abordou otimizações técnicas e conversão na jornada, priorizando testes de fluxo para melhorar resultados operacionais.

**Otimização de investigações técnicas**
Falhas na conversão da oferta destacaram a fragilidade do sistema de dados. A estratégia de designar um responsável semanal para tratar gargalos técnicos visa priorizar a estabilidade operacional.

**Teste de fluxo documental**
A baixa conversão no envio de documentos motivou a decisão de implementar um teste de inversão da ordem entre biometria e documentação durante 24 horas.

**Estratégia de vendas e autenticação**
Discussões focaram na viabilidade técnica para remover a necessidade de One Time Password redundante e na manutenção do modelo híbrido de consultores humanos e inteligência artificial.

## Detalhes

- **Agendamento de Reuniões**: Ronaldo Dias discutiu os desafios de coordenar agendas complexas entre a equipe, destacando que alinhar horários com diversos participantes frequentemente exige um suporte administrativo para garantir que as reuniões sejam viáveis.
  - **Resolução de Problemas na Escolha de Oferta**: Ronaldo Dias abordou uma queda recente na conversão da "escolha oferta". A causa raiz identificada foi uma alta taxa de erro no sistema de Car Big Data entre sexta-feira e domingo, que resultava em uma mensagem de erro na experiência do cliente em vez de exibir a proposta. O processo foi considerado insuficiente, pois o sistema era resiliente ao erro ao mostrar a falha, mas falhava em conduzir o lead para a tela de oferta.
  - **Aprimoramento do Processo de Investigação Técnica**: Para evitar que problemas técnicos sejam tratados como tarefas secundárias, Ronaldo Dias propôs alocar um integrante da equipe por semana para atuar como um responsável dedicado a investigar e resolver gargalos. Essa estratégia visa garantir que problemas emergentes sejam tratados com a devida prioridade, sem interromper o fluxo total de trabalho do time.
  - **Acesso e Portabilidade de Artefatos de Dados**: Ronaldo Dias e Lucas Satiro discutiram a dificuldade em acessar controles e dados de jornadas antigas durante horários atípicos. Ronaldo Dias sugeriu a migração desses controles para o Google Apps Script para otimizar o tempo e reduzir a dependência de acessos restritos, iniciativa que Lucas Satiro apoiou, oferecendo compartilhar arquivos e consultas existentes para facilitar a transição.
  - **Queda na Conversão de Envio de Documentos**: Ronaldo Dias apontou uma conversão significativamente baixa (aproximadamente 62%) na etapa de envio de documentos em comparação com a biometria. Os participantes discutiram hipóteses para esse comportamento, sugerindo que a fricção pode estar relacionada à exigência de esforço físico do usuário (tirar fotos) ou à desconfiança em relação ao componente de documentoscopia do parceiro.
  - **Teste de Inversão de Ordem (Biometria e Documentos)**: Ronaldo Dias propôs realizar um teste A/B para inverter a ordem da biometria e da documentoscopia na jornada do usuário. O objetivo é verificar se a queda na conversão é causada pela natureza da tarefa ou pela posição na jornada. Renan Santos e Rafaela Grochewski concordaram com o teste, decidindo implementá-lo por 24 horas para coletar dados e avaliar se a mudança melhora a conversão antes de definir um padrão permanente.
  - **Fricção no Processo de OTP e Login**: Rafaela Grochewski e Ronaldo Dias analisaram a alta taxa de desistência no processo de OTP (One-Time Password). Ronaldo Dias explicou que, após a remoção do filtro de "New Account", usuários que já possuem conta podem estar sofrendo atrito ao serem solicitados a fornecer um OTP após já terem se autenticado.
  - **Viabilidade Técnica para Otimização de Autenticação**: Aurelio Saraiva e Renan Santos debateram a necessidade técnica de solicitar OTP para usuários que já se autenticaram previamente no formulário de lead. A equipe discutiu a possibilidade de verificar se o e-mail ou telefone do usuário já foi validado ou se a sessão é confiável, visando eliminar a necessidade de OTP redundante para esses casos específicos. A equipe decidiu aprofundar a investigação sobre a viabilidade técnica dessa mudança em paralelo com o teste de inversão de documentos.
  - **Desenvolvimento de Edição de Proposta no Backoffice**: Ronaldo Dias enfatizou a necessidade de priorizar uma versão inicial ("V0") de edição de propostas no backoffice. Este recurso é considerado fundamental para que consultores de vendas possam ajustar condições com clientes e superar objeções, sendo um pré-requisito estratégico para a jornada com agentes de vendas.
  - **Estratégia para o Modelo Comercial**: Ronaldo Dias, Eduardo Maçan e Rafaela Grochewski discutiram o modelo de atuação comercial, convergindo para a ideia de que, mesmo com o uso de agentes de IA, a presença de consultores humanos será mantida. A equipe reconheceu que, para atingir as metas de volume, é necessário melhorar as taxas de conversão na esteira nova, viabilizando o aumento do tráfego.
  - **Plano de Execução e Monitoramento**: Ronaldo Dias encerrou a reunião consolidando os próximos passos: a equipe realizará o teste de inversão de ordens por 24 horas para monitorar os resultados e continuará a análise técnica sobre o OTP e as projeções de conversão em conjunto com Lucas Satiro.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nEWHRjjwGYArJSLOq3L4DxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
