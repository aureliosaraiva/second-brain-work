---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-27
datetime_madrid: "2026-03-27 15:21"
datetime_brt: "2026-03-27 11:21"
source: gemini-meet-notes
drive_id: 1yQpel4afq4cwmmKwNi0Z_LonWVmt62_bx0HSx8hp80c
drive_url: "https://docs.google.com/document/d/1yQpel4afq4cwmmKwNi0Z_LonWVmt62_bx0HSx8hp80c/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Erika Miwa Takahama]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-27_daily-cj-tools-backoffice-platform-squad/gemini-Sx8hp80c.md
raw_id: reu-2026-03-27-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Revisão de tarefas e status com foco em migração de MDOs e desativação de 3 aplicações.

**Refinamento e Status de MDOs**
O refinamento de tarefas está em andamento, visando a entrega até o dia 6, com a Naionara finalizando o teste completo do MDO de closing lo. A migração dos MDOs está quase completa, com Green Care adiado para o Q2, e foi definido o plano de desativação gradual de 3 aplicações antigas.

**Problemas de Acesso e Visualizador**
O problema com o Lang Flow para acesso ao Confluence foi identificado, e a equipe de machine learning precisa recriar chaves API para viabilizar testes de ponta a ponta. O desenvolvimento do visualizador de proposta inclui a implementação do acordeão na página de busca, começando com auto equity e adaptando-o para cada produto.

**Escopo e Priorização de Entrega**
Devido ao aumento do escopo e complexidade, a equipe decidiu apresentar uma nova data de entrega na segunda ou terça-feira, já que a data inicial do dia 6 é inviável. A prioridade de entrega para a versão 1 é a busca da LAP, seguida pelo resumo superior com dados e status.

## Detalhes

- **Refinamento de tarefas e status atual**: A equipe discutiu o ritmo do refinamento de tarefas, que estava sendo considerado lento devido ao tamanho da demanda inicial. Kauan Takeda mencionou que o refinamento ainda estava em andamento, na metade ou um pouco mais da metade, e que a data de entrega esperada é dia 6. Naionara Ramos De Maceda relatou ter finalizado a parte de \*closing lo\* e estava testando o MDO completamente, verificando se tudo estava em ordem.
  - **Status da migração de MDOs e desativação de aplicações**: Tulio Coelho Lemos Freitas perguntou sobre a migração de MDOs, notando que faltava apenas o de \*home equity\*, enquanto o de \*Green Care\* já havia sido tratado. Naionara Ramos De Maceda esclareceu que o \*Green Care\* seria o próximo e que ele seria adiado para o Q2. A equipe identificou a necessidade de mapear o acesso e desativar gradualmente três aplicações antigas, o que inclui desativar a URL antiga do \*service\* para forçar o uso do MDO no \*backoffice\*, desativar o próximo MDO de \*auto equity\* e, por fim, o de \*home\*.
  - **\*\*Definição e mapeamento de \*Green Care\*\*\***: Kauan Takeda perguntou sobre o significado de \*Green Care\*, e Naionara Ramos De Maceda explicou que, segundo o Git, é um sistema usado para contatar clientes devedores. Eduardo Alves Leonardo complementou que o \*Green Care\* era usado para o consignado antigo e que eles precisaram acessá-lo para a entrega de \*crossell\* em \*home\*, para verificar informações que ainda não haviam migrado para o \*service\*.
  - **Atualização sobre o acesso ao Confluence via Lang Flow**: Eduardo Alves Leonardo informou que o problema com o Lang Flow para acessar o Confluence foi identificado. O problema estava relacionado à criação das chaves de API pelo pessoal de \*machine learning\*, que precisarão recriar algumas coisas e repassar a eles. Eduardo Alves Leonardo sinalizou que o restante do fluxo está pronto e que eles precisariam aguardar a criação de novas variáveis de ambiente para o projeto para testar a solução de ponta a ponta.
  - **Desenvolvimento e refinamento do visualizador de proposta**: Kauan Takeda atualizou sobre a implementação do acordeão na página de busca, adaptando-o para ser diferente para cada produto, começando com \*auto equity\*. Eles refinariam a melhor estratégia para criar uma versão para cada produto. A primeira parte do visualizador de proposta, que inclui a página de visualização e o \*header\*, também foi refinada.
  - **Revisão da data de entrega e alinhamento de escopo**: Tulio Coelho Lemos Freitas abordou o escopo da demanda, lembrando que a data acordada com os \*stakeholders\* para a primeira versão é dia 6. No entanto, devido à demanda de última hora e ao aumento do escopo, eles podem negociar essa data. Tulio Coelho Lemos Freitas solicitou que a equipe informasse o quanto antes se não fosse possível entregar 100% até o dia 6, sugerindo uma entrega parcial de 70% na data e o restante no dia 17.
  - **Priorização das entregas para o dia 6**: Kauan Takeda questionou o que seria mais importante entregar caso fosse necessário fatiar o escopo. Tulio Coelho Lemos Freitas listou o que está acordado para 06/04: a busca da LAP por CPF, o resumo superior com dados e status, a aba de detalhes da proposta e a aba de histórico das LAEPs. Tulio Coelho Lemos Freitas indicou que a prioridade é a busca da LAP, seguida pelo resumo superior/status e detalhes da proposta, sugerindo que o histórico seria a primeira parte a ser considerada para adiamento, se necessário.
  - **Definição de nova data para refinamento completo**: Eduardo Alves Leonardo expressou insegurança em relação ao prazo, citando que a próxima sexta-feira seria feriado e que teriam apenas cerca de quatro dias e meio para finalizar o refinamento e entregar. A equipe concordou em reservar mais tempo no dia atual para o refinamento e se comprometeu a apresentar uma data mais plausível para as entregas na segunda-feira, no máximo na terça-feira. Tulio Coelho Lemos Freitas enfatizou a necessidade de comunicar as dúvidas e complexidades ao André ou Aurélio, para que os \*stakeholders\* sejam alinhados com antecedência.

## Próximos passos

- Kauan Takeda, Naionara Ramos De Maceda, e Eduardo Alves Leonardo farão o refinamento detalhado do bloco de tarefas, e passarão datas mais plausíveis para Tulio Coelho Lemos Freitas e Aurélio até no máximo terça-feira.
  - Kauan Takeda, Naionara Ramos De Maceda, e Eduardo Alves Leonardo, enquanto estiverem refinando e surgirem dúvidas, devem levantar a mão para o André primeiro, e para o Aurélio também.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=LmPdy9PlLgKiOhujqfYfDxIPOAIIigIgABgFCA&detailid=standa
