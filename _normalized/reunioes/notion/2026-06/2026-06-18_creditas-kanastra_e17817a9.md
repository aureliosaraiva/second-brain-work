---
title: Creditas <> Kanastra
date: 2026-06-18
datetime_madrid: "2026-06-18 18:33"
datetime_brt: "2026-06-18 13:33"
source: notion-meeting-notes
notion_page_id: 383ed3be185b81f4b8e5f46fe17817a9
notion_url: "https://app.notion.com/p/383ed3be185b81f4b8e5f46fe17817a9"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 1931
raw: _raw/reunioes/2026-06-18_creditas-kanastra/notion-e17817a9.md
raw_id: reu-2026-06-18-creditas-kanastra
---

# Creditas <> Kanastra

## Resumo

### Tarefas
- [ ] Kanastra gerar e enviar credenciais de autenticação para ambiente de testes (fundo 2 ou 4)
- [ ] Kanastra compartilhar Miro com fluxos de negócio e tecnologia (criado com Margulhos e Rafael)
- [ ] Agendar reuniões de alinhamento a cada duas semanas
### Progresso
- **Revisão da documentação da API Kanastra**: Documentação foi acessada e avaliada como completa, permitindo processo de cessão em lote
- **Fase de discovery**: Mapeamento do funcionamento da API da Kanastra e dos requisitos para automação do processo
- **Definição do novo fluxo**: Transição do processo manual atual (1-2 cessões por dia) para processo automatizado com múltiplos lotes ao longo do dia
- **Validação de capacidade operacional**: Confirmado que múltiplas cessões por dia não geram sobrecarga operacional do lado da Kanastra
- **Nova API de baixas em lote**: Kanastra já oferece possibilidade de enviar baixas de parcelas em lotes, não mais individualmente
### Bloqueios
- **API de sincronização pendente**: Necessidade de API para consultar quais títulos estão elegíveis para cessão em tempo real, evitando divergências; está no roadmap do projeto de 90 dias da Kanastra mas sem prazo definido
- **Divergência de valores entre sistemas**: Renegociações feitas na Creditas podem não estar refletidas no SERPRO, causando invalidação de cessões inteiras; solução proposta é validação prévia dos contratos antes da cessão
- **Sincronização de baixas de parcelas**: Necessidade de aguardar retorno de sucesso de múltiplos sistemas (TechHub e SERC) antes de considerar uma operação como concluída
- **Processo de assinaturas**: Cada cessão envolve assinaturas e pagamentos; necessário considerar impacto da automação do processo de assinatura
- **Timing de atualização**: Possibilidade de dessincronia quando cliente paga próximo ao horário de cessão e sistemas externos ainda não estão atualizados
- **Integração com múltiplos operadores**: Além da Kanastra, há outros operadores para integrar

## Transcrição

Palačinky mě zase očkupe.
O Margolini falou que talvez não consiga entrar. Mas eu acho que a gente pode conversar aqui. Não sei se vocês tinham algum outro tema que não fosse esse. Eventualmente preencher alguma dúvida aqui nesse sentido, tá Aurélio? E aí pensando de fato nessa frente de integrações de vocês com a gente baseada no que a gente tem aí de documentação.
Perfeito. Eu tenho olhado a documentação de vocês, consegui acessar o Open API. Até por sinal, foi a primeira vez que eu vi um OpenAPI em formato binário. Sendo divulgado no Chrome com o editor hexadecimal direto no navegador. Aí ficou técnico demais pra mim.
Mas isso é bom ou ruim? É diferente, porque seria mais fácil eu ter um arquivo em texto. Mas ele veio de outro formato e isso não é comum. Inclusive foi a primeira vez que eu vi isso aí em muitos anos. Bom, eu dei uma olhada na documentação de vocês ali e eu vi que ela tá bem completa.
Basicamente, pelo que eu entendi, a gente consegue fazer todo o processo de sessão em lote. Então, Silvio, como que a gente estava pensando em fazer aqui, tá? Então consegui pegar uma grande quantidade de contratos e com frequência a gente fazer o processo de cessão.
Diferente hoje que é um processo manual, né? Gera todo o processo e acaba que ocorre uma ou duas vezes no dia. É um processo bem manual. Pelo que eu vi na API de vocês, existe a possibilidade, né? Ele vão fazer o processo de sessão ao longo do dia em quantidades menores.
Em quantidades menores e com mais frequência ao longo do dia. E aí eu queria ver com vocês como esse processo funciona do lado de vocês. Isso é uma prática? Eu queria entender como funcionaria isso no operacional no dia a dia. Gerando, por exemplo, 30 solicitações...
Se você fizer várias sessões ao longo do dia? O time faz uma quantidade menor de sessões durante o dia, com um volume muito maior. Beleza, chega o arquivo lá no Kinab para ser avaliado. Ok, isso é um processo, existe toda uma validação do Kinapa por trás.
Minha dúvida é: se eu utilizar o serviço de API de vocês para fazer lote de sessão durante uma quantidade de vezes muito maior durante o dia? Se isso vai gerar uma carga operacional do lado de vocês. A princípio não tem problema não, tem que estar muito alinhado com a questão de negócios do lado de vocês.
Então vão fazendo lotes de 15 em 15, 100 em 100, 1000 em 1000. dentro da janela de sessão, das nove da manhã até umas cinco da tarde. Eu não conversei com eles ainda, né? Então, muito provavelmente eles vão dizer quantas sessões vão fazer por dia, né?
Eu tô pensando aqui que a gente pode tentar pegar aqui do teu lado. Hoje a gente faz umas duas sessões por dia, certo? Não acreditas? Sim, se eu não me engano, acho que é feita uma de manhã e outra tarde, né? Cara, eu acho que depende do fundo, viu? Eu já dei uma olhada esses tempos atrás pra gente estar vendo essa integração que a gente está fazendo com a certificadora junto com o Fábio ali.
O fundo que já fez nove num dia. Na minha cabeça, é melhor para a gente identificar erros. Acho que o que vale de input aqui é que cada sessão envolve assinaturas e envolve pagamento. Estamos olhando para esse cenário de automatizar o processo de assinatura.
Se eu fizesse quantas sessões por dia, eu vou sobrecarregar a pessoa aqui. Exato.
Aí tem outro ponto sobre a baixa de parcela. E também não está claro se está tudo bem se eu ficar fazendo baixa de parcela ao longo do dia inteiro? Teoricamente, eu poderia simplesmente fazer um baixo automaticamente. Isso é tranquilo também, existem contramedidas. Estou tentando avaliar impactos aqui.
Hoje vocês conseguem nessa nova API enviar lotes de baixos também. Antes não, era individual. Dá para vocês organizarem lotes da maneira que for mais interessante. A gente tem fundos, por exemplo, que tem conciliação ativa. A gente recebe esse disparo e concilia aqui do nosso lado. Isso acontece ao longo do dia, aí fundos com débito automático também já dispara pra gente, abaixa...
Perfeito. E como é que vocês tratam hoje, por exemplo, o envio de informação com divergência de valores? Isso acontece bastante frequência, algum desconto que foi feito? Isso é um ponto que o time lida com bastante problema. Na sessão, tudo que é invalidado a gente envia um retorno para o webhook, seja por critério de elegibilidade, seja por divergência no lastro.
Nas baixas, isso vai acontecer no momento da conciliação.
Tem TED, que é venda de ativo, que é conciliação manual aqui do meu lado, eu faço diário, e tem os pagamentos ali que é automático. No momento da conciliação vai deixar o pendente abaixo. Aurelio, deixa eu só entender uma coisa que você começou a falar sobre as motivações.
Ocorre que a parcela que tem que ser dada baixa é de 200 reais. E a gente reportou que o cliente pagou só cinquenta reais. Acabou fazendo algum tipo de negociação com o cliente, ou fez alguma outra ação e simplesmente demos um desconto. desse processo.
Ocorre, por exemplo, chegar consignado? Por exemplo, a gente não consegue cobrar porque não tem margem disponível do cliente. Tá, mas aí vamos na derivada do que é isso. O que chega de volume a menor na teoria deveria ser o suficiente para eu tirar aquela parcela como um todo, certo? Aí eu entendo, eu não sei, mas deveria passar por renegociação isso, né, antes da gente fazer uma baixa total.
A gente tá literalmente mudando uma condição do título, que é o valor dele. Faz sentido? Aí você dá uma baixa total a menor. O Gainon, tu já pegou uma coisa assim aqui no caso deles?
Tem vários tipos de baixa, Dani. Tem sim baixa menor, tem baixa maior. Você compra hoje ele a um real, amanhã ele vale dois, você vai vender a dois. Mas em caso dessas renegociações que o Aurélio comentou, então tipo, eu tenho um título que ele vale 10, só que o time da Creditas aceitou que vai receber só 7?
É, aqui sai o mesmo valor que entra dos nossos títulos. Se os novos vão entrar a R\$7, os antigos têm que ser baixados a R\$7. O net tem que ser zero. A única comunicação que eu vou receber nesse título que vale 10 é uma baixa total de sete. Isso, passa.
E muitas vezes existe um fluxo grande de mensagens para justificar aquela parcela. parece que está rolando uma divergência de valores no arquivo do Kinab, mas na verdade não é. Houve uma negociação e acaba invalidando a sessão inteira? Eu entendi seu ponto, isso é mais sobre a ordem dos fatores aqui.
Quando cai uma sessão inteira e tem que enviar uma nova só com os valores que batem. com o que a gente vai ofertar na CRC. Mas ela não refletiu no sistema da Serk. Então nosso estoque, que é o que vocês consomem, esse cara vai estar valendo R\$10,00 e ele deveria estar valendo R\$7,00.
Ele foi renegociado, mas na SERPRO ele ainda vale 10. A oferta ele é a 10 e não a 7, por isso que dá divergência de valor. Nesse retorno de sucesso, eu entendo que você tem que receber o sucesso de que processou no TechHub. Mais um retorno da Cerq aqui pra você garantir que essa requisição bateu nas três pontas e nas três tá validada. Aí sim você considera do seu lado como um caso de sucesso.
Mas que tipo de processo a gente consegue? Do nosso lado está sete, mas lá está dez. Isso gera um problema de ter que refazer o processo por causa dessa divergência. Se você não receber o retorno de sucesso da SERC, que a gente deveria enviar também? Você não deveria estar tentando ceder esse contrato. Ele não seria um contrato elegível a ser cedido, porque ele ainda tem uma renegociação pendente.
No fluxo de venda de ativo, a gente definiu com o Margulhos, a gente vai colocar uma etapa de validação do contrato. A gente vai validar aqui e vai te retornar. Noventa e nove está validade, mas esse um contrato que você me enviou não está validade. A gente invalida ele, te retorna isso via webhook e segue com a sessão, a sessão não cai, tá? Ela segue com os outros noventa e nove.
Entendi, deixa ver então.
Vamos supor que eu precise fazer uma sessão de um contrato, por exemplo, às 10 horas. Às nove e meia da manhã o cliente pagou, e eu comuniquei vocês ali. Pode ser que a SERP não esteja atualizada ainda.
Na verdade se eu tive uma baixa parcela, então eu tenho que esperar o retorno de todos os sinais. Isso é uma dor muito grande que a gente tem hoje. tanto de reservas baixas, a gente recebe o processo de geros no arquivo e o time não tem o controle desse processo, ou seja.
Hoje dentro do nosso processo atual.
Do lado de vocês já melhorou o fluxo um pouco. Vocês já estão fazendo uma pré-seleção dos contratos aí. Mas o volume de contratos que estão não elegíveis vai aumentando com as pendências, entendeu? Mas hoje já é feita uma pré-seleção. Então hoje, cara, eu tenho certeza que vai dar certo.
E tenta resolver e descobrir uma fórmula mágica para pegar os contratos. Para manter isso sincronizado, a gente consegue gerar os lotes somente com aquilo que é viável naquele momento.
Desculpa, o que você vai ter que chamar aí na API? Perfeito. Nisso a gente vai ter que ter devolvido para ele. Os títulos que podem ser baixados.
Pode ser cedido, né, o que você quis dizer?
São tirados do estoque daquele fundo, tá bom.
Essa API aí para a gente saber a sincronização? Isso é uma coisa que está na nossa tarefa aqui desse projeto que a gente está montando de 90 dias. Espero que não, mas eu não sei te dar um prazo ao certo. Eu acho que assim, em termos desses pontos aí, eu tirei bastante dúvida nesse cenário aqui para saber como é que eu ia seguir internamente.
Eu não sei como é que eu faço para pegar uma autenticação de vocês. A gente gera aqui e manda pra vocês. Tem preferência de algum fundo? Vamos fazer do dois ou do quatro? A gente tinha montado um miro junto com o Margulhes e com o Rafael, ele ainda tem uma visão mais de negócios e em algum momento isso vai entrar em tecnologia. Se quiser a gente compartilha com você também.
Você tem um pouco mais de clareza do que a gente pensou em fluxos. Está bom, pode ser. Beleza? Eu queria só pra gente estar alinhado aqui, Aurélio. desse passo que a gente tá dando aqui até a nossa reunião, eventualmente pra gente trazendo eventuais...
Pode ser. Talvez a cada duas semanas seja mais interessante. Porque assim, no momento eu estou apenas mapeando... Isso é discovery no vocabulário de tech? Estamos tentando entender o que precisa ser feito. Olhando como o serviço de vocês funciona. E para fazer o processo automatizado. Só que além disso tem que pensar que não só vocês, tem outros operadores aqui para integrar também.
Beleza, né? Perfeito.
Fechou então. E aí a gente vê a parte de autenticação.
Valeu, pessoal.
