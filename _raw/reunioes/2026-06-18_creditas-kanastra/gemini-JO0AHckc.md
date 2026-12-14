# ð Observações  

 jun. 18, 2026

## Creditas \<\> Kanastra

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) <daniel.bastos@kanastra.com.br> <lucca.merola@kanastra.com.br> <thiago.caetano@kanastra.com.br>

Anexos [Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=MWxpbG9kcXYxZnNta3NkM3NwZW1rM2Y5aWUgZmFiaW8ubWFyZ3VsaWVzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?usp=drive_web&tab=t.hdmhuqn29puu) 

  
  

### Resumo

Revisão técnica da API e automação de fluxos operacionais com definição de periodicidade de acompanhamento quinzenal.  
  
**Integração e Automação API**  
A equipe avaliou a viabilidade de automatizar a cessão via lotes frequentes de API para aumentar a eficiência operacional. A infraestrutura confirmou suporte a processamento constante e conciliação automática.  
  
**Sincronização e Validação Dados**  
Implementação de validação individual de contratos permitirá descartar itens divergentes sem invalidar o lote completo. O projeto de sincronização está no escopo de 90 dias de desenvolvimento.  
  
**Próximos Passos Técnicos**  
Início da configuração do ambiente de testes com dados de autenticação para validações iniciais. Reuniões quinzenais foram estabelecidas para o acompanhamento do cronograma de desenvolvimento.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Definir prioridades: Alinhar com Sergio a estratégia de alocação de recursos e a ordem das tarefas de desenvolvimento.
  - \[Lucca Merola\] Enviar credenciais: Gerar e encaminhar os dados de acesso ao ambiente para os fundos selecionados.
  - \[Daniel Bastos\] Compartilhar Miro: Enviar o acesso ao quadro de desenho dos fluxos operacionais para o Aurélio.
  - \[Aurelio Saraiva, Daniel Bastos\] Agendar reuniões: Organizar encontros quinzenais para acompanhamento técnico das integrações.

  
  

### Detalhes

  - **Análise da Documentação da API**: Aurélio comentou ter revisado a documentação da API, considerando-a completa, embora tenha observado que a especificação OpenAPI estava em um formato binário, o que foi considerado atípico em comparação aos arquivos de texto convencionais ([00:01:22](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.corce76hm)).
  - **Proposta de Automatização do Processo de Cessão**: Aurélio questionou a viabilidade de alterar o fluxo atual de cessão, que é manual e realizado poucas vezes ao dia, para um modelo de lotes menores e mais frequentes ao longo do dia via API. Lucca confirmou que a prática é viável e utilizada por outros fundos, desde que a operação interna da Creditas esteja alinhada ao cronograma de desembolsos ([00:02:30](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.a9gf4p3w7w64)).
  - **Impacto Operacional e Assinaturas**: O grupo discutiu o potencial impacto de aumentar a frequência das sessões, especificamente sobre a carga de trabalho dos responsáveis pelas assinaturas. Aurélio mencionou que a Creditas está estudando a automatização do processo de assinatura para viabilizar um maior volume de sessões diárias sem sobrecarregar a equipe ([00:07:30](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.bbewed2ump7v)).
  - **Processamento de Baixas de Parcelas**: Aurélio verificou se o envio de lotes de baixa de parcelas ao longo do dia causaria sobrecarga operacional no lado da plataforma. Lucca esclareceu que a nova API suporta o recebimento frequente de lotes de baixa e que o sistema já lida com conciliação ativa, inclusive com retornos automáticos via webhooks ([00:08:57](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.w38qn8f0kim8)).
  - **Gestão de Divergências de Valores**: Foi discutido o problema recorrente de divergências de valores, causadas frequentemente por negociações ou cobranças judiciais que não são refletidas prontamente no sistema da CERC. Aurélio explicou que, atualmente, essas divergências resultam na invalidação de lotes inteiros de cessão ([00:10:03](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.jrcco0et7n3p)) ([00:12:15](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.1gc392ob4ma)).
  - **Sincronização entre Sistemas e Validação**: Thiago explicou que as divergências ocorrem porque o sistema da Creditas reflete a renegociação, enquanto o estoque na CERC ainda mantém o valor original. Para solucionar isso, a equipe está implementando uma etapa de validação onde o sistema lerá os contratos e comparará os dados com a CERC; contratos não validados serão descartados individualmente via webhook, permitindo que o restante do lote prossiga sem falhas ([00:16:19](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.kvi743ct62w0)).
  - **Otimização do Fluxo de Seleção de Contratos**: Aurélio destacou que o processo atual de seleção de contratos elegíveis é manual e complexo, envolvendo planilhas e consultas SQL. A equipe concordou que a automatização, através de notificações e sincronização com a CERC, permitirá que a Creditas gere lotes contendo apenas contratos viáveis, eliminando erros no momento do envio ([00:20:38](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.erf91vwcfcwx)).
  - **Prazo para Funcionalidade de Sincronização**: Daniel informou que a implementação de uma funcionalidade para garantir a sincronização de dados está incluída no escopo do projeto de 90 dias que está sendo desenvolvido em conjunto com a CERC, embora um prazo exato de entrega ainda não tenha sido definido ([00:22:32](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.nyl8p8yihy1u)).
  - **Configuração de Ambiente de Teste**: Lucca se comprometeu a gerar os dados de autenticação para que a Creditas possa iniciar os testes no ambiente da API, utilizando um fundo específico para as validações iniciais ([00:23:41](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.x75pqimv2t7r)).
  - **Compartilhamento de Documentação de Fluxos**: Daniel se prontificou a compartilhar o quadro Miro utilizado pela equipe, que mapeia os fluxos de negócios e as necessidades técnicas, para auxiliar Aurélio a compreender a visão futura da operação ([00:24:31](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.n8qrtqe03ul8)).
  - **Definição de Periodicidade de Reuniões**: Ficou acordado que as partes realizarão reuniões quinzenais para acompanhar o progresso do projeto. Aurélio indicou que este período é adequado, dado que o momento atual é de descoberta, mapeamento de processos e priorização de desenvolvimento ([00:25:26](https://docs.google.com/document/d/1FxygXPkceUh2bT7pPjsezJ5HVZwVX4Mx8WpJO0AHckc/edit?ouid=108913238464406425154#heading=h.mqckoojzsfua)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=cn2d3V982-iVqnOQKB-qDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 18, 2026

## Creditas \<\> Kanastra - Transcrição

### 00:00:13

  

**Daniel Bastos:** Fala Aurélio, tudo certo? E aí,

**Aurelio Saraiva:** Ah, tudo bom?

**Lucca Merola:** Fala pessoal, boa tarde.

**Daniel Bastos:** Mirola?

**Aurelio Saraiva:** Só só um pouquinho agora. E aí, pessoal?

**Thiago Caetano:** Fala tur.

**Aurelio Saraiva:** Desculpa aí, tava terminando de responder o negócio

**Daniel Bastos:** Tranquilo.

**Aurelio Saraiva:** aqui.

**Thiago Caetano:** Boa, velho.

**Aurelio Saraiva:** Beleza.

**Thiago Caetano:** Beleza.

**Aurelio Saraiva:** O Margol falou que talvez não consiga entrar, tá? ele ou ele vai chegar um atratado. Eh, mas eu acho que a gente pode conversar aqui que eu tenho alguma alguns pontos aqui do ponto de vista de técnico pra gente avançar na na discussão, tá?

**Daniel Bastos:** Так.

**Aurelio Saraiva:** Não sei se vocês têm algum outro tema que não fosse

**Daniel Bastos:** Não,

**Aurelio Saraiva:** isso,

**Daniel Bastos:** acho que o Margul tinha chamado mesmo o papo com a gente, eventualmente pra gente tirar alguma dúvida aqui nesse sentido, tá, Aurélio? E aí,

**Aurelio Saraiva:** tá?

**Daniel Bastos:** pensando de fato nessa frente de integrações de vocês com a gente, baseado no que a gente tem aí de documentação.

  
  

### 00:01:22

  

**Aurelio Saraiva:** Tá perfeito. Boa. Eh, eu dei uma olhada na documentação de vocês ali, tá? Eu consegui eh acessar lá o o Open PII, tá? Dela. E até por sinal, assim, foi a primeira vez que eu vi um Open Pi em eh em formato binário, sendo divulgado pelo pelo no Chrome com editor hexadecimal no no direto no navegador.

**Daniel Bastos:** Aí ficou técnico demais para mim

**Aurelio Saraiva:** É, então achei fi,

**Daniel Bastos:** já.

**Aurelio Saraiva:** foi estranho assim, mas assim, só comentando, mas foi foi engraçado assim. Eh, bom, assim, eu tive olhando documi.

**Thiago Caetano:** Mas esse isso é bom ou ruim, Aurélio? Desculpa te interrompo. Mas isso é bom ou ruim?

**Aurelio Saraiva:** Oi,

**Thiago Caetano:** Para quem não entende aqui?

**Aurelio Saraiva:** eu acho que, sei lá, eh, não, assim, não é nem bom nem ruim, né? É, é ruim porque é é diferente, né? Porque eh eh seria mais fácil eu ter um arquivo em

**Thiago Caetano:** diferente.

**Aurelio Saraiva:** texto, né?

  
  

### 00:02:30

  

**Aurelio Saraiva:** Mas ele veio de outro formato e o que não é bem não é comum, né? Inclusive, foi a primeira vez que eu vi isso aí em muitos anos.

**Thiago Caetano:** Beleza.

**Aurelio Saraiva:** Não, beleza, hein? Eh, bom, eu dei uma olhada na documentação de vocês ali, tá? E eu vi que, eh, cara, ela tá bem completa, tá? Eh, e basicamente, pelo que eu entendi, eh, a gente consegue fazer todo o processo de sessão ali, né? e basicamente em lote, né? Então assim, como que a gente tava pensando em em imaginando fazer aqui, tá? Eh, fazer o processo em alguns horários do dia, né? Então, conseguir pegar uma uma grande quantidade de contratos, né? E com frequência a gente fazer o processo de de sessão, né? É diferente hoje, que é processo manual, né? A gente vai lá, pega manualmente, o pessoal analisa o arquivo, né? gera todo o processo e acaba que ocorre uma ou duas vezes no dia, né? Eh, e é um processo bem bem manual, né?

  
  

### 00:03:37

  

**Aurelio Saraiva:** Então assim, eu pelo que eu vi na na IPA de vocês, existe a possibilidade, né, de eu fazer o processo de sessão ao longo do dia em múltiplas

**Lucca Merola:** อ

**Aurelio Saraiva:** formas diferentes menores, né, em quantidades menores e e com mais frequência ao longo do dia. Por exemplo, a cada meia hora eu posso simplesmente mandar um lote de contrato, né, e fazer o processo, né? E aí eu queria ver com vocês eh eh como que esse processo funciona do lado de vocês. Isso é uma prática, vocês eh não recomendam, isso gera problema do lado de vocês, né? Eh, eu queria entender o por como funcionaria isso no operacional no dia a dia, né? Porque pelo processo parece simples ali, né? Mas a gente não sei o que acontece por baixo ali, né? Que eu eu gerando, por exemplo, 30 solicitações de sessão,

**Lucca Merola:** É

**Aurelio Saraiva:** por solicitação de sessão,

**Lucca Merola:** bom,

**Aurelio Saraiva:** né?

**Lucca Merola:** pô, Aurélio, só não só não ficou claro. Você disse você fizer várias sessões ao longo do dia. Essa é a dúvida.

  
  

### 00:04:42

  

**Aurelio Saraiva:** Eh, vários lotes, né? Vários lotes de sessão, né? Não contrato individualmente, né? Mas vários lotes,

**Lucca Merola:** Aham.

**Aurelio Saraiva:** né? Porque hoje o que acontece, né? O time ele faz eh eh uma grande uma quantidade menor de sessões durante o dia, sabe? muito mais limitado, com um volume muito maior, tipo uma sessão às vezes 50 milhões, coisas assim, né? Eh, com a grande quantidade de contrato. E e beleza, esse chega o arquivo lá do KNAB, né, pro pro para ser avaliado e é feito o processo de sessão, tá? Eh, OK. Esse é um processo, tá? E aí eu tenho um, existe todo um uma validação do kinap trás, né? Eh, a minha dúvida é se eu utilizar IPI, o serviço de IPI de vocês para fazer lotes de sessão durante uma quantidade de vezes muito maior durante o dia, né? Se isso vai gerar uma carga operacional excessiva do lado de vocês ou se isso não é recomendado ou se ou se a gente poderia fazer esse processo, tá?

  
  

### 00:05:46

  

**Lucca Merola:** Boa.

**Aurelio Saraiva:** Então, em vez de eu dividir eh dois lotes de sessão de 50 milhões, né? Eu poderia fazer um lote de 1 milhão de de um lote de 1 milhão por vez, eh, distribuído ao longo do dia, eh, várias vezes,

**Lucca Merola:** Aham. Então não, a princípio não tem problema não,

**Aurelio Saraiva:** né?

**Lucca Merola:** tá? Aí tem que estar muito alinhado com a questão de negócios aí do lado de vocês, porque cada lote tem um desembolso único, né, separado ali. Então, pro pessoal entender como eles vão se organizar mediante ao desembolso,

**Aurelio Saraiva:** Uhum.

**Lucca Merola:** mas a gente tem fundos, por exemplo, que fazem sessão o dia inteiro, assim, vão fazendo lote de 15 em 15, 100 em 100, 1000 em 1000, vão enviando ao longo do dia dentro da janela de de sessão, né, ali das 9 da manhã até umas 5 4 da tarde. Então isso não é um problema pra gente,

**Aurelio Saraiva:** Uhum.

**Lucca Merola:** não. É só entender, casar tudo com operacional, né?

  
  

### 00:06:36

  

**Lucca Merola:** Tanto do lado de cá quanto do lado da Creditas.

**Aurelio Saraiva:** Não, tranquilo. Eh, eu não conversei com eles ainda, né? Eu tô olhando isso com uma possibilidade de de desbloquear, né, o fluxo aqui um pouco mais automatizado,

**Lucca Merola:** Aham.

**Aurelio Saraiva:** né? Então, muito provmente eles que vão dizer quantas sessões vão fazer por dia, né? Se é 10, 20, mas é algo que a gente gostaria que pudesse ser mais fluído aí, né, dentro do processo, né?

**Lucca Merola:** Aha.

**Aurelio Saraiva:** Mas se não gera uma carga operacional do lado de vocês, né?

**Daniel Bastos:** Eu tô eu tô pensando aqui,

**Aurelio Saraiva:** Eh, então parece OK, né?

**Daniel Bastos:** Gon. Eu acho que aqui tem um input legal que a gente pode tentar pegar aqui do teu lado. Hoje a gente faz umas duas sessões por dia, certo? Acreditas?

**Aurelio Saraiva:** Tem, se eu não me engano, acho que é feita uma de manhã e outra à tarde,

**Lucca Merola:** Cara, eu acho que depende do fundo, viu?

**Aurelio Saraiva:** né?

**Lucca Merola:** Eu já dei uma olhada esses tempos atrás que a gente tava vendo essa integração que a gente tá fazendo com a certificadora junto com o Fábio.

  
  

### 00:07:30

  

**Lucca Merola:** Ali tinha fundo que já fez nove num dia cinco, no dia da arquivo.

**Aurelio Saraiva:** Não, mas VIPI ou o processo de acreditos?

**Lucca Merola:** É arquivo, o fundo da Acredita.

**Aurelio Saraiva:** Ah, tá.

**Daniel Bastos:** E daí eu tô pensando o seguinte,

**Lucca Merola:** É.

**Daniel Bastos:** tipo, na minha cabeça, eu não sei se faz sentido a gente ter, sei lá, 100 sessões,

**Aurelio Saraiva:** Sì.

**Daniel Bastos:** mas talvez a gente dividir em algumas eh mais do que duas. É melhor pra gente identificar erros.

**Lucca Merola:** É,

**Daniel Bastos:** Me parece

**Lucca Merola:** o o acho que o que vale de input aqui é que cada sessão envolve assinaturas

**Daniel Bastos:** melhor.

**Lucca Merola:** e envolve o pagamento. Então assim, é o quão vai honerar os responsáveis de assinatura de ter que ficar assinando o termo o dia inteiro,

**Daniel Bastos:** É

**Lucca Merola:** né?

**Aurelio Saraiva:** Mhm.

**Lucca Merola:** Sem sessões. Beleza.

**Daniel Bastos:** verdade.

**Lucca Merola:** Tem pessoas que fazem o assinatura automático. Não sei se é o caso da Acreditas.

**Aurelio Saraiva:** É, ainda não, né? Mas é,

  
  

### 00:08:12

  

**Lucca Merola:** Acho que é mais entender isso.

**Aurelio Saraiva:** a gente tá a gente tá olhando para esse para esse cenário aí também, tá? De automatizar o processo de assinatura de sessão.

**Lucca Merola:** Uhum.

**Daniel Bastos:** É.

**Aurelio Saraiva:** Então assim, realmente, tá,

**Lucca Merola:** Boa.

**Aurelio Saraiva:** se eu fizer 50 sessão por dia, eu vou sobrecarregar a pessoa que assina, né,

**Daniel Bastos:** É

**Lucca Merola:** É,

**Aurelio Saraiva:** no modelo que tá hoje, né, mas eh a partir do momento que eu eu destravo a automatização,

**Daniel Bastos:** isso.

**Lucca Merola:** é automatizado.

**Aurelio Saraiva:** né, teoricamente eu poderia fazer várias por dia, né,

**Daniel Bastos:** É isso aí.

**Aurelio Saraiva:** tá? OK. Eh, aí tem outro ponto ali,

**Daniel Bastos:** Eu quero Eu vou

**Aurelio Saraiva:** eh, sobre a sobre a baixa, né, cara, a baixa de parcelas. Isso aí acontece com bastante frequência, né? E e também não tá claro se eu também eh se tá se tá tudo bem

**Daniel Bastos:** p

**Aurelio Saraiva:** se eu ficar fazendo baixa de parcela ao longo do dia inteiro, né?

  
  

### 00:08:57

  

**Aurelio Saraiva:** À medida que eu recebo, eu posso fazer baixa de parcela, né? Porque hoje acontece eh a baixa de parcela ocorre gradativamente, né? eh em lote de um lote de kinab, né, de de, né, em que acaba bastante o time também, né, ou seja, teoricamente eu poderia simplesmente dando baixa automaticamente dentro desse processo, né, e não gerar uma uma sobrecarga ali também, né? Isso é tranquilo também. Eh, existe contramedidas, não sei, tá? Eh, tô tentando avaliar impactos aqui do lado de vocês também,

**Lucca Merola:** Boa. Também não é um problema do nosso lado não,

**Aurelio Saraiva:** né?

**Lucca Merola:** viu, Arel? Inclusive, eh, no, tô até abrindo aqui. Hoje vocês conseguem na, nessa nova P enviar lotes de baixas também. Antes não era individual, era transacional. Então, assim, dá para vocês organizarem lotes da maneira que for mais interessante. Assim, foi recebendo e enviando e recebendo e tem um limite, né, umas chaves assim, tal horário vai submetendo os lotes que já chegaram. Aí, só para te explicar, a gente tem fundos, por exemplo, que tem conciliação ativa.

  
  

### 00:10:03

  

**Lucca Merola:** Então, momento que o boleto é pago, a gente recebe esse disparo e concilia aqui do nosso lado. Então, assim, isso acontece ao longo do dia, tem fundos com débito automático também que já dispara pra gente abaixa. Então, a princípio também não é um problema.

**Aurelio Saraiva:** Tá perfeito. E como é que vocês tratam hoje, por exemplo, o envio de informação de com divergência de valores, né, eh, na nas API, né,

**Lucca Merola:** Угу.

**Aurelio Saraiva:** de vocês, por exemplo, na hora que eu tô fazendo baixa, né? Isso acontece bastante frequência para aqui no nosso cenário, que é tipo alguma cobrança judicial, algum desconto que foi feito eh pela uma área de negociação, né? Eh, porque isso é um ponto que o o time leit com bastante problema eh em validação de uma sessão ou invalidação de lotes inteiros por causa de divergência de valores, né? Eh, porque a gente simplesmente deu um desconto ou foi feito um bloqueio por alguma outra razão, né?

**Lucca Merola:** Uhum. É, então, eh, na sessão, tudo que é invalidado a gente viu um retorno pro web Hook, né? Então, seja por critério de elegibilidade, seja por divergência no lastro, nas baixas, isso vai acontecer no momento da conciliação.

  
  

### 00:11:15

  

**Lucca Merola:** Aí, Gain, hoje a conciliação de creditas, ela ela tá sendo feita, como sabe dizer? M.

**Thiago Caetano:** Tem tem TED, né, que é venda de ativo, a constelação manual aqui do meu lado, eu faço diário e tem os pagamentos ali que é automático. Estou

**Lucca Merola:** Uhum.

**Thiago Caetano:** como.

**Lucca Merola:** É, aí no momento da conciliação vai deixar o pendente abaixa porque não foi encontrado a contraparte financeira ou ela vai ser efetivada porque ela conseguiu ser encontrada, né? E aí também tem web hook para devolver o status da transação.

**Aurelio Saraiva:** Tá legal.

**Daniel Bastos:** Ô Aurélio, deixa só entender uma uma coisa que você começou a falar sobre as motivações.

**Aurelio Saraiva:** diz,

**Lucca Merola:** No.

**Daniel Bastos:** Essa diferença eu não peguei bem. Por que que podem dar essas diferenças já na origem?

**Aurelio Saraiva:** eh, ocorre que às vezes, vamos supor, a parcela que tem que ser dada baixa é de R$ 200, né? E a gente reportou que o cliente pagou só R$ 50, tá? Por quê? Porque na verdade e o time de negociação,

  
  

### 00:12:15

  

**Daniel Bastos:** Tá.

**Aurelio Saraiva:** né, acabou fazendo algum tipo de negociação com o cliente porque talvez ele tava em atraso ou fez alguma outra de alguma outra ação e simplesmente demonnos um desconto na parcela inteira, né, ou em várias em boa parte da parcela eh desse processo ou o eh ou ocorre, por exemplo, alguns cenários de que a gente não consegue eh cobrar do cliente é que não sei se é o caso de vocês aqui, se chega consignado para para pros fundos que estão na cadastra, né? Por exemplo, a gente não consegue cobrar porque não tem margem disponível do cliente. Então, eh, simplesmente a gente não consegue cobrar a parcela por questão a margem do cliente ou foi uma cobrança judicial,

**Daniel Bastos:** Mas tá,

**Aurelio Saraiva:** né?

**Daniel Bastos:** mas aí vamos na derivada do que é isso.

**Lucca Merola:** Ja.

**Daniel Bastos:** O caso que eu renegociei, que o time renegociou, eu entendi. A gente tá dando, a gente tá abrindo mão de parcela do valor. O que chega de volume a menor, na teoria, deveria ser o suficiente para eu tirar aquela parcela como um todo, certo?

**Aurelio Saraiva:** Certo.

**Daniel Bastos:** Aí eu entendo, eu não sei,

**Aurelio Saraiva:** Так.

  
  

### 00:13:28

  

**Daniel Bastos:** eh, Gold e Luca, mas deveria passar por renegociação isso, né, antes da gente baixar, fazer uma baixa total, dado que a gente tá mudando o, a gente tá literalmente mudando uma condução do título, que é o valor dele.

**Lucca Merola:** Sì.

**Daniel Bastos:** Faz sentido?

**Lucca Merola:** É assim, tem casos onde um título é baixado menor e aí isso é incorporado no fundo.

**Aurelio Saraiva:** Ja.

**Lucca Merola:** Já viu isso acontecer também.

**Daniel Bastos:** Ah,

**Lucca Merola:** Aí tem que ver como que tá.

**Daniel Bastos:** tá aí. Só indica lá na baixa. É uma baixa menor

**Lucca Merola:** É, você você dá uma baixa total a menor,

**Daniel Bastos:** mesmo.

**Lucca Merola:** só que aí vai ter essa diferença, né, que ficou e o fundo absorve isso.

**Daniel Bastos:** Ô Gainão, tu já pegou alguma coisa assim aqui no caso deles?

**Thiago Caetano:** Tem tem vários tipos, né, de de baixo. Ô Dani, eh tem sim baixa menor, tem baixa maior. Eh,

**Daniel Bastos:** Mas a baixa menor é uma baixa total. Ah, tá. Então,

**Aurelio Saraiva:** Yes.

**Daniel Bastos:** acho que daí chega

**Thiago Caetano:** é porque você você pensa o seguinte, você compra e vende ativo,

  
  

### 00:14:23

  

**Daniel Bastos:** aí.

**Thiago Caetano:** né, Dani? Então você compra hoje ele a R$ 1, amanhã ele vale dois e você vai vender a dois, só que o título valor futuro dele é 10, entendeu? Então você vai tá baixando ele ali, mas tá vendendo ele é bem menor do que o valor futuro do

**Daniel Bastos:** Mas em caso de dessas renegociações que o Aurélio comentou,

**Thiago Caetano:** título.

**Daniel Bastos:** então, tipo, eu tenho um título que ele vale 10, só que o time da Acreditas aceitou que vai receber só sete, sei lá, e aquele título vai sair.

**Thiago Caetano:** É,

**Daniel Bastos:** Aí vem uma baixa menor também, baixa total, mesma coisa.

**Thiago Caetano:** é Reneg isso aí. Sai o mesmo valor que entra dos novos títulos, né? Então, se os novos vão entrar a R$ 7, os antigos têm que ser baixado a S. O net tem que ser

**Daniel Bastos:** Não, não, não. O título que tá no estoque vale 10. Nesse, nesse caso, o título no estoque vale 10,

**Thiago Caetano:** zero.

**Daniel Bastos:** eu não passei por um processo de Reneg no sistema, mas aconteceu a Reneg na ponta pelo time da Acreditas.

  
  

### 00:15:19

  

**Daniel Bastos:** E aí a única comunicação que eu vou receber nesse título que vale 10 é uma baixa total de sete. Vai dar pau.

**Thiago Caetano:** Não vai dar pau.

**Aurelio Saraiva:** Isso,

**Daniel Bastos:** Isso

**Aurelio Saraiva:** isso não passa.

**Daniel Bastos:** passa.

**Aurelio Saraiva:** Mas o que eu tenho de relatos aqui, tá? é que quando a gente tenta fazer esse processo, ou seja,

**Thiago Caetano:** Fo.

**Aurelio Saraiva:** a gente cria um lote ali, né, para ser comunicado, cria o knab e e muitas vezes eh existe uma um fluxo de troca de mensagens grandes aí que a gente acreditas, né, e fundo, né, para justificar cada parcela, né, por quê? Porque o kinab o motivo, né, da redução, né? E aí parece que tá rolando uma divergência de valores no arquivo do KNAB,

**Daniel Bastos:** Так.

**Aurelio Saraiva:** né? Mas na verdade não é uma divergência de valores, por exemplo, de erro de cálculo, simplesmente é um existe uma ou houve uma negociação e não tá claro no na na

**Daniel Bastos:** uma renegociação, né?

**Aurelio Saraiva:** na no processo que houve uma negociação. Aí acaba em alguns cenários acaba invalidando uma sessão inteira,

  
  

### 00:16:19

  

**Thiago Caetano:** É,

**Aurelio Saraiva:** tendo que tirar um contrato para poder negociar eh fora, recriando o processo inteiro para mandar corretamente só os valores que bateram, né?

**Thiago Caetano:** entendi seu ponto,

**Aurelio Saraiva:** E aí é isso que eu isso que acontece com que o time comentou, né?

**Thiago Caetano:** e eu entendi seu ponto. Isso é mais sobre a ordem dos fatores aqui, tá? Eh, quando que cai uma sessão inteira e tem que que enviar uma nova só com os valores que batem. Esse valores que batem é entre nossa base e a da CERC, tá? Entre o que Creditas enxerga do lado de vocês e concilia com com Tech Hub e com o que que a gente vai ofertar na CERC. Aí pensa o seguinte, Aurélio, o título teve uma renegociação. Essa renegociação processou no nosso sistema, mas ela não refletiu no sistema da CERC. Então no nosso estoque,

**Aurelio Saraiva:** Угу.

**Thiago Caetano:** que é o que vocês consomem, esse cara vai tá valendo R$ 10 e ele deveria estar valendo sete, né? No quero, perdão, no nosso ele vai est valendo sete porque ele foi renegociado, mas no da CERC ele ainda vale 10. Então quando eu oferto ele na CERC é o mesmo ID, né?

  
  

### 00:17:25

  

**Thiago Caetano:** é o mesmo carro, eu oferto ele a 10 e não a 7, por isso que dá divergência de valor. Então assim, eh, eu acho que são fluxos paralelos aqui. Um é o que você envia pro Tech Hub e o retorno que o Tech Hub te devolve. Dois é o que a gente envia paraa CERC, qual o retorno que a CERC devolve. Porém, nesse retorno de sucesso, eu entendo que você tem que receber o sucesso de que processou no Tech Hub, bateu no nosso sistema de custódia aqui, que é o que de fato eh impacta o estoque e mais o retorno eh mais o retorno da CERC aqui para você garantir que esse cara eh essa requisição ela bateu nos nas três pontas e nas três tá validada. Aí sim você considera do seu lado como um caso de sucesso, entendeu?

**Aurelio Saraiva:** Tá, entendi. E mas assim, como é que eh que tipo de processo a gente consegue para evitar que a gente tenha essa a divergência? por exemplo,

**Daniel Bastos:** M.

**Aurelio Saraiva:** que do nosso lado, no lado de você tá sete, mas no lado da Sérc tá 10, né?

  
  

### 00:18:28

  

**Aurelio Saraiva:** E isso gerefazer o processo por causa dessa divergência.

**Daniel Bastos:** Так.

**Aurelio Saraiva:** Ex o que o que que a gente pode fazer para garantir essa esse processo de mais automatizados

**Thiago Caetano:** Boa. Um.

**Aurelio Saraiva:** aí?

**Thiago Caetano:** Se você não recebeu o retorno de sucesso da CERC, que a gente deveria enviar também, é o objetivo, você não deveria estar tentando ceder esse contrato. Ele não seria um contrato elegível a ser cedido,

**Aurelio Saraiva:** Угуm.

**Thiago Caetano:** porque ele ainda tem uma uma renegociação pendente. Dois, no fluxo de de venda de ativo, a gente definiu com Margulhos, Rafa Macedo, eu acho que você não conseguiu participar, a gente vai colocar uma etapa de validação do contrato na CERC. Então, pensa o seguinte, você vai requisitar 100 contratos, a gente vai pegar esse lote de contratos, vai ler os dados, vai bater na CERC, vai falar: "Cara, o dado que você tá me enviando é o mesmo que eu tenho na CERC. Mesmo que você já faça a pré-seleção dos contratos elegíveis, a gente vai revalidar aqui e vai te retornar 99 tá validado, mas esse um contrato que você me enviou, ele não está validado.

  
  

### 00:19:34

  

**Thiago Caetano:** A gente invalida ele, te retorna isso, viu Web Hook e segue com a sessão. A sessão não cai, tá? Ela segue com os outros 99.

**Aurelio Saraiva:** Tá, tá,

**Thiago Caetano:** É isso.

**Aurelio Saraiva:** entendi. Tá, deixa eu ver então outro outro outra linha de raciocínio aqui. Eh, tava explicando que eh vamos supor que eu preciso fazer uma sessão de um contrato, tá? Eh, por exemplo, às 10 horas, tá? Só que às 9:30 da manhã o cliente pagou, eu dei baixo uma parcela, eu comuniquei vocês ali. Só que no momento que eu posso, vou fazer o a sessão às 10 horas, eh pode ser que a CERC não esteja atualizada ainda e e eu não consigo, e eu vou eu posso ter uma divergência de informação ali nesse

**Thiago Caetano:** Vai ter,

**Aurelio Saraiva:** processo.

**Thiago Caetano:** vai ter. Você precisa ter esse

**Aurelio Saraiva:** Ou seja, teoricamente eu tinha eu tinha que ter, na verdade,

**Thiago Caetano:** retorno

**Aurelio Saraiva:** se eu tive se eu tive uma baixa da parcela, então eu tenho que esperar o retorno de todos os os sinais para então fazer um processo de movimentação desse

  
  

### 00:20:38

  

**Thiago Caetano:** de todas as pontas para então Exato.

**Aurelio Saraiva:** contrato.

**Thiago Caetano:** Para então esse contrato estar elegível para você poder movimentar ele. É isso. Uma dor muito grande que a gente tem hoje, tá?

**Aurelio Saraiva:** Tá legal? Acho que agora agora eu comecei entendi bem o processo, porque hoje esse o processo é manual aqui, né? tanto de registro de baixa, eh, a gente recebe as baixas, a gente recebe o processo de de gera os arquivos kinab, né, e o time não tem o controle desse desse processo aí, né, já que é tudo manual, ou seja, vai me que na sorte, né, hoje dentro do nosso processo atual, né, que a gente não tem informação no nosso sistema aqui dessa conferência, né?

**Thiago Caetano:** É, do lado de vocês, vocês já já melhorou o fluxo um pouco, tá? A hora de de uns meses para cá, eu, o Rafa, vem discutindo, vocês já estão fazendo a pré-seleção dos contratos aí, mas o o volume de contratos que estão não elegíveis vai aumentando com as pendências, entendeu? Mas assim, hoje já é feita uma pré-seleção. Então hoje, cara, eu tô tentando ceder X contratos.

  
  

### 00:21:42

  

**Thiago Caetano:** Esses X contratos eu tenho certeza que vai dar certo, tá?

**Aurelio Saraiva:** É porque é porque é feito manual hoje,

**Thiago Caetano:** Eh,

**Aurelio Saraiva:** né? que é tipo a galera de faz o processo manual,

**Thiago Caetano:** isso é

**Aurelio Saraiva:** 1 milhão de planilha, 1 milhão de SQL e tenta resolver e descobrir uma fórmula mágica para pegar os contratos

**Thiago Caetano:** isso.

**Aurelio Saraiva:** eh que vai dar certo, né? Mas sim, se eu se eu consigo pegar essa informação da CER que você consegue notificar a gente, né, eh, para manter se sincronizado, né, eh, a gente consegue gerar os lote somente com aquilo que é viável naquele momento, né?

**Thiago Caetano:** Perfeito.

**Daniel Bastos:** Só pra gente morrer de certeza. Desculpa. Então aqui o que que o o que que o o que que você vai ter que chamar aí na API? Ô ô Aurélio, vai chamar uma baixa total a menor negóci.

**Aurelio Saraiva:** Isso quando tiver negociação. Isso, pelo que

**Daniel Bastos:** É isso. Perfeito. Ô Gainon, nisso a gente vai ter que ter devolvido para ele quis são os títulos que podem ser baixados.

  
  

### 00:22:32

  

**Aurelio Saraiva:** di

**Thiago Caetano:** Isso aí pode ser cedido,

**Daniel Bastos:** Tá bom, perfeito.

**Thiago Caetano:** né, que você quis dizer.

**Daniel Bastos:** Vendidos, né? São tirados da da da do estoque daquele fundo. É isso. Tá bom.

**Aurelio Saraiva:** É bom. Eh, essa IPI aí pra gente saber a a sincronização, ela já tem já. Não sei se ficou claro nocumentação, se a gente tá com

**Daniel Bastos:** Não,

**Aurelio Saraiva:** ela.

**Daniel Bastos:** e isso é uma coisa que tá na nossa tarefa aqui desse projeto que a gente tá montando de 90 dias, tá, Aurélio?

**Aurelio Saraiva:** Ah,

**Daniel Bastos:** Esse é uma frente nossa com a

**Aurelio Saraiva:** legal. Tá.

**Daniel Bastos:** CERk,

**Aurelio Saraiva:** E vocês têm mais ou menos ideia de expectativas assim, tipo, você acha que vai levar uns 90 dias, um mês, dois?

**Daniel Bastos:** cara. Eu espero que não. Eu honestamente espero que não. Mas eu não sei te dar um prazo certo, mas tá anotado aqui pra gente levantar isso.

**Aurelio Saraiva:** Não, não, tranquilo. Só para curiosidade mesmo.

  
  

### 00:23:41

  

**Aurelio Saraiva:** Certo. Gente, eu acho que assim, em termos desses fluxos aí, eu tirei bastante dúvida aqui. Para mim, eu tinha bastante dúvida nesse nesses cenários aqui para saber como é que eu ia seguir internamente. Eh, eu não sei como é que eu faço para pegar uma autenticação ali de vocês, para testar no ambiente. Eh, como é que é o processo pra gente pegar essa autenticação para bater nas

**Lucca Merola:** Ah, a gente gera aqui,

**Aurelio Saraiva:** IP?

**Lucca Merola:** manda para vocês. Consigo gerar já. Escolhe um fundo aqui e utiliza ele.

**Aurelio Saraiva:** Não, fechou.

**Lucca Merola:** Vou pegar um caso

**Aurelio Saraiva:** Então eu eu peço lá no e-mail.

**Daniel Bastos:** Tem preferência de algum?

**Lucca Merola:** aqui.

**Aurelio Saraiva:** Então,

**Daniel Bastos:** Tem preferência de algum, de algum fundo.

**Aurelio Saraiva:** pode ser tempos dois. Tempos alguma coisa,

**Daniel Bastos:** Tá

**Lucca Merola:** MS4.

**Aurelio Saraiva:** acredit algum tempos aí com número no final.

**Daniel Bastos:** bom,

**Aurelio Saraiva:** grego romano, na verdade,

**Daniel Bastos:** ô mano.

  
  

### 00:24:31

  

**Daniel Bastos:** Tá bom. Vamos fazer do dois ou do quatro.

**Aurelio Saraiva:** romano.

**Daniel Bastos:** E a gente tinha montado um Miro junto com o Margulhes e com o Rafael. Ele ainda tem uma visão mais de negócios. Em algum momento isso vai entrar tecnologia. Se quiser a gente compartilha com você também para você ter um pouco mais de clareza do que a gente pensou em fluxos. O miro que a gente tem é o miro do aonde a gente quer chegar, tá?

**Aurelio Saraiva:** Mhm.

**Daniel Bastos:** Não é como tá funcionando a operação hoje. Então você vai ver que vai ter alguns alguns postists ali falando o que que precisa de desenvolvimento, que não precisa, mas eu compartilho contigo.

**Aurelio Saraiva:** Tá bom, pode ser.

**Daniel Bastos:** Beleza?

**Aurelio Saraiva:** Tá, fechou. Então, eh, do meu lado é isso.

**Daniel Bastos:** Boa.

**Aurelio Saraiva:** Não sei se tem alguma dúvida aí, alguma

**Daniel Bastos:** Eu queria só só pra gente estar alinhado aqui, Aurélio, até pra reunião que a gente vai ter amanhã lá com a Érica e com o pessoal desse desse passo que a

**Aurelio Saraiva:** coisa

**Daniel Bastos:** gente tá dando aqui até após nossa reunião. Eu acho que vale a gente ter isso semanal, tá?

  
  

### 00:25:26

  

**Daniel Bastos:** Não sei o que que você acha eventualmente pra gente ir trazendo eventuais dúvidas sobre essas pontas de desenvolvimento ou de duas em duas

**Aurelio Saraiva:** e pode ser. a gente pode trocar isso.

**Daniel Bastos:** semanas, não sei.

**Aurelio Saraiva:** Eh, talvez a cada duas semanas seja mais interessante, né? Porque assim,

**Daniel Bastos:** Так.

**Aurelio Saraiva:** no momento eu tô eh eu estou apenas mapeando o que que vai precisar ser desenvolvido e como vai funcionar, né? Então, eu preciso ver com eh com o Sérgio como é que a gente vai fazer a questão de priorização pra gente alocar times para poder trabalhar nisso aí ainda,

**Daniel Bastos:** Tá.

**Aurelio Saraiva:** tá?

**Daniel Bastos:** É, isso é discovery. Eu não sei do na na no vocabulário de tech. É isso, estamos em discovery.

**Aurelio Saraiva:** Estamos to discovery render.

**Daniel Bastos:** É isso. Então,

**Aurelio Saraiva:** Esse sim,

**Daniel Bastos:** acho que a gente pode trazer isso pra nossa reunião.

**Aurelio Saraiva:** estamos tentando entender o que que precisa ser feito, verdade, né? Olhando, por exemplo, eu tô olhando o que eu tenho internamente aqui de aplicações, né? Voltada para processo de sessão, né? Eh, olhando como eh o serviço de vocês funciona, né? E pra gente fazer o processo automatizado, né? Só que além disso, né? Eh, tem que pensar que é alguma coisa que não só vocês, né? Eu tenho outro outros operadores aqui para integrar também, né?

**Daniel Bastos:** Ja.

**Aurelio Saraiva:** Então, como é que eu queria uma camada que funcione para vários,

**Daniel Bastos:** Beleza,

**Aurelio Saraiva:** né?

**Daniel Bastos:** perfeito. Combinado. Então,

**Aurelio Saraiva:** Fechou? Então, e aí, eh, eu se fala no e-mail,

**Daniel Bastos:** te manda aíção.

**Aurelio Saraiva:** então,

**Daniel Bastos:** Isso,

**Aurelio Saraiva:** e a gente vê a parte de autenticação.

**Daniel Bastos:** combinado.

**Aurelio Saraiva:** Valeu,

**Daniel Bastos:** Valeu,

**Aurelio Saraiva:** pessoal.

**Daniel Bastos:** pessoal.

**Lucca Merola:** Valeu. Tchau. Ja.

**Aurelio Saraiva:** Ciao Ciao.

  
  

### A transcrição foi encerrada após 00:27:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr