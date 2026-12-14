---
title: GT Estratégico Novo AE
date: 2026-05-22
datetime_madrid: "2026-05-22 16:09"
datetime_brt: "2026-05-22 11:09"
source: gemini-meet-notes
drive_id: 1yTy3K4458Wcg1Q6pejmudyfEUwAVoHLOy91D_aVaYfU
drive_url: "https://docs.google.com/document/d/1yTy3K4458Wcg1Q6pejmudyfEUwAVoHLOy91D_aVaYfU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Carolina Gancev, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Felipe Garcia De Oliveira, Gabriela Marques, Guilherme Malinski, Igor Oliveira, Karina Lima Guimarães Firmino, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Marina Prevot, Paula Carolina Silva, Rafaela Grochewski, Ronaldo Dias, Tatiana Nogueira, Vinicius Goromar]
absent: [Amanda Martins Castanheira, Guilherme Dekker, Marcos Masuchi, Renan Santos, Renato Gonçalves, Thiago Goncalves, Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-22_gt-estrategico-novo-ae/gemini-D_aVaYfU.md
raw_id: reu-2026-05-22-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

A revisão de performance e roadmap de dados priorizou a estabilidade operacional e expansão estratégica.

**Performance e decisões estratégicas**
A análise identificou falhas na conversão de leads e comunicação via Customer IO. Ficou decidido focar o avanço nos públicos não isentos em vez de otimizar a proxy atual.

**Roadmap de dados e migração**
O time iniciou a implementação de eventos na Segment e a migração para o Mixpanel. As novas estruturas de dados e CRM serão consolidadas até o terceiro trimestre.

**Escalabilidade e planejamento futuro**
A estratégia prioriza resolver casos de uso específicos antes de escalar o volume de leads. A integração de parceiros B2B está agendada para o terceiro trimestre.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Abertura e pauta da reunião**: Tatiana Nogueira iniciou a reunião verificando a presença dos participantes e definindo os tópicos principais: resultados da primeira entrega, status do segundo marco (Milestone), roadmap de dados e estratégia de expansão.
  - **Resultados da primeira entrega e retenção**: Lucas Satiro apresentou a árvore de conversão, destacando que apenas 10% dos leads seguem o caminho da escolha de proposta, enquanto 59% não selecionam nenhuma proposta, permanecendo parados. A hipótese levantada é de uma falha na cadência de mensagens de aprovação enviadas aos clientes.
  - **Investigação da falha de comunicação**: Ronaldo Dias e Lucas Satiro identificaram que a ferramenta de comunicação (Customer IO) está reportando sucesso no disparo, mas não há a integrabilidade esperada. O problema está sendo investigado pelo time de comunicação após um chamado aberto pela IA CRM.
  - **Análise da Tripla Isenção**: Luccas Speranzini questionou a precisão da proxy utilizada para a tripla isenção, que apresenta uma taxa de sucesso de apenas 23%. Ficou decidido, após debate, focar no avanço para públicos não isentos em vez de investir esforços na melhoria da proxy neste momento.
  - **Performance do fluxo de fallback**: O fluxo de fallback apresenta uma conversão baixa, de 1,95%, com um volume significativo de descarte. Foi detectada uma divergência na aprovação de crédito entre a esteira nova e a antiga, que será discutida em uma reunião técnica para entender por que leads aprovados na nova esteira encontram barreiras na antiga.
  - **Impacto da mudança de arquitetura**: Foi discutido que ainda não há dados suficientes sobre a fricção da transição entre a arquitetura nova e a antiga, uma vez que não houve fallbacks por desistência até o momento. A expectativa é que esse cenário se torne mais claro a partir da próxima semana.
  - **Roadmap de desenvolvimento**: Tatiana Nogueira confirmou a conclusão da funcionalidade de cartão de crédito para subida na próxima semana. Também foi sinalizada a necessidade de ajustes para incluir o CCB mãe até o final do segundo trimestre, o que demandará alinhamentos entre os times de cartões, reestruturação e design.
  - **Desenvolvimento da interface Hubi**: O time iniciou o refinamento do desenvolvimento da Hubi. Carolina Gancev confirmou que o novo design system, compatível com IA, está pronto para revisão e implementação no Git. O objetivo é estabelecer uma base sólida que permita tratar fluxos de refluxo de forma self-service.
  - **Eventos de frontend e Segment**: Houve um alinhamento sobre a implementação de eventos de frontend na Segment. Daniely Luz Santos e Lucas Satiro estão coordenando a definição dos eventos necessários para evitar retrabalho, sendo necessário um esforço conjunto para mapear e nomear esses eventos corretamente.
  - **Filosofia de desenvolvimento da Hubi**: Luccas Speranzini defendeu que o esforço de desenvolvimento em tela deve focar na base sequencial. Quando houver cenários complexos (espiral de experiência), o sistema deve estimular a camada agêntica de interface com o cliente, evitando excesso de complexidade na UI.
  - **Roadmap de migração de dados**: Marina Prevot apresentou o planejamento para migrar a esteira em 100%, reduzindo a dependência da estrutura antiga. A estratégia envolve a construção de um produto de dados para CRM em cerca de 20 dias, testando eventos em tempo real (near real-time) para melhorar as réguas de comunicação.
  - **Planejamento de prazos e visibilidade**: Aurelio Saraiva solicitou um cronograma mais claro para as entregas de dados e pendências. Ficou acordado que, na reunião de dados da próxima quinta-feira, será apresentada uma proposta de roadmap detalhada com as respectivas estimativas de tempo.
  - **Importância do marketing para o rollout**: A participação do time de marketing foi identificada como essencial para escalar o rollout da nova esteira. Marina Prevot reforçou a necessidade de atenção aos detalhes na configuração de réguas e eventos para não impactar a originação.
  - **Coordenação de análises**: Tatiana Nogueira solicitou que os times levantem as análises de base de dados que costumam realizar, visando garantir que a nova estrutura suporte as necessidades atuais. O mapeamento será compartilhado na reunião de quinta-feira.
  - **Configurações de CRM e Braze**: Marina Prevot pontuou a necessidade de configurações nas ferramentas Segment e Braze para suportar a migração das réguas transacionais e relacionais. A estimativa para essa implementação é de um mês, com o objetivo de eliminar dependências legadas do Customer IO.
  - **Dashboard no Mixpanel**: Foi discutida a migração dos dashboards para o Mixpanel, que exigirá a reconfiguração devido à mudança na nomenclatura dos eventos. Marina Prevot oferecerá suporte no mapeamento, mas a reconstrução dos painéis dependerá do engajamento dos usuários.
  - **Transição de nomenclatura de eventos**: Para evitar interrupções em campanhas de mídia paga, a nova esteira utilizará, temporariamente, a nomenclatura de eventos antiga. A substituição definitiva pelos nomes dos novos eventos ocorrerá de forma gradual ao longo de três meses.
  - **Estimativa de conclusão**: Com base no cronograma de desenvolvimento e implementação, a previsão é que as etapas estruturais de dados e CRM estejam concluídas próximo ao meio do terceiro trimestre.
  - **Projeção de expansão de público**: Lucas Satiro apresentou uma projeção onde a nova experiência alcançaria 69% dos leads até o final do terceiro trimestre, incorporando novos perfis como isenções, parcerias, débitos e não proprietários.
  - **Riscos de escalabilidade e uso de fallback**: Aurelio Saraiva alertou que aumentar o percentual de leads na nova esteira sem atender todos os casos de uso resultará em um aumento no fluxo de fallback, o que prejudica a experiência do cliente e queima leads. A recomendação é focar em expandir o volume de leads dentro do percentual atual, resolvendo casos de uso específicos.
  - **Estratégia de escala com agentes conversacionais**: O grupo concluiu que, paralelamente à expansão de perfis, o uso de agentes conversacionais pode servir como uma alternativa para lidar com casos de uso que a interface atual ainda não cobre, reduzindo a necessidade de transbordos para o fluxo de fallback.
  - **Status do Portal de Operações no Q2**: Tatiana Nogueira informou que o portal de operações estará disponível no segundo trimestre (Q2) exclusivamente para o time de formalização, atuando em componentes de vistoria, renda, residência e biometria. Para reduzir a dependência da equipe de formalização, Tatiana Nogueira indicou estar em contato com a Maria no backoffice para evoluir a automação do processo.
  - **Cronograma dos Portais para Comercial e Crédito**: Luccas Speranzini questionou sobre a disponibilidade dos portais para as equipes comercial e de crédito, e Tatiana Nogueira esclareceu que a previsão de entrega é para o terceiro trimestre (Q3). Tatiana Nogueira pontuou que o objetivo é desenvolver uma ferramenta de baixo esforço, focada em "corner cases".
  - **Dependência do Time de B2B Parceria**: Aurelio Saraiva ressaltou a necessidade de garantir a participação ativa do time de B2B Parceria no fórum, alertando que a ausência de integração desse grupo na nova esteira impediria um rollout completo, servindo como um bloqueio para o projeto.
  - **Planejamento e Roadmap do B2B Parceria**: Carolina Gancev confirmou que o time de B2B Parceria está acompanhando o desenvolvimento com Léo e Tatiana Nogueira, com a meta de realizar a integração no terceiro trimestre (Q3). Tatiana Nogueira concordou em atualizar o roadmap das próximas entregas para o grupo, incluindo a visibilidade de parcerias e aquisições para os próximos trimestres, atendendo à solicitação de Aurelio Saraiva por maior previsibilidade.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wtc9Q_kKNQ-Z4yuUuR7vDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
