---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-07-30
datetime_madrid: "2026-07-30 16:03"
datetime_brt: "2026-07-30 11:03"
source: gemini-meet-notes
drive_id: 1Jm0r6dkftPjm59MUE6PnAHgk_dNzmG3q7stHo64xfGY
drive_url: "https://docs.google.com/document/d/1Jm0r6dkftPjm59MUE6PnAHgk_dNzmG3q7stHo64xfGY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Bruna Iosimura, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Dekker, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Ivan Domingos Francisco, Jovana Caetano, Leonardo Sciola, Lucas Satiro, Lucas Souza, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Yasmin Alves]
absent: [Aurelio Saraiva, Chinnon Santos, Gabriela Marques, Leonardo Cruz, Maria Moreira, Max Barroso, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-30_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-Ho64xfGY.md
raw_id: reu-2026-07-30-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

A reunião abordou o refinanciamento de veículos externos, desafios operacionais e a necessidade de melhor segmentação de dados.

**Refinanciamento de Veículos Externos**
A proposta inicial visa reduzir processos manuais em refinanciamentos externos. A equipe identificou que a validação documental precisa de maior estruturação para evitar atritos operacionais.

**Desafios de Segmentação e Dados**
Leads recorrentes estão sendo classificados incorretamente devido à falta de integração com dados históricos. Decidiu-se que a equipe técnica avaliará a inclusão de classificações de perfil na aplicação.

**Regras de CCB e Automação**
Definiu-se que ajustes na política garantirão a automação correta para casos de CCB mãe. O alinhamento técnico assegura que a regra de gravame seja ignorada conforme o fluxo.

## Detalhes

- **Contextualização e Proposta da Jornada para IQ Externo**: Tatiana Nogueira introduz o tema de refinanciamento para perfis de "IQ externo" (veículo financiado em outra instituição), que atualmente não são elegíveis para a nova arquitetura e caem em processos manuais. Erika Miwa Takahama apresenta uma versão inicial (V0) onde o sistema identifica o lead, e uma tarefa de "decisões assistidas" é gerada para que o time comercial solicite os documentos necessários, como boleto ou extrato, antes da assinatura do contrato.
  - **Desafios Operacionais da V0 de IQ**: Erika Miwa Takahama explica que a formalização utiliza o CETIP e o Crivo para validação manual dos dados do boleto, verificando CNPJ, beneficiário e valores. Felipe Lopes Cuore levanta preocupações sobre fricção, apontando que o prazo de corte da BSP (13:30) e o tempo de resposta do cliente para envio de documentos podem tornar o boleto inválido, exigindo reenvio e impactando a experiência do cliente.
  - **Automatização e Políticas de Contrato**: A discussão aborda a possibilidade de permitir a assinatura do contrato antes da validação do boleto, com a política de contrato gerando um status de "Greyzone" em vez de recusa automática. Felipe Lopes Cuore e Tatiana Nogueira debatem se a política poderia tomar decisões automáticas para evitar a criação de tarefas manuais de formalização, concluindo que, embora a política possa ajudar, a análise do boleto ainda requer intervenção.
  - **Requisitos Técnicos para Processamento de Dados**: Renato Filippelli ressalta que, para a BSP processar a quitação, os metadados precisam estar materializados na aplicação (LAP), não bastando apenas anexar o arquivo. Tatiana Nogueira, Fernando Guimaraes De Andrade Ferreira Dos Santos e Renato Filippelli discutem a necessidade de estruturar esses dados e verificar se a política pode alimentar esses campos automaticamente para evitar a necessidade de novos drivers ou cadastros manuais.
  - **Definição da Segmentação e Próximos Passos**: Bruna Iosimura sugere criar uma nova segmentação de perfil em vez de desenvolver múltiplas políticas, garantindo a consistência da lógica. Tatiana Nogueira define os próximos passos: o grupo composto por Fernando, Bruna e Eduardo avaliará a automação via política, enquanto a equipe de produto refinará o esforço para criar um componente de envio de documentos pelo próprio cliente.
  - **Desafios com Leads Quitados e Histórico de Repetição**: Renan Santos expõe um problema onde leads que já quitaram empréstimos anteriormente, incluindo casos com retomada de veículo, estão entrando incorretamente na nova esteira como novos leads ("first loan"), em vez de serem identificados como repetição ou cross-sell. Bruna Iosimura aponta que informações sobre retomada de veículos residem no MDS (serviço de dados da Creditas), mas não são comunicadas à política de crédito.
  - **Limitações de Dados Históricos para Análise de Crédito**: Fernando Guimaraes De Andrade Ferreira Dos Santos e Renan Santos discutem a dificuldade de acesso a dados históricos de empréstimos (via driver "Loan"), que atualmente são filtrados apenas para o produto "AutoC". Eduardo Costa e Renan Santos debatem a viabilidade de incluir classificações de perfil (crossell/recorrência) diretamente na "low application" (LAP) para facilitar a consulta pela política.
  - **Soluções para Identificação de Recorrência**: Renan Santos e Fernando Guimaraes De Andrade Ferreira Dos Santos analisam o esforço de curto e médio prazo para disponibilizar variáveis que permitam à política identificar leads que necessitam de descarte ou direcionamento para a esteira antiga, visto que não há uma mesa de crédito na esteira nova. Eduardo Costa menciona que uma atualização no driver ocorrerá para disponibilizar os dados necessários para a aprovação automática de top-ups.
  - **Alinhamento sobre Regras de CCB e Aprovação**: Felipe Lopes Cuore e Fernando Guimaraes De Andrade Ferreira Dos Santos alinham o funcionamento da regra de CCB (Cédula de Crédito Bancário), confirmando que, se a classificação for "CCB mãe", a regra de gravame é ignorada, pois a BSP não baixará o gravame. A equipe concorda em realizar ajustes na política para garantir a automação conforme discutido.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=0Kb78XaA1bBiso_AkoX0DxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
