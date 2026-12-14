# ð Observações  

 30 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMzBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.oso1krd14w0q) 

  

### Resumo

O encontro de equipe abordou ajustes no fluxo de criação de contrato, atualizações de código relacionadas à bifurcação de contratos e a implementação de endpoints de Auto Equity com uma data de entrega de V2 de Auto Equity planejada para a próxima semana.  
  
**Ajustes no Fluxo de Contrato**  
Foi necessário um ajuste no fluxo de criação de contrato devido a campos sem rótulo, o que impactava a montagem do objeto e o salvamento no banco de dados. Um PR para a atualização do catálogo info, que estava desatualizado, estava sendo aberto para revisão.  
  
**Atualizações e Revisões de Código**  
Um cartão final está em code review, relacionado à bifurcação entre contrato e CCB mãe, com o alinhamento de incluir todos os contratos elegíveis no fluxo CCB mãe. O plano é implementar endpoints de Auto Equity no Microservice to Kit para endereçar a ausência de endpoints de contrato.  
  
**V2 de Auto Equity em Produção**  
A equipe definiu o dia 6 da próxima semana para a entrega da V2 de Auto Equity ou V1 da nova esteira e planeja realizar testes integrados de toda a esteira. A equipe de Auto Equity liderará os testes e utilizará seu micro frontend para tentar rodar um cliente em produção no dia 6.

### Detalhes

  - **Assuntos Pessoais e Mudança de Maicon Barbosa Fiuza**: Maicon Barbosa Fiuza comentou que viajou no fim de semana para a praia para relaxar antes da mudança, que está marcada para o sábado ([00:00:00](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.xu8ofh53kopl)). Eles mencionaram que já assinaram os papéis e pegaram as chaves do novo apartamento em Santo André, que está sendo pintado, e a mudança será no sábado ([00:00:40](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.hltoq3iim8a)). A mudança para Santo André deve economizar tempo de trajeto para São Paulo, reduzindo o tempo de 1 hora e 40 minutos para 1 hora e 10 minutos ou 1 hora ([00:01:25](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.l1hkn8f34s5r)).
  - **Comentários de Renata Dias Batista sobre o Fim de Semana e Tarefas Domésticas**: Renata Dias Batista afirmou que descansou no fim de semana, mas não conseguiu realizar tarefas domésticas que estavam pendentes ([00:01:25](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.l1hkn8f34s5r)). Eles comentaram que terão que distribuir em cinco dias as tarefas que deveriam ter sido concluídas na semana anterior ([00:02:03](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.e6y1y0s2d7lo)).
  - **Ajustes no Fluxo de Criação de Contrato**: Maicon Barbosa Fiuza informou sobre um ajuste que precisou ser feito no fluxo de criação de contrato, onde alguns campos estavam sem \*label\* ([00:02:45](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.yn7z5srfdcg3)). O ajuste foi necessário para montar o objeto e salvar no banco, já que a equipe buscará dados do LAAP ([00:03:52](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.rjoglyc6bbhd)).
  - **Atualizações e Revisões de Código (Code Review)**: Natan Rodrigues De Oliveira mencionou que têm um último cartão em \*code review\* relacionado à bifurcação entre contrato e CCB mãe. A equipe está alinhada para incluir todos os contratos elegíveis no fluxo CCB mãe, independentemente da contratação de cartão de crédito ([00:03:52](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.rjoglyc6bbhd)).
  - **Implementação de Endpoints de Auto Equity**: Natan Rodrigues De Oliveira está implementando endpoints de \*auto equity\* no \*Microservice to Kit\*, que foi um pedido de Renato, pois o microsserviço atualmente não possui endpoints de contratos ([00:03:52](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.rjoglyc6bbhd)). Geralmente, a BU chama diretamente via Fen Client ([00:05:04](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.kf39vnzcq7da)).
  - **Atualização do Catálogo Info**: Maicon Barbosa Fiuza confirmou que estava abrindo um PR (Pull Request) para a atualização do catálogo \*info\*, que estava desatualizado, e iria enviar este PR para revisão ([00:05:04](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.kf39vnzcq7da)).
  - **Análise de Épico de Cancelamento de Contrato**: Renata Dias Batista está analisando um épico criado por Guilherme Malinski para cancelar o contrato e está quebrando-o em histórias para iniciar o trabalho ([00:05:04](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.kf39vnzcq7da)).
  - **Alinhamento com Matheus sobre a Documentação do Front-end**: Renata Dias Batista mencionou uma reunião com Matheus sobre a parte do \*front-end\*. Como Matheus tem a agenda cheia, o grupo decidiu se comunicar via SNC (Slack, conforme o contexto sugere uma comunicação assíncrona) para discutir a documentação ([00:06:08](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.h3jojrcwh284)).
  - **Status e Testes Integrados da V2 de Auto Equity**: Natan Rodrigues De Oliveira mencionou que o dia 6 da próxima semana está marcado para a entrega da V2 de \*Auto Equity\* ou V1 da nova esteira. A equipe precisa terminar ajustes no ANAP, e o time do Vini/Marcelinho está com as agendas fechadas para isso ([00:08:20](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.w2cnyuk1p)). Eles planejam puxar um teste integrado de toda a esteira, incluindo os componentes de Pix e dados adicionais, antes do dia 6 ([00:09:25](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.929hhupk2zu0)).
  - **Estratégia de Testes para o Auto Equity e Implementação em Produção**: Henrique Luiz Sousa explicou que a equipe de \*Auto Equity\* liderará os testes e chamará os envolvidos se precisarem de ajuda, especialmente se houver problemas envolvendo contratos ([00:09:25](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.929hhupk2zu0)). Natan Rodrigues De Oliveira confirmou que o plano é utilizar o micro \*frontend\* deles e tentar rodar um cliente em produção no dia 6 ([00:09:25](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.929hhupk2zu0)).
  - **Desafios no Teste de Produção com Perfil Ouro**: Guilherme Malinski levantou a preocupação de que o sucesso dependerá da colaboração do \*share\* do perfil ouro. No cenário de 10% de \*share\* que eles estão calculando, poucos casos devem chegar para testar, mas isso será benéfico para acompanhar o fluxo em produção ([00:09:25](https://docs.google.com/document/d/1oaJc9QxirjMojahNR3w1J16Ck-Sa91IR07166XsO1cE/edit?ouid=108913238464406425154#heading=h.929hhupk2zu0)).

### Próximas etapas sugeridas

  - \[Maicon Barbosa Fiuza\] Enviar Revisão: Enviar atualização do catálogo info para análise de código. O catálogo estava desatualizado, gerando problemas na CI.
  - \[Renata Dias Batista\] Revisar Histórias: Finalizar quebra de histórias para o épico de cancelamento de contrato. Revisar as histórias quebradas com Natan para conferência.
  - \[O grupo\] Criar Grupo: Criar grupo SNC para discutir documentação de Mateus. Usar o grupo para tirar dúvidas sobre a documentação do front do DME.
  - \[Erika Miwa Takahama\] Compartilhar Dica: Enviar nome de hamburgueria famosa em Santo André. Maicon solicitou a recomendação para a nova cidade.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AMprZsvR-MY1J1TdhbquDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 30 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, Natã?  
**Natan Rodrigues De Oliveira:** E aí,  
**Maicon Barbosa Fiuza:** Buenos dias.  
**Natan Rodrigues De Oliveira:** Buos? Tás bem, mano?  
**Maicon Barbosa Fiuza:** Tô bem, bicho.  
**Natan Rodrigues De Oliveira:** Como foi final de semana?  
**Maicon Barbosa Fiuza:** Ah, eu dei uma viajadinha, eu vou sim.  
**Natan Rodrigues De Oliveira:** Sério? Foi para onde?  
**Maicon Barbosa Fiuza:** Oberchoga deu um pulinho na praia.  
**Natan Rodrigues De Oliveira:** Ah, legal, legal. Ol, esse final de semana foi quente, hein?  
**Maicon Barbosa Fiuza:** Muito quente.  
**Natan Rodrigues De Oliveira:** Eu vou aproveitar.  
**Maicon Barbosa Fiuza:** Muito quente.  
**Natan Rodrigues De Oliveira:** Deu para aproveitar  
**Maicon Barbosa Fiuza:** Deu aproveitar.  
**Natan Rodrigues De Oliveira:** então.  
**Maicon Barbosa Fiuza:** Essa semana tô me mudando. Aí eu falei: "Ah, cara, deixa eu dar uma aproveitada assim para dar uma relaxada e depois eu volto pra  
**Natan Rodrigues De Oliveira:** Boa.  
**Maicon Barbosa Fiuza:** realidade.  
**Natan Rodrigues De Oliveira:** Ô, você vai se mudar mesmo.  
**Maicon Barbosa Fiuza:** Eu vou eu vou pro sábado agora".  
**Natan Rodrigues De Oliveira:** Hã?  
   
 

### 00:00:40

   
**Maicon Barbosa Fiuza:** Aí semana passada deu certo, assinei as coisas, peguei a chave lá, a gente começou a pintar já no novo AP,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Maicon Barbosa Fiuza:** aí agora é empacotar tudo aqui e sabadão tá marcado já a  
**Natan Rodrigues De Oliveira:** Eh, cara, eu já fiz umas cinco mudanças,  
**Maicon Barbosa Fiuza:** mudança.  
**Natan Rodrigues De Oliveira:** eu acho, na minha vida, né, cara? É sempre assim, você acha que você aprendeu, você acha que você já tem experiência, mas é sempre uma coisa, velho,  
**Maicon Barbosa Fiuza:** Bicho, é muito  
**Natan Rodrigues De Oliveira:** é bizarro. É,  
**Maicon Barbosa Fiuza:** cansativo.  
**Natan Rodrigues De Oliveira:** é muito cansativo. Mas que bom, mano, que essa nova moradia aí seja muito bom para vocês,  
**Maicon Barbosa Fiuza:** Ah, pô, vai ser, vai ser massa.  
**Natan Rodrigues De Oliveira:** tá legal?  
**Maicon Barbosa Fiuza:** Vai ser massa. Eu tô, a gente vai mudar pra cidade ao lado aqui, mas já, pô, já quebra bastante o tempo assim de para São Paulo, né, que minha namorada, ela vai dois dias por semana pro Itaú, que ela faz o híbrido aí fica bem longe aqui de Mauá,  
   
 

### 00:01:25

   
**Natan Rodrigues De Oliveira:** Aham.  
**Maicon Barbosa Fiuza:** dá 1 hora 40.  
**Natan Rodrigues De Oliveira:** Não pode  
**Maicon Barbosa Fiuza:** Aí a gente vai para Santo André ali, eu acho que vai dar 1 hora 10,  
**Natan Rodrigues De Oliveira:** escrever.  
**Maicon Barbosa Fiuza:** 1 hora, então já, p\*\*\*\*, jáora muito. E aí,  
**Natan Rodrigues De Oliveira:** Erre.  
**Renata Dias Batista:** E aí,  
**Maicon Barbosa Fiuza:** nos dias  
**Renata Dias Batista:** gente,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Renata Dias Batista:** bons dias, como  
**Natan Rodrigues De Oliveira:** Tô bem,  
**Renata Dias Batista:** vão?  
**Natan Rodrigues De Oliveira:** tranquilo.  
**Maicon Barbosa Fiuza:** também?  
**Natan Rodrigues De Oliveira:** Aproveitou o final de semana?  
**Renata Dias Batista:** Não,  
**Natan Rodrigues De Oliveira:** Não,  
**Renata Dias Batista:** só descansei, não fiz muita coisa não.  
**Natan Rodrigues De Oliveira:** não,  
**Renata Dias Batista:** E aí aquelas coisas que já estavam atrasadas do fim da semana,  
**Natan Rodrigues De Oliveira:** mas é para mim é um jeito,  
**Renata Dias Batista:** né?  
**Natan Rodrigues De Oliveira:** para mim é um jeito de aproveitar.  
**Maicon Barbosa Fiuza:** Ah,  
**Renata Dias Batista:** Ah, mas o que eu precisava fazer, né? Ficou aí.  
   
 

### 00:02:03

   
**Natan Rodrigues De Oliveira:** Uhum.  
**Renata Dias Batista:** Vai ter que distribuir em cinco dias que eu deveria ter feito na semana passada e não fiz. Então vamos ver,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renata Dias Batista:** vamos ver se essa casa vai ser limpa essa semana ou não. Talvez sim, talvez não.  
**Natan Rodrigues De Oliveira:** O destino dirá, né? O tempo  
**Renata Dias Batista:** É,  
**Maicon Barbosa Fiuza:** Roleta russa da  
**Renata Dias Batista:** deixa quase  
**Natan Rodrigues De Oliveira:** dirá.  
**Maicon Barbosa Fiuza:** limpeza.  
**Renata Dias Batista:** isso.  
**Erika Miwa Takahama:** Bom dia,  
**Maicon Barbosa Fiuza:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Maicon Barbosa Fiuza:** Érica.  
**Natan Rodrigues De Oliveira:** Ô Maicon, você vai para onde?  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** Qual cidade?  
**Maicon Barbosa Fiuza:** Cara, eu vou para Santo André. É aqui do lado de Mauá. Aí é um pouquinho mais perto de São Paulo ali já.  
**Natan Rodrigues De Oliveira:** Uhum.  
**Maicon Barbosa Fiuza:** É uma que realmente o o nome tá no ABC ali,  
**Natan Rodrigues De Oliveira:** Ah,  
**Maicon Barbosa Fiuza:** né?  
**Natan Rodrigues De Oliveira:** tá.  
   
 

### 00:02:45

   
**Natan Rodrigues De Oliveira:** Legítimo  
**Renata Dias Batista:** Mas você vai te pir,  
**Maicon Barbosa Fiuza:** Eu vou me mudar,  
**Natan Rodrigues De Oliveira:** ABC.  
**Renata Dias Batista:** vai te pirudar para lá.  
**Maicon Barbosa Fiuza:** vou me mudar sábado  
**Renata Dias Batista:** Ah,  
**Erika Miwa Takahama:** Nossa,  
**Renata Dias Batista:** bom.  
**Maicon Barbosa Fiuza:** agora.  
**Erika Miwa Takahama:** em Santo André tem uma é uma lanchonete hamburgueria muito famosa, muito gostosa. Só que eu esqueci o nome quando eu achava.  
**Maicon Barbosa Fiuza:** Ah, eu quero essa diquinha aí  
**Erika Miwa Takahama:** Eu te passo. É muito boa.  
**Maicon Barbosa Fiuza:** depois.  
**Erika Miwa Takahama:** Bom  
**Henrique Luiz Sousa:** E aí, gente? Bom dia,  
**Maicon Barbosa Fiuza:** E aí?  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Henrique Luiz Sousa:** Ja.  
**Erika Miwa Takahama:** dia,  
**Natan Rodrigues De Oliveira:** Vamos, eu vou compartilhar o porte  
**Maicon Barbosa Fiuza:** Ah, beleza.  
**Natan Rodrigues De Oliveira:** aqui. Beleza, minha gente. Vamos lá. Eh, alguém quer comentar alguma coisa que foi pra Dani?  
**Maicon Barbosa Fiuza:** Ah, tem um tem um carinha aí que subiu que era esse do ajuste ali do do fluxo ali de criação de contrato que a gente deixou alguns campos como no label, né?  
   
 

### 00:03:52

   
**Maicon Barbosa Fiuza:** Aí na hora de montar ali o objeto para salvar no banco, teve que dar uns ajustes ali que agora que a gente vai buscar da LAAP também, né? Aí tem esse cara que subiu agora cedo.  
**Natan Rodrigues De Oliveira:** Legal, fechou. Eh, então,  
**Henrique Luiz Sousa:** อ  
**Natan Rodrigues De Oliveira:** indo para coach review, tem dois comigo, na verdade, um só. Eh, é um último card dessa história aqui de bifurcação, né, entre contrato e CCB mãe. Eh, eu já alinhei com o pessoal de cartão de crédito, parece que tá tudo indo pro mesmo caminho, né? A gente tá sempre, a gente tá super alinhados, na verdade. E parece que tá tudo OK, né? Vamos, vamos colocar todos os contratos no fluxo de CCB mãe, eh, todos os contratos que são elegíveis, eles tendo ou não a contratação de cartão de crédito, tá? Porque no futuro pode ser que venha ter eh esse cartão de crédito, a gente já fica preparado. Então, nesse primeiro momento, é assim que a gente tá fazendo essa bifurcação. Beleza? Eh, indo aqui para então, eh, tem um comigo também do Microservice to Kit que o Renato Renato pediu pra gente adicionar os end points de auto equity.  
   
 

### 00:05:04

   
**Natan Rodrigues De Oliveira:** Nesse, nesse microservice a gente não tem nenhum end point de contracts, né? geralmente a BU chama diretamente via Fen Client pra gente. Então eu tô fazendo esse essa implementação eh em paralelo aqui, né, com com essa validação.  
**Maicon Barbosa Fiuza:** M.  
**Natan Rodrigues De Oliveira:** Eh, e aí tem o atualiza catálogo info com você,  
**Maicon Barbosa Fiuza:** Boa.  
**Natan Rodrigues De Oliveira:** Michelon.  
**Maicon Barbosa Fiuza:** Tava abrindo os pés semana passada, aí tava chiando um pouco ali na na C, tava reclamando que tava desatualizado o nosso catálogo conto info. Aí eu fiz essa atualização rapidinha, já vou mandar pra review já esse cara ali.  
**Natan Rodrigues De Oliveira:** Beleza. Eh, beleza. Ô, ô, rei, você quer comentar alguma coisa de algum card que não tá aqui?  
**Renata Dias Batista:** É, tem um épico que o Gui criou de cancelar o contrato e aí eu tô analisando ele, quebrando aí histórias para poder fazer. Então, é, se a gente, provavelmente eu já termino e dou uma olhada ali com você para poder conferir se é isso mesmo.  
**Natan Rodrigues De Oliveira:** Go\!  
**Renata Dias Batista:** E tenho mais uma coisa que tá, né, que não é do que é a questão do a reunião com  
   
 

### 00:06:08

   
**Natan Rodrigues De Oliveira:** Mateus.  
**Renata Dias Batista:** o Mateus. Mateus hoje, por exemplo, está em room o dia inteiro. E aí ele passou para mim aqui uma documentação que eu confesso que eu ainda não abri, mas aí a gente podia eh fazer a SNC, né, que é o o o que vai ficar melhor para ele. Então, a gente cria um grupo e conversa ali e tira as dúvidas sobre a documentação dele que ele vai ir respondendo, vai ser mais tranquilo e mais rápido do que a gente conseguir fazer uma reunião mesmo com ele por por essas semanas agora.  
**Natan Rodrigues De Oliveira:** Fechou. Beleza, gente. Eh, de board parece que é isso. Alguém quer comentar alguma coisa? O Gu, você levantou a mão?  
**Guilherme Malinski:** Esse esse do Mateus é o quê? Só para eu entender.  
**Renata Dias Batista:** é a parte do front doame.  
**Guilherme Malinski:** Ah,  
**Renata Dias Batista:** Então, eh eh é mais pro pro final mesmo,  
**Guilherme Malinski:** tá.  
**Renata Dias Batista:** mas a gente já queria dar uma adiantada nessa parte para entender, né, o que que vai ser feito depois.  
**Guilherme Malinski:** E qual Mateus que é?  
   
 

### 00:07:10

   
**Renata Dias Batista:** Да.  
**Guilherme Malinski:** Não lembro quem é. Deixa eu ver.  
**Erika Miwa Takahama:** que a galera tá fazendo acho que Warro para fechar work restreito em e lap, né?  
**Guilherme Malinski:** А  
**Erika Miwa Takahama:** É, ele é o  
**Henrique Luiz Sousa:** Eles estão com objetivo, né,  
**Erika Miwa Takahama:** de  
**Henrique Luiz Sousa:** para fechar fechar os um teste integrado até amanhã,  
**Guilherme Malinski:** Так.  
**Henrique Luiz Sousa:** né, de todos  
**Erika Miwa Takahama:** Acho que tá pra quarta.  
**Henrique Luiz Sousa:** Quarta.  
**Erika Miwa Takahama:** Tá até pegando nosso horário de planning.  
**Henrique Luiz Sousa:** Hum. Tá.  
**Erika Miwa Takahama:** colocar uma hora, mas eu acho que uma hora não vai dar tempo,  
**Guilherme Malinski:** Вот.  
**Erika Miwa Takahama:** gente.  
**Henrique Luiz Sousa:** Eh, eu tinha entendido do papo que eu participei com Aurélio que essa entre hoje à tarde e amanhã, o dia todo, eles vão ficar já em Warro ali em uma sala. eh, rodando o fluxo e resolvendo qualquer problema que possa surgir. Acho que essa agenda que eles estão que eles criaram para quarta-feira já é mais um case de sucesso ali. Hora que fechou já já para apresentar, né, o o resultado, tá?  
   
 

### 00:08:20

   
**Henrique Luiz Sousa:** Mas só acho, tá? Não tenho certeza. Fala aí, Natã.  
**Natan Rodrigues De Oliveira:** Oi, gente, eh, aqui na minha agenda pipocô hoje, eh, falando que semana que vem, segunda-feira, dia 6, a gente teria entrega da V2 de Auto equity ou autoecit V1 nova esteira, né? Não sei como a gente tá chamando aí. Mas aí eu eu até mandei mensagem pro Vini eh, perguntando se eles têm alguma alguma expectativa de fazer teste com contra integrado em trend essa semana, porque apesar da gente já ter as as integrações aqui, eu acho importante a gente repassar por tudo nos mínimos detalhes, né? Inclusive usando o nosso frontend, caso eles vão usar. Eh, só que eu não tive resposta. Como é que tá essa questão? Vocês têm atualização?  
**Guilherme Malinski:** Então é, é isso aí, tá? O que o Henrique falou, a galera tá, a galera precisa terminar alguns ajustes na ANAP lá. Primeiro, o Marcelinho e o time do Vini aí, né, que o H comentou,  
**Natan Rodrigues De Oliveira:** А, Так.  
**Guilherme Malinski:** eles estão com as agendas fechadas para dar tempo.  
   
 

### 00:09:25

   
**Guilherme Malinski:** E nesse paralelo que eles terminam, que eles têm lá, eles já vão puxar um teste integrado da esteira toda, usando todos os componentes, tá? Então, vai ter lá o componente de Pix também, o outro componente de dados adicionais, a gente já vai, eles já vão passar por tudo isso, tá? E aí é o que que a gente comentou, talvez na quarta-feira seja só para repassar, talvez como foi o teste ou finalizar, passar algum alinhamento que precisa ser feito, sabe? Mas aí tá tá nesse viés aí, tá? Para essa semana. Isso antes do dia 6 a gente testar tudo até para dar tempo da gente ajustar alguma coisa se precisar,  
**Henrique Luiz Sousa:** É. Uhum.  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** rolou uma discussão sobre eh abrir um arro com todos os envolvidos já e a gente fazendo, todo mundo acompanhando o teste. Eh, porém, pelo que eu entendi, eles o pessoal de alto vai tocar e aí a medida com que eles forem precisando de ajuda,  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** eles vão chamando. Eh, quando envolver contra, que se tiver algum problema, eles provavelmente vão chamar a gente para entrar lá e ajudar também.  
**Natan Rodrigues De Oliveira:** Fechou? E aí, só para entender, dia se eles já vão entregar, já vão entregar eh usando o nosso microfrontend.  
**Henrique Luiz Sousa:** Sim,  
**Natan Rodrigues De Oliveira:** Beleza,  
**Henrique Luiz Sousa:** dia 6 eu acho que eles já querem tentar rodar um cliente em  
**Natan Rodrigues De Oliveira:** fechou  
**Henrique Luiz Sousa:** produção.  
**Natan Rodrigues De Oliveira:** tudo bem. Querer a Bom, vamos lá. Espero que espero que consiga.  
**Henrique Luiz Sousa:** Vamos tentar. É isso aí.  
**Natan Rodrigues De Oliveira:** Vamos tentar.  
**Guilherme Malinski:** Isso se o share do perfil ouro colaborar,  
**Henrique Luiz Sousa:** Beleza.  
**Guilherme Malinski:** né? Porque quando a gente ligou aqui na em só em autoecity lá em 100% tava passando uns quatro no dia,  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** né? Então se for 10% ainda, que é o que eles estão calculando lá, né? Que é 10% da PQ e da PQ eles calculam mais um pouquinho lá para acho que é 50% aí eu não lembro, mas é de perfil ouro vai chegar bem pouquinho lá, né?  
   
 

### A transcrição foi encerrada após 00:11:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr