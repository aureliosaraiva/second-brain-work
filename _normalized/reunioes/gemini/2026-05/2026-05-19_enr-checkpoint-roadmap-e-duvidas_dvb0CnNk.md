---
title: EnR-Checkpoint-Roadmap e dúvidas
date: 2026-05-19
datetime_madrid: "2026-05-19 17:25"
datetime_brt: "2026-05-19 12:25"
source: gemini-meet-notes
drive_id: 1IqdKKzHF2xltPTVx_Mo1m4mAtnZ2y19Fptgdvb0CnNk
drive_url: "https://docs.google.com/document/d/1IqdKKzHF2xltPTVx_Mo1m4mAtnZ2y19Fptgdvb0CnNk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: iam_offboarding@creditas.com
language: null
guests: [Amanda Martins Castanheira, Ana Lucia, Andre Zandona, Aurelio Saraiva, Carolina Gancev, Eduardo Costa, Fabio Margulies, Fabio Zveibil, Gabriela Marques, Ivan Domingos Francisco, Jean Meira, Jovana Caetano, Leonardo Sciola, Luccas Speranzini, Rodrigo Silva De Carvalho, Tatiana Nogueira]
absent: [Marcelo Lucio Onofre Nogueira, Marcos Masuchi, Renato Gonçalves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-19_enr-checkpoint-roadmap-e-duvidas/gemini-dvb0CnNk.md
raw_id: reu-2026-05-19-enr-checkpoint-roadmap-e-duvidas
---

# EnR-Checkpoint-Roadmap e dúvidas

## Resumo

Reunião abordou nova arquitetura de top-up com foco na flexibilidade operacional e experiência do usuário unificada.

**Arquitetura de Top-up flexível**
Definiu-se que o componente de reestruturação funcionará como um orquestrador de regras, evitando lógica rígida no código. Priorizou-se a automação da atualização de datas para contratos vinculados simultaneamente.

**Experiência e jornada digital**
Estabeleceu-se uma jornada com configuração interativa e comparação de propostas. Decidiu-se integrar o fluxo de top-up diretamente à gestão do limite de crédito do cartão.

**Prioridades de desenvolvimento técnico**
Priorizou-se a implementação da simulação reversa baseada no valor da parcela no componente de proposta. Ajustes na interface de oferta foram delegados para a nova frente de trabalho.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Desenvolvimento da Nova Arquitetura e Fluxo de Top-up**: Amanda Martins Castanheira inicia a discussão sobre o desenvolvimento de uma nova estrutura para gerenciar ajustes de datas de vencimento e operações de Top-up. O objetivo é migrar os perfis da arquitetura atual para a nova conforme o desenvolvimento avança, permitindo alterações de data de vencimento de forma mais eficiente.
  - **Regras e Flexibilidade no Componente de Reestruturação**: A equipe discute a necessidade de tornar as regras de alteração de vencimento mais flexíveis, não limitando-as apenas a clientes adimplentes. É definido que o componente de reestruturação deve funcionar como um orquestrador de regras, incluindo parametrizações para datas de vencimento, pagamentos e carência, evitando lógica rígida em código e permitindo ajustes futuros conforme a necessidade do negócio.
  - **Definição de Datas de Vencimento na Originação**: Amanda Martins Castanheira esclarece que a implementação da escolha de datas de vencimento durante a originação, embora seja um passo futuro desejável, não faz parte do escopo imediato da entrega. A funcionalidade exigiria ajustes na experiência do usuário para permitir a seleção de datas, impactando o cálculo de parcelas, juros e o plano de oferta.
  - **Responsabilidade pelo Componente de Proposta**: A frente de trabalho de "Proposta" é identificada como a responsável interna por gerenciar esse fluxo. Existe uma distinção clara entre a jornada de interface e a arquitetura de backend, sendo necessário garantir que o fluxo de proposta seja orquestrado corretamente dentro da nova arquitetura.
  - **Priorização da Alteração de Vencimento**: A equipe debate a priorização das melhorias, concluindo que antecipar a definição da data de vencimento no momento da originação é mais eficaz do que tentar corrigi-la posteriormente no estágio de reestruturação. No entanto, reconhecem a necessidade de habilitar a funcionalidade de alteração no processo de reestruturação para atender ao legado existente.
  - **Experiência do Usuário e Design**: Amanda Martins Castanheira destaca a necessidade de envolver o time de design para propor a experiência do cliente, considerando dependências de cálculo de preços (pricing) devido às carências flexíveis. Discussões sobre paliativos para o fluxo atual, como a fixação de datas de desembolso, são mencionadas enquanto a solução definitiva é construída.
  - **Melhorias na Tela de Oferta**: É solicitada a organização de uma frente de trabalho, intitulada "P3", para revisar a tela de oferta. O objetivo é implementar melhorias como a simulação de empréstimo por valor de parcela ou por taxa, além de novas funcionalidades não previstas originalmente no cronograma.
  - **Integração do Orquestrador para Experiência Web**: A equipe alinha a necessidade de ajustar o orquestrador para identificar clientes que chegam via web e direcioná-los corretamente para a nova jornada de Top-up, garantindo que a experiência seja única e consistente independentemente do canal de entrada.
  - **Modificações em B2B e Backend**: O grupo discute a necessidade de realizar modificações nas plataformas B2B (Business to Business) para atender à nova arquitetura e garantir a comunicação correta com os sistemas de backend. Uma reunião será agendada para definir os requisitos técnicos necessários.
  - **Visão Geral da Nova Experiência de Top-up**: Jovana Caetano apresenta o desenho da nova jornada, focada em flexibilidade e dinamismo. A proposta inclui a oferta de crédito adicional no painel do aplicativo, uma tela interativa de configuração onde o usuário pode ajustar os prazos dentro de um intervalo pré-aprovado e um fluxo de comparação de propostas.
  - **Etapas do Novo Fluxo de Contratação**: A jornada de contratação detalhada pela Jovana Caetano compreende as etapas de configuração do empréstimo, tela de comparação com o contrato anterior, detalhamento dos custos, revisão da proposta, validação biométrica e assinatura do novo contrato.
  - **Tipos de Operação de Top-up**: Amanda Martins Castanheira diferencia os dois tipos de Top-up que continuarão existindo: o aditivo, que soma ao contrato atual, e o de reestruturação, que consolida a dívida em um novo plano. O sistema está sendo preparado para suportar ambas as modalidades.
  - **Clareza na Gestão de Contratos**: A equipe reforça a importância de garantir que o cliente compreenda claramente o impacto de novos contratos no portfólio de dívidas, especialmente quando o processo envolve a quitação de contratos anteriores ou a criação de novos boletos de pagamento.
  - **Estratégia de Default e Impactos Financeiros**: O grupo discute a estratégia de adotar a reestruturação como padrão para oferecer mais flexibilidade, o que exige alinhamento com as equipes operacionais de fundos e tesouraria para mitigar impactos no fluxo de caixa e no ciclo de vida dos contratos.
  - **Consistência em Diferentes Canais**: A equipe concorda em realizar uma revisão da jornada para garantir que ela seja consistente e adaptável, incluindo a possibilidade de oferecer essa mesma experiência via WhatsApp no futuro.
  - **Integração com Limite de Cartão**: É definida a necessidade de conectar a jornada de Top-up à gestão de limite do cartão, permitindo que clientes que não utilizam todo o seu limite de crédito possam solicitar o crédito adicional diretamente.
  - **Limitações de Cálculo e Simulação**: Jovana Caetano aponta uma limitação técnica atual em realizar simulações baseadas no valor da parcela devido a restrições do motor de precificação. A equipe concorda que implementar a simulação reversa é essencial e deve ser tratado como uma prioridade para o componente de proposta.
  - **Atualização de Datas para Contratos Múltiplos**: O encerramento reforça que, ao realizar alterações de data de vencimento, o sistema deve ser capaz de atualizar todos os contratos vinculados (como a Cédula de Crédito Bancário mãe) simultaneamente, evitando que o cliente fique com datas desencontradas em seus diversos contratos.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=HE1eErm-ie7NnkOmTiK7DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
