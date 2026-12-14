---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-09-10
datetime_madrid: "2026-09-10 16:08"
datetime_brt: "2026-09-10 11:08"
source: gemini-meet-notes
drive_id: 1j7_wWxs0Yf06m7FekoWSgWSpzpCW0o3RkPX5mzmhEO4
drive_url: "https://docs.google.com/document/d/1j7_wWxs0Yf06m7FekoWSgWSpzpCW0o3RkPX5mzmhEO4/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Brun, Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Leonardo Sciola, Lucas Satiro, Lucas Souza, Marcela Esteves Brito, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Maria Moreira, Miriam Komatsu, Natasha Barros, Paula Carolina Silva, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Tatiana Nogueira, Thais Matos, Vitor Ribeiro, Walace Silva, Yasmin Alves]
absent: [Carolina Gancev, Chinnon Santos, Eduardo Maçan, Jovana Caetano, Leonardo Cruz, Lilian Celeguim, Max Barroso, Ronaldo Dias, Victor Barros Maciel, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-10_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-5mzmhEO4.md
raw_id: reu-2026-09-10-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Atualização de releases e testes via monitoramento contínuo

**Release IQ e Topup**
Subida de release IQ ocorreu sem casos anteriores. Testes de topup com CCB mãe seguem para cem por cento.

**Motivos de Pendência**
Itens sem suporte de edição geraram discussão sobre restrições técnicas. Equipe utilizara status de recusa temporariamente.

**Validação e Parâmetros**
Tokenização de telefone sera adotada futuramente. Alinhamento de parâmetros de lote ocorreu para topup.

## Detalhes

- **Atualização sobre a Release IQ e Equity Pós-Assinatura**: Renan Santos informou sobre a subida da release IQ ocorrida ontem, que trata do equity pós-assinatura de contrato. O fluxo implementado estabelece que, caso o cliente possua IT, a pessoa comercial deve entrar em contato para solicitar o documento ou boleto, confirmar os dados e enviar para formalização e validação antes da liberação. Renan Santos apontou que ainda não houve casos passados por esse fluxo e que a equipe continuará monitorando.
  - **Testes de Topup com e sem CCB Mãe**: Fernando Guimaraes De Andrade Ferreira Dos Santos questionou sobre o início dos testes com a CCB mãe. Tatiana Nogueira esclareceu que o topup com CCB mãe seria testado por Mauk hoje à tarde e, estando tudo correto, a expectativa é relatar para 100%. Sobre o topup sem CCB mãe, Tatiana Nogueira explicou que o time está finalizando um ajuste e, como não encontraram voluntário, combinaram com Esperanzine de ligar para 5% da base, desligando e validando após o primeiro caso, com a expectativa de ambos subirem hoje à tarde.
  - **Revisão dos Motivos de Pendência no Portal de Operações**: Erika Miwa Takahama compartilhou a tela para tirar dúvidas com Thaís Matos sobre os motivos de pendência adicionados ao portal de operações, apontando que itens como vistoria de veículo fora da política e alteração de e-mail ou nome de terceiro não possuem suporte de edição atual. Thaís Matos explicou que incluiu esses motivos porque a clientela frequentemente deseja alterar dados durante a validação por falta de acesso prévio ou em fluxos de validação de nome de terceiros.
  - **Restrições Técnicas na Edição de Dados Cadastrais no Backoffice**: Renan Santos detalhou o motivo técnico pelo qual a edição do bloco \*person\* no \*backoffice\* não reflete diretamente nas propostas antigas, pois cada alteração gera uma nova versão (como versão 1, versão 2 e versão 3) para garantir a segurança e evitar dessincronizações de dados entre produtos. Renan Santos acrescentou que alterações em dados sensíveis como renda exigem o reprocessamento da análise de crédito, enquanto o e-mail atua como credencial de login e autenticação, tornando sua alteração inviável no backoffice sem confirmação por biometria no aplicativo. Dalton Concencio e Renan Santos discutiram a distinção entre e-mail de cadastro e e-mail de usuário, avaliando a criação futura de um campo adicional específico para a ficha.
  - **Tratativa Provisória para Dados Inalteráveis na Nova Esteira**: Renan Santos sugeriu que, para os novos motivos que não geram refluxo interno na nova esteira (como e-mail incorreto ou veículo fora da política), a equipe utilize o status de recusa ou descarte temporariamente para monitorar o volume de métricas, até que as funcionalidades de edição sejam desenvolvidas. Thais Matos e Erika Miwa Takahama concordaram em ajustar a nomenclatura dos motivos para maior clareza operacional, mantendo os registros para fins de métrica.
  - **Encaminhamento de Tarefas para o Comercial e Tratativas de Fraude**: Thais Matos confirmou que todos os motivos de refluxo interno geram tarefas para o setor comercial, exemplificando o caso de tentativas de contato sem sucesso na formalização. Bruna Iosimura levantou a questão sobre os descartes por fraude (como cota manipulada ou veículo clonado), ao que Thais Matos respondeu que mantém esses casos no MDO para descarte manual, visto que ainda não entram automaticamente na \*blocklist\*. Bruna Iosimura explicou que o processo automático de \*blocklist\* ocorre via Trust com coletas diárias e processamento no \*Retol\*, ressaltando a necessidade de alinhar os critérios de restrição de CPF com a equipe de Trust.
  - **Definição de Terminologias para Descarte e Leads Descontinuados**: Bruna Iosimura destacou a importância de alinhar com o setor comercial a diferença terminológica entre leads descartados (sujeitos a bloqueio temporário de 60 a 80 dias ou restrição permanente) e leads descontinuados (aqueles que pararam de responder no WhatsApp e podem ser reativados no mesmo lead), prometendo enviar a definição alinhada no canal.
  - **Validação de Telefone e Tokenização na Nova Esteira**: Renato Filippelli questionou sobre a validação de telefones preenchidos na nova esteira. Renan Santos explicou que, embora o ATP permita tecnicamente a alteração de e-mail e telefone, a validação por telefone não está habilitada em produção para usuários vindos de \*lead forms\* ou aquisição por falta de dados (\*claims\*) gravados na conta. Bruna Iosimura sugeriu adotar a solução de tokenização de telefone utilizada na Acreditas, que dispensa fornecedores externos e automatiza regras no motor sem fricção para a clientela, o qual Renan Santos confirmou ser o objetivo futuro para ambas as validações.
  - **Parâmetros de Lote e Informações Anteriores para Topup e Vistoria**: Fernando Guimaraes De Andrade Ferreira Dos Santos perguntou sobre o envio do ID da \*lap\* do contrato anterior para a política de topup e a inclusão de perfis turbinados de vistoria. Tatiana Nogueira, Marcelo Rodrigues (Marcelinho) e Renan Santos debateram a complexidade, indicando que Edu estava verificando a busca dessa informação e que o ID da \*lap\* pode ser enviado como parâmetro ou mapeado como input na análise de crédito. Fernando Guimaraes De Andrade Ferreira Dos Santos confirmou que conversará com Zagueta para alinhar o envio dos parâmetros necessários, enquanto Bruna Iosimura lembrou que outras pautas de políticas serão tratadas em reunião na próxima semana.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9B6yFuvRhcdDknfscK7mDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
