# ð Observações  

 jun. 9, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MDlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?usp=drive_web&tab=t.j2hs364zc7ee) 

  
  

### Resumo

Reunião de status abordou atualizações técnicas, resolução de instabilidades no ambiente de staging e pendências de desenvolvimento.  
  
**Status técnico e infraestrutura**  
Desenvolvimentos de telas e componentes avançam conforme especificações. Aumentou-se a capacidade de memória em staging para estabilizar o serviço Trust e suportar novas cargas de trabalho.  
  
**Correções e padronização**  
Foram aprovadas correções essenciais para falhas em módulos móveis. Adicionalmente, confirmou-se a padronização na exibição de mensagens de erro e carregamento em componentes de residência.  
  
**Desafios em testes**  
O rollout em produção foi pausado devido a restrições de implementação e complexidade no backend. Identificou-se uma falha de monitoramento decorrente de atualizações de segurança recentes.

  
  

### Próximas etapas

  - \[Luiz Morais\] Ajustar layout: Enviar solicitações de revisão para correções de responsividade no formulário de leads. Finalizar os testes necessários para garantir o alinhamento visual.
  - \[Luiz Morais\] Mapear flag: Mapear a implementação da flag em ambiente de produção para viabilizar o lançamento gradual. Garantir suporte ao controle dos passos via Temporal IO.
  - \[Eduardo Costa\] Modificar requisições: Ajustar as chamadas do Health Document para suportar as novas políticas de segurança. Remover a dependência de requisições anônimas.
  - \[O grupo\] Obter acesso: Solicitar permissões de acesso ao sistema de testes sintéticos para permitir futuras manutenções e adições de monitoramento.

  
  

