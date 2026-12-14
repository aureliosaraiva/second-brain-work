# **ð Observações**  

 jul. 27, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MjdUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?usp=drive_web&tab=t.tzw7vvjc1daq) 

  
  

### **Resumo**

Reunião focada em alinhamento técnico de dados, resolução de deploys e melhorias nos resultados operacionais recentes.  
  
**Definição da estrutura técnica**  
A equipe definiu a utilização de uma requisição PATCH no recurso de pessoa versão 2 para salvar a renda. Esta abordagem evita o uso do sub-recurso de renda inicialmente proposto.  
  
**Atualização de deploys operacionais**  
Campos de renda mínima foram validados e os pull requests preparados para produção. Mudanças no fluxo de trabalho permitiram a reversão bem-sucedida de uma recusa de cliente.  
  
**Protocolo de comunicação operacional**  
Foi estabelecido que a operação será notificada através do canal oficial assim que a nova funcionalidade for liberada. A medida visa evitar rejeições indevidas por falta de visibilidade.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Enviar perguntas Core Components: Enviar dúvidas técnicas sobre a persistência de renda no backoffice para a equipe de Core Components.
  - \[Thiago Lobo da Silva\] Verificar campo renda: Confirmar se o campo de renda na versão 2 da Person está como somente leitura.
  - \[Gustavo Akira Uekita\] Atualizar documentação Confluence: Adicionar os novos detalhes sobre os mocks de documentoscopia na documentação do Confluence.
  - \[Gustavo Akira Uekita\] Testar staging: Realizar os testes da nova flag na plataforma de staging.
  - \[Gustavo Akira Uekita\] Cobrar incidente COD: Cobrar uma resposta da equipe responsável pelo incidente aberto na semana passada sobre relatorios de fraude.
  - \[Henrique Luiz Sousa\] Auxiliar testes staging: Ajudar na implementação da nova flag em staging para permitir os testes necessários.
  - \[Henrique Luiz Sousa\] Discutir fraude: Abordar o problema do incidente da COD com a equipe de fraude durante a reunião agendada.
  - \[Luiz Morais\] Finalizar PRs: Aplicar as sugestões recebidas e concluir os processos de revisão dos PRs pendentes.
  - \[Luiz Morais\] Realizar deploys: Subir os deploys restantes para o ambiente de produção após a finalização dos PRs.
  - \[Guilherme Malinski\] Comunicar operação: Montar um aviso com capturas de tela e explicações para a equipe de operação sobre a nova funcionalidade.

  
  

### **Detalhes**

  - **Conversa Inicial**: Os participantes iniciaram a reunião com interações informais sobre futebol, comentando sobre o comportamento do jogador Neymar e seu desempenho recente ([00:03:38](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.s2idbiv4oyvy)). Adicionalmente, trocaram recomendações sobre filmes e a experiência de cinema em locais como o EEX e IMX ([00:05:57](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.qr8e66xsykdz)).
  - **Confirmação de Renda e Core Components**: Thiago Lobo da Silva está finalizando a implementação da confirmação de renda, mas precisa esclarecer com o time de registration e core components como persistir essa informação no backoffice. Atualmente, o campo é apenas de leitura, e Thiago Lobo da Silva aguarda o retorno da equipe para avançar ([00:07:33](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.pun4886c76u)).
  - **Abordagem Técnica para Person V2**: Ronaldo Dias e Guilherme Malinski discutiram a estrutura de dados para salvar a renda confirmada ([00:09:46](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.5c79zp8qw2z0)). Ronaldo Dias orientou evitar o uso do sub-recurso de renda em Person e, em vez disso, utilizar uma requisição PATCH no recurso Person padrão, utilizando o enum de "confirmado" conforme documentado ([00:10:48](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.tywarzidxduy)). Thiago Lobo da Silva confirmou que verificará a questão da trava de leitura no Person V2 ([00:11:42](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.7n211w3itt6z)).
  - **Atualizações de Documentoscopia e Pipeline**: Gustavo Akira Uekita informou que disponibilizou novos dados de simulação (mock) para Wiem, incluindo o suporte para documentoscopia, e está atualizando a documentação no Confluence. Também foi mencionado que os problemas anteriores em staging, causados pela nova pipeline de experiência do desenvolvedor, foram resolvidos ([00:12:26](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.m1hgh9701lge)).
  - **Implantação e Validação de Renda Mínima**: Luiz Morais validou os campos de renda mínima em staging e preparou os PRs para a produção. Embora Fernando Guimarães não tenha conseguido verificar na sexta-feira, Luiz Morais tornou os PRs "safe" para garantir que, se os campos estiverem emitindo, a demanda seja encerrada, caso contrário, os logs fornecerão informações detalhadas para diagnóstico ([00:13:46](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.t9fog0xefyxq)).
  - **Acesso para Troubleshooting em Produção**: Para auxiliar na verificação dos dados em produção, já que Luiz Morais não possuía a permissão necessária, Ronaldo Dias disponibilizou seu acesso via "internal client" para realizar consultas, caso seja necessário ([00:15:18](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.lbb9bcx6iccn)).
  - **Incidente no Reporte de Fraude**: Gustavo Akira Uekita relatou um problema com o sistema de reporte de fraude (BOP) que permanece sem resposta desde a abertura do incidente na semana anterior. Henrique Luiz Sousa comprometeu-se a abordar este tema com a equipe de fraude durante uma agenda marcada para o dia ([00:16:17](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.t1zzfwojw3a7)).
  - **Priorização e Comunicação de Rollout**: Ronaldo Dias enfatizou a necessidade de priorizar atividades para garantir que a equipe de Fernando Guimarães possa dar a atenção necessária ao projeto ([00:17:34](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.1dor4o954efn)). Foi definido que, assim que a funcionalidade for liberada, o time notificará a operação através do canal de rollout, para evitar que leads válidos sejam rejeitados por falta de visibilidade da nova funcionalidade ([00:18:31](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.8ykpmeovh7qi)).
  - **Agenda de Reuniões Internas**: Os participantes destacaram a realização de reuniões importantes, como a "IA Conecta", onde temas como gestão de tokens seriam discutidos ([00:19:21](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.5v365qq7bxct)).
  - **Resultados Operacionais**: Ronaldo Dias destacou um resultado positivo derivado das mudanças recentes no fluxo de trabalho: a reversão da recusa de um cliente que, anteriormente, teria sido rejeitado na esteira antiga na sexta-feira ([00:20:07](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.qhko0ml8hnnb)).
  - **Conclusão dos Deploys**: O time alinhou a finalização dos deploys pendentes. Guilherme Malinski se prontificou a criar um comunicado com imagens para o time de crédito assim que a renda confirmada estiver disponível em produção ([00:21:06](https://docs.google.com/document/d/1EOCe1RaY07dpY20K7Sef34PLwxgugZVFycE3htEudcw/edit?ouid=108913238464406425154#heading=h.6rw64l4wfjgm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=iZWibF8k-mB8r_25HZGlDxIROAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 27, 2026

## **\[Trust\] Daily - Transcrição**

### **00:03:38**

  

**Gustavo Akira Uekita:** Fala tchau.

**Thiago Lobo da Silva:** Beleza, mano.

**Gustavo Akira Uekita:** Beleza. De boas.

**Thiago Lobo da Silva:** Boas,

**Gustavo Akira Uekita:** É bicho. Terminado as partes da Tá certa praticamente

**Thiago Lobo da Silva:** boa.

**Gustavo Akira Uekita:** já.

**Thiago Lobo da Silva:** Tô mandando umas perguntas aqui para mandar lá no core components,

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo da Silva:** sobre algumas coisas aqui para terminalizando

**Gustavo Akira Uekita:** Just bom dia,

**Luiz Morais:** Oi.

**Thiago Lobo da Silva:** quase também.

**Gustavo Akira Uekita:** pessoal.

**Henrique Luiz Sousa:** E aí, gente? Bom

**Luiz Morais:** Bom dia,

**Henrique Luiz Sousa:** dia.

**Luiz Morais:** pessoal.

**Henrique Luiz Sousa:** E aí, Thago, o que que você achou do Neymar na no fim de semana?

**Thiago Lobo da Silva:** Cara, novamente, né, ele causando polêmicas aí e ele não treinou ontem,

**Guilherme Malinski:** Yeah.

**Thiago Lobo da Silva:** né?

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** Todo mundo, é, todo mundo se apresentou no domingo.

**Henrique Luiz Sousa:** é?

**Thiago Lobo da Silva:** É, e ele, eu acho que ele vai parar de jogar bola, mano.

  
  

### **00:05:07**

  

**Thiago Lobo da Silva:** Mas dá para entender, cara. Então é muito ruim também.

**Henrique Luiz Sousa:** É, cara, ele jogou bem, né, no jogo do Chapecoense, tirando a a polêmica e briga ali dele,

**Gustavo Akira Uekita:** Zo.

**Henrique Luiz Sousa:** ele até que não não fui mal não,

**Thiago Lobo da Silva:** É, é isso,

**Henrique Luiz Sousa:** né?

**Thiago Lobo da Silva:** né? Ele força o cartão porque ele não quer jogar fora de casa, né? Esse é o outro ponto dele. Isso aí já é clássico.

**Henrique Luiz Sousa:** Ah.

**Thiago Lobo da Silva:** Desde que ele voltou, ele ele tomou joga

**Gustavo Akira Uekita:** Não joga no sintético, não joga, não joga fora de

**Thiago Lobo da Silva:** fora de casa, joga, você joga na bira, mas mas sei lá,

**Gustavo Akira Uekita:** casa.

**Thiago Lobo da Silva:** você vai parar de jogar bola logo logo.

**Luiz Morais:** Tá brigando demais o Neymar.

**Thiago Lobo da Silva:** Tá nervoso, né? Não tá mais feliz jogando bola,

**Gustavo Akira Uekita:** Jogar Pker,

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** Poker e King Zig. Pker e King Zig. O cara tava Nossa Senhora.

  
  

### **00:05:57**

  

**Gustavo Akira Uekita:** Iso.

**Thiago Lobo da Silva:** Pode, né?

**Gustavo Akira Uekita:** O cara tem mais participação na Kings League do que na no time do Santos.

**Henrique Luiz Sousa:** Se marcar até mais gol,

**Thiago Lobo da Silva:** É,

**Gustavo Akira Uekita:** Isso é

**Henrique Luiz Sousa:** né,

**Thiago Lobo da Silva:** exatamente.

**Gustavo Akira Uekita:** verdade.

**Thiago Lobo da Silva:** Falando falando de coisa boa. Vocês assistiram?

**Gustavo Akira Uekita:** Pô, ainda não

**Henrique Luiz Sousa:** cara?

**Thiago Lobo da Silva:** Seia

**Henrique Luiz Sousa:** Tá na minha lista para assistir. Acho que eu vou essa semana, cara. Semana passada foi complicada para para sair,

**Gustavo Akira Uekita:** deu.

**Henrique Luiz Sousa:** mas tô doido para

**Thiago Lobo da Silva:** chegar.

**Henrique Luiz Sousa:** ver.

**Thiago Lobo da Silva:** Eu assisti acho que na quarta ou na quinta. Muito bom, gente.

**Henrique Luiz Sousa:** É.

**Thiago Lobo da Silva:** Vão assistir. É surpreendente.

**Henrique Luiz Sousa:** Ô, legal. Eu vou. Ah, provavelmente amanhã à noite, cara, com a minha esposa,

**Thiago Lobo da Silva:** Legal.

**Henrique Luiz Sousa:** velho.

**Thiago Lobo da Silva:** Para quem para quem tá em São Paulo aí, vai no vai no EEX, vale a pena também.

  
  

### **00:06:54**

  

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** Hum.

**Henrique Luiz Sousa:** top.

**Thiago Lobo da Silva:** OMX de mentirinha,

**Gustavo Akira Uekita:** Bom.

**Thiago Lobo da Silva:** né? Mas dá para sentir, né?

**Henrique Luiz Sousa:** Vou ver se tem aqui em Campinas IMX também, cara.

**Thiago Lobo da Silva:** É,

**Henrique Luiz Sousa:** Acho que tem.

**Thiago Lobo da Silva:** pode ser que tem.

**Henrique Luiz Sousa:** Uhum. Fala, Ronaldo. Bom

**Thiago Lobo da Silva:** Bom dia, Ronaldo.

**Ronaldo Dias:** Bom dia,

**Gustavo Akira Uekita:** Ronaldo.

**Ronaldo Dias:** galera.

**Luiz Morais:** Podia,

**Henrique Luiz Sousa:** dia.

**Ronaldo Dias:** Mal atraso aqui.

**Thiago Lobo da Silva:** Beleza.

**Ronaldo Dias:** A outra se estendeu.

**Luiz Morais:** podia.

**Ronaldo Dias:** Eu queria ver pegar updates com vocês.

**Henrique Luiz Sousa:** Tranquilo.

**Thiago Lobo da Silva:** Bora lá.

**Henrique Luiz Sousa:** Chegou na hora que a gente tava terminando um papinho

**Ronaldo Dias:** Ah, então t eu tava na margem de tolerância aqui.

**Henrique Luiz Sousa:** aí.

**Ronaldo Dias:** Tem uns 5 minutos de off topics, né? Eu eu gosto de sair também,

**Henrique Luiz Sousa:** Tem tem.

**Ronaldo Dias:** gente.

**Thiago Lobo da Silva:** É,

**Ronaldo Dias:** Só não deixa eu passar muito do cinco, porque se deixar eu vou longe.

  
  

### **00:07:33**

  

**Thiago Lobo da Silva:** não, per.

**Henrique Luiz Sousa:** Boa. Bora lá então,

**Gustavo Akira Uekita:** Ora

**Henrique Luiz Sousa:** galera.

**Thiago Lobo da Silva:** Bora lá. Eh, sobre esse essa confirmação de valores de renda, esse retorno, né? Ah, tô quase finalizando, só tem umas perguntas ali para mandar em core components, que são dúvidas que eu preciso tirar com registration, eh, sobre onde, sobre como a gente vai incrementar uma persistência de renda ali dentro do backoffice. Eh, e também sobre que eh hoje é read only, né, da informação de renda e como que a gente vai, como que a gente pode fazer ali para ã salvar, né, nesse mesmo ponto que vem pra gente. Acho que são só essas dúvidas para tirar e o seletor já vai tá variável e fixa também. P que tá brind e é isso.

**Henrique Luiz Sousa:** Eh,

**Thiago Lobo da Silva:** Eu acho que entrei hoje no máximo manhã de manhã eu consigo finalizar com as combuição do time

**Henrique Luiz Sousa:** render informado é para entrar na person,

**Ronaldo Dias:** Boa.

**Thiago Lobo da Silva:** ali.

**Ronaldo Dias:** Isso tem um tem um tem uma estrutura de de

**Henrique Luiz Sousa:** né?

**Luiz Morais:** na Peps ou na

**Thiago Lobo da Silva:** Isso na lápis tá tudo certo.

  
  

### **00:08:39**

  

**Luiz Morais:** lap?

**Ronaldo Dias:** inconers.

**Thiago Lobo da Silva:** Isso é que pelo que eu vi aqui ele é region only hoje. Eu vou ver com mudar no grupo lá para ver se tem

**Ronaldo Dias:** Sério? Bridge only.

**Thiago Lobo da Silva:** alguma.

**Ronaldo Dias:** Mas acho que será que é da Person V2? M.

**Thiago Lobo da Silva:** Vou verificar isso aqui.

**Henrique Luiz Sousa:** Eh

**Ronaldo Dias:** Pode ser que seja por alguma restrição da person. O Aurélio autorizou a gente em asset, que eu acho que tem o mesmo conceito, né, de dados confiáveis e tudo mais,

**Henrique Luiz Sousa:** Ne.

**Ronaldo Dias:** eh, em asset a gente expor um end point para modificação de dados, porque a gente precisava modificar um dado que não vinha de nenhum birô e ele vinha de uma fonte confiável, digamos assim, né, que é a parte do endereço de licenciamento. Eu acho que aqui pode ser um paralelo parecido, sabe? Tipo, a gente tá tendo uma renda que foi validada pela operação, que ela deveria ter um peso equivalente de uma renda que foi validada para um para uma política,

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** um birô, alguma coisa assim,

**Thiago Lobo da Silva:** Beleza, já tô mensagem pronta aqui.

**Ronaldo Dias:** né?

**Thiago Lobo da Silva:** Vou só terminar de marcar as pessoas corretas dos times certos aqui.

  
  

### **00:09:46**

  

**Thiago Lobo da Silva:** Aí eu já mando lá e provavelmente o time já vai contribuir. Cavo ali tá pretolina também tá bem à frente disso. se discute já,

**Ronaldo Dias:** Boa.

**Thiago Lobo da Silva:** mas acho que nesses pontos chaves aí com certeza entre hoje e amanhã cedo, no máximo, a gente consegue colocar isso

**Ronaldo Dias:** Show, show de bola, galera.

**Thiago Lobo da Silva:** lá.

**Ronaldo Dias:** Acho que só recadinho rápido,

**Guilherme Malinski:** Oi, M.

**Ronaldo Dias:** desculpa, furar fila aqui. O Aurélio tá de férias essa semana. Eh, o Aurélio tá pegando férias em dos homeopáticas aqui. Ele tira 5 dias, três dias e assim vai a de infinito, né? Mas se precisarem de algo, me acionem. Eu consigo escalar pro pro Maçã. Putz, cobro do dos STFs ali. A gente tenta chegar num num caminho possível aí de definição de alguma coisa que vocês acharem que carece de uma um esclarecimento maior, tá? Mas pode falar, Gu, desculpa aí.

**Guilherme Malinski:** Não, imagina. Eh, ô Thiago, só para entender aqui, você tá falando de salvar essa renda lá que o analista vai informar dentro da incômoda, a a renda que vai vir ali.

  
  

### **00:10:48**

  

**Guilherme Malinski:** É isso em persona. Eu fico pensando se aí eu não sei se tem a ver,

**Thiago Lobo da Silva:** Isso.

**Guilherme Malinski:** tá? Mas eu sei que acho que foi até o Ronaldo que mandou que tem um parâmetro lá que ele é o da renda confirmada lá que era para salvar. É isso que você vai fazer ou não? Eu vou te eu vou te marcar

**Thiago Lobo da Silva:** Acredito que sim.

**Ronaldo Dias:** É porque a estrutura de incon Eh,

**Thiago Lobo da Silva:** Tá bom.

**Guilherme Malinski:** aqui.

**Ronaldo Dias:** acho que o subrecurso de income não é indicado usar, tá? Personrecurso de incume. O Aurélio já me orientou uma vez não utilizá-lo, tá?

**Guilherme Malinski:** Ah,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** tá.

**Ronaldo Dias:** então talvez a gente vai fazer um um pet na person padrão mesmo ali,

**Thiago Lobo da Silva:** Isso

**Ronaldo Dias:** tá?

**Thiago Lobo da Silva:** geral.

**Ronaldo Dias:** Só que nesse pat você consegue chegar a uma estrutura que é um objeto de incomod e ele tem o

**Thiago Lobo da Silva:** Uhum.

**Ronaldo Dias:** type que eu não vou lembrar de cabeça que o enum tem lá no Creditas Devil lá, mas um é o informado, o outro é presumido, perfeito. E o outro é validado ou confirmado, alguma coisa do tipo, tá?

  
  

### **00:11:42**

  

**Ronaldo Dias:** Deve ser o confirmado que o Gu mandou aqui. Eu acho que eu mandei no em alguma conversa já esse enum aqui.

**Thiago Lobo da Silva:** Beleza.

**Guilherme Malinski:** mandou aí eu peguei e salvei aqui.

**Ronaldo Dias:** Tá boa.

**Guilherme Malinski:** É isso aí. E aí esse daqui que seria referente a essa tarefa lá do backofice,

**Ronaldo Dias:** É esse aqui. Isso.

**Guilherme Malinski:** tá?

**Ronaldo Dias:** Mas pelo que o Thiago comentou,

**Thiago Lobo da Silva:** Não sou de bola.

**Ronaldo Dias:** parece que na V2 de person esse esse campo tá read only, né? Aparentemente,

**Thiago Lobo da Silva:** É.

**Ronaldo Dias:** né?

**Thiago Lobo da Silva:** M. Pelo pelo que eu mandei o Cláudio se perguntar tudo aqui se varia parece que sim, mas eu vou confirmar e com mensagem lá d para

**Ronaldo Dias:** Tá,

**Thiago Lobo da Silva:** confirmar.

**Ronaldo Dias:** mas acho que talvez seja só remover essa trava de ridário agora que

**Guilherme Malinski:** Boa.

**Ronaldo Dias:** eh deveria ter isso,

**Thiago Lobo da Silva:** Tá bom aqui.

**Guilherme Malinski:** Boa.

**Ronaldo Dias:** né?

**Thiago Lobo da Silva:** Show de bola.

**Guilherme Malinski:** Valeu, galera. Yeah.

**Thiago Lobo da Silva:** Olha aqui. Pronto. Passando aqui pro Akira.

  
  

### **00:12:26**

  

**Gustavo Akira Uekita:** Opa. Essa semana eu já passei pro Wiem também, o os novos MOC da certa, né, que agora a gente tá tendo documentoscopia também. Ã, tô atualizando também as documentações no Confuence. Vou pedir para ajuda pro Henrique pro ou pro Luiz fazerem a parte de adição da nova flag em stage para eu poder testar isso à tarde, né? tava esperando a parte do WM passar para passar para a produção para eu poder testar. Ã, eu ajudei também o Malvar semana passada a gente tava com problemas em staging por causa da nova pipe que a gente mudou para dev experience, né? Então a gente não teve um problema quando a gente estava fazendo o deployation. Foi uma coisa intermitente semana passada, tanto que foi o Gabriel que teve esse problema e isso impactou um pouco nos testes toend do time de auto equity no antiga esteiro. Mas mas é isso. Vou adicionar isso no vou adicionar os novos detalhes no confluence e vou testar a parte em staging à tarde. Além disso, a gente tem conversas à tarde. Eu Henrique tá numa reunião à tarde para conversar sobre política. de verify AI paraa gente continuar.

  
  

### **00:13:46**

  

**Gustavo Akira Uekita:** Ó, teve algumas modificações que fizemos em 10 e também a gente tem que ver se tá tudo certinho.

**Thiago Lobo da Silva:** Beleza,

**Luiz Morais:** Pessoal, nessa inclusão de renda mínima do backoffice, sexta-feira eh resolvi todas aquelas questões dos campos crio em stage, consegui validar tudo em stage, tudo funcionando, teste integrado, tudo. Ficou pendente só validar se os campos estavam vindo em produção e fazer os deploys. O Fernando Guimarães eh não pôde verificar sexta-feira essa questão, ficou para hoje, mas eu me adiantei logo aqui, já tornei os PRS eh F safe para que a gente já suba isso aí. Se aparece o crime tiver emitindo, já aparece, já encerra a demanda. E se não tiver aparecendo, já vai, a gente já vai ter logs mais precisos, mais objetivos, já dizendo quais campos estão vindo, quais campos não estão vindo, que aceleraria também caso não venha. Já fiz deploy dois Ps, tá faltando apenas dois aqui. Hã. Assim que tiver eu deploy esses outros. Já vou fazer a consulta em produção para ver se já tá chegando tudo OK. Fórmula na

**Ronaldo Dias:** Luiz, uma dúvida.

**Luiz Morais:** tradia

**Ronaldo Dias:** Eh, se a gente fizer um get no 10, ele não deveria em produção, ele não deveria retornar essas variáveis.

  
  

### **00:15:18**

  

**Luiz Morais:** isso quem faz é o Fernando Guimarães.

**Ronaldo Dias:** Então,

**Luiz Morais:** Eh, eu consigo fazer stage, produção. Não consegui por causa de

**Ronaldo Dias:** você precisa de um internal client.

**Gustavo Akira Uekita:** É, é isso.

**Luiz Morais:** permissão.

**Gustavo Akira Uekita:** Eh, precisa de alguém ou de 10 ou de que tenha internal client pra gente poder fazer a requisição no

**Ronaldo Dias:** Eu tenho um internal client

**Gustavo Akira Uekita:** 10 em PR.

**Ronaldo Dias:** de prod aqui. Querem tentar?

**Luiz Morais:** É, pode,

**Henrique Luiz Sousa:** Aí sim, hein?

**Luiz Morais:** pode ser. Agora acho que vai ser mais rápido terminar os outros dois deploys aqui,

**Ronaldo Dias:** Pode ser. Pode

**Luiz Morais:** porque se apareceu já eu já tô com acesso de produção do backoffice também.

**Ronaldo Dias:** ser.

**Luiz Morais:** já aparece, já digo, tá chegando aqui a renda mino já encerrou a questão. Se não, eh, a gente pode usar isso daí como troubute também, mas os logs também vão dizer claramente, ó, recebi do crio, recebi os campos X, Y, faltou os outros. Então, eh, vamos subir o deploys, aí depois a gente já, se precisar a gente faz essas coisas, viu?

**Ronaldo Dias:** Fechou, fechou. Mas se precisa, se alguém precisar por alguma outra razão, não significa que o internal client tem acesso a tudo,

  
  

### **00:16:17**

  

**Luiz Morais:** Boa.

**Ronaldo Dias:** mas eu tenho um internal client que tem alguns acessos em prod, tá? Se alguém pão um dia,

**Luiz Morais:** Bom saber.

**Ronaldo Dias:** deixa abaixo aí,

**Luiz Morais:** É bom

**Ronaldo Dias:** mas a a dele transcrita e eu falando dos meus acessos aqui,

**Luiz Morais:** saber.

**Ronaldo Dias:** né? Mas enfim, tem lá, tem lá. Boa. Não. Beleza,

**Gustavo Akira Uekita:** É, pessoal, eu tenho só um p dele se o do já terminou.

**Ronaldo Dias:** gente.

**Luiz Morais:** Terminei.

**Gustavo Akira Uekita:** Só tem um pil que semana passada eu abri um BOP em relação a COD, né? Eles ainda não responderam, né? Eles criaram um incidente lá, mas ainda não tive mais nenhuma resposta. Eu vou cobrar hoje sobre isso. Mas por enquanto a gente ainda não tá conseguindo fazer nenhum reporte de fraude. Tá bom?

**Henrique Luiz Sousa:** Beleza. Hoje a gente tem hoje eu tenho agenda com o pessoal lá de fraude. Eu puxo esse tema com eles também.

**Gustavo Akira Uekita:** Boa.

**Ronaldo Dias:** Boa. E aqui, gente, eh, acho que Luiz até um ponto, se precisar mais apoio ali do Fernando e tudo mais, dá um toque que a gente dá uma, eles estão bastante sobrecarregados, então a gente vai dando uma negociada aqui com eles para priorizar alguns pontos, tá?

  
  

### **00:17:34**

  

**Ronaldo Dias:** Prioriza daqui, desperioriza de lá para para garantir que eles dão uma atenção pra gente,

**Luiz Morais:** Boa.

**Ronaldo Dias:** tá bom?

**Luiz Morais:** O que a gente estaria precisando dele era para realmente essa confirmação. o log vai confirmar se inclusive vai trazer quais campos não estão vindo bem mais bem

**Ronaldo Dias:** Ага.

**Luiz Morais:** específico. Então, a gente já vai passar inclusive essa fase aí automaticamente, caso não venha, aí a gente vai precisar ver a questão de providenciar a liberação dos campos, talvez tenha que falar com TAT.

**Ronaldo Dias:** inclusão aqui já tem

**Luiz Morais:** Aí o cenário pode mudar um pouquinho, mas vamos torcer que já emita, porque o pessoal ventilou que já tá emitindo.

**Ronaldo Dias:** tudo.

**Luiz Morais:** Eh, algumas pessoas falaram que já tá emitindo. Se for confirmado, a gente já encerrou a demanda,

**Ronaldo Dias:** Fechou?

**Luiz Morais:** viu?

**Ronaldo Dias:** Então, só se a gente cair nesse cenário aí, já sinalizem aí, galera, que é a gente dá uma uma organizada ali com motores e tenta passar essa na frente,

**Luiz Morais:** Ó,

**Ronaldo Dias:** tá bom?

**Luiz Morais:** eu sinalizo imediatamente, já subiu dois PRs. O outro aqui,

**Ronaldo Dias:** Vamos

**Luiz Morais:** o Bertolío, fez uma sugestão.

**Ronaldo Dias:** lá.

  
  

### **00:18:31**

  

**Luiz Morais:** Vou só aplicar aqui a sugestão. E aí o outro terceiro é mais rápido aqui que é mais questão de fronte,

**Ronaldo Dias:** Show.

**Luiz Morais:** viu?

**Ronaldo Dias:** Boa. Então, acho que estamos caminhando para poder até pelo pelo que o Thiago passou ali, se a gente cair no cenário bom de que não temos falta de nenhuma informação, talvez amanhã, período da manhã ali, ó, eu já tô torcendo feliz aqui, a gente já tem a eh a funcionalidade nova no ar, né? Quando subir, galera, é importantíssimo aqui a gente avisar a operação,

**Luiz Morais:** О.

**Ronaldo Dias:** tá? Gui, Henrique, vocês estão no canal de Rollout que a gente tá ali com boa. Então, só pra gente avisar ali a galera que entrou e é isso.

**Henrique Luiz Sousa:** Cor components, né?

**Ronaldo Dias:** É alguma coisa. Pera aí. É um temp.

**Henrique Luiz Sousa:** Não, pera aí. Eu tô na tô no de release rout.

**Erika Miwa Takahama:** É o temprolet a

**Henrique Luiz Sousa:** Eu não tenho certeza,

**Ronaldo Dias:** Pera aí que eu já

**Henrique Luiz Sousa:** cara.

**Erika Miwa Takahama:** 10 tracinhos, novos perfis enorme.

**Ronaldo Dias:** Isso,

**Erika Miwa Takahama:** Ne.

**Henrique Luiz Sousa:** Ah, tô.

  
  

### **00:19:21**

  

**Ronaldo Dias:** esse mesmo.

**Henrique Luiz Sousa:** É, tô. Me me adicionaram recentemente a ele.

**Ronaldo Dias:** Boa, boa. Quer tanto canal, gente?

**Henrique Luiz Sousa:** Tá.

**Ronaldo Dias:** Só pra gente avisar porque senão, tipo, a galera não percebe que a funcionalidade nova tá lá e continua rejeitando,

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** tá? os leads por essa

**Luiz Morais:** Bom, eu vou até esticar se for necessário para que esses PRs,

**Ronaldo Dias:** questão.

**Henrique Luiz Sousa:** Beleza.

**Luiz Morais:** essas definições já saiam até o meio-dia aqui. Não vou nem entrar numa café com Cloud que tem ou café com Iá que tem

**Ronaldo Dias:** Não,

**Luiz Morais:** aqui.

**Ronaldo Dias:** mas é de amanhã, tá? Não precisa porque tem a mudança do do lado do Thiago também. É, é o mix dos dois, tá?

**Luiz Morais:** Ah,

**Ronaldo Dias:** Não precisa vocês pegar para capar tudo, não.

**Luiz Morais:** boa.

**Ronaldo Dias:** Toma,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** toma o café com o Cláudio aí que não tem problema

**Henrique Luiz Sousa:** É, hoje às 11 tem o IA Connecta,

**Luiz Morais:** Não é café com tem também.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Eu tenho a conecta

**Ronaldo Dias:** não.

  
  

### **00:20:07**

  

**Luiz Morais:** Tem duas de hoje já.

**Henrique Luiz Sousa:** É, então o acho que o IA Conecta vai trazer uns temas interessantes lá,

**Gustavo Akira Uekita:** agora.

**Henrique Luiz Sousa:** o Evandro vai falar um pouquinho ali da gestão de tokens também,

**Luiz Morais:** Vai,

**Henrique Luiz Sousa:** né? Então, vale a pena a gente acompanhar,

**Luiz Morais:** vale.

**Ronaldo Dias:** Boa.

**Henrique Luiz Sousa:** hein?

**Ronaldo Dias:** Então aí é mais acho que vê se faltou alguma informação no seu e se o Thiago precisar de alguma ajuda também acho que aí vocês tentam em conjunto aí e Thiago se enroscar algo lá em orquestration avisa também que a gente tava cutucadinha. Vamos fazer acontecer aí, tá? Não sei se vocês viram, mas já tivemos o primeiro efeito positivo aí das dessas desse do nosso grande warro da semana passada. A gente conseguiu fechar um cliente que a gente teria recusado na sexta-feira, fim do dia, tá?

**Thiago Lobo da Silva:** Ка.

**Ronaldo Dias:** a gente teria jogado para esteira antiga no fall decisão assistida ali paraa política de

**Henrique Luiz Sousa:** Show.

**Thiago Lobo da Silva:** Что?

**Ronaldo Dias:** contrato conseguiu reverter, tá? Então, acho que Entrando essas novas aqui nossas, acho que é que vocês estão puxando aqui e uma outra que o pessoal já tá colocando de edição de endereço.

  
  

### **00:21:06**

  

**Ronaldo Dias:** Tô confiante aqui para essa semana a gente fazer um um resultado bacana,

**Thiago Lobo da Silva:** Show de

**Ronaldo Dias:** tá?

**Luiz Morais:** Massa.

**Henrique Luiz Sousa:** Beleza.

**Luiz Morais:** Qualquer coisa eu já informo imediatamente,

**Thiago Lobo da Silva:** bola.

**Luiz Morais:** mas na medida do possível aqui o que eu puder e levando na força aqui os bloqueios. Já fiz na suci no repor de Auto já fiz na SC no criuder desbloquear,

**Ronaldo Dias:** Ai

**Luiz Morais:** mas eu acho que agora é só deploy mesmo. Se tiver sorte o já vir a os campos lá,

**Guilherme Malinski:** Aí,

**Luiz Morais:** só os deploy e já

**Ronaldo Dias:** Ла.

**Guilherme Malinski:** aí você dá, você avisa eu, tá, Luiz, que daí eu monto um textinho lá,

**Luiz Morais:** finaliza.

**Guilherme Malinski:** eu tiro umas prints da onde que vai ficar esse esse campo e mando ali no canal pro e marca o time de crédito que vai usar para validar essa renda do do cliente ali, tá? Com a renda mínima e a renda confirmada do Thiago

**Luiz Morais:** Boa. Eu, bom,

**Thiago Lobo da Silva:** Så

**Luiz Morais:** eu já incluí eles no market stage,

**Guilherme Malinski:** depois.

**Luiz Morais:** então já posso até mandar um PR e já dizer: "Olha, aqui só vocês aprovar esse soc lá. Já adianto isso aí também, viu? caso

**Guilherme Malinski:** Boa, show de bola.

**Ronaldo Dias:** Boa,

**Luiz Morais:** precis.

**Guilherme Malinski:** Fechou.

**Ronaldo Dias:** meu lado fechou, turma. Bom trabalho para vocês.

**Henrique Luiz Sousa:** Fechamos.

**Guilherme Malinski:** Valeu então,

**Thiago Lobo da Silva:** pessoal,

**Gustavo Akira Uekita:** Show pessoal,

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** Valeu,

**Luiz Morais:** Valeu,

**Thiago Lobo da Silva:** daqui a pouco é nós.

**Erika Miwa Takahama:** Valeu,

**Henrique Luiz Sousa:** gente. Boa semana.

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** bom trabalho. Не.

**Henrique Luiz Sousa:** Ciao C.

  
  

### **A transcrição foi encerrada após 00:22:21**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr