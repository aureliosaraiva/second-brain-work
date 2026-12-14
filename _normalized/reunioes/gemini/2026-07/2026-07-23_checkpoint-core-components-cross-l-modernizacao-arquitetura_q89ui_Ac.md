---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-07-23
datetime_madrid: "2026-07-23 15:45"
datetime_brt: "2026-07-23 10:45"
source: gemini-meet-notes
drive_id: 1_VUN3SoWkR9gvc1I22F9enr1kX5s3hEfRCYq89ui_Ac
drive_url: "https://docs.google.com/document/d/1_VUN3SoWkR9gvc1I22F9enr1kX5s3hEfRCYq89ui_Ac/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, André Paz, Aurelio Saraiva, Bruna Iosimura, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Henrique Luiz Sousa, Ivan Domingos Francisco, Jovana Caetano, Lucas Satiro, Lucas Souza, Maria Moreira, Marina Prevot, Max Barroso, Miriam Komatsu, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Yasmin Alves]
absent: [Chinnon Santos, Guilherme Dekker, Gustavo De Paschoa Nolasco De Castro, Leonardo Cruz, Leonardo Sciola, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-23_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-q89ui_Ac.md
raw_id: reu-2026-07-23-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

A reunião abordou transições administrativas, priorização de funcionalidades técnicas e o ajuste estratégico das metas trimestrais.

**Transição e ajustes técnicos**
Responsabilidades de ferramentas foram delegadas e as tabelas de dados serão mantidas para garantir continuidade operacional. O foco mudou para validar leads manualmente através do Portal de Operações.

**Priorização de demandas técnicas**
A alteração de motivos de restrição foi priorizada nesta sprint em detrimento de outros chamados. Dois fluxos de garantia serão mantidos para acomodar requisitos distintos de arquitetura.

**Escalonamento e metas estratégicas**
A estratégia foca em escalonamento para atingir 30 por cento de contratos assinados. Decidiu-se reduzir a elegibilidade da nova arquitetura para 18 por cento para garantir estabilidade operacional.

## Detalhes

- **Transferência de responsabilidades administrativas**: Marina Prevot comunicou que esta é sua última semana e que a responsabilidade pela "configuração ferramental segment braze" será transferida para Vini Gomes. A definição do novo responsável pelo Mixpanel será feita posteriormente, com a intenção de manter a atividade sob o time de Analytics, liderado por Mateus, e Marina se comprometeu a deixar uma base de conhecimento documentada para o time.
  - **Atualizações nas tabelas de dados "Top"**: Marina Prevot questionou se as tabelas de "Top" consumidas pelo CRM seriam atualizadas ou substituídas durante o processo de migração. Francisco Tega confirmou que as tabelas continuarão sendo atualizadas automaticamente, mantendo os mesmos nomes para garantir a continuidade dos processos sem interrupções.
  - **Estrutura do "Top" e Portal de Operações**: Tatiana Nogueira informou que o "Top" com CCB mãe ainda não foi implementado devido a pendências de ajustes. Para lidar com os casos de "greyzone" na política de contrato, a equipe está desenvolvendo uma funcionalidade no Portal de Operações que permitirá ao time de formalização analisar e decidir sobre os leads, contornando a necessidade de aprovação automática de Rômulo neste momento inicial.
  - **Aprovação da política de decisão automática**: Bruna Iosimura esclareceu que a aprovação da decisão automática para "Top" está pendente e será discutida com a diretoria na próxima semana. Como estratégia temporária para a próxima sprint, Tatiana Nogueira definiu com Fernando Guimaraes De Andrade Ferreira Dos Santos que o desenvolvimento focará na validação por parte do time de formalização, servindo como uma verificação dupla para identificar casos que podem ser automatizados futuramente.
  - **Fluxos de garantia e arquitetura**: Felipe Lopes Cuore explicou que, devido a regras distintas, será necessário manter dois fluxos de garantia: um para clientes com CCB mãe e outro para o modelo antigo de "Top", sendo que o fluxo sem CCB mãe requer ajustes no gravame. Eduardo Costa sugeriu realizar um levantamento sobre o percentual de clientes da base de "autoequity" que realizam "Top" ao longo do tempo para avaliar a viabilidade de uma transição completa para a nova arquitetura no futuro.
  - **Priorização de chamados de restrição**: Houve uma discussão técnica sobre a priorização de chamados, especificamente entre a alteração dos motivos de restrição ("Enfocar") e outras demandas como monitoramento e desligamento automático. Ficou decidido que a alteração da "Enfocar" será priorizada na sprint atual por ser uma melhoria mais simples, enquanto os outros chamados serão realinhados com o time de motores posteriormente.
  - **Mudança de estratégia e meta trimestral**: Tatiana Nogueira apresentou a mudança de foco da estratégia, que passa da fase de testes da nova arquitetura para o escalonamento, visando atingir 30% de contratos assinados neste trimestre. A abordagem consistirá em migrar casos de "fall-off" para a esteira atual, mantendo o atendimento humano para casos complexos, e priorizando soluções automatizadas sempre que o esforço de desenvolvimento for viável e comparável ao manual.
  - **Iniciativas para a meta de julho**: O objetivo para o mês de julho é atingir 5% de conversão através de iniciativas como a resolução de "greyzones", edição de endereços, validação de renda mínima e instável, além da integração da API B2B com Serasa. Para agosto, a meta é chegar a 15%, integrando novos perfis, a jornada do garantidor e a simplificação dos agentes de inteligência artificial.
  - **Ajuste de parâmetros da nova arquitetura**: Lucas Satiro, Tatiana Nogueira e Ronaldo Dias discutiram a inclusão de renda instável e B2B (via Serasa) na nova arquitetura, buscando equilibrar o volume sem impactar negativamente a originação. Foi definido reduzir a elegibilidade para a nova arquitetura de 35% para 18% dos leads elegíveis totais, garantindo a estabilidade da originação, e destinar 10% do fluxo de B2B para o teste inicial.
  - **Implementação técnica das configurações**: Ficou acordado que as equipes de desenvolvimento ajustariam prontamente as flags no Flagsmith para 18% de elegibilidade geral e 10% para B2B via Serasa logo após a reunião, para evitar a perda de volume de captação.
  - **Validação de renda mínima e encerramento técnico**: Tatiana Nogueira, Henrique Luiz Sousa e Ronaldo Dias discutiram o status da implementação da renda mínima. Devido à natureza técnica da discussão restante, Tatiana Nogueira decidiu encerrar a reunião geral e mover o grupo de desenvolvimento para uma sala separada para finalizar a decisão sobre o tema.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=3xJc9nyqBL_jL8osoQw7DxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
