# **ð Observações**  

 jul. 7, 2026

## **Aurelio / Renato**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com)

Anexos [Aurelio / Renato](https://calendar.google.com/calendar/event?eid=NGc5Mm5tcHFsamtmZDRjaDBscDFxbGd0Zm5fMjAyNjA3MDdUMTEzMDAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?usp=drive_web&tab=t.x7wmfyiu1764) 

  
  

### **Resumo**

Reunião de alinhamento técnico debateu a implementação do DataDog e a viabilidade da migração Person V2.  
  
**Configuração DataDog e feedback**  
Decidiu-se pela adoção de manifestos para configuração do DataDog visando unificação do desenvolvimento. A equipe confirmou a redução na dependência de revisões externas para fluxos de trabalho.  
  
**Análise da Person V2**  
A migração para Person V2 apresenta desafios técnicos devido à necessidade de tokens de autenticação. A sincronização de dados deve ocorrer em etapas específicas da esteira de crédito para otimizar processamento.  
  
**Segurança e permissões**  
Discutiu-se a necessidade de permissões granulares para que processos de background atualizem dados sensíveis na Person V2. A equipe priorizará a segurança para evitar inconsistências nos ativos da aplicação.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Agendar feedback: Marcar reuniao para feedback de avaliacao de desempenho na semana que vem.
  - \[Aurelio Saraiva\] Preparar feedback: Refletir sobre os pontos de feedback do ano e preparar estrutura para a conversa de avaliacao de desempenho.
  - \[Renato Filippelli\] Consolidar planos: Consolidar informacoes sobre a atualizacao da Person V2 e desenhar planos de abordagem para a equipe.
  - \[Renato Filippelli\] Investigar beneficios: Investigar o backend do modulo de beneficios para identificar a existencia de atualizacoes de dados de Person.
  - \[Renato Filippelli\] Mapear processos: Mapear processos de background que realizam escrita de dados de Person para avaliar a necessidade de novas excecoes de permissao.

  
  

### **Detalhes**

  - **Configuração do DataDog via Manifestos**: Renato Filippelli e Aurelio Saraiva discutiram a possibilidade de adotar a configuração do DataDog via manifestos, o que permitiria manter os monitores no repositório em vez de ficarem restritos ao console. Aurelio Saraiva manifestou preocupações sobre a necessidade de utilizar Kubernetes para esse fim, o que poderia fugir do padrão estabelecido e resultar em configurações do tipo "freestyle" sem uma padronização clara. Renato Filippelli esclareceu que o time de "Dev Experience" já previu o uso de definições de recursos (CRDs) para unificar o CD e que a implementação visa facilitar futuras migrações ([00:00:59](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.hc0fs6fnkv76)).
  - **Agendamento de Reunião de Feedback**: Renato Filippelli solicitou um momento com Aurelio Saraiva para discutir a avaliação de desempenho anual, buscando feedback sobre o trabalho desenvolvido, pontos de melhoria e possíveis focos de atuação ([00:01:57](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.h9z1bsgsfjzh)). Aurelio Saraiva aceitou o pedido e, após uma breve conversa, concordaram em marcar a reunião para o dia seguinte, com Aurelio Saraiva enviando o convite para a agenda de Renato Filippelli ([00:03:05](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.simetqodoznr)).
  - **Feedback sobre Fluxos de Trabalho e Autonomia**: Renato Filippelli abordou o fluxo de trabalho da equipe, observando que a dependência das definições de Aurelio Saraiva tem diminuído, pois o time tem buscado validar abordagens internamente antes de solicitar uma revisão final. Aurelio Saraiva concordou com a avaliação, destacando que o time tem conseguido caminhar bem e que sua intervenção ocorre principalmente quando percebe que a direção precisa ser repensada, reconhecendo que, muitas vezes, não há tempo hábil para desenhar e estruturar toda a solução antes do início do desenvolvimento ([00:04:08](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.h1ldv8y4azp2)).
  - **Avaliação da Migração para Person V2 no Fluxo de Auto Equity**: Renato Filippelli consultou Aurelio Saraiva sobre a viabilidade de utilizar a "Person V2" no fluxo de "Auto Equity" para alinhar as entregas de operações assistidas e edições de propostas ([00:05:27](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.q430p8gndokj)). Aurelio Saraiva explicou que a migração apresenta desafios técnicos, pois a escrita na Person V2 exige um token de cliente. Isso implica que, em fluxos onde os dados são preenchidos em um "lead form" sem autenticação, seria necessário recuperar e salvar novamente esses dados após o login do usuário, além de garantir que a "Loan Application" (LAP) esteja sincronizada com a versão correta da Person para evitar inconsistências contratuais ([00:06:54](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.gkiny474fakf)).
  - **Riscos de Inconsistência e Volumetria de Dados**: Aurelio Saraiva detalhou que, embora a V2 ofereça maior segurança contra a perda de informações em comparação à V1, ainda existe o risco de inconsistências se os dados da proposta forem atualizados sem o devido controle de versão ([00:08:08](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.rmuol06e3cat)). Contudo, Aurelio Saraiva avaliou que a probabilidade de um cliente editar dados simultaneamente em diferentes pontos do ecossistema é baixa ([00:09:34](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.9bxzwucbqkwt)). Foi reforçado que, ao contrário da V1, a V2 exige atualizações atômicas para sub-recursos (como endereço e renda), o que impede que informações sejam apagadas acidentalmente ao se enviar um objeto vazio ([00:10:51](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.9vmj6bcetvj6)).
  - **Automação e Sincronização na Esteira de Crédito**: Aurelio Saraiva propôs que, em vez de escutar eventos de alteração na Person — o que geraria um volume excessivo de processamento e consultas ao banco de dados —, a sincronização dos dados deveria ocorrer em pontos específicos do avanço de etapa ("step") na esteira de crédito ([00:11:47](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.5b2uqbxd06lo)) ([00:15:21](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.1yz0pwyklo78)). Eles discutiram que é necessário filtrar apenas propostas ativas e que a lógica de expiração, atualmente baseada na data de expiração da proposta, talvez deva ser movida para o componente de Pricing, visto que as taxas de juros e o custo do dinheiro são variáveis temporais ([00:12:57](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.rsswjc49z6um)).
  - **Estratégias de Implementação e Desafios de Autenticação**: Renato Filippelli e Aurelio Saraiva ponderaram se devem migrar para a V2 ou manter a V1 com um processo de merge de dados. Aurelio Saraiva sugeriu que a V2 reduz a complexidade a longo prazo, mas ressaltou a necessidade de atenção especial para cenários como o "Auto Fim", onde não há um cliente autenticado no início do processo e a identificação ocorre apenas na assinatura do contrato ([00:16:49](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.ka4vpdj8bj39)). Nesses casos, o uso da V1 pode ainda ser necessário ([00:18:17](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.5hq4ginew4sw)).
  - **Segurança e Permissões de Escrita em Background**: Renato Filippelli e Aurelio Saraiva discutiram a necessidade de exceções para permitir que processos de segundo plano (background workers) escrevam na Person V2 ([00:20:58](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.iver1saicqmb)). Aurelio Saraiva revisou os serviços atuais com permissão de escrita (como "Account" e "Loan Service") e concluiu que as permissões precisam ser mais granulares ([00:22:20](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.6mabu5v3knw0)). O objetivo é permitir que processos de background atualizem campos específicos, como data de nascimento, sem ter permissão total para alterar o nome ou outros dados sensíveis, garantindo maior segurança ([00:26:05](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.jzflvfhzkhg0)).
  - **Próximos Passos e Planejamento**: Aurelio Saraiva reforçou que a lógica de atualização deve contemplar não apenas a Person, mas também a sincronização de "Assets" na "Loan Application" ([00:24:57](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.d9ja1pdxozjd)). Renato Filippelli se comprometeu a consolidar essas informações, investigar os cenários de atualização de dados no "Auto Equity" e apresentar um plano de ação para discussão com a equipe na segunda-feira, incluindo a definição sobre o uso da V2 e a implementação de permissões granulares para os serviços de background ([00:20:58](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.iver1saicqmb)) ([00:26:05](https://docs.google.com/document/d/19faDILlD5THnCvZatk1h4iR30ZSiIKCnqZnHx4zOuys/edit?ouid=108913238464406425154#heading=h.jzflvfhzkhg0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=0h2OS3RjAbghWmw9k69KDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **Aurelio / Renato - Transcrição**

### **00:00:00**

  

**Aurelio Saraiva:** não tinha visto aquela configuração ali ainda.

**Renato Filippelli:** Eu é, o pessoal de foundation liberou um nucliditas a gente fazer uma configuração via manifesta,

**Aurelio Saraiva:** Tio

**Renato Filippelli:** sabe, para ficar tudo no repositório. Então os os monitores a gente consegue deixar tudo no rep. Até facilita paraa migração caso a gente mude dog para outro lugar, né? Não fica tudo no console.

**Aurelio Saraiva:** tá, entendi. Não sabia disso aí não. Eu talvez eu até perder esta mensagem.

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Aí eu falei: "Ah, nem sei como é que essa configuração aqui funciona. Não faço nem

**Renato Filippelli:** No data dog você consegue exportar para um manifesto,

**Aurelio Saraiva:** ideia.

**Renato Filippelli:** né? Todos os alertas, tudo isso aí. Da mesma forma a gente consegue criar e acredita, sabe?

**Aurelio Saraiva:** É, mas não tava sabendo. Mas legal, mas o ruim é que foge tu padrão creditas ali,

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** aí acaba tendo que usar o cubernet, né?

**Renato Filippelli:** Sim, tem umas configurações a mais, mas a gente não coloca comando de cubernetes não.

  
  

### **00:00:59**

  

**Renato Filippelli:** O clites abstrai

**Aurelio Saraiva:** É, não, mas eh quando você muda lá para K,

**Renato Filippelli:** ainda.

**Aurelio Saraiva:** ele muda o processo de construção do deploy,

**Renato Filippelli:** Ah,

**Aurelio Saraiva:** entendeu?

**Renato Filippelli:** entendi.

**Aurelio Saraiva:** Que aí você coloca eh obrigatoriamente precisa de aquele arquivo cubernet.

**Renato Filippelli:** Hum,

**Aurelio Saraiva:** Sabe quando você usa ele, né?

**Renato Filippelli:** entendi.

**Aurelio Saraiva:** É, você tá indo pra configuração freestyle,

**Renato Filippelli:** Entendi.

**Aurelio Saraiva:** né,

**Renato Filippelli:** Você abre, abre portas,

**Aurelio Saraiva:** praticamente.

**Renato Filippelli:** né, para, para configurações de

**Aurelio Saraiva:** Isso, isso aí que aí aí começar eh aí cada um implementa do seu jeito,

**Renato Filippelli:** cubernetes.

**Aurelio Saraiva:** porque aí é um eh existe n formas de fazer a mesma coisa,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** né? Você não consegue meio que definir um enforcement de patronização, né?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Não, mas beleza.

**Renato Filippelli:** O Edu tinha já colocou isso no Dev Experience também pra parte de cotlin.

**Aurelio Saraiva:** Eu

**Renato Filippelli:** Então a unificação ali do CD já tá prevendo meio que o uso disso desses CRDs também.

  
  

### **00:01:57**

  

**Aurelio Saraiva:** Ah,

**Renato Filippelli:** CDR,

**Aurelio Saraiva:** tá legal.

**Renato Filippelli:** CRD não sei a se certo. Não é o arquivo de configuração do Data Dog.

**Aurelio Saraiva:** Se

**Renato Filippelli:** Tem um, deixa eu ver qual que é o termom research definition. Essa é essa é a sigla do para essa configuração. Beleza? Eh, cara, eu queria trocar uma ideia com você. Eh, bom, tá chegando a avaliação, né? Eh, eu queria um feedback seu, um pouco do que a gente passou nesse ano, de até de pontos a melhorar, o que que tá indo bem, o que que você enxerga eh possíveis mais foco em alguma coisa? Queria ouvir um pouco de você. Desculpa te não te preparado,

**Aurelio Saraiva:** Aham. É, podia ter mandado uma mensagenzinha,

**Renato Filippelli:** pô.

**Aurelio Saraiva:** né?

**Renato Filippelli:** Foi mal,

**Aurelio Saraiva:** Só vem vem preparado,

**Renato Filippelli:** mas se quiser a gente marca outra só para isso.

**Aurelio Saraiva:** vem preparado aí com a tiraria.

**Renato Filippelli:** Mas se quiser a gente, eu marco outra para isso na semana que vem.

  
  

### **00:03:05**

  

**Renato Filippelli:** Não tem problema.

**Aurelio Saraiva:** Não, não, tranquilo.

**Renato Filippelli:** Desculpa.

**Aurelio Saraiva:** Eh, não, tem que pensar. Eu sem querer pensar agora. Quer marcar para amanhã já?

**Renato Filippelli:** Boa. Eu marco amanhã. Pode deixar.

**Aurelio Saraiva:** Deixa eu ver aqui. Ah, deixa eu ver, Renato. Ah, mas depois tall se você quiser do T

**Renato Filippelli:** Depois o quê?

**Aurelio Saraiva:** hall.

**Renato Filippelli:** Beleza.

**Aurelio Saraiva:** Te mandei ali te mandei o

**Renato Filippelli:** Ah,

**Aurelio Saraiva:** invit.

**Renato Filippelli:** boa.

**Aurelio Saraiva:** Ah, eu dou uma pensada aqui,

**Renato Filippelli:** Beleza.

**Aurelio Saraiva:** dar uma

**Renato Filippelli:** E não, desculpa,

**Aurelio Saraiva:** estuturada.

**Renato Filippelli:** eu falando alto, eu falei: "Pô, sacanagem, nem avisei

**Aurelio Saraiva:** Ah,

**Renato Filippelli:** o

**Aurelio Saraiva:** tranquilo. Agora, aproveitando assim, você poderia me dar feedback aí assim também de última hora.

**Renato Filippelli:** tá. Ah, eu tenho algumas, mas eu já te falei já.

  
  

### **00:04:08**

  

**Renato Filippelli:** Mas você falou eh é assim, né? A gente,

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** eu vejo uma camada, uma camada de prínciparia a gente, tiraria um pouco da sobrecarga que tem você e a nossa dependência eh das das definições que a gente acaba entendendo que deveria ser ser sua assim, mas isso acho que melhorou de um tempo para cá. O Mação tá participando mais também. Eh, mas a gente tá definindo e e o que você traz pra gente é, pessoal, decidem aí antes de de ter um bloque, né? Avalinem as opções e já tentam ir para uma abordagem que a gente valida no final, só não sem uma dependência muito

**Aurelio Saraiva:** É,

**Renato Filippelli:** forte.

**Aurelio Saraiva:** então aí eu eh acho que o pessoal consegue no geral vocês conseguem andar bem, sabe? Geralmente, cara, eu acabo entrando quando eu vejo que tá indo para uma direção,

**Renato Filippelli:** Вот

**Aurelio Saraiva:** eh, que não faz muito sentido, sabe? Que precisa ser repensada, né? Mas é é difícil porque no geral, cara, eh cara, em geral não assim não dá tempo de desenhar e estuperar tudo. Tem que ir desenvolvendo e planejando as coisas enquanto tá sendo construída.

  
  

### **00:05:27**

  

**Renato Filippelli:** Sim. Boa. Queria aproveitar esses minutinhos pra gente trocar uma ideia sobre atualização de person no no fluxo de auto equity, né?

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** Isso também um pouco lincado ali que a gente vai liberar em operações assistidas ou até na edição da LAAP alguns dados de da pessoa e a gente fazer fazer o sy na low application, né? Eh, aí uma pergunta que eu troquei uma ideia com Zanon, né, eh,

**Aurelio Saraiva:** Угу.

**Renato Filippelli:** semana passada e ele falou: "Por que que a gente não tá usando Person V2 assim?" Eh, a gente sabe que tem eh

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** tem resistência de a gente antecipar validações ali na jornada, mas talvez não vale a pena a gente tentar voltar o foco em cima disso, em vez de fazer alguma coisa mais sistêmica para resolver esse problema. Aí, trazendo essa provocação aqui para nós, eh, na prática, o usuário que tá sendo criado em acquisition, ele faz o login ali também quando ele continua a proposta dentro do lead form. Eh, nesse momento a gente não poderia assumir uma pers V2 no nosso fluxo.

**Aurelio Saraiva:** Uhum. Eh, sim e não. Tá.

  
  

### **00:06:54**

  

**Aurelio Saraiva:** Eh, deixa eu estruturar o o ponto o ponto da pers V2 é que a gente teria que mudar uma série de de implementações ali, tá? Por quê? Para eu escrever na person, eu preciso do token do cliente, tá? Ou seja, eh, aquisition e tá armazenando uma série de informações. Aí chega no determinado ponto do fluxo, tá? E a pessoa faz login, né? E eu tenho um token, só que os dados que a pessoa já preencheu no formulário, eles já foram persistidos no le de forma, tá? Aí o que que acontece para eu conseguir persistir isso aí? Eu tenho que trazer esses dados de volta pra camada talvez do BFF, tá? E devolver para personando o token do cliente. Eu tenho que fazer um caminho de assim, eu tenho que, porque assim, eu tô armazenando tudo no local ali assim que é inválido, sabe? Ou seja, com uma com sem toque. E aí, de repente no determinado ponto eu vou ter que resgatar todos os dados e salvar eles novamente, tá?

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** Porque eu eu ainda preciso do token do cliente para fazer esse processo, tá?

  
  

### **00:08:08**

  

**Aurelio Saraiva:** Esse é um ponto. Eh, o outro ponto é que mesmo que eu use a V2, isso não resolve o problema de versionamento de PA na LAP, tá? Porque assim, são dois problemas diferentes. Um é eu usar a peça V2 como fonte da verdade, né? E aí eu tenho de certa forma uma pessoa canônica ali, tá? Eh, e o outro é que a a LAP ela precisa conhecer qual que é a versão da parça que ela foi ajustada. E se e se eu atualizar a a LAP, automaticamente, toda vez que eu acontecer uma uma mudança nos dados da Personal, uma nova version, né, eh eu posso ter problemas de inconsistências aí. Por quê? Eh, porque os dados que eu usei para validar o contrato, né, no momento, pode não ser o mesmo depois da assinatura do contrato.

**Renato Filippelli:** Uhum. Pode per informação ali no meio, dependendo da

**Aurelio Saraiva:** Isso. Eu acho que perder informação na V2 é mais difícil,

**Renato Filippelli:** jornada.

**Aurelio Saraiva:** tá? É, é, é mais difícil de perder informação no V2. assim, eh, é um cenário um pouco, é, de certa forma é até difícil assim, sabe?

  
  

### **00:09:34**

  

**Aurelio Saraiva:** Não é tão tão tão comum, né? Mas eh existe o existe o risco,

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** mas eh me escutando agora e falando, talvez não vale a pena por risco. Quer dizer, talvez não, que na verdade assim,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** talvez vha a pena o risco por pelo fato de que probabilidade de eu ter dois clientes da pessoa tá fazendo edição em dois pontos da do ecossistema ao mesmo tempo em person é baixíssimo. A gente não tem uma volumetria alta, tipo, qual que é os dois fluxo que a gente tem, não, três fluxos que a gente tem hoje, eh, de uma pessoa que não é cliente, tá? A pessoa pode ir no aplicativo editar os dados dela na área de edição de dados. A pessoa pode ir consignado, criar um uns dados ali. Aí eu tô sobrecrevendo os dados lá. Ou eu posso abrir um lead de autocket e sobreescrevendo os dados

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** também.

**Renato Filippelli:** É, é mais alteração de dados, né? Eu acho difícil a gente ter, por exemplo, um desses fluxos apagar, por exemplo, a renda, porque é incremento, né?

  
  

### **00:10:51**

  

**Aurelio Saraiva:** É,

**Renato Filippelli:** Ele só

**Aurelio Saraiva:** então é porque é é que a V a V1 a V1 tem esse perigo, a V2 não tem.

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Por quê? Porque eu não consigo ir lá e apagar a a renda eh apenas enviando o objeto vazio, como acontece na V1,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** né? Eh, para eu apagar a renda, eu preciso ir eh recurso a recurso, né? Por quê? Porque é um subrecurso, né? Não consigo ver ali sobrescrever todos os todas as agendas de uma vez só. Assim como eu tenho sobre recurso para endereço, subcurso para telefone, então tudo que é feito ali é atômico.

**Renato Filippelli:** Sim. Você acha que vale a gente estressar esse ponto?

**Aurelio Saraiva:** Hum.

**Renato Filippelli:** que de fato nesse fluxo eu tô entendendo que Lap poderia simplesmente o que é V2 é a versão que ela tem que usar, né?

**Aurelio Saraiva:** É,

**Renato Filippelli:** pelo menos

**Aurelio Saraiva:** eu acho que eu acho que ainda não, tá? Ainda não, mas eu acho que a gente poderia colocar um fluxo automatizado,

  
  

### **00:11:47**

  

**Renato Filippelli:** para

**Aurelio Saraiva:** que é toda vez que eu crio uma step nova ou uma step anda, né, eh ele atualiza os dados de perso. Ou eu poderia eh escutar o evento, eu acho que pior, tá? escutar o evento, porque é pior, porque eu acho que a volometria alta e eu vou ter que ficar batendo no banco de dados o tempo inteiro para procurar chave de Pon para atualizar,

**Renato Filippelli:** Mas,

**Aurelio Saraiva:** entende?

**Renato Filippelli:** mas como seria no step? Eu não entendi essa parte,

**Aurelio Saraiva:** Não é que toda vez que eu avançar o cliente na esteira,

**Renato Filippelli:** desculpa.

**Aurelio Saraiva:** né, eu sempre avanço o cliente na esteira, eh, atualizando, pegando a última versão de Person V2.

**Renato Filippelli:** Tá.

**Aurelio Saraiva:** poderia ser um fluxo dentro da própria long, tá? Ou poderia ser alguma coisa no long no autoe long,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** né? Tipo autoacte actia escutar os eventos de step creator lá, né? E sempre garantir que a cada fluxo tá atualizado, tá? Por que isso?

  
  

### **00:12:57**

  

**Aurelio Saraiva:** Tá? Porque assim, se o cliente parar, pensa o seguinte, daqui a três meses, tá? O cliente parou na esteira de de originação. Se eu fizer atualização de person automaticamente, tá? Todas as vezes que eu rolar uma atualização de person, significa que daqui a dois meses, quando eu rolar atualização persa, eu vou est eu vou est editando eh propostas antigas.

**Renato Filippelli:** Ah, mas acho que o filtro tem que ser de propostas em online.

**Aurelio Saraiva:** É, mas ela ela ainda pode estar em mongolha ainda.

**Renato Filippelli:** na nova esteira não, porque a gente tem a data de inspiração, não.

**Aurelio Saraiva:** Isso. Mas a a tem a data, a data de inspiração, tá? Essa data de inspiração ela é ela é temporária, tá? A gente quer matar esse essa data de inspiração, porque essa data de inspiração é data de inspiração de price, não é data de inspiração da proposta, entende? Ou seja, quando eu faço o preço do cliente, o preço do cliente tem um prazo, a taxa de juro, a validação, né? Só que a proposta ela poderia ainda eh eh o cliente poderia voltar daqui a dois meses e eu poderia reabrir ou no caso ou continuar uma proposta parada ali, tá?

  
  

### **00:14:21**

  

**Aurelio Saraiva:** Tem se tem sido discutido bastante esse ponto aí, tá?

**Renato Filippelli:** Uhum. É, de fato,

**Aurelio Saraiva:** Então,

**Renato Filippelli:** é

**Aurelio Saraiva:** por isso que por isso que me preocupa da da por assim, tá certo do que tá hoje,

**Renato Filippelli:** preciso.

**Aurelio Saraiva:** mas muito provavelmente a gente deve levar essa data de inspiração para dentro do componente de price por porque é o prazo da do preço, dos juros que foi acordado. Tipo, você vai no banco pegar o empréstimo ali, olha, o cliente vai fal,

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** o gerente do banco vai falar para você, olha, eu consigo garantir essa taxa de juro a até semana que vem. Depois da semana que vem eu vou recalcular novamente e pode ter subido ou aumentado. Por quê? Porque o preço do dinheiro

**Renato Filippelli:** Aham.

**Aurelio Saraiva:** muda.

**Renato Filippelli:** Não faz sentido. Faz sentido porque Pricing tem as avaliações de crédito também, risco e tá tudo atralado na no pricing, né? Dominion

**Aurelio Saraiva:** Isso é e mesmo assim e aí que tá mesmo

**Renato Filippelli:** Вот.

**Aurelio Saraiva:** que mesmo que a gente tenha o processo de doing aí, tá?

  
  

### **00:15:21**

  

**Aurelio Saraiva:** Eh, por exemplo, ah, eu só vou atualizar o que tá em doim, tá? O que tá indo Dan? Eu não atualizo. Eh, a cada evento de person, tá? Eição, eh, eu vou ter que escutar isso em long. Para cada ID, eu vou ter que bater no banco de dados de da long, procurar uma e uma lo application referente à aquela person para fazer update e verificar se o se a proposta ainda tá ativa ou inativa. Só que Person recebe uma volometria altíssima de de updates, muito mais do que a quantidade de solicitações na LAP, tá? Então vocês vão ter que escutar uma eh em longs vão ter que escutar uma volometria muito alta e bater no banco de dados praticamente todas as vezes para descobrir se vocês têm que fazer update. Então assim, só esse esse que é o ponto de ponto complexo aqui de fazer um update automático. Por isso que eu tava imaginando, olha, toda vez que a gente avançar no na step, eu garanto que a proposta avançou com a com a person atualizada,

**Renato Filippelli:** Entendi.

**Aurelio Saraiva:** que é mais fácil, sabe? Eh, eu avancei no processo, eu já tenho person, eu bato em person, vejo qual que é a versão e simplesmente faço atualização.

  
  

### **00:16:49**

  

**Aurelio Saraiva:** É sempre pontual, né?

**Renato Filippelli:** Interessante. É, eu tinha desenhado aqui o fluxo de fazer o consumo do evento personist, mas é o que você falou, aqui vai ter porrada e vai ter bastante consulta.

**Aurelio Saraiva:** É isso. E não só isso, né? O o evento ele é tanto V1 quanto V2, né?

**Renato Filippelli:** Tá bom? Eh, para assim, eu tô vendo que a gente vai precisar fazer isso assim, eh,

**Aurelio Saraiva:** What?

**Renato Filippelli:** vai ter a edição de proposta e a operações assistidas que em algum momento a gente vai precisar editar dados da pessoa para essa entrega que tá logo nesse quarter. Você acha que a gente estressa um pouco mais de usar a V2 nesse cenário de ir atualizando nos steps ou a gente continua na V1 e pensa num merge de dados no avanço dos

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** steps?

**Aurelio Saraiva:** cara, me parece que já podemos ir talvez para para V2, tá? talvez faça mais sentido. Eu acho que vai reduzir mais a complexidade aí, tá? Eu eu confesso que eu eu tava eu assim eh eu ainda tenho uma preocupação da gente ter ter os dados eh ter os dados de person, tá?

  
  

### **00:18:17**

  

**Aurelio Saraiva:** Eh, sendo editados, tá? Em outro em outro local do sistema. né? E pode ter algum side effect, mas eu acho que talvez vale a pena a gente esperar existir o side effect do problema e depois pensar numa solução, tá? Ponto de atenção B2B, tá? B2B, o cliente e o o cliente que vem vi ali de form, tá tudo bem, tá? Só que eu vou ter cenários que é onde os dados,

**Renato Filippelli:** Não.

**Aurelio Saraiva:** talvez o bit de autoet, não, tá? Tem que dar uma fazer um double check, tá? Eh, mas no caso de autofim, o logista é que manda o endereço, o nome, todas as informações de cliente, tá? E aí é em alto fim, a gente vai ter que trabalhar com V1. Por quê? Porque em todo fluxo eu não tenho, eu não tenho um cliente autenticado. Eu não sei quem é o cliente na ponta. Eu só vou descobrir quem é o cliente na assinatura do contrato. Quer dizer, eu eu sei o CPF da pessoa, sabe?

  
  

### **00:19:39**

  

**Aurelio Saraiva:** Mas eu não sei quem se a pessoa que tá na ponta realmente é o Renato.

**Renato Filippelli:** Entendi.

**Aurelio Saraiva:** Sempre para auto parece funcionar, tá? Mas é só para pensar nesses pontos na em alto

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** fim.

**Renato Filippelli:** É, eu fiz um levantamento hoje da jornada de autoect, o que que a gente atualiza de dados, né, em person, mas basicamente é na criação de personator date quando a gente passa ali do lead form, né? E e na política a gente não não tem score, a gente atualiza se a pessoa é exposta e a cidade de de nascimento. Isso são outputs da política

**Aurelio Saraiva:** Uhum. É, então aí,

**Renato Filippelli:** hoje.

**Aurelio Saraiva:** por exemplo, eh, esse aí a gente vai ter que ver como que a gente vai fazer update, tá? Por quê? Porque long proposal provavelmente não tem o token do cliente,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** porque assim, eu não consigo fazer a escrita na V2 em background. Eu sempre preciso de uma ação do cliente, cara, ele vai ter que clicar no botão, ele vai ter que avançar uma tela para fazer qualquer edição de dados, tá?

  
  

### **00:20:58**

  

**Aurelio Saraiva:** ou o consultor manualmente fazendo edição de dados. Agora, um processo em background, um worker, né, eh, ele vai est restrito

**Renato Filippelli:** Bon, Eu vou consolidar essas informações e e trazer alguns planos pra gente. A gente tenta discutir na segunda com todo mundo. Acho que o Marcelinho tá de volta também.

**Aurelio Saraiva:** bom.

**Renato Filippelli:** Eh, mas eu tô vendo que, cara, pode ser que tenha um que vá na V1, outro da V2 e a gente sempre tenha ambos os fluxos, né,

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** assim.

**Aurelio Saraiva:** o ponto é que aí começa começa um monte de if no código, né? E como é que a gente vai gerenciar, né? Por exemplo, long proposal, né? Olha, eu tô recebendo dois dados ali via assíncrono. Se for V1, eu vou persistir. Se for V2, eu vou fazer o quê? Não é assim, nada impede também de gente, tá? Também existe uma possibilidade, tá, Renato, assim, que é de a gente coloca qual que é o serviço, a chave de autenticação que tem uma que tem autorização para fazer um bypass na auticação, tá?

  
  

### **00:22:20**

  

**Renato Filippelli:** Bom, é que nem benefícios, por exemplo, eh, só o backend que atualiza na V2. É

**Aurelio Saraiva:** Eh, não, a gente tem consegue colocar uma uma exceção lá para fazer atualização em background,

**Renato Filippelli:** isso.

**Aurelio Saraiva:** tá? No caso de consignado, tá? Eh, ele ainda chega com toque do CL porque a gente faz propagação do contexto.

**Renato Filippelli:** Mas acho que tem cenários ainda que ele faz no back end algum resultado de política, se eu não me engano. Acho que ainda tá ligado isso,

**Aurelio Saraiva:** Hum.

**Renato Filippelli:** tá?

**Aurelio Saraiva:** Sai. Deixa eu ver.

**Renato Filippelli:** Eu

**Aurelio Saraiva:** Eh, se isso tá lá nas configurações de perto, tem que tá lá.

**Renato Filippelli:** lembro que acho que quando a gente bate na data prévia, como é é back end, né, eh, eventos, a gente recebe o incame do cliente ali dados adicionais.

**Aurelio Saraiva:** Eh, eu tenho só três serviços aqui com permissão de escrita e account recover servicing e long service.

**Renato Filippelli:** Ô

**Aurelio Saraiva:** Cara, que não faz nenhum sentido a gente ter isso aqui.

**Renato Filippelli:** louco,

  
  

### **00:23:41**

  

**Aurelio Saraiva:** Por que que foi cadastrado esse long service?

**Renato Filippelli:** surpresa. Eu vou dar uma olhada no backend do de benefícios também para ver se tem alguma coisa. Mas pelo que eu me recordo, quando eu tava lá

**Aurelio Saraiva:** É, a princípio não tem não.

**Renato Filippelli:** existia,

**Aurelio Saraiva:** Que mais é muito bom que foui eu que aprovei o PR também, então não posso nem reclamar.

**Renato Filippelli:** tá? Entendi. Tem essa.

**Aurelio Saraiva:** É, eu considero todos esses cenários aí que eu comentei, tá?

**Renato Filippelli:** Tá bom.

**Aurelio Saraiva:** Acho que assim, a gente tem autofim, a gente tem dados que eu não tenho, eu não vou ter dados autenticado, eu tenho escritas em background colando

**Renato Filippelli:** BB home

**Aurelio Saraiva:** bit home,

**Renato Filippelli:** também.

**Aurelio Saraiva:** eu não pensaria em home agora, tá? Pensaria só em alto, né? Home a gente vai ter que estudar com calma,

**Renato Filippelli:** Tá bom. Fechou.

**Aurelio Saraiva:** tá? Mas é um problema complexo aí de resolver.

**Renato Filippelli:** Sim. Beleza.

  
  

### **00:24:57**

  

**Aurelio Saraiva:** É, e a gente tem a mesma coisa para, tá? Não esquece disso.

**Renato Filippelli:** Mesma coisa para assets. Tem que atualizar valor application com alteração de assets.

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** É isso.

**Aurelio Saraiva:** tem que atualizar o a versão.

**Renato Filippelli:** A ver.

**Aurelio Saraiva:** Uhum.

**Renato Filippelli:** E Pris tá caminhando para isso também,

**Aurelio Saraiva:** Parce não,

**Renato Filippelli:** não por conta da data de

**Aurelio Saraiva:** não, não. Leva, não,

**Renato Filippelli:** inspiração.

**Aurelio Saraiva:** ele tem uma, ele tem uma, um ID para um ID diferente para cada price, né?

**Renato Filippelli:** Tá bom,

**Aurelio Saraiva:** Parece não, não. Vou de chega.

**Renato Filippelli:** fechou.

**Aurelio Saraiva:** Deixa eu ver se tem mais alguma coisa aqui.

**Renato Filippelli:** Valeu,

**Aurelio Saraiva:** Não, acho que é isso, cara. Mas, mas assim, vamos estudar, dá para ver diso da V2, tá? Talvez seja mais fácil pra gente resolver, porque eu acho que a V1, cara, vai dar bastante problema no backofice, eu acho, porque eu vou ter edição em um monte de local diferente,

  
  

### **00:26:05**

  

**Renato Filippelli:** e não vai ficar transparente, né? Assim,

**Aurelio Saraiva:** não vai ficar tão tão automático.

**Renato Filippelli:** depende, depende onde fizer. Não, se for fazer dentro da operações assistidas na como tá hoje, não vai ser propagado para pra visão do do de person do backofice, porque lá é V2

**Aurelio Saraiva:** Isso é porque é isso,

**Renato Filippelli:** só.

**Aurelio Saraiva:** a versão de per do backofice, ela é 100% V2, não dá. Assim, eu se eu clicar lá no link, ah, visualizar dados de person, né? Eh, nunca vai mostrar os dados que estão na normal application.

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** Desculpa os dados que estão na na peça, né,

**Renato Filippelli:** Sim,

**Aurelio Saraiva:** da vinculada no

**Renato Filippelli:** sim, sim.

**Aurelio Saraiva:** aplication.

**Renato Filippelli:** Fechou.

**Aurelio Saraiva:** Beleza? Dá uma olhada, cara, certinho quais são os processos de background aí, tá? Talvez a gente precisa abrir umas exceções de escrita, tá? A gente coloca algumas fontes que são confiáveis,

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** né? Talvez a gente pensa até em cara e aumentar a gran granularidade, tá? Das permissões aí do tipo, cara, esse processo background aqui com essa aqui, né, ele pode atualizar eh os dados de bir date, sabe? Aí, car, mas ele não pode autorizar o nome da pessoa, sabe?

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** a gente começa, talvez a gente consegue colocar um nível de granularidade maior lá em porque aí a gente consegue abrir essas exceções, né, com um pouco mais de segurança.

**Renato Filippelli:** Boa. Fechou. Valeu.

**Aurelio Saraiva:** Beleza, valeu Renato.

**Renato Filippelli:** Falou. Yeah.

  
  

### **A transcrição foi encerrada após 00:27:59**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr