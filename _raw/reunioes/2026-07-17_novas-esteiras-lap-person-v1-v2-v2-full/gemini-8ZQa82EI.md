# **ð Observações**  

 jul. 17, 2026

## **Novas esteiras - LAP - person: v1 \<\> v2 \<\> v2 full** 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [Novas esteiras - LAP - person: v1 \<\> v2 \<\> v2 full ](https://calendar.google.com/calendar/event?eid=MzQ2MzUyZ3NzM3RiMzZpMTRyNjNoaDlrNjQgcmVuYXRvLmZpbGlwcGVsbGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?usp=drive_web&tab=t.j1yc0vbkmdks) 

  
  

### **Resumo**

O encontro abordou automação de repositórios e a estratégia de migração técnica para Person V2 via sincronização.  
  
**Automação e Ferramentas**  
A equipe discutiu a implementação de agentes de inteligência artificial para automação de repositórios. O grupo também avaliou limitações do Copilot em revisões de código, optando por comandos sob demanda.  
  
**Migração Person V2**  
Debates focaram na complexidade de migrar da versão 1 para a 2, priorizando dados atômicos e segurança. A equipe decidiu sincronizar dados entre Person V2 e aplicações apenas durante transições de etapa.  
  
**Arquitetura e Processos**  
Definiu-se que a criação da Person V2 ocorrerá na camada de Backend for Frontend para garantir consistência. O grupo também validou o compartilhamento seguro de documentação técnica interna.

  
  

### **Próximas etapas**

  - \[Renato Filippelli, Aurelio Saraiva\] Avaliar Escopo Atualizacao: Avaliar a viabilidade tecnica de restringir a atualizacao de dados da Person V2 apenas para o produto Auto Equity no momento inicial.
  - \[Eduardo Costa\] Analisar Regras FinOps: Analisar as regras de FinOps relacionadas ao Person ID para planejar a transicao para a Person V2 sem impactar os controles existentes.
  - \[Renato Filippelli\] Agendar Reunião: Agendar uma nova reunião para aprofundar os detalhes técnicos discutidos.
  - \[Renato Filippelli\] Atualizar Documentação: Atualizar a documentação dos artefatos em nuvem e compartilhar com os membros da equipe.

  
  

### **Detalhes**

  - **Automação de Repositório**: Aurelio está desenvolvendo um agente de IA compartilhado que atua no repositório diariamente, criando automaticamente um \*backlog\* de falhas de segurança, problemas de dependência, \*refactors\* e melhorias na camada de teste. O sistema executa o fluxo completo, incluindo refinamento, execução, aprovação e criação de \*Pull Requests\*, visando um processo autônomo de melhoria do projeto ([00:01:23](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.bb8k94qp1698)).
  - **Críticas ao Copilot em Code Reviews**: Eduardo expressa frustração com o comportamento do Copilot em \*Code Reviews\*, descrevendo o processo como um "loop" de comentários, onde o robô reavalia código original como se fosse novo ([00:02:22](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.uremy3mg0tnq)). Aurelio prefere utilizar o Copilot para executar comandos específicos de correção e análise sob demanda, evitando deixar a revisão no modo automático, o que também requer configurações de \*rulesets\* para ser ativado a cada \*push\* ([00:03:13](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.pgznmr2zvuws)).
  - **Desafio de Atualização de Dados de Usuário (Person)**: Renato apresenta o desafio de operações assistidas que alteram dados pessoais e a necessidade de acompanhamento dessas atualizações na \*Loan Application\* (Lap). Com base em \*insights\* de Zanon, a equipe discute a mudança da arquitetura atual (V1) para a "Person V2", considerando que o usuário já chega autenticado pelo \*app\* ou pelo fluxo de \*acquisition\* ([00:04:06](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.u47mskp0fipg)).
  - **Fluxo de Criação de Person (V1 vs. V2)**: Renato e Marcelo discutem que o \*backend\* de \*auto-refinance\* atualmente cria uma "Person V1" a partir de dados de \*acquisition\* se eles não existirem ([00:05:30](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.t4btxf8fq16e)). A equipe nota que, embora o \*auto-refinance\* crie essa estrutura, existe um problema de sobreposição de versões, pois o sistema acaba ignorando dados existentes e coletando tudo novamente ou criando do zero, sendo necessário consolidar o uso da V2 ([00:06:58](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.q8bf0ff1s58g)).
  - **Restrições de Confiança em Dados de Canais Externos**: Aurelio levanta preocupações sobre o canal de entrada de \*autofinance\* (via parceria/lojista), onde o consultor externo preenche dados. Diferente de um consultor interno ou do próprio cliente, não há confiança total na autenticação da ponta, o que impede a edição direta em uma "Person V2" sem medidas de segurança adicionais, como um OTP (\*One-Time Password\*) ([00:10:22](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.p25ka6kzclak)) ([00:13:03](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.oy16krf4y3g)).
  - **O Dilema do OTP na Esteira**: Marcelo pontua a resistência do negócio em implementar o OTP no início da esteira, pois isso poderia reduzir a conversão ao solicitar a autenticação antes de mostrar a oferta ([00:14:17](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.8t332w3cm6yy)). Renato e Aurelio debatem que o OTP seria o momento ideal para converter uma "Person V1" para V2, validando os dados apenas no momento necessário, sem necessariamente exigir o OTP de imediato na entrada ([00:15:27](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.43ct4vu8r0gu)).
  - **Riscos de Integridade de Dados em Contas Automáticas**: Eduardo alerta que a criação automática de contas no \*lead form\* pode gerar registros em "Person V2" com dados não verificados (como CPF ou e-mail fictícios), já que não há validação inicial. Aurelio argumenta que a "Person V2" está mais ligada a um usuário autenticado do que a um dado verificado, mas o risco de persistir dados incorretos permanece ([00:19:27](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.6hjkk7ht4okt)).
  - **Complexidade de Atualização de Dados (Atomicidade)**: Aurelio explica que, diferentemente da V1 (que permite substituição completa), a "Person V2" exige atualizações atômicas (campo a campo) ([00:24:59](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.kbxxhwn5ara)). Atualizar uma V2 requer múltiplas requisições separadas (contato, endereço, renda), o que aumenta a complexidade técnica para manter o histórico de edições sequenciais, em contraste com a abordagem \*big bank\* da V1 ([00:23:57](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.z2e8irbqe5uz)).
  - **Estratégia de Migração e Fusão de Dados**: Eduardo e Aurelio discutem a dificuldade de realizar \*merge\* de dados entre a V1 e a V2, especialmente no fluxo de \*acquisition\* ([00:26:59](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.bv8fvofv5jpu)). A equipe concorda em adiar a refatoração completa do \*acquisition\* para focar na migração para a nova estrutura, visando atingir 90% da originação na nova esteira, tratando os 10% restantes como casos manuais ou exceções ([00:28:12](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.n53twanee5hx)).
  - **Sincronização de Dados entre Person V2 e Loan Application**: Renato questiona como manter a coerência dos dados se o usuário alterar informações na "Person V2" enquanto uma \*Loan Application\* (Lap) está em andamento ([00:30:42](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.kqbw1xijltl3)). A preocupação é evitar a complexidade de ouvir eventos da \*Person\* constantemente para todas as propostas ativas, o que geraria um custo de processamento muito alto ([00:36:08](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.6ogx0q8bajrv)).
  - **Decisão Técnica para Sincronização via Transição de Etapa**: Aurelio e Marcelo propõem que a atualização da V2 na \*Loan Application\* ocorra apenas no momento da transição de etapa (\*step pending\*) ([00:36:08](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.6ogx0q8bajrv)). Dessa forma, ao avançar no processo (ex: formalização), a \*Loan Application\* busca a versão mais recente da V2, garantindo que o próximo passo trabalhe com dados atualizados e consistentes ([00:38:54](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.o65m8yvizfbn)).
  - **Expansão para Outros Produtos e Futuro do Autofinance**: A equipe avalia restringir inicialmente a atualização para \*auto-equity\* para testar a estabilidade ([00:33:33](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.vw9cd64q4ge6)). Aurelio sugere que, após estabelecer o padrão na nova estrutura, será possível recriar produtos como \*autofinance\* na nova plataforma em vez de migrar componentes legados, facilitando a implementação de funcionalidades de contrato e formalização ([00:43:53](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.x8uaafuup4gx)).
  - **Responsabilidade pela Criação da Person V2**: Renato e Aurelio definem que a criação da "Person V2" deve ocorrer na camada de \*BFF\* (Backend for Frontend), aproveitando o \*token\* do cliente, em vez de depender da lógica de \*backend\* de \*loan\* que executa processos em segundo plano ([00:46:41](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.89bxm7z3tuop)). Eduardo reforça a necessidade de garantir a ordem correta dos eventos para evitar que o consumo de eventos ocorra antes da criação da \*person\* ([00:47:44](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.qzcv2e9d77j5)).
  - **Compartilhamento de Artefatos de Engenharia**: No encerramento, Eduardo e o grupo discutem o compartilhamento de documentação técnica gerada por ferramentas (\*Cloud Pages\* ou HTML), confirmando que o acesso é restrito via SSO do \*Cloud\* da Creditas, o que é visto positivamente como um meio eficaz de compartilhar análises técnicas com outras áreas de engenharia ([00:52:01](https://docs.google.com/document/d/1Bom_QzPfxZTMyCvozwLvuHZLlfCNZfijVzZ8ZQa82EI/edit?ouid=108913238464406425154#heading=h.t8nbb4x4h6dk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6i3hu3U3E04ZDEXF5LB-DxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 17, 2026

## **Novas esteiras - LAP - person: v1 \<\> v2 \<\> v2 full  - Transcrição**

### **00:00:00**

  

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** E aí,

**Marcelo Rodrigues (Marcelinho):** E experiência não tem. E aí,

**Aurelio Saraiva:** gente?

**Renato Filippelli:** Bom

**Marcelo Rodrigues (Marcelinho):** Beliu?

**Renato Filippelli:** dia. Perdu só

**Aurelio Saraiva:** Ó, Renato, tô quase resolvendo teu outro problema lá, hein? do DP DP da bot

**Renato Filippelli:** qual que é o problema?

**Aurelio Saraiva:** dele fazer todo o processo sozinho e finalizar e

**Renato Filippelli:** do lock lá.

**Aurelio Saraiva:** é não não só do lock, né? Mas para verdade para tudo aqui, né?

**Renato Filippelli:** Hum.

**Aurelio Saraiva:** fazendo um agente, um agente de A aqui, que é um git compartilhado. Ele roda no repositório,

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** por exemplo, diariamente e vai criando backlog automaticamente. Ele cria backlog de falhas de segurança, problemas de dependência, atualização de dependência, refectors na aplicação, melhoria na camada de teste,

**Renato Filippelli:** Ah, entendi.

**Aurelio Saraiva:** na cobertura, né? E ele vai, ele vai criando seu próprio backlog sozinho durante a semana.

  
  

### **00:01:23**

  

**Aurelio Saraiva:** Ele mesmo refina, ele mesmo executa, ele mesmo aprova, né? E vai querendo PR todo ali, né? Aí faz o fluxo inteiro sozinho.

**Renato Filippelli:** Boa. Aí no caso com base nas adrs, né,

**Aurelio Saraiva:** Eh,

**Renato Filippelli:** também,

**Aurelio Saraiva:** não, sem ADR aqui, né? Eu não tô fazendo refor envolvendo arquiteturas, né?

**Marcelo Rodrigues (Marcelinho):** É

**Aurelio Saraiva:** Tô fazendo refractor de coisas mais básica por enquanto,

**Renato Filippelli:** tá?

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** fix.

**Renato Filippelli:** Boa. Tô bom,

**Aurelio Saraiva:** A ideia que criar um processo autônomo ali,

**Renato Filippelli:** hein?

**Aurelio Saraiva:** melhorando o projeto sozinho, né?

**Renato Filippelli:** Deixa eu deixa eu mandar uma mensagem.

**Aurelio Saraiva:** E funciona, gente. Parece que funciona até agora.

**Marcelo Rodrigues (Marcelinho):** É isso. Nossa, isso é um peso, viu? Para ficar validando cada detalhezinho, olhando, porque o depend da bote ele é bem fraco,

**Aurelio Saraiva:** É,

  
  

### **00:02:22**

  

**Marcelo Rodrigues (Marcelinho):** né, cara?

**Aurelio Saraiva:** é. E aí se se teoricamente ele vai rolar o code review, né? A gente só tem que dar o approve, ele merg sozinho já,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** Boa. É porque o problema do DEP da bot é que ele não avalia a fundo, né? Ele faz lá e às vezes nem atualizou lock, não atualizou, tipo, não passou teste, ele só faz e larga lá. Aí você tem que com copilot.

**Aurelio Saraiva:** Te vira aí.

**Renato Filippelli:** Вот.

**Aurelio Saraiva:** E aí,

**Renato Filippelli:** Ah.

**Eduardo Costa:** E aí, bom dia.

**Renato Filippelli:** Bom dia. Bom, pessoal,

**Eduardo Costa:** Falaram,

**Renato Filippelli:** eh pode

**Aurelio Saraiva:** Olha,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Eduardo Costa:** falaram que o pilot ele tá impossível ultimamente, hein? Você abre um PR,

**Renato Filippelli:** falh,

**Eduardo Costa:** ele comenta três coisas. Aí você, depois ele comenta outras duas que já estavam no código original. E aí é um loop infinito, meu.

  
  

### **00:03:13**

  

**Eduardo Costa:** É impressionante.

**Renato Filippelli:** não é infinito.

**Marcelo Rodrigues (Marcelinho):** Так.

**Renato Filippelli:** É cinco, começa com cinco, aí depois vira quatro. Aí depois vira três, aí depois vira quatro.

**Eduardo Costa:** Ele parece que ele sente na obrigação de comentar.

**Aurelio Saraiva:** eu tenho

**Eduardo Costa:** Ele vai procurar o, no final ele ele posta só os lows assim, tipo um detalhezinho

**Aurelio Saraiva:** Ah,

**Eduardo Costa:** só.

**Aurelio Saraiva:** eu tenho preferido usar o copal para mandar comando para ele em vez de esperar o code de review dele.

**Eduardo Costa:** Aí, aí ele revisa antes de você abrir o pé. É isso ou não?

**Aurelio Saraiva:** Ah,

**Eduardo Costa:** Não fazer

**Aurelio Saraiva:** não, eu mando, eu mando, na verdade,

**Eduardo Costa:** isso.

**Aurelio Saraiva:** eu mando comando para ele, para ele fazer ações, né? fazer correções, analisar alguma coisa, né?

**Eduardo Costa:** Ah, não, isso não.

**Aurelio Saraiva:** Fix,

**Eduardo Costa:** Ele corrige. O problema é as horas

**Aurelio Saraiva:** eu review, eu review também, né?

**Eduardo Costa:** interações.

**Aurelio Saraiva:** Eu peço para ele fazer o review quando eu quero, né? E não deixo ele no automático, né?

  
  

### **00:04:06**

  

**Eduardo Costa:** É que tem uns projetos que fica automático, não tem.

**Aurelio Saraiva:** Tem que tá lá no na roll sets para ele revisar automaticamente a cada

**Eduardo Costa:** É.

**Renato Filippelli:** Tem

**Aurelio Saraiva:** push.

**Eduardo Costa:** Mas enfim, é só um desabafo.

**Renato Filippelli:** boa. Bom, pessoal, eh, a ideia aqui, já tava conversando com Aurélio há alguns dias, eu conversei um pouco com o Edu também. Acho que o Marcelinho, talvez isso seja mais novidade recentemente. A gente tá tá com o desafio do seguinte: operações assistidas alterar dados de usuário, né, do dados da pessoa, na verdade. E ah, lembrei, a gente já conversou disso, hein, Marcelinho. E a LAP acompanhar essas atualizações, né? a Person, na verdade, que tá na Lap acompanha essas eh essas atualizações. Eh, conversando um pouco com, troquei uma ideia com o Zanon também, alguns insites e o Zanon deu os três, quatro passos para trás e falou: "Por que a gente não tá na Person V2?" Aí começamos de fato a conversar sobre isso, né? porque não estamos na V2 e porque na prática eh a entrada do fluxo ali pelo menos e aquisition, né, no lead, o usuário tá logado, eh tem uma autenticação em acquisition e da mesma forma do eh reestruturação vem através do app.

  
  

### **00:05:30**

  

**Renato Filippelli:** Então os nossos canais, a princípio, o usuário já tá autenticado para chegar na nova arquitetura, né? Qual que é a proposta aqui? Eh, a gente fazer o rollout para D2 na nova arquitetura. Quais são os desafios que a gente tem? Hã, hoje a gente ainda tem algumas atualizações de dados no backend. Yeah. que o pessoal tá criando uma jornada de dados adicionais ali em first low, por exemplo, para atualizar essa pessoa é PEP, se eu não lembro todos os campos, mas a renda dela. Então isso já tá sendo transferido ali pro pra jornada do cliente preencher, né? Mas hoje, como a gente construiu, eh, o back end do auto lans, ele acaba criando person se não existe e ele cria na V1. Nesse momento a gente não conseguiria, é só mostrando o fluxo, né? O o lead form é o canal de entrada, eh, passa pelo backend de auto refim e a gente faz o a validação se ele é elegível para ir na nova arquitetura em autoance. Se ele for, ele a gente cria a persona, criando a low application aqui. Pode falar do quiser comentar alguma

**Eduardo Costa:** Eh,

**Renato Filippelli:** coisa.

  
  

### **00:06:58**

  

**Eduardo Costa:** é um comportamento que acquisition cria person.

**Marcelo Rodrigues (Marcelinho):** Isso é na ver eu acho que auto ref cria, tá Renato antes porque ele não vai entrar sem person lá.

**Eduardo Costa:** Não, não,

**Marcelo Rodrigues (Marcelinho):** Se aqui existe eu não

**Eduardo Costa:** mas se não cria,

**Marcelo Rodrigues (Marcelinho):** criar.

**Eduardo Costa:** será que ele sempre vai criar primeiro? Nunca vai acontecer de alto refim ou algum outro?

**Marcelo Rodrigues (Marcelinho):** Então eu acho que sempre cria primeiro em Inquisition,

**Eduardo Costa:** Talvez isso está acontecendo.

**Marcelo Rodrigues (Marcelinho):** realmente, mas se escapar ele cria só com CPF. dentro do de autorefi,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** então nunca vai chegar em autoacte actri, né? Mas enfim,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** tá

**Renato Filippelli:** hoje hoje que que a gente faz? A gente não vê se tem person.

**Marcelo Rodrigues (Marcelinho):** criando

**Renato Filippelli:** A gente pega os dados que tem acquisition e cria do zero uma V1 com os dados de acquisition.

**Marcelo Rodrigues (Marcelinho):** então, mas não tem como você criar duplicado com o mesmo CPF.

**Renato Filippelli:** Não, mas é é a versão que eu tô falando. Tipo,

  
  

### **00:07:49**

  

**Marcelo Rodrigues (Marcelinho):** Ah, versão você dá um pet em cima,

**Renato Filippelli:** eu eu vou Exato.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Tipo, eu pego limpo,

**Marcelo Rodrigues (Marcelinho):** LM

**Renato Filippelli:** eu eh e aí na nova esteira a gente tá coletando todos os dados necessários ali e os e alguns dados que foram preenchidos em acquisition.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renato Filippelli:** Então, na prática, assim, essa pessoa já tem conta, a gente está ignorando o que tem de dados de person dela e a gente tá coletando tudo de novo. Se ela não tem, a gente cria do zero, mas com dado com base nos dados de aquisi que já ajudam a gente a percorrer a esteira. Belê? pensando em reestruturação, bom, eh, tá no app, então a pessoa já tá autenticada ali. Então, eh, que que isso quer dizer? Quer dizer que ela já tem, de fato, ela já tem um uma pers, né? Aí do, só me confirma, não tem certeza, mas também é feito a criação da V1 de uma versão da V1 ou ele pega uma person já existente? quando entrando num fluxo de reestruturação na lliquei.

  
  

### **00:08:55**

  

**Eduardo Costa:** Eu

**Aurelio Saraiva:** Yeah.

**Renato Filippelli:** Não sei se você sabe dizer de bate pronto

**Eduardo Costa:** acho que ele vai usar a mesma versão que tá atrelada ao contrato

**Renato Filippelli:** também.

**Eduardo Costa:** anterior, que é o que foi feito on board lá em low.

**Marcelo Rodrigues (Marcelinho):** Eu acho que ele clona, né? Ele não clona a lap. Ele pega a lap e cria igualzinho conforme a a lap paga, não

**Eduardo Costa:** É isso.

**Marcelo Rodrigues (Marcelinho):** é?

**Eduardo Costa:** Ele vai criar uma lapova e ele vai usar o mesmo personard em loa do primeiro contrato. E é V1, né? É V1. E ele e a gente usa asset V0 porque a gente tem que manter o mesmo asset ID porque Finopis tem vários controles lá.

**Renato Filippelli:** Так.

**Eduardo Costa:** Acho que depois a gente tem que para mudar assistente tem que rever essas regras de FINOPS e sobre person. Na teoria o fluxo de top é até mais fácil de usar V2,

**Renato Filippelli:** Вот.

**Eduardo Costa:** né? Porque desde o começo já é autenticado. Então,

**Marcelo Rodrigues (Marcelinho):** É, inclusive top é mais fácil realmente porque tem tem a V2 já porque pagou, né?

**Eduardo Costa:** isso.

**Marcelo Rodrigues (Marcelinho):** Quando é pago é dado confiável V2 mesmo.

  
  

### **00:10:22**

  

**Marcelo Rodrigues (Marcelinho):** Че?

**Renato Filippelli:** E qual que é a estratégia aqui? A gente começar a usar

**Aurelio Saraiva:** Olha,

**Renato Filippelli:** V2. Eh, quais desafios que a gente tem?

**Aurelio Saraiva:** o signal parece tá OK, tá?

**Renato Filippelli:** Eh,

**Aurelio Saraiva:** Mas a a dúvida é alto fim. Autofim. Quando a gente quiser colocar aqui, ela vai dar problema.

**Renato Filippelli:** mas qual que é o canal de entrada?

**Aurelio Saraiva:** Não sei se é um problema que a gente tem que pensar agora, tá?

**Renato Filippelli:** Qual que é o canal de entrada de

**Aurelio Saraiva:** Eh, eh,

**Renato Filippelli:** Tofim?

**Aurelio Saraiva:** VIPI também multienário, mas é via canal de parceria, né? Uma pessoa, tipo, eh, o logista lá na ponta preenchendo dados pelo cliente.

**Renato Filippelli:** Ele não seria um usuário consultor externo.

**Aurelio Saraiva:** Não,

**Marcelo Rodrigues (Marcelinho):** Não,

**Aurelio Saraiva:** ele não é creditos,

**Marcelo Rodrigues (Marcelinho):** ele é um outro

**Aurelio Saraiva:** ele é externo, né? Mas eu não posso confiar nele para editar o nome de uma pessoa que tem um contrato dentro de

  
  

### **00:11:12**

  

**Marcelo Rodrigues (Marcelinho):** externo.

**Aurelio Saraiva:** acreditas.

**Renato Filippelli:** No.

**Marcelo Rodrigues (Marcelinho):** A gente não confia nem no consultor, né? O consultor também não considera, né? Para criar person V2 nosso consultor interno precisa ser token de cliente,

**Aurelio Saraiva:** Não, não. O nosso consultor interno a gente a gente não,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** o nosso consultor externo a gente permite com que ele edite os dados de uma V2,

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Entendi.

**Aurelio Saraiva:** é porque tem rastreabilidade, tem uma série de coisa ali, né? Mas é é controle interno. Agora o problema é do logista é controle externo,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** né? Eu não sei se a autenticação foi feita. Eu não sei quem que a pessoa na ponta. Eu não sei se é um login compartilhado, eu não sei se é um frudador na frente com um cliente ali.

**Marcelo Rodrigues (Marcelinho):** Так.

**Renato Filippelli:** Boa. Oh.

**Eduardo Costa:** Yeah.

  
  

### **00:11:58**

  

**Eduardo Costa:** É,

**Renato Filippelli:** nesse cenário.

**Eduardo Costa:** é menos, é, fala que é menos crítico, mas até em B2B às vezes a gente se questionou sobre isso, né? Porque no fato no final quem vai enviar as informações eh não é o

**Renato Filippelli:** Fal

**Eduardo Costa:** cliente diretamente, né? A empresa, tal. B2B, a ideia é que ele repasse, mas tem um pouco de desconfiança, menor do que um parceiro, mas também, né?

**Marcelo Rodrigues (Marcelinho):** é que ainda é uma empresa, né? por trás num a pessoa, né? Mas

**Aurelio Saraiva:** Sim, mas ele mas a acaba acaba passando pelo pelo ladit, né? E no final, em algum momento, o cliente vai se autenticar,

**Marcelo Rodrigues (Marcelinho):** ainda

**Aurelio Saraiva:** né? Aufinha, eh, a pessoa pode chegar num ponto que ela só recebe o contrato para ser assinada.

**Eduardo Costa:** É, tem, eu acho que tem fluxos de B2B em auto equity que no meio da esteira ele pode enviar informações, como enviar documento, por exemplo. É, não sei se tem fluxo de atualizar algum dado assim, mas eu eu lembro do de documento que dá que tem um fluxo via API que chega documentos para pra história antiga.

  
  

### **00:13:03**

  

**Eduardo Costa:** Ja.

**Renato Filippelli:** É, conversando com acho que o Shinon, né, Aurélio, ele comentou que não tem essa funcionalidade, mas não tá ativo, pelo que ele comentou para dos parceiros ali do Aí, não sei se de fato

**Aurelio Saraiva:** Eh, tá, tá ativa. O que ele falou é que ninguém usa, ninguém sabe que existe e aí ninguém usa,

**Renato Filippelli:** Tu

**Aurelio Saraiva:** ninguém fez um estímulo para usar. Aí o pessoal tem tudo isso via portal ou às vezes manda o documento por e-mail, né, e o pessoal interno resolve manualmente, né? É que criaram uma fitma, mas nunca trabalharam para ser utilizada.

**Renato Filippelli:** boa. Aí trazendo o contexto do torre fim, né? Talvez o que a gente pode pensar aqui é numa camada intermediária para, sei lá, fazer um OTP do cliente para de fato a partir daí confiar no dado que tá vindo do consutor.

**Marcelo Rodrigues (Marcelinho):** Mas não é o problema que a gente falou lá da questão do momento do OTP da gente mostrar a oferta antes de fazer o OTP. Já não tinha discutido isso lá, que a experiência é que tem muito drop se a gente fizer o TP antes de passar a oferta.

  
  

### **00:14:17**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que o problema aqui não é só técnico, é muito de negócio também, sabe?

**Renato Filippelli:** É assim no cenário que a gente tem hoje de auto equity e deixa eu pensar consignado e consignado, como comentou, não teria problema a gente usar person.

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** O ponto é a experiência de autorrefim, talvez ela precisa ser ser avaliada

**Aurelio Saraiva:** Auto autofinta.

**Renato Filippelli:** autofim.

**Marcelo Rodrigues (Marcelinho):** mas eu falo até autorefim também. Eu acho que Autoeity também tem esse ponto. que o pessoal fala muito dessa questão. Imagina, a pessoa não tá nem autenticada, ela chegou aqui e pegou o empréstimo, foi estilo. Eh, eu vou pedir logo de cara,

**Renato Filippelli:** e

**Marcelo Rodrigues (Marcelinho):** faz um OTP aí. Lembra que o pessoal tinha essa resistência de não, não quero colocar OTP no início da esteira, eu quero primeiro mostrar ali e aí se a pessoa aceitar esse negócio, eu passo o ATP.

**Renato Filippelli:** a gente não tá para mudar isso. Marcelinho, por que que você trouxe a sua preocupação?

**Marcelo Rodrigues (Marcelinho):** Mas o V2, o critério para ter o V2 não é ter o ATP.

  
  

### **00:15:27**

  

**Renato Filippelli:** Não, ele já tá autenticado aqui no lead formis. Ele já, se ele tem um um cadastro, ele já fez o ele já autenticou. Na verdade, assim, se ele tem um account,

**Aurelio Saraiva:** É,

**Renato Filippelli:** ele precisa colocar senha ou colocar o TP para continuar.

**Aurelio Saraiva:** é que assim o a V2, tá? Ela só a gente eh o ponto crítico dela é itar dados, tá? não é usar ela, tá? Então, por exemplo, eu poderia criar em acquisition, tá? Um um lead, eu posso eu posso criar uma V1, não é um problema. Posso criar uma long, né, ali, eh, com a V1, com aquela versão da específica ali, posso montar, mostrar uma proposta pro cliente tranquilamente, tá? Eh, aí, OK, o cliente gostou da proposta, tá? Aí ele vai paraa próxima etapa que é de OTP. Ou eu poderia ter uma etapa ali, eh, confirme seu nome. Ah, o seu nome é tal. Aí, esse nome que eu preciso do ATP para poder editar na editar em person.

  
  

### **00:16:34**

  

**Aurelio Saraiva:** Aí eu vou ter que editar em person. Aí eu vou substituir essa versão que tá na Long application que era era uma V1. Agora passa talvez ser uma V2 se o cliente tiver autenticado. Senão ele continua sendo uma V1.

**Marcelo Rodrigues (Marcelinho):** Entendi. Mas a gente tem esse híbrido ainda de qualquer forma. Nasce V1 e só vira V2 depois que eu faço ATP.

**Aurelio Saraiva:** É, o maior problema do do da que a gente tem no processo híbrido é que em algum momento eh a gente tem que converter em V2 eh, por conta do dos fluxos de backoffice e da das etapas seguintes ali. Por quê? Esse da outra vez que eu tenho backofice ali, eu tenho um, e não sei exatamente onde que eu tô editando os dados, eu tenho que fazer todo aquele fluxo lá, né? Descobrir qual que é a versão da Long Application, eh, pegar o o a versão da Long Application de Person, né, lá, editar o dado, sobrescrever, gerar uma nova versão e depois persistir uma a versão analon application com correta. E aí, para cada data que eu edito, eu vou ter que fazer todo esse fluxo novamente, né?

  
  

### **00:17:40**

  

**Aurelio Saraiva:** Se eu tô com a V2, né, eu posso simplesmente escrever em person, tá? Pegar a versão salva e persist. Eu não tenho que fazer um workflow inteiro aí assim de update, né?

**Marcelo Rodrigues (Marcelinho):** Então, Não, mas eu não entendi então o que que é o gravar direto na V2. Eu não entendi esse ponto.

**Renato Filippelli:** H, a gente precisa nascer na V2, a nova esteira. Então, se a pessoa tá vind se é uma conta nova,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renato Filippelli:** a gente vai precisar criar dados na V2, porque a minha ideia aqui é de fato fazer a virada de chave 100% V2, não usar V1, intermediária da V1, como a gente tava comentando aqui. Então, vamos dizer assim, a gente tem a criação do lead na nova esteira lá pelo pré-filtro, né? Se a já pegaria person se existir. Se não, ele vai precisar criar, precisaria criar person V2.

**Marcelo Rodrigues (Marcelinho):** Então, for l nunca vai ter.

**Renato Filippelli:** Vai que agora o audio account passa

**Marcelo Rodrigues (Marcelinho):** Eh, é, agora passa, né?

**Renato Filippelli:** for.

  
  

### **00:18:48**

  

**Marcelo Rodrigues (Marcelinho):** Mas assim, pensando nos dois casos, né? É que assim, meu rece é ficar esse negócio híbrido, sabe? Ah, depende. Se o grande já tem, pega, se não tem, não pega. Aí fica hora é V1, hora V2. Aí vai ser pior ainda,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** minha sugestão é tudo dois, mas assim, o que que a gente faz até o OTP hoje? Acho que talvez a gente precisa se aprofundar um pouco mais.

**Marcelo Rodrigues (Marcelinho):** A gente mostra oferta,

**Renato Filippelli:** A gente pega Ah,

**Marcelo Rodrigues (Marcelinho):** né? Toda.

**Renato Filippelli:** não, mas eu não sei se tem atualização de dados na person.

**Marcelo Rodrigues (Marcelinho):** A gente cria tudo e mostra oferta.

**Renato Filippelli:** Não poderia ter o uso.

**Marcelo Rodrigues (Marcelinho):** Na verdade, o processo de OTP só, eu acho, né? O processo de OTP eu acho que é o único que altera coisa,

**Renato Filippelli:** Oi.

**Marcelo Rodrigues (Marcelinho):** né? Que permite alterar, que permite alterar o e-mail, né?

  
  

### **00:19:27**

  

**Marcelo Rodrigues (Marcelinho):** O próprio processo, né? OP.

**Renato Filippelli:** Sim.

**Aurelio Saraiva:** Ed, fala aí.

**Eduardo Costa:** Então, se o CPF, o e-mail nunca chegou na Creditas, né? Hoje o comportamento é na primeira vez que for feito um cadastro para ele no leador, vai ser criada uma conta automaticamente. E aí, nessa ideia a gente já incluiria esses dados em um person V2. Eh, só que a gente não tem nenhuma garantia que esses dados são válidos, né? Porque eu posso pegar um CPF, um e-mail qualquer, fazer uma combinação maluca. Inclusive esse cliente ele pode ser reprovado já no APQ porque os dados são totalmente inconsistentes. E aí no final a gente vai ter um registro em person V2 que tipo não não tem nenhuma garantia que o dado é correto. Isso não pode ser um problema lá pro futuro quando a gente olhar V2 e putz, será que esse dado é válido ou não?

**Aurelio Saraiva:** É que eu acho que a a V2 ela tá mais como um dado ah de um usuário autenticado do que dado verificado.

**Eduardo Costa:** É que se for pensar assim,

**Marcelo Rodrigues (Marcelinho):** É,

**Eduardo Costa:** autoec sempre autenticado na história.

**Aurelio Saraiva:** Hã?

**Marcelo Rodrigues (Marcelinho):** é sim o pass,

  
  

### **00:20:40**

  

**Eduardo Costa:** sempre foi complicado porque na primeira vez ele queria conta automático,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** É,

**Eduardo Costa:** então sempre Oi,

**Aurelio Saraiva:** sim, sim. Teoricamente sempre poderia ser V2, tá? E aí, eh, só que aí, eh, só que o a gente tem um outro problema aqui que Eh, o que que a gente faz com os dados que já existem, tá? O maior assim, violão do negócio aqui é o leitor, tá? Porque assim, o leform começa a preencher os dados e assim ele não traz os dados que estão em parça, sabe? A pessoa coloca outro nome ali, coloca outro endereço, coloca outras informações. Aí chega ali na etapa de de autoon, né, que a gente vai pegar os dados de acquisition e vamos supor que a gente dê permissão para auto long escrever em person, né? eh, sozinho, tá? Eh, mesmo que o usuário tenha feito o OTP aqui, significa que o usuário não sabe os dados que estão na V2 e ele sabe só os dados que ele acabou de preencher. E aí, simplesmente eu vou pegar os dados que ele acabou de preencher e vou substituir, sabe?

  
  

### **00:21:50**

  

**Aurelio Saraiva:** Sendo que às vezes o nome dele na V2 estava mais completo do que o nome que ele no leit for. né? De forma, ele pode botar um nome em qualquer, sabe? E aí a gente, como é que a gente lida com merge desses dados, tá? Eu acho que não é o problema que a gente vai conseguir resolver, tá? Isso é um problema do de fluxo de em geral aqui, tá? Eh, mas tem esse problema, tá? E tem o outro que é eu posso começar com a V1, tá? Com os dados XPTO ali, tá? É, ó. Eh, tá aqui todos os dados, nome, endereço, renda, tudo mais. E aí, beleza, gerei ali price, gerei a oferta do cliente, cliente selecionou a oferta, eu fiz o OTP agora. Nessa que eu fiz o TP, eu poderia eh converter a pers V1 que ele acabou de utilizar numa V2, né? Só que aí eu entro no mesmo processo aqui. É, eu vou substituir dados da V1 que veio de uma camada não autenticada antes, né?

  
  

### **00:22:51**

  

**Aurelio Saraiva:** porque ele teoricamente ele vio de uma camada autentificada diretamente para V2, né? Só a partir do momento que fez uma autenticação, tá? Eh, pode ser um problema, pode não ser um problema, tá? Mas eh isso é um cenário que pode ocorrer, tá? Ou ou simplesmente eh a gente simplifica o fluxo, né? corre um risco, corre o risco da da divergência de de informação e permite com que sempre que autenticar a gente sobrescreva os dados da V2, mesmo sabendo que poderia sobrescrever um dado que realmente foi validado, a gente poderia também assumir esse risco aqui como uma opção, tá? Eh, sei, tem vários caminhos, tá?

**Marcelo Rodrigues (Marcelinho):** a gente já enfrentar esse problema hoje, né? No fundo, assim, de certa forma, quando a gente faz o ATP lá, o V2 inclusive até sobrescreve V1. a gente tem que fazer aquela repescagem lá com a versão anterior para sobrescrever os dados, né?

**Aurelio Saraiva:** Isso não, mas ele sobra escreve, né? E ele ele sobra escreveu um para manter a árvore de de log de edições,

  
  

### **00:23:57**

  

**Renato Filippelli:** M.

**Aurelio Saraiva:** tá? Eh, sequenciais, né? Tipo 1 2 3 4 5, né? E ele não ficar pulando 1 2 3 10 30 40,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renato Filippelli:** Ка.

**Marcelo Rodrigues (Marcelinho):** mas o problema de sobrescrever já existe hoje,

**Aurelio Saraiva:** né?

**Marcelo Rodrigues (Marcelinho):** tipo que a gente faz uma correção na mão quando tem o ATP. Terminou o OTP, eu vou lá, pego de volta lá os dados e e complemento, né?

**Aurelio Saraiva:** É, mas mas seria diferente, tá? Assim, se a gente sobrescrevesse os dados da V2, tá? Não é que eu vou estar sobrecrevendo V2. V2 não permite fazer isso. Aí eu vou estar sobrecrevendo campo a campo. Ainda assim eu seria seria micro eh microalteração versus eh alterações completas que nem acontece na V1, tá? Hoje quase praticamente todos os produtos ou faz um pet completo dos dados ou faz um put. E aí é toda a informação que eu tinha de histórico, eu perco essas informações como ali até os dados que eu não estava utilizando, sabe?

  
  

### **00:24:59**

  

**Aurelio Saraiva:** A V2 não, a V2 eu não consigo fazer esse processo. Então é, se eu tiver que converter uma V1 para V2, tá? Eh, eu vou ter que fazer várias requisições para V2 para poder fazer update. Eu vou ter que fazer um update só para corrigir o nome, o nome, data de nascimento, gênero da pessoa, por exemplo. Eu tenho que fazer eh uma request para inserir dados do contato. Eu tenho que fazer outra request para inserir endereço, outra request para inserir informações de renda, né? E, ou seja, para cada grupo de informação, eu tenho que fazer uma request para persona, tá? Então, por isso que ele acaba sendo eh alterações atômicas, né, versus AV1, que é a alteração big bank que eu mando pelo completo, né?

**Marcelo Rodrigues (Marcelinho):** Mas como é que funciona?

**Aurelio Saraiva:** Não tem o risco de eu sobrecrever os dados completos, né?

**Marcelo Rodrigues (Marcelinho):** Mas então a gente nunca atualiza V2. Esse é o ponto, tipo, hoje na esteira nova, quando ou a gente gera V2 em cima da V1,

**Renato Filippelli:** Tem o merge no final lá em contratos.

  
  

### **00:26:00**

  

**Marcelo Rodrigues (Marcelinho):** então é em cont, não é?

**Renato Filippelli:** Isso até passar tudo,

**Marcelo Rodrigues (Marcelinho):** puxa,

**Renato Filippelli:** né, da da V1. Aí aquela versão vai ficar oficial na V2.

**Marcelo Rodrigues (Marcelinho):** contra que já faz esse trabalho, então ela fica pontualmente atualizando grupo por grupo.

**Renato Filippelli:** ali acho que é mais hard mesmo. É, assume tudo que tá na V1 porque passou em tudo, né? todas as políticas, todas as validações, aquilo virou uma informação fidedigna ainda.

**Aurelio Saraiva:** É, e lá tem um end point interno de de person, tá? Ele faz isso, ele pega os dois pelo e faz o merge, tá? Eh, tá interno, não tá não tá por fora isso.

**Marcelo Rodrigues (Marcelinho):** А

**Aurelio Saraiva:** Mas, por exemplo, se a gente vai fazer por aqui, a gente precisa fazer esse update por aqui, né? Eu acho que não usar o end point de merge. Eu acho que seria, não sei, eh, teria que ver os PR e contras aí.

**Eduardo Costa:** M.

**Renato Filippelli:** Mas eh eu não vejo necessidade de fazer atualização. se a conta já existe, se a pessoa já existe aqui dentro.

  
  

### **00:26:59**

  

**Renato Filippelli:** Porque o lead form hoje ele não traz

**Marcelo Rodrigues (Marcelinho):** Então o leform nem pode trazer dados da pessoa. Esse é o ponto.

**Aurelio Saraiva:** É, então aí que tá. Aí ele vai preencher o zero. É o que eu falei,

**Marcelo Rodrigues (Marcelinho):** Isso

**Aurelio Saraiva:** ele substituiu o dado por uma informação que ele nem sabe que qual é que é qual que tá lá.

**Marcelo Rodrigues (Marcelinho):** sempre

**Eduardo Costa:** Esse comportamento que obriga a existe a criar uma conta depois que cria um lead, isso é uma um requisito legado. Era por causa do core, porque o core precisava ter uma conta do tipo customer, senão nada ia funcionar e tudo mais. E aí, por um lado, é ruim que a gente tá replicando esse mesmo comportamento uma numa nova estrutura. Eh, eu eu eu tenho esse receio de quanto mais a gente adiar mexer coisas em acquisition, a gente replicar alguns comportamentos, porque na primeira vez que um cliente chega até a

**Aurelio Saraiva:** Угуm.

**Eduardo Costa:** gente sem ter validado nada, eh, aqui assim, acho que tem que ter a conta, mas deveria ser um outro status, né?

**Marcelo Rodrigues (Marcelinho):** eh

**Eduardo Costa:** Não deveria acertar conta final porque a pessoa nem validou e-mail, nem validou telefone.

  
  

### **00:28:12**

  

**Eduardo Costa:** Enquanto isso,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Costa:** ela deveria ser, sei lá, só um leíde, um prospecto, alguma coisa assim. Mas eu sei que isso é uma discussão grande que a gente tá adiando há muito tempo, mas só só retornando esse contexto, né? Tipo, eh, tinha essa obrigatoriedade para as coisas continuarem funcionando depois.

**Aurelio Saraiva:** É,

**Eduardo Costa:** Ok.

**Aurelio Saraiva:** eu assim e concordo, mas eu acho que essa discussão não vai sair do lugar, tá? Porque existe muito, muito bloqueio com relação à esteira antiga, tá? Eh, na verdade a esteira atual, né? Eh, simplesmente mudar isso aí ali significa que é um um grande reflexor na estrutura de da da esteira atual para ela funcionar. E tem uma série de dependência, não só de da criação da nossa conta, mas tem o custom ali, tem outros vínculos ali assim, cara, que gerariam uma complexidade alta, né? Eh, eu acho que vale a gente rever isso aí depois que a gente fazer a migração paraa nova paraa nova estrutura, sabe? Porque vai ser mais fácil da gente refatorar aquisition na usando usando o só esteira nova do que tentar fazer a esteira antiga funcionar, sabe?

  
  

### **00:29:25**

  

**Marcelo Rodrigues (Marcelinho):** Mas aí você fala bem longo prazo, né? A gente tá planejando ir até 90%, certo? E depois que TLO vai continuar com

**Aurelio Saraiva:** Não,

**Marcelo Rodrigues (Marcelinho):** 100%.

**Aurelio Saraiva:** a gente vai até 90%. É que assim, esse 90% ele é um número mágico, tá?

**Marcelo Rodrigues (Marcelinho):** Sim, sim.

**Aurelio Saraiva:** não é um eh tipo o que o que a gente refere assim, 90% do volume da originação, os outros 10% são usas que são manuais na esteira, que são assim são os cornes, tão específico que talvez a gente tenha que verificar Yeah. o quanto que vale a pena a gente automatizar, o quanto que vale a pena a gente descartar esses clientes, tá? Não significa que a Tol vai assumir esses 10% depois para para assumir. Significa que a gente chega no ponto de decisão no final que é, cara, esses 10% aqui de de us case aqui, não vale a pena a gente fazer o esforço de atualizar porque é tão manual que não resolve, não vale a pena.

**Eduardo Costa:** E aí assim, a gente quer começar a usar persona gente começar a ter dados que foram validados nessa nova estrutura de V2 ou só por uma questão de reduzir complexidade técnica?

  
  

### **00:30:42**

  

**Eduardo Costa:** Porque atuar nisso agora e não quando chegar nos 90 ou mais para frente? Qual que qual que é a ideia?

**Renato Filippelli:** Boa. a gente tá com contexto de operações assistidas pros consultores,

**Marcelo Rodrigues (Marcelinho):** Что?

**Renato Filippelli:** formalização, crédito, avaliar eh casos onde a vistoria não foi aprovada automaticamente na política, documento de residência também. Então tem alteração de dados de usuário nesse nesse escopo. O que acontece? Se a gente começar se a gente não normalizar essa parte de de person, pode existir dados alterados em na base de clientes, que é na person V2, que não vai ser replicado na low application nessa esteira. e vai trazer a complexidade de como que a gente sempre fica escutando esse evento de personar todas as low application em andamento, sabe? Esse sincronismo de dados,

**Eduardo Costa:** né?

**Renato Filippelli:** basicamente.

**Eduardo Costa:** E até perigoso assumir que, tipo assim, ah, eu solou application e a minha person atualizou, então já vou considerar a versão nova,

**Marcelo Rodrigues (Marcelinho):** É,

**Eduardo Costa:** né?

**Marcelo Rodrigues (Marcelinho):** então não tem como. A versão justamente é para evitar isso, né? tipo o que outro produto escreveu e para isolar

  
  

### **00:31:54**

  

**Eduardo Costa:** É,

**Renato Filippelli:** É,

**Eduardo Costa:** é o cenário super errado,

**Renato Filippelli:** mas assim, mas a Person V2,

**Marcelo Rodrigues (Marcelinho):** isso.

**Renato Filippelli:** a gente tá entendendo, a Person V2, em tese deveria ser a base oficial. acreditas mesmo, sabe?

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** A

**Marcelo Rodrigues (Marcelinho):** mas aí aí a gente vai ter vai confiar cegamente,

**Renato Filippelli:** gente

**Marcelo Rodrigues (Marcelinho):** tipo, eh, a

**Renato Filippelli:** ela é uma, foi até uma discussão que a gente começou a ter.

**Marcelo Rodrigues (Marcelinho):** inversão,

**Renato Filippelli:** Vale a pena ter versão ou a parção V2 de fato é oficial, sabe? É tipo ela por si só.

**Aurelio Saraiva:** Ah, não, a V2 precisa de versão ainda,

**Marcelo Rodrigues (Marcelinho):** galera.

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** Então,

**Aurelio Saraiva:** Precisa sim,

**Marcelo Rodrigues (Marcelinho):** eu acho que sim.

**Aurelio Saraiva:** precisa de verão. A versão ela ela foi criada pra gente ter uma foto daquela pessoa em

**Renato Filippelli:** Ja.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Aurelio Saraiva:** determinados estágios da operação, tá?

  
  

### **00:32:46**

  

**Aurelio Saraiva:** Então a gente salvou essa informação por causa disso. Ou seja, eu sei exatamente qual que é os dados da pessoa no momento da assinatura do contrato. Não sei exatamente qual que é os dados da pessoa no momento da análise de de crédito. né? E assim por diante no processo, né? Senão daqui a dois anos essa pessoa continua editando dados.

**Renato Filippelli:** Não,

**Aurelio Saraiva:** Aí eu olho pros dados da Lication, olho pros dados do contrato e todos eles começam se atualizar sozinho. Eu não sei exatamente qual que eram as informações que tinha na

**Renato Filippelli:** não. Perfeito.

**Aurelio Saraiva:** época.

**Renato Filippelli:** O que eu quis dizer é assim, uma atualização na Peron V2, se tem alguma proposta em andamento, a gente não poderia assumir que essa informação poderia ser atualizado nas propostas em andamento, sabe?

**Aurelio Saraiva:** Ah,

**Renato Filippelli:** porque ela foi alterada via consultor ou via cliente.

**Aurelio Saraiva:** poderia não

**Renato Filippelli:** É uma informação quente.

**Marcelo Rodrigues (Marcelinho):** Então,

**Aurelio Saraiva:** poderia

**Marcelo Rodrigues (Marcelinho):** mas aí acho que tem essa a questão,

**Renato Filippelli:** A

  
  

### **00:33:33**

  

**Aurelio Saraiva:** Ja.

**Marcelo Rodrigues (Marcelinho):** a validação é global? O produto A tá super alinhado com o produto B ou eu tenho diferenças de confiabilidade?

**Renato Filippelli:** é que produto aqui, na verdade, a gente tá falando de pers V2, né? uma base única assim,

**Eduardo Costa:** Mas assim, você se tira confortável em atualizar para tudo, inclusive para alto fim, ou no começo a gente poderia ativar isso só para alguns produtos, sabe?

**Aurelio Saraiva:** Não, mas é que no final a gente vai ativar só para quem tá consumindo V2, né, teoricamente, né? Eh, assim,

**Eduardo Costa:** Tá.

**Aurelio Saraiva:** se a gente passa a usar esse novo mecanismo, né, ou seja, a nova modernização, vai usar V2 em todo o processo.

**Eduardo Costa:** A,

**Aurelio Saraiva:** E aí é esse update só vai ocorrer para Autock.

**Eduardo Costa:** tipo,

**Aurelio Saraiva:** A hora que consignado vir e usar 100% o LC, porque ele ainda não usa alguns processos deor, ele vai passar a utilizar também, né, esse novo modelo, ou seja, vai ser agativo e eh é vai ser vai ser agativo conforme a migração para nova esteira, né?

**Eduardo Costa:** Eu acho que se a gente conseguir restringir a autoequity, aí eu me sentiria mais confortável em habilitar isso.

  
  

### **00:34:46**

  

**Marcelo Rodrigues (Marcelinho):** Ja.

**Eduardo Costa:** E aí os demais produtos só usariam esse modelo conforme eles forem fazendo essa adesão do da nova arquitetura.

**Aurelio Saraiva:** É, mas eu eu assim eu também eu também não sei,

**Eduardo Costa:** Oh.

**Aurelio Saraiva:** tá? Eh, se a gente já faz o update direto, tá? Em na longation, tá? ou se a gente deveria fazer update eh a partir do momento que a a LAP ela avança estágio, tá? Garantir que ela, por exemplo, assim, se ela se a se a L application, ela parou na análise de crédito e tá lá na análise de crédito há 30 dias, a proposta tá em andamento ainda, né? Eh, eu não sei se múltiplas edições de dados de Pon ao longo desses 30 dias deveria atualizar aquela L application. Ela tá ativa

**Eduardo Costa:** Mas ela tá ativa ainda.

**Aurelio Saraiva:** ainda.

**Eduardo Costa:** Por que que não deveria atualizar?

**Aurelio Saraiva:** eh por causa do histório. colher assim do da etapa que ela tá naquele momento.

**Eduardo Costa:** Mas aí quem que qual que seria o trigger,

**Aurelio Saraiva:** Так.

**Eduardo Costa:** quem queria ter gerado essas mudanças, né?

  
  

### **00:36:08**

  

**Eduardo Costa:** poderia ter algum cenário que pode ficar parado e ainda se o cliente acessa uma hub da vida e fica atualizando o dado.

**Aurelio Saraiva:** Угуm.

**Eduardo Costa:** Aliás, eh pode acontecer de ter uma uma originação que tá em andamento e digamos que o cliente tem que fazer a vistoria, ele não fez e ele pode demorar duas semanas se ele quiser. No mesmo tempo esse cliente pode abrir o app da Creditas e sei lá editar o endereço dele que é person V2. Esse é um caso que vai acontecer. Então ele atualizaria automaticamente os dados da da dessa L application que tá em aberta. É um de case muito específico, né? Mas só para validar o fluxo.

**Aurelio Saraiva:** É, é que eu atualizaria os dados da de personação de step. Então, se eu tenho se eu tenho movimentação de step, eh eh eu eu manteria sempre a L application com a última informação, tá? Até porque, tá, eh, eu acho que vai, eh, a gente sobrecarregaria long edição de person, eu emiti um evento, pegar aquele person, bater na base de dados de long, descobrir quais são as propostas que existe para aquela persam ativas numa numa estrutura que é Jon B, né, e para saber se eu atualizo ou não essa informação, né, e o volume de edições de dados de Pesso é altíssimo, não é baixo, né?

  
  

### **00:37:40**

  

**Aurelio Saraiva:** Eh, tipo, o processo de long escutar eventia que ter talvez outra estratégia, né? Por isso que eu tinha pensado na despep, tá? Toda vez que avançar step, a gente manter atualizado, né?

**Renato Filippelli:** Então, na prática, o orquestrador emitindo o novo step e alguma coisa ter um trigger para fazer um c da

**Aurelio Saraiva:** É porque imagina o seguinte, olha,

**Renato Filippelli:** person.

**Aurelio Saraiva:** eu eu tenho matéria de formalização, tá? Que é de residência. Aí o consultor de formalização, ele foi lá e teve que digitar o dado dado de perso. Editou endereço,

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** corrigiu.

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** Ele tem que dar a tarefa como concluída.

**Renato Filippelli:** Угу.

**Aurelio Saraiva:** ele dar a tarefa como concluída, ele vai eh atualizar a person e vai seguir o fluxo. Ou seja, eu vou pegar a última versão que tá lá em P e vou seguir o fluxo.

**Renato Filippelli:** Угу.

**Aurelio Saraiva:** Aí vai ocorrer aí criou uma nova step de, vamos supor, de análise de eh análise de, sei lá, alguma política.

  
  

### **00:38:54**

  

**Aurelio Saraiva:** Eu queria uma step. Essa STEP, ela sempre vai ser criada.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Aurelio Saraiva:** eh verificando a a person mais atualizada e aí ele vai manter atualizado isso no application. é mais fácil eh o custo o custo de a cada vez que eu atualizo uma step, ter que bater em person e consultar a última versão da V2 é mais barato do que Long Application escutar paron e no banco de dados todas as vezes.

**Marcelo Rodrigues (Marcelinho):** É, a ideia é que acho que person é meio global, né? A gente só registra qual que era a foto naquele momento, né? E a gente trabalha sempre com latest na prática. A gente só usava pré-histórico. Seria essa ideia, né?

**Aurelio Saraiva:** Sim.

**Marcelo Rodrigues (Marcelinho):** Então aí o momento acho que deveria ser o start do step, né? o momento correto de pegar e atualizar essa version, porque é o momento que o meu sistema vai começar a trabalhar nessa versão. Quando ele der o leest essa versão que se eu fizer na no step concluído, aí a gente tem uma inversão,

**Aurelio Saraiva:** Ah,

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:40:15**

  

**Aurelio Saraiva:** pode ser porque aí é um, vamos supor o analista de formalização, olhando pela tarefa endereço, tá? Ele concluiu a etapa de endereço. Nessa que ele concluiu a etapa de endereço, ele ele vai criar uma nova step no orquestrador que obrigatoriamente vai startar algum fluxo, correto? Então, antes de startar o fluxo, ele garante que ele tá usando sempre a a parça mais atualizada.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renato Filippelli:** na verdade, antes de criar o pending da tarefa da próxima tarefa, tem que ter esse

**Marcelo Rodrigues (Marcelinho):** Isso no momento do pending.

**Renato Filippelli:** s.

**Marcelo Rodrigues (Marcelinho):** É, vou criar o pending, talvez. Eu não sei se o orquestrador fazendo isso, né? Ele já fazer eh essa ação antes dele marcar como pending,

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ele manda um sinal ali de olha, atualize a LAP aí de alguma forma.

**Aurelio Saraiva:** É, não, mas eu acho que se for isso aí tem que tá dentro da L application, tá? Uma regra de negócio lá dentro, tá? Então,

  
  

### **00:41:16**

  

**Marcelo Rodrigues (Marcelinho):** Quando, quando ela receber,

**Aurelio Saraiva:** no momento que interna não um processo

**Marcelo Rodrigues (Marcelinho):** né? Quando a

**Aurelio Saraiva:** externo.

**Marcelo Rodrigues (Marcelinho):** lapi

**Aurelio Saraiva:** Claro, a gente coloca o filtro ali que é só autocket, né?

**Marcelo Rodrigues (Marcelinho):** isso, quando ela receber um step pending, ela vai lá e atualiza a versão da Porso.

**Aurelio Saraiva:** Isso antes dela inclusive emitir o evento, né?

**Renato Filippelli:** para garantir que o próximo

**Aurelio Saraiva:** garantir que o processo

**Marcelo Rodrigues (Marcelinho):** Boa.

**Eduardo Costa:** É,

**Aurelio Saraiva:** de

**Eduardo Costa:** ficando na low application é bem simples de implementar,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renato Filippelli:** B

**Aurelio Saraiva:** Mas faz sentido fazer

**Marcelo Rodrigues (Marcelinho):** Eu

**Eduardo Costa:** inclusive inclusive dá para habilitar ou não, não só em alto, mas para um tipo de operação, sei lá, eu quero testar só em fortilo primeiro, dá para deixar a regra lá. M.

**Marcelo Rodrigues (Marcelinho):** acho que faz sentido sim. Eu acho que aí a LAP tá começando a entrar mesmo. Plataforma. Olha, eu sou uma plataforma de controle de dados de originação, né?

  
  

### **00:42:06**

  

**Renato Filippelli:** Так.

**Marcelo Rodrigues (Marcelinho):** Um conceito que a person, na verdade, a gente só registra a versão da person para histórico e não para tomar tipo, ah, não é confiabilidade, né? Mas isso o requisito é ter a persona gente fazer esse confiar sempre na personada, né?

**Aurelio Saraiva:** É porque eh porque só tô na V1, né? Eu tenho um monte de produto sobre escrevendo informação, né? Aí eu não consigo confiar na na última versão. Aí,

**Marcelo Rodrigues (Marcelinho):** É a V2

**Aurelio Saraiva:** por exemplo, aí aí a Ligation, ela tá na versão 10.

**Marcelo Rodrigues (Marcelinho):** teoricamente

**Aurelio Saraiva:** Parece só tá na versão 20. E aí, como é que eu descubro qual que é a versão da 10 para 20 que eu deveria me

**Marcelo Rodrigues (Marcelinho):** é que assim, boot ainda pode acontecer,

**Aurelio Saraiva:** basear?

**Marcelo Rodrigues (Marcelinho):** né? que é o exemplo que o Idu deu. Ele foi lá, atualizou alguma coisa lá por fora. É, se bem que o o do que o Idu colocou é uma atualização solta, né?

  
  

### **00:43:08**

  

**Aurelio Saraiva:** Não, mas eu poderia também ter, mas assim, se todo mundo tá usando V2,

**Marcelo Rodrigues (Marcelinho):** Mas

**Aurelio Saraiva:** né? Isso me parece menos problema, porque o choque de de ter dois produtos rolando ao mesmo tempo é é baixíssimo, acreditas? Por isso que eu tô dizendo,

**Marcelo Rodrigues (Marcelinho):** é

**Aurelio Saraiva:** talvez vha a pena a gente correr o risco de assumir o risco de que talvez a gente tenha algum ponto de divergência, né, e usar a V2, né, como ponto central de tudo,

**Marcelo Rodrigues (Marcelinho):** verdade.

**Aurelio Saraiva:** eh, do que às vezes ficar tentando resolver todos os cases para garantir que não tenha perda de dados. A gente vai ter perda de dados nesse cenário,

**Marcelo Rodrigues (Marcelinho):** Sim. Enfim.

**Aurelio Saraiva:** sabe? E histórico a gente tem, a gente sabe exatamente em que editou, o momento que editou, né? E a gente resolve a medida que a gente vai avançando, vai vai resolvendo, né? Aí alto fim é a hora que a gente for para o alto fim, a gente tem que pensar no alto

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Aurelio Saraiva:** fim.

  
  

### **00:43:53**

  

**Marcelo Rodrigues (Marcelinho):** Não faz sentido. M.

**Eduardo Costa:** A a ideia continua sendo o próximo passo, não sei se próxima reconsignado home, mas autofim seria depois de home ainda que a gente mexeria na nova esteira.

**Aurelio Saraiva:** Eh, não, não, depois de home, tá, Ed? Poderia ser em paralelo, tá? Porque assim, se a gente faz o processo bem feito aqui com Autocket,

**Eduardo Costa:** Угуm.

**Aurelio Saraiva:** tá? Vamos supor que a gente desligou a esteira antiga, tá? Deveria ser simples eu recriar o produto de alto fim. Deveria ser simples, cara. Tudo, eu tenho tudo ali.

**Marcelo Rodrigues (Marcelinho):** ST

**Aurelio Saraiva:** Eu tenho tudo ali. Eh, eu, eu poderia assim criar um novo producte, um novo orquestrador. Eu deveria ser capaz de criar o produto de alto fim, assim, eh, assim, em 1/3 do tempo de autoec,

**Eduardo Costa:** Угу.

**Marcelo Rodrigues (Marcelinho):** Ele já é totalmente aderente pelo plano for,

**Aurelio Saraiva:** sabe? E e não só isso,

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:44:43**

  

**Aurelio Saraiva:** né? Eh, isso evitaria a gente ter que migrar ao fim para pra plataforma. Eu não preciso migrar autofim, plataforma, sabe? Lembra aquele cenário todo ali que a gente tinha conversado, Edo, de Vero, todo o processo ali assim de migrar os componentes talvez Talvez eu não precise,

**Renato Filippelli:** Так.

**Aurelio Saraiva:** sabe? Talvez eu só recrie o produto dentro da nova plataforma mesmo.

**Marcelo Rodrigues (Marcelinho):** E a Tofin não tem top, né?

**Aurelio Saraiva:** Acho que

**Eduardo Costa:** Não,

**Marcelo Rodrigues (Marcelinho):** Eu acho que isso que tem algum produto de recorrência ou não?

**Aurelio Saraiva:** não.

**Marcelo Rodrigues (Marcelinho):** sempre é força de L como se fosse

**Eduardo Costa:** autofim não tem. A maior diferença de autofim é a questão de contrato formalização,

**Marcelo Rodrigues (Marcelinho):** é

**Eduardo Costa:** né? que eles primeiro assinam o contrato, depois formaliza. Essa é o que muda muito, bastante.

**Marcelo Rodrigues (Marcelinho):** Uhum. Cara,

**Renato Filippelli:** Em teoria,

**Marcelo Rodrigues (Marcelinho):** acho que eu li que a trava é BSP,

**Eduardo Costa:** Mas é

**Renato Filippelli:** estamos,

**Aurelio Saraiva:** Come?

  
  

### **00:45:31**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** mas estamos caminhando para isso,

**Eduardo Costa:** isso.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** justamente antecipar isso, tá no orquestrador.

**Eduardo Costa:** Inclusive o pessoal sempre vira e mexe o pessoal quer testar isso em auto equity.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Eduardo Costa:** É que o pessoal não quis testar mais porque sempre foi difícil,

**Renato Filippelli:** M.

**Eduardo Costa:** né? E aí quando foram fazer esses testes foi muito no manual, assim, dependia dos consultores. Então não duvido que uma vez que a gente tá rodando na esteira nova, o pessoal vai começar a querer fazer alguns testes de mudar fluxo assim e uma B mesmo.

**Renato Filippelli:** Estamos caminhando para V2. Acho que o ponto principal ainda é como a gente faz a criação do do lead na nova esteira, se a gente já faz na V2 desde o começo. Acho que é mais isso que eu fiquei na dúvida.

**Marcelo Rodrigues (Marcelinho):** Então acho que a criação mesmo não dá, né? A gente tem que fazer outro EP antes, não é?

**Renato Filippelli:** Eu o minha sugestão caiu na no Auto Lance, ele é um serviço que chegou autenticado de alguma forma porque passou pelo Lead Form ou eu criou ou é um usuário que tá chegando ou já existe.

  
  

### **00:46:41**

  

**Renato Filippelli:** A partir dali ele faria um um merge das informações para V2 e já estaria 100% na V2.

**Aurelio Saraiva:** Eh,

**Marcelo Rodrigues (Marcelinho):** Pinho.

**Aurelio Saraiva:** eh, eu acho que eh a gente deveria tirar autoacte long aí do do update criação de pers, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** Talvez a quisitionar

**Aurelio Saraiva:** tipo, eu eu deveria fazer isso na camada de BFF,

**Marcelo Rodrigues (Marcelinho):** direto,

**Aurelio Saraiva:** a partir do momento que eu tenho o toque do cliente.

**Marcelo Rodrigues (Marcelinho):** porque acquisition que tá controlando, né? O lead form lá é desse escupo de acquisition, né? Não é acquisition que deveria já criar V2.

**Aurelio Saraiva:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então, porque realmente ele tem o o token lá do usuário que tá no leform mesmo que é passwordless, mas ele tem o token

**Aurelio Saraiva:** Se ele tem o token do cliente, eu acho que ele que tem que criar V2, tá? Porque o que senão o que vai acontecer, ô Renato? Eh, todo update em persons. Eu nunca vou ter rachabilidade que a edição foi feita pelo client.

  
  

### **00:47:44**

  

**Aurelio Saraiva:** Por quê? Porque e o processo roda em background. Eu não consigo nem passar secret de informação.

**Renato Filippelli:** A gente tem a tração de dados no lead form ali dados adicionais, mas na criação de fato aqui da da Lap ficaria com a cutiloso mesmo, tá? Eu vou.

**Eduardo Costa:** Só um ponto,

**Aurelio Saraiva:** Sì.

**Renato Filippelli:** Falei.

**Eduardo Costa:** só um ponto de atenção que a criação de person em acquisition, ela é assim, ela emite o evento que é completo. Aí ele ele ouve isso e cria person. Então, no momento que ele tá criando person, alguém já pode estar consumindo o evento do lead completo e, sei lá, pode acontecer ainda do de personado. Então, se se a gente quer realmente ter uma premissa que só vai chegar levez que tem a persona, talvez a gente deveria garantir que siga uma ordem, né, para fazer isso.

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** Não,

**Marcelo Rodrigues (Marcelinho):** esse é um bom ponto, né? Tem algumas

**Eduardo Costa:** Inclusive eles usam aqueles eventos de Spring,

**Marcelo Rodrigues (Marcelinho):** restrções,

**Eduardo Costa:** sabe? Que se perder perdeu que não

**Marcelo Rodrigues (Marcelinho):** é esse aqui é o pior, né?

  
  

### **00:48:58**

  

**Eduardo Costa:** é é o famoso não deu problema até

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Eduardo Costa:** hoje, mas é meio frágil assim. Então talvez vale só revisitar isso lá em Aquisition.

**Renato Filippelli:** mas o produto principal a gente não mexer aquele

**Eduardo Costa:** Ah, eu só fico um receio de para alguns casos a gente esperar que tenha person se ainda tiver o controle do nosso lado, do tipo, se não tiver eu vou lá e crio, tudo bem. É mais para se a gentear

**Aurelio Saraiva:** Não, mas é, mas e a gente vai precisar o o que eu não posso fazer na V2 é escrever ela

**Eduardo Costa:** 100%.

**Aurelio Saraiva:** em processo background. Esse que é o maior problema.

**Marcelo Rodrigues (Marcelinho):** essa treta e até em acquisition essa arquitetura já não atende.

**Eduardo Costa:** Hum.

**Marcelo Rodrigues (Marcelinho):** Teria que gravar sincronamente no complete se a gente fosse fazer

**Eduardo Costa:** Isso.

**Marcelo Rodrigues (Marcelinho):** isso.

**Eduardo Costa:** Depois que ele gera o token, né? Já tem o token na

**Aurelio Saraiva:** Eh,

**Marcelo Rodrigues (Marcelinho):** Isso porque vem da request do usuário quando ele vai dar o complete lá.

**Eduardo Costa:** mão.

**Marcelo Rodrigues (Marcelinho):** Opa, pera aí, deixa eu gravar persono, sincronamente. Aí depois pega e aí roda em background.

  
  

### **00:49:58**

  

**Marcelo Rodrigues (Marcelinho):** É uma quebra de mudança mesmo, tipo de

**Eduardo Costa:** É porque eu acho que o pessoal às vezes tem medo.

**Marcelo Rodrigues (Marcelinho):** comportamento.

**Eduardo Costa:** Ah,

**Aurelio Saraiva:** cru para tudo.

**Eduardo Costa:** não quero depender de person. Pô, se person cair já

**Marcelo Rodrigues (Marcelinho):** É, cara, se cair para para tudo já.

**Eduardo Costa:** não

**Marcelo Rodrigues (Marcelinho):** né? Eu acho que seria mais simples mesmo, sei lá, eu de entrar

**Renato Filippelli:** Так.

**Eduardo Costa:** é que não pode também ter um pouco naquisition que se acreditas inteira cair a gente deveria conseguir pelo menos gerar o leading acquisition e depois reprocessar isso, né? Já teve vários momentos que por problemas ali de eh consistência e tudo mais, ficou fora e perdeu os não consegue reprocessar. Então poderia tentar síncrono, se person cair qualquer coisa aí deveria jogar para uma fila, alguma coisa assim.

**Marcelo Rodrigues (Marcelinho):** Só que aí ele vai nascer com V1, per V1. Aí hora eu vou ter person V2,

**Eduardo Costa:** É,

**Marcelo Rodrigues (Marcelinho):** hora vou ter per V1.

**Eduardo Costa:** é verdade.

**Marcelo Rodrigues (Marcelinho):** É só cresce.

**Eduardo Costa:** Bom, eh, ficou satisfeito com com a reunião, Renato.

  
  

### **00:51:01**

  

**Eduardo Costa:** Conseguimos

**Renato Filippelli:** Sim,

**Eduardo Costa:** avançar?

**Renato Filippelli:** acho que o desafio tá mais agora eh nessa parte, mas acho que person V2 estamos caminhando.

**Marcelo Rodrigues (Marcelinho):** É, eu acho promissor, cara. Eu acho que resolveria uma pancada de coisa,

**Renato Filippelli:** Com certeza.

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** Pensa assim, eu vou alterar meus dados na base de cliente solto, mas aí eu tô rodando uma proposta. Depois de atualizar algum step, se eu tô de fato na esteira de algum produto, eu vou ter meu dado atualizado. Acho que a gente tira a complexidade de ficar toda hora pensando em como se incar, sabe?

**Marcelo Rodrigues (Marcelinho):** Eh

**Renato Filippelli:** Beleza,

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** eu vou marcar mais uma só pra gente, vou entrar mais no detalhe aqui, tá?

**Aurelio Saraiva:** M.

**Renato Filippelli:** Eu até gerei uma documentação ali no, o Ido me ajudou com cloud artefatos. Tô gostando. Eh, eu vou atualizar e vou compartilhando com vocês. Qualquer coisa eu marco mais uma.

**Eduardo Costa:** Aurélio,

**Renato Filippelli:** Com certeza mais

**Eduardo Costa:** você sabe se tem problema a gente sair criando esses artefatos e compartilhando para engenharia

  
  

### **00:52:01**

  

**Renato Filippelli:** uma.

**Eduardo Costa:** aí?

**Aurelio Saraiva:** Não entendi os artefatos. Que que é de Ah,

**Eduardo Costa:** É que ele gera uma página toda bonitinha, tipo um desse aí.

**Aurelio Saraiva:** você pode exportar isso aí no HTML, tá? E aí, cara? Se você

**Eduardo Costa:** Não é que isso daí já é um link

**Aurelio Saraiva:** quiser

**Eduardo Costa:** compartilhado.

**Marcelo Rodrigues (Marcelinho):** É que você fala engenharia, compartilha a engenharia

**Aurelio Saraiva:** Ah, tá. Mas é

**Marcelo Rodrigues (Marcelinho):** inteira.

**Eduardo Costa:** Aí todo mundo que tá logado no cloud com uma dentro do grupo Creditas engenharia consegue acessar. Ah,

**Aurelio Saraiva:** que

**Eduardo Costa:** boa. Eu eu fiquei com essa dúvida se eu conseguia ver todos os artefatos que eu já gerei. Eu não acho que é um problema, porque não é público isso. Você só consegue acessar se você tiver logado no cloud da Creditas com SSO e no grupo certo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Costa:** Pô, isso daí é muito bom porque assim, normalmente eu analiso, faço toda uma análise lá na minha sessão e eu comentei o outro time lá.

**Renato Filippelli:** Okay.

  
  

### **00:52:56**

  

**Eduardo Costa:** Se eu for escrever uma mensagem no Slack com 30 linhas, ninguém vai ler porque não é muito convidativo.

**Aurelio Saraiva:** Uhum.

**Eduardo Costa:** E aí gerando uma página dessa fica bonita, tem gráfico. Então eu tô achando

**Aurelio Saraiva:** Aham. Tá. Eu acho que tem problema não, tá?

**Eduardo Costa:** legal.

**Aurelio Saraiva:** Mas eh tem uma outra alternativa também aí que é esse que eu o repositório que eu mandei o Cloud Page, tá?

**Renato Filippelli:** Eu

**Aurelio Saraiva:** Você pode jogar o HTML lá, tá? E ele vai mandar isso pro cloud flir, tá? HTML. Então aí você pode compartilhar com qualquer um que não é só de assim, na verdade que é o link compartilhado, né?

**Eduardo Costa:** Mas aí fica público.

**Aurelio Saraiva:** Fica público com acessório da Creditas,

**Eduardo Costa:** Ah, tá.

**Renato Filippelli:** acho que o essa do Oré é do é mais oficial,

**Eduardo Costa:** É,

**Aurelio Saraiva:** tá?

**Renato Filippelli:** né? Versão final. Talvez o que a gente tá construindo ali poderia ser esse,

**Eduardo Costa:** é.

**Renato Filippelli:** se tá em andamento, sabe? O a conversa, alguma coisa

**Eduardo Costa:** Mas será que não vale jogar pro confl se quiser abrir mesmo para fora de engenharia?

**Renato Filippelli:** assim.

**Aurelio Saraiva:** É,

**Eduardo Costa:** é mais caro em to isso.

**Aurelio Saraiva:** então esse esse é que esse é que esse link aí é fora de engenharia também, tá?

**Eduardo Costa:** Mas eu fico na dúvida se não vai ser, não seria o mesmo que

  
  

### **A transcrição foi encerrada após 00:54:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr