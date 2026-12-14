---
title: Novo AE - crédito e risco
date: 2026-06-30
datetime_madrid: "2026-06-30 21:20"
datetime_brt: "2026-06-30 16:20"
source: gemini-meet-notes
drive_id: 1IkAIqF_eUUcv6kEE-iaFSzJAzIDdiRBt6d2umrKzC9A
drive_url: "https://docs.google.com/document/d/1IkAIqF_eUUcv6kEE-iaFSzJAzIDdiRBt6d2umrKzC9A/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lucas Satiro, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira]
absent: [Eduardo Costa, Gabriela Marques, Gustavo Bertolino, Lilian Celeguim, Luccas Speranzini, Luiz Miguel Marques, Marcelo Rodrigues (Marcelinho), Renato Filippelli, Silvio Luiz Gualberto Junior, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-30_novo-ae-credito-e-risco/gemini-umrKzC9A.md
raw_id: reu-2026-06-30-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

A reunião abordou a remoção de filtros de elegibilidade para aumentar leads e priorizou a política de débitos.

**Revisão filtros de elegibilidade**
A equipe identificou que o bloqueio de novas contas limitava o acesso de 80% dos usuários. Foi decidido remover esta trava para ampliar o fluxo de leads.

**Ajustes em políticas e preços**
O grupo discutiu a unificação de regras de isenção de vistoria no motor. Os participantes alinharam a necessidade de ajustar limites de saída para atender à área comercial.

**Definição de prioridades estratégicas**
As prioridades foram reordenadas para focar em débitos e políticas. A integração entre sistemas legados e novos foi pautada para um alinhamento técnico posterior.

## Detalhes

- **Conversa inicial sobre futebol**: Os participantes iniciaram a reunião discutindo informalmente o desempenho de seleções em competições de futebol, incluindo os resultados da Noruega e da Costa do Marfim, além da eliminação da Alemanha e o desempenho do Japão.
  - **Agenda e objetivos da reunião**: Tatiana Nogueira definiu a pauta do dia, focando na discussão sobre filtros de elegibilidade na nova arquitetura, na política de débitos veiculares e na definição de prioridades para o time de motores, visando alinhar datas e a capacidade de execução.
  - **Análise dos filtros de elegibilidade**: O grupo revisou o fluxo de regras de elegibilidade da nova arquitetura. Gustavo De Paschoa Nolasco De Castro explicou que o filtro "nova conta" (new account) foi implementado originalmente para prever clientes mais propensos a evoluir para a nova arquitetura, utilizando regras gratuitas similares às do perfil ouro.
  - **Detalhamento do filtro "nova conta"**: Fernando Guimaraes De Andrade Ferreira Dos Santos compartilhou a lista de 12 regras utilizadas para elegibilidade, confirmando que o filtro de "nova conta" atua como uma barreira importante. Renan Santos destacou, com base em análise de dados do Datadog, que este filtro é um dos principais responsáveis pela baixa elegibilidade na nova esteira, bloqueando quase 80% dos usuários.
  - **Racional técnico da barreira de "nova conta"**: Ronaldo Dias esclareceu que a trava foi inserida devido a preocupações com o fluxo de senha de uso único (OTP) na nova esteira. Como a solução atual não oferece um fluxo de recuperação de conta na web, a equipe temia que usuários sem acesso aos dados de autenticação ficassem bloqueados, sendo obrigados a utilizar o aplicativo.
  - **Discussão sobre soluções para o fluxo de autenticação**: A equipe debateu alternativas para mitigar os bloqueios, como mascarar e-mails, inserir links diretos para o aplicativo para recuperação de contas ou, idealmente, remover a trava e monitorar o impacto. Ronaldo Dias sugeriu consultar a equipe de benefícios sobre como lidaram com desafios similares de autenticação.
  - **Riscos de remoção da trava de elegibilidade**: Renan Santos e Lucas Satiro discutiram os riscos de remover o filtro, especificamente a possibilidade de leads com propostas ativas em duas esteiras simultâneas (antiga e nova) e a geração de leads de reposição (topup) indevidos. Eles concluíram que o risco é gerenciável, pois a política de pré-aprovação (PQ) já atua como uma barreira natural.
  - **Consenso sobre a alteração do filtro**: A equipe decidiu remover a trava de "nova conta" para aumentar a volumetria de leads na nova esteira. Gustavo De Paschoa Nolasco De Castro se comprometeu a incluir essa alteração como a nona iniciativa no plano de trabalho da equipe.
  - **Previsão de impacto e monitoramento**: Renan Santos estimou que a mudança deve resultar em um acréscimo de aproximadamente 700 a 800 leads elegíveis para a nova esteira. A equipe concordou em monitorar o aumento de quedas no fluxo de OTP para identificar se usuários realmente encontram dificuldades de acesso, utilizando dados de aquisição para identificar perfis de retorno.
  - **Mecanismos de controle e implementação**: Eduardo Maçan questionou a existência de chaves de funcionalidade (feature toggles) para reverter a mudança, caso necessário. Ronaldo Dias e Gustavo De Paschoa Nolasco De Castro confirmaram que, embora o controle atual seja feito via regra no motor, eles podem utilizar variáveis globais para controlar a elegibilidade sem a necessidade de uma nova implementação complexa.
  - **Priorização de outputs e limites de crédito**: A equipe passou para a lista de prioridades, discutindo a migração de prefixos de "output" para "output limiters". Marcelo Lucio Onofre Nogueira explicou que o problema central não é a política, mas o fato de a precificação estar ocorrendo via proposta em vez de obter o retorno direto da política, o que exige ajustes.
  - **Estratégia para isenção e documentoscopia**: O grupo analisou a isenção de documentoscopia e vistoria. Embora Ronaldo Dias tenha notado que melhorias aqui podem alavancar a conversão, a equipe decidiu priorizar outras demandas mais críticas no momento, mantendo essa iniciativa para uma fase posterior.
  - **Validação do motor de preços**: A equipe discutiu a necessidade de testes mais robustos para o retorno das taxas de juros pelo motor. Marcelo Lucio Onofre Nogueira enfatizou que os testes atuais são apenas de código (mock) e que é necessário validar o consumo real dos dados do driver em ambiente de homologação.
  - **Política de débitos veiculares e unificação**: Felipe Lopes Cuore sugeriu unificar as regras de isenção de vistoria e residência diretamente no motor, visando reduzir problemas de tempo limite (timeout) e facilitar a configuração de novos perfis. A equipe concordou que essa unificação é positiva para a experiência do cliente.
  - **Alinhamento do fluxo de pagamentos de débitos**: Tatiana Nogueira e Fernando Guimaraes De Andrade Ferreira Dos Santos alinharam que o motor retornará quatro campos específicos de débitos (multas, IPVA, licenciamento, etc.) para o time de formalização. Foi confirmado que o sistema permite apresentar esses valores detalhados na tela do cliente, em vez de apenas um valor somado, dependendo da configuração das variáveis de decisão.
  - **Definição de Padrão para Outputs no PRIM/MDO**: Marcelo Lucio Onofre Nogueira propôs um padrão para os outputs do sistema, diferenciando o que deve ser exibido em tela do que pode ser recuperado posteriormente da política. Embora Rodrigo Silva De Carvalho e Tatiana Nogueira tenham debatido se isso deveria entrar na primeira versão ou na V2, Felipe Lopes Cuore destacou que a equipe comercial demanda essa informação. O consenso foi que o time de motores deve deixar a funcionalidade preparada para a equipe de VSP agora, enquanto a experiência do cliente será tratada como uma evolução futura para evitar aumento desnecessário de escopo.
  - **Priorização de Iniciativas**: Tatiana Nogueira apresentou a lista de prioridades para o time, incluindo débitos (já em andamento), alterações na política de Top e First Loan, e a expansão de elegibilidade. Gustavo De Paschoa Nolasco De Castro pontuou a possibilidade de inverter a ordem das demandas de política e elegibilidade, dado que a solicitação de "new account" é simples e rápida de implementar, o que foi aceito pela equipe.
  - **Esclarecimento sobre Mapeamento de Inputs e Outputs**: Fernando Guimaraes De Andrade Ferreira Dos Santos solicitou uma definição sobre o item de "mapeamento de inputs e outputs" incluído na lista de prioridades. Gustavo De Paschoa Nolasco De Castro esclareceu que se trata de uma atividade já realizada anteriormente e que necessita apenas de uma atualização no rastreador (tracker).
  - **Elegibilidade do Top e Integração de Esteiras**: Rodrigo Silva De Carvalho questionou se a elegibilidade discutida contemplava tanto a esteira nova quanto a antiga. Marcelo Lucio Onofre Nogueira explicou que o Top legado possui políticas diferentes que não verificam os mesmos atributos (como CCB mãe e garantidor) que a nova política. A equipe concluiu que é necessário agendar uma reunião com o time de TEGA para definir se haverá um ajuste na política legado ou se o sistema passará a utilizar a nova política como fonte única, evitando redirecionamentos incorretos.
  - **Discussão sobre Molicar e Documentoscopia**: Felipe Lopes Cuore trouxe à pauta problemas com a reanálise da Molicar para veículos que não sofreram alterações e a necessidade de incluir a análise de documentoscopia para o TopAP, similar ao que foi feito para o First Loan. Devido ao esgotamento do tempo da reunião, o grupo decidiu postergar a discussão desses temas para um fórum separado.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=W1Mf7_sF3TmMNGdmPwrQDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
