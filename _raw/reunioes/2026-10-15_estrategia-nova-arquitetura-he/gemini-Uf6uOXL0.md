# **ð Observações**  

 out. 15, 2026

## **Estrategia nova arquitetura HE**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Estrategia nova arquitetura HE](https://calendar.google.com/calendar/event?eid=MGpwNWthdGtxdjlrcWc5aTdpcjk0aTVhMzMgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?usp=drive_web&tab=t.9z6tqd4pny7z) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1IZpxMK3CSG_vDhJKnldmuTijlnslBsZz5H0-T4P3xVA/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Debates sobre migração e arquitetura via estratégias de ponta a ponta e alinhamentos técnicos  
  
**Tradeoffs da migração gradual**  
Migração parcial por estrangulamento gerou preocupações sobre replicação de dados e distorções analíticas.  
  
**Modernização sem disrupção**  
Modernização estrutural focou no backend acoplado, mantendo fluxo operacional similar e limitando escopo ao minutador.  
  
**Alinhamento de arquitetura e equipe**  
Equipe convergiu na estratégia para fórum de arquitetura e definiu alocação de 2 pessoas.

  
  

### **Decisões**

## **Alinhada**

  - **Escopo da modernização de home equity** A equipe alinhou seguir a modernização de ponta a ponta próxima ao fluxo atual, limitando o escopo até a etapa do minutador.
  - **Cronograma para o início do novo time** Ficou acordado que a terça-feira é o alvo e a quarta-feira o limite para o início do novo time.

  
  

### **Próximas etapas**

  - \[Gabriela Marques\] Mapear jornada: Mapear a jornada atual da esteira para a nova arquitetura, identificando quais componentes substituirão as etapas vigentes.
  - \[O grupo\] Listar estratégias: Elaborar tabela de prós e contras das estratégias de implementação para alinhar a decisão com as lideranças.
  - \[Renato Filippelli\] Definir features: Levantar os 20 por cento das funcionalidades que cobrem 80 por cento dos casos de uso para priorizar a implementação inicial.
  - \[O grupo\] Apresentar proposta: Apresentar a migração do minutador para o portal de operações no próximo MFLE de arquitetura.
  - \[Gabi\] Alinhar design: Garantir o alinhamento com a Carol sobre as mudanças na jornada do usuário.
  - \[Ronaldo\] Alinhar com Raul: Discutir com o Raul o alinhamento de design do projeto.
  - \[O grupo\] Configurar infraestrutura: Subir a aplicação, o Kafka, o SKS e a infraestrutura básica do projeto.
  - \[Eduardo\] Coordenar com André: Verificar com o André o cronograma de disponibilidade para o início das atividades.

  
  

### **Detalhes**

**Tradeoffs da migração gradual e aprendizados de Auto Equity**: Ronaldo Dias apresentou os tradeoffs da migração parcial por estrangulamento da esteira, destacando o trabalho e a falta de escalabilidade na replicação de dados entre o core e os documentos, além de possíveis distorções analíticas apontadas por Aurélio Saraiva ([00:00:00](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.bvifw4uuxhmx)). Embora essa abordagem trouxesse ganhos de curto prazo, Eduardo Maçan mencionou que Sérgio demonstrou menor preocupação com entregas imediatas no quarto trimestre (Q4) ([00:01:10](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.1zj436pm1fyk)). Gabriela Marques complementou citando os aprendizados da esteira de auto equity, onde iniciar com perfis específicos gerou problemas operacionais e uso excessivo de fallbacks, complicando a jornada quando o escopo foi aberto ([00:02:13](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.s0vbsnm0wl79)).

-----

**Defesa da esteira de ponta a ponta e rejeição de fallbacks**: Aurélio Saraiva sugeriu focar em acelerar a capacidade completa da esteira de ponta a ponta de home equity sem validações excessivas de conversão em cada feature inicial, argumentando que o fallback para a metade da esteira atual seria caótico devido à máquina de estados do Camunda e à desorganização de métricas analíticas ([00:04:42](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.njvv9lull5c2)). Ronaldo Dias acrescentou que a segmentação de perfil em home equity é mínima, restringindo-se a B2B e parceiros no topo do funil, tendendo a apoiar o caminho de ponta a ponta, embora mantendo cautela quanto ao monitoramento de conversão ([00:06:54](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.ja6s0iy3rvpk)).

-----

**Preocupações com modelo waterfall e tentativas passadas**: Eduardo Maçan expressou receio de que a abordagem de ponta a ponta transforme o projeto em um formato em cascata (waterfall), onde múltiplas features são colocadas em produção sem testes intermediários, gerando uma grande curva de aprendizado para os operadores ([00:08:47](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.nlxifa8noh9z)). Aurélio Saraiva pontuou que tentar atacar pedaços da esteira isoladamente gerou históricas tentativas frustradas em Acreditas, resultando em legados fragmentados em formato de colcha de retalhos, reforçando a preferência pela execução contínua ([00:10:48](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.7geuxxk90qpi)). Eduardo Maçan reconheceu os rastros dessas tentativas na arquitetura atual, mas ponderou as dores de processos longos antes da produção ([00:13:25](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.teln10uxir9v)).

-----

**Operação assistida inicial e ciclo de vida do produto**: Ronaldo Dias apontou menor preocupação com o Camunda em comparação com o sincronismo de dados do core, mas reforçou o risco de ansiedade dos stakeholders diante de entregas menos palpáveis ([00:14:32](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.kxr2ljp51lmc)). Renato Filippelli sugeriu direcionar a estratégia para uma operação assistida inicial utilizando funcionalidades já prontas que não dependem de produto (como biometria, documentoscopia e coleta de documentos), destacando que o crescimento projetado de leads em home equity para o próximo ano torna obrigatória a nova arquitetura ([00:17:47](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.89jke6s7hxzi)). Renato Filippelli e Eduardo Maçan concordaram em focar nos 20% das features que cobrem 80% dos casos, evoluindo os microcomponentes gradualmente ([00:19:03](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.3jgyhc90v0af)).

-----

**Alternativas de testes com pequenos volumes e inserções manuais**: Gabriela Marques ponderou que home equity não possui pressa atual por autoatendimento comparado a seguros e autos, o que alivia a pressão por uma jornada 100% autônoma ([00:22:29](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.2lihvbo92hwr)). Ronaldo Dias e Eduardo Maçan debateram a possibilidade de direcionar um volume muito restrito de leads (por exemplo, um ou dois leads) pela nova esteira limitada, corrigindo informações manualmente via interface de programação de aplicações (API) para fins de aprendizado sem a necessidade de construir um sistema complexo de fallback ([00:23:41](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.75ug3o77i478)).

-----

**Riscos técnicos de intervenções manuais em dados**: Aurélio Saraiva manifestou forte preocupação com a estratégia de inserções manuais em bancos de dados, alertando que isso pode quebrar regras de políticas associadas e impedir a coleta correta de métricas de eventos em sistemas como Kafka, cujos efeitos colaterais só seriam percebidos posteriormente no funil ([00:26:40](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.ye2spvny55dk)). Olívia Gabardo reforçou o risco de frustração caso a conversão de leads que caírem no início do funil não chegue até o final ([00:27:45](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.c2mrxksnzc72)).

-----

**Modernização estrutural sem reinvenção total da experiência**: Aurélio Saraiva argumentou que a modernização não exige uma mudança disruptiva imediata na experiência do cliente ou do consultor, pois a dor principal residia no ecossistema de backend acoplado, sendo viável manter um fluxo operacional similar ao atual centralizando em person, asset e em um orquestrador em referência ao Camunda ([00:29:46](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.q3iinyyrcrkw)). Eduardo Maçan e Gabriela Marques concordaram que essa postura representa um retorno à análise com base no retrovisor em contraste com a visão de futuro inicialmente solicitada por Sérgio ([00:30:52](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.ko9usc8a75gh)).

-----

