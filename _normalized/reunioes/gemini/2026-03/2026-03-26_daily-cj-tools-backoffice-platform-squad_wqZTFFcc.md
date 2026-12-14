---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-26
datetime_madrid: "2026-03-26 15:20"
datetime_brt: "2026-03-26 11:20"
source: gemini-meet-notes
drive_id: 1k6apN4zTx1MJMbv9IU7nh53u-YXPSQewfe4wqZTFFcc
drive_url: "https://docs.google.com/document/d/1k6apN4zTx1MJMbv9IU7nh53u-YXPSQewfe4wqZTFFcc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-26_daily-cj-tools-backoffice-platform-squad/gemini-wqZTFFcc.md
raw_id: reu-2026-03-26-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão do progresso das tarefas de engenharia e debate sobre o design da nova interface de busca, com foco na inclusão de um dropdown de resultados e nos desafios de performance na recuperação de dados.

**Atualização das tarefas de engenharia**
Naionara finalizou o trabalho no Tfitas do Closing Lance e está em testes, enquanto Eduardo terminou o fluxo de Leng Flow, enfrentando um erro de “não autorizado” em testes locais da API.

**Nova interface de busca e dropdown**
A interface da página de busca está quase pronta, mas a necessidade de um dropdown na tabela de resultados para informações adicionais de Seguros foi acordada como padrão para o visualizador lab.

**Impacto na performance e padronização**
A nova estrutura de dados pode gerar até 30 chamadas adicionais à API, e a equipe precisa equilibrar o carregamento inicial rápido com chamadas secundárias; a busca principal para Seguros é por CPF, mas o alinhamento com ID deve ser padronizado entre as BUs.

## Detalhes

- **Comentários sobre a agenda do dia e compromissos pessoais**: Andre Da Silva Cardoso comentou sobre uma reunião de quatro horas marcada para a tarde e mencionou que seu cachorro passaria por uma cirurgia de hérnia no mesmo dia. A cirurgia é considerada tranquila, mas há um nervosismo inerente, já que o Corgi de 20 kg tem tido problemas para movimentar as patas traseiras. A conversa inicial também incluiu Tulio Coelho Lemos Freitas e Erika Miwa Takahama, que se juntaram para cumprimentar e comentar sobre a raça do cachorro.
  - **Atualizações sobre o progresso das tarefas de Naionara e Eduardo**: Naionara Ramos De Maceda terminou o trabalho no Tfitas do Closing Lance e está em fase de testes, planejando retornar ao MDO geral em seguida. Eduardo Alves Leonardo informou que o fluxo de Leng Flow está pronto, mas encontrou um erro de "não autorizado" ao acessar o Confluence durante os testes locais, e ele está aguardando atualizações da equipe de machine learning para resolver as configurações da API.
  - **Discussão sobre a interface de busca e a nova tabela de resultados**: Kauan Takeda finalizou o \*redeploy\* do \*back of platform\* e está quase terminando a interface da página de busca. Erika Miwa Takahama levantou a necessidade de incluir um \*dropdown\* na linha da tabela de resultados de busca para acomodar informações adicionais necessárias para a área de Seguros, permitindo diferenciar propostas do mesmo cliente. Embora Kauan Takeda tenha questionado o aumento de escopo e a especificidade dos dados para diferentes produtos, o consenso foi que a estrutura do \*dropdown\* se tornaria o padrão para o visualizador de \*lab\*.
  - **Questões técnicas sobre o carregamento de dados e impacto na performance**: Kauan Takeda expressou preocupação sobre o impacto técnico da nova estrutura, pois a inclusão dos dados detalhados para cada linha de busca poderia gerar até 30 chamadas adicionais à API na mesma página. Erika Miwa Takahama reconheceu o problema técnico, concordando que é preciso encontrar a melhor solução entre carregar tudo de uma vez, arriscando uma demora maior na busca, ou fazer chamadas adicionais a cada abertura do \*dropdown\*, que adicionaria um pequeno carregamento. A solução dependeria do tempo de resposta, mas o ideal seria evitar um carregamento lento inicial, mesmo que as informações específicas venham de \*endpoints\* diferentes da plataforma.
  - **Análise da busca por ID e CPF e necessidade de padronização**: Erika Miwa Takahama e Naionara Ramos De Maceda confirmaram que a busca principal para Seguros é por CPF, e que a equipe precisaria buscar por ID e CPF. Tulio Coelho Lemos Freitas sugeriu um alinhamento com Aurélio para garantir a padronização do campo de busca entre todas as BUs, apesar de Seguros atualmente não usar o ID LAP. Erika Miwa Takahama concordou que o ID é o principal campo de busca, conforme o Aurélio, mas ressaltou a dificuldade de reeducar os consultores de Seguros para usar o ID LAP, já que não o acessam em outros sistemas.
  - **Inclusão da coluna de status na tabela e arquitetura de dados**: Kauan Takeda questionou a inclusão da coluna de \*status\* na tabela, e Erika Miwa Takahama confirmou que a adicionaram como uma informação importante e disponível para todas as BUs. Kauan Takeda notou que o \*status\* também é recuperado de um \*endpoint\* diferente, reforçando o cenário em que múltiplas chamadas são necessárias, pois trazer todas as informações de uma vez geraria uma grande quantidade de dados desnecessários para o usuário.
  - **Posicionamento final sobre o projeto e compromissos futuros**: Andre Da Silva Cardoso informou que ele e Naionara Ramos De Maceda teriam uma reunião com a equipe da Zorro, e que a posição dele seria enfática de que a equipe não pode aumentar o escopo de trabalho no momento. Kauan Takeda concluiu que as mudanças foram entendidas e não são muito preocupantes.

## Próximos passos

- Erika Miwa Takahama irá fazer um double check com Aurélio para entender (1) qual deveria ser o campo de busca (ID, CPF, etc.), (2) qual é o dado mais pesquisado e (3) a quantidade de dados que vêm na busca por CPF (5 ou 50), enviando o resultado no canal se ele não responder durante a reunião.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rgH_mrFwKaix7owNRJRFDxIOOAIIigIgABgFCA&detailid=standa
