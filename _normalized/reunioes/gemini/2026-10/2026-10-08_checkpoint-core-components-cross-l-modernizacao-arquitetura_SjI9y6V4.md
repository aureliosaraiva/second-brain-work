---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-10-08
datetime_madrid: "2026-10-08 16:13"
datetime_brt: "2026-10-08 11:13"
source: gemini-meet-notes
drive_id: 12kD2Mgj6wZc7UrXnb235kiFst2-1PCV59-eSjI9y6V4
drive_url: null
owner: null
language: null
guests: [Adrielly Pacheco, Ana Brun, Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Daniely Luz Santos, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Jovana Caetano, Leonardo Sciola, Lilian Celeguim, Lucas Satiro, Marcela Esteves Brito, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Maria Moreira, Max Barroso, Paula Carolina Silva, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Walace Silva]
absent: [Carolina Gancev, Chinnon Santos, Eduardo Costa, Eduardo Maçan, Gabriela Marques, Guilherme Dekker, Guilherme Mello Santos, Julia Chiba, Leonardo Cruz, Lucas Souza, Miriam Komatsu, Natasha Barros, Raul Sobota, Renato Filippelli, Thais Matos, Vinicius Gomes Felipe, Yasmin Alves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-08_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-SjI9y6V4.md
raw_id: reu-2026-10-08-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Reunião de alinhamento cobrindo integrações de botões e atualizações operacionais e decisões de arquitetura e migração.

**Integração do Botão WhatsApp**
Botão do WhatsApp integrado em todas as telas de experiência para estimular inteligência artificial. Topups liberados de forma controlada para evitar perdas.

**Aprovações Manuais e IQ Externo**
Decisão tomada para pautar falhas em aprovações manuais em discussão separada. Trava de elegibilidade de IQ mantida desligada na primeira habilitação.

**Carteira Comercial e Migração**
Carteira comercial em testes finais de integração. Roadmap apresentado para equalizar as esteiras até outubro com foco na migração total.

## Detalhes

- **Integração do Botão do WhatsApp e Status da Implementação de Topup**: Tatiana Nogueira relatou que um botão do WhatsApp foi integrado em todas as telas de experiência na segunda-feira para estimular o uso do agente de inteligência artificial, o qual transfere diretamente para um consultor caso o atendimento automatizado não consiga responder. Adicionalmente, os topups foram liberados de forma controlada, com 100% habilitados para casos com CCB mãe e 1% sem CCB mãe para evitar perdas de originação, cabendo a Fernando verificar se a subida na lista de clientes ocorreu corretamente.
  - **Ajuste na Janela de Histórico de Documentoscopia para Topups**: Tatiana Nogueira e Bruna Iosimura discutiram um erro recorrente nas consultas de documentoscopia de topup, causado pelo fato de o histórico no sistema estar restrito a 30 dias, enquanto o ciclo médio de topup varia de seis meses a um ano. Tatiana Nogueira concordou em solucionar o problema alterando uma flag no sistema para estender a consulta do histórico para até 375 dias ou mais, evitando falhas na obtenção do resultado da lapa anterior.
  - **Atualizações no Fluxo Operacional de DUT, Renda e Análise de Greyzone**: Tatiana Nogueira apresentou atualizações operacionais informando que as atualizações de DUT já estão em execução por meio de tarefas no portal de operações comerciais, e o envio de comprovação de renda foi disponibilizado para eliminar solicitações manuais via Slack. O item pendente restante é o tratamento de análise de Greyzone para Topup e Pilon, cujo desenvolvimento foi iniciado pela equipe, devendo Tatiana Nogueira confirmar uma data com o time na semana seguinte para viabilizar a escalabilidade dos topups na nova arquitetura.
  - **Aprovações Manuais de Documentoscopia e Lacuna de Integração com o Legado**: Felipe Lopes Cuore e Bruna Iosimura levantaram o problema de que 20% a 30% dos casos de documentoscopia aprovados manualmente por analistas (via Fichilon ou formalização) falham na nova arquitetura devido à restrição da política a validações automatizadas anteriores. Bruna Iosimura explicou que as aprovações manuais ficam registradas em sistemas legados como MDO ou Serasa, e não na estrutura Trust. Diante do impacto na conversão, Tatiana Nogueira decidiu pautar o tema em uma discussão separada para desenhar uma solução técnica adequada.
  - **Implementação do IQ Externo e Decisão sobre a Trava no Funil**: Tatiana Nogueira anunciou que a entrega do IQ externo, refeita para mitigar desistências de clientes pós-assinatura devido ao valor líquido recebido, tem previsão de subida entre hoje e amanhã. Paula Carolina Silva e Felipe Bergamin pontuaram que os consultores precisarão calcular manualmente os descontos de boletos, uma vez que a tela de resumo exibe apenas o valor bruto. Além disso, Tatiana Nogueira decidiu manter a trava de elegibilidade de IQ desligada nesta primeira habilitação para os clientes que não o declararam, encaminhando-os provisoriamente para a esteira antiga para testar o volume reduzido com segurança.
  - **Entrega da Carteira Comercial e Fluxos de Refluxo para Pendências Documentais**: Tatiana Nogueira informou que a funcionalidade da carteira comercial, contemplando o transbordo do agente para o consultor, está em fase final de testes de integração e deve ser disponibilizada no início da semana seguinte. Paula Carolina Silva questionou como os retornos de pendências (como formatos incorretos de renda ou residência) podem retornar à equipe comercial em vez de ficarem retidos no autoatendimento de risco. Tatiana Nogueira reconheceu que fluxos de biometria e documentoscopia ainda carecem de refluxo automatizado e planeja incorporar esses casos à carteira comercial após o lançamento para mitigar a baixa taxa de conversão na aprovação de renda, atualmente em torno de 40%.
  - **Prevenção de Riscos de Duplicidade de Esteiras e Estratégia de Migração**: Tatiana Nogueira abordou um incidente em que um cliente quase obteve o desembolso simultâneo na esteira antiga e na nova devido a uma falha na geração de fichas via MDO. Embora uma trava de criação tenha sido implementada para pausar leads na esteira antiga antes da geração da ficha, o caso específico contornou o mecanismo. Sobre os clientes de segunda garantia, Tatiana Nogueira esclareceu que eles são direcionados automaticamente para a esteira antiga para evitar conflitos de duplicidade até que a arquitetura legada seja desativada, reforçando a meta de migrar todos os perfis para a nova arquitetura até o final do ano.
  - **Roteiro de Equalização de Arquiteturas, Funcionalidades Pendentes e Regras de Comunicação**: Tatiana Nogueira apresentou o roadmap para equalizar as esteiras até outubro, priorizando o tratamento de Greyzone, a jornada do garantidor, leads de repetição, migração de PQ, edição de dados, gestão de fluxo de distrato/descarte e recursos do portal de operações de crédito e comercial. Tatiana Nogueira solicitou que as equipes de comercial e formalização revisem a lista de funcionalidades para garantir que nenhuma demanda diária tenha sido omitida. Adicionalmente, Felipe Bergamin questionou sobre as réguas transacionais e relacionais, levando Tatiana Nogueira a esclarecer que, enquanto as transacionais utilizam o Customer.IO, a frente de regras relacionais está sob a responsabilidade da equipe de CRM liderada por Aline para garantir a entrega antes do desligamento da arquitetura antiga.
  - **Alinhamento de Entregas de Dados e Encerramento da Reunião**: Tatiana Nogueira orientou os participantes a cobrarem diretamente o colaborador EV, pertencente à equipe de dados, para a obtenção dos dados necessários à gestão das carteiras comercial e de formalização. Após os alinhamentos finais, os participantes concluíram a reunião com cumprimentos mútuos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QqtlCnIooYcClQFIn7GEDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