### Detalhes

  - **Situação de saúde do Henrique Luiz Sousa**: Henrique Luiz Sousa comunicou que não estaria presente fisicamente devido a um problema de saúde ocorrido no dia anterior. Henrique Luiz Sousa relatou um pico de pressão alta, que atingiu 18 por 10 em seu aparelho pessoal e 21 por 12 no ambulatório do prédio, resultando em uma remoção de ambulância para o hospital. Após receber medicação e a pressão estabilizar para 15 por 10, Henrique Luiz Sousa foi liberado e está se recuperando em casa ([00:04:38](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.ytja2dzbuzdg)). Atualmente, sua pressão está em 12 por 8, e Henrique Luiz Sousa realizará o exame de mapa de pressão na quinta-feira, seguido de uma consulta com o cardiologista para determinar se será necessário tratamento contínuo ([00:05:40](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.kokcyjw0nrct)).
  - **Atualização de Thiago Lobo Da Silva**: Thiago Lobo Da Silva informou que a tarefa 281 foi enviada para produção e encontra-se em andamento, com a expectativa de finalização para o dia de hoje sem impedimentos ([00:07:16](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.cp6i2mbzn2mu)). Thiago Lobo Da Silva também planeja iniciar a próxima tarefa logo em seguida ([00:08:13](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.qh9o4zxtkk51)).
  - **Atualização de Gustavo Akira Uekita - Telas e Componentes**: Gustavo Akira Uekita concluiu a implementação dos componentes Skeleton, Error e Success, incluindo a implementação de hooks e telas simples, que estão alinhadas com as especificações ([00:08:13](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.qh9o4zxtkk51)). As telas principais de upload estão em desenvolvimento, e Gustavo Akira Uekita disponibilizou links do Figma contendo todos os estados (inicial, carregamento, erro, sucesso) para facilitar o acompanhamento pela equipe ([00:09:41](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.90gl80ur871f)).
  - **Ajuste de limites de memória em Staging**: Gustavo Akira Uekita realizou o aumento da memória no ambiente de staging do serviço Trust para solucionar problemas de instabilidade e reinicializações recorrentes causadas por falta de memória (memory leaks) no Web e no Scheduler ([00:08:13](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.qh9o4zxtkk51)). Essa ação foi necessária para suportar as novas cargas de trabalho e demandas de consumidores externos, como as equipes de Contracts e de Benefícios, mantendo o número de pods da PSO inalterado ([00:09:41](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.90gl80ur871f)).
  - **Aprovações de PRs para Mobile**: Gustavo Akira Uekita aprovou dois PRs das equipes de Components e Mobile BFF, além de correções no Mobile Core, visando resolver o problema de recuperação de conta sem o nome completo do usuário. Espera-se que, com a subida desses PRs, a falha seja corrigida ([00:09:41](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.90gl80ur871f)).
  - **Atualização de Luiz Morais - Testes e Layout**: Luiz Morais está na fase de testes do formulário de lead, que já renderiza oferta e biometria. Houve um atraso devido à necessidade de readequar a cobertura de testes para contemplar funcionalidades anteriores, mas ajustes de rotas e renderização do SDK já foram enviados. Luiz Morais planeja aplicar correções adicionais de layout e responsividade para garantir consistência visual no base layout ([00:11:11](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.jz7peafu203a)).
  - **Desafios no Rollout de Testes em Produção**: Luiz Morais decidiu focar em testes no ambiente de staging, pois a implementação da flag para testes em produção, que alternaria entre o fluxo novo e o antigo, demandaria um esforço excessivo e atrasaria o cronograma ([00:11:11](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.jz7peafu203a)). Existem desafios no backend, uma vez que os passos do processo provêm do Temporal IO e não são controlados pela equipe. Luiz Morais planeja mapear uma solução para implementar a flag e viabilizar o rollout, permitindo a distribuição do tráfego entre as versões ([00:12:54](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.a44ofv5z8oqc)).
  - **Padronização do componente de residência**: Erika Miwa Takahama solicitou a adaptação do componente de residência para padronizá-lo com o componente de renda, solicitando que a mensagem de erro e o carregamento sejam exibidos abaixo do componente em vez de internamente. Gustavo Akira Uekita confirmou que a implementação já está sendo realizada dessa maneira, sem causar retrabalho ([00:14:17](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.bned6zagw25s)).
  - **Falha no monitoramento de Health Document**: Gustavo Akira Uekita e Luiz Morais discutiram uma falha no monitoramento de saúde do documento (Health Document) decorrente de uma atualização de segurança que passou a bloquear requisições anônimas. Gustavo Akira Uekita solicitou que Eduardo Costa realize as modificações necessárias, pois não possui acesso à parte de sintéticos ([00:14:17](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.bned6zagw25s)). Não foram detectados outros impactos no serviço Trust, e os fluxos principais permanecem operacionais ([00:15:38](https://docs.google.com/document/d/1rJQxgXKxn60DiBeb8OUhD9m65haBkO0a8LtbmS9ocIQ/edit?ouid=108913238464406425154#heading=h.8p4w0mhgxwvx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=s7QxdFelagRuuQQh46XwDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 9, 2026

## \[Trust\] Daily - Transcrição

### 00:00:54

  

**Gustavo Akira Uekita:** Bom dia. Tchau.

**Thiago Lobo Da Silva:** Bom dia. Beleza.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo Da Silva:** Eu vou precisar na portaria ali pegar um remédio que eu pedi. Já volto aí.

**Gustavo Akira Uekita:** Vai lá. Yeah.

**Erika Miwa Takahama:** Bom dia,

**Gustavo Akira Uekita:** Bandica. Thiago foi rapidinho lá na pegar um remédio que tava na na portaria e ele tinha a boca.

**Erika Miwa Takahama:** Beleza.

**Gustavo Akira Uekita:** Tô te vendo. Eu tô te vendo. Tá aqui.

**Erika Miwa Takahama:** Tinha visto. Pensei que você não ia vir.

**Gustavo Akira Uekita:** Não,

**Erika Miwa Takahama:** Você ficou sabendo do Henrique?

**Gustavo Akira Uekita:** eu vi por cima o que que aconteceu, mas tipo assim,

**Erika Miwa Takahama:** Eu

**Gustavo Akira Uekita:** o que se se ele vai conseguir vir a Goj ou se ele vai vir para agora, não sei.

**Erika Miwa Takahama:** acho que ele não vai vir presencial mais, tá? Eh,

**Gustavo Akira Uekita:** Hum.

**Erika Miwa Takahama:** o Ronaldo falou para ele ir descansar assim,

  
  

### 00:02:50

  

**Gustavo Akira Uekita:** É outros

**Erika Miwa Takahama:** porque coitado, eh, ele foi no hospital ontem,

**Gustavo Akira Uekita:** mesmos.

**Erika Miwa Takahama:** né? a gente tava tudo aqui, aí o bom, a bombeira tava aqui, levaram ele na ambulância e tal, mas ele tá melhor. Eh,

**Gustavo Akira Uekita:** Hum.

**Erika Miwa Takahama:** ele tomou remédio e aí já melhorou a pressão,

**Gustavo Akira Uekita:** Bom,

**Erika Miwa Takahama:** mas eu acho que ele vai ficar de casa o resto da

**Gustavo Akira Uekita:** tá certo.

**Erika Miwa Takahama:** semana.

**Gustavo Akira Uekita:** Tem que descansar só, né? é é todo dia que a gente faz uma viagem de ambulância,

**Erika Miwa Takahama:** é especial,

**Gustavo Akira Uekita:** c\*\*\*\*\*\*. Altas

**Erika Miwa Takahama:** mas é, não é legal.

**Gustavo Akira Uekita:** aventuras

**Erika Miwa Takahama:** Eu já fiz, andei uma vez de ambulância, não é nada legal. Eh, mas eu acho que talvez ele esteja online. Se caso vocês precisarem,

**Gustavo Akira Uekita:** deu certo aqui.

**Erika Miwa Takahama:** eu acho que ele vai tá,

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** mas presencial eu acho que não vem, não é?

  
  

### 00:03:40

  

**Erika Miwa Takahama:** Online ele tá.

**Gustavo Akira Uekita:** É uma coisa que eu percebo que todo impas história nova que

**Erika Miwa Takahama:** Por isso que em person é difícil,

**Gustavo Akira Uekita:** Mas

**Erika Miwa Takahama:** não deveria existir. Várias histórias já. E aí, Henrique?

**Gustavo Akira Uekita:** Henrique.

**Erika Miwa Takahama:** Melhor.

**Henrique Luiz Sousa:** Oi, gente. Bom dia. Tô, tô melhor,

**Erika Miwa Takahama:** Bom dia.

**Henrique Luiz Sousa:** sim.

**Gustavo Akira Uekita:** Graças a

**Erika Miwa Takahama:** Ai, que bom, que susto, né?

**Gustavo Akira Uekita:** Deus.

**Henrique Luiz Sousa:** Pois é. Pois é.

**Erika Miwa Takahama:** Tá,

**Henrique Luiz Sousa:** Vocês ficaram sabendo já.

**Erika Miwa Takahama:** eu só fiquei sabendo porque o Ronaldo voltou, né? Ele comentou brevemente assim.

**Henrique Luiz Sousa:** Ah,

**Erika Miwa Takahama:** Aí foi só por isso mesmo.

**Henrique Luiz Sousa:** boa. É. Eh, que bom, bom que ele já já deu uma comentada, mas Pois é, eu voltei do almoço, fui, né, eu tava ficando com a pressão alta, né, mas eu tava eh tenho tomado remédio até passar pelo cardiologista.

  
  

### 00:04:38

  

**Henrique Luiz Sousa:** E aí fui fui ver minha pressão, deu 18x 10 na na maquininha que eu levei, né? Aí eu achei estranho, falei: "Ah, minha maquininha deve estar com problema, pressão tão alta assim e não dá, né?" Aí eu desci no ambulatório lá na eh fica no primeiro andar do do prédio. Aí a enfermeira foi ver lá, tava 21 por 12. E aí ela assustada assim,

**Erika Miwa Takahama:** Meu Deus.

**Henrique Luiz Sousa:** você não tá sentindo nada, tá tudo bem, você não tá não tá inando, né? Mas aí não tava com sintoma nenhum, só que ela aí eu precisei ir pro hospital, né? Aí eu fui com a ambulância do do do prédio mesmo.

**Erika Miwa Takahama:** Entendi.

**Henrique Luiz Sousa:** Aí lá aí lá no hospital me medicaram, ficou esperou até minha pressão descer para 15 por 10, que ainda é bem alta, né? Aí quando desceu me liberou. Aí eu voltei para Campinas. Eu tô tô aqui de casa. Aí eu hoje aí eh cheguei em casa, dormi.

  
  

### 00:05:40

  

**Henrique Luiz Sousa:** Hoje já tá já tá boa de novo. Tá 12x8. Acabei de olhar ela aqui.

**Erika Miwa Takahama:** Que bom.

**Henrique Luiz Sousa:** Agora tô tomando tomando remédio e já marquei marquei.

**Erika Miwa Takahama:** Nossa.

**Henrique Luiz Sousa:** Tem que fazer um exame, né? O mapa de pressão que eu vou fazer na quinta-feira. Você fica 24 horas com o aparelhozinho coletando a a sua pressão e depois vou passar já pelo cardiologista para ver tem algum problema, tem que tomar remédio sempre. Que que é? Mas foi um susto mesmo.

**Erika Miwa Takahama:** Entendi. Nossa,

**Henrique Luiz Sousa:** Meu Deus do

**Erika Miwa Takahama:** é,

**Henrique Luiz Sousa:** céu.

**Erika Miwa Takahama:** eu tava na mesa, né, com falando com o Gui, na verdade eu tava falando com o Ronaldo naquela hora. Aí eu vi que você veio com a bombeira,

**Henrique Luiz Sousa:** Uhum.

**Erika Miwa Takahama:** você parecia tão bem, tão normal. Aí eu falei: "Ah, sei lá,

**Henrique Luiz Sousa:** É.

**Erika Miwa Takahama:** deve ser alguma coisa, né?" Aí fiquei,

  
  

### 00:06:26

  

**Erika Miwa Takahama:** nossa,

**Henrique Luiz Sousa:** Uhum.

**Erika Miwa Takahama:** depois que contou eu fiquei em choque.

**Henrique Luiz Sousa:** Pois é.

**Erika Miwa Takahama:** Mas ainda bem que melhorou.

**Henrique Luiz Sousa:** Pois é.

**Gustavo Akira Uekita:** Que bom que você tá

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** melhor.

**Henrique Luiz Sousa:** Foi legal que eu dei uma dei um rolê de ambulância por pro São

**Gustavo Akira Uekita:** Bom dia.

**Henrique Luiz Sousa:** Paulo.

**Gustavo Akira Uekita:** Experiências

**Luiz Morais:** Henrique,

**Gustavo Akira Uekita:** únicas.

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** foi Henrique que passou mal.

**Henrique Luiz Sousa:** oi. Pressão muito alta ontem, cara. Eu voltei do almoço,

**Luiz Morais:** Boa,

**Henrique Luiz Sousa:** tava, eu fui no ambulatório, tava 21.

**Luiz Morais:** cara. Nunca vi essa

**Henrique Luiz Sousa:** É. Aí correram comigo pro pro hospital,

**Luiz Morais:** pressão.

**Henrique Luiz Sousa:** mas depois tomei medicação e ficou tudo bem. Hoje já tá normal.

**Luiz Morais:** Parece que tá bem sua cara mesmo, né? Legal.

**Henrique Luiz Sousa:** Obrigado.

**Erika Miwa Takahama:** Mas é quando ele tava mal, ele também parecia bem. Luiz, é isso.

  
  

### 00:07:16

  

**Luiz Morais:** É.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Eita. O pior é isso,

**Erika Miwa Takahama:** Eu tô assustada agora.

**Henrique Luiz Sousa:** é verdade.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** que tem essa aí.

**Henrique Luiz Sousa:** Ai,

**Luiz Morais:** Engana.

**Henrique Luiz Sousa:** ai.

**Erika Miwa Takahama:** Mas melhoras, Henrique. Descansa, toma remédio, fica tranquilo. É isso.

**Henrique Luiz Sousa:** Valeu, Érica.

**Gustavo Akira Uekita:** coisa enqueteando

**Luiz Morais:** Valeu,

**Thiago Lobo Da Silva:** Opa,

**Luiz Morais:** pessoal.

**Thiago Lobo Da Silva:** bom dia, pessoal.

**Henrique Luiz Sousa:** Obrigado,

**Luiz Morais:** Bora para dele.

**Thiago Lobo Da Silva:** Voltou.

**Luiz Morais:** Bom dia. Bom dia.

**Gustavo Akira Uekita:** não. Yeah.

**Luiz Morais:** Onde? Esqua. Direito pra esquerda. Já

**Thiago Lobo Da Silva:** Boa. Eh, ontem, acho que a 281 ali, ara mandou a dele,

**Luiz Morais:** volto.

**Thiago Lobo Da Silva:** né? Eu consegui mandar essa daí também foi paraa produção e que tá em andamento, acredito que eu consiga finalizar hoje sem impedimentos.

  
  

### 00:08:13

  

**Thiago Lobo Da Silva:** Eu já pego a próxima aí também.

**Gustavo Akira Uekita:** Opa, beleza. Ah, ontem eu coloquei pra Don a parte do Skeleton, tanto do successo, do error page. Já foram plus três numa tarefa só. também já fiz a, opa, melhor a parte do implementar hooks é a segunda tarefa isso que eu tô falando agora, eh, que é essa tarefa de implementar hooks e as screens, as screens mais simples, né, que é skeleton, error e success, já foram implementadas, já estão de acordo com o o fim. Eh, essas telas vão vão ser incluídas posteriormente, né, por causa que a principal tela, as principais telas ainda não estão prontas, que é o que eu tô fazendo agora da upelad screen. E também ontem foi para a parte de ajuste de limites de memória em staging de trusth, porque ã a gente tá tendo muitos restarts em staging, principalmente no serv que tá faltando memória. Tá tendo muitos casos de liquidity, tanto no web como no Schedler. Também teve alguns casos e eu aumentei a memória deles para conseguir suportar as novas cargas que Trust vai ter em stagem, pensando principalmente nos nossos consumidores externos, né, as outras equipes que dependem do nosso serviço.

  
  

### 00:09:41

  

**Gustavo Akira Uekita:** Natan já teve alguns problemas, que é o um cara do time de contracts, já teve time de benefícios também contatando que falando que eh trust estava instável. Eh, por isso que a gente fez essa esse aumento de memória. Não aumentamos o número de hipóteses da PSO, a gente só aumentou a memória realmente para conseguir suportar a carga. Beleza? E eu tô terminando implementar o upload screen, que é a parte de daquela tela, onde o usuário vai ter as instruções mais o componente de upload que a Érica mandou atualizado. Tanto que eu coloquei um monte de link de Figma para ir a não se perder, tanto do estado inicial, estado de low, estado de erro, estado de sucesso para tá tudo certinho. E também ontem eu aprovei um PR do time, dois PRs do time de components em do mobile BFF, tanto também no mobile core para resolver aquele problema do full name em recuperação de conta. Tá esquecendo. Aí provavelmente quando subir esses esses PRs o o problema de recuperação de conta sem nome não vai mais existir. Beleza? B

**Luiz Morais:** Maravilha. Eh, eu estou na fase de testar o lead form.

  
  

### 00:11:11

  

**Luiz Morais:** Eh, já está renderizando já a oferta, biometria, etc. Eh, já mandei alguns pirs de ajustes, ajustes de rotas, alguns ajustes, eh, da questão de renderização, carregava o o SDK, etc. Eh, vou precisar mandar mais alguns de ajuste de de layout mesmo, responsabilidade para deixar igual optava antes, porque no no base layout anterior ele tem umas torturas, né? E também às vezes aparece o bas layout, às vezes não, às vezes fica com uma brecha grande. Vou aplicar esses ajustes aí hoje. Eh, o PR, o pessoal subiu a cobertura de testes, então eu tive uns atrasozinho porque eu tive que fazer refazer cobertura de teste porque tá cobrando de coisas anteriores aqui. deu até um bug lá na pipe que tá cobrando coisa de que é fora do de biometria. O Mateus já vai colocar no gitnor, mas coisa basa. Eh, até a próxima dele vou fazer terminar esses subir esses PR, testar e fazer esses ajustes aí mais de layout. Eh, outro ponto, eu falei ontem que estava testando a Pleg, que já iria servir paraa produção, a questão de mostrar o o novo, o velho, etc., entra no mesmo de forma porque a gente precisa testar o mesmo caminho. Eh, porém, eh, ia dar mais trabalho, eu vi que ia dar mais trabalho, então eu passei isso para tesque de teste em produção, já que já estava aumentando e tava e atrasando a questão do teste em stage.

  
  

### 00:12:54

  

**Luiz Morais:** Eu subi só uma solução que dá para testar em stage. Então, que eu for testar em produção, vai precisar ver essa questão. Bem, já trazendo o que eu já levantei sobre isso, no pronto, tem até um do lá para fazer. Tem um ponto que já o pessoal já tá colocando, vamos colocar flag aqui, mas não tá pronto ainda. Eh, do back tem alguns desafios para colocar porque eh essa parte dos steps vem do temporal IO e a gente não controla. Então, eh, já mapei até essa parte aqui. Vou pegar a questão de prod mapeia para que a gente consiga mandar essa flag aí, inclusive para fazer o rollout, tipo 10% no novo, 90% no antigo. Eh, beleza. Da minha parte é isso. Eu vou seguir com os ajustes de layouts aqui da das telas. Até a próxima dele.

**Erika Miwa Takahama:** Eu só ia comentar,

**Luiz Morais:** deles.

**Erika Miwa Takahama:** eh, tem um ponto rápido. Eh, eu ia comentar só a alteração que eu pedi pro pro Akira, eh, que é do componente de residência. Eu pedi só pra gente conseguir padronizar componente de residência com renda, que eu e o Gui, a gente tá pensando nele agora.

  
  

### 00:14:17

  

**Erika Miwa Takahama:** Eh, eu pedi pro pro Akira adaptar a parte de selecionar um arquivo para que o load e a mensagem de erro apareça na parte de baixo que antes tava dentro do componente, tá? Então é mais uma alteração de fonte mesmo, só para vocês ficarem cientes.

**Gustavo Akira Uekita:** Sim, já já tá sendo implementado dessa maneira. Eh, não tivemos nenhum retrabalho porque a gente não tinha chegado ainda na tarefa. Então, sem maiores problemas nesse sentido.

**Erika Miwa Takahama:** Beleza. Obrigada. Вот.

**Gustavo Akira Uekita:** Ah, hoje de manhã o o Luiz fez uma uma um bom ponto um bom ponto que é a parte do health de document que começou a falhar com o Anonymous, uma atualização de segurança lá da parte de Tucong que não aceita mais requisições anônimas. Nossas requisições de health para document são eram requisições anônimas. Eu pedi pro Eduardo Costa fazer essa modificação pra gente porque eu não tenho acesso à parte de sintétics. Seria até bom um de nós a gente ter esse acesso pra gente fazer futuras modificações ou futuras adições de testes sintéticos, tá? Mas não tem nenhum tipo de impacto em Trus além desse em document, né?

  
  

### 00:15:38

  

**Gustavo Akira Uekita:** Trust como equipe não tem mais nenhum tipo de impacto também nessa atualização de segurança. Então a gente tá mais tranquilo em relação a eles. Beleza?

**Luiz Morais:** Os serviços não tiveram impacto. Só mesmo os nossos monitores é que tiveram esse impacto aí, mas a gente ajusta

**Gustavo Akira Uekita:** É só só o monitor de Health Document que é bem específico.

**Luiz Morais:** eles.

**Gustavo Akira Uekita:** E também tem outros monitores que me deram segurança, que eram os monitores realmente de de fluxo, né, que é os fluxos principais não apitaram, então tava tudo bem. Se tivesse apitado,

**Luiz Morais:** Só não conseguia bater no Relf mesmo.

**Gustavo Akira Uekita:** Sim. Se tivesse apitado todos de uma vez, aí a gente podia, era alerta vermelho, a gente começava um, começava o quadro mar room ali só pra gente dar RBC, mas não tem nada muito específico, então tá tudo tranquilo. Beleza, pessoal. Mais algum ponto? Boa. Um bom almoço, um bom trabalho, pessoal.

**Luiz Morais:** Valeu,

**Erika Miwa Takahama:** Valeu, pessoal.

**Luiz Morais:** pessoal.

**Erika Miwa Takahama:** Tchau.

**Henrique Luiz Sousa:** Valeu, gente.

**Gustavo Akira Uekita:** C.

  
  

### A transcrição foi encerrada após 00:16:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr