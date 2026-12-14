# ð Observações  

 16 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMTZUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.yftl80417nmk) 

  

### Resumo

Revisão de tarefas com foco em desenvolvimento da CAF, priorização de atualização do Microsoft Kit, com discussão sobre roteamento de microfrontends e implicações da migração da Biometria Via Link.  
  
**Geopolítica e Armas Nucleares**  
A reunião começou com discussões sobre a intensidade dos conflitos globais, como na Ucrânia e Irã, e a especulação sobre o uso de tecnologia militar obsoleta pelos EUA. Rudolfo Borges Oliveira expressou grande preocupação com a banalização do discurso sobre o uso de armas nucleares, que representa uma ameaça existencial global.  
  
**Atualizações de Desenvolvimento e CAF**  
Gustavo Akira Uekita finalizou a implementação de templates estruturados e não estruturados da CAF, com a implementação do cliente CAF já em revisão de código. A equipe decidiu priorizar a atualização do Microsoft Kit, que incluiria novas requisições, antes de continuar nas tarefas da CAF.  
  
**Migração e Roteamento de Microfrontends**  
Discutiu-se a necessidade de o microfrontend (Mini App) ser agnóstico quanto a quem o chama, utilizando callbacks (onComplete, onError, e onBack) para comunicação com o orquestrador. A equipe concordou em migrar a Biometria Via Link e a Documentoscopia Via Link para a Cloudflare/Netlify, priorizando a Biometria Via Link devido ao seu uso em produção.

### Detalhes

  - **Discussão sobre Conflitos Geopolíticos e Tecnologia Militar**: Os participantes iniciaram a reunião discutindo a duração e a intensidade de conflitos globais, incluindo a guerra na Ucrânia e tensões no Irã ([00:00:00](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.kxpp8l2hs631)). Houve especulação sobre o uso de armas não convencionais, como a suposta arma de micro-ondas na Venezuela, que teria deixado as pessoas tontas e incapacitadas de reagir ([00:03:19](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.rpyyd0y3bat1)). Eles também observaram que os Estados Unidos, nos ataques atuais, parecem estar usando tecnologia obsoleta ou aliviando estoques antigos ([00:04:28](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.s5b9rpiqi5h1)).
  - **Banalização do Uso de Armas Nucleares**: Rudolfo Borges Oliveira expressou preocupação com a banalização do discurso sobre o uso de armas nucleares, enfatizando que isso é uma ameaça capaz de "acabar com o mundo" e que não deveria ser tratada de forma tão trivial. Henrique Luiz Sousa mencionou a leitura de fontes que sugerem que as guerras atuais promovidas pelos Estados Unidos servem para enfraquecer a China, visando a desaceleração do seu crescimento econômico ([00:05:14](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.a3xb6tvjyyxw)).
  - **Influência Chinesa no Brasil e a Fábrica da BYD**: A conversa avançou para a influência chinesa, com Rudolfo Borges Oliveira notando que o Brasil é fornecedor de matéria-prima para a China e mencionando a presença de muitos chineses em seu condomínio, possivelmente funcionários da fábrica da BYD em Camaçari. Questionamentos surgiram sobre a rapidez da construção da fábrica da BYD, com alguns participantes sugerindo que o tempo de conclusão foi excessivamente longo para uma fábrica de automóveis ([00:06:26](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.9kctzhtyht84)).
  - **Atualização de Tarefas de Thiago Lobo Da Silva**: Thiago Lobo Da Silva informou sobre a abertura de um \*code review\* para uma tarefa que foi deixada em \*stage\* para análise de logs. Ele relatou que aparentemente nada foi quebrado e que o \*Pull Request\* está aberto para revisão e possíveis alterações ([00:07:28](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.pf8uaqkv39g6)).
  - **Status das Tarefas de Luiz Morais**: Luiz Morais comunicou que está trabalhando na tarefa do \*dashboard\*, que está no status "feito, testando". Ele planeja concluir essa tarefa até o final do dia e começar a trabalhar em outro item que está bloqueado ([00:08:34](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.3msyu0g5sp0s)).
  - **Atualizações e Planos de Gustavo Akira Uekita**: Gustavo Akira Uekita finalizou a implementação dos \*templates\* estruturados e não estruturados da CAF, solicitando que a parte de documentação atualizada fosse avisada, embora seja uma parte pequena. A implementação do cliente CAF já está em \*code review\* e deve ser colocada em produção em breve. Eles também fecharam a tarefa de análise da queda nos números de conversão, conforme solicitado anteriormente, e planejam focar em mais tarefas da CAF para evitar inatividade ([00:08:34](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.3msyu0g5sp0s)).
  - **Próximos Passos e Teste Intermitente**: Gustavo Akira Uekita mencionou que irá consertar um teste intermitente em \*Trust\* na parte da tarde, pois está quebrando o \*pipeline\* e não se relaciona com os contextos de trabalho atuais, notando que o teste intermitente é no contexto de captura facial. Rudolfo Borges Oliveira relatou que não conseguiu falar com Aurélio sobre a \*collection\* e a migração do componente, e assim que conseguir o alinhamento necessário, criará a tarefa para começar o trabalho ([00:09:52](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.18pv4zvayiww)).
  - **Priorização da Atualização do Microsoft Kit**: Henrique Luiz Sousa sugeriu que a atualização do Microsoft Kit fosse priorizada antes das tarefas da CAF, uma vez que incluiria novas requisições ([00:11:25](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.peo85k5c8dyd)). Gustavo Akira Uekita concordou com a priorização e informou que puxará essa tarefa à tarde ([00:12:31](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.6y401t7pkqwu)).
  - **\*\*Discussão sobre Componentes e Roteamento (\*Router\*)\*\***: Rudolfo Borges Oliveira levantou uma dúvida técnica sobre a antiga opção de usar componentes como \*part\* em vez de \*application\* e como isso se relaciona com o novo componente, onde todos são \*application\*. Gustavo Akira Uekita explicou que a diretriz anterior era evitar rotas físicas nos consumidores, o que levou ao uso de \*in-memory router\* ([00:12:31](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.6y401t7pkqwu)). Eles confirmaram que não há impedimento técnico, mas seria necessária uma adaptação em \*\*Benefícios\*\* para suportar as novas rotas no formato \*application\* ([00:13:50](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.fm2h5gyxrj4i)).
  - **\*\*Roteamento e \*Callbacks\* em \*Microfrontends\*\*\***: A equipe discutiu o gerenciamento de rotas e a comunicação entre o \*microfrontend\* (Mini App) e o sistema principal, sendo que a principal questão de ter rotas separadas é evitar conflitos de roteamento ([00:14:54](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.54qql5eml6qx)). Eles concordaram que a abordagem correta é o \*microfrontend\* ser "agnóstico" sobre quem o chama, focando apenas em suas rotas internas e utilizando funções de \*callback\* (onComplete, onError, e onBack) na entrada e saída do componente para o orquestrador ([00:15:56](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.4gohud2suq7r)).
  - **\*\*Função do \*Callback\* \`onBack\`\*\***: Foi discutida a função do \*callback\* \`onBack\`, que permite ao usuário retornar ao componente anterior. Rudolfo Borges Oliveira notou que nos fluxos atuais de OTP, não há um caso de uso para \`onBack\`, pois os fluxos são curtos e só utilizam \`onComplete\` e \`onError\` ([00:18:16](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.iaq97bcqtfwm)). Eles concordaram que o controle do estado do fluxo é responsabilidade do \*backend\* (o orquestrador) ([00:20:06](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.n6vblb397gym)).
  - **Implicações da Migração da Biometria Via Link**: Rudolfo Borges Oliveira detalhou que a nova estrutura usará a mesma tecnologia (Vue com Webpack e Module Federation) ([00:25:40](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.iufnasf6axni)). A maior mudança de infraestrutura será a migração para a Cloudflare/Netlify ([00:27:28](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.dialswsbw5of)). Gustavo Akira Uekita anotou que a Biometria Via Link e a Documentoscopia Via Link precisarão ser migradas para a Cloudflare, incluindo a \*pipeline\*, mas consideraram que a complexidade técnica da migração será baixa ([00:26:35](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.uf19zsdy82a6)). Eles concordaram em priorizar a Biometria Via Link, pois a Documentoscopia Via Link não tem usuários em produção ([00:28:20](https://docs.google.com/document/d/1xICPesK_EOstGVGgmqz7tF9YX6LSSUu2QZH1mdDjUwI/edit?ouid=108913238464406425154#heading=h.tdod66jzs3oo)).

### Próximas etapas sugeridas

  - Luiz Morais irá zerar a tarefa do dashboard e puxar outra coisa, junto com a outra que está bloqueada, até o final do dia.
  - Gustavo Akira Uekita irá consertar o teste intermitente em Trush durante a tarde para evitar que a pipeline continue quebrando e puxará a tarefa de atualizar o Microsoft Kit com as novas requisições.
  - Gustavo Akira Uekita irá puxar mais tarefas da CAF por enquanto.
  - Rudolfo Borges Oliveira irá conversar com Aurélio para definir a questão do componente e, em seguida, criará a tarefa relacionada à atualização e unificação das collections.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=aMY1iG2njg2KgLEHMRyGDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 16 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Hallo.  
**Luiz Morais:** Ó,  
**Thiago Lobo Da Silva:** Opa, bom dia. Ja.  
**Luiz Morais:** entrei. Parece que a Kira tá ter caído ali. Aí,  
**Rudolfo Borges Oliveira:** Bom dia,  
**Luiz Morais:** bom dia.  
**Rudolfo Borges Oliveira:** pessoal.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Hallo  
**Luiz Morais:** Опа.  
**Gustavo Akira Uekita:** B  
**Luiz Morais:** Essa guerra aí parece que não vai acabar, né? P que ser coisa rápida.  
**Rudolfo Borges Oliveira:** Você quer? Entendi não.  
**Luiz Morais:** A guerra lá no Irão.  
**Rudolfo Borges Oliveira:** Ah,  
**Luiz Morais:** Pensei que ia ser uma coisa rápida.  
**Rudolfo Borges Oliveira:** guerra.  
**Luiz Morais:** Não vai acabar, né? Tá surpreendendo o Irã.  
**Rudolfo Borges Oliveira:** Agora a guerra da da Ucrânia, né?  
**Luiz Morais:** Ah,  
**Rudolfo Borges Oliveira:** Espero que não se estenda tanto assim como da Ucrânia.  
**Luiz Morais:** é, esse aqui ia ser rápido igual no Venezuela. Maduro falou: "Venga me buscar Trump".  
**Rudolfo Borges Oliveira:** Ela  
**Luiz Morais:** Ele não demorou.  
**Rudolfo Borges Oliveira:** não foi nem guerra, cara.  
**Luiz Morais:** Foi uma humilhação  
**Rudolfo Borges Oliveira:** Éação total.  
**Luiz Morais:** ali.  
   
 

### 00:03:19

   
**Rudolfo Borges Oliveira:** Os caras nem viram do nada.  
**Luiz Morais:** Tem  
**Rudolfo Borges Oliveira:** Do é,  
**Luiz Morais:** vídeo,  
**Rudolfo Borges Oliveira:** do nada Madura acordou lá em Nova York. Que eu tô fazendo aqui?  
**Luiz Morais:** teve um vídeo, eu não sei se é teoria da conspiração,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** aí que chegou dizendo que os caras usaram uma arma de de microondas que fazia o pessoal ficar tonto. E aí por isso que eles não reagiram.  
**Rudolfo Borges Oliveira:** Não, cara.  
**Henrique Luiz Sousa:** E aí, gente? Bom  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Bom dia.  
**Henrique Luiz Sousa:** dia. Onde que foi essa arma aí de de  
**Gustavo Akira Uekita:** Yeah.  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** microondas?  
**Luiz Morais:** não sei se é teoria da conspiração, né? Tem um hoje no mundo militar, não sei se é o canalzinho até sério falando lá,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** escrevendo como foi a a coisa lá no na Venezuela, né? Maduro falou: "Venha me buscar Trump". V foi buscar rapidinho. Aí eles falando que eles não reagiram, não perdeu nenhum homem, porque eles usaram uma arma de microondas e atordoava a pessoa ficava tipo eh fritando o cérebro,  
   
 

### 00:04:28

   
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** a pessoa ficava, os soldados ficaram tontos, eh,  
**Henrique Luiz Sousa:** Aham.  
**Luiz Morais:** convulsionando e não conseguiram reagir. Essa foi a teoria,  
**Henrique Luiz Sousa:** Caraca.  
**Luiz Morais:** né? Não sei se foi verdade. Eu não duvido que tenha armas assim, não, né?  
**Rudolfo Borges Oliveira:** Também não duvido não, cara.  
**Henrique Luiz Sousa:** Não.  
**Rudolfo Borges Oliveira:** Acho que tem muita coisa que a gente tá guardado,  
**Gustavo Akira Uekita:** M.  
**Rudolfo Borges Oliveira:** sabe? Tipo, ali tanto do lado da China, lá dos Estados Unidos também.  
**Henrique Luiz Sousa:** Eh,  
**Rudolfo Borges Oliveira:** E esse é meu medo,  
**Henrique Luiz Sousa:** e eu acho que o, né,  
**Rudolfo Borges Oliveira:** sabe?  
**Henrique Luiz Sousa:** e os Estados Unidos nem mostrou, tipo, as armas mais potentes deles, sabe,  
**Luiz Morais:** Eles não mostraram nada ainda,  
**Henrique Luiz Sousa:** nesses ataques que eles estão fazendo,  
**Rudolfo Borges Oliveira:** Exatamente,  
**Luiz Morais:** cara.  
**Henrique Luiz Sousa:** eles estão com usando tecnologia obsoleta.  
**Rudolfo Borges Oliveira:** exatamente.  
**Luiz Morais:** Eles estão eles estão aliviando o estoque que tá lá preso lá sem Vamos fazer uma guerrinha porque  
**Rudolfo Borges Oliveira:** E esse é meu medo,  
**Thiago Lobo Da Silva:** É verdade.  
   
 

### 00:05:14

   
**Henrique Luiz Sousa:** Eh, Eh,  
**Luiz Morais:** tô um estoque aqui velho demais  
**Rudolfo Borges Oliveira:** né?  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** jogando as armas convencional, aquelas aquela que todo mundo já viu mesmo.  
**Rudolfo Borges Oliveira:** É,  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** É só que meu destaque antigo.  
**Rudolfo Borges Oliveira:** e eu tava até lendo hoje um comentário mais cedo eh de uma lista de guerra falando sobre como se tornou banal falar de usar arma nuclear, né, usar a bomba anatômica, essas coisas. Tipo, isso aí pode acabar com o mundo,  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** cara. Não pode ser tão banal assim, sabe? Não dá para tratar uma coisa tão crítica como algo tão banal.  
**Henrique Luiz Sousa:** Uhum. Eh, oh, eu tava lendo uma umas umas matérias também, fonte meio suspeita aí, meio estranha, mas dizia nessa matéria que eh essas guerras que estão rolando agora, que que os Estados Unidos está fazendo, é tudo para enfraquecer a China, né, para desacelerar o crescimento dela. Então, Venezuela, a agora o Irã também eram todos são fornecedores de matéria que acelera ali a o crescimento da economia chinesa. Não sei se é real ou não, mas faz bastante  
   
 

### 00:06:26

   
**Rudolfo Borges Oliveira:** faz sentido até o Brasil também,  
**Gustavo Akira Uekita:** Faz bastante sentido.  
**Henrique Luiz Sousa:** sentido.  
**Rudolfo Borges Oliveira:** né? O Brasil também é um fornecedor de matéria prima paraa China, né? E aí falam que tem uma base da China aqui na Bahia. Cara, meu condomínio tem muito chinês.  
**Henrique Luiz Sousa:** Угуm.  
**Rudolfo Borges Oliveira:** A B tem qu 99 casos aqui nesse economío que eu moro que eles estão colocando os os funcionários da BOD aqui,  
**Thiago Lobo Da Silva:** Caraca.  
**Rudolfo Borges Oliveira:** né? a fábrica aqui em Camaçari. E aí daqui a pouco tem um tomar rock aqui na aqui no condomínio e aí tô no meio da dele e e interrompe tudo  
**Luiz Morais:** E e vocês viram aquela matéria no jornal que diz que os Estados Unidos  
**Rudolfo Borges Oliveira:** aí. Sim, sim.  
**Gustavo Akira Uekita:** Se  
**Rudolfo Borges Oliveira:** É só a fábrica da Bí, pô. Nada mais.  
**Henrique Luiz Sousa:** Será? Será?  
**Rudolfo Borges Oliveira:** Será?  
**Luiz Morais:** Será?  
**Rudolfo Borges Oliveira:** Não sei. Demorou tanto para ficar pronto? Uma fábrica de carro demorou tanto para ficar  
**Luiz Morais:** Será?  
**Rudolfo Borges Oliveira:** pronto.  
   
 

### 00:07:28

   
**Gustavo Akira Uekita:** Acho que demorou, hein? Essa fábrica da B. Demorou para ficar pronto,  
**Rudolfo Borges Oliveira:** Pois é,  
**Gustavo Akira Uekita:** hein?  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** Uma fábrica de carro não demora tanto assim,  
**Rudolfo Borges Oliveira:** Pois é.  
**Gustavo Akira Uekita:** não. Ou pelo menos não era para demorar  
**Rudolfo Borges Oliveira:** Não duvido nada também.  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** não.  
**Rudolfo Borges Oliveira:** Não duvido nada também.  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** Bora para dentro, pessoal.  
**Henrique Luiz Sousa:** vamos embora. St.  
**Gustavo Akira Uekita:** Eh, vocês estão vendo minha tela?  
**Luiz Morais:** Sì.  
**Gustavo Akira Uekita:** Boa. E então vamos da esquerda, da direita pra esquerda. Tiago.  
**Thiago Lobo Da Silva:** Boa. É, essa daí abriu code de review, né? Da quinta na sexta a gente deixou em stage ali para analisar os logs e tudo mais. Aparentemente nada foi quebrado. Aí hoje eu abri o PR aí dá pra gente revisar também, fazer com alteração se for preciso, mas eh sem problemas em stage aí pelos dias que a gente deixou.  
   
 

### 00:08:34

   
**Gustavo Akira Uekita:** Bom,  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** eh, beleza. Mais algum ponto, Thaago?  
**Thiago Lobo Da Silva:** Não, acho que é isso aí.  
**Gustavo Akira Uekita:** Beleza, Luiz. M.  
**Luiz Morais:** tô nessa do dashboard, tá naquele status lá feito, testando. Até o final do dia eu consigo zerar ela e eh já puxar outra coisa aí e junto com essa outra que tá em block também.  
**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu eu já coloquei dos templates estruturados e não estruturados da CAF. Tô adiantando as tarefas da CAF. Peço que vocês avisem a parte de documentações que eu atualizei. É uma parte bem pequena, tá pessoal? A gente não fala muito sobre como a gente decide providers paraos nossos consumidores, porque não interessa muito a eles também. H da parte da implementação do cliente da CF já tá em code review, tá? Eh, o Thiago já provou, se eu não me engano, daqui a pouquinho já vou colocar para produção. E esse cara aqui eu vou fechar, tá, Renque? da da análise da queda dos números de conversão que eu esqueci de fechar, mas você tinha falado para eu fechar.  
   
 

### 00:09:52

   
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Beleza? Eh, da minha parte é isso. Eu vou puxar mais tarefas da CAF enquanto eh por enquanto, né? Eh, já que a gente não tem nenhuma diretriz certinha de o que que a gente vai seguir, por enquanto é CAF que eu entendi, mas eu tô puxando tarefas da CAF, só para não ficar parado também. Tô verificando outras coisas. Eh, percebi que temos um teste intermitente lá em Trush, então eu vou consertar esse teste também na tarde, só para não ficar quebrando a nossa pipeline por causa de um teste que não tem nem a ver com os contextos que a gente hoje mexe. E é isso. Ah, o teste intermitente é no contexto de face capture do da antiga pô pessoal, alguma pos dele?  
**Rudolfo Borges Oliveira:** rapidão. Eu fiquei de conversar com a Aurélio hoje pela manhã sobre aquele ponto lá da collection e iniciar ali uma conversa sobre o migração do componente, mas acabou que essa conversa não rolou, aí eu não puxei a tesca ali que eu iria puxar. É assim que eu consegui bater esse papo com ele, até para definir como vai ficar ali a questão do acho que mais o componente na verdade, né?  
   
 

### 00:11:25

   
**Rudolfo Borges Oliveira:** Aí eu crio tes que já já começa a  
**Gustavo Akira Uekita:** Beleza. Ah,  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** falando dessas tarefas, tá aqui embaixo, ó.  
**Rudolfo Borges Oliveira:** spar.  
**Gustavo Akira Uekita:** Se eu e se que seria atualizar o a questão das collections, né? Eh, atualizar e unificar as collections, na verdade, por causa que tão separadas por aí. Tem trusting postm collections, trusting outras coisas. Depois que tiver essas definições, eu escrevo certinho a tarefa. E da Microsoft do Kit. Eu não sei se eu vou puxar essa tarefa depois antes ou se a gente já puxa  
**Rudolfo Borges Oliveira:** Tá.  
**Gustavo Akira Uekita:** todas da CAF primeiro. Henrique.  
**Henrique Luiz Sousa:** Oi, desculpa. Eh, qual tarefa você tava falando antes da CAF que eu perdi?  
**Gustavo Akira Uekita:** Ah, da de isso.  
**Henrique Luiz Sousa:** Microsoft Kit,  
**Gustavo Akira Uekita:** Atualizar Microsoft tok colocar as novas as novas requisições.  
**Rudolfo Borges Oliveira:** Eu  
**Henrique Luiz Sousa:** cara. Eu acho acho importante a gente puxar isso já eh antes até da CAF, tá? a gente fazer essas atualizações e em seguida a gente olha para pra integração da  
   
 

### 00:12:31

   
**Gustavo Akira Uekita:** Beleza.  
**Henrique Luiz Sousa:** CAF também.  
**Gustavo Akira Uekita:** Beleza. Então eu vou puxar essa tarefa à  
**Henrique Luiz Sousa:** Beleza?  
**Gustavo Akira Uekita:** tarde.  
**Rudolfo Borges Oliveira:** tenho mais uma dúvida rapidão. Eh, no passado vocês optaram em usar o componente com parte ou tinha algum algum ponto técnico que limitava ali o uso do da application? Eu tô perguntando porque lá no novo componente todos os todos os componentes são application,  
**Gustavo Akira Uekita:** Eh,  
**Rudolfo Borges Oliveira:** né? Eh, não sei se a gente teria que refazer ali, fazer não, alterar o formato de biometria ou criar uma camada de adaptação para aplication, se teria algum tipo de problema técnico,  
**Gustavo Akira Uekita:** problema técnico,  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** exatamente, não tem, mas o que que acontece antes da antigamente, né, quando a gente estava implementando biometria, a diretriz era pra gente não ter nenhuma rota eh física em nossos nos nossos consumidores. Então, tipo, pessoal não queria que tivesse, por exemplo, auto RFI barra biometria barra sucesso/er erro. Eles queriam que a gente tivesse escondido, entre aspas, né, dentro da URL. Tanto que a gente utiliza hoje em memory router,  
   
 

### 00:13:50

   
**Rudolfo Borges Oliveira:** Certo.  
**Gustavo Akira Uekita:** que não determina que a gente para que a gente não tenha que ter nenhuma mudança de URL física. Só teria que mudar o ro, então, por causa que teria que por causa que para aparecer agora teria que ser um browser holir a parte de trás, né, que é a parte do base URL que vai ter, né, que é a URL da própria BU e continuar,  
**Rudolfo Borges Oliveira:** Sì,  
**Gustavo Akira Uekita:** mas nem não tem nenhuma nenhum impedimento, né,  
**Rudolfo Borges Oliveira:** Tá, mas teria que ter que ter uma adaptação de benefícios, né, para usar nesse formato,  
**Gustavo Akira Uekita:** Exatamente. Teria que ter uma adaptação de benefícios.  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** A, e adapta teria que ter adaptação de benefícios para eles suportarem essas rotas.  
**Luiz Morais:** o nosso o nosso Minep, na verdade, onde qualquer domínio ele roda,  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** né? Aí, no caso é lá em benefícios que tem que fazer esse ajuste, se eles mandam para o nosso domínio como hoje ou se eles simplesmente eh eh injetam lá portam eh dentro do deles,  
**Rudolfo Borges Oliveira:** É,  
**Gustavo Akira Uekita:** Eh,  
**Rudolfo Borges Oliveira:** mas benefícios ele não não gerencia rotter da gente,  
   
 

### 00:14:54

   
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** né? Ele benefício só start  
**Gustavo Akira Uekita:** eu só starta o fluxo só e eh mas eh só na vi link que  
**Luiz Morais:** Só é só não havia link, né?  
**Rudolfo Borges Oliveira:** fluxo.  
**Gustavo Akira Uekita:** a gente meio que gerencia tudo.  
**Luiz Morais:** entra no nosso  
**Gustavo Akira Uekita:** A única que a a única questão de ter ter das rotas é só para não ter nenhum  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** tipo de bater nenhuma rota, né? para não ter duas rotas iguais dentro do próprio próprio componente,  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Gustavo Akira Uekita:** as para não ter confusões, né? Vamos dizer assim, vamos evitar que de ter confusões ou possíveis problemas de roteamento, né?  
**Rudolfo Borges Oliveira:** Mas eu acho que não vai ter problema não, porque acho que a ideia é ter barra autocket, que é bu produto, né?  
**Gustavo Akira Uekita:** M  
**Rudolfo Borges Oliveira:** Barra é o componente, no caso authentication e aí as rotas de autentication, entendeu? Vai ficar isolado de  
**Luiz Morais:** Acho que do jeito que o nosso webpack,  
**Rudolfo Borges Oliveira:** queix  
**Luiz Morais:** do jeito que o webc que injeta nosso componente lá,  
**Henrique Luiz Sousa:** Ah.  
**Luiz Morais:** a gente nem enxerga, né, o o a rota para trás,  
   
 

### 00:15:56

   
**Rudolfo Borges Oliveira:** enxerga. Exato.  
**Luiz Morais:** a gente só enxerga o nosso como fosse subrotas finais a  
**Gustavo Akira Uekita:** Sim.  
**Rudolfo Borges Oliveira:** É porque de vocês é parte, né? Mas da forma como eles estão fazendo lá,  
**Luiz Morais:** Всё.  
**Rudolfo Borges Oliveira:** a rota vai ficar num browser.  
**Gustavo Akira Uekita:** Hum. Não, mas dá sim para fazer. Só teria que ver os impactos em benefícios, tá?  
**Rudolfo Borges Oliveira:** R  
**Gustavo Akira Uekita:** Se se tiver algum impacto em benefícios, eu recomendo testar em benefícios, principalmente porque eh auto é menos impactante, mas também recomendaria, principalmente em documentoscopia,  
**Henrique Luiz Sousa:** เ  
**Gustavo Akira Uekita:** por causa que ali você tem o nosso microfrontend sendo usado em alguns casos, que é caso hub, se eu não me engano. Eh, mas de resto eu não vejo nenhum problema técnico, tá? É mais um, é mais um uma questão de alinhamento.  
**Rudolfo Borges Oliveira:** Tá beleza.  
**Luiz Morais:** Essa sei lá, até porque aqui se fizer alguma regra aqui pode ficar dependência do fica a inversão, que a dependência invertid acoplamento, né? os componentes pai, digamos assim, dependendo dos filhos da gente aqui. A gente tem que ser meio que ignorante sobre o jeito que eles roteam a gente.  
   
 

### 00:17:09

   
**Luiz Morais:** A gente tem o nosso micro aqui e a forma que a gente trabalha aqui dentro do nosso contexto. Não, não tem regra aqui que interfira na nas rotas  
**Rudolfo Borges Oliveira:** Ah, mas é isso mesmo.  
**Luiz Morais:** superiores.  
**Rudolfo Borges Oliveira:** As rotas elas são do componente e a gente só tem funções de callback na entrada do componente e na saída. Então nós temos três funções de callback, que é on complete, on error e on back.  
**Luiz Morais:** Perfeito.  
**Rudolfo Borges Oliveira:** E aí o orquestrador ele passa essas funções pra gente e dentro do nosso fluxo a gente chama essa função quando fizer sentido chamado. Mas a gente não tem noção nenhuma sobre quem tá chamando,  
**Luiz Morais:** Perfeito.  
**Rudolfo Borges Oliveira:** qual a rota que tá sendo usada. A gente tem acesso tem noção só das nossas conhecimento sobre as nossas rotas, né? A rota do componente que vem como prefixo ali,  
**Luiz Morais:** Perfeito.  
**Rudolfo Borges Oliveira:** a gente não é é agnóstico pra gente.  
**Luiz Morais:** Nossa.  
**Gustavo Akira Uekita:** Bom, eh, é isso mesmo, né? Tipo, a gente não quer ter nenhum contexto de fora, né? a gente não quer ter nem conhecimento do que acontece fora da biometria. Eh, esses cowbacks são muito bons.  
   
 

### 00:18:16

   
**Gustavo Akira Uekita:** A gente também tem os nossos cowbacks internos, né, que é das próprias mini apps. É, é só não entendi qual o terceiro callback, mas é o error, on  
**Rudolfo Borges Oliveira:** E o back para retornar, se tiver que retornar para pro componente anterior, né?  
**Gustavo Akira Uekita:** a gente tem que ter essa capacidade dentro de trust para  
**Rudolfo Borges Oliveira:** Eu  
**Gustavo Akira Uekita:** retornar.  
**Luiz Morais:** É o mesmo que que quando eu termino hoje.  
**Rudolfo Borges Oliveira:** acho não é só não.  
**Luiz Morais:** Mas agora, qual a diferença do complete com o back? Eu fiquei em dúvida.  
**Rudolfo Borges Oliveira:** O back é quero retornar pro componente anterior.  
**Luiz Morais:** Ah, a voltar a voltar, né?  
**Rudolfo Borges Oliveira:** Voltar isso é o exatamente.  
**Luiz Morais:** tipo voltar sem completar, sem dar erro e sem completar, né? Ah,  
**Rudolfo Borges Oliveira:** É, eu não vi nenhum caso do OTP.  
**Luiz Morais:** entendi.  
**Rudolfo Borges Oliveira:** Nós finalizamos o fluxo e só usamos um complete um erro, né?  
**Luiz Morais:** Acho que hoje a gente só tem um compite aqui no no Mine,  
**Gustavo Akira Uekita:** A gente só é só os dois.  
**Rudolfo Borges Oliveira:** É um error.  
**Gustavo Akira Uekita:** A gente tem os dois,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** um complete e um error.  
   
 

### 00:19:17

   
**Rudolfo Borges Oliveira:** Exato.  
**Luiz Morais:** E um erro não tem o back ainda tá.  
**Rudolfo Borges Oliveira:** É, eu não vi nenhum caso de uso não,  
**Gustavo Akira Uekita:** Não.  
**Rudolfo Borges Oliveira:** cara.  
**Luiz Morais:** É importante também, né?  
**Rudolfo Borges Oliveira:** Eh,  
**Luiz Morais:** que a pessoa pode, o usuário pode voltar realmente é navegação  
**Rudolfo Borges Oliveira:** talvez pelo menu de navegação, mas o menu não existe hoje,  
**Luiz Morais:** mesmo,  
**Rudolfo Borges Oliveira:** então talvez pelo de navegação tem essa opção,  
**Gustavo Akira Uekita:** Uhum.  
**Rudolfo Borges Oliveira:** mas não temos caso dentro do OTP ainda para uso  
**Luiz Morais:** mas senão ele volta do começo, né? Hoje realmente se a gente fizer eh eh refresh, fazer alguma coisa volta do começo do nosso miniep, né? Não sei como vai funcionar assim. É interessante, né? Principalmente eles querem as questões de reconstruir o estado, devem ter esse back. Deve ser mais para isso também.  
**Gustavo Akira Uekita:** Eh,  
**Rudolfo Borges Oliveira:** Não sei, não fez sentido para mim ainda não,  
**Luiz Morais:** Boa.  
**Rudolfo Borges Oliveira:** mas existe essa opção lá.  
**Gustavo Akira Uekita:** eh, vamos ver o que que faz sentido, o que que não faz para trch Depois a gente vai vendo se o pessoal fala pra gente implementar ou  
   
 

### 00:20:06

   
**Rudolfo Borges Oliveira:** É,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** não.  
**Rudolfo Borges Oliveira:** é da forma como tá  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** mas acho que ele vai ter controle maior do estado assim, né? eu poder voltar para o passo anterior.  
**Rudolfo Borges Oliveira:** hoje.  
**Gustavo Akira Uekita:** boa semana Henrique.  
**Luiz Morais:** Valeu,  
**Gustavo Akira Uekita:** É o o estado é controlado pelo back end na teoria no na questão de, por exemplo, carrega tela, etc. É tudo responsabilidade do back end.  
**Rudolfo Borges Oliveira:** Sì.  
**Gustavo Akira Uekita:** Qual tela vai carregar, qual componente vai carregar, é o orquestrador que vai falar. Eh, isso acontece benefício também.  
**Rudolfo Borges Oliveira:** S.  
**Gustavo Akira Uekita:** A a única questão é sempre vai ter OTP aparentemente que para fazer login e etcendo, pelo menos em benefício é assim. Eh, mas tem  
**Rudolfo Borges Oliveira:** Tem é o passo anterior a  
**Gustavo Akira Uekita:** bom. Eh, mas assim, o back até hoje a gente não sei se teria alguma coisa,  
**Rudolfo Borges Oliveira:** biometria.  
**Gustavo Akira Uekita:** porque é bem difícil a gente voltar.  
**Luiz Morais:** para gente interna não, né?  
**Gustavo Akira Uekita:** Não, para pra gente, tipo assim, para nosso componente,  
   
 

### 00:21:05

   
**Luiz Morais:** Não.  
**Gustavo Akira Uekita:** eu não vejo sentido por causa que nosso passo é obrigatório  
**Rudolfo Borges Oliveira:** Uhum.  
**Gustavo Akira Uekita:** na maioria dos casos,  
**Luiz Morais:** É só só se fosse o próprio ABU que chama a gente,  
**Gustavo Akira Uekita:** né?  
**Luiz Morais:** ele dissesse assim, por exemplo, olha, se o usuário voltar sem completar, aí eu vou mandar essa essa função que de repente leva para uma tela e que você precisa é diferente da tela de completar e de erro,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Eh, deveria pelo  
**Luiz Morais:** onde ele vai, é, acho que é mais quem chama a gente mesmo que pode realmente ter alguma coisa a fazer quando o usuário volta antes de completar, né? seria uma biometria completa, digamos assim, leva para uma tela que vai tratar isso. Mas a gente aqui internamente acho que,  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** né, só se algum dia a gente criar muitas etapas da biometria e fizer sentido o usuário continuar de onde parou, mas por enquanto se ele não completa, não, ele realmente vai ter que começar do começo da biometria, no caso, um exemplo. Mas para bu assim,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** a gente não tá vendo aqui, de repente pode fazer sentido.  
   
 

### 00:22:10

   
**Luiz Morais:** Entendi. Mas de toda forma a gente teria que implementar isso que a gente não tem,  
**Gustavo Akira Uekita:** é,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** se fosse para implementar,  
**Luiz Morais:** Não, talvez seja bem parecida comite,  
**Gustavo Akira Uekita:** é,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** se fosse para implementar,  
**Luiz Morais:** Aí só criar um  
**Gustavo Akira Uekita:** né? É, é que o W Complete,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** ele significa algum status final, né? Tipo, você ele vai ele representa para BU que terminou de alguma forma.  
**Luiz Morais:** é.  
**Gustavo Akira Uekita:** Pode ser Greyzone,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** pode ser ã pode ser aprovado, reprovado, tanto faz. Completou.  
**Luiz Morais:** Por exemplo, se é acho que  
**Gustavo Akira Uekita:** Ja.  
**Rudolfo Borges Oliveira:** Acho que no caso de OTP P ou completo de sucesso.  
**Luiz Morais:** sim também.  
**Rudolfo Borges Oliveira:** TP caso sucesso.  
**Luiz Morais:** Agora umback deve umback poderia ser tipo tanto voltar ao navegador quanto a pessoa fechou a janela, aí de repente chama aquela callback de que ele pediu, que a BU pediu para chamar. A gente manda um feedback que o usuário desistiu, por exemplo, né?  
   
 

### 00:23:01

   
**Luiz Morais:** Aí ele vai fazer alguma ação com isso lá. Porque hoje, se eu não me engano, se a gente fechar a janela, desistir, a gente não manda nada para eles,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** é que isso daí seria da janela,  
**Luiz Morais:** Vamos  
**Gustavo Akira Uekita:** né? Se eu for pensar, né,  
**Luiz Morais:** lá.  
**Gustavo Akira Uekita:** que tipo window seria uma um evento de janela. Então, na própria jornada já pode já pode fazer a captura, porque, tipo, se você for pensar é o Window, não vou lembrar, não vou lembrar do evento, mas é event lá para fazer um event lister e  
**Luiz Morais:** É, eles poderiam controlar de lá também,  
**Gustavo Akira Uekita:** ouvir. Ah, a gente pode controlar também.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Não vejo o problema de a gente controlar o o event listener também, mas é é uma coisa mais global.  
**Rudolfo Borges Oliveira:** É, eu acho que isso faz mais sentido dentro da jornada da BU,  
**Luiz Morais:** É.  
**Rudolfo Borges Oliveira:** sabe?  
**Luiz Morais:** Amém.  
**Rudolfo Borges Oliveira:** Por exemplo,  
**Gustavo Akira Uekita:** Mhm.  
**Rudolfo Borges Oliveira:** eh, eu iniciei o preenchimento de alguma informação e preencher errado, quero voltar e ter a opidade de preencher de novo.  
   
 

### 00:23:57

   
**Rudolfo Borges Oliveira:** Eu acho que para TP biometria não faz sentido ter um porque o TP não tem a gente recebe a função, mas a gente não usa. Não faz sentido.  
**Luiz Morais:** ATP é o que mesmo?  
**Rudolfo Borges Oliveira:** Usar é a validação,  
**Luiz Morais:** ATP é  
**Gustavo Akira Uekita:** aqui e é é validação,  
**Rudolfo Borges Oliveira:** né? Autenticação.  
**Luiz Morais:** o  
**Gustavo Akira Uekita:** por exemplo, por e-mail ou por SMS. Aquele lá que eu que eu falei que a gente lá no quando você loga na  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** no aplicativo da Acreditas, você não recebe um SMS. Esse é o OTP.  
**Rudolfo Borges Oliveira:** Sì.  
**Luiz Morais:** Uhum. É um fluxo interno bem micro também, né? Esses fluxos micro pequenos não faz muito sentido. Só se quando um fluxo interno tiver muitas etapas,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** aí de repente e ele mandar um all back, a gente de repente passar para eles um de onde a pessoa parou, passar mais alguma informação, pode fazer sentido. Enfim, talvez tenha casa que faça sentido, talvez tenha casa que não,  
**Rudolfo Borges Oliveira:** Sì.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Ah, gente, eu eu eu sendo bem sincero, eu prefiro eh vamos eu prefiro focar agora em trush, né?  
   
 

### 00:24:51

   
**Gustavo Akira Uekita:** Vamos tocar nos nossos componentes,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** porque se a gente for muito além,  
**Rudolfo Borges Oliveira:** Sì, sì,  
**Gustavo Akira Uekita:** a gente vai começar a entrar na área de BU. Eh,  
**Rudolfo Borges Oliveira:** sì.  
**Gustavo Akira Uekita:** e como plataforma não é muito legal,  
**Luiz Morais:** é  
**Gustavo Akira Uekita:** porque a gente é agnóstico.  
**Rudolfo Borges Oliveira:** Aham. Eh, da forma como tá hoje,  
**Gustavo Akira Uekita:** Ja.  
**Luiz Morais:** feito.  
**Rudolfo Borges Oliveira:** eh, biometria tá como um part de um componente application dentro do ID. Então, tipo, eles pegaram o que vocês fizeram, como Mateus 3, pegaram o que vocês fizeram,  
**Gustavo Akira Uekita:** Угуm.  
**Rudolfo Borges Oliveira:** criaram um application, jogaram o dentro desse application e funciona assim. Vai ter uma única rota, vai ser a rota de entrada do biométric lá que for compr criar. Eu já já funciona isso aí.  
**Luiz Morais:** barra aí depois do barra é as rotas noas  
**Rudolfo Borges Oliveira:** Não tem mais nada. Exatamente. Eh,  
**Gustavo Akira Uekita:** Угуm.  
**Rudolfo Borges Oliveira:** funciona. Só tá diferente dos demais componentes que foram construídos de dentro do  
   
 

### 00:25:40

   
**Luiz Morais:** Continua usando a mesma a mesma tecnologia,  
**Rudolfo Borges Oliveira:** diretamente.  
**Luiz Morais:** webpack, essas mecanismos ou pensou em mudar alguma coisa?  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** usar tipo upgrade diversões.  
**Gustavo Akira Uekita:** é Webpack.  
**Rudolfo Borges Oliveira:** É, acho que é que a gente usa,  
**Luiz Morais:** Võr  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** É,  
**Rudolfo Borges Oliveira:** Acho que é  
**Gustavo Akira Uekita:** é, é, é vi com Webpack. Eh, eh, o que que acontece?  
**Luiz Morais:** Ej  
**Rudolfo Borges Oliveira:** 20.  
**Gustavo Akira Uekita:** Não vai mudar isso, tá?  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Para porque a gente não vai mudar a biblioteca que a gente usa atualmente também. Então é é a SPA de qualquer forma. Então 5 SPA vai continuar, então vai continuar do mesmo jeito. Modul Federation,  
**Rudolfo Borges Oliveira:** Uhum.  
**Gustavo Akira Uekita:** então tá tudo certo. O jeito que a gente implementou não vai mudar tanto, graças a Deus, mas assim vai ter algumas mudanças obviamente, mas tipo, não vai ser tão impactante assim, tá pessoal? Pelo menos o que o Rodolfo falou, vai ser só uma mudança de browser holer, vai ter algumas verificações de alinhamento,  
   
 

### 00:26:35

   
**Rudolfo Borges Oliveira:** Sei.  
**Gustavo Akira Uekita:** mas eh complexidade técnica eu acho que vai ser bem baixo.  
**Rudolfo Borges Oliveira:** Sim,  
**Luiz Morais:** É massa.  
**Gustavo Akira Uekita:** É, é, é só tomar cuidado já.  
**Rudolfo Borges Oliveira:** já tá usando o credit também, né? Facinho de  
**Gustavo Akira Uekita:** A a única questão é que os nossos ST vai continuar não usando Creditas  
**Rudolfo Borges Oliveira:** migrar,  
**Gustavo Akira Uekita:** no É,  
**Rudolfo Borges Oliveira:** não. Tudo bem.  
**Gustavo Akira Uekita:** mas aí aí não tem o que fazer.  
**Rudolfo Borges Oliveira:** Aí não tem o que fazer também. Aí querer demais também,  
**Gustavo Akira Uekita:** Mas a gente falando assim,  
**Rudolfo Borges Oliveira:** né?  
**Gustavo Akira Uekita:** então então será você vai começar seguir o nosso padrão aí, será vai tá um grande não na nossa cara.  
**Rudolfo Borges Oliveira:** Sim,  
**Gustavo Akira Uekita:** Ah, mas outra questão é os assets,  
**Rudolfo Borges Oliveira:** sim.  
**Gustavo Akira Uekita:** como funcionam hoje? Vão continuar funcionando, certo? Aí,  
**Rudolfo Borges Oliveira:** Sim.  
**Gustavo Akira Uekita:** sim. Beleza.  
**Rudolfo Borges Oliveira:** Assets. Assets de SDK ou Ah,  
**Gustavo Akira Uekita:** Isso.  
   
 

### 00:27:28

   
**Rudolfo Borges Oliveira:** sim. Isso aí não muda.  
**Gustavo Akira Uekita:** Beleza.  
**Rudolfo Borges Oliveira:** O que vai mudar? Eu não sei onde o de eu não sei onde o benefício tá rodando hoje,  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** mas essa nova estrutura tá rodando na Cloudf, então tá rodando lá no Netfar.  
**Gustavo Akira Uekita:** no Net Wifi.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** Acho que a única mudança que eu vejo aí em termos de infraestrutura é essa.  
**Gustavo Akira Uekita:** É,  
**Rudolfo Borges Oliveira:** O resto é igual.  
**Gustavo Akira Uekita:** então a gente vai ter que migrar eh atualmente a gente tá indofy pro Trust Apps, então depois a gente vai ter que migrar o biometria via Link para lá. Isso. Aometria vi e documentoscopia via link vai ter que migrar depois.  
**Rudolfo Borges Oliveira:** Tá.  
**Gustavo Akira Uekita:** Já vou deixar anotado já aqui. Trá quer umas tarefinhas.  
**Rudolfo Borges Oliveira:** É, mas o que seria? Ah, seria só URL que point devolve,  
**Gustavo Akira Uekita:** Isso aí teria que migrar para caso e também a pipeline,  
**Rudolfo Borges Oliveira:** tá?  
**Gustavo Akira Uekita:** né?  
   
 

### 00:28:20

   
**Gustavo Akira Uekita:** Por causa que a pipeline hoje em dia tem a terraform para Netfar e depois a gente vai ter que só fazer o  
**Rudolfo Borges Oliveira:** Hum. Sim, sim.  
**Gustavo Akira Uekita:** change para ir para Cloud FL.  
**Rudolfo Borges Oliveira:** Mas esse a pipeline é meio que agnóstico porque quem entra dentro do id já ganha pipeline pronta,  
**Gustavo Akira Uekita:** Ah,  
**Rudolfo Borges Oliveira:** sabe?  
**Gustavo Akira Uekita:** sim. Aí é bom.  
**Rudolfo Borges Oliveira:** Então você cria o componente dentro do ideline ali com o deploy na na cloud flash. Certinho. Eu acho que de fato o link lá no end point tem que mudar realmente,  
**Gustavo Akira Uekita:** Bom.  
**Rudolfo Borges Oliveira:** mas ok, dá para conviver, dá para ter deixar na na Tify quando a gente tá subindo aqui,  
**Gustavo Akira Uekita:** Uhum.  
**Rudolfo Borges Oliveira:** depois só muda o link, né?  
**Gustavo Akira Uekita:** Sim.  
**Rudolfo Borges Oliveira:** Se cair um lado ou no outro vai dar no mesmo, né?  
**Gustavo Akira Uekita:** Eh,  
**Rudolfo Borges Oliveira:** Não vai ter não vai ter problema,  
**Gustavo Akira Uekita:** não vai ter problema.  
**Rudolfo Borges Oliveira:** tá gente?  
**Gustavo Akira Uekita:** Eh,  
**Rudolfo Borges Oliveira:** Dá pra gente bolar uma estratégia de rolar.  
**Gustavo Akira Uekita:** sem que meu único medo é rout da biometria vialink. Tô tô com medoscopia vialink. Não tem nenhum usuário em produção, é só a gente fazendo deb. Então o meu maior medo é biometria viol. De resto tá tudo bem.  
**Rudolfo Borges Oliveira:** Tá beleza.  
**Gustavo Akira Uekita:** Se documentoscopia cair, ninguém vai perceber. Só a gente de internet trust vai perceber que documentoscopia me link caiu. Mas como ninguém usa,  
**Rudolfo Borges Oliveira:** 7 Beleza,  
**Gustavo Akira Uekita:** tá tudo bem.  
**Rudolfo Borges Oliveira:** acho que eu vou começar com a mais tarde.  
**Gustavo Akira Uekita:** Beleza.  
**Rudolfo Borges Oliveira:** Espero conseguir conversar com ele hoje,  
**Gustavo Akira Uekita:** Uhum.  
**Rudolfo Borges Oliveira:** porque tem assuntos lá de de usar a para fechar da parte de Pix e eu ia pegar ali meia hora dele para poder fazer um reunião para tocar todos eh fazer um alinhamento geral, sabe, de todos os times. Eh, aí eu não sei se eu conseguir, eu já crio a tese que já vou colocando uns detalhes ali, senão vai ficar aguardando ele ali pra gente avançar.  
**Gustavo Akira Uekita:** Beleza. Eh, é isso, pessoal.  
**Luiz Morais:** Valeu, valeu.  
   
 

### A transcrição foi encerrada após 00:30:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr