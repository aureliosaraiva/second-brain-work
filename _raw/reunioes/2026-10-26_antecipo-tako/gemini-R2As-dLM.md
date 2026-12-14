# **ð Observações**  

 out. 26, 2026

## **Antecipo + Tako**

convidado [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Antecipo + Tako](https://calendar.google.com/calendar/event?eid=M3NjYTlnb2NnczZkZjVhZm83cDhpNjNidmIgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?usp=drive_web&tab=t.ltrkty4ne914) 

  
  

### **Resumo**

Atualização de serviços e falhas de cartões e integração salarial com a Taco.  
  
**Atualização de Serviços e Falhas**  
Atualização de três serviços para Pon V2 exigirá execução de script. Falhas em transações de cartão geraram erro código 58.  
  
**Integração Salarial com Taco**  
Proposta de conectar antecipação salarial com sistemas de folha da Taco. Desenho do produto envolve etapa B2B e API.  
  
**Decisão de Arquitetura e Cronograma**  
Equipe avaliou opções de arquitetura e escolheu a Opção B. Primeiro caso de uso será testado com colaboradores próprios.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção da opção B para integração de antecipação** A equipe alinhou a escolha da opção B para reescrever o produto de antecipação salarial e o integrador com a Taco, utilizando a Acreditas como o primeiro caso de teste sem adotar a migração prévia do portal de RH como pré-requisito.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva, Amanda Rieth Torbes, Leandro Zacarias\] Estimar Produto: Realizar uma estimativa de alto nível, medida em meses, para as opções de arquitetura do produto de antecipação salarial (especialmente a opção B), considerando o cenário de teste inicial com a Creditas.
  - \[Aurelio Saraiva, Amanda Rieth Torbes, Leandro Zacarias\] Alinhar Opinião Técnica: Documentar a opinião técnica sobre a melhor opção de implementação (opção B) para alinhar o discurso na reunião mensal com a liderança.
  - \[Leandro Zacarias\] Compartilhar Documentação: Compartilhar a documentação das APIs da Taco com Aurelio para auxiliar na análise e estimativa do desenvolvimento.

  
  

### **Detalhes**

**Atualização de Serviços e Inconsistências de Cartões**: Aurelio Saraiva comenta que está atualizando três serviços para utilizar o Pon V2, o que exigirá que a equipe execute o script novamente. Aurelio Saraiva aponta que problemas de atualização de dados e inconsistências em débitos de cartões ocorrem de forma recorrente, sendo resolvidos pelo pessoal diretamente via backoffice, sem a necessidade de ajustes manuais no banco de dados ([00:01:59](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.3ba7x7gj4kon)).

-----

**Relato de Falhas em Transações de Cartão**: Ana Lucia relata que enfrentou falhas em todas as tentativas de passar o cartão durante o horário de almoço, utilizando inserção, aproximação e terminais de autoatendimento sem opção de voucher ([00:03:08](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.qhoo3y3b660l)). Ana Lucia especifica que o sistema apresentou o erro código 58, descrito como transação não finalizada e solicitação para verificar os dados do cartão ([00:04:09](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.3dxcleluk8qa)).

-----

**Proposta de Integração de Antecipação Salarial com a Empresa Taco**: Ana Lucia apresenta uma provocação originada nos produtos de Artec, focando na necessidade de conectar a antecipação salarial a sistemas de folha já utilizados pelos recursos humanos para reduzir o esforço operacional. Ana Lucia menciona que estão conversando com a empresa Taco, por meio da Taco Benefits, para estabelecer uma alternativa e opção para a Creditas ([00:05:26](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.tqwyrqeamwwt)).

-----

**Desenho do Produto e Etapas da Integração com a Taco**: Ana Lucia detalha o desenho do produto discutido com a Taco, que envolve uma etapa B2B com contrato entre a Creditas e o RH para subir a base de vidas, integração via API para habilitar a contratação no aplicativo pela pessoa física, a intenção da Taco de desenvolver um desconto automático na folha, e a geração de boleto para o RH realizar o pagamento e a conciliação ([00:06:37](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.stkiq5n8dtgq)).

-----

**Análise da Arquitetura do Sistema Dexter e Alternativas de Evolução**: Aurelio Saraiva explica que o portal de recursos humanos, a antecipação salarial e as integrações estão centralizados no sistema Dexter ([00:11:18](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.kdu4mb2g7gxb)). Aurelio Saraiva sugere iniciar construindo uma nova solução de integração com a Taco utilizando uma estrutura de base de dados sincronizada com o Dexter, de modo a evitar a reescrita imediata da esteira de contratação e prevenir retrabalho para a integradora ([00:13:27](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.yymchnapqviy)).

-----

**Discussão sobre as Opções de Arquitetura e Desenvolvimento**: Ana Lucia e Aurelio Saraiva estruturam as opções estratégicas: a Opção A/D (conectar a Taco ao sistema legado Dexter), a Opção B (migrar a arquitetura do produto de antecipação e plugar a Taco no novo produto, mantendo o portal de RH legado para outros clientes) e a Opção C (reescrever o portal de RH e a antecipação antes de integrar com a Taco) ([00:18:32](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.9rdn99ajdyhl)) ([00:33:52](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.eiz1bsl06y4e)). Aurelio Saraiva aponta que a Opção A e a Opção D representam a mesma abordagem técnica ([00:32:42](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.kwe4z5mod5k5)).

-----

