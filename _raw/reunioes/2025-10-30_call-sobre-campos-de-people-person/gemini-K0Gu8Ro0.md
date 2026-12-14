# ð Anotações  

 30 de out. de 2025

## Call sobre campos de people \<--\> person

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [André Nery](mailto:andre.nery@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [Call sobre campos de people \<--\> person](https://www.google.com/calendar/event?eid=NW85aGxudmE2bHRpbGN1dnZ2N21mNDc5NjIgZ3VzdGF2by5iZXJ0b2xpbm9AY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.eba8edclykrk) [Gravação](https://drive.google.com/file/d/19YdeqXlXHixKEfkZnLVWfzju4Qv-gM5B/view?usp=drive_web) 

  

### Resumo

Gustavo Bertolino, Aurelio Saraiva, Marcelo Rodrigues (Marcelinho) e André Nery revisaram os campos das tabelas "People", "Address" e "Employment" para inclusão na plataforma, decidindo incorporar o "estado de nascimento" na tabela "People" e o "tempo de residência" na tabela "Address", com o mapeamento sendo realizado no *backend*. Os participantes concordaram que campos como "união estável" fazem parte do *Enum* de "estado civil" e decidiram não replicar campos obsoletos (amarelos) nem os campos de dados do cônjuge que não possuíam CPF, sugerindo questionar a área de crédito sobre a remoção. Para a tabela "Employment", foi sugerida a fusão de campos redundantes como "job description" e "job details" em um único campo textual, enquanto "número do benefício" e "carteira de classe" devem ser categorizados como documentos em *Person*, e os participantes concordaram em validar campos questionáveis com as lideranças e usar o comando *blame* para entender a origem dos campos no *cor*.

### Detalhes

  - **Análise dos Campos da Tabela "People" (Pessoas)** Gustavo Bertolino iniciou a reunião para revisar os campos das tabelas de *pipa* (pessoas), *address* (endereço) e *employment* (emprego) do *cor* para avaliar a inclusão na plataforma. O foco inicial foi a tabela *people* (pessoas), onde campos em vermelho, como "state of birth" (estado de nascimento), "união estável" (união estável) e "residência própria" (residência própria), não estavam mapeados na plataforma ([00:00:00](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.nua1mu46d698)). Aurelio Saraiva concordou em incluir o estado de nascimento ([00:02:14](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.5nduo92itru6)).
  - **Status Civil e Residência Própria** Aurelio Saraiva esclareceu que "união estável" é um item dentro do *Enum* (estrutura de dados) de "estado civil" e não um atributo separado ([00:02:14](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.5nduo92itru6)). Em relação à "residência própria", Aurelio Saraiva sugeriu centralizar essa informação em "Person" em um grupo de dados adicionais, para evitar a criação de uma tabela específica, e propôs movê-lo se futuramente entenderem que pertence a outra estrutura ([00:03:26](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.s08k7lwv1xg7)). Marcelo Rodrigues (Marcelinho) questionou se esse campo é realmente necessário para a aplicação ou se é usado para geração de contrato ([00:04:52](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.ym2olaafr6p)).
  - **Campos Amarelos e Dados do Cônjuge** Os campos em amarelo foram identificados como não mais armazenados, e a decisão foi de não replicá-los na plataforma, pois não são usados na esteira ([00:01:20](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.oomo0yv74o73)). Sobre os dados do cônjuge (esposa), Aurelio Saraiva explicou que *person* está associado a CPFs, e o problema é que não há o CPF do cônjuge no sistema ([00:05:58](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.cgup18vf25e0)). Marcelo Rodrigues (Marcelinho) e André Nery mencionaram que o único dado do cônjuge que talvez seja usado é a renda, para complementar a renda bruta ([00:08:09](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.f7bv61hpqfh6)).
  - **Sugestão para Campos do Cônjuge** Aurelio Saraiva sugeriu ocultar os campos do cônjuge na interface do MDO (Maintenance and Development Operations) para ver se alguém reclamaria, indicando que talvez não fossem essenciais ([00:07:01](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.robp19jv1err)). Gustavo Bertolino notou que é estranho agregar renda sem identificar a outra pessoa, do ponto de vista de análise de crédito, mas Marcelo Rodrigues (Marcelinho) indicou que a análise de crédito confia na informação informada, e a validação seria um ponto de formalização ou insumo para defesa ([00:09:08](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.efw0axxdvha5)). Marcelo Rodrigues (Marcelinho) sugeriu questionar a área se a informação pode ser removida ([00:10:11](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.90oujqqf84tm)).
  - **Tempo de Residência na Tabela "Address"** A tabela *address* (endereço) apresentou o campo "tempo de residência" (tempo de residência) como pendente de mapeamento ([00:14:30](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.s8p3frlb2it7)). Gustavo Bertolino mencionou que no MDO é uma faixa de tempo. Aurelio Saraiva concordou em salvar o tempo de residência na plataforma, e a discussão se concentrou em como armazenar esse dado (em dias, data de início ou anos) ([00:15:35](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.9m0wagm2cmza)). A equipe concordou que a tradução entre anos e o formato da plataforma ocorreria no *backend* (mapeador), não alterando o MDO ([00:16:40](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.f3w7z3j7nupv)).
  - **Análise da Tabela "Employment" (Emprego)** A tabela *employment* (emprego) possui a menor quantidade de campos presentes na plataforma ([00:16:40](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.f3w7z3j7nupv)). A discussão se voltou para os campos "job description" (descrição do trabalho) e "job details" (detalhes do trabalho), que pareciam ambíguos ou duplicados ([00:18:08](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.67jhwyc7ib5z)). Aurelio Saraiva sugeriu que, para a plataforma, poderia haver um campo mais genérico como "observação" ou "comentários". Marcelo Rodrigues (Marcelinho) observou que o "job details" é um texto livre, usado para comentários e defesa, e é muito específico da BU ([00:19:09](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.alim2qeo2mj5)).
  - **Campos Redundantes em "Employment"** Foi identificado que, para o perfil autônomo, tanto "job description" (rotina no trabalho) quanto "job details" (detalhe da atividade profissional) eram preenchidos, e os campos pareciam redundantes ([00:35:44](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.zg22rgnjlpes)). André Nery e Marcelo Rodrigues (Marcelinho) sugeriram fundir os campos de descrição em um só na *Person* ([00:38:57](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.e1tuz6gxqk71)). Gustavo Bertolino concordou que, para a plataforma, faria sentido um único campo textual para detalhamento ([00:36:45](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.njb6tz6s6os3)).
  - **Outros Campos de Emprego Pendentes** Os campos "número do benefício" e "carteira de classe" foram discutidos, e Aurelio Saraiva sugeriu que deveriam entrar como documentos dentro de *Person*, e não como dados profissionais ([00:32:24](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.8n0exk5u3t3n)). Foi levantada a dúvida sobre o campo "para quais empresas a empresa presta serviço", que parecia ser preenchido com textos aleatórios e era incomum ([00:34:48](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.zcp65nuqkb5j)) ([00:36:45](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.njb6tz6s6os3)).
  - **Próximos Passos e Blame** Foi sugerido verificar a relevância do campo "para quais empresas a empresa presta serviço" com as lideranças de comercial, formalização e crédito, pois poderia ser um registro histórico ou algo específico de antifraude, embora campos livres não sejam geralmente usados para análise. Aurelio Saraiva sugeriu usar o comando *blame* para identificar a origem e a motivação da criação dos campos no *cor* ([00:43:42](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.x3h0rzs36mqo)). Gustavo Bertolino concordou em reunir os campos de dúvida e validá-los com o pessoal de operação e líderes do contexto de Autoequity, e mapear os campos aprovados para inclusão em *Person* ([00:44:40](https://docs.google.com/document/d/1YZd7Fao-VGUV2VQ7JC23W_yqSObc6scLlA-K0Gu8Ro0/edit?ouid=108913238464406425154#heading=h.o3r80vaa3l9g)).

### Próximas etapas sugeridas

  - Gustavo Bertolino irá reunir os campos pendentes e suas motivações com o pessoal da operação e líderes do contexto de Autoequity para validar seu uso.
  - Gustavo Bertolino irá mapear os campos aprovados em uma tarefa para adicioná-los no Person.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lQn9au3ht8viKKVRrVewDxISOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 30 de out. de 2025

## Call sobre campos de people \<--\> person - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Угуm.  
**Gustavo Bertolino:** Bom, beleza. Essa col pra gente falar sobre os campos lá das tabelas de pipa, das entidades de pipa do coque, a gente precisa analisar se faz sentido ou não eh colocar elas lá em plataforma, né? Então o que eu vou trazer aqui hoje, ô Auréliia, é mais pra gente fazer um feito conferido mesmo, tá? Tipo do que do levantamento que o Vini fez. Então eu vou começar aqui pela tabela de pipo e depois a gente vai paraas outras duas tabelas de address e employment, tá?  
**Aurelio Saraiva:** Não, beleza. Eu também já dei uma lida também na nesses três link já. Então, tá  
**Gustavo Bertolino:** Beleza? Então, o que nós temos aqui de campos, a princípio, que não estão mapeados lá aqui pra tabela de pipo seria esses campos aqui em vermelho. Então, por exemplo, state of birth de nascimento, se tem união estável ou se o e a residência aqui do Alner, eu não aí.  
**Marcelo Rodrigues (Marcelinho):** E se a residência, se ele tem residência própria, né?  
**Gustavo Bertolino:** Ah, boa. Pronto. Então, esses campos aqui, aí a gente poderia discutir se faz sentido ter lá se ou se faz sentido a gente matar esses campos e e não ter mais nem no cor, mas acredito que aqui precise ter para eh pra gente ter para operação por conta da operação, né?  
   
 

### 00:01:20

   
**Marcelo Rodrigues (Marcelinho):** para operação.  
**Gustavo Bertolino:** Por conta do fluxo ali de auto equity. Aí esses amarelo, eu entendi que a gente não armazena mais. Parece. Deixa eu ver aqui.  
**Aurelio Saraiva:** Mas significa que Ah, tá.  
**Gustavo Bertolino:** É, é. A princípio proses novas a gente não utiliza mais, né?  
**Marcelo Rodrigues (Marcelinho):** Então ficou morto. É, só tem esse problema de top que a gente replica, mas eu acho que não é um prejuízo a gente deixar de replicar isso também, porque se já não usa na esteira.  
**Aurelio Saraiva:** Não usa.  
**Gustavo Bertolino:** É tipo, a não ser que seja, é tipo a nossa porque tem um pode ser um topo de um lead muito antigo, né?  
**Aurelio Saraiva:** Tô replicando só para poder manter estrutura de dados. Replay com o vazio, sei lá, qualquer coisa.  
**Marcelo Rodrigues (Marcelinho):** Eh, isso é aí, às vezes ele traz o dado tal, mas como isso não usa, não tem leitura, então vamos limar isso aí.  
**Gustavo Bertolino:** Isso que você tá falando, Marcelino. É, eu entendo, eu entendo que seria o novo seria sim esses dados que ele porventura tem ali no L antigo, né?  
   
 

### 00:02:14

   
**Aurelio Saraiva:** Tá, vamos lá. Vamos voltar lá pro começo então aqui só para ah state eh state of eh esse aí a gente pode botar, tá?  
**Gustavo Bertolino:** Boa.  
**Aurelio Saraiva:** Eh, a gente tem lá, não vejo problema. a gente já tem cidade, pelo estado ali, é uma informação adicional, tá? Eh, então dá para ir lá e criar isso aí, tá? Eh, união estável, tá? União estável, ele tá dentro de estado civil, tá? Isso não é um atributo, tá? União estável faz parte de estado civil da pessoa, então eu tenho lá casado, né, divorciado, eh, união estável e assim por diante, tá?  
**Gustavo Bertolino:** M.  
**Aurelio Saraiva:** Então isso é um enu, é um item do Enu dentro do estado civil, tá? Tipo a eh eu assim, a pessoa não tá casada e e o união estava ao mesmo tempo, né? Tá? Eh, isso em termos jurídico é teoricamente é ilegal, né? Assim, a pessoa tá estável, né? vivendo pessoa, mas tá lá casado ali assim, tá meio pode acontecer, tá num processo de divórcio, sei lá, alguma coisa assim ainda, tá?  
   
 

### 00:03:26

   
**Aurelio Saraiva:** Mas eh mesmo depois disso aí, ela pessoal ainda tá como divorciada ou união estável, tá? Então tá lá dentro eh se tem residência própria, pode falar aí, tá? precisa, tá?  
**Gustavo Bertolino:** Ah, beleza. О.  
**Aurelio Saraiva:** Eh, você tem a residência própria, tá? Eh, não tenho certeza onde ficaria essas informações aí, tá? O que o que daria para fazer, tá? Eh, seria melhor a gente centralizar isso em Péron do que deixar talvez isolado, tá? Então, a minha sugestão seria eh existe um um grupo lá de dados, né, que são, eu diria que dados duvidosas, tá, que a gente não tem certeza se deveria estar ali dentro ou não, tá? Que é dados adicionais, propriedades adicionais, não sei agora o nome, tá? E tem vários campos ali que também são do México, né, que são usados domésticos. Eh, eu colocaria ali, tá? Para vocês não ter que criar uma tabela especificamente só com esses dados, tá? Eh, se futuramente a gente entender que isso faz parte de alguma outra estrutura dentro da diversa, né, a gente move isso, né, para dentro de outra estrutura, tá?  
   
 

### 00:04:52

   
**Marcelo Rodrigues (Marcelinho):** É, inclusive eu não lembro se ele chegou a mapear isso se realmente é necessário isso na aplicação, tá? Eh, eu acho que ele fez um levantamento aí também, né? Vamos ter certeza se o owner, né, o aquele aquele campo de, por exemplo, você é dono da residência, residence o se bem que esse daí já tá removido, né?  
**Aurelio Saraiva:** Na aplicação. Como assim?  
**Gustavo Bertolino:** É aqui ele aqui consta tipo como eh o não tem não tem nenhum nenhum não tem nenhum detalhamento se a gente precisa dele atualmente ou não em em autoec.  
**Marcelo Rodrigues (Marcelinho):** Já já to isso é se tem a gente usa em algum lugar para gerar contrato.  
**Gustavo Bertolino:** É isso que você tá perguntando, Marcelinho?  
**Marcelo Rodrigues (Marcelinho):** Onde que a gente usa essa informação?  
**Aurelio Saraiva:** É, se a gente não usar, a gente não precisa levar, tá? E se tiver sempre vinculado ao endereço, né? E aí, beleza, aí eu coloco lá no endereço que a pessoa proprietária aqui no endereço, né? Talvez aí não precisa tá numa estrutura adicional, né? Tá dentro do dos dados adicionais de endereços, tá?  
   
 

### 00:05:58

   
**Gustavo Bertolino:** Beleza? Aí desses outros itens, então a gente poderia simplesmente eh não armazenar e arrancá-los daqui do é simplesmente não armazenar em plataforma, certo?  
**Aurelio Saraiva:** É, é isso aí.  
**Gustavo Bertolino:** Esses demais campos aqui.  
**Marcelo Rodrigues (Marcelinho):** Да.  
**Aurelio Saraiva:** Se Se tem certeza que não tá sendo usado já, cara. Nem me mandou para lá. Nem mandou, tá?  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Gustavo Bertolino:** Beleza, fechou. Aí tem esses campos também de dados do CJ que a gente tem aqui na na tabela de People e lá em plataforma não existe nenhum, a gente não encontra nenhum campo correlato.  
**Aurelio Saraiva:** Tá? Eh, isso realmente não tem, tá? Por quê? Porque person tá associado para fazer associação com outras persons, tá? Então, nesse caso aí é acontece que você deveria criar uma outra person, tá?  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Gustavo Bertolino:** M.  
**Aurelio Saraiva:** E aí vincular, olha só, essa person aqui é a esposa dessa, desse outra desse outro ou marido, sei lá, né? Qual é o nível de vincul?  
   
 

### 00:07:01

   
**Aurelio Saraiva:** Tá? O ponto aqui que tá de atenção é que para criar aparece no apar CPF. Então eu teria que ter o CPF da esposa.  
**Marcelo Rodrigues (Marcelinho):** Esse é o problema. Na verdade ele pontuou aí nessa docente porque a gente não tem essa informação hoje. CPF da muito estranho, né?  
**Gustavo Bertolino:** É, é só um campo solto do tipo, ó, essa só informando, essa pessoa tem uma esposa cujo nome inteiro é esse aqui, mas não, realmente não coloca nenhum dado identificador do tipo CPF e coisa do tipo. É.  
**Aurelio Saraiva:** É, é assim, o que eu diria é que, cara, se a gente não tem o CPF, não dá nem para cadastrar lá, né? E levar esses campos eh nessa estrutura de PS também não faz sentido, né?  
**Marcelo Rodrigues (Marcelinho):** Ja.  
**Aurelio Saraiva:** Então assim, ou mantém isso dentro do cor, né, se for extremamente necessário, né, ou a gente questiona se realmente é importante, né? Às vezes dá para você só ir lá na interface do MDO, ocultar esses campos na interface e ver se alguém perde. Às vezes ninguém presta atenção nesse negócio. Tá só lá pedindo mais um campo.  
   
 

### 00:08:09

   
**Aurelio Saraiva:** Ninguém sabe nem por que tá lá.  
**Marcelo Rodrigues (Marcelinho):** É, mas é é muito comum porque as áreas não se comunicam.  
**Aurelio Saraiva:** Yeah.  
**Marcelo Rodrigues (Marcelinho):** É só a gente aqui em tec que faz a cola. Eu falo que a gente é a cola da coisa. A gente faz o pessoal se comunicar porque cada um no seu quadradinho ali. O pessoal não sabe porque é assim.  
**Aurelio Saraiva:** É, vai lá, abre, abre o pé, abre o pé relá eh não assim, não é nem remove, oculta só esses campos, sabe? Só para não gera problema. oculta e ver se alguém fala: "Gente, sumiu as informações que aqui são extremamente importantes pensar e é, mas se eu tenho a renda do conjuge,  
**André Nery:** Eu acho que a única coisa que eles usam é a renda do Cong, se ele tem renda para colocar ali na eh renda bruta, mas esses outros dados acho que eles nem usam.  
**Marcelo Rodrigues (Marcelinho):** para complementar  
**Aurelio Saraiva:** eu deveria estar perto da pessoa, né? Faz sentido para mim, sabe?  
**André Nery:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Eh  
**André Nery:** Yeah.  
**Aurelio Saraiva:** Beleza, eu falo aqui, ó, eu tenho, eu tenho meu esposo, sou casado com tal pessoa e a minha esposa tem ganha, sei lá, 50.000 por mês.  
   
 

### 00:09:08

   
**Aurelio Saraiva:** E beleza? Você não manda nenhum tipo de comprovação, nada.  
**Marcelo Rodrigues (Marcelinho):** É, então eu suspeito que  
**André Nery:** É tanto que não roda nenhuma política, né, para para esses para é só pro requestter, né? Então, se eu recebo 1500  
**Gustavo Bertolino:** porque roda sempre associada a um ao CPF do do titular da proposta, né, vamos dizer assim, solicitante. Então, se ele agregou mais renda ali, realmente, tipo, é estranho mesmo, cara, ele agregar mais renda e não identificar outra pessoa que tá contribuindo para essa agregação de renda, porque do ponto de vista de análise de crédito isso  
**Marcelo Rodrigues (Marcelinho):** É suspeito que não.  
**Gustavo Bertolino:** interfere, né?  
**Marcelo Rodrigues (Marcelinho):** Então, mas a renda informada quando você aprova crédito, você tá confiando que é aquilo, entendeu? Não tem validação, não existe validação em crédito. Eu rodo análise de crédito conforme a pessoa falou.  
**Gustavo Bertolino:** Ah,  
**Marcelo Rodrigues (Marcelinho):** Aí para isso que existe formalização. Aí vamos ver se é de verdade o que você falou agora. É um segundo ponto. Só que aí esse ponto aí eu acho que ou é de formalização, talvez seja alguma validação de formalização, porque é muito manual lá dentro e sejam alguns insumos para meio que defender, sabe?  
   
 

### 00:10:11

   
**Marcelo Rodrigues (Marcelinho):** Mas a gente, talvez, a gente possa ver ali com o pessoal se dá para tirar essa informação, para que que precisa, né?  
**Aurelio Saraiva:** Ja.  
**Marcelo Rodrigues (Marcelinho):** Mas o pior cenário aí, acho que é é isso que é.  
**Aurelio Saraiva:** Ou ou vocês só oculto, né?  
**Marcelo Rodrigues (Marcelinho):** Eu falei, é, eu acho que é assim, ó, a gente vai ter que falar assim: "O que que você quer? Que  
**Aurelio Saraiva:** Se vocês perguntarem, as pessoas vão dizer que é importante e ela nem usa.  
**Marcelo Rodrigues (Marcelinho):** eu peça a CPF, gereito grande na esteira ou você quer que eu deixe de pedir isso aí?" É, é um outro que você vai ter que escolher. Vai ser mais ou menos assim.  
**Aurelio Saraiva:** Beleza. M.  
**Gustavo Bertolino:** Beleza, pessoal? Então, acho que dos campos aqui de people eh tem esses pontos para validar e aí o que já tiver eh o que o que já der para ser salvo lá, a gente já pode trabalhar no inersce mesmo que eu entendi aqui vai a princípio a gente tem o esse primeiro campo aqui do estado de nascimento e também da questão da união estável. O resto a gente vai fazer a validação mesmo.  
   
 

### 00:11:16

   
**Aurelio Saraiva:** Isso. O Aner ali tem que validar ali, tipo, se se sempre tem um endereço, se é o endereço que a pessoa informou, se for o endereço que a pessoa informou, por exemplo, né? A gente pode colocar no endereço ali, ó. Beleza, a pessoa é proprietária desse desse endereço que ela colocou, sabe? Então, seria melhor ali. Agora, se às vezes eu não tenho nada a ver com relação, Uhum. Talvez a gente pode botar no dados adicionais isso aí, tá?  
**Gustavo Bertolino:** Boa. Beleza. Então, deixa eu salvar aqui. M.  
**Aurelio Saraiva:** que também fica até estranho, né? Se a pessoa fala que tem uma, se a gente tá pedindo a pessoa ter residência própria, eh, se é só um sim ou não. E a gente não pede nem endereço da pessoa, porque eu imagino que endereço, endereço próprio significa que seja um lugar fácil para eu te achar para fazer a retomada do veículo em caso de naxia. Então eu deveria pelo menos ter o endereço do centro informado. Угу.  
**Gustavo Bertolino:** Boa.  
   
 

### 00:12:19

   
**Marcelo Rodrigues (Marcelinho):** É o o Mas o endereço em si tem, né?  
**Gustavo Bertolino:** É, tem.  
**Marcelo Rodrigues (Marcelinho):** E isso e tem as validações.  
**Gustavo Bertolino:** Só que é lá na tabela de, né?  
**Marcelo Rodrigues (Marcelinho):** Então o endereço em si tem e tem a validação inclusive de comprovante. Aí tem alguns que são turbo, por exemplo, que aí isenta comprovante de residência, mas por padrão dos perfis ali mais normais ali pede comprovante, residência.  
**André Nery:** Eu acredito que esse campo, se a residência própria, foi herdada de home, porque eu acho que não tem tanta relevância para auto saber se é casa própria ou não.  
**Gustavo Bertolino:** Pode andar. É verdade. É bom ponto.  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Gustavo Bertolino:** Às vezes tá mais atrelado a um contexto de de home do que da de autoecity. Porque para autoecity eu entendo assim, a pessoa precisa apresentar um endereço, tipo agora se a residência é própria dela ou não, não tem muito justificativa para nós aqui. O importante é ter um endereço no qual a gente pode localizar para retomada de veículo.  
**Marcelo Rodrigues (Marcelinho):** Isso é, a gente só precisa ver porque às vezes tem validações de BSP.  
   
 

### 00:13:22

   
**André Nery:** Mas acho que a gente nem manda pro BSP. Esse campo Minho, a gente só a gente só ali para fazer o processamento automático, mas aí foi retirado a o time lá de de Alto XP na época retirar esse campo de ser obrigatório.  
**Marcelo Rodrigues (Marcelinho):** É, esse espí fica sem problema.  
**André Nery:** Então hoje não tem quase nenhuma funcionalidade no lado, mas era obrigatório quando caía no quando era feita pela tela do MDO.  
**Marcelo Rodrigues (Marcelinho):** Ele pede no leforme. Isso, você lembra? É lá, né?  
**André Nery:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** Então eu tô achando que realmente isso aí nem usa. Acho que só no MDO pede essa informação. Acho que essa é um candidato a dropar. Realmente é porque na verdade o o que a gente pede é o é aquele que é o intervalo. Qual que era o intervalo de patrimônio, né?  
**Aurelio Saraiva:** o patrimônio.  
**Marcelo Rodrigues (Marcelinho):** Era patrimônio.  
**André Nery:** Угу.  
**Aurelio Saraiva:** É isso aí, esse patrimônio já tem tem lá o propriedade também.  
**Marcelo Rodrigues (Marcelinho):** É verdade.  
**André Nery:** M.  
**Marcelo Rodrigues (Marcelinho):** Isso a gente pede por causa do BSP.  
   
 

### 00:14:30

   
**Marcelo Rodrigues (Marcelinho):** Uhum. Aí, inclusive, a gente tem que fazer se deparar, né? Porque o nosso é um N1, a gente ter que colocar um número lá, né? Que aí o valor total, né?  
**Aurelio Saraiva:** É, lá ele tem o intervalo, pode botar o que quiser, né? Aí é só vocês traduzir, né, pro intervalo que vocês têm os números.  
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Gustavo Bertolino:** Bom, beleza. Se não tiverem mais pontos, eu vou pra próxima tabela aqui, que é a deess.  
**Aurelio Saraiva:** Да.  
**Gustavo Bertolino:** Aí address é mais simples. Só temos esse campo aqui que a gente mapeou que não consta lá em plataforma. Aí de novo, né? Eh, primeiro parece sentido a gente armazenar o tempo de residência que acho que no MDO tem lá, né? Tipo, o tempo que a pessoa é residente naquele endereço e e aí se não fizer a gente nem armazena. Mas se fizer a gente teria que fazer o winerce lá.  
**Aurelio Saraiva:** Tá. É, eu não vejo problema de salvar isso lá, não.  
   
 

### 00:15:35

   
**Aurelio Saraiva:** Tá.  
**Gustavo Bertolino:** Eu acho que é uma faixa, pelo menos no MDO, é uma faixa de tempo lá de 1 a 5 anos, de 5 a 10 anos.  
**Aurelio Saraiva:** Tempo de residência. Qual que seria o o tipo aí? seria número de dias, uma data de início.  
**Marcelo Rodrigues (Marcelinho):** Aí talvez poderia ser anos, né, residência?  
**Gustavo Bertolino:** E aí? É, é.  
**Marcelo Rodrigues (Marcelinho):** Não sei, não sei. Olha aí que a gente fez com a com a renda, né?  
**Aurelio Saraiva:** Eh, a podia sempre ficar, talvez, né? Talvez anos aí.  
**Marcelo Rodrigues (Marcelinho):** Tipo, coloca só o valor, né?  
**Aurelio Saraiva:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Mas a gente coloca em anos, né? Que é improvável na BU ser menos que anos, né?  
**Gustavo Bertolino:** É, deixa eu ver aqui no no na entidade de  
**André Nery:** O o problem o problema é que a gente vai ter que alterar também no no MDO, né? Se for alterar esse campo em anos ou a gente vai pegar fazer um depara.  
**Marcelo Rodrigues (Marcelinho):** Acho que a gente vai ficar convertendo, né?  
   
 

### 00:16:40

   
**Marcelo Rodrigues (Marcelinho):** É, no mapper, né?  
**Gustavo Bertolino:** eu entendo, entendo que seria só no backend, ô André, tipo a o a tradução ali, mas no MDO a gente não mexeria em nada, deixaria ali do jeito que tá.  
**André Nery:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** É, a gente ainda vai ter um trabalho no futuro de tirar esses deparas aí, né, para ficar mais tranquilo, né, mais paraa frente.  
**Gustavo Bertolino:** Hum. Beleza, então já adressei isso. Deixa eu ver se tem alguma coisa aqui. É, acho que do mapeamento é isso. E aí, de employment é realmente a tabela que até o Vini levantou lá o ponto, né, de que é é a tabela que tem menos campos presentes lá em plataforma. Então, a gente armazena bastante coisa aqui no que tange a visão de emprego da pessoa, só que lá em plataforma não é armazenado. Aí, por exemplo, ó, a descrição do trabalho, o job description, eh, é uma coisa que faria sentido a gente, eu acho que o MDO usa esse campo, né, até para não sei se a análise de crédito utiliza da para ver isso.  
**Aurelio Saraiva:** Qual que é a diferença do job description para job details?  
   
 

### 00:18:08

   
**Marcelo Rodrigues (Marcelinho):** Eu acho que é um campo livre job details, se eu não me engano.  
**Gustavo Bertolino:** Hum. Boa. Ja.  
**Marcelo Rodrigues (Marcelinho):** Jobs description não é aquele combo que fala se é alguma coisa de CL.  
**André Nery:** Eh, a será que é a profissão? Acho que esse daí é Oh.  
**Aurelio Saraiva:** É, dá para pegar o, vocês podem pegar também ali uma, sei lá, alguns registros de produção, sabe? e ver o que que os consultores estão colocando ali, tá?  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Eh, mas assim, de qualquer forma, tá, eu não vejo o problema da gente ter o job descrp, tá? Para mim é o campo falido, poderia tá lá, tá? É interessante, né? Ele é opcional, né? Quem quiser usar, coloca ali a descrição do do job da pessoa, tá? O job title, Pereira já tem, né? CNPJ também pode colocar lá, não é um problema. Já tem o company name, bota companyj também. Eh, o outro eh, é, eu acho que porque tá tá me parece tá duplicado, tá?  
   
 

### 00:19:09

   
**Marcelo Rodrigues (Marcelinho):** É, eu acho que um problema seria esse daí mesmo, né? Jop details, né? Ol. Porque pelo que eu lembro é um texto livre.  
**Aurelio Saraiva:** A gente só ter que ver o que que tá ali, tá? Porque eu acho que não faz sentido colocar lá em person, né? Job description e job details. Ou seja, a gente tá gerando uma obrigidade aí, né? Em termos de de campo que ninguém vai saber qual que é a diferença, sabe? Eh, talvez só o pessoal de alto sabe, mas não pelo nome que tá aí. Talvez pelo nome que tá às vezes tá na interface da MBO, na rotina que eles estão fazendo, né?  
**Marcelo Rodrigues (Marcelinho):** Pelo que eu lembro, é um comentário assim, tipo um escrev um detalhe mesmo, um texto livre falando assim, meio que uma defesa, sabe? Então, realmente é muito específico da BU. Isso aí inclusive é para um tratamento acho que manual ali, né?  
**Aurelio Saraiva:** É, talvez a gente possa olhar algum campo tipo observação, coisa do gênero, sabe? Eh, tipo comentários, né?  
   
 

### 00:20:04

   
**Aurelio Saraiva:** Pode chamar de um campo mais mais genérico, né? Para isso, sabe?  
**Marcelo Rodrigues (Marcelinho):** Eh, job description.  
**Aurelio Saraiva:** Porque aí sim, aí eu posso ficar como notas, né?  
**Marcelo Rodrigues (Marcelinho):** Ó, eu peguei aqui, ó, um exemplo, ele varia, ele pode ser um texto um pouquinho mais curto, mas tem uns que são mais longos, ó.  
**Aurelio Saraiva:** Notas de quem tá inserindo essa informação, né?  
**Marcelo Rodrigues (Marcelinho):** Técnico de refrigeração, vendedor autônoma, bióloga responsável técnica. Agora, esse aqui, ó, trabalho com cozinheira particular e também trabalho em restaurante também.  
**Gustavo Bertolino:** É livre, né?  
**Marcelo Rodrigues (Marcelinho):** É um campo livre assim que a pessoa que coloca um comentário meio para defesa.  
**Aurelio Saraiva:** Uhum. E o que que a pessoa colocou no job title aí?  
**Marcelo Rodrigues (Marcelinho):** t\*\*, deixa eu ver. Cook, ó, cook é um é um enum  
**Aurelio Saraiva:** Ah, tá. É, é que aí dá pegar a galera que que tipo não é CT de fato, é um ponto, né? Meio que tem é autônomo, né?  
   
 

### 00:21:05

   
**Aurelio Saraiva:** E a galera assim inventa um monte de nome, né? É tipo a gente aqui que inventa o nome de stingers que praticamente não existe no mercado, né? Deve ter deve ter cinco empresas aqui hoje. Esse nome é até difícil de explicar o que que faz.  
**Gustavo Bertolino:** Mas eu acho que o job title é um é um é uma lista ali no MDL travada com alguns nomes, né?  
**Marcelo Rodrigues (Marcelinho):** explicar. É isso.  
**Aurelio Saraiva:** É, eu acho que vem do Você não vem de Person, ô Marcelo.  
**Marcelo Rodrigues (Marcelinho):** Caram, talvez vem. É, eu não sei. Na verdade, acho que quem preenche é peloforming, né? Eu não sei se isso vai de força.  
**Aurelio Saraiva:** É, mas eu acho que eu acho que a eu acho que a listagem vem talvez de de P, tá? P expõe o edp de job title, tá?  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** Porque se eu não me engano, cara, o nome tem que bater com alguma coisa lá na SCD na hora que eu tô fazendo os processos, tá? Lá de comunicação com o banco, com o Banco Central, né?  
   
 

### 00:21:59

   
**Gustavo Bertolino:** M.  
**Aurelio Saraiva:** Então, dá uma olhadinha, eu acho que vem de lá, tá? Essa essa informação. E se eu não me engano o Job Type, tá aí, posso dar uma olhada depois lá, tá? E acho que o Job Tap verifica se a eh se a profissão tá dentro da lista do de job disponível do Pel, tá? Não é o Enum, tá? É um campo de texto, tá?  
**Marcelo Rodrigues (Marcelinho):** Entendi.  
**Aurelio Saraiva:** Mas eh se eu não me engano, existe uma validação que olha o Iemo, tá? Que tem uma lista gigante, né? Eh, se tá dentro da lista ou não, tá? Justamente por causa desse ponto lá do do paciente, tá? Então é importante saber se você tá usando. Se tiver usando, tá tudo bem já, né? Ou seja, tudo bem. Senão eh tiver tiver usando coisa diferente, vai dar problema na hora de escrever, tá?  
**Marcelo Rodrigues (Marcelinho):** Entendi. É, esse é um ponto importante aí. Acho que o pessoal acho que não tá mapeado, né?  
   
 

### 00:22:59

   
**Aurelio Saraiva:** Não é que olhando agora é que me vê a cabeça também é um negócio meio oculto ali.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Aurelio Saraiva:** Mas beleza, tá? Eu não vejo problema ser o job description ser uma descrição que a pessoa coloca ali, tá? Aí é a gente vai ter que ver o job detail ali, tá? Se for observação da da operação, qualquer coisa assim, né? Aí a gente pode chamar de outro nome, né?  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Tem que entender o que que é essa informação. Ah, os outros ali. Tá, podemos avançar pros outros. Tá tudo bem aqui.  
**Gustavo Bertolino:** Então aqui do job description versus job details, a gente eh manteria só um dos dois.  
**Marcelo Rodrigues (Marcelinho):** é que são duas coisas diferentes, né?  
**Aurelio Saraiva:** Não, assim, é, pode, pode ter os dois, tá?  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** Eita. Não vejo o ponto é eh não faz sentido eu criar um campo dentro de press job description e job detect porque os dois campos são ambíguos, tá? Ponto é tem que entender, beleza?  
   
 

### 00:24:08

   
**Aurelio Saraiva:** O job descriptão da mulher, ah, beleza, sou cozinheiro, blá blá blá, né? E a mim que coloca o que o que ela faz, tá? Mas mas o job dele é usado com quê? Que informação é colocada? Quem coloca é o cliente, é o consultor, sabe? E então vale dar uma verificada o que que é essa informação aí. Eh, porque talvez a gente possa chamar de outra coisa, por exemplo, às vezes é uma uma observação da da operação, tá? Por exemplo, sei lá, ela coloca mais uma defesa ali justificando alguma coisa. Então, poderia ser um campo chamado comentários, notas, descrição, né, observações, né, coisas assim, né, para ficar mais claro que é um um campo de descrição, tá?  
**Marcelo Rodrigues (Marcelinho):** É, inclusive tá parecendo meio que duplicado mesmo, porque olha só, Job Details, ó, sou logista, tá bem bem parecido com o que era de lá, ó. Mas parece ser alguma coisa preenchida pela tela, porque parece mais uma visão da do do cliente, ó.  
**Aurelio Saraiva:** É, ele tem a oportunidade aí, tá mostrando campos duplicados na tela.  
   
 

### 00:25:19

   
**Marcelo Rodrigues (Marcelinho):** Pois é, ó. Agora não sei a diferença. E ó, inclusive, ó, que interessante, esse que tem jobs, não tem jobs description. Aqui eu filtrei pro Created, ó, mais recente, né? dess dessa semana ainda.  
**Gustavo Bertolino:** E na ficha, vocês sabem onde é preenchido isso? Pelo que eu entendi, é aqui nos dados profissionais, né?  
**Marcelo Rodrigues (Marcelinho):** Deixa eu parar aqui o batilhamento na Então deve ser esse rotina no trabalho, eu imagino. Não só ver aí.  
**Gustavo Bertolino:** Vamos ver se lugar.  
**André Nery:** Acho que é aí mesmo.  
**Gustavo Bertolino:** Ixe, aqui já tá fixa descontinuada. Pera aí. Ar uma ficha mais nova aqui. M.  
**Marcelo Rodrigues (Marcelinho):** passar dessa ficha aí, por favor.  
**Aurelio Saraiva:** Já tem prat? Acho que não, né? CNPJ tem que você colocou ali, já tem plataforma na descrição.  
**Gustavo Bertolino:** Como que é? Ali, desculpa. É, você falou que se NPJ posso colocar, mas não tem o campo lá, né?  
   
 

### 00:27:22

   
**Aurelio Saraiva:** Isso, isso não tem o cavale é que você botou aí, é que já tem plataforma.  
**Gustavo Bertolino:** É, entendi.  
**Aurelio Saraiva:** Eu olhei, nossa, mas já tem.  
**Gustavo Bertolino:** Entendi. Não tem, né?  
**Aurelio Saraiva:** Isso é pode ser.  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** A rotina do trabalho pode ser. Quer ver uma ver, cara? O nome da tela não, você pode a Tá beleza. Pera aí. Ja.  
**Gustavo Bertolino:** Aqui endereço.  
**Aurelio Saraiva:** Wow. Faz o seguinte.  
**Marcelo Rodrigues (Marcelinho):** Eu tava procurando aqui pelo banco, mas é que eu não lembro o join aqui.  
**Aurelio Saraiva:** É o seguinte, ó, Marcelinho, se você não achar aí, tá?  
**Marcelo Rodrigues (Marcelinho):** Vocês lembram qual campo que era? Tava procurando por L auto refi BKF applications aqui, ó. Mas eu não lembro qual campo que faz o join lá no Job na na employment employment.  
**Aurelio Saraiva:** que eu ia sugerir para você ir lá na interface, né, e olhar o nome do campo, né, o nome do valor H é direto no HTML ali, inspecionando o elemento ali.  
   
 

### 00:29:21

   
**Marcelo Rodrigues (Marcelinho):** Direto no Amber, né? Você fala aqui.  
**Aurelio Saraiva:** M.  
**Gustavo Bertolino:** Ah, tá tá.  
**Marcelo Rodrigues (Marcelinho):** Acho que tem um aqui, ó. Deixa eu pegar aqui. Ah, meu venceu. Você quer procurar aí?  
**Aurelio Saraiva:** Tá. Não, pera aí. Vai, vai ali, clica naquela setinha ali lá em cima.  
**Gustavo Bertolino:** aqui, né?  
**Aurelio Saraiva:** Isso. E aí arrasta lá em cima do campo. Isso. Até em rot. Isso aí mesmo.  
**Marcelo Rodrigues (Marcelinho):** É que acho que ele não não mostra. Tenta ver pelo Amber. Eu acho que pelo Amber ele. Ah, não, ele não vai falar. ID Amber 3257. Só tem.  
**André Nery:** Não dá para ver lá no no MB Spect, na tabela de de employments que vi que tá preenchido, né?  
**Aurelio Saraiva:** Que bosta. Ah.  
**Gustavo Bertolino:** Vamos ver lá.  
   
 

### 00:30:23

   
**Marcelo Rodrigues (Marcelinho):** É, é bom correlaciona, né?  
**André Nery:** Uhum. Esse é, acho que tem um plan aí, ó.  
**Gustavo Bertolino:** Ah, é employment, não é verdade? Aí já persistiu e o job detals tá vazio.  
**Marcelo Rodrigues (Marcelinho):** Job description, analista de sistema.  
**Aurelio Saraiva:** Так.  
**Marcelo Rodrigues (Marcelinho):** Ué, esse é outro, hein? Ah, tá. Analista de sistema você colocou aonde? rotina não trabalho.  
**Gustavo Bertolino:** Então, rotina ao trabalho é o job description.  
**Marcelo Rodrigues (Marcelinho):** E será que é só no leform?  
**Aurelio Saraiva:** Nossa\! E e o e o job de te tá onde esse negócio?  
**Gustavo Bertolino:** É aí, deixa eu preencher esse eh principal atividade profissional. Será que tem algum campo correspondente aqui?  
**Marcelo Rodrigues (Marcelinho):** Tem que é o job, é o job. Ah, esqueci lá. Aquele que é ID. Ah, é professional status, né?  
**Gustavo Bertolino:** Então, olha só, o job title tá tipo, tá informado.  
**Marcelo Rodrigues (Marcelinho):** Ah, não.  
   
 

### 00:31:32

   
**Marcelo Rodrigues (Marcelinho):** Só assalariado.  
**Gustavo Bertolino:** Então, job title é esse campo aqui, ó, principal profissional e situação profissional é outro campo.  
**Marcelo Rodrigues (Marcelinho):** É verdade.  
**Aurelio Saraiva:** Tá, pera aí, pera aí. Marca ali. Se você marcar, deveria não informado ali, né?  
**Marcelo Rodrigues (Marcelinho):** É, troca, troca e salva, né?  
**Aurelio Saraiva:** Coloca alguma coisa de frente.  
**Marcelo Rodrigues (Marcelinho):** É.  
**Gustavo Bertolino:** E o professional status vai SLT, que é o que tá indicando aqui, salariado. Então, o job title é esse campo aqui, ó.  
**Aurelio Saraiva:** Beleza. Não, job title. OK. O job title.  
**Marcelo Rodrigues (Marcelinho):** Isso. Troca e volta.  
**Aurelio Saraiva:** Acho que você vê que a lista ali é grande, tá?  
**Marcelo Rodrigues (Marcelinho):** Mas só para ver.  
**Aurelio Saraiva:** Então, eh, muito provavelmente essa lista vem de perto, tá? Tenho quase certeza.  
**Marcelo Rodrigues (Marcelinho):** Mas ele não atualizou na tela. Tem que clicar em outra entidade e abrir de novo ali, ó.  
   
 

### 00:32:24

   
**Marcelo Rodrigues (Marcelinho):** no ber porque acho que ele não atualiza automático.  
**Gustavo Bertolino:** Ah, não. Eu vou eu vou atualizar aqui, ó. É isso mesmo. Então, o dob job title é esse principal atividade profissional, enquanto que situação profissional é o professional status.  
**Marcelo Rodrigues (Marcelinho):** É isso aí, ó. Pedidraceiro, ó. É isso aí, ó. e rotina no trabalho.  
**Aurelio Saraiva:** Ok.  
**Marcelo Rodrigues (Marcelinho):** Description.  
**Gustavo Bertolino:** E o job jobs, eu não sei onde que é preenchido. Ja.  
**Aurelio Saraiva:** É, quando a gente dá uma olhada aí, a gente avança pro senhor ficar preso nesse campo aí, né?  
**Gustavo Bertolino:** Uhum. Boa.  
**Aurelio Saraiva:** E ver os outros ali, eu sei de falar ali, por exemplo, que armazena o o número do benefício, né? Cada pessoa seja aposentada. Aí tem ali carteira de classe e o outro é o quê? Ah, para quem empré, tá? Os dois primeiros ali, tá? Eh, eu entendo que isso aí entra como documento persa, tá?  
   
 

### 00:33:52

   
**Aurelio Saraiva:** Esse não entra como dados profissionais. Isso para mim entra lá na categoria de documento, né? Do tipo, sei lá, eh, número de de benefício, né?  
**Gustavo Bertolino:** M.  
**Marcelo Rodrigues (Marcelinho):** Eu acho que vale colocar direcionado person, cara.  
**Aurelio Saraiva:** Portadoria, né? No caso, a carteira de classe é um item do N1, né? E eu passo o número da minha classe, né? Então, para mim, isso tá lá em documento, tá?  
**Gustavo Bertolino:** os dois no caso, né?  
**Aurelio Saraiva:** Isso. Esses dois aí, tá?  
**Marcelo Rodrigues (Marcelinho):** É em person, plataforma person pra gente não confundir. Aí vai para person que agora tô até agora todos em person,  
**Aurelio Saraiva:** Ah, é que a gente fala documento, tá? Documento já dentro de perto, né? Documento dentro de perto, tá? Eh, é uma lista lá, né? Provavelmente ter que criar só um enum de classe. Se não tiver um de classe já, né? Eh, tá ali, tá?  
   
 

### 00:34:48

   
**Marcelo Rodrigues (Marcelinho):** né? O docum é outra coisa.  
**Gustavo Bertolino:** É, eu tô entendendo que vai entrar naquele subobjeto lá de documents, esses esses esses números aqui.  
**Marcelo Rodrigues (Marcelinho):** Isso.  
**Aurelio Saraiva:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Uhum. É, é porque quando a gente fala plataforma é muito abrangente, até existe o documents também, né, que só são os anexos, né?  
**Aurelio Saraiva:** Agora sim. Aí tem esse outro. Para quais empresa a empresa presta serviço, caso a pessoa seja empresária, profissional liberal. Não faço ideia.  
**Marcelo Rodrigues (Marcelinho):** Nossa, eu tô Será que isso é preenchido ainda? Deixa eu ver.  
**Aurelio Saraiva:** Eh, eu tô na dúvida se isso aí tá fto tá isso aí. Eu acho que não, cara.  
**Gustavo Bertolino:** É, ó, tipo, ah, quando eu mudo aqui, ó, tem o detalhe da atividade profissional, ó.  
**Aurelio Saraiva:** para um muda de profissão ali de profissional.  
**Marcelo Rodrigues (Marcelinho):** Ah, é verdade. Tem alguns que alguns que ficam ocultos.  
**Gustavo Bertolino:** Então, por isso que alguns estão preenchidos, outros não.  
   
 

### 00:35:44

   
**Gustavo Bertolino:** O jobs integas, quando é autônomo, o jobs vai ser preenchido.  
**Marcelo Rodrigues (Marcelinho):** Quando é autônomo, é quando ele é autônomo, ele coloca detalhe.  
**Gustavo Bertolino:** Quando não, quando é assalariado, por exemplo, aí o job description é preenchido. Tô tô supondo que é isso. Vou testar aqui.  
**Aurelio Saraiva:** Aham. Não. Sim. Tem dois ali, ó. Rio de trabalho deitado de atividade, né? Tipo, não é para mim, é a mesma coisa.  
**Gustavo Bertolino:** Ah, verdade. É, tem os dois, tem os dois para para autônomo.  
**Aurelio Saraiva:** Não é a mesma, não é a mesma coisa.  
**Gustavo Bertolino:** É, os dois.  
**Aurelio Saraiva:** Não é a mesma coisa para mim.  
**Gustavo Bertolino:** É, é realmente  
**Aurelio Saraiva:** Talvez vale a gente ver aí para deixar um só na interface, né? Deixa só um aliado.  
**Marcelo Rodrigues (Marcelinho):** É, precisava entender, porque isso aí inclusive é a visão MDO. Não precisa também bater com visões de parceiros e de eh deforme. Mas se bem que vai mandar para operação é mais MDO, né?  
   
 

### 00:36:45

   
**Gustavo Bertolino:** isso mesmo. Ó, tipo jobs, é esse outro campo aqui. É, talvez que é o que o Aurélio falou mesmo, tipo, pro prataforma talvez faça sentido ter um campo só, sabe? Textual, detalhando, tipo, o que que a pessoa faz, né?  
**Aurelio Saraiva:** É, o que daria fazer é tentar eliminar um desses campos ali na interface, tá? Acho que não parece que vai surtir nenhum efeito em termos de se botar um sol e tá  
**Marcelo Rodrigues (Marcelinho):** Inclusive esse provided service companies, ele parece ser também um campo livre.  
**Gustavo Bertolino:** Camp. Ja.  
**Marcelo Rodrigues (Marcelinho):** Ah, é isso aí, ó. O preenchimento que eu vi aqui, ó. Varejo, PF, empresas e cliente final, público geral, zelar saúde. É esse tipo de preenchimento. Tá até em branco.  
**Gustavo Bertolino:** É, agora eu preenchi aqui.  
**André Nery:** Esses campos parece meio que redundantes, né?  
**Gustavo Bertolino:** É isso mesmo. É porque poderia tá no job description, né?  
**Marcelo Rodrigues (Marcelinho):** Pois é.  
**André Nery:** Uhum.  
   
 

### 00:38:57

   
**Marcelo Rodrigues (Marcelinho):** Não, inclusive é que eles preenchem, ó, diversos, tá vendo? Então, acho que isso aqui nem é usado na real. Poderia realmente tá junto aí, ó.  
**André Nery:** faz um merge do com job DT, job não sei o quê e coloca tudo em uma exiguição em person.  
**Aurelio Saraiva:** Mais fácil.  
**André Nery:** Ne.  
**Marcelo Rodrigues (Marcelinho):** Inclusive, é raro preencher, viu, ó? Porque só apareceram sete operações. Eu botei limite 30. Então, desde o dia 28 só apareceram sete operações preenchido com esse com essa informação preenchida, então pode ser que seja opcional, tá? É aquilo, né? Às vezes é tipo, ah, sempre preencher assim, continua preenchendo, né? E que pô, acho que vai até adicionar o comentário aí, que são poucos leaders que tem essa informação, né?  
**Gustavo Bertolino:** Ja.  
**Marcelo Rodrigues (Marcelinho):** M. Foram 192 desde o início do mês.  
**Gustavo Bertolino:** leads que contém essa informação.  
**Marcelo Rodrigues (Marcelinho):** Isso que tem note nulo nesse aí. Угуm.  
   
 

### 00:40:44

   
**Gustavo Bertolino:** É, talvez nem faça sentido mesmo, tipo, e aí a gente ter um campo só pra plataforma colocando ali os detalhes do trabalho, né? Uma descrição, detalhamento. Aí tem esse outro campo aqui do tipo com quais com quais bancos a empresa trabalha. Ah, é a empresa, né? O a pessoa ali que é autônoma e tal. caso seja empresária. Aí faz sentido também, tipo, a gente talvez tem entra naquele mesmo ponto de dados bancários, né?  
**Marcelo Rodrigues (Marcelinho):** Essa tem mais preenchimento, ó. 218 preenchimentos. Deixa eu trazer a amostra. Bradesco na Itaú recebe no banco Cressol o leite e no Banco do Brasil as lavouras.  
**Aurelio Saraiva:** Parece que fica do lado de vocês.  
**Marcelo Rodrigues (Marcelinho):** É, parece ser muito específico, realmente.  
**Aurelio Saraiva:** Tá meio tá meio aleatório.  
**Marcelo Rodrigues (Marcelinho):** É, é. Até porque, na verdade, não sei nem se precisa realmente, porque já tem o campo Pix e aí, tipo, Pix ou dados bancários já são obrigatórios. Será que a gente precisa disso, realmente?  
   
 

### 00:42:12

   
**Marcelo Rodrigues (Marcelinho):** Só entender aqui. Bom, não sei, né, se pode ser isso aqui. Acho que é isso aqui é bem que accounts é é o campo da pessoa.  
**Gustavo Bertolino:** Ahã.  
**Marcelo Rodrigues (Marcelinho):** Seria isso? As contas que a pessoa tem, como é que tá o levantamento?  
**Gustavo Bertolino:** Deixa eu ver aqui. É, seria quais bancos a o cliente Ah, não. Quais bancos o cliente do empresário recebe. É isso. Deixa eu ver. Pera aí.  
**Marcelo Rodrigues (Marcelinho):** É, ó, é, se bem que tem businessman aqui também. self employed.  
**Gustavo Bertolino:** É. Quais bancos a o o solicitante trabalha, dado que ele é empresário, quais bancos ele recebe os pagamentos, né?  
**Marcelo Rodrigues (Marcelinho):** Ah, ah, entendi.  
**Gustavo Bertolino:** É algo nesse sentido.  
**Marcelo Rodrigues (Marcelinho):** É, se bem que também tá tá misturado aqui, porque até eh aposentado tem, CLT, tem também. Ah, não. CLT tá, mas tá preenchido o vazio. É, acho que assim, a gente pode pegar esses campos aí que a gente tem dúvida e lá vai com todas as lideranças, comercial, formalização e crédito.  
   
 

### 00:43:42

   
**Gustavo Bertolino:** e crédito.  
**Marcelo Rodrigues (Marcelinho):** E aí a gente bate lá se realmente usa isso daí. E aí, se não for isso, é alguma indine, talvez ali de antifraude também pode ser que use, mas se bem que esses campos livres eles eles não vão usar, né?  
**Gustavo Bertolino:** É, eu acho que não é usado para nenhuma análise, não. Acho que é mais por conta de registro. até tipo algo histórico assim, sabe? Que na época foi é algo isso é algo datado mesmo, sabe?  
**Aurelio Saraiva:** Isso é po, isso é poque criada, gente. Para mim parece po criada para perfil do cliente.  
**Marcelo Rodrigues (Marcelinho):** É,  
**Gustavo Bertolino:** Tipo, fazia sentido lá atrás, hoje nem faz sentido e a gente se armazena por um negócio puramente pro forma mesmo, sabe?  
**Aurelio Saraiva:** É ver se se você, por exemplo, olhar ali e acessar lá o cor, né, e dar um play, por exemplo, nesse campo lá na estrutura de tabela para ver que momento foi criado, né, dá para saber mais ou menos eh talvez a motivação e o PR na época, né, que aí dá para achar o PR que desse convite, né?  
**Marcelo Rodrigues (Marcelinho):** Verdade.  
   
 

### 00:44:40

   
**Marcelo Rodrigues (Marcelinho):** O blame é ótimo ponto.  
**Aurelio Saraiva:** E se se, né, se tiver uma descrição, né, aí você descobre aí, aí você descobre lá que quem colocou foi Aurélio, não botou descrição e eu também não lembro que eu coloquei.  
**Marcelo Rodrigues (Marcelinho):** Acho que vale passar isso. É o blind é complicado, né? Que tem esse side effect. Eu falo toda vez que eu rodo lá, eu vejo lá meu nome.  
**Aurelio Saraiva:** Pode ser usado também.  
**Marcelo Rodrigues (Marcelinho):** Show.  
**Gustavo Bertolino:** Boa. Então, acho que é isso, pessoal. Vou vou reunir esses campos de dúvidas então que ficaram pendentes ali de entender ah, se faz sentido ou não, e reunir lá com o pessoal da operação e líderes ali do do nosso contexto aqui de Autoarket. Vocês tem mais alguma coisa em mente ali para para olhar? senão a gente já finalizou aqui.  
**Marcelo Rodrigues (Marcelinho):** Show. É, talvez possa passar o esse blame aí em vários outros campos também para olhar, né?  
**Gustavo Bertolino:** Boa, boa.  
**Marcelo Rodrigues (Marcelinho):** Aí a gente ter uma noção ali. Pode ser que tem alguma dica.  
**Gustavo Bertolino:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** Mas  
**Gustavo Bertolino:** É, e os demais eu já vou deixar mapeadinho. Os demais que a gente deu OK, eu vou vou deixar mapeadinho ali em uma tarefa pra gente contemplar ali e adicionar no em person na page person.  
   
 

### A transcrição foi encerrada após 00:46:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr