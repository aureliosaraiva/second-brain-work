---
title: Novo AE <> dados
date: 2026-08-06
datetime_madrid: "2026-08-06 20:58"
datetime_brt: "2026-08-06 15:58"
source: gemini-meet-notes
drive_id: 1B0m1TWyh_XfMMwzQcB45w0DifqShoOvHDC-mfuqjOdQ
drive_url: "https://docs.google.com/document/d/1B0m1TWyh_XfMMwzQcB45w0DifqShoOvHDC-mfuqjOdQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Alexandre Keller Albalustro, Aurelio Saraiva, Daniely Luz Santos, Felipe Garcia De Oliveira, Ivan Domingos Francisco, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Matheus Andrade, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Gomes Felipe, Weverton De Souza Cruz, Yasmin Alves]
absent: [Ana Peres, Damares Gois, Elisama Santana Freitas, Fabricio D'Morison Da Silva Marinho, Max Barroso, Victor Valar]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-06_novo-ae-dados/gemini-mfuqjOdQ.md
raw_id: reu-2026-08-06-novo-ae-dados
---

# Novo AE <> dados

## Resumo

Reunião de análise técnica avaliou custos de infraestrutura e viabilidade de ferramentas com ajustes operacionais definidos.

**Análise de infraestrutura e custos**
Uma prova de conceito do Databricks projetou redução de 40% nos custos em comparação ao Redshift. O Mixpanel permanece como solução intermediária devido a limitações de capacidade técnica atual.

**Otimização de processos e cadência**
A equipe focará na criação de tabelas canônicas para simplificar o consumo de dados no Redshift. Decidiu-se alterar a frequência das reuniões de status para quinzenal.

**Melhorias no fluxo de vendas**
Discutiu-se a redução de atrito no funil de vendas através da simplificação do processo de senha de uso único. A otimização da jornada para usuários recorrentes foi identificada como prioridade.

## Detalhes

- **Dinâmica da equipe e nomes corporativos**: A equipe iniciou a reunião com conversas informais sobre apelidos e preferências de como ser chamado no ambiente de trabalho, citando o exemplo de "Ricardo" que prefere ser chamado pelo nome em vez de "Forcano". Além disso, discutiram como o compartilhamento de nomes comuns, como "Renan Santos" ou "Ronaldo Dias", pode gerar desafios na comunicação, na gestão de e-mails e na identidade corporativa dentro da empresa.
  - **Atualização sobre análise de custos e prova de conceito (POC)**: Daniely Luz Santos apresentou uma atualização sobre a prova de conceito utilizando o Databricks como uma possível alternativa ao Redshift, projetando uma redução de custo de aproximadamente 40%. Foi explicado que o custo elevado atual provém do consumo de dados brutos do Segment diretamente no Redshift, tornando o Databricks uma opção mais eficiente e sustentável para o processamento de eventos e dados de frontend.
  - **Ferramentas de análise e visões de negócio**: O grupo discutiu o papel das ferramentas Mixpanel e Databricks. Daniely Luz Santos sugeriu que o Databricks é a ferramenta do futuro para a área, permitindo consultas via linguagem natural ou SQL. Contudo, Lucas Satiro e Rafaela Grochewski expressaram receios sobre a capacidade do Mixpanel de realizar quebras de perfil específicas e análises de funil complexas necessárias para o acompanhamento de testes e decisões de negócio, ressaltando que o Redshift ainda oferece maior facilidade para essas demandas atuais.
  - **Estratégia de curto prazo para o Mixpanel**: Ficou acordado que, embora o Databricks seja o foco de longo prazo, não há capacidade no backlog para migrar os dados de frontend imediatamente. A decisão foi manter o Mixpanel como uma solução intermediária e investir em treinamento para que a equipe utilize melhor a ferramenta, enquanto o teste com Databricks continua para avaliar a viabilidade técnica e a sustentabilidade de custos.
  - **Capacidades técnicas e segurança no Databricks**: Daniely Luz Santos detalhou que o Databricks é uma ferramenta focada em análise de dados, diferenciando-se de outras plataformas, pois permite a geração de dashboards e consultas SQL de forma integrada. Foi esclarecido que os dados estão mascarados na prova de conceito para garantir a segurança e conformidade, permitindo testes funcionais sem comprometer dados sensíveis.
  - **Roadmap e otimização de tabelas**: Foi apresentado um status sobre a modelagem de dados, com foco em otimizar o consumo no Redshift. A equipe está desenvolvendo "tabelas canônicas" que unificarão dados de fontes diferentes, como o "Auto Equity" novo e antigo, visando simplificar as consultas e remover a necessidade de envolvimento constante da equipe de dados em manutenções específicas, com previsão de kickoff e apresentação para a próxima semana.
  - **Ajuste na cadência das reuniões**: O grupo concordou em alterar a frequência das reuniões de status para quinzenal, reconhecendo que a operação atual se tornou mais pontual. Leonardo Sciola se comprometeu a validar essa mudança com Tati, garantindo que assuntos sensíveis possam ser tratados em reuniões específicas caso necessário.
  - **Análise de atrito no fluxo de vendas e OTP**: Ronaldo Dias propôs avaliar a redução de atrito no funil de vendas, especificamente na etapa de OTP (One-Time Password), para usuários que já são considerados "novas contas". O objetivo é entender se seria possível simplificar a experiência eliminando a necessidade de revalidar o OTP para usuários que já passaram pelo processo de autenticação.
  - **Viabilidade técnica para o bypass do OTP**: Renan Santos e Ronaldo Dias discutiram a possibilidade técnica de identificar o status de "nova conta" nas bases de dados para permitir que o sistema reconheça usuários confiáveis e ignore a etapa de OTP. Eles notaram que o componente de OTP atual força a validação para todos, mas exploraram a possibilidade de implementar um desvio lógico ("bypass") caso o usuário já tenha validado sua identidade anteriormente.
  - **Melhorias na experiência para usuários recorrentes**: A equipe explorou ideias para melhorar a jornada de leads recorrentes, incluindo a possibilidade de reaproveitar dados válidos de sessões anteriores para evitar a repetição de preenchimento. Ronaldo Dias e Renan Santos concluíram que, embora complexa, a ideia de persistir dados válidos e otimizar a etapa de revisão para o usuário é uma alavanca importante para aumentar a conversão, devendo ser mantida no radar para futuras evoluções.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Es5LJf-FUQp0i3OswIhODxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