**Uso do Portal de Desenvolvedores e Natureza das Parcerias**: Leandro Zacarias, Aurelio Saraiva e Ana Lucia debatem o uso do portal de desenvolvedores (\`developer.creditas.com\`) e processos de autenticação de APIs ([00:21:40](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.h5tc7yy9jbtk)). Ana Lucia argumenta que a parceria com a Taco possui uma natureza de produto distinta das parcerias de aquisição tradicionais, como PicPay ou Serasa, exigindo frentes separadas para o gerenciamento de dados da base de vidas ([00:24:25](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.haeldtxdsvi6)).

-----

**Definição de Caso de Uso Inicial e Cronograma de Estimativas**: Ana Lucia propõe que o primeiro caso de uso para testar a integração com a Taco seja realizado com os próprios colaboradores da Creditas ([00:29:14](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.wo4icwopcb9y)). O grupo discute a importância de prever quais dados, como CPF e salário, serão enviados pela Taco para evitar fluxos adicionais complexos. Ao final, o grupo concorda unanimemente em adotar a Opção B como a melhor alternativa técnica e decide preencher estimativas de alto nível para apresentar no dia seguinte na reunião mensal com Sérgio de Artec ([00:30:26](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.mttx7fagop9b)) ([00:35:03](https://docs.google.com/document/d/14fvCaBz8mQ1xyYZPQhpizaW6sZQE4625t0nR2As-dLM/edit?ouid=108913238464406425154#heading=h.y3wa4wabb9qh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=X0ql1HRqczv4cCbpgMcxDxIYOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 26, 2026

## **Antecipo + Tako - Transcrição**

### **00:01:59**

  

**Amanda Rieth Torbes:** Boa tarde.

**Aurelio Saraiva:** Oi,

**Amanda Rieth Torbes:** Tudo bem?

**Aurelio Saraiva:** o negócio de person lá, tá? Eh, eu tinha comentado, eu tô atualizando os três serviços ali para poder usar Pon V2, tá? Aí você não tem que mudar lá também,

**Amanda Rieth Torbes:** Daí o quê?

**Aurelio Saraiva:** não? Então aí vocês vão ter que executar o script novamente, né?

**Amanda Rieth Torbes:** Ah,

**Aurelio Saraiva:** E sim,

**Amanda Rieth Torbes:** mas para atualizar os dados.

**Aurelio Saraiva:** e sim. E aí volta e meia essa questão de cartão volta aparec uns problemas ali de atualização de dados, é inconsistência volmente tem uns problemas na hora de fazer débitos nesse ponto, né? Talvez não tenha surgido nenhum aí,

**Amanda Rieth Torbes:** Uhum.

**Aurelio Saraiva:** mas é recorrente, né? Aí com isso o pessoal consegue resolver direto via backoffice, né? Não precisa ficar fazendo ajuste manual em banco de dados em em registro, né? também.

**Amanda Rieth Torbes:** Entendi. É, não sei se o pessoal da operações tem feito muito isso ou não. Acho que não chega em nós daí, mas tá.

  
  

### **00:03:08**

  

**Amanda Rieth Torbes:** Qualquer dúvida vou est perguntando,

**Aurelio Saraiva:** Нало.

**Ana Lucia:** E aí, tudo bom, gente?

**Amanda Rieth Torbes:** gente. Boa tarde.

**Ana Lucia:** Amanda, usei todo o meu horário do almoço para ficar passando cartão. Todos deram errado.

**Amanda Rieth Torbes:** Que saco. Mas aí tu pensa de inserir ou foi depois só que que teu marido

**Ana Lucia:** Eu,

**Amanda Rieth Torbes:** falou?

**Ana Lucia:** meu marido foi me falando em série. Aí eu tentava aproximar e falar em série. Tomei eu tentei três vezes,

**Amanda Rieth Torbes:** Угуm.

**Ana Lucia:** na verdade no restaurante que eu almocei com ele. Depois eu fui no mercado, tentei duas vezes. E aí no mercado é pior porque eu fui naquele terminal de autoatendimento e não tem opção voucher, tem a opção cartão de crédito, Pix, eh cartão do Pão de Açúcar e tenho débito, alimentação, não tem voucher.

**Amanda Rieth Torbes:** Ага.

**Ana Lucia:** Aí eu selecionei débito, alimentação, não passou. Aí eu selecionei crédito porque eu falei, vou tentar também não passou. Aí depois eu passei na padaria que fica aqui perto de casa.

  
  

### **00:04:09**

  

**Ana Lucia:** Aí lá eu fiz a cagada de fazer a aproximação, falei: "Ô, meu Deus, de novo, moço". Aí enchei o cartão e recusou também. Então,

**Amanda Rieth Torbes:** Ele dá um é que ele daria um erro diferente, né?

**Ana Lucia:** dá quando eu faço a minha parte, certo, né? Que eu não esqueço de inserir o cartão, ele tá dando aquele erro 58, transa, como é que é? É um código específico. Ele dá, ele dá transação não finalizada. Verifica os dados do cartão, código 58.

**Amanda Rieth Torbes:** Nem sei que é o código

**Ana Lucia:** Pessoal,

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** eu vou começando porque a agenda é bem curtinha,

**Amanda Rieth Torbes:** Tá.

**Ana Lucia:** eh, e aí o Zaca depois acompanha a gente, tá? Eh, vou dar um overview aqui rápido porque não sei o quanto Aurélio tá a parte dessa frente, só para Aurélio entender um pouco e a gente se alinhar. Eh, o S tá trazendo uma provocação no nos produtos de Artec, principalmente antecipação salarial, é, nesse momento da gente conectar com algum sistema de folha, tá?

  
  

### **00:05:26**

  

**Ana Lucia:** Que as que os RH já usem. Tem dois motivos aqui, né? Primeiro que a gente não tem que ficar batendo na porta de RH em RH. Então o sistema Folha ele distribui o nosso produto por vários RHs já. Eh, e também tem a redução do esforço operacional dos RHs de ficar interagindo com o sistema que eles já têm e com o nosso sistema, o nosso portal do RH, né? mesmo sendo uma versão nova, aí teria esse trabalho deles. Eh, a gente tá conversando com uma empresa chamada Taco, eu mando aí depois link e tal, eh, fazendo uma aproximação, porque na verdade a gente tá conversando com eles como uma opção pro pro nosso sistema aqui de acreditas, tá? alternativa sior seria ele. Eh, mas aproveitando o que estamos falando, a gente também, a Luía, se aproximou ali para tentar entender se a gente conseguiria fazer um bem bolado. Eh, então a taco ela tem uma área de taco benefits, que então ficam ali produtos de benefícios pros colaboradores dos RHs que usam a taco.

  
  

### **00:06:37**

  

**Ana Lucia:** É, eu demorei para conseguir entender o desenho do produto, tá, que a gente estava pensando em ter com eles, mas fiz umas agendas na semana passada, ali, as documentações que o Zaca já tinha preparado e basicamente,

**Leandro Zacarias:** Boa tarde, pessoal.

**Ana Lucia:** E aí, Isaac, tudo bom?

**Leandro Zacarias:** Bem, desculpem, eu tava numa ligação agora.

**Ana Lucia:** É, eu tava dando contexto para Auréliia. Então,

**Leandro Zacarias:** Tá bom.

**Ana Lucia:** você chegou na parte que eu vou de fato do que que eu consegui somar de coisas aí da

**Leandro Zacarias:** Boa.

**Ana Lucia:** documentação que você deixou.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Falei com a Taco também na semana passada para entender melhor o desenho do produto, tá? Então, na conversa com eles e com com a Carol e com a Luía que rolou na semana passada, eu entendi que, bom, primeiro temos uma etapa de B2B, né? RH Acreditas que tem que estabelecer um contrato para que a gente possa fazer o fornecimento do produto para aquela base de vidas daquele RH, certo? Tipo o que tem hoje no portal do RH. O RH tem que subir uma base de vidas.

  
  

### **00:07:41**

  

**Ana Lucia:** Por quê? Isso é o input para que a gente leia no nosso aplicativo para quem a gente pode oferecer a contratação do produto. A contratação do produto ou antecipação salarial tem que ser a pessoa física, o colaborador.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Só que para ele ver isso no app, a gente tem que partir de uma base de vidas que está habilitada a contratar esse produto,

**Leandro Zacarias:** Sim.

**Ana Lucia:** né? Eh, só que antes disso tem um relacionamento RH ataco, creditas de contrato, de várias coisas e tudo mais que precisa estar estabelecido, quem fica responsável pelo quê.

**Aurelio Saraiva:** О.

**Ana Lucia:** Esse ponto claramente ninguém tinha discutido ainda, tá? E vai ser discutido em algum momento. Eh, então aí tem uma etapa que é a gente receber as informações dessa base de vidas. Isso viria por essa integração com ataco via uma API. E a gente não entrou no mérito se vai ser um hook, se vai ser um pulling, o que que vai ser, mas tem alguma integração, tá? Pra gente habilitar a contratação no nosso app.

  
  

### **00:08:48**

  

**Ana Lucia:** A contratação do produto é nossa, é nosso esteira, a nossa jornada, não tem nada que vai acontecer dentro da taca. Eh, depois tem uma questão de a gente desembolsa, né, pro pro cliente e tal, essa antecipação salarial. Aí tem uma questão de que a taaco tá disposta, eles não têm ainda, mas eles estão dispost dispostos a desenvolver um desconto automático na folha, tá? Ao invés de RH ficar lançando, ah, meu colaborador pediu R$ 1.000, vou lá descontar.

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** A gente comunicando com Taco falaria: "O colaborador pediu R$ 1.000 e aí a própria taco vai na folha e gera uma linha de desconto desses R$ 1.000. Até que beleza?

**Leandro Zacarias:** M.

**Ana Lucia:** Tá? E aí depois tem uma etapa nossa que a gente tem que pegar tudo que daquela empresa e aí o parecido como é hoje, né? a gente gera um boleto para aquele RH, pro RH pagar pra gente e a gente faz a conciliação. Eh, aí eu entendi melhor porque eu falei, gente, a gente tá tendo várias conversas falando de integração. Eu não entendi o desenho do produto, quem faz o quê.

  
  

### **00:10:10**

  

**Ana Lucia:** E aí agora o desenho do produto ficou mais claro na minha cabeça. O primeiro ponto aqui que eu tava pensando é assim, ó. A parte da contratação do produto na pessoa física, ele é nosso, não tem como a gente fugir, né? E a gente poderia usar o produto que tem hoje, que tá todo bugado, ou a gente poderia expor para taco quando a gente tiver o novo produto desenhado. A minha preocupação da gente fazer integração com a taaco via novo produto não é o novo produto de antecipo, mas é a gente atrelar o antecipo ser evoluído com o portal do RH. Isso já começa a ficar muito grande. Por isso que eu chamei essa agenda. Eu queria entender melhor, Aurélio,

**Aurelio Saraiva:** Угу.

**Ana Lucia:** a questão do porquê que eu só posso evoluir o atual produto de antecipo se eu evoluir junto o portal da RH. Meio que pra gente estressar possibilidades entre a gente, sabe? Possibilidade um, produto antecipo como existe hoje, só que ao invés de tá integrado com o portador RH, tá integrado com ataque.

  
  

### **00:11:18**

  

**Ana Lucia:** Eu acho esse desenho ruim. Eu não, eu tenho tentado evitar a gente aumentar a comercialização do produto como tá hoje. Desenho dois, a gente evolui o antecipo, né? Migra de arquitetura e aí a gente integra com ataco, mas fica pendente o portal do RH. Ou cenário três, a gente migra portal do RH, antecipe e só depois disso a gente habilita uma integração com a TACA. Esse cenário me preocupa um pouco mais. Aí eu queria ouvir vocês um pouco das percepções também. Yeah.

**Aurelio Saraiva:** Tá? Eh, eu diria que assim, eh, tá tudo muito amarrado dentro do Dexter, tá na LOL assim, eh, é tudo uma coisa só, portal, assim, não existe portal de RH, antecipo e integração como se fosse coisa separada. Tudo eh, tudo no final do dia é o Dexter, tá? Eh, tudo que a a as integrações chamam nada mais é do que um proxy pro pro Dex, como o Buzz ali, as aplicações que a gente tinha discutido ali na vulnerabilidade, sabe, que rolou PHP. Então, nada mais é do que prox, né?

  
  

### **00:12:26**

  

**Aurelio Saraiva:** Eh, pro Dexter. O portal do RH e também nada mais é também do que um frontend, né? E tem uma aplicação de BFF que no final do dia bate no Dexter também, né? E a contratação é tudo tudo Dexter, tá? Então eh é tudo um um bolovo só, tá? bololão. Eh, o que eu acho que dá para fazer, na minha percepção, eu tava tava pensando sobre isso aí na depois da conversa que eu tive com a Amanda, que a gente desenhou lá, por exemplo, como que o produto de antecipo funciona e todas as etapas, né? Eu tinha até comentado, pra gente pensar no produto novo, acho que a gente precisa pensar eh eh pensar no todo. O todo não significa que eu entro no detalhe em cada pontinho, né? Mas eu, primeiro, pelo menos, eu preciso ter uma um desenho macro de solução do todo, né? Eh, mesmo que seja um pouco mais alto nível, depois a gente fatia a as entregas, né? Eu preciso gastar dias, né, fazendo descobro da melhor melhor descobro para ser.

  
  

### **00:13:27**

  

**Aurelio Saraiva:** Eh, perfeito. E e partindo da daquela conversa, eh, o que eu enxergo que daria a fazer é a gente construir, começar pelas pelas integrações, sabe? tem uma solução nova de integração com a TACO e ela fazendo eh na uma nova estrutura de base de dados nosso que tem de vida, estrutura de de empresas, né, com novo caminho de integração e a gente sincronizar com o Dexter também. Ou seja, a aplicação ela vai fazer uma bifocação tanto pro Dexter quanto pro quanto para pra solução nova, tá? Eh, isso permite com que a gente continue utilizando a esteira de a esteira de contratação de de antecipo, né? eh, sem que eu precisa reescrever ela nesse momento, sabe? E aí a gente começa a evoluir tanto a parte da integração quanto o portal do RH. Ou seja, eu eu começo por esse per assim, porque isso isso é o que dá mais trabalho pra gente, porque se eu começar pela parte de antecipo e falar depois pro H, olha, olha, vocês vão ter que se integrar a versão antiga e depois eu vou ter que falar para vocês, ah, agora vocês têm que sair da versão antiga e ir paraa versão nova para usar o novo antecipo, o impacto é é muito maior,

  
  

### **00:14:36**

  

**Leandro Zacarias:** M.

**Aurelio Saraiva:** porque eu vou gerar o dobro do trabalho, né? Eu vou gerar uma percepção ruim, na verdade, até pro para quem tá se integrando no caso ATCO, né, de que talvez seis meses depois eu vou ter que falar: "Olha, eh, eu preciso que você reconstrua porque a gente fez uma nova plataforma". Então, seria melhor que eles integrassem em cima de alguma coisa que eh eles não tivessem que editar no curto. para eh no curto espaço de tempo, né, que a gente resolvesse o nosso problema interno internamente entre nós e não propagasse esse problema pro paraas integradoras, né?

**Ana Lucia:** Mas assim, ó, desculpa que meu ticote teco não tá lincando. Se eu for começar um produto do antecipo do zero, do zero, vou usar o orquestrador lá de Alquet, vou usar persons. Por que que essa jornada E aí vou, beleza, vou vou explicar de novo. essa jornada de contratação do anticipo, eu tô fazendo ela toda nova e aí eu não vou não vou dar neste primeiro

**Aurelio Saraiva:** Mhm.

**Ana Lucia:** momento essa experiência pros RHs que estão no portal do RH

  
  

### **00:15:43**

  

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** nesse primeiro momento. Ao invés de integrar com o portal do RH, essa nova experiência vai estar integrada com ataco. A parte de portal de RH a gente não vai ter porque a gente vai usar a integração com o ataco. Depois eu venho numa segunda entrega que não precisa ser super sequencial o desenvolvimento. Eu posso ter, a gente pode ter alguém do time trabalhando no portal da RH enquanto isso aqui tá acontecendo, beleza? Só que depois o portal do RH ele entra como outra forma de chegar no produto do antecipo, de gerenciar as coisas, etc. Por que que isso não é viável? Porque para eu fazer um produto novo de antecipo, mesmo que eu faça essa parte com os RHs via integrador, por que que eu teria que migrar o nosso portal? M.

**Aurelio Saraiva:** Não, eu não preciso migrar o portal, posso fazer só o integrador, tá na Lor? Tá? O que eu digo assim, a gente pode fazer o integrador com ataco novo, tá? Ou seja, eles vão sincronizar todo, fazer todo o processo ali via a o novo novo sistema.

  
  

### **00:16:48**

  

**Aurelio Saraiva:** E a jornada de contratação do do consignado continua consignado do antecipo, continua igual como tá hoje via Dexter, né? Só que eu tenho esse novo modelo de integrador, né? Eh, utilizando. Eu não vou gerar retrabalho para para TAC, tá? Em paralelo, tá? Eh, a gente pode ter uma outra frente trabalhando no portal do RH usando já o novo a nova base de dados de experiência de empresas e de vidas, tá? Eh, ou seja, teoricamente, se eu faço isso, né, eu já consigo falar para para alguns RHs, inclusive que usam, que já tão integrado com a gente, que não tem integração com a Tótons da vida, né, que ele já pode utilizar o novo portal de RH, sabe? Eh, e validando mesmo com o antecipo ainda rolando na na estrutura do dex ainda, tá?

**Ana Lucia:** Não, mas é isso que eu queria evitar.

**Aurelio Saraiva:** E em não,

**Ana Lucia:** Eu não queria mais vender o antecipo no

**Aurelio Saraiva:** então então a gente não precisa fazer não.

**Ana Lucia:** Der,

**Aurelio Saraiva:** Então a gente precisa fazer não,

  
  

### **00:17:45**

  

**Ana Lucia:** entendeu?

**Aurelio Saraiva:** você não, pera aí. Você não quer vender, mas eu antecipo no dex.

**Ana Lucia:** Ó, eu vou eu vou desenhar,

**Aurelio Saraiva:** Você quer,

**Ana Lucia:** pera.

**Aurelio Saraiva:** você quer fazer uma esteira inteira?

**Ana Lucia:** Eu quero fazer um novo produto de antecipo sem usar nada do Dexter, conectando na tapa.

**Aurelio Saraiva:** Tá. Tá beleza. Então tá. Right. a gente faz, então não funciona.

**Ana Lucia:** Funciona ou não funciona?

**Aurelio Saraiva:** Eh, o que eu tô tentando resolver aqui é o tempo de desenvolvimento, né? Eh,

**Ana Lucia:** Ah, não.

**Aurelio Saraiva:** qual que é o,

**Ana Lucia:** Tudo bem.

**Aurelio Saraiva:** eh, tipo, a entrega, sabe? Eh, tipo, tô pensando em fazer fazer a mente, porque se for pensar, é, é um desenvolvimento longo ainda, sabe? Não é um desenvolvimento de um mês,

**Ana Lucia:** Só o produto do antecipo. Só o antecipo.

**Aurelio Saraiva:** é só o só não só de antecipo.

**Ana Lucia:** Sem falar de portal de RH.

**Aurelio Saraiva:** Eu preciso, eu tenho política, eu tenho regras ali assim, eh eu tenho que construir uma experiência inteira novamente, tá?

  
  

### **00:18:32**

  

**Aurelio Saraiva:** Por mais que a gente já tenha os componentes tudo pronto, tá? É assim, não é não é um trabalho de um mês, né? Porque assim,

**Amanda Rieth Torbes:** Quando tu fala de experiência são,

**Aurelio Saraiva:** eh,

**Amanda Rieth Torbes:** a gente tá falando de ser outro aplicativo.

**Aurelio Saraiva:** não, o mesmo aplicativo, só que eh muito provavelmente um mini app, né, do mobile diferente, né?

**Amanda Rieth Torbes:** M.

**Aurelio Saraiva:** Ah, eu só sei a favor da da do Big Bang, tá? Ô nossa, alguém te chamou de esse dia. Te chamei de agora.

**Ana Lucia:** Pois é, né, cara? Estranhíssimo. Mas tudo bem.

**Aurelio Saraiva:** Nossa, eu fiquei de cabreiro.

**Ana Lucia:** Ó, opção A,

**Aurelio Saraiva:** Eh,

**Ana Lucia:** eh, conectar taco na esteira como está legado. Certo? Isso é uma opção que eu acho horrível.

**Leandro Zacarias:** Угуm.

**Ana Lucia:** Opção B, criar, migrar, né? Migrar o novo migrar o antecipo de arquitetura e plugar ataco no novo produto.

**Leandro Zacarias:** Seria estrangular o antecipo, né?

**Ana Lucia:** Isso. Só que aqui nessa opção B, o portal do RH ainda tá lá.

  
  

### **00:20:01**

  

**Leandro Zacarias:** Uhum.

**Ana Lucia:** O os RHs que usam o portal do RH tão usando o produto antigo

**Leandro Zacarias:** Uhum.

**Ana Lucia:** e o portal do RH. Como tá?

**Leandro Zacarias:** Sim, mas tá abstraída.

**Ana Lucia:** Eh,

**Aurelio Saraiva:** É,

**Ana Lucia:** Eh

**Aurelio Saraiva:** nesse ponto aqui, a estratégia é a mesma que a gente adotou no Auto Zac, não sei se você quanto que você tá podendo, sabe? A gente realmente construiu um produto totalmente novo, assim,

**Leandro Zacarias:** Mhm.

**Aurelio Saraiva:** zero conectividade entre um e outro. E aí a gente foi tombando cliente nesse caso,

**Leandro Zacarias:** Угу.

**Aurelio Saraiva:** né? Nesse caso aqui é, a gente tá começando pela TACO, a Taco é um cliente, né? E todos os RH que ela tá debaixo dela tomba junto, né? Ou seja, aí depois a gente teria que fazer o tombamento de outros RH, outras empresas, por exemplo, Tótons da Vida ou outras empresas assim, né?

**Leandro Zacarias:** Угу.

**Ana Lucia:** Ah, então a gente tem essas três opções. Alguém vê mais alguma opção que eu não tô imaginando aqui?

  
  

### **00:20:51**

  

**Leandro Zacarias:** Угуm.

**Ana Lucia:** Então, a opção C é só conectar tago, taco quando a gente tiver o novo antecipo.E o novo portal do RH, eu acho que é a pior de todas,

**Aurelio Saraiva:** É,

**Ana Lucia:** porque vai demorar muito.

**Aurelio Saraiva:** eu teria uma uma opção uma opção D aí analog que é o que eu o que eu tava comentando, sabe? E a gente consegue fazer toda a parte de integração nova, tá? eh de integração nova, por exemplo, com eh com ataque, né? E aí e eu não mexo, por exemplo, na esteira de contratação, continuo usando a esteira de contratação do antecipo do jeito que tá hoje,

**Ana Lucia:** Mas não é isso aqui.

**Aurelio Saraiva:** né? Esse aí, esse aí não, esse aí eu tô integrando, eu tô integando, eu tô fazendo com que ataque se integre diretamente ao Dexter, que é o que eu não gostaria. Por quê?

**Leandro Zacarias:** Sim,

**Aurelio Saraiva:** Porque depois de seis meses eu vou ter que falar para ele.

**Ana Lucia:** Hum.

**Aurelio Saraiva:** Olha, agora você vai ter que trocar todas as de integração.

  
  

### **00:21:40**

  

**Leandro Zacarias:** P nova. Угуm.

**Ana Lucia:** Tá. Então, a opção D é a gente evolui a parte dos integradores, mas fica no produto antecipo legado.

**Leandro Zacarias:** A,

**Ana Lucia:** É isso.

**Aurelio Saraiva:** Isso.

**Leandro Zacarias:** o objetivo,

**Aurelio Saraiva:** Contratação.

**Leandro Zacarias:** o objetivo seria aquele open benefits, mas eh lembra daquele open benefits que seria uma PI,

**Aurelio Saraiva:** Isso.

**Leandro Zacarias:** né, genérica, né? Esse seria o objetivo final, né?

**Aurelio Saraiva:** É esses open bank aí, isso aí não não vai rolar não.

**Leandro Zacarias:** abandone esse nome,

**Aurelio Saraiva:** Assim a gente a a gente não tem força de mercado para poder criar uma

**Leandro Zacarias:** né? Mas sim, não.

**Aurelio Saraiva:** especificação.

**Leandro Zacarias:** Sim. Se for open banking de benefícios, né? O Mas o ideal também seria ficar naquele portal de acquisition, a documentação, aquele aquele Tá.

**Ana Lucia:** Eu acho que eu acho que não,

**Aurelio Saraiva:** Sim.

**Ana Lucia:** eu acho, tá que não tem nada a ver com o que existe.

**Aurelio Saraiva:** Hum.

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** É, é que tem um portal que existe, né?

  
  

### **00:22:33**

  

**Leandro Zacarias:** É aquele portal de documentações,

**Aurelio Saraiva:** A gente tem um portal de parceiros BB.

**Leandro Zacarias:** parceiros.

**Aurelio Saraiva:** Eh,

**Leandro Zacarias:** Isso,

**Aurelio Saraiva:** existe um existe um é um endereço, não é de específico de acquisition, tá?

**Leandro Zacarias:** tá?

**Aurelio Saraiva:** Existe um um endereço chamado developer.creditor.com, que, ou seja, eu tenho a IPA de qualquer tipo de integração genérica da Creditoras,

**Leandro Zacarias:** Isso é o portal de desenvolvimento,

**Ana Lucia:** Isso sim.

**Aurelio Saraiva:** né?

**Leandro Zacarias:** né?

**Ana Lucia:** É isso,

**Leandro Zacarias:** De tá aqui

**Aurelio Saraiva:** é que hoje que mantém é o existe Что?

**Ana Lucia:** eu concordo. É, hoje eu concordo que a nossa documentação de integração tem que estar

**Leandro Zacarias:** eles cuidam, né?

**Ana Lucia:** lá eh pra gente

**Leandro Zacarias:** Aham.

**Ana Lucia:** compartilhar com a TACO, porque a gente não vai integrar com RH.

**Leandro Zacarias:** Perfeito.

**Ana Lucia:** No limar, a gente nem precisava dessa documentação exposta no limar.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** A gente podia só mandar para TAP para simplificar ele,

**Leandro Zacarias:** Sim.

**Aurelio Saraiva:** Угу.

**Leandro Zacarias:** um PDF para eles.

**Ana Lucia:** porque eu vejo que o ciclo de parcerias de venda dos nossos produtos e o ciclo com o produto aqui, com esses produtos com RHs é diferente.

  
  

### **00:23:30**

  

**Ana Lucia:** Uma coisa é o vender, uma coisa é a venda indireta de um produto como é equity auto equity, que é o que o pessoal em Aquisition faz com parcerias. Isso aqui é outra coisa, é uma venda B2BC.

**Leandro Zacarias:** Uhum. Mas, mas desenvolve nesse caso é um parceiro, né? Não encontrou outro nome a não ser um parceiro. Não, ele não poderia,

**Ana Lucia:** É um parceiro, é um parceiro,

**Leandro Zacarias:** ele não poderia fazer uso do mesmo cadastro,

**Ana Lucia:** mas é diferente. Não é muito diferente o ciclo Zaka.

**Leandro Zacarias:** mas é, mas pelo menos no nesse portal que existe hoje, o conteúdo que tem lá hoje de benefícios, o a autenticação é por esse cadastro, né? É provido pelo mesmo cadastro.

**Aurelio Saraiva:** Sim, sim. É mesmo mesmo cadastro, tá? ali é o mesmo processo de autedicação,

**Leandro Zacarias:** Uhum.

**Aurelio Saraiva:** mesmo processo de acesso aos IPA,

**Leandro Zacarias:** Ehum.

**Aurelio Saraiva:** eh é tudo tudo tudo igual, né? Mas mas acho que isso não,

**Leandro Zacarias:** A gente teria que separar.

  
  

### **00:24:25**

  

**Aurelio Saraiva:** mas assim não não eh a gente continua igual, tá? Nesse mesmo processo,

**Leandro Zacarias:** Tá.

**Aurelio Saraiva:** tá? A gente tem segregação para gerenciar isso aí, tá?

**Leandro Zacarias:** Tá bom.

**Aurelio Saraiva:** Eu acho que talvez o ponto da Lou que eu acho que não vale o esforço da gente ficar eh eh pensar muito no portal lá de desenvolvimento lá,

**Leandro Zacarias:** Угуm.

**Aurelio Saraiva:** porque eh a gente eh as empresas foram integrar e assim depois que integrou ela só vai precisar daqui sei lá um ano lá uma coisa assim, não é um negócio tão recorrente de ir de volta de integração, né?

**Ana Lucia:** Não.

**Aurelio Saraiva:** Mas assim o custo,

**Ana Lucia:** E é diferente a natureza dos produtos.

**Aurelio Saraiva:** mas é, mas o custo é baixo até colocar lá,

**Ana Lucia:** É bem diferente.

**Aurelio Saraiva:** tá? Na assim, a aplicação ela vai gerar o open e ela vai jogar lá, tá? Então,

**Ana Lucia:** Não, eu entendo. Minha preocupação só é a gente tá colocando como coisas iguais ou parecidas. A parceria que a gente faz com PicPay, com Serasa e isso aqui são produtos completamente diferentes.

  
  

### **00:25:16**

  

**Ana Lucia:** Tem características semelhantes no sentido de que exige uma integração, tem uma autenticação, autorização de ape e etc, mas em termos de produto são produtos completamente diferentes, né? Então, por exemplo, eu precisar de dados ali da base de vidas, são frentes separadas. Eu prefiro que nasça separado e lá na frente, se a gente achar que tiver que juntar junta, do que a gente quebrar a cabeça agora para fazer esse fluxo com os RHs encaixar na mesma esteira de parcerias que a exition já tem e depois a gente descobrir que tentou juntar coisas que não se encaixam, sabe? M.

**Aurelio Saraiva:** Ah, tá. Mas mas eu eu não tô pensando em fazer essa junção aí, não, tá? Eh, não, assim, existe a única coisa em intersecção que vai existir, tá? Eh, em termos de aplicações é o serviço de pattern. Esse é o único serviço que vai ter intersecção para cadastrar as empresas parceiras, seja ela de eh seja ela de produto de autoecet, né, homect e de benefício. E ali a gente vai ter isso ali.

  
  

### **00:26:20**

  

**Aurelio Saraiva:** Depois disso ali eu tenho eu tenho a base de vida que tá fora da de Patrima, porque não é o time que não é o time que gerencia, né? Não é o time de Arquisition que gerencia esse processo. Esse é o único ponto que a gente vai centralizar, tá?

**Amanda Rieth Torbes:** tá assim, entre várias livras, mas ali entre a opção ve a opção D, na opção B a gente tá falando que a gente vai tirar tudo do Dexter, né? Então seria realmente fazer eh criar o novo serviço eh que seria esse o antecipo, certo?

**Ana Lucia:** É, a gente tem que criar Wui.

**Amanda Rieth Torbes:** Yeah.

**Ana Lucia:** a nova parte de integração e o novo antecipo. A gente na opção B,

**Amanda Rieth Torbes:** Tá.

**Ana Lucia:** a gente só não coloca o evoluir o portal do RH como uma como um pré-requisito.

**Amanda Rieth Torbes:** Tá. Tipo, na B e na D a gente iria fazer a integração e só na B a gente faria a migração ali do serviço, porque na D a gente criaria esse proxy, né, digamos assim, né, essa porta de entrada para mudar os dados.

  
  

### **00:27:24**

  

**Amanda Rieth Torbes:** E o admin ele vive nos dois.

**Ana Lucia:** Uhum.

**Amanda Rieth Torbes:** Toda essa parte de cadastrar as empresas e tal, ele continua nos dois,

**Aurelio Saraiva:** Não, o admin ele só existe na opção que eu ainda dependo do Dexter.

**Amanda Rieth Torbes:** tá? Porque senão então o cadastro da empresa também mudaria. Então no caso ali da B da migração, teria toda aquela lógica também que a gente comentou que teria que ter um outro serviço de cadastro de empresa e tal e tudo mais.

**Aurelio Saraiva:** Isso, isso que aí é o patron. Aí eu vou ter que ter um serviço que ela de vidas também, né? Tem tem que refazer a esteira, tá? De todas as opções aqui, tá? Eh, a B é a única que não usa o Dexter inicialmente, tá?

**Ana Lucia:** Não, a C também.

**Aurelio Saraiva:** Hã?

**Ana Lucia:** AC também. A C é a pior que eu tenho que reescrever até o portal do BRH.

**Aurelio Saraiva:** Ah, tá. Sim, isso sim.

**Ana Lucia:** É. Yeah.

**Aurelio Saraiva:** É isso.

  
  

### **00:28:10**

  

**Aurelio Saraiva:** A a C

**Amanda Rieth Torbes:** O portal do RH ele não sendo reescrito, tipo assim, na integração ataco vai mandar as informações ali de cadastro de vida, quem são os os funcionários, a o os salários e tudo mais, ao invés de imputar isso no portal, certo? E aí o que ele vai fazer na prática no portal é aceitar se a pessoa vai receber o antecipo ou não e aí gerar o boleto e fazer Ah,

**Ana Lucia:** Não tem portal com Táco não existe portal

**Amanda Rieth Torbes:** ele não vai usar o portal, tá? Ele não vai usar nenhum legado,

**Ana Lucia:** não.

**Amanda Rieth Torbes:** tá?

**Ana Lucia:** É,

**Amanda Rieth Torbes:** Tá.

**Ana Lucia:** todas as opções com ataco, é, é para não resistir o uso do nosso portal. Tudo que o RH precis fazer vai acontecer no sistema da taco, tá?

**Amanda Rieth Torbes:** Так.

**Ana Lucia:** a taco,

**Leandro Zacarias:** Eu

**Ana Lucia:** ela substitui o portal do RH nesse nesse relacionamento.

**Leandro Zacarias:** sei que não, nesse caso não é estratégico, mas a ataco poderia até liberar a simulação no no sistema deles também pro pro colaborador, né?

  
  

### **00:29:14**

  

**Leandro Zacarias:** Mas aí o a gente não iria usar o app da Creditas, né?

**Ana Lucia:** É, aí eu acho que começa a complicar e assim a gente acho que assim existe também uma ideia de

**Leandro Zacarias:** Uhum.

**Ana Lucia:** primeiro a gente fazer um teste com acreditas,

**Leandro Zacarias:** Aham. Угу.

**Ana Lucia:** só colaboradores creditas eh fazerem a contratação pela TACO. Esse teste dando certo, evoluindo, aí sim a gente começa a pensar em expandir como um produto para outro outros RHs,

**Leandro Zacarias:** Угу.

**Ana Lucia:** tá? Então, a ideia é que a gente a gente mesmo, acredita, se fosse o primeiro cliente ali de teste com essa integração da coma eh faltou um minuto, mas o que que eu precisava que a gente deve ser uma pensada? Yeah. Qual que é a melhor opção pra gente?

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** A gente acha e uma ideia muito dedo para cima, alto nível de tempo dessas coisas. Isso aqui, gente, não adianta ficar criando spike pro time aprofundar e etc, porque senão eles vão ficar perdidos, vão ficar semanas se debatendo. Então, assim, pra gente passar por uma visão executiva, amanhã tem mensal com o Sérgio de Artec, tá?

  
  

### **00:30:26**

  

**Ana Lucia:** Então, uma visão alto nível, eu vou levar que a gente tem essas quatro opções. gente em tecnologia acha que a opção melhor é tal e o tempo mais

**Leandro Zacarias:** Ja.

**Ana Lucia:** ou menos que a gente estima para fazer cada uma dessas opções,

**Leandro Zacarias:** Угуm.

**Ana Lucia:** eu vou precisar levar Tá.

**Leandro Zacarias:** Você

**Aurelio Saraiva:** Okay. É,

**Leandro Zacarias:** podem

**Aurelio Saraiva:** a, a gente já sabe se ato vai mandar todos os dados que a gente tem aí, eh, do colaborador, como é que vai funcionar essa questão do, eu acho que a gente pode ver depois também, mas é assim, eh, uma coisa,

**Ana Lucia:** considera que eles vão mandar tudo parte dessa premissa, até porque eles estão dispostos a desenvolver o que precisar do lado deles, tá?

**Aurelio Saraiva:** tá, porque um um dos complicadores aí assim que a gente tem, tá, com relação a a vários integradores com RH, é TRH que manda CPF, TRH que manda só e-mail, TRH que manda salário, TRH que não manda salário, manda só eh a margem disponível. E isso é o que geralmente aumenta a complexidade para caramba no modelo de contratação, né?

  
  

### **00:31:41**

  

**Aurelio Saraiva:** Agora, se atac, por exemplo, mesmo que seja acreditas, tá? Ou seja, acreditas ele mandar o o CPF e o salário da pessoa e tudo mais, a gente consegue passar. Isso de certa forma simplifica radicalmente a a complexidade de contratação, porque eu consigo identificar rápido o cliente, né? Eh, e consigo já oferecer e fazer os cálculos todo, né?

**Ana Lucia:** Tem a documentação que o Zaka preparou, acho que ele pode compartilhar com você. E a gente tem as APS da Taco. Em teoria me parece que tem tudo, tá? Tá, Aurélio.

**Aurelio Saraiva:** Tá legal? Porque aí eu acho que é legal a gente deixar, por exemplo, ó, a primeira entrega vai ter esses uses aqui, vai suportar todas as empresas que a gente tem. Não, não suporta porque tem empresas que não vão mandar o salário da pessoa, tem empresas que não vão mandar o CPF. Ou seja, aí eu tenho que fazer coletar o oler da pessoa, fazer reconhecimento, bá bá, né? Uma série de fluxos adicionais, né? que a gente não tem previsto numa primeira primeira entrega, tá?

  
  

### **00:32:42**

  

**Aurelio Saraiva:** Eu acho que é legal a gente ter esses disclaim aí, tá?

**Ana Lucia:** Tá bom. Eu coloco que o que a gente tá falando aqui é para um primeiro use case com a própria acreditas.

**Aurelio Saraiva:** Perfeito.

**Ana Lucia:** Eh, como é que vocês preferem fazer assim essa estimativa dedo para cima? Vocês querem dar uma pensada? E vocês preenchem aqui para mim até umas 4, 5 horas.

**Aurelio Saraiva:** Pode ser. Eu já vou,

**Ana Lucia:** Pode ser.

**Aurelio Saraiva:** eu assim, eu posso ver daqui a pouco já saindo da reunião aqui, eu já vou dar uma analisada.

**Ana Lucia:** Ó, só repassando. Opção A, a gente conecta na taco na esteira como ela está, na esteira legada. a gente só reescreve o integrador, mas a contratação do antecipo ela segue no Dexter e etc e tals.

**Aurelio Saraiva:** Ah, mas isso se repete com a E agora agora eu tô entendendo, tá? A opção A e a opção D é a mesma coisa. Então,

**Ana Lucia:** A opção B, a gente reescreve o produto, a contratação do do antecipo e a gente reescreve o integrador.

  
  

### **00:33:52**

  

**Ana Lucia:** Ou seja, quem vier pelo fluxo taco vai cair completamente numa esteira nova que não conversa mais com o Dexter. Mas quem os RHs que hoje já estão conectados no portal do RH continuam tanto contratando o produto na esteira legada quanto usando o portal do RH como tá hoje. Certo? Beleza? Opção C, a gente tem a opção C, é eu migro o portal de do RH de tecnologia, eu migro, antecipo e só quando essas coisas tiverem novas, eu crio a nova forma de integrar e uso a taco como primeiro case. E opção D, eu evoluo a parte dos integradores. Ah, então já é a mesma coisa mesmo,

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** tá?

**Aurelio Saraiva:** É,

**Ana Lucia:** Então são são três.

**Aurelio Saraiva:** mas ô,

**Ana Lucia:** Beleza?

**Aurelio Saraiva:** ô, Anal, assim, eh, eu não sei o qual que é a relevância da opção C, tá? minha minha percepção, porque assim, a nem a opção B é,

**Ana Lucia:** É só porque eu acho que o Sérgio pode perguntar só.

**Aurelio Saraiva:** tá? Porque a opção B, opção C, na verdade é corte de fita, né, no final do dia, né?

  
  

### **00:35:03**

  

**Aurelio Saraiva:** Eh, é uma questão de eu fatiar as fituras, né? Nenhuma das duas vai,

**Ana Lucia:** É.

**Aurelio Saraiva:** nenhuma das duas vai suportar o RH completo do que a gente tem hoje.

**Ana Lucia:** Uhum. Sim.

**Amanda Rieth Torbes:** Naluna,

**Ana Lucia:** Beleza,

**Amanda Rieth Torbes:** só para prender também a estimativa para essa,

**Ana Lucia:** gente.

**Amanda Rieth Torbes:** porque assim, vai ter várias coisas que a gente não sabe, né? Estamos assim para fazer essa estimativa.

**Ana Lucia:** É estimativa alto nível,

**Amanda Rieth Torbes:** É.

**Ana Lucia:** gente.

**Amanda Rieth Torbes:** Aham.

**Ana Lucia:** É a estimativa padrão meses,

**Amanda Rieth Torbes:** Tá.

**Ana Lucia:** tá?

**Aurelio Saraiva:** Что?

**Amanda Rieth Torbes:** Tá.

**Ana Lucia:** Ah, isso aqui deve levar mais com as informações que temos até o momento, pra gente lançar um primeiro case com acreditas pra gente testar o produto, a gente imagina x tempo, alto nível de novo. Acho que não vale parar time, colocar spike e n vai levar muito tempo e eles vão errar também. Isso é uma realidade,

**Amanda Rieth Torbes:** S

**Ana Lucia:** tá? Então, acho que é melhor a gente aqui.

  
  

### **00:35:58**

  

**Ana Lucia:** que dá d dar uma visão só pra gente ter uma ordem de grandeza, pra gente não falar com o Sérgio amanhã em cima do nada, porque levar coisa pro Sérgio sem falar escop e tempo é a mesma coisa que não levar e esperar para apanhar. Beleza?

**Amanda Rieth Torbes:** Так.

**Ana Lucia:** Aí vocês voltam então com essa estimativa e na visão de vocês, só para fechar, eu sei que a gente já passou,

**Amanda Rieth Torbes:** Eu

**Ana Lucia:** eh, qual é a melhor opção na visão de vocês? pra gente levar um posicionamento de tecnologia. Nós de tecnologia achamos achamos que o melhor caminho é,

**Aurelio Saraiva:** B.

**Amanda Rieth Torbes:** vejo Tina com essa visão também, tá?

**Leandro Zacarias:** Eu acho que é a B também.

**Ana Lucia:** eu também acho que é a B, por isso que eu já tinha pensado nela. Tá bom? Eh, aí a gente tem que ter a estimativa do tempo de migrar o antecipo para para pra gente dar isso aqui. Mas tá bom. Eu espero vocês no assiná bom.

**Aurelio Saraiva:** Tá bom.

**Ana Lucia:** Obrigada.

**Leandro Zacarias:** Tá bom.

**Ana Lucia:** Beijo. Tchau. Tchau.

**Aurelio Saraiva:** Tchau.

**Leandro Zacarias:** Eu marquei você lá no na T que tem a doc testou o

**Aurelio Saraiva:** Ah, valeu.

**Leandro Zacarias:** N.

**Ana Lucia:** Ainda vou testar. Calma.

**Leandro Zacarias:** Tá bom.

**Ana Lucia:** Eu gastei meu almoço inteiro batendo perna perto de casa,

**Leandro Zacarias:** Não deu certo, né?

**Ana Lucia:** testando coisa. Não passei nenhum.

**Aurelio Saraiva:** Lá, gente.

**Ana Lucia:** Valeu. Não passo em lugar nenhum. Valeu, tchau.

  
  

### **A transcrição foi encerrada após 00:37:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr