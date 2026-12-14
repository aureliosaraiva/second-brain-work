---
title: Novo AE <> Dados & CRM
date: 2026-09-03
datetime_madrid: "2026-09-03 20:27"
datetime_brt: "2026-09-03 15:27"
source: gemini-meet-notes
drive_id: 1dRrCqLUYs7U_j5ag1ZlSRlrQn7zINUP7uaEeUi8wGWI
drive_url: "https://docs.google.com/document/d/1dRrCqLUYs7U_j5ag1ZlSRlrQn7zINUP7uaEeUi8wGWI/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Alexandre Keller Albalustro, Aurelio Saraiva, Beatriz Sanches Da Silva, Elisama Santana Freitas, Leticia De Alencar, Lucas Satiro, Max Barroso, Paula Carolina Silva, Renan Santos, Rodrigo Silva De Carvalho, Tatiana Nogueira, Victor Valar, Weverton De Souza Cruz, Yasmin Alves]
absent: [Ana Peres, Carolina Gancev, Damares Gois, Daniely Luz Santos, Fabricio D'Morison Da Silva Marinho, Felipe Garcia De Oliveira, Guilherme Dekker, Leonardo Sciola, Matheus Andrade, Raul Sobota, Ronaldo Dias, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-03_novo-ae-dados-crm/gemini-eUi8wGWI.md
raw_id: reu-2026-09-03-novo-ae-dados-crm
---

# Novo AE <> Dados & CRM

## Resumo

Reunião definiu classificações de dados sensíveis e abordou o progresso das tabelas canônicas e requisitos operacionais.

**Classificação de Dados PII**
A equipe alinhou os campos conforme a Lei Geral de Proteção de Dados. Decidiu-se classificar os motivos de crédito e descarte, além do valor solicitado, como informações sensíveis.

**Status Tabelas Canônicas**
O desenvolvimento das tabelas canônicas segue em andamento, apesar da formalização contratual pendente. A estrutura do banco foi otimizada para evitar a criação excessiva de linhas.

**Requisitos da Esteira**
Discutiu-se a necessidade de maior visibilidade sobre canais de atendimento específicos do produto Auto. O foco recaiu sobre a metrificação precisa do tempo e custo de atendimento.

## Detalhes

- **Início da Reunião e Definição de Pauta**: Weverton De Souza Cruz iniciou a gravação da reunião para garantir que pudessem consultar as informações posteriormente. Lucas Satiro e Weverton De Souza Cruz conversaram, e foi estabelecido que Tatiana Nogueira acompanharia a reunião sem apresentar uma pauta específica.
  - **Definição de Dados Sensíveis (PII)**: Weverton De Souza Cruz apresentou uma tabela para classificar campos como Informações de Identificação Pessoal (PII), buscando alinhar as definições com regulamentações semelhantes à Lei Geral de Proteção de Dados (LGPD).
  - **Classificação de Dados de Oferta e Ativos**: Ao analisar os campos, Weverton De Souza Cruz e Lucas Satiro discutiram o "Asset ID" e o "Select Offer". O "Asset ID" foi identificado como um identificador interno, enquanto o "Select Offer" foi classificado como não sensível, pois representa uma seleção potencial do cliente e não uma escolha confirmada.
  - **Sensibilidade dos Motivos de Crédito e Descarte**: Weverton De Souza Cruz e Lucas Satiro concordaram em classificar os campos "Purpose" (motivo pelo qual o cliente busca crédito) e "Discard Reason" (motivo de descarte da proposta) como dados sensíveis, pois esses campos podem revelar situações pessoais do cliente.
  - **Classificação de Demais Campos**: Outros campos foram revisados: "Request Amount" foi definido como sensível, enquanto os campos "Status", "Current Step", "Prioritized for Fidic" (campo de controle interno) e "Version" foram classificados como não sensíveis. Lucas Satiro concordou com as definições apresentadas para estes itens.
  - **Status das Tabelas Canônicas**: Lucas Satiro questionou o progresso das tabelas canônicas, especificamente sobre as tabelas "Origination Loan Application" e "Application Step". Weverton De Souza Cruz informou que, embora o contrato com o Data Bridge ainda não esteja formalizado, o desenvolvimento está em andamento. Weverton De Souza Cruz esclareceu que a estrutura do banco de dados não criará linhas excessivas caso o cliente não avance de etapa.
  - **Requisitos da Esteira de Auto**: Lucas Satiro expressou preocupação com atributos específicos do produto "Auto" que não estão presentes nas etapas gerais, e a necessidade de visibilidade sobre os canais de atendimento, como autoatendimento, inteligência artificial ou consultores.
  - **Acompanhamento sobre Canais de Atendimento**: Weverton De Souza Cruz reconheceu a importância de rastrear os canais de atendimento para metrificar o tempo de atendimento e o custo. Weverton De Souza Cruz se comprometeu a revisar as anotações sobre esse requisito e enviar uma resposta para Lucas Satiro via Slack até o final do dia seguinte.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=7iBFoP4k0hZ2w4SFz_p9DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
