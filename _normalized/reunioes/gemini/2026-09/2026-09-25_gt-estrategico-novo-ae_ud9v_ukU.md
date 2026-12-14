---
title: GT Estratégico Novo AE
date: 2026-09-25
datetime_madrid: "2026-09-25 16:19"
datetime_brt: "2026-09-25 11:19"
source: gemini-meet-notes
drive_id: 1CdJC8uN_z38-4yVC-RFjqybcg2WZNqwQ2tiud9v_ukU
drive_url: null
owner: null
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Eduardo Costa, Fabio Zveibil, Felipe Bergamin, Flávio Costa Schechter, Gabriela Marques, Guilherme Malinski, Henrique Luiz Sousa, Karina Lima Guimarães Firmino, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Lucas Souza, Maria Moreira, Paula Carolina Silva, Raquel Freitas, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Tiago Corga, Vinicius Goromar]
absent: [Ana Lucia, Carolina Gancev, Eduardo Maçan, Guilherme Dekker, Igor Oliveira, Luccas Speranzini, Marcos Masuchi, Renan Santos]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-25_gt-estrategico-novo-ae/gemini-ud9v_ukU.md
raw_id: reu-2026-09-25-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Reunião de alinhamento com foco em indicadores e fluxos do Auto Equity.

**Indicadores e Novas Funcionalidades**
Apresentação dos indicadores de setembro com alta na originação. Detalhamento de entregas de inteligência artificial e ferramentas de gestão.

**Jornada e Casos de Uso**
Análise de caso prático de auto equity pelo WhatsApp. Debates sobre navegação no Hub e tratamento de débitos veiculares.

**Fluxo de Quitação Externa**
Discussão sobre o momento ideal para abordagem do fluxo de quitação externa. Planejamento de teste para validação de dados.

## Detalhes

