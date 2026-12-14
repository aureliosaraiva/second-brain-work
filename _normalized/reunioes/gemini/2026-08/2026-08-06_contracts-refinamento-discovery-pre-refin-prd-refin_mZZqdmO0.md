---
title: "[Contracts] - Refinamento (Discovery, Pre-refin, PRD, refin)"
date: 2026-08-06
datetime_madrid: "2026-08-06 19:56"
datetime_brt: "2026-08-06 14:56"
source: gemini-meet-notes
drive_id: 1eBpMhBA7_C0FTR1nkYkbW8AUtj4XK1e0KC6mZZqdmO0
drive_url: null
owner: guilherme.malinski@creditas.com
language: null
guests: [Core Components Contracts, Guilherme Malinski]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-06_contracts-refinamento-discovery-pre-refin-prd-refin/gemini-mZZqdmO0.md
raw_id: reu-2026-08-06-contracts-refinamento-discovery-pre-refin-prd-refin
---

# [Contracts] - Refinamento (Discovery, Pre-refin, PRD, refin)

## Resumo

Reunião abordou atualizações operacionais, corrigiu falhas críticas na Cédula de Crédito Bancário e planejou automação de processos.

**Status operacional e correções**
Assinatura automática em produção obteve sucesso com a equipe de cartão. Equipes iniciaram ajustes necessários na estrutura do banco de dados.

**Falha na Cédula Bancária**
Cédula de Crédito Bancário mãe apresentava erros por expiração de contratos não assinados. Decisão unânime definiu a implementação de regra para desvincular CCBs inutilizadas.

**Fluxo do Home Equity**
Análise do fluxo operacional revelou dependência de sistemas legados ineficientes e processos manuais. Stakeholders planejarão a automatização e padronização dos requisitos operacionais futuros.

## Detalhes

- **Sucesso na Assinatura Automática em Produção**: Maicon Barbosa Fiuza compartilhou uma atualização positiva informando que um caso de assinatura automática entrou em produção com êxito, funcionando corretamente para a equipe de cartão, que havia solicitado essa funcionalidade.
  - **Acompanhamento de Ajustes no Banco de Dados**: Guilherme Malinski e Maicon Barbosa Fiuza discutiram o acompanhamento com Ivan para ajustar a estrutura do banco de dados, confirmando que a equipe já está adiantando o mapeamento do novo campo para garantir a continuidade do processo.
  - **Problema com o Ciclo de Vida da Cédula de Crédito Bancário Mãe**: Natan Rodrigues De Oliveira relatou um problema crítico em produção envolvendo a Cédula de Crédito Bancário (CCB) mãe. Atualmente, quando contratos são gerados, mas expiram sem assinatura, a CCB mãe permanece ativa, o que gera erros quando um cliente tenta gerar um novo contrato, pois o sistema identifica múltiplas CCBs mães ativas para o mesmo cliente.
  - **Solução para a CCB Mãe**: O grupo concordou que é necessário implementar uma regra para descartar ou desvincular a CCB mãe caso o contrato não seja assinado ou seja cancelado. Uma solução paliativa já foi implementada pela equipe em produção, utilizando o conjunto de contratos em reestruturação para vincular à CCB mãe correta. Guilherme Malinski comprometeu-se a abrir uma tarefa para definir e implementar a regra definitiva, envolvendo a equipe que estruturou a CCB mãe.
  - **Visão Geral do Produto de Crédito com Garantia de Imóvel**: Ronaldo Dias apresentou o fluxo do produto de crédito com garantia de imóvel (Home Equity), explicando que, ao contrário do produto de automóvel, ele não possui diferenciação de perfis fixos, gerenciando um número variado de participantes e diferentes estruturas de dívida ou garantia.
  - **Jornada do Cliente e Análise de Crédito**: A jornada envolve uma análise de crédito inicial, vistoria do imóvel (remota ou presencial), comprovação de renda e uma análise jurídica minuciosa do imóvel para mitigar riscos judiciais, como processos trabalhistas que poderiam afetar a garantia.
  - **Certificado Digital e Geração de Contratos**: O processo utiliza a emissão de um certificado digital para o cliente através de um fornecedor externo, como a Valid, que é necessário para assinar o contrato. Ronaldo Dias destacou que a ferramenta atual de geração de contratos, o Webmerge, apresenta problemas como lentidão, custos elevados e limitações técnicas, sugerindo a busca por alternativas mais eficientes.
  - **Limitações do Sistema Minutador**: Ronaldo Dias explicou que o sistema Minutador, utilizado para ajustar contratos, é uma solução legada baseada em tecnologia Electron antiga, sem testes automatizados e com um código complexo. Guilherme Malinski e os participantes discutiram a necessidade de padronizar a solução com templates em HTML, alinhando o Home Equity às demais operações da Creditas e eliminando dependências de ferramentas como o Webmerge.
  - **Fluxo Operacional e Sistemas Envolvidos**: O fluxo inclui a interação entre o sistema MDO, o Contratitas (que integra com o bancarizador) e o Minutador. O bancarizador valida os dados e devolve o número da Cédula de Crédito Imobiliário (CCI), que é o equivalente imobiliário da CCB de auto.
  - **Integração com Assinatura Digital**: Atualmente, o envio para assinatura é manual. O grupo explorou a possibilidade de integrar a solução com a ClickSign e utilizar o certificado digital do cliente para assinar, o que simplificaria o processo e reduziria dependências, embora requisitos de segurança e implementação precisem ser estudados.
  - **Desafios do Registro e Desembolso**: Ronaldo Dias pontuou que o processo de registro em cartório é variável e pode ser demorado. Como diferencial competitivo, a Creditas realiza o desembolso parcial de até 75% do valor solicitado no momento do protocolo da alienação no cartório, visando mitigar a demora do processo cartorário.
  - **Gestão do Fluxo via Pipefy**: Após as etapas sistêmicas, o acompanhamento das atividades operacionais não cobertas pelos sistemas ocorre por meio do Pipefy, onde a equipe controla etapas como conferência de minuta e agendamento de assinaturas.
  - **Próximos Passos e Mapeamento de Requisitos**: Guilherme Malinski encerrou a reunião planejando reunir-se com os stakeholders Jéssica e Susana para mapear detalhadamente os requisitos operacionais. O objetivo é documentar as entradas de dados necessárias e estruturar um plano para automatizar o processo, reduzindo a dependência de processos manuais e sistemas legados.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SwPaoOQu5DyaU3cqrrXXDxIUOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
