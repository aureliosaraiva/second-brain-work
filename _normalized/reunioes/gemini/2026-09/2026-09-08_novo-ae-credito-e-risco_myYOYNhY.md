---
title: Novo AE - crédito e risco
date: 2026-09-08
datetime_madrid: "2026-09-08 20:44"
datetime_brt: "2026-09-08 15:44"
source: gemini-meet-notes
drive_id: 1m9HLfc0bmJjIO4ugRfl86f9I1khD8BXSTlJmyYOYNhY
drive_url: "https://docs.google.com/document/d/1m9HLfc0bmJjIO4ugRfl86f9I1khD8BXSTlJmyYOYNhY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Bruna Iosimura, Caio Quini, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Julia Santos, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Luccas Speranzini, Miriam Komatsu, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Tatiana Nogueira, Vilka Beckler, Vinny Albuquerque, Vitor Ribeiro]
absent: [Aurelio Saraiva, Carolina Panissa, Gustavo Bertolino, Lilian Celeguim, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Natasha Barros, Raquel Freitas, Ronaldo Dias, Silvio Luiz Gualberto Junior, Vinicius Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-08_novo-ae-credito-e-risco/gemini-myYOYNhY.md
raw_id: reu-2026-09-08-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Lançamento do TopUp com contorno técnico e estratégia faseada de rollout.

**Desafio de Precificação e Rollout**
Implementação de contorno técnico para o Pricing por 15 dias e rollout faseado de 10 por cento e 100 por cento.

**Mitigação de Riscos Regulatórios**
Baixo volume de contratos de 168 desde 14 de abril valida o risco aceitável para o lançamento.

**Ajustes de Crédito e Funding**
Criação de novo limitador de crédito incluindo custas para garantir conformidade regulatória.

## Detalhes

- **TopUp no Nova Arquitetura - Desafio de Precificação**: Tatiana Nogueira iniciou a reunião abordando o lançamento do produto "TopUp" na nova arquitetura, destacando um problema técnico onde o Pricing ainda não possui a regra de cálculo para diferenciar a cobrança entre "Tag" e "TC" (Taxa de Cadastro) para clientes com ou sem uma CCB (Cédula de Crédito Bancário) "mãe".
  - **Solução Provisória para Cobrança**: Para permitir o avanço do lançamento, Flávio Costa Schechter e Tatiana Nogueira decidiram implementar um contorno técnico pelos próximos 15 dias: o sistema exibirá a nomenclatura "Tag" na experiência do cliente, mas utilizará o cálculo da "TC" proveniente do Pricing. Flávio Costa Schechter assegurou que o processo mensal de revisão de cobranças indevidas já existente será capaz de identificar e devolver valores caso algum erro ocorra durante este período.
  - **Estratégia de Rollout**: Tatiana Nogueira detalhou o plano de lançamento, estipulando que a ativação será de 100% para clientes com CCB "mãe", condição necessária para a elegibilidade do produto, e de 10% para clientes sem CCB "mãe". Esta abordagem faseada visa mitigar riscos enquanto a equipe monitora a performance e a estabilidade do fluxo.
  - **Consistência em Contratos**: Flávio Costa Schechter levantou preocupações sobre a experiência do cliente caso o contrato exiba "Tag" enquanto o sistema operacional utilize "TC" nos bastidores. Tatiana Nogueira confirmou que a equipe validará sistemicamente a emissão dos contratos para garantir que a nomenclatura e o cálculo estejam alinhados, evitando potenciais reclamações de clientes.
  - **Gestão de Evidências (Dossiê)**: Guilherme Mello Santos e Tatiana Nogueira discutiram a criação do "dossiê" para avaliação de garantias, confirmando que, na ausência de automatização imediata, a equipe realizará a formalização de forma manual para assegurar que as evidências sejam armazenadas corretamente. A equipe planeja refinar esse processo, incorporando consultas da Carbigate e dados do cliente, conforme necessário.
  - **Avaliação de Riscos Regulatórios**: Andre Sanches Baliulevicius expressou receios quanto ao risco de reclamações no BACEN decorrentes de possíveis cobranças indevidas. No entanto, a equipe concordou que o cronograma de 15 dias e o baixo volume esperado de casos tornam o risco aceitável, com a possibilidade de suspender campanhas de estímulo ao TopUp caso seja necessário proteger os clientes.
  - **Testes Finais**: Tatiana Nogueira solicitou e coordenou testes finais com a participação de Mazuk para validar a funcionalidade do TopUp na nova arquitetura antes da liberação geral. A equipe aguarda a confirmação desses testes para prosseguir com a implementação, buscando realizar o lançamento ainda na semana corrente.
  - **Volume Histórico e Viabilidade**: Felipe Lopes Cuore informou que, desde 14 de abril, foram registrados 168 contratos, indicando um volume baixo. Com base nessa métrica, Luccas Speranzini e os demais participantes concluíram que o impacto de possíveis inconsistências será mínimo, reforçando a decisão de seguir com o lançamento.
  - **Diferenciação da Nova Arquitetura**: Luccas Speranzini, Guilherme Mello Santos e Tatiana Nogueira compararam a nova arquitetura com a legada, destacando que a nova plataforma automatiza etapas como biometria, confirmação de dados e recebimento via Pix para cerca de 40% dos casos. A equipe ressaltou a importância de monitorar as taxas de conversão desta nova esteira em comparação com a anterior para avaliar o sucesso do projeto.
  - **Consistência da Política de Crédito**: Flávio Costa Schechter sinalizou uma fragilidade importante na "esteira nove", onde algumas decisões de crédito automatizadas estão desviando da política definida, especificamente na diferenciação entre tickets automáticos e manuais. O grupo reconheceu a necessidade de revisar esse fluxo para evitar que operações indevidas sejam aprovadas automaticamente.
  - **Novos Limitadores de Crédito**: Eduardo Costa propôs a criação de um novo tipo de limitador que considere o valor máximo financiado já incluindo todas as custas. A medida visa resolver o problema do limite de 150 mil, garantindo que o sistema respeite os tetos de financiamento sem deixar valor na mesa ou ultrapassar os limites regulatórios.
  - **Alinhamento de Funding e Análise**: Andre Sanches Baliulevicius e Eduardo Costa enfatizaram que, diferentemente do passado, a nova arquitetura não permite o excesso de financiamento acima dos limites de funding. A solução será integrar o novo limitador de custos na etapa de análise de crédito, permitindo que o sistema ajuste as propostas antes da aprovação final para manter a conformidade.
  - **Encerramento e Próximos Passos**: Tatiana Nogueira reforçou o compromisso estabelecido em reuniões anteriores de não expandir a esteira nova até que ela atinja a eficiência da esteira atual. Ficou decidido que a discussão sobre limitadores será aprofundada em uma reunião futura com a participação de Tega, Flávio e Gustavo para garantir que todos os cenários de risco sejam contemplados.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=g83-DcIuf0kAktguE-RtDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
