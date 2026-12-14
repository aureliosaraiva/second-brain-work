# **ð Observações**  

 jul. 3, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MDNUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?usp=drive_web&tab=t.inss8qredt8w) 

  
  

### **Resumo**

A equipe alinhou atualizações técnicas de widgets e design, priorizando a estabilidade do sistema e migrações planejadas.  
  
**Atualizações de fluxos e widgets**  
O time revisou testes de staging e ajustou fluxos de documentos, incluindo novas regras de upload. Foi decidido manter a migração da documentoscopia bloqueada para garantir a estabilidade atual.  
  
**Ajustes de interface e padrões**  
Discussões focaram na consistência visual dos componentes de biometria e ajustes no estilo dos botões. A equipe padronizou a documentação de integração seguindo modelos anteriores.  
  
**Estratégia de migração e políticas**  
O grupo debateu a necessidade de segregar critérios na política de contrato para viabilizar a migração. Decidiu-se antecipar o planejamento para alinhar prioridades e fluxos de contingência.

  
  

### **Próximas etapas**

  - \[Erika\] Revisar mapeamento: Revisitar mapeamento de eventos do segment anteriormente definidos.
  - \[Mateus\] Ajustar botao: Corrigir design do botao cancelar no card de documentos conforme padrao terciario.
  - \[Gustavo\] Repassar design: Validar design e eventos de segment com Erika durante reuniao a tarde.
  - \[Gustavo\] Finalizar documentacao: Concluir documentacao de comprovante de residencia.
  - \[Erika\] Falar com Raul: Discutir criacao de dashboard de analytics com Raul.
  - \[Henrique\] Marcar reuniao: Agendar papo com times de fraude e motores sobre separacao de politicas.
  - \[Guilherme\] Alinhar fallback: Discutir com Tati e Renan previsao de fallback para esteira antiga em casos de greyzone.
  - \[Luiz\] Encerrar migracao: Finalizar migracao de documentoscopia.

  
  

### **Detalhes**

  - **Discussão sobre o jogo da seleção**: Os integrantes da reunião discutiram brevemente o jogo da seleção brasileira que ocorrerá no domingo, expressando preocupações com o desempenho de jogadores adversários da Noruega, como Haaland e Sorloth, e comentando sobre a necessidade de gestão de carga de atletas ([00:00:44](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.e75jyv5vtpeb)).
  - **Atualizações de fluxos e bloqueios**: Luiz Morais relatou ter participado de testes integrados de widgets e reuniões de alinhamento. Luiz confirmou a alteração para tornar o campo de nota operacional opcional em três fluxos, observando que isso impacta a modal de vistoria ([00:05:40](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.kjzio3rmr4tq)). Além disso, Luiz optou por manter a migração da documentoscopia em status de bloqueio, priorizando a estabilidade atual do sistema e postergando essa entrega para um segundo momento, já que não há compromisso imediato para o lançamento ([00:07:05](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.gr07vb3vcejx)).
  - **Testes e implementação de analytics**: Gustavo Akira Uekita informou a conclusão dos testes em ambiente de \*staging\* para fluxos de documentos de renda, incluindo PJ, renda fixa (funcionário público, CLT e aposentado) ([00:07:05](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.gr07vb3vcejx)). Gustavo ajustou a quantidade de arquivos aceitos para PJ de três para seis, conforme orientação de Guilherme Malinski. O time também discutiu a implementação de analytics usando o padrão do repositório, com Gustavo configurando eventos de \*click\* e \*page view\* no Segment, e Erika Miwa Takahama planejou revisar esse mapeamento durante a tarde ([00:08:43](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.iaw7fhsa5f3a)). Mateus Alcova esclareceu que não possui acesso ao Mixpanel para criar funis, mas confirmou o envio de eventos pelo Segment ([00:09:48](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.omhxngo0p929)).
  - **Padronização de design**: Luiz Morais questionou a consistência visual dos novos componentes de biometria e documentoscopia em relação aos ícones do legado. Erika Miwa Takahama esclareceu que aguarda a lista de pontos discutidos em reuniões anteriores com Rafa para, posteriormente, criar as tarefas de padronização, confirmando que o novo componente está visualmente idêntico ao legado no momento ([00:11:39](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.5sy759ajh9lm)).
  - **Ajustes de UI/UX e upload de documentos**: Mateus Alcova apresentou atualizações no upload de documentos, mencionando que a interface ainda carece de filtragem por contexto (ex: mostrar apenas documentos de renda na aba de renda) ([00:12:54](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.a58cqyh70p0x)). Houve uma discussão sobre o uso do \*design system\* Lemon Pie no backoffice, onde Mateus tentou aproximar a versão 1 da estética padrão. Erika Miwa Takahama solicitou ajustes no estilo do botão de cancelar para um tom mais escuro, usando um componente terciário, o que Mateus concordou em implementar ([00:13:57](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.tie8a2ug8dad)). Além disso, foi pontuado que a tela possui permissões distintas para visualização e edição de documentos ([00:15:34](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.q49dygei2be3)).
  - **Documentação de integração**: Thiago Lobo Da Silva corrigiu o título e a barra de carregamento da tela de documentos. Thiago está redigindo a documentação de integração referente à prova de renda, utilizando como base o material de residência produzido por Gustavo Akira Uekita, e planeja compartilhar o conteúdo com a equipe em breve ([00:16:58](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.cgmohkanel9l)).
  - **Migração de biometria e documentoscopia**: Guilherme Malinski e Luiz Morais discutiram a estratégia para migrar a biometria e a documentoscopia para o backoffice. Foi estabelecido que, embora a migração prematura dos componentes possa exigir um pequeno retrabalho no orquestrador posteriormente, não há bloqueio técnico que impeça o avanço ([00:18:34](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.d4hrqjuuwpck)) ([00:20:44](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.wsc8nyiq7km)). O foco principal é criar registros nas "decisões assistidas" para permitir que a equipe atue em cenários de \*greyzone\* ou falhas de fornecedores, onde a análise automatizada não é possível ([00:19:42](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.qugyqu1u5ij3)) ([00:23:35](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.3bi6r4y9cjsz)).
  - **Viabilidade técnica e políticas de contrato**: Gustavo Akira Uekita destacou que a política de contrato atual retorna um resultado geral, o que dificulta a tomada de decisão específica para biometria e documentoscopia sem uma separação de critérios. A equipe debateu a necessidade de verificar se a política pode devolver resultados separados ou se será necessária uma modificação na arquitetura da política para isolar esses critérios, garantindo que o fluxo não dependa apenas da execução da política de contrato final ([00:22:48](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.hbe1nwrk7ou9)) ([00:28:38](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.fvu7bb5doxns)).
  - **Planejamento das próximas etapas**: Henrique Luiz Sousa agendou uma reunião para a próxima terça-feira com as equipes de fraude e motores para discutir a separação das políticas e o fluxo de \*fallback\* para a esteira antiga em casos de falha ([00:29:43](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.i4hyucuhozfk)). Guilherme Malinski confirmou que priorizará esses itens para o terceiro trimestre. Por fim, a equipe decidiu antecipar a sessão de \*planning\* para segunda-feira, durante o horário da \*daily\*, para alinhar essas prioridades e dar continuidade às tarefas pendentes de migração para os widgets CJ ([00:30:50](https://docs.google.com/document/d/1FaVAr8gL9-w7whuDGLxatnM644q9CwXO3bq6tCQKltM/edit?ouid=108913238464406425154#heading=h.8azvy28wtq8p)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=fMSxWquuqsPSOCZYIgJHDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 3, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:44**

  

**Erika Miwa Takahama:** Bom dia.

**Mateus Alcova:** E aí, pessoal? Bom

**Erika Miwa Takahama:** Bom

**Mateus Alcova:** dia.

**Erika Miwa Takahama:** dia.

**Gustavo Akira Uekita:** Bal

**Mateus Alcova:** Bom

**Erika Miwa Takahama:** Bom dia,

**Mateus Alcova:** dia.

**Luiz Morais:** Bom dia,

**Mateus Alcova:** Bom

**Erika Miwa Takahama:** Bom dia, Yeah.

**Luiz Morais:** pessoal.

**Mateus Alcova:** dia,

**Luiz Morais:** Jogo do Brasil é amanhã, né?

**Mateus Alcova:** domingo.

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** Domingo,

**Luiz Morais:** é domingo.

**Mateus Alcova:** Domingou.

**Gustavo Akira Uekita:** tomara que não tenha cometa

**Luiz Morais:** Tomara que é tomara que ele ganhe.

**Gustavo Akira Uekita:** Rand

**Luiz Morais:** Tá sendo divertido assistir.

**Gustavo Akira Uekita:** B Henrique.

**Luiz Morais:** Bom dia.

**Mateus Alcova:** Bom

**Henrique Luiz Sousa:** E bom

**Mateus Alcova:** dia.

**Thiago Lobo Da Silva:** Vocês acham que tá Brasil no

**Henrique Luiz Sousa:** dia,

**Thiago Lobo Da Silva:** domingo?

**Mateus Alcova:** Ah, tem que dar, cara.

**Gustavo Akira Uekita:** Tem que dar aquela hor assim, se você me fala,

**Mateus Alcova:** Tem que fazer o possível.

**Gustavo Akira Uekita:** se você me fala, você aposta no Brasil, eu não. Mas assim, eu estou acreditando na vitória.

  
  

### **00:02:19**

  

**Henrique Luiz Sousa:** vou torcer o máximo que eu posso.

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** Exato.

**Mateus Alcova:** Vamos.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** Eu acho que é um 55, 45, sabe? Tipo,

**Henrique Luiz Sousa:** S

**Gustavo Akira Uekita:** é um jogo bem

**Thiago Lobo Da Silva:** Sim, sim. Acho que é mais difícil até agora.

**Gustavo Akira Uekita:** pegado.

**Luiz Morais:** não tenho acompanhado a Noruega. Vocês sabe como ela ela tá? Tá bem,

**Mateus Alcova:** É,

**Luiz Morais:** tá forte.

**Mateus Alcova:** ela só tem um tanque de guerra lá.

**Gustavo Akira Uekita:** Na frente

**Mateus Alcova:** Só isso,

**Luiz Morais:** Essaí eu

**Mateus Alcova:** só isso,

**Thiago Lobo Da Silva:** Ah, tem o Odegar também,

**Luiz Morais:** conheço.

**Mateus Alcova:** só tá de boa.

**Gustavo Akira Uekita:** só outra parede que é o

**Thiago Lobo Da Silva:** né? O Odar joga muito também.

**Gustavo Akira Uekita:** sorlote. Nossa,

**Thiago Lobo Da Silva:** Лади.

**Luiz Morais:** O cara foi dar o carrinho nele e saiu no da

**Gustavo Akira Uekita:** depende muito na maca.

**Luiz Morais:** máquina.

**Henrique Luiz Sousa:** Mas a gente tem quem parou,

  
  

### **00:03:01**

  

**Gustavo Akira Uekita:** Você vai trombar no round.

**Henrique Luiz Sousa:** quem parou a o tanque de guerra deles também,

**Gustavo Akira Uekita:** Ah, mas a minha única preocupação é que,

**Henrique Luiz Sousa:** né?

**Mateus Alcova:** É,

**Gustavo Akira Uekita:** tipo, o Magalhães para ele junto com o parceiro dele, né, que é o Salibá.

**Mateus Alcova:** agora vai ser o Marquinhos, pô. Respeita.

**Luiz Morais:** E e um meme, né?

**Gustavo Akira Uekita:** Éado.

**Luiz Morais:** O pessoal botando, colocando lá ele com aquelas coisas aquele andar dele, elen falou: "E Vini, coitadinho, bate nobígio do cara". Não, mas Vin já sabe mexer com o lourão.

**Gustavo Akira Uekita:** Nossa, Pior que Pior que me dá medo nem é o Halland, é o sorlote na ponta contra os nossos laterais, cara. Nossa.

**Luiz Morais:** Tomara que ele não quebre Vine, coitadinho.

**Thiago Lobo Da Silva:** Nossa\!

**Luiz Morais:** Quebrar tá perdida a

**Gustavo Akira Uekita:** É,

**Luiz Morais:** seleção.

**Gustavo Akira Uekita:** realmente.

**Henrique Luiz Sousa:** E agora a galera tá fazendo muito,

**Gustavo Akira Uekita:** Mas vamos torcer, vai dar certo.

  
  

### **00:03:56**

  

**Luiz Morais:** É.

**Henrique Luiz Sousa:** a galera tá fazendo muito meme do Raland e o Vini Júnior lá nas Branquelas, né?

**Gustavo Akira Uekita:** É, você vai me ouvir isso daí

**Mateus Alcova:** Acho que

**Thiago Lobo Da Silva:** Até o Ralan, até ele comentou, né?

**Mateus Alcova:** ela

**Thiago Lobo Da Silva:** Tipo, Marcovini falou que tem que recriar a

**Gustavo Akira Uekita:** engraçado.

**Henrique Luiz Sousa:** Pode

**Thiago Lobo Da Silva:** cena.

**Mateus Alcova:** não, eu acho que a a como que é Luía Sonza,

**Henrique Luiz Sousa:** crer.

**Mateus Alcova:** é isso? Ela ela fez uma camiseta também que tão zoando ela também, né? Por parecer com Randard.

**Gustavo Akira Uekita:** Ah, sim.

**Mateus Alcova:** Ai, meu Deus, cara.

**Gustavo Akira Uekita:** Caraca.

**Henrique Luiz Sousa:** Esse eu não vi, cara. Eu vou dar uma olhada depois.

**Mateus Alcova:** Muito bom, cara.

**Gustavo Akira Uekita:** Ah, mas para mim esse jogo vai ser difícil, hein? Por causa que a Noruega joga de dois jeitos. Eles têm o jeito criativo, né, que é quando eles colocam o Odegard no meio e eles tentam ir para cima, jogar, jogar paraa frente e tem um jeito fechado que é, vamos colocar 442, taca no Rand, taca no sorlote e eles correm.

  
  

### **00:04:53**

  

**Luiz Morais:** E o jeito Vick ainda pancada.

**Gustavo Akira Uekita:** Exato. Atropela todo mundo ali.

**Henrique Luiz Sousa:** Então, se eles jogarem do jeito fechado,

**Gustavo Akira Uekita:** Nossa,

**Henrique Luiz Sousa:** eu acho que vai ser mais difícil pro Brasil. Se eles forem para cima, vai dar espaço também.

**Gustavo Akira Uekita:** vai mais no

**Henrique Luiz Sousa:** Aí eu acho que eles perdem. Agora o problema é se eles se defenderem e jogar no jogarem no contra-ataque,

**Gustavo Akira Uekita:** 442.

**Henrique Luiz Sousa:** né? Aí é

**Gustavo Akira Uekita:** É pegado.

**Henrique Luiz Sousa:** complicado.

**Gustavo Akira Uekita:** Eu não sei nem qual vai ser o titular do Brasil, porque o Paquetá machucou, né? O Paquetá machucou.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** O tá fazendo controle de carga no Ryan. Vocês viram?

**Thiago Lobo Da Silva:** Nossa\!

**Gustavo Akira Uekita:** Moleque tem moleque é mais novo que eu.

**Henrique Luiz Sousa:** Hum.

**Thiago Lobo Da Silva:** Mas

**Gustavo Akira Uekita:** Tá tá tendo controle de carga.

**Thiago Lobo Da Silva:** talvez um que jogue aí, né, de coletiva,

  
  

### **00:05:40**

  

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** Torc,

**Thiago Lobo Da Silva:** tal.

**Henrique Luiz Sousa:** hein? Vamos ver.

**Gustavo Akira Uekita:** Vamos ver.

**Luiz Morais:** Bora para deles.

**Gustavo Akira Uekita:** Bora.

**Luiz Morais:** Vou chamar também pro Thagão,

**Henrique Luiz Sousa:** Bora.

**Luiz Morais:** tá?

**Thiago Lobo Da Silva:** Ups.

**Luiz Morais:** Agora eu ontem, eh, antes de falar das deles, eu entrei em quatro, desculpe, três caos, né? Teve a pela manhã um teste integrado dos novos widgets com o backoffice. Mais tarde teve um ano a um ano e depois teve uma cal do perfil ouro. Então já consumiram um tempo legal. Depois eu peguei as tesques, subi essa daqui que confirmei com GU. H Gui tá aí, tá? Eh, sobre a questão de tornar o campo nota para operação acreditas opcional para todas as modais dos três fluxos. Detalhe que essa modal ela é compartilhada com vistoria, então vai aparecer para ele também tirar a regrinha que tava obrigatório para fluxo de aprovar e ajustar a lei. Já tem um PR já pronto. Ã, aproveitando que tô falando de Gui, eu já levantei aquela informação, Gui, mas eu vou deixar pro PS dele porque pode entrar em alguma discussão.

  
  

### **00:07:05**

  

**Luiz Morais:** Fora isso, falando em tesques, vou puxar essa daqui agora para encerrar de vez a migração de documentoscopia também. que tinha sido pausado, teste produção. Essas outras, só uma última posição com vocês, ela vai ficar alguns dias em Blocket aqui. Eh, o Bertolino até já fez alguns PRs com alguns pré-requisitos dela, porém eu analisei e vi que acho que não faz sentido a gente mover, a gente fazer o ME dela agora, apesar de ATPR e tudo, porque a funcionalidade tá estável. Isso daqui altera alguns comportamentos de back end.

**Henrique Luiz Sousa:** Да.

**Luiz Morais:** Acho que melhor deixar a funcionalidade estável. Não temos compromisso para essa entrega, então melhor deixar elas em block até passar esse release pra gente mandar no segundo momento. Então fora isso, só tem um po D

**Henrique Luiz Sousa:** Tem conteúdo que você

**Luiz Morais:** aqui,

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eh, eu coloquei pra Don até a tesque de testes em stag fluxo de documentos de renda, porque eu já terminei os testes, né? tanto em hã testes do fluxo de PJ, teste do fluxo de renda fixa, tanto de funcionário público quanto CLT, quanto aposentado. Eu também vou repassar hoje à tarde com a Érica todo o design que a já tá sendo implementado, que eles que eles vão testar lá.

  
  

### **00:08:43**

  

**Gustavo Akira Uekita:** Conversei com o time de orquestração, aparentemente eles não vão liberar paraa PJ por enquanto. Então eu fiz uma, tô fazendo algumas, tinha feito uma correção ontem em relação ao número de arquivos que pode ser enviado por PJ. Antes a gente só tava aceitando três e agora a gente tá aceitando seis, como como o Gui me orientou. E por enquanto é isso. Eu vou, eu também adicionei o o analytics, né, que é a parte de segment. Tô usando o mesmo padrão que a gente tá que é utilizado no próprio repositório. Coloquei todas as questões que a Érica colocou lá pra gente colocar de eventos, tanto de click quanto de page view. E também adicionei alguns logs pra gente ter melhor tracking dos eventos que acontecem no frontende.

**Luiz Morais:** Вот.

**Gustavo Akira Uekita:** Beleza?

**Erika Miwa Takahama:** Mas isso em qual componente?

**Gustavo Akira Uekita:** Ah, renda e residência.

**Erika Miwa Takahama:** Ah,

**Gustavo Akira Uekita:** Eu eu inferi de de que renda seria mais ou menos os mesmos eventos.

**Erika Miwa Takahama:** tá,

**Gustavo Akira Uekita:** Então eu vou até passar com você da na reunião à tarde pra gente ver se tá tudo

  
  

### **00:09:48**

  

**Erika Miwa Takahama:** boa, boa.

**Gustavo Akira Uekita:** certinho.

**Erika Miwa Takahama:** Porque confesso que a gente fez acho que esse mapeamento tanto tempo que eu nem lembro mais o que que a gente mapeou lá. Então, vou revisitar também. M.

**Gustavo Akira Uekita:** Boa.

**Mateus Alcova:** Vou aqui na depois eu depois você me passa os page views que seria bom mandar pro pessoal de de dados. Cara,

**Gustavo Akira Uekita:** Uhum.

**Mateus Alcova:** eu não sei se ou o Raul mesmo, eu não sei, Érica, se o Raul fez alguma coisa no Mixpan ou algum funil, sabe? Eu também não tenho esse conhecimento.

**Gustavo Akira Uekita:** Pass

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** Se já existe algum funil no front

**Erika Miwa Takahama:** eu na nova esteira eu acho

**Mateus Alcova:** end,

**Thiago Lobo Da Silva:** Yes.

**Erika Miwa Takahama:** que ainda não, tá?

**Mateus Alcova:** tá?

**Erika Miwa Takahama:** Mas eu lembro que eu vi uma mensagem ali no, acho que o canal de core components que ele perguntou também sobre os payws. Não sei se foi você que respondeu ele eh que já tínhamos algumas de PVW, né? Eh, eu não sei se você acabou fazendo algum dash.

  
  

### **00:10:41**

  

**Gustavo Akira Uekita:** Ó,

**Erika Miwa Takahama:** Cadê?

**Gustavo Akira Uekita:** c acho que você tá mutado.

**Mateus Alcova:** Eh, fui eu sim. Eu não tenho acesso ao Obrigado. Eu não tenho acesso ao Mix Penel e para criar as coisas lá. Eu nunca entrei. Ô, ô,

**Erika Miwa Takahama:** Ah, tá.

**Mateus Alcova:** Erica,

**Erika Miwa Takahama:** Você acabou fazendo no data do Dog, então ou não?

**Mateus Alcova:** não, eu só enviei o evento do segment mesmo.

**Erika Miwa Takahama:** Ah, tá.

**Mateus Alcova:** Aí o segment dispara onde o o pessoal de Analytics coloca as ferramentas. É, eu não

**Erika Miwa Takahama:** Não, tranquilo.

**Mateus Alcova:** sei.

**Erika Miwa Takahama:** Eh, eu falo com Raul aqui. A gente tem que ver como que a gente vai fazer um dash nosso.

**Mateus Alcova:** Beleza,

**Gustavo Akira Uekita:** Boa. em relação à documentação de comprovante de residência,

**Mateus Alcova:** fechado.

**Gustavo Akira Uekita:** depois de eu fazer repassar toda a parte com a Érica de do design agora à tarde e tando tudo certo, eu vou para voltar a docum terminar a documentação que eu deixei aberto.

  
  

### **00:11:39**

  

**Gustavo Akira Uekita:** Ô, essa essa parte aqui é só para eu só uma tarefa que vai representar que eu tô repassando com a Érica, todo design, parte de também de eventos do segment, etc.

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Beleza?

**Luiz Morais:** Falar isso, o pessoal fez aquelas observações lá, né, o design de biometria e documentoscopia lá no PEF ouro, Érica tava, né? E o que foi migrado, Érica, tá igualzinho, né, aquele legado, aqueles ícones antigos todos. Então, se for para padronizar, já envolve o, como é que eu posso dizer? E envolve esse novo também mesmo já na parte imediata. Entendeu o que eu

**Erika Miwa Takahama:** É, eu tô acho que sim. Eh,

**Luiz Morais:** falei?

**Erika Miwa Takahama:** eu tô esperando só a Rafa listar tudo que a gente falou naquela call e aí a partir disso, a gente cria tesques pra gente fazer a padronização.

**Luiz Morais:** Boa. O novo tá igualzinho aquele lá,

**Erika Miwa Takahama:** Uhum.

**Luiz Morais:** não foi?

**Erika Miwa Takahama:** Beleza.

**Luiz Morais:** Absol componente novo só meado mesmo ocupa a convidar

**Mateus Alcova:** Boa. Do meu lado, eu acho que encerrei as atividades, pessoal.

  
  

### **00:12:54**

  

**Mateus Alcova:** Eh, tem o upload de de documents, tá, na aba ali. Eu acho que, ô, Éric, o pessoal depois só comentou que seria legal eh filtrar os documentos pela pelo contexto aonde tá, sabe? por exemplo, aí só renderizar, você tá em renda, eh, só renderizar arquivos de renda, sabe? Ô, Érica.

**Erika Miwa Takahama:** Tá. Eh,

**Mateus Alcova:** Eh,

**Erika Miwa Takahama:** mas aí então não acho que funciona assim. Não funciona

**Mateus Alcova:** funciona. Eh, porque aí tem tudo, né? Tá listando tudo.

**Erika Miwa Takahama:** assim.

**Mateus Alcova:** É que o Luiz pegou um exemplo que tem dois arquivos só de identidade, né? Mas pode ter tudo aí, né? Eh, residência também e tudo mais.

**Erika Miwa Takahama:** Uhum.

**Mateus Alcova:** E e aí, Érica? Outra coisa também, você consegue ir lá no residência ali no upload, ô Luiz, qualquer um dos três.

**Luiz Morais:** Ah,

**Mateus Alcova:** Isso, vai em docs ali, clica em adicionar do doc. Eh, tá muito fora do layout, tá, Érica?

  
  

### **00:13:57**

  

**Mateus Alcova:** Porque foi a a I que fez ali de certa forma e a gente não tem o eu vi que você colocou o componente do novo design system, né, do Lemon Pie, certo?

**Erika Miwa Takahama:** Isso.

**Mateus Alcova:** Eu acho que a gente não tem isso lá no backoffice, tá? Aí eu tentei uma forma de o máximo chegar perto dele,

**Erika Miwa Takahama:** Да.

**Mateus Alcova:** do que já existia. Mas isso eh escolhe um arquivo aí, Luiz. Aí essa é a V1 que a gente tem por hora, tá bom? Tipo, não tem um um load ali e tal, mas tem a informação do nome do arquivo e um xizinho ali, pelo menos, tá?

**Erika Miwa Takahama:** Eh,

**Mateus Alcova:** Beleza.

**Erika Miwa Takahama:** mas posso pedir uma outra coisa rapidinho?

**Mateus Alcova:** Sim.

**Erika Miwa Takahama:** Eh, esse botão cancelar,

**Mateus Alcova:** Aham.

**Erika Miwa Takahama:** tem como a gente deixar ele eh, cadê?

**Mateus Alcova:** Sim. Eu não.

**Erika Miwa Takahama:** Mais escuro e sem essa borda.

**Mateus Alcova:** Sim.

**Erika Miwa Takahama:** Boa.

**Luiz Morais:** vermelho também.

**Mateus Alcova:** Aham.

**Erika Miwa Takahama:** Não, não precisa não.

  
  

### **00:14:45**

  

**Erika Miwa Takahama:** Eh, a gente tem um um terciário no MU que ele é mais escuro. A gente pode deixar ele mesmo.

**Mateus Alcova:** Ah, ele é terciário. Eu achava que ele é secundário.

**Erika Miwa Takahama:** Eu eu eu acho que é terciário.

**Mateus Alcova:** Putz, entendi.

**Erika Miwa Takahama:** Agora você falou, não tenho certeza. Deixa eu ver

**Mateus Alcova:** É que o outro ali mesmo eu tive que fazer na mão mesmo alteração.

**Erika Miwa Takahama:** aqui.

**Mateus Alcova:** Não tinha nenhum componente reutilizável, o adicionar ali, sabe? Eh, mas é possível sim.

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** Vou tentar encaixar aqui durante o dia.

**Erika Miwa Takahama:** tá. O adicionário tá falando é no próprio card de documentos, né?

**Mateus Alcova:** Isso. Se fecha aí,

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** Luiz, por favor.

**Erika Miwa Takahama:** tá.

**Mateus Alcova:** Eh, essa modal ali, aquele adicionário ali,

**Erika Miwa Takahama:** Ah, tá. É, acho que o notas,

**Mateus Alcova:** Erica,

**Erika Miwa Takahama:** eu acho que ele tinha esse esse esse mesmo botão assim, mas tá me parece parecido com das notas.

  
  

### **00:15:34**

  

**Erika Miwa Takahama:** Ah,

**Mateus Alcova:** beleza.

**Erika Miwa Takahama:** não é o texto tá um pouco mais claro a cor.

**Mateus Alcova:** Beleza. E aí, eh, pontos também, pessoal, essa tela aí, ela tem a permissão de document view, eu acho. É, a gente tem que est ligado nisso lá em Prod quando subir isso, talvez v realmente o analista vai ter essa permissão. Eh, e o botão é uma outra permissão que é o document edit daí, tá? Não fica aberto para para gerar o sub o doc, não.

**Luiz Morais:** Ele também não tem título, ó. Todas as outras tem título, ele tá sem título aqui,

**Mateus Alcova:** Como assim, Luiz? Deixa eu ver.

**Luiz Morais:** ó, o título aqui da

**Mateus Alcova:** Ah, tá. É que esse put essa tab é diferente porque ela vem lá do contexto de de documents mesmo.

**Luiz Morais:** tab.

**Mateus Alcova:** Eu só reutilizei ela. É, mas bom bom bom ponto.

**Luiz Morais:** Cliquei duas vezes. Mais alguma coisa?

**Mateus Alcova:** Não,

**Luiz Morais:** K.

**Mateus Alcova:** acho que do meu lado é isso aí, galera. Tô até atuando aqui no nos ajustes que a gente pegou ali na nos testes na experiência de de auto, tá?

  
  

### **00:16:58**

  

**Thiago Lobo Da Silva:** Boa. Ontem eu passei o ajuste ali do da tela de loading do do de documentos. Ã, corrigi ali o título e a barra de loading com tempo também. E ontem também peguei a tarefa de escrever a documentação de integração com com prov de renda, né? Tô usando o de residência que o a Kira fez como exemplo. Tô só revisando aqui o que a IA fez e verificando se bate com com que tá de fato o nosso código e logo devo mandar num grupo lá para vocês darem uma olhada também. Sem pedimentos, pessoal.

**Mateus Alcova:** อ

**Luiz Morais:** Boa. Pronto. dele. Eh, eu tenho um, na verdade é só para propagar a informação para todos vocês. Levantar a mão aqui, Guilherme falar

**Guilherme Malinski:** Não pode falar, Luiz.

**Luiz Morais:** logi. Pronto. O Gui ontem tava falando sobre a migração de biometria e documentoscopia digital eh, pro backoffice também. E eu já me antecipei, fiz uma pergunta lá no na dele de orquestrador sobre aquele ponto de se teria algum bloqueio eh em a gente migrar os componentes do backfice antes de migrar pro novo fluxo da política ainda com legado.

  
  

### **00:18:34**

  

**Luiz Morais:** Eles falaram que teria um pequeno retrabalho, mas não seria bloqueio, né? Na hora que a gente migrasse paraa nova política, eles teriam que fazer algum ajuda, uma uma mudançazinha lá no step do orquestrador, mas não teria problema a gente quiser migrar primeiro os componentes e depois a política. Então essa decisão aí já fica como estratégia mesmo já de de gerenciamento de demanda, não existe bloqueio técnico, tá? É só isso.

**Mateus Alcova:** Mas o Arelli tinha comentado liso também que é importante eh frisar que a questão, tipo,

**Luiz Morais:** aqui.

**Mateus Alcova:** o consultor ele não vai analisar uma biometria e vai tipo aprovar isso, sabe? Porque pode possa ser que dê fraude isso, né? Eu não sei a ideia.

**Guilherme Malinski:** é que é que na verdade tem uma um step da biometria que eu tô tentando negociar lá com o time de risco que ele devolve um grzone que esse grezone quem toma decisão é o time de formalização mesmo, sabe?

**Mateus Alcova:** Ah, tá. É voltado para esse caso de uso,

**Guilherme Malinski:** E aí isso tem até uma greyzone que ela tem dois retornos,

**Mateus Alcova:** né? Entendi agora.

  
  

### **00:19:42**

  

**Guilherme Malinski:** um é analisar e o outro é um eh exceder o máximo de tentativas e invalides lá.

**Henrique Luiz Sousa:** Так.

**Mateus Alcova:** Boa.

**Guilherme Malinski:** Esse analisar que eles devolvem é porque não, eles não querem pedir pro cara tentar novamente e aí tem que cair para um analista aqui de formalização, visualizar a face e tomar uma decisão, sabe? E aí eu eu tentei negociar lá para ver se dava para automatizar esse fluxo e mandar o cara tentar de novo, que é o melhor cenário pra gente, né? Que daí já automatiza touda a esteira. Mas aí eu tô tô aguardando ali ainda para ver se a gente pode fazer isso, principalmente paraa nova esteira ali, tá? Mas de qualquer forma vai ter outro fluxo que é o seguinte, imagina que o cliente ele eh alguns clientes, né, façam uma biometria e sei lá, Será é o único, cai fora ali, não tá funcionando, né? Eh, eu acho que tinha que minimamente ter uma tarefa lá mesmo, sabe, para poder esperar esse esse cenário, no caso que a fornecedora caiu ali, a integração não tá funcionando, enfim. E aí pelo menos a gente tem a ciência do que que tá parado ali, sabe? Isso já na mão dos analistas ali, eu entendo que eles não seguiriam mesmo com a análise de todos daí, né?

  
  

### **00:20:44**

  

**Guilherme Malinski:** Porque daí não passaria pela Serasa nem pela Único, mas eles já teriam uma breve noção ali do que que tá travando ali a esteira de atividades deles, né? Então a biometria tá caindo muita biometria lá deu algum problema, com certeza já fica fácil até de alertar pra gente. Documentoscopia já é um cenário diferente, né? documentoscopia. Às vezes a API pode ter dado um, sei lá, um time out ali de algum BO ali, ela não tá funcionando. Eles conseguem subir manualmente esse documento lá pela Serasa para poder validar também, sabe? Então, pro de documentoscopia é legal ter a tarefa também, sabe? Então, eh, foi bom, Luiz, ter feito esse já ter adiantado para perguntar. Eh, já que o esforço é pequeno, eu acharia legal a gente já puxar, tá, também para fazer de documentoscopia e biometria lá no backoffice, tá? para depois que a gente

**Luiz Morais:** Agora, detalhe, eu sei que o pessoal levantou a mão, o esforço seria pequeno eh para de retrabalho,

**Guilherme Malinski:** separar.

**Luiz Morais:** caso a gente faça a migração no backfice, antes de migrar o fluxo eh da política pro novo fluxo.

  
  

### **00:21:46**

  

**Luiz Morais:** O trabalho pequeno seria esse, viu?

**Guilherme Malinski:** Sim.

**Luiz Morais:** O trabalho de migrar pro backoffice nós ainda precisamos estimar, mas como até já tem uma base, inclusive foi o Mateus que fez lá um um módulo de trust, já facilita muita coisa as consultas, então não seria algo também eh trabalhoso.

**Guilherme Malinski:** Então, boa. Eh, é isso, tá? Eh, eu eu priorizo, eu quero priorizar essa esse tema, tá? Pra gente fazer, até para ele não virar um blocker lá, uma vez que eles liberam a esteira e dê muito grezone, vamos supor, para documentoscopia e biometria, a gente não tem o que fazer e não tem a visão, né? Não dá para automatizar tudo lá pela política para fazer um um reenvio, né? Fala aí,

**Gustavo Akira Uekita:** Eh, então, eh, eu quero só tirar algumas dúvidas,

**Guilherme Malinski:** Go.

**Gustavo Akira Uekita:** porque essa migração tem alguns pontos. Ã, primeira coisa, qual seria o trigger dessa dessa, da gente adicionar o backoffice, por exemplo? Porque assim, atualmente a gente tem uma política única, certo?

**Guilherme Malinski:** Certo,

**Gustavo Akira Uekita:** É a política de contrato.

  
  

### **00:22:48**

  

**Gustavo Akira Uekita:** A política de contrato,

**Guilherme Malinski:** certo.

**Gustavo Akira Uekita:** ela devolve um resultado geral, certo?

**Guilherme Malinski:** Ah, é, fodeu. Entendi.

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** A gente teria que consultar separado pelo critério.

**Gustavo Akira Uekita:** então a gente teria que consultar separado pelo critério.

**Guilherme Malinski:** Isso não existe

**Gustavo Akira Uekita:** Não sei se volta no output, a gente poderia checar se volta,

**Guilherme Malinski:** hoje.

**Gustavo Akira Uekita:** tá? Mas isso não é garantido, né? Então a gente teria que analisar isso primeiro, porque se não tiver no output, a gente vai ter que mudar ou mudar o retorno da política, né, para devolver esse output, tipo biometrix grejone ou ou documento documentóscope de greon. Aí a gente poderia sim pegar o resultado da política, verificar o output e aí a gente poderia fazer esse essa parte, mas sem isso ia ser bem

**Guilherme Malinski:** É, não

**Luiz Morais:** Ficou legal essa essa ideia que você falou aí,

**Gustavo Akira Uekita:** difícil.

**Luiz Morais:** ó, querida, porque aí muda muito pouca coisa no fluxo. o que já recebe na frente já tá lidando com isso.

**Guilherme Malinski:** é?

  
  

### **00:23:35**

  

**Gustavo Akira Uekita:** Sim. Aí, mas aí a gente teria que, mas a gente teria que fazer essa mudança na política se realmente não tivesse, né? Então, a gente tem que verificar esses pontos, né? Tomara que tenha. Aí a gente faz menos trabalho. Segundo, a tarefa de backoffice seria em relação a eh não,

**Guilherme Malinski:** Eu

**Gustavo Akira Uekita:** a gente tá migrando documentos coopia digital que eu entendi. Então, também eh, porque aí seria uma parte só de benefícios, mas se for o documento de copia manager, beleza, a gente vai, a gente teria que migrar de qualquer forma.

**Guilherme Malinski:** acho que misturou um pouco o assunto.

**Henrique Luiz Sousa:** Eh, eu eu também acho que misturou. Eh, quando a gente fala migrando, a gente tá falando que a gente vai criar um registro ali em decisões assistidas, né, para para atuar.

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** Vai, né?

**Gustavo Akira Uekita:** A,

**Henrique Luiz Sousa:** Acho que vamos só trocar esse termo, né? né? A gente tá começando a adicionar lá no backoffice. Isso.

**Gustavo Akira Uekita:** beleza.

**Henrique Luiz Sousa:** Eh, estamos falando de documentoscopia manager aqui.

  
  

### **00:24:37**

  

**Henrique Luiz Sousa:** Eh, hoje a documentoscopia digital e benefícios não utiliza esse essa estrutura. Então, não faz sentido a gente olhar para isso. O dia que benefícios passar eh para essa esteira, aí sim a gente vai ter que ter um um trabalho em cima disso também, caso eh as coisas sigam como é hoje, né?

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Boa. Mas vamos quebrar, vamos só o que precisa agora para pra

**Gustavo Akira Uekita:** Ah,

**Henrique Luiz Sousa:** esteira.

**Gustavo Akira Uekita:** e temos um segundo ponto que é a gente teria que modificar a parte do step de automatic, né, lá da parte de orquestrador para ele verif ou a gente teria que mudar automatic para grezone, né, por causa que o automatic atual, né, de documentos copia manager, né, pelo menos de documentos não estruturados, né, ele verifica tanta o resultado da política quanto o resultado do ele só verifica o resultado da política, né? Porque hoje o que que acontece lá na automatic de documentos não estruturados, né, que é a parte lá do orquestrador, ele tá olhando para o resultado do execute policy depois do automatic do nosso da nossa análise. Aí teria que ver se a gente vai considerar isso, o automatic vai ser isso mesmo e a gente mantém o mesmo padrão.

  
  

### **00:25:58**

  

**Gustavo Akira Uekita:** Eu acho que sim. Só que

**Luiz Morais:** Se a gente mandar Greyzone, provavelmente vai ser a mesma coisa.

**Gustavo Akira Uekita:** aí

**Luiz Morais:** Esse automático, pessoal, é algo que acontece no antes de criar a decisão assistida. Se a gente fizer essa mudança aí na política para da Grezone,

**Gustavo Akira Uekita:** exato.

**Luiz Morais:** eu acho que faz sentido para ele seguir, porque acaba sendo um padrão, né?

**Gustavo Akira Uekita:** Uhum. Eh, minha único, meu único medo é que hora eles chamam política de contrato, porque eu tô pensando no processo data, né, que eles têm um processo em data lá que ele fica esperando o Mas é só de cliente, né? Então eu acho que não vai ter nenhum impacto. É, não, não, não é só de cliente,

**Mateus Alcova:** No,

**Gustavo Akira Uekita:** não

**Luiz Morais:** Será que se a gente emigrar logo a política pro fluxo novo batenense police e tudo já

**Gustavo Akira Uekita:** é?

**Mateus Alcova:** no.

**Luiz Morais:** facilita essa questão aí? Porque aí

**Gustavo Akira Uekita:** É que não tem, é que não tem política separada, né? Esse é o problema. Se tivesse já as políticas separadas, a gente já podia migrar tudo de uma vez,

  
  

### **00:26:40**

  

**Luiz Morais:** nós

**Gustavo Akira Uekita:** a gente coloca no novo padrão. Mas como eu não tenho a política separada, chamar política contrato antes, eu acho que não é tão vantajoso, né? Ela faz um monte de outras verificações. Que que você acha, Mat? Acho que tem mais contexto do

**Mateus Alcova:** Ah, processando a processando dados ali, cara,

**Gustavo Akira Uekita:** processo?

**Mateus Alcova:** basicamente ela aguarda eh algum step customer ficar pending, tipo, eh, nessa essas etapas daí,

**Gustavo Akira Uekita:** Hum.

**Mateus Alcova:** então ela aguarda basicamente as políticas e executarem,

**Henrique Luiz Sousa:** Так.

**Mateus Alcova:** né,

**Gustavo Akira Uekita:** Hum.

**Mateus Alcova:** e o workflow andar,

**Gustavo Akira Uekita:** Beleza?

**Mateus Alcova:** entendeu?

**Gustavo Akira Uekita:** Então e basicamente ele espera qualquer coisa, se fosse automatique de back, só de back end, ele esperaria para caso tivesse um customer.

**Mateus Alcova:** Isso.

**Gustavo Akira Uekita:** Beleza?

**Mateus Alcova:** Aham. Por exemplo,

**Gustavo Akira Uekita:** Eu acho que não tem

**Mateus Alcova:** aqui agora no meu end to end, né?

**Gustavo Akira Uekita:** problema.

**Mateus Alcova:** Eh, eu tô precisando ir até o backoffice e aprovar as análises pro pro LD andar, entendeu?

  
  

### **00:27:41**

  

**Mateus Alcova:** Em tempo de 1 minuto.

**Gustavo Akira Uekita:** Hum.

**Mateus Alcova:** Aí eu faço isso rapidinho,

**Luiz Morais:** Eu

**Mateus Alcova:** aí ele vai para contrato, entendeu? Eh,

**Gustavo Akira Uekita:** Ah, contrato é depois.

**Mateus Alcova:** isso. Contrato é a última etapa.

**Luiz Morais:** ia depois do decisão assistida,

**Mateus Alcova:** Contrato é a última etapa. Decisões assistidas.

**Luiz Morais:** você falou que vai no backofice,

**Mateus Alcova:** Sim, sim,

**Luiz Morais:** aprova, então contrata depois de decisão

**Mateus Alcova:** sim. Depois, depois o usuário tem que,

**Luiz Morais:** assistida.

**Mateus Alcova:** é uma regra, eu acho que o Vini comentou que os eh para criar o contrato precisa tá o a renda, a residência, tudo eh tudo análise aprovada, né? A política dá aprovado isso.

**Luiz Morais:** Então nós não precisamos consultar a política de contrato para poder mandar pro BFS, né, já que isso vai ser depois para dar os novos

**Gustavo Akira Uekita:** Mas aí a gente, mas aí a gente teria que considerar o resultado da NADES, então porque a gente não teria nenhuma política sendo executada antes, né, se a gente não tivesse políticas separadas, né, como é o caso que a gente tem hoje.

  
  

### **00:28:38**

  

**Gustavo Akira Uekita:** Eh, porque a política, o que que acontece? a gente só tem uma política que é a política de contrato para caso de biometria, documentoscopia manager no momento. Eh, se a gente não tem a execução da política de contrato, a gente não tem nenhuma política para essas duas essas duas etapas. a gente teria que considerar

**Luiz Morais:** Seria só baseado o erro, como o Gui falou. Gui falou que, tipo, se a pessoa tiver tentando muito, exceder deu o número máximo de tentativas,

**Gustavo Akira Uekita:** ou

**Luiz Morais:** já mandaria pro

**Guilherme Malinski:** É que isso daí é um resultado de Goney,

**Luiz Morais:** backs?

**Guilherme Malinski:** cara. Isso daí já vem nesse resultado da política de contrato. A gente teria que entender esse resultado para fazer isso, entendeu? Mas uma vez que a gente separa as políticas, isso fica mais fácil de fazer, porque daí já tá do nosso lado, né?

**Gustavo Akira Uekita:** isso.

**Guilherme Malinski:** Aí não precisa esperar o cliente passar por todo o fluxo, rodar a política de contrato, ter o resultado da documentoscopia para aí sim eu criar uma tarefa, né? Tá? Eu vou tentar alinhar isso daí com a Tati lá e com o Renan para ver se pelo menos para documentoscopia e biometria, uma vez que dá Gone, eles já fazem um fallback pra esteira antiga, pra gente prever esse ajuste depois que a gente separar as políticas,

  
  

### **00:29:43**

  

**Guilherme Malinski:** tá? Eu acho que vai ficar mais fácil.

**Henrique Luiz Sousa:** Boa. Ô, ô, Gui, vamos já puxar essa separação. Eu tô tô com a com o calendário aqui aberto para marcar um papo com o

**Guilherme Malinski:** Bora.

**Henrique Luiz Sousa:** pessoal lá de fraude e de motores pra gente já falar dessa separação. A gente já puxa isso e logo em seguida a gente traz documentos lá também, decisões

**Guilherme Malinski:** Beleza, bora.

**Henrique Luiz Sousa:** assistidas.

**Guilherme Malinski:** Sim, eu já vou, enquanto isso, eu já vou marcando aqui com a Tati hoje a agenda e com o Renan para poder alinhar esse ponto,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** tá? do documentoscopia e biometria, uma vez que ele dá um um

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** grzone ali na política, ele fazer um fallback paraa esteira antiga para não precisar tratar na nova arquitetura, dado que são poucos leads, né, e são poucos os casos que já caem no Gorzone hoje, a gente já conseguiu tratar bastante no antigo Auto equity e aí mexer em experiência, né, falando mais assim, eh, eu acho que não vai ter tanto impacto, tá? Daí eu Aí dá para dar uma segurada em uma ou duas semanas ali pra gente adaptar o que precisa aqui.

  
  

### **00:30:50**

  

**Henrique Luiz Sousa:** Beleza, beleza. Já eu acabei de mandar o invite para terça-feira,

**Gustavo Akira Uekita:** О.

**Henrique Luiz Sousa:** a gente já começa esse assunto também. O o Vitinho comentou que não era muito demorado para fazer a separação. Então, acho que a gente consegue endereçar isso e já logo em seguida puxar o o a parte de backoffice. Eh, mas antes disso, acho que é importante a gente concluir aquela migração que a gente tava fazendo, né, de biometria e documentoscopia para CJ

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** Wid.

**Guilherme Malinski:** Eu eu previ ela aqui para Q3, tá? Pra gente já puxar assim que a gente finalizasse a documentos a decisão existida do biometria e documentoscopia.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Mas como a gente vai precisar separar as políticas primeiro, eu acho que já dá para priorizar. Ele tá aí, Luiz. E acho que era o Luiz e o Thiago que estavam tocando. Uma vez que vocês terminam as tarefas que já tava em andamento ali, a gente já pode voltar a olhar para as pendentes ali desses itens, tá? De eh migrar biometria e documentoscopia lá pro CJ Widits, tá?

  
  

### **00:31:45**

  

**Guilherme Malinski:** Eu acho que já tava bem andado lá.

**Luiz Morais:** Boa.

**Guilherme Malinski:** Faltava só testing stage, pelo que vocês comentaram

**Luiz Morais:** Não, só em produção agora.

**Guilherme Malinski:** lá.

**Luiz Morais:** Só falta teste em produção, dashboard e

**Guilherme Malinski:** Boa. Perfeito. Então, a gente pode puxar esse daí, tá? Pra gente não ficar sem sem essas tesques aí da separação por enquanto.

**Luiz Morais:** documentação.

**Guilherme Malinski:** Beleza?

**Henrique Luiz Sousa:** Boa. A gente tem planning na semana que vem, né? Será que vale a gente adiantar para segunda-feira planning pra gente já falar um pouquinho

**Guilherme Malinski:** Pode ser. Uhum.

**Henrique Luiz Sousa:** sobre o que a gente tem que fazer?

**Guilherme Malinski:** Perfeito. Eu mudo aqui ou você muda aí?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Eu tenho permissão para mudar.

**Henrique Luiz Sousa:** Tá, vamos vamos puxar a planing no horário da daily de

**Guilherme Malinski:** Só uma dúvida.

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** segunda.

**Gustavo Akira Uekita:** Pode ser.

**Guilherme Malinski:** Pode ser tranquilo para mim também.

**Henrique Luiz Sousa:** Boa. Boa. Então, já puxei aqui.

**Guilherme Malinski:** Beleza. Maravilha. Fechou.

**Henrique Luiz Sousa:** Fechado.

**Mateus Alcova:** Valeu,

**Henrique Luiz Sousa:** Então,

**Mateus Alcova:** pessoal.

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** valeu,

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** galera. Vou paraa outra lá.

**Luiz Morais:** Valeu,

**Mateus Alcova:** Próximo.

**Luiz Morais:** pessoal. Até mais.

**Henrique Luiz Sousa:** Valeu,

**Luiz Morais:** Да.

**Gustavo Akira Uekita:** Mais

**Henrique Luiz Sousa:** mais.

  
  

### **A transcrição foi encerrada após 00:32:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr