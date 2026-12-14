---
title: GT Estratégico Novo AE
date: 2026-08-21
datetime_madrid: "2026-08-21 16:07"
datetime_brt: "2026-08-21 11:07"
source: gemini-meet-notes
drive_id: 15EjIu7hlbvC9U7yPeBNGfCiSS30A07pHlS6oobHTb_0
drive_url: "https://docs.google.com/document/d/15EjIu7hlbvC9U7yPeBNGfCiSS30A07pHlS6oobHTb_0/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Lucia, Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Carolina Gancev, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Paula Carolina Silva, Raquel Freitas, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Vinicius Goromar]
absent: [Igor Oliveira, Lucas Souza, Marcos Masuchi, Maria Moreira, Renato Gonçalves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-21_gt-estrategico-novo-ae/gemini-oobHTb_0.md
raw_id: reu-2026-08-21-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

A equipe analisou métricas de conversão e modernização estratégica e decidiu ativar testes de Business to Business.

**Análise de performance e conversão**
Aumento na volumetria pós-proposta revelou gargalos críticos na formalização de contratos. Resultados do agente de vendas confirmaram 12 leads convertidos, evidenciando potencial de recuperação.

**Modernização e resiliência operacional**
Fluxos automatizados e testes de robustez foram priorizados para garantir integridade na transição entre esteiras. A estrutura de atendimento consolidou autosserviço, agentes de vendas e suporte humano especializado.

**Ativação de API B2B**
Implementação da interface de Business to Business foi aprovada excluindo parceiros específicos para isolar resultados. Essa estratégia permite validar a eficácia do sistema com controle rigoroso.

## Detalhes

- **Abertura e organização da reunião**: A reunião iniciou com Eduardo Maçan, Tatiana Nogueira e Flávio Costa Schechter discutindo questões técnicas de acesso ao Slack e a organização do quarto compartilhado em uma viagem futura. Tatiana Nogueira deu as boas-vindas aos participantes e iniciou a pauta do dia.
  - **Visão geral da pauta**: Tatiana Nogueira delineou os objetivos da sessão, incluindo a análise de resultados, a performance do agente de vendas (Sales Agent) que iniciou na segunda-feira, a revisão de roadmaps, as atualizações do time de atendimento ao cliente, e a decisão sobre a ativação da API B2B.
  - **Volumetria e gargalos na formalização**: Lucas Satiro apresentou os dados da semana, destacando um aumento na volumetria pós-proposta, mas com um ponto de atenção crítico na etapa de formalização, onde muitos clientes ficaram retidos. A conversão de "No Your Customer" para pago atingiu 18%, e houve uma quantidade significativa de clientes retidos na assinatura de contrato. A equipe investigará casos específicos nesta semana para identificar se a retenção ocorre por falta de funcionalidade ou bugs.
  - **Análise de contratos e assinaturas**: Tatiana Nogueira explicou que o time direcionou contratos presos na etapa de assinatura para o comercial, mas houve pouco sucesso devido a divergências nas condições da proposta (ex: cliente solicitou 30 mil e o contrato gerado foi de 26 mil), levando à recusa da assinatura. A equipe investigará se houve falha de informação ou erro sistêmico.
  - **Performance de conversão e aprovação**: Lucas Satiro detalhou que, na semana atual, houve 27 aprovados e 31 rejeitados na formalização, com uma taxa de conversão de pago sobre aprovado de 1,35% a 1,58%, superando a meta da esteira antiga de 1%. Luccas Speranzini solicitou métricas mais claras, ressaltando que a adesão na nova arquitetura é de aproximadamente 3% do total de aprovados em crédito do produto.
  - **Comparação de conversão entre esteiras**: Tatiana Nogueira e Luccas Speranzini discutiram a necessidade de comparar a conversão de autosserviço da nova esteira com a esteira legada, além de comparar o desempenho com e sem intervenção humana. A meta estabelecida é alcançar uma conversão de 6%, alinhada à performance observada na esteira híbrida que utiliza atendimento comercial.
  - **Resultados iniciais do Agente de Vendas (Sales Agent)**: Beatriz Sanches Da Silva apresentou os dados desde segunda-feira, às 10h30, indicando que o agente conversacional atendeu 94 leads e realizou 238 simulações. Destes, 12 leads confirmaram a proposta, representando 12% dos leads atendidos. O processo atual é faseado: o agente vai até a oferta, e o cliente retorna à interface web para documentação e conclusão.
  - **Avaliação do impacto do Agente de Vendas**: Houve um debate entre Fabio Zveibil, Tatiana Nogueira e Guilherme Dekker sobre se esses 12 leads representam um aumento incremental ou uma migração de canal. Guilherme Dekker argumentou que o agente atua na recuperação de clientes que, de outra forma, poderiam abandonar o processo após receberem abordagens de réguas de comunicação.
  - **Estratégias das Squads de Modernização**: Tatiana Nogueira detalhou os focos atuais: a squad de Orchestration prioriza novos perfis (IK externo e garantidor) via formalização e, futuramente, autosserviço. A squad de CJ Tools foca em viabilizar o atendimento comercial, com implementação recente de tarefas via Slack para quando o cliente abandona etapas pós-oferta. A squad de estruturação foca em migrar 100% dos leads de top-up para a nova arquitetura.
  - **Atualizações de Trust e Contratos**: Guilherme Malinski explicou que o time de Trust implementará o OCR de documentos não estruturados e contingência com a solução "Certa" caso a Serasa apresente instabilidade. Além disso, a squad de contratos está corrigindo o problema de endereço de gravame (F-divergente) e implementando a assinatura de contrato diretamente na tela da nova arquitetura.
  - **Resiliência de fornecedores de contrato**: Eduardo Maçan propôs a avaliação de um segundo fornecedor para a assinatura de contratos, visando mitigar riscos de volume e indisponibilidade do fornecedor atual. Guilherme Malinski concordou com a importância do ponto, mencionando que a equipe já avalia alternativas para documentação.
  - **Alinhamento do modelo de atendimento comercial**: Luccas Speranzini questionou sobre a visão estratégica para a atuação comercial futura e a integração com o back-office. Tatiana Nogueira afirmou que planeja discussões na próxima semana para definir essa visão de produto e alinhar com a área de back-office sobre a atuação dos agentes.
  - **Jerarquia de operações e contingência**: Flávio Costa Schechter destacou a necessidade de unificar os esforços entre as diferentes áreas (autoe-quity e autofim) para evitar duplicação e garantir a produtividade. Tatiana Nogueira reiterou que, embora o foco seja a automatização via agentes, a equipe mantém o suporte humano para evitar perda de conversão enquanto as funcionalidades automáticas não estão maduras. Luccas Speranzini sugeriu estabelecer uma hierarquia clara de atendimento: autosserviço, depois agente, e por fim, transbordo para consultor humano.
  - **Contingência de documentação e identidade**: Ronaldo Dias explicou a importância de reduzir a dependência de SDKs de fornecedores externos, como a Serasa, permitindo que a interface da Creditas tenha autonomia na coleta de documentos para garantir uma jornada transparente ao cliente.
  - **Progresso do Pressure Test**: Ronaldo Dias atualizou sobre o "pressure test", uma ferramenta de validação da robustez do orquestrador frente a cenários adversos. A ferramenta já cobre refluxos de renda, residência, vistoria e, recentemente, foi implementada para suportar a troca de garantia, um processo complexo que exige a reexecução de diversas políticas e validações.
  - **Complexidade dos fluxos de refluxo**: Ronaldo Dias detalhou que, ao alterar condições (como a garantia) após o início da esteira, o sistema precisa revalidar isenções, análise de crédito, oferta e, por vezes, gerar novas tarefas de vistoria e contrato. A equipe está implementando esses fluxos sequencialmente para garantir a integridade dos dados.
  - **Tratativa de renda mínima e validações adicionais**: Flávio Costa Schechter levantou o cenário em que a renda comprovada é inferior à declarada, exigindo um novo fluxo de readequação de proposta. Ronaldo Dias confirmou que este é um ponto no roadmap para evolução e que a equipe está focando em cenários complexos para fortalecer o orquestrador.
  - **Abordagem de qualidade via BDD**: Ronaldo Dias e Eduardo Maçan destacaram a transição para uma estrutura de testes baseada em BDD (Behavior Driven Design), que permite uma leitura mais amigável e documentação clara das regras de negócio. Eduardo Maçan reforçou que, além dos benefícios técnicos, isso garante que as regras de negócio estejam especificadas e prontas para consumo automático.
  - **Conclusão sobre a estrutura de atendimento**: Tatiana Nogueira sintetizou que o autosserviço atua de ponta a ponta para elegíveis, o agente de vendas atua na oferta e dúvidas, e o consultor intervém em casos de abandono após a oferta.
  - **Discussão sobre API B2B**: Leonardo Cruz propôs a discussão sobre a ativação da API B2B, sugerindo começar com parceiros além do PicPay, devido a históricos de atrito, e buscou o consenso do grupo sobre quais parceiros seriam ideais para iniciar os testes.
  - **Estratégia de Testes com Parceiros**: Renan Santos propõe realizar testes de leads abrangendo todos os parceiros, exceto o PicPay, visando manter um percentual baixo e equilibrado na distribuição. Leonardo Cruz concorda com a abordagem, pontuando que o PicPay possui muitos projetos ativos e gera atrito devido à análise rigorosa de mudanças, sendo preferível evitá-los neste momento. Fabio Zveibil expressa preocupação sobre conflitos com outras iniciativas de elegibilidade, sugerindo a exclusão também do Serasa para garantir a integridade da análise dos resultados, proposta que é aceita pelo grupo.
  - **Coordenação e Expectativas de Taxa de Aprovação**: Leonardo Cruz planeja discutir o alinhamento do teste com os parceiros selecionados junto aos membros Ja e Vittor do time de parcerias. Fabio Zveibil alerta que a taxa de aprovados, atualmente em 3%, deve saltar para um intervalo de 10% a 20% na virada do mês, o que pode impactar a interpretação dos números caso múltiplos fatores sejam alterados simultaneamente. Tatiana Nogueira ressalta que esse aumento dependerá da qualidade do crédito e dos pagamentos realizados.
  - **Métricas de Elegibilidade e Capacidades da IA**: A equipe revisa detalhes técnicos sobre o público elegível, citando variações específicas de 4%, 18% e 9% de PQ. Ronaldo Dias questiona se a Inteligência Artificial deve ser liberada imediatamente ou se seria prudente aguardar o avanço total da esteira e das funcionalidades de back-office. Renan Santos esclarece que a IA possui capacidade para responder a qualquer etapa da jornada do cliente, embora, no momento, sua atuação esteja limitada à escolha da oferta.
  - **Decisão de Implementação e Ajustes no Motor**: Renan Santos e Luccas Speranzini manifestam-se a favor do início imediato da utilização da IA. Leonardo Cruz compromete-se a definir o grupo de parceiros até o início da próxima semana, confirmando a exclusão do PicPay e do Serasa desta fase inicial. Renan Santos identifica a necessidade de solicitar uma alteração na regra da PQ junto à equipe de motores, visto que a configuração atual limita-se ao Serasa. Para formalizar essa mudança, Tatiana Nogueira decide abrir um chamado no sistema, identificado como "tradu", em conjunto com Leonardo Cruz e Fernando.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=dbJZwUE684bbwcd_UsptDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
