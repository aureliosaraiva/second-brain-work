---
title: Novo AE - crédito
date: 2026-05-26
datetime_madrid: "2026-05-26 21:05"
datetime_brt: "2026-05-26 16:05"
source: gemini-meet-notes
drive_id: 17XKuL0oXcl4PtlLe47V5mNIizbUMdu4hCugAGZv8s-E
drive_url: "https://docs.google.com/document/d/17XKuL0oXcl4PtlLe47V5mNIizbUMdu4hCugAGZv8s-E/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Dalton Concencio, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Guilherme Mello Santos, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues, Vitor Ribeiro]
absent: [Eduardo Costa, Marcelo Rodrigues (Marcelinho), Silvio Luiz Gualberto Junior]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-26_novo-ae-credito/gemini-AGZv8s-E.md
raw_id: reu-2026-05-26-novo-ae-credito
---

# Novo AE - crédito

## Resumo

Discussão sobre o roadmap de modernização e unificação da isenção de vistoria com a decisão da solução.

**Alinhamento e Estrutura**
Discussão inicial focou no alinhamento do roadmap de modernização e na resolução de inconsistências na esteira de aprovação. A equipe abordou a unificação de três perfis de isenção de vistoria.

**Estratégia e Otimização**
Proposta de unificação visa alcançar 81% de isenção através de critérios consolidados de risco. Decidiu-se utilizar dados já coletados na Política de Qualificação para evitar consultas onerosas adicionais.

**Solução de IQ**
Definição de implementar um paliativo na Política de Qualificação usando inputs do cliente como pré-filtro. Esta medida visa impedir o direcionamento de clientes com dívidas para a esteira nova.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Alinhamento de pautas e roadmap**: Tatiana Nogueira inicia a reunião mencionando a necessidade de alinhamento com o time de Motores sobre o roadmap da modernização, visando a estruturação de um roadmap único com visões específicas para cada squad.
  - **Discussão inicial sobre o problema de IQ (Dívida de Veículo)**: Ronaldo Dias expõe uma inconsistência na esteira nova onde clientes com dívida (IQ) não são filtrados corretamente, sendo aprovados na nova arquitetura e reprovados na antiga, o que causa uma experiência ruim ao cliente. Luccas Speranzini comenta que, embora dados informados pelo cliente sobre dívidas sejam pouco confiáveis, com cerca de 40% de erro ou omissão, a informação pode ser utilizada como um mitigador de risco.
  - **Uso de dados de cross-sell**: Luccas Speranzini sugere que a Creditas explore informações de usuários registrados, como apólices de seguro, para auxiliar na isenção de vistoria, argumentando que a exploração máxima das informações disponíveis poderia otimizar o processo de isenção e precificação.
  - **Proposta de unificação da isenção de vistoria**: Dalton Concencio apresenta a proposta do time de formalização para unificar os três perfis atuais de isenção de vistoria (Turbo, Inspection 2 e Inspection 4) em um único perfil, visando alcançar uma taxa de 81% de isenção.
  - **Critérios e segmentação do perfil unificado**: O novo perfil unificado baseia-se em critérios de risco de fraude, risco de garantia, validação da garantia e perfil de crédito (utilizando o ASA V5). Felipe Lopes Cuore explica que, atualmente, dois perfis estão no segmentador e um no motor direto, o que exige um realinhamento técnico para a nova proposta.
  - **Validação do perfil unificado**: Guilherme Mello Santos esclarece que as regras propostas já existem, mas estão fragmentadas em diferentes perfis, e o objetivo é consolidá-las sem adicionar novas regras neste momento. Felipe Lopes Cuore confirma que as tabelas de risco de fraude e crédito foram validadas com os responsáveis pelas áreas, incluindo Vitinho, Bruna, Tega e Rafa.
  - **Fluxo de consulta e Carbig Data**: Ronaldo Dias questiona a sequência de execução, sugerindo que o Carbig Data seja acionado apenas como um último recurso, caso o cliente não seja isento pelas regras anteriores, visando maior performance e economia.
  - **Desempenho e custos das políticas**: Gustavo De Paschoa Nolasco De Castro e Fernando Guimaraes De Andrade Ferreira Dos Santos discutem que, apesar da preocupação com custos e tempo de resposta de fornecedores como Enfocar, a nova política deve ser performática, com a consulta ao Carbig Data ocorrendo apenas no final da cascata de decisões.
  - **Reaproveitamento de dados**: Bruna Iosimura destaca que muitas informações necessárias para a nova política, como histórico de lead, alertas do Bassen e vínculo de dados, já são coletadas na Política de Qualificação (PQ) e validação cadastral, permitindo o reaproveitamento de dados sem a necessidade de novas consultas onerosas.
  - **Clarificação sobre Leilão nível 4**: Dalton Concencio e Ronaldo Dias discutem a classificação de leilão fornecida pela Nortix, onde níveis abaixo de 4 são aceitos, sendo que o nível 4, relacionado a sinistros graves, é tratado com restrição.
  - **Estratégia de implementação em arquiteturas diferentes**: Fernando Guimaraes De Andrade Ferreira Dos Santos e Vinicius Rodrigues analisam a viabilidade de implementar a nova política. Vinicius Rodrigues sugere a replicação da política ou ajustes pontuais para evitar dependência excessiva da esteira antiga, que está focada em sustentação, enquanto Ronaldo Dias reforça o foco principal na nova esteira.
  - **Brainstorming para melhoria da experiência de vistoria**: Tatiana Nogueira provoca o grupo a buscar formas de chegar próximo aos 100% de isenção. Bruna Iosimura menciona oportunidades futuras relacionadas à UEF divergente, idade e ano do veículo. Guilherme Mello Santos sugere testar a alteração da jornada, solicitando a vistoria apenas após a emissão do contrato para melhorar a conversão e evitar validações desnecessárias.
  - **Retorno à discussão do pré-filtro de IQ**: O grupo retoma o problema inicial de IQ. Ronaldo Dias sugere utilizar o dado informado pelo cliente no lead form como um pré-filtro na PQ para evitar o direcionamento de clientes com dívida para a esteira nova.
  - **Considerações sobre custos e alternativas de consulta (B3/Bassen)**: Felipe Lopes Cuore menciona que a consulta de Gravame via B3 possui custo alto, apesar de negociações anteriores. O grupo discute a possibilidade de usar dados do Bassen como um paliativo de menor custo para identificar dívidas.
  - **Definição da solução paliativa**: Tatiana Nogueira e o grupo concluem que a melhor solução imediata é implementar o paliativo na PQ, utilizando o input do cliente como filtro inicial para direcionar os casos. O time de Motores e Fernando Guimaraes De Andrade Ferreira Dos Santos validarão a implementação técnica para evitar a entrada de leads com IQ na esteira nova.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5jHukkvfdTPLidgJ45V5DxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