- **Panorama de Desempenho e Originação de Setembro**: Tiago Corga apresentou os indicadores mensais e semanais, destacando que em setembro até o dia 23 foram registradas 1,3 milhão em originação versus 1,08 milhão no mês anterior, com expectativa de fechar o mês entre 1,7 milhão e 2 milhões. O volume de novos casos complexos diminuiu nesta semana para 1.000 em comparação com 1.700 nas semanas anteriores devido à remoção de casos com problemas. A conversão de QIC por escolha de proposta subiu para 36% (frente a 33% e 29% nas semanas anteriores) devido a melhorias nos agentes, e a conversão de pagos atingiu 33% (frente a 26% e 16%), impulsionada pela inclusão de débitos veiculares. A proporção de aprovados totais da unidade de negócios migrando para o novo Auto ficou em 4,7% no mês e 3,7% na semana, com Tatiana Nogueira projetando alcançar 5% de conversão na próxima semana com o lançamento do quitação externa (IQ).
  - **Lançamentos de Funcionalidades e Atualizações de Inteligência Artificial**: Tatiana Nogueira e Beatriz Sanches Da Silva detalharam as entregas em andamento, incluindo a subida do IQ externo após correções, o topup com e sem CCB mãe (sujeito a alinhamento com Flávio Costa Schechter sobre renda) e a edição de propostas na tela de resumo. Beatriz Sanches Da Silva informou que a inteligência artificial via Twilio já realiza conceito de pasta para perfis isentos até a etapa de identidade via WhatsApp, com transbordo automático entregue na semana, além da previsão de entrega de renda e residência nesta semana e vistoria na próxima semana. Adicionalmente, a equipe de CJ Tool está criando uma carteira no portal de operações para gestão ponta a ponta dos leads, e a jornada do garantidor foi priorizada para refinamento na semana seguinte.
  - **Análise de Caso de Uso de Auto Equity via WhatsApp**: Tatiana Nogueira apresentou um caso prático de uma cliente (Luciane) que realizou a jornada de auto equity pelo WhatsApp com o auxílio da assistente virtual Ana. O processo durou 5 horas devido a interações pausadas, englobando dados, Pix e biometria, mas enfrentou problemas na vistoria do veículo que caiu em zona cinzenta (Greyzone) e acabou reprovada pela formalização. Beatriz Sanches Da Silva e Ronaldo Dias explicaram que a inteligência artificial consegue analisar imagens de vistoria para orientar o enquadramento correto (como afastar do carro e exibi-lo inteiro), enquanto Maria Moreira mencionou testes com a plataforma Autovis no Imperson para enquadramento ao vivo.
  - **Navegação por Links e Experiência na Central da Web (Hub)**: Fabio Zveibil questionou como os links genéricos direcionam clientes para o momento exato da jornada. Ronaldo Dias esclareceu que o link genérico conduz o cliente para a central da web (Hub), sugerindo a próxima melhor ação (next best action) com base no roteiro da inteligência artificial, enquanto links específicos (como o de biometria) encaminham diretamente para a etapa correspondente. Eduardo Costa abordou a validação de OTP, explicando que sessões ativas no mesmo navegador evitam novo login, embora trocas de dispositivo ou sessões expiradas exijam a verificação. Tatiana Nogueira apontou uma incoerência na experiência visual onde a conclusão da vistoria exibe status que simulam aprovação antes da efetiva reprovação.
  - **Caso de Uso de Topup e Revisão de Mensagens Transacionais**: Tatiana Nogueira compartilhou um teste de topup com duração de 16 minutos, aprovação automática de política e pagamento manual realizado pela formalização e BSP durante os testes. Fabio Zveibil argumentou que mensagens automáticas de régua transacional via WhatsApp (como "crédito aprovado" ou "contrato pronto") devem ser eliminadas ou atrasadas para evitar interrupções desnecessárias quando o cliente opera integralmente em tela. Tatiana Nogueira comprometeu-se a revisar essa configuração com a equipe de CRM.
  - **Integração e Experiência de Débitos Veiculares**: Tatiana Nogueira e Eduardo Costa explicaram que a consulta de débitos veiculares na Zapay ocorre em paralelo durante a aprovação, sendo incluída automaticamente na proposta e detalhada na tela de revisão do cliente. A equipe de BSP emite os boletos e realiza a quitação através do portal de operações. Fabio Zveibil e Felipe Bergamin debateram o comportamento padrão quando há débitos frente ao limite disponível, sugerindo que o sistema deveria abater do limite disponível se houver margem, embora valores altos possam gerar desistências devido ao aumento no valor das parcelas.
  - **Tratamento de Indisponibilidade e Retentativas na API de Débitos**: Eduardo Costa explicou que falhas de integração com a Zapay durante a decisão de política de crédito acionam um fluxo de retentativas que pode gerar um atraso de até 20 minutos antes de direcionar o caso para a formalização. Maria Moreira pontuou que o produto Auto Fim realiza consultas diretas na Zapay com retentativas para reduzir falhas. Andre Sanches Baliulevicius, Eduardo Costa e Flávio Costa Schechter discutiram a otimização e centralização da integração por meio de drivers internos da Creditas em vez de depender exclusivamente da Transunion.
  - **Lançamento e Fluxo de Quitação Externa (IQ)**: Tatiana Nogueira apresentou o fluxo de quitação externa (IQ), onde o cliente informa a existência de financiamento na simulação e a validação ocorre via B3 na etapa de revisão. A tela de revisão exibe o valor a ser abatido e avisa que o time comercial solicitará o boleto de quitação após a assinatura do contrato. A funcionalidade de autosserviço para envio do boleto e o suporte via agente de inteligência artificial foram programados para o quarto trimestre.
  - **Debate sobre o Momento de Abordagem do IQ na Jornada**: Fabio Zveibil e Felipe Bergamin questionaram se a exibição do IQ tardiamente na tela de revisão seria ideal ou se deveria ser antecipada, como ocorria na arquitetura anterior onde a inteligência artificial questionava o cliente logo no início. Tatiana Nogueira justificou que o alinhamento comercial optou por posicionar o aviso no final para evitar desistências precoces e mitigar problemas com a data de vencimento do boleto. Fabio Zveibil sugeriu realizar um teste A/B mantendo 80% no fluxo atual e direcionando 20% para a abordagem antecipada a fim de avaliar os resultados.
  - **Momento de envio do boleto e assinatura do contrato**: Beatriz Sanches Da Silva esclarece que o envio do boleto e a assinatura do contrato ocorrem na etapa final do processo de atendimento. Tatiana Nogueira valida o entendimento de que a solicitação do boleto é feita ao término, após a discussão prévia de outras etapas.
  - **Importância da validação antecipada do IQ**: Fabio Zveibil argumenta que constitui uma boa prática de consultoria realizar a conversa sobre o IQ antes de avançar no atendimento, evitando perda de tempo com clientes cujo IQ seja superior ao valor liberado. Fabio Zveibil exemplifica com uma situação comum em que um cliente adquiriu um carro recentemente com setenta e cinco por cento (75%) de LTV (Loan to Value) no financiamento, enquanto a empresa oferece setenta por cento (70%), inviabilizando a operação.
  - **Proposta e execução de teste com dados do formulário de lead**: Tatiana Nogueira sugere inserir o desconto diretamente na tela de oferta com base nas informações do formulário de lead (lead form), mas concorda em realizar um teste prático para validar a eficácia. Beatriz Sanches Da Silva assume a responsabilidade de verificar essa possibilidade técnica e informar o restante do grupo posteriormente.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HgD2dG4eR_I5MSLY9yMVDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
