---
title: Novo AE - crédito e risco
date: 2026-08-18
datetime_madrid: "2026-08-18 21:01"
datetime_brt: "2026-08-18 16:01"
source: gemini-meet-notes
drive_id: 12WFdgrUsRl6t-LiYdn0k4nt6U5xmI0AxZYGFXLKNQ_8
drive_url: "https://docs.google.com/document/d/12WFdgrUsRl6t-LiYdn0k4nt6U5xmI0AxZYGFXLKNQ_8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Dalton Concencio, Eduardo Costa, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Raquel Freitas, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vitor Ribeiro]
absent: [Eduardo Maçan, Gustavo Bertolino, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Silvio Luiz Gualberto Junior, Vinicius Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-18_novo-ae-credito-e-risco/gemini-FXLKNQ_8.md
raw_id: reu-2026-08-18-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

O encontro abordou a normalização de incidentes técnicos e definiu prioridades para atualizações de fluxo e roteamento.

**Resolução e ajustes operacionais**
Incidentes de produção foram mitigados e o fluxo normalizado. O grupo identificou a necessidade crítica de atualizações no driver da B3 para viabilizar processos.

**Validação e roteamento técnico**
A equipe implementou lógica de similaridade em endereços para reduzir fricção. Decidiu-se adaptar o código de pré-qualificação para garantir roteamento correto para a esteira nova.

**Priorização de desenvolvimentos futuros**
Definiu-se a prioridade das sprints focando na isenção de vistoria e output de débitos. A integração com Certa será calibrada através de zona cinzenta.

## Detalhes

- **Resolução de Incidente na Produção e Atualização B3**: Felipe Lopes Cuore relatou que uma atualização recente na produção causou uma paralisação no processamento de filas, identificando o problema ao analisar o BOP e o comportamento do "graveme" na fila. Fernando Guimaraes De Andrade Ferreira Dos Santos confirmou a aplicação de uma correção e a normalização do fluxo. Adicionalmente, foi mencionado que a atualização do driver da B3 para a Razão Social está em desenvolvimento e é necessária para avançar com os processos.
  - **Aprovação Automática de TOP UP e Dependências Técnicas**: Fernando Guimaraes De Andrade Ferreira Dos Santos informou que as regras de fraude e formalização para a política de contrato foram atualizadas, mas a aprovação automática de TOP UP permanece pendente devido à necessidade do driver da B3. Eduardo Costa pontuou que o time ainda precisa finalizar o estudo sobre quais informações são essenciais para a política, o que não será concluído nos próximos dias. Bruna Iosimura esclareceu que, atualmente, a aprovação ocorre de forma manual, exigindo que a formalização realize etapas adicionais de validação.
  - **Validações de Endereço e Documentos para TOP UP**: Bruna Iosimura detalhou a lógica de validação de endereço: se a similaridade for inferior a 70%, o sistema acionará o fluxo de "flex residência" em vez de solicitar imediatamente o comprovante, visando reduzir a fricção com a pessoa cliente. A expectativa é que o volume de solicitações de comprovante de endereço seja muito baixo, afetando poucos clientes.
  - **Cronograma de Disponibilização da Solução**: Eduardo Costa estimou que a solução para a atualização do driver da "low application" e os campos necessários para a política de contrato deve estar disponível por volta da metade ou final da semana seguinte.
  - **Fluxo de TOP UP entre Esteira Antiga e Nova**: Felipe Lopes Cuore manifestou preocupação sobre o comportamento dos casos de TOP UP que seguem pela esteira antiga, pois a falta da política específica pode levar à liquidação indevida e reestruturação contratual (geração de CCB mãe/filhote). Fernando Guimaraes De Andrade Ferreira Dos Santos explicou que a política é a mesma para ambas as esteiras, mas a aprovação automática está restrita à esteira nova.
  - **Priorização de Demandas de Desenvolvimento**: Fernando Guimaraes De Andrade Ferreira Dos Santos estabeleceu a ordem de prioridade para a sprint: primeiramente, a atualização da isenção de vistoria (perfis) e, em segundo lugar, a demanda referente ao output de débitos na política de contrato.
  - **Automatização e Registro de Débitos**: Renan Santos esclareceu que a nova funcionalidade permitirá registrar débitos automaticamente na ficha da proposta mesmo quando houver outras pendências, superando a limitação atual onde o sistema apenas automatizava casos em que débitos eram a única pendência. A equipe planeja disponibilizar a lista de débitos na interface de análise, mas, por ora, a visualização permanecerá restrita à tarefa de formalização para garantir o controle adequado de permissões e edição.
  - **Validação de Documentos com a Certa**: Bruna Iosimura informou que a integração para validação de documentos via "Certa" está avançando. Inicialmente, todos os documentos serão classificados como "gray zone" para permitir a calibração das regras e a análise de assertividade antes de uma implementação plena.
  - **Orquestração da Política de Validação de Documentos**: Houve um debate sobre a centralização da política de isenção e validação de documentos. Bruna Iosimura defendeu a centralização para manter o histórico completo das decisões em um único local. Renan Santos alertou sobre a necessidade de cuidado na orquestração para garantir que a política identifique claramente se está executando uma verificação de isenção ou uma validação de documento, evitando decisões conflitantes.
  - **Tratamento de Renda Zerada na Política de Isenção**: A equipe discutiu casos em que o fornecedor retorna renda presumida como zero. Renan Santos e Fernando Guimaraes De Andrade Ferreira Dos Santos concordaram que o sistema não deve tratar isso como um erro técnico, mas sim rejeitar a isenção e solicitar a comprovação de renda. Fernando Guimaraes De Andrade Ferreira Dos Santos afirmou que alinhará com os responsáveis pelo fornecedor para verificar se o retorno zerado está correto.
  - **Estratégia de Roteamento para Clientes com Arranjo**: Rodrigo Silva De Carvalho levantou a questão sobre como identificar, durante a Pre-Qualificação (PQ), se o cliente pertence ao novo arranjo (CCB mãe/filhote) para decidir se a proposta deve seguir pela esteira nova ou ser reestruturada pela esteira antiga. O time discutiu a viabilidade de consultar o driver do RDA (Reestruturação de Dívida) para obter essa informação no momento da PQ .
  - **Impacto dos Canais de Entrada no Roteamento TOP UP**: Renan Santos ressaltou a complexidade de rotear leads de TOP UP, dado que diferentes canais de entrada (App, B2B, parceiros) impactam o fluxo. Foi concluído que o código da PQ precisa ser adaptado para garantir que casos de TOP UP sejam direcionados obrigatoriamente para a esteira nova quando elegíveis, independentemente de flags de percentual, e o grupo concordou em levar essa discussão técnica para um alinhamento posterior com Tatiana Nogueira.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ZPXaPT7H32KOFUPddxQfDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