**Mapeamento de processos e escopo limitado ao minutador**: Gabriela Marques propôs mapear o depara da esteira atual para a nova plataformização de home equity mantendo a experiência do cliente similar nesta fase inicial e evoluindo a simplificação posteriormente em alinhamento com a liderança, citando Rebeca ([00:31:53](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.trsk1ka3ik5c)). Aurélio Saraiva delimitou o escopo da modernização até o minutador, excluindo a complexidade do gerenciamento de contratos e clickside para evitar sobrecarga no time de contratos de core componentes (referido como BSP contracts), propondo portar o minutador de desktop em Electron para uma aplicação web integrada ao portal de operações. Eduardo Maçan e Ronaldo Dias concordaram com essa entrega de valor, eliminando os riscos operacionais associados a executáveis em sistemas operacionais Windows ([00:38:35](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.azgok9i8ql97)) ([00:40:16](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.ue6r6cnh8wdj)).

-----

**Alinhamento de arquitetura, design e planejamento de equipe**: Ronaldo Dias confirmou a convergência para o cenário discutido, planejando apresentar a estratégia no próximo fórum de arquitetura (MFLE) agendado para a próxima quarta ou quinta-feira ([00:42:08](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.i635iv2h1ugw)). Olívia Gabardo e Ronaldo Dias alinharam a necessidade de validação do design com Carol e Raul ([00:43:08](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.6ub7ez11lmj1)). Eduardo Maçan, Aurélio Saraiva, Ronaldo Dias e Renato Filippelli discutiram a alocação de duas pessoas para o núcleo inicial, definindo o provisionamento de infraestrutura fundacional (como Kafka e Amazon Elastic Kubernetes Service) antes de priorizar cartões no Jira, com meta de início do time fixada entre terça e quarta-feira da semana seguinte ([00:44:11](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.wnpappahcj8n)) ([00:47:16](https://docs.google.com/document/d/1c0i77MEHOaX4fQCUIPG2f2iZmz0zCVojKbNUf6uOXL0/edit?ouid=108913238464406425154#heading=h.oox0rbmuwodb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=yJ2bUd_yoqoxkPK4ezTmDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 15, 2026

## **Estrategia nova arquitetura HE - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** Eh, o Renato trouxe uma visão eh parecida também. Eh, e aí acho que a ideia era que era discutir um pouco só pra gente bater o martelo se é isso mesmo e os tradeoffs que a gente tem nesse caminho, tá? Então, acho que eu já tinha comentado um pouco de uma visão com uma possibilidade, só que tem tradeoffs, né? eh, da gente ir estrangulando, migrando parte a parte, só que isso traz uma média de você replicar dados. Acho que no Imperson, para quem tava lá na reunião do Imperson, acho que talvez não, Filippelli,eu mostrei, né? a gente poderia seguir até aqui na esteira, a partir daqui a gente faz o fall, mas isso significa que eh eu teria que atualizar a entidade do core, atualizar, replicar documento de documents pro core. Então tem toda uma replicação de dados que é trabalhosa e quanto mais a gente avança, menos ela vai ficando escalável, né? Então tem tem tradeoff. O Aurélio trouxe um alerta também de eh uma questão de uma preocupação com dados, porque se a gente tem as coisas convivendo em misteira, em outra, na hora que a gente for olhar do ponto de vista analítico, pode gerar uma uma baguncinha de dados ali.

  
  

### **00:01:10**

  

**Ronaldo Dias:** Eh, acho que essa é uma outra preocupação válida.

**Aurelio Saraiva:** Tur

**Ronaldo Dias:** E em contrapartida, uma vantagem dessa abordagem é que a gente poderia trazer um ganho mais de curto prazo. Porém, acho que numa reunião que rolou, acho que a Gabi, Maçan,eu não participei desse fórum, o Sérgio manifestou uma uma menor preocupação ainda a gente ter um entregável de curto prazo agora em Q4. Então,

**Eduardo Maçan:** Sim, até me surpreendeu um pouco,

**Ronaldo Dias:** talvez isso mude um pouco a nossa leitura.

**Eduardo Maçan:** Sim, até me surpreendeu um pouco, mas eh sim, eu falando, eu comentei que a gente tava olhando caminhos que eventualmente entregassem já alguma coisa que com a revisão de arquitetura. Ele falou: "Bom, nem prometa, não queria essa expectativa, tipo, ela não existe, né?

**Ronaldo Dias:** Boa. Não.

**Gabriela Marques:** Eu só ia complementar aqui, Ronaldo, que assim, a gente já falou disso no in person, mas acho que só reforçando, a gente tem que pegar os aprendizados de alto pra gente não cometer os mesmos erros aqui, né? Que o que que aconteceu lá em alto?

  
  

### **00:02:13**

  

**Gabriela Marques:** a gente acabou trabalhando com começando, né, com um perfil específico e preparando a jornada toda para aquele perfil específico. E aí quando a gente foi abrindo o share, a gente acabou se enrolando porque tinham várias outras features, vários outros casos de uso e a esteira não tava capacidade capacitada capacitada para poder lidar com toda essa galera. e a gente acabou usando aí o fall, né? Então o fallou uma proporção dentro de auto equity que eu acho que não deveria, né? E hoje, inclusive um dos nossos objetivos lá é justamente arranca esse fall. Nós não podemos ter fallo equity. a gente precisa de uma esteira que ela tenha capacidade para lidar com todos os casos de uso. Então acho que esse lá em alto, né, não sei se todo mundo concorda, foi um, né, dos aprendizados que a gente teve. Então, não sei se aqui em home a gente trabalhar com perfis específicos de cliente, não sei se se existe isso aqui e tudo, mas eu não sei se é o melhor caminho ou se a gente deveria, por exemplo, indo por pedaços da esteira, né?

  
  

### **00:03:30**

  

**Gabriela Marques:** Vamos até vistoria, beleza? Aí a gente vai eh vamos ter capacidade para cuidar de todos os casos de uso, todos os perfis até vistoria. E depois o que que acontece? Só que aí tem experiência do cliente. p\*\*\*, como é que vai ser? Ele tá numa esteira nova, aí ele não vai avançar, ele volta pra antiga, então pera. Então tem um fallback. É, é, é complexo. Eu eu confesso que assim, eu não sei qual que é o melhor caminho para para seguir, porque a gente tem que juntar os aprendizados que a gente os aprendizados de autoequity, experiência do cliente e se é menos relevante a gente gerar impacto, né, até o final do ano, acho que tira uma pressãozinha aqui da gente, mas mesmo assim a gente ainda precisa ver qual que é o melhor caminho aqui pra gente ter menos idas e vindas, né, do que a gente teve e ainda tem um pouquinho ali dentro de de auto equity. Ла, M.

**Aurelio Saraiva:** Eh, assim, uma uma sugestão aqui para pra gente aqui Eh, eh, assim, eu vejo que a gente foi avançando na histeria de de Autoec ali, claro, ali tinha perfil, né?

  
  

### **00:04:42**

  

**Aurelio Saraiva:** Suportava essa essa capacidade aí, né, de trabalhar com isso. A gente tinha prazos de de entrega um pouco mais eh eh apertados também, tá? Eh, aqui tá um pouco diferente e eu imagino que a gente poderia eh eh não se preocupar tanto se se tá convertendo muito bem, sabe? Porque a gente não vai ligar a esteira porque tem pouca coisa eh rodando. E eu acho que a gente precisa pensar como é que eu acelero em aumentar a capacidade da esteira de atender, no caso, a a esteira completa, no caso de ponta a ponta de de HC, né? eh focar em criar as faturas, né, de maneira organizadas dentro da nova arquitetura de modernização aqui de de homect, né? Eh, então, por exemplo, p\*\*\*, vamos fazer uma feature e aí vamos ver agora eh quanto que ela tá convertendo, se ela tá convertendo melhor ou pior do que a antiga. Não, gente, vamos fazer a fate. Passa para pega a próxima, pega a próxima, pega a próxima, né? Eh, existe coisas que a gente já sabe que a gente precisa e assim, a gente só precisa fazer, sabe?

  
  

### **00:05:53**

  

**Aurelio Saraiva:** E só precisa executar, não precisa eh validar se se eh se ela tá convertendo exatamente bem, sabe? Uma vez que eu tenho as capacidade mínima da esteira, aí sim eu coloco ela para rodar e aí eu começo a otimizar o o meu funil, né? que eu acho que foi eh eu acho que a esteira aqui é muito mais complexa pra gente lidar com caso de eh perfil a perfil, né? Eh que nem a gente fez com com Autocket, né? Lidar com fall, né? O fallback aqui, né? Já foi manifestado algumas vezes de que eh ter que voltar o Cleate pro começo da esteira em homect é é um desastre total. Isso praticamente tá fora de cogetação, sabe? Eh, fazer o fall paraa metade da esteira de Autoex atual, para mim, para mim, esse também é um caminho caótico. Por quê? Porque a gente vai ter que ficar alimentando o legado um bom tempo. A gente tem máquina de estado do Camunda e a gente tem uma bagunça de métricas de de analítica, né?

  
  

### **00:06:54**

  

**Aurelio Saraiva:** Porque metade da analítica tá tá num lugar, metade tá em outro e assim e aí eu vou ter que estar pedindo pro time da analítica o tempo inteiro refazer as médicas, porque à medida que a gente vai querer nova novas fichas, ou seja, é um esforço gigantesco do time da analis que é bem reduzido, né? Então, eh, traga essas preocupações aqui pra gente, tá?

**Ronaldo Dias:** Boa.

**Aurelio Saraiva:** Para mim é melhor seguir de ponto a ponto a esteira.

**Ronaldo Dias:** Só trazendo minha minha minha visão aqui, eh, de perfil, acho que em home não não existe muito uma segmentação de perfil. Talvez o máximo que a gente tem é B2B, que é uma relação com o parceiro que é um pouco diferente, Top. O restante eu acho que é é o geral, não muda tanto a jornada assim pra gente ter um sei um corte de caminho, querer encurtar caminho eliminando esse eles. Então acho que eu tirando esses dois que eu citei, eu acho que daria para é top e um pouco de Bitb por causa do portal ali e tudo mais que tem que ter essa diferença, mas o restante é é muito parecido.

  
  

### **00:07:56**

  

**Ronaldo Dias:** Eh, apesar de ter proposto a ideia inicial de um de de encurtar caminho, eu tava talvez fazendo até um pouco, mantendo um pouco mais o advogado do diabo aqui da provocação, mas eu tô ficando mais tendencioso caminho ponto a ponta. O único ponto que talvez eu divirja um pouco do Aurélio é com relação à conversão. Eu tenho uma certa preocupação da gente, a gente não vai fazer exatamente como tá na BU. Eh, a gente só sair adicionando as features e deixar para ter um olhar paraa conversão muito lá lá na frente, a gente pode ter implementado uma feature e que ela não performa da maneira adequada e eu vou ter um certo retrabalho. Eu postergar demais essas descobertas lá pro final, eu não sei se é o ideal, eu manteria um olhar em conversão. Eh, é que aí tem o desafio de ligar a esteira, tá? Talvez não tenha como ligar a esteira sem o callback.

**Aurelio Saraiva:** É, então é que se não se eu não ligar a esteira,

**Ronaldo Dias:** É difícil ter conversão,

**Aurelio Saraiva:** sabe? É isso que tô dizendo, sabe?

  
  

### **00:08:47**

  

**Aurelio Saraiva:** Se eu não ligar a esteira,

**Ronaldo Dias:** né? Tá.

**Aurelio Saraiva:** como é que eu vou me preocupar com a versão?

**Ronaldo Dias:** É, mas essa é uma preocupação. A gente só vai saber como tá convertendo realmente, porque é uma coisa hipótese, ideia que a gente tem, tem coisa que a gente tem na cabeça que parece muito certo de que vai dar super certo. E às vezes quando a gente vai pro ar, a realidade se mostra diferente. Quem nunca fez um teste AB que o o teste perdeu pro controle, né? Então eu tenho um pouco dessa preocupação, mas também não tenho bala de prata aqui. Não tenho talvez outra alternativa, dado que a gente não ligue e não pr tão cedo nesse caminho, ponto a ponta.

**Eduardo Maçan:** A gente tem a minha preocupação vai nessa linha, porque assim, eu não gostaria que a gente transformasse isso num projeto eh cascata, tipo, a gente faz essa feature, a gente faz essa feature, se a gente faz essa feature, estamos com todas as features, vamos pôr em produção. Tabum, né?

  
  

### **00:09:38**

  

**Eduardo Maçan:** Então assim, a gente tem que achar um middle ground ali entre a gente ter alguma coisa caindo nessa nessas eh nessas novas implementações que a gente tem. E sei lá, é um caminho parecido com que seria um caminho parecido que com que a gente tem teve em altas, mas eu não sei, eu não vejo como a gente evitaria o cenário da gente cair numa numa coisa mais waterfall, a gente ter que pôr em produção um monte de coisa que não foi testada ainda ao mesmo tempo e a gente ter uma curva de aprendizado grande dos operadores que vão ter isso, que é uma hipótese que a gente tá levantando agora até para autoecity,

**Aurelio Saraiva:** Eu

**Eduardo Maçan:** né, que assim o quanto dos operadores também não podem tá impactando a nossa conversão.

**Aurelio Saraiva:** sei

**Eduardo Maçan:** Então essa é a minha única preocupação. Como é que a gente equaliza isso? Pr gente, a gente ter a as features suficientes para fazer fazer alguma eh, né, alguma entrega e a gente ter alguma visão de produção como as coisas que a gente tá fazendo se performam à medida que a gente avança.

  
  

### **00:10:48**

  

**Eduardo Maçan:** Qual que é o a sugestão pra gente não cair no waterfall?

**Renato Filippelli:** Eu ia reagir a isso se for reagir

**Aurelio Saraiva:** Beleza. Eh, vou reagir. Eh, complicado. Ô, não caí quase no fal, tá? Mas assim, eh, eu não acho que a gente precisa de 100% da esteira para ligar a esteira, tá? A esteira de homect. A questão é que, eh, a, a esteira de de alta, tá? Eh, ela tinha um modelo muito simplista de a gente começar uma uma operação. Não significa que home a gente precisa estar com 100% das fitas, até porque 100% das fit nem existe em home, em home hoje também, tá? É um monte de processo manual que que rola, tá? Então assim, eh a gente precisa entender aqui, né? É, cara, talvez a gente replicar é 30% do da capacidade da esteira, já sei o suficiente pra gente começar a fazer uns testes, sabe? talvez 50%, não sei, mas eu eu não eu não acho que seja eh 100% alterfall, apesar de não discordar, né, que até um certo ponto eh ele vai ser um alunfall, né, a gente tá falando que pelo menos a gente trabalha um quarter, no mínimo um quarter inteiro, né?

  
  

### **00:12:12**

  

**Aurelio Saraiva:** Eh, esse mais um pouquinho, tá? Porque esse já tá quase acabando, se for pensar, eh, fazendo um negócio que não vai colocar em profissão, sabe? Meio que quase inevitável, né? E aí o o outro caminho, infelizmente, por exemplo, de ah, vamos atacar pedaço da esteira por vez, né? Eh, essa foi uma estratégia que foi adotada há qu anos atrás, né? Várias vezes. E ficou todas elas pela metade. Todas. Nenhuma não, nenhuma avançou. Nenhuma. A gente tem um monte de coxa de retalho ali de vários legados que ficaram pela metade do caminho por tentativa de fazer, vamos atacar crédito, vamos atacar formalização, vamos atacar pedacinho e no final nunca foi concluído, ou seja, sempre ficou uma coxa de retalho, né? Eh, então, eh, é um pouco contrainttuitivo, talvez, a, a estratégia, mas a gente já tem, eh, ponto que a gente já tem um histórico ruim aí de executar esse tipo de estratégia. Não sei se quiser fazer a tréplica aí, tá? Tá permitido um debate.

  
  

### **00:13:25**

  

**Eduardo Maçan:** Não, eu tô realmente preocupado com assim podia ter vivido os dois modelos de de projeto, sabe? E e assim e tudo bem, eu tô não tenho tanto histórico das tentativas da Acreditas, apesar de ter olhado, visto essas tentativas, tipo, eh, os rastros delas na nossa arquitetura. Dá para ver que a gente teve uma tentativa de fazer uma coisa aqui, ela ficou pela metade, me continua ali até hoje e tal, mas eu também já tive muita, muita, muita dor nesses processos de mais longos de construção para depois colocação em em produção. Eu tô realmente, eu não tenho uma uma tréplica para fazer. Eu tô aqui me digladiando para dizer qual é a nossa estratégia de implementação, qual é o nosso roadmap e tentando minimizar ali o fazer os tradeoffs das duas abordagens, sabe?

**Aurelio Saraiva:** Sim, faz sentido.

**Eduardo Maçan:** Porque a gente tá realmente bem amarrado com essa, principalmente com o a máquina de estados do Camunda, que eu acho que é a maior preocupação. E claro, tem tem o core ali, mas eu sempre tive na minha cabeça que o core em home era uma coisa um pouco mais simples do que o core é em alto.

  
  

### **00:14:32**

  

**Eduardo Maçan:** E por isso que até fui seduzido pela proposta original do Ronaldo da gente de repente fazer as esses tombamentos.

**Ronaldo Dias:** O Camunda me preocupa menos, tá? Apesar do time não ter o conhecimento, Camunda me preocupa menos do que esse sincronismo de dados de de ficha do core de documentos, mas o o camund é é relativamente simples.

**Renato Filippelli:** Угу.

**Ronaldo Dias:** Acho que esse é o ponto pega menos, mas eu eu eu divido um pouco da preocupação do maçã também, tipo, entrega Big B, eh tem o efeito da ansiedade de stakeholder, né, que a gente vai estar um tempo maior e não vai est tão palpável ali a coisa e e quando a gente colocar no ar, provavelmente vai estourar um monte de coisa, um monte de detalhe pra gente correr atrás ali.

**Eduardo Maçan:** E como é que a gente faz a validação de uma de um incremento de produto tão grande? E e acho que assim, talvez aí o risco maior é a gente ter um produto que não satisfaz de algum parâmetro ali ou alguma coisa do dos stakeholders e a gente ter uma resistência para colocá-lo em produção.

  
  

### **00:15:39**

  

**Eduardo Maçan:** É, ser para mim o maior tradeoff nas minhas experiências passadas aqui.

**Aurelio Saraiva:** Eh, outro sabe porque eh se a gente pega ali, ah, vamos focar, por exemplo, na etapa de crédito, vamos modernizar crédito, aí a gente coloca produção, aí eh o time vai ficar eternamente e refinando eh conversando nesse negócio, nunca vai sair do lugar, sabe? Porque assim, o meu stake roll tá o tempo todo, aí eu tem uma ficha que tava sendo usada bastante e assim a gente não avança também do do no nesse ponto porque não não atinge a conversão. Eh, tem vários problemas,

**Eduardo Maçan:** Uma coisa que a gente tem,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** uma coisa que a gente tem ao nosso favor aqui é que a jornada é muito maior. Então, tipo, entre o tempo do avanço de cada passo da jornada, a gente tem bastante tempo para atuar. A gente, eu digo, não só tecnicamente aqui, mas um operador de repente, né? eh para ir lá e cutucar um lead que tá esperando alguma coisa, que de repente alguma feature que a gente eh um corner case que a gente descobriu não tinha e a gente dá tempo de você até fazer uma feature, dependendo do tamanho dela, e corrigir o problema que a gente mapeou, né?

  
  

### **00:16:52**

  

**Eduardo Maçan:** É diferente de autos, que as coisas são muito mais dinâmicas, né? Eh

**Ronaldo Dias:** É, e sem fila aqui a gente já fez uso disso, por exemplo, sei lá, eh, a integração com service tem que acontecer dentro do mês. A gente já colocou no passado coisa no ar, no começo do mês com deadline do, é perigoso, com deadline do fim do mês, mas que dava tempo de terminar, sabe? Porque tinha essa janela de tempo. Mas é perigoso, se não termina dá ruim.

**Eduardo Maçan:** Então essa essa é uma característica daqui que eu acho que a gente tem que levar em conta nesse desenho da de como a gente apresenta, de como e depois a gente vai ter que todo mundo aqui concordar com o plano. Eh, todos, nenhum deles vai ser bom bastante, eu acho. a gente vai ter risco grande nos dois por conta do dos cenários que a gente mapeou, mas a gente vai ter que levar isso em conjunto e falando assim, eu banco esse plano, né, todo mundo aqui, porque uma vez dentro, depois é, acho que é tem que ir até o fim.

  
  

### **00:17:47**

  

**Eduardo Maçan:** Yeah.

**Ronaldo Dias:** É.

**Aurelio Saraiva:** Per

**Renato Filippelli:** Boa. Eh, eu vejo assim como a gente teve com auto, onde a gente no começo periorizou o autoserviço. Aqui a gente pode ir para uma estratégia de derivar de fato paraa operação assistida e dar a possibilidade do consultor fazer o que precisasse fazer tudo. Então, a gente conseguiria trazer paraa nova arquitetura com as funcionalidades que a gente já tem pronta que não depende de produto, no caso biometria, documoscopia, eh coleta de documentos, mas aí eh derivar isso para um para uma operação assistida, né, para uma pessoa entrar em algum sistema que seria novo já e ali ele fazer já por enquanto nascer tudo manual ou automatizar o que a gente já sabe. E como o Massa trouxe, e eu entendo do da característica do produto que ele é mais longo o ciclo de vida até fechar, né? E a gente consegue atuar junto com tanto tec quanto área de negócio, né, ou os consultores, de fazer alguma atualização e algum dado que precisa, se não estiver disponível ali via portal de operações.

  
  

### **00:19:03**

  

**Renato Filippelli:** Por quê? O que que eu tô enxergando? a gente não pode, não existe a possibilidade de não ter nova arquitetura até pelo, se eu não me engano, não lembro quem me comentou, mas o ano que vem a gente tem, eh, projeção de crescer leads de de home e a arquitetura atual não suporta. Então, de fato, a gente tem que ir pra nova arquitetura.

**Eduardo Maçan:** Вот.

**Renato Filippelli:** A minha sugestão é a gente ir pra nova arquitetura com desfeature,

**Eduardo Maçan:** Yeah.

**Renato Filippelli:** talvez o mais simples possível e a gente ir evoluindo ela. Fica mais fácil tá andando num lugar num lugar mais fechadinho com as suas capacidades e a gente ir evoluindo cada microcomponente, sabe? Tom.

**Eduardo Maçan:** Aí o o trabalho que a gente tem que fazer é o levantamento de quais são os 20% das features que cobrem 80% do dos casos pra gente propor isso e ainda da maneira como a gente pacota, porque a gente tá arriscando cair no mesmo discurso de vamos eh aceitar uma porcentagem de perda, vamos eh subindo à medida que a conversão sobe, eh a gente acaba caindo no mesmo discurso.

  
  

### **00:20:05**

  

**Ronaldo Dias:** É, tá furando a fila aqui. Eu acho que muito provavelmente vai acontecer um efeito parecido. Indo nesse caminho, vai acontecer um efeito parecido do que a gente viu em seguros em alto. a gente vai entregar um caminho, só que como vai ter uns edad cases do meio do do meio da jornada, a conversão vai baixando, né? Porque você tem que ter um, vai ter uma faixa em que você consegue lidar de de features e tem uma faixa ali que foge disso que você não consegue atender. Provavelmente vai caindo ao longo do tempo um certo volume de clientes. Aí a conversão não bate, a gente não vai abrir no tráfego. Então meio que a gente já vai abrir o tráfego quando a gente tiver um conjunto total de features da esteira e para poder rampar ali a uma volumetria maior de contratos.

**Renato Filippelli:** É, acho que só trazendo o que eu quis dizer assim, o vai ou vai e a gente vai na nova arquitetura, vai fazer manual, vai fazer os processos para rodar pelo menos o lead e aprendendo e construindo até deixar o processo mais redondo, sabe?

  
  

### **00:21:06**

  

**Renato Filippelli:** E não é que nem em alto que a gente derivava pro FB, não. a gente precisa avançar dentro da low application, dentro de asset, dentro dos componentes e plataformas que a gente tem hoje.

**Eduardo Maçan:** Eh, vocês vão replicar em cima disso, senão eu levanto a mãozinha e vou pro pro fim. Senão eu replico agora,

**Olívia Gabardo:** Eh, eu vou falar outra coisa.

**Aurelio Saraiva:** É, é, eu ia falar da de estratégia ainda aí de dessa

**Eduardo Maçan:** tá?

**Olívia Gabardo:** Eh, não, eu só só ia falar que a claramente ambas as estratégias ambos os caminhos tem seus prós e contras, mas aqui ainda tá muito de tá jogando as ideias talvez realmente tabelar assim quais são os pós e contras de tudo para a gente se comprometer assim, tá todo mundo comprado com a decisão assim, porque cada argumento que apresentam eu tô eu tô muito muito maleável, assim, eu acho que precisa ter a big picture para eh conseguir ter a visão total assim dos riscos eh e dos benefícios.

**Gabriela Marques:** Eu concordo. Olha, eu acho que a gente tem que fazer esse mapeamento, quais caminhos a gente tem e quais são os prós e contras de cada um dele, né, deles, né?

  
  

### **00:22:29**

  

**Gabriela Marques:** A única coisa que eu ia comentar aqui é que assim, eu acho que diferente de seguros e alto, não existe pressão, pelo menos não agora de alto serviço para home equity. Então assim, eu acho que a gente não prec não não precisamos aqui talvez nos preocupar em ter uma jornada que ela seja majoritariamente o cliente se autosservindo. A gente vai ter autoserviço? Claro que vai, porque nós queremos construir um produto disruptivo, diferente do mercado, que seja o mais simples possível pro cliente. Mas eu acho que a gente não consegue fazer isso agora de cada, até porque acho que se a gente fizer isso, a gente cai no mesmo problema que a gente teve com alta e com seguros, que é aquele cliente que ele não sabe o que tá acontecendo, ele não tá acostumado com aosserviço e ele vai cair numa jornada que ele tem que fazer tudo sozinho. Então, a gente tira aqui esse esse peso. Aí a minha dúvida aqui é, se a gente atuar na esteira por etapas, né, e ir entregando, esse cliente, ele obrigatoriamente, o fall dele não poderia ser um fallback que a gente não perde o que ele fez?

  
  

### **00:23:41**

  

**Gabriela Marques:** Tipo, ao invés dele voltar, ele só continua só que na esteira antiga, tipo, como se ele andasse até aqui. Chegou aqui, não é que ele volta, ele desce um degrau e continua.

**Ronaldo Dias:** é o ponto que a gente comentou que é possível, só que vai trazendo uma carga de de de replicar dados.

**Gabriela Marques:** Replica tudo, né?

**Aurelio Saraiva:** Так.

**Ronaldo Dias:** Eh, home, as coisas são um pouco mais manuais.

**Gabriela Marques:** Tá.

**Ronaldo Dias:** Acho que é um ponto que a gente pode, talvez, eu não sei como é que tá hoje de estrutura, tá? Credita diminu de tamanho e tudo mais, mas às vezes não é o fim do mundo. A gente pegou um lead, marca toda a informação de que ele veio desse da esteira nova, ele cai num ponto inicial da esteira e alguém leva ele manualmente, preenche, tem que preencher e leva ele lá pra frente também. A gente não precisa resolver sistemicamente, dá para tentar explorar essa opção com a BU, esse fallback das vezes derivar pro começo e alguém manualmente preencher o que tem que preencher, atualizar a ficha, copia a ficha de um pro outro e tenta levar paraa frente.

  
  

### **00:24:43**

  

**Eduardo Maçan:** é um pouco do que acho que eu não sei se é exatamente o que o Filippellitava comentando, mas que é que é do tipo eh, a gente deriva um lead e vai acompanhando esse lead, se tiver alguma coisa que não tem uma fit, a gente vai e faz da gente lá o post no na URL lá no no end point para ele seguir pro

**Ronaldo Dias:** A gente a gente

**Eduardo Maçan:** próximo e depois corre para implementar o o que faltasse.

**Ronaldo Dias:** marreta o que precisa marretar via via PI ali.

**Eduardo Maçan:** Eh, porque assim, isso de certa forma é um intermediário, é diferente de destinar uma porcentagem e a gente falar assim: "Vou me dar cinco leads para eu trabalhar e eu acompanhar e eu ver o que precisa ser feito. Vou me dar um lead, sei lá". É porque o volume também não é tão grande assim, o ticket é alto e o volume é menor, né? Então assim, é sei lá, pouco ortodoxo, mas pode funcionar. Yeah.

**Aurelio Saraiva:** M.

**Ronaldo Dias:** Acho que só só fila aqui.

  
  

### **00:25:39**

  

**Ronaldo Dias:** Desculpa, Aurélio. A a única preocupação com volume muito pequeno, eu acho que pode ser interessante pra gente ir aprendendo. Só não pode ser um volume muito grande, porque senão a gente gasta tempo marretando informação e não desenvolvendo feure. Mas para um volume pequeno pode ser uma forma de aprender. Aí não precisa ter fallback. A gente vai esteira toda, uma esteira mais limitada e vai marretando para aprender como é que funciona. Так.

**Eduardo Maçan:** Porque marretar a informação tá começando a ficar barato também, né? Dá para fazer para fazer um pegar o cloud, fazer um negócio que depois eh e depois a gente evoluir isso para uma fit, não sei o quê, não sei o quê. Eventualmente é um caminho pouco ortodoxo. Acho que não tem muitas muita literatura no mercado, até porque a as ferramentas que habilitariam isso são novas.

**Aurelio Saraiva:** O

**Eduardo Maçan:** É um risco que a gente assume, mas é um caminho que a gente pode pensar também. E aí a gente segue o o caminho do waterfall like ali assim, mapeando o que a gente precisaria ter para cobrir uma boa parte dos casos e depois vai com mais confiança nessa encontrando esses deltas ali com cada lead.

  
  

### **00:26:40**

  

**Eduardo Maçan:** Yeah.

**Aurelio Saraiva:** É, a a minha preocupação com isso ainda é, cara, eh é um monte de coisa de surpresa que a gente vai descobrir no momento que a gente começar com uma estratégia dessa aí, sabe? De marretada. Eu vou vou fazer uma marretada. Aí eu descobri que eu precisava de uma informação que veio de uma política X e essa política tá amarrada com a outra política. Ou seja, se não for derivado da mesma política, então a política XPTO lá vai quebrar lá na frente, sabe? Ou eh ou aquela etapa que eu marretei com dados ali assim, né? Só que antes de sair eh foi coletado um monte de métrica de segment, evento cfka, outras coisas, não é só marretado, banco de dado, sabe? A gente tem métricas que são coletad ao longo do caminho e essas métricas interferem na na outra parte do funil. Então se eu não coletei aquelas métricas no começo, né? Por mais que eu dei a marretada no banco de dados, eu não vou, eu não vou reemitir os eventos novamente, porque os eventos são emitidos via sistema, né, muitas vezes, né, e aí eu só vou descobrir isso afetando as métricas lá na frente, né?

  
  

### **00:27:45**

  

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** Eh, e se e aí tem esse eh esse problema aí, cara, que é que a gente vai até a gente a gente verdade, a gente não sabe o side effect, esse que é o ponto,

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** mas eu o que eu tava pensando era literalmente ter um ou dois leads, sabe?

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** Para cada vez que a gente abrisse assim. E esses leads, eh, para eles a gente sacrificaria métricas, a gente faria de tudo para elevá-los até o fim, mas aí eles passar, eles seriam derivados para essa nova implementação que a gente tá fazendo e eles sacrificariam as métricas que são acompanhadas no legado daí, né?

**Olívia Gabardo:** É aqui acho que o único risco é a conversão de home equity, porque a chance da gente pegar um lead que vá até o final origine assim, tipo, porque o lead vai cair já nas primeiras etapas do funil, então a gente vai acompanhar ele no início e vai cair e a gente vai pegar o próximo dele vai cair antes ou na etapa,

**Eduardo Maçan:** É.

  
  

### **00:28:40**

  

**Olívia Gabardo:** sabe?

**Aurelio Saraiva:** Uhum.

**Olívia Gabardo:** Vai ser bem frustrante isso. Всё.

**Aurelio Saraiva:** Só como tá mais um ponto aí, Gabriela,já te passo a palavra no eh

**Eduardo Maçan:** E E você tava mudo, Ronaldo.

**Aurelio Saraiva:** assim, acho que tem assim, tem um outro ponto também que quando a gente fala de modernização aqui, tá? Eh, a gente tá com uma coisa na cabeça que a gente precisa mudar completamente e ser totalmente disruptivo na forma que eu vou atender o cliente, na forma que eu vou lidar com a esteira, tá? E na minha opinião aqui, a parte de modernização aqui, tá? Eh, eu não preciso mudar muito os processos, sabe? Eu não preciso reinventar o que já existe, né? A nossa, a nossa maior dor hoje não é o processo de homect como tá, assim como também não era o autoecit, sabe? A nossa maior dor era eh o ecossistema que a gente tinha de backend, totalmente amarrado, totalmente acoplado, uma bagunça que a não conseguia, não conseguia estruturar as coisas direito ali, sabe? E isso dificultava bastante a forma como a gente conseguia evoluir fit, sabe?

  
  

### **00:29:46**

  

**Aurelio Saraiva:** Então assim, não é um problema a gente pegar a esteira de autoect quase que eh da mesma forma que ela funciona, né? eh, e transformar e modernizar a parte dela, que é centralizando em person, centralizando em asset, centralizando com orquestrador e não com camunda, né, desconectando essas outros componentes, mesmo que na camada de backoffice ali, né, eh, eu ainda tô trabalhando de uma forma muito similar, ou seja, eu tenho um monte de caixinha de decões assistidas, né, que são multisimilar este atual e tá tudo bem, sabe? Eh, depois a gente vai vir e vai e vai começar a refinar depois que a gente desligar a esteira antiga e e eu ter toda a base de dada dentro de uma arquitetura nova, usando os componentes de plataformas reutilizáveis também, cara, naturalmente a esteira começa a ter possibilidade de começar a ser reinventada, né? Eu acho que assim, eh, esse que é um ponto para mim que eu acho que a gente falhe aqui, é, eh, achar que a modernização é uma eh é uma mudança disruptiva em termos de experiência do cliente, em termos de experiência do consultor.

  
  

### **00:30:52**

  

**Aurelio Saraiva:** Eu não preciso fazer isso, né, para modernizar, né, eu consigo ter ganho de de de escala depois, né,

**Eduardo Maçan:** Eu

**Aurelio Saraiva:** apenas modernizando eh do jeito que tá hoje. Claro, a gente consegue fazer pequenas pequenas melhorias ao longo do fluxo, porque a gente entende que aquilo ali não faz sentido, né? Mas eu não preciso reinventar tudo que já existe. as coisas já existem e eu vou usar do jeito que elas estão.

**Eduardo Maçan:** concordo com você. E assim, tanto em autos quanto em home, a gente, na verdade, partiu até de uma provocação do próprio Sérgio, da gente falar assim: "Vamos fazer a visão do futuro,

**Gabriela Marques:** Всё.

**Eduardo Maçan:** não vamos fazer nada olhando pro retrovisor." E a gente tá vendo o custo de não olhar pro retrovisor. E o que a gente tá propondo aqui agora é: "Vamos fazer olhando pro retrovisor." M.

**Gabriela Marques:** M.

**Eduardo Maçan:** Essa é uma mensagem que a gente tem que equalizar bem com a nossa liderança. Mas eu concordo, eh, Gabi, eu atravessei você. It's cool.

**Gabriela Marques:** Não, eu tô eu tô pensando.

  
  

### **00:31:53**

  

**Gabriela Marques:** Podem ir falando aí. Eu tô pensando,

**Aurelio Saraiva:** Eh, só então tá.

**Gabriela Marques:** a gente não,

**Aurelio Saraiva:** Vou falar de novo aí.

**Gabriela Marques:** rapidinho,

**Aurelio Saraiva:** Leva para falar.

**Gabriela Marques:** a gente consegue, olhe, fazer um depara,

**Olívia Gabardo:** Ok.

**Gabriela Marques:** tipo assim, ester atual, como que ela funciona hoje? Esse mapeamento a gente já tem, né? A gente sabe como é que ela funciona, tipoonde tá o analisador, minutador, o que que o consultor faz, pá, pã. Eh, e aí aonde a gente, para onde a gente vai? E aí indo até nessa linha do do Aurélio, o que é a gente vai para onde? A gente vai para uma, vou simplificar muito aqui, tá? Para uma plataformização de home equity. Então, tá? Então, o minutador ele vai virar o quê? Ele vai virar o componente de de de contracts. Hum. Tá bom. Vai. Então, essas etapas aqui elas vão ficar aqui dentro. Agora, de repente isso ajuda a gente a ter uma visão de como a esteira fica.

  
  

### **00:32:57**

  

**Gabriela Marques:** Eu acho que a gente não tem esse desenho ainda, considerando uma modernização, mas sem evolução, que eu acho que a gente pode ir nessa linha de modernizar sem evoluir, mas eu não acho que a gente não tem que evoluir, porque tem muita coisa dentro da jornada de home hoje que é assim, ridiculamente ridículo que a gente faz com o cliente. a gente pode continuar fazendo, não vejo problema, mas aí a gente tem que alinhar com, né, as lideranças, com a Rebeca principalmente, que a gente pode fazer uma modernização, um DEPAR, plataformizando, usando os componentes novos, mas pouco mexendo na experiência do cliente e depois a gente evolui pensando em como simplifica e como melhora ali a jornada do cliente. A gente pode ir por essa abordagem. Eu acho que para para começar ela fica mais fácil.

**Aurelio Saraiva:** Eh, não. até pegar, por exemplo, o ponto aí de eh na modção de autoec, tá? Não sei se Gabi e Maçã vão vão vão lembrar aí, tá? Mas assim, por inúmeras vezes, né, o próprio Sérgio falou: "Gente, não quero que mexa na experiência, não quero que mexa no backofice,

  
  

### **00:34:23**

  

**Gabriela Marques:** Sì.

**Aurelio Saraiva:** eu tô eu tô eu tô modernizando abaixo, por que que eu tô mexendo na experiência? Por que que eu tô mexendo no backofice, né?" E no final do dia,

**Gabriela Marques:** Mhm.

**Aurelio Saraiva:** eh, no final do dia, a gente sempre ficou quieto nessa reunião, tá? E a gente nunca falou ela assim, não, a gente tá a gente realmente tá reescrevendo a a jornada de de Autoec. No final do dia a gente tava reescrevendo, a gente mudou toda a experiência. Eu não troquei só o que tava debaixo do capô, eu troquei ali por quê? Porque existe uma amarração, né, eh, extremamente forte, né, do que que tá no capolo com o que tá na experiência do cliente, assim como o MDO também, sabe? Eh, então, eh, o queia trazer, eh, isso isso corrobora um pouco do que o eh de que a gente não precisa reinventar, né, ou tipo criar uma experiência disruptiva, né, se eu tô trabalhando essa parte de baixo, né, e mantendo a experiência de certa forma similar, claro, a gente reescreveu tanto precofice quanto e jornada aqui, a gente vai fazer a mesma coisa, né?

  
  

### **00:35:23**

  

**Aurelio Saraiva:** Eh, mas a parte de baixo ela tá padronizada, ela permite com que a gente escale com com a parte de a permite com que a gente evolua com outros processos. Cara, isso aí já vai acelerar bastante a gente, sabe? Isso vai trazer, isso não é só olhar pro passado e na verdade a gente tá preparando o futuro porque eh usar os componentes de plataforma habilitam a o time de a factor de seos, né, automatizar com processo, né, habilita o time de backofice lá a automatizar os processos de backoffice com IA, né? Então, eh, a gente tá habilitando as coisas, não seramente eu preciso reinventar nesse momento.

**Eduardo Maçan:** Eh, mas no caso de de autos tem a questão de resolver os refluxos. Se a gente resolve os refluxos, a a experiência do ponto de vista do que o cliente vê acaba também sendo sendo mudada, né?

**Aurelio Saraiva:** Sim, é, a gente não teve,

**Gabriela Marques:** Mas P.

**Eduardo Maçan:** É a menos que Exato.

**Aurelio Saraiva:** é, a gente não teve alternativa, sabe? a gente teve que me dar, mas assim, mas no final, é, cara, eh, a gente sempre ficou quieto na reunião e falou: "OK,

  
  

### **00:36:22**

  

**Eduardo Maçan:** Eu tentei falar que a gente ia mexer na na experiência porque não tinha como as coisas são travadas, mas não chegou ali nesse nível de entendimento de como a arquitetura funciona para para ser absorvido.

**Ronaldo Dias:** Mas gente, faltando 11 minutos aqui só para ver se eu tô convergindo,

**Eduardo Maçan:** Qual que é nossa estratégia? Yeah.

**Ronaldo Dias:** convergindo pro pro cenário certo. Eu tô ficando mais comprado, não sei leitura de todo mundo aqui. Ah, vamos num cenário até pela última discussão aqui. Bastanteis com o que tem hoje. Isso eu já tinha na minha cabeça, porque boa parte da coisa da backoffice, acho que a gente vai talvez ter pequenas melhorias de tem tarefas que não fazem sentido, tem uma depois da outra, é a mesma pessoa que faz. Acho que algumas coisas grosseiras a gente tira, mas eu acho que dá para ir numa linha de ser muito parecido com o que é hoje, onde talvez tem algum desafio nesse caminho já span é a parte que tá fora do camunda, que é a parte lá do finzinho da esteira que tá no Pipefy, porque aí é mais é menos sistematizado o processo hoje.

  
  

### **00:37:22**

  

**Ronaldo Dias:** Então a gente talvez ali vai ter que ter uma uma releitura das coisas, mas eu acho que daria para ir numa uma umis muito próximo do que a gente tem para tudo que tá rodando com Camunda. Eh, e aí o que não ficou 100% claro para mim é vamos desenvolvendo, talvez a gente faz um teste com um público muito pequeno, ver como se comporta. Se perder a conversão desse público pequeno, esse pequeno, tô falando de 10 leads que sejam ali pra gente testar, nem que seja um teste family friends, sei lá, a gente internamente vai testando a esteira, não sei, pensando em formas da gente exercitar um pouco do do que vai sendo colocado em produção e se preocupando menos com falluidade na esteira antiga. É, é mais ou menos isso. Fiquei com uma leitura errada da conversa.

**Aurelio Saraiva:** Não, para mim, para mim é isso, tá? Eu só queria que a gente eh também alinhasse aqui outro ponto que é eh até onde a gente vai nessa modernização aqui, tá? E assim, eu tenho batido na tecla de algumas vezes que a gente vai até o minutador, tá?

  
  

### **00:38:35**

  

**Aurelio Saraiva:** Eh, eu não eh entraria na na complexidade do que existe do minutador em diante,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** tá? Por quê? O menu tá em diante, a gente tá falando de clickside, redesenhar toda experiência contrato, a gente tá falando de recriar eh uma série de complexidade de templates na Click que a gente nem sabe se pode usar Click ainda para começar, tá? E aí a gente tem uma dependência altíssima aqui com o time de BSP contract, né? Redefinir essa parte. E o time, gente, ele tá eh tá sobrecarregado assim, tem CCB mãe, tem toda a parte de cartão, tem autoec ainda, a gente tem auto fim que não tá integrado com eles ainda, a gente tem um monte de coisa lá em benefício, assinatura em tela, assinatura pro token, sem token assim, tem muita coisa envolvida ali. Eu trazer esse tema de contratos de de homem, tomaria 100% do capacete do time, tá? Então eu só iria ter essa parte e dessa parte a gente se vira e fazer funcionar. E aí tem que ter que funcionar mesmo, né?

  
  

### **00:39:36**

  

**Eduardo Maçan:** Concordo. E aí, só pergunta, você chama de BSP contracts por hábito? Porque é o nosso time de contracts aqui de cor componentes, né?

**Aurelio Saraiva:** É isso.

**Eduardo Maçan:** Ah, tá. Não,

**Ronaldo Dias:** Eh

**Eduardo Maçan:** porque eu achei tem alguma outra coisa lá que ainda ficou na estrutura da Ana Lu.

**Aurelio Saraiva:** É o time.

**Eduardo Maçan:** Eu fiquei na cabeça,

**Aurelio Saraiva:** Não,

**Eduardo Maçan:** tá?

**Aurelio Saraiva:** não é que BSP contra é o dono do serviço e a gente ficou como é o time de BSP contra.

**Eduardo Maçan:** Como o nome é o time que cuida do serviço, né?

**Ronaldo Dias:** Mas é é o nosso contracts. Eh, eu concordo porque é umas é uma seara violenta ali. Eh, só dá uma dorzinha no coração porque é uma parte que carece de uma modernização porque é bem precário,

**Eduardo Maçan:** Ela ela vai ser modernizada,

**Ronaldo Dias:** mas talvez não para agora.

**Eduardo Maçan:** mas a gente não vai conseguir atacar isso tudo junto, cara. Não dá.

**Ronaldo Dias:** É.

**Eduardo Maçan:** A gente vai ter que fazer escolhas.

  
  

### **00:40:16**

  

**Aurelio Saraiva:** É,

**Eduardo Maçan:** E acho que essa escolha do do começo do funil é melhor.

**Aurelio Saraiva:** é, é. A gente faz algumas melhorias ali, tipo, a gente transforma um minutador numa aplicação web para não ser aplicação desktop. Dá, dá para fazer algumas coisas, mas eu eu acho que assim, não dá pra gente repensar e modernizar isso,

**Eduardo Maçan:** Botar ela dentro do portal de operações.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** É, acho que se a gente botar o minutador no portal de operações, é o tipo de de entrega de valor que a gente conseguiria fazer agora para para para atuar modernizando, né? Eh,

**Ronaldo Dias:** Só da gente não ter que ficar distribuindo executável com a operação quando tem que atualizar alguma coisa, já é um incremento e tanto e não tem risco também.

**Aurelio Saraiva:** Sim.

**Ronaldo Dias:** A gente já teve problema no passado de mudou configuração de antivírus na máquina da da da operação que usa o Windows. Eh, parou de funcionar na nossa máquina Linux e e Mac funcionava no Windows da operação não. Então,

**Eduardo Maçan:** e a experiência que a gente tá fazendo lá no

  
  

### **00:41:09**

  

**Ronaldo Dias:** já minimiza bastante dessas dores de cabeça que a gente sofria na BU.

**Eduardo Maçan:** nosso projeto meio parcialmente clandestino, que vai deixar de ser clandestino de migração do de Romefim, tá sendo muito bem sucedido pelo que eu tô acompanhando com o pessoal ali. Eh, então assim, acho que a tradução de uma coisa para outra mantendo é real, sabe? a gente consegue fazer isso. Acho que esse é um log hanging fruit, na verdade, esse do minutador, desse pacote de ferramentas que estão dentro dos desktops pra gente levar pro backoffice.

**Ronaldo Dias:** É esse de esse do do minutador. Ele é mais fácil de portar para pra web porque ele é feito em electron,

**Eduardo Maçan:** Ah,

**Ronaldo Dias:** então já é JavaScript.

**Eduardo Maçan:** tá. Achei que fosse daqueles Python Да.

**Ronaldo Dias:** Não, não é o Python.

**Aurelio Saraiva:** Não, não é.

**Ronaldo Dias:** o o analisador que é em Python, a gente não vai precisar dele. Esse a gente já vai ter algo muito equivalente já de o que o time tá fazendo agora para lidar com Greyzone na mesa de crédito.

  
  

### **00:42:08**

  

**Ronaldo Dias:** Então ali vai tá num num no nosso backoffice já modernizado. Agora o minutador em si, eu acho que é o caminho talvez vai ser a gente portar ele pra web, fazer algumas pequenas melhorias ali e já vai resolver bastante coisa da nossa da nossa vida.

**Eduardo Maçan:** Rico, hein? Vou te falar.

**Ronaldo Dias:** Boa. Então, acho que temos um um combinado aqui, certo? Precisamos talvez só vender esse combinado também com com os stakeholders ali, né?

**Eduardo Maçan:** Eu acho que o lugar pra gente fazer isso vai ser no próximo MFLE de arquitetura, que é na quarta-feira ou quinta-feira que vem.

**Ronaldo Dias:** Tá.

**Aurelio Saraiva:** Ja. O o G o Ginai falou que a estratégia de ponta a ponta é mais eficiente, tá aqui dentro da nossa discussão,

**Ronaldo Dias:** Ó,

**Aurelio Saraiva:** delegando delegando para ele toda a nossa discussão para tomar a decisão aqui. Queria comentar que o Geminai recomendou ponto a ponto.

**Ronaldo Dias:** se der errado,

**Eduardo Maçan:** É, você usou o quê? O ESC,

**Ronaldo Dias:** a gente volta na conta dele.

**Eduardo Maçan:** o ESC de Emini ali na na época

  
  

### **00:43:08**

  

**Aurelio Saraiva:** Aham. Sim.

**Ronaldo Dias:** Mas acho que é importante também, como a gente tá falando talvez de uma jornada um pouco maisis da gente, acabei não colocando aqui a Carol, mas era importante a gente tá também alinhar com design, porque pode ferir um pouquinho do que eles dedicaram de tempo,

**Olívia Gabardo:** Sim.

**Ronaldo Dias:** redesenharam tudo uma jornada ali, a gente talvez fira não vai seguir exatamente tudo que tá ali idealizado. Uma

**Olívia Gabardo:** É, eu vou pedir para Gabi ali garantir esse alinhamento com a Carol. Vou falar com o Ronaldo sobre Ronaldo, você com o Raul sobre isso. Eh, mas beleza. Eh, o que ainda ficou em aberto sobre o time daí? Eh, começamos já semana que vem com com a galera.

**Ronaldo Dias:** me provocou de backlog, mas acho que o Renato já até mandou.

**Eduardo Maçan:** É,

**Ronaldo Dias:** Eu não consegui parar para ler ali, mas acho que você mandou até o nosso backlog inicial ali. Temos

**Eduardo Maçan:** então a gente a gente já tem a proposta das pessoas, a gente identificou três. Pra gente poder liberar as pessoas, a gente vai ter que fazer mudanças no no nos times de onde elas vêm.

  
  

### **00:44:11**

  

**Eduardo Maçan:** E e aí assim, basicamente a gente vai criar um time de duas pessoas para ser catelhor de tudo. Então, olha, auto home, a gente vai ter duas pessoas só para e aí as pessoas vêm dessa, a questão é timing, né? E eu não gostaria de, de repente, já desfalcar a origem se a gente não tiver um o que trabalhar. E, e também vai ser um progressivo, porque nem todas as três pessoas que a gente identificou vão estar imediatamente disponíveis, né?

**Olívia Gabardo:** Sim.

**Eduardo Maçan:** Então, assim, na verdade, seriam duas para cá, né? Eh, e é isso. É, é só isso que a gente precisa, ter certeza que a gente não vai tirar as pessoas de um contexto que tá deficitário de pessoas. que em todos os lugares estão e deixá-las ociosas no começo desse projeto, né? A gente tem que realmente saber o que que essas pessoas vão fazer e qual vai ser a missão delas de onboarding ali dentro da plataforma antiga. Enfim, isso tem que tá muito bem definido e a gente faz o que coopia.

  
  

### **00:45:19**

  

**Ronaldo Dias:** É, eu acredito que a gente já tem trabalho para iniciar, tá, Marçando, de de estrutura. Eh, acho que tem um até o ponto que eu pedi pro pro Raul dar uma acelerada ali, talvez até sexta pra gente conseguir. É só garantir, a gente tá falando muito de beofs, mas tem um topo do funil que ele tem uma experiência eh naturalmente.

**Eduardo Maçan:** Mhm.

**Ronaldo Dias:** Então, tem uma tela de oferta ali que a gente mostra a oferta. Eu combinei para ele tentar já trazer isso materializado pra gente já com com o passo seguinte, mas tem trabalho para um por alguns dias ali já com esse setup inicial de aplicação de a gente vai renomear alguns projetos que foram criados para alto para ser algo um pouco mais genérico. A gente vai adaptar algumas coisas, tem esse trabalho inicial de provisionar um novo produto.

**Eduardo Maçan:** Então aí é só a gente pegar o o Toca e o André,

**Ronaldo Dias:** Tá mapeado.

**Eduardo Maçan:** ver com eles o timing que eles estavam conseguindo lá, porque eu até adiantei pro Carlos que ontem Eu acabei indo no Acreditas e falei com ele lá,

  
  

### **00:46:13**

  

**Aurelio Saraiva:** Так.

**Eduardo Maçan:** né? E que a gente teria esse esses movimentos. Ele torceu o nariz, falou: "Acho que não vai dar certo". Falei assim: "A gente tem que experimentar, não tem outra alternativa". E então eu já comecei a comer ali pelas beiradas, mas tem que ver o timing deles também. É só isso que a gente precisa para marcar o o kickof e e começar a mergulhar em home.

**Renato Filippelli:** É, por histórico, pessoal, hoje é quinta, sexta, talvez muito em cima a semana que vem, talvez já deixar mais para outra semana e aí de fato a gente evolui um pouco mais o backlog, porque é muito fundacional que a gente tem hoje. E querendo ou não, eh, assim, pegar uma pessoa que já tem conhecimento vai dois, três dias, então é bem tranquilo.

**Eduardo Maçan:** Eu vou precisar pular pra próxima, tá? Mas eh vocês decidem.

**Aurelio Saraiva:** Mhm.

**Eduardo Maçan:** Eu acho que assim, eu eu tava pensando alguma coisa ao longo da semana que vem. Eh, se não desse paraa segunda, porque acho que vai ser difícil a gente fazer todos os alinhamentos entre hoje e amanhã.

  
  

### **00:47:16**

  

**Eduardo Maçan:** O T até falou que amanhã vai ter alguns problemas, sei lá, terça ou quarta mais tardar. Eu acho que a gente já deveria est olhando. Mas se a gente tiver estrategicamente vê sentido em fazer isso na outra semana, para mim tá tá OK. Mas eh vamos vamos pesar bem a decisão.

**Aurelio Saraiva:** É, é o que ia comentar é que assim, cara, é se É isso a gente já sabe que são algumas pessoas aí que vai vir para cá, tá? Eh, cara, o Felipe tocando aí mais algumas coisa, independente que a gente tem um llogógra, não, cara, já tem muita coisa para fazer independente de feit, sabe? Eu acho que tem um fundacional aí que é eh não vale a pena eh

**Eduardo Maçan:** Mhm.

**Aurelio Saraiva:** tipo a gente começar a cadastrar card no gira, coisas assim, até cadastra para deixar registrado, mas não cadastra para ficar priorizando, sabe? precisa algumas coisas que precisa ser feit. Tem que subir a aplicação, tem que subir o Cafka, tem que subir o SKS, sabe? Tem queir eh subir a a infraestrutura de algumas coisas e e já criar e deixar pelo menos aí a a coisa básica, né? E depois v o junto com o time, a gente vem incrementando com com as fit, né? Eh, isso tem muita coisa para ser feita.

**Eduardo Maçan:** Vamos, vamos tentar então para, para, para garantir que a gente consegue Segue. Terça target, quarta como limite pra gente começar o time. Então, pode ser.

**Ronaldo Dias:** Para mim perfeito.

**Eduardo Maçan:** Então, vamos. Eh, a gente faz os alinhamentos.

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** Já puxa o toca lá também. Se ele se se ele tiver disponível agora. Eu tenho uma reunião que eu não que eu não vou conseguir escapar. Depois eu volto com vocês.

**Aurelio Saraiva:** Valeu,

**Olívia Gabardo:** Galera,

**Aurelio Saraiva:** gente.

**Olívia Gabardo:** pessoal, tchau.

**Ronaldo Dias:** Valeu, pessoal. M.

  
  

### **A transcrição foi encerrada após 00:48:59**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr