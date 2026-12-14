# ð Observações  

 20 de fev. de 2026

## Acoplamento Antigo AE \<\> Novo AE \<\> IA factory

Convidados [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Lucas Roberto De Souza Silva](mailto:lucas.roberto@creditas.com) [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com)

Anexos [Acoplamento Antigo AE \<\> Novo AE \<\> IA factory](https://www.google.com/calendar/event?eid=NXZzbDdjYjc4N280dTJmaDBhNXRwaDJraGggZ3VpbGhlcm1lLmRla2tlckBjcmVkaXRhcy5jb20uYnI) 

Registros da reunião [Transcrição](?tab=t.m8dqolkg74w) 

  

### Resumo

Guilherme Dekker detalhou que o agente de IA inicial focará em guiar o cliente à aceitação da proposta, no estado "convencido", e a confiabilidade da marcação de aceitação da proposta foi discutida com Renan Santos, já que a marcação atual é vista como não totalmente robusta. Aurelio Saraiva expressou preocupação crítica sobre o acoplamento da solução de IA ao *core* antigo (Corner), que deve ser desativado, e Aurelio Saraiva, junto com Eduardo Maçan e Lucas Roberto De Souza Silva, ponderou cenários de implementação, sendo decidido trabalhar inicialmente na arquitetura antiga, assumindo o esforço de migração futura, uma conclusão sumariada por Guilherme Dekker. Renan Santos sugeriu usar o Auto Refi API como *gateway* para simplificar conexões e recomendou Isabela Saques como recurso ideal para a ponte de conhecimento técnico, enquanto Henrique Hideki levantou a necessidade de o time de IA conhecer os *endpoints* da nova arquitetura para evitar sobrecarga no *core* com chamadas de simulação de preço.

### Detalhes

  - **Estados Iniciais e Entregável do Agente**: Guilherme Dekker detalha que o agente inicial terá ferramentas, como APIs ou bases de conhecimento, e se concentrará em três estados: explorar a dor do cliente, triar o *lead* e negociar enquadramento de proposta e taxa. O objetivo desta primeira entrega é que o cliente aceite a proposta, o que é chamado de estado "convencido" ([00:00:00](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.92shus655wtn)).
  - **Marcação de Aceitação de Proposta**: Houve uma discussão sobre a existência de uma "marca forte" ou uma marcação de que a proposta foi aceita na esteira atual. Renan Santos confirma que essa marcação não é obrigatória, mas o sistema tem eventos que registram quando o cliente escolhe uma oferta, embora essa escolha possa ser feita pelo cliente no site ou por um consultor, e pode mudar ([00:01:37](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.f7ngkze0t51w)). Guilherme Dekker sugere que a IA pode ajudar a criar uma marcação forte mais confiável, já que a *proxy* atual do cliente clicar em "quero seguir com essa proposta" não é totalmente confiável ([00:02:47](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.7w4vgqo6s6is)).
  - **Risco de Acoplamento ao Core Antigo**: Aurelio Saraiva levanta uma preocupação crítica sobre onde o trabalho da IA será implementado, alertando que acoplar a solução ao *core* antigo (Corner) representa um risco, pois vai contra o programa de modernização e o *core* precisa ser desligado até o final do ano. Se o trabalho for feito sobre o *core* antigo, há o risco de ter que desligar todo o trabalho de IA ou de impedir o desligamento do *core* ([00:03:45](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.d9jlz1lbnz0y)).
  - **Cenários de Implementação da Solução**: Aurelio Saraiva apresenta três cenários: 1) Trabalhar sobre a nova arquitetura, o que é o ideal, mas a solução só poderia ir para produção após o primeiro pagamento de *lead* na nova esteira; 2) Ligar a solução ao *core* inicialmente para validação, com a certeza de que haverá retrabalho no final do Q2 para conectar à nova estrutura ([00:05:02](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.w2cmoqh1zr48)). Eduardo Maçan sugere uma terceira opção: construir um ambiente temporário à parte para depois migrar para a solução nova, mas Aurelio Saraiva e Lucas Roberto De Souza Silva consideram essa opção quase inviável por exigir a criação de uma esteira completamente nova, incluindo a manutenção do estado dos *leads* e integração com fluxos de contrato e políticas ([00:06:27](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.zeavz19ku5bv)).
  - **Opções de Integração Intermediária**: Guilherme Dekker questiona se existem caminhos intermediários que evitem depender totalmente do *core* ou da nova arquitetura ([00:09:43](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.v609f07o0pwm)). Ele sugere usar ferramentas *low code* como o Twilio para "roubar *leads*" ou bater diretamente na API de *pricing* para integração de oferta ([00:08:33](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.bhgte4fq8hi2)). Renan Santos explica que a comunicação isolada funciona independentemente da esteira, mas o teste de ofertas ou manipulação de documentos exigirá interação com a esteira e suas regras específicas, seja a antiga ou a nova ([00:09:43](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.v609f07o0pwm)).
  - **A Estratégia de Não Esperar a Nova Arquitetura**: Guilherme Dekker considera que o projeto de IA estará pronto antes da nova arquitetura. A decisão é trabalhar com a arquitetura antiga, fazendo poucas conexões iniciais e mantendo claro que haverá um esforço de migração ([00:18:00](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.rd4u1cse32j)) ([00:32:46](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.d741kur8y7ks)). Aurelio Saraiva concorda que é preciso garantir que todos estejam alinhados de que haverá reescrita e retrabalho nas integrações, mas o aprendizado e o fluxo podem ser reaproveitados ([00:19:51](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.xycvj5yvso2v)).
  - **Alternativa para** ***Leads*** **na Nova Esteira**: Renan Santos aponta uma oportunidade de teste na nova esteira: clientes que entrarem na nova esteira, mas enviarem mensagens pelo WhatsApp, não são atendidos pelo consultor hoje por falta de acesso aos dados ([00:14:20](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.nkjnw73nnndv)). Aurelio Saraiva sugere que a IA pode responder a esses clientes, atuando como um agente em vez de um humano, o que poderia ser um teste inicial ([00:17:11](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.dnvdyzp95b9o)).
  - **Conexão Intermediária e Redução de Impacto**: Renan Santos sugere que o time de IA utilize o Auto Refi API (ou Autoact Long) como um *gateway* externo para se conectar, em vez de integrar diretamente ao *core*. Embora a integração vá mudar, usar o Auto Refi pode simplificar a migração futura, pois ele já tem *endpoints* que atualizam ou buscam informações no *core* ([00:21:45](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.380nj11m2sv2)).
  - **Necessidade de Conhecimento em Auto Credenciamento**: Lucas Roberto De Souza Silva pergunta como obter conhecimento para as integrações necessárias, como o simulador de proposta. Renan Santos afirma que a documentação existe, mas é incompleta, sendo necessário alguém com contexto histórico, indicando que pessoas do time de Auto Credenciamento podem ajudar ([00:22:50](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.8xiiwu4fn9ja)).
  - **Alocação de Recurso Híbrido**: Eduardo Maçan e Guilherme Dekker confirmam que a equipe de IA planeja alocar um recurso híbrido que fará a ponte entre Auto Credenciamento e o projeto de IA ([00:23:51](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.chmjwf5ly4ud)). Renan Santos comenta que pessoas do time de convencimento seriam ideais, pois têm contexto de início de esteira, ofertas e já possuem conhecimento em IA e LLM ([00:24:55](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.n4e72uoauml)).
  - **Preocupação com Carga no Core**: Guilherme Dekker levanta a preocupação de que o agente de IA, ao simular preços (o que requer cerca de 10 chamadas no *core* por proposta), possa sobrecarregar o sistema. Renan Santos e Aurelio Saraiva afirmam que o *core* não deve cair com 10 chamadas, mas o volume é um ponto de atenção, pois o *core* é crítico e sua queda afeta toda a esteira ([00:25:54](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.nevu36mmgynj)).
  - **Alternativas para Chamadas de Preço**: Henrique Hideki sugere que o time de IA deveria saber quais *endpoints* estarão disponíveis na nova arquitetura, especialmente o da calculadora. Aurelio Saraiva indica que a abordagem de cálculo pode precisar ser alterada, envolvendo o time de *pricing*, para evitar múltiplas chamadas de tentativa e erro, possivelmente usando estruturas de cálculo criadas no próprio *pricing* ([00:27:40](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.h21w6yhxxi73)).
  - **Desafio de Autenticação e Segurança da Informação**: Aurelio Saraiva apresenta o desafio de garantir a autenticação do usuário na IA, o que é um requisito para a nova arquitetura. É fundamental pensar na segurança, especialmente quando a IA precisar acessar dados para apresentar o contrato para assinatura ([00:30:49](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.u26ow3onh97r)).
  - **Recursos Sugeridos para a Ponte de Conhecimento**: Guilherme Dekker pergunta a Renan Santos sobre nomes para a pessoa que fará a ponte de conhecimento ([00:33:55](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.bwnjdhh6jedn)). Renan Santos recomenda Isabela Saques (Isa), descrita como *fullstack* pleno, tecnicamente muito boa e com boa adaptabilidade, e Sabrina, uma *backend* júnior muito boa e rápida, mas a Isa está mais "pronta". Guilherme Dekker sugere seguir com a indicação da Isa ([00:35:01](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.3ky2r2prh9nw)) ([00:36:41](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.y8jxlmtvpttd)).
  - **Conclusão e Próximos Passos**: Guilherme Dekker sumariza a conclusão da reunião: o time trabalhará na arquitetura antiga, assumindo o esforço de migração futuro, e a solução de IA pode se tornar um *fallback* útil para a nova arquitetura ([00:32:46](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.d741kur8y7ks)). Eles também precisam definir como os *leads* serão configurados para cair para o agente ([00:33:55](https://docs.google.com/document/d/1_7gmz_uUmwAy6yYY3iT1Fdt4VHbeNi_37P1xXbFSy3I/edit?ouid=108913238464406425154#heading=h.bwnjdhh6jedn)).

### Próximas etapas sugeridas

  - O grupo precisará encontrar uma forma de lidar com a segurança da informação e a autenticação na IA para acessar dados e escrever em componentes da plataforma, o que é um requisito para a nova arquitetura de Autoec.
  - Guilherme Dekker e Eduardo Maçan discutirão a estrutura para ceder 'headcounts' de AutoT e Home para o time de IA, garantindo que haja uma pessoa fazendo a ponte de conhecimento entre os times.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=khy_a0o1M4hbTCM4Y7jPDxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de fev. de 2026

## Acoplamento Antigo AE \<\> Novo AE \<\> IA factory - Transcrição

### 00:00:00

   
**Guilherme Dekker:** Então, a gente acha que vai ter que lidar com burocracia, a gente vai ter que lidar com follow-up, a gente vai ter que lidar com refluxos, que ainda é uma realidade, e a gente vai ter que lidar com uma entidade que consegue fazer o cliente assinar um contrato. Então, são mais ou menos esses estados que a gente tá pensando ao todo, mas deixa eu focar principalmente nesses aqui, porque são a nossa primeira entrega, tá? Então, a nossa primeira entrega vai ser um agentão com tools. E aí as tools podem ser APIs ou podem ser bases de conhecimento ou até ultimamente outros agentes, mas por enquanto vai ser um agentão que a gente vai tentar resolver tudo. E ele vai ter esses três estados, ele vai explorar a dor, ele vai triar o lead e ele vai tentar negociar eh enquadramento de proposta e taxa. E o final do nosso primeiro, nosso primeiro entregável vai ser o cliente deu OK na proposta, que é o que a gente chama de convencido, né? Então, na prática, é isso que a gente vai tentar fazer agora. Eh, e a gente vai ter que ter algumas funções, tipo roubar leads e a gente vai ter uma função de ver como é que tá as condições desse cliente e eh se integrar. Tudo bem? aqui.  
   
 

### 00:01:37

   
**Ronaldo Dias:** até aproveitar aqui. Eu eu talvez eu tenha menos contexto de alta. A gente tem uma marca forte, acho que talvez o Renan possa saber desse OK da proposta hoje na nossa esteira. É,  
**Guilherme Dekker:** Não tem, tá?  
**Ronaldo Dias:** OK.  
**Renan Santos:** Acho que eh o que que seria um uma marcação forte que você diz assim, tipo de de certeza  
**Ronaldo Dias:** Eh, a proposta aceita, tipo,  
**Renan Santos:** de  
**Ronaldo Dias:** no em algum lugar, tipo, essas propostas o cliente escolheu, alguma coisa do tipo,  
**Renan Santos:** Não, não tem porque não é obrigatório,  
**Ronaldo Dias:** é só uma transição de de etapa mesmo.  
**Renan Santos:** não é obrigatório, tá? Então, tipo, na na análise de crédito hoje,  
**Ronaldo Dias:** Ah,  
**Renan Santos:** a gente já faz uma, a gente bate em price lá para pegar essa primeira proposta,  
**Ronaldo Dias:** isso.  
**Renan Santos:** sem usuário saber por parte dos planos, a gente bate em 60 vezes e pega ali, ah, tem proposta para 60x para esse cliente, tem. Qual que é o valor máximo? A gente faz esse essio que já faz uma seleção ali, tá? Uma seleção prévia. Eh, quando o usuário é aprovado em crédito, ele cai na tela de oferta, ele não é obrigado a selecionar uma oferta, porque essa oferta já foi pré-selecionada para ele com valor que ele pediu lá no LFM, valor máximo e com a oferta que foi liberado, 60x ou menor na ordem, 60, 54, 48 e tal.  
   
 

### 00:02:47

   
**Renan Santos:** Então ele não é obrigado a escolher. Quando ele escolhe a gente tem a marcação,  
**Ronaldo Dias:** Ja.  
**Renan Santos:** a gente tem eventos, a gente sabe que o cliente fez a escolha, a gente sabe que foi uma escolha dele, mas tem vários cenários, né? O cliente pode escolher no site, o comercial pode escolher por ele na na calculadora do MDO. Eh, então ele pode mudar com frequência isso ao longo da esteira. Então é difícil ter um específico assim.  
**Ronaldo Dias:** Entendi.  
**Guilherme Dekker:** É aqui a a melhor proxy que eu acho que a gente tem, né, é o quando o cliente tá no site, ele clica lá no quero seguir com essa proposta. E mesmo assim não é uma proxy tão boa,  
**Renan Santos:** Isso.  
**Guilherme Dekker:** porque às vezes o cliente só é aquele cliente do clique clique clique,  
**Ronaldo Dias:** Uma  
**Guilherme Dekker:** vai, né? Então não é uma proxy tão boa. A gente acha que com o IA a gente consegue criar melhor talvez esse esse como é que você chamou? Eu gostei do nome essa marca forte.  
**Ronaldo Dias:** marcação forte. Eu chutei o nome aqui, tá?  
**Guilherme Dekker:** Talvez com I a gente consiga ter esse evento.  
**Ronaldo Dias:** О, M.  
**Aurelio Saraiva:** Ó, beleza.  
   
 

### 00:03:45

   
**Aurelio Saraiva:** Eh, eu acho que assim, em em termos de solução, não sei, pelo menos para mim tá tá claro aqui, né, nos objetivos o que que a gente quer fazer, assim, né, eh, até nas evoluções em si, tá? Eh, o que eu gostaria talvez da gente ver discussão é onde que a gente vai fazer isso, sabe? Eu acho que esse que é o ponto de maior dúvida aqui, tá? Eh, onde que a gente vai começar a trabalhar, tá? Por quê? Eh, se se isso ou se esse todo esse trabalho aqui nasce acopulado ao corner, a estrutura antiga, eh, a gente tem alguns riscos aí, porque eu vou tá trabalhando numa iniciativa que vai contra a estrutura, a a o programa de modernização, né? Por quê? Porque no final do ano eu preciso desligar o cor. Ou seja, então se vocês trabalharem em toda uma solução baseada num cor, né, eu vou chegar o final do ano, eu não vou conseguir desligar o cor porque tem uma monte de solução de a plugada no cor ou ou ao contrário, eu vou ter que desligar todo o cor, né, e eu vou desligar todo o trabalho que vocês fizeram ao longo do ano, tá?  
   
 

### 00:05:02

   
**Aurelio Saraiva:** Eh, então algum alguns cenários aqui tô trazendo, tá, gente? Eh, a outra opção é trabalhar essa solução em cima do da nova arquitetura, tá? eh, que seria que seria o ideal, porém ela tem um um problema inicial que é ela não tá pronta, ou seja, eh vocês só conseguiriam eh colocar o projeto de vocês em produção depois que eu  
**Ronaldo Dias:** อ  
**Aurelio Saraiva:** tiver eh o primeiro pagamento de lead na esteira, na esteira nova, ou seja, mesmo que seja um fluxo feliz lá de cliente ouro, né, só a partir desse momento aí sim que daria para plugar ogar a solução de vocês e eu então aí colocaria a solução de vocês em produção, né? Não significa que vocês não conseguiriam adiantar coisas, né? Enquanto a gente tá desenvolvendo ali, tá? Então, só para exemplificar aqui, eh, o terceiro cenário aqui que eu vejo é eh que é um cenário ainda muito de exploração de de vocês, né? Isso seria uma opção também que é OK. Eh, vocês podem plugar essa solução diretamente com o core inicialmente para validar as soluções e e ver como é que vai ser o comportamento, mas sabendo que o em Q2 ali, final de Q2, vocês vão ter que refazer ela para conectar na estrutura nova, tá?  
   
 

### 00:06:27

   
**Aurelio Saraiva:** Eu tô, então assim, eu trouxe alguns cenários aqui só para paraa gente se basear nessas discussões aqui, né, pra gente entender como seriam os melhores caminhos pra gente seguir aqui, né? Eh,  
**Ronaldo Dias:** Eh,  
**Aurelio Saraiva:** assim, tem bastante dependências aqui, né, e conflito de programas, né?  
**Eduardo Maçan:** Eu eu vejo basicamente três caminhos possíveis, independente das dificuldades de cada um, tá? Mas assim, pensando em possibilidades, um a gente fazer isso sempre integrando diretamente em low application, eh, que seria a arquitetura nova, né, usando a mesma fonte ali da do que a arquitetura nova vai usar. E aí a gente tem as dificuldades desse caminho, o core, aí a gente tem essas dificuldades desse caminho que o Aurélio muito bem explicou. E uma terceira que seria isso ser feito num ambiente completamente construído à parte temporário para depois ser migrado para pra solução nova arquitetural. Assim, eu não vejo muitas possibilidades além desses três caminhos aqui para pra gente  
**Ronaldo Dias:** อ  
**Aurelio Saraiva:** É, a terceira não existe,  
**Eduardo Maçan:** explorar.  
**Aurelio Saraiva:** né, Ma? Porque a terceira eu teria que construir uma esteira nova e assim eles tem que roubar lead de algum lugar. Hoje vão roubar lead da esteira nova ou roubar lead da esteira antiga.  
   
 

### 00:07:38

   
**Aurelio Saraiva:** Então eu tenho que me conectar diretamente a essa solução em em algum em algum  
**Eduardo Maçan:** Não, mas eu digo, eh,  
**Aurelio Saraiva:** ponto.  
**Eduardo Maçan:** aí eles mesmos seriam teriam que manter o próprio estado dos leades que eles vão  
**Aurelio Saraiva:** É, mas tem que devolver para esteira, né? Senão não completa. Tem que devolver para esteira. tem todo o fluxo de contrato, tem operação, tem eh políticas, né? Eh, assim, teria para a terceira opção, eles teriam que criar uma esteira completamente nova por conta própria,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** né? Então, eh, ela é bem mais desafiadora do que as outras  
**Ronaldo Dias:** อ  
**Eduardo Maçan:** É, então assim, ela existe, mas ela tá tão difícil porque ela que ela tá na nos degraus de dificuldade ali,  
**Aurelio Saraiva:** opções.  
**Eduardo Maçan:** praticamente inatingível no momento.  
**Aurelio Saraiva:** Sim, sim. E fora que a gente tem um monte de componente na plataforma, não tá nem pronto, né? Eles vão ter que criar coisas do zero praticamente para eles, né?  
**Ronaldo Dias:** Mas acho que uma ponto que talvez possa ser o meio do caminho para diminuir o retrabalho.  
   
 

### 00:08:33

   
**Ronaldo Dias:** Acho que algum nível de retrabalho vocês vão acabar batendo, galera,  
**Eduardo Maçan:** E eu vou dizer,  
**Ronaldo Dias:** Porque  
**Eduardo Maçan:** eu eu comentei que o Ricardo Forcano mencionou algum um ponto de vista dele em outro fórum, né? E isso ficou na minha cabeça depois dele ter falado que assim que o o I Factory deveria priorizar velocidade e independência como se fosse uma startup. Então aí eu fiquei, putz, então nesse caso eu eu pensaria com a cabeça de quem não tem que se amarrar nem ao cor, né? E por isso que eu levantei entre, sei lá, às 9:30 da manhã e agora essa possibilidade que eu nem pensei muito, eu só joguei aqui pra pra gente.  
**Lucas Roberto De Souza Silva:** Amen.  
**Guilherme Dekker:** Eu tô tô pensando, por exemplo, vamos pegar um ponto, roubares, né? Vamos focar nesse ponto hoje. Eh, se a gente rouba, porque o pessoal tava mostrando pra gente na Tuilho como é que é as carterizações e tal, hoje se eu vou lá na Tilho e com a ferramenta low code lá, eu roubo lead por lá, eu não sei se é possível, mas pelo que eu entendi é possível. Eu não, eu entendo que eu não tô nem me acoplando ao core e tipo eu só tô usando uma ferramenta low code, um atalho para roubar leads assim.  
   
 

### 00:09:43

   
**Guilherme Dekker:** Eh, tipo, eu tô pensando se se em vez de não sei se é nem core ou arquitetura nova, tipo, será que eh, por exemplo, na tu ou em pricing, se, por exemplo, no ponto dois de integração da oferta, se eu bato direto na page pricing, eu não não tô nem acoplado ao core e nem dependendo da arquitetura nova. Então, tipo, tô pensando se não tem outros caminhos intermediários, sabe? M.  
**Renan Santos:** É, acho que depende do roubo que você quer fazer aí, né? Se você quer roubar da PI mesmo, é o que Aurélio falou, você vai tirar da PI, você não vai deixar que ele siga na esteira sozinho, por exemplo, ele vai ser obrigado a tratar com a IA. Aí é uma coisa, você tem que tirar da PI e devolver para PI em algum momento, porque a não vai resolver toda a esteira. Se for só na comunicação, funciona independente da esteira, você consegue só, só que não 100%, tá? Aí depende do que você quer fazer. Se for só para explorar a informação e se for só a comunicação mesmo e usar essa comunicação pro consultor depois usar e dar sequência, acho que funciona bem. Agora, se você quer testar oferta, você quer testar, você quer subir um documento, você quer fazer alguma coisa, aí vai, aí você já tá associado com a esteira de novo, porque na esteira antiga é uma coisa, na esteira nova é outra.  
   
 

### 00:10:49

   
**Renan Santos:** Então depende muito da até onde você vai e o que que é esse roubo. Só a comunicação funciona. Essa comunicação antes como filtro, né, pro consultor, isso funciona bem e independe da esteira, tá? Você não não precisaria se integrar a uma PI. A talvez a parte de oferta, mas daí eu entendo que é pricing, só que tem detalhes, tá? Não é direto em pricing, porque pode ter regras da BU no meio ali. Você tem que passar pela BU,  
**Guilherme Dekker:** Eh Yeah.  
**Renan Santos:** tá? Não dá para ir direto  
**Aurelio Saraiva:** É, e você tem que e tem que replicar essa informação para esteira del novamente,  
**Renan Santos:** em  
**Aurelio Saraiva:** sabe? Para continuar, ou seja, em qualquer situação, a pessoa tem que continuar na esteira,  
**Renan Santos:** isso. Se o cliente for simular ofertas,  
**Aurelio Saraiva:** né?  
**Renan Santos:** você vai ter que salvar essa oferta em alguma das duas esteas. Então tem esse problema também. M.  
**Guilherme Dekker:** Só, só pegando esse entendi. Eh, e aí, por exemplo, para roubar leads, uma outra alternativa, vamos supor que vocês entregam lá o no começo da nova arquitetura pro cliente ouro, vocês entregam em um mês, assim, tipo, um mês parece muito pouco ou muito.  
   
 

### 00:11:42

   
**Guilherme Dekker:** Eu tô pensando se dá para esperar a arquitetura nova. Que que vocês acham?  
**Ronaldo Dias:** que acho que principalmente essa parte que a gente tá falando de carterização não é tanto o foco inicial porque a gente tá olhando pro alto serviço, né?  
**Guilherme Dekker:** Uhum.  
**Ronaldo Dias:** Então esse é um ponto que ficaria um pouco mais paraa frente  
**Aurelio Saraiva:** Não, mas eu mas eu acho que assim assim,  
**Ronaldo Dias:** até.  
**Aurelio Saraiva:** se fosse para esperar, tá? Mesmo que não tenha carterização, tá? Eh, mesmo que não tenha carterização, eh, eles conseguiriam trabalhar em soluções que não precisam de carterização, sabe? Eu não preciso roubar o leader. Aqui nesse caso,  
**Lucas Roberto De Souza Silva:** Eu  
**Aurelio Saraiva:** eu posso trabalhar em soluções onde eu tenho agentes especializados para resolver o eh os problemas do cliente ao longo da esteira. Eh, por conta própria. Eu não eu não tô nem mandando, eu tô eu tô oferecendo o agente para resolver o problema dele antes de eu descartar o lead, sabe? Como a gente tava falando, por exemplo, na na no col anterior, eu vou descartar o lead de qualquer jeito em algum momento porque eu não vou atender ele, sabe?  
   
 

### 00:12:38

   
**Aurelio Saraiva:** Então eu coloco um agente para resolver o problema dele. Em alguns casos poderia trabalhar em abordagem um pouquinho diferente, né?  
**Lucas Roberto De Souza Silva:** é uma abordagem interessante, mas eu tinha levantado a mão pensando a questão oposta, que na minha visão até o momento é que o cliente precisa sair da carterização do consultor, porque a ideia é que a gente faça venda ponta a ponta. Então, se fica na mão a comunicação na IA e o consultor cai pra carteira do consultor, ele não vai ter conflito, né? construtor não não vai poder fazer uma ação.  
**Aurelio Saraiva:** é que não vai ter carteira, por exemplo, as primeiras entregas de da nova esteira não tem carteirização. É esse que é o ponto, sabe? Eu consigo botar uma IA ali e trabalhar com o lead de ponto a ponta, porque não vai ter uma noem em nenhum momento interagindo com ele,  
**Ronaldo Dias:** อ  
**Aurelio Saraiva:** sabe? É isso que eu tô diendo.  
**Lucas Roberto De Souza Silva:** Entendi.  
**Aurelio Saraiva:** Eh,  
**Lucas Roberto De Souza Silva:** Ah,  
**Aurelio Saraiva:** daria para trabalhar.  
**Lucas Roberto De Souza Silva:** entendi.  
**Aurelio Saraiva:** Claro, eh, a partir do momento que a gente colocar o humano na na jogada,  
   
 

### 00:13:29

   
**Lucas Roberto De Souza Silva:** Entendi.  
**Aurelio Saraiva:** a gente precisa incrementar o recurso agora para para beleza. Agora é o I que vai atender e agora é o humano que vai atender. Tem que evoluir de qualquer jeito,  
**Renan Santos:** Bom,  
**Aurelio Saraiva:** né?  
**Renan Santos:** é isso.  
**Lucas Roberto De Souza Silva:** Угу.  
**Renan Santos:** Inclusive na esteira antiga a gente já resolveu, tá? a gente tinha puxada que era o surprise. O que a gente faz é quando o lead, a gente quer direcionar ele para para não cair para um consultor, a gente tirava ele dessa desse surprise.  
**Ronaldo Dias:** M.  
**Renan Santos:** Então ele não nunca cairia para um consultor, a não ser que o lead mandasse mensagem. Aí a gente trava no fluxo de empurrado. Led manda mensagem, a gente empurra pro consultor. Esse problema a gente resolveria paraa IA, para IA poder comunicar antes. Então ao invés de enviar pro consultor, eu enviaria primeiro paraa IA, IA falaria e depois eu jogaria pro consultor. A gente tava com essa premissa, tá? que a gente não conseguiu entregar aqui em convencimento. Eu ia comentar que a gente já tem um problema de comunicação hoje, tá, Aurélio?  
   
 

### 00:14:20

   
**Renan Santos:** Que a gente não discutiu ainda, que é o lead que cai na na esteira nova, se esse lead mandar mensagem no WhatsApp,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** não adianta ele cair pro consultor, porque o consultor não tem como atender esse lead. Eh, ele, a gente teria que jogar esse, essa conversa para um limbo nas mensagens lá, tá? Aí talvez entra uma oportunidade para vocês usarem para testar. leaders que passarem pela esteira nova e mandarem mensagem, a gente não trata, a gente não tem como responder eles com o consultor hoje, porque o consultor não tem onde acessar os dados, porque a gente não vai ter ainda, a gente até discutiu isso sobre ter talvez um no backoffice só um visualização,  
**Ronaldo Dias:** M.  
**Renan Santos:** só que é uma ficha mais, eu tenho que manter a visualização, eu tenho que ter uma busca pro consultor poder buscar, eu tenho que marcar esse lead, proutor saber que esse lead é novo esteira ou não é novo esteiro. Então é um trabalho que talvez a gente pulado a primeira entrega agora, que é essa que você comentou de talvez um mês ali, um pouquinho mais. Eh, pode ser que vocês consigam abordar esses clientes, tá? Quá seja uma opção assim, só que o volume deve ser baixo daí, não sei, é um é um range baixo já que a gente vaiar passar para nova esteira na primeira entrega desse range seriam pessoas que entrariam em contato via WhatsApp.  
   
 

### 00:15:22

   
**Renan Santos:** E acho que a gente não pretende estimular, tá, esses clientes a a mandar mensagens pra gente,  
**Ronaldo Dias:** M.  
**Renan Santos:** igual a gente faz hoje com a outro serviço, a gente manda mensagens no WhatsApp recorrentes, né? Nesse cenário, entendo que talvez a gente não queira estimular  
**Guilherme Dekker:** Ronaldo, você quer falar do ponto do René?  
**Ronaldo Dias:** Eu ia entrar no ponto Renan, mas eu não sei se a gente precisa depender de uma chamada ativa do do usuário para para ir a interagir, né? O a não precisa ser necessariamente passiva, né? Então, nesse  
**Renan Santos:** Mas é que aí a gente sai, a gente sai um pouco do foco do outro serviço,  
**Ronaldo Dias:** caso,  
**Renan Santos:** né? Eu quero que o LD faça sozinho o que ele tem que fazer. Se eu mandar mensagem para ele, eu tô incentivando ele a saída do serviço e tentar resolver comigo no  
**Ronaldo Dias:** é, mas dá para ter um uma régua,  
**Renan Santos:** WhatsApp.  
**Ronaldo Dias:** né? Sei lá, o usuário abandonou. Eh,  
**Renan Santos:** Isso aí sim. Aí sim. Exato. Perfeito.  
**Ronaldo Dias:** aí você de forma ativa você aciona ele,  
**Renan Santos:** Aí são,  
**Ronaldo Dias:** que eu acho que é o mais comum, né, para até no na esteira padrão.  
   
 

### 00:16:15

   
**Renan Santos:** eh,  
**Ronaldo Dias:** Eu não sei qual que é a estratégia que vocês estavam prevendo ali,  
**Renan Santos:** mas para te  
**Ronaldo Dias:** mas imagino que faz até sentido até por uma questão de economia você segurar um pouco o disparo da mensagem  
**Renan Santos:** dar,  
**Ronaldo Dias:** para ver se o usuário não se resolve sozinho, que o WhatsApp, o envio da mensagem do WhatsApp tem um custo pra gente, né?  
**Renan Santos:** mas até para te dar um exemplo, aos serviço, hoje hoje a gente manda mensagens, a gente só reduzir um pouco as mensagens, mas a gente manda. E se o cliente responder, ele vai para um consultor. Eh, eles estavam tentando direcionar essas mensagens de forma que não é tipo, ah, responda aqui que eu resolvo para você. Era tipo, vá para outro serviço. Ah, se você tiver dúvida, clica aqui nesse link. Esse aqui é o botão que vai pro site. Então eles estavam começando a incentivar o caminho de voltar para outro serviço. Só que se o cliente abandona na esteira antiga, a gente faz campanha de WBEC. Eu falo para ele: "Pô, você abandonou o carrinho aqui há dois dias, volta aqui e resolve." ainda direcionando para outro serviço. Se esse cliente responder em algum momento, eu consigo direcionar ele para consultor, eu consigo fazer empurrada, né?  
   
 

### 00:17:11

   
**Renan Santos:** Na nova esteira eu não vou conseguir. Eu posso ter toda essa dinâmica de comunicação eh fomentando outro serviço, mas se ele responder, eu não consigo direcionar pro consultor porque o consultor não consegue atender. Acho que seria só esse o ponto, tá? Mas o automático dá para ter assim, campanha automática e tal, faz sentido.  
**Aurelio Saraiva:** É, mas aí eu tenho agente, né? Eu posso botar o agente para responder, né? Esse que é o ponto. Não preciso de mano, mas o agente o agente poderia poderia  
**Ronaldo Dias:** de  
**Renan Santos:** Isso poderia ser um agente,  
**Aurelio Saraiva:** resolver.  
**Renan Santos:** um um teste iniciário.  
**Ronaldo Dias:** é acho que esse ponto, na verdade, seria até melhor porque, sei lá, dá dá para colocar um número novo, por exemplo, e não teria ninguém nem para atender. cairia pro gente nesse caso. Só perderia a opção do transbordo. Se a gente quisesse fazer alguma coisa assim, fica um pouco mais complexo,  
**Guilherme Dekker:** Eh,  
**Ronaldo Dias:** né?  
**Guilherme Dekker:** tô tô achando duas coisas assim. Então, uma, eu acho que quando vocês tiverem lá nova arquitetura rodando para 1% de clientes, talvez a gente é o fall de vocês.  
   
 

### 00:18:00

   
**Guilherme Dekker:** Eu acho que isso isso é um caminho, porque vocês não precisam mandar pro transbordo, vocês transbordam pra gente. Então, tipo, isso é legal, mas eu acho que o nosso timing, até pela como a complexidade do que a gente tá fazendo aqui é menor, eu acho que a gente vai ficar pronto antes de vocês.  
**Aurelio Saraiva:** M.  
**Guilherme Dekker:** E não faz sentido esperar essa arquitetura nova. Tipo, eu sei que é ruim plugar na nas coisas antigas, mas eu acho que, sabe, vamos fazer dois, duas, três conexões com as coisas antigas, depois a gente mata elas, é trabalho, é ruim. E aí, tipo, eu eu só sei se precisa ser no core ou se, tipo, se tem algum jeito melhor de bugar, sabe?  
**Ronaldo Dias:** Acho que aqui ia vir até uma sugestão que eu pensei meio que no meio do caminho, talvez o que o Massant comentou, né? Por exemplo, quanto mais vocês conseguirem usar, por exemplo, de plataforma, de lap, documents e coisas do tipo, isso já vai est representado na estrutura nova. Então, assim, o que vocês mexerem ali, eh, valeria já para nova. Tem coisas que não v não tem nessa estratégia não tem almoço grátis, não teria o que fazer, né? Então é a parte da proposta, se vocês precisarem recalcular uma proposta, não sei o case no detalhe ali, isso já não teria como fazer diretamente, porque seriam estratégias diferentes da antigna nova,  
   
 

### 00:19:14

   
**Aurelio Saraiva:** É mais mais ou menos,  
**Ronaldo Dias:** né?  
**Aurelio Saraiva:** tá? Assim, se se a gente tá falando de plugar na esteira nova, esteira antiga, tá? É em todas as situações tem que passar pela estrutura dos componentes antigos, tá? Eu não consigo ir diretamente lá na lap fazer uma modificação, isso vai refletir no cor, sabe? Pelo contrário, eu vou pelo contrário,  
**Ronaldo Dias:** Se é o é o cor não  
**Aurelio Saraiva:** vou gerar uma inconsistência, né? Eu não consigo ir lá em document e fazer um upload de documento e ele vai refletir no MD automaticamente,  
**Ronaldo Dias:** l  
**Aurelio Saraiva:** aparecer lá.  
**Ronaldo Dias:** documento que faz,  
**Aurelio Saraiva:** Não vai. Por quê?  
**Ronaldo Dias:** hein?  
**Aurelio Saraiva:** Porque passa.  
**Ronaldo Dias:** Documento faz documento.  
**Aurelio Saraiva:** Hã,  
**Ronaldo Dias:** Alguns fazem a LAAP não.  
**Aurelio Saraiva:** é, tal, talvez documento ali assim, tá?  
**Ronaldo Dias:** A LAAP não.  
**Aurelio Saraiva:** Mas assim, mas mas assim,  
**Ronaldo Dias:** Documento  
**Aurelio Saraiva:** na maioria dos componentes não é assim, sabe? Ou seja, vai ter vai ter integração,  
**Ronaldo Dias:** sim.  
   
 

### 00:19:51

   
**Aurelio Saraiva:** então não é tão tão transparente assim para ter de qualquer jeito, qualquer em qualquer situação vai ter que reescrever, tá? Eh, mas assim, eu não eu não vejo o problema, tá, moleque? Eh, assim, começar talvez na na estrutura do acoplado ali assim, né, na estrutura, eu acho que só tem que tá muito bem alinhado com todo mundo em termos de comunicação. Cara, olha só, a hora que lançar a nova a nova esteira de autocket ali com o perfil ouro, né, gente, o que a gente tá fazendo, a gente vai ter que refazer, sabe? É 100%, cara. Não é 100%, porque eu tive todo o aprendizado, tem todos os pront, tem todo o fluxo. Cara, isso aí é reaproveitado, eu vou ter que refazer as integrações e tá e tá tudo bem, né? Eu acho que a gente só precisa garantir que essas coisas estejam estejam bem alinhadas, né, pra gente não criar uma sensação, né,  
**Ronaldo Dias:** M.  
**Aurelio Saraiva:** de que negócio tá avançando, avançando e aí chega uma surpresa final do ano, precisamos desconectar aqui e agora não posso mais plugar, ter que refazer tudo.  
   
 

### 00:20:48

   
**Aurelio Saraiva:** Ah, mas vocês não avisaram a gente que agora vou ter que refazer tudo, né? Então, ou eh a gente não conseguia que o programa de modernização desligar porque tem uma uma solução nova plugada, tá? Eu acho que a gente só precisa garantir que as comunicações estejam bem alinhadas nesse nesse ponto aqui, né? E aí a gente vai conversando sempre no dia a dia aí,  
**Henrique Hideki:** M.  
**Aurelio Saraiva:** né, para sobre status das coisas,  
**Ronaldo Dias:** Ah.  
**Guilherme Dekker:** Concordo 100%.  
**Aurelio Saraiva:** né?  
**Guilherme Dekker:** que eu anotei aqui para para pizar como a gente sempre deixa isso bem claro e bem eh bem marcado. Eh, eu acho que uma boa uma coisa boa dessa estratégia que a gente fez,  
**Ronaldo Dias:** M.  
**Guilherme Dekker:** que a gente agora tá tratando com topo de funil e ele é menos sobre integrações e ele é mais sobre o desafio de você conseguir fazer uma conversar, sabe? Então, tipo, para esse case micro inicial que a gente tá fazendo, sabe? Acho que vão ser duas, três integrações no máximo assim. Então, ou seja, tipo, se vocês conseguirem avançar rápido com a arquitetura, pode ser que a gente consiga migrar no meio do caminho e sucesso, sabe?  
   
 

### 00:21:45

   
**Guilherme Dekker:** E aí fica, tipo, não vai ser tanto retrabalho lá no final das contas.  
**Renan Santos:** Eu ia comentar só sobre esse ponto, né? Acho que realmente vai perder de qualquer forma que você for integrar, mas talvez dá para dá para reduzir um pouco o impacto. Não sei, Aurélio, se no futuro eh imagino que a IA não vai se conectar direto com plataforma, ela vai ter que ter uma PI intermediária ali que a IA vai bater nessa API, essa API vai direcionar, né, algo nessa linha.  
**Aurelio Saraiva:** Isso é aquele serviço que a gente criou o autoact long ali que vai ser criado.  
**Renan Santos:** Auto L boa.  
**Eduardo Maçan:** Яшка.  
**Renan Santos:** Porque porque a gente já tem auto refi,  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** por exemplo, que hoje já é um gator externo que a gente tem em autoep. Então, toda a conexão externa não acontece, mas deveria, tá? Deveria passar pro Autoct, Auto Refin API, tô até confundi o nome, autofim API, e ele atualiza core. Então ele já tem vários end points que atualizam coisas no core, que buscam coisas no core, você não precisa integrar com o core diretamente. Talvez seja uma um caminho, tá? Vocês na antiga usarem sempre o autorfin porque depois é mais prático eh migrar do autorfinans depois, porque seria o mesmo mesmo formato projeto e tal.  
   
 

### 00:22:50

   
**Renan Santos:** simplifica, só que vai mudar integração. ao invés de SP point bater no core, ele bateria em algum outro plataforma para poder fazer uma medição aqui, alguma coisa do tipo.  
**Lucas Roberto De Souza Silva:** Boa. Como provavelmente vai ser eu que vou estar fazendo essas integrações agora, como que eu consigo esse conhecimento? Por exemplo, eu quero fazer um uma integração com o cálculo simulador de proposta. Como que eu sei se eu vou usar direto do core ou se já tem alguma coisa nova dessa? Tem alguma documentação ou posso dar um ping lá no slack? Que que vocês acham melhor para para ter essa sinergia?  
**Renan Santos:** Cara, tem documentações, mas não nada que só com a documentação você vai resolver o que você quer resolver, tá? Você vai precisar de alguém, vai precisar de alguém que tenha contexto histórico ali, algum escorpo, tá? Aí, não sei a questão de integração do time, tá? A gente tem um canal do time de AutoT,  
**Lucas Roberto De Souza Silva:** H  
**Renan Santos:** que são os 10 que estavam em AutoCT e vão continuar ali. A gente vai ter um time dedicado ali que eles podem ajudar. Eh, eles vão est olhando para esteira antiga ainda, tá?  
   
 

### 00:23:51

   
**Renan Santos:** Eh, e aí não sei a questão de formação de time, né? Acho que é mais maçã e Decker, né? Se vai, se a gente tem intenção de levar alguém desses times para lá, porque daí essa pessoa, se tiver uma pessoa de que sabe auto que vai migrar para esse time dei, essa pessoa teria esse conhecimento, poderia distribuir ali, tá? SN  
**Eduardo Maçan:** Eh, a gente tava conversando sobre isso, tá? Eh, a gente tem já pessoas que tão ali, quer dizer, a gente não tem as pessoas em si, mas a gente tem uma reserva ali de X counts que a gente vai ceder para e esses redcounts estão em autos e estão em home. Então, a gente tem a possibilidade sim de já fazer isso. E até o Decker e o Thiago já estavam e ontem eu conversei com Thiago a respeito, já tô olhando nisso, tá?  
**Guilherme Dekker:** Legal.  
**Eduardo Maçan:** Yeah.  
**Guilherme Dekker:** É, a gente chegou à conclusão,  
**Lucas Roberto De Souza Silva:** No.  
**Guilherme Dekker:** tava conversando com o RID, a gente chegou à conclusão ontem que a gente precisava de uma pessoa meio híbrida entre auto e aqui. Legal. Aí estruturalmente a gente discute onde que fica assim, mas mas tem que ter alguém fazendo essa ponte assim e que vai te ajudar, Lucas, e que pode meter a mão na massa junto com a gente também.  
   
 

### 00:24:55

   
**Renan Santos:** É, a gente já tem pessoa, assim,  
**Lucas Roberto De Souza Silva:** Maravilha.  
**Renan Santos:** a maior parte do time que tá ali já tem algum contexto histórico, tá, de como os APS funcionam, principalmente na parte de oferta e tal. Acho que vai depender muito de cada cenário, porque a gente era um pouquinho dividido em início de esteira, final de esteira, sabe? Então, acho que o pessoal mais de início de esteira seja o ideal aqui, porque está falando de primeira conversa inicial, ofertas e tudo mais, tá? que era basicamente a galera que tava ali em convencimento e e o plus desse pessoal é que eles também mexeram com IAT, já tem algum conhecimento do L Flow e tudo mais. Então, mas é como você falou, a gente não tem um nome específico de algumas pessoas, mas se precisar de indicação, daí eu consigo ajudar. M.  
**Eduardo Maçan:** É,  
**Guilherme Dekker:** Yeah.  
**Eduardo Maçan:** a gente era uma das minhas tarefas para hoje começar a falar sobre isso, né?  
**Renan Santos:** Boa.  
**Guilherme Dekker:** É super legal que a gente avançou no ponto. Eu tô com uma outra preocupação e talvez seja uma coisa que não faz sentido ter preocupação. A gente tava brincando em stage ontem, o Lucas fez um botezinho que bate no core em staging e simula preços.  
   
 

### 00:25:54

   
**Guilherme Dekker:** E aí, que que a gente tava falando? A gente tava falando de fazer isso várias vezes para conseguir enquadrar a proposta do cliente. Então, tipo, eu me imaginei fazendo 10 chamadas no core rápidas. Eu tava pensando se eu não ia quebrar o core fazendo isso, sabe? Eh,  
**Aurelio Saraiva:** Só hora de colocar em profissão para ele descobrir.  
**Guilherme Dekker:** a gente precisa ter, tá? De carga. Coloca em produção e ver se quebra.  
**Renan Santos:** com  
**Lucas Roberto De Souza Silva:** Já vou falar que vou falar que 10 chamad pouco,  
**Renan Santos:** 10.  
**Lucas Roberto De Souza Silva:** porque para cada número de parcela é uma chamada, né? pode fazer  
**Renan Santos:** Mas que eu falar, se for 10 chamada, o core não deveria cair, tá? Se ele cair com 10 chamada a mais, tem um problema maior ali, mas vai depender do volume, tá?  
**Henrique Hideki:** É,  
**Renan Santos:** E ele é crítico,  
**Henrique Hideki:** eu até vi que na MDO lá faz umas 10,  
**Renan Santos:** tá?  
**Henrique Hideki:** oito chamadas, né, para cada simulação lá também.  
**Renan Santos:** É, stage é menos problemático.  
**Henrique Hideki:** Угуm.  
   
 

### 00:26:39

   
**Renan Santos:** Se for fazer isso em produção, aí tem que ter um cuidado, tá? Porque ele é bem crítico, cai o core, cai a estera toda de alto, ele é totalmente dependente,  
**Aurelio Saraiva:** É,  
**Renan Santos:** né?  
**Aurelio Saraiva:** mas mas de qualquer jeito eu entendo que a gente deve fazer uma pifocação aqui de um percentual bem baixo de lead,  
**Henrique Hideki:** Eu  
**Aurelio Saraiva:** né? Então, eh, um percentual baixo aí assim não deveria afetar o a infraestrutura inteira. Mas assim, vale o cuidado, né?  
**Henrique Hideki:** acho que tem esse ponto também e que seria até interessante esse ponto aí do língua que vocês citaram, só que de fato além de ser uma amostragem menor, ainda tem amostragem menor que a gente quer pegar inicialmente que é da tripla isenção, né? Da tem alguns critérios ainda para que o agente consiga atuar nesse começo, né? E aí o fato de ter que estar integrado ao core para voltar é porque vai ter que ter transbordo também em algum momento. Eh, então vai ter situações que vai ter que transbordar transbordar paraente humano. Aí não vai ter jeito, né? A gente vai ter que usar o core.  
   
 

### 00:27:40

   
**Henrique Hideki:** Aí eu acho que é um preço que a gente pode pagar agora. Eu acho que não vai ser complicado de mudar depois mesmo quando a gente for eh ter a nova arquitetura. Mas eu acho que seria legal, não sei se vocês já têm algum desenho, alguma ideia de quais end points vocês vão começar na nova arquitetura, eh, se, por exemplo, a calculadora vocês já vão colocar lá, por exemplo. Aí seria legal a gente saber também pra gente se preparar, tipo, de talvez já deixar um pouco mais adaptado, adaptável, né, pro futuro. Isso que a calculadora, eu tô entendendo que é uma coisa que vai gerar muitas operações, muitas chamadas ali pro core de início, né? Eu acho que mais vai ter chamadas, né, provavelmente. Eh, e se ela não aguentar, é uma coisa crítica.  
**Aurelio Saraiva:** Uhum.  
**Henrique Hideki:** Então, não sei se vocês pretendem focar em pontos assim no começo, assim também.  
**Aurelio Saraiva:** É,  
**Henrique Hideki:** Ja.  
**Aurelio Saraiva:** é que aí, por exemplo, nessa chamada a gente, talvez a gente tem que envolver o time de price, tá? Porque a gente tem que mudar a abordagem, né? porque o que a gente usa talvez no cor não seja o mais ideal, tá?  
   
 

### 00:28:42

   
**Aurelio Saraiva:** Eh, esse mesmo processo a gente passou por consignado, então foi criado estruturas de cálculos, né, que façam faz esse tudo que vocês estão falando aí de várias chamadas, né, e automaticamente dentro do próprio price ele retorna já o valor já pronto para com o que você imagina, né,  
**Henrique Hideki:** M.  
**Aurelio Saraiva:** para justamente para evitar esse fluxo vai e volta de tentativas e erros aí, né? Então assim, eh, vai precisar explorar e talvez não seja a mesma coisa que que é usado hoje no Corner. A gente também não sabe na nova esteira, tá? A gente vai ter que dar uma uma explorada com  
**Henrique Hideki:** Tá,  
**Aurelio Saraiva:** Price  
**Henrique Hideki:** mas o que você diz é que a chamada que hoje o Core faz daria pra gente fazer de outra forma bater direto em quest, por exemplo.  
**Aurelio Saraiva:** assim.  
**Henrique Hideki:** Eu fiquei em dúvida só porque a gente tava tentando explorar ali como que o core faz a chamada e eu aparentemente não tem tantas regras diferentes, né? Eh, da BU mesmo assim, mas eh tinha dúvida.  
**Renan Santos:** é que são tem tem end points diferentes em pricing, né? O end point que o core usa em pricing talvez já não seja o ideal.  
   
 

### 00:29:40

   
**Henrique Hideki:** Uhum.  
**Renan Santos:** Tem end points melhores que benefícios usou lá,  
**Henrique Hideki:** Uhum.  
**Renan Santos:** sabe? Então e e as informações que a gente passa, talvez que o core passa pra frente já não são necessárias. Price já consegue obter de outra forma em outro point. Então é mais esses legados assim que tem que entender ali. Hoje você precisa passar pelo core por definições do core lá porque depois ele vai gravar esse dado, talvez uma base dele e tudo mais. Eh, novo que Arel falou, pode ser que se consiga, bater direto em Price, que Price já consiga entender que você tá simulando tal usuário e ele já grava isso em plataforma. Você não precisa passar por uma PI, PU, por exemplo. Então, acho que é isso que pode mudar. Só que a gente não tem, a gente sabe que vai ter, tá? Oferta, com certeza vai ter calculadora e tudo mais. Eh, a gente não sabe como ainda isso vai existir na nova, mas a gente não sabe exatamente qual a integração.  
**Aurelio Saraiva:** O o acho que a gente tá quase acabando o tempo aqui,  
**Henrique Hideki:** M.  
**Aurelio Saraiva:** mas vou deixar um probleminha para vocês resolverem aqui, tá? Que é vocês precisam ver uma forma de conseguir fazer autenticação na IA, tá?  
   
 

### 00:30:49

   
**Aurelio Saraiva:** Assim, como é que vocês vão autenticar a pessoa, que a pessoa é a pessoa e validar que ela em si, tá? Porque em algum momento a IA ela vai precisar escrever em coisas de componente de plataforma ou qualquer outro componente mesmo em seit cura antiga. Você vai precisar fornecer informações para ela, pro usuário final eh dar alguma informação e vocês precisam ter certeza. E o outro é em algum momento vocês vão ter a assinatura do contrato.  
**Lucas Roberto De Souza Silva:** M.  
**Aurelio Saraiva:** A partir do momento da assinatura do contrato, eu vou, eu tô apresentando o contrato com todos os dados do que eu tenho internamente aberto para pessoa. Então só deixa esse desafio aí para vocês pensarem aí como é que vocês vão lidar com segurança da informação aí no nos agentes, né?  
**Lucas Roberto De Souza Silva:** Beleza.  
**Aurelio Saraiva:** E a autenticação é requisito para paraa nova arquitetura de Autoec, tá? para acessar dados e escrever qualquer coisa só  
**Renan Santos:** Inclusive uma dúvida aí, tá? Antes até do Decker falar, tipo, como é que comercial faz isso hoje?  
**Guilherme Dekker:** Era minha era a minha dúvida,  
**Renan Santos:** Hoje eles não temicam, né? A pessoa é ainda não,  
**Guilherme Dekker:** mas eu entendo que na nova arquitetura vocês não estão trabalhando com consultor, então por isso que vocês não estão preocupando.  
   
 

### 00:31:56

   
**Renan Santos:** mas acho que é um problema que uma hora vai ter consultor. Mas hoje, cara, se o cara manda mensagem, inclusive hoje o pior, tá? Porque hoje pela comunicação da empurrada, a pessoa vem da Twil só com telefone.  
**Lucas Roberto De Souza Silva:** Yeah.  
**Renan Santos:** Aí eles a partir do telefone eles buscam o CPF de alguém que tem aquele telefone associado e deduz que aquele lá é o cliente. Mas acho que não tem confirmação assim,  
**Aurelio Saraiva:** E isso.  
**Renan Santos:** tipo,  
**Aurelio Saraiva:** Então vai ter o mesmo problema na na estrutura nova de ATEC,  
**Renan Santos:** fala  
**Aurelio Saraiva:** vai ter o mesmo problema, tá? Assim, eh dentro do portal de operações tá autenticado,  
**Renan Santos:** exato. Так.  
**Aurelio Saraiva:** a gente sabe que é o consultor, o consultor tem permissão para fazer as escritas. Agora, se o consultor validou que a pessoa no telefone é ela mesmo ou não, a gente não tem processo nesse caso ainda, tá? Eh, estruturado para validar esse esses pontos aí.  
**Guilherme Dekker:** Hoje o considor ele ajuda,  
**Aurelio Saraiva:** Mas eu acho que aá acaba representando um ponto maior porque pode ser automatizado,  
**Guilherme Dekker:** tá?  
   
 

### 00:32:46

   
**Aurelio Saraiva:** né? Uma ligação telefônica para consultar dados, não,  
**Guilherme Dekker:** É,  
**Aurelio Saraiva:** né?  
**Lucas Roberto De Souza Silva:** Tu vai na academia?  
**Guilherme Dekker:** mas só para falar que hoje o consultor ajuda o cliente a fraldar, tá? Tipo, ele, ah, o cliente falou que ganha 5.000, mas, ó, se você falar que me ganha sete, eu eu consigo te liberar mais. Então, o consultor ele, enfim,  
**Aurelio Saraiva:** Sim, tem autonomia para fazer o que ele quiser ali.  
**Guilherme Dekker:** Gente, acho que era que era isso. Muito muito feliz com o nosso papo. Acho que a gente evoluiu. Então, a gente vai trabalhar na arquitetura antiga, a gente vai eh deixar isso muito claro, que vai ter um esforço de migração em algum momento e a gente pode ser um belo fallback para vocês na arquitetura nova se nossos agentes esverem funcionando bem. Foi isso que eu tirei do meu copo.  
**Henrique Hideki:** Aí só um ponto eh que a gente até tinha considerado de trazer, mas a fundo, né? Eh que seria o ponto de como a gente vai configurar realmente para cair pro nosso agente alguns leads, sabe? Aí não sei se você tem bom contexto disso aí, Renan aí pra gente poder trocar uma ideia depois.  
   
 

### 00:33:55

   
**Renan Santos:** É, a gente tem uma flag que direciona o lead para serviço, por exemplo. Dá para adaptar no mesmo cenário ali. Depende muito do que que vocês querem de formação, porque vocês comentaram tipo, ah, eu preciso que o cliente tenha isenção de várias coisas. Essa isenção,  
**Henrique Hideki:** M.  
**Renan Santos:** ela roda em paralelo ao a várias outras coisas. Então vocês vão ter que esperar tudo isso rodar para daí, putz, agora o lit rodou tudo isso, vou segmentar para poder jogar para tem um perigo, não tem o risco ali de da pessoa entrar em contato antes disso acontecer, aí você perde esse lead. Então tem algumas segmentações que tem que fazer, mas a gente já faz com certa frequência esse tipo de coisa, o pessoal tem contexto lá, tá?  
**Henrique Hideki:** Não. Ja.  
**Guilherme Dekker:** Acho que é isso então, gente. Valeu, pessoal. Oi.  
**Renan Santos:** E aí já tem outra na sequência aqui, cara.  
**Guilherme Dekker:** É,  
**Renan Santos:** Infelizmente.  
**Guilherme Dekker:** não vai dar para eh bater muito papo. Você tá na arquitetura agora, né? Então, cara, eu tava falando exatamente isso com Ridec ontem.  
**Renan Santos:** Sim.  
**Guilherme Dekker:** A gente precisa de uma pessoa de autoec.  
   
 

### 00:35:01

   
**Guilherme Dekker:** Eu já suspeitava e eu achei bom até trazer dev fora porque bem com cabeça fresca assim, sabe? Mas eu acho que a gente vai precisar de uma pessoa. Você tem algum nome que você recomenda, cara?  
**Renan Santos:** uma uma pessoa só,  
**Guilherme Dekker:** Uma pessoa só, eu  
**Renan Santos:** cara. Ó,  
**Guilherme Dekker:** acho.  
**Renan Santos:** eu tenho tenho três pessoas para recomendar, que são as pessoas que estavam em convencimento. Aí são pessoas diferentes, cenárias diferentes ali, tá? Eh,  
**Guilherme Dekker:** Tá.  
**Renan Santos:** tem a Isabela, Isabela Saques,  
**Guilherme Dekker:** Uhum.  
**Renan Santos:** ela era, ela é fusc front end, atuando no back end,  
**Guilherme Dekker:** Ela  
**Renan Santos:** então ela tem mais com, ela historicamente ela trabalhou mais com front, aqui ela trabalhou mais com back, manda bem os dois, tá? Consegue se virar bem. Ela é plena. E ela é bem boa,  
**Guilherme Dekker:** ela é comportamentalmente bem boa, né? Ela é bem participativa. Eu gosto bastante nesse sentido e tecnicamente,  
**Renan Santos:** cara.  
**Guilherme Dekker:** tipo, vai bem também  
**Renan Santos:** Ela é bem boa tecnicamente também, cara.  
**Guilherme Dekker:** ou  
**Renan Santos:** O ponto dela é que ela vai ter dúvidas técnicas, cara.  
   
 

### 00:35:55

   
**Renan Santos:** Ela é uma pleno fustec, tá mexendo com back há cerca de um ano aí.  
**Guilherme Dekker:** Uhum.  
**Renan Santos:** Então, full assim, ela já entrou como fustec, mas ela tinha pouca experiência com ela aprendeu tudo aqui.  
**Guilherme Dekker:** menos que é mais o que a gente precisa,  
**Renan Santos:** Então,  
**Guilherme Dekker:** mas por outro lado a gente tem o ridec aqui que pode talvez suprir  
**Renan Santos:** exato. Então, Redec consegue sofrir. Aí tem a Sabrina,  
**Guilherme Dekker:** isso,  
**Renan Santos:** cara. Sabrina ela é J, a Sabrina é muito boa, tá, cara? Ela entrega rápido. Ela, ela assim, para mim, eu queria ela no meu time e não consegui, tá? Eh,  
**Guilherme Dekker:** tá?  
**Renan Santos:** mas ela é muito boa e ela backend full backend, assim, tipo, ela ela manja de outras coisas e tal, mas ela é um perfil mais júnio, então numa discussão pode ser que ela demore algum tempo ainda até se adaptar com o time e tudo mais, a Isa é um pouquinho mais tranquila para isso, tá?  
**Guilherme Dekker:** Por que que você queria ela no seu time?  
**Renan Santos:** E o Inter,  
**Guilherme Dekker:** Não, a  
**Renan Santos:** as duas, né?  
**Guilherme Dekker:** Isa.  
   
 

### 00:36:41

   
**Renan Santos:** Se eu pudesse ter as duas no time, os três, na verdade, ficou olha que da minha boca. É que eh o time foi meio pronto, ficou foi meio definido lá, né? tipo, já com alguns nomes que são pessoas boas também. Então, cara, todo mundo na verdade é muito bom assim. Eh, a Sabrina eu coloco muito isso por ser júnior,  
**Guilherme Dekker:** Uhum.  
**Renan Santos:** tá? Ela é júnior, tipo, mas tá bem bem à frente assim, cara, do perfil comum de um júnior aqui, tá? Parecido com o André, o André Ner que chegou a conhecer,  
**Guilherme Dekker:** Tá,  
**Renan Santos:** né? Mais ou menos nessa pegada. E e o Alif daí já é mais recente,  
**Guilherme Dekker:** tá.  
**Renan Santos:** cara. O Alif para mim, tipo, parece se você quiser alguém muito fresco assim mesmo, sabe? Só que ele não vai ter tanto conhecimento de auto da, acho que não vai te ajudar tanto agora,  
**Guilherme Dekker:** Não,  
**Renan Santos:** tá?  
**Guilherme Dekker:** aí é o é o oposto do que eu quero assim, né?  
**Renan Santos:** Isso aí. A a Sabrina, ela tem mais de um ano de casa,  
**Guilherme Dekker:** Quero.  
   
 

### 00:37:23

   
**Renan Santos:** já um ano e meio mais ou menos aí. Então ela tem um pouquinho mais de tempo de experiência do que a Isa. A Isa tem um ano fechado, sei lá, 5 meses a mais, uma coisa assim,  
**Guilherme Dekker:** É, pelo que você tá me contando,  
**Renan Santos:** sabe?  
**Guilherme Dekker:** tipo, beleza que a Sabrina é boa e talvez, tipo, tenha bastante potencial, mas a Isa tá mais pronta,  
**Renan Santos:** É, eu entendo que sim, cara,  
**Guilherme Dekker:** certo?  
**Renan Santos:** para e tal, aí vai muito de interesse lá, cara. Eu acho que a a ISA também gosta bastante de a, então é legal. É que eu falo,  
**Guilherme Dekker:** Tá.  
**Renan Santos:** cara, depende de quantas pessoas você precisar. Se precisar de duas pessoas, p\*\*\*\*, Isa e Sabrina, cara, para Iar.  
**Guilherme Dekker:** P de uma é isa, você acha?  
**Renan Santos:** Se precisar de uma IS. Aí esse alinhamento tem que ser feito com a Bel também.  
**Guilherme Dekker:** E  
**Renan Santos:** Não sei se o Mass consegue resolver, né? Mas e elas estão com a Bel agora,  
**Guilherme Dekker:** Ah,  
**Renan Santos:** então. Mas acho que o Marc falando,  
**Guilherme Dekker:** tá.  
**Renan Santos:** ó, vou levar isso.  
   
 

### 00:38:03

   
**Renan Santos:** Aí não tem muita discussão.  
**Guilherme Dekker:** E tipo, você falou do André, ele tava na na minha lista. Tipo,  
**Renan Santos:** O André foi pro time de cartão de  
**Guilherme Dekker:** cara,  
**Renan Santos:** crédito  
**Guilherme Dekker:** eu acho que eu consigo roubar ele se eu quiser. Mas você botaria acima dessas pessoas ou não?  
**Renan Santos:** para para contexto de Autoex. Sim,  
**Guilherme Dekker:** Mas velocidade e interesse,  
**Renan Santos:** para IA menos.  
**Guilherme Dekker:** você acha que  
**Renan Santos:** Putz, cara, ele acabou de trocar. Ele gostou muito da ideia de ir para cartão de crédito,  
**Guilherme Dekker:** não?  
**Renan Santos:** então acho que seria ruim uma transição nova assim, tipo, ele tá lá uma semana, duas semanas, a não ser que ele você fale com ele, ele fala: "Pô, não tô gostando, só prefiro trocar".  
**Guilherme Dekker:** Tá,  
**Renan Santos:** Aí,  
**Guilherme Dekker:** tá bom.  
**Renan Santos:** ok.  
**Guilherme Dekker:** Acho que eu não vou comprar mais briga não.  
**Renan Santos:** Mas o Mas o André,  
**Guilherme Dekker:** Já tô comprando muita briga.  
**Renan Santos:** sim, cara, contei essa história que o André tem bastante aqui, é tão é muito bom também tecnicamente ali. E o único é só com Iakar, e teve muito pouco contato, pelo menos aqui no nos times, tá?  
   
 

### 00:38:53

   
**Renan Santos:** Mas acho que não é o que você precisa agora necessariamente. Então depende muito do que você vai fazer,  
**Guilherme Dekker:** Quem eram as outras pessoas do seu time?  
**Renan Santos:** tá?  
**Guilherme Dekker:** Você levou todo mundo pra arquitetura?  
**Renan Santos:** Não levei nenhum. Todos ficaram porque o time de arquitetura já veio com os nomes prontos, né, cara? Aí as pessoas que eu trouxe foram pessoas mais senior e que já estavam mexendo com arquetura,  
**Guilherme Dekker:** Ah,  
**Renan Santos:** que tava naquele que tiram.  
**Guilherme Dekker:** sei o Luquinhas, o Vini.  
**Renan Santos:** Luquin o Gustavo. Eh, aí veio o nome de fora que era o Mateus Alcova lá com experiência de fronte. Aí o o André Massafra da Custoria que também tava no Tiger e a Débora, que acho que é a única que não tava no Tiger, mas a Bel indicou para vir ela daí por pela senioridade. Então um time mais sors assim.  
**Guilherme Dekker:** E o Malvato no time  
**Renan Santos:** Ficou com a Abel.  
**Guilherme Dekker:** da  
**Renan Santos:** Ficou com a É, enfim. Aí é  
**Guilherme Dekker:** É,  
**Renan Santos:** decisões  
**Guilherme Dekker:** é que eu acho que o Ridec ia ficar lá e eu acho que eu roubei, não é que eu roubei, né?  
**Renan Santos:** e os três,  
**Guilherme Dekker:** Eu ofereci para ele e aí que estranho,  
**Renan Santos:** cara. Não, já era. Ó, uma var ficaria de qualquer forma.  
**Guilherme Dekker:** mas  
**Renan Santos:** Bom, eu vou pular paraa outra. Mas aí é isso, cara. Eh, acho que a Isa seria muito bom ali se quiser puxar um papo,  
**Guilherme Dekker:** beleza.  
**Renan Santos:** explicar para ela o que que é também, mas eu acho que ela gostaria, tá? Ela é um dos nomes que eu já tinha indicado antes mesmo. Os três ali, Alef, Sabrina e a Isabel.  
**Guilherme Dekker:** Não, eu eu vou vi a maçã, cara.  
   
 

### A transcrição foi encerrada após 00:40:36

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr