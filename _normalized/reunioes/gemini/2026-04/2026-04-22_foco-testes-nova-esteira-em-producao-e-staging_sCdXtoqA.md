---
title: "Foco: Testes nova esteira em produção e staging"
date: 2026-04-22
datetime_madrid: "2026-04-22 19:08"
datetime_brt: "2026-04-22 14:08"
source: gemini-meet-notes
drive_id: 111FImIqO8jYB07F1TqSrLJp1Bb4cZGks0mqsCdXtoqA
drive_url: "https://docs.google.com/document/d/111FImIqO8jYB07F1TqSrLJp1Bb4cZGks0mqsCdXtoqA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Henrique Luiz Sousa, Maicon Barbosa Fiuza, Marcelo Rodrigues (Marcelinho), Mariana Munari Sampaio, Mateus Alcova, Natan Rodrigues De Oliveira, Renan Santos, Renata Dias Batista, Renato Filippelli, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-22_foco-testes-nova-esteira-em-producao-e-staging/gemini-sCdXtoqA.md
raw_id: reu-2026-04-22-foco-testes-nova-esteira-em-producao-e-staging-2
---

# Foco: Testes nova esteira em produção e staging

## Resumo

O diagnóstico de mau funcionamento do motor Mareia priorizou o teste de campo para gravação de parâmetros, com o uso de Worktree do Git facilitando o trabalho em repositórios, enquanto se alinhava a política de renda e estratégias para versões de assets.

**Diagnóstico do Sensor de Fase**
Foi considerado improvável que o sensor de fase seja a causa das oscilações de marcha lenta do Mareia, sugerindo que ele seja desconectado após o motor ligar para teste. A equipe decidiu que a melhor forma de diagnosticar o problema é agendar um sábado para gravação de parâmetros em campo, identificando os valores que causam o mau desempenho do carro.

**Alinhamento de Renda e Assets**
A política de renda foi considerada resolvida, focando no uso do valor máximo, mas a importância do pricing para o cliente permanece em dúvida. Para gerenciar as versões V0 e V1 dos assets, foi sugerido que o próprio asset resolva a busca entre versões, apesar da complexidade das diferenças nos esquemas de dados.

**Uso de Worktree e Cloud**
A funcionalidade Worktree do Git foi destacada como a solução para trabalhar com múltiplos terminais no mesmo repositório, criando cópias isoladas para cada branch. Notou-se dificuldade em utilizar mais de 50% da licença Pro Max do Cloud, que permite até 20 execuções simultâneas.

## Detalhes

- **Discussão sobre Sensor de Fase em Motores (Mareia)**: Renato Filippelli expressou ser muito improvável que o sensor de fase atrapalhe o funcionamento do motor de um Mareia, baseando-se em sua experiência. Ele esclareceu que o motor só precisa da informação de fase para a ignição e injeção de combustível no momento de ligar, e sugere que, após o carro ligar, o conector do sensor pode ser removido para teste, especialmente se o carro estiver apresentando mau comportamento. O problema atual parece estar relacionado a falhas e oscilações na marcha lenta, que se tornam mais frequentes em paradas no semáforo quando o motor está quente, causando "soquinhos" no carro.
  - **Proposta para Diagnóstico em Campo (Mareia)**: Para diagnosticar o problema do motor de forma mais aprofundada, foi sugerido marcar um dia, idealmente um sábado, para ir à rua com o carro e gravar parâmetros desde o momento em que o carro está funcionando bem até que comece a piorar. O objetivo é identificar quais parâmetros e sensores estão fora do padrão quando o carro está com mau desempenho, embora se reconheça que o Mareia não oferece muitos sensores para coleta de dados.
  - **Dúvidas sobre Análise de Log e Esteira de Documentoscopia**: Renan Santos questionou como identificar se um \*trace\* de documentoscopia em um log específico foi gerado pela "esteira nova", mencionando o link de um trace. Renato Filippelli explicou que a identificação foi feita pelo filtro da "lap" utilizada, sendo que essa lap pertencia à estrutura "não esteira".
  - **Utilização de Licença Pro Max do Cloud e Work Trees do Git**: Aurelio Saraiva compartilhou que, apesar de possuir uma licença Pro Max do Cloud, que permite 20 execuções, está sendo difícil atingir 50% de uso, mesmo rodando cinco terminais abertos processando tarefas por uma hora e meia. Para trabalhar com múltiplos terminais no mesmo repositório sem conflitos de \*branch\*, é utilizada a funcionalidade \*Worktree\* do Git, que cria uma cópia isolada do projeto em outra pasta para cada \*branch\*, garantindo que as sessões sejam isoladas. Aurelio Saraiva afirmou que prefere gerenciar manualmente a criação da \*branch\* a partir da \*master\*, em vez de deixar o agente do Code ou Cloud fazer isso automaticamente.
  - **Alinhamento de Agendas e Política de Renda**: Renan Santos alinhou que foram marcadas duas reuniões separadas: uma sobre a política de "renda" e outra para discutir a parte de V0/V1 do \*asset\*. Sobre a política de renda, o assunto foi considerado resolvido, mas talvez haja necessidade de encurtar a reunião; o ponto é que a política não será usada por um bom tempo, e deve-se usar o valor máximo (\*max\*). A principal dúvida é entender por que o \*pricing\* é importante se o foco é sempre o valor máximo, que deveria ser a parcela selecionada pelo cliente.
  - **Estratégias para Resolução de Versões de Assets (V0, V1)**: Foi discutida a melhor forma de lidar com as versões V0 e V1 dos \*assets\* para evitar reimplementações em todos os sistemas, sugerindo que o próprio \*asset\* poderia resolver isso internamente. A sugestão é que, ao passar um ID, se a V1 não for encontrada, a V0 seja buscada, mas isso exigiria uma tradução ou reestruturação de formato, já que os esquemas são diferentes. Aurelio Saraiva sugeriu que um \*endpoint\* poderia buscar em ambas as versões, mesmo que o esquema retornado fosse diferente, o que só seria um risco se houvesse colisão de IDs.
  - **Desafios na Unificação de Esquemas V0 e V1 de Assets**: Ronaldo Dias e Aurelio Saraiva ponderaram que a diferença nos formatos de esquema entre V0 e V1 é o principal complicador, pois a V0 foi criada com uma estrutura de dados imatura, o que levou à criação de uma nova na V1. A unificação exigiria reformatação para não quebrar a interface ou a criação de um novo \*endpoint\* dedicado, como um \*history\*, para buscar a versão solicitada. Renato Filippelli notou que é indesejável que todos os consumidores tenham que tratar a complexidade de diferentes \*responses\*.
  - **Próximos Passos e Retorno de Férias de Henrique**: Renan Santos informou sobre as duas agendas separadas e mencionou que Mateus e Maicon foram incluídos nas discussões. A sala atual permanecerá aberta para dúvidas pontuais e a equipe se moveria para as outras agendas. Henrique Luiz Sousa, que retornou de férias no dia, foi atualizado sobre os planos e convidado a participar das outras salas ou a ficar na atual. Ronaldo Dias agradeceu o apoio da equipe, em especial no projeto \*Contrix\*, que ajudou a finalizar a emissão do contrato em \*stage\*.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=QRnEkCeCdNL9qfcmZ-zJDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
