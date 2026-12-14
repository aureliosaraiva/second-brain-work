---
title: Novo AE - crédito e risco
date: 2026-08-04
datetime_madrid: "2026-08-04 21:01"
datetime_brt: "2026-08-04 16:01"
source: gemini-meet-notes
drive_id: 1djkb4zOFu8Dt1q3F3xnUPF3LK1MFz70h0IfOJZvOxIc
drive_url: "https://docs.google.com/document/d/1djkb4zOFu8Dt1q3F3xnUPF3LK1MFz70h0IfOJZvOxIc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Danilo Anastacio Da Silva, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Filipe Zonatto Gusson, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Raquel Freitas, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vinicius Rodrigues, Vitor Ribeiro]
absent: [Guilherme Malinski, Gustavo Bertolino, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Rafaela Grochewski]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-04_novo-ae-credito-e-risco/gemini-OJZvOxIc.md
raw_id: reu-2026-08-04-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Reunião focada na coordenação técnica, priorização de funcionalidades do sprint e mitigação de falhas em dados.

**Alinhamento técnico e sprints**
Coordenação de CRO e dados foi estabelecida junto à priorização das demandas de renda mínima e topup. A funcionalidade de renda mínima foi publicada para validação.

**Soluções para dados externos**
Instabilidades no serviço de dados exigiram estratégias de contingência e otimização de consultas. Decidiu-se implementar uma trava de leads para evitar propostas duplicadas entre arquiteturas.

**Estratégia de longo prazo**
A internalização dos dados de vistoria foi identificada como solução definitiva para eliminar dependências e custos. Discussões sobre renovação de contrato com fornecedores seguem em andamento.

## Detalhes

- **Coordenação de CRO e dados**: Gustavo De Paschoa Nolasco De Castro e Francisco Tega (Tega) alinharam a coordenação sobre o CRO, incluindo a verificação de dados de clientes que não finalizaram a oferta e a garantia de que as informações estão sendo gravadas corretamente na tabela de dados e no "lake".
  - **Sincronização da Esteira Nova e Esteira Antiga**: Francisco Tega (Tega) e Marcelo Rodrigues (Marcelinho) discutiram os ajustes necessários para equalizar a Esteira Nova e a Esteira Antiga, visando evitar falhas críticas e garantir que as alterações de política não resultem em dados incorretos.
  - **Correção de falha na política de crédito**: Marcelo Rodrigues (Marcelinho) e Francisco Tega (Tega) trataram de um caso levantado por Júlia, onde uma política de crédito aprovou incorretamente uma proposta. O problema foi identificado como uma questão na base (Bassen), que já foi corrigida na Esteira Nova.
  - **Planejamento de Sprint - Renda Mínima**: Fernando Guimaraes De Andrade Ferreira Dos Santos iniciou a discussão sobre a nova sprint, pontuando que a demanda de renda mínima é prioritária e que eles precisam esclarecer dúvidas com Renan Santos para prosseguir.
  - **Planejamento de Sprint - Isenção de Vistoria**: Fernando Guimaraes De Andrade Ferreira Dos Santos planeja iniciar o card referente à isenção de vistoria para o perfil Turbo (demanda do Dalton) nesta semana, provavelmente entre quarta e quinta-feira.
  - **Definição de regras para IQ Externo**: Felipe Lopes Cuore mencionou que as regras para IQ externo ainda não estão definidas. A equipe tem uma reunião com o time de risco na quinta-feira para tratar do assunto e, embora provavelmente não entre nesta sprint, será necessário abrir um chamado para formalização e aprovação.
  - **Priorização do projeto TopUp**: O projeto TopUp está priorizado na sprint atual, mas o time identificou a ausência de cards essenciais relacionados às regras de aditivo versus equitativo e à leitura da CCB mãe.
  - **Alinhamento sobre Aditivo e Equitativo**: Rodrigo Silva De Carvalho e Gustavo De Paschoa Nolasco De Castro discutiram a necessidade de formalizar a estratégia de negócio para diferenciar aditivo de equitativo, uma vez que a discussão anterior foi apenas superficial.
  - **Atualização do driver para leitura da CCB mãe**: Felipe Lopes Cuore esclareceu que é necessária a leitura da CCB mãe para o TopUp. Eduardo Costa confirmou que a TransUnion finalizou a entrega necessária e que resta apenas a atualização do driver do lado da empresa, o que pode ser feito rapidamente.
  - **Workflow de comunicação com TransUnion**: Eduardo Costa e Gustavo De Paschoa Nolasco De Castro alinharam que, para futuras atualizações de drivers, a equipe deve centralizar a solicitação e garantir que todos os envolvidos (engenharia, motores, etc.) sejam copiados na comunicação para manter a visibilidade do processo.
  - **Instabilidade do serviço Car Big Data**: Ronaldo Dias relatou problemas de performance com o Car Big Data, que afetaram a taxa de aprovação de isenção de vistoria. A equipe está adotando estratégias de tempo de espera e retentativas mais robustas para minimizar o impacto no funil.
  - **Estratégias de contingência para vistoria**: A equipe discutiu a dependência do fornecedor Car Big Data. André Sanches Baliulevicius e Raquel Freitas exploraram a busca por alternativas de mercado para contingência, embora reconheçam que internalizar os dados seria uma solução mais segura e estável.
  - **Otimização da consulta de dados**: Flávio Costa Schechter sugeriu explorar o uso da API bruta (2 segundos) ou da "base full" do fornecedor em vez da API completa, para verificar se isso atende aos casos de uso e reduz a latência no funil de conversão.
  - **Proposta de solução manual via Backoffice**: Felipe Lopes Cuore propôs que, em caso de falha da API, seja criada uma tarefa de backoffice para busca manual dos dados, evitando assim que o cliente precise realizar a vistoria e gerando menos fricção na jornada.
  - **Internalização estratégica de dados**: Gustavo De Paschoa Nolasco De Castro e Ronaldo Dias discutiram que internalizar os dados de vistoria permitiria rodar os processos no início do funil sem custo adicional, o que eliminaria grande parte dos problemas atuais de reprocessamento e tempo de espera.
  - **Renovação de contrato com Car Big Data**: Flávio Costa Schechter informou que a renovação do contrato com a Car Big Data ainda está em discussão, com previsão de conclusão possivelmente entre agosto e setembro, dependendo da evolução de novos produtos do fornecedor.
  - **Resolução de duplicação de leads**: Renan Santos e Felipe Lopes Cuore confirmaram que foi implementada uma trava na entrada de leads (actives) que impede a criação de propostas duplicadas entre a Esteira Antiga e a Esteira Nova, resolvendo o problema onde clientes seguiam em duas arquiteturas simultaneamente.
  - **Dívida técnica e segmentação de perfis**: Renan Santos destacou que a segmentação de perfis, especialmente para repetição, permanece como um ponto de dívida técnica que precisará ser revisto à medida que a nova arquitetura evolui.
  - **Disponibilidade da feature de Renda Mínima**: Ronaldo Dias e Fernando Guimaraes De Andrade Ferreira Dos Santos confirmaram que a funcionalidade de Renda Mínima está publicada e disponível. O time aguarda a entrada dos valores para validar a operação com o time de crédito.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Jb8ukRmSVbLv57EUzc0oDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
