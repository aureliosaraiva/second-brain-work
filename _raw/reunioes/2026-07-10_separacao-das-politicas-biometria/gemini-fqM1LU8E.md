# **ð Observações**  

 jul. 10, 2026

## **Separação das politicas | Biometria**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [~~Gustavo De Paschoa Nolasco De Castro~~](mailto:gustavo.castro@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com.br)

Anexos [Separação das politicas | Biometria](https://calendar.google.com/calendar/event?eid=MG1sbzJmdnNmcm1zaWowYjUxbmpicTI0N2ggZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?usp=drive_web&tab=t.pguaxx2tb7re) 

  
  

### **Resumo**

Reunião focada na descentralização das políticas de crédito visando otimizar a experiência do usuário e eficiência operacional.  
  
**Separação das políticas crédito**  
Foi decidido separar a documentoscopia e biometria da política de contrato central para oferecer feedback imediato aos clientes.  
  
**Otimização da validação biométrica**  
Discussões focaram em reduzir a análise manual de casos inconclusivos através de ferramentas como Face Match ou fornecedores secundários. Estratégias modulares permitirão retentativas automáticas sem reprocessar toda a política de contrato.  
  
**Consolidação da nova esteira**  
O grupo definiu a segmentação das políticas de renda, residência e vistoria para a nova esteira de crédito. A implementação técnica será priorizada junto às equipes de Motores e Trust.

  
  

### **Próximas etapas**

  - \[Vitor Ribeiro, Bruna Iosimura\] Revisar Números: Revisar os números detalhados sobre o volume de 62 registros que seguem para análise manual antes de uma nova exposição para o time.
  - \[Vitor Ribeiro\] Agendar Reunião: Agendar uma reunião com Bruna para discutir a análise dos dados de biometria.
  - \[Henrique Luiz Sousa\] Responder Fornecedor B: Fornecer informações técnicas sobre o uso do fornecedor B para casos de zona cinzenta em biometria.
  - \[O grupo\] Implementar Separação de Políticas: Implementar a separação das políticas de biometria e documentoscopia para a nova esteira de crédito. Esta mudança visa viabilizar a orquestração e antecipação de fluxos automáticos.
  - \[O grupo\] Abrir processos: Criar solicitações para documentoscopia e biometria visando a separação das políticas.
  - \[O grupo\] Organizar fluxos: Estruturar a verificação de resultados gerados pelos motores.
  - \[O grupo\] Disponibilizar consultas: Permitir o acesso do time de orquestração aos dados processados pelos motores.

  
  

### **Detalhes**

  - **Proposta de separação de políticas de biometria e documentoscopia**: Guilherme Malinski iniciou a reunião propondo a separação das políticas de biometria e documentoscopia da política central de contrato. A separação da documentoscopia foi aceita por todos, pois permite que o feedback sobre o envio de documentos seja dado ao cliente de forma imediata, melhorando a experiência do usuário. Para a biometria, o foco inicial foi analisar o volume de casos que exigem decisão manual da mesa, com dados indicando que 62 CPFs seguiram para análise manual de formalização ([00:00:01](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.lbz2bd1pe6r3)).
  - **Análise dos números da biometria e "Gray Zone"**: Vitor Ribeiro observou a necessidade de refinar os números apresentados, mencionando a necessidade de comparação com o fornecedor Único, que está operando em 100% ([00:01:07](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.6o83sppq5spc)). Guilherme Malinski e Vitor Ribeiro discutiram a "Gray Zone" (zona cinzenta), casos em que a biometria retorna um score inconclusivo, representando cerca de 2% a 3% do volume, o que exige atenção especial para evitar processos manuais desnecessários ([00:03:25](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.ae0imkf5agp6)).
  - **Estratégias de validação e uso de Face Match**: Andre Sanches Baliulevicius questionou a necessidade de envio de casos de dúvida ("Gray Zone") para análise manual, argumentando que isso aumenta o risco de fraude. Bruna Iosimura sugeriu a implementação de "Face Match" ou a consulta a um segundo fornecedor de biometria em caso de resultado inconclusivo do primeiro, em vez de depender da mesa de formalização ([00:05:13](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.2osstxnkrn1r)).
  - **Arquitetura modular e orquestração**: Aurelio Saraiva defendeu a quebra da política "Big Bang" de contrato em políticas menores e independentes ([00:07:09](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.w9h5gt4si1zu)). Esta abordagem arquitetural permite maior flexibilidade, permitindo que a empresa orquestre fluxos, como retentativas automáticas, sem que o cliente precise passar por toda a política de contrato para descobrir uma falha ([00:07:59](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.r5md4ergp0rb)).
  - **Gestão de fluxo e prevenção de fraudes**: O grupo debateu o equilíbrio entre permitir retentativas automáticas e evitar o aprendizado de fraudadores ([00:10:28](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.1b2ahz7ozvuh)) ([00:20:30](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.4msoxgw04p7x)). Bruna Iosimura enfatizou que, embora políticas como biometria e documentoscopia sejam separadas, a política de contrato deve ser mantida como um centralizador para decisões macro e rastreamento de perfis de risco ([00:21:31](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.pr8h4fgv63yq)).
  - **Implementação técnica e fluxos de erro**: Henrique Luiz Sousa explicou que separar a biometria viabilizaria chamadas mais rápidas para ferramentas como "Face Match" e a consulta a fornecedores alternativos, otimizando o tempo de resposta ([00:13:38](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.ux6k29onxgky)). Guilherme Malinski e Henrique Luiz Sousa destacaram que cenários de erro técnicos já mapeados não devem contar como novas tentativas, permitindo que o sistema trate essas falhas automaticamente ([00:14:47](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.d2dj9j67s7s7)).
  - **Melhoria na jornada do cliente**: Andre Sanches Baliulevicius apontou que a quebra em políticas menores, embora possa aumentar levemente o tempo total de resposta, melhora a experiência do usuário se permitir feedback imediato, como pedir uma nova foto ao cliente no momento da falha, em vez de após toda a esteira ([00:17:25](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.uv7ado2nx8w5)) ([00:29:35](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.ctycezxkxoyn)). Aurelio Saraiva concordou, ressaltando que a execução dessas políticas em segundo plano (background) otimiza o tempo percebido pelo cliente ([00:32:56](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.4rlf8v6l9hpu)).
  - **Consenso sobre o plano de implementação**: O grupo consolidou a decisão de separar as políticas de biometria, documentoscopia, renda, residência e vistoria para a nova esteira ([00:26:31](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.bkpcqlkml1pl)). Guilherme Malinski esclareceu que essas mudanças se aplicam à nova esteira de crédito, enquanto a esteira antiga manterá o modelo atual, e que a equipe iniciará a abertura de chamados para o time de "Motores" e "Trust" para viabilizar as implementações técnicas ([00:27:28](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.8k35t16cp86b)) ([00:33:39](https://docs.google.com/document/d/1FI21HNxJMObycbtdKDNieQWe9mTjANHp6oVfqM1LU8E/edit?ouid=108913238464406425154#heading=h.enikh6v8ul4l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=COxFBhiCEv49US2QStC-DxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 10, 2026

## **Separação das politicas | Biometria - Transcrição**

### **00:00:01**

  

**Guilherme Malinski:** Boa, Aurélio chegou aí. Vamos começando então.

**Aurelio Saraiva:** Bom,

**Guilherme Malinski:** E aí, Aurélio? Belê? Pô, galera, eh, eu tinha marcado essa semana uma agenda ali com o Vitinho, com o Fernando já também para poder detalhar um pouco mais dessa separação que a gente quer fazer, né, das políticas. E aí a gente tava falando de biometria e documentoscopia. a de documentoscopia, acho que todos concordaram ali que ela traz um grande benefício no caso da gente separar a política, porque daí a gente consegue acionar essa política assim que o cliente finaliza aquela tarefa ali de enviar o documento, passar pela experiência de documentoscopia, se ele tem algum problema, já pode dar um refluxo na tela, além de outros benefícios que tecnicamente a gente tem ali também nessa separação. Aí pra biometria, a gente tava de levantar os números aqui de quantas biometrias hoje em cai pra mesa tomar uma decisão que ela tem um pequeno share lla hoje. Aí eu tenho até aqui os números que eu peguei com a Bru. Ela fez uma análise mais detalhada. Eu vou tentar passar aqui também, mas ali em volume desse analisar ali, que é o que normalmente vem dando essa análise paraa mesa,

  
  

### **00:01:07**

  

**Vitor Ribeiro:** Oi,

**Guilherme Malinski:** dar uma olhada, a gente tem 62 CPFs ali que eles seguiram pra mesa e aí acabou tomando a decisão manual ali pelo time de formalização, ou se recusava ou se tomava uma decisão para poder aprovar ali. E aí esse público é o que representa a gente ter um esforço ou de criar uma tarefa lá no backoffice para poder o analista tomar uma decisão sobre essa biometria ou a gente automatizar esse fluxo e ele não acontecer mais pra gente não precisar fazer isso, né? Quer comentar, Viti?

**Vitor Ribeiro:** É, eh, eu acho que esse número, as coisas acabaram ficando um pouco corridas. A gente falou na quarta, ontem foi feriado, né? Eh, mas eu acho que esse número entendo, que a gente precisa refinar ele um pouco melhor, tá? Até para fazer uma comparação ali com a único, porque a única entrou para 100% agora, né? Eh, mas é isso. Acho que a discussão da quarta-feira no documentoscopia acho que tem super tem ganhos a gente segregar, principalmente pensando naqueles documentos não passível de análise, que é o documento legível, né? Então não precisa ficar coletando diversas informações, já dou um retorno ali pro cliente que não foi passível de análise, enfim.

  
  

### **00:02:16**

  

**Vitor Ribeiro:** Eh, mas biometria não ficou tão claro para mim o ganho. E aí, tipo, eu não vejo problema em segregar, desde que a gente esteja fazendo pelo motivo correto. Aí um dos pontos que foram levantados foi que hoje tem um refluxo e de fato existe um refluxo em auto empuxadinho, né, eh, que a gente criou lá em setembro do ano passado pros casos de clientes que eram recusados por erro. Tem um erro lá que torna de trush. ele não consegue fazer a biometria, lives, enfim. E aí a gente dava mais uma tentativa para esse cliente. Além desse erro, a gente também dava uma liberava mais uma tentativa para ele quando ele era recusado por lives. Então era um desses dois motivos. Então, ser que caía ou no no na recusa de limis ou na recusa de de erro, a política dava um analisar biometria, voltava pra esteira para esse cliente fazer uma bimetria novamente, né? E esse número é baixo, né? Esse percentual é bem baixo hoje. Eh, mas eu acho que vale, Guilherme, a gente refinar um pouquinho melhor aqui do nosso lado, até para fazer a comparação com a ônibente para 100%.

  
  

### **00:03:25**

  

**Vitor Ribeiro:** É isso. Tipo, a gente vai segregar a biometria pensando em refluxo, o refluxo hoje é baixo. Será que vale o esforço priorizar isso agora? E e me parece que estavam todos, me parece que a gente tá fazendo muito isso por conta de atua. Eu não vejo essa dor inconsignado, em altofim. Em romot tem um puxadinho lá, mas já é separado lá.

**Guilherme Malinski:** Boa. Aí, eh, acho que só falando da biometria aí, Vitinho, só para ver se eu entendi também, ainda tem um outro motivo além desses que você falou que hoje quem toma decisão é o analista de formalização, certo?

**Vitor Ribeiro:** Você tá falando que é o análise,

**Guilherme Malinski:** E acho que esse é o que

**Vitor Ribeiro:** é o Grayzone, é o Grayzonic,

**Guilherme Malinski:** Oi,

**Vitor Ribeiro:** que é quando a gente um determinado score ali, a gente dá um analisar,

**Guilherme Malinski:** isso, esse mesmo,

**Vitor Ribeiro:** né?

**Guilherme Malinski:** porque esses outros dois que você comentou aí, tudo bem, esses daí a gente consegue automatizar lá pela própria política, já mandar o cliente fazer uma nova, aumentar o número de tentativa. Isso daí é mais simples de resolver. Esse daí é o que mais me preocupa, tá?

  
  

### **00:04:25**

  

**Guilherme Malinski:** Porque o volume dele não parece tão baixo. É isso que acho que é o que você comentou. Tem que refinar melhor o número aí. Até pedi paraa Bru mandar um demmao aqui. Aí, ô Bru, esse de maio tá atualizado aqui ou você precisa refinar esse número? Esse aqui tá

**Vitor Ribeiro:** Mas antes,

**Guilherme Malinski:** certinho,

**Vitor Ribeiro:** ô Guilherme, antes de você expor esses números, eu gostaria de rever com a Bruna antes, tá? Eu acho que não,

**Guilherme Malinski:** tá?

**Vitor Ribeiro:** eu não gostaria de falar sobre números aqui,

**Guilherme Malinski:** Tá

**Vitor Ribeiro:** mas em em questão de eh GRE zone por score eh ele é baixo,

**Guilherme Malinski:** bom.

**Vitor Ribeiro:** né? Em torno de 2% alguma coisa assim, 96% 97 a gente consegue aprovar. A gente a, os birôos conhecem a face do cliente.

**Andre Sanches Baliulevicius:** E e vou dar um vou vou fazer um question. Desculpa, Bruna, furei a fila.

**Bruna Iosimura:** Pode

**Andre Sanches Baliulevicius:** Não, mas é até um uma dúvida minha.

**Bruna Iosimura:** falar.

**Andre Sanches Baliulevicius:** Agora a gente tem dois fornecedores, os dois maiores do país.

  
  

### **00:05:13**

  

**Andre Sanches Baliulevicius:** Se nenhum dos dois encontrou a pessoa, a gente e é assim, os dois fornecedores de biometria que que conseguem fazer tratamento, que evita que uma IA engane a gente, uma foto montada, um monte de coisa, trouxeram um score de dúvida, um gray zone. 2% dos casos a gente vai derivar para uma mesa, olhar e no caracashá é muito mais fácil você cair numa fraude. Essa mesa vai olhar e vai aprovar aquilo e a gente pode tomar uma fraude. Não é melhor decidir de forma automática. Faz sentido ter Gayzone?

**Vitor Ribeiro:** Não faz. Então, André,

**Andre Sanches Baliulevicius:** Para mim isso não faz sentido nenhum,

**Vitor Ribeiro:** nesse a gente aqui tem o facem match,

**Andre Sanches Baliulevicius:** sabe?

**Vitor Ribeiro:** né? no face match, a gente poderia resolver essa Essa questão do não tem aec.

**Bruna Iosimura:** que não tem autoequity, né? Que eu ia trazer justamente esse ponto, gente, porque hoje o fluxo de retentativa ele é muito benéfico. Depois o Vitinho vai, acho que ele deve marcar outro papo pra gente abrir esses números, né?

  
  

### **00:06:14**

  

**Bruna Iosimura:** Ele é muito benéfico pro cliente porque a galera que volta e a galera que a gente manda essa tentativa, ela volta, faz e metade é pago. Então é mais de 200 leads por mês que faz essa retentativa, né? Então esse fluxo de GRON de retentar dá certo. Esse score concordo que a gente tem aqui duas possibilidades para não gastar tanto desenvolvimento, que é ou recusa de uma vez, né, que é são poucos clientes ali, mês a mês é uns 60 clientes, ou realmente coloca o facem match, porque a gente tem outras bios, né, teria que só implementar a que o face seria bem mais eh fidedigno do que uma análise da mesa mesmo, sabe? Então eu eu iria pelo Face Match.

**Andre Sanches Baliulevicius:** E e assim e no score de dúvida do fornecedor A, a gente tem que tentar o fornecedor B antes de pensar em derivar ou recusar ou aprovar na dúvida,

**Bruna Iosimura:** Sim, a gente tem outras opções,

**Andre Sanches Baliulevicius:** né?

**Vitor Ribeiro:** Essa, essa, essa eu vou pedir do fornecedor de B.

**Bruna Iosimura:** né?

**Vitor Ribeiro:** Tem gente aqui já na fila. Depois vou pedir pro Henrique me ajudar na resposta aí, que eu não tenho resposta dissesse municíp

  
  

### **00:07:09**

  

**Andre Sanches Baliulevicius:** Beleza.

**Aurelio Saraiva:** Tá? Eh, deixa só ver se eu entendi o ponto aqui.

**Henrique Luiz Sousa:** Ah.

**Aurelio Saraiva:** A, hoje a gente verifica a política na eh verifica a a gente verifica o resultado da política de biometria na etapa de formalização de contrato, correto? É, ou seja,

**Guilherme Malinski:** da política de contrato.

**Aurelio Saraiva:** é aquela é aquela é aquela política big bang, né? É isso, né? Tá beleza.

**Bruna Iosimura:** Isso

**Aurelio Saraiva:** Eh, eu acho que o ponto aqui, tá, gente,

**Bruna Iosimura:** mesmo.

**Andre Sanches Baliulevicius:** Gostei do Big Bang.

**Aurelio Saraiva:** eh é é que é o o ponto é a gente

**Andre Sanches Baliulevicius:** Okay.

**Aurelio Saraiva:** separar, tá? A gente pode tomar a decisão aqui, tá, de postergar ou não, tá? Eh, dependendo dos números,

**Bruna Iosimura:** Угуm.

**Aurelio Saraiva:** tá? Mas assim, eh, do meu ponto de vista, a gente tem que quebrar essa política o máximo possível, tá? Eh, para mim não faz sentido.

  
  

### **00:07:59**

  

**Aurelio Saraiva:** A gente tem uma política que faz um monte de coisa, né? E a gente deveria ter coisas, etapas menores. Claro, eu posso ter uma política, né, que agregue o resultado de várias pequenas políticas, tá, para tomar uma decisão final, tá? Mas eu acho que a a as políticas em si, tá, elas têm que ser eh e executadas de forma separadas, tá, do ponto de vista de arquitetura, tá, de organização, tá? Eh, e a gente conseguia orquestrar isso aí, tá? Porque o seguinte, né? Eh, hoje eu tô eu tô mandando o cliente lá para pra política de contrato para descobrir que a biometria falhou, sendo que eu poderia resolver isso aí no workflow automático de retentativa de fazer outras coisas, sendo que eh eu forcei o cliente a passar por várias etapas,

**Andre Sanches Baliulevicius:** Não, esse ponto é perfeito.

**Aurelio Saraiva:** sabe?

**Andre Sanches Baliulevicius:** Não tem lógica nenhuma mandar uma mensagem de erro pra política falar:

**Aurelio Saraiva:** Sabe?

**Andre Sanches Baliulevicius:** "Ih, tava errado, né?

**Aurelio Saraiva:** É, e não só isso, né? Mas é assim, a política de contrato hoje ela me retorna tanta informação que eu não sei nem o que que eu deveria de eh assim e devolver, sabe?

  
  

### **00:08:59**

  

**Aurelio Saraiva:** Eu simpe me dá o erro, aí eu mando para um analista de formalização ou um comercial, né? E ele tem que descobrir no meio de todos os retornos da política o que que deu errado aqui para tentar resolver, sabe? Eu preciso deir coisas pequenas, né? Pra gente conseguir derivar isso de forma eh inclusive de forma automática, né? Eh, como por exemplo, cara, se eu preciso fazer uma retentativa, né, desse cliente, né? Eh, eu não preciso de uma pessoa fazer isso aí, sabe? Eh, se eu sei que eu preciso fazer retratativa, eu faço a retratativa automaticamente, tá?

**Bruna Iosimura:** Mas hoje ela já é feita automaticamente, né?

**Aurelio Saraiva:** Угуm.

**Bruna Iosimura:** Isso já acontece até. O Gui pode me complementar, Aurélio, só parair esse ponto. Hoje não depende do comercial interpretar a política. Ele, esse refluxo já acionado automaticamente. Claro que ele pode melhorar, né?

**Aurelio Saraiva:** Угу.

**Bruna Iosimura:** Igual você falou, se a gente separar, a gente vai ter um acionamento muito mais rápido, porque hoje ele depende de ler aquele resultado pela política para enviar uma nova tentativa.

  
  

### **00:09:47**

  

**Bruna Iosimura:** Então, a gente poderia não depender da política, já enviar quando ele retornasse esse critério ali de eh grezone, de erro, né? Mas hoje a gente não depende de formalização ou comercial reenviar,

**Aurelio Saraiva:** Uhum.

**Bruna Iosimura:** sabe?

**Aurelio Saraiva:** Não, beleza. Mas eu acho que concordo. Bom ponto. E só que o ponto aqui também é a gente conseguir orquestrar isso no momento que a gente quer, né? Eu acho que esse é um ponto aqui importante,

**Bruna Iosimura:** Uhum.

**Aurelio Saraiva:** né? E não ficar preso no no fluxo que é lá da política de de contrato,

**Bruna Iosimura:** No final,

**Aurelio Saraiva:** né?

**Bruna Iosimura:** né?

**Aurelio Saraiva:** E aí assim, e aqui eu não tô falando sobre o ponto de cara, se o score do cliente no resultado, independente do será da UNICO deu ruim, gente, para mim não tem mesa que deveria eh para mim no meu ponto de vista, tá? Nenhuma mesa deveria verificar, sabe? Porque assim, o que o que o que que a o que que a nossa mesa aqui vai saber de fraude comparado

  
  

### **00:10:28**

  

**Andre Sanches Baliulevicius:** Perfeito.

**Aurelio Saraiva:** um time especializado? Eu comprei duas empresas especializad. Que que o nosso time aqui é mais especializado?

**Andre Sanches Baliulevicius:** vai conseguir agregar.

**Aurelio Saraiva:** para dizer que que é melhor, sabe?

**Andre Sanches Baliulevicius:** Ja.

**Aurelio Saraiva:** Então, eh, para mim é se rejeitou, rejeitou, né? Porque assim, essa pessoa vai ser travada depois no aplicativo, ela não vai conseguir entrar, não vai conseguir logar no aplicativo, tem várias coisas que precisa de biometria e ela não vai passar em nenhum momento, sabe? Então, se deu, se falhou aí, já deveria falhar, tá? Mas no fluxo da tentativa, se a gente conseguir eh separar o processo pra gente controlar o fluxo, isso é melhor, tá? Não significa, tá, que a gente vai falar pro cliente, olha, tente novamente, falhou, a gente isso é um fluxo de negócio junto com o time de risco para determinar eh eh que momento que eu deveria retentar, que mensagem que eu deveria dar de retorno, né? Até porque eu não quero dando oportunidade pro cliente ficar,

**Bruna Iosimura:** Угу.

**Aurelio Saraiva:** a pessoa ficar retentando ali, né, várias falhas, né?

  
  

### **00:11:29**

  

**Guilherme Malinski:** Aí eu queria fazer uma adição do que a Bruna e o Aurélio falou. Hoje acontece automático de já reenviarmos pro cliente fazer novamente a biometria, porém é só quando a política de contrato dá o resultado lá. Então demora muito até esse momento chegar, né? O cliente pode fazer biometria a 30 minutos daqui uma hora só, quando ele finaliza todo o fluxo que eu vou mandar ele fazer novamente. E hoje, do jeito que tá, não dá para antecipar, porque a política de biometria, ela tá aglomerada lá na política de contrato sobre outros critérios. E hoje o resultado da política de contrato ele é único com base em vários critérios lá. A gente teria que ou fazer um output específico só paraa biometria daquele resultado. Só que daí tem outro problema, né? Porque a política de contrato só é chamada quando a documentoscopia também foi feita. Então tá, ela tá agarrada em algumas coisas ali hoje. Se a gente separa a biometria também, esse fluxo de máximo tentativas, que é o que já era para ser automatizado para mandar pro cliente fazer uma nova e o invalidess, esses dois, separando a biometria, a gente consegue que nem o Aurélio comentou, a partir da orquestração dos fluxos, a gente decidi o momento que eu quero fazer isso.

  
  

### **00:12:40**

  

**Guilherme Malinski:** Eu posso fazer a póscoletar a biometria e a documentoscopia, se eu quiser, sem ficar uma agarrada na outra ou outras regras, né? E aí lá no fim é de contrato ter a o resultado de todas as políticas que rodaram só paraa formalização mesmo de funil, né? Então é até por isso que a da biometria a gente precisaria separar esse do analisar, que é o que a gente pode ver com facem match, a gente pode tomar uma decisão ou de recusar ou de dar uma nova tentativa, aumentar, sei lá, as tentativas que ele pode fazer. Foi algumas sugestões que o Vitinho deu. Esse daí eu acho que é uma evolução do fluxo, sabe? Que a gente pode pensar para tratar esse retorno específico do analisar. Mas esse d separar a biometria, eu acho que é o mais importante, sabe? Aí acho que é um pouco do que o Aurélio trouxe da visão de arquitetura que a gente quer ter, sabe?

**Henrique Luiz Sousa:** Só gente, vou furar a fila só para reagir ao ao ponto que o que o Gui já comentou. Eh, e com a separação a gente consegue inclusive fazer ali de repente a chamada para um facem match mais rápido, né?

  
  

### **00:13:38**

  

**Henrique Luiz Sousa:** A gente não precisa esperar chegar até lá no fim para executar um facem match e depois ter um resultado negativo, né? Então, eh, a separação viabiliza a antecipação de coisas, né, dentro da dentro da principalmente da nova esteira. E aí falando só naquele ponto do fornecedor A, falhou no fornecedor A chamar o fornecedor B, né? Hoje a gente não tem eh implementado, seria uma coisa bem rápida do lado de Trust para viabilizar esse caminho e e acho e entra na mesma linha, né? uma política separada para biometria viabilizaria a gente a chamar a ser mais rápidos, né, na nessa decisão para chamar os os dois fornecedores.

**Vitor Ribeiro:** Bom, tenho dois pontos. E aí, ô Henrique, não é se falhar, é se der um resultado de great zone e a único ou tanto a único quanto a Casa permitiria

**Henrique Luiz Sousa:** com Grezone. É, é boa.

**Vitor Ribeiro:** isso. A gente a gente conseguiria resolver isso no back end sem pedir uma nova biometria pro cliente, porque eu sei que a a face é capturada no momento do live,

**Henrique Luiz Sousa:** Não. Uhum.

**Vitor Ribeiro:** nesses e é criptografado esse essa imagem,

**Henrique Luiz Sousa:** É sim.

  
  

### **00:14:47**

  

**Henrique Luiz Sousa:** Sim. Não,

**Vitor Ribeiro:** enfim.

**Henrique Luiz Sousa:** não é possível reaproveitar uma face entre fornecedores, né? A Único, acho que a limitação maior tá do é do lado da Único ali que eles eh trabalham com liven que eles eles capturaram, então eles eles têm uns umas restrições a mais, mas é seria mais seria viável a gente solicitar uma segunda biometria eh especificando qual fornecedor a gente quer que execute para fazer a validação.

**Vitor Ribeiro:** Entendi. Aqui. Aí aqui eu acho que André o caminho, o primeiro caminho aqui seria eu acho o correto, seguir com facem match e aí no segundo momento a gente poderia avaliar, fazer esse refluxo com o cliente, pedir uma nova biometria, porque é o que acabei de falar, o confirmou aqui, não, a gente teria que pedir uma nova biometria pro cliente, não seria transparente para ele, né? Eu acho que nesse primeiro momento o facem match resolve. Eh, e aí outro ponto que sobre o fluxo de retentativas, eh, um dos motivos ali é esse erro que a gente identifica na política e dá mais uma tentativa. Esse erro, gente, a gente poderia ver a própria BU ou Trush resolver. Já retornou esse erro, eu não preciso mandar um erro pra política para fazer de novo a biometria.

  
  

### **00:16:02**

  

**Vitor Ribeiro:** Trá identifica aquele erro, porque TR tem posse desse resultado do erro e já dá mais uma tentativa ali pro cliente na hora. A

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** só cortar.

**Henrique Luiz Sousa:** a gente tem tratamentos de erro, eh, a gente tem tratamento de erro e a gente tem muitos cenários que a gente já mapeou que não conta uma tentativa do usuário, né? Então, ele consegue ir se recuperando, tá? Eh, mas tem cenários ali, tipo permissão de câmera, essas coisas que, eh, em alguns momentos o usuário passa por até uma orientação humana para depois voltar e fazer uma nova, né? Mas é isso.

**Andre Sanches Baliulevicius:** Bom, vou vou colocar meus comentários aqui do que eu tô percebendo para tentar ajudar. Eu concordo com o que o Aurélio falou de da gente, me parece que faz muito sentido separar e ter uma chamada, uma política que interpreta o resultado só da biometria. Por quê? Porque se a gente pensar em fazer uma segunda biometria, vai tá no momento da biometria. Então, eu tô no no nas no celular, eu fiz uma biometria e eu vou receber uma mensagem e é coisa de segundos, nem segundos às vezes.

  
  

### **00:17:25**

  

**Andre Sanches Baliulevicius:** Olha, sua foto não ficou boa. Vamos, vamos tentar tirar mais uma vez. Eu tô no momento da biometria. Então, pro cliente pode ser transparente se a política devolver, se vier, por exemplo, ele fez a primeira biometria, Serasa caiu num grezone. Serasa não conhece esse cliente. Ah, cara, é transparente pro cliente eu fal a política responder eh e falar, tenta na único, porque a Serasa não conhece. E aí a gente fala pro cliente, é, é quase que online, né, pô, sua foto não deu para reconhecer, não ficou. tão boa, vamos tirar uma uma segunda foto. Eu acho, me parece ótimo isso e muito mais seguro do que facem match. Face não garante nada de biometria, assim, se a pessoa tá forjando, é um fraudador, tá forjando uma biometria, ela colou uma foto falsa dela mesma no documento também, né? Então, face com documento e nada é a mesma coisa. Face com documento. Só serve para dizer que o documento tinha foto da pessoa que fez a biometria, mas não serve para garantir identidade do cliente na biometria.

  
  

### **00:18:35**

  

**Andre Sanches Baliulevicius:** Eh,

**Vitor Ribeiro:** André,

**Andre Sanches Baliulevicius:** eu tenho essa impressão,

**Vitor Ribeiro:** mas vamos lá. Não é não é bem por aí o o live.

**Andre Sanches Baliulevicius:** Vitinho.

**Vitor Ribeiro:** A gente já são duas etapas da biometria. Tem o lives que a prova de vida é para garantir que aquela pessoa é real e ela existe.

**Andre Sanches Baliulevicius:** Uhum. Sim.

**Vitor Ribeiro:** O GRE quando ele cai aí.

**Andre Sanches Baliulevicius:** E depois a gente tem que saber que ela é daquele CPF.

**Vitor Ribeiro:** Isso, isso. A a tanto a cerasa com pânico, ela já viu algumas passagens, ela não tem certeza, cai na zona sinzenta. A gente tem a documentoscopia, que é o menor, né, que é uma documentoscopia mais profunda, que a gente tá validando que aquele documento é verdadeiro. E aí eu faço o vínculo da face que já passou pela prova de vida. A Serasa só não tem certeza e eu garanto que aquele aquela pessoa pertence à aquele

**Andre Sanches Baliulevicius:** Tá bom. Mas você concorda que isso é o terceiro ponto?

**Vitor Ribeiro:** documento.

**Andre Sanches Baliulevicius:** Primeiro você tem que tentar na Sera, depois tentar na único ou vice-versa.

  
  

### **00:19:21**

  

**Andre Sanches Baliulevicius:** E se as duas derem gray zone,

**Vitor Ribeiro:** que é a única

**Andre Sanches Baliulevicius:** eu arrisco o facem match. Sabe por quê? Porque se a gente juntar base de serasa e único, qual percentual da população que não fez, não tem uma biometria validada nesses dois? 0,0 alguma coisa por da população. Então, só de cair no greyzone já é para mim um risco enorme de que tem alguma coisa esquisita ali, né? Até porque pensa, Creditas não é uma marca conhecida, é uma marca digital. Quem que vem primeiro pedir um crédito no Acreditas e não tem um cadastro que fez biometria, seja lá onde for, no Mercado Livre, no Nubank, em qualquer outro banco digital, no banco, no próprio banco, uma conta digital, assim, e qual a probabilidade de alguém cair em GR Zone nas duas, sabe? Talvez seja melhor até recusar do que tentar fazer o facem match. Eu concordo que o facem match pode ser uma segurança mais, mas quantos entrantes no mercado de crédito, não sei o quê, estão vindo na Creditas que ninguém conhece.

  
  

### **00:20:30**

  

**Vitor Ribeiro:** Да.

**Andre Sanches Baliulevicius:** Eu saio na rua, falo: "Pô, Creditas, ah, Crefiza". não é uma marca forte para atrair pessoas que tão entrando no mercado de crédito. Então, qual é a chance, né, da gente querer salvar esse 0,0 alguma coisa por? Não sei, não sei.

**Bruna Iosimura:** Eu ia mudar de assunto, na verdade eu ia tentar só entender alguns pontos aqui, porque para mim ficou claro que faz sentido separar, né? Se for nesse sentido da gente ter uma resposta mais rápida pro cliente, a gente conseguir tratar essa Gizone mais rapidamente, o que ainda pega bastante, que a gente sempre volta para esses pontos, é em caso de recusa a gente ensinar pro fralador o momento que ele tá caindo, então a gente já encerrar a proposta dele naquele momento. Então esse é um ponto. Então vamos supor que eu fui fui lá, fiz a minha biometria e deu face rejeitada porque tem um score negativo ou porque de fato eu fraudei a o o processo de liveness. eu já mandar para ele aqui, ó, sua proposta foi encerrada neste momento, é um problema.

  
  

### **00:21:31**

  

**Andre Sanches Baliulevicius:** Ah, mas são coisas diferentes,

**Bruna Iosimura:** E aí

**Andre Sanches Baliulevicius:** né? Você tem toda a razão nesse ponto.

**Bruna Iosimura:** sim,

**Andre Sanches Baliulevicius:** Eu ter aqui dentro já gravei, recusei a biometria, não quer dizer que eu preciso falar você tá. É,

**Bruna Iosimura:** a resposta eh e aí esse ponto de gravar que eu acho super importante,

**Andre Sanches Baliulevicius:** então

**Bruna Iosimura:** porque a de a política de contrato,

**Andre Sanches Baliulevicius:** é

**Bruna Iosimura:** ela poderia continuar centralizando essas gravações que não pode tomar decisão na hora. Então, por exemplo, documentoscopia, se ele tem um documento fraudado, eu não posso falar para ele na hora. ele tem que seguir o baile e em um momento determinado dar esse feedback para ele, para ele não saber se foi biometria, se foi documentoscopia, que que foi que ele caiu.

**Andre Sanches Baliulevicius:** o que o Aurélio sugeriu,

**Bruna Iosimura:** Então,

**Andre Sanches Baliulevicius:** inclusive ter uma política que consolida tudo no final, mas ter as chamadas diferentes.

**Bruna Iosimura:** é, e aí isso que eu queria a gente bater esse ponto de unificar, manter a de contrato, porque hoje a gente já consegue pegar os indicadores por ela, a gente já acompanha por ela e não só unificar a recusa, mas também como o perfil daquele cliente.

  
  

### **00:22:23**

  

**Bruna Iosimura:** Então, por exemplo, quem que vai tomar a decisão daquele cliente ser um perfil automático ou não, por ser um perfil todo aprovado ou não, deveria ser alguma política centralizadora e ela hoje já existe a de contrato. Então, só queria bater nesse ponto pra gente não criar várias políticas e esquecer daquela que tem que centralizar as decisões e gravações, porque senão a gente não vai ter como rastrear esses clientes que, por exemplo, caíram por histório, caíram por eh sei lá, score. Então, é só pra gente continuar com a de contrato como centralizadora de decisões macro, tipo, não vou seguir ou vou aprovar automaticamente, tá? Não sei se tá todo mundo alinhado com esse pensamento aqui. Eu continuaria dessa forma, né?

**Aurelio Saraiva:** Sim, por mim não, não tem problema, tá? Tá,

**Bruna Iosimura:** Ai,

**Aurelio Saraiva:** Bruna. Para mim é para mim é o problema é uma política,

**Bruna Iosimura:** é que centraliza tudo no final,

**Aurelio Saraiva:** né, com todas as que se realiza todas as regras,

**Bruna Iosimura:** né? Não foi.

**Aurelio Saraiva:** né? Ou seja,

  
  

### **00:23:06**

  

**Bruna Iosimura:** Faz sentido que você falou que vão

**Aurelio Saraiva:** eu posso ter políticas pequenas, né? E uma política que lê o resultado de várias políticas que executar de forma menor,

**Bruna Iosimura:** ali.

**Aurelio Saraiva:** né?

**Bruna Iosimura:** Ah, então estamos

**Andre Sanches Baliulevicius:** E aí faz aí faz um escorcar final para falar:

**Bruna Iosimura:** ali

**Andre Sanches Baliulevicius:** "Putz,

**Aurelio Saraiva:** Sì.

**Andre Sanches Baliulevicius:** com essa pontuação aqui de isco eu recuso, com essa eu aprovo.

**Bruna Iosimura:** e dá até para fazer o que o André já comentou antes com a gente, que é de fato aí sim trabalhar por score, por pontos, porque se eu vou ter várias informações vindo de de momentos diferentes, né, eu não preciso mais centralizar, porque eu vou ter que esperar lá no final saber de tudo. a gente pode começar a trabalhar por pontuação de risco daquele cliente, então a etapa que ele realizou, o momento que ele realizou, o que que ele fez, então dá pra gente deixar a política ainda mais estruturada nesse sentido. Então, concordo super, estamos alinhados assim, nesse sentido, faz super sentido para mim.

**Guilherme Malinski:** É, aí só para complementar isso mesmo, tá bro?

  
  

### **00:23:50**

  

**Guilherme Malinski:** Eu acho que quando é recusado ele segue a esteira como ele seguiria em tanto em AutoC esteira antiga como hoje, tá? ele vai seguir ali com o perfil finalizando. A única coisa é que ele não vai ter um desembolso ali no fim da esteira. Ele ou ele fica num num loop de análise infinito ali como ele tem hoje no auto serviço, ele fica sempre analisando lá os documentos dele ou enfim, eu acho que é mais por esse lado que a orquestração já tá seguindo, tá bom? Só para alinhar. É isso mesmo.

**Bruna Iosimura:** Ah, perfeito.

**Guilherme Malinski:** A gente pegou bastante os insumos que você passou pra gente de autoecutista antiga lá de que o fraudador,

**Bruna Iosimura:** Hum.

**Guilherme Malinski:** o fraudador, né, ó, a pessoa não pode saber que a gente recusou o documento dela, senão ela aprende com isso e pode, enfim, vir numa outra tentativa e passar aqui no na nossa camada de segurança,

**Bruna Iosimura:** Eh,

**Guilherme Malinski:** mas não é isso não, tá bom?

**Bruna Iosimura:** tá

**Guilherme Malinski:** É mais pro pro refluxo mesmo, já tentar tratar o refluxo que a gente quer tratar,

**Bruna Iosimura:** perfeito.

  
  

### **00:24:37**

  

**Guilherme Malinski:** a gente quer dar uma oportunidade e se não deu, ele ele fica aí na esteira, segue, depois ele fica na análise pendente ali para sempre no lead dele,

**Bruna Iosimura:** Ô, Gui, e até um ponto agora que você falou de poder dele ficar pendente e tal,

**Guilherme Malinski:** né?

**Bruna Iosimura:** eh, a a política de contrato ela é importante porque tem coisas que a gente não vai dar feedback pro cliente que só ela vai poder definir. Então, acho que vai ser super legal a gente separar, até a Tati tinha falado comigo pra gente separar os motivos de Grazone e tal, porque tem coisas que a gente consegue tratar e o cliente arrumar, que é, por exemplo, biometria, documentoscopia, residência, renda, vistoria. E tem coisas que o cliente não vai ver, só que ele pode cair, que é block list, regras de passagem. Então é bom, de repente a gente separar o que que o cliente pode agir e aí onde ele vai morrer na praia mesmo, mas vai ser só lá no final que vai ser uma block list e tal. Então a gente pode separar para até ficar mais claro para todo mundo que não é porque ele vai ser aprovado em tudo que vai chegar no no final, ele vai dar como aprovado na na política final,

  
  

### **00:25:33**

  

**Guilherme Malinski:** Perfeito.

**Bruna Iosimura:** sabe?

**Guilherme Malinski:** Um desses que é muito legal, acho que é um exemplo bom, é o F divergente lá, por exemplo, né?

**Bruna Iosimura:** Sim.

**Guilherme Malinski:** Hoje quando deu a UF divergente do emplacamento com o endereço, a gente tem que perguntar lá pro cliente se ele vai querer eh fazer o licenciamento pro estado atual que ele tá ou se ele vai manter assim, né? E aí isso daí é uma uma informação importante lá pro vínculo do Gravam, né? Então essa é uma excelente para separar também, talvez só o resultado dela em específico na em contrato mesmo,

**Bruna Iosimura:** Да.

**Guilherme Malinski:** sabe? Mas é uma coisa é uma coisa boa que exemplifica que a gente consegue tratar algumas coisas antes precisar chegar lá no fim do fluxo para ficar um montão de coisa ainda, sabe? Fica uma esteira até mais fluida pro cliente lá, ele vai fazendo, vai corrigindo para depois só assinar e receber o desembolso, né? que essa parte já tá bem mais rápida agora também, né? Uma vez que ele assina, ele já vai paraa fila de desembolso ali aqui no time de contrato, né? E manda lá pro banquinho depois.

  
  

### **00:26:31**

  

**Guilherme Malinski:** Boa aí, eh, não sei se eu acho que eu a gente saiu com direcional aqui, não sei se todos concordam, então pra gente também separar de biometria, tá? Uma vez que a gente separa a política de biometria, a gente também consegue tratar o cenário de analisar pensando ou em face ou em alguma outra alternativa de, pô, já que ele caiu nesse analisar, vou mandar ele para fazer biometria na Único ao invés da Serasa dessa vez para ver se ela me dá algum retorno diferente ou se eu uso esse face mat mesmo. a gente consegue tratar essa solução mais fácil. uma vez que a política tá separada, porque daí fica tudo do lado de Trusth, né? A gente finaliza a biometria,

**Bruna Iosimura:** Угуm.

**Guilherme Malinski:** consome o resultado que Trust vai ter o domínio por conta da política serada e aí a gente consegue construir uma aplicação para isso, né? Aí que nem eu comentei, face chamar outro fornecedor para uma nova retentativa e isso daí ser uma uma estrutura muito fluida ali pro cliente na esteira, ele não vai perceber quase nada ali,

**Bruna Iosimura:** Ô, Gui,

**Guilherme Malinski:** tá?

**Bruna Iosimura:** e é só para confirmar. Então, a gente vai separar hoje, né, que ficou acertada.

  
  

### **00:27:28**

  

**Bruna Iosimura:** Biometria, documentoscopia, renda, residência e vistoria. Essas já vão ser

**Guilherme Malinski:** A de vistoria eu não sei, bro,

**Bruna Iosimura:** independentes.

**Guilherme Malinski:** mas a a renda residência sim, tá? Que é aquela da certa que a gente fez a solicitação, acho que no mês passado ali para ser criada. Acho que essa já tá até em andamento para ser separado.

**Bruna Iosimura:** Tá em andamento.

**Guilherme Malinski:** Boa.

**Bruna Iosimura:** Fit.

**Guilherme Malinski:** E aí biometria e documentoscopia também serem políticas únicas ali na no mesmo formato, tá? No qual Trust consiga consultar o resultado dela assim que é finalizado a passagem pela experiência de coleta de documento, tá?

**Bruna Iosimura:** Ah, perfeito.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Isto seria para as duas estas ou só para

**Guilherme Malinski:** Mais uma coisinha só para nova. Isso é bem importante ter comentado.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** nova?

**Guilherme Malinski:** É só para nova, tá? Porque a gente não consegue usar na antiga esteira porque lá não existe esse sistema de orquestração, tá? Para eu chamar no momento que eu quiser.

  
  

### **00:28:13**

  

**Guilherme Malinski:** Lá mantém a de contrato como única da esteira, na esteira antiga. E aí pra nova a gente vai implementar essas novas políticas aí, tá? A gente usa de contrato, como a Bruna falou. Acho que um ponto importante é uma vez que a gente separa, se eu der uma retentativa pro cliente lá na política de contrato, se ele for aprovado na segunda vez, vai ter que salvar o aprovado para ficar o histórico lá, né? Então decisão final tem que ser sempre a última. Se ele tentou três vezes a biometria, chamou a política, deu três GR zone, a política de contrato vai ter que reaproveitar esse resultado da que foi aprovado ou Grey Zone recusado para ficar o histórico nessa final, né?

**Henrique Luiz Sousa:** Só um ponto, né? Eh, aí é claro, vocês veem como é a melhor estratégia para separar aí, ô Fernando, mas o ideal é que a biometria seja separada já para todos os produtos, né, que olhando pro futuro, o home vai passar pela pela esteira nova e e a tendência é que todo mundo venha para cá.

**Bruna Iosimura:** M.

**Henrique Luiz Sousa:** E aí essa flexibilidade de de chamar separado, ela vai ser ser necessária para todo mundo, né? Então se tiver uma política já que sepada que trata disso e aí ela alimenta as políticas maiores, depois acho que é um caminho que não traz retrabalho pra gente depois.

  
  

### **00:29:35**

  

**Andre Sanches Baliulevicius:** Bom, me parece que tá todo mundo concordou, que que é melhor quebrar mesmo e e que isso dá flexibilidade pra gente, mas eu queria levantar um ponto que aí o Fernando aqui de motores, né, pode ajudar depois a trabalhar nisso. um ponto pro para trazer o Aurélio também para essa conversa que eu não sei se ele tava. quando o pessoal começou a desenhar a nova infra de autoequity, tinha mais políticas quebradas do que tem hoje. E aí em algum momento, chegou-se a uma conclusão que agrupar decisões dentro de uma política só reduzia o tempo total de resposta. A gente precisa olhar a jornada do cliente, talvez adaptar a jornada do cliente, porque o tempo total de resposta ser menor não quer dizer que é bom pro cliente, né? às vezes várias chamadas, mas que tragam alguma atualização pro cliente, mesmo que no final demore 2 segundos a mais a jornada toda. Tem uma sensação pro cliente de evolução muito maior do que 2 segundos a menos, mas ele fica com um negocinho rodando, esperando, processando um segundo a mais, né, que ele aborta a a jornada. Então, acho que é um ponto que a gente tem que pensar junto, né?

  
  

### **00:30:59**

  

**Andre Sanches Baliulevicius:** A quebra parece muito melhor pra gente fazer orquestração, vai aumentar o tempo total, mas tem que conversar com a jornada, com as telas que foram e estão sendo desenhadas pro cliente, porque às vezes esse 1 2 segundos a mais tem uma experiência melhor do que um 2 segundos total a menos. Sei

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eh, eu concordo quando a gente começou a desenhar a nova esteira, eh, as políticas que nós juntamos, pelo menos a princípio, foi a a política mesa e a cena aqui na etapa de crédito. E aí, após ela, a nossa ideia, e foi até em conversa com o Tech na época, era criar componentes,

**Bruna Iosimura:** Угу.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** né, que hoje nós temos três isões soltas na nova esteira, que é é a renda, vistoria e a residência. Eh, acredito eu que essas duas de biometria e documentoscopia ten o mesmo a mesma didática de serem componentes. Acho que faz sentido até elas estarem soltas para ter essa flexibilidade. E a de contrato, ela se mantém igual para as duas esteiras.

  
  

### **00:32:02**

  

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Eh, não vejo, a princípio tanta diferença em questão de tempo,

**Bruna Iosimura:** Так.

**Andre Sanches Baliulevicius:** Beleza,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** pelo menos para essas de componentes, tá?

**Andre Sanches Baliulevicius:** beleza.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** As de crédito, sim, a gente tem uma diferença em relação à à etapa da estra antiga, que antes era quebrada e agora a gente unificou.

**Andre Sanches Baliulevicius:** Não, beleza. Só acho importante dar o alerta dividir que eu vi o do lado do Aurélio também.

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Concordo.

**Aurelio Saraiva:** Eh, o, eh, na parte de quebrar, acho que a gente tem quebrar o ponto de vista que de contexto, tá? Eh, em si, se ele fizer sentido, tá? Eu acho que não faz sentido a gente sair quebrando e criar um monte de micropoliticazinhas, tá? E depois passar o p\*\*\* trabalho aí para poder gerenciar cada uma delas aí, tá? Então, assim, o importante é a gente quebrar onde realmente faz sentido pra gente orquestrar, tá? E talvez hoje a gente tem um entendimento, daqui a se meses a gente tem outro entendimento que a gente deveria quebrar talvez mais, né?

  
  

### **00:32:56**

  

**Aurelio Saraiva:** Mas eu não entraria tanto no detalhe de e mú no micro,

**Andre Sanches Baliulevicius:** Perfetto. Так.

**Aurelio Saraiva:** tá? Yeah. sobre o tempo ali,

**Andre Sanches Baliulevicius:** Perfetto.

**Aurelio Saraiva:** tá? Eh, eh, sim, se eu tenho 10 políticas executando, eh, elas vão levar mais tempo, muitas vezes, do que uma única política, tá? Só que, eh, aqui, tá,

**Andre Sanches Baliulevicius:** Não quer dizer que é ruim,

**Aurelio Saraiva:** a gente tem, eh,

**Andre Sanches Baliulevicius:** né?

**Aurelio Saraiva:** não, não significa que a gente tem, vai executar todos ao mesmo tempo, tá? Esse que é o ponto. Uma da uma dificuldade que a gente tinha na esteira antiga,

**Andre Sanches Baliulevicius:** É.

**Aurelio Saraiva:** tá, de autoex ou em outras esteiras também, eh, é a capacidade de orquestração. Então, assim, eh, eu acabo tendo que executar 10 políticas ao mesmo tempo numa única etapa e um cliente com materialinha de load o tempo inteiro lá esperando o resultado, tá? Aqui, né?

  
  

### **00:33:39**

  

**Aurelio Saraiva:** A gente consegue à medida que ele avança na esteira, eu já chamo a chamo a política. Ela tá rodando pro background, eu não eu não fiz o cliente esperar.

**Andre Sanches Baliulevicius:** Perfeito. Era meu ponto.

**Aurelio Saraiva:** Então, quando eu chego no final,

**Andre Sanches Baliulevicius:** É.

**Aurelio Saraiva:** né, na de contrato,

**Bruna Iosimura:** อ

**Aurelio Saraiva:** várias pequenas políticas já executaram, eu já tenho o resultado delas, sabe? Eh, eu consigo otimizar algum tempo ali, tá?

**Andre Sanches Baliulevicius:** Perfetto.

**Aurelio Saraiva:** Então, ah, o cliente mandou o documento, roda a política background, precisa escutar a resposta? Não, não preciso. Eu preciso executar ela. Depois eu avalio. Ah, o cliente fez biometria, beleza, eu não bloqueio ele, eu modo, rodo em background e ele segue avaliando. Enquanto isso, né, eu tô rodando vários processos pequenos, né, eh, que de certa forma eh facilita bastante, tá?

**Andre Sanches Baliulevicius:** Perfetto. Так.

**Guilherme Malinski:** Então, boa pessoal, beleza? Acho que muito feliz aqui então que a gente vai conseguir separar aí do lado de trust a gente vai puxando as outras agendas pra gente ver como que a gente tenta tratar esse analisar vendo ali com a Tati também, mas a gente segue com esses dois chamados ali que vão ser abertos para motores, então tá, de documentoscopia e o de biometria para separar as políticas ali, tá? E aí do lado de Trust a gente vai fazer a tarefa para poder organizar essas chamadas para consultar o resultado e poder disponibilizar a consulta também pro time de orquestração ali utilizar, tá? Então acho que muito obrigado aí pela participação de todos aí, a gente vai se falando. Bom final de semana para todo mundo aí.

**Bruna Iosimura:** Obrigado, pessoal.

**Guilherme Malinski:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Fernando Guimaraes De Andrade Ferreira Dos Santos:** Vamos fin de semana.

**Henrique Luiz Sousa:** gente.

**Guilherme Malinski:** galera. Alô. Valeu, orora.

  
  

### **A transcrição foi encerrada após 00:35:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr